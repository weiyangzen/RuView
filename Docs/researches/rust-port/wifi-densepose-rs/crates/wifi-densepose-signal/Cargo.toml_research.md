# wifi-densepose-signal Crate 研究文档

**研究目标**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/Cargo.toml`  
**研究范围**: 代码、配置、测试、依赖关系及实现上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与作用

`wifi-densepose-signal` 是 WiFi-DensePose Rust 移植版的核心信号处理 crate，负责将原始 WiFi CSI (Channel State Information) 数据转换为可用于人体姿态估计的规范化特征表示。该 crate 位于整个系统的数据流中游，承上启下：

- **上游输入**: 来自硬件抽象层 (`wifi-densepose-hardware`) 或核心类型 crate (`wifi-densepose-core`) 的原始 CSI 数据
- **下游输出**: 向神经网络 crate (`wifi-densepose-nn`) 和 API 层 (`wifi-densepose-api`) 提供处理后的特征向量

### 1.2 核心职责

| 职责领域 | 具体功能 | 对应模块 |
|---------|---------|---------|
| CSI 预处理 | 噪声过滤、加窗、归一化 | `csi_processor.rs` |
| 相位处理 | 相位解缠绕、异常值剔除、平滑滤波 | `phase_sanitizer.rs` |
| 特征提取 | 幅度/相位/相关性/多普勒/功率谱密度特征 | `features.rs` |
| 运动检测 | 人体存在检测、运动评分、置信度计算 | `motion.rs` |
| 硬件适配 | 跨硬件 CSI 帧规范化 (ESP32/Intel/Atheros) | `hardware_norm.rs` |
| 子载波选择 | 基于方差比的最敏感子载波选择 | `subcarrier_selection.rs` |
| 时频分析 | 频谱图生成、STFT、窗函数 | `spectrogram.rs` |
| 鲁棒滤波 | Hampel 滤波器 (抗 50% 污染) | `hampel.rs` |
| 身体速度剖面 | BVP 提取、跨域泛化 | `bvp.rs` |
| Fresnel 模型 | 呼吸率估计、几何求解 | `fresnel.rs` |
| 多静态融合 | RuvSense 多节点感知管道 | `ruvsense/` |

### 1.3 架构上下文

```
wifi-densepose-hardware → wifi-densepose-core → wifi-densepose-signal → wifi-densepose-nn → wifi-densepose-api
                              ↑                                              ↓
                              └──────────── 配置/元数据 ───────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能特性矩阵

Cargo.toml 中定义的 `[features]` 区块：

```toml
[features]
default = ["eigenvalue"]
## Enable eigenvalue-based person counting (requires BLAS via ndarray-linalg).
## Disable with --no-default-features to use the diagonal fallback instead.
eigenvalue = ["ndarray-linalg"]
```

| 特性 | 目的 | 依赖影响 |
|-----|------|---------|
| `eigenvalue` (默认) | 启用基于特征值的人数计数算法 | 引入 `ndarray-linalg` (BLAS 后端) |
| 无默认特性 | 使用对角线回退算法，减少依赖 | 不链接 BLAS，体积更小 |

**设计考量**: 该特性开关允许在资源受限环境 (如 WASM 边缘部署) 中禁用 BLAS 依赖，使用纯 Rust 实现的回退算法。

### 2.2 核心功能模块详解

#### 2.2.1 CSI 处理器 (`csi_processor.rs`)

**目的**: 将原始 CSI 数据清洗为标准化格式

**关键流程**:
1. **噪声剔除**: 基于幅度阈值 (dB) 的掩码过滤
2. **加窗处理**: Hamming 窗减少频谱泄漏
3. **幅度归一化**: 单位方差标准化
4. **历史管理**: 循环缓冲区维护时序上下文

**数据结构**:
```rust
pub struct CsiData {
    pub timestamp: DateTime<Utc>,
    pub amplitude: Array2<f64>,  // (num_antennas × num_subcarriers)
    pub phase: Array2<f64>,      // (num_antennas × num_subcarriers)
    pub frequency: f64,          // 中心频率 (Hz)
    pub bandwidth: f64,          // 带宽 (Hz)
    pub snr: f64,                // 信噪比 (dB)
    pub metadata: CsiMetadata,
}
```

#### 2.2.2 相位消毒器 (`phase_sanitizer.rs`)

**目的**: 消除相位测量中的 2π 跳变、异常值和噪声

**算法实现**:
- **解缠绕方法**: Standard (numpy 风格)、Custom (逐行)、Itoh (2D)、QualityGuided (质量引导)
- **异常值检测**: Z-score 方法，可配置阈值 (默认 3.0)
- **平滑滤波**: 移动平均，支持奇数窗宽
- **噪声过滤**: 双向指数平滑 (零相位失真)

**关键代码路径**:
```rust
// 1D 相位解缠绕核心算法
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

#### 2.2.3 特征提取器 (`features.rs`)

**目的**: 从 CSI 数据中提取多维度特征向量

**特征类型**:

| 特征类别 | 提取内容 | 计算复杂度 |
|---------|---------|-----------|
| `AmplitudeFeatures` | 均值、方差、峰值、RMS、动态范围 | O(n) |
| `PhaseFeatures` | 相位差、方差、梯度、相干性 | O(n²) |
| `CorrelationFeatures` | 天线间相关矩阵、均值/最大相关性 | O(n²m) |
| `DopplerFeatures` | 多普勒频移、峰值频率、展宽 | O(n log n) |
| `PowerSpectralDensity` | PSD、总功率、质心、带宽 | O(n log n) |

**多普勒计算**: 使用时域 FFT 检测频率偏移，映射到速度:
```rust
let doppler_freq = if max_idx <= num_samples / 2 {
    max_idx as f64 * freq_resolution
} else {
    (max_idx as i64 - num_samples as i64) as f64 * freq_resolution
};
```

#### 2.2.4 运动检测器 (`motion.rs`)

**目的**: 检测人体存在并量化运动强度

**评分机制**:
```rust
// 带多普勒的加权组合
let total = 0.3 * variance_component 
          + 0.2 * correlation_component 
          + 0.2 * phase_component 
          + 0.3 * doppler;

// 无多普勒回退
let total = 0.4 * variance + 0.3 * correlation + 0.3 * phase;
```

**自适应阈值**: 基于历史运动分数的均值+标准差动态调整

#### 2.2.5 硬件规范化器 (`hardware_norm.rs`)

**目的**: 解决跨硬件模型泛化问题 (ADR-027 MERIDIAN Phase 1)

**支持的硬件类型**:
| 硬件 | 子载波数 | MIMO 流数 | 检测特征 |
|-----|---------|----------|---------|
| ESP32-S3 | 64 | 1 | 子载波数匹配 |
| Intel 5300 | 30 | 3 | 子载波数匹配 |
| Atheros | 56 | 3 | 子载波数匹配 |
| Generic | 56 | 1 | 默认回退 |

**处理流程**:
1. **子载波重采样**: Catmull-Rom 三次插值到规范 56 子载波
2. **Z-score 归一化**: 使用每硬件统计或运行时计算
3. **相位消毒**: 解缠绕 + 线性趋势去除

#### 2.2.6 RuvSense 多静态管道 (`ruvsense/`)

**目的**: ADR-029 实现的多节点 WiFi 感知

**六阶段管道**:
1. **Multi-Band Fusion** (`multiband.rs`): 信道跳频聚合
2. **Phase Alignment** (`phase_align.rs`): LO 相位旋转校正
3. **Multistatic Fusion** (`multistatic.rs`): 注意力加权跨节点融合
4. **Coherence Scoring** (`coherence.rs`): z-score 相干性计算
5. **Coherence Gating** (`coherence_gate.rs`): Accept/PredictOnly/Reject/Recalibrate 决策
6. **Pose Tracking** (`pose_tracker.rs`): 17 关键点 Kalman 跟踪

**关键数据结构**:
```rust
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

---

## 3. 具体技术实现

### 3.1 关键算法实现

#### 3.1.1 Hampel 滤波器 (鲁棒异常值检测)

**数学基础**: Hampel (1974) 影响曲线理论

```rust
const MAD_SCALE: f64 = 1.4826; // MAD 到 σ 的转换系数

fn median_absolute_deviation(data: &[f64], med: f64) -> f64 {
    let deviations: Vec<f64> = data.iter().map(|x| (x - med).abs()).collect();
    median(&deviations)
}

// 判断逻辑
let is_outlier = if sigma > 1e-15 {
    deviation > config.threshold * sigma
} else {
    deviation > 1e-15  // 零 MAD 情况
};
```

**优势**: 可抵抗高达 50% 的数据污染，而 Z-score 方法在异常值存在时会失效

#### 3.1.2 子载波选择 (基于 MinCut)

**算法**: 使用 `ruvector-mincut` 构建相似性图，边权重 = 1/|灵敏度差|

```rust
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>) {
    let mut edges: Vec<(u64, u64, f64)> = Vec::new();
    for i in 0..n {
        for j in (i + 1)..n {
            let diff = (sensitivity[i] - sensitivity[j]).abs() as f64;
            let weight = if diff > 1e-9 { 1.0 / diff } else { 1e6 };
            if weight > min_weight { edges.push((i as u64, j as u64, weight)); }
        }
    }
    let mc = MinCutBuilder::new().exact().with_edges(edges).build()?;
    mc.partition()  // O(n^1.5 log n) 均摊
}
```

#### 3.1.3 Fresnel 呼吸模型

**物理模型**: 将胸部位移映射到信号变化

```rust
// 第 n Fresnel 区半径
pub fn fresnel_radius(&self, n: u32) -> f64 {
    let lambda = self.wavelength();
    (n as f64 * lambda * d1 * d2 / (d1 + d2)).sqrt()
}

// 位移引起的相位变化
pub fn phase_change(&self, displacement_m: f64) -> f64 {
    2.0 * PI * 2.0 * displacement_m / self.wavelength()
}

// 预期幅度变化
pub fn expected_amplitude_variation(&self, displacement_m: f64) -> f64 {
    let delta_phi = self.phase_change(displacement_m);
    (delta_phi / 2.0).sin().abs()
}
```

**呼吸率估计**: 自相关 + Fresnel 置信度加权
```rust
let rate_bpm = 60.0 / period_seconds;
let confidence = fresnel_conf * 0.4 + autocorr_conf * 0.6;
```

#### 3.1.4 身体速度剖面 (BVP)

**跨域泛化原理**: 速度分布而非原始 CSI 值

```rust
// 多普勒频率到速度的映射
let doppler_freq = 2.0 * velocity / wavelength;
let fft_bin = (doppler_freq.abs() / freq_resolution).round() as usize;

// 注意力加权聚合
let attn = ScaledDotProductAttention::new(n_velocity_bins);
attn.compute(&query, &keys, &values)
```

### 3.2 关键数据结构

| 结构 | 用途 | 内存布局 |
|-----|------|---------|
| `CsiData` | 原始 CSI 容器 | 堆分配 (ndarray) |
| `CsiProcessorConfig` | 处理流水线配置 | 栈分配 (64 字节) |
| `CsiFeatures` | 完整特征向量 | 堆分配 (多个 Array1) |
| `MotionScore` | 运动评分组件 | 栈分配 (40 字节) |
| `CanonicalCsiFrame` | 规范化的 CSI 帧 | 堆分配 (Vec<f32>) |
| `FusedSensingFrame` | 多节点融合结果 | 堆分配 (复合结构) |
| `CoherenceState` | 相干性跟踪状态 | 堆分配 (Vec<f32>) |

### 3.3 协议与接口

#### 3.3.1 内部依赖接口

```rust
// 来自 wifi-densepose-core
use wifi_densepose_core::{CsiFrame, CsiMetadata};

// ruvector 生态系统集成
use ruvector_mincut::{MinCutBuilder, DynamicMinCut};
use ruvector_attn_mincut::attn_mincut;
use ruvector_attention::ScaledDotProductAttention;
use ruvector_solver::neumann::NeumannSolver;

// midstreamer 集成 (ADR-032a)
use midstreamer_temporal_compare::TemporalComparator;
use midstreamer_attractor::AttractorDrift;
```

#### 3.3.2 序列化协议

```rust
// 特征序列化 (JSON)
#[derive(Serialize, Deserialize)]
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,
    pub phase: PhaseFeatures,
    pub correlation: CorrelationFeatures,
    pub doppler: Option<DopplerFeatures>,
    pub psd: PowerSpectralDensity,
    pub timestamp: DateTime<Utc>,
    pub metadata: FeatureMetadata,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 行数 | 职责 | 测试覆盖 |
|---------|------|------|---------|
| `src/lib.rs` | 117 | 模块聚合、错误类型、Prelude | 基础版本测试 |
| `src/csi_processor.rs` | 789 | CSI 预处理流水线 | 单元测试 (12+) |
| `src/phase_sanitizer.rs` | 900 | 相位解缠绕与消毒 | 单元测试 (15+) |
| `src/features.rs` | 877 | 多维度特征提取 | 单元测试 (10+) |
| `src/motion.rs` | 834 | 运动检测与人体存在 | 单元测试 (12+) |
| `src/hardware_norm.rs` | 399 | 跨硬件规范化 | 单元测试 (10+) |
| `src/subcarrier_selection.rs` | 388 | 敏感子载波选择 | 单元测试 (8+) |
| `src/spectrogram.rs` | 367 | 频谱图生成 | 单元测试 (7+) |
| `src/hampel.rs` | 240 | Hampel 滤波器 | 单元测试 (8+) |
| `src/bvp.rs` | 381 | 身体速度剖面 | 单元测试 (6+) |
| `src/fresnel.rs` | 448 | Fresnel 模型与呼吸估计 | 单元测试 (8+) |
| `src/csi_ratio.rs` | - | CSI 比率处理 | - |
| `src/ruvsense/mod.rs` | 327 | RuvSense 管道协调 | 单元测试 (8+) |
| `src/ruvsense/multistatic.rs` | 562 | 多节点融合 | 单元测试 (10+) |
| `src/ruvsense/coherence.rs` | 464 | 相干性计算 | 单元测试 (12+) |
| `src/ruvsense/coherence_gate.rs` | - | 相干性门控决策 | - |
| `src/ruvsense/phase_align.rs` | - | 相位对齐 | - |
| `src/ruvsense/pose_tracker.rs` | - | 姿态跟踪器 | - |
| `src/ruvsense/multiband.rs` | - | 多频段融合 | - |
| `benches/signal_bench.rs` | 208 | Criterion 基准测试 | - |
| `tests/validation_test.rs` | 407 | 算法正确性验证 | 验证测试 (8+) |

### 4.2 关键执行路径

#### 路径 1: CSI 预处理流水线
```
CsiProcessor::new(config)
  └─> preprocess(csi_data)
       ├─> remove_noise()      [阈值掩码]
       ├─> apply_windowing()   [Hamming 窗]
       └─> normalize_amplitude() [Z-score]
```

#### 路径 2: 完整特征提取
```
FeatureExtractor::new(config)
  └─> extract(csi_data)
       ├─> AmplitudeFeatures::from_csi_data()
       ├─> PhaseFeatures::from_csi_data()
       ├─> CorrelationFeatures::from_csi_data()
       └─> PowerSpectralDensity::from_csi_data()
```

#### 路径 3: 人体检测
```
MotionDetector::new(config)
  └─> detect_human(features)
       ├─> analyze_motion()           [计算运动评分]
       ├─> calculate_detection_confidence() [置信度]
       ├─> apply_temporal_smoothing() [指数平滑]
       └─> threshold_comparison       [阈值判定]
```

#### 路径 4: RuvSense 多静态融合
```
RuvSensePipeline::new(config)
  └─> tick() [每 50ms TDMA 周期]
       ├─> MultiBand fusion
       ├─> PhaseAligner::align()
       ├─> MultistaticFuser::fuse()   [注意力加权]
       ├─> CoherenceState::update()   [相干性评分]
       ├─> GatePolicy::decide()       [门控决策]
       └─> PoseTracker::update()      [Kalman 跟踪]
```

### 4.3 基准测试覆盖

`benches/signal_bench.rs` 使用 Criterion 框架测试:

| 基准 | 测试规模 | 测量指标 |
|-----|---------|---------|
| CSI 预处理 | 4×64, 4×128, 8×256 | 吞吐量 (elements/s) |
| 相位消毒 | 4×64, 4×128, 4×256, 4×512 | 吞吐量 |
| 特征提取 | 4×64, 4×128, 4×256 | 吞吐量 |
| 运动检测 | 固定 4×64 | 单次延迟 |
| 完整流水线 | 固定 4×64 | 端到端延迟 |

---

## 5. 依赖与外部交互

### 5.1 依赖图谱

```
wifi-densepose-signal
├── Core Dependencies
│   ├── thiserror (workspace)     # 错误处理宏
│   ├── serde (workspace)         # 序列化
│   ├── chrono 0.4                # 时间戳处理
│   └── serde_json (workspace)    # JSON 序列化
│
├── Signal Processing
│   ├── ndarray (workspace)       # N 维数组
│   ├── ndarray-linalg (opt)      # BLAS 线性代数
│   ├── rustfft (workspace)       # FFT 实现
│   ├── num-complex (workspace)   # 复数类型
│   └── num-traits (workspace)    # 数值 trait
│
├── Graph Algorithms
│   ├── ruvector-mincut (ws)      # 最小割算法
│   └── ruvector-attn-mincut (ws) # 注意力最小割
│
├── Attention & Solver (ADR-017)
│   ├── ruvector-attention (ws)   # 注意力机制
│   └── ruvector-solver (ws)      # Neumann 求解器
│
├── Midstreamer (ADR-032a)
│   ├── midstreamer-temporal-compare (ws)
│   └── midstreamer-attractor (ws)
│
└── Internal
    └── wifi-densepose-core 0.3.0 # 核心类型
```

### 5.2 外部 crate 交互详情

| Crate | 用途 | 版本 | 特性要求 |
|-------|------|------|---------|
| `ndarray` | CSI 数据矩阵表示 | 0.15 | `serde` |
| `ndarray-linalg` | 特征值分解 (可选) | 0.16 | `openblas-static` |
| `rustfft` | STFT/FFT 计算 | 6.1 | - |
| `ruvector-mincut` | 子载波/人员分割 | 2.0.4 | - |
| `ruvector-attn-mincut` | 跨节点注意力 | 2.0.4 | - |
| `ruvector-attention` | BVP 注意力加权 | 2.0.4 | - |
| `ruvector-solver` | 相位对齐求解 | 2.0.4 | - |
| `midstreamer-temporal-compare` | 时序比较 | 0.1.0 | - |
| `midstreamer-attractor` | 吸引子漂移 | 0.1.0 | - |

### 5.3 开发依赖

```toml
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }  # 基准测试
proptest.workspace = true                                      # 属性测试
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: BLAS 依赖编译复杂性
- **描述**: `ndarray-linalg` 需要系统 BLAS (OpenBLAS/Intel MKL)
- **影响**: 跨平台构建困难，WASM 目标不支持
- **缓解**: `--no-default-features` 禁用 `eigenvalue` 特性
- **代码位置**: `Cargo.toml:18`

#### 风险 2: 相位解缠绕边界条件
- **描述**: 2D Itoh 方法在相位噪声极大时可能失效
- **影响**: 相位不连续导致特征提取错误
- **缓解**: QualityGuided 方法作为后备，但未完全实现质量图排序
- **代码位置**: `src/phase_sanitizer.rs:358-379`

#### 风险 3: 多普勒混叠
- **描述**: 采样率不足时多普勒频率混叠
- **影响**: 速度估计错误
- **缓解**: 文档建议 1kHz 采样率，但无运行时检测
- **代码位置**: `src/features.rs:322-415`

#### 风险 4: 内存分配热点
- **描述**: 每帧多次 `Vec` 和 `Array2` 分配
- **影响**: 实时处理延迟抖动
- **缓解**: 对象池模式未实现
- **代码位置**: `src/csi_processor.rs` 历史缓冲区

### 6.2 边界条件

| 边界 | 限制 | 超出行为 |
|-----|------|---------|
| 子载波数 | 硬件决定 (30/56/64) | `UnknownHardware` 错误 |
| 历史缓冲区 | `max_history_size` (默认 500) | 循环覆盖 |
| 相位范围 | `[-π, π]` | 验证错误 |
| 采样率 | > 0 | `InvalidConfig` 错误 |
| 窗大小 | > 0 且 < 数据长度 | 错误/截断 |
| 节点数 | 默认最多 4 节点 | 可配置 |
| TDMA 周期 | 50ms (20Hz) | 时间戳不匹配错误 |

### 6.3 改进建议

#### 建议 1: 零拷贝数据处理
**优先级**: 高  
**描述**: 使用 `ndarray::ArrayView` 减少克隆操作  
**目标文件**: `src/features.rs`, `src/csi_processor.rs`

#### 建议 2: SIMD 加速
**优先级**: 中  
**描述**: 对 FFT 后处理、Z-score 归一化使用 `packed_simd` 或 `std::simd`  
**目标文件**: `src/features.rs:34-73` (幅度特征)

#### 建议 3: 固定点实现
**优先级**: 中  
**描述**: 为嵌入式目标提供 `i16`/`i32` 固定点实现  
**目标文件**: 新增 `src/fixed_point.rs`

#### 建议 4: 流式处理 API
**优先级**: 高  
**描述**: 当前 API 基于帧，应支持流式迭代器接口  
**目标文件**: 新增 `src/streaming.rs`

#### 建议 5: 相干性门控完整实现
**优先级**: 高  
**描述**: `coherence_gate.rs` 中的门控决策逻辑需要与上游管道完全集成  
**目标文件**: `src/ruvsense/coherence_gate.rs`

#### 建议 6: 配置热重载
**优先级**: 低  
**描述**: 使用 `notify` crate 支持运行时配置更新  
**目标文件**: `src/csi_processor.rs:224-255`

#### 建议 7: 增强测试覆盖
**优先级**: 中  
**描述**: 
- 添加模糊测试 (`cargo-fuzz`)
- 添加 Miri 检查 (未定义行为)
- 添加 miri 下的堆分配检查
**目标文件**: `tests/`, `fuzz/`

### 6.4 技术债务

| 位置 | 问题 | 严重程度 |
|-----|------|---------|
| `phase_sanitizer.rs:358` | QualityGuided 未完全实现 | 中 |
| `fresnel.rs:248-288` | `solve_fresnel_geometry` 使用 f32 可能精度不足 | 低 |
| `motion.rs:475-481` | 时序平滑因子硬编码，未自适应 | 低 |
| `ruvsense/pose_tracker.rs` | 文件过大 (51KB)，应拆分 | 中 |
| 多处 | 错误类型使用 `String` 而非结构化数据 | 低 |

---

## 7. 附录

### 7.1 参考文档

- ADR-017: RuVector Integration
- ADR-029: Project RuvSense
- ADR-030: Exotic Sensing Tiers
- ADR-032a: Midstreamer Integration
- IEEE 802.11bf-2024 WLAN Sensing

### 7.2 相关论文

- FarSense: Pushing the Range Limit (MobiCom 2019)
- Wi-Sleep: Contactless Sleep Staging (UbiComp 2021)
- Widar 3.0: Zero-Effort Cross-Domain Gesture Recognition (MobiSys 2019)
- WiDance (MobiCom 2017)
- WiGest (SenSys 2015)

### 7.3 构建命令

```bash
# 标准构建
cargo build -p wifi-densepose-signal

# 无 BLAS (嵌入式友好)
cargo build -p wifi-densepose-signal --no-default-features

# 运行测试
cargo test -p wifi-densepose-signal

# 运行基准
cargo bench -p wifi-densepose-signal

# 验证测试
cargo test -p wifi-densepose-signal --test validation_test
```

---

*文档结束*
