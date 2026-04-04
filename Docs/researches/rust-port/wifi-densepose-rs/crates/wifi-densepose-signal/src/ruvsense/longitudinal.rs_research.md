# longitudinal.rs 深度研究文档

## 场景与职责

`longitudinal.rs` 实现 RuvSense 系统的**纵向生物力学漂移检测**功能（ADR-030 Tier 4）。该模块负责：

1. **长期健康监测**：追踪个人在数天/数周内的生物物理基线变化
2. **漂移检测**：检测步态对称性、稳定性、呼吸规律性、微震颤和活动水平的显著变化
3. **可追溯报告**：生成与 AETHER 嵌入轨迹关联的可追溯证据报告

核心应用场景：
- 老年人跌倒风险评估的长期趋势分析
- 慢性病患者的日常活动水平监测
- 康复训练效果评估
- 早期健康风险预警

## 功能点目的

### 1. 漂移指标类型 (`DriftMetric`)

定义五种关键生物物理指标：

| 指标 | 含义 | 临床意义 |
|------|------|----------|
| `GaitSymmetry` | 步态对称比率 | 0.0=完全对称，越高越不对称 |
| `StabilityIndex` | 稳定性指数 | 越低表示越不稳定 |
| `BreathingRegularity` | 呼吸规律性 | 呼吸间隔变异系数 |
| `MicroTremor` | 微震颤幅度 | 高频姿态抖动（毫米） |
| `ActivityLevel` | 日活动水平 | 归一化 0-1 |

### 2. 个人基线管理 (`PersonalBaseline`)

使用 **Welford 在线统计算法** 维护每个人的历史统计基线：
- 无需存储所有历史数据，内存占用恒定
- 支持增量更新，适合嵌入式场景
- 数值稳定性优于朴素方差计算

### 3. 漂移报告分级 (`MonitoringLevel`)

三级监测体系：
- **Level 1 (Physiological)**：原始生理指标值
- **Level 2 (Drift)**：个人基线偏差（>2σ 持续3天）
- **Level 3 (RiskCorrelation)**：模式匹配风险关联（>2σ 持续7天）

### 4. 嵌入历史存储 (`EmbeddingHistory`)

简化版 HNSW 索引存储，用于：
- 存储每日 AETHER 嵌入质心
- 支持最近邻搜索（当前为暴力余弦相似度）
- FIFO 淘汰策略，内存可控

## 具体技术实现

### 关键数据结构

```rust
/// 个人基线（核心结构）
pub struct PersonalBaseline {
    pub person_id: u64,
    pub gait_symmetry: WelfordStats,      // 各指标独立统计
    pub stability_index: WelfordStats,
    pub breathing_regularity: WelfordStats,
    pub micro_tremor: WelfordStats,
    pub activity_level: WelfordStats,
    pub embedding_centroid: Vec<f32>,     // EMA 更新，decay=0.95
    pub observation_days: u32,
    pub updated_at_us: u64,
    drift_counters: [u32; 5],             // 各指标连续漂移天数计数器
}

/// 漂移报告（输出结构）
pub struct DriftReport {
    pub person_id: u64,
    pub metric: DriftMetric,
    pub direction: DriftDirection,        // Increasing/Decreasing
    pub z_score: f64,                     // 相对个人基线的 Z 分数
    pub current_value: f64,
    pub baseline_mean: f64,
    pub baseline_std: f64,
    pub sustained_days: u32,              // 连续漂移天数
    pub level: MonitoringLevel,
    pub timestamp_us: u64,
}
```

### 核心算法流程

#### 1. Welford 在线统计更新

```rust
pub fn update(&mut self, value: f64) {
    self.count += 1;
    let delta = value - self.mean;
    self.mean += delta / self.count as f64;
    let delta2 = value - self.mean;
    self.m2 += delta * delta2;
}
```

**复杂度**：O(1) 时间，O(1) 空间

#### 2. 每日基线更新流程 (`update_daily`)

```
1. 增加观察天数计数器
2. 更新嵌入质心（EMA，alpha=0.05）
3. 对每个指标：
   a. 更新 Welford 统计
   b. 计算 Z 分数
   c. 若 |Z| > 2.0，增加漂移计数器
   d. 否则，重置漂移计数器
   e. 若漂移计数器 >= 3，生成 DriftReport
   f. 若漂移计数器 >= 7，升级至 RiskCorrelation 级别
```

#### 3. 关键阈值参数

| 参数 | 值 | 说明 |
|------|-----|------|
| `MIN_OBSERVATION_DAYS` | 7 | 漂移检测激活前的最小观察天数 |
| `DRIFT_Z_THRESHOLD` | 2.0 | Z 分数阈值（2σ） |
| `SUSTAINED_DAYS_ALERT` | 3 | 触发警报的最小连续漂移天数 |
| `SUSTAINED_DAYS_RISK` | 7 | 升级为风险级别的连续漂移天数 |
| `EMA_DECAY` | 0.95 | 嵌入质心 EMA 衰减率 |

### 余弦相似度计算

```rust
fn cosine_similarity(a: &[f32], b: &[f32]) -> f32 {
    let dot: f32 = a.iter().zip(b.iter()).map(|(x, y)| x * y).sum();
    let norm_a: f32 = a.iter().map(|x| x * x).sum::<f32>().sqrt();
    let norm_b: f32 = b.iter().map(|x| x * x).sum::<f32>().sqrt();
    let denom = norm_a * norm_b;
    if denom < 1e-9 { 0.0 } else { dot / denom }
}
```

## 关键代码路径与文件引用

### 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `WelfordStats` | `field_model.rs` | 在线统计计算 |

### 模块结构

```
longitudinal.rs
├── Error Types
│   └── LongitudinalError (4 variants)
├── Domain Types
│   ├── DriftMetric (enum, 5 variants)
│   ├── DriftDirection (enum)
│   ├── MonitoringLevel (enum, 3 levels)
│   ├── DriftReport (struct)
│   └── DailyMetricSummary (struct)
├── PersonalBaseline
│   ├── new()
│   ├── update_daily() -> Vec<DriftReport>
│   ├── is_ready()
│   └── drift_days()
├── EmbeddingHistory
│   ├── new()
│   ├── push()
│   ├── search() -> Vec<(usize, f32)>
│   └── entries_for_person()
└── Tests (15 test cases)
```

### 关键函数调用链

```
DailyMetricSummary (输入)
    ↓
PersonalBaseline::update_daily()
    ├── WelfordStats::update()          [field_model.rs]
    ├── WelfordStats::z_score()
    └── DriftReport::new() (条件生成)
        ↓
DriftReport (输出)
```

## 依赖与外部交互

### 输入依赖

1. **DailyMetricSummary**：每日指标汇总
   - `person_id: u64`：人员标识
   - `day_us: u64`：日期时间戳（微秒）
   - `metrics: Vec<(DriftMetric, f64)>`：当日指标值
   - `embedding_centroid: Option<Vec<f32>>`：AETHER 嵌入质心

2. **WelfordStats**：来自 `field_model.rs` 的在线统计

### 输出产物

1. **DriftReport**：漂移检测报告
   - 用于下游健康风险评估
   - 可链接到存储的嵌入轨迹

2. **EmbeddingEntry**：历史嵌入记录
   - 存储于 `EmbeddingHistory`
   - 支持相似性搜索和轨迹回溯

### 与 AETHER 系统的集成

```
AETHER 嵌入系统
    ↓ 提供 embedding_centroid
longitudinal.rs (PersonalBaseline)
    ↓ 生成 DriftReport
健康风险评估模块
```

## 风险、边界与改进建议

### 当前风险

1. **冷启动问题**
   - 需要至少 7 天观察期才能激活漂移检测
   - 新用户在前 7 天无法获得任何警报

2. **统计敏感性**
   - 固定 2σ 阈值可能过于敏感或迟钝
   - 不同人群的基线差异未被考虑

3. **嵌入历史容量限制**
   - `EmbeddingHistory` 使用 FIFO 淘汰
   - 长期历史查询可能丢失早期数据

4. **单点故障**
   - 漂移计数器是内存状态，重启后丢失
   - 需要持久化机制

### 边界条件

| 边界 | 行为 |
|------|------|
| observation_days < 7 | 不生成任何漂移报告 |
| |Z| < 2.0 | 重置对应指标的漂移计数器 |
| 连续 3-6 天漂移 | Level 2 (Drift) 报告 |
| 连续 >=7 天漂移 | Level 3 (RiskCorrelation) 报告 |
| 嵌入维度不匹配 | 返回 `EmbeddingDimensionMismatch` 错误 |

### 改进建议

1. **自适应阈值**
   ```rust
   // 建议：根据人群统计动态调整阈值
   pub struct AdaptiveThreshold {
       base_threshold: f64,
       population_std_factor: f64,
   }
   ```

2. **持久化支持**
   ```rust
   // 建议：添加序列化/反序列化
   impl PersonalBaseline {
       pub fn to_bytes(&self) -> Vec<u8> { ... }
       pub fn from_bytes(bytes: &[u8]) -> Result<Self, _> { ... }
   }
   ```

3. **HNSW 索引替换**
   ```rust
   // 当前：暴力搜索 O(n)
   // 建议：集成 HNSW 索引实现 O(log n) 搜索
   pub struct EmbeddingHistory {
       hnsw_index: HnswIndex,  // 替换 Vec<EmbeddingEntry>
   }
   ```

4. **多模态融合**
   ```rust
   // 建议：结合其他传感器数据
   pub struct MultiModalDailySummary {
       csi_metrics: Vec<(DriftMetric, f64)>,
       accelerometer: Option<Vec<f64>>,
       heart_rate: Option<f64>,
   }
   ```

5. **隐私保护**
   - 当前：原始嵌入向量存储在内存中
   - 建议：差分隐私或同态加密处理敏感数据

### 测试覆盖

模块包含 15 个单元测试，覆盖：
- 基线创建和就绪状态检测
- 稳定指标无漂移场景
- 持续偏差漂移检测
- 漂移恢复场景
- 监测级别升级
- 嵌入历史操作（push/search/FIFO）
- 余弦相似度计算

**测试缺口**：
- 缺乏大规模并发测试
- 缺乏持久化/恢复测试
- 缺乏边界值压力测试
