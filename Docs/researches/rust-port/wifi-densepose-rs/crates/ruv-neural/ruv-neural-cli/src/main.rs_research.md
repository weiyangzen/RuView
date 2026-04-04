# ruv-neural-cli/src/main.rs 深度研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src/main.rs`  
**研究范围**: CLI入口点及其完整调用链路、依赖关系、数据流  
**执行器**: kimi (k2p5)  
**文档版本**: 1.0  

---

## 1. 场景与职责

### 1.1 系统定位

`ruv-neural-cli` 是 **rUv Neural** 脑拓扑分析系统的命令行入口点，承担以下核心职责：

| 职责层级 | 具体功能 |
|---------|---------|
| **CLI解析** | 使用 `clap` 解析7个子命令及参数 |
| **流程编排** | 将用户请求路由到对应的命令处理器 |
| **日志初始化** | 配置 `tracing` 日志级别 |
| **错误处理** | 统一错误输出与进程退出码管理 |
| **测试验证** | 内置CLI结构验证与参数解析测试 |

### 1.2 使用场景

```
# 场景1: 神经数据模拟
ruv-neural simulate -c 64 -d 10.0 -s 1000.0 -o output.json

# 场景2: 脑图分析
ruv-neural analyze -i graph.json --ascii --csv metrics.csv

# 场景3: 最小割计算
ruv-neural mincut -i graph.json -k 4

# 场景4: 完整流水线
ruv-neural pipeline -c 32 -d 5.0 --dashboard

# 场景5: 格式导出
ruv-neural export -i graph.json -f d3 -o viz.json

# 场景6: 能力见证
ruv-neural witness -o witness.json
ruv-neural witness --verify witness.json
```

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────┐
│                     ruv-neural-cli                          │
│                    (main.rs - 入口点)                        │
└───────────────────────┬─────────────────────────────────────┘
                        │
    ┌───────────────────┼───────────────────┐
    ▼                   ▼                   ▼
┌──────────┐      ┌──────────┐      ┌──────────────┐
│ commands │      │  core    │      │  workspace   │
│ 模块     │◄────►│  types   │◄────►│  crates      │
└──────────┘      └──────────┘      └──────────────┘
```

---

## 2. 功能点目的

### 2.1 命令体系总览

| 命令 | 目的 | 关键参数 | 输出 |
|-----|------|---------|------|
| `simulate` | 生成合成神经传感器数据 | channels, duration, sample_rate | JSON时间序列 |
| `analyze` | 分析脑连接图拓扑特性 | input, ascii, csv | 统计报告 |
| `mincut` | 计算图最小割/多路割 | input, k | 分割结果 |
| `pipeline` | 端到端完整处理流水线 | channels, duration, dashboard | 认知状态解码 |
| `export` | 导出可视化格式 | input, format, output | d3/dot/gexf/csv/rvf |
| `info` | 显示系统能力与版本 | - | 能力清单 |
| `witness` | 生成/验证Ed25519签名见证包 | output, verify | 签名JSON |

### 2.2 各命令详细目的

#### simulate - 合成数据生成

**目的**: 为算法验证和系统测试提供可控的合成人脑磁图(MEG)数据。

**生成信号成分**:
- Alpha节律: 10Hz, 50fT 幅度
- Beta节律: 20Hz, 30fT 幅度  
- Gamma节律: 40Hz, 15fT 幅度
- 白噪声: ~10fT/√Hz 密度

**技术意义**: 使用确定性LCG(线性同余生成器)保证可重复性，Box-Muller变换生成高斯噪声。

#### analyze - 拓扑分析

**目的**: 计算脑连接图的关键拓扑指标：
- 图密度、总权重、节点度分布
- Stoer-Wagner全局最小割
- 边权重分布统计
- ASCII可视化矩阵(可选)

#### mincut - 图分割

**目的**: 识别脑网络的功能模块边界。

**双模式**:
- 标准模式: Stoer-Wagner两路割
- 多路模式(-k): 递归归一化割，支持k>2分区

#### pipeline - 端到端流水线

**目的**: 演示完整的数据处理链路，7步流程：

```
[1] 生成模拟数据 → [2] 带通滤波(1-100Hz) → [3] PLV连接图构建
      ↓
[4] 最小割计算 → [5] 拓扑/谱嵌入 → [6] 认知状态解码 → [7] 结果展示
```

**认知状态分类**: Rest, Focused, MotorPlanning, 等10+状态

#### export - 格式导出

**目的**: 与外部可视化工具集成。

| 格式 | 用途 | 结构 |
|-----|------|------|
| d3 | D3.js力导向图 | {nodes, links, metadata} |
| dot | Graphviz渲染 | graph brain { ... } |
| gexf | Gephi/Gephi兼容 | XML图交换格式 |
| csv | 边列表分析 | source,target,weight,... |
| rvf | RuVector二进制 | 自定义二进制格式 |

#### witness - 能力见证

**目的**: 密码学证明系统能力通过测试。

**机制**:
- Ed25519数字签名
- 能力清单哈希
- 公钥嵌入用于第三方验证

---

## 3. 具体技术实现

### 3.1 CLI结构定义

```rust
// main.rs 第7-93行
#[derive(Parser)]
#[command(name = "ruv-neural")]
#[command(about = "rUv Neural — Brain Topology Analysis System")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
    #[arg(short, long, action = clap::ArgAction::Count)]
    verbose: u8,  // -v/-vv/-vvv 日志级别
}

#[derive(Subcommand)]
enum Commands {
    Simulate { channels: usize, duration: f64, sample_rate: f64, output: Option<String> },
    Analyze { input: String, ascii: bool, csv: Option<String> },
    Mincut { input: String, k: Option<usize> },
    Pipeline { channels: usize, duration: f64, dashboard: bool },
    Export { input: String, format: String, output: String },
    Info,
    Witness { output: Option<PathBuf>, verify: Option<PathBuf> },
}
```

### 3.2 日志初始化机制

```rust
// main.rs 第95-106行
fn init_tracing(verbose: u8) {
    let level = match verbose {
        0 => tracing::Level::WARN,
        1 => tracing::Level::INFO,
        2 => tracing::Level::DEBUG,
        _ => tracing::Level::TRACE,
    };
    tracing_subscriber::fmt()
        .with_max_level(level)
        .with_target(false)
        .init();
}
```

### 3.3 命令分发逻辑

```rust
// main.rs 第108-148行
#[tokio::main]
async fn main() {
    let cli = Cli::parse();
    init_tracing(cli.verbose);

    let result = match cli.command {
        Commands::Simulate { ... } => commands::simulate::run(...),
        Commands::Analyze { ... } => commands::analyze::run(...),
        Commands::Mincut { ... } => commands::mincut::run(...),
        Commands::Pipeline { ... } => commands::pipeline::run(...),
        Commands::Export { ... } => commands::export::run(...),
        Commands::Info => { commands::info::run(); Ok(()) }
        Commands::Witness { ... } => commands::witness::run(...),
    };

    if let Err(e) = result {
        eprintln!("Error: {e}");
        std::process::exit(1);
    }
}
```

### 3.4 关键命令实现细节

#### simulate.rs - 信号生成算法

```rust
// commands/simulate.rs 第77-123行
fn generate_neural_data(channels: usize, num_samples: usize, sample_rate: f64) 
    -> Vec<Vec<f64>> {
    for ch in 0..channels {
        let phase_offset = (ch as f64) * PI / (channels as f64);
        // LCG: 6364136223846793005 乘数，1442695040888963407 增量
        let mut rng_state: u64 = (ch as u64).wrapping_mul(6364136223846793005).wrapping_add(1);
        
        for i in 0..num_samples {
            let t = i as f64 / sample_rate;
            let alpha = 50.0 * (2.0 * PI * 10.0 * t + phase_offset).sin();
            let beta = 30.0 * (2.0 * PI * 20.0 * t + phase_offset * 1.3).sin();
            let gamma = 15.0 * (2.0 * PI * 40.0 * t + phase_offset * 0.7).sin();
            
            // Box-Muller高斯噪声
            rng_state = rng_state.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
            let u1 = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
            // ... 噪声计算
        }
    }
}
```

#### pipeline.rs - 完整数据流

```rust
// commands/pipeline.rs 第17-128行
pub fn run(channels: usize, duration: f64, dashboard: bool) -> Result<(), Box<dyn Error>> {
    // [1] 生成数据
    let raw_data = generate_data(channels, num_samples, sample_rate);
    let ts = MultiChannelTimeSeries::new(raw_data.clone(), sample_rate, 0.0)?;

    // [2] 带通滤波 (Butterworth IIR, SOS形式)
    let filter = BandpassFilter::new(4, 1.0, 100.0, sample_rate);
    let filtered: Vec<Vec<f64>> = raw_data.iter()
        .map(|ch| filter.process(ch))
        .collect();

    // [3] PLV连接图构建
    let graph = build_plv_graph(&filtered, sample_rate);

    // [4] Stoer-Wagner最小割
    let mc = stoer_wagner_mincut(&graph)?;

    // [5] 嵌入生成
    let embedder = TopologyEmbedder::new();
    let embedding = embedder.embed_graph(&graph)?;
    let spectral_emb = SpectralEmbedder::new(spectral_dim).embed_graph(&graph)?;

    // [6] 认知状态解码
    let decoder = build_default_decoder();
    let metrics = TopologyMetrics { ... };
    let (state, confidence) = decoder.decode(&metrics);

    // [7] 结果展示
    print_dashboard(&ts, &graph, &mc, &metrics);
}
```

#### witness.rs - Ed25519签名机制

```rust
// commands/witness.rs 第7-91行
pub fn run(output: Option<PathBuf>, verify: Option<PathBuf>) -> Result<(), Box<dyn Error>> {
    if let Some(path) = verify {
        // 验证模式
        let bundle: WitnessBundle = serde_json::from_str(&json)?;
        let digest_ok = bundle.verify_digest();
        match bundle.verify() {  // Ed25519验证
            Ok(true) => println!("  Ed25519 signature: PASS"),
            Ok(false) => println!("  Ed25519 signature: FAIL"),
            Err(e) => println!("  Ed25519 signature: ERROR ({e})"),
        }
    } else {
        // 生成模式
        let caps = attest_capabilities();  // 33项能力声明
        let bundle = WitnessBundle::new(version, commit, 333, 333, 0, caps);
        // 自动签名，公钥嵌入
    }
}
```

### 3.5 核心数据结构

#### BrainGraph (图结构)

```rust
// ruv-neural-core/src/graph.rs 第44-56行
#[derive(Debug, Clone, Serialize, Deserialize)]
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

#### MincutResult (割结果)

```rust
// ruv-neural-core/src/topology.rs 第6-18行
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

#### WitnessBundle (见证包)

```rust
// ruv-neural-core/src/witness.rs 第27-51行
pub struct WitnessBundle {
    pub version: String,
    pub timestamp: String,
    pub commit: String,
    pub total_tests: u32,
    pub tests_passed: u32,
    pub capabilities: Vec<CapabilityAttestation>,
    pub capabilities_digest: String,  // SHA-256
    pub signature: String,            // Ed25519 hex
    pub public_key: String,           // Ed25519 hex
}
```

### 3.6 关键算法

#### Stoer-Wagner最小割 (O(V³))

```rust
// ruv-neural-mincut/src/stoer_wagner.rs 第20-84行
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult> {
    let n = graph.num_nodes;
    let adj = graph.adjacency_matrix();
    let mut w = adj;  // 工作矩阵
    let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();
    let mut active = vec![true; n];

    for _ in 0..(n - 1) {
        // 最小割阶段：贪心添加最紧密连接节点
        let phase = minimum_cut_phase(&w, &active, &merged)?;
        
        if phase.cut_of_the_phase < best_cut_value {
            best_cut_value = phase.cut_of_the_phase;
            best_partition = phase.last_merged_group;
        }
        
        // 合并最后两个顶点
        merge_vertices(&mut w, &mut merged, &mut active, 
                      phase.second_last, phase.last);
    }
    // ...
}
```

#### PLV (相位锁定值) 计算

```rust
// ruv-neural-signal/src/connectivity.rs 第64-99行
pub fn phase_locking_value(signal_a: &[f64], signal_b: &[f64], 
                          sample_rate: f64, band: FrequencyBand) -> f64 {
    let (low, high) = band.range_hz();
    let bp = BandpassFilter::new(2, low, high, sample_rate);
    
    let filtered_a = bp.apply(signal_a);
    let filtered_b = bp.apply(signal_b);
    
    let analytic_a = hilbert_transform(&filtered_a);
    let analytic_b = hilbert_transform(&filtered_b);
    
    // PLV = |mean(exp(j*(phase_a - phase_b)))|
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

---

## 4. 关键代码路径与文件引用

### 4.1 调用层级图

```
main.rs
├── commands/mod.rs
│   ├── simulate.rs ───────┐
│   ├── analyze.rs ────────┤
│   ├── mincut.rs ─────────┤
│   ├── pipeline.rs ───────┤
│   ├── export.rs ─────────┤
│   ├── info.rs ───────────┤
│   └── witness.rs ────────┘
│                          │
└── 依赖注入                ▼
    ├── ruv-neural-core ───► graph.rs, topology.rs, signal.rs, witness.rs
    ├── ruv-neural-sensor ─► simulator.rs
    ├── ruv-neural-signal ─► filter.rs, connectivity.rs
    ├── ruv-neural-graph ───► (图构造)
    ├── ruv-neural-mincut ──► stoer_wagner.rs, multiway.rs
    ├── ruv-neural-embed ───► topology_embed.rs, spectral_embed.rs
    ├── ruv-neural-decoder ─► threshold_decoder.rs
    └── ruv-neural-memory ──► (HNSW索引)
```

### 4.2 文件引用表

| 文件路径 | 职责 | 被main.rs引用方式 |
|---------|------|------------------|
| `commands/mod.rs` | 命令模块声明 | `mod commands;` |
| `commands/simulate.rs` | 合成数据生成 | `commands::simulate::run()` |
| `commands/analyze.rs` | 图分析 | `commands::analyze::run()` |
| `commands/mincut.rs` | 最小割计算 | `commands::mincut::run()` |
| `commands/pipeline.rs` | 端到端流水线 | `commands::pipeline::run()` |
| `commands/export.rs` | 格式导出 | `commands::export::run()` |
| `commands/info.rs` | 系统信息 | `commands::info::run()` |
| `commands/witness.rs` | 见证包 | `commands::witness::run()` |
| `Cargo.toml` | 依赖声明 | 编译时解析 |

### 4.3 外部crate依赖

```toml
# ruv-neural-cli/Cargo.toml
[dependencies]
ruv-neural-core = { workspace = true }      # 核心类型
ruv-neural-sensor = { workspace = true }    # 传感器模拟
ruv-neural-signal = { workspace = true }    # 信号处理
ruv-neural-graph = { workspace = true }     # 图构造
ruv-neural-mincut = { workspace = true }    # 最小割算法
ruv-neural-embed = { workspace = true }     # 嵌入生成
ruv-neural-memory = { workspace = true }    # 向量存储
ruv-neural-decoder = { workspace = true }   # 状态解码
ruv-neural-viz = { workspace = true }       # 可视化
clap = { workspace = true }                 # CLI解析
serde = { workspace = true }                # 序列化
tracing = { workspace = true }              # 日志
tokio = { workspace = true }                # 异步运行时
```

---

## 5. 依赖与外部交互

### 5.1 内部crate依赖图

```
ruv-neural-cli
│
├─► ruv-neural-core (零依赖，基础类型)
│   ├─► graph: BrainGraph, BrainEdge, ConnectivityMetric
│   ├─► topology: MincutResult, CognitiveState, TopologyMetrics
│   ├─► signal: MultiChannelTimeSeries, FrequencyBand
│   ├─► brain: Atlas, BrainRegion
│   ├─► embedding: NeuralEmbedding
│   ├─► witness: WitnessBundle, CapabilityAttestation
│   └─► traits: 核心trait定义
│
├─► ruv-neural-signal (依赖: core)
│   ├─► filter: BandpassFilter (Butterworth IIR SOS)
│   ├─► connectivity: phase_locking_value, coherence
│   └─► hilbert: hilbert_transform
│
├─► ruv-neural-mincut (依赖: core)
│   ├─► stoer_wagner: O(V³)全局最小割
│   ├─► multiway: 递归归一化割
│   └─► spectral_cut: 谱二分
│
├─► ruv-neural-embed (依赖: core)
│   ├─► topology_embed: 手工拓扑特征
│   └─► spectral_embed: 拉普拉斯特征向量
│
└─► ruv-neural-decoder (依赖: core)
    └─► threshold_decoder: 阈值规则分类
```

### 5.2 外部库依赖

| crate | 用途 | 版本约束 |
|-------|------|---------|
| `clap` | 命令行解析 | workspace |
| `serde`/`serde_json` | 序列化 | workspace |
| `tracing`/`tracing-subscriber` | 结构化日志 | workspace |
| `tokio` | 异步运行时 | workspace |
| `ed25519-dalek` | 数字签名 | (core依赖) |
| `sha2` | SHA-256哈希 | (core依赖) |
| `rustfft` | FFT计算 | (signal依赖) |
| `num-complex` | 复数运算 | (signal依赖) |

### 5.3 数据流与IO

```
输入流:
  命令行参数 → clap解析 → Commands枚举 → 命令处理器

文件IO:
  simulate: 可选JSON输出 (MultiChannelTimeSeries)
  analyze:  读取BrainGraph JSON, 可选CSV输出
  mincut:   读取BrainGraph JSON
  pipeline: 无文件IO (纯内存处理)
  export:   读取BrainGraph JSON, 输出d3/dot/gexf/csv/rvf
  witness:  读取/写入WitnessBundle JSON

网络IO:
  无直接网络IO (纯离线工具)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体描述 | 影响级别 |
|---------|---------|---------|
| **输入验证** | 依赖serde反序列化，复杂JSON可能导致DOS | 中 |
| **内存使用** | pipeline命令全量加载数据到内存 | 中 |
| **数值稳定** | PLV计算中Hilbert变换对短信号敏感 | 低 |
| **并发安全** | 无共享状态，但tokio运行时未充分利用 | 低 |
| **密码学** | witness每次生成新密钥对，无法长期验证 | 中 |

### 6.2 边界条件

```rust
// simulate命令边界
channels: usize     // 无上限，但受内存限制
duration: f64      // 必须 > 0
sample_rate: f64   // 必须 > 0
num_samples = duration * sample_rate  // 必须 >= 1

// analyze/mincut/export命令边界
input文件必须存在且为有效BrainGraph JSON
graph.num_nodes >= 2  // mincut要求

// pipeline命令边界
channels >= 2         // 否则PLV无意义
duration >= 0.001     // 至少1个样本@1000Hz

// witness验证边界
公钥必须在bundle中，无法关联到固定身份
```

### 6.3 改进建议

#### 高优先级

1. **流式处理支持**
   ```rust
   // 当前: 全量加载
   let data = generate_data(channels, num_samples, sample_rate);
   
   // 建议: 支持分块流式处理
   let stream = DataStream::new(channels, chunk_size);
   while let Some(chunk) = stream.next() { ... }
   ```

2. **固定witness密钥**
   ```rust
   // 当前: 每次随机生成
   let signing_key = SigningKey::generate(&mut OsRng);
   
   // 建议: 从环境变量或文件加载固定密钥
   let signing_key = load_signing_key_from_env()?;
   ```

3. **输入大小限制**
   ```rust
   // 添加最大文件大小检查
   const MAX_GRAPH_SIZE: usize = 100_000_000; // 100MB
   ```

#### 中优先级

4. **并行处理**
   ```rust
   // PLV计算可并行化
   let matrix: Vec<Vec<f64>> = (0..n).into_par_iter()
       .map(|i| compute_plv_row(i))
       .collect();
   ```

5. **进度指示器**
   ```rust
   // pipeline命令执行时间较长，添加进度条
   let pb = ProgressBar::new(num_steps);
   for step in pipeline_steps { pb.inc(1); }
   ```

6. **配置文件支持**
   ```rust
   // 支持从文件加载复杂配置
   ruv-neural --config pipeline.yaml pipeline
   ```

#### 低优先级

7. **交互式TUI模式**
   - 使用`ratatui`提供实时可视化仪表板

8. **插件系统**
   - 支持动态加载自定义解码器/嵌入器

9. **Web服务封装**
   - 将CLI功能封装为REST API

### 6.4 测试覆盖

当前测试(位于main.rs 150-301行):
- CLI结构验证: `verify_cli()`
- 参数解析: simulate/analyze/mincut/pipeline/export/info/verbose

建议补充:
- 集成测试: 完整流水线端到端
- 性能测试: 大规模图处理基准
- 模糊测试: 输入边界条件

---

## 7. 附录

### 7.1 相关文档索引

| 文档 | 路径 |
|-----|------|
| 核心类型 | `ruv-neural-core/src/lib.rs` |
| 图类型 | `ruv-neural-core/src/graph.rs` |
| 拓扑类型 | `ruv-neural-core/src/topology.rs` |
| 信号类型 | `ruv-neural-core/src/signal.rs` |
| 见证实现 | `ruv-neural-core/src/witness.rs` |
| 集成测试 | `tests/integration.rs` |

### 7.2 版本信息

- **CLI版本**: 与workspace版本一致 (通过`env!("CARGO_PKG_VERSION")`)
- **Rust Edition**: 2021 (workspace配置)
- **最低Rust版本**: 未明确指定，建议使用1.70+

---

*文档结束*
