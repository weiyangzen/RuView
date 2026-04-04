# pipeline.rs 深度研究文档

## 1. 场景与职责

`pipeline.rs` 是 rUv Neural CLI 的**端到端处理流程命令模块**，实现了从原始传感器数据模拟到认知状态解码的完整神经科学分析管道。该模块整合了信号处理、图构建、拓扑分析、嵌入生成和状态解码等多个子系统，提供一站式的脑网络分析体验。

### 核心职责
- 生成合成多通道神经信号数据
- 应用带通滤波进行信号预处理
- 计算相位锁定值（PLV）构建脑连接图
- 执行最小割分析检测网络模块
- 生成拓扑和谱嵌入
- 解码认知状态
- 提供实时风格的 ASCII 仪表板

### 在系统中的位置
```
[Sensor Simulation] → [Signal Processing] → [Graph Construction] → [Topology Analysis] → [Embedding] → [Decoding]
        ↓                    ↓                      ↓                       ↓                  ↓             ↓
   generate_data()    BandpassFilter       build_plv_graph()      stoer_wagner_      Spectral/      Threshold
                         (1-100 Hz)          (PLV > 0.3)            mincut()        Topology       Decoder
                                                                                  Embedder
```

### 完整数据流
```
Raw Data (channels × samples)
    ↓
Bandpass Filter (Butterworth IIR, 1-100 Hz)
    ↓
PLV Connectivity Matrix
    ↓
BrainGraph (threshold > 0.3)
    ↓
Mincut Analysis + Topology Metrics
    ↓
Neural Embedding (Spectral + Topology)
    ↓
Cognitive State (Rest/Focused/MotorPlanning)
```

## 2. 功能点目的

### 2.1 数据生成（Step 1）
- **函数**：`generate_data(channels, num_samples, sample_rate)`
- **目的**：生成具有真实神经振荡特征的合成数据
- **信号组成**：
  - Alpha 节律：10 Hz，50 fT 幅度
  - Beta 节律：20 Hz，30 fT 幅度
  - Gamma 节律：40 Hz，15 fT 幅度
  - 高斯白噪声：~10 fT/sqrt(Hz)
- **通道间差异**：通过相位偏移模拟空间多样性

**噪声生成算法**（Box-Muller 变换）：
```rust
rng = rng.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
let u1 = (rng >> 11) as f64 / (1u64 << 53) as f64;
let u2 = (rng >> 11) as f64 / (1u64 << 53) as f64;
let gaussian = (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos();
```

### 2.2 信号预处理（Step 2）
- **滤波器**：4 阶 Butterworth 带通滤波器
- **频带**：1-100 Hz（覆盖主要神经振荡）
- **实现**：SOS（Second-Order Sections）形式，零相位（forward-backward）
- **用途**：去除直流偏移和高频噪声

### 2.3 脑图构建（Step 3）
- **算法**：相位锁定值（Phase Locking Value, PLV）
- **频带**：Alpha（8-13 Hz）
- **阈值**：PLV > 0.3 保留为边
- **复杂度**：O(n²) 通道对计算

**PLV 计算**：
```rust
plv = |mean(exp(j * (phase_a - phase_b)))|
```

### 2.4 拓扑分析（Step 4）
- **最小割**：Stoer-Wagner 全局最小割
- **输出**：割值、平衡比率、分区信息

### 2.5 嵌入生成（Step 5）
- **拓扑嵌入**（TopologyEmbedder）：
  - 全局效率、局部效率
  - 图熵、Fiedler 值估计
  - 聚类系数、连通分量数
  - 度统计（均值、标准差、最大/最小）

- **谱嵌入**（SpectralEmbedder）：
  - 维度：min(channels, 8, max(2, channels))
  - 方法：归一化拉普拉斯特征向量
  - 输出：每特征向量的均值、标准差、最小、最大

### 2.6 认知状态解码（Step 6）
- **解码器**：ThresholdDecoder（基于阈值的规则分类器）
- **支持状态**：
  - Rest（静息）
  - Focused（专注）
  - MotorPlanning（运动规划）

**默认阈值配置**：
| 状态 | Mincut | Modularity | Efficiency | Entropy |
|------|--------|------------|------------|---------|
| Rest | 0-5 | 0.2-0.6 | 0.1-0.4 | 1.0-3.0 |
| Focused | 3-15 | 0.4-0.8 | 0.3-0.7 | 2.0-4.0 |
| MotorPlanning | 2-10 | 0.3-0.7 | 0.2-0.6 | 1.5-3.5 |

### 2.7 仪表板显示（可选）
- **触发**：`--dashboard` 标志
- **内容**：
  - 信号 sparkline（前 6 通道，50 采样点）
  - 图统计（节点数、边数）
  - 最小割信息
  - 模块度和熵

**Sparkline 字符映射**：
```rust
const SPARKLINE: &[char] = &['▁', '▂', '▃', '▄', '▅', '▆', '▇', '█'];
```

## 3. 具体技术实现

### 3.1 主入口函数

```rust
pub fn run(
    channels: usize,
    duration: f64,
    dashboard: bool,
) -> Result<(), Box<dyn std::error::Error>>
```

**执行流程**：
```rust
let sample_rate = 1000.0;
let num_samples = (duration * sample_rate) as usize;

// Step 1: 生成数据
let raw_data = generate_data(channels, num_samples, sample_rate);
let ts = MultiChannelTimeSeries::new(raw_data.clone(), sample_rate, 0.0)?;

// Step 2: 滤波
let filter = BandpassFilter::new(4, 1.0, 100.0, sample_rate);
let filtered: Vec<Vec<f64>> = raw_data.iter()
    .map(|ch| filter.process(ch))
    .collect();

// Step 3: 构建 PLV 图
let graph = build_plv_graph(&filtered, sample_rate);

// Step 4: 最小割分析
let mc = stoer_wagner_mincut(&graph)?;

// Step 5: 嵌入生成
let embedder = TopologyEmbedder::new();
let embedding = embedder.embed_graph(&graph)?;
let spectral = SpectralEmbedder::new(spectral_dim);
let spectral_emb = spectral.embed_graph(&graph)?;

// Step 6: 状态解码
let decoder = build_default_decoder();
let metrics = TopologyMetrics { ... };
let (state, confidence) = decoder.decode(&metrics);

// 可选：显示仪表板
if dashboard {
    print_dashboard(&ts, &graph, &mc, &metrics);
}
```

### 3.2 数据生成实现

```rust
fn generate_data(channels: usize, num_samples: usize, sample_rate: f64) -> Vec<Vec<f64>> {
    let mut data = Vec::with_capacity(channels);
    
    for ch in 0..channels {
        let mut channel_data = Vec::with_capacity(num_samples);
        let phase = (ch as f64) * PI / (channels as f64);
        let mut rng: u64 = (ch as u64).wrapping_mul(2862933555777941757).wrapping_add(3037000493);
        
        for i in 0..num_samples {
            let t = i as f64 / sample_rate;
            let alpha = 50.0 * (2.0 * PI * 10.0 * t + phase).sin();
            let beta = 30.0 * (2.0 * PI * 20.0 * t + phase * 1.3).sin();
            let gamma = 15.0 * (2.0 * PI * 40.0 * t + phase * 0.7).sin();
            
            // Box-Muller 高斯噪声
            rng = rng.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
            let u1 = (rng >> 11) as f64 / (1u64 << 53) as f64;
            rng = rng.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
            let u2 = (rng >> 11) as f64 / (1u64 << 53) as f64;
            let noise = if u1 > 1e-15 {
                5.0 * (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos()
            } else { 0.0 };
            
            channel_data.push(alpha + beta + gamma + noise);
        }
        data.push(channel_data);
    }
    data
}
```

### 3.3 PLV 图构建

```rust
fn build_plv_graph(channels: &[Vec<f64>], sample_rate: f64) -> BrainGraph {
    let n = channels.len();
    let mut edges = Vec::new();
    let plv_threshold = 0.3;
    
    for i in 0..n {
        for j in (i + 1)..n {
            let plv = phase_locking_value(
                &channels[i], 
                &channels[j], 
                sample_rate, 
                FrequencyBand::Alpha
            );
            if plv > plv_threshold {
                edges.push(BrainEdge {
                    source: i,
                    target: j,
                    weight: plv,
                    metric: ConnectivityMetric::PhaseLockingValue,
                    frequency_band: FrequencyBand::Alpha,
                });
            }
        }
    }
    
    BrainGraph {
        num_nodes: n,
        edges,
        timestamp: 0.0,
        window_duration_s: 1.0,
        atlas: Atlas::Custom(n),
    }
}
```

### 3.4 拓扑指标估计

**模块度估计**（简化版）：
```rust
fn estimate_modularity(graph: &BrainGraph) -> f64 {
    let n = graph.num_nodes;
    if n < 2 { return 0.0; }
    let total = graph.total_weight();
    if total < 1e-12 { return 0.0; }
    
    let adj = graph.adjacency_matrix();
    let degrees: Vec<f64> = (0..n).map(|i| graph.node_degree(i)).collect();
    let two_m = 2.0 * total;
    
    // 简单二分：前半 vs 后半
    let mid = n / 2;
    let mut q = 0.0;
    for i in 0..n {
        for j in 0..n {
            let same_community = (i < mid && j < mid) || (i >= mid && j >= mid);
            if same_community {
                q += adj[i][j] - degrees[i] * degrees[j] / two_m;
            }
        }
    }
    q / two_m
}
```

**全局效率估计**：
```rust
fn estimate_efficiency(graph: &BrainGraph) -> f64 {
    let n = graph.num_nodes;
    if n < 2 { return 0.0; }
    let adj = graph.adjacency_matrix();
    
    // 使用边权重作为效率代理
    let mut sum = 0.0;
    let mut count = 0;
    for i in 0..n {
        for j in (i + 1)..n {
            if adj[i][j] > 0.0 {
                sum += adj[i][j];
            }
            count += 1;
        }
    }
    if count == 0 { return 0.0; }
    sum / count as f64
}
```

**图熵估计**：
```rust
fn estimate_entropy(graph: &BrainGraph) -> f64 {
    let total = graph.total_weight();
    if total < 1e-12 || graph.edges.is_empty() { return 0.0; }
    
    let mut entropy = 0.0;
    for edge in &graph.edges {
        let p = edge.weight / total;
        if p > 1e-15 {
            entropy -= p * p.ln();
        }
    }
    entropy
}
```

### 3.5 默认解码器构建

```rust
fn build_default_decoder() -> ThresholdDecoder {
    let mut decoder = ThresholdDecoder::new();
    
    decoder.set_threshold(
        CognitiveState::Rest,
        TopologyThreshold {
            mincut_range: (0.0, 5.0),
            modularity_range: (0.2, 0.6),
            efficiency_range: (0.1, 0.4),
            entropy_range: (1.0, 3.0),
        },
    );
    
    decoder.set_threshold(
        CognitiveState::Focused,
        TopologyThreshold {
            mincut_range: (3.0, 15.0),
            modularity_range: (0.4, 0.8),
            efficiency_range: (0.3, 0.7),
            entropy_range: (2.0, 4.0),
        },
    );
    
    decoder.set_threshold(
        CognitiveState::MotorPlanning,
        TopologyThreshold {
            mincut_range: (2.0, 10.0),
            modularity_range: (0.3, 0.7),
            efficiency_range: (0.2, 0.6),
            entropy_range: (1.5, 3.5),
        },
    );
    
    decoder
}
```

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraph` | `ruv_neural_core::graph` | 图数据结构 |
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 时间序列数据 |
| `CognitiveState` | `ruv_neural_core::topology` | 认知状态枚举 |
| `TopologyMetrics` | `ruv_neural_core::topology` | 拓扑指标 |
| `ThresholdDecoder` | `ruv_neural_decoder` | 阈值解码器 |
| `SpectralEmbedder` | `ruv_neural_embed::spectral_embed` | 谱嵌入 |
| `TopologyEmbedder` | `ruv_neural_embed::topology_embed` | 拓扑嵌入 |
| `stoer_wagner_mincut` | `ruv_neural_mincut` | 最小割算法 |
| `phase_locking_value` | `ruv_neural_signal::connectivity` | PLV 计算 |
| `BandpassFilter` | `ruv_neural_signal::filter` | 带通滤波 |

### 4.2 调用链

```
pipeline::run()
  ├── generate_data()
  │     └── LCG 伪随机数 + Box-Muller 变换
  ├── MultiChannelTimeSeries::new()
  │     └── 维度验证
  ├── BandpassFilter::new() + process()
  │     └── SOS 滤波器设计 + filtfilt
  ├── build_plv_graph()
  │     └── phase_locking_value() [ruv_neural_signal]
  │           ├── BandpassFilter
  │           ├── hilbert_transform
  │           └── 相位差计算
  ├── stoer_wagner_mincut()
  │     └── [ruv_neural_mincut]
  ├── TopologyEmbedder::embed_graph()
  │     └── [ruv_neural_embed]
  ├── SpectralEmbedder::embed_graph()
  │     └── [ruv_neural_embed]
  ├── build_default_decoder()
  │     └── ThresholdDecoder::set_threshold()
  └── print_dashboard() [可选]
```

### 4.3 测试覆盖

**测试函数**：
- `pipeline_runs_end_to_end`：验证完整流程
- `pipeline_with_dashboard`：验证仪表板显示
- `plv_graph_has_edges`：验证 PLV 图生成
- `entropy_non_negative`：验证熵计算正确性

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `ruv_neural_core` | 核心类型（BrainGraph, MultiChannelTimeSeries, CognitiveState 等） |
| `ruv_neural_signal` | 信号处理（滤波、PLV、希尔伯特变换） |
| `ruv_neural_mincut` | 最小割算法 |
| `ruv_neural_embed` | 嵌入生成（谱嵌入、拓扑嵌入） |
| `ruv_neural_decoder` | 认知状态解码 |

### 5.2 跨 crate 数据流

```
ruv_neural_signal::phase_locking_value
  输入: &[f64], &[f64], sample_rate, FrequencyBand
  输出: f64 (PLV 值)
  
ruv_neural_mincut::stoer_wagner_mincut
  输入: &BrainGraph
  输出: MincutResult
  
ruv_neural_embed::SpectralEmbedder::embed_graph
  输入: &BrainGraph
  输出: NeuralEmbedding
  
ruv_neural_decoder::ThresholdDecoder::decode
  输入: &TopologyMetrics
  输出: (CognitiveState, f64)
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **PLV 计算性能**
   - **风险**：O(n²) 通道对计算，通道数 > 100 时缓慢
   - **缓解**：当前默认 32 通道，在合理范围
   - **优化**：可预计算解析信号，避免重复希尔伯特变换

2. **内存使用**
   - **风险**：同时存储原始数据、滤波后数据、邻接矩阵
   - **影响**：大样本量时内存消耗大
   - **优化**：流式处理，分块计算

3. **硬编码参数**
   - **风险**：PLV 阈值（0.3）、滤波频带（Alpha）、解码器阈值均为硬编码
   - **影响**：不适应不同实验条件
   - **建议**：添加命令行参数覆盖

4. **随机数确定性**
   - **风险**：使用 LCG 伪随机数，种子基于通道索引
   - **影响**：每次运行生成相同数据（可重复但无变化）
   - **建议**：添加随机种子参数

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| channels = 0 | MultiChannelTimeSeries::new 返回错误 |
| duration = 0 | num_samples = 0，后续计算可能出错 |
| 所有 PLV < 0.3 | 生成无边图，分析仍可进行 |
| 非连通图 | 最小割值为 0，解码可能不准确 |

### 6.3 改进建议

1. **参数可配置**
   ```rust
   pub fn run(
       channels: usize,
       duration: f64,
       dashboard: bool,
       plv_threshold: Option<f64>,  // 新增
       frequency_band: Option<FrequencyBand>,  // 新增
       seed: Option<u64>,  // 新增
   ) -> Result<...>
   ```

2. **并行 PLV 计算**
   ```rust
   use rayon::prelude::*;
   
   let edges: Vec<BrainEdge> = (0..n)
       .into_par_iter()
       .flat_map(|i| {
           (i+1..n).filter_map(|j| {
               let plv = phase_locking_value(...);
               if plv > threshold { Some(BrainEdge { ... }) } else { None }
           }).collect::<Vec<_>>()
       })
       .collect();
   ```

3. **增量处理**
   ```rust
   // 支持流式数据输入
   pub struct StreamingPipeline {
       filter: BandpassFilter,
       buffer: Vec<Vec<f64>>,
       window_size: usize,
   }
   ```

4. **更多认知状态**
   ```rust
   // 在 build_default_decoder 中添加
   decoder.set_threshold(CognitiveState::Sleep(SleepStage::N2), ...);
   decoder.set_threshold(CognitiveState::Stressed, ...);
   ```

5. **结果持久化**
   ```rust
   // 添加 --output 选项保存完整结果
   #[arg(short, long)]
   output: Option<String>,
   
   // 输出 JSON 包含所有中间结果
   ```

6. **实时监控模式**
   ```rust
   // 持续生成数据并更新仪表板
   pub fn run_realtime(channels: usize, update_interval_ms: u64) { ... }
   ```

### 6.4 科学准确性考虑

1. **PLV 的统计显著性**
   - 当前实现未考虑 PLV 的统计显著性检验
   - 建议：添加 surrogate 数据检验

2. **容积传导效应**
   - PLV 对容积传导敏感
   - 建议：提供虚部 PLV（iPLV）选项

3. **多频带分析**
   - 当前仅分析 Alpha 频带
   - 建议：支持多频带同时分析
