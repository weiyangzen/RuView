# wifi-densepose-hardware  crate 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src`  
> **研究日期**: 2026-04-05  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位

`wifi-densepose-hardware` 是 WiFi-DensePose Rust 项目的**硬件抽象层 crate**，负责处理来自 ESP32/ESP32-S3 等 WiFi 设备的 CSI (Channel State Information) 数据。它处于整个数据管道的最前端，将原始硬件字节流转换为结构化的 `CsiFrame` 数据，供上层信号处理和姿态检测使用。

### 1.2 核心职责

| 层级 | 职责 | 对应 ADR |
|------|------|----------|
| **Layer 1** | ESP32 CSI 二进制帧解析 (ADR-018 格式) | ADR-018 |
| **Layer 2** | UDP 聚合器 - 接收多节点数据并跟踪丢包 | ADR-018 |
| **Layer 3** | Bridge - 将 `CsiFrame` 转换为 `CsiData` 供检测管道使用 | ADR-018 |
| **Layer 4** | TDM (时分复用) 调度协议实现 | ADR-029, ADR-031 |
| **Layer 5** | 安全传输 - QUIC + 手动加密双模式 | ADR-032, ADR-032a, ADR-050 |

### 1.3 设计原则

根据 `lib.rs` 文档，该 crate 遵循以下设计原则：

1. **No mock data**: 所有解析器要么解析真实字节，要么返回明确的错误
2. **No hardware dependency at compile time**: 解析基于字节缓冲区，不依赖 ESP-IDF FFI 或内核模块
3. **Deterministic**: 相同输入始终产生相同输出

---

## 2. 功能点目的

### 2.1 CSI 帧解析 (`esp32_parser.rs`)

**目的**: 将 ESP32 通过 UDP 发送的二进制 CSI 数据解析为结构化的 `CsiFrame`。

**ADR-018 二进制帧格式**:

```
Offset  Size  Field
------  ----  -----
0       4     Magic: 0xC5110001
4       1     Node ID
5       1     Number of antennas
6       2     Number of subcarriers (LE u16)
8       4     Frequency MHz (LE u32)
12      4     Sequence number (LE u32)
16      1     RSSI (i8)
17      1     Noise floor (i8)
18      2     Reserved
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)
```

**关键常量**:
- `ESP32_CSI_MAGIC: u32 = 0xC5110001` - 帧头魔数
- `HEADER_SIZE: usize = 20` - 头部大小
- `MAX_SUBCARRIERS: usize = 256` - 最大子载波数 (80MHz 带宽)
- `MAX_ANTENNAS: u8 = 4` - 最大天线数

### 2.2 CSI 帧类型 (`csi_frame.rs`)

**目的**: 定义硬件无关的 CSI 数据结构，可被任意解析器 (ESP32, Intel 5300 等) 生成。

**核心类型**:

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
```

**带宽枚举**:
```rust
pub enum Bandwidth {
    Bw20,   // 56 subcarriers
    Bw40,   // 114 subcarriers
    Bw80,   // 242 subcarriers
    Bw160,  // 484 subcarriers
}
```

### 2.3 数据桥接 (`bridge.rs`)

**目的**: 将硬件层 `CsiFrame` (I/Q 对) 转换为管道就绪的 `CsiData` 格式 (幅度/相位向量)。

**转换公式**:
- 幅度: `amplitude = sqrt(I² + Q²)`
- 相位: `phase = atan2(Q, I)`

**输出结构**:
```rust
pub struct CsiData {
    pub timestamp_unix_ms: u64,
    pub node_id: u8,
    pub n_antennas: usize,
    pub n_subcarriers: usize,
    pub amplitude: Vec<f64>,
    pub phase: Vec<f64>,
    pub rssi_dbm: i8,
    pub noise_floor_dbm: i8,
    pub channel_freq_mhz: u32,
    pub sequence: u32,
}
```

### 2.4 UDP 聚合器 (`aggregator/mod.rs`)

**目的**: 从多个 ESP32 节点接收 ADR-018 二进制帧，解析并跟踪每个节点的状态 (序列号间隙、丢包计数)。

**核心功能**:
- 绑定 UDP socket 接收 CSI 数据
- 使用 `Esp32CsiParser` 解析每包数据
- 跟踪每个节点的序列号，检测丢包
- 通过 `mpsc` 通道转发解析后的 `CsiFrame`

**NodeState 结构**:
```rust
struct NodeState {
    last_sequence: u32,
    frames_received: u64,
    frames_dropped: u64,
}
```

### 2.5 TDM 调度协议 (`esp32/tdm.rs`)

**目的**: 实现多静态 WiFi 感知的时分复用感知调度 (ADR-029/RuvSense, ADR-031/RuView)。

**4 节点示例调度** (20Hz 更新率):
```
Slot 0: Node A TX, B/C/D RX (4 ms)
Slot 1: Node B TX, A/C/D RX (4 ms)
Slot 2: Node C TX, A/B/D RX (4 ms)
Slot 3: Node D TX, A/B/C RX (4 ms)
Slot 4: Processing + fusion (30 ms)
Total: 50 ms = 20 Hz
```

**时钟漂移补偿**:
- ESP32 晶振漂移: ±10 ppm
- 50ms 周期内漂移: `10e-6 * 50e-3 = 0.5 us`
- 远小于 1ms 保护间隔，无需跨节点相位对齐

**核心类型**:
```rust
pub struct TdmSchedule {
    slots: Vec<TdmSlot>,
    processing_window: Duration,
    cycle_period: Duration,
}

pub struct TdmCoordinator {
    schedule: TdmSchedule,
    cycle_id: u64,
    next_slot: usize,
    cycle_active: bool,
    received: Vec<bool>,
    cumulative_drift_us: f64,
}

pub struct SyncBeacon {
    pub cycle_id: u64,
    pub cycle_period: Duration,
    pub drift_correction_us: i16,
    pub generated_at: Instant,
}
```

### 2.6 QUIC 传输层 (`esp32/quic_transport.rs`)

**目的**: 为聚合器类节点提供基于 QUIC 的认证、加密和拥塞控制传输。

**流映射**:
| Stream ID | Purpose | Direction | Priority |
|-----------|---------|-----------|----------|
| 0 | Sync beacons | Coordinator -> Nodes | Highest |
| 1 | CSI frames | Nodes -> Aggregator | High |
| 2 | Control plane | Bidirectional | Normal |

**安全模式**:
```rust
pub enum SecurityMode {
    ManualCrypto,   // UDP + HMAC/SipHash (ESP32-S3)
    QuicTransport,  // QUIC + TLS 1.3 (聚合器节点)
}
```

**消息类型**:
```rust
pub enum MessageType {
    Beacon = 0x01,
    CsiFrame = 0x02,
    Control = 0x03,
    Heartbeat = 0x04,
    KeyRotation = 0x05,
}
```

**FramedMessage 格式**:
```
[0]      message_type (u8)
[1..5]   payload_len (LE u32)
[5..5+N] payload (N bytes)
```

### 2.7 安全 TDM (`esp32/secure_tdm.rs`)

**目的**: 使用 QUIC 传输或手动加密包装 `TdmCoordinator` 和 `SyncBeacon`。

**双模式架构**:
```
SecureTdmCoordinator
  |-- TdmCoordinator (schedule, cycle state)
  |-- QuicTransportHandle (optional, QUIC mode)
  |-- SecurityMode (QUIC vs manual)
  |-- ReplayWindow (manual mode replay protection)
```

**手动加密模式信标格式** (28 bytes):
```
[0..16]  SyncBeacon payload
[16..20] nonce (LE u32)
[20..28] hmac_tag (HMAC-SHA256 truncated to 8 bytes)
```

**重放保护窗口**:
```rust
pub struct ReplayWindow {
    last_accepted: u32,
    window_size: u32,
    seen: VecDeque<u32>,
}
```

**安全级别**:
```rust
pub enum SecLevel {
    Permissive = 0,    // 接受未认证帧，记录警告
    Transitional = 1,  // 接受认证和未认证
    Enforcing = 2,     // 拒绝未认证帧
}
```

### 2.8 错误处理 (`error.rs`)

**ParseError 枚举**:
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
```

---

## 3. 具体技术实现

### 3.1 解析流程 (`Esp32CsiParser::parse_frame`)

```rust
pub fn parse_frame(data: &[u8]) -> Result<(CsiFrame, usize), ParseError> {
    // 1. 检查最小头部大小 (20 bytes)
    if data.len() < HEADER_SIZE { ... }
    
    // 2. 读取并验证魔数 (0xC5110001)
    let magic = cursor.read_u32::<LittleEndian>()?;
    if magic != ESP32_CSI_MAGIC { ... }
    
    // 3. 读取元数据字段
    let node_id = cursor.read_u8()?;
    let n_antennas = cursor.read_u8()?;
    let n_subcarriers = cursor.read_u16::<LittleEndian>()? as usize;
    let channel_freq_mhz = cursor.read_u32::<LittleEndian>()?;
    let sequence = cursor.read_u32::<LittleEndian>()?;
    let rssi_dbm = cursor.read_i8()?;
    let noise_floor_dbm = cursor.read_i8()?;
    let _reserved = cursor.read_u16::<LittleEndian>()?;
    
    // 4. 验证 I/Q 数据大小
    let iq_pair_count = n_antennas as usize * n_subcarriers;
    let iq_byte_count = iq_pair_count * 2;
    let total_frame_size = HEADER_SIZE + iq_byte_count;
    if data.len() < total_frame_size { ... }
    
    // 5. 解析 I/Q 对
    for ant in 0..n_antennas {
        for sc_idx in 0..n_subcarriers {
            let byte_offset = iq_start + (ant * n_subcarriers + sc_idx) * 2;
            let i_val = data[byte_offset] as i8 as i16;
            let q_val = data[byte_offset + 1] as i8 as i16;
            // 计算子载波索引 (负索引在前)
            let index = if (sc_idx as i16) < half { ... } else { ... };
            subcarriers.push(SubcarrierData { i: i_val, q: q_val, index });
        }
    }
    
    // 6. 构建 CsiFrame
    Ok((frame, total_frame_size))
}
```

### 3.2 流解析 (`Esp32CsiParser::parse_stream`)

支持从字节缓冲区解析多个帧，具备**重新同步能力**:

```rust
pub fn parse_stream(data: &[u8]) -> (Vec<CsiFrame>, usize) {
    while offset < data.len() {
        match Self::parse_frame(&data[offset..]) {
            Ok((frame, consumed)) => { ... }
            Err(_) => {
                // 尝试查找下一个魔数进行重新同步
                offset += 1;
                while offset + 4 <= data.len() {
                    if candidate == ESP32_CSI_MAGIC { break; }
                    offset += 1;
                }
            }
        }
    }
}
```

### 3.3 TDM 调度计算

**均匀调度创建**:
```rust
pub fn uniform(
    node_ids: &[u8],
    slot_duration: Duration,
    guard_interval: Duration,
    processing_window: Duration,
) -> Result<TdmSchedule, TdmError> {
    // 验证节点数量 (1-16)
    if node_ids.is_empty() || node_ids.len() > MAX_NODES { ... }
    
    // 验证保护间隔不超过时隙持续时间
    if guard_us >= slot_us { ... }
    
    // 创建时隙分配
    let slots: Vec<TdmSlot> = node_ids.iter().enumerate().map(...).collect();
    
    // 计算总周期
    let tx_total: Duration = slots.iter().map(|s| s.total_duration()).sum();
    let cycle_period = tx_total + processing_window;
    
    Ok(TdmSchedule { slots, processing_window, cycle_period })
}
```

**时钟漂移计算**:
```rust
pub fn max_drift_us(&self) -> f64 {
    CRYSTAL_DRIFT_PPM * 1e-6 * self.cycle_period.as_secs_f64() * 1e6
}
```

### 3.4 HMAC-SHA256 认证

**标签计算** (ADR-050):
```rust
pub fn compute_tag(payload_and_nonce: &[u8], key: &[u8; 16]) -> [u8; HMAC_TAG_SIZE] {
    let mut mac = HmacSha256::new_from_slice(key).expect(...);
    mac.update(payload_and_nonce);
    let result = mac.finalize().into_bytes();
    let mut tag = [0u8; HMAC_TAG_SIZE];
    tag.copy_from_slice(&result[..HMAC_TAG_SIZE]);  // 截断至 8 字节
    tag
}
```

**验证流程**:
```rust
pub fn verify(&self, key: &[u8; 16]) -> Result<(), SecureTdmError> {
    let mut msg = [0u8; 20];
    msg[..16].copy_from_slice(&self.beacon.to_bytes());
    msg[16..20].copy_from_slice(&self.nonce.to_le_bytes());
    let expected = Self::compute_tag(&msg, key);
    if self.hmac_tag == expected { Ok(()) } else { Err(...) }
}
```

### 3.5 重放保护实现

```rust
pub fn check(&self, nonce: u32) -> bool {
    if nonce == 0 && self.last_accepted == 0 && self.seen.is_empty() {
        return true;  // 第一个 nonce
    }
    if self.last_accepted >= self.window_size
        && nonce < self.last_accepted.saturating_sub(self.window_size) {
        return false;  // 太旧
    }
    !self.seen.contains(&nonce)  // 检查窗口内重复
}

pub fn accept(&mut self, nonce: u32) -> bool {
    if !self.check(nonce) { return false; }
    self.seen.push_back(nonce);
    if self.seen.len() > self.window_size as usize {
        self.seen.pop_front();
    }
    if nonce > self.last_accepted { self.last_accepted = nonce; }
    true
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
src/
├── lib.rs                    # crate 入口，公开 API
├── error.rs                  # ParseError 定义
├── csi_frame.rs              # CsiFrame, CsiMetadata, SubcarrierData
├── esp32_parser.rs           # Esp32CsiParser (ADR-018 解析)
├── bridge.rs                 # CsiFrame -> CsiData 转换
├── aggregator/
│   └── mod.rs                # Esp32Aggregator (UDP 接收)
├── bin/
│   └── aggregator.rs         # 聚合器 CLI 工具
└── esp32/
    ├── mod.rs                # 模块入口，公开 TDM/QUIC/安全类型
    ├── tdm.rs                # TdmSchedule, TdmCoordinator, SyncBeacon
    ├── quic_transport.rs     # QuicTransportHandle, SecurityMode
    └── secure_tdm.rs         # SecureTdmCoordinator, HMAC 认证
```

### 4.2 关键代码路径

| 功能 | 入口点 | 关键函数 |
|------|--------|----------|
| 单帧解析 | `esp32_parser.rs:57` | `Esp32CsiParser::parse_frame` |
| 流解析 | `esp32_parser.rs:210` | `Esp32CsiParser::parse_stream` |
| 幅度/相位转换 | `csi_frame.rs:30` | `CsiFrame::to_amplitude_phase` |
| Bridge 转换 | `bridge.rs:43` | `From<CsiFrame> for CsiData` |
| UDP 接收 | `aggregator/mod.rs:108` | `Esp32Aggregator::run` |
| 丢包检测 | `aggregator/mod.rs:58` | `NodeState::update` |
| TDM 调度创建 | `esp32/tdm.rs:173` | `TdmSchedule::uniform` |
| 周期开始 | `esp32/tdm.rs:432` | `TdmCoordinator::begin_cycle` |
| 时隙完成 | `esp32/tdm.rs:483` | `TdmCoordinator::complete_slot` |
| 安全周期 | `esp32/secure_tdm.rs:375` | `SecureTdmCoordinator::begin_secure_cycle` |
| 信标验证 | `esp32/secure_tdm.rs:426` | `SecureTdmCoordinator::verify_beacon` |
| HMAC 计算 | `esp32/secure_tdm.rs:256` | `AuthenticatedBeacon::compute_tag` |

### 4.3 测试覆盖

每个模块都包含内联测试 (`#[cfg(test)]`):

| 文件 | 测试数量 | 关键测试 |
|------|----------|----------|
| `csi_frame.rs` | 4 | 幅度相位转换、平均幅度、有效性检查 |
| `esp32_parser.rs` | 7 | 有效帧解析、数据不足、无效魔数、多帧流、垃圾数据恢复、多天线帧 |
| `bridge.rs` | 4 | 已知 I/Q 转换、多天线、SNR 计算、元数据保留 |
| `aggregator/mod.rs` | 6 | 有效帧接收、序列间隙跟踪、坏包处理、多节点、UDP 回环 |
| `esp32/tdm.rs` | 14 | 默认 4 节点调度、时序计算、空节点列表拒绝、过多节点拒绝、保护间隔验证、漂移计算、信标往返、协调器周期管理 |
| `esp32/quic_transport.rs` | 23 | 安全模式、配置验证、消息类型、帧消息往返、连接状态、传输统计、句柄生命周期 |
| `esp32/secure_tdm.rs` | 28 | 重放窗口、认证信标、HMAC 验证、篡改检测、重放拒绝、安全级别、双模式协调器、错误处理、安全测试 (ADR-050) |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖

```toml
[dependencies]
# CLI
clap = { version = "4.4", features = ["derive"] }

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
```

### 5.2 外部 crate 交互

| 依赖 | 用途 |
|------|------|
| `byteorder` | 小端字节序读取 (`ReadBytesExt`) |
| `chrono` | UTC 时间戳生成 |
| `hmac` + `sha2` | HMAC-SHA256 认证标签计算 |
| `midstreamer-quic` | QUIC 传输层 (工作区依赖) |
| `midstreamer-scheduler` | 实时 TDM 调度 (工作区依赖) |
| `tokio` | 异步运行时 |

### 5.3 调用方 (上游依赖)

根据代码搜索，以下 crate 可能使用 `wifi-densepose-hardware`:

- `wifi-densepose-sensing-server` - 感知服务器 (通过 `multistatic_bridge.rs` 处理节点状态)
- `wifi-densepose-signal` - 信号处理 (定义了另一组 `CsiData` 类型，位于 `csi_processor.rs`)

**注意**: `wifi-densepose-signal` 中定义了同名的 `CsiData` 结构体，但使用 `ndarray::Array2<f64>` 存储数据，与 `wifi-densepose-hardware` 中的 `Vec<f64>` 版本不同。`bridge.rs` 中的 `CsiData` 是一个简化版本，不依赖 `ndarray`。

### 5.4 被调用方 (下游依赖)

该 crate 是底层硬件抽象，主要被上层应用调用:
- `aggregator` 二进制工具 - 命令行 CSI 帧接收器
- 感知服务器 - 多节点数据融合

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 位置 | 严重程度 | 说明 |
|------|------|----------|------|
| **QUIC 模拟实现** | `quic_transport.rs:459` | 中 | `connect()` 方法目前只是模拟状态转换，未实际连接 `midstreamer-quic` |
| **默认测试密钥** | `secure_tdm.rs:61` | 高 | `DEFAULT_TEST_KEY` 硬编码在代码中，生产环境必须从安全存储加载 |
| **HMAC 截断** | `secure_tdm.rs:48` | 中 | 8 字节截断标签提供 64 位安全强度，对于高安全场景可能不足 |
| **UDP 丢包不处理** | `aggregator/mod.rs:134` | 低 | 通道发送错误被静默忽略 (`let _ = self.tx.try_send(frame)`) |
| **时区依赖** | `csi_frame.rs:187` | 低 | 使用 `Utc::now()` 生成时间戳，依赖系统时钟 |

### 6.2 边界条件

| 边界 | 限制 | 验证 |
|------|------|------|
| 最大节点数 | 16 (`MAX_NODES`) | `TdmSchedule::uniform` 检查 |
| 最大子载波数 | 256 (`MAX_SUBCARRIERS`) | `Esp32CsiParser::parse_frame` 检查 |
| 最大天线数 | 4 (`MAX_ANTENNAS`) | `Esp32CsiParser::parse_frame` 检查 |
| 重放窗口大小 | 16 (`REPLAY_WINDOW`) | `ReplayWindow::new` 参数 |
| 缓冲区大小 | 2048 bytes | `Esp32Aggregator::run` 接收缓冲区 |
| 通道容量 | 1024 (默认) | `AggregatorConfig::default` |

### 6.3 改进建议

#### 6.3.1 安全性改进

1. **生产密钥管理**:
   ```rust
   // 建议: 从环境变量或安全存储加载
   pub fn load_mesh_key() -> Result<[u8; 16], SecureTdmError> {
       // 实现 NVS 或密钥库集成
   }
   ```

2. **HMAC 标签长度可配置**:
   ```rust
   pub struct SecureTdmConfig {
       pub hmac_tag_size: usize,  // 8, 16, 或 32 (完整)
   }
   ```

3. **QUIC 实际集成**:
   - 完成 `midstreamer-quic` 的实际集成
   - 实现真正的握手和连接迁移

#### 6.3.2 性能改进

1. **零拷贝解析**:
   ```rust
   // 当前: 分配 Vec 存储子载波
   // 建议: 使用 &'a [SubcarrierData] 借用输入缓冲区
   pub struct CsiFrame<'a> {
       pub subcarriers: &'a [SubcarrierData],
   }
   ```

2. **批量帧处理**:
   ```rust
   pub fn parse_frames_batch(data: &[u8]) -> impl Iterator<Item = Result<CsiFrame, ParseError>> {
       // 返回迭代器避免中间 Vec 分配
   }
   ```

3. **SIMD 加速 I/Q 转换**:
   ```rust
   // 使用 packed_simd 或 std::simd 加速幅度/相位计算
   pub fn to_amplitude_phase_simd(&self) -> (Vec<f64>, Vec<f64>) { ... }
   ```

#### 6.3.3 可观测性改进

1. **指标导出**:
   ```rust
   pub struct AggregatorMetrics {
       pub frames_received: Counter,
       pub frames_dropped: Counter,
       pub parse_errors: Counter,
       pub bytes_received: Counter,
   }
   ```

2. **结构化日志**:
   ```rust
   tracing::info!(
       node_id = frame.metadata.node_id,
       sequence = frame.metadata.sequence,
       rssi = frame.metadata.rssi_dbm,
       "CSI frame received"
   );
   ```

#### 6.3.4 协议扩展

1. **动态带宽检测**:
   ```rust
   // 当前: 基于子载波数推断
   // 建议: 从 ESP32 固件显式传递带宽字段
   pub fn from_subcarriers_exact(n: usize) -> Option<Bandwidth> { ... }
   ```

2. **压缩支持**:
   ```rust
   pub enum FrameEncoding {
       Raw,           // 当前格式
       Delta,         // 增量编码
       Lz4,           // LZ4 压缩
   }
   ```

### 6.4 测试建议

1. **模糊测试**:
   ```rust
   // 使用 libfuzzer 或 cargo-fuzz
   fuzz_target!(|data: &[u8]| {
       let _ = Esp32CsiParser::parse_stream(data);
   });
   ```

2. **属性测试**:
   ```rust
   // 使用 proptest
   proptest! {
       #[test]
       fn parse_roundtrip(frame in arbitrary_csi_frame()) {
           let bytes = frame.to_bytes();
           let parsed = Esp32CsiParser::parse_frame(&bytes).unwrap();
           assert_eq!(frame, parsed.0);
       }
   }
   ```

3. **集成测试**:
   - 使用 `std::net::UdpSocket` 进行端到端 UDP 测试
   - 模拟 ESP32 固件行为进行协议一致性测试

---

## 7. 附录

### 7.1 ADR 引用映射

| ADR | 描述 | 实现文件 |
|-----|------|----------|
| ADR-018 | CSI 帧二进制格式 | `esp32_parser.rs` |
| ADR-029 | RuvSense TDM 调度 | `esp32/tdm.rs` |
| ADR-031 | RuView 多静态感知 | `esp32/tdm.rs` |
| ADR-032 | 安全传输协议 | `esp32/secure_tdm.rs` |
| ADR-032a | QUIC 传输 | `esp32/quic_transport.rs` |
| ADR-050 | HMAC-SHA256 替换 | `esp32/secure_tdm.rs` |

### 7.2 术语表

| 术语 | 说明 |
|------|------|
| CSI | Channel State Information - 信道状态信息 |
| TDM | Time-Division Multiplexing - 时分复用 |
| TDMA | Time-Division Multiple Access - 时分多址 |
| I/Q | In-phase / Quadrature - 同相/正交分量 |
| RSSI | Received Signal Strength Indicator - 接收信号强度指示 |
| NDP | Null Data Packet - 空数据包 (用于 CSI 采集) |
| HMAC | Hash-based Message Authentication Code - 基于哈希的消息认证码 |
| QUIC | Quick UDP Internet Connections - 基于 UDP 的多路复用安全传输 |
| PPM | Parts Per Million - 百万分之一 (时钟精度单位) |

---

*文档结束*
