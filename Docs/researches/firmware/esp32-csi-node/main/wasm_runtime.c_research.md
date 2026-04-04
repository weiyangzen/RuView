# wasm_runtime.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.c` 是 **ADR-040 Tier 3** 架构的核心实现，提供在 ESP32-S3 上运行 WASM3 解释器的能力。它支持热加载感知算法模块，使设备能够在不刷新固件的情况下更新 AI/ML 模型和信号处理逻辑。

### 1.2 运行环境
- **硬件平台**: ESP32-S3 (带 PSRAM 的变体)
- **操作系统**: FreeRTOS (Core 1 - DSP 任务上下文)
- **WASM 运行时**: WASM3 (纯 C 实现，适合嵌入式)
- **内存布局**: WASM 二进制存储在 PSRAM，执行栈在内部 RAM

### 1.3 核心职责
1. **模块生命周期管理**: 加载、启动、停止、卸载 WASM 模块
2. **Host API 提供**: 向 WASM 模块暴露 CSI 数据访问接口
3. **执行时序控制**: 每帧 CSI 处理后调用 `on_frame()`
4. **预算执行**: 监控并限制 WASM 执行时间
5. **事件输出**: 收集 WASM 事件并通过 UDP 发送

---

## 2. 功能点目的

### 2.1 功能模块矩阵

| 功能 | 目的 | 调用时机 |
|------|------|---------|
| `wasm_runtime_init()` | 初始化 WASM3 环境，预分配 PSRAM | 应用启动 |
| `wasm_runtime_load()` | 加载 WASM 二进制到空闲槽位 | HTTP 上传后 |
| `wasm_runtime_start()` | 启动模块，调用 `on_init` | 加载后或手动启动 |
| `wasm_runtime_stop()` | 停止模块执行 | 管理命令或错误恢复 |
| `wasm_runtime_unload()` | 卸载模块，释放资源 | 删除命令或替换 |
| `wasm_runtime_on_frame()` | 每帧调用所有运行中模块 | CSI 帧处理完成 (~20Hz) |
| `wasm_runtime_on_timer()` | 定时调用所有运行中模块 | 每秒一次 |
| `wasm_runtime_get_info()` | 获取模块状态和统计 | 管理查询 |
| `wasm_runtime_set_manifest()` | 应用 RVF 清单元数据 | 加载后 |

### 2.2 Host API 命名空间
WASM 模块通过 `csi` 命名空间访问主机功能：

```
csi 命名空间提供的函数:
├── csi_get_phase(subcarrier)        → f32  相位
├── csi_get_amplitude(subcarrier)    → f32  幅度
├── csi_get_variance(subcarrier)     → f32  方差
├── csi_get_bpm_breathing()          → f32  呼吸率
├── csi_get_bpm_heartrate()          → f32  心率
├── csi_get_presence()               → i32  存在检测
├── csi_get_motion_energy()          → f32  运动能量
├── csi_get_n_persons()              → i32  人员数量
├── csi_get_timestamp()              → i32  时间戳(ms)
├── csi_emit_event(event_type, value) → void 发送事件
├── csi_log(ptr, len)                → void 日志输出
└── csi_get_phase_history(buf, max_len) → i32 历史相位
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 模块槽位结构
```c
typedef struct {
    wasm_module_state_t state;           // 模块状态
    uint8_t            *binary;          // WASM 二进制指针
    uint32_t            binary_size;     // 二进制大小
    uint8_t            *arena;           // PSRAM 预分配区域

    // WASM3 对象
    IM3Runtime          runtime;         // WASM3 运行时
    IM3Module           module;          // WASM 模块
    IM3Function         fn_on_init;      // on_init 导出
    IM3Function         fn_on_frame;     // on_frame 导出
    IM3Function         fn_on_timer;     // on_timer 导出

    // 统计计数器
    uint32_t            frame_count;     // 处理帧数
    uint32_t            event_count;     // 事件总数
    uint32_t            error_count;     // 错误次数
    uint32_t            total_us;        // 累计执行时间
    uint32_t            max_us;          // 单帧最大时间
    uint32_t            budget_faults;   // 预算超限次数

    // 事件缓冲区
    wasm_event_t        events[WASM_MAX_EVENTS];
    uint8_t             n_events;

    // RVF 清单元数据
    char                module_name[32];
    uint32_t            capabilities;
    uint32_t            manifest_budget_us;

    // 死区滤波状态
    float               last_emitted[WASM_MAX_EVENTS];
    bool                has_emitted[WASM_MAX_EVENTS];
} wasm_slot_t;
```

#### 3.1.2 全局状态
```c
static IM3Environment s_env;                    // WASM3 环境
static wasm_slot_t    s_slots[WASM_MAX_MODULES]; // 模块槽位数组
static SemaphoreHandle_t s_mutex;               // 互斥锁

// 当前帧数据（Host API 访问）
static const float *s_cur_phases;               // 相位数组
static const float *s_cur_amplitudes;           // 幅度数组
static const float *s_cur_variances;            // 方差数组
static uint16_t     s_cur_n_sc;                 // 子载波数量
static const edge_vitals_pkt_t *s_cur_vitals;   // 生命体征
static uint8_t      s_cur_slot_id;              // 当前执行槽位
```

### 3.2 模块状态机
```
┌─────────┐    load     ┌─────────┐   start    ┌─────────┐
│  EMPTY  │ ──────────> │ LOADED  │ ─────────> │ RUNNING │
└─────────┘             └─────────┘            └────┬────┘
     ▲                    ▲    │                   │
     │                    │    │ stop              │ error
     │                    │    ▼                   │
     │                    │  ┌─────────┐           │
     │                    └──┤ STOPPED │<──────────┘
     │                       └─────────┘
     │
     └──────────────────────────────────────────────┘
                      unload (从任何状态)
```

### 3.3 关键流程

#### 3.3.1 初始化流程
```
wasm_runtime_init()
├── 创建互斥锁
├── m3_NewEnvironment() 创建 WASM3 环境
├── 遍历所有槽位
│   ├── 状态设为 EMPTY
│   └── heap_caps_malloc() 预分配 PSRAM 区域 (160KB/槽位)
└── 日志输出配置信息
```

#### 3.3.2 加载流程
```
wasm_runtime_load(wasm_data, wasm_len, module_id)
├── 参数校验 (data != NULL, len <= WASM_MAX_MODULE_SIZE)
├── 获取互斥锁
├── 查找空闲槽位
├── 复制 WASM 二进制到槽位 arena
├── m3_NewRuntime() 创建运行时
├── m3_ParseModule() 解析 WASM 模块
├── m3_LoadModule() 加载模块到运行时
├── link_host_api() 链接 Host API
│   └── 为每个 csi_* 函数调用 m3_LinkRawFunction()
├── m3_FindFunction() 查找 on_init/on_frame/on_timer
├── 设置状态为 LOADED
└── 返回槽位 ID
```

#### 3.3.3 帧执行流程
```
wasm_runtime_on_frame(phases, amplitudes, variances, n_sc, vitals)
├── 设置当前帧数据指针 (s_cur_*)
├── 遍历所有槽位
│   └── 如果状态为 RUNNING 且有 on_frame
│       ├── 设置 s_cur_slot_id
│       ├── esp_timer_get_time() 记录开始时间
│       ├── m3_CallV(fn_on_frame, n_sc) 执行 WASM
│       ├── 计算执行时间
│       ├── 如果出错: error_count++, 可能停止模块
│       ├── 更新统计 (frame_count, total_us, max_us)
│       ├── 预算检查 (elapsed_us > budget)
│       │   └── 如果超限: budget_faults++, 可能停止模块
│       └── 如果有事件: send_wasm_output(slot_id)
└── 清除当前帧数据指针
```

#### 3.3.4 Host API 调用流程 (以 csi_get_phase 为例)
```
host_csi_get_phase(runtime, ctx, sp, mem)
├── m3ApiReturnType(float)      // 设置返回类型
├── m3ApiGetArg(int32_t, subcarrier)  // 获取参数
├── slot_has_cap(RVF_CAP_READ_PHASE)  // 检查能力
├── 边界检查 (subcarrier >= 0 && < n_sc)
├── 读取 s_cur_phases[subcarrier]  // 访问当前帧数据
└── m3ApiReturn(val)            // 返回结果
```

### 3.4 预算执行机制
```c
// 每帧执行时间限制
#define WASM_FRAME_BUDGET_US 10000  // 默认 10ms

// 执行逻辑
uint32_t budget = (slot->manifest_budget_us > 0) 
                  ? slot->manifest_budget_us 
                  : WASM_FRAME_BUDGET_US;

if (elapsed_us > budget) {
    slot->budget_faults++;
    if (slot->budget_faults >= 10) {
        slot->state = WASM_MODULE_ERROR;  // 10 次超限后停止
    }
} else {
    // 执行时间 < 预算/2 时重置故障计数
    if (slot->budget_faults > 0 && elapsed_us < budget / 2) {
        slot->budget_faults = 0;
    }
}
```

### 3.5 死区滤波 (Dead-band Filter)
```c
#define DEADBAND_RATIO 0.05f  // 5% 阈值

// 仅当值变化超过 5% 时才发送事件
if (slot->has_emitted[et]) {
    float prev = slot->last_emitted[et];
    float abs_prev = fabsf(prev);
    float abs_diff = fabsf(val - prev);
    
    // 跳过变化小于 5% 的事件
    if (abs_prev > 0.001f && abs_diff < DEADBAND_RATIO * abs_prev) {
        continue;
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系
```
wasm_runtime.c
├── wasm_runtime_init()
├── wasm_runtime_load()
│   └── link_host_api()
│       └── m3_LinkRawFunction() [每个 Host API]
├── wasm_runtime_start()
├── wasm_runtime_stop()
├── wasm_runtime_unload()
├── wasm_runtime_on_frame()
│   └── send_wasm_output()
├── wasm_runtime_on_timer()
├── wasm_runtime_get_info()
└── wasm_runtime_set_manifest()

Host API 函数 (m3ApiRawFunction):
├── host_csi_get_phase()
├── host_csi_get_amplitude()
├── host_csi_get_variance()
├── host_csi_get_bpm_breathing()
├── host_csi_get_bpm_heartrate()
├── host_csi_get_presence()
├── host_csi_get_motion_energy()
├── host_csi_get_n_persons()
├── host_csi_get_timestamp()
├── host_csi_emit_event()
├── host_csi_log()
└── host_csi_get_phase_history()
```

### 4.2 外部调用方
| 调用方文件 | 调用函数 | 用途 |
|-----------|---------|------|
| `main.c` | `wasm_runtime_init()` | 应用启动初始化 |
| `edge_processing.c` | `wasm_runtime_on_frame()` | 每帧 CSI 处理后调用 |
| `main.c` | `wasm_runtime_on_timer()` | 定时器回调 |
| `wasm_upload.c` | `wasm_runtime_load()` | HTTP 上传后加载 |
| `wasm_upload.c` | `wasm_runtime_start()` | 启动模块 |
| `wasm_upload.c` | `wasm_runtime_stop()` | 停止模块 |
| `wasm_upload.c` | `wasm_runtime_unload()` | 卸载模块 |
| `wasm_upload.c` | `wasm_runtime_get_info()` | 查询状态 |
| `wasm_upload.c` | `wasm_runtime_set_manifest()` | 应用清单 |

### 4.3 关键代码片段

**Host API 链接** (行 294-336):
```c
static M3Result link_host_api(IM3Module module) {
    M3Result r;
    const char *ns = "csi";
    
    r = m3_LinkRawFunction(module, ns, "csi_get_phase", "f(i)", host_csi_get_phase);
    if (r && strcmp(r, m3Err_functionLookupFailed) != 0) return r;
    
    // ... 其他函数
    
    return m3Err_none;
}
```

**能力检查** (行 101-105):
```c
static inline bool slot_has_cap(uint32_t cap) {
    uint32_t caps = s_slots[s_cur_slot_id].capabilities;
    return (caps == 0) || ((caps & cap) != 0);
}
```

**事件发射** (行 208-226):
```c
static m3ApiRawFunction(host_csi_emit_event) {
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

---

## 5. 依赖与外部交互

### 5.1 头文件依赖
| 头文件 | 用途 |
|--------|------|
| `sdkconfig.h` | Kconfig 配置 (CONFIG_WASM_ENABLE) |
| `wasm_runtime.h` | 自身接口定义 |
| `nvs_config.h` | 全局配置访问 (g_nvs_config) |
| `rvf_parser.h` | RVF 能力常量 (RVF_CAP_*) |
| `stream_sender.h` | UDP 发送 (send_wasm_output) |
| `<string.h>` | 内存操作 |
| `<math.h>` | 数学函数 |
| `freertos/FreeRTOS.h` | RTOS 核心 |
| `freertos/semphr.h` | 互斥锁 |
| `esp_log.h` | 日志 |
| `esp_timer.h` | 计时 |
| `esp_heap_caps.h` | PSRAM 分配 |
| `wasm3.h` | WASM3 核心 |
| `m3_env.h` | WASM3 环境 |

### 5.2 ESP-IDF 组件依赖
- **WASM3**: WebAssembly 解释器
- **FreeRTOS**: 任务和同步原语
- **heap**: 支持 PSRAM 分配
- **esp_timer**: 微秒级计时

### 5.3 与 edge_processing.c 的交互
```
edge_processing.c (Core 1)
├── 处理 CSI 帧
├── 提取相位、幅度、方差
├── 计算生命体征
└── 调用 wasm_runtime_on_frame()
    └── 传递 phases, amplitudes, variances, vitals
```

### 5.4 与 wasm_upload.c 的交互
```
wasm_upload.c (HTTP 服务器上下文)
├── 接收 RVF/WASM 上传
├── 调用 wasm_runtime_load()
├── 调用 wasm_runtime_set_manifest()
├── 调用 wasm_runtime_start()
├── 处理管理命令 (start/stop/unload)
└── 调用 wasm_runtime_get_info() 响应查询
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: WASM3 栈溢出
- **描述**: WASM 模块可能耗尽 8KB 执行栈
- **影响**: 未定义行为，可能崩溃
- **缓解**: 预算执行会停止超限模块
- **建议**: 添加栈使用监控

#### 风险 2: PSRAM 碎片
- **描述**: 频繁加载/卸载可能导致 PSRAM 碎片
- **缓解**: 预分配固定 160KB arena，复用不释放
- **建议**: 监控碎片情况，必要时整理

#### 风险 3: Host API 竞争
- **描述**: `s_cur_*` 全局变量在多模块执行时可能被覆盖
- **缓解**: 串行执行，每个模块执行前设置当前上下文
- **风险**: 如果实现并行执行，会引入竞争条件

#### 风险 4: 恶意 WASM 模块
- **描述**: 上传的模块可能包含无限循环或危险操作
- **缓解**: 
  - 预算执行（时间限制）
  - 签名验证（RVF 签名）
  - 能力检查（限制可访问的 Host API）
- **建议**: 添加更多沙箱限制

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| WASM 大小 > 128KB | 加载失败，返回 ESP_ERR_INVALID_SIZE |
| 无空闲槽位 | 加载失败，返回 ESP_ERR_NO_MEM |
| 模块无 on_frame | 允许加载，但不会自动执行 |
| 执行时间 > 预算 | budget_faults++，10 次后停止 |
| 连续错误 >= 100 | 模块状态设为 ERROR |
| 事件数 > WASM_MAX_EVENTS | 丢弃多余事件 |

### 6.3 改进建议

#### 建议 1: 更细粒度的能力控制
```c
// 当前: 粗粒度能力位
#define RVF_CAP_READ_PHASE     (1 << 0)

// 建议: 细粒度到子载波范围
#define RVF_CAP_READ_PHASE_RANGE_0_31   (1 << 0)
#define RVF_CAP_READ_PHASE_RANGE_32_63  (1 << 1)
// ...
```

#### 建议 2: WASM 内存限制
```c
// 限制 WASM 模块的内存使用
#define WASM_MEMORY_LIMIT (64 * 1024)  // 64KB

// 在 m3_NewRuntime 时设置限制
slot->runtime = m3_NewRuntime(s_env, WASM_STACK_SIZE, NULL);
m3_SetMemoryLimit(slot->runtime, WASM_MEMORY_LIMIT);
```

#### 建议 3: 模块间通信
```c
// 允许模块间通过消息传递通信
typedef struct {
    uint8_t target_module_id;
    uint8_t msg_type;
    uint8_t data[24];
} wasm_inter_module_msg_t;

// Host API 扩展
void csi_send_message(int32_t target, int32_t type, float value);
```

#### 建议 4: 持久化模块
```c
// 支持将模块持久化到 SPIFFS
// 重启后自动加载
#define WASM_PERSIST_PATH "/spiffs/wasm_modules/"

esp_err_t wasm_runtime_persist(uint8_t module_id);
esp_err_t wasm_runtime_load_persisted(const char *name, uint8_t *module_id);
```

#### 建议 5: 调试支持
```c
// 添加 WASM 调试接口
// - 单步执行
// - 断点设置
// - 内存检查

typedef struct {
    uint32_t pc;           // 程序计数器
    uint32_t sp;           // 栈指针
    uint32_t call_stack_depth;
} wasm_debug_state_t;

esp_err_t wasm_runtime_get_debug_state(uint8_t module_id, wasm_debug_state_t *state);
```

#### 建议 6: 性能分析
```c
// 更详细的性能统计
typedef struct {
    uint32_t frame_count;
    uint32_t total_us;
    uint32_t max_us;
    uint32_t min_us;       // 新增: 最小执行时间
    uint32_t p95_us;       // 新增: P95 延迟
    uint32_t p99_us;       // 新增: P99 延迟
    uint32_t host_api_calls;  // 新增: Host API 调用次数
} wasm_perf_stats_t;
```

### 6.4 测试建议
1. **功能测试**: 验证所有 Host API 正确性
2. **压力测试**: 长时间运行，验证内存稳定性
3. **安全测试**: 上传恶意 WASM，验证沙箱有效性
4. **性能测试**: 测量不同复杂度 WASM 的执行时间
5. **兼容性测试**: 测试不同 Rust/Clang 版本编译的 WASM

---

## 7. 相关文档与参考

- **ADR-040**: Tier 3 WASM 可编程感知架构
- **WASM3 文档**: https://github.com/wasm3/wasm3
- **WebAssembly 规范**: https://webassembly.github.io/spec/
- **Rust WASM 开发**: `wifi-densepose-wasm-edge` crate
