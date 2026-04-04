# wifi-densepose-ruvector/src/lib.rs 研究文档

**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/lib.rs`
**版本**: RuVector v2.0.4 integration layer
**架构参考**: ADR-017, ADR-031

---

## 1. 场景与职责

### 1.1 定位与上下文

`wifi-densepose-ruvector` crate 是 WiFi-DensePose Rust 端口的核心算法集成层，作为 RuVector v2.0.4 算法库与 WiFi-DensePose 业务逻辑之间的适配器。该 crate 位于 workspace 依赖链的中层，向上为 `wifi-densepose-signal`、`wifi-densepose-mat` 等模块提供领域特定的算法封装，向下调用 ruvector 系列 crate 的基础算法能力。

```
调用层次结构:
┌─────────────────────────────────────────────────────────────┐
│  wifi-densepose-signal / wifi-densepose-mat / wifi-densepose-nn │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-ruvector (本crate - 集成层)                    │
├─────────────────────────────────────────────────────────────┤
│  ruvector-mincut / ruvector-attn-mincut / ruvector-solver    │
│  ruvector-attention / ruvector-temporal-tensor / ruvector-crv│
└─────────────────────────────────────────────────────────────┘
```

### 1.2 核心职责

1. **ADR-017 集成点实现**: 实现 7 个 RuVector 集成点，将底层算法封装为 WiFi-DensePose 领域语义
2. **信号处理管道增强**: CSI 子载波分区、频谱图门控、BVP 聚合、Fresnel 几何求解
3. **灾难检测支持**: 多 AP TDoA 三角定位、压缩呼吸缓冲区、压缩心跳频谱图
4. **多视角融合**: 跨视角注意力机制、几何多样性评估、相干门控
5. **CRV 信号线集成**: 6 阶段 CRV 协议映射到 WiFi CSI 感知

---

## 2. 功能点目的

### 2.1 模块架构概览

| 模块 | 功能描述 | ADR 引用 |
|------|----------|----------|
| `signal` | CSI 信号处理管道 - 子载波分区、频谱图门控、BVP 聚合、Fresnel 求解 | ADR-017 |
| `mat` | 多 AP 灾难检测 - TDoA 定位、压缩呼吸/心跳缓冲区 | ADR-017 |
| `viewpoint` | 多视角融合 - 跨视角注意力、几何评估、相干门控 | ADR-031 |
| `crv` | CRV 信号线集成 - 6 阶段协议映射 | ADR-017 |

### 2.2 ADR-017 集成点映射

| 集成点 | 文件路径 | ruvector crate | 用途 |
|--------|----------|----------------|------|
| 子载波分区 | `signal/subcarrier.rs` | ruvector-mincut | 图最小割子载波分区 |
| 频谱图门控 | `signal/spectrogram.rs` | ruvector-attn-mincut | 注意力门控频谱图去噪 |
| BVP 聚合 | `signal/bvp.rs` | ruvector-attention | 注意力加权 BVP 聚合 |
| Fresnel 求解 | `signal/fresnel.rs` | ruvector-solver | Fresnel 几何估计 |
| TDoA 定位 | `mat/triangulation.rs` | ruvector-solver | TDoA 幸存者定位 |
| 呼吸缓冲 | `mat/breathing.rs` | ruvector-temporal-tensor | 分层压缩呼吸缓冲 |
| 心跳频谱 | `mat/heartbeat.rs` | ruvector-temporal-tensor | 分层压缩心跳频谱图 |

---

## 3. 具体技术实现

### 3.1 子载波分区 (signal/subcarrier.rs)

#### 核心算法
使用图最小割 (Min-Cut) 将子载波分为敏感组 (高人体运动相关性) 和不敏感组 (静态多径/噪声主导)。

**图构建策略**:
- 节点 0..n-1: 子载波节点
- 节点 n: 虚拟源 (连接高敏感度子载波)
- 节点 n+1: 虚拟汇 (连接低敏感度子载波)
- 边权重: 敏感度差异的倒数，相似子载波间权重高

```rust
// 关键代码路径: src/signal/subcarrier.rs:36-143
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>)
```

**边权重计算**:
```rust
let diff = (sensitivity[i] - sensitivity[j]).abs() as f64;
let weight = if diff > 1e-9 { 1.0 / diff } else { 1e6_f64 };
```

**回退策略**:
- 空输入: 返回空元组
- 单元素: 归入敏感组
- 构建失败: 中点分割

#### 重要性权重计算
敏感子载波权重 > 1.0，不敏感子载波权重 = 0.5:
```rust
weights[idx] = 1.0 + (sensitivity[idx] / max_sens).min(1.0);
```

### 3.2 频谱图门控 (signal/spectrogram.rs)

#### 注意力-最小割门控
使用 `ruvector-attn-mincut` 的 `attn_mincut` 算子对平坦频谱图进行门控，抑制噪声帧，放大人体运动周期。

**参数配置**:
```rust
let out = attn_mincut(
    spectrogram,  // q
    spectrogram,  // k
    spectrogram,  // v
    n_freq,       // d: 特征维度
    n_time,       // seq_len: 时间帧数
    lambda,       // 门控阈值 (0.1=温和, 0.5=激进)
    2,            // tau: 时间滞后窗口
    1e-7_f32,     // eps: 数值精度
);
```

### 3.3 BVP 聚合 (signal/bvp.rs)

#### 缩放点积注意力
使用 `ruvector-attention` 的 `ScaledDotProductAttention` 对多子载波 STFT 行进行注意力加权聚合。

**查询向量构建**:
```rust
// 加权平均查询向量
let query: Vec<f32> = (0..n_velocity_bins)
    .map(|v| {
        stft_rows
            .iter()
            .zip(sensitivity.iter())
            .map(|(row, &s)| row[v] * s)
            .sum::<f32>() / sens_sum
    })
    .collect();
```

**注意力计算**:
```rust
let attn = ScaledDotProductAttention::new(n_velocity_bins);
attn.compute(&query, &keys, &values)
```

### 3.4 Fresnel 几何求解 (signal/fresnel.rs)

#### 稀疏正则化最小二乘
使用 `ruvector-solver` 的 `NeumannSolver` 从多子载波 Fresnel 幅度观测估计 TX-人体距离 (d1) 和人体-RX 距离 (d2)。

**正则化正规方程**:
```
(λI + A^T A) [d1; d2] ≈ A^T b
```

其中 λ = 0.05，使用 CSR 矩阵格式:
```rust
let ata = CsrMatrix::<f32>::from_coo(
    2, 2,
    vec![
        (0, 0, lambda_reg + sum_inv_w2),
        (1, 1, lambda_reg + sum_inv_w2),
    ],
);
```

**求解器配置**:
```rust
NeumannSolver::new(1e-5, 300)  // 容差 1e-5, 最大迭代 300
```

### 3.5 TDoA 三角定位 (mat/triangulation.rs)

#### 线性化 TDoA 最小二乘
使用 Neumann 级数稀疏求解器估计幸存者 2D 位置。

**线性化方程**:
```
C * tdoa / 2 + (xi² - xj² + yi² - yj²) / 2 - x_ref*(xi-xj) - y_ref*(yi-yj)
```

其中 C = 3e8 m/s (光速)。

**Fisher 信息矩阵构建**:
```rust
let a00 = lambda + col0.iter().map(|v| v * v).sum::<f32>();
let a01: f32 = col0.iter().zip(&col1).map(|(a, b)| a * b).sum();
let a11 = lambda + col1.iter().map(|v| v * v).sum::<f32>();
```

### 3.6 压缩呼吸缓冲区 (mat/breathing.rs)

#### 分层时间张量压缩
使用 `ruvector-temporal-tensor` 的 `TemporalTensorCompressor` 实现三层压缩策略:

| 层级 | 位宽 | 内容 |
|------|------|------|
| Hot | 8-bit | 最近 ~10 帧 |
| Warm | 5-7 bit | 中等时间帧 |
| Cold | 3-bit | 历史帧 |

**内存优化效果**:
- 原始: 56 子载波 × 60s × 100Hz × 4 bytes = **13.4 MB**
- 压缩后: **3.4-6.7 MB** (取决于时间分布)

**API 设计**:
```rust
pub struct CompressedBreathingBuffer {
    compressor: TemporalTensorCompressor,
    segments: Vec<Vec<u8>>,
    frame_count: u32,
    pub n_subcarriers: usize,
}
```

### 3.7 压缩心跳频谱图 (mat/heartbeat.rs)

#### 每频点独立压缩
每个频率 bin 拥有独立的 `TemporalTensorCompressor`，支持独立分层。

**频带功率提取**:
```rust
pub fn band_power(&self, low_bin: usize, high_bin: usize) -> f32
```
- 仅解码请求范围内的 bin
- 取最近最多 100 帧的均方功率

### 3.8 跨视角注意力 (viewpoint/attention.rs)

#### 带几何偏置的缩放点积注意力
实现 ADR-031 核心注意力机制:

```
Q = W_q * X,  K = W_k * X,  V = W_v * X
A = softmax((Q * K^T + G_bias) / sqrt(d))
fused = A * V
```

**几何偏置计算**:
```rust
G_bias[i,j] = w_angle * cos(theta_ij) + w_dist * exp(-d_ij / d_ref)
```

其中:
- `theta_ij`: 视角 i,j 的方位角分离
- `d_ij`: 基线距离
- `d_ref`: 参考距离 (通常房间对角线/2)

**实现细节**:
- 手动实现而非包装 ruvector-attention (需要注入 G_bias)
- 数值稳定的 softmax (减去最大值)
- 支持自定义投影权重矩阵

### 3.9 相干门控 (viewpoint/coherence.rs)

#### 相位一致性评估
基于单位相量复均值的相干度计算:

```
coherence = |mean(exp(j * delta_phi))|
          = sqrt((mean(cos(delta_phi)))^2 + (mean(sin(delta_phi)))^2)
```

**CoherenceState 滚动窗口**:
- 循环缓冲区存储相位差
- 增量更新 cos/sin 和
- 支持 O(1) 相干度查询

**CoherenceGate 滞后机制**:
- 开启阈值: `coherence >= threshold`
- 关闭阈值: `coherence < threshold - hysteresis`
- 防止阈值边界快速抖动

### 3.10 几何多样性指数 (viewpoint/geometry.rs)

#### GDI 计算
衡量视角阵列的空间覆盖质量:

```
GDI = (1/N) * sum_i min_{j != i} |theta_i - theta_j|
```

**有效视角数**:
使用高斯角相关模型和特征值分析:
```
N_eff = trace(R)^2 / trace(R^2)
R[i,j] = exp(-angular_dist(i,j)^2 / (2*sigma^2))
```

#### Cramer-Rao 界估计
位置估计方差的理论下界:

```rust
pub fn estimate(target: (f32, f32), viewpoints: &[ViewpointPosition]) -> Option<CramerRaoBound>
```

**Fisher 信息矩阵**:
```
FIM = sum_i (1/sigma_i^2) * [cos^2(phi_i), cos(phi_i)*sin(phi_i);
                              cos(phi_i)*sin(phi_i), sin^2(phi_i)]
```

### 3.11 多静态阵列聚合 (viewpoint/fusion.rs)

#### MultistaticArray 聚合根
DDD 聚合根，协调完整融合管道:

1. **收集**: 接收各视角 AETHER 嵌入
2. **过滤**: SNR 阈值过滤
3. **门控**: 相干门控检查
4. **计算**: 几何偏置矩阵
5. **融合**: 跨视角注意力 + 均值池化
6. **输出**: 单一融合嵌入

**事件系统**:
```rust
pub enum ViewpointFusionEvent {
    ViewpointCaptured { node_id: NodeId, snr_db: f32 },
    TdmCycleCompleted { cycle_id: u64, viewpoints_received: usize },
    FusionCompleted { gdi: f32, n_viewpoints: usize },
    CoherenceGateTriggered { coherence: f32, accepted: bool },
    GeometryUpdated { new_gdi: f32, n_effective: f32 },
}
```

### 3.12 CRV 信号线集成 (crv/mod.rs)

#### 6 阶段 CRV 协议映射

| CRV 阶段 | WiFi-DensePose 映射 |
|----------|---------------------|
| I (Gestalt) | CSI 幅度/相位模式分类 |
| II (Sensory) | CSI 特征提取 (粗糙度、频谱质心、功率) |
| III (Dimensional) | AP 网格拓扑作为空间图 |
| IV (Emotional/AOL) | 相干门控状态作为 AOL 检测 |
| V (Interrogation) | 累积 CSI 特征的可微搜索 |
| VI (Composite) | MinCut 人员分区 |

**CsiGestaltClassifier**:
6 种 Gestalt 类型分类:
- **Movement**: 高方差 + 周期性 (行走的人)
- **Land**: 低方差 + 稳定 (空房间)
- **Energy**: 突发幅度尖峰 (开门、电器)
- **Natural**: 平滑渐变 (温度漂移、慢衰落)
- **Manmade**: 规则结构化模式 (HVAC、机械)
- **Water**: 大量空子载波 (深度吸收)

**分类优先级**:
1. Water (最高优先级 - 空子载波非常独特)
2. Energy (突发尖峰)
3. Movement (高方差 + 周期性)
4. Land (低方差、稳定)
5. Natural (中等方差、平滑)
6. Manmade (结构化 - 其他信号强时抑制)

**CsiSensoryEncoder**:
将信号处理指标映射到感官模态:

| 感官模态 | 信号指标 |
|----------|----------|
| Texture | 幅度粗糙度 (高频方差) |
| Color | 频谱质心 |
| Temperature | 信号能量 (总功率) |
| Sound | 时间周期性 (呼吸/心跳频率) |
| Luminosity | SNR/相干水平 |
| Dimension | 子载波扩展 (带宽利用率) |

---

## 4. 关键代码路径与文件引用

### 4.1 入口文件

| 文件 | 行数 | 描述 |
|------|------|------|
| `src/lib.rs` | 33 | crate 根，模块声明 |
| `src/signal/mod.rs` | 24 | 信号处理模块聚合 |
| `src/mat/mod.rs` | 25 | MAT 模块聚合 |
| `src/viewpoint/mod.rs` | 27 | 视角融合模块聚合 |
| `src/crv/mod.rs` | 1430 | CRV 集成实现 |

### 4.2 核心实现文件

| 文件 | 行数 | 核心功能 |
|------|------|----------|
| `src/signal/subcarrier.rs` | 235 | 最小割子载波分区 |
| `src/signal/spectrogram.rs` | 64 | 注意力门控 |
| `src/signal/bvp.rs` | 95 | BVP 注意力聚合 |
| `src/signal/fresnel.rs` | 92 | Fresnel 几何求解 |
| `src/mat/triangulation.rs` | 138 | TDoA 定位 |
| `src/mat/breathing.rs` | 112 | 压缩呼吸缓冲 |
| `src/mat/heartbeat.rs` | 109 | 压缩心跳频谱 |
| `src/viewpoint/attention.rs` | 667 | 跨视角注意力 |
| `src/viewpoint/geometry.rs` | 499 | GDI/CRB 计算 |
| `src/viewpoint/coherence.rs` | 383 | 相干门控 |
| `src/viewpoint/fusion.rs` | 696 | 融合管道 orchestrator |

### 4.3 测试与基准

| 文件 | 行数 | 内容 |
|------|------|------|
| `benches/crv_bench.rs` | 405 | CRV 管道基准测试 |
| 各模块 `#[cfg(test)]` | - | 单元测试覆盖 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖

```toml
[dependencies]
ruvector-mincut = { workspace = true }
ruvector-attn-mincut = { workspace = true }
ruvector-temporal-tensor = { workspace = true }
ruvector-solver = { workspace = true }
ruvector-attention = { workspace = true }
ruvector-crv = { workspace = true, optional = true }
ruvector-gnn = { workspace = true, optional = true }
thiserror = { workspace = true }
serde = { workspace = true, optional = true }
serde_json = { workspace = true, optional = true }

[dev-dependencies]
approx = "0.5"
criterion = { workspace = true }
```

### 5.2 ruvector crate 版本

| crate | 版本 | 用途 |
|-------|------|------|
| ruvector-mincut | 2.0.4 | 图最小割 |
| ruvector-attn-mincut | 2.0.4 | 注意力门控 |
| ruvector-temporal-tensor | 2.0.4 | 时间张量压缩 |
| ruvector-solver | 2.0.4 | 稀疏求解器 |
| ruvector-attention | 2.0.4 | 注意力机制 |
| ruvector-crv | 0.1.1 | CRV 协议 |
| ruvector-gnn | 2.0.5 | GNN (可选) |

### 5.3 特性标志

```toml
[features]
default = []
crv = ["dep:ruvector-crv", "dep:ruvector-gnn", "dep:serde", "dep:serde_json"]
```

- `crv` 特性启用 CRV 信号线集成和序列化支持

### 5.4 调用方依赖

workspace 中依赖本 crate 的模块:
```toml
wifi-densepose-ruvector = { version = "0.3.0", path = "crates/wifi-densepose-ruvector" }
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性风险

**风险描述**: 
- Fresnel 求解和 TDoA 定位使用 Neumann 级数求解器，在某些矩阵条件下可能不收敛
- 几何偏置计算中的指数函数在远距离时可能下溢

**代码体现**:
```rust
// fresnel.rs:47-49
NeumannSolver::new(1e-5, 300)
    .solve(&ata, &atb)
    .ok()  // 失败时返回 None
```

**缓解措施**:
- 使用 `.ok()` 将错误转换为 Option，调用方需处理 None 情况
- 正则化参数 (λ = 0.01-0.05) 改善矩阵条件数

#### 6.1.2 内存使用风险

**风险描述**:
- `CompressedBreathingBuffer` 和 `CompressedHeartbeatSpectrogram` 使用 Vec 存储压缩段，无上限限制
- 长时间运行的系统可能累积大量段

**代码体现**:
```rust
// breathing.rs:21
segments: Vec<Vec<u8>>,  // 无容量限制
```

**建议改进**:
```rust
// 添加最大段数和循环缓冲区支持
pub struct CompressedBreathingBuffer {
    segments: VecDeque<Vec<u8>>,
    max_segments: usize,
    // ...
}
```

#### 6.1.3 浮点精度风险

**风险描述**:
- 角度计算使用 f32，在大量视角时累积误差可能影响 GDI 计算
- 相干度计算中 cos/sin 和使用 f64 存储但输入是 f32

### 6.2 边界条件

#### 6.2.1 输入边界

| 函数 | 最小输入 | 处理策略 |
|------|----------|----------|
| `mincut_subcarrier_partition` | 空切片 | 返回空元组 |
| `solve_fresnel_geometry` | < 3 观测 | 返回 None |
| `solve_triangulation` | < 3 TDoA 测量 | 返回 None |
| `attention_weighted_bvp` | 空输入 | 返回零向量 |
| `GeometricDiversityIndex::compute` | < 2 视角 | 返回 None |
| `CramerRaoBound::estimate` | < 3 视角 | 返回 None |

#### 6.2.2 性能边界

- **Neumann 求解器**: 最大 300-500 迭代，容差 1e-5 到 1e-6
- **注意力计算**: O(N² × d) 复杂度，N 为视角数，d 为嵌入维度
- **GDI 计算**: O(N²) 角距离计算

### 6.3 改进建议

#### 6.3.1 性能优化

1. **并行化注意力计算**:
```rust
// 当前: 串行计算 attention weights
for i in 0..n {
    for j in 0..n {
        // 计算 score
    }
}

// 建议: 使用 rayon 并行化
use rayon::prelude::*;
(0..n).into_par_iter().for_each(|i| {
    // 并行计算每行
});
```

2. **增量 GDI 更新**:
```rust
// 当前: 每次重新计算完整 GDI
pub fn compute_gdi(&self) -> Option<GeometricDiversityIndex>

// 建议: 缓存增量更新
pub struct IncrementalGDI {
    cached: GeometricDiversityIndex,
    dirty: bool,
}
```

3. **SIMD 优化矩阵运算**:
- 投影权重矩阵乘法可使用 `std::simd` 或 `packed_simd`

#### 6.3.2 API 改进

1. **错误类型统一**:
```rust
// 当前: 各模块独立错误类型
pub enum AttentionError { ... }
pub enum FusionError { ... }

// 建议: 统一错误类型
pub enum RuVectorError {
    Attention(AttentionError),
    Fusion(FusionError),
    // ...
}
```

2. **异步支持**:
```rust
// 为长时间运行的融合操作添加异步支持
pub async fn fuse_async(&mut self) -> Result<FusedEmbedding, FusionError>
```

#### 6.3.3 可观测性改进

1. **指标导出**:
```rust
pub struct FusionMetrics {
    pub coherence_history: Vec<f32>,
    pub gdi_trend: Vec<f32>,
    pub gate_duty_cycle: f32,
    pub solver_convergence_rate: f32,
}
```

2. **日志集成**:
```rust
// 集成 tracing crate
#[tracing::instrument(skip(self))]
pub fn fuse(&mut self) -> Result<FusedEmbedding, FusionError>
```

#### 6.3.4 安全改进

1. **输入验证强化**:
```rust
// 添加 NaN/Inf 检查
fn validate_input(data: &[f32]) -> Result<(), InputError> {
    if data.iter().any(|x| x.is_nan() || x.is_infinite()) {
        return Err(InputError::InvalidValue);
    }
    Ok(())
}
```

2. **除零保护**:
```rust
// 多处使用 max(epsilon) 模式，建议统一为 safe_div 工具函数
fn safe_div(a: f32, b: f32) -> f32 {
    a / b.max(f32::EPSILON)
}
```

### 6.4 测试覆盖分析

当前测试覆盖良好，但以下场景可加强:

1. **边界压力测试**: 极端大输入 (1000+ 子载波/视角)
2. **数值稳定性测试**: 病态矩阵条件下的求解器行为
3. **并发安全测试**: MultistaticArray 的多线程访问
4. **内存压力测试**: 长时间运行的缓冲区行为

---

## 7. 总结

`wifi-densepose-ruvector` crate 是 WiFi-DensePose Rust 实现的核心算法集成层，成功将 ruvector v2.0.4 的底层算法能力封装为领域特定的 API。其实现遵循 ADR-017 和 ADR-031 架构规范，提供了:

1. **7 个 ADR-017 集成点**的完整实现
2. **多视角融合管道**的完整 orchestration
3. **CRV 6 阶段协议**的 WiFi CSI 映射
4. **全面的测试覆盖**和基准测试

代码质量高，文档完善，边界处理得当。主要改进空间在于性能优化 (并行化、SIMD)、异步支持和可观测性增强。
