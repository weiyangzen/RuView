# ESP32-CSI-Node Firmware 深度研究文档

## 目录
1. [场景与职责](#场景与职责)
2. [功能点目的](#功能点目的)
3. [具体技术实现](#具体技术实现)
4. [关键代码路径与文件引用](#关键代码路径与文件引用)
5. [依赖与外部交互](#依赖与外部交互)
6. [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 1.1 系统定位

ESP32-CSI-Node Firmware 是一个基于 ESP32-S3 的 WiFi CSI (Channel State Information) 数据采集与边缘计算固件，属于 RuView 项目的硬件感知层。该固件运行在 ESP32-S3 微控制器上，负责：

- **WiFi CSI 数据采集**：通过 ESP-IDF WiFi 驱动捕获信道状态信息
- **边缘信号处理**：在设备端进行实时 DSP 处理，提取生命体征（呼吸、心率）
- **多模态融合**：支持 mmWave 雷达传感器（MR60BHA2/LD2410）数据融合
- **可编程感知**：支持 WASM 模块热加载，实现自定义感知算法
- **集群协调**：通过 Swarm Bridge 与 Cognitum Seed 协调器通信

### 1.2 部署场景

| 场景 | 描述 |
|------|------|
| 智能家居 | 人体存在检测、跌倒监测、睡眠监测 |
| 养老监护 | 非接触式生命体征监测 |
| 安防监控 | 入侵检测、人员计数 |
| 科研实验 | WiFi 感知算法验证（配合 Mock CSI 模式）|

### 1.3 核心职责

```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32-CSI-Node Firmware                   │
├─────────────────────────────────────────────────────────────┤
│  Tier 0: CSI 采集层 (csi_collector.c)                       │
│    - WiFi 混杂模式监听                                       │
│    - CSI 回调帧序列化 (ADR-018 格式)                         │
│    - 多信道跳频 (ADR-029)                                    │
├─────────────────────────────────────────────────────────────┤
│  Tier 1: 网络传输层 (stream_sender.c)                       │
│    - UDP 流发送                                              │
│    - ENOMEM 退避机制                                         │
├─────────────────────────────────────────────────────────────┤
│  Tier 2: 边缘处理层 (edge_processing.c)                     │
│    - 双核 SPSC 环形缓冲区                                    │
│    - 相位提取与解卷绕                                        │
│    - 双二阶 IIR 带通滤波                                     │
│    - 零交叉 BPM 估计                                         │
│    - 存在/跌倒检测                                           │
│    - 多人生命体征追踪                                        │
│    - Delta 压缩 (XOR+RLE)                                    │
├─────────────────────────────────────────────────────────────┤
│  Tier 3: 可编程层 (wasm_runtime.c)                          │
│    - WASM3 解释器                                            │
│    - 热加载模块管理                                          │
│    - Host API (csi namespace)                               │
├─────────────────────────────────────────────────────────────┤
│  传感器融合 (mmwave_sensor.c)                               │
│    - UART 自动探测 (MR60BHA2/LD2410)                         │
│    - CSI + mmWave 数据融合                                   │
├─────────────────────────────────────────────────────────────┤
│  集群协调 (swarm_bridge.c)                                  │
│    - Cognitum Seed 注册                                      │
│    - 心跳与向量摄入                                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 功能点目的

### 2.1 CSI 数据采集 (ADR-018)

**目的**：从 ESP32 WiFi 驱动捕获原始 CSI 数据并序列化为标准二进制格式

**关键功能**：
- 混杂模式监听：捕获所有 802.11 帧的 CSI
- ADR-018 帧格式：20字节头部 + I/Q 数据
- 速率限制：20ms 最小发送间隔，避免 lwIP ENOMEM
- MAC 地址过滤：支持按源 MAC 过滤帧

### 2.2 边缘智能处理 (ADR-039)

**目的**：在设备端实时处理 CSI 数据，提取高阶特征，减少带宽

**关键功能**：
- **SPSC 环形缓冲区**：Core 0 (WiFi) 生产，Core 1 (DSP) 消费
- **相位处理**：提取、解卷绕、Welford 方差统计
- **滤波器组**：
  - 呼吸带通：0.1-0.5 Hz
  - 心率带通：0.8-2.0 Hz
- **生命体征估计**：零交叉算法计算 BPM
- **事件检测**：存在检测（自适应阈值）、跌倒检测（相位加速度）
- **多人追踪**：Top-K 子载波分组，最多 4 人

### 2.3 WASM 可编程感知 (ADR-040)

**目的**：支持运行时加载自定义感知算法，无需重新烧录固件

**关键功能**：
- WASM3 解释器：~100KB Flash，~10KB RAM
- 模块生命周期：load → start (on_init) → run (on_frame/on_timer) → stop → unload
- Host API (csi namespace)：12 个导入函数
- 资源限制：每模块 160KB PSRAM，10ms 帧预算
- RVF 容器：签名验证 + 清单元数据

### 2.4 mmWave 传感器融合 (ADR-063)

**目的**：通过独立传感器验证和补充 CSI 数据

**关键功能**：
- 自动探测：MR60BHA2 (115200 baud) 或 LD2410 (256000 baud)
- 数据融合：Kalman 风格加权（mmWave 80% + CSI 20%）
- 融合包格式：48字节，包含原始 mmWave 数据

### 2.5 集群桥接 (ADR-066)

**目的**：将边缘节点接入 Cognitum Seed 协调器，实现多区域协同

**关键功能**：
- 注册：节点上线通知
- 心跳：30秒间隔健康检查
- 向量摄入：5秒间隔特征向量上传
- 8维幸福度向量：presence、motion、breathing、heart rate 等

---

## 具体技术实现

### 3.1 ADR-018 CSI 帧格式

```c
// 20字节头部 + I/Q 数据
// [0..3]   Magic: 0xC5110001 (LE)
// [4]      Node ID
// [5]      Number of antennas
// [6..7]   Number of subcarriers (LE u16)
// [8..11]  Frequency MHz (LE u32)
// [12..15] Sequence number (LE u32)
// [16]     RSSI (i8)
// [17]     Noise floor (i8)
// [18..19] Reserved
// [20..]   I/Q data (raw bytes)
```

**关键代码** (`csi_collector.c:87-150`):
```c
size_t csi_serialize_frame(const wifi_csi_info_t *info, uint8_t *buf, size_t buf_len)
{
    // 频率计算：2.4GHz (2412+5*(ch-1)) 或 5GHz (5000+ch*5)
    uint32_t freq_mhz;
    if (channel >= 1 && channel <= 13) {
        freq_mhz = 2412 + (channel - 1) * 5;
    } else if (channel >= 36 && channel <= 177) {
        freq_mhz = 5000 + channel * 5;
    }
    // ... 序列化逻辑
}
```

### 3.2 SPSC 环形缓冲区实现

**数据结构** (`edge_processing.h:52-66`):
```c
typedef struct {
    uint8_t  iq_data[EDGE_MAX_IQ_BYTES];  // 1024 bytes
    uint16_t iq_len;
    int8_t   rssi;
    uint8_t  channel;
    uint32_t timestamp_us;
} edge_ring_slot_t;

typedef struct {
    edge_ring_slot_t slots[EDGE_RING_SLOTS];  // 16 slots
    volatile uint32_t head;  // Core 0 写入
    volatile uint32_t tail;  // Core 1 读取
} edge_ring_buf_t;
```

**无锁操作** (`edge_processing.c:52-86`):
```c
static inline bool ring_push(const uint8_t *iq, uint16_t len,
                             int8_t rssi, uint8_t channel)
{
    uint32_t next = (s_ring.head + 1) % EDGE_RING_SLOTS;
    if (next == s_ring.tail) {
        s_ring_drops++;
        return false;  // 满
    }
    // 写入数据...
    __sync_synchronize();  // 内存屏障
    s_ring.head = next;
    return true;
}
```

### 3.3 双二阶 IIR 滤波器

**设计** (`edge_processing.c:100-116`):
```c
static void biquad_bandpass_design(edge_biquad_t *bq, float fs,
                                   float f_lo, float f_hi)
{
    float w0 = 2.0f * M_PI * (f_lo + f_hi) / 2.0f / fs;
    float bw = 2.0f * M_PI * (f_hi - f_lo) / fs;
    float alpha = sinf(w0) * sinhf(logf(2.0f) / 2.0f * bw / sinf(w0));
    
    float a0_inv = 1.0f / (1.0f + alpha);
    bq->b0 =  alpha * a0_inv;
    bq->b1 =  0.0f;
    bq->b2 = -alpha * a0_inv;
    bq->a1 = -2.0f * cosf(w0) * a0_inv;
    bq->a2 =  (1.0f - alpha) * a0_inv;
}
```

**处理** (`edge_processing.c:118-127`):
```c
static inline float biquad_process(edge_biquad_t *bq, float x)
{
    float y = bq->b0 * x + bq->b1 * bq->x1 + bq->b2 * bq->x2
            - bq->a1 * bq->y1 - bq->a2 * bq->y2;
    bq->x2 = bq->x1;
    bq->x1 = x;
    bq->y2 = bq->y1;
    bq->y1 = y;
    return y;
}
```

### 3.4 零交叉 BPM 估计

**算法** (`edge_processing.c:187-214`):
```c
static float estimate_bpm_zero_crossing(const float *history, uint16_t len,
                                        float sample_rate)
{
    // 检测正零交叉
    for (uint16_t i = 1; i < len && n_cross < 128; i++) {
        if (history[i - 1] <= 0.0f && history[i] > 0.0f) {
            crossings[n_cross++] = i;
        }
    }
    
    // 计算平均周期
    float avg_period_samples = total_period / (float)(n_cross - 1);
    float freq_hz = sample_rate / avg_period_samples;
    return freq_hz * 60.0f;  // Hz to BPM
}
```

### 3.5 WASM Host API

**导入函数表** (`wasm_runtime.c:111-336`):

| 函数 | 签名 | 能力标志 | 描述 |
|------|------|----------|------|
| csi_get_phase | f(i) | READ_PHASE | 获取指定子载波相位 |
| csi_get_amplitude | f(i) | READ_AMPLITUDE | 获取指定子载波幅度 |
| csi_get_variance | f(i) | READ_VARIANCE | 获取指定子载波方差 |
| csi_get_bpm_breathing | f() | READ_VITALS | 获取呼吸率 |
| csi_get_bpm_heartrate | f() | READ_VITALS | 获取心率 |
| csi_get_presence | i() | READ_VITALS | 获取存在状态 |
| csi_get_motion_energy | f() | READ_VITALS | 获取运动能量 |
| csi_get_n_persons | i() | READ_VITALS | 获取人数 |
| csi_get_timestamp | i() | - | 获取时间戳(ms) |
| csi_emit_event | v(if) | EMIT_EVENTS | 发送事件 |
| csi_log | v(ii) | LOG | 日志输出 |
| csi_get_phase_history | i(ii) | READ_HISTORY | 获取相位历史 |

### 3.6 RVF 容器格式

**布局** (`rvf_parser.h:10-15`):
```
[Header: 32 bytes] [Manifest: 96 bytes] [WASM payload: N bytes]
[Ed25519 signature: 0 or 64 bytes] [Test vectors: M bytes]
```

**头部结构** (`rvf_parser.h:50-60`):
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;             // 0x01465652 "RVF\x01"
    uint16_t format_version;    // 1
    uint16_t flags;             // HAS_SIGNATURE, HAS_TEST_VECTORS
    uint32_t manifest_len;      // 96
    uint32_t wasm_len;
    uint32_t signature_len;     // 0 or 64
    uint32_t test_vectors_len;
    uint32_t total_len;
    uint32_t reserved;
} rvf_header_t;
```

**清单结构** (`rvf_parser.h:65-78`):
```c
typedef struct __attribute__((packed)) {
    char     module_name[32];
    uint16_t required_host_api;     // RVF_HOST_API_V1
    uint32_t capabilities;          // RVF_CAP_* bitmask
    uint32_t max_frame_us;          // 帧预算
    uint16_t max_events_per_sec;
    uint16_t memory_limit_kb;
    uint16_t event_schema_version;
    uint8_t  build_hash[32];        // WASM SHA-256
    uint16_t min_subcarriers;
    uint16_t max_subcarriers;
    char     author[10];
    uint8_t  _reserved[2];
} rvf_manifest_t;
```

### 3.7 mmWave 协议解析

**MR60BHA2 帧格式** (`mmwave_sensor.c:9-20`):
```
[0]    SOF = 0x01
[1-2]  Frame ID (uint16 BE)
[3-4]  Data Length (uint16 BE)
[5-6]  Frame Type (uint16 BE)
[7]    Header Checksum = ~XOR(bytes 0..6)
[8..N] Payload
[N+1]  Data Checksum = ~XOR(payload)

Frame types: 0x0A14=breathing, 0x0A15=heart rate, 
             0x0A16=distance, 0x0F09=presence
```

**LD2410 帧格式** (`mmwave_sensor.c:21-25`):
```
Header:  0xF4 0xF3 0xF2 0xF1
Length:  uint16 LE
Data:    [type 0xAA] [target_state] [moving_dist LE] [energy] ...
Footer:  0xF8 0xF7 0xF6 0xF5
```

### 3.8 Mock CSI 信号模型

**数学模型** (`mock_csi.h:10-12`):
```
A_k(t) = A_base + A_person * exp(-d_k^2 / sigma^2) + noise
phi_k(t) = phi_base + (2*pi*d / lambda) + breathing_mod(t) + noise
```

**场景定义** (`mock_csi.h:44-58`):
```c
typedef enum {
    MOCK_SCENARIO_EMPTY = 0,          // 空房间
    MOCK_SCENARIO_STATIC_PERSON = 1,  // 静止人员
    MOCK_SCENARIO_WALKING = 2,        // 行走
    MOCK_SCENARIO_FALL = 3,           // 跌倒
    MOCK_SCENARIO_MULTI_PERSON = 4,   // 多人
    MOCK_SCENARIO_CHANNEL_SWEEP = 5,  // 信道扫描
    MOCK_SCENARIO_MAC_FILTER = 6,     // MAC 过滤测试
    MOCK_SCENARIO_RING_OVERFLOW = 7,  // 环形缓冲区溢出
    MOCK_SCENARIO_BOUNDARY_RSSI = 8,  // RSSI 边界
    MOCK_SCENARIO_ZERO_LENGTH = 9,    // 零长度错误
    MOCK_SCENARIO_COUNT = 10,
    MOCK_SCENARIO_ALL = 255           // 顺序运行所有场景
} mock_scenario_t;
```

---

## 关键代码路径与文件引用

### 4.1 核心源文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `main/main.c` | 301 | 系统初始化、模块启动、主循环 |
| `main/csi_collector.c` | 420 | CSI 采集、ADR-018 序列化、信道跳频 |
| `main/csi_collector.h` | 85 | CSI 常量定义、API 声明 |
| `main/stream_sender.c` | 116 | UDP 发送、ENOMEM 退避 |
| `main/stream_sender.h` | 44 | 发送器 API |
| `main/edge_processing.c` | 1000+ | 边缘 DSP 完整实现 |
| `main/edge_processing.h` | 224 | 边缘处理数据结构、包格式 |
| `main/nvs_config.c` | 333 | NVS 配置加载、默认值 |
| `main/nvs_config.h` | 76 | 配置结构体定义 |

### 4.2 WASM 子系统

| 文件 | 行数 | 职责 |
|------|------|------|
| `main/wasm_runtime.c` | 867 | WASM3 运行时、Host API |
| `main/wasm_runtime.h` | 187 | 模块状态、配置常量 |
| `main/wasm_upload.c` | 432 | HTTP 上传端点 |
| `main/wasm_upload.h` | 27 | 上传 API |
| `main/rvf_parser.c` | 239 | RVF 容器解析、签名验证 |
| `main/rvf_parser.h` | 135 | RVF 格式定义 |

### 4.3 传感器与网络

| 文件 | 行数 | 职责 |
|------|------|------|
| `main/mmwave_sensor.c` | 571 | mmWave UART 驱动、协议解析 |
| `main/mmwave_sensor.h` | 83 | 传感器类型定义 |
| `main/swarm_bridge.c` | 327 | Seed 协调器客户端 |
| `main/swarm_bridge.h` | 67 | 桥接配置、向量维度 |
| `main/ota_update.c` | 266 | OTA HTTP 服务器 |
| `main/ota_update.h` | 33 | OTA API |

### 4.4 辅助模块

| 文件 | 行数 | 职责 |
|------|------|------|
| `main/power_mgmt.c` | 81 | 电源管理、轻睡眠 |
| `main/power_mgmt.h` | 35 | PM API |
| `main/display_task.c` | 175 | AMOLED 显示任务 |
| `main/display_task.h` | 29 | 显示 API |
| `main/mock_csi.c` | 696 | Mock CSI 生成器 |
| `main/mock_csi.h` | 107 | Mock 场景定义 |

### 4.5 测试与配置

| 文件 | 行数 | 职责 |
|------|------|------|
| `test/fuzz_csi_serialize.c` | 203 | CSI 序列化模糊测试 |
| `test/fuzz_edge_enqueue.c` | 217 | 环形缓冲区模糊测试 |
| `test/fuzz_nvs_config.c` | 8501 | NVS 配置模糊测试 |
| `main/Kconfig.projbuild` | 243 | 项目配置菜单 |
| `sdkconfig.defaults` | 33 | 默认 SDK 配置 |
| `provision.py` | 308 | NVS 配置烧录脚本 |

### 4.6 关键调用链

**CSI 数据流**:
```
wifi_csi_callback() [csi_collector.c:155]
  → csi_serialize_frame() [csi_collector.c:87]
  → stream_sender_send() [stream_sender.c:66]
  → edge_enqueue_csi() [edge_processing.c:940]
    → ring_push() [edge_processing.c:52]
      → edge_task() [edge_processing.c:899]
        → process_frame() [edge_processing.c:708]
          → biquad_process() [edge_processing.c:118]
          → estimate_bpm_zero_crossing() [edge_processing.c:187]
          → send_vitals_packet() [edge_processing.c:554]
          → wasm_runtime_on_frame() [wasm_runtime.c:646]
```

**WASM 模块生命周期**:
```
HTTP POST /wasm/upload [wasm_upload.c:85]
  → rvf_parse() / rvf_verify_signature() [rvf_parser.c:33,171]
  → wasm_runtime_load() [wasm_runtime.c:442]
  → wasm_runtime_start() [wasm_runtime.c:563]
    → m3_CallV(fn_on_init) [wasm_runtime.c:577]
  → wasm_runtime_on_frame() [wasm_runtime.c:646]
    → m3_CallV(fn_on_frame) [wasm_runtime.c:669]
```

---

## 依赖与外部交互

### 5.1 ESP-IDF 依赖

| 组件 | 用途 | 配置要求 |
|------|------|----------|
| `esp_wifi` | CSI 采集 | CONFIG_ESP_WIFI_CSI_ENABLED=y |
| `esp_timer` | 定时器回调 | 高精度微秒级计时 |
| `esp_http_server` | OTA/WASM HTTP | 端口 8032 |
| `esp_http_client` | Swarm Bridge | Seed 通信 |
| `esp_ota_ops` | 固件更新 | 双分区 OTA |
| `nvs_flash` | 配置存储 | 24KB NVS 分区 |
| `esp_pm` | 电源管理 | CONFIG_PM_ENABLE |
| `esp_lcd` | AMOLED 驱动 | CONFIG_DISPLAY_ENABLE |
| `driver/uart` | mmWave 通信 | UART_NUM_1 |

### 5.2 第三方组件

| 组件 | 版本 | 用途 | 来源 |
|------|------|------|------|
| WASM3 | latest | WASM 解释器 | github.com/wasm3/wasm3 |
| mbedtls | ESP-IDF 内置 | SHA-256、签名验证 | ESP-IDF |
| LVGL | v8+ | UI 渲染 | ESP-IDF 组件 |

### 5.3 网络协议

| 协议 | 端口 | 用途 |
|------|------|------|
| UDP | 可配置 (默认 5005) | CSI 原始数据、生命体征包 |
| HTTP | 8032 | OTA 更新、WASM 管理 |
| HTTP | 可配置 | Cognitum Seed API |

### 5.4 数据包格式

**Vitals 包 (32 bytes)**:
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
```

**Fused Vitals 包 (48 bytes)**:
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;          // 0xC5110004
    uint8_t  node_id;
    uint8_t  flags;
    uint16_t breathing_rate;
    uint32_t heartrate;
    int8_t   rssi;
    uint8_t  n_persons;
    uint8_t  mmwave_type;
    uint8_t  fusion_confidence;
    float    motion_energy;
    float    presence_score;
    uint32_t timestamp_ms;
    // mmWave 扩展 (16 bytes)
    float    mmwave_hr_bpm;
    float    mmwave_br_bpm;
    float    mmwave_distance;
    uint8_t  mmwave_targets;
    uint8_t  mmwave_confidence;
    uint16_t reserved3;
    uint32_t reserved4;
} edge_fused_vitals_pkt_t;
```

**Feature Vector 包 (48 bytes)**:
```c
typedef struct __attribute__((packed)) {
    uint32_t magic;          // 0xC5110003
    uint8_t  node_id;
    uint8_t  reserved;
    uint16_t seq;
    int64_t  timestamp_us;
    float    features[8];    // 8维归一化特征
} edge_feature_pkt_t;
```

### 5.5 硬件接口

| 接口 | 引脚 | 用途 |
|------|------|------|
| WiFi | 内置 | CSI 数据采集 |
| UART1 | TX=17, RX=18 (可配置) | mmWave 传感器 |
| QSPI | CS=6, CLK=47, D0=18, D1=7, D2=48, D3=5 | AMOLED 显示 |
| I2C | SDA=3, SCL=2 | 触摸屏 |

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存风险

| 风险 | 位置 | 描述 | 缓解措施 |
|------|------|------|----------|
| lwIP ENOMEM | stream_sender.c:95 | UDP 发送过快导致 pbuf 耗尽 | 100ms 退避机制 |
| 栈溢出 | edge_processing.c | DSP 任务栈使用 ~6.5-7.5KB / 8KB | 静态缓冲区移至堆 |
| PSRAM 碎片 | wasm_runtime.c | WASM 模块动态分配 | 预分配 160KB 固定区域 |
| 环形缓冲区溢出 | edge_processing.c | 高帧率下 Core 1 处理不及 | 16 槽位 SPSC，丢弃计数 |

#### 6.1.2 数值边界

| 参数 | 最小值 | 最大值 | 默认值 | 超限行为 |
|------|--------|--------|--------|----------|
| CSI 帧大小 | 20 | 2076 | - | 缓冲区拒绝 |
| I/Q 长度 | 0 | 1024 | 104 | 截断至 1024 |
| 子载波数 | 1 | 128 | 52 | 数组越界保护 |
| 呼吸率 | 6 | 40 BPM | - | 钳制 |
| 心率 | 40 | 180 BPM | - | 钳制 |
| 跌倒阈值 | 0.1 | 50 rad/s² | 15 | 可调参数 |

#### 6.1.3 并发风险

| 场景 | 风险 | 缓解 |
|------|------|------|
| CSI 回调 vs edge_task | 数据竞争 | SPSC 无锁队列 + 内存屏障 |
| WASM 加载 vs on_frame | 模块状态不一致 | 互斥锁保护状态转换 |
| mmWave UART vs 读取 | 数据竞争 | 静态状态变量，消费者复制 |

### 6.2 边界条件

#### 6.2.1 WiFi 边界

- **信道范围**：1-14 (2.4GHz), 36-177 (5GHz)
- **跳频 dwell 时间**：最小 10ms，默认 50ms
- **CSI 回调速率**：100-500+ 次/秒（混杂模式）
- **发送速率限制**：最小 20ms 间隔（50Hz）

#### 6.2.2 DSP 边界

- **采样率假设**：20 Hz（典型 ESP32 CSI）
- **相位历史**：256 帧（12.8 秒 @ 20Hz）
- **校准帧数**：1200 帧（60 秒）
- **Top-K 选择**：最多 8 个子载波
- **多人追踪**：最多 4 人

#### 6.2.3 WASM 边界

- **模块数**：最多 4 个并发
- **模块大小**：最大 128 KB
- **栈大小**：8 KB/模块
- **帧预算**：默认 10ms
- **连续预算故障**：10 次后停止模块

### 6.3 改进建议

#### 6.3.1 性能优化

1. **DSP 优化**
   - 当前 Top-K 选择使用 O(n*K) 插入排序，可考虑堆排序优化
   - BPM 估计使用零交叉法，可探索自相关或 FFT 提高精度
   - 添加可配置的采样率自适应（当前固定 20Hz 假设）

2. **内存优化**
   - 考虑使用 ESP32-S3 的向量指令加速 IIR 滤波
   - PSRAM 使用双缓冲减少拷贝

#### 6.3.2 功能增强

1. **CSI 采集**
   - 实现 NDP 帧注入（当前为占位符）
   - 支持 MIMO 多天线 CSI（当前硬编码单天线）
   - 添加 CSI 质量指标（SNR、相关性）

2. **边缘智能**
   - 添加机器学习模型推理（TensorFlow Lite Micro）
   - 支持自定义事件检测规则引擎
   - 添加历史数据本地缓存（SPIFFS）

3. **WASM 运行时**
   - 实现 WASI 子集支持文件/网络访问
   - 添加模块间通信机制
   - 支持 WASM 模块热更新（不停机替换）

#### 6.3.3 可靠性改进

1. **错误处理**
   - 添加看门狗超时恢复机制
   - 实现关键模块崩溃自动重启
   - 添加运行时断言和诊断日志

2. **安全加固**
   - 实现完整的 Ed25519 验证（当前使用 SHA-256-HMAC 替代）
   - 添加 OTA 签名验证
   - 实现配置加密存储（NVS 加密）

#### 6.3.4 测试覆盖

1. **单元测试**
   - 当前仅有模糊测试，需添加单元测试框架
   - 添加 DSP 算法 golden data 测试
   - 添加 WASM Host API 契约测试

2. **集成测试**
   - 扩展 Mock CSI 场景覆盖
   - 添加多节点 TDM 协调测试
   - 添加长时间稳定性测试（24+ 小时）

### 6.4 技术债务

| 项目 | 位置 | 优先级 | 描述 |
|------|------|--------|------|
| NDP 注入 | csi_collector.c:384 | 中 | TODO: 实现完整 802.11 NDP 帧构造 |
| Ed25519 | rvf_parser.c:186-201 | 高 | 使用 SHA-256-HMAC 替代真实 Ed25519 |
| MIMO 支持 | csi_collector.c:93 | 低 | 硬编码单天线 |
| 采样率硬编码 | edge_processing.c:717 | 中 | 20Hz 假设未经验证 |

---

## 附录

### A. 缩写表

| 缩写 | 全称 |
|------|------|
| CSI | Channel State Information |
| DSP | Digital Signal Processing |
| BPM | Beats Per Minute |
| SPSC | Single-Producer Single-Consumer |
| IIR | Infinite Impulse Response |
| WASM | WebAssembly |
| RVF | RuVector Format |
| NVS | Non-Volatile Storage |
| OTA | Over-The-Air |
| TDM | Time Division Multiplexing |
| AMOLED | Active-Matrix Organic Light-Emitting Diode |

### B. 参考文档

- `firmware/esp32-csi-node/main/*.c` - 源代码实现
- `firmware/esp32-csi-node/main/*.h` - 头文件定义
- `firmware/esp32-csi-node/main/Kconfig.projbuild` - 配置选项
- `firmware/esp32-csi-node/test/fuzz_*.c` - 模糊测试目标

---

*文档生成时间：2026-04-05*
*研究范围：firmware/esp32-csi-node 目录下所有代码、配置、测试文件*
