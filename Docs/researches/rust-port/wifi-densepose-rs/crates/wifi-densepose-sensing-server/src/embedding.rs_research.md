# embedding.rs 深度研究文档

## 1. 场景与职责

`embedding.rs` 实现 **ADR-024 对比学习 CSI Embedding 模型**，是 WiFi-DensePose Rust 端口的核心特征提取模块。其主要职责包括：

- **自监督对比学习**：通过 SimCLR 风格的预训练从 WiFi CSI 数据中学习鲁棒特征表示
- **跨模态对齐**：将 CSI 信号嵌入与姿态嵌入对齐，实现跨模态检索
- **环境自适应**：集成 LoRA 适配器和漂移检测，适应不同环境变化
- **指纹索引**：构建可搜索的嵌入索引用于环境识别和活动模式匹配
- **边缘部署优化**：支持 INT8 量化验证和硬负样本挖掘

该模块完全使用纯 Rust 实现，不依赖外部 ML 框架，适用于资源受限的边缘设备部署。

## 2. 功能点目的

### 2.1 ProjectionHead - 投影头

**目的**：将 Transformer 输出的 d_model 维特征映射到对比学习嵌入空间

**设计决策**：
- 2层 MLP 结构：d_model → d_proj → d_proj
- 使用 ReLU 激活和 L2 归一化
- 支持可选的 LoRA 适配器进行环境特定微调

**关键参数**：
```rust
pub struct EmbeddingConfig {
    pub d_model: usize,      // 默认 64，与 Transformer 输出维度匹配
    pub d_proj: usize,       // 默认 128，投影/嵌入维度
    pub temperature: f32,    // 默认 0.07，InfoNCE 温度参数
    pub normalize: bool,     // 默认 true，输出 L2 归一化
}
```

### 2.2 CsiAugmenter - CSI 数据增强器

**目的**：为对比学习生成两个不同视角的增强 CSI 样本

**增强策略**：
| 增强类型 | View A | View B | 参数 |
|---------|--------|--------|------|
| 时间抖动 (temporal_jitter) | ✓ | ✓ | ±2 帧 |
| 子载波掩码 (subcarrier_mask) | ✓ | - | 15% 置零 |
| 高斯噪声 (noise) | ✓ | ✓ | σ=0.05 |
| 幅度缩放 (amplitude_scale) | - | ✓ | 0.8-1.2x |
| 相位旋转 (phase_rotation) | - | ✓ | ±π/4 |

### 2.3 InfoNCE Loss - 对比损失

**目的**：最大化正样本对（同一样本的两个视图）的相似度，最小化负样本对相似度

**数学公式**：
```
loss = -1/N Σᵢ log( exp(sim(aᵢ, bᵢ)/t) / Σⱼ exp(sim(aᵢ, bⱼ)/t) )
```

**硬负样本挖掘 (HardNegativeMiner)**：
- warmup_epochs：前 N 个 epoch 使用所有负样本
- ratio：选择最难负样本的比例（默认 50%）
-  hardest negatives = 最高相似度的负样本对

### 2.4 FingerprintIndex - 指纹索引

**目的**：存储和检索 CSI 嵌入向量，支持环境识别和活动模式匹配

**索引类型**：
- `EnvironmentFingerprint`：环境指纹
- `ActivityPattern`：活动模式
- `TemporalBaseline`：时间基线
- `PersonTrack`：人员轨迹

**搜索方式**：暴力最近邻（余弦距离），接口兼容 HNSW 替换

### 2.5 PoseEncoder - 姿态编码器

**目的**：将 51 维姿态向量（17 关键点 × 3 坐标）编码到 d_proj 维嵌入空间

**跨模态损失**：`cross_modal_loss()` 对齐 CSI 和姿态嵌入

### 2.6 EmbeddingExtractor - 完整提取管道

**目的**：端到端 CSI 特征提取（Transformer backbone + ProjectionHead）

**漂移检测集成**：
- 可选的 `EnvironmentDetector` 监控 CSI 统计量
- 当均值漂移超过 3σ 时触发漂移标记
- 支持 `insert_with_drift()` 标记异常条目

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 投影头（带 LoRA 支持）
pub struct ProjectionHead {
    pub proj_1: Linear,              // 第一层线性变换
    pub proj_2: Linear,              // 第二层线性变换
    pub config: EmbeddingConfig,
    pub lora_1: Option<LoraAdapter>, // 第一层 LoRA
    pub lora_2: Option<LoraAdapter>, // 第二层 LoRA
}

// 指纹索引条目
pub struct IndexEntry {
    pub embedding: Vec<f32>,
    pub metadata: String,
    pub timestamp_ms: u64,
    pub index_type: IndexType,
    pub anomalous: bool,  // 漂移期间插入标记
}

// 搜索结果
pub struct SearchResult {
    pub entry: usize,
    pub distance: f32,    // 余弦距离 (1 - 相似度)
    pub metadata: String,
}
```

### 3.2 关键流程

#### 3.2.1 前向传播流程（ProjectionHead）

```rust
pub fn forward(&self, x: &[f32]) -> Vec<f32> {
    // 1. 第一层线性 + 可选 LoRA
    let mut h = self.proj_1.forward(x);
    if let Some(ref lora) = self.lora_1 {
        let delta = lora.forward(x);
        for (h_i, &d_i) in h.iter_mut().zip(delta.iter()) { *h_i += d_i; }
    }
    
    // 2. ReLU 激活
    for v in h.iter_mut() { if *v < 0.0 { *v = 0.0; } }
    
    // 3. 第二层线性 + 可选 LoRA
    let mut out = self.proj_2.forward(&h);
    if let Some(ref lora) = self.lora_2 {
        let delta = lora.forward(&h);
        for (o_i, &d_i) in out.iter_mut().zip(delta.iter()) { *o_i += d_i; }
    }
    
    // 4. L2 归一化
    if self.config.normalize { l2_normalize(&mut out); }
    out
}
```

#### 3.2.2 嵌入提取流程（EmbeddingExtractor）

```rust
pub fn extract(&mut self, csi_features: &[Vec<f32>]) -> Vec<f32> {
    // 1. 更新漂移检测器（如启用）
    if let Some(ref mut detector) = self.drift_detector {
        let (mean, var) = csi_feature_stats(csi_features);
        detector.update(mean, var);
    }
    
    // 2. Transformer 提取身体部位特征
    let body_feats = self.transformer.embed(csi_features);  // [17, d_model]
    
    // 3. 跨 17 个关键点平均池化
    let mut pooled = vec![0.0f32; d];
    for feat in &body_feats {
        for (p, &f) in pooled.iter_mut().zip(feat.iter()) { *p += f; }
    }
    for p in pooled.iter_mut() { *p /= n; }
    
    // 4. 投影头生成最终嵌入
    self.projection.forward(&pooled)
}
```

#### 3.2.3 LoRA 合并/解合并

```rust
// 合并 LoRA delta 到基础权重（推理加速）
pub fn merge_lora(&mut self) {
    if let Some(ref lora) = self.lora_1 {
        let delta = lora.delta_weights();  // (in, out)
        let mut w = self.proj_1.weights().to_vec();  // (out, in)
        for i in 0..delta.len() {
            for j in 0..delta[i].len() {
                w[j][i] += delta[i][j];  // 注意维度转置
            }
        }
        self.proj_1.set_weights(w);
    }
    // ... proj_2 同理
}

// 解合并（恢复训练）
pub fn unmerge_lora(&mut self) { /* 减去 delta */ }
```

#### 3.2.4 INT8 量化验证

```rust
pub fn validate_quantized_embeddings(
    embeddings_fp32: &[Vec<f32>],
    query_fp32: &[f32],
    _quantizer: &Quantizer,
) -> f32 {
    // 1. 计算 FP32 余弦距离
    let fp32_distances: Vec<f32> = embeddings_fp32.iter()
        .map(|e| 1.0 - cosine_similarity(query_fp32, e))
        .collect();
    
    // 2. INT8 量化并计算近似距离
    let query_quant = Quantizer::quantize_symmetric(query_fp32);
    let query_deq = Quantizer::dequantize(&query_quant);
    let int8_distances: Vec<f32> = embeddings_fp32.iter()
        .map(|e| {
            let eq = Quantizer::quantize_symmetric(e);
            let ed = Quantizer::dequantize(&eq);
            1.0 - cosine_similarity(&query_deq, &ed)
        })
        .collect();
    
    // 3. 计算 Spearman 秩相关系数
    let fp32_ranks = rank_array(&fp32_distances);
    let int8_ranks = rank_array(&int8_distances);
    // ρ = 1 - 6*Σd² / (n*(n²-1))
}
```

### 3.3 PRNG 实现

使用 xorshift64 算法实现确定性随机数生成：

```rust
struct SimpleRng { state: u64 }

fn next_u64(&mut self) -> u64 {
    let mut x = self.state;
    x ^= x << 13;
    x ^= x >> 7;
    x ^= x << 17;
    self.state = x;
    x
}

// Box-Muller 高斯近似
fn next_gaussian(&mut self) -> f32 {
    let u1 = self.next_f32_unit().max(1e-10);
    let u2 = self.next_f32_unit();
    (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos()
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

```
embedding.rs
├── graph_transformer.rs  # CsiToPoseTransformer, TransformerConfig, Linear
├── sona.rs              # LoraAdapter, EnvironmentDetector, DriftInfo
└── sparse_inference.rs  # Quantizer (用于量化验证)
```

### 4.2 外部调用方

```
main.rs
├── embedding::EmbeddingExtractor    # 提取 CSI 嵌入
├── embedding::FingerprintIndex      # 构建指纹索引
└── embedding::info_nce_loss         # 对比学习训练

trainer.rs
├── embedding::ProjectionHead        # 训练投影头
├── embedding::CsiAugmenter          # 数据增强
└── embedding::HardNegativeMiner     # 硬负样本挖掘
```

### 4.3 关键函数调用链

**推理路径**：
```
main.rs:handle_csi_frame()
  └── EmbeddingExtractor::extract()
      ├── transformer.embed()           [graph_transformer.rs]
      │   ├── csi_embed.forward()
      │   ├── cross_attn.forward()
      │   └── gnn.forward()
      └── projection.forward()          [embedding.rs]
          ├── proj_1.forward() + lora_1?
          ├── ReLU
          ├── proj_2.forward() + lora_2?
          └── L2_normalize
```

**训练路径**：
```
trainer.rs:contrastive_pretrain()
  ├── CsiAugmenter::augment_pair()      # 生成两个视图
  ├── EmbeddingExtractor::extract()     # 提取嵌入
  ├── info_nce_loss_mined()             # 计算对比损失
  │   └── HardNegativeMiner::mine()     # 挖掘硬负样本
  └── ProjectionHead::flatten_lora()    # 保存 LoRA 权重
```

## 5. 依赖与外部交互

### 5.1 模块依赖

| 依赖模块 | 使用内容 | 用途 |
|---------|---------|------|
| `graph_transformer` | `CsiToPoseTransformer`, `Linear` | Transformer backbone |
| `sona` | `LoraAdapter`, `EnvironmentDetector` | 自适应学习和漂移检测 |
| `sparse_inference` | `Quantizer` | INT8 量化验证 |

### 5.2 数据流

```
CSI 原始数据 [n_antenna_pairs, n_subcarriers]
    ↓
CsiAugmenter → (view_a, view_b)
    ↓
CsiToPoseTransformer::embed() → [17, d_model] 身体部位特征
    ↓
Mean Pooling → [d_model]
    ↓
ProjectionHead::forward() → [d_proj] 嵌入向量
    ↓
├─→ FingerprintIndex::insert() 存储
├─→ FingerprintIndex::search() 检索
└─→ cosine_similarity() 计算相似度
```

### 5.3 配置接口

通过 `EmbeddingConfig` 进行参数化：

```rust
let config = EmbeddingConfig {
    d_model: 64,       // 与 Transformer 配置一致
    d_proj: 128,       // 嵌入维度（越大表达能力越强）
    temperature: 0.07, // 对比学习温度（越小分布越尖锐）
    normalize: true,   // L2 归一化（余弦相似度必需）
};
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| **暴力搜索 O(N)** | 大数据集时检索慢 | 已实现 HNSW 兼容接口，可替换 |
| **LoRA 合并维度转置** | 权重更新错误 | 代码中有边界检查，但需仔细验证 |
| **量化精度损失** | 嵌入质量下降 | 提供 `validate_quantized_embeddings()` 验证 |
| **漂移检测误报** | 频繁触发环境适应 | 3σ 阈值 + 持续帧数确认 |
| **内存占用** | 大索引时内存高 | 当前无持久化，需定期清理 |

### 6.2 边界条件

1. **空索引搜索**：`FingerprintIndex::search()` 在空索引时返回空结果
2. **零向量输入**：`l2_normalize()` 对接近零向量有保护（norm > 1e-10）
3. **温度参数**：`info_nce_loss()` 自动限制 temperature >= 1e-6 避免除零
4. **LoRA 秩**：`LoraAdapter` 创建时 rank >= 1，否则 scale 无穷大

### 6.3 改进建议

#### 短期（高优先级）

1. **HNSW 索引替换**：
   ```rust
   // 当前：O(N) 暴力搜索
   pub fn search(&self, query: &[f32], top_k: usize) -> Vec<SearchResult>
   
   // 建议：集成 hnsw_rs 或类似库实现 O(log N)
   ```

2. **批量嵌入提取优化**：
   ```rust
   // 当前：逐个处理
   pub fn extract_batch(&mut self, batch: &[Vec<Vec<f32>>]) -> Vec<Vec<f32>>
   
   // 建议：利用 SIMD 或并行处理加速
   ```

3. **持久化指纹索引**：
   ```rust
   impl FingerprintIndex {
       pub fn save(&self, path: &Path) -> Result<(), io::Error>;
       pub fn load(path: &Path) -> Result<Self, io::Error>;
   }
   ```

#### 中期（中优先级）

4. **动态温度调整**：
   - 实现温度退火策略，训练初期高温度，后期低温度
   - 自适应温度基于批次难度

5. **多尺度嵌入**：
   - 支持不同 d_proj 的多层嵌入
   - 粗粒度用于快速检索，细粒度用于精确匹配

6. **增量索引更新**：
   - 支持在线添加/删除条目而不重建索引
   - 实现索引版本控制

#### 长期（低优先级）

7. **GPU 加速**：
   - 矩阵运算使用 GPU（通过 wgpu 或 CUDA）
   - 大批量嵌入提取显著加速

8. **联邦学习支持**：
   - 分布式嵌入学习
   - 隐私保护的对比学习

### 6.4 测试覆盖

当前测试覆盖良好（约 40+ 测试用例），涵盖：
- ✅ ProjectionHead 前向/反向/LoRA
- ✅ InfoNCE 损失计算
- ✅ CsiAugmenter 数据增强
- ✅ FingerprintIndex 插入/搜索/异常检测
- ✅ PoseEncoder 编码
- ✅ EmbeddingExtractor 端到端
- ✅ 量化验证
- ✅ 漂移检测

**建议补充**：
- 大规模索引性能测试（10k+ 条目）
- 并发访问测试（多线程安全）
- 长时间运行稳定性测试
