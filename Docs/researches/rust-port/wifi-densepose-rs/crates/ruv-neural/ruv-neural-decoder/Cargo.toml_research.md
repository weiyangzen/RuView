# ruv-neural-decoder 深度研究文档

## 文件信息
- **目标文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-decoder/Cargo.toml`
- **所属 Crate**: ruv-neural-decoder
- **工作空间**: ruv-neural (子工作空间) / wifi-densepose-rs (主工作空间)
- **版本**: 0.1.0 (跟随 workspace 版本)
- **研究执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与目标

`ruv-neural-decoder` 是 **rUv Neural** 脑拓扑分析系统的**认知状态解码 crate**，负责将神经嵌入向量 (NeuralEmbedding) 和拓扑指标 (TopologyMetrics) 分类为可解释的认知状态 (CognitiveState)。该 crate 是神经信号处理流水线的最终阶段，实现从原始传感器数据到高级认知状态推断的完整闭环。

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **认知状态分类** | 将脑图嵌入向量分类为预定义的认知状态（Rest, Focused, MotorPlanning 等） |
| **多策略集成** | 提供 KNN、阈值、状态转移三种解码策略，支持集成学习 |
| **临床评估** | 实现临床评分器，评估阿尔茨海默、癫痫、抑郁等神经疾病风险 |
| **BCI 接口** | 为脑机接口 (BCI) 应用提供实时状态解码能力 |

### 1.3 在系统中的位置

```
传感器数据 (ruv-neural-sensor)
    ↓
信号处理 (ruv-neural-signal)
    ↓
脑图构建 (ruv-neural-graph)
    ↓
最小割计算 (ruv-neural-mincut)
    ↓
嵌入生成 (ruv-neural-embed)
    ↓
[认知状态解码] ← ruv-neural-decoder (本 crate)
    ↓
可视化/应用 (ruv-neural-viz, CLI, WASM)
```

### 1.4 调用方分析

| 调用方 | 使用方式 | 目的 |
|-------|---------|------|
| `ruv-neural-cli` | 直接依赖 | 在 pipeline 命令中构建 ThresholdDecoder 进行认知状态解码 |
| `ruv-neural-wasm` | 文档引用 | WASM 绑定建议配合 decoder 使用 |
| 下游应用 | 通过 API | 实时 BCI 应用、神经反馈系统 |

---

## 2. 功能点目的

### 2.1 Feature 标志

```toml
[features]
default = ["std"]
std = []      # 标准库支持（默认）
wasm = []     # WebAssembly 目标支持（预留）
```

| Feature | 目的 | 状态 |
|---------|------|------|
| `std` | 启用标准库依赖，提供完整功能 | 默认启用 |
| `wasm` | 为 WASM 目标编译预留，当前无额外依赖 | 预留 |

### 2.2 解码策略对比

| 解码器 | 算法类型 | 适用场景 | 训练需求 |
|-------|---------|---------|---------|
| `KnnDecoder` | K-近邻分类 | 有标注嵌入数据集的场景 | 需要标注样本 |
| `ThresholdDecoder` | 基于规则的阈值分类 | 已知拓扑指标范围的场景 | 可自动学习阈值 |
| `TransitionDecoder` | 状态转移检测 (HMM-like) | 检测状态转换的动态场景 | 需要定义转移模式 |
| `ClinicalScorer` | 统计偏差分析 | 临床风险评估 | 需要健康基线数据 |

### 2.3 核心数据结构目的

| 结构/枚举 | 目的 |
|----------|------|
| `DecoderPipeline` | 集成多个解码器的端到端流水线，支持加权投票 |
| `DecoderOutput` | 统一解码输出，包含状态、置信度、转移信息、临床指标 |
| `TopologyThreshold` | 定义认知状态的拓扑指标阈值范围 |
| `TransitionPattern` | 描述状态转移期间的拓扑变化模式 |
| `StateTransition` | 记录检测到的状态转移事件 |

---

## 3. 具体技术实现

### 3.1 KNN 解码器 (`knn_decoder.rs`)

#### 核心算法
- **距离度量**: 欧几里得距离 (Euclidean Distance)
- **投票机制**: 逆距离加权多数投票
- **置信度计算**: 获胜类别的加权票数 / 总加权票数

#### 关键流程
```rust
// 1. 计算查询向量与所有存储嵌入的距离
let mut distances: Vec<(f64, &CognitiveState)> = ...

// 2. 按距离升序排序，取前 k 个
let neighbors = &distances[..k];

// 3. 逆距离加权投票
let weight = 1.0 / (dist + 1e-10);
*vote_counts.entry(**state).or_insert(0.0) += weight;

// 4. 归一化置信度
let confidence = (best_weight / total_weight).clamp(0.0, 1.0);
```

#### 边界处理
- `k=0` 时自动修正为 `k=1`
- 空训练集返回 `(Unknown, 0.0)` 或 `Err`
- 维度不匹配时计算较短前缀的距离

### 3.2 阈值解码器 (`threshold_decoder.rs`)

#### 核心算法
- **范围匹配**: 检查指标是否落在预定义范围内
- **范围外评分**: 使用指数衰减函数 `exp(-distance/range_width)`
- **自动学习**: 从标注数据计算 min/max 范围，添加 10% 边距

#### 评分函数
```rust
fn range_score(value: f64, (lo, hi): (f64, f64)) -> f64 {
    if value >= lo && value <= hi {
        return 1.0;  // 范围内满分
    }
    // 范围外按距离指数衰减
    let distance = if value < lo { lo - value } else { value - hi };
    (-distance / range_width).exp()
}
```

#### 阈值学习
```rust
fn compute_range(values: impl Iterator<Item = f64>) -> (f64, f64) {
    let min = values.iter().fold(f64::INFINITY, f64::min);
    let max = values.iter().fold(f64::NEG_INFINITY, f64::max);
    let margin = (max - min).abs() * 0.1;  // 10% 边距
    (min - margin, max + margin)
}
```

### 3.3 状态转移解码器 (`transition_decoder.rs`)

#### 核心算法
- **滑动窗口**: 维护最近 N 个拓扑指标快照
- **变化检测**: 计算窗口内指标的变化量 (delta)
- **模式匹配**: 使用高斯评分比较观测变化与预期模式

#### 数据结构
```rust
pub struct TransitionDecoder {
    current_state: CognitiveState,
    transition_patterns: HashMap<(CognitiveState, CognitiveState), TransitionPattern>,
    history: Vec<TopologyMetrics>,  // 滑动窗口
    window_size: usize,
}

pub struct TransitionPattern {
    pub mincut_delta: f64,      // 预期 mincut 变化
    pub modularity_delta: f64,  // 预期 modularity 变化
    pub duration_s: f64,        // 预期转移持续时间
}
```

#### 模式匹配评分
```rust
fn pattern_match_score(observed_mincut, observed_modularity, observed_duration, pattern) -> f64 {
    // 高斯评分: 观测值/预期值 越接近 1.0 分数越高
    let mincut_score = gaussian_score(observed_mincut / pattern.mincut_delta, 1.0, 0.5);
    let modularity_score = gaussian_score(observed_modularity / pattern.modularity_delta, 1.0, 0.5);
    let duration_score = gaussian_score(observed_duration / pattern.duration_s, 1.0, 0.5);
    
    (mincut_score + modularity_score + duration_score) / 3.0
}
```

### 3.4 临床评分器 (`clinical.rs`)

#### 核心算法
- **Z-Score 标准化**: 计算当前指标与健康基线的偏差
- **疾病特定模型**: 基于文献的加权组合模型
- **综合健康指数**: 基于平均绝对 Z-Score 的指数衰减

#### Z-Score 计算
```rust
fn z_score(value: f64, mean: f64, std: f64) -> f64 {
    if std.abs() < 1e-10 { return 0.0; }
    (value - mean) / std
}
```

#### 疾病风险模型

**阿尔茨海默风险**:
```rust
// 特征: 全局效率降低、模块性增加（网络碎片化）、mincut 降低
let risk = 0.35 * sigmoid(-z_efficiency, 2.0)  // 效率降低
         + 0.25 * sigmoid(-z_mincut, 2.0)       // mincut 降低
         + 0.25 * sigmoid(z_modularity, 2.0)    // 模块性增加
         + 0.15 * sigmoid(-z_fiedler, 1.5);     // Fiedler 值降低
```

**癫痫风险**:
```rust
// 特征: 超同步（mincut 增加）、模块性降低、局部效率增加
let risk = 0.4 * sigmoid(z_mincut, 2.0)        // 超同步
         + 0.3 * sigmoid(-z_modularity, 2.0)   // 模块性降低
         + 0.3 * sigmoid(z_local_eff, 2.0);    // 局部效率增加
```

**抑郁风险**:
```rust
// 特征: 全局效率降低、Fiedler 值降低、熵改变
let risk = 0.4 * sigmoid(-z_efficiency, 2.0)
         + 0.35 * sigmoid(-z_fiedler, 2.0)
         + 0.25 * sigmoid(z_entropy.abs(), 1.5);
```

#### 健康指数
```rust
pub fn brain_health_index(&self, current: &TopologyMetrics) -> f64 {
    let deviation = self.deviation_score(current);  // 平均绝对 Z-Score
    let health = (-0.5 * deviation).exp();          // 指数衰减映射到 [0,1]
    health.clamp(0.0, 1.0)
}
```

### 3.5 集成流水线 (`pipeline.rs`)

#### 加权投票机制
```rust
fn weighted_vote(candidates: &[(CognitiveState, f64, f64)]) -> (CognitiveState, f64) {
    // 累加每个状态的加权分数
    for &(state, confidence, weight) in candidates {
        let score = confidence * weight;
        *state_scores.entry(state).or_insert(0.0) += score;
        total_weight += score;
    }
    
    // 选择最高分的类别，归一化置信度
    let normalized = (best_score / total_weight).clamp(0.0, 1.0);
    (best_state, normalized)
}
```

#### 流水线构建器模式
```rust
let mut pipeline = DecoderPipeline::new()
    .with_knn(3)                    // 添加 KNN 解码器
    .with_thresholds()              // 添加阈值解码器
    .with_transitions(5)            // 添加转移解码器（窗口大小 5）
    .with_clinical(baseline, std)   // 添加临床评分器
    .with_weights([1.0, 1.0, 1.0]); // 设置集成权重
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-decoder/
├── Cargo.toml              # 本研究目标文件
└── src/
    ├── lib.rs              # 模块导出、公共 API
    ├── pipeline.rs         # DecoderPipeline, DecoderOutput (369 行)
    ├── knn_decoder.rs      # KnnDecoder, KNN 算法 (222 行)
    ├── threshold_decoder.rs # ThresholdDecoder, 阈值规则 (240 行)
    ├── transition_decoder.rs # TransitionDecoder, 状态转移 (298 行)
    └── clinical.rs         # ClinicalScorer, 临床评分 (357 行)
```

### 4.2 关键类型定义路径

| 类型 | 定义位置 | 行号 |
|-----|---------|------|
| `DecoderPipeline` | `src/pipeline.rs` | 16-181 |
| `DecoderOutput` | `src/pipeline.rs` | 26-40 |
| `KnnDecoder` | `src/knn_decoder.rs` | 14-95 |
| `ThresholdDecoder` | `src/threshold_decoder.rs` | 14-121 |
| `TopologyThreshold` | `src/threshold_decoder.rs` | 19-29 |
| `TransitionDecoder` | `src/transition_decoder.rs` | 12-153 |
| `TransitionPattern` | `src/transition_decoder.rs` | 21-28 |
| `StateTransition` | `src/transition_decoder.rs` | 31-41 |
| `ClinicalScorer` | `src/clinical.rs` | 10-204 |

### 4.3 依赖类型定义（来自 ruv-neural-core）

| 类型 | 定义位置 | 说明 |
|-----|---------|------|
| `NeuralEmbedding` | `ruv-neural-core/src/embedding.rs:11` | 神经嵌入向量 |
| `TopologyMetrics` | `ruv-neural-core/src/topology.rs:93` | 拓扑指标集合 |
| `CognitiveState` | `ruv-neural-core/src/topology.rs:67` | 认知状态枚举 |
| `StateDecoder` | `ruv-neural-core/src/traits.rs:57` | 解码器 Trait |
| `RuvNeuralError` | `ruv-neural-core/src/error.rs:6` | 错误类型 |

### 4.4 测试覆盖

| 测试模块 | 测试数量 | 关键测试 |
|---------|---------|---------|
| `pipeline::tests` | 6 | `test_pipeline_all_decoders`, `test_decoder_output_serialization` |
| `knn_decoder::tests` | 5 | `test_knn_classifies_correctly`, `test_state_decoder_trait` |
| `threshold_decoder::tests` | 4 | `test_learn_thresholds`, `test_set_threshold` |
| `transition_decoder::tests` | 4 | `test_detect_state_transition`, `test_window_trimming` |
| `clinical::tests` | 6 | `test_disease_risks_in_range`, `test_learn_baseline` |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
ruv-neural-core = { workspace = true }  # 核心类型定义
serde = { workspace = true }             # 序列化支持
serde_json = { workspace = true }        # JSON 序列化
tracing = { workspace = true }           # 日志追踪
rand = { workspace = true }              # 随机数（预留）
num-traits = { workspace = true }        # 数值 trait（预留）

[dev-dependencies]
approx = { workspace = true }            # 浮点数近似比较测试
```

### 5.2 依赖关系图

```
ruv-neural-decoder
    ├── ruv-neural-core (唯一必需依赖)
    │       ├── thiserror (错误处理)
    │       ├── serde (序列化)
    │       ├── serde_json
    │       ├── num-traits
    │       ├── ed25519-dalek ( witness 验证)
    │       ├── sha2 (哈希)
    │       └── rand
    ├── serde (序列化 DecoderOutput, StateTransition)
    ├── serde_json
    └── tracing (日志，当前未广泛使用)
```

### 5.3 外部调用方

| 调用方 | 依赖方式 | 使用功能 |
|-------|---------|---------|
| `ruv-neural-cli` | workspace 依赖 | `ThresholdDecoder`, `TopologyThreshold` |
| `ruv-neural-wasm` | 文档建议 | 未来 WASM 绑定 |

### 5.4 序列化格式

支持序列化的类型（用于持久化和网络传输）：
- `DecoderOutput` - 完整解码输出
- `StateTransition` - 状态转移事件
- `TopologyThreshold` - 阈值配置

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体问题 | 严重程度 |
|---------|---------|---------|
| **数值稳定性** | `euclidean_distance` 中向量长度不匹配时静默使用较短前缀 | 中 |
| **除零风险** | `knn_decoder` 中 `1.0 / (dist + 1e-10)` 在距离极大时可能下溢 | 低 |
| **空数据集** | KNN/Threshold 解码器在空训练集时返回 Unknown，但错误信息不够详细 | 低 |
| **临床模型** | 疾病风险评分基于固定权重，未经验证数据集校准 | 中 |
| **并发安全** | `TransitionDecoder` 包含可变状态，非 Send/Sync 安全 | 中 |

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|---------|---------|------|
| `k=0` | 自动修正为 `k=1` | 合理，但应记录警告 |
| `window_size < 2` | 自动修正为 2 | 合理 |
| 空训练集 | 返回 Unknown 或 Err | 应统一行为 |
| 所有指标超出范围 | 置信度接近 0 | 考虑添加"异常"状态 |
| 时间戳倒序 | 转移检测可能异常 | 应添加验证 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **KNN 加速**
   - 使用 KD-Tree 或 Ball-Tree 替代线性搜索
   - 当前复杂度 O(N)，可优化至 O(log N)

2. **距离计算优化**
   - 使用 SIMD 加速欧几里得距离计算
   - 考虑使用 `nalgebra` 或 `ndarray` 的向量化操作

3. **内存优化**
   - `TransitionDecoder` 的历史缓冲区可考虑使用循环缓冲区

#### 6.3.2 功能扩展

1. **机器学习集成**
   - 添加 SVM、Random Forest 解码器
   - 支持在线学习（增量更新）

2. **不确定性量化**
   - 添加贝叶斯置信区间
   - 支持多模态输出（状态概率分布）

3. **临床模型改进**
   - 基于真实临床数据集训练权重
   - 添加更多疾病模型（帕金森、精神分裂症等）

#### 6.3.3 代码质量

1. **错误处理**
   - 统一空数据集处理行为
   - 添加更详细的错误上下文

2. **文档**
   - 添加算法复杂度分析
   - 提供配置最佳实践指南

3. **测试**
   - 添加性能基准测试
   - 添加模糊测试（proptest）

### 6.4 安全考虑

| 安全问题 | 现状 | 建议 |
|---------|------|------|
| 反序列化安全 | 使用 serde，无显式验证 | 添加输入验证层 |
| 临床数据隐私 | 无内置加密 | 敏感数据应在存储层加密 |
| DoS 风险 | KNN 线性搜索可被大输入利用 | 添加输入大小限制 |

---

## 7. 配置示例

### 7.1 基础解码器配置

```rust
use ruv_neural_decoder::{DecoderPipeline, CognitiveState, TopologyThreshold};

// 构建完整流水线
let mut pipeline = DecoderPipeline::new()
    .with_knn(5)
    .with_thresholds()
    .with_transitions(10)
    .with_weights([0.4, 0.3, 0.3]);

// 训练 KNN
pipeline.knn_mut().unwrap().train(training_data);

// 配置阈值
pipeline.threshold_mut().unwrap().set_threshold(
    CognitiveState::Focused,
    TopologyThreshold {
        mincut_range: (3.0, 15.0),
        modularity_range: (0.4, 0.8),
        efficiency_range: (0.3, 0.7),
        entropy_range: (2.0, 4.0),
    },
);

// 执行解码
let output = pipeline.decode(&embedding, &metrics);
```

### 7.2 临床评分器配置

```rust
use ruv_neural_decoder::ClinicalScorer;

// 从健康人群数据学习基线
let mut scorer = ClinicalScorer::new(baseline, std);
scorer.learn_baseline(&healthy_population_data);

// 评估风险
let alzheimer_risk = scorer.alzheimer_risk(&current_metrics);
let epilepsy_risk = scorer.epilepsy_risk(&current_metrics);
let depression_risk = scorer.depression_risk(&current_metrics);
let health_index = scorer.brain_health_index(&current_metrics);
```

---

## 8. 总结

`ruv-neural-decoder` 是一个设计良好的认知状态解码 crate，提供了多种互补的解码策略：

1. **KNN 解码器**: 数据驱动，适合有标注数据集的场景
2. **阈值解码器**: 规则驱动，可解释性强，适合已知生理指标范围的场景
3. **转移解码器**: 时序建模，适合检测状态转换的动态场景
4. **临床评分器**: 专业评估，提供神经疾病风险量化

该 crate 的架构清晰，通过 `DecoderPipeline` 实现了灵活的策略组合。主要改进方向包括性能优化（KNN 加速）、功能扩展（更多解码算法）和临床模型验证。

---

*文档生成时间: 2026-04-05*
*研究范围: 代码、配置、测试、依赖关系*
*排除范围: README、docs、Docs 等 Markdown 文档*
