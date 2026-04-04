# wasm_runtime.c 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.c` 实现 ADR-040 Tier 3 —— 可热加载的感知算法 WASM 运行时。该模块基于 WASM3 解释器，允许在 ESP32-S3 上动态加载和执行 WebAssembly 模块，实现 CSI 数据的自定义算法处理。

### 1.2 运行环境
- **硬件平台**: ESP32-S3 (带 PSRAM 型号)
- **运行核心**: Core 1 (DSP 任务上下文，与 Tier 2 处理同核心)
- **内存需求**: 
  - 每个模块槽位: 160 KB PSRAM 固定 arena
  - WASM 执行栈: 8 KB
  - 最大模块数: 4 (可配置)

### 1.3 核心职责
1. **WASM 模块生命周期管理**: 加载、启动、停止、卸载
2. **Host API 提供**: 向 WASM 模块暴露 CSI 数据访问接口
3. **执行时序管理**: 每帧调用 `on_frame()`，定时调用 `on_timer()`
4. **资源预算控制**: 每帧执行时间限制（默认 10ms），超限自动停止
5. **事件输出**: 收集 WASM 模块产生的事件，通过 UDP 发送

### 1.4 架构位置
```
Tier 0: WiFi CSI 采集
    ↓
Tier 1: 基础帧处理
    ↓
Tier 2: DSP 处理 (edge_processing.c)
    ├── 相位提取、滤波、BPM 估计
    ├── 存在检测、跌倒检测
    └── 多人体征追踪
    ↓
Tier 3: WASM 可编程层 (本模块)
    ├── 自定义算法执行
    ├── 事件生成
    └── 数据输出
```

---

## 2. 功能点目的

### 2.1 WASM 模块生命周期

| 状态 | 说明 | 转换条件 |
|------|------|---------|
| `WASM_MODULE_EMPTY` | 槽位空闲 | 初始状态 / 卸载后 |
| `WASM_MODULE_LOADED` | 已加载，未启动 | `wasm_runtime_load()` 成功 |
| `WASM_MODULE_RUNNING` | 运行中 | `wasm_runtime_start()` 成功 |
| `WASM_MODULE_STOPPED` | 已停止 | `wasm_runtime_stop()` 调用 |
| `WASM_MODULE_ERROR` | 错误状态 | 执行错误 / 预算超限 |

### 2.2 Host API 命名空间 (`csi`)

WASM 模块可通过导入函数访问 CSI 数据：

| 函数 | 签名 | 功能 | 所需能力 |
|------|------|------|---------|
| `csi_get_phase` | `f(i)` | 获取指定子载波相位 | `RVF_CAP_READ_PHASE` |
| `csi_get_amplitude` | `f(i)` | 获取指定子载波幅度 | `RVF_CAP_READ_AMPLITUDE` |
| `csi_get_variance` | `f(i)` | 获取子载波方差 | `RVF_CAP_READ_VARIANCE` |
| `csi_get_bpm_breathing` | `f()` | 获取呼吸率 | `RVF_CAP_READ_VITALS` |
| `csi_get_bpm_heartrate` | `f()` | 获取心率 | `RVF_CAP_READ_VITALS` |
| `csi_get_presence` | `i()` | 存在检测标志 | `RVF_CAP_READ_VITALS` |
| `csi_get_motion_energy` | `f()` | 运动能量 | `RVF_CAP_READ_VITALS` |
| `csi_get_n_persons` | `i()` | 人数统计 | `RVF_CAP_READ_VITALS` |
| `csi_get_timestamp` | `i()` | 获取时间戳 (ms) | 无限制 |
| `csi_emit_event` | `v(if)` | 发送事件 | `RVF_CAP_EMIT_EVENTS` |
| `csi_log` | `v(ii)` | 日志输出 | `RVF_CAP_LOG` |
| `csi_get_phase_history` | `i(ii)` | 获取相位历史 | `RVF_CAP_READ_HISTORY` |

### 2.3 模块生命周期导出函数

WASM 模块可选择性导出以下函数：

| 函数 | 调用时机 | 参数 | 说明 |
|------|---------|------|------|
| `on_init()` | 模块启动时 | 无 | 初始化资源 |
| `on_frame(n_sc)` | 每 CSI 帧 (~20Hz) | 子载波数量 | 主处理逻辑 |
| `on_timer()` | 定时器触发 (~1Hz) | 无 | 周期性任务 |

### 2.4 执行预算控制

**目的**: 防止 WASM 模块执行时间过长，影响系统实时性

**机制**:
- 默认预算: 10ms (`WASM_FRAME_BUDGET_US`)
- 连续 10 次超限 → 模块进入 `WASM_MODULE_ERROR` 状态
- 单次执行低于预算 50% → 重置连续超限计数

---

## 3. 具体技术实现

### 3.1 模块槽位结构

```c
typedef struct {
    wasm_module_state_t state;
    uint8_t            *binary;           // 指向 PSRAM arena
    uint32_t            binary_size;
    uint8_t            *arena;            // 160 KB PSRAM 固定分配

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
    uint32_t            total_us;         // 累计执行时间
    uint32_t            max_us;           // 最坏情况单帧
    uint32_t            budget_faults;    // 预算超限次数

    // 事件缓冲区
    wasm_event_t        events[WASM_MAX_EVENTS];  // 每帧最多 16 个事件
    uint8_t             n_events;

    // RVF Manifest 元数据
    char                module_name[32];
    uint32_t            capabilities;
    uint32_t            manifest_budget_us;

    // Dead-band 滤波状态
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

### 3.3 Host API 实现机制

**能力检查**:
```c
static inline bool slot_has_cap(uint32_t cap)
{
    uint32_t caps = s_slots[s_cur_slot_id].capabilities;
    return (caps == 0) || ((caps & cap) != 0);  // caps=0 表示原始 WASM，授予所有权限
}
```

**示例: csi_get_phase 实现**:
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

### 3.4 事件输出与 Dead-band 滤波

**目的**: 减少网络流量，仅发送显著变化的事件

**阈值**: 5% (`DEADBAND_RATIO = 0.05f`)

**逻辑**:
```
对于每个事件:
    如果该类型已有历史值:
        计算变化比例 |delta| / |previous|
        如果变化 < 5% 且 |previous| > 0.001:
            跳过（抑制）
    否则:
        发送并记录为历史值
```

### 3.5 输出包格式

```c
typedef struct __attribute__((packed)) {
    uint32_t magic;         // WASM_OUTPUT_MAGIC = 0xC5110004
    uint8_t  node_id;       // ESP32 节点 ID
    uint8_t  module_id;     // 模块槽位索引
    uint16_t event_count;   // 事件数量
    wasm_event_t events[16]; // 事件数组
} wasm_output_pkt_t;

typedef struct __attribute__((packed)) {
    uint8_t event_type;     // 事件类型 (应用定义)
    float   value;          // 事件值
} wasm_event_t;             // 5 字节
```

### 3.6 关键代码路径

**文件**: `firmware/esp32-csi-node/main/wasm_runtime.c`

| 行号范围 | 功能描述 |
|---------|---------|
| 43-76 | `wasm_slot_t` 结构体定义 |
| 82-92 | 全局状态变量 |
| 101-105 | 能力检查辅助函数 |
| 111-288 | Host API 实现 (12 个函数) |
| 294-336 | `link_host_api()` - 链接 Host API 到模块 |
| 345-400 | `send_wasm_output()` - 事件输出与 Dead-band 滤波 |
| 406-440 | `wasm_runtime_init()` - 运行时初始化 |
| 442-561 | `wasm_runtime_load()` - 加载 WASM 模块 |
| 563-592 | `wasm_runtime_start()` - 启动模块 |
| 594-613 | `wasm_runtime_stop()` - 停止模块 |
| 615-644 | `wasm_runtime_unload()` - 卸载模块 |
| 646-724 | `wasm_runtime_on_frame()` - 每帧调用 |
| 726-747 | `wasm_runtime_on_timer()` - 定时器调用 |
| 749-772 | `wasm_runtime_get_info()` - 查询模块信息 |
| 774-800 | `wasm_runtime_set_manifest()` - 应用 Manifest |
| 802-867 | 无 WASM3 时的存根实现 |

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
wasm_runtime.c
    ↑
    ├── main.c:212-241 (初始化和定时器)
    │   ├── wasm_runtime_init()
    │   ├── wasm_upload_register() (注册 HTTP 端点)
    │   └── esp_timer_create() (创建 on_timer 定时器)
    │
    ├── edge_processing.c:889-891 (每帧调用)
    │   └── wasm_runtime_on_frame(phases, amplitudes, variances, n_sc, vitals)
    │
    ├── wasm_upload.c:140-153 (模块加载)
    │   ├── wasm_runtime_load()
    │   ├── wasm_runtime_set_manifest()
    │   └── wasm_runtime_start()
    │
    └── stream_sender.c (输出)
        ↑ 被 wasm_runtime.c:394 调用
        stream_sender_send()
```

### 4.2 配置依赖

**Kconfig 选项**:
```
CONFIG_WASM_ENABLE=y              # 启用 WASM 支持
CONFIG_WASM_MAX_MODULES=4         # 最大模块数
CONFIG_WASM_FRAME_BUDGET_US=10000 # 每帧预算 (10ms)
CONFIG_WASM_TIMER_INTERVAL_MS=1000 # on_timer 调用间隔
```

**编译条件**:
```c
#if defined(CONFIG_WASM_ENABLE) && defined(WASM3_AVAILABLE)
    // 完整实现
#else
    // 存根实现
#endif
```

### 4.3 内存布局

**PSRAM 使用** (每个槽位):
```
WASM_ARENA_SIZE = 160 KB
├── WASM 二进制 (最大 128 KB)
├── WASM3 运行时堆
└── 执行栈 (8 KB)
```

**总内存需求** (4 个模块):
```
4 × 160 KB = 640 KB PSRAM
```

---

## 5. 依赖与外部交互

### 5.1 头文件依赖

```c
#include "sdkconfig.h"           // Kconfig 配置
#include "wasm_runtime.h"        // 自身头文件
#include "nvs_config.h"          // 全局配置
#include "rvf_parser.h"          // RVF 解析
#include "stream_sender.h"       // UDP 发送
#include "edge_processing.h"     // edge_vitals_pkt_t

// ESP-IDF
#include "freertos/FreeRTOS.h"
#include "freertos/semphr.h"
#include "esp_log.h"
#include "esp_timer.h"
#include "esp_heap_caps.h"       // PSRAM 分配

// WASM3
#include "wasm3.h"
#include "m3_env.h"
```

### 5.2 外部变量依赖

```c
extern nvs_config_t g_nvs_config;  // 来自 main.c
```

### 5.3 ESP-IDF 组件依赖

| 组件 | 用途 |
|------|------|
| FreeRTOS | 任务间互斥锁 |
| esp_timer | 执行时间测量 |
| esp_heap_caps | PSRAM 内存分配 |
| esp_log | 日志输出 |

### 5.4 第三方库依赖

| 库 | 用途 | 许可证 |
|---|------|--------|
| WASM3 | WebAssembly 解释器 | MIT |

### 5.5 线程安全

| 函数 | 线程安全 | 说明 |
|------|---------|------|
| `wasm_runtime_init` | 否 | 仅启动时调用 |
| `wasm_runtime_load` | 是 | 持有互斥锁 |
| `wasm_runtime_start` | 是 | 持有互斥锁 |
| `wasm_runtime_stop` | 是 | 持有互斥锁 |
| `wasm_runtime_unload` | 是 | 持有互斥锁 |
| `wasm_runtime_on_frame` | 是 | 无锁，仅读取静态数据 |
| `wasm_runtime_on_timer` | 是 | 无锁，仅读取静态数据 |
| `wasm_runtime_get_info` | 是 | 持有互斥锁 |
| `wasm_runtime_set_manifest` | 是 | 持有互斥锁 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| WASM3 崩溃 | 高 | 恶意/错误 WASM 代码可能导致解释器崩溃 |
| 内存碎片 | 中 | PSRAM 长期分配/释放可能产生碎片 |
| 预算绕过 | 中 | 当前预算检查在调用后，无法中断长时间执行 |
| Host API 滥用 | 低 | 频繁调用 Host API 可能影响性能 |
| 栈溢出 | 低 | WASM 模块递归调用可能溢出 8KB 栈 |

### 6.2 边界条件

1. **WASM 二进制大小**: 最大 128 KB (`WASM_MAX_MODULE_SIZE`)
2. **模块数量**: 最大 4 个 (`WASM_MAX_MODULES`)
3. **每帧事件数**: 最大 16 个 (`WASM_MAX_EVENTS`)
4. **执行预算**: 默认 10ms，可配置
5. **子载波访问**: 超出范围的索引返回 0
6. **无权限访问**: 返回 0 或空操作

### 6.3 改进建议

#### 安全增强

1. **WASM 沙箱强化**
   ```c
   // 添加内存访问边界检查
   m3_SetMemoryLimit(runtime, max_memory_pages);
   
   // 禁用危险指令
   m3_DisableFloatingPoint(runtime);  // 如果不需要浮点
   ```

2. **执行时间硬限制**
   ```c
   // 使用硬件定时器中断
   // 超过预算时强制终止 WASM 执行
   void wasm_set_execution_alarm(uint32_t max_us);
   ```

3. **资源配额**
   ```c
   typedef struct {
       uint32_t max_memory_kb;
       uint32_t max_table_size;
       uint32_t max_globals;
   } wasm_resource_quota_t;
   ```

#### 性能优化

1. **AOT 编译缓存**
   - 将频繁使用的 WASM 模块预编译为本地代码
   - 减少解释执行开销

2. **批量事件发送**
   ```c
   // 累积多帧事件后批量发送
   #define WASM_BATCH_SEND_INTERVAL_MS 100
   ```

3. **零拷贝优化**
   - 探索 WASM3 的内存映射 API
   - 减少 Host API 调用时的数据复制

#### 功能扩展

1. **更多 Host API**
   ```c
   // FFT 加速 (使用 ESP-DSP)
   float csi_compute_fft_energy(int start_sc, int end_sc);
   
   // 机器学习推理 (使用 TensorFlow Lite Micro)
   float csi_run_tflite_model(int model_id, const float *input);
   
   // 网络请求
   int csi_http_post(const char *url, const uint8_t *data, int len);
   ```

2. **模块间通信**
   ```c
   // 允许模块订阅其他模块的事件
   int csi_subscribe_module_events(uint8_t module_id);
   void csi_publish_event(int event_type, float value);
   ```

3. **热更新支持**
   ```c
   // 不停机更新模块
   esp_err_t wasm_runtime_reload(uint8_t module_id, 
                                  const uint8_t *wasm_data, 
                                  uint32_t wasm_len);
   ```

#### 调试与监控

1. **性能分析接口**
   ```c
   typedef struct {
       uint32_t call_count;
       uint32_t total_us;
       uint32_t max_us;
       uint32_t host_api_calls;
   } wasm_profile_t;
   
   void wasm_runtime_get_profile(uint8_t module_id, wasm_profile_t *profile);
   ```

2. **WASM 调试支持**
   ```c
   // 支持 source map 和断点
   void wasm_runtime_set_debug_callback(wasm_debug_callback_t cb);
   ```

### 6.4 测试建议

1. **功能测试**: 验证所有 Host API 正确性
2. **压力测试**: 高频加载/卸载模块
3. **安全测试**: 恶意 WASM 二进制（无限循环、栈溢出）
4. **内存测试**: 长时间运行，检查内存泄漏
5. **性能测试**: 测量不同复杂度 WASM 模块的执行时间

### 6.5 已知限制

1. **WASM3 限制**: 不支持所有 WASM 提案（如 SIMD、多线程）
2. **浮点性能**: 软件浮点运算较慢
3. **内存限制**: 160 KB 每模块可能不足以运行复杂算法
4. **调试困难**: WASM 崩溃时堆栈跟踪不友好
