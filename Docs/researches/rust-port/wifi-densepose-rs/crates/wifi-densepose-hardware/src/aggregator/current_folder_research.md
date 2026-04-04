# WiFi-DensePose Hardware Aggregator 研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/aggregator/`  
> **目标文件**: `mod.rs` (276 lines)  
> **执行器**: kimi (k2p5)  
> **研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与架构角色

`aggregator` 模块是 **ADR-018 Layer 2** 的实现，位于 WiFi-DensePose 硬件抽象层 (Hardware Abstraction Layer) 中，承担以下核心职责：

| 层级 | 组件 | 职责 |
|------|------|------|
| Layer 1 | ESP32 Firmware | 采集 CSI 数据并通过 UDP 发送 |
| **Layer 2** | **aggregator** | **接收多节点 UDP 数据包，解析 ADR-018 帧，追踪节点状态** |
| Layer 3 | bridge | 将 CsiFrame 转换为 CsiData 供检测流水线使用 |
| Layer 4 | Detection Pipeline | 姿态估计与推理 |

### 1.2 核心职责

1. **多节点 UDP 数据汇聚**: 监听单一 UDP 端口，接收来自多个 ESP32 节点的 CSI 帧
2. **ADR-018 协议解析**: 调用 `Esp32CsiParser` 解析二进制帧格式
3. **节点状态追踪**: 维护每个节点的序列号状态，检测丢包
4. **数据流桥接**: 通过 `mpsc` 通道将解析后的 `CsiFrame` 发送到下游处理模块
5. **容错处理**: 静默丢弃损坏的数据包（ADR-018 要求聚合器具有容错性）

### 1.3 设计哲学

根据模块文档注释和代码实现：

- **No mock data**: 只解析真实字节流，不生成合成数据
- **Tolerant aggregator**: 坏包静默丢弃，不 panic
- **Per-node tracking**: 独立追踪每个节点的序列号连续性
- **Channel-based flow**: 使用 `std::sync::mpsc::SyncSender` 实现生产者-消费者模式

---

## 2. 功能点目的

### 2.1 功能模块概览

```
┌─────────────────────────────────────────────────────────────────┐
│                     Esp32Aggregator                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ UDP Socket   │  │ NodeState    │  │ SyncSender<CsiFrame> │  │
│  │ (接收原始包)  │  │ (节点追踪)    │  │ (发送到下游)          │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│  handle_packet() → parse_frame() → update node state → send     │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 功能点详细说明

#### 2.2.1 UDP 数据接收 (`run` 方法)

- **目的**: 在专用线程中持续监听 UDP 端口
- **实现**: 阻塞式 `recv_from`，2048 字节缓冲区
- **特点**: 单线程设计，适合中等吞吐量的 CSI 数据采集

#### 2.2.2 数据包处理 (`handle_packet` 方法)

- **目的**: 解析单个 UDP 数据包，提取 CSI 帧
- **流程**:
  1. 调用 `Esp32CsiParser::parse_frame()` 解析 ADR-018 帧
  2. 提取 `node_id` 和 `sequence` 号
  3. 更新节点状态（检测序列号间隔）
  4. 通过 `try_send` 发送到通道（非阻塞）
- **容错**: 解析失败静默丢弃，不中断服务

#### 2.2.3 节点状态追踪 (`NodeState`)

- **目的**: 检测每个节点的丢包情况
- **追踪指标**:
  - `last_sequence`: 最后接收的序列号
  - `frames_received`: 接收帧总数
  - `frames_dropped`: 检测到的丢包数（序列号间隔）
- **序列号处理**: 使用 `wrapping_add` 处理回绕

#### 2.2.4 配置管理 (`AggregatorConfig`)

- **可配置项**:
  - `bind_addr`: 绑定地址（默认 `"0.0.0.0"`）
  - `port`: 监听端口（默认 `5005`）
  - `channel_capacity`: 通道容量（默认 `1024`）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 Esp32Aggregator

```rust
pub struct Esp32Aggregator {
    socket: UdpSocket,                          // UDP 监听套接字
    nodes: HashMap<u8, NodeState>,             // 节点状态表
    tx: SyncSender<CsiFrame>,                  // 帧发送通道
}
```

#### 3.1.2 NodeState

```rust
struct NodeState {
    last_sequence: u32,     // 最后序列号
    frames_received: u64,   // 接收计数
    frames_dropped: u64,    // 丢包计数
}
```

#### 3.1.3 AggregatorConfig

```rust
pub struct AggregatorConfig {
    pub bind_addr: String,      // 绑定地址
    pub port: u16,              // 监听端口
    pub channel_capacity: usize, // 通道容量
}
```

### 3.2 关键流程

#### 3.2.1 初始化流程

```rust
// 1. 解析地址
let addr: SocketAddr = format!("{}:{}", config.bind_addr, config.port).parse()?;

// 2. 绑定 UDP 套接字
let socket = UdpSocket::bind(addr)?;

// 3. 创建同步通道
let (tx, rx) = mpsc::sync_channel(config.channel_capacity);

// 4. 返回聚合器和接收端
Ok((Esp32Aggregator { socket, nodes: HashMap::new(), tx }, rx))
```

#### 3.2.2 数据包处理流程

```rust
pub fn handle_packet(&mut self, data: &[u8]) {
    match Esp32CsiParser::parse_frame(data) {
        Ok((frame, _consumed)) => {
            let node_id = frame.metadata.node_id;
            let seq = frame.metadata.sequence;

            // 更新节点状态
            match self.nodes.get_mut(&node_id) {
                Some(state) => { state.update(seq); }
                None => { self.nodes.insert(node_id, NodeState::new(seq)); }
            }

            // 发送到通道（忽略发送错误）
            let _ = self.tx.try_send(frame);
        }
        Err(_) => { /* 静默丢弃 */ }
    }
}
```

#### 3.2.3 序列号间隔检测

```rust
fn update(&mut self, sequence: u32) -> u32 {
    self.frames_received += 1;
    let expected = self.last_sequence.wrapping_add(1);
    let gap = if sequence > expected {
        sequence - expected  // 计算间隔
    } else {
        0
    };
    self.frames_dropped += gap as u64;
    self.last_sequence = sequence;
    gap
}
```

### 3.3 协议与格式

#### 3.3.1 ADR-018 二进制帧格式

由 `esp32_parser.rs` 解析，aggregator 依赖此格式：

```
Offset  Size  Field
------  ----  -----
0       4     Magic: 0xC5110001 (LE u32)
4       1     Node ID (u8)
5       1     Number of antennas (u8)
6       2     Number of subcarriers (LE u16)
8       4     Frequency MHz (LE u32)
12      4     Sequence number (LE u32)
16      1     RSSI (i8)
17      1     Noise floor (i8)
18      2     Reserved
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)
```

### 3.4 命令与接口

#### 3.4.1 公共 API

| 方法 | 签名 | 用途 |
|------|------|------|
| `new` | `fn new(config: &AggregatorConfig) -> io::Result<(Self, Receiver<CsiFrame>)>` | 创建聚合器 |
| `from_socket` | `fn from_socket(socket: UdpSocket, tx: SyncSender<CsiFrame>) -> Self` | 从现有套接字创建（测试用） |
| `run` | `fn run(&mut self) -> io::Result<()>` | 启动阻塞接收循环 |
| `handle_packet` | `fn handle_packet(&mut self, data: &[u8])` | 处理单个数据包 |
| `drops_for_node` | `fn drops_for_node(&self, node_id: u8) -> u64` | 查询节点丢包数 |
| `node_count` | `fn node_count(&self) -> usize` | 获取追踪节点数 |

#### 3.4.2 CLI 工具

`bin/aggregator.rs` 提供独立可执行文件：

```bash
cargo run -p wifi-densepose-hardware --bin aggregator -- --bind 0.0.0.0:5005
```

参数：
- `--bind`: 绑定地址端口（默认 `0.0.0.0:5005`）
- `--verbose`/`-v`: 打印原始十六进制和解析错误

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `aggregator/mod.rs` | 276 | 聚合器核心实现 |
| `bin/aggregator.rs` | 75 | CLI 工具入口 |

### 4.2 依赖文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `csi_frame.rs` | 211 | `CsiFrame`, `CsiMetadata`, `SubcarrierData` 定义 |
| `esp32_parser.rs` | 385 | `Esp32CsiParser` ADR-018 解析器 |
| `bridge.rs` | 169 | `CsiFrame` → `CsiData` 转换 |
| `error.rs` | 54 | `ParseError` 错误类型 |
| `lib.rs` | 47 | 模块导出和 crate 根 |

### 4.3 相关 ESP32 协议模块

| 文件 | 行数 | 职责 |
|------|------|------|
| `esp32/mod.rs` | 31 | ESP32 模块聚合导出 |
| `esp32/tdm.rs` | 814 | TDM 调度协议 (ADR-029/031) |
| `esp32/quic_transport.rs` | 856 | QUIC 传输层 (ADR-032a) |
| `esp32/secure_tdm.rs` | 1087 | 安全 TDM 协议 (ADR-032a) |

### 4.4 测试与基准

| 文件 | 行数 | 职责 |
|------|------|------|
| `benches/transport_bench.rs` | 196 | 传输层性能基准测试 |

### 4.5 关键代码路径

#### 4.5.1 正常数据流路径

```
Esp32Aggregator::run()
  └─ socket.recv_from() → [u8; 2048]
       └─ handle_packet()
            └─ Esp32CsiParser::parse_frame()
                 └─ 解析 ADR-018 → CsiFrame
            └─ nodes.get_mut() / insert()
                 └─ NodeState::update() → 检测序列号间隔
            └─ tx.try_send(CsiFrame) → Receiver
```

#### 4.5.2 错误处理路径

```
Esp32CsiParser::parse_frame() → Err(ParseError)
  └─ handle_packet() → 静默丢弃（无日志）

tx.try_send() → Err(SendError)
  └─ 忽略（接收端可能已关闭）
```

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖

#### 5.1.1 内部依赖

```rust
use crate::csi_frame::CsiFrame;
use crate::esp32_parser::Esp32CsiParser;
```

#### 5.1.2 标准库依赖

```rust
use std::collections::HashMap;
use std::io;
use std::net::{SocketAddr, UdpSocket};
use std::sync::mpsc::{self, SyncSender, Receiver};
```

### 5.2 Cargo.toml 依赖

```toml
[dependencies]
clap = { version = "4.4", features = ["derive"] }  # CLI 解析
byteorder = "1.5"                                    # 字节序解析
chrono = { version = "0.4", features = ["serde"] }  # 时间戳
serde = { version = "1.0", features = ["derive"] }  # 序列化
thiserror = "1.0"                                    # 错误处理
tracing = "0.1"                                      # 日志
```

### 5.3 外部交互

#### 5.3.1 上游（调用方）

- **CLI 工具** (`bin/aggregator.rs`): 直接使用 `Esp32CsiParser`
- **检测流水线**: 通过 `Receiver<CsiFrame>` 接收数据
- **TDM Coordinator** (`esp32/tdm.rs`): 可能通过 aggregator 接收 CSI 帧

#### 5.3.2 下游（被调用方）

- **ESP32 节点**: 通过 UDP 发送 ADR-018 帧
- **Bridge 模块** (`bridge.rs`): 消费 `CsiFrame` 转换为 `CsiData`

#### 5.3.3 交互图

```
┌──────────────┐     UDP      ┌─────────────────┐     mpsc     ┌─────────────┐
│ ESP32 Nodes  │ ───────────→ │  Esp32Aggregator │ ───────────→ │   Bridge    │
│ (Firmware)   │  ADR-018     │   (aggregator/)  │   CsiFrame   │  (bridge.rs) │
└──────────────┘              └─────────────────┘              └─────────────┘
                                       ↑
                                       │
                              ┌────────┴────────┐
                              │   CLI Tool      │
                              │ (bin/aggregator)│
                              └─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 静默丢包无日志

**问题**: `handle_packet` 中解析失败和发送失败都是静默忽略

```rust
Err(_) => {
    // Bad packet — silently drop (per ADR-018: aggregator is tolerant)
}
```

**影响**: 难以诊断网络问题或协议版本不匹配

#### 6.1.2 单线程接收瓶颈

**问题**: `run()` 方法是纯阻塞单线程

```rust
pub fn run(&mut self) -> io::Result<()> {
    let mut buf = [0u8; 2048];
    loop {
        let (n, _src) = self.socket.recv_from(&mut buf)?;
        self.handle_packet(&buf[..n]);
    }
}
```

**影响**: 高频场景下可能成为瓶颈

#### 6.1.3 无背压机制

**问题**: `try_send` 失败即丢弃，无重试或阻塞机制

```rust
let _ = self.tx.try_send(frame);  // 失败即丢弃
```

**影响**: 下游处理慢时可能导致数据丢失

#### 6.1.4 2048 字节缓冲区限制

**问题**: 固定大小缓冲区，大帧可能被截断

```rust
let mut buf = [0u8; 2048];  // 固定大小
```

**计算**: 最大支持帧 = 20字节头 + (4天线 * 256子载符 * 2字节) = 2068字节 > 2048

### 6.2 边界条件

| 边界条件 | 当前行为 | 评估 |
|----------|----------|------|
| 序列号回绕 | 使用 `wrapping_add` 正确处理 | ✅ 正确 |
| 空数据包 | `parse_frame` 返回 `InsufficientData` | ✅ 正确处理 |
| 无效 Magic | 返回 `InvalidMagic`，aggregator 静默丢弃 | ✅ 符合 ADR-018 |
| 通道满 | `try_send` 失败，帧丢弃 | ⚠️ 可能丢数据 |
| 新节点加入 | 自动创建 `NodeState` | ✅ 动态支持 |
| 节点离线 | 状态保留在 `nodes` HashMap 中 | ⚠️ 内存泄漏风险 |

### 6.3 改进建议

#### 6.3.1 增加可观测性

```rust
// 建议：添加 tracing 日志
use tracing::{debug, warn};

Err(e) => {
    warn!(error = %e, "Failed to parse CSI frame");
}
```

#### 6.3.2 缓冲区动态化

```rust
// 建议：根据配置动态分配或使用 Vec
let mut buf = vec![0u8; self.config.max_packet_size];
```

#### 6.3.3 添加背压选项

```rust
// 建议：支持阻塞发送配置
pub enum SendMode {
    NonBlocking,  // 当前行为
    Blocking,     // 阻塞等待
    DropOldest,   // 丢弃最旧帧
}
```

#### 6.3.4 节点状态清理

```rust
// 建议：添加节点超时清理机制
pub fn cleanup_stale_nodes(&mut self, timeout: Duration) {
    // 移除超时的节点状态
}
```

#### 6.3.5 多线程接收

```rust
// 建议：使用 tokio 或 async 支持高并发
pub async fn run_async(&mut self) -> io::Result<()> {
    // async/await 实现
}
```

#### 6.3.6 与 TDM 协议集成

当前 aggregator 是独立的 UDP 接收器，建议与 `esp32/tdm.rs` 中的 `TdmCoordinator` 深度集成：

- 利用 TDM 的时隙信息预测帧到达时间
- 结合 `SecureTdmCoordinator` 进行帧认证
- 使用 `ReplayWindow` 防止重放攻击

### 6.4 测试覆盖分析

当前测试（`mod.rs` 内置测试）：

| 测试 | 覆盖场景 |
|------|----------|
| `test_aggregator_receives_valid_frame` | 正常接收 |
| `test_aggregator_tracks_sequence_gaps` | 序列号间隔检测 |
| `test_aggregator_handles_bad_packet` | 坏包处理 |
| `test_aggregator_multi_node` | 多节点支持 |
| `test_aggregator_loopback_udp` | UDP 回环测试 |

**缺失测试**:
- 高负载压力测试
- 序列号回绕测试
- 大帧（>2048字节）处理
- 通道满时的行为
- 长时间运行的内存稳定性

---

## 7. 总结

`aggregator` 模块是 WiFi-DensePose 硬件层的关键组件，实现了 ADR-018 Layer 2 的 UDP 汇聚功能。其设计简洁、容错性强，适合中等规模的 CSI 数据采集场景。

**核心优势**:
- 简洁的 API 设计
- 完善的节点状态追踪
- 与下游模块解耦（通道通信）
- 内置单元测试

**主要局限**:
- 单线程阻塞模型
- 缺乏可观测性（无日志）
- 固定缓冲区大小
- 无节点状态清理机制

**演进方向**:
- 与 TDM/SecureTDM 协议深度集成
- 异步化改造支持高并发
- 增加监控和可观测性
