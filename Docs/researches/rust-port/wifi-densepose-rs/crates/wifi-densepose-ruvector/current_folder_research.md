# wifi-densepose-ruvector 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-ruvector` 是 WiFi-DensePose 项目的 **RuVector v2.0.4 集成层**，实现了 ADR-017 和 ADR-031 架构决策中定义的 ruvector 算法集成点。该 crate 作为 WiFi-DensePose 与 ruvector 算法库之间的适配层，确保上层业务代码无需直接依赖 ruvector 的具体实现。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **信号处理集成** | 将 ruvector 算法应用于 CSI (Channel State Information) 信号处理流水线 |
| **灾难检测支持** | 为 MAT (Multi-AP Triage) 模块提供压缩存储和定位求解能力 |
| **跨视角融合** | 实现多静态传感器阵列的视角融合 (ADR-031) |
| **CRV 信号线集成** | 将 CRV (Coordinate Remote Viewing) 6 阶段协议映射到 WiFi CSI 感知 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 应用层                         │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │    signal    │  │     mat      │  │     viewpoint        │  │
│  │  (信号处理)   │  │  (灾难检测)   │  │   (跨视角融合)        │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                     │              │
│  ┌──────▼─────────────────▼─────────────────────▼───────────┐  │
│  │           wifi-densepose-ruvector (本crate)               │  │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐ │  │
│  │  │ subcarrier  │ │triangulation│ │  CrossViewpoint     │ │  │
│  │  │spectrogram  │ │  breathing  │ │     Attention       │ │  │
│  │  │    bvp      │ │  heartbeat  │ │   MultistaticArray  │ │  │
│  │  │  fresnel    │ │             │ │                     │ │  │
│  │  └─────────────┘ └─────────────┘ └─────────────────────┘ │  │
│  └──────┬────────────────┬──────────────┬───────────────────┘  │
│         │                │              │                      │
│  ┌──────▼──────┐  ┌──────▼──────┐ ┌─────▼────────┐  ┌────────┐ │
│  │ruvector-    │  │ruvector-    │ │ruvector-     │  │ruvector│ │
│  │  mincut     │  │  solver     │ │  attention   │  │  crv   │ │
│  └─────────────┘  └─────────────┘ └──────────────┘  └────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能模块总览

| 模块 | 功能点 | 目的 | 对应ADR |
|------|--------|------|---------|
| `signal` | 子载波分区 | 将子载波划分为敏感/不敏感两组，优化身体运动检测 | ADR-017 |
| `signal` | 频谱图门控 | 抑制噪声帧，放大身体运动周期 | ADR-017 |
| `signal` | BVP聚合 | 注意力加权的多子载波速度谱聚合 | ADR-017 |
| `signal` | Fresnel求解 | 从多子载波观测估计TX-身体-RX距离 | ADR-017 |
| `mat` | TDoA定位 | 多AP到达时间差定位幸存者 | ADR-017 |
| `mat` | 呼吸压缩 | 分层压缩呼吸信号缓冲区 | ADR-017 |
| `mat` | 心跳压缩 | 分层压缩心跳频谱图 | ADR-017 |
| `viewpoint` | 跨视角注意力 | 多视角嵌入融合 | ADR-031 |
| `viewpoint` | 几何多样性 | 评估阵列几何质量 | ADR-031 |
| `viewpoint` | 相干性门控 | 环境稳定性检测 | ADR-031 |
| `crv` | CRV流水线 | 6阶段远程感知协议集成 | ADR-017 |

### 2.2 各功能点详细目的

#### 2.2.1 子载波分区 (`subcarrier`)

**目的**: WiFi CSI 包含多个子载波（通常56个），不同子载波对身体运动的敏感度不同。通过图最小割算法将子载波分为敏感组（高身体运动相关性）和不敏感组（静态多径或噪声主导），使下游处理可以优先使用敏感子载波。

**关键指标**:
- 敏感子载波权重: `1.0 + (sensitivity / max_sensitivity)`
- 不敏感子载波权重: `0.5`

#### 2.2.2 频谱图门控 (`spectrogram`)

**目的**: 时频谱图中包含噪声帧和身体运动帧。使用注意力-最小割门控 (`attn_mincut`) 抑制噪声帧，放大身体运动周期，提高信噪比。

**参数**:
- `lambda`: 门控阈值 (0.1=温和, 0.5=激进)
- `tau`: 时间滞后窗口 (默认2)

#### 2.2.3 BVP聚合 (`bvp`)

**目的**: Body Velocity Profile (BVP) 是身体速度谱。不同子载波的STFT行需要加权聚合为单一BVP向量。使用缩放点积注意力机制，以子载波敏感度为权重。

#### 2.2.4 Fresnel求解 (`fresnel`)

**目的**: 利用Fresnel区模型从多子载波幅度观测估计TX-身体距离(d1)和身体-RX距离(d2)。使用Neumann级数稀疏求解器求解正则化正规方程。

**约束**: `d1 + d2 ≈ d_total` (已知TX-RX直线距离)

#### 2.2.5 TDoA定位 (`triangulation`)

**目的**: 多AP场景下，利用到达时间差(TDoA)测量值求解幸存者2D位置。线性化双曲线方程组，使用Tikhonov正则化求解。

**要求**: 至少3个TDoA测量值

#### 2.2.6 呼吸/心跳压缩 (`breathing`/`heartbeat`)

**目的**: 长期监测场景需要存储大量CSI数据。使用分层量化策略压缩:
- Hot tier (最近~10帧): 8-bit
- Warm tier: 5-7-bit
- Cold tier: 3-bit

**压缩比**: 原始13.4MB (56子载波×60秒×100Hz) → 3.4-6.7MB

#### 2.2.7 跨视角融合 (`viewpoint`)

**目的**: 多静态传感器阵列中，融合多个视角的AETHER嵌入向量，产生单一融合嵌入供DensePose回归头使用。

**核心机制**:
- 交叉视角注意力 + 几何偏置
- 相干性门控
- 几何多样性评估

#### 2.2.8 CRV集成 (`crv`)

**目的**: 将6阶段CRV协议映射到WiFi CSI感知，实现"信号线"感知:
- Stage I: CSI幅度/相位模式分类
- Stage II: CSI特征提取
- Stage III: AP网格拓扑作为空间图
- Stage IV: 相干性门控状态作为AOL检测
- Stage V: 可微搜索
- Stage VI: MinCut人员分区

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 子载波分区输出

```rust
// (敏感索引列表, 不敏感索引列表)
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>)

// 权重向量
pub fn subcarrier_importance_weights(sensitivity: &[f32]) -> Vec<f32>
```

#### 3.1.2 视角嵌入

```rust
pub struct ViewpointEmbedding {
    pub node_id: NodeId,           // 源节点标识
    pub embedding: Vec<f32>,       // AETHER嵌入向量 (通常128维)
    pub azimuth: f32,              // 方位角 (弧度)
    pub elevation: f32,            // 仰角 (弧度)
    pub baseline: f32,             // 距阵列质心距离 (米)
    pub position: (f32, f32),      // 节点位置 (米)
    pub snr_db: f32,               // 信噪比 (dB)
}
```

#### 3.1.3 融合配置

```rust
pub struct FusionConfig {
    pub embed_dim: usize,              // 嵌入维度 (默认128)
    pub coherence_threshold: f32,      // 相干性阈值 (默认0.7)
    pub coherence_hysteresis: f32,     // 滞后带 (默认0.05)
    pub coherence_window: usize,       // 滚动窗口大小 (默认50)
    pub w_angle: f32,                  // 角度权重 (默认1.0)
    pub w_dist: f32,                   // 距离权重 (默认1.0)
    pub d_ref: f32,                    // 参考距离 (默认5.0米)
    pub min_snr_db: f32,               // 最小SNR (默认5.0dB)
}
```

#### 3.1.4 相干性状态

```rust
pub struct CoherenceState {
    phase_diffs: Vec<f32>,     // 相位差循环缓冲区
    write_pos: usize,          // 写入位置
    count: usize,              // 有效条目数
    sum_cos: f64,              // cos累加和
    sum_sin: f64,              // sin累加和
}
```

#### 3.1.5 压缩缓冲区

```rust
pub struct CompressedBreathingBuffer {
    compressor: TemporalTensorCompressor,
    segments: Vec<Vec<u8>>,
    frame_count: u32,
    pub n_subcarriers: usize,
}

pub struct CompressedHeartbeatSpectrogram {
    bin_buffers: Vec<TemporalTensorCompressor>,  // 每频点一个压缩器
    encoded: Vec<Vec<u8>>,
    pub n_freq_bins: usize,
    frame_count: u32,
}
```

### 3.2 关键算法流程

#### 3.2.1 子载波分区算法

```
输入: sensitivity[0..n-1] (每个子载波的敏感度分数)
输出: (sensitive_indices, insensitive_indices)

1. 如果 n == 0: 返回 ([], [])
2. 如果 n == 1: 返回 ([0], [])
3. 计算平均敏感度 mean_sens
4. 构建流网络:
   - 节点 0..n-1: 子载波节点
   - 节点 n: 虚拟源点
   - 节点 n+1: 虚拟汇点
5. 添加源/汇边:
   - 敏感度 >= mean_sens: 源点 → 节点 (容量=|敏感度|)
   - 敏感度 < mean_sens: 节点 → 汇点 (容量=|敏感度|)
6. 添加子载波间边 (i,j):
   - 权重 = 1 / |sensitivity[i] - sensitivity[j]|
   - 仅当权重 > 0.1 时添加
7. 运行最小割算法
8. 根据割边分类节点到两侧
9. 平均敏感度较高的一侧为"敏感"组
```

#### 3.2.2 跨视角注意力机制

```
输入: 
  - embeddings: N个视角的嵌入向量 [N, d_in]
  - viewpoint_geom: N个视角的几何描述符
输出: fused_embedding [d_out]

1. 通过 W_q, W_k, W_v 投影得到 Q, K, V
2. 构建几何偏置矩阵 G_bias [N, N]:
   G_bias[i,j] = w_angle * cos(theta_ij) + w_dist * exp(-d_ij / d_ref)
3. 计算注意力分数:
   scores = (Q @ K^T + G_bias) / sqrt(d)
4. 对每行应用softmax得到注意力权重 A
5. 计算输出: attended = A @ V
6. 平均池化: fused = mean(attended, axis=0)
```

#### 3.2.3 相干性计算

```
输入: phase_diffs[0..n-1] (相位差测量值)
输出: coherence ∈ [0, 1]

coherence = |mean(exp(j * delta_phi))|
          = sqrt((mean(cos(delta_phi)))^2 + (mean(sin(delta_phi)))^2)
```

滚动窗口实现使用增量更新:
- 添加新值: `sum_cos += cos(new_phase)`, `sum_sin += sin(new_phase)`
- 淘汰旧值: `sum_cos -= cos(old_phase)`, `sum_sin -= sin(old_phase)`

#### 3.2.4 相干性门控状态机

```
状态: gate_open (布尔值)
参数: threshold, hysteresis

评估(coherence):
  如果 gate_open 为真:
    如果 coherence < threshold - hysteresis:
      gate_open = false
  否则:
    如果 coherence >= threshold:
      gate_open = true
  返回 gate_open
```

#### 3.2.5 几何多样性指数 (GDI)

```
输入: azimuths[0..n-1] (方位角), node_ids
输出: GeometricDiversityIndex

1. 对每个视角i:
   - 计算 min_sep[i] = min_{j≠i} angular_distance(azimuths[i], azimuths[j])
2. GDI = mean(min_sep)
3. 计算有效视角数 n_effective:
   - 构建相关矩阵 R[i,j] = exp(-angular_dist^2 / (2*sigma^2))
   - n_effective = trace(R)^2 / trace(R^2)
4. 找出最小分离度对应的视角对 (worst_pair)
```

#### 3.2.6 Cramer-Rao界估计

```
输入: target (目标位置), viewpoints (视角位置列表)
输出: CramerRaoBound

1. 构建2x2 Fisher信息矩阵 (FIM):
   FIM = sum_i (1/sigma_i^2) * [
     [cos^2(phi_i), cos(phi_i)*sin(phi_i)],
     [cos(phi_i)*sin(phi_i), sin^2(phi_i)]
   ]
   其中 phi_i 是视角i到目标的方位角
2. 解析求逆: CRB = FIM^{-1}
3. 计算 RMSE 下界: sqrt(crb_x + crb_y)
```

#### 3.2.7 CRV CSI帧处理流程

```
输入: amplitudes[], phases[], session_id
输出: CsiCrvResult

1. Stage I - 格式塔分类:
   - 计算方差、周期性、能量尖峰、结构、零值比例
   - 根据阈值分类为: Movement/Land/Energy/Natural/Manmade/Water
   - 构建合成ideogram笔划
   - 调用 ruvector_crv::add_stage_i()

2. Stage II - 感官特征提取:
   - Texture: 幅度粗糙度
   - Color: 频谱质心
   - Temperature: 信号能量
   - Sound: 时间周期性
   - Luminosity: 相位相干性
   - Dimension: 子载波扩散
   - 调用 ruvector_crv::add_stage_ii()

3. 返回嵌入向量和分类结果
```

### 3.3 关键协议与接口

#### 3.3.1 外部 crate 依赖接口

| 外部 Crate | 使用接口 | 用途 |
|------------|----------|------|
| `ruvector_mincut` | `MinCutBuilder`, `DynamicMinCut` | 子载波分区 |
| `ruvector_attn_mincut` | `attn_mincut()` | 频谱图门控 |
| `ruvector_attention` | `ScaledDotProductAttention` | BVP聚合 |
| `ruvector_solver` | `NeumannSolver`, `CsrMatrix` | Fresnel求解、TDoA定位、CRB估计 |
| `ruvector_temporal_tensor` | `TemporalTensorCompressor`, `TierPolicy` | 压缩缓冲区 |
| `ruvector_crv` | `CrvSessionManager`, `Stage*Data` | CRV流水线 |
| `serde` | `Serialize`, `Deserialize` | CRV配置序列化 |

#### 3.3.2 内部模块接口

```rust
// lib.rs 公共导出
pub mod crv;       // 需要 crv feature
pub mod mat;
pub mod signal;
pub mod viewpoint;

// signal 模块导出
pub use signal::bvp::attention_weighted_bvp;
pub use signal::fresnel::solve_fresnel_geometry;
pub use signal::spectrogram::gate_spectrogram;
pub use signal::subcarrier::mincut_subcarrier_partition;
pub use signal::subcarrier::subcarrier_importance_weights;

// mat 模块导出
pub use mat::breathing::CompressedBreathingBuffer;
pub use mat::heartbeat::CompressedHeartbeatSpectrogram;
pub use mat::triangulation::solve_triangulation;

// viewpoint 模块导出
pub use viewpoint::attention::{CrossViewpointAttention, GeometricBias};
pub use viewpoint::coherence::{CoherenceGate, CoherenceState};
pub use viewpoint::fusion::{FusedEmbedding, FusionConfig, MultistaticArray, ViewpointEmbedding};
pub use viewpoint::geometry::{CramerRaoBound, GeometricDiversityIndex};
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件组织结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/
├── Cargo.toml                    # 包配置
├── benches/
│   └── crv_bench.rs             # CRV基准测试
└── src/
    ├── lib.rs                    # 库入口
    ├── signal/
    │   ├── mod.rs               # 信号模块导出
    │   ├── subcarrier.rs        # 子载波分区 (235行)
    │   ├── spectrogram.rs       # 频谱图门控 (64行)
    │   ├── bvp.rs               # BVP聚合 (95行)
    │   └── fresnel.rs           # Fresnel求解 (92行)
    ├── mat/
    │   ├── mod.rs               # MAT模块导出
    │   ├── triangulation.rs     # TDoA定位 (138行)
    │   ├── breathing.rs         # 呼吸压缩 (112行)
    │   └── heartbeat.rs         # 心跳压缩 (109行)
    ├── viewpoint/
    │   ├── mod.rs               # 视角模块导出
    │   ├── attention.rs         # 交叉视角注意力 (667行)
    │   ├── geometry.rs          # GDI/CRB计算 (499行)
    │   ├── coherence.rs         # 相干性门控 (383行)
    │   └── fusion.rs            # 多静态阵列融合 (696行)
    └── crv/
        └── mod.rs               # CRV流水线 (1430行)
```

### 4.2 关键代码路径

#### 4.2.1 子载波分区核心逻辑

**文件**: `src/signal/subcarrier.rs:36-143`

```rust
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>) {
    // 边界条件处理
    let n = sensitivity.len();
    if n == 0 { return (Vec::new(), Vec::new()); }
    if n == 1 { return (vec![0], Vec::new()); }
    
    // 构建流网络
    let source = n as u64;
    let sink = (n + 1) as u64;
    let mean_sens: f32 = sensitivity.iter().sum::<f32>() / n as f32;
    
    // 添加源/汇边
    let mut edges: Vec<(u64, u64, f64)> = Vec::new();
    for i in 0..n {
        let cap = (sensitivity[i] as f64).abs() + 1e-6;
        if sensitivity[i] >= mean_sens {
            edges.push((source, i as u64, cap));
        } else {
            edges.push((i as u64, sink, cap));
        }
    }
    
    // 添加子载波间边
    let threshold = 0.1_f64;
    for i in 0..n {
        for j in (i + 1)..n {
            let diff = (sensitivity[i] - sensitivity[j]).abs() as f64;
            let weight = if diff > 1e-9 { 1.0 / diff } else { 1e6_f64 };
            if weight > threshold {
                edges.push((i as u64, j as u64, weight));
                edges.push((j as u64, i as u64, weight));
            }
        }
    }
    
    // 运行最小割
    let mc: DynamicMinCut = match MinCutBuilder::new().exact().with_edges(edges).build() {
        Ok(mc) => mc,
        Err(_) => {
            let mid = n / 2;
            return ((0..mid).collect(), (mid..n).collect());
        }
    };
    // ... 分类逻辑
}
```

#### 4.2.2 交叉视角注意力核心逻辑

**文件**: `src/viewpoint/attention.rs:331-404`

```rust
pub fn attend(
    &self,
    embeddings: &[Vec<f32>],
    viewpoint_geom: &[ViewpointGeometry],
) -> Result<Vec<Vec<f32>>, AttentionError> {
    let n = embeddings.len();
    if n == 0 { return Err(AttentionError::EmptyViewpoints); }
    
    // 验证维度
    for emb in embeddings.iter() {
        if emb.len() != self.weights.d_in {
            return Err(AttentionError::DimensionMismatch { ... });
        }
    }
    
    let d = self.weights.d_out;
    let scale = 1.0 / (d as f32).sqrt();
    
    // 投影
    let queries = self.weights.project_queries(embeddings);
    let keys = self.weights.project_keys(embeddings);
    let values = self.weights.project_values(embeddings);
    
    // 构建几何偏置
    let g_bias = self.bias.build_matrix(viewpoint_geom);
    
    // 计算注意力分数并softmax
    let mut attention_weights = vec![0.0_f32; n * n];
    for i in 0..n {
        let mut max_score = f32::NEG_INFINITY;
        for j in 0..n {
            let dot: f32 = queries[i].iter().zip(&keys[j]).map(|(q, k)| q * k).sum();
            let score = (dot + g_bias[i * n + j]) * scale;
            attention_weights[i * n + j] = score;
            if score > max_score { max_score = score; }
        }
        
        // Softmax数值稳定版本
        let mut sum_exp = 0.0_f32;
        for j in 0..n {
            let val = (attention_weights[i * n + j] - max_score).exp();
            attention_weights[i * n + j] = val;
            sum_exp += val;
        }
        let safe_sum = sum_exp.max(f32::EPSILON);
        for j in 0..n {
            attention_weights[i * n + j] /= safe_sum;
        }
    }
    
    // 加权求和
    let mut attended = Vec::with_capacity(n);
    for i in 0..n {
        let mut output = vec![0.0_f32; d];
        for j in 0..n {
            let w = attention_weights[i * n + j];
            for k in 0..d {
                output[k] += w * values[j][k];
            }
        }
        attended.push(output);
    }
    Ok(attended)
}
```

#### 4.2.3 多静态阵列融合流程

**文件**: `src/viewpoint/fusion.rs:348-426`

```rust
pub fn fuse(&mut self) -> Result<FusedEmbedding, FusionError> {
    self.cycle_count += 1;
    
    // 1. 按SNR过滤视角
    let min_snr = self.config.min_snr_db;
    let extracted: Vec<...> = self.viewpoints
        .iter()
        .filter(|v| v.snr_db >= min_snr)
        .map(|v| (v.node_id, v.embedding.clone(), v.azimuth, v.position))
        .collect();
    
    let n_valid = extracted.len();
    if n_valid == 0 { return Err(...); }
    
    // 2. 检查相干性门控
    let coh = self.coherence_state.coherence();
    let gate_open = self.coherence_gate.evaluate(coh);
    if !gate_open { return Err(FusionError::CoherenceGateClosed { ... }); }
    
    // 3. 准备嵌入和几何
    let embeddings: Vec<Vec<f32>> = extracted.iter().map(|(_, e, _, _)| e.clone()).collect();
    let geom: Vec<ViewpointGeometry> = extracted
        .iter()
        .map(|(_, _, az, pos)| ViewpointGeometry { azimuth: *az, position: *pos })
        .collect();
    
    // 4. 运行交叉视角注意力
    let fused_emb = self.attention.fuse(&embeddings, &geom)?;
    
    // 5. 计算GDI
    let azimuths: Vec<f32> = extracted.iter().map(|(_, _, az, _)| *az).collect();
    let ids: Vec<NodeId> = extracted.iter().map(|(id, _, _, _)| *id).collect();
    let gdi_opt = GeometricDiversityIndex::compute(&azimuths, &ids);
    
    // 6. 发出事件并返回结果
    self.emit_event(ViewpointFusionEvent::FusionCompleted { ... });
    Ok(FusedEmbedding { ... })
}
```

#### 4.2.4 CRV流水线核心

**文件**: `src/crv/mod.rs:621-668`

```rust
pub fn process_csi_frame(
    &mut self,
    session_id: &str,
    amplitudes: &[f32],
    phases: &[f32],
) -> Result<CsiCrvResult, CrvError> {
    if amplitudes.is_empty() { return Err(...); }
    
    // Stage I: 格式塔分类
    let (gestalt_type, confidence) = self.gestalt.classify(amplitudes, phases);
    
    // 构建合成ideogram笔划
    let stroke: Vec<(f32, f32)> = amplitudes
        .iter()
        .enumerate()
        .map(|(i, &a)| (i as f32 / amplitudes.len().max(1) as f32, a))
        .collect();
    
    let stage_i = StageIData {
        stroke,
        spontaneous_descriptor: format!("{:?}", gestalt_type).to_lowercase(),
        classification: gestalt_type,
        confidence,
    };
    let gestalt_embedding = self.manager.add_stage_i(session_id, &stage_i)?;
    
    // Stage II: 感官特征提取
    let impressions = self.sensory.extract(amplitudes, phases);
    let stage_ii = StageIIData { impressions, feature_vector: None };
    let sensory_embedding = self.manager.add_stage_ii(session_id, &stage_ii)?;
    
    Ok(CsiCrvResult { gestalt: gestalt_type, gestalt_confidence: confidence, 
                      gestalt_embedding, sensory_embedding })
}
```

### 4.3 测试覆盖

| 模块 | 测试文件 | 测试数量 | 关键测试 |
|------|----------|----------|----------|
| `signal/subcarrier` | 内联测试 | 5 | 分区覆盖所有索引、空输入处理、单元素处理 |
| `signal/spectrogram` | 内联测试 | 2 | 输出长度验证、激进lambda测试 |
| `signal/bvp` | 内联测试 | 3 | 输出长度、空输入返回零、零bins返回空 |
| `signal/fresnel` | 内联测试 | 2 | d1+d2≈d_total、少于3观测返回None |
| `mat/triangulation` | 内联测试 | 2 | 小规模布局、少于3测量返回None |
| `mat/breathing` | 内联测试 | 2 | 帧计数、解码运行 |
| `mat/heartbeat` | 内联测试 | 2 | 帧计数、频带功率运行 |
| `viewpoint/attention` | 内联测试 | 12 | 融合维度、注意力权重和为1、几何偏置对称性 |
| `viewpoint/geometry` | 内联测试 | 12 | GDI均匀分布、聚集视角低GDI、CRB随视角增加而降低 |
| `viewpoint/coherence` | 内联测试 | 14 | 相干相位高值、随机相位低值、门控滞后 |
| `viewpoint/fusion` | 内联测试 | 13 | 融合产生正确维度、SNR过滤、事件发出 |
| `crv` | 内联测试 | 40+ | 格式塔分类、感官提取、网格拓扑、全流程 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖声明

```toml
[features]
default = []
crv = ["dep:ruvector-crv", "dep:ruvector-gnn", "dep:serde", "dep:serde_json"]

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

### 5.2 工作空间依赖版本

```toml
# workspace Cargo.toml
ruvector-mincut = "2.0.4"
ruvector-attn-mincut = "2.0.4"
ruvector-temporal-tensor = "2.0.4"
ruvector-solver = "2.0.4"
ruvector-attention = "2.0.4"
ruvector-crv = "0.1.1"
ruvector-gnn = { version = "2.0.5", default-features = false }
```

### 5.3 调用方分析

根据 workspace `Cargo.toml` 分析，以下 crate 可能依赖 `wifi-densepose-ruvector`:

| 调用方 | 路径 | 可能用途 |
|--------|------|----------|
| `wifi-densepose-core` | `crates/wifi-densepose-core` | 核心功能集成 |
| `wifi-densepose-signal` | `crates/wifi-densepose-signal` | 信号处理流水线 |
| `wifi-densepose-mat` | `crates/wifi-densepose-mat` | 灾难检测 |
| `wifi-densepose-nn` | `crates/wifi-densepose-nn` | 神经网络集成 |

### 5.4 被调用方 (下游依赖)

| crate | 用途 |
|-------|------|
| `ruvector-mincut` | 图最小割算法 |
| `ruvector-attn-mincut` | 注意力门控 |
| `ruvector-attention` | 缩放点积注意力 |
| `ruvector-solver` | Neumann级数求解器、稀疏矩阵 |
| `ruvector-temporal-tensor` | 时间张量压缩 |
| `ruvector-crv` | CRV 6阶段协议 |
| `ruvector-gnn` | 图神经网络 (可选) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **Neumann求解器收敛性** | 中 | `fresnel.rs` 和 `triangulation.rs` 使用Neumann级数求解器，当矩阵条件数较差时可能不收敛。代码已处理返回None的情况，但调用方需正确处理 |
| **最小割构建失败** | 低 | `subcarrier.rs` 在构建失败时回退到中点分割，但回退策略可能不是最优的 |
| **注意力数值稳定性** | 低 | 已实现数值稳定的softmax（减去最大值），但极端值仍可能溢出 |

#### 6.1.2 性能风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **O(n²) 子载波边构建** | 中 | `subcarrier.rs:69-78` 使用双重循环构建边，当子载波数量很大时（如256+）可能成为瓶颈 |
| **注意力矩阵O(N²d)** | 中 | 交叉视角注意力的计算复杂度随视角数平方增长，大量视角时性能下降 |
| **频繁内存分配** | 低 | 多处使用 `Vec::new()` 和 `clone()`，高频调用时可能产生GC压力 |

#### 6.1.3 正确性风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **GDI计算中worst_pair可能不准确** | 低 | 当多个视角对有相同最小分离度时，当前实现可能选择任意一个 |
| **CRB估计假设2D** | 低 | `geometry.rs` 中的CRB计算假设2D平面，3D场景需要扩展 |
| **相干性门控滞后** | 低 | 滞后机制可能导致门控状态更新延迟 |

### 6.2 边界条件

| 边界条件 | 当前行为 | 测试覆盖 |
|----------|----------|----------|
| 空输入 | 返回空Vec或None | ✅ |
| 单元素输入 | 特殊处理 | ✅ |
| 少于3个TDoA测量 | 返回None | ✅ |
| 少于3个视角 | 返回None | ✅ |
| 嵌入维度不匹配 | 返回DimensionMismatch错误 | ✅ |
| SNR低于阈值 | 过滤掉视角 | ✅ |
| 相干性门控关闭 | 返回CoherenceGateClosed错误 | ✅ |
| 全零幅度 | 正常处理 | ✅ |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **子载波边构建优化**
   - 当前: `O(n²)` 双重循环
   - 建议: 使用KD树或空间索引减少需要考虑的边数
   - 文件: `src/signal/subcarrier.rs:69-78`

2. **注意力计算优化**
   - 当前: 纯Rust实现，无SIMD优化
   - 建议: 考虑使用 `matrixmultiply` crate 或BLAS绑定加速矩阵运算
   - 文件: `src/viewpoint/attention.rs:365-400`

3. **内存分配优化**
   - 当前: 频繁分配临时Vec
   - 建议: 使用对象池或预分配缓冲区，特别是在热路径上
   - 影响文件: `src/viewpoint/fusion.rs`, `src/viewpoint/attention.rs`

#### 6.3.2 功能扩展

1. **3D Cramer-Rao界**
   - 当前: 仅支持2D
   - 建议: 扩展 `CramerRaoBound::estimate` 支持3D位置估计
   - 文件: `src/viewpoint/geometry.rs:222-278`

2. **自适应阈值**
   - 当前: 格式塔分类使用固定阈值
   - 建议: 基于历史统计动态调整阈值
   - 文件: `src/crv/mod.rs:99-110`

3. **批处理支持**
   - 当前: 主要支持单帧处理
   - 建议: 为 `MultistaticArray::fuse` 添加批处理API
   - 文件: `src/viewpoint/fusion.rs`

#### 6.3.3 可观测性增强

1. **指标导出**
   - 当前: 事件日志仅在内存中
   - 建议: 集成 `metrics` crate 导出Prometheus格式指标
   - 影响: 所有模块的事件发射点

2. **调试输出**
   - 当前: 有限
   - 建议: 添加 `tracing` 日志，特别是在注意力权重计算和门控决策点

#### 6.3.4 代码质量

1. **文档完善**
   - 部分复杂算法（如 `compute_effective_viewpoints`）缺少详细数学说明
   - 建议: 添加更多内联文档和示例

2. **错误信息**
   - 当前错误类型较简单
   - 建议: 使用 `thiserror` 添加更丰富的错误上下文

### 6.4 测试建议

1. **基准测试扩展**
   - 当前: 仅有CRV基准测试
   - 建议: 为 `MultistaticArray::fuse` 和 `mincut_subcarrier_partition` 添加基准测试

2. **模糊测试**
   - 建议: 使用 `proptest` 对数值计算进行模糊测试

3. **集成测试**
   - 建议: 添加跨模块的端到端测试场景

---

## 7. 总结

`wifi-densepose-ruvector` 是一个设计良好的算法集成层，成功地将 ruvector 算法库与 WiFi-DensePose 业务逻辑解耦。其主要优势包括:

1. **清晰的模块划分**: signal/mat/viewpoint/crv 四大模块职责明确
2. **完善的错误处理**: 使用Rust类型系统保证运行时安全
3. **全面的测试覆盖**: 各模块均有内联测试
4. **性能意识**: 实现了增量更新、压缩存储等优化

主要关注点:
- 大规模部署时的计算复杂度问题
- Neumann求解器的收敛性边界
- 3D场景的支持扩展

---

*文档结束*
