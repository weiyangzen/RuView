# wifi-densepose-wifiscan 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan`  
> **执行器**: kimi (k2p5)  
> **研究日期**: 2026-04-05  
> **文档版本**: v1.0

---

## 1. 场景与职责

### 1.1 模块定位

`wifi-densepose-wifiscan` 是 **WiFi DensePose Rust 项目** 中的 **BSSID Acquisition 有界上下文** (Bounded Context) 实现，遵循 ADR-022 架构决策记录。该 crate 负责将多 BSSID WiFi 扫描数据转换为可用于人体姿态感知增强的伪 CSI (Channel State Information) 帧。

### 1.2 核心职责

| 职责领域 | 具体描述 |
|---------|---------|
| **多平台 WiFi 扫描** | 支持 Windows (netsh/wlanapi)、macOS (CoreWLAN)、Linux (iw) 三平台 |
| **BSSID 身份管理** | MAC 地址解析、去重、合成 BSSID 生成 (macOS 隐私保护场景) |
| **信号数据标准化** | RSSI/dBm/百分比转换、频段识别、信道映射 |
| **伪 CSI 帧构造** | 将多 AP RSSI 数据组织为类 CSI 帧结构供下游处理 |
| **信号智能流水线** | 8 阶段处理流水线 (预测门控→注意力加权→相关分析→运动估计→呼吸提取→质量门控→指纹匹配→编排) |
| **增强感知输出** | 运动等级、呼吸率估计、姿态分类、信号质量评估 |

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────────┐
│                    Sensing Server (调用方)                       │
│         crates/wifi-densepose-sensing-server/src/main.rs        │
└───────────────────────────┬─────────────────────────────────────┘
                            │ uses: BssidRegistry, WindowsWifiPipeline
                            │       parse_netsh_output
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              wifi-densepose-wifiscan (本 crate)                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Adapter   │  │   Domain    │  │       Pipeline          │  │
│  │  (扫描实现)  │  │  (领域模型)  │  │    (8阶段信号处理)       │  │
│  │             │  │             │  │                         │  │
│  │ • Netsh     │  │ • BssidId   │  │ • PredictiveGate        │  │
│  │ • WlanApi   │  │ • BssidObs  │  │ • AttentionWeighter     │  │
│  │ • LinuxIw   │  │ • Registry  │  │ • BssidCorrelator       │  │
│  │ • MacosCore │  │ • Frame     │  │ • MotionEstimator       │  │
│  │             │  │ • Result    │  │ • BreathingExtractor    │  │
│  │             │  │             │  │ • QualityGate           │  │
│  │             │  │             │  │ • FingerprintMatcher    │  │
│  │             │  │             │  │ • Orchestrator          │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
│         ▲                                       │               │
│         │ implements                            │ produces      │
│         │                                       ▼               │
│  ┌─────────────┐                      ┌─────────────────────┐   │
│  │  WlanScanPort│                     │ EnhancedSensingResult│   │
│  │   (Port)    │                      │ • MotionEstimate     │   │
│  │             │                      │ • BreathingEstimate  │   │
│  │ scan()      │                      │ • PostureClass       │   │
│  │ connected() │                      │ • SignalQuality      │   │
│  └─────────────┘                      │ • Verdict            │   │
│                                       └─────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能模块 | 源文件 | 目的 | 关键特性 |
|---------|--------|------|---------|
| **Netsh 扫描器** | `adapter/netsh_scanner.rs` | Windows Tier-1 扫描实现 | 子进程调用 `netsh wlan show networks mode=bssid`，文本解析 |
| **WlanApi 扫描器** | `adapter/wlanapi_scanner.rs` | Windows Tier-2 扫描实现 | 异步支持、性能指标、未来原生 FFI 路径 |
| **Linux 扫描器** | `adapter/linux_scanner.rs` | Linux 平台支持 | `iw dev <iface> scan` 解析，支持缓存模式 |
| **macOS 扫描器** | `adapter/macos_scanner.rs` | macOS 平台支持 | CoreWLAN Swift 助手调用，BSSID 脱敏处理 |
| **BSSID 标识** | `domain/bssid.rs` | MAC 地址值对象 | 解析/序列化、频段推断、RSSI 转换 |
| **BSSID 注册表** | `domain/registry.rs` | 聚合根管理 | Welford 在线统计、子载波映射、过期清理 |
| **多 AP 帧** | `domain/frame.rs` | 伪 CSI 数据结构 | 幅度/相位/方差/历史记录 |
| **增强结果** | `domain/result.rs` | 流水线输出 | 运动/呼吸/姿态/质量/裁决 |
| **预测门控** | `pipeline/predictive_gate.rs` | Stage 1: 静态环境过滤 | EMA 残差检测，抑制无变化帧 |
| **注意力加权** | `pipeline/attention_weighter.rs` | Stage 2: BSSID 重要性 | Softmax 点积注意力机制 |
| **BSSID 相关器** | `pipeline/correlator.rs` | Stage 3: 空间相关性 | Pearson 相关系数、BFS 聚类 |
| **运动估计器** | `pipeline/motion_estimator.rs` | Stage 4: 运动强度 | 加权方差、EMA 平滑、四级分类 |
| **呼吸提取器** | `pipeline/breathing_extractor.rs` | Stage 5: 呼吸率估计 | IIR 带通滤波、过零检测 |
| **质量门控** | `pipeline/quality_gate.rs` | Stage 6: 信号质量 | 三过滤器 (结构/漂移/证据) |
| **指纹匹配器** | `pipeline/fingerprint_matcher.rs` | Stage 7: 姿态识别 | 余弦相似度、模板匹配 |
| **流水线编排器** | `pipeline/orchestrator.rs` | Stage 8: 整体协调 | 8 阶段串联、配置管理 |

### 2.2 关键设计决策

1. **Tier 架构**: Tier-1 (netsh 子进程) 用于兼容性，Tier-2 (wlanapi) 目标 10-20Hz 扫描率
2. **合成 BSSID**: macOS Sonoma+ 返回 `00:00:00:00:00:00` 时，使用 FNV-1a 哈希生成确定性合成 MAC
3. **伪 CSI 映射**: 将多 BSSID RSSI 映射为类 CSI 子载波结构，复用现有信号处理流水线
4. **纯 Rust 实现**: 无 unsafe 代码 (`#![forbid(unsafe_code)]`)，零拷贝解析

---

## 3. 具体技术实现

### 3.1 关键数据流

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           扫描数据流 (Windows 示例)                           │
└─────────────────────────────────────────────────────────────────────────────┘

  netsh wlan show networks mode=bssid
              │
              ▼
  ┌─────────────────────────┐
  │  SSID 1 : MyNetwork     │     文本解析 (行级状态机)
  │    BSSID 1 : aa:bb:cc.. │ ───────────────────────────►
  │      Signal : 84%       │                              │
  │      Channel : 36       │                              │
  └─────────────────────────┘                              ▼
                                                ┌─────────────────────┐
                                                │  Vec<BssidObservation>│
                                                │  • bssid: BssidId   │
                                                │  • rssi_dbm: f64    │
                                                │  • channel: u8      │
                                                │  • timestamp        │
                                                └──────────┬──────────┘
                                                           │
                                                           ▼
                                                ┌─────────────────────┐
                                                │   BssidRegistry     │
                                                │   .update()         │
                                                │                     │
                                                │  • Welford 统计     │
                                                │  • 历史环形缓冲区   │
                                                │  • 子载波索引分配   │
                                                └──────────┬──────────┘
                                                           │
                                                           ▼
                                                ┌─────────────────────┐
                                                │   MultiApFrame      │
                                                │   (伪 CSI 帧)        │
                                                │                     │
                                                │  • amplitudes[]     │
                                                │  • phases[]         │
                                                │  • per_bssid_variance│
                                                │  • histories[]      │
                                                └──────────┬──────────┘
                                                           │
                              ┌────────────────────────────┼────────────────────────────┐
                              │                            │                            │
                              ▼                            ▼                            ▼
                    ┌─────────────────┐          ┌─────────────────┐          ┌─────────────────┐
                    │  Stage 1-7      │          │  Stage 1-7      │          │  Stage 1-7      │
                    │  Pipeline       │          │  Pipeline       │          │  Pipeline       │
                    │  Processing     │          │  Processing     │          │  Processing     │
                    └────────┬────────┘          └────────┬────────┘          └────────┬────────┘
                             │                            │                            │
                             └────────────────────────────┼────────────────────────────┘
                                                          │
                                                          ▼
                                                ┌─────────────────────┐
                                                │ EnhancedSensingResult│
                                                │                     │
                                                │  motion: MotionEstimate
                                                │  breathing: Option<> │
                                                │  posture: Option<>   │
                                                │  signal_quality      │
                                                │  verdict: Permit/Deny│
                                                └─────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 BssidId (MAC 地址值对象)

```rust
// src/domain/bssid.rs:18-72
#[derive(Clone, Copy, Hash, Eq, PartialEq, Ord, PartialOrd)]
pub struct BssidId(pub [u8; 6]);

impl BssidId {
    pub fn from_bytes(bytes: &[u8]) -> Result<Self, WifiScanError>
    pub fn parse(s: &str) -> Result<Self, WifiScanError>  // "aa:bb:cc:dd:ee:ff"
    pub fn as_bytes(&self) -> &[u8; 6]
}
```

#### 3.2.2 BssidObservation (单次观测)

```rust
// src/domain/bssid.rs:166-188
pub struct BssidObservation {
    pub bssid: BssidId,        // MAC 地址
    pub rssi_dbm: f64,         // 信号强度 (dBm)
    pub signal_pct: f64,       // 信号质量 (0-100%)
    pub channel: u8,           // 802.11 信道
    pub band: BandType,        // 2.4/5/6 GHz
    pub radio_type: RadioType, // N/Ac/Ax/Be
    pub ssid: String,          // 网络名称
    pub timestamp: Instant,    // 观测时间
}

// 关键转换方法
impl BssidObservation {
    pub fn pct_to_dbm(pct: f64) -> f64 { (pct / 2.0) - 100.0 }
    pub fn rssi_to_amplitude(rssi_dbm: f64) -> f64 { 10.0_f64.powf((rssi_dbm + 100.0) / 20.0) }
    pub fn pseudo_phase(&self) -> f64 { (self.channel as f64 / 48.0) * PI }
}
```

#### 3.2.3 BssidRegistry (聚合根)

```rust
// src/domain/registry.rs:208-226
pub struct BssidRegistry {
    entries: HashMap<BssidId, BssidEntry>,  // BSSID 映射
    subcarrier_map: Vec<BssidId>,           // 有序子载波索引
    max_bssids: usize,                      // 最大容量 (默认 32)
    expiry_secs: u64,                       // 过期时间 (默认 30s)
}

// Welford 在线算法实现
pub struct RunningStats {
    count: u64,
    mean: f64,
    m2: f64,  // 平方差累加器
}
```

#### 3.2.4 MultiApFrame (伪 CSI 帧)

```rust
// src/domain/frame.rs:12-61
pub struct MultiApFrame {
    pub bssid_count: usize,
    pub rssi_dbm: Vec<f64>,           // dBm 值
    pub amplitudes: Vec<f64>,         // 线性幅度
    pub phases: Vec<f64>,             // 伪相位 (基于信道)
    pub per_bssid_variance: Vec<f64>, // Welford 方差
    pub histories: Vec<VecDeque<f64>>, // 历史 RSSI
    pub sample_rate_hz: f64,          // 估计采样率
    pub timestamp: Instant,
}
```

### 3.3 协议与命令

#### 3.3.1 Windows netsh 协议

```bash
# 执行的命令
netsh wlan show networks mode=bssid

# 输出格式示例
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

**解析策略**: 行级状态机，使用 `" : "` 分隔符避免 MAC 地址冒号混淆

#### 3.3.2 Linux iw 协议

```bash
# 执行的命令
iw dev wlan0 scan

# 输出格式示例
BSS aa:bb:cc:dd:ee:ff(on wlan0)
	freq: 5180
	signal: -52.00 dBm
	SSID: HomeNetwork
	DS Parameter set: channel 36
```

#### 3.3.3 macOS CoreWLAN 协议

```bash
# 执行的命令
mac_wifi --scan-once

# 输出格式 (JSON Lines)
{"ssid":"MyNetwork","bssid":"aa:bb:cc:dd:ee:ff","rssi":-52,"noise":-90,"channel":36,"band":"5GHz"}
```

**合成 BSSID 算法** (macOS 脱敏场景):
```rust
// src/adapter/macos_scanner.rs:186-203
fn synthetic_bssid(ssid: &str, channel: u8) -> BssidId {
    // FNV-1a 64-bit 哈希
    let mut hash: u64 = 0xcbf2_9ce4_8422_2325;
    for &byte in ssid.as_bytes() {
        hash ^= u64::from(byte);
        hash = hash.wrapping_mul(0x0100_0000_01b3);
    }
    hash ^= u64::from(channel);
    hash = hash.wrapping_mul(0x0100_0000_01b3);
    
    let mut mac = hash.to_le_bytes()[..6];
    // 设置本地管理位 (bit 1)，清除组播位 (bit 0)
    mac[0] = (mac[0] | 0x02) & 0xFE;
    BssidId(mac)
}
```

### 3.4 流水线算法详解

#### 3.4.1 Stage 1: PredictiveGate (预测门控)

```rust
// src/pipeline/predictive_gate.rs:46-74
pub fn gate(&mut self, amplitudes: &[f32]) -> Option<Vec<f32>> {
    let n = amplitudes.len().min(self.n_bssids);
    let mut residuals = vec![0.0f32; n];
    let mut max_residual = 0.0f32;

    for i in 0..n {
        if self.initialised[i] {
            // 计算残差: 实际值 - EMA 预测值
            residuals[i] = amplitudes[i] - self.predictions[i];
            max_residual = max_residual.max(residuals[i].abs());
            // 更新 EMA: alpha * 新值 + (1-alpha) * 旧预测
            self.predictions[i] = self.alpha * amplitudes[i] 
                                + (1.0 - self.alpha) * self.predictions[i];
        } else {
            // 首次观测: 种子化预测
            self.predictions[i] = amplitudes[i];
            self.initialised[i] = true;
            residuals[i] = amplitudes[i];
            max_residual = f32::MAX; // 强制传递第一帧
        }
    }

    // 阈值判断: 残差超过阈值才传递
    if max_residual > self.threshold {
        Some(residuals)
    } else {
        None  // 静态环境，抑制输出
    }
}
```

#### 3.4.2 Stage 2: AttentionWeighter (注意力加权)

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

    // Softmax 归一化
    let max_score = scores.iter().copied().fold(f32::NEG_INFINITY, f32::max);
    let sum_exp: f32 = scores.iter().map(|&s| (s - max_score).exp()).sum();
    for s in &mut scores {
        *s = (*s - max_score).exp() / sum_exp;
    }
    scores
}
```

#### 3.4.3 Stage 3: BssidCorrelator (相关分析)

```rust
// src/pipeline/correlator.rs:57-90
pub fn update(&mut self, amplitudes: &[f32]) -> CorrelationResult {
    // 1. 更新历史缓冲区
    for (i, &amp) in amplitudes.iter().enumerate().take(n) {
        self.histories[i].push(amp);
        if self.histories[i].len() > self.window {
            self.histories[i].remove(0);
        }
    }

    // 2. 计算 Pearson 相关系数矩阵
    let mut corr_matrix = vec![vec![0.0f32; n]; n];
    for i in 0..n {
        corr_matrix[i][i] = 1.0;
        for j in (i + 1)..n {
            let r = pearson_r(&self.histories[i], &self.histories[j]);
            corr_matrix[i][j] = r;
            corr_matrix[j][i] = r;
        }
    }

    // 3. BFS 聚类识别协同变化 BSSID 组
    let clusters = self.find_clusters(&corr_matrix, n);
    
    // 4. 计算空间多样性分数
    let diversity: Vec<f32> = (0..n)
        .map(|i| {
            let count = (0..n)
                .filter(|&j| j != i && corr_matrix[i][j].abs() > self.correlation_threshold)
                .count();
            count as f32 / (n.max(1) - 1) as f32
        })
        .collect();

    CorrelationResult { matrix: corr_matrix, clusters, diversity, n_active: n }
}
```

#### 3.4.4 Stage 4: MultiApMotionEstimator (运动估计)

```rust
// src/pipeline/motion_estimator.rs:55-116
pub fn estimate(
    &mut self,
    residuals: &[f32],
    weights: &[f32],
    diversity: &[f32],
) -> MotionEstimate {
    // 加权方差计算 (注意力权重 + 多样性权重)
    let mut weighted_sum = 0.0f32;
    let mut weight_total = 0.0f32;
    
    for (i, residual) in residuals.iter().enumerate() {
        let w = weights.get(i).copied().unwrap_or(1.0 / n as f32);
        let d = diversity.get(i).copied().unwrap_or(0.5);
        let combined_w = w * (0.5 + 0.5 * d);  // 组合权重
        weighted_sum += combined_w * residual.abs();
        weight_total += combined_w;
    }

    let weighted_variance = if weight_total > 1e-9 {
        weighted_sum / weight_total
    } else { 0.0 };

    // EMA 平滑
    self.ema_motion = self.alpha * weighted_variance 
                    + (1.0 - self.alpha) * self.ema_motion;

    // 四级分类
    let level = if self.ema_motion < self.threshold_minimal {
        MotionLevel::None
    } else if self.ema_motion < self.threshold_moderate {
        MotionLevel::Minimal
    } else if self.ema_motion < self.threshold_high {
        MotionLevel::Moderate
    } else {
        MotionLevel::High
    };

    MotionEstimate { score: self.ema_motion, level, weighted_variance, n_contributing }
}
```

#### 3.4.5 Stage 5: CoarseBreathingExtractor (呼吸提取)

```rust
// src/pipeline/breathing_extractor.rs:76-135
pub fn extract(&mut self, residuals: &[f32], weights: &[f32]) -> Option<BreathingEstimate> {
    // 1. 加权信号合成
    let weighted_signal: f32 = residuals
        .iter()
        .enumerate()
        .map(|(i, &r)| {
            let w = weights.get(i).copied().unwrap_or(1.0 / n as f32);
            r * w
        })
        .sum();

    // 2. IIR 带通滤波 (0.1-0.5 Hz 对应 6-30 BPM)
    let filtered = self.bandpass_filter(weighted_signal);
    self.filtered_history.push(filtered);

    // 3. 需要至少 10 秒数据
    if self.filtered_history.len() < min_samples {
        return None;
    }

    // 4. 过零检测计算频率
    let crossings = count_zero_crossings(&self.filtered_history);
    let duration_s = self.filtered_history.len() as f32 / self.sample_rate;
    let frequency_hz = crossings as f32 / (2.0 * duration_s);

    // 5. 验证频率在呼吸范围内
    if frequency_hz < self.freq_low || frequency_hz > self.freq_high {
        return None;
    }

    let bpm = frequency_hz * 60.0;
    let confidence = compute_confidence(&self.filtered_history);

    Some(BreathingEstimate { bpm, frequency_hz, confidence })
}
```

#### 3.4.6 Stage 6: QualityGate (质量门控)

```rust
// src/pipeline/quality_gate.rs:75-125
pub fn evaluate(
    &mut self,
    bssid_count: usize,
    mean_rssi_dbm: f64,
    mean_correlation: f64,
    motion_score: f32,
) -> QualityResult {
    // 过滤器 1: 结构完整性 (BSSID 数量)
    let structural_ok = bssid_count >= self.config.min_bssids;

    // 过滤器 2: RSSI 漂移检测
    let drift = if let Some(prev) = self.prev_mean_rssi {
        (mean_rssi_dbm - prev).abs()
    } else { 0.0 };
    self.prev_mean_rssi = Some(
        self.alpha * mean_rssi_dbm + (1.0 - self.alpha) * self.prev_mean_rssi.unwrap_or(mean_rssi_dbm)
    );
    let drift_detected = drift > self.config.drift_threshold;

    // 过滤器 3: 证据累积 (运动 + 相关性)
    let evidence_input = f64::from(motion_score) * 0.7 + mean_correlation * 0.3;
    self.evidence = self.evidence * self.config.evidence_decay + evidence_input;

    // 裁决逻辑
    let verdict = if !structural_ok {
        Verdict::Deny("insufficient BSSIDs".to_string())
    } else if self.evidence < self.config.evidence_threshold * 0.5 || drift_detected {
        Verdict::Defer  // 证据不足或环境漂移
    } else {
        Verdict::Permit
    };

    QualityResult { verdict, quality: compute_quality_score(...), drift_detected }
}
```

#### 3.4.7 Stage 7: FingerprintMatcher (指纹匹配)

```rust
// src/pipeline/fingerprint_matcher.rs:71-92
pub fn classify(&self, observation: &[f32]) -> Option<(PostureClass, f32)> {
    if self.templates.is_empty() || observation.len() != self.n_bssids {
        return None;
    }

    // 余弦相似度匹配
    let mut best_label = None;
    let mut best_sim = f32::NEG_INFINITY;

    for tmpl in &self.templates {
        let sim = cosine_similarity(&tmpl.pattern, observation);
        if sim > best_sim {
            best_sim = sim;
            best_label = Some(tmpl.label);
        }
    }

    match best_label {
        Some(label) if best_sim >= self.confidence_threshold => Some((label, best_sim)),
        _ => None,
    }
}

// 默认模板生成 (启发式)
pub fn generate_defaults(&mut self, baseline: &[f32]) {
    // Empty: 10% 幅度
    let empty: Vec<f32> = baseline.iter().map(|&a| a * 0.1).collect();
    // Standing: 每第 3 个 BSSID 提升 30%
    let standing: Vec<f32> = baseline.iter().enumerate()
        .map(|(i, &a)| if i % 3 == 0 { a * 1.3 } else { a }).collect();
    // Sitting: 偶数索引提升 20%，奇数降低 10%
    let sitting: Vec<f32> = baseline.iter().enumerate()
        .map(|(i, &a)| if i % 2 == 0 { a * 1.2 } else { a * 0.9 }).collect();
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
src/
├── lib.rs                    #  crate 根，公共导出
├── error.rs                  #  WifiScanError 枚举定义
├── port/
│   └── scan_port.rs          #  WlanScanPort trait (六边形架构端口)
├── domain/                   #  领域层 (DDD)
│   ├── mod.rs
│   ├── bssid.rs              #  BssidId, BssidObservation, BandType, RadioType
│   ├── frame.rs              #  MultiApFrame
│   ├── registry.rs           #  BssidRegistry, RunningStats (Welford)
│   └── result.rs             #  EnhancedSensingResult, MotionLevel, etc.
├── adapter/                  #  适配器层 (平台特定)
│   ├── mod.rs
│   ├── netsh_scanner.rs      #  NetshBssidScanner (Windows Tier-1)
│   ├── wlanapi_scanner.rs    #  WlanApiScanner (Windows Tier-2)
│   ├── linux_scanner.rs      #  LinuxIwScanner (Linux)
│   └── macos_scanner.rs      #  MacosCoreWlanScanner (macOS)
└── pipeline/                 #  信号智能流水线
    ├── mod.rs
    ├── orchestrator.rs       #  WindowsWifiPipeline (8阶段编排)
    ├── predictive_gate.rs    #  Stage 1: EMA 残差门控
    ├── attention_weighter.rs #  Stage 2: 注意力加权
    ├── correlator.rs         #  Stage 3: Pearson 相关 + BFS 聚类
    ├── motion_estimator.rs   #  Stage 4: 运动估计
    ├── breathing_extractor.rs#  Stage 5: 呼吸率提取 (IIR + 过零)
    ├── quality_gate.rs       #  Stage 6: 三过滤器质量门控
    └── fingerprint_matcher.rs#  Stage 7: 余弦相似度姿态匹配
```

### 4.2 关键调用链

#### 4.2.1 扫描调用链

```
sensing-server/src/main.rs:windows_wifi_task()
    │
    ├─► tokio::task::spawn_blocking()
    │       │
    │       ├─► std::process::Command::new("netsh")
    │       │       .args(["wlan", "show", "networks", "mode=bssid"])
    │       │
    │       └─► parse_netsh_bssid_output()  [lib.rs 导出]
    │               │
    │               └─► adapter/netsh_scanner.rs:parse_netsh_output()
    │                       │
    │                       ├─► try_parse_ssid_line()      [行解析]
    │                       ├─► try_parse_bssid_line()     [MAC 解析]
    │                       ├─► try_parse_signal_line()    [信号强度]
    │                       ├─► try_parse_band_line()      [频段]
    │                       └─► try_parse_channel_line()   [信道]
    │
    └─► BssidRegistry::update(&observations)   [domain/registry.rs]
            │
            ├─► BssidEntry::record()           [更新历史/统计]
            │       │
            │       └─► RunningStats::push()   [Welford 算法]
            │
            └─► BssidRegistry::expire()        [过期清理]
```

#### 4.2.2 流水线处理链

```
WindowsWifiPipeline::process(frame)     [pipeline/orchestrator.rs:131]
    │
    ├─► Stage 1: PredictiveGate::gate()          [predictive_gate.rs:46]
    │       └─► EMA 残差计算，阈值判断
    │
    ├─► Stage 2: AttentionWeighter::weight()     [attention_weighter.rs:34]
    │       └─► Scaled dot-product attention
    │
    ├─► Stage 3: BssidCorrelator::update()       [correlator.rs:45]
    │       └─► Pearson 相关矩阵 + BFS 聚类
    │
    ├─► Stage 4: MultiApMotionEstimator::estimate() [motion_estimator.rs:55]
    │       └─► 加权方差 + EMA 平滑 + 四级分类
    │
    ├─► Stage 5: CoarseBreathingExtractor::extract() [breathing_extractor.rs:79]
    │       └─► IIR 带通滤波 + 过零检测 (仅当 MotionLevel::Minimal)
    │
    ├─► Stage 6: QualityGate::evaluate()         [quality_gate.rs:75]
    │       └─► 结构/漂移/证据三过滤器
    │
    └─► Stage 7: FingerprintMatcher::classify()  [fingerprint_matcher.rs:72]
            └─► 余弦相似度姿态匹配
```

### 4.3 测试覆盖

| 模块 | 测试文件 | 关键测试 |
|-----|---------|---------|
| bssid.rs | 内联测试 | MAC 解析、频段推断、RSSI 转换 |
| frame.rs | 内联测试 | 帧构造、阈值检查、空帧处理 |
| registry.rs | 内联测试 | Welford 统计、注册表更新、过期清理 |
| result.rs | 内联测试 | 运动等级阈值、结果构造 |
| netsh_scanner.rs | 内联测试 (1167行) | 完整解析、边界情况、错误处理 |
| wlanapi_scanner.rs | 内联测试 | 指标计算、频率转换 |
| linux_scanner.rs | 内联测试 | iw 输出解析、频率转信道 |
| macos_scanner.rs | 内联测试 | JSON 解析、合成 BSSID |
| pipeline/* | 内联测试 | 各阶段单元测试 |
| orchestrator.rs | 内联测试 | 端到端流水线、吞吐量基准 (>100fps) |

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖图

```
wifi-densepose-wifiscan
    │
    ├─► tracing (workspace)         # 日志/追踪
    ├─► serde (optional)            # 序列化支持
    └─► tokio (optional, wlanapi)   # 异步运行时 (仅 Tier-2)

被依赖:
    ▲
    │
wifi-densepose-sensing-server
    (crates/wifi-densepose-sensing-server/Cargo.toml:44)
    [dependencies]
    wifi-densepose-wifiscan = { path = "../wifi-densepose-wifiscan" }
```

### 5.2 外部系统交互

| 外部系统 | 交互方式 | 平台 | 用途 |
|---------|---------|------|------|
| `netsh.exe` | 子进程 + stdout 解析 | Windows | Tier-1 WiFi 扫描 |
| `wlanapi.dll` | 预留 FFI 接口 (未来) | Windows | Tier-2 原生扫描 |
| `iw` 命令 | 子进程 + stdout 解析 | Linux | WiFi 扫描 |
| `mac_wifi` | 子进程 + JSON 解析 | macOS | CoreWLAN 封装 |
| WiFi 驱动 | 通过 OS API 间接 | All | RSSI/信道数据获取 |

### 5.3 特征标志 (Cargo Features)

```toml
[features]
default = ["serde", "pipeline"]
serde = ["dep:serde"]           # 启用序列化支持
pipeline = []                   # 启用 8 阶段流水线
wlanapi = ["dep:tokio"]         # 启用 Tier-2 异步扫描
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险项 | 严重程度 | 描述 | 缓解措施 |
|-------|---------|------|---------|
| **macOS BSSID 脱敏** | 中 | Sonoma+ 返回零 MAC，合成 BSSID 可能碰撞 | FNV-1a 哈希 + 本地管理位 |
| **Tier-1 扫描率限制** | 中 | netsh 子进程开销限制 ~2Hz | Tier-2 wlanapi 实现规划中 |
| **权限要求** | 中 | Linux `iw scan` 需 CAP_NET_ADMIN | 支持 `scan dump` 缓存模式 |
| **呼吸检测精度** | 低 | 2Hz 采样率限制呼吸检测精度 | 仅作粗略估计，需 Tier-2 提升采样率 |
| **流水线延迟** | 低 | 8 阶段处理引入帧延迟 | 实测 >100fps 吞吐量，延迟可忽略 |
| **指纹模板依赖** | 低 | 姿态识别需预存模板 | 支持启发式默认模板生成 |

### 6.2 边界条件

```rust
// 1. BSSID 容量边界
const DEFAULT_MAX_BSSIDS: usize = 32;   // registry.rs:230

// 2. 历史缓冲区边界
const DEFAULT_HISTORY_CAPACITY: usize = 128;  // registry.rs:147

// 3. 过期时间边界
const DEFAULT_EXPIRY_SECS: u64 = 30;    // registry.rs:233

// 4. 流水线最小 BSSID 要求
const min_bssids: usize = 3;            // orchestrator.rs:52

// 5. 呼吸检测最小数据要求
let min_samples = sample_rate * 10.0;   // breathing_extractor.rs:108 (10秒)

// 6. 运动等级阈值
threshold_minimal: 0.02,    // motion_estimator.rs:30
threshold_moderate: 0.10,
threshold_high: 0.30,
```

### 6.3 改进建议

#### 6.3.1 短期 (Phase 2)

1. **Tier-2 WlanApi FFI 实现**
   - 当前 `wlanapi_scanner.rs` 仅包装 netsh
   - 实现原生 `WlanOpenHandle`/`WlanGetNetworkBssList` FFI
   - 目标: 10-20Hz 扫描率

2. **配置外部化**
   - 当前阈值硬编码，建议支持运行时配置加载
   - 通过 `PipelineConfig` 已实现部分支持，可扩展文件配置

3. **更多单元测试**
   - 增加模糊测试 (proptest) 针对解析器
   - 增加跨平台集成测试

#### 6.3.2 中期 (Phase 3)

4. **RuVector 集成**
   - 当前为纯 Rust 实现，注释中预留 `ruvector-nervous-system` 集成点
   - `PredictiveGate` → `PredictiveLayer`
   - `FingerprintMatcher` → `ModernHopfield`

5. **动态阈值调整 (SONA)**
   - 实现自适应阈值基于环境噪声估计
   - 预留 `PredictiveGate::set_threshold()` 接口

6. **多接口支持**
   - 当前仅支持单接口扫描
   - 扩展支持多 WiFi 接口并发扫描

#### 6.3.3 长期 (Phase 4)

7. **CSI 数据融合**
   - 当前仅 RSSI，未来融合真实 CSI (相位信息)
   - 与 `wifi-densepose-signal` crate 深度集成

8. **机器学习增强**
   - 姿态识别从模板匹配升级为神经网络
   - 在线学习适应环境变化

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|-----|------|------|
| **类型安全** | ★★★★★ | 无 unsafe，完整错误处理 |
| **文档完整** | ★★★★★ | 详细 rustdoc，架构注释 |
| **测试覆盖** | ★★★★☆ | 单元测试充分，缺模糊测试 |
| **性能优化** | ★★★★☆ | Welford 在线算法，零拷贝解析 |
| **可维护性** | ★★★★★ | 清晰 DDD 分层，模块边界明确 |
| **可扩展性** | ★★★★☆ | Port/Adapter 模式支持新平台 |

---

## 7. 参考文档

- **ADR-022**: Multi-BSSID WiFi Scanning Architecture (Phase 2)
- **ADR-025**: ORCA — macOS CoreWLAN WiFi Sensing
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/`
- **调用方**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs:1456-1550`

---

*文档结束*
