# layout.rs 研究报告

## 场景与职责

`layout.rs` 是 `ruv-neural-viz` crate 的图布局算法模块，负责计算脑网络节点的空间位置。主要应用场景包括：

1. **3D 可视化**：为 WebGL/Three.js 等 3D 渲染器提供节点坐标
2. **2D 投影**：生成网络图的平面布局用于论文插图
3. **解剖对齐**：基于 MNI 标准空间的解剖学精确布局
4. **动画插值**：为时序数据提供连续帧之间的位置基准
5. **力导向模拟**：展示网络社区结构和连接模式

## 功能点目的

### 1. 力导向布局 (`ForceDirectedLayout`)

实现 Fruchterman-Reingold 算法的 3D 扩展：
- **斥力**：所有节点对之间相互排斥（模拟电荷）
- **引力**：边连接的节点相互吸引（模拟弹簧）
- **阻尼**：速度衰减防止振荡
- **迭代优化**：多轮迭代达到平衡状态

### 2. 解剖布局 (`AnatomicalLayout`)

基于标准脑空间的精确解剖定位：
- 使用 MNI (Montreal Neurological Institute) 坐标系
- 从脑区分割 (Parcellation) 提取质心坐标
- 保持左右半球、脑叶的空间关系

### 3. 圆形布局 (`circular_layout`)

简单的 2D 圆形分布：
- 节点均匀分布在单位圆上
- 适合快速预览和小型网络
- 作为解剖布局的 fallback

## 具体技术实现

### 1. 力导向布局算法

```rust
#[derive(Debug, Clone)]
pub struct ForceDirectedLayout {
    pub iterations: usize,      // 迭代次数 (默认: 100)
    pub repulsion: f64,         // 斥力常数 (默认: 1000.0)
    pub attraction: f64,        // 引力常数 (默认: 0.01)
    pub damping: f64,           // 阻尼系数 (默认: 0.95)
}
```

**核心算法流程**：

```rust
pub fn compute(&self, graph: &BrainGraph) -> Vec<[f64; 3]> {
    let n = graph.num_nodes;
    if n == 0 { return Vec::new(); }
    
    // 1. 初始化：3D 网格布局
    let mut positions: Vec<[f64; 3]> = (0..n)
        .map(|i| {
            let fi = i as f64;
            let cols = (n as f64).sqrt().ceil() as usize;
            let cols_f = cols as f64;
            let x = (fi % cols_f) * 10.0;
            let y = ((fi / cols_f).floor()) * 10.0;
            let z = ((fi / (cols_f * cols_f)).floor()) * 10.0;
            [x, y, z]
        })
        .collect();
    
    let mut velocities = vec![[0.0_f64; 3]; n];
    
    // 2. 迭代优化
    for _iter in 0..self.iterations {
        let mut forces = vec![[0.0_f64; 3]; n];
        
        // 2.1 计算斥力（所有节点对）
        for i in 0..n {
            for j in (i + 1)..n {
                let dx = positions[i][0] - positions[j][0];
                let dy = positions[i][1] - positions[j][1];
                let dz = positions[i][2] - positions[j][2];
                let dist_sq = dx * dx + dy * dy + dz * dz;
                let dist = dist_sq.sqrt().max(0.01);  // 防止除零
                
                // 斥力与距离平方成反比
                let force = self.repulsion / dist_sq.max(0.01);
                let fx = force * dx / dist;
                let fy = force * dy / dist;
                let fz = force * dz / dist;
                
                forces[i][0] += fx; forces[i][1] += fy; forces[i][2] += fz;
                forces[j][0] -= fx; forces[j][1] -= fy; forces[j][2] -= fz;
            }
        }
        
        // 2.2 计算引力（沿边）
        for edge in &graph.edges {
            if edge.source >= n || edge.target >= n { continue; }
            let s = edge.source;
            let t = edge.target;
            let dx = positions[t][0] - positions[s][0];
            let dy = positions[t][1] - positions[s][1];
            let dz = positions[t][2] - positions[s][2];
            let dist = (dx * dx + dy * dy + dz * dz).sqrt().max(0.01);
            
            // 引力与距离和边权重成正比
            let force = self.attraction * edge.weight * dist;
            let fx = force * dx / dist;
            let fy = force * dy / dist;
            let fz = force * dz / dist;
            
            forces[s][0] += fx; forces[s][1] += fy; forces[s][2] += fz;
            forces[t][0] -= fx; forces[t][1] -= fy; forces[t][2] -= fz;
        }
        
        // 2.3 应用力和阻尼
        for i in 0..n {
            for d in 0..3 {
                velocities[i][d] = (velocities[i][d] + forces[i][d]) * self.damping;
                positions[i][d] += velocities[i][d];
            }
        }
    }
    
    positions
}
```

### 2. 解剖布局

```rust
pub struct AnatomicalLayout;

impl AnatomicalLayout {
    /// 从脑区分割的 MNI 质心计算位置
    pub fn compute(parcellation: &Parcellation) -> Vec<[f64; 3]> {
        parcellation.regions.iter()
            .map(|r| r.centroid)
            .collect()
    }
}
```

**数据结构依赖**：
```rust
// 来自 ruv-neural-core/src/brain.rs
pub struct Parcellation {
    pub atlas: Atlas,
    pub regions: Vec<BrainRegion>,
}

pub struct BrainRegion {
    pub id: usize,
    pub name: String,
    pub hemisphere: Hemisphere,
    pub lobe: Lobe,
    pub centroid: [f64; 3],  // MNI 坐标 (mm)
}
```

### 3. 圆形布局

```rust
pub fn circular_layout(num_nodes: usize) -> Vec<[f64; 2]> {
    if num_nodes == 0 {
        return Vec::new();
    }
    (0..num_nodes)
        .map(|i| {
            let angle = 2.0 * std::f64::consts::PI * (i as f64) / (num_nodes as f64);
            [angle.cos(), angle.sin()]  // 单位圆上的点
        })
        .collect()
}
```

**数学原理**：
- 节点 i 的角度: θ = 2π × i / N
- 坐标: (cos θ, sin θ)
- 所有点到原点距离为 1.0

## 关键代码路径与文件引用

### 外部依赖

| Crate | 模块 | 用途 |
|-------|------|------|
| `ruv-neural-core` | `graph::BrainGraph` | 输入图结构 |
| `ruv-neural-core` | `brain::Parcellation` | 解剖布局数据 |

### 数据结构引用

```rust
// 来自 ruv-neural-core/src/graph.rs
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    // ...
}

pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    // ...
}
```

### 调用关系

```
ForceDirectedLayout::compute()
  ├── BrainGraph::num_nodes
  ├── BrainGraph::edges.iter()
  │   ├── edge.source
  │   ├── edge.target
  │   └── edge.weight
  └── 内部: 位置/速度/力向量

AnatomicalLayout::compute()
  └── Parcellation::regions.iter()
      └── BrainRegion::centroid

circular_layout()
  └── 纯数学计算
```

### 被调用方

| 模块 | 路径 | 用途 |
|------|------|------|
| `animation.rs` | `AnimationFrames::from_graph_sequence()` | 动画帧布局计算 |

## 依赖与外部交互

### 输入接口

| 函数/方法 | 输入类型 | 说明 |
|-----------|----------|------|
| `ForceDirectedLayout::compute` | `&BrainGraph` | 图结构（节点数+边列表） |
| `AnatomicalLayout::compute` | `&Parcellation` | 脑区分割数据 |
| `circular_layout` | `usize` | 节点数量 |

### 输出格式

| 方法 | 输出类型 | 说明 |
|------|----------|------|
| `ForceDirectedLayout::compute` | `Vec<[f64; 3]>` | 3D 坐标数组，索引 = 节点 ID |
| `AnatomicalLayout::compute` | `Vec<[f64; 3]>` | MNI 3D 坐标 |
| `circular_layout` | `Vec<[f64; 2]>` | 2D 单位圆坐标 |

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `iterations` | 100 | 迭代次数，影响收敛质量 |
| `repulsion` | 1000.0 | 斥力强度，影响节点分散程度 |
| `attraction` | 0.01 | 引力强度，影响边紧缩程度 |
| `damping` | 0.95 | 阻尼系数，影响振荡衰减 |

### 测试覆盖

| 测试 | 验证内容 |
|------|----------|
| `force_directed_positions_within_bounds` | 坐标为有限值 |
| `force_directed_empty_graph` | 空图返回空向量 |
| `circular_layout_correct_count` | 输出数量匹配输入 |
| `circular_layout_on_unit_circle` | 点到原点距离为 1.0 |
| `circular_layout_empty` | 零节点返回空向量 |

## 风险、边界与改进建议

### 当前风险

1. **力导向参数固定**：默认参数可能不适合所有图规模
   ```rust
   // 当前：固定参数
   pub fn new() -> Self {
       Self {
           iterations: 100,
           repulsion: 1000.0,
           attraction: 0.01,
           damping: 0.95,
       }
   }
   ```

2. **无收敛检测**：固定迭代次数，可能未收敛或过度计算

3. **边界检查缺失**：`edge.source/target >= n` 时仅跳过，可能暗示数据问题

4. **温度调度缺失**：标准 FR 算法应有退火温度，当前实现缺少

5. **3D 投影问题**：力导向产生 3D 坐标，但某些可视化只需要 2D

### 边界条件

1. **空图**：返回空向量
2. **单边图**：斥力和引力作用于同一对节点
3. **完全图**：O(n²) 斥力计算可能成为瓶颈
4. **孤立节点**：仅受斥力影响，可能漂移到远处

### 改进建议

1. **自适应参数**
   ```rust
   pub fn for_graph_size(num_nodes: usize) -> Self {
       let area = (num_nodes as f64) * 100.0;
       Self {
           iterations: (num_nodes * 10).min(1000),
           repulsion: area.sqrt(),
           attraction: 0.01,
           damping: 0.95,
       }
   }
   ```

2. **收敛检测**
   ```rust
   pub fn compute_with_convergence(&self, graph: &BrainGraph, epsilon: f64) -> Vec<[f64; 3]> {
       for iter in 0..self.iterations {
           // ... 计算力 ...
           let max_displacement = /* 计算最大位移 */;
           if max_displacement < epsilon {
               break;  // 已收敛
           }
       }
   }
   ```

3. **Barnes-Hut 优化**
   ```rust
   // 对大型图使用近似算法，O(n²) -> O(n log n)
   pub fn compute_barnes_hut(&self, graph: &BrainGraph, theta: f64) -> Vec<[f64; 3]>;
   ```

4. **2D 投影布局**
   ```rust
   pub fn compute_2d(&self, graph: &BrainGraph) -> Vec<[f64; 2]> {
       let pos3d = self.compute(graph);
       pos3d.iter().map(|p| [p[0], p[1]]).collect()
   }
   ```

5. **布局质量评估**
   ```rust
   pub fn stress(&self, positions: &[[f64; 3]], graph: &BrainGraph) -> f64;
   pub fn edge_crossings(&self, positions: &[[f64; 2]], graph: &BrainGraph) -> usize;
   ```

6. **多布局策略**
   ```rust
   pub enum LayoutAlgorithm {
       ForceDirected(ForceDirectedLayout),
       Spectral,           // 谱布局
       MultidimensionalScaling,  // MDS
       SpringElectrical,   // 弹簧-电荷模型
   }
   ```

7. **增量布局**
   ```rust
   /// 基于上一帧位置进行增量更新，适合动画
   pub fn compute_incremental(
       &self,
       graph: &BrainGraph,
       initial_positions: &[[f64; 3]]
   ) -> Vec<[f64; 3]>;
   ```

8. **约束布局**
   ```rust
   /// 固定某些节点位置（如已知解剖位置）
   pub fn compute_with_pinned(
       &self,
       graph: &BrainGraph,
       pinned: &HashMap<usize, [f64; 3]>
   ) -> Vec<[f64; 3]>;
   ```
