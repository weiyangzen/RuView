# wasm_runtime.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.h` 是 ESP32 CSI 节点 **WASM 可编程传感运行时**（ADR-040 Tier 3）的公共接口头文件。它定义了 WASM3 解释器实例的管理接口，支持热加载的传感算法模块，使边缘设备能够动态执行用户定义的传感逻辑。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                         模块依赖关系                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   main.c ────────▶ wasm_runtime.h ────────▶ wasm_runtime.c         │
│   (初始化/定时器)   (公共接口)              (WASM3 引擎实现)          │
│                                                                     │
│   wasm_upload.c ────────▶ wasm_runtime.h                            │
│   (HTTP 上传接口)                                                    │
│                                                                     │
│   edge_processing.c ────────▶ wasm_runtime.h                        │
│   (帧回调)                                                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
- **配置常量定义**：模块数量、内存限制、执行预算等
- **数据结构定义**：模块状态、事件格式、信息结构
- **Host API 规范**：定义 WASM 模块可调用的 12 个 CSI 接口
- **模块生命周期 API**：声明加载、启动、停止、卸载接口
- **执行回调 API**：声明帧处理和定时器回调接口

---

## 2. 功能点目的

### 2.1 三层架构中的位置
```
┌─────────────────────────────────────────────────────────────┐
│                      Tier 3: WASM                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ User Algo 1 │  │ User Algo 2 │  │    User Algo N      │ │
│  │  (WASM)     │  │   (WASM)    │  │     (WASM)          │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         └─────────────────┼────────────────────┘            │
│                           ▼                                 │
│              ┌─────────────────────────┐                    │
│              │    wasm_runtime.h       │                    │
│              │  (Host API + Lifecycle) │                    │
│              └─────────────────────────┘                    │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Tier 2: Edge DSP                         │
│         (phase, amplitude, variance, vitals)                │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Tier 1: CSI Collection                   │
│              (WiFi CSI callback, raw I/Q)                   │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Host API 命名空间设计
WASM 模块通过 `csi` 命名空间访问 Tier 2 DSP 结果：

**数据读取 API**：
- `csi_get_phase(subcarrier)` → 相位数据
- `csi_get_amplitude(subcarrier)` → 幅度数据
- `csi_get_variance(subcarrier)` → 方差数据
- `csi_get_phase_history(buf, max_len)` → 相位历史

**生命体征 API**：
- `csi_get_bpm_breathing()` → 呼吸率
- `csi_get_bpm_heartrate()` → 心率
- `csi_get_presence()` → 存在检测
- `csi_get_motion_energy()` → 运动能量
- `csi_get_n_persons()` → 人数统计

**输出 API**：
- `csi_emit_event(event_type, value)` → 发送事件
- `csi_log(ptr, len)` → 输出日志

**工具 API**：
- `csi_get_timestamp()` → 毫秒时间戳

---

## 3. 具体技术实现

### 3.1 头文件保护
```c
#ifndef WASM_RUNTIME_H
#define WASM_RUNTIME_H
...
#endif /* WASM_RUNTIME_H */
```

### 3.2 依赖的头文件
```c
#include <stdint.h>           // 固定宽度整数
#include <stdbool.h>          // bool 类型
#include "esp_err.h"          // ESP-IDF 错误码
#include "edge_processing.h"  // edge_vitals_pkt_t
```

### 3.3 配置常量

#### 3.3.1 模块数量配置
```c
#ifdef CONFIG_WASM_MAX_MODULES
#define WASM_MAX_MODULES CONFIG_WASM_MAX_MODULES
#else
#define WASM_MAX_MODULES 4
#endif
```
- 默认支持 4 个并发模块
- 可通过 Kconfig 配置

#### 3.3.2 内存和执行限制
| 常量 | 值 | 说明 |
|------|-----|------|
| `WASM_MAX_MODULE_SIZE` | 128 KB | 单个 WASM 二进制上限 |
| `WASM_STACK_SIZE` | 8 KB | WASM 执行栈大小 |
| `WASM_ARENA_SIZE` | 160 KB | 每槽位 PSRAM 预分配 |
| `WASM_FRAME_BUDGET_US` | 10 ms | 默认每帧执行预算 |
| `WASM_MAX_EVENTS` | 16 | 每帧最大事件数 |

#### 3.3.3 魔数定义
```c
#define WASM_OUTPUT_MAGIC 0xC5110004  // WASM 输出包魔数
```

### 3.4 数据结构

#### 3.4.1 `wasm_event_t` - WASM 事件
```c
typedef struct __attribute__((packed)) {
    uint8_t event_type;   // 事件类型标识
    float   value;        // 事件值（浮点）
} wasm_event_t;
```
- 5 字节紧凑格式（1 byte type + 4 bytes float）
- `__attribute__((packed))` 确保无填充

#### 3.4.2 `wasm_output_pkt_t` - 输出数据包
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;                    // 0xC5110004
    uint8_t  node_id;                  // ESP32 节点 ID
    uint8_t  module_id;                // 模块槽位索引
    uint16_t event_count;              // 事件数量
    wasm_event_t events[WASM_MAX_EVENTS];  // 事件数组
} wasm_output_pkt_t;
```
- 紧凑二进制格式，适合 UDP 传输
- 头部 8 字节 + 最多 80 字节事件数据

#### 3.4.3 `wasm_module_state_t` - 模块状态
```c
typedef enum {
    WASM_MODULE_EMPTY = 0,   // 槽位空闲
    WASM_MODULE_LOADED,      // 已加载，未启动
    WASM_MODULE_RUNNING,     // 运行中
    WASM_MODULE_STOPPED,     // 已停止
    WASM_MODULE_ERROR,       // 错误状态
} wasm_module_state_t;
```

#### 3.4.4 `wasm_module_info_t` - 模块信息
```c
typedef struct {
    uint8_t             id;                // 槽位索引
    wasm_module_state_t state;             // 当前状态
    uint32_t            binary_size;       // WASM 大小
    uint32_t            frame_count;       // 处理帧数
    uint32_t            event_count;       // 事件总数
    uint32_t            error_count;       // 错误次数
    uint32_t            total_us;          // 累计执行时间
    uint32_t            max_us;            // 最大单帧时间
    uint32_t            budget_faults;     // 预算超限次数
    char                module_name[32];   // 模块名称（RVF）
    uint32_t            capabilities;      // 能力标志
    uint32_t            manifest_budget_us;// 清单预算覆盖
} wasm_module_info_t;
```

### 3.5 API 详细说明

#### 3.5.1 生命周期管理

```c
// 初始化运行时
esp_err_t wasm_runtime_init(void);

// 加载 WASM 二进制到空闲槽位
esp_err_t wasm_runtime_load(const uint8_t *wasm_data, uint32_t wasm_len,
                            uint8_t *module_id);

// 启动已加载模块（调用 on_init）
esp_err_t wasm_runtime_start(uint8_t module_id);

// 停止运行中的模块
esp_err_t wasm_runtime_stop(uint8_t module_id);

// 卸载模块并释放资源
esp_err_t wasm_runtime_unload(uint8_t module_id);
```

#### 3.5.2 执行回调

```c
// 每 CSI 帧调用（Core 1 DSP 上下文）
void wasm_runtime_on_frame(const float *phases, const float *amplitudes,
                           const float *variances, uint16_t n_sc,
                           const edge_vitals_pkt_t *vitals);

// 定时器回调（由 main.c 的 esp_timer 触发）
void wasm_runtime_on_timer(void);
```

#### 3.5.3 信息查询与配置

```c
// 获取所有槽位信息
void wasm_runtime_get_info(wasm_module_info_t *info, uint8_t *count);

// 应用 RVF 清单元数据
esp_err_t wasm_runtime_set_manifest(uint8_t module_id, const char *module_name,
                                     uint32_t capabilities, uint32_t max_frame_us);
```

---

## 4. 关键代码路径与文件引用

### 4.1 本文件结构
```
wasm_runtime.h
├── 文件头注释 (行 1-27)
│   └── Host API 完整列表和模块生命周期说明
├── 头文件保护 (行 29-30, 187)
├── 依赖包含 (行 32-35)
├── 配置常量 (行 37-48)
│   ├── WASM_MAX_MODULES
│   ├── WASM_MAX_MODULE_SIZE
│   ├── WASM_STACK_SIZE
│   ├── WASM_OUTPUT_MAGIC
│   └── WASM_MAX_EVENTS
├── 数据结构 (行 49-98)
│   ├── wasm_event_t
│   ├── wasm_output_pkt_t
│   ├── wasm_module_state_t
│   ├── WASM_FRAME_BUDGET_US
│   ├── WASM_ARENA_SIZE
│   └── wasm_module_info_t
└── API 声明 (行 100-185)
    ├── wasm_runtime_init()
    ├── wasm_runtime_load()
    ├── wasm_runtime_start()
    ├── wasm_runtime_stop()
    ├── wasm_runtime_unload()
    ├── wasm_runtime_on_frame()
    ├── wasm_runtime_on_timer()
    ├── wasm_runtime_get_info()
    └── wasm_runtime_set_manifest()
```

### 4.2 引用本文件的模块

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `wasm_runtime.c` | `#include "wasm_runtime.h"` | 实现声明的 API |
| `main.c` | 间接引用 | 初始化和定时器设置 |
| `wasm_upload.c` | 行 24 | 模块上传和管理 HTTP 接口 |
| `edge_processing.c` | 推测引用 | 帧回调触发 |

### 4.3 与实现文件的对应关系

| 头文件声明 | 实现文件位置 | 行号 |
|------------|--------------|------|
| `wasm_runtime_init()` | `wasm_runtime.c` | 行 406-440 |
| `wasm_runtime_load()` | `wasm_runtime.c` | 行 442-561 |
| `wasm_runtime_start()` | `wasm_runtime.c` | 行 563-592 |
| `wasm_runtime_stop()` | `wasm_runtime.c` | 行 594-613 |
| `wasm_runtime_unload()` | `wasm_runtime.c` | 行 615-644 |
| `wasm_runtime_on_frame()` | `wasm_runtime.c` | 行 646-724 |
| `wasm_runtime_on_timer()` | `wasm_runtime.c` | 行 726-747 |
| `wasm_runtime_get_info()` | `wasm_runtime.c` | 行 749-772 |
| `wasm_runtime_set_manifest()` | `wasm_runtime.c` | 行 774-800 |

### 4.4 与 edge_processing.h 的依赖关系
```c
#include "edge_processing.h"
```
依赖内容：
- `edge_vitals_pkt_t` 结构体
- `EDGE_PHASE_HISTORY_LEN` 常量

---

## 5. 依赖与外部交互

### 5.1 标准库依赖
```c
#include <stdint.h>   // uint8_t, uint16_t, uint32_t
#include <stdbool.h>  // bool
```

### 5.2 ESP-IDF 依赖
```c
#include "esp_err.h"          // esp_err_t
#include "edge_processing.h"  // edge_vitals_pkt_t
```

### 5.3 Kconfig 配置
| 配置项 | 用途 | 默认值 |
|--------|------|--------|
| `CONFIG_WASM_MAX_MODULES` | 最大并发模块数 | 4 |
| `CONFIG_WASM_FRAME_BUDGET_US` | 每帧执行预算 | 10000 (10ms) |
| `CONFIG_WASM_TIMER_INTERVAL_MS` | on_timer 间隔 | 1000 (1s) |

### 5.4 与 RVF 解析器的集成
通过 `rvf_parser.h` 使用的能力标志（在实现中检查）：
```c
#define RVF_CAP_READ_PHASE     (1 << 0)
#define RVF_CAP_READ_AMPLITUDE (1 << 1)
#define RVF_CAP_READ_VARIANCE  (1 << 2)
#define RVF_CAP_READ_VITALS    (1 << 3)
#define RVF_CAP_READ_HISTORY   (1 << 4)
#define RVF_CAP_EMIT_EVENTS    (1 << 5)
#define RVF_CAP_LOG            (1 << 6)
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 无返回值检查 | `on_frame` 返回 void | 错误在内部处理，模块可进入 ERROR 状态 |
| 指针有效性 | Host API 依赖全局指针 | 实现中检查 NULL |
| 并发访问 | `get_info` 无锁保护 | 实现使用互斥锁 |
| 内存对齐 | packed 结构体可能不对齐 | 使用 `__attribute__((packed))` 确保紧凑 |

### 6.2 边界条件

| 边界 | 预期行为 |
|------|----------|
| `module_id >= WASM_MAX_MODULES` | 返回 `ESP_ERR_INVALID_ARG` |
| `wasm_data = NULL` | 返回 `ESP_ERR_INVALID_ARG` |
| `wasm_len = 0` | 返回 `ESP_ERR_INVALID_ARG` |
| `wasm_len > 128KB` | 返回 `ESP_ERR_INVALID_SIZE` |
| 槽位已满 | 返回 `ESP_ERR_NO_MEM` |
| 状态不匹配 | 返回 `ESP_ERR_INVALID_STATE` |

### 6.3 改进建议

#### 6.3.1 接口增强
1. **添加批量操作接口**
   ```c
   esp_err_t wasm_runtime_start_all(void);
   esp_err_t wasm_runtime_stop_all(void);
   esp_err_t wasm_runtime_unload_all(void);
   ```

2. **添加调试接口**
   ```c
   esp_err_t wasm_runtime_get_stack_trace(uint8_t module_id, char *buf, size_t len);
   ```

3. **添加内存查询接口**
   ```c
   esp_err_t wasm_runtime_get_memory_usage(uint8_t module_id, 
                                            size_t *used, size_t *total);
   ```

#### 6.3.2 数据结构改进
1. **扩展事件类型**
   ```c
   #define WASM_MAX_EVENTS 32  // 当前为 16
   ```

2. **添加更多统计字段**
   ```c
   typedef struct {
       // ... 现有字段 ...
       uint32_t p95_us;       // P95 执行时间
       uint32_t p99_us;       // P99 执行时间
       uint32_t syscall_count;// Host API 调用次数
   } wasm_module_info_t;
   ```

### 6.4 兼容性考虑

| 方面 | 当前状态 | 建议 |
|------|----------|------|
| C 标准 | C99 | 保持兼容 |
| ESP-IDF 版本 | v5.x | 测试 v4.x 兼容性 |
| WASM 标准 | WASM MVP | 考虑 WASM 2.0 特性 |
| Host API 版本 | V1 | 预留版本扩展空间 |

---

## 7. 使用示例

### 7.1 完整模块生命周期
```c
#include "wasm_runtime.h"

void wasm_example() {
    // 1. 初始化运行时
    esp_err_t ret = wasm_runtime_init();
    if (ret != ESP_OK) {
        ESP_LOGE("wasm", "Init failed");
        return;
    }
    
    // 2. 加载模块
    uint8_t module_id;
    ret = wasm_runtime_load(wasm_binary, wasm_size, &module_id);
    if (ret != ESP_OK) {
        ESP_LOGE("wasm", "Load failed");
        return;
    }
    
    // 3. 应用清单（可选，RVF 格式）
    wasm_runtime_set_manifest(module_id, "presence_detector",
                               RVF_CAP_READ_VITALS | RVF_CAP_EMIT_EVENTS,
                               5000);  // 5ms 预算
    
    // 4. 启动模块
    ret = wasm_runtime_start(module_id);
    if (ret != ESP_OK) {
        ESP_LOGE("wasm", "Start failed");
        return;
    }
    
    // 5. 查询信息
    wasm_module_info_t info[WASM_MAX_MODULES];
    uint8_t count;
    wasm_runtime_get_info(info, &count);
    ESP_LOGI("wasm", "Module %d: state=%d, frames=%lu",
             info[module_id].id, info[module_id].state,
             info[module_id].frame_count);
    
    // 6. 停止和卸载
    wasm_runtime_stop(module_id);
    wasm_runtime_unload(module_id);
}
```

### 7.2 帧处理集成
```c
// 在 edge_processing.c 的帧处理中
void process_frame(...) {
    // ... Tier 2 DSP 处理 ...
    
    // 调用 WASM 运行时
    wasm_runtime_on_frame(phases, amplitudes, variances, 
                          n_subcarriers, &vitals);
}
```

---

## 8. 相关文档

- **ADR-040**: WASM 可编程传感运行时架构
- **wasm_runtime.c**: 实现文件
- **wasm_upload.h/c**: WASM 模块上传 HTTP 接口
- **rvf_parser.h**: RVF 容器格式和能力标志
- **edge_processing.h**: 生命体征数据结构
- **WASM3 文档**: https://github.com/wasm3/wasm3
