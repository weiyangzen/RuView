# wifi-densepose-hardware Cargo.toml 研究文档

**研究目标**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/Cargo.toml`  
**研究范围**: 代码、配置、测试、脚本及实现上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-hardware` 是 WiFi-DensePose Rust 移植项目的**硬件接口抽象层**，负责处理来自多种 WiFi CSI (Channel State Information) 传感器的原始数据。该 crate 在整个系统架构中处于**数据输入层**（ADR-018 Layer 2/3），连接物理硬件与上层信号处理管道。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **CSI 数据解析** | 解析 ESP32/ESP32-S3 等硬件通过 UDP 传输的 ADR-018 二进制 CSI 帧 |
| **多节点聚合** | 接收并管理多个 ESP32 节点的 CSI 数据流，检测丢包和序列间隙 |
| **协议传输** | 实现 TDM (Time-Division Multiplexed) 时分复用感知调度协议 |
| **安全传输** | 支持 QUIC + TLS 1.3 和手动加密两种安全模式 |
| **数据桥接** | 将硬件相关的 `CsiFrame` 转换为检测管道使用的 `CsiData` |

### 1.3 设计原则

根据 `src/lib.rs` 中的设计文档，该 crate 遵循以下原则：

1. **无 Mock 数据**: 所有解析器要么解析真实字节，要么返回明确的错误
2. **编译时无硬件依赖**: 解析基于字节缓冲区，不通过 FFI 调用 ESP-IDF 或内核模块
3. **确定性**: 相同的输入字节总是产生相同的解析输出

---

## 2. 功能点目的

### 2.1 Feature Flags 设计

```toml
[features]
default = ["std"]
std = []
# Enable ESP32 serial parsing (no actual ESP-IDF dependency; parses streamed bytes)
esp32 = []
# Enable Intel 5300 CSI Tool log parsing
intel5300 = []
# Enable Linux WiFi interface for commodity sensing (ADR-013)
linux-wifi = []
```

| Feature | 目的 | 当前状态 |
|---------|------|----------|
| `std` | 标准库支持，默认启用 | 活跃 |
| `esp32` | ESP32 CSI 数据解析支持 | 活跃（主要功能） |
| `intel5300` | Intel 5300 CSI Tool 日志解析 | 预留，待实现 |
| `linux-wifi` | Linux WiFi 接口商品感知 (ADR-013) | 预留，待实现 |

### 2.2 主要功能模块

#### 2.2.1 ESP32 CSI 解析器 (`esp32_parser.rs`)

- **目的**: 解析 ADR-018 二进制格式的 CSI 帧
- **输入**: UDP 字节流
- **输出**: `CsiFrame` 结构体
- **关键特性**:
  - Magic 字节验证 (`0xC5110001`)
  - I/Q 数据解析（支持多天线）
  - 流式解析支持（自动重新同步）
  - 严格的边界检查

#### 2.2.2 UDP 聚合器 (`aggregator/mod.rs`)

- **目的**: 接收多个 ESP32 节点的 CSI 帧
- **功能**:
  - UDP 套接字监听
  - 每节点状态跟踪（序列号、丢包统计）
  - 通过 `mpsc` 通道转发解析后的帧
  - 容忍坏包（静默丢弃）

#### 2.2.3 TDM 协议 (`esp32/tdm.rs`)

- **目的**: 实现多静态 WiFi 感知的时分复用调度
- **核心概念**:
  - 每个节点在分配的时隙中发送 NDP 帧
  - 其他节点在同一时隙接收
  - 每周期产生 N*(N-1) 个双静态 CSI 链路
- **默认配置**: 4 节点，20Hz 更新率，50ms 周期

#### 2.2.4 安全 TDM (`esp32/secure_tdm.rs`)

- **目的**: 为 TDM 协议提供认证传输
- **双模式支持**:
  - **QUIC 模式**: TLS 1.3 加密，内置重放保护
  - **手动加密模式**: HMAC-SHA256 + 重放窗口，适用于资源受限的 ESP32-S3

#### 2.2.5 QUIC 传输 (`esp32/quic_transport.rs`)

- **目的**: 为聚合器级节点提供基于 QUIC 的传输
- **流映射**:
  - Stream 0: 同步信标（最高优先级）
  - Stream 1: CSI 帧（高优先级）
  - Stream 2: 控制平面（普通优先级）

#### 2.2.6 数据桥接 (`bridge.rs`)

- **目的**: 将 `CsiFrame` 转换为检测管道使用的 `CsiData`
- **转换内容**:
  - I/Q 数据 → 幅度/相位向量
  - 时间戳格式转换
  - 元数据传递

---

## 3. 具体技术实现

### 3.1 ADR-018 二进制帧格式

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

### 3.2 关键数据结构

#### 3.2.1 CsiFrame (`csi_frame.rs`)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiFrame {
    pub metadata: CsiMetadata,
    pub subcarriers: Vec<SubcarrierData>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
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
```

#### 3.2.2 TDM 调度 (`esp32/tdm.rs`)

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
```

#### 3.2.3 安全模式枚举 (`esp32/quic_transport.rs`)

```rust
pub enum SecurityMode {
    ManualCrypto,   // UDP + HMAC/SipHash
    QuicTransport,  // QUIC + TLS 1.3
}
```

### 3.3 关键流程

#### 3.3.1 CSI 帧解析流程

```
UDP 字节流 → Esp32CsiParser::parse_frame()
    ↓
Magic 验证 (0xC5110001)
    ↓
头部解析 (node_id, n_antennas, n_subcarriers, ...)
    ↓
I/Q 数据解析 (n_antennas * n_subcarriers * 2 bytes)
    ↓
带宽推断 (基于子载波数量)
    ↓
CsiFrame 构造
```

#### 3.3.2 TDM 周期流程

```
Coordinator::begin_cycle()
    ↓
生成 SyncBeacon (含漂移校正)
    ↓
广播信标到所有节点
    ↓
对每个时隙:
    - 指定节点 TX
    - 其他节点 RX 并提取 CSI
    ↓
Coordinator::complete_slot()
    ↓
处理窗口 (数据融合)
    ↓
周期完成
```

#### 3.3.3 安全信标生成流程 (手动加密模式)

```
begin_secure_cycle()
    ↓
生成基础 SyncBeacon (16 bytes)
    ↓
添加 nonce (4 bytes, 单调递增)
    ↓
计算 HMAC-SHA256 (取前 8 bytes)
    ↓
AuthenticatedBeacon (28 bytes total)
    ↓
通过 UDP 发送
```

### 3.4 安全机制

#### 3.4.1 HMAC-SHA256 认证

```rust
// 使用 hmac + sha2 crates
type HmacSha256 = Hmac<Sha256>;
const HMAC_TAG_SIZE: usize = 8;

pub fn compute_tag(payload_and_nonce: &[u8], key: &[u8; 16]) -> [u8; HMAC_TAG_SIZE] {
    let mut mac = HmacSha256::new_from_slice(key).expect("HMAC accepts any key length");
    mac.update(payload_and_nonce);
    let result = mac.finalize().into_bytes();
    let mut tag = [0u8; HMAC_TAG_SIZE];
    tag.copy_from_slice(&result[..HMAC_TAG_SIZE]);
    tag
}
```

#### 3.4.2 重放保护

```rust
pub struct ReplayWindow {
    last_accepted: u32,
    window_size: u32,
    seen: VecDeque<u32>,
}

pub fn accept(&mut self, nonce: u32) -> bool {
    if !self.check(nonce) { return false; }
    self.seen.push_back(nonce);
    if self.seen.len() > self.window_size as usize { self.seen.pop_front(); }
    if nonce > self.last_accepted { self.last_accepted = nonce; }
    true
}
```

### 3.5 错误处理

```rust
#[derive(Debug, Error)]
pub enum ParseError {
    #[error("Insufficient data: need {needed} bytes, got {got}")]
    InsufficientData { needed: usize, got: usize },
    
    #[error("Invalid magic: expected {expected:#06x}, got {got:#06x}")]
    InvalidMagic { expected: u32, got: u32 },
    
    #[error("Invalid subcarrier count: {count} (max {max})")]
    InvalidSubcarrierCount { count: usize, max: usize },
    
    #[error("I/Q data length mismatch: expected {expected}, got {got}")]
    IqLengthMismatch { expected: usize, got: usize },
    
    #[error("Invalid RSSI value: {value} dBm (expected -100..0)")]
    InvalidRssi { value: i32 },
    
    #[error("Invalid antenna count: {count} (expected 1-4)")]
    InvalidAntennaCount { count: u8 },
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/
├── Cargo.toml                      # 包配置（研究目标）
├── src/
│   ├── lib.rs                      # 库入口，模块声明，公共导出
│   ├── error.rs                    # ParseError 定义
│   ├── csi_frame.rs                # CsiFrame, CsiMetadata, SubcarrierData
│   ├── esp32_parser.rs             # ESP32 CSI 解析器 (ADR-018)
│   ├── bridge.rs                   # CsiFrame → CsiData 桥接
│   ├── aggregator/
│   │   └── mod.rs                  # UDP 聚合器实现
│   ├── esp32/
│   │   ├── mod.rs                  # ESP32 模块入口
│   │   ├── tdm.rs                  # TDM 调度协议
│   │   ├── quic_transport.rs       # QUIC 传输层
│   │   └── secure_tdm.rs           # 安全 TDM 协议
│   └── bin/
│       └── aggregator.rs           # CLI 聚合器工具
└── benches/
    └── transport_bench.rs          # 传输层基准测试
```

### 4.2 关键代码路径

| 功能 | 入口点 | 关键文件 |
|------|--------|----------|
| CSI 帧解析 | `Esp32CsiParser::parse_frame()` | `src/esp32_parser.rs` |
| UDP 接收 | `Esp32Aggregator::run()` | `src/aggregator/mod.rs` |
| TDM 调度 | `TdmCoordinator::begin_cycle()` | `src/esp32/tdm.rs` |
| 安全信标 | `SecureTdmCoordinator::begin_secure_cycle()` | `src/esp32/secure_tdm.rs` |
| 数据转换 | `CsiData::from(CsiFrame)` | `src/bridge.rs` |
| CLI 工具 | `main()` | `src/bin/aggregator.rs` |

### 4.3 测试覆盖

| 测试类型 | 位置 | 覆盖率 |
|----------|------|--------|
| 单元测试 | 各模块 `#[cfg(test)]` | 高 |
| 基准测试 | `benches/transport_bench.rs` | 传输性能对比 |
| 集成测试 | 各模块测试用例 | 中 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖 (Cargo.toml)

```toml
[dependencies]
clap = { version = "4.4", features = ["derive"] }      # CLI 参数解析
hmac = "0.12"                                            # HMAC 认证
sha2 = "0.10"                                            # SHA-256 哈希
byteorder = "1.5"                                        # 字节序处理
chrono = { version = "0.4", features = ["serde"] }       # 时间处理
thiserror = "1.0"                                        # 错误处理
tracing = "0.1"                                          # 日志追踪
serde = { version = "1.0", features = ["derive"] }       # 序列化
serde_json = "1.0"                                       # JSON 序列化
midstreamer-quic = { workspace = true }                  # QUIC 传输
midstreamer-scheduler = { workspace = true }             # 实时调度
tokio = { workspace = true }                             # 异步运行时
```

### 5.2 工作空间依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `midstreamer-quic` | 0.1.0 | QUIC 传输协议 |
| `midstreamer-scheduler` | 0.1.0 | 实时 TDM 调度 |
| `tokio` | 1.35 | 异步运行时 |

### 5.3 外部交互

```
┌─────────────────────────────────────────────────────────────┐
│                    外部系统交互图                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ESP32/ESP32-S3 节点                                       │
│        │                                                    │
│        │ UDP (ADR-018 CSI 帧)                               │
│        ▼                                                    │
│   ┌─────────────────┐                                       │
│   │ Esp32Aggregator │  ◄── UDP 接收                         │
│   └────────┬────────┘                                       │
│            │                                                │
│            ▼                                                │
│   ┌─────────────────┐                                       │
│   │ Esp32CsiParser  │  ◄── 二进制解析                        │
│   └────────┬────────┘                                       │
│            │                                                │
│            ▼                                                │
│   ┌─────────────────┐                                       │
│   │   CsiFrame      │  ◄── 硬件抽象                          │
│   └────────┬────────┘                                       │
│            │                                                │
│            ▼                                                │
│   ┌─────────────────┐                                       │
│   │  CsiData (Bridge)│  ◄── 管道数据                         │
│   └────────┬────────┘                                       │
│            │                                                │
│            ▼                                                │
│   wifi-densepose-signal (信号处理层)                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 下游消费者

根据 `Cargo.toml` 中的工作空间配置，`wifi-densepose-hardware` 被以下 crate 依赖：

- `wifi-densepose-signal`: 信号处理层，消费 `CsiData`
- `wifi-densepose-nn`: 神经网络推理层
- `wifi-densepose-api`: API 服务层
- `wifi-densepose-cli`: 命令行工具

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **测试密钥硬编码** | 高 | `DEFAULT_TEST_KEY` 在 `secure_tdm.rs` 中硬编码，生产环境需替换 |
| **QUIC 实现为桩代码** | 中 | `quic_transport.rs` 中的连接逻辑为模拟实现，未集成真实 QUIC 库 |
| **Intel 5300 未实现** | 低 | `intel5300` feature 已定义但无实际代码 |
| **Linux WiFi 未实现** | 低 | `linux-wifi` feature 已定义但无实际代码 |
| **单线程聚合器** | 中 | `Esp32Aggregator` 使用阻塞 UDP 接收，可能成为瓶颈 |

### 6.2 边界条件

| 边界 | 限制 | 验证 |
|------|------|------|
| 最大节点数 | 16 (TDM) | `MAX_NODES = 16` |
| 最大子载波数 | 256 | `MAX_SUBCARRIERS = 256` |
| 最大天线数 | 4 | `MAX_ANTENNAS = 4` |
| 重放窗口大小 | 16 | `REPLAY_WINDOW = 16` |
| HMAC 标签大小 | 8 bytes | `HMAC_TAG_SIZE = 8` |
| 缓冲区大小 | 2048 bytes | `buf = [0u8; 2048]` |

### 6.3 改进建议

#### 6.3.1 安全改进

1. **移除硬编码密钥**
   ```rust
   // 当前
   const DEFAULT_TEST_KEY: [u8; 16] = [...];
   
   // 建议: 从环境变量或安全存储加载
   pub fn load_mesh_key() -> Result<[u8; 16], SecureTdmError> {
       // 从 NVS / 密钥存储加载
   }
   ```

2. **实现完整的 QUIC 集成**
   - 当前 `quic_transport.rs` 为状态机模拟
   - 需集成 `midstreamer-quic` 实际连接逻辑

#### 6.3.2 性能改进

1. **异步聚合器**
   ```rust
   // 当前: 阻塞接收
   pub fn run(&mut self) -> io::Result<()> { ... }
   
   // 建议: Tokio 异步
   pub async fn run_async(&mut self) -> io::Result<()> { ... }
   ```

2. **零拷贝解析**
   - 当前 I/Q 数据解析涉及多次内存拷贝
   - 可考虑使用 `bytes` crate 实现零拷贝

#### 6.3.3 功能扩展

1. **Intel 5300 CSI Tool 支持**
   - 实现 `intel5300_parser.rs`
   - 支持 `.dat` 日志文件解析

2. **Linux WiFi 接口支持 (ADR-013)**
   - 使用 `nl80211` 或 `ioctl` 接口
   - 支持商品级 WiFi 芯片 CSI 提取

3. **配置热重载**
   - 当前配置为编译时确定
   - 支持运行时配置更新

#### 6.3.4 可观测性改进

1. **指标导出**
   - 添加 Prometheus 指标支持
   - 导出丢包率、延迟、CSI 帧率等

2. **结构化日志**
   - 当前使用 `tracing` 基础功能
   - 添加 span 和结构化字段

### 6.4 技术债务

| 项目 | 位置 | 建议 |
|------|------|------|
| QUIC 桩代码 | `quic_transport.rs:459-469` | 实现真实连接逻辑 |
| 测试密钥 | `secure_tdm.rs:61-64` | 生产环境密钥管理 |
| 硬编码缓冲区 | `aggregator/mod.rs:109` | 配置化缓冲区大小 |
| 静默丢包 | `aggregator/mod.rs:136-138` | 可选的丢包日志 |

---

## 7. 总结

`wifi-densepose-hardware` crate 是 WiFi-DensePose Rust 项目的核心硬件抽象层，实现了：

1. **完整的 ESP32 CSI 数据解析** (ADR-018)
2. **多节点 UDP 聚合** 与丢包检测
3. **TDM 时分复用协议** 支持多静态感知
4. **双模式安全传输** (QUIC / 手动加密)
5. **数据桥接** 到上层信号处理管道

该 crate 设计良好，遵循 Rust 最佳实践，测试覆盖率高。主要风险在于生产环境安全密钥管理和 QUIC 传输的完整实现。
