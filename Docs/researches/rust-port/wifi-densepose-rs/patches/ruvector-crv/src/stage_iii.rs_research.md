# stage_iii.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/stage_iii.rs`
- **大小**: 9,384 bytes
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV Stage III (Dimensional Data) 编码器 - GNN 图拓扑

---

## 场景与职责

### 业务场景

CRV Stage III 是远程观察的第三阶段，观察者开始感知目标的**空间结构和几何关系**：

- **空间草图**: 绘制目标的空间布局（俯视图、侧视图等）
- **几何元素**: 点、线、矩形、圆形等基本形状
- **空间关系**: 上下、内外、相邻、包含等拓扑关系

**挑战**: 如何将空间草图转换为可计算的向量表示，同时保留拓扑和几何信息？

### 技术方案

使用 **GNN (Graph Neural Network)** 图神经网络：
- **节点**: 草图元素（几何形状）
- **边**: 空间关系（带权重）
- **消息传递**: 邻居信息聚合
- **图级表示**: 全局平均池化

### 核心职责

`StageIIIEncoder` 负责：
1. 将几何元素编码为节点特征向量
2. 将空间关系转换为边权重
3. 执行 GNN 消息传递
4. 聚合节点嵌入为图级嵌入

---

## 功能点目的

### 1. 几何元素类型

```rust
pub enum GeometricKind {
    Point,      // 0
    Line,       // 1
    Curve,      // 2
    Rectangle,  // 3
    Circle,     // 4
    Triangle,   // 5
    Polygon,    // 6
    Freeform,   // 7
}
```

### 2. 空间关系类型

```rust
pub enum SpatialRelationType {
    Adjacent,    // 相邻  → 权重 0.8
    Contains,    // 包含  → 权重 0.9
    Above,       // 上方  → 权重 0.6
    Below,       // 下方  → 权重 0.6
    Inside,      // 内部  → 权重 0.95
    Surrounding, // 环绕  → 权重 0.85
    Connected,   // 连接  → 权重 0.7
    Separated,   // 分离  → 权重 0.3
}
```

**权重设计原则**:
- 高权重 (0.9+): 强拓扑关系（包含、内部）
- 中权重 (0.7-0.85): 空间邻近关系
- 低权重 (0.3-0.6): 弱关系或方向关系

### 3. 节点特征编码

```rust
fn encode_element(&self, label: &str, kind: GeometricKind, position: (f32, f32), scale: Option<f32>) -> Vec<f32>
```

**特征布局**:

| 维度 | 内容 | 说明 |
|------|------|------|
| 0-7 | One-hot 几何类型 | kind 对应位为 1 |
| 8 | 位置 X | 归一化坐标 |
| 9 | 位置 Y | 归一化坐标 |
| 10 | 缩放比例 | 可选，默认 0 |
| 11+ | 标签哈希 | 字节值分散编码 |

**编码细节**:
```rust
// 几何类型 one-hot
features[kind_idx] = 1.0;

// 位置编码（假设已归一化到 [0,1]）
features[8] = position.0;
features[9] = position.1;

// 标签哈希（分散到剩余维度）
for (i, byte) in label.bytes().enumerate() {
    let idx = 11 + (i % (dim - 11));
    features[idx] += (byte as f32 / 255.0) * 0.5;
}
```

### 4. GNN 层配置

```rust
pub struct StageIIIEncoder {
    dim: usize,
    gnn_layer: RuvectorLayer,  // 单层 GNN
}

// 初始化
let gnn_layer = RuvectorLayer::new(dim, dim, 1, 0.0)
    .expect("valid GNN layer config");
```

**配置参数**:
- 输入维度: dim
- 输出维度: dim
- 注意力头数: 1
- Dropout: 0.0

### 5. 消息传递流程

```rust
pub fn encode(&self, data: &StageIIIData) -> CrvResult<Vec<f32>>
```

**算法步骤**:

1. **构建标签映射**:
   ```rust
   let label_to_idx: HashMap<&str, usize> = data.sketch_elements
       .iter()
       .enumerate()
       .map(|(i, elem)| (elem.label.as_str(), i))
       .collect();
   ```

2. **编码所有节点**:
   ```rust
   let node_features: Vec<Vec<f32>> = data.sketch_elements
       .iter()
       .map(|elem| self.encode_element(...))
       .collect();
   ```

3. **消息传递**（对每个节点）:
   ```rust
   for (node_idx, node_feat) in node_features.iter().enumerate() {
       // 收集邻居
       let mut neighbor_feats = Vec::new();
       let mut edge_weights = Vec::new();
       
       for rel in &data.relationships {
           if rel.from == label || rel.to == label {
               neighbor_feats.push(node_features[neighbor_idx].clone());
               edge_weights.push(relationship_weight(rel.relation) * rel.strength);
           }
       }
       
       // GNN 前向
       aggregated[node_idx] = self.gnn_layer.forward(
           node_feat, &neighbor_feats, &edge_weights
       );
   }
   ```

4. **全局平均池化**:
   ```rust
   let mut graph_embedding = vec![0.0f32; dim];
   for node_emb in &aggregated {
       for (i, &v) in node_emb.iter().enumerate() {
           graph_embedding[i] += v;
       }
   }
   for v in &mut graph_embedding {
       *v /= n as f32;
   }
   ```

---

## 具体技术实现

### 数据结构

```rust
// 输入数据 (types.rs)
pub struct StageIIIData {
    pub sketch_elements: Vec<SketchElement>,
    pub relationships: Vec<SpatialRelationship>,
}

pub struct SketchElement {
    pub label: String,           // 唯一标识
    pub kind: GeometricKind,     // 几何类型
    pub position: (f32, f32),    // 2D 位置
    pub scale: Option<f32>,      // 可选缩放
}

pub struct SpatialRelationship {
    pub from: String,            // 源元素标签
    pub to: String,              // 目标元素标签
    pub relation: SpatialRelationType,
    pub strength: f32,           // 关系强度 0-1
}
```

### 边权重计算

```rust
fn relationship_weight(relation: SpatialRelationType) -> f32 {
    match relation {
        SpatialRelationType::Adjacent => 0.8,
        SpatialRelationType::Contains => 0.9,
        SpatialRelationType::Above => 0.6,
        SpatialRelationType::Below => 0.6,
        SpatialRelationType::Inside => 0.95,
        SpatialRelationType::Surrounding => 0.85,
        SpatialRelationType::Connected => 0.7,
        SpatialRelationType::Separated => 0.3,
    }
}
```

**最终边权重**: `relationship_weight * strength`

### GNN 层调用

```rust
aggregated[node_idx] = self.gnn_layer.forward(
    node_feat,      // 当前节点特征
    &neighbor_feats, // 邻居节点特征列表
    &edge_weights,   // 对应边权重
);
```

### 相似度计算

```rust
pub fn similarity(&self, a: &[f32], b: &[f32]) -> f32 {
    cosine_similarity(a, b)  // 来自 ruvector_gnn
}
```

---

## 关键代码路径与文件引用

### 调用链

```
CrvSessionManager::add_stage_iii (session.rs:141)
└── StageIIIEncoder::encode (stage_iii.rs:112)
    ├── StageIIIEncoder::encode_element (stage_iii.rs:41)
    │   ├── 几何类型 one-hot
    │   ├── 位置编码
    │   └── 标签哈希
    ├── StageIIIEncoder::relationship_weight (stage_iii.rs:94)
    └── RuvectorLayer::forward (ruvector-gnn)
        └── GNN 消息传递
```

### 外部依赖

```rust
use ruvector_gnn::layer::RuvectorLayer;
use ruvector_gnn::search::cosine_similarity;
```

| 类型 | 来源 | 用途 |
|------|------|------|
| `RuvectorLayer` | ruvector-gnn | 图神经网络层 |
| `cosine_similarity` | ruvector-gnn | 嵌入相似度计算 |

### 测试覆盖

| 测试 | 目的 | 验证点 |
|------|------|--------|
| test_encoder_creation | 构造器 | GNN 层初始化 |
| test_element_encoding | 节点编码 | 特征维度、类型编码 |
| test_full_encode | 完整编码 | 图级嵌入生成 |
| test_empty_elements | 空输入 | 错误处理 |

**测试数据示例**:
```rust
let data = StageIIIData {
    sketch_elements: vec![
        SketchElement { label: "tower", kind: Rectangle, position: (0.5, 0.8), scale: Some(3.0) },
        SketchElement { label: "base", kind: Rectangle, position: (0.5, 0.2), scale: Some(5.0) },
        SketchElement { label: "path", kind: Line, position: (0.3, 0.1), scale: None },
    ],
    relationships: vec![
        SpatialRelationship { from: "tower", to: "base", relation: Above, strength: 0.9 },
        SpatialRelationship { from: "path", to: "base", relation: Adjacent, strength: 0.7 },
    ],
};
```

---

## 依赖与外部交互

### 输入数据流

```
用户输入 → StageIIIData
    ├── sketch_elements[] → encode_element() → node_features[]
    └── relationships[] → relationship_weight() → edge_weights[]
                              ↓
                         RuvectorLayer::forward()
                              ↓
                      graph_embedding (dim 维)
```

### 错误处理

| 错误类型 | 触发条件 | 来源 |
|----------|----------|------|
| `EmptyInput` | sketch_elements 为空 | 本地检查 |
| GNN 错误 | 层初始化失败 | `RuvectorLayer::new` (使用 `expect`) |

---

## 风险、边界与改进建议

### 当前风险

1. **单层 GNN 限制**: 仅使用一层，捕获的邻居范围有限（1-hop）
2. **无向图假设**: 关系处理为无向（from/to 都处理），丢失方向信息
3. **位置归一化依赖**: 假设输入位置已归一化到 [0,1]，无验证
4. **GNN 初始化 panic**: `RuvectorLayer::new` 失败时使用 `expect`，可能崩溃

### 边界情况

| 场景 | 行为 | 评估 |
|------|------|------|
| 空元素列表 | 返回 `EmptyInput` 错误 | ✅ 合理 |
| 孤立节点（无关系） | 邻居列表为空，GNN 退化为恒等映射 | ⚠️ 信息损失 |
| 自环关系 | 未特殊处理，可能重复计算 | ⚠️ 未定义行为 |
| 重复标签 | 后出现的覆盖先出现的 | ⚠️ 静默数据丢失 |
| 维度 < 11 | 标签哈希维度为 0，仅保留类型+位置 | ⚠️ 功能降级 |
| 关系指向不存在的标签 | 忽略该关系 | ⚠️ 静默忽略 |

### 数值稳定性

**L2 归一化**:
```rust
let norm: f32 = features.iter().map(|x| x * x).sum::<f32>().sqrt();
if norm > 1e-6 {
    for f in &mut features { *f /= norm; }
}
```

### 改进建议

1. **多层 GNN**:
   ```rust
   pub struct StageIIIEncoder {
       gnn_layers: Vec<RuvectorLayer>,  // 2-3 层
       // ...
   }
   ```

2. **有向边支持**:
   ```rust
   // 区分 from→to 和 to→from 的不同权重
   let weight_out = relationship_weight(rel.relation);
   let weight_in = relationship_weight(inverse_relation(rel.relation));
   ```

3. **位置验证**:
   ```rust
   fn validate_position(pos: (f32, f32)) -> Result<(), CrvError> {
       if pos.0 < 0.0 || pos.0 > 1.0 || pos.1 < 0.0 || pos.1 > 1.0 {
           return Err(CrvError::InvalidInput("Position out of [0,1] range"));
       }
       Ok(())
   }
   ```

4. **图注意力网络 (GAT)**:
   ```rust
   // 替换 RuvectorLayer 为 GAT 层
   use ruvector_gnn::gat::GATLayer;
   ```

5. **层次化池化**:
   ```rust
   // 使用 DiffPool 或其他层次化池化方法
   pub fn encode_hierarchical(&self, data: &StageIIIData) -> Vec<Vec<f32>> {
       // 返回多尺度图嵌入
   }
   ```

6. **拓扑特征增强**:
   ```rust
   fn encode_element_with_topology(&self, elem: &SketchElement, graph: &Graph) -> Vec<f32> {
       // 添加度中心性、聚类系数等拓扑特征
   }
   ```

7. **错误处理改进**:
   ```rust
   // 替换 expect 为 proper error handling
   let gnn_layer = RuvectorLayer::new(dim, dim, 1, 0.0)
       .map_err(|e| CrvError::GnnInitializationError(e.to_string()))?;
   ```

8. **批量处理**:
   ```rust
   pub fn encode_batch(&self, batch: &[StageIIIData]) -> Vec<CrvResult<Vec<f32>>> {
       // 并行处理多个草图
   }
   ```

9. **图同构检测**:
   ```rust
   pub fn graph_similarity(&self, a: &StageIIIData, b: &StageIIIData) -> f32 {
       // 使用 WL 测试或图神经网络检测图同构
   }
   ```

10. **可视化支持**:
    ```rust
    #[cfg(feature = "viz")]
    pub fn visualize_graph(&self, data: &StageIIIData) -> Vec<u8> {
        // 生成图可视化（PNG/SVG）
    }
    ```
