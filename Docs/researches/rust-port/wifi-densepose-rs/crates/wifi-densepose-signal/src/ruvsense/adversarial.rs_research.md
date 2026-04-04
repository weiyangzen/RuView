# adversarial.rs 深度研究文档

## 场景与职责

`adversarial.rs` 实现 RuView 系统的**对抗性信号检测**功能（ADR-030 Tier 7）。在基于 WiFi CSI 的无光感知系统中，该模块负责识别物理上不可能的虚假信号（spoofed/injected signals），防范单链路信号注入攻击。

### 核心安全假设
- **多静态网格优势**：真实人体会扰动所有经过其位置的链路，而注入攻击只能影响目标链路
- **几何约束**：单链路注入无法欺骗多静态网格，因为会违反跨链路的几何一致性
- **物理合理性**：真实信号必须符合场模型特征、时间连续性和能量守恒定律

### 适用场景
1. 检测恶意 WiFi 信号注入攻击
2. 识别设备故障导致的异常信号
3. 验证多链路观测的物理一致性
4. 安全敏感环境（医疗、安防）的感知完整性保障

---

## 功能点目的

### 1. 多链路一致性检查 (Multi-link Consistency)
**目的**：检测单链路注入攻击
- 真实人体同时扰动多条链路
- 注入攻击仅影响单一链路
- 通过活跃链路比例判断一致性

### 2. 场模型约束检查 (Field Model Constraint)
**目的**：验证信号是否符合房间电磁本征模结构
- 使用基尼系数（Gini coefficient）衡量能量分布集中度
- 真实信号能量分布相对均匀
- 注入信号能量高度集中

### 3. 时间连续性检查 (Temporal Continuity)
**目的**：检测嵌入空间中的不连续性
- 真实运动在嵌入空间中平滑变化
- 注入信号导致帧间能量突变
- 计算帧间能量变化的 L2 范数

### 4. 能量守恒检查 (Energy Conservation)
**目的**：验证总扰动能量与人体数量/大小一致
- 根据检测到的人体数量计算期望能量范围
- 异常高/低能量触发告警

---

## 具体技术实现

### 关键数据结构

```rust
/// 对抗性检测配置
pub struct AdversarialConfig {
    pub n_links: usize,                    // 网格链路数量
    pub min_links: usize,                  // 最小链路数（默认 4）
    pub consistency_threshold: f64,        // 一致性阈值（0.0-1.0）
    pub max_single_link_energy_ratio: f64, // 单链路最大能量占比
    pub max_temporal_discontinuity: f64,   // 最大时间不连续阈值
    pub max_energy_per_body: f64,          // 每人体最大能量
}

/// 异常类型枚举
pub enum AnomalyType {
    SingleLinkInjection,    // 单链路注入
    FieldModelViolation,    // 场模型违反
    TemporalDiscontinuity,  // 时间不连续
    EnergyViolation,        // 能量违反
    MultipleViolations,     // 多重违反
}

/// 检测结果
pub struct AdversarialResult {
    pub anomaly_detected: bool,       // 是否检测到异常
    pub anomaly_type: Option<AnomalyType>,
    pub anomaly_score: f64,           // 异常分数（0.0-1.0）
    pub checks: CheckResults,         // 各项检查分数
    pub affected_links: Vec<usize>,   // 受影响链路索引
    pub timestamp_us: u64,
}

/// 检查详细结果
pub struct CheckResults {
    pub consistency_score: f64,      // 一致性分数
    pub field_model_residual: f64,   // 场模型残差
    pub temporal_continuity: f64,    // 时间连续性
    pub energy_ratio: f64,           // 能量比率
}
```

### 核心算法流程

#### 1. 检测器初始化
```rust
pub fn new(config: AdversarialConfig) -> Result<Self, AdversarialError>
```
- 验证链路数量 >= 最小链路数
- 初始化历史能量状态（`prev_energies`, `prev_total_energy`）
- 重置帧计数器和异常计数器

#### 2. 帧检查流程
```rust
pub fn check(
    &mut self,
    link_energies: &[f64],    // 每链路扰动能量
    n_bodies: usize,          // 估计人体数量
    timestamp_us: u64,
) -> Result<AdversarialResult, AdversarialError>
```

**步骤**：
1. **维度验证**：检查 `link_energies.len() == n_links`
2. **多链路一致性检查**：`check_consistency()`
   - 计算平均能量阈值（10% 均值）
   - 统计活跃链路比例
3. **场模型检查**：`check_field_model()`
   - 计算能量分布的基尼系数
   - 排序后计算：Gini = Σ(2i - n - 1) * x_i / (n * total)
4. **时间连续性检查**：`check_temporal()`
   - 计算与前一帧的能量差 L2 范数
   - 首帧返回 0.0
5. **能量守恒检查**：`check_energy()`
   - 计算总能量与期望能量的比率
6. **异常聚合**：
   - 根据阈值判断各项是否违规
   - 加权计算异常分数（一致性 40%、场模型 20%、时间 20%、能量 20%）
   - 识别受影响链路

#### 3. 基尼系数计算
```rust
fn check_field_model(&self, energies: &[f64], total: f64) -> f64 {
    // 对能量排序
    sorted.sort_by(|a, b| a.partial_cmp(b).unwrap_or(Equal));
    // 计算基尼系数
    let numerator: f64 = sorted
        .iter()
        .enumerate()
        .map(|(i, &x)| (2.0 * (i + 1) as f64 - n - 1.0) * x)
        .sum();
    let gini = numerator / (n * total);
    gini.clamp(0.0, 1.0)  // 0=均匀, 1=集中
}
```

#### 4. 异常链路识别
```rust
fn find_anomalous_links(&self, energies: &[f64], total: f64) -> Vec<usize> {
    energies
        .iter()
        .enumerate()
        .filter(|(_, &e)| e / total > self.config.max_single_link_energy_ratio)
        .map(|(i, _)| i)
        .collect()
}
```

---

## 关键代码路径与文件引用

### 文件内关键函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `AdversarialDetector::new` | 161-175 | 检测器初始化 |
| `AdversarialDetector::check` | 182-271 | 主检测流程 |
| `check_consistency` | 276-286 | 多链路一致性检查 |
| `check_field_model` | 292-311 | 场模型约束检查（基尼系数） |
| `check_temporal` | 314-327 | 时间连续性检查 |
| `check_energy` | 330-344 | 能量守恒检查 |
| `find_anomalous_links` | 347-358 | 异常链路识别 |
| `anomaly_rate` | 371-377 | 异常率统计 |

### 默认配置值
```rust
impl Default for AdversarialConfig {
    fn default() -> Self {
        Self {
            n_links: 12,
            min_links: 4,
            consistency_threshold: 0.6,      // 60% 链路需活跃
            max_single_link_energy_ratio: 0.5, // 单链路不超过 50%
            max_temporal_discontinuity: 5.0,
            max_energy_per_body: 100.0,
        }
    }
}
```

### 异常分数权重
```rust
let anomaly_score = ((1.0 - consistency) * 0.4
    + field_residual * 0.2
    + (temporal / self.config.max_temporal_discontinuity).min(1.0) * 0.2
    + ((energy_ratio - 1.0).abs() / 2.0).min(1.0) * 0.2)
    .clamp(0.0, 1.0);
```

---

## 依赖与外部交互

### 模块依赖
- **被依赖方**：`field_model.rs` 提供 `BodyPerturbation.energies` 作为输入
- **调用方**：`RuvSensePipeline`（主流程）、安全监控模块

### 外部 crate
- `thiserror`：错误类型定义

### 与 field_model 的交互
```rust
// field_model.rs 中提取的扰动能量
pub struct BodyPerturbation {
    pub energies: Vec<f64>,        // 每链路扰动能量
    pub total_energy: f64,
    ...
}
```

### 测试覆盖
- 检测器创建与错误处理
- 正常帧无异常检测
- 单链路注入检测
- 空房间场景
- 时间不连续性检测
- 能量违规检测
- 维度不匹配错误
- 异常率统计
- 重置功能
- 基尼系数计算验证

---

## 风险、边界与改进建议

### 已知风险

1. **阈值敏感性**
   - `consistency_threshold = 0.6` 可能在密集多人体场景下误报
   - `max_single_link_energy_ratio = 0.5` 对边缘位置人体可能过于严格

2. **时间连续性局限**
   - 仅存储前一帧能量，无法检测渐进式攻击
   - 快速 legitimate 运动（如跌倒）可能触发误报

3. **能量估计依赖**
   - `n_bodies` 估计准确性直接影响能量检查效果
   - 依赖外部模块（field_model）提供准确的人体计数

4. **攻击者适应性**
   - 多链路协调注入可绕过单链路检测
   - 需要更复杂的时空一致性检查

### 边界条件

| 边界 | 处理 |
|------|------|
| 首帧检查 | `prev_energies = None`，时间检查返回 0.0 |
| 零总能量 | 一致性返回 1.0，场模型返回 0.0 |
| 维度不匹配 | 返回 `AdversarialError::DimensionMismatch` |
| 链路不足 | 构造时返回 `AdversarialError::InsufficientLinks` |

### 改进建议

1. **自适应阈值**
   ```rust
   // 根据历史数据动态调整阈值
   pub struct AdaptiveThreshold {
       history: Vec<f64>,
       percentile_95: f64,
   }
   ```

2. **多帧时间窗口**
   - 使用滑动窗口替代单帧比较
   - 检测渐进式异常模式

3. **机器学习增强**
   - 训练异常检测模型识别复杂攻击模式
   - 使用自编码器学习正常信号流形

4. **跨模态验证**
   - 结合 `tomography.rs` 的层析成像结果
   - 与 `cross_room.rs` 的跨房间跟踪关联验证

5. **攻击溯源**
   - 记录详细的异常链路特征
   - 支持事后取证分析

### 性能考虑
- 每帧检测复杂度：O(n_links * log(n_links))（主要来自排序）
- 内存占用：O(n_links)（存储前一帧能量）
- 建议链路数：4-12 条，过多链路增加计算开销
