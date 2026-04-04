# Port 模块深度研究文档

## 研究范围

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/port/`

**研究文件**:
- `mod.rs` - 端口模块定义
- `scan_port.rs` - 核心扫描端口 trait 定义

**上下文依赖**:
- 调用方: `adapter/` 目录下的各类扫描器实现
- 被调用方: `pipeline/orchestrator.rs` 中的管道编排器
- 领域类型: `domain/` 目录下的 BSSID、Frame、Registry 等
- 错误类型: `error.rs`

---

## 1. 场景与职责

### 1.1 架构定位

Port 模块在六边形架构（Hexagonal Architecture）中扮演**驱动侧端口（Driving Side Port）**的角色，是 BSSID Acquisition 有界上下文（Bounded Context）的核心抽象边界。

```
┌─────────────────────────────────────────────────────────────────┐
│                    BSSID Acquisition Bounded Context             │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────────┐ │
│  │   Adapter   │◄────►│    Port     │◄────►│   Application   │ │
│  │  (Scanner)  │      │ (WlanScanPort)│     │   (Pipeline)    │ │
│  └─────────────┘      └─────────────┘      └─────────────────┘ │
│         ▲                                              │        │
│         │                                              ▼        │
│  ┌─────────────┐                              ┌─────────────────┐│
│  │   netsh     │                              │  EnhancedSensing ││
│  │   wlanapi   │                              │     Result      ││
│  │   iw/iwlist │                              │  (Motion/Breath)││
│  │   CoreWLAN  │                              └─────────────────┘│
│  └─────────────┘                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 核心职责

1. **平台抽象**: 屏蔽底层 WiFi 扫描机制的差异（Windows netsh/wlanapi、Linux iw、macOS CoreWLAN）
2. **测试友好**: 通过 trait 抽象支持测试替身（test doubles）注入
3. **类型安全**: 统一返回 `BssidObservation` 领域类型，确保跨平台数据一致性
4. **生命周期管理**: 定义扫描端口的同步/异步操作契约

### 1.3 使用场景

| 场景 | 实现类型 | 扫描频率 | 适用平台 |
|------|----------|----------|----------|
| 开发/测试 | MockScanner | 任意 | 全平台 |
| 生产 Tier 1 | NetshBssidScanner | ~2 Hz | Windows |
| 生产 Tier 2 | WlanApiScanner | 10-20 Hz | Windows (未来) |
| 跨平台 | LinuxIwScanner | ~2 Hz | Linux |
| 跨平台 | MacosCoreWlanScanner | ~2 Hz | macOS |

---

## 2. 功能点目的

### 2.1 WlanScanPort Trait 设计

```rust
pub trait WlanScanPort: Send + Sync {
    /// 执行扫描并返回所有可见 BSSID
    fn scan(&self) -> Result<Vec<BssidObservation>, WifiScanError>;
    
    /// 返回当前连接的 BSSID（如有）
    fn connected(&self) -> Result<Option<BssidObservation>, WifiScanError>;
}
```

**设计决策分析**:

1. **`Send + Sync` 约束**: 
   - 目的: 支持跨线程共享扫描器实例
   - 场景: 异步运行时（tokio）中多任务共享扫描器
   - 实现影响: 所有适配器必须使用线程安全的状态管理

2. **同步接口设计**:
   - 目的: 保持简单性，避免强制依赖异步运行时
   - 异步支持: 通过 `WlanApiScanner::scan_async()` 方法（feature-gated）
   - 权衡: 调用方需要自行处理阻塞（如 `tokio::task::spawn_blocking`）

3. **返回类型选择**:
   - `Vec<BssidObservation>`: 支持多 BSSID 场景（ADR-022 核心需求）
   - `Option<BssidObservation>`: `connected()` 可能返回 None（未连接状态）

### 2.2 功能矩阵

| 方法 | NetshBssidScanner | WlanApiScanner | LinuxIwScanner | MacosCoreWlanScanner |
|------|-------------------|----------------|----------------|----------------------|
| `scan()` | ✅ 子进程解析 | ✅ 包装 Tier 1 | ✅ 子进程解析 | ✅ Swift 助手 |
| `connected()` | ❌ 未实现 | ⚠️ 启发式（最强信号） | ❌ 未实现 | ❌ 未实现 |
| `scan_async()` | N/A | ✅ feature-gated | N/A | N/A |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 BssidObservation（领域值对象）

```rust
pub struct BssidObservation {
    pub bssid: BssidId,        // 6字节 MAC 地址包装器
    pub rssi_dbm: f64,         // 信号强度（-100 到 -30 dBm）
    pub signal_pct: f64,       // 信号百分比（0-100%）
    pub channel: u8,           // 802.11 信道号
    pub band: BandType,        // 频段（2.4/5/6 GHz）
    pub radio_type: RadioType, // 无线标准（N/Ac/Ax/Be）
    pub ssid: String,          // 网络名称（可能为空）
    pub timestamp: Instant,    // 观测时间戳
}
```

**关键方法**:
- `pct_to_dbm(pct: f64) -> f64`: 百分比转 dBm（线性映射: `pct/2 - 100`）
- `rssi_to_amplitude(rssi: f64) -> f64`: dBm 转线性幅度（`10^((rssi+100)/20)`）
- `pseudo_phase() -> f64`: 信道号编码为伪相位（`(channel/48) * π`）

#### 3.1.2 BssidId（标识符值对象）

```rust
#[derive(Clone, Copy, Hash, Eq, PartialEq, Ord, PartialOrd)]
pub struct BssidId(pub [u8; 6]);
```

**解析支持**:
- `parse("aa:bb:cc:dd:ee:ff")`: 冒号分隔十六进制字符串
- `from_bytes(&[u8])`: 原始字节切片
- Display trait: 格式化输出标准 MAC 地址

### 3.2 关键流程

#### 3.2.1 扫描数据流

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Adapter   │────►│  Parser     │────►│ BssidObservation│────►│ BssidRegistry   │
│  (netsh/iw) │     │ (文本/JSON) │     │   (领域对象)    │     │  (聚合根)       │
└─────────────┘     └─────────────┘     └─────────────────┘     └─────────────────┘
                                                                         │
                                                                         ▼
                                                               ┌─────────────────┐
                                                               │  MultiApFrame   │
                                                               │ (伪 CSI 帧)     │
                                                               └─────────────────┘
                                                                         │
                                                                         ▼
                                                               ┌─────────────────┐
                                                               │ WindowsWifiPipeline │
                                                               │ (8 阶段处理)    │
                                                               └─────────────────┘
```

#### 3.2.2 netsh 输出解析流程

```rust
// 1. 执行子进程
let output = Command::new("netsh")
    .args(["wlan", "show", "networks", "mode=bssid"])
    .output()?;

// 2. 行级状态机解析
for line in output.lines() {
    // SSID 头: "SSID 1 : MyNetwork"
    // BSSID 头: "BSSID 1 : aa:bb:cc:dd:ee:ff"
    // 参数字段: "Signal : 84%", "Band : 5 GHz", ...
}

// 3. 构建 BssidBlock 累加器
struct BssidBlock {
    mac: Option<BssidId>,
    signal_pct: Option<f64>,
    radio_type: Option<RadioType>,
    band: Option<BandType>,
    channel: Option<u8>,
}

// 4. 转换为 BssidObservation
block.into_observation(&current_ssid, timestamp)
```

#### 3.2.3 WlanApiScanner 指标收集流程

```rust
impl WlanScanPort for WlanApiScanner {
    fn scan(&self) -> Result<Vec<BssidObservation>, WifiScanError> {
        let start = Instant::now();
        
        // 委托给 Tier 1 扫描器
        let results = self.inner.scan_sync()?;
        
        // 记录指标
        let elapsed = start.elapsed();
        self.scan_count.fetch_add(1, Ordering::Relaxed);
        self.total_bssids.fetch_add(results.len() as u64, Ordering::Relaxed);
        
        // tracing 日志
        tracing::debug!(...);
        
        Ok(results)
    }
}
```

### 3.3 协议与命令

#### 3.3.1 Windows netsh 协议

**命令**: `netsh wlan show networks mode=bssid`

**输出格式**:
```text
SSID 1 : NETGEAR85-5G
    Network type            : Infrastructure
    Authentication          : WPA2-Personal
    Encryption              : CCMP
    BSSID 1                 : d8:32:14:b0:a0:3e
         Signal             : 84%
         Radio type         : 802.11ax
         Band               : 5 GHz
         Channel            : 48
```

**解析策略**:
- 使用 `" : "`（空格-冒号-空格）作为键值分隔符，避免与 MAC 地址中的冒号冲突
- 支持隐藏 SSID（空值处理）
- 支持缺失字段（默认值回退）
- 容错未知行（静默跳过）

#### 3.3.2 Linux iw 协议

**命令**: `iw dev <interface> scan [dump]`

**输出格式**:
```text
BSS aa:bb:cc:dd:ee:ff(on wlan0)
	TSF: 123456789 usec
	freq: 5180
	signal: -52.00 dBm
	SSID: HomeNetwork
	DS Parameter set: channel 36
```

**关键差异**:
- 直接提供 dBm 值（无需百分比转换）
- 提供频率（MHz）而非直接信道号
- 需要 `CAP_NET_ADMIN` 权限

#### 3.3.3 macOS CoreWLAN 协议

**命令**: `mac_wifi --scan-once`（Swift 助手二进制）

**输出格式**:
```json
{"ssid":"MyNetwork","bssid":"aa:bb:cc:dd:ee:ff","rssi":-52,"noise":-90,"channel":36,"band":"5GHz"}
```

**特殊处理**:
- macOS Sonoma+ 可能返回 `00:00:00:00:00:00`（BSSID 混淆保护）
- 使用 FNV-1a 哈希生成合成 MAC（设置本地管理位避免冲突）

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/
├── port/
│   ├── mod.rs              # 端口模块入口，导出 WlanScanPort
│   └── scan_port.rs        # WlanScanPort trait 定义
├── adapter/
│   ├── mod.rs              # 适配器模块入口
│   ├── netsh_scanner.rs    # Tier 1: netsh 子进程扫描器
│   ├── wlanapi_scanner.rs  # Tier 2: 带指标的异步包装器
│   ├── linux_scanner.rs    # Linux: iw 子进程扫描器
│   └── macos_scanner.rs    # macOS: CoreWLAN Swift 助手
├── domain/
│   ├── bssid.rs            # BssidId, BssidObservation, BandType, RadioType
│   ├── frame.rs            # MultiApFrame（伪 CSI 帧）
│   ├── registry.rs         # BssidRegistry（聚合根）
│   └── result.rs           # EnhancedSensingResult 等输出类型
├── pipeline/
│   ├── orchestrator.rs     # WindowsWifiPipeline（8 阶段处理）
│   ├── predictive_gate.rs  # Stage 1: EMA 残差门控
│   ├── attention_weighter.rs # Stage 2: 注意力加权
│   ├── correlator.rs       # Stage 3: BSSID 相关性分析
│   ├── motion_estimator.rs # Stage 4: 运动估计
│   ├── breathing_extractor.rs # Stage 5: 呼吸提取
│   ├── quality_gate.rs     # Stage 6: 质量门控
│   └── fingerprint_matcher.rs # Stage 7: 指纹匹配
├── lib.rs                  # Crate 入口，公共导出
└── error.rs                # WifiScanError 枚举
```

### 4.2 关键代码路径

#### 4.2.1 扫描入口路径

```
lib.rs:39  pub use port::WlanScanPort;
    │
    ▼
port/mod.rs:9  pub use scan_port::WlanScanPort;
    │
    ▼
port/scan_port.rs:11-17  pub trait WlanScanPort: Send + Sync { ... }
```

#### 4.2.2 Netsh 实现路径

```
adapter/mod.rs:18  pub use netsh_scanner::NetshBssidScanner;
    │
    ▼
adapter/netsh_scanner.rs:37  pub struct NetshBssidScanner;
    │
    ▼
adapter/netsh_scanner.rs:49-64  pub fn scan_sync(&self) -> Result<...> { ... }
    │
    ▼
adapter/netsh_scanner.rs:144-234  pub fn parse_netsh_output(output: &str) -> Result<...>
```

#### 4.2.3 管道处理路径

```
pipeline/orchestrator.rs:131  pub fn process(&mut self, frame: &MultiApFrame) -> EnhancedSensingResult
    │
    ├──► Stage 1: predictive_gate.rs:46  pub fn gate(&mut self, amplitudes: &[f32]) -> Option<Vec<f32>>
    ├──► Stage 2: attention_weighter.rs:34  pub fn weight(...) -> (Vec<f32>, Vec<f32>)
    ├──► Stage 3: correlator.rs:45  pub fn update(&mut self, amplitudes: &[f32]) -> CorrelationResult
    ├──► Stage 4: motion_estimator.rs:55  pub fn estimate(...) -> MotionEstimate
    ├──► Stage 5: breathing_extractor.rs:79  pub fn extract(...) -> Option<BreathingEstimate>
    ├──► Stage 6: quality_gate.rs:75  pub fn evaluate(...) -> QualityResult
    └──► Stage 7: fingerprint_matcher.rs:72  pub fn classify(&self, observation: &[f32]) -> Option<...>
```

### 4.3 测试覆盖

| 文件 | 测试数量 | 关键测试 |
|------|----------|----------|
| `netsh_scanner.rs` | 30+ | 多 SSID/BSSID 解析、边界值、编码处理 |
| `wlanapi_scanner.rs` | 10+ | 频率转换、指标计算、trait 合规 |
| `linux_scanner.rs` | 8+ | BSS 段落解析、频率转信道 |
| `macos_scanner.rs` | 10+ | JSON 解析、合成 BSSID 生成 |
| `bssid.rs` | 10+ | MAC 解析、单位转换 |
| `registry.rs` | 8+ | Welford 统计、过期逻辑、帧构建 |
| `orchestrator.rs` | 10+ | 端到端管道、吞吐量基准 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
port/
    │
    ├──► domain/bssid.rs      (BssidObservation, BssidId)
    ├──► error.rs             (WifiScanError)
    │
    ▼
adapter/
    │
    ├──► port/scan_port.rs    (WlanScanPort trait)
    ├──► domain/bssid.rs      (领域类型)
    ├──► error.rs             (错误类型)
    │
    ▼
pipeline/orchestrator.rs
    │
    ├──► adapter/...          (扫描器实例化)
    ├──► domain/frame.rs      (MultiApFrame)
    ├──► domain/result.rs     (EnhancedSensingResult)
    └──► pipeline/...         (8 个处理阶段)
```

### 5.2 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `tracing` | 结构化日志 | workspace |
| `serde` | 序列化支持（可选） | workspace |
| `tokio` | 异步运行时（可选，wlanapi feature） | workspace |

### 5.3 系统依赖

| 平台 | 依赖 | 安装要求 |
|------|------|----------|
| Windows | `netsh.exe` | 系统自带 |
| Windows (未来) | `wlanapi.dll` | 系统自带 |
| Linux | `iw` 工具 | 通常预装，需 root/CAP_NET_ADMIN |
| macOS | `mac_wifi` Swift 助手 | 需编译 `v1/src/sensing/mac_wifi.swift` |

### 5.4 特征门控

```toml
[features]
default = ["serde", "pipeline"]
serde = ["dep:serde"]
pipeline = []           # 启用 8 阶段处理管道
wlanapi = ["dep:tokio"] # 启用异步扫描
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **connected() 方法未实现** | 无法准确获取当前连接 AP | 临时使用最强信号启发式（WlanApiScanner） |
| **macOS BSSID 混淆** | Sonoma+ 返回 `00:00:00:00:00:00` | 合成 MAC 生成（FNV-1a 哈希） |
| **Linux 权限要求** | `iw scan` 需要 root | 提供 `scan dump` 降级选项 |
| **Tier 2 未完成** | WlanApiScanner 仍包装 Tier 1 | 计划实现原生 wlanapi FFI |

#### 6.1.2 中等优先级风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **子进程开销** | ~2 Hz 扫描频率限制 | 异步包装、未来 Tier 2 FFI |
| **netsh 本地化** | 非英语系统解析失败 | 键值匹配不依赖本地化值 |
| **BSSID 过期** | 30 秒默认过期可能过长/短 | 可配置 `expiry_secs` |

### 6.2 边界条件

#### 6.2.1 输入边界

```rust
// 最小 BSSID 数量
const MIN_BSSIDS: usize = 3;  // pipeline/orchestrator.rs 默认值

// 最大 BSSID 数量
const MAX_BSSIDS: usize = 32; // BssidRegistry::DEFAULT_MAX_BSSIDS

// RSSI 范围
const RSSI_MIN: f64 = -100.0; // dBm
const RSSI_MAX: f64 = -30.0;  // dBm（约）

// 信号百分比范围
const SIGNAL_PCT_MIN: f64 = 0.0;
const SIGNAL_PCT_MAX: f64 = 100.0;
```

#### 6.2.2 性能边界

| 指标 | 当前值 | 目标值 | 限制因素 |
|------|--------|--------|----------|
| 扫描频率 | ~2 Hz | 10-20 Hz | netsh 子进程开销 |
| 管道吞吐量 | >100 fps | - | 纯 Rust 实现，无阻塞 |
| BSSID 历史 | 128 样本 | - | `BssidEntry::DEFAULT_HISTORY_CAPACITY` |
| 相关窗口 | 30 帧 | - | `PipelineConfig::correlation_window` |

### 6.3 改进建议

#### 6.3.1 短期改进（1-2 周）

1. **实现 connected() 方法**
   ```rust
   // 方案 A: 解析 netsh wlan show interfaces
   // 方案 B: 使用 wlanapi 原生接口
   ```

2. **添加扫描超时控制**
   ```rust
   pub fn scan_with_timeout(&self, timeout: Duration) -> Result<...>;
   ```

3. **增强错误分类**
   ```rust
   pub enum WifiScanError {
       PermissionDenied { command: String },
       Timeout { duration: Duration },
       MalformedOutput { line: String },
       // ...
   }
   ```

#### 6.3.2 中期改进（1-2 月）

1. **实现原生 wlanapi FFI**
   ```rust
   // wlanapi_scanner.rs 中已有占位代码
   mod wlan_ffi {
       extern "system" {
           fn WlanOpenHandle(...);
           fn WlanGetNetworkBssList(...);
           // ...
       }
   }
   ```

2. **添加扫描缓存层**
   ```rust
   pub struct CachingScanner<P: WlanScanPort> {
       inner: P,
       cache: Arc<Mutex<Vec<BssidObservation>>>,
       ttl: Duration,
   }
   ```

3. **支持多接口扫描**
   ```rust
   pub struct MultiInterfaceScanner {
       interfaces: Vec<Box<dyn WlanScanPort>>,
       merge_strategy: MergeStrategy, // Union | Intersection | Priority
   }
   ```

#### 6.3.3 长期改进（3-6 月）

1. **统一异步接口**
   ```rust
   #[async_trait]
   pub trait AsyncWlanScanPort: Send + Sync {
       async fn scan(&self) -> Result<Vec<BssidObservation>, WifiScanError>;
   }
   ```

2. **集成 RuVector 原生实现**
   - 替换纯 Rust 注意力机制为 `ruvector_attention::ScaledDotProductAttention`
   - 替换纯 Rust 相关器为 `RuvectorLayer` GNN
   - 替换纯 Rust 指纹匹配为 `ModernHopfield`

3. **添加 CSI 数据支持**
   ```rust
   pub struct CsiObservation {
       bssid: BssidId,
       subcarriers: Vec<Complex<f32>>, // 真正的 CSI 数据
       timestamp: Instant,
   }
   ```

### 6.4 技术债务追踪

| 位置 | 债务描述 | 优先级 |
|------|----------|--------|
| `wlanapi_scanner.rs:239-253` | `connected()` 使用启发式而非真实数据 | 高 |
| `macos_scanner.rs:186-203` | 使用 FNV-1a 而非 SHA-256（注释提及） | 低 |
| `netsh_scanner.rs` | 无超时控制 | 中 |
| `pipeline/` | 纯 Rust 实现，待替换为 RuVector | 中 |

---

## 7. 附录

### 7.1 代码统计

```
port/ 目录:
- mod.rs: 9 行
- scan_port.rs: 17 行

适配器实现:
- netsh_scanner.rs: ~1000 行（含测试）
- wlanapi_scanner.rs: ~474 行（含测试）
- linux_scanner.rs: ~359 行（含测试）
- macos_scanner.rs: ~360 行（含测试）

领域类型:
- bssid.rs: ~282 行（含测试）
- frame.rs: ~148 行（含测试）
- registry.rs: ~511 行（含测试）
- result.rs: ~216 行（含测试）

管道阶段:
- orchestrator.rs: ~432 行（含测试）
- predictive_gate.rs: ~141 行（含测试）
- attention_weighter.rs: ~129 行（含测试）
- correlator.rs: ~267 行（含测试）
- motion_estimator.rs: ~210 行（含测试）
- breathing_extractor.rs: ~277 行（含测试）
- quality_gate.rs: ~261 行（含测试）
- fingerprint_matcher.rs: ~288 行（含测试）
```

### 7.2 测试执行

```bash
# 运行所有测试
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan
cargo test

# 运行特定模块测试
cargo test --lib netsh
cargo test --lib wlanapi
cargo test --lib pipeline

# 启用所有特性测试
cargo test --all-features
```

### 7.3 相关 ADR

- **ADR-022**: Multi-BSSID WiFi Sensing（本模块核心设计依据）
- **ADR-025**: macOS CoreWLAN WiFi Sensing（macOS 适配器设计）

---

*文档生成时间: 2026-04-05*
*研究执行器: executor=kimi; model=k2p5*
