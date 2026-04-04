# CRV Benchmark 研究文档

## 研究范围

本文档针对 `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/benches/crv_bench.rs` 进行深入分析，涵盖其技术实现、依赖关系、测试覆盖及潜在改进点。

---

## 1. 场景与职责

### 1.1 定位与目标

`crv_bench.rs` 是 **wifi-densepose-ruvector** crate 的基准测试套件，专门用于测量 **CRV (Coordinate Remote Viewing)** 协议集成层的性能表现。CRV 是一种六阶段信号线方法论，被映射到 WiFi CSI (Channel State Information) 感知场景：

| CRV Stage | WiFi-DensePose 映射 |
|-----------|---------------------|
| Stage I (Gestalt) | CSI 幅度/相位模式分类 |
| Stage II (Sensory) | CSI 特征提取（粗糙度、频谱质心等） |
| Stage III (Dimensional) | AP 网格拓扑作为空间图 |
| Stage IV (Emotional/AOL) | 相干门状态作为 AOL 检测 |
| Stage V (Interrogation) | 可微搜索累积 CSI 特征 |
| Stage VI (Composite) | MinCut 人员分区 |

### 1.2 基准测试职责

该 benchmark 文件承担以下核心职责：

1. **性能基线建立**：为 CRV 六阶段管道建立可量化的性能指标
2. **回归检测**：通过持续测量检测性能退化
3. **维度扩展性分析**：测试嵌入维度从 32 到 384 的性能变化
4. **并发场景模拟**：测量多会话交叉收敛分析的性能

---

## 2. 功能点目的

### 2.1 八大基准测试函数

| 函数名 | 目的 | 测试场景 |
|--------|------|----------|
| `gestalt_classify_single` | 单帧 CSI 分类延迟 | Stage I 单帧处理 |
| `gestalt_classify_batch` | 批处理吞吐量 | 100 帧批量分类 |
| `sensory_encode_single` | 感官特征编码延迟 | Stage II 单帧编码 |
| `pipeline_full_session` | 端到端管道延迟 | 完整 6 阶段会话 |
| `convergence_two_sessions` | 交叉会话收敛分析 | 双会话相似性计算 |
| `crv_session_create` | 会话创建开销 | 管理器初始化 |
| `crv_embedding_dimension_scaling` | 维度扩展性 | 32/128/384 维度对比 |
| `crv_stage_vi_partition` | MinCut 分区性能 | Stage VI 图分区 |

### 2.2 关键性能指标

```rust
// 典型测试配置
CrvConfig {
    dimensions: 64,              // 嵌入维度（可变）
    convergence_threshold: 0.5,   // 收敛阈值
    ..CrvConfig::default()       // 默认: 384维, curvature=1.0
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 测试数据生成器

```rust
/// 生成合成 CSI 类 ideogram 笔划
fn make_stroke(n: usize) -> Vec<(f32, f32)>

/// Stage I 数据帧构建
fn make_stage_i(gestalt: GestaltType) -> StageIData {
    StageIData {
        stroke: make_stroke(64),                    // 64 子载波点
        spontaneous_descriptor: "angular rising".to_string(),
        classification: gestalt,                     // Manmade/Natural/Movement/Energy/Water/Land
        confidence: 0.85,
    }
}

/// Stage II 感官数据帧
fn make_stage_ii() -> StageIIData {
    StageIIData {
        impressions: vec![
            (SensoryModality::Texture, "rough metallic".to_string()),
            (SensoryModality::Temperature, "warm".to_string()),
            (SensoryModality::Color, "silver-gray".to_string()),
            (SensoryModality::Luminosity, "reflective".to_string()),
            (SensoryModality::Sound, "low hum".to_string()),
        ],
        feature_vector: None,
    }
}
```

#### 3.1.2 Stage III 空间草图

```rust
StageIIIData {
    sketch_elements: vec![
        SketchElement { label: "tower", kind: GeometricKind::Rectangle, position: (0.5, 0.8), scale: Some(3.0) },
        SketchElement { label: "base", kind: GeometricKind::Rectangle, position: (0.5, 0.2), scale: Some(5.0) },
        SketchElement { label: "antenna", kind: GeometricKind::Line, position: (0.5, 0.95), scale: Some(1.0) },
    ],
    relationships: vec![
        SpatialRelationship { from: "tower", to: "base", relation: SpatialRelationType::Above, strength: 0.9 },
        SpatialRelationship { from: "antenna", to: "tower", relation: SpatialRelationType::Above, strength: 0.85 },
    ],
}
```

### 3.2 核心测试流程

#### 3.2.1 完整会话管道 (`pipeline_full_session`)

```rust
// 1. 创建配置
let config = CrvConfig { dimensions: 64, ..Default::default() };
let mut manager = CrvSessionManager::new(config);

// 2. 创建会话
let sid = format!("pfs-{}", counter);
manager.create_session(sid.clone(), "coord-pfs".to_string()).unwrap();

// 3. 添加 10 帧跨阶段数据
for _ in 0..3 { manager.add_stage_i(&sid, &stage_i_data).unwrap(); }
for _ in 0..3 { manager.add_stage_ii(&sid, &stage_ii_data).unwrap(); }
for _ in 0..2 { manager.add_stage_iii(&sid, &stage_iii_data).unwrap(); }
for _ in 0..2 { manager.add_stage_iv(&sid, &stage_iv_data).unwrap(); }

// 4. Stage V: 可微搜索探针
let probe_emb = vec![0.1f32; 64];
let probes = vec![("structure query", 1, probe_emb.clone()), ("texture query", 2, probe_emb.clone())];
let _ = manager.run_stage_v(&sid, &probes, 3);

// 5. Stage VI: MinCut 分区
let _ = manager.run_stage_vi(&sid);
```

#### 3.2.2 维度扩展性测试 (`crv_embedding_dimension_scaling`)

```rust
let mut group = c.benchmark_group("crv_embedding_dimension_scaling");
for dims in [32, 128, 384] {
    group.bench_with_input(BenchmarkId::from_parameter(dims), &dims, |b, &dims| {
        // 测试 Stage I + Stage II 编码在不同维度下的性能
        let emb_i = manager.add_stage_i(&sid, black_box(&stage_i_data)).unwrap();
        let emb_ii = manager.add_stage_ii(&sid, black_box(&stage_ii_data)).unwrap();
        assert_eq!(emb_i.len(), dims);
        assert_eq!(emb_ii.len(), dims);
    });
}
```

### 3.3 底层编码机制

#### 3.3.1 Stage I: Poincaré Ball 双曲嵌入

```rust
// StageIEncoder 核心逻辑 (patches/ruvector-crv/src/stage_i.rs)
pub fn encode(&self, data: &StageIData) -> CrvResult<Vec<f32>> {
    let stroke_features = self.encode_stroke(&data.stroke)?;
    let prototype = &self.prototypes[data.classification.index()];
    
    // Möbius 加法结合笔划特征与原型
    let combined = mobius_add(&stroke_features, prototype, self.curvature);
    
    // 按置信度加权
    let weighted: Vec<f32> = combined
        .iter()
        .map(|&v| v * data.confidence + stroke_features[0] * (1.0 - data.confidence))
        .collect();
    
    Ok(project_to_ball(&weighted, self.curvature, 1e-7))
}
```

**技术要点**：
- 使用双曲几何（Poincaré ball 模型）编码层次化 gestalt 分类
- 6 种 gestalt 类型（Manmade, Natural, Movement, Energy, Water, Land）各有独立原型
- Möbius 加法保持双曲空间中的向量运算

#### 3.3.2 Stage II: 多头注意力编码

```rust
// StageIIEncoder 核心逻辑 (patches/ruvector-crv/src/stage_ii.rs)
const NUM_MODALITIES: usize = 8;  // Texture, Color, Temperature, Sound, Smell, Taste, Dimension, Luminosity

pub fn encode(&self, data: &StageIIData) -> CrvResult<Vec<f32>> {
    // 将感官印象编码为特征向量
    let encoded: Vec<Vec<f32>> = data.impressions
        .iter()
        .map(|(modality, descriptor)| self.encode_descriptor(*modality, descriptor))
        .collect();
    
    // 从模态分布构建查询向量
    let query = self.build_modality_query(&data.impressions);
    
    // 多头注意力计算
    let keys: Vec<&[f32]> = encoded.iter().map(|v| v.as_slice()).collect();
    let values: Vec<&[f32]> = encoded.iter().map(|v| v.as_slice()).collect();
    
    self.attention.compute(&query, &keys, &values)
}
```

#### 3.3.3 Stage V: 可微搜索探针

```rust
// StageVEngine 核心逻辑 (patches/ruvector-crv/src/stage_v.rs)
pub fn probe(
    &self,
    query_embedding: &[f32],
    candidates: &[Vec<f32>],
    k: usize,
) -> CrvResult<SignalLineProbe> {
    // 使用 ruvector_gnn::search::differentiable_search
    let (top_candidates, attention_weights) = 
        differentiable_search(query_embedding, candidates, k, self.temperature);
    
    Ok(SignalLineProbe {
        query: String::new(),
        target_stage: 0,
        attention_weights,
        top_candidates,
    })
}
```

#### 3.3.4 Stage VI: MinCut 图分区

```rust
// StageVIModeler 核心逻辑 (patches/ruvector-crv/src/stage_vi.rs)
pub fn partition(
    &self,
    embeddings: &[Vec<f32>],
    stage_labels: &[(u8, usize)],
) -> CrvResult<StageVIData> {
    // 构建相似度图
    let edges = self.build_similarity_graph(embeddings);
    
    // MinCut 分区
    let mincut_result = MinCutBuilder::new()
        .exact()
        .with_edges(edges.clone())
        .build();
    
    // 基于相似度二分
    let (group_a, group_b) = self.bisect_by_similarity(embeddings);
    
    // 计算质心
    let centroid_a = self.compute_centroid(&group_a.iter().map(|&i| embeddings[i].as_slice()).collect::<Vec<_>>());
    let centroid_b = self.compute_centroid(&group_b.iter().map(|&i| embeddings[i].as_slice()).collect::<Vec<_>>());
    
    Ok(StageVIData { partitions: vec![...], ... })
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链拓扑

```
crv_bench.rs
├── ruvector_crv::CrvSessionManager (patches/ruvector-crv/src/session.rs)
│   ├── StageIEncoder::encode() (patches/ruvector-crv/src/stage_i.rs)
│   │   └── ruvector_attention::hyperbolic::{mobius_add, project_to_ball}
│   ├── StageIIEncoder::encode() (patches/ruvector-crv/src/stage_ii.rs)
│   │   └── ruvector_attention::MultiHeadAttention::compute()
│   ├── StageIIIEncoder::encode() (patches/ruvector-crv/src/stage_iii.rs)
│   │   └── ruvector_gnn::layer::RuvectorLayer::forward()
│   ├── StageIVEncoder::encode() (patches/ruvector-crv/src/stage_iv.rs)
│   │   └── ruvector_mincut::snn::SpikingNetwork
│   ├── StageVEngine::probe() (patches/ruvector-crv/src/stage_v.rs)
│   │   └── ruvector_gnn::search::differentiable_search()
│   └── StageVIModeler::partition() (patches/ruvector-crv/src/stage_vi.rs)
│       └── ruvector_mincut::MinCutBuilder
└── wifi_densepose_ruvector::crv::WifiCrvPipeline (src/crv/mod.rs)
    └── CsiGestaltClassifier::classify()
```

### 4.2 关键文件清单

| 文件路径 | 职责 | 行数 |
|----------|------|------|
| `benches/crv_bench.rs` | 基准测试主文件 | 405 |
| `src/crv/mod.rs` | WiFi CRV 管道集成 | 1430 |
| `src/lib.rs` | Crate 根模块 | 33 |
| `patches/ruvector-crv/src/session.rs` | CRV 会话管理器 | 629 |
| `patches/ruvector-crv/src/stage_i.rs` | Stage I 双曲编码 | 364 |
| `patches/ruvector-crv/src/stage_ii.rs` | Stage II 注意力编码 | 268 |
| `patches/ruvector-crv/src/stage_iii.rs` | Stage III GNN 编码 | 282 |
| `patches/ruvector-crv/src/stage_iv.rs` | Stage IV SNN 编码 | 339 |
| `patches/ruvector-crv/src/stage_v.rs` | Stage V 可微搜索 | 222 |
| `patches/ruvector-crv/src/stage_vi.rs` | Stage VI MinCut 分区 | 387 |
| `patches/ruvector-crv/src/types.rs` | CRV 核心类型定义 | 360 |
| `patches/ruvector-crv/src/error.rs` | 错误类型定义 | 38 |
| `Cargo.toml` | 依赖配置 | 35 |

### 4.3 配置定义

```toml
# Cargo.toml
[features]
default = []
crv = ["dep:ruvector-crv", "dep:ruvector-gnn", "dep:serde", "dep:serde_json"]

[dependencies]
ruvector-mincut = { workspace = true }
ruvector-attn-mincut = { workspace = true }
ruvector-temporal-tensor = { workspace = true }
ruvector-solver = { workspace = true }
ruvector-attention = { workspace = true }
ruvector-crv = { workspace = true, optional = true }
ruvector-gnn = { workspace = true, optional = true }

[dev-dependencies]
approx = "0.5"
criterion = { workspace = true }

[[bench]]
name = "crv_bench"
harness = false
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `criterion` | 0.5 | 基准测试框架 |
| `ruvector-crv` | 0.1.1 | CRV 协议核心实现 |
| `ruvector-gnn` | 2.0.5 | GNN 层与可微搜索 |
| `ruvector-attention` | 2.0.4 | 多头注意力与双曲运算 |
| `ruvector-mincut` | 2.0.4 | MinCut 分区与 SNN |
| `serde` | 1.0 | 序列化支持 |
| `serde_json` | 1.0 | JSON 序列化 |

### 5.2 内部模块交互

```rust
// src/lib.rs - 模块结构
#[cfg(feature = "crv")]
pub mod crv;      // CRV 集成 (1430 行)
pub mod mat;       // MAT 模块 (呼吸/心跳/三角定位)
pub mod signal;    // 信号处理 (子载波/频谱图/BVP/Fresnel)
pub mod viewpoint; // 视角处理 (注意力/融合/几何/相干)
```

### 5.3 被调用方（下游使用者）

通过搜索项目代码，发现以下潜在调用方：

```bash
# 检查哪些 crate 依赖 wifi-densepose-ruvector
grep -r "wifi-densepose-ruvector" rust-port/wifi-densepose-rs/crates/*/Cargo.toml
```

当前为独立 benchmark，主要被：
- CI/CD 流程调用 (`cargo bench`)
- 开发者本地性能测试

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存分配热点

```rust
// crv_bench.rs:166-177 - 批处理测试中的重复分配
b.iter(|| {
    let mut manager = CrvSessionManager::new(CrvConfig { ... });  // 每次迭代新建
    for frame in black_box(&frames) {
        manager.add_stage_i("gc-batch", frame).unwrap();  // 内部多次 Vec 分配
    }
})
```

**风险**：每次迭代创建新 manager 和 session，未测试真实场景下的长期运行性能。

#### 6.1.2 维度硬编码不一致

```rust
// 测试使用 64 维
let config = CrvConfig { dimensions: 64, ..Default::default() };

// 但默认配置是 384 维
impl Default for CrvConfig {
    fn default() -> Self {
        Self { dimensions: 384, ... }
    }
}
```

**风险**：基准测试结果可能与生产环境（使用默认 384 维）性能特征不符。

#### 6.1.3 合成数据局限性

```rust
fn make_stroke(n: usize) -> Vec<(f32, f32)> {
    (0..n)
        .map(|i| {
            let t = i as f32 / n as f32;
            (t, (t * std::f32::consts::TAU).sin() * 0.5 + 0.5)  // 正弦合成数据
        })
        .collect()
}
```

**风险**：合成正弦数据无法代表真实 CSI 信号的噪声特征和异常模式。

### 6.2 边界条件

| 边界 | 当前处理 | 潜在问题 |
|------|----------|----------|
| 空输入 | 返回错误 | 测试未覆盖错误路径性能 |
| 单个子载波 | 返回 Land 类型 | 未在 benchmark 中测试 |
| 维度不匹配 | panic/错误 | 未测试跨维度操作 |
| 会话不存在 | 返回 SessionNotFound | benchmark 中总是预先创建 |
| 零嵌入向量 | 归一化失败 | 未测试边界值 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加真实数据测试路径**
```rust
// 建议添加
#[cfg(feature = "real-data-bench")]
fn gestalt_classify_real_data(c: &mut Criterion) {
    let csi_frames = load_csi_from_file("test_data/csi_sample.npy");
    // ... 真实数据测试
}
```

2. **统一维度配置**
```rust
// 建议使用常量
const BENCH_DIMENSIONS: usize = 384;  // 与生产默认一致
```

3. **添加内存分配统计**
```rust
// 使用 criterion 的 throughput 和 measurement
c.bench_function("gestalt_classify_batch", |b| {
    b.iter_batched(
        || setup(),
        |data| process(data),
        BatchSize::SmallInput,
    );
});
```

#### 6.3.2 中期改进

1. **并发基准测试**
```rust
// 测试多线程场景
fn concurrent_sessions(c: &mut Criterion) {
    use std::thread;
    // 模拟多会话并发处理
}
```

2. **长时间运行稳定性测试**
```rust
// 检测内存泄漏和性能衰减
fn long_running_session(c: &mut Criterion) {
    // 持续添加 10000+ 帧
}
```

3. **跨平台性能对比**
```rust
// 添加 target_os 条件编译
#[cfg(target_os = "linux")]
fn linux_optimized_pipeline(c: &mut Criterion) { ... }
```

#### 6.3.3 长期架构建议

1. **分离 I/O 与计算基准**：当前测试混合了配置创建和数据处理，建议分离
2. **引入火焰图生成**：集成 `pprof` 生成 CPU 火焰图
3. **建立性能预算**：定义每个阶段的 SLA 阈值（如 Stage I < 1ms）

### 6.4 测试覆盖缺口

| 功能 | 单元测试 | Benchmark | 缺口 |
|------|----------|-----------|------|
| Stage I 编码 | ✅ | ✅ | 无 |
| Stage II 编码 | ✅ | ✅ | 无 |
| Stage III 编码 | ✅ | ❌ | 缺少独立 benchmark |
| Stage IV 编码 | ✅ | ❌ | 缺少独立 benchmark |
| Stage V 探针 | ✅ | ✅ | 无 |
| Stage VI 分区 | ✅ | ✅ | 无 |
| 交叉收敛 | ✅ | ✅ | 无 |
| 错误处理 | ✅ | ❌ | 未测试错误路径性能 |

---

## 7. 附录：关键类型定义

### 7.1 CRV 核心类型 (patches/ruvector-crv/src/types.rs)

```rust
/// CRV 配置
pub struct CrvConfig {
    pub dimensions: usize,              // 默认 384
    pub curvature: f32,                 // Poincaré ball 曲率
    pub aol_threshold: f32,             // AOL 检测阈值
    pub refractory_period_ms: f64,      // SNN 不应期
    pub snn_dt: f64,                    // SNN 时间步
    pub search_temperature: f32,        // 可微搜索温度
    pub convergence_threshold: f32,     // 收敛阈值
}

/// Gestalt 类型枚举
pub enum GestaltType {
    Manmade, Natural, Movement, Energy, Water, Land
}

/// 感官模态枚举
pub enum SensoryModality {
    Texture, Color, Temperature, Sound, Smell, Taste, Dimension, Luminosity
}

/// 会话条目
pub struct CrvSessionEntry {
    pub session_id: SessionId,
    pub coordinate: TargetCoordinate,
    pub stage: u8,
    pub embedding: Vec<f32>,
    pub metadata: HashMap<String, serde_json::Value>,
    pub timestamp_ms: u64,
}
```

### 7.2 WiFi CRV 管道类型 (src/crv/mod.rs)

```rust
/// WiFi CRV 管道主入口
pub struct WifiCrvPipeline {
    manager: CrvSessionManager,
    gestalt: CsiGestaltClassifier,
    sensory: CsiSensoryEncoder,
    config: WifiCrvConfig,
}

/// CSI CRV 处理结果
pub struct CsiCrvResult {
    pub gestalt: GestaltType,
    pub gestalt_confidence: f32,
    pub gestalt_embedding: Vec<f32>,
    pub sensory_embedding: Vec<f32>,
}

/// 相干门状态映射
pub enum CoherenceGateState {
    Accept,         // 清洁信号线
    PredictOnly,    // 轻度 AOL
    Reject,         // 强 AOL
    Recalibrate,    // 环境变化
}
```

---

*文档生成时间: 2026-04-05*  
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/benches/*  
*执行器: kimi (k2p5)*
