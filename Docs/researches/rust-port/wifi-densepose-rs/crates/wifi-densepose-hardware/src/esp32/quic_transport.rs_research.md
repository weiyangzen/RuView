# QUIC Transport Layer - 研究文档

## 文件信息
- **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/esp32/quic_transport.rs`
- **文件大小**: 29,119 bytes (856 行)
- **所属模块**: `wifi-densepose-hardware::esp32`

---

## 场景与职责

### 模块定位
`quic_transport` 模块实现多静态 mesh 网络的 QUIC 传输层（ADR-032a），为 ESP32-S3 节点之间的 TDM 信标、CSI 帧和控制平面消息提供认证、加密和拥塞控制的传输能力。

### 核心职责
1. **双模式安全传输**: 支持 QUIC/TLS 1.3（聚合器节点）和手动 HMAC/SipHash（资源受限设备）
2. **多路流管理**: 通过独立流（Stream 0/1/2）分离信标、CSI 数据和控制消息
3. **连接生命周期管理**: 处理握手、连接迁移和优雅关闭
4. **传输统计**: 跟踪字节数、包数、RTT 和回退次数

### 应用场景
- **聚合器节点**: 使用 `QuicTransport` 模式，完整 TLS 1.3 加密
- **ESP32-S3 节点**: 使用 `ManualCrypto` 模式，HMAC-SHA256 信标认证 + SipHash 帧完整性
- **混合部署**: 支持运行时模式切换和自动回退

---

## 功能点目的

### 1. 流标识符 (Stream Identifiers)
```rust
pub const STREAM_BEACON: u64 = 0;    // 同步信标 - 最高优先级
pub const STREAM_CSI: u64 = 1;       // CSI 帧数据 - 高优先级
pub const STREAM_CONTROL: u64 = 2;   // 控制平面 - 普通优先级
```

**设计理由**: QUIC 的多路复用允许不同优先级数据独立传输，避免信标被大数据包阻塞。

### 2. 安全模式 (SecurityMode)
```rust
pub enum SecurityMode {
    ManualCrypto,   // UDP + HMAC/SipHash (ESP32-S3)
    QuicTransport,  // QUIC + TLS 1.3 (聚合器)
}
```

**回退机制**: 当 QUIC 握手失败时，可触发 `FallbackTriggered` 错误并切换到手动加密模式。

### 3. 分帧消息格式 (FramedMessage)
Wire format:
```
[0]      message_type (u8)     - 消息类型标签
[1..5]   payload_len (LE u32)  - 载荷长度
[5..5+N] payload (N bytes)     - 实际数据
```

**用途**: 在 QUIC 流中区分信标、CSI 帧和控制消息。

### 4. 传输统计 (TransportStats)
跟踪指标:
- 发送/接收字节数
- 信标和 CSI 帧计数
- 控制消息计数
- 连接迁移次数
- 回退计数
- RTT 估计 (微秒)

---

## 具体技术实现

### 错误处理体系

```rust
pub enum QuicTransportError {
    ConnectionFailed { reason: String },      // 连接失败
    HandshakeTimeout { timeout_ms: u64 },     // 握手超时
    StreamOpenFailed { stream_id: u64 },      // 流打开失败
    SendFailed { stream_id: u64, reason: String },
    ReceiveFailed { stream_id: u64, reason: String },
    ConnectionClosed { error_code: u64 },     // 对端关闭
    InvalidConfig { param: String, reason: String },
    FallbackTriggered { reason: String },     // 触发回退
}
```

**错误传播**: 通过 `std::error::Error` trait 实现，支持 `?` 操作符传播。

### 配置验证

```rust
impl QuicTransportConfig {
    pub fn validate(&self) -> Result<(), QuicTransportError> {
        // 验证绑定地址非空
        // 验证握手超时 > 0
        // 验证最大流数 > 0
        // 验证数据报大小 >= 100 bytes
    }
}
```

**默认配置**:
- 绑定地址: `0.0.0.0:4433`
- 握手超时: 100ms
- Keep-alive: 5s
- 空闲超时: 30s
- 最大流数: 8
- 启用连接迁移: true
- 最大数据报: 1350 bytes

### 消息类型映射

```rust
impl MessageType {
    pub fn stream_id(&self) -> u64 {
        match self {
            Beacon => STREAM_BEACON,           // 0
            CsiFrame => STREAM_CSI,            // 1
            Control | Heartbeat | KeyRotation => STREAM_CONTROL,  // 2
        }
    }
}
```

### 连接状态机

```
Disconnected -> Connecting -> Connected -> Draining -> Closed
                    |            ^
                    v            |
              FallbackTriggered -|
```

**状态转换**:
- `new()`: Disconnected
- `connect()`: Connecting -> Connected (模拟)
- `trigger_fallback()`: Connected -> Disconnected (切换模式)
- `close()`: Connected -> Draining -> Closed

### 分帧消息序列化

```rust
impl FramedMessage {
    pub fn to_bytes(&self) -> Vec<u8> {
        // [type: u8][len: u32 LE][payload...]
    }
    
    pub fn from_bytes(buf: &[u8]) -> Option<(Self, usize)> {
        // 验证最小长度 (5 bytes header)
        // 解析类型标签
        // 验证载荷长度
        // 返回消息和消耗字节数
    }
}
```

---

## 关键代码路径与文件引用

### 核心数据结构

| 结构体 | 行号 | 用途 |
|--------|------|------|
| `SecurityMode` | 44-52 | 安全模式枚举 |
| `QuicTransportError` | 74-92 | 错误类型定义 |
| `QuicTransportConfig` | 132-150 | 配置结构体 |
| `TransportStats` | 203-225 | 统计信息 |
| `MessageType` | 248-261 | 消息类型枚举 |
| `FramedMessage` | 301-306 | 分帧消息 |
| `ConnectionState` | 366-378 | 连接状态 |
| `QuicTransportHandle` | 392-409 | 传输句柄 |

### 关键方法

| 方法 | 行号 | 描述 |
|------|------|------|
| `SecurityMode::default()` | 54-58 | 默认 QUIC 模式 |
| `QuicTransportConfig::validate()` | 167-195 | 配置验证 |
| `FramedMessage::to_bytes()` | 321-328 | 序列化 |
| `FramedMessage::from_bytes()` | 334-353 | 反序列化 |
| `QuicTransportHandle::new()` | 413-424 | 创建句柄 |
| `QuicTransportHandle::connect()` | 459-470 | 建立连接 |
| `QuicTransportHandle::trigger_fallback()` | 503-510 | 触发回退 |

### 测试覆盖

测试模块位于 530-856 行，包含:
- `SecurityMode` 测试 (536-556)
- `QuicTransportConfig` 测试 (558-615)
- `MessageType` 测试 (617-637)
- `FramedMessage` 测试 (639-700)
- `ConnectionState` 测试 (702-709)
- `TransportStats` 测试 (711-744)
- `QuicTransportHandle` 测试 (746-835)
- 错误显示测试 (837-846)
- 流常量测试 (848-855)

---

## 依赖与外部交互

### 内部依赖

| 依赖 | 用途 |
|------|------|
| `std::fmt` | Display trait 实现 |

### 外部依赖 (Cargo.toml)

```toml
midstreamer-quic = { workspace = true }      # QUIC 实现
midstreamer-scheduler = { workspace = true } # 实时调度
tokio = { workspace = true }                 # 异步运行时
```

**注意**: 当前实现为模拟/桩代码，实际 QUIC 功能依赖 `midstreamer-quic` crate。

### 与 secure_tdm.rs 的交互

```rust
// secure_tdm.rs 导入
use super::quic_transport::{
    FramedMessage, MessageType, QuicTransportConfig,
    QuicTransportHandle, QuicTransportError, SecurityMode,
};
```

**交互流程**:
1. `SecureTdmCoordinator` 根据 `SecurityMode` 创建 `QuicTransportHandle`
2. QUIC 模式下，信标通过 `FramedMessage` 包装后发送
3. 手动加密模式下，直接通过 UDP 发送

---

## 风险、边界与改进建议

### 当前限制

1. **模拟实现**: `connect()` 方法仅为状态模拟，未实际建立 QUIC 连接
   ```rust
   pub fn connect(&mut self, remote_addr: &str) -> Result<(), QuicTransportError> {
       // 模拟状态转换，实际生产环境需调用 midstreamer_quic::connect()
   }
   ```

2. **TLS 配置缺失**: 未实现证书验证、ALPN 协商等 TLS 细节

3. **流控制简化**: 未实现 QUIC 的流级流量控制

### 潜在风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| 生产就绪性 | 高 | 当前为桩实现，需接入真实 QUIC 库 |
| 并发安全 | 中 | `QuicTransportHandle` 未实现 `Send`/`Sync` 标注 |
| 内存分配 | 低 | `FramedMessage` 使用 `Vec<u8>`，嵌入式场景可考虑 `heapless::Vec` |

### 边界条件

1. **最大数据报**: 1350 bytes (避免 IP 分片)
2. **握手超时**: 100ms (适用于局域网环境)
3. **流数限制**: 8 个并发双向流
4. **重放窗口**: 16 个 nonce (在 `secure_tdm.rs` 中定义)

### 改进建议

1. **生产化 QUIC 集成**:
   ```rust
   // 建议添加
   #[cfg(feature = "quic")]
   pub async fn connect_async(&mut self, remote_addr: &str) -> Result<(), QuicTransportError> {
       // 使用 midstreamer-quic 建立真实连接
   }
   ```

2. **零拷贝优化**:
   ```rust
   // 使用 bytes::Bytes 替代 Vec<u8>
   pub struct FramedMessage {
       pub message_type: MessageType,
       pub payload: bytes::Bytes,  // 零拷贝引用计数
   }
   ```

3. **指标导出**:
   ```rust
   impl TransportStats {
       pub fn to_prometheus(&self) -> String {
           // 导出 Prometheus 格式指标
       }
   }
   ```

4. **连接池支持**:
   ```rust
   pub struct QuicTransportPool {
       handles: HashMap<NodeId, QuicTransportHandle>,
       max_connections: usize,
   }
   ```

5. **增强测试**:
   - 添加异步测试用例
   - 模拟网络分区场景
   - 测试连接迁移

### 安全考虑

1. **证书固定**: 生产环境应实现证书固定（pinning）防止中间人攻击
2. **密钥轮换**: `KeyRotation` 消息类型已定义，需实现轮换逻辑
3. **拒绝服务**: 需添加速率限制防止恶意节点耗尽流资源
