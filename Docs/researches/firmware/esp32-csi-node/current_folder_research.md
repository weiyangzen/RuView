# ESP32-CSI-Node Firmware 深度研究文档

**研究范围**: `firmware/esp32-csi-node`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 系统定位

`esp32-csi-node` 是 RuView 项目的边缘感知节点固件，运行在 ESP32-S3 硬件平台上。该固件实现了基于 WiFi CSI (Channel State Information) 的无接触式人体感知系统，能够：

- **人体存在检测**: 通过 WiFi 信号变化检测房间内是否有人
- **生命体征监测**: 提取呼吸频率 (0.1-0.5 Hz) 和心率 (0.8-2.0 Hz)
- **跌倒检测**: 通过相位加速度检测突发跌倒事件
- **多人追踪**: 支持最多 4 人同时检测与追踪
- **mmWave 融合**: 支持与 60GHz/24GHz 毫米波雷达数据融合

### 1.2 部署场景

| 场景 | 配置 |
|------|------|
| 单节点感知 | CSI-only 模式，独立运行 |
| 多节点 mesh | TDM 时隙分配，避免信道冲突 |
| 云边协同 | Swarm Bridge 连接 Cognitum Seed |
| 电池供电 | 动态功耗管理，10-100% 占空比 |
| QEMU 仿真 | Mock CSI 生成器，支持 CI/CD 测试 |

### 1.3 硬件要求

- **主控**: ESP32-S3 (双核 240MHz, 支持 WiFi 802.11n)
- **Flash**: 4MB/8MB (支持 OTA 双分区)
- **PSRAM**: 可选，用于 LVGL 显示缓冲和 WASM 模块存储
- **显示**: Waveshare ESP32-S3-Touch-AMOLED-1.8" (SH8601 368x448 QSPI)
- **毫米波**: Seeed MR60BHA2 (60GHz) 或 HLK-LD2410 (24GHz)

---

## 2. 功能点目的

### 2.1 核心功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                        ESP32-CSI-Node                           │
├─────────────────────────────────────────────────────────────────┤
│  Tier 0: 数据采集层                                              │
│    ├── CSI Collector (WiFi 混杂模式 + CSI 回调)                  │
│    ├── Channel Hopping (多频段扫描)                              │
│    └── Mock CSI Generator (QEMU 测试)                           │
├─────────────────────────────────────────────────────────────────┤
│  Tier 1: 数据传输层                                              │
│    ├── Stream Sender (UDP 发送 ADR-018 帧)                      │
│    └── Delta Compression (XOR+RLE 压缩)                         │
├─────────────────────────────────────────────────────────────────┤
│  Tier 2: 边缘智能层 (Core 1 DSP Task)                            │
│    ├── SPSC Ring Buffer (无锁队列)                              │
│    ├── Phase Extraction & Unwrapping                            │
│    ├── Biquad IIR Bandpass Filter (呼吸/心率分离)                │
│    ├── Welford Variance (Top-K 子载波选择)                       │
│    ├── Zero-Crossing BPM Estimation                             │
│    ├── Presence/Fall Detection                                  │
│    └── Multi-Person Vitals                                      │
├─────────────────────────────────────────────────────────────────┤
│  Tier 3: 可编程层                                                │
│    ├── WASM3 Runtime (热加载算法模块)                            │
│    ├── RVF Parser (签名验证 + 沙箱)                              │
│    └── Host API (csi_get_phase/amplitude/...)                   │
├─────────────────────────────────────────────────────────────────┤
│  系统服务层                                                      │
│    ├── NVS Config (持久化配置)                                  │
│    ├── OTA Update (HTTP 固件升级)                               │
│    ├── Power Management (Light Sleep)                           │
│    ├── Swarm Bridge (Seed 协调)                                 │
│    └── Display UI (LVGL 4 视图界面)                             │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 数据流

```
WiFi CSI Frame (ESP-IDF)
        ↓
[csi_collector.c] wifi_csi_callback()
        ↓
ADR-018 Serialization (Magic 0xC5110001)
        ↓
┌─────────────────┬──────────────────┐
↓                 ↓                  ↓
stream_sender   edge_enqueue_csi    wasm_runtime_on_frame()
(UDP 发送)       (SPSC Ring Buffer)   (WASM 模块)
                 ↓
        edge_task (Core 1)
                 ↓
    ┌────────────┼────────────┐
    ↓            ↓            ↓
Phase DSP    Vitals Packet  Feature Vector
    ↓         (0xC5110002)   (0xC5110003)
BPM Est.          ↓              ↓
    ↓         stream_sender   stream_sender
Presence/Fall Detection
```

---

## 3. 具体技术实现

### 3.1 ADR-018 二进制帧格式

```c
// csi_collector.h
#define CSI_MAGIC        0xC5110001
#define CSI_HEADER_SIZE  20

// Frame Layout (Little-Endian):
// [0..3]   Magic: 0xC5110001
// [4]      Node ID
// [5]      Number of antennas
// [6..7]   Number of subcarriers (n_sc = len / (2 * n_ant))
// [8..11]  Frequency MHz (2412 + (ch-1)*5 for 2.4GHz)
// [12..15] Sequence number
// [16]     RSSI (int8)
// [17]     Noise floor (int8)
// [18..19] Reserved
// [20..]   I/Q data (raw bytes from ESP-IDF)
```

**关键代码路径**: `main/csi_collector.c:87-150 (csi_serialize_frame)`

### 3.2 SPSC 无锁环形缓冲区

```c
// edge_processing.h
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
    volatile uint32_t head;  // Producer: Core 0 (WiFi ISR)
    volatile uint32_t tail;  // Consumer: Core 1 (DSP Task)
} edge_ring_buf_t;
```

**生产者** (`csi_collector.c:199-202`):
```c
edge_enqueue_csi((const uint8_t *)info->buf, (uint16_t)info->len,
                 (int8_t)info->rx_ctrl.rssi, info->rx_ctrl.channel);
```

**消费者** (`edge_processing.c:899-933`):
```c
static void edge_task(void *arg) {
    while (1) {
        uint8_t processed = 0;
        while (processed < EDGE_BATCH_LIMIT && ring_pop(&slot)) {
            process_frame(&slot);
            processed++;
            vTaskDelay(1);  // 1-tick yield
        }
        vTaskDelay(pdMS_TO_TICKS(20));  // Post-batch yield
    }
}
```

### 3.3 DSP 信号处理流水线

```c
// edge_processing.c:708-893 (process_frame)

// Step 1-2: Phase extraction + unwrapping
float raw_phase = extract_phase(slot->iq_data, sc);
phases[sc] = unwrap_phase(s_prev_phase[sc], raw_phase);

// Step 3: Welford running variance
welford_update(&s_subcarrier_var[sc], (double)phases[sc]);

// Step 4: Top-K subcarrier selection (every 100 frames)
update_top_k(n_subcarriers);

// Step 5-6: Biquad bandpass filtering
float br_val = biquad_process(&s_bq_breathing, primary_phase);
float hr_val = biquad_process(&s_bq_heartrate, primary_phase);

// Step 7: Zero-crossing BPM estimation
float br_bpm = estimate_bpm_zero_crossing(s_scratch_br, buf_len, sample_rate);
float hr_bpm = estimate_bpm_zero_crossing(s_scratch_hr, buf_len, sample_rate);

// Step 8-10: Motion energy, Presence, Fall detection
s_motion_energy = variance_of_recent_phases();
s_presence_detected = (s_motion_energy > threshold);
// Fall: detect phase acceleration > fall_thresh

// Step 11: Multi-person vitals
update_multi_person_vitals(slot->iq_data, n_subcarriers, sample_rate);

// Step 12-14: Compression, Vitals packet, WASM dispatch
send_compressed_frame(...);
send_vitals_packet();
wasm_runtime_on_frame(phases, amplitudes, variances, ...);
```

**滤波器设计** (`edge_processing.c:100-127`):
```c
// 2nd-order Butterworth bandpass biquad
static void biquad_bandpass_design(edge_biquad_t *bq, float fs,
                                   float f_lo, float f_hi) {
    // Breathing: 0.1-0.5 Hz (fs ~ 20 Hz)
    // Heart rate: 0.8-2.0 Hz
    float w0 = 2.0f * M_PI * (f_lo + f_hi) / 2.0f / fs;
    float bw = 2.0f * M_PI * (f_hi - f_lo) / fs;
    float alpha = sinf(w0) * sinhf(logf(2.0f) / 2.0f * bw / sinf(w0));
    // ... coefficient calculation
}
```

### 3.4 Vitals 数据包格式

```c
// edge_processing.h

typedef struct __attribute__((packed)) {
    uint32_t magic;          // EDGE_VITALS_MAGIC = 0xC5110002
    uint8_t  node_id;
    uint8_t  flags;          // Bit0=presence, Bit1=fall, Bit2=motion
    uint16_t breathing_rate; // BPM * 100 (fixed-point)
    uint32_t heartrate;      // BPM * 10000 (fixed-point)
    int8_t   rssi;
    uint8_t  n_persons;
    uint8_t  reserved[2];
    float    motion_energy;
    float    presence_score;
    uint32_t timestamp_ms;
    uint32_t reserved2;
} edge_vitals_pkt_t;  // 32 bytes

// Fused with mmWave (48 bytes)
typedef struct __attribute__((packed)) {
    // First 32 bytes match edge_vitals_pkt_t
    // ... mmWave extension (16 bytes)
    float    mmwave_hr_bpm;
    float    mmwave_br_bpm;
    float    mmwave_distance;
    uint8_t  mmwave_targets;
    uint8_t  mmwave_confidence;
    // ... padding
} edge_fused_vitals_pkt_t;
```

### 3.5 WASM 可编程运行时 (ADR-040)

**架构**:
```
WASM Module (Rust/C) → RVF Container → HTTP Upload → WASM3 Runtime
                              ↓
                    ┌─────────────────┐
                    │  RVF Header     │ 32 bytes
                    │  Manifest       │ 96 bytes (capabilities, budget)
                    │  WASM Payload   │ up to 128KB
                    │  Ed25519 Sig    │ 64 bytes (optional)
                    └─────────────────┘
```

**Host API** (`wasm_runtime.h`):
```c
// CSI data access
float csi_get_phase(int32_t subcarrier);
float csi_get_amplitude(int32_t subcarrier);
float csi_get_variance(int32_t subcarrier);

// Vitals access
float csi_get_bpm_breathing();
float csi_get_bpm_heartrate();
int32_t csi_get_presence();
float csi_get_motion_energy();
int32_t csi_get_n_persons();

// Output
void csi_emit_event(int32_t event_type, float value);
void csi_log(int32_t ptr, int32_t len);
int32_t csi_get_phase_history(int32_t buf_ptr, int32_t max_len);
```

**模块生命周期**:
```c
// wasm_runtime.c
esp_err_t wasm_runtime_load(...);   // Load binary into slot
esp_err_t wasm_runtime_start(...);  // Call on_init()
esp_err_t wasm_runtime_stop(...);   // Pause execution
esp_err_t wasm_runtime_unload(...); // Free memory

// Per-frame callback (called from edge_task)
void wasm_runtime_on_frame(const float *phases, const float *amplitudes,
                           const float *variances, uint16_t n_sc,
                           const edge_vitals_pkt_t *vitals);
```

**执行预算控制**:
```c
#define WASM_FRAME_BUDGET_US 10000  // 10ms default

// Runtime measurement
int64_t t_start = esp_timer_get_time();
M3Result result = m3_CallV(slot->fn_on_frame, (int32_t)n_sc);
int64_t elapsed = esp_timer_get_time() - t_start;

// Budget enforcement
if (elapsed > budget) {
    slot->budget_faults++;
    if (slot->budget_faults >= 10) {
        slot->state = WASM_MODULE_ERROR;  // Stop module
    }
}
```

### 3.6 Mock CSI 生成器 (ADR-061)

**用途**: QEMU 仿真测试，无需真实 WiFi 硬件

**信号模型** (`mock_csi.c:194-226`):
```c
// Per subcarrier k at time t:
// A_k(t) = A_base + A_person * exp(-d_k^2 / sigma^2) + noise
// phi_k(t) = phi_base + (2*pi*d / lambda) + breathing_mod(t) + noise

static void generate_person_iq(uint8_t *iq_buf, float person_x,
                                float breathing, bool has_person,
                                float lambda) {
    for (int k = 0; k < MOCK_N_SUBCARRIERS; k++) {
        float d_k = (float)k - person_x * (MOCK_N_SUBCARRIERS / ROOM_WIDTH_M);
        
        // Amplitude with Gaussian spatial influence
        float amp = A_BASE;
        if (has_person) {
            float gauss = expf(-(d_k * d_k) / (2.0f * PERSON_SIGMA * PERSON_SIGMA));
            amp += A_PERSON * gauss;
        }
        
        // Phase with breathing modulation
        float phase = (float)k * 0.1f;
        if (has_person) {
            phase += (2.0f * M_PI * d_meters) / lambda;
            phase += BREATHING_AMP_RAD * sinf(breathing);
        }
        
        // Convert to I/Q (int8)
        iq_buf[k * 2]     = (uint8_t)clamp_i8((int32_t)(amp * cosf(phase)));
        iq_buf[k * 2 + 1] = (uint8_t)clamp_i8((int32_t)(amp * sinf(phase)));
    }
}
```

**测试场景**:
| Scenario | 描述 |
|----------|------|
| 0 | Empty room (baseline) |
| 1 | Static person (breathing only) |
| 2 | Walking person (moving reflector) |
| 3 | Fall event (abrupt phase jump) |
| 4 | Multi-person (2 people) |
| 5 | Channel sweep (1, 6, 11, 36) |
| 6 | MAC filter test |
| 7 | Ring buffer overflow (burst 1000 frames) |
| 8 | RSSI boundary sweep (-90 to -10 dBm) |
| 9 | Zero-length I/Q (error handling) |
| 255 | Run all scenarios sequentially |

### 3.7 NVS 配置系统

**配置项** (`nvs_config.h`):
```c
typedef struct {
    // WiFi
    char     wifi_ssid[33];
    char     wifi_password[65];
    char     target_ip[16];
    uint16_t target_port;
    uint8_t  node_id;
    
    // Channel hopping (ADR-029)
    uint8_t  channel_hop_count;
    uint8_t  channel_list[6];
    uint32_t dwell_ms;
    uint8_t  tdm_slot_index;
    uint8_t  tdm_node_count;
    
    // Edge intelligence (ADR-039)
    uint8_t  edge_tier;        // 0=raw, 1=basic, 2=full
    float    presence_thresh;
    float    fall_thresh;
    uint16_t vital_window;
    uint16_t vital_interval_ms;
    uint8_t  top_k_count;
    uint8_t  power_duty;
    
    // WASM (ADR-040)
    uint8_t  wasm_max_modules;
    uint8_t  wasm_verify;
    uint8_t  wasm_pubkey[32];
    uint8_t  wasm_pubkey_valid;
    
    // CSI filtering (ADR-060)
    uint8_t  csi_channel;
    uint8_t  filter_mac[6];
    uint8_t  filter_mac_set;
    
    // Swarm bridge (ADR-066)
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
    uint16_t swarm_heartbeat_sec;
    uint16_t swarm_ingest_sec;
} nvs_config_t;
```

**配置加载流程** (`nvs_config.c:19-333`):
1. 从 Kconfig 设置默认值
2. 打开 NVS namespace "csi_cfg"
3. 覆盖已存储的配置值
4. 验证范围约束 (如 dwell_ms >= 10ms)
5. 确保 tdm_slot_index < tdm_node_count

**Provision 脚本** (`provision.py`):
```bash
python provision.py --port /dev/ttyUSB0 \
    --ssid "MyWiFi" --password "secret" \
    --target-ip 192.168.1.20 --node-id 1 \
    --hop-channels "1,6,11" --hop-dwell 200 \
    --edge-tier 2 --fall-thresh 15000
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心源文件

| 文件 | 职责 | 关键函数 |
|------|------|----------|
| `main.c` | 系统初始化、模块启动 | `app_main()`, `wifi_init_sta()` |
| `csi_collector.c` | CSI 采集与序列化 | `csi_collector_init()`, `csi_serialize_frame()` |
| `stream_sender.c` | UDP 数据发送 | `stream_sender_init_with()`, `stream_sender_send()` |
| `edge_processing.c` | DSP 流水线 | `edge_processing_init()`, `process_frame()`, `edge_enqueue_csi()` |
| `nvs_config.c` | 配置管理 | `nvs_config_load()` |
| `ota_update.c` | 固件升级 | `ota_update_init_ex()` |
| `power_mgmt.c` | 功耗管理 | `power_mgmt_init()` |
| `wasm_runtime.c` | WASM 运行时 | `wasm_runtime_init()`, `wasm_runtime_on_frame()` |
| `wasm_upload.c` | WASM HTTP 接口 | `wasm_upload_register()` |
| `rvf_parser.c` | RVF 容器解析 | `rvf_parse()`, `rvf_verify_signature()` |
| `mmwave_sensor.c` | 毫米波驱动 | `mmwave_sensor_init()`, `mr60_feed_byte()` |
| `swarm_bridge.c` | Seed 协调 | `swarm_bridge_init()`, `swarm_task()` |
| `display_task.c` | 显示任务 | `display_task_start()` |
| `display_hal.c` | 显示硬件抽象 | `display_hal_init_panel()` |
| `display_ui.c` | LVGL UI | `display_ui_create()`, `display_ui_update()` |
| `mock_csi.c` | Mock 数据生成 | `mock_csi_init()`, `generate_person_iq()` |

### 4.2 关键数据结构

```c
// edge_processing.h
#define EDGE_VITALS_MAGIC     0xC5110002
#define EDGE_COMPRESSED_MAGIC 0xC5110005
#define EDGE_FEATURE_MAGIC    0xC5110003
#define EDGE_FUSED_MAGIC      0xC5110004

#define EDGE_RING_SLOTS       16
#define EDGE_MAX_IQ_BYTES     1024
#define EDGE_PHASE_HISTORY_LEN 256
#define EDGE_TOP_K            8
#define EDGE_MAX_SUBCARRIERS  128
#define EDGE_MAX_PERSONS      4
#define EDGE_CALIB_FRAMES     1200
#define EDGE_FALL_COOLDOWN_MS 5000
#define EDGE_FALL_CONSEC_MIN  3
#define EDGE_BATCH_LIMIT      4

// wasm_runtime.h
#define WASM_MAX_MODULES      4
#define WASM_MAX_MODULE_SIZE  (128 * 1024)
#define WASM_STACK_SIZE       (8 * 1024)
#define WASM_OUTPUT_MAGIC     0xC5110004
#define WASM_MAX_EVENTS       16
#define WASM_FRAME_BUDGET_US  10000
#define WASM_ARENA_SIZE       (160 * 1024)

// rvf_parser.h
#define RVF_MAGIC             0x01465652  // "RVF\x01"
#define RVF_FORMAT_VERSION    1
#define RVF_HEADER_SIZE       32
#define RVF_MANIFEST_SIZE     96
#define RVF_SIGNATURE_LEN     64
```

### 4.3 构建系统

**CMakeLists.txt** (`main/CMakeLists.txt`):
```cmake
set(SRCS
    "main.c" "csi_collector.c" "stream_sender.c" "nvs_config.c"
    "edge_processing.c" "ota_update.c" "power_mgmt.c"
    "wasm_runtime.c" "wasm_upload.c" "rvf_parser.c"
    "mmwave_sensor.c" "swarm_bridge.c"
)

if(CONFIG_CSI_MOCK_ENABLED)
    list(APPEND SRCS "mock_csi.c")
endif()

if(CONFIG_DISPLAY_ENABLE)
    list(APPEND SRCS "display_hal.c" "display_ui.c" "display_task.c")
    set(REQUIRES esp_lcd esp_lcd_touch lvgl)
endif()
```

**分区表** (`partitions_4mb.csv`):
```
# Name,      Type, SubType, Offset,   Size,      Flags
nvs,         data, nvs,     0x9000,   0x6000,
otadata,     data, ota,     0xF000,   0x2000,
phy_init,    data, phy,     0x11000,  0x1000,
ota_0,       app,  ota_0,   0x20000,  0x1D0000,  # 1.875MB
ota_1,       app,  ota_1,   0x1F0000, 0x1D0000,  # 1.875MB
```

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件依赖

| 组件 | 用途 |
|------|------|
| `freertos` | 任务调度、队列、信号量 |
| `esp_wifi` | WiFi STA 模式、CSI 采集、混杂模式 |
| `esp_timer` | 高精度定时器 (us 级) |
| `nvs_flash` | 非易失性存储 |
| `esp_ota_ops` | OTA 固件升级 |
| `esp_http_server` | HTTP 服务端 (OTA/WASM) |
| `esp_http_client` | HTTP 客户端 (Swarm Bridge) |
| `esp_netif` | 网络接口管理 |
| `esp_lcd` / `esp_lcd_touch` | AMOLED 显示驱动 |
| `driver/uart` | 毫米波传感器 UART |
| `mbedtls` | SHA-256 (RVF 验证) |
| `wasm3` | WASM 解释器 (外部组件) |
| `lvgl` | 图形界面库 |

### 5.2 外部系统交互

```
┌─────────────────┐      UDP      ┌─────────────────┐
│  ESP32-CSI-Node │  ───────────→ │  Aggregator     │
│                 │  ADR-018      │  (RuView Server)│
│  • CSI Frames   │  ADR-039      │                 │
│  • Vitals       │  ───────────→ │  • Data fusion  │
│  • Features     │               │  • ML inference │
└─────────────────┘               └─────────────────┘
         │
         │ HTTP 8032
         ↓
┌─────────────────┐
│  OTA / WASM     │
│  Management     │
└─────────────────┘
         │
         │ HTTP
         ↓
┌─────────────────┐
│  Cognitum Seed  │
│  (Swarm Bridge) │
└─────────────────┘
```

### 5.3 上游调用方

- **RuView Server**: 接收 UDP 数据包，进行数据融合和 ML 推理
- **Cognitum Seed**: 接收心跳和 happiness 向量，进行集群协调
- **WASM 模块开发者**: 通过 HTTP `/wasm/upload` 部署算法模块

### 5.4 下游被调用方

- **ESP-IDF WiFi Driver**: CSI 回调注册 (`esp_wifi_set_csi_rx_cb`)
- **WASM3 Runtime**: 模块加载与执行 (`m3_CallV`)
- **LVGL**: 显示更新 (`lv_timer_handler`)

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **ENOMEM 崩溃** | lwIP pbuf 耗尽导致 Guru Meditation | `stream_sender.c:28-89` 实现退避机制，100ms 冷却期 |
| **WASM 预算溢出** | 恶意/低效模块阻塞 DSP 任务 | 10ms 预算限制，连续 10 次超时自动停止模块 |
| **Ring Buffer 溢出** | 高帧率场景下丢帧 | SPSC 队列满时丢弃新帧，计数器记录 |
| **Fall 检测误报** | 正常活动触发跌倒警报 | 连续 3 帧确认 + 5 秒 debounce |
| **MAC 过滤绕过** | 伪造 MAC 地址注入数据 | 仅用于减少噪声，不作为安全边界 |
| **OTA 签名绕过** | 刷入恶意固件 | ADR-050 PSK 认证 + 常量时间比较 |

### 6.2 边界条件

```c
// CSI 帧率限制 (csi_collector.c:52)
#define CSI_MIN_SEND_INTERVAL_US  (20 * 1000)  // 50 Hz max

// 缓冲区大小限制
#define CSI_MAX_FRAME_SIZE (CSI_HEADER_SIZE + 4 * 256 * 2)  // 2076 bytes
#define EDGE_MAX_IQ_BYTES  1024
#define WASM_MAX_MODULE_SIZE (128 * 1024)

// 数值范围约束
// - RSSI: -128 to 127 (int8)
// - Channel: 1-14 (2.4GHz), 36-177 (5GHz)
// - Breathing BPM: 6-40 (sanity clamp)
// - Heart rate BPM: 40-180 (sanity clamp)
// - Power duty: 10-100%
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **DSP 加速**: 使用 ESP32-S3 的 SIMD 指令加速相位计算
   ```c
   // 当前: 逐子载波循环
   for (uint16_t sc = 0; sc < n_subcarriers; sc++) {
       phases[sc] = extract_phase(slot->iq_data, sc);
   }
   
   // 优化: 向量化批量处理
   #include <xtensa/sim.h>
   // 使用 EE.VLD 等指令
   ```

2. **内存优化**: PSRAM 分页加载大 WASM 模块
   ```c
   // 当前: 160KB 固定 arena 每模块
   // 优化: 按需分页，支持 >128KB 模块
   ```

3. **信道切换优化**: 使用 ESP-IDF 的 `esp_wifi_set_channel` 非阻塞 API

#### 6.3.2 功能增强

1. **自适应滤波**: 根据环境噪声动态调整带通滤波器截止频率
   ```c
   // 当前: 固定 0.1-0.5 Hz (breathing), 0.8-2.0 Hz (heart rate)
   // 优化: 基于 FFT 的峰值检测自适应调整
   ```

2. **多目标追踪**: 使用子载波聚类算法区分多人位置
   ```c
   // 当前: 简单 Top-K 分组
   // 优化: DBSCAN 或 K-means 聚类
   ```

3. **WASM 热更新**: 支持 A/B 分区式 WASM 模块切换，零停机更新

#### 6.3.3 可靠性提升

1. **看门狗保护**: 为 DSP 任务添加独立看门狗
   ```c
   // 当前: 依赖 FreeRTOS 任务看门狗
   // 优化: 专用 TWDT，检测 process_frame 死循环
   ```

2. **数据完整性校验**: ADR-018 帧添加 CRC32
   ```c
   // 当前: 无校验，依赖 UDP 校验和
   // 优化: 应用层 CRC，检测位翻转
   ```

3. **配置回滚**: NVS 配置损坏时自动恢复出厂设置

#### 6.3.4 安全加固

1. **WASM 沙箱**: 内存访问边界检查
   ```c
   // 当前: 依赖 WASM3 的 sandbox
   // 优化: 额外硬件 MPU 保护
   ```

2. **OTA 签名**: 从 PSK 升级到 Ed25519 签名验证
   ```c
   // 当前: SHA-256-HMAC 完整性检查
   // 优化: 真正的 Ed25519 验证 (需 CONFIG_MBEDTLS_EDDSA_C)
   ```

3. **Secure Boot**: 启用 ESP32-S3 的 Flash Encryption + Secure Boot V2

### 6.4 测试覆盖

**现有测试** (`test/`):
- `fuzz_csi_serialize.c`: libFuzzer 测试序列化函数
- `fuzz_edge_enqueue.c`: SPSC 环形缓冲区压力测试
- `fuzz_nvs_config.c`: 配置验证边界测试

**建议新增**:
- 单元测试: DSP 算法精度验证 (已知输入/期望输出)
- 集成测试: 端到端延迟测量 (CSI → Vitals packet)
- 硬件在环测试: 与真实毫米波传感器联调
- 长期稳定性测试: 7×24 小时运行监测内存泄漏

---

## 附录: 术语表

| 术语 | 解释 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| ADR | Architecture Decision Record，架构决策记录 |
| SPSC | Single-Producer Single-Consumer，单生产者单消费者 |
| RVF | RuVector Format，WASM 模块容器格式 |
| BPM | Breaths/Beats Per Minute，每分钟呼吸/心跳次数 |
| TDM | Time Division Multiplexing，时分复用 |
| QSPI | Quad SPI，四线 SPI 接口 |
| PSRAM | Pseudo-Static RAM，外部伪静态内存 |
