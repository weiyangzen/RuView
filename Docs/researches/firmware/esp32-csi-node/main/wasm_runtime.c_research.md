# wasm_runtime.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.c` 是 ESP32 CSI 节点的 **WASM3 运行时模块**（ADR-040 Tier 3），负责管理可热加载的传感算法 WASM 模块。它在 Tier 2 DSP 完成后执行用户定义的 WASM 代码，实现边缘计算的动态扩展能力。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ESP32 CSI Node                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      Tier 3: WASM Runtime                        │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │   │
│  │  │ WASM Module │    │ WASM Module │    │     WASM Module     │  │   │
│  │  │   Slot 0    │    │   Slot 1    │    │      Slot N         │  │   │
│  │  │ (presence)  │    │ (fall det)  │    │   (custom algo)     │  │   │
│  │  └──────┬──────┘    └──────┬──────┘    └──────────┬──────────┘  │   │
│  │         │                  │                      │             │   │
│  │         └──────────────────┼──────────────────────┘             │   │
│  │                            ▼                                    │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │              wasm_runtime.c (WASM3 Engine)               │   │   │
│  │  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │   │   │
│  │  │  │   on_init   │  │  on_frame   │  │    on_timer     │  │   │   │
│  │  │  │   (init)    │  │  (~20Hz)    │  │   (1s interval) │  │   │   │
│  │  │  └─────────────┘  └─────────────┘  └─────────────────┘  │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              ▲                                         │
│                              │                                         │
│  ┌───────────────────────────┼─────────────────────────────────────┐  │
│  │      Tier 2: Edge DSP     │         (Core 1)                    │  │
│  │  ┌─────────────────────┐  │  ┌─────────────────────────────┐   │  │
│  │  │   edge_processing.c │──┘  │  Host API (csi namespace)   │   │  │
│  │  │  (phase/amplitude/  │     │  - csi_get_phase()          │   │  │
│  │  │   variance/vitals)  │◄────│  - csi_get_bpm_breathing()  │   │  │
│  │  └─────────────────────┘     │  - csi_emit_event()         │   │  │
│  └──────────────────────────────┴─────────────────────────────┘   │  │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责
- **模块生命周期管理**：加载、启动、停止、卸载 WASM 模块
- **Host API 提供**：向 WASM 模块暴露 CSI 数据访问接口
- **执行时序控制**：在 DSP 完成后调用 `on_frame`，定时调用 `on_timer`
- **资源预算控制**：监控执行时间，防止 WASM 代码阻塞系统
- **事件输出处理**：收集 WASM 模块产生的事件并通过 UDP 发送

---

## 2. 功能点目的

### 2.1 功能模块

| 功能 | 目的 | 实现方式 |
|------|------|----------|
| 运行时初始化 | 创建 WASM3 环境，分配 PSRAM 内存池 | `wasm_runtime_init()` |
| 模块加载 | 解析 WASM 二进制，创建运行时 | `wasm_runtime_load()` |
| 模块启动 | 调用 `on_init`，标记为运行状态 | `wasm_runtime_start()` |
| 帧处理 | 每 CSI 帧调用 `on_frame` | `wasm_runtime_on_frame()` |
| 定时处理 | 周期性调用 `on_timer` | `wasm_runtime_on_timer()` |
| 模块停止 | 暂停模块执行 | `wasm_runtime_stop()` |
| 模块卸载 | 释放资源，重置槽位 | `wasm_runtime_unload()` |
| 信息查询 | 获取模块状态和统计 | `wasm_runtime_get_info()` |
| 清单应用 | 应用 RVF 清单元数据 | `wasm_runtime_set_manifest()` |

### 2.2 Host API 命名空间 (`csi`)

| 函数 | 签名 | 功能 | 能力标志 |
|------|------|------|----------|
| `csi_get_phase` | `f(i)` | 获取指定子载波相位 | `RVF_CAP_READ_PHASE` |
| `csi_get_amplitude` | `f(i)` | 获取指定子载波幅度 | `RVF_CAP_READ_AMPLITUDE` |
| `csi_get_variance` | `f(i)` | 获取指定子载波方差 | `RVF_CAP_READ_VARIANCE` |
| `csi_get_bpm_breathing` | `f()` | 获取呼吸率 (BPM) | `RVF_CAP_READ_VITALS` |
| `csi_get_bpm_heartrate` | `f()` | 获取心率 (BPM) | `RVF_CAP_READ_VITALS` |
| `csi_get_presence` | `i()` | 检测人员存在 | `RVF_CAP_READ_VITALS` |
| `csi_get_motion_energy` | `f()` | 获取运动能量 | `RVF_CAP_READ_VITALS` |
| `csi_get_n_persons` | `i()` | 获取检测人数 | `RVF_CAP_READ_VITALS` |
| `csi_get_timestamp` | `i()` | 获取毫秒时间戳 | 无限制 |
| `csi_emit_event` | `v(if)` | 发送输出事件 | `RVF_CAP_EMIT_EVENTS` |
| `csi_log` | `v(ii)` | 输出日志 | `RVF_CAP_LOG` |
| `csi_get_phase_history` | `i(ii)` | 获取相位历史 | `RVF_CAP_READ_HISTORY` |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```c
// 模块槽位状态
typedef enum {
    WASM_MODULE_EMPTY = 0,   // 槽位空闲
    WASM_MODULE_LOADED,      // 已加载，未启动
    WASM_MODULE_RUNNING,     // 运行中
    WASM_MODULE_STOPPED,     // 已停止
    WASM_MODULE_ERROR,       // 错误状态
} wasm_module_state_t;

// 模块槽位（内部结构）
typedef struct {
    wasm_module_state_t state;
    uint8_t            *binary;       // WASM 二进制数据指针
    uint32_t            binary_size;
    uint8_t            *arena;        // PSRAM 预分配内存池

    // WASM3 对象
    IM3Runtime          runtime;
    IM3Module           module;
    IM3Function         fn_on_init;
    IM3Function         fn_on_frame;
    IM3Function         fn_on_timer;

    // 统计计数器
    uint32_t            frame_count;
    uint32_t            event_count;
    uint32_t            error_count;
    uint32_t            total_us;        // 累计执行时间
    uint32_t            max_us;          // 单帧最大执行时间
    uint32_t            budget_faults;   // 预算超限次数

    // 事件队列
    wasm_event_t        events[WASM_MAX_EVENTS];
    uint8_t             n_events;

    // RVF 清单元数据
    char                module_name[32];
    uint32_t            capabilities;
    uint32_t            manifest_budget_us;

    // 死区过滤
    float               last_emitted[WASM_MAX_EVENTS];
    bool                has_emitted[WASM_MAX_EVENTS];
} wasm_slot_t;
```

### 3.2 全局状态

```c
static IM3Environment s_env;                    // WASM3 环境
static wasm_slot_t    s_slots[WASM_MAX_MODULES]; // 模块槽位数组
static SemaphoreHandle_t s_mutex;               // 互斥锁

// 当前帧数据（Host API 访问）
static const float *s_cur_phases;
static const float *s_cur_amplitudes;
static const float *s_cur_variances;
static uint16_t     s_cur_n_sc;
static const edge_vitals_pkt_t *s_cur_vitals;
static uint8_t      s_cur_slot_id;
```

### 3.3 核心常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `WASM_MAX_MODULES` | 4 (可配置) | 最大并发模块数 |
| `WASM_MAX_MODULE_SIZE` | 128 KB | 单个 WASM 二进制大小限制 |
| `WASM_STACK_SIZE` | 8 KB | WASM 执行栈大小 |
| `WASM_FRAME_BUDGET_US` | 10 ms | 默认每帧执行预算 |
| `WASM_ARENA_SIZE` | 160 KB | 每槽位 PSRAM 预分配大小 |
| `WASM_MAX_EVENTS` | 16 | 每帧最大事件数 |
| `DEADBAND_RATIO` | 0.05 (5%) | 死区过滤阈值 |

### 3.4 关键流程

#### 3.4.1 初始化流程
```c
wasm_runtime_init()
    ├── 创建互斥锁
    ├── 创建 WASM3 环境 (m3_NewEnvironment)
    ├── 初始化所有槽位为 EMPTY
    └── 为每个槽位预分配 PSRAM 内存池 (160KB × N)
```

#### 3.4.2 模块加载流程
```c
wasm_runtime_load(wasm_data, wasm_len, module_id)
    ├── 参数验证 (data != NULL, len <= 128KB)
    ├── 查找空闲槽位
    ├── 复制 WASM 数据到槽位内存
    ├── 创建 WASM3 运行时 (m3_NewRuntime)
    ├── 解析 WASM 模块 (m3_ParseModule)
    ├── 加载模块到运行时 (m3_LoadModule)
    ├── 链接 Host API (link_host_api)
    ├── 查找导出函数 (on_init, on_frame, on_timer)
    └── 标记状态为 LOADED
```

#### 3.4.3 帧处理流程
```c
wasm_runtime_on_frame(phases, amplitudes, variances, n_sc, vitals)
    ├── 设置当前帧数据指针（Host API 访问用）
    ├── 遍历所有槽位
    │   └── 如果状态为 RUNNING 且有 on_frame
    │       ├── 设置当前槽位 ID
    │       ├── 清空事件队列
    │       ├── 记录开始时间
    │       ├── 调用 m3_CallV(fn_on_frame, n_sc)
    │       ├── 计算执行时间
    │       ├── 错误处理（累计 100 错误停止模块）
    │       ├── 预算检查（超时 10 次停止模块）
    │       └── 如有事件，调用 send_wasm_output()
    └── 清除帧数据指针
```

#### 3.4.4 事件输出流程
```c
send_wasm_output(slot_id)
    ├── 死区过滤（变化 < 5% 跳过）
    ├── 构建输出包 (wasm_output_pkt_t)
    │   ├── magic = 0xC5110004
    │   ├── node_id = g_nvs_config.node_id
    │   ├── module_id = slot_id
    │   └── events[] = 过滤后的事件
    └── 调用 stream_sender_send() 发送 UDP 包
```

### 3.5 能力检查机制
```c
static inline bool slot_has_cap(uint32_t cap)
{
    uint32_t caps = s_slots[s_cur_slot_id].capabilities;
    return (caps == 0) || ((caps & cap) != 0);
}
```
- `caps == 0`：原始 WASM（无清单），授予所有能力
- `caps & cap != 0`：检查特定能力位

---

## 4. 关键代码路径与文件引用

### 4.1 本文件关键代码段

**行 43-76: 模块槽位结构定义**
```c
typedef struct { ... } wasm_slot_t;
```

**行 111-288: Host API 实现**
```c
static m3ApiRawFunction(host_csi_get_phase) { ... }
static m3ApiRawFunction(host_csi_get_bpm_breathing) { ... }
static m3ApiRawFunction(host_csi_emit_event) { ... }
// ... 共 12 个 Host API 函数
```

**行 294-336: Host API 链接**
```c
static M3Result link_host_api(IM3Module module)
```

**行 345-400: 事件输出和死区过滤**
```c
static void send_wasm_output(uint8_t slot_id)
```

**行 406-440: 运行时初始化**
```c
esp_err_t wasm_runtime_init(void)
```

**行 442-561: 模块加载**
```c
esp_err_t wasm_runtime_load(const uint8_t *wasm_data, uint32_t wasm_len,
                            uint8_t *module_id)
```

**行 646-724: 帧处理（核心）**
```c
void wasm_runtime_on_frame(const float *phases, const float *amplitudes,
                           const float *variances, uint16_t n_sc,
                           const edge_vitals_pkt_t *vitals)
```

**行 802-867: 无 WASM3 存根**
```c
// 当 CONFIG_WASM_ENABLE 未设置或 WASM3 不可用时提供空实现
```

### 4.2 调用方（上游）

| 文件 | 调用点 | 用途 |
|------|--------|------|
| `main.c` | 行 212 | 初始化 WASM 运行时 |
| `main.c` | 行 223 | 创建 `on_timer` 定时器 |
| `edge_processing.c` | 推测 | 每帧调用 `wasm_runtime_on_frame()` |
| `wasm_upload.c` | 行 140 | 加载上传的 WASM 模块 |
| `wasm_upload.c` | 行 156 | 启动 WASM 模块 |

### 4.3 被调用方（下游）

| 库/模块 | 函数 | 用途 |
|---------|------|------|
| WASM3 | `m3_NewEnvironment()` | 创建 WASM3 环境 |
| WASM3 | `m3_NewRuntime()` | 创建运行时实例 |
| WASM3 | `m3_ParseModule()` | 解析 WASM 二进制 |
| WASM3 | `m3_LoadModule()` | 加载模块到运行时 |
| WASM3 | `m3_LinkRawFunction()` | 链接 Host API |
| WASM3 | `m3_FindFunction()` | 查找导出函数 |
| WASM3 | `m3_CallV()` | 调用 WASM 函数 |
| WASM3 | `m3_GetMemory()` | 访问 WASM 内存 |
| `stream_sender.c` | `stream_sender_send()` | 发送事件输出 |
| ESP-IDF | `heap_caps_malloc()` | 分配 PSRAM |

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "sdkconfig.h"        // Kconfig 配置
#include "wasm_runtime.h"     // 自身头文件
#include "nvs_config.h"       // g_nvs_config 全局配置
#include "rvf_parser.h"       // RVF 能力标志
#include "stream_sender.h"    // UDP 发送
#include "edge_processing.h"  // edge_vitals_pkt_t

// ESP-IDF
#include "freertos/FreeRTOS.h"
#include "freertos/semphr.h"
#include "esp_log.h"
#include "esp_timer.h"
#include "esp_heap_caps.h"

// WASM3
#include "wasm3.h"
#include "m3_env.h"
```

### 5.2 条件编译
```c
#if defined(CONFIG_WASM_ENABLE) && defined(WASM3_AVAILABLE)
    // 完整实现
#else
    // 空存根实现
#endif
```

### 5.3 与 RVF 解析器的集成
通过 `rvf_parser.h` 使用能力标志：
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

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| WASM 代码崩溃 | 高 | WASM 模块可能陷入无限循环或栈溢出 | 执行预算限制（10ms/帧），10 次超时停止模块 |
| 内存泄漏 | 中 | WASM3 运行时可能泄漏内存 | 预分配 PSRAM 内存池，避免运行时分配 |
| Host API 滥用 | 中 | 恶意模块可能频繁调用 emit_event | 每帧事件数限制（16），死区过滤 |
| 能力绕过 | 低 | 原始 WASM（无清单）获得所有能力 | 生产环境要求 RVF + 签名验证 |
| 浮点异常 | 中 | WASM 代码可能产生 NaN/Inf | 依赖 WASM3 的浮点处理 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| WASM 大小 > 128KB | 返回 `ESP_ERR_INVALID_SIZE` |
| 无空闲槽位 | 返回 `ESP_ERR_NO_MEM` |
| 缺少 on_frame | 模块加载成功，但被动运行（仅 on_timer） |
| on_init 失败 | 模块进入 ERROR 状态 |
| 执行时间 > 预算 | 记录 budget_fault，累计 10 次停止模块 |
| 错误计数 >= 100 | 自动停止模块 |
| 事件数 > 16 | 丢弃超出部分 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **更细粒度的能力控制**
   ```c
   // 添加时间限制能力
   #define RVF_CAP_TIMER_ACCESS (1 << 7)
   ```

2. **WASM 内存限制**
   ```c
   // 限制 WASM 线性内存大小
   m3_SetMemoryLimit(runtime, max_memory_pages);
   ```

3. **执行统计增强**
   ```c
   // 添加 P95/P99 延迟统计
   uint32_t p95_us;
   uint32_t p99_us;
   ```

#### 6.3.2 长期改进
1. **WASI 支持**
   - 添加文件系统、时钟等 WASI 接口
   - 支持更复杂的 WASM 应用

2. **多租户隔离**
   - 更强的内存隔离
   - 每个模块独立的堆栈

3. **JIT 编译**
   - 使用 WASM3 的 AOT/JIT 模式提高性能

4. **调试支持**
   - 添加 GDB stub 支持
   - WASM 源码映射

### 6.4 调试与监控

| 日志级别 | 触发条件 | 信息内容 |
|----------|----------|----------|
| INFO | 初始化成功 | "WASM runtime initialized (max_modules=N, arena=X KB)" |
| INFO | 模块加载 | "WASM module loaded into slot N (X bytes)" |
| INFO | 模块启动 | "WASM module N started" |
| INFO | 清单应用 | "WASM[N] manifest applied: name=X caps=Y" |
| WARNING | on_frame 错误 | "WASM[N] on_frame error: X" |
| WARNING | 预算超限 | "WASM[N] budget exceeded: X us > Y us" |
| ERROR | 模块停止 | "WASM[N] stopped: 10 consecutive budget faults" |
| ERROR | 错误过多 | "WASM[N] too many errors, stopping" |

### 6.5 性能特征

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 每帧预算 | 10 ms | 可配置 |
| 内存池/槽位 | 160 KB | PSRAM 预分配 |
| 最大模块数 | 4 | 可配置 |
| 最大模块大小 | 128 KB | 可配置 |
| 执行栈 | 8 KB | 每模块 |
| 事件队列 | 16 事件 | 每模块每帧 |

---

## 7. 版本历史与变更

| 版本 | 变更内容 |
|------|----------|
| ADR-040 | 初始实现：WASM3 运行时基础功能 |
| 增强 | 添加 PSRAM 预分配内存池 |
| 增强 | 添加执行预算和故障停止机制 |
| 增强 | 添加死区过滤减少网络流量 |
| 增强 | 添加 RVF 清单支持（能力控制） |

---

## 8. 相关文档

- **ADR-040**: WASM 可编程传感运行时架构
- **wasm_runtime.h**: 公共接口定义
- **wasm_upload.c/h**: WASM 模块上传 HTTP 接口
- **rvf_parser.h**: RVF 容器格式定义
- **WASM3 文档**: https://github.com/wasm3/wasm3
