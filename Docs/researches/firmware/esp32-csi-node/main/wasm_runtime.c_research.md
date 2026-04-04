# wasm_runtime.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.c` 是 ADR-040 Tier 3 架构的核心实现，提供 **WASM3 运行时环境**，支持在 ESP32 上热加载和执行 WebAssembly 模块。它使 CSI 节点能够运行动态加载的感知算法，实现"软件定义传感"。

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                         Tier 3: WASM 运行时                          │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    wasm_runtime.c                             │  │
│  │  - WASM3 环境管理                                              │  │
│  │  - 模块生命周期 (load/start/stop/unload)                       │  │
│  │  - Host API 绑定 (CSI 数据访问)                                │  │
│  │  - 执行预算控制                                                │  │
│  │  - 事件输出处理                                                │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              ▲                                       │
│              ┌───────────────┼───────────────┐                       │
│              ▼               ▼               ▼                       │
│  ┌─────────────────┐ ┌──────────────┐ ┌──────────────┐              │
│  │  Rust/WASM 模块  │ │   C/WASM     │ │  其他语言    │              │
│  │  (wifi-densepose │ │   模块       │ │  编译的 WASM │              │
│  │   -wasm-edge)   │ │              │ │              │              │
│  └─────────────────┘ └──────────────┘ └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                              ▲
              ┌───────────────┴───────────────┐
              ▼                               ▼
    ┌─────────────────────┐       ┌─────────────────────┐
    │   Tier 2: Edge DSP   │       │   HTTP Upload API    │
    │  (edge_processing.c) │       │  (wasm_upload.c)     │
    │  - 相位/幅度/方差    │       │  - RVF 容器解析      │
    │  - 生命体征检测      │       │  - 签名验证          │
    └─────────────────────┘       └─────────────────────┘
```

### 1.3 核心职责
1. **WASM3 环境管理**: 创建/销毁 WASM3 运行时环境
2. **模块生命周期**: 加载、启动、停止、卸载 WASM 模块
3. **Host API 提供**: 向 WASM 模块暴露 CSI 数据访问函数
4. **执行预算控制**: 监控每帧执行时间，防止资源耗尽
5. **事件输出处理**: 收集 WASM 模块产生的事件并发送
6. **内存管理**: PSRAM 固定 arena 分配，避免碎片

---

## 2. 功能点目的

### 2.1 模块状态机
```
┌─────────┐    load     ┌─────────┐    start    ┌─────────┐
│  EMPTY  │ ──────────► │ LOADED  │ ──────────► │ RUNNING │
└─────────┘             └────┬────┘             └────┬────┘
    ▲                        │                       │
    │                        │ stop                  │ stop
    │                        ▼                       ▼
    │                   ┌─────────┐             ┌─────────┐
    │                   │ STOPPED │ ◄────────── │ RUNNING │
    │                   └────┬────┘             └─────────┘
    │                        │
    │ unload                 │ error
    │                        ▼
    │                   ┌─────────┐
    └────────────────── │  ERROR  │
                        └─────────┘
```

### 2.2 Host API 命名空间 (csi)
| 函数 | 签名 | 功能 | 能力标志 |
|------|------|------|---------|
| `csi_get_phase` | `f(i)` | 获取指定子载波相位 | RVF_CAP_READ_PHASE |
| `csi_get_amplitude` | `f(i)` | 获取指定子载波幅度 | RVF_CAP_READ_AMPLITUDE |
| `csi_get_variance` | `f(i)` | 获取指定子载波方差 | RVF_CAP_READ_VARIANCE |
| `csi_get_bpm_breathing` | `f()` | 获取呼吸频率 | RVF_CAP_READ_VITALS |
| `csi_get_bpm_heartrate` | `f()` | 获取心率 | RVF_CAP_READ_VITALS |
| `csi_get_presence` | `i()` | 检测人员存在 | RVF_CAP_READ_VITALS |
| `csi_get_motion_energy` | `f()` | 获取运动能量 | RVF_CAP_READ_VITALS |
| `csi_get_n_persons` | `i()` | 获取人数 | RVF_CAP_READ_VITALS |
| `csi_get_timestamp` | `i()` | 获取时间戳 | 无限制 |
| `csi_emit_event` | `v(if)` | 发送事件 | RVF_CAP_EMIT_EVENTS |
| `csi_log` | `v(ii)` | 日志输出 | RVF_CAP_LOG |
| `csi_get_phase_history` | `i(ii)` | 获取相位历史 | RVF_CAP_READ_HISTORY |

### 2.3 执行预算控制
- **默认预算**: 10ms (`WASM_FRAME_BUDGET_US`)
- **连续超限**: 10 次后停止模块
- **恢复机制**: 执行时间 < 预算/2 时重置故障计数

### 2.4 事件死区过滤
```c
#define DEADBAND_RATIO 0.05f  // 5% 变化阈值
```
- 仅当值变化超过 5% 时才发送事件
- 减少网络带宽消耗

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 模块槽位
```c
typedef struct {
    wasm_module_state_t state;        // 模块状态
    uint8_t            *binary;       // WASM 二进制指针
    uint32_t            binary_size;  // 二进制大小
    uint8_t            *arena;        // PSRAM 固定 arena
    
    // WASM3 对象
    IM3Runtime          runtime;      // WASM3 运行时
    IM3Module           module;       // WASM 模块
    IM3Function         fn_on_init;   // 初始化函数
    IM3Function         fn_on_frame;  // 帧处理函数
    IM3Function         fn_on_timer;  // 定时器函数
    
    // 统计信息
    uint32_t            frame_count;      // 处理帧数
    uint32_t            event_count;      // 事件总数
    uint32_t            error_count;      // 错误计数
    uint32_t            total_us;         // 累计执行时间
    uint32_t            max_us;           // 最大单帧时间
    uint32_t            budget_faults;    // 预算超限次数
    
    // 事件缓冲
    wasm_event_t        events[WASM_MAX_EVENTS];  // 待发送事件
    uint8_t             n_events;                 // 事件数量
    
    // 清单元数据
    char                module_name[32];      // 模块名称
    uint32_t            capabilities;         // 能力标志
    uint32_t            manifest_budget_us;   // 自定义预算
    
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

// 当前帧数据（供 Host API 访问）
static const float *s_cur_phases;               // 当前相位数组
static const float *s_cur_amplitudes;           // 当前幅度数组
static const float *s_cur_variances;            // 当前方差数组
static uint16_t     s_cur_n_sc;                 // 子载波数量
static const edge_vitals_pkt_t *s_cur_vitals;   // 生命体征
static uint8_t      s_cur_slot_id;              // 当前执行槽位
```

### 3.3 Host API 实现示例

#### csi_get_phase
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

#### csi_emit_event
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

### 3.4 模块加载流程
```c
wasm_runtime_load(wasm_data, wasm_len, &module_id)
├── 参数验证
├── 查找空闲槽位
├── 复制二进制到 arena
├── m3_NewRuntime()        // 创建运行时
├── m3_ParseModule()       // 解析模块
├── m3_LoadModule()        // 加载模块
├── link_host_api()        // 绑定 Host API
├── m3_FindFunction()      // 查找生命周期函数
└── 设置状态为 LOADED
```

### 3.5 帧处理流程
```c
wasm_runtime_on_frame(phases, amplitudes, variances, n_sc, vitals)
├── 设置当前帧数据指针
├── 遍历所有槽位
│   ├── 跳过非 RUNNING 状态
│   ├── 跳过无 on_frame 函数的模块
│   ├── 设置 s_cur_slot_id
│   ├── esp_timer_get_time()  // 开始计时
│   ├── m3_CallV(fn_on_frame, n_sc)  // 执行 WASM
│   ├── 计算执行时间
│   ├── 错误处理 (最多 5 次日志，100 次错误后停止)
│   ├── 预算检查 (超限计数，10 次后停止)
│   └── 发送输出事件 (如有)
└── 清除帧数据指针
```

### 3.6 能力检查机制
```c
static inline bool slot_has_cap(uint32_t cap)
{
    uint32_t caps = s_slots[s_cur_slot_id].capabilities;
    return (caps == 0) || ((caps & cap) != 0);
}
```
- `caps == 0`: 原始 WASM 加载，授予所有能力
- `caps & cap != 0`: 检查特定能力位

### 3.7 事件发送与死区过滤
```c
static void send_wasm_output(uint8_t slot_id)
{
    // 1. 死区过滤: 仅当值变化 > 5% 时发送
    for (each event) {
        if (has_emitted[et]) {
            float prev = last_emitted[et];
            if (abs_diff < DEADBAND_RATIO * abs_prev) {
                continue;  // 跳过
            }
        }
        filtered[n_filtered++] = event;
        last_emitted[et] = value;
        has_emitted[et] = true;
    }
    
    // 2. 构建输出包
    wasm_output_pkt_t pkt;
    pkt.magic = WASM_OUTPUT_MAGIC;  // 0xC5110004
    pkt.node_id = g_nvs_config.node_id;
    pkt.module_id = slot_id;
    pkt.event_count = n_filtered;
    memcpy(pkt.events, filtered, ...);
    
    // 3. 通过 UDP 发送
    stream_sender_send((const uint8_t *)&pkt, pkt_size);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系
```
wasm_runtime.c
├── wasm_runtime_init()
│   ├── xSemaphoreCreateMutex()
│   ├── m3_NewEnvironment()
│   └── heap_caps_malloc(PSRAM)  // 为每个槽位预分配 arena
│
├── wasm_runtime_load()
│   ├── m3_NewRuntime()
│   ├── m3_ParseModule()
│   ├── m3_LoadModule()
│   ├── link_host_api()          // 绑定所有 Host API
│   └── m3_FindFunction()        // on_init, on_frame, on_timer
│
├── wasm_runtime_start()
│   └── m3_CallV(fn_on_init)     // 调用初始化
│
├── wasm_runtime_stop()
│   └── 设置状态为 STOPPED
│
├── wasm_runtime_unload()
│   ├── m3_FreeRuntime()
│   └── 清理槽位
│
├── wasm_runtime_on_frame()      // [从 edge_processing 调用]
│   ├── m3_CallV(fn_on_frame)
│   ├── 预算检查
│   └── send_wasm_output()
│
├── wasm_runtime_on_timer()      // [从 main.c 定时器调用]
│   └── m3_CallV(fn_on_timer)
│
├── wasm_runtime_get_info()      // [状态查询]
└── wasm_runtime_set_manifest()  // [从 wasm_upload 调用]
```

### 4.2 Host API 绑定
```c
static M3Result link_host_api(IM3Module module)
{
    const char *ns = "csi";
    m3_LinkRawFunction(module, ns, "csi_get_phase", "f(i)", host_csi_get_phase);
    m3_LinkRawFunction(module, ns, "csi_get_amplitude", "f(i)", host_csi_get_amplitude);
    // ... 其他函数
}
```

### 4.3 被调用方
| 调用者文件 | 调用函数 | 场景 |
|-----------|---------|------|
| `main.c` | `wasm_runtime_init()` | 系统启动初始化 |
| `edge_processing.c` | `wasm_runtime_on_frame()` | 每帧 DSP 后执行 |
| `main.c` (timer) | `wasm_runtime_on_timer()` | 定时器回调 |
| `wasm_upload.c` | `wasm_runtime_load/start/stop/unload()` | HTTP 管理接口 |
| `wasm_upload.c` | `wasm_runtime_set_manifest()` | 应用 RVF 清单 |

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
```c
#include "sdkconfig.h"           // 编译配置
#include "wasm_runtime.h"        // 自身接口
#include "nvs_config.h"          // 全局配置
#include "rvf_parser.h"          // 能力标志定义
#include "stream_sender.h"       // UDP 发送
#include "edge_processing.h"     // 生命体征结构
#include "wasm3.h" / "m3_env.h"  // WASM3 运行时
```

### 5.2 外部系统交互
| 系统 | 交互方式 | 用途 |
|------|---------|------|
| WASM3 | C API | WASM 模块解析和执行 |
| FreeRTOS | 互斥锁 | 线程安全 |
| PSRAM | heap_caps_malloc | 固定 arena 分配 |
| Edge Processing | 函数调用 | 获取 CSI 数据 |
| UDP Sender | 函数调用 | 发送事件输出 |

### 5.3 配置依赖
```c
// sdkconfig
CONFIG_WASM_ENABLE              // 启用 WASM 支持
CONFIG_WASM_MAX_MODULES         // 最大模块数 (默认 4)
CONFIG_WASM_FRAME_BUDGET_US     // 帧预算微秒 (默认 10000)

// 运行时配置 (g_nvs_config)
g_nvs_config.node_id            // 节点 ID (用于输出包)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: WASM3 栈溢出
- **问题**: WASM 模块可能耗尽 8KB 栈空间
- **影响**: 运行时崩溃
- **缓解**: 预算控制，但栈溢出无法捕获

#### 风险 2: 无限循环
- **问题**: WASM 模块可能陷入无限循环
- **影响**: 阻塞 DSP 任务，影响 CSI 处理
- **缓解**: 执行预算，但无法中断正在执行的 WASM

#### 风险 3: 内存访问越界
- **问题**: WASM 模块可能尝试访问非法内存
- **影响**: 未定义行为
- **缓解**: WASM3 的内存沙箱，但 Host API 可能泄露指针

#### 风险 4: PSRAM 不足
- **问题**: 每个槽位预分配 160KB，4 槽位共 640KB
- **影响**: 低内存设备可能分配失败
- **缓解**: 失败时回退到堆分配

#### 风险 5: 能力检查绕过
- **问题**: `caps == 0` 时授予所有能力
- **影响**: 原始 WASM 加载可能滥用 API
- **缓解**: 生产环境应强制使用 RVF 签名

### 6.2 边界条件

| 边界条件 | 当前行为 | 评估 |
|---------|---------|------|
| 模块数 > WASM_MAX_MODULES | 返回 ESP_ERR_NO_MEM | 正确 |
| WASM 大小 > WASM_MAX_MODULE_SIZE | 返回 ESP_ERR_INVALID_SIZE | 正确 |
| on_frame 执行超时 | 记录预算故障，10 次后停止 | 合理 |
| 事件数 > WASM_MAX_EVENTS | 丢弃多余事件 | 应告警 |
| 无效子载波索引 | 返回 0 | 合理 |
| 无能力标志访问 API | 返回 0 或空操作 | 合理 |

### 6.3 改进建议

#### 建议 1: 添加 WASM 执行超时中断
```c
// 使用定时器中断强制终止超时 WASM
static void wasm_timeout_handler(void *arg) {
    m3_AbortRuntime(current_runtime);
}
```

#### 建议 2: 更细粒度的能力控制
```c
// 按子载波范围授权
#define RVF_CAP_READ_PHASE_0_31   (1 << 8)
#define RVF_CAP_READ_PHASE_32_63  (1 << 9)
// ...
```

#### 建议 3: 内存使用监控
```c
typedef struct {
    uint32_t wasm_memory_used;
    uint32_t wasm_memory_max;
    uint32_t host_calls_count;
} wasm_runtime_metrics_t;
```

#### 建议 4: 模块热更新
```c
esp_err_t wasm_runtime_hot_reload(uint8_t module_id, 
                                   const uint8_t *new_wasm, 
                                   uint32_t new_len);
// 保持状态的同时更新代码
```

#### 建议 5: 调试支持
```c
// 添加调试接口
void wasm_runtime_set_debug(uint8_t module_id, bool enable);
esp_err_t wasm_runtime_get_stack_trace(uint8_t module_id, 
                                        char *buf, 
                                        size_t buf_len);
```

#### 建议 6: 资源配额管理
```c
typedef struct {
    uint32_t max_cpu_percent;      // CPU 使用上限
    uint32_t max_events_per_sec;   // 事件率限制
    uint32_t max_memory_kb;        // 内存上限
} wasm_quota_t;
```

### 6.4 测试建议
1. **恶意 WASM 测试**: 尝试访问越界、无限循环、栈溢出
2. **压力测试**: 同时运行 4 个模块，满负荷执行
3. **内存测试**: 验证 PSRAM 分配失败时的回退行为
4. **能力测试**: 验证无能力标志时 API 返回默认值
5. **预算测试**: 验证超时模块被正确停止
