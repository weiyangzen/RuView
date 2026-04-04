# bvp.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位与上下文

`bvp.rs` 是 `wifi-densepose-ruvector` crate 中 `signal` 模块的核心组件，实现了 **ADR-017** 架构中的第3个集成点（BVP聚合）。该文件位于信号处理管道的下游，负责将多子载波的STFT（短时傅里叶变换）结果聚合成单一的Body Velocity Profile（身体速度分布）。

**在系统架构中的位置：**
```
CSI原始数据 → 子载波选择 → STFT变换 → [bvp.rs:attention_weighted_bvp] → BVP向量 → 姿态估计网络
```

### 1.2 核心职责

1. **注意力加权聚合**：使用Scaled Dot-Product Attention机制，根据子载波敏感度对多子载波STFT行进行加权聚合
2. **噪声抑制**：通过注意力机制自动降低多径衰落（multipath nulls）子载波的权重
3. **输出标准化**：生成固定长度的BVP向量，作为下游神经网络的标准输入

### 1.3 解决的问题

- **子载波质量不均**：不同子载波对身体运动的响应差异巨大
- **多径干扰**：某些子载波可能处于多径衰落零点，信号质量极差
- **动态加权需求**：静态平均无法适应时变的信道条件

---

## 2. 功能点目的

### 2.1 主要功能

| 功能 | 目的 | 输入 | 输出 |
|------|------|------|------|
| `attention_weighted_bvp` | 注意力加权BVP聚合 | 子载波STFT行、敏感度分数 | 加权BVP向量 |

### 2.2 算法原理

**Scaled Dot-Product Attention机制：**

```
Q = sensitivity-weighted mean of all subcarrier profiles
K = each subcarrier's STFT row
V = each subcarrier's STFT row

Attention(Q, K, V) = softmax(Q·K^T / √d) · V
```

其中：
- Q（Query）：基于敏感度的加权平均向量，代表"理想"的身体运动特征
- K（Key）：各子载波的特征向量
- V（Value）：各子载波的实际值
- d：速度分箱数（特征维度）

**直觉解释：**
- 与Query相似的子载波（高注意力分数）贡献更大
- 处于多径零点的子载波与Query差异大，自动获得低权重
- 缩放因子 √d 防止softmax梯度消失

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 输入数据结构（隐式）
stft_rows: &[Vec<f32>]      // 每个子载波一行，每行n_velocity_bins个元素
sensitivity: &[f32]         // 每个子载波的敏感度分数
n_velocity_bins: usize      // 速度分箱数量

// 输出
Vec<f32>                    // 长度为n_velocity_bins的BVP向量
```

### 3.2 核心算法流程

```rust
pub fn attention_weighted_bvp(
    stft_rows: &[Vec<f32>],
    sensitivity: &[f32],
    n_velocity_bins: usize,
) -> Vec<f32> {
    // 1. 边界条件检查
    if stft_rows.is_empty() || n_velocity_bins == 0 {
        return vec![0.0; n_velocity_bins];
    }

    // 2. 计算敏感度归一化和
    let sens_sum: f32 = sensitivity.iter().sum::<f32>().max(f32::EPSILON);

    // 3. 构建Query向量（敏感度加权平均）
    let query: Vec<f32> = (0..n_velocity_bins)
        .map(|v| {
            stft_rows
                .iter()
                .zip(sensitivity.iter())
                .map(|(row, &s)| row[v] * s)
                .sum::<f32>()
                / sens_sum
        })
        .collect();

    // 4. 准备Keys和Values
    let keys: Vec<&[f32]> = stft_rows.iter().map(|r| r.as_slice()).collect();
    let values: Vec<&[f32]> = stft_rows.iter().map(|r| r.as_slice()).collect();

    // 5. 执行注意力计算
    attn.compute(&query, &keys, &values)
        .unwrap_or_else(|_| vec![0.0; n_velocity_bins])
}
```

### 3.3 外部依赖详解

**ruvector-attention crate (v2.0.4):**

```rust
use ruvector_attention::attention::ScaledDotProductAttention;
use ruvector_attention::traits::Attention;
```

| 组件 | 用途 | 版本 |
|------|------|------|
| `ScaledDotProductAttention` | 注意力机制实现 | 2.0.4 |
| `Attention` trait | 统一注意力接口 | 2.0.4 |

**ScaledDotProductAttention API:**
```rust
impl ScaledDotProductAttention {
    pub fn new(d_model: usize) -> Self;
    pub fn compute(
        &self,
        query: &[f32],
        keys: &[&[f32]],
        values: &[&[f32]]
    ) -> Result<Vec<f32>, AttentionError>;
}
```

### 3.4 关键代码路径

```
调用链：
  外部调用者
    ↓
  attention_weighted_bvp()
    ├── 边界检查 (空输入/零分箱)
    ├── 敏感度归一化
    ├── Query构建（加权平均循环）
    ├── Keys/Values准备
    └── ScaledDotProductAttention::compute()
          ↓
    返回BVP向量或零向量（失败时）
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前文件

**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/bvp.rs`

**关键行号：**
- 行 29-58: `attention_weighted_bvp` 主函数
- 行 38: 敏感度归一化（使用`f32::EPSILON`防除零）
- 行 41-50: Query向量构建
- 行 52-54: Keys/Values准备
- 行 56-57: 注意力计算与错误回退

### 4.2 调用方文件

| 文件 | 用途 | 调用方式 |
|------|------|----------|
| `wifi-densepose-signal/src/bvp.rs` | 完整BVP提取管道 | 直接调用 `attention_weighted_bvp` |
| `wifi-densepose-signal/src/ruvsense/mod.rs` | 多静态融合 | 通过模块导入 |

**调用示例**（来自`wifi-densepose-signal/src/bvp.rs` 行191-234）：
```rust
pub fn attention_weighted_bvp(
    stft_rows: &[Vec<f32>],
    sensitivity: &[f32],
    n_velocity_bins: usize,
) -> Vec<f32> {
    // 类似实现，但使用ruvector_attention直接
    let attn = ScaledDotProductAttention::new(n_velocity_bins);
    // ... 计算逻辑
}
```

### 4.3 模块导出

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/mod.rs`

```rust
pub use bvp::attention_weighted_bvp;
```

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/lib.rs`

```rust
pub mod signal;  // 信号处理模块整体导出
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```toml
# Cargo.toml
[dependencies]
ruvector-attention = { workspace = true }  # v2.0.4
```

### 5.2 依赖关系图

```
bvp.rs
├── ruvector-attention (workspace)
│   ├── ScaledDotProductAttention
│   └── Attention trait
└── std
    ├── f32::EPSILON
    └── collections
```

### 5.3 与上游模块的交互

**输入来源：**
1. **子载波STFT行**：来自`spectrogram.rs`的STFT计算结果
2. **敏感度分数**：来自`subcarrier.rs`的mincut分区或方差计算

**数据流：**
```
CSI数据 → subcarrier.rs（敏感度计算） → bvp.rs（注意力聚合） → BVP输出
                ↓
         spectrogram.rs（STFT变换） ───┘
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| 注意力失败回退 | 低 | 失败时返回全零向量，可能丢失信号 | 已在行57处理，返回零向量 |
| 敏感度全零 | 中 | 敏感度全零时除法溢出 | 使用`max(f32::EPSILON)`保护 |
| 维度不匹配 | 高 | stft_rows与sensitivity长度不一致 | 当前未显式检查，依赖调用方 |
| 空子载波输入 | 低 | 空输入返回零向量 | 已在行34-36处理 |

### 6.2 边界条件

**已处理的边界：**
- 空`stft_rows` → 返回零向量（行34-36）
- `n_velocity_bins == 0` → 返回空向量（行34-36）
- 敏感度全零 → 使用EPSILON避免除零（行38）
- 注意力计算失败 → 返回零向量（行57）

**未显式处理的边界：**
- `stft_rows.len() != sensitivity.len()` → 可能导致panic或错误结果
- `stft_rows[i].len() != n_velocity_bins` → 可能导致索引越界
- 包含NaN/Inf的输入 → 可能传播到输出

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增加维度验证**
```rust
// 建议添加
if stft_rows.len() != sensitivity.len() {
    return vec![0.0; n_velocity_bins];
}
for row in stft_rows {
    if row.len() != n_velocity_bins {
        return vec![0.0; n_velocity_bins];
    }
}
```

2. **增加数值稳定性检查**
```rust
// 检查输入是否包含NaN/Inf
if stft_rows.iter().any(|r| r.iter().any(|v| !v.is_finite())) {
    return vec![0.0; n_velocity_bins];
}
```

#### 6.3.2 中期改进

1. **批量处理支持**
   - 当前实现逐帧处理，可考虑批量注意力计算以提高缓存效率

2. **可配置的注意力变体**
   - 支持Multi-Head Attention以捕获不同速度范围的模式
   - 支持稀疏注意力以降低计算复杂度

3. **性能优化**
   - 使用SIMD加速Query构建的循环
   - 考虑使用`ndarray`替代`Vec`以获得更好的内存布局

#### 6.3.3 长期改进

1. **自适应注意力机制**
   - 根据信噪比动态调整注意力温度参数
   - 学习性的Query生成替代固定加权平均

2. **与下游网络的联合优化**
   - 考虑端到端训练，让BVP聚合与姿态估计联合优化

### 6.4 测试覆盖分析

**现有测试**（行60-94）：
- `attention_bvp_output_length`: 验证输出长度正确
- `attention_bvp_empty_input_returns_zeros`: 验证空输入处理
- `attention_bvp_zero_bins_returns_empty`: 验证零分箱处理

**建议补充测试：**
1. 维度不匹配输入的处理
2. NaN/Inf输入的处理
3. 大规模输入的性能测试
4. 与参考实现的数值一致性测试

---

## 7. 相关ADR与文档

- **ADR-017**: RuVector v2.0.4 Integration — 定义了7个集成点，本文件实现第3点
- **文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/lib.rs` — ADR-017集成映射表

---

## 8. 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.3.0 | 当前 | 初始实现，基于ruvector-attention v2.0.4 |
