# transport_bench.rs 深度研究文档

> **研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/benches/transport_bench.rs`  
> **研究范围**: 代码、配置、测试、依赖关系及实现上下文  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`transport_bench.rs` 是 `wifi-densepose-hardware` crate 的基准测试文件，位于 `benches/` 目录下。它使用 Criterion.rs 框架对 TDM（时分复用）同步信标的安全传输机制进行性能基准测试。

### 1.2 核心职责

该基准测试文件承担以下关键职责：

| 职责 | 描述 |
|------|------|
| **性能对比** | 对比手动加密（Manual Crypto）与 QUIC 传输两种安全模式的性能差异 |
| **序列化基准** | 测量三种信标序列化格式的吞吐量：16字节明文、28字节认证、QUIC帧封装 |
| **验证性能** | 测试 HMAC-SHA256 认证信标的验证吞吐量 |
| **重放保护** | 基准测试不同窗口大小的重放窗口检查性能 |
| **消息编解码** | 测量 `FramedMessage` 的编码/解码往返性能 |
| **完整周期** | 端到端测试 `SecureTdmCoordinator` 的周期性能 |

### 1.3 架构上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-hardware                      │
├─────────────────────────────────────────────────────────────────┤
│  benches/transport_bench.rs  ←── 本研究对象                      │
├─────────────────────────────────────────────────────────────────┤
│  src/esp32/                                                     │
│    ├── mod.rs          # 模块导出                                │
│    ├── tdm.rs          # TDM调度与SyncBeacon                     │
│    ├── quic_transport.rs # QUIC传输层与FramedMessage             │
│    └── secure_tdm.rs   # 安全TDM协调器与认证信标                  │
├─────────────────────────────────────────────────────────────────┤
│  src/                                                           │
│    ├── lib.rs          # Crate根模块                             │
│    ├── csi_frame.rs    # CSI帧定义                               │
│    ├── esp32_parser.rs # ESP32 CSI解析器                         │
│    ├── aggregator/     # UDP聚合器                               │
│    └── bridge.rs       # CsiFrame → CsiData桥接                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 基准测试功能清单

| 基准函数 | 测试目标 | 测量指标 |
|---------|---------|---------|
| `bench_beacon_serialize_plain` | 16字节明文信标序列化 | 原始序列化吞吐量 |
| `bench_beacon_serialize_authenticated` | 28字节HMAC认证信标序列化 | 含HMAC计算的序列化开销 |
| `bench_beacon_serialize_quic_framed` | QUIC帧封装序列化 | 帧封装开销 |
| `bench_auth_beacon_verify` | HMAC认证信标验证 | 验证吞吐量 |
| `bench_replay_window` | 重放窗口检查 | 不同窗口大小的接受检查性能 |
| `bench_framed_message_roundtrip` | FramedMessage编解码 | 不同payload大小的编码/解码性能 |
| `bench_secure_coordinator_cycle` | 完整安全TDM周期 | ManualCrypto vs QUIC模式对比 |

### 2.2 设计意图

该基准测试服务于 **ADR-032a**（安全TDM协议）的实现验证，核心设计意图包括：

1. **双模式性能对比**: 验证手动加密模式（适用于ESP32-S3资源受限设备）与QUIC传输模式（适用于聚合器节点）的性能差异
2. **加密开销量化**: 测量HMAC-SHA256计算对信标处理延迟的影响
3. **重放保护效率**: 评估不同重放窗口大小（4/16/64/256）对性能的影响
4. **帧格式效率**: 对比不同payload大小下的 `FramedMessage` 编解码性能

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SyncBeacon（TDM同步信标）

**定义位置**: `src/esp32/tdm.rs:317-329`

```rust
pub struct SyncBeacon {
    pub cycle_id: u64,              // 单调递增周期标识
    pub cycle_period: Duration,     // 周期时长
    pub drift_correction_us: i16,   // 时钟漂移校正（微秒）
    pub generated_at: Instant,      // 生成时间戳
}
```

**16字节线格式** (`to_bytes()` 方法):
```
[0..7]   cycle_id (LE u64)
[8..11]  cycle_period_us (LE u32)
[12..13] drift_correction_us (LE i16)
[14..15] reserved
```

#### 3.1.2 AuthenticatedBeacon（认证信标）

**定义位置**: `src/esp32/secure_tdm.rs:207-215`

```rust
pub struct AuthenticatedBeacon {
    pub beacon: SyncBeacon,         // 底层同步信标
    pub nonce: u32,                 // 单调nonce（防重放）
    pub hmac_tag: [u8; 8],          // HMAC-SHA256截断标签
}
```

**28字节线格式**:
```
[0..16]  SyncBeacon payload
[16..20] nonce (LE u32)
[20..28] hmac_tag (8 bytes, HMAC-SHA256 truncated)
```

#### 3.1.3 FramedMessage（QUIC帧消息）

**定义位置**: `src/esp32/quic_transport.rs:301-306`

```rust
pub struct FramedMessage {
    pub message_type: MessageType,  // 消息类型（Beacon/CsiFrame/Control等）
    pub payload: Vec<u8>,           // 原始payload
}
```

**线格式** (`FRAMED_HEADER_SIZE = 5`):
```
[0]      message_type (u8)
[1..5]   payload_len (LE u32)
[5..5+N] payload (N bytes)
```

#### 3.1.4 ReplayWindow（重放窗口）

**定义位置**: `src/esp32/secure_tdm.rs:127-134`

```rust
pub struct ReplayWindow {
    last_accepted: u32,             // 最高已接受nonce
    window_size: u32,               // 窗口大小
    seen: VecDeque<u32>,            // 窗口内已见nonce（去重）
}
```

**核心算法** (`check` 方法, line 149-162):
- 首次nonce（0）总是接受
- 低于窗口下限的nonce拒绝
- 窗口内重复nonce拒绝

#### 3.1.5 SecureTdmCoordinator（安全TDM协调器）

**定义位置**: `src/esp32/secure_tdm.rs:328-345`

```rust
pub struct SecureTdmCoordinator {
    inner: TdmCoordinator,          // 底层TDM协调器
    config: SecureTdmConfig,        // 安全配置
    nonce_counter: u32,             // 手动模式nonce计数器
    transport: Option<QuicTransportHandle>, // QUIC传输句柄
    replay_window: ReplayWindow,    // 重放保护窗口
    beacons_produced: u64,          // 统计：产生信标数
    beacons_verified: u64,          // 统计：验证成功数
    verification_failures: u64,     // 统计：验证失败数
}
```

### 3.2 关键流程

#### 3.2.1 手动加密模式信标生成流程

**代码路径**: `secure_tdm.rs:380-399`

```rust
// 1. 获取基础信标
let beacon = self.inner.begin_cycle();

// 2. 获取mesh key
let key = self.config.mesh_key.ok_or(SecureTdmError::NoMeshKey)?;

// 3. 递增nonce
self.nonce_counter = self.nonce_counter.wrapping_add(1);

// 4. 构造20字节消息（16字节信标 + 4字节nonce）
let mut msg = [0u8; 20];
msg[..16].copy_from_slice(&beacon.to_bytes());
msg[16..20].copy_from_slice(&self.nonce_counter.to_le_bytes());

// 5. 计算HMAC-SHA256标签（截断至8字节）
let tag = AuthenticatedBeacon::compute_tag(&msg, &key);

// 6. 构造认证信标并序列化
let auth_beacon = AuthenticatedBeacon { beacon, nonce, hmac_tag: tag };
Ok(SecureCycleOutput {
    beacon,
    authenticated_bytes: auth_beacon.to_bytes().to_vec(), // 28字节
    mode: SecurityMode::ManualCrypto,
})
```

#### 3.2.2 HMAC-SHA256标签计算

**代码路径**: `secure_tdm.rs:256-264`

```rust
pub fn compute_tag(payload_and_nonce: &[u8], key: &[u8; 16]) -> [u8; 8] {
    let mut mac = HmacSha256::new_from_slice(key)
        .expect("HMAC-SHA256 accepts any key length");
    mac.update(payload_and_nonce);
    let result = mac.finalize().into_bytes();
    let mut tag = [0u8; 8];
    tag.copy_from_slice(&result[..8]);  // 截断至8字节
    tag
}
```

**依赖**: `hmac` crate + `sha2` crate (Cargo.toml line 28-29)

#### 3.2.3 QUIC模式信标生成流程

**代码路径**: `secure_tdm.rs:401-418`

```rust
// 1. 序列化基础信标
let beacon_bytes = beacon.to_bytes();

// 2. 封装为FramedMessage
let framed = FramedMessage::new(MessageType::Beacon, beacon_bytes.to_vec());

// 3. 序列化为线格式（5字节header + 16字节payload = 21字节）
let wire = framed.to_bytes();

// 4. 记录统计
if let Some(ref mut transport) = self.transport {
    transport.record_beacon_sent(wire.len());
}

Ok(SecureCycleOutput {
    beacon,
    authenticated_bytes: wire,
    mode: SecurityMode::QuicTransport,
})
```

#### 3.2.4 重放窗口检查流程

**代码路径**: `secure_tdm.rs:147-183`

```rust
pub fn check(&self, nonce: u32) -> bool {
    // 首次nonce总是接受
    if nonce == 0 && self.last_accepted == 0 && self.seen.is_empty() {
        return true;
    }
    // 检查是否低于窗口下限
    if self.last_accepted >= self.window_size
        && nonce < self.last_accepted.saturating_sub(self.window_size) {
        return false; // Too old
    }
    // 检查窗口内重复
    !self.seen.contains(&nonce)
}

pub fn accept(&mut self, nonce: u32) -> bool {
    if !self.check(nonce) {
        return false;
    }
    // 添加到已见队列
    self.seen.push_back(nonce);
    if self.seen.len() > self.window_size as usize {
        self.seen.pop_front(); // 淘汰旧条目
    }
    // 更新最高接受nonce
    if nonce > self.last_accepted {
        self.last_accepted = nonce;
    }
    true
}
```

### 3.3 协议与常量

| 常量 | 值 | 位置 | 说明 |
|-----|-----|------|------|
| `AUTHENTICATED_BEACON_SIZE` | 28 | secure_tdm.rs:57 | 认证信标总大小（16+4+8） |
| `HMAC_TAG_SIZE` | 8 | secure_tdm.rs:48 | HMAC标签截断长度 |
| `NONCE_SIZE` | 4 | secure_tdm.rs:51 | Nonce字段大小 |
| `REPLAY_WINDOW` | 16 | secure_tdm.rs:54 | 默认重放窗口大小 |
| `FRAMED_HEADER_SIZE` | 5 | quic_transport.rs:309 | FramedMessage头大小 |
| `STREAM_BEACON` | 0 | quic_transport.rs:27 | QUIC流ID：信标 |
| `STREAM_CSI` | 1 | quic_transport.rs:30 | QUIC流ID：CSI帧 |
| `STREAM_CONTROL` | 2 | quic_transport.rs:33 | QUIC流ID：控制平面 |

---

## 4. 关键代码路径与文件引用

### 4.1 完整依赖图

```
transport_bench.rs
├── wifi_densepose_hardware::esp32
│   ├── TdmSchedule (tdm.rs:149)
│   ├── SyncBeacon (tdm.rs:317)
│   ├── SecurityMode (quic_transport.rs:45)
│   ├── QuicTransportConfig (quic_transport.rs:133)
│   ├── SecureTdmCoordinator (secure_tdm.rs:328)
│   ├── SecureTdmConfig (secure_tdm.rs:286)
│   ├── SecLevel (secure_tdm.rs:299)
│   ├── AuthenticatedBeacon (secure_tdm.rs:207)
│   ├── ReplayWindow (secure_tdm.rs:127)
│   ├── FramedMessage (quic_transport.rs:301)
│   └── MessageType (quic_transport.rs:250)
│
└── criterion (外部crate)
```

### 4.2 关键文件引用表

| 文件路径 | 行数 | 核心内容 | 被bench使用 |
|---------|------|---------|------------|
| `src/esp32/tdm.rs` | 814 | TDM调度、SyncBeacon、TdmCoordinator | 是 |
| `src/esp32/quic_transport.rs` | 856 | QUIC传输、FramedMessage、SecurityMode | 是 |
| `src/esp32/secure_tdm.rs` | 1087 | 安全TDM、认证信标、重放窗口 | 是 |
| `src/esp32/mod.rs` | 31 | 模块导出 | 是（通过use） |
| `src/lib.rs` | 47 | Crate根导出 | 间接 |
| `Cargo.toml` | 56 | 依赖配置、bench声明 | 是 |
| `src/csi_frame.rs` | 211 | CSI帧定义 | 间接 |
| `src/esp32_parser.rs` | 385 | ESP32 CSI解析器 | 否 |
| `src/aggregator/mod.rs` | 276 | UDP聚合器 | 否 |
| `src/bridge.rs` | 169 | CsiFrame桥接 | 否 |
| `src/bin/aggregator.rs` | 75 | 聚合器CLI | 否 |

### 4.3 基准测试详细分析

#### bench_beacon_serialize_plain (line 26-33)

```rust
fn bench_beacon_serialize_plain(c: &mut Criterion) {
    let beacon = make_beacon();
    c.bench_function("beacon_serialize_16byte", |b| {
        b.iter(|| {
            black_box(beacon.to_bytes());  // 16字节序列化
        });
    });
}
```

- **测试目标**: 基础信标序列化性能基准
- **调用路径**: `SyncBeacon::to_bytes()` → `tdm.rs:333-341`

#### bench_beacon_serialize_authenticated (line 35-54)

```rust
fn bench_beacon_serialize_authenticated(c: &mut Criterion) {
    let beacon = make_beacon();
    let key = [0x01u8; 16];
    let nonce = 1u32;
    let mut msg = [0u8; 20];
    msg[..16].copy_from_slice(&beacon.to_bytes());
    msg[16..20].copy_from_slice(&nonce.to_le_bytes());

    c.bench_function("beacon_serialize_28byte_auth", |b| {
        b.iter(|| {
            let tag = AuthenticatedBeacon::compute_tag(black_box(&msg), &key);
            black_box(AuthenticatedBeacon { ... }.to_bytes());
        });
    });
}
```

- **测试目标**: 完整认证信标生成（含HMAC计算）
- **关键调用**: `AuthenticatedBeacon::compute_tag()` → `secure_tdm.rs:256-264`

#### bench_replay_window (line 89-107)

```rust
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
}
```

- **测试目标**: 不同窗口大小下的重放检查性能
- **参数化测试**: 窗口大小 4, 16, 64, 256

#### bench_secure_coordinator_cycle (line 140-184)

```rust
fn bench_secure_coordinator_cycle(c: &mut Criterion) {
    let mut group = c.benchmark_group("secure_tdm_cycle");
    
    // Manual crypto mode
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
    
    // QUIC mode (类似结构)
    ...
}
```

- **测试目标**: 端到端完整TDM周期性能对比
- **对比维度**: ManualCrypto vs QuicTransport

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| Crate | 版本 | 用途 | 配置位置 |
|-------|------|------|---------|
| `criterion` | 0.5 | 基准测试框架 | Cargo.toml line 51 |
| `hmac` | 0.12 | HMAC-SHA256计算 | Cargo.toml line 28 |
| `sha2` | 0.10 | SHA256哈希 | Cargo.toml line 29 |
| `midstreamer-quic` | 0.1.0 (workspace) | QUIC传输（预留） | Cargo.toml line 43 |
| `midstreamer-scheduler` | 0.1.0 (workspace) | 实时调度（预留） | Cargo.toml line 45 |

### 5.2 内部依赖

```
transport_bench.rs
└── wifi-densepose-hardware (当前crate)
    ├── esp32::tdm (SyncBeacon, TdmSchedule)
    ├── esp32::quic_transport (FramedMessage, MessageType, etc.)
    └── esp32::secure_tdm (SecureTdmCoordinator, AuthenticatedBeacon, etc.)
```

### 5.3 测试覆盖

`secure_tdm.rs` 包含全面的单元测试（line 583-1087）：

| 测试类别 | 测试数量 | 覆盖范围 |
|---------|---------|---------|
| ReplayWindow测试 | 8 | 窗口创建、接受、拒绝、淘汰 |
| AuthenticatedBeacon测试 | 7 | 序列化、验证、篡改检测 |
| SecureTdmCoordinator测试 | 15+ | 双模式创建、周期、验证、重放 |
| 安全测试(ADR-050) | 4 | HMAC确定性、密钥敏感性、位翻转 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 位置 |
|-----|---------|------|------|
| **HMAC截断** | 中 | 8字节截断标签（vs完整32字节）降低安全边界 | secure_tdm.rs:48 |
| **测试密钥硬编码** | 低 | DEFAULT_TEST_KEY硬编码，生产需替换 | secure_tdm.rs:61-64 |
| **QUIC实现占位** | 中 | QuicTransportHandle为模拟实现，非真实QUIC | quic_transport.rs:398-524 |
| **nonce回绕** | 低 | 使用wrapping_add，回绕后可能重放 | secure_tdm.rs:382 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|-----|-------|------|
| 最大节点数 | 16 | TDM调度限制 (tdm.rs:32) |
| 最大子载波数 | 256 | ESP32 CSI限制 (esp32_parser.rs:44) |
| 重放窗口大小 | 可配置 | 默认16，测试覆盖4/16/64/256 |
| HMAC密钥长度 | 16字节 | 固定长度预共享密钥 |
| 信标周期 | 默认50ms | 4节点20Hz配置 |

### 6.3 改进建议

#### 6.3.1 安全性改进

1. **HMAC标签长度可配置**
   ```rust
   // 建议：支持16字节标签选项
   pub const HMAC_TAG_SIZE_LONG: usize = 16;
   ```

2. **密钥派生**
   ```rust
   // 建议：从主密钥派生会话密钥
   fn derive_session_key(master_key: &[u8; 16], cycle_id: u64) -> [u8; 16];
   ```

3. **时间窗口限制**
   ```rust
   // 建议：添加时间戳验证防止延迟重放
   pub struct AuthenticatedBeacon {
       ...
       timestamp_ms: u64,  // 添加时间戳字段
   }
   ```

#### 6.3.2 性能改进

1. **批量HMAC计算**
   ```rust
   // 建议：使用hmac crate的批量更新接口
   pub fn compute_tag_batch(messages: &[&[u8]], key: &[u8; 16]) -> Vec<[u8; 8]>;
   ```

2. **SIMD优化**
   ```rust
   // 建议：使用sha2_asm特性启用硬件加速
   sha2 = { version = "0.10", features = ["asm"] }
   ```

3. **零拷贝解析**
   ```rust
   // 建议：支持从字节切片直接解析而不分配Vec
   pub fn from_bytes_zero_copy(buf: &[u8]) -> Option<FramedMessageRef<'_>>;
   ```

#### 6.3.3 可观测性改进

1. **基准测试扩展**
   ```rust
   // 建议：添加内存分配基准
   fn bench_beacon_allocations(c: &mut Criterion) {
       // 使用dhat或统计alloc调用
   }
   ```

2. **延迟分布测试**
   ```rust
   // 建议：测量P50/P99延迟而不仅是吞吐量
   group.sampling_mode(SamplingMode::Flat);
   ```

#### 6.3.4 代码质量改进

1. **常量文档化**
   ```rust
   /// HMAC tag size in bytes (8 = truncated for bandwidth, 16 = recommended)
   const HMAC_TAG_SIZE: usize = 8;
   ```

2. **错误上下文**
   ```rust
   // 建议：使用anyhow/thiserror添加上下文
   #[error("beacon verification failed: {reason}")]
   BeaconVerifyFailed { reason: String },
   ```

### 6.4 技术债务

| 项目 | 位置 | 建议处理 |
|-----|------|---------|
| QUIC模拟实现 | quic_transport.rs | 接入真实midstreamer-quic |
| 硬编码测试密钥 | secure_tdm.rs:61 | 使用环境变量或测试固件 |
| 单线程基准 | transport_bench.rs | 添加多线程并发测试 |
| 缺少模糊测试 | - | 添加proptest进行属性测试 |

---

## 7. 总结

`transport_bench.rs` 是 `wifi-densepose-hardware` crate 的关键基准测试文件，它：

1. **验证双模式安全架构**: 对比手动加密与QUIC传输的性能差异
2. **量化加密开销**: 精确测量HMAC-SHA256对信标处理的影响
3. **保障重放保护性能**: 确保重放窗口检查不会成为瓶颈
4. **支持持续优化**: 为ADR-032a实现提供性能基线

该文件与 `secure_tdm.rs`、`quic_transport.rs`、`tdm.rs` 紧密协作，构成了完整的TDM安全传输基准测试体系。
