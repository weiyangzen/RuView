# 研究文档: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/aggregator/mod.rs`

> **研究范围**: 本文档专注于分析 `aggregator/mod.rs` 模块及其直接依赖关系，包括调用方、被调用方、配置、测试和脚本。不包含 README 或一般性文档内容。
> 
> **执行器**: kimi (k2p5)  
> **研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`aggregator/mod.rs` 是 **ADR-018 Layer 2** 的实现核心，负责从多个 ESP32 节点接收 WiFi CSI（Channel State Information）数据帧，进行初步解析和状态跟踪，然后将解析后的数据转发到上层处理管道。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **UDP 数据接收** | 绑定 UDP socket，监听来自 ESP32 节点的 CSI 数据包（默认端口 5005） |
| **帧解析委托** | 将原始字节流委托给 `Esp32CsiParser` 进行 ADR-018 格式解析 |
| **多节点状态跟踪** | 维护每个节点的序列号状态，检测丢包（sequence gaps） |
| **数据转发** | 通过 `mpsc` 同步通道将解析后的 `CsiFrame` 发送到下游处理模块 |
| **容错处理** | 静默丢弃格式错误的数据包（ADR-018 要求 aggregator 具备容错性） |

### 1.3 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 4: 处理管道 (sensing-server, detection pipeline)      │
│         - 接收 CsiFrame 进行姿态检测/生命体征监测              │
├─────────────────────────────────────────────────────────────┤
│  Layer 3: Bridge (bridge.rs)                                 │
│         - CsiFrame → CsiData 转换                           │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: Aggregator (aggregator/mod.rs)  ◄── 本模块         │
│         - UDP 接收、多节点聚合、序列号跟踪                     │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: Parser (esp32_parser.rs)                           │
│         - ADR-018 二进制帧解析                                │
├─────────────────────────────────────────────────────────────┤
│  Layer 0: ESP32 固件                                         │
│         - CSI 数据采集和 UDP 发送                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能清单

| 功能点 | 目的 | 实现位置 |
|--------|------|----------|
| `AggregatorConfig` | 配置聚合器的绑定地址、端口和通道容量 | 第 17-35 行 |
| `NodeState` | 跟踪单个节点的接收状态（序列号、丢包计数） | 第 37-70 行 |
| `Esp32Aggregator::new()` | 创建聚合器，绑定 UDP socket，创建 mpsc 通道 | 第 81-96 行 |
| `Esp32Aggregator::from_socket()` | 从现有 socket 创建聚合器（用于测试） | 第 99-105 行 |
| `Esp32Aggregator::run()` | 阻塞式接收循环，持续读取 UDP 数据包 | 第 108-114 行 |
| `Esp32Aggregator::handle_packet()` | 处理单个数据包：解析、跟踪、转发 | 第 117-140 行 |
| `Esp32Aggregator::drops_for_node()` | 查询指定节点的丢包数 | 第 143-145 行 |
| `Esp32Aggregator::node_count()` | 获取当前跟踪的节点数量 | 第 148-150 行 |

### 2.2 关键设计决策

1. **静默丢弃错误包**（第 136-138 行）：ADR-018 规范要求 aggregator 对错误数据包具有容错性，避免因单个错误包导致整个系统中断。

2. **非阻塞发送**（第 134 行）：使用 `try_send()` 而非 `send()`，当接收方处理不过来时直接丢弃帧，避免阻塞 UDP 接收循环。

3. **序列号环绕处理**（第 60 行）：使用 `wrapping_add(1)` 正确处理 u32 序列号的环绕情况。

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 AggregatorConfig

```rust
#[derive(Debug, Clone)]
pub struct AggregatorConfig {
    pub bind_addr: String,      // 默认: "0.0.0.0"
    pub port: u16,              // 默认: 5005
    pub channel_capacity: usize, // 默认: 1024
}
```

#### 3.1.2 NodeState（私有）

```rust
struct NodeState {
    last_sequence: u32,      // 最后接收的序列号
    frames_received: u64,    // 该节点总接收帧数
    frames_dropped: u64,     // 检测到的丢包数（序列号间隙）
}
```

**序列号间隙计算逻辑**（第 58-69 行）：
```rust
fn update(&mut self, sequence: u32) -> u32 {
    self.frames_received += 1;
    let expected = self.last_sequence.wrapping_add(1);
    let gap = if sequence > expected {
        sequence - expected  // 检测到间隙
    } else {
        0
    };
    self.frames_dropped += gap as u64;
    self.last_sequence = sequence;
    gap
}
```

#### 3.1.3 Esp32Aggregator

```rust
pub struct Esp32Aggregator {
    socket: UdpSocket,
    nodes: HashMap<u8, NodeState>,  // 节点 ID → 状态映射
    tx: SyncSender<CsiFrame>,       // 发送到下游的通道
}
```

### 3.2 关键流程

#### 3.2.1 初始化流程

```
AggregatorConfig
      ↓
Esp32Aggregator::new()
      ├── 解析 bind_addr:port → SocketAddr
      ├── UdpSocket::bind(addr)
      └── mpsc::sync_channel(capacity) → (tx, rx)
            ↓
      返回 (Esp32Aggregator, Receiver<CsiFrame>)
```

#### 3.2.2 运行时数据流

```
UDP Packet (ADR-018 format)
      ↓
Esp32Aggregator::run() [循环]
      ├── socket.recv_from(&mut buf) → (n, src)
      └── handle_packet(&buf[..n])
            ↓
      Esp32CsiParser::parse_frame(data)
            ├── 验证 Magic (0xC5110001)
            ├── 解析头部 (20 bytes)
            └── 解析 I/Q 数据
                  ↓
            Ok((CsiFrame, consumed))
                  ↓
      更新/创建 NodeState
            ├── nodes.get_mut(&node_id).update(seq)
            └── 或 nodes.insert(node_id, NodeState::new(seq))
                  ↓
      tx.try_send(frame) → 下游 Receiver
```

### 3.3 协议与格式

#### 3.3.1 ADR-018 二进制帧格式

| 偏移 | 大小 | 字段 | 说明 |
|------|------|------|------|
| 0 | 4 | Magic | 0xC5110001 (Little Endian) |
| 4 | 1 | Node ID | 节点标识符 (0-255) |
| 5 | 1 | Antennas | 天线数量 (1-4) |
| 6 | 2 | Subcarriers | 子载波数量 (LE u16) |
| 8 | 4 | Frequency MHz | 信道中心频率 (LE u32) |
| 12 | 4 | Sequence | 序列号 (LE u32) |
| 16 | 1 | RSSI | 信号强度 (i8, dBm) |
| 17 | 1 | Noise Floor | 噪声基底 (i8, dBm) |
| 18 | 2 | Reserved | 保留 |
| 20 | N×2 | I/Q Data | N = antennas × subcarriers |

#### 3.3.2 I/Q 数据布局

```
[ant0_sc0_I, ant0_sc0_Q, ant0_sc1_I, ant0_sc1_Q, ..., ant1_sc0_I, ...]
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖（同 crate）

| 文件 | 依赖类型 | 用途 |
|------|----------|------|
| `csi_frame.rs` | 数据类型 | `CsiFrame`, `CsiMetadata`, `SubcarrierData` |
| `esp32_parser.rs` | 解析器 | `Esp32CsiParser::parse_frame()` |
| `error.rs` | 错误类型 | `ParseError`（解析错误处理） |
| `bridge.rs` | 下游消费 | `CsiData`（Layer 3 转换） |

### 4.2 调用方（上游）

| 文件 | 调用方式 | 用途 |
|------|----------|------|
| `bin/aggregator.rs` | 直接使用 | CLI 工具，接收并显示 CSI 帧 |
| `sensing-server/src/main.rs` | 概念相关 | 服务器使用类似逻辑处理 UDP 数据 |

### 4.3 关键代码路径

**路径 1: 正常帧处理**
```
run() → recv_from() → handle_packet() → parse_frame() → try_send()
```

**路径 2: 新节点加入**
```
handle_packet() → nodes.get_mut() == None → NodeState::new() → nodes.insert()
```

**路径 3: 序列号间隙检测**
```
handle_packet() → state.update(seq) → gap = sequence - expected → frames_dropped += gap
```

**路径 4: 错误包处理**
```
handle_packet() → parse_frame() == Err(_) → 静默丢弃（无操作）
```

---

## 5. 依赖与外部交互

### 5.1 标准库依赖

| 模块 | 用途 |
|------|------|
| `std::collections::HashMap` | 存储节点状态映射 |
| `std::net::{SocketAddr, UdpSocket}` | UDP 网络通信 |
| `std::sync::mpsc::{SyncSender, Receiver}` | 线程间通道通信 |
| `std::io` | IO 错误处理 |

### 5.2 外部 crate 依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `byteorder` | 字节序解析（在 esp32_parser.rs 中） | 1.5 |
| `chrono` | 时间戳处理（在 csi_frame.rs 中） | 0.4 |
| `serde` | 序列化支持（在 csi_frame.rs 中） | 1.0 |

### 5.3 相关协议模块

| 模块 | 关系 | 说明 |
|------|------|------|
| `esp32/tdm.rs` | 协同工作 | TDM 时隙调度，与 aggregator 共同构成多节点采集系统 |
| `esp32/quic_transport.rs` | 替代/增强 | QUIC 传输层，未来可能替代 UDP aggregator |
| `esp32/secure_tdm.rs` | 安全增强 | 安全 TDM 协议，带认证功能 |

---

## 6. 测试覆盖

### 6.1 单元测试（第 153-276 行）

| 测试函数 | 测试目的 | 关键断言 |
|----------|----------|----------|
| `test_aggregator_receives_valid_frame` | 验证正常帧接收 | `frame.metadata.node_id == 1`, `frame.subcarrier_count() == 4` |
| `test_aggregator_tracks_sequence_gaps` | 验证丢包检测 | `drops_for_node(1) == 4` (seq 0→5) |
| `test_aggregator_handles_bad_packet` | 验证错误包容错 | `rx.try_recv().is_err()`, `node_count() == 0` |
| `test_aggregator_multi_node` | 验证多节点支持 | `node_count() == 2` |
| `test_aggregator_loopback_udp` | 验证 UDP 回环 | `frame.metadata.node_id == 3`, `sequence == 42` |

### 6.2 测试辅助函数

```rust
fn build_test_packet(node_id: u8, sequence: u32, n_subcarriers: usize) -> Vec<u8>
```

构建符合 ADR-018 格式的测试数据包，包含：
- Magic: 0xC5110001
- 可配置的 node_id, sequence, n_subcarriers
- 模拟 I/Q 数据（基于索引的简单模式）

---

## 7. 风险、边界与改进建议

### 7.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **无背压机制** | 中 | 使用 `try_send()` 丢弃帧，高负载时可能丢失数据 |
| **单线程接收** | 中 | `run()` 是阻塞单线程，无法利用多核 |
| **无流量控制** | 低 | UDP 无连接状态，无法感知节点离线 |
| **HashMap 增长无界** | 低 | 长期运行可能积累大量已离线节点条目 |
| **缓冲区固定大小** | 低 | `buf = [0u8; 2048]`，超大帧可能截断 |

### 7.2 边界条件

| 边界 | 当前行为 | 限制 |
|------|----------|------|
| 最大节点数 | 理论 256 (u8) | 取决于 HashMap 内存 |
| 最大子载波数 | 256 (MAX_SUBCARRIERS) | 解析器限制 |
| 最大天线数 | 4 (MAX_ANTENNAS) | ESP32 硬件限制 |
| 序列号环绕 | 正确处理 | 使用 `wrapping_add` |
| 通道容量 | 可配置，默认 1024 | 满时丢弃帧 |

### 7.3 改进建议

#### 短期改进

1. **节点过期清理**
   ```rust
   // 建议：添加最后活跃时间，定期清理离线节点
   struct NodeState {
       // ... 现有字段
       last_seen: Instant,
   }
   ```

2. **可配置缓冲区大小**
   ```rust
   pub struct AggregatorConfig {
       // ... 现有字段
       pub buffer_size: usize,  // 替代硬编码 2048
   }
   ```

3. **统计指标暴露**
   ```rust
   pub struct AggregatorStats {
       pub total_packets_received: u64,
       pub total_packets_dropped: u64,
       pub total_parse_errors: u64,
       pub channel_full_count: u64,
   }
   ```

#### 长期改进

1. **异步化改造**
   - 使用 `tokio::net::UdpSocket` 替代标准库
   - 支持多核并行处理

2. **集成 QUIC 传输**
   - 与 `quic_transport.rs` 整合
   - 提供加密和可靠传输选项

3. **动态背压**
   - 实现基于节点优先级的帧丢弃策略
   - 关键节点数据优先保留

4. **与 TDM 协调器集成**
   - 接收 `TdmCoordinator` 的时隙完成事件
   - 按周期聚合 CSI 数据进行融合

---

## 8. 相关文件索引

### 8.1 核心文件

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/
├── src/
│   ├── aggregator/
│   │   └── mod.rs          ◄── 本文件
│   ├── bin/
│   │   └── aggregator.rs   # CLI 入口
│   ├── csi_frame.rs        # CsiFrame 定义
│   ├── esp32_parser.rs     # ADR-018 解析器
│   ├── bridge.rs           # Layer 3 桥接
│   ├── error.rs            # 错误类型
│   ├── lib.rs              # 模块导出
│   └── esp32/
│       ├── mod.rs          # ESP32 模块聚合
│       ├── tdm.rs          # TDM 调度
│       ├── quic_transport.rs # QUIC 传输
│       └── secure_tdm.rs   # 安全 TDM
└── Cargo.toml
```

### 8.2 调用方文件

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/
├── src/
│   └── main.rs             # 服务器主程序（类似逻辑）
└── tests/
    └── multi_node_test.rs  # 多节点集成测试
```

---

## 9. 总结

`aggregator/mod.rs` 是一个**轻量级、高容错**的 UDP 聚合器，作为 ADR-018 Layer 2 的核心实现，承担以下关键角色：

1. **数据入口**：接收来自多个 ESP32 节点的原始 CSI 数据
2. **状态跟踪**：维护每节点的序列号状态，检测网络丢包
3. **数据管道**：将解析后的帧通过通道传递给下游处理模块
4. **容错屏障**：静默处理错误包，确保系统稳定性

该模块设计简洁，职责单一，符合 Rust 的零成本抽象原则。主要限制在于单线程阻塞模型和无背压机制，在高负载场景下可能需要异步化改造。
