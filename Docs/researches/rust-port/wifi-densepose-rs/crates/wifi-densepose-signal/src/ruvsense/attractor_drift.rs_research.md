# attractor_drift.rs 深度研究文档

## 场景与职责

`attractor_drift.rs` 实现基于**相空间吸引子分析**的纵向生物力学漂移检测（ADR-030 Tier 4 + ADR-032a Section 6.4）。该模块扩展了 `longitudinal.rs` 中基于 Welford 统计的传统漂移检测，引入非线性动力学分析方法。

### 核心应用场景
1. **早期健康预警**：检测 gait 从极限环向奇异吸引子转变（预示步态不稳定）
2. **呼吸模式监测**：识别呼吸规律性的混沌转变
3. **长期健康追踪**：基于 Takens 嵌入定理重建相空间，分析生物力学时间序列的动力学特性
4. **慢性病管理**：通过吸引子类型变化监测帕金森、COPD 等疾病进展

### 与 longitudinal.rs 的关系
```
longitudinal.rs (基础层)
    ↓ 扩展
attractor_drift.rs (增强层)
    - 相空间嵌入
    - Lyapunov 指数计算
    - 吸引子分类
```

---

## 功能点目的

### 1. 相空间嵌入 (Phase-Space Embedding)
**目的**：将一维时间序列重建到高维相空间
- 基于 Takens 定理：延迟坐标嵌入可恢复原始系统动力学
- 默认 3 维嵌入（足以描述大多数生物物理信号）
- 时间延迟默认为 1 个观测步长

### 2. Lyapunov 指数计算
**目的**：量化系统对初始条件的敏感性
- 正 Lyapunov 指数 → 混沌系统（奇异吸引子）
- 零 Lyapunov 指数 → 周期系统（极限环）
- 负 Lyapunov 指数 → 稳定系统（点吸引子）

### 3. 吸引子分类 (Attractor Classification)
**目的**：自动识别生物物理时间序列的动力学状态
- **点吸引子 (Point Attractor)**：指标收敛到稳定值（如稳定步态）
- **极限环 (Limit Cycle)**：周期性振荡（如规律呼吸）
- **奇异吸引子 (Strange Attractor)**：混沌动力学（如不规则呼吸）
- **过渡态 (Transitioning)**：吸引子类型发生变化

### 4. 状态转换检测
**目的**：识别健康状态的关键转变
- 稳定 → 混沌：可能预示健康恶化
- 周期 → 混沌：呼吸规律性丧失
- 混沌 → 稳定：康复迹象

---

## 具体技术实现

### 关键数据结构

```rust
/// 吸引子漂移配置
pub struct AttractorDriftConfig {
    pub embedding_dim: usize,         // 嵌入维度（默认 3）
    pub time_delay: usize,            // 时间延迟（默认 1）
    pub min_observations: usize,      // 最小观测数（默认 30，约 1 个月每日观测）
    pub lyapunov_threshold: f64,      // 混沌检测阈值（默认 0.01）
    pub max_trajectory_length: usize, // 最大轨迹长度（默认 10000）
}

/// 生物物理吸引子分类
pub enum BiophysicalAttractor {
    Stable { center: f64 },                    // 点吸引子
    Periodic { lyapunov_max: f64 },            // 极限环
    Chaotic { lyapunov_exponent: f64 },        // 奇异吸引子
    Transitioning { from: Box<BiophysicalAttractor>, to: Box<BiophysicalAttractor> },
    Unknown,                                   // 数据不足
}

/// 漂移分析报告
pub struct AttractorDriftReport {
    pub person_id: u64,
    pub metric: DriftMetric,              // 来自 longitudinal.rs
    pub attractor: BiophysicalAttractor,  // 分类结果
    pub regime_changed: bool,             // 是否发生状态转换
    pub observation_count: usize,
    pub timestamp_us: u64,
}

/// 单指标观测缓冲区
struct MetricBuffer {
    metric: DriftMetric,
    values: Vec<f64>,                     // 时间序列值
    max_size: usize,                      // 最大 365（1 年每日观测）
    last_label: String,                   // 上次分类标签
}
```

### 核心算法流程

#### 1. Takens 嵌入重建
```rust
// 从 scalar time series 重建 phase space
let dim = self.config.embedding_dim;
let delay = self.config.time_delay;
let n_points = values.len().saturating_sub((dim - 1) * delay);

let mut analyzer = AttractorAnalyzer::new(dim, self.config.max_trajectory_length);

for i in 0..n_points {
    // 延迟坐标: [x(t), x(t+τ), x(t+2τ), ...]
    let coords: Vec<f64> = (0..dim).map(|d| values[i + d * delay]).collect();
    let point = PhasePoint::new(coords, i as u64);
    analyzer.add_point(point);
}
```

#### 2. 吸引子分析流程
```rust
pub fn analyze(&mut self, metric: DriftMetric, timestamp_us: u64) 
    -> Result<AttractorDriftReport, AttractorDriftError> {
    
    // 1. 检查最小观测数
    if count < self.config.min_observations {
        return Err(AttractorDriftError::InsufficientData { ... });
    }
    
    // 2. 构建相空间轨迹（Takens 嵌入）
    // ... 见上节代码 ...
    
    // 3. 调用 midstreamer-attractor 分析
    let attractor = match analyzer.analyze() {
        Ok(info) => {
            let max_lyap = info.max_lyapunov_exponent().unwrap_or(0.0);
            
            match info.attractor_type {
                AttractorType::PointAttractor => {
                    // 计算最近 10 个值的均值作为中心
                    let center = recent.iter().sum::<f64>() / recent.len() as f64;
                    BiophysicalAttractor::Stable { center }
                }
                AttractorType::LimitCycle => BiophysicalAttractor::Periodic { 
                    lyapunov_max: max_lyap 
                },
                AttractorType::StrangeAttractor => BiophysicalAttractor::Chaotic { 
                    lyapunov_exponent: max_lyap 
                },
                _ => BiophysicalAttractor::Unknown,
            }
        }
        Err(_) => BiophysicalAttractor::Unknown,
    };
    
    // 4. 检测状态转换
    let regime_changed = attractor.label() != self.buffers[buf_idx].last_label;
    
    Ok(AttractorDriftReport { ... })
}
```

#### 3. 缓冲区管理
```rust
fn push(&mut self, value: f64) {
    if self.values.len() >= self.max_size {
        self.values.remove(0);  // FIFO 淘汰
    }
    self.values.push(value);
}
```

---

## 关键代码路径与文件引用

### 文件内关键函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `AttractorDriftAnalyzer::new` | 228-249 | 分析器初始化，创建所有指标的缓冲区 |
| `add_observation` | 251-256 | 添加观测值到对应指标缓冲区 |
| `analyze` | 262-338 | 主分析流程：嵌入→分析→分类→报告 |
| `MetricBuffer::push` | 182-187 | FIFO 缓冲区管理 |
| `observation_count` | 341-346 | 查询指定指标的观测数 |

### 外部依赖

#### midstreamer-attractor crate
```rust
use midstreamer_attractor::{
    AttractorAnalyzer,    // 核心分析器
    AttractorType,        // 吸引子类型枚举
    PhasePoint,           // 相空间点
};
```

#### longitudinal.rs 依赖
```rust
use super::longitudinal::DriftMetric;

// DriftMetric 定义
pub enum DriftMetric {
    GaitSymmetry,       // 步态对称性
    StabilityIndex,     // 稳定性指数
    BreathingRegularity,// 呼吸规律性
    MicroTremor,        // 微震颤幅度
    ActivityLevel,      // 活动水平
}
```

### 默认配置
```rust
impl Default for AttractorDriftConfig {
    fn default() -> Self {
        Self {
            embedding_dim: 3,           // Takens 定理最小维度
            time_delay: 1,              // 连续观测
            min_observations: 30,       // 约 1 个月数据
            lyapunov_threshold: 0.01,   // 混沌检测阈值
            max_trajectory_length: 10000,
        }
    }
}
```

### 吸引子分类映射

| midstreamer-attractor 类型 | BiophysicalAttractor | 健康含义 |
|---------------------------|---------------------|---------|
| `PointAttractor` | `Stable { center }` | 指标稳定，健康基线 |
| `LimitCycle` | `Periodic { lyapunov_max }` | 周期性规律，如正常呼吸 |
| `StrangeAttractor` | `Chaotic { lyapunov_exponent }` | 混沌动力学，可能异常 |
| 其他/错误 | `Unknown` | 数据不足或分析失败 |

---

## 依赖与外部交互

### 模块依赖图
```
attractor_drift.rs
├── midstreamer_attractor (外部 crate)
│   ├── AttractorAnalyzer
│   ├── AttractorType
│   └── PhasePoint
├── longitudinal.rs (同目录)
│   └── DriftMetric (枚举定义)
└── thiserror (错误处理)
```

### 与 longitudinal.rs 的协作
```rust
// longitudinal.rs: 基础统计漂移检测
pub struct DriftReport {
    pub metric: DriftMetric,
    pub z_score: f64,              // Welford 统计
    ...
}

// attractor_drift.rs: 增强动力学分析
pub struct AttractorDriftReport {
    pub metric: DriftMetric,       // 相同指标
    pub attractor: BiophysicalAttractor,  // 新增动力学分类
    pub regime_changed: bool,      // 新增状态转换检测
    ...
}
```

### 使用模式
```rust
// 1. 创建分析器
let mut analyzer = AttractorDriftAnalyzer::new(
    person_id, 
    AttractorDriftConfig::default()
)?;

// 2. 每日添加观测
analyzer.add_observation(DriftMetric::GaitSymmetry, 0.85);

// 3. 定期分析（如每周）
let report = analyzer.analyze(DriftMetric::GaitSymmetry, timestamp)?;

// 4. 检查状态转换
if report.regime_changed && report.attractor.is_concerning() {
    // 触发健康预警
}
```

---

## 风险、边界与改进建议

### 已知风险

1. **嵌入参数敏感性**
   - `embedding_dim = 3` 可能不足以描述复杂动力学
   - `time_delay = 1` 可能不是最优延迟（建议使用互信息或自相关确定）

2. **最小观测数要求**
   - `min_observations = 30` 需要约 1 个月数据才能开始分析
   - 新用户无法立即获得分析结果

3. **外部 crate 依赖**
   - `midstreamer-attractor` 是专有/外部库，版本兼容性风险
   - 分析失败时回退到 `Unknown` 类型，可能丢失重要信息

4. **计算复杂度**
   - Lyapunov 指数计算复杂度为 O(N²) 到 O(N³)
   - 长轨迹（10000 点）可能导致性能问题

### 边界条件

| 边界 | 处理 |
|------|------|
| 嵌入维度 < 2 | 返回 `AttractorDriftError::InvalidEmbeddingDim` |
| 观测数不足 | 返回 `AttractorDriftError::InsufficientData` |
| 未知指标 | 返回 `AttractorDriftError::NoObservations` |
| 分析失败 | 回退到 `BiophysicalAttractor::Unknown` |
| 缓冲区满 | FIFO 淘汰最旧数据 |

### 改进建议

1. **自适应嵌入参数**
   ```rust
   pub struct AdaptiveEmbedding {
       // 使用互信息确定最优延迟
       pub fn optimal_delay(&self, values: &[f64]) -> usize;
       // 使用假最近邻法确定最小维度
       pub fn optimal_dim(&self, values: &[f64], delay: usize) -> usize;
   }
   ```

2. **增量分析**
   - 当前每次分析重建整个轨迹
   - 建议实现增量更新，只处理新数据点

3. **多尺度分析**
   ```rust
   pub struct MultiscaleAttractorAnalysis {
       // 不同时间尺度的吸引子分析
       daily: AttractorAnalyzer,
       weekly: AttractorAnalyzer,
       monthly: AttractorAnalyzer,
   }
   ```

4. **与 longitudinal.rs 深度集成**
   ```rust
   // 结合统计漂移和动力学分类
   pub struct IntegratedDriftReport {
       pub statistical: DriftReport,       // from longitudinal.rs
       pub dynamical: AttractorDriftReport, // from attractor_drift.rs
       pub combined_risk_score: f64,
   }
   ```

5. **预测性分析**
   - 基于吸引子类型变化趋势预测健康风险
   - 使用 RNN 或 Transformer 学习转换模式

6. **可视化支持**
   - 导出相空间轨迹用于 3D 可视化
   - 生成吸引子类型变化时间线

### 性能优化
- 使用并行计算加速多指标分析
- 缓存中间结果（如距离矩阵）
- 考虑使用近似算法计算 Lyapunov 指数
