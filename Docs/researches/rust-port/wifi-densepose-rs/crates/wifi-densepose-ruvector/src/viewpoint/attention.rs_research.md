# attention.rs 深度研究文档

## 场景与职责

`attention.rs` 实现了 RuView 视角融合系统的核心注意力机制——**跨视角缩放点积注意力（Cross-viewpoint Scaled Dot-Product Attention）**。该模块是 ADR-031 架构决策的核心组成部分，负责将多个 WiFi 传感器节点（viewpoints）的 AETHER 嵌入向量融合成统一的表示。

### 核心职责
1. **多视角特征融合**：整合来自不同空间位置的传感器节点的嵌入向量
2. **几何感知注意力**：通过几何偏置矩阵编码视角间的空间关系
3. **可学习的投影变换**：支持 Q/K/V 的线性投影以适配不同维度

### 在系统中的位置
- **所属 crate**: `wifi-densepose-ruvector`
- **所属模块**: `viewpoint` (视角融合领域)
- **调用方**: `fusion.rs` 中的 `MultistaticArray` 聚合根
- **依赖项**: 独立实现，不直接依赖外部 ruvector crate 的注意力实现（注释说明需要注入几何偏置）

---

## 功能点目的

### 1. 注意力计算流程

```text
Q = W_q * X,  K = W_k * X,  V = W_v * X
A = softmax((Q * K^T + G_bias) / sqrt(d))
fused = A * V
```

**设计目的**：
- 标准 Transformer 注意力机制的变体
- 关键创新：注入几何偏置 `G_bias`，使模型能够学习"相距较远、正交视角比聚集视角更具互补性"这一先验知识

### 2. 几何偏置（Geometric Bias）

**数学公式**：
```text
G_bias[i,j] = w_angle * cos(theta_ij) + w_dist * exp(-d_ij / d_ref)
```

**参数说明**：
- `theta_ij`: 视角 i 和 j 之间的方位角差（弧度）
- `d_ij`: 基线距离（米）
- `w_angle`, `w_dist`: 可学习的标量权重
- `d_ref`: 参考距离（通常为房间对角线的一半）

**目的**：
- 编码视角对之间的空间关系
- 自偏置（i=j）取最大值：`w_angle + w_dist`
- 远距离视角的偏置随距离指数衰减

### 3. 投影权重（Projection Weights）

**功能**：
- 支持恒等投影（identity）：`d_out == d_in`，W = I
- 支持自定义投影矩阵：可学习维度变换
- 矩阵存储格式：行优先（row-major）

---

## 具体技术实现

### 关键数据结构

```rust
/// 跨视角注意力模块
pub struct CrossViewpointAttention {
    pub weights: ProjectionWeights,  // Q/K/V 投影权重
    pub bias: GeometricBias,         // 几何偏置参数
}

/// 几何偏置参数
pub struct GeometricBias {
    pub w_angle: f32,    // 角度分量权重
    pub w_dist: f32,     // 距离分量权重
    pub d_ref: f32,      // 参考距离（米）
}

/// 投影权重
pub struct ProjectionWeights {
    pub w_q: Vec<f32>,   // Q 投影矩阵 [d_out, d_in]
    pub w_k: Vec<f32>,   // K 投影矩阵 [d_out, d_in]
    pub w_v: Vec<f32>,   // V 投影矩阵 [d_out, d_in]
    pub d_in: usize,     // 输入维度
    pub d_out: usize,    // 输出维度
}

/// 视角几何描述
pub struct ViewpointGeometry {
    pub azimuth: f32,           // 方位角（弧度）
    pub position: (f32, f32),   // 2D 位置（米）
}
```

### 关键流程

#### 1. 注意力计算流程 (`attend` 方法)

```rust
pub fn attend(
    &self,
    embeddings: &[Vec<f32>],
    viewpoint_geom: &[ViewpointGeometry],
) -> Result<Vec<Vec<f32>>, AttentionError>
```

**步骤**：
1. **输入验证**：检查空视角、维度一致性
2. **投影计算**：通过 W_q/W_k/W_v 分别计算 Q/K/V
3. **几何偏置矩阵构建**：调用 `GeometricBias::build_matrix`
4. **注意力分数计算**：`score = (dot(Q[i], K[j]) + G_bias[i,j]) / sqrt(d)`
5. **Softmax 归一化**：数值稳定实现（先减最大值）
6. **加权求和**：`attended[i] = sum_j(A[i,j] * V[j])`

#### 2. 融合流程 (`fuse` 方法)

在 `attend` 基础上增加：
- 对 `attended` 输出进行均值池化（mean-pooling）
- 产生单一融合嵌入向量

#### 3. 注意力权重提取 (`attention_weights` 方法)

用于诊断和分析，返回 `N x N` 的注意力权重矩阵（每行和为 1）。

### 算法复杂度

- **时间复杂度**: O(N² × d)，其中 N 为视角数，d 为嵌入维度
- **空间复杂度**: O(N²) 用于存储注意力权重矩阵

### 数值稳定性措施

1. **Softmax 稳定化**：`exp(x - max)` 而非直接 `exp(x)`
2. **除零保护**：`safe_sum = sum_exp.max(f32::EPSILON)`
3. **距离计算保护**：`safe_d_ref = self.d_ref.max(1e-6)`

---

## 关键代码路径与文件引用

### 核心实现位置

| 结构/方法 | 代码位置 |
|-----------|----------|
| `AttentionError` | 行 30-57 |
| `GeometricBias` | 行 97-175 |
| `ProjectionWeights` | 行 181-277 |
| `CrossViewpointAttention` | 行 294-488 |
| `attend` 方法 | 行 331-404 |
| `fuse` 方法 | 行 419-440 |
| `attention_weights` 方法 | 行 445-487 |

### 测试覆盖

**测试模块位置**：行 494-667

**关键测试用例**：
- `fuse_produces_correct_dimension`：验证输出维度正确性
- `attention_weights_sum_to_one`：验证注意力权重归一化
- `geometric_bias_pair_computation`：验证几何偏置计算
- `single_viewpoint_fuse_returns_projection`：单视角退化情况
- `projection_weights_custom_transform`：自定义投影验证

### 调用链

```
MultistaticArray::fuse (fusion.rs)
  └── CrossViewpointAttention::fuse (attention.rs)
       ├── project_queries/project_keys/project_values
       ├── GeometricBias::build_matrix
       └── attend 计算流程
```

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `fusion.rs` | 调用方 | `MultistaticArray` 调用注意力模块 |
| `mod.rs` | 模块导出 | 公开 `CrossViewpointAttention`, `GeometricBias` |

### 外部 crate 依赖

**注释提及但未直接使用**：
- `ruvector_attention::ScaledDotProductAttention`：注释说明需要注入几何偏置，因此独立实现而非包装

### 标准库依赖

- `std::fmt::Display`：错误类型格式化
- `std::error::Error`：错误 trait 实现

---

## 风险、边界与改进建议

### 已知风险

1. **计算复杂度随视角数平方增长**
   - 风险：N > 100 时性能急剧下降
   - 现状：适用于小型多静态阵列（N 通常为 4-16）

2. **内存分配频繁**
   - 每次 `attend` 调用分配多个 Vec
   - 高频调用场景下 GC 压力大

3. **浮点精度累积误差**
   - Softmax 中的 exp 运算在大维度下可能溢出/下溢
   - 虽有稳定化处理，但极端情况下仍可能失效

### 边界条件

| 边界情况 | 处理方式 |
|----------|----------|
| 空视角列表 | 返回 `AttentionError::EmptyViewpoints` |
| 维度不匹配 | 返回 `AttentionError::DimensionMismatch` |
| 单视角输入 | 退化为恒等投影（self-attention 权重为 1） |
| 偏置矩阵维度错误 | 返回 `AttentionError::BiasDimensionMismatch` |

### 改进建议

1. **性能优化**
   ```rust
   // 建议：使用矩阵运算库（如 ndarray）替代手动循环
   // 当前：三重嵌套循环实现矩阵乘法
   // 优化：利用 SIMD 和缓存友好布局
   ```

2. **内存优化**
   ```rust
   // 建议：引入对象池或预分配缓冲区
   // 避免每次调用都分配新的 Vec
   ```

3. **功能扩展**
   - 支持多头注意力（Multi-head attention）
   - 支持掩码注意力（用于部分视角缺失场景）
   - 支持注意力 dropout 用于训练正则化

4. **数值稳定性**
   - 考虑使用 `log-sum-exp` 技巧进一步优化 softmax
   - 对极大连贯性分数添加 clipping

5. **几何偏置增强**
   - 当前仅支持 2D 位置，可扩展支持 3D（含 elevation）
   - 考虑添加可学习的非线性变换

### 与 wasm-edge 的关联

注意：此模块（`wifi-densepose-ruvector` crate）的注意力实现与 `wifi-densepose-wasm-edge` crate 中的 `sig_coherence_gate.rs` 是不同的组件：
- `attention.rs`：高级特征融合（AETHER 嵌入）
- `sig_coherence_gate.rs`：底层 CSI 帧相干门控

两者都使用"相干性"概念，但处于信号处理管道的不同层级。
