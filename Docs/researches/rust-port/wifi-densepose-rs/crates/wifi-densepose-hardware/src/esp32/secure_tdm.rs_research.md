# Secure TDM Protocol - 研究文档

## 文件信息
- **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/esp32/secure_tdm.rs`
- **文件大小**: 36,866 bytes (1087 行)
- **所属模块**: `wifi-densepose-hardware::esp32`

---

## 场景与职责

### 模块定位
`secure_tdm` 模块实现基于 QUIC 传输的安全 TDM（时分复用）协议（ADR-032a），为 ESP32-S3 mesh 网络提供双模式安全通信能力。该模块是 TDM 调度层的安全封装，在基础 `TdmCoordinator` 之上添加认证、加密和重放保护。

### 核心职责
1. **双模式安全传输**:
   - **QUIC 模式**: TLS 1.3 加密 + 内置重放保护（聚合器节点）
   - **手动加密模式**: HMAC-SHA256 信标认证 + 重放窗口（ESP32-S3）

2. **信标认证**:
   - 生成 28 字节认证信标（16字节 payload + 4字节 nonce + 8字节 HMAC）
   - 验证信标完整性和新鲜性

3. **重放保护**:
   - 滑动窗口机制跟踪最近 16 个 nonce
   - 防止重放攻击和包乱序

4. **安全级别控制**:
   - `Permissive`: 接受未认证帧（仅警告）
   - `Transitional`: 接受认证和未认证帧
   - `Enforcing`: 拒绝未认证帧

### 应用场景
- **开发测试**: `Permissive` 模式允许逐步迁移
- **生产部署**: `Enforcing` 模式确保所有信标经过认证
- **混合网络**: 支持新旧节点共存（`Transitional` 模式）

---

## 功能点目的

### 1. 认证信标格式 (AuthenticatedBeacon)

Wire format (28 bytes):
```
[0..16]   SyncBeacon payload
    [0..8]     cycle_id (LE u64)
    [8..12]    cycle_period_us (LE u32)
    [12..14]   drift_correction_us (LE i16)
    [14..16]   reserved
[16..20]  nonce (LE u32, monotonically increasing)
[20..28]  hmac_tag (HMAC-SHA256 truncated to 8 bytes)
```

**安全特性**:
- HMAC-SHA256 提供消息认证（ADR-050）
- 4 字节 nonce 防止重放攻击
- 截断至 8 字节减少传输开销（仍保持 64-bit 安全强度）

### 2. 重放窗口 (ReplayWindow)

```rust
pub struct ReplayWindow {
    last_accepted: u32,      // 最高接受的 nonce
    window_size: u32,        // 窗口大小（默认 16）
    seen: VecDeque<u32>,     // 窗口内已见 nonce
}
```

**算法**:
1. 检查 nonce 是否太旧（< last_accepted - window_size）
2. 检查 nonce 是否在 `seen` 集合中（重复检测）
3. 接受后更新窗口状态

**容忍度**: 支持最多 16 个包的乱序到达（适用于 UDP 网络）

### 3. 安全级别 (SecLevel)

| 级别 | 值 | 行为 |
|------|-----|------|
| `Permissive` | 0 | 接受未认证 16 字节信标，记录警告 |
| `Transitional` | 1 | 接受认证和未认证信标（默认） |
| `Enforcing` | 2 | 仅接受 28 字节认证信标 |

**迁移策略**: 从 `Permissive` → `Transitional` → `Enforcing` 逐步升级

### 4. 双模式协调器 (SecureTdmCoordinator)

```rust
pub struct SecureTdmCoordinator {
    inner: TdmCoordinator,           // 基础 TDM 调度
    config: SecureTdmConfig,         // 安全配置
    nonce_counter: u32,              // 手动模式 nonce 计数器
    transport: Option<QuicTransportHandle>, // QUIC 句柄
    replay_window: ReplayWindow,     // 重放保护
    // 统计计数器...
}
```

---

## 具体技术实现

### HMAC-SHA256 计算

```rust
impl AuthenticatedBeacon {
    pub fn compute_tag(payload_and_nonce: &[u8], key: &[u8; 16]) -> [u8; HMAC_TAG_SIZE] {
        let mut mac = HmacSha256::new_from_slice(key)
            .expect("HMAC-SHA256 accepts any key length");
        mac.update(payload_and_nonce);
        let result = mac.finalize().into_bytes();
        let mut tag = [0u8; HMAC_TAG_SIZE];
        tag.copy_from_slice(&result[..HMAC_TAG_SIZE]);  // 截断至 8 字节
        tag
    }
}
```

**密钥来源**: 16 字节预共享密钥（PSK），生产环境应从 NVS 或安全密钥存储加载。

### 信标验证流程

```rust
pub fn verify_beacon(&mut self, buf: &[u8]) -> Result<SyncBeacon, SecureTdmError> {
    match self.config.security_mode {
        SecurityMode::ManualCrypto => {
            // 1. 尝试解析 28 字节认证格式
            if buf.len() >= AUTHENTICATED_BEACON_SIZE {
                let auth = AuthenticatedBeacon::from_bytes(buf)?;
                auth.verify(&key)?;  // HMAC 验证
                self.replay_window.accept(auth.nonce)?;  // 重放检查
                Ok(auth.beacon)
            } 
            // 2. 回退到 16 字节未认证格式（根据 sec_level）
            else if buf.len() >= 16 && self.config.sec_level != SecLevel::Enforcing {
                SyncBeacon::from_bytes(buf).ok_or(...)
            }
            else { Err(BeaconTooShort) }
        }
        SecurityMode::QuicTransport => {
            // QUIC 模式下从 FramedMessage 提取信标
            let (framed, _) = FramedMessage::from_bytes(buf)?;
            SyncBeacon::from_bytes(&framed.payload)
        }
    }
}
```

### 安全周期输出

```rust
pub struct SecureCycleOutput {
    pub beacon: SyncBeacon,           // 原始信标（本地处理用）
    pub authenticated_bytes: Vec<u8>, // 认证后的线格式
    pub mode: SecurityMode,           // 使用的安全模式
}
```

**使用场景**:
- `beacon`: 本地 TDM 状态机使用
- `authenticated_bytes`: 通过网络发送
- `mode`: 接收方解析时验证模式匹配

### 错误处理体系

```rust
pub enum SecureTdmError {
    BeaconAuthFailed,                    // HMAC 验证失败
    BeaconReplay { nonce, last_accepted }, // 重放检测
    BeaconTooShort { expected, got },    // 数据太短
    Transport(QuicTransportError),       // 传输层错误
    ModeMismatch { expected, got },      // 模式不匹配
    NoMeshKey,                           // 未配置密钥
}
```

---

## 关键代码路径与文件引用

### 核心数据结构

| 结构体/枚举 | 行号 | 用途 |
|-------------|------|------|
| `HMAC_TAG_SIZE` | 48 | HMAC 标签大小（8 字节） |
| `NONCE_SIZE` | 51 | Nonce 大小（4 字节） |
| `REPLAY_WINDOW` | 54 | 重放窗口大小（16） |
| `AUTHENTICATED_BEACON_SIZE` | 57 | 认证信标总大小（28） |
| `DEFAULT_TEST_KEY` | 61-64 | 默认测试密钥（16 字节） |
| `SecureTdmError` | 71-85 | 错误类型定义 |
| `ReplayWindow` | 127-134 | 重放窗口结构 |
| `AuthenticatedBeacon` | 208-215 | 认证信标结构 |
| `SecureTdmConfig` | 286-295 | 安全配置 |
| `SecLevel` | 298-306 | 安全级别枚举 |
| `SecureTdmCoordinator` | 328-345 | 安全协调器 |
| `SecureCycleOutput` | 570-577 | 周期输出 |

### 关键方法

| 方法 | 行号 | 描述 |
|------|------|------|
| `ReplayWindow::check()` | 147-162 | 检查 nonce 是否可接受 |
| `ReplayWindow::accept()` | 168-183 | 接受 nonce 并更新窗口 |
| `AuthenticatedBeacon::to_bytes()` | 219-226 | 序列化为 28 字节 |
| `AuthenticatedBeacon::from_bytes()` | 231-250 | 从字节解析 |
| `AuthenticatedBeacon::compute_tag()` | 256-264 | 计算 HMAC 标签 |
| `AuthenticatedBeacon::verify()` | 267-277 | 验证 HMAC 标签 |
| `SecureTdmCoordinator::new()` | 349-369 | 创建安全协调器 |
| `SecureTdmCoordinator::begin_secure_cycle()` | 375-420 | 开始安全周期 |
| `SecureTdmCoordinator::verify_beacon()` | 426-496 | 验证信标 |

### 测试覆盖

测试模块位于 583-1087 行，包含:

**ReplayWindow 测试** (611-668):
- 初始状态验证
- 单调递增 nonce 接受
- 重复 nonce 拒绝
- 窗口内乱序接受
- 过期 nonce 拒绝

**AuthenticatedBeacon 测试** (670-767):
- 序列化/反序列化
- HMAC 验证成功/失败
- 数据篡改检测
- 缓冲区太短处理

**SecureTdmCoordinator 测试** (769-969):
- 手动模式创建和周期开始
- Nonce 递增验证
- 自签名信标验证
- 篡改检测
- 重放攻击防护
- 向后兼容（Permissive 模式）
- 强制模式拒绝未认证信标
- QUIC 模式基本功能

**安全测试** (980-1052):
- 不同密钥产生不同标签
- 不同消息产生不同标签
- HMAC 确定性验证
- 错误密钥验证失败
- 单比特翻转检测

---

## 依赖与外部交互

### 内部依赖

```rust
use super::quic_transport::{
    FramedMessage, MessageType, QuicTransportConfig,
    QuicTransportHandle, QuicTransportError, SecurityMode,
};
use super::tdm::{SyncBeacon, TdmCoordinator, TdmSchedule, TdmSlotCompleted};
```

| 依赖模块 | 用途 |
|----------|------|
| `quic_transport.rs` | QUIC 传输句柄和分帧消息 |
| `tdm.rs` | 基础 TDM 调度和信标结构 |

### 外部依赖 (Cargo.toml)

```toml
hmac = "0.12"    # HMAC-SHA256 实现
sha2 = "0.10"    # SHA256 哈希算法
```

**使用方式**:
```rust
type HmacSha256 = Hmac<Sha256>;
```

### 调用关系图

```
SecureTdmCoordinator
├── TdmCoordinator (调度状态)
├── QuicTransportHandle (QUIC 连接，可选)
├── ReplayWindow (重放保护)
└── SecureTdmConfig (配置)
    ├── SecurityMode (传输模式)
    ├── mesh_key (PSK，16 字节)
    └── sec_level (安全级别)

begin_secure_cycle()
├── 调用 inner.begin_cycle() 获取信标
├── ManualCrypto 模式:
│   ├── 递增 nonce_counter
│   ├── 计算 HMAC-SHA256
│   └── 返回 28 字节认证信标
└── QuicTransport 模式:
    ├── 包装为 FramedMessage
    └── 返回 21 字节分帧信标 (5+16)

verify_beacon()
├── ManualCrypto 模式:
│   ├── 解析 28 字节认证格式
│   ├── 验证 HMAC
│   ├── 检查重放窗口
│   └── 或回退到 16 字节未认证格式
└── QuicTransport 模式:
    └── 从 FramedMessage 提取信标
```

---

## 风险、边界与改进建议

### 当前限制

1. **测试密钥硬编码**:
   ```rust
   const DEFAULT_TEST_KEY: [u8; 16] = [
       0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08,
       0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F, 0x10,
   ];
   ```
   **风险**: 生产环境必须使用安全密钥存储。

2. **HMAC 截断**: 从 32 字节截断至 8 字节，虽仍保持 64-bit 安全强度，但需确保密钥轮换周期合理。

3. **Nonce 溢出**: 使用 `wrapping_add` 处理 nonce 溢出，需确保密钥在 nonce 回绕前轮换。

### 潜在风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| 密钥泄露 | 高 | 16 字节 PSK 泄露导致中间人攻击 | 定期密钥轮换，使用安全存储 |
| 重放攻击 | 中 | 窗口外重放（>16 包延迟） | 结合时间戳验证 |
| 时序攻击 | 低 | HMAC 验证时间差异泄露信息 | 使用 `subtle` crate 进行常量时间比较 |
| 拒绝服务 | 中 | 恶意节点发送大量无效信标 | 添加速率限制和黑名单 |

### 边界条件

1. **重放窗口**: 16 个 nonce，支持最多 16 包乱序
2. **HMAC 标签**: 8 字节（64 位安全强度）
3. **Nonce 空间**: 32 位，约 42 亿个值
4. **密钥长度**: 固定 16 字节（128 位）

### 改进建议

1. **常量时间 HMAC 验证**:
   ```rust
   use subtle::ConstantTimeEq;
   
   pub fn verify(&self, key: &[u8; 16]) -> Result<(), SecureTdmError> {
       let expected = Self::compute_tag(&msg, key);
       if self.hmac_tag.ct_eq(&expected).into() {
           Ok(())
       } else {
           Err(SecureTdmError::BeaconAuthFailed)
       }
   }
   ```

2. **密钥轮换机制**:
   ```rust
   pub struct KeyManager {
       current_key: [u8; 16],
       next_key: Option<[u8; 16]>,
       key_id: u32,  // 嵌入信标以支持平滑轮换
   }
   ```

3. **时间戳增强**:
   ```rust
   pub struct AuthenticatedBeacon {
       beacon: SyncBeacon,
       nonce: u32,
       timestamp: u32,  // Unix 时间戳（秒）
       hmac_tag: [u8; HMAC_TAG_SIZE],
   }
   ```

4. **嵌入式优化**:
   ```rust
   // 使用 heapless 避免堆分配
   use heapless::Vec;
   
   pub struct SecureCycleOutput {
       beacon: SyncBeacon,
       authenticated_bytes: Vec<u8, 64>,  // 固定容量
       mode: SecurityMode,
   }
   ```

5. **审计日志**:
   ```rust
   pub struct SecurityAudit {
       pub timestamp: Instant,
       pub event: SecurityEvent,
       pub node_id: Option<u8>,
   }
   
   pub enum SecurityEvent {
       BeaconVerified,
       BeaconAuthFailed,
       ReplayDetected { nonce: u32 },
       ModeDowngradeAttempt,
   }
   ```

6. **FIPS 合规**:
   - 考虑使用 `ring` crate 替代 `hmac` + `sha2` 以获得 FIPS 验证
   - 或添加 `fips` feature flag 切换实现

### 安全审计建议

1. **密钥管理**: 实施密钥生命周期管理（生成、分发、轮换、撤销）
2. **侧信道防护**: 添加功耗分析防护措施
3. **固件安全**: 确保 ESP32 固件签名验证
4. **网络安全**: 实施网络分段，限制 mesh 节点通信范围
