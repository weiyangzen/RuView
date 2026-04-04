# Viewpoint Module Research Document

## Executive Summary

This document provides a comprehensive analysis of the `viewpoint` module located at `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/viewpoint/`. This module implements the **RuView fusion pipeline** for multistatic WiFi sensing, following ADR-031 architecture decisions. It combines per-viewpoint AETHER embeddings into a single fused embedding using learned cross-viewpoint attention with geometric bias.

---

## 1. 场景与职责

### 1.1 业务场景

The viewpoint module addresses the core challenge of **multi-AP (Access Point) sensor fusion** in WiFi-based DensePose estimation systems. In a typical deployment:

- Multiple ESP32 nodes are positioned around a room (multistatic array)
- Each node captures CSI (Channel State Information) frames
- Per-node embeddings are generated via AETHER encoders
- These embeddings must be fused into a single representation for DensePose regression

### 1.2 核心职责

| 职责 | 描述 |
|------|------|
| **Cross-Viewpoint Attention** | 实现带几何偏置的缩放点积注意力机制，学习不同视角间的互补性 |
| **Geometric Diversity Assessment** | 计算几何多样性指数(GDI)和Cramer-Rao界，评估阵列几何质量 |
| **Coherence Gating** | 基于相位一致性判断环境稳定性，控制模型更新时机 |
| **Fusion Orchestration** | 作为DDD聚合根，协调完整的融合流水线 |

### 1.3 架构定位

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose System                     │
├─────────────────────────────────────────────────────────────┤
│  ESP32 Nodes (N viewpoints)                                  │
│       ↓                                                      │
│  AETHER Encoder (per-node embeddings, dim=128)              │
│       ↓                                                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │     VIEWPOINT MODULE (MultistaticArray)             │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │    │
│  │  │  attention  │  │   geometry  │  │  coherence  │  │    │
│  │  │  (fusion)   │  │    (GDI)    │  │   (gating)  │  │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │    │
│  └─────────────────────────────────────────────────────┘    │
│       ↓                                                      │
│  FusedEmbedding → DensePose Regression Head                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 attention.rs - 跨视角注意力机制

**目的**: 实现核心的RuView注意力机制，允许模型学习哪些视角组合对姿态估计最有信息价值。

**数学公式**:
```
Q = W_q * X,  K = W_k * X,  V = W_v * X
A = softmax((Q * K^T + G_bias) / sqrt(d))
fused = A * V
```

**关键创新**: 几何偏置矩阵 `G_bias` 编码视角对之间的角分离和基线距离，使模型学习到**空间分离大、正交的视角比聚集的视角更具互补性**。

### 2.2 geometry.rs - 几何质量评估

**目的**: 量化传感器阵列的空间布局质量，为融合质量提供理论下界。

**核心指标**:
- **GDI (Geometric Diversity Index)**: 视角间最小角分离的均值，理想值为 `2π/N`
- **n_effective**: 考虑角度相关性后的有效独立视角数
- **Cramer-Rao Bound**: 位置估计方差的理论下界

### 2.3 coherence.rs - 相干门控

**目的**: 检测无线环境的稳定性，防止在 multipath 条件快速变化时（如开门、人员进入）进行模型更新。

**核心计算**:
```
coherence = |mean(exp(j * delta_phi))|
          = sqrt((mean(cos(delta_phi)))^2 + (mean(sin(delta_phi)))^2)
```

值接近1.0表示相位一致（稳定环境），接近0.0表示随机相位（不稳定环境）。

### 2.4 fusion.rs - 融合编排

**目的**: 作为DDD聚合根，协调完整的融合流水线，管理视角生命周期，生成融合事件。

**流水线步骤**:
1. 收集各视角AETHER嵌入
2. 按SNR阈值过滤低质量视角
3. 检查相干门控状态
4. 计算几何偏置
5. 应用跨视角注意力
6. 均值池化生成单一融合嵌入

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 GeometricBias (attention.rs:97-115)

```rust
pub struct GeometricBias {
    pub w_angle: f32,    // 角度分量可学习权重
    pub w_dist: f32,     // 距离分量可学习权重
    pub d_ref: f32,      // 参考距离（通常房间对角线/2）
}
```

偏置计算公式:
```
G_bias[i,j] = w_angle * cos(theta_ij) + w_dist * exp(-d_ij / d_ref)
```

#### 3.1.2 CrossViewpointAttention (attention.rs:294-317)

```rust
pub struct CrossViewpointAttention {
    pub weights: ProjectionWeights,    // Q/K/V投影权重
    pub bias: GeometricBias,           // 几何偏置参数
}
```

核心方法:
- `attend()`: 计算所有视角的注意力输出（N个输出）
- `fuse()`: 融合为单一嵌入（均值池化）
- `attention_weights()`: 提取注意力权重矩阵（用于诊断）

#### 3.1.3 CoherenceState (coherence.rs:27-40)

```rust
pub struct CoherenceState {
    phase_diffs: Vec<f32>,    // 循环缓冲区存储相位差
    write_pos: usize,         // 写入位置
    count: usize,             // 有效条目数
    sum_cos: f64,             // cos(phase_diff)运行和
    sum_sin: f64,             // sin(phase_diff)运行和
}
```

使用**增量更新**避免重复计算，时间复杂度O(1)。

#### 3.1.4 CoherenceGate (coherence.rs:131-144)

```rust
pub struct CoherenceGate {
    pub threshold: f32,       // 门控开启阈值（典型0.7）
    pub hysteresis: f32,      // 迟滞带（典型0.05）
    gate_open: bool,          // 当前门控状态
    total_evaluations: u64,   // 总评估次数
    open_count: u64,          // 开启次数
}
```

**迟滞机制**防止门控在阈值边界附近快速抖动。

#### 3.1.5 MultistaticArray (fusion.rs:220-239)

```rust
pub struct MultistaticArray {
    id: ArrayId,                          // 部署标识符
    viewpoints: Vec<ViewpointEmbedding>,  // 活跃视角嵌入
    attention: CrossViewpointAttention,   // 注意力模块
    coherence_state: CoherenceState,      // 相干状态追踪
    coherence_gate: CoherenceGate,        // 相干门控
    config: FusionConfig,                 // 流水线配置
    cycle_count: u64,                     // TDM周期计数器
    events: Vec<ViewpointFusionEvent>,    // 事件日志（有界）
    max_events: usize,                    // 最大事件保留数
}
```

#### 3.1.6 GeometricDiversityIndex (geometry.rs:42-53)

```rust
pub struct GeometricDiversityIndex {
    pub value: f32,           // GDI值（弧度）
    pub n_effective: f32,     // 有效独立视角数
    pub worst_pair: (NodeId, NodeId),  // 最冗余视角对
    pub n_physical: usize,    // 物理视角数
}
```

GDI计算:
```
GDI = (1/N) * sum_i min_{j != i} |theta_i - theta_j|
```

### 3.2 关键流程

#### 3.2.1 注意力计算流程 (attention.rs:331-404)

```rust
pub fn attend(&self, embeddings: &[Vec<f32>], viewpoint_geom: &[ViewpointGeometry]) 
    -> Result<Vec<Vec<f32>>, AttentionError> 
{
    // 1. 验证嵌入维度
    // 2. 通过W_q/W_k/W_v投影
    let queries = self.weights.project_queries(embeddings);
    let keys = self.weights.project_keys(embeddings);
    let values = self.weights.project_values(embeddings);
    
    // 3. 构建几何偏置矩阵
    let g_bias = self.bias.build_matrix(viewpoint_geom);
    
    // 4. 计算注意力分数: (Q*K^T + G_bias) / sqrt(d)
    // 5. 数值稳定softmax（减去最大值）
    // 6. 加权求和: attended[i] = sum_j (A[i,j] * V[j])
}
```

**数值稳定性处理**:
- Softmax前减去行最大值防止exp溢出
- 使用`f32::EPSILON`避免除零

#### 3.2.2 相干更新流程 (coherence.rs:65-83)

```rust
pub fn push(&mut self, phase_diff: f32) {
    // 1. 如果缓冲区满，减去被驱逐条目的贡献
    if self.count == cap {
        let old = self.phase_diffs[self.write_pos];
        self.sum_cos -= old.cos() as f64;
        self.sum_sin -= old.sin() as f64;
    }
    
    // 2. 写入新条目并更新运行和
    self.phase_diffs[self.write_pos] = phase_diff;
    self.sum_cos += phase_diff.cos() as f64;
    self.sum_sin += phase_diff.sin() as f64;
    
    // 3. 更新写入位置（循环）
    self.write_pos = (self.write_pos + 1) % cap;
}
```

#### 3.2.3 融合流水线 (fusion.rs:348-426)

```rust
pub fn fuse(&mut self) -> Result<FusedEmbedding, FusionError> {
    self.cycle_count += 1;
    
    // 1. SNR过滤
    let extracted: Vec<...> = self.viewpoints
        .iter()
        .filter(|v| v.snr_db >= min_snr)
        .map(...)
        .collect();
    
    // 2. 相干门控检查
    let coh = self.coherence_state.coherence();
    let gate_open = self.coherence_gate.evaluate(coh);
    if !gate_open {
        return Err(FusionError::CoherenceGateClosed { ... });
    }
    
    // 3. 跨视角注意力融合
    let fused_emb = self.attention.fuse(&embeddings, &geom)?;
    
    // 4. 计算GDI
    let gdi_opt = GeometricDiversityIndex::compute(&azimuths, &ids);
    
    // 5. 生成事件并返回结果
    Ok(FusedEmbedding { ... })
}
```

#### 3.2.4 GDI计算流程 (geometry.rs:66-113)

```rust
pub fn compute(azimuths: &[f32], node_ids: &[NodeId]) -> Option<Self> {
    // 1. 计算每个视角的最小角分离
    for i in 0..n {
        for j in 0..n {
            if i == j { continue; }
            let sep = angular_distance(azimuths[i], azimuths[j]);
            // 追踪最小分离和最差视角对
        }
    }
    
    // 2. 计算有效视角数（基于高斯角度相关模型）
    let n_effective = compute_effective_viewpoints(azimuths, sigma);
    
    // 3. 返回GDI结构
}
```

有效视角数使用**迹估计法**:
```
N_eff = trace(R)^2 / trace(R^2)
```
其中 `R[i,j] = exp(-angular_dist(i,j)^2 / (2*sigma^2))`

### 3.3 协议与接口

#### 3.3.1 错误类型层次

```
AttentionError (attention.rs:30-57)
├── EmptyViewpoints
├── DimensionMismatch { expected, actual }
├── BiasDimensionMismatch { n_viewpoints, bias_rows, bias_cols }
└── WeightDimensionMismatch { expected, actual }

FusionError (fusion.rs:106-133)
├── NoViewpoints
├── AllFiltered { rejected }
├── CoherenceGateClosed { coherence, threshold }
├── AttentionError(AttentionError)  // 从AttentionError转换
└── DimensionMismatch { expected, actual, node_id }
```

#### 3.3.2 领域事件 (fusion.rs:172-209)

```rust
pub enum ViewpointFusionEvent {
    ViewpointCaptured { node_id, snr_db },
    TdmCycleCompleted { cycle_id, viewpoints_received },
    FusionCompleted { gdi, n_viewpoints },
    CoherenceGateTriggered { coherence, accepted },
    GeometryUpdated { new_gdi, n_effective },
}
```

事件日志有界（默认1000条），超过时丢弃最旧的一半。

#### 3.3.3 配置参数 (fusion.rs:66-99)

```rust
pub struct FusionConfig {
    pub embed_dim: usize,              // 嵌入维度（典型128）
    pub coherence_threshold: f32,      // 相干阈值（典型0.7）
    pub coherence_hysteresis: f32,     // 迟滞带（典型0.05）
    pub coherence_window: usize,       // 相干窗口大小（帧数）
    pub w_angle: f32,                  // 角度权重
    pub w_dist: f32,                   // 距离权重
    pub d_ref: f32,                    // 参考距离（米）
    pub min_snr_db: f32,               // 最小SNR（dB）
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/viewpoint/
├── mod.rs          # 模块入口，重新导出公共类型
├── attention.rs    # 跨视角注意力实现 (667 lines)
├── geometry.rs     # GDI和CRB计算 (499 lines)
├── coherence.rs    # 相干门控实现 (383 lines)
└── fusion.rs       # 融合编排器 (696 lines)
```

### 4.2 关键代码路径

| 路径 | 行号 | 描述 |
|------|------|------|
| `attention.rs` | 331-404 | `attend()` 核心注意力计算 |
| `attention.rs` | 419-440 | `fuse()` 融合为单一嵌入 |
| `attention.rs` | 156-174 | `build_matrix()` 几何偏置矩阵构建 |
| `coherence.rs` | 65-83 | `push()` 增量相干更新 |
| `coherence.rs` | 172-192 | `evaluate()` 门控评估（含迟滞） |
| `geometry.rs` | 66-113 | `GeometricDiversityIndex::compute()` |
| `geometry.rs` | 234-278 | `CramerRaoBound::estimate()` |
| `fusion.rs` | 348-426 | `MultistaticArray::fuse()` 完整流水线 |
| `fusion.rs` | 289-312 | `submit_viewpoint()` 视角提交 |

### 4.3 测试覆盖

每个子模块包含全面的单元测试:

| 文件 | 测试数量 | 关键测试 |
|------|----------|----------|
| `attention.rs` | 12+ | `fuse_produces_correct_dimension`, `attention_weights_sum_to_one`, `geometric_bias_matrix_is_symmetric` |
| `coherence.rs` | 10+ | `coherent_phase_returns_high_value`, `gate_hysteresis_prevents_toggling` |
| `geometry.rs` | 11+ | `gdi_uniform_spacing_is_optimal`, `crb_decreases_with_more_viewpoints` |
| `fusion.rs` | 12+ | `fuse_coherence_gate_closed_returns_error`, `snr_filter_rejects_low_quality` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
viewpoint/
├── mod.rs
│   └── 重新导出: attention, coherence, fusion, geometry
├── fusion.rs
│   ├── use crate::viewpoint::attention::{...}
│   ├── use crate::viewpoint::coherence::{...}
│   └── use crate::viewpoint::geometry::{...}
└── geometry.rs
    └── use ruvector_solver::{NeumannSolver, CsrMatrix}
```

### 5.2 外部crate依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `ruvector-solver` | CRB计算中的矩阵求解 | 2.0.4 |
| `ruvector-attention` | 注意力机制（注释中提到） | 2.0.4 |

**注意**: 虽然代码注释提到使用 `ruvector_attention::ScaledDotProductAttention`，但实际实现是**直接编写**的，因为需要在softmax前注入几何偏置矩阵——这是ruvector API未暴露的操作。

### 5.3 调用方

| 调用方 | 文件 | 用途 |
|--------|------|------|
| `wifi-densepose-signal` | `ruvsense/multistatic.rs` | 多节点帧融合（相关概念，独立实现） |
| `wifi-densepose-wasm-edge` | `coherence.rs` | 相位相干监控的no_std移植 |
| `wifi-densepose-ruvector/crv` | `mod.rs` | 相干门状态映射到AOL检测 |

### 5.4 模块边界

```
┌────────────────────────────────────────────────────────────┐
│              wifi-densepose-ruvector crate                  │
├────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   signal    │  │    mat      │  │       crv           │ │
│  │  (bvp,      │  │ (breathing, │  │ (CoherenceGateState │ │
│  │ fresnel...) │  │ heartbeat)  │  │  mapping)           │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         │                │                    │            │
│         └────────────────┴────────────────────┘            │
│                          │                                 │
│                    ┌─────┴─────┐                          │
│                    │ viewpoint │  ← 本模块                 │
│                    │  (融合核心) │                          │
│                    └─────┬─────┘                          │
│                          │                                 │
│         ┌────────────────┼────────────────┐               │
│         ↓                ↓                ↓               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │
│  │ ruvector-   │  │ ruvector-   │  │ ruvector-   │       │
│  │ solver      │  │ attention   │  │ temporal-   │       │
│  │ (CRB计算)   │  │ (参考)      │  │ tensor      │       │
│  └─────────────┘  └─────────────┘  └─────────────┘       │
└────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性

**风险**: 注意力计算中的softmax可能遇到数值溢出。

**当前缓解**:
```rust
// attention.rs:377-386
let mut max_score = f32::NEG_INFINITY;
// ... 计算分数 ...
let val = (attention_weights[i * n + j] - max_score).exp();
```

**评估**: 已实现标准数值稳定技术，风险低。

#### 6.1.2 内存使用

**风险**: 事件日志无界增长可能导致内存泄漏。

**当前缓解**:
```rust
// fusion.rs:499-506
if self.events.len() >= self.max_events {
    let half = self.max_events / 2;
    self.events.drain(..half);
}
```

**评估**: 有界日志策略合理，但`drain`操作在频繁事件生成时可能导致分配抖动。

#### 6.1.3 浮点精度

**风险**: GDI和CRB计算使用f32，对于大规模阵列可能精度不足。

**代码位置**: `geometry.rs:37-39` 使用`f64`进行累加，但结果转回`f32`。

### 6.2 边界条件

| 边界条件 | 行为 | 测试覆盖 |
|----------|------|----------|
| 空视角列表 | 返回`EmptyViewpoints`错误 | ✅ `empty_viewpoints_returns_error` |
| 单一视角 | 返回投影后的输入（恒等） | ✅ `single_viewpoint_fuse_returns_projection` |
| 维度不匹配 | 返回`DimensionMismatch`错误 | ✅ `dimension_mismatch_returns_error` |
| 相干门关闭 | 返回`CoherenceGateClosed`错误 | ✅ `fuse_coherence_gate_closed_returns_error` |
| 所有视角被SNR过滤 | 返回`AllFiltered`错误 | ✅ `snr_filter_rejects_low_quality` |
| GDI计算少于2视角 | 返回`None` | ✅ `gdi_insufficient_viewpoints_returns_none` |
| CRB计算少于3视角 | 返回`None` | ✅ `crb_too_few_viewpoints_returns_none` |

### 6.3 改进建议

#### 6.3.1 性能优化

**建议1**: 使用SIMD加速矩阵运算

```rust
// 当前: attention.rs:251-260 纯循环实现
// 建议: 使用std::simd或nalgebra进行向量化
```

**建议2**: 缓存几何偏置矩阵

```rust
// 当前: 每次attend()重新计算build_matrix()
// 建议: 当视角几何不变时缓存结果
pub struct CrossViewpointAttention {
    // ...
    cached_bias: Option<Vec<f32>>,
    cached_geom_hash: u64,
}
```

#### 6.3.2 功能扩展

**建议3**: 支持动态视角添加/移除

当前`MultistaticArray`假设静态视角集合。建议添加热插拔支持:
```rust
pub fn add_viewpoint(&mut self, vp: ViewpointEmbedding) { ... }
pub fn remove_viewpoint(&mut self, node_id: NodeId) { ... }  // 已存在
```

**建议4**: 自适应相干阈值

```rust
pub struct AdaptiveCoherenceGate {
    base_threshold: f32,
    adaptation_rate: f32,
    historical_coherence: Vec<f32>,
}
```

#### 6.3.3 可观测性

**建议5**: 添加metrics导出

```rust
// 在MultistaticArray中添加
pub fn metrics(&self) -> FusionMetrics {
    FusionMetrics {
        fusion_success_rate: self.success_count as f32 / self.cycle_count as f32,
        avg_gdi: self.historical_gdi.iter().sum() / self.historical_gdi.len(),
        gate_duty_cycle: self.coherence_gate.duty_cycle(),
    }
}
```

#### 6.3.4 代码质量

**建议6**: 使用ndarray替代原生Vec

当前使用`Vec<f32>`表示矩阵，容易出错。建议迁移到`ndarray::Array2<f32>`:
```rust
// 当前
let mut matrix = vec![0.0_f32; n * n];
matrix[i * n + j] = value;

// 建议
let mut matrix = Array2::zeros((n, n));
matrix[[i, j]] = value;
```

**建议7**: 添加属性宏派生

```rust
#[derive(Debug, Clone, Default)]
pub struct GeometricBias { ... }
```

### 6.4 架构债务

| 债务项 | 描述 | 优先级 |
|--------|------|--------|
| ruvector-attention 注释漂移 | 注释声称使用ruvector-attention，实际为直接实现 | 中 |
| 硬编码维度 | 假设2D部署（elevation字段存在但忽略） | 低 |
| 无异步支持 | 整个模块为同步API，可能阻塞异步运行时 | 中 |
| 测试重复 | 测试辅助函数（如`make_test_geom`）在多个文件中重复 | 低 |

---

## 7. 附录

### 7.1 ADR引用

- **ADR-017**: RuVector v2.0.4 integration layer
- **ADR-031**: Cross-viewpoint embedding fusion for multistatic WiFi sensing
- **ADR-029**: Multistatic Viewpoint Fusion (Section 2.4)

### 7.2 数学符号参考

| 符号 | 含义 | 单位 |
|------|------|------|
| N | 视角数量 | - |
| d | 嵌入维度 | - |
| θ_ij | 视角i,j间的角分离 | 弧度 |
| d_ij | 视角i,j间的基线距离 | 米 |
| σ | 高斯相关模型的标准差 | 弧度 (π/6) |
| GDI | 几何多样性指数 | 弧度 |
| CRB | Cramer-Rao界 | 米² |

### 7.3 性能特征

| 操作 | 时间复杂度 | 空间复杂度 |
|------|-----------|-----------|
| `attend()` | O(N² × d) | O(N² + N × d) |
| `fuse()` | O(N² × d) | O(N × d) |
| `CoherenceState::push()` | O(1) | O(window_size) |
| `GeometricDiversityIndex::compute()` | O(N²) | O(N²) |
| `CramerRaoBound::estimate()` | O(N) | O(1) |

---

*Document generated: 2026-04-05*
*Research scope: rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/viewpoint/*
*Executor: kimi | Model: k2p5*
