# CRV Benchmark 深度研究文档

**目标文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/benches/crv_bench.rs`  
**执行器**: kimi (k2p5)  
**研究范围**: 代码、依赖 crate、测试、配置  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`crv_bench.rs` 是 `wifi-densepose-ruvector` crate 的 **Criterion 基准测试文件**，用于对 CRV (Coordinate Remote Viewing) 协议集成层进行性能测量。该文件位于项目的 Rust 移植目录中，是 ADR-017 信号处理架构的一部分。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **性能基准** | 测量 CRV 6 阶段管道的吞吐量和延迟 |
| **回归检测** | 通过持续基准测试发现性能退化 |
| **容量规划** | 评估不同嵌入维度（32/64/128/384）下的性能特征 |
| **算法对比** | 对比单帧 vs 批处理、单会话 vs 跨会话的性能差异 |

### 1.3 业务场景映射

该基准测试直接对应 WiFi-DensePose 系统的核心应用场景：

- **CSI 信号分类**: Stage I 将 WiFi CSI (Channel State Information) 振幅/相位模式分类为 6 种格式塔类型
- **感官特征提取**: Stage II 从 CSI 数据提取纹理、颜色、温度等感官特征
- **空间拓扑建模**: Stage III 将 AP (Access Point) 网格拓扑编码为图结构
- **信号质量评估**: Stage IV 通过 AOL (Analytical Overlay) 检测识别噪声污染
- **交互式查询**: Stage V 支持对累积信号数据的差异化搜索
- **目标分割**: Stage VI 使用 MinCut 算法将信号分割为不同目标（人员/区域）

---

## 2. 功能点目的

### 2.1 基准测试函数清单

| 函数名 | 测试目的 | 数据规模 | 关键指标 |
|--------|----------|----------|----------|
| `gestalt_classify_single` | 单帧 Stage I 分类延迟 | 64 子载波 | 单次调用耗时 |
| `gestalt_classify_batch` | 批处理吞吐量 | 100 帧 | 批量处理耗时 |
| `sensory_encode_single` | Stage II 感官编码延迟 | 5 感官模态 | 单次调用耗时 |
| `pipeline_full_session` | 完整管道端到端 | 10 帧 + Stage V/VI | 全流程耗时 |
| `convergence_two_sessions` | 跨会话收敛分析 | 2 会话 × 10 帧 | 收敛检测耗时 |
| `crv_session_create` | 会话创建开销 | 空会话 | 初始化耗时 |
| `crv_embedding_dimension_scaling` | 维度扩展性 | 32/128/384 维 | 维度-性能曲线 |
| `crv_stage_vi_partition` | MinCut 分割性能 | 4 阶段累积数据 | 图分割耗时 |

### 2.2 各功能点详细说明

#### 2.2.1 Gestalt 分类基准 (`gestalt_classify_single` / `gestalt_classify_batch`)

**目的**: 测量 CSI 信号格式塔分类的性能。

**测试数据构造**:
```rust
fn make_stage_i(gestalt: GestaltType) -> StageIData {
    StageIData {
        stroke: make_stroke(64),  // 64 个子载波点的合成 ideogram
        spontaneous_descriptor: "angular rising".to_string(),
        classification: gestalt,
        confidence: 0.85,
    }
}
```

**技术意义**: 
- 使用 Poincaré ball 双曲嵌入（通过 `ruvector_attention::hyperbolic`）
- 格式塔原型在双曲空间中按层次结构排列
- 分类通过计算到 6 个原型的双曲距离完成

#### 2.2.2 完整管道基准 (`pipeline_full_session`)

**目的**: 模拟真实场景下的端到端性能。

**测试流程**:
1. 创建会话 (`create_session`)
2. 添加 3 帧 Stage I 数据 (`add_stage_i`)
3. 添加 3 帧 Stage II 数据 (`add_stage_ii`)
4. 添加 2 帧 Stage III 数据 (`add_stage_iii`)
5. 添加 2 帧 Stage IV 数据 (`add_stage_iv`)
6. 执行 Stage V 查询 (`run_stage_v`)
7. 执行 Stage VI 分割 (`run_stage_vi`)

**关键依赖**: 
- Stage V 使用 `ruvector_gnn::search::differentiable_search` 进行可微搜索
- Stage VI 使用 `ruvector_mincut` 进行图分割

#### 2.2.3 跨会话收敛基准 (`convergence_two_sessions`)

**目的**: 测量多视角（multi-viewer）场景下的信号一致性检测性能。

**算法细节**:
- 创建两个独立会话，针对同一坐标 (`coord`)
- 会话 A 和 B 使用相似但非相同的格式塔序列
- 通过余弦相似度计算跨会话嵌入收敛
- 收敛阈值可配置（默认 0.5）

**应用场景**: 多 AP 部署中，不同 AP 对同一区域的独立感知结果融合。

#### 2.2.4 维度扩展性基准 (`crv_embedding_dimension_scaling`)

**目的**: 表征性能随嵌入维度的增长曲线。

**测试维度**: 32, 128, 384

**性能影响因素**:
- Stage I: Poincaré ball 运算复杂度 O(dim)
- Stage II: 多头注意力机制，复杂度 O(dim²/heads)
- Stage III: GNN 消息传递，复杂度 O(nodes × dim)
- Stage IV: SNN 模拟，复杂度 O(dim × timesteps)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CRV 6 阶段数据类型

```rust
// Stage I: 格式塔分类（ideogram 轨迹）
pub struct StageIData {
    pub stroke: Vec<(f32, f32)>,           // ideogram 笔划坐标序列
    pub spontaneous_descriptor: String,    // 自发描述词
    pub classification: GestaltType,       // 格式塔类型（6 种之一）
    pub confidence: f32,                   // 分类置信度
}

// Stage II: 感官印象
pub struct StageIIData {
    pub impressions: Vec<(SensoryModality, String)>,  // (模态, 描述) 列表
    pub feature_vector: Option<Vec<f32>>,             // 预计算特征向量
}

// Stage III: 空间草图
pub struct StageIIIData {
    pub sketch_elements: Vec<SketchElement>,       // 几何图元
    pub relationships: Vec<SpatialRelationship>,   // 空间关系
}

// Stage IV: 情感/AOL
pub struct StageIVData {
    pub emotional_impact: Vec<(String, f32)>,   // (情感, 强度)
    pub tangibles: Vec<String>,                 // 有形物体
    pub intangibles: Vec<String>,               // 无形概念
    pub aol_detections: Vec<AOLDetection>,      // AOL 检测事件
}

// Stage V: 查询探针
pub struct SignalLineProbe {
    pub query: String,
    pub target_stage: u8,
    pub attention_weights: Vec<f32>,
    pub top_candidates: Vec<usize>,
}

// Stage VI: 目标分割
pub struct StageVIData {
    pub partitions: Vec<TargetPartition>,
    pub composite_description: String,
    pub partition_confidence: Vec<f32>,
}
```

#### 3.1.2 格式塔类型枚举

```rust
pub enum GestaltType {
    Manmade,   // 人造结构
    Natural,   // 自然形态
    Movement,  // 动态信号（人员移动）
    Energy,    // 能量（电磁/热）
    Water,     // 水/流体
    Land,      // 土地/静态
}
```

#### 3.1.3 感官模态枚举

```rust
pub enum SensoryModality {
    Texture,     // 纹理（粗糙度）
    Color,       // 颜色（频谱质心）
    Temperature, // 温度（信号能量）
    Sound,       // 声音（周期性）
    Smell,       // 气味（未使用）
    Taste,       // 味觉（未使用）
    Dimension,   // 尺寸（子载波扩展）
    Luminosity,  // 亮度（相位相干性）
}
```

### 3.2 核心算法实现

#### 3.2.1 Stage I: Poincaré Ball 双曲嵌入

**文件**: `patches/ruvector-crv/src/stage_i.rs`

**算法流程**:
1. **笔划特征提取**: 从 ideogram 轨迹提取几何特征
   - 质心坐标 (2 dims)
   - 边界框宽高比 (1 dim)
   - 路径长度归一化 (1 dim)
   - 角度分布直方图 (8 bins)
   - 曲率统计 (2 dims)

2. **双曲空间编码**:
   ```rust
   // 通过 Möbius 加法结合笔划特征和格式塔原型
   let combined = mobius_add(&stroke_features, prototype, curvature);
   // 投影到 Poincaré ball 内
   project_to_ball(&weighted, curvature, epsilon)
   ```

3. **分类**: 计算到 6 个格式塔原型的双曲距离，选择最近者

**复杂度**: O(dim) 每帧

#### 3.2.2 Stage II: 多头注意力编码

**文件**: `patches/ruvector-crv/src/stage_ii.rs`

**算法流程**:
1. **描述符哈希编码**: 将文本描述符映射到固定维度向量
   - 使用确定性哈希（golden ratio 相位）
   - 每个感官模态占用独立子空间

2. **模态查询构建**: 基于模态分布计数构建注意力查询

3. **多头注意力计算**:
   ```rust
   let result = self.attention.compute(&query, &keys, &values)?;
   ```

**复杂度**: O(n_impressions × dim² / heads)

#### 3.2.3 Stage III: GNN 图拓扑编码

**文件**: `patches/ruvector-crv/src/stage_iii.rs`

**算法流程**:
1. **节点特征编码**: 将 SketchElement 编码为向量
   - 几何类型 one-hot (8 dims)
   - 位置归一化 (2 dims)
   - 尺度 (1 dim)
   - 标签哈希 (剩余 dims)

2. **边权重计算**: 基于空间关系类型分配权重
   ```rust
   fn relationship_weight(relation: SpatialRelationType) -> f32 {
       match relation {
           SpatialRelationType::Inside => 0.95,
           SpatialRelationType::Contains => 0.9,
           // ...
       }
   }
   ```

3. **GNN 消息传递**: 使用 `RuvectorLayer` 进行邻居聚合

4. **图级嵌入**: 均值池化所有节点嵌入

**复杂度**: O(n_nodes × n_edges × dim)

#### 3.2.4 Stage IV: SNN 脉冲神经网络

**文件**: `patches/ruvector-crv/src/stage_vi.rs`

**算法流程**:
1. **网络结构**: 3 层 SNN (Input → Hidden → Output)
   - 输入层: 情感强度向量
   - 隐藏层: 循环连接，16-128 神经元
   - 输出层: 嵌入维度 (上限 64)

2. **AOL 检测**: 高脉冲率窗口标记为 AOL 污染
   ```rust
   fn detect_aol(&self, spike_rates: &[f64], window_ms: f64) -> Vec<AOLDetection>
   ```

3. **嵌入构建**: 拼接脉冲计数、膜电位、文本特征

**复杂度**: O(dim × timesteps), timesteps=100

#### 3.2.5 Stage V: 可微搜索

**文件**: `patches/ruvector-crv/src/stage_v.rs`

**算法流程**:
1. **候选过滤**: 按目标阶段筛选嵌入
2. **可微搜索**: 使用 softmax 温度退火
   ```rust
   let (top_candidates, attention_weights) = 
       differentiable_search(query_embedding, candidates, k, temperature);
   ```
3. **交叉引用**: 计算跨阶段嵌入的余弦相似度

**复杂度**: O(n_candidates × dim)

#### 3.2.6 Stage VI: MinCut 分割

**文件**: `patches/ruvector-crv/src/stage_vi.rs`

**算法流程**:
1. **相似度图构建**: 余弦相似度 > 阈值创建边
2. **MinCut 计算**: 使用 `ruvector_mincut::MinCutBuilder`
3. **二分分割**: 基于与种子点的相似度分配组别
4. **质心计算**: 每组嵌入的均值向量

**复杂度**: O(n² × dim) 图构建 + MinCut 求解

### 3.3 会话管理架构

**文件**: `patches/ruvector-crv/src/session.rs`

```rust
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

struct Session {
    id: SessionId,
    coordinate: TargetCoordinate,
    entries: Vec<SessionEntry>,  // DAG 结构
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 被测代码路径

| 基准函数 | 调用路径 |
|----------|----------|
| `gestalt_classify_*` | `CrvSessionManager::add_stage_i` → `StageIEncoder::encode` |
| `sensory_encode_single` | `CrvSessionManager::add_stage_ii` → `StageIIEncoder::encode` |
| `pipeline_full_session` | 全阶段管道调用 |
| `convergence_two_sessions` | `CrvSessionManager::find_convergence` |
| `crv_session_create` | `CrvSessionManager::new` + `create_session` |
| `crv_embedding_dimension_scaling` | 维度参数化编码 |
| `crv_stage_vi_partition` | `CrvSessionManager::run_stage_vi` |

### 4.2 依赖文件树

```
rust-port/wifi-densepose-rs/
├── crates/wifi-densepose-ruvector/
│   ├── benches/crv_bench.rs          # 本基准测试
│   ├── src/crv/mod.rs                 # WiFi CRV 管道封装
│   └── Cargo.toml                     # 依赖: ruvector-crv, criterion
│
└── patches/ruvector-crv/src/
    ├── lib.rs                         # 库入口，类型重导出
    ├── session.rs                     # CrvSessionManager 实现
    ├── types.rs                       # 核心数据类型定义
    ├── error.rs                       # 错误类型
    ├── stage_i.rs                     # Poincaré ball 编码
    ├── stage_ii.rs                    # 多头注意力编码
    ├── stage_iii.rs                   # GNN 图编码
    ├── stage_iv.rs                    # SNN 时序编码
    ├── stage_v.rs                     # 可微搜索
    └── stage_vi.rs                    # MinCut 分割
```

### 4.3 外部 Crate 依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `ruvector-crv` | CRV 协议核心实现 | 0.1.1 (workspace) |
| `ruvector-attention` | 双曲嵌入、多头注意力 | 0.1.31 |
| `ruvector-gnn` | 图神经网络、可微搜索 | 2.0 |
| `ruvector-mincut` | MinCut 图分割 | 2.0 |
| `criterion` | 基准测试框架 | workspace |
| `serde` | 序列化 | workspace |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

**Cargo.toml** (`wifi-densepose-ruvector/Cargo.toml`):
```toml
[features]
default = []
crv = ["dep:ruvector-crv", "dep:ruvector-gnn", "dep:serde", "dep:serde_json"]

[dependencies]
ruvector-crv = { workspace = true, optional = true }
ruvector-gnn = { workspace = true, optional = true }

[dev-dependencies]
criterion = { workspace = true }

[[bench]]
name = "crv_bench"
harness = false
```

**编译命令**:
```bash
cargo bench --features crv -p wifi-densepose-ruvector
```

### 5.2 运行时数据流

```
CSI Frame (amplitudes, phases)
    ↓
CsiGestaltClassifier::classify  [Stage I]
    ↓
CsiSensoryEncoder::extract      [Stage II]
    ↓
CrvSessionManager::add_stage_*/run_stage_*
    ↓
Embedding Vectors (dim=32/64/128/384)
```

### 5.3 与 WiFi-DensePose 集成

**文件**: `crates/wifi-densepose-ruvector/src/crv/mod.rs`

`WifiCrvPipeline` 封装了 `CrvSessionManager`，提供 WiFi 域特定接口：

```rust
pub struct WifiCrvPipeline {
    manager: CrvSessionManager,
    gestalt: CsiGestaltClassifier,
    sensory: CsiSensoryEncoder,
    config: WifiCrvConfig,
}
```

**CSI 到 CRV 的映射**:

| CSI 特征 | CRV 阶段 | 映射逻辑 |
|----------|----------|----------|
| 振幅方差 | Stage I | Movement/Land 分类 |
| 周期性 | Stage I | Movement/Natural 区分 |
| 能量尖峰 | Stage I | Energy 检测 |
| 粗糙度 | Stage II | Texture 感官 |
| 频谱质心 | Stage II | Color 感官 |
| 相位相干性 | Stage II | Luminosity 感官 |
| AP 拓扑 | Stage III | 空间草图 |
| 相干门状态 | Stage IV | AOL 检测 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险 | 影响 | 触发条件 |
|------|------|----------|
| Stage IV SNN 模拟耗时 | 高延迟 | 高频情感输入数据 |
| Stage VI MinCut O(n²) | 指数级增长 | 会话条目 > 1000 |
| 双曲运算精度损失 | 分类误差 | 高曲率 + 大维度 |
| 跨会话收敛 O(s²×e²) | 查询延迟 | 多会话 × 多条目 |

#### 6.1.2 内存风险

- **会话存储**: 所有嵌入向量常驻内存，无持久化/驱逐策略
- **GNN 缓存**: Stage III 的 `RuvectorLayer` 无状态但分配临时向量
- **SNN 网络**: Stage IV 每次编码创建新网络，100ms 模拟产生大量脉冲事件

#### 6.1.3 正确性边界

```rust
// 当前实现的限制
const MAX_SAFE_DIMENSION: usize = 384;  // 超过此值双曲投影不稳定
const MAX_SESSION_ENTRIES: usize = 1000; // MinCut 性能拐点
const MIN_CSI_SUBCARRIERS: usize = 6;    // 周期性检测下限
```

### 6.2 边界条件

#### 6.2.1 输入边界

| 参数 | 最小值 | 最大值 | 超出行为 |
|------|--------|--------|----------|
| 嵌入维度 | 8 | 1024 | 未定义/ panic |
| CSI 子载波 | 1 | 256 | 周期性检测失败 |
| 会话数 | 1 | 无限制 | 内存耗尽 |
| 每会话条目 | 0 | 无限制 | MinCut 超时 |
| 感官印象数 | 1 | 无限制 | 注意力稀释 |

#### 6.2.2 并发边界

- `CrvSessionManager` 无内部同步，非 Send/Sync
- 多线程使用需外部加锁或每个线程独立实例

### 6.3 改进建议

#### 6.3.1 性能优化

1. **Stage IV SNN 优化**:
   ```rust
   // 建议: 使用预分配网络池而非每次创建
   struct SnnPool {
       networks: Vec<SpikingNetwork>,
   }
   ```

2. **Stage VI MinCut 优化**:
   - 实现近似 MinCut 算法（如 Karger 算法）用于大图的快速分割
   - 添加条目采样机制，限制输入规模

3. **批处理优化**:
   - 当前 `gestalt_classify_batch` 仍逐帧处理
   - 建议实现真正的批量矩阵运算

#### 6.3.2 内存优化

1. **会话持久化**:
   ```rust
   // 建议: 分层存储
   struct TieredSessionStorage {
       hot: HashMap<SessionId, Session>,     // 内存
       warm: LruCache<SessionId, Session>,   // 磁盘缓存
       cold: PersistentStore,                // 数据库
   }
   ```

2. **嵌入压缩**:
   - 使用量化（float32 → float16/int8）减少 50-75% 内存
   - 对旧条目使用 PCA 降维

#### 6.3.3 可观测性增强

建议添加以下指标输出：

```rust
// 在基准测试中收集
struct CrvBenchmarkMetrics {
    stage_latencies: [Duration; 6],
    embedding_cache_hit_rate: f32,
    aol_detection_rate: f32,
    mincut_cut_value: f32,
    convergence_score_distribution: Histogram,
}
```

#### 6.3.4 测试覆盖建议

当前基准测试缺少：

1. **压力测试**: 1000+ 会话的并发创建/查询
2. **长尾延迟测试**: P99/P999 延迟测量
3. **内存分配测试**: 跟踪分配次数和碎片
4. **能耗测试**: 针对 ESP32 等边缘设备的功耗基准

#### 6.3.5 架构改进

1. **异步支持**:
   ```rust
   // 建议: 异步管道接口
   impl CrvSessionManager {
       async fn add_stage_i_async(&self, ...) -> CrvResult<Vec<f32>>;
   }
   ```

2. **流式处理**: 支持 CSI 数据流的实时处理而非批处理

3. **增量更新**: Stage VI 支持增量 MinCut 而非全量重算

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| CRV | Coordinate Remote Viewing，坐标远程观察协议 |
| CSI | Channel State Information，WiFi 信道状态信息 |
| AOL | Analytical Overlay，分析覆盖（噪声污染） |
| Gestalt | 格式塔，感知心理学中的整体模式 |
| Poincaré Ball | 双曲几何中的单位球模型 |
| SNN | Spiking Neural Network，脉冲神经网络 |
| MinCut | 图论中的最小割算法 |

### 7.2 参考文档

- `patches/ruvector-crv/README.md` - CRV crate 文档
- `crates/wifi-densepose-ruvector/src/crv/mod.rs` - WiFi 集成层文档
- `CLAUDE.md` (项目根目录) - 项目架构概述

### 7.3 相关测试

- `patches/ruvector-crv/src/session.rs` - 单元测试（行 472-629）
- `crates/wifi-densepose-ruvector/src/crv/mod.rs` - 集成测试（行 862-1430）

---

*文档结束*
