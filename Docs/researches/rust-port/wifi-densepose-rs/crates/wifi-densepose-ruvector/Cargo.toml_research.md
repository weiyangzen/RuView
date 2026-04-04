# wifi-densepose-ruvector Cargo.toml 研究文档

**研究目标**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/Cargo.toml`  
**执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-ruvector` 是 WiFi-DensePose Rust 移植项目的核心算法集成 crate，作为 **RuVector v2.0.4 算法库与 WiFi-DensePose 信号处理管道之间的桥梁**。该 crate 实现了 ADR-017 架构决策记录中定义的全部 7 个 ruvector 集成点。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **信号处理增强** | 通过 ruvector 算法增强 CSI 信号处理能力，包括子载波分区、频谱图门控、BVP 聚合、Fresnel 几何估计 |
| **灾难检测支持** | 为 MAT (Multi-AP Triage) 模块提供幸存者定位、呼吸/心跳压缩存储 |
| **跨视角融合** | 实现多静态 WiFi 感知中的跨视角注意力融合 (ADR-031) |
| **CRV 信号线集成** | 可选功能：坐标远程观看协议与 WiFi CSI 感知的映射 (6 阶段协议) |

### 1.3 架构位置

```
wifi-densepose-rs Workspace
├── crates/
│   ├── wifi-densepose-core        # 核心类型与错误定义
│   ├── wifi-densepose-signal      # 基础信号处理 (调用方)
│   ├── wifi-densepose-mat         # 灾难检测 (调用方)
│   ├── wifi-densepose-ruvector  ← # 本 crate (RuVector 集成层)
│   └── ...
```

**调用关系**:
- `wifi-densepose-signal` → `wifi-densepose-ruvector::signal` (增强信号处理)
- `wifi-densepose-mat` → `wifi-densepose-ruvector::mat` (TDoA 定位、生命体征压缩)
- 其他 crate 通过 workspace 依赖间接使用

---

## 2. 功能点目的

### 2.1 Cargo.toml 配置解析

```toml
[package]
name = "wifi-densepose-ruvector"
version.workspace = true      # 继承 workspace.version = "0.3.0"
edition.workspace = true      # 继承 workspace.edition = "2021"
authors.workspace = true
license.workspace = true
description = "RuVector v2.0.4 integration layer — ADR-017 signal processing and MAT ruvector integrations"
repository.workspace = true
keywords = ["wifi", "csi", "ruvector", "signal-processing", "disaster-detection"]
categories = ["science", "computer-vision"]
readme = "README.md"
```

**关键设计决策**:
- 使用 `workspace = true` 继承统一配置，确保多 crate 版本一致性
- 关键词明确标识：WiFi、CSI、信号处理、灾难检测

### 2.2 Feature Flags 设计

```toml
[features]
default = []
crv = ["dep:ruvector-crv", "dep:ruvector-gnn", "dep:serde", "dep:serde_json"]
```

| Feature | 目的 | 依赖 |
|---------|------|------|
| `default` | 最小功能集，仅核心信号处理 | 7 个 ruvector 核心 crate |
| `crv` | 启用 CRV (Coordinate Remote Viewing) 信号线协议 | +ruvector-crv, +ruvector-gnn, +serde, +serde_json |

**设计意图**: CRV 功能涉及序列化和图神经网络，依赖较重，因此作为可选功能提供，避免基础使用场景下的编译开销。

### 2.3 核心依赖映射 (ADR-017 集成点)

| 依赖 crate | 集成点文件 | 功能目的 |
|------------|------------|----------|
| `ruvector-mincut` | `signal/subcarrier.rs` | 图最小割子载波分区 |
| `ruvector-attn-mincut` | `signal/spectrogram.rs` | 注意力门控频谱图去噪 |
| `ruvector-attention` | `signal/bvp.rs` | 注意力加权 BVP 聚合 |
| `ruvector-solver` | `signal/fresnel.rs`, `mat/triangulation.rs`, `viewpoint/geometry.rs` | Fresnel 几何估计、TDoA 定位、CRB 计算 |
| `ruvector-temporal-tensor` | `mat/breathing.rs`, `mat/heartbeat.rs` | 分层压缩呼吸/心跳数据 |
| `ruvector-crv` (optional) | `crv/mod.rs` | 6 阶段 CRV 协议实现 |
| `ruvector-gnn` (optional) | `crv/mod.rs` | 图神经网络支持 |

---

## 3. 具体技术实现

### 3.1 信号处理模块 (`src/signal/`)

#### 3.1.1 子载波分区 (`subcarrier.rs`)

**算法**: 图最小割 (Graph Min-Cut)

```rust
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>)
```

**关键流程**:
1. 构建流网络图：节点 0..n-1 为子载波，节点 n 为虚拟源，节点 n+1 为虚拟汇
2. 源连接高于平均灵敏度的子载波，汇连接低于平均的子载波
3. 子载波间边权重 = 1/|灵敏度差| (相似度越高权重越大)
4. 调用 `MinCutBuilder::exact().with_edges(edges).build()` 计算最小割
5. 根据割边将子载波分为敏感/不敏感两组

**数据结构**:
```rust
// 边: (source, target, capacity)
Vec<(u64, u64, f64)>  // 流网络边列表
DynamicMinCut          // ruvector-mincut 求解器实例
```

**回退机制**: 当构建器失败或割边为空时，使用简单中点分割。

#### 3.1.2 频谱图门控 (`spectrogram.rs`)

**算法**: 注意力-最小割门控 (Attention-MinCut Gating)

```rust
pub fn gate_spectrogram(
    spectrogram: &[f32], 
    n_freq: usize, 
    n_time: usize, 
    lambda: f32
) -> Vec<f32>
```

**关键参数**:
- `lambda`: 门控阈值 (0.1=温和, 0.5=激进)
- `tau`: 时间滞后窗口 = 2
- `eps`: 数值 epsilon = 1e-7

**实现**: 直接调用 `ruvector_attn_mincut::attn_mincut(q, k, v, ...)`，其中 q=k=v=spectrogram。

#### 3.1.3 BVP 聚合 (`bvp.rs`)

**算法**: 缩放点积注意力 (Scaled Dot-Product Attention)

```rust
pub fn attention_weighted_bvp(
    stft_rows: &[Vec<f32>],
    sensitivity: &[f32],
    n_velocity_bins: usize,
) -> Vec<f32>
```

**关键流程**:
1. 计算加权平均查询向量: `query[v] = Σ(row[v] * sensitivity) / Σ(sensitivity)`
2. 使用 `ScaledDotProductAttention::new(n_velocity_bins)` 创建注意力实例
3. 以 query 为查询，所有 STFT 行作为 keys 和 values
4. 返回注意力加权聚合结果

#### 3.1.4 Fresnel 几何估计 (`fresnel.rs`)

**算法**: 稀疏正则化最小二乘 (Neumann 级数求解器)

```rust
pub fn solve_fresnel_geometry(
    observations: &[(f32, f32)],  // (波长米, 振幅变化)
    d_total: f32                 // 已知 TX-RX 距离
) -> Option<(f32, f32)>         // (d1, d2)
```

**数学模型**:
- 构建正则化 2×2 正规方程系统: `(λI + A^T A) [d1; d2] ≈ A^T b`
- λ = 0.05 (正则化参数)
- 使用 `NeumannSolver::new(1e-5, 300)` 求解

### 3.2 MAT 模块 (`src/mat/`)

#### 3.2.1 TDoA 定位 (`triangulation.rs`)

**算法**: 线性化 TDoA 双曲线方程 + Neumann 求解器

```rust
pub fn solve_triangulation(
    tdoa_measurements: &[(usize, usize, f32)],  // (ap_i, ap_j, tdoa秒)
    ap_positions: &[(f32, f32)],
) -> Option<(f32, f32)>
```

**关键约束**: 至少需要 3 个 TDoA 测量值。

**数学模型**:
- 以 AP 索引 0 为参考点线性化
- Tikhonov 正则化: λ = 0.01
- 光速常量: C = 3e8 m/s

#### 3.2.2 呼吸压缩缓冲区 (`breathing.rs`)

**数据结构**:
```rust
pub struct CompressedBreathingBuffer {
    compressor: TemporalTensorCompressor,  // ruvector-temporal-tensor
    segments: Vec<Vec<u8>>,               // 压缩段存储
    frame_count: u32,
    pub n_subcarriers: usize,             // 通常 56
}
```

**分层策略**:
- Hot tier (最近 ~10 帧): 8-bit
- Warm tier: 5-7 bit
- Cold tier: 3-bit

**内存优化**: 56 子载波 × 60 秒 × 100 Hz = 13.4 MB (原始) → 3.4-6.7 MB (压缩)

#### 3.2.3 心跳频谱图 (`heartbeat.rs`)

**数据结构**:
```rust
pub struct CompressedHeartbeatSpectrogram {
    bin_buffers: Vec<TemporalTensorCompressor>,  // 每频率 bin 一个压缩器
    encoded: Vec<Vec<u8>>,
    pub n_freq_bins: usize,  // 例如 128
    frame_count: u32,
}
```

**特点**: 每个频率 bin 独立分层，避免跨 bin 量化耦合。

### 3.3 跨视角融合模块 (`src/viewpoint/`)

#### 3.3.1 注意力机制 (`attention.rs`)

**算法**: 带几何偏置的跨视角缩放点积注意力

```
Q = W_q * X,  K = W_k * X,  V = W_v * X
A = softmax((Q * K^T + G_bias) / sqrt(d))
fused = A * V
```

**几何偏置公式**:
```
G_bias[i,j] = w_angle * cos(theta_ij) + w_dist * exp(-d_ij / d_ref)
```

**关键类型**:
```rust
pub struct GeometricBias {
    pub w_angle: f32,  // 角度分量可学习权重
    pub w_dist: f32,   // 距离分量可学习权重
    pub d_ref: f32,    // 参考距离 (通常房间对角线/2)
}

pub struct CrossViewpointAttention {
    pub weights: ProjectionWeights,  // Q, K, V 投影权重
    pub bias: GeometricBias,
}
```

#### 3.3.2 相干门控 (`coherence.rs`)

**算法**: 相位一致性检测

```rust
// 复数单位相量的均值幅度
coherence = |mean(exp(j * delta_phi))|
          = sqrt((mean(cos(delta_phi)))^2 + (mean(sin(delta_phi)))^2)
```

**关键类型**:
```rust
pub struct CoherenceGate {
    pub threshold: f32,     // 开门阈值 (通常 0.7)
    pub hysteresis: f32,    // 滞后带 (通常 0.05)
    gate_open: bool,
    // 统计计数器...
}

pub struct CoherenceState {
    phase_diffs: Vec<f32>,  // 循环缓冲区
    write_pos: usize,
    count: usize,
    sum_cos: f64,           // 运行余弦和
    sum_sin: f64,           // 运行正弦和
}
```

#### 3.3.3 融合 orchestrator (`fusion.rs`)

**DDD 聚合根**: `MultistaticArray`

**融合流程**:
1. 按 SNR 过滤视角 (min_snr_db 阈值)
2. 检查相干门
3. 计算几何偏置
4. 应用跨视角注意力
5. 均值池化得到单一融合嵌入

```rust
pub struct FusedEmbedding {
    pub embedding: Vec<f32>,
    pub gdi: f32,              // 几何多样性指数
    pub coherence: f32,
    pub n_viewpoints: usize,
    pub n_effective: f32,      // 有效独立视角数
}
```

#### 3.3.4 几何评估 (`geometry.rs`)

**几何多样性指数 (GDI)**:
```
GDI = (1/N) * sum_i min_{j != i} |theta_i - theta_j|
```

**有效视角数**:
```
N_eff = trace(R)^2 / trace(R^2)
R[i,j] = exp(-angular_dist(i,j)^2 / (2*sigma^2))
```

**Cramer-Rao 界**: 使用 Fisher 信息矩阵解析求逆或 Neumann 求解器计算定位误差下界。

### 3.4 CRV 模块 (`src/crv/mod.rs`, optional)

**6 阶段 CRV 协议映射**:

| CRV 阶段 | WiFi-DensePose 映射 |
|----------|---------------------|
| I (Gestalt) | CSI 振幅/相位模式分类 (6 类: Movement, Land, Energy, Natural, Manmade, Water) |
| II (Sensory) | CSI 特征提取 (粗糙度、频谱质心、功率、周期性等) |
| III (Dimensional) | AP 网格拓扑作为空间图 |
| IV (Emotional/AOL) | 相干门状态作为 AOL 检测 |
| V (Interrogation) | 可微搜索累积 CSI 特征 |
| VI (Composite) | MinCut 人员分区 |

**核心类型**:
```rust
pub struct WifiCrvPipeline {
    manager: CrvSessionManager,      // ruvector-crv
    gestalt: CsiGestaltClassifier,   // 阶段 I
    sensory: CsiSensoryEncoder,      // 阶段 II
    config: WifiCrvConfig,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
crates/wifi-densepose-ruvector/
├── Cargo.toml                    # 研究目标文件
├── README.md                     # 使用文档
├── benches/
│   └── crv_bench.rs             # Criterion 基准测试 (CRV 管道)
└── src/
    ├── lib.rs                    # 模块导出、ADR-017 集成映射文档
    ├── signal/
    │   ├── mod.rs               # 信号模块导出
    │   ├── subcarrier.rs        # ruvector-mincut 集成
    │   ├── spectrogram.rs       # ruvector-attn-mincut 集成
    │   ├── bvp.rs              # ruvector-attention 集成
    │   └── fresnel.rs          # ruvector-solver 集成
    ├── mat/
    │   ├── mod.rs              # MAT 模块导出
    │   ├── triangulation.rs    # ruvector-solver TDoA
    │   ├── breathing.rs        # ruvector-temporal-tensor
    │   └── heartbeat.rs        # ruvector-temporal-tensor
    ├── viewpoint/
    │   ├── mod.rs              # 跨视角融合导出
    │   ├── attention.rs        # 注意力机制实现
    │   ├── coherence.rs        # 相干门控实现
    │   ├── fusion.rs           # MultistaticArray 聚合根
    │   └── geometry.rs         # GDI、CRB 计算
    └── crv/
        └── mod.rs              # CRV 6 阶段管道 (可选功能)
```

### 4.2 关键代码路径

| 功能 | 入口点 | 核心实现 | 依赖 crate |
|------|--------|----------|------------|
| 子载波分区 | `signal::mincut_subcarrier_partition` | `subcarrier.rs:36-143` | ruvector-mincut |
| 频谱图门控 | `signal::gate_spectrogram` | `spectrogram.rs:24-36` | ruvector-attn-mincut |
| BVP 聚合 | `signal::attention_weighted_bvp` | `bvp.rs:29-58` | ruvector-attention |
| Fresnel 几何 | `signal::solve_fresnel_geometry` | `fresnel.rs:23-55` | ruvector-solver |
| TDoA 定位 | `mat::solve_triangulation` | `triangulation.rs:28-76` | ruvector-solver |
| 呼吸压缩 | `mat::CompressedBreathingBuffer` | `breathing.rs:19-80` | ruvector-temporal-tensor |
| 心跳压缩 | `mat::CompressedHeartbeatSpectrogram` | `heartbeat.rs:15-76` | ruvector-temporal-tensor |
| 跨视角融合 | `viewpoint::MultistaticArray::fuse` | `fusion.rs:348-426` | (内部实现) |
| CRV 管道 | `crv::WifiCrvPipeline` | `crv/mod.rs:572-856` | ruvector-crv |

### 4.3 测试覆盖

**单元测试分布**:
- `subcarrier.rs`: 5 个测试 (分区覆盖、空输入、权重计算)
- `spectrogram.rs`: 2 个测试 (输出长度、激进 lambda)
- `bvp.rs`: 3 个测试 (输出长度、空输入、零 bin)
- `fresnel.rs`: 2 个测试 (d1+d2=d_total、观测不足)
- `triangulation.rs`: 2 个测试 (小规模布局、观测不足)
- `breathing.rs`: 2 个测试 (帧计数、解码运行)
- `heartbeat.rs`: 2 个测试 (帧计数、频段功率)
- `attention.rs`: 13 个测试 (维度、权重、几何偏置)
- `coherence.rs`: 12 个测试 (相干值、门控滞后、占空比)
- `fusion.rs`: 12 个测试 (融合、门控、SNR 过滤、事件)
- `geometry.rs`: 9 个测试 (GDI、角度距离、CRB)
- `crv/mod.rs`: 40+ 个测试 (全阶段管道)

**基准测试** (`benches/crv_bench.rs`):
- `gestalt_classify_single`: 单帧 Stage I 分类
- `gestalt_classify_batch`: 100 帧批量分类
- `sensory_encode_single`: Stage II 特征提取
- `pipeline_full_session`: 完整会话管道 (10 帧混合阶段 + Stage V/VI)
- `convergence_two_sessions`: 跨会话收敛分析
- `crv_embedding_dimension_scaling`: 嵌入维度扩展性 (32/128/384)
- `crv_stage_vi_partition`: Stage VI 分区性能

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

```toml
[dependencies]
ruvector-mincut = { workspace = true }           # 图最小割
ruvector-attn-mincut = { workspace = true }      # 注意力门控
ruvector-temporal-tensor = { workspace = true }  # 时序张量压缩
ruvector-solver = { workspace = true }           # Neumann 求解器
ruvector-attention = { workspace = true }        # 注意力机制
ruvector-crv = { workspace = true, optional = true }   # CRV 协议
ruvector-gnn = { workspace = true, optional = true }   # 图神经网络
thiserror = { workspace = true }                 # 错误处理
serde = { workspace = true, optional = true }    # 序列化
serde_json = { workspace = true, optional = true } # JSON 支持
```

**版本**: 所有 ruvector crate 统一使用 v2.0.4 (ruvector-crv v0.1.1)

### 5.2 开发依赖

```toml
[dev-dependencies]
approx = "0.5"                    # 浮点近似比较
criterion = { workspace = true }  # 基准测试框架
```

### 5.3 Workspace 依赖定义

```toml
# rust-port/wifi-densepose-rs/Cargo.toml [workspace.dependencies]
ruvector-mincut = "2.0.4"
ruvector-attn-mincut = "2.0.4"
ruvector-temporal-tensor = "2.0.4"
ruvector-solver = "2.0.4"
ruvector-attention = "2.0.4"
ruvector-crv = "0.1.1"
ruvector-gnn = { version = "2.0.5", default-features = false }
```

### 5.4 外部交互接口

| 接口 | 类型 | 说明 |
|------|------|------|
| `mincut_subcarrier_partition` | 纯函数 | 输入灵敏度分数，输出敏感/不敏感索引组 |
| `gate_spectrogram` | 纯函数 | 输入频谱图，输出去噪后频谱图 |
| `attention_weighted_bvp` | 纯函数 | 输入 STFT 行和灵敏度，输出 BVP 向量 |
| `solve_fresnel_geometry` | 纯函数 | 输入观测值，输出 (d1, d2) 距离 |
| `solve_triangulation` | 纯函数 | 输入 TDoA 测量，输出 (x, y) 位置 |
| `CompressedBreathingBuffer` | 有状态结构 | 流式压缩呼吸数据 |
| `CompressedHeartbeatSpectrogram` | 有状态结构 | 流式压缩心跳频谱 |
| `MultistaticArray` | DDD 聚合根 | 跨视角融合 orchestrator |
| `WifiCrvPipeline` | 有状态结构 | CRV 6 阶段管道 (可选) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重性 | 说明 | 缓解措施 |
|------|--------|------|----------|
| **Neumann 求解器收敛失败** | 中 | TDoA 定位在矩阵条件数差时可能返回 None | 已添加正则化 (λ=0.01)，测试接受 None 结果 |
| **最小割构建失败** | 低 | `MinCutBuilder` 可能返回 Err | 已添加中点分割回退 |
| **相位相干计算精度** | 低 | 使用 f32 累加可能导致大窗口精度损失 | `CoherenceState` 使用 f64 累加器 |
| **CRV 功能编译开销** | 低 | 启用 `crv` feature 增加 serde + gnn 依赖 | 设计为可选功能 |
| **内存使用增长** | 中 | `MultistaticArray.events` 无界增长 | 已实现 max_events=1000 限制和自动清理 |

### 6.2 边界条件

| 边界 | 行为 | 测试覆盖 |
|------|------|----------|
| 空输入 | 返回空结果或零向量 | 是 |
| 单个子载波 | 归为敏感组 | 是 |
| 少于 3 个 TDoA 测量 | 返回 None | 是 |
| 零速度 bin | 返回空向量 | 是 |
| 空视角列表 | 返回 `EmptyViewpoints` 错误 | 是 |
| 嵌入维度不匹配 | 返回 `DimensionMismatch` 错误 | 是 |
| 相干门关闭 | 返回 `CoherenceGateClosed` 错误 | 是 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **并行化子载波分区**: 当前 O(n²) 边构建可并行化
   ```rust
   // 当前: 串行构建边
   for i in 0..n {
       for j in (i+1)..n { ... }
   }
   // 建议: 使用 rayon 并行化
   ```

2. **注意力权重缓存**: `CrossViewpointAttention::attention_weights` 重复计算相同的 Q, K

3. **避免克隆**: `fusion.rs:358` 中 `vp.embedding.clone()` 可考虑使用引用或 Arc

#### 6.3.2 功能增强

1. **自适应分层策略**: 当前 `TierPolicy::default()` 固定，可根据数据特性动态调整

2. **多目标 TDoA**: 当前仅支持单目标定位，可扩展至多目标

3. **CRV 序列化格式**: 当前仅支持 JSON，可考虑更高效的二进制格式 (如 bincode)

#### 6.3.3 可观测性

1. **指标导出**: 添加 `metrics` feature，导出 GDI、相干门占空比、压缩率等指标

2. **结构化日志**: 当前使用 `emit_event`，可集成 `tracing` 提供更丰富的上下文

#### 6.3.4 安全加固

1. **输入验证**: 部分函数对 `NaN`/`Inf` 输入处理不明确
   ```rust
   // 建议添加
   if amplitudes.iter().any(|v| !v.is_finite()) { ... }
   ```

2. **除零保护**: 多处使用 `max(1e-6)` 或 `max(f32::EPSILON)`，建议统一使用常量

### 6.4 技术债务

| 位置 | 问题 | 建议 |
|------|------|------|
| `crv/mod.rs:349` | `let _ = idx;` 压制未使用警告 | 应移除或添加 `#[allow(unused)]` |
| `viewpoint/attention.rs:19-23` | 注释说明未使用 ruvector_attention | 若确实不需要，应从依赖中移除 |
| `fusion.rs:329-332` | `let _ = g;` 未使用变量 | 应实现事件发射或移除 |
| 多处 | 魔法数字 | 建议提取为常量 (如 `HOT_TIER_SIZE=10`) |

---

## 7. 总结

`wifi-densepose-ruvector` Cargo.toml 定义了一个**高度模块化的算法集成 crate**，通过精心设计的 feature flags 和 workspace 依赖管理，实现了 RuVector v2.0.4 算法库与 WiFi-DensePose 项目的无缝集成。

**核心设计亮点**:
1. **ADR-017 合规**: 7 个集成点全部实现，文档清晰
2. **可选功能设计**: CRV 功能通过 feature flag 控制，避免不必要的依赖
3. **DDD 架构**: `MultistaticArray` 作为聚合根，事件驱动设计
4. **内存优化**: 分层压缩实现 50-75% 内存减少
5. **全面测试**: 100+ 单元测试 + 8 个基准测试

**主要关注点**:
- Neumann 求解器在病态矩阵下的收敛性
- 大窗口相位相干计算的数值稳定性
- 事件日志的内存边界控制

---

*文档结束*
