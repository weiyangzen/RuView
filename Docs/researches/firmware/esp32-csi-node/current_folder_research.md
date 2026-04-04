# ESP32-CSI-Node Firmware 深度研究文档

> 研究范围：`firmware/esp32-csi-node` 目录下的源代码、配置、测试和脚本
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

ESP32-CSI-Node 是一个基于 ESP32-S3 的 WiFi CSI (Channel State Information) 数据采集与边缘感知节点固件。它通过监听 WiFi 信道的信道状态信息，实现无接触式人体存在检测、生命体征监测（呼吸、心率）、跌倒检测等功能。

### 1.2 核心使用场景

| 场景 | 描述 |
|------|------|
| **智能家居** | 检测房间是否有人，自动控制照明和空调 |
| **健康监护** | 无接触式监测老人/病人的呼吸频率和心率 |
| **安防监控** | 跌倒检测、非法入侵检测 |
| **多节点定位** | 通过多个 CSI 节点协同，实现室内人员定位 |
| **科研实验** | 提供原始 CSI 数据用于 WiFi 感知算法研究 |

### 1.3 系统架构角色

```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32-CSI-Node (边缘节点)                  │
├─────────────────────────────────────────────────────────────┤
│  Layer 0: WiFi CSI 采集 (csi_collector.c)                    │
│  Layer 1: UDP 数据流发送 (stream_sender.c)                   │
│  Layer 2: 边缘信号处理 (edge_processing.c) ← Tier 1/2        │
│  Layer 3: WASM 可编程感知 (wasm_runtime.c) ← Tier 3          │
│  Layer 4: mmWave 传感器融合 (mmwave_sensor.c)                │
│  Layer 5: 集群协调 (swarm_bridge.c)                          │
│  Layer 6: OTA/配置管理 (ota_update.c, nvs_config.c)          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Cognitum Seed   │
                    │  (云端聚合器)     │
                    └──────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能模块清单

| 模块 | 文件 | 功能目的 | ADR 编号 |
|------|------|----------|----------|
| CSI 采集器 | `csi_collector.c/h` | 从 ESP32 WiFi 驱动获取 CSI 数据并序列化 | ADR-018 |
| 流发送器 | `stream_sender.c/h` | 通过 UDP 将 CSI 帧发送到聚合器 | ADR-018 |
| 边缘处理 | `edge_processing.c/h` | 双核 DSP 流水线：相位提取、滤波、生命体征估计 | ADR-039 |
| NVS 配置 | `nvs_config.c/h` | 运行时配置管理，支持 provision.py 配置 | - |
| OTA 更新 | `ota_update.c/h` | HTTP OTA 固件更新，支持 PSK 认证 | ADR-050 |
| 电源管理 | `power_mgmt.c/h` | 轻量级休眠，WiFi 节能模式 | - |
| WASM 运行时 | `wasm_runtime.c/h` | WASM3 解释器，支持热加载感知算法 | ADR-040 |
| WASM 上传 | `wasm_upload.c/h` | HTTP 端点管理 WASM 模块生命周期 | ADR-040 |
| RVF 解析器 | `rvf_parser.c/h` | 解析签名的 WASM 容器格式 | ADR-040 |
| mmWave 传感器 | `mmwave_sensor.c/h` | 支持 MR60BHA2/LD2410 毫米波雷达 | ADR-063 |
| 集群桥接 | `swarm_bridge.c/h` | 与 Cognitum Seed 协调器通信 | ADR-066 |
| 显示任务 | `display_task.c/h` | LVGL AMOLED 显示屏 UI | ADR-045 |
| 显示 HAL | `display_hal.c/h` | SH8601 QSPI 显示屏驱动 | ADR-045 |
| 显示 UI | `display_ui.c/h` | 4 视图可滑动 UI | ADR-045 |
| CSI 模拟器 | `mock_csi.c/h` | QEMU 测试用的合成 CSI 生成器 | ADR-061 |

### 2.2 边缘处理层级 (Edge Tiers)

```
Tier 0 (Raw):     CSI 原始数据直接发送到云端
Tier 1 (Basic):   本地 presence/motion 检测
Tier 2 (Full):    完整 DSP 流水线 + 生命体征 + 压缩 + 多人
Tier 3 (WASM):    可编程 WASM 模块在 Tier 2 基础上运行
```

---

## 3. 具体技术实现

### 3.1 CSI 数据采集与序列化 (csi_collector.c)

#### 3.1.1 ADR-018 二进制帧格式

```
[0..3]   Magic: 0xC5110001 (LE uint32)
[4]      Node ID (uint8)
[5]      Number of antennas (uint8)
[6..7]   Number of subcarriers (LE uint16)
[8..11]  Frequency MHz (LE uint32)
[12..15] Sequence number (LE uint32)
[16]     RSSI (int8)
[17]     Noise floor (int8)
[18..19] Reserved (2 bytes)
[20..]   I/Q data (raw bytes from ESP-IDF)
```

#### 3.1.2 关键代码路径

```c
// csi_collector.c:87-150
csi_serialize_frame(const wifi_csi_info_t *info, uint8_t *buf, size_t buf_len)
```

**处理流程：**
1. 从 `wifi_csi_info_t` 提取 RSSI、Channel、I/Q 数据
2. 根据信道号计算频率 (2.4GHz: 2412+(ch-1)*5, 5GHz: 5000+ch*5)
3. 填充 ADR-018 头部 (20 字节)
4. 复制 I/Q 数据

#### 3.1.3 信道跳频 (ADR-029)

```c
// csi_collector.c:55-70
static uint8_t  s_hop_channels[CSI_HOP_CHANNELS_MAX] = {1, 6, 11, 36, 40, 44};
static uint8_t  s_hop_count   = 1;
static uint32_t s_dwell_ms    = 50;
static esp_timer_handle_t s_hop_timer = NULL;
```

**跳频机制：**
- 通过 `csi_collector_set_hop_table()` 配置跳频表
- `esp_timer` 周期性触发 `csi_hop_next_channel()`
- 调用 `esp_wifi_set_channel()` 切换信道

#### 3.1.4 MAC 地址过滤 (ADR-060)

```c
// csi_collector.c:160-164
if (g_nvs_config.filter_mac_set) {
    if (memcmp(info->mac, g_nvs_config.filter_mac, 6) != 0) {
        return;  // Source MAC doesn't match filter — skip frame.
    }
}
```

### 3.2 UDP 流发送 (stream_sender.c)

#### 3.2.1 ENOMEM 退避机制

```c
// stream_sender.c:28-31
static int64_t s_backoff_until_us = 0;
#define ENOMEM_COOLDOWN_MS  100
#define ENOMEM_LOG_INTERVAL 50
```

**机制说明：**
- 当 `sendto()` 返回 ENOMEM (errno 12) 时，进入退避状态
- 停止发送 100ms，让 lwIP 回收 packet buffer
- 防止连续发送失败导致 guru meditation crash

#### 3.2.2 发送速率限制

```c
// csi_collector.c:52
#define CSI_MIN_SEND_INTERVAL_US  (20 * 1000)  // 20ms = 50Hz max
```

### 3.3 边缘信号处理 (edge_processing.c)

#### 3.3.1 双核流水线架构

```
Core 0 (WiFi Task):  CSI 回调 → ring_push() → SPSC Ring Buffer
                                    ↓
Core 1 (DSP Task):   ring_pop() → process_frame() → 发送生命体征包
```

#### 3.3.2 SPSC 无锁环形缓冲区

```c
// edge_processing.h:52-66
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
    volatile uint32_t head;  // Written by producer (Core 0)
    volatile uint32_t tail;  // Written by consumer (Core 1)
} edge_ring_buf_t;
```

**关键特性：**
- 单生产者单消费者 (SPSC) 无锁设计
- 使用 `__sync_synchronize()` 内存屏障
- 满时丢弃新帧 (s_ring_drops 计数)

#### 3.3.3 DSP 处理流水线 (process_frame)

```c
// edge_processing.c:708-893
static void process_frame(const edge_ring_slot_t *slot)
```

**处理步骤：**

| 步骤 | 处理 | 代码位置 |
|------|------|----------|
| 1 | 相位提取 (atan2f(Q, I)) | L720-730 |
| 2 | 相位解缠绕 (unwrap_phase) | L142-148 |
| 3 | Welford 方差更新 | L154-173, L734-736 |
| 4 | Top-K 子载波选择 (每 100 帧) | L301-330, L739-741 |
| 5 | 双二阶 IIR 带通滤波 | L100-127, L754-760 |
| 6 | BPM 估计 (过零检测) | L187-214, L774-780 |
| 7 | 运动能量计算 | L783-796 |
| 8 | 存在检测 (自适应阈值) | L336-360, L799-812 |
| 9 | 跌倒检测 (相位加速度 + 去抖) | L814-843 |
| 10 | 多人生命体征 | L474-548 |
| 11 | Delta 压缩 (XOR+RLE) | L376-413, L849-851 |
| 12 | 发送生命体征包 | L554-638, L857 |
| 13 | 发送特征向量 (ADR-069) | L644-702, L858 |
| 14 | 分发到 WASM 运行时 | L874-892 |

#### 3.3.4 双二阶 IIR 滤波器

```c
// edge_processing.c:100-127
typedef struct {
    float b0, b1, b2;  // Numerator coefficients
    float a1, a2;      // Denominator coefficients (a0 = 1)
    float x1, x2;      // Input delay line
    float y1, y2;      // Output delay line
} edge_biquad_t;

// 呼吸带通: 0.1-0.5 Hz
// 心率带通: 0.8-2.0 Hz
```

#### 3.3.5 生命体征包格式 (32 字节)

```c
// edge_processing.h:95-108
typedef struct __attribute__((packed)) {
    uint32_t magic;          // 0xC5110002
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
```

#### 3.3.6 融合生命体征包 (48 字节, ADR-063)

```c
// edge_processing.h:129-151
typedef struct __attribute__((packed)) {
    // 前 32 字节同 edge_vitals_pkt_t
    uint32_t magic;          // 0xC5110004
    // ...
    // mmWave 扩展 (16 字节)
    float    mmwave_hr_bpm;
    float    mmwave_br_bpm;
    float    mmwave_distance;
    uint8_t  mmwave_targets;
    uint8_t  mmwave_confidence;
    // ...
} edge_fused_vitals_pkt_t;  // 48 bytes
```

**融合策略：**
- 心率：mmWave 80% + CSI 20% (mmWave 更准确)
- 呼吸：同上
- 置信度：mmWave 存在时 90%，仅 CSI 时 50%

### 3.4 WASM 可编程感知 (wasm_runtime.c)

#### 3.4.1 WASM3 运行时架构

```
┌─────────────────────────────────────┐
│         WASM Runtime (Tier 3)        │
├─────────────────────────────────────┤
│  Slot 0 │ Slot 1 │ Slot 2 │ Slot 3  │  ← 最多 4 个模块
├─────────────────────────────────────┤
│  Module State: EMPTY/LOADED/RUNNING │
│  Binary: 指向 PSRAM arena (160KB)   │
│  Runtime: IM3Runtime (WASM3)        │
│  Exports: on_init, on_frame, on_timer│
└─────────────────────────────────────┘
```

#### 3.4.2 Host API (csi 命名空间)

```c
// wasm_runtime.h:10-27
// csi_get_phase(subcarrier) -> f32
// csi_get_amplitude(subcarrier) -> f32
// csi_get_variance(subcarrier) -> f32
// csi_get_bpm_breathing() -> f32
// csi_get_bpm_heartrate() -> f32
// csi_get_presence() -> i32
// csi_get_motion_energy() -> f32
// csi_get_n_persons() -> i32
// csi_get_timestamp() -> i32
// csi_emit_event(event_type, value)
// csi_log(ptr, len)
// csi_get_phase_history(buf_ptr, max_len) -> i32
```

#### 3.4.3 能力系统 (RVF_CAP_*)

```c
// rvf_parser.h:36-43
#define RVF_CAP_READ_PHASE     (1 << 0)
#define RVF_CAP_READ_AMPLITUDE (1 << 1)
#define RVF_CAP_READ_VARIANCE  (1 << 2)
#define RVF_CAP_READ_VITALS    (1 << 3)
#define RVF_CAP_READ_HISTORY   (1 << 4)
#define RVF_CAP_EMIT_EVENTS    (1 << 5)
#define RVF_CAP_LOG            (1 << 6)
```

#### 3.4.4 帧预算控制

```c
// wasm_runtime.h:74-78
#ifdef CONFIG_WASM_FRAME_BUDGET_US
#define WASM_FRAME_BUDGET_US CONFIG_WASM_FRAME_BUDGET_US
#else
#define WASM_FRAME_BUDGET_US 10000  // 默认 10ms
#endif
```

**预算超限处理：**
- 连续 10 次超预算 → 停止模块
- 单次超预算 → 计数器增加
- 正常帧且耗时 < 预算/2 → 重置计数器

### 3.5 RVF 容器格式 (rvf_parser.c)

#### 3.5.1 二进制布局

```
[Header: 32 bytes] [Manifest: 96 bytes] [WASM payload: N bytes]
[Signature: 0/64 bytes] [Test vectors: M bytes]
```

#### 3.5.2 Header (32 bytes)

```c
// rvf_parser.h:50-60
typedef struct __attribute__((packed)) {
    uint32_t magic;             // 0x01465652 "RVF\x01"
    uint16_t format_version;    // 1
    uint16_t flags;             // RVF_FLAG_*
    uint32_t manifest_len;      // 96
    uint32_t wasm_len;
    uint32_t signature_len;     // 0 or 64
    uint32_t test_vectors_len;
    uint32_t total_len;
    uint32_t reserved;
} rvf_header_t;
```

#### 3.5.3 Manifest (96 bytes)

```c
// rvf_parser.h:65-78
typedef struct __attribute__((packed)) {
    char     module_name[32];
    uint16_t required_host_api;     // RVF_HOST_API_V1
    uint32_t capabilities;          // RVF_CAP_*
    uint32_t max_frame_us;          // 帧预算
    uint16_t max_events_per_sec;
    uint16_t memory_limit_kb;
    uint16_t event_schema_version;
    uint8_t  build_hash[32];        // SHA-256 of WASM
    uint16_t min_subcarriers;
    uint16_t max_subcarriers;
    char     author[10];
    uint8_t  _reserved[2];
} rvf_manifest_t;
```

#### 3.5.4 签名验证

由于 ESP-IDF v5.2 mbedtls 不支持 Ed25519，使用 SHA-256-HMAC 替代：

```c
// rvf_parser.c:201-236
// expected = SHA-256(pubkey || header+manifest+wasm)
// 对比 signature 的前 32 字节
```

### 3.6 mmWave 传感器 (mmwave_sensor.c)

#### 3.6.1 支持的传感器

| 传感器 | 类型 | 波特率 | 能力 |
|--------|------|--------|------|
| Seeed MR60BHA2 | 60GHz | 115200 | 心率、呼吸、存在、距离 |
| HLK-LD2410 | 24GHz | 256000 | 存在、距离 |

#### 3.6.2 自动检测机制

```c
// mmwave_sensor.c:373-410
static mmwave_type_t probe_at_baud(uint32_t baud)
```

**检测流程：**
1. 先尝试 115200 (MR60BHA2)
2. 检测 SOF=0x01 且帧格式有效
3. 再尝试 256000 (LD2410)
4. 检测 0xF4F3F2F1 头部

#### 3.6.3 MR60BHA2 协议解析

```
[0]    SOF = 0x01
[1-2]  Frame ID (uint16 BE)
[3-4]  Data Length (uint16 BE)
[5-6]  Frame Type (uint16 BE)
[7]    Header Checksum = ~XOR(bytes 0..6)
[8..N] Payload
[N+1]  Data Checksum = ~XOR(payload)

Frame Types:
  0x0A14 = breathing
  0x0A15 = heart rate
  0x0A16 = distance
  0x0F09 = presence
```

### 3.7 集群桥接 (swarm_bridge.c)

#### 3.7.1 Cognitum Seed 通信

```c
// swarm_bridge.c:32
#define SWARM_INGEST_PATH  "/api/v1/store/ingest"
```

**消息格式 (JSON)：**
```json
{"vectors":[[id, [f0, f1, f2, f3, f4, f5, f6, f7]]]}
```

**ID 编码方案：**
- Registration: `node_id * 1000000`
- Heartbeat: `node_id * 1000000 + 100000 + ts_sec`
- Happiness: `node_id * 1000000 + 200000 + ts_sec`

#### 3.7.2 心跳与数据摄入

```c
// swarm_bridge.c:73-78
if (s_cfg.heartbeat_sec == 0) s_cfg.heartbeat_sec = 30;
if (s_cfg.ingest_sec == 0) s_cfg.ingest_sec = 5;
```

- 心跳：每 30 秒发送一次（无论是否有 presence）
- Happiness 摄入：每 5 秒发送一次（仅当 presence 检测到时）

### 3.8 CSI 模拟器 (mock_csi.c)

#### 3.8.1 测试场景

| 场景 ID | 名称 | 描述 |
|---------|------|------|
| 0 | EMPTY | 空房间，低噪声基线 |
| 1 | STATIC_PERSON | 静止人员，幅度凹陷 |
| 2 | WALKING | 行走人员，移动反射体 |
| 3 | FALL | 跌倒事件，相位突变 |
| 4 | MULTI_PERSON | 多人在不同位置 |
| 5 | CHANNEL_SWEEP | 信道 1/6/11/36 扫描 |
| 6 | MAC_FILTER | MAC 地址过滤测试 |
| 7 | RING_OVERFLOW | 突发 1000 帧测试环形缓冲区溢出 |
| 8 | BOUNDARY_RSSI | RSSI 从 -90 到 -10 扫描 |
| 9 | ZERO_LENGTH | 零长度 I/Q 负载（错误用例） |
| 255 | ALL | 顺序运行所有场景 |

#### 3.8.2 信号模型

```c
// mock_csi.c:194-226
// A_k(t) = A_base + A_person * exp(-d_k^2 / sigma^2) + noise
// phi_k(t) = phi_base + (2*pi*d / lambda) + breathing_mod(t) + noise
```

---

## 4. 关键代码路径与文件引用

### 4.1 启动流程

```
main.c:app_main()
    ├── nvs_flash_init()
    ├── nvs_config_load(&g_nvs_config)          [nvs_config.c:19]
    ├── wifi_init_sta()                          [main.c:76]
    │   └── esp_wifi_connect()
    ├── stream_sender_init_with()                [stream_sender.c:61]
    ├── csi_collector_init()                     [csi_collector.c:216]
    │   └── esp_wifi_set_csi_rx_cb(wifi_csi_callback)
    ├── edge_processing_init()                   [edge_processing.c:980]
    │   └── xTaskCreatePinnedToCore(edge_task, ..., 1)  // Core 1
    ├── ota_update_init_ex()                     [ota_update.c:263]
    ├── wasm_runtime_init()                      [wasm_runtime.c:406]
    ├── mmwave_sensor_init()                     [mmwave_sensor.c:473]
    ├── swarm_bridge_init()                      [swarm_bridge.c:62]
    └── display_task_start()                     [display_task.c:82]
```

### 4.2 CSI 数据流

```
WiFi Driver
    └── wifi_csi_callback()                      [csi_collector.c:155]
        ├── MAC 过滤检查                         [csi_collector.c:160]
        ├── csi_serialize_frame()                [csi_collector.c:175]
        │   └── 构建 ADR-018 帧
        ├── stream_sender_send()                 [stream_sender.c:66]
        │   └── sendto() UDP 发送
        └── edge_enqueue_csi()                   [edge_processing.c:940]
            └── ring_push()                      [edge_processing.c:52]
                └── SPSC 环形缓冲区

edge_task() (Core 1)                             [edge_processing.c:899]
    └── ring_pop()                               [edge_processing.c:75]
        └── process_frame()                      [edge_processing.c:708]
            └── 完整 DSP 流水线
```

### 4.3 HTTP API 端点

```
OTA Server (Port 8032)
    ├── GET  /ota/status                         [ota_update.c:78]
    ├── POST /ota                                [ota_update.c:102]
    ├── POST /wasm/upload                        [wasm_upload.c:85]
    ├── GET  /wasm/list                          [wasm_upload.c:232]
    ├── POST /wasm/start/:id                     [wasm_upload.c:288]
    ├── POST /wasm/stop/:id                      [wasm_upload.c:314]
    └── DELETE /wasm/:id                         [wasm_upload.c:340]
```

### 4.4 配置文件路径

| 文件 | 用途 |
|------|------|
| `sdkconfig.defaults` | 默认 SDK 配置 (ESP32-S3, 8MB Flash, CSI 启用) |
| `partitions_4mb.csv` | 4MB Flash 分区表 |
| `partitions_display.csv` | 8MB Flash 分区表 (带显示支持) |
| `Kconfig.projbuild` | 项目级 menuconfig 配置选项 |

---

## 5. 依赖与外部交互

### 5.1 ESP-IDF 组件依赖

```cmake
# main/CMakeLists.txt
idf_component_register(
    SRCS ${SRCS}
    INCLUDE_DIRS "."
    REQUIRES esp_lcd esp_lcd_touch lvgl  # 当 CONFIG_DISPLAY_ENABLE=y
)
```

**必需组件：**
- `esp_wifi`: WiFi 驱动和 CSI 支持
- `esp_timer`: 高精度定时器
- `nvs_flash`: 非易失性存储
- `esp_ota`: OTA 更新
- `esp_http_server`: HTTP 服务器
- `esp_http_client`: HTTP 客户端 (swarm_bridge)
- `driver`: UART、GPIO、SPI、I2C
- `mbedtls`: SHA-256、签名验证

**可选组件：**
- `esp_lcd`, `esp_lcd_touch`: 显示支持
- `lvgl`: 图形库
- `wasm3`: WASM 运行时 (components/wasm3)

### 5.2 外部工具依赖

| 工具 | 用途 |
|------|------|
| ESP-IDF v5.2+ | 构建系统 |
| esptool.py | 固件烧录 |
| provision.py | NVS 配置烧录 |
| nvs_partition_gen.py | NVS 分区生成 |

### 5.3 网络协议

| 协议 | 用途 | 端口 |
|------|------|------|
| UDP | CSI 原始数据、生命体征包 | 5005 (可配置) |
| HTTP | OTA 更新、WASM 管理 | 8032 |
| HTTP | Cognitum Seed 通信 | 8080 (可配置) |

### 5.4 硬件依赖

| 硬件 | 用途 | 配置 |
|------|------|------|
| ESP32-S3 | 主控 | CONFIG_IDF_TARGET="esp32s3" |
| WiFi | CSI 采集 | CONFIG_ESP_WIFI_CSI_ENABLED=y |
| PSRAM (8MB) | WASM arena、显示缓冲区 | CONFIG_SPIRAM=y |
| MR60BHA2/LD2410 | mmWave 传感器 | UART1 (GPIO 17/18) |
| SH8601 AMOLED | 显示屏 | QSPI (GPIO 4/5/6/7/11/12) |
| FT3168 | 触摸控制器 | I2C (GPIO 14/15) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| lwIP pbuf 耗尽 | stream_sender.c:95 | Guru meditation crash | ENOMEM 退避机制 |
| 环形缓冲区溢出 | edge_processing.c:56 | 帧丢失 | s_ring_drops 计数 |
| WASM 栈溢出 | wasm_runtime.c:496 | 运行时错误 | 8KB WASM 栈限制 |
| PSRAM 分配失败 | wasm_runtime.c:425 | 回退到内部堆 | 预分配 arena |

#### 6.1.2 并发风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| SPSC 数据竞争 | edge_processing.c:70 | 数据损坏 | `__sync_synchronize()` |
| WASM 模块竞争 | wasm_runtime.c:454 | 状态不一致 | FreeRTOS 互斥锁 |
| NVS 配置竞争 | nvs_config.c | 配置不一致 | 启动时只读 |

#### 6.1.3 安全风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| OTA 未授权更新 | ota_update.c:46 | 恶意固件 | PSK Bearer 认证 |
| WASM 未授权上传 | wasm_upload.c:112 | 恶意代码 | Ed25519/SHA-256-HMAC 签名 |
| 明文密码存储 | nvs_config.c:121 | 凭证泄露 | NVS 加密可选 |

### 6.2 边界条件

#### 6.2.1 配置边界

```c
// nvs_config.h 和验证逻辑
NVS_CFG_HOP_MAX = 6                    // 最大跳频信道数
EDGE_RING_SLOTS = 16                   // 环形缓冲区槽位
EDGE_MAX_IQ_BYTES = 1024               // 最大 I/Q 数据
EDGE_MAX_SUBCARRIERS = 128             // 最大子载波数
EDGE_MAX_PERSONS = 4                   // 最大检测人数
WASM_MAX_MODULES = 4                   // 最大 WASM 模块数
WASM_MAX_MODULE_SIZE = 128KB           // 最大 WASM 二进制
WASM_ARENA_SIZE = 160KB                // 每模块 PSRAM 分配
```

#### 6.2.2 运行时边界

```c
CSI_MIN_SEND_INTERVAL_US = 20000       // 最小发送间隔 (50Hz)
ENOMEM_COOLDOWN_MS = 100               // ENOMEM 退避时间
EDGE_FALL_COOLDOWN_MS = 5000           // 跌倒检测去抖
EDGE_FALL_CONSEC_MIN = 3               // 连续帧阈值
EDGE_BATCH_LIMIT = 4                   // DSP 任务批处理限制
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **CSI 压缩优化**
   - 当前：简单的 XOR+RLE delta 压缩
   - 建议：评估 LZ4 或自定义压缩算法，进一步减少带宽

2. **DSP 算法优化**
   - 当前：双二阶 IIR 滤波器 + 过零 BPM 估计
   - 建议：评估 FFT-based 方法提高频率分辨率

3. **内存使用优化**
   - 当前：固定 160KB PSRAM per WASM slot
   - 建议：动态分配，按需调整

#### 6.3.2 功能增强

1. **多目标跟踪**
   - 当前：简单的 Top-K 子载波分组
   - 建议：实现卡尔曼滤波或粒子滤波跟踪多目标轨迹

2. **自适应阈值**
   - 当前：固定校准期 + 3-sigma 阈值
   - 建议：在线学习，适应环境变化

3. **传感器融合**
   - 当前：简单的加权平均
   - 建议：实现扩展卡尔曼滤波 (EKF) 融合 CSI + mmWave

#### 6.3.3 可靠性增强

1. **断网重连**
   - 当前：WiFi 连接失败 10 次后停止
   - 建议：无限重连 + 指数退避

2. **数据持久化**
   - 当前：无本地缓存
   - 建议：SD 卡或 Flash 缓存，网络恢复后批量上传

3. **看门狗优化**
   - 当前：依赖 FreeRTOS 任务看门狗
   - 建议：添加独立的硬件看门狗

#### 6.3.4 安全增强

1. **固件签名**
   - 当前：OTA 使用 PSK 认证
   - 建议：添加固件二进制签名验证

2. **通信加密**
   - 当前：UDP 明文传输
   - 建议：DTLS 或应用层加密

3. **安全启动**
   - 当前：无
   - 建议：启用 ESP32-S3 Secure Boot + Flash Encryption

### 6.4 测试覆盖

#### 6.4.1 现有测试

| 测试 | 文件 | 覆盖 |
|------|------|------|
| CSI 序列化模糊测试 | fuzz_csi_serialize.c | ADR-018 帧格式 |
| 环形缓冲区模糊测试 | fuzz_edge_enqueue.c | SPSC ring buffer |
| NVS 配置模糊测试 | fuzz_nvs_config.c | 配置验证逻辑 |
| CSI 模拟器 | mock_csi.c | 10 种测试场景 |

#### 6.4.2 建议增加测试

1. **单元测试**：为每个 DSP 模块编写独立测试
2. **集成测试**：多节点协同测试
3. **压力测试**：长时间运行稳定性测试
4. **边界测试**：极端 RSSI、信道条件测试

---

## 7. 代码质量评估

### 7.1 优点

1. **架构清晰**：分层设计，Tier 0-3 渐进式复杂度
2. **文档完善**：ADR 编号追踪每个功能的设计决策
3. **防御性编程**：大量边界检查、错误处理
4. **可测试性**：Mock CSI 生成器支持 QEMU 测试
5. **可配置性**：Kconfig + NVS 双重配置机制

### 7.2 改进空间

1. **代码重复**：部分魔术数字分散在多个文件
2. **错误处理**：部分 ESP_ERROR_CHECK 可能导致硬崩溃
3. **日志级别**：部分关键路径日志过于频繁
4. **内存碎片**：WASM 动态分配可能导致碎片

---

## 8. 参考资料

- ADR-018: CSI Binary Frame Format
- ADR-029: Multi-frequency Channel Hopping
- ADR-039: Edge Intelligence Pipeline
- ADR-040: WASM Programmable Sensing
- ADR-045: AMOLED Display Support
- ADR-050: OTA Authentication
- ADR-061: Mock CSI Generator
- ADR-063: mmWave Sensor Integration
- ADR-066: Swarm Bridge
- ADR-069: Feature Vector Packet
- ADR-073: Multi-frequency Channel Hopping

---

*文档结束*
