# ruvector-crv 深度研究文档

**研究对象**: `rust-port/wifi-densepose-rs/patches/ruvector-crv`  
**研究范围**: 代码、配置、测试、依赖关系  
**执行器**: kimi (k2p5)  
**时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 项目定位

`ruvector-crv` 是一个实现 **CRV (Coordinate Remote Viewing)** 协议的 Rust 库，将传统的6阶段远程观察方法论映射到向量数据库子系统。该库是 `wifi-densepose-rs` 项目的一部分，作为 ruvector 生态系统的一个补丁组件存在。

### 1.2 核心职责

| 职责领域 | 描述 |
|---------|------|
| 信号线数据编码 | 将6阶段CRV数据（ideograms、感官印象、空间草图等）编码为固定维度嵌入向量 |
| 会话管理 | 维护多会话状态，支持跨会话收敛分析 |
| 多观察者协调 | 比较不同观察者对同一目标的信号线数据，找出共识 |
| WiFi CSI集成 | 将WiFi信道状态信息(CSI)映射到CRV阶段进行分类和处理 |

### 1.3 在系统中的位置

```
wifi-densepose-rs (workspace)
├── crates/wifi-densepose-ruvector/     # 集成层 (调用方)
│   └── src/crv/mod.rs                  # WiFi CRV Pipeline封装
├── patches/
│   └── ruvector-crv/                   # ← 本研究目标 (被集成方)
│       ├── src/lib.rs                  # 库入口
│       ├── src/session.rs              # 会话管理器
│       ├── src/stage_*.rs              # 6阶段编码器
│       └── ...
└── vendor/ruvector/                    # ruvector依赖库
```

---

## 2. 功能点目的

### 2.1 CRV六阶段映射

| CRV阶段 | 数据类型 | ruvector组件 | 功能目的 |
|--------|---------|-------------|---------|
| Stage I (Ideograms) | 手势原语 | Poincaré ball 双曲嵌入 | 将手势轨迹分类为6种基本类型(Manmade/Natural/Movement/Energy/Water/Land) |
| Stage II (Sensory) | 纹理、颜色、温度 | Multi-head attention向量 | 融合多感官模态印象为统一表示 |
| Stage III (Dimensional) | 空间草图 | GNN图拓扑 | 编码空间元素及其关系为图结构 |
| Stage IV (Emotional) | AOL(分析覆盖)、无形属性 | SNN时间编码 | 检测信号污染，区分纯净信号与分析干扰 |
| Stage V (Interrogation) | 信号线探测 | 可微搜索 | 通过查询探测累积数据，支持梯度优化 |
| Stage VI (3D Model) | 复合模型 | MinCut分区 | 将累积数据分区为不同的目标方面 |

### 2.2 关键功能模块

#### 2.2.1 Stage I: 手势编码 (stage_i.rs)
- **目的**: 将观察者的手势轨迹转换为双曲空间嵌入
- **核心算法**: Poincaré ball模型 + Möbius加法
- **输出**: 固定维度向量(默认384维)，编码手势类型和轨迹特征

#### 2.2.2 Stage II: 感官编码 (stage_ii.rs)
- **目的**: 融合8种感官模态(纹理/颜色/温度/声音/气味/味道/尺寸/亮度)
- **核心算法**: Multi-head Attention机制
- **输出**: 统一感官嵌入向量

#### 2.2.3 Stage III: 空间编码 (stage_iii.rs)
- **目的**: 编码空间草图元素及其关系
- **核心算法**: GNN (图神经网络) 消息传递
- **输出**: 图级别嵌入

#### 2.2.4 Stage IV: 情感/AOL编码 (stage_iv.rs)
- **目的**: 检测分析覆盖(AOL)污染，编码情感影响
- **核心算法**: SNN (脉冲神经网络) 时间编码
- **关键特性**: 高频率脉冲爆发 = AOL污染；持续低频 = 纯净信号

#### 2.2.5 Stage V: 探测引擎 (stage_v.rs)
- **目的**: 对累积数据进行查询探测
- **核心算法**: 可微搜索 + 软注意力
- **输出**: 注意力权重和top-k候选

#### 2.2.6 Stage VI: 复合建模 (stage_vi.rs)
- **目的**: 将累积数据分区为不同目标方面
- **核心算法**: MinCut图分区
- **输出**: 目标分区及其质心

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 核心类型定义 (types.rs)

```rust
// 6种手势原语类型
pub enum GestaltType {
    Manmade,   // 人造结构
    Natural,   // 自然形态
    Movement,  // 动态信号
    Energy,    // 热/电磁/力
    Water,     // 水性/流体
    Land,      // 陆地/地质
}

// 8种感官模态
pub enum SensoryModality {
    Texture,      // 表面纹理
    Color,        // 视觉颜色
    Temperature,  // 热印象
    Sound,        // 听觉印象
    Smell,        // 嗅觉印象
    Taste,        // 味觉印象
    Dimension,    // 尺寸/比例
    Luminosity,   // 亮度
}

// 会话条目 - 存储在数据库中的完整记录
pub struct CrvSessionEntry {
    pub session_id: SessionId,      // 会话标识
    pub coordinate: TargetCoordinate, // 目标坐标
    pub stage: u8,                  // CRV阶段(1-6)
    pub embedding: Vec<f32>,        // 嵌入向量
    pub metadata: HashMap<String, serde_json::Value>,
    pub timestamp_ms: u64,
}

// 配置参数
pub struct CrvConfig {
    pub dimensions: usize,           // 嵌入维度(默认384)
    pub curvature: f32,              // Poincaré ball曲率
    pub aol_threshold: f32,          // AOL异常检测阈值
    pub refractory_period_ms: f64,   // SNN不应期
    pub snn_dt: f64,                 // SNN时间步长
    pub search_temperature: f32,     // 可微搜索温度
    pub convergence_threshold: f32,  // 收敛阈值
}
```

#### 3.1.2 阶段数据结构

```rust
// Stage I: 手势数据
pub struct StageIData {
    pub stroke: Vec<(f32, f32)>,           // 手势轨迹点序列
    pub spontaneous_descriptor: String,    // 自发描述词
    pub classification: GestaltType,       // 分类结果
    pub confidence: f32,                   // 置信度(0-1)
}

// Stage II: 感官数据
pub struct StageIIData {
    pub impressions: Vec<(SensoryModality, String)>, // (模态, 描述)对
    pub feature_vector: Option<Vec<f32>>,  // 预计算特征向量
}

// Stage III: 空间数据
pub struct StageIIIData {
    pub sketch_elements: Vec<SketchElement>,       // 草图元素
    pub relationships: Vec<SpatialRelationship>,   // 空间关系
}

// Stage IV: 情感/AOL数据
pub struct StageIVData {
    pub emotional_impact: Vec<(String, f32)>,  // (情感, 强度)对
    pub tangibles: Vec<String>,                // 有形印象
    pub intangibles: Vec<String>,              // 无形概念
    pub aol_detections: Vec<AOLDetection>,     // AOL检测事件
}

// AOL检测事件
pub struct AOLDetection {
    pub content: String,           // AOL内容
    pub timestamp_ms: u64,         // 时间戳
    pub flagged: bool,             // 是否被标记
    pub anomaly_score: f32,        // 异常分数(0-1)
}
```

### 3.2 关键流程

#### 3.2.1 Stage I 编码流程 (stage_i.rs)

```rust
// 1. 特征提取 - 从手势轨迹提取几何特征
fn encode_stroke(&self, stroke: &[(f32, f32)]) -> Vec<f32> {
    // 特征1: 轨迹统计(质心x/y)
    // 特征2: 边界框宽高比
    // 特征3: 总路径长度(归一化)
    // 特征4: 角度分布(8个bin的直方图)
    // 特征5: 曲率方差
    // 最后L2归一化，确保在Poincaré ball内
}

// 2. 完整编码流程
pub fn encode(&self, data: &StageIData) -> Vec<f32> {
    let stroke_features = self.encode_stroke(&data.stroke)?;
    let prototype = &self.prototypes[data.classification.index()];
    
    // 通过Möbius加法结合手势特征和原型
    let combined = mobius_add(&stroke_features, prototype, self.curvature);
    
    // 按置信度加权
    let weighted = combined.iter()
        .map(|&v| v * data.confidence + stroke_features[0] * (1.0 - data.confidence))
        .collect();
    
    // 投影回Poincaré ball
    project_to_ball(&weighted, self.curvature, 1e-7)
}
```

#### 3.2.2 Stage IV SNN时间编码流程 (stage_iv.rs)

```rust
// 网络结构: 3层 (Input -> Hidden -> Output)
// - Input: 接收情感强度作为电流输入
// - Hidden: 带循环连接，处理时间模式
// - Output: 产生嵌入维度

pub fn encode(&self, data: &StageIVData) -> Vec<f32> {
    // 1. 将情感强度转换为输入电流
    let currents = emotional_to_currents(&data.emotional_impact);
    
    // 2. 运行SNN模拟 (100ms)
    let mut network = self.create_network(input_size);
    for step in 0..100 {
        // 注入调制电流
        network.inject_current(&modulated_currents);
        let spikes = network.step();
        // 记录脉冲计数...
    }
    
    // 3. 构建嵌入向量
    // - 前1/3: 脉冲计数特征
    // - 中1/3: 膜电位输出
    // - 后1/3: 文本特征(有形/无形)
    // 最后1维: AOL污染水平
    
    // 4. L2归一化
}
```

#### 3.2.3 跨会话收敛分析流程 (session.rs)

```rust
pub fn find_convergence(&self, coordinate: &str, min_similarity: f32) -> ConvergenceResult {
    // 1. 收集目标坐标的所有会话
    let relevant_sessions: Vec<&Session> = ...;
    
    // 2. 比较所有会话对
    for session_a in relevant_sessions {
        for session_b in relevant_sessions {
            // 3. 逐阶段比较
            for stage in 1..=6 {
                // 4. 计算余弦相似度
                let sim = cosine_similarity(emb_a, emb_b);
                if sim >= min_similarity {
                    // 记录收敛对
                }
            }
        }
    }
    
    // 5. 计算共识嵌入(收敛嵌入的均值)
    let consensus_embedding = compute_mean(convergent_embeddings);
}
```

### 3.3 协议与接口

#### 3.3.1 公共API (lib.rs)

```rust
// 主要导出类型
pub use session::CrvSessionManager;
pub use stage_i::StageIEncoder;
pub use stage_ii::StageIIEncoder;
pub use stage_iii::StageIIIEncoder;
pub use stage_iv::StageIVEncoder;
pub use stage_v::StageVEngine;
pub use stage_vi::StageVIModeler;

// 数据类型
pub use types::{
    AOLDetection, ConvergenceResult, CrossReference, CrvConfig, CrvSessionEntry,
    GeometricKind, GestaltType, SensoryModality, SignalLineProbe, SketchElement,
    SpatialRelationType, SpatialRelationship, StageIData, StageIIData, StageIIIData,
    StageIVData, StageVData, StageVIData, TargetPartition,
};
```

#### 3.3.2 会话管理器接口 (session.rs)

```rust
impl CrvSessionManager {
    pub fn new(config: CrvConfig) -> Self;
    pub fn create_session(&mut self, session_id: SessionId, coordinate: TargetCoordinate) -> CrvResult<()>;
    pub fn add_stage_i(&mut self, session_id: &str, data: &StageIData) -> CrvResult<Vec<f32>>;
    pub fn add_stage_ii(&mut self, session_id: &str, data: &StageIIData) -> CrvResult<Vec<f32>>;
    pub fn add_stage_iii(&mut self, session_id: &str, data: &StageIIIData) -> CrvResult<Vec<f32>>;
    pub fn add_stage_iv(&mut self, session_id: &str, data: &StageIVData) -> CrvResult<Vec<f32>>;
    pub fn run_stage_v(&mut self, session_id: &str, probe_queries: &[(&str, u8, Vec<f32>)], k: usize) -> CrvResult<StageVData>;
    pub fn run_stage_vi(&mut self, session_id: &str) -> CrvResult<StageVIData>;
    pub fn find_convergence(&self, coordinate: &str, min_similarity: f32) -> CrvResult<ConvergenceResult>;
    pub fn get_session_embeddings(&self, session_id: &str) -> CrvResult<Vec<CrvSessionEntry>>;
    pub fn session_entry_count(&self, session_id: &str) -> usize;
    pub fn session_count(&self) -> usize;
    pub fn remove_session(&mut self, session_id: &str) -> bool;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruvector-crv/
├── Cargo.toml              # 包配置
├── Cargo.toml.orig         # 原始Cargo.toml备份
├── Cargo.lock              # 依赖锁定
├── README.md               # 文档(非研究目标)
└── src/
    ├── lib.rs              # 库入口，模块导出，文档测试
    ├── error.rs            # 错误类型定义
    ├── types.rs            # 核心数据结构定义
    ├── session.rs          # 会话管理器实现
    ├── stage_i.rs          # Stage I: Poincaré ball手势编码
    ├── stage_ii.rs         # Stage II: Multi-head感官编码
    ├── stage_iii.rs        # Stage III: GNN空间编码
    ├── stage_iv.rs         # Stage IV: SNN情感/AOL编码
    ├── stage_v.rs          # Stage V: 可微搜索探测
    └── stage_vi.rs         # Stage VI: MinCut分区
```

### 4.2 关键代码路径

| 功能 | 文件 | 关键函数/结构 |
|-----|------|--------------|
| 手势分类 | stage_i.rs:165-266 | `CsiGestaltClassifier::classify()` |
| Poincaré编码 | stage_i.rs:185-203 | `StageIEncoder::encode()` |
| 感官特征提取 | stage_i.rs:412-496 | `CsiSensoryEncoder::extract()` |
| 多模态注意力 | stage_ii.rs:101-130 | `StageIIEncoder::encode()` |
| GNN空间编码 | stage_iii.rs:112-183 | `StageIIIEncoder::encode()` |
| SNN脉冲模拟 | stage_iv.rs:126-205 | `StageIVEncoder::encode()` |
| AOL检测 | stage_iv.rs:99-119 | `StageIVEncoder::detect_aol()` |
| 可微搜索 | stage_v.rs:40-61 | `StageVEngine::probe()` |
| MinCut分区 | stage_vi.rs:86-222 | `StageVIModeler::partition()` |
| 跨会话收敛 | session.rs:273-379 | `CrvSessionManager::find_convergence()` |
| CSI帧处理 | crv/mod.rs:621-668 | `WifiCrvPipeline::process_csi_frame()` |

### 4.3 WiFi集成层代码路径

位于 `crates/wifi-densepose-ruvector/src/crv/mod.rs`:

| 功能 | 行号范围 | 描述 |
|-----|---------|------|
| CSI手势分类 | 137-393 | `CsiGestaltClassifier` - 将CSI幅度/相位映射到6种手势类型 |
| 感官特征提取 | 395-562 | `CsiSensoryEncoder` - 提取6种感官模态特征 |
| WiFi CRV管道 | 568-856 | `WifiCrvPipeline` - 主入口点，协调6阶段处理 |
| AP拓扑映射 | 677-713 | `add_mesh_topology()` - 将AP网格映射为Stage III空间数据 |
| 相干门映射 | 715-780 | `add_coherence_state()` - 将相干门状态映射为AOL检测 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml依赖

```toml
[dependencies]
ruvector-attention = "0.1.31"      # Stage I双曲函数, Stage II注意力机制
ruvector-gnn = { version = "2.0", default-features = false }  # Stage III GNN, Stage V搜索
ruvector-mincut = { version = "2.0", default-features = false, features = ["exact"] }  # Stage IV SNN, Stage VI MinCut
serde = { version = "1.0", features = ["derive"] }  # 序列化
serde_json = "1.0"                # JSON序列化
thiserror = "1.0"                 # 错误处理
```

### 5.2 外部库调用关系

```
ruvector-crv
├── ruvector_attention
│   ├── hyperbolic::              # Stage I使用
│   │   ├── exp_map               # 指数映射
│   │   ├── log_map               # 对数映射
│   │   ├── mobius_add            # Möbius加法
│   │   ├── poincare_distance     # Poincaré距离
│   │   ├── project_to_ball       # 投影到球内
│   │   └── frechet_mean          # Fréchet均值
│   ├── traits::Attention         # Stage II使用
│   └── MultiHeadAttention        # Stage II使用
├── ruvector_gnn
│   ├── layer::RuvectorLayer      # Stage III使用
│   └── search
│       ├── cosine_similarity     # 多处使用
│       └── differentiable_search # Stage V使用
└── ruvector_mincut
    ├── snn                       # Stage IV使用
    │   ├── LayerConfig
    │   ├── NetworkConfig
    │   ├── NeuronConfig
    │   └── SpikingNetwork
    └── prelude::*                # Stage VI使用 (MinCutBuilder)
```

### 5.3 调用方关系

```
crates/wifi-densepose-ruvector/src/crv/mod.rs (调用方)
    ├── 导入: ruvector_crv::*
    ├── 封装: WifiCrvPipeline (主入口)
    ├── 域适配: CsiGestaltClassifier (CSI→CRV映射)
    └── 域适配: CsiSensoryEncoder (CSI特征→感官模态)
```

### 5.4 特性标志

在 `wifi-densepose-ruvector/Cargo.toml` 中:
```toml
[features]
default = []
crv = ["dep:ruvector-crv", "dep:ruvector-gnn", "dep:serde", "dep:serde_json"]
```

`ruvector-crv` 是可选依赖，通过 `crv` 特性启用。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法风险

| 风险点 | 描述 | 影响 |
|-------|------|------|
| SNN参数敏感 | Stage IV的脉冲神经网络对`aol_threshold`、`refractory_period_ms`参数敏感 | 可能导致AOL检测假阳性/假阴性 |
| MinCut退化 | Stage VI在嵌入相似度均一时无法有效分区 | 可能产生单分区结果 |
| 双曲数值稳定 | Poincaré ball在边界附近数值不稳定 | 极端情况下可能产生NaN |
| 哈希编码冲突 | Stage II使用简单哈希编码文本描述 | 不同描述可能映射到相似向量 |

#### 6.1.2 代码风险

| 风险点 | 位置 | 描述 |
|-------|------|------|
| unwrap使用 | stage_iii.rs:34 | GNN层创建使用`expect`，可能panic |
| 硬编码参数 | stage_vi.rs:33 | `edge_threshold = 0.2` 无配置接口 |
| 时间戳固定 | session.rs:465 | `timestamp_ms: 0` 未实际记录时间 |
| 模拟步数固定 | stage_iv.rs:138 | SNN模拟固定100步，无自适应 |

### 6.2 边界条件

#### 6.2.1 输入边界

```rust
// 空输入处理
- Stage I: stroke为空 -> 返回EmptyInput错误
- Stage II: impressions为空 -> 返回EmptyInput错误
- Stage III: sketch_elements为空 -> 返回EmptyInput错误
- Stage V: candidates为空 -> 返回EmptyInput错误
- Stage VI: embeddings < 2 -> 返回单分区

// 维度边界
- 最小维度: 无硬性限制，但32维以下效果可能不佳
- 默认维度: 384
- Stage II要求: dim % NUM_MODALITIES(8) 应可整除
```

#### 6.2.2 性能边界

| 指标 | 观测值 | 来源 |
|-----|-------|------|
| Stage I单帧处理 | ~微秒级 | crv_bench.rs:131-150 |
| Stage II单帧处理 | ~微秒级 | crv_bench.rs:182-201 |
| 完整会话管道 | ~毫秒级 | crv_bench.rs:205-259 |
| 双会话收敛分析 | ~毫秒级 | crv_bench.rs:263-313 |
| 维度扩展性 | 32/128/384维 | crv_bench.rs:338-372 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加时间戳记录**
   ```rust
   // session.rs:465
   timestamp_ms: std::time::SystemTime::now()
       .duration_since(std::time::UNIX_EPOCH)
       .unwrap_or_default()
       .as_millis() as u64,
   ```

2. **暴露MinCut阈值配置**
   ```rust
   // stage_vi.rs:30-35
   pub fn new(config: &CrvConfig) -> Self {
       Self {
           edge_threshold: config.edge_threshold, // 从配置读取
           // ...
       }
   }
   ```

3. **SNN模拟步数参数化**
   ```rust
   // stage_iv.rs
   pub fn encode_with_steps(&self, data: &StageIVData, steps: usize) -> CrvResult<Vec<f32>>
   ```

#### 6.3.2 中期改进

1. **增量式收敛分析**
   - 当前`find_convergence`每次重新计算所有会话对
   - 建议添加增量更新机制，仅计算新条目

2. **AOL检测置信度校准**
   - 当前使用固定阈值`aol_threshold`
   - 建议添加自适应阈值或基于历史数据的校准

3. **GNN层数配置**
   - 当前Stage III仅使用单层GNN
   - 建议支持多层GNN配置以捕获更深层的空间关系

#### 6.3.3 长期改进

1. **持久化存储集成**
   - 当前会话仅存储在内存中
   - 建议添加可选的数据库持久化层

2. **分布式收敛分析**
   - 当前跨会话分析在单线程进行
   - 建议支持并行计算和分布式会话存储

3. **学习式手势原型**
   - 当前Stage I使用固定初始化的原型
   - 建议支持从数据中学习原型位置

### 6.4 测试覆盖

当前测试覆盖良好，包含:
- 单元测试: 每个模块的`#[cfg(test)]`部分
- 集成测试: `lib.rs`中的端到端会话测试
- 基准测试: `crates/wifi-densepose-ruvector/benches/crv_bench.rs`

建议补充:
- 边界条件测试(极大/极小维度)
- 并发会话测试
- 数值稳定性测试(双曲边界)

---

## 7. 总结

`ruvector-crv` 是一个将CRV方法论与向量数据库技术相结合的创新库。它通过6个阶段的处理管道，将非结构化的感知数据(手势、感官印象、空间关系等)编码为结构化的嵌入向量，支持多观察者收敛分析和信号污染检测。

该库在 `wifi-densepose-rs` 项目中扮演关键角色，将WiFi CSI信号处理与高级语义分析桥接起来，为灾难检测和人员定位提供了一种新颖的信号处理方法。

**核心优势**:
- 方法论创新: 将传统CRV协议映射到现代ML技术
- 模块化设计: 6个阶段可独立使用或组合
- 跨会话分析: 支持多观察者共识检测
- 污染检测: 通过SNN检测分析覆盖(AOL)

**主要限制**:
- 部分参数硬编码，缺乏配置灵活性
- 会话数据仅内存存储，无持久化
- SNN和MinCut对参数敏感
