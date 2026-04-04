# ESP32-CSI-Node Firmware 深度研究文档

## 研究范围

本研究覆盖 `firmware/esp32-csi-node/main` 目录下的完整源代码、配置与测试体系，包括：
- 核心固件模块（35个文件）
- 构建配置（CMakeLists.txt, Kconfig.projbuild, idf_component.yml）
- LVGL显示配置（lv_conf.h）
- 测试框架（fuzz测试与stubs）

---

## 一、场景与职责

### 1.1 系统定位

ESP32-CSI-Node 是一个基于 ESP32-S3 的 WiFi CSI（Channel State Information）感知节点固件，用于：
- **无线感知**：通过 WiFi CSI 信号变化检测人体存在、动作、生命体征
- **边缘计算**：在设备端执行信号处理，提取呼吸率、心率、跌倒检测等
- **多模态融合**：支持 mmWave 雷达（60GHz/24GHz）与 CSI 数据融合
- **可编程感知**：支持 WASM 运行时加载自定义感知算法

### 1.2 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│ Tier 3: WASM 可编程感知 (wasm_runtime.c, wasm_upload.c)      │
│  - 热加载 WASM 模块，自定义感知逻辑                           │
├─────────────────────────────────────────────────────────────┤
│ Tier 2: 边缘智能处理 (edge_processing.c)                     │
│  - 相位提取、滤波、生命体征检测、跌倒检测                      │
├─────────────────────────────────────────────────────────────┤
│ Tier 1: CSI 数据采集 (csi_collector.c, mock_csi.c)           │
│  - WiFi CSI 回调、信道跳变、NDP 帧注入                        │
├─────────────────────────────────────────────────────────────┤
│ 硬件抽象层 (display_hal.c, mmwave_sensor.c)                 │
│  - AMOLED 显示、mmWave 传感器 UART 驱动                       │
├─────────────────────────────────────────────────────────────┤
│ 网络与配置 (stream_sender.c, nvs_config.c, swarm_bridge.c)  │
│  - UDP 流传输、NVS 持久化配置、Swarm 协调                    │
├─────────────────────────────────────────────────────────────┤
│ 系统服务 (ota_update.c, power_mgmt.c)                       │
│  - OTA 更新、电源管理                                        │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责矩阵

| 模块 | 核心职责 | 运行核心 | 优先级 |
|------|----------|----------|--------|
| `main.c` | 系统初始化、模块编排 | Core 0 | - |
| `csi_collector.c` | CSI 数据采集与序列化 | Core 0 (WiFi ISR) | 高 |
| `edge_processing.c` | DSP 流水线、生命体征提取 | Core 1 | 中 |
| `stream_sender.c` | UDP 数据发送 | Core 0 | 中 |
| `wasm_runtime.c` | WASM3 解释器、模块生命周期 | Core 1 | 低 |
| `mmwave_sensor.c` | mmWave 传感器 UART 解析 | Core 0 | 中 |
| `swarm_bridge.c` | Seed 协调器通信 | Core 0 | 低 |
| `display_task.c` | LVGL 渲染循环 | Core 0 | 低 |

---

## 二、功能点目的

### 2.1 CSI 数据采集 (`csi_collector.c/h`)

**目的**：从 ESP32 WiFi 驱动获取原始 CSI 数据并序列化为 ADR-018 二进制格式

**关键功能**：
- **ADR-018 帧格式**：Magic (0xC5110001) + Node ID + 天线数 + 子载波数 + 频率 + 序列号 + RSSI + 噪声底 + I/Q 数据
- **混杂模式监听**：启用 WiFi promiscuous mode 捕获所有帧的 CSI
- **MAC 地址过滤**：支持按源 MAC 过滤 CSI 帧 (ADR-060)
- **信道跳变**：支持多信道扫描 (ADR-029)，最多 6 个信道，驻留时间可配置
- **NDP 帧注入**：支持发送 Null Data Packet 触发 CSI 测量 (待完善)
- **速率限制**：最小发送间隔 20ms，防止 lwIP pbuf 耗尽

### 2.2 边缘处理流水线 (`edge_processing.c/h`)

**目的**：在设备端执行实时信号处理，提取高级感知特征

**处理流程**：
1. **SPSC 无锁环形缓冲区**：16 槽位，Core 0 生产，Core 1 消费
2. **相位提取**：从 I/Q 数据计算 atan2(Q, I)
3. **相位解卷绕**：消除 2π 跳变，保持相位连续性
4. **Welford 方差统计**：每子载波运行均值和方差
5. **Top-K 子载波选择**：按方差排序选择最佳 K 个子载波
6. **双二阶 IIR 滤波**：带通滤波分离呼吸 (0.1-0.5 Hz) 和心率 (0.8-2.0 Hz)
7. **零交叉 BPM 估计**：从滤波后信号计算呼吸率和心率
8. **运动能量计算**：相位方差作为运动强度指标
9. **存在检测**：自适应阈值或固定阈值
10. **跌倒检测**：相位加速度检测 + 去抖动 (3 帧连续 + 5s 冷却)
11. **多人检测**：子载波分组聚类，最多 4 人
12. **Delta 压缩**：XOR + RLE 压缩 I/Q 数据

**输出数据包**：
- **Vitals 包 (32 字节)**：Magic 0xC5110002，含呼吸率、心率、存在标志、跌倒标志、运动能量
- **Feature 向量 (48 字节)**：Magic 0xC5110003，8 维归一化特征
- **Fused 包 (48 字节)**：Magic 0xC5110004，CSI + mmWave 融合数据

### 2.3 UDP 流传输 (`stream_sender.c/h`)

**目的**：将序列化后的 CSI 帧和生命体征数据发送到聚合器

**关键机制**：
- **ENOMEM 退避**：当 sendto 返回 ENOMEM 时，进入 100ms 冷却期
- **退避统计**：记录被抑制的发送次数，每 50 次记录一次警告
- **双初始化接口**：支持编译时配置或运行时 NVS 配置

### 2.4 WASM 运行时 (`wasm_runtime.c/h`)

**目的**：支持热加载自定义感知算法模块

**架构**：
- **WASM3 解释器**：轻量级 WebAssembly 解释器
- **最多 4 个并发模块**：每个模块独立 PSRAM 区域 (160KB)
- **生命周期管理**：EMPTY → LOADED → RUNNING → STOPPED → ERROR
- **Host API**：向 WASM 模块暴露 CSI 数据访问接口
  - `csi_get_phase(subcarrier)` - 获取指定子载波相位
  - `csi_get_amplitude(subcarrier)` - 获取幅度
  - `csi_get_variance(subcarrier)` - 获取方差
  - `csi_get_bpm_breathing/heartrate()` - 获取生命体征
  - `csi_get_presence/motion_energy/n_persons()` - 获取检测状态
  - `csi_emit_event(type, value)` - 发送自定义事件
  - `csi_log(ptr, len)` - 日志输出
  - `csi_get_phase_history(buf, max_len)` - 获取相位历史
- **帧预算控制**：默认 10ms/帧，超预算 10 次自动停止模块
- **死区过滤**：值变化 < 5% 时不发送事件，减少带宽

### 2.5 RVF 解析器 (`rvf_parser.c/h`)

**目的**：解析 RuVector Format (RVF) 容器，用于签名验证的 WASM 模块分发

**RVF 格式**：
```
[Header: 32 bytes] [Manifest: 96 bytes] [WASM payload: N bytes]
[Ed25519 signature: 0/64 bytes] [Test vectors: M bytes]
```

**安全特性**：
- Magic 验证：0x01465652 ("RVF\x01")
- 构建哈希：WASM  payload 的 SHA-256
- 签名验证：SHA-256-HMAC (pubkey || signed_region)
- 能力位掩码：细粒度控制 WASM 模块可访问的 API

### 2.6 WASM 上传 (`wasm_upload.c/h`)

**目的**：HTTP 端点管理 WASM 模块生命周期

**端点**：
- `POST /wasm/upload` - 上传 RVF 或原始 WASM
- `GET /wasm/list` - 列出所有模块状态
- `POST /wasm/start/:id` - 启动模块
- `POST /wasm/stop/:id` - 停止模块
- `DELETE /wasm/:id` - 卸载模块

**安全控制**：
- 签名验证可配置 (CONFIG_WASM_SKIP_SIGNATURE)
- 公钥从 NVS 加载 (provision.py --wasm-pubkey)

### 2.7 mmWave 传感器 (`mmwave_sensor.c/h`)

**目的**：支持 60GHz (MR60BHA2) 和 24GHz (LD2410) mmWave 雷达

**自动检测**：
- 探测 UART1 上的已知帧头
- MR60BHA2：115200 baud，SOF=0x01
- LD2410：256000 baud，Header=0xF4F3F2F1

**数据融合**：
- 心率：mmWave 80% + CSI 20% 加权平均
- 呼吸率：mmWave 80% + CSI 20% 加权平均
- 存在检测：mmWave 优先，CSI 备用

### 2.8 Swarm 桥接 (`swarm_bridge.c/h`)

**目的**：与 Cognitum Seed 协调器通信，实现多节点协同

**协议**：
- 注册：节点启动时发送注册向量
- 心跳：每 30 秒发送状态向量
- 数据摄入：每 5 秒发送幸福感向量（仅在检测到存在时）
- 向量格式：8 维浮点数组

### 2.9 显示子系统 (`display_hal.c`, `display_task.c`, `display_ui.c`)

**目的**：AMOLED 显示屏实时展示感知状态

**硬件**：
- SH8601 368x448 QSPI AMOLED
- FT3168 电容触摸
- TCA9554 I/O 扩展器控制电源/复位

**UI 视图**：
1. **Dashboard**：CSI 幅值图表、人员数、RSSI、运动能量
2. **Vitals**：呼吸/心率图表、BPM 读数
3. **Presence**：4x4  occupancy 网格可视化
4. **System**：CPU、堆内存、PSRAM、WiFi RSSI、运行时间、FPS

### 2.10 Mock CSI (`mock_csi.c/h`)

**目的**：QEMU 测试环境下生成合成 CSI 数据

**场景**：
- 0: 空房间
- 1: 静止人员
- 2: 行走人员
- 3: 跌倒事件
- 4: 多人场景
- 5: 信道扫描
- 6: MAC 过滤测试
- 7: 环形缓冲区溢出测试
- 8: RSSI 边界扫描
- 9: 零长度 I/Q 测试
- 255: 顺序运行所有场景

**信号模型**：
```
A_k(t) = A_base + A_person * exp(-d_k^2 / sigma^2) + noise
phi_k(t) = phi_base + (2*pi*d / lambda) + breathing_mod(t) + noise
```

### 2.11 NVS 配置 (`nvs_config.c/h`)

**目的**：运行时配置管理，支持 provision.py 工具配置

**配置项**：
- WiFi：SSID、密码
- 网络：目标 IP、端口、节点 ID
- 信道：跳变列表、驻留时间、TDM 配置
- 边缘处理：处理层级、阈值、窗口大小
- WASM：最大模块数、签名验证开关、公钥
- 过滤：CSI 信道覆盖、MAC 地址过滤
- Swarm：Seed URL、Token、区域名称

### 2.12 OTA 更新 (`ota_update.c/h`)

**目的**：无线固件更新

**端点**：
- `GET /ota/status` - 固件版本和分区信息
- `POST /ota` - 上传固件二进制 (最大 900KB)

**安全**：
- PSK 认证（可选）：Authorization: Bearer <psk>
- 常量时间比较防止时序攻击

### 2.13 电源管理 (`power_mgmt.c/h`)

**目的**：电池供电场景下的功耗优化

**机制**：
- WiFi Modem Sleep：空闲时关闭射频
- 自动 Light Sleep：无任务时进入低功耗模式
- 占空比控制：10%-100% 可配置

---

## 三、具体技术实现

### 3.1 关键数据结构与协议

#### 3.1.1 ADR-018 CSI 帧格式

```c
// 头部 (20 bytes)
[0..3]   Magic: 0xC5110001 (LE)
[4]      Node ID
[5]      Number of antennas
[6..7]   Number of subcarriers (LE u16)
[8..11]  Frequency MHz (LE u32)
[12..15] Sequence number (LE u32)
[16]     RSSI (i8)
[17]     Noise floor (i8)
[18..19] Reserved
[20..]   I/Q data (raw bytes)
```

#### 3.1.2 SPSC 环形缓冲区

```c
typedef struct {
    uint8_t  iq_data[1024];  // 原始 I/Q 字节
    uint16_t iq_len;         // 实际长度
    int8_t   rssi;           // RSSI
    uint8_t  channel;        // WiFi 信道
    uint32_t timestamp_us;   // 微秒时间戳
} edge_ring_slot_t;

typedef struct {
    edge_ring_slot_t slots[16];  // 16 槽位
    volatile uint32_t head;      // 生产者写入 (Core 0)
    volatile uint32_t tail;      // 消费者读取 (Core 1)
} edge_ring_buf_t;
```

**无锁同步**：
- 生产者：写入槽位 → `__sync_synchronize()` → 更新 head
- 消费者：复制槽位 → `__sync_synchronize()` → 更新 tail
- 满判断：`(head + 1) % 16 == tail`
- 空判断：`head == tail`

#### 3.1.3 双二阶 IIR 滤波器

```c
typedef struct {
    float b0, b1, b2;  // 分子系数
    float a1, a2;      // 分母系数 (a0 = 1)
    float x1, x2;      // 输入延迟线
    float y1, y2;      // 输出延迟线
} edge_biquad_t;
```

**带通设计**：2 阶 Butterworth，采样率 20Hz
- 呼吸带：0.1-0.5 Hz
- 心率带：0.8-2.0 Hz

#### 3.1.4 Welford 运行统计

```c
typedef struct {
    double mean;
    double m2;
    uint32_t count;
} edge_welford_t;
```

**在线更新**：
```c
count++
delta = x - mean
mean += delta / count
delta2 = x - mean
m2 += delta * delta2
variance = m2 / (count - 1)
```

### 3.2 关键流程

#### 3.2.1 CSI 数据采集流程

```
WiFi ISR (Core 0)
    ↓
wifi_csi_callback()
    ├── MAC 过滤检查
    ├── 序列化为 ADR-018 帧
    ├── rate_limit_check()
    │   └── stream_sender_send() → UDP
    └── edge_enqueue_csi() → SPSC Ring Buffer
```

#### 3.2.2 边缘处理流程

```
edge_task (Core 1)
    ↓
ring_pop()
    ↓
process_frame()
    ├── 相位提取 (atan2)
    ├── 相位解卷绕
    ├── Welford 方差更新
    ├── Top-K 选择 (每 100 帧)
    ├── 双二阶滤波 (呼吸/心率)
    ├── BPM 估计 (零交叉)
    ├── 运动能量计算
    ├── 存在检测
    ├── 跌倒检测
    ├── 多人生命体征
    ├── Delta 压缩 (Tier >= 2)
    ├── 发送 Vitals 包
    ├── 发送 Feature 向量
    └── wasm_runtime_on_frame()
```

#### 3.2.3 WASM 模块生命周期

```
HTTP POST /wasm/upload
    ↓
rvf_parse() / wasm_runtime_load()
    ↓
WASM_MODULE_LOADED
    ↓
wasm_runtime_start()
    ├── 调用 on_init()
    └── WASM_MODULE_RUNNING
            ↓
    每 CSI 帧: wasm_runtime_on_frame()
        ├── 调用 on_frame(n_sc)
        ├── 预算检查 (< 10ms)
        └── 发送输出事件
            ↓
    HTTP POST /wasm/stop/:id
        └── WASM_MODULE_STOPPED
            ↓
    HTTP DELETE /wasm/:id
        └── wasm_runtime_unload()
```

### 3.3 命令与配置

#### 3.3.1 编译时配置 (Kconfig)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| CSI_NODE_ID | 1 | 节点标识符 |
| CSI_TARGET_IP | 192.168.1.100 | 聚合器 IP |
| CSI_TARGET_PORT | 5005 | 聚合器端口 |
| CSI_WIFI_CHANNEL | 6 | WiFi 信道 |
| EDGE_TIER | 2 | 处理层级 |
| EDGE_FALL_THRESH | 15000 (15.0) | 跌倒检测阈值 |
| WASM_MAX_MODULES | 4 | 最大 WASM 模块数 |
| DISPLAY_ENABLE | y | 启用显示 |
| CSI_MOCK_ENABLED | n | 启用 Mock CSI |

#### 3.3.2 NVS 运行时配置

通过 `provision.py` 工具配置：
```bash
# 基础配置
provision.py --ssid <wifi_ssid> --password <pwd> --target-ip <ip> --node-id <id>

# 信道跳变
provision.py --hop-count 3 --channels "1,6,11" --dwell-ms 100

# WASM 安全
provision.py --wasm-pubkey <hex_encoded_32bytes>

# MAC 过滤
provision.py --filter-mac <aa:bb:cc:dd:ee:ff>

# Swarm
provision.py --seed-url http://192.168.1.10:8080 --zone-name "living_room"
```

---

## 四、关键代码路径与文件引用

### 4.1 核心文件依赖图

```
main.c
├── csi_collector.c ──→ stream_sender.c
│       ↓                    ↑
│   edge_processing.c ───────┘
│       ↓
│   wasm_runtime.c ←── rvf_parser.c ←── wasm_upload.c
│       ↑
├── mmwave_sensor.c
├── swarm_bridge.c
├── ota_update.c ←── wasm_upload.c
├── power_mgmt.c
├── nvs_config.c
└── display_task.c ←── display_ui.c ←── display_hal.c
```

### 4.2 关键代码路径

| 功能 | 入口函数 | 核心文件 |
|------|----------|----------|
| 系统启动 | `app_main()` | `main.c:127` |
| CSI 初始化 | `csi_collector_init()` | `csi_collector.c:216` |
| CSI 回调 | `wifi_csi_callback()` | `csi_collector.c:155` |
| 帧序列化 | `csi_serialize_frame()` | `csi_collector.c:87` |
| 信道跳变 | `csi_hop_next_channel()` | `csi_collector.c:310` |
| 边缘初始化 | `edge_processing_init()` | `edge_processing.c:980` |
| 入队处理 | `edge_enqueue_csi()` | `edge_processing.c:940` |
| DSP 任务 | `edge_task()` | `edge_processing.c:899` |
| 帧处理 | `process_frame()` | `edge_processing.c:708` |
| BPM 估计 | `estimate_bpm_zero_crossing()` | `edge_processing.c:187` |
| 跌倒检测 | `process_frame()` (Step 10) | `edge_processing.c:814` |
| 发送生命体征 | `send_vitals_packet()` | `edge_processing.c:554` |
| UDP 发送 | `stream_sender_send()` | `stream_sender.c:66` |
| WASM 初始化 | `wasm_runtime_init()` | `wasm_runtime.c:406` |
| WASM 帧回调 | `wasm_runtime_on_frame()` | `wasm_runtime.c:646` |
| Host API 绑定 | `link_host_api()` | `wasm_runtime.c:294` |
| RVF 解析 | `rvf_parse()` | `rvf_parser.c:33` |
| 签名验证 | `rvf_verify_signature()` | `rvf_parser.c:171` |
| mmWave 初始化 | `mmwave_sensor_init()` | `mmwave_sensor.c:473` |
| MR60 解析 | `mr60_feed_byte()` | `mmwave_sensor.c:156` |
| LD2410 解析 | `ld2410_feed_byte()` | `mmwave_sensor.c:274` |
| Mock CSI 初始化 | `mock_csi_init()` | `mock_csi.c:616` |
| 场景生成器 | `mock_timer_cb()` | `mock_csi.c:518` |
| NVS 加载 | `nvs_config_load()` | `nvs_config.c:19` |
| OTA 初始化 | `ota_update_init_ex()` | `ota_update.c:263` |
| 显示初始化 | `display_task_start()` | `display_task.c:82` |
| UI 更新 | `display_ui_update()` | `display_ui.c:259` |

### 4.3 测试代码路径

| 测试类型 | 文件 | 目标函数 |
|----------|------|----------|
| Fuzz - 序列化 | `fuzz_csi_serialize.c` | `csi_serialize_frame()` |
| Fuzz - 环形缓冲 | `fuzz_edge_enqueue.c` | `ring_push/ring_pop` |
| Fuzz - NVS 配置 | `fuzz_nvs_config.c` | 配置验证逻辑 |
| Stubs | `esp_stubs.c/h` | ESP-IDF API 桩 |

---

## 五、依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 ESP-IDF 组件

| 组件 | 用途 |
|------|------|
| `esp_wifi` | WiFi CSI 采集 |
| `esp_timer` | 高精度定时器 |
| `nvs_flash` | 非易失性存储 |
| `esp_http_server` | OTA 和 WASM HTTP 端点 |
| `esp_ota_ops` | OTA 固件更新 |
| `esp_lcd` | AMOLED 显示驱动 |
| `driver/uart` | mmWave 传感器通信 |
| `driver/spi_master` | QSPI 显示接口 |
| `driver/i2c` | 触摸和 I/O 扩展器 |
| `esp_pm` | 电源管理 |

#### 5.1.2 第三方组件

| 组件 | 版本 | 用途 |
|------|------|------|
| `wasm3` | 内置 | WASM 解释器 |
| `lvgl` | ~8.3 | 图形界面 |
| `esp_lcd_touch_cst816s` | ^1.0 | 触摸驱动 |
| `mbedtls` | ESP-IDF 内置 | SHA-256、签名验证 |

### 5.2 网络交互

```
ESP32-CSI-Node                          Aggregator/Seed
     │                                        │
     ├── UDP: CSI 帧 (ADR-018) ──────────────>│
     ├── UDP: Vitals 包 (0xC5110002) ────────>│
     ├── UDP: Feature 向量 (0xC5110003) ─────>│
     ├── UDP: Fused 包 (0xC5110004) ─────────>│
     ├── UDP: WASM 输出 (0xC5110004) ────────>│
     │                                        │
     ├── HTTP GET /ota/status ───────────────>│
     ├── HTTP POST /ota ─────────────────────>│
     │                                        │
     └── HTTP POST /api/v1/store/ingest ─────>│ Seed
```

### 5.3 硬件交互

```
ESP32-S3
├── WiFi RF ────→ CSI 数据
├── UART1 ──────→ mmWave 传感器 (MR60BHA2/LD2410)
├── QSPI ───────→ SH8601 AMOLED (368x448)
├── I2C ────────→ FT3168 触摸 + TCA9554 扩展器
└── GPIO ───────→ 背光控制
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| lwIP pbuf 耗尽 | `stream_sender.c` | ENOMEM，发送失败 | 速率限制 + 退避机制 |
| 环形缓冲区溢出 | `edge_processing.c` | 帧丢失 | 16 槽位 SPSC，丢弃统计 |
| PSRAM 碎片化 | `wasm_runtime.c` | 模块加载失败 | 预分配 160KB 固定区域 |
| 栈溢出 | `edge_processing.c` | 任务崩溃 | 静态缓冲区，8KB 任务栈 |

#### 6.1.2 并发风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| 环形缓冲区竞态 | `edge_processing.c` | 数据损坏 | 无锁 SPSC + 内存屏障 |
| WASM 模块并发访问 | `wasm_runtime.c` | 状态不一致 | 互斥锁保护 |
| 共享状态更新 | `swarm_bridge.c` | 数据竞争 | 互斥锁保护 |

#### 6.1.3 安全风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| OTA 未授权访问 | `ota_update.c` | 恶意固件 | PSK 认证（可选） |
| WASM 未授权上传 | `wasm_upload.c` | 恶意代码 | 签名验证（默认启用） |
| 时序攻击 | `ota_update.c` | PSK 泄露 | 常量时间比较 |
| 缓冲区溢出 | 多个文件 | 代码执行 | fuzz 测试 + ASAN |

### 6.2 边界条件

#### 6.2.1 已处理的边界

- **I/Q 长度**：`edge_enqueue_csi()` 自动截断至 1024 字节
- **RSSI 范围**：-128 到 127 (i8)，异常值不影响系统
- **信道范围**：1-14 (2.4GHz)，36-177 (5GHz)，其他值 freq_mhz=0
- **子载波数**：最多 128，超过部分忽略
- **WASM 模块大小**：最大 128KB，超过拒绝加载
- **帧预算**：默认 10ms，超过 10 次自动停止模块

#### 6.2.2 待完善的边界

| 边界 | 当前行为 | 建议改进 |
|------|----------|----------|
| NDP 帧注入 | 发送最小空数据帧 | 实现完整 802.11 NDP |
| 信道跳变同步 | 独立定时器 | 多节点 TDM 同步机制 |
| mmWave 超时 | 无数据时状态不更新 | 添加数据新鲜度标志 |
| PSRAM 不足 | 静默使用内部内存 | 显式警告和降级策略 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 优化**：使用 ESP32-S3 的 vector 指令加速相位提取和滤波
2. **批处理**：WASM on_frame 调用可批处理多帧，减少上下文切换
3. **DMA 优化**：QSPI 显示使用更大的 DMA 缓冲区
4. **压缩算法**：考虑 LZ4 替代 XOR+RLE，更好压缩率

#### 6.3.2 功能扩展

1. **蓝牙网关**：支持 BLE 传感器数据聚合
2. **边缘推理**：集成 TensorFlow Lite Micro 进行姿态识别
3. **自适应滤波**：根据信噪比自动调整滤波器参数
4. **多房间定位**：多节点 TDOA 定位算法

#### 6.3.3 安全加固

1. **安全启动**：启用 ESP32-S3 安全启动功能
2. **Flash 加密**：启用分区加密
3. **签名强制**：生产构建强制 WASM 签名验证
4. **审计日志**：记录所有配置变更和模块加载

#### 6.3.4 可维护性

1. **单元测试**：增加更多模块级单元测试
2. **静态分析**：集成 Coverity 或 Clang Static Analyzer
3. **文档生成**：使用 Doxygen 生成 API 文档
4. **版本追踪**：WASM 模块版本管理和兼容性检查

### 6.4 调试与诊断

| 功能 | 方法 | 输出 |
|------|------|------|
| 日志级别 | `idf.py monitor` | ESP_LOGI/W/E/D |
| 运行时统计 | `GET /wasm/list` | JSON 格式的模块统计 |
| OTA 状态 | `GET /ota/status` | 版本、分区信息 |
| 显示查看 | AMOLED 屏幕 | 4 视图实时数据 |
| Fuzz 测试 | `make run_all` | ASAN/UBSAN 报告 |

---

## 七、附录

### 7.1 文件清单

**核心源码 (35 文件)**：
- `main.c` - 主入口
- `csi_collector.c/h` - CSI 采集
- `stream_sender.c/h` - UDP 传输
- `edge_processing.c/h` - 边缘处理
- `wasm_runtime.c/h` - WASM 运行时
- `wasm_upload.c/h` - WASM 上传 HTTP 端点
- `rvf_parser.c/h` - RVF 容器解析
- `mmwave_sensor.c/h` - mmWave 传感器驱动
- `swarm_bridge.c/h` - Seed 协调器客户端
- `nvs_config.c/h` - NVS 配置管理
- `ota_update.c/h` - OTA 更新
- `power_mgmt.c/h` - 电源管理
- `mock_csi.c/h` - Mock CSI 生成器
- `display_hal.c/h` - 显示硬件抽象
- `display_task.c/h` - 显示任务
- `display_ui.c/h` - LVGL UI

**配置 (4 文件)**：
- `CMakeLists.txt` - 构建配置
- `Kconfig.projbuild` - 菜单配置定义
- `idf_component.yml` - 组件依赖
- `lv_conf.h` - LVGL 配置

**测试 (9 文件)**：
- `test/Makefile` - 测试构建
- `test/fuzz_csi_serialize.c` - 序列化 fuzz 测试
- `test/fuzz_edge_enqueue.c` - 环形缓冲 fuzz 测试
- `test/fuzz_nvs_config.c` - NVS 配置 fuzz 测试
- `test/stubs/esp_stubs.c/h` - ESP-IDF 桩
- `test/stubs/esp_err.h`, `esp_log.h`, `esp_timer.h`, `esp_wifi.h`, `esp_wifi_types.h`, `nvs.h`, `nvs_flash.h`, `sdkconfig.h` - 头文件桩
- `test/stubs/freertos/FreeRTOS.h`, `task.h` - FreeRTOS 桩

### 7.2 宏定义参考

| 宏 | 值 | 说明 |
|----|----|----|
| CSI_MAGIC | 0xC5110001 | ADR-018 帧魔数 |
| CSI_HEADER_SIZE | 20 | ADR-018 头部长度 |
| CSI_MAX_FRAME_SIZE | 20 + 4*256*2 | 最大帧大小 |
| CSI_HOP_CHANNELS_MAX | 6 | 最大跳变信道数 |
| EDGE_VITALS_MAGIC | 0xC5110002 | 生命体征包魔数 |
| EDGE_FEATURE_MAGIC | 0xC5110003 | 特征向量包魔数 |
| EDGE_FUSED_MAGIC | 0xC5110004 | 融合包魔数 |
| EDGE_COMPRESSED_MAGIC | 0xC5110005 | 压缩帧魔数 |
| WASM_OUTPUT_MAGIC | 0xC5110004 | WASM 输出包魔数 |
| RVF_MAGIC | 0x01465652 | RVF 容器魔数 |
| WASM_BINARY_MAGIC | 0x6D736100 | WASM 二进制魔数 |

### 7.3 版本历史

- **ADR-018**: CSI 二进制帧格式
- **ADR-029**: 信道跳变和 TDM
- **ADR-039**: 边缘智能处理
- **ADR-040**: WASM 可编程感知
- **ADR-045**: AMOLED 显示支持
- **ADR-050**: OTA 和 WASM 安全
- **ADR-060**: MAC 地址过滤
- **ADR-061**: Mock CSI 生成器
- **ADR-063**: mmWave 传感器支持
- **ADR-066**: Swarm 桥接
- **ADR-069**: 特征向量包
- **ADR-073**: 多频信道跳变

---

*研究完成时间：2026-04-05*  
*研究执行器：kimi (k2p5)*  
*代码版本：基于当前工作目录 HEAD*
