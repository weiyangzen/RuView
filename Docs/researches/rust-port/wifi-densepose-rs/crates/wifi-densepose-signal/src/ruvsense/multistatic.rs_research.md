# multistatic.rs 深度研究文档

## 场景与职责

`multistatic.rs` 实现 **ADR-029 Section 2.4** 定义的多静态视角融合功能。该模块是 RuvSense 管道的核心融合阶段，负责：

1. **多节点观测融合**：将 N 个 ESP32 节点的 `MultiBandCsiFrame` 融合为单一相干感知帧
2. **注意力加权机制**：基于节点间一致性动态调整各节点权重
3. **几何多样性评估**：量化节点空间分布对感知质量的贡献
4. **人员分离准备**：为多目标跟踪提供聚类基础

核心应用场景：
- 4 节点 ESP32 网格部署于房间四角
- TDMA 周期内各节点轮流采集 CSI
- 50ms 周期内完成所有节点数据融合
- 输出 20Hz 统一感知帧供姿态估计使用

## 功能点目的

### 1. 多静态融合帧 (`FusedSensingFrame`)

```rust
pub struct FusedSensingFrame {
    pub timestamp_us: u64,              // 融合时间戳（中位数）
    pub fused_amplitude: Vec<f32>,      // 注意力加权融合振幅
    pub fused_phase: Vec<f32>,          // 注意力加权融合相位
    pub node_frames: Vec<MultiBandCsiFrame>, // 原始节点帧（保留）
    pub node_positions: Vec<[f32; 3]>,  // 节点 3D 位置（米）
    pub active_nodes: usize,            // 活跃节点数
    pub cross_node_coherence: f32,      // 跨节点相干度 [0.0, 1.0]
}
```

### 2. 注意力加权融合

基于共识的注意力机制：
- 计算各节点与共识均值的余弦相似度
- Softmax 归一化生成注意力权重
- 加权融合振幅和相位（相位使用 sin/cos 平均避免缠绕）

### 3. 几何多样性评估

评估节点空间分布质量：
- 计算节点质心
- 评估角覆盖范围（最大间隙角度）
- 返回 [0.0, 1.0] 多样性分数

### 4. 人员分离聚类

```rust
pub struct PersonCluster {
    pub id: usize,
    pub link_indices: Vec<usize>,       // 归属该人员的链路索引
    pub intra_correlation: f32,         // 簇内平均相关性
}
```

## 具体技术实现

### 关键数据结构

```rust
/// 融合错误类型
#[derive(Debug, thiserror::Error)]
pub enum MultistaticError {
    #[error("No node frames provided")]
    NoFrames,
    #[error("Need at least 2 nodes for multistatic fusion, got {0}")]
    InsufficientNodes(usize),
    #[error("Timestamp spread {spread_us} us exceeds guard interval {guard_us} us")]
    TimestampMismatch { spread_us: u64, guard_us: u64 },
    #[error("Dimension mismatch: node {node_idx} has {got} subcarriers, expected {expected}")]
    DimensionMismatch { node_idx: usize, expected: usize, got: usize },
}

/// 融合配置
#[derive(Debug, Clone)]
pub struct MultistaticConfig {
    pub guard_interval_us: u64,         // 时间保护间隔（默认 5ms）
    pub min_nodes: usize,               // 最小节点数（默认 2）
    pub attention_temperature: f32,     // 注意力温度（默认 1.0）
    pub enable_person_separation: bool, // 启用人员分离（默认 true）
}

/// 融合器
#[derive(Debug)]
pub struct MultistaticFuser {
    config: MultistaticConfig,
    node_positions: Vec<[f32; 3]>,      // 节点 3D 位置
}
```

### 核心算法流程

#### 1. 融合流程 (`fuse`)

```
输入: &[MultiBandCsiFrame]
    ↓
1. 验证非空
2. 验证时间戳分布（max - min <= guard_interval_us）
3. 提取各节点首信道振幅和相位
4. 验证维度一致性
5. 选择融合策略：
   ├── 单节点：直接透传
   └── 多节点：attention_weighted_fusion()
6. 计算中位数时间戳
7. 填充节点位置
8. 返回 FusedSensingFrame
```

#### 2. 注意力加权融合

```rust
fn attention_weighted_fusion(
    amplitudes: &[&[f32]],
    phases: &[&[f32]],
    temperature: f32,
) -> (Vec<f32>, Vec<f32>, f32) {
    // 1. 计算共识均值
    let mean_amp = compute_mean_amplitude(amplitudes);
    
    // 2. 计算各节点与共识的相似度
    for (n, amp) in amplitudes.iter().enumerate() {
        let similarity = cosine_similarity(amp, &mean_amp);
        logits[n] = similarity / temperature;
    }
    
    // 3. 数值稳定 Softmax
    let max_logit = logits.iter().max();
    for (n, logit) in logits.iter().enumerate() {
        weights[n] = (logit - max_logit).exp();
    }
    normalize(&mut weights);
    
    // 4. 加权融合
    for (n, (amp, ph)) in amplitudes.iter().zip(phases).enumerate() {
        let w = weights[n];
        for i in 0..n_sub {
            fused_amp[i] += w * amp[i];
            fused_ph_sin[i] += w * ph[i].sin();
            fused_ph_cos[i] += w * ph[i].cos();
        }
    }
    
    // 5. 从 sin/cos 恢复相位
    fused_ph = atan2(fused_ph_sin, fused_ph_cos);
    
    // 6. 计算相干度
    coherence = compute_weight_coherence(&weights);
    
    (fused_amp, fused_ph, coherence)
}
```

#### 3. 权重相干度计算

```rust
fn compute_weight_coherence(weights: &[f32]) -> f32 {
    // 归一化熵：均匀权重 → 1.0，单一主导 → 0.0
    let n = weights.len() as f32;
    let max_entropy = n.ln();
    let entropy: f32 = weights
        .iter()
        .filter(|&&w| w > 1e-12)
        .map(|&w| -w * w.ln())
        .sum();
    entropy / max_entropy
}
```

#### 4. 几何多样性计算

```rust
pub fn geometric_diversity(positions: &[[f32; 3]]) -> f32 {
    // 1. 计算质心
    let centroid = compute_centroid(positions);
    
    // 2. 计算各节点相对质心的角度
    let angles: Vec<f32> = positions
        .iter()
        .map(|p| (p[1] - centroid[1]).atan2(p[0] - centroid[0]))
        .collect();
    
    // 3. 排序并计算最大间隙
    angles.sort();
    let max_gap = compute_max_angular_gap(&angles);
    
    // 4. 与理想间隙比较
    let ideal_gap = 2π / positions.len();
    ideal_gap / max_gap
}
```

### 复杂度分析

| 操作 | 时间复杂度 | 空间复杂度 |
|------|-----------|-----------|
| fuse (单节点) | O(n_sub) | O(n_sub) |
| fuse (N 节点) | O(N × n_sub) | O(N × n_sub) |
| attention_weighted_fusion | O(N × n_sub) | O(N + n_sub) |
| compute_weight_coherence | O(N) | O(1) |
| geometric_diversity | O(N log N) | O(N) |

## 关键代码路径与文件引用

### 模块结构

```
multistatic.rs
├── Error Types
│   └── MultistaticError (4 variants)
├── Data Structures
│   ├── FusedSensingFrame
│   ├── MultistaticConfig
│   ├── MultistaticFuser
│   └── PersonCluster
├── Core Functions
│   ├── attention_weighted_fusion
│   ├── compute_weight_coherence
│   └── geometric_diversity
└── Tests (17 test cases)
```

### 依赖关系

```
multistatic.rs
├── 输入依赖
│   ├── MultiBandCsiFrame ← multiband.rs
│   └── CanonicalCsiFrame ← hardware_norm.rs (间接)
├── 输出使用
│   └── FusedSensingFrame → coherence.rs, pose_tracker.rs
└── 调用方
    └── RuvSensePipeline ← mod.rs
```

### 关键代码路径

```rust
// 1. 融合路径
MultistaticFuser::fuse(&[MultiBandCsiFrame])
    → validate timestamp spread
    → extract amplitudes/phases
    → if n_nodes == 1:
        → direct pass-through
    → else:
        → attention_weighted_fusion()
            → compute consensus mean
            → compute cosine similarities
            → softmax normalization
            → weighted fusion (amp + sin/cos phase)
            → compute_weight_coherence()
    → FusedSensingFrame { ... }

// 2. 几何评估路径
MultistaticFuser::set_node_positions(positions)
    → geometric_diversity(&positions) [utility function]
        → compute centroid
        → compute angular gaps
        → diversity score
```

## 依赖与外部交互

### 输入依赖

| 类型 | 来源 | 用途 |
|------|------|------|
| `MultiBandCsiFrame` | `multiband.rs` | 多频段融合后的节点数据 |
| `CanonicalCsiFrame` | `hardware_norm.rs` | 提取振幅/相位（间接） |
| `HardwareType` | `hardware_norm.rs` | 硬件类型信息（间接） |

### 输出接口

| 类型 | 使用者 | 用途 |
|------|--------|------|
| `FusedSensingFrame` | `coherence.rs` | 相干性评分输入 |
| `FusedSensingFrame` | `pose_tracker.rs` | 姿态跟踪输入 |
| `PersonCluster` | `ruvector-mincut` | 人员分离 |

### RuVector 集成

```
ruvector-attn-mincut
    ↓ 概念/算法参考
attention_weighted_fusion() [本模块实现]
    ↓
FusedSensingFrame
    ↓
ruvector-mincut::DynamicMinCut
    ↓
PersonCluster
```

## 风险、边界与改进建议

### 当前风险

1. **时间同步敏感性**
   - 5ms 保护间隔对 ESP32 时钟同步要求较高
   - 建议：添加 NTP/PTP 同步状态检查

2. **单节点退化**
   - 单节点时跨节点相干性恒为 1.0
   - 无法检测单节点数据质量问题

3. **注意力温度固定**
   - 温度参数在配置中固定，无法自适应调整
   - 建议：根据节点一致性动态调整温度

4. **几何多样性未使用**
   - 计算但不参与融合决策
   - 建议：低多样性时增加测量噪声估计

5. **人员分离未实现**
   - `PersonCluster` 结构定义但无完整实现
   - 依赖外部 `ruvector-mincut`  crate

### 边界条件

| 边界 | 行为 |
|------|------|
| 空输入 | 返回 `MultistaticError::NoFrames` |
| 时间戳差 > 5ms | 返回 `TimestampMismatch` |
| 子载波数不一致 | 返回 `DimensionMismatch` |
| 单节点 | 相干性 = 1.0，直接透传 |
| 节点位置未设置 | 使用 [0,0,0] 默认值 |
| 几何多样性（单节点） | 返回 0.0 |

### 改进建议

1. **自适应注意力温度**
   ```rust
   impl MultistaticFuser {
       fn adaptive_temperature(&self, consensus_std: f32) -> f32 {
           // 高方差时降低温度（更尖锐的注意力）
           // 低方差时提高温度（更均匀的权重）
           base_temp * (1.0 + consensus_std)
       }
   }
   ```

2. **几何感知融合**
   ```rust
   pub fn geometric_weighted_fusion(
       &self,
       node_frames: &[MultiBandCsiFrame],
   ) -> Result<FusedSensingFrame, _> {
       let diversity = geometric_diversity(&self.node_positions);
       let diversity_penalty = 1.0 - diversity;
       // 增加测量噪声估计
   }
   ```

3. **时间同步质量评估**
   ```rust
   pub struct SyncQuality {
       pub max_skew_us: u64,
       pub std_dev_us: f64,
       pub quality_score: f32,  // 0.0 - 1.0
   }
   ```

4. **完整人员分离实现**
   ```rust
   impl MultistaticFuser {
       pub fn separate_persons(
           &self,
           fused_frame: &FusedSensingFrame,
       ) -> Vec<PersonCluster> {
           // 集成 ruvector-mincut::DynamicMinCut
           // 构建跨链路相关性图
           // 执行 min-cut 分割
       }
   }
   ```

5. **增量融合支持**
   ```rust
   pub struct IncrementalFuser {
       partial_fusion: Option<FusedSensingFrame>,
       received_nodes: BitSet,
   }
   ```

### 测试覆盖

模块包含 17 个单元测试，覆盖：
- 单节点退化路径
- 双节点相同数据融合
- 四节点融合
- 空帧错误
- 时间戳不匹配错误
- 维度不匹配错误
- 节点位置设置/获取
- 融合后位置填充
- 几何多样性（单节点/双节点/四节点）
- 权重相干度（均匀/单一主导）
- 默认配置验证
- PersonCluster 创建

**测试缺口**：
- 缺乏大规模节点测试（>10 节点）
- 缺乏噪声节点抑制测试
- 缺乏实时性能测试
- 缺乏人员分离完整流程测试
