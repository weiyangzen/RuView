# tensor.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`tensor.rs` 是 `wifi-densepose-nn` crate 的**张量抽象层**，提供：
- **统一张量类型**：跨不同后端（ONNX、原生 Rust）的张量抽象
- **形状管理**：张量形状的定义、验证和广播兼容性检查
- **基础运算**：激活函数（ReLU、Sigmoid、Tanh）、Softmax、Argmax 等
- **统计计算**：均值、标准差、最值、稀疏度等统计量

### 1.2 应用场景
1. **数据传递**：在 `DensePoseHead`、`ModalityTranslator` 和 ONNX 后端之间传递数据
2. **预处理/后处理**：输入归一化、输出解码
3. **调试分析**：张量统计信息收集和可视化
4. **测试验证**：Mock 数据生成和结果验证

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────┐
│                      Tensor (enum)                           │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐   │
│  │ Float1D  │ Float2D  │ Float3D  │ Float4D  │ FloatND  │   │
│  │ (Array1) │ (Array2) │ (Array3) │ (Array4) │ (ArrayD) │   │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘   │
│  ┌──────────┬──────────┬──────────┐                          │
│  │  Int1D   │  Int2D   │  IntND   │                          │
│  │ (Array1) │ (Array2) │ (ArrayD) │                          │
│  └──────────┴──────────┴──────────┘                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    TensorShape                               │
│              (维度管理和广播兼容性)                            │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心组件

| 组件 | 目的 | 关键特性 |
|------|------|---------|
| `TensorShape` | 形状抽象 | 维度查询、广播兼容性检查 |
| `DataType` | 数据类型枚举 | Float32/64, Int32/64, Uint8, Bool |
| `Tensor` | 张量枚举 | 1D-4D 固定维度 + ND 动态维度 |
| `TensorStats` | 统计信息 | 均值、标准差、最值、稀疏度 |

### 2.2 张量变体

| 变体 | 底层类型 | 典型用途 |
|------|---------|---------|
| `Float1D` | `Array1<f32>` | 向量、偏置、一维特征 |
| `Float2D` | `Array2<f32>` | 矩阵、全连接层权重 |
| `Float3D` | `Array3<f32>` | 序列数据、时序特征 |
| `Float4D` | `Array4<f32>` | 图像批次 (NCHW)、CNN 特征图 |
| `FloatND` | `ArrayD<f32>` | 动态维度、通用场景 |
| `Int1D/2D/ND` | `Array1/2/D<i64>` | 索引、标签、离散数据 |

### 2.3 运算支持

| 运算 | 支持类型 | 说明 |
|------|---------|------|
| `relu()` | Float4D, FloatND | 逐元素 ReLU |
| `sigmoid()` | Float4D, FloatND | 逐元素 Sigmoid |
| `tanh()` | Float4D, FloatND | 逐元素 Tanh |
| `softmax(axis)` | Float4D | 沿指定轴 Softmax |
| `argmax(axis)` | Float4D → IntND | 沿指定轴求最大索引 |
| `mean()` | Float4D, FloatND | 全局均值 |
| `std()` | Float4D, FloatND | 全局标准差 |
| `min/max()` | Float4D, FloatND | 全局最值 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 TensorShape
```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct TensorShape(Vec<usize>);

impl TensorShape {
    pub fn new(dims: Vec<usize>) -> Self;
    pub fn ndim(&self) -> usize;                    // 维度数
    pub fn dims(&self) -> &[usize];                 // 获取维度切片
    pub fn numel(&self) -> usize;                   // 元素总数
    pub fn dim(&self, idx: usize) -> Option<usize>; // 获取指定维度
    pub fn is_broadcast_compatible(&self, other: &TensorShape) -> bool;
}
```

#### 3.1.2 DataType
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum DataType {
    Float32,  // 4 bytes
    Float64,  // 8 bytes
    Int32,    // 4 bytes
    Int64,    // 8 bytes
    Uint8,    // 1 byte
    Bool,     // 1 byte
}

impl DataType {
    pub fn size_bytes(&self) -> usize {
        match self {
            DataType::Float32 => 4,
            DataType::Float64 => 8,
            DataType::Int32 => 4,
            DataType::Int64 => 8,
            DataType::Uint8 => 1,
            DataType::Bool => 1,
        }
    }
}
```

#### 3.1.3 Tensor
```rust
#[derive(Debug, Clone)]
pub enum Tensor {
    Float1D(Array1<f32>),
    Float2D(Array2<f32>),
    Float3D(Array3<f32>),
    Float4D(Array4<f32>),
    FloatND(ArrayD<f32>),
    Int1D(Array1<i64>),
    Int2D(Array2<i64>),
    IntND(ArrayD<i64>),
}
```

### 3.2 关键流程

#### 3.2.1 广播兼容性检查
```rust
pub fn is_broadcast_compatible(&self, other: &TensorShape) -> bool {
    let max_dims = self.ndim().max(other.ndim());
    for i in 0..max_dims {
        // 从后向前比较维度
        let d1 = self.0.get(self.ndim().saturating_sub(i + 1)).unwrap_or(&1);
        let d2 = other.0.get(other.ndim().saturating_sub(i + 1)).unwrap_or(&1);
        // 维度必须相等，或其中一个为 1
        if *d1 != *d2 && *d1 != 1 && *d2 != 1 {
            return false;
        }
    }
    true
}
```

#### 3.2.2 Softmax 实现
```rust
pub fn softmax(&self, axis: usize) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => {
            // 数值稳定：先减最大值
            let max = a.fold(f32::NEG_INFINITY, |acc, &x| acc.max(x));
            let exp = a.mapv(|x| (x - max).exp());
            let sum = exp.sum();
            Ok(Tensor::Float4D(exp / sum))
        }
        _ => Err(NnError::tensor_op("Softmax not supported for this tensor type")),
    }
}
```
注意：当前实现是全局 Softmax，不是沿轴 Softmax（与参数 `axis` 不符）。

#### 3.2.3 Argmax 实现
```rust
pub fn argmax(&self, axis: usize) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => {
            let result = a.map_axis(ndarray::Axis(axis), |row| {
                row.iter()
                    .enumerate()
                    .max_by(|(_, a), (_, b)| {
                        a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal)
                    })
                    .map(|(i, _)| i as i64)
                    .unwrap_or(0)
            });
            Ok(Tensor::IntND(result.into_dyn()))
        }
        _ => Err(NnError::tensor_op("Argmax not supported for this tensor type")),
    }
}
```

#### 3.2.4 标准差计算
```rust
pub fn std(&self) -> NnResult<f32> {
    match self {
        Tensor::Float4D(a) => {
            let mean = a.mean().unwrap_or(0.0);
            let variance = a.mapv(|x| (x - mean).powi(2)).mean().unwrap_or(0.0);
            Ok(variance.sqrt())
        }
        Tensor::FloatND(a) => {
            let mean = a.mean().unwrap_or(0.0);
            let variance = a.mapv(|x| (x - mean).powi(2)).mean().unwrap_or(0.0);
            Ok(variance.sqrt())
        }
        _ => Err(NnError::tensor_op("Std not supported for this tensor type")),
    }
}
```

### 3.3 TensorStats

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TensorStats {
    pub mean: f32,
    pub std: f32,
    pub min: f32,
    pub max: f32,
    pub sparsity: f32,  // 零值比例
}

impl TensorStats {
    pub fn from_tensor(tensor: &Tensor) -> NnResult<Self> {
        let mean = tensor.mean()?;
        let std = tensor.std()?;
        let min = tensor.min()?;
        let max = tensor.max()?;

        // 计算稀疏度
        let sparsity = match tensor {
            Tensor::Float4D(a) => {
                let zeros = a.iter().filter(|&&x| x == 0.0).count();
                zeros as f32 / a.len() as f32
            }
            Tensor::FloatND(a) => {
                let zeros = a.iter().filter(|&&x| x == 0.0).count();
                zeros as f32 / a.len() as f32
            }
            _ => 0.0,
        };

        Ok(TensorStats { mean, std, min, max, sparsity })
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖模块 | 用途 | 关键引用 |
|---------|------|---------|
| `error.rs` | 错误类型 | `NnError`, `NnResult` |
| `ndarray` | 数组操作 | `Array1/2/3/4/D` |
| `serde` | 序列化 | `Serialize`, `Deserialize` |

### 4.2 外部调用方
| 调用方 | 路径 | 用途 |
|-------|------|------|
| `densepose.rs` | `DensePoseHead` | 输入验证、输出处理 |
| `translator.rs` | `ModalityTranslator` | 特征张量操作 |
| `onnx.rs` | `OnnxSession` | 与 ONNX 张量转换 |
| `inference.rs` | `MockBackend` | Mock 数据生成 |
| `inference_bench.rs` | 基准测试 | 张量运算性能测试 |
| `vital_signs_classifier.rs` | `wifi-densepose-mat` | 特征提取 |
| `debris_model.rs` | `wifi-densepose-mat` | 特征提取 |

### 4.3 关键代码路径
```
tensor.rs
├── TensorShape                         [行 13-59]
│   ├── new()                           [行 17-19]
│   ├── from_slice()                    [行 22-24]
│   ├── ndim()                          [行 27-29]
│   ├── dims()                          [行 32-34]
│   ├── numel()                         [行 37-39]
│   ├── dim()                           [行 42-44]
│   └── is_broadcast_compatible()       [行 47-58]
├── DataType                            [行 92-121]
│   └── size_bytes()                    [行 110-120]
├── Tensor                              [行 123-341]
│   ├── zeros_4d()                      [行 145-147]
│   ├── ones_4d()                       [行 149-151]
│   ├── from_array4()                   [行 153-158]
│   ├── shape()                         [行 165-177]
│   ├── dtype()                         [行 179-189]
│   ├── as_array4()                     [行 201-207]
│   ├── as_slice()                      [行 217-227]
│   ├── to_vec()                        [行 229-239]
│   ├── relu()                          [行 241-248]
│   ├── sigmoid()                       [行 250-257]
│   ├── tanh()                          [行 259-266]
│   ├── softmax()                       [行 268-279]
│   ├── argmax()                        [行 281-296]
│   ├── mean()                          [行 298-305]
│   ├── std()                           [行 307-322]
│   ├── min()                           [行 324-331]
│   └── max()                           [行 333-340]
├── TensorStats                         [行 343-387]
│   └── from_tensor()                   [行 358-386]
└── Tests                               [行 389-436]
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖
| Crate | 用途 | 特征 |
|-------|------|------|
| `ndarray` | 多维数组 | `Array1/2/3/4/D` |
| `serde` | 序列化 | `Serialize`, `Deserialize` |
| `num_traits` | 数值 trait | 可选，用于高级运算 |

### 5.2 与 ndarray 的关系
```rust
// Tensor 是 ndarray 类型的枚举包装
pub enum Tensor {
    Float4D(Array4<f32>),  // 直接包装 ndarray 类型
    // ...
}

// 运算委托给 ndarray
pub fn relu(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv(|x| x.max(0.0)))),
        // ...
    }
}
```

### 5.3 与 ONNX 的交互
```rust
// onnx.rs 中的转换
let arr = tensor.as_array4()?;
let shape: Vec<i64> = arr.shape().iter().map(|&d| d as i64).collect();
let data: Vec<f32> = arr.iter().cloned().collect();
let ort_tensor = ort::value::Tensor::from_array((shape, data))?;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 功能限制
| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| Softmax 实现错误 | **高** | 参数 `axis` 被忽略，实际执行全局 Softmax |
| 运算类型限制 | 中 | 仅 Float4D/FloatND 支持大部分运算 |
| 无广播运算 | 中 | 不支持张量广播加法/乘法 |
| 无梯度支持 | 低 | 仅推理，不支持自动微分 |

#### 6.1.2 性能风险
| 风险点 | 说明 |
|-------|------|
| 重复类型匹配 | 每个运算都要 `match self`，有运行时开销 |
| 数据拷贝 | `to_vec()` 等方法产生内存拷贝 |
| 无 SIMD 优化 | 逐元素运算未使用 SIMD 加速 |
| 无 GPU 支持 | 所有运算在 CPU 上执行 |

### 6.2 改进建议

#### 6.2.1 修复 Softmax
```rust
pub fn softmax(&self, axis: usize) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => {
            // 沿指定轴计算 softmax
            let max = a.fold_axis(ndarray::Axis(axis), f32::NEG_INFINITY, |a, b| a.max(*b));
            let exp = a.mapv(|x| (x - max).exp());
            let sum = exp.sum_axis(ndarray::Axis(axis));
            Ok(Tensor::Float4D(exp / sum))
        }
        _ => Err(NnError::tensor_op("Softmax not supported for this tensor type")),
    }
}
```

#### 6.2.2 添加广播运算
```rust
impl Tensor {
    pub fn add(&self, other: &Tensor) -> NnResult<Tensor> {
        // 检查广播兼容性
        if !self.shape().is_broadcast_compatible(&other.shape()) {
            return Err(NnError::shape_mismatch(...));
        }
        // 执行广播加法
    }
    
    pub fn mul(&self, other: &Tensor) -> NnResult<Tensor> {
        // 广播乘法
    }
}
```

#### 6.2.3 使用宏减少重复代码
```rust
macro_rules! impl_unary_op {
    ($method:ident, $op:expr) => {
        pub fn $method(&self) -> NnResult<Tensor> {
            match self {
                Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv($op))),
                Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv($op))),
                _ => Err(NnError::tensor_op(stringify!($method) + " not supported")),
            }
        }
    };
}

impl Tensor {
    impl_unary_op!(relu, |x| x.max(0.0));
    impl_unary_op!(sigmoid, |x| 1.0 / (1.0 + (-x).exp()));
    impl_unary_op!(tanh, |x| x.tanh());
}
```

#### 6.2.4 添加更多张量类型
```rust
pub enum Tensor {
    // ... 现有类型
    BFloat16ND(ArrayD<half::bf16>),  // Brain Float16
    Float16ND(ArrayD<half::f16>),    // IEEE Float16
}
```

### 6.3 测试覆盖
当前测试覆盖：
- ✅ TensorShape 基本操作
- ✅ Tensor 创建和属性
- ✅ 激活函数
- ✅ 广播兼容性
- ❌ Softmax 沿轴正确性
- ❌ Argmax 结果验证
- ❌ 统计量数值正确性
- ❌ 大 tensor 性能测试

### 6.4 与 PyTorch/TensorFlow 对比
| 特性 | tensor.rs | PyTorch | TensorFlow |
|------|-----------|---------|------------|
| 动态图 | ❌ | ✅ | ✅ |
| 自动微分 | ❌ | ✅ | ✅ |
| GPU 支持 | ❌ | ✅ | ✅ |
| 广播 | 部分 | ✅ | ✅ |
| 量化 | ❌ | ✅ | ✅ |

### 6.5 生产环境建议
1. **数值稳定性**：Softmax 等运算已实现数值稳定（减最大值）
2. **内存管理**：大 tensor 注意内存使用，避免 `to_vec()` 大数组
3. **类型检查**：运行时类型匹配有开销，热点代码考虑特化
4. **错误处理**：运算失败返回 `NnError`，需妥善处理
