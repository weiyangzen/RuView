# ruvector-crv 代码库深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

`ruvector-crv` 是一个实现 **CRV (Coordinate Remote Viewing)** 协议的 Rust 库，将6阶段信号线方法论映射到 ruvector 向量数据库子系统。该库是 WiFi-DensePose 项目的核心组件，用于 WiFi CSI (Channel State Information) 信号处理与感知。

### 1.2 CRV 六阶段映射

| CRV 阶段 | 数据类型 | ruvector 组件 | 核心算法 |
|---------|---------|--------------|---------|
| Stage I (Ideograms) | Gestalt 原语 | Poincaré ball 双曲嵌入 | 双曲几何 + Möbius 加法 |
| Stage II (Sensory) | 纹理、颜色、温度 | 多头注意力向量 | Multi-Head Attention |
| Stage III (Dimensional) | 空间草图 | GNN 图拓扑 | 图神经网络消息传递 |
| Stage IV (Emotional) | AOL、无形感知 | SNN 时间编码 | 脉冲神经网络 |
| Stage V (Interrogation) | 信号线探测 | 可微分搜索 | Soft Attention + 余弦相似度 |
| Stage VI (3D Model) | 复合模型 | MinCut 分区 | 图割算法 |

### 1.3 核心职责

1. **会话管理**: 管理 CRV 会话作为有向无环图 (DAG)，每个会话按阶段 I-VI 推进
2. **跨会话收敛分析**: 找出多个观测者针对同一坐标的数据一致性
3. **AOL (Analytical Overlay) 检测**: 识别分析性思维对原始感知的污染
4. **嵌入生成**: 将各种感知数据编码为统一维度的向量表示

---

## 2. 功能点目的

### 2.1 Stage I: 格式塔编码 (stage_i.rs)

**目的**: 将 ideogram 笔迹轨迹编码为双曲空间中的向量表示。

**关键功能**:
- 从笔迹提取几何特征（曲率统计、速度分布、角度分布、边界框比例）
- 使用 Poincaré ball 模型进行双曲嵌入
- 6 种格式塔类型的原型嵌入（人造、自然、运动、能量、水、土地）
- 通过 Möbius 加法结合笔迹特征与格式塔原型
- Fréchet 均值计算用于多会话共识

### 2.2 Stage II: 感官编码 (stage_ii.rs)

**目的**: 将感官印象（纹理、颜色、温度等）编码为统一向量。

**关键功能**:
- 8 种感官模态处理（纹理、颜色、温度、声音、气味、味道、尺寸、亮度）
- 基于确定性哈希的文本描述符编码
- 多头注意力机制融合多模态输入
- 模态分布查询构建

### 2.3 Stage III: 空间编码 (stage_iii.rs)

**目的**: 将空间草图和几何关系编码为图级别嵌入。

**关键功能**:
- 8 种几何原语支持（点、线、曲线、矩形、圆、三角形、多边形、自由形）
- 8 种空间关系建模（相邻、包含、上方、下方、内部、环绕、连接、分离）
- GNN 层进行空间消息传递
- 均值池化聚合为图级别嵌入

### 2.4 Stage IV: 情感/AOL 编码 (stage_iv.rs)

**目的**: 通过脉冲神经网络检测 AOL 污染并编码情感数据。

**关键功能**:
- 3 层 SNN（输入、隐藏、输出）带递归连接
- 高频脉冲爆发检测 AOL 污染
- 不应期机制防止 AOL 级联
- 脉冲率分析与异常检测
- 文本回退编码（当无强度时间序列时）

### 2.5 Stage V: 审问引擎 (stage_v.rs)

**目的**: 通过可微分搜索探测累积的会话数据。

**关键功能**:
- 软注意力权重的可微分搜索
- 跨阶段交叉引用发现相关性
- 温度参数控制搜索 softmax
- 查询嵌入与候选嵌入的相似度计算

### 2.6 Stage VI: 复合建模 (stage_vi.rs)

**目的**: 使用 MinCut 分区识别会话数据中的自然聚类边界。

**关键功能**:
- 基于余弦相似度的相似图构建
- MinCut 算法分区（主方面/次方面）
- 贪婪二分算法最大化组间不相似性
- 分区质心计算与置信度评估

### 2.7 会话管理 (session.rs)

**目的**: 协调所有阶段编码器并管理会话生命周期。

**关键功能**:
- 会话创建与删除
- 阶段数据添加（I-VI）
- 跨会话收敛分析
- 共识嵌入计算（收敛嵌入的均值）
- 会话条目检索与计数

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 核心类型定义 (types.rs)

```rust
// 格式塔类型枚举 - 6种基本感知原语
pub enum GestaltType {
    Manmade,   // 人造结构
    Natural,   // 有机自然形态
    Movement,  // 动态运动信号
    Energy,    // 热/电磁/力
    Water,     // 流体/湿润
    Land,      // 固体/地形
}

// 感官模态 - 8种感知通道
pub enum SensoryModality {
    Texture,      // 表面纹理
    Color,        // 视觉颜色
    Temperature,  // 温度印象
    Sound,        // 听觉
    Smell,        // 嗅觉
    Taste,        // 味觉
    Dimension,    // 尺寸/尺度
    Luminosity,   // 亮度
}

// 空间关系类型
pub enum SpatialRelationType {
    Adjacent,    // 相邻
    Contains,    // 包含
    Above,       // 上方
    Below,       // 下方
    Inside,      // 内部
    Surrounding, // 环绕
    Connected,   // 连接
    Separated,   // 分离
}

// AOL 检测事件
pub struct AOLDetection {
    pub content: String,       // AOL 内容
    pub timestamp_ms: u64,     // 时间戳
    pub flagged: bool,         // 是否标记
    pub anomaly_score: f32,    // 异常分数 (0.0-1.0)
}

// CRV 配置
pub struct CrvConfig {
    pub dimensions: usize,            // 嵌入维度 (默认 384)
    pub curvature: f32,               // Poincaré ball 曲率
    pub aol_threshold: f32,           // AOL 检测阈值
    pub refractory_period_ms: f64,    // SNN 不应期
    pub snn_dt: f64,                  // SNN 时间步长
    pub search_temperature: f32,      // 可微分搜索温度
    pub convergence_threshold: f32,   // 收敛阈值
}
```

#### 3.1.2 会话管理结构 (session.rs)

```rust
// 内部会话条目
struct SessionEntry {
    embedding: Vec<f32>,
    stage: u8,              // 阶段 1-6
    entry_index: usize,     // 阶段内条目索引
    metadata: HashMap<String, serde_json::Value>,
    timestamp_ms: u64,
}

// 完整 CRV 会话
struct Session {
    id: SessionId,
    coordinate: TargetCoordinate,
    entries: Vec<SessionEntry>,
}

// 会话管理器
pub struct CrvSessionManager {
    config: CrvConfig,
    stage_i: StageIEncoder,
    stage_ii: StageIIEncoder,
    stage_iii: StageIIIEncoder,
    stage_iv: StageIVEncoder,
    stage_v: StageVEngine,
    stage_vi: StageVIModeler,
    sessions: HashMap<SessionId, Session>,
}
```

### 3.2 关键流程

#### 3.2.1 Stage I 编码流程

```
StageIData (笔迹轨迹)
    ↓
encode_stroke() - 提取几何特征
    ├─ 质心计算 (cx, cy)
    ├─ 边界框宽高比
    ├─ 路径长度归一化
    ├─ 角度分布（8个bin直方图）
    └─ 曲率方差
    ↓
特征向量 (dim维)
    ↓
mobius_add() - 与格式塔原型结合
    ↓
project_to_ball() - 投影到 Poincaré ball
    ↓
最终嵌入向量
```

**关键算法细节**:
- 笔迹特征提取使用 8-bin 角度直方图（索引 4-11）
- 曲率计算使用叉积公式: `cross / (ds1 * ds2)`
- Möbius 加法公式: `x ⊕ y = (1 + 2c⟨x,y⟩ + c|y|²)x + (1 - c|x|²)y / (1 + 2c⟨x,y⟩ + c²|x|²|y|²)`
- 最终投影确保向量在双曲球内（范数 < 1/√c）

#### 3.2.2 Stage II 编码流程

```
StageIIData (感官印象列表)
    ↓
对每个 (modality, descriptor):
    encode_descriptor() - 哈希编码
        ├─ 模态偏移计算: modality_index * (dim / 8)
        ├─ 字节值分布到子空间（黄金比例相位）
        └─ 模态特定偏置
    ↓
编码后的特征向量列表
    ↓
build_modality_query() - 构建查询向量
    ├─ 统计各模态出现次数
    └─ 按计数比例加权
    ↓
MultiHeadAttention::compute(query, keys, values)
    ↓
统一感官嵌入
```

**关键算法细节**:
- 使用黄金比例 (0.618034) 作为相位增量实现哈希分散
- 多头注意力头数: 8（或维度可整除的约数）
- 查询向量基于模态分布而非学习内容

#### 3.2.3 Stage III 编码流程

```
StageIIIData (草图元素 + 空间关系)
    ↓
对每个 sketch_element:
    encode_element() - 节点特征编码
        ├─ 几何类型 one-hot (8维)
        ├─ 位置编码 (x, y)
        ├─ 尺度编码
        └─ 标签哈希
    ↓
节点特征矩阵
    ↓
对每个节点:
    收集邻居特征（通过空间关系）
    计算边权重: relationship_weight() * strength
    ↓
RuvectorLayer::forward(node, neighbors, weights)
    ↓
聚合节点嵌入
    ↓
均值池化 → 图级别嵌入
```

**边权重映射**:
```rust
Adjacent => 0.8, Contains => 0.9, Above => 0.6, Below => 0.6,
Inside => 0.95, Surrounding => 0.85, Connected => 0.7, Separated => 0.3
```

#### 3.2.4 Stage IV 编码流程

```
StageIVData (情感冲击 + AOL 检测)
    ↓
emotional_to_currents() - 转换为输入电流
    ↓
创建 SpikingNetwork (3层)
    ├─ 输入层: emotional_impact.len() 神经元
    ├─ 隐藏层: input*2 (max 16, min 128) 带递归
    └─ 输出层: min(dim, 64) 神经元
    ↓
运行 100ms 模拟 (100 步)
    ├─ 注入调制电流
    ├─ 记录脉冲计数
    └─ 每 10 步计算脉冲率
    ↓
构建嵌入向量:
    ├─ 前 1/3: 归一化脉冲计数
    ├─ 中 1/3: 膜电位输出
    └─ 后 1/3: 文本特征（tangibles/intangibles 哈希）
    ↓
detect_aol() - 基于脉冲率检测 AOL
    ↓
L2 归一化
```

**SNN 神经元配置**:
- 膜时间常数: 20.0 ms
- 阈值: 1.0 mV
- 不应期: 50.0 ms (可配置)
- 自适应阈值: 0.1
- 稳态调节: 目标率 0.01

#### 3.2.5 Stage V 审问流程

```
查询嵌入 + 候选嵌入列表
    ↓
differentiable_search()
    ├─ 计算查询与候选的余弦相似度
    ├─ softmax(相似度 / 温度)
    └─ 返回 top-k 索引和注意力权重
    ↓
SignalLineProbe { query, target_stage, attention_weights, top_candidates }
    ↓
cross_reference() - 跨阶段交叉引用
    ├─ 对每对 (from_stage, to_stage)
    ├─ 计算所有条目对的余弦相似度
    └─ 阈值过滤 + 排序
    ↓
StageVData { probes, cross_references }
```

#### 3.2.6 Stage VI 分区流程

```
嵌入列表 + 阶段标签
    ↓
build_similarity_graph()
    ├─ 对所有嵌入对计算余弦相似度
    └─ 阈值过滤 (edge_threshold = 0.2)
    ↓
MinCutBuilder::new().exact().with_edges(edges).build()
    ↓
bisect_by_similarity() - 贪婪二分
    ├─ 找到最不相似的两个嵌入作为种子
    └─ 将其他嵌入分配到更近的种子组
    ↓
compute_centroid() - 计算每组的质心
    ↓
StageVIData { partitions, composite_description, partition_confidence }
```

#### 3.2.7 跨会话收敛分析流程

```
坐标字符串 + 最小相似度阈值
    ↓
收集该坐标的所有会话
    ↓
对每对会话 (A, B):
    对每阶段 (1-6):
        收集阶段条目嵌入
        对每对嵌入 (emb_a, emb_b):
            计算余弦相似度
            如果 >= 阈值: 记录收敛
    ↓
计算共识嵌入:
    ├─ 对所有收敛阶段的嵌入求和
    └─ 除以计数得均值
    ↓
ConvergenceResult {
    session_pairs,      // 收敛的会话对
    scores,             // 相似度分数
    convergent_stages,  // 收敛最强的阶段
    consensus_embedding // 共识嵌入
}
```

### 3.3 错误处理

错误类型定义 (error.rs):

```rust
pub enum CrvError {
    DimensionMismatch { expected: usize, actual: usize },
    InvalidStage(u8),                    // 阶段必须是 1-6
    EmptyInput(String),                  // 空输入
    SessionNotFound(String),             // 会话不存在
    EncodingError(String),               // 编码失败
    AttentionError(ruvector_attention::AttentionError),
    SerializationError(serde_json::Error),
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/patches/ruvector-crv/src/
├── lib.rs          # 库入口，模块导出，文档测试
├── error.rs        # 错误类型定义
├── types.rs        # 核心数据结构定义
├── session.rs      # 会话管理器实现
├── stage_i.rs      # Stage I: Poincaré ball 双曲嵌入
├── stage_ii.rs     # Stage II: 多头注意力感官编码
├── stage_iii.rs    # Stage III: GNN 空间图编码
├── stage_iv.rs     # Stage IV: SNN 时间/AOL 编码
├── stage_v.rs      # Stage V: 可微分搜索审问
└── stage_vi.rs     # Stage VI: MinCut 分区
```

### 4.2 关键代码路径

| 功能 | 文件 | 函数/方法 | 行号 |
|-----|------|----------|------|
| 会话创建 | session.rs | `CrvSessionManager::create_session` | 94-116 |
| Stage I 编码 | stage_i.rs | `StageIEncoder::encode` | 185-203 |
| Stage II 编码 | stage_ii.rs | `StageIIEncoder::encode` | 101-130 |
| Stage III 编码 | stage_iii.rs | `StageIIIEncoder::encode` | 112-183 |
| Stage IV 编码 | stage_iv.rs | `StageIVEncoder::encode` | 126-205 |
| Stage V 审问 | stage_v.rs | `StageVEngine::probe` | 40-61 |
| Stage VI 分区 | stage_vi.rs | `StageVIModeler::partition` | 86-222 |
| 收敛分析 | session.rs | `CrvSessionManager::find_convergence` | 273-379 |
| 笔迹特征提取 | stage_i.rs | `StageIEncoder::encode_stroke` | 87-178 |
| AOL 检测 | stage_iv.rs | `StageIVEncoder::detect_aol` | 99-119 |
| 相似图构建 | stage_vi.rs | `StageVIModeler::build_similarity_graph` | 42-58 |

### 4.3 测试覆盖

每个模块都包含 `#[cfg(test)]` 测试:

- **lib.rs**: 版本测试、端到端会话测试
- **types.rs**: 格式塔类型测试、配置默认测试、序列化测试
- **session.rs**: 会话创建、阶段添加、完整流程、重复会话、会话删除测试
- **stage_i.rs**: 编码器创建、笔迹编码、完整编码、分类、距离对称性、切空间往返测试
- **stage_ii.rs**: 编码器创建、描述符编码、完整编码、相似度、空输入测试
- **stage_iii.rs**: 编码器创建、元素编码、完整编码、空元素测试
- **stage_iv.rs**: 编码器创建、纯文本编码、完整 SNN 编码、AOL 检测测试
- **stage_v.rs**: 引擎创建、探测、交叉引用、空探测测试
- **stage_vi.rs**: 建模器创建、单分区、双聚类分区、分区编码测试

---

## 5. 依赖与外部交互

### 5.1 Cargo 依赖 (Cargo.toml)

```toml
[dependencies]
ruvector-attention = "0.1.31"      # 多头注意力 + 双曲几何
ruvector-gnn = "2.0"               # 图神经网络层 + 搜索函数
ruvector-mincut = "2.0"            # MinCut 分区 + SNN 脉冲网络
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
thiserror = "1.0"
```

### 5.2 外部 crate 使用详情

#### ruvector_attention

- **hyperbolic 模块**: `exp_map`, `log_map`, `mobius_add`, `poincare_distance`, `project_to_ball`, `frechet_mean`
- **traits 模块**: `Attention` trait
- **MultiHeadAttention**: Stage II 核心编码器

#### ruvector_gnn

- **layer 模块**: `RuvectorLayer` - Stage III GNN 层
- **search 模块**: `cosine_similarity`, `differentiable_search` - Stage V 搜索

#### ruvector_mincut

- **snn 模块**: `SpikingNetwork`, `LayerConfig`, `NetworkConfig`, `NeuronConfig` - Stage IV SNN
- **prelude 模块**: `MinCutBuilder` - Stage VI 分区

### 5.3 调用方上下文

主要调用方: `wifi-densepose-ruvector` crate 中的 `crv/mod.rs`

**WiFi-DensePose 映射**:

| CRV 阶段 | WiFi-DensePose 映射 |
|---------|-------------------|
| Stage I | CSI 幅度/相位模式分类 → GestaltType |
| Stage II | CSI 特征提取（粗糙度、频谱质心、功率）→ 感官描述符 |
| Stage III | AP 网格拓扑作为空间图 → SketchElement |
| Stage IV | 相干门状态作为 AOL 检测 → CoherenceGateState |
| Stage V | 累积 CSI 特征上的可微分搜索 |
| Stage VI | MinCut 人员分区 |

**关键调用点**:
- `WifiCrvPipeline::process_csi_frame()` → `add_stage_i()`, `add_stage_ii()`
- `WifiCrvPipeline::add_mesh_topology()` → `add_stage_iii()`
- `WifiCrvPipeline::add_coherence_state()` → `add_stage_iv()`
- `WifiCrvPipeline::interrogate()` → `run_stage_v()`
- `WifiCrvPipeline::partition_persons()` → `run_stage_vi()`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性风险

**风险**: 双曲几何计算中的数值溢出

**位置**: `stage_i.rs` - Möbius 加法、Poincaré 距离计算

**缓解**: 使用 `project_to_ball` 确保向量在球内，epsilon 值 (1e-6, 1e-7) 防止除零

#### 6.1.2 维度不匹配风险

**风险**: 配置维度与实际向量维度不一致

**位置**: 所有编码器的 `encode` 方法

**缓解**: `CrvError::DimensionMismatch` 错误检查，但仅在部分路径（如 `classify`）中显式检查

#### 6.1.3 空输入风险

**风险**: 空笔迹、空感官印象、空草图元素导致 panic 或未定义行为

**缓解**: 显式 `EmptyInput` 错误返回，但依赖调用方正确处理

#### 6.1.4 SNN 模拟稳定性

**风险**: Stage IV 的 SNN 模拟可能产生不稳定脉冲模式

**缓解**: 不应期机制、稳态调节、自适应阈值

### 6.2 边界条件

| 边界 | 限制 | 处理方式 |
|-----|------|---------|
| 最小维度 | 无硬性限制，但 < 16 时功能受限 | 子空间计算使用 `min()` 保护 |
| 最大维度 | 无限制，但性能随维度线性下降 | 依赖底层 crate 优化 |
| 会话数量 | 受内存限制 | HashMap 存储 |
| 每会话条目 | 无限制 | Vec 存储 |
| Stage IV SNN 隐藏层 | min(max(input*2, 16), 128) | 硬编码限制 |
| Stage IV 输出层 | min(dim, 64) | 硬编码限制 |
| Stage V 温度 | 可配置，默认 1.0 | 影响 softmax 锐度 |
| Stage VI 边阈值 | 0.2 | 硬编码，影响图连通性 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **批量编码支持**: 当前 API 仅支持单条编码，添加批量接口可减少重复分配
2. **嵌入缓存**: Stage I 的格式塔原型计算可缓存避免重复
3. **并行收敛分析**: 跨会话比较可并行化（使用 rayon）

#### 6.3.2 功能增强

1. **增量式 Stage VI**: 当前每次重新计算整个分区，支持增量更新
2. **AOL 置信度校准**: Stage IV 的 AOL 检测阈值当前固定，支持自适应校准
3. **多尺度格式塔**: Stage I 仅支持 6 种基本类型，可扩展层次化子类型

#### 6.3.3 代码质量

1. **维度检查统一**: 部分函数缺少显式维度检查，应统一验证
2. **错误上下文**: 使用 `thiserror` 的 `#[source]` 提供更多错误链上下文
3. **文档示例**: 添加更多实际使用场景的文档测试

#### 6.3.4 安全加固

1. **输入验证**: 对 `f32` 值进行 NaN/Inf 检查
2. **递归限制**: Stage V 交叉引用的嵌套循环在大量条目时可能性能问题
3. **内存限制**: 大会话的嵌入存储可能占用大量内存，考虑添加限制

#### 6.3.5 可观测性

1. **指标导出**: 添加编码时间、AOL 检测率、收敛分数等指标
2. **日志集成**: 当前无日志支持，添加 `log` crate 集成
3. **调试工具**: 提供嵌入可视化辅助函数

---

## 7. 附录

### 7.1 默认配置值

```rust
CrvConfig {
    dimensions: 384,
    curvature: 1.0,
    aol_threshold: 0.7,
    refractory_period_ms: 50.0,
    snn_dt: 1.0,
    search_temperature: 1.0,
    convergence_threshold: 0.75,
}
```

### 7.2 版本信息

- Crate 版本: 0.1.1
- Rust Edition: 2021
- License: MIT OR Apache-2.0

### 7.3 相关 ADR

- ADR-033: CRV Signal Line Sensing Integration
- ADR-067: RuVector v2.0.5 Upgrade

---

*文档结束*
