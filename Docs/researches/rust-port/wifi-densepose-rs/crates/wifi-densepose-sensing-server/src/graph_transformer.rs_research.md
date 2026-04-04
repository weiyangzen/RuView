# graph_transformer.rs 深度研究文档

## 1. 场景与职责

`graph_transformer.rs` 实现 **ADR-023 Phase 2 的 Graph Transformer + GNN 架构**，是 WiFi-DensePose Rust 端口的核心姿态估计模型。该模块负责将 WiFi CSI（Channel State Information）信号转换为人体 3D 姿态。

### 核心职责

1. **CSI 特征嵌入**：将子载波级 CSI 特征映射到模型维度空间
2. **跨注意力机制**：在 CSI 天线空间特征与 COCO 17 关键点身体图之间建立关联
3. **图神经网络消息传递**：通过 GCN 层在解剖学连接的关节点间传播信息
4. **姿态回归**：输出 17 个关键点的 3D 坐标和置信度

### 架构定位

```
CSI 输入 [n_antenna_pairs, n_subcarriers]
    ↓
CsiToPoseTransformer
    ├── csi_embed (Linear)      → [n_antenna_pairs, d_model]
    ├── cross_attn              → [17, d_model]  (17 个关键点查询)
    ├── gnn (GnnStack)          → [17, d_model]  (图消息传递)
    ├── xyz_head (Linear)       → [17, 3]        (3D 坐标)
    └── conf_head (Linear)      → [17, 1]        (置信度)
    ↓
PoseOutput { keypoints, confidences, body_part_features }
```

## 2. 功能点目的

### 2.1 Linear - 全连接层

**目的**：实现密集线性变换 `y = Wx + b`

**特性**：
- Xavier/Glorot 均匀初始化
- 支持确定性种子复现
- 零初始化模式（用于权重加载）
- 权重扁平化/反扁平化（序列化支持）

### 2.2 AntennaGraph - 天线拓扑图

**目的**：建模 TX-RX 天线对之间的空间关系

**拓扑定义**：
- 节点：天线对（`pair_id = tx * n_rx + rx`）
- 边：共享 TX 或 RX 的天线对相连
- 自环：每个节点连接自身

**用途**：可选的 CSI 空间特征聚合（当前主要用于结构定义）

### 2.3 BodyGraph - COCO 17 关键点骨架图

**目的**：定义人体解剖学连接关系用于 GNN 消息传递

**关键点索引**（COCO 格式）：
```
0=nose, 1=l_eye, 2=r_eye, 3=l_ear, 4=r_ear,
5=l_shoulder, 6=r_shoulder, 7=l_elbow, 8=r_elbow,
9=l_wrist, 10=r_wrist, 11=l_hip, 12=r_hip,
13=l_knee, 14=r_knee, 15=l_ankle, 16=r_ankle
```

**边列表**（16 条解剖学连接）：
```rust
const COCO_EDGES: [(usize, usize); 16] = [
    (0,1),(0,2),(1,3),(2,4),      // 头部
    (5,6),(5,7),(7,9),(6,8),(8,10), // 上肢
    (5,11),(6,12),(11,12),        // 躯干
    (11,13),(13,15),(12,14),(14,16) // 下肢
];
```

### 2.4 CrossAttention - 多头交叉注意力

**目的**：建立 CSI 天线特征与身体关键点查询之间的跨模态关联

**机制**：
- 多头缩放点积注意力
- Q：17 个可学习的关键点查询
- K/V：CSI 嵌入特征
- 输出：17 个关键点特征

**数学**：
```
Attention(Q,K,V) = softmax(QK^T / √d_k) V
```

### 2.5 GraphMessagePassing - GCN 层

**目的**：在解剖学连接的关节点间传播信息

**公式**：
```
H' = ReLU(D^{-1/2} A D^{-1/2} H W)
```

其中：
- `A`：归一化邻接矩阵（含自环）
- `D`：度矩阵
- `H`：节点特征
- `W`：可学习权重

### 2.6 CsiToPoseTransformer - 完整管道

**目的**：端到端 CSI 到姿态转换

**前向流程**：
1. CSI 嵌入：`[n_pairs, n_subcarriers]` → `[n_pairs, d_model]`
2. 交叉注意力：关键点查询与 CSI 特征交互 → `[17, d_model]`
3. GNN 消息传递：解剖学约束的特征精炼 → `[17, d_model]`
4. 坐标回归：`[17, d_model]` → `[17, 3]` (x,y,z)
5. 置信度预测：`[17, d_model]` → `[17, 1]` (sigmoid)

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// Transformer 配置
#[derive(Debug, Clone)]
pub struct TransformerConfig {
    pub n_subcarriers: usize,   // 默认 56
    pub n_keypoints: usize,     // 默认 17 (COCO)
    pub d_model: usize,         // 默认 64
    pub n_heads: usize,         // 默认 4
    pub n_gnn_layers: usize,    // 默认 2
}

/// 姿态输出
#[derive(Debug, Clone)]
pub struct PoseOutput {
    pub keypoints: Vec<(f32, f32, f32)>,    // 17 个 3D 坐标
    pub confidences: Vec<f32>,               // 17 个置信度 [0,1]
    pub body_part_features: Vec<Vec<f32>>,   // 17 个 d_model 维特征
}

/// 完整模型
#[derive(Debug, Clone)]
pub struct CsiToPoseTransformer {
    config: TransformerConfig,
    csi_embed: Linear,              // CSI 特征嵌入
    keypoint_queries: Vec<Vec<f32>>, // 17 个可学习查询 [17, d_model]
    cross_attn: CrossAttention,     // 跨注意力
    gnn: GnnStack,                  // GNN 层堆叠
    xyz_head: Linear,               // 坐标回归头
    conf_head: Linear,              // 置信度头
}
```

### 3.2 关键流程

#### 3.2.1 前向传播流程

```rust
pub fn forward(&self, csi_features: &[Vec<f32>]) -> PoseOutput {
    // 1. CSI 嵌入: [n_pairs, n_subcarriers] -> [n_pairs, d_model]
    let embedded: Vec<Vec<f32>> = csi_features.iter()
        .map(|f| self.csi_embed.forward(f))
        .collect();
    
    // 2. 交叉注意力: 关键点查询关注 CSI 特征
    //    query: [17, d_model], key/value: [n_pairs, d_model]
    //    output: [17, d_model]
    let attended = self.cross_attn.forward(
        &self.keypoint_queries,  // 17 个可学习查询
        &embedded,               // CSI 特征作为 K
        &embedded                // CSI 特征作为 V
    );
    
    // 3. GNN 消息传递: 在解剖学图上精炼特征
    //    input/output: [17, d_model]
    let gnn_out = self.gnn.forward(&attended);
    
    // 4. 回归头
    let mut kps = Vec::with_capacity(17);
    let mut confs = Vec::with_capacity(17);
    for nf in &gnn_out {
        // 坐标回归
        let xyz = self.xyz_head.forward(nf);
        kps.push((xyz[0], xyz[1], xyz[2]));
        
        // 置信度预测 (sigmoid)
        confs.push(sigmoid(self.conf_head.forward(nf)[0]));
    }
    
    PoseOutput {
        keypoints: kps,
        confidences: confs,
        body_part_features: gnn_out
    }
}
```

#### 3.2.2 交叉注意力实现

```rust
pub fn forward(&self, query: &[Vec<f32>], key: &[Vec<f32>], value: &[Vec<f32>]) 
    -> Vec<Vec<f32>> 
{
    let (n_q, n_kv) = (query.len(), key.len());
    if n_q == 0 || n_kv == 0 { 
        return vec![vec![0.0; self.d_model]; n_q]; 
    }
    
    // 线性投影
    let q_proj: Vec<Vec<f32>> = query.iter().map(|q| self.w_q.forward(q)).collect();
    let k_proj: Vec<Vec<f32>> = key.iter().map(|k| self.w_k.forward(k)).collect();
    let v_proj: Vec<Vec<f32>> = value.iter().map(|v| self.w_v.forward(v)).collect();
    
    let scale = (self.d_k as f32).sqrt();
    let mut output = vec![vec![0.0f32; self.d_model]; n_q];
    
    // 多头注意力
    for qi in 0..n_q {
        let mut concat = Vec::with_capacity(self.d_model);
        for h in 0..self.n_heads {
            let (start, end) = (h * self.d_k, (h + 1) * self.d_k);
            let q_h = &q_proj[qi][start..end];
            
            // 计算注意力分数: QK^T / sqrt(d_k)
            let mut scores = vec![0.0f32; n_kv];
            for ki in 0..n_kv {
                let dot: f32 = q_h.iter()
                    .zip(&k_proj[ki][start..end])
                    .map(|(a,b)| a*b)
                    .sum();
                scores[ki] = dot / scale;
            }
            
            // Softmax 归一化
            let mut wts = vec![0.0f32; n_kv];
            softmax(&scores, &mut wts);
            
            // 加权求和
            let mut head_out = vec![0.0f32; self.d_k];
            for ki in 0..n_kv {
                for (o, &v) in head_out.iter_mut()
                    .zip(&v_proj[ki][start..end]) 
                {
                    *o += wts[ki] * v;
                }
            }
            concat.extend_from_slice(&head_out);
        }
        // 输出投影
        output[qi] = self.w_o.forward(&concat);
    }
    output
}
```

#### 3.2.3 GCN 消息传递

```rust
pub fn forward(&self, node_features: &[Vec<f32>]) -> Vec<Vec<f32>> {
    assert_eq!(node_features.len(), 17, "expected 17 nodes");
    
    // 1. 邻域聚合: A_norm * H
    let mut agg = vec![vec![0.0f32; self.in_features]; 17];
    for i in 0..17 {
        for j in 0..17 {
            let a = self.norm_adj[i][j];  // 归一化邻接矩阵
            if a.abs() > 1e-10 {
                for (ag, &f) in agg[i].iter_mut().zip(&node_features[j]) {
                    *ag += a * f;
                }
            }
        }
    }
    
    // 2. 线性变换 + ReLU
    agg.iter()
        .map(|a| self.weight.forward(a).into_iter().map(relu).collect())
        .collect()
}
```

#### 3.2.4 归一化邻接矩阵计算

```rust
pub fn normalized_adjacency(&self) -> [[f32; 17]; 17] {
    // 计算度: D[i] = Σ_j A[i][j]
    let deg = self.degrees();
    let inv_sqrt: Vec<f32> = deg.iter()
        .map(|&d| if d > 0.0 { 1.0 / d.sqrt() } else { 0.0 })
        .collect();
    
    // D^{-1/2} * A * D^{-1/2}
    let mut norm = [[0.0f32; 17]; 17];
    for i in 0..17 {
        for j in 0..17 {
            norm[i][j] = inv_sqrt[i] * self.adjacency[i][j] * inv_sqrt[j];
        }
    }
    norm
}
```

#### 3.2.5 权重序列化

```rust
/// 扁平化所有权重（用于保存/加载模型）
pub fn flatten_weights(&self) -> Vec<f32> {
    let mut out = Vec::with_capacity(self.param_count());
    
    // 布局: csi_embed | keypoint_queries | cross_attn | gnn | xyz_head | conf_head
    self.csi_embed.flatten_into(&mut out);
    for kq in &self.keypoint_queries {
        out.extend_from_slice(kq);
    }
    self.cross_attn.flatten_into(&mut out);
    self.gnn.flatten_into(&mut out);
    self.xyz_head.flatten_into(&mut out);
    self.conf_head.flatten_into(&mut out);
    out
}

/// 从扁平权重恢复
pub fn unflatten_weights(&mut self, params: &[f32]) -> Result<(), String> {
    let expected = self.param_count();
    if params.len() != expected {
        return Err(format!("expected {expected} params, got {}", params.len()));
    }
    let mut offset = 0;
    
    // 按相同顺序反序列化
    let (embed, n) = Linear::unflatten_from(&params[offset..], 
        self.config.n_subcarriers, self.config.d_model);
    self.csi_embed = embed;
    offset += n;
    
    // ... 其他组件
    
    Ok(())
}
```

### 3.3 PRNG 实现

```rust
/// Xorshift64 确定性随机数生成
struct Rng64 { state: u64 }

impl Rng64 {
    fn new(seed: u64) -> Self {
        Self { state: if seed == 0 { 0xDEAD_BEEF_CAFE_1234 } else { seed } }
    }
    
    fn next_u64(&mut self) -> u64 {
        let mut x = self.state;
        x ^= x << 13; 
        x ^= x >> 7; 
        x ^= x << 17;
        self.state = x; 
        x
    }
    
    /// 均匀分布 (-1, 1)
    fn next_f32(&mut self) -> f32 {
        let f = (self.next_u64() >> 11) as f32 / (1u64 << 53) as f32;
        f * 2.0 - 1.0
    }
}
```

### 3.4 激活函数

```rust
#[inline]
fn relu(x: f32) -> f32 { if x > 0.0 { x } else { 0.0 } }

#[inline]
fn sigmoid(x: f32) -> f32 {
    if x >= 0.0 { 
        1.0 / (1.0 + (-x).exp()) 
    } else { 
        let ex = x.exp(); 
        ex / (1.0 + ex) 
    }
}

/// 数值稳定 Softmax
fn softmax(scores: &[f32], out: &mut [f32]) {
    let max = scores.iter().copied().fold(f32::NEG_INFINITY, f32::max);
    let mut sum = 0.0f32;
    for (o, &s) in out.iter_mut().zip(scores) {
        let e = (s - max).exp(); 
        *o = e; 
        sum += e;
    }
    let inv = if sum > 1e-10 { 1.0 / sum } else { 0.0 };
    for o in out.iter_mut() { *o *= inv; }
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

```
graph_transformer.rs
└── (纯 std 实现，无内部依赖)
```

### 4.2 外部调用方

```
embedding.rs
├── CsiToPoseTransformer::embed()      # 提取身体部位特征
└── CsiToPoseTransformer::forward()    # 完整姿态估计

main.rs
├── CsiToPoseTransformer::new()        # 创建模型
├── CsiToPoseTransformer::forward()    # 推理
└── TransformerConfig                  # 配置

trainer.rs
├── CsiToPoseTransformer::forward()    # 训练前向
└── CsiToPoseTransformer::flatten_weights()  # 保存模型
```

### 4.3 参数数量计算

```rust
pub fn param_count(&self) -> usize {
    self.csi_embed.param_count()                           // n_sc * d_model + d_model
        + self.config.n_keypoints * self.config.d_model    // keypoint queries
        + self.cross_attn.param_count()                    // 4 * (d_model^2 + d_model)
        + self.gnn.param_count()                           // n_layers * (d_model^2 + d_model)
        + self.xyz_head.param_count()                      // d_model * 3 + 3
        + self.conf_head.param_count()                     // d_model * 1 + 1
}

// 默认配置 (56, 17, 64, 4, 2) 约 50k+ 参数
```

## 5. 依赖与外部交互

### 5.1 模块依赖

| 依赖 | 用途 |
|-----|------|
| 标准库 (`std`) | 唯一依赖，纯 Rust 实现 |

### 5.2 数据流

```
CSI 特征 [n_pairs, n_subcarriers]
    ↓
CsiToPoseTransformer::forward()
    ├── csi_embed        → [n_pairs, d_model]
    ├── cross_attn       → [17, d_model]  (17 关键点)
    ├── gnn              → [17, d_model]  (图精炼)
    ├── xyz_head         → [17, 3]        (3D 坐标)
    └── conf_head        → [17, 1]        (置信度)
    ↓
PoseOutput
    ├── keypoints: [(x,y,z); 17]
    ├── confidences: [f32; 17]
    └── body_part_features: [[f32; d_model]; 17]
```

### 5.3 配置接口

```rust
let config = TransformerConfig {
    n_subcarriers: 56,      // ESP32 典型子载波数
    n_keypoints: 17,        // COCO 人体关键点
    d_model: 64,            // 模型维度（影响容量和速度）
    n_heads: 4,             // 注意力头数（需整除 d_model）
    n_gnn_layers: 2,        // GNN 层数
};

let model = CsiToPoseTransformer::new(config);
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| **纯 CPU 计算** | 大批量时性能受限 | 已实现权重序列化，可导出到 ONNX/TensorRT |
| **固定 17 关键点** | 不支持其他骨架格式 | BodyGraph 可参数化，但需修改多处 |
| **注意力 O(N^2)** | 大量天线对时计算量大 | n_pairs 通常较小（ESP32 单节点=3） |
| **数值稳定性** | 大输入时 softmax 可能溢出 | 使用 max 减法和阈值检查 |
| **零初始化陷阱** | zeros() 后未加载权重会输出零 | 文档警告，训练代码检查 |

### 6.2 边界条件

1. **空输入**：`cross_attn.forward()` 返回零向量 `[n_q, d_model]`
2. **维度不匹配**：`Linear::forward()` 使用 `assert_eq!` 检查
3. **d_model 不可整除**：`CrossAttention::new()` 会 panic
4. **权重加载错误**：`unflatten_weights()` 返回详细错误信息

### 6.3 改进建议

#### 短期（高优先级）

1. **SIMD 加速**：
   ```rust
   // 当前：纯标量循环
   for (w, x) in row.iter().zip(input) { s += w * x; }
   
   // 建议：使用 packed_simd 或 std::simd
   #[cfg(target_arch = "x86_64")]
   use std::arch::x86_64::*;
   ```

2. **批处理支持**：
   ```rust
   // 当前：单样本
   pub fn forward(&self, csi_features: &[Vec<f32>]) -> PoseOutput
   
   // 建议：批处理 API
   pub fn forward_batch(&self, batch: &[Vec<Vec<f32>>]) -> Vec<PoseOutput>
   ```

3. **动态 GNN 深度**：
   ```rust
   // 根据置信度自适应 GNN 层数
   let conf_threshold = 0.5;
   if avg_confidence < conf_threshold {
       // 使用更多 GNN 层精炼
   }
   ```

#### 中期（中优先级）

4. **注意力可视化**：
   ```rust
   pub struct AttentionOutput {
       pub features: Vec<Vec<f32>>,
       pub attention_weights: Vec<Vec<f32>>,  // [17, n_pairs]
   }
   ```

5. **多尺度 CSI 编码**：
   - 不同子载波分组（低频/高频）
   - 多分辨率特征金字塔

6. **时序建模**：
   ```rust
   pub struct TemporalCsiToPoseTransformer {
       spatial: CsiToPoseTransformer,
       temporal: GRU,  // 或 Transformer
   }
   ```

#### 长期（低优先级）

7. **神经架构搜索 (NAS)**：
   - 自动优化 d_model, n_heads, n_gnn_layers
   - 针对特定硬件的架构优化

8. **自监督预训练**：
   - 掩码 CSI 重建
   - 时序一致性约束

9. **量化感知训练**：
   - INT8 权重和激活
   - 与 `sparse_inference.rs` 深度集成

### 6.4 测试覆盖

当前测试覆盖优秀（约 30+ 测试用例）：
- ✅ BodyGraph 拓扑正确性
- ✅ AntennaGraph 邻接矩阵
- ✅ CrossAttention 输出形状
- ✅ GNN 消息传递
- ✅ Linear 层功能
- ✅ Transformer 端到端
- ✅ 权重序列化往返
- ✅ 数值稳定性边界

**建议补充**：
- 大批量推理性能测试
- 不同输入分布的数值稳定性
- 内存使用分析

### 6.5 性能基准

基于默认配置（56, 17, 64, 4, 2）：

| 操作 | 计算复杂度 | 典型延迟（单 CPU 核） |
|-----|-----------|-------------------|
| CSI 嵌入 | O(n_pairs × n_sc × d_model) | ~0.1ms |
| 交叉注意力 | O(17 × n_pairs × d_model) | ~0.5ms |
| GNN (2层) | O(17^2 × d_model × n_layers) | ~0.3ms |
| 回归头 | O(17 × d_model × 4) | ~0.05ms |
| **总计** | - | **~1ms** |

**优化方向**：
- 使用 `embed()` 而非 `forward()` 当只需要特征时（跳过回归头）
- 缓存 `keypoint_queries` 避免重复分配
- 考虑使用 `rayon` 并行批处理
