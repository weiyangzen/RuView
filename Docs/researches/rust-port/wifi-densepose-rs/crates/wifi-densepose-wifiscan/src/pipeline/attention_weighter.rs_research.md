# attention_weighter.rs 深度研究文档

## 场景与职责

`AttentionWeighter` 是 WiFi DensePose 信号智能管道的第二阶段（Stage 2），负责基于注意力机制对多个 BSSID（WiFi 接入点）的响应进行加权。其核心职责是识别哪些 BSSID 对人体运动最敏感，从而在多 AP 环境中筛选出最有价值的信号源。

在 WiFi 感知场景中，不同 BSSID 对人体运动的敏感度不同：
- 位于人体附近的 AP 会产生较大的 RSSI 波动
- 远离人体的 AP 信号相对稳定
- 通过注意力机制自动学习并加权这些差异

## 功能点目的

1. **BSSID 敏感度评估**：使用缩放点积注意力（Scaled Dot-Product Attention）计算每个 BSSID 的权重
2. **动态加权**：根据残差向量（residuals）和幅度向量（amplitudes）计算加权输出
3. **信号筛选**：高方差 BSSID 获得更高权重，低方差 BSSID 被抑制

## 具体技术实现

### 核心数据结构

```rust
pub struct AttentionWeighter {
    dim: usize,  // 注意力空间维度，通常为 1（标量 RSSI）
}
```

### 关键算法流程

**1. 注意力分数计算（compute_scores）**

```rust
fn compute_scores(&self, query: &[f32], keys: &[Vec<f32>]) -> Vec<f32>
```

- 计算缩放点积：`score = (query · key) / sqrt(dim)`
- 应用 Softmax 归一化：`softmax(x_i) = exp(x_i - max) / sum(exp(x_j - max))`
- 使用数值稳定的 softmax 实现（减去最大值避免溢出）

**2. 加权输出计算（weight）**

```rust
pub fn weight(
    &self,
    query: &[f32],           // 聚合方差特征 (1 x dim)
    keys: &[Vec<f32>],       // 每 BSSID 残差向量 (n_bssids x dim)
    values: &[Vec<f32>],     // 每 BSSID 幅度向量 (n_bssids x dim)
) -> (Vec<f32>, Vec<f32>)   // (加权输出, 每 BSSID 权重)
```

算法步骤：
1. 计算注意力分数（softmax 归一化）
2. 加权求和：`weighted = Σ(score_i * value_i)`
3. 返回加权输出和原始权重分布

### 数学原理

**缩放点积注意力公式：**
```
Attention(Q, K, V) = softmax(QK^T / √d_k) * V
```

其中：
- Q (Query): 聚合的方差特征向量
- K (Keys): 各 BSSID 的残差特征
- V (Values): 各 BSSID 的幅度值
- d_k: 维度（通常为 1）

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 13-15 | `AttentionWeighter` 结构体定义 | 主结构体，仅包含维度参数 |
| 22-24 | `new()` 构造函数 | 创建注意力加权器实例 |
| 34-58 | `weight()` 主方法 | 计算加权输出和权重 |
| 62-79 | `compute_scores()` 私有方法 | 计算 softmax 注意力分数 |

### 调用关系

**被调用方：**
- `orchestrator.rs` (Stage 8): `WindowsWifiPipeline::process()` 调用 `attention.weight()`
  - 行 161-167: 构造 query/keys/values 并调用 weight 方法

**依赖类型（来自 domain/result.rs）：**
- 无直接依赖，使用原始 f32 向量

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `pipeline/mod.rs` | 模块 | 通过 `pub mod attention_weighter` 暴露 |

### 外部 crate 依赖

- 纯 Rust 实现，无外部 crate 依赖
- 注释提及未来可能使用 `ruvector_attention::ScaledDotProductAttention`（当 `pipeline` feature 启用时）

### 条件编译

```rust
// 当前实现为纯 Rust fallback
// 当 pipeline feature 启用时，可使用 ruvector_attention crate
```

## 风险、边界与改进建议

### 已知风险

1. **数值稳定性**：
   - 已实现数值稳定的 softmax（减去最大值）
   - 空输入处理：返回零向量和空权重（行 40-42）

2. **维度限制**：
   - 当前仅测试了 dim=1 的情况
   - 高维输入的理论正确性依赖矩阵运算

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| keys/values 为空 | 返回零向量和空权重 |
| 单 BSSID | 权重自动为 1.0 |
| 维度不匹配 | 通过 zip 截断处理 |

### 测试覆盖

测试文件位置：本文件底部 `#[cfg(test)]` 模块（行 82-129）

| 测试用例 | 目的 |
|----------|------|
| `empty_input_returns_zero` | 验证空输入处理 |
| `single_bssid_gets_full_weight` | 验证单 BSSID 权重为 1.0 |
| `higher_residual_gets_more_weight` | 验证高残差获得更高权重 |
| `scores_sum_to_one` | 验证 softmax 归一化正确性 |

### 改进建议

1. **性能优化**：
   - 当前使用 `Vec<Vec<f32>>` 嵌套结构，可考虑展平为连续内存
   - 对于大规模 BSSID（>100），考虑使用 SIMD 加速点积计算

2. **功能扩展**：
   - 实现多头注意力（Multi-Head Attention）以捕获不同子空间特征
   - 添加可学习的查询向量（当前使用均值残差作为 query）

3. **集成增强**：
   - 完成 `ruvector_attention` crate 集成，利用其优化实现
   - 添加注意力可视化输出，用于调试和分析

4. **数值精度**：
   - 考虑使用 f64 进行中间计算以减少精度损失
   - 添加数值梯度检查测试

### 与架构文档的对应

本模块对应 ADR-022 Phase 2 中的 Stage 2:
> "Attention-based BSSID weighting" - 使用缩放点积注意力学习哪些 BSSID 对人体运动响应最强
