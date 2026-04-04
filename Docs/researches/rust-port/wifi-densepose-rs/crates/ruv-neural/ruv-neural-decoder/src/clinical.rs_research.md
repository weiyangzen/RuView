# clinical.rs 深度研究文档

## 场景与职责

`clinical.rs` 实现了基于大脑拓扑指标偏离健康基线的临床生物标志物检测系统。该模块是 rUv Neural Decoder crate 的临床评分组件，主要用于：

1. **神经疾病风险评估**：计算阿尔茨海默病、癫痫、抑郁症等神经疾病的风险分数
2. **大脑健康指数评估**：提供综合的大脑健康评分（0-1 范围）
3. **健康基线学习**：从健康人群数据中学习正常拓扑指标分布
4. **偏差检测**：通过 z-score 统计方法检测当前指标与健康基线的偏离程度

该模块在脑机接口（BCI）和神经监测系统中具有重要临床价值，可用于早期疾病筛查和大脑健康状态监测。

## 功能点目的

### 1. ClinicalScorer 结构体
核心评分器，维护健康人群的基线均值和标准差：

```rust
pub struct ClinicalScorer {
    healthy_baseline: TopologyMetrics,  // 健康人群指标均值
    healthy_std: TopologyMetrics,       // 健康人群指标标准差
}
```

### 2. 疾病风险评分算法
- **阿尔茨海默病风险 (`alzheimer_risk`)**：基于全球效率降低、模块度增加（网络碎片化）、最小割降低等特征模式
- **癫痫风险 (`epilepsy_risk`)**：基于过度同步（最小割增加）、模块度降低、局部效率增加等特征
- **抑郁症风险 (`depression_risk`)**：基于全球效率降低、Fiedler值降低（连接性减弱）、熵改变等特征

### 3. 健康基线学习
`learn_baseline` 方法从健康样本集合中计算各拓扑指标的均值和标准差，建立统计基线。

### 4. 综合健康指数
`brain_health_index` 方法计算综合大脑健康指数，使用指数衰减函数将平均绝对 z-score 映射到 [0, 1] 范围。

## 具体技术实现

### 关键数据结构

**TopologyMetrics**（来自 `ruv_neural_core::topology`）：
```rust
pub struct TopologyMetrics {
    pub global_mincut: f64,       // 全局最小割值
    pub modularity: f64,          // Newman-Girvan 模块度
    pub global_efficiency: f64,   // 全局效率（逆路径长度）
    pub local_efficiency: f64,    // 平均局部效率
    pub graph_entropy: f64,       // 图熵（边权重分布）
    pub fiedler_value: f64,       // Fiedler值（代数连通性）
    pub num_modules: usize,       // 检测到的模块数
    pub timestamp: f64,           // 时间戳
}
```

### 核心算法流程

#### 1. Z-Score 计算
```rust
fn z_score(value: f64, mean: f64, std: f64) -> f64 {
    if std.abs() < 1e-10 {
        return 0.0;
    }
    (value - mean) / std
}
```

计算 6 个指标的 z-score：[mincut, modularity, global_efficiency, local_efficiency, entropy, fiedler]

#### 2. 标准差计算（样本标准差，无偏估计）
```rust
fn std_dev(values: impl Iterator<Item = f64>, mean: f64) -> f64 {
    let vals: Vec<f64> = values.collect();
    if vals.len() < 2 {
        return 1.0; // 避免除零，默认返回1.0
    }
    let n = vals.len() as f64;
    let variance = vals.iter().map(|v| (v - mean).powi(2)).sum::<f64>() / (n - 1.0);
    let s = variance.sqrt();
    if s < 1e-10 { 1.0 } else { s }
}
```

#### 3. Sigmoid 映射函数
```rust
fn sigmoid(z: f64, scale: f64) -> f64 {
    1.0 / (1.0 + (-scale * z).exp())
}
```
用于将 z-score 映射到 [0, 1] 风险分数，`scale` 控制过渡陡峭程度。

#### 4. 阿尔茨海默病风险计算
```rust
pub fn alzheimer_risk(&self, current: &TopologyMetrics) -> f64 {
    let z = self.z_scores(current);
    // z[0]=mincut, z[1]=modularity, z[2]=global_eff, z[3]=local_eff, z[4]=entropy, z[5]=fiedler

    // 特征：效率降低（负z）、最小割降低（负z）、模块度增加（正z = 碎片化）
    let efficiency_component = sigmoid(-z[2], 2.0);
    let mincut_component = sigmoid(-z[0], 2.0);
    let modularity_component = sigmoid(z[1], 2.0);
    let fiedler_component = sigmoid(-z[5], 1.5);

    let risk = 0.35 * efficiency_component
        + 0.25 * mincut_component
        + 0.25 * modularity_component
        + 0.15 * fiedler_component;

    risk.clamp(0.0, 1.0)
}
```

**权重设计原理**：
- 全球效率权重 0.35（最重要指标）
- 最小割权重 0.25
- 模块度权重 0.25
- Fiedler值权重 0.15

#### 5. 癫痫风险计算
```rust
pub fn epilepsy_risk(&self, current: &TopologyMetrics) -> f64 {
    let z = self.z_scores(current);

    // 特征：最小割增加（过度同步）、模块度降低、局部效率增加
    let mincut_component = sigmoid(z[0], 2.0);
    let modularity_component = sigmoid(-z[1], 2.0);
    let local_eff_component = sigmoid(z[3], 2.0);

    let risk = 0.4 * mincut_component
        + 0.3 * modularity_component
        + 0.3 * local_eff_component;

    risk.clamp(0.0, 1.0)
}
```

#### 6. 抑郁症风险计算
```rust
pub fn depression_risk(&self, current: &TopologyMetrics) -> f64 {
    let z = self.z_scores(current);

    // 特征：效率降低、Fiedler值降低、熵改变（可能双向，使用绝对偏差）
    let efficiency_component = sigmoid(-z[2], 2.0);
    let fiedler_component = sigmoid(-z[5], 2.0);
    let entropy_component = sigmoid(z[4].abs(), 1.5);

    let risk = 0.4 * efficiency_component
        + 0.35 * fiedler_component
        + 0.25 * entropy_component;

    risk.clamp(0.0, 1.0)
}
```

#### 7. 综合偏差分数
```rust
pub fn deviation_score(&self, current: &TopologyMetrics) -> f64 {
    let z_scores = self.z_scores(current);
    z_scores.iter().map(|z| z.abs()).sum::<f64>() / z_scores.len() as f64
}
```
计算所有指标绝对 z-score 的平均值。

#### 8. 大脑健康指数
```rust
pub fn brain_health_index(&self, current: &TopologyMetrics) -> f64 {
    let deviation = self.deviation_score(current);
    // 0 偏差 = 1.0 健康，大偏差 = ~0.0
    let health = (-0.5 * deviation).exp();
    health.clamp(0.0, 1.0)
}
```
使用指数衰减函数：health = exp(-0.5 * deviation)

## 关键代码路径与文件引用

### 内部依赖
- `lib.rs`：模块导出，将 `ClinicalScorer` 作为公共 API 暴露
- `pipeline.rs`：集成 ClinicalScorer 到解码器管道

### 外部依赖
- `ruv_neural_core::topology::TopologyMetrics`：拓扑指标数据结构
  - 路径：`rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/topology.rs`

### 调用关系
```
pipeline.rs:decode()
  ├── clinical.brain_health_index(metrics)
  ├── clinical.alzheimer_risk(metrics)
  ├── clinical.epilepsy_risk(metrics)
  └── clinical.depression_risk(metrics)
```

### 测试覆盖
模块包含 7 个单元测试：
1. `test_healthy_deviation_near_zero`：健康指标偏差应接近零
2. `test_abnormal_deviation_high`：异常指标应有高偏差
3. `test_brain_health_healthy`：健康指标应产生高健康指数
4. `test_brain_health_abnormal`：异常指标应产生低健康指数
5. `test_disease_risks_in_range`：疾病风险分数应在 [0, 1] 范围内
6. `test_learn_baseline`：从数据学习基线的功能测试
7. `test_health_index_range`：健康指数边界值测试

## 依赖与外部交互

### 依赖 crate
- `ruv-neural-core`：提供 TopologyMetrics 类型定义

### 编译特性
- `std`（默认）：标准库支持
- `wasm`：WebAssembly 支持（无额外依赖）

### 数学运算
- 纯 Rust 标准库实现，无外部数学库依赖
- 使用 `f64` 进行双精度浮点运算

## 风险、边界与改进建议

### 当前风险与边界

1. **统计假设限制**：
   - 假设健康人群指标服从正态分布，实际可能不成立
   - 使用样本标准差（n-1 分母），需要至少 2 个样本

2. **硬编码权重**：
   - 疾病风险计算的权重是经验值，未经临床验证
   - 不同人群（年龄、性别）可能需要不同权重

3. **数值稳定性**：
   - 使用 1e-10 作为零值阈值，在极端情况下可能不够
   - sigmoid 函数在极端 z-score 下可能数值溢出

4. **基线学习限制**：
   - `learn_baseline` 方法不处理 `num_modules` 和 `timestamp` 字段
   - 空数据集时静默返回，无错误提示

5. **疾病覆盖有限**：
   - 仅支持 3 种疾病（阿尔茨海默、癫痫、抑郁）
   - 无帕金森、精神分裂症等常见神经疾病评估

### 改进建议

1. **权重可配置化**：
   ```rust
   pub struct DiseaseRiskWeights {
       pub efficiency: f64,
       pub mincut: f64,
       pub modularity: f64,
       pub fiedler: f64,
   }
   ```

2. **增加非参数方法**：
   - 支持百分位数方法，不假设正态分布
   - 添加核密度估计（KDE）选项

3. **扩展疾病覆盖**：
   - 添加帕金森病风险评分（基于特定拓扑模式）
   - 添加创伤性脑损伤（TBI）评估

4. **时间序列分析**：
   - 当前仅基于单时间点评估
   - 建议添加趋势分析（指标变化速率）

5. **置信区间**：
   - 为风险分数提供统计置信区间
   - 基于基线样本量计算不确定性

6. **异常值处理**：
   - 添加鲁棒统计方法（中位数绝对偏差 MAD）
   - 实现异常值检测和过滤

7. **多模态融合**：
   - 结合行为数据、遗传标记等提高预测准确性
   - 支持个性化基线校准
