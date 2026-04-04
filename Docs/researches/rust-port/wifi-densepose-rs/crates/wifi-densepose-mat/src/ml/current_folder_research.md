# ML Module Research Document

## 研究范围

本文档研究 `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/ml` 目录下的机器学习模块实现。

**目标文件：**
- `mod.rs` - ML模块核心定义与特征提取
- `debris_model.rs` - 废墟穿透模型（材料分类/深度估计）
- `vital_signs_classifier.rs` - 生命体征分类器

**依赖上下文：**
- `../detection/pipeline.rs` - 检测管道（CSI数据缓冲）
- `../domain/vital_signs.rs` - 生命体征领域模型
- `../../wifi-densepose-nn/` - 神经网络推理crate

---

## 1. 场景与职责

### 1.1 应用场景

该ML模块服务于**大规模伤亡评估工具（MAT - Mass Casualty Assessment Tool）**，核心应用场景包括：

| 场景 | 描述 |
|------|------|
| 地震搜救 | 通过WiFi CSI信号检测废墟下幸存者 |
| 建筑坍塌 | 穿透混凝土/木材/金属等障碍物检测生命体征 |
| 雪崩救援 | 在积雪层下定位被困人员 |
| 矿井事故 | 地下空间人员定位与状态评估 |

### 1.2 模块职责

```
┌─────────────────────────────────────────────────────────────────┐
│                        ML Module                                │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────┐    ┌─────────────────────────────┐    │
│  │   Debris Model      │    │   Vital Signs Classifier    │    │
│  │  (debris_model.rs)  │    │  (vital_signs_classifier.rs)│    │
│  ├─────────────────────┤    ├─────────────────────────────┤    │
│  │ • 材料类型分类      │    │ • 呼吸模式分类              │    │
│  │ • 信号衰减预测      │    │ • 心跳特征检测              │    │
│  │ • 穿透深度估计      │    │ • 运动模式识别              │    │
│  │ • 不确定性量化      │    │ • 不确定性估计(MC Dropout)  │    │
│  └─────────────────────┘    └─────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Feature Extraction (mod.rs)                │   │
│  │  • CSI振幅/相位特征提取  • 频谱分析  • 时序稳定性计算    │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 架构定位

在系统架构中，ML模块位于**检测管道（Detection Pipeline）**的增强层：

```
CSI Data → [传统信号处理] → [ML增强层(本模块)] → [融合决策] → 检测结果
                ↑                    ↑
                │            ONNX模型推理/规则回退
         呼吸/心跳/运动检测      材料分类/深度估计
```

---

## 2. 功能点目的

### 2.1 废墟材料分类（Debris Material Classification）

**目的：** 识别障碍物材料类型以优化信号穿透策略和深度估计精度。

**支持的材料类型：**

| 材料 | 典型衰减(dB/m) | 典型延迟扩展(ns) | 特征 |
|------|---------------|-----------------|------|
| Concrete | 25.0 | 150.0 | 高衰减，强反射 |
| Wood | 8.0 | 50.0 | 中等衰减 |
| Metal | 50.0 | 200.0 | 极高衰减，强反射 |
| Glass | 3.0 | 20.0 | 低衰减 |
| Brick | 18.0 | 100.0 | 高衰减 |
| Drywall | 4.0 | 30.0 | 低衰减 |
| Mixed | 15.0 | 80.0 | 复合材料 |

**代码位置：** `debris_model.rs:49-129`

### 2.2 穿透深度估计（Penetration Depth Estimation）

**目的：** 估计信号穿透废墟的深度，辅助定位幸存者位置。

**估计方法：**
- 基于相干带宽（coherence bandwidth）
- 基于延迟扩展（delay spread）
- 基于信号衰减（attenuation）

**权重组合：** `depth = 0.3*cb_depth + 0.3*ds_depth + 0.4*att_depth`

**代码位置：** `debris_model.rs:619-636`

### 2.3 生命体征分类（Vital Signs Classification）

**目的：** 从CSI信号中识别呼吸、心跳和运动模式。

**呼吸模式分类：**
- Normal（正常，12-20 BPM）
- Shallow（浅呼吸，<10 BPM）
- Labored（呼吸困难，>30 BPM）
- Irregular（不规则）
- Agonal（濒死喘息，<6 BPM）
- Apnea（呼吸暂停）

**心跳分类：**
- 正常心率（60-100 BPM）
- 心动过缓（<60 BPM）
- 心动过速（>100 BPM）

**代码位置：** `vital_signs_classifier.rs:130-204`

### 2.4 不确定性估计（Uncertainty Estimation）

**目的：** 量化模型预测的不确定性，支持决策可靠性评估。

**实现方法：** Monte Carlo Dropout
- Aleatoric不确定性（数据固有噪声）
- Epistemic不确定性（模型知识缺口）

**代码位置：** `vital_signs_classifier.rs:206-247`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 DebrisFeatures（废墟特征）

```rust
// mod.rs:99-117
pub struct DebrisFeatures {
    pub amplitude_attenuation: Vec<f32>,  // 子载波振幅衰减
    pub phase_shifts: Vec<f32>,           // 相位偏移模式
    pub fading_profile: Vec<f32>,         // 频率选择性衰落特性
    pub coherence_bandwidth: f32,         // 相干带宽估计
    pub delay_spread: f32,                // RMS延迟扩展
    pub snr_db: f32,                      // 信噪比估计
    pub multipath_richness: f32,          // 多径丰富度指标
    pub temporal_stability: f32,          // 时序稳定性指标
}
```

#### 3.1.2 VitalSignsFeatures（生命体征特征）

```rust
// vital_signs_classifier.rs:79-98
pub struct VitalSignsFeatures {
    pub amplitude_features: Vec<f32>,     // 时域振幅特征
    pub phase_features: Vec<f32>,         // 时域相位特征
    pub spectral_features: Vec<f32>,      // 频域特征
    pub breathing_band_power: f32,        // 呼吸频段功率(0.1-0.5Hz)
    pub heartbeat_band_power: f32,        // 心跳频段功率(0.8-2.0Hz)
    pub movement_band_power: f32,         // 运动频段功率
    pub signal_quality: f32,              // 信号质量指标
    pub sample_rate: f64,
}
```

#### 3.1.3 不确定性估计

```rust
// vital_signs_classifier.rs:207-215
pub struct UncertaintyEstimate {
    pub aleatoric: f32,      // 数据不确定性
    pub epistemic: f32,      // 模型不确定性
    pub is_reliable: bool,   // 是否可靠（总不确定性<0.3）
}
```

### 3.2 关键流程

#### 3.2.1 特征提取流程

```
CSI Data Buffer
      │
      ▼
┌─────────────────────────────────────┐
│  DebrisFeatures::from_csi()         │
│  (mod.rs:121-160)                   │
├─────────────────────────────────────┤
│ 1. compute_amplitude_features()     │
│    - 均值归一化                     │
│    - 标准差标准化                   │
│                                     │
│ 2. compute_phase_features()         │
│    - 相位差分计算                   │
│    - 相位解缠绕(unwrap)             │
│                                     │
│ 3. compute_fading_profile()         │
│    - 64点FFT                        │
│    - 功率谱提取(前8点)              │
│                                     │
│ 4. estimate_coherence_bandwidth()   │
│    - 自相关计算                     │
│    - 相关系数<0.5的延迟点           │
│                                     │
│ 5. estimate_delay_spread()          │
│    - 功率延迟剖面                   │
│    - RMS延迟计算                    │
│                                     │
│ 6. estimate_snr()                   │
│    - 信号功率/噪声功率              │
│    - dB转换                         │
└─────────────────────────────────────┘
      │
      ▼
  256维特征向量
```

#### 3.2.2 材料分类流程

```
DebrisFeatures
      │
      ▼
┌─────────────────────────────────────┐
│  DebrisModel::classify()            │
│  (debris_model.rs:472-481)          │
├─────────────────────────────────────┤
│ 检查ONNX模型是否加载                │
│      │                              │
│      ├─ 是 → classify_onnx()        │
│      │              │               │
│      │              ▼               │
│      │    ┌──────────────────┐      │
│      │    │ 1. 特征提取      │      │
│      │    │ 2. ONNX推理      │      │
│      │    │ 3. Softmax归一化 │      │
│      │    │ 4. 输出概率分布  │      │
│      │    └──────────────────┘      │
│      │                              │
│      └─ 否 → classify_rules()       │
│                 │                   │
│                 ▼                   │
│    ┌────────────────────────┐       │
│    │ 基于规则的材料分类     │       │
│    │ - 预计算权重矩阵       │       │
│    │ - 特征加权评分         │       │
│    │ - Softmax归一化        │       │
│    └────────────────────────┘       │
└─────────────────────────────────────┘
      │
      ▼
DebrisClassification
```

#### 3.2.3 生命体征分类流程

```
CsiDataBuffer
      │
      ▼
┌─────────────────────────────────────┐
│ VitalSignsClassifier::extract_features()
│ (vital_signs_classifier.rs:454-495) │
├─────────────────────────────────────┤
│ 1. 时域特征提取                     │
│    - 统计特征(均值/方差/偏度/峰度)  │
│    - 过零率                         │
│    - RMS                            │
│                                     │
│ 2. 频域特征提取                     │
│    - 128点FFT                       │
│    - Hann窗                         │
│    - 主导频率                       │
│                                     │
│ 3. 带通滤波                         │
│    - 呼吸带: 0.1-0.5 Hz             │
│    - 心跳带: 0.8-2.0 Hz             │
│    - 计算各带功率                   │
└─────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────┐
│ VitalSignsClassifier::classify()    │
│ (vital_signs_classifier.rs:636-645) │
├─────────────────────────────────────┤
│ 检查ONNX模型                        │
│      │                              │
│      ├─ 是 → classify_onnx()        │
│      │    - MC Dropout采样          │
│      │    - 多次推理聚合            │
│      │    - 不确定性计算            │
│      │                              │
│      └─ 否 → classify_rules()       │
│           - 呼吸规则分类           │
│           - 心跳规则分类           │
│           - 运动规则分类           │
└─────────────────────────────────────┘
      │
      ▼
ClassifierOutput
```

### 3.3 ONNX推理协议

#### 3.3.1 输入张量格式

```rust
// debris_model.rs:491-499
let input_array = Array4::from_shape_vec(
    (1, 1, 1, input_features.len()),  // [batch, channel, height, width]
    input_features,
)?;
let input_tensor = Tensor::Float4D(input_array);
```

#### 3.3.2 输出处理

```rust
// debris_model.rs:507-529
let probabilities = if let Some(output) = outputs.get("material_probs") {
    output.to_vec()?
} else {
    return self.classify_rules(features);  // 回退到规则
};

// Softmax归一化
let max_val = probs.iter().cloned().fold(f32::NEG_INFINITY, f32::max);
let exp_sum: f32 = probs.iter().map(|&x| (x - max_val).exp()).sum();
for p in &mut probs {
    *p = (*p - max_val).exp() / exp_sum;
}
```

### 3.4 规则回退机制

当ONNX模型不可用时，系统使用预计算的权重矩阵进行规则分类：

```rust
// debris_model.rs:364-386
struct MaterialClassificationWeights {
    attenuation_weights: [f32; 8],  // 各材料对衰减特征的敏感度
    delay_weights: [f32; 8],        // 各材料对延迟特征的敏感度
    coherence_weights: [f32; 8],    // 各材料对相干带宽的敏感度
    biases: [f32; 8],               // 偏置项
}

// 预计算权重（基于材料RF特性）
impl Default for MaterialClassificationWeights {
    fn default() -> Self {
        Self {
            attenuation_weights: [0.8, 0.3, 0.95, 0.1, 0.6, 0.15, 0.5, 0.4],
            delay_weights: [0.7, 0.2, 0.9, 0.1, 0.5, 0.1, 0.4, 0.3],
            coherence_weights: [0.3, 0.7, 0.1, 0.9, 0.4, 0.8, 0.5, 0.5],
            biases: [-0.5, 0.2, -0.8, 0.5, -0.3, 0.3, 0.0, 0.0],
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/ml/
├── mod.rs                          # 690行 - 模块定义、特征提取、管道
├── debris_model.rs                 # 764行 - 废墟模型实现
└── vital_signs_classifier.rs       # 1094行 - 生命体征分类器
```

### 4.2 关键代码路径索引

| 功能 | 文件 | 行号 | 函数/结构体 |
|------|------|------|-------------|
| 错误定义 | mod.rs | 42-74 | `MlError` enum |
| 废墟特征 | mod.rs | 99-393 | `DebrisFeatures` |
| 深度估计 | mod.rs | 395-426 | `DepthEstimate` |
| ML配置 | mod.rs | 428-494 | `MlDetectionConfig` |
| ML管道 | mod.rs | 496-588 | `MlDetectionPipeline` |
| 材料类型 | debris_model.rs | 49-129 | `MaterialType` enum |
| 材料分类 | debris_model.rs | 146-221 | `DebrisClassification` |
| 衰减预测 | debris_model.rs | 223-260 | `AttenuationPrediction` |
| 特征提取器 | debris_model.rs | 283-349 | `DebrisFeatureExtractor` |
| 废墟模型 | debris_model.rs | 351-659 | `DebrisModel` |
| ONNX分类 | debris_model.rs | 485-530 | `classify_onnx()` |
| 规则分类 | debris_model.rs | 532-559 | `classify_rules()` |
| 分类器配置 | vital_signs_classifier.rs | 49-77 | `VitalSignsClassifierConfig` |
| 生命体征特征 | vital_signs_classifier.rs | 79-128 | `VitalSignsFeatures` |
| 呼吸分类 | vital_signs_classifier.rs | 130-161 | `BreathingClassification` |
| 心跳分类 | vital_signs_classifier.rs | 163-204 | `HeartbeatClassification` |
| 不确定性 | vital_signs_classifier.rs | 206-247 | `UncertaintyEstimate` |
| 分类器输出 | vital_signs_classifier.rs | 249-281 | `ClassifierOutput` |
| 带通滤波 | vital_signs_classifier.rs | 324-390 | `BandpassFilter` |
| 生命体征分类器 | vital_signs_classifier.rs | 310-962 | `VitalSignsClassifier` |
| 时域特征 | vital_signs_classifier.rs | 497-563 | `extract_time_features()` |
| 频域特征 | vital_signs_classifier.rs | 565-612 | `extract_spectral_features()` |

### 4.3 测试覆盖

| 测试文件 | 测试项 | 描述 |
|----------|--------|------|
| mod.rs | test_debris_features_extraction | 废墟特征提取 |
| mod.rs | test_feature_vector_size | 特征向量尺寸验证(256) |
| mod.rs | test_depth_estimate | 深度估计计算 |
| mod.rs | test_ml_config_builder | 配置构建器 |
| debris_model.rs | test_material_type | 材料类型转换 |
| debris_model.rs | test_debris_classification | 分类结果验证 |
| debris_model.rs | test_composite_detection | 复合材料检测 |
| debris_model.rs | test_rule_based_classification | 规则分类回退 |
| debris_model.rs | test_depth_estimation | 深度估计范围验证 |
| vital_signs_classifier.rs | test_uncertainty_estimate | 不确定性计算 |
| vital_signs_classifier.rs | test_rule_based_classification | 规则分类 |
| vital_signs_classifier.rs | test_bandpass_filter | 带通滤波器 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
ml/
  │
  ├──► ../detection/mod.rs          # CsiDataBuffer 输入数据
  │
  ├──► ../domain/vital_signs.rs     # BreathingType, HeartbeatSignature
  │                                 # MovementType, SignalStrength
  │
  └──► ../../wifi-densepose-nn/     # ONNX推理后端
       ├── OnnxSession
       ├── OnnxBackend
       ├── InferenceOptions
       ├── Tensor
       └── NnError
```

### 5.2 外部crate依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `ndarray` | 多维数组操作 | 0.15 |
| `rustfft` | FFT频谱分析 | 6.1 |
| `num-complex` | 复数运算 | 0.4 |
| `async-trait` | 异步trait | 0.1 |
| `thiserror` | 错误处理 | 1.0 |
| `tracing` | 日志追踪 | 0.1 |
| `parking_lot` | 同步原语 | 0.12 |
| `wifi-densepose-nn` | ONNX推理 | workspace |

### 5.3 调用方关系

```
调用方:
  │
  ├──► ../detection/pipeline.rs
  │    DetectionPipeline::enhance_with_ml()
  │    - 调用 MlDetectionPipeline::process()
  │
  ├──► ../lib.rs
  │    - 导出所有ML类型
  │    - DisasterResponse 集成
  │
  └──► 外部使用者
       - 通过 MlDetectionConfig 配置
       - 通过 MlDetectionPipeline 处理
```

### 5.4 配置集成

```rust
// pipeline.rs:16-34
pub struct DetectionConfig {
    // ... 其他配置
    /// Enable ML-enhanced detection
    pub enable_ml: bool,
    /// ML detection configuration (if enabled)
    pub ml_config: Option<MlDetectionConfig>,
}

// 使用示例
let config = MlDetectionConfig::cpu()
    .with_debris_model("models/debris.onnx")
    .with_vital_model("models/vitals.onnx")
    .with_min_confidence(0.7);
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 ONNX模型依赖风险

**问题：** 代码中多处使用条件编译 `#[cfg(feature = "onnx")]`，但默认特性中未明确启用。

```rust
// debris_model.rs:360-362
#[cfg(feature = "onnx")]
session: Option<Arc<RwLock<OnnxSession>>>,
```

**风险：** 如果编译时未启用 `onnx` 特性，模型将始终回退到规则分类，失去ML优势。

**建议：** 在 `Cargo.toml` 中明确默认启用 `onnx` 特性，或提供清晰的编译文档。

#### 6.1.2 MC Dropout实现不完整

**问题：** Monte Carlo Dropout的不确定性聚合实现为占位符。

```rust
// vital_signs_classifier.rs:686-700
fn aggregate_mc_outputs(
    &self,
    outputs: &[HashMap<String, Tensor>],
    features: &VitalSignsFeatures,
) -> MlResult<ClassifierOutput> {
    // For now, use rule-based if no valid outputs
    if outputs.is_empty() {
        return self.classify_rules(features);
    }
    // This is simplified - full implementation would aggregate all outputs
    self.classify_rules(features)  // 实际未实现聚合逻辑
}
```

**风险：** 不确定性估计可能不准确，影响决策可靠性。

#### 6.1.3 硬编码参数

**问题：** 多处使用硬编码的阈值和权重。

```rust
// debris_model.rs:378-384
attenuation_weights: [0.8, 0.3, 0.95, 0.1, 0.6, 0.15, 0.5, 0.4],
biases: [-0.5, 0.2, -0.8, 0.5, -0.3, 0.3, 0.0, 0.0],

// vital_signs_classifier.rs:430-431
breathing_filter: BandpassFilter::new(0.1, 0.5, 1000.0),
heartbeat_filter: BandpassFilter::new(0.8, 2.0, 1000.0),
```

**风险：** 不同场景下可能需要调整参数，硬编码限制灵活性。

#### 6.1.4 线程安全问题

**问题：** ONNX session使用 `RwLock` 包装，但异步推理可能存在竞争。

```rust
// debris_model.rs:504
let outputs = session.write().run(inputs)
```

**风险：** 高并发场景下可能成为瓶颈。

### 6.2 边界条件

| 边界条件 | 处理 | 代码位置 |
|----------|------|----------|
| 空CSI缓冲 | 返回错误 | mod.rs:122-124 |
| 振幅数组为空 | 返回空向量 | mod.rs:163-166 |
| 相位数组<2 | 返回空向量 | mod.rs:181-184 |
| FFT长度<16 | 返回8个0 | mod.rs:207-209 |
| 深度估计<0.1 | 限制为0.1 | debris_model.rs:635 |
| 深度估计>10 | 限制为10 | debris_model.rs:635 |
| 呼吸率<4 | 返回None | vital_signs_classifier.rs:740-742 |
| 呼吸率>60 | 返回None | vital_signs_classifier.rs:740-742 |
| 心率<30 | 返回None | vital_signs_classifier.rs:860-862 |
| 心率>200 | 返回None | vital_signs_classifier.rs:860-862 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **完善MC Dropout实现**
   ```rust
   // 建议实现真正的方差计算
   fn aggregate_mc_outputs(&self, outputs: &[...]) -> ... {
       // 计算预测均值和方差
       let mean = compute_mean(&predictions);
       let variance = compute_variance(&predictions);
       let aleatoric = compute_aleatoric(&predictions);
       let epistemic = variance - aleatoric;
       // ...
   }
   ```

2. **参数外部化**
   - 将硬编码权重移至配置文件
   - 支持运行时参数调整

3. **增加模型热加载**
   - 支持不重启服务更新模型
   - 实现模型版本管理

#### 6.3.2 中期改进

1. **批处理优化**
   - 当前实现为单样本推理
   - 增加批处理能力提升吞吐量

2. **缓存机制**
   - 缓存特征提取结果
   - 避免重复计算FFT

3. **多模型集成**
   - 支持多个模型投票
   - 动态模型选择

#### 6.3.3 长期改进

1. **在线学习**
   - 支持模型增量更新
   - 根据现场数据微调

2. **模型量化**
   - 支持INT8推理
   - 降低嵌入式设备资源消耗

3. **分布式推理**
   - 支持模型分片
   - 边缘-云协同推理

### 6.4 性能基准

基于代码分析的预期性能特征：

| 操作 | 复杂度 | 预估延迟 | 优化方向 |
|------|--------|----------|----------|
| 特征提取 | O(n log n) | ~5ms | FFT缓存 |
| 规则分类 | O(1) | ~0.1ms | - |
| ONNX推理 | 模型相关 | ~50-200ms | GPU加速 |
| MC Dropout | O(k*n) | ~500ms | 并行采样 |

*注：n=样本数, k=MC采样数*

---

## 7. 总结

该ML模块为WiFi-DensePose MAT系统提供了关键的机器学习增强能力，主要特点：

1. **双模架构**：支持ONNX模型推理和规则回退，保证系统鲁棒性
2. **不确定性量化**：通过MC Dropout提供预测置信度
3. **领域适配**：针对灾难救援场景优化的特征工程
4. **模块化设计**：清晰的trait定义便于扩展新模型

主要限制在于MC Dropout实现不完整和部分硬编码参数，建议在后续迭代中优先解决。
