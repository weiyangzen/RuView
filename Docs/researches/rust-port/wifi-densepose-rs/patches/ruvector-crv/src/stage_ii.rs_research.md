# stage_ii.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/stage_ii.rs`
- **大小**: 8,806 bytes
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV Stage II (Sensory Data) 编码器 - 多注意力头向量融合

---

## 场景与职责

### 业务场景

CRV Stage II 是远程观察的第二阶段，观察者开始接收目标的**感官印象**：

- **Texture**: 表面质地（粗糙、光滑、颗粒感等）
- **Color**: 视觉颜色和图案
- **Temperature**: 热感（热、冷、温暖）
- **Sound**: 听觉印象
- **Smell**: 嗅觉印象
- **Taste**: 味觉印象
- **Dimension**: 尺寸/规模感（大、小、广阔）
- **Luminosity**: 亮度（明亮、黑暗、发光）

**挑战**: 多种感官模态需要融合成统一的向量表示，同时保留各模态的特异性。

### 技术方案

使用 **Multi-Head Attention**（多头注意力机制）：
- 每个感官模态对应一个注意力头
- 查询向量基于模态分布构建
- 注意力机制自动学习模态间的重要性权重

### 核心职责

`StageIIEncoder` 负责：
1. 将文本描述符编码为特征向量（确定性哈希）
2. 使用多头注意力融合多模态感官数据
3. 支持预计算特征向量的直接使用
4. 提供嵌入相似度计算

---

## 功能点目的

### 1. 感官模态枚举

```rust
pub enum SensoryModality {
    Texture,      // 0
    Color,        // 1
    Temperature,  // 2
    Sound,        // 3
    Smell,        // 4
    Taste,        // 5
    Dimension,    // 6
    Luminosity,   // 7
}
```

**常量定义**:
```rust
const NUM_MODALITIES: usize = 8;
```

### 2. 多头注意力架构

**配置逻辑**:
```rust
let effective_heads = if dim % NUM_MODALITIES == 0 {
    NUM_MODALITIES  // 理想情况：8 头
} else {
    // 回退：找到能整除维度的最大头数
    let mut h = NUM_MODALITIES;
    while dim % h != 0 && h > 1 {
        h -= 1;
    }
    h
};
```

**示例**:
- 384 维 → 8 头（每头 48 维）
- 32 维 → 4 头（每头 8 维）
- 31 维 → 1 头

### 3. 描述符编码

**确定性哈希编码**:
```rust
fn encode_descriptor(&self, modality: SensoryModality, descriptor: &str) -> Vec<f32>
```

**算法**:
1. 计算模态子空间偏移: `offset = modality_index * (dim / NUM_MODALITIES)`
2. 遍历描述符字节:
   - 使用黄金比例相位: `phase = i * 0.618034`
   - 余弦编码: `(byte / 255) * cos(phase * π)`
3. 添加模态偏置（子空间首维置 1）
4. L2 归一化

**数学**:
```
features[offset + (i % subspace_size)] += (byte/255) * cos(i * 0.618034 * π)
```

### 4. 查询向量构建

```rust
fn build_modality_query(&self, impressions: &[(SensoryModality, String)]) -> Vec<f32>
```

**策略**:
1. 统计各模态出现次数
2. 计算权重: `weight = count / total`
3. 在对应子空间填充权重值（带微小维度偏移）
4. L2 归一化

**目的**: 查询向量反映感官数据的模态分布，使注意力机制关注主要模态。

### 5. 完整编码流程

```rust
pub fn encode(&self, data: &StageIIData) -> CrvResult<Vec<f32>>
```

**步骤**:
1. 检查预计算特征向量
2. 编码每个感官印象 → `Vec<Vec<f32>>`
3. 构建查询向量
4. 准备 keys 和 values（相同，自注意力）
5. 调用 `MultiHeadAttention::compute(query, keys, values)`

**数据流**:
```
[(Texture, "rough"), (Color, "gray")]
    ↓
[vec_rough, vec_gray]  (编码后)
    ↓
query = [0.5, 0, 0, 0, 0, 0, 0, 0.5, 0, ...]  (模态分布)
    ↓
MultiHeadAttention::compute
    ↓
output embedding (dim 维)
```

---

## 具体技术实现

### 数据结构

```rust
pub struct StageIIEncoder {
    dim: usize,                           // 嵌入维度
    attention: MultiHeadAttention,        // 多头注意力实例
}

// Debug 实现手动定义，避免暴露内部细节
impl std::fmt::Debug for StageIIEncoder {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("StageIIEncoder")
            .field("dim", &self.dim)
            .field("attention", &"MultiHeadAttention { .. }")
            .finish()
    }
}
```

### 外部依赖

```rust
use ruvector_attention::traits::Attention;
use ruvector_attention::MultiHeadAttention;
```

**MultiHeadAttention API**:
```rust
impl Attention for MultiHeadAttention {
    fn compute(&self, query: &[f32], keys: &[&[f32]], values: &[&[f32]]) 
        -> Result<Vec<f32>, AttentionError>;
}
```

### 相似度计算

```rust
pub fn similarity(&self, a: &[f32], b: &[f32]) -> f32
```

**实现**: 余弦相似度
```rust
dot(a, b) / (norm(a) * norm(b))
```

**边界处理**:
- 维度不匹配 → 返回 0.0
- 空向量 → 返回 0.0
- 零范数 → 返回 0.0

---

## 关键代码路径与文件引用

### 调用链

```
CrvSessionManager::add_stage_ii (session.rs:130)
└── StageIIEncoder::encode (stage_ii.rs:101)
    ├── StageIIEncoder::encode_descriptor (stage_ii.rs:64)
    │   └── 哈希编码 + L2 归一化
    ├── StageIIEncoder::build_modality_query (stage_ii.rs:133)
    │   └── 模态分布统计
    └── MultiHeadAttention::compute (ruvector-attention)
        └── 注意力计算
```

### 模态索引映射

```rust
fn modality_index(m: SensoryModality) -> usize {
    match m {
        SensoryModality::Texture => 0,
        SensoryModality::Color => 1,
        SensoryModality::Temperature => 2,
        SensoryModality::Sound => 3,
        SensoryModality::Smell => 4,
        SensoryModality::Taste => 5,
        SensoryModality::Dimension => 6,
        SensoryModality::Luminosity => 7,
    }
}
```

### 测试覆盖

| 测试 | 目的 | 验证点 |
|------|------|--------|
| test_encoder_creation | 构造器 | 维度正确 |
| test_descriptor_encoding | 描述符编码 | 输出维度、归一化 |
| test_full_encode | 完整编码 | 多模态融合 |
| test_similarity | 相似度 | 相同向量 = 1.0 |
| test_empty_impressions | 空输入 | 返回错误 |

---

## 依赖与外部交互

### 输入类型 (types.rs)

```rust
pub struct StageIIData {
    pub impressions: Vec<(SensoryModality, String)>,
    pub feature_vector: Option<Vec<f32>>,  // 预计算特征
}
```

### 错误类型 (error.rs)

- `EmptyInput`: 空 impressions 列表
- `AttentionError`: 注意力计算失败（通过 `#[from]` 自动转换）

### 配置 (types.rs)

```rust
pub struct CrvConfig {
    pub dimensions: usize,  // 决定注意力头数和每头维度
    // ...
}
```

---

## 风险、边界与改进建议

### 当前风险

1. **哈希冲突**: 确定性哈希可能导致不同描述符映射到相似向量
2. **注意力头数限制**: 维度不能被 8 整除时，有效头数减少
3. **无预训练**: 注意力权重随机初始化，未针对感官数据优化
4. **文本信息丢失**: 哈希编码丢失语义信息（"rough" vs "smooth" 只是不同哈希值）

### 边界情况

| 场景 | 行为 | 评估 |
|------|------|------|
| impressions 为空 | 返回 `EmptyInput` 错误 | ✅ 合理 |
| 单模态数据 | 查询向量只有一个非零块 | ✅ 正确 |
| 预计算向量维度不匹配 | 忽略，重新编码 | ⚠️ 静默回退 |
| 维度 < 8 | 头数 = 1，退化为自注意力 | ⚠️ 功能降级 |
| 长描述符 | 字节循环使用，可能冲突 | ⚠️ 信息损失 |

### 数值考虑

**黄金比例相位**:
```rust
let phase = (i as f32) * 0.618_034; // 黄金比例共轭
```

- 目的：分散不同位置字节的影响
- 替代方案：使用正弦/余弦的不同频率

### 改进建议

1. **语义嵌入替代哈希**:
   ```rust
   // 使用预训练词嵌入
   fn encode_descriptor_semantic(&self, descriptor: &str) -> Vec<f32> {
       // 加载 GloVe / Word2Vec / 自定义嵌入
   }
   ```

2. **可学习注意力**:
   ```rust
   pub struct StageIIEncoder {
       attention: MultiHeadAttention,
       query_proj: Matrix,  // 可学习查询投影
       // ...
   }
   ```

3. **模态权重自适应**:
   ```rust
   fn build_modality_query_adaptive(&self, impressions: &[...]) -> Vec<f32> {
       // 基于历史数据学习最优模态权重
   }
   ```

4. **描述符预处理**:
   ```rust
   fn normalize_descriptor(descriptor: &str) -> String {
       // 小写、去停用词、词干提取
   }
   ```

5. **多头数优化**:
   ```rust
   // 使用 padding 确保维度可被 8 整除
   let padded_dim = ((dim + 7) / 8) * 8;
   ```

6. **不确定性估计**:
   ```rust
   pub fn encode_with_confidence(&self, data: &StageIIData) -> (Vec<f32>, f32) {
       // 基于模态数量和一致性计算置信度
   }
   ```

7. **批处理优化**:
   ```rust
   pub fn encode_batch(&self, batch: &[StageIIData]) -> Vec<CrvResult<Vec<f32>>> {
       // 并行处理多个样本
   }
   ```

8. **可视化支持**:
   ```rust
   pub fn attention_weights(&self, data: &StageIIData) -> Vec<Vec<f32>> {
       // 返回注意力权重矩阵用于可视化
   }
   ```
