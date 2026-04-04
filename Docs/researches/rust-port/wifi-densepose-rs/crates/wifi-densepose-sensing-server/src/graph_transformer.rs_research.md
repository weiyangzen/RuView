# graph_transformer.rs 深度研究文档

## 1. 场景与职责

`graph_transformer.rs` 是 WiFi-DensePose Rust 端口的核心神经网络模块，实现了 ADR-023 Phase 2 规范的 Graph Transformer 架构。该模块负责将 WiFi CSI（Channel State Information）信号映射到人体姿态（3D keypoints），是 CSI-to-Pose 估计的"大脑"。

### 核心职责

1. **CSI 特征嵌入**：将原始 CSI 数据（子载波幅度/相位）转换为高维特征表示
2. **跨模态注意力**：建立天线空间（CSI）与人体关键点空间（Pose）的关联
3. **图神经网络消息传递**：利用人体骨架的先验拓扑结构进行特征传播
4. **姿态回归**：输出 17 个 COCO 关键点的 3D 坐标和置信度

### 应用场景

- **实时姿态估计**：处理 ESP32 或 Windows WiFi 采集的 CSI 数据流
- **模型训练**：作为训练 pipeline 的核心网络结构
- **嵌入提取**：为对比学习提供 backbone 特征
- **边缘部署**：支持量化、稀疏化后的轻量级推理

## 2. 功能点目的

### 2.1 Linear - 全连接层

**目的**：基础可学习线性变换 y = Wx + b
- Xavier/Glorot 均匀初始化
- 支持权重序列化/反序列化
- 零初始化模式（用于加载预训练权重）

### 2.2 AntennaGraph - 天线拓扑图

**目的**：建模 TX-RX 天线对的空间关系
- 节点：天线对（pair_id = tx * n_rx + rx）
- 边：共享 TX 或 RX 天线（空间相邻）
- 用于捕获天线间的空间相关性

### 2.3 BodyGraph - 人体骨架图

**目的**：编码 COCO 17 关键点的解剖学结构
- 17 个节点：鼻子、眼睛、耳朵、肩膀、手肘、手腕、髋、膝、踝
- 16 条边：解剖学连接（如 shoulder-elbow-wrist）
- 支持对称归一化邻接矩阵（GCN 使用）

### 2.4 CrossAttention - 多头交叉注意力

**目的**：建立 CSI 特征与人体关键点之间的软对齐
- Query：17 个可学习的关键点查询向量
- Key/Value：CSI 嵌入特征
- 多头机制：捕获不同类型的空间关系

### 2.5 GraphMessagePassing - GCN 层

**目的**：在人体骨架图上传播和聚合特征
- 对称归一化邻接矩阵：D^(-1/2) A D^(-1/2)
- ReLU 激活
- 可堆叠多层

### 2.6 CsiToPoseTransformer - 完整流水线

**目的**：整合上述组件，提供端到端 CSI-to-Pose 推理
- CSI 嵌入 → 交叉注意力 → GNN → 回归头
- 支持权重保存/加载
- 提供中间特征提取接口（用于对比学习）

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
// Transformer 配置
pub struct TransformerConfig {
    pub n_subcarriers: usize,   // 子载波数量（默认 56）
    pub n_keypoints: usize,     // 关键点数量（默认 17，COCO 格式）
    pub d_model: usize,         // 模型维度（默认 64）
    pub n_heads: usize,         // 注意力头数（默认 4）
    pub n_gnn_layers: usize,    // GNN 层数（默认 2）
}

// 线性层
pub struct Linear {
    in_features: usize,
    out_features: usize,
    weights: Vec<Vec<f32>>,  // 行主序：[out_features][in_features]
    bias: Vec<f32>,
}

// 天线图（空间拓扑）
pub struct AntennaGraph {
    n_tx: usize, n_rx: usize, n_pairs: usize,
    adjacency: Vec<Vec<f32>>,  // [n_pairs][n_pairs]
}

// 人体骨架图
pub struct BodyGraph {
    adjacency: [[f32; 17]; 17],  // 固定 17 个节点
    edges: Vec<(usize, usize)>,
}

// 多头交叉注意力
pub struct CrossAttention {
    d_model: usize, n_heads: usize, d_k: usize,  // d_k = d_model / n_heads
    w_q: Linear, w_k: Linear, w_v: Linear, w_o: Linear,
}

// GCN 层
pub struct GraphMessagePassing {
    in_features: usize,
    out_features: usize,
    weight: Linear,
    norm_adj: [[f32; 17]; 17],  // 预计算的归一化邻接矩阵
}

// GNN 堆叠
pub struct GnnStack {
    layers: Vec<GraphMessagePassing>,
}

// 姿态输出
pub struct PoseOutput {
    pub keypoints: Vec<(f32, f32, f32)>,      // 17 个 (x, y, z)
    pub confidences: Vec<f32>,                // 17 个置信度
    pub body_part_features: Vec<Vec<f32>>,    // 17 个 d_model 维特征
}

// 完整 Transformer
pub struct CsiToPoseTransformer {
    config: TransformerConfig,
    csi_embed: Linear,              // n_subcarriers → d_model
    keypoint_queries: Vec<Vec<f32>>, // [17][d_model]，可学习参数
    cross_attn: CrossAttention,
    gnn: GnnStack,
    xyz_head: Linear,               // d_model → 3
    conf_head: Linear,              // d_model → 1
}
```

### 3.2 关键算法流程

#### 3.2.1 前向传播流程

```rust
impl CsiToPoseTransformer {
    pub fn forward(&self, csi_features: &[Vec<f32>]) -> PoseOutput {
        // 输入: csi_features [n_antenna_pairs, n_subcarriers]
        
        // 1. CSI 嵌入: [n_pairs, n_subcarriers] → [n_pairs, d_model]
        let embedded: Vec<Vec<f32>> = csi_features.iter()
            .map(|f| self.csi_embed.forward(f))
            .collect();
        
        // 2. 交叉注意力: [17, d_model] ← Query, [n_pairs, d_model] ← Key/Value
        // 输出: [17, d_model]，每个关键点聚合相关 CSI 信息
        let attended = self.cross_attn.forward(
            &self.keypoint_queries,  // [17, d_model]
            &embedded,               // [n_pairs, d_model]
            &embedded                // [n_pairs, d_model]
        );
        
        // 3. GNN 消息传递: 在人体骨架图上传播特征
        // 输出: [17, d_model]，融合解剖学先验
        let gnn_out = self.gnn.forward(&attended);
        
        // 4. 回归头
        let mut keypoints = Vec::with_capacity(17);
        let mut confidences = Vec::with_capacity(17);
        for nf in &gnn_out {
            let xyz = self.xyz_head.forward(nf);     // [d_model] → [3]
            keypoints.push((xyz[0], xyz[1], xyz[2]));
            let conf = sigmoid(self.conf_head.forward(nf)[0]);
            confidences.push(conf);
        }
        
        PoseOutput {
            keypoints,
            confidences,
            body_part_features: gnn_out,
        }
    }
}
```

#### 3.2.2 多头交叉注意力机制

```rust
impl CrossAttention {
    pub fn forward(&self, query: &[Vec<f32>], key: &[Vec<f32>], value: &[Vec<f32>]) 
        -> Vec<Vec<f32>> 
    {
        let (n_q, n_kv) = (query.len(), key.len());
        
        // 1. 线性投影
        let q_proj: Vec<Vec<f32>> = query.iter().map(|q| self.w_q.forward(q)).collect();
        let k_proj: Vec<Vec<f32>> = key.iter().map(|k| self.w_k.forward(k)).collect();
        let v_proj: Vec<Vec<f32>> = value.iter().map(|v| self.w_v.forward(v)).collect();
        
        let scale = (self.d_k as f32).sqrt();
        let mut output = vec![vec![0.0f32; self.d_model]; n_q];
        
        // 2. 多头注意力计算
        for qi in 0..n_q {
            let mut concat = Vec::with_capacity(self.d_model);
            
            for h in 0..self.n_heads {
                let (start, end) = (h * self.d_k, (h + 1) * self.d_k);
                let q_h = &q_proj[qi][start..end];  // 当前头的 query
                
                // 计算注意力分数: scores[ki] = q_h · k_h / sqrt(d_k)
                let mut scores = vec![0.0f32; n_kv];
                for ki in 0..n_kv {
                    let dot: f32 = q_h.iter()
                        .zip(&k_proj[ki][start..end])
                        .map(|(a, b)| a * b)
                        .sum();
                    scores[ki] = dot / scale;
                }
                
                // Softmax 归一化
                let mut wts = vec![0.0f32; n_kv];
                softmax(&scores, &mut wts);
                
                // 加权求和 value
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
            
            // 3. 输出投影
            output[qi] = self.w_o.forward(&concat);
        }
        output
    }
}
```

#### 3.2.3 GCN 消息传递

```rust
impl GraphMessagePassing {
    pub fn forward(&self, node_features: &[Vec<f32>]) -> Vec<Vec<f32>> {
        // 输入: [17, in_features]
        
        // 1. 特征聚合: agg[i] = Σ_j norm_adj[i][j] * features[j]
        let mut agg = vec![vec![0.0f32; self.in_features]; 17];
        for i in 0..17 {
            for j in 0..17 {
                let a = self.norm_adj[i][j];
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
}

// 对称归一化邻接矩阵计算
impl BodyGraph {
    pub fn normalized_adjacency(&self) -> [[f32; 17]; 17] {
        let deg = self.degrees();  // 各节点度数（含自环）
        let inv_sqrt: Vec<f32> = deg.iter()
            .map(|&d| if d > 0.0 { 1.0 / d.sqrt() } else { 0.0 })
            .collect();
        
        // D^(-1/2) A D^(-1/2)
        let mut norm = [[0.0f32; 17]; 17];
        for i in 0..17 {
            for j in 0..17 {
                norm[i][j] = inv_sqrt[i] * self.adjacency[i][j] * inv_sqrt[j];
            }
        }
        norm
    }
}
```

### 3.3 数学公式

#### Xavier/Glorot 初始化

```
W_ij ~ Uniform(-limit, limit)
limit = sqrt(6 / (in_features + out_features))

目的：保持前向传播时激活值的方差稳定
```

#### 缩放点积注意力

```
Attention(Q, K, V) = softmax(Q K^T / sqrt(d_k)) V

其中：
- Q ∈ R^(n_q × d_k): Query 矩阵
- K ∈ R^(n_kv × d_k): Key 矩阵
- V ∈ R^(n_kv × d_v): Value 矩阵
- d_k = d_model / n_heads: 每头的维度
- sqrt(d_k): 缩放因子，防止 softmax 饱和
```

#### GCN 层

```
H^(l+1) = ReLU(Ã H^(l) W^(l))

其中：
- Ã = D^(-1/2) A D^(-1/2): 对称归一化邻接矩阵
- A: 邻接矩阵（含自环）
- D: 度矩阵，D_ii = Σ_j A_ij
- H^(l): 第 l 层节点特征
- W^(l): 可学习权重
```

#### Sigmoid 激活（数值稳定版）

```
sigmoid(x) = 1 / (1 + exp(-x))           if x >= 0
           = exp(x) / (1 + exp(x))       if x < 0

目的：避免 exp(-x) 在 x << 0 时上溢
```

## 4. 关键代码路径与文件引用

### 4.1 模块依赖

```
graph_transformer.rs
├── embedding.rs          (使用 CsiToPoseTransformer 作为 backbone)
├── trainer.rs            (训练时使用 Transformer 作为模型)
├── dataset.rs            (数据集加载，提供 CSI 输入)
└── lib.rs                (模块导出)
```

### 4.2 调用链分析

#### 推理调用链
```rust
// 来自 main.rs 的模型推理

// 1. 加载模型
let transformer = CsiToPoseTransformer::new(config);

// 2. 处理 CSI 数据
let csi_features: Vec<Vec<f32>> = preprocess_csi(frame);

// 3. 前向传播
let pose_output = transformer.forward(&csi_features);

// 4. 使用结果
for (i, (kp, conf)) in pose_output.keypoints.iter()
    .zip(pose_output.confidences.iter()) 
    .enumerate() 
{
    println!("Keypoint {}: ({:.2}, {:.2}, {:.2}), conf={:.2}",
        COCO_KEYPOINT_NAMES[i], kp.0, kp.1, kp.2, conf);
}
```

#### 嵌入提取调用链（用于对比学习）
```rust
// 来自 embedding.rs

impl EmbeddingExtractor {
    pub fn extract(&mut self, csi_features: &[Vec<f32>]) -> Vec<f32> {
        // 使用 transformer.embed() 而非 forward()
        // 获取中间特征而非最终姿态
        let body_feats = self.transformer.embed(csi_features);
        
        // Mean-pool 17 个身体部位特征
        let mut pooled = vec![0.0f32; d_model];
        for feat in &body_feats {
            for (p, &f) in pooled.iter_mut().zip(feat.iter()) {
                *p += f;
            }
        }
        for p in pooled.iter_mut() {
            *p /= body_feats.len() as f32;
        }
        
        // 投影到对比学习空间
        self.projection.forward(&pooled)
    }
}
```

### 4.3 权重序列化格式

```rust
// flatten_weights() 布局（按顺序）

let mut out = Vec::with_capacity(self.param_count());

// 1. CSI 嵌入层
self.csi_embed.flatten_into(&mut out);
//    [weights: n_subcarriers × d_model][bias: d_model]

// 2. 关键点查询向量（可学习参数）
for kq in &self.keypoint_queries {
    out.extend_from_slice(kq);  // d_model 每个关键点
}

// 3. 交叉注意力
self.cross_attn.flatten_into(&mut out);
//    [w_q][w_k][w_v][w_o]，每个 [d_model × d_model + d_model]

// 4. GNN 堆叠
self.gnn.flatten_into(&mut out);
//    每层 [in_features × out_features + out_features]

// 5. 回归头
self.xyz_head.flatten_into(&mut out);   // [d_model × 3 + 3]
self.conf_head.flatten_into(&mut out);  // [d_model × 1 + 1]
```

## 5. 依赖与外部交互

### 5.1 外部依赖

本模块**零外部 ML 依赖**，所有计算使用纯 Rust 实现：

| 组件 | 实现方式 |
|------|----------|
| 矩阵运算 | 手写循环（无 BLAS） |
| 激活函数 | 手写（ReLU, Sigmoid, Softmax） |
| 随机数 | 自定义 Xorshift64 PRNG |
| 注意力机制 | 手写多头注意力 |

### 5.2 与 embedding.rs 的交互

```rust
// embedding.rs 导入
use crate::graph_transformer::{CsiToPoseTransformer, TransformerConfig, Linear};

// 使用场景
pub struct EmbeddingExtractor {
    pub transformer: CsiToPoseTransformer,  // 作为 backbone
    pub projection: ProjectionHead,
    // ...
}
```

### 5.3 COCO 关键点定义

```rust
pub const COCO_KEYPOINT_NAMES: [&str; 17] = [
    "nose",           // 0
    "left_eye",       // 1
    "right_eye",      // 2
    "left_ear",       // 3
    "right_ear",      // 4
    "left_shoulder",  // 5
    "right_shoulder", // 6
    "left_elbow",     // 7
    "right_elbow",    // 8
    "left_wrist",     // 9
    "right_wrist",    // 10
    "left_hip",       // 11
    "right_hip",      // 12
    "left_knee",      // 13
    "right_knee",     // 14
    "left_ankle",     // 15
    "right_ankle",    // 16
];

// 解剖学边（16 条）
const COCO_EDGES: [(usize, usize); 16] = [
    (0, 1), (0, 2), (1, 3), (2, 4),        // 头部
    (5, 6), (5, 7), (7, 9), (6, 8), (8, 10), // 上肢
    (5, 11), (6, 12), (11, 12),            // 躯干
    (11, 13), (13, 15), (12, 14), (14, 16), // 下肢
];
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 纯 Rust 性能 | 中 | 无 BLAS 优化，大规模矩阵运算较慢 |
| 固定图结构 | 低 | BodyGraph 硬编码 17 节点，不支持其他姿态格式 |
| 数值稳定性 | 低 | Softmax 和 Sigmoid 有数值稳定实现，但极端输入仍可能溢出 |
| 内存布局 | 低 | Vec<Vec<f32>> 非连续内存，缓存效率低 |

### 6.2 边界条件

```rust
// 1. 空 CSI 输入
transformer.forward(&[]) → panic（csi_embed 会尝试访问空切片）

// 2. 子载波数量不匹配
// n_subcarriers 在初始化时固定，运行时变化会导致 panic

// 3. 注意力头数不整除 d_model
CrossAttention::new(d_model=64, n_heads=3) → panic（64 % 3 != 0）

// 4. 权重反序列化长度不匹配
unflatten_weights(&params) 
    where params.len() != param_count() → Err("expected X params, got Y")

// 5. GCN 层数 = 0
GnnStack::new(d, d, 0, &g) → panic（assert!(n >= 1)）
```

### 6.3 改进建议

#### 短期（高优先级）

1. **连续内存布局**：
   ```rust
   // 当前
   weights: Vec<Vec<f32>>  // 非连续，缓存不友好
   
   // 改进
   weights: Vec<f32>,      // 连续存储
   strides: Vec<usize>,    // 步长信息
   ```

2. **批量推理优化**：
   ```rust
   // 当前：逐样本处理
   pub fn forward(&self, csi: &[Vec<f32>]) -> PoseOutput
   
   // 改进：支持批量
   pub fn forward_batch(&self, csi_batch: &[Vec<Vec<f32>>]) -> Vec<PoseOutput>
   // 利用 SIMD 和缓存局部性加速
   ```

3. **动态形状支持**：
   ```rust
   // 运行时检查并适应不同的子载波数量
   pub fn forward_dynamic(&self, csi: &[Vec<f32>]) -> PoseOutput {
       if csi[0].len() != self.config.n_subcarriers {
           // 插值或截断到目标大小
       }
   }
   ```

#### 中期（中优先级）

4. **注意力可视化**：
   ```rust
   pub struct AttentionOutput {
       pub features: Vec<Vec<f32>>,
       pub attention_weights: Vec<Vec<f32>>, // [17][n_pairs]
   }
   // 用于调试和可解释性分析
   ```

5. **分层特征提取**：
   ```rust
   pub fn forward_intermediate(&self, csi: &[Vec<f32>]) -> Intermediate {
       Intermediate {
           embedded: ...,      // CSI 嵌入
           attended: ...,      // 注意力输出
           gnn_layers: ...,    // 各 GNN 层输出
           final: ...,         // 最终输出
       }
   }
   ```

6. **支持其他骨架格式**：
   - MPII（16 关键点）
   - OpenPose（25/135 关键点）
   - 自定义骨架拓扑

#### 长期（低优先级）

7. **硬件加速**：
   - 可选 BLAS 后端（OpenBLAS, MKL）
   - GPU 支持（CUDA, Vulkan Compute）
   - WebAssembly SIMD

8. **架构改进**：
   - Transformer 编码器层（当前只有交叉注意力）
   - 时序建模（LSTM/GRU 或 Transformer）
   - 多尺度特征金字塔

### 6.4 测试覆盖分析

当前测试覆盖良好：

```rust
#[cfg(test)]
mod tests {
    // 图结构测试
    fn body_graph_has_17_nodes() ✓
    fn body_graph_has_16_edges() ✓
    fn body_graph_adjacency_symmetric() ✓
    fn body_graph_self_loops_and_specific_edges() ✓
    fn antenna_graph_node_count() ✓
    fn antenna_graph_adjacency() ✓
    
    // 注意力测试
    fn cross_attention_output_shape() ✓
    fn cross_attention_single_head_vs_multi() ✓
    fn scaled_dot_product_softmax_sums_to_one() ✓
    
    // GNN 测试
    fn gnn_message_passing_shape() ✓
    fn gnn_preserves_isolated_node() ✓
    
    // 线性层测试
    fn linear_layer_output_size() ✓
    fn linear_layer_zero_weights() ✓
    fn linear_layer_set_weights_identity() ✓
    
    // Transformer 测试
    fn transformer_config_defaults() ✓
    fn transformer_forward_output_17_keypoints() ✓
    fn transformer_keypoints_are_finite() ✓
    fn transformer_weight_roundtrip() ✓
    fn transformer_param_count_positive() ✓
    
    // 激活函数测试
    fn relu_activation() ✓
    fn sigmoid_bounds() ✓
    
    // 数值稳定性测试
    fn deterministic_rng_and_linear() ✓
    fn body_graph_normalized_adjacency_finite() ✓
    fn cross_attention_empty_keys() ✓
    fn softmax_edge_cases() ✓
}
```

建议补充：
```rust
#[test]
fn test_gradient_flow() {
    // 验证反向传播时梯度是否正常流动
}

#[test]
fn test_large_input_stability() {
    // 测试大输入值下的数值稳定性
}

#[test]
fn test_batch_consistency() {
    // 验证批量处理与逐样本处理结果一致
}
```

### 6.5 性能基准

基于默认配置（n_subcarriers=56, d_model=64, n_heads=4, n_gnn_layers=2）：

| 操作 | 时间复杂度 | 估计延迟（单线程） |
|------|-----------|------------------|
| csi_embed | O(n_pairs × n_subcarriers × d_model) | ~50 μs |
| cross_attn | O(n_heads × n_q × n_kv × d_k) | ~200 μs |
| gnn (2 layers) | O(n_gnn_layers × n_nodes² × d_model) | ~100 μs |
| regression heads | O(n_nodes × d_model × (3+1)) | ~20 μs |
| **Total forward** | - | **~400 μs** |

**注**：
- 延迟估计基于纯 Rust 实现，无 SIMD 优化
- 使用 BLAS 可加速 2-5 倍
- 批量化处理可进一步提升吞吐量

### 6.6 参数量计算

```rust
// 默认配置参数量
let total = 
    // csi_embed: 56 × 64 + 64 = 3,648
    csi_embed.param_count() +
    // keypoint_queries: 17 × 64 = 1,088
    config.n_keypoints * config.d_model +
    // cross_attn: 4 × (64 × 64 + 64) = 16,640
    cross_attn.param_count() +
    // gnn (2 layers): 2 × (64 × 64 + 64) = 8,320
    gnn.param_count() +
    // xyz_head: 64 × 3 + 3 = 195
    xyz_head.param_count() +
    // conf_head: 64 × 1 + 1 = 65
    conf_head.param_count();
    
// 总计: ~30 KB (f32)
```

小型模型适合边缘部署，可通过量化和稀疏化进一步压缩。
