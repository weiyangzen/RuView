# ruv-neural Workspace Cargo.toml 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/ruv-neural/Cargo.toml`  
**研究范围**: 整个 ruv-neural Workspace 及其 12 个子 crate  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

`ruv-neural` 是一个用于**脑拓扑分析 (Brain Topology Analysis)** 的 Rust 工作空间，属于 RuView 项目的 Rust 移植版本。它实现了一个完整的神经信号处理流水线，从传感器数据采集到认知状态解码。

### 1.2 核心职责

| 职责层级 | 描述 |
|---------|------|
| **数据采集** | 支持多种神经传感器：NV Diamond 磁强计、OPM (光泵磁强计)、EEG、SQUID MEG |
| **信号处理** | 滤波、频谱分析、伪影去除、Hilbert 变换 |
| **连接性分析** | 计算相位锁定值 (PLV)、相干性、幅度包络相关 |
| **图构建** | 从连接矩阵构建脑连通图 |
| **拓扑分析** | 最小割 (Mincut)、谱分割、模块检测 |
| **嵌入生成** | 将脑图映射到向量空间 (Spectral/Node2Vec/Topology) |
| **状态解码** | KNN、阈值、转移解码器识别认知状态 |
| **记忆存储** | HNSW 索引实现近似最近邻搜索 |

### 1.3 架构设计

```
┌─────────────────────────────────────────────────────────────────┐
│                     ruv-neural Workspace                         │
├─────────────────────────────────────────────────────────────────┤
│  ruv-neural-core (基础类型/错误/Traits)                          │
│  ├── brain: Atlas, BrainRegion, Parcellation                    │
│  ├── sensor: SensorType, SensorArray, SensorChannel             │
│  ├── signal: MultiChannelTimeSeries, FrequencyBand              │
│  ├── graph: BrainGraph, BrainEdge, ConnectivityMetric           │
│  ├── topology: MincutResult, CognitiveState, TopologyMetrics    │
│  ├── embedding: NeuralEmbedding, EmbeddingTrajectory            │
│  ├── rvf: RuVector File 格式序列化                              │
│  ├── witness: Ed25519 签名能力证明                              │
│  └── traits: SensorSource, SignalProcessor, GraphConstructor... │
├─────────────────────────────────────────────────────────────────┤
│  功能层 Crates (依赖 core)                                       │
│  ├── ruv-neural-sensor: 传感器模拟器/校准/质量控制               │
│  ├── ruv-neural-signal: 滤波/频谱/连接性/伪影检测                │
│  ├── ruv-neural-graph: 图构建/谱分析/度量计算                    │
│  ├── ruv-neural-mincut: Stoer-Wagner/谱分割/多路割               │
│  ├── ruv-neural-embed: 图嵌入生成 (Spectral/Node2Vec)            │
│  ├── ruv-neural-memory: HNSW 索引/会话记忆/持久化                │
│  ├── ruv-neural-decoder: KNN/阈值/转移/临床解码器                │
│  ├── ruv-neural-esp32: ESP32 边缘设备支持                        │
│  ├── ruv-neural-viz: ASCII/可视化数据导出                        │
│  └── ruv-neural-wasm: WebAssembly 浏览器绑定                     │
├─────────────────────────────────────────────────────────────────┤
│  应用层                                                          │
│  └── ruv-neural-cli: 完整流水线 CLI 工具                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 Workspace 配置目的

| 配置段 | 目的 |
|-------|------|
| `[workspace]` | 定义 12 个成员 crate，统一版本管理 |
| `[workspace.package]` | 共享元数据：版本 0.1.0、MIT/Apache-2.0 双许可 |
| `[workspace.dependencies]` | 统一依赖版本，避免版本冲突 |
| `[profile.release]` | 优化发布构建：LTO、单 codegen-unit、strip 符号 |

### 2.2 子 Crate 功能矩阵

| Crate | 主要功能 | 特性标志 |
|-------|---------|---------|
| `ruv-neural-core` | 零依赖基础类型，定义所有 Traits | `std`/`no_std`/`wasm`/`rvf` |
| `ruv-neural-sensor` | 传感器数据获取与模拟 | `simulator`/`nv_diamond`/`opm`/`eeg` |
| `ruv-neural-signal` | 数字信号处理 | `std`/`simd` |
| `ruv-neural-graph` | 脑连通图构建与分析 | - |
| `ruv-neural-mincut` | 最小割算法集合 | `std`/`wasm`/`sublinear` |
| `ruv-neural-embed` | 图嵌入生成 | `std`/`wasm`/`rvf` |
| `ruv-neural-memory` | 向量存储与搜索 | `std`/`wasm` |
| `ruv-neural-decoder` | 认知状态分类 | `std`/`wasm` |
| `ruv-neural-esp32` | 嵌入式边缘计算 | `std`/`no_std`/`simulator` |
| `ruv-neural-viz` | 可视化与导出 | `std`/`ascii` |
| `ruv-neural-wasm` | WASM 浏览器绑定 | `console_error_panic_hook` |
| `ruv-neural-cli` | 命令行工具 | - |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 脑图 (BrainGraph)

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/graph.rs
pub struct BrainGraph {
    pub num_nodes: usize,           // 脑区数量
    pub edges: Vec<BrainEdge>,      // 连通边列表
    pub timestamp: f64,             // 时间戳 (Unix)
    pub window_duration_s: f64,     // 分析窗口时长
    pub atlas: Atlas,               // 脑区分割图谱
}

pub struct BrainEdge {
    pub source: usize,              // 源节点索引
    pub target: usize,              // 目标节点索引
    pub weight: f64,                // 连接强度
    pub metric: ConnectivityMetric, // 连接度量类型
    pub frequency_band: FrequencyBand, // 频带
}
```

#### 3.1.2 多通道时间序列

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/signal.rs
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,        // data[channel][sample]
    pub sample_rate_hz: f64,        // 采样率
    pub num_channels: usize,        // 通道数
    pub num_samples: usize,         // 每通道样本数
    pub timestamp_start: f64,       // 起始时间戳
}
```

#### 3.1.3 神经嵌入

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/embedding.rs
pub struct NeuralEmbedding {
    pub vector: Vec<f64>,           // 嵌入向量
    pub dimension: usize,           // 维度
    pub timestamp: f64,             // 时间戳
    pub metadata: EmbeddingMetadata, // 元数据
}

pub struct EmbeddingMetadata {
    pub subject_id: Option<String>,
    pub session_id: Option<String>,
    pub cognitive_state: Option<CognitiveState>,
    pub source_atlas: Atlas,
    pub embedding_method: String,
}
```

### 3.2 关键算法实现

#### 3.2.1 Stoer-Wagner 全局最小割

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/src/stoer_wagner.rs`

```rust
/// 时间复杂度: O(V^3)
/// 算法步骤:
/// 1. 构建邻接矩阵
/// 2. 执行 n-1 个 "minimum cut phase"
/// 3. 每个 phase: 贪婪增长集合 A，添加最紧密连接的顶点
/// 4. 记录 "cut of the phase" (最后添加顶点到其余集合的边权)
/// 5. 合并最后两个顶点，继续下一轮
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult>
```

**关键流程**:
- `minimum_cut_phase()`: 单阶段执行，返回 cut value 和合并信息
- `merge_vertices()`: 顶点合并，更新邻接权重
- `find_cut_edges()`: 找出跨越分割的边

#### 3.2.2 相位锁定值 (PLV) 计算

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/connectivity.rs`

```rust
/// PLV = |mean(exp(j * (phase_a - phase_b)))|
/// PLV = 1.0 表示完美相位同步
/// PLV ~ 0.0 表示无一致相位关系
pub fn phase_locking_value(
    signal_a: &[f64],
    signal_b: &[f64],
    sample_rate: f64,
    band: FrequencyBand,
) -> f64 {
    // 1. 带通滤波到目标频带
    // 2. Hilbert 变换提取解析信号
    // 3. 计算瞬时相位差
    // 4. 求相位差复指数的平均模
}
```

#### 3.2.3 HNSW 近似最近邻搜索

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-memory/src/hnsw.rs`

```rust
/// Hierarchical Navigable Small World 简化实现
/// - 支持约 10 万向量规模
/// - 可配置 M (每层最大连接数) 和 ef_construction (构造搜索宽度)
pub struct HnswIndex {
    layers: Vec<Vec<Vec<(usize, f64)>>>, // 邻接表 [layer][node][(neighbor, dist)]
    entry_point: usize,
    max_layer: usize,
    ef_construction: usize,
    m: usize,
    embeddings: Vec<Vec<f64>>,
}

/// 搜索流程:
/// 1. 从顶层 entry_point 开始贪婪搜索
/// 2. 逐层下降，每层找到最近邻作为下一层入口
/// 3. 最底层执行完整搜索返回 k 近邻
```

### 3.3 流水线 Trait 设计

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/traits.rs`

```rust
/// 传感器数据源 Trait
pub trait SensorSource {
    fn sensor_type(&self) -> SensorType;
    fn num_channels(&self) -> usize;
    fn sample_rate_hz(&self) -> f64;
    fn read_chunk(&mut self, num_samples: usize) -> Result<MultiChannelTimeSeries>;
}

/// 信号处理器 Trait
pub trait SignalProcessor {
    fn process(&self, input: &MultiChannelTimeSeries) -> Result<MultiChannelTimeSeries>;
}

/// 图构建器 Trait
pub trait GraphConstructor {
    fn construct(&self, signals: &MultiChannelTimeSeries) -> Result<BrainGraph>;
}

/// 拓扑分析器 Trait
pub trait TopologyAnalyzer {
    fn analyze(&self, graph: &BrainGraph) -> Result<TopologyMetrics>;
    fn mincut(&self, graph: &BrainGraph) -> Result<MincutResult>;
}

/// 嵌入生成器 Trait
pub trait EmbeddingGenerator {
    fn embed(&self, graph: &BrainGraph) -> Result<NeuralEmbedding>;
    fn embedding_dim(&self) -> usize;
}

/// 状态解码器 Trait
pub trait StateDecoder {
    fn decode(&self, embedding: &NeuralEmbedding) -> Result<CognitiveState>;
    fn decode_with_confidence(&self, embedding: &NeuralEmbedding) -> Result<(CognitiveState, f64)>;
}

/// 神经记忆 Trait
pub trait NeuralMemory {
    fn store(&mut self, embedding: &NeuralEmbedding) -> Result<()>;
    fn query_nearest(&self, embedding: &NeuralEmbedding, k: usize) -> Result<Vec<NeuralEmbedding>>;
    fn query_by_state(&self, state: CognitiveState) -> Result<Vec<NeuralEmbedding>>;
}
```

### 3.4 RVF 二进制格式

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/rvf.rs`

```rust
/// RuVector File (RVF) 格式 - 用于神经数据序列化
/// 
/// 文件结构:
/// ┌─────────────────────────────────────┐
/// │ Header (22 bytes)                   │
/// │   - magic: [u8; 4] = b"RVF\x01"     │
/// │   - version: u8 = 1                 │
/// │   - data_type: u8 (enum tag)        │
/// │   - num_entries: u64                │
/// │   - embedding_dim: u32              │
/// │   - metadata_json_len: u32          │
/// ├─────────────────────────────────────┤
/// │ Metadata JSON (variable)            │
/// │   - 最大 16 MiB                     │
/// ├─────────────────────────────────────┤
/// │ Binary Payload (variable)           │
/// │   - 最大 256 MiB                    │
/// └─────────────────────────────────────┘

pub const RVF_MAGIC: [u8; 4] = [b'R', b'V', b'F', 0x01];
pub const RVF_VERSION: u8 = 1;
pub const MAX_METADATA_LEN: u32 = 16 * 1024 * 1024;
pub const MAX_PAYLOAD_LEN: usize = 256 * 1024 * 1024;
```

### 3.5 能力证明 (Witness) 系统

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/witness.rs`

```rust
/// Ed25519 签名能力证明包
pub struct WitnessBundle {
    pub version: String,                    // 证明格式版本
    pub timestamp: String,                  // ISO 8601 时间戳
    pub commit: String,                     // Git commit hash
    pub workspace_version: String,          // 工作空间版本
    pub total_tests: u32,                   // 测试总数
    pub tests_passed: u32,                  // 通过测试数
    pub tests_failed: u32,                  // 失败测试数
    pub capabilities: Vec<CapabilityAttestation>, // 能力证明列表
    pub capabilities_digest: String,        // SHA-256 摘要
    pub signature: String,                  // Ed25519 签名 (hex)
    pub public_key: String,                 // Ed25519 公钥 (hex)
}

/// 能力证明包含 44 项已验证能力，覆盖所有 12 个 crate
/// - Core: 6 项 (BrainGraph, RVF, Embedding, TimeSeries, Atlas, Witness)
/// - Sensor: 5 项 (NV Diamond, OPM, EEG, Quality, Calibration)
/// - Signal: 4 项 (Hilbert, Spectral, Connectivity, Filtering)
/// - Graph: 3 项 (Construction, Spectral, Metrics)
/// - Mincut: 5 项 (Stoer-Wagner, Spectral, Normalized, Cheeger, Dynamic)
/// - Embed: 4 项 (Spectral, Topology, Node2Vec, RVF Export)
/// - Memory: 2 项 (HNSW, Store)
/// - Decoder: 4 项 (KNN, Threshold, Transition, Clinical)
/// - ESP32: 5 项 (ADC, TDM, Protocol, Aggregation, Power)
/// - Viz: 1 项 (Export)
/// - CLI: 1 项 (Pipeline)
/// - WASM: 1 项 (Bindings)
```

---

## 4. 关键代码路径与文件引用

### 4.1 完整流水线代码路径

```
ruv-neural-cli/src/main.rs
├── commands/simulate.rs      # 模拟传感器数据生成
├── commands/analyze.rs       # 脑图分析
├── commands/mincut.rs        # 最小割计算
├── commands/pipeline.rs      # 完整流水线
├── commands/export.rs        # 数据导出
├── commands/witness.rs       # 能力证明生成/验证
└── commands/info.rs          # 系统信息

完整流水线执行路径 (pipeline.rs):
┌─────────────────────────────────────────────────────────────┐
│ 1. generate_data()                                          │
│    └── 生成合成神经数据 (Alpha/Beta/Gamma + 噪声)            │
│       └── rust-port/.../ruv-neural-cli/src/commands/pipeline.rs:131-159
├─────────────────────────────────────────────────────────────┤
│ 2. BandpassFilter::new(4, 1.0, 100.0, sample_rate)          │
│    └── 4阶 Butterworth 带通滤波                              │
│       └── rust-port/.../ruv-neural-signal/src/filter.rs
├─────────────────────────────────────────────────────────────┤
│ 3. build_plv_graph()                                        │
│    └── phase_locking_value() 计算全通道对 PLV               │
│       └── rust-port/.../ruv-neural-signal/src/connectivity.rs:64-99
│    └── BrainGraph 构建 (阈值 0.3)
│       └── rust-port/.../ruv-neural-cli/src/commands/pipeline.rs:162-189
├─────────────────────────────────────────────────────────────┤
│ 4. stoer_wagner_mincut()                                    │
│    └── O(V^3) 全局最小割计算                                 │
│       └── rust-port/.../ruv-neural-mincut/src/stoer_wagner.rs:20-84
├─────────────────────────────────────────────────────────────┤
│ 5. TopologyEmbedder::embed_graph()                          │
│    └── 拓扑特征嵌入                                          │
│       └── rust-port/.../ruv-neural-embed/src/topology_embed.rs
│    └── SpectralEmbedder::embed_graph()                      │
│       └── rust-port/.../ruv-neural-embed/src/spectral_embed.rs
├─────────────────────────────────────────────────────────────┤
│ 6. ThresholdDecoder::decode()                               │
│    └── 基于拓扑阈值的认知状态分类                             │
│       └── rust-port/.../ruv-neural-decoder/src/threshold_decoder.rs
└─────────────────────────────────────────────────────────────┘
```

### 4.2 核心类型定义文件

| 类型类别 | 文件路径 |
|---------|---------|
| 错误类型 | `ruv-neural-core/src/error.rs` |
| 传感器类型 | `ruv-neural-core/src/sensor.rs` |
| 信号类型 | `ruv-neural-core/src/signal.rs` |
| 脑区/图谱 | `ruv-neural-core/src/brain.rs` |
| 图类型 | `ruv-neural-core/src/graph.rs` |
| 拓扑结果 | `ruv-neural-core/src/topology.rs` |
| 嵌入类型 | `ruv-neural-core/src/embedding.rs` |
| RVF 格式 | `ruv-neural-core/src/rvf.rs` |
| Witness | `ruv-neural-core/src/witness.rs` |
| Traits | `ruv-neural-core/src/traits.rs` |

### 4.3 算法实现文件

| 算法 | 文件路径 |
|-----|---------|
| Stoer-Wagner | `ruv-neural-mincut/src/stoer_wagner.rs` |
| 谱分割 | `ruv-neural-mincut/src/spectral_cut.rs` |
| 归一化割 | `ruv-neural-mincut/src/normalized.rs` |
| 多路割 | `ruv-neural-mincut/src/multiway.rs` |
| 动态追踪 | `ruv-neural-mincut/src/dynamic.rs` |
| PLV 计算 | `ruv-neural-signal/src/connectivity.rs` |
| Hilbert 变换 | `ruv-neural-signal/src/hilbert.rs` |
| 滤波器 | `ruv-neural-signal/src/filter.rs` |
| HNSW 索引 | `ruv-neural-memory/src/hnsw.rs` |

### 4.4 测试文件

| 测试类型 | 文件路径 |
|---------|---------|
| Core 单元测试 | `ruv-neural-core/src/lib.rs` (lines 50-646) |
| Sensor 单元测试 | `ruv-neural-sensor/src/lib.rs` (lines 36-261) |
| 集成测试 | `tests/integration.rs` (完整流水线测试) |
| Signal 基准测试 | `ruv-neural-signal/benches/benchmarks.rs` |
| Mincut 基准测试 | `ruv-neural-mincut/benches/benchmarks.rs` |
| Memory 基准测试 | `ruv-neural-memory/benches/benchmarks.rs` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖分析

```toml
# 核心工具
thiserror = "1.0"           # 错误派生宏
anyhow = "1.0"              # 错误处理
serde = "1.0"               # 序列化
serde_json = "1.0"          # JSON 支持
tracing = "0.1"             # 结构化日志

# 数学/信号处理
ndarray = "0.15"            # N 维数组
num-complex = "0.4"         # 复数
num-traits = "0.2"          # 数值 Trait
rustfft = "6.1"             # FFT 实现

# 图算法
petgraph = "0.6"            # 图数据结构

# 异步运行时
tokio = "1.35"              # 异步运行时 (CLI 使用)

# WASM 支持
wasm-bindgen = "0.2"        # WASM/JS 绑定
js-sys = "0.3"              # JS 全局绑定
web-sys = "0.3"             # Web API 绑定

# 嵌入式
embedded-hal = "1.0"        # 嵌入式硬件抽象

# CLI
clap = "4.4"                # 命令行解析

# 序列化
bincode = "1.3"             # 二进制序列化

# 随机数
rand = "0.8"                # 随机数生成

# 加密
ed25519-dalek = "2.1"       # Ed25519 签名
sha2 = "0.10"               # SHA-256 哈希

# 测试
criterion = "0.5"           # 基准测试
proptest = "1.4"            # 属性测试
approx = "0.5"              # 近似相等断言
```

### 5.2 内部依赖图

```
ruv-neural-core (无内部依赖)
    ↑
    ├── ruv-neural-sensor
    ├── ruv-neural-signal
    │       └── 依赖 ruv-neural-core
    ├── ruv-neural-graph
    │       └── 依赖 ruv-neural-core, ruv-neural-signal
    ├── ruv-neural-mincut
    │       └── 依赖 ruv-neural-core
    ├── ruv-neural-embed
    │       └── 依赖 ruv-neural-core
    ├── ruv-neural-memory
    │       └── 依赖 ruv-neural-core
    ├── ruv-neural-decoder
    │       └── 依赖 ruv-neural-core
    ├── ruv-neural-esp32
    │       └── 依赖 ruv-neural-core
    ├── ruv-neural-viz
    │       └── 依赖 ruv-neural-core, ruv-neural-graph, ruv-neural-mincut
    ├── ruv-neural-wasm
    │       └── 依赖 ruv-neural-core
    └── ruv-neural-cli (聚合所有功能 crate)
```

### 5.3 平台支持

| 目标平台 | 支持状态 | 说明 |
|---------|---------|------|
| `x86_64-unknown-linux-gnu` | ✅ 完全支持 | 主要开发/部署平台 |
| `x86_64-apple-darwin` | ✅ 完全支持 | macOS 开发 |
| `aarch64-apple-darwin` | ✅ 完全支持 | Apple Silicon |
| `wasm32-unknown-unknown` | ✅ 支持 | WASM crate 单独构建 |
| `xtensa-esp32-none-elf` | ⚠️ 部分支持 | ESP32 需要 `no_std` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 描述 | 严重程度 |
|---------|------|---------|
| **算法复杂度** | Stoer-Wagner O(V^3) 在节点数 > 1000 时性能急剧下降 | 中等 |
| **内存使用** | HNSW 索引在 10 万+ 向量时内存占用高 | 中等 |
| **数值稳定性** | PLV 计算中 Hilbert 变换对边界效应敏感 | 低 |
| **并发安全** | SimulatedSensorArray 使用 ThreadRng 非 Send | 低 |
| **WASM 限制** | ruv-neural-wasm 被排除在 workspace 测试外 | 低 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|-----|-------|------|
| 模拟器通道数 | 4-256 | `num_channels.clamp(4, 256)` |
| 模拟器采样率 | 100-10000 Hz | `sample_rate_hz.clamp(100.0, 10000.0)` |
| RVF 元数据大小 | 16 MiB | `MAX_METADATA_LEN` |
| RVF 载荷大小 | 256 MiB | `MAX_PAYLOAD_LEN` |
| HNSW 向量规模 | ~100k | 设计目标，非硬限制 |
| 最小割节点数 | >= 2 | 单节点图返回错误 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **并行化连接矩阵计算**
   ```rust
   // 当前: 串行计算 O(n^2) 通道对
   // 建议: 使用 rayon 并行化
   use rayon::prelude::*;
   
   let matrix: Vec<Vec<f64>> = (0..nc)
       .into_par_iter()
       .map(|i| { /* 计算第 i 行 */ })
       .collect();
   ```

2. **稀疏图表示**
   - 当前 BrainGraph 使用 `Vec<BrainEdge>` 存储边
   - 建议对大规模图使用 CSR/CSC 格式减少内存占用

3. **SIMD 加速**
   - 已存在 `simd` feature flag 但未实现
   - 建议对 PLV 计算、滤波器使用 `std::simd`

#### 6.3.2 功能扩展

1. **增量 HNSW 更新**
   - 当前 HNSW 仅支持插入，不支持删除/更新
   - 建议添加软删除标记和周期性重建

2. **实时流水线**
   - 当前 pipeline 是批处理模式
   - 建议添加 `StreamingPipeline` 支持在线处理

3. **更多连接度量**
   - 当前支持 PLV、AEC、Coherence
   - 建议添加 Granger Causality、Transfer Entropy 实现

#### 6.3.3 代码质量

1. **错误处理细化**
   - 部分地方使用 `String` 作为错误消息
   - 建议定义更细粒度的错误类型

2. **文档完善**
   - 部分内部模块缺少文档
   - 建议添加更多示例代码

3. **测试覆盖**
   - 当前集成测试需要 `integration` feature
   - 建议在 CI 中默认运行完整测试套件

#### 6.3.4 安全加固

1. **输入验证**
   - RVF 解析已验证 magic/version/size
   - 建议添加更多边界检查

2. **常量时间操作**
   - Witness 签名验证使用标准 Ed25519
   - 如需侧信道防护，考虑 `dalek` 的常量时间特性

---

## 7. 附录

### 7.1 文件清单

研究涉及的关键文件 (共 90+ 个 Rust 源文件):

```
rust-port/wifi-densepose-rs/crates/ruv-neural/
├── Cargo.toml                          # 本研究对象
├── ruv-neural-core/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs                      # 646 行，含完整单元测试
│       ├── brain.rs                    # Atlas, BrainRegion 定义
│       ├── error.rs                    # RuvNeuralError 枚举
│       ├── sensor.rs                   # SensorType, SensorArray
│       ├── signal.rs                   # MultiChannelTimeSeries
│       ├── graph.rs                    # BrainGraph, BrainEdge
│       ├── topology.rs                 # MincutResult, CognitiveState
│       ├── embedding.rs                # NeuralEmbedding
│       ├── rvf.rs                      # RVF 二进制格式
│       ├── witness.rs                  # Ed25519 能力证明
│       └── traits.rs                   # 核心 Trait 定义
├── ruv-neural-cli/
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs                     # CLI 入口 (301 行)
│       └── commands/
│           ├── mod.rs
│           ├── simulate.rs             # 模拟命令 (156 行)
│           ├── analyze.rs              # 分析命令 (237 行)
│           ├── pipeline.rs             # 流水线命令 (377 行)
│           ├── mincut.rs
│           ├── export.rs
│           ├── witness.rs              # 能力证明命令 (91 行)
│           └── info.rs
├── ruv-neural-sensor/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs                      # 261 行含测试
│       ├── simulator.rs                # SimulatedSensorArray (270 行)
│       ├── calibration.rs
│       ├── quality.rs
│       ├── nv_diamond.rs
│       ├── opm.rs
│       └── eeg.rs
├── ruv-neural-signal/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── connectivity.rs             # PLV/Coherence (523 行)
│       ├── filter.rs
│       ├── hilbert.rs
│       ├── spectral.rs
│       ├── artifact.rs
│       └── preprocessing.rs
├── ruv-neural-mincut/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── stoer_wagner.rs             # O(V^3) 最小割 (361 行)
│       ├── spectral_cut.rs
│       ├── normalized.rs
│       ├── multiway.rs
│       ├── dynamic.rs
│       ├── coherence.rs
│       └── benchmark.rs
├── ruv-neural-embed/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs                      # 102 行含测试
│       ├── spectral_embed.rs
│       ├── topology_embed.rs
│       ├── node2vec.rs
│       ├── temporal.rs
│       ├── combined.rs
│       ├── distance.rs
│       └── rvf_export.rs
├── ruv-neural-memory/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── hnsw.rs                     # HNSW 实现 (200+ 行)
│       ├── store.rs
│       ├── session.rs
│       ├── longitudinal.rs
│       └── persistence.rs
├── ruv-neural-decoder/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── knn_decoder.rs
│       ├── threshold_decoder.rs
│       ├── transition_decoder.rs
│       ├── clinical.rs
│       └── pipeline.rs
├── ruv-neural-esp32/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── adc.rs
│       ├── tdm.rs
│       ├── protocol.rs
│       ├── aggregator.rs
│       ├── power.rs
│       └── preprocessing.rs
├── ruv-neural-viz/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── ascii.rs
│       ├── layout.rs
│       ├── colormap.rs
│       ├── animation.rs
│       └── export.rs
├── ruv-neural-wasm/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── graph_wasm.rs
│       ├── viz_data.rs
│       └── streaming.rs
└── tests/
    └── integration.rs                  # 完整集成测试 (558 行)
```

### 7.2 构建命令

```bash
# 完整工作空间构建
cd rust-port/wifi-densepose-rs/crates/ruv-neural
cargo build --workspace --release

# 运行测试
cargo test --workspace
cargo test --workspace --features integration  # 包含集成测试

# 运行基准测试
cargo bench -p ruv-neural-signal
cargo bench -p ruv-neural-mincut
cargo bench -p ruv-neural-memory

# 构建 WASM (单独构建)
cargo build -p ruv-neural-wasm --target wasm32-unknown-unknown --release

# 运行 CLI
./target/release/ruv-neural --help
./target/release/ruv-neural pipeline -c 32 -d 5.0 --dashboard
./target/release/ruv-neural witness --output witness.json
```

---

**研究完成**  
本文档基于对 ruv-neural Workspace 及其 12 个子 crate 的深入代码分析，涵盖了从 Cargo.toml 配置到具体算法实现的完整技术细节。
