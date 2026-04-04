# ruv-neural-cli 深度研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli`  
**研究范围**: 代码、配置、测试、依赖上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位

`ruv-neural-cli` 是 **rUv Neural** 脑拓扑分析系统的命令行入口点，提供完整的端到端神经数据处理流水线。它是用户与底层 Rust 神经网络分析库交互的主要界面。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **数据模拟** | 生成合成多通道神经传感器数据（模拟 Alpha/Beta/Gamma 节律） |
| **图分析** | 加载脑连接图，计算拓扑指标（密度、度分布、最小割） |
| **最小割计算** | 执行 Stoer-Wagner 全局最小割或多路分割算法 |
| **完整流水线** | 端到端处理：模拟 → 滤波 → PLV 连接图 → 最小割 → 嵌入 → 解码 |
| **格式导出** | 支持 D3.js、Graphviz DOT、GEXF、CSV、RVF 五种导出格式 |
| **系统信息** | 显示 crate 版本、功能特性、平台信息 |
| **能力见证** | 生成/验证 Ed25519 签名的能力证明包 |

### 1.3 使用场景

- **研究人员**: 分析脑磁图/脑电图数据的功能连接模式
- **开发者**: 验证神经网络算法的正确性和性能
- **临床**: 认知状态解码（休息/专注/运动规划等）
- **可视化**: 导出到 D3.js 或 Graphviz 进行交互式探索

---

## 2. 功能点目的

### 2.1 命令概览

```
ruv-neural
├── simulate    # 生成合成神经数据
├── analyze     # 分析脑连接图拓扑
├── mincut      # 计算最小割/多路分割
├── pipeline    # 执行完整处理流水线
├── export      # 导出图为多种格式
├── info        # 显示系统信息
└── witness     # 生成/验证能力见证包
```

### 2.2 各命令详细目的

#### `simulate` - 神经数据合成

**目的**: 在没有真实传感器硬件的情况下生成测试数据。

**生成信号组成**:
- Alpha 节律: 10 Hz 正弦波，50 fT 幅度
- Beta 节律: 20 Hz 正弦波，30 fT 幅度  
- Gamma 节律: 40 Hz 正弦波，15 fT 幅度
- 白噪声: ~10 fT/√Hz 密度（Box-Muller 高斯近似）

**关键参数**:
- `-c, --channels`: 通道数（默认 64）
- `-d, --duration`: 持续时间秒数（默认 10.0）
- `-s, --sample-rate`: 采样率 Hz（默认 1000.0）
- `-o, --output`: 输出 JSON 文件路径

#### `analyze` - 图拓扑分析

**目的**: 计算并显示脑连接图的关键拓扑指标。

**输出指标**:
- 节点/边数量、密度、总权重
- 度统计（均值/最小/最大）
- Stoer-Wagner 最小割值和分区平衡比
- 边权重分布

**可视化选项**:
- `--ascii`: 20x20 ASCII 邻接矩阵可视化
- `--csv <path>`: 导出节点级指标到 CSV

#### `mincut` - 最小割计算

**目的**: 将脑网络分割为功能模块。

**算法支持**:
- **默认**: Stoer-Wagner O(V³) 全局最小割（2 路分割）
- **`-k <n>`**: 递归归一化割多路分割（k ≥ 2）

**输出**:
- 割值、分区节点列表、割边详情
- ASCII 分区布局可视化

#### `pipeline` - 端到端流水线

**目的**: 一键执行从原始信号到认知状态解码的完整流程。

**7 步处理流程**:
1. 生成合成传感器数据
2. 带通滤波（1-100 Hz，4 阶 Butterworth）
3. PLV 连接图构建（阈值 0.3）
4. Stoer-Wagner 最小割计算
5. 拓扑嵌入 + 谱嵌入生成
6. 阈值解码器认知状态分类
7. 结果汇总（支持 `--dashboard` ASCII 仪表板）

**预定义认知状态**:
- `Rest`: 休息（mincut 0-5，模块度 0.2-0.6）
- `Focused`: 专注（mincut 3-15，模块度 0.4-0.8）
- `MotorPlanning`: 运动规划（mincut 2-10，模块度 0.3-0.7）

#### `export` - 格式导出

**目的**: 将脑连接图转换为外部可视化工具支持的格式。

| 格式 | 用途 | 关键特性 |
|------|------|----------|
| `d3` | D3.js 力导向图 | nodes/links 结构，含元数据 |
| `dot` | Graphviz | 节点大小映射度，边宽映射权重 |
| `gexf` | Gephi | 标准图交换 XML 格式 |
| `csv` | 数据分析 | 边列表（source,target,weight,metric,band） |
| `rvf` | RuVector 二进制 | 完整邻接矩阵 + 元数据 |

#### `witness` - 能力见证

**目的**: 密码学证明系统能力集，用于供应链验证。

**机制**:
- 生成 Ed25519 密钥对
- 对能力清单计算 SHA-256 摘要
- Ed25519 签名摘要
- 验证模式检查签名完整性和篡改

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### CLI 参数结构 (`main.rs`)

```rust
#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
    #[arg(short, long, action = clap::ArgAction::Count)]
    verbose: u8,  // -v/-vv/-vvv 控制日志级别
}

#[derive(Subcommand)]
enum Commands {
    Simulate { channels: usize, duration: f64, sample_rate: f64, output: Option<String> },
    Analyze { input: String, ascii: bool, csv: Option<String> },
    Mincut { input: String, k: Option<usize> },
    Pipeline { channels: usize, duration: f64, dashboard: bool },
    Export { input: String, format: String, output: String },
    Info,
    Witness { output: Option<String>, verify: Option<PathBuf> },
}
```

#### 核心依赖类型

**BrainGraph** (`ruv_neural_core::graph`):
```rust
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
    pub metric: ConnectivityMetric,  // PLV, Coherence, etc.
    pub frequency_band: FrequencyBand,  // Alpha, Beta, Gamma, etc.
}
```

**MincutResult** (`ruv_neural_core::topology`):
```rust
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}
```

### 3.2 关键流程实现

#### 3.2.1 合成数据生成 (`simulate.rs`)

**确定性 LCG 随机数生成**:
```rust
let mut rng_state: u64 = (ch as u64).wrapping_mul(6364136223846793005).wrapping_add(1);
// ... 每次迭代
rng_state = rng_state.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
let u1 = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
```

**Box-Muller 高斯变换**:
```rust
let gaussian = if u1 > 1e-15 {
    (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos()
} else { 0.0 };
```

#### 3.2.2 Stoer-Wagner 算法 (`mincut.rs` 调用)

**算法复杂度**: O(V³) - 适合小到中等规模脑网络（< 1000 节点）

**核心流程**:
1. 构建邻接矩阵
2. 执行 n-1 个"最小割阶段"
3. 每个阶段：贪心增长集合 A，记录最后加入顶点的割值
4. 合并最后两个顶点，继续下一阶段
5. 返回所有阶段中的最小割

**代码路径**: `ruv_neural_mincut::stoer_wagner::stoer_wagner_mincut()`

#### 3.2.3 PLV 连接图构建 (`pipeline.rs`)

**流程**:
```rust
for i in 0..n {
    for j in (i + 1)..n {
        let plv = phase_locking_value(&channels[i], &channels[j], sample_rate, FrequencyBand::Alpha);
        if plv > 0.3 {  // 阈值过滤
            edges.push(BrainEdge { source: i, target: j, weight: plv, ... });
        }
    }
}
```

**PLV 计算** (`ruv_neural_signal::connectivity`):
1. 带通滤波（Butterworth 2 阶）
2. Hilbert 变换提取解析信号
3. 计算瞬时相位差
4. 相位差向量的平均幅度

#### 3.2.4 拓扑嵌入生成 (`pipeline.rs`)

**TopologyEmbedder 特征向量**:
- 最小割估计（最小节点度）
- 模块度估计（贪心二分）
- 全局效率（平均逆最短路径）
- 局部效率
- 图熵（边权重分布的香农熵）
- Fiedler 值估计（代数连通性）
- 度统计（均值/标准差/最大/最小）
- 图密度、聚类系数、连通分量数

**总维度**: 12-14 维（取决于配置）

#### 3.2.5 阈值解码 (`threshold_decoder.rs`)

**评分机制**:
```rust
fn range_score(value: f64, (lo, hi): (f64, f64)) -> f64 {
    if value >= lo && value <= hi { return 1.0; }
    let range_width = (hi - lo).abs().max(1e-10);
    let distance = if value < lo { lo - value } else { value - hi };
    (-distance / range_width).exp()  // 指数衰减
}
```

**决策**: 选择四个指标（mincut、modularity、efficiency、entropy）平均得分最高的状态。

### 3.3 协议与格式

#### RVF (RuVector File) 格式

**头部结构** (22 字节):
```
[0..4]   magic: [0x52, 0x56, 0x46, 0x00]  // "RVF\0"
[4]      version: 1
[5]      data_type: enum (BrainGraph=0, NeuralEmbedding=1, ...)
[6..10]  num_entries: u32
[10..14] reserved: u32
[14..18] embedding_dim: u32
[18..22] payload_length: u32
```

**随后**: JSON 元数据 + 二进制数据负载

#### Witness Bundle 结构

```json
{
  "version": "1.0.0",
  "timestamp": "epoch:1712300000",
  "commit": "abc123",
  "workspace_version": "0.1.0",
  "total_tests": 333,
  "tests_passed": 333,
  "tests_failed": 0,
  "capabilities": [...],
  "capabilities_digest": "sha256_hex",
  "signature": "ed25519_sig_hex",
  "public_key": "ed25519_pubkey_hex"
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 目录结构

```
ruv-neural-cli/
├── Cargo.toml              # 包配置，定义 ruv-neural 二进制
├── src/
│   ├── main.rs             # CLI 入口、命令分发、初始化
│   └── commands/
│       ├── mod.rs          # 命令模块声明
│       ├── simulate.rs     # 合成数据生成
│       ├── analyze.rs      # 图分析 + ASCII 可视化
│       ├── mincut.rs       # 最小割计算 + 分区可视化
│       ├── pipeline.rs     # 端到端流水线
│       ├── export.rs       # 多格式导出
│       ├── info.rs         # 系统信息展示
│       └── witness.rs      # 能力见证生成/验证
```

### 4.2 关键代码路径

| 功能 | 文件 | 关键函数/行 |
|------|------|-------------|
| CLI 解析 | `main.rs:1-93` | `Cli` 结构，`Commands` 枚举 |
| 日志初始化 | `main.rs:95-106` | `init_tracing()` |
| 命令分发 | `main.rs:108-148` | `match cli.command` |
| 数据生成 | `simulate.rs:76-123` | `generate_neural_data()` |
| 图加载 | `analyze.rs:14-19` | `fs::read_to_string()` + `serde_json::from_str()` |
| 度计算 | `analyze.rs:33-42` | `graph.node_degree()` |
| ASCII 矩阵 | `analyze.rs:94-135` | `print_ascii_graph()` |
| CSV 导出 | `analyze.rs:138-159` | `write_csv()` |
| 最小割调用 | `mincut.rs:44-45` | `stoer_wagner_mincut()` |
| 多路分割 | `mincut.rs:25-26` | `multiway_cut()` |
| 分区可视化 | `mincut.rs:69-104` | `print_partition_ascii()` |
| 流水线步骤 | `pipeline.rs:28-127` | `run()` 函数 7 步注释 |
| PLV 图构建 | `pipeline.rs:162-189` | `build_plv_graph()` |
| 模块度估计 | `pipeline.rs:192-218` | `estimate_modularity()` |
| 效率估计 | `pipeline.rs:221-242` | `estimate_efficiency()` |
| 熵估计 | `pipeline.rs:245-258` | `estimate_entropy()` |
| 解码器配置 | `pipeline.rs:261-295` | `build_default_decoder()` |
| 仪表板 | `pipeline.rs:298-344` | `print_dashboard()` |
| D3 导出 | `export.rs:48-86` | `export_d3()` |
| DOT 导出 | `export.rs:89-118` | `export_dot()` |
| GEXF 导出 | `export.rs:121-149` | `export_gexf()` |
| CSV 导出 | `export.rs:152-161` | `export_csv()` |
| RVF 导出 | `export.rs:164-177` | `export_rvf()` |
| 见证生成 | `witness.rs:54-88` | `WitnessBundle::new()` |
| 见证验证 | `witness.rs:11-53` | `bundle.verify_full()` |

### 4.3 测试覆盖

**单元测试位置**:
- `main.rs:150-301` - CLI 解析测试（7 个测试）
- `simulate.rs:125-156` - 数据生成测试（3 个测试）
- `analyze.rs:161-237` - 图分析测试（2 个测试）
- `mincut.rs:106-184` - 最小割测试（2 个测试）
- `pipeline.rs:346-377` - 流水线测试（4 个测试）
- `export.rs:179-280` - 导出测试（6 个测试）
- `info.rs:58-66` - 信息测试（1 个测试）

---

## 5. 依赖与外部交互

### 5.1 内部依赖树

```
ruv-neural-cli
├── ruv-neural-core         # 核心类型（BrainGraph、MincutResult 等）
│   ├── brain.rs            # Atlas、BrainRegion
│   ├── graph.rs            # BrainGraph、BrainEdge、ConnectivityMetric
│   ├── signal.rs           # MultiChannelTimeSeries、FrequencyBand
│   ├── topology.rs         # MincutResult、CognitiveState、TopologyMetrics
│   ├── embedding.rs        # NeuralEmbedding、EmbeddingTrajectory
│   ├── witness.rs          # WitnessBundle、CapabilityAttestation
│   └── traits.rs           # EmbeddingGenerator、StateDecoder 等 trait
├── ruv-neural-sensor       # 传感器类型定义
├── ruv-neural-signal       # 信号处理
│   ├── connectivity.rs     # phase_locking_value、coherence
│   ├── filter.rs           # BandpassFilter、SignalProcessor trait
│   └── hilbert.rs          # hilbert_transform
├── ruv-neural-graph        # 图构建和分析
├── ruv-neural-mincut       # 最小割算法
│   ├── stoer_wagner.rs     # stoer_wagner_mincut()
│   ├── multiway.rs         # multiway_cut()
│   └── normalized.rs       # normalized_cut()
├── ruv-neural-embed        # 图嵌入
│   ├── topology_embed.rs   # TopologyEmbedder
│   └── spectral_embed.rs   # SpectralEmbedder
├── ruv-neural-memory       # 记忆存储（HNSW 索引）
├── ruv-neural-decoder      # 认知状态解码
│   └── threshold_decoder.rs # ThresholdDecoder、TopologyThreshold
└── ruv-neural-viz          # 可视化（未直接调用，通过 export 实现）
```

### 5.2 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `clap` | CLI 参数解析 | 4.4 |
| `serde` | 序列化/反序列化 | 1.0 |
| `serde_json` | JSON 处理 | 1.0 |
| `tracing` | 结构化日志 | 0.1 |
| `tracing-subscriber` | 日志输出格式化 | 0.3 |
| `tokio` | 异步运行时（当前未深度使用） | 1.35 |

### 5.3 数据流

```
[simulate] → MultiChannelTimeSeries (JSON)
     ↓
[pipeline] → BandpassFilter → PLV connectivity → BrainGraph
     ↓
[analyze/mincut] → Stoer-Wagner → MincutResult
     ↓
[pipeline] → TopologyEmbedder/SpectralEmbedder → NeuralEmbedding
     ↓
[pipeline] → ThresholdDecoder → (CognitiveState, confidence)
     ↓
[export] → D3/DOT/GEXF/CSV/RVF
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法复杂度风险

| 组件 | 复杂度 | 风险 |
|------|--------|------|
| Stoer-Wagner | O(V³) | 节点 > 1000 时性能急剧下降 |
| PLV 全对计算 | O(C² × N log N) | 通道数 > 256 时计算成本高 |
| 拓扑嵌入 | O(V³) | Floyd-Warshall 风格效率计算 |
| 谱嵌入 | O(k × V² × iter) | 幂迭代次数影响精度 |

**缓解**: 当前设计针对的是典型脑网络规模（68-400 节点），大规模网络需要近似算法。

#### 6.1.2 数值稳定性

- **Box-Muller**: `u1 > 1e-15` 检查防止 `ln(0)`
- **PLV 计算**: `contains_non_finite()` 检查拒绝 NaN/Inf 输入
- **滤波器**: 双精度 SOS 实现，零相位 filtfilt 减少数值误差

#### 6.1.3 安全边界

- **文件 I/O**: 使用标准库，无 unsafe 代码块
- **Ed25519**: 使用 `ed25519-dalek` crate，标准实现
- **路径遍历**: 依赖操作系统权限，无显式路径净化

### 6.2 边界条件

#### 6.2.1 输入边界

```rust
// simulate
channels >= 1
duration * sample_rate >= 1.0  // 至少一个样本

// analyze/mincut/export
graph.num_nodes >= 2  // 最小割需要至少 2 节点
valid JSON format

// mincut -k
k >= 2
k <= graph.num_nodes

// pipeline
channels >= 2  // 需要至少 2 通道计算 PLV
```

#### 6.2.2 显示边界

- ASCII 矩阵: 最大显示 20x20，超出显示 "..."
- 分区布局: 最大显示 40 节点，超出显示 "..."
- Sparkline: 最多 6 通道，每通道 50 个样本点

### 6.3 改进建议

#### 6.3.1 性能优化

1. **并行化 PLV 计算**:
   ```rust
   // 当前: 串行双重循环
   // 建议: 使用 rayon 并行化通道对计算
   use rayon::prelude::*;
   edges.par_iter_mut().for_each(|edge| { ... });
   ```

2. **增量最小割**:
   - 实现动态图的最小割更新算法（如 Stoer-Wagner 的增量版本）
   - 避免每次窗口重新计算

3. **稀疏矩阵表示**:
   - 当前使用密集邻接矩阵 O(V²)
   - 脑网络通常是稀疏的，使用 CSR/CSC 格式可显著节省内存

#### 6.3.2 功能扩展

1. **实时流处理**:
   - 当前 `pipeline` 是批处理模式
   - 添加 `stream` 命令支持实时数据流（WebSocket/串口）

2. **配置驱动流水线**:
   ```yaml
   # pipeline.yaml
   steps:
     - filter: { type: bandpass, low: 1, high: 100 }
     - connectivity: { metric: plv, band: alpha }
     - graph: { threshold: 0.3 }
     - mincut: { algorithm: stoer_wagner }
   ```

3. **批处理模式**:
   - 支持通配符输入（`*.json`）
   - 并行处理多个文件

#### 6.3.3 健壮性提升

1. **输入验证**:
   - 添加 JSON schema 验证
   - 检查边索引越界（当前仅依赖 `BrainGraph::validate()`）

2. **进度指示**:
   - 长时间操作（大图的 PLV 计算）添加进度条
   - 使用 `indicatif` crate

3. **错误上下文**:
   - 使用 `anyhow` 的 `.context()` 提供更详细的错误信息
   - 区分用户错误（无效输入）和内部错误

#### 6.3.4 测试增强

1. **集成测试**:
   - 添加端到端测试，验证完整流水线输出
   - 使用 `assert_cmd` 和 `predicates` 测试 CLI 行为

2. **性能基准**:
   - 添加 Criterion 基准测试
   - 跟踪关键操作（最小割、PLV 矩阵）的性能回归

3. **模糊测试**:
   - 使用 `proptest` 生成随机图输入
   - 验证算法在边界条件下的稳定性

### 6.4 架构建议

1. **插件系统**:
   - 定义 `Command` trait 允许外部 crate 扩展子命令
   - 使用动态链接或 WASM 运行时加载

2. **配置分层**:
   - 支持全局配置（`~/.config/ruv-neural/config.toml`）
   - 项目本地配置覆盖全局设置

3. **输出格式化**:
   - 添加 `--output-format json` 支持机器可读输出
   - 便于脚本集成和自动化测试

---

## 7. 总结

`ruv-neural-cli` 是一个功能完整的脑拓扑分析 CLI 工具，实现了从原始神经信号到认知状态解码的完整流水线。代码结构清晰，测试覆盖良好，算法实现正确。

**核心优势**:
- 模块化设计，易于扩展新命令
- 丰富的可视化输出（ASCII 图表、多格式导出）
- 密码学能力见证支持供应链验证

**主要限制**:
- 算法复杂度限制大规模网络处理能力
- 批处理模式，缺乏实时流处理能力
- 配置选项有限，主要通过命令行参数控制

**推荐优先级**:
1. 高: 添加 `--output-format json` 支持自动化
2. 中: 并行化 PLV 计算提升性能
3. 低: 实现配置驱动流水线
