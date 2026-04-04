# wasm_runtime.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.h` 是 ESP32 CSI 节点中 **WASM 可编程感知运行时模块的公共接口头文件**（ADR-040 Tier 3）。它定义了 WASM 模块生命周期管理、Host API 接口、数据结构和配置常量，是连接上层应用与底层 WASM3 解释器的契约层。

### 1.2 设计原则
- **模块化配置**: 通过 Kconfig 或编译时宏定义关键参数
- **状态机清晰**: 5 种模块状态，生命周期管理明确
- **资源受限友好**: 固定内存分配，避免运行时碎片
- **可观测性**: 详细的模块信息统计接口

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            软件分层架构                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Application Layer (main.c, wasm_upload.c, edge_processing.c)              │
│                              │                                               │
│                              ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    wasm_runtime.h (本文件 - 接口定义)                  │ │
│  │                                                                        │ │
│  │  - 配置常量 (WASM_MAX_MODULES, WASM_FRAME_BUDGET_US, ...)             │ │
│  │  - 数据结构 (wasm_event_t, wasm_output_pkt_t, wasm_module_info_t)     │ │
│  │  - 生命周期 API (init/load/start/stop/unload)                         │ │
│  │  - 执行入口 (on_frame, on_timer)                                      │ │
│  │  - 元数据 API (get_info, set_manifest)                                │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                              │                                               │
│                              ▼                                               │
│  Implementation Layer (wasm_runtime.c)                                      │
│                              │                                               │
│                              ▼                                               │
│  WASM3 Interpreter + ESP-IDF                                                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心数据结构

| 结构/常量 | 目的 | 说明 |
|-----------|------|------|
| `WASM_MAX_MODULES` | 最大并发模块数 | 默认 4，可配置 1-8 |
| `WASM_MAX_MODULE_SIZE` | 模块大小限制 | 128KB，防止内存耗尽 |
| `WASM_STACK_SIZE` | WASM 执行栈 | 8KB，平衡深度和内存 |
| `WASM_FRAME_BUDGET_US` | 每帧执行预算 | 默认 10ms，防止 CPU 饥饿 |
| `WASM_ARENA_SIZE` | 每槽位内存 | 160KB PSRAM 预分配 |
| `wasm_event_t` | 事件结构 | 5 字节（u8 type + f32 value） |
| `wasm_output_pkt_t` | 输出包 | Magic + node_id + module_id + events |
| `wasm_module_info_t` | 模块信息 | 运行时统计和诊断 |

### 2.2 模块状态机

```c
typedef enum {
    WASM_MODULE_EMPTY = 0,   // 槽位空闲
    WASM_MODULE_LOADED,      // 已加载，未启动
    WASM_MODULE_RUNNING,     // 运行中
    WASM_MODULE_STOPPED,     // 已停止，内存保留
    WASM_MODULE_ERROR,       // 错误状态
} wasm_module_state_t;
```

### 2.3 Host API 命名空间

WASM 模块通过 `csi` 命名空间访问宿主功能：

```wat
;; WebAssembly 导入示例
(import "csi" "csi_get_phase" (func $get_phase (param i32) (result f32)))
(import "csi" "csi_emit_event" (func $emit_event (param i32 f32)))
(import "csi" "csi_log" (func $log (param i32 i32)))
```

---

## 3. 具体技术实现

### 3.1 配置系统

```c
// 模块数量配置（Kconfig 或默认值）
#ifdef CONFIG_WASM_MAX_MODULES
#define WASM_MAX_MODULES CONFIG_WASM_MAX_MODULES
#else
#define WASM_MAX_MODULES 4
#endif

// 执行预算配置
#ifdef CONFIG_WASM_FRAME_BUDGET_US
#define WASM_FRAME_BUDGET_US CONFIG_WASM_FRAME_BUDGET_US
#else
#define WASM_FRAME_BUDGET_US 10000  // 10ms
#endif

// 固定常量
#define WASM_MAX_MODULE_SIZE (128 * 1024)   // 128 KB
#define WASM_STACK_SIZE      (8 * 1024)     // 8 KB
#define WASM_OUTPUT_MAGIC    0xC5110004     // 输出包魔数
#define WASM_MAX_EVENTS      16             // 每帧最大事件数
#define WASM_ARENA_SIZE      (160 * 1024)   // 160 KB/槽位
```

### 3.2 数据结构详解

#### 3.2.1 事件结构（5 字节，packed）
```c
typedef struct __attribute__((packed)) {
    uint8_t event_type;   // 事件类型（应用定义）
    float   value;        // 事件值
} wasm_event_t;
```

#### 3.2.2 输出包结构（变长，packed）
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;                    // 0xC5110004
    uint8_t  node_id;                  // ESP32 节点 ID
    uint8_t  module_id;                // 模块槽位索引
    uint16_t event_count;              // 事件数量
    wasm_event_t events[WASM_MAX_EVENTS];  // 事件数组
} wasm_output_pkt_t;

// 实际发送大小: 8 + event_count * 5 字节
```

#### 3.2.3 模块信息结构（诊断用）
```c
typedef struct {
    uint8_t             id;                // 槽位索引
    wasm_module_state_t state;             // 当前状态
    uint32_t            binary_size;       // WASM 二进制大小
    uint32_t            frame_count;       // 处理帧数
    uint32_t            event_count;       // 事件总数
    uint32_t            error_count;       // 错误次数
    uint32_t            total_us;          // 累计执行时间
    uint32_t            max_us;            // 最坏情况单帧
    uint32_t            budget_faults;     // 预算超限次数
    char                module_name[32];   // RVF 模块名称
    uint32_t            capabilities;      // 能力位掩码
    uint32_t            manifest_budget_us; // 自定义预算
} wasm_module_info_t;
```

### 3.3 API 接口

```c
// 生命周期管理
esp_err_t wasm_runtime_init(void);
esp_err_t wasm_runtime_load(const uint8_t *wasm_data, uint32_t wasm_len,
                            uint8_t *module_id);
esp_err_t wasm_runtime_start(uint8_t module_id);
esp_err_t wasm_runtime_stop(uint8_t module_id);
esp_err_t wasm_runtime_unload(uint8_t module_id);

// 执行入口（由系统调用）
void wasm_runtime_on_frame(const float *phases, const float *amplitudes,
                           const float *variances, uint16_t n_sc,
                           const edge_vitals_pkt_t *vitals);
void wasm_runtime_on_timer(void);

// 元数据与诊断
void wasm_runtime_get_info(wasm_module_info_t *info, uint8_t *count);
esp_err_t wasm_runtime_set_manifest(uint8_t module_id, const char *module_name,
                                     uint32_t capabilities, uint32_t max_frame_us);
```

---

## 4. 关键代码路径与文件引用

### 4.1 包含关系图

```
wasm_runtime.h
    │
    ├── <stdint.h>           // 标准整数类型
    ├── <stdbool.h>          // bool 类型
    ├── "esp_err.h"          // ESP-IDF 错误码
    ├── "edge_processing.h"  // edge_vitals_pkt_t
    │
    └── 被以下文件包含:
        ├── wasm_runtime.c       // 实现文件
        ├── wasm_upload.c        // HTTP 管理端点
        ├── main.c               // 系统初始化
        └── edge_processing.c    // 帧执行调用
```

### 4.2 使用示例

#### 4.2.1 系统初始化
```c
// main.c
#include "wasm_runtime.h"

void app_main(void) {
    // 初始化 WASM 运行时
    esp_err_t ret = wasm_runtime_init();
    if (ret != ESP_OK) {
        ESP_LOGW(TAG, "WASM runtime init failed: %s", esp_err_to_name(ret));
    } else {
        // 注册 HTTP 上传端点
        wasm_upload_register(ota_server);
        
        // 启动定时器（1 秒间隔）
        esp_timer_create_args_t timer_args = {
            .callback = (void (*)(void *))wasm_runtime_on_timer,
            .arg = NULL,
            .dispatch_method = ESP_TIMER_TASK,
            .name = "wasm_timer",
        };
        esp_timer_create(&timer_args, &s_wasm_timer);
        esp_timer_start_periodic(s_wasm_timer, 1000000ULL);  // 1s
    }
}
```

#### 4.2.2 帧执行调用
```c
// edge_processing.c
#include "wasm_runtime.h"

void dsp_task(void *arg) {
    while (1) {
        // 处理 CSI 帧...
        float phases[128], amplitudes[128], variances[128];
        edge_vitals_pkt_t vitals;
        
        process_frame(&phases, &amplitudes, &variances, &vitals);
        
        // 调用 WASM 模块的 on_frame
        wasm_runtime_on_frame(phases, amplitudes, variances, 
                              n_subcarriers, &vitals);
    }
}
```

#### 4.2.3 模块管理
```c
// wasm_upload.c（HTTP 处理器）
#include "wasm_runtime.h"

esp_err_t handle_upload(httpd_req_t *req) {
    uint8_t *wasm_data = receive_body(req, &len);
    uint8_t module_id;
    
    // 加载 WASM 模块
    esp_err_t err = wasm_runtime_load(wasm_data, len, &module_id);
    if (err != ESP_OK) {
        return ESP_FAIL;
    }
    
    // 应用 RVF manifest
    wasm_runtime_set_manifest(module_id, name, caps, budget);
    
    // 启动模块
    wasm_runtime_start(module_id);
    
    return ESP_OK;
}
```

#### 4.2.4 诊断查询
```c
// 监控任务
void wasm_monitor_task(void *arg) {
    while (1) {
        vTaskDelay(pdMS_TO_TICKS(30000));  // 每 30 秒
        
        wasm_module_info_t info[WASM_MAX_MODULES];
        uint8_t count;
        wasm_runtime_get_info(info, &count);
        
        for (int i = 0; i < WASM_MAX_MODULES; i++) {
            if (info[i].state != WASM_MODULE_EMPTY) {
                ESP_LOGI(TAG, "WASM[%d]: state=%d, frames=%lu, errors=%lu, "
                         "mean_us=%lu, max_us=%lu",
                         info[i].id, info[i].state,
                         info[i].frame_count, info[i].error_count,
                         info[i].frame_count > 0 ? 
                             info[i].total_us / info[i].frame_count : 0,
                         info[i].max_us);
            }
        }
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

| 头文件 | 来源 | 用途 |
|--------|------|------|
| `<stdint.h>` | C 标准库 | 固定宽度整数 |
| `<stdbool.h>` | C 标准库 | bool 类型 |
| `esp_err.h` | ESP-IDF | `esp_err_t` 错误码 |
| `edge_processing.h` | 本地 | `edge_vitals_pkt_t` 结构体 |

### 5.2 模块间依赖

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            模块依赖图                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    wasm_runtime.h                                      │ │
│  │              (本文件 - 接口定义)                                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│           ▲              ▲              ▲              ▲                    │
│           │              │              │              │                    │
│  ┌────────┴──────┐ ┌─────┴──────┐ ┌─────┴──────┐ ┌─────┴──────┐            │
│  │ wasm_runtime.c│ │wasm_upload.│ │   main.c   │ │edge_process│            │
│  │  (实现)       │ │     c      │ │  (初始化)   │ │   ing.c    │            │
│  └───────────────┘ └────────────┘ └────────────┘ └────────────┘            │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    edge_processing.h                                   │ │
│  │              (edge_vitals_pkt_t 定义)                                  │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.3 配置系统集成

```c
// sdkconfig 配置项
CONFIG_WASM_ENABLE=y                    // 启用 WASM 支持
CONFIG_WASM_MAX_MODULES=4               // 最大模块数
CONFIG_WASM_FRAME_BUDGET_US=10000       // 每帧预算（微秒）
CONFIG_WASM_TIMER_INTERVAL_MS=1000      // on_timer 间隔（毫秒）

// 代码中的条件编译
#if defined(CONFIG_WASM_ENABLE) && defined(WASM3_AVAILABLE)
    // WASM 功能实现
#else
    // 空桩函数（无操作）
#endif
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 描述 | 建议 |
|------|------|------|
| 固定事件数量 | `WASM_MAX_EVENTS=16` 可能不足 | 考虑可配置或动态分配 |
| 无模块依赖管理 | 模块间无法声明依赖关系 | 添加依赖解析和加载顺序控制 |
| 缺少热更新 | 更新模块需先卸载再加载 | 支持原子替换（双缓冲） |

### 6.2 边界条件

1. **模块数量**: 编译时确定，运行时不可更改
2. **模块大小**: 128KB 硬限制，包含代码和数据
3. **栈深度**: 8KB，深层递归可能导致溢出
4. **事件类型**: uint8_t，最多 256 种事件类型
5. **执行预算**: 10ms 默认，最小建议 1ms

### 6.3 改进建议

#### 6.3.1 API 增强
```c
// 建议添加：批量操作
esp_err_t wasm_runtime_start_all(void);
esp_err_t wasm_runtime_stop_all(void);

// 建议添加：模块间通信
esp_err_t wasm_runtime_send_message(uint8_t target_id, 
                                     uint32_t msg_type, 
                                     const void *data, 
                                     size_t len);

// 建议添加：持久化存储
esp_err_t wasm_runtime_persist_data(uint8_t module_id, 
                                     const void *data, 
                                     size_t len);
```

#### 6.3.2 配置扩展
```c
// 建议添加：运行时模块数配置
#ifndef CONFIG_WASM_MAX_MODULES
#define WASM_MAX_MODULES 4
#else
#define WASM_MAX_MODULES CONFIG_WASM_MAX_MODULES
#endif

// 建议添加：模块优先级
#define WASM_MAX_PRIORITY 3

typedef struct {
    // ... 现有字段 ...
    uint8_t priority;  // 0-3，高优先级模块先执行
} wasm_module_info_t;
```

---

## 7. 相关文档

- **ADR-040**: WASM Programmable Sensing 架构决策
- **wasm_runtime.c**: 实现文件
- **edge_processing.h**: 生命体征数据结构
- **rvf_parser.h**: RVF 容器格式
- **WASM3 文档**: https://github.com/wasm3/wasm3

---

## 8. 总结

`wasm_runtime.h` 是一个设计良好的模块接口头文件，它成功地将 WASM3 解释器的复杂性封装起来，为 ESP32 CSI 节点提供了热加载感知算法的能力。通过清晰的模块生命周期管理、细粒度的能力权限控制和详细的运行时统计，它为边缘智能应用提供了强大的扩展能力。

主要特点：
- ✅ 清晰的模块状态机（5 种状态）
- ✅ 可配置的内存和性能参数
- ✅ 详细的运行时诊断接口
- ✅ 与 edge_processing 紧密集成
- ⚠️ 固定模块数量限制灵活性
- ⚠️ 缺少模块间通信机制
