# ESP32 Hardware Protocol Modules 深度研究文档

## 目录
- [场景与职责](#场景与职责)
- [功能点目的](#功能点目的)
- [具体技术实现](#具体技术实现)
- [关键代码路径与文件引用](#关键代码路径与文件引用)
- [依赖与外部交互](#依赖与外部交互)
- [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 1.1 模块定位

`rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/esp32` 目录包含 ESP32/ESP32-S3 硬件协议模块的实现，是 WiFi-DensePose 系统的核心硬件抽象层之一。该模块负责：

- **多静态 WiFi 感知 (Multistatic WiFi Sensing)**: 实现 ESP32-S3 网格节点间的时分复用 (TDM) 感知调度
- **安全传输协议**: 提供基于 QUIC 或手动加密的认证传输机制
- **CSI 数据帧解析**: 解析 ESP32 通过 UDP 传输的 ADR-018 二进制 CSI 帧格式

### 1.2 架构上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-hardware                      │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  esp32/     │  │ esp32_parser│  │      aggregator/        │  │
│  │  (本模块)    │  │             │  │                         │  │
│  │ • tdm.rs    │  │ • ADR-018   │  │ • UDP 聚合器             │  │
│  │ • secure_tdm│  │   帧解析     │  │ • 多节点状态追踪          │  │
│  │ • quic_...  │  │             │  │                         │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
│         │                │                     │                │
│         ▼                ▼                     ▼                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    csi_frame.rs                          │   │
│  │         CsiFrame / CsiMetadata / SubcarrierData         │   │
│  └─────────────────────────┬───────────────────────────────┘   │
│                            │                                    │
│                            ▼                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    bridge.rs                             │   │
│  │              CsiFrame → CsiData 转换                     │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 设计原则

根据代码注释和实现，本模块遵循以下设计原则：

1. **No Mock Data**: 所有解析器要么解析真实字节，要么返回明确的错误
2. **No Hardware Dependency at Compile Time**: 解析基于字节缓冲区，而非 ESP-IDF 或内核模块的 FFI
3. **Deterministic**: 相同的输入字节总是产生相同的解析输出

---

## 功能点目的

### 2.1 TDM (Time-Division Multiplexed) 感知调度

**目的**: 在 ESP32-S3 网格节点间协调时分复用感知，实现 N*(N-1) 双静态 CSI 链路。

**4节点示例 (ADR-029)**:
```
Slot 0: Node A TX, B/C/D RX (4 ms)
Slot 1: Node B TX, A/C/D RX (4 ms)
Slot 2: Node C TX, A/B/D RX (4 ms)
Slot 3: Node D TX, A/B/C RX (4 ms)
Slot 4: Processing + fusion  (30 ms)
Total: 50 ms = 20 Hz
```

### 2.2 安全传输协议 (ADR-032 / ADR-032a)

**双模式安全架构**:

| 模式 | 适用场景 | 加密方式 | 传输层 |
|------|----------|----------|--------|
| `QuicTransport` | 聚合器级节点 | TLS 1.3 AEAD | QUIC |
| `ManualCrypto` | ESP32-S3 受限设备 | HMAC-SHA256 + SipHash | 普通 UDP |

**Stream 映射**:
| Stream ID | 用途 | 方向 | 优先级 |
|-----------|------|------|--------|
| 0 | 同步信标 | Coordinator → Nodes | 最高 |
| 1 | CSI 帧 | Nodes → Aggregator | 高 |
| 2 | 控制平面 | 双向 | 普通 |

### 2.3 CSI 帧解析 (ADR-018)

**二进制帧格式**:
```
Offset  Size  Field
------  ----  -----
0       4     Magic: 0xC5110001
4       1     Node ID
5       1     天线数量
6       2     子载波数量 (LE u16)
8       4     频率 MHz (LE u32)
12      4     序列号 (LE u32)
16      1     RSSI (i8)
17      1     噪声底 (i8)
18      2     保留
20      N*2   I/Q 对 (n_antennas * n_subcarriers * 2 bytes)
```

---

## 具体技术实现

### 3.1 TDM 核心实现 (`tdm.rs`)

#### 3.1.1 数据结构

```rust
/// TDM 调度定义
pub struct TdmSchedule {
    slots: Vec<TdmSlot>,              // 有序的时隙分配
    processing_window: Duration,       // 处理窗口
    cycle_period: Duration,            // 总周期
}

/// 单个 TDM 时隙
pub struct TdmSlot {
    index: usize,              // 时隙索引
    tx_node_id: u8,            // 发送节点 ID
    duration: Duration,        // TX 窗口持续时间
    guard_interval: Duration,  // 保护间隔
}

/// 同步信标
pub struct SyncBeacon {
    cycle_id: u64,                    // 单调递增的周期标识
    cycle_period: Duration,           // 预期周期
    drift_correction_us: i16,         // 漂移校正偏移
    generated_at: Instant,            // 生成时间戳
}

/// TDM 协调器状态机
pub struct TdmCoordinator {
    schedule: TdmSchedule,
    cycle_id: u64,
    next_slot: usize,
    cycle_active: bool,
    received: Vec<bool>,              // 每个节点的接收标志
    cumulative_drift_us: f64,         // 累积漂移
    last_cycle_start: Option<Instant>,
}
```

#### 3.1.2 关键流程

**周期开始流程** (`begin_cycle`):
```rust
pub fn begin_cycle(&mut self) -> SyncBeacon {
    // 1. 自动完成上一周期（如果活跃）
    if self.cycle_active { self.cycle_active = false; }
    
    // 2. 递增周期 ID（非首周期）
    if self.last_cycle_start.is_some() { self.cycle_id += 1; }
    
    // 3. 重置状态
    self.next_slot = 0;
    self.cycle_active = true;
    self.received.fill(false);
    
    // 4. 测量漂移
    let now = Instant::now();
    if let Some(prev) = self.last_cycle_start {
        let drift = now.duration_since(prev).as_micros() as f64 
                   - self.schedule.cycle_period().as_micros() as f64;
        self.cumulative_drift_us += drift;
    }
    self.last_cycle_start = Some(now);
    
    // 5. 计算漂移校正（限制在 i16 范围内）
    let correction = (-self.cumulative_drift_us)
        .round()
        .clamp(i16::MIN as f64, i16::MAX as f64) as i16;
    
    SyncBeacon { 
        cycle_id: self.cycle_id,
        cycle_period: self.schedule.cycle_period(),
        drift_correction_us: correction,
        generated_at: now 
    }
}
```

**信标序列化** (16字节 wire format):
```rust
pub fn to_bytes(&self) -> [u8; 16] {
    let mut buf = [0u8; 16];
    buf[0..8].copy_from_slice(&self.cycle_id.to_le_bytes());
    let period_us = self.cycle_period.as_micros() as u32;
    buf[8..12].copy_from_slice(&period_us.to_le_bytes());
    buf[12..14].copy_from_slice(&self.drift_correction_us.to_le_bytes());
    buf
}
```

#### 3.1.3 时钟漂移补偿

ESP32 晶振规格为 ±10 ppm。对于 50ms 周期：
```
drift = 10e-6 * 50e-3 = 0.5 us
```

这远小于 1ms 的保护间隔，因此 TDM 调度层不需要跨节点相位对齐。协调器跟踪累积漂移并在漂移超过阈值时在同步信标中发出校正偏移。

### 3.2 安全 TDM 实现 (`secure_tdm.rs`)

#### 3.2.1 认证信标格式

**Manual Crypto 模式** (28字节):
```
[0..16]  SyncBeacon payload (cycle_id, period, drift, reserved)
[16..20] nonce (LE u32, 单调递增)
[20..28] hmac_tag (HMAC-SHA256 截断至 8 bytes)
```

**HMAC 计算**:
```rust
pub fn compute_tag(payload_and_nonce: &[u8], key: &[u8; 16]) -> [u8; HMAC_TAG_SIZE] {
    let mut mac = HmacSha256::new_from_slice(key)
        .expect("HMAC-SHA256 accepts any key length");
    mac.update(payload_and_nonce);
    let result = mac.finalize().into_bytes();
    let mut tag = [0u8; HMAC_TAG_SIZE];
    tag.copy_from_slice(&result[..HMAC_TAG_SIZE]);  // 截断至 8 字节
    tag
}
```

#### 3.2.2 重放保护窗口

```rust
pub struct ReplayWindow {
    last_accepted: u32,        // 最高接受的 nonce
    window_size: u32,          // 窗口大小（默认 16）
    seen: VecDeque<u32>,       // 窗口内已见的 nonce
}

impl ReplayWindow {
    pub fn check(&self, nonce: u32) -> bool {
        // 首个 nonce 特殊处理
        if nonce == 0 && self.last_accepted == 0 && self.seen.is_empty() {
            return true;
        }
        // 检查是否过旧
        if self.last_accepted >= self.window_size
            && nonce < self.last_accepted.saturating_sub(self.window_size) {
            return false;
        }
        // 检查是否重复
        !self.seen.contains(&nonce)
    }
    
    pub fn accept(&mut self, nonce: u32) -> bool {
        if !self.check(nonce) { return false; }
        
        self.seen.push_back(nonce);
        if self.seen.len() > self.window_size as usize {
            self.seen.pop_front();
        }
        if nonce > self.last_accepted {
            self.last_accepted = nonce;
        }
        true
    }
}
```

#### 3.2.3 安全等级

```rust
pub enum SecLevel {
    Permissive = 0,      // 接受未认证帧，记录警告
    Transitional = 1,    // 接受认证和未认证帧
    Enforcing = 2,       // 拒绝未认证帧
}
```

#### 3.2.4 安全周期流程

```rust
pub fn begin_secure_cycle(&mut self) -> Result<SecureCycleOutput, SecureTdmError> {
    let beacon = self.inner.begin_cycle();
    self.beacons_produced += 1;

    match self.config.security_mode {
        SecurityMode::ManualCrypto => {
            let key = self.config.mesh_key.ok_or(SecureTdmError::NoMeshKey)?;
            self.nonce_counter = self.nonce_counter.wrapping_add(1);
            
            // 构造 20 字节 payload + nonce
            let mut msg = [0u8; 20];
            msg[..16].copy_from_slice(&beacon.to_bytes());
            msg[16..20].copy_from_slice(&self.nonce_counter.to_le_bytes());
            let tag = AuthenticatedBeacon::compute_tag(&msg, &key);
            
            let auth_beacon = AuthenticatedBeacon {
                beacon: beacon.clone(),
                nonce: self.nonce_counter,
                hmac_tag: tag,
            };
            
            Ok(SecureCycleOutput {
                beacon,
                authenticated_bytes: auth_beacon.to_bytes().to_vec(),
                mode: SecurityMode::ManualCrypto,
            })
        }
        SecurityMode::QuicTransport => {
            // QUIC 模式：使用 FramedMessage 包装
            let beacon_bytes = beacon.to_bytes();
            let framed = FramedMessage::new(MessageType::Beacon, beacon_bytes.to_vec());
            let wire = framed.to_bytes();
            
            if let Some(ref mut transport) = self.transport {
                transport.record_beacon_sent(wire.len());
            }
            
            Ok(SecureCycleOutput {
                beacon,
                authenticated_bytes: wire,
                mode: SecurityMode::QuicTransport,
            })
        }
    }
}
```

### 3.3 QUIC 传输层 (`quic_transport.rs`)

#### 3.3.1 分帧消息格式

```rust
/// Wire format:
/// [0]      message_type (u8)
/// [1..5]   payload_len  (LE u32)
/// [5..5+N] payload      (N bytes)
pub struct FramedMessage {
    message_type: MessageType,
    payload: Vec<u8>,
}

pub const FRAMED_HEADER_SIZE: usize = 5;

impl FramedMessage {
    pub fn to_bytes(&self) -> Vec<u8> {
        let len = self.payload.len() as u32;
        let mut buf = Vec::with_capacity(FRAMED_HEADER_SIZE + self.payload.len());
        buf.push(self.message_type as u8);
        buf.extend_from_slice(&len.to_le_bytes());
        buf.extend_from_slice(&self.payload);
        buf
    }
    
    pub fn from_bytes(buf: &[u8]) -> Option<(Self, usize)> {
        if buf.len() < FRAMED_HEADER_SIZE { return None; }
        let msg_type = MessageType::from_byte(buf[0])?;
        let payload_len = u32::from_le_bytes([buf[1], buf[2], buf[3], buf[4]]) as usize;
        let total = FRAMED_HEADER_SIZE + payload_len;
        if buf.len() < total { return None; }
        let payload = buf[FRAMED_HEADER_SIZE..total].to_vec();
        Some((Self { message_type: msg_type, payload }, total))
    }
}
```

#### 3.3.2 消息类型

```rust
#[repr(u8)]
pub enum MessageType {
    Beacon = 0x01,       // 同步信标 (stream 0)
    CsiFrame = 0x02,     // CSI 帧数据 (stream 1)
    Control = 0x03,      // 控制平面 (stream 2)
    Heartbeat = 0x04,    // 心跳/保活
    KeyRotation = 0x05,  // 密钥轮换通知
}

impl MessageType {
    pub fn stream_id(&self) -> u64 {
        match self {
            MessageType::Beacon => STREAM_BEACON,      // 0
            MessageType::CsiFrame => STREAM_CSI,       // 1
            MessageType::Control | MessageType::Heartbeat | MessageType::KeyRotation 
                => STREAM_CONTROL,                      // 2
        }
    }
}
```

#### 3.3.3 传输统计

```rust
pub struct TransportStats {
    pub bytes_sent: u64,
    pub bytes_received: u64,
    pub beacons_sent: u64,
    pub beacons_received: u64,
    pub csi_frames_sent: u64,
    pub csi_frames_received: u64,
    pub control_messages: u64,
    pub migrations_completed: u64,
    pub fallback_count: u64,
    pub rtt_us: u64,
}
```

### 3.4 CSI 帧解析 (`esp32_parser.rs`)

#### 3.4.1 解析流程

```rust
impl Esp32CsiParser {
    pub fn parse_frame(data: &[u8]) -> Result<(CsiFrame, usize), ParseError> {
        // 1. 检查最小长度
        if data.len() < HEADER_SIZE { ... }
        
        // 2. 验证 Magic (0xC5110001)
        let magic = cursor.read_u32::<LittleEndian>()?;
        if magic != ESP32_CSI_MAGIC { ... }
        
        // 3. 解析头部字段
        let node_id = cursor.read_u8()?;
        let n_antennas = cursor.read_u8()?;
        let n_subcarriers = cursor.read_u16::<LittleEndian>()? as usize;
        let channel_freq_mhz = cursor.read_u32::<LittleEndian>()?;
        let sequence = cursor.read_u32::<LittleEndian>()?;
        let rssi_dbm = cursor.read_i8()?;
        let noise_floor_dbm = cursor.read_i8()?;
        let _reserved = cursor.read_u16::<LittleEndian>()?;
        
        // 4. 验证 I/Q 数据长度
        let iq_pair_count = n_antennas as usize * n_subcarriers;
        let iq_byte_count = iq_pair_count * 2;
        let total_frame_size = HEADER_SIZE + iq_byte_count;
        if data.len() < total_frame_size { ... }
        
        // 5. 解析 I/Q 对
        let mut subcarriers = Vec::with_capacity(iq_pair_count);
        let half = n_subcarriers as i16 / 2;
        
        for ant in 0..n_antennas as usize {
            for sc_idx in 0..n_subcarriers {
                let byte_offset = iq_start + (ant * n_subcarriers + sc_idx) * 2;
                let i_val = data[byte_offset] as i8 as i16;
                let q_val = data[byte_offset + 1] as i8 as i16;
                
                // 计算子载波索引（负频率在前）
                let index = if (sc_idx as i16) < half {
                    -(half - sc_idx as i16)
                } else {
                    sc_idx as i16 - half + 1
                };
                
                subcarriers.push(SubcarrierData { i: i_val, q: q_val, index });
            }
        }
        
        // 6. 根据子载波数量确定带宽
        let bandwidth = match n_subcarriers {
            0..=56 => Bandwidth::Bw20,
            57..=114 => Bandwidth::Bw40,
            115..=242 => Bandwidth::Bw80,
            _ => Bandwidth::Bw160,
        };
        
        Ok((CsiFrame { metadata, subcarriers }, total_frame_size))
    }
}
```

#### 3.4.2 流解析（支持多帧和恢复）

```rust
pub fn parse_stream(data: &[u8]) -> (Vec<CsiFrame>, usize) {
    let mut frames = Vec::new();
    let mut offset = 0;

    while offset < data.len() {
        match Self::parse_frame(&data[offset..]) {
            Ok((frame, consumed)) => {
                frames.push(frame);
                offset += consumed;
            }
            Err(_) => {
                // 尝试找到下一个 Magic 进行重新同步
                offset += 1;
                while offset + 4 <= data.len() {
                    let candidate = u32::from_le_bytes([...]);
                    if candidate == ESP32_CSI_MAGIC { break; }
                    offset += 1;
                }
            }
        }
    }
    (frames, offset)
}
```

### 3.5 数据转换桥 (`bridge.rs`)

将 `CsiFrame` 转换为检测管道就绪的 `CsiData`:

```rust
impl From<CsiFrame> for CsiData {
    fn from(frame: CsiFrame) -> Self {
        let (amplitude, phase) = frame.to_amplitude_phase();
        
        CsiData {
            timestamp_unix_ms: frame.metadata.timestamp.timestamp_millis() as u64,
            node_id: frame.metadata.node_id,
            n_antennas: frame.metadata.n_antennas as usize,
            n_subcarriers: frame.metadata.n_subcarriers as usize,
            amplitude,
            phase,
            rssi_dbm: frame.metadata.rssi_dbm,
            noise_floor_dbm: frame.metadata.noise_floor_dbm,
            channel_freq_mhz: frame.metadata.channel_freq_mhz,
            sequence: frame.metadata.sequence,
        }
    }
}
```

振幅和相位计算:
```rust
pub fn to_amplitude_phase(&self) -> (Vec<f64>, Vec<f64>) {
    let amplitudes: Vec<f64> = self.subcarriers.iter()
        .map(|sc| (sc.i as f64 * sc.i as f64 + sc.q as f64 * sc.q as f64).sqrt())
        .collect();

    let phases: Vec<f64> = self.subcarriers.iter()
        .map(|sc| (sc.q as f64).atan2(sc.i as f64))
        .collect();

    (amplitudes, phases)
}
```

---

## 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/
├── Cargo.toml                              # 依赖配置
├── src/
│   ├── lib.rs                              # 模块导出
│   ├── csi_frame.rs                        # CSI 帧类型定义 (211 行)
│   ├── esp32_parser.rs                     # ESP32 CSI 解析器 (385 行)
│   ├── error.rs                            # 错误类型定义 (54 行)
│   ├── bridge.rs                           # CsiFrame → CsiData 桥 (169 行)
│   ├── aggregator/
│   │   └── mod.rs                          # UDP 聚合器 (276 行)
│   ├── bin/
│   │   └── aggregator.rs                   # 聚合器 CLI (75 行)
│   └── esp32/                              # 【本研究目录】
│       ├── mod.rs                          # 模块导出 (31 行)
│       ├── tdm.rs                          # TDM 调度核心 (814 行)
│       ├── secure_tdm.rs                   # 安全 TDM (1087 行)
│       └── quic_transport.rs               # QUIC 传输层 (856 行)
└── benches/
    └── transport_bench.rs                  # 性能基准测试 (196 行)
```

### 4.2 关键类型导出

**`esp32/mod.rs` 公共导出**:
```rust
pub use tdm::{
    TdmSchedule, TdmCoordinator, TdmSlot, TdmSlotCompleted,
    SyncBeacon, TdmError,
};

pub use quic_transport::{
    SecurityMode, QuicTransportConfig, QuicTransportHandle, QuicTransportError,
    TransportStats, ConnectionState, MessageType, FramedMessage,
    STREAM_BEACON, STREAM_CSI, STREAM_CONTROL,
};

pub use secure_tdm::{
    SecureTdmCoordinator, SecureTdmConfig, SecureTdmError,
    SecLevel, AuthenticatedBeacon, SecureCycleOutput,
    ReplayWindow, AUTHENTICATED_BEACON_SIZE,
};
```

### 4.3 测试覆盖

| 模块 | 测试数量 | 关键测试 |
|------|----------|----------|
| `tdm.rs` | 18+ | 默认4节点调度、时隙偏移计算、漂移计算 |
| `secure_tdm.rs` | 35+ | HMAC验证、重放保护、安全等级、双模式切换 |
| `quic_transport.rs` | 25+ | 分帧消息编解码、连接状态、统计计数 |
| `esp32_parser.rs` | 10+ | 有效帧解析、流解析、多天线帧 |
| `aggregator/mod.rs` | 6+ | 帧接收、序列间隙追踪、多节点 |
| `bridge.rs` | 5+ | IQ到振幅相位转换、SNR计算 |

---

## 依赖与外部交互

### 5.1 Crate 依赖

**`Cargo.toml` 关键依赖**:
```toml
[dependencies]
# 加密 (ADR-050)
hmac = "0.12"
sha2 = "0.10"

# 字节解析
byteorder = "1.5"

# 时间
chrono = { version = "0.4", features = ["serde"] }

# 错误处理
thiserror = "1.0"

# 日志
tracing = "0.1"

# 序列化
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# QUIC 传输 (ADR-032a)
midstreamer-quic = { workspace = true }
midstreamer-scheduler = { workspace = true }

# 异步运行时
tokio = { workspace = true }

# CLI
clap = { version = "4.4", features = ["derive"] }
```

### 5.2 Workspace 依赖

**`rust-port/wifi-densepose-rs/Cargo.toml`**:
```toml
[workspace.dependencies]
midstreamer-quic = "0.1.0"
midstreamer-scheduler = "0.1.0"
```

### 5.3 外部 crate 使用

| Crate | 用途 |
|-------|------|
| `hmac` + `sha2` | HMAC-SHA256 计算 (ADR-050) |
| `byteorder` | 小端字节序解析 |
| `chrono` | UTC 时间戳处理 |
| `thiserror` | 错误类型派生宏 |
| `clap` | 聚合器 CLI 参数解析 |

### 5.4 与系统其他部分交互

```
┌─────────────────────────────────────────────────────────────┐
│                     上游调用方                                │
├─────────────────────────────────────────────────────────────┤
│  • wifi-densepose-sensing-server (感知服务器)                 │
│  • wifi-densepose-cli (命令行工具)                           │
│  • wifi-densepose-desktop (桌面应用)                         │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              wifi-densepose-hardware (本 crate)              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  esp32/     │  │ esp32_parser│  │     aggregator      │  │
│  │  TDM/安全    │  │  ADR-018    │  │    UDP 聚合         │  │
│  │  协议实现    │  │  帧解析      │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                     下游消费方                                │
├─────────────────────────────────────────────────────────────┤
│  • wifi-densepose-signal (信号处理)                          │
│  • wifi-densepose-nn (神经网络推理)                          │
│  • wifi-densepose-core (核心类型)                            │
└─────────────────────────────────────────────────────────────┘
```

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| 默认测试密钥 | **高** | `DEFAULT_TEST_KEY` 是硬编码的16字节密钥，生产环境必须使用安全存储 |
| HMAC 截断 | 中 | 8字节截断降低安全性，但符合 ESP32-S3 资源限制 |
| 无密钥轮换 | 中 | 当前实现缺乏运行时密钥轮换机制 |
| 回退触发 | 低 | QUIC 回退到 ManualCrypto 时连接会断开 |

**相关代码**:
```rust
// secure_tdm.rs:61-64
const DEFAULT_TEST_KEY: [u8; 16] = [
    0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08,
    0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F, 0x10,
];
```

#### 6.1.2 性能风险

| 风险 | 描述 |
|------|------|
| 重放窗口大小 | 固定16，高丢包环境下可能需要调整 |
| UDP 丢包 | 聚合器对坏包静默丢弃，无重传机制 |
| 流解析恢复 | 错误恢复时逐字节扫描，最坏情况 O(n²) |

#### 6.1.3 资源限制

| 限制 | 值 | 说明 |
|------|-----|------|
| 最大节点数 | 16 | `MAX_NODES` 常量 |
| 最大子载波数 | 256 | `MAX_SUBCARRIERS` |
| 最大天线数 | 4 | `MAX_ANTENNAS` |
| 重放窗口 | 16 | `REPLAY_WINDOW` |

### 6.2 边界条件

#### 6.2.1 配置验证边界

```rust
// quic_transport.rs:169-194
pub fn validate(&self) -> Result<(), QuicTransportError> {
    if self.bind_addr.is_empty() { ... }
    if self.handshake_timeout_ms == 0 { ... }
    if self.max_streams == 0 { ... }
    if self.max_datagram_size < 100 { ... }  // 最小100字节
    Ok(())
}
```

#### 6.2.2 TDM 调度边界

```rust
// tdm.rs:179-190
if node_ids.is_empty() || node_ids.len() > MAX_NODES {
    return Err(TdmError::InvalidNodeCount { count: node_ids.len(), max: MAX_NODES });
}

let slot_us = slot_duration.as_micros() as u64;
let guard_us = guard_interval.as_micros() as u64;
if guard_us >= slot_us {
    return Err(TdmError::GuardIntervalTooLarge { guard_us, slot_us });
}
```

#### 6.2.3 漂移校正边界

```rust
// tdm.rs:458-461
let correction = (-self.cumulative_drift_us)
    .round()
    .clamp(i16::MIN as f64, i16::MAX as f64) as i16;
```

漂移校正限制在 `i16` 范围（-32768 到 32767 微秒）。

### 6.3 改进建议

#### 6.3.1 安全改进

1. **密钥管理**:
   ```rust
   // 建议：从环境变量或安全存储加载
   pub fn load_key_from_nvs() -> Option<[u8; 16]> { ... }
   ```

2. **密钥轮换**:
   ```rust
   // 建议：添加密钥轮换通知处理
   pub fn handle_key_rotation(&mut self, new_key: [u8; 16]) { ... }
   ```

3. **审计日志**:
   ```rust
   // 建议：记录安全事件
   tracing::warn!("Beacon verification failed for node {}", node_id);
   ```

#### 6.3.2 性能改进

1. **零拷贝解析**:
   ```rust
   // 当前：分配 Vec 存储子载波
   // 优化：使用 &'a [SubcarrierData] 借用原始缓冲区
   ```

2. **批量处理**:
   ```rust
   // 建议：支持批量信标处理
   pub fn begin_secure_cycles(&mut self, count: usize) -> Vec<SecureCycleOutput> { ... }
   ```

3. **SIMD 优化**:
   ```rust
   // I/Q 到振幅相位转换可使用 SIMD
   #[cfg(target_arch = "x86_64")]
   use std::arch::x86_64::*;
   ```

#### 6.3.3 可观测性改进

1. **指标导出**:
   ```rust
   // 建议：添加 Prometheus 指标
   pub struct TransportMetrics {
       beacon_verification_latency: Histogram,
       replay_rejections: Counter,
   }
   ```

2. **结构化日志**:
   ```rust
   // 建议：使用 tracing 的结构化字段
   tracing::info!(cycle_id, drift_us, "TDM cycle started");
   ```

#### 6.3.4 测试改进

1. **模糊测试**:
   ```rust
   // 建议：使用 proptest 进行模糊测试
   use proptest::prelude::*;
   
   proptest! {
       #[test]
       fn test_parse_doesnt_panic(data: Vec<u8>) {
           let _ = Esp32CsiParser::parse_frame(&data);
       }
   }
   ```

2. **集成测试**:
   ```rust
   // 建议：添加端到端测试
   #[tokio::test]
   async fn test_quic_transport_e2e() { ... }
   ```

### 6.4 技术债务

| 位置 | 问题 | 建议 |
|------|------|------|
| `quic_transport.rs:466-468` | `connect()` 是模拟实现 | 集成 `midstreamer-quic` 实际握手 |
| `secure_tdm.rs:311-312` | 默认配置使用测试密钥 | 生产环境强制要求外部密钥 |
| `aggregator/mod.rs:136-138` | 坏包静默丢弃 | 添加指标和日志记录 |
| `esp32_parser.rs:220-234` | 流恢复线性扫描 | 使用 KMP 或 Boyer-Moore 算法 |

---

## 附录

### A. 相关 ADR 文档

- **ADR-018**: CSI 帧二进制格式
- **ADR-029**: RuvSense TDM 感知调度
- **ADR-031**: RuView 多静态 WiFi 感知
- **ADR-032**: 安全传输协议（手动加密）
- **ADR-032a**: QUIC 传输扩展
- **ADR-050**: HMAC-SHA256 替换假 XOR-fold

### B. 性能基准

根据 `benches/transport_bench.rs`:

| 操作 | 模式 | 说明 |
|------|------|------|
| Beacon 序列化 | 16字节 | 原始信标 |
| Beacon 序列化 | 28字节 | 带 HMAC 认证 |
| Beacon 序列化 | 21字节 | QUIC 分帧 |
| HMAC 验证 | - | 8字节截断验证 |
| 重放窗口 | 4-256 | 不同窗口大小 |
| 完整 TDM 周期 | Manual/QUIC | 4节点完整周期 |

### C. 常量汇总

```rust
// tdm.rs
const MAX_NODES: usize = 16;
const DEFAULT_GUARD_US: u64 = 1_000;
const DEFAULT_PROCESSING_MS: u64 = 30;
const DEFAULT_SLOT_MS: u64 = 4;
const CRYSTAL_DRIFT_PPM: f64 = 10.0;

// secure_tdm.rs
const HMAC_TAG_SIZE: usize = 8;
const NONCE_SIZE: usize = 4;
const REPLAY_WINDOW: u32 = 16;
pub const AUTHENTICATED_BEACON_SIZE: usize = 28;  // 16 + 4 + 8

// quic_transport.rs
pub const STREAM_BEACON: u64 = 0;
pub const STREAM_CSI: u64 = 1;
pub const STREAM_CONTROL: u64 = 2;
pub const FRAMED_HEADER_SIZE: usize = 5;

// esp32_parser.rs
const ESP32_CSI_MAGIC: u32 = 0xC5110001;
const HEADER_SIZE: usize = 20;
const MAX_SUBCARRIERS: usize = 256;
const MAX_ANTENNAS: u8 = 4;
```

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/esp32/*
*代码版本: 基于当前工作目录状态*
