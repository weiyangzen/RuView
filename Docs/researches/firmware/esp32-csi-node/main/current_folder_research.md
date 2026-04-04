# ESP32-CSI-Node Firmware 深度研究文档

**研究范围**: `firmware/esp32-csi-node/main`  
**目标架构**: ESP32-S3 (WiFi CSI 感知节点)  
**文档版本**: 基于代码快照 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 系统定位

ESP32-CSI-Node 是一个**WiFi Channel State Information (CSI) 感知节点固件**，部署于 ESP32-S3 硬件平台，构成分布式人体感知网络的前端采集层。该固件通过以下核心能力实现"无接触式"人体存在检测、生命体征监测和跌倒检测：

- **WiFi CSI 数据采集**: 利用 802.11n/ac 的 CSI 机制捕获信道状态变化
- **边缘信号处理**: 在设备端完成 I/Q 数据处理、相位解卷绕、带通滤波
- **多模态融合**: 可选集成 60GHz mmWave 传感器 (MR60BHA2) 进行数据融合
- **可编程推理**: 支持 WASM 运行时加载自定义感知算法

### 1.2 部署场景

| 场景 | 描述 | 关键配置 |
|------|------|----------|
| 智能家居 | 房间级存在检测、睡眠监测 | `edge_tier=2`, mmWave 融合 |
| 养老监护 | 跌倒检测、生命体征异常告警 | `fall_thresh=15.0`, 低延迟模式 |
| 商业空间 | 多人流量统计、热力图 | 多节点 TDM 协调、Swarm 桥接 |
| 实验室测试 | QEMU 模拟、CI 自动化 | `CONFIG_CSI_MOCK_ENABLED=y` |

### 1.3 核心职责矩阵

```
┌─────────────────────────────────────────────────────────────────┐
│                        硬件抽象层 (HAL)                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ WiFi CSI    │  │ mmWave UART │  │ AMOLED QSPI + Touch     │  │
│  │ (csi_collector)│ (mmwave_sensor)│ (display_hal)          │  │
│  └──────┬──────┘  └──────┬──────┘  └─────────────────────────┘  │
│         │                │                                       │
│         ▼                ▼                                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              边缘处理层 (Edge Processing)                │    │
│  │  • SPSC 无锁环形缓冲区 (Core0→Core1)                     │    │
│  │  • 相位提取与解卷绕 (Phase Unwrapping)                   │    │
│  │  • Biquad IIR 带通滤波 (呼吸 0.1-0.5Hz, 心率 0.8-2.0Hz)   │    │
│  │  • Welford 方差统计 + Top-K 子载波选择                   │    │
│  │  • 零交叉 BPM 估计 (Zero-Crossing)                       │    │
│  │  • 跌倒检测 (Phase Acceleration)                         │    │
│  │  • Delta 压缩 (XOR+RLE)                                  │    │
│  └─────────────────────────────────────────────────────────┘    │
│         │                │                                       │
│         ▼                ▼                                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              可编程层 (WASM Runtime)                      │    │
│  │  • WASM3 解释器 (最多 4 个并发模块)                       │    │
│  │  • Host API: csi_get_phase/amplitude/variance/vitals...  │    │
│  │  • 每帧预算: 10ms (可配置)                                │    │
│  └─────────────────────────────────────────────────────────┘    │
│         │                                                       │
│         ▼                                                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              传输层 (Stream Sender)                       │    │
│  │  • ADR-018 二进制帧格式 (Magic 0xC5110001)               │    │
│  │  • Vitals 包 (Magic 0xC5110002, 32字节)                   │    │
│  │  • Feature Vector (Magic 0xC5110003, 48字节)             │    │
│  │  • Fused Vitals (Magic 0xC5110004, 48字节, mmWave融合)    │    │
│  │  • 压缩帧 (Magic 0xC5110005, XOR+RLE)                     │    │
│  │  • UDP 发送 + ENOMEM 退避机制                              │    │
│  └─────────────────────────────────────────────────────────┘    │
│         │                                                       │
│         ▼                                                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              管理与协调层                                 │    │
│  │  • OTA 更新 (HTTP/8032, PSK 认证)                         │    │
│  │  • Swarm 桥接 (Cognitum Seed 注册/心跳/数据推送)          │    │
│  │  • NVS 配置持久化                                         │    │
│  │  • 电源管理 (Light Sleep, Duty Cycle)                     │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CSI 数据采集 (csi_collector)

**目的**: 从 ESP-IDF WiFi 栈捕获原始 CSI 帧并序列化为 ADR-018 格式。

**关键功能**:
- **混杂模式监听**: 捕获所有 802.11 帧的 CSI，而非仅发往本节点的帧
- **MAC 地址过滤**: 支持按源 MAC 过滤 (ADR-060)
- **信道跳频**: 支持最多 6 个信道的定时跳频 (ADR-029)
- **NDP 帧注入**: 主动发送 Null Data Packet 触发 CSI 测量 (预留接口)

**ADR-018 帧格式** (20 字节头部 + I/Q 数据):
```
[0..3]   Magic: 0xC5110001 (LE u32)
[4]      Node ID
[5]      Number of antennas
[6..7]   Number of subcarriers (LE u16)
[8..11]  Frequency MHz (LE u32)
[12..15] Sequence number (LE u32)
[16]     RSSI (i8)
[17]     Noise floor (i8)
[18..19] Reserved
[20..]   I/Q data (raw bytes from ESP-IDF)
```

### 2.2 边缘信号处理 (edge_processing)

**目的**: 在设备端完成实时信号处理，减少传输带宽并降低延迟。

**处理流水线** (Core 1 DSP 任务，20Hz 采样率):

```
Raw I/Q (52 subcarriers x 2 bytes)
    │
    ▼
Phase Extraction (atan2(Q, I))
    │
    ▼
Phase Unwrapping (消除 2π 跳变)
    │
    ▼
┌─────────────────────────────────────┐
│ Welford Running Statistics          │
│ (每子载波实时方差计算)               │
└─────────────────────────────────────┘
    │
    ▼
Top-K Selection (按方差排序，默认 K=8)
    │
    ▼
┌─────────────────────────────────────┐
│ Biquad IIR Bandpass Filters         │
│ • 呼吸: 0.1-0.5 Hz (Butterworth)    │
│ • 心率: 0.8-2.0 Hz (Butterworth)    │
└─────────────────────────────────────┘
    │
    ▼
Zero-Crossing BPM Estimation
    │
    ▼
Presence Detection (自适应阈值或固定阈值)
    │
    ▼
Fall Detection (相位加速度 > threshold)
    │
    ▼
Multi-Person Vitals (Top-K 分组追踪)
    │
    ▼
Output: Vitals Packet (32 bytes, 1Hz)
```

### 2.3 mmWave 传感器融合 (mmwave_sensor)

**目的**: 通过 UART 接口集成 60GHz/24GHz mmWave 雷达，提供更精确的距离和生命体征数据。

**支持的传感器**:
- **Seeed MR60BHA2** (60GHz): 心率、呼吸率、存在、距离
- **HLK-LD2410** (24GHz): 存在、距离

**融合策略** (Kalman-style):
- 心率: mmWave 80% + CSI 20%
- 呼吸率: mmWave 80% + CSI 20%
- 存在检测: 逻辑 OR

### 2.4 WASM 可编程运行时 (wasm_runtime)

**目的**: 允许动态加载自定义感知算法，无需重新烧录固件。

**Host API 命名空间 `csi`**:
```c
float csi_get_phase(int subcarrier);
float csi_get_amplitude(int subcarrier);
float csi_get_variance(int subcarrier);
float csi_get_bpm_breathing(void);
float csi_get_bpm_heartrate(void);
int   csi_get_presence(void);
float csi_get_motion_energy(void);
int   csi_get_n_persons(void);
int   csi_get_timestamp(void);
void  csi_emit_event(int event_type, float value);
void  csi_log(const char *msg, int len);
int   csi_get_phase_history(float *buf, int max_len);
```

**模块生命周期**:
- `on_init()`: 模块加载时调用一次
- `on_frame(n_sc)`: 每 CSI 帧调用 (~20Hz)
- `on_timer()`: 定时调用 (默认 1Hz)

### 2.5 数据流传输 (stream_sender)

**目的**: 通过 UDP 将处理后的数据发送到聚合器。

**传输包类型**:

| Magic | 类型 | 大小 | 用途 |
|-------|------|------|------|
| 0xC5110001 | ADR-018 CSI 帧 | 可变 | 原始/压缩 CSI 数据 |
| 0xC5110002 | Vitals | 32 字节 | 生命体征、存在状态 |
| 0xC5110003 | Feature Vector | 48 字节 | 8 维归一化特征向量 |
| 0xC5110004 | Fused Vitals | 48 字节 | CSI + mmWave 融合数据 |
| 0xC5110005 | Compressed Frame | 可变 | XOR+RLE 压缩 CSI |

**流控机制**:
- 最小发送间隔: 20ms (50Hz 上限)
- ENOMEM 退避: 100ms 冷却期
- 速率限制跳过计数统计

### 2.6 Swarm 桥接 (swarm_bridge)

**目的**: 将节点注册到 Cognitum Seed 协调器，实现跨区域的群体智能分析。

**协议**:
- 注册: POST `/api/v1/store/ingest` (ID = node_id * 1000000)
- 心跳: 每 30 秒 (ID = node_id * 1000000 + 100000 + ts)
- 幸福度向量: 每 5 秒 (8 维浮点数组，仅当检测到存在时发送)

### 2.7 OTA 更新 (ota_update)

**目的**: 远程固件更新，支持 PSK 认证。

**端点**:
- `GET /ota/status`: 固件版本和分区信息
- `POST /ota`: 上传固件二进制 (最大 900KB)

**安全特性**:
- 可选 PSK 认证 (NVS 配置 `ota_psk`)
- 常量时间令牌比较 (防时序攻击)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SPSC 环形缓冲区 (edge_processing.h)

```c
#define EDGE_RING_SLOTS       16
#define EDGE_MAX_IQ_BYTES     1024

typedef struct {
    uint8_t  iq_data[EDGE_MAX_IQ_BYTES];  // Raw I/Q bytes
    uint16_t iq_len;                      // Actual length
    int8_t   rssi;
    uint8_t  channel;
    uint32_t timestamp_us;
} edge_ring_slot_t;

typedef struct {
    edge_ring_slot_t slots[EDGE_RING_SLOTS];
    volatile uint32_t head;  // Producer (Core 0)
    volatile uint32_t tail;  // Consumer (Core 1)
} edge_ring_buf_t;
```

**设计要点**:
- 无锁设计: 使用 `__sync_synchronize()` 内存屏障
- 单生产者 (WiFi CSI 回调在 Core 0)
- 单消费者 (DSP 任务在 Core 1)
- 满时丢弃: 避免阻塞中断上下文

#### 3.1.2 Biquad IIR 滤波器

```c
typedef struct {
    float b0, b1, b2;  // Numerator
    float a1, a2;      // Denominator (a0 = 1)
    float x1, x2;      // Input delay line
    float y1, y2;      // Output delay line
} edge_biquad_t;
```

**Butterworth 带通设计**:
```c
// fs = 20Hz, f_lo = 0.1Hz, f_hi = 0.5Hz (呼吸)
// fs = 20Hz, f_lo = 0.8Hz, f_hi = 2.0Hz (心率)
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

#### 3.1.3 Welford 运行统计

```c
typedef struct {
    double mean;
    double m2;      // Sum of squares of differences
    uint32_t count;
} edge_welford_t;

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

#### 3.1.4 RVF 容器格式 (WASM 模块)

```c
// Header (32 bytes)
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

// Manifest (96 bytes)
typedef struct __attribute__((packed)) {
    char     module_name[32];
    uint16_t required_host_api; // RVF_HOST_API_V1
    uint32_t capabilities;      // RVF_CAP_* bitmask
    uint32_t max_frame_us;      // Budget override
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

### 3.2 关键流程

#### 3.2.1 主程序初始化流程 (main.c)

```
app_main()
├── nvs_flash_init()
├── nvs_config_load(&g_nvs_config)          // 加载运行时配置
├── wifi_init_sta()                         // WiFi STA 模式
│   └── 等待 IP 获取 (WIFI_CONNECTED_BIT)
├── stream_sender_init_with()               // UDP 发送器
├── csi_collector_init()                    // CSI 采集
│   ├── 启用混杂模式
│   ├── 设置 CSI 配置 (lltf_en, htltf_en...)
│   └── 注册 wifi_csi_callback
├── csi_collector_start_hop_timer()         // 信道跳频 (如配置)
├── edge_processing_init()                  // 边缘 DSP
│   └── xTaskCreatePinnedToCore(edge_task, Core 1)
├── ota_update_init_ex()                    // OTA HTTP 服务器
├── wasm_runtime_init()                     // WASM3 运行时
│   ├── m3_NewEnvironment()
│   └── 预分配 PSRAM arena (160KB/slot)
├── wasm_upload_register()                  // WASM HTTP 端点
├── mmwave_sensor_init()                    // mmWave 传感器
│   ├── UART 探测 (115200/256000 baud)
│   └── 启动解析任务
├── swarm_bridge_init()                     // Swarm 注册
│   └── xTaskCreatePinnedToCore(swarm_task, Core 0)
├── power_mgmt_init()                       // 电源管理
└── display_task_start()                    // AMOLED 显示 (可选)
```

#### 3.2.2 CSI 回调处理流程

```
wifi_csi_callback(ctx, wifi_csi_info_t *info)
├── MAC 地址过滤检查 (g_nvs_config.filter_mac_set)
├── csi_serialize_frame()                   // ADR-018 序列化
│   ├── 计算频率 (channel → MHz)
│   ├── 填充头部 (magic, node_id, n_antennas...)
│   └── 复制 I/Q 数据
├── 速率限制检查 (CSI_MIN_SEND_INTERVAL_US = 20ms)
├── stream_sender_send()                    // UDP 发送
└── edge_enqueue_csi()                      // 推入 SPSC 环形缓冲区
```

#### 3.2.3 DSP 任务处理流程

```
edge_task (Core 1, Priority 5)
└── while(1)
    ├── ring_pop(&slot)                     // 弹出 CSI 帧
    ├── process_frame(&slot)
    │   ├── 相位提取与解卷绕
    │   ├── Welford 方差更新
    │   ├── Top-K 子载波选择 (每 100 帧)
    │   ├── Biquad 带通滤波
    │   ├── 零交叉 BPM 估计
    │   ├── 运动能量计算
    │   ├── 存在检测 (自适应阈值)
    │   ├── 跌倒检测 (相位加速度)
    │   ├── 多人生命体征更新
    │   ├── Delta 压缩 (tier >= 2)
    │   ├── 发送 Vitals 包 (按间隔)
    │   └── wasm_runtime_on_frame()         // 调用 WASM 模块
    └── vTaskDelay(1)                       // 1-tick 让步
```

### 3.3 协议与命令

#### 3.3.1 HTTP API (端口 8032)

**OTA 端点**:
```
GET  /ota/status              → 固件版本、分区信息
POST /ota                     → 固件上传 (需 Bearer PSK)
```

**WASM 管理端点**:
```
POST   /wasm/upload           → 上传 RVF 或原始 WASM
GET    /wasm/list             → 模块列表 (状态、统计)
POST   /wasm/start/:id        → 启动模块
POST   /wasm/stop/:id         → 停止模块
DELETE /wasm/:id              → 卸载模块
```

#### 3.3.2 NVS 配置键值

```
Namespace: "csi_cfg"
Keys:
  ssid, password              // WiFi 凭证
  target_ip, target_port      // UDP 目标
  node_id                     // 节点标识
  hop_count, chan_list        // 信道跳频 (ADR-029)
  dwell_ms                    // 跳频驻留时间
  tdm_slot, tdm_nodes         // TDM 配置
  edge_tier                   // 边缘处理层级
  pres_thresh, fall_thresh    // 检测阈值
  vital_win, vital_int        // 生命体征窗口和间隔
  wasm_max, wasm_verify       // WASM 配置
  wasm_pubkey                 // Ed25519 公钥 (32字节)
  csi_channel                 // CSI 信道覆盖
  filter_mac                  // MAC 过滤器 (6字节)
  seed_url, seed_token        // Swarm 桥接
  zone_name                   // 区域名称
  swarm_hb, swarm_ingest      // Swarm 心跳/摄取间隔
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心模块文件映射

| 功能模块 | 头文件 | 实现文件 | 关键函数 |
|----------|--------|----------|----------|
| CSI 采集 | `csi_collector.h` | `csi_collector.c` | `csi_collector_init()`, `csi_serialize_frame()`, `wifi_csi_callback()` |
| 流传输 | `stream_sender.h` | `stream_sender.c` | `stream_sender_init_with()`, `stream_sender_send()` |
| 边缘处理 | `edge_processing.h` | `edge_processing.c` | `edge_processing_init()`, `edge_enqueue_csi()`, `edge_task()` |
| NVS 配置 | `nvs_config.h` | `nvs_config.c` | `nvs_config_load()` |
| WASM 运行时 | `wasm_runtime.h` | `wasm_runtime.c` | `wasm_runtime_init()`, `wasm_runtime_on_frame()` |
| WASM 上传 | `wasm_upload.h` | `wasm_upload.c` | `wasm_upload_register()` |
| RVF 解析 | `rvf_parser.h` | `rvf_parser.c` | `rvf_parse()`, `rvf_verify_signature()` |
| mmWave 传感器 | `mmwave_sensor.h` | `mmwave_sensor.c` | `mmwave_sensor_init()`, `mr60_feed_byte()` |
| Swarm 桥接 | `swarm_bridge.h` | `swarm_bridge.c` | `swarm_bridge_init()`, `swarm_task()` |
| OTA 更新 | `ota_update.h` | `ota_update.c` | `ota_update_init_ex()`, `ota_upload_handler()` |
| 电源管理 | `power_mgmt.h` | `power_mgmt.c` | `power_mgmt_init()` |
| 显示任务 | `display_task.h` | `display_task.c` | `display_task_start()` |
| 显示 HAL | `display_hal.h` | `display_hal.c` | `display_hal_init_panel()`, `display_hal_draw()` |
| 显示 UI | `display_ui.h` | `display_ui.c` | `display_ui_create()`, `display_ui_update()` |
| Mock CSI | `mock_csi.h` | `mock_csi.c` | `mock_csi_init()`, `mock_timer_cb()` |
| 主程序 | - | `main.c` | `app_main()`, `wifi_init_sta()` |

### 4.2 配置与构建文件

| 文件 | 用途 |
|------|------|
| `CMakeLists.txt` | 组件源文件列表、条件编译 (Mock/Display) |
| `Kconfig.projbuild` | menuconfig 配置定义 |
| `idf_component.yml` | 托管组件依赖 (LVGL, touch drivers) |
| `lv_conf.h` | LVGL 编译时配置 |

### 4.3 关键代码行号参考

**CSI 序列化** (`csi_collector.c:87-150`):
```c
size_t csi_serialize_frame(const wifi_csi_info_t *info, uint8_t *buf, size_t buf_len)
```

**相位解卷绕** (`edge_processing.c:141-148`):
```c
static inline float unwrap_phase(float prev, float curr) {
    float diff = curr - prev;
    if (diff > M_PI)       diff -= 2.0f * M_PI;
    else if (diff < -M_PI) diff += 2.0f * M_PI;
    return prev + diff;
}
```

**零交叉 BPM 估计** (`edge_processing.c:187-214`):
```c
static float estimate_bpm_zero_crossing(const float *history, uint16_t len,
                                        float sample_rate)
```

**跌倒检测** (`edge_processing.c:814-843`):
```c
// 需要 EDGE_FALL_CONSEC_MIN (3) 帧连续超过阈值
// 5 秒冷却期防止告警风暴
```

**WASM Host API 绑定** (`wasm_runtime.c:111-288`):
```c
static m3ApiRawFunction(host_csi_get_phase) { ... }
// ... 其他 host 函数
```

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件依赖

```
必需:
  - freertos          (任务、队列、信号量)
  - esp_wifi          (WiFi CSI API)
  - nvs_flash         (NVS 存储)
  - esp_timer         (高精度计时)
  - esp_http_server   (OTA HTTP 服务)
  - esp_ota_ops       (OTA 固件更新)
  - lwip              (UDP 套接字)
  - mbedtls           (SHA-256, Ed25519)
  - esp_lcd           (QSPI 显示)
  - driver            (UART, GPIO, I2C, SPI)

可选 (条件编译):
  - lvgl              (图形库, CONFIG_DISPLAY_ENABLE)
  - esp_lcd_touch     (触摸驱动, CONFIG_DISPLAY_ENABLE)
  - wasm3             (WASM3 解释器, CONFIG_WASM_ENABLE)
```

### 5.2 外部硬件接口

| 接口 | 设备 | 参数 |
|------|------|------|
| WiFi | ESP32-S3 内置 | 802.11 b/g/n, CSI 模式 |
| UART1 | mmWave 传感器 | 115200/256000 baud, 8N1 |
| QSPI | SH8601 AMOLED | 40MHz, CS=12, CLK=11, D0-D3=4-7 |
| I2C | FT3168 触摸 + TCA9554 | 400kHz, SDA=15, SCL=14 |

### 5.3 网络交互

```
ESP32-S3 CSI Node
    │
    ├── UDP ──→ Aggregator (g_nvs_config.target_ip:target_port)
    │            • ADR-018 CSI 帧
    │            • Vitals 包
    │            • Feature Vector
    │
    ├── HTTP ──→ Cognitum Seed (g_nvs_config.seed_url)
    │            • POST /api/v1/store/ingest
    │            • 注册、心跳、幸福度向量
    │
    └── HTTP ←── OTA 客户端
                 • GET /ota/status
                 • POST /ota (固件上传)
```

### 5.4 数据流向

```
┌─────────────────────────────────────────────────────────────────┐
│                        数据流向图                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  WiFi CSI / Mock CSI                                            │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────────┐   │
│  │ CSI Callback │────→│ SPSC Ring   │────→│ Edge DSP Task   │   │
│  │ (Core 0)     │     │ Buffer      │     │ (Core 1)        │   │
│  └─────────────┘     └─────────────┘     └────────┬────────┘   │
│       │                                           │             │
│       │ (ADR-018 帧)                              │ (处理后)    │
│       ▼                                           ▼             │
│  ┌─────────────┐     ┌─────────────────────────────────────┐   │
│  │ UDP Sender  │←────│ • Vitals 包 (32B)                   │   │
│  │             │     │ • Feature Vector (48B)              │   │
│  └──────┬──────┘     │ • Fused Vitals (48B, mmWave融合)    │   │
│         │            │ • WASM 事件输出                     │   │
│         │            └─────────────────────────────────────┘   │
│         │                           │                           │
│         ▼                           ▼                           │
│  ┌─────────────┐              ┌─────────────┐                   │
│  │ Aggregator  │              │ WASM Modules│                   │
│  │ (Server)    │              │ (Tier 3)    │                   │
│  └─────────────┘              └─────────────┘                   │
│                                                                 │
│  mmWave UART ──→ mmwave_sensor.c ──→ 融合 ──→ Fused Vitals     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存与稳定性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| lwIP ENOMEM | 高 CSI 速率下 UDP 发送缓冲区耗尽 | 速率限制 (20ms 间隔)、ENOMEM 退避机制 |
| 栈溢出 | DSP 任务栈使用接近 8KB 上限 | 静态 scratch 缓冲区、编译时 `-Wstack-usage` |
| PSRAM 碎片 | WASM 模块动态分配导致碎片 | 预分配固定 arena (160KB/slot) |
| 环形缓冲区溢出 | 突发流量超过 16 槽容量 | 丢弃计数统计、消费者优先级优化 |

#### 6.1.2 信号处理风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 相位解卷绕失败 | 高噪声导致 2π 跳变检测错误 | 多子载波投票、异常值剔除 |
| BPM 估计误差 | 零交叉法对不规则呼吸敏感 | 多周期平均、异常值过滤 |
| 跌倒误报 | 正常快速运动触发加速度阈值 | 连续帧检测 (3帧)、5秒冷却期 |
| 多径干扰 | 复杂环境导致多径叠加 | Top-K 子载波选择、方差加权 |

#### 6.1.3 安全风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| OTA 未授权更新 | 默认无 PSK 时接受任何固件 | 生产环境必须配置 `ota_psk` |
| WASM 恶意代码 | 上传的 WASM 可能包含无限循环 | 每帧预算限制 (10ms)、错误计数停机 |
| 签名验证绕过 | `CONFIG_WASM_SKIP_SIGNATURE` 用于开发 | 生产构建禁用此选项 |
| 时序攻击 | 令牌比较非常量时间 | `ota_check_auth()` 使用 XOR 比较 |

### 6.2 边界条件

#### 6.2.1 配置边界

```c
// 信道跳频
#define CSI_HOP_CHANNELS_MAX    6       // 最大信道数
#define CSI_MIN_SEND_INTERVAL_US 20000  // 最小发送间隔 (50Hz)

// 边缘处理
#define EDGE_RING_SLOTS         16      // 环形缓冲区槽数
#define EDGE_MAX_IQ_BYTES       1024    // 每槽最大 I/Q 字节
#define EDGE_PHASE_HISTORY_LEN  256     // 相位历史深度
#define EDGE_TOP_K              8       // Top-K 子载波数
#define EDGE_MAX_PERSONS        4       // 最大追踪人数
#define EDGE_CALIB_FRAMES       1200    // 校准帧数 (~60s @ 20Hz)

// WASM 运行时
#define WASM_MAX_MODULES        4       // 最大并发模块
#define WASM_MAX_MODULE_SIZE    (128*1024)  // 最大模块大小
#define WASM_STACK_SIZE         (8*1024)    // 模块栈大小
#define WASM_ARENA_SIZE         (160*1024)  // 每槽 PSRAM
#define WASM_FRAME_BUDGET_US    10000       // 每帧预算 (10ms)
#define WASM_MAX_EVENTS         16          // 每帧最大事件

// OTA
#define OTA_MAX_SIZE            (900*1024)  // 最大固件大小
```

#### 6.2.2 运行时边界

- **采样率**: 固定 ~20Hz (ESP32-S3 CSI 回调速率)
- **WiFi 信道**: 2.4GHz (1-14) 或 5GHz (36-177)
- **RSSI 范围**: -90 到 -10 dBm
- **BPM 有效范围**: 呼吸 6-40 BPM, 心率 40-180 BPM
- **距离范围**: 依赖 mmWave 传感器 (MR60BHA2: ~0.5-3m)

### 6.3 改进建议

#### 6.3.1 性能优化

1. **HNSW 索引子载波选择**: 当前 Top-K 使用 O(n*k) 选择排序，对于大量子载波可引入近似最近邻算法
2. **批处理 DSP**: 当前每帧单独处理，可考虑小批量处理提高缓存效率
3. **SIMD 优化**: ESP32-S3 支持向量指令，可加速 I/Q 数据预处理

#### 6.3.2 功能增强

1. **自适应滤波**: 当前使用固定 Butterworth 系数，可引入自适应 LMS/RLS 滤波跟踪非平稳信号
2. **机器学习推理**: 在 Tier 3 支持 TensorFlow Lite Micro 模型
3. **多节点协同**: 实现 CSI-MIMO 多节点联合定位
4. **低延迟模式**: 优化任务优先级和缓冲区大小，目标 <50ms 端到端延迟

#### 6.3.3 可靠性改进

1. **看门狗集成**: 为 WASM 运行时添加独立看门狗
2. **CRC 校验**: ADR-018 帧添加尾部 CRC
3. **断线重连**: WiFi 和 Swarm 连接添加指数退避重连
4. **持久化日志**: 关键事件写入 NVS 循环缓冲区

#### 6.3.4 安全加固

1. **安全启动**: 启用 ESP32-S3 Secure Boot V2
2. **闪存加密**: 启用 Flash Encryption
3. **WASM 沙箱**: 增加内存访问边界检查
4. **审计日志**: 记录所有 OTA 和 WASM 上传操作

#### 6.3.5 可维护性

1. **单元测试**: 为 DSP 算法添加 QEMU 单元测试 (基于 mock_csi)
2. **性能剖析**: 添加 ESP-IDF Application Level Tracing 支持
3. **配置验证**: 在 `nvs_config_load()` 中添加范围检查
4. **文档生成**: 使用 Doxygen 从注释生成 API 文档

---

## 7. 附录

### 7.1 ADR 引用映射

| ADR | 描述 | 相关文件 |
|-----|------|----------|
| ADR-018 | CSI 二进制帧格式 | `csi_collector.h`, `csi_collector.c` |
| ADR-029 | 多频信道跳频 | `csi_collector.c` |
| ADR-039 | 边缘智能 | `edge_processing.h`, `edge_processing.c` |
| ADR-040 | WASM 可编程感知 | `wasm_runtime.h`, `wasm_runtime.c`, `wasm_upload.c` |
| ADR-045 | AMOLED 显示 | `display_*.h`, `display_*.c` |
| ADR-050 | OTA PSK 认证 | `ota_update.c`, `wasm_upload.c` |
| ADR-060 | MAC 过滤和信道覆盖 | `csi_collector.c`, `nvs_config.c` |
| ADR-061 | Mock CSI 生成器 | `mock_csi.h`, `mock_csi.c` |
| ADR-063 | mmWave 传感器融合 | `mmwave_sensor.h`, `mmwave_sensor.c` |
| ADR-066 | Swarm 桥接 | `swarm_bridge.h`, `swarm_bridge.c` |
| ADR-069 | 特征向量包 | `edge_processing.c` |

### 7.2 调试命令参考

```bash
# 监控 CSI 回调速率
idf.py monitor | grep "CSI cb"

# 查看 Vitals 输出
idf.py monitor | grep "Vitals:"

# 查看 WASM 运行时状态
idf.py monitor | grep "wasm_rt"

# 查看 Swarm 桥接状态
idf.py monitor | grep "swarm"

# 查看 mmWave 传感器
idf.py monitor | grep "mmwave"
```

### 7.3 配置示例

```bash
# 生产环境配置 (NVS)
nvs_set ssid     str "HomeWiFi"
nvs_set password str "SecurePass"
nvs_set target_ip str "192.168.1.100"
nvs_set target_port u16 5005
nvs_set node_id  u8  1
nvs_set edge_tier u8 2
nvs_set hop_count u8 3
nvs_set chan_list blob "\x01\x06\x0b"
nvs_set dwell_ms u32 100
nvs_set wasm_verify u8 1
nvs_set wasm_pubkey blob "<32-byte-hex>"
nvs_set seed_url str "http://seed.cognitum.local:8080"
nvs_set seed_token str "BearerTokenFromPairing"
```

---

*文档结束*
