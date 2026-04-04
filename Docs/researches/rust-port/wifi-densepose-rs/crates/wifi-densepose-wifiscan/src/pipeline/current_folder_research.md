# Pipeline 模块研究文档

> 研究对象：`rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/pipeline`
> 
> 执行器：kimi | 模型：k2p5
> 
> 研究时间：2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

Pipeline 模块是 **wifi-densepose-wifiscan** crate 的核心信号处理组件，实现了 **ADR-022** 架构文档中定义的 Phase 2 信号智能管道（Signal Intelligence Pipeline）。该模块将多 BSSID 的 RSSI 帧数据转换为人体存在检测、运动估计和粗略生命体征（呼吸率）估计。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **信号预处理** | 通过 EMA 残差门控过滤静态环境信号 |
| **注意力加权** | 识别对人体运动最敏感的 BSSID |
| **空间相关性分析** | 通过 Pearson 相关系数识别协同变化的 BSSID 集群 |
| **运动估计** | 基于加权残差方差估计运动强度和级别 |
| **呼吸提取** | 在静止状态下从信号中提取呼吸率 |
| **质量门控** | 三重过滤器评估信号质量（结构/漂移/证据） |
| **姿态匹配** | 通过余弦相似度匹配预设的姿态指纹模板 |
| **流程编排** | 协调 8 个阶段的完整处理流程 |

### 1.3 架构上下文

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           BSSID Acquisition (Bounded Context)               │
├─────────────────────────────────────────────────────────────────────────────┤
│  Adapter Layer                    │  Domain Layer                          │
│  ┌─────────────────────────────┐  │  ┌──────────────────────────────────┐  │
│  │ NetshBssidScanner           │  │  │ BssidRegistry (Aggregate Root)   │  │
│  │ WlanApiScanner              │──┼──┤ BssidEntry (Entity)              │  │
│  │ ...                         │  │  │ BssidObservation (Value Object)  │  │
│  └─────────────────────────────┘  │  └──────────────────────────────────┘  │
│              │                    │              │                         │
│              ▼                    │              ▼                         │
│  ┌─────────────────────────────┐  │  ┌──────────────────────────────────┐  │
│  │ BssidObservation[]          │──┼──┤ MultiApFrame (Value Object)      │  │
│  └─────────────────────────────┘  │  └──────────────────────────────────┘  │
│                                   │              │                         │
│                                   │              ▼                         │
│                                   │  ╔══════════════════════════════════╗  │
│                                   │  ║  PIPELINE (This Module)          ║  │
│                                   │  ║  ┌──────────┐ ┌──────────────┐   ║  │
│                                   │  ║  │Stage 1-7 │ │Orchestrator  │   ║  │
│                                   │  ║  │Processors│ │(Domain Svc)  │   ║  │
│                                   │  ║  └──────────┘ └──────────────┘   ║  │
│                                   │  ╚══════════════════════════════════╝  │
│                                   │              │                         │
│                                   │              ▼                         │
│                                   │  ┌──────────────────────────────────┐  │
│                                   │  │ EnhancedSensingResult            │  │
│                                   │  │ (Motion, Breathing, Posture)     │  │
│                                   │  └──────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 8 阶段处理流水线

| 阶段 | 模块 | 核心目的 | 技术方法 |
|------|------|----------|----------|
| 1 | `predictive_gate` | 抑制静态背景，仅传递人体相关变化 | EMA 预测残差门控 |
| 2 | `attention_weighter` | 识别对人体最敏感的 BSSID | Scaled Dot-Product Attention |
| 3 | `correlator` | 发现空间上协同变化的 BSSID 集群 | Pearson 相关 + BFS 聚类 |
| 4 | `motion_estimator` | 量化运动强度和级别 | 加权方差 + EMA 平滑 |
| 5 | `breathing_extractor` | 从静止信号中提取呼吸率 | IIR 带通滤波 + 过零率 |
| 6 | `quality_gate` | 评估输出数据质量 | 三重过滤器（结构/漂移/证据） |
| 7 | `fingerprint_matcher` | 识别预设姿态模式 | 余弦相似度模板匹配 |
| 8 | `orchestrator` | 协调各阶段，提供统一接口 | 领域服务编排 |

### 2.2 各阶段详细目的

#### Stage 1: Predictive Gate（预测门控）
- **目的**：消除静态环境信号，减少下游处理噪音
- **触发条件**：残差超过阈值（默认 0.05）时放行
- **数学基础**：EMA 预测器 `prediction[t] = α * x[t] + (1-α) * prediction[t-1]`

#### Stage 2: Attention Weighter（注意力加权）
- **目的**：动态识别哪些 BSSID 对人体存在最敏感
- **机制**：使用残差作为 query，计算与每个 BSSID 的注意力权重
- **输出**：归一化的注意力权重分布（softmax）

#### Stage 3: BSSID Correlator（空间相关器）
- **目的**：发现哪些 BSSID 协同变化（可能受同一个人影响）
- **方法**：滑动窗口 Pearson 相关系数 + 阈值聚类
- **输出**：相关矩阵、聚类标签、空间多样性分数

#### Stage 4: Motion Estimator（运动估计器）
- **目的**：量化整体运动强度和级别分类
- **输入**：残差、注意力权重、空间多样性
- **输出**：运动分数（0-1）和四级分类（None/Minimal/Moderate/High）

#### Stage 5: Breathing Extractor（呼吸提取器）
- **目的**：在静止状态下提取呼吸率
- **约束**：仅在 MotionLevel::Minimal 时启用
- **方法**：0.1-0.5 Hz 带通滤波 + 过零率频率估计

#### Stage 6: Quality Gate（质量门控）
- **目的**：评估输出数据的可靠性
- **三重过滤**：
  - 结构过滤：BSSID 数量检查
  - 漂移过滤：RSSI 基线漂移检测
  - 证据过滤：累积运动和相关性证据
- **输出**：Permit / Defer / Deny 判决

#### Stage 7: Fingerprint Matcher（指纹匹配器）
- **目的**：将当前信号模式与预设姿态模板匹配
- **模板**：Empty / Standing / Sitting / LyingDown / Walking
- **方法**：余弦相似度，阈值 0.5

#### Stage 8: Orchestrator（编排器）
- **目的**：提供统一的领域服务接口
- **职责**：协调各阶段、管理状态、转换数据格式

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 PipelineConfig（管道配置）

```rust
pub struct PipelineConfig {
    pub max_bssids: usize,           // 最大 BSSID 槽位数（默认 32）
    pub gate_threshold: f32,         // 残差门控阈值（默认 0.05）
    pub correlation_window: usize,   // 相关性窗口大小（默认 30 帧）
    pub correlation_threshold: f32,  // 相关性阈值（默认 0.7）
    pub min_bssids: usize,           // 最小 BSSID 数量（默认 3）
    pub enable_breathing: bool,      // 启用呼吸提取
    pub enable_fingerprint: bool,    // 启用指纹匹配
    pub sample_rate: f32,            // 采样率 Hz（默认 2.0）
}
```

#### 3.1.2 WindowsWifiPipeline（管道主体）

```rust
pub struct WindowsWifiPipeline {
    gate: PredictiveGate,              // Stage 1
    attention: AttentionWeighter,      // Stage 2
    correlator: BssidCorrelator,       // Stage 3
    motion: MultiApMotionEstimator,    // Stage 4
    breathing: CoarseBreathingExtractor, // Stage 5
    quality: QualityGate,              // Stage 6
    fingerprint: FingerprintMatcher,   // Stage 7
    config: PipelineConfig,
    fingerprints_initialised: bool,
    frame_count: u64,
}
```

#### 3.1.3 MultiApFrame（输入帧）

```rust
pub struct MultiApFrame {
    pub bssid_count: usize,
    pub rssi_dbm: Vec<f64>,           // dBm 值
    pub amplitudes: Vec<f64>,         // 线性幅度 10^((rssi+100)/20)
    pub phases: Vec<f64>,             // 伪相位 (channel/48)*π
    pub per_bssid_variance: Vec<f64>, // 每 BSSID 方差
    pub histories: Vec<VecDeque<f64>>, // 历史记录
    pub sample_rate_hz: f64,
    pub timestamp: Instant,
}
```

#### 3.1.4 EnhancedSensingResult（输出结果）

```rust
pub struct EnhancedSensingResult {
    pub motion: MotionEstimate,       // 运动估计
    pub breathing: Option<BreathingEstimate>, // 呼吸估计
    pub posture: Option<PostureClass>, // 姿态分类
    pub signal_quality: SignalQuality, // 信号质量
    pub bssid_count: usize,
    pub verdict: Verdict,             // 质量判决
}
```

### 3.2 关键算法实现

#### 3.2.1 EMA 预测残差门控（Stage 1）

```rust
pub fn gate(&mut self, amplitudes: &[f32]) -> Option<Vec<f32>> {
    let mut residuals = vec![0.0f32; n];
    let mut max_residual = 0.0f32;

    for i in 0..n {
        if self.initialised[i] {
            // 计算预测残差
            residuals[i] = amplitudes[i] - self.predictions[i];
            max_residual = max_residual.max(residuals[i].abs());
            // 更新 EMA 预测
            self.predictions[i] = self.alpha * amplitudes[i] 
                                  + (1.0 - self.alpha) * self.predictions[i];
        } else {
            // 首次观测：初始化预测
            self.predictions[i] = amplitudes[i];
            self.initialised[i] = true;
            max_residual = f32::MAX; // 首次总是放行
        }
    }

    // 门控决策
    if max_residual > self.threshold {
        Some(residuals)
    } else {
        None  // 静态环境，无人体存在
    }
}
```

**关键参数**：
- `alpha = 0.3`：EMA 平滑因子
- `threshold = 0.05`：残差门控阈值

#### 3.2.2 Scaled Dot-Product Attention（Stage 2）

```rust
fn compute_scores(&self, query: &[f32], keys: &[Vec<f32>]) -> Vec<f32> {
    let scale = (self.dim as f32).sqrt();
    let mut scores: Vec<f32> = keys
        .iter()
        .map(|key| {
            let dot: f32 = query.iter().zip(key.iter()).map(|(q, k)| q * k).sum();
            dot / scale  // 缩放
        })
        .collect();

    // Softmax 归一化（数值稳定版本）
    let max_score = scores.iter().copied().fold(f32::NEG_INFINITY, f32::max);
    let sum_exp: f32 = scores.iter().map(|&s| (s - max_score).exp()).sum();
    for s in &mut scores {
        *s = (*s - max_score).exp() / sum_exp;
    }
    scores
}
```

**使用方式**：
- Query：平均残差绝对值 `[mean_residual]`
- Keys：每个 BSSID 的残差 `[residual[i]]`
- Values：每个 BSSID 的幅度 `[amplitude[i]]`

#### 3.2.3 Pearson 相关系数（Stage 3）

```rust
fn pearson_r(x: &[f32], y: &[f32]) -> f32 {
    let n = x.len().min(y.len());
    if n < 2 { return 0.0; }
    let n_f = n as f32;

    let mean_x: f32 = x.iter().take(n).sum::<f32>() / n_f;
    let mean_y: f32 = y.iter().take(n).sum::<f32>() / n_f;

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

    let denom = (var_x * var_y).sqrt();
    if denom < 1e-12 { 0.0 } else { cov / denom }
}
```

**聚类算法**：基于阈值的 BFS 连通分量

```rust
fn find_clusters(&self, corr: &[Vec<f32>], n: usize) -> Vec<usize> {
    let mut cluster_id = vec![0usize; n];
    let mut next_cluster = 0usize;
    let mut assigned = vec![false; n];

    for i in 0..n {
        if assigned[i] { continue; }
        cluster_id[i] = next_cluster;
        assigned[i] = true;

        // BFS：将相关的 BSSID 分配到同一聚类
        let mut queue = vec![i];
        while let Some(current) = queue.pop() {
            for j in 0..n {
                if !assigned[j] && corr[current][j].abs() > self.correlation_threshold {
                    cluster_id[j] = next_cluster;
                    assigned[j] = true;
                    queue.push(j);
                }
            }
        }
        next_cluster += 1;
    }
    cluster_id
}
```

#### 3.2.4 运动估计（Stage 4）

```rust
pub fn estimate(&mut self, residuals: &[f32], weights: &[f32], diversity: &[f32]) 
    -> MotionEstimate {
    // 加权残差方差
    let mut weighted_sum = 0.0f32;
    let mut weight_total = 0.0f32;
    let mut n_contributing = 0usize;

    for (i, residual) in residuals.iter().enumerate() {
        let w = weights.get(i).copied().unwrap_or(1.0 / n as f32);
        let d = diversity.get(i).copied().unwrap_or(0.5);
        // 结合注意力权重和空间多样性
        let combined_w = w * (0.5 + 0.5 * d);
        weighted_sum += combined_w * residual.abs();
        weight_total += combined_w;

        if residual.abs() > 0.001 {
            n_contributing += 1;
        }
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

**阈值配置**：
- `threshold_minimal = 0.02`
- `threshold_moderate = 0.10`
- `threshold_high = 0.30`

#### 3.2.5 IIR 带通滤波器（Stage 5）

```rust
fn bandpass_filter(&mut self, input: f32) -> f32 {
    let state = &mut self.filter_state;

    // 双线性变换近似的 Butterworth 带通系数
    let omega_low = 2.0 * PI * self.freq_low / self.sample_rate;
    let omega_high = 2.0 * PI * self.freq_high / self.sample_rate;
    let bw = omega_high - omega_low;
    let center = f32::midpoint(omega_low, omega_high);

    let r = 1.0 - bw / 2.0;
    let cos_w0 = center.cos();

    // 2阶 IIR 差分方程
    // y[n] = (1-r)*(x[n] - x[n-2]) + 2*r*cos(w0)*y[n-1] - r^2*y[n-2]
    let output = (1.0 - r) * (input - state.x2) 
                 + 2.0 * r * cos_w0 * state.y1 
                 - r * r * state.y2;

    // 更新状态
    state.x2 = state.x1;
    state.x1 = input;
    state.y2 = state.y1;
    state.y1 = output;

    output
}
```

**滤波器参数**：
- `freq_low = 0.1 Hz`（6 BPM）
- `freq_high = 0.5 Hz`（30 BPM）
- 覆盖正常呼吸频率范围（12-20 BPM）

**呼吸率计算**：

```rust
fn count_zero_crossings(signal: &[f32]) -> usize {
    signal.windows(2).filter(|w| w[0] * w[1] < 0.0).count()
}

// 频率 = 过零次数 / (2 * 持续时间)
let frequency_hz = crossings as f32 / (2.0 * duration_s);
let bpm = frequency_hz * 60.0;
```

#### 3.2.6 三重质量门控（Stage 6）

```rust
pub fn evaluate(&mut self, bssid_count: usize, mean_rssi_dbm: f64, 
                mean_correlation: f64, motion_score: f32) -> QualityResult {
    // 过滤器 1：结构检查
    let structural_ok = bssid_count >= self.config.min_bssids;

    // 过滤器 2：漂移检测
    let drift = if let Some(prev) = self.prev_mean_rssi {
        (mean_rssi_dbm - prev).abs()
    } else { 0.0 };
    self.prev_mean_rssi = Some(...EMA 更新...);
    let drift_detected = drift > self.config.drift_threshold;

    // 过滤器 3：证据累积
    let evidence_input = f64::from(motion_score) * 0.7 + mean_correlation * 0.3;
    self.evidence = self.evidence * self.config.evidence_decay + evidence_input;

    // 质量分数计算
    let quality = compute_quality_score(bssid_count, motion_score, mean_correlation, drift_detected);

    // 判决逻辑
    let verdict = if !structural_ok {
        Verdict::Deny("insufficient BSSIDs".to_string())
    } else if self.evidence < self.config.evidence_threshold * 0.5 || drift_detected {
        Verdict::Defer
    } else {
        Verdict::Permit
    };

    QualityResult { verdict, quality, drift_detected }
}
```

**质量分数计算**：

```rust
fn compute_quality_score(n_active: usize, weighted_variance: f64, 
                         mean_correlation: f64, drift: bool) -> f64 {
    let bssid_factor = (n_active as f64 / 10.0).min(1.0);
    let evidence_factor = (weighted_variance * 10.0).min(1.0);
    let corr_factor = 1.0 - (mean_correlation - 0.5).abs() * 2.0;
    let drift_penalty = if drift { 0.7 } else { 1.0 };

    let raw = (bssid_factor * 0.3 + evidence_factor * 0.4 + corr_factor.max(0.0) * 0.3) 
              * drift_penalty;
    raw.clamp(0.0, 1.0)
}
```

#### 3.2.7 余弦相似度指纹匹配（Stage 7）

```rust
fn cosine_similarity(a: &[f32], b: &[f32]) -> f32 {
    let n = a.len().min(b.len());
    if n == 0 { return 0.0; }

    let mut dot = 0.0f32;
    let mut norm_a = 0.0f32;
    let mut norm_b = 0.0f32;

    for i in 0..n {
        dot += a[i] * b[i];
        norm_a += a[i] * a[i];
        norm_b += b[i] * b[i];
    }

    let denom = (norm_a * norm_b).sqrt();
    if denom < 1e-12 { 0.0 } else { dot / denom }
}
```

**默认模板生成**：

```rust
pub fn generate_defaults(&mut self, baseline: &[f32]) {
    // Empty：极低幅度（仅背景噪音）
    let empty: Vec<f32> = baseline.iter().map(|&a| a * 0.1).collect();
    
    // Standing：部分 BSSID 中等扰动
    let standing: Vec<f32> = baseline
        .iter()
        .enumerate()
        .map(|(i, &a)| if i % 3 == 0 { a * 1.3 } else { a })
        .collect();
    
    // Sitting：不同扰动模式
    let sitting: Vec<f32> = baseline
        .iter()
        .enumerate()
        .map(|(i, &a)| if i % 2 == 0 { a * 1.2 } else { a * 0.9 })
        .collect();
}
```

### 3.3 完整处理流程（Orchestrator）

```rust
pub fn process(&mut self, frame: &MultiApFrame) -> EnhancedSensingResult {
    self.frame_count += 1;
    let n = frame.bssid_count;
    
    // f64 -> f32 转换
    let amps_f32: Vec<f32> = frame.amplitudes.iter().map(|&a| a as f32).collect();

    // 初始化指纹模板（首次有足够 BSSID 时）
    if !self.fingerprints_initialised && amps_f32.len() == self.config.max_bssids {
        self.fingerprint.generate_defaults(&amps_f32);
        self.fingerprints_initialised = true;
    }

    // 检查最小 BSSID 数量
    if n < self.config.min_bssids {
        return Self::make_empty_result(frame, n);
    }

    // === Stage 1: 预测门控 ===
    let Some(residuals) = self.gate.gate(&amps_f32) else {
        return Self::make_empty_result(frame, n);  // 静态环境
    };

    // === Stage 2: 注意力加权 ===
    let mean_residual = residuals.iter().map(|r| r.abs()).sum::<f32>() / residuals.len().max(1) as f32;
    let query = vec![mean_residual];
    let keys: Vec<Vec<f32>> = residuals.iter().map(|&r| vec![r]).collect();
    let values: Vec<Vec<f32>> = amps_f32.iter().map(|&a| vec![a]).collect();
    let (_weighted, weights) = self.attention.weight(&query, &keys, &values);

    // === Stage 3: 空间相关性 ===
    let corr = self.correlator.update(&amps_f32);

    // === Stage 4: 运动估计 ===
    let motion = self.motion.estimate(&residuals, &weights, &corr.diversity);

    // === Stage 5: 呼吸提取（仅静止时）===
    let breathing = if self.config.enable_breathing && motion.level == MotionLevel::Minimal {
        self.breathing.extract(&residuals, &weights)
    } else { None };

    // === Stage 6: 质量门控 ===
    let quality_result = self.quality.evaluate(
        n, frame.mean_rssi(), f64::from(corr.mean_correlation()), motion.score,
    );

    // === Stage 7: 指纹匹配 ===
    let posture = if self.config.enable_fingerprint {
        self.fingerprint.classify(&amps_f32).map(|(p, _sim)| p)
    } else { None };

    // 统计身体敏感 BSSID 数量
    let avg_weight = 1.0 / n.max(1) as f32;
    let sensitive_count = weights.iter().filter(|&&w| w > avg_weight * 1.5).count();

    // 构建输出结果
    EnhancedSensingResult {
        motion: DomainMotionEstimate { ... },
        breathing: domain_breathing,
        posture,
        signal_quality: SignalQuality { ... },
        bssid_count: n,
        verdict: domain_verdict,
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/pipeline/
├── mod.rs                    # 模块入口，阶段说明
├── orchestrator.rs           # Stage 8: 管道编排器（432 行）
├── predictive_gate.rs        # Stage 1: EMA 预测门控（141 行）
├── attention_weighter.rs     # Stage 2: 注意力加权（129 行）
├── correlator.rs             # Stage 3: BSSID 相关器（267 行）
├── motion_estimator.rs       # Stage 4: 运动估计器（210 行）
├── breathing_extractor.rs    # Stage 5: 呼吸提取器（277 行）
├── quality_gate.rs           # Stage 6: 质量门控（261 行）
└── fingerprint_matcher.rs    # Stage 7: 指纹匹配器（288 行）
```

### 4.2 关键代码路径

#### 4.2.1 入口点

| 路径 | 文件 | 行号 | 说明 |
|------|------|------|------|
| `pipeline::WindowsWifiPipeline::new()` | `orchestrator.rs` | 88-93 | 默认构造函数 |
| `pipeline::WindowsWifiPipeline::with_config()` | `orchestrator.rs` | 101-125 | 自定义配置构造 |
| `pipeline::WindowsWifiPipeline::process()` | `orchestrator.rs` | 127-233 | 主处理入口 |

#### 4.2.2 各阶段实现

| 阶段 | 关键函数 | 文件 | 行号 |
|------|----------|------|------|
| Stage 1 | `PredictiveGate::gate()` | `predictive_gate.rs` | 46-74 |
| Stage 2 | `AttentionWeighter::weight()` | `attention_weighter.rs` | 34-58 |
| Stage 2 | `AttentionWeighter::compute_scores()` | `attention_weighter.rs` | 61-79 |
| Stage 3 | `BssidCorrelator::update()` | `correlator.rs` | 45-90 |
| Stage 3 | `pearson_r()` | `correlator.rs` | 170-199 |
| Stage 3 | `BssidCorrelator::find_clusters()` | `correlator.rs` | 92-119 |
| Stage 4 | `MultiApMotionEstimator::estimate()` | `motion_estimator.rs` | 55-116 |
| Stage 5 | `CoarseBreathingExtractor::extract()` | `breathing_extractor.rs` | 79-135 |
| Stage 5 | `CoarseBreathingExtractor::bandpass_filter()` | `breathing_extractor.rs` | 137-161 |
| Stage 5 | `count_zero_crossings()` | `breathing_extractor.rs` | 211-213 |
| Stage 6 | `QualityGate::evaluate()` | `quality_gate.rs` | 75-125 |
| Stage 6 | `compute_quality_score()` | `quality_gate.rs` | 171-193 |
| Stage 7 | `FingerprintMatcher::classify()` | `fingerprint_matcher.rs` | 71-92 |
| Stage 7 | `cosine_similarity()` | `fingerprint_matcher.rs` | 169-192 |
| Stage 7 | `FingerprintMatcher::generate_defaults()` | `fingerprint_matcher.rs` | 111-139 |

#### 4.2.3 测试路径

| 测试类型 | 文件 | 测试函数 |
|----------|------|----------|
| 管道整体 | `orchestrator.rs` | `pipeline_creates_ok`, `static_signal_returns_deny_after_learning`, `pipeline_throughput_benchmark` |
| Stage 1 | `predictive_gate.rs` | `static_signal_is_gated`, `changing_signal_transmits` |
| Stage 2 | `attention_weighter.rs` | `higher_residual_gets_more_weight`, `scores_sum_to_one` |
| Stage 3 | `correlator.rs` | `correlator_detects_covarying_bssids`, `pearson_perfect_correlation` |
| Stage 4 | `motion_estimator.rs` | `large_residuals_yield_high_motion`, `ema_smooths_transients` |
| Stage 5 | `breathing_extractor.rs` | `sinusoidal_breathing_detected`, `zero_crossings_count` |
| Stage 6 | `quality_gate.rs` | `evaluate_with_good_signal`, `too_few_bssids_denied` |
| Stage 7 | `fingerprint_matcher.rs` | `store_and_recall`, `cosine_similarity_identical` |

### 4.3 领域类型定义

| 类型 | 文件 | 说明 |
|------|------|------|
| `MultiApFrame` | `domain/frame.rs` | 管道输入帧 |
| `EnhancedSensingResult` | `domain/result.rs` | 管道输出结果 |
| `MotionLevel` | `domain/result.rs` | 运动级别枚举 |
| `MotionEstimate` | `domain/result.rs` | 运动估计结构 |
| `BreathingEstimate` | `domain/result.rs` | 呼吸估计结构 |
| `PostureClass` | `domain/result.rs` | 姿态类别枚举 |
| `SignalQuality` | `domain/result.rs` | 信号质量结构 |
| `Verdict` | `domain/result.rs` | 质量判决枚举 |
| `BssidRegistry` | `domain/registry.rs` | 聚合根，生成输入帧 |
| `RunningStats` | `domain/registry.rs` | Welford 在线统计 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
pipeline/
├── 依赖 domain::frame::MultiApFrame
├── 依赖 domain::result::{EnhancedSensingResult, MotionEstimate, MotionLevel, ...}
├── 依赖 domain::registry::BssidRegistry (输入帧来源)
└── 被 lib.rs 条件导出 (feature = "pipeline")
```

### 5.2 Crate 级依赖

**Cargo.toml 依赖**：

```toml
[dependencies]
tracing.workspace = true      # 日志/追踪
serde = { workspace = true, optional = true }  # 序列化
tokio = { workspace = true, optional = true }  # 异步运行时

[features]
default = ["serde", "pipeline"]
pipeline = []                 # 本模块的 feature flag
wlanapi = ["dep:tokio"]       # Tier 2 异步扫描
```

**注意**：Pipeline 模块本身仅使用标准库，无外部算法库依赖。所有数学运算（attention、correlation、filtering）均为纯 Rust 实现。

### 5.3 调用方上下文

```
调用链：

Adapter (Netsh/WlanApi)
    ↓ BssidObservation[]
BssidRegistry::update()
    ↓ MultiApFrame
WindowsWifiPipeline::process()  ← 入口
    ↓ EnhancedSensingResult
Sensing Output Bounded Context
    ↓ UI 展示
```

### 5.4 与 RuVector 的关系

代码注释表明未来计划集成 `ruvector-*` crate：

| 当前实现 | 未来替换 | 说明 |
|----------|----------|------|
| `PredictiveGate` | `ruvector_nervous_system::PredictiveLayer` | 更复杂的预测模型 |
| `AttentionWeighter` | `ruvector_attention::ScaledDotProductAttention` | 优化的 attention 实现 |
| `BssidCorrelator` | `ruvector_layer::RuvectorLayer` (GNN) | 图神经网络消息传递 |
| `CoarseBreathingExtractor` | `OscillatoryRouter` | 专业的振荡信号路由 |
| `QualityGate` | `ruqu::FilterPipeline` | 专业质量门控 |
| `FingerprintMatcher` | `ruvector_nervous_system::ModernHopfield` | Hopfield 联想记忆 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 精度损失风险

**问题**：多处使用 `#[allow(clippy::cast_precision_loss)]` 进行 f64→f32 转换

**位置**：
- `orchestrator.rs:138`：`amplitudes.iter().map(|&a| a as f32)`
- `orchestrator.rs:163`：`residuals.len().max(1) as f32`
- `orchestrator.rs:199`：`n.max(1) as f32`

**影响**：RSSI 动态范围约 60dB（-90 到 -30 dBm），f32 精度足够，但累积误差可能影响长期统计。

#### 6.1.2 除零风险

**问题**：多处除法未完全防护除零

**位置**：
- `attention_weighter.rs:63`：`dot / scale`（scale = sqrt(dim)，dim=1 时 scale=1.0，安全）
- `correlator.rs:80`：`count as f32 / (n.max(1) - 1) as f32`（n=1 时分母为 0）

**实际影响**：`diversity` 计算在 n=1 时会产生 0/0 = NaN，但代码使用 `max(1)` 部分缓解。

#### 6.1.3 数值稳定性

**问题**：
- `pearson_r` 中 `denom < 1e-12` 的阈值可能过于宽松
- `cosine_similarity` 中 `denom < 1e-12` 同样问题

#### 6.1.4 状态管理风险

**问题**：`WindowsWifiPipeline` 包含大量可变状态，reset 可能不完整

**缓解**：测试覆盖 `reset_clears_state`，验证各组件 reset 行为。

### 6.2 边界条件

| 边界 | 行为 | 测试覆盖 |
|------|------|----------|
| BSSID 数量 < min_bssids | 返回 Deny 判决 | `too_few_bssids_returns_deny` |
| BSSID 数量 = 0 | 空结果，Deny 判决 | `empty_frame_handles_gracefully`（domain 层） |
| 静态信号（无变化） | 被门控，返回 Deny | `static_signal_returns_deny_after_learning` |
| 首次帧 | 总是放行（初始化预测） | `first_frame_increments_count` |
| 呼吸提取数据不足 | 返回 None | `insufficient_history_returns_none` |
| 运动级别非 Minimal | 跳过呼吸提取 | 代码逻辑：line 176-180 |
| 指纹未初始化 | 姿态返回 None | 隐式处理 |

### 6.3 性能特征

**基准测试**（`pipeline_throughput_benchmark`）：
- 目标：> 100 frames/sec
- 测试：10,000 帧处理
- 配置：4 BSSIDs，最小功能集

**复杂度分析**：
- Stage 1 (Gate): O(n)
- Stage 2 (Attention): O(n²) - query-key 点积
- Stage 3 (Correlator): O(n² * window) - 配对相关
- Stage 4 (Motion): O(n)
- Stage 5 (Breathing): O(1) - 每帧常数时间
- Stage 6 (Quality): O(1)
- Stage 7 (Fingerprint): O(n * templates) - 模板匹配

**瓶颈**：Stage 3 的 Pearson 相关计算，当 n=32, window=30 时约 30k 操作/帧，@2Hz 可忽略。

### 6.4 改进建议

#### 6.4.1 短期改进

1. **增加除零保护**
   ```rust
   // correlator.rs:80
   let diversity_denominator = (n.max(2) - 1) as f32;  // 确保至少为 1
   ```

2. **统一阈值配置**
   - 当前阈值分散在各 stage 的 `new()` 函数中
   - 建议集中到 `PipelineConfig`，支持运行时调整

3. **增加更多指标导出**
   - 各 stage 的中间结果（如注意力权重分布、相关矩阵）可用于调试
   - 建议增加 `#[cfg(feature = "debug")]` 的详细输出模式

#### 6.4.2 中期改进

1. **自适应阈值**
   - 当前门控阈值固定（0.05）
   - 可实现基于环境噪音估计的自适应阈值（如 SONA 适应机制注释所述）

2. **呼吸提取优化**
   - 当前使用简单 IIR 滤波器
   - 可考虑 FFT 或自相关方法提高频率估计精度

3. **指纹学习机制**
   - 当前仅支持预定义模板和手动存储
   - 可增加在线学习，自动更新姿态模板

#### 6.4.3 长期演进

1. **RuVector 集成**
   - 按注释计划替换为专业实现
   - 需要协调依赖版本和 feature flag

2. **多线程并行**
   - 当前各 stage 串行执行
   - Stage 2/3/4 可并行化（无数据依赖）

3. **GPU 加速**
   - Attention 和相关计算可受益于 GPU 并行
   - 考虑 `wgpu` 或 `cuda` 后端

### 6.5 测试覆盖建议

| 测试场景 | 优先级 | 说明 |
|----------|--------|------|
| 长时间运行稳定性 | 高 | 验证 EMA 状态不会漂移 |
| 极端 RSSI 值 | 中 | -100 dBm 和 -30 dBm 边界 |
| 快速 BSSID 变化 | 中 | 模拟 AP 频繁上下线 |
| 多目标场景 | 低 | 多个人体存在时的行为 |
| 跨平台一致性 | 中 | Windows/Linux 结果一致性 |

---

## 7. 总结

Pipeline 模块是一个设计良好的多阶段信号处理系统，实现了从原始 WiFi 扫描数据到人体感知信息（运动、呼吸、姿态）的完整转换流程。其特点包括：

1. **清晰的阶段划分**：8 个阶段职责明确，便于独立测试和优化
2. **纯 Rust 实现**：无外部算法依赖，便于移植和维护
3. **可配置性**：通过 `PipelineConfig` 支持多种使用场景
4. **扩展性设计**：注释中预留了 RuVector 集成路径
5. **完整的测试覆盖**：各 stage 均有单元测试，整体有吞吐量基准

主要风险集中在数值计算的边界条件和长期运行时的状态漂移，建议通过增加测试和自适应机制来 mitigating。
