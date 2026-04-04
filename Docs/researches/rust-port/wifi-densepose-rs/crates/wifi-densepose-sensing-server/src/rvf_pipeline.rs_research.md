# rvf_pipeline.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`rvf_pipeline.rs` 是 WiFi-DensePose Rust 端口中的**扩展 RVF 构建管道**实现，对应 ADR-023 架构决策记录的第 7-8 阶段。该文件建立在基础 `rvf_container` 模块之上，增加了高级功能以支持生产级模型部署。

### 1.2 核心职责
- **HNSW 索引管理**: 实现分层可导航小世界图索引，用于稀疏推理中的神经元路由
- **Overlay 图结构**: 预计算 min-cut 图结构，支持子载波/天线/人体图的多层感知
- **SONA 配置管理**: 存储和管理环境自适应的 LoRA delta 权重配置
- **渐进式加载**: 实现三层渐进加载机制（Layer A/B/C），优化模型启动性能
- **模型构建器**: 提供高级 API 封装 `RvfBuilder`，简化 WiFi-DensePose 专用模型的打包流程

### 1.3 架构上下文
```
┌─────────────────────────────────────────────────────────────┐
│                    RVF Pipeline Architecture                 │
├─────────────────────────────────────────────────────────────┤
│  rvf_pipeline.rs (扩展层)                                    │
│  ├── HnswIndex (稀疏神经元路由)                              │
│  ├── OverlayGraph (min-cut 图结构)                          │
│  ├── RvfModelBuilder (高级构建器)                           │
│  └── ProgressiveLoader (渐进加载器)                         │
├─────────────────────────────────────────────────────────────┤
│  rvf_container.rs (基础层)                                   │
│  ├── RvfBuilder (基础构建器)                                │
│  ├── RvfReader (容器读取器)                                 │
│  └── SegmentHeader (段头定义)                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 段类型常量定义
| 常量 | 值 | 用途 |
|------|-----|------|
| `SEG_INDEX` | 0x02 | HNSW 索引层，用于稀疏神经元路由 |
| `SEG_OVERLAY` | 0x03 | 预计算 min-cut 图结构 |
| `SEG_AGGREGATE_WEIGHTS` | 0x36 | SONA LoRA delta 配置（每环境） |
| `SEG_CRYPTO` | 0x0C | 完整性签名（当前为占位符） |
| `SEG_WASM` | 0x10 | WASM 推理引擎字节码 |
| `SEG_DASHBOARD` | 0x11 | 嵌入式 UI 仪表板资源 |

### 2.2 HNSW 索引系统
**目的**: 实现高效的近似最近邻搜索，用于在稀疏推理中快速定位"热"神经元。

**核心设计**:
- 多层图结构，每层节点数量递减
- 第 0 层包含所有节点，连接度最高
- 入口点（entry_point）从最高层开始搜索
- 参数 `ef_construction` 控制构建时的搜索范围
- 参数 `m` 控制每个节点的最大邻居数

### 2.3 Overlay 图系统
**目的**: 预计算感知相关的图结构，支持隐私保护和结构化推理。

**三层图结构**:
1. **subcarrier_graph**: 子载波间的关系图（WiFi CSI 通道相关性）
2. **antenna_graph**: 天线阵列的拓扑关系
3. **body_graph**: 人体关键点连接图

**Min-cut 分区**: 将节点划分为敏感（sensitive）和非敏感（insensitive）集合，支持隐私保护推理。

### 2.4 渐进式加载系统
**目的**: 优化模型启动时间，实现即时响应（目标 <5ms 首屏）。

**三层加载策略**:
| 层级 | 内容 | 目标延迟 | 用途 |
|------|------|----------|------|
| Layer A | Manifest + 索引 | <5ms | 即时启动，UI 可用 |
| Layer B | 热神经元权重子集 | 中等 | 快速推理，近似结果 |
| Layer C | 完整权重 + 图结构 | 完整 | 精确推理，全功能 |

---

## 3. 具体技术实现

### 3.1 HNSW 索引序列化格式

```rust
// Wire format (little-endian):
// [entry_point: u64][ef_construction: u64][m: u64][n_layers: u32]
// per layer:
//   [n_nodes: u32]
//   per node:
//     [id: u64][n_neighbors: u32][neighbors: u64*n][vec_len: u32][vector: f32*vec_len]
```

**序列化实现** (`HnswIndex::to_bytes`):
1. 写入入口点、构建参数、层数（固定头部）
2. 逐层序列化节点数据
3. 每个节点包含：ID、邻居列表、特征向量

**反序列化实现** (`HnswIndex::from_bytes`):
1. 使用闭包辅助函数读取基本类型（u32/u64/f32）
2. 边界检查防止截断数据导致的 panic
3. 逐层重建节点结构

### 3.2 Overlay 图序列化格式

```rust
// Format: three adjacency lists followed by partitions
// AdjacencyList: [n_nodes: u32][n_edges: u32][(src, dst, weight): (u64, u64, f32)*]
// Partition: [n_sensitive: u32][sensitive: u64*][n_insensitive: u32][insensitive: u64*]
```

### 3.3 RvfModelBuilder 构建流程

```rust
pub fn build(&self) -> Result<Vec<u8>, String> {
    let mut rvf = RvfBuilder::new();
    
    // 1. Manifest - 模型元数据
    rvf.add_manifest(&self.model_name, &self.version, "RvfModelBuilder output");
    
    // 2. Weights - 基础模型权重
    if let Some(ref w) = self.weights { rvf.add_weights(w); }
    
    // 3. HNSW 索引 - 稀疏路由
    if let Some(ref idx) = self.hnsw { rvf.add_raw_segment(SEG_INDEX, &idx.to_bytes()); }
    
    // 4. Overlay 图 - 结构化感知
    if let Some(ref ov) = self.overlay { rvf.add_raw_segment(SEG_OVERLAY, &ov.to_bytes()); }
    
    // 5. 量化信息 - INT8/FP16 支持
    if let Some(ref mode) = self.quant_mode { rvf.add_quant_info(mode, self.quant_scale, self.quant_zero); }
    
    // 6. SONA 配置 - 环境自适应
    for (env, lora_a, lora_b) in &self.sona_profiles { ... }
    
    // 7. 训练证明 - 可审计性
    if let Some(ref hash) = self.training_hash { rvf.add_witness(hash, &metrics); }
    
    // 8. 生命体征配置 - 专用检测参数
    if let Some((br_lo, br_hi, hr_lo, hr_hi)) = self.vital_config { ... }
    
    // 9. 模型配置元数据
    if let Some((ref inp, ref out, ref req)) = self.model_profile { ... }
    
    // 10. 加密占位符 - 未来扩展
    rvf.add_raw_segment(SEG_CRYPTO, &[]);
    
    Ok(rvf.build())
}
```

### 3.4 ProgressiveLoader 加载逻辑

**Layer A 加载** (`load_layer_a`):
```rust
pub fn load_layer_a(&mut self) -> Result<LayerAData, String> {
    let manifest = self.reader.manifest().unwrap_or_default();
    let model_name = manifest.get("model_id").and_then(|v| v.as_str()).unwrap_or("unknown");
    // 仅解析 manifest，不加载权重
    self.layer_a_loaded = true;
    Ok(LayerAData { manifest, model_name, version, n_segments })
}
```

**Layer B 加载** (`load_layer_b`):
```rust
pub fn load_layer_b(&mut self) -> Result<LayerBData, String> {
    // 从 HNSW 索引提取热神经元 ID（第 0 层节点）
    let hot_neuron_ids: Vec<usize> = self.reader.find_segment(SEG_INDEX)
        .and_then(|data| HnswIndex::from_bytes(data).ok())
        .map(|idx| idx.layers.first().map(|l| l.nodes.iter().map(|n| n.id).collect()).unwrap_or_default())
        .unwrap_or_default();
    
    // 提取对应权重子集
    let all_w = self.reader.weights().unwrap_or_default();
    let weights_subset = if hot_neuron_ids.is_empty() {
        // 无索引时取前 25% 作为热神经元
        let n = all_w.len() / 4;
        all_w.iter().take(n.max(1)).copied().collect()
    } else {
        hot_neuron_ids.iter().filter_map(|&id| all_w.get(id).copied()).collect()
    };
    
    self.layer_b_loaded = true;
    Ok(LayerBData { weights_subset, hot_neuron_ids })
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
rvf_pipeline.rs
├── 依赖:
│   └── crate::rvf_container::{RvfBuilder, RvfReader}
│       ├── SegmentHeader
│       ├── VitalSignConfig
│       └── SEG_* 常量 (基础类型)
├── 被依赖:
│   ├── crate::model_manager (模型加载)
│   ├── crate::sparse_inference (稀疏推理)
│   └── 潜在: REST API 层 (渐进加载状态查询)
└── 测试:
    └── 内联单元测试 (#[cfg(test)])
```

### 4.2 关键数据结构定义

**HnswNode** (行 28-33):
```rust
pub struct HnswNode {
    pub id: usize,           // 节点唯一标识
    pub neighbors: Vec<usize>, // 邻居节点 ID 列表
    pub vector: Vec<f32>,    // 特征向量（用于相似度计算）
}
```

**HnswIndex** (行 42-48):
```rust
pub struct HnswIndex {
    pub layers: Vec<HnswLayer>,      // 多层图结构
    pub entry_point: usize,          // 搜索入口点
    pub ef_construction: usize,      // 构建时搜索参数
    pub m: usize,                    // 最大邻居数
}
```

**OverlayGraph** (行 160-166):
```rust
pub struct OverlayGraph {
    pub subcarrier_graph: AdjacencyList,  // 子载波图
    pub antenna_graph: AdjacencyList,     // 天线图
    pub body_graph: AdjacencyList,        // 人体图
    pub mincut_partitions: Vec<Partition>, // Min-cut 分区结果
}
```

**RvfModelBuilder** (行 285-299):
```rust
pub struct RvfModelBuilder {
    model_name: String,
    version: String,
    weights: Option<Vec<f32>>,
    hnsw: Option<HnswIndex>,
    overlay: Option<OverlayGraph>,
    quant_mode: Option<String>,
    quant_scale: f32,
    quant_zero: i32,
    sona_profiles: Vec<(String, Vec<f32>, Vec<f32>)>, // (env, lora_a, lora_b)
    training_hash: Option<String>,
    training_metrics: Option<serde_json::Value>,
    vital_config: Option<(f32, f32, f32, f32)>, // (br_min, br_max, hr_min, hr_max)
    model_profile: Option<(String, String, String)>, // (input_spec, output_spec, requirements)
}
```

### 4.3 测试覆盖
文件包含 18 个单元测试，覆盖：
- HNSW 索引序列化/反序列化（含空层边界情况）
- Overlay 图完整 round-trip 测试
- ModelBuilder 最小/完整构建场景
- ProgressiveLoader 三层加载时序和进度跟踪
- 文件 I/O round-trip 测试
- 段类型常量唯一性验证

---

## 5. 依赖与外部交互

### 5.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `RvfBuilder` | `crate::rvf_container` | 基础 RVF 容器构建 |
| `RvfReader` | `crate::rvf_container` | 容器读取和解析 |
| `VitalSignConfig` | `crate::rvf_container` | 生命体征检测配置 |

### 5.2 外部 crate 依赖
| crate | 用途 |
|-------|------|
| `serde_json` | SONA 配置的 JSON 序列化 |
| `std::path::Path` | 文件路径处理 |

### 5.3 与 SONA 模块的交互
`rvf_pipeline.rs` 通过 `SEG_AGGREGATE_WEIGHTS` 段类型与 `sona.rs` 模块协作：
- 存储格式: `{"env": string, "lora_a": [f32], "lora_b": [f32]}`
- `ProgressiveLoader::load_layer_c()` 解析并返回 SONA 配置列表
- `RvfModelBuilder::add_sona_profile()` 序列化 SONA 配置到 RVF

### 5.4 与稀疏推理的交互
`sparse_inference.rs` 使用 `ProgressiveLoader` 加载的热神经元信息：
- `LayerBData::hot_neuron_ids` 决定稀疏计算的目标神经元
- `LayerCData::overlay` 提供结构化推理的图数据

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 加密占位符
**问题**: `SEG_CRYPTO` 段当前为空占位符，无实际完整性保护。
```rust
// 行 464-465
rvf.add_raw_segment(SEG_CRYPTO, &[]); // 空签名
```
**影响**: 模型文件可被篡改而不被检测。
**建议**: 实现基于 Ed25519 的模型签名验证。

#### 风险 2: HNSW 索引无搜索实现
**问题**: 当前仅实现序列化/反序列化，无实际搜索算法。
**影响**: 稀疏推理无法利用 HNSW 进行高效路由。
**建议**: 实现 `HnswIndex::search(query: &[f32], k: usize) -> Vec<usize>`。

#### 风险 3: 权重子集提取逻辑简化
**问题**: `load_layer_b` 中权重子集提取假设热神经元 ID 直接映射到权重索引。
```rust
// 行 608-611
hot_neuron_ids.iter().filter_map(|&id| all_w.get(id).copied()).collect()
```
**影响**: 若权重布局与神经元 ID 不对应，提取结果错误。
**建议**: 添加权重布局元数据，显式定义映射关系。

### 6.2 边界情况

#### 边界 1: 空 HNSW 层
- **处理**: `HnswIndex::from_bytes` 支持空层解析
- **测试**: `hnsw_index_empty_layers` 验证

#### 边界 2: 无 HNSW 索引时的降级
- **处理**: 取前 25% 权重作为热神经元子集
- **代码**: 行 604-606

#### 边界 3: 段类型冲突
- **防护**: `segment_type_constants_unique` 测试确保无重复
- **范围**: 0x01-0x11, 0x36 已分配

### 6.3 改进建议

#### 建议 1: 实现 HNSW 搜索算法
```rust
impl HnswIndex {
    pub fn search(&self, query: &[f32], k: usize, ef: usize) -> Vec<(usize, f32)> {
        // 从 entry_point 开始，逐层贪婪搜索
        // 返回 top-k 最近邻及其距离
    }
}
```

#### 建议 2: 添加模型签名验证
```rust
pub fn verify_signature(&self, public_key: &[u8]) -> Result<bool, String> {
    let sig_data = self.reader.find_segment(SEG_CRYPTO)
        .ok_or("Missing crypto segment")?;
    // Ed25519 验证
}
```

#### 建议 3: 优化渐进加载进度计算
当前使用固定权重（0.33/0.34/0.33），建议基于字节大小计算：
```rust
pub fn loading_progress(&self) -> f32 {
    let total_bytes = self.reader.total_size();
    let loaded_bytes = self.layer_a_bytes + self.layer_b_bytes + self.layer_c_bytes;
    loaded_bytes as f32 / total_bytes as f32
}
```

#### 建议 4: 添加 Overlay 图的 min-cut 计算
当前仅存储预计算结果，建议实现运行时 min-cut：
```rust
impl OverlayGraph {
    pub fn compute_mincut(&self, source: usize, sink: usize) -> Partition {
        // Stoer-Wagner 或 Edmonds-Karp 算法
    }
}
```

#### 建议 5: 并发加载支持
`ProgressiveLoader` 当前为顺序加载，建议支持并发：
```rust
pub async fn load_layer_b_async(&mut self) -> Result<LayerBData, String> {
    // 使用 tokio::task::spawn_blocking 进行 CPU 密集型解析
}
```

### 6.4 性能考虑
- **内存**: HNSW 索引和 Overlay 图在 Layer C 才加载，避免启动时大内存分配
- **延迟**: Layer A 目标 <5ms，当前实现通过仅解析 manifest 实现
- **吞吐量**: 稀疏推理通过热神经元子集减少计算量，具体收益取决于稀疏度

---

## 7. 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | ~1027 行 |
| 代码行 | ~700 行 |
| 注释行 | ~100 行 |
| 测试行 | ~227 行 |
| 公共结构体 | 12 个 |
| 公共函数 | 35+ 个 |
| 单元测试 | 18 个 |
