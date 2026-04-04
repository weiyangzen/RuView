# debris_model.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/ml/debris_model.rs`
- **大小**: 25,817 bytes
- **所属模块**: `wifi-densepose-mat` crate 的 ML 子模块
- **主要功能**: 基于 ONNX 的废墟穿透模型，用于材料分类和深度预测

---

## 一、场景与职责

### 1.1 应用场景

`debris_model.rs` 实现了一个专门用于灾难救援场景的机器学习模型，主要解决以下问题：

1. **废墟材料识别**: 在地震、坍塌等灾难现场，通过 WiFi CSI 信号分析穿透的障碍物材料类型（混凝土、木材、金属等）
2. **信号衰减预测**: 预测 WiFi 信号穿透不同材料时的衰减程度，帮助评估探测可行性
3. **穿透深度估计**: 估计信号穿透废墟的深度，为救援决策提供参考

### 1.2 核心职责

- **材料分类**: 将检测到的材料分为 8 种类型（混凝土、木材、金属、玻璃、砖块、石膏板、混合材料、未知）
- **衰减建模**: 基于材料特性计算信号衰减（dB）
- **不确定性量化**: 提供预测结果的可信度评估
- **ONNX 推理支持**: 支持神经网络模型推理，同时提供规则回退机制

---

## 二、功能点目的

### 2.1 材料类型枚举 (`MaterialType`)

```rust
pub enum MaterialType {
    Concrete,  // 钢筋混凝土（高衰减）
    Wood,      // 木材（中等衰减）
    Metal,     // 金属/钢材（极高衰减，反射性强）
    Glass,     // 玻璃（低衰减）
    Brick,     // 砖块/砌体（高衰减）
    Drywall,   // 石膏板（低衰减）
    Mixed,     // 混合/复合材料
    Unknown,   // 未知材料类型
}
```

**设计目的**: 
- 为不同材料提供预定义的 RF（射频）特性参数
- 支持从模型输出索引到材料类型的映射
- 提供典型衰减系数和延迟扩展值作为先验知识

### 2.2 废墟分类结果 (`DebrisClassification`)

**功能**:
- 存储主要材料类型和置信度
- 支持复合材料检测（多个高概率类别）
- 估计层数（基于概率分布的熵计算）
- 提供次要材料识别

**层数估计算法**:
```rust
fn estimate_layers(probabilities: &[f32]) -> u8 {
    // 使用香农熵衡量概率分布的均匀性
    // 更均匀的分布 = 更多层数
    let entropy: f32 = probabilities.iter()
        .filter(|&&p| p > 0.01)
        .map(|&p| -p * p.ln())
        .sum();
    // 映射到 1-5 层
    (1.0 + normalized_entropy * 4.0).round() as u8
}
```

### 2.3 衰减预测 (`AttenuationPrediction`)

**功能**:
- 计算总衰减（dB）
- 计算每米衰减率
- 提供不确定性估计
- 支持深度相关信号预测

### 2.4 特征提取器 (`DebrisFeatureExtractor`)

**功能**:
- 从 `DebrisFeatures` 提取 2D 特征向量（用于传统 ML 模型）
- 提取时空特征 4D 张量（用于 CNN 模型）
- 支持可配置的子载波数量和窗口大小

**输出格式**:
- 2D 特征: `[batch=1, features]` 
- 4D 张量: `[batch=1, channels=2, height=subcarriers, width=1]`
  - Channel 0: 幅度衰减
  - Channel 1: 相位偏移

### 2.5 废墟模型 (`DebrisModel`)

**核心功能**:

1. **模型加载**:
   - `from_onnx()`: 从 ONNX 文件加载模型
   - `from_bytes()`: 从内存字节加载模型
   - `rule_based()`: 创建纯规则基模型（无 ONNX 依赖）

2. **材料分类**:
   - 优先使用 ONNX 模型推理
   - 失败时回退到规则基分类

3. **衰减预测**:
   - 基于材料类型和测量特征计算衰减
   - 考虑层数因子和复合材料因子

4. **深度估计**:
   - 结合相干带宽、延迟扩展和衰减信息
   - 使用加权组合算法
   - 输出范围限制在 0.1-10 米

---

## 三、具体技术实现

### 3.1 关键数据结构

#### 3.1.1 材料分类权重

```rust
struct MaterialClassificationWeights {
    attenuation_weights: [f32; 8],  // 衰减特征权重
    delay_weights: [f32; 8],        // 延迟扩展权重
    coherence_weights: [f32; 8],    // 相干带宽权重
    biases: [f32; 8],               // 偏置项
}
```

**预计算权重**（基于材料 RF 特性）:
| 材料 | 衰减权重 | 延迟权重 | 相干权重 | 偏置 |
|------|----------|----------|----------|------|
| Concrete | 0.8 | 0.7 | 0.3 | -0.5 |
| Wood | 0.3 | 0.2 | 0.7 | 0.2 |
| Metal | 0.95 | 0.9 | 0.1 | -0.8 |
| Glass | 0.1 | 0.1 | 0.9 | 0.5 |
| Brick | 0.6 | 0.5 | 0.4 | -0.3 |
| Drywall | 0.15 | 0.1 | 0.8 | 0.3 |
| Mixed | 0.5 | 0.4 | 0.5 | 0.0 |
| Unknown | 0.4 | 0.3 | 0.5 | 0.0 |

#### 3.1.2 典型材料 RF 参数

| 材料 | 典型衰减 (dB/m) | 典型延迟扩展 (ns) |
|------|-----------------|-------------------|
| Concrete | 25.0 | 150.0 |
| Wood | 8.0 | 50.0 |
| Metal | 50.0 | 200.0 |
| Glass | 3.0 | 20.0 |
| Brick | 18.0 | 100.0 |
| Drywall | 4.0 | 30.0 |
| Mixed | 15.0 | 80.0 |
| Unknown | 12.0 | 60.0 |

### 3.2 关键流程

#### 3.2.1 ONNX 推理流程

```rust
async fn classify_onnx(&self, features: &DebrisFeatures, session: &Arc<RwLock<OnnxSession>>) 
    -> MlResult<DebrisClassification> {
    // 1. 特征提取
    let input_features = self.feature_extractor.extract(features)?;
    
    // 2. 构建 4D 输入张量 [1, 1, 1, features]
    let input_array = Array4::from_shape_vec((1, 1, 1, input_features.len()), ...)?;
    let input_tensor = Tensor::Float4D(input_array);
    
    // 3. 准备输入 HashMap
    let mut inputs = HashMap::new();
    inputs.insert("input".to_string(), input_tensor);
    
    // 4. 执行推理
    let outputs = session.write().run(inputs)?;
    
    // 5. 提取分类概率并 Softmax 归一化
    let probabilities = outputs.get("material_probs").ok_or(...)?;
    // ... Softmax 计算
    
    // 6. 构建分类结果
    Ok(DebrisClassification::new(probs))
}
```

#### 3.2.2 规则基分类流程

```rust
fn classify_rules(&self, features: &DebrisFeatures) -> MlResult<DebrisClassification> {
    // 1. 归一化输入特征
    let attenuation_score = (features.snr_db.abs() / 30.0).min(1.0);
    let delay_score = (features.delay_spread / 200.0).min(1.0);
    let coherence_score = (features.coherence_bandwidth / 20.0).min(1.0);
    let stability_score = features.temporal_stability;
    
    // 2. 计算各类别加权分数
    for i in 0..8 {
        scores[i] = weights.attenuation_weights[i] * attenuation_score
            + weights.delay_weights[i] * delay_score
            + weights.coherence_weights[i] * (1.0 - coherence_score)
            + weights.biases[i]
            + 0.1 * stability_score;
    }
    
    // 3. Softmax 转换为概率
    // 4. 构建分类结果
}
```

#### 3.2.3 深度估计算法

```rust
fn estimate_depth_internal(&self, features: &DebrisFeatures, attenuation_db: f32) -> f32 {
    // 基于相干带宽的深度估计
    // 较小的相干带宽 = 更多多径 = 更深穿透
    let cb_depth = (20.0 - features.coherence_bandwidth) / 5.0;
    
    // 基于延迟扩展的深度估计
    let ds_depth = features.delay_spread / 100.0;
    
    // 基于衰减的深度估计（假设典型材料）
    let att_depth = attenuation_db / 15.0;
    
    // 加权组合
    let depth = 0.3 * cb_depth + 0.3 * ds_depth + 0.4 * att_depth;
    
    // 限制在合理范围
    depth.clamp(0.1, 10.0)
}
```

#### 3.2.4 不确定性计算

```rust
fn calculate_depth_uncertainty(&self, features: &DebrisFeatures, depth: f32, confidence: f32) -> f32 {
    let base_uncertainty = depth * 0.2;  // 基础不确定性 20%
    
    // 时间稳定性因子（不稳定 = 更不确定）
    let stability_factor = 1.0 + (1.0 - features.temporal_stability) * 0.5;
    
    // 置信度因子（低置信度 = 更不确定）
    let confidence_factor = 1.0 + (1.0 - confidence) * 0.5;
    
    // 多径丰富度因子（多径多 = 更难估计）
    let multipath_factor = 1.0 + features.multipath_richness * 0.3;
    
    base_uncertainty * stability_factor * confidence_factor * multipath_factor
}
```

### 3.3 配置参数

```rust
pub struct DebrisModelConfig {
    pub use_gpu: bool,              // 是否使用 GPU 推理
    pub num_threads: usize,         // 推理线程数（默认 4）
    pub confidence_threshold: f32,  // 最小置信度阈值（默认 0.5）
}
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖

| 引用 | 路径 | 用途 |
|------|------|------|
| `DebrisFeatures` | `ml/mod.rs` | 输入特征结构体 |
| `DepthEstimate` | `ml/mod.rs` | 深度估计结果 |
| `MlError`, `MlResult` | `ml/mod.rs` | 错误类型和结果 |
| `CsiDataBuffer` | `detection/mod.rs` | CSI 数据缓冲区（测试用） |

### 4.2 外部依赖

| 引用 | Crate | 用途 |
|------|-------|------|
| `OnnxBackend`, `OnnxSession` | `wifi-densepose-nn` | ONNX 推理后端 |
| `InferenceOptions` | `wifi-densepose-nn` | 推理配置 |
| `Tensor`, `TensorShape` | `wifi-densepose-nn` | 张量类型 |
| `Array2`, `Array4` | `ndarray` | 多维数组 |
| `#[instrument]` | `tracing` | 日志追踪 |

### 4.3 调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                    DetectionPipeline                        │
│                    (detection/pipeline.rs)                  │
└───────────────────────┬─────────────────────────────────────┘
                        │ uses
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                   MlDetectionPipeline                       │
│                      (ml/mod.rs)                            │
└───────────────────────┬─────────────────────────────────────┘
                        │ uses (optional)
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                      DebrisModel                            │
│                   (ml/debris_model.rs)                      │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   classify   │  │   predict    │  │   estimate   │      │
│  │   (async)    │  │  attenuation │  │    depth     │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
│         ▼                 ▼                 ▼               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              DebrisFeatureExtractor                   │  │
│  └──────────────────────────────────────────────────────┘  │
│         │                                                 │
│         ▼ (if onnx feature enabled)                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              wifi-densepose-nn (ONNX)                 │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 五、依赖与外部交互

### 5.1 编译时特性

| 特性 | 说明 |
|------|------|
| `onnx` | 启用 ONNX 推理支持。禁用时仅使用规则基分类 |

### 5.2 外部 Crate 依赖

```toml
[dependencies]
ndarray = "..."           # 多维数组操作
thiserror = "..."         # 错误处理
tracing = "..."           # 日志追踪
wifi-densepose-nn = "..." # 神经网络推理（可选，需 onnx feature）
```

### 5.3 模型文件格式

- **输入**: ONNX 格式模型文件（.onnx）
- **输入节点**: `"input"` - 4D 浮点张量 `[batch, 1, 1, features]`
- **输出节点**: `"material_probs"` - 材料分类概率

### 5.4 与 wifi-densepose-nn 的交互

```rust
// 会话创建
let options = InferenceOptions {
    use_gpu: config.use_gpu,
    num_threads: config.num_threads,
    ..Default::default()
};
let session = OnnxSession::from_file(path, &options)?;

// 推理执行
let outputs = session.run(inputs)?;
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 ONNX 推理代码存在编译问题

**问题**: `classify_onnx` 方法中使用了未导入的 `HashMap` 和 `RwLock`

```rust
// 代码片段（第500-505行）
let mut inputs = HashMap::new();  // HashMap 未导入
inputs.insert("input".to_string(), input_tensor);

let outputs = session.write().run(inputs)  // write() 返回 RwLockWriteGuard
    .map_err(|e| MlError::NeuralNetwork(e))?;
```

**影响**: 
- 启用 `onnx` 特性时编译失败
- 缺少 `use std::collections::HashMap`
- 缺少 `use std::sync::Arc` 和 `use parking_lot::RwLock`

#### 6.1.2 特征提取维度不匹配

**问题**: `extract()` 方法返回的 2D 数组长度与 `extract_spatial_temporal()` 不一致

```rust
// extract() 返回 shape [1, 256]
// extract_spatial_temporal() 返回 shape [1, 2, 64, 1]
// 但 classify_onnx 尝试使用 extract() 的结果构建 4D 张量
```

#### 6.1.3 复合材料检测阈值硬编码

```rust
let high_prob_count = probabilities.iter()
    .filter(|&&p| p > 0.2)  // 硬编码阈值 0.2
    .count();
let is_composite = high_prob_count > 1 && max_prob < 0.7;  // 硬编码阈值 0.7
```

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 空特征向量 | 错误返回 | `FeatureExtractionFailed` |
| 模型文件不存在 | 警告日志 + 回退 | 使用规则基分类 |
| ONNX 加载失败 | 警告日志 + 回退 | 使用规则基分类 |
| 深度 < 0.1m | 钳制到 0.1m | `clamp(0.1, 10.0)` |
| 深度 > 10m | 钳制到 10m | `clamp(0.1, 10.0)` |
| SNR = 0 | 默认高 SNR | 返回 30.0 dB |

### 6.3 改进建议

#### 6.3.1 修复编译问题

```rust
// 在文件顶部添加缺失的导入
#[cfg(feature = "onnx")]
use std::collections::HashMap;
#[cfg(feature = "onnx")]
use std::sync::Arc;
#[cfg(feature = "onnx")]
use parking_lot::RwLock;
```

#### 6.3.2 统一特征提取接口

建议将 `extract()` 和 `extract_spatial_temporal()` 统一，或明确区分它们的使用场景：

```rust
pub enum ExtractedFeatures {
    Flat(Array2<f32>),      // 用于全连接层
    SpatialTemporal(Array4<f32>),  // 用于 CNN
}
```

#### 6.3.3 添加模型热更新支持

```rust
impl DebrisModel {
    pub async fn reload_model<P: AsRef<Path>>(&mut self, path: P) -> MlResult<()> {
        // 支持运行时模型更新
    }
}
```

#### 6.3.4 增加更多材料类型

考虑添加：
- `Water` / `WetConcrete` - 湿润材料（RF 特性差异大）
- `Fabric` / `Clothing` - 纺织品
- `Plastic` - 塑料

#### 6.3.5 优化深度估计算法

当前算法使用固定权重（0.3, 0.3, 0.4），建议：
- 基于材料类型动态调整权重
- 添加机器学习回归模型替代启发式公式
- 考虑温度、湿度等环境因素

#### 6.3.6 添加缓存机制

对于连续帧的分类，可以缓存特征提取结果：

```rust
pub struct DebrisModel {
    // ...
    feature_cache: Option<DebrisFeatures>,
    cache_timestamp: Instant,
}
```

#### 6.3.7 增强测试覆盖

当前测试主要覆盖规则基分类，建议添加：
- ONNX 模型加载测试（使用 mock）
- 复合材料检测测试
- 边界条件测试（空输入、极大/极小值）
- 并发安全测试

---

## 七、总结

`debris_model.rs` 是 `wifi-densepose-mat` crate 中负责废墟材料分析的核心模块。它实现了：

1. **双模式推理**: 支持 ONNX 神经网络和规则基回退
2. **多维度分析**: 材料分类、衰减预测、深度估计
3. **不确定性量化**: 提供置信度和置信区间
4. **工程化设计**: 异步 API、错误处理、日志追踪

**关键问题**: ONNX 推理路径存在编译错误，需要修复导入问题才能正常使用神经网络推理功能。在修复前，系统依赖规则基分类，虽然稳定性好但精度可能受限。
