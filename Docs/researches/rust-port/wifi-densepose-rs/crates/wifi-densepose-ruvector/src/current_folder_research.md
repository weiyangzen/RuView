# wifi-densepose-ruvector 深度研究文档

> 研究范围：`rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src`
> 研究日期：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-ruvector` 是 WiFi-DensePose Rust 移植项目中的核心算法集成层，负责将 RuVector v2.0.4 算法库与 WiFi CSI 信号处理管道深度整合。该 crate 实现了 ADR-017 规范中定义的 7 个集成点，为信号处理模块（`signal`）和多 AP 灾难检测模块（`MAT`）提供算法能力封装。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **信号处理算法集成** | 子载波分割、频谱图门控、BVP 聚合、Fresnel 几何求解 |
| **灾难检测算法集成** | TDoA 三角定位、压缩呼吸缓冲区、压缩心跳频谱图 |
| **跨视角嵌入融合** | 多视角注意力融合、相干性门控、几何多样性评估 |
| **CRV 信号线协议** | 6 阶段 CRV 协议映射到 WiFi CSI 感知（可选特性） |

### 1.3 架构上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 系统                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐ │
│  │ wifi-densepose- │◄──►│ wifi-densepose- │◄──►│   ruv-*     │ │
│  │    signal       │    │   ruvector      │    │  (算法库)    │ │
│  └─────────────────┘    └─────────────────┘    └─────────────┘ │
│  ┌─────────────────┐                                           │
│  │ wifi-densepose- │◄── 多视角融合、灾难检测                    │
│  │      mat        │                                           │
│  └─────────────────┘                                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 Signal 模块（信号处理）

| 文件 | 功能目的 | 核心算法 |
|------|----------|----------|
| `signal/subcarrier.rs` | 将子载波划分为敏感/不敏感两组，提升人体运动检测精度 | 图最小割 (MinCut) |
| `signal/spectrogram.rs` | 抑制噪声帧，放大人体运动时段的信号 | 注意力门控最小割 |
| `signal/bvp.rs` | 多子载波 BVP 加权聚合，生成鲁棒的人体速度轮廓 | 缩放点积注意力 |
| `signal/fresnel.rs` | 从多子载波观测估计 TX-人体-RX 几何距离 | 稀疏正则化最小二乘 |

### 2.2 MAT 模块（灾难检测）

| 文件 | 功能目的 | 核心算法 |
|------|----------|----------|
| `mat/triangulation.rs` | 多 AP TDoA 幸存者定位 | Neumann 级数稀疏求解器 |
| `mat/breathing.rs` | 压缩存储呼吸信号时序数据 | 分层时序张量压缩 |
| `mat/heartbeat.rs` | 压缩存储心跳频谱图数据 | 分层时序张量压缩 |

### 2.3 Viewpoint 模块（多视角融合）

| 文件 | 功能目的 | 核心算法 |
|------|----------|----------|
| `viewpoint/attention.rs` | 跨视角注意力融合，整合多视角 AETHER 嵌入 | 几何偏置注意力 |
| `viewpoint/coherence.rs` | 环境稳定性检测，控制模型更新时机 | 相位相干性门控 |
| `viewpoint/geometry.rs` | 评估阵列几何质量，预测定位精度 | GDI、Cramer-Rao 界 |
| `viewpoint/fusion.rs` | 融合管道编排，DDD 聚合根实现 | 管道编排 |

### 2.4 CRV 模块（可选）

| 文件 | 功能目的 | 核心算法 |
|------|----------|----------|
| `crv/mod.rs` | 将 CRV 6 阶段协议映射到 WiFi CSI 感知 | CRV 协议实现 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 子载波分割 (`signal/subcarrier.rs`)

```rust
// 最小割分区结果
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>)

// 重要性权重（敏感子载波 > 1.0，不敏感 = 0.5）
pub fn subcarrier_importance_weights(sensitivity: &[f32]) -> Vec<f32>
```

**算法流程：**
1. 构建流网络：节点 0..n-1 为子载波，n 为虚拟源，n+1 为虚拟汇
2. 源连接高于平均敏感度的子载波，汇连接低于平均的子载波
3. 子载波间边权重 = 1/|sensitivity[i] - sensitivity[j]|
4. 使用 `MinCutBuilder` 计算最小割
5. 根据割边确定分区，均值较高的一侧为"敏感"组

#### 3.1.2 频谱图门控 (`signal/spectrogram.rs`)

```rust
pub fn gate_spectrogram(
    spectrogram: &[f32], 
    n_freq: usize, 
    n_time: usize, 
    lambda: f32
) -> Vec<f32>
```

**算法参数：**
- `lambda`: 门控阈值（0.1=轻度，0.5=激进）
- `tau`: 时间滞后窗口 = 2
- `eps`: 数值精度 = 1e-7

#### 3.1.3 BVP 注意力聚合 (`signal/bvp.rs`)

```rust
pub fn attention_weighted_bvp(
    stft_rows: &[Vec<f32>],      // 每子载波一行
    sensitivity: &[f32],          // 每子载波敏感度
    n_velocity_bins: usize,
) -> Vec<f32>
```

**算法流程：**
1. 计算加权平均查询向量：`query[v] = Σ(row[v] * sensitivity) / Σ(sensitivity)`
2. 使用 `ScaledDotProductAttention` 计算注意力权重
3. 返回加权聚合的 BVP 向量

#### 3.1.4 Fresnel 几何求解 (`signal/fresnel.rs`)

```rust
pub fn solve_fresnel_geometry(
    observations: &[(f32, f32)],  // (波长米, 振幅变化)
    d_total: f32,                 // TX-RX 总距离
) -> Option<(f32, f32)>          // (d1, d2)
```

**数学模型：**
- 构建正则化正规方程系统：(λI + A^T A)[d1; d2] ≈ A^T b
- λ = 0.05（Tikhonov 正则化参数）
- 使用 `NeumannSolver` 求解（容差 1e-5，最大迭代 300）

#### 3.1.5 TDoA 三角定位 (`mat/triangulation.rs`)

```rust
pub fn solve_triangulation(
    tdoa_measurements: &[(usize, usize, f32)],  // (ap_i, ap_j, tdoa秒)
    ap_positions: &[(f32, f32)],
) -> Option<(f32, f32)>
```

**数学模型：**
- 线性化双曲线方程，以 AP 0 为参考点
- 构建 2×2 最小二乘系统
- λ = 0.01（正则化参数）
- 使用 `NeumannSolver` 求解（容差 1e-5，最大迭代 500）

#### 3.1.6 压缩缓冲区 (`mat/breathing.rs`, `mat/heartbeat.rs`)

```rust
// 呼吸缓冲区
pub struct CompressedBreathingBuffer {
    compressor: TemporalTensorCompressor,
    segments: Vec<Vec<u8>>,
    frame_count: u32,
    n_subcarriers: usize,
}

// 心跳频谱图
pub struct CompressedHeartbeatSpectrogram {
    bin_buffers: Vec<TemporalTensorCompressor>,  // 每频点一个压缩器
    encoded: Vec<Vec<u8>>,
    n_freq_bins: usize,
    frame_count: u32,
}
```

**分层策略：**
- Hot 层（最近 ~10 帧）：8-bit
- Warm 层：5-7 bit
- Cold 层：3-bit

**内存节省：** 56 子载波 × 60s × 100Hz = 13.4MB 原始 → 3.4-6.7MB 压缩

#### 3.1.7 跨视角注意力 (`viewpoint/attention.rs`)

```rust
pub struct CrossViewpointAttention {
    weights: ProjectionWeights,  // W_q, W_k, W_v
    bias: GeometricBias,         // 几何偏置参数
}

pub struct GeometricBias {
    w_angle: f32,    // 角度分量权重
    w_dist: f32,     // 距离分量权重
    d_ref: f32,      // 参考距离（米）
}

// 偏置计算公式
// G_bias[i,j] = w_angle * cos(theta_ij) + w_dist * exp(-d_ij / d_ref)
```

**注意力计算：**
```
A = softmax((Q * K^T + G_bias) / sqrt(d))
fused = A * V
```

#### 3.1.8 相干性门控 (`viewpoint/coherence.rs`)

```rust
pub struct CoherenceState {
    phase_diffs: Vec<f32>,  // 循环缓冲区
    write_pos: usize,
    count: usize,
    sum_cos: f64,           // 增量更新
    sum_sin: f64,
}

pub struct CoherenceGate {
    threshold: f32,      // 开门阈值（通常 0.7）
    hysteresis: f32,     // 迟滞带（通常 0.05）
    gate_open: bool,
}
```

**相干性计算：**
```
coherence = |mean(exp(j * delta_phi))|
          = sqrt((mean(cos(delta_phi)))^2 + (mean(sin(delta_phi)))^2)
```

#### 3.1.9 几何多样性指数 (`viewpoint/geometry.rs`)

```rust
pub struct GeometricDiversityIndex {
    value: f32,           // GDI 值（弧度）
    n_effective: f32,     // 有效独立视角数
    worst_pair: (NodeId, NodeId),
    n_physical: usize,
}

pub struct CramerRaoBound {
    crb_x: f32,           // x 坐标估计方差下界
    crb_y: f32,           // y 坐标估计方差下界
    rmse_lower_bound: f32,
    gdop: f32,            // 几何精度因子
}
```

**GDI 计算：**
```
GDI = (1/N) * Σ_i min_{j≠i} |theta_i - theta_j|
```

**有效视角数：**
```
N_eff = trace(R)^2 / trace(R^2)
R[i,j] = exp(-angular_dist(i,j)^2 / (2*sigma^2)), sigma = π/6
```

#### 3.1.10 融合聚合根 (`viewpoint/fusion.rs`)

```rust
pub struct MultistaticArray {
    id: ArrayId,
    viewpoints: Vec<ViewpointEmbedding>,
    attention: CrossViewpointAttention,
    coherence_state: CoherenceState,
    coherence_gate: CoherenceGate,
    config: FusionConfig,
    cycle_count: u64,
    events: Vec<ViewpointFusionEvent>,
}

pub struct ViewpointEmbedding {
    node_id: NodeId,
    embedding: Vec<f32>,      // AETHER 嵌入（通常 128-d）
    azimuth: f32,
    elevation: f32,
    baseline: f32,
    position: (f32, f32),
    snr_db: f32,
}

pub struct FusedEmbedding {
    embedding: Vec<f32>,
    gdi: f32,
    coherence: f32,
    n_viewpoints: usize,
    n_effective: f32,
}
```

**融合管道流程：**
1. 按 SNR 过滤视角（`min_snr_db` 阈值）
2. 评估相干性门控
3. 计算几何偏置矩阵
4. 执行跨视角注意力融合
5. 均值池化生成单一融合嵌入
6. 计算 GDI 和有效视角数

#### 3.1.11 CRV 管道 (`crv/mod.rs`)

```rust
pub struct WifiCrvPipeline {
    manager: CrvSessionManager,
    gestalt: CsiGestaltClassifier,
    sensory: CsiSensoryEncoder,
    config: WifiCrvConfig,
}

pub struct CsiGestaltClassifier {
    thresholds: GestaltThresholds,
}

pub struct CsiSensoryEncoder;

pub struct WifiCrvConfig {
    dimensions: usize,                    // 嵌入维度
    gestalt_thresholds: GestaltThresholds,
    convergence_threshold: f32,
}
```

**CRV 6 阶段映射：**

| CRV 阶段 | WiFi-DensePose 映射 |
|----------|---------------------|
| I (Gestalt) | CSI 幅相模式分类（Movement/Land/Energy/Natural/Manmade/Water）|
| II (Sensory) | CSI 特征提取（粗糙度、频谱质心、能量、周期性、SNR、带宽）|
| III (Dimensional) | AP 网格拓扑作为空间图 |
| IV (Emotional/AOL) | 相干性门控状态作为 AOL 检测 |
| V (Interrogation) | 在累积 CSI 特征上可微搜索 |
| VI (Composite) | MinCut 人员分区 |

**Gestalt 分类优先级：**
1. Water（零子载波比例高）
2. Energy（能量尖峰）
3. Movement（高方差 + 周期性）
4. Land（低方差 + 稳定）
5. Natural（中等方差 + 平滑）
6. Manmade（结构化模式）

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
src/
├── lib.rs                    # 模块导出、ADR-017 集成映射
├── crv/
│   └── mod.rs               # CRV 6 阶段协议实现 (~1430 行)
├── mat/
│   ├── mod.rs               # MAT 模块导出
│   ├── breathing.rs         # 压缩呼吸缓冲区 (~112 行)
│   ├── heartbeat.rs         # 压缩心跳频谱图 (~109 行)
│   └── triangulation.rs     # TDoA 三角定位 (~138 行)
├── signal/
│   ├── mod.rs               # Signal 模块导出
│   ├── bvp.rs               # BVP 注意力聚合 (~95 行)
│   ├── fresnel.rs           # Fresnel 几何求解 (~92 行)
│   ├── spectrogram.rs       # 频谱图门控 (~64 行)
│   └── subcarrier.rs        # 子载波最小割分区 (~235 行)
└── viewpoint/
    ├── mod.rs               # Viewpoint 模块导出
    ├── attention.rs         # 跨视角注意力 (~667 行)
    ├── coherence.rs         # 相干性门控 (~383 行)
    ├── fusion.rs            # 融合管道 (~696 行)
    └── geometry.rs          # 几何多样性 (~499 行)
```

### 4.2 关键代码路径

#### 路径 1：子载波敏感分区
```
subcarrier::mincut_subcarrier_partition
  ├── 构建流网络（源/汇连接）
  ├── MinCutBuilder::new().exact().with_edges(edges).build()
  ├── DynamicMinCut::cut_edges()
  ├── 分区分类（source_side vs sink_side）
  └── 按敏感度均值标记敏感/不敏感组
```

#### 路径 2：跨视角融合
```
MultistaticArray::fuse
  ├── SNR 过滤视角
  ├── CoherenceGate::evaluate(coherence)
  ├── CrossViewpointAttention::fuse
  │   ├── ProjectionWeights::project_queries/keys/values
  │   ├── GeometricBias::build_matrix
  │   ├── 注意力分数计算 (Q*K^T + G_bias) / sqrt(d)
  │   ├── Softmax 归一化
  │   └── 加权求和 A*V，均值池化
  ├── GeometricDiversityIndex::compute
  └── 生成 FusedEmbedding
```

#### 路径 3：CRV 管道处理
```
WifiCrvPipeline::process_csi_frame
  ├── CsiGestaltClassifier::classify
  │   ├── compute_variance
  │   ├── compute_periodicity（去趋势自相关）
  │   ├── compute_energy_spike
  │   ├── compute_structure
  │   └── compute_null_fraction
  ├── CrvSessionManager::add_stage_i
  ├── CsiSensoryEncoder::extract
  │   ├── amplitude_roughness
  │   ├── spectral_centroid
  │   ├── signal_energy
  │   ├── phase_coherence
  │   └── subcarrier_spread
  └── CrvSessionManager::add_stage_ii
```

### 4.3 测试覆盖

| 模块 | 测试数量 | 关键测试 |
|------|----------|----------|
| `subcarrier` | 5 | 分区覆盖所有索引、空输入处理、重要性权重 |
| `bvp` | 3 | 输出长度、空输入返回零、零 bins 返回空 |
| `spectrogram` | 2 | 输出长度、激进 lambda 处理 |
| `fresnel` | 2 | d1+d2≈d_total、少于 3 观测返回 None |
| `triangulation` | 2 | 小尺度布局、少于 3 测量返回 None |
| `breathing` | 2 | 帧计数、解码运行 |
| `heartbeat` | 2 | 帧计数、频段功率非负 |
| `attention` | 12 | 融合维度、注意力权重行和为 1、几何偏置对称性 |
| `coherence` | 13 | 相干相位高值、随机相位低值、门控迟滞 |
| `fusion` | 12 | 融合维度、门控关闭错误、SNR 过滤、事件发射 |
| `geometry` | 10 | GDI 均匀间距最优、CRB 随视角增加降低 |
| `crv` | 35+ | 全阶段流程、跨会话收敛、会话管理 |

### 4.4 基准测试

`benches/crv_bench.rs` 包含 8 个基准：
- `gestalt_classify_single`: 单帧 Stage I 分类
- `gestalt_classify_batch_100`: 100 帧批量分类
- `sensory_encode_single`: 单帧 Stage II 编码
- `pipeline_full_session`: 完整会话管道（10 帧 + Stage V/VI）
- `convergence_two_sessions`: 双会话收敛分析
- `crv_session_create`: 会话创建开销
- `crv_embedding_dimension_scaling`: 嵌入维度扩展性（32/128/384）
- `crv_stage_vi_partition`: Stage VI 分区

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖

```toml
[dependencies]
ruvector-mincut = { workspace = true }           # 子载波分区
ruvector-attn-mincut = { workspace = true }      # 频谱图门控
ruvector-temporal-tensor = { workspace = true }  # 压缩缓冲区
ruvector-solver = { workspace = true }           # Fresnel/TDoA 求解
ruvector-attention = { workspace = true }        # BVP 注意力
ruvector-crv = { workspace = true, optional = true }  # CRV 协议
ruvector-gnn = { workspace = true, optional = true }  # GNN 支持
thiserror = { workspace = true }
serde = { workspace = true, optional = true }
serde_json = { workspace = true, optional = true }

[dev-dependencies]
approx = "0.5"
criterion = { workspace = true }
```

### 5.2 特性标志

| 特性 | 说明 | 额外依赖 |
|------|------|----------|
| `default` | 基础功能 | 无 |
| `crv` | 启用 CRV 信号线协议 | ruvector-crv, ruvector-gnn, serde, serde_json |

### 5.3 外部 crate 接口

| 外部 Crate | 使用位置 | 接口函数/类型 |
|------------|----------|---------------|
| `ruvector_mincut` | `subcarrier.rs` | `MinCutBuilder`, `DynamicMinCut` |
| `ruvector_attn_mincut` | `spectrogram.rs` | `attn_mincut` |
| `ruvector_attention` | `bvp.rs` | `ScaledDotProductAttention`, `Attention` trait |
| `ruvector_solver` | `fresnel.rs`, `triangulation.rs`, `geometry.rs` | `NeumannSolver`, `CsrMatrix` |
| `ruvector_temporal_tensor` | `breathing.rs`, `heartbeat.rs` | `TemporalTensorCompressor`, `TierPolicy`, `segment::decode` |
| `ruvector_crv` | `crv/mod.rs` | `CrvSessionManager`, `CrvConfig`, `Stage*Data`, `GestaltType`, `SensoryModality` |

### 5.4 调用方与被调用方

**调用方（上游）：**
- `wifi-densepose-signal`: CSI 信号处理管道
- `wifi-densepose-mat`: 多 AP 灾难检测
- `wifi-densepose-core`: 核心融合逻辑

**被调用方（下游）：**
- `ruvector-*` 系列算法库

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|----------|
| **Neumann 求解器不收敛** | `fresnel.rs`, `triangulation.rs` | 返回 None，定位失败 | 正则化参数 λ、有限迭代次数、优雅降级 |
| **最小割构建失败** | `subcarrier.rs:80-86` | 回退到中点分割 | `MinCutBuilder` 错误处理 |
| **空分区** | `subcarrier.rs:123-128` | 回退到中点分割 | 显式空检查 |
| **相干性门控过于严格** | `coherence.rs` | 模型更新被抑制 | 可调阈值和迟滞参数 |
| **内存无界增长** | `fusion.rs:events` | 事件日志无限增长 | `max_events=1000`，超限时丢弃旧事件 |
| **浮点精度** | 多处 | 数值不稳定 | `f32::EPSILON` 检查、clamp 限制 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 空输入 (`&[]`) | 返回空结果或零向量，不 panic |
| 单元素输入 | 合理处理（如单视角融合返回输入） |
| 维度不匹配 | 返回 `DimensionMismatch` 错误 |
| 少于 3 个 TDoA 观测 | 返回 None（欠定） |
| 少于 3 个视角 | GDI/CRB 返回 None |
| 零 SNR 视角 | 被过滤，可能导致 `AllFiltered` 错误 |
| 门控关闭 | 返回 `CoherenceGateClosed` 错误 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **避免不必要的克隆**
   - `fusion.rs:356-358` 中 `vp.embedding.clone()` 可考虑使用引用或 Arc
   
2. **增量 GDI 计算**
   - 当前每次融合都重新计算 GDI，可维护增量状态

3. **并行化**
   - `heartbeat.rs` 中每频点独立压缩，可考虑并行处理

4. **内存池**
   - 频繁分配的临时向量（如注意力分数矩阵）可使用对象池

#### 6.3.2 健壮性增强

1. **更细粒度的错误类型**
   - 当前 `FusionError` 涵盖多种错误，可进一步细分

2. **配置验证**
   - `FusionConfig` 构建时验证参数范围（如 `coherence_threshold` 必须在 [0,1]）

3. **观测性**
   - 添加 metrics 导出（融合延迟、门控占空比、GDI 分布）

4. **热更新支持**
   - 支持运行时更新 `FusionConfig` 而不重建 `MultistaticArray`

#### 6.3.3 功能扩展

1. **自适应分层压缩**
   - 当前使用固定 `TierPolicy`，可根据信号特性动态调整

2. **多目标支持**
   - 当前融合假设单目标，可扩展至多目标跟踪

3. **在线学习**
   - 几何偏置权重 `w_angle`, `w_dist` 可实现在线学习

4. **CRV 完整集成**
   - 当前 CRV 为可选特性，可考虑默认启用并添加更多 WiFi 特定映射

#### 6.3.4 代码质量

1. **文档完善**
   - 部分内部函数缺少文档注释
   
2. **测试覆盖**
   - `spectrogram.rs` 仅 2 个测试，可添加更多边界测试
   - 缺少集成测试（多模块协同）

3. **基准测试扩展**
   - 添加 `signal` 和 `mat` 模块的基准测试
   - 添加端到端融合管道基准

---

## 7. 总结

`wifi-densepose-ruvector` 是 WiFi-DensePose Rust 项目中的关键算法集成层，成功将 RuVector v2.0.4 的 7 个算法能力封装为 WiFi CSI 感知专用的接口。代码结构清晰，遵循 DDD 模式（如 `MultistaticArray` 作为聚合根），测试覆盖良好，基准测试完善。

主要技术亮点：
- **图最小割**用于子载波敏感分区
- **几何偏置注意力**实现多视角融合
- **分层时序压缩**大幅降低内存占用
- **相干性门控**确保环境稳定时更新模型
- **GDI 和 CRB**提供阵列几何质量量化评估

主要关注领域：
- Neumann 求解器收敛性依赖正则化参数调优
- 融合管道中的内存分配可进一步优化
- 事件日志的内存管理需持续监控
