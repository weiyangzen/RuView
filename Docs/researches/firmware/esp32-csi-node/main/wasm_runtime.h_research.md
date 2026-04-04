# wasm_runtime.h 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`wasm_runtime.h` 是 ADR-040 Tier 3 WASM 可编程感知运行时的公共接口头文件，定义了 WASM 模块管理、事件输出格式和 Host API 契约。

### 1.2 设计目标
- **模块化**: 清晰的模块生命周期管理接口
- **可扩展**: 支持最多 4 个并发 WASM 模块（可配置）
- **安全**: 能力模型（Capability-based）访问控制
- **可观测**: 详细的模块状态和性能统计

### 1.3 在系统中的位置
```
应用层 (main.c, wasm_upload.c)
    ↓
wasm_runtime.h (本模块接口)
    ↓
wasm_runtime.c (WASM3 运行时封装)
    ↓
WASM3 解释器
    ↓
WASM 用户模块
```

---

## 2. 功能点目的

### 2.1 核心数据结构

#### `wasm_module_state_t` - 模块状态枚举
```c
typedef enum {
    WASM_MODULE_EMPTY = 0,   // 槽位空闲
    WASM_MODULE_LOADED,      // 已加载，未启动
    WASM_MODULE_RUNNING,     // 运行中
    WASM_MODULE_STOPPED,     // 已停止
    WASM_MODULE_ERROR,       // 错误状态
} wasm_module_state_t;
```

#### `wasm_event_t` - 事件结构
```c
typedef struct __attribute__((packed)) {
    uint8_t event_type;      // 事件类型 (应用定义)
    float   value;           // 事件值
} wasm_event_t;              // 5 字节， packed
```

#### `wasm_output_pkt_t` - 输出包
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;          // WASM_OUTPUT_MAGIC = 0xC5110004
    uint8_t  node_id;        // ESP32 节点 ID
    uint8_t  module_id;      // 模块槽位索引
    uint16_t event_count;    // 事件数量
    wasm_event_t events[16]; // 事件数组
} wasm_output_pkt_t;
```

#### `wasm_module_info_t` - 模块信息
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
    char                module_name[32];   // 模块名称
    uint32_t            capabilities;      // 能力掩码
    uint32_t            manifest_budget_us;// 预算限制
} wasm_module_info_t;
```

### 2.2 配置常量

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `WASM_MAX_MODULES` | 4 | 最大并发模块数 (Kconfig 可配置) |
| `WASM_MAX_MODULE_SIZE` | 128 KB | 最大 WASM 二进制大小 |
| `WASM_STACK_SIZE` | 8 KB | WASM 执行栈大小 |
| `WASM_OUTPUT_MAGIC` | 0xC5110004 | 输出包魔数 |
| `WASM_MAX_EVENTS` | 16 | 每帧最大事件数 |
| `WASM_FRAME_BUDGET_US` | 10000 | 每帧预算 (10ms) |
| `WASM_ARENA_SIZE` | 160 KB | 每模块 PSRAM 分配 |

### 2.3 服务接口

| 函数 | 用途 |
|------|------|
| `wasm_runtime_init()` | 初始化运行时，分配 PSRAM |
| `wasm_runtime_load()` | 加载 WASM 二进制到槽位 |
| `wasm_runtime_start()` | 启动模块，调用 on_init |
| `wasm_runtime_stop()` | 停止模块执行 |
| `wasm_runtime_unload()` | 卸载模块，释放资源 |
| `wasm_runtime_on_frame()` | 每帧调用所有运行中模块 |
| `wasm_runtime_on_timer()` | 定时器回调 |
| `wasm_runtime_get_info()` | 查询所有模块状态 |
| `wasm_runtime_set_manifest()` | 应用 RVF Manifest 元数据 |

---

## 3. 具体技术实现

### 3.1 配置覆盖机制

```c
#ifdef CONFIG_WASM_MAX_MODULES
#define WASM_MAX_MODULES CONFIG_WASM_MAX_MODULES
#else
#define WASM_MAX_MODULES 4
#endif
```

这种设计允许：
1. 通过 Kconfig 在编译时配置
2. 无 Kconfig 时使用合理的默认值
3. 向后兼容（旧配置不会破坏编译）

### 3.2 内存对齐考虑

```c
typedef struct __attribute__((packed)) {
    uint32_t magic;      // 4 字节对齐
    uint8_t  node_id;    // 1 字节
    uint8_t  module_id;  // 1 字节
    uint16_t event_count;// 2 字节 (对齐到 4 字节边界)
    wasm_event_t events[16]; // 16 × 5 = 80 字节
} wasm_output_pkt_t;
// 总大小: 4 + 1 + 1 + 2 + 80 = 88 字节
```

使用 `packed` 属性确保网络传输格式一致，但可能降低访问性能（在 ESP32 上影响较小）。

### 3.3 接口契约

#### `wasm_runtime_load`
```c
esp_err_t wasm_runtime_load(const uint8_t *wasm_data, uint32_t wasm_len,
                            uint8_t *module_id);
```
- **前置条件**: 运行时已初始化
- **后置条件**: 模块状态为 `WASM_MODULE_LOADED`
- **错误码**:
  - `ESP_ERR_INVALID_ARG`: 参数无效
  - `ESP_ERR_INVALID_SIZE`: 二进制过大
  - `ESP_ERR_NO_MEM`: 无空闲槽位
  - `ESP_ERR_INVALID_STATE`: WASM 解析/链接失败

#### `wasm_runtime_on_frame`
```c
void wasm_runtime_on_frame(const float *phases, const float *amplitudes,
                           const float *variances, uint16_t n_sc,
                           const edge_vitals_pkt_t *vitals);
```
- **调用上下文**: DSP 任务 (Core 1)
- **调用频率**: ~20 Hz (与 CSI 帧率相同)
- **线程安全**: 是（设计为无锁读取）
- **阻塞性**: 否（但执行时间受预算限制）

---

## 4. 关键代码路径与文件引用

### 4.1 头文件包含关系

```
wasm_runtime.h
    ↑
    ├── wasm_runtime.c (实现)
    │
    ├── main.c:27 (应用层)
    │   #include "wasm_runtime.h"
    │
    ├── wasm_upload.c:24 (HTTP 上传)
    │   #include "wasm_runtime.h"
    │
    └── edge_processing.c:26 (DSP 层)
        #include "wasm_runtime.h"
```

### 4.2 使用场景

#### 场景1: 运行时初始化 (main.c)
```c
// main.c:212-241
esp_err_t wasm_ret = wasm_runtime_init();
if (wasm_ret != ESP_OK) {
    ESP_LOGW(TAG, "WASM runtime init failed: %s", esp_err_to_name(wasm_ret));
} else {
    if (ota_server != NULL) {
        wasm_upload_register(ota_server);  // 注册 HTTP 端点
    }
    
    // 创建定时器调用 on_timer
    esp_timer_create_args_t timer_args = {
        .callback = (void (*)(void *))wasm_runtime_on_timer,
        .arg = NULL,
        .dispatch_method = ESP_TIMER_TASK,
        .name = "wasm_timer",
    };
    esp_timer_create(&timer_args, &s_wasm_timer);
    esp_timer_start_periodic(s_wasm_timer, 1000000ULL);  // 1 秒
}
```

#### 场景2: 每帧调用 (edge_processing.c)
```c
// edge_processing.c:873-892
if (s_cfg.tier >= 2 && s_pkt_valid) {
    // 提取幅度
    float amplitudes[EDGE_MAX_SUBCARRIERS];
    for (uint16_t sc = 0; sc < n_subcarriers; sc++) {
        int8_t i_val = (int8_t)slot->iq_data[sc * 2];
        int8_t q_val = (int8_t)slot->iq_data[sc * 2 + 1];
        amplitudes[sc] = sqrtf((float)(i_val * i_val + q_val * q_val));
    }
    
    // 提取方差
    float variances[EDGE_MAX_SUBCARRIERS];
    for (uint16_t sc = 0; sc < n_subcarriers; sc++) {
        variances[sc] = (float)welford_variance(&s_subcarrier_var[sc]);
    }
    
    // 调用 WASM 运行时
    wasm_runtime_on_frame(phases, amplitudes, variances,
                          n_subcarriers,
                          (const edge_vitals_pkt_t *)&s_latest_pkt);
}
```

#### 场景3: 模块管理 (wasm_upload.c)
```c
// wasm_upload.c:140-168
err = wasm_runtime_load(parsed.wasm_data, parsed.wasm_len, &module_id);
if (err != ESP_OK) { /* 处理错误 */ }

wasm_runtime_set_manifest(module_id,
                           parsed.manifest->module_name,
                           parsed.manifest->capabilities,
                           parsed.manifest->max_frame_us);

err = wasm_runtime_start(module_id);
```

### 4.3 配置来源

**Kconfig 选项** (通过 `sdkconfig.h`):
```
CONFIG_WASM_ENABLE=y
CONFIG_WASM_MAX_MODULES=4
CONFIG_WASM_FRAME_BUDGET_US=10000
CONFIG_WASM_TIMER_INTERVAL_MS=1000
```

**NVS 配置** (`nvs_config.h:48-52`):
```c
uint8_t  wasm_max_modules;     // 最大模块数
uint8_t  wasm_verify;          // 是否验证签名
uint8_t  wasm_pubkey[32];      // Ed25519 公钥
uint8_t  wasm_pubkey_valid;    // 公钥是否有效
```

---

## 5. 依赖与外部交互

### 5.1 标准库依赖

```c
#include <stdint.h>   // 标准整数类型
#include <stdbool.h>  // bool 类型
```

### 5.2 ESP-IDF 依赖

```c
#include "esp_err.h"           // esp_err_t
#include "edge_processing.h"   // edge_vitals_pkt_t
```

### 5.3 内部模块依赖

**`edge_processing.h`** 提供:
- `edge_vitals_pkt_t`: 生命体征数据包结构
- `EDGE_PHASE_HISTORY_LEN`: 相位历史缓冲区长度
- `EDGE_MAX_SUBCARRIERS`: 最大子载波数

### 5.4 与 edge_processing.h 的耦合

**耦合点**:
```c
void wasm_runtime_on_frame(const float *phases, const float *amplitudes,
                           const float *variances, uint16_t n_sc,
                           const edge_vitals_pkt_t *vitals);
```

**耦合原因**:
- WASM 运行时直接消费 DSP 层处理结果
- 避免重复计算相位、幅度、方差

**解耦建议** (未来):
```c
// 引入抽象数据接口
typedef struct {
    const float *phases;
    const float *amplitudes;
    const float *variances;
    uint16_t n_sc;
    const void *vitals;  // 不透明指针
} wasm_csi_frame_t;

void wasm_runtime_on_frame_v2(const wasm_csi_frame_t *frame);
```

---

## 6. 风险、边界与改进建议

### 6.1 接口设计风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 固定事件数组大小 | `events[16]` 无法动态扩展 | 高频率事件可能丢失 |
| 硬编码魔数 | `0xC5110004` 与其他魔数冲突风险 | 低（已协调） |
| 模块名称长度 | 32 字节可能不足以描述复杂模块 | 中 |
| 与 edge_processing 耦合 | 依赖特定结构体 | 中 |

### 6.2 边界条件

1. **module_id 范围**: 0 到 `WASM_MAX_MODULES-1`
2. **event_type 范围**: 0-255 (uint8_t)
3. **value 范围**: IEEE 754 float 全范围
4. **event_count 范围**: 0-16，超出部分被丢弃
5. **binary_size 范围**: 0-128 KB
6. **frame_count 回绕**: uint32_t，约 2 年后回绕（20Hz）

### 6.3 改进建议

#### 接口增强

1. **动态事件缓冲区**
   ```c
   // 允许模块请求更大的事件缓冲区
   esp_err_t wasm_runtime_set_event_buffer_size(uint8_t module_id, 
                                                 uint8_t max_events);
   ```

2. **模块优先级**
   ```c
   typedef enum {
       WASM_PRIO_LOW = 0,
       WASM_PRIO_NORMAL = 1,
       WASM_PRIO_HIGH = 2,
   } wasm_priority_t;
   
   esp_err_t wasm_runtime_set_priority(uint8_t module_id, 
                                       wasm_priority_t prio);
   ```

3. **异步事件接口**
   ```c
   // 允许模块从 on_timer 生成事件
   typedef void (*wasm_async_event_cb_t)(uint8_t module_id, 
                                         const wasm_event_t *event);
   void wasm_runtime_set_async_event_callback(wasm_async_event_cb_t cb);
   ```

#### 配置改进

1. **运行时配置结构**
   ```c
   typedef struct {
       uint8_t max_modules;
       uint32_t frame_budget_us;
       uint32_t arena_size_kb;
       uint32_t stack_size_kb;
   } wasm_runtime_config_t;
   
   esp_err_t wasm_runtime_init_ex(const wasm_runtime_config_t *cfg);
   ```

2. **模块间隔离配置**
   ```c
   typedef struct {
       uint8_t isolate_memory;      // 独立内存空间
       uint8_t isolate_events;      // 事件隔离
       uint8_t allow_imports;       // 允许导入其他模块
   } wasm_isolation_config_t;
   ```

#### 调试支持

1. **跟踪接口**
   ```c
   typedef enum {
       WASM_TRACE_NONE = 0,
       WASM_TRACE_CALLS = 1,      // 函数调用
       WASM_TRACE_MEMORY = 2,     // 内存访问
       WASM_TRACE_HOST_API = 4,   // Host API 调用
   } wasm_trace_flags_t;
   
   void wasm_runtime_set_trace(uint8_t module_id, wasm_trace_flags_t flags);
   ```

2. **快照支持**
   ```c
   // 保存/恢复模块状态
   esp_err_t wasm_runtime_snapshot(uint8_t module_id, 
                                   uint8_t **out_data, 
                                   uint32_t *out_len);
   esp_err_t wasm_runtime_restore(uint8_t module_id, 
                                  const uint8_t *data, 
                                  uint32_t len);
   ```

### 6.4 向后兼容性

当前接口设计应考虑未来扩展：

```c
// 版本化 API
#define WASM_RUNTIME_API_VERSION 1

// 未来版本新增功能
#if WASM_RUNTIME_API_VERSION >= 2
esp_err_t wasm_runtime_load_v2(const uint8_t *wasm_data, 
                               uint32_t wasm_len,
                               const wasm_load_options_t *options,
                               uint8_t *module_id);
#endif
```

### 6.5 文档改进

1. **Host API 完整文档**
   ```c
   /**
    * @brief 获取指定子载波的相位值
    * 
    * @param subcarrier 子载波索引 (0 到 n_sc-1)
    * @return 相位值 (弧度)，范围 [-π, π]
    * @note 超出范围的索引返回 0
    * @note 需要 RVF_CAP_READ_PHASE 能力
    * @note 在 on_frame 调用期间有效
    */
   float csi_get_phase(int32_t subcarrier);
   ```

2. **生命周期状态机图**
   ```
   [EMPTY] --load()--> [LOADED] --start()--> [RUNNING]
                              ^--stop()--|
                              |--unload()--> [EMPTY]
   [RUNNING] --error--> [ERROR] --unload()--> [EMPTY]
   ```

3. **性能预算指南**
   ```c
   /**
    * @note 性能预算指南:
    *   - on_frame: 默认 10ms，建议 < 5ms 以留余量
    *   - on_timer: 无严格限制，但建议 < 100ms
    *   - Host API 调用: 每个约 1-10μs
    *   - 内存访问: 尽量顺序访问以提高缓存命中率
    */
   ```
