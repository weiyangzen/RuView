# geometry.rs 研究文档

## 场景与职责

`geometry.rs` 是 MERIDIAN Phase 3 的几何编码器实现（ADR-027），负责将 WiFi 接入点（AP）的位置信息编码为固定维度的几何向量，并提供 FiLM（Feature-wise Linear Modulation）条件化机制。该模块解决了 WiFi-DensePose 训练中的核心问题：**如何处理不同数量和位置的 AP 配置，同时保持模型的排列不变性（permutation-invariant）**。

在 WiFi 人体姿态估计场景中，不同房间可能部署不同数量的 AP，且 AP 位置各异。传统方法需要固定数量的输入，而该模块通过 DeepSets 架构实现了对可变数量 AP 的排列不变编码，使得模型能够适应不同的硬件部署环境。

## 功能点目的

### 1. Fourier 位置编码（FourierPositionalEncoding）
- **目的**：将 3D 坐标（AP 位置）映射到高维空间，便于神经网络学习
- **数学基础**：使用正弦/余弦函数的不同频率分量编码位置信息
- **输出维度**：可配置的固定维度（默认 64 维）

### 2. DeepSets 集合编码器（DeepSets）
- **目的**：实现排列不变的集合编码
- **核心机制**：
  - `phi` 网络：对每个 AP 的嵌入进行独立变换
  - 均值池化（mean-pooling）：聚合所有 AP 信息，保证排列不变性
  - `rho` 网络：对聚合后的特征进行后处理
- **关键特性**：输入 AP 数量可变，输出维度固定

### 3. 几何编码器（GeometryEncoder）
- **目的**：端到端地将 AP 位置列表编码为固定维度的几何向量
- **流程**：AP 位置 → Fourier 编码 → DeepSets 聚合 → 64 维向量

### 4. FiLM 条件化层（FilmLayer）
- **目的**：根据房间几何信息动态调整主干网络特征
- **机制**：`output = gamma(geometry) * features + beta(geometry)`
- **初始化策略**：gamma 偏置初始化为 1.0（恒等映射），beta 偏置初始化为 0.0

## 具体技术实现

### 数据结构

```rust
// 几何配置
pub struct MeridianGeometryConfig {
    pub n_frequencies: usize,  // Fourier 频率带数量（默认 10）
    pub scale: f32,            // 空间缩放因子（默认 1.0 = 米）
    pub geometry_dim: usize,   // 输出嵌入维度（默认 64）
    pub seed: u64,             // 权重初始化随机种子（默认 42）
}

// 内部线性层（纯 Rust 实现，不依赖外部深度学习框架）
struct Linear {
    weights: Vec<f32>,  // 行优先存储 [out, in]
    bias: Vec<f32>,
    in_f: usize,
    out_f: usize,
}

// Fourier 位置编码器
pub struct FourierPositionalEncoding {
    n_frequencies: usize,
    scale: f32,
    output_dim: usize,
}

// DeepSets 集合编码器
pub struct DeepSets {
    phi: Linear,  // 元素级变换
    rho: Linear,  // 聚合后变换
    dim: usize,
}

// 端到端几何编码器
pub struct GeometryEncoder {
    pos_embed: FourierPositionalEncoding,
    set_encoder: DeepSets,
}

// FiLM 条件化层
pub struct FilmLayer {
    gamma_proj: Linear,  // 生成缩放因子
    beta_proj: Linear,   // 生成偏移量
}
```

### 关键算法流程

#### Fourier 位置编码
```
输入: coords = [x, y, z], 每个坐标单位为米（受 scale 因子调整）
对于每个坐标 c:
    对于 l = 0 到 n_frequencies-1:
        frequency = 2^l * π * (c * scale)
        输出 sin(frequency), cos(frequency)
零填充至 geometry_dim 维度
```

数学公式：
```
对于每个坐标 x_i:
    PE(x_i) = [sin(2^0·π·x_i), cos(2^0·π·x_i), ..., sin(2^(L-1)·π·x_i), cos(2^(L-1)·π·x_i)]
总维度 = 3 × 2 × n_frequencies = 6 × n_frequencies（默认 60 维）
```

#### DeepSets 编码流程
```
输入: ap_embeddings = [emb_1, emb_2, ..., emb_n], 每个 emb_i 为 geometry_dim 维

1. 对每个 emb_i 应用 phi 网络: t_i = ReLU(phi(emb_i))
2. 均值池化: pooled = (t_1 + t_2 + ... + t_n) / n
3. 应用 rho 网络: output = ReLU(rho(pooled))

输出: geometry_dim 维向量
```

#### FiLM 调制流程
```
输入: features [geometry_dim], geometry [geometry_dim]

1. gamma = gamma_proj.forward(geometry)
2. beta = beta_proj.forward(geometry)
3. output[i] = gamma[i] * features[i] + beta[i]  （逐元素）

输出: 调制后的 features [geometry_dim]
```

### 权重初始化

使用 **Kaiming Uniform 初始化**（He initialization）：
```
k = sqrt(1 / in_features)
weights ~ U(-k, k)
bias = 0（Linear 层）或特定值（FiLM gamma 偏置 = 1.0）
```

随机数生成使用 **Xorshift64** 算法，确保可复现性：
```rust
fn det_uniform(n: usize, lo: f32, hi: f32, seed: u64) -> Vec<f32> {
    let r = hi - lo;
    let mut s = seed.wrapping_add(0x9E37_79B9_7F4A_7C15);
    (0..n).map(|_| {
        s ^= s << 13;
        s ^= s >> 7;
        s ^= s << 17;
        lo + (s >> 40) as f32 / (1u64 << 24) as f32 * r
    }).collect()
}
```

## 关键代码路径与文件引用

### 当前文件核心实现

| 组件 | 行号范围 | 功能 |
|------|----------|------|
| `Linear` | 17-50 | 纯 Rust 全连接层实现 |
| `det_uniform` | 54-65 | 确定性 Xorshift64 随机数生成 |
| `MeridianGeometryConfig` | 78-94 | 配置结构体及默认值 |
| `FourierPositionalEncoding` | 104-131 | Fourier 位置编码实现 |
| `DeepSets` | 138-167 | 排列不变集合编码器 |
| `GeometryEncoder` | 174-190 | 端到端几何编码器 |
| `FilmLayer` | 197-217 | FiLM 条件化层 |
| 单元测试 | 223-365 | 12 个测试用例 |

### 调用方（依赖本模块）

在 `lib.rs` 中导出：
```rust
pub use geometry::{FilmLayer, FourierPositionalEncoding, GeometryEncoder, MeridianGeometryConfig};
```

在 `model.rs` 中的潜在使用场景（ADR-027 集成）：
- 几何编码器输出的 64 维向量可用于条件化主干网络特征
- FiLM 层可插入到 ResNet 各阶段，根据房间几何动态调整特征

## 依赖与外部交互

### 外部依赖

| 依赖 | 用途 |
|------|------|
| `serde` | 配置的序列化/反序列化（JSON 支持） |

### 无外部深度学习框架依赖

本模块的关键设计决策：**纯 Rust 实现，不依赖 `tch` 或其他深度学习框架**。这使得：
1. 几何编码可以在没有 PyTorch 的环境中运行
2. 权重可序列化为标准格式（如 JSON）供其他语言使用
3. 推理延迟极低，适合边缘部署

### 与训练流程的交互

```
训练配置 (config.rs)
    │
    ▼
MeridianGeometryConfig
    │
    ├──► GeometryEncoder (AP 位置 → 64 维向量)
    │
    └──► FilmLayer (几何向量 → 特征调制)
             │
             ▼
        model.rs 中的主干网络特征
```

## 风险、边界与改进建议

### 已知风险

1. **AP 数量为零时的 panic**
   - 代码：`assert!(!ap_embeddings.is_empty(), "DeepSets: input set must be non-empty")`
   - 风险：如果房间没有配置 AP，程序会 panic
   - 建议：添加空集合处理逻辑，返回零向量或错误

2. **Fourier 编码维度截断**
   - 当 `n_frequencies=10` 时，原始维度为 60，通过 `resize` 零填充到 64
   - 风险：最后 4 维始终为零，可能浪费容量
   - 建议：调整默认 `n_frequencies` 使原始维度等于目标维度

3. **数值稳定性**
   - Fourier 编码在极大坐标值时可能出现浮点溢出
   - 当前 `scale=1.0` 表示米，对于大空间（如体育馆）可能需要调整

### 边界条件

| 边界条件 | 当前行为 | 测试覆盖 |
|----------|----------|----------|
| 单 AP | 支持 | `geometry_encoder_single_ap` |
| 多 AP（3-6 个） | 支持 | `geometry_encoder_end_to_end` |
| AP 排列顺序变化 | 输出不变 | `deepsets_permutation_invariant` |
| 零几何输入 | FiLM 输出等于输入 | `film_identity_when_geometry_zero` |
| 坐标值范围 | [-∞, +∞]，但建议 [-10, 10] 米 | `fourier_values_bounded` |

### 改进建议

1. **性能优化**
   - 当前 `Linear::forward` 使用朴素矩阵乘法 O(n²)
   - 建议：对于大规模部署，考虑使用 SIMD 优化（如 `packed_simd`）或 BLAS 绑定

2. **功能扩展**
   - 添加 AP 方向（orientation）编码支持（当前仅编码位置）
   - 支持时变几何（移动 AP）的编码

3. **序列化格式**
   - 当前仅支持 `serde_json`，建议添加二进制格式支持（如 `bincode`）以减少模型大小

4. **FiLM 初始化策略**
   - 当前 gamma 偏置初始化为 1.0，可考虑使用学习率预热或更精细的初始化

5. **测试覆盖**
   - 缺少大规模 AP 数量（>20）的性能测试
   - 缺少与 PyTorch 权重的互操作性测试（如果需要在 Python 端加载）

### 与 ADR-027 的关联

本模块实现了 ADR-027（MERIDIAN Phase 3）中定义的几何编码方案：
- 遵循 "Geometry-Aware Training" 架构决策
- 为跨房间泛化提供基础（cross-room generalization）
- 支持 "AP-agnostic inference"（与 AP 数量无关的推理）
