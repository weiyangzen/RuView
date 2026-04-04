# Research Document: aggregator.rs

## File Information
- **Target File**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/bin/aggregator.rs`
- **Crate**: `wifi-densepose-hardware`
- **Workspace**: `rust-port/wifi-densepose-rs`
- **Lines of Code**: 75
- **Research Date**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位
`aggregator.rs` 是一个独立的 CLI 二进制程序（binary crate），作为 **ESP32 CSI 数据聚合器的参考实现**。它是 WiFi-DensePose 系统硬件抽象层（HAL）的一部分，负责从 ESP32/ESP32-S3 节点接收 WiFi CSI（Channel State Information）数据帧。

### 1.2 核心职责
1. **UDP 数据接收**：监听指定 UDP 端口，接收来自多个 ESP32 节点的 CSI 数据帧
2. **协议解析**：解析 ADR-018 二进制帧格式，提取 CSI 数据
3. **实时展示**：将解析后的 CSI 帧以人类可读的格式输出到 stdout
4. **调试支持**：通过 `--verbose` 模式提供原始数据包信息和解析错误详情

### 1.3 使用场景
- **开发调试**：工程师验证 ESP32 固件是否正确发送 CSI 数据
- **现场部署**：作为轻量级接收端，监控多节点 CSI 数据流
- **系统集成测试**：验证硬件抽象层（HAL）的端到端数据流

### 1.4 架构层级
根据 ADR-018 规范，该组件位于 **Layer 2（Aggregator Layer）**：
```
Layer 1 (Hardware): ESP32/ESP32-S3 节点 → UDP
Layer 2 (Aggregator): aggregator.rs ← 当前组件
Layer 3 (Bridge): CsiFrame → CsiData 转换
Layer 4+ (Pipeline): 检测/推理流水线
```

---

## 2. 功能点目的

### 2.1 命令行接口

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--bind` | String | `"0.0.0.0:5005"` | UDP 监听地址和端口 |
| `--verbose` / `-v` | bool | `false` | 启用详细输出模式 |

### 2.2 输出格式

**标准模式**（单行摘要）：
```
[node:<node_id> seq:<sequence>] sc=<subcarrier_count> rssi=<rssi_dbm> amp=<mean_amplitude>
```

**Verbose 模式**（额外输出到 stderr）：
```
[<bytes> bytes from <src_ip>]
  parse error: <error_details>
```

### 2.3 功能设计原则
1. **简单性**：单线程阻塞 I/O，无复杂异步逻辑
2. **容错性**：解析错误不中断程序，继续接收下一帧
3. **零拷贝**：直接使用 UDP 接收缓冲区解析，避免额外内存分配
4. **实时性**：每收到一帧立即输出，无批处理延迟

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主循环流程
```rust
// 1. 解析命令行参数
let cli = Cli::parse();

// 2. 绑定 UDP Socket
let socket = UdpSocket::bind(&cli.bind)?;

// 3. 分配接收缓冲区（2KB 固定大小）
let mut buf = [0u8; 2048];

// 4. 无限循环接收
loop {
    let (n, src) = socket.recv_from(&mut buf)?;
    
    // 5. 解析 CSI 帧
    match Esp32CsiParser::parse_frame(&buf[..n]) {
        Ok((frame, _consumed)) => {
            // 6. 计算统计信息并输出
            let mean_amp = frame.mean_amplitude();
            println!("[node:{} seq:{}] sc={} rssi={} amp={:.1}", ...);
        }
        Err(e) => {
            // 7. 静默丢弃或输出错误（verbose 模式）
            if cli.verbose { eprintln!("  parse error: {}", e); }
        }
    }
}
```

#### 3.1.2 缓冲区大小设计
- **2048 字节**：基于 ADR-018 最大帧大小计算
  - Header: 20 字节
  - Max I/Q data: 4 antennas × 256 subcarriers × 2 bytes = 2048 字节
  - Total max: 20 + 2048 = 2068 字节（略有溢出风险，实际 ESP32 通常使用 1-2 天线）

### 3.2 数据结构

#### 3.2.1 CLI 参数结构
```rust
#[derive(Parser)]
#[command(name = "aggregator", about = "Receive and display live CSI frames from ESP32 nodes")]
struct Cli {
    #[arg(long, default_value = "0.0.0.0:5005")]
    bind: String,
    
    #[arg(long, short)]
    verbose: bool,
}
```

#### 3.2.2 解析输出（CsiFrame）
```rust
pub struct CsiFrame {
    pub metadata: CsiMetadata,      // 帧元数据
    pub subcarriers: Vec<SubcarrierData>,  // I/Q 数据数组
}

pub struct CsiMetadata {
    pub timestamp: DateTime<Utc>,   // 接收时间戳
    pub node_id: u8,                // 节点标识 (0-255)
    pub n_antennas: u8,             // 天线数量
    pub n_subcarriers: u16,         // 子载波数量
    pub channel_freq_mhz: u32,      // 信道中心频率
    pub rssi_dbm: i8,               // 信号强度
    pub noise_floor_dbm: i8,        // 噪声基底
    pub bandwidth: Bandwidth,       // 带宽枚举
    pub antenna_config: AntennaConfig,  // MIMO 配置
    pub sequence: u32,              // 序列号（用于丢包检测）
}

pub struct SubcarrierData {
    pub i: i16,      // 同相分量
    pub q: i16,      // 正交分量
    pub index: i16,  // 子载波索引（负数表示低频侧）
}
```

### 3.3 协议解析（ADR-018）

#### 3.3.1 二进制帧格式
```
Offset  Size  Field                    Type
------  ----  -----                    ----
0       4     Magic                    u32 LE (0xC5110001)
4       1     Node ID                  u8
5       1     Number of antennas       u8
6       2     Number of subcarriers    u16 LE
8       4     Frequency MHz            u32 LE
12      4     Sequence number          u32 LE
16      1     RSSI                     i8
17      1     Noise floor              i8
18      2     Reserved                 u16
20      N×2   I/Q pairs                i8[i], i8[q]...
```

#### 3.3.2 解析器特性
- **魔数校验**：验证帧头魔数 `0xC5110001`
- **边界检查**：验证天线数（1-4）、子载波数（≤256）
- **长度校验**：确保缓冲区包含完整 I/Q 数据
- **流式解析支持**：`parse_stream()` 方法支持从连续字节流中解析多帧

### 3.4 命令执行

**编译运行**：
```bash
cargo run -p wifi-densepose-hardware --bin aggregator -- --bind 0.0.0.0:5005
```

**发布构建**：
```bash
cargo build -p wifi-densepose-hardware --bin aggregator --release
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前文件代码路径

| 行号 | 代码段 | 功能 |
|------|--------|------|
| 1-8 | 模块文档注释 | 使用说明和 ADR-018 引用 |
| 9-14 | use 语句 | 导入标准库、clap、Esp32CsiParser |
| 16-26 | Cli 结构体 | 命令行参数定义 |
| 28-37 | main() 开头 | 参数解析、UDP Socket 绑定 |
| 39-49 | 主循环 | recv_from 接收数据包 |
| 52-54 | verbose 输出 | 数据包大小和来源信息 |
| 56-73 | 解析与输出 | Esp32CsiParser::parse_frame 调用和结果处理 |

### 4.2 依赖文件引用

| 文件路径 | 与 aggregator.rs 的关系 |
|----------|------------------------|
| `src/lib.rs` | 库入口，导出 `Esp32CsiParser` 和 `CsiFrame` |
| `src/esp32_parser.rs` | **核心依赖**：`Esp32CsiParser::parse_frame()` 实现 ADR-018 解析 |
| `src/csi_frame.rs` | **核心依赖**：`CsiFrame` 和 `CsiMetadata` 数据结构定义 |
| `src/error.rs` | **核心依赖**：`ParseError` 错误类型定义 |
| `src/aggregator/mod.rs` | 相关功能：生产级 `Esp32Aggregator` 实现（带 mpsc 通道） |
| `src/bridge.rs` | 下游消费：`CsiFrame → CsiData` 转换（Layer 3） |
| `Cargo.toml` | 依赖配置：clap、byteorder、chrono、serde 等 |

### 4.3 调用关系图

```
aggregator.rs (bin)
    │
    ├──► Esp32CsiParser::parse_frame() ──┐
    │                                    │
    ├──► Cli::parse() [clap]             │
    │                                    │
    └──► UdpSocket [std::net]            ▼
                              esp32_parser.rs
                                   │
                                   ├──► CsiFrame::mean_amplitude()
                                   │
                                   ├──► CsiFrame::subcarrier_count()
                                   │
                                   └──► ParseError (error.rs)
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `clap` | 4.4 | 命令行参数解析（derive 特性） |
| `byteorder` | 1.5 | 小端字节序解析 |
| `chrono` | 0.4 | 时间戳处理（serde 特性） |
| `serde` | 1.0 | 序列化支持 |
| `thiserror` | 1.0 | 错误类型定义 |
| `hmac` | 0.12 | 加密（secure_tdm 使用） |
| `sha2` | 0.10 | SHA-256 哈希 |
| `midstreamer-quic` | 0.1.0 | QUIC 传输（workspace） |
| `midstreamer-scheduler` | 0.1.0 | 实时调度（workspace） |
| `tokio` | 1.35 | 异步运行时（workspace） |

### 5.2 标准库依赖

| 模块 | 用途 |
|------|------|
| `std::net::UdpSocket` | UDP 网络通信 |
| `std::process` | 进程退出码 |
| `std::io` | I/O 错误处理（间接） |

### 5.3 硬件交互

| 交互方 | 协议 | 数据格式 |
|--------|------|----------|
| ESP32/ESP32-S3 节点 | UDP/IP | ADR-018 二进制帧 |
| 网络栈 | BSD Socket | 原始字节流 |

### 5.4 与库模块的交互

**Esp32CsiParser 接口**：
```rust
impl Esp32CsiParser {
    /// 解析单帧，返回 (CsiFrame, consumed_bytes)
    pub fn parse_frame(data: &[u8]) -> Result<(CsiFrame, usize), ParseError>;
    
    /// 从流中解析多帧
    pub fn parse_stream(data: &[u8]) -> (Vec<CsiFrame>, usize);
}
```

**CsiFrame 接口**（聚合器使用的方法）：
```rust
impl CsiFrame {
    pub fn subcarrier_count(&self) -> usize;
    pub fn mean_amplitude(&self) -> f64;
    pub fn to_amplitude_phase(&self) -> (Vec<f64>, Vec<f64>);
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 缓冲区溢出风险
```rust
let mut buf = [0u8; 2048];  // 固定大小
```
- **风险**：最大 ADR-018 帧（4 天线 × 256 子载波）= 2068 字节 > 2048 字节
- **影响**：极端配置下可能截断数据，导致解析失败
- **建议**：将缓冲区增加到 4096 字节或动态计算最大帧大小

#### 6.1.2 无背压控制
- **风险**：`recv_from` 是阻塞调用，但解析和输出是同步的
- **影响**：高帧率场景下，stdout 可能成为瓶颈，导致 UDP 接收缓冲区溢出
- **建议**：考虑使用 mpsc 通道将接收和输出分离（如 `Esp32Aggregator` 实现）

#### 6.1.3 无序列号跟踪
- **风险**：aggregator.rs 不跟踪节点序列号，无法检测丢包
- **影响**：调试时难以区分网络丢包和解析失败
- **建议**：集成 `NodeState` 跟踪（参考 `src/aggregator/mod.rs`）

#### 6.1.4 错误静默丢弃
```rust
Err(_) => {
    if cli.verbose { eprintln!("  parse error: {}", e); }
}
```
- **风险**：非 verbose 模式下，所有解析错误完全静默
- **影响**：调试困难，无法感知数据质量问题
- **建议**：至少记录错误统计到 stderr

### 6.2 边界条件

| 边界条件 | 当前行为 | 评估 |
|----------|----------|------|
| 空 UDP 包（0 字节） | `InsufficientData` 错误 | ✅ 正确处理 |
| 无效魔数 | `InvalidMagic` 错误 | ✅ 正确处理 |
| 天线数 = 0 | `InvalidAntennaCount` 错误 | ✅ 正确处理 |
| 天线数 > 4 | `InvalidAntennaCount` 错误 | ✅ 正确处理 |
| 子载波数 > 256 | `InvalidSubcarrierCount` 错误 | ✅ 正确处理 |
| I/Q 数据不完整 | `InsufficientData` 错误 | ✅ 正确处理 |
| 负序列号环绕 | u32 环绕处理 | ⚠️ 依赖发送端行为 |

### 6.3 改进建议

#### 6.3.1 短期改进（保持简单性）

1. **增大缓冲区**（第 41 行）：
   ```rust
   let mut buf = [0u8; 4096];  // 覆盖最大可能帧
   ```

2. **添加基本统计**（主循环后）：
   ```rust
   // 在程序退出时（如 SIGINT 处理）输出统计
   eprintln!("Total frames: {}, Parse errors: {}", total, errors);
   ```

3. **支持 JSON 输出模式**：
   ```rust
   #[arg(long)]
   json: bool,  // 输出结构化 JSON 便于下游处理
   ```

#### 6.3.2 中期改进

1. **集成生产级聚合器**：
   - 使用 `Esp32Aggregator`（`src/aggregator/mod.rs`）替代裸 UDP Socket
   - 获得多节点状态跟踪、丢包检测、mpsc 通道解耦

2. **添加信号处理**：
   ```rust
   use ctrlc;
   ctrlc::set_handler(|| {
       // 输出最终统计并优雅退出
   })?;
   ```

3. **支持配置文件**：
   - 从文件读取多节点配置、过滤规则等

#### 6.3.3 长期架构演进

1. **异步化**：
   - 使用 `tokio::net::UdpSocket` 支持高并发
   - 与 `midstreamer-quic` 集成支持加密传输

2. **与 TDM 协调器集成**：
   - 结合 `SecureTdmCoordinator`（`src/esp32/secure_tdm.rs`）
   - 支持 ADR-032a 安全传输模式

3. **与 Pipeline 集成**：
   - 直接输出到 `CsiData`（通过 `bridge.rs`）
   - 支持实时推理流水线

### 6.4 测试覆盖

当前测试位于：
- `src/esp32_parser.rs`：解析器单元测试（lines 243-385）
- `src/aggregator/mod.rs`：聚合器集成测试（lines 153-276）
- `benches/transport_bench.rs`：性能基准测试

**aggregator.rs 本身无直接测试**（作为 binary crate），建议添加：
- 集成测试：启动 aggregator 进程，发送测试 UDP 包，验证输出格式
- 性能测试：高帧率压力测试

---

## 7. 相关 ADR 引用

| ADR | 描述 | 关联代码 |
|-----|------|----------|
| ADR-018 | CSI 帧格式规范 | `esp32_parser.rs` |
| ADR-029 | RuvSense TDM 调度 | `esp32/tdm.rs` |
| ADR-031 | RuView TDM 扩展 | `esp32/tdm.rs` |
| ADR-032a | QUIC 安全传输 | `esp32/quic_transport.rs`, `esp32/secure_tdm.rs` |
| ADR-050 | HMAC-SHA256 安全 | `esp32/secure_tdm.rs` |

---

## 8. 总结

`aggregator.rs` 是一个**简洁、专注的调试工具**，作为 WiFi-DensePose 硬件抽象层的入口点。它实现了：

- ✅ 简单的 UDP CSI 帧接收和展示
- ✅ ADR-018 协议解析集成
- ✅ 零依赖（除 clap 外仅使用标准库）
- ✅ 容错设计（错误不中断程序）

**局限性**：
- 缓冲区大小可能不足
- 无生产级功能（丢包检测、背压控制、加密）
- 仅适用于开发和调试场景

**生产环境建议**：使用 `Esp32Aggregator`（`src/aggregator/mod.rs`）替代，它提供了完整的节点状态跟踪、mpsc 通道和与 TDM 协调器的集成能力。
