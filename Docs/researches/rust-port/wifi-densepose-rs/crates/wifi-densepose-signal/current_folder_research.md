# wifi-densepose-signal 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`wifi-densepose-signal` 是 WiFi-DensePose Rust 项目中的**信号处理核心 crate**，负责将原始 WiFi CSI (Channel State Information) 数据转换为可用于人体姿态估计的结构化特征。它是连接硬件采集层 (ESP32/Intel 5300/Atheros) 与上层机器学习模型的关键桥梁。

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **CSI 预处理** | 噪声过滤、窗函数处理、幅度归一化 |
| **相位清洗** | 相位解缠绕、异常值检测、平滑滤波、线性趋势去除 |
| **特征提取** | 幅度/相位/相关/多普勒/功率谱密度等多维特征 |
| **运动检测** | 人体存在检测、运动评分、置信度计算 |
| **硬件抽象** | 跨硬件 CSI 标准化 (ESP32-S3/Intel 5300/Atheros) |
| **多节点融合** | RuvSense 多静态感知管道 (ADR-029) |
| **高级感知** | 手势识别、呼吸检测、跨房间感知、层析成像 |

### 1.3 架构上下文

```
┌─────────────────────────────────────────────────────────────┐
│                    上层应用 / ML 模型                        │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│              wifi-densepose-signal (本 crate)               │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐   │
│  │ CSI 预处理   │ │ 相位清洗    │ │ 特征提取            │   │
│  │ 运动检测    │ │ 硬件标准化  │ │ RuvSense 多节点融合 │   │
│  └─────────────┘ └─────────────┘ └─────────────────────┘   │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│              wifi-densepose-core (底层核心)                  │
│         CSI 数据类型、协议解析、错误处理                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 CSI 处理器 (`csi_processor.rs`)

**目的**: 提供 CSI 数据的完整预处理管道，将原始采集数据转换为标准化格式。

**关键能力**:
- **噪声过滤**: 基于 dB 阈值的幅度掩码过滤
- **窗函数**: Hamming 窗减少频谱泄漏
- **归一化**: 单位方差归一化
- **历史管理**: 滑动窗口历史记录，支持时序分析

#### 2.1.2 相位清洗器 (`phase_sanitizer.rs`)

**目的**: 解决 CSI 相位数据中的 2π 跳变、异常值和噪声问题。

**解缠绕算法支持**:
| 方法 | 适用场景 | 复杂度 |
|-----|---------|--------|
| `Standard` | 标准 1D 相位解缠绕 | O(n) |
| `Custom` | 带容差的自定义解缠绕 | O(n) |
| `Itoh` | 2D 相位解缠绕 (行列两次) | O(n²) |
| `QualityGuided` | 基于相位梯度质量的引导解缠绕 | O(n²) |

**异常值处理**: Z-score 方法检测，线性插值替换

#### 2.1.3 特征提取器 (`features.rs`)

**目的**: 从 CSI 数据中提取多维度特征向量，供 ML 模型使用。

**特征类型**:
```rust
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,      // RMS、峰值、动态范围
    pub phase: PhaseFeatures,              // 相位差、梯度、相干性
    pub correlation: CorrelationFeatures,  // 天线间相关矩阵
    pub doppler: Option<DopplerFeatures>,  // 多普勒频移 (需历史)
    pub psd: PowerSpectralDensity,         // 功率谱密度
}
```

#### 2.1.4 运动检测器 (`motion.rs`)

**目的**: 实时检测人体存在并量化运动强度。

**评分机制**:
- 方差分量 (40%): 幅度方差变化
- 相关分量 (30%): 天线间相关性偏离
- 相位分量 (30%): 相位相干性变化
- 多普勒分量 (可选): 频移检测

**时序平滑**: 指数移动平均 (EMA) 减少误报

### 2.2 硬件标准化 (`hardware_norm.rs`)

**ADR-027 MERIDIAN Phase 1 实现**

**目的**: 解决不同 WiFi 芯片 CSI 格式差异，实现跨硬件模型泛化。

**支持硬件**:
| 硬件类型 | 子载波数 | MIMO 流 | 检测方式 |
|---------|---------|--------|---------|
| ESP32-S3 | 64 | 1 (SISO) | 子载波数匹配 |
| Intel 5300 | 30 | 3 | 子载波数匹配 |
| Atheros | 56 | 3 | 子载波数匹配 |
| Generic | 56 | 1 | 默认回退 |

**标准化流程**:
1. Catmull-Rom 三次插值重采样到规范子载波数 (默认 56)
2. Z-score 幅度归一化 (mean=0, std=1)
3. 相位解缠绕 + 线性趋势去除

### 2.3 RuvSense 多静态感知管道 (`ruvsense/`)

**ADR-029 实现: Sensing-First RF Mode**

**六阶段管道**:

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Multi-Band  │───▶│ Phase Align │───▶│ Multistatic │
│ Fusion      │    │ (LO 校正)   │    │ Fusion      │
└─────────────┘    └─────────────┘    └──────┬──────┘
                                             │
┌─────────────┐    ┌─────────────┐    ┌──────▼──────┐
│ Pose Tracker│◀───│ Coherence   │◀───│ Coherence   │
│ (Kalman)    │    │ Gate        │    │ Scoring     │
└─────────────┘    └─────────────┘    └─────────────┘
```

**关键组件**:

| 模块 | 功能 | 关键技术 |
|-----|------|---------|
| `multiband` | 多频段 CSI 融合 | 跨信道相干性计算 |
| `phase_align` | LO 相位偏移校正 | Neumann 迭代求解器 |
| `multistatic` | 多节点数据融合 | Attention 加权融合 |
| `coherence` | 信号相干性评分 | EMA 参考模板 + z-score |
| `coherence_gate` | 门控决策 | Accept/PredictOnly/Reject/Recalibrate |
| `pose_tracker` | 17 关键点跟踪 | 6D Kalman 滤波 + Re-ID |

**配置参数**:
- 目标输出率: 20 Hz (50ms TDMA 周期)
- 最大节点数: 4 (默认)
- 相干接受阈值: 0.85
- 相干漂移阈值: 0.5
- Re-ID 嵌入维度: 128

### 2.4 高级信号处理模块

#### 2.4.1 Hampel 滤波器 (`hampel.rs`)

**目的**: 鲁棒异常值检测，抵抗高达 50% 数据污染。

**算法**: 基于中位数绝对偏差 (MAD) 而非均值/标准差
```
MAD = median(|x_i - median(x)|)
σ_est = 1.4826 * MAD  (高斯分布转换)
异常判定: |x_i - median| > threshold * σ_est
```

#### 2.4.2 体速度剖面 (`bvp.rs`)

**目的**: 提取与环境无关的人体运动特征 (Widar 3.0 算法)。

**流程**:
1. 对每个子载波应用 STFT
2. 通过 v = f_doppler * λ / 2 将频率映射到速度
3. 跨子载波聚合形成 2D 速度-时间矩阵
4. 支持 Attention 加权聚合

#### 2.4.3 CSI 比率模型 (`csi_ratio.rs`)

**目的**: 消除硬件相位偏移 (CFO, SFO, PDD)。

**公式**: `H_i[k] * conj(H_j[k])` (天线对共轭相乘)

#### 2.4.4 Fresnel 呼吸模型 (`fresnel.rs`)

**目的**: 基于电磁场理论检测呼吸信号。

**关键公式**:
- Fresnel 区半径: `F_n = sqrt(n * λ * d1 * d2 / (d1 + d2))`
- 位移相位变化: `ΔΦ = 2π * 2Δd / λ`
- 呼吸率估计: 自相关 + Fresnel 置信度

#### 2.4.5 频谱图 (`spectrogram.rs`)

**目的**: 生成 CNN 输入格式的时频表示。

**支持窗函数**: Rectangular, Hann, Hamming, Blackman

**Attention 门控**: 使用 `ruvector-attn-mincut` 抑制噪声帧

#### 2.4.6 子载波选择 (`subcarrier_selection.rs`)

**目的**: 选择对运动最敏感的子载波，提升 SNR 6-10 dB。

**方法**:
- 方差比法: `sensitivity = var(motion) / var(static)`
- MinCut 图分割: 将子载波分为敏感/不敏感两组

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 数据容器
```rust
// src/csi_processor.rs
pub struct CsiData {
    pub timestamp: DateTime<Utc>,
    pub amplitude: Array2<f64>,  // (antennas × subcarriers)
    pub phase: Array2<f64>,      // (antennas × subcarriers)
    pub frequency: f64,          // 中心频率 (Hz)
    pub bandwidth: f64,          // 带宽 (Hz)
    pub num_subcarriers: usize,
    pub num_antennas: usize,
    pub snr: f64,
    pub metadata: CsiMetadata,
}
```

#### 3.1.2 规范 CSI 帧 (硬件标准化后)
```rust
// src/hardware_norm.rs
pub struct CanonicalCsiFrame {
    pub amplitude: Vec<f32>,   // 长度 = canonical_subcarriers (默认 56)
    pub phase: Vec<f32>,       // 解缠绕 + 去趋势
    pub hardware_type: HardwareType,
}
```

#### 3.1.3 多频段 CSI 帧
```rust
// src/ruvsense/multiband.rs
pub struct MultiBandCsiFrame {
    pub node_id: u8,
    pub timestamp_us: u64,
    pub channel_frames: Vec<CanonicalCsiFrame>, // 每信道一帧
    pub frequencies_mhz: Vec<u32>,
    pub coherence: f32,  // 跨信道相干性
}
```

#### 3.1.4 融合感知帧
```rust
// src/ruvsense/multistatic.rs
pub struct FusedSensingFrame {
    pub timestamp_us: u64,
    pub fused_amplitude: Vec<f32>,
    pub fused_phase: Vec<f32>,
    pub node_frames: Vec<MultiBandCsiFrame>,
    pub node_positions: Vec<[f32; 3]>,
    pub active_nodes: usize,
    pub cross_node_coherence: f32,
}
```

#### 3.1.5 姿态跟踪状态
```rust
// src/ruvsense/pose_tracker.rs
pub struct KeypointState {
    pub state: [f32; 6],      // [x, y, z, vx, vy, vz]
    pub covariance: [f32; 21], // 6×6 协方差上三角
    pub confidence: f32,
}

pub struct PoseTrack {
    pub id: TrackId,
    pub keypoints: [KeypointState; NUM_KEYPOINTS], // 17 关键点
    pub lifecycle: TrackLifecycleState,
    pub embedding: Vec<f32>,  // 128-dim Re-ID
    pub age: u64,
    pub time_since_update: u64,
}
```

### 3.2 关键算法流程

#### 3.2.1 相位解缠绕 (1D Standard)
```rust
// src/phase_sanitizer.rs
fn unwrap_1d(data: &mut [f64]) {
    let mut correction = 0.0;
    let mut prev_wrapped = data[0];
    
    for i in 1..data.len() {
        let diff = data[i] - prev_wrapped;
        if diff > PI { correction -= 2.0 * PI; }
        else if diff < -PI { correction += 2.0 * PI; }
        data[i] += correction;
        prev_wrapped = data[i] - correction;
    }
}
```

#### 3.2.2 多节点 Attention 加权融合
```rust
// src/ruvsense/multistatic.rs
fn attention_weighted_fusion(
    amplitudes: &[&[f32]],
    phases: &[&[f32]],
    temperature: f32,
) -> (Vec<f32>, Vec<f32>, f32) {
    // 1. 计算共识参考 (均值)
    let mean_amp = compute_mean(amplitudes);
    
    // 2. 计算每个节点与共识的余弦相似度
    let similarities: Vec<f32> = amplitudes.iter()
        .map(|amp| cosine_similarity(amp, &mean_amp) / temperature)
        .collect();
    
    // 3. Softmax 归一化得到权重
    let weights = softmax(&similarities);
    
    // 4. 加权融合幅度
    let fused_amp = weighted_sum(amplitudes, &weights);
    
    // 5. 加权融合相位 (sin/cos 分别加权后恢复)
    let fused_ph = weighted_phase_fusion(phases, &weights);
    
    // 6. 计算相干性 (权重熵的归一化)
    let coherence = compute_weight_coherence(&weights);
    
    (fused_amp, fused_ph, coherence)
}
```

#### 3.2.3 相干评分
```rust
// src/ruvsense/coherence.rs
pub fn coherence_score(
    current: &[f32],
    reference: &[f32],
    variance: &[f32],
) -> f32 {
    let mut weighted_sum = 0.0;
    let mut weight_sum = 0.0;
    
    for i in 0..n {
        let var = variance[i].max(epsilon);
        let z = (current[i] - reference[i]).abs() / var.sqrt();
        let weight = 1.0 / (var + epsilon);
        let likelihood = (-0.5 * z * z).exp();  // 高斯似然
        weighted_sum += likelihood * weight;
        weight_sum += weight;
    }
    
    (weighted_sum / weight_sum).clamp(0.0, 1.0)
}
```

#### 3.2.4 Kalman 滤波预测/更新
```rust
// src/ruvsense/pose_tracker.rs
impl KeypointState {
    // 常速模型预测
    pub fn predict(&mut self, dt: f32, process_noise_accel: f32) {
        // x' = x + v * dt
        self.state[0] += self.state[3] * dt;
        self.state[1] += self.state[4] * dt;
        self.state[2] += self.state[5] * dt;
        
        // 添加过程噪声到协方差
        let q = process_noise_accel * process_noise_accel;
        self.covariance[0] += q * dt.powi(4) / 4.0;  // 位置方差
        self.covariance[15] += q * dt.powi(2);       // 速度方差
    }
    
    // 位置观测更新
    pub fn update(&mut self, measurement: &[f32; 3], measurement_noise: f32) {
        // 创新 (残差)
        let innov = [meas[0] - self.state[0], ...];
        
        // 创新协方差 S = H*P*H^T + R
        let s = [self.covariance[0] + r, ...];
        
        // Kalman 增益 K = P*H^T*S^-1
        let k = [self.covariance[0] / s[0], ...];
        
        // 状态更新
        for i in 0..6 {
            self.state[i] += k[i] * innov[i];
        }
        
        // 协方差更新
        self.covariance[0] *= 1.0 - k[0];
    }
}
```

### 3.3 协议与接口

#### 3.3.1 公共 API 入口
```rust
// src/lib.rs
pub mod prelude {
    pub use crate::csi_processor::{CsiData, CsiProcessor, CsiProcessorConfig};
    pub use crate::features::{CsiFeatures, FeatureExtractor};
    pub use crate::motion::{HumanDetectionResult, MotionDetector};
    pub use crate::phase_sanitizer::{PhaseSanitizer, PhaseSanitizerConfig};
}
```

#### 3.3.2 RuvSense 管道接口
```rust
// src/ruvsense/mod.rs
pub struct RuvSensePipeline {
    config: RuvSenseConfig,
    phase_aligner: PhaseAligner,
    coherence_state: CoherenceState,
    gate_policy: GatePolicy,
    frame_counter: u64,
}

impl RuvSensePipeline {
    pub fn new() -> Self;
    pub fn with_config(config: RuvSenseConfig) -> Self;
    pub fn tick(&mut self);  // 每感知周期调用
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构

```
src/
├── lib.rs                    # 公共 API 导出、SignalError 定义
├── csi_processor.rs          # 789 行: CSI 处理核心
├── phase_sanitizer.rs        # 900 行: 相位清洗
├── features.rs               # 877 行: 特征提取
├── motion.rs                 # 834 行: 运动检测
├── hardware_norm.rs          # 399 行: 硬件标准化 (ADR-027)
├── hampel.rs                 # 240 行: Hampel 滤波器
├── bvp.rs                    # 381 行: 体速度剖面
├── csi_ratio.rs              # 198 行: CSI 比率模型
├── fresnel.rs                # 448 行: Fresnel 呼吸模型
├── spectrogram.rs            # 367 行: 频谱图生成
├── subcarrier_selection.rs   # 388 行: 子载波选择
└── ruvsense/                 # ADR-029 RuvSense 管道
    ├── mod.rs                # 327 行: 管道编排器
    ├── multiband.rs          # 441 行: 多频段融合
    ├── phase_align.rs        # 457 行: 相位对齐
    ├── multistatic.rs        # 562 行: 多节点融合
    ├── coherence.rs          # 464 行: 相干性评分
    ├── coherence_gate.rs     # 365 行: 门控策略
    ├── pose_tracker.rs       # 1000+ 行: 姿态跟踪
    ├── gesture.rs            # 手势识别
    ├── field_model.rs        # 场模型
    ├── tomography.rs         # 层析成像
    ├── cross_room.rs         # 跨房间感知
    ├── adversarial.rs        # 对抗感知
    ├── intention.rs          # 意图识别
    ├── longitudinal.rs       # 纵向研究
    ├── temporal_gesture.rs   # 时序手势
    └── attractor_drift.rs    # 吸引子漂移
```

### 4.2 关键代码路径

| 功能 | 入口函数 | 文件 |
|-----|---------|------|
| CSI 预处理 | `CsiProcessor::preprocess()` | `csi_processor.rs:561` |
| 相位解缠绕 | `PhaseSanitizer::unwrap_phase()` | `phase_sanitizer.rs:285` |
| 特征提取 | `FeatureExtractor::extract()` | `features.rs:630` |
| 运动检测 | `MotionDetector::detect_human()` | `motion.rs:484` |
| 硬件标准化 | `HardwareNormalizer::normalize()` | `hardware_norm.rs:131` |
| Hampel 滤波 | `hampel_filter()` | `hampel.rs:51` |
| BVP 提取 | `extract_bvp()` | `bvp.rs:70` |
| 多频段融合 | `MultiBandBuilder::build()` | `ruvsense/multiband.rs:113` |
| 相位对齐 | `PhaseAligner::align()` | `ruvsense/phase_align.rs:116` |
| 多节点融合 | `MultistaticFuser::fuse()` | `ruvsense/multistatic.rs:142` |
| 相干评分 | `CoherenceState::update()` | `ruvsense/coherence.rs:151` |
| 门控决策 | `GatePolicy::evaluate()` | `ruvsense/coherence_gate.rs:132` |
| 姿态预测 | `PoseTracker::predict_all()` | `ruvsense/pose_tracker.rs:506` |
| 关键点更新 | `KeypointState::update()` | `ruvsense/pose_tracker.rs:145` |

### 4.3 测试覆盖

```
tests/
└── validation_test.rs          # 407 行: 算法正确性验证
    - validate_phase_unwrapping_correctness
    - validate_amplitude_rms
    - validate_doppler_calculation
    - validate_spectral_analysis
    - validate_complex_conversion
    - validate_motion_detection_sensitivity
    - validate_correlation_features
    - validate_phase_coherence

 benches/
 └── signal_bench.rs            # 208 行: 性能基准测试
     - bench_csi_preprocessing
     - bench_phase_sanitization
     - bench_feature_extraction
     - bench_motion_detection
     - bench_full_pipeline
```

---

## 5. 依赖与外部交互

### 5.1 Cargo 依赖

```toml
[dependencies]
# 核心工具
thiserror.workspace = true
serde = { workspace = true }
serde_json.workspace = true
chrono = { version = "0.4", features = ["serde"] }

# 信号处理
ndarray = { workspace = true }
ndarray-linalg = { workspace = true, optional = true }  # eigenvalue feature
rustfft.workspace = true
num-complex.workspace = true
num-traits.workspace = true

# 图算法 (RuVector)
ruvector-mincut = { workspace = true }
ruvector-attn-mincut = { workspace = true }

# Attention 和求解器
ruvector-attention = { workspace = true }
ruvector-solver = { workspace = true }

# Midstreamer 集成 (ADR-032a)
midstreamer-temporal-compare = { workspace = true }
midstreamer-attractor = { workspace = true }

# 内部依赖
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
```

### 5.2 外部 crate 交互

| Crate | 用途 | 使用位置 |
|-------|------|---------|
| `ndarray` | 多维数组运算 | 所有信号处理模块 |
| `rustfft` | FFT/IFFT 计算 | `features.rs`, `bvp.rs`, `spectrogram.rs` |
| `ruvector-mincut` | 图分割 (子载波/人物分离) | `subcarrier_selection.rs`, `multistatic.rs` |
| `ruvector-attn-mincut` | Attention 门控 | `spectrogram.rs` |
| `ruvector-attention` | Scaled Dot-Product Attention | `bvp.rs` |
| `ruvector-solver` | Neumann 求解器 (相位对齐) | `phase_align.rs`, `fresnel.rs` |
| `wifi-densepose-core` | 共享数据类型 | `lib.rs` |

### 5.3 调用方与被调用方

```
调用方 (上游):
├── wifi-densepose-cli (命令行工具)
├── wifi-densepose-server (推理服务器)
├── wifi-densepose-esp32 (固件端)
└── 外部 ML 模型 (通过 C FFI 或 gRPC)

被调用方 (下游):
└── wifi-densepose-core (基础数据类型、协议定义)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性风险

| 风险点 | 位置 | 影响 | 缓解措施 |
|-------|------|------|---------|
| 除零风险 | `features.rs:296` | 相关系数计算崩溃 | `std_prod > 1e-10` 检查 |
| 零 MAD | `hampel.rs:82` | Hampel 滤波误判 | 零 MAD 时直接判定偏差 |
| 协方差坍塌 | `pose_tracker.rs:201` | Kalman 滤波发散 | `variance < 1e-6` 保护 |
| Softmax 溢出 | `multistatic.rs:276` | 权重计算错误 | 减去 max logit |

#### 6.1.2 性能风险

| 操作 | 复杂度 | 潜在问题 |
|-----|-------|---------|
| 相位解缠绕 (Itoh) | O(n²) | 大子载波数时慢 |
| MinCut 分割 | O(n^1.5 log n) | 子载波数 > 100 时显著 |
| DTW 手势匹配 | O(n²) | 长序列实时性差 |
| SVD 场模型 | O(n³) | 大矩阵时不可用 |

#### 6.1.3 算法边界

```rust
// phase_sanitizer.rs - 最小滤波长度检查
if ncols < min_filter_length {  // min_filter_length = 18
    return Ok(phase_data.clone());  // 跳过滤波
}

// bvp.rs - 样本数检查
if n_samples < config.window_size {
    return Err(BvpError::InsufficientSamples { ... });
}

// pose_tracker.rs - 生命周期阈值
pub const birth_hits: u64 = 2;      // 至少需要 2 帧确认
pub const loss_misses: u64 = 5;    // 5 帧丢失标记为 Lost
pub const reid_window: u64 = 100;  // 5 秒 @ 20Hz Re-ID 窗口
```

### 6.2 边界条件

| 边界 | 限制 | 说明 |
|-----|------|------|
| 最小子载波数 | 4 | MinCut 分割需要 |
| 最大历史长度 | 500 帧 | `CsiProcessorConfig::max_history_size` |
| 相干阈值范围 | (0, 1) | 越界值被 clamp |
| 相位范围 | [-π, π] | 越界触发 InvalidData 错误 |
| 采样率 | > 0 | 零或负值触发 InvalidConfig |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 加速**
   - 当前: 纯 Rust 标量运算
   - 建议: 对 FFT、矩阵运算使用 `packed_simd` 或 `std::simd`

2. **并行化**
   - 当前: 单线程处理
   - 建议: 使用 `rayon` 并行处理多天线/多子载波

3. **内存优化**
   - 当前: `Vec` 频繁分配
   - 建议: 使用对象池重用 `CsiData` 缓冲区

#### 6.3.2 算法改进

1. **相位解缠绕**
   - 当前: 1D/2D 基础算法
   - 建议: 实现基于质量图的最小不连续算法 (MCF)

2. **运动检测**
   - 当前: 手工特征 + 阈值
   - 建议: 集成轻量级 ML 分类器 (如 Bonsai)

3. **多节点同步**
   - 当前: 软件时间戳对齐
   - 建议: 支持 PTP/gPTP 硬件时间同步

#### 6.3.3 可靠性增强

1. **错误处理**
   - 当前: 部分错误返回默认值
   - 建议: 统一使用 `thiserror` 并添加错误链

2. **配置验证**
   - 当前: 运行时检查
   - 建议: 使用 `validator` crate 编译期验证

3. **可观测性**
   - 当前: 基础统计
   - 建议: 集成 `tracing` 实现结构化日志和指标

#### 6.3.4 功能扩展

1. **更多窗函数**: Kaiser, Gaussian, Tukey
2. **自适应滤波**: LMS/RLS 消除干扰
3. **压缩感知**: 稀疏信号恢复
4. **联邦学习**: 分布式模型更新

---

## 7. 总结

`wifi-densepose-signal` 是一个功能完备、架构清晰的 WiFi 信号处理库。它实现了从原始 CSI 到结构化姿态特征的全链路处理，特别在多静态感知 (RuvSense) 方面具有创新性设计。

**核心优势**:
- 模块化设计，职责清晰
- 丰富的算法实现 (相位处理、特征提取、跟踪)
- 跨硬件兼容性
- 完善的测试覆盖

**主要改进空间**:
- 性能优化 (SIMD/并行化)
- 算法精度提升 (高级相位解缠绕)
- 可观测性增强

---

**文档版本**: 1.0  
**代码行数统计**: ~12,000 行 (含测试)  
**测试覆盖率**: 所有公共 API 均有单元测试覆盖
