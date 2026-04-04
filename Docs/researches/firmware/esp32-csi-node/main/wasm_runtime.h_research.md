# wasm_runtime.h 深度研究文档

## 1. 场景与职责

### 1.1 定位
`wasm_runtime.h` 是 ESP32 CSI 节点固件中 **WASM 可编程传感运行时（ADR-040 Tier 3）的公共接口头文件**。它定义了 WASM 模块生命周期管理、Host API 契约和数据结构的完整规范。

### 1.2 核心职责
- **模块生命周期 API**：声明加载、启动、停止、卸载接口
- **执行触发接口**：声明帧执行和定时执行的入口
- **数据结构定义**：定义模块状态、事件、输出包格式
- **配置常量**：定义编译时可配置参数
- **Host API 规范**：文档化向 WASM 模块暴露的 CSI 访问接口

### 1.3 设计原则
- **分层架构**：清晰分离 Tier 2（DSP）和 Tier 3（WASM）
- **资源受限设计**：考虑 ESP32 的内存和计算限制
- **安全优先**：能力模型（Capability-based）访问控制
- **可扩展性**：预留扩展字段和配置选项

## 2. 功能点目的

### 2.1 接口功能矩阵

| 函数 | 目的 | 线程安全 | 调用上下文 |
|------|------|----------|------------|
| `wasm_runtime_init()` | 初始化运行时环境 | ❌ 否 | 系统启动 |
| `wasm_runtime_load()` | 加载 WASM 模块 | ✅ 是 | HTTP 任务 |
| `wasm_runtime_start()` | 启动模块 | ✅ 是 | HTTP 任务 |
| `wasm_runtime_stop()` | 停止模块 | ✅ 是 | HTTP 任务 |
| `wasm_runtime_unload()` | 卸载模块 | ✅ 是 | HTTP 任务 |
| `wasm_runtime_on_frame()` | 帧执行入口 | ⚠️ 有条件 | DSP 任务（Core 1） |
| `wasm_runtime_on_timer()` | 定时执行入口 | ⚠️ 有条件 | 主循环 |
| `wasm_runtime_get_info()` | 获取模块信息 | ✅ 是 | 任意任务 |
| `wasm_runtime_set_manifest()` | 应用清单元数据 | ✅ 是 | HTTP 任务 |

### 2.2 Host API 命名空间规范

向 WASM 模块暴露的 `csi` 命名空间函数：

```
命名空间: csi
├── 数据读取函数
│   ├── csi_get_phase(subcarrier: i32) -> f32
│   ├── csi_get_amplitude(subcarrier: i32) -> f32
│   ├── csi_get_variance(subcarrier: i32) -> f32
│   └── csi_get_phase_history(buf_ptr: i32, max_len: i32) -> i32
│
├── 生命体征函数
│   ├── csi_get_bpm_breathing() -> f32
│   ├── csi_get_bpm_heartrate() -> f32
│   ├── csi_get_presence() -> i32
│   ├── csi_get_motion_energy() -> f32
│   └── csi_get_n_persons() -> i32
│
├── 系统函数
│   ├── csi_get_timestamp() -> i32
│   └── csi_log(ptr: i32, len: i32)
│
└── 输出函数
    └── csi_emit_event(event_type: i32, value: f32)
```

### 2.3 模块生命周期状态机

```
                    ┌─────────────┐
                    │    EMPTY    │
                    └──────┬──────┘
                           │ load()
                           ▼
                    ┌─────────────┐
         ┌─────────│   LOADED    │◄────────┐
         │         └──────┬──────┘         │
         │                │ start()        │ stop()
         │                ▼                │
    unload()       ┌─────────────┐    unload()
         │         │   RUNNING   │─────────┘
         │         └──────┬──────┘
         │                │ error
         │                ▼
         │         ┌─────────────┐
         └────────►│    ERROR    │
                   └─────────────┘
                           │
                           ▼
                    (需要 unload() 重置)
```

## 3. 具体技术实现

### 3.1 头文件完整结构

```c
#ifndef WASM_RUNTIME_H
#define WASM_RUNTIME_H

#include <stdint.h>
#include <stdbool.h>
#include "esp_err.h"
#include "edge_processing.h"    // edge_vitals_pkt_t

/* ========== 配置常量 ========== */

// 最大模块数（可 Kconfig 覆盖）
#ifdef CONFIG_WASM_MAX_MODULES
#define WASM_MAX_MODULES CONFIG_WASM_MAX_MODULES
#else
#define WASM_MAX_MODULES 4
#endif

#define WASM_MAX_MODULE_SIZE (128 * 1024)   // 最大 WASM 二进制 128KB
#define WASM_STACK_SIZE      (8 * 1024)     // WASM 执行栈 8KB
#define WASM_OUTPUT_MAGIC    0xC5110004     // 输出包魔数
#define WASM_MAX_EVENTS      16             // 每帧最大事件数

// 每帧执行预算（可 Kconfig 覆盖）
#ifdef CONFIG_WASM_FRAME_BUDGET_US
#define WASM_FRAME_BUDGET_US CONFIG_WASM_FRAME_BUDGET_US
#else
#define WASM_FRAME_BUDGET_US 10000          // 默认 10ms
#endif

// PSRAM 预分配区域大小（每槽位）
#define WASM_ARENA_SIZE (160 * 1024)        // 160KB

/* ========== 数据结构 ========== */

// WASM 事件（5 字节：u8 type + f32 value）
typedef struct __attribute__((packed)) {
    uint8_t event_type;
    float   value;
} wasm_event_t;

// WASM 输出包（UDP 发送格式）
typedef struct __attribute__((packed)) {
    uint32_t magic;              // WASM_OUTPUT_MAGIC
    uint8_t  node_id;            // ESP32 节点 ID
    uint8_t  module_id;          // 模块槽位索引
    uint16_t event_count;        // 事件数量
    wasm_event_t events[WASM_MAX_EVENTS];
} wasm_output_pkt_t;

// 模块状态枚举
typedef enum {
    WASM_MODULE_EMPTY = 0,
    WASM_MODULE_LOADED,
    WASM_MODULE_RUNNING,
    WASM_MODULE_STOPPED,
    WASM_MODULE_ERROR,
} wasm_module_state_t;

// 模块信息（查询用）
typedef struct {
    uint8_t             id;
    wasm_module_state_t state;
    uint32_t            binary_size;
    uint32_t            frame_count;
    uint32_t            event_count;
    uint32_t            error_count;
    uint32_t            total_us;
    uint32_t            max_us;
    uint32_t            budget_faults;
    char                module_name[32];
    uint32_t            capabilities;
    uint32_t            manifest_budget_us;
} wasm_module_info_t;

/* ========== API 声明 ========== */

esp_err_t wasm_runtime_init(void);
esp_err_t wasm_runtime_load(const uint8_t *wasm_data, uint32_t wasm_len,
                            uint8_t *module_id);
esp_err_t wasm_runtime_start(uint8_t module_id);
esp_err_t wasm_runtime_stop(uint8_t module_id);
esp_err_t wasm_runtime_unload(uint8_t module_id);
void wasm_runtime_on_frame(const float *phases, const float *amplitudes,
                           const float *variances, uint16_t n_sc,
                           const edge_vitals_pkt_t *vitals);
void wasm_runtime_on_timer(void);
void wasm_runtime_get_info(wasm_module_info_t *info, uint8_t *count);
esp_err_t wasm_runtime_set_manifest(uint8_t module_id, const char *module_name,
                                     uint32_t capabilities, uint32_t max_frame_us);

#endif /* WASM_RUNTIME_H */
```

### 3.2 数据结构详细说明

#### wasm_event_t（5 字节 packed）
```c
typedef struct __attribute__((packed)) {
    uint8_t event_type;   // 事件类型（由 WASM 模块定义）
    float   value;        // 事件值
} wasm_event_t;
```
- **用途**：WASM 模块通过 `csi_emit_event()` 产生的事件
- **序列化**：小端序，packed 布局
- **限制**：每帧最多 16 个事件

#### wasm_output_pkt_t（变长 packed）
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;              // 0xC5110004
    uint8_t  node_id;            // 节点标识
    uint8_t  module_id;          // 模块槽位
    uint16_t event_count;        // 实际事件数
    wasm_event_t events[16];     // 事件数组
} wasm_output_pkt_t;
```
- **实际发送大小**：`8 + event_count * 5` 字节
- **对齐**：packed 属性确保无填充字节

#### wasm_module_info_t（查询结构）
```c
typedef struct {
    uint8_t             id;                 // 槽位索引
    wasm_module_state_t state;              // 当前状态
    uint32_t            binary_size;        // WASM 二进制大小
    uint32_t            frame_count;        // 处理帧数
    uint32_t            event_count;        // 总事件数
    uint32_t            error_count;        // 错误次数
    uint32_t            total_us;           // 累计执行时间
    uint32_t            max_us;             // 最坏执行时间
    uint32_t            budget_faults;      // 预算超限次数
    char                module_name[32];    // 模块名称（来自 RVF）
    uint32_t            capabilities;       // 能力标志
    uint32_t            manifest_budget_us; // 清单预算覆盖
} wasm_module_info_t;
```

### 3.3 配置覆盖机制

```c
// 示例：Kconfig 覆盖默认值
#ifdef CONFIG_WASM_MAX_MODULES
#define WASM_MAX_MODULES CONFIG_WASM_MAX_MODULES  // 用户配置
#else
#define WASM_MAX_MODULES 4                        // 默认值
#endif
```

**配置优先级**：
1. Kconfig 用户配置（最高）
2. 头文件默认值
3. RVF 清单覆盖（运行时）

## 4. 关键代码路径与文件引用

### 4.1 包含关系
```
wasm_runtime.h
├── <stdint.h>              // 标准整数
├── <stdbool.h>             // bool 类型
├── "esp_err.h"             // ESP 错误码
├── "edge_processing.h"     // edge_vitals_pkt_t
│   ├── <stdint.h>
│   ├── <stdbool.h>
│   └── "esp_err.h"
│
└── 被以下文件包含：
    ├── wasm_runtime.c      // 自身实现
    ├── wasm_upload.c       // HTTP 管理接口
    ├── edge_processing.c   // 帧执行触发
    └── main.c              // 初始化和定时触发
```

### 4.2 调用链
```
main.c:app_main()
├── wasm_runtime_init()
│   └── wasm_runtime.c:wasm_runtime_init()
│       └── m3_NewEnvironment()
│
├── wasm_upload_register(server)
│   └── wasm_upload.c
│       ├── wasm_runtime_load()
│       ├── wasm_runtime_start()
│       ├── wasm_runtime_stop()
│       └── wasm_runtime_unload()
│
└── esp_timer_create(&wasm_timer_cfg, &s_wasm_timer)
    └── 回调: wasm_runtime_on_timer()

edge_processing.c:dsp_task()
└── wasm_runtime_on_frame(phases, amps, vars, n_sc, &vitals)
    └── wasm_runtime.c:wasm_runtime_on_frame()
        ├── m3_CallV(fn_on_frame)
        └── send_wasm_output()
            └── stream_sender_send()
```

## 5. 依赖与外部交互

### 5.1 标准库依赖
| 头文件 | 类型 | 用途 |
|--------|------|------|
| `<stdint.h>` | 标准 C | 固定宽度整数 |
| `<stdbool.h>` | 标准 C | bool 类型 |

### 5.2 ESP-IDF 依赖
| 头文件 | 组件 | 用途 |
|--------|------|------|
| `"esp_err.h"` | esp_common | 错误码定义 |

### 5.3 项目内部依赖
| 头文件 | 模块 | 用途 |
|--------|------|------|
| `"edge_processing.h"` | Edge Processing | `edge_vitals_pkt_t` |

### 5.4 模块依赖图
```
                        ┌─────────────────┐
                        │  wasm_runtime.h │
                        │   (本头文件)     │
                        └────────┬────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│ wasm_runtime.c│       │ wasm_upload.c │       │edge_processing│
│   (实现)       │       │  (HTTP 管理)   │       │   (帧触发)     │
└───────────────┘       └───────────────┘       └───────────────┘
        │                        │                        │
        │                        ▼                        │
        │               ┌───────────────┐                 │
        │               │  rvf_parser.h │                 │
        │               │  (RVF 解析)    │                 │
        │               └───────────────┘                 │
        │                                                 │
        └─────────────────────────────────────────────────┘
                          │
                          ▼
                   ┌───────────────┐
                   │stream_sender.h│
                   │  (UDP 输出)    │
                   └───────────────┘
```

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

#### 风险 1：Host API 版本兼容性
- **问题**：WASM 模块可能使用不同版本的 Host API
- **当前**：无版本检查机制
- **建议**：添加 Host API 版本协商
  ```c
  #define WASM_HOST_API_VERSION 1
  // WASM 模块可以查询版本并适配
  ```

#### 风险 2：事件类型冲突
- **问题**：多个 WASM 模块可能使用相同的事件类型 ID
- **当前**：无命名空间隔离
- **建议**：添加模块 ID 到事件类型编码
  ```c
  // 输出包中 event_type 高 4 位表示模块 ID
  #define EVENT_TYPE_MODULE_MASK 0xF0
  #define EVENT_TYPE_VALUE_MASK  0x0F
  ```

#### 风险 3：浮点精度问题
- **问题**：ESP32 和 WASM 的浮点表示可能不一致
- **当前**：直接使用 IEEE 754 单精度
- **建议**：文档明确说明浮点格式要求

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| `module_id >= WASM_MAX_MODULES` | 返回 ESP_ERR_INVALID_ARG | 合理 |
| `wasm_len == 0` | 返回 ESP_ERR_INVALID_ARG | 合理 |
| `wasm_len > 128KB` | 返回 ESP_ERR_INVALID_SIZE | 合理 |
| `module_name == NULL` | set_manifest 中处理 | 文档明确 |
| `capabilities == 0` | 授予所有能力（向后兼容） | 合理 |
| `max_frame_us == 0` | 使用全局默认值 | 合理 |

### 6.3 改进建议

#### 建议 1：添加模块优先级
```c
// 建议添加
typedef enum {
    WASM_PRIO_LOW = 0,
    WASM_PRIO_NORMAL = 1,
    WASM_PRIO_HIGH = 2,
} wasm_priority_t;

esp_err_t wasm_runtime_set_priority(uint8_t module_id, wasm_priority_t prio);
// 高优先级模块先执行，预算分配更多
```

#### 建议 2：添加模块依赖管理
```c
// 建议添加
esp_err_t wasm_runtime_add_dependency(uint8_t module_id, 
                                       uint8_t depends_on_id);
// 确保依赖模块先加载/启动
```

#### 建议 3：扩展事件系统
```c
// 建议添加
typedef struct {
    uint8_t event_type;
    float value;
    uint32_t timestamp_us;
    uint8_t priority;
} wasm_event_ex_t;

// 支持带时间戳和优先级的事件
```

#### 建议 4：添加性能分析接口
```c
// 建议添加
typedef struct {
    uint32_t call_count;
    uint32_t total_us;
    uint32_t max_us;
    uint32_t min_us;
} wasm_profile_entry_t;

// 按 Host API 函数的性能统计
esp_err_t wasm_runtime_get_profile(uint8_t module_id, 
                                    wasm_profile_entry_t *entries,
                                    uint8_t *count);
```

#### 建议 5：支持 WASM 模块持久化
```c
// 建议添加
esp_err_t wasm_runtime_persist_module(uint8_t module_id);
// 将模块保存到 NVS/Flash，下次启动自动加载
```

#### 建议 6：添加安全沙箱配置
```c
// 建议添加
typedef struct {
    uint32_t max_memory_kb;
    uint32_t max_stack_kb;
    uint32_t max_call_depth;
    bool allow_float;
    bool allow_memory_grow;
} wasm_sandbox_config_t;

esp_err_t wasm_runtime_set_sandbox(uint8_t module_id, 
                                    const wasm_sandbox_config_t *cfg);
```

### 6.4 文档改进

1. **添加 WASM 模块开发指南**：
   ```c
   // 最小 WASM 模块示例
   extern void csi_emit_event(int32_t type, float value);
   
   void on_init(void) {
       // 初始化代码
   }
   
   void on_frame(int32_t n_sc) {
       // 每帧执行
       float phase = csi_get_phase(0);
       if (phase > 1.0) {
           csi_emit_event(1, phase);
       }
   }
   
   void on_timer(void) {
       // 每秒执行
   }
   ```

2. **添加性能预算指南**：
   - 典型 Host API 调用开销：~10-50us
   - 建议模块复杂度：每帧 < 1000 条 WASM 指令
   - 内存使用建议：堆 < 32KB，栈 < 4KB

3. **添加调试指南**：
   - 如何启用 WASM3 详细日志
   - 如何分析预算超限
   - 如何调试 Host API 调用
