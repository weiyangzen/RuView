# Research: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/crv/mod.rs`

## Executive Summary

This file implements the **CRV (Coordinate Remote Viewing) signal-line integration** for WiFi-DensePose, mapping the 6-stage CRV protocol from `ruvector_crv` crate to WiFi CSI (Channel State Information) sensing. It serves as a domain-specific facade that bridges low-level WiFi signal processing with high-level remote viewing analytics.

---

## 1. 场景与职责

### 1.1 应用场景

该模块用于将WiFi CSI信号处理与CRV（Coordinate Remote Viewing）协议集成，实现以下场景：

| 场景 | 描述 |
|------|------|
| **人体存在感检测** | 通过CSI信号模式识别环境中是否有人体活动 |
| **多AP拓扑感知** | 利用AP（Access Point）网格拓扑构建空间感知 |
| **信号质量评估** | 通过相干性门控（Coherence Gate）评估信号可靠性 |
| **跨会话验证** | 多个独立会话对同一目标区域的观测结果进行一致性验证 |
| **人员分区** | 使用MinCut算法区分不同人员或环境区域 |

### 1.2 核心职责

1. **CSI信号模式分类（Stage I）**: 将CSI幅度/相位模式分类为6种Gestalt类型（Movement, Land, Energy, Natural, Manmade, Water）
2. **感官特征提取（Stage II）**: 从CSI数据提取类感官特征（纹理、颜色、温度、声音、亮度、维度）
3. **空间拓扑建模（Stage III）**: 将AP网格拓扑映射为CRV空间草图
4. **相干性状态管理（Stage IV）**: 将相干性门控状态映射为AOL（Analytical Overlay）检测语义
5. **可微分查询（Stage V）**: 支持对累积CSI特征的查询搜索
6. **人员分区（Stage VI）**: 使用MinCut算法进行人员或区域划分

---

## 2. 功能点目的

### 2.1 CRV六阶段映射

| CRV阶段 | WiFi-DensePose映射 | 目的 |
|---------|-------------------|------|
| I (Gestalt) | CSI幅度/相位模式分类 | 识别信号中的基本模式（运动、静止、能量脉冲等） |
| II (Sensory) | CSI特征提取 | 提取粗糙度、频谱质心、功率等感官类特征 |
| III (Dimensional) | AP网格拓扑作为空间图 | 建立物理空间与信号空间的关联 |
| IV (Emotional/AOL) | 相干性门控状态作为AOL检测 | 识别信号污染（噪声、环境变化） |
| V (Interrogation) | 对累积CSI特征的可微分搜索 | 支持对历史数据的查询分析 |
| VI (Composite) | MinCut人员分区 | 区分不同目标（人员/区域） |

### 2.2 关键功能组件

#### 2.2.1 `CsiGestaltClassifier` - Stage I分类器

**目的**: 将原始CSI幅度/相位数据分类为预定义的Gestalt类型，用于快速识别环境中的基本状态。

**分类逻辑**:
- **Movement**: 高方差 + 周期性（人员走动）
- **Land**: 低方差 + 稳定（空房间）
- **Energy**: 突然的幅度峰值（开门、电器启动）
- **Natural**: 平滑渐变（温度漂移、慢衰落）
- **Manmade**: 规则结构化模式（HVAC、机械干扰）
- **Water**: 大量空/零子载波（深度吸收）

**优先级评估顺序**（从高到低）:
1. Water（空子载波 - 最具区分性）
2. Energy（突然峰值）
3. Movement（高方差+周期）
4. Land（低方差稳定）
5. Natural（中等方差平滑）
6. Manmade（结构化 - 在其他信号强时被抑制）

#### 2.2.2 `CsiSensoryEncoder` - Stage II编码器

**目的**: 将信号处理指标映射为类感官描述，便于人类理解和后续语义分析。

**映射关系**:
| 感官模态 | CSI指标 | 描述示例 |
|---------|--------|---------|
| Texture | 幅度粗糙度（高频方差） | "rough coarse", "smooth flat" |
| Color | 频谱质心 | "blue high-freq", "red low-freq" |
| Temperature | 信号能量（总功率） | "hot high-power", "cold low-power" |
| Sound | 时间周期性 | "rhythmic periodic", "silent still" |
| Luminosity | 相位相干性（SNR代理） | "bright clear", "dark noisy" |
| Dimension | 子载波扩展 | "vast wide", "narrow compact" |

#### 2.2.3 `WifiCrvPipeline` - 主入口点

**目的**: 提供统一的CRV管道接口，封装底层`CrvSessionManager`的复杂性。

**核心方法**:
- `create_session`: 为房间创建CRV会话
- `process_csi_frame`: 处理CSI帧（Stages I & II）
- `add_mesh_topology`: 添加AP网格拓扑（Stage III）
- `add_coherence_state`: 添加相干性状态（Stage IV）
- `interrogate`: 运行Stage V查询
- `partition_persons`: 运行Stage VI人员分区
- `find_cross_room_convergence`: 跨会话一致性分析

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// AP节点定义
pub struct ApNode {
    pub id: String,              // AP唯一标识
    pub position: (f32, f32),    // 2D平面图坐标（米）
    pub coverage_radius: f32,    // 估计覆盖半径（米）
}

// AP连接定义
pub struct ApLink {
    pub from: String,            // 源AP标识
    pub to: String,              // 目标AP标识
    pub signal_strength: f32,    // 信号强度（0.0-1.0归一化）
}

// 相干性门控状态（映射到AOL语义）
pub enum CoherenceGateState {
    Accept,        // 干净信号线 - 相干性高，正常处理
    PredictOnly,   // 轻度AOL - 使用预测但标记审查
    Reject,        // 强AOL - 纯噪声，丢弃帧
    Recalibrate,   // 环境变化 - 重新校准管道
}

// CSI CRV处理结果
pub struct CsiCrvResult {
    pub gestalt: GestaltType,
    pub gestalt_confidence: f32,
    pub gestalt_embedding: Vec<f32>,    // Poincare ball嵌入
    pub sensory_embedding: Vec<f32>,    // Stage II嵌入
}

// Gestalt分类阈值配置
pub struct GestaltThresholds {
    pub variance_high: f32,          // 动态信号方差阈值（默认0.15）
    pub variance_low: f32,           // 静态信号方差阈值（默认0.03）
    pub periodicity_threshold: f32,  // 周期性阈值（默认0.5）
    pub energy_spike_ratio: f32,     // 能量峰值比（默认3.0）
    pub structure_threshold: f32,    // 结构分数阈值（默认0.6）
    pub null_fraction_threshold: f32,// 空子载波比例（默认0.3）
}

// WiFi CRV管道配置
pub struct WifiCrvConfig {
    pub dimensions: usize,                  // 嵌入维度（默认32）
    pub gestalt_thresholds: GestaltThresholds,
    pub convergence_threshold: f32,         // 跨会话匹配阈值（默认0.6）
}
```

### 3.2 关键算法实现

#### 3.2.1 方差计算（变异系数平方）

```rust
fn compute_variance(amplitudes: &[f32]) -> f32 {
    let n = amplitudes.len() as f32;
    let mean = amplitudes.iter().sum::<f32>() / n;
    let var = amplitudes.iter().map(|a| (a - mean).powi(2)).sum::<f32>() / (n - 1.0);
    var / mean.powi(2).max(1e-6)  // 变异系数平方
}
```

**技术细节**: 使用变异系数（CV²）而非原始方差，使不同幅度的信号具有可比性。

#### 3.2.2 周期性估计（去趋势自相关）

```rust
fn compute_periodicity(amplitudes: &[f32]) -> f32 {
    // 1. 最小二乘线性拟合去趋势
    // 2. 计算自相关
    // 3. 搜索lag >= 2的最大自相关峰值
    // 4. 返回峰值与r0的比值
}
```

**技术细节**: 
- 去趋势避免单调信号（斜坡、漂移）产生虚假周期性峰值
- 从lag=2开始搜索（lag=1对平滑信号总是接近1.0）
- 返回归一化到[0,1]的周期性分数

#### 3.2.3 结构分数计算

```rust
fn compute_structure(amplitudes: &[f32], phases: &[f32]) -> f32 {
    // 1. 计算幅度差分的均值和方差
    // 2. 幅度规律性 = 1 / (1 + var_diff)
    // 3. 差分显著性 = mean_diff / range（避免慢斜坡高分）
    // 4. 相位规律性 = 1 / (1 + var_phase_diff)
    // 5. 综合分数 = (amp_regularity * 0.6 + phase_regularity * 0.4) * diff_significance
}
```

**技术细节**: 结构分数惩罚纯平滑/单调信号，要求非平凡的振荡幅度。

#### 3.2.4 相位相干性计算

```rust
fn phase_coherence(&self, phases: &[f32]) -> f32 {
    let n = phases.len() as f32;
    let sum_cos: f32 = phases.iter().map(|p| p.cos()).sum();
    let sum_sin: f32 = phases.iter().map(|p| p.sin()).sum();
    ((sum_cos / n).powi(2) + (sum_sin / n).powi(2)).sqrt()
}
```

**技术细节**: 计算单位相量（unit phasor）的复数均值幅度，1.0表示完全相干，0.0表示随机相位。

### 3.3 协议与接口

#### 3.3.1 与`ruvector_crv` crate的集成

```rust
use ruvector_crv::{
    AOLDetection, ConvergenceResult, CrvConfig, CrvError, CrvSessionManager, GestaltType,
    GeometricKind, SensoryModality, SketchElement, SpatialRelationType, SpatialRelationship,
    StageIData, StageIIData, StageIIIData, StageIVData, StageVData, StageVIData,
};
```

**依赖关系**:
- `ruvector_crv`: 提供核心CRV协议实现（Poincare ball嵌入、SNN编码、MinCut分区）
- `ruvector_gnn`: Stage III的空间图神经网络
- `serde`: 配置和数据的序列化/反序列化

#### 3.3.2 与`viewpoint/coherence`模块的交互

`CoherenceGateState`枚举与`viewpoint::coherence`模块紧密相关:

```rust
// viewpoint/coherence.rs 中的相干性门控
pub struct CoherenceGate {
    pub threshold: f32,      // 开门阈值（典型0.7）
    pub hysteresis: f32,     // 滞后带（典型0.05）
    gate_open: bool,
    // ...
}
```

映射关系:
| CoherenceGate状态 | CoherenceGateState映射 | AOL语义 |
|------------------|----------------------|---------|
| coherence >= threshold | Accept | 无AOL |
| threshold - hysteresis <= coherence < threshold | PredictOnly | 轻度AOL |
| coherence < threshold - hysteresis | Reject | 强AOL |
| 环境突变检测 | Recalibrate | AOL + 环境变化 |

---

## 4. 关键代码路径与文件引用

### 4.1 模块内部结构

```
wifi-densepose-ruvector/src/crv/mod.rs
├── 域类型定义 (行30-131)
│   ├── ApNode, ApLink
│   ├── CoherenceGateState
│   ├── CsiCrvResult
│   ├── GestaltThresholds
│   └── WifiCrvConfig
├── CsiGestaltClassifier (行137-393)
│   ├── classify() - 主分类入口
│   ├── compute_variance()
│   ├── compute_periodicity()
│   ├── compute_energy_spike()
│   ├── compute_structure()
│   └── compute_null_fraction()
├── CsiSensoryEncoder (行399-562)
│   ├── extract() - 特征提取入口
│   ├── amplitude_roughness()
│   ├── spectral_centroid()
│   ├── signal_energy()
│   ├── phase_coherence()
│   └── subcarrier_spread()
├── WifiCrvPipeline (行568-856)
│   ├── new() - 构造函数
│   ├── create_session()
│   ├── process_csi_frame()
│   ├── add_mesh_topology()
│   ├── add_coherence_state()
│   ├── interrogate()
│   ├── partition_persons()
│   └── find_cross_room_convergence()
└── 测试模块 (行862-1430)
    ├── Stage I测试
    ├── Stage II测试
    ├── Stage III测试
    ├── Stage IV测试
    ├── 完整管道测试
    ├── 跨会话收敛测试
    └── 边界情况测试
```

### 4.2 外部依赖文件

| 文件路径 | 用途 |
|---------|------|
| `wifi-densepose-ruvector/src/lib.rs` | 模块导出（`#[cfg(feature = "crv")] pub mod crv`） |
| `wifi-densepose-ruvector/src/viewpoint/coherence.rs` | `CoherenceGate`实现，与`CoherenceGateState`语义对应 |
| `wifi-densepose-ruvector/src/viewpoint/mod.rs` | `viewpoint`模块聚合导出 |
| `wifi-densepose-ruvector/Cargo.toml` | 特性标志`crv`定义，依赖`ruvector_crv`、`ruvector_gnn` |
| `wifi-densepose-ruvector/benches/crv_bench.rs` | CRV性能基准测试 |
| `patches/ruvector-crv/src/lib.rs` | 底层`ruvector_crv` crate接口定义 |
| `Cargo.toml` (workspace root) | 工作空间依赖配置，`ruvector_crv = "0.1.1"` |

### 4.3 关键调用链

#### 4.3.1 CSI帧处理流程

```
process_csi_frame(session_id, amplitudes, phases)
├── CsiGestaltClassifier::classify(amplitudes, phases)
│   ├── compute_variance(amplitudes)
│   ├── compute_periodicity(amplitudes)
│   ├── compute_energy_spike(amplitudes)
│   ├── compute_structure(amplitudes, phases)
│   └── compute_null_fraction(amplitudes)
├── 构建StageIData（包含gestalt分类结果）
├── CrvSessionManager::add_stage_i(session_id, &stage_i)
│   └── 返回gestalt_embedding (Poincare ball)
├── CsiSensoryEncoder::extract(amplitudes, phases)
│   ├── amplitude_roughness()
│   ├── spectral_centroid()
│   ├── signal_energy()
│   ├── phase_coherence()
│   └── subcarrier_spread()
├── 构建StageIIData（包含感官印象）
├── CrvSessionManager::add_stage_ii(session_id, &stage_ii)
│   └── 返回sensory_embedding
└── 返回CsiCrvResult
```

#### 4.3.2 相干性状态处理流程

```
add_coherence_state(session_id, state, score)
├── 根据state映射情感影响、实体、非实体、AOL检测
│   ├── Accept -> confidence=0.8, 稳定环境
│   ├── PredictOnly -> uncertainty=0.5, mild coherence loss AOL
│   ├── Reject -> noise=0.9, strong incoherence AOL
│   └── Recalibrate -> disruption=0.7, environment shift AOL
├── 构建StageIVData
└── CrvSessionManager::add_stage_iv(session_id, &stage_iv)
    └── 返回stage_iv_embedding
```

---

## 5. 依赖与外部交互

### 5.1 外部crate依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `ruvector_crv` | 核心CRV协议实现 | 0.1.1 |
| `ruvector_gnn` | Stage III图神经网络 | 2.0.5 |
| `serde` | 序列化/反序列化 | workspace |
| `serde_json` | JSON序列化 | workspace |

### 5.2 特性标志

```toml
[features]
default = []
crv = ["dep:ruvector_crv", "dep:ruvector_gnn", "dep:serde", "dep:serde_json"]
```

**注意**: CRV功能默认禁用，需显式启用`crv`特性。

### 5.3 与`ruvector_crv`的详细接口

#### 5.3.1 使用的类型

```rust
// 来自ruvector_crv::types
GestaltType, SensoryModality, GeometricKind, SpatialRelationType,
SketchElement, SpatialRelationship, AOLDetection,

// 来自ruvector_crv
CrvConfig, CrvSessionManager, CrvError,
StageIData, StageIIData, StageIIIData, StageIVData, StageVData, StageVIData,
ConvergenceResult
```

#### 5.3.2 CrvSessionManager方法使用

| 方法 | 用途 |
|------|------|
| `new(config)` | 创建会话管理器 |
| `create_session(id, target)` | 创建新会话 |
| `add_stage_i(id, data)` | 添加Stage I数据，返回嵌入 |
| `add_stage_ii(id, data)` | 添加Stage II数据，返回嵌入 |
| `add_stage_iii(id, data)` | 添加Stage III数据，返回嵌入 |
| `add_stage_iv(id, data)` | 添加Stage IV数据，返回嵌入 |
| `run_stage_v(id, probes, k)` | 运行Stage V查询 |
| `run_stage_vi(id)` | 运行Stage VI分区 |
| `find_convergence(target, threshold)` | 跨会话收敛分析 |
| `session_entry_count(id)` | 获取会话条目数 |
| `session_count()` | 获取活跃会话数 |
| `remove_session(id)` | 移除会话 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法风险

| 风险 | 描述 | 严重程度 |
|------|------|---------|
| **周期性估计误差** | 去趋势自相关对短序列（<6点）返回0，可能漏检快速周期性信号 | 中等 |
| **结构分数偏差** | 对非常规则但缓慢变化的信号（如温度漂移）可能误判为Manmade | 低 |
| **Gestalt优先级硬编码** | Water和Energy的优先级固定，可能不适用于所有环境 | 中等 |
| **相位相干性敏感** | 对相位跳变（wrap-around）敏感，需要预处理 | 中等 |

#### 6.1.2 数值稳定性

```rust
// 潜在除零风险（已防护）
var / mean.powi(2).max(1e-6)  // 使用max(1e-6)防护
max / mean.max(1e-6)          // 使用max(1e-6)防护
```

**评估**: 当前实现已使用epsilon防护，数值稳定性良好。

#### 6.1.3 资源风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| 内存增长 | 会话数据无自动清理机制 | 需手动调用`remove_session()` |
| 嵌入维度 | 高维嵌入（384）增加内存和计算开销 | 默认使用32维，可配置 |
| 跨会话收敛 | 需要至少2个会话才能计算 | API已返回错误而非panic |

### 6.2 边界情况

#### 6.2.1 已处理的边界情况（通过测试验证）

| 边界情况 | 处理方式 |
|---------|---------|
| 空幅度数组 | 返回`(GestaltType::Land, 0.0)` |
| 单个子载波 | 方差为0 => Land分类 |
| 全零幅度 | 有效边缘情况，正常处理 |
| 空查询嵌入 | 返回`CrvError::EmptyInput` |
| 空会话查询 | 返回`CrvError::EmptyInput` |
| 单AP无连接 | 正常处理，返回有效嵌入 |
| 重复会话ID | 返回`CrvError`（由底层`CrvSessionManager`处理） |

#### 6.2.2 潜在未处理边界

| 边界情况 | 潜在问题 |
|---------|---------|
| 极大子载波数（>1000） | 未测试性能影响 |
| NaN/Inf输入 | 未明确处理，可能传播 |
| 负幅度值 | 物理上不可能，但代码未验证 |

### 6.3 改进建议

#### 6.3.1 短期改进（低投入，高回报）

1. **输入验证增强**
   ```rust
   // 建议添加
   fn validate_csi_input(amplitudes: &[f32], phases: &[f32]) -> Result<(), CrvError> {
       if amplitudes.iter().any(|&v| v.is_nan() || v.is_infinite()) {
           return Err(CrvError::InvalidInput("NaN/Inf in amplitudes".into()));
       }
       if phases.iter().any(|&v| v.is_nan() || v.is_infinite()) {
           return Err(CrvError::InvalidInput("NaN/Inf in phases".into()));
       }
       Ok(())
   }
   ```

2. **配置热重载**
   - 当前`GestaltThresholds`在构造时固定
   - 建议支持运行时阈值调整以适应不同环境

3. **度量指标导出**
   - 添加`#[derive(Metrics)]`或类似宏支持
   - 导出分类置信度分布、处理延迟等关键指标

#### 6.3.2 中期改进

1. **自适应阈值**
   ```rust
   // 建议添加自适应阈值机制
   pub struct AdaptiveThresholds {
       base: GestaltThresholds,
       history: Vec<f32>,  // 历史方差/周期性
       adaptation_rate: f32,
   }
   ```
   - 根据环境历史自动调整阈值
   - 适应不同房间、不同时间的信号特性变化

2. **批量处理优化**
   - 当前`process_csi_frame`为单帧处理
   - 建议添加`process_csi_batch`方法利用SIMD/并行化

3. **增量嵌入更新**
   - 当前每次调用都重新计算完整嵌入
   - 对于滑动窗口场景，支持增量更新可提升性能

#### 6.3.3 长期改进

1. **在线学习支持**
   - 集成反馈回路，根据人工标注调整分类边界
   - 支持环境特定的Gestalt模型微调

2. **多模态融合**
   - 当前仅支持CSI数据
   - 扩展支持RSSI、ToF（Time of Flight）等多模态输入

3. **分布式会话**
   - 当前`CrvSessionManager`为单节点
   - 对于大规模AP部署，考虑支持分布式会话聚合

### 6.4 测试覆盖分析

#### 6.4.1 当前测试覆盖（行862-1430，共569行测试代码）

| 测试类别 | 测试数量 | 覆盖度 |
|---------|---------|--------|
| Stage I Gestalt分类 | 8 | 高 |
| Stage II 感官提取 | 5 | 高 |
| Stage III 网格拓扑 | 3 | 中 |
| Stage IV 相干性 | 4 | 高 |
| 完整管道流程 | 4 | 高 |
| 跨会话收敛 | 3 | 中 |
| 会话管理 | 2 | 中 |
| 边界情况 | 4 | 高 |
| 辅助函数 | 8 | 高 |

#### 6.4.2 测试缺口

- 缺少大规模数据压力测试
- 缺少并发会话测试
- 缺少长时间运行稳定性测试
- 缺少与真实CSI数据格式的集成测试

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| **CSI** | Channel State Information，信道状态信息，WiFi物理层数据 |
| **CRV** | Coordinate Remote Viewing，坐标远程观察，一种结构化感知协议 |
| **Gestalt** | 格式塔，感知心理学中的整体模式概念 |
| **AOL** | Analytical Overlay，分析覆盖，指观察者主观判断污染感知数据 |
| **AP** | Access Point，无线接入点 |
| **Poincare ball** | 双曲几何中的Poincare球模型，用于层次化嵌入 |
| **MinCut** | 最小割，图论中分割图的最小代价切割 |
| **相干性** | Phase coherence，相位一致性度量 |

### 7.2 参考资料

- `ruvector_crv` crate文档: `patches/ruvector-crv/src/lib.rs`
- ADR-017: RuVector集成架构决策记录
- ADR-031: 多视角融合与相干性门控

---

*文档生成时间: 2026-04-05*
*研究执行器: executor=kimi; model=k2p5*
