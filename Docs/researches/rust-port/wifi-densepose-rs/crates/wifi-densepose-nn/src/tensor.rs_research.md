# tensor.rs 研究文档

> 文件路径：`rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/src/tensor.rs`  
> 所属 Crate：`wifi-densepose-nn`  
> 研究日期：2026-04-05

---

## 一、场景与职责

`tensor.rs` 是 `wifi-densepose-nn` crate 的 **张量抽象层**，为不同神经网络后端（ONNX Runtime、原生 Rust 实现、未来可能的 tch/Candle）提供统一的数据表示和操作接口。它是整个 crate 的底层基础设施，被 `densepose.rs`、`inference.rs`、`onnx.rs`、`translator.rs` 等所有上层模块依赖。

该模块的设计目标是：
1. **统一数据表示**：屏蔽底层数组库（`ndarray`）的细节，提供 crate 内部通用的 `Tensor` 类型。
2. **跨后端兼容**：通过枚举变体支持不同维度（1D-4D、动态维）和不同数据类型（f32、i64）。
3. **常用操作封装**：提供激活函数（ReLU、Sigmoid、Tanh）、归约操作（mean、std、min、max）、索引操作（argmax、softmax）等。
4. **形状管理与验证**：`TensorShape` 提供广播兼容性检查、维度查询等工具方法。

---

## 二、功能点目的

| 功能点 | 目的说明 |
|--------|----------|
| `TensorShape` | 封装 `Vec<usize>`，提供 `ndim()`、`dims()`、`numel()`、`dim()`、`is_broadcast_compatible()` 等方法，支持 serde 序列化。 |
| `DataType` | 枚举定义支持的元素类型：Float32、Float64、Int32、Int64、Uint8、Bool，提供 `size_bytes()` 计算字节大小。 |
| `Tensor` | 核心枚举，包含 8 个变体：Float1D/2D/3D/4D/ND 和 Int1D/2D/ND，覆盖常见神经网络张量维度。 |
| 张量构造方法 | `zeros_4d()`、`ones_4d()`、`from_array4()`、`from_arrayd()` 提供便捷的构造器。 |
| 类型转换方法 | `as_array4()`、`as_array4_mut()`、`as_slice()`、`to_vec()` 实现与 `ndarray` 的互操作。 |
| 激活函数 | `relu()`、`sigmoid()`、`tanh()` 逐元素应用激活，目前仅支持 Float4D 和 FloatND。 |
| 归约操作 | `softmax()`（全局，非按轴）、`argmax()`（按轴）、`mean()`、`std()`、`min()`、`max()`。 |
| `TensorStats` | 封装张量的统计信息（mean、std、min、max、sparsity），支持 serde 序列化。 |

---

## 三、具体技术实现

### 3.1 TensorShape 实现

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct TensorShape(Vec<usize>);

impl TensorShape {
    pub fn new(dims: Vec<usize>) -> Self { Self(dims) }
    pub fn from_slice(dims: &[usize]) -> Self { Self(dims.to_vec()) }
    pub fn ndim(&self) -> usize { self.0.len() }
    pub fn dims(&self) -> &[usize] { &self.0 }
    pub fn numel(&self) -> usize { self.0.iter().product() }
    pub fn dim(&self, idx: usize) -> Option<usize> { self.0.get(idx).copied() }
    
    pub fn is_broadcast_compatible(&self, other: &TensorShape) -> bool {
        let max_dims = self.ndim().max(other.ndim());
        for i in 0..max_dims {
            let d1 = self.0.get(self.ndim().saturating_sub(i + 1)).unwrap_or(&1);
            let d2 = other.0.get(other.ndim().saturating_sub(i + 1)).unwrap_or(&1);
            if *d1 != *d2 && *d1 != 1 && *d2 != 1 { return false; }
        }
        true
    }
}
```

**广播兼容性算法**：从最低维（最右侧）开始逐维比较，维度为 1 或相等时兼容。这是 NumPy/PyTorch 广播规则的简化实现。

### 3.2 Tensor 枚举设计

```rust
pub enum Tensor {
    Float1D(Array1<f32>), Float2D(Array2<f32>), Float3D(Array3<f32>),
    Float4D(Array4<f32>), FloatND(ArrayD<f32>),
    Int1D(Array1<i64>), Int2D(Array2<i64>), IntND(ArrayD<i64>),
}
```

**设计权衡**：
- **优点**：类型安全，编译期确定维度；与 `ndarray` 零开销互操作。
- **缺点**：每新增一个维度/数据类型组合需新增变体；操作实现需为每个变体写 match 分支，代码冗余。

### 3.3 激活函数实现

```rust
pub fn relu(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv(|x| x.max(0.0)))),
        Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv(|x| x.max(0.0)))),
        _ => Err(NnError::tensor_op("ReLU not supported for this tensor type")),
    }
}
```

**实现模式**：使用 `ndarray::mapv` 进行逐元素映射，仅支持 Float4D 和 FloatND。其他维度/类型返回错误。

### 3.4 Softmax 实现

```rust
pub fn softmax(&self, axis: usize) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => {
            let max = a.fold(f32::NEG_INFINITY, |acc, &x| acc.max(x));
            let exp = a.mapv(|x| (x - max).exp());
            let sum = exp.sum();
            Ok(Tensor::Float4D(exp / sum))
        }
        _ => Err(NnError::tensor_op("Softmax not supported for this tensor type")),
    }
}
```

**注意**：此实现是 **全局 softmax**（对所有元素求和归一化），而非 **按轴 softmax**（在指定维度上归一化）。参数 `axis` 被接收但未实际使用，这是一个 **实现缺陷**。DensePose 的 `post_process()` 调用 `softmax(1)` 期望在通道维度归一化，但当前实现会对整个张量归一化。

### 3.5 Argmax 实现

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

**实现正确**：使用 `ndarray::map_axis` 在指定轴上应用归约操作，返回 `IntND` 类型的索引张量。

### 3.6 标准差计算

```rust
pub fn std(&self) -> NnResult<f32> {
    match self {
        Tensor::Float4D(a) => {
            let mean = a.mean().unwrap_or(0.0);
            let variance = a.mapv(|x| (x - mean).powi(2)).mean().unwrap_or(0.0);
            Ok(variance.sqrt())
        }
        // ... FloatND 类似
    }
}
```

**算法**：总体标准差（除以 N），而非样本标准差（除以 N-1）。

### 3.7 TensorStats 实现

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TensorStats {
    pub mean: f32,
    pub std: f32,
    pub min: f32,
    pub max: f32,
    pub sparsity: f32,  // 零元素比例
}

impl TensorStats {
    pub fn from_tensor(tensor: &Tensor) -> NnResult<Self> {
        let mean = tensor.mean()?;
        let std = tensor.std()?;
        let min = tensor.min()?;
        let max = tensor.max()?;
        let sparsity = match tensor {
            Tensor::Float4D(a) => a.iter().filter(|&&x| x == 0.0).count() as f32 / a.len() as f32,
            Tensor::FloatND(a) => /* 类似 */,
            _ => 0.0,
        };
        Ok(Self { mean, std, min, max, sparsity })
    }
}
```

---

## 四、关键代码路径与文件引用

| 代码路径 | 说明 |
|----------|------|
| `TensorShape::is_broadcast_compatible()` (L48-58) | 广播兼容性检查 |
| `Tensor::zeros_4d()` / `ones_4d()` (L146-153) | 便捷构造器 |
| `Tensor::as_array4()` / `as_array4_mut()` (L202-215) | 与 ndarray 的互操作 |
| `Tensor::relu()` / `sigmoid()` / `tanh()` (L242-266) | 激活函数 |
| `Tensor::softmax()` (L269-279) | **全局 softmax（有缺陷，未按轴）** |
| `Tensor::argmax()` (L282-296) | 按轴 argmax |
| `Tensor::mean()` / `std()` / `min()` / `max()` (L299-340) | 归约操作 |
| `TensorStats::from_tensor()` (L360-386) | 统计信息计算 |
| `tests` (L389-436) | 4 个单元测试 |

### 跨文件引用

- **被导入**：`lib.rs` (L47) `pub use tensor::{Tensor, TensorShape}`。
- **被使用**：`densepose.rs`（`Tensor`、`TensorShape`、`TensorStats`）、`inference.rs`（`Tensor`、`TensorShape`）、`onnx.rs`（`Tensor`、`TensorShape`）、`translator.rs`（`Tensor`、`TensorShape`、`TensorStats`）。
- **Benchmark 使用**：`benches/inference_bench.rs` 测试 `tensor.relu()`、`tensor.sigmoid()`、`tensor.tanh()`。

---

## 五、依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `crate::error` | `NnError`, `NnResult` |

### 5.2 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `ndarray` | `Array1`/`Array2`/`Array3`/`Array4`/`ArrayD`，张量底层存储 |
| `serde` | `TensorShape`、`DataType`、`TensorStats` 的序列化/反序列化 |
| `std::fmt` | `Display` trait 实现 |

### 5.3 特征门控

- 本模块无显式特征门控，始终编译。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **Softmax 未按轴实现** | **高** | `softmax(axis)` 参数被忽略，实际执行全局 softmax。`densepose.rs` 的 `post_process()` 调用 `softmax(1)` 期望通道维归一化，但会得到错误结果，影响分割置信度计算。 |
| **操作覆盖不完整** | 中 | 激活函数和归约操作仅支持 Float4D 和 FloatND，1D/2D/3D 浮点及所有整数类型均不支持。 |
| **数据类型扩展困难** | 中 | `Tensor` 枚举的变体数量随维度×类型组合指数增长，新增 FP16/BF16 支持将大幅增加变体数。 |
| **Sparsity 计算精度** | 低 | 使用 `x == 0.0` 判断零元素，对于接近零但非零的值（如 1e-8）会被视为非零，与某些框架的稀疏度定义不同。 |
| **无张量运算（加减乘除）** | 中 | 缺少基本的逐元素算术运算，限制了模块的通用性。 |
| **as_slice 可能失败** | 低 | `as_slice()` 要求数组连续存储，非连续数组（如转置后）会返回错误。 |

### 6.2 边界条件

- **空张量**：`mean()`、`std()` 使用 `unwrap_or(0.0)` 处理空张量，返回 0 而非错误。
- **NaN 处理**：`argmax()` 中的 `partial_cmp` 对 NaN 返回 `Equal`，可能导致不可预期的索引选择。
- **广播兼容性**：`is_broadcast_compatible()` 仅检查兼容性，不执行实际广播操作。

### 6.3 改进建议

1. **修复 Softmax 按轴实现**：
   ```rust
   pub fn softmax(&self, axis: usize) -> NnResult<Tensor> {
       match self {
           Tensor::Float4D(a) => {
               // 沿 axis 计算每行的 max
               let max = a.fold_axis(ndarray::Axis(axis), f32::NEG_INFINITY, |a, b| a.max(*b));
               // 广播 max，计算 exp
               let exp = a.mapv(|x| (x - max).exp());
               // 沿 axis 求和并广播
               let sum = exp.sum_axis(ndarray::Axis(axis));
               Ok(Tensor::Float4D(exp / sum))
           }
           // ...
       }
   }
   ```

2. **扩展操作覆盖**：为 1D/2D/3D 变体实现激活函数和归约操作，或使用宏减少重复代码。

3. **引入宏生成变体操作**：
   ```rust
   macro_rules! impl_tensor_op {
       ($method:ident, $op:expr, $($variant:ident),*) => { ... };
   }
   ```

4. **添加基本算术运算**：实现 `add`、`sub`、`mul`、`div` 方法，支持张量-张量和张量-标量运算。

5. **考虑使用泛型替代枚举**：评估是否可用 `struct Tensor<T, D>`（类似 `ndarray::Array`）替代当前枚举设计，减少代码冗余。但这会牺牲当前的多态便利性。

6. **改进 Sparsity 阈值**：添加可选的阈值参数，允许 `|x| < epsilon` 被视为零。

7. **添加形状推断工具**：实现 `broadcast_shape(&self, other: &TensorShape) -> TensorShape` 方法，返回广播后的实际形状。

---

## 七、附录：代码规模与测试覆盖

- **代码行数**：436 行（含注释、空行、测试）
- **测试数量**：4 个单元测试
- **测试覆盖**：TensorShape 基本操作、张量构造、激活函数、广播兼容性
- **未覆盖路径**：`as_slice()`（非连续数组路径）、`to_vec()`、整数类型张量操作、`TensorStats::from_tensor()`（整数类型路径）、`softmax()` 的正确性（因实现有缺陷，测试可能通过但语义错误）
