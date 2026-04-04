# ESP32-S3 CSI Node Firmware 深度研究文档

**研究范围**: `/home/sansha/Github/RuView/firmware/esp32-csi-node/`  
**研究日期**: 2026-04-05  
**文档版本**: v1.0

---

## 1. 场景与职责

### 1.1 系统定位

ESP32-S3 CSI Node Firmware 是一个基于 WiFi Channel State Information (CSI) 的无线感知节点固件，运行在 ESP32-S3 双核微控制器上。该系统通过分析 WiFi 信号的信道状态信息，实现以下核心功能：

- **人体存在检测**: 通过信号变化检测房间内是否有人
- **生命体征监测**: 提取呼吸频率 (0.1-0.5 Hz) 和心率 (0.8-2.0 Hz)
- **跌倒检测**: 通过相位加速度检测跌倒事件
- **多目标追踪**: 支持最多 4 人同时监测
- **边缘计算**: 在设备端完成信号处理，减少网络传输

### 1.2 部署场景

| 场景 | 描述 |
|------|------|
| 智能家居 | 无感存在检测、健康监测 |
| 养老看护 | 跌倒检测、生命体征异常报警 |
| 安防监控 | 入侵检测、人员定位 |
| 医疗监护 | 呼吸/心率持续监测 |

### 1.3 硬件要求

- **主控**: ESP32-S3 (双核 240MHz, 支持 WiFi 802.11b/g/n)
- **可选传感器**: Seeed MR60BHA2 (60GHz mmWave) 或 HLK-LD2410 (24GHz)
- **可选显示**: LilyGO T-Display-S3 AMOLED (RM67162 QSPI)
- **存储**: 8MB Flash (支持 OTA 双分区)
- **内存**: 支持 PSRAM (用于 WASM 运行时)

---

## 2. 功能点目的

### 2.1 核心功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                        CSI Node Firmware                         │
├─────────────────────────────────────────────────────────────────┤
│  Tier 0: 原始数据采集    │  Tier 1: 基础处理    │  Tier 2: 智能分析 │
│  ─────────────────────   │  ─────────────────   │  ───────────────  │
│  • WiFi CSI 采集         │  • 相位解卷绕        │  • 生命体征提取   │
│  • 多频信道跳变          │  • 带通滤波          │  • 跌倒检测       │
│  • UDP 数据流发送        │  • 方差统计          │  • 多人追踪       │
│                          │  • Top-K 子载波选择  │  • 数据压缩       │
├─────────────────────────────────────────────────────────────────┤
│  Tier 3: WASM 可编程运行时 (ADR-040)                             │
│  ─────────────────────────────────────                          │
│  • 热加载 WASM 模块      • 自定义感知算法    • 安全签名验证       │
├─────────────────────────────────────────────────────────────────┤
│  扩展功能                                                        │
│  ─────────────────────────────────────                          │
│  • mmWave 传感器融合     • Swarm 集群协调    • OTA 固件更新       │
│  • AMOLED 显示界面       • 电源管理          • Mock 测试框架      │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 功能详细说明

#### 2.2.1 CSI 数据采集 (csi_collector)

**目的**: 从 ESP32 WiFi 驱动获取原始 CSI 数据

**关键特性**:
- 启用混杂模式 (Promiscuous Mode) 捕获所有帧的 CSI
- 支持多信道跳变 (ADR-029): 最多 6 个信道循环切换
- 可配置驻留时间 (dwell_ms)
- MAC 地址过滤 (ADR-060)
- 速率限制: 最小 20ms 发送间隔防止 lwIP ENOMEM

#### 2.2.2 边缘信号处理 (edge_processing)

**目的**: 双核架构下的实时信号处理

**架构设计**:
```
Core 0 (WiFi 任务)          Core 1 (DSP 任务)
─────────────────          ─────────────────
WiFi CSI 回调 ──→ SPSC 环形缓冲区 ──→ 信号处理流水线
                (无锁, 16 slots)      1. 相位提取
                                      2. 相位解卷绕
                                      3. Welford 方差统计
                                      4. Top-K 子载波选择
                                      5. Biquad IIR 带通滤波
                                      6. 零交叉 BPM 估计
                                      7. 存在/跌倒检测
                                      8. 多人生理参数追踪
```

#### 2.2.3 WASM 可编程运行时 (wasm_runtime)

**目的**: 支持热加载自定义感知算法

**Host API 命名空间 `csi`**:
| 函数 | 功能 | 所需 Capability |
|------|------|-----------------|
| `csi_get_phase(n)` | 获取第 n 个子载波相位 | RVF_CAP_READ_PHASE |
| `csi_get_amplitude(n)` | 获取第 n 个子载波幅度 | RVF_CAP_READ_AMPLITUDE |
| `csi_get_variance(n)` | 获取第 n 个子载波方差 | RVF_CAP_READ_VARIANCE |
| `csi_get_bpm_breathing()` | 获取呼吸频率 | RVF_CAP_READ_VITALS |
| `csi_get_bpm_heartrate()` | 获取心率 | RVF_CAP_READ_VITALS |
| `csi_get_presence()` | 获取存在状态 | RVF_CAP_READ_VITALS |
| `csi_emit_event(type, value)` | 发送事件 | RVF_CAP_EMIT_EVENTS |
| `csi_log(ptr, len)` | 日志输出 | RVF_CAP_LOG |

**模块生命周期**:
- `on_init()`: 模块加载时调用
- `on_frame(n_sc)`: 每帧 CSI 数据到达时调用 (~20Hz)
- `on_timer()`: 定时器回调 (默认 1s 间隔)

#### 2.2.4 mmWave 传感器融合 (mmwave_sensor)

**目的**: 通过 UART 接入 60GHz/24GHz 雷达，与 CSI 数据融合提高精度

**支持的传感器**:
| 型号 | 频段 | 功能 | 波特率 |
|------|------|------|--------|
| Seeed MR60BHA2 | 60GHz | 心率、呼吸、存在、距离 | 115200 |
| HLK-LD2410 | 24GHz | 存在、距离 | 256000 |

**融合策略** (Kalman-style):
- 心率: mmWave 80% + CSI 20%
- 呼吸: mmWave 80% + CSI 20%
- mmWave 不可用时，回退到纯 CSI

#### 2.2.5 Swarm 集群协调 (swarm_bridge)

**目的**: 多节点协同工作，向 Cognitum Seed 上报状态

**通信协议**:
- HTTP POST 到 Seed 的 `/api/v1/store/ingest`
- 心跳间隔: 默认 30s
- Happiness 向量推送: 默认 5s (仅当检测到存在时)
- 向量维度: 8 维浮点数组

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 ADR-018 CSI 帧格式

```c
// 20 字节头部 + I/Q 数据
// [0..3]   Magic: 0xC5110001 (LE)
// [4]      Node ID
// [5]      Number of antennas
// [6..7]   Number of subcarriers (LE u16)
// [8..11]  Frequency MHz (LE u32)
// [12..15] Sequence number (LE u32)
// [16]     RSSI (i8)
// [17]     Noise floor (i8)
// [18..19] Reserved
// [20..]   I/Q data (raw bytes from ESP-IDF)
```

#### 3.1.2 生命体征数据包 (32 字节)

```c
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

#### 3.1.3 融合生命体征数据包 (48 字节)

```c
typedef struct __attribute__((packed)) {
    // 前 32 字节与 edge_vitals_pkt_t 兼容
    uint32_t magic;          // 0xC5110004
    // ... (32 bytes shared layout)
    // mmWave 扩展 (16 bytes)
    float    mmwave_hr_bpm;
    float    mmwave_br_bpm;
    float    mmwave_distance;
    uint8_t  mmwave_targets;
    uint8_t  mmwave_confidence;
    uint16_t reserved3;
    uint32_t reserved4;
} edge_fused_vitals_pkt_t;  // 48 bytes
```

#### 3.1.4 SPSC 环形缓冲区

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

#### 3.1.5 NVS 运行时配置

```c
typedef struct {
    char     wifi_ssid[33];
    char     wifi_password[65];
    char     target_ip[16];
    uint16_t target_port;
    uint8_t  node_id;
    
    // ADR-029: 信道跳变
    uint8_t  channel_hop_count;
    uint8_t  channel_list[6];
    uint32_t dwell_ms;
    
    // ADR-039: 边缘智能
    uint8_t  edge_tier;        // 0=raw, 1=basic, 2=full
    float    presence_thresh;
    float    fall_thresh;
    uint16_t vital_window;
    uint16_t vital_interval_ms;
    uint8_t  top_k_count;
    uint8_t  power_duty;
    
    // ADR-040: WASM 配置
    uint8_t  wasm_max_modules;
    uint8_t  wasm_verify;
    uint8_t  wasm_pubkey[32];
    uint8_t  wasm_pubkey_valid;
    
    // ADR-060: 信道覆盖和 MAC 过滤
    uint8_t  csi_channel;
    uint8_t  filter_mac[6];
    uint8_t  filter_mac_set;
    
    // ADR-066: Swarm 桥接
    char     seed_url[64];
    char     seed_token[64];
    char     zone_name[16];
    uint16_t swarm_heartbeat_sec;
    uint16_t swarm_ingest_sec;
} nvs_config_t;
```

### 3.2 关键流程

#### 3.2.1 系统启动流程

```
app_main()
├── nvs_flash_init()
├── nvs_config_load(&g_nvs_config)          // 从 NVS 加载配置
├── wifi_init_sta()                          // 初始化 WiFi STA
│   └── 连接配置的 SSID
├── stream_sender_init_with()                // 初始化 UDP 发送器
├── csi_collector_init()                     // 启动 CSI 采集
│   ├── 启用混杂模式
│   ├── 配置 CSI 回调
│   └── 启动信道跳变定时器 (如配置)
├── edge_processing_init()                   // 初始化边缘处理
│   ├── 配置 Biquad 滤波器
│   └── 创建 DSP 任务 (Core 1, 优先级 5)
├── ota_update_init_ex()                     // 启动 OTA HTTP 服务器 (端口 8032)
├── wasm_runtime_init()                      // 初始化 WASM 运行时
│   ├── 分配 PSRAM arena (160KB/模块)
│   └── 创建 WASM3 环境
├── wasm_upload_register()                   // 注册 WASM HTTP 端点
├── mmwave_sensor_init()                     // 探测 mmWave 传感器
│   ├── 探测 MR60BHA2 @ 115200
│   └── 探测 LD2410 @ 256000
├── swarm_bridge_init()                      // 初始化 Swarm 桥接 (如配置)
├── power_mgmt_init()                        // 初始化电源管理
└── display_task_start()                     // 启动显示任务 (如配置)
```

#### 3.2.2 CSI 数据处理流水线

```
WiFi CSI 回调 (Core 0)
├── wifi_csi_callback()
│   ├── MAC 地址过滤 (如启用)
│   ├── csi_serialize_frame()              // 序列化为 ADR-018 格式
│   ├── stream_sender_send()               // UDP 发送 (速率限制 50Hz)
│   └── edge_enqueue_csi()                 // 推入 SPSC 环形缓冲区
│
DSP 任务 (Core 1, edge_task)
├── ring_pop()
├── process_frame()
│   ├── 相位提取 (atan2(Q, I))
│   ├── 相位解卷绕 (unwrap_phase)
│   ├── Welford 方差更新
│   ├── update_top_k()                     // 选择高方差子载波
│   ├── biquad_process()                   // 呼吸/心率带通滤波
│   ├── estimate_bpm_zero_crossing()       // BPM 估计
│   ├── 运动能量计算
│   ├── 存在检测 (自适应阈值)
│   ├── 跌倒检测 (相位加速度 + 防抖)
│   ├── update_multi_person_vitals()       // 多人生理参数
│   ├── send_compressed_frame()            // 增量压缩发送
│   ├── send_vitals_packet()               // 发送生命体征包
│   ├── send_feature_vector()              // 发送特征向量
│   └── wasm_runtime_on_frame()            // 调用 WASM 模块
└── vTaskDelay()                           // 任务调度
```

#### 3.2.3 Biquad IIR 滤波器设计

```c
// 2 阶 Butterworth 带通滤波器
// 采样率: 20Hz (典型 CSI 回调频率)
// 呼吸带通: 0.1-0.5 Hz (6-30 次/分钟)
// 心率带通: 0.8-2.0 Hz (48-120 次/分钟)

static void biquad_bandpass_design(edge_biquad_t *bq, float fs,
                                   float f_lo, float f_hi) {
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

#### 3.2.4 跌倒检测算法

```c
// 基于相位加速度的跌倒检测
// 防抖策略: 连续 3 帧超过阈值 + 5 秒冷却期

if (s_history_len >= 3) {
    float velocity = s_phase_history[i0] - s_phase_history[i1];
    float accel = fabsf(velocity - s_prev_phase_velocity);
    s_prev_phase_velocity = velocity;
    
    if (accel > s_cfg.fall_thresh) {
        s_fall_consec_count++;
    } else {
        s_fall_consec_count = 0;
    }
    
    int64_t now_us = esp_timer_get_time();
    int64_t cooldown_us = (int64_t)EDGE_FALL_COOLDOWN_MS * 1000;
    
    if (s_fall_consec_count >= EDGE_FALL_CONSEC_MIN
        && (now_us - s_fall_last_alert_us) >= cooldown_us) {
        s_fall_detected = true;
        s_fall_last_alert_us = now_us;
        ESP_LOGW(TAG, "Fall detected!");
    }
}
```

#### 3.2.5 Delta 压缩算法

```c
// XOR + RLE 增量压缩
// 仅当压缩后体积小于原始数据时发送

static uint16_t delta_compress(const uint8_t *curr, uint16_t len,
                               uint8_t *out, uint16_t out_max) {
    // 1. XOR 与上一帧的差异
    uint8_t xor_buf[EDGE_MAX_IQ_BYTES];
    for (uint16_t i = 0; i < len; i++) {
        xor_buf[i] = curr[i] ^ s_prev_iq[i];
    }
    
    // 2. RLE 编码: [value, count] 对
    uint16_t out_idx = 0;
    uint16_t i = 0;
    while (i < len) {
        uint8_t val = xor_buf[i];
        uint16_t run = 1;
        while (i + run < len && xor_buf[i + run] == val && run < 255) {
            run++;
        }
        out[out_idx++] = val;
        out[out_idx++] = (uint8_t)run;
        i += run;
    }
    
    // 3. 仅当压缩有效时返回
    return (out_idx < len) ? out_idx : 0;
}
```

### 3.3 通信协议

#### 3.3.1 UDP 数据流

| 数据包类型 | Magic | 大小 | 发送频率 |
|-----------|-------|------|---------|
| CSI 原始帧 | 0xC5110001 | 20 + N bytes | 最大 50Hz (速率限制) |
| 生命体征 | 0xC5110002 | 32 bytes | 可配置 (默认 1Hz) |
| 特征向量 | 0xC5110003 | 48 bytes | 1Hz |
| 融合生命体征 | 0xC5110004 | 48 bytes | 1Hz (mmWave 融合时) |
| 压缩帧 | 0xC5110005 | 10 + compressed | 可变 |
| WASM 输出 | 0xC5110004 | 8 + N*5 bytes | 事件驱动 |

#### 3.3.2 HTTP API (端口 8032)

**OTA 端点**:
- `GET /ota/status` - 固件版本和分区信息
- `POST /ota` - 上传固件二进制 (需 Bearer Token)

**WASM 管理端点**:
- `POST /wasm/upload` - 上传 RVF 或原始 WASM
- `GET /wasm/list` - 列出已加载模块
- `POST /wasm/start/:id` - 启动模块
- `POST /wasm/stop/:id` - 停止模块
- `DELETE /wasm/:id` - 卸载模块

### 3.4 RVF 容器格式

**RuVector Format (RVF)** - WASM 模块的安全容器:

```
[Header: 32 bytes]
  - magic: "RVF\x01" (0x01465652)
  - format_version: 1
  - flags: HAS_SIGNATURE, HAS_TEST_VECTORS
  - manifest_len: 96
  - wasm_len: N
  - signature_len: 0 or 64
  - test_vectors_len: M
  - total_len: sum of all sections

[Manifest: 96 bytes]
  - module_name[32]: 模块名称
  - required_host_api: 1
  - capabilities: RVF_CAP_* 位掩码
  - max_frame_us: 每帧预算
  - max_events_per_sec: 事件速率限制
  - memory_limit_kb: 内存限制
  - build_hash[32]: WASM 的 SHA-256

[WASM payload: N bytes]

[Ed25519 signature: 64 bytes] (可选)
  - 实际使用 SHA-256-HMAC 作为简化

[Test vectors: M bytes] (可选)
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件组织结构

```
firmware/esp32-csi-node/
├── main/                          # 主应用程序代码
│   ├── main.c                     # 入口点, 系统初始化
│   ├── csi_collector.c/h          # CSI 采集和序列化
│   ├── stream_sender.c/h          # UDP 流发送器
│   ├── edge_processing.c/h        # 边缘信号处理 (核心)
│   ├── nvs_config.c/h             # NVS 配置管理
│   ├── ota_update.c/h             # OTA HTTP 服务器
│   ├── wasm_runtime.c/h           # WASM3 运行时
│   ├── wasm_upload.c/h            # WASM HTTP 端点
│   ├── rvf_parser.c/h             # RVF 容器解析
│   ├── mmwave_sensor.c/h          # mmWave UART 驱动
│   ├── swarm_bridge.c/h           # Swarm 集群协调
│   ├── power_mgmt.c/h             # 电源管理
│   ├── mock_csi.c/h               # Mock CSI 生成器 (测试)
│   ├── display_hal.c/h            # AMOLED 显示 HAL
│   ├── display_task.c/h           # 显示任务
│   ├── display_ui.c/h             # LVGL UI
│   └── CMakeLists.txt             # 组件构建配置
├── test/                          # 模糊测试
│   ├── fuzz_csi_serialize.c       # CSI 序列化模糊测试
│   ├── fuzz_edge_enqueue.c        # 环形缓冲区模糊测试
│   ├── fuzz_nvs_config.c          # NVS 配置模糊测试
│   ├── stubs/                     # ESP-IDF 桩函数
│   └── Makefile                   # 测试构建
├── sdkconfig.defaults             # 默认 SDK 配置
├── provision.py                   # NVS 配置烧录脚本
└── partitions_display.csv         # 分区表
```

### 4.2 核心代码路径

#### 4.2.1 CSI 采集路径

```
WiFi 驱动层
    ↓ (esp_wifi_set_csi_rx_cb)
csi_collector.c:wifi_csi_callback()
    ├── MAC 过滤检查 (g_nvs_config.filter_mac)
    ├── csi_serialize_frame() → ADR-018 格式
    ├── stream_sender_send() → UDP 发送
    └── edge_enqueue_csi() → SPSC 环形缓冲区
```

**关键代码位置**:
- `csi_collector.c:155-203` - WiFi CSI 回调
- `csi_collector.c:87-150` - 帧序列化
- `csi_collector.c:279-380` - 信道跳变

#### 4.2.2 信号处理路径

```
edge_processing.c:edge_task() [Core 1]
    ↓
ring_pop() → 从 SPSC 缓冲区取帧
    ↓
process_frame()
    ├── extract_phase() - 相位提取 (atan2)
    ├── unwrap_phase() - 相位解卷绕
    ├── welford_update() - 方差统计
    ├── update_top_k() - 选择高方差子载波
    ├── biquad_process() - IIR 滤波
    ├── estimate_bpm_zero_crossing() - BPM 估计
    ├── calibration_update() - 自适应校准
    ├── send_vitals_packet() - 发送生命体征
    └── wasm_runtime_on_frame() - WASM 回调
```

**关键代码位置**:
- `edge_processing.c:899-934` - DSP 任务主循环
- `edge_processing.c:708-893` - 帧处理流水线
- `edge_processing.c:100-127` - Biquad 滤波器
- `edge_processing.c:187-214` - 零交叉 BPM 估计

#### 4.2.3 WASM 运行时路径

```
wasm_runtime.c:wasm_runtime_on_frame()
    ↓
遍历所有模块槽位
    ↓
m3_CallV(slot->fn_on_frame, n_sc)  // 调用 WASM on_frame
    ↓
Host API 回调 (如 csi_get_phase)
    ↓
send_wasm_output() - 发送事件输出
```

**关键代码位置**:
- `wasm_runtime.c:646-724` - on_frame 分发
- `wasm_runtime.c:111-288` - Host API 实现
- `wasm_runtime.c:345-400` - 事件输出 (含死区过滤)

#### 4.2.4 mmWave 融合路径

```
mmwave_sensor.c:mmwave_uart_task()
    ↓
UART 字节流解析
    ├── MR60BHA2 协议解析 (mr60_feed_byte)
    └── LD2410 协议解析 (ld2410_feed_byte)
        ↓
更新 s_state (心率、呼吸、距离、存在)
    ↓
edge_processing.c:send_vitals_packet()
    ├── mmwave_sensor_get_state() - 获取 mmWave 状态
    └── 融合计算 → edge_fused_vitals_pkt_t
```

**关键代码位置**:
- `mmwave_sensor.c:427-454` - UART 任务
- `mmwave_sensor.c:156-216` - MR60BHA2 解析器
- `mmwave_sensor.c:274-308` - LD2410 解析器
- `edge_processing.c:554-638` - 融合发送逻辑

### 4.3 配置加载路径

```
main.c:app_main()
    ↓
nvs_config_load(&g_nvs_config)
    ├── 设置 Kconfig 默认值
    ├── nvs_open("csi_cfg", NVS_READONLY)
    └── 覆盖 NVS 中的值
        ├── ssid, password
        ├── target_ip, target_port
        ├── channel_hop_count, chan_list
        ├── edge_tier, pres_thresh, fall_thresh
        ├── wasm_max_modules, wasm_pubkey
        ├── csi_channel, filter_mac
        └── seed_url, seed_token, zone_name
```

**关键代码位置**:
- `nvs_config.c:19-333` - 配置加载完整实现

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 ESP-IDF 组件

| 组件 | 用途 | 关键 API |
|------|------|---------|
| esp_wifi | WiFi 连接和 CSI | `esp_wifi_set_csi_rx_cb`, `esp_wifi_set_csi` |
| nvs_flash | 非易失存储 | `nvs_open`, `nvs_get_*` |
| esp_timer | 高精度定时器 | `esp_timer_get_time`, `esp_timer_create` |
| esp_http_server | OTA HTTP 服务 | `httpd_start`, `httpd_register_uri_handler` |
| esp_ota_ops | OTA 固件更新 | `esp_ota_begin`, `esp_ota_write` |
| esp_pm | 电源管理 | `esp_pm_configure` |
| driver/uart | mmWave UART | `uart_driver_install`, `uart_read_bytes` |
| esp_lcd | AMOLED 显示 | `esp_lcd_new_panel_io_spi` |

#### 5.1.2 第三方库

| 库 | 版本 | 用途 | 位置 |
|---|------|------|------|
| WASM3 | - | WASM 运行时 | `components/wasm3/` |
| LVGL | - | 图形界面 | 通过 ESP-IDF 组件 |
| mbedtls | ESP-IDF 内置 | SHA-256, Ed25519 | 内置 |

### 5.2 外部交互

#### 5.2.1 网络交互

```
┌─────────────┐      UDP      ┌─────────────────┐
│  CSI Node   │ ─────────────→│  Aggregator     │
│  (ESP32-S3) │  ADR-018      │  (端口 5005)    │
│             │  Vitals       │                 │
│             │  Features     │                 │
└─────────────┘               └─────────────────┘
       │
       │ HTTP (端口 8032)
       ↓
┌─────────────┐
│  OTA 客户端  │
│  (固件升级)  │
└─────────────┘
       │
       │ HTTP
       ↓
┌─────────────┐
│  Cognitum   │
│  Seed       │
│ (Swarm 协调)│
└─────────────┘
```

#### 5.2.2 硬件交互

```
┌─────────────┐      QSPI      ┌─────────────┐
│  ESP32-S3   │ ←────────────→ │ RM67162     │
│             │   536x240      │ AMOLED      │
│             │                │             │
│             │      I2C       ├─────────────┤
│             │ ←────────────→ │ CST816S     │
│             │                │ Touch       │
└─────────────┘                └─────────────┘
       │
       │ UART1
       ↓
┌─────────────┐
│ MR60BHA2    │
│ (60GHz)     │
│ 或          │
│ LD2410      │
│ (24GHz)     │
└─────────────┘
```

### 5.3 配置接口

#### 5.3.1 NVS 配置键

| 键 | 类型 | 描述 |
|---|------|------|
| `ssid` | string | WiFi SSID |
| `password` | string | WiFi 密码 |
| `target_ip` | string | 聚合器 IP |
| `target_port` | u16 | 聚合器端口 |
| `node_id` | u8 | 节点 ID |
| `hop_count` | u8 | 跳频信道数 |
| `chan_list` | blob | 信道列表 |
| `dwell_ms` | u32 | 驻留时间 |
| `edge_tier` | u8 | 边缘处理层级 |
| `pres_thresh` | u16 | 存在阈值 (x1000) |
| `fall_thresh` | u16 | 跌倒阈值 (x1000) |
| `wasm_pubkey` | blob | WASM 签名公钥 |
| `filter_mac` | blob | MAC 过滤器 |
| `seed_url` | string | Swarm Seed URL |
| `seed_token` | string | Swarm 认证令牌 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| lwIP ENOMEM | 高速 CSI 回调导致 pbuf 耗尽 | 速率限制 (20ms 间隔), ENOMEM 退避机制 |
| 环形缓冲区溢出 | 帧率过高导致丢帧 | 16-slot SPSC 缓冲区, 丢帧计数 |
| 栈溢出 | DSP 任务栈不足 | 8KB 栈, 静态 scratch 缓冲区 |
| PSRAM 碎片 | WASM 模块动态分配 | 预分配 160KB 固定 arena |

#### 6.1.2 实时性风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| 任务看门狗 | Core 1 饿死 | EDGE_BATCH_LIMIT (4帧/批次), 20ms 后批延迟 |
| WASM 超时 | 模块执行过长 | 帧预算 (默认 10ms), 连续 10 次超时停止模块 |
| 信道跳变失败 | esp_wifi_set_channel 失败 | 错误日志, 继续下一信道 |

#### 6.1.3 安全风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| OTA 未授权 | 固件被恶意更新 | PSK 认证 (Bearer Token), 常量时间比较 |
| WASM 恶意代码 | 上传未经验证的模块 | Ed25519 签名验证, capability 沙箱 |
| NVS 敏感信息 | WiFi 密码明文存储 | 可选 NVS 加密 (需 eFuse) |

### 6.2 边界条件

#### 6.2.1 数据边界

| 参数 | 最小值 | 最大值 | 说明 |
|------|--------|--------|------|
| I/Q 数据长度 | 0 | 1024 bytes | EDGE_MAX_IQ_BYTES |
| 子载波数 | 0 | 128 | EDGE_MAX_SUBCARRIERS |
| 环形缓冲区槽位 | - | 16 | EDGE_RING_SLOTS |
| 同时监测人数 | 0 | 4 | EDGE_MAX_PERSONS |
| WASM 模块数 | 0 | 4 | WASM_MAX_MODULES |
| WASM 模块大小 | - | 128KB | WASM_MAX_MODULE_SIZE |

#### 6.2.2 频率边界

| 参数 | 典型值 | 范围 |
|------|--------|------|
| CSI 采样率 | 20Hz | 受 WiFi 流量影响 |
| 生命体征发送 | 1Hz | 100-10000ms 可配置 |
| 信道跳变频 | 0.2-2Hz | 取决于 dwell_ms |
| 呼吸频率检测 | - | 6-40 BPM |
| 心率检测 | - | 40-180 BPM |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **FFT 加速 BPM 估计**
   - 当前: 零交叉算法 O(n)
   - 建议: 添加 FFT 选项提高频率分辨率
   - 影响文件: `edge_processing.c:187-214`

2. **自适应滤波器**
   - 当前: 固定 Butterworth 系数
   - 建议: 根据信噪比自适应调整带宽
   - 影响文件: `edge_processing.c:100-127`

3. **批量 UDP 发送**
   - 当前: 每帧单独发送
   - 建议: 小批量聚合减少 lwIP 开销
   - 影响文件: `stream_sender.c:66-107`

#### 6.3.2 功能扩展

1. **机器学习推理**
   - 建议: 集成 TensorFlow Lite Micro 进行姿态识别
   - 位置: 新增 `ml_inference.c`

2. **蓝牙配网**
   - 建议: 支持 BLE GATT 配置 WiFi 凭证
   - 优势: 无需串口烧录 NVS

3. **本地数据缓存**
   - 建议: SPIFFS 分区存储断网期间数据
   - 恢复后批量上传

#### 6.3.3 安全加固

1. **完整 Ed25519 验证**
   - 当前: SHA-256-HMAC 简化方案
   - 建议: 启用 `CONFIG_MBEDTLS_EDDSA_C`
   - 影响文件: `rvf_parser.c:171-239`

2. **固件签名验证**
   - 当前: OTA 使用 PSK 认证
   - 建议: 添加固件镜像 Ed25519 签名验证
   - 影响文件: `ota_update.c`

3. **安全启动 (Secure Boot)**
   - 建议: 启用 ESP32-S3 安全启动和 Flash 加密
   - 配置: `sdkconfig.defaults`

#### 6.3.4 可维护性

1. **单元测试覆盖**
   - 当前: 3 个模糊测试目标
   - 建议: 添加更多单元测试, 特别是 DSP 算法
   - 位置: `test/` 目录

2. **性能剖析**
   - 建议: 添加 `esp_timer` 性能计数器
   - 追踪: 各处理阶段耗时分布

3. **日志分级**
   - 建议: 添加运行时日志级别调整
   - 接口: HTTP 端点或 NVS 配置

---

## 7. 附录

### 7.1 ADR 引用索引

| ADR | 描述 | 相关文件 |
|-----|------|---------|
| ADR-018 | CSI 二进制帧格式 | `csi_collector.c` |
| ADR-029 | 多频信道跳变 | `csi_collector.c` |
| ADR-039 | 边缘智能流水线 | `edge_processing.c` |
| ADR-040 | WASM 可编程运行时 | `wasm_runtime.c`, `wasm_upload.c` |
| ADR-045 | AMOLED 显示支持 | `display_*.c` |
| ADR-050 | OTA 安全认证 | `ota_update.c` |
| ADR-060 | MAC 过滤和信道覆盖 | `csi_collector.c`, `nvs_config.c` |
| ADR-061 | Mock CSI 生成器 | `mock_csi.c` |
| ADR-063 | mmWave 传感器融合 | `mmwave_sensor.c` |
| ADR-066 | Swarm 集群协调 | `swarm_bridge.c` |
| ADR-069 | 特征向量包 | `edge_processing.c` |
| ADR-073 | 多频信道跳变配置 | `nvs_config.c` |

### 7.2 关键宏定义速查

```c
// CSI 帧
#define CSI_MAGIC               0xC5110001
#define CSI_HEADER_SIZE         20
#define CSI_MAX_FRAME_SIZE      (CSI_HEADER_SIZE + 4 * 256 * 2)
#define CSI_HOP_CHANNELS_MAX    6

// 边缘处理
#define EDGE_RING_SLOTS         16
#define EDGE_MAX_IQ_BYTES       1024
#define EDGE_PHASE_HISTORY_LEN  256
#define EDGE_TOP_K              8
#define EDGE_MAX_SUBCARRIERS    128
#define EDGE_MAX_PERSONS        4
#define EDGE_CALIB_FRAMES       1200
#define EDGE_FALL_COOLDOWN_MS   5000
#define EDGE_VITALS_MAGIC       0xC5110002
#define EDGE_FEATURE_MAGIC      0xC5110003
#define EDGE_FUSED_MAGIC        0xC5110004
#define EDGE_COMPRESSED_MAGIC   0xC5110005

// WASM
#define WASM_MAX_MODULES        4
#define WASM_MAX_MODULE_SIZE    (128 * 1024)
#define WASM_STACK_SIZE         (8 * 1024)
#define WASM_ARENA_SIZE         (160 * 1024)
#define WASM_FRAME_BUDGET_US    10000

// RVF
#define RVF_MAGIC               0x01465652
#define RVF_HEADER_SIZE         32
#define RVF_MANIFEST_SIZE       96
#define RVF_SIGNATURE_LEN       64
```

### 7.3 调试命令

```bash
# 监控 CSI 节点日志
idf.py -p /dev/ttyUSB0 monitor

# 烧录 NVS 配置
python provision.py --port /dev/ttyUSB0 \
    --ssid "MyWiFi" --password "secret" \
    --target-ip 192.168.1.20 --node-id 1

# 触发 OTA 更新
curl -X POST http://192.168.1.100:8032/ota \
    -H "Authorization: Bearer <psk>" \
    --data-binary @firmware.bin

# 上传 WASM 模块
curl -X POST http://192.168.1.100:8032/wasm/upload \
    --data-binary @module.rvf

# 列出 WASM 模块
curl http://192.168.1.100:8032/wasm/list
```

---

*文档结束*
