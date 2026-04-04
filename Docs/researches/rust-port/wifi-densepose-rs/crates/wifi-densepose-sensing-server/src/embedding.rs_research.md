# embedding.rs 深度研究文档

## 1. 场景与职责

`embedding.rs` 是 WiFi-DensePose Rust 端口中的核心对比学习模块，实现了 ADR-024 规范的自监督对比学习框架。该模块负责从 WiFi CSI（Channel State Information）数据中提取高质量的特征嵌入（embeddings），用于：

- **环境指纹识别**：识别和区分不同的 WiFi 环境/房间
- **人体姿态特征提取**：将 CSI 信号映射到低维稠密向量空间
- **跨模态对齐**：对齐 CSI 信号与人体姿态（pose）的表示空间
- **环境漂移检测**：检测 WiFi 环境的变化（如家具移动、人员变化）

该模块是整个 sensing-server 的"特征引擎"，为下游的指纹识别、人员追踪和姿态估计提供统一的向量表示。

## 2. 功能点目的

### 2.1 ProjectionHead - 投影头
**目的**：将 Transformer 输出的高维特征映射到对比学习空间
- 2层 MLP 结构：d_model → d_proj → d_proj
- 使用 ReLU 激活和 L2 归一化
- 支持 LoRA（Low-Rank Adaptation）微调以适应不同环境

### 2.2 CsiAugmenter - CSI 数据增强器
**目的**：为 SimCLR 风格的对比学习生成多样化视图
- 时序抖动（temporal jitter）：模拟时间偏移
- 子载波掩码（subcarrier mask）：随机遮挡部分子载波
- 高斯噪声注入：增强鲁棒性
- 相位旋转和幅度缩放：模拟信号变化

### 2.3 InfoNCE Loss - 对比损失
**目的**：最大化正样本对的相似度，最小化负样本对的相似度
- 使用余弦相似度计算样本间距离
- 温度参数控制分布锐度
- 支持硬负样本挖掘（Hard Negative Mining）

### 2.4 FingerprintIndex - 指纹索引
**目的**：存储和检索环境/人员的嵌入向量
- 暴力搜索实现（HNSW 兼容接口）
- 支持异常检测（anomaly detection）
- 标记漂移期间的异常条目

### 2.5 PoseEncoder - 姿态编码器
**目的**：将 3D 人体姿态（17 keypoints × 3 coords = 51 dim）编码到嵌入空间
- 用于跨模态对比学习
- 支持 CSI-姿态对齐训练

### 2.6 EmbeddingExtractor - 完整提取流水线
**目的**：整合 Transformer backbone + ProjectionHead，提供端到端特征提取
- 集成环境漂移检测
- 支持批量处理
- 权重序列化/反序列化

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
// 嵌入配置
pub struct EmbeddingConfig {
    pub d_model: usize,      // Transformer 输出维度（默认 64）
    pub d_proj: usize,       // 投影维度（默认 128）
    pub temperature: f32,    // InfoNCE 温度参数（默认 0.07）
    pub normalize: bool,     // 是否 L2 归一化（默认 true）
}

// 投影头（支持 LoRA）
pub struct ProjectionHead {
    pub proj_1: Linear,              // 第一层线性变换
    pub proj_2: Linear,              // 第二层线性变换
    pub config: EmbeddingConfig,
    pub lora_1: Option<LoraAdapter>, // 第一层 LoRA 适配器
    pub lora_2: Option<LoraAdapter>, // 第二层 LoRA 适配器
}

// CSI 增强器配置
pub struct CsiAugmenter {
    pub temporal_jitter: i32,           // 时序偏移范围
    pub subcarrier_mask_ratio: f32,     // 子载波掩码比例
    pub noise_std: f32,                 // 高斯噪声标准差
    pub phase_rotation_max: f32,        // 最大相位旋转
    pub amplitude_scale_range: (f32, f32), // 幅度缩放范围
}

// 指纹索引条目
pub struct IndexEntry {
    pub embedding: Vec<f32>,
    pub metadata: String,
    pub timestamp_ms: u64,
    pub index_type: IndexType,
    pub anomalous: bool,  // 是否在漂移期间插入
}
```

### 3.2 关键算法流程

#### 3.2.1 对比学习训练流程
```
1. 输入 CSI 窗口数据 [n_frames, n_subcarriers]
2. 使用 CsiAugmenter 生成两个增强视图 (view_a, view_b)
3. 通过 EmbeddingExtractor 提取嵌入:
   - Transformer.embed(): CSI → [17, d_model] 身体部位特征
   - Mean-pool: [17, d_model] → [d_model]
   - ProjectionHead.forward(): [d_model] → [d_proj]
4. 计算 InfoNCE loss:
   - 计算 batch 内所有样本对的余弦相似度
   - 正样本：同一原始 CSI 的两个视图
   - 负样本：不同原始 CSI 的视图
   - loss = -log(exp(sim+/τ) / Σ exp(sim/τ))
```

#### 3.2.2 LoRA 微调流程
```rust
// LoRA 前向传播（冻结基权重，只训练低秩适配器）
fn freeze_base_train_lora(&self, input: &[f32]) -> Vec<f32> {
    // 只使用 LoRA 路径，基权重输出被忽略
    let delta_1 = lora_1.forward(input);
    let h = relu(delta_1);
    let delta_2 = lora_2.forward(&h);
    l2_normalize(&delta_2)
}

// LoRA 合并（推理时加速）
fn merge_lora(&mut self) {
    // delta = A * B * scale
    // 将 delta 加到基权重上
    base_weights += delta_weights();
}
```

#### 3.2.3 硬负样本挖掘
```rust
pub struct HardNegativeMiner {
    pub ratio: f32,         // 选择最难负样本的比例
    pub warmup_epochs: usize, // 预热期（使用所有负样本）
}

// 挖掘流程
1. 构建相似度矩阵 [N, N]
2. 收集所有负样本对 (i, j) 其中 i ≠ j
3. 按相似度降序排序（最难负样本 = 相似度最高）
4. 取 top ratio% 的负样本对
5. 只使用这些负样本计算 loss
```

### 3.3 数学公式

#### InfoNCE Loss
```
对于 batch 中 N 个样本对 (a_i, b_i):
loss = -1/N Σ_i log( exp(sim(a_i, b_i)/τ) / Σ_j exp(sim(a_i, b_j)/τ) )

其中:
- sim(u, v) = (u·v) / (||u|| ||v||)  [余弦相似度]
- τ = temperature  [温度参数]
```

#### LoRA 低秩更新
```
W' = W + ΔW = W + BA

其中:
- W ∈ R^(d×k): 原始权重矩阵
- B ∈ R^(d×r): 低秩矩阵 B
- A ∈ R^(r×k): 低秩矩阵 A
- r << min(d, k): 秩（通常 r=4）
- 参数量从 d×k 减少到 r×(d+k)
```

#### Spearman 秩相关系数（量化验证）
```
ρ = 1 - 6Σd_i² / (n(n²-1))

其中:
- d_i = rank(x_i) - rank(y_i): 秩差
- n: 样本数
- 用于验证 INT8 量化是否保持嵌入向量的相对排序
```

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
embedding.rs
├── graph_transformer.rs  (CsiToPoseTransformer, Linear, TransformerConfig)
├── sona.rs               (LoraAdapter, EnvironmentDetector, DriftInfo)
├── sparse_inference.rs   (Quantizer - 用于量化验证)
└── lib.rs                (模块导出)
```

### 4.2 关键函数调用链

#### 嵌入提取流程
```rust
// 入口
EmbeddingExtractor::extract(&mut self, csi_features: &[Vec<f32>]) -> Vec<f32>
    ├── csi_feature_stats(csi_features)           // 计算 CSI 统计信息
    │   └── 更新 drift_detector（如果存在）
    ├── transformer.embed(csi_features)           // [n_antennas, n_subcarriers] → [17, d_model]
    │   ├── csi_embed.forward()                   // 线性嵌入
    │   ├── cross_attn.forward()                  // 交叉注意力
    │   └── gnn.forward()                         // GNN 消息传递
    ├── mean_pool(body_feats)                     // [17, d_model] → [d_model]
    └── projection.forward(&pooled)               // [d_model] → [d_proj]
        ├── proj_1.forward() + lora_1 (可选)      // 第一层
        ├── relu()                                // 激活
        ├── proj_2.forward() + lora_2 (可选)      // 第二层
        └── l2_normalize()                        // 归一化
```

#### 对比学习训练流程
```rust
// 数据增强
CsiAugmenter::augment_pair(csi_window, rng_seed) -> (view_a, view_b)
    ├── apply_temporal_jitter()      // View A: 时序抖动
    ├── apply_gaussian_noise()       // View A: 高斯噪声
    ├── apply_subcarrier_mask()      // View A: 子载波掩码
    ├── apply_amplitude_scaling()    // View B: 幅度缩放
    ├── apply_phase_rotation()       // View B: 相位旋转
    └── apply_gaussian_noise()       // View B: 不同噪声

// 损失计算
info_nce_loss(embeddings_a, embeddings_b, temperature)
    ├── cosine_similarity()          // 计算所有样本对相似度
    ├── softmax normalization        // 数值稳定的 log-softmax
    └── 计算正样本的负对数似然
```

### 4.3 权重序列化格式
```
EmbeddingExtractor::flatten_weights() 布局:
[transformer weights][projection weights]

Transformer weights 布局:
[csi_embed | keypoint_queries | cross_attn | gnn | xyz_head | conf_head]

ProjectionHead weights 布局:
[proj_1.weights | proj_1.bias | proj_2.weights | proj_2.bias]
```

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| graph_transformer | `src/graph_transformer.rs` | Transformer backbone 用于特征提取 |
| sona | `src/sona.rs` | LoRA 适配器、环境漂移检测器 |
| sparse_inference | `src/sparse_inference.rs` | Quantizer 用于 INT8 量化验证 |

### 5.2 外部 crate 依赖

本模块**无外部 ML 依赖**，所有计算使用纯 Rust 和标准库实现：
- 使用自定义的 `SimpleRng`（xorshift64）进行随机数生成
- 使用纯 Rust 实现的矩阵运算（无 BLAS/OpenBLAS 依赖）

### 5.3 与主程序的交互

```rust
// main.rs 中的使用场景

// 1. 预训练模式 (--pretrain)
use wifi_densepose_sensing_server::embedding;
// 使用 CsiAugmenter + InfoNCE loss 进行自监督预训练

// 2. 嵌入提取模式 (--embed)
let mut extractor = EmbeddingExtractor::new(t_config, e_config);
let embedding = extractor.extract(&csi_features);

// 3. 指纹索引构建 (--build-index)
let mut index = FingerprintIndex::new(IndexType::EnvironmentFingerprint);
index.insert(embedding, metadata, timestamp);

// 4. 漂移检测
let mut extractor = EmbeddingExtractor::with_drift_detection(t_config, e_config, window_size);
if extractor.drift_detected() {
    // 触发环境适应或重新校准
}
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 暴力搜索性能瓶颈 | 中 | FingerprintIndex 使用 O(N) 线性搜索，大数据集时需要替换为 HNSW |
| 数值稳定性 | 低 | InfoNCE 使用 log-sum-exp 技巧，但极端温度值可能导致数值溢出 |
| 内存占用 | 中 | 存储所有指纹条目可能导致内存增长，需定期清理或限制容量 |
| LoRA 合并不可逆 | 低 | merge_lora() 修改基权重，虽然支持 unmerge，但多次合并/取消可能累积误差 |

### 6.2 边界条件

```rust
// 1. 空输入处理
embedding.extract(&[]) → 返回零向量或 panic（取决于 Transformer 实现）

// 2. 单样本 batch
info_nce_loss(&[emb], &[emb], τ) → loss = 0.0（无负样本）

// 3. 温度参数边界
temperature → 0: 梯度消失，训练不稳定
temperature → ∞: 所有样本被视为等概率，失去区分能力

// 4. LoRA 秩限制
rank = 0: 无适配能力
rank >= min(in_features, out_features): 退化为全量微调

// 5. 漂移检测阈值
EnvironmentDetector 使用 3-sigma 规则，可能对缓慢漂移响应不及时
```

### 6.3 改进建议

#### 短期（高优先级）
1. **替换暴力搜索为 HNSW**：
   ```rust
   // 当前
   pub struct FingerprintIndex { entries: Vec<IndexEntry> }
   // 改进
   pub struct FingerprintIndex { hnsw: Hnsw<Embedding, CosineDistance> }
   ```

2. **添加指纹条目过期机制**：
   ```rust
   pub struct IndexEntry {
       // ...
       pub ttl_ms: u64,  // 生存时间
   }
   ```

3. **LoRA 权重压缩**：
   - 当前使用 f32 存储，可考虑 INT8 量化 LoRA 权重
   - rank=4 时，lora_param_count = 1792，压缩后可减少 75% 存储

#### 中期（中优先级）
4. **多尺度嵌入**：
   - 当前使用单一 mean-pool，可考虑金字塔池化（pyramid pooling）
   - 捕获不同尺度的身体部位关系

5. **动态温度调整**：
   ```rust
   // 类似 SimCLR 的 warmup + 余弦退火
   temperature = base_temp * cos(π * epoch / max_epochs)
   ```

6. **增强策略自适应**：
   - 根据环境噪声水平动态调整 augmentation 强度
   - 高噪声环境减少噪声注入，低噪声环境增加 mask 比例

#### 长期（低优先级）
7. **在线学习支持**：
   - 当前 LoRA 需要离线训练，支持在线增量更新
   - 结合 EWC++（已在 sona.rs 中实现）防止灾难性遗忘

8. **跨设备迁移**：
   - 不同 WiFi 设备（ESP32/Intel/Qualcomm）的 CSI 特征差异
   - 添加 domain adaptation 层

### 6.4 测试覆盖分析

当前测试覆盖良好，但以下场景需要加强：

```rust
// 缺失测试场景
#[test]
fn test_large_batch_info_nce() {
    // 测试大 batch 下的数值稳定性
}

#[test]
fn test_drift_detection_edge_cases() {
    // 测试边界：刚好 3-sigma、连续小幅漂移、突然大幅漂移
}

#[test]
fn test_lora_merge_unmerge_precision() {
    // 测试多次 merge/unmerge 后的数值精度
}

#[test]
fn test_fingerprint_index_concurrent_access() {
    // 测试多线程环境下的索引操作（当前未实现 Sync）
}
```

### 6.5 性能基准

基于代码中的测试配置（d_model=64, d_proj=128）：

| 操作 | 时间复杂度 | 空间复杂度 | 估计延迟（单线程） |
|------|-----------|-----------|------------------|
| ProjectionHead.forward | O(d_model × d_proj) | O(d_proj) | ~10 μs |
| CsiAugmenter.augment_pair | O(n_frames × n_subcarriers) | O(n_frames × n_subcarriers) | ~50 μs |
| info_nce_loss (batch=32) | O(batch² × d_proj) | O(batch²) | ~100 μs |
| FingerprintIndex.search | O(N × d_proj) | O(1) | ~N × 1 μs |
| EmbeddingExtractor.extract | O(n_antennas × n_subcarriers × d_model) | O(d_model) | ~500 μs |

**注**：FingerprintIndex 在 N > 1000 时需要 HNSW 优化，否则搜索延迟将超过 1ms。
