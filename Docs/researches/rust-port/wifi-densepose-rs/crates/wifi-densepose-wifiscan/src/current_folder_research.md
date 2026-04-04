# wifi-densepose-wifiscan 深度研究文档

## 研究范围

本文档针对 `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src` 目录进行全面技术调研，涵盖源代码、配置、测试及上下游依赖关系。

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-wifiscan` 是 WiFi DensePose 系统的 **BSSID 获取领域层 (BSSID Acquisition Bounded Context)**，负责实现 ADR-022 架构中的多 BSSID WiFi 扫描与增强感知功能。

### 1.2 核心职责

| 职责领域 | 具体说明 |
|---------|---------|
| **多平台 WiFi 扫描** | 支持 Windows (netsh/wlanapi)、macOS (CoreWLAN)、Linux (iw) 三平台 |
| **BSSID 领域建模** | 定义 BSSID ID、观测值、频段、无线电类型等核心领域类型 |
| **伪 CSI 帧构建** | 将多 BSSID RSSI 数据转换为类 CSI 的 MultiApFrame |
| **信号智能流水线** | 8 阶段流水线处理：预测门控 → 注意力加权 → 相关性分析 → 运动估计 → 呼吸提取 → 质量门控 → 指纹匹配 → 编排器 |
| **增强感知输出** | 输出运动等级、呼吸率、姿态分类、信号质量等综合结果 |

### 1.3 架构角色

在整体系统中，本 crate 位于数据获取层与信号处理层之间：

```
[WiFi 硬件] → [平台扫描适配器] → [BssidRegistry] → [MultiApFrame] → [Pipeline] → [EnhancedSensingResult]
                ↑                        ↑                  ↑              ↑              ↓
           (Adapter层)            (Domain层)         (Frame层)     (Pipeline层)   (sensing-server)
```

---

## 2. 功能点目的

### 2.1 平台适配器 (Adapter)

#### 2.1.1 NetshBssidScanner (Tier 1 - Windows)
- **目的**: 通过 `netsh wlan show networks mode=bssid` 命令获取 WiFi 网络列表
- **特点**: 同步阻塞调用，约 2Hz 扫描频率，无需额外权限
- **适用场景**: 通用 Windows 环境，快速原型验证

#### 2.1.2 WlanApiScanner (Tier 2 - Windows)
- **目的**: 为将来原生 WLAN API FFI 调用做准备，目前包装 NetshBssidScanner
- **特点**: 支持异步扫描 (feature = "wlanapi")，内置扫描指标统计
- **目标频率**: 10-20 Hz (未来实现)

#### 2.1.3 MacosCoreWlanScanner (macOS)
- **目的**: 通过 Swift helper 二进制调用 CoreWLAN 框架
- **特点**: 处理 macOS Sonoma+ 的 BSSID 红码问题（生成合成 MAC）
- **依赖**: 外部 `mac_wifi` Swift 辅助程序

#### 2.1.4 LinuxIwScanner (Linux)
- **目的**: 通过 `iw dev <iface> scan` 获取扫描结果
- **特点**: 支持 `scan dump` 缓存模式（免 root），支持 2.4/5/6 GHz 全频段
- **权限**: 需要 CAP_NET_ADMIN 或 root

### 2.2 领域类型 (Domain)

#### 2.2.1 BssidId
- **功能**: 6 字节 IEEE 802.11 MAC 地址的强类型封装
- **关键方法**: `from_bytes()`, `parse()`, `as_bytes()`
- **格式**: `aa:bb:cc:dd:ee:ff`

#### 2.2.2 BssidObservation
- **功能**: 单次 BSSID 观测的完整记录
- **字段**: bssid, rssi_dbm, signal_pct, channel, band, radio_type, ssid, timestamp
- **转换方法**: `pct_to_dbm()`, `rssi_to_amplitude()`, `pseudo_phase()`

#### 2.2.3 BssidRegistry (聚合根)
- **功能**: 跟踪所有可见 BSSID，维护子载波映射
- **核心能力**:
  - 使用 Welford 在线算法计算运行统计
  - 128 样本环形缓冲区历史记录
  - 30 秒过期自动清理
  - 最大 32 个 BSSID 容量限制

#### 2.2.4 MultiApFrame
- **功能**: 单时刻所有 BSSID 的快照（伪 CSI 帧）
- **数据结构**: RSSI 向量、幅度向量、相位向量、方差向量、历史记录向量
- **用途**: 作为流水线输入的标准化数据格式

### 2.3 信号智能流水线 (Pipeline)

#### Stage 1: PredictiveGate (预测门控)
- **算法**: EMA (指数移动平均) 残差滤波
- **目的**: 抑制静态环境信号，仅传输显著变化帧
- **参数**: alpha=0.3, threshold=0.05

#### Stage 2: AttentionWeighter (注意力加权)
- **算法**: 缩放点积注意力 (Scaled Dot-Product Attention)
- **目的**: 识别对身体运动最敏感的 BSSID
- **机制**: Query=平均残差, Keys=各 BSSID 残差, Values=各 BSSID 幅度

#### Stage 3: BssidCorrelator (BSSID 相关性分析)
- **算法**: Pearson 相关系数 + BFS 聚类
- **目的**: 发现协同变化的 BSSID 群组（同一人体影响）
- **输出**: 相关性矩阵、聚类分配、空间多样性分数

#### Stage 4: MultiApMotionEstimator (运动估计)
- **算法**: 加权方差 + EMA 平滑
- **输出**: 运动分数 [0,1]、运动等级 (None/Minimal/Moderate/High)
- **阈值**: minimal=0.02, moderate=0.10, high=0.30

#### Stage 5: CoarseBreathingExtractor (呼吸提取)
- **算法**: 2 阶 IIR 带通滤波器 (0.1-0.5 Hz) + 过零率检测
- **条件**: 仅在 MotionLevel::Minimal 时启用
- **输出**: 呼吸率 (BPM)、置信度、频率 (Hz)

#### Stage 6: QualityGate (质量门控)
- **算法**: ruQu 三滤波器架构简化版
- **检查项**: 结构完整性 (BSSID 数量)、分布漂移 (RSSI 变化)、证据累积
- **判决**: Permit / Warn / Deny

#### Stage 7: FingerprintMatcher (指纹匹配)
- **算法**: 余弦相似度模板匹配
- **目的**: 姿态分类 (Empty/Standing/Sitting/LyingDown/Walking)
- **默认模板**: 基于基线信号自动生成 Empty/Standing/Sitting 模板

#### Stage 8: WindowsWifiPipeline (编排器)
- **功能**: 协调 1-7 阶段，组装 EnhancedSensingResult
- **配置**: PipelineConfig 支持全参数自定义

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// BSSID ID - 核心身份标识
pub struct BssidId(pub [u8; 6]);

// BSSID 观测 - 基本数据单元
pub struct BssidObservation {
    pub bssid: BssidId,
    pub rssi_dbm: f64,        // -30 to -90 dBm
    pub signal_pct: f64,      // 0-100%
    pub channel: u8,
    pub band: BandType,       // 2.4/5/6 GHz
    pub radio_type: RadioType, // N/Ac/Ax/Be
    pub ssid: String,
    pub timestamp: Instant,
}

// Welford 在线统计
pub struct RunningStats {
    count: u64,
    mean: f64,
    m2: f64,  // 平方差累加器
}

// BSSID 注册表条目
pub struct BssidEntry {
    pub id: BssidId,
    pub meta: BssidMeta,
    pub history: VecDeque<f64>,  // 128 样本环形缓冲
    pub stats: RunningStats,
    pub last_seen: Instant,
    pub subcarrier_idx: Option<usize>,
}

// 多 AP 帧 - 流水线输入
pub struct MultiApFrame {
    pub bssid_count: usize,
    pub rssi_dbm: Vec<f64>,
    pub amplitudes: Vec<f64>,      // 10^((rssi+100)/20)
    pub phases: Vec<f64>,          // (channel/48)*π
    pub per_bssid_variance: Vec<f64>,
    pub histories: Vec<VecDeque<f64>>,
    pub sample_rate_hz: f64,
    pub timestamp: Instant,
}
```

### 3.2 关键流程

#### 3.2.1 Netsh 输出解析流程

```
netsh wlan show networks mode=bssid
         ↓
    [原始文本输出]
         ↓
    parse_netsh_output()
         ↓
    [行级解析] ──→ SSID 头解析 ──→ BSSID 头解析 ──→ 字段解析
         ↓
    [BssidBlock 累加器] (mac, signal_pct, radio_type, band, channel)
         ↓
    into_observation() ──→ 百分比转 dBm ──→ 默认字段填充
         ↓
    Vec<BssidObservation>
```

**解析器特点**:
- 使用 `" : "` 分隔符避免 MAC 地址中的冒号干扰
- 容错设计：未知行静默跳过，缺失字段使用默认值
- 支持隐藏 SSID（空名称）、Unicode SSID、带冒号的 SSID

#### 3.2.2 流水线处理流程

```
MultiApFrame (amplitudes: Vec<f32>)
         ↓
    [Stage 1] PredictiveGate::gate()
         ↓ (返回 residuals 或 None 表示静态)
    [Stage 2] AttentionWeighter::weight()
         ↓ (返回 weighted, weights)
    [Stage 3] BssidCorrelator::update()
         ↓ (返回 CorrelationResult)
    [Stage 4] MultiApMotionEstimator::estimate()
         ↓ (返回 MotionEstimate)
    [Stage 5] CoarseBreathingExtractor::extract() [条件: motion == Minimal]
         ↓ (返回 Option<BreathingEstimate>)
    [Stage 6] QualityGate::evaluate()
         ↓ (返回 QualityResult)
    [Stage 7] FingerprintMatcher::classify() [可选]
         ↓ (返回 Option<PostureClass>)
    [组装] EnhancedSensingResult
```

### 3.3 协议与命令

#### 3.3.1 Windows Netsh 协议

**命令**: `netsh wlan show networks mode=bssid`

**输出格式**:
```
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

**解析规则**:
- SSID 行: `SSID <N> : <name>` (注意区分 BSSID)
- BSSID 行: `BSSID <N> : <mac>`
- Signal: 百分比值，支持 `%` 后缀可选
- Band: `2.4 GHz`, `5 GHz`, `6 GHz`
- Radio: `802.11n/ac/ax/be`

#### 3.3.2 Linux iw 协议

**命令**: `iw dev <iface> scan [dump]`

**输出格式**:
```
BSS aa:bb:cc:dd:ee:ff(on wlan0)
	freq: 5180
	signal: -52.00 dBm
	SSID: HomeNetwork
	DS Parameter set: channel 36
```

**解析规则**:
- BSS 行以 `"BSS "` 开头，后跟 MAC 地址
- 缩进行以 `\t` 开头
- 频率转信道算法覆盖 2.4/5/6 GHz

#### 3.3.3 macOS CoreWLAN 协议

**命令**: `mac_wifi --scan-once`

**输出格式**: JSON Lines
```json
{"ssid":"HomeNetwork","bssid":"aa:bb:cc:dd:ee:ff","rssi":-52,"noise":-90,"channel":36,"band":"5GHz"}
```

**合成 MAC 算法** (应对红码):
- 使用 FNV-1a 64 位哈希: `hash = FNV1a(ssid_bytes + channel)`
- 取前 6 字节，设置本地管理位: `mac[0] = (mac[0] | 0x02) & 0xFE`

### 3.4 算法细节

#### 3.4.1 Welford 在线算法

```rust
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
```

**优点**: 单次遍历，数值稳定，无需存储全部样本

#### 3.4.2 注意力机制

```rust
// 缩放点积: score = q·k / sqrt(d)
let scale = (self.dim as f32).sqrt();
let scores: Vec<f32> = keys.iter()
    .map(|key| {
        let dot: f32 = query.iter().zip(key.iter()).map(|(q, k)| q * k).sum();
        dot / scale
    })
    .collect();

// Softmax
let max_score = scores.iter().copied().fold(f32::NEG_INFINITY, f32::max);
let sum_exp: f32 = scores.iter().map(|&s| (s - max_score).exp()).sum();
for s in &mut scores {
    *s = (*s - max_score).exp() / sum_exp;
}
```

#### 3.4.3 Pearson 相关系数

```rust
fn pearson_r(x: &[f32], y: &[f32]) -> f32 {
    let n = x.len().min(y.len());
    let mean_x = x.iter().take(n).sum::<f32>() / n as f32;
    let mean_y = y.iter().take(n).sum::<f32>() / n as f32;
    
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
```

#### 3.4.4 IIR 带通滤波器

```rust
// 2 阶 Butterworth 带通，双线性变换近似
let omega_low = 2π * freq_low / sample_rate;
let omega_high = 2π * freq_high / sample_rate;
let bw = omega_high - omega_low;
let center = (omega_low + omega_high) / 2;

let r = 1.0 - bw / 2.0;
let cos_w0 = center.cos();

// y[n] = (1-r)*(x[n] - x[n-2]) + 2*r*cos(w0)*y[n-1] - r^2*y[n-2]
output = (1.0 - r) * (input - x2) + 2.0 * r * cos_w0 * y1 - r * r * y2;
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
src/
├── lib.rs                    #  crate 根，模块导出
├── error.rs                  #  WifiScanError 枚举定义
├── port/
│   ├── mod.rs                #  Port 模块声明
│   └── scan_port.rs          #  WlanScanPort trait 定义
├── domain/
│   ├── mod.rs                #  Domain 模块声明
│   ├── bssid.rs              #  BssidId, BssidObservation, BandType, RadioType
│   ├── frame.rs              #  MultiApFrame
│   ├── registry.rs           #  BssidRegistry, BssidEntry, RunningStats
│   └── result.rs             #  EnhancedSensingResult, MotionLevel, PostureClass
├── adapter/
│   ├── mod.rs                #  Adapter 模块声明，条件编译
│   ├── netsh_scanner.rs      #  NetshBssidScanner, parse_netsh_output
│   ├── wlanapi_scanner.rs    #  WlanApiScanner, ScanMetrics
│   ├── macos_scanner.rs      #  MacosCoreWlanScanner (cfg macos)
│   └── linux_scanner.rs      #  LinuxIwScanner (cfg linux)
└── pipeline/
    ├── mod.rs                #  Pipeline 模块声明，feature = "pipeline"
    ├── orchestrator.rs       #  WindowsWifiPipeline, PipelineConfig
    ├── predictive_gate.rs    #  PredictiveGate
    ├── attention_weighter.rs #  AttentionWeighter
    ├── correlator.rs         #  BssidCorrelator, CorrelationResult
    ├── motion_estimator.rs   #  MultiApMotionEstimator, MotionEstimate
    ├── breathing_extractor.rs#  CoarseBreathingExtractor, BreathingEstimate
    ├── quality_gate.rs       #  QualityGate, QualityResult, Verdict
    └── fingerprint_matcher.rs#  FingerprintMatcher, MatchResult
```

### 4.2 关键代码路径

#### 4.2.1 扫描入口路径

**Windows (Tier 1)**:
```
NetshBssidScanner::scan_sync()
  → Command::new("netsh").args(["wlan", "show", "networks", "mode=bssid"])
  → parse_netsh_output()
    → try_parse_ssid_line() / try_parse_bssid_line() / ...
    → BssidBlock::into_observation()
  → Vec<BssidObservation>
```

**Windows (Tier 2)**:
```
WlanApiScanner::scan() [impl WlanScanPort]
  → scan_instrumented()
    → NetshBssidScanner::scan_sync() [当前实现]
    → 更新 ScanMetrics
```

#### 4.2.2 流水线处理路径

```
WindowsWifiPipeline::process(frame: &MultiApFrame)
  → 检查 min_bssids
  → gate.gate(&amps_f32) [Stage 1]
  → attention.weight(&query, &keys, &values) [Stage 2]
  → correlator.update(&amps_f32) [Stage 3]
  → motion.estimate(&residuals, &weights, &corr.diversity) [Stage 4]
  → breathing.extract(&residuals, &weights) [Stage 5, 条件]
  → quality.evaluate(...) [Stage 6]
  → fingerprint.classify(&amps_f32) [Stage 7, 可选]
  → 组装 EnhancedSensingResult
```

#### 4.2.3 注册表更新路径

```
BssidRegistry::update(observations: &[BssidObservation])
  → 遍历观测值
    → 已知 BSSID: entry.record(obs) [更新统计和历史]
    → 新 BSSID: 创建 BssidEntry，分配 subcarrier_idx
  → expire(now) [清理过期条目]
    → 重建 subcarrier_map，重新索引
```

### 4.3 测试覆盖

| 模块 | 测试文件 | 关键测试 |
|-----|---------|---------|
| bssid.rs | 内联 #[cfg(test)] | BSSID 解析、BandType 推断、RSSI 转换 |
| frame.rs | 内联 | 帧构建、均值/方差计算 |
| registry.rs | 内联 | 注册表跟踪、容量限制、过期清理、Welford 统计 |
| netsh_scanner.rs | 内联 (1000+ 行测试) | 完整解析、边界条件、错误处理、多 SSID/BSSID |
| wlanapi_scanner.rs | 内联 | 频率转换、指标计算 |
| macos_scanner.rs | 内联 | JSON 解析、合成 MAC、信号百分比 |
| linux_scanner.rs | 内联 | iw 输出解析、频率转信道 |
| pipeline/* | 内联 | 各阶段单元测试、集成测试 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
wifi-densepose-wifiscan
    ↑
    ├── 被依赖: wifi-densepose-sensing-server (主调用方)
    │              └── main.rs: 使用 BssidRegistry, WindowsWifiPipeline
    │
    └── 同层依赖: (无直接依赖其他 crates)
```

### 5.2 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| tracing | 日志记录 | workspace |
| serde | 序列化支持 (optional) | workspace |
| tokio | 异步运行时 (optional, feature = "wlanapi") | workspace |

### 5.3 外部工具/命令

| 平台 | 命令 | 用途 |
|-----|------|------|
| Windows | `netsh wlan show networks mode=bssid` | Tier 1 扫描 |
| Windows | `wlanapi.dll` (未来) | Tier 2 原生 API |
| macOS | `mac_wifi --scan-once` | CoreWLAN 桥接 |
| Linux | `iw dev <iface> scan [dump]` | iw 扫描 |

### 5.4 调用方集成

在 `wifi-densepose-sensing-server/src/main.rs` 中的使用：

```rust
// ADR-022 Phase 3: Multi-BSSID pipeline integration
use wifi_densepose_wifiscan::{
    BssidRegistry, WindowsWifiPipeline,
};
use wifi_densepose_wifiscan::parse_netsh_output as parse_netsh_bssid_output;

// 在 AppStateInner 中 (推测):
// - BssidRegistry 用于跟踪可见 BSSID
// - WindowsWifiPipeline 用于处理 MultiApFrame
// - 输出集成到 SensingUpdate WebSocket 广播
```

**集成数据流**:
```
[WiFi 扫描] → BssidObservation[] → BssidRegistry::update()
                                         ↓
                              BssidRegistry::to_multi_ap_frame()
                                         ↓
                              MultiApFrame → WindowsWifiPipeline::process()
                                         ↓
                              EnhancedSensingResult → SensingUpdate
                                         ↓
                              WebSocket 广播到 UI
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 平台兼容性风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| macOS BSSID 红码 | 无法获取真实 MAC | 合成 MAC 算法，基于 SSID+Channel 确定性生成 |
| Linux 权限要求 | 普通用户无法扫描 | 支持 `scan dump` 缓存模式，文档说明 |
| Windows netsh 频率限制 | ~2Hz 扫描率 | Tier 2 架构预留，未来迁移到 wlanapi FFI |

#### 6.1.2 算法局限性

| 局限 | 说明 | 建议 |
|-----|------|------|
| 呼吸检测采样率 | Tier 1 的 2Hz 采样率限制呼吸检测精度 | 升级到 Tier 2 (10-20Hz) 或融合多源数据 |
| 姿态分类精度 | 基于余弦相似度的简单模板匹配 | 训练实际数据模板，或集成 ModernHopfield |
| 多人区分 | 当前无法区分多人 | 扩展聚类算法，结合空间位置信息 |

#### 6.1.3 安全与稳定性

| 风险 | 等级 | 说明 |
|-----|------|------|
| 命令注入 | 低 | netsh/iw 命令参数硬编码，无用户输入 |
| 进程挂起 | 中 | 子进程调用可能阻塞，建议添加超时 |
| 内存增长 | 低 | BssidRegistry 有容量限制 (32) 和过期机制 |

### 6.2 边界条件

#### 6.2.1 容量限制

```rust
// BssidRegistry
const DEFAULT_MAX_BSSIDS: usize = 32;      // 最大跟踪 BSSID
const DEFAULT_EXPIRY_SECS: u64 = 30;       // 过期时间
const DEFAULT_HISTORY_CAPACITY: usize = 128; // 每 BSSID 历史

// PipelineConfig
max_bssids: 32,
min_bssids: 3,  // 最少需要 3 个 BSSID
```

#### 6.2.2 数值范围

```rust
// RSSI 范围
signal_pct: 0.0 - 100.0
rssi_dbm: -100.0 - (-50.0)  // 典型范围

// 运动分数
motion.score: 0.0 - 1.0

// 质量分数
quality.score: 0.0 - 1.0
```

#### 6.2.3 错误处理边界

| 错误类型 | 处理方式 |
|---------|---------|
| 无效 MAC | `WifiScanError::InvalidMac` / `MacParseFailed` |
| 扫描失败 | `WifiScanError::ScanFailed` |
| BSSID 不足 | `WifiScanError::InsufficientBssids` |
| 子进程错误 | `WifiScanError::ProcessError` |
| 解析错误 | `WifiScanError::ParseError` |

### 6.3 改进建议

#### 6.3.1 短期改进 (Phase 2)

1. **扫描超时机制**
   ```rust
   // 建议添加
   Command::new("netsh")
       .args([...])
       .kill_on_drop(true)  // 或使用 tokio::time::timeout
   ```

2. **动态阈值调整**
   - 当前阈值固定，建议根据环境噪声自适应调整
   - 利用 SONA (Self-Optimizing Network Architecture) 框架

3. **更丰富的测试覆盖**
   - 添加集成测试（实际 WiFi 环境）
   - 模糊测试解析器

#### 6.3.2 中期改进 (Phase 3)

1. **Windows Tier 2 原生实现**
   ```rust
   // wlanapi.dll FFI 绑定
   extern "system" {
       fn WlanOpenHandle(...);
       fn WlanGetNetworkBssList(...);
   }
   ```

2. **多天线支持**
   - 当前仅使用 RSSI，可扩展为完整 CSI
   - 集成 `wifi-densepose-signal` crate 的 RuvSense

3. **在线学习**
   - 指纹模板在线更新
   - 用户反馈闭环

#### 6.3.3 长期改进

1. **GNN 替换相关性分析**
   - 使用 `ruvector-gnn` crate 的完整图神经网络
   - 训练专用模型

2. **跨设备融合**
   - 多设备 BSSID 数据融合
   - 分布式感知网络

3. **隐私增强**
   - 差分隐私处理 BSSID 数据
   - 本地联邦学习

### 6.4 性能特征

| 指标 | 当前值 | 目标值 |
|-----|-------|-------|
| 扫描频率 (Tier 1) | ~2 Hz | ~2 Hz |
| 扫描频率 (Tier 2) | ~2 Hz (当前) | 10-20 Hz |
| 流水线吞吐量 | >100 frames/sec | >1000 frames/sec |
| 内存占用 | <1 MB | <1 MB |
| 延迟 | <10 ms | <5 ms |

---

## 7. 总结

`wifi-densepose-wifiscan` 是一个设计精良的 Rust crate，实现了 WiFi DensePose 系统的 BSSID 获取与增强感知功能。其核心优势包括：

1. **跨平台支持**: Windows/macOS/Linux 三平台适配器
2. **领域驱动设计**: 清晰的 Bounded Context 划分，Hexagonal Architecture
3. **信号智能流水线**: 8 阶段处理，从原始 RSSI 到高级感知结果
4. **纯 Rust 实现**: 无 unsafe 代码，性能与安全性兼顾
5. **可测试性**: 全面的单元测试覆盖

主要改进方向集中在 Windows Tier 2 原生实现、多人检测能力、以及与其他 crates（如 `wifi-densepose-signal`）的深度集成。

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src*
*调用方分析: wifi-densepose-sensing-server/src/main.rs*
