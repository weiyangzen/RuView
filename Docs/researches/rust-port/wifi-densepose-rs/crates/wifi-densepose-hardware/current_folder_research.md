# wifi-densepose-hardware 深入研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 模块定位

`wifi-densepose-hardware` 是 WiFi-DensePose 系统的**硬件抽象层 (HAL)**，负责从 ESP32/ESP32-S3 等 WiFi CSI 传感器接收、解析和处理原始 Channel State Information (CSI) 数据。该 crate 位于数据采集管道的最前端，是连接物理硬件与上层信号处理/神经网络推理的关键桥梁。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **CSI 数据解析** | 解析 ADR-018 二进制帧格式，将原始字节转换为结构化 `CsiFrame` |
| **硬件协议支持** | 实现 ESP32 特定的 TDM (时分复用) 感知调度协议 |
| **安全传输** | 提供双模式安全传输：QUIC + TLS 1.3 或手动 HMAC-SHA256 |
| **数据聚合** | UDP 聚合器接收多节点 CSI 帧，跟踪序列号与丢包 |
| **数据桥接** | 将 `CsiFrame` 转换为下游管道可用的 `CsiData` (振幅/相位向量) |
| **时钟同步** | TDM 协调器管理多节点同步信标，补偿晶体漂移 |

### 1.3 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│                    上层检测管道 (Core/NN)                    │
├─────────────────────────────────────────────────────────────┤
│  Bridge (CsiFrame → CsiData)                               │  ← ADR-018 Layer 3
├─────────────────────────────────────────────────────────────┤
│  Aggregator (UDP接收 + 多节点聚合)                          │  ← ADR-018 Layer 2
├─────────────────────────────────────────────────────────────┤
│  ESP32 Parser (ADR-018 二进制帧解析)                        │  ← ADR-018 Layer 1
├─────────────────────────────────────────────────────────────┤
│  ESP32 Hardware (TDM/QUIC/Secure TDM)                      │  ← ADR-032/ADR-032a
├─────────────────────────────────────────────────────────────┤
│                    UDP / QUIC 网络层                        │
├─────────────────────────────────────────────────────────────┤
│              ESP32/ESP32-S3 物理设备                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CSI 帧解析 (`esp32_parser.rs`)

**目的**: 将 ESP32 固件通过 UDP 发送的二进制 CSI 数据解析为结构化数据。

**ADR-018 二进制帧格式**:
```
Offset  Size  Field
------  ----  -----
0       4     Magic: 0xC5110001
4       1     Node ID (0-255)
5       1     Number of antennas (1-4)
6       2     Number of subcarriers (LE u16)
8       4     Frequency MHz (LE u32)
12      4     Sequence number (LE u32)
16      1     RSSI (i8, dBm)
17      1     Noise floor (i8, dBm)
18      2     Reserved
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)
```

**关键设计原则**:
- **无模拟数据**: 解析器只解析真实字节或返回明确错误
- **编译时无硬件依赖**: 通过字节缓冲区解析，不依赖 ESP-IDF FFI
- **确定性**: 相同输入始终产生相同输出

### 2.2 TDM 感知调度 (`esp32/tdm.rs`)

**目的**: 实现多静态 WiFi 感知的时分复用协议 (ADR-029/RuvSense, ADR-031/RuView)。

**4节点调度示例 (20Hz)**:
```
Slot 0: Node A TX, B/C/D RX (4 ms)
Slot 1: Node B TX, A/C/D RX (4 ms)
Slot 2: Node C TX, A/B/D RX (4 ms)
Slot 3: Node D TX, A/B/C RX (4 ms)
Slot 4: Processing + fusion  (30 ms)
Total: 50 ms = 20 Hz
```

**时钟漂移补偿**:
- ESP32 晶体漂移: ±10 ppm
- 50ms 周期内漂移: 10e-6 * 50e-3 = 0.5 μs
- 1ms 保护间隔内无需跨节点相位对齐

### 2.3 安全传输 (`esp32/secure_tdm.rs`, `esp32/quic_transport.rs`)

**目的**: 为 TDM 信标和 CSI 帧提供加密传输，支持资源受限设备。

**双模式架构**:

| 模式 | 适用场景 | 加密方式 | 开销 |
|------|----------|----------|------|
| `QuicTransport` | 聚合器级节点 | QUIC + TLS 1.3 AEAD | 21 bytes/信标 |
| `ManualCrypto` | ESP32-S3 受限设备 | HMAC-SHA256 + SipHash | 28 bytes/信标 |

**安全级别** (`SecLevel`):
- `Permissive` (0): 接受未认证帧，记录警告
- `Transitional` (1): 接受认证和未认证帧
- `Enforcing` (2): 拒绝未认证帧

### 2.4 UDP 聚合器 (`aggregator/mod.rs`)

**目的**: 接收来自多个 ESP32 节点的 CSI 帧，跟踪每节点状态。

**功能**:
- 绑定 UDP socket 监听 ADR-018 帧
- 跟踪每节点的序列号，检测丢包
- 通过 `mpsc::sync_channel` 将解析后的帧发送到下游
- 容忍坏包 (静默丢弃)

### 2.5 数据桥接 (`bridge.rs`)

**目的**: 将硬件级 `CsiFrame` (I/Q 对) 转换为管道就绪的 `CsiData` (振幅/相位向量)。

**转换公式**:
- 振幅: `sqrt(I² + Q²)`
- 相位: `atan2(Q, I)`
- SNR: `RSSI - noise_floor` (dB)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 帧结构 (`csi_frame.rs`)

```rust
pub struct CsiFrame {
    pub metadata: CsiMetadata,
    pub subcarriers: Vec<SubcarrierData>,
}

pub struct CsiMetadata {
    pub timestamp: DateTime<Utc>,
    pub node_id: u8,
    pub n_antennas: u8,
    pub n_subcarriers: u16,
    pub channel_freq_mhz: u32,
    pub rssi_dbm: i8,
    pub noise_floor_dbm: i8,
    pub bandwidth: Bandwidth,
    pub antenna_config: AntennaConfig,
    pub sequence: u32,
}

pub struct SubcarrierData {
    pub i: i16,      // In-phase component
    pub q: i16,      // Quadrature component
    pub index: i16,  // Subcarrier index (-28..28 for 20MHz)
}

pub enum Bandwidth {
    Bw20,   // 56 subcarriers
    Bw40,   // 114 subcarriers
    Bw80,   // 242 subcarriers
    Bw160,  // 484 subcarriers
}
```

#### 3.1.2 TDM 调度结构 (`esp32/tdm.rs`)

```rust
pub struct TdmSchedule {
    slots: Vec<TdmSlot>,
    processing_window: Duration,
    cycle_period: Duration,
}

pub struct TdmSlot {
    pub index: usize,
    pub tx_node_id: u8,
    pub duration: Duration,
    pub guard_interval: Duration,
}

pub struct SyncBeacon {
    pub cycle_id: u64,
    pub cycle_period: Duration,
    pub drift_correction_us: i16,
    pub generated_at: Instant,
}
```

#### 3.1.3 安全传输结构 (`esp32/secure_tdm.rs`)

```rust
pub struct SecureTdmCoordinator {
    inner: TdmCoordinator,
    config: SecureTdmConfig,
    nonce_counter: u32,
    transport: Option<QuicTransportHandle>,
    replay_window: ReplayWindow,
    beacons_produced: u64,
    beacons_verified: u64,
    verification_failures: u64,
}

pub struct AuthenticatedBeacon {
    pub beacon: SyncBeacon,
    pub nonce: u32,
    pub hmac_tag: [u8; 8],  // HMAC-SHA256 truncated
}

pub struct ReplayWindow {
    last_accepted: u32,
    window_size: u32,
    seen: VecDeque<u32>,
}
```

### 3.2 关键流程

#### 3.2.1 CSI 帧解析流程

```rust
// esp32_parser.rs: Esp32CsiParser::parse_frame()
1. 检查缓冲区长度 >= HEADER_SIZE (20 bytes)
2. 读取并验证 Magic (0xC5110001)
3. 读取 Node ID (1 byte)
4. 读取并验证天线数 (1-4)
5. 读取并验证子载波数 (<= 256)
6. 读取频率 MHz (4 bytes LE)
7. 读取序列号 (4 bytes LE)
8. 读取 RSSI 和噪声底 (各 1 byte signed)
9. 跳过保留字节 (2 bytes)
10. 解析 I/Q 数据:
    - 计算: n_antennas * n_subcarriers * 2 bytes
    - 每个子载波: I (i8), Q (i8)
    - 子载波索引: -half..half
11. 根据子载波数确定带宽
12. 构建 CsiFrame
```

#### 3.2.2 流解析与重同步

```rust
// esp32_parser.rs: Esp32CsiParser::parse_stream()
1. 循环直到缓冲区耗尽:
   a. 尝试解析帧
   b. 成功: 添加到结果，移动偏移量
   c. 失败: 逐字节搜索下一个 Magic 进行重同步
```

#### 3.2.3 安全信标生成流程

**Manual Crypto 模式**:
```rust
1. 获取基础 SyncBeacon (16 bytes)
2. 递增 nonce_counter
3. 构造消息: [beacon_bytes (16)] + [nonce (4)]
4. 计算 HMAC-SHA256，截取前 8 bytes
5. 构造 AuthenticatedBeacon (28 bytes total)
```

**QUIC 模式**:
```rust
1. 获取基础 SyncBeacon (16 bytes)
2. 包装为 FramedMessage:
   - type: Beacon (1 byte)
   - payload_len: 16 (4 bytes LE)
   - payload: beacon_bytes
3. 总大小: 5 + 16 = 21 bytes
4. 通过 QUIC stream 0 发送 (TLS 1.3 加密)
```

#### 3.2.4 TDM 协调器周期管理

```rust
// TdmCoordinator::begin_cycle()
1. 如果周期已激活，自动完成前一个周期
2. 递增 cycle_id (首次为 0)
3. 重置 next_slot = 0
4. 重置所有 received 标志
5. 测量与上一周期的漂移
6. 计算漂移校正 (负的累积漂移，限制在 i16 范围)
7. 返回 SyncBeacon

// TdmCoordinator::complete_slot()
1. 限制 capture_quality 到 [0.0, 1.0]
2. 获取 slot 对应的 tx_node_id
3. 标记该 slot 为已接收
4. 如果 slot_index == next_slot，递增 next_slot
5. 返回 TdmSlotCompleted 事件
```

### 3.3 协议与命令

#### 3.3.1 QUIC 流映射

| Stream ID | 用途 | 方向 | 优先级 |
|-----------|------|------|--------|
| 0 | 同步信标 | Coordinator → Nodes | 最高 |
| 1 | CSI 帧 | Nodes → Aggregator | 高 |
| 2 | 控制平面 | 双向 | 正常 |

#### 3.3.2 消息类型

```rust
enum MessageType {
    Beacon = 0x01,
    CsiFrame = 0x02,
    Control = 0x03,
    Heartbeat = 0x04,
    KeyRotation = 0x05,
}
```

#### 3.3.3 FramedMessage 格式

```
[0]        message_type (u8)
[1..5]     payload_len (LE u32)
[5..5+N]   payload (N bytes)
```

### 3.4 错误处理

```rust
pub enum ParseError {
    InsufficientData { needed: usize, got: usize },
    InvalidMagic { expected: u32, got: u32 },
    InvalidSubcarrierCount { count: usize, max: usize },
    IqLengthMismatch { expected: usize, got: usize },
    InvalidRssi { value: i32 },
    InvalidAntennaCount { count: u8 },
    ByteError { offset: usize, message: String },
}

pub enum TdmError {
    InvalidNodeCount { count: usize, max: usize },
    SlotIndexOutOfBounds { index: usize, num_slots: usize },
    UnknownNode { node_id: u8 },
    GuardIntervalTooLarge { guard_us: u64, slot_us: u64 },
    CycleTooShort { needed_us: u64, available_us: u64 },
    DriftExceedsGuard { drift_us: f64, guard_us: u64 },
}

pub enum SecureTdmError {
    BeaconAuthFailed,
    BeaconReplay { nonce: u32, last_accepted: u32 },
    BeaconTooShort { expected: usize, got: usize },
    Transport(QuicTransportError),
    ModeMismatch { expected: SecurityMode, got: SecurityMode },
    NoMeshKey,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/
├── Cargo.toml                    # 包配置
├── src/
│   ├── lib.rs                    # 公共导出
│   ├── error.rs                  # 错误类型定义
│   ├── csi_frame.rs              # CSI 帧数据结构
│   ├── esp32_parser.rs           # ADR-018 帧解析器
│   ├── bridge.rs                 # CsiFrame → CsiData 桥接
│   ├── aggregator/
│   │   └── mod.rs                # UDP 聚合器
│   ├── esp32/
│   │   ├── mod.rs                # ESP32 模块导出
│   │   ├── tdm.rs                # TDM 调度协议
│   │   ├── quic_transport.rs     # QUIC 传输层
│   │   └── secure_tdm.rs         # 安全 TDM 协调器
│   └── bin/
│       └── aggregator.rs         # UDP 聚合器 CLI
└── benches/
    └── transport_bench.rs        # 传输基准测试
```

### 4.2 关键代码路径

#### 4.2.1 数据流入路径

```
ESP32 设备 → UDP → Esp32Aggregator::handle_packet() → Esp32CsiParser::parse_frame()
                                                          ↓
                              CsiFrame → bridge::CsiData → 下游管道
```

**关键代码位置**:
- `src/aggregator/mod.rs:117-140` - 包处理入口
- `src/esp32_parser.rs:57-205` - 帧解析逻辑
- `src/bridge.rs:43-74` - 数据转换

#### 4.2.2 TDM 调度路径

```
SecureTdmCoordinator::begin_secure_cycle()
    ↓
TdmCoordinator::begin_cycle() → SyncBeacon
    ↓
[ManualCrypto] AuthenticatedBeacon::compute_tag() → HMAC-SHA256
[QuicTransport] FramedMessage::to_bytes() → QUIC stream 0
```

**关键代码位置**:
- `src/esp32/secure_tdm.rs:375-420` - 安全周期开始
- `src/esp32/tdm.rs:432-469` - 信标生成
- `src/esp32/secure_tdm.rs:256-264` - HMAC 计算

#### 4.2.3 信标验证路径

```
SecureTdmCoordinator::verify_beacon()
    ↓
[ManualCrypto] AuthenticatedBeacon::from_bytes() → verify() → ReplayWindow::accept()
[QuicTransport] FramedMessage::from_bytes() → SyncBeacon::from_bytes()
```

**关键代码位置**:
- `src/esp32/secure_tdm.rs:426-496` - 验证入口
- `src/esp32/secure_tdm.rs:231-278` - 认证信标解析与验证
- `src/esp32/secure_tdm.rs:147-183` - 重放窗口检查

### 4.3 公共 API

```rust
// lib.rs 导出
pub use csi_frame::{CsiFrame, CsiMetadata, SubcarrierData, Bandwidth, AntennaConfig};
pub use error::ParseError;
pub use esp32_parser::Esp32CsiParser;
pub use bridge::CsiData;

// esp32 模块导出
pub use esp32::{
    TdmSchedule, TdmCoordinator, TdmSlot, TdmSlotCompleted,
    SyncBeacon, TdmError,
    SecurityMode, QuicTransportConfig, QuicTransportHandle, QuicTransportError,
    TransportStats, ConnectionState, MessageType, FramedMessage,
    SecureTdmCoordinator, SecureTdmConfig, SecureTdmError,
    SecLevel, AuthenticatedBeacon, SecureCycleOutput,
    ReplayWindow, AUTHENTICATED_BEACON_SIZE,
    STREAM_BEACON, STREAM_CSI, STREAM_CONTROL,
};
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `byteorder` | 字节序解析 (LE) | 1.5 |
| `chrono` | 时间戳处理 | 0.4 |
| `hmac` | HMAC-SHA256 计算 | 0.12 |
| `sha2` | SHA256 哈希 | 0.10 |
| `thiserror` | 错误派生宏 | 1.0 |
| `tracing` | 日志追踪 | 0.1 |
| `serde` | 序列化 | 1.0 |
| `clap` | CLI 参数解析 | 4.4 |
| `midstreamer-quic` | QUIC 传输 | 0.1.0 (workspace) |
| `midstreamer-scheduler` | 实时调度 | 0.1.0 (workspace) |
| `tokio` | 异步运行时 | 1.35 (workspace) |

### 5.2 内部依赖

该 crate 是 workspace 中的独立 crate，**不依赖**其他 `wifi-densepose-*` crate，保持硬件层的独立性。

### 5.3 调用方 (上游依赖)

根据代码搜索，以下 crate 依赖 `wifi-densepose-hardware`:

| 调用方 | 用途 |
|--------|------|
| `wifi-densepose-cli` | CLI 工具使用硬件解析功能 |
| `wifi-densepose-sensing-server` | 感知服务器聚合 CSI 数据 |
| `wifi-densepose-core` | 核心检测管道接收 CsiData |

### 5.4 硬件交互

| 硬件 | 交互方式 | 协议 |
|------|----------|------|
| ESP32/ESP32-S3 | UDP socket | ADR-018 二进制帧 |
| ESP32-S3 (TDM) | UDP/QUIC | ADR-029/ADR-032 TDM 信标 |
| 聚合器节点 | QUIC | ADR-032a 安全传输 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 硬编码测试密钥 | **高** | `DEFAULT_TEST_KEY` 是常量，生产环境必须从安全存储加载 |
| 重放窗口大小固定 | 中 | `REPLAY_WINDOW = 16` 可能不足以应对高乱序网络 |
| HMAC 截断 | 低 | 8 byte 截断降低安全性，但符合资源受限场景 |
| 无证书固定 | 中 | QUIC 模式依赖 TLS 1.3，但未实现证书固定 |

#### 6.1.2 性能风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 流解析逐字节重同步 | 中 | 坏包后的重同步效率低，高丢包率下 CPU 开销大 |
| UDP 接收缓冲区固定 | 低 | `buf = [0u8; 2048]` 限制最大帧大小 |
| 同步 channel 可能阻塞 | 低 | `sync_channel(capacity)` 满时 `try_send` 丢弃帧 |

#### 6.1.3 正确性风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 子载波索引计算 | 低 | 当前实现假设对称分布，可能不适用于所有带宽模式 |
| 天线配置硬编码 TX=1 | 中 | `AntennaConfig { tx_antennas: 1, ... }` 限制 MIMO 场景 |
| 带宽推断启发式 | 低 | 基于子载波数的简单范围匹配，可能不准确 |

### 6.2 边界条件

#### 6.2.1 支持的硬件限制

```rust
const MAX_NODES: usize = 16;           // TDM 最大节点数
const MAX_ANTENNAS: u8 = 4;            // ESP32 最大天线数
const MAX_SUBCARRIERS: usize = 256;    // 80MHz 最大子载波数
```

#### 6.2.2 时间约束

```rust
const DEFAULT_SLOT_MS: u64 = 4;        // 默认 TX slot 时长
const DEFAULT_GUARD_US: u64 = 1_000;   // 默认保护间隔 (1ms)
const DEFAULT_PROCESSING_MS: u64 = 30; // 默认处理窗口
const CRYSTAL_DRIFT_PPM: f64 = 10.0;   // ESP32 晶体漂移规格
```

#### 6.2.3 缓冲区约束

```rust
const HEADER_SIZE: usize = 20;                    // ADR-018 头大小
const AUTHENTICATED_BEACON_SIZE: usize = 28;      // 认证信标大小
const FRAMED_HEADER_SIZE: usize = 5;              // FramedMessage 头大小
```

### 6.3 改进建议

#### 6.3.1 安全改进

1. **密钥管理**
   ```rust
   // 建议: 从环境变量或安全存储加载密钥
   pub fn load_mesh_key_from_env() -> Option<[u8; 16]> {
       std::env::var("WIFI_DENSEPOSE_MESH_KEY")
           .ok()
           .and_then(|s| hex::decode(s).ok())
           .and_then(|v| v.try_into().ok())
   }
   ```

2. **动态重放窗口**
   - 根据网络条件动态调整 `REPLAY_WINDOW` 大小
   - 添加窗口大小配置参数

3. **证书固定**
   - 为 QUIC 模式实现证书/公钥固定
   - 防止中间人攻击

#### 6.3.2 性能改进

1. **批量解析**
   ```rust
   // 当前: 逐帧解析
   // 建议: 批量解析减少边界检查开销
   pub fn parse_frames_batch(data: &[u8]) -> Vec<CsiFrame> { ... }
   ```

2. **零拷贝解析**
   - 使用 `bytes::Bytes` 避免 I/Q 数据复制
   - 实现 `CsiFrame` 的视图类型

3. **异步聚合器**
   ```rust
   // 当前: 阻塞 UDP + mpsc
   // 建议: tokio::net::UdpSocket + async channel
   pub async fn run_async(&mut self) -> io::Result<()> { ... }
   ```

#### 6.3.3 功能扩展

1. **Intel 5300 支持**
   - 当前代码结构预留了 `intel5300` feature
   - 实现 `Intel5300CsiParser` 解析 CSI Tool 日志格式

2. **Linux WiFi 支持**
   - 实现 `linux-wifi` feature 支持通用网卡 CSI 提取
   - 集成 nl80211 或自定义内核模块

3. **配置热重载**
   - 支持 TDM 调度参数运行时调整
   - 实现配置变更通知机制

#### 6.3.4 可观测性改进

1. **指标导出**
   ```rust
   // 建议: 集成 prometheus 指标
   pub struct AggregatorMetrics {
       frames_received: Counter,
       frames_dropped: Counter,
       parse_errors: Counter,
       node_drift_gauge: GaugeVec,
   }
   ```

2. **结构化日志**
   - 使用 `tracing` 的 span 功能跟踪帧生命周期
   - 添加节点级日志上下文

### 6.4 测试覆盖

当前测试覆盖情况:

| 模块 | 测试类型 | 覆盖度 |
|------|----------|--------|
| `csi_frame` | 单元测试 | 高 (振幅/相位/均值/验证) |
| `esp32_parser` | 单元测试 | 高 (有效/无效/多帧/多天线) |
| `bridge` | 单元测试 | 高 (转换/SNR/元数据保留) |
| `aggregator` | 单元测试 | 中 (序列跟踪/多节点/UDP) |
| `tdm` | 单元测试 | 高 (调度/信标/协调器) |
| `quic_transport` | 单元测试 | 高 (配置/消息/状态机) |
| `secure_tdm` | 单元测试 | 高 (认证/重放/双模式) |
| `transport_bench` | 基准测试 | 中 (序列化/验证/周期) |

**建议补充**:
- 模糊测试 (fuzzing) 解析器
- 压力测试 (1000+ 节点 TDM 调度)
- 网络分区恢复测试
- 长期运行稳定性测试 (漂移累积)

---

## 7. 参考文档

- ADR-018: CSI 帧格式规范
- ADR-029: RuvSense TDM 感知协议
- ADR-031: RuView 多静态感知
- ADR-032: 安全 TDM 协议
- ADR-032a: QUIC 传输层扩展
- ADR-050: HMAC-SHA256 安全加固

---

*文档结束*
