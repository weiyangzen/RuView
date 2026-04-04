# translator.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`translator.rs` 是 `wifi-densepose-nn` crate 的**模态转换模块**，实现 CSI（Channel State Information）到视觉特征空间的转换。这是 WiFi-DensePose 系统的核心创新点，实现了从无线信号到人体姿态的跨模态映射。

### 1.2 应用场景
1. **CSI 特征提取**：将 WiFi CSI 数据转换为 DensePose 可用的视觉特征
2. **端到端推理**：与 `DensePoseHead` 组合完成 CSI → 姿态估计
3. **废墟救援**：`wifi-densepose-mat` 中用于检测被困人员位置
4. **多模态融合**：作为信号域到图像域的桥梁

### 1.3 架构角色
```
CSI Data (WiFi Signal)
       │
       ▼
┌─────────────────────────────────────┐
│      ModalityTranslator             │
│  ┌─────────────┐  ┌─────────────┐  │
│  │   Encoder   │→ │  Attention  │  │
│  │  (CNN)      │  │  (Optional) │  │
│  └─────────────┘  └─────────────┘  │
│           │                        │
│           ▼                        │
│  ┌─────────────┐                   │
│  │   Decoder   │                   │
│  │ (Deconv)    │                   │
│  └─────────────┘                   │
└─────────────────────────────────────┘
       │
       ▼
Visual Features (Compatible with DensePose)
       │
       ▼
DensePoseHead → Pose Estimation
```

---

## 2. 功能点目的

### 2.1 核心组件

| 组件 | 目的 | 关键特性 |
|------|------|---------|
| `TranslatorConfig` | 网络配置 | 通道数、卷积参数、注意力开关 |
| `ModalityTranslator` | 转换器主体 | 编码器-解码器架构 |
| `TranslatorOutput` | 输出封装 | 特征图、编码器特征、注意力权重 |
| `TranslatorWeights` | 权重容器 | 编码器/解码器/注意力权重 |
| `ConvBlockWeights` | 卷积块权重 | Conv + Norm 参数 |
| `AttentionWeights` | 注意力权重 | Q/K/V/O 投影矩阵 |

### 2.2 配置参数

```rust
pub struct TranslatorConfig {
    pub input_channels: usize,        // CSI 特征维度（默认 128）
    pub hidden_channels: Vec<usize>,  // 隐藏层 [256, 512, 256]
    pub output_channels: usize,       // 视觉特征维度（默认 256）
    pub kernel_size: usize,           // 卷积核（默认 3）
    pub stride: usize,                // 步长（默认 1）
    pub padding: usize,               // 填充（默认 1）
    pub dropout_rate: f32,            // Dropout（默认 0.1）
    pub activation: ActivationType,   // 激活函数（默认 ReLU）
    pub normalization: NormalizationType, // 归一化（默认 BatchNorm）
    pub use_attention: bool,          // 是否使用注意力
    pub attention_heads: usize,       // 注意力头数（默认 8）
}
```

### 2.3 激活函数支持

```rust
pub enum ActivationType {
    ReLU,
    LeakyReLU,  // 负斜率 0.2
    GELU,       // 近似实现
    Sigmoid,
    Tanh,
}
```

### 2.4 归一化类型

```rust
pub enum NormalizationType {
    BatchNorm,
    InstanceNorm,
    LayerNorm,
    None,
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 TranslatorOutput
```rust
pub struct TranslatorOutput {
    pub features: Tensor,                    // 转换后的视觉特征
    pub encoder_features: Option<Vec<Tensor>>, // 中间层特征（skip connections）
    pub attention_weights: Option<Tensor>,   // 注意力权重（可视化用）
}
```

#### 3.1.2 ConvBlockWeights
```rust
pub struct ConvBlockWeights {
    pub conv_weight: Array4<f32>,           // (out, in, kh, kw)
    pub conv_bias: Option<Array1<f32>>,
    pub norm_gamma: Option<Array1<f32>>,    // 归一化缩放
    pub norm_beta: Option<Array1<f32>>,     // 归一化偏移
    pub running_mean: Option<Array1<f32>>,  // BN 统计量
    pub running_var: Option<Array1<f32>>,
}
```

#### 3.1.3 AttentionWeights
```rust
pub struct AttentionWeights {
    pub query_weight: Array2<f32>,    // Q 投影
    pub key_weight: Array2<f32>,      // K 投影
    pub value_weight: Array2<f32>,    // V 投影
    pub output_weight: Array2<f32>,   // 输出投影
    pub output_bias: Array1<f32>,     // 输出偏置
}
```

### 3.2 关键流程

#### 3.2.1 前向传播流程
```rust
fn forward_native(&self, input: &Tensor) -> NnResult<TranslatorOutput> {
    let weights = self.weights.as_ref().ok_or_else(...)?;
    let input_arr = input.as_array4()?;
    let (batch, _channels, height, width) = input_arr.dim();

    // 1. 编码器路径
    let mut encoder_outputs = Vec::new();
    let mut current = input_arr.clone();

    for (i, block_weights) in weights.encoder.iter().enumerate() {
        // 第一层使用配置 stride，后续层下采样 2x
        let stride = if i == 0 { self.config.stride } else { 2 };
        current = self.apply_conv_block(&current, block_weights, stride)?;
        current = self.apply_activation(&current);
        encoder_outputs.push(Tensor::Float4D(current.clone()));
    }

    // 2. 注意力（如果启用）
    let attention_weights = if self.config.use_attention {
        if let Some(ref attn_weights) = weights.attention {
            let (attended, attn_w) = self.apply_attention(&current, attn_weights)?;
            current = attended;
            Some(Tensor::Float4D(attn_w))
        } else {
            None
        }
    } else {
        None
    };

    // 3. 解码器路径
    for block_weights in &weights.decoder {
        current = self.apply_deconv_block(&current, block_weights)?;
        current = self.apply_activation(&current);
    }

    // 4. 最终 Tanh 归一化
    current = current.mapv(|x| x.tanh());

    Ok(TranslatorOutput {
        features: Tensor::Float4D(current),
        encoder_features: Some(encoder_outputs),
        attention_weights,
    })
}
```

#### 3.2.2 卷积块实现
```rust
fn apply_conv_block(
    &self,
    input: &Array4<f32>,
    weights: &ConvBlockWeights,
    stride: usize,
) -> NnResult<Array4<f32>> {
    let (batch, in_channels, in_height, in_width) = input.dim();
    let (out_channels, _, kernel_h, kernel_w) = weights.conv_weight.dim();

    // 计算输出尺寸
    let out_height = (in_height + 2 * self.config.padding - kernel_h) / stride + 1;
    let out_width = (in_width + 2 * self.config.padding - kernel_w) / stride + 1;

    let mut output = Array4::zeros((batch, out_channels, out_height, out_width));

    // 朴素 strided 卷积实现
    for b in 0..batch {
        for oc in 0..out_channels {
            for oh in 0..out_height {
                for ow in 0..out_width {
                    let mut sum = 0.0f32;
                    for ic in 0..in_channels {
                        for kh in 0..kernel_h {
                            for kw in 0..kernel_w {
                                let ih = oh * stride + kh;
                                let iw = ow * stride + kw;
                                if ih >= self.config.padding
                                    && ih < in_height + self.config.padding
                                    && iw >= self.config.padding
                                    && iw < in_width + self.config.padding
                                {
                                    let input_val = input[[b, ic, ih - pad, iw - pad]];
                                    sum += input_val * weights.conv_weight[[oc, ic, kh, kw]];
                                }
                            }
                        }
                    }
                    if let Some(ref bias) = weights.conv_bias {
                        sum += bias[oc];
                    }
                    output[[b, oc, oh, ow]] = sum;
                }
            }
        }
    }

    // 应用归一化
    self.apply_normalization(&mut output, weights);
    Ok(output)
}
```

#### 3.2.3 反卷积（上采样）实现
```rust
fn apply_deconv_block(
    &self,
    input: &Array4<f32>,
    weights: &ConvBlockWeights,
) -> NnResult<Array4<f32>> {
    let (batch, in_channels, in_height, in_width) = input.dim();
    let (out_channels, _, kernel_h, kernel_w) = weights.conv_weight.dim();

    // 2x 上采样
    let out_height = in_height * 2;
    let out_width = in_width * 2;

    let mut output = Array4::zeros((batch, out_channels, out_height, out_width));

    // 最近邻上采样 + 卷积近似
    for b in 0..batch {
        for oc in 0..out_channels {
            for oh in 0..out_height {
                for ow in 0..out_width {
                    let ih = oh / 2;
                    let iw = ow / 2;
                    let mut sum = 0.0f32;
                    for ic in 0..in_channels.min(weights.conv_weight.dim().1) {
                        sum += input[[b, ic, ih.min(in_height - 1), iw.min(in_width - 1)]]
                            * weights.conv_weight[[oc, ic, 0, 0]];
                    }
                    if let Some(ref bias) = weights.conv_bias {
                        sum += bias[oc];
                    }
                    output[[b, oc, oh, ow]] = sum;
                }
            }
        }
    }

    Ok(output)
}
```

#### 3.2.4 注意力实现（简化版）
```rust
fn apply_attention(
    &self,
    input: &Array4<f32>,
    weights: &AttentionWeights,
) -> NnResult<(Array4<f32>, Array4<f32>)> {
    let (batch, channels, height, width) = input.dim();
    let seq_len = height * width;

    // 展平空间维度
    let mut flat = ndarray::Array2::zeros((batch, seq_len * channels));
    for b in 0..batch {
        for h in 0..height {
            for w in 0..width {
                for c in 0..channels {
                    flat[[b, (h * width + w) * channels + c]] = input[[b, c, h, w]];
                }
            }
        }
    }

    // 简化实现：返回输入不变，注意力权重为均匀分布
    let attention_weights = Array4::from_elem(
        (batch, self.config.attention_heads, seq_len, seq_len),
        1.0 / seq_len as f32
    );

    Ok((input.clone(), attention_weights))
}
```
注意：当前注意力实现是占位符，实际应实现完整的 Multi-Head Self-Attention。

#### 3.2.5 损失计算
```rust
pub fn compute_loss(
    &self,
    predicted: &Tensor,
    target: &Tensor,
    loss_type: LossType
) -> NnResult<f32> {
    let pred_arr = predicted.as_array4()?;
    let target_arr = target.as_array4()?;

    if pred_arr.dim() != target_arr.dim() {
        return Err(NnError::shape_mismatch(...));
    }

    let n = pred_arr.len() as f32;
    let loss = match loss_type {
        LossType::MSE => {
            pred_arr.iter()
                .zip(target_arr.iter())
                .map(|(p, t)| (p - t).powi(2))
                .sum::<f32>() / n
        }
        LossType::L1 => {
            pred_arr.iter()
                .zip(target_arr.iter())
                .map(|(p, t)| (p - t).abs())
                .sum::<f32>() / n
        }
        LossType::SmoothL1 => {
            pred_arr.iter()
                .zip(target_arr.iter())
                .map(|(p, t)| {
                    let diff = (p - t).abs();
                    if diff < 1.0 { 0.5 * diff.powi(2) } else { diff - 0.5 }
                })
                .sum::<f32>() / n
        }
    };

    Ok(loss)
}
```

### 3.3 激活函数实现

```rust
fn apply_activation(&self, input: &Array4<f32>) -> Array4<f32> {
    match self.config.activation {
        ActivationType::ReLU => input.mapv(|x| x.max(0.0)),
        ActivationType::LeakyReLU => input.mapv(|x| if x > 0.0 { x } else { 0.2 * x }),
        ActivationType::GELU => {
            // GELU 近似实现
            input.mapv(|x| 0.5 * x * (1.0 + (0.7978845608 * (x + 0.044715 * x.powi(3))).tanh()))
        }
        ActivationType::Sigmoid => input.mapv(|x| 1.0 / (1.0 + (-x).exp())),
        ActivationType::Tanh => input.mapv(|x| x.tanh()),
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖模块 | 用途 | 关键引用 |
|---------|------|---------|
| `error.rs` | 错误类型 | `NnError`, `NnResult` |
| `tensor.rs` | 张量操作 | `Tensor`, `TensorShape`, `TensorStats` |

### 4.2 外部调用方
| 调用方 | 路径 | 用途 |
|-------|------|------|
| `inference.rs` | `WiFiDensePosePipeline` | 组合 Translator + DensePose |
| `lib.rs` | 公共导出 | `pub use translator::{...}` |
| `inference_bench.rs` | 基准测试 | 性能测试 |

### 4.3 关键代码路径
```
translator.rs
├── TranslatorConfig                    [行 14-167]
│   ├── default_* 函数                  [行 48-74]
│   ├── impl Default                    [行 104-120]
│   ├── new()                           [行 123-131]
│   ├── with_attention()                [行 133-138]
│   ├── with_activation()               [行 140-144]
│   ├── validate()                      [行 146-161]
│   └── bottleneck_dim()                [行 163-166]
├── ActivationType                      [行 76-90]
├── NormalizationType                   [行 92-103]
├── TranslatorOutput                    [行 169-179]
├── TranslatorWeights                   [行 181-190]
├── ConvBlockWeights                    [行 192-207]
├── AttentionWeights                    [行 209-222]
├── ModalityTranslator                  [行 224-639]
│   ├── new()                           [行 231-239]
│   ├── with_weights()                  [行 241-248]
│   ├── forward()                       [行 285-297]
│   ├── encode()                        [行 299-316]
│   ├── decode()                        [行 318-338]
│   ├── forward_native()                [行 340-387]
│   ├── apply_conv_block()              [行 407-458]
│   ├── apply_deconv_block()            [行 460-497]
│   ├── apply_normalization()           [行 499-522]
│   ├── apply_activation()              [行 524-536]
│   ├── apply_attention()               [行 538-563]
│   ├── compute_loss()                  [行 565-613]
│   └── get_intermediate_features()     [行 621-638]
├── LossType                            [行 641-650]
└── Tests                               [行 652-739]
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖
| Crate | 用途 | 特征 |
|-------|------|------|
| `ndarray` | 多维数组 | `Array4`, `Array2`, `Array1` |
| `serde` | 配置序列化 | `Serialize`, `Deserialize` |

### 5.2 与 densepose.rs 的关系
```rust
// inference.rs 中的流水线组合
pub struct WiFiDensePosePipeline<B: Backend> {
    translator_backend: B,    // 执行 ModalityTranslator
    densepose_backend: B,     // 执行 DensePoseHead
    translator_config: TranslatorConfig,
    densepose_config: DensePoseConfig,
    options: InferenceOptions,
}
```

### 5.3 与 inference.rs 的集成
```rust
// inference.rs 中的 EngineBuilder
pub fn build_mock(self) -> InferenceEngine<MockBackend> {
    let backend = MockBackend::new("mock")
        .with_input("input".to_string(), TensorShape::new(vec![1, 128, 64, 64]))
        .with_output("output".to_string(), TensorShape::new(vec![1, 256, 64, 64]));
    InferenceEngine::new(backend, self.options)
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 功能限制
| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| 注意力未实现 | **高** | `apply_attention` 是占位符，返回均匀权重 |
| 反卷积简化 | 中 | 使用最近邻近似，非真正转置卷积 |
| 无 Skip Connection | 中 | 编码器特征未在解码器中使用 |
| 单尺度处理 | 低 | 无多尺度特征融合 |

#### 6.1.2 性能风险
| 风险点 | 说明 |
|-------|------|
| 朴素卷积 | 6 重循环实现，无优化 |
| 内存拷贝 | 多次 `clone()` 操作 |
| 无批归一化融合 | Conv + BN 未融合为单层 |

### 6.2 改进建议

#### 6.2.1 完整注意力实现
```rust
fn apply_attention(
    &self,
    input: &Array4<f32>,
    weights: &AttentionWeights,
) -> NnResult<(Array4<f32>, Array4<f32>)> {
    let (batch, channels, height, width) = input.dim();
    let seq_len = height * width;
    let head_dim = channels / self.config.attention_heads;

    // 展平并投影
    let q = input.dot(&weights.query_weight);  // (batch, seq, channels)
    let k = input.dot(&weights.key_weight);
    let v = input.dot(&weights.value_weight);

    // 分头
    let q = q.reshape((batch, self.config.attention_heads, seq_len, head_dim));
    let k = k.reshape((batch, self.config.attention_heads, seq_len, head_dim));
    let v = v.reshape((batch, self.config.attention_heads, seq_len, head_dim));

    // 计算注意力分数
    let scores = q.dot(&k.t()) / (head_dim as f32).sqrt();
    let attn_weights = softmax(&scores, axis=-1);

    // 应用注意力
    let attended = attn_weights.dot(&v);

    // 输出投影
    let output = attended.reshape((batch, seq_len, channels))
        .dot(&weights.output_weight) + &weights.output_bias;

    Ok((output.reshape((batch, channels, height, width)), attn_weights))
}
```

#### 6.2.2 真正的转置卷积
```rust
fn apply_deconv_block_real(
    &self,
    input: &Array4<f32>,
    weights: &ConvBlockWeights,
) -> NnResult<Array4<f32>> {
    // 使用真正的转置卷积（反卷积）
    // output_size = (input_size - 1) * stride - 2 * padding + kernel_size
    let stride = 2;
    let (batch, in_c, in_h, in_w) = input.dim();
    let (out_c, _, kh, kw) = weights.conv_weight.dim();

    let out_h = (in_h - 1) * stride + kh;
    let out_w = (in_w - 1) * stride + kw;

    let mut output = Array4::zeros((batch, out_c, out_h, out_w));

    // 转置卷积运算
    for b in 0..batch {
        for ic in 0..in_c {
            for ih in 0..in_h {
                for iw in 0..in_w {
                    let input_val = input[[b, ic, ih, iw]];
                    for oc in 0..out_c {
                        for kh_idx in 0..kh {
                            for kw_idx in 0..kw {
                                let oh = ih * stride + kh_idx;
                                let ow = iw * stride + kw_idx;
                                output[[b, oc, oh, ow]] += input_val
                                    * weights.conv_weight[[oc, ic, kh_idx, kw_idx]];
                            }
                        }
                    }
                }
            }
        }
    }

    Ok(output)
}
```

#### 6.2.3 Skip Connections
```rust
fn forward_native(&self, input: &Tensor) -> NnResult<TranslatorOutput> {
    // ... 编码器 ...

    // 解码器使用 skip connections
    for (i, block_weights) in weights.decoder.iter().enumerate() {
        // 上采样
        current = self.apply_deconv_block(&current, block_weights)?;

        // 添加 skip connection
        if let Some(ref encoder_feat) = encoder_outputs.get(
            encoder_outputs.len() - 1 - i
        ) {
            let encoder_arr = encoder_feat.as_array4()?;
            // 调整尺寸后相加
            current = current + encoder_arr;
        }

        current = self.apply_activation(&current);
    }
    // ...
}
```

#### 6.2.4 配置验证增强
```rust
impl TranslatorConfig {
    pub fn validate(&self) -> NnResult<()> {
        // 现有验证 ...

        // 新增验证
        if self.use_attention {
            if self.hidden_channels.last().unwrap() % self.attention_heads != 0 {
                return Err(NnError::config(
                    "Hidden channels must be divisible by attention heads"
                ));
            }
        }

        // 检查 kernel_size 和 padding 兼容性
        if self.padding >= self.kernel_size {
            return Err(NnError::config(
                "Padding must be less than kernel_size"
            ));
        }

        Ok(())
    }
}
```

### 6.3 测试覆盖
当前测试覆盖：
- ✅ 配置验证
- ✅ 创建和权重检查
- ✅ Mock 前向传播
- ✅ 编码/解码错误处理
- ✅ 激活函数配置
- ✅ 损失计算（MSE, L1）
- ❌ 真实权重前向传播
- ❌ 注意力机制（未实现）
- ❌ 数值梯度检查
- ❌ 与 PyTorch 输出对比

### 6.4 生产环境建议
1. **预训练权重**：需要与 PyTorch 训练代码对接权重格式
2. **量化支持**：考虑 INT8 量化减少推理延迟
3. **动态形状**：支持可变输入尺寸
4. **缓存机制**：缓存编码器特征用于多帧处理
