# RuvSense Module Research Document

## Executive Summary

This document provides a comprehensive technical analysis of the `ruvsense` module located at `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/`. RuvSense implements a **Sensing-First RF Mode for Multistatic WiFi DensePose** (ADR-029), providing a complete pipeline for WiFi-based human pose estimation through Channel State Information (CSI) processing.

---

## 1. 场景与职责

### 1.1 应用场景

RuvSense 设计用于以下核心场景：

| 场景 | 描述 | 技术需求 |
|------|------|----------|
| **多节点WiFi感知** | 通过多个ESP32节点组成TDMA网格，实现20Hz输出的全身姿态追踪 | 多频带融合、相位对齐、多静态融合 |
| **跨房间身份连续性** | 人员在房间间移动时保持身份追踪，无需光学传感器 | 电磁指纹、嵌入向量匹配 |
| **长期生物力学监测** | 数周/数月的步态对称性、稳定性等指标追踪 | Welford在线统计、漂移检测 |
| **手势识别** | 隔墙/黑暗环境下的手势交互 | DTW模板匹配、时序比较 |
| **对抗性信号检测** | 检测伪造或注入的WiFi信号 | 多链路一致性检查、场模型约束 |
| **RF层析成像** | 低分辨率3D占用体积重建 | L1正则化最小二乘反演 |

### 1.2 核心职责

```
┌─────────────────────────────────────────────────────────────────┐
│                        RuvSense Pipeline                         │
├─────────────────────────────────────────────────────────────────┤
│  输入: 多节点CSI帧 (ESP32-S3, Intel 5300, Atheros等)            │
│                                                                  │
│  1. Multi-Band Fusion ──→ 聚合信道跳频CSI为宽带虚拟快照          │
│  2. Phase Alignment ────→ 校正本振引起的信道间相位旋转           │
│  3. Multistatic Fusion ─→ 融合N节点观测为统一感知帧              │
│  4. Coherence Scoring ──→ 计算子载波级z-score一致性              │
│  5. Coherence Gating ───→ 阈值门控决策 (Accept/Predict/Reject)   │
│  6. Pose Tracking ──────→ 17关键点Kalman追踪器                   │
│                                                                  │
│  输出: 人体姿态估计 (COCO-17格式, 20Hz)                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心模块功能矩阵

| 模块文件 | ADR引用 | 功能目的 | 关键输出 |
|----------|---------|----------|----------|
| `multiband.rs` | ADR-029 Sec 2.3 | 多频带CSI帧融合 | `MultiBandCsiFrame` |
| `phase_align.rs` | ADR-029 Sec 2.3 | 跨信道相位对齐 | 相位校正后的CSI帧 |
| `multistatic.rs` | ADR-029 Sec 2.4 | 多静态视角融合 | `FusedSensingFrame` |
| `coherence.rs` | ADR-029 Sec 2.5 | 一致性度量计算 | `CoherenceState` |
| `coherence_gate.rs` | ADR-029 Sec 2.6 | 门控策略决策 | `GateDecision` |
| `pose_tracker.rs` | ADR-029 Sec 2.7 | 17关键点姿态追踪 | `PoseTrack`, `KeypointState` |
| `gesture.rs` | ADR-030 Tier 6 | 手势分类识别 | `GestureResult` |
| `temporal_gesture.rs` | ADR-032a Sec 6.4 | 增强时序手势分类 | `TemporalGestureClassifier` |
| `field_model.rs` | ADR-030 | 持久电磁场模型 | `FieldModel`, `FieldNormalMode` |
| `tomography.rs` | ADR-030 Tier 2 | 粗粒度RF层析成像 | `OccupancyVolume` |
| `intention.rs` | ADR-030 Tier 3 | 预运动意图检测 | `LeadSignal` |
| `longitudinal.rs` | ADR-030 Tier 4 | 纵向生物力学漂移检测 | `DriftReport` |
| `attractor_drift.rs` | ADR-032a Sec 6.4 | 吸引子漂移分析 | `AttractorDriftReport` |
| `cross_room.rs` | ADR-030 Tier 5 | 跨房间身份连续性 | `CrossRoomTracker` |
| `adversarial.rs` | ADR-030 Tier 7 | 对抗性信号检测 | `AdversarialResult` |

### 2.2 扩展感知层级 (ADR-030)

```
Tier 1: Core Multistatic Sensing (multiband, phase_align, multistatic)
Tier 2: Coarse RF Tomography (tomography)
Tier 3: Intention Lead Signals (intention)
Tier 4: Longitudinal Biomechanics Drift (longitudinal, attractor_drift)
Tier 5: Cross-Room Identity Continuity (cross_room)
Tier 6: Invisible Interaction Layer (gesture, temporal_gesture)
Tier 7: Adversarial Detection (adversarial)
```

---

## 3. 具体技术实现

### 3.1 数据流与关键流程

#### 3.1.1 主感知流水线 (`mod.rs`)

```rust
// 核心数据结构
pub struct RuvSensePipeline {
    config: RuvSenseConfig,           // 最大4节点, 20Hz, 3信道
    phase_aligner: PhaseAligner,      // 相位对齐器
    coherence_state: CoherenceState,  // 一致性状态
    gate_policy: GatePolicy,          // 门控策略
    frame_counter: u64,
}

// 配置默认值
pub struct RuvSenseConfig {
    pub max_nodes: usize = 4,
    pub target_hz: f64 = 20.0,
    pub num_channels: usize = 3,      // 信道1/6/11跳频
    pub coherence_accept: f32 = 0.85,
    pub coherence_drift: f32 = 0.5,
    pub max_stale_frames: u64 = 200,  // 10秒@20Hz
    pub embedding_dim: usize = 128,
}
```

#### 3.1.2 多频带融合流程 (`multiband.rs`)

```rust
// 输入: 每个节点的多信道CSI帧
pub struct MultiBandCsiFrame {
    pub node_id: u8,
    pub timestamp_us: u64,
    pub channel_frames: Vec<CanonicalCsiFrame>,  // 每信道56子载波
    pub frequencies_mhz: Vec<u32>,               // 中心频率(如2412, 2437, 2462)
    pub coherence: f32,                          // 跨信道一致性[0,1]
}

// 核心算法: 皮尔逊相关系数计算跨信道一致性
fn compute_cross_channel_coherence(frames: &[CanonicalCsiFrame]) -> f32 {
    // 计算所有信道对的平均皮尔逊相关系数
    // 结果映射到[0,1]: (mean_corr + 1.0) / 2.0
}
```

**关键实现细节:**
- 使用 `MultiBandBuilder` 模式构建融合帧
- 自动按频率排序信道帧
- 验证子载波数量一致性 (56子载波标准)

#### 3.1.3 相位对齐算法 (`phase_align.rs`)

```rust
// Neumann-style迭代相位偏移估计
pub struct PhaseAligner {
    num_channels: usize,
    config: PhaseAlignConfig {
        max_iterations: 20,
        tolerance: 1e-4,           // 弧度
        static_fraction: 0.3,      // 30%子载波视为静态
        min_static_subcarriers: 5,
    },
    last_offsets: Vec<f32>,        // 每信道估计的相位偏移
}

// 算法步骤:
// 1. 识别静态子载波 (振幅方差最低)
// 2. 计算静态子载波上的平均相位
// 3. 迭代精化偏移估计 (Neumann-style)
// 4. 应用相位校正: phi_corrected = phi_observed - delta_c
```

#### 3.1.4 多静态融合 (`multistatic.rs`)

```rust
pub struct FusedSensingFrame {
    pub timestamp_us: u64,
    pub fused_amplitude: Vec<f32>,     // 注意力加权平均
    pub fused_phase: Vec<f32>,
    pub node_frames: Vec<MultiBandCsiFrame>,
    pub node_positions: Vec<[f32; 3]>, // 3D几何位置
    pub active_nodes: usize,
    pub cross_node_coherence: f32,     // 跨节点一致性
}

// 注意力加权融合算法:
// 1. 计算共识参考 (平均振幅)
// 2. 计算每节点与共识的余弦相似度
// 3. Softmax转换为注意力权重
// 4. 加权融合振幅和相位 (相位使用sin/cos加权)
```

#### 3.1.5 一致性评分与门控 (`coherence.rs`, `coherence_gate.rs`)

```rust
// 一致性状态管理
pub struct CoherenceState {
    reference: Vec<f32>,        // EMA参考模板
    variance: Vec<f32>,         // 每子载波方差
    decay: f32 = 0.95,          // EMA衰减率
    current_score: f32,
    stale_count: u64,           // 连续低一致性帧数
    drift_profile: DriftProfile, // Stable/Linear/StepChange
}

// 一致性评分公式:
// score = sum(w_i * exp(-0.5 * z_i^2)) / sum(w_i)
// where z_i = |current_i - reference_i| / sqrt(variance_i)
//       w_i = 1 / (variance_i + epsilon)

// 门控决策枚举
pub enum GateDecision {
    Accept { noise_multiplier: f32 },  // coherence >= 0.85
    PredictOnly,                       // 0.5 <= coherence < 0.85
    Reject,                            // coherence < 0.5
    Recalibrate { stale_frames: u64 }, // stale_count >= 200
}
```

#### 3.1.6 姿态追踪器 (`pose_tracker.rs`)

```rust
// 17关键点Kalman状态 (COCO格式)
pub struct KeypointState {
    pub state: [f32; 6],        // [x, y, z, vx, vy, vz]
    pub covariance: [f32; 21],  // 6x6上三角矩阵 (行优先)
    pub confidence: f32,
}

// 追踪器配置
pub struct TrackerConfig {
    pub process_noise: f32 = 0.3,        // m/s^2
    pub measurement_noise: f32 = 0.08,   // m (目标<8cm RMS)
    pub mahalanobis_gate: f32 = 9.0,     // chi-squared(3) @ 3-sigma
    pub birth_hits: u64 = 2,             // 确认追踪所需连续更新
    pub loss_misses: u64 = 5,            // 标记为丢失前的缺失帧
    pub reid_window: u64 = 100,          // 5秒@20Hz
    pub embedding_decay: f32 = 0.95,
    pub embedding_dim: usize = 128,
    pub position_weight: f32 = 0.6,      // 分配代价中位置权重
    pub embedding_weight: f32 = 0.4,     // 嵌入向量权重
}

// 生命周期状态机
pub enum TrackLifecycleState {
    Tentative,   // 待确认 (< birth_hits)
    Active,      // 活跃追踪
    Lost,        // 丢失 (< reid_window)
    Terminated,  // 终止
}
```

**骨骼约束 (Jakobsen松弛法):**
```rust
const BONE_LENGTHS: &[(usize, usize, f32)] = &[
    (5, 7, 0.15),   // L shoulder -> L elbow
    (7, 9, 0.14),   // L elbow -> L wrist
    // ... 12条骨骼边
];

pub struct SkeletonConstraints;
impl SkeletonConstraints {
    const TOLERANCE: f32 = 0.30;  // 30%偏差容限
    const ITERATIONS: usize = 3;
    
    pub fn enforce_constraints(keypoints: &mut [[f32; 3]; 17]) {
        // 迭代投影骨骼长度到期望值
    }
}
```

### 3.2 关键数据结构

#### 3.2.1 硬件抽象层 (`hardware_norm.rs`)

```rust
pub enum HardwareType {
    Esp32S3,     // 64子载波, 1x1 SISO
    Intel5300,   // 30子载波, 3x3 MIMO
    Atheros,     // 56子载波, 3x3 MIMO
    Generic,     // 56子载波, 1x1
}

pub struct CanonicalCsiFrame {
    pub amplitude: Vec<f32>,    // Z-score归一化
    pub phase: Vec<f32>,        // 解缠绕+去趋势
    pub hardware_type: HardwareType,
}

// Catmull-Rom三次插值重采样到56子载波标准
fn resample_cubic(src: &[f64], dst_len: usize) -> Vec<f64>
```

#### 3.2.2 场模型 (`field_model.rs`)

```rust
pub struct FieldModel {
    config: FieldModelConfig {
        n_links: usize = 6,
        n_subcarriers: usize = 56,
        n_modes: usize = 3,              // 保留前K个环境模式
        min_calibration_frames: 12_000,  // 10分钟@20Hz
        baseline_expiry_s: f64 = 86_400.0, // 24小时
    },
    link_stats: Vec<LinkBaselineStats>,  // 每链路Welford统计
    modes: Option<FieldNormalMode>,
}

pub struct FieldNormalMode {
    pub baseline: Vec<Vec<f64>>,           // [n_links][n_subcarriers]
    pub environmental_modes: Vec<Vec<f64>>, // [n_modes][n_subcarriers]
    pub mode_energies: Vec<f64>,           // 特征值
    pub variance_explained: f64,
    pub baseline_eigenvalue_count: usize,  // Marcenko-Pastur阈值以上
}

// 身体扰动提取
pub struct BodyPerturbation {
    pub residuals: Vec<Vec<f64>>,      // 投影后的残差
    pub energies: Vec<f64>,            // 每链路扰动能量
    pub total_energy: f64,
    pub environmental_projections: Vec<f64>,
}
```

**SVD/特征值分解 (可选BLAS):**
```rust
#[cfg(feature = "eigenvalue")]
pub fn estimate_occupancy(&self, recent_frames: &[Vec<f64>]) -> Result<usize, FieldModelError> {
    // 使用Marcenko-Pastur阈值估计人数
    // 需要ndarray-linalg (BLAS依赖)
}

// 无BLAS时的对角近似回退
diagonal_fallback(link_stats, n_sc, n_modes)
```

### 3.3 协议与算法

#### 3.3.1 手势识别协议

**DTW (动态时间规整) 模板匹配:**
```rust
// gesture.rs
pub struct GestureClassifier {
    config: GestureConfig {
        feature_dim: usize = 8,
        min_sequence_len: usize = 10,
        max_distance: f64 = 50.0,
        band_width: usize = 5,  // Sakoe-Chiba约束
    },
    templates: Vec<GestureTemplate>,
}

// DTW距离计算 (Sakoe-Chiba带约束)
fn dtw_distance(seq_a: &[Vec<f64>], seq_b: &[Vec<f64>], band_width: usize) -> f64
```

**增强时序分类器 (midstreamer集成):**
```rust
// temporal_gesture.rs
pub struct TemporalGestureClassifier {
    config: TemporalGestureConfig {
        algorithm: GestureAlgorithm,  // DTW/LCS/EditDistance
        enable_cache: bool,
        cache_capacity: usize = 256,
    },
    comparator: TemporalComparator<i64>,  // midstreamer-temporal-compare
}
```

#### 3.3.2 意图检测算法

```rust
// intention.rs
pub struct IntentionDetector {
    config: IntentionConfig {
        embedding_dim: usize = 128,
        window_size: usize = 40,        // 2秒@20Hz
        acceleration_threshold: f64 = 0.5,
        max_pre_movement_velocity: f64 = 2.0,
        min_sustained_frames: usize = 4,
        max_lead_time_s: f64 = 0.5,     // 最大提前500ms
    },
    history: VecDeque<TrajectoryPoint>,
}

// 预运动检测逻辑:
// 高加速度 + 低速度 = 身体正在加载/转移但尚未移动
// ( anticipatory postural adjustments, APA )
```

#### 3.3.3 吸引子漂移分析

```rust
// attractor_drift.rs (midstreamer-attractor集成)
pub struct AttractorDriftAnalyzer {
    config: AttractorDriftConfig {
        embedding_dim: usize = 3,       // Takens嵌入维度
        time_delay: usize = 1,
        min_observations: usize = 30,   // 约1个月每日观测
        lyapunov_threshold: f64 = 0.01,
    },
}

pub enum BiophysicalAttractor {
    Stable { center: f64 },             // 点吸引子
    Periodic { lyapunov_max: f64 },    // 极限环
    Chaotic { lyapunov_exponent: f64 }, // 奇异吸引子
    Transitioning { from, to },         //  regime变化
    Unknown,
}
```

### 3.4 外部crate集成

| Crate | 用途 | 集成模块 |
|-------|------|----------|
| `ruvector-solver` | 相位对齐、一致性分解 | `phase_align`, `coherence` |
| `ruvector-attn-mincut` | 跨节点频谱图注意力门控 | `multistatic` |
| `ruvector-mincut` | 人员分离、追踪分配 | `pose_tracker` |
| `ruvector-attention` | 跨信道特征加权 | `multiband` (future) |
| `midstreamer-temporal-compare` | 优化时序比较算法 | `temporal_gesture` |
| `midstreamer-attractor` | 相空间吸引子分析 | `attractor_drift` |
| `ndarray` / `ndarray-linalg` | 数值计算、SVD/特征值 | `field_model` |

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
ruvsense/
├── mod.rs (核心流水线，聚合所有子模块)
│   ├── re-exports: CoherenceState, GateDecision, MultiBandCsiFrame, etc.
│   └── RuvSensePipeline orchestration
│
├── Core Pipeline (ADR-029)
│   ├── multiband.rs ─────┐
│   ├── phase_align.rs ───┤
│   ├── multistatic.rs ───┤──→ FusedSensingFrame
│   ├── coherence.rs ─────┤
│   ├── coherence_gate.rs─┤
│   └── pose_tracker.rs ──┘
│
├── Exotic Tiers (ADR-030)
│   ├── field_model.rs (Tier 1 foundation)
│   ├── tomography.rs (Tier 2)
│   ├── intention.rs (Tier 3)
│   ├── longitudinal.rs (Tier 4 base)
│   ├── attractor_drift.rs (Tier 4 enhanced)
│   ├── cross_room.rs (Tier 5)
│   ├── gesture.rs (Tier 6 base)
│   ├── temporal_gesture.rs (Tier 6 enhanced)
│   └── adversarial.rs (Tier 7)
│
└── Dependencies
    └── hardware_norm.rs (CanonicalCsiFrame输入)
```

### 4.2 关键类型定义位置

| 类型 | 定义文件 | 行号 |
|------|----------|------|
| `RuvSensePipeline` | `mod.rs` | 183-189 |
| `MultiBandCsiFrame` | `multiband.rs` | 44-55 |
| `PhaseAligner` | `phase_align.rs` | 69-77 |
| `FusedSensingFrame` | `multistatic.rs` | 52-70 |
| `CoherenceState` | `coherence.rs` | 57-74 |
| `GateDecision` | `coherence_gate.rs` | 17-40 |
| `PoseTrack` | `pose_tracker.rs` | 255-274 |
| `KeypointState` | `pose_tracker.rs` | 62-75 |
| `FieldModel` | `field_model.rs` | 319-333 |
| `GestureClassifier` | `gesture.rs` | 150-153 |
| `CrossRoomTracker` | `cross_room.rs` | 170-180 |
| `AdversarialDetector` | `adversarial.rs` | 147-157 |

### 4.3 测试覆盖

每个模块包含全面的单元测试，关键测试场景:

```rust
// multiband.rs tests (lines 275-441)
- build_single_channel, build_three_channels_sorted_by_freq
- coherence_identical_channels, coherence_orthogonal_channels
- subcarrier_mismatch_error, duplicate_frequency_error

// phase_align.rs tests (lines 306-457)
- single_channel_no_change, known_offset_corrected
- three_channel_alignment, phase_correction_preserves_amplitude

// pose_tracker.rs tests (lines 1012-1523)
- keypoint_predict_moves_position, keypoint_update_reduces_uncertainty
- track_birth_gate, track_loss_gate
- skeleton_constraints tests (valid_skeleton, stretched_bone_corrected)
- compressed_pose_history tests
- temporal_keypoint_attention tests

// field_model.rs tests (lines 842-1346)
- welford_basic, welford_merge
- calibration_flow, perturbation_extraction
- svd_finalize_produces_orthonormal_modes
- estimate_occupancy_noise_only
```

---

## 5. 依赖与外部交互

### 5.1 上游调用方

```rust
// wifi-densepose-signal/src/lib.rs
pub mod ruvsense;
pub use ruvsense::{/* re-exports */};

// 调用关系:
// lib.rs → ruvsense/mod.rs → 各子模块
```

### 5.2 下游被调用方

RuvSense模块通过以下方式被外部使用:

1. **Pipeline API**: `RuvSensePipeline` 作为主入口
2. **独立模块**: 各子模块可直接使用 (如 `GestureClassifier`)
3. **类型导出**: `mod.rs` 中re-export的核心类型

### 5.3 Cargo.toml依赖

```toml
[dependencies]
# 核心工具
thiserror.workspace = true
serde = { workspace = true }
chrono = { version = "0.4", features = ["serde"] }

# 信号处理
ndarray = { workspace = true }
ndarray-linalg = { workspace = true, optional = true }  # eigenvalue feature
rustfft.workspace = true
num-complex.workspace = true
num-traits.workspace = true

# RuVector生态
ruvector-mincut = { workspace = true }
ruvector-attn-mincut = { workspace = true }
ruvector-attention = { workspace = true }
ruvector-solver = { workspace = true }

# Midstreamer集成
midstreamer-temporal-compare = { workspace = true }
midstreamer-attractor = { workspace = true }

# 内部依赖
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }

[features]
default = ["eigenvalue"]
eigenvalue = ["ndarray-linalg"]  # 启用特征值分解
```

### 5.4 硬件支持矩阵

| 硬件 | 子载波数 | MIMO流 | 检测方式 |
|------|----------|--------|----------|
| ESP32-S3 | 64 | 1 | 子载波数匹配 |
| Intel 5300 | 30 | 3 | 子载波数匹配 |
| Atheros | 56 | 3 | 子载波数匹配 |
| 其他 | 56 | 1 | 默认回退 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体描述 | 影响等级 | 缓解措施 |
|----------|----------|----------|----------|
| **数值稳定性** | Welford算法在极端值下可能溢出 | 中 | 使用f64累加，定期重置 |
| **BLAS依赖** | eigenvalue特性需要BLAS，交叉编译复杂 | 中 | 提供对角近似回退 |
| **实时性** | DTW算法O(n*m)复杂度，长序列可能延迟 | 中 | Sakoe-Chiba带约束，缓存 |
| **相位缠绕** | 大相位跳变可能导致解缠绕错误 | 低 | 使用静态子载波参考 |
| **多径干扰** | 复杂环境下的多径可能降低一致性 | 高 | 多静态融合、注意力加权 |

### 6.2 边界条件

```rust
// 硬性约束
const MAX_NODES: usize = 4;           // TDMA网格最大节点数
const MAX_MODES: usize = 5;           // 场模型最大环境模式
const MAX_ROOMS: usize = 100;         // 跨房间追踪最大房间数
const NUM_KEYPOINTS: usize = 17;      // COCO格式固定
const CANONICAL_SUBCARRIERS: usize = 56; // 标准子载波数

// 软性约束
const MIN_CALIBRATION_FRAMES: usize = 12_000; // 10分钟@20Hz
const MIN_OBSERVATION_DAYS: u32 = 7;  // 漂移检测最小天数
const MAX_STALE_FRAMES: u64 = 200;    // 重新校准触发
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD加速**: 当前向量和矩阵运算使用纯Rust实现，可考虑:
   - 使用 `packed_simd` 或 `std::simd` 加速内积计算
   - 在 `pearson_correlation_f32`, `coherence_score` 等热点函数中应用

2. **缓存策略**: 
   - `TemporalGestureClassifier` 已实现结果缓存
   - 建议为 `PhaseAligner` 添加静态子载波索引缓存

3. **内存池**: 
   - 高频分配的 `Vec<f32>` 可使用 `bumpalo` 或对象池

#### 6.3.2 功能扩展

1. **自适应阈值**: 
   ```rust
   // coherence_gate.rs 已有雏形
   pub fn adaptive_noise_multiplier(coherence, accept, reject, max_inflation) -> f32
   // 建议扩展为完整自适应策略
   ```

2. **在线学习**:
   - 当前手势模板需预注册
   - 建议添加增量学习机制，从用户交互中学习新模板

3. **分布式追踪**:
   - `CrossRoomTracker` 当前为单节点实现
   - 建议添加网络同步协议支持多设备协作

#### 6.3.3 代码质量

1. **错误处理细化**:
   - 部分模块使用 `String` 承载错误信息
   - 建议统一使用结构化错误类型 (已部分实现)

2. **文档完善**:
   - 复杂算法 (如ISTA求解器) 可添加更多数学注释
   - 建议添加架构图和时序图

3. **测试覆盖**:
   - 当前单元测试覆盖率良好
   - 建议添加集成测试和性能基准测试 (`benches/signal_bench.rs` 已存在)

#### 6.3.4 安全加固

1. **对抗性鲁棒性**:
   - `AdversarialDetector` 已实现基础检查
   - 建议添加机器学习模型检测异常模式

2. **输入验证**:
   - 所有公共API已验证输入维度
   - 建议添加NaN/Inf检测和清理

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| CSI | Channel State Information, 信道状态信息 |
| TDMA | Time Division Multiple Access, 时分多址 |
| LO | Local Oscillator, 本振 |
| EMA | Exponential Moving Average, 指数移动平均 |
| DTW | Dynamic Time Warping, 动态时间规整 |
| SVD | Singular Value Decomposition, 奇异值分解 |
| APA | Anticipatory Postural Adjustment, 预期姿势调整 |
| HNSW | Hierarchical Navigable Small World, 分层可导航小世界图 |

### 7.2 参考文档

- ADR-029: Project RuvSense
- ADR-030: RuvSense Persistent Field Model
- ADR-032a: Midstreamer Integration
- IEEE 802.11bf-2024 WLAN Sensing
- Welford (1962): "Note on a Method for Calculating Corrected Sums of Squares"
- Takens (1981): "Detecting strange attractors in turbulence"

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/*
*代码版本: 基于当前工作目录状态*
