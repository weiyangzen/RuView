# rUv Neural CLI Commands 研究文档

> 研究范围：`rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src/commands`
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-cli` 是 rUv Neural 脑拓扑分析系统的命令行入口点，位于整个工作空间的 CLI 层。该 crate 作为可执行二进制文件 (`ruv-neural`) 的宿主，提供用户与底层神经网络分析库的交互界面。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **命令路由** | 解析 CLI 参数并分发到对应子命令处理函数 |
| **数据模拟** | 生成合成神经传感器数据用于测试和演示 |
| **图分析** | 加载脑连接图并计算拓扑指标（密度、最小割、模块度等） |
| **图分割** | 执行 Stoer-Wagner 最小割或多路分割算法 |
| **格式导出** | 将脑图导出为多种可视化格式（D3.js、DOT、GEXF、CSV、RVF） |
| **端到端流水线** | 整合模拟→滤波→PLV建图→最小割→嵌入→解码的完整流程 |
| **能力证明** | 生成/验证 Ed25519 签名的能力见证包 |
| **系统信息** | 显示版本、功能列表和平台信息 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    ruv-neural-cli (CLI层)                    │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐           │
│  │simulate │ │ analyze │ │ mincut  │ │pipeline │  ...       │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘           │
└───────┼───────────┼───────────┼───────────┼─────────────────┘
        │           │           │           │
        ▼           ▼           ▼           ▼
┌─────────────────────────────────────────────────────────────┐
│  ruv-neural-signal  │  ruv-neural-mincut  │  ruv-neural-embed │
│  (信号处理/PLV)      │  (最小割算法)        │  (图嵌入)         │
└─────────────────────────────────────────────────────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
              ┌─────────────────────────┐
              │   ruv-neural-core       │
              │ (BrainGraph/Topology)   │
              └─────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 子命令概览

| 命令 | 文件 | 核心目的 |
|------|------|----------|
| `simulate` | `simulate.rs` | 生成带 Alpha/Beta/Gamma 节律和噪声的合成多通道神经数据 |
| `analyze` | `analyze.rs` | 加载脑图 JSON，计算并显示拓扑统计指标 |
| `mincut` | `mincut.rs` | 对脑图执行最小割分析（2-way Stoer-Wagner 或 k-way） |
| `pipeline` | `pipeline.rs` | 端到端演示：从原始信号到认知状态解码的完整流程 |
| `export` | `export.rs` | 将脑图转换为外部可视化工具兼容格式 |
| `witness` | `witness.rs` | 生成或验证 Ed25519 签名的能力证明包 |
| `info` | `info.rs` | 显示系统版本、可用功能和平台信息 |

### 2.2 各命令详细目的

#### simulate
- **输入**: 通道数、持续时间、采样率
- **输出**: 控制台摘要 + 可选 JSON 文件
- **算法**: 确定性 LCG 伪随机 + Box-Muller 高斯噪声
- **信号模型**: 
  - Alpha: 10Hz, 50fT 幅值
  - Beta: 20Hz, 30fT 幅值
  - Gamma: 40Hz, 15fT 幅值
  - 噪声: ~10fT/√Hz 白噪声

#### analyze
- **输入**: 脑图 JSON 文件路径
- **输出**: 节点/边统计、度分布、最小割值、ASCII 可视化
- **可选**: CSV 导出每节点指标
- **关键指标**: 密度、总权重、度均值/极值、边权重分布

#### mincut
- **输入**: 脑图 JSON 文件路径，可选 k 参数
- **输出**: 割值、分区节点列表、平衡率、ASCII 分区可视化
- **算法**: 
  - k=None: Stoer-Wagner O(V³) 全局最小割
  - k>2: 递归归一化割多路分割

#### pipeline
- **输入**: 通道数、持续时间、是否显示仪表板
- **输出**: 7 阶段处理结果的格式化摘要
- **处理链**:
  1. 生成模拟数据
  2. 带通滤波 (1-100Hz Butterworth IIR)
  3. PLV 连接性建图
  4. Stoer-Wagner 最小割
  5. 拓扑 + 谱嵌入
  6. 阈值解码器认知状态分类
  7. 结果汇总 (+ 可选 ASCII 仪表板)

#### export
- **输入**: 脑图 JSON、目标格式、输出路径
- **支持格式**:
  - `d3`: D3.js 力导向图 JSON
  - `dot`: Graphviz 图形描述
  - `gexf`: GEXF 1.3 图交换格式
  - `csv`: 边列表 CSV
  - `rvf`: RuVector 文件格式

#### witness
- **双模式**:
  - **生成模式**: 创建 Ed25519 签名的能力证明包
  - **验证模式**: 验证见证包的签名和摘要完整性
- **安全机制**: SHA-256 能力摘要 + Ed25519 签名 + 公钥嵌入

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### BrainGraph (核心图结构)
```rust
// 定义位置: ruv-neural-core/src/graph.rs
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
    pub metric: ConnectivityMetric,  // PLV, Coherence, AEC, etc.
    pub frequency_band: FrequencyBand, // Delta, Theta, Alpha, Beta, Gamma
}
```

#### MincutResult (最小割结果)
```rust
// 定义位置: ruv-neural-core/src/topology.rs
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}
```

#### MultiPartition (多路分割)
```rust
pub struct MultiPartition {
    pub partitions: Vec<Vec<usize>>,
    pub cut_value: f64,
    pub modularity: f64,  // Newman-Girvan 模块度
}
```

#### TopologyThreshold (阈值解码)
```rust
// 定义位置: ruv-neural-decoder/src/threshold_decoder.rs
pub struct TopologyThreshold {
    pub mincut_range: (f64, f64),
    pub modularity_range: (f64, f64),
    pub efficiency_range: (f64, f64),
    pub entropy_range: (f64, f64),
}
```

#### WitnessBundle (能力见证)
```rust
// 定义位置: ruv-neural-core/src/witness.rs
pub struct WitnessBundle {
    pub version: String,
    pub timestamp: String,
    pub commit: String,
    pub total_tests: u32,
    pub tests_passed: u32,
    pub tests_failed: u32,
    pub capabilities: Vec<CapabilityAttestation>,
    pub capabilities_digest: String,  // SHA-256
    pub signature: String,            // Ed25519 hex
    pub public_key: String,           // Ed25519 hex
}
```

### 3.2 关键算法实现

#### Stoer-Wagner 最小割 (ruv-neural-mincut)
```rust
// 文件: ruv-neural-mincut/src/stoer_wagner.rs
// 复杂度: O(V³)
// 核心流程:
// 1. 构建邻接矩阵
// 2. 执行 N-1 个"最小割阶段"
// 3. 每阶段：贪心增长集合 A，记录最后加入节点的割值
// 4. 合并最后两个节点，继续下一阶段
// 5. 返回所有阶段中最小的割值

pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult>
```

#### PLV (相位锁定值) 计算
```rust
// 文件: ruv-neural-signal/src/connectivity.rs
// PLV = |mean(exp(j * (phase_a - phase_b)))|
// 流程:
// 1. 带通滤波信号到目标频段
// 2. Hilbert 变换提取解析信号/瞬时相位
// 3. 计算相位差的复指数均值模长

pub fn phase_locking_value(
    signal_a: &[f64],
    signal_b: &[f64],
    sample_rate: f64,
    band: FrequencyBand,
) -> f64
```

#### Butterworth 带通滤波 (SOS 形式)
```rust
// 文件: ruv-neural-signal/src/filter.rs
// 设计步骤:
// 1. 预扭曲数字频率到模拟域
// 2. 设计 Butterworth 模拟原型极点
// 3. 双线性变换转换为数字二阶节 (SOS)
// 4. 前后向滤波实现零相位

pub struct BandpassFilter {
    pub order: usize,
    pub low_hz: f64,
    pub high_hz: f64,
    pub sample_rate: f64,
    hp_sections: Vec<SecondOrderSection>,
    lp_sections: Vec<SecondOrderSection>,
}
```

#### 拓扑嵌入生成
```rust
// 文件: ruv-neural-embed/src/topology_embed.rs
// 特征向量组成:
// - 最小割估计 (最小节点度)
// - 模块度估计 (贪心二分)
// - 全局/局部效率 (逆最短路径)
// - 图熵 (边权重分布香农熵)
// - Fiedler 值估计 (幂迭代)
// - 聚类系数
// - 连通分量数
// - 度统计 (均值/标准差/最大/最小)

pub struct TopologyEmbedder {
    pub include_mincut: bool,
    pub include_modularity: bool,
    pub include_efficiency: bool,
    pub include_degree_stats: bool,
}
```

#### 谱嵌入 (Laplacian 特征向量)
```rust
// 文件: ruv-neural-embed/src/spectral_embed.rs
// 算法:
// 1. 构建归一化 Laplacian: L_norm = I - D^{-1/2} A D^{-1/2}
// 2. 使用平移幂迭代提取前 k 小特征向量
// 3. 每特征向量提取 [均值, 标准差, 最小, 最大] 统计
// 4. 拼接为 4*k 维图级嵌入

pub struct SpectralEmbedder {
    pub dimension: usize,
    pub power_iterations: usize,
}
```

### 3.3 命令处理流程

#### main.rs 命令分发
```rust
#[tokio::main]
async fn main() {
    let cli = Cli::parse();
    init_tracing(cli.verbose);

    let result = match cli.command {
        Commands::Simulate { channels, duration, sample_rate, output } 
            => commands::simulate::run(channels, duration, sample_rate, output),
        Commands::Analyze { input, ascii, csv } 
            => commands::analyze::run(&input, ascii, csv),
        Commands::Mincut { input, k } 
            => commands::mincut::run(&input, k),
        Commands::Pipeline { channels, duration, dashboard } 
            => commands::pipeline::run(channels, duration, dashboard),
        Commands::Export { input, format, output } 
            => commands::export::run(&input, &format, &output),
        Commands::Info => { commands::info::run(); Ok(()) }
        Commands::Witness { output, verify } 
            => commands::witness::run(output.map(PathBuf::from), verify.map(PathBuf::from)),
    };
    // 错误处理...
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 命令模块文件

| 文件 | 行数 | 核心功能 |
|------|------|----------|
| `main.rs` | 301 | CLI 解析、命令分发、tracing 初始化 |
| `commands/mod.rs` | 9 | 子模块导出 |
| `commands/simulate.rs` | 156 | 合成数据生成 |
| `commands/analyze.rs` | 237 | 图分析 + CSV 导出 |
| `commands/mincut.rs` | 184 | 最小割计算 + ASCII 可视化 |
| `commands/pipeline.rs` | 377 | 端到端流水线 + 仪表板 |
| `commands/export.rs` | 280 | 多格式导出 |
| `commands/witness.rs` | 91 | 能力见证生成/验证 |
| `commands/info.rs` | 66 | 系统信息显示 |

### 4.2 依赖 crate 关键文件

| Crate | 关键文件 | 功能 |
|-------|----------|------|
| ruv-neural-core | `src/graph.rs` | BrainGraph、BrainEdge 定义 |
| ruv-neural-core | `src/topology.rs` | MincutResult、TopologyMetrics、CognitiveState |
| ruv-neural-core | `src/witness.rs` | WitnessBundle、CapabilityAttestation |
| ruv-neural-mincut | `src/stoer_wagner.rs` | Stoer-Wagner 算法实现 |
| ruv-neural-mincut | `src/multiway.rs` | 递归多路分割 |
| ruv-neural-signal | `src/connectivity.rs` | PLV、相干度计算 |
| ruv-neural-signal | `src/filter.rs` | Butterworth IIR 滤波器 |
| ruv-neural-embed | `src/topology_embed.rs` | 拓扑特征嵌入 |
| ruv-neural-embed | `src/spectral_embed.rs` | 谱嵌入 |
| ruv-neural-decoder | `src/threshold_decoder.rs` | 阈值解码器 |

### 4.3 测试覆盖

每个命令模块包含内联 `#[cfg(test)]` 测试：

| 模块 | 测试数量 | 关键测试 |
|------|----------|----------|
| simulate.rs | 3 | generate_correct_shape, simulate_writes_json |
| analyze.rs | 2 | analyze_from_json, analyze_with_csv |
| mincut.rs | 2 | mincut_two_way, mincut_multiway |
| pipeline.rs | 4 | pipeline_runs_end_to_end, plv_graph_has_edges |
| export.rs | 5 | export_d3_valid_json, export_all_formats |
| witness.rs | 0 | (依赖 core::witness 测试) |
| info.rs | 1 | info_runs_without_panic |
| main.rs | 7 | CLI 解析测试 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖

```toml
[dependencies]
ruv-neural-core = { workspace = true }      # 核心类型
ruv-neural-sensor = { workspace = true }    # 传感器模拟
ruv-neural-signal = { workspace = true }    # 信号处理/PLV
ruv-neural-graph = { workspace = true }     # 图构造
ruv-neural-mincut = { workspace = true }    # 最小割算法
ruv-neural-embed = { workspace = true }     # 图嵌入
ruv-neural-memory = { workspace = true }    # 记忆存储
ruv-neural-decoder = { workspace = true }   # 认知状态解码
ruv-neural-viz = { workspace = true }       # 可视化
clap = { workspace = true }                 # CLI 解析
serde = { workspace = true }                # 序列化
serde_json = { workspace = true }           # JSON 处理
tracing = { workspace = true }              # 日志追踪
tracing-subscriber = { workspace = true }   # 日志订阅
tokio = { workspace = true }                # 异步运行时
```

### 5.2 外部系统交互

| 交互类型 | 说明 |
|----------|------|
| **文件系统** | 读取/写入 JSON、CSV、RVF 等格式文件 |
| **标准输出** | 格式化表格、ASCII 可视化、进度信息 |
| **加密操作** | Ed25519 签名生成与验证 (ed25519-dalek) |
| **随机数** | 确定性 LCG + OS 随机源 (witness 密钥生成) |

### 5.3 数据流

```
┌─────────────────────────────────────────────────────────────────┐
│                         数据流图                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  simulate ──► MultiChannelTimeSeries (JSON)                     │
│       │                                                         │
│       ▼                                                         │
│  BandpassFilter ──► 滤波后信号                                   │
│       │                                                         │
│       ▼                                                         │
│  phase_locking_value ──► BrainGraph (JSON)                      │
│       │                                                         │
│       ├──► analyze ──► 拓扑统计 + CSV                           │
│       │                                                         │
│       ├──► mincut ──► MincutResult                              │
│       │                                                         │
│       ├──► export ──► D3/DOT/GEXF/CSV/RVF                       │
│       │                                                         │
│       └──► pipeline ──► TopologyEmbedder ──► ThresholdDecoder   │
│                              │                    │             │
│                              ▼                    ▼             │
│                        NeuralEmbedding      CognitiveState      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **内存使用** | 中 | `adjacency_matrix()` 分配 O(V²) 内存，大图可能 OOM |
| **算法复杂度** | 中 | Stoer-Wagner O(V³) 在 V>1000 时性能急剧下降 |
| **浮点精度** | 低 | 谱嵌入幂迭代可能不收敛或精度损失 |
| **JSON 兼容性** | 低 | 使用 serde_json，需注意浮点数精度 |
| **密钥安全** | 中 | WitnessBundle 每次生成新密钥对，无私钥持久化 |

### 6.2 边界条件

| 边界 | 当前行为 | 限制 |
|------|----------|------|
| 最小节点数 | Stoer-Wagner 要求 ≥2 节点 | 单节点图返回错误 |
| 最大显示节点 | ASCII 可视化限制 20-40 节点 | 大图截断显示 |
| PLV 阈值 | pipeline 中硬编码 0.3 | 无法通过 CLI 调整 |
| 滤波器阶数 | 硬编码 4 阶 Butterworth | 无法通过 CLI 调整 |
| 采样率 | pipeline 硬编码 1000Hz | 不支持变采样率 |

### 6.3 改进建议

#### 短期改进

1. **配置化参数**
   - 将 pipeline 中的硬编码参数（PLV 阈值、滤波器阶数、采样率）暴露为 CLI 参数
   - 支持配置文件加载默认参数

2. **性能优化**
   - 对大图使用稀疏矩阵表示替代稠密邻接矩阵
   - 实现 Stoer-Wagner 的优先队列优化版本 O(V² log V)

3. **输出增强**
   - 支持更多导出格式（GraphML、NetCDF）
   - 添加 HTML 交互式报告生成

#### 中期改进

4. **并行处理**
   - PLV 连接性矩阵计算可并行化（通道对独立）
   - 多图批量分析并行执行

5. **增量分析**
   - 支持时间序列图的增量最小割更新
   - 利用 ruv-neural-mincut 中的 DynamicMincutTracker

6. **可视化增强**
   - 集成 ruv-neural-viz 的力导向布局输出
   - 3D 脑图投影（MNI 坐标空间）

#### 长期改进

7. **实时处理**
   - 流式数据输入支持（当前仅批处理）
   - 与 ESP32 固件的实时数据接口

8. **机器学习集成**
   - 阈值解码器升级为训练好的神经网络
   - 在线学习适应个体被试

9. **安全性增强**
   - WitnessBundle 支持密钥持久化和密钥链集成
   - 硬件安全模块 (HSM) 支持

### 6.4 代码质量观察

| 方面 | 评价 | 建议 |
|------|------|------|
| 错误处理 | 良好 | 使用 `Result<T, Box<dyn Error>>` 统一错误类型 |
| 日志记录 | 中等 | 使用 tracing，但部分模块日志稀疏 |
| 测试覆盖 | 良好 | 每个模块有内联测试，但缺乏集成测试 |
| 文档 | 良好 | 模块级文档完整，部分复杂算法需更多注释 |
| 类型安全 | 优秀 | 大量使用 newtype 和强类型枚举 |

---

## 附录：关键代码片段

### A.1 模拟数据生成核心

```rust
// simulate.rs:76-123
fn generate_neural_data(channels: usize, num_samples: usize, sample_rate: f64) -> Vec<Vec<f64>> {
    let mut data = Vec::with_capacity(channels);
    for ch in 0..channels {
        let mut channel_data = Vec::with_capacity(num_samples);
        let phase_offset = (ch as f64) * PI / (channels as f64);
        let mut rng_state: u64 = (ch as u64).wrapping_mul(6364136223846793005).wrapping_add(1);

        for i in 0..num_samples {
            let t = i as f64 / sample_rate;
            let alpha = 50.0 * (2.0 * PI * 10.0 * t + phase_offset).sin();
            let beta = 30.0 * (2.0 * PI * 20.0 * t + phase_offset * 1.3).sin();
            let gamma = 15.0 * (2.0 * PI * 40.0 * t + phase_offset * 0.7).sin();
            
            // Box-Muller 高斯噪声
            rng_state = rng_state.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
            let u1 = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
            rng_state = rng_state.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
            let u2 = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
            
            let noise = if u1 > 1e-15 {
                (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos()
            } else { 0.0 };
            
            channel_data.push(alpha + beta + gamma + noise);
        }
        data.push(channel_data);
    }
    data
}
```

### A.2 PLV 建图流程

```rust
// pipeline.rs:162-189
fn build_plv_graph(channels: &[Vec<f64>], sample_rate: f64) -> BrainGraph {
    let n = channels.len();
    let mut edges = Vec::new();
    let plv_threshold = 0.3;

    for i in 0..n {
        for j in (i + 1)..n {
            let plv = phase_locking_value(&channels[i], &channels[j], sample_rate, FrequencyBand::Alpha);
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

### A.3 Witness 验证流程

```rust
// witness.rs:11-53
pub fn run(output: Option<PathBuf>, verify: Option<PathBuf>) -> Result<(), Box<dyn std::error::Error>> {
    if let Some(path) = verify {
        // 验证模式
        let json = std::fs::read_to_string(&path)?;
        let bundle: WitnessBundle = serde_json::from_str(&json)?;
        
        // 验证摘要完整性
        let digest_ok = bundle.verify_digest();
        
        // 验证 Ed25519 签名
        let sig_ok = match bundle.verify() {
            Ok(true) => true,
            Ok(false) => false,
            Err(_) => false,
        };
        
        // 完整验证
        let verdict = match bundle.verify_full() {
            Ok(true) => "PASS",
            _ => "FAIL",
        };
        
        if verdict == "FAIL" {
            std::process::exit(1);
        }
    } else {
        // 生成模式
        let caps = attest_capabilities();
        let bundle = WitnessBundle::new(
            env!("CARGO_PKG_VERSION"),
            "0.1.0",
            333, 333, 0,  // 测试统计
            caps,
        );
        // 输出...
    }
    Ok(())
}
```

---

*文档结束*
