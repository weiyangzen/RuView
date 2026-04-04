# ruv-neural-cli Cargo.toml 研究文档

## 概述

**文件路径**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/Cargo.toml`

**所属项目**: rUv Neural - 脑拓扑分析、模拟与可视化系统

**定位**: 该 crate 是 rUv Neural 神经科学计算框架的命令行界面入口点，提供完整的脑网络分析流水线 CLI 工具。

---

## 1. 场景与职责

### 1.1 应用场景

`ruv-neural-cli` 是 rUv Neural 生态系统的**主要用户交互接口**，面向以下场景：

1. **神经科学研究**: 分析脑连接组数据，计算最小割、模块度等拓扑指标
2. **信号模拟**: 生成合成神经信号（MEG/OPM/EEG 模拟数据）用于算法验证
3. **脑状态解码**: 从拓扑特征推断认知状态（休息、专注、运动规划等）
4. **数据可视化**: 导出多种格式（D3.js、Graphviz DOT、GEXF、CSV、RVF）用于外部可视化
5. **能力证明**: 生成 Ed25519 签名的能力见证包，用于供应链安全验证

### 1.2 核心职责

| 职责领域 | 具体功能 |
|---------|---------|
| **命令解析** | 使用 `clap` 解析 7 个子命令（simulate/analyze/mincut/pipeline/export/info/witness）|
| **流水线编排** | 协调 9 个内部 crate 完成端到端分析 |
| **日志追踪** | 集成 `tracing`/`tracing-subscriber` 实现分级日志输出 |
| **异步执行** | 使用 `tokio` 运行时支持异步 I/O 操作 |
| **序列化** | 通过 `serde`/`serde_json` 处理数据持久化 |

### 1.3 架构定位

```
┌─────────────────────────────────────────────────────────────┐
│                    ruv-neural-cli                           │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐           │
│  │ simulate│ │ analyze │ │ mincut  │ │pipeline │ ...       │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘           │
│       └────────────┴───────────┴───────────┘                │
│                         │                                   │
│    ┌────────────────────┼────────────────────┐             │
│    ▼                    ▼                    ▼             │
│ ┌─────────┐      ┌──────────┐      ┌─────────────┐         │
│ │ sensor  │      │  signal  │      │    graph    │         │
│ └────┬────┘      └────┬─────┘      └──────┬──────┘         │
│      └────────────────┼───────────────────┘                │
│                       ▼                                    │
│              ┌────────────────┐                            │
│              │  ruv-neural-core│ (核心类型与 trait)         │
│              └────────────────┘                            │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 依赖项功能映射

| 依赖 Crate | 功能目的 | 在 CLI 中的使用场景 |
|-----------|---------|-------------------|
| `ruv-neural-core` | 核心类型定义（BrainGraph、MincutResult 等） | 所有命令的数据结构基础 |
| `ruv-neural-sensor` | 传感器数据采集（NV Diamond、OPM、EEG） | `simulate` 命令生成合成数据 |
| `ruv-neural-signal` | 信号处理（滤波、PLV 连接性） | `pipeline` 中的带通滤波和 PLV 计算 |
| `ruv-neural-graph` | 脑图构建与图论分析 | `analyze` 命令的图度量计算 |
| `ruv-neural-mincut` | 最小割算法（Stoer-Wagner、谱分割） | `mincut` 和 `analyze` 命令 |
| `ruv-neural-embed` | 图嵌入生成（谱嵌入、拓扑嵌入） | `pipeline` 中的嵌入生成 |
| `ruv-neural-memory` | 持久化记忆与向量搜索 | 未来扩展使用 |
| `ruv-neural-decoder` | 认知状态解码器 | `pipeline` 中的状态推断 |
| `ruv-neural-viz` | 可视化数据结构 | `export` 命令的格式导出 |
| `clap` | 命令行参数解析 | 主入口参数处理 |
| `serde`/`serde_json` | 序列化/反序列化 | JSON 数据导入导出 |
| `tracing`/`tracing-subscriber` | 结构化日志 | 全链路追踪 |
| `tokio` | 异步运行时 | 文件 I/O 和并发处理 |

### 2.2 命令功能详解

#### 2.2.1 `simulate` - 神经数据模拟

**目的**: 生成具有生理合理性的合成神经信号

**技术实现**:
- 使用确定性 LCG（线性同余生成器）生成可重复的伪随机噪声
- 合成 Alpha(10Hz)、Beta(20Hz)、Gamma(40Hz) 节律
- 应用 Box-Muller 变换生成高斯白噪声
- 输出 `MultiChannelTimeSeries` JSON 格式

**代码路径**: `src/commands/simulate.rs:76-123`

#### 2.2.2 `analyze` - 脑图分析

**目的**: 计算脑连接图的拓扑指标

**技术实现**:
- 加载 `BrainGraph` JSON 文件
- 计算节点度统计（均值、最小、最大）
- 调用 `stoer_wagner_mincut` 计算全局最小割
- 支持 ASCII 可视化矩阵输出
- 支持 CSV 格式指标导出

**代码路径**: `src/commands/analyze.rs:8-91`

#### 2.2.3 `mincut` - 最小割计算

**目的**: 执行图分割分析

**技术实现**:
- 支持标准二分割（Stoer-Wagner 算法，O(V³)）
- 支持多路分割（k-way cut，递归归一化割）
- 输出分割后的分区信息和割边权重
- ASCII 分区可视化

**代码路径**: `src/commands/mincut.rs:8-66`

#### 2.2.4 `pipeline` - 完整流水线

**目的**: 端到端演示：模拟 → 处理 → 分析 → 解码

**技术实现**（7 步流水线）:
1. 生成模拟传感器数据
2. 带通滤波（1-100 Hz，4 阶 Butterworth IIR）
3. 构建 PLV（相位锁定值）连接图
4. 计算最小割和拓扑指标
5. 生成拓扑嵌入和谱嵌入
6. 使用阈值解码器推断认知状态
7. 输出 ASCII 仪表盘（可选）

**代码路径**: `src/commands/pipeline.rs:17-128`

#### 2.2.5 `export` - 格式导出

**目的**: 将脑图转换为外部可视化工具格式

**支持格式**:
| 格式 | 用途 | 实现位置 |
|-----|------|---------|
| `d3` | D3.js 力导向图可视化 | `export_d3()` |
| `dot` | Graphviz 渲染 | `export_dot()` |
| `gexf` | Gephi 网络分析 | `export_gexf()` |
| `csv` | 边列表表格 | `export_csv()` |
| `rvf` | RuVector 二进制格式 | `export_rvf()` |

**代码路径**: `src/commands/export.rs:8-45`

#### 2.2.6 `witness` - 能力见证

**目的**: 生成/验证 Ed25519 签名的能力证明包

**技术实现**:
- 使用 `ed25519-dalek` 进行数字签名
- SHA-256 哈希能力清单
- 支持验证模式（检查摘要完整性和签名有效性）

**代码路径**: `src/commands/witness.rs:6-91`

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主程序入口流程

```rust
// src/main.rs:108-148
#[tokio::main]
async fn main() {
    let cli = Cli::parse();           // clap 解析参数
    init_tracing(cli.verbose);       // 初始化日志级别
    
    let result = match cli.command {
        Commands::Simulate { ... } => commands::simulate::run(...),
        Commands::Analyze { ... }  => commands::analyze::run(...),
        // ... 其他命令分发
    };
    
    if let Err(e) = result {
        eprintln!("Error: {e}");
        std::process::exit(1);
    }
}
```

#### 3.1.2 PLV 图构建流程

```rust
// src/commands/pipeline.rs:162-189
fn build_plv_graph(channels: &[Vec<f64>], sample_rate: f64) -> BrainGraph {
    let mut edges = Vec::new();
    let plv_threshold = 0.3;
    
    for i in 0..n {
        for j in (i + 1)..n {
            let plv = phase_locking_value(&channels[i], &channels[j], 
                                          sample_rate, FrequencyBand::Alpha);
            if plv > plv_threshold {
                edges.push(BrainEdge {
                    source: i, target: j, weight: plv,
                    metric: ConnectivityMetric::PhaseLockingValue,
                    frequency_band: FrequencyBand::Alpha,
                });
            }
        }
    }
    BrainGraph { num_nodes: n, edges, ... }
}
```

#### 3.1.3 Stoer-Wagner 最小割算法

```rust
// ruv-neural-mincut/src/stoer_wagner.rs:20-84
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult> {
    let n = graph.num_nodes;
    let adj = graph.adjacency_matrix();
    let mut w = adj;  // 可变的权重矩阵
    let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();
    let mut active = vec![true; n];
    
    let mut best_cut_value = f64::INFINITY;
    let mut best_partition = Vec::new();
    
    // n-1 个阶段，每次合并两个顶点
    for _ in 0..(n - 1) {
        let phase = minimum_cut_phase(&w, &active, &merged)?;
        if phase.cut_of_the_phase < best_cut_value {
            best_cut_value = phase.cut_of_the_phase;
            best_partition = phase.last_merged_group.clone();
        }
        merge_vertices(&mut w, &mut merged, &mut active, 
                       phase.second_last, phase.last);
    }
    
    Ok(MincutResult { 
        cut_value: best_cut_value, 
        partition_a: best_partition,
        partition_b: complement_partition,
        cut_edges: find_cut_edges(graph, &partition_a_set),
        timestamp: graph.timestamp,
    })
}
```

### 3.2 关键数据结构

#### 3.2.1 BrainGraph（脑连接图）

```rust
// ruv-neural-core/src/graph.rs:44-56
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct BrainGraph {
    pub num_nodes: usize,              // 节点数（脑区数量）
    pub edges: Vec<BrainEdge>,         // 边列表（连接性）
    pub timestamp: f64,                // Unix 时间戳
    pub window_duration_s: f64,        // 分析窗口时长
    pub atlas: Atlas,                  // 脑区分割图谱
}

pub struct BrainEdge {
    pub source: usize,                 // 源节点索引
    pub target: usize,                 // 目标节点索引
    pub weight: f64,                   // 连接权重
    pub metric: ConnectivityMetric,    // 连接度量类型
    pub frequency_band: FrequencyBand, // 频带
}
```

#### 3.2.2 MincutResult（最小割结果）

```rust
// ruv-neural-core/src/topology.rs:6-40
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MincutResult {
    pub cut_value: f64,                // 割值（跨越割的边权和）
    pub partition_a: Vec<usize>,       // 分区 A 的节点
    pub partition_b: Vec<usize>,       // 分区 B 的节点
    pub cut_edges: Vec<(usize, usize, f64)>, // 割边列表
    pub timestamp: f64,                // 对应时间戳
}

impl MincutResult {
    pub fn balance_ratio(&self) -> f64 {  // 分区平衡度
        let a = self.partition_a.len() as f64;
        let b = self.partition_b.len() as f64;
        a.min(b) / a.max(b)
    }
}
```

#### 3.2.3 TopologyMetrics（拓扑指标）

```rust
// ruv-neural-core/src/topology.rs:92-110
pub struct TopologyMetrics {
    pub global_mincut: f64,            // 全局最小割
    pub modularity: f64,               // Newman-Girvan 模块度
    pub global_efficiency: f64,        // 全局效率
    pub local_efficiency: f64,         // 局部效率
    pub graph_entropy: f64,            // 图熵
    pub fiedler_value: f64,            // Fiedler 值（代数连通性）
    pub num_modules: usize,            // 检测到的模块数
    pub timestamp: f64,
}
```

### 3.3 协议与算法

#### 3.3.1 PLV（相位锁定值）计算协议

```rust
// ruv-neural-signal/src/connectivity.rs:64-99
pub fn phase_locking_value(
    signal_a: &[f64], 
    signal_b: &[f64], 
    sample_rate: f64, 
    band: FrequencyBand
) -> f64 {
    // 1. 带通滤波到目标频带
    let (low, high) = band.range_hz();
    let bp = BandpassFilter::new(2, low, high, sample_rate);
    let filtered_a = bp.apply(&signal_a[..n]);
    let filtered_b = bp.apply(&signal_b[..n]);
    
    // 2. Hilbert 变换获取瞬时相位
    let analytic_a = hilbert_transform(&filtered_a);
    let analytic_b = hilbert_transform(&filtered_b);
    
    // 3. 计算相位差的复指数平均
    let mut sum = Complex::new(0.0, 0.0);
    for i in 0..n {
        let phase_a = analytic_a[i].im.atan2(analytic_a[i].re);
        let phase_b = analytic_b[i].im.atan2(analytic_b[i].re);
        let diff = phase_a - phase_b;
        sum += Complex::new(diff.cos(), diff.sin());
    }
    
    // PLV = |mean(exp(j*Δφ))|
    (sum / n as f64).norm()
}
```

#### 3.3.2 阈值解码器算法

```rust
// ruv-neural-decoder/src/threshold_decoder.rs:94-115
pub fn decode(&self, metrics: &TopologyMetrics) -> (CognitiveState, f64) {
    let mut best_state = CognitiveState::Unknown;
    let mut best_score = -1.0_f64;
    
    for (state, threshold) in &self.thresholds {
        let score = threshold.score(metrics);  // 范围匹配评分
        if score > best_score {
            best_score = score;
            best_state = *state;
        }
    }
    
    (best_state, best_score.clamp(0.0, 1.0))
}

// 范围评分函数
fn range_score(value: f64, (lo, hi): (f64, f64)) -> f64 {
    if value >= lo && value <= hi { return 1.0; }
    let range_width = (hi - lo).abs().max(1e-10);
    let distance = if value < lo { lo - value } else { value - hi };
    (-distance / range_width).exp()  // 指数衰减
}
```

### 3.4 命令行接口

```rust
// src/main.rs:20-93
#[derive(Subcommand)]
enum Commands {
    /// 模拟神经传感器数据
    Simulate {
        #[arg(short, long, default_value = "64")]
        channels: usize,           // 通道数
        #[arg(short, long, default_value = "10.0")]
        duration: f64,             // 持续时间（秒）
        #[arg(short, long, default_value = "1000.0")]
        sample_rate: f64,          // 采样率（Hz）
        #[arg(short, long)]
        output: Option<String>,    // 输出文件（JSON）
    },
    /// 分析脑连接图
    Analyze {
        #[arg(short, long)]
        input: String,             // 输入图文件
        #[arg(long)]
        ascii: bool,               // ASCII 可视化
        #[arg(long)]
        csv: Option<String>,       // CSV 导出路径
    },
    /// 计算最小割
    Mincut {
        #[arg(short, long)]
        input: String,
        #[arg(short, long)]
        k: Option<usize>,          // 多路割分区数
    },
    /// 运行完整流水线
    Pipeline {
        #[arg(short, long, default_value = "32")]
        channels: usize,
        #[arg(short, long, default_value = "5.0")]
        duration: f64,
        #[arg(long)]
        dashboard: bool,           // 实时 ASCII 仪表盘
    },
    /// 导出可视化格式
    Export {
        #[arg(short, long)]
        input: String,
        #[arg(short, long, default_value = "d3")]
        format: String,            // d3/dot/gexf/csv/rvf
        #[arg(short, long)]
        output: String,
    },
    /// 显示系统信息
    Info,
    /// 生成/验证能力见证包
    Witness {
        #[arg(short, long)]
        output: Option<String>,    // 生成模式输出路径
        #[arg(long)]
        verify: Option<String>,    // 验证模式输入路径
    },
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 CLI 命令实现

| 命令 | 文件路径 | 核心函数 | 行号范围 |
|-----|---------|---------|---------|
| simulate | `src/commands/simulate.rs` | `run()` | 12-74 |
| analyze | `src/commands/analyze.rs` | `run()` | 8-91 |
| mincut | `src/commands/mincut.rs` | `run()` | 8-66 |
| pipeline | `src/commands/pipeline.rs` | `run()` | 17-128 |
| export | `src/commands/export.rs` | `run()` | 8-45 |
| info | `src/commands/info.rs` | `run()` | 4-56 |
| witness | `src/commands/witness.rs` | `run()` | 6-91 |

### 4.2 核心依赖实现

| Crate | 关键文件 | 核心功能 |
|-------|---------|---------|
| `ruv-neural-core` | `src/graph.rs` | `BrainGraph`、`BrainEdge` 定义 |
| `ruv-neural-core` | `src/topology.rs` | `MincutResult`、`TopologyMetrics` |
| `ruv-neural-core` | `src/signal.rs` | `MultiChannelTimeSeries`、`FrequencyBand` |
| `ruv-neural-core` | `src/witness.rs` | `WitnessBundle`、Ed25519 签名 |
| `ruv-neural-signal` | `src/connectivity.rs` | `phase_locking_value()` |
| `ruv-neural-signal` | `src/filter.rs` | `BandpassFilter` |
| `ruv-neural-mincut` | `src/stoer_wagner.rs` | `stoer_wagner_mincut()` |
| `ruv-neural-embed` | `src/topology_embed.rs` | `TopologyEmbedder` |
| `ruv-neural-embed` | `src/spectral_embed.rs` | `SpectralEmbedder` |
| `ruv-neural-decoder` | `src/threshold_decoder.rs` | `ThresholdDecoder` |

### 4.3 测试覆盖

```rust
// src/main.rs:150-301
#[cfg(test)]
mod tests {
    #[test]
    fn verify_cli() { ... }                    // CLI 验证
    #[test]
    fn parse_simulate_defaults() { ... }       // 默认值测试
    #[test]
    fn parse_simulate_with_args() { ... }      // 参数解析测试
    #[test]
    fn parse_analyze() { ... }                 // analyze 解析
    #[test]
    fn parse_mincut() { ... }                  // mincut 解析
    #[test]
    fn parse_pipeline() { ... }                // pipeline 解析
    #[test]
    fn parse_export() { ... }                  // export 解析
    #[test]
    fn parse_info() { ... }                    // info 解析
    #[test]
    fn parse_verbose() { ... }                 // 日志级别解析
}
```

---

## 5. 依赖与外部交互

### 5.1 Workspace 依赖解析

```toml
# rust-port/wifi-densepose-rs/crates/ruv-neural/Cargo.toml (workspace 定义)
[workspace.dependencies]
clap = { version = "4.4", features = ["derive", "env"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
tokio = { version = "1.35", features = ["full"] }

# 内部 crate
ruv-neural-core = { version = "0.1.0", path = "ruv-neural-core" }
ruv-neural-sensor = { version = "0.1.0", path = "ruv-neural-sensor" }
...
```

### 5.2 外部系统交互

| 交互类型 | 方式 | 用途 |
|---------|------|------|
| 文件系统 | `std::fs` | JSON 数据读写、CSV 导出 |
| 标准输出 | `println!` | 用户界面输出、ASCII 可视化 |
| 标准错误 | `eprintln!` | 错误报告 |
| 进程退出 | `std::process::exit(1)` | 错误状态码 |
| 加密操作 | `ed25519-dalek` | 能力见证签名验证 |
| 哈希计算 | `sha2::Sha256` | 能力清单摘要 |

### 5.3 数据格式

#### 输入格式示例（BrainGraph JSON）

```json
{
  "num_nodes": 4,
  "edges": [
    {"source": 0, "target": 1, "weight": 0.8, 
     "metric": "PhaseLockingValue", "frequency_band": "Alpha"},
    {"source": 1, "target": 2, "weight": 0.5, 
     "metric": "PhaseLockingValue", "frequency_band": "Alpha"}
  ],
  "timestamp": 0.0,
  "window_duration_s": 1.0,
  "atlas": {"Custom": 4}
}
```

#### 输出格式示例（WitnessBundle JSON）

```json
{
  "version": "1.0.0",
  "timestamp": "epoch:1704067200",
  "commit": "abc123",
  "workspace_version": "0.1.0",
  "total_tests": 333,
  "tests_passed": 333,
  "tests_failed": 0,
  "capabilities": [...],
  "capabilities_digest": "sha256_hash",
  "signature": "ed25519_signature_hex",
  "public_key": "ed25519_pubkey_hex"
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 描述 | 影响等级 |
|---------|------|---------|
| **算法复杂度** | Stoer-Wagner 为 O(V³)，大图的性能瓶颈 | 中 |
| **内存使用** | 邻接矩阵为 O(V²)，大图时内存消耗大 | 中 |
| **数值稳定性** | PLV 计算中 Hilbert 变换对噪声敏感 | 低 |
| **随机性** | `WitnessBundle` 每次生成新密钥对，无法长期验证 | 中 |
| **错误处理** | 使用 `Box<dyn Error>` 丢失具体错误类型信息 | 低 |

### 6.2 边界条件

| 边界条件 | 当前行为 | 测试覆盖 |
|---------|---------|---------|
| 单节点图 | Stoer-Wagner 返回错误 | ✅ `test_stoer_wagner_single_node` |
| 空边图 | 密度为 0，最小割为 0 | ✅ 集成测试 |
| 非有限值输入 | 返回 0.0（PLV）或报错 | ✅ `contains_non_finite` 检查 |
| 大通道数 | 模拟数据生成线性增长 | ⚠️ 无明确上限 |
| 长时间序列 | 内存线性增长 | ⚠️ 无流式处理 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **稀疏图表示**: 使用邻接表替代邻接矩阵，降低内存占用
   ```rust
   // 建议: 使用 petgraph::Graph 替代 Vec<Vec<f64>>
   use petgraph::graph::UnGraph;
   ```

2. **并行化**: 利用 `rayon` 并行处理多通道数据
   ```rust
   use rayon::prelude::*;
   let filtered: Vec<_> = raw_data.par_iter()
       .map(|ch| filter.process(ch))
       .collect();
   ```

3. **增量计算**: 对于动态图序列，实现增量最小割更新

#### 6.3.2 功能增强

1. **配置文件支持**: 添加 TOML/YAML 配置文件支持复杂参数
   ```toml
   # ruv-neural.toml
   [pipeline]
   filter_order = 4
   plv_threshold = 0.3
   bands = ["Alpha", "Beta"]
   ```

2. **实时数据接口**: 添加 TCP/UDP 套接字输入支持实时分析

3. **持久化存储**: 集成 SQLite/PostgreSQL 存储分析结果

#### 6.3.3 可靠性提升

1. **固定密钥见证**: 支持从环境变量/文件加载固定 Ed25519 密钥
   ```rust
   let signing_key = if let Ok(key_hex) = env::var("RUV_NEURAL_SIGNING_KEY") {
       SigningKey::from_bytes(&hex_decode(&key_hex)?)
   } else {
       SigningKey::generate(&mut OsRng)
   };
   ```

2. **结构化错误**: 使用 `thiserror` 定义具体错误类型
   ```rust
   #[derive(Error, Debug)]
   pub enum CliError {
       #[error("IO error: {0}")]
       Io(#[from] std::io::Error),
       #[error("Invalid graph: {0}")]
       InvalidGraph(String),
   }
   ```

3. **日志文件输出**: 支持将结构化日志写入文件
   ```rust
   tracing_subscriber::fmt()
       .with_writer(std::fs::File::create("ruv-neural.log")?)
       .with_json()
       .init();
   ```

#### 6.3.4 可观测性

1. **指标导出**: 集成 `metrics` crate 暴露 Prometheus 格式指标
2. **性能分析**: 添加 `--profile` 标志生成火焰图
3. **进度显示**: 长时间操作添加进度条（`indicatif`）

---

## 7. 总结

`ruv-neural-cli` 是一个功能完整的神经科学分析 CLI 工具，通过协调 9 个内部 crate 提供从信号模拟到认知状态解码的端到端流水线。其设计遵循模块化原则，使用 Rust 的类型系统和异步运行时保证性能和可靠性。

主要技术亮点：
- **算法实现**: Stoer-Wagner 最小割、PLV 连接性、谱嵌入
- **安全特性**: Ed25519 能力见证包
- **数据互操作**: 5 种导出格式支持
- **测试覆盖**: 单元测试覆盖所有命令解析和核心功能

主要改进空间：
- 大图处理的内存和计算效率
- 实时数据流处理支持
- 配置管理和可观测性增强
