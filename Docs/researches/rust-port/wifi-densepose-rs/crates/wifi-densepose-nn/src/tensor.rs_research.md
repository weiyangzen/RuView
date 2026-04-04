# tensor.rs 深度研究文档

## 场景与职责

`tensor.rs` 是 `wifi-densepose-nn` crate 的张量抽象模块，提供跨后端（ONNX、tch-rs、Candle）的统一张量表示和操作。该模块使用 `ndarray` 作为底层存储，支持多种维度和数据类型。

### 核心职责
1. **张量抽象**：定义统一的 Tensor 枚举，封装不同维度的 ndarray
2. **形状管理**：提供 TensorShape 类型，处理张量维度信息
3. **数据类型**：定义 DataType 枚举，支持多种数值类型
4. **张量操作**：实现常用激活函数和统计操作
5. **统计信息**：提供 TensorStats 用于调试和分析

### 在项目中的位置
```
输入数据 → Tensor → 后端推理 → Tensor → 后处理
              ↑
    densepose.rs, translator.rs (张量操作)
```

---

## 功能点目的

### 1. TensorShape - 张量形状
- **目的**：表示和验证张量维度
- **功能**：
  - 维度查询（ndim, dim, dims）
  - 元素计数（numel）
  - 广播兼容性检查（is_broadcast_compatible）

### 2. DataType - 数据类型
- **目的**：定义支持的数值类型
- **类型**：Float32, Float64, Int32, Int64, Uint8, Bool
- **功能**：字节大小查询（size_bytes）

### 3. Tensor - 张量枚举
- **目的**：统一不同维度和类型的张量表示
- **变体**：
  - Float1D/2D/3D/4D/ND：浮点张量（f32）
  - Int1D/2D/ND：整数张量（i64）

### 4. 张量操作
- **目的**：提供常用神经网络操作
- **操作**：
  - 激活函数：relu, sigmoid, tanh
  - 归一化：softmax
  - 统计：argmax, mean, std, min, max

### 5. TensorStats - 张量统计
- **目的**：提供张量的统计信息用于调试
- **统计**：均值、标准差、最小值、最大值、稀疏度

---

## 具体技术实现

### 关键数据结构

```rust
// 张量形状
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct TensorShape(Vec<usize>);

// 数据类型
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum DataType {
    Float32,
    Float64,
    Int32,
    Int64,
    Uint8,
    Bool,
}

// 张量枚举
#[derive(Debug, Clone)]
pub enum Tensor {
    Float1D(Array1<f32>),
    Float2D(Array2<f32>),
    Float3D(Array3<f32>),
    Float4D(Array4<f32>),  // 最常用：(batch, channels, height, width)
    FloatND(ArrayD<f32>),
    Int1D(Array1<i64>),
    Int2D(Array2<i64>),
    IntND(ArrayD<i64>),
}

// 张量统计
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TensorStats {
    pub mean: f32,
    pub std: f32,
    pub min: f32,
    pub max: f32,
    pub sparsity: f32,  // 零值比例
}
```

### 关键流程

#### 1. 广播兼容性检查
```rust
pub fn is_broadcast_compatible(&self, other: &TensorShape) -> bool {
    let max_dims = self.ndim().max(other.ndim());
    for i in 0..max_dims {
        // 从后向前比较维度
        let d1 = self.0.get(self.ndim().saturating_sub(i + 1)).unwrap_or(&1);
        let d2 = other.0.get(other.ndim().saturating_sub(i + 1)).unwrap_or(&1);
        // 维度必须相等或其中一个为 1
        if *d1 != *d2 && *d1 != 1 && *d2 != 1 {
            return false;
        }
    }
    true
}
```

**示例**：
- `[1, 3, 224, 224]` 和 `[1, 1, 224, 224]` → 兼容
- `[1, 3, 224, 224]` 和 `[2, 3, 224, 224]` → 兼容（1 广播到 2）
- `[2, 3, 224, 224]` 和 `[3, 3, 224, 224]` → 不兼容（2 ≠ 3，且都不是 1）

#### 2. 张量操作实现

**ReLU 激活**：
```rust
pub fn relu(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv(|x| x.max(0.0)))),
        Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv(|x| x.max(0.0)))),
        _ => Err(NnError::tensor_op("ReLU not supported for this tensor type")),
    }
}
```

**Softmax**：
```rust
pub fn softmax(&self, axis: usize) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => {
            let max = a.fold(f32::NEG_INFINITY, |acc, &x| acc.max(x));
            let exp = a.mapv(|x| (x - max).exp());  // 数值稳定性：减去最大值
            let sum = exp.sum();
            Ok(Tensor::Float4D(exp / sum))
        }
        _ => Err(NnError::tensor_op("Softmax not supported for this tensor type")),
    }
}
```

**Argmax**：
```rust
pub fn argmax(&self, axis: usize) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => {
            let result = a.map_axis(ndarray::Axis(axis), |row| {
                row.iter()
                    .enumerate()
                    .max_by(|(_, a), (_, b)| a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal))
                    .map(|(i, _)| i as i64)
                    .unwrap_or(0)
            });
            Ok(Tensor::IntND(result.into_dyn()))
        }
        _ => Err(NnError::tensor_op("Argmax not supported for this tensor type")),
    }
}
```

#### 3. 统计计算

```rust
impl TensorStats {
    pub fn from_tensor(tensor: &Tensor) -> NnResult<Self> {
        let mean = tensor.mean()?;
        let std = tensor.std()?;
        let min = tensor.min()?;
        let max = tensor.max()?;
        
        // 计算稀疏度（零值比例）
        let sparsity = match tensor {
            Tensor::Float4D(a) => {
                let zeros = a.iter().filter(|&&x| x == 0.0).count();
                zeros as f32 / a.len() as f32
            }
            // ...
        };
        
        Ok(TensorStats { mean, std, min, max, sparsity })
    }
}
```

---

## 关键代码路径与文件引用

### 核心方法路径
| 方法 | 行号 | 描述 |
|------|------|------|
| `TensorShape::is_broadcast_compatible` | 48-58 | 广播兼容性检查 |
| `Tensor::zeros_4d` | 146-148 | 创建 4D 零张量 |
| `Tensor::shape` | 166-177 | 获取形状 |
| `Tensor::as_array4` | 202-207 | 转换为 4D 数组引用 |
| `Tensor::relu` | 242-248 | ReLU 激活 |
| `Tensor::softmax` | 269-279 | Softmax 归一化 |
| `Tensor::argmax` | 282-296 | 沿轴求最大索引 |
| `Tensor::std` | 308-322 | 标准差计算 |
| `TensorStats::from_tensor` | 360-386 | 统计信息计算 |

### 测试覆盖
| 测试 | 行号 | 覆盖功能 |
|------|------|----------|
| `test_tensor_shape` | 394-400 | 形状操作 |
| `test_tensor_zeros` | 403-407 | 张量创建 |
| `test_tensor_activations` | 410-420 | 激活函数 |
| `test_broadcast_compatible` | 423-435 | 广播兼容性 |

---

## 依赖与外部交互

### 内部依赖
| 模块 | 用途 |
|------|------|
| `crate::error::{NnError, NnResult}` | 错误处理 |

### 外部依赖
| Crate | 用途 |
|-------|------|
| `ndarray::{Array1, Array2, Array3, Array4, ArrayD}` | 多维数组存储 |
| `serde::{Deserialize, Serialize}` | 序列化支持 |

### 调用关系
```
tensor.rs
    ↑ 使用
    └── error.rs (NnError, NnResult)
    
    ↓ 被使用
    ├── densepose.rs (Tensor, TensorShape, TensorStats)
    ├── inference.rs (Tensor, TensorShape)
    ├── onnx.rs (Tensor, TensorShape)
    ├── translator.rs (Tensor, TensorShape, TensorStats)
    └── lib.rs (pub use tensor::{Tensor, TensorShape})
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 类型支持不完整
- **问题**：仅实现了 Float4D 和 FloatND 的操作，其他类型（Float1D/2D/3D, Int*）操作缺失
- **代码**：`relu`, `sigmoid`, `softmax` 等仅支持 Float4D/ND
- **影响**：使用其他类型时返回错误
- **建议**：使用宏或泛型减少重复代码

#### 2. Softmax 实现问题
- **问题**：当前实现沿所有轴计算 softmax，而非指定轴
- **代码**：行 269-279
- **影响**：与标准 softmax 行为不一致
- **建议**：
  ```rust
  pub fn softmax(&self, axis: usize) -> NnResult<Tensor> {
      // 沿指定轴计算 softmax
      let max = a.fold_axis(ndarray::Axis(axis), f32::NEG_INFINITY, |&a, &b| a.max(b));
      let exp = (&a - &max).mapv(|x| x.exp());
      let sum = exp.sum_axis(ndarray::Axis(axis));
      Ok(Tensor::Float4D(exp / sum))
  }
  ```

#### 3. 数值稳定性
- **问题**：部分操作（如 softmax）已实现数值稳定，但其他操作（如 log_softmax）缺失
- **建议**：审查所有操作，确保数值稳定性

#### 4. 内存效率
- **问题**：每个操作都创建新张量，没有原地操作
- **影响**：频繁操作时内存分配开销大
- **建议**：添加原地操作变体（如 `relu_`）

#### 5. 类型转换缺失
- **问题**：Float 和 Int 张量之间没有转换方法
- **影响**：需要 argmax 结果时无法直接使用

### 边界条件

| 边界 | 处理 | 状态 |
|------|------|------|
| 空张量 | mean 返回 0.0 | ⚠️ 可能应返回错误 |
| NaN/Inf | 未特殊处理 | ⚠️ 可能传播 |
| 非连续数组 | as_slice 返回错误 | ✅ 已处理 |
| 轴越界 | 依赖 ndarray 行为 | ⚠️ 未显式检查 |

### 改进建议

#### 高优先级
1. **修复 Softmax 实现**
   ```rust
   pub fn softmax(&self, axis: usize) -> NnResult<Tensor> {
       match self {
           Tensor::Float4D(a) => {
               if axis >= a.ndim() {
                   return Err(NnError::invalid_input(format!(
                       "Axis {} out of bounds for {}D tensor", axis, a.ndim()
                   )));
               }
               let max = a.fold_axis(ndarray::Axis(axis), f32::NEG_INFINITY, |&a, &b| a.max(b));
               let exp = (&a - &max.insert_axis(ndarray::Axis(axis))).mapv(|x| x.exp());
               let sum = exp.sum_axis(ndarray::Axis(axis)).insert_axis(ndarray::Axis(axis));
               Ok(Tensor::Float4D(exp / sum))
           }
           _ => Err(NnError::tensor_op("Softmax not supported for this tensor type")),
       }
   }
   ```

2. **使用宏减少重复代码**
   ```rust
   macro_rules! impl_tensor_op {
       ($method:ident, $op:expr) => {
           pub fn $method(&self) -> NnResult<Tensor> {
               match self {
                   Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv($op))),
                   Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv($op))),
                   _ => Err(NnError::tensor_op(stringify!($method not supported))),
               }
           }
       };
   }
   
   impl_tensor_op!(relu, |x| x.max(0.0));
   impl_tensor_op!(sigmoid, |x| 1.0 / (1.0 + (-x).exp()));
   impl_tensor_op!(tanh, |x| x.tanh());
   ```

3. **添加类型转换**
   ```rust
   pub fn to_f32(&self) -> NnResult<Tensor> {
       match self {
           Tensor::IntND(a) => Ok(Tensor::FloatND(a.mapv(|x| x as f32))),
           _ => Err(NnError::tensor_op("Already float tensor")),
       }
   }
   ```

#### 中优先级
4. **添加原地操作**
   ```rust
   pub fn relu_(&mut self) -> NnResult<()> {
       match self {
           Tensor::Float4D(a) => {
               a.mapv_inplace(|x| x.max(0.0));
               Ok(())
           }
           _ => Err(NnError::tensor_op("In-place ReLU not supported")),
       }
   }
   ```

5. **添加更多操作**
   - `concat`：沿轴拼接张量
   - `split`：沿轴分割张量
   - `permute`：维度重排
   - `view`：形状重塑

6. **添加梯度支持（为训练准备）**
   ```rust
   pub struct TensorWithGrad {
       data: Tensor,
       grad: Option<Tensor>,
   }
   ```

#### 低优先级
7. **添加量化支持**
   ```rust
   pub fn quantize(&self, scale: f32, zero_point: i32) -> NnResult<Tensor>;
   pub fn dequantize(&self, scale: f32, zero_point: i32) -> NnResult<Tensor>;
   ```

8. **添加 GPU 张量支持**
   ```rust
   #[cfg(feature = "cuda")]
   pub enum GpuTensor {
       Float4D(CudaArray4<f32>),
       // ...
   }
   ```

### 性能优化建议

#### 当前瓶颈
1. **重复匹配**：每个操作都进行模式匹配
2. **内存分配**：每个操作都分配新数组
3. **类型检查**：运行时类型检查而非编译时

#### 优化方案
```rust
// 1. 使用泛型减少运行时开销
trait TensorOps {
    type Array;
    fn relu(&self) -> Self;
    fn sigmoid(&self) -> Self;
}

// 2. 添加操作链，减少中间分配
pub struct TensorOpChain {
    ops: Vec<Box<dyn Fn(&Tensor) -> NnResult<Tensor>>>,
}

// 3. 使用 SIMD 加速（ndarray 已部分支持）
```

### 测试改进建议
1. 添加边界条件测试（空张量、NaN、Inf）
2. 添加数值精度测试
3. 添加性能基准测试
4. 添加随机数据测试（使用 proptest）
