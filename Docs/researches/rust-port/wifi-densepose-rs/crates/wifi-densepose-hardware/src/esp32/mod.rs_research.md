# ESP32 Hardware Protocol Modules - 研究文档

## 文件信息
- **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/esp32/mod.rs`
- **文件大小**: 998 bytes
- **所属模块**: `wifi-densepose-hardware` crate

---

## 场景与职责

### 模块定位
`esp32` 模块是 `wifi-densepose-hardware` crate 的核心子模块，专门实现 ESP32-S3 多静态 WiFi 感知网络的硬件协议层。该模块位于整个 WiFi-DensePose 系统的数据采集层（ADR-018 Layer 2），负责协调多个 ESP32 节点之间的时间同步和数据传输。

### 核心职责
1. **TDM 调度管理**: 实现时分复用（Time-Division Multiplexed）感知调度，确保多个节点按序发送 NDP 帧
2. **安全传输**: 提供双模式安全传输 - QUIC/TLS 1.3 用于聚合器节点，手动加密用于资源受限的 ESP32-S3
3. **同步信标**: 生成和广播同步信标，协调所有节点的感知周期

### 架构上下文
```
wifi-densepose-hardware crate
├── lib.rs (公共接口导出)
├── esp32/ (本模块)
│   ├── mod.rs (模块聚合与公共导出)
│   ├── tdm.rs (TDM 核心调度)
│   ├── quic_transport.rs (QUIC 传输层)
│   └── secure_tdm.rs (安全 TDM 协调器)
├── aggregator/ (UDP 聚合器)
├── esp32_parser.rs (CSI 帧解析)
└── bridge.rs (数据桥接)
```

---

## 功能点目的

### 1. 模块聚合 (Module Aggregation)
将三个核心子模块统一导出，提供单一的公共接口：

| 子模块 | 导出类型 | 用途 |
|--------|----------|------|
| `tdm` | `TdmSchedule`, `TdmCoordinator`, `TdmSlot`, `SyncBeacon` | TDM 调度核心 |
| `quic_transport` | `SecurityMode`, `QuicTransportConfig`, `QuicTransportHandle` | QUIC 传输配置 |
| `secure_tdm` | `SecureTdmCoordinator`, `SecLevel`, `AuthenticatedBeacon` | 安全协调 |

### 2. 协议合规性
- **ADR-029 (RuvSense)**: TDM 感知调度规范
- **ADR-031 (RuView)**: 多静态 WiFi 感知架构
- **ADR-032/032a**: 安全传输协议（手动加密 + QUIC）

---

## 具体技术实现

### 模块导出结构

```rust
// TDM 核心类型导出
pub use tdm::{
    TdmSchedule,      // TDM 调度配置
    TdmCoordinator,   // TDM 周期协调器
    TdmSlot,          // 单个时隙定义
    TdmSlotCompleted, // 时隙完成事件
    SyncBeacon,       // 同步信标
    TdmError,         // TDM 错误类型
};

// QUIC 传输层导出
pub use quic_transport::{
    SecurityMode,          // 安全模式枚举 (ManualCrypto/QuicTransport)
    QuicTransportConfig,   // QUIC 配置
    QuicTransportHandle,   // QUIC 连接句柄
    QuicTransportError,    // 传输错误
    TransportStats,        // 传输统计
    ConnectionState,       // 连接状态
    MessageType,           // 消息类型 (Beacon/CsiFrame/Control/Heartbeat/KeyRotation)
    FramedMessage,         // 分帧消息格式
    STREAM_BEACON,         // 流 ID 常量 (0)
    STREAM_CSI,            // 流 ID 常量 (1)
    STREAM_CONTROL,        // 流 ID 常量 (2)
};

// 安全 TDM 导出
pub use secure_tdm::{
    SecureTdmCoordinator,     // 安全 TDM 协调器
    SecureTdmConfig,          // 安全配置
    SecureTdmError,           // 安全错误
    SecLevel,                 // 安全级别 (Permissive/Transitional/Enforcing)
    AuthenticatedBeacon,      // 认证信标 (28字节)
    SecureCycleOutput,        // 安全周期输出
    ReplayWindow,             // 重放保护窗口
    AUTHENTICATED_BEACON_SIZE,// 常量 (28)
};
```

---

## 关键代码路径与文件引用

### 依赖关系图
```
mod.rs
├── tdm.rs (基础 TDM 调度)
├── quic_transport.rs (QUIC 传输层)
└── secure_tdm.rs (安全封装层)
    ├── 依赖: tdm.rs (SyncBeacon, TdmCoordinator)
    └── 依赖: quic_transport.rs (FramedMessage, SecurityMode)
```

### 调用链
1. **上层调用**: `aggregator/mod.rs` → `esp32::TdmCoordinator` (协调感知周期)
2. **安全封装**: `secure_tdm.rs` → `tdm.rs` (基础调度功能)
3. **传输选择**: `secure_tdm.rs` → `quic_transport.rs` (根据 SecurityMode 选择传输方式)

---

## 依赖与外部交互

### 内部依赖
| 依赖模块 | 用途 |
|----------|------|
| `tdm.rs` | 基础 TDM 调度逻辑 |
| `quic_transport.rs` | QUIC 传输实现 |
| `secure_tdm.rs` | 安全封装和认证 |

### 外部依赖 (Cargo.toml)
```toml
[dependencies]
hmac = "0.12"          # HMAC-SHA256 用于手动加密模式
sha2 = "0.10"          # SHA256 哈希
midstreamer-quic = "..."      # QUIC 传输 (ADR-032a)
midstreamer-scheduler = "..." # 实时调度 (ADR-032a)
tokio = "..."          # 异步运行时
```

### 与 ESP32 固件的交互
- **同步信标**: 16字节 UDP 广播 (cycle_id + period + drift_correction)
- **认证信标**: 28字节格式 (16字节 payload + 4字节 nonce + 8字节 HMAC)
- **CSI 帧**: 通过 `STREAM_CSI` (stream 1) 传输

---

## 风险、边界与改进建议

### 当前限制
1. **模块简单性**: 本文件仅为模块聚合层，实际逻辑分散在子模块中
2. **导出耦合**: 修改子模块的公共接口需要同步更新 `mod.rs` 的导出

### 潜在风险
| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 子模块 API 变更 | 编译失败 | 保持子模块向后兼容或使用 `#[deprecated]` |
| 循环依赖 | 编译错误 | 确保 `tdm.rs` 不依赖 `secure_tdm.rs` |

### 改进建议
1. **文档增强**: 添加模块使用示例代码
2. **特性门控**: 考虑为 QUIC 和手动加密模式添加 feature flags
3. **版本管理**: 在 ADR 变更时同步更新模块文档中的规范引用

### 测试覆盖
- 本模块无独立测试（仅导出声明）
- 实际测试位于各子模块中
- 建议添加集成测试验证模块导出完整性
