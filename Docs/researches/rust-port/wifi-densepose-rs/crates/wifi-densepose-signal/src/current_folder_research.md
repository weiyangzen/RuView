# WiFi-DensePose Signal Crate 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-signal` crate 是 WiFi-DensePose 系统的**核心信号处理层**，负责将原始 WiFi CSI (Channel State Information) 数据转换为可用于人体姿态估计的规范化特征表示。该 crate 位于硬件抽象层与神经网络推理层之间，承担以下核心职责：

- **CSI 数据预处理**: 噪声去除、窗口化、归一化
- **相位处理**: 解缠绕、异常值移除、平滑滤波
- **特征提取**: 幅度、相位、相关性、多普勒、功率谱密度特征
- **运动检测**: 人体存在检测与运动分析
- **跨硬件兼容**: 支持 ESP32-S3、Intel 5300、Atheros 等多种 WiFi 芯片
- **多节点融合**: 多静态 (multistatic) 传感器网络数据融合

### 1.2 架构上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                      WiFi-DensePose System                       │
├─────────────────────────────────────────────────────────────────┤
│  Hardware Layer    │  ESP32-S3 / Intel 5300 / Atheros NICs       │
├────────────────────┼─────────────────────────────────────────────┤
│  ↓                 │  Raw CSI ( amplitude + phase )              │
├────────────────────┼─────────────────────────────────────────────┤
│  SIGNAL CRATE      │  wifi-densepose-signal (本 crate)           │
│  (本研究目录)      │  • CSI Processor                            │
│                    │  • Phase Sanitizer                          │
│                    │  • Feature Extractor                        │
│                    │  • Motion Detector                          │
│                    │  • Hardware Normalizer                      │
│                    │  • RuvSense Pipeline                        │
├────────────────────┼─────────────────────────────────────────────┤
│  ↓                 │  Processed Features (BVP, Spectrogram)      │
├────────────────────┼─────────────────────────────────────────────┤
│  Neural Layer      │  wifi-densepose-nn (DensePose inference)    │
├────────────────────┼─────────────────────────────────────────────┤
│  Application Layer │  Pose tracking, gesture recognition         │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 关键用户场景

| 场景 | 描述 | 涉及模块 |
|------|------|----------|
| 实时姿态估计 | 50ms TDMA 周期内完成 CSI 处理到姿态输出 | `csi_processor`, `ruvsense` |
| 跨房间感知 | 多节点数据融合消除单点盲区 | `ruvsense/multistatic` |
| 呼吸监测 | 基于菲涅尔区模型的微动检测 | `fresnel` |
| 手势识别 | 短时运动模式特征提取 | `bvp`, `spectrogram` |
| 硬件迁移 | 不同 WiFi 芯片数据格式统一 | `hardware_norm` |

---

## 2. 功能点目的

### 2.1 模块功能矩阵

| 模块 | 文件路径 | 核心功能 | 算法/技术 |
|------|----------|----------|-----------|
| **CSI Processor** | `csi_processor.rs` | CSI 数据结构与预处理管道 | Hamming 窗口、Z-score 归一化、噪声阈值 |
| **Phase Sanitizer** | `phase_sanitizer.rs` | 相位清洗与解缠绕 | 4种解缠绕算法 (Standard/Custom/Itoh/QualityGuided)、Z-score 异常检测 |
| **Feature Extractor** | `features.rs` | 多维度特征提取 | FFT、自相关、相干性计算 |
| **Motion Detector** | `motion.rs` | 人体检测与运动分析 | 加权置信度融合、自适应阈值、时序平滑 |
| **Hardware Normalizer** | `hardware_norm.rs` | 跨硬件 CSI 标准化 | Catmull-Rom 插值、Z-score、线性去趋势 |
| **Hampel Filter** | `hampel.rs` | 鲁棒异常值检测 | MAD (Median Absolute Deviation) |
| **Fresnel Model** | `fresnel.rs` | 呼吸/微动物理模型 | 菲涅尔区几何、自相关周期检测 |
| **BVP Extractor** | `bvp.rs` | 身体速度谱提取 | STFT、注意力加权融合 |
| **CSI Ratio** | `csi_ratio.rs` | 天线对共轭乘法 | CFO/SFO/PDD 消除 |
| **Spectrogram** | `spectrogram.rs` | 时频谱图生成 | STFT、注意力门控 (attn-mincut) |
| **Subcarrier Selection** | `subcarrier_selection.rs` | 敏感子载波选择 | 方差比排序、MinCut 分区 |
| **RuvSense** | `ruvsense/` | 多静态感知管道 | TDMA 融合、相干性门控、Kalman 跟踪 |

### 2.2 核心数据结构

#### CsiData - CSI 数据容器
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiData {
    pub timestamp: DateTime<Utc>,
    pub amplitude: Array2<f64>,      // (num_antennas × num_subcarriers)
    pub phase: Array2<f64>,          // (num_antennas × num_subcarriers)
    pub frequency: f64,              // 中心频率 (Hz)
    pub bandwidth: f64,              // 带宽 (Hz)
    pub num_subcarriers: usize,
    pub num_antennas: usize,
    pub snr: f64,
    pub metadata: CsiMetadata,
}
```

#### CsiFeatures - 完整特征集合
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,      // 均值、方差、峰值、RMS、动态范围
    pub phase: PhaseFeatures,              // 差分、方差、梯度、相干性
    pub correlation: CorrelationFeatures,  // 天线间相关矩阵
    pub doppler: Option<DopplerFeatures>,  // 多普勒频移 (需时序历史)
    pub psd: PowerSpectralDensity,         // 功率谱密度
    pub timestamp: DateTime<Utc>,
    pub metadata: FeatureMetadata,
}
```

#### FusedSensingFrame - 多节点融合帧
```rust
#[derive(Debug, Clone)]
pub struct FusedSensingFrame {
    pub timestamp_us: u64,
    pub fused_amplitude: Vec<f32>,     // 注意力加权融合幅度
    pub fused_phase: Vec<f32>,         // 注意力加权融合相位
    pub node_frames: Vec<MultiBandCsiFrame>,
    pub node_positions: Vec<[f32; 3]>, // 3D 空间位置
    pub active_nodes: usize,
    pub cross_node_coherence: f32,     // 跨节点一致性评分
}
```

---

## 3. 具体技术实现

### 3.1 相位解缠绕算法

位于 `phase_sanitizer.rs`，实现 4 种解缠绕策略：

#### Standard 方法 (numpy 风格)
```rust
fn unwrap_1d(data: &mut [f64]) {
    let mut correction = 0.0;
    let mut prev_wrapped = data[0];
    for i in 1..data.len() {
        let diff = data[i] - prev_wrapped;
        if diff > PI { correction -= 2.0 * PI; }
        else if diff < -PI { correction += 2.0 * PI; }
        data[i] += correction;
        prev_wrapped = data[i] - correction;  // 保存原始包裹值
    }
}
```

#### Itoh 2D 方法
先按行解缠绕，再按列解缠绕，适用于 2D 相位数据：
```rust
fn unwrap_itoh(&self, phase_data: &Array2<f64>) -> Result<Array2<f64>> {
    // 1. 行方向解缠绕
    for i in 0..nrows { unwrap_1d(row); }
    // 2. 列方向解缠绕
    for j in 0..ncols { unwrap_1d(col); }
}
```

### 3.2 Hampel 鲁棒滤波

位于 `hampel.rs`，使用 MAD (Median Absolute Deviation) 替代标准差：

```rust
const MAD_SCALE: f64 = 1.4826;  // σ = 1.4826 * MAD (高斯分布)

pub fn hampel_filter(signal: &[f64], config: &HampelConfig) -> Result<HampelResult> {
    for i in 0..n {
        let window = &signal[start..end];
        let med = median(window);
        let mad = median_absolute_deviation(window, med);
        let sigma = MAD_SCALE * mad;
        
        if (signal[i] - med).abs() > config.threshold * sigma {
            // 异常值替换为中位数
            filtered[i] = med;
            outlier_indices.push(i);
        }
    }
}
```

**优势**: 可抵抗高达 50% 的数据污染，而 Z-score 方法会被异常值污染均值。

### 3.3 硬件标准化 (ADR-027)

位于 `hardware_norm.rs`，解决跨芯片兼容问题：

```rust
pub fn normalize(&self, raw_amp: &[f64], raw_phase: &[f64], hw: HardwareType) 
    -> Result<CanonicalCsiFrame> {
    // 1. Catmull-Rom 三次插值重采样到标准 56 子载波
    let amp_resampled = resample_cubic(raw_amp, self.canonical_subcarriers);
    let phase_resampled = resample_cubic(raw_phase, self.canonical_subcarriers);
    
    // 2. Z-score 归一化 (使用预统计或在线计算)
    let amp_normalized = zscore_normalize(&amp_resampled, self.hw_stats.get(&hw));
    
    // 3. 相位清洗: 解缠绕 + 线性趋势去除
    let phase_sanitized = sanitize_phase(&phase_resampled);
}
```

**支持硬件映射**:
| 子载波数 | 检测硬件类型 | MIMO 流数 |
|----------|--------------|-----------|
| 64 | ESP32-S3 | 1 (SISO) |
| 30 | Intel 5300 | 3 |
| 56 | Atheros | 3 |
| 其他 | Generic | 1 |

### 3.4 身体速度谱 (BVP) 提取

位于 `bvp.rs`，实现 Widar 3.0 算法：

```rust
pub fn extract_bvp(csi_temporal: &Array2<f64>, sample_rate: f64, config: &BvpConfig) 
    -> Result<BodyVelocityProfile> {
    // 1. 对每个子载波应用 STFT
    for sc in 0..n_sc {
        for frame in 0..n_frames {
            let mut buffer: Vec<Complex64> = ...;  // Hann 窗口 + DC 去除
            fft.process(&mut buffer);
            aggregated[[bin, frame]] += buffer[bin].norm();
        }
    }
    
    // 2. 多普勒频率映射到速度: v = f_doppler * λ / 2
    let doppler_freq = 2.0 * velocity / wavelength;
    let fft_bin = (doppler_freq.abs() / freq_resolution).round() as usize;
    
    // 3. 注意力加权融合 (使用 ruvector-attention)
    attention_weighted_bvp(&stft_rows, &sensitivity, n_velocity_bins)
}
```

### 3.5 多静态融合 (RuvSense)

位于 `ruvsense/` 目录，实现 ADR-029 规范的多节点感知管道：

#### 管道流程
```
MultiBandCsiFrame (per node)
    ↓
PhaseAligner (LO 相位校正)
    ↓
MultistaticFuser (注意力加权融合)
    ↓
CoherenceState (一致性评分)
    ↓
CoherenceGate (Accept/PredictOnly/Reject/Recalibrate)
    ↓
PoseTracker (17 关键点 Kalman 跟踪)
```

#### 注意力加权融合算法
```rust
fn attention_weighted_fusion(amplitudes: &[&[f32]], phases: &[&[f32]], temperature: f32) 
    -> (Vec<f32>, Vec<f32>, f32) {
    // 1. 计算共识参考 (均值)
    let mean_amp = compute_mean(amplitudes);
    
    // 2. 计算各节点与共识的余弦相似度
    for (n, amp) in amplitudes.iter().enumerate() {
        let similarity = cosine_similarity(amp, &mean_amp);
        logits[n] = similarity / temperature;
    }
    
    // 3. Softmax 归一化权重
    let weights = softmax(&logits);
    
    // 4. 加权融合 (幅度直接加权，相位用 sin/cos 加权避免缠绕)
    for (n, (amp, ph)) in amplitudes.iter().zip(phases.iter()).enumerate() {
        fused_amp[i] += weights[n] * amp[i];
        fused_ph_sin[i] += weights[n] = ph[i].sin();
        fused_ph_cos[i] += weights[n] * ph[i].cos();
    }
    fused_ph[i] = atan2(fused_ph_sin[i], fused_ph_cos[i]);
}
```

### 3.6 相干性评分与门控

位于 `ruvsense/coherence.rs` 和 `coherence_gate.rs`：

#### 相干性计算
```rust
pub fn coherence_score(current: &[f32], reference: &[f32], variance: &[f32]) -> f32 {
    // z-score 加权高斯似然
    for i in 0..n {
        let z = (current[i] - reference[i]).abs() / variance[i].sqrt();
        let weight = 1.0 / (variance[i] + epsilon);
        let likelihood = (-0.5 * z * z).exp();
        weighted_sum += likelihood * weight;
        weight_sum += weight;
    }
    (weighted_sum / weight_sum).clamp(0.0, 1.0)
}
```

#### 门控决策状态机
```rust
pub enum GateDecision {
    Accept,         // 相干性 ≥ accept_threshold，正常更新
    PredictOnly,    // 相干性 < accept_threshold，仅用预测
    Reject,         // 相干性 < drift_threshold，拒绝数据
    Recalibrate,    // 连续 stale 帧过多，触发重新标定
}
```

### 3.7 17 关键点 Kalman 跟踪

位于 `ruvsense/pose_tracker.rs`：

#### KeypointState 结构
```rust
pub struct KeypointState {
    pub state: [f32; 6],        // [x, y, z, vx, vy, vz]
    pub covariance: [f32; 21],  // 6x6 协方差上三角 (行优先)
    pub confidence: f32,
}
```

#### 预测步骤 (常速度模型)
```rust
pub fn predict(&mut self, dt: f32, process_noise_accel: f64) {
    // 状态预测: x' = x + v * dt
    self.state[0] += self.state[3] * dt;  // x + vx*dt
    self.state[1] += self.state[4] * dt;  // y + vy*dt
    self.state[2] += self.state[5] * dt;  // z + vz*dt
    
    // 协方差预测: P' = F*P*F^T + Q
    let pos_q = q * dt4 / 4.0;  // 位置过程噪声
    let vel_q = q * dt2;        // 速度过程噪声
    self.covariance[0] += pos_q;   // xx
    self.covariance[6] += pos_q;   // yy
    self.covariance[11] += pos_q;  // zz
}
```

#### 生命周期状态机
```
Tentative (2 frames) → Active → Lost (5 frames) → Terminated
        ↑___________________________|
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心模块文件清单

| 文件路径 | 行数 | 主要类型/函数 |
|----------|------|---------------|
| `src/lib.rs` | 117 | 模块导出、SignalError、prelude |
| `src/csi_processor.rs` | 789 | CsiData, CsiProcessor, CsiPreprocessor |
| `src/phase_sanitizer.rs` | 900 | PhaseSanitizer, UnwrappingMethod |
| `src/features.rs` | 877 | FeatureExtractor, CsiFeatures, DopplerFeatures |
| `src/motion.rs` | 834 | MotionDetector, MotionScore, HumanDetectionResult |
| `src/hardware_norm.rs` | 399 | HardwareNormalizer, HardwareType, CanonicalCsiFrame |
| `src/hampel.rs` | 240 | hampel_filter, HampelConfig |
| `src/fresnel.rs` | 448 | FresnelGeometry, FresnelBreathingEstimator |
| `src/bvp.rs` | 381 | extract_bvp, attention_weighted_bvp |
| `src/csi_ratio.rs` | 198 | conjugate_multiply, compute_ratio_matrix |
| `src/spectrogram.rs` | 367 | compute_spectrogram, gate_spectrogram |
| `src/subcarrier_selection.rs` | 388 | select_sensitive_subcarriers, mincut_subcarrier_partition |
| `src/ruvsense/mod.rs` | 327 | RuvSensePipeline, RuvSenseConfig, TrackId |
| `src/ruvsense/multistatic.rs` | 562 | MultistaticFuser, FusedSensingFrame |
| `src/ruvsense/coherence.rs` | 464 | CoherenceState, coherence_score |
| `src/ruvsense/coherence_gate.rs` | 12124 | GatePolicy, GateDecision |
| `src/ruvsense/pose_tracker.rs` | 51326 | PoseTrack, KeypointState, TrackLifecycleState |

### 4.2 关键调用链

#### 单帧处理流程
```
lib.rs::preprocess
    → csi_processor.rs::CsiProcessor::preprocess
        → CsiPreprocessor::remove_noise (阈值掩码)
        → CsiPreprocessor::apply_windowing (Hamming 窗口)
        → CsiPreprocessor::normalize_amplitude (Z-score)

lib.rs::sanitize_phase
    → phase_sanitizer.rs::PhaseSanitizer::sanitize_phase
        → unwrap_phase (解缠绕)
        → remove_outliers (Z-score 异常检测)
        → smooth_phase (移动平均)
        → filter_noise (双向指数平滑)

lib.rs::extract
    → features.rs::FeatureExtractor::extract
        → AmplitudeFeatures::from_csi_data
        → PhaseFeatures::from_csi_data
        → CorrelationFeatures::from_csi_data
        → PowerSpectralDensity::from_csi_data
```

#### 多静态融合流程
```
ruvsense/mod.rs::RuvSensePipeline
    → multiband.rs::MultiBandCsiFrame (单节点多频段聚合)
    → phase_align.rs::PhaseAligner (LO 相位校正)
    → multistatic.rs::MultistaticFuser::fuse
        → attention_weighted_fusion
    → coherence.rs::CoherenceState::update
    → coherence_gate.rs::GatePolicy::decide
    → pose_tracker.rs::PoseTracker::update
```

### 4.3 测试覆盖

| 测试文件 | 测试数量 | 覆盖范围 |
|----------|----------|----------|
| `tests/validation_test.rs` | 10 | 端到端算法正确性验证 |
| `src/csi_processor.rs` (内联) | 12 | 预处理、Builder 模式 |
| `src/phase_sanitizer.rs` (内联) | 15 | 解缠绕、异常检测、管道 |
| `src/features.rs` (内联) | 14 | 各特征提取器 |
| `src/motion.rs` (内联) | 18 | 检测、平滑、校准 |
| `src/hardware_norm.rs` (内联) | 14 | 重采样、归一化、硬件检测 |
| `src/hampel.rs` (内联) | 8 | 滤波、中位数计算 |
| `src/fresnel.rs` (内联) | 9 | 几何计算、呼吸率估计 |
| `src/bvp.rs` (内联) | 7 | BVP 提取、注意力加权 |
| `src/spectrogram.rs` (内联) | 9 | 谱图计算、门控 |
| `src/subcarrier_selection.rs` (内联) | 10 | 选择、MinCut 分区 |
| `src/ruvsense/*.rs` (内联) | 50+ | 多静态管道各阶段 |

### 4.4 基准测试

`benches/signal_bench.rs` 包含 5 个基准组：
- CSI Preprocessing (4×64, 4×128, 8×256 配置)
- Phase Sanitization (64, 128, 256, 512 长度)
- Feature Extraction (64, 128, 256 子载波)
- Motion Detection (单帧分析)
- Full Pipeline (完整管道)

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
# 核心工具
thiserror          # 错误处理
serde              # 序列化
chrono             # 时间戳

# 数值计算
ndarray            # N 维数组
ndarray-linalg     # 线性代数 (可选, eigenvalue 特性)
rustfft            # FFT 实现
num-complex        # 复数运算
num-traits         # 数值 trait

# 图算法 (RuVector 生态)
ruvector-mincut            # 最小割/聚类
ruvector-attn-mincut       # 注意力门控
ruvector-attention         # 注意力机制
ruvector-solver            # 求解器 (NeumannSolver)

# Midstreamer 集成 (ADR-032a)
midstreamer-temporal-compare
midstreamer-attractor

# 内部依赖
wifi-densepose-core        # 核心类型定义
```

### 5.2 外部 crate 交互

| 外部 Crate | 用途 | 调用位置 |
|------------|------|----------|
| `ruvector_solver::NeumannSolver` | 菲涅尔几何求解 | `fresnel.rs::solve_fresnel_geometry` |
| `ruvector_attn_mincut::attn_mincut` | 谱图注意力门控 | `spectrogram.rs::gate_spectrogram` |
| `ruvector_mincut::MinCutBuilder` | 子载波 MinCut 分区 | `subcarrier_selection.rs::mincut_subcarrier_partition` |
| `ruvector_attention::ScaledDotProductAttention` | BVP 注意力加权 | `bvp.rs::attention_weighted_bvp` |
| `rustfft::FftPlanner` | FFT 计划与执行 | `features.rs`, `bvp.rs`, `spectrogram.rs` |

### 5.3 内部 crate 依赖关系

```
wifi-densepose-signal
    ↑ uses
wifi-densepose-core (类型定义)
    ↑ used by
wifi-densepose-nn (神经网络层)
    ↑ used by
wifi-densepose-api (API 层)
```

### 5.4 特性标志

| 特性 | 默认 | 说明 |
|------|------|------|
| `eigenvalue` | ✓ | 启用基于特征值的人数统计 (需要 BLAS) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 相位解缠绕边界条件
- **位置**: `phase_sanitizer.rs::unwrap_1d`
- **问题**: 当相位跳变恰好接近 π 时，噪声可能导致错误展开
- **缓解**: 使用 `0.9 * PI` 容差的 Custom 方法，但 Itoh 2D 方法在复杂多径下仍可能失败
- **建议**: 添加质量图引导的解缠绕作为后备策略

#### 风险 2: Hampel 滤波器性能
- **位置**: `hampel.rs::hampel_filter`
- **问题**: O(n × w × log(w)) 复杂度，窗口大时性能下降
- **缓解**: 当前默认 half_window=3，总窗口 7 点
- **建议**: 考虑使用快速选择算法优化中位数计算到 O(n × w)

#### 风险 3: 多节点时间同步
- **位置**: `ruvsense/multistatic.rs`
- **问题**: 5000μs guard_interval 可能不足以覆盖网络抖动
- **缓解**: 使用 median timestamp 作为融合时间戳
- **建议**: 添加 NTP/PTP 同步状态检查，时间不同步时降级为单节点模式

#### 风险 4: 协方差矩阵简化
- **位置**: `ruvsense/pose_tracker.rs::KeypointState`
- **问题**: Kalman 更新使用对角近似，忽略位置-速度相关性
- **缓解**: 当前参数下目标精度 <8cm RMS
- **建议**: 评估完整 6x6 协方差更新的计算成本与精度收益

### 6.2 边界条件

| 边界 | 限制值 | 超出行为 |
|------|--------|----------|
| 最小子载波数 | 2 | `hardware_norm.rs` 插值失败 |
| 最大历史长度 | 500 (可配置) | CSI 处理器自动丢弃旧帧 |
| 最小采样率 | >0 | `CsiProcessorConfig::validate` 返回错误 |
| 最大节点数 | 4 (默认, 可配置) | `RuvSenseConfig::max_nodes` |
| 相干阈值范围 | 0.0-1.0 | clamp 到边界 |
| 嵌入维度 | 128 (默认) | `PoseTrack::embedding` 固定长度 |

### 6.3 改进建议

#### 建议 1: SIMD 优化
- **目标**: `features.rs` 中的 FFT 后处理、`bvp.rs` 的 STFT 聚合
- **方案**: 使用 `packed_simd` 或 `std::simd` 加速幅度/相位计算
- **预期收益**: 2-4x 特征提取速度提升

#### 建议 2: 增量式 BVP 计算
- **目标**: `bvp.rs::extract_bvp`
- **方案**: 滑动窗口 FFT，复用重叠部分的变换结果
- **预期收益**:  hop_size < window_size 时减少 50-75% 计算量

#### 建议 3: 自适应子载波选择
- **目标**: `subcarrier_selection.rs`
- **方案**: 在线跟踪子载波灵敏度变化，动态调整选择
- **预期收益**: 环境变化时保持最佳 SNR

#### 建议 4: 硬件加速 FFT
- **目标**: 所有 FFT 调用点
- **方案**: 条件编译支持 Intel MKL、Apple Accelerate、CUDA cuFFT
- **预期收益**: 大规模数据处理时 5-10x 加速

#### 建议 5: 增强型门控策略
- **目标**: `coherence_gate.rs`
- **方案**: 引入机器学习分类器替代阈值门控
- **预期收益**: 减少误接受/误拒绝率

### 6.4 测试缺口

| 缺口 | 影响 | 建议补充 |
|------|------|----------|
| 多线程安全测试 | 管道可能在多线程环境使用 | 添加 `Send + Sync` 编译时验证 |
| 长时间运行测试 | 内存泄漏、数值漂移 | 24 小时连续运行测试 |
| 真实硬件数据测试 | 当前仅使用合成数据 | 录制 ESP32 CSI 样本作为 fixtures |
| 边界压力测试 | 极端参数下的稳定性 | 最大/最小配置模糊测试 |

---

## 7. 总结

`wifi-densepose-signal` crate 是一个功能完备、架构清晰的 WiFi 信号处理库。其核心优势包括：

1. **算法多样性**: 提供 4 种相位解缠绕、多种特征提取、Hampel 鲁棒滤波等选择
2. **硬件兼容性**: 通过 `hardware_norm` 模块实现跨芯片数据统一
3. **多节点融合**: `ruvsense` 模块实现生产级的多静态感知管道
4. **测试覆盖**: 内联测试 + 验证测试 + 基准测试的三层体系

主要改进方向应聚焦于性能优化 (SIMD、增量计算) 和鲁棒性增强 (自适应算法、真实数据验证)。

---

*文档结束*
