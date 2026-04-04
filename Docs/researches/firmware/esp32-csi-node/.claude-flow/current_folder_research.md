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

`firmware/esp32-csi-node/` 是 RuView 项目的 ESP32-S3 固件实现，用于 WiFi CSI (Channel State Information) 数据采集、边缘智能处理和 UDP 流式传输。该固件运行在 ESP32-S3 硬件上，构成分布式感知网络的边缘节点。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **CSI 数据采集** | 通过 WiFi 混杂模式捕获 802.11 帧的 CSI 数据 |
| **边缘信号处理** | 双核架构：Core 0 采集，Core 1 执行 DSP 管道 |
| **生命体征提取** | 呼吸率、心率、存在检测、跌倒检测 |
| **多传感器融合** | 集成 60GHz mmWave 传感器 (MR60BHA2/LD2410) |
| **WASM 可编程层** | 支持热加载 WebAssembly 感知算法模块 |
| **网络传输** | UDP 流式发送序列化 CSI 帧和生命体征包 |
| **OTA 更新** | HTTP 服务器支持固件无线更新 |
| **集群协调** | 通过 Swarm Bridge 与 Cognitum Seed 协调 |

### 1.3 部署场景

- **智能家居**：人体存在检测、跌倒监测、睡眠监测
- **养老护理**：非接触式生命体征监测
- **安防监控**：入侵检测、人员计数
- **医疗监测**：呼吸/心率异常预警

---

## 功能点目的

### 2.1 分层架构设计

```
┌─────────────────────────────────────────────────────────────┐
│ Tier 3: WASM 可编程感知层 (ADR-040)                          │
│  - 热加载 Rust/WASM 模块                                      │
│  - 自定义感知算法 (on_init/on_frame/on_timer)                │
├─────────────────────────────────────────────────────────────┤
│ Tier 2: 边缘智能处理 (ADR-039)                               │
│  - 相位提取与解缠绕                                           │
│  - Biquad IIR 带通滤波                                        │
│  - 零交叉 BPM 估计                                            │
│  - Top-K 子载波选择                                           │
│  - 多目标生命体征追踪                                         │
├─────────────────────────────────────────────────────────────┤
│ Tier 1: CSI 数据采集 (ADR-018/029)                           │
│  - WiFi 混杂模式                                              │
│  - 多频段信道跳变                                             │
│  - NDP 帧注入                                                 │
├─────────────────────────────────────────────────────────────┤
│ Tier 0: 硬件抽象层                                           │
│  - ESP32-S3 WiFi 驱动                                         │
│  - mmWave UART 驱动                                           │
│  - AMOLED 显示驱动 (可选)                                     │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 关键功能模块

#### 2.2.1 CSI 采集与序列化 (ADR-018)

**目的**：将 ESP-IDF 的 CSI 回调数据转换为标准化的二进制帧格式，便于网络传输和后续处理。

**数据流**：
```
WiFi CSI Callback → csi_serialize_frame() → UDP Socket → Aggregator
```

**帧格式** (20 字节头 + I/Q 数据)：
```c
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

#### 2.2.2 边缘 DSP 管道 (ADR-039)

**目的**：在设备端执行信号处理，减少带宽需求，实现实时响应。

**处理流程**：
1. **相位提取**：从 I/Q 数据计算 `atan2(Q, I)`
2. **相位解缠绕**：消除 2π 跳变，保持连续性
3. **Welford 方差统计**：追踪各子载波动态
4. **Top-K 选择**：选择方差最大的 K 个子载波
5. **Biquad 滤波**：呼吸带 (0.1-0.5 Hz) 和心率带 (0.8-2.0 Hz)
6. **BPM 估计**：零交叉算法计算呼吸率和心率
7. **存在检测**：自适应阈值校准 (1200 帧环境学习)
8. **跌倒检测**：相位加速度阈值 + 去抖动 (5 秒冷却)

#### 2.2.3 多传感器融合 (ADR-063)

**目的**：结合 WiFi CSI 和 mmWave 雷达优势，提高检测精度。

**融合策略** (Kalman-style)：
- 心率：mmWave 80% + CSI 20% (mmWave 更精确)
- 呼吸率：mmWave 80% + CSI 20%
- 存在检测：两者逻辑或

**支持的传感器**：
- Seeed MR60BHA2 (60GHz)：心率、呼吸、距离、存在
- HLK-LD2410 (24GHz)：存在、距离

#### 2.2.4 WASM 运行时 (ADR-040)

**目的**：允许动态加载自定义感知算法，无需重新烧录固件。

**Host API** (WASM 模块可调用)：
```rust
// CSI 数据读取
fn csi_get_phase(subcarrier: i32) -> f32;
fn csi_get_amplitude(subcarrier: i32) -> f32;
fn csi_get_variance(subcarrier: i32) -> f32;
fn csi_get_phase_history(buf_ptr: i32, max_len: i32) -> i32;

// 生命体征读取
fn csi_get_bpm_breathing() -> f32;
fn csi_get_bpm_heartrate() -> f32;
fn csi_get_presence() -> i32;
fn csi_get_motion_energy() -> f32;
fn csi_get_n_persons() -> i32;

// 事件输出
fn csi_emit_event(event_type: i32, value: f32);
fn csi_log(ptr: i32, len: i32);
fn csi_get_timestamp() -> i32;
```

**模块生命周期**：
```
Upload (RVF container) → Parse → Verify Signature → Load → on_init() → 
Running (on_frame@20Hz, on_timer@1Hz) → on_stop() → Unload
```

#### 2.2.5 Swarm 桥接 (ADR-066)

**目的**：将边缘节点接入 Cognitum Seed 协调器，实现跨区域分析。

**通信协议**：
- 注册：`POST /api/v1/store/ingest` (node_id * 1000000)
- 心跳：每 30 秒发送 8 维幸福向量
- 数据摄入：每 5 秒 (存在检测时)

**向量格式**：
```json
{"vectors":[[<id>,[v0,v1,v2,v3,v4,v5,v6,v7]]]}
```

---

## 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SPSC 环形缓冲区 (edge_processing.h)

```c
#define EDGE_RING_SLOTS       16
#define EDGE_MAX_IQ_BYTES     1024

typedef struct {
    uint8_t  iq_data[EDGE_MAX_IQ_BYTES];
    uint16_t iq_len;
    int8_t   rssi;
    uint8_t  channel;
    uint32_t timestamp_us;
} edge_ring_slot_t;

typedef struct {
    edge_ring_slot_t slots[EDGE_RING_SLOTS];
    volatile uint32_t head;  // 生产者 (Core 0) 写入
    volatile uint32_t tail;  // 消费者 (Core 1) 写入
} edge_ring_buf_t;
```

**设计要点**：
- 无锁设计：使用 `__sync_synchronize()` 内存屏障
- 单生产者单消费者：避免竞态条件
- 溢出处理：满时丢弃新帧，计数器记录丢帧数

#### 3.1.2 Biquad IIR 滤波器

```c
typedef struct {
    float b0, b1, b2;  // 分子系数
    float a1, a2;      // 分母系数 (a0 = 1)
    float x1, x2;      // 输入延迟线
    float y1, y2;      // 输出延迟线
} edge_biquad_t;
```

**滤波器设计** (2 阶 Butterworth 带通)：
```c
// 呼吸带：0.1-0.5 Hz @ 20 Hz 采样率
biquad_bandpass_design(&s_bq_breathing, 20.0f, 0.1f, 0.5f);

// 心率带：0.8-2.0 Hz @ 20 Hz 采样率  
biquad_bandpass_design(&s_bq_heartrate, 20.0f, 0.8f, 2.0f);
```

#### 3.1.3 生命体征数据包格式

```c
// 标准 32 字节包 (magic 0xC5110002)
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

// 融合 48 字节包 (magic 0xC5110004, mmWave + CSI)
typedef struct __attribute__((packed)) {
    // ... 基础字段 ...
    float    mmwave_hr_bpm;
    float    mmwave_br_bpm;
    float    mmwave_distance;
    uint8_t  mmwave_targets;
    uint8_t  mmwave_confidence;
    // ... padding ...
} edge_fused_vitals_pkt_t;
```

#### 3.1.4 RVF 容器格式 (WASM 模块)

```c
// Header (32 bytes)
typedef struct __attribute__((packed)) {
    uint32_t magic;             // 0x01465652 "RVF\x01"
    uint16_t format_version;    // 1
    uint16_t flags;             // HAS_SIGNATURE | HAS_TEST_VECTORS
    uint32_t manifest_len;      // 96
    uint32_t wasm_len;
    uint32_t signature_len;     // 0 or 64
    uint32_t test_vectors_len;
    uint32_t total_len;
    uint32_t reserved;
} rvf_header_t;

// Manifest (96 bytes)
typedef struct __attribute__((packed)) {
    char     module_name[32];
    uint16_t required_host_api;
    uint32_t capabilities;      // RVF_CAP_* bitmask
    uint32_t max_frame_us;      // 帧预算限制
    uint16_t max_events_per_sec;
    uint16_t memory_limit_kb;
    uint16_t event_schema_version;
    uint8_t  build_hash[32];    // SHA-256 of WASM payload
    uint16_t min_subcarriers;
    uint16_t max_subcarriers;
    char     author[10];
    uint8_t  _reserved[2];
} rvf_manifest_t;
```

### 3.2 关键算法实现

#### 3.2.1 相位解缠绕

```c
static inline float unwrap_phase(float prev, float curr) {
    float diff = curr - prev;
    if (diff > M_PI)       diff -= 2.0f * M_PI;
    else if (diff < -M_PI) diff += 2.0f * M_PI;
    return prev + diff;
}
```

#### 3.2.2 Welford 运行方差

```c
static inline void welford_update(edge_welford_t *w, double x) {
    w->count++;
    double delta = x - w->mean;
    w->mean += delta / (double)w->count;
    double delta2 = x - w->mean;
    w->m2 += delta * delta2;
}

static inline double welford_variance(const edge_welford_t *w) {
    return (w->count > 1) ? (w->m2 / (double)(w->count - 1)) : 0.0;
}
```

#### 3.2.3 零交叉 BPM 估计

```c
static float estimate_bpm_zero_crossing(const float *history, uint16_t len,
                                        float sample_rate) {
    // 收集正零交叉点
    uint16_t crossings[128];
    uint16_t n_cross = 0;
    for (uint16_t i = 1; i < len && n_cross < 128; i++) {
        if (history[i - 1] <= 0.0f && history[i] > 0.0f) {
            crossings[n_cross++] = i;
        }
    }
    if (n_cross < 2) return 0.0f;

    // 平均周期 → 频率 → BPM
    float total_period = 0.0f;
    for (uint16_t i = 1; i < n_cross; i++) {
        total_period += (float)(crossings[i] - crossings[i - 1]);
    }
    float avg_period_samples = total_period / (float)(n_cross - 1);
    float freq_hz = sample_rate / avg_period_samples;
    return freq_hz * 60.0f;
}
```

#### 3.2.4 Delta 压缩 (XOR + RLE)

```c
static uint16_t delta_compress(const uint8_t *curr, uint16_t len,
                               uint8_t *out, uint16_t out_max) {
    // XOR delta
    uint8_t xor_buf[EDGE_MAX_IQ_BYTES];
    for (uint16_t i = 0; i < len; i++) {
        xor_buf[i] = curr[i] ^ s_prev_iq[i];
    }

    // RLE encode: [value, count] pairs
    uint16_t out_idx = 0;
    uint16_t i = 0;
    while (i < len) {
        uint8_t val = xor_buf[i];
        uint16_t run = 1;
        while (i + run < len && xor_buf[i + run] == val && run < 255) {
            run++;
        }
        if (out_idx + 2 > out_max) return 0;
        out[out_idx++] = val;
        out[out_idx++] = (uint8_t)run;
        i += run;
    }

    // 仅当压缩有效时使用
    return (out_idx < len) ? out_idx : 0;
}
```

### 3.3 任务与核心分配

| 任务 | 核心 | 优先级 | 职责 |
|------|------|--------|------|
| WiFi 事件循环 | 0 | 系统 | WiFi 连接管理、CSI 回调 |
| Edge DSP | 1 | 5 | 信号处理、生命体征提取 |
| mmWave UART | 0 | 3 | 传感器数据解析 |
| Swarm Bridge | 0 | 3 | HTTP 客户端、心跳管理 |
| Display (可选) | 0 | 1 | LVGL 渲染 |
| WASM Runtime | 1 | - | 在 DSP 任务上下文中调用 |

### 3.4 配置系统 (NVS)

**配置命名空间**：`csi_cfg`

| 配置键 | 类型 | 说明 |
|--------|------|------|
| `ssid` | string | WiFi SSID |
| `password` | string | WiFi 密码 |
| `target_ip` | string | 聚合器 IP |
| `target_port` | u16 | 聚合器端口 |
| `node_id` | u8 | 节点标识 (0-255) |
| `hop_count` | u8 | 信道跳变数量 |
| `chan_list` | blob | 信道列表 |
| `dwell_ms` | u32 | 驻留时间 |
| `edge_tier` | u8 | 处理层级 (0-2) |
| `pres_thresh` | u16 | 存在阈值 (×1000) |
| `fall_thresh` | u16 | 跌倒阈值 (×1000) |
| `wasm_pubkey` | blob | Ed25519 公钥 |
| `seed_url` | string | Cognitum Seed URL |
| `seed_token` | string | Bearer Token |

---

## 关键代码路径与文件引用

### 4.1 核心模块文件

```
firmware/esp32-csi-node/
├── main/
│   ├── main.c                    # 主入口，模块初始化协调
│   ├── csi_collector.c/h         # CSI 采集与 ADR-018 序列化
│   ├── edge_processing.c/h       # ADR-039 边缘 DSP 管道
│   ├── stream_sender.c/h         # UDP 流发送器
│   ├── nvs_config.c/h            # NVS 配置管理
│   ├── wasm_runtime.c/h          # ADR-040 WASM3 运行时
│   ├── wasm_upload.c/h           # WASM 模块 HTTP 上传端点
│   ├── rvf_parser.c/h            # RVF 容器解析器
│   ├── mmwave_sensor.c/h         # ADR-063 mmWave 传感器驱动
│   ├── swarm_bridge.c/h          # ADR-066 Cognitum Seed 桥接
│   ├── ota_update.c/h            # HTTP OTA 更新服务器
│   ├── power_mgmt.c/h            # 电源管理
│   ├── mock_csi.c/h              # ADR-061 QEMU 模拟 CSI 生成器
│   ├── display_task.c/h          # ADR-045 AMOLED 显示任务
│   ├── display_hal.c/h           # 显示硬件抽象
│   ├── display_ui.c/h            # LVGL UI 实现
│   └── CMakeLists.txt            # 组件构建配置
├── components/
│   └── wasm3/
│       └── CMakeLists.txt        # WASM3 解释器组件
├── test/
│   ├── fuzz_csi_serialize.c      # CSI 序列化模糊测试
│   ├── fuzz_edge_enqueue.c       # 环形缓冲区模糊测试
│   ├── fuzz_nvs_config.c         # NVS 配置模糊测试
│   ├── Makefile                  # 主机端模糊测试构建
│   └── stubs/                    # ESP-IDF API 桩
├── .claude-flow/
│   └── daemon-state.json         # Claude Flow 守护进程状态
├── provision.py                  # NVS 配置烧录脚本
├── sdkconfig.defaults            # 默认 SDK 配置
└── partitions_*.csv              # 分区表定义
```

### 4.2 关键代码路径

#### 4.2.1 CSI 采集到发送流程

```
wifi_csi_callback() [csi_collector.c:155]
    ├── MAC 地址过滤 (ADR-060)
    ├── csi_serialize_frame() [csi_collector.c:87]
    │   └── 构建 ADR-018 帧格式
    ├── stream_sender_send() [stream_sender.c:66]
    │   └── UDP sendto (带 ENOMEM 退避)
    └── edge_enqueue_csi() [edge_processing.c:940]
        └── ring_push() [edge_processing.c:52]
```

#### 4.2.2 边缘 DSP 处理流程

```
edge_task() [edge_processing.c:899] (Core 1)
    ├── ring_pop() [edge_processing.c:75]
    └── process_frame() [edge_processing.c:708]
        ├── extract_phase() [edge_processing.c:134]
        ├── unwrap_phase() [edge_processing.c:142]
        ├── welford_update() [edge_processing.c:161]
        ├── update_top_k() [edge_processing.c:301]
        ├── biquad_process() [edge_processing.c:118]
        ├── estimate_bpm_zero_crossing() [edge_processing.c:187]
        ├── calibration_update() [edge_processing.c:336]
        ├── send_vitals_packet() [edge_processing.c:554]
        ├── send_feature_vector() [edge_processing.c:644]
        └── wasm_runtime_on_frame() [wasm_runtime.c:646]
```

#### 4.2.3 WASM 模块生命周期

```
wasm_upload_handler() [wasm_upload.c:85]
    ├── rvf_is_rvf() / rvf_is_raw_wasm()
    ├── rvf_parse() [rvf_parser.c:33]
    ├── rvf_verify_signature() [rvf_parser.c:171]
    ├── wasm_runtime_load() [wasm_runtime.c:442]
    │   ├── m3_ParseModule()
    │   ├── m3_LoadModule()
    │   └── link_host_api()
    ├── wasm_runtime_set_manifest() [wasm_runtime.c:774]
    └── wasm_runtime_start() [wasm_runtime.c:563]
        └── m3_CallV(fn_on_init)

wasm_runtime_on_frame() [wasm_runtime.c:646]
    ├── m3_CallV(fn_on_frame)
    ├── Budget enforcement (10ms default)
    └── send_wasm_output()
```

#### 4.2.4 mmWave 传感器处理

```
mmwave_sensor_init() [mmwave_sensor.c:473]
    ├── probe_at_baud(MR60:115200) [mmwave_sensor.c:373]
    ├── probe_at_baud(LD2410:256000)
    └── xTaskCreatePinnedToCore(mmwave_uart_task)

mmwave_uart_task() [mmwave_sensor.c:427]
    ├── mr60_feed_byte() [mmwave_sensor.c:156]
    │   └── mr60_process_frame() [mmwave_sensor.c:105]
    └── ld2410_feed_byte() [mmwave_sensor.c:274]
        └── ld2410_process_frame() [mmwave_sensor.c:238]
```

### 4.3 构建系统关键点

```cmake
# main/CMakeLists.txt
set(SRCS
    "main.c" "csi_collector.c" "stream_sender.c" "nvs_config.c"
    "edge_processing.c" "ota_update.c" "power_mgmt.c"
    "wasm_runtime.c" "wasm_upload.c" "rvf_parser.c"
    "mmwave_sensor.c"
    "swarm_bridge.c"
)

# 条件编译：模拟 CSI (QEMU 测试)
if(CONFIG_CSI_MOCK_ENABLED)
    list(APPEND SRCS "mock_csi.c")
endif()

# 条件编译：AMOLED 显示
if(CONFIG_DISPLAY_ENABLE)
    list(APPEND SRCS "display_hal.c" "display_ui.c" "display_task.c")
    set(REQUIRES esp_lcd esp_lcd_touch lvgl)
endif()
```

---

## 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 ESP-IDF 组件

| 组件 | 用途 |
|------|------|
| `esp_wifi` | WiFi 连接、CSI 采集、混杂模式 |
| `esp_timer` | 高精度定时器 (微秒级) |
| `esp_http_server` | OTA 和 WASM 上传 HTTP 服务器 |
| `esp_http_client` | Swarm Bridge HTTP 客户端 |
| `esp_ota_ops` | OTA 固件更新 |
| `nvs_flash` | 非易失性配置存储 |
| `esp_pm` | 电源管理 |
| `driver/uart` | mmWave 传感器 UART 通信 |
| `esp_lcd` | AMOLED 显示驱动 |
| `lvgl` | 图形界面库 |

#### 5.1.2 第三方库

| 库 | 版本/来源 | 用途 |
|----|-----------|------|
| WASM3 | github.com/wasm3/wasm3 | WebAssembly 解释器 |
| mbedtls | ESP-IDF 内置 | SHA-256、签名验证 |

### 5.2 网络协议

#### 5.2.1 UDP 流协议

**端口**：可配置 (默认 5005)

**消息类型** (通过 Magic 区分)：
| Magic | 类型 | 大小 | 说明 |
|-------|------|------|------|
| 0xC5110001 | CSI 帧 | 20 + N | ADR-018 原始 CSI |
| 0xC5110002 | 生命体征 | 32 字节 | 标准生命体征包 |
| 0xC5110003 | 特征向量 | 48 字节 | ADR-069 8 维特征 |
| 0xC5110004 | 融合数据 | 48 字节 | mmWave + CSI 融合 |
| 0xC5110005 | 压缩帧 | 10 + N | XOR+RLE 压缩 CSI |

#### 5.2.2 HTTP API

**OTA 服务器** (端口 8032)：
```
GET  /ota/status     # 固件版本信息
POST /ota            # 上传固件二进制 (需 Bearer Token)
```

**WASM 管理** (端口 8032)：
```
POST   /wasm/upload      # 上传 RVF/WASM 模块
GET    /wasm/list        # 列出已加载模块
POST   /wasm/start/:id   # 启动模块
POST   /wasm/stop/:id    # 停止模块
DELETE /wasm/:id         # 卸载模块
```

#### 5.2.3 Cognitum Seed API

```
POST /api/v1/store/ingest
Content-Type: application/json
Authorization: Bearer <seed_token>

{"vectors":[[<id>,[v0,v1,v2,v3,v4,v5,v6,v7]]]}
```

### 5.3 硬件接口

#### 5.3.1 WiFi 配置

```c
wifi_csi_config_t csi_config = {
    .lltf_en = true,        // 长训练字段启用
    .htltf_en = true,       // HT 长训练字段启用
    .stbc_htltf2_en = true, // STBC 启用
    .ltf_merge_en = true,   // LTF 合并
    .channel_filter_en = false, // 禁用信道滤波
    .manu_scale = false,
    .shift = false,
};
```

#### 5.3.2 mmWave UART 配置

| 传感器 | 波特率 | 数据位 | 停止位 | 校验 |
|--------|--------|--------|--------|------|
| MR60BHA2 | 115200 | 8 | 1 | 无 |
| LD2410 | 256000 | 8 | 1 | 无 |

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| lwIP pbuf 耗尽 | stream_sender.c:95 | ENOMEM 崩溃 | 100ms 退避机制 |
| 环形缓冲区溢出 | edge_processing.c:57 | 丢帧 | 丢帧计数器监控 |
| WASM 栈溢出 | wasm_runtime.c:45 | 运行时错误 | 8KB 栈限制，预算检查 |
| PSRAM 分配失败 | display_task.c:116 | 显示不可用 | 回退到内部 DMA |

#### 6.1.2 实时性风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| DSP 任务看门狗 | edge_processing.c:913 | 设备重启 | EDGE_BATCH_LIMIT=4 |
| WASM 预算超限 | wasm_runtime.c:696 | 模块停止 | 10ms 默认预算 |
| 信道跳变失败 | csi_collector.c:325 | 频谱覆盖缺失 | 错误日志记录 |

#### 6.1.3 安全风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| OTA 未授权访问 | ota_update.c:44 | 恶意固件 | PSK 认证 (ADR-050) |
| WASM 未签名执行 | wasm_upload.c:112 | 恶意代码 | Ed25519 签名验证 |
| NVS 明文存储 | nvs_config.c | 凭证泄露 | 可选 NVS 加密 |

### 6.2 边界条件

#### 6.2.1 配置边界

```c
// 信道跳变
hop_count: [1, 6]
dwell_ms: [10, UINT32_MAX]

// 边缘处理
edge_tier: [0, 2]
top_k_count: [1, 32]
power_duty: [10, 100]

// WASM
wasm_max_modules: [1, 8]
WASM_MAX_MODULE_SIZE: 128 KB
WASM_FRAME_BUDGET_US: 10 ms (可配置)

// 生命体征
breathing_bpm: [6, 40]
heartrate_bpm: [40, 180]
```

#### 6.2.2 运行时边界

```c
// 环形缓冲区
EDGE_RING_SLOTS: 16
EDGE_MAX_IQ_BYTES: 1024

// 相位历史
EDGE_PHASE_HISTORY_LEN: 256 (12.8s @ 20Hz)

// 多目标
EDGE_MAX_PERSONS: 4

// 校准
EDGE_CALIB_FRAMES: 1200 (60s @ 20Hz)
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 加速**
   - ESP32-S3 支持 Xtensa LX7 SIMD 指令
   - 建议对相位提取、Biquad 滤波使用 SIMD 优化
   - 预期加速：2-4x

2. **HNSW 索引**
   - 当前 Top-K 使用 O(n*k) 选择排序
   - 建议对高子载波数场景使用 HNSW 近似最近邻
   - 预期加速：10-100x (n > 100)

3. **批处理优化**
   - 当前每帧单独处理
   - 建议小批量处理 (4-8 帧) 提高缓存命中率

#### 6.3.2 功能扩展

1. **蓝牙信标融合**
   - 集成 BLE RSSI 进行多模态存在检测
   - 提高低 WiFi 密度场景精度

2. **边缘 ML 推理**
   - 集成 TensorFlow Lite Micro
   - 支持姿态分类、异常检测

3. **时间同步**
   - 实现 IEEE 1588 PTP 或 gPTP
   - 支持多节点 CSI 相干分析

#### 6.3.3 可靠性增强

1. **持久化遥测**
   - 将运行统计写入 NVS
   - 支持跨重启故障分析

2. **自适应预算**
   - 根据 CPU 负载动态调整 WASM 预算
   - 避免高负载时 DSP 管道饥饿

3. **看门狗细化**
   - 为各任务配置独立看门狗
   - 区分 DSP 延迟和系统死锁

#### 6.3.4 安全加固

1. **安全启动**
   - 启用 ESP32-S3 安全启动
   - 防止未授权固件执行

2. **加密通信**
   - UDP 传输添加 DTLS
   - 防止 CSI 数据窃听

3. **密钥轮换**
   - 实现 OTA PSK 和 WASM 签名密钥轮换机制
   - 降低长期密钥泄露风险

### 6.4 测试覆盖建议

```
当前模糊测试：
✓ fuzz_csi_serialize.c  - CSI 序列化
✓ fuzz_edge_enqueue.c   - 环形缓冲区
✓ fuzz_nvs_config.c     - 配置验证

建议补充：
○ fuzz_rvf_parser.c     - RVF 容器解析
○ fuzz_wasm_runtime.c   - WASM3 集成
○ fuzz_mmwave_parser.c  - mmWave 协议解析
○ 硬件在环测试         - 真实 CSI 数据回归
```

---

## 附录：ADR 引用索引

| ADR | 描述 | 关键文件 |
|-----|------|----------|
| ADR-018 | CSI 二进制帧格式 | csi_collector.c/h |
| ADR-029 | 多频段信道跳变 | csi_collector.c |
| ADR-039 | 边缘智能处理 | edge_processing.c/h |
| ADR-040 | WASM 可编程感知 | wasm_runtime.c/h, wasm_upload.c/h |
| ADR-045 | AMOLED 显示支持 | display_*.c/h |
| ADR-050 | OTA 安全认证 | ota_update.c |
| ADR-060 | MAC 地址过滤 | csi_collector.c, nvs_config.c |
| ADR-061 | QEMU 模拟 CSI | mock_csi.c/h |
| ADR-063 | mmWave 传感器融合 | mmwave_sensor.c/h |
| ADR-066 | Swarm 桥接 | swarm_bridge.c/h |
| ADR-069 | 特征向量包 | edge_processing.c |
| ADR-073 | 多频信道跳变 | csi_collector.c |

---

*文档生成时间：2026-04-05*
*研究范围：firmware/esp32-csi-node/.claude-flow 及其上下文依赖*
