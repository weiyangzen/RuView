# CRV Benchmark Research Document

## File Information
- **Target File**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/benches/crv_bench.rs`
- **Crate**: `wifi-densepose-ruvector`
- **Executor**: kimi
- **Model**: k2p5
- **Research Date**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`crv_bench.rs` 是 **WiFi-DensePose** 项目中 **ruvector CRV (Coordinate Remote Viewing)** 集成的基准测试套件。该文件使用 [Criterion](https://github.com/bheisler/criterion.rs) 框架对 CRV 协议在 WiFi CSI (Channel State Information) 信号处理场景下的性能进行全面测量。

### 1.2 核心职责

| 职责 | 描述 |
|------|------|
| **性能基准** | 测量 CRV 六阶段协议各阶段的吞吐量和延迟 |
| **维度扩展性** | 评估不同嵌入维度 (32/64/128/384) 下的性能表现 |
| **批量处理** | 测试批量 CSI 帧处理的效率 |
| **跨会话分析** | 测量多会话收敛分析的算法复杂度 |
| **端到端验证** | 验证完整 CRV 管道 (Stage I-VI) 的整体性能 |

### 1.3 应用场景映射

```
WiFi CSI 信号 → CRV Stage I (Gestalt分类) → Stage II (感官编码) → 
Stage III (空间拓扑) → Stage IV (情感/AOL) → Stage V (查询) → Stage VI (MinCut分区)
```

该基准测试模拟了**灾难检测场景**下的 WiFi 感知管道，将 CSI 信号特征映射到 CRV 协议：
- **CSI 幅度/相位模式** → Stage I 的 ideogram stroke
- **信号粗糙度/频谱特征** → Stage II 的感官印象
- **AP 网格拓扑** → Stage III 的空间草图
- **相干门状态** → Stage IV 的 AOL 检测

---

## 2. 功能点目的

### 2.1 基准测试函数概览

| 函数名 | 测试目标 | 性能指标 |
|--------|----------|----------|
| `gestalt_classify_single` | 单帧 CSI 的 Stage I 分类延迟 | 单次分类耗时 |
| `gestalt_classify_batch` | 100 帧批量处理吞吐量 | 批量处理速率 |
| `sensory_encode_single` | 单帧 Stage II 感官编码 | 编码延迟 |
| `pipeline_full_session` | 完整 6 阶段管道 | 端到端延迟 |
| `convergence_two_sessions` | 双会话收敛分析 | 相似性计算性能 |
| `crv_session_create` | 会话创建开销 | 内存分配延迟 |
| `crv_embedding_dimension_scaling` | 维度扩展性 (32/128/384) | 维度-延迟关系 |
| `crv_stage_vi_partition` | Stage VI MinCut 分区 | 图分割性能 |

### 2.2 测试数据构造策略

基准测试使用**合成 CSI 数据生成器**避免外部依赖：

```rust
// 模拟 64 个子载波的 CSI ideogram stroke
fn make_stroke(n: usize) -> Vec<(f32, f32)> {
    (0..n)
        .map(|i| {
            let t = i as f32 / n as f32;
            (t, (t * std::f32::consts::TAU).sin() * 0.5 + 0.5)
        })
        .collect()
}
```

**数据构造特点**：
- 使用正弦波模式模拟 CSI 子载波幅度变化
- 固定 64 点模拟典型 WiFi 子载波数量
- 通过 `GestaltType::all()` 循环生成多样化分类输入

### 2.3 关键测试场景

#### 2.3.1 批量分类测试 (`gestalt_classify_batch`)
```rust
let gestalts = GestaltType::all();
let frames: Vec<StageIData> = (0..100)
    .map(|i| make_stage_i(gestalts[i % gestalts.len()]))
    .collect();
```
- 测试 100 帧混合 gestalt 类型的批处理能力
- 每迭代创建新 session 模拟独立目标追踪

#### 2.3.2 完整管道测试 (`pipeline_full_session`)
```rust
// 10 frames across stages I-IV
for _ in 0..3 { manager.add_stage_i(&sid, black_box(&stage_i_data)).unwrap(); }
for _ in 0..3 { manager.add_stage_ii(&sid, black_box(&stage_ii_data)).unwrap(); }
for _ in 0..2 { manager.add_stage_iii(&sid, black_box(&stage_iii_data)).unwrap(); }
for _ in 0..2 { manager.add_stage_iv(&sid, black_box(&stage_iv_data)).unwrap(); }
// Stage V + Stage VI
let _ = manager.run_stage_v(&sid, &probes, 3);
let _ = manager.run_stage_vi(&sid);
```
- 模拟真实场景：多阶段数据累积后的查询与分区
- 包含 differentiable search 和 MinCut 图分割

#### 2.3.3 维度扩展性测试 (`crv_embedding_dimension_scaling`)
```rust
for dims in [32, 128, 384] {
    group.bench_with_input(BenchmarkId::from_parameter(dims), &dims, |b, &dims| {
        // 测试不同维度下的 Stage I + Stage II 编码
    })
}
```
- 验证维度从 32 (边缘设备) 到 384 (高精度) 的性能退化曲线
- 使用 `assert_eq!(emb_i.len(), dims)` 确保维度正确性

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CRV 六阶段数据流

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CrvSessionManager                               │
├─────────┬─────────┬─────────┬─────────┬─────────┬─────────────────────────┤
│ Stage I │ Stage II│ Stage III│ Stage IV│ Stage V │ Stage VI               │
│ (Ideogram)│ (Sensory)│ (Spatial)│ (Emotional)│ (Interrogate)│ (Composite)│
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────────────────────┤
│Poincaré │Multi-Head│  GNN    │  SNN    │Differentiable│ MinCut            │
│  Ball   │Attention │  Layer  │ Temporal│   Search    │ Partition          │
└─────────┴─────────┴─────────┴─────────┴─────────┴─────────────────────────┘
```

#### 3.1.2 基准测试执行流程

```rust
// 1. 配置初始化
let config = CrvConfig { dimensions: 64, ..CrvConfig::default() };

// 2. 管理器创建
let mut manager = CrvSessionManager::new(config);

// 3. 会话创建
manager.create_session(sid.clone(), coord.clone()).unwrap();

// 4. 阶段数据注入 (Stage I-IV)
manager.add_stage_i(&sid, &stage_i_data)?;    // Poincaré ball embedding
manager.add_stage_ii(&sid, &stage_ii_data)?;  // Multi-head attention
manager.add_stage_iii(&sid, &stage_iii_data)?; // GNN graph encoding
manager.add_stage_iv(&sid, &stage_iv_data)?;  // SNN temporal encoding

// 5. 查询与分区 (Stage V-VI)
let stage_v = manager.run_stage_v(&sid, &probes, k)?;  // Differentiable search
let stage_vi = manager.run_stage_vi(&sid)?;            // MinCut partitioning

// 6. 跨会话收敛分析
let convergence = manager.find_convergence(&coord, min_similarity)?;
```

### 3.2 数据结构

#### 3.2.1 核心数据类型 (from `ruvector_crv::types`)

```rust
// Stage I: Ideogram 数据
pub struct StageIData {
    pub stroke: Vec<(f32, f32)>,           // 笔迹轨迹
    pub spontaneous_descriptor: String,     // 自发描述词
    pub classification: GestaltType,        // Gestalt 分类
    pub confidence: f32,                    // 分类置信度
}

// Stage II: 感官数据
pub struct StageIIData {
    pub impressions: Vec<(SensoryModality, String)>, // (模态, 描述)
    pub feature_vector: Option<Vec<f32>>,   // 预计算特征
}

// Stage III: 空间数据
pub struct StageIIIData {
    pub sketch_elements: Vec<SketchElement>,      // 几何元素
    pub relationships: Vec<SpatialRelationship>,  // 空间关系
}

// Stage IV: 情感/AOL 数据
pub struct StageIVData {
    pub emotional_impact: Vec<(String, f32)>, // (情感, 强度)
    pub tangibles: Vec<String>,              // 实体描述
    pub intangibles: Vec<String>,            // 抽象概念
    pub aol_detections: Vec<AOLDetection>,   // AOL 检测事件
}
```

#### 3.2.2 Gestalt 分类枚举

```rust
pub enum GestaltType {
    Manmade,   // 人造结构
    Natural,   // 自然形态
    Movement,  // 动态信号
    Energy,    // 能量/电磁
    Water,     // 水/流体
    Land,      // 土地/地质
}
```

#### 3.2.3 配置结构

```rust
pub struct CrvConfig {
    pub dimensions: usize,              // 嵌入维度 (默认 384)
    pub curvature: f32,                 // Poincaré ball 曲率
    pub aol_threshold: f32,             // AOL 检测阈值
    pub refractory_period_ms: f64,      // SNN 不应期
    pub snn_dt: f64,                    // SNN 时间步长
    pub search_temperature: f32,        // 可微搜索温度
    pub convergence_threshold: f32,     // 收敛阈值
}
```

### 3.3 算法实现细节

#### 3.3.1 Stage I: Poincaré Ball 嵌入

**核心算法**: 双曲空间嵌入 + Möbius 加法

```rust
// 来自 patches/ruvector-crv/src/stage_i.rs
pub fn encode(&self, data: &StageIData) -> CrvResult<Vec<f32>> {
    let stroke_features = self.encode_stroke(&data.stroke)?;
    let prototype = &self.prototypes[data.classification.index()];
    
    // Möbius addition in hyperbolic space
    let combined = mobius_add(&stroke_features, prototype, self.curvature);
    
    // Confidence-weighted combination
    let weighted: Vec<f32> = combined
        .iter()
        .map(|&v| v * data.confidence + stroke_features[0] * (1.0 - data.confidence))
        .collect();
    
    Ok(project_to_ball(&weighted, self.curvature, 1e-7))
}
```

**技术要点**:
- 使用 `ruvector_attention::hyperbolic` 模块的双曲几何运算
- 6 个 gestalt 类型在 Poincaré ball 中有独立原型位置
- 笔迹特征提取：质心、宽高比、路径长度、角度分布、曲率

#### 3.3.2 Stage II: Multi-Head Attention

**核心算法**: 8 头注意力机制

```rust
// 来自 patches/ruvector-crv/src/stage_ii.rs
const NUM_MODALITIES: usize = 8;

pub fn encode(&self, data: &StageIIData) -> CrvResult<Vec<f32>> {
    // 每个感官印象编码为特征向量
    let encoded: Vec<Vec<f32>> = data.impressions
        .iter()
        .map(|(modality, descriptor)| self.encode_descriptor(*modality, descriptor))
        .collect();
    
    // 基于模态分布构建查询向量
    let query = self.build_modality_query(&data.impressions);
    
    // Multi-head attention 计算
    let result = self.attention.compute(&query, &keys, &values)?;
    Ok(result)
}
```

#### 3.3.3 Stage III: GNN 图编码

**核心算法**: 空间消息传递 + 均值池化

```rust
// 来自 patches/ruvector-crv/src/stage_iii.rs
pub fn encode(&self, data: &StageIIIData) -> CrvResult<Vec<f32>> {
    // 构建标签到索引映射
    let label_to_idx: HashMap<&str, usize> = ...;
    
    // 编码每个元素为节点特征
    let node_features: Vec<Vec<f32>> = data.sketch_elements
        .iter()
        .map(|elem| self.encode_element(&elem.label, elem.kind, elem.position, elem.scale))
        .collect();
    
    // GNN 前向传播
    for (node_idx, node_feat) in node_features.iter().enumerate() {
        // 收集邻居特征和边权重
        let aggregated = self.gnn_layer.forward(node_feat, &neighbor_feats, &edge_weights);
    }
    
    // 均值池化得到图级嵌入
    let mut graph_embedding = vec![0.0f32; self.dim];
    // ... pooling logic
    Ok(graph_embedding)
}
```

#### 3.3.4 Stage IV: SNN 时序编码

**核心算法**: 脉冲神经网络 + 尖峰率分析

```rust
// 来自 patches/ruvector-crv/src/stage_iv.rs
pub fn encode(&self, data: &StageIVData) -> CrvResult<Vec<f32>> {
    // 创建 3 层 SNN
    let mut network = self.create_network(input_size);
    
    // 100ms 模拟
    for step in 0..100 {
        network.inject_current(&modulated);
        let spikes = network.step();
        // 统计尖峰计数
    }
    
    // 构建嵌入：尖峰计数 + 膜电位 + 文本特征 + AOL 信息
    let mut embedding = vec![0.0f32; self.dim];
    // ... embedding construction
    
    // AOL 检测：高尖峰率 = 分析覆盖
    let aol_detections = self.detect_aol(&step_rates, 10.0);
}
```

#### 3.3.5 Stage V: 可微搜索

**核心算法**: Softmax 注意力 + 余弦相似度

```rust
// 来自 patches/ruvector-crv/src/stage_v.rs
pub fn probe(&self, query_embedding: &[f32], candidates: &[Vec<f32>], k: usize) 
    -> CrvResult<SignalLineProbe> {
    let (top_candidates, attention_weights) = 
        differentiable_search(query_embedding, candidates, k, self.temperature);
    
    Ok(SignalLineProbe { query: String::new(), target_stage: 0, 
                         attention_weights, top_candidates })
}
```

#### 3.3.6 Stage VI: MinCut 分区

**核心算法**: 相似图构建 + 图分割

```rust
// 来自 patches/ruvector-crv/src/stage_vi.rs
pub fn partition(&self, embeddings: &[Vec<f32>], stage_labels: &[(u8, usize)])
    -> CrvResult<StageVIData> {
    // 构建相似图
    let edges = self.build_similarity_graph(embeddings);
    
    // MinCut 分割
    let mincut_result = MinCutBuilder::new()
        .exact()
        .with_edges(edges.clone())
        .build();
    
    // 二分相似性分区
    let (group_a, group_b) = self.bisect_by_similarity(embeddings);
    
    Ok(StageVIData { partitions, composite_description, partition_confidence })
}
```

### 3.4 跨会话收敛分析

**算法**: 成对会话相似性比较 + 共识嵌入

```rust
// 来自 patches/ruvector-crv/src/session.rs
pub fn find_convergence(&self, coordinate: &str, min_similarity: f32) 
    -> CrvResult<ConvergenceResult> {
    // 收集目标坐标相关的所有会话
    let relevant_sessions: Vec<&Session> = ...;
    
    // 比较所有会话对
    for i in 0..relevant_sessions.len() {
        for j in (i + 1)..relevant_sessions.len() {
            // 逐阶段比较嵌入
            for stage in 1..=6u8 {
                let sim = cosine_similarity(emb_a, emb_b);
                if sim >= min_similarity {
                    // 记录收敛对
                }
            }
        }
    }
    
    // 计算共识嵌入 (均值)
    let consensus_embedding = ...;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖树

```
crv_bench.rs
├── ruvector_crv (外部 crate, workspace dependency)
│   ├── CrvSessionManager
│   ├── CrvConfig
│   ├── GestaltType, SensoryModality
│   ├── StageIData, StageIIData, StageIIIData, StageIVData
│   └── types::{GeometricKind, SketchElement, SpatialRelationType, SpatialRelationship}
│
└── criterion (dev dependency)
    ├── black_box
    ├── criterion_group
    ├── criterion_main
    ├── BenchmarkId
    └── Criterion
```

### 4.2 关键文件路径

| 文件 | 类型 | 描述 |
|------|------|------|
| `benches/crv_bench.rs` | 基准测试 | 本研究目标文件 |
| `src/crv/mod.rs` | 集成层 | WiFi-DensePose CRV 管道封装 |
| `src/lib.rs` | 库入口 | ADR-017 集成点声明 |
| `Cargo.toml` | 配置 | crate 配置，启用 `crv` feature |
| `../../patches/ruvector-crv/src/lib.rs` | 上游库 | ruvector-crv 主入口 |
| `../../patches/ruvector-crv/src/session.rs` | 上游库 | CrvSessionManager 实现 |
| `../../patches/ruvector-crv/src/stage_i.rs` | 上游库 | Poincaré ball 编码器 |
| `../../patches/ruvector-crv/src/stage_ii.rs` | 上游库 | Multi-head attention 编码器 |
| `../../patches/ruvector-crv/src/stage_iii.rs` | 上游库 | GNN 空间编码器 |
| `../../patches/ruvector-crv/src/stage_iv.rs` | 上游库 | SNN 时序编码器 |
| `../../patches/ruvector-crv/src/stage_v.rs` | 上游库 | 可微搜索引擎 |
| `../../patches/ruvector-crv/src/stage_vi.rs` | 上游库 | MinCut 分区器 |
| `../../patches/ruvector-crv/src/types.rs` | 上游库 | 核心数据类型定义 |
| `../../patches/ruvector-crv/src/error.rs` | 上游库 | 错误类型定义 |

### 4.3 调用关系图

```
crv_bench.rs benchmarks
│
├── gestalt_classify_single
│   └── CrvSessionManager::add_stage_i
│       └── StageIEncoder::encode (Poincaré ball)
│
├── gestalt_classify_batch
│   └── CrvSessionManager::add_stage_i (x100)
│
├── sensory_encode_single
│   └── CrvSessionManager::add_stage_ii
│       └── StageIIEncoder::encode (Multi-head attention)
│
├── pipeline_full_session
│   ├── add_stage_i (x3)
│   ├── add_stage_ii (x3)
│   ├── add_stage_iii (x2) → StageIIIEncoder::encode (GNN)
│   ├── add_stage_iv (x2) → StageIVEncoder::encode (SNN)
│   ├── run_stage_v → StageVEngine::probe (differentiable search)
│   └── run_stage_vi → StageVIModeler::partition (MinCut)
│
├── convergence_two_sessions
│   ├── add_stage_i (x5 per session)
│   ├── add_stage_ii (x5 per session)
│   └── find_convergence → cosine_similarity (all pairs)
│
├── crv_session_create
│   └── CrvSessionManager::new + create_session
│
├── crv_embedding_dimension_scaling
│   └── add_stage_i + add_stage_ii (dims: 32/128/384)
│
└── crv_stage_vi_partition
    └── run_stage_vi
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

#### 5.1.1 ruvector-crv (核心依赖)

```toml
# workspace Cargo.toml
ruvector-crv = "0.1.1"
```

**功能特性**:
- `CrvSessionManager`: 会话生命周期管理
- 6 阶段编码器/引擎
- 跨会话收敛分析

#### 5.1.2 criterion (基准框架)

```toml
# Cargo.toml dev-dependencies
criterion = { workspace = true }  # version 0.5 with html_reports
```

**使用特性**:
- `black_box`: 防止编译器优化
- `BenchmarkId`: 参数化基准测试
- `criterion_group`/`criterion_main`: 测试组织

### 5.2 间接依赖 (通过 ruvector-crv)

| Crate | 用途 | 版本 |
|-------|------|------|
| `ruvector-attention` | Stage I 双曲运算, Stage II 注意力 | 0.1.31 |
| `ruvector-gnn` | Stage III GNN, Stage V 搜索 | 2.0.x |
| `ruvector-mincut` | Stage IV SNN, Stage VI MinCut | 2.0.x |
| `serde` | 序列化 | 1.0 |
| `thiserror` | 错误处理 | 1.0 |

### 5.3 WiFi-DensePose 集成层

```rust
// src/crv/mod.rs - WiFi CRV 管道
pub struct WifiCrvPipeline {
    manager: CrvSessionManager,
    gestalt: CsiGestaltClassifier,    // CSI → Gestalt 映射
    sensory: CsiSensoryEncoder,       // CSI → 感官印象映射
    config: WifiCrvConfig,
}
```

**CSI 到 CRV 的域映射**:

| CSI 特征 | CRV Stage | 映射逻辑 |
|----------|-----------|----------|
| 幅度/相位模式 | I | `CsiGestaltClassifier::classify()` |
| 粗糙度/频谱质心 | II | `CsiSensoryEncoder::extract()` |
| AP 网格拓扑 | III | `add_mesh_topology()` |
| 相干门状态 | IV | `add_coherence_state()` |

---

## 6. 风险、边界与改进建议

### 6.1 当前限制

#### 6.1.1 基准测试层面

| 限制 | 影响 | 严重程度 |
|------|------|----------|
| 合成数据仅使用正弦波 | 与真实 CSI 分布有偏差 | 中 |
| 无并发测试 | 未测量多线程性能 | 中 |
| 固定 64 子载波 | 未测试不同 WiFi 标准 (802.11n/ac/ax) | 低 |
| 无内存分配基准 | 未测量分配压力 | 低 |
| `black_box` 使用不一致 | 部分优化可能未被阻止 | 低 |

#### 6.1.2 实现层面

**Stage VI MinCut 分区**:
```rust
// stage_vi.rs:172-203
// 当前实现使用简单的二分法，而非真正的 MinCut 结果
let (group_a, group_b) = self.bisect_by_similarity(embeddings);
// MinCut 结果仅用于计算 cut_value，未直接指导分区
```

**跨会话收敛复杂度**:
```rust
// session.rs:296-337
// O(n²) 会话对比较，当会话数量大时性能下降
for i in 0..relevant_sessions.len() {
    for j in (i + 1)..relevant_sessions.len() {
        // ...
    }
}
```

### 6.2 边界条件

#### 6.2.1 维度约束

```rust
// stage_ii.rs:42-53
// NUM_MODALITIES = 8，维度必须是 8 的倍数或能被整除
let effective_heads = if dim % NUM_MODALITIES == 0 {
    NUM_MODALITIES
} else {
    let mut h = NUM_MODALITIES;
    while dim % h != 0 && h > 1 { h -= 1; }
    h
};
```

**风险**: 非标准维度 (如 100) 会导致注意力头数减少，影响编码质量。

#### 6.2.2 空输入处理

```rust
// stage_i.rs:166-168
if amplitudes.is_empty() {
    return (GestaltType::Land, 0.0);
}
```

**行为**: 空 CSI 帧返回 Land 类型 (最低动态性)，置信度为 0。

### 6.3 改进建议

#### 6.3.1 基准测试增强

```rust
// 建议：添加真实 CSI 数据加载器
fn load_real_csi_samples(path: &str) -> Vec<(Vec<f32>, Vec<f32>)> {
    // 从 npy/bin 文件加载实际捕获的 CSI
}

// 建议：并发基准测试
fn concurrent_sessions(c: &mut Criterion) {
    c.bench_function("concurrent_10_sessions", |b| {
        b.iter(|| {
            // 使用 rayon 或 tokio 并发处理
        })
    });
}
```

#### 6.3.2 算法优化

**Stage VI 分区改进**:
```rust
// 建议：使用 MinCut 结果直接指导分区
let mincut = MinCutBuilder::new().exact().with_edges(edges).build()?;
let (s, t) = mincut.source_partition();  // 获取真实分区
// 而非当前的 bisect_by_similarity
```

**收敛分析优化**:
```rust
// 建议：使用 HNSW 索引加速相似性搜索
// 当前 O(n²*m) → 优化后 O(n log n)
use ruvector_gnn::search::hnsw::HnswIndex;
let index = HnswIndex::new(embeddings);
let neighbors = index.search(query, k);
```

#### 6.3.3 监控与可观测性

```rust
// 建议：添加性能计数器
pub struct CrvMetrics {
    pub stage_latency: [Histogram; 6],
    pub embedding_dimensions: Gauge,
    pub session_count: Counter,
    pub convergence_hits: Counter,
}
```

### 6.4 安全风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 浮点溢出 | 大维度向量归一化时可能溢出 | 使用 `f64` 中间计算 |
| 除零 | variance/periodicity 计算中 | 已添加 `max(1e-6)` 保护 |
| 内存耗尽 | 大量会话/条目累积 | 实现 `SessionManager::prune()` |

---

## 7. 总结

`crv_bench.rs` 是 WiFi-DensePose 项目中 CRV 协议集成的核心性能验证工具。它通过 Criterion 框架对 6 阶段 CRV 管道进行全面基准测试，覆盖从单帧分类到跨会话收敛分析的完整场景。

**关键技术亮点**:
1. **双曲几何嵌入** (Stage I): Poincaré ball 模型保持层次结构
2. **多模态注意力** (Stage II): 8 头机制融合感官印象
3. **图神经网络** (Stage III): 空间关系消息传递
4. **脉冲神经网络** (Stage IV): 时序 AOL 检测
5. **可微搜索** (Stage V): Softmax 注意力机制
6. **MinCut 分区** (Stage VI): 图分割识别目标方面

**性能关键路径**: Stage I 的 Poincaré ball 运算和 Stage VI 的 MinCut 图构建是主要计算瓶颈，建议在高吞吐场景下优先优化。
