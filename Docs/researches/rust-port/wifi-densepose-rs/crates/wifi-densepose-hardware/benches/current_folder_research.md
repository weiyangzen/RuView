# benches/ 目录深度研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/benches/transport_bench.rs`  
**所属 crate**: `wifi-densepose-hardware`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 目录定位

`benches/` 目录是 Rust crate 的标准基准测试目录，包含使用 [Criterion.rs](https://github.com/bheisler/criterion.rs) 框架编写的性能基准测试。该目录在 Cargo 构建系统中通过 `[[bench]]` 配置项声明（见 `Cargo.toml` 第 54-56 行）。

### 1.2 核心职责

本基准测试文件 `transport_bench.rs` 的核心职责是**量化比较两种 TDM (Time-Division Multiplexing) Beacon 传输方案的性能差异**：

| 方案 | 技术栈 | 适用场景 |
|------|--------|----------|
| **Manual Crypto** | HMAC-SHA256 + 重放窗口 + 纯 UDP | ESP32-S3 等受限设备 |
| **QUIC Transport** | QUIC + TLS 1.3 + 流多路复用 | 聚合器级节点 |

### 1.3 架构上下文

```
wifi-densepose-hardware crate
├── src/esp32/
│   ├── tdm.rs           # TDM 调度核心 (SyncBeacon, TdmCoordinator)
│   ├── quic_transport.rs # QUIC 传输层 (FramedMessage, MessageType)
│   └── secure_tdm.rs    # 安全 TDM 协调器 (SecureTdmCoordinator)
└── benches/
    └── transport_bench.rs # <-- 本研究对象
```

基准测试直接依赖于 `src/esp32/` 下的三个核心模块，测试目标对应 ADR-032a 架构决策记录中定义的"传感优先 RF 协议"实现。

---

## 2. 功能点目的

### 2.1 基准测试功能矩阵

| 基准函数 | 测试目标 | 性能指标 | 对应生产场景 |
|----------|----------|----------|--------------|
| `bench_beacon_serialize_plain` | 16字节裸 Beacon 序列化 | 序列化吞吐量 | 向后兼容/调试模式 |
| `bench_beacon_serialize_authenticated` | 28字节认证 Beacon 序列化 | HMAC 计算 + 序列化吞吐量 | Manual Crypto 模式 |
| `bench_beacon_serialize_quic_framed` | QUIC 分帧 Beacon 序列化 | 分帧开销测量 | QUIC Transport 模式 |
| `bench_auth_beacon_verify` | Beacon HMAC 验证 | 验证吞吐量 | 接收端认证 |
| `bench_replay_window` | 重放窗口检查 | 不同窗口大小的检查延迟 | 重放攻击防护 |
| `bench_framed_message_roundtrip` | FramedMessage 编解码 | 不同 payload 大小的编解码吞吐量 | QUIC 流通信 |
| `bench_secure_coordinator_cycle` | 完整 TDM 周期 | Manual vs QUIC 模式端到端对比 | 协调器主循环 |

### 2.2 关键设计决策验证

本基准测试验证以下架构决策（ADR）的关键假设：

1. **ADR-032a**: QUIC 传输 vs Manual Crypto 的性能权衡
2. **ADR-050**: HMAC-SHA256 替换"假 XOR-fold HMAC"后的真实性能
3. **ADR-029/031**: 20Hz TDM 周期的计算开销可行性

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SyncBeacon (16字节裸格式)

```rust
// src/esp32/tdm.rs:317-329
pub struct SyncBeacon {
    pub cycle_id: u64,              // [0..8]   LE u64
    pub cycle_period: Duration,     // [8..12]  LE u32 (micros)
    pub drift_correction_us: i16,   // [12..14] LE i16
    pub generated_at: Instant,      // 运行时刻，不传输
}
```

**Wire Format**:
```
[0..8]   cycle_id (LE u64)
[8..12]  cycle_period_us (LE u32)
[12..14] drift_correction_us (LE i16)
[14..16] reserved (zero)
```

#### 3.1.2 AuthenticatedBeacon (28字节认证格式)

```rust
// src/esp32/secure_tdm.rs:207-215
pub struct AuthenticatedBeacon {
    pub beacon: SyncBeacon,         // [0..16]  裸 Beacon
    pub nonce: u32,                 // [16..20] LE u32
    pub hmac_tag: [u8; 8],          // [20..28] HMAC-SHA256 截断
}
```

**常量定义**:
```rust
// src/esp32/secure_tdm.rs:47-57
const HMAC_TAG_SIZE: usize = 8;     // HMAC-SHA256 截断至 8 字节
const NONCE_SIZE: usize = 4;        // nonce 字段长度
const REPLAY_WINDOW: u32 = 16;      // 默认重放窗口大小
pub const AUTHENTICATED_BEACON_SIZE: usize = 28; // 16 + 4 + 8
```

#### 3.1.3 FramedMessage (QUIC 分帧格式)

```rust
// src/esp32/quic_transport.rs:301-306
pub struct FramedMessage {
    pub message_type: MessageType,  // [0]      u8 类型标签
    pub payload: Vec<u8>,           // [5..5+N] payload
}

// Wire format: [0]=type, [1..5]=payload_len (LE u32), [5..]=payload
pub const FRAMED_HEADER_SIZE: usize = 5;
```

**MessageType 枚举**:
```rust
// src/esp32/quic_transport.rs:248-261
pub enum MessageType {
    Beacon = 0x01,       // Stream 0: 同步 Beacon
    CsiFrame = 0x02,     // Stream 1: CSI 帧数据
    Control = 0x03,      // Stream 2: 控制平面
    Heartbeat = 0x04,    // Stream 2: 心跳
    KeyRotation = 0x05,  // Stream 2: 密钥轮换通知
}
```

#### 3.1.4 ReplayWindow (重放防护窗口)

```rust
// src/esp32/secure_tdm.rs:126-134
pub struct ReplayWindow {
    last_accepted: u32,           // 最高已接受 nonce
    window_size: u32,             // 窗口大小
    seen: VecDeque<u32>,          // 窗口内已见 nonce
}
```

**接受逻辑**:
```rust
// src/esp32/secure_tdm.rs:149-162
pub fn check(&self, nonce: u32) -> bool {
    if nonce == 0 && self.last_accepted == 0 && self.seen.is_empty() {
        return true;  // 首个 nonce
    }
    if self.last_accepted >= self.window_size
        && nonce < self.last_accepted.saturating_sub(self.window_size) {
        return false; // 太旧
    }
    !self.seen.contains(&nonce) // 检查重复
}
```

### 3.2 关键流程

#### 3.2.1 Beacon 认证流程 (Manual Crypto)

```rust
// src/esp32/secure_tdm.rs:375-400
pub fn begin_secure_cycle(&mut self) -> Result<SecureCycleOutput, SecureTdmError> {
    let beacon = self.inner.begin_cycle();
    
    // Manual Crypto 模式
    let key = self.config.mesh_key.ok_or(SecureTdmError::NoMeshKey)?;
    self.nonce_counter = self.nonce_counter.wrapping_add(1);
    
    // 构造 payload: beacon (16B) + nonce (4B)
    let mut msg = [0u8; 20];
    msg[..16].copy_from_slice(&beacon.to_bytes());
    msg[16..20].copy_from_slice(&self.nonce_counter.to_le_bytes());
    
    // HMAC-SHA256 计算，截断至 8 字节
    let tag = AuthenticatedBeacon::compute_tag(&msg, &key);
    
    let auth_beacon = AuthenticatedBeacon { beacon, nonce, hmac_tag: tag };
    Ok(SecureCycleOutput {
        beacon,
        authenticated_bytes: auth_beacon.to_bytes().to_vec(), // 28 字节
        mode: SecurityMode::ManualCrypto,
    })
}
```

#### 3.2.2 Beacon 验证流程

```rust
// src/esp32/secure_tdm.rs:426-496
pub fn verify_beacon(&mut self, buf: &[u8]) -> Result<SyncBeacon, SecureTdmError> {
    match self.config.security_mode {
        SecurityMode::ManualCrypto => {
            if buf.len() >= AUTHENTICATED_BEACON_SIZE {
                // 认证模式：解析 28 字节格式
                let auth = AuthenticatedBeacon::from_bytes(buf)?;
                auth.verify(&key)?;                    // HMAC 验证
                self.replay_window.accept(auth.nonce); // 重放检查
                Ok(auth.beacon)
            } else if buf.len() >= 16 && self.config.sec_level != SecLevel::Enforcing {
                // 向后兼容：接受 16 字节裸 Beacon (Permissive/Transitional 模式)
                Ok(SyncBeacon::from_bytes(buf).unwrap())
            }
        }
        SecurityMode::QuicTransport => {
            // QUIC 模式：从 FramedMessage 提取 Beacon
            let (framed, _) = FramedMessage::from_bytes(buf)?;
            Ok(SyncBeacon::from_bytes(&framed.payload)?)
        }
    }
}
```

#### 3.2.3 HMAC-SHA256 计算实现

```rust
// src/esp32/secure_tdm.rs:256-264
type HmacSha256 = Hmac<Sha256>;

pub fn compute_tag(payload_and_nonce: &[u8], key: &[u8; 16]) -> [u8; HMAC_TAG_SIZE] {
    let mut mac = HmacSha256::new_from_slice(key)
        .expect("HMAC-SHA256 accepts any key length");
    mac.update(payload_and_nonce);
    let result = mac.finalize().into_bytes();
    let mut tag = [0u8; HMAC_TAG_SIZE];
    tag.copy_from_slice(&result[..HMAC_TAG_SIZE]); // 截断至 8 字节
    tag
}
```

**依赖**: `hmac = "0.12"`, `sha2 = "0.10"` (Cargo.toml 第 28-29 行)

### 3.3 基准测试实现细节

#### 3.3.1 序列化基准

```rust
// benches/transport_bench.rs:26-66
fn bench_beacon_serialize_plain(c: &mut Criterion) {
    let beacon = make_beacon();
    c.bench_function("beacon_serialize_16byte", |b| {
        b.iter(|| {
            black_box(beacon.to_bytes()); // 防止编译器优化
        });
    });
}
```

#### 3.3.2 重放窗口基准（参数化测试）

```rust
// benches/transport_bench.rs:89-107
fn bench_replay_window(c: &mut Criterion) {
    let mut group = c.benchmark_group("replay_window");
    
    for window_size in [4u32, 16, 64, 256] {
        group.bench_with_input(
            BenchmarkId::new("check_accept", window_size),
            &window_size,
            |b, &ws| {
                b.iter(|| {
                    let mut rw = ReplayWindow::new(ws);
                    for i in 0..1000u32 {
                        black_box(rw.accept(i));
                    }
                });
            },
        );
    }
    group.finish();
}
```

#### 3.3.3 FramedMessage 往返基准

```rust
// benches/transport_bench.rs:109-138
fn bench_framed_message_roundtrip(c: &mut Criterion) {
    let mut group = c.benchmark_group("framed_message");
    
    for payload_size in [16usize, 128, 512, 2048] {
        let payload = vec![0xABu8; payload_size];
        let msg = FramedMessage::new(MessageType::CsiFrame, payload);
        let bytes = msg.to_bytes();
        
        group.bench_with_input(BenchmarkId::new("encode", payload_size), &msg, |b, msg| {
            b.iter(|| black_box(msg.to_bytes()));
        });
        
        group.bench_with_input(BenchmarkId::new("decode", payload_size), &bytes, |b, bytes| {
            b.iter(|| black_box(FramedMessage::from_bytes(bytes)));
        });
    }
    group.finish();
}
```

#### 3.3.4 协调器完整周期基准

```rust
// benches/transport_bench.rs:140-184
fn bench_secure_coordinator_cycle(c: &mut Criterion) {
    let mut group = c.benchmark_group("secure_tdm_cycle");
    
    // Manual Crypto 模式
    group.bench_function("manual_crypto", |b| {
        let schedule = TdmSchedule::default_4node();
        let config = SecureTdmConfig {
            security_mode: SecurityMode::ManualCrypto,
            mesh_key: Some([0x01u8; 16]),
            quic_config: QuicTransportConfig::default(),
            sec_level: SecLevel::Transitional,
        };
        let mut coord = SecureTdmCoordinator::new(schedule, config).unwrap();
        
        b.iter(|| {
            let output = coord.begin_secure_cycle().unwrap();
            black_box(&output.authenticated_bytes);
            for i in 0..4 {
                coord.complete_slot(i, 0.95);
            }
        });
    });
    
    // QUIC 模式（类似结构）
    group.bench_function("quic_transport", |b| { ... });
    
    group.finish();
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 完整调用链

```
transport_bench.rs
├── make_beacon()
│   └── SyncBeacon { cycle_id: 42, ... }
│       └── src/esp32/tdm.rs:317-329
│
├── bench_beacon_serialize_plain()
│   └── SyncBeacon::to_bytes()
│       └── src/esp32/tdm.rs:332-341
│
├── bench_beacon_serialize_authenticated()
│   ├── AuthenticatedBeacon::compute_tag()
│   │   └── src/esp32/secure_tdm.rs:256-264
│   │       └── HmacSha256::update() + finalize()
│   └── AuthenticatedBeacon::to_bytes()
│       └── src/esp32/secure_tdm.rs:219-226
│
├── bench_beacon_serialize_quic_framed()
│   ├── FramedMessage::new()
│   │   └── src/esp32/quic_transport.rs:311-318
│   └── FramedMessage::to_bytes()
│       └── src/esp32/quic_transport.rs:321-328
│
├── bench_auth_beacon_verify()
│   └── AuthenticatedBeacon::verify()
│       └── src/esp32/secure_tdm.rs:267-277
│
├── bench_replay_window()
│   └── ReplayWindow::accept()
│       └── src/esp32/secure_tdm.rs:168-183
│
├── bench_framed_message_roundtrip()
│   ├── FramedMessage::to_bytes()
│   │   └── src/esp32/quic_transport.rs:321-328
│   └── FramedMessage::from_bytes()
│       └── src/esp32/quic_transport.rs:334-353
│
└── bench_secure_coordinator_cycle()
    ├── SecureTdmCoordinator::new()
    │   └── src/esp32/secure_tdm.rs:347-369
    ├── SecureTdmCoordinator::begin_secure_cycle()
    │   └── src/esp32/secure_tdm.rs:375-420
    └── SecureTdmCoordinator::complete_slot()
        └── src/esp32/secure_tdm.rs:499-505
```

### 4.2 文件引用索引

| 文件路径 | 行数 | 核心内容 | 被基准测试引用 |
|----------|------|----------|----------------|
| `src/esp32/tdm.rs` | 814 | TDM 调度、SyncBeacon、TdmCoordinator | 是 |
| `src/esp32/quic_transport.rs` | 856 | QUIC 传输、FramedMessage、MessageType | 是 |
| `src/esp32/secure_tdm.rs` | 1087 | SecureTdmCoordinator、AuthenticatedBeacon、ReplayWindow | 是 |
| `src/esp32/mod.rs` | 31 | 模块导出 | 间接 |
| `src/lib.rs` | 47 | crate 根导出 | 间接 |
| `Cargo.toml` | 56 | 依赖声明、bench 配置 | 配置引用 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖（基准测试）

```toml
# Cargo.toml [dev-dependencies]
[dev-dependencies]
approx = "0.5"
criterion = { version = "0.5", features = ["html_reports"] }
tokio = { workspace = true }
```

### 5.2 生产代码依赖

```toml
# Cargo.toml [dependencies]
[dependencies]
clap = { version = "4.4", features = ["derive"] }
hmac = "0.12"           # ADR-050: 加密 HMAC
sha2 = "0.10"           # ADR-050: SHA256
byteorder = "1.5"
chrono = { version = "0.4", features = ["serde"] }
thiserror = "1.0"
tracing = "0.1"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# Workspace 依赖
midstreamer-quic = { workspace = true }      # ADR-032a
midstreamer-scheduler = { workspace = true } # ADR-032a
tokio = { workspace = true }
```

### 5.3 外部 Workspace 依赖

```toml
# rust-port/wifi-densepose-rs/Cargo.toml (workspace root)
[workspace.dependencies]
midstreamer-quic = { path = "crates/midstreamer-quic" }
midstreamer-scheduler = { path = "crates/midstreamer-scheduler" }
tokio = { version = "1.35", features = ["rt-multi-thread", "macros"] }
```

**注意**: 当前 `quic_transport.rs` 中的 `QuicTransportHandle` 是一个**存根实现**，并未真正调用 `midstreamer-quic`。实际 QUIC 功能待集成。

### 5.4 跨 crate 交互

```
wifi-densepose-hardware
├── 依赖: midstreamer-quic (待集成)
├── 依赖: midstreamer-scheduler (待集成)
└── 被依赖: wifi-densepose-core (检测管道)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高优先级风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| **QUIC 存根实现** | `quic_transport.rs:397-524` | 生产环境无法使用 QUIC 模式 | 完成 midstreamer-quic 集成 |
| **默认测试密钥硬编码** | `secure_tdm.rs:61-64` | 安全风险（DEFAULT_TEST_KEY） | 生产环境强制要求外部密钥注入 |
| **HMAC 截断至 8 字节** | `secure_tdm.rs:48` | 碰撞概率增加 (2^-64) | 评估安全需求，考虑增至 16 字节 |

#### 6.1.2 中优先级风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| **nonce 回绕处理** | `secure_tdm.rs:382` | u32 回绕后重放窗口失效 | 实现周期密钥轮换 |
| **重放窗口固定大小** | `secure_tdm.rs:54` | 高延迟网络可能误判 | 配置化窗口大小 |
| **无时间同步验证** | `SyncBeacon::from_bytes` | 接受任意时间戳 | 添加最大年龄检查 |

### 6.2 边界条件

#### 6.2.1 已处理的边界

```rust
// secure_tdm.rs:231-237 - 缓冲区长度检查
if buf.len() < AUTHENTICATED_BEACON_SIZE {
    return Err(SecureTdmError::BeaconTooShort { ... });
}

// secure_tdm.rs:149-162 - 重放窗口边界
if self.last_accepted >= self.window_size
    && nonce < self.last_accepted.saturating_sub(self.window_size) {
    return false; // Too old
}

// quic_transport.rs:335-344 - FramedMessage 边界
if buf.len() < FRAMED_HEADER_SIZE { return None; }
if buf.len() < total { return None; }
```

#### 6.2.2 未处理的边界

1. **cycle_id 回绕**: u64 理论上不会回绕，但需文档化
2. **drift_correction_us 溢出**: i16 范围 (-32768, 32767) 微秒
3. **capture_quality 精度**: f32 比较使用 `clamp(0.0, 1.0)` 但无 epsilon

### 6.3 改进建议

#### 6.3.1 性能优化

```rust
// 建议: 为 ReplayWindow 添加批量检查接口
impl ReplayWindow {
    /// 批量检查 nonce 序列，减少 VecDeque 操作
    pub fn accept_batch(&mut self, nonces: &[u32]) -> Vec<bool> {
        // 实现批量优化
    }
}
```

#### 6.3.2 安全加固

```rust
// 建议: 添加时间戳验证
pub fn verify_with_timestamp(
    &self, 
    key: &[u8; 16], 
    max_age: Duration,
    now: Instant,
) -> Result<(), SecureTdmError> {
    self.verify(key)?;
    if now.duration_since(self.beacon.generated_at) > max_age {
        return Err(SecureTdmError::BeaconExpired);
    }
    Ok(())
}
```

#### 6.3.3 基准测试扩展

```rust
// 建议: 添加并发基准测试
fn bench_concurrent_replay_window(c: &mut Criterion) {
    // 测试多线程环境下 ReplayWindow 的性能
    // 考虑使用 Arc<Mutex<ReplayWindow>> 或设计无锁版本
}

// 建议: 添加内存分配基准
fn bench_allocation_overhead(c: &mut Criterion) {
    // 使用 criterion::Benchmark::with_profiler
    // 比较 Vec 分配 vs 固定数组池
}
```

#### 6.3.4 监控与可观测性

```rust
// 建议: 为 SecureTdmCoordinator 添加指标导出
impl SecureTdmCoordinator {
    pub fn export_metrics(&self) -> TdmMetrics {
        TdmMetrics {
            beacons_produced: self.beacons_produced,
            beacons_verified: self.beacons_verified,
            verification_failures: self.verification_failures,
            replay_rejections: self.replay_window.rejection_count(),
            average_cycle_time_us: self.calculate_avg_cycle_time(),
        }
    }
}
```

### 6.4 测试覆盖建议

当前基准测试已覆盖主要功能路径，但以下场景建议补充：

1. **压力测试**: 10000+ 个 Beacon 连续处理
2. **内存压力**: 模拟 ESP32-S3 的 512KB RAM 限制
3. **网络延迟**: 模拟 100ms+ 延迟下的重放窗口行为
4. **密钥轮换**: 基准测试运行时密钥切换

---

## 附录 A: 相关 ADR 索引

| ADR | 标题 | 关联代码 |
|-----|------|----------|
| ADR-029 | RuvSense TDM 协议 | `tdm.rs` |
| ADR-031 | RuView 传感协议 | `tdm.rs` |
| ADR-032 | 安全传输层 | `secure_tdm.rs` |
| ADR-032a | QUIC 传输扩展 | `quic_transport.rs` |
| ADR-050 | HMAC-SHA256 替换 | `secure_tdm.rs:256-264` |

## 附录 B: 性能基线参考

基于代码分析的预期性能特征（待实际运行验证）：

| 操作 | 预期吞吐量 | 备注 |
|------|-----------|------|
| 16B Beacon 序列化 | >100M ops/s | 纯内存操作 |
| HMAC-SHA256(20B) | ~1M ops/s | sha2 crate 性能 |
| 28B Beacon 验证 | ~1M ops/s | 含 HMAC + 重放检查 |
| ReplayWindow(16) | >10M ops/s | VecDeque O(1) |
| FramedMessage(1KB) | >10M ops/s | 含内存分配 |

---

*文档结束*
