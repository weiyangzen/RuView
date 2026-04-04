# wasm_runtime.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.c` 是 ESP32 CSI 节点中 **WASM3 运行时模块**（ADR-040 Tier 3）的实现，负责管理热加载的感知算法模块。它允许在设备运行时动态加载、执行和卸载 WASM 模块，实现感知算法的"热更新"能力，无需重新烧录固件即可部署新的检测逻辑。

### 1.2 运行环境
- **硬件平台**: ESP32-S3（带 PSRAM 型号）
- **操作系统**: FreeRTOS（ESP-IDF 框架）
- **WASM 引擎**: WASM3（轻量级解释器）
- **执行核心**: Core 1（DSP 任务上下文，与 Tier 2 处理同核心）
- **内存布局**: PSRAM 预分配 160KB/模块槽位

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ESP32 CSI Node 处理流水线                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Tier 0: CSI Collection (Core 0)                                            │
│      └── WiFi CSI Callback → Raw I/Q Data                                   │
│              │                                                               │
│              ▼                                                               │
│  Tier 1: Frame Serialization (Core 0)                                       │
│      └── ADR-018 Binary Frame                                               │
│              │                                                               │
│              ▼                                                               │
│  Tier 2: Edge Processing (Core 1)                                           │
│      └── Phase Extraction → Filtering → Vitals Extraction                   │
│              │                                                               │
│              ▼                                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Tier 3: WASM Programmable Sensing (本模块 - Core 1)                   │ │
│  │                                                                        │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │ │
│  │  │ WASM Slot 0 │  │ WASM Slot 1 │  │ WASM Slot 2 │  │ WASM Slot 3 │   │ │
│  │  │ (Module A)  │  │ (Module B)  │  │ (Module C)  │  │ (Module D)  │   │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │ │
│  │                                                                        │ │
│  │  Host API: csi_get_phase(), csi_emit_event(), csi_log(), ...          │ │
│  │                                                                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│              │                                                               │
│              ▼                                                               │
│  Output: WASM Events → stream_sender_send() → Aggregator                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 实现细节 |
|------|------|----------|
| **模块生命周期管理** | 加载、启动、停止、卸载 WASM 模块 | 4 个槽位，状态机驱动 |
| **Host API 绑定** | 向 WASM 暴露 CSI 数据和系统功能 | 11 个导入函数（csi namespace） |
| **执行预算控制** | 防止 WASM 模块占用过多 CPU | 默认 10ms/帧，可配置 |
| **事件输出** | WASM 模块向外部发送检测结果 | Dead-band 过滤 + UDP 发送 |
| **能力权限控制** | 基于 RVF manifest 的细粒度权限 | Capability bitmask 检查 |

### 2.2 Host API 列表

```c
// CSI 数据读取
float csi_get_phase(int32_t subcarrier);
float csi_get_amplitude(int32_t subcarrier);
float csi_get_variance(int32_t subcarrier);
float csi_get_bpm_breathing(void);
float csi_get_bpm_heartrate(void);
int32_t csi_get_presence(void);
float csi_get_motion_energy(void);
int32_t csi_get_n_persons(void);
int32_t csi_get_timestamp(void);
int32_t csi_get_phase_history(int32_t buf_ptr, int32_t max_len);

// 事件输出与日志
void csi_emit_event(int32_t event_type, float value);
void csi_log(int32_t ptr, int32_t len);
```

### 2.3 模块生命周期状态机

```
┌──────────┐    load     ┌──────────┐    start    ┌──────────┐
│  EMPTY   │ ──────────▶ │ LOADED   │ ──────────▶ │ RUNNING  │
└──────────┘             └──────────┘             └────┬─────┘
      ▲                                                │
      │ unload                                         │ stop
      │                                                ▼
      │             error/too many errors        ┌──────────┐
      └─────────────────────────────────────────│ STOPPED  │
                                                └──────────┘
                                                       │
                                                       │ error
                                                       ▼
                                                ┌──────────┐
                                                │  ERROR   │
                                                └──────────┘
```

---

## 3. 具体技术实现

### 3.1 数据结构

```c
// WASM 槽位（模块实例）
typedef struct {
    wasm_module_state_t state;           // 生命周期状态
    uint8_t            *binary;          // WASM 二进制数据（指向 arena）
    uint32_t            binary_size;     // 二进制大小
    uint8_t            *arena;           // PSRAM 预分配内存（160KB）

    // WASM3 对象
    IM3Runtime          runtime;         // WASM3 运行时
    IM3Module           module;          // WASM 模块
    IM3Function         fn_on_init;      // 初始化回调
    IM3Function         fn_on_frame;     // 每帧回调
    IM3Function         fn_on_timer;     // 定时回调

    // 统计与遥测
    uint32_t            frame_count;     // 处理帧数
    uint32_t            event_count;     // 事件总数
    uint32_t            error_count;     // 错误次数
    uint32_t            total_us;        // 累计执行时间
    uint32_t            max_us;          // 最坏情况单帧时间
    uint32_t            budget_faults;   // 预算超限次数

    // 事件缓冲区
    wasm_event_t        events[WASM_MAX_EVENTS];  // 16 个事件槽
    uint8_t             n_events;        // 当前事件数

    // RVF Manifest 元数据
    char                module_name[32]; // 模块名称
    uint32_t            capabilities;    // 能力位掩码
    uint32_t            manifest_budget_us;  // 自定义预算

    // Dead-band 过滤状态
    float               last_emitted[WASM_MAX_EVENTS];
    bool                has_emitted[WASM_MAX_EVENTS];
} wasm_slot_t;

// 全局状态
static IM3Environment s_env;             // WASM3 全局环境
static wasm_slot_t    s_slots[WASM_MAX_MODULES];  // 模块槽位数组
static SemaphoreHandle_t s_mutex;        // 互斥锁

// 当前帧数据（供 Host API 读取）
static const float *s_cur_phases;
static const float *s_cur_amplitudes;
static const float *s_cur_variances;
static uint16_t     s_cur_n_sc;
static const edge_vitals_pkt_t *s_cur_vitals;
static uint8_t      s_cur_slot_id;
```

### 3.2 关键流程

#### 3.2.1 初始化流程
```
wasm_runtime_init()
    ├── 创建互斥锁
    ├── m3_NewEnvironment() - 创建 WASM3 环境
    ├── 遍历所有槽位:
    │       ├── 状态设为 EMPTY
    │       └── heap_caps_malloc(WASM_ARENA_SIZE, MALLOC_CAP_SPIRAM)
    │           预分配 160KB PSRAM
    └── 日志输出配置信息
```

#### 3.2.2 模块加载流程
```
wasm_runtime_load(wasm_data, wasm_len, module_id)
    ├── 参数校验（非空、大小限制）
    ├── 查找空闲槽位
    ├── 复制 WASM 二进制到 arena
    ├── m3_NewRuntime() - 创建运行时
    ├── m3_ParseModule() - 解析 WASM 模块
    ├── m3_LoadModule() - 加载模块
    ├── link_host_api() - 绑定 Host API
    │       └── m3_LinkRawFunction() x 11
    ├── m3_FindFunction() - 查找生命周期函数
    │       ├── on_init
    │       ├── on_frame
    │       └── on_timer
    └── 状态设为 LOADED
```

#### 3.2.3 帧执行流程
```
wasm_runtime_on_frame(phases, amplitudes, variances, n_sc, vitals)
    ├── 设置当前帧数据（全局变量）
    ├── 遍历所有槽位:
    │       ├── 跳过非 RUNNING 状态
    │       ├── 跳过无 on_frame 函数的模块
    │       ├── 记录开始时间 esp_timer_get_time()
    │       ├── m3_CallV(fn_on_frame, n_sc) - 执行 WASM
    │       ├── 计算执行时间
    │       ├── 错误处理（最多 5 次日志，100 次后停止）
    │       ├── 预算检查（默认 10ms）
    │       │       └── 连续 10 次超标记 ERROR 状态
    │       └── 如果有事件: send_wasm_output(slot_id)
    └── 清除当前帧数据引用
```

#### 3.2.4 事件发送流程
```
send_wasm_output(slot_id)
    ├── Dead-band 过滤（5% 阈值）
    │       ├── 计算变化率 |delta| / |previous|
    │       └── 小于 5% 且 |previous| > 0.001 则跳过
    ├── 构建 wasm_output_pkt_t
    │       ├── magic = 0xC5110004
    │       ├── node_id = g_nvs_config.node_id
    │       ├── module_id = slot_id
    │       └── events[] = 过滤后的事件
    └── stream_sender_send() - UDP 发送
```

### 3.3 Host API 实现示例

```c
// 相位读取（带能力检查）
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

// 事件发射（带能力检查）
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

### 3.4 能力权限系统

```c
// 能力位掩码（来自 rvf_parser.h）
#define RVF_CAP_READ_PHASE     (1 << 0)
#define RVF_CAP_READ_AMPLITUDE (1 << 1)
#define RVF_CAP_READ_VARIANCE  (1 << 2)
#define RVF_CAP_READ_VITALS    (1 << 3)
#define RVF_CAP_READ_HISTORY   (1 << 4)
#define RVF_CAP_EMIT_EVENTS    (1 << 5)
#define RVF_CAP_LOG            (1 << 6)
#define RVF_CAP_ALL            0x7F

// 能力检查（capabilities == 0 表示原始 WASM，授予所有权限）
static inline bool slot_has_cap(uint32_t cap)
{
    uint32_t caps = s_slots[s_cur_slot_id].capabilities;
    return (caps == 0) || ((caps & cap) != 0);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系

```
wasm_runtime.c
├── wasm_runtime_init()
├── wasm_runtime_load() ──────┐
├── wasm_runtime_start() ─────┤
├── wasm_runtime_stop() ──────┼──▶ 模块生命周期管理
├── wasm_runtime_unload() ────┤
│
├── wasm_runtime_on_frame() ──┐
├── wasm_runtime_on_timer() ──┼──▶ 执行入口
│
├── wasm_runtime_get_info() ──┤
├── wasm_runtime_set_manifest()┤──▶ 元数据与统计
│
└── link_host_api() ──────────┼──▶ 内部辅助
    └── host_csi_*() x 11     │    (Host API 实现)
```

### 4.2 外部调用方

| 调用方文件 | 调用函数 | 用途 |
|------------|----------|------|
| `main.c` | `wasm_runtime_init()` | 系统初始化 |
| `main.c` | `wasm_runtime_on_timer()` | 定时器回调（1秒间隔） |
| `edge_processing.c` | `wasm_runtime_on_frame()` | 每帧 CSI 处理后调用 |
| `wasm_upload.c` | `wasm_runtime_load()` | HTTP 上传后加载模块 |
| `wasm_upload.c` | `wasm_runtime_start()` | 启动已加载模块 |
| `wasm_upload.c` | `wasm_runtime_stop()` | 停止运行模块 |
| `wasm_upload.c` | `wasm_runtime_unload()` | 卸载模块 |
| `wasm_upload.c` | `wasm_runtime_set_manifest()` | 应用 RVF 元数据 |

### 4.3 关键代码片段

#### 4.3.1 预算控制逻辑
```c
// 行 693-711: 预算检查与故障处理
uint32_t budget = (slot->manifest_budget_us > 0)
                ? slot->manifest_budget_us : WASM_FRAME_BUDGET_US;
if (elapsed_us > budget) {
    slot->budget_faults++;
    ESP_LOGW(TAG, "WASM[%u] budget exceeded: %lu us > %lu us (fault #%lu)",
             i, (unsigned long)elapsed_us, (unsigned long)budget,
             (unsigned long)slot->budget_faults);
    if (slot->budget_faults >= 10) {
        ESP_LOGE(TAG, "WASM[%u] stopped: 10 consecutive budget faults", i);
        slot->state = WASM_MODULE_ERROR;
        continue;
    }
} else {
    // 良好帧重置故障计数（当时间 < 预算/2 时）
    if (slot->budget_faults > 0 && elapsed_us < budget / 2) {
        slot->budget_faults = 0;
    }
}
```

#### 4.3.2 Dead-band 过滤
```c
// 行 343-375: 事件过滤
#define DEADBAND_RATIO 0.05f  // 5% 阈值

for (uint8_t i = 0; i < slot->n_events; i++) {
    uint8_t et = slot->events[i].event_type;
    float val = slot->events[i].value;

    if (et < WASM_MAX_EVENTS && slot->has_emitted[et]) {
        float prev = slot->last_emitted[et];
        float abs_prev = (prev < 0.0f) ? -prev : prev;
        float abs_diff = ((val - prev) < 0.0f) ? -(val - prev) : (val - prev);

        // 跳过在死区带内的事件
        if (abs_prev > 0.001f && abs_diff < DEADBAND_RATIO * abs_prev) {
            continue;
        }
    }

    // 记录并发射事件
    if (et < WASM_MAX_EVENTS) {
        slot->last_emitted[et] = val;
        slot->has_emitted[et] = true;
    }
    filtered[n_filtered++] = slot->events[i];
}
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

| 头文件 | 来源 | 用途 |
|--------|------|------|
| `wasm_runtime.h` | 本地 | 接口定义和常量 |
| `wasm3.h` | 外部库 | WASM3 解释器核心 |
| `m3_env.h` | 外部库 | WASM3 环境 API |
| `rvf_parser.h` | 本地 | RVF 格式和能力常量 |
| `stream_sender.h` | 本地 | UDP 发送输出 |
| `edge_processing.h` | 本地 | 生命体征数据结构 |
| `nvs_config.h` | 本地 | 全局配置访问 |
| `esp_heap_caps.h` | ESP-IDF | PSRAM 内存分配 |

### 5.2 外部模块交互

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            外部交互图                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                        wasm_runtime.c                                  │ │
│  │                                                                        │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │ │
│  │  │   WASM3      │  │   FreeRTOS   │  │   PSRAM      │                │ │
│  │  │  Interpreter │  │    Mutex     │  │   Arena      │                │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                │ │
│  │         ▲                                    ▲                       │ │
│  │         │                                    │                       │ │
│  │  ┌──────┴──────┐                    ┌───────┴───────┐               │ │
│  │  │ WASM Module │                    │  Host API     │               │ │
│  │  │  (on_frame) │────────────────────│  (csi_*)      │               │ │
│  │  └─────────────┘                    └───────────────┘               │ │
│  │                                              │                       │ │
│  └──────────────────────────────────────────────┼───────────────────────┘ │
│                                                 │                          │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─┴──────────────────┐      │
│  │ edge_processing.c│  │ wasm_upload.c    │  │ stream_sender.c    │      │
│  │ (on_frame 调用)   │  │ (load/start/stop)│  │ (事件发送)          │      │
│  └──────────────────┘  └──────────────────┘  └────────────────────┘      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.3 配置集成

```c
// sdkconfig 中的 WASM 配置
CONFIG_WASM_ENABLE=y                    // 启用 WASM 支持
CONFIG_WASM_MAX_MODULES=4               // 最大模块数
CONFIG_WASM_FRAME_BUDGET_US=10000       // 每帧预算 10ms
CONFIG_WASM_TIMER_INTERVAL_MS=1000      // on_timer 间隔 1s

// 或运行时配置（NVS）
g_nvs_config.wasm_max_modules
g_nvs_config.wasm_verify              // 签名验证开关
g_nvs_config.wasm_pubkey[32]          // Ed25519 公钥
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| WASM 执行超时 | 高 | 恶意/错误模块导致 CPU 饥饿 | 10ms 预算 + 连续 10 次超时停止 |
| 内存耗尽 | 中 | 160KB/槽位 x 4 = 640KB PSRAM | 预分配 + 动态分配失败回退 |
| 安全漏洞 | 高 | 未经验证的 WASM 代码执行 | RVF 签名验证（ADR-050） |
| Host API 滥用 | 中 | 频繁调用 emit_event 导致网络拥塞 | 16 事件缓冲区 + Dead-band |

### 6.2 边界条件

1. **模块数量**: 最大 4 个（可配置 1-8）
2. **模块大小**: 最大 128KB WASM 二进制
3. **事件数量**: 每帧最多 16 个事件
4. **执行预算**: 默认 10ms，可每模块自定义
5. **栈大小**: 8KB WASM 执行栈

### 6.3 改进建议

#### 6.3.1 性能优化
1. **AOT 编译**: 预编译 WASM 为本地代码，减少解释开销
2. **SIMD 支持**: 利用 ESP32-S3 的向量指令加速信号处理
3. **内存池**: 细粒度内存管理，减少碎片

#### 6.3.2 安全增强
```c
// 建议添加：沙箱超时（硬限制）
#define WASM_HARD_TIMEOUT_US 50000  // 50ms 硬限制

// 建议添加：系统调用白名单
bool wasm_syscall_allowed(uint32_t syscall_id);

// 建议添加：内存访问边界检查强化
#define WASM_MEMORY_GUARD_PAGES 1
```

#### 6.3.3 调试与监控
```c
// 建议添加：详细的性能分析接口
typedef struct {
    uint32_t call_count;
    uint64_t total_cycles;
    uint32_t max_cycles;
    uint32_t cache_misses;
} wasm_profile_t;

void wasm_runtime_get_profile(uint8_t module_id, wasm_profile_t *profile);
```

### 6.4 调试技巧

```c
// 启用 WASM 调试日志
CONFIG_LOG_DEFAULT_LEVEL_DEBUG=y

// 监控关键指标
// - 模块加载: "WASM module loaded into slot %d"
// - 预算超限: "WASM[%u] budget exceeded"
// - 错误停止: "WASM[%u] stopped: 10 consecutive budget faults"
// - 事件输出: "WASM[%u] output: %u/%u events"

// 运行时检查模块状态
wasm_module_info_t info[WASM_MAX_MODULES];
uint8_t count;
wasm_runtime_get_info(info, &count);
for (int i = 0; i < count; i++) {
    ESP_LOGI(TAG, "Module %d: state=%d, frames=%lu, errors=%lu",
             info[i].id, info[i].state, info[i].frame_count, info[i].error_count);
}
```

---

## 7. 相关文档

- **ADR-040**: WASM Programmable Sensing 架构决策
- **ADR-050**: WASM 签名验证规范
- **WASM3 文档**: https://github.com/wasm3/wasm3
- **wasm_runtime.h**: 接口定义
- **rvf_parser.h**: RVF 容器格式
- **wasm_upload.c**: HTTP 上传端点

---

## 8. 总结

`wasm_runtime.c` 实现了 ESP32 CSI 节点的 Tier 3 可编程感知层，通过 WASM3 解释器支持热加载的感知算法模块。其设计充分考虑了嵌入式环境的约束：PSRAM 预分配避免碎片、执行预算防止 CPU 饥饿、能力系统控制权限、Dead-band 过滤减少网络负载。

主要特点：
- ✅ 热加载 WASM 模块，无需重新烧录
- ✅ 细粒度的能力权限控制
- ✅ 执行预算保护系统稳定性
- ✅ PSRAM 预分配，避免内存碎片
- ⚠️ 解释执行性能低于本地代码
- ⚠️ 安全模型依赖 RVF 签名验证
