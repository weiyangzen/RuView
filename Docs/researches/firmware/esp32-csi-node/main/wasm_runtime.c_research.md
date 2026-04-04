# wasm_runtime.c 深度研究文档

## 1. 场景与职责

### 1.1 定位
`wasm_runtime.c` 是 ESP32 CSI 节点固件中的 **WASM3 运行时模块**（ADR-040 Tier 3），负责管理可热加载的传感算法模块。它允许在设备上动态加载、执行 WebAssembly 模块，实现边缘计算的扩展性和灵活性。

### 1.2 核心职责
- **模块生命周期管理**：加载、启动、停止、卸载 WASM 模块
- **WASM3 运行时集成**：管理 WASM3 环境、运行时实例
- **Host API 提供**：向 WASM 模块暴露 CSI 数据访问接口（相位、幅度、生命体征等）
- **执行预算控制**：监控每帧执行时间，防止 WASM 模块占用过多 CPU
- **事件输出**：收集 WASM 模块产生的事件并通过 UDP 发送

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────────┐
│                         RuView System Architecture                       │
├─────────────────────────────────────────────────────────────────────────┤
│  Tier 3: Programmable Sensing (WASM)                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    wasm_runtime.c (本模块)                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │   │
│  │  │ WASM Slot 0 │  │ WASM Slot 1 │  │ WASM Slot 2 │  ...        │   │
│  │  │  Module A   │  │  Module B   │  │   Empty     │             │   │
│  │  └──────┬──────┘  └──────┬──────┘  └─────────────┘             │   │
│  │         │                │                                      │   │
│  │         └────────────────┴──▶ Host API (csi_* functions)        │   │
│  │                              ◄─── WASM3 Runtime                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                           ▲                                             │
│                           │ on_frame() / on_timer()                     │
├───────────────────────────┼─────────────────────────────────────────────┤
│  Tier 2: Edge Processing  │                                             │
│  ┌────────────────────────┴─────────────────────────────────────────┐  │
│  │                    edge_processing.c                              │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │  │
│  │  │   Phases    │  │  Amplitudes │  │   Vitals    │              │  │
│  │  │   (float*)  │  │   (float*)  │  │  (struct)   │              │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘              │  │
│  └─────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

## 2. 功能点目的

### 2.1 功能矩阵

| 功能 | 目的 | 调用时机 |
|------|------|----------|
| `wasm_runtime_init()` | 初始化 WASM3 环境，分配模块槽位 | 系统启动 |
| `wasm_runtime_load()` | 加载 WASM 二进制到空闲槽位 | HTTP 上传后 |
| `wasm_runtime_start()` | 启动模块，调用 `on_init()` | 加载后或手动启动 |
| `wasm_runtime_stop()` | 停止模块执行 | 手动停止或错误 |
| `wasm_runtime_unload()` | 卸载模块，释放资源 | 删除模块时 |
| `wasm_runtime_on_frame()` | 每帧调用所有运行中模块的 `on_frame()` | 每 CSI 帧 (~20Hz) |
| `wasm_runtime_on_timer()` | 定时调用所有运行中模块的 `on_timer()` | 每秒 |
| `wasm_runtime_get_info()` | 获取模块统计信息 | 状态查询 |
| `wasm_runtime_set_manifest()` | 应用 RVF 清单元数据 | 加载 RVF 后 |

### 2.2 Host API 功能
向 WASM 模块暴露的 CSI 数据访问接口：

| 函数 | 命名空间 | 功能 | 能力标志 |
|------|----------|------|----------|
| `csi_get_phase(i)` | csi | 获取第 i 个子载波的相位 | RVF_CAP_READ_PHASE |
| `csi_get_amplitude(i)` | csi | 获取第 i 个子载波的幅度 | RVF_CAP_READ_AMPLITUDE |
| `csi_get_variance(i)` | csi | 获取第 i 个子载波的方差 | RVF_CAP_READ_VARIANCE |
| `csi_get_bpm_breathing()` | csi | 获取呼吸率 | RVF_CAP_READ_VITALS |
| `csi_get_bpm_heartrate()` | csi | 获取心率 | RVF_CAP_READ_VITALS |
| `csi_get_presence()` | csi | 检测人体存在 | RVF_CAP_READ_VITALS |
| `csi_get_motion_energy()` | csi | 获取运动能量 | RVF_CAP_READ_VITALS |
| `csi_get_n_persons()` | csi | 获取检测人数 | RVF_CAP_READ_VITALS |
| `csi_get_timestamp()` | csi | 获取时间戳 (ms) | 无限制 |
| `csi_emit_event(type, value)` | csi | 发送事件 | RVF_CAP_EMIT_EVENTS |
| `csi_log(ptr, len)` | csi | 日志输出 | RVF_CAP_LOG |
| `csi_get_phase_history(buf, max_len)` | csi | 获取相位历史 | RVF_CAP_READ_HISTORY |

### 2.3 执行预算控制
防止 WASM 模块占用过多 CPU 时间：
- **默认预算**：每帧 10ms (`WASM_FRAME_BUDGET_US = 10000`)
- **清单覆盖**：RVF 清单可指定 `max_frame_us` 覆盖默认值
- **故障阈值**：连续 10 次超时将停止模块
- **恢复机制**：单帧执行时间 < 预算/2 时重置故障计数

## 3. 具体技术实现

### 3.1 关键数据结构

```c
/* 模块槽位状态 */
typedef enum {
    WASM_MODULE_EMPTY = 0,   // 空闲
    WASM_MODULE_LOADED,      // 已加载，未启动
    WASM_MODULE_RUNNING,     // 运行中
    WASM_MODULE_STOPPED,     // 已停止
    WASM_MODULE_ERROR,       // 错误状态
} wasm_module_state_t;

/* 模块槽位（内部结构） */
typedef struct {
    wasm_module_state_t state;
    uint8_t            *binary;       // WASM 二进制数据指针
    uint32_t            binary_size;
    uint8_t            *arena;        // PSRAM 预分配区域
    
    // WASM3 对象
    IM3Runtime          runtime;      // WASM3 运行时实例
    IM3Module           module;       // WASM 模块
    IM3Function         fn_on_init;   // on_init 导出函数
    IM3Function         fn_on_frame;  // on_frame 导出函数
    IM3Function         fn_on_timer;  // on_timer 导出函数
    
    // 统计计数器
    uint32_t            frame_count;  // 处理帧数
    uint32_t            event_count;  // 事件数
    uint32_t            error_count;  // 错误数
    uint32_t            total_us;     // 累计执行时间
    uint32_t            max_us;       // 最坏情况执行时间
    uint32_t            budget_faults;// 预算超限次数
    
    // 事件缓冲区
    wasm_event_t        events[WASM_MAX_EVENTS];  // 每帧最多 16 个事件
    uint8_t             n_events;
    
    // RVF 清单元数据
    char                module_name[32];
    uint32_t            capabilities;     // 能力标志位
    uint32_t            manifest_budget_us; // 清单指定预算
    
    // Dead-band 滤波
    float               last_emitted[WASM_MAX_EVENTS];
    bool                has_emitted[WASM_MAX_EVENTS];
} wasm_slot_t;

/* 全局状态 */
static IM3Environment s_env;                    // WASM3 环境
static wasm_slot_t    s_slots[WASM_MAX_MODULES]; // 模块槽位数组
static SemaphoreHandle_t s_mutex;               // 互斥锁

/* 当前帧上下文（Host API 使用） */
static const float *s_cur_phases;       // 当前相位数组
static const float *s_cur_amplitudes;   // 当前幅度数组
static const float *s_cur_variances;    // 当前方差数组
static uint16_t     s_cur_n_sc;         // 子载波数量
static const edge_vitals_pkt_t *s_cur_vitals;  // 当前 vitals
static uint8_t      s_cur_slot_id;      // 当前执行的槽位 ID
```

### 3.2 核心流程

#### 3.2.1 初始化流程
```
wasm_runtime_init()
├── xSemaphoreCreateMutex()          // 创建互斥锁
├── m3_NewEnvironment()              // 创建 WASM3 环境
├── 遍历所有槽位 (WASM_MAX_MODULES)
│   ├── state = WASM_MODULE_EMPTY
│   └── heap_caps_malloc(WASM_ARENA_SIZE, MALLOC_CAP_SPIRAM)
│       └── PSRAM 预分配 160KB 每槽位
└── 日志输出配置信息
```

#### 3.2.2 模块加载流程
```
wasm_runtime_load(wasm_data, wasm_len, module_id)
├── 参数校验（非空、大小限制）
├── xSemaphoreTake(s_mutex)
├── 查找空闲槽位
│   └── 遍历 s_slots 找 state == WASM_MODULE_EMPTY
├── 内存分配
│   ├── 优先使用预分配 arena（PSRAM）
│   └── 失败则动态分配 heap
├── 复制 WASM 二进制
├── m3_NewRuntime()                  // 创建运行时
├── m3_ParseModule()                 // 解析模块
├── m3_LoadModule()                  // 加载模块
├── link_host_api()                  // 链接 Host API
│   └── m3_LinkRawFunction() 为每个 csi_* 函数
├── m3_FindFunction()                // 查找生命周期函数
│   ├── fn_on_init
│   ├── fn_on_frame
│   └── fn_on_timer
├── state = WASM_MODULE_LOADED
├── xSemaphoreGive(s_mutex)
└── 返回 module_id
```

#### 3.2.3 帧执行流程
```
wasm_runtime_on_frame(phases, amplitudes, variances, n_sc, vitals)
├── 设置当前帧上下文
│   ├── s_cur_phases = phases
│   ├── s_cur_amplitudes = amplitudes
│   ├── s_cur_variances = variances
│   ├── s_cur_n_sc = n_sc
│   └── s_cur_vitals = vitals
│
├── 遍历所有槽位
│   └── 如果 state == WASM_MODULE_RUNNING 且 fn_on_frame != NULL
│       ├── s_cur_slot_id = i
│       ├── slot->n_events = 0
│       ├── t_start = esp_timer_get_time()
│       ├── m3_CallV(fn_on_frame, n_sc)  // 执行 WASM
│       ├── t_elapsed = esp_timer_get_time() - t_start
│       │
│       ├── 如果执行出错
│       │   ├── error_count++
│       │   ├── 如果 error_count >= 100
│       │   │   └── state = WASM_MODULE_ERROR
│       │   └── continue
│       │
│       ├── 更新统计
│       │   ├── frame_count++
│       │   ├── total_us += elapsed
│       │   └── max_us = max(max_us, elapsed)
│       │
│       ├── 预算检查
│       │   ├── budget = manifest_budget_us || WASM_FRAME_BUDGET_US
│       │   ├── 如果 elapsed > budget
│       │   │   ├── budget_faults++
│       │   │   └── 如果 budget_faults >= 10
│       │   │       └── state = WASM_MODULE_ERROR
│       │   └── 否则如果 elapsed < budget/2
│       │       └── budget_faults = 0  // 恢复
│       │
│       └── 如果有事件
│           └── send_wasm_output(i)    // UDP 发送
│
└── 清除当前帧上下文（设为 NULL）
```

#### 3.2.4 事件输出流程（Dead-band 滤波）
```
send_wasm_output(slot_id)
├── 遍历 slot->events
│   └── Dead-band 滤波
│       ├── 如果该事件类型之前发送过
│       │   └── 计算变化率 |delta| / |previous|
│       │       └── 如果 < 5%，跳过（抑制）
│       └── 通过滤波
│           ├── last_emitted[et] = val
│           ├── has_emitted[et] = true
│           └── 加入 filtered 数组
│
├── 构建 wasm_output_pkt_t
│   ├── magic = WASM_OUTPUT_MAGIC (0xC5110004)
│   ├── node_id = g_nvs_config.node_id
│   ├── module_id = slot_id
│   └── events[] = filtered
│
└── stream_sender_send(pkt, pkt_size)  // UDP 发送
```

### 3.3 Host API 实现示例

#### csi_get_phase（行 111-122）
```c
static m3ApiRawFunction(host_csi_get_phase)
{
    m3ApiReturnType(float);
    m3ApiGetArg(int32_t, subcarrier);
    
    float val = 0.0f;
    if (slot_has_cap(RVF_CAP_READ_PHASE) &&
        s_cur_phases && subcarrier >= 0 && subcarrier < (int32_t)s_cur_n_sc) {
        val = s_cur_phases[subcarrier];
    }
    m3ApiReturn(val);
}
```

#### csi_emit_event（行 208-226）
```c
static m3ApiRawFunction(host_csi_emit_event)
{
    m3ApiGetArg(int32_t, event_type);
    m3ApiGetArg(float, value);
    
    if (!slot_has_cap(RVF_CAP_EMIT_EVENTS)) {
        m3ApiSuccess();
    }
    
    wasm_slot_t *slot = &s_slots[s_cur_slot_id];
    if (slot->n_events < WASM_MAX_EVENTS) {
        slot->events[slot->n_events].event_type = (uint8_t)event_type;
        slot->events[slot->n_events].value = value;
        slot->n_events++;
        slot->event_count++;
    }
    
    m3ApiSuccess();
}
```

### 3.4 关键代码路径

#### 能力检查（行 101-105）
```c
static inline bool slot_has_cap(uint32_t cap)
{
    uint32_t caps = s_slots[s_cur_slot_id].capabilities;
    return (caps == 0) || ((caps & cap) != 0);
    // caps == 0 表示原始 WASM（无清单），授予所有能力
}
```

#### Host API 链接（行 294-336）
```c
static M3Result link_host_api(IM3Module module)
{
    M3Result r;
    const char *ns = "csi";
    
    r = m3_LinkRawFunction(module, ns, "csi_get_phase", "f(i)", host_csi_get_phase);
    if (r && strcmp(r, m3Err_functionLookupFailed) != 0) return r;
    // ... 链接其他函数
    
    // 注意：忽略 functionLookupFailed，因为 WASM 可能不需要所有函数
}
```

## 4. 关键代码路径与文件引用

### 4.1 文件内函数调用图
```
wasm_runtime_init()
├── xSemaphoreCreateMutex()
├── m3_NewEnvironment()
└── heap_caps_malloc() [PSRAM]

wasm_runtime_load(data, len, id)
├── xSemaphoreTake/Give()
├── m3_NewRuntime()
├── m3_ParseModule()
├── m3_LoadModule()
├── link_host_api()
│   └── m3_LinkRawFunction() [多次]
└── m3_FindFunction()

wasm_runtime_start(id)
├── xSemaphoreTake/Give()
└── m3_CallV(fn_on_init) [如果存在]

wasm_runtime_on_frame(phases, amps, vars, n_sc, vitals)
├── 设置全局上下文
├── m3_CallV(fn_on_frame)
├── 预算检查
└── send_wasm_output()
    └── stream_sender_send()

wasm_runtime_on_timer()
└── m3_CallV(fn_on_timer)
```

### 4.2 外部调用关系

#### 调用方（上游）
| 调用方 | 调用函数 | 场景 |
|--------|----------|------|
| `main.c` | `wasm_runtime_init()` | 系统启动 |
| `main.c` | `wasm_runtime_on_timer()` | 每秒定时调用 |
| `edge_processing.c` | `wasm_runtime_on_frame()` | 每 CSI 帧 |
| `wasm_upload.c` | `wasm_runtime_load/start/stop/unload()` | HTTP 管理 |
| `wasm_upload.c` | `wasm_runtime_set_manifest()` | RVF 加载后 |

#### 被调用方（下游）
| 被调用接口 | 所属库 | 用途 |
|------------|--------|------|
| `m3_*` | WASM3 | WASM 运行时 |
| `stream_sender_send()` | stream_sender | 事件输出 |
| `edge_get_phase_history()` | edge_processing | 相位历史访问 |
| `heap_caps_malloc()` | ESP-IDF Heap | PSRAM 分配 |
| `esp_timer_get_time()` | ESP-IDF | 时间测量 |

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "sdkconfig.h"            // Kconfig 配置
#include "wasm_runtime.h"         // 自身头文件
#include "nvs_config.h"           // g_nvs_config
#include "rvf_parser.h"           // RVF_CAP_* 常量
#include "stream_sender.h"        // UDP 发送
#include "edge_processing.h"      // edge_vitals_pkt_t

#include <string.h>
#include <math.h>
#include "freertos/FreeRTOS.h"
#include "freertos/semphr.h"
#include "esp_log.h"
#include "esp_timer.h"
#include "esp_heap_caps.h"

#include "wasm3.h"                // WASM3 核心
#include "m3_env.h"               // WASM3 环境
```

### 5.2 配置依赖（Kconfig）
| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `CONFIG_WASM_ENABLE` | 启用 WASM 支持 | y |
| `CONFIG_WASM_MAX_MODULES` | 最大模块数 | 4 |
| `CONFIG_WASM_FRAME_BUDGET_US` | 每帧预算 | 10000us |

### 5.3 条件编译
```c
#if defined(CONFIG_WASM_ENABLE) && defined(WASM3_AVAILABLE)
    // 完整实现
#else
    // No-op stubs（空实现）
#endif
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：WASM 模块崩溃影响系统
- **描述**：WASM3 运行时崩溃可能导致整个固件崩溃
- **缓解**：执行预算检查，连续超时停止模块
- **残余风险**：WASM 模块可能通过 Host API 访问越界数据

#### 风险 2：PSRAM 分配失败
- **描述**：如果 PSRAM 不足，arena 分配失败
- **缓解**：回退到普通 heap 分配
- **残余风险**：普通 heap 可能也不足

#### 风险 3：互斥锁竞争
- **描述**：`wasm_runtime_on_frame` 在 DSP 任务（Core 1）执行，而管理操作在 HTTP 任务（Core 0）
- **缓解**：使用互斥锁保护槽位访问
- **残余风险**：长时间持有锁可能影响实时性

#### 风险 4：Host API 边界检查
- **描述**：`csi_log` 函数访问 WASM 内存需要边界检查
- **缓解**：已检查 `ptr + len <= mem_size`
- **残余风险**：其他 Host API 没有内存访问（只读 CSI 数据）

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| `wasm_len > WASM_MAX_MODULE_SIZE` (128KB) | 返回 ESP_ERR_INVALID_SIZE | 合理 |
| `wasm_len > WASM_ARENA_SIZE` (160KB) | 返回 ESP_ERR_INVALID_SIZE | 合理 |
| 无空闲槽位 | 返回 ESP_ERR_NO_MEM | 合理 |
| WASM 解析失败 | 清理资源，返回错误 | 合理 |
| Host API 链接失败 | 清理资源，返回错误 | 合理 |
| on_init 失败 | 设置 ERROR 状态 | 合理 |
| 连续 100 次 on_frame 错误 | 停止模块 | 合理 |
| 连续 10 次预算超限 | 停止模块 | 合理 |

### 6.3 改进建议

#### 建议 1：添加 WASM 沙箱强化
```c
// 建议：限制 WASM 内存访问范围
// 使用 m3_SetMemoryLimit() 或自定义内存分配器
```

#### 建议 2：实现模块热更新
```c
// 建议添加
esp_err_t wasm_runtime_reload(uint8_t module_id, 
                               const uint8_t *wasm_data, 
                               uint32_t wasm_len);
// 原子替换模块，不丢失状态
```

#### 建议 3：添加调试接口
```c
// 建议添加
typedef struct {
    uint32_t stack_used;
    uint32_t stack_max;
    uint32_t memory_used;
    uint32_t memory_max;
} wasm_debug_info_t;

esp_err_t wasm_runtime_get_debug_info(uint8_t module_id, 
                                       wasm_debug_info_t *info);
```

#### 建议 4：支持模块间通信
```c
// 建议添加
esp_err_t wasm_runtime_post_message(uint8_t target_module_id,
                                     uint32_t msg_type,
                                     const void *data,
                                     uint32_t len);
```

#### 建议 5：优化 Dead-band 滤波
```c
// 当前：固定 5% 阈值
// 建议：支持按事件类型配置阈值
// RVF 清单添加 per_event_deadband[16]
```

#### 建议 6：添加内存池管理
```c
// 当前：固定 160KB 每槽位
// 建议：根据 WASM 模块实际大小动态调整
// 使用 m3_GetMemorySize() 获取实际使用
```

### 6.4 测试建议
1. **压力测试**：加载 4 个复杂 WASM 模块，验证预算控制
2. **内存测试**：长时间运行，验证无内存泄漏
3. **安全测试**：构造恶意 WASM 模块，验证沙箱隔离
4. **性能测试**：测量 Host API 调用开销
5. **边界测试**：测试最大模块大小、最大事件数等边界
