# edge_processing.h 深度研究文档

## 文件元数据
- **路径**: `firmware/esp32-csi-node/main/edge_processing.h`
- **大小**: 9,339 bytes
- **所属模块**: ESP32 CSI 固件 - 边缘智能处理接口
- **关联 ADR**: ADR-039 (边缘智能), ADR-063 (mmWave 融合), ADR-069 (特征向量)

---

## 场景与职责

### 核心职责
`edge_processing.h` 定义边缘处理模块的完整接口和数据结构：
1. **Magic 数字定义**: 数据包标识符
2. **缓冲区大小常量**: 环形缓冲区、历史长度等
3. **核心数据结构**: 环形缓冲区槽、滤波器状态、统计状态、vitals 包等
4. **公共 API**: 初始化、入队、数据获取

### 设计原则
- **自包含**: 最小化外部依赖
- **固定大小**: 所有缓冲区大小编译时确定，便于内存规划
- **二进制兼容**: 数据包结构使用 `__attribute__((packed))` 和 `_Static_assert`

---

## 功能点目的

### 1. Magic 数字定义
```c
#define EDGE_VITALS_MAGIC     0xC5110002  // Vitals 包
#define EDGE_COMPRESSED_MAGIC 0xC5110005  // 压缩 CSI 帧
#define EDGE_FEATURE_MAGIC    0xC5110003  // 特征向量包
#define EDGE_FUSED_MAGIC      0xC5110004  // 融合 vitals 包
```
**目的**: 数据包类型识别，便于聚合器解析

### 2. 缓冲区大小常量
```c
#define EDGE_RING_SLOTS        16     // SPSC 环形缓冲区槽数
#define EDGE_MAX_IQ_BYTES      1024   // 每槽最大 I/Q 字节数
#define EDGE_PHASE_HISTORY_LEN 256    // 相位历史缓冲区深度
#define EDGE_TOP_K             8      // Top-K 子载波数
#define EDGE_MAX_SUBCARRIERS   128    // 最大子载波数
#define EDGE_MAX_PERSONS       4      // 最大跟踪人数
```

### 3. 核心数据结构

#### SPSC 环形缓冲区
```c
typedef struct {
    uint8_t  iq_data[EDGE_MAX_IQ_BYTES];
    uint16_t iq_len;
    int8_t   rssi;
    uint8_t  channel;
    uint32_t timestamp_us;
} edge_ring_slot_t;

typedef struct {
    edge_ring_slot_t slots[EDGE_RING_SLOTS];
    volatile uint32_t head;
    volatile uint32_t tail;
} edge_ring_buf_t;
```

#### 双二阶 IIR 滤波器
```c
typedef struct {
    float b0, b1, b2;  // 分子系数
    float a1, a2;      // 分母系数 (a0 = 1)
    float x1, x2;      // 输入延迟线
    float y1, y2;      // 输出延迟线
} edge_biquad_t;
```

#### Welford 统计
```c
typedef struct {
    double mean;
    double m2;
    uint32_t count;
} edge_welford_t;
```

#### 单人 Vitals 状态
```c
typedef struct {
    float    phase_history[EDGE_PHASE_HISTORY_LEN];
    uint16_t history_len;
    uint16_t history_idx;
    float    breathing_bpm;
    float    heartrate_bpm;
    uint8_t  subcarrier_idx;
    bool     active;
} edge_person_vitals_t;
```

### 4. 数据包结构

#### Vitals 包 (32 字节)
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;          // 0xC5110002
    uint8_t  node_id;
    uint8_t  flags;          // Bit0=presence, Bit1=fall, Bit2=motion
    uint16_t breathing_rate; // BPM * 100
    uint32_t heartrate;      // BPM * 10000
    int8_t   rssi;
    uint8_t  n_persons;
    uint8_t  reserved[2];
    float    motion_energy;
    float    presence_score;
    uint32_t timestamp_ms;
    uint32_t reserved2;
} edge_vitals_pkt_t;

_Static_assert(sizeof(edge_vitals_pkt_t) == 32, "vitals packet must be 32 bytes");
```

#### 特征向量包 (48 字节)
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;        // 0xC5110003
    uint8_t  node_id;
    uint8_t  reserved;
    uint16_t seq;
    int64_t  timestamp_us;
    float    features[8];  // 8 维归一化特征
} edge_feature_pkt_t;

_Static_assert(sizeof(edge_feature_pkt_t) == 48, "feature packet must be 48 bytes");
```

#### 融合 Vitals 包 (48 字节)
```c
typedef struct __attribute__((packed)) {
    // 前 32 字节与 vitals 包布局兼容
    uint32_t magic;        // 0xC5110004
    uint8_t  node_id;
    uint8_t  flags;        // Bit3=mmwave_present
    uint16_t breathing_rate;
    uint32_t heartrate;
    int8_t   rssi;
    uint8_t  n_persons;
    uint8_t  mmwave_type;
    uint8_t  fusion_confidence;
    float    motion_energy;
    float    presence_score;
    uint32_t timestamp_ms;
    // mmWave 扩展 (16 字节)
    float    mmwave_hr_bpm;
    float    mmwave_br_bpm;
    float    mmwave_distance;
    uint8_t  mmwave_targets;
    uint8_t  mmwave_confidence;
    uint16_t reserved3;
    uint32_t reserved4;
} edge_fused_vitals_pkt_t;

_Static_assert(sizeof(edge_fused_vitals_pkt_t) == 48, "fused vitals must be 48 bytes");
```

### 5. 配置结构体
```c
typedef struct {
    uint8_t  tier;              // 处理层级: 0=raw, 1=basic, 2=full
    float    presence_thresh;   // 存在阈值 (0=自动校准)
    float    fall_thresh;       // 跌倒阈值 (相位加速度)
    uint16_t vital_window;      // BPM 估计窗口
    uint16_t vital_interval_ms; // Vitals 包发送间隔
    uint8_t  top_k_count;       // Top-K 子载波数
    uint8_t  power_duty;        // 电源占空比 (10-100%)
} edge_config_t;
```

### 6. 公共 API

#### 初始化
```c
esp_err_t edge_processing_init(const edge_config_t *cfg);
```

#### 数据入队 (Core 0 调用)
```c
bool edge_enqueue_csi(const uint8_t *iq_data, uint16_t iq_len,
                      int8_t rssi, uint8_t channel);
```

#### 数据获取 (线程安全)
```c
bool edge_get_vitals(edge_vitals_pkt_t *pkt);
void edge_get_multi_person(edge_person_vitals_t *persons, uint8_t *n_active);
void edge_get_phase_history(const float **out_buf, uint16_t *out_len, uint16_t *out_idx);
void edge_get_variances(float *out_variances, uint16_t n_subcarriers);
```

---

## 具体技术实现

### 二进制兼容性保证

#### 打包属性
```c
typedef struct __attribute__((packed)) { ... }
```
确保结构体无填充字节，布局紧凑。

#### 静态断言
```c
_Static_assert(sizeof(edge_vitals_pkt_t) == 32, "...");
```
编译时验证结构体大小，防止意外变化。

### 校准和检测常量
```c
#define EDGE_CALIB_FRAMES     1200   // ~60 秒 @ 20Hz
#define EDGE_CALIB_SIGMA_MULT 3.0f   // 阈值 = mean + 3*sigma
#define EDGE_FALL_COOLDOWN_MS 5000   // 跌倒告警冷却时间
#define EDGE_FALL_CONSEC_MIN  3      // 连续帧阈值
#define EDGE_BATCH_LIMIT      4      // 批处理帧数限制
```

---

## 关键代码路径与文件引用

### 包含关系
```
edge_processing.h
├── <stdint.h>
├── <stdbool.h>
└── "esp_err.h"
```

### 被包含关系
```
edge_processing.c    // 实现文件
display_ui.c         // 获取 vitals 数据
wasm_runtime.h       // 包含以获取 edge_vitals_pkt_t
main.c               // 调用初始化
```

---

## 依赖与外部交互

### 类型依赖
| 类型 | 来源 | 用途 |
|------|------|------|
| `esp_err_t` | `esp_err.h` | 错误码 |
| `uint32_t` | `<stdint.h>` | 计数器、时间戳 |
| `bool` | `<stdbool.h>` | 状态标志 |

### 模块交互
```
┌──────────────────┐
│  edge_processing.h │ (接口定义)
└────────┬─────────┘
         │
    ┌────┴────┬────────────┬────────────┐
    ▼         ▼            ▼            ▼
┌─────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐
│edge_processing.c│ │display_ui.c  │ │wasm_runtime.c│ │  main.c  │
│  (实现)   │ │ (UI数据)  │ │ (WASM接口)  │ │ (初始化) │
└─────────┘ └──────────┘ └──────────┘ └─────────┘
```

---

## 风险、边界与改进建议

### 结构体布局风险

#### 1. 浮点数二进制表示
**风险**: `float` 和 `double` 的二进制表示依赖于平台
**影响**: ESP32 (little-endian) 与服务器之间传输时可能需要字节序转换
**缓解**: 当前使用小端序传输，服务器端需相应处理

#### 2. 结构体版本兼容性
**风险**: 未来扩展可能破坏二进制兼容性
**影响**: 旧固件与新聚合器不兼容
**建议**: 添加版本字段
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;
    uint8_t  version;  // 新增: 协议版本
    // ...
} edge_vitals_pkt_v2_t;
```

### 边界条件

| 边界 | 当前定义 | 说明 |
|------|----------|------|
| MAX_IQ_BYTES = 1024 | 支持 512 个子载波 | 足够 ESP32 CSI |
| MAX_SUBCARRIERS = 128 | 小于 IQ 字节限制 | 实际使用子集 |
| PHASE_HISTORY_LEN = 256 | ~12.8 秒 @ 20Hz | 足够 BPM 估计 |
| TOP_K = 8 | 最多 8 个子载波 | 平衡精度和性能 |
| MAX_PERSONS = 4 | 最多 4 人 | 内存和计算限制 |

### 改进建议

#### 1. 添加更多 Magic 数字
```c
#define EDGE_RAW_CSI_MAGIC    0xC5110001  // 原始 CSI 帧
#define EDGE_ALERT_MAGIC      0xC5110006  // 告警事件
#define EDGE_DIAG_MAGIC       0xC5110007  // 诊断信息
```

#### 2. 扩展特征向量
```c
// ADR-069 扩展: 16 维特征
typedef struct __attribute__((packed)) {
    uint32_t magic;
    uint8_t  node_id;
    uint8_t  reserved;
    uint16_t seq;
    int64_t  timestamp_us;
    float    features[16];  // 扩展为 16 维
} edge_feature_v2_pkt_t;
```

#### 3. 配置验证
```c
// 添加配置有效性检查
static inline bool edge_config_valid(const edge_config_t *cfg) {
    return cfg != NULL && 
           cfg->tier <= 2 &&
           cfg->top_k_count <= EDGE_TOP_K &&
           cfg->vital_interval_ms >= 100;
}
```

#### 4. 错误码细化
```c
// 扩展错误码
#define EDGE_ERR_RING_FULL    1
#define EDGE_ERR_INVALID_CFG  2
#define EDGE_ERR_NO_MEM       3
```

#### 5. 统计接口
```c
// 暴露处理统计
typedef struct {
    uint32_t frames_processed;
    uint32_t frames_dropped;
    uint32_t vitals_sent;
    float    avg_processing_time_us;
} edge_stats_t;

void edge_get_stats(edge_stats_t *stats);
```

### 文档改进建议

#### 添加字段详细说明
```c
/**
 * @brief Vitals packet (32 bytes, wire format)
 * @note All multi-byte fields are little-endian
 * @note breathing_rate: fixed-point, divide by 100 to get BPM
 * @note heartrate: fixed-point, divide by 10000 to get BPM
 */
```
