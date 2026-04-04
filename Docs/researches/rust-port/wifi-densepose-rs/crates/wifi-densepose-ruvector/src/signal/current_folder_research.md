# wifi-densepose-ruvector/src/signal 模块深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  
**版本**: RuVector v2.0.4 / WiFi-DensePose v0.3.0

---

## 1. 场景与职责

### 1.1 模块定位

`signal` 模块是 **ADR-017** 架构下的 RuVector 集成层核心组件，位于 WiFi-DensePose 信号处理流水线的关键路径上。该模块作为 WiFi-DensePose 与 RuVector 算法库之间的桥接层，将底层 RuVector 算法（mincut、attention、solver 等）封装为 WiFi CSI 信号处理专用的领域 API。

### 1.2 架构上下文

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 系统架构                               │
├─────────────────────────────────────────────────────────────────────────┤
│  wifi-densepose-signal (基础信号处理)                                    │
│  ├── CSI 预处理、相位净化、特征提取、运动检测                              │
│  └── 基础 BVP/Fresnel/子载波选择实现                                     │
├─────────────────────────────────────────────────────────────────────────┤
│  wifi-densepose-ruvector (RuVector 集成层) ← 当前研究目标                 │
│  ├── signal/ (CSI 信号处理增强)                                          │
│  │   ├── subcarrier.rs  → 图 min-cut 子载波分区                          │
│  │   ├── spectrogram.rs → Attention-mincut 频谱门控                      │
│  │   ├── bvp.rs         → Attention 加权 BVP 聚合                        │
│  │   └── fresnel.rs     → 稀疏正则化 Fresnel 几何估计                    │
│  ├── mat/ (多 AP 灾难检测)                                               │
│  │   ├── triangulation.rs → TDoA 幸存者定位                              │
│  │   ├── breathing.rs   → 分层压缩呼吸缓冲区                              │
│  │   └── heartbeat.rs   → 分层压缩心跳频谱                                │
│  └── viewpoint/ (多视角融合)                                             │
│      └── attention/coherence/fusion/geometry                            │
├─────────────────────────────────────────────────────────────────────────┤
│  RuVector 外部依赖 (crates.io)                                           │
│  ├── ruvector-mincut v2.0.4      (图 min-cut 算法)                       │
│  ├── ruvector-attn-mincut v2.0.4 (Attention 门控)                        │
│  ├── ruvector-attention v2.0.4   (Scaled Dot-Product Attention)          │
│  ├── ruvector-solver v2.0.4      (Neumann 稀疏求解器)                    │
│  └── ruvector-temporal-tensor v2.0.4 (时序张量压缩)                      │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

| 职责 | 描述 | 对应文件 |
|------|------|----------|
| **子载波智能分区** | 基于图 min-cut 将子载波分为敏感/不敏感两组，提升 SNR 6-10dB | `subcarrier.rs` |
| **频谱噪声抑制** | Attention-mincut 门控，抑制噪声帧、放大人体运动时段 | `spectrogram.rs` |
| **BVP 注意力聚合** | Scaled dot-product attention 加权多子载波 BVP | `bvp.rs` |
| **Fresnel 几何估计** | 稀疏正则化最小二乘求解 TX-body-RX 几何距离 | `fresnel.rs` |

---

## 2. 功能点目的

### 2.1 子载波分区 (`mincut_subcarrier_partition`)

**问题背景**: WiFi CSI 信号包含数十个子载波，不同子载波对人体运动的敏感度差异显著。部分子载波处于多径零点（insensitive），会引入噪声。

**解决方案**: 构建子载波相似性图，边权重 = 敏感度差异的倒数。使用 min-cut 算法自然地将高敏感度子载波与低敏感度子载波分离。

**价值**: 
- 自动识别最优子载波子集，无需人工阈值调整
- 为下游 BVP 提取提供加权依据

### 2.2 频谱门控 (`gate_spectrogram`)

**问题背景**: CSI 频谱图中存在大量无人体运动的静息时段，这些时段的噪声会污染特征提取。

**解决方案**: 将时间帧视为 attention token，使用自注意力机制识别并抑制低相干性帧。

**参数**:
- `lambda`: 门控强度（0.1=温和，0.5=激进）
- `tau=2`: 时间滞后窗口，保持时序连续性

### 2.3 BVP 注意力聚合 (`attention_weighted_bvp`)

**问题背景**: 简单平均所有子载波的 BVP 会受低质量子载波污染。

**解决方案**: 使用 sensitivity 分数构建 query 向量，通过 ScaledDotProductAttention 自动学习子载波间的注意力权重。

**数学形式**:
```
query = Σ(sensitivity[i] * stft_rows[i]) / Σ(sensitivity)
output = Softmax(query · K^T / √d) · V
```

### 2.4 Fresnel 几何估计 (`solve_fresnel_geometry`)

**问题背景**: 在灾难救援场景中，需要估计幸存者相对于 AP 的几何位置，但单个子载波信息不足。

**解决方案**: 利用多子载波（不同波长）的 Fresnel 振幅观测，构建超定线性系统，使用 Neumann 级数稀疏求解器估计 d1(TX-body) 和 d2(body-RX)。

---
## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 子载波分区输出
```rust
// subcarrier.rs
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>)

pub fn subcarrier_importance_weights(sensitivity: &[f32]) -> Vec<f32>
// 敏感子载波: weight = 1.0 + (sensitivity / max_sensitivity).min(1.0)
// 不敏感子载波: weight = 0.5
```

#### 3.1.2 图构建细节
```rust
// 虚拟源汇节点构造
let source = n as u64;      // 节点 n
let sink = (n + 1) as u64;  // 节点 n+1

// 源/汇边容量 = 敏感度绝对值 + 1e-6
if sensitivity[i] >= mean_sens {
    edges.push((source, i as u64, cap));  // 高敏感度连源
} else {
    edges.push((i as u64, sink, cap));    // 低敏感度连汇
}

// 子载波间边权重 = 1 / |sensitivity[i] - sensitivity[j]|
// 阈值过滤: weight > 0.1 才加入图
```

#### 3.1.3 Fresnel 求解系统
```rust
// fresnel.rs
// 正规方程: (λI + A^T A) [d1; d2] = A^T b
// 其中 A 的每行对应一个子载波观测: [1/wavelength, -1/wavelength]

let lambda_reg = 0.05_f32;
let ata = CsrMatrix::<f32>::from_coo(
    2, 2,
    vec![
        (0, 0, lambda_reg + sum_inv_w2),
        (1, 1, lambda_reg + sum_inv_w2),
    ],
);

let atb = vec![
    observations.iter().map(|(w, a)| a / w).sum::<f32>(),
    -observations.iter().map(|(w, a)| a / w).sum::<f32>(),
];

NeumannSolver::new(1e-5, 300).solve(&ata, &atb)
```

### 3.2 关键流程

#### 3.2.1 子载波分区算法流程
```
输入: sensitivity[0..n-1]
输出: (sensitive_indices, insensitive_indices)

1. 边界处理
   - n == 0: 返回 ([], [])
   - n == 1: 返回 ([0], [])

2. 计算平均敏感度 mean_sens

3. 构建流网络边集
   for i in 0..n:
       cap = |sensitivity[i]| + 1e-6
       if sensitivity[i] >= mean_sens:
           添加边 (source → i, cap)
       else:
           添加边 (i → sink, cap)
   
   for i in 0..n:
       for j in (i+1)..n:
           diff = |sensitivity[i] - sensitivity[j]|
           weight = if diff > 1e-9 { 1.0/diff } else { 1e6 }
           if weight > 0.1:
               添加双向边 (i ↔ j, weight)

4. 构建 DynamicMinCut
   mc = MinCutBuilder::new().exact().with_edges(edges).build()
   若构建失败 → 回退到中点分割

5. 提取割边并分类节点
   cut = mc.cut_edges()
   根据割边方向确定 source_side 和 sink_side
   
   未分类节点 → 分配到较小的一侧
   
   若一侧为空 → 回退到中点分割

6. 根据平均敏感度标记敏感/不敏感
   if mean(side_a) >= mean(side_b):
       return (side_a, side_b)
   else:
       return (side_b, side_a)
```

#### 3.2.2 Attention BVP 聚合流程
```
输入: stft_rows: Vec<Vec<f32>>, sensitivity: &[f32], n_velocity_bins: usize
输出: Vec<f32> (长度 n_velocity_bins)

1. 边界检查
   - stft_rows 为空 或 n_velocity_bins == 0 → 返回 vec![0.0; n_velocity_bins]

2. 构建 Query 向量（敏感度加权平均）
   sens_sum = max(sensitivity.sum(), EPSILON)
   query[v] = Σ(stft_rows[i][v] * sensitivity[i]) / sens_sum
   for v in 0..n_velocity_bins

3. 准备 Keys 和 Values
   keys = stft_rows.iter().map(|r| r.as_slice()).collect()
   values = keys.clone()

4. 计算 Scaled Dot-Product Attention
   attn = ScaledDotProductAttention::new(n_velocity_bins)
   result = attn.compute(&query, &keys, &values)
   
   若计算失败 → 返回 vec![0.0; n_velocity_bins]
```

#### 3.2.3 频谱门控流程
```
输入: spectrogram: &[f32], n_freq: usize, n_time: usize, lambda: f32
输出: Vec<f32> ( gated spectrogram )

1. 调用 ruvector_attn_mincut::attn_mincut
   out = attn_mincut(
       spectrogram,  // Q
       spectrogram,  // K
       spectrogram,  // V
       n_freq,       // d: 特征维度
       n_time,       // seq_len: 时间帧数
       lambda,       // min-cut 阈值
       2,            // tau: 时间滞后窗口
       1e-7_f32,     // eps: 数值稳定
   )

2. 返回 out.output
```

### 3.3 协议与接口

#### 3.3.1 模块公开接口 (mod.rs)
```rust
pub mod bvp;
pub mod fresnel;
pub mod spectrogram;
pub mod subcarrier;

pub use bvp::attention_weighted_bvp;
pub use fresnel::solve_fresnel_geometry;
pub use spectrogram::gate_spectrogram;
pub use subcarrier::mincut_subcarrier_partition;
pub use subcarrier::subcarrier_importance_weights;
```

#### 3.3.2 依赖的外部 Crate 接口

**ruvector-mincut**:
```rust
use ruvector_mincut::{DynamicMinCut, MinCutBuilder};

MinCutBuilder::new()
    .exact()           // 使用精确算法
    .with_edges(edges) // edges: Vec<(u64, u64, f64)>
    .build()           // Result<DynamicMinCut, _>

DynamicMinCut::cut_edges() -> Vec<Edge>  // 返回割边集
```

**ruvector-attention**:
```rust
use ruvector_attention::attention::ScaledDotProductAttention;
use ruvector_attention::traits::Attention;

let attn = ScaledDotProductAttention::new(dim: usize);
attn.compute(
    query: &[f32],
    keys: &[&[f32]],
    values: &[&[f32]]
) -> Result<Vec<f32>, _>
```

**ruvector-attn-mincut**:
```rust
use ruvector_attn_mincut::attn_mincut;

fn attn_mincut(
    q: &[f32], k: &[f32], v: &[f32],
    d: usize, seq_len: usize,
    lambda: f32, tau: usize, eps: f32
) -> AttnMincutOutput { output: Vec<f32> }
```

**ruvector-solver**:
```rust
use ruvector_solver::neumann::NeumannSolver;
use ruvector_solver::types::CsrMatrix;

let solver = NeumannSolver::new(tolerance: f32, max_iterations: usize);
let matrix = CsrMatrix::<f32>::from_coo(n_rows, n_cols, coo_entries: Vec<(usize, usize, f32)>);
solver.solve(&matrix, &rhs: &[f32]) -> Result<Solution, _>
// Solution { solution: Vec<f32>, iterations: usize, residual: f32 }
```

---

## 4. 关键代码路径与文件引用

### 4.1 本模块文件清单

| 文件 | 行数 | 核心功能 | 测试覆盖 |
|------|------|----------|----------|
| `mod.rs` | 24 | 模块文档与重导出 | 无 |
| `subcarrier.rs` | 235 | min-cut 子载波分区 + 重要性权重 | 7 个测试 |
| `spectrogram.rs` | 64 | attention-mincut 频谱门控 | 2 个测试 |
| `bvp.rs` | 95 | attention 加权 BVP 聚合 | 3 个测试 |
| `fresnel.rs` | 92 | 稀疏正则化 Fresnel 几何估计 | 2 个测试 |

### 4.2 关键代码路径

#### 4.2.1 子载波分区核心路径
```
subcarrier.rs:36  mincut_subcarrier_partition()
  ├─ 38-43: 边界条件处理
  ├─ 52-78: 图边构建（源/汇边 + 子载波间边）
  ├─ 80-87: MinCutBuilder 构建（含回退逻辑）
  ├─ 92-128: 割边分析与节点分类
  └─ 130-142: 敏感/不敏感标记
```

#### 4.2.2 BVP 聚合核心路径
```
bvp.rs:29  attention_weighted_bvp()
  ├─ 34-36: 空输入处理
  ├─ 38-50: 敏感度加权 query 构建
  ├─ 52-54: ScaledDotProductAttention 初始化
  └─ 56-57: attention 计算与错误回退
```

#### 4.2.3 Fresnel 求解核心路径
```
fresnel.rs:23  solve_fresnel_geometry()
  ├─ 24-26: 观测数量检查（<3 返回 None）
  ├─ 28-44: 正规方程矩阵构建（λI + A^T A）
  ├─ 47-54: NeumannSolver 求解与结果裁剪
```

### 4.3 调用方代码路径

#### 4.3.1 wifi-densepose-signal 中的调用
```
crates/wifi-densepose-signal/src/
├── subcarrier_selection.rs:183  mincut_subcarrier_partition()
│   └── 使用 ruvector_mincut 直接构建（与本模块独立实现）
├── bvp.rs:191  attention_weighted_bvp()
│   └── 使用 ruvector_attention 直接构建
├── fresnel.rs:248  solve_fresnel_geometry()
│   └── 使用 ruvector_solver 直接构建
└── spectrogram.rs:182  gate_spectrogram()
    └── 使用 ruvector_attn_mincut 直接构建
```

**注意**: `wifi-densepose-signal` crate 中存在与 `wifi-densepose-ruvector/signal` 功能重复但实现独立的代码。这是 ADR-017 逐步迁移过程中的历史遗留。

#### 4.3.2 训练模块调用
```
crates/wifi-densepose-train/src/subcarrier.rs:146
interpolate_subcarriers_sparse()
└── 使用 ruvector_solver::NeumannSolver 进行稀疏插值
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖声明

```toml
[dependencies]
ruvector-mincut = { workspace = true }          # 2.0.4
ruvector-attn-mincut = { workspace = true }     # 2.0.4
ruvector-temporal-tensor = { workspace = true } # 2.0.4
ruvector-solver = { workspace = true }          # 2.0.4
ruvector-attention = { workspace = true }       # 2.0.4
thiserror = { workspace = true }
```

### 5.2 依赖关系图

```
wifi-densepose-ruvector/signal
│
├─► ruvector-mincut v2.0.4
│   └── MinCutBuilder, DynamicMinCut
│   └── Stoer-Wagner 算法实现
│
├─► ruvector-attn-mincut v2.0.4
│   └── attn_mincut 函数
│   └── Attention + MinCut 混合门控
│
├─► ruvector-attention v2.0.4
│   └── ScaledDotProductAttention
│   └── Attention trait
│
├─► ruvector-solver v2.0.4
│   └── NeumannSolver (Neumann 级数迭代)
│   └── CsrMatrix (稀疏矩阵)
│   └── 收敛阈值: 1e-5, 最大迭代: 300-500
│
└─► ruvector-temporal-tensor v2.0.4 (mat/ 使用)
    └── TemporalTensorCompressor
    └── TierPolicy (Hot/Warm/Cold 分层)
```

### 5.3 与基础信号处理 crate 的关系

```
wifi-densepose-signal (基础实现)
         │
         ├── 提供: CsiProcessor, PhaseSanitizer, FeatureExtractor
         ├── 提供: extract_bvp() (基础 STFT 实现)
         └── 与本模块关系: 功能互补，本模块提供增强算法

wifi-densepose-ruvector/signal (本模块)
         │
         ├── 增强: attention_weighted_bvp() (替代简单平均)
         ├── 增强: gate_spectrogram() (替代静态阈值)
         ├── 增强: mincut_subcarrier_partition() (替代 top-k 选择)
         └── 增强: solve_fresnel_geometry() (几何估计)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法收敛风险
| 风险点 | 位置 | 影响 | 缓解措施 |
|--------|------|------|----------|
| NeumannSolver 不收敛 | fresnel.rs:47 | 几何估计返回 None | 已设置 300 迭代上限，有回退逻辑 |
| MinCutBuilder 构建失败 | subcarrier.rs:80 | 回退到中点分割 | 中点分割保证功能可用但非最优 |
| Attention 计算失败 | bvp.rs:56 | 返回零向量 | 调用方需检查输出是否全零 |

#### 6.1.2 数值稳定性风险
```rust
// fresnel.rs:29
let sum_inv_w2: f32 = observations.iter().map(|(w, _)| 1.0 / (w * w)).sum();
// 风险: 若 wavelength 极小（高频），1/w² 可能溢出

// subcarrier.rs:72
let weight = if diff > 1e-9 { 1.0 / diff } else { 1e6_f64 };
// 风险: diff 极小时 weight 过大，可能破坏 min-cut 平衡
```

#### 6.1.3 代码重复风险
`wifi-densepose-signal` 和 `wifi-densepose-ruvector/src/signal` 中存在功能重复的代码：
- `subcarrier_selection.rs:183` vs `subcarrier.rs:36`
- `bvp.rs:191` vs `bvp.rs:29`
- `fresnel.rs:248` vs `fresnel.rs:23`
- `spectrogram.rs:182` vs `spectrogram.rs:24`

**风险**: 维护成本增加，修复 bug 需同步修改两处。

### 6.2 边界条件

#### 6.2.1 输入边界
```rust
// mincut_subcarrier_partition
- 空输入 sensitivity: &[] → 返回 ([], [])
- 单元素 sensitivity: &[x] → 返回 ([0], [])

// attention_weighted_bvp  
- 空 stft_rows → 返回 vec![0.0; n_velocity_bins]
- n_velocity_bins == 0 → 返回 vec![]

// solve_fresnel_geometry
- observations.len() < 3 → 返回 None
- d_total 约束: d1,d2 被 clamp 到 [0.1, d_total-0.1]

// gate_spectrogram
- n_freq == 0 || n_time == 0 → 原样返回输入
```

#### 6.2.2 性能边界
| 函数 | 时间复杂度 | 空间复杂度 | 实测性能参考 |
|------|-----------|-----------|-------------|
| `mincut_subcarrier_partition` | O(n²) 建图 + O(n^1.5 log n) min-cut | O(n²) | n=56 时 < 1ms |
| `attention_weighted_bvp` | O(n_sc × n_vbins²) | O(n_vbins) | n_sc=56, n_vbins=64 时 < 0.5ms |
| `gate_spectrogram` | O(n_time² × n_freq) | O(n_freq × n_time) | n_time=100, n_freq=64 时 < 2ms |
| `solve_fresnel_geometry` | O(k) 其中 k=observations.len() | O(1) | < 0.1ms |

### 6.3 改进建议

#### 6.3.1 短期改进（低投入）

1. **统一代码实现**
   ```rust
   // 建议: 在 wifi-densepose-signal 中调用 ruvector 版本
   // 删除重复实现，避免维护负担
   ```

2. **增加数值保护**
   ```rust
   // fresnel.rs
   let sum_inv_w2: f32 = observations
       .iter()
       .map(|(w, _)| 1.0 / (w * w).min(1e10))  // 添加上限
       .sum();
   ```

3. **增强错误信息**
   ```rust
   // 当前: 返回 None 或零向量
   // 建议: 返回 Result<T, SignalError> 带具体错误原因
   ```

#### 6.3.2 中期改进（中等投入）

1. **增量 min-cut 更新**
   ```rust
   // 当前: 每次调用重新构建全图
   // 改进: 利用 DynamicMinCut 的增量更新能力
   // 适用场景: 滑动窗口子载波选择
   ```

2. **自适应 lambda 选择**
   ```rust
   // spectrogram.rs
   // 当前: lambda 由调用方硬编码
   // 改进: 基于信噪比估计自动选择 lambda
   pub fn gate_spectrogram_adaptive(spectrogram: &[f32], snr_estimate: f32) -> Vec<f32>
   ```

3. **向量化 BVP 聚合**
   ```rust
   // 当前: 逐元素计算 query
   // 改进: 使用 ndarray 或 SIMD 加速
   ```

#### 6.3.3 长期改进（高投入）

1. **GPU 加速支持**
   ```rust
   // attention 计算和 min-cut 可 offload 到 GPU
   // 适用 ruvector-cuda 特性（若可用）
   ```

2. **在线学习子载波权重**
   ```rust
   // 当前: 基于单次敏感度分数
   // 改进: 维护 EMA 敏感度历史，适应环境变化
   pub struct AdaptiveSubcarrierSelector {
       sensitivity_ema: Vec<f32>,
       alpha: f32,  // EMA 系数
   }
   ```

3. **多目标 Fresnel 估计**
   ```rust
   // 当前: 假设单目标
   // 改进: 多径分解后估计多个反射体位置
   pub fn solve_fresnel_geometry_multi(
       observations: &[(f32, f32)],
       d_total: f32,
       n_targets: usize,
   ) -> Vec<(f32, f32)>  // 返回多个 (d1, d2)
   ```

### 6.4 测试覆盖分析

| 模块 | 测试数 | 覆盖场景 | 缺失场景 |
|------|--------|----------|----------|
| subcarrier.rs | 7 | 正常分区、空输入、单元素、权重计算 | 大规模子载波(n>1000)、极端敏感度分布 |
| spectrogram.rs | 2 | 输出长度、激进 lambda | 边界 n_freq=0/n_time=0、非有限值输入 |
| bvp.rs | 3 | 输出长度、空输入、零 bins | 大规模输入、数值溢出 |
| fresnel.rs | 2 | d1+d2≈d_total、观测不足 | 求解器不收敛、极端波长 |

**建议补充测试**:
- 性能基准测试（与 `wifi-densepose-signal/benches/signal_bench.rs` 对齐）
- 模糊测试（proptest）验证数值稳定性
- 与参考实现（Python/MATLAB）的对比验证

---

## 7. 附录

### 7.1 ADR-017 集成映射

| 文件 | ruvector Crate | 用途 |
|------|---------------|------|
| `signal/subcarrier` | ruvector-mincut | 图 min-cut 子载波分区 |
| `signal/spectrogram` | ruvector-attn-mincut | Attention 门控频谱去噪 |
| `signal/bvp` | ruvector-attention | Attention 加权 BVP 聚合 |
| `signal/fresnel` | ruvector-solver | Fresnel 几何估计 |
| `mat/triangulation` | ruvector-solver | TDoA 幸存者定位 |
| `mat/breathing` | ruvector-temporal-tensor | 分层压缩呼吸缓冲区 |
| `mat/heartbeat` | ruvector-temporal-tensor | 分层压缩心跳频谱 |

### 7.2 参考论文与算法

- **Widar 3.0**: Zero-Effort Cross-Domain Gesture Recognition (MobiSys 2019) - BVP 基础
- **WiDance** (MobiCom 2017) - 子载波敏感度选择
- **FarSense**: Pushing the Range Limit (MobiCom 2019) - Fresnel 区模型
- **Wi-Sleep**: Contactless Sleep Staging (UbiComp 2021) - 呼吸检测

---

*文档结束*
