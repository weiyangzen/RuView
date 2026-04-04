# vital_signs_classifier.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/ml/vital_signs_classifier.rs`
- **大小**: 35,466 bytes
- **所属模块**: `wifi-densepose-mat` crate 的 ML 子模块
- **主要功能**: 基于神经网络的生命体征分类器，支持不确定性估计

---

## 一、场景与职责

### 1.1 应用场景

`vital_signs_classifier.rs` 实现了一个专门用于灾难救援场景的生命体征检测 ML 模型：

1. **呼吸模式分类**: 识别正常、浅呼吸、困难呼吸、不规则呼吸、濒死喘息、呼吸暂停
2. **心跳信号分类**: 检测心率并分类为正常、心动过缓、心动过速
3. **运动模式识别**: 区分无运动、大幅度运动、细微运动、震颤、周期性运动
4. **意识状态评估**: 通过运动特征判断被检测者是否有意识

### 1.2 核心职责

- **多任务分类**: 同时处理呼吸、心跳、运动三类信号
- **不确定性量化**: 使用蒙特卡洛 Dropout 提供 aleatoric 和 epistemic 不确定性
- **频带分析**: 通过带通滤波提取呼吸带（0.1-0.5 Hz）和心跳带（0.8-2.0 Hz）信号
- **双模式推理**: 支持 ONNX 神经网络和规则基回退

---

## 二、功能点目的

### 2.1 分类器配置 (`VitalSignsClassifierConfig`)

```rust
pub struct VitalSignsClassifierConfig {
    pub use_gpu: bool,              // GPU 推理
    pub num_threads: usize,         // 推理线程数
    pub min_confidence: f32,        // 最小置信度阈值
    pub enable_uncertainty: bool,   // 启用 MC Dropout
    pub mc_samples: usize,          // MC 采样次数
    pub dropout_rate: f32,          // Dropout 率
}
```

**默认配置**:
- CPU 推理（4 线程）
- 启用不确定性估计
- 10 次 MC 采样
- 0.1 Dropout 率
- 0.5 最小置信度

### 2.2 生命体征特征 (`VitalSignsFeatures`)

**8 维特征结构**:

| 特征 | 类型 | 说明 | 用途 |
|------|------|------|------|
| `amplitude_features` | `Vec<f32>` | 幅度时域特征 | 运动检测 |
| `phase_features` | `Vec<f32>` | 相位时域特征 | 心跳检测 |
| `spectral_features` | `Vec<f32>` | 频谱特征 | 频率分析 |
| `breathing_band_power` | `f32` | 呼吸带功率 | 呼吸强度 |
| `heartbeat_band_power` | `f32` | 心跳带功率 | 心跳强度 |
| `movement_band_power` | `f32` | 运动带功率 | 运动强度 |
| `signal_quality` | `f32` | 信号质量 | 置信度权重 |
| `sample_rate` | `f64` | 采样率 | 频率计算 |

**特征向量构建**（256 维）:
```
[0..63]   : 幅度特征
[64..127] : 相位特征
[128..191]: 频谱特征
[192]     : 呼吸带功率
[193]     : 心跳带功率
[194]     : 运动带功率
[195]     : 信号质量
[196..255]: 补零
```

### 2.3 呼吸分类 (`BreathingClassification`)

**输出结构**:
```rust
pub struct BreathingClassification {
    pub breathing_type: BreathingType,    // 呼吸类型
    pub rate_bpm: f32,                    // 呼吸频率（次/分钟）
    pub rate_uncertainty: f32,            // 频率不确定性
    pub confidence: f32,                  // 置信度
    pub class_probabilities: Vec<f32>,    // 各类别概率
    pub uncertainty: UncertaintyEstimate, // 不确定性估计
}
```

**呼吸类型**:
| 类型 | 频率范围 | 临床意义 |
|------|----------|----------|
| `Normal` | 12-20 BPM | 正常呼吸 |
| `Shallow` | 6-10 BPM | 浅呼吸，可能意识模糊 |
| `Labored` | >30 BPM | 呼吸困难，可能缺氧 |
| `Irregular` | 不规则 | 呼吸节律异常 |
| `Agonal` | <6 BPM | 濒死喘息，紧急 |
| `Apnea` | 0 BPM | 呼吸暂停，危急 |

### 2.4 心跳分类 (`HeartbeatClassification`)

**输出结构**:
```rust
pub struct HeartbeatClassification {
    pub rate_bpm: f32,              // 心率（次/分钟）
    pub rate_uncertainty: f32,      // 心率不确定性
    pub hrv: f32,                   // 心率变异性
    pub signal_strength: SignalStrength,  // 信号强度
    pub confidence: f32,            // 置信度
    pub uncertainty: UncertaintyEstimate, // 不确定性
}
```

**心率分类**:
```rust
pub fn classify_rate(&self) -> &'static str {
    if self.rate_bpm < 60.0 {
        "bradycardia"      // 心动过缓
    } else if self.rate_bpm > 100.0 {
        "tachycardia"      // 心动过速
    } else {
        "normal"           // 正常
    }
}
```

**信号强度映射**:
| 带功率 | 信号强度 | 置信度 |
|--------|----------|--------|
| >0.1 | Strong | 0.9 |
| >0.05 | Moderate | 0.7 |
| >0.02 | Weak | 0.5 |
| ≤0.02 | VeryWeak | 0.3 |

### 2.5 不确定性估计 (`UncertaintyEstimate`)

**贝叶斯深度学习不确定性分解**:

```rust
pub struct UncertaintyEstimate {
    pub aleatoric: f32,      // 偶然不确定性（数据噪声）
    pub epistemic: f32,      // 认知不确定性（模型不确定）
    pub is_reliable: bool,   // 是否可靠
}
```

**总不确定性计算**:
```rust
pub fn total(&self) -> f32 {
    (self.aleatoric.powi(2) + self.epistemic.powi(2)).sqrt()
}
```

**可靠性判断**:
```rust
pub fn is_confident(&self, threshold: f32) -> bool {
    self.total() < threshold
}
// 默认阈值: total < 0.3 视为可靠
```

### 2.6 运动分类 (`MovementClassification`)

**输出结构**:
```rust
pub struct MovementClassification {
    pub movement_type: MovementType,  // 运动类型
    pub intensity: f32,               // 强度 [0, 1]
    pub is_voluntary: bool,           // 是否自主运动
    pub frequency: f32,               // 频率
    pub confidence: f32,              // 置信度
}
```

**运动类型**:
| 类型 | 强度范围 | 特征 |
|------|----------|------|
| `None` | 0 | 无运动 |
| `Gross` | >0.7 | 大幅度运动（肢体、躯干）|
| `Fine` | 0.3-0.7 | 细微运动（手指、头部）|
| `Tremor` | <0.5 + 低质量 | 不自主震颤 |
| `Periodic` | 周期性 | 可能与呼吸相关 |

### 2.7 带通滤波器 (`BandpassFilter`)

**FFT 实现**:
```rust
struct BandpassFilter {
    low_freq: f64,      // 低频截止
    high_freq: f64,     // 高频截止
    sample_rate: f64,   // 采样率
}
```

**滤波流程**:
1. 信号补零到 2 的幂次长度
2. 前向 FFT 转换到频域
3. 频域掩码（保留目标频段）
4. 逆 FFT 转换回时域
5. 归一化输出

**预配置滤波器**:
- 呼吸滤波器: 0.1-0.5 Hz (6-30 BPM)
- 心跳滤波器: 0.8-2.0 Hz (48-120 BPM)

---

## 三、具体技术实现

### 3.1 时域特征提取

```rust
fn extract_time_features(&self, signal: &[f64]) -> Vec<f32> {
    let n = signal.len();
    let mean = signal.iter().sum::<f64>() / n as f64;
    let variance = signal.iter()
        .map(|x| (x - mean).powi(2))
        .sum::<f64>() / n as f64;
    let std_dev = variance.sqrt();
    
    // 1. 统计特征
    features.push(mean as f32);
    features.push(std_dev as f32);
    features.push(variance as f32);
    
    // 2. 极值特征
    let min = signal.iter().cloned().fold(f64::INFINITY, f64::min);
    let max = signal.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    features.push(min as f32);
    features.push(max as f32);
    features.push((max - min) as f32);  // 范围
    
    // 3. 偏度（Skewness）
    let skewness = if std_dev > 1e-10 {
        signal.iter()
            .map(|x| ((x - mean) / std_dev).powi(3))
            .sum::<f64>() / n as f64
    } else { 0.0 };
    features.push(skewness as f32);
    
    // 4. 峰度（Kurtosis）
    let kurtosis = if std_dev > 1e-10 {
        signal.iter()
            .map(|x| ((x - mean) / std_dev).powi(4))
            .sum::<f64>() / n as f64 - 3.0
    } else { 0.0 };
    features.push(kurtosis as f32);
    
    // 5. 过零率
    let zero_crossings = signal.windows(2)
        .filter(|w| (w[0] - mean) * (w[1] - mean) < 0.0)
        .count();
    features.push(zero_crossings as f32 / n as f32);
    
    // 6. RMS
    let rms = (signal.iter().map(|x| x.powi(2)).sum::<f64>() / n as f64).sqrt();
    features.push(rms as f32);
    
    // 7. 子采样时序特征（54 点）
    let step = (n / 50).max(1);
    for i in (0..n).step_by(step).take(54) {
        features.push(((signal[i] - mean) / (std_dev + 1e-8)) as f32);
    }
    
    features.resize(64, 0.0);  // 补零到 64
    features
}
```

### 3.2 频域特征提取

```rust
fn extract_spectral_features(&self, signal: &[f64], sample_rate: f64) -> Vec<f32> {
    use rustfft::{FftPlanner, num_complex::Complex};
    
    // 1. 准备 FFT 缓冲区（128 点）
    let n = 128.min(signal.len().next_power_of_two());
    let mut buffer: Vec<Complex<f64>> = signal.iter()
        .take(n)
        .map(|&x| Complex::new(x, 0.0))
        .collect();
    buffer.resize(n, Complex::new(0.0, 0.0));
    
    // 2. 应用 Hann 窗
    for (i, val) in buffer.iter_mut().enumerate() {
        let window = 0.5 * (1.0 - (2.0 * PI * i as f64 / n as f64).cos());
        *val = Complex::new(val.re * window, 0.0);
    }
    
    // 3. FFT
    let mut planner = FftPlanner::new();
    let fft = planner.plan_fft_forward(n);
    fft.process(&mut buffer);
    
    // 4. 提取功率谱（前 64 点）
    let mut features: Vec<f32> = buffer.iter()
        .take(n / 2)
        .map(|c| (c.norm() / n as f64) as f32)
        .collect();
    features.resize(64, 0.0);
    
    // 5. 主导频率（用于呼吸/心率估计）
    let freq_resolution = sample_rate / n as f64;
    let (max_idx, _) = features.iter()
        .enumerate()
        .skip(1)  // 跳过 DC
        .take(30) // 前 30% 频带
        .max_by(|(_, a), (_, b)| a.partial_cmp(b).unwrap())
        .unwrap_or((0, &0.0));
    features[63] = (max_idx as f64 * freq_resolution) as f32;
    
    features
}
```

### 3.3 呼吸频率估计

```rust
fn estimate_breathing_rate(&self, features: &VitalSignsFeatures) -> f32 {
    // 方法 1: 使用主导频率
    let dominant_freq = if features.spectral_features.len() >= 64 {
        features.spectral_features[63]
    } else { 0.25 };  // 默认 15 BPM
    
    if dominant_freq >= 0.1 && dominant_freq <= 0.5 {
        // 主导频率在呼吸带内
        dominant_freq * 60.0
    } else {
        // 方法 2: 基于功率比估计
        let power_ratio = features.breathing_band_power /
            (features.movement_band_power + 0.001);
        let estimated = 12.0 + power_ratio * 8.0;
        estimated.clamp(6.0, 30.0)
    }
}
```

### 3.4 呼吸类型分类

```rust
fn classify_breathing_type(&self, rate_bpm: f32, features: &VitalSignsFeatures) -> BreathingType {
    // 基于频率的初步分类
    if rate_bpm < 6.0 { return BreathingType::Agonal; }
    if rate_bpm < 10.0 { return BreathingType::Shallow; }
    if rate_bpm > 30.0 { return BreathingType::Labored; }
    
    // 基于规律性的精细分类
    let power_variance = features.spectral_features.iter()
        .take(10)
        .map(|&x| x.powi(2))
        .sum::<f32>() / 10.0;
    let mean_power = features.spectral_features.iter()
        .take(10)
        .sum::<f32>() / 10.0;
    
    // 规律性 = 1 - 变异系数
    let regularity = 1.0 - (power_variance / (mean_power.powi(2) + 0.001)).min(1.0);
    
    if regularity < 0.5 {
        BreathingType::Irregular
    } else {
        BreathingType::Normal
    }
}
```

### 3.5 心率估计

```rust
fn estimate_heart_rate(&self, features: &VitalSignsFeatures) -> f32 {
    // 基于相位变化的功率
    let phase_power = features.phase_features.iter()
        .take(10)
        .map(|&x| x.abs())
        .sum::<f32>() / 10.0;
    
    // 心跳带功率比
    let power_ratio = features.heartbeat_band_power /
        (features.breathing_band_power + 0.001);
    
    // 基础心率估计
    let base_rate = 70.0 + phase_power * 20.0;
    
    // 根据功率特性调整
    let adjusted = if power_ratio > 0.5 {
        base_rate * 1.1
    } else {
        base_rate * 0.9
    };
    
    adjusted.clamp(40.0, 180.0)
}
```

### 3.6 运动分类规则

```rust
fn classify_movement_rules(&self, features: &VitalSignsFeatures) -> Option<MovementClassification> {
    let intensity = (features.movement_band_power * 2.0).min(1.0);
    
    if intensity < 0.05 { return None; }  // 无显著运动
    
    // 运动类型分类
    let movement_type = if intensity > 0.7 {
        MovementType::Gross
    } else if intensity > 0.3 {
        MovementType::Fine
    } else if features.signal_quality < 0.5 {
        MovementType::Tremor
    } else {
        MovementType::Periodic
    };
    
    // 自主运动判断
    let is_voluntary = movement_type == MovementType::Gross 
        && features.signal_quality > 0.6;
    
    Some(MovementClassification { ... })
}
```

### 3.7 MC Dropout 聚合（ONNX 路径）

```rust
#[cfg(feature = "onnx")]
async fn classify_onnx(&self, features: &VitalSignsFeatures, session: &Arc<RwLock<OnnxSession>>) 
    -> MlResult<ClassifierOutput> 
{
    let input_tensor = features.to_tensor();
    
    // 确定 MC 采样次数
    let mc_samples = if self.config.enable_uncertainty {
        self.config.mc_samples
    } else { 1 };
    
    // 多次推理
    let mut all_outputs = Vec::with_capacity(mc_samples);
    for _ in 0..mc_samples {
        let outputs = session.write().run(inputs.clone())?;
        all_outputs.push(outputs);
    }
    
    // 聚合结果
    self.aggregate_mc_outputs(&all_outputs, features)
}
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖

| 引用 | 路径 | 用途 |
|------|------|------|
| `MlError`, `MlResult` | `ml/mod.rs` | 错误类型 |
| `CsiDataBuffer` | `detection/pipeline.rs` | CSI 数据输入 |
| `BreathingPattern`, `BreathingType` | `domain/vital_signs.rs` | 领域模型 |
| `HeartbeatSignature` | `domain/vital_signs.rs` | 领域模型 |
| `MovementProfile`, `MovementType` | `domain/vital_signs.rs` | 领域模型 |
| `VitalSignsReading` | `domain/vital_signs.rs` | 领域模型 |
| `SignalStrength` | `domain/vital_signs.rs` | 信号强度 |

### 4.2 外部依赖

| 引用 | Crate | 用途 |
|------|-------|------|
| `OnnxBackend`, `OnnxSession` | `wifi-densepose-nn` | ONNX 推理 |
| `InferenceOptions`, `Tensor` | `wifi-densepose-nn` | 推理配置和张量 |
| `Array1`, `Array2`, `Array4` | `ndarray` | 多维数组 |
| `parking_lot::RwLock` | `parking_lot` | 读写锁 |
| `rustfft` | `rustfft` | FFT 计算 |

### 4.3 调用关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                   MlDetectionPipeline                           │
│                      (ml/mod.rs)                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │ uses
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                  VitalSignsClassifier                           │
│              (ml/vital_signs_classifier.rs)                     │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │    classify     │  │ extract_features│  │  rule_based     │  │
│  │    (async)      │  │                 │  │                 │  │
│  └────────┬────────┘  └────────┬────────┘  └─────────────────┘  │
│           │                    │                                 │
│           ▼                    ▼                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              classify_rules (fallback)                    │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐      │   │
│  │  │ classify_    │ │ classify_    │ │ classify_    │      │   │
│  │  │ breathing_   │ │ heartbeat_   │ │ movement_    │      │   │
│  │  │ rules        │ │ rules        │ │ rules        │      │   │
│  │  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘      │   │
│  │         │                │                │               │   │
│  │         ▼                ▼                ▼               │   │
│  │  ┌─────────────────────────────────────────────────────┐  │   │
│  │  │           BandpassFilter (FFT-based)                 │  │   │
│  │  │  - breathing_filter: 0.1-0.5 Hz                      │  │   │
│  │  │  - heartbeat_filter: 0.8-2.0 Hz                      │  │   │
│  │  └─────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 五、依赖与外部交互

### 5.1 编译时特性

| 特性 | 说明 |
|------|------|
| `onnx` | 启用 ONNX 推理支持。禁用时仅使用规则基分类 |

### 5.2 ONNX 模型接口

**输入**:
- 节点名: `"input"`
- 形状: `[1, 1, 1, 256]` (batch, channel, height, width)
- 类型: `f32`

**输出**（预期）:
- `breathing_logits`: 呼吸类型 logits
- `breathing_rate`: 呼吸频率
- `heartbeat_rate`: 心率
- `heartbeat_hrv`: 心率变异性
- `movement_type`: 运动类型
- `movement_intensity`: 运动强度

### 5.3 与领域模型的转换

```rust
// BreathingClassification -> BreathingPattern
impl BreathingClassification {
    pub fn to_breathing_pattern(&self) -> Option<BreathingPattern> {
        if self.confidence < 0.3 { return None; }
        
        Some(BreathingPattern {
            rate_bpm: self.rate_bpm,
            amplitude: self.confidence,
            regularity: 1.0 - self.uncertainty.total(),
            pattern_type: self.breathing_type.clone(),
        })
    }
}

// ClassifierOutput -> VitalSignsReading
impl ClassifierOutput {
    pub fn to_vital_signs_reading(&self) -> Option<VitalSignsReading> {
        let breathing = self.breathing.as_ref()
            .and_then(|b| b.to_breathing_pattern());
        let heartbeat = self.heartbeat.as_ref()
            .and_then(|h| h.to_heartbeat_signature());
        let movement = self.movement.as_ref()
            .map(|m| m.to_movement_profile())
            .unwrap_or_default();
        
        Some(VitalSignsReading::new(breathing, heartbeat, movement))
    }
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知问题

#### 6.1.1 MC Dropout 聚合未完全实现

```rust
#[cfg(feature = "onnx")]
fn aggregate_mc_outputs(&self, outputs: &[HashMap<String, Tensor>], features: &VitalSignsFeatures) 
    -> MlResult<ClassifierOutput> 
{
    // TODO: 实际聚合逻辑未实现
    // 当前只是简单回退到规则基分类
    if outputs.is_empty() {
        return self.classify_rules(features);
    }
    self.classify_rules(features)  // 应该聚合 outputs
}
```

**影响**: 即使启用 MC Dropout，也无法获得真正的贝叶斯不确定性估计

#### 6.1.2 心率估计公式缺乏生理依据

```rust
let base_rate = 70.0 + phase_power * 20.0;  // 启发式公式
```

**问题**: 该公式没有明确的生理信号处理依据，可能导致估计偏差

#### 6.1.3 信号质量估计过于简化

```rust
fn estimate_signal_quality(&self, signal: &[f64]) -> f32 {
    let snr = mean.abs() / variance.sqrt();
    (snr / 5.0).min(1.0) as f32  // 简单线性映射
}
```

**问题**: 没有考虑 CSI 特有的信号质量指标（如子载波相关性）

#### 6.1.4 FFT 重复计算

每个特征提取调用都创建新的 `FftPlanner`，在流式处理场景下性能较差

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 空 CSI 缓冲区 | 错误返回 | `FeatureExtractionFailed` |
| 信号长度 < 8 | 跳过滤波 | 返回原始信号 |
| 呼吸频率 < 4 或 > 60 BPM | 返回 None | 超出生理范围 |
| 心率 < 30 或 > 200 BPM | 返回 None | 超出生理范围 |
| 运动强度 < 0.05 | 返回 None | 无显著运动 |
| 置信度 < 0.3 | 返回 None | 低置信度过滤 |

### 6.3 改进建议

#### 6.3.1 实现完整的 MC Dropout 聚合

```rust
fn aggregate_mc_outputs(&self, outputs: &[HashMap<String, Tensor>], ...) 
    -> MlResult<ClassifierOutput> 
{
    // 1. 提取所有样本的预测
    let mut breathing_predictions: Vec<Vec<f32>> = Vec::new();
    let mut breathing_rates: Vec<f32> = Vec::new();
    
    for output in outputs {
        if let Some(tensor) = output.get("breathing_logits") {
            breathing_predictions.push(tensor.to_vec()?);
        }
        if let Some(tensor) = output.get("breathing_rate") {
            breathing_rates.push(tensor.to_vec()?[0]);
        }
    }
    
    // 2. 计算均值（预测值）
    let mean_pred = /* 计算均值 */;
    let mean_rate = breathing_rates.iter().sum::<f32>() / breathing_rates.len() as f32;
    
    // 3. 计算方差（不确定性）
    let variance = /* 计算方差 */;
    let epistemic = variance;  // 模型不确定性
    let aleatoric = /* 从模型输出获取 */;
    
    // 4. 构建带不确定性的输出
    Ok(ClassifierOutput { ... })
}
```

#### 6.3.2 优化心率估计算法

```rust
fn estimate_heart_rate(&self, features: &VitalSignsFeatures) -> f32 {
    // 方法 1: 峰值检测
    let peaks = detect_peaks(&features.phase_features);
    let rate_from_peaks = 60.0 * sample_rate / average_peak_interval(peaks);
    
    // 方法 2: 频域主导频率
    let dominant_freq = features.spectral_features[63];
    let rate_from_spectrum = if dominant_freq >= 0.8 && dominant_freq <= 2.0 {
        dominant_freq * 60.0
    } else { 0.0 };
    
    // 方法 3: 心跳带功率中心频率
    let rate_from_band = estimate_center_frequency(&features.phase_features);
    
    // 加权融合（基于信号质量）
    let quality = features.signal_quality;
    let weights = [quality, quality * 0.8, quality * 0.6];
    let total_weight = weights.iter().sum::<f32>();
    
    (rate_from_peaks * weights[0] 
        + rate_from_spectrum * weights[1] 
        + rate_from_band * weights[2]) / total_weight
}
```

#### 6.3.3 添加自适应滤波器

```rust
pub struct AdaptiveBandpassFilter {
    base_filter: BandpassFilter,
    adaptation_rate: f64,
    last_center_freq: f64,
}

impl AdaptiveBandpassFilter {
    /// 根据上次估计调整滤波器中心频率
    pub fn adapt(&mut self, estimated_freq: f64) {
        let new_center = self.last_center_freq * (1.0 - self.adaptation_rate)
            + estimated_freq * self.adaptation_rate;
        self.last_center_freq = new_center;
        // 更新滤波器参数
    }
}
```

#### 6.3.4 优化 FFT 性能

```rust
use std::cell::RefCell;

thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}

fn apply_bandpass_filter(&self, signal: &[f64]) -> Vec<f64> {
    FFT_PLANNER.with(|planner| {
        // 复用 planner
    })
}
```

#### 6.3.5 添加信号质量评估改进

```rust
fn estimate_signal_quality_advanced(&self, buffer: &CsiDataBuffer) -> f32 {
    // 1. 子载波间相关性
    let subcarrier_correlation = compute_subcarrier_correlation(&buffer.amplitudes);
    
    // 2. 时间稳定性
    let temporal_stability = compute_temporal_stability(&buffer.amplitudes);
    
    // 3. 信噪比
    let snr = estimate_snr(&buffer.amplitudes);
    
    // 4. 多径指标
    let multipath = compute_multipath_metric(&buffer.amplitudes);
    
    // 加权组合
    0.3 * subcarrier_correlation 
        + 0.3 * temporal_stability 
        + 0.2 * snr 
        + 0.2 * (1.0 - multipath)
}
```

#### 6.3.6 添加异常检测

```rust
impl VitalSignsClassifier {
    /// 检测异常生理参数
    fn detect_anomalies(&self, output: &ClassifierOutput) -> Vec<Anomaly> {
        let mut anomalies = Vec::new();
        
        if let Some(ref breathing) = output.breathing {
            if breathing.rate_bpm < 6.0 {
                anomalies.push(Anomaly::Critical("Agonal breathing detected"));
            } else if breathing.rate_bpm > 40.0 {
                anomalies.push(Anomaly::Warning("Severe tachypnea"));
            }
        }
        
        if let Some(ref heartbeat) = output.heartbeat {
            if heartbeat.rate_bpm < 40.0 {
                anomalies.push(Anomaly::Critical("Severe bradycardia"));
            } else if heartbeat.rate_bpm > 150.0 {
                anomalies.push(Anomaly::Critical("Severe tachycardia"));
            }
        }
        
        anomalies
    }
}
```

#### 6.3.7 支持多分辨率分析

```rust
/// 使用小波变换进行多分辨率分析
fn wavelet_analysis(&self, signal: &[f64]) -> MultiResolutionFeatures {
    // 使用离散小波变换（DWT）
    // 分离呼吸和心跳信号的不同频率成分
    // 提供更精细的时频分析
}
```

#### 6.3.8 添加历史上下文

```rust
pub struct VitalSignsClassifier {
    // ...
    history: VecDeque<VitalSignsFeatures>,  // 历史特征
    trend_analyzer: TrendAnalyzer,          // 趋势分析器
}

impl VitalSignsClassifier {
    pub async fn classify_with_context(&self, features: &VitalSignsFeatures) 
        -> MlResult<ClassifierOutput> 
    {
        // 结合历史数据进行平滑和趋势预测
        let smoothed = self.trend_analyzer.smooth(features);
        let trend = self.trend_analyzer.predict_next();
        
        // 检测突然变化（可能表示紧急情况）
        if self.trend_analyzer.detect_abrupt_change(features) {
            // 标记需要关注
        }
        
        self.classify(&smoothed).await
    }
}
```

---

## 七、总结

`vital_signs_classifier.rs` 是 `wifi-densepose-mat` crate 中负责生命体征检测的核心 ML 模块：

1. **多任务架构**: 同时处理呼吸、心跳、运动三类信号
2. **不确定性量化**: 实现 MC Dropout 框架（聚合逻辑待完善）
3. **频带分离**: 使用 FFT 带通滤波提取呼吸和心跳信号
4. **双模式推理**: ONNX 神经网络 + 规则基回退

**关键特点**:
- 丰富的时域和频域特征提取
- 生理参数范围验证
- 与领域模型无缝集成
- Builder 模式配置

**主要问题**:
- MC Dropout 聚合逻辑未完成
- 部分启发式公式缺乏理论依据
- FFT 重复创建影响性能

**改进方向**:
- 完善贝叶斯不确定性估计
- 优化信号处理算法
- 添加自适应和历史上下文支持
- 实现更精细的异常检测
