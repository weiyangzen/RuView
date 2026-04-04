# Research: `rust-port/wifi-densepose-rs/crates/ruv-neural/tests/integration.rs`

## 1. 场景与职责

### 1.1 文件定位

该文件是 **rUv Neural** 工作空间的**集成测试套件**，位于 `tests/` 目录下，是 Rust 工作空间级别的集成测试入口。它不负责测试单个 crate 的内部单元，而是验证跨 crate 组合的正确性。

### 1.2 核心职责

| 职责维度 | 说明 |
|---------|------|
| **跨 crate 类型兼容性** | 验证 `Send + Sync` trait 边界、Serde 序列化/反序列化一致性 |
| **端到端数据流验证** | 模拟传感器 → 信号处理 → 图构建 → 最小割 → 嵌入 → 解码的完整 pipeline |
| **算法正确性验证** | 验证 Stoer-Wagner、Normalized Cut、Spectral Bisection、Multiway Cut 等算法的输出合理性 |
| **Trait 对象安全性** | 确保核心 trait 可被用作 `dyn Trait` 对象（object-safe） |

### 1.3 运行条件

```rust
#![cfg(feature = "integration")]
```

该测试套件仅在启用 `integration` feature 时编译运行，因为它需要完整的 workspace 所有 crate 一起构建。

---

## 2. 功能点目的

### 2.1 测试分类概览

| 测试编号 | 测试名称 | 目的 | 依赖 Crates |
|---------|---------|------|------------|
| 1 | `core_types_are_send_and_sync` | 验证核心类型可安全跨线程传递 | `ruv-neural-core` |
| 2 | `core_enums_roundtrip_serde` | 验证枚举类型的 JSON 序列化一致性 | `ruv-neural-core` + `serde` |
| 3 | `simulator_produces_valid_multichannel_data` | 验证模拟传感器输出格式正确 | `ruv-neural-sensor` |
| 4 | `simulator_with_alpha_injection` | 验证 alpha 节律注入产生非零方差 | `ruv-neural-sensor` |
| 5 | `preprocessing_pipeline_processes_channel_data` | 验证预处理 pipeline 身份映射 | `ruv-neural-signal` |
| 6 | `connectivity_matrix_from_signals` | 验证 PLV 连接矩阵计算正确 | `ruv-neural-signal` |
| 7 | `brain_graph_construction_and_mincut` | 验证图构建 + Stoer-Wagner 最小割 | `ruv-neural-core` + `ruv-neural-mincut` |
| 8 | `normalized_cut_produces_valid_partition` | 验证 Normalized Cut 算法 | `ruv-neural-mincut` |
| 9 | `neural_embedding_creation_and_serialization` | 验证嵌入创建与序列化 | `ruv-neural-embed` |
| 10 | `zero_embedding_has_zero_norm` | 验证零向量嵌入的范数为零 | `ruv-neural-embed` |
| 11 | `empty_embedding_is_rejected` | 验证空嵌入被拒绝 | `ruv-neural-embed` |
| 12 | `decoder_types_exist_and_are_constructible` | 编译时验证解码器类型存在 | `ruv-neural-decoder` |
| 13 | `core_traits_are_object_safe` | 验证 trait 对象安全性 | `ruv-neural-core` |
| 14 | `full_pipeline_simulate_to_mincut` | 端到端 pipeline 验证 | 全部 |
| 15 | `brain_graph_serde_roundtrip` | 验证 BrainGraph JSON 往返 | `ruv-neural-core` + `serde` |
| 16 | `multiway_cut_produces_valid_partitions` | 验证多路割算法 | `ruv-neural-mincut` |
| 17 | `spectral_bisection_produces_valid_split` | 验证谱二分算法 | `ruv-neural-mincut` |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 BrainGraph（脑连接图）

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/graph.rs
pub struct BrainGraph {
    pub num_nodes: usize,           // 脑区数量
    pub edges: Vec<BrainEdge>,      // 连接边列表
    pub timestamp: f64,             // Unix 时间戳
    pub window_duration_s: f64,     // 分析窗口时长
    pub atlas: Atlas,               // 脑区分割图谱
}

pub struct BrainEdge {
    pub source: usize,              // 源节点索引
    pub target: usize,              // 目标节点索引
    pub weight: f64,                // 连接权重（连接强度）
    pub metric: ConnectivityMetric, // 连接度量方法
    pub frequency_band: FrequencyBand, // 频带
}
```

#### 3.1.2 MincutResult（最小割结果）

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/topology.rs
pub struct MincutResult {
    pub cut_value: f64,             // 割的值（跨越割的边权重和）
    pub partition_a: Vec<usize>,    // 分区 A 的节点索引
    pub partition_b: Vec<usize>,    // 分区 B 的节点索引
    pub cut_edges: Vec<(usize, usize, f64)>, // 被割的边
    pub timestamp: f64,             // 对应时间戳
}

impl MincutResult {
    pub fn balance_ratio(&self) -> f64 {
        let a = self.partition_a.len() as f64;
        let b = self.partition_b.len() as f64;
        a.min(b) / a.max(b)  // 分区平衡度
    }
    
    pub fn num_cut_edges(&self) -> usize {
        self.cut_edges.len()
    }
}
```

#### 3.1.3 MultiChannelTimeSeries（多通道时间序列）

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/signal.rs
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,        // data[channel][sample]
    pub sample_rate_hz: f64,        // 采样率
    pub num_channels: usize,        // 通道数
    pub num_samples: usize,         // 每通道样本数
    pub timestamp_start: f64,       // 起始时间戳
}
```

#### 3.1.4 NeuralEmbedding（神经嵌入）

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/embedding.rs
pub struct NeuralEmbedding {
    pub vector: Vec<f64>,           // 嵌入向量
    pub dimension: usize,           // 维度
    pub timestamp: f64,             // 时间戳
    pub metadata: EmbeddingMetadata,
}

impl NeuralEmbedding {
    pub fn norm(&self) -> f64 {
        self.vector.iter().map(|x| x * x).sum::<f64>().sqrt()
    }
    
    pub fn cosine_similarity(&self, other: &NeuralEmbedding) -> Result<f64>;
    pub fn euclidean_distance(&self, other: &NeuralEmbedding) -> Result<f64>;
}
```

### 3.2 关键算法实现

#### 3.2.1 Stoer-Wagner 全局最小割算法

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/src/stoer_wagner.rs

/// 时间复杂度: O(V^3)
/// 算法步骤:
/// 1. 构建邻接矩阵
/// 2. 执行 n-1 个"最小割阶段"
/// 3. 每个阶段: 贪心增长集合 A，添加最紧密连接的顶点
/// 4. 记录每个阶段的割值，保留最小值
/// 5. 合并最后两个顶点，继续下一阶段

pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult> {
    let n = graph.num_nodes;
    let adj = graph.adjacency_matrix();
    let mut w: Vec<Vec<f64>> = adj;  // 可变的权重矩阵
    let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();
    let mut active: Vec<bool> = vec![true; n];
    
    let mut best_cut_value = f64::INFINITY;
    let mut best_partition: Vec<usize> = Vec::new();
    
    for _ in 0..(n - 1) {
        let phase_result = minimum_cut_phase(&w, &active, &merged)?;
        
        if phase_result.cut_of_the_phase < best_cut_value {
            best_cut_value = phase_result.cut_of_the_phase;
            best_partition = phase_result.last_merged_group.clone();
        }
        
        merge_vertices(&mut w, &mut merged, &mut active, 
                      phase_result.second_last, phase_result.last);
    }
    
    // 构建最终分区...
}
```

#### 3.2.2 Phase Locking Value (PLV) 连接度量

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/connectivity.rs

/// PLV = |mean(exp(j * (phase_a - phase_b)))|
/// PLV = 1.0 表示完美相位同步
/// PLV ~ 0.0 表示无一致相位关系

pub fn phase_locking_value(
    signal_a: &[f64],
    signal_b: &[f64],
    sample_rate: f64,
    band: FrequencyBand,
) -> f64 {
    let (low, high) = band.range_hz();
    let bp = BandpassFilter::new(2, low, high, sample_rate);
    
    let filtered_a = bp.apply(signal_a);
    let filtered_b = bp.apply(signal_b);
    
    let analytic_a = hilbert_transform(&filtered_a);
    let analytic_b = hilbert_transform(&filtered_b);
    
    // 计算平均相位差
    let mut sum = Complex::new(0.0, 0.0);
    for i in 0..n {
        let phase_a = analytic_a[i].im.atan2(analytic_a[i].re);
        let phase_b = analytic_b[i].im.atan2(analytic_b[i].re);
        let diff = phase_a - phase_b;
        sum += Complex::new(diff.cos(), diff.sin());
    }
    
    (sum / n as f64).norm()
}
```

#### 3.2.3 全对连接矩阵计算（优化版）

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/connectivity.rs

/// 优化策略: 预计算所有通道的解析信号/幅度包络
/// 避免重复 FFT/Hilbert 计算: N 通道每通道变换 1 次而非 (N-1) 次

pub fn compute_all_pairs(
    data: &MultiChannelTimeSeries,
    metric: ConnectivityMetric,
    band: FrequencyBand,
) -> Vec<Vec<f64>> {
    let nc = data.num_channels;
    let mut matrix = vec![vec![0.0; nc]; nc];
    
    match metric {
        ConnectivityMetric::Plv => {
            // 预计算所有通道的解析信号
            let analytic_signals: Vec<Vec<Complex<f64>>> = data
                .data
                .iter()
                .map(|ch| {
                    let filtered = bp.apply(ch);
                    hilbert_transform(&filtered)
                })
                .collect();
            
            // 计算上三角矩阵
            for i in 0..nc {
                matrix[i][i] = 1.0;  // 自连接为 1
                for j in (i + 1)..nc {
                    let plv = compute_plv_from_analytic(
                        &analytic_signals[i], 
                        &analytic_signals[j]
                    );
                    matrix[i][j] = plv;
                    matrix[j][i] = plv;  // 对称
                }
            }
        }
        // ...
    }
    
    matrix
}
```

#### 3.2.4 Normalized Cut（谱聚类）

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/src/normalized.rs

/// Ncut(A, B) = cut(A,B) / vol(A) + cut(A,B) / vol(B)
/// 使用 Fiedler 向量（拉普拉斯矩阵第二小特征值对应的特征向量）

pub fn normalized_cut(graph: &BrainGraph) -> Result<MincutResult> {
    let (_fiedler_value, fiedler_vec) = fiedler_decomposition(graph)?;
    
    // 按 Fiedler 值排序节点
    let mut sorted_indices: Vec<usize> = (0..n).collect();
    sorted_indices.sort_by(|&a, &b| {
        fiedler_vec[a].partial_cmp(&fiedler_vec[b]).unwrap()
    });
    
    // 扫描阈值寻找最优 Ncut
    let mut best_ncut = f64::INFINITY;
    let mut best_split = 1usize;
    
    for split in 0..(n - 1) {
        // 增量更新割值和体积
        // ...
        let ncut = cut_val / vol_a + cut_val / vol_b;
        if ncut < best_ncut {
            best_ncut = ncut;
            best_split = split + 1;
        }
    }
    
    // 构建最终分区
}
```

#### 3.2.5 Fiedler 向量计算（幂迭代）

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/src/spectral_cut.rs

/// 使用位移逆迭代计算 Fiedler 向量
/// 不依赖 LAPACK，纯 Rust 实现

pub fn fiedler_decomposition(graph: &BrainGraph) -> Result<(f64, Vec<f64>)> {
    // 构建拉普拉斯矩阵: L = D - A
    let mut laplacian = vec![vec![0.0; n]; n];
    for i in 0..n {
        let degree: f64 = adj[i].iter().sum();
        laplacian[i][i] = degree;
        for j in 0..n {
            laplacian[i][j] -= adj[i][j];
        }
    }
    
    // 找到最大特征值用于位移
    let lambda_max = largest_eigenvalue(&laplacian, n, 200);
    let shift = lambda_max + 0.01;
    
    // 幂迭代（在位移矩阵上）
    // 去除常数特征向量分量
    let ones: Vec<f64> = vec![1.0 / (n as f64).sqrt(); n];
    let mut v: Vec<f64> = (0..n).map(|i| (i as f64 + 1.0).sin()).collect();
    deflate(&mut v, &ones);  // 正交化
    normalize(&mut v);
    
    for _ in 0..max_iter {
        // w = (shift * I - L) * v
        let mut w = vec![0.0; n];
        for i in 0..n {
            let mut lv = 0.0;
            for j in 0..n {
                lv += laplacian[i][j] * v[j];
            }
            w[i] = shift * v[i] - lv;
        }
        
        deflate(&mut w, &ones);
        let eigenvalue = dot(&w, &v);
        normalize(&mut w);
        v = w;
        
        if (eigenvalue - prev_eigenvalue).abs() < 1e-12 {
            break;
        }
    }
    
    let fiedler_value = shift - prev_eigenvalue;
    Ok((fiedler_value, v))
}
```

### 3.3 模拟传感器实现

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/simulator.rs

pub struct SimulatedSensorArray {
    num_channels: usize,           // 4-256
    sample_rate_hz: f64,          // 100-10000 Hz
    noise_density_ft: f64,        // 噪声密度 fT/sqrt(Hz)
    oscillations: Vec<OscillationComponent>, // 背景振荡
    pending_events: Vec<SensorEvent>, // 待注入事件
    sample_counter: u64,
    rng: rand::rngs::ThreadRng,
}

impl SimulatedSensorArray {
    /// 注入 alpha 节律 (~10 Hz)
    pub fn inject_alpha(&mut self, amplitude_ft: f64) {
        self.oscillations.push(OscillationComponent {
            frequency_hz: 10.0,
            amplitude_ft,
        });
    }
    
    /// 生成单通道样本
    fn generate_channel(&mut self, channel_idx: usize, num_samples: usize) -> Vec<f64> {
        // Box-Muller 变换生成高斯噪声
        // 叠加振荡分量
        // 应用待处理事件
    }
}

impl SensorSource for SimulatedSensorArray {
    fn read_chunk(&mut self, num_samples: usize) -> Result<MultiChannelTimeSeries> {
        // 生成所有通道数据
        // 更新时间戳计数器
    }
}
```

### 3.4 预处理 Pipeline

```rust
// File: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/preprocessing.rs

pub struct PreprocessingPipeline {
    stages: Vec<PipelineStage>,
    sample_rate: f64,
}

enum PipelineStage {
    Notch(NotchFilter),       // 陷波滤波（去除工频干扰）
    Bandpass(BandpassFilter), // 带通滤波
    ArtifactRejection,        // 伪迹去除
}

impl PreprocessingPipeline {
    /// 默认 pipeline: 50Hz 陷波 + 1-200Hz 带通 + 伪迹去除
    pub fn default_pipeline(sample_rate: f64) -> Self {
        let mut pipeline = Self::new(sample_rate);
        pipeline.add_notch(50.0, 2.0);
        pipeline.add_bandpass(1.0, 200.0, 4);
        pipeline.add_artifact_rejection();
        pipeline
    }
    
    pub fn process(&self, data: &MultiChannelTimeSeries) -> Result<MultiChannelTimeSeries> {
        // 顺序应用所有阶段
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图

```
integration.rs
├── ruv-neural-core (核心类型)
│   ├── src/lib.rs              # 类型重导出
│   ├── src/graph.rs            # BrainGraph, BrainEdge, ConnectivityMetric
│   ├── src/topology.rs         # MincutResult, MultiPartition
│   ├── src/signal.rs           # MultiChannelTimeSeries, FrequencyBand
│   ├── src/embedding.rs        # NeuralEmbedding
│   ├── src/traits.rs           # SensorSource, SignalProcessor, etc.
│   ├── src/brain.rs            # Atlas, BrainRegion
│   └── src/error.rs            # RuvNeuralError, Result
├── ruv-neural-sensor (传感器)
│   └── src/simulator.rs        # SimulatedSensorArray
├── ruv-neural-signal (信号处理)
│   ├── src/lib.rs              # 模块重导出
│   ├── src/connectivity.rs     # compute_all_pairs, ConnectivityMetric
│   └── src/preprocessing.rs    # PreprocessingPipeline
├── ruv-neural-mincut (最小割算法)
│   ├── src/lib.rs              # 算法重导出
│   ├── src/stoer_wagner.rs     # stoer_wagner_mincut
│   ├── src/normalized.rs       # normalized_cut
│   ├── src/multiway.rs         # multiway_cut
│   └── src/spectral_cut.rs     # spectral_bisection
├── ruv-neural-embed (嵌入生成)
│   └── src/lib.rs              # NeuralEmbedding 重导出
└── ruv-neural-decoder (解码器)
    └── src/lib.rs              # KnnDecoder, ThresholdDecoder, etc.
```

### 4.2 关键代码路径

| 功能 | 入口点 | 实现文件 |
|-----|-------|---------|
| **Stoer-Wagner 最小割** | `ruv_neural_mincut::stoer_wagner_mincut()` | `ruv-neural-mincut/src/stoer_wagner.rs:20` |
| **Normalized Cut** | `ruv_neural_mincut::normalized_cut()` | `ruv-neural-mincut/src/normalized.rs:29` |
| **Multiway Cut** | `ruv_neural_mincut::multiway_cut()` | `ruv-neural-mincut/src/multiway.rs:23` |
| **Spectral Bisection** | `ruv_neural_mincut::spectral_bisection()` | `ruv-neural-mincut/src/spectral_cut.rs:110` |
| **Fiedler 向量** | `fiedler_decomposition()` | `ruv-neural-mincut/src/spectral_cut.rs:20` |
| **PLV 计算** | `compute_all_pairs()` | `ruv-neural-signal/src/connectivity.rs:296` |
| **模拟传感器** | `SimulatedSensorArray::new()` | `ruv-neural-sensor/src/simulator.rs:89` |
| **预处理 Pipeline** | `PreprocessingPipeline::new()` | `ruv-neural-signal/src/preprocessing.rs:41` |

### 4.3 测试中的关键断言模式

```rust
// 1. 分区覆盖性断言
assert_eq!(
    result.partition_a.len() + result.partition_b.len(),
    16,
    "Partitions must cover all 16 nodes"
);

// 2. 割值合理性断言
assert!(result.cut_value > 0.0, "Cut value must be positive");
assert!(result.cut_value <= 0.2, "Expected cut near the weak edge");

// 3. 非空性断言
assert!(!result.partition_a.is_empty() && !result.partition_b.is_empty());

// 4. 平衡度断言（隐含）
let balance = result.balance_ratio();  // min(|A|,|B|) / max(|A|,|B|)

// 5. Serde 往返断言
let json = serde_json::to_string(&graph).unwrap();
let back: BrainGraph = serde_json::from_str(&json).unwrap();
assert_eq!(back.num_nodes, graph.num_nodes);
```

---

## 5. 依赖与外部交互

### 5.1 Workspace 依赖

```toml
# File: rust-port/wifi-densepose-rs/crates/ruv-neural/Cargo.toml
[workspace.dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
ndarray = { version = "0.15", features = ["serde"] }
num-complex = "0.4"
rustfft = "6.1"
petgraph = "0.6"
tokio = { version = "1.35", features = ["full"] }
rand = "0.8"
```

### 5.2 内部 Crate 依赖

| Crate | 被测试功能 | 测试中使用的方法 |
|-------|-----------|----------------|
| `ruv-neural-core` | 核心类型 | `BrainGraph`, `BrainEdge`, `MincutResult`, `FrequencyBand`, `Atlas` |
| `ruv-neural-sensor` | 模拟传感器 | `SimulatedSensorArray::new()`, `inject_alpha()`, `read_chunk()` |
| `ruv-neural-signal` | 连接矩阵 | `compute_all_pairs()`, `PreprocessingPipeline::new()` |
| `ruv-neural-mincut` | 割算法 | `stoer_wagner_mincut()`, `normalized_cut()`, `multiway_cut()`, `spectral_bisection()` |
| `ruv-neural-embed` | 嵌入 | `NeuralEmbedding::new()`, `zeros()` |
| `ruv-neural-decoder` | 解码器类型 | 编译时类型检查 |

### 5.3 外部系统交互

该集成测试**不依赖**外部系统：
- 无网络 I/O
- 无文件系统 I/O（除 serde 测试使用内存缓冲区）
- 无硬件依赖（使用模拟传感器）
- 无数据库依赖

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险类别 | 描述 | 严重程度 |
|---------|------|---------|
| **数值稳定性** | Fiedler 向量计算使用幂迭代，对小图收敛快但对大图可能收敛慢 | 中 |
| **算法复杂度** | Stoer-Wagner O(V^3) 对大规模脑图（>1000 节点）可能过慢 | 中 |
| **内存使用** | 邻接矩阵存储为 dense Vec<Vec<f64>>，空间复杂度 O(V^2) | 中 |
| **阈值硬编码** | `connectivity_matrix_from_signals` 测试中 PLV 阈值 0.99 可能过于严格 | 低 |
| **随机性依赖** | `simulator_with_alpha_injection` 依赖随机噪声产生方差 | 低 |

### 6.2 边界条件

| 边界场景 | 当前行为 | 测试覆盖 |
|---------|---------|---------|
| 空图 (num_nodes=0) | `stoer_wagner_mincut` 返回错误 | 未直接测试 |
| 单节点图 | 返回错误 "requires at least 2 nodes" | 已测试 (`test_stoer_wagner_single_node`) |
| 无边图 | 割值为 0，分区覆盖所有节点 | 已测试 (`full_pipeline_simulate_to_mincut`) |
| 完全图 K_n | 割值为 n-1 | 已测试 (`test_stoer_wagner_complete_kn`) |
| 空嵌入向量 | `NeuralEmbedding::new` 返回错误 | 已测试 (`empty_embedding_is_rejected`) |
| 零范数嵌入 | `norm()` 返回 0.0 | 已测试 (`zero_embedding_has_zero_norm`) |

### 6.3 改进建议

#### 6.3.1 性能优化

```rust
// 建议: 对大规模图使用稀疏邻接表而非密集矩阵
pub struct SparseBrainGraph {
    adjacency_list: Vec<Vec<(usize, f64)>>,  // (neighbor, weight)
}

// 建议: 使用更高效的 mincut 算法（如 Karger-Stein 对近似解）
pub fn karger_stein_mincut(graph: &BrainGraph, trials: usize) -> Result<MincutResult>;
```

#### 6.3.2 测试增强

```rust
// 建议: 添加性能基准测试
#[test]
fn mincut_performance_large_graph() {
    let graph = generate_random_graph(1000, 0.1);
    let start = Instant::now();
    let result = stoer_wagner_mincut(&graph).unwrap();
    let elapsed = start.elapsed();
    assert!(elapsed < Duration::from_secs(10), "Mincut too slow for 1000 nodes");
}

// 建议: 添加数值稳定性测试
#[test]
fn plv_numerical_stability() {
    let signal_a = vec![1e-15; 1000];  // 极小值
    let signal_b = vec![1e-15; 1000];
    let plv = phase_locking_value(&signal_a, &signal_b, 1000.0, FrequencyBand::Alpha);
    assert!(plv.is_finite(), "PLV should not be NaN or Inf");
}
```

#### 6.3.3 错误处理改进

```rust
// 建议: 更详细的错误类型
#[derive(Error, Debug)]
pub enum MincutError {
    #[error("Graph too large for exact algorithm: {nodes} nodes > {max}")]
    GraphTooLarge { nodes: usize, max: usize },
    
    #[error("Numerical instability detected in iteration {iteration}")]
    NumericalInstability { iteration: usize },
}
```

#### 6.3.4 API 改进

```rust
// 建议: 添加异步 pipeline 支持
pub async fn pipeline_async(
    sensor: &mut dyn SensorSource,
    processor: &dyn SignalProcessor,
    graph_constructor: &dyn GraphConstructor,
    analyzer: &dyn TopologyAnalyzer,
) -> Result<MincutResult>;

// 建议: 添加流式处理支持
pub struct StreamingPipeline {
    window_size: usize,
    overlap: usize,
}
```

### 6.4 测试覆盖率缺口

| 缺口 | 建议 |
|-----|-----|
| 无并发测试 | 添加多线程 `SensorSource` 实现测试 |
| 无内存压力测试 | 添加大内存数据集测试 |
| 无边界值测试 | 添加 f64::MAX, f64::MIN 输入测试 |
| 无模糊测试 | 使用 `proptest` 生成随机图测试 |
| 无 WASM 兼容性测试 | 添加 `wasm32-unknown-unknown` 目标编译测试 |

---

## 7. 总结

`integration.rs` 是 rUv Neural 工作空间的**关键集成验证点**，它确保：

1. **跨 crate 类型一致性** - 所有 crate 共享兼容的数据表示
2. **算法正确性** - 图论算法（mincut、谱聚类）产生合理输出
3. **Pipeline 完整性** - 从原始传感器数据到拓扑分析的端到端流程可行
4. **Trait 对象安全性** - 核心抽象可在运行时动态分发

该测试套件使用**合成数据**验证系统，不依赖真实神经记录设备，适合 CI/CD 环境。对于生产部署，建议补充真实数据集测试和性能基准测试。
