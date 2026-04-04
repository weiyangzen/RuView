# ruv-neural/tests 目录研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/ruv-neural/tests/integration.rs`  
**研究范围**: 集成测试代码及其依赖的 crates 生态系统  
**执行器**: kimi (k2p5)  
**日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`ruv-neural/tests` 目录包含 **workspace-level 集成测试**，负责验证整个 `ruv-neural` crate 生态系统的正确性和一致性。这是 Rust 项目中 `tests/` 目录的标准用法——与单元测试不同，集成测试验证多个 crate 组合后的行为。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **跨 Crate 兼容性验证** | 确保 core/sensor/signal/mincut/embed/decoder 等 crate 之间的类型和 trait 兼容 |
| **完整流水线测试** | 验证 `simulate -> preprocess -> graph -> mincut -> embed -> decode` 端到端流程 |
| **序列化一致性** | 测试 JSON/RVF 格式在各 crate 间的序列化/反序列化一致性 |
| **Trait 对象安全性** | 验证核心 trait 可作为 `dyn Trait` 使用（对象安全） |

### 1.3 测试门控机制

```rust
#![cfg(feature = "integration")]
```

集成测试通过 `integration` feature 控制，仅在显式启用时运行。这避免了默认情况下因依赖未构建的 crate 而导致的编译失败。

---

## 2. 功能点目的

### 2.1 测试分类概览

| 测试编号 | 测试名称 | 目的 | 涉及 Crates |
|----------|----------|------|-------------|
| 1 | `core_types_are_send_and_sync` | 验证核心类型可安全跨线程传递 | core |
| 2 | `core_enums_roundtrip_serde` | 验证枚举类型的序列化一致性 | core |
| 3 | `simulator_produces_valid_multichannel_data` | 验证模拟传感器数据格式正确 | sensor, core |
| 4 | `simulator_with_alpha_injection` | 验证 alpha 节律注入产生非零方差 | sensor |
| 5 | `preprocessing_pipeline_processes_channel_data` | 验证预处理流水线身份映射 | signal |
| 6 | `connectivity_matrix_from_signals` | 验证 PLV 连接矩阵计算正确 | signal, core |
| 7 | `brain_graph_construction_and_mincut` | 验证图构建和 Stoer-Wagner 算法 | core, mincut |
| 8 | `normalized_cut_produces_valid_partition` | 验证归一化切割算法 | mincut |
| 9 | `neural_embedding_creation_and_serialization` | 验证嵌入创建和序列化 | embed, core |
| 10 | `zero_embedding_has_zero_norm` | 验证零向量嵌入范数为零 | embed |
| 11 | `empty_embedding_is_rejected` | 验证空嵌入被拒绝 | embed |
| 12 | `decoder_types_exist_and_are_constructible` | 验证解码器类型可构造 | decoder |
| 13 | `core_traits_are_object_safe` | 验证核心 trait 对象安全 | core |
| 14 | `full_pipeline_simulate_to_mincut` | 验证完整端到端流水线 | sensor, signal, core, mincut, embed |
| 15 | `brain_graph_serde_roundtrip` | 验证 BrainGraph JSON 序列化 | core |
| 16 | `multiway_cut_produces_valid_partitions` | 验证多路切割算法 | mincut |
| 17 | `spectral_bisection_produces_valid_split` | 验证谱二分算法 | mincut |

### 2.2 关键功能验证点

#### 2.2.1 传感器模拟 (`simulator`)

- **数据生成**: `SimulatedSensorArray::new(num_channels, sample_rate_hz)` 生成合成神经磁场数据
- **节律注入**: `inject_alpha(amplitude_ft)` 注入 ~10 Hz 的 alpha 节律
- **事件注入**: 支持 Spike、OscillationBurst、DcShift 等事件类型

#### 2.2.2 信号处理 (`signal`)

- **连接性计算**: `compute_all_pairs()` 使用 PLV (Phase Locking Value) 或 AEC (Amplitude Envelope Correlation)
- **预处理流水线**: `PreprocessingPipeline` 支持 notch、bandpass、artifact rejection 阶段

#### 2.2.3 图算法 (`mincut`)

| 算法 | 函数 | 时间复杂度 | 用途 |
|------|------|------------|------|
| Stoer-Wagner | `stoer_wagner_mincut()` | O(V³) | 全局最小割 |
| Normalized Cut | `normalized_cut()` | O(V³) | 谱聚类分割 |
| Multiway Cut | `multiway_cut(k)` | O(k·V³) | K 模块检测 |
| Spectral Bisection | `spectral_bisection()` | O(V³) | 谱二分 |

#### 2.2.4 嵌入生成 (`embed`)

- **NeuralEmbedding**: 包含向量、维度、时间戳、元数据
- **方法**: `new()`, `zeros()`, `norm()`, `cosine_similarity()`, `euclidean_distance()`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 BrainGraph (核心图结构)

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/graph.rs
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,           // Unix 时间戳
    pub window_duration_s: f64,   // 分析窗口持续时间
    pub atlas: Atlas,             // 脑区分割图谱
}

pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,      // PLV, Coherence, 等
    pub frequency_band: FrequencyBand,   // Alpha, Beta, 等
}
```

#### 3.1.2 MincutResult (切割结果)

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/topology.rs
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}

impl MincutResult {
    pub fn balance_ratio(&self) -> f64 {
        let a = self.partition_a.len() as f64;
        let b = self.partition_b.len() as f64;
        a.min(b) / a.max(b)
    }
}
```

#### 3.1.3 NeuralEmbedding (神经嵌入)

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/embedding.rs
pub struct NeuralEmbedding {
    pub vector: Vec<f64>,
    pub dimension: usize,
    pub timestamp: f64,
    pub metadata: EmbeddingMetadata,
}

pub struct EmbeddingMetadata {
    pub subject_id: Option<String>,
    pub session_id: Option<String>,
    pub cognitive_state: Option<CognitiveState>,
    pub source_atlas: Atlas,
    pub embedding_method: String,
}
```

### 3.2 关键流程

#### 3.2.1 完整流水线流程 (`full_pipeline_simulate_to_mincut`)

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  SimulatedSensor│────▶│  compute_all_    │────▶│  BrainGraph     │
│  Array (16ch)   │     │  pairs (PLV)     │     │  construction   │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                                                          ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  NeuralEmbedding│◀────│  Feature vector  │◀────│  stoer_wagner_  │
│  (topology)     │     │  extraction      │     │  mincut         │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

**代码路径**: `integration.rs:335-399`

关键步骤：
1. 模拟 16 通道、1000 Hz、1 秒数据，注入 alpha 节律
2. 计算 PLV 连接矩阵 (16×16)
3. 应用阈值 (0.3) 构建 BrainGraph
4. 运行 Stoer-Wagner 最小割算法
5. 从结果提取特征向量创建嵌入

#### 3.2.2 Stoer-Wagner 算法实现

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/src/stoer_wagner.rs
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult> {
    let n = graph.num_nodes;
    let adj = graph.adjacency_matrix();
    let mut w: Vec<Vec<f64>> = adj;  // 可变的邻接矩阵（用于合并）
    let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();
    let mut active: Vec<bool> = vec![true; n];
    
    let mut best_cut_value = f64::INFINITY;
    let mut best_partition: Vec<usize> = Vec::new();
    
    // 执行 n-1 个 phase
    for _ in 0..(n - 1) {
        let phase_result = minimum_cut_phase(&w, &active, &merged)?;
        
        if phase_result.cut_of_the_phase < best_cut_value {
            best_cut_value = phase_result.cut_of_the_phase;
            best_partition = phase_result.last_merged_group.clone();
        }
        
        // 合并最后两个顶点
        merge_vertices(&mut w, &mut merged, &mut active, 
                      phase_result.second_last, phase_result.last);
    }
    
    // 构建最终分区...
}
```

#### 3.2.3 连接性计算 (PLV)

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/connectivity.rs
pub fn phase_locking_value(
    signal_a: &[f64],
    signal_b: &[f64],
    sample_rate: f64,
    band: FrequencyBand,
) -> f64 {
    let (low, high) = band.range_hz();
    let bp = BandpassFilter::new(2, low, high, sample_rate);
    
    let filtered_a = bp.apply(&signal_a[..n]);
    let filtered_b = bp.apply(&signal_b[..n]);
    
    let analytic_a = hilbert_transform(&filtered_a);
    let analytic_b = hilbert_transform(&filtered_b);
    
    // PLV = |mean(exp(j * (phase_a - phase_b)))|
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

### 3.3 核心 Trait 定义

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/traits.rs

/// 传感器数据源 trait
pub trait SensorSource {
    fn sensor_type(&self) -> SensorType;
    fn num_channels(&self) -> usize;
    fn sample_rate_hz(&self) -> f64;
    fn read_chunk(&mut self, num_samples: usize) -> Result<MultiChannelTimeSeries>;
}

/// 信号处理器 trait
pub trait SignalProcessor {
    fn process(&self, input: &MultiChannelTimeSeries) -> Result<MultiChannelTimeSeries>;
}

/// 图构造器 trait
pub trait GraphConstructor {
    fn construct(&self, signals: &MultiChannelTimeSeries) -> Result<BrainGraph>;
}

/// 拓扑分析器 trait
pub trait TopologyAnalyzer {
    fn analyze(&self, graph: &BrainGraph) -> Result<TopologyMetrics>;
    fn mincut(&self, graph: &BrainGraph) -> Result<MincutResult>;
}

/// 嵌入生成器 trait
pub trait EmbeddingGenerator {
    fn embed(&self, graph: &BrainGraph) -> Result<NeuralEmbedding>;
    fn embedding_dim(&self) -> usize;
}

/// 状态解码器 trait
pub trait StateDecoder {
    fn decode(&self, embedding: &NeuralEmbedding) -> Result<CognitiveState>;
    fn decode_with_confidence(&self, embedding: &NeuralEmbedding) 
        -> Result<(CognitiveState, f64)>;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件

| 文件 | 行数 | 描述 |
|------|------|------|
| `tests/integration.rs` | 558 | 集成测试主文件，包含 17 个测试函数 |

### 4.2 依赖 Crate 源码

#### Core Crate (基础类型)

| 文件 | 描述 |
|------|------|
| `ruv-neural-core/src/lib.rs` | 模块导出和单元测试 (646 行) |
| `ruv-neural-core/src/graph.rs` | BrainGraph, BrainEdge, ConnectivityMetric (171 行) |
| `ruv-neural-core/src/topology.rs` | MincutResult, MultiPartition, CognitiveState (110 行) |
| `ruv-neural-core/src/signal.rs` | MultiChannelTimeSeries, FrequencyBand (157 行) |
| `ruv-neural-core/src/embedding.rs` | NeuralEmbedding, EmbeddingMetadata (126 行) |
| `ruv-neural-core/src/traits.rs` | 核心 trait 定义 (93 行) |
| `ruv-neural-core/src/error.rs` | RuvNeuralError, Result (46 行) |

#### Sensor Crate (传感器)

| 文件 | 描述 |
|------|------|
| `ruv-neural-sensor/src/lib.rs` | 模块组织和单元测试 (261 行) |
| `ruv-neural-sensor/src/simulator.rs` | SimulatedSensorArray 实现 (270 行) |

#### Signal Crate (信号处理)

| 文件 | 描述 |
|------|------|
| `ruv-neural-signal/src/lib.rs` | 模块导出 (31 行) |
| `ruv-neural-signal/src/connectivity.rs` | PLV, Coherence, AEC 计算 (523 行) |
| `ruv-neural-signal/src/preprocessing.rs` | PreprocessingPipeline (252 行) |

#### Mincut Crate (图切割)

| 文件 | 描述 |
|------|------|
| `ruv-neural-mincut/src/lib.rs` | 模块导出 (39 行) |
| `ruv-neural-mincut/src/stoer_wagner.rs` | Stoer-Wagner 算法 (361 行) |
| `ruv-neural-mincut/src/normalized.rs` | Normalized Cut 实现 (267 行) |
| `ruv-neural-mincut/src/multiway.rs` | Multiway Cut 实现 (370 行) |
| `ruv-neural-mincut/src/spectral_cut.rs` | Spectral Bisection, Cheeger 常数 (446 行) |

#### Embed Crate (嵌入)

| 文件 | 描述 |
|------|------|
| `ruv-neural-embed/src/lib.rs` | 模块导出 (102 行) |
| `ruv-neural-embed/src/topology_embed.rs` | TopologyEmbedder 实现 (491 行) |

#### Decoder Crate (解码器)

| 文件 | 描述 |
|------|------|
| `ruv-neural-decoder/src/lib.rs` | 模块导出 (23 行) |

### 4.3 配置文件

| 文件 | 描述 |
|------|------|
| `Cargo.toml` | Workspace 定义，包含 12 个 member crates |
| `ruv-neural-core/Cargo.toml` | Core crate 配置，零内部依赖 |
| `ruv-neural-sensor/Cargo.toml` | Sensor crate，依赖 core |
| `ruv-neural-signal/Cargo.toml` | Signal crate，依赖 core, ndarray, rustfft |
| `ruv-neural-mincut/Cargo.toml` | Mincut crate，依赖 core, petgraph, ndarray |
| `ruv-neural-embed/Cargo.toml` | Embed crate，依赖 core, ndarray |
| `ruv-neural-decoder/Cargo.toml` | Decoder crate，依赖 core |

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖图

```
                    ┌─────────────────┐
                    │  ruv-neural-core │ ◄──── 零内部依赖（基础层）
                    │  (核心类型/Traits)│
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ ruv-neural-   │   │ ruv-neural-   │   │ ruv-neural-   │
│ sensor        │   │ signal        │   │ graph         │
│ (传感器采集)   │   │ (信号处理)     │   │ (图构造)       │
└───────┬───────┘   └───────┬───────┘   └───────────────┘
        │                   │
        │                   ▼
        │           ┌───────────────┐
        │           │ ruv-neural-   │
        │           │ mincut        │
        │           │ (图切割算法)   │
        │           └───────┬───────┘
        │                   │
        │                   ▼
        │           ┌───────────────┐
        │           │ ruv-neural-   │
        │           │ embed         │
        │           │ (嵌入生成)     │
        │           └───────┬───────┘
        │                   │
        │                   ▼
        │           ┌───────────────┐
        │           │ ruv-neural-   │
        └──────────►│ decoder       │
                    │ (状态解码)     │
                    └───────────────┘
```

### 5.2 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `serde` | 序列化/反序列化 | 1.0 (workspace) |
| `serde_json` | JSON 格式支持 | 1.0 (workspace) |
| `ndarray` | N 维数组操作 | 0.15 (workspace) |
| `rustfft` | FFT 实现 | 6.1 (workspace) |
| `num-complex` | 复数运算 | 0.4 (workspace) |
| `num-traits` | 数值 trait | 0.2 (workspace) |
| `petgraph` | 图算法支持 | 0.6 (workspace) |
| `rand` | 随机数生成 | 0.8 (workspace) |
| `thiserror` | 错误处理 | 1.0 (workspace) |
| `tracing` | 日志/追踪 | 0.1 (workspace) |

### 5.3 测试依赖

| Crate | 用途 |
|-------|------|
| `approx` | 浮点数近似比较 |
| `criterion` | 基准测试框架 |
| `proptest` | 属性测试 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 算法复杂度风险

| 算法 | 复杂度 | 风险描述 |
|------|--------|----------|
| Stoer-Wagner | O(V³) | 当节点数 > 1000 时性能急剧下降 |
| Spectral Cut | O(V³) | 幂迭代可能不收敛 |
| Fiedler 分解 | O(V³) | 稠密矩阵操作内存开销大 |

**缓解措施**: 代码中已实现小图枚举 (n ≤ 16) 和谱近似 (n > 16) 的切换逻辑。

#### 6.1.2 数值稳定性风险

```rust
// connectivity.rs:163
let coh = if denom > 1e-30 {
    sab[k].norm_sqr() / denom
} else {
    0.0
};
```

- 硬编码的 epsilon 值 (1e-30) 可能在极端输入下失效
- Hilbert 变换对长序列可能产生数值误差累积

#### 6.1.3 测试覆盖盲区

| 盲区 | 描述 |
|------|------|
| 并发测试 | 缺少多线程并发访问测试 |
| 大数据测试 | 缺少 >100 节点的大规模图测试 |
| 边界条件 | 缺少空图、单节点图、完全图测试 |
| 硬件集成 | 仅测试 simulator，未测试 NV diamond/OPM/EEG |

### 6.2 边界条件

#### 6.2.1 输入约束

```rust
// simulator.rs:89-91
let num_channels = num_channels.clamp(4, 256);
let sample_rate_hz = sample_rate_hz.clamp(100.0, 10000.0);
```

- 通道数: 4-256
- 采样率: 100-10000 Hz

#### 6.2.2 图约束

```rust
// stoer_wagner.rs:21-26
if n < 2 {
    return Err(RuvNeuralError::Mincut(
        "Stoer-Wagner requires at least 2 nodes".into(),
    ));
}
```

- 最小节点数: 2
- 边权重必须有限 (非 NaN/Inf)
- 不允许自环边

### 6.3 改进建议

#### 6.3.1 性能优化

1. **稀疏矩阵表示**: 当前使用稠密邻接矩阵 (O(V²))，对于稀疏脑网络应使用 CSR/CSC 格式
2. **并行化**: 
   - `compute_all_pairs()` 中的通道对计算可并行化
   - 多图序列的 mincut 可并行计算
3. **增量计算**: 对于时序图序列，支持增量更新 mincut

#### 6.3.2 测试增强

```rust
// 建议添加的测试
#[test]
fn large_graph_performance() {
    // 测试 1000 节点图的性能边界
}

#[test]
fn concurrent_sensor_reads() {
    // 测试多线程并发读取传感器
}

#[test]
fn roundtrip_rvf_format() {
    // 测试 RVF 二进制格式序列化
}
```

#### 6.3.3 错误处理改进

1. **精细化错误类型**: 当前 `RuvNeuralError::Mincut(String)` 过于笼统，应细分为：
   - `MincutEmptyGraph`
   - `MincutDisconnectedGraph`
   - `MincutNumericalError`

2. **输入验证**: 在 `BrainGraph::validate()` 中增加更多检查：
   - 边权重范围检查
   - 重复边检测
   - 连通性检查

#### 6.3.4 功能扩展

1. **GPU 加速**: 使用 CUDA/OpenCL 加速 FFT 和矩阵运算
2. **流式处理**: 支持在线流式数据处理和增量图更新
3. **更多连接性指标**: 添加格兰杰因果、传递熵等

---

## 7. 附录

### 7.1 测试运行命令

```bash
# 运行所有集成测试（需要启用 integration feature）
cd rust-port/wifi-densepose-rs/crates/ruv-neural
cargo test --features integration

# 运行特定测试
cargo test --features integration full_pipeline_simulate_to_mincut

# 运行单元测试
cargo test --workspace
```

### 7.2 相关文档

- Workspace 根目录: `rust-port/wifi-densepose-rs/crates/ruv-neural/`
- 核心类型定义: `ruv-neural-core/src/`
- 算法实现: `ruv-neural-mincut/src/`
- 信号处理: `ruv-neural-signal/src/`
