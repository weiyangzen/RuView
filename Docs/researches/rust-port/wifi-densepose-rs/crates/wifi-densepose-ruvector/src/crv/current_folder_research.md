# CRV (Coordinate Remote Viewing) Module Research Document

## Research Scope

**Target Directory**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/crv/`

**Primary File**: `mod.rs` (1430 lines including tests)

**Related Context**: 
- `ruvector-crv` patch crate (`rust-port/wifi-densepose-rs/patches/ruvector-crv/src/`)
- Parent crate modules: `signal/`, `mat/`, `viewpoint/`
- Benchmarks: `benches/crv_bench.rs`

---

## 1. 场景与职责

### 1.1 功能定位

CRV模块是WiFi-DensePose项目中的**信号线集成层**，将传统的6阶段CRV（Coordinate Remote Viewing）协议映射到WiFi CSI（Channel State Information）感知领域。该模块作为`ruvector-crv` crate的WiFi领域适配层，实现了从原始CSI数据到结构化感知的端到端管道。

### 1.2 核心应用场景

| 场景 | 描述 |
|------|------|
| **人体存在检测** | 通过CSI幅值/相位模式分类识别人体运动 |
| **多AP协同感知** | 将AP mesh拓扑映射为CRV Stage III空间图 |
| **信号质量门控** | 利用相干门（Coherence Gate）过滤环境干扰 |
| **跨会话验证** | 多独立会话收敛分析，提高感知可靠性 |
| **人员分割** | 使用MinCut算法区分不同人员或环境区域 |

### 1.3 架构位置

```
wifi-densepose-ruvector crate
├── signal/          # CSI信号处理 (ADR-017)
├── mat/             # 多AP灾难检测
├── viewpoint/       # 多视角融合 (ADR-031)
└── crv/             # CRV信号线集成 (本模块)
    └── mod.rs       # 主实现文件
```

---

## 2. 功能点目的

### 2.1 CRV六阶段映射

| CRV阶段 | 传统CRV含义 | WiFi-DensePose映射 | 核心数据结构 |
|---------|-------------|-------------------|-------------|
| **I (Gestalt)** | 原始感知/格式塔 | CSI幅值/相位模式分类 | `CsiGestaltClassifier` |
| **II (Sensory)** | 感官印象 | CSI特征提取（粗糙度、频谱质心等） | `CsiSensoryEncoder` |
| **III (Dimensional)** | 空间维度 | AP mesh拓扑作为空间图 | `ApNode`, `ApLink` |
| **IV (Emotional/AOL)** | 情感/分析叠加 | 相干门状态作为AOL检测 | `CoherenceGateState` |
| **V (Interrogation)** | 询问探查 | 可微搜索累积CSI特征 | `interrogate()` |
| **VI (Composite)** | 综合模型 | MinCut人员分割 | `partition_persons()` |

### 2.2 主要组件职责

#### 2.2.1 `CsiGestaltClassifier` (Stage I)
- **目的**：将原始CSI帧分类为6种格式塔类型
- **分类类型**：`Movement`, `Land`, `Energy`, `Natural`, `Manmade`, `Water`
- **输入**：CSI幅值数组、相位数组
- **输出**：`(GestaltType, confidence)`

#### 2.2.2 `CsiSensoryEncoder` (Stage II)
- **目的**：提取CSI的"感官"特征，映射到6种感官模态
- **映射关系**：
  - Texture → 幅值粗糙度（高频方差）
  - Color → 频谱质心
  - Temperature → 信号能量（总功率）
  - Sound → 时间周期性（呼吸/心跳频率）
  - Luminosity → SNR/相干水平
  - Dimension → 子载波扩展（带宽利用）

#### 2.2.3 `WifiCrvPipeline` (主入口)
- **目的**：协调6阶段处理流程，管理会话生命周期
- **核心能力**：
  - 会话创建/管理（按room_id分组）
  - CSI帧处理（Stages I-II）
  - Mesh拓扑添加（Stage III）
  - 相干状态集成（Stage IV）
  - 询问探查（Stage V）
  - 人员分割（Stage VI）
  - 跨会话收敛分析

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 领域类型

```rust
// AP节点表示
pub struct ApNode {
    pub id: String,
    pub position: (f32, f32),      // 2D平面坐标（米）
    pub coverage_radius: f32,      // 覆盖半径（米）
}

// AP链路表示
pub struct ApLink {
    pub from: String,
    pub to: String,
    pub signal_strength: f32,      // 0.0-1.0 归一化
}

// 相干门状态（AOL解释）
pub enum CoherenceGateState {
    Accept,        // 干净信号线
    PredictOnly,   // 轻度AOL
    Reject,        // 强AOL/纯噪声
    Recalibrate,   // 环境变化
}

// CSI CRV处理结果
pub struct CsiCrvResult {
    pub gestalt: GestaltType,
    pub gestalt_confidence: f32,
    pub gestalt_embedding: Vec<f32>,
    pub sensory_embedding: Vec<f32>,
}
```

#### 3.1.2 配置类型

```rust
pub struct WifiCrvConfig {
    pub dimensions: usize,                    // 嵌入维度（默认32）
    pub gestalt_thresholds: GestaltThresholds,
    pub convergence_threshold: f32,           // 跨会话匹配阈值
}

pub struct GestaltThresholds {
    pub variance_high: f32,           // 0.15 - 动态信号方差阈值
    pub variance_low: f32,            // 0.03 - 静态信号方差阈值
    pub periodicity_threshold: f32,   // 0.5  - 周期性阈值
    pub energy_spike_ratio: f32,      // 3.0  - 能量峰值比
    pub structure_threshold: f32,     // 0.6  - 结构分数阈值
    pub null_fraction_threshold: f32, // 0.3  - 空子载波比例阈值
}
```

### 3.2 关键算法流程

#### 3.2.1 格式塔分类算法 (`CsiGestaltClassifier::classify`)

**流程步骤**：

1. **计算统计特征**：
   - `variance`：幅值方差（变异系数平方）
   - `periodicity`：去趋势自相关周期性
   - `energy_spike`：最大/平均幅值比
   - `structure`：幅值/相位规律性分数
   - `null_frac`：近零幅值子载波比例

2. **优先级评分**（从高到低）：
   - Water（空子载波）→ 最高优先级
   - Energy（能量峰值）
   - Movement（高方差+周期性）
   - Land（低方差+稳定）
   - Natural（中等方差+低周期性）
   - Manmade（结构化模式）→ 最低优先级

3. **抑制机制**：强指示器会抑制弱指示器的分数

**关键代码路径**：
```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/crv/mod.rs:165-266
pub fn classify(&self, amplitudes: &[f32], phases: &[f32]) -> (GestaltType, f32) {
    let variance = Self::compute_variance(amplitudes);
    let periodicity = Self::compute_periodicity(amplitudes);
    // ... 评分逻辑
}
```

#### 3.2.2 周期性检测算法

**技术细节**：
- 使用最小二乘法去除线性趋势（避免单调信号产生虚假周期性）
- 计算滞后≥2的自相关系数（滞后1对平滑信号总是接近1.0）
- 返回最大自相关系数作为周期性分数

```rust
fn compute_periodicity(amplitudes: &[f32]) -> f32 {
    // 1. 去趋势：最小二乘线性拟合
    // 2. 计算滞后0的自相关r0
    // 3. 搜索滞后2..n/2的最大自相关
    // 4. 返回max_r / r0
}
```

#### 3.2.3 结构分数计算

**组成要素**：
- 幅值规律性（60%权重）：差分方差的倒数
- 相位规律性（40%权重）：相位差分的一致性
- 差分显著性惩罚：防止缓慢斜坡获得高结构分

### 3.3 协议与命令

#### 3.3.1 CRV会话协议

```rust
// 1. 创建会话
pub fn create_session(&mut self, session_id: &str, room_id: &str) -> Result<(), CrvError>;

// 2. 处理CSI帧（Stages I + II）
pub fn process_csi_frame(
    &mut self,
    session_id: &str,
    amplitudes: &[f32],
    phases: &[f32],
) -> Result<CsiCrvResult, CrvError>;

// 3. 添加AP拓扑（Stage III）
pub fn add_mesh_topology(
    &mut self,
    session_id: &str,
    nodes: &[ApNode],
    links: &[ApLink],
) -> Result<Vec<f32>, CrvError>;

// 4. 添加相干状态（Stage IV）
pub fn add_coherence_state(
    &mut self,
    session_id: &str,
    state: CoherenceGateState,
    score: f32,
) -> Result<Vec<f32>, CrvError>;

// 5. 询问探查（Stage V）
pub fn interrogate(
    &mut self,
    session_id: &str,
    query_embedding: &[f32],
) -> Result<StageVData, CrvError>;

// 6. 人员分割（Stage VI）
pub fn partition_persons(&mut self, session_id: &str) -> Result<StageVIData, CrvError>;

// 7. 跨会话收敛
pub fn find_cross_room_convergence(
    &self,
    room_id: &str,
    min_similarity: f32,
) -> Result<ConvergenceResult, CrvError>;
```

#### 3.3.2 与ruvector-crv的交互

```rust
// 内部使用CrvSessionManager
use ruvector_crv::{
    CrvConfig, CrvSessionManager, CrvError,
    StageIData, StageIIData, StageIIIData, StageIVData, StageVData, StageVIData,
    GestaltType, SensoryModality, AOLDetection,
};

// 转换示例：CSI帧 → Stage I数据
let stage_i = StageIData {
    stroke: amplitudes.iter().enumerate().map(|(i, &a)| {
        (i as f32 / amplitudes.len() as f32, a)
    }).collect(),
    spontaneous_descriptor: format!("{:?}", gestalt_type).to_lowercase(),
    classification: gestalt_type,
    confidence,
};
let gestalt_embedding = self.manager.add_stage_i(session_id, &stage_i)?;
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/
├── src/
│   ├── lib.rs                    # 模块入口，条件编译crv特性
│   ├── crv/
│   │   └── mod.rs               # CRV完整实现（1430行）
│   ├── signal/                   # 信号处理模块
│   │   ├── mod.rs
│   │   ├── subcarrier.rs        # MinCut子载波分区
│   │   ├── spectrogram.rs
│   │   ├── bvp.rs
│   │   └── fresnel.rs
│   ├── mat/                      # 多AP灾难检测
│   │   ├── mod.rs
│   │   ├── breathing.rs         # 压缩呼吸缓冲区
│   │   ├── heartbeat.rs
│   │   └── triangulation.rs
│   └── viewpoint/                # 多视角融合
│       ├── mod.rs
│       ├── coherence.rs         # 相干门实现
│       ├── fusion.rs            # MultistaticArray
│       ├── attention.rs
│       └── geometry.rs
├── benches/
│   └── crv_bench.rs             # CRV基准测试
└── Cargo.toml                   # crv特性开关
```

### 4.2 关键代码行引用

| 功能 | 文件 | 行号范围 |
|------|------|---------|
| `CsiGestaltClassifier` 定义 | `crv/mod.rs` | 147-393 |
| `classify()` 主方法 | `crv/mod.rs` | 165-266 |
| `compute_periodicity()` | `crv/mod.rs` | 284-328 |
| `compute_structure()` | `crv/mod.rs` | 343-385 |
| `CsiSensoryEncoder` 定义 | `crv/mod.rs` | 399-562 |
| `extract()` 主方法 | `crv/mod.rs` | 422-496 |
| `WifiCrvPipeline` 定义 | `crv/mod.rs` | 568-856 |
| `process_csi_frame()` | `crv/mod.rs` | 621-668 |
| `add_mesh_topology()` | `crv/mod.rs` | 677-713 |
| `add_coherence_state()` | `crv/mod.rs` | 724-780 |
| `interrogate()` | `crv/mod.rs` | 786-810 |
| `partition_persons()` | `crv/mod.rs` | 817-822 |
| 单元测试 | `crv/mod.rs` | 862-1430 |

### 4.3 依赖的外部crate

```toml
# Cargo.toml
[features]
default = []
crv = ["dep:ruvector-crv", "dep:ruvector-gnn", "dep:serde", "dep:serde_json"]

[dependencies]
ruvector-crv = { workspace = true, optional = true }
ruvector-gnn = { workspace = true, optional = true }
ruvector-mincut = { workspace = true }
ruvector-attention = { workspace = true }
ruvector-temporal-tensor = { workspace = true }
ruvector-solver = { workspace = true }
serde = { workspace = true, optional = true }
```

---

## 5. 依赖与外部交互

### 5.1 上游依赖（被调用方）

#### 5.1.1 ruvector-crv crate

**位置**：`rust-port/wifi-densepose-rs/patches/ruvector-crv/src/`

**核心组件**：
| 模块 | 用途 |
|------|------|
| `CrvSessionManager` | 会话生命周期管理 |
| `StageIEncoder` | Poincaré ball嵌入（格式塔→双曲空间）|
| `StageIIEncoder` | 多头注意力向量编码 |
| `StageIIIEncoder` | GNN图拓扑编码 |
| `StageIVEncoder` | SNN时间编码（AOL检测）|
| `StageVEngine` | 可微搜索探查 |
| `StageVIModeler` | MinCut分区建模 |

**关键类型定义**：`types.rs`
- `GestaltType`：6种格式塔枚举
- `SensoryModality`：8种感官模态
- `StageIData` ~ `StageVIData`：6阶段数据结构
- `CrvConfig`：全局配置

#### 5.1.2 ruvector-gnn crate

**用途**：`cosine_similarity`计算（跨会话收敛分析）

### 5.2 下游调用方

#### 5.2.1 viewpoint模块交互

`viewpoint/coherence.rs` 提供相干门状态，映射到CRV Stage IV：

```rust
// viewpoint/coherence.rs
pub struct CoherenceState { ... }
pub struct CoherenceGate { ... }
pub fn compute_coherence(phase_diffs: &[f32]) -> f32;
```

映射关系：
| `CoherenceState` | `CoherenceGateState` | AOL语义 |
|-----------------|---------------------|---------|
| 高相干 | `Accept` | 干净信号 |
| 中等相干 | `PredictOnly` | 轻度AOL |
| 低相干 | `Reject` | 强AOL |
| 环境变化 | `Recalibrate` | 需要重新校准 |

#### 5.2.2 潜在调用方

- `wifi-densepose-core`：可能集成CRV管道
- `wifi-densepose-api`：可能暴露CRV端点
- `wifi-densepose-cli`：可能提供CRV调试命令

### 5.3 同级模块交互

```rust
// lib.rs 模块结构
#[cfg(feature = "crv")]
pub mod crv;
pub mod mat;
pub mod signal;
pub mod viewpoint;
```

**设计原则**：
- `crv` 模块通过`viewpoint::CoherenceState`与viewpoint模块交互
- `crv` 独立于`signal`和`mat`模块（无直接依赖）
- 所有模块共享`ruvector-*`基础crate

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法风险

| 风险 | 描述 | 严重程度 |
|------|------|---------|
| **格式塔分类歧义** | Movement与Manmade在特定信号模式下可能混淆 | 中 |
| **周期性检测失效** | 对于非正弦周期信号（如方波）检测可能不准确 | 低 |
| **结构分数漂移** | 缓慢单调信号可能被误判为结构化 | 中 |
| **AOL检测滞后** | 相干门状态变化到CRV响应存在延迟 | 低 |

#### 6.1.2 实现风险

| 风险 | 描述 | 位置 |
|------|------|------|
| **除零保护** | 使用`max(1e-6)`避免除零，但极端输入仍可能异常 | 多处计算 |
| **空输入处理** | 空幅值数组返回`(Land, 0.0)`，可能掩盖上游问题 | `classify()` |
| **嵌入维度硬编码** | 默认32维，与ruvector-crv默认384维不一致 | `WifiCrvConfig` |

### 6.2 边界条件

#### 6.2.1 输入边界

```rust
// 测试覆盖的边界条件（来自单元测试）
- 空幅值数组: &[] → (Land, 0.0)
- 单个子载波: &[1.0] → 方差为0 → Land
- 全零帧: &[0.0; 32] → 有效处理
- 大帧: 256子载波 → 正常处理
- 256+子载波: 未明确测试
```

#### 6.2.2 性能边界

**基准测试数据**（`benches/crv_bench.rs`）：
- 单帧格式塔分类：~μs级（待实际运行确认）
- 批量100帧处理：~ms级
- 嵌入维度扩展：32→128→384维，成本线性增长
- Stage VI分区：与累积条目数成正比

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增强空输入处理**
   ```rust
   // 当前
   if amplitudes.is_empty() { return (GestaltType::Land, 0.0); }
   
   // 建议：返回Result，让调用方决定
   if amplitudes.is_empty() { return Err(CrvError::EmptyInput(...)); }
   ```

2. **统一嵌入维度配置**
   - 当前`WifiCrvConfig::default()`使用32维
   - `ruvector-crv`默认使用384维
   - 建议：文档化差异原因，或提供维度自动协商

3. **添加更多格式塔分类测试用例**
   - 边界混合信号（Movement+Energy同时存在）
   - 噪声环境下的分类稳定性

#### 6.3.2 中期改进

1. **增量式周期性检测**
   - 当前：`compute_periodicity`每次重新计算整个窗口
   - 改进：使用滑动窗口FFT或Goertzel算法

2. **自适应阈值**
   - 当前：阈值在`GestaltThresholds`中硬编码
   - 改进：基于历史数据统计动态调整

3. **AOL检测增强**
   - 当前：仅基于相干门状态
   - 改进：集成SNN（Spiking Neural Network）时序分析

#### 6.3.3 长期改进

1. **GPU加速嵌入计算**
   - Stage I的Poincaré ball嵌入
   - Stage V的可微搜索

2. **分布式会话管理**
   - 当前：`CrvSessionManager`为单进程内存存储
   - 改进：支持Redis等分布式存储，实现跨节点收敛分析

3. **在线学习**
   - 根据用户反馈调整格式塔分类阈值
   - 个性化感官模态映射

### 6.4 测试覆盖分析

**当前测试**（`crv/mod.rs` 862-1430行）：
- ✅ Stage I：6种格式塔类型全覆盖
- ✅ Stage II：6种感官模态全覆盖
- ✅ Stage III：AP拓扑（2+节点，空节点边界）
- ✅ Stage IV：4种相干状态
- ✅ 完整管道流程
- ✅ 跨会话收敛
- ✅ 边界条件（空输入、单元素、大帧）

**测试缺口**：
- ❌ 并发会话压力测试
- ❌ 长时间运行内存泄漏测试
- ❌ 极端噪声输入鲁棒性
- ❌ 与真实CSI数据的对齐验证

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| **CRV** | Coordinate Remote Viewing，坐标遥视协议 |
| **CSI** | Channel State Information，信道状态信息 |
| **AOL** | Analytical Overlay，分析叠加（CRV术语，指主观分析污染）|
| **Gestalt** | 格式塔，原始感知模式 |
| **Poincaré ball** | 双曲几何嵌入空间 |
| **MinCut** | 图最小割算法 |
| **SNN** | Spiking Neural Network，脉冲神经网络 |

### 7.2 参考资料

- `ruvector-crv`文档：`rust-port/wifi-densepose-rs/patches/ruvector-crv/src/lib.rs`
- ADR-017：RuVector集成规范
- ADR-031：多视角融合规范
