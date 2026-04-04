# ruv-neural-core Cargo.toml 研究文档

## 研究目标

文件路径：`rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/Cargo.toml`

该文件是 rUv Neural 脑拓扑分析系统的核心类型库的配置文件。ruv-neural-core 是整个 ruv-neural workspace 的基础 crate，具有零内部依赖，所有其他 ruv-neural crate 都依赖于此 crate。

---

## 1. 场景与职责

### 1.1 定位与架构角色

ruv-neural-core 在 rUv Neural 系统中承担**基础类型层**的角色：

- **零依赖设计**：作为 workspace 的叶子节点，不依赖任何其他 ruv-neural crate
- **类型契约中心**：定义整个系统使用的核心类型、错误类型和 trait 接口
- **跨平台支持**：通过 feature flags 支持 std、no_std (ESP32/嵌入式) 和 WASM 目标
- **序列化基础**：提供统一的数据序列化/反序列化能力

### 1.2 使用场景

1. **脑信号处理管道**：从传感器数据采集到认知状态解码的完整 pipeline
2. **多模态神经传感**：支持 NV Diamond 磁强计、OPM、EEG、SQUID MEG 等多种传感器
3. **脑连接组分析**：构建脑区连接图，计算拓扑指标
4. **嵌入式部署**：通过 no_std 特性支持 ESP32 等嵌入式设备
5. **Web 可视化**：通过 wasm 特性支持浏览器端运行

### 1.3 在 Workspace 中的位置

```
ruv-neural (workspace)
├── ruv-neural-core          # 本 crate - 基础类型层
├── ruv-neural-sensor        # 传感器实现 -> 依赖 core
├── ruv-neural-signal        # 信号处理 -> 依赖 core
├── ruv-neural-graph         # 图构建 -> 依赖 core + signal
├── ruv-neural-mincut        # 最小割算法 -> 依赖 core
├── ruv-neural-embed         # 嵌入生成 -> 依赖 core
├── ruv-neural-memory        # 记忆存储 -> 依赖 core
├── ruv-neural-decoder       # 状态解码 -> 依赖 core
├── ruv-neural-esp32         # ESP32 支持 -> 依赖 core
├── ruv-neural-viz           # 可视化 -> 依赖 core
├── ruv-neural-cli           # CLI 工具 -> 依赖所有 crate
└── ruv-neural-wasm          # WASM 绑定 -> 依赖 core
```

---

## 2. 功能点目的

### 2.1 Package 元数据

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | `ruv-neural-core` | Crate 标识符，符合 Rust 命名规范 |
| `description` | "rUv Neural — Core types..." | 描述其为脑拓扑分析的核心类型库 |
| `version` | `workspace = true` | 继承 workspace 版本 (0.1.0) |
| `edition` | `workspace = true` | 使用 workspace 指定的 Rust 版本 (2021) |
| `authors/license/repository` | `workspace = true` | 统一元数据管理 |
| `keywords` | `["neural", "brain", "topology", "types", "core"]` | crates.io 检索关键词 |

### 2.2 Features 设计

```toml
[features]
default = ["std"]
std = []           # 标准库支持（默认）
no_std = []        # 嵌入式目标（ESP32）
wasm = []          # WASM 目标
rvf = []           # RuVector RVF 格式支持
```

**设计意图**：
- `std` (默认)：完整功能，用于桌面/服务器环境
- `no_std`：嵌入式部署，支持 ESP32 等裸机环境
- `wasm`：浏览器/Web 环境支持
- `rvf`：RuVector 文件格式序列化支持

### 2.3 Dependencies 分析

| 依赖 | 来源 | 用途 |
|------|------|------|
| `thiserror` | workspace | 错误类型派生宏，简化 `RuvNeuralError` 定义 |
| `serde` | workspace | 序列化/反序列化框架 |
| `serde_json` | workspace | JSON 格式支持 |
| `num-traits` | workspace | 数值类型抽象 trait |
| `ed25519-dalek` | workspace | Ed25519 数字签名，用于 witness 模块 |
| `sha2` | workspace | SHA-256 哈希，用于能力证明摘要 |
| `rand` | workspace | 随机数生成，用于签名密钥生成 |

---

## 3. 具体技术实现

### 3.1 核心类型体系

#### 3.1.1 错误处理 (`error.rs`)

```rust
#[derive(Error, Debug)]
pub enum RuvNeuralError {
    #[error("Sensor error: {0}")]
    Sensor(String),
    #[error("Signal processing error: {0}")]
    Signal(String),
    // ... 其他变体
    #[error("Dimension mismatch: expected {expected}, got {got}")]
    DimensionMismatch { expected: usize, got: usize },
}
```

**关键设计**：
- 使用 `thiserror` 派生 `Display` 和 `Error` trait
- 提供结构化错误变体（如 `DimensionMismatch`）便于程序处理
- 定义 `Result<T>` 类型别名简化函数签名

#### 3.1.2 传感器类型 (`sensor.rs`)

```rust
pub enum SensorType {
    NvDiamond,           // 氮空位钻石磁强计
    Opm,                 // 光泵磁强计
    Eeg,                 // 脑电图
    SquidMeg,            // SQUID 脑磁图
    AtomInterferometer,  // 原子干涉仪
}

pub struct SensorChannel {
    pub id: usize,
    pub sensor_type: SensorType,
    pub position: [f64; 3],           // 头坐标系位置 (米)
    pub orientation: [f64; 3],        // 方向单位向量
    pub sensitivity_ft_sqrt_hz: f64,  // 灵敏度 fT/√Hz
    pub sample_rate_hz: f64,
    pub label: String,
}
```

**技术细节**：
- 传感器灵敏度数据基于真实物理参数（NV Diamond: 10 fT/√Hz, OPM: 7 fT/√Hz）
- 3D 位置和方向支持空间定位与磁场方向计算

#### 3.1.3 信号类型 (`signal.rs`)

```rust
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,  // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,  // Unix 时间戳
}

pub enum FrequencyBand {
    Delta,      // 1-4 Hz
    Theta,      // 4-8 Hz
    Alpha,      // 8-13 Hz
    Beta,       // 13-30 Hz
    Gamma,      // 30-100 Hz
    HighGamma,  // 100-200 Hz
    Custom { low_hz: f64, high_hz: f64 },
}
```

**验证逻辑**：
- `new()` 构造函数验证所有通道样本数一致
- 采样率必须为正且有限
- 提供 `duration_s()` 计算时间序列时长

#### 3.1.4 脑图谱类型 (`brain.rs`)

```rust
pub enum Atlas {
    DesikanKilliany68,  // 68 个皮层区域
    Destrieux148,       // 148 个皮层区域
    Schaefer100,        // Schaefer 100 分区
    Schaefer200,
    Schaefer400,
    Custom(usize),
}

pub struct BrainRegion {
    pub id: usize,
    pub name: String,
    pub hemisphere: Hemisphere,  // Left/Right/Midline
    pub lobe: Lobe,              // Frontal/Parietal/Temporal/Occipital/...
    pub centroid: [f64; 3],      // MNI 坐标 (mm)
}

pub struct Parcellation {
    pub atlas: Atlas,
    pub regions: Vec<BrainRegion>,
}
```

#### 3.1.5 脑连接图 (`graph.rs`)

```rust
pub enum ConnectivityMetric {
    PhaseLockingValue,             // 相位锁定值
    AmplitudeEnvelopeCorrelation,  // 振幅包络相关
    WeightedPhaseLagIndex,         // 加权相位滞后指数
    Coherence,                     // 相干
    GrangerCausality,              // Granger 因果
    TransferEntropy,               // 传递熵
    MutualInformation,             // 互信息
}

pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,
    pub frequency_band: FrequencyBand,
}

pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,           // Unix 时间
    pub window_duration_s: f64,   // 分析窗口时长
    pub atlas: Atlas,
}
```

**图算法支持**：
- `adjacency_matrix()`：生成稠密邻接矩阵
- `edge_weight()`：查询边权重
- `node_degree()`：计算加权度
- `density()`：计算图密度
- `validate()`：验证图完整性（边界检查、自环检测、有限性检查）

#### 3.1.6 拓扑分析结果 (`topology.rs`)

```rust
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}

pub struct TopologyMetrics {
    pub global_mincut: f64,
    pub modularity: f64,
    pub global_efficiency: f64,
    pub local_efficiency: f64,
    pub graph_entropy: f64,
    pub fiedler_value: f64,      // 代数连通性
    pub num_modules: usize,
    pub timestamp: f64,
}

pub enum CognitiveState {
    Rest,
    Focused,
    MotorPlanning,
    SpeechProcessing,
    MemoryEncoding,
    MemoryRetrieval,
    Creative,
    Stressed,
    Fatigued,
    Sleep(SleepStage),
    Unknown,
}
```

#### 3.1.7 神经嵌入 (`embedding.rs`)

```rust
pub struct NeuralEmbedding {
    pub vector: Vec<f64>,
    pub dimension: usize,
    pub timestamp: f64,
    pub metadata: EmbeddingMetadata,
}

impl NeuralEmbedding {
    pub fn norm(&self) -> f64;
    pub fn cosine_similarity(&self, other: &NeuralEmbedding) -> Result<f64>;
    pub fn euclidean_distance(&self, other: &NeuralEmbedding) -> Result<f64>;
}
```

#### 3.1.8 RVF 文件格式 (`rvf.rs`)

RuVector File (RVF) 是项目自定义的二进制序列化格式：

```rust
pub const RVF_MAGIC: [u8; 4] = [b'R', b'V', b'F', 0x01];
pub const RVF_VERSION: u8 = 1;

pub struct RvfHeader {
    pub magic: [u8; 4],
    pub version: u8,
    pub data_type: RvfDataType,       // BrainGraph/NeuralEmbedding/...
    pub num_entries: u64,
    pub embedding_dim: u32,
    pub metadata_json_len: u32,
}

pub struct RvfFile {
    pub header: RvfHeader,
    pub metadata: serde_json::Value,
    pub data: Vec<u8>,
}
```

**安全限制**：
- `MAX_METADATA_LEN = 16 MiB`
- `MAX_PAYLOAD_LEN = 256 MiB`

### 3.2 Pipeline Traits (`traits.rs`)

定义了整个系统的插件接口：

```rust
pub trait SensorSource {
    fn sensor_type(&self) -> SensorType;
    fn num_channels(&self) -> usize;
    fn sample_rate_hz(&self) -> f64;
    fn read_chunk(&mut self, num_samples: usize) -> Result<MultiChannelTimeSeries>;
}

pub trait SignalProcessor {
    fn process(&self, input: &MultiChannelTimeSeries) -> Result<MultiChannelTimeSeries>;
}

pub trait GraphConstructor {
    fn construct(&self, signals: &MultiChannelTimeSeries) -> Result<BrainGraph>;
}

pub trait TopologyAnalyzer {
    fn analyze(&self, graph: &BrainGraph) -> Result<TopologyMetrics>;
    fn mincut(&self, graph: &BrainGraph) -> Result<MincutResult>;
}

pub trait EmbeddingGenerator {
    fn embed(&self, graph: &BrainGraph) -> Result<NeuralEmbedding>;
    fn embedding_dim(&self) -> usize;
}

pub trait StateDecoder {
    fn decode(&self, embedding: &NeuralEmbedding) -> Result<CognitiveState>;
    fn decode_with_confidence(&self, embedding: &NeuralEmbedding) 
        -> Result<(CognitiveState, f64)>;
}

pub trait NeuralMemory {
    fn store(&mut self, embedding: &NeuralEmbedding) -> Result<()>;
    fn query_nearest(&self, embedding: &NeuralEmbedding, k: usize) 
        -> Result<Vec<NeuralEmbedding>>;
    fn query_by_state(&self, state: CognitiveState) -> Result<Vec<NeuralEmbedding>>;
}
```

### 3.3 加密见证模块 (`witness.rs`)

提供构建时能力证明的加密签名：

```rust
pub struct CapabilityAttestation {
    pub crate_name: String,
    pub capability: String,
    pub evidence: String,        // 测试用例名称
    pub source_hash: String,     // 源文件 SHA-256
    pub status: String,          // "verified" / "unverified"
}

pub struct WitnessBundle {
    pub version: String,
    pub timestamp: String,
    pub commit: String,
    pub workspace_version: String,
    pub total_tests: u32,
    pub tests_passed: u32,
    pub tests_failed: u32,
    pub capabilities: Vec<CapabilityAttestation>,
    pub capabilities_digest: String,  // SHA-256
    pub signature: String,            // Ed25519 签名 (hex)
    pub public_key: String,           // Ed25519 公钥 (hex)
}
```

**验证流程**：
1. 序列化能力列表为 JSON
2. 计算 SHA-256 摘要
3. 使用 Ed25519 签名
4. 第三方使用公钥验证签名

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构

```
ruv-neural-core/src/
├── lib.rs           # 模块导出、集成测试 (646 行)
├── error.rs         # 错误类型定义 (46 行)
├── traits.rs        # Pipeline trait 定义 (93 行)
├── sensor.rs        # 传感器类型 (98 行)
├── signal.rs        # 信号类型 (157 行)
├── brain.rs         # 脑图谱类型 (103 行)
├── graph.rs         # 脑连接图 (171 行)
├── topology.rs      # 拓扑分析结果 (110 行)
├── embedding.rs     # 神经嵌入 (126 行)
├── rvf.rs           # RVF 文件格式 (232 行)
└── witness.rs       # 加密见证 (543 行)
```

### 4.2 测试覆盖

`lib.rs` 包含 35+ 个单元测试，覆盖：

- **错误格式化**：验证错误消息包含预期字段
- **传感器操作**：数组创建、通道访问、边界框计算
- **信号处理**：频率带范围、时间序列创建、维度验证
- **脑图谱**：区域计数、分区查询、序列化
- **图算法**：邻接矩阵、边权重、节点度、密度计算
- **拓扑分析**：mincut 结果属性、多分区、认知状态序列化
- **嵌入操作**：创建、范数计算、余弦相似度、欧氏距离
- **RVF 格式**：数据类型标签、头部编解码、文件读写

### 4.3 集成测试

`tests/integration.rs` (558 行) 提供 workspace 级别的集成测试：

1. **跨 crate 类型兼容性**：验证 `Send + Sync`、Serde 往返
2. **传感器 -> 信号管道**：模拟器数据生成、Alpha 节律注入
3. **信号 -> 图 -> Mincut**：连通性矩阵计算、图构建、Stoer-Wagner 算法
4. **嵌入创建与序列化**
5. **解码器类型存在性检查**
6. **核心 trait 对象安全性验证**
7. **完整管道测试**：simulate -> preprocess -> graph -> mincut -> embed
8. **多路割算法验证**
9. **谱二分法验证**

---

## 5. 依赖与外部交互

### 5.1 上游依赖 (Workspace 依赖)

```toml
[workspace.dependencies]
thiserror = "1.0"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
num-traits = "0.2"
ed25519-dalek = { version = "2.1", features = ["rand_core"] }
sha2 = "0.10"
rand = "0.8"
```

### 5.2 下游依赖 (调用方)

| Crate | 用途 |
|-------|------|
| `ruv-neural-sensor` | 实现 `SensorSource` trait，提供传感器驱动 |
| `ruv-neural-signal` | 实现 `SignalProcessor` trait，信号滤波、连通性计算 |
| `ruv-neural-graph` | 实现 `GraphConstructor` trait，图构建与 metrics |
| `ruv-neural-mincut` | 实现 `TopologyAnalyzer` trait，最小割算法 |
| `ruv-neural-embed` | 实现 `EmbeddingGenerator` trait，嵌入生成 |
| `ruv-neural-memory` | 实现 `NeuralMemory` trait，HNSW 索引存储 |
| `ruv-neural-decoder` | 实现 `StateDecoder` trait，认知状态解码 |
| `ruv-neural-esp32` | ESP32 嵌入式实现 |
| `ruv-neural-viz` | 可视化导出格式 |
| `ruv-neural-cli` | CLI 工具，协调完整 pipeline |
| `ruv-neural-wasm` | WASM 绑定 |

### 5.3 外部系统交互

- **文件系统**：RVF 文件读写 (`RvfFile::read_from` / `write_to`)
- **加密操作**：Ed25519 签名生成与验证
- **序列化**：JSON (serde_json)、二进制 (RVF)

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存安全

**风险**：`RvfFile::read_from` 读取外部文件时可能分配大量内存

```rust
// rvf.rs:214-217
let mut data = Vec::new();
reader.read_to_end(&mut data)?;  // 可能分配过多内存

if data.len() > MAX_PAYLOAD_LEN {  // 检查在分配后
    return Err(...);
}
```

**缓解**：已设置 `MAX_PAYLOAD_LEN = 256 MiB` 限制，但检查应在读取前进行。

#### 6.1.2 浮点数精度

**风险**：`BrainGraph::adjacency_matrix` 对重复边使用"后者覆盖"策略

```rust
for edge in &self.edges {
    if edge.source < n && edge.target < n {
        mat[edge.source][edge.target] = edge.weight;  // 覆盖
        mat[edge.target][edge.source] = edge.weight;
    }
}
```

**影响**：同一对节点间的多条边可能丢失数据。

#### 6.1.3 序列化兼容性

**风险**：`RvfHeader::from_bytes` 使用 `unwrap()` 处理固定大小数组转换

```rust
let num_entries = u64::from_le_bytes(bytes[6..14].try_into().unwrap());
```

虽然输入长度已检查，但 panic 风险仍存在。

### 6.2 边界条件

| 边界 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 空时间序列 | `new()` 返回错误 | 正确处理 |
| 零维嵌入 | `new()` 返回错误 | 正确处理 |
| 单节点图 | `density()` 返回 0.0 | 数学上未定义，但返回 0 合理 |
| 自环边 | `validate()` 返回错误 | 正确处理 |
| 非有限权重 | `validate()` 返回错误 | 正确处理 |
| 超大 RVF 元数据 | 返回错误 | 16 MiB 限制 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **邻接矩阵稀疏性**：当前使用 `Vec<Vec<f64>>` 稠密矩阵，对于稀疏图可考虑 CSR/CSC 格式
   ```rust
   // 当前
   pub fn adjacency_matrix(&self) -> Vec<Vec<f64>>
   
   // 建议添加稀疏版本
   pub fn adjacency_matrix_sparse(&self) -> CsMat<f64>  // sprs crate
   ```

2. **嵌入距离计算**：使用 SIMD 加速向量运算
   ```rust
   // 当前：纯 Rust 迭代器
   let dot: f64 = self.vector.iter().zip(other.vector.iter()).map(|(a, b)| a * b).sum();
   
   // 建议：使用 ndarray 的 BLAS 后端
   ```

#### 6.3.2 功能扩展

1. **更多图谱支持**：当前仅支持 Desikan-Killiany、Destrieux、Schaefer，可添加 AAL、Brainnetome 等

2. **异步支持**：为 `SensorSource` 添加异步变体
   ```rust
   #[async_trait]
   pub trait AsyncSensorSource {
       async fn read_chunk(&mut self, num_samples: usize) -> Result<MultiChannelTimeSeries>;
   }
   ```

3. **零拷贝序列化**：考虑使用 `rkyv` 或 `flatbuffers` 替代部分 serde 场景

#### 6.3.3 安全加固

1. **RVF 读取预检查**：在分配前验证 payload 大小
   ```rust
   pub fn read_from<R: std::io::Read>(reader: &mut R) -> Result<Self> {
       // ... 读取 header ...
       if header.metadata_json_len > MAX_METADATA_LEN {
           return Err(...);
       }
       // 尝试获取剩余字节数（如果 reader 支持）
       if let Some(remaining) = reader.stream_len().ok().map(|l| l - 22 - header.metadata_json_len as u64) {
           if remaining > MAX_PAYLOAD_LEN as u64 {
               return Err(...);
           }
       }
       // ...
   }
   ```

2. **常量时间验证**：`witness.rs` 中的签名验证应考虑常量时间实现以防止时序攻击

#### 6.3.4 文档与测试

1. **文档测试**：当前 doc comment 中缺少可运行的示例代码
2. **模糊测试**：对 RVF 解析器建议使用 `libfuzzer` 或 `cargo-fuzz`
3. **基准测试**：添加 `criterion` 基准测试，特别是嵌入距离计算和图算法

### 6.4 维护建议

1. **版本管理**：RVF 格式版本升级策略（当前 v1，未来 v2 需向后兼容）
2. **Feature 组合测试**：确保 `no_std` + `rvf` 等 feature 组合能正确编译
3. **MSRV 策略**：当前未指定最低支持的 Rust 版本，建议添加 `rust-version` 字段

---

## 7. 总结

ruv-neural-core 是一个设计精良的基础类型库，通过清晰的模块划分和 trait 定义，为整个 rUv Neural 系统提供了稳固的基础。其特点包括：

- **零内部依赖**：确保编译顺序和依赖关系的简单性
- **跨平台支持**：std/no_std/wasm 三重目标
- **类型安全**：全面的验证和错误处理
- **可扩展性**：trait-based 架构便于添加新传感器、算法
- **可验证性**：内置加密见证机制

主要改进方向集中在性能优化（稀疏矩阵、SIMD）、安全加固（RVF 预检查）和功能扩展（异步支持、更多图谱）。
