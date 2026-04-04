# mod.rs 深度研究文档

## 场景与职责

`mod.rs` 是 **RuvSense 多静态感知管道**的模块根文件和架构定义（ADR-029）。作为 bounded context 的入口点，它：

1. **定义六阶段管道架构**：从原始 CSI 帧到姿态跟踪的完整数据流
2. **管理模块依赖关系**：协调 14 个子模块的组织和导出
3. **提供统一配置接口**：`RuvSenseConfig` 和 `RuvSensePipeline`
4. **定义共享领域类型**：`TrackId`、`NUM_KEYPOINTS`、错误类型等

核心应用场景：
- 多 ESP32 节点的 TDMA 网格感知系统
- 20Hz 实时人体姿态估计
- 跨房间/多频段复杂环境感知

## 功能点目的

### 1. 六阶段管道架构

```
Multi-Band Fusion → Phase Alignment → Multistatic Fusion → Coherence Scoring → Coherence Gating → Pose Tracking
```

| 阶段 | 模块 | 功能 | 输出 |
|------|------|------|------|
| 1. 多频段融合 | `multiband` | 聚合信道跳变的 CSI 帧 | `MultiBandCsiFrame` |
| 2. 相位对齐 | `phase_align` | 校正 LO 引起的相位旋转 | 对齐后的 CSI 帧 |
| 3. 多静态融合 | `multistatic` | 融合 N 节点观测 | `FusedSensingFrame` |
| 4. 相干性评分 | `coherence` | 计算子载波 z-score | 相干性分数 |
| 5. 相干门控 | `coherence_gate` | 阈值决策 | `GateDecision` |
| 6. 姿态跟踪 | `pose_tracker` | 17 关键点 Kalman 跟踪 | `PoseTrack` |

### 2. 模块组织策略

```rust
// ADR-030: 异构感知层级（高级功能）
pub mod adversarial;      // 对抗性攻击检测
pub mod cross_room;       // 跨房间感知
pub mod field_model;      // 电磁场模型
pub mod gesture;          // 手势识别
pub mod intention;        // 意图识别
pub mod longitudinal;     // 纵向漂移检测
pub mod tomography;       // 层析成像

// ADR-032a: Midstreamer 增强感知
pub mod temporal_gesture; // 时序手势
pub mod attractor_drift;  // 吸引子漂移

// ADR-029: 核心多静态管道
pub mod coherence;        // 相干性计算
pub mod coherence_gate;   // 门控策略
pub mod multiband;        // 多频段融合
pub mod multistatic;      // 多静态融合
pub mod phase_align;      // 相位对齐
pub mod pose_tracker;     // 姿态跟踪
```

### 3. COCO-17 关键点定义

```rust
pub const NUM_KEYPOINTS: usize = 17;

pub mod keypoint {
    pub const NOSE: usize = 0;
    pub const LEFT_EYE: usize = 1;
    pub const RIGHT_EYE: usize = 2;
    // ... 共 17 个关键点
    pub const TORSO_INDICES: &[usize] = &[LEFT_SHOULDER, RIGHT_SHOULDER, LEFT_HIP, RIGHT_HIP];
}
```

遵循 COCO 数据集标准，支持主流姿态估计模型输出对接。

### 4. 统一错误处理

```rust
#[derive(Debug, thiserror::Error)]
pub enum RuvSenseError {
    #[error("Phase alignment error: {0}")]
    PhaseAlign(#[from] phase_align::PhaseAlignError),
    #[error("Multi-band fusion error: {0}")]
    MultiBand(#[from] multiband::MultiBandError),
    #[error("Multistatic fusion error: {0}")]
    Multistatic(#[from] multistatic::MultistaticError),
    #[error("Coherence error: {0}")]
    Coherence(#[from] coherence::CoherenceError),
    #[error("Pose tracker error: {0}")]
    PoseTracker(#[from] pose_tracker::PoseTrackerError),
}
```

使用 `thiserror` 实现自动错误转换，简化错误传播。

## 具体技术实现

### 关键数据结构

```rust
/// 管道配置
#[derive(Debug, Clone)]
pub struct RuvSenseConfig {
    pub max_nodes: usize,           // 最大节点数（默认 4）
    pub target_hz: f64,             // 目标输出率（默认 20Hz）
    pub num_channels: usize,        // 跳频信道数（默认 3）
    pub coherence_accept: f32,      // 相干接受阈值（默认 0.85）
    pub coherence_drift: f32,       // 相干漂移阈值（默认 0.5）
    pub max_stale_frames: u64,      // 最大陈旧帧数（默认 200 = 10s）
    pub embedding_dim: usize,       // AETHER 嵌入维度（默认 128）
}

/// 管道协调器
pub struct RuvSensePipeline {
    config: RuvSenseConfig,
    phase_aligner: PhaseAligner,
    coherence_state: CoherenceState,
    gate_policy: GatePolicy,
    frame_counter: u64,
}

/// 轨迹标识符
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct TrackId(pub u64);
```

### 管道初始化流程

```rust
impl RuvSensePipeline {
    pub fn with_config(config: RuvSenseConfig) -> Self {
        let n_sub = 56; // 标准子载波数
        Self {
            phase_aligner: PhaseAligner::new(config.num_channels),
            coherence_state: CoherenceState::new(n_sub, config.coherence_accept),
            gate_policy: GatePolicy::new(
                config.coherence_accept,
                config.coherence_drift,
                config.max_stale_frames,
            ),
            config,
            frame_counter: 0,
        }
    }
}
```

### RuVector 集成点

| RuVector 组件 | 用途 | 集成模块 |
|--------------|------|----------|
| `ruvector-solver` | 相位对齐、相干性分解 | `phase_align`, `coherence` |
| `ruvector-attn-mincut` | 跨节点频谱图融合 | `multistatic` |
| `ruvector-mincut` | 人员分离和轨迹分配 | `pose_tracker` |
| `ruvector-attention` | 跨信道特征加权 | `multiband` (未来) |

## 关键代码路径与文件引用

### 模块导出层次

```
mod.rs (根模块)
├── Re-exports (便捷访问)
│   ├── CoherenceState ← coherence.rs
│   ├── GateDecision, GatePolicy ← coherence_gate.rs
│   ├── MultiBandCsiFrame ← multiband.rs
│   ├── FusedSensingFrame ← multistatic.rs
│   ├── PhaseAligner, PhaseAlignError ← phase_align.rs
│   └── PoseTrack, KeypointState, ... ← pose_tracker.rs
│
├── 子模块声明
│   ├── ADR-030 高级功能 (7 modules)
│   ├── ADR-032a Midstreamer (2 modules)
│   └── ADR-029 核心管道 (6 modules)
│
└── 共享定义
    ├── NUM_KEYPOINTS = 17
    ├── TrackId
    ├── RuvSenseError
    ├── RuvSenseConfig
    └── RuvSensePipeline
```

### 关键文件引用

| 文件路径 | 角色 | 关键导出 |
|----------|------|----------|
| `coherence.rs` | 相干性计算 | `CoherenceState` |
| `coherence_gate.rs` | 门控策略 | `GateDecision`, `GatePolicy` |
| `multiband.rs` | 多频段融合 | `MultiBandCsiFrame` |
| `multistatic.rs` | 多静态融合 | `FusedSensingFrame` |
| `phase_align.rs` | 相位对齐 | `PhaseAligner` |
| `pose_tracker.rs` | 姿态跟踪 | `PoseTrack`, `KeypointState` |

### 配置默认值

```rust
impl Default for RuvSenseConfig {
    fn default() -> Self {
        Self {
            max_nodes: 4,              // 支持最多 4 节点网格
            target_hz: 20.0,           // 20Hz 输出，50ms TDMA 周期
            num_channels: 3,           // 信道 1/6/11 跳频
            coherence_accept: 0.85,    // 85% 相干度接受
            coherence_drift: 0.5,      // 50% 相干度漂移阈值
            max_stale_frames: 200,     // 10秒 @ 20Hz
            embedding_dim: 128,        // AETHER 标准嵌入维度
        }
    }
}
```

## 依赖与外部交互

### 内部依赖图

```
RuvSensePipeline
├── PhaseAligner (phase_align.rs)
├── CoherenceState (coherence.rs)
└── GatePolicy (coherence_gate.rs)

子模块依赖关系：
multistatic.rs → multiband.rs (MultiBandCsiFrame)
pose_tracker.rs → mod.rs (TrackId, NUM_KEYPOINTS)
longitudinal.rs → field_model.rs (WelfordStats)
```

### 外部协议

1. **IEEE 802.11bf-2024**：WLAN 感知标准兼容
2. **COCO-17**：关键点格式标准
3. **ADR-029/030/032a**：架构决策记录

### 与硬件抽象层交互

```
硬件抽象层 (hardware_norm.rs)
    ↓ CanonicalCsiFrame
multiband.rs → multistatic.rs → ... → pose_tracker.rs
    ↓ PoseTrack
应用层 (展示/分析)
```

## 风险、边界与改进建议

### 当前风险

1. **模块耦合**
   - `mod.rs` 集中导出所有子模块类型，变更影响面广
   - 建议：考虑按功能子集分层导出

2. **配置膨胀**
   - `RuvSenseConfig` 包含所有阶段参数，可能过度集中
   - 建议：各阶段独立配置，组合成管道配置

3. **管道状态机缺失**
   - 当前 `RuvSensePipeline` 仅维护计数器，缺乏完整状态管理
   - 建议：显式定义管道状态（Init → Calibrating → Running → Error）

4. **错误处理粒度**
   - `RuvSenseError` 仅按模块分类，缺乏具体错误码
   - 建议：添加错误码枚举，支持程序化错误处理

### 边界条件

| 边界 | 行为 |
|------|------|
| max_nodes = 0 | 未验证，可能导致运行时错误 |
| target_hz <= 0 | 未验证，可能导致除零 |
| num_channels = 1 | 单信道模式，相位对齐无操作 |
| coherence_accept < coherence_drift | 配置无效，门控行为未定义 |

### 改进建议

1. **配置验证**
   ```rust
   impl RuvSenseConfig {
       pub fn validate(&self) -> Result<(), ConfigError> {
           if self.max_nodes == 0 { return Err(ConfigError::ZeroNodes); }
           if self.coherence_accept < self.coherence_drift {
               return Err(ConfigError::InvalidThresholds);
           }
           Ok(())
       }
   }
   ```

2. **管道状态机**
   ```rust
   pub enum PipelineState {
       Initializing,
       Calibrating { progress: f32 },
       Running,
       Degraded { reason: DegradationReason },
       Error { error: RuvSenseError },
   }
   ```

3. **模块化配置**
   ```rust
   pub struct RuvSenseConfig {
       pub multiband: MultiBandConfig,
       pub multistatic: MultistaticConfig,
       pub coherence: CoherenceConfig,
       pub tracker: TrackerConfig,
   }
   ```

4. **异步管道支持**
   ```rust
   pub async fn process_frame(&mut self, frame: CsiFrame) -> Result<PoseTrack, _> {
       // 支持异步 I/O 和并行处理
   }
   ```

5. **指标和可观测性**
   ```rust
   pub struct PipelineMetrics {
       pub frames_processed: Counter,
       pub coherence_histogram: Histogram,
       pub gate_decisions: CounterVec<["decision"]>,
   }
   ```

### 测试覆盖

模块包含 11 个单元测试，覆盖：
- 默认配置值验证
- 管道创建和 tick 递增
- TrackId 显示和相等性
- 关键点常量验证
- 自定义配置管道
- 错误显示格式
- 相干性状态访问

**测试缺口**：
- 缺乏完整六阶段集成测试
- 缺乏配置验证测试
- 缺乏错误恢复测试
