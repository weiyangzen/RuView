# ruv-neural-cli/src 目录研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-cli` 是 **rUv Neural** 神经科学计算框架的命令行接口层，位于整个 workspace 的最前端，为用户提供统一的 CLI 入口来执行脑网络拓扑分析、信号模拟、图计算和认知状态解码等操作。

### 1.2 核心职责

| 职责领域 | 具体说明 |
|---------|---------|
| **命令解析** | 使用 `clap` 解析用户输入的子命令和参数 |
| **工作流编排** | 协调多个 crate 完成端到端的数据处理流水线 |
| **数据 I/O** | 处理 JSON/CSV/DOT/GEXF/RVF 等多种格式的读写 |
| **可视化输出** | 提供 ASCII 图表、仪表盘、Sparkline 等终端可视化 |
| **能力证明** | 生成/验证 Ed25519 签名的能力见证包 |

### 1.3 架构位置

```
用户 CLI 调用
    ↓
ruv-neural-cli (本目录)
    ↓
ruv-neural-core (核心类型: BrainGraph, TopologyMetrics)
    ↓
ruv-neural-signal (信号处理: PLV, 滤波)
ruv-neural-mincut (图算法: Stoer-Wagner, 多路分割)
ruv-neural-embed (嵌入: 拓扑/谱嵌入)
ruv-neural-decoder (解码: 阈值/KNN 分类器)
ruv-neural-viz (可视化)
```

---

## 2. 功能点目的

### 2.1 命令体系概览

| 命令 | 功能描述 | 关键参数 |
|-----|---------|---------|
| `simulate` | 生成合成神经传感器数据 | `-c` 通道数, `-d` 持续时间, `-s` 采样率 |
| `analyze` | 分析脑连接图拓扑指标 | `-i` 输入文件, `--ascii` 可视化, `--csv` 导出 |
| `mincut` | 计算全局最小割或多路分割 | `-i` 输入文件, `-k` 分区数 |
| `pipeline` | 端到端流水线: 模拟→滤波→建图→分析→解码 | `-c` 通道数, `-d` 持续时间, `--dashboard` 仪表盘 |
| `export` | 导出图为多种可视化格式 | `-i` 输入, `-f` 格式(d3/dot/gexf/csv/rvf), `-o` 输出 |
| `info` | 显示系统信息和能力清单 | 无参数 |
| `witness` | 生成/验证 Ed25519 签名能力包 | `-o` 输出路径, `--verify` 验证路径 |

### 2.2 各命令详细目的

#### 2.2.1 `simulate` - 神经数据模拟

**目的**: 在没有真实硬件的情况下生成用于测试和演示的合成神经信号。

**生成信号成分**:
- Alpha 节律: 10 Hz, 50 fT 幅度
- Beta 节律: 20 Hz, 30 fT 幅度  
- Gamma 节律: 40 Hz, 15 fT 幅度
- Box-Muller 高斯白噪声 (~10 fT/√Hz)

**技术特点**: 使用确定性 LCG (Linear Congruential Generator) 随机数生成器，确保结果可复现。

#### 2.2.2 `analyze` - 图拓扑分析

**目的**: 计算并展示脑连接图的关键拓扑指标。

**输出指标**:
- 基础统计: 节点数、边数、密度、总权重
- 度统计: 平均度、最小/最大度
- 最小割: 割值、分区大小、平衡比
- 边权重分布: 均值、极值

#### 2.2.3 `mincut` - 最小割计算

**目的**: 识别脑网络中的关键分割点，用于检测功能模块边界。

**算法选择**:
- 默认: Stoer-Wagner 全局最小割 (O(V³))
- 多路模式 (`-k > 2`): 递归归一化割

#### 2.2.4 `pipeline` - 端到端流水线

**目的**: 演示完整的神经数据处理工作流，从原始信号到认知状态解码。

**7 步处理流程**:
1. 生成模拟传感器数据
2. 带通滤波 (1-100 Hz, Butterworth IIR)
3. PLV 连接性建图
4. Stoer-Wagner 最小割计算
5. 拓扑嵌入 + 谱嵌入
6. 阈值解码器认知状态分类
7. 结果汇总展示

#### 2.2.5 `export` - 多格式导出

**目的**: 支持下游可视化工具的数据交换。

**支持格式**:
| 格式 | 用途 | 输出结构 |
|-----|-----|---------|
| `d3` | D3.js 力导向图 | JSON (nodes/links/metadata) |
| `dot` | Graphviz 渲染 | DOT 语法，带样式属性 |
| `gexf` | Gephi 网络分析 | GEXF 1.3 XML |
| `csv` | 边列表表格 | source,target,weight,metric,band |
| `rvf` | RuVector 二进制 | JSON 包装邻接矩阵 |

#### 2.2.6 `witness` - 密码学能力证明

**目的**: 生成可验证的构建时能力证明，用于供应链安全审计。

**密码学机制**:
- Ed25519 数字签名
- SHA-256 能力摘要
- 防篡改验证 (摘要 + 签名双重检查)

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CLI 解析流程 (`main.rs`)

```rust
// 1. 定义命令结构
#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
    #[arg(short, long, action = clap::ArgAction::Count)]
    verbose: u8,
}

// 2. 子命令枚举
#[derive(Subcommand)]
enum Commands {
    Simulate { channels, duration, sample_rate, output },
    Analyze { input, ascii, csv },
    Mincut { input, k },
    Pipeline { channels, duration, dashboard },
    Export { input, format, output },
    Info,
    Witness { output, verify },
}

// 3. 分发执行
match cli.command {
    Commands::Simulate { ... } => commands::simulate::run(...),
    Commands::Analyze { ... } => commands::analyze::run(...),
    // ...
}
```

#### 3.1.2 流水线数据处理流程 (`pipeline.rs`)

```
原始信号生成
    ↓ (generate_data)
MultiChannelTimeSeries
    ↓ (BandpassFilter::process)
滤波后信号
    ↓ (phase_locking_value 两两计算)
PLV 连接矩阵
    ↓ (阈值过滤 > 0.3)
BrainGraph
    ↓ (stoer_wagner_mincut)
MincutResult
    ↓ (TopologyEmbedder::embed_graph + SpectralEmbedder::embed_graph)
NeuralEmbedding
    ↓ (ThresholdDecoder::decode)
(CognitiveState, confidence)
```

#### 3.1.3 信号生成算法 (`simulate.rs`)

```rust
// 每通道相位偏移，模拟空间多样性
let phase_offset = (ch as f64) * PI / (channels as f64);

// LCG 伪随机数生成 (确定性)
let mut rng_state: u64 = (ch as u64).wrapping_mul(6364136223846793005).wrapping_add(1);

// Box-Muller 变换生成高斯噪声
let u1 = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
let u2 = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
let gaussian = (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos();
```

### 3.2 关键数据结构

#### 3.2.1 BrainGraph (核心图结构)

```rust
// File: ruv-neural-core/src/graph.rs
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,
    pub window_duration_s: f64,
    pub atlas: Atlas,
}

pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,
    pub frequency_band: FrequencyBand,
}
```

#### 3.2.2 MincutResult (割结果)

```rust
// File: ruv-neural-core/src/topology.rs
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

#### 3.2.3 TopologyMetrics (拓扑指标)

```rust
pub struct TopologyMetrics {
    pub global_mincut: f64,
    pub modularity: f64,
    pub global_efficiency: f64,
    pub local_efficiency: f64,
    pub graph_entropy: f64,
    pub fiedler_value: f64,
    pub num_modules: usize,
    pub timestamp: f64,
}
```

#### 3.2.4 WitnessBundle (能力证明包)

```rust
pub struct WitnessBundle {
    pub version: String,
    pub timestamp: String,
    pub commit: String,
    pub total_tests: u32,
    pub tests_passed: u32,
    pub capabilities: Vec<CapabilityAttestation>,
    pub capabilities_digest: String,  // SHA-256
    pub signature: String,            // Ed25519
    pub public_key: String,
}
```

### 3.3 核心算法实现

#### 3.3.1 Stoer-Wagner 最小割 (`ruv-neural-mincut/src/stoer_wagner.rs`)

```rust
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult> {
    let n = graph.num_nodes;
    let adj = graph.adjacency_matrix();
    let mut w = adj;  // 可修改的权重矩阵
    let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();
    let mut active = vec![true; n];
    
    let mut best_cut_value = f64::INFINITY;
    let mut best_partition = Vec::new();
    
    // 执行 n-1 个 phase
    for _ in 0..(n - 1) {
        let phase = minimum_cut_phase(&w, &active, &merged)?;
        if phase.cut_of_the_phase < best_cut_value {
            best_cut_value = phase.cut_of_the_phase;
            best_partition = phase.last_merged_group;
        }
        merge_vertices(&mut w, &mut merged, &mut active, 
                      phase.second_last, phase.last);
    }
    
    // 构建分区并返回
    // ...
}
```

**Phase 执行逻辑**:
1. 从任意活跃节点开始构建集合 A
2. 每次添加与 A 连接最紧密的节点 (最大 key 值)
3. 记录最后添加节点的 cut_of_the_phase
4. 合并最后两个添加的节点

#### 3.3.2 PLV (相位锁定值) 计算

```rust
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
    
    // 计算相位差的复指数均值
    let mut sum = Complex::new(0.0, 0.0);
    for i in 0..n {
        let phase_a = analytic_a[i].im.atan2(analytic_a[i].re);
        let phase_b = analytic_b[i].im.atan2(analytic_b[i].re);
        let diff = phase_a - phase_b;
        sum += Complex::new(diff.cos(), diff.sin());
    }
    
    (sum / n as f64).norm()  // PLV ∈ [0, 1]
}
```

#### 3.3.3 阈值解码器 (`threshold_decoder.rs`)

```rust
pub fn decode(&self, metrics: &TopologyMetrics) -> (CognitiveState, f64) {
    let mut best_state = CognitiveState::Unknown;
    let mut best_score = 0.0;
    
    for (state, threshold) in &self.thresholds {
        let score = threshold.score(metrics);
        if score > best_score {
            best_score = score;
            best_state = *state;
        }
    }
    
    (best_state, best_score)
}

fn range_score(value: f64, (min, max): (f64, f64)) -> f64 {
    if value >= min && value <= max {
        1.0
    } else if value < min {
        1.0 / (1.0 + min - value)
    } else {
        1.0 / (1.0 + value - max)
    }
}
```

### 3.4 可视化协议

#### 3.4.1 ASCII 邻接矩阵 (`analyze.rs`)

```rust
fn print_ascii_graph(graph: &BrainGraph) {
    let n = graph.num_nodes.min(20);
    let adj = graph.adjacency_matrix();
    
    for i in 0..n {
        for j in 0..n {
            let w = adj[i][j];
            let ch = if w > 0.8 { '#' }
                     else if w > 0.5 { '*' }
                     else if w > 0.2 { '+' }
                     else { '.' };
            print!("   {ch}");
        }
        println!();
    }
}
```

#### 3.4.2 Sparkline 信号可视化 (`pipeline.rs`)

```rust
let sparkline_chars = ['▁', '▂', '▃', '▄', '▅', '▆', '▇', '█'];

for ch in 0..display_channels {
    let data = &ts.data[ch];
    let min_val = data.iter().cloned().fold(f64::INFINITY, f64::min);
    let max_val = data.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    let range = max_val - min_val;
    
    let mut sparkline = String::new();
    for i in 0..display_samples {
        let val = data[i * step];
        let normalized = ((val - min_val) / range * 7.0) as usize;
        sparkline.push(sparkline_chars[normalized.min(7)]);
    }
    println!("  Ch{ch:02}: {sparkline}");
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件结构

```
ruv-neural-cli/src/
├── main.rs              # CLI 入口、命令解析、测试
└── commands/
    ├── mod.rs           # 模块导出
    ├── simulate.rs      # 神经数据模拟 (156 lines)
    ├── analyze.rs       # 图拓扑分析 (237 lines)
    ├── mincut.rs        # 最小割计算 (184 lines)
    ├── pipeline.rs      # 端到端流水线 (377 lines)
    ├── export.rs        # 多格式导出 (280 lines)
    ├── info.rs          # 系统信息 (66 lines)
    └── witness.rs       # 能力证明 (91 lines)
```

### 4.2 关键代码路径

| 功能 | 文件路径 | 关键函数/行 |
|-----|---------|------------|
| CLI 解析 | `main.rs:7-93` | `Cli` 结构体, `Commands` 枚举 |
| 日志初始化 | `main.rs:95-106` | `init_tracing()` |
| 信号生成 | `simulate.rs:77-123` | `generate_neural_data()` |
| 图分析 | `analyze.rs:9-91` | `run()` |
| ASCII 可视化 | `analyze.rs:94-135` | `print_ascii_graph()` |
| CSV 导出 | `analyze.rs:138-159` | `write_csv()` |
| 流水线执行 | `pipeline.rs:17-128` | `run()` |
| 数据生成 | `pipeline.rs:131-159` | `generate_data()` |
| PLV 建图 | `pipeline.rs:162-189` | `build_plv_graph()` |
| 仪表盘 | `pipeline.rs:297-344` | `print_dashboard()` |
| 最小割 | `mincut.rs:9-66` | `run()` |
| 分区可视化 | `mincut.rs:69-104` | `print_partition_ascii()` |
| 多格式导出 | `export.rs:8-45` | `run()` |
| D3 导出 | `export.rs:48-86` | `export_d3()` |
| DOT 导出 | `export.rs:89-118` | `export_dot()` |
| 能力证明生成 | `witness.rs:54-88` | 生成模式 |
| 能力证明验证 | `witness.rs:11-53` | 验证模式 |

### 4.3 外部依赖路径

| 依赖 Crate | 关键类型/函数 | 用途 |
|-----------|--------------|-----|
| `ruv-neural-core` | `BrainGraph`, `BrainEdge` | 核心图结构 |
| `ruv-neural-core` | `MincutResult`, `TopologyMetrics` | 拓扑结果 |
| `ruv-neural-core` | `CognitiveState` | 认知状态枚举 |
| `ruv-neural-core` | `WitnessBundle` | 能力证明 |
| `ruv-neural-signal` | `phase_locking_value()` | PLV 计算 |
| `ruv-neural-signal` | `BandpassFilter` | 带通滤波 |
| `ruv-neural-mincut` | `stoer_wagner_mincut()` | 全局最小割 |
| `ruv-neural-mincut` | `multiway_cut()` | 多路分割 |
| `ruv-neural-embed` | `TopologyEmbedder` | 拓扑嵌入 |
| `ruv-neural-embed` | `SpectralEmbedder` | 谱嵌入 |
| `ruv-neural-decoder` | `ThresholdDecoder` | 阈值解码 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖

```toml
[dependencies]
# Workspace crates
ruv-neural-core = { workspace = true }
ruv-neural-sensor = { workspace = true }
ruv-neural-signal = { workspace = true }
ruv-neural-graph = { workspace = true }
ruv-neural-mincut = { workspace = true }
ruv-neural-embed = { workspace = true }
ruv-neural-memory = { workspace = true }
ruv-neural-decoder = { workspace = true }
ruv-neural-viz = { workspace = true }

# External crates
clap = { workspace = true }           # CLI 解析
serde = { workspace = true }          # 序列化
serde_json = { workspace = true }     # JSON 处理
tracing = { workspace = true }        # 结构化日志
tracing-subscriber = { workspace = true }
tokio = { workspace = true }          # 异步运行时
```

### 5.2 运行时交互

| 交互类型 | 具体行为 |
|---------|---------|
| **文件系统** | 读取 JSON 图文件、写入导出文件、临时测试文件 |
| **标准输出** | 格式化表格、ASCII 图表、进度信息 |
| **标准错误** | 错误信息输出 (通过 `eprintln!`) |
| **进程退出** | 错误时退出码 1 (`std::process::exit(1)`) |

### 5.3 数据流交互

```
输入文件 (.json)
    ↓ serde_json::from_str
BrainGraph
    ↓ ruv_neural_mincut::stoer_wagner_mincut
MincutResult
    ↓ 格式化输出
终端显示 / 导出文件
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体描述 | 严重程度 |
|---------|---------|---------|
| **内存风险** | `adjacency_matrix()` 分配 n×n 矩阵，大图时内存消耗 O(n²) | 中 |
| **数值稳定性** | PLV 计算中 `u1.ln()` 在 u1=0 时返回 -inf | 低 |
| **算法复杂度** | Stoer-Wagner O(V³) 在大图 (>1000节点) 时性能急剧下降 | 中 |
| **错误处理** | 部分错误使用 `panic!` 而非返回 `Result` | 低 |
| **并发安全** | 无显式并发控制，单线程执行 | 低 |

### 6.2 边界条件

| 边界场景 | 当前行为 | 测试覆盖 |
|---------|---------|---------|
| 空图 (0 nodes) | `stoer_wagner_mincut` 返回错误 | ✅ 有测试 |
| 单节点图 | 返回错误 "requires at least 2 nodes" | ✅ 有测试 |
| 不连通图 | mincut = 0，正常返回 | ✅ 有测试 |
| 完全图 K_n | mincut = n-1 | ✅ 有测试 |
| 大通道数 (>100) | 模拟数据生成变慢 | ⚠️ 无显式限制 |
| 零持续时间 | `num_samples = 0`，返回错误 | ⚠️ 依赖上层检查 |

### 6.3 改进建议

#### 6.3.1 性能优化

```rust
// 建议: 使用稀疏矩阵表示大图
pub struct SparseBrainGraph {
    pub num_nodes: usize,
    pub adjacency_list: Vec<Vec<(usize, f64)>>,  // 替代 dense matrix
}

// 建议: 并行 PLV 计算
use rayon::prelude::*;
let edges: Vec<_> = (0..n)
    .into_par_iter()  // 并行迭代
    .flat_map(|i| /* ... */)
    .collect();
```

#### 6.3.2 功能增强

| 建议 | 优先级 | 实现复杂度 |
|-----|-------|-----------|
| 添加实时数据流支持 (stdin/Unix socket) | 高 | 中 |
| 支持更多输入格式 (EDF, BDF) | 中 | 高 |
| 添加配置文件支持 (YAML/TOML) | 中 | 低 |
| 实现增量/差分图分析 | 中 | 高 |
| 添加 GPU 加速选项 (CUDA/OpenCL) | 低 | 高 |
| 支持异步流水线 (tokio streams) | 中 | 中 |

#### 6.3.3 代码质量改进

```rust
// 建议: 统一错误类型，避免 Box<dyn Error>
#[derive(thiserror::Error, Debug)]
pub enum CliError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
    #[error("JSON parse error: {0}")]
    Json(#[from] serde_json::Error),
    #[error("Graph error: {0}")]
    Graph(String),
}

// 建议: 使用结构化日志替代 println!
tracing::info!(target: "ruv_neural::pipeline", 
    channels = channels, 
    duration = duration,
    "Starting pipeline");
```

#### 6.3.4 安全加固

| 建议 | 说明 |
|-----|-----|
| 输入验证 | 对 JSON 图文件进行 schema 验证 |
| 路径遍历防护 | 验证输出路径不在敏感目录 |
| 资源限制 | 添加最大节点数/边数限制 |
| 审计日志 | 记录所有文件 I/O 操作 |

### 6.4 测试覆盖分析

当前测试覆盖情况:
- ✅ CLI 解析测试 (main.rs:150-301)
- ✅ 模拟数据生成测试 (simulate.rs:125-156)
- ✅ 图分析测试 (analyze.rs:161-237)
- ✅ 流水线测试 (pipeline.rs:346-377)
- ✅ 导出格式测试 (export.rs:179-280)
- ✅ 最小割测试 (mincut.rs:106-184)

**测试缺口**:
- ⚠️ 大文件性能测试
- ⚠️ 并发安全测试
- ⚠️ 内存压力测试
- ⚠️ 模糊测试 (fuzzing)

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|-----|-----|
| PLV | Phase Locking Value，相位锁定值，衡量信号间相位同步程度 |
| Mincut | 最小割，将图分割为两部分的最小边权重和 |
| Atlas | 脑区划分图谱 (如 Desikan-Killiany) |
| Stoer-Wagner | 全局最小割算法，时间复杂度 O(V³) |
| RVF | RuVector File，项目自定义二进制格式 |
| fT | femtotesla，飞特斯拉，磁场强度单位 (10⁻¹⁵ T) |

### 7.2 参考文档

- `ruv-neural-core/src/graph.rs` - 图结构定义
- `ruv-neural-core/src/topology.rs` - 拓扑指标定义
- `ruv-neural-mincut/src/stoer_wagner.rs` - 最小割算法
- `ruv-neural-signal/src/connectivity.rs` - PLV 实现
- `ruv-neural-decoder/src/threshold_decoder.rs` - 解码器实现
