# stage_i.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/stage_i.rs`
- **大小**: 13,523 bytes
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV Stage I (Ideogram Gestalts) 编码器 - Poincaré Ball 双曲嵌入

---

## 场景与职责

### 业务场景

CRV Stage I 是远程观察的第一阶段，观察者通过快速绘制**ideogram**（原始图形符号）来捕捉目标的本质特征。这些图形被称为 "gestalts"（格式塔），代表目标的基本类别：

- **Manmade**: 人造结构（建筑、车辆等）
- **Natural**: 自然形态（树木、山脉等）
- **Movement**: 动态/运动
- **Energy**: 能量/力场
- **Water**: 水/液体
- **Land**: 陆地/地形

### 技术挑战

传统欧几里得空间在表示层次化分类时存在**失真问题**：
- 树状结构的节点在欧氏空间中难以保持相对距离
- 高维空间中的层次关系被压缩

**解决方案**: 使用 **Poincaré Ball 双曲嵌入**，双曲空间具有指数体积增长特性，能以更小的失真编码层次结构。

### 核心职责

`StageIEncoder` 负责：
1. 将 ideogram 笔画轨迹转换为特征向量
2. 使用 Poincaré Ball 模型进行双曲嵌入
3. 维护 gestalt 类型的原型嵌入
4. 支持基于双曲距离的分类
5. 计算多嵌入的 Fréchet 均值（共识）

---

## 功能点目的

### 1. 双曲几何基础

**Poincaré Ball 模型**:
- 空间: 开单位球 {x ∈ ℝⁿ : ‖x‖ < 1}
- 度量: 双曲度量 ds² = (4/(1-‖x‖²)²) dx²
- 优势: 层次结构的自然表示

**关键操作**:
| 操作 | 数学概念 | 用途 |
|------|----------|------|
| `mobius_add` | Möbius 加法 | 双曲空间中的向量加法 |
| `poincare_distance` | 双曲距离 | 测量嵌入间的相似度 |
| `exp_map` | 指数映射 | 从切空间映射到双曲空间 |
| `log_map` | 对数映射 | 从双曲空间映射到切空间 |
| `frechet_mean` | Fréchet 均值 | 双曲空间中的平均值计算 |
| `project_to_ball` | 投影 | 确保向量在单位球内 |

### 2. 笔画特征提取

**输入**: `Vec<(f32, f32)>` - 笔画轨迹点序列

**提取的特征** (13+ 维度):

| 特征 | 维度 | 描述 |
|------|------|------|
| 质心 (cx, cy) | 0-1 | 笔画的几何中心 |
| 宽高比 | 2 | bounding box 的宽/高 |
| 路径长度比 | 3 | 总路径长度 / (宽+高) |
| 角度分布 | 4-11 | 8-bin 角度直方图 |
| 曲率均值 | 12 | 平均曲率 |
| 曲率方差 | 13 | 曲率变化程度 |

**算法**:
```rust
pub fn encode_stroke(&self, stroke: &[(f32, f32)]) -> CrvResult<Vec<f32>>
```

1. 计算质心: (Σx/n, Σy/n)
2. 计算 bounding box 和宽高比
3. 累加相邻点距离得到路径长度
4. 计算相邻线段夹角，分桶统计
5. 计算离散曲率 (叉积/距离积)
6. L2 归一化并缩放到球内 (0.4/范数)

### 3. Gestalt 原型初始化

**原型分布策略**:
```rust
fn init_prototypes(dim: usize, curvature: f32) -> Vec<Vec<f32>>
```

- 6 个 gestalt 类型，每个分配 dim/6 个维度子空间
- 在子空间内使用角度编码分散原型
- 投影到 Poincaré Ball 确保有效性

**数学**:
```
proto[base_dim + d] = 0.3 * cos(2π * d / spread) / sqrt(spread)
```

### 4. 完整编码流程

```rust
pub fn encode(&self, data: &StageIData) -> CrvResult<Vec<f32>>
```

**步骤**:
1. 编码笔画: `stroke` → `stroke_features`
2. 获取原型: `prototypes[classification.index()]`
3. Möbius 加法: `combined = mobius_add(stroke_features, prototype, curvature)`
4. 置信度加权: `weighted = combined * confidence + stroke_features[0] * (1-confidence)`
5. 投影到球: `project_to_ball(weighted, curvature, 1e-7)`

### 5. 分类与共识

**分类** (`classify` 方法):
- 计算嵌入与所有原型的双曲距离
- 返回最近原型和置信度 (exp(-distance))

**共识** (`consensus` 方法):
- 使用 Fréchet 均值计算多个嵌入的中心
- 迭代优化直到收敛 (50 次迭代，1e-5 容差)

---

## 具体技术实现

### 数据结构

```rust
#[derive(Debug, Clone)]
pub struct StageIEncoder {
    dim: usize,                    // 嵌入维度
    curvature: f32,                // 双曲曲率 (正数)
    prototypes: Vec<Vec<f32>>,     // 6 个 gestalt 原型
}
```

### 关键算法实现

#### 笔画编码详解

```rust
pub fn encode_stroke(&self, stroke: &[(f32, f32)]) -> CrvResult<Vec<f32>> {
    // 1. 质心计算
    let (cx, cy) = stroke.iter().fold((0.0, 0.0), |(sx, sy), &(x, y)| (sx + x, sy + y));
    features[0] = cx / n;
    features[1] = cy / n;

    // 2. Bounding box 和宽高比
    let width = (max_x - min_x).max(1e-6);
    let height = (max_y - min_y).max(1e-6);
    features[2] = width / height;

    // 3. 路径长度
    for i in 1..stroke.len() {
        let dx = stroke[i].0 - stroke[i-1].0;
        let dy = stroke[i].1 - stroke[i-1].1;
        path_length += (dx*dx + dy*dy).sqrt();
    }
    features[3] = path_length / (width + height).max(1e-6);

    // 4. 角度分布 (8 bins)
    for i in 1..stroke.len()-1 {
        let angle = dy1.atan2(dx1) - dy2.atan2(dx2);
        let bin = ((angle + π) / (2π) * 8) as usize;
        features[4 + bin] += 1.0 / (stroke.len() - 2) as f32;
    }

    // 5. 曲率统计
    let cross = dx1 * dy2 - dy1 * dx2;  // 叉积
    let curvature = cross / (ds1 * ds2);
}
```

#### Möbius 加法应用

```rust
let combined = mobius_add(&stroke_features, prototype, self.curvature);
```

**意义**: 将笔画特征与 gestalt 分类信息融合，结果位于双曲空间中靠近原型的位置。

### 外部依赖

```rust
use ruvector_attention::hyperbolic::{
    exp_map, frechet_mean, log_map, mobius_add, poincare_distance, project_to_ball,
};
```

| 函数 | 来源 | 用途 |
|------|------|------|
| `mobius_add` | ruvector-attention | 双曲向量加法 |
| `poincare_distance` | ruvector-attention | 双曲距离计算 |
| `project_to_ball` | ruvector-attention | 投影到单位球 |
| `frechet_mean` | ruvector-attention | 双曲均值计算 |
| `exp_map` / `log_map` | ruvector-attention | 切空间映射 |

---

## 关键代码路径与文件引用

### 调用链

```
CrvSessionManager::add_stage_i (session.rs:119)
└── StageIEncoder::encode (stage_i.rs:185)
    ├── StageIEncoder::encode_stroke (stage_i.rs:87)
    │   ├── 质心计算
    │   ├── 宽高比
    │   ├── 路径长度
    │   ├── 角度分布
    │   └── 曲率统计
    └── mobius_add (ruvector-attention)
        └── project_to_ball
```

### 测试覆盖

| 测试 | 目的 | 验证点 |
|------|------|--------|
| test_encoder_creation | 构造器 | 维度、原型数量 |
| test_stroke_encoding | 笔画编码 | 输出维度、球内约束 |
| test_full_encode | 完整编码 | StageIData → 嵌入 |
| test_classification | 分类 | 原型 → 正确分类 |
| test_distance_symmetry | 距离对称性 | d(a,b) = d(b,a) |
| test_tangent_roundtrip | 切空间映射 | exp(log(x)) ≈ x |

---

## 依赖与外部交互

### 输入类型 (来自 types.rs)

```rust
pub struct StageIData {
    pub stroke: Vec<(f32, f32)>,           // 笔画轨迹
    pub spontaneous_descriptor: String,    // 自发描述词
    pub classification: GestaltType,       // gestalt 分类
    pub confidence: f32,                   // 置信度 0-1
}

pub enum GestaltType {
    Manmade, Natural, Movement, Energy, Water, Land,
}
```

### 错误类型 (来自 error.rs)

- `EmptyInput`: 空笔画
- `DimensionMismatch`: 嵌入维度不匹配

---

## 风险、边界与改进建议

### 当前风险

1. **曲率固定**: `curvature = 1.0` 是经验值，可能不适合所有数据分布
2. **原型静态**: 原型在初始化后固定，无法从数据中学习优化
3. **笔画简化**: 只使用单笔划，复杂 ideogram 可能有多笔划
4. **角度量化**: 8-bin 角度直方图可能丢失精细方向信息

### 边界情况

| 场景 | 行为 | 评估 |
|------|------|------|
| 单点笔画 | 返回错误 (EmptyInput) | ✅ 合理 |
| 两点笔画 | 角度/曲率特征为 0 | ⚠️ 信息不足 |
| 置信度 = 0 | 结果 ≈ stroke_features[0] | ⚠️ 可能不是预期行为 |
| 置信度 = 1 | 结果 ≈ Möbius 加法结果 | ✅ |
| 高维配置 | 角度 bin 限制为 8 | ⚠️ 高维时特征稀疏 |

### 数值稳定性

```rust
// 多处使用 epsilon 防止除零
let width = (max_x - min_x).max(1e-6);
let norm: f32 = features.iter().map(|x| x * x).sum::<f32>().sqrt();
if norm > 1e-6 { ... }
```

### 改进建议

1. **自适应曲率**:
   ```rust
   pub fn estimate_curvature(&self, samples: &[StageIData]) -> f32 {
       // 基于数据分布估计最优曲率
   }
   ```

2. **可学习原型**:
   ```rust
   pub fn update_prototypes(&mut self, labeled_data: &[(StageIData, GestaltType)]) {
       // 使用监督学习优化原型位置
   }
   ```

3. **多笔划支持**:
   ```rust
   pub struct StageIData {
       pub strokes: Vec<Vec<(f32, f32)>>,  // 多笔划
       // ...
   }
   ```

4. **更丰富的特征**:
   - 傅里叶描述子
   - 形状上下文 (Shape Context)
   - Zernike 矩

5. **动态角度 bin**:
   ```rust
   let num_angle_bins = (self.dim / 4).min(32).max(4);
   ```

6. **添加可视化**:
   ```rust
   #[cfg(feature = "viz")]
   pub fn visualize_embedding(&self, embedding: &[f32]) -> Vec<u8> {
       // 生成 Poincaré Ball 投影图
   }
   ```

7. **增量学习**:
   ```rust
   pub fn online_update(&mut self, data: &StageIData, learning_rate: f32) {
       // 在线更新原型位置
   }
   ```

8. **不确定性量化**:
   ```rust
   pub fn encode_with_uncertainty(&self, data: &StageIData) -> (Vec<f32>, Vec<f32>) {
       // 返回 (embedding, uncertainty)
   }
   ```
