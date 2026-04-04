# wifi-densepose-wifiscan Crate 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/Cargo.toml` 及其完整实现上下文

**研究范围**: 代码、配置、测试、适配器实现、信号处理管道

**文档版本**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与架构角色

`wifi-densepose-wifiscan` 是 WiFi-DensePose 系统的 **BSSID Acquisition 有界上下文**（Bounded Context）实现，遵循 ADR-022 架构决策记录。该 crate 负责：

- **多 BSSID WiFi 扫描**: 发现、跟踪周围 WiFi 接入点
- **跨平台适配**: Windows (netsh/WLAN API)、macOS (CoreWLAN)、Linux (iw)
- **信号智能管道**: 将多 AP RSSI 数据转换为运动检测、呼吸估计、姿态识别
- **伪 CSI 帧构造**: 将离散的 BSSID 观测聚合为时序帧供下游处理

### 1.2 在系统中的位置

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose System                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐ │
│  │ wifi-densepose  │───▶│  wifi-densepose │───▶│  wifi-dense │ │
│  │    -wifiscan    │    │     -signal     │    │  -vitals    │ │
│  │   (本 crate)    │    │   (信号处理)     │    │ (生命体征)   │ │
│  └─────────────────┘    └─────────────────┘    └─────────────┘ │
│           │                                                    │
│           ▼                                                    │
│  ┌─────────────────┐    ┌─────────────────┐                    │
│  │ wifi-densepose  │───▶│ wifi-densepose  │                    │
│  │  -sensing-server│    │    -desktop     │                    │
│  │   (Axum 服务)    │    │   (桌面应用)     │                    │
│  └─────────────────┘    └─────────────────┘                    │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责边界

| 职责 | 说明 |
|------|------|
| **扫描抽象** | 通过 `WlanScanPort` trait 抽象平台差异 |
| **BSSID 注册表** | 维护观测历史、运行统计、子载波映射 |
| **帧聚合** | 将多 BSSID 观测聚合为 `MultiApFrame` |
| **信号管道** | 8 阶段处理：预测门控→注意力加权→相关→运动估计→呼吸提取→质量门控→指纹匹配→编排 |
| **质量评估** | ruQu 三过滤器架构（结构/漂移/证据） |

---

## 2. 功能点目的

### 2.1 功能特性矩阵

| Feature Flag | 默认 | 目的 |
|--------------|------|------|
| `serde` | ✅ | 领域类型的序列化/反序列化支持 |
| `pipeline` | ✅ | 启用 `WindowsWifiPipeline` 信号处理管道 |
| `wlanapi` | ❌ | Tier 2 异步扫描（依赖 tokio） |

### 2.2 主要功能模块

#### 2.2.1 平台适配器 (Adapter)

| 适配器 | 平台 | 机制 | 扫描速率 |
|--------|------|------|----------|
| `NetshBssidScanner` | Windows | `netsh wlan show networks mode=bssid` | ~2 Hz (Tier 1) |
| `WlanApiScanner` | Windows | 包装 Netsh + 指标收集 | ~2 Hz (当前) |
| `MacosCoreWlanScanner` | macOS | Swift helper `mac_wifi` | 依赖 helper |
| `LinuxIwScanner` | Linux | `iw dev <iface> scan` | 依赖权限 |

#### 2.2.2 信号智能管道 (Pipeline)

8 阶段处理流程：

```
MultiApFrame
    │
    ▼
┌─────────────────┐
│ Stage 1:        │  EMA 残差滤波，抑制静态环境
│ Predictive Gate │
└────────┬────────┘
         │ residuals
         ▼
┌─────────────────┐
│ Stage 2:        │  Softmax 注意力加权
│ Attention       │  识别对人体敏感的 BSSID
└────────┬────────┘
         │ weights
         ▼
┌─────────────────┐
│ Stage 3:        │  Pearson 相关 + BFS 聚类
│ Correlator      │  识别协同变化的 BSSID 群
└────────┬────────┘
         │ correlation matrix
         ▼
┌─────────────────┐
│ Stage 4:        │  加权方差运动估计
│ Motion Estimator│  输出 MotionLevel (None/Minimal/Moderate/High)
└────────┬────────┘
         │ motion score
         ▼
┌─────────────────┐
│ Stage 5:        │  带通滤波 (0.1-0.5 Hz) + 过零检测
│ Breathing       │  估计呼吸频率 (BPM)
└────────┬────────┘
         │ breathing estimate
         ▼
┌─────────────────┐
│ Stage 6:        │  ruQu 三过滤器质量门控
│ Quality Gate    │  Permit/Warn/Deny 判决
└────────┬────────┘
         │ verdict
         ▼
┌─────────────────┐
│ Stage 7:        │  余弦相似度指纹匹配
│ Fingerprint     │  姿态分类 (Empty/Standing/Sitting/LyingDown/Walking)
└────────┬────────┘
         │ posture
         ▼
┌─────────────────┐
│ Stage 8:        │  编排整合，输出 EnhancedSensingResult
│ Orchestrator    │
└─────────────────┘
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 BSSID 标识与观测

```rust
// src/domain/bssid.rs

/// 6 字节 IEEE 802.11 MAC 地址包装器
#[derive(Clone, Copy, Hash, Eq, PartialEq, Ord, PartialOrd)]
pub struct BssidId(pub [u8; 6]);

/// 单次 BSSID 观测
pub struct BssidObservation {
    pub bssid: BssidId,
    pub rssi_dbm: f64,           // 信号强度 (dBm)
    pub signal_pct: f64,         // 信号质量百分比
    pub channel: u8,             // 802.11 信道
    pub band: BandType,          // 2.4/5/6 GHz
    pub radio_type: RadioType,   // 802.11n/ac/ax/be
    pub ssid: String,
    pub timestamp: Instant,
}

/// 频段类型
pub enum BandType {
    Band2_4GHz,  // 信道 1-14
    Band5GHz,    // 信道 36-177
    Band6GHz,    // Wi-Fi 6E/7
}

/// 无线电标准
pub enum RadioType {
    N,   // 802.11n (Wi-Fi 4)
    Ac,  // 802.11ac (Wi-Fi 5)
    Ax,  // 802.11ax (Wi-Fi 6/6E)
    Be,  // 802.11be (Wi-Fi 7)
}
```

#### 3.1.2 BSSID 注册表（聚合根）

```rust
// src/domain/registry.rs

/// Welford 在线统计算法
pub struct RunningStats {
    count: u64,
    mean: f64,
    m2: f64,  // 平方差和累加器
}

/// BSSID 条目实体
pub struct BssidEntry {
    pub id: BssidId,
    pub meta: BssidMeta,
    pub history: VecDeque<f64>,  // RSSI 历史（环形缓冲区，默认 128）
    pub stats: RunningStats,     // 在线均值/方差
    pub last_seen: Instant,
    pub subcarrier_idx: Option<usize>,  // 子载波映射索引
}

/// 注册表聚合根
pub struct BssidRegistry {
    entries: HashMap<BssidId, BssidEntry>,
    subcarrier_map: Vec<BssidId>,  // 有序 BSSID 列表
    max_bssids: usize,             // 默认 32
    expiry_secs: u64,              // 默认 30 秒
}
```

#### 3.1.3 多 AP 帧

```rust
// src/domain/frame.rs

/// 单时间点的多 BSSID 快照
pub struct MultiApFrame {
    pub bssid_count: usize,
    pub rssi_dbm: Vec<f64>,
    pub amplitudes: Vec<f64>,      // 线性幅度: 10^((rssi+100)/20)
    pub phases: Vec<f64>,          // 伪相位: (channel/48)*π
    pub per_bssid_variance: Vec<f64>,
    pub histories: Vec<VecDeque<f64>>,
    pub sample_rate_hz: f64,       // Tier 1: ~2 Hz, Tier 2: ~10-20 Hz
    pub timestamp: Instant,
}
```

#### 3.1.4 增强感知结果

```rust
// src/domain/result.rs

pub struct EnhancedSensingResult {
    pub motion: MotionEstimate,           // 运动检测
    pub breathing: Option<BreathingEstimate>, // 呼吸估计
    pub posture: Option<PostureClass>,    // 姿态分类
    pub signal_quality: SignalQuality,    // 信号质量
    pub bssid_count: usize,
    pub verdict: Verdict,                 // Permit/Warn/Deny
}

pub struct MotionEstimate {
    pub score: f64,           // [0, 1] 归一化分数
    pub level: MotionLevel,   // None/Minimal/Moderate/High
    pub contributing_bssids: usize,
}

pub struct BreathingEstimate {
    pub rate_bpm: f64,        // 典型值: 12-20 (成人静息)
    pub confidence: f64,      // [0, 1]
    pub bssid_count: usize,
}

pub enum PostureClass {
    Empty, Standing, Sitting, LyingDown, Walking, Unknown
}

pub enum Verdict {
    Permit, Warn, Deny
}
```

### 3.2 关键算法实现

#### 3.2.1 Welford 在线统计

```rust
// src/domain/registry.rs:34-92

impl RunningStats {
    pub fn push(&mut self, value: f64) {
        self.count += 1;
        let delta = value - self.mean;
        self.mean += delta / self.count as f64;
        let delta2 = value - self.mean;
        self.m2 += delta * delta2;
    }

    pub fn variance(&self) -> f64 {
        if self.count < 2 { 0.0 } else { self.m2 / self.count as f64 }
    }
}
```

**目的**: 增量计算均值和方差，无需存储完整历史，O(1) 空间复杂度。

#### 3.2.2 Netsh 输出解析器

```rust
// src/adapter/netsh_scanner.rs:144-234

pub fn parse_netsh_output(output: &str) -> Result<Vec<BssidObservation>, WifiScanError> {
    // 状态机解析：SSID 上下文 → BSSID 块 → 字段行
    // 关键模式：
    //   "SSID 1 : <name>"      → 新网络
    //   "BSSID 1 : <mac>"      → 新接入点
    //   "Signal : 84%"         → 信号强度
    //   "Radio type : 802.11ax"→ 无线电类型
    //   "Band : 5 GHz"         → 频段
    //   "Channel : 48"         → 信道
}
```

**容错设计**:
- 未知行静默跳过（支持本地化输出）
- 缺失字段使用默认值
- 支持 Windows CRLF 行尾
- SSID 可包含冒号（通过 `" : "` 分隔符区分）

#### 3.2.3 预测门控（EMA 残差滤波）

```rust
// src/pipeline/predictive_gate.rs:46-74

pub fn gate(&mut self, amplitudes: &[f32]) -> Option<Vec<f32>> {
    for i in 0..n {
        if self.initialised[i] {
            residuals[i] = amplitudes[i] - self.predictions[i];
            // EMA 更新: y[n] = α*x[n] + (1-α)*y[n-1]
            self.predictions[i] = self.alpha * amplitudes[i] 
                                + (1.0 - self.alpha) * self.predictions[i];
        } else {
            // 首次观测：种子预测值
            self.predictions[i] = amplitudes[i];
            self.initialised[i] = true;
            residuals[i] = amplitudes[i];
            max_residual = f32::MAX;  // 强制首帧通过
        }
    }
    
    if max_residual > self.threshold { Some(residuals) } else { None }
}
```

**参数**: α = 0.3, 阈值 = 0.05

#### 3.2.4 注意力加权

```rust
// src/pipeline/attention_weighter.rs:62-79

fn compute_scores(&self, query: &[f32], keys: &[Vec<f32>]) -> Vec<f32> {
    let scale = (self.dim as f32).sqrt();
    let mut scores: Vec<f32> = keys
        .iter()
        .map(|key| {
            let dot: f32 = query.iter().zip(key.iter()).map(|(q, k)| q * k).sum();
            dot / scale  // Scaled dot-product
        })
        .collect();

    // Softmax
    let max_score = scores.iter().copied().fold(f32::NEG_INFINITY, f32::max);
    let sum_exp: f32 = scores.iter().map(|&s| (s - max_score).exp()).sum();
    for s in &mut scores {
        *s = (*s - max_score).exp() / sum_exp;
    }
    scores
}
```

#### 3.2.5 Pearson 相关与聚类

```rust
// src/pipeline/correlator.rs:171-199

fn pearson_r(x: &[f32], y: &[f32]) -> f32 {
    let mean_x = x.iter().sum::<f32>() / n_f;
    let mean_y = y.iter().sum::<f32>() / n_f;
    
    let mut cov = 0.0f32;
    let mut var_x = 0.0f32;
    let mut var_y = 0.0f32;
    
    for i in 0..n {
        let dx = x[i] - mean_x;
        let dy = y[i] - mean_y;
        cov += dx * dy;
        var_x += dx * dx;
        var_y += dy * dy;
    }
    
    cov / (var_x * var_y).sqrt()
}

// BFS 聚类: 相关度 > 阈值 → 同一簇
fn find_clusters(&self, corr: &[Vec<f32>], n: usize) -> Vec<usize> {
    // 未分配节点开始 BFS，将相关邻居标记为同一簇
}
```

#### 3.2.6 呼吸提取（带通滤波 + 过零检测）

```rust
// src/pipeline/breathing_extractor.rs:137-161

fn bandpass_filter(&mut self, input: f32) -> f32 {
    // 2 阶 IIR 带通滤波器
    // 截止频率: 0.1 Hz (6 BPM) ~ 0.5 Hz (30 BPM)
    let omega_low = 2π * self.freq_low / self.sample_rate;
    let omega_high = 2π * self.freq_high / self.sample_rate;
    let bw = omega_high - omega_low;
    let center = (omega_low + omega_high) / 2;
    
    let r = 1.0 - bw / 2.0;
    let cos_w0 = center.cos();
    
    // y[n] = (1-r)*(x[n] - x[n-2]) + 2*r*cos(w0)*y[n-1] - r^2*y[n-2]
    let output = (1.0 - r) * (input - state.x2) 
               + 2.0 * r * cos_w0 * state.y1 
               - r * r * state.y2;
    // 更新状态...
}

fn count_zero_crossings(signal: &[f32]) -> usize {
    signal.windows(2).filter(|w| w[0] * w[1] < 0.0).count()
}
```

#### 3.2.7 质量门控（ruQu 三过滤器）

```rust
// src/pipeline/quality_gate.rs:75-125

pub fn evaluate(&mut self, bssid_count: usize, mean_rssi_dbm: f64, 
                mean_correlation: f64, motion_score: f32) -> QualityResult {
    // Filter 1: 结构完整性（BSSID 数量）
    let structural_ok = bssid_count >= self.config.min_bssids;
    
    // Filter 2: 漂移检测（RSSI 基线变化）
    let drift = if let Some(prev) = self.prev_mean_rssi {
        (mean_rssi_dbm - prev).abs()
    } else { 0.0 };
    let drift_detected = drift > self.config.drift_threshold;
    
    // Filter 3: 证据累积（运动 + 相关度）
    let evidence_input = motion_score * 0.7 + mean_correlation * 0.3;
    self.evidence = self.evidence * self.config.evidence_decay + evidence_input;
    
    // 判决逻辑
    let verdict = if !structural_ok {
        Verdict::Deny("insufficient BSSIDs".to_string())
    } else if self.evidence < threshold * 0.5 || drift_detected {
        Verdict::Defer
    } else {
        Verdict::Permit
    };
}
```

### 3.3 协议与命令

#### 3.3.1 Windows Netsh 命令

```bash
# Tier 1 扫描
netsh wlan show networks mode=bssid

# 输出格式解析：
# SSID 1 : <网络名>
#     Network type            : Infrastructure
#     Authentication          : WPA2-Personal
#     BSSID 1                 : aa:bb:cc:dd:ee:ff
#          Signal             : 84%
#          Radio type         : 802.11ax
#          Band               : 5 GHz
#          Channel            : 48
```

#### 3.3.2 Linux iw 命令

```bash
# 主动扫描（需 CAP_NET_ADMIN）
iw dev <interface> scan

# 读取缓存结果
iw dev <interface> scan dump

# 输出格式：
# BSS aa:bb:cc:dd:ee:ff(on wlan0)
#     TSF: 123456789 usec
#     freq: 5180
#     signal: -52.00 dBm
#     SSID: HomeNetwork
#     DS Parameter set: channel 36
```

#### 3.3.3 macOS Swift Helper

```bash
# 调用 Swift helper（ADR-025 ORCA）
mac_wifi --scan-once

# JSON 输出行：
{"ssid":"MyNetwork","bssid":"aa:bb:cc:dd:ee:ff","rssi":-52,"noise":-90,"channel":36,"band":"5GHz"}
```

**macOS Sonoma+ 限制**: 真实 BSSID 被红码为 `00:00:00:00:00:00`，需使用合成 MAC（FNV-1a 哈希 + 本地管理位）。

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
src/
├── lib.rs                    # 根模块，特性门控，公开 API
├── error.rs                  # WifiScanError 枚举
├── domain/                   # 领域层（有界上下文核心）
│   ├── mod.rs
│   ├── bssid.rs             # BssidId, BssidObservation, BandType, RadioType
│   ├── registry.rs          # BssidRegistry, BssidEntry, RunningStats
│   ├── frame.rs             # MultiApFrame
│   └── result.rs            # EnhancedSensingResult, MotionLevel, etc.
├── port/                     # 端口（六边形架构）
│   ├── mod.rs
│   └── scan_port.rs         # WlanScanPort trait
├── adapter/                  # 适配器实现
│   ├── mod.rs
│   ├── netsh_scanner.rs     # NetshBssidScanner + 解析器
│   ├── wlanapi_scanner.rs   # WlanApiScanner (Tier 2)
│   ├── macos_scanner.rs     # MacosCoreWlanScanner (cfg macos)
│   └── linux_scanner.rs     # LinuxIwScanner (cfg linux)
└── pipeline/                 # 信号处理管道（pipeline feature）
    ├── mod.rs
    ├── orchestrator.rs      # WindowsWifiPipeline（编排器）
    ├── predictive_gate.rs   # Stage 1: EMA 残差门控
    ├── attention_weighter.rs # Stage 2: 注意力加权
    ├── correlator.rs        # Stage 3: Pearson 相关
    ├── motion_estimator.rs  # Stage 4: 运动估计
    ├── breathing_extractor.rs # Stage 5: 呼吸提取
    ├── quality_gate.rs      # Stage 6: ruQu 质量门控
    └── fingerprint_matcher.rs # Stage 7: 指纹匹配
```

### 4.2 关键类型关系图

```
┌────────────────────────────────────────────────────────────────┐
│                         WlanScanPort (trait)                    │
│                    scan() -> Vec<BssidObservation>              │
└────────────┬───────────────────────────────────────────────────┘
             │
    ┌────────┼────────┬──────────────┐
    │        │        │              │
    ▼        ▼        ▼              ▼
┌────────┐ ┌────────┐ ┌──────────┐ ┌──────────┐
│ Netsh  │ │WlanApi │ │ LinuxIw  │ │MacosCore │
│Scanner │ │Scanner │ │ Scanner  │ │WlanScanner│
└───┬────┘ └───┬────┘ └────┬─────┘ └────┬─────┘
    │          │           │            │
    └──────────┴───────────┴────────────┘
                   │
                   ▼
         ┌─────────────────┐
         │ BssidObservation │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  BssidRegistry  │──update()──┐
         │  (Aggregate Root)│            │
         └────────┬────────┘            │
                  │                     │
                  ▼                     ▼
         ┌─────────────────┐    ┌──────────────┐
         │   BssidEntry    │    │ RunningStats │
         │  (Entity)       │    │ (Value Obj)  │
         └─────────────────┘    └──────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  MultiApFrame   │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────┐
         │WindowsWifiPipeline│──process()──┐
         │  (Domain Service) │             │
         └─────────────────┘             │
                                         ▼
                            ┌─────────────────────────┐
                            │   EnhancedSensingResult │
                            │  - motion: MotionEstimate│
                            │  - breathing: Option<...>│
                            │  - posture: Option<...>  │
                            │  - verdict: Verdict      │
                            └─────────────────────────┘
```

### 4.3 测试覆盖

| 模块 | 测试文件 | 关键测试 |
|------|----------|----------|
| bssid.rs | 内联 | BSSID 解析、频段推断、RSSI 转换 |
| registry.rs | 内联 | Welford 统计、注册表更新、帧构造 |
| frame.rs | 内联 | 帧充足性检查、统计计算 |
| result.rs | 内联 | 运动级别阈值、结果构造 |
| netsh_scanner.rs | 内联 (1000+ 行测试) | 完整解析、边界情况、错误处理 |
| wlanapi_scanner.rs | 内联 | 频率转换、指标收集 |
| macos_scanner.rs | 内联 | JSON 解析、合成 MAC 生成 |
| linux_scanner.rs | 内联 | iw 输出解析、频率到信道 |
| pipeline/* | 内联 | 各阶段单元测试 |
| orchestrator.rs | 内联 | 端到端管道、吞吐量基准 (>100 FPS) |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
# 日志（必需）
tracing.workspace = true

# 序列化（可选，serde feature）
serde = { workspace = true, optional = true }

# 异步运行时（可选，wlanapi feature）
tokio = { workspace = true, optional = true }
```

**设计决策**: 最小化依赖，核心功能仅依赖 `tracing`。

### 5.2 工作空间依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `tracing` | workspace | 结构化日志 |
| `serde` | workspace | 序列化（可选） |
| `tokio` | workspace | 异步扫描（可选） |

### 5.3 调用方依赖

```toml
# wifi-densepose-sensing-server/Cargo.toml
[dependencies]
wifi-densepose-wifiscan = { path = "../wifi-densepose-wifiscan" }
```

`sensing-server` 使用 `wifi-densepose-wifiscan` 提供多 BSSID 扫描和信号处理功能。

### 5.4 外部系统交互

| 系统 | 交互方式 | 说明 |
|------|----------|------|
| Windows WLAN | `netsh.exe` 子进程 | Tier 1，同步阻塞 |
| Windows WLAN API | 预留 FFI 接口 | Tier 2（未来实现） |
| Linux 无线 | `iw` 子进程 | 需 CAP_NET_ADMIN |
| macOS CoreWLAN | Swift helper 二进制 | ADR-025，JSON 协议 |
| 日志系统 | `tracing` crate | 结构化日志输出 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 扫描速率限制

| 层级 | 当前速率 | 限制因素 |
|------|----------|----------|
| Tier 1 (netsh) | ~2 Hz | 子进程开销 + 驱动缓存 |
| Tier 2 (wlanapi) | ~2 Hz | 当前仍包装 netsh |
| 目标 | 10-20 Hz | 需原生 WLAN API FFI |

**风险**: 呼吸检测需要足够采样率（Nyquist: 1 Hz 信号需 >2 Hz），当前 2 Hz 处于临界状态。

#### 6.1.2 权限要求

| 平台 | 要求 | 影响 |
|------|------|------|
| Windows | 无 | 标准用户可运行 |
| Linux | CAP_NET_ADMIN | 通常需 root |
| macOS | `com.apple.wifi.scan` entitlement | Sonoma+ 真实 BSSID 被红码 |

#### 6.1.3 子载波映射稳定性

当 BSSID 过期（30 秒未观测）时，子载波映射会重建。这可能导致：
- 历史数据索引失效
- 指纹模板需要重新对齐

### 6.2 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 空扫描结果 | 返回空 Vec | 各适配器 `scan_sync()` |
| BSSID 满载 (32) | 静默忽略新 BSSID | `registry.rs:269` |
| 信号百分比 0% | 映射为 -100 dBm | `bssid.rs:195` |
| 信号百分比 100% | 映射为 -50 dBm | `bssid.rs:195` |
| 无效 MAC | 跳过该 BSSID | `netsh_scanner.rs:267` |
| 隐藏 SSID | 空字符串处理 | `netsh_scanner.rs:251` |
| 静态环境 | 预测门控返回 None | `predictive_gate.rs:69` |

### 6.3 改进建议

#### 6.3.1 短期（高优先级）

1. **原生 WLAN API FFI**
   - 实现 `wlanapi.dll` 绑定
   - 目标：消除子进程开销，达到 10-20 Hz
   - 关键 API: `WlanOpenHandle`, `WlanScan`, `WlanGetNetworkBssList`

2. **智能 BSSID 淘汰策略**
   - 当前：满载时静默忽略新 BSSID
   - 改进：淘汰方差最低的 BSSID（保留身体敏感 AP）

3. **子载波映射持久化**
   - 问题：过期重建导致指纹失效
   - 方案：基于 SSID+信道哈希的稳定映射

#### 6.3.2 中期

4. **自适应阈值**
   - 当前：固定阈值（gate_threshold = 0.05）
   - 改进：基于环境噪声统计的动态阈值（SONA 自适应）

5. **多频段融合**
   - 当前：各频段独立处理
   - 改进：2.4/5/6 GHz 联合优化，利用 6 GHz 更高分辨率

6. **GNN 相关器升级**
   - 当前：Pearson 相关 + BFS 聚类
   - 改进：集成 `ruvector-gnn` 进行消息传递

#### 6.3.3 长期

7. **Modern Hopfield 指纹存储**
   - 当前：余弦相似度
   - 改进：使用 `ruvector-nervous-system` 的关联记忆

8. **OscillatoryRouter 集成**
   - 当前：简单带通 IIR 滤波
   - 改进：专用呼吸频段路由器

9. **跨设备校准**
   - 问题：不同设备 RSSI 基准差异
   - 方案：自动校准模块

### 6.4 代码质量评估

| 指标 | 状态 | 说明 |
|------|------|------|
| unsafe 代码 | ❌ 禁止 | `#![forbid(unsafe_code)]` |
| 测试覆盖 | ✅ 高 | 内联测试覆盖主要路径 |
| 文档 | ✅ 完整 | 模块级和 API 文档 |
| 错误处理 | ✅ 良好 | 专用 `WifiScanError` 枚举 |
| 并发安全 | ✅ 良好 | `Send + Sync` 实现 |
| 性能 | ⚠️ 可接受 | 管道 >100 FPS，扫描受限 |

---

## 7. 参考文档

- `src/lib.rs`: 模块公开 API
- `src/domain/bssid.rs`: 核心值对象
- `src/domain/registry.rs`: 聚合根实现
- `src/pipeline/orchestrator.rs`: 管道编排
- `README.md`: 使用说明
- ADR-022: Multi-BSSID WiFi Sensing Architecture
- ADR-025: macOS CoreWLAN WiFi Sensing (ORCA)
