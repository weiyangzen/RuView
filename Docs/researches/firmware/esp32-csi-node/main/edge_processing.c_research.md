# edge_processing.c 研究文档

## 场景与职责

`edge_processing.c` 是 ESP32-S3 CSI 节点固件的核心边缘智能处理模块，实现了 ADR-039 架构决策。该模块在双核 ESP32-S3 上运行，实现了完整的 CSI（Channel State Information）信号处理管道，用于从 WiFi 信号中提取生命体征（呼吸、心率）、存在检测和跌倒检测等信息。

**核心定位**：
- **双核架构**：Core 0（WiFi 任务）生产 CSI 帧 → Core 1（DSP 任务）消费并处理
- **实时处理**：在设备端完成信号处理，减少云端传输带宽
- **多级处理**：支持 Tier 0（原始透传）、Tier 1（基础处理）、Tier 2（完整 DSP）三级处理模式

**典型应用场景**：
1. **智能家居**：检测房间内人员存在、呼吸/心率监测
2. **养老监护**：跌倒检测、长时间无活动报警
3. **医疗监测**：非接触式生命体征监测
4. **安防监控**：入侵检测、人员计数

---

## 功能点目的

### 1. 双核 SPSC 环形缓冲区
- **目的**：实现 Core 0 到 Core 1 的无锁数据传输
- **设计**：单生产者单消费者（SPSC）模式，避免互斥锁开销
- **容量**：16 个槽位，每个槽位最大 1024 字节 I/Q 数据

### 2. CSI 信号处理管道（11 步处理流程）
1. **相位提取**：从 I/Q 数据对中提取相位角
2. **相位解卷绕**：消除 2π 跳变，保持相位连续性
3. **Welford 方差跟踪**：每子载波实时统计方差
4. **Top-K 子载波选择**：选择方差最大的 K 个子载波
5. **双二阶 IIR 带通滤波**：分离呼吸（0.1-0.5 Hz）和心率（0.8-2.0 Hz）信号
6. **过零 BPM 估计**：通过过零检测估计呼吸率和心率
7. **存在检测**：自适应或固定阈值检测人员存在
8. **跌倒检测**：通过相位加速度检测跌倒事件
9. **多人生命体征**：通过子载波分组聚类支持最多 4 人
10. **Delta 压缩**：XOR + RLE 压缩减少传输带宽
11. **生命体征包广播**：32 字节数据包（magic 0xC5110002）

### 3. 多传感器融合（ADR-063）
- 支持 mmWave 雷达（MR60BHA2、LD2410）数据融合
- Kalman 风格融合：mmWave 80% + CSI 20%
- 48 字节融合数据包（magic 0xC5110004）

### 4. 特征向量输出（ADR-069）
- 8 维归一化特征向量
- 48 字节特征包（magic 0xC5110003）
- 用于机器学习模型输入

### 5. WASM 运行时集成（ADR-040）
- 向 WASM 模块暴露 CSI 数据
- 支持自定义算法热加载

---

## 具体技术实现

### 关键数据结构

#### SPSC 环形缓冲区
```c
typedef struct {
    uint8_t  iq_data[EDGE_MAX_IQ_BYTES]; // 1024 bytes
    uint16_t iq_len;
    int8_t   rssi;
    uint8_t  channel;
    uint32_t timestamp_us;
} edge_ring_slot_t;

typedef struct {
    edge_ring_slot_t slots[EDGE_RING_SLOTS]; // 16 slots
    volatile uint32_t head;  // 生产者写入（Core 0）
    volatile uint32_t tail;  // 消费者读取（Core 1）
} edge_ring_buf_t;
```

#### 双二阶 IIR 滤波器
```c
typedef struct {
    float b0, b1, b2;  // 分子系数
    float a1, a2;      // 分母系数（a0 = 1）
    float x1, x2;      // 输入延迟线
    float y1, y2;      // 输出延迟线
} edge_biquad_t;
```

**滤波器设计**：
- 采样率：20 Hz（典型 ESP32 CSI 回调频率）
- 呼吸带通：0.1 - 0.5 Hz（6-30 次/分钟）
- 心率带通：0.8 - 2.0 Hz（48-120 次/分钟）
- 二阶 Butterworth 设计

#### Welford 运行统计
```c
typedef struct {
    double mean;
    double m2;      // 方差计算中间值
    uint32_t count;
} edge_welford_t;
```
- 单遍算法，数值稳定
- 用于 Top-K 子载波选择

#### 生命体征数据包（32 字节）
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;          // 0xC5110002
    uint8_t  node_id;
    uint8_t  flags;          // Bit0=存在, Bit1=跌倒, Bit2=运动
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
```

### 核心算法实现

#### 1. 相位提取与解卷绕
```c
static inline float extract_phase(const uint8_t *iq, uint16_t idx) {
    int8_t i_val = (int8_t)iq[idx * 2];
    int8_t q_val = (int8_t)iq[idx * 2 + 1];
    return atan2f((float)q_val, (float)i_val);
}

static inline float unwrap_phase(float prev, float curr) {
    float diff = curr - prev;
    if (diff > M_PI)       diff -= 2.0f * M_PI;
    else if (diff < -M_PI) diff += 2.0f * M_PI;
    return prev + diff;
}
```

#### 2. 过零 BPM 估计
```c
static float estimate_bpm_zero_crossing(const float *history, uint16_t len,
                                        float sample_rate) {
    // 检测正向过零点
    // 计算平均周期
    // 转换为 BPM
}
```
- 使用 128 个过零点缓存
- 至少需要 2 个过零点才能估计

#### 3. Top-K 子载波选择
```c
static void update_top_k(uint16_t n_subcarriers) {
    // 部分插入排序，O(n*K)
    // 每 100 帧执行一次，分摊成本
}
```

#### 4. Delta 压缩（XOR + RLE）
```c
static uint16_t delta_compress(const uint8_t *curr, uint16_t len,
                               uint8_t *out, uint16_t out_max) {
    // 1. XOR 当前帧与前帧
    // 2. RLE 编码：[值, 计数] 对
    // 3. 仅当压缩后更小时才使用
}
```
- 压缩后数据包：10 字节头部 + 压缩数据
- Magic：0xC5110005

#### 5. 跌倒检测
```c
// 相位加速度检测
float velocity = s_phase_history[i0] - s_phase_history[i1];
float accel = fabsf(velocity - s_prev_phase_velocity);

// 去抖：需要 EDGE_FALL_CONSEC_MIN (3) 个连续帧超过阈值
// 冷却：EDGE_FALL_COOLDOWN_MS (5000ms) 内不重复触发
```

#### 6. 自适应校准
```c
// 前 EDGE_CALIB_FRAMES (1200) 帧用于校准
// 阈值 = mean + 3 * sigma
// 约 60 秒（20 Hz 采样率）
```

### 多人生命体征
```c
// 将 Top-K 子载波均分给最多 4 人
// 每人的子载波组独立跟踪相位历史
// 独立滤波和 BPM 估计
```

---

## 关键代码路径与文件引用

### 调用关系

```
main.c:193
    └── edge_processing_init()
            ├── 初始化配置和状态
            ├── 设计双二阶滤波器
            └── xTaskCreatePinnedToCore(edge_task, ..., Core 1)


csi_collector.c:200 (WiFi CSI 回调)
    └── edge_enqueue_csi() [Core 0]
            └── ring_push() [SPSC 写入]


edge_task() [Core 1]
    └── ring_pop()
            └── process_frame()
                    ├── extract_phase() / unwrap_phase()
                    ├── welford_update()
                    ├── update_top_k() [每 100 帧]
                    ├── biquad_process() [呼吸 + 心率]
                    ├── estimate_bpm_zero_crossing()
                    ├── calibration_update() [自适应校准]
                    ├── 跌倒检测
                    ├── update_multi_person_vitals()
                    ├── send_compressed_frame() [Tier >= 2]
                    ├── send_vitals_packet()
                    ├── send_feature_vector() [ADR-069]
                    └── wasm_runtime_on_frame() [ADR-040]
```

### 任务调度

| 任务 | 核心 | 优先级 | 栈大小 | 职责 |
|------|------|--------|--------|------|
| WiFi 任务 | 0 | 高 | - | CSI 采集、数据入队 |
| edge_task | 1 | 5 | 8KB | DSP 处理、生命体征提取 |

### 相关文件

| 文件 | 职责 |
|------|------|
| `edge_processing.h` | 数据结构定义、公共 API |
| `edge_processing.c` | 核心实现（1067 行） |
| `csi_collector.c` | CSI 采集、调用 `edge_enqueue_csi()` |
| `stream_sender.h` | UDP 发送接口 |
| `mmwave_sensor.h` | mmWave 传感器接口（ADR-063） |
| `wasm_runtime.h` | WASM 运行时接口（ADR-040） |
| `nvs_config.h` | 运行时配置 |

---

## 依赖与外部交互

### 头文件依赖

```c
#include "edge_processing.h"     // 自身头文件
#include "nvs_config.h"          // 运行时配置
#include "mmwave_sensor.h"       // mmWave 融合
#include "wasm_runtime.h"        // WASM 运行时
#include "stream_sender.h"       // UDP 发送
#include <math.h>                // atan2f, sinf, cosf, sqrtf
#include <string.h>              // memcpy, memset
#include "freertos/FreeRTOS.h"   // RTOS API
#include "freertos/task.h"
#include "esp_log.h"             // 日志
#include "esp_timer.h"           // 时间戳
#include "sdkconfig.h"           // 编译配置
```

### 外部模块交互

| 模块 | 交互方式 | 数据流向 |
|------|----------|----------|
| `csi_collector.c` | 被调用 | CSI 帧入队 |
| `stream_sender.c` | 调用 | 发送生命体征包 |
| `mmwave_sensor.c` | 调用/读取 | 获取 mmWave 状态 |
| `wasm_runtime.c` | 调用 | 传递处理后的 CSI 数据 |
| `display_task.c` | 被读取 | 提供生命体征数据 |

### 全局配置依赖

```c
// 来自 nvs_config.h
extern nvs_config_t g_nvs_config;
// 使用：g_nvs_config.node_id, edge_tier, presence_thresh 等
```

---

## 风险、边界与改进建议

### 已知风险

1. **栈溢出风险**
   - 历史问题：`process_frame` + `update_multi_person_vitals` 曾使用 ~6.5-7.5 KB 栈
   - 缓解：将大缓冲区移至静态存储（`s_scratch_br`, `s_scratch_hr`）
   - 现状：8KB 栈空间，节省 ~4KB

2. **任务看门狗触发**
   - 历史问题：高帧率下连续处理导致 IDLE1 饥饿
   - 缓解：添加 `EDGE_BATCH_LIMIT` (4) 批处理限制
   - 批处理后主动 yield 20ms

3. **环形缓冲区溢出**
   - 风险：Core 0 生产快于 Core 1 消费
   - 现状：记录 `s_ring_drops`，丢弃溢出帧

4. **数值稳定性**
   - Welford 算法使用 double 类型确保数值稳定
   - 相位解卷绕正确处理 2π 跳变

### 边界条件

| 场景 | 行为 |
|------|------|
| Tier = 0 | 不创建 DSP 任务，原始透传 |
| Top-K = 0 | 跳过处理，等待有效选择 |
| 历史长度 < 64 | 跳过 BPM 估计 |
| 校准中 | 使用默认阈值 0.05 |
| 无 mmWave | 发送标准 32 字节包 |
| 有 mmWave | 发送融合 48 字节包 |

### 性能指标

| 指标 | 值 | 备注 |
|------|-----|------|
| CSI 采样率 | ~20 Hz | 典型 ESP32 回调频率 |
| 生命体征发送间隔 | 可配置（默认 1000ms） | `vital_interval_ms` |
| Top-K 更新频率 | 每 100 帧 | 约 5 秒 |
| 校准时间 | 1200 帧 | 约 60 秒 |
| 任务栈大小 | 8 KB | 含静态缓冲区 |
| 环形缓冲区 | 16 槽 × 1KB | 16KB 总计 |

### 改进建议

1. **自适应采样率**
   - 根据检测到的活动水平动态调整处理频率
   - 空闲时降低功耗

2. **更精细的多人检测**
   - 使用聚类算法替代简单的子载波分组
   - 考虑人员位置跟踪

3. **机器学习集成**
   - 在设备端运行轻量级 ML 模型
   - 通过 WASM 运行时支持自定义模型

4. **压缩算法优化**
   - 评估 LZ4 或 zstd 替代 XOR+RLE
   - 考虑差分编码替代 XOR

5. **异常检测**
   - 添加生命体征异常检测
   - 支持紧急事件快速上报

6. **功耗优化**
   - 根据存在检测结果调整 WiFi 功率
   - 支持深度睡眠模式

7. **数值精度**
   - 评估定点数替代浮点数
   - 考虑 ESP32-S3 的向量指令加速

---

## 附录：相关 ADR

### ADR-039: Edge Intelligence — Dual-Core CSI Processing
- **决策**：在 Core 1 上运行专用 DSP 任务
- **架构**：SPSC 环形缓冲区 + 11 步处理管道
- **性能目标**：实时生命体征提取

### ADR-040: WASM Programmable Sensing
- **集成**：处理完成后调用 WASM 运行时
- **API**：暴露相位、幅度、方差、生命体征

### ADR-063: mmWave Sensor Fusion
- **传感器**：MR60BHA2 (60GHz), LD2410 (24GHz)
- **融合策略**：Kalman 风格加权平均
- **权重**：mmWave 80%, CSI 20%

### ADR-069: Feature Vector Packet
- **格式**：8 维归一化特征向量
- **用途**：机器学习输入
- **发送频率**：1 Hz

---

## 代码统计

- **总行数**：1067 行
- **核心函数**：`process_frame()` (~200 行), `edge_task()` (~40 行)
- **静态缓冲区**：
  - `s_scratch_br` / `s_scratch_hr`: 256 × 4 × 2 = 2KB
  - `s_ring`: 16 × (1024 + 8) ≈ 16KB
  - 其他状态数组：~5KB
