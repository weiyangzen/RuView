# densepose.rs 深度研究文档

## 场景与职责

`densepose.rs` 是 WiFi-DensePose 神经网络 crate 的核心模块，实现了 DensePose 预测头（DensePose Head）。该模块负责从骨干网络提取的特征图中生成人体部位分割掩码和 UV 坐标预测。

### 核心职责
1. **人体部位分割**：将输入特征映射到 24 个人体部位 + 背景（共 25 类）的分割掩码
2. **UV 坐标回归**：为每个像素预测其在人体表面参数化坐标系中的 (U, V) 坐标
3. **后处理**：将网络输出转换为可用的预测结果，包括置信度计算

### 在项目中的位置
```
WiFi CSI 数据 → ModalityTranslator → DensePoseHead → 人体部位分割 + UV 坐标
```

---

## 功能点目的

### 1. DensePoseConfig - 配置管理
- **目的**：定义 DensePose 头的网络架构参数
- **关键字段**：
  - `input_channels`: 骨干网络输出通道数（默认 256）
  - `num_body_parts`: 人体部位数量（默认 24，不含背景）
  - `num_uv_coordinates`: UV 坐标维度（默认 2）
  - `hidden_channels`: 共享卷积层通道配置（默认 [128, 64]）
  - `use_fpn`: 是否使用特征金字塔网络
  - `output_stride`: 输出步长（默认 4）

### 2. DensePoseHead - 预测头实现
- **目的**：执行前向传播，生成分割和 UV 预测
- **两种模式**：
  - **原生 Rust 推理**：使用预加载权重进行纯 Rust 推理
  - **ONNX 后端推理**：通过 `inference.rs` 中的 Backend trait 调用外部后端

### 3. BodyPart - 人体部位枚举
- **目的**：定义 DensePose 标准的人体部位标签
- **15 个部位**：Background, Torso, RightHand, LeftHand, LeftFoot, RightFoot, UpperLegRight, UpperLegLeft, LowerLegRight, LowerLegLeft, UpperArmLeft, UpperArmRight, LowerArmLeft, LowerArmRight, Head

### 4. PostProcessedOutput - 后处理输出
- **目的**：将原始网络输出转换为结构化预测结果
- **包含**：部位标签、UV 坐标、分割置信度、UV 置信度

---

## 具体技术实现

### 关键数据结构

```rust
// DensePose 输出结构
pub struct DensePoseOutput {
    pub segmentation: Tensor,      // (batch, num_parts+1, height, width)
    pub uv_coordinates: Tensor,    // (batch, 2, height, width)
    pub confidence: Option<ConfidenceScores>,
}

// 卷积层权重（支持 BatchNorm）
pub struct ConvLayerWeights {
    pub weight: Array4<f32>,                    // (out_c, in_c, k_h, k_w)
    pub bias: Option<Array1<f32>>,             // (out_c,)
    pub bn_gamma: Option<Array1<f32>>,         // BatchNorm 参数
    pub bn_beta: Option<Array1<f32>>,
    pub bn_mean: Option<Array1<f32>>,
    pub bn_var: Option<Array1<f32>>,
}
```

### 关键流程

#### 1. 前向传播流程（forward_native）
```
输入特征图 (B, C, H, W)
    ↓
[共享卷积层] × N（带 ReLU 激活）
    ↓
├─→ [分割头卷积] → 分割 logits (B, 25, H', W')
└─→ [UV 头卷积] → UV 预测 (B, 2, H', W') → Sigmoid 归一化到 [0,1]
```

**代码路径**：`forward()` → `forward_native()` → `apply_conv_layer()`

#### 2. 卷积层实现（apply_conv_layer）
- 纯 Rust 实现的朴素卷积（6 层嵌套循环）
- 支持填充（padding）
- 集成 BatchNorm：gamma/ beta/ running_mean/ running_var
- 推理时使用 running statistics

```rust
fn apply_conv_layer(&self, input: &Array4<f32>, weights: &ConvLayerWeights) 
    -> NnResult<Array4<f32>> {
    // 6 层嵌套循环实现卷积
    for b in 0..batch {
        for oc in 0..out_channels {
            for oh in 0..out_height {
                for ow in 0..out_width {
                    for ic in 0..in_channels {
                        for kh in 0..kernel_h {
                            for kw in 0..kernel_w {
                                // 卷积计算
                            }
                        }
                    }
                }
            }
        }
    }
    // BatchNorm 应用
}
```

#### 3. 后处理流程（post_process）
```
DensePoseOutput
    ↓
segmentation.argmax(1) → 部位标签 (B, 1, H, W)
segmentation.softmax(1) → 分割置信度
uv.std() → UV 置信度
    ↓
PostProcessedOutput
```

### 激活函数实现
- **ReLU**: `x.max(0.0)`
- **Sigmoid**: `1.0 / (1.0 + (-x).exp())` - 用于 UV 输出归一化到 [0, 1]

---

## 关键代码路径与文件引用

### 核心方法路径
| 方法 | 行号 | 描述 |
|------|------|------|
| `DensePoseConfig::validate` | 98-112 | 配置验证 |
| `DensePoseHead::new` | 181-187 | 创建无权重实例 |
| `DensePoseHead::with_weights` | 190-196 | 创建带权重实例 |
| `DensePoseHead::forward` | 240-248 | 公共前向接口 |
| `DensePoseHead::forward_native` | 251-285 | 原生推理实现 |
| `DensePoseHead::apply_conv_layer` | 315-377 | 卷积层实现 |
| `DensePoseHead::post_process` | 390-404 | 后处理 |
| `BodyPart::from_index` | 491-510 | 索引到枚举转换 |

### 测试覆盖
| 测试 | 行号 | 覆盖功能 |
|------|------|----------|
| `test_config_validation` | 539-548 | 配置验证 |
| `test_densepose_head_creation` | 551-555 | 实例创建 |
| `test_forward_without_weights_errors` | 558-566 | 错误处理 |
| `test_mock_forward_pass` | 569-579 | Mock 前向传播 |
| `test_body_part_enum` | 582-588 | 部位枚举 |

---

## 依赖与外部交互

### 内部依赖
| 模块 | 用途 |
|------|------|
| `crate::error::{NnError, NnResult}` | 错误处理 |
| `crate::tensor::{Tensor, TensorShape, TensorStats}` | 张量抽象 |

### 外部依赖
| Crate | 用途 |
|-------|------|
| `ndarray::Array4` | 多维数组存储和操作 |
| `serde::{Deserialize, Serialize}` | 配置序列化 |

### 调用关系
```
densepose.rs
    ↑ 使用
    ├── error.rs (NnError, NnResult)
    └── tensor.rs (Tensor, TensorShape, TensorStats)
    
    ↓ 被使用
    ├── inference.rs (WiFiDensePosePipeline 调用 DensePoseConfig, DensePoseOutput)
    └── lib.rs (pub mod densepose, 重导出 DensePoseConfig, DensePoseHead, DensePoseOutput)
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 性能风险：朴素卷积实现
- **问题**：`apply_conv_layer` 使用 6 层嵌套循环实现卷积，计算复杂度 O(N^6)
- **影响**：大输入尺寸时性能极差，无法用于生产环境
- **代码位置**：行 315-377

#### 2. 内存风险：数据拷贝
- **问题**：`forward_native` 中多次 `clone()` 输入数组
- **代码**：行 260 `let mut current = input_arr.clone();`

#### 3. 功能不完整
- **问题**：UV 置信度计算使用全局 std，未按像素计算
- **代码**：行 416-429
- **问题**：分割后处理未完成 argmax 实现（依赖 tensor.rs）

#### 4. 权重加载依赖
- **问题**：`forward()` 要求必须先加载权重，没有默认行为
- **错误信息**：行 246 "No model weights loaded"

### 边界条件

| 边界 | 处理 | 状态 |
|------|------|------|
| 输入通道不匹配 | 返回 `NnError::invalid_input` | ✅ 已处理 |
| 输入维度非 4D | 返回 `NnError::shape_mismatch` | ✅ 已处理 |
| batch_size = 0 | 未显式检查 | ⚠️ 潜在问题 |
| 空权重列表 | 返回错误 | ✅ 已处理 |

### 改进建议

#### 高优先级
1. **集成矩阵运算库**：使用 `ndarray` 的 `conv` 方法或引入 `matrixmultiply` crate
   ```rust
   // 建议：使用更高效的卷积实现
   use ndarray::linalg::general_mat_mul;
   ```

2. **添加 GPU 支持**：通过 `cudarc` 或 `wgpu` 实现 CUDA/Metal 加速

3. **实现完整的 BatchNorm**：当前只在推理时使用 running statistics，训练时需要更新

#### 中优先级
4. **添加输入缓存**：避免重复分配中间张量

5. **支持动态批次**：当前实现假设固定 batch size

6. **添加量化支持**：INT8 量化可显著减少内存占用

#### 低优先级
7. **添加更多测试**：
   - 权重加载测试
   - 数值精度测试
   - 性能基准测试

8. **文档完善**：添加更多使用示例

### 与 ONNX 后端的对比

| 特性 | 原生实现 | ONNX Runtime |
|------|----------|--------------|
| 性能 | 慢（朴素实现） | 快（优化内核） |
| 依赖 | 仅 ndarray | ort crate |
| 功能 | 基础卷积 | 完整算子支持 |
| 适用场景 | 嵌入式/无 ONNX 环境 | 生产环境 |

### 建议的使用策略
- **开发/测试**：使用 `MockBackend` 或 `OnnxBackend`
- **生产环境**：优先使用 `OnnxBackend`，原生实现作为 fallback
