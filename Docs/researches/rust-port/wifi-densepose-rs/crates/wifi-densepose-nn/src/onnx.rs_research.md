# onnx.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`onnx.rs` 是 `wifi-densepose-nn` crate 的 **ONNX Runtime 后端实现模块**，提供：
- **ONNX 模型加载**：从文件或内存加载 `.onnx` 模型
- **推理执行**：使用 `ort` crate 执行神经网络推理
- **输入/输出管理**：处理张量格式转换和命名映射
- **元数据提取**：获取模型输入输出规格信息

### 1.2 应用场景
1. **生产部署**：加载预训练 DensePose/Translator ONNX 模型进行推理
2. **废墟检测系统**：`wifi-densepose-mat` crate 使用此模块进行生命体征分类和废墟材料检测
3. **多平台支持**：支持 CPU、CUDA、TensorRT 等多种 Execution Provider

### 1.3 架构角色
```
InferenceEngine<OnnxBackend>
│
├── OnnxBackend
│   ├── session: Arc<RwLock<OnnxSession>>
│   └── options: InferenceOptions
│
└── OnnxSession
    ├── session: Session (ort crate)
    ├── input_names: Vec<String>
    ├── output_names: Vec<String>
    ├── input_shapes: HashMap<String, TensorShape>
    └── output_shapes: HashMap<String, TensorShape>
```

---

## 2. 功能点目的

### 2.1 核心组件

| 组件 | 目的 | 关键特性 |
|------|------|---------|
| `OnnxSession` | ONNX 会话包装器 | 线程安全、支持文件/内存加载 |
| `OnnxBackend` | 实现 `Backend` trait | 统一后端接口 |
| `OnnxModelInfo` | 模型元数据 | 生产者、版本、输入输出规格 |
| `TensorSpec` | 张量规格 | 名称、形状、数据类型 |
| `OnnxBackendBuilder` | 构建器模式 | 流畅 API 创建后端 |

### 2.2 功能矩阵

| 功能 | 方法 | 说明 |
|------|------|------|
| 从文件加载 | `OnnxSession::from_file()` | 加载 `.onnx` 文件 |
| 从内存加载 | `OnnxSession::from_bytes()` | 加载内存中的模型数据 |
| 执行推理 | `OnnxSession::run()` | 执行前向传播 |
| 获取元数据 | `load_model_info()` | 不创建会话获取模型信息 |
| 预热 | `OnnxBackend::warmup()` | 执行虚拟推理预热 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 OnnxSession
```rust
pub struct OnnxSession {
    session: Session,                    // ort::session::Session
    input_names: Vec<String>,            // 输入张量名称
    output_names: Vec<String>,           // 输出张量名称
    input_shapes: HashMap<String, TensorShape>,
    output_shapes: HashMap<String, TensorShape>,
}
```

#### 3.1.2 OnnxBackend
```rust
pub struct OnnxBackend {
    session: Arc<parking_lot::RwLock<OnnxSession>>,  // 线程安全会话
    options: InferenceOptions,                       // 推理选项
}
```

使用 `parking_lot::RwLock` 而非 `std::sync::RwLock` 的原因：
- 更好的性能（无 poison 检测开销）
- 更小的内存占用
- 更简单的 API

### 3.2 关键流程

#### 3.2.1 模型加载流程
```rust
pub fn from_file<P: AsRef<Path>>(path: P, _options: &InferenceOptions) -> NnResult<Self> {
    // 1. 创建 SessionBuilder
    let session = Session::builder()
        .map_err(|e| NnError::model_load(...))?
        .commit_from_file(path)
        .map_err(|e| NnError::model_load(...))?;

    // 2. 提取输入名称（ort 2.0 API）
    let input_names: Vec<String> = session
        .inputs()
        .iter()
        .map(|input| input.name().to_string())
        .collect();

    // 3. 提取输出名称
    let output_names: Vec<String> = session
        .outputs()
        .iter()
        .map(|output| output.name().to_string())
        .collect();

    // 4. 构建会话包装器
    Ok(Self {
        session,
        input_names,
        output_names,
        input_shapes: HashMap::new(),
        output_shapes: HashMap::new(),
    })
}
```

#### 3.2.2 推理执行流程
```rust
pub fn run(&mut self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
    // 1. 获取第一个输入（当前限制）
    let first_input_name = self.input_names.first()
        .ok_or_else(|| NnError::inference("No input names defined"))?;
    let tensor = inputs.get(first_input_name)
        .ok_or_else(|| NnError::invalid_input(...))?;

    // 2. 转换为 ndarray
    let arr = tensor.as_array4()?;
    let shape: Vec<i64> = arr.shape().iter().map(|&d| d as i64).collect();
    let data: Vec<f32> = arr.iter().cloned().collect();

    // 3. 创建 ORT 张量
    let ort_tensor = ort::value::Tensor::from_array((shape, data))
        .map_err(|e| NnError::tensor_op(...))?;

    // 4. 构建输入（ort 2.0 inputs! 宏）
    let session_inputs = ort::inputs![first_input_name.as_str() => ort_tensor];

    // 5. 执行推理
    let session_outputs = self.session
        .run(session_inputs)
        .map_err(|e| NnError::inference(...))?;

    // 6. 提取输出
    let mut result = HashMap::new();
    for name in self.output_names.iter() {
        if let Some(output) = session_outputs.get(name.as_str()) {
            if let Ok((shape, data)) = output.try_extract_tensor::<f32>() {
                // 转换为 Tensor 枚举
                let dims: Vec<usize> = shape.iter().map(|&d| d as usize).collect();
                if dims.len() == 4 {
                    let arr4 = ndarray::Array4::from_shape_vec(...)?;
                    result.insert(name.clone(), Tensor::Float4D(arr4));
                } else {
                    let arr_dyn = ndarray::ArrayD::from_shape_vec(...)?;
                    result.insert(name.clone(), Tensor::FloatND(arr_dyn));
                }
            }
        }
    }

    Ok(result)
}
```

#### 3.2.3 Backend Trait 实现
```rust
impl Backend for OnnxBackend {
    fn name(&self) -> &str { "onnxruntime" }
    
    fn is_available(&self) -> bool { true }
    
    fn input_names(&self) -> Vec<String> {
        self.session.read().input_names.clone()
    }
    
    fn output_names(&self) -> Vec<String> {
        self.session.read().output_names.clone()
    }
    
    fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
        self.session.write().run(inputs)  // 需要写锁
    }
    
    fn warmup(&self) -> NnResult<()> {
        // 使用虚拟输入执行一次推理
        let session = self.session.read();
        let mut dummy_inputs = HashMap::new();
        // ... 构建虚拟输入
        drop(session);  // 释放读锁
        
        if !dummy_inputs.is_empty() {
            let _ = self.run(dummy_inputs)?;
            info!("ONNX warmup completed");
        }
        Ok(())
    }
}
```

### 3.3 构建器模式

```rust
pub struct OnnxBackendBuilder {
    model_path: Option<String>,
    model_bytes: Option<Vec<u8>>,
    options: InferenceOptions,
}

impl OnnxBackendBuilder {
    pub fn new() -> Self { ... }
    pub fn model_path<P: Into<String>>(mut self, path: P) -> Self { ... }
    pub fn model_bytes(mut self, bytes: Vec<u8>) -> Self { ... }
    pub fn gpu(mut self, device_id: usize) -> Self { ... }
    pub fn cpu(mut self) -> Self { ... }
    pub fn threads(mut self, n: usize) -> Self { ... }
    pub fn optimize(mut self, enabled: bool) -> Self { ... }
    
    pub fn build(self) -> NnResult<OnnxBackend> {
        if let Some(path) = self.model_path {
            OnnxBackend::from_file_with_options(path, self.options)
        } else if let Some(bytes) = self.model_bytes {
            OnnxBackend::from_bytes_with_options(&bytes, self.options)
        } else {
            Err(NnError::config("No model path or bytes provided"))
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖模块 | 用途 | 关键引用 |
|---------|------|---------|
| `error.rs` | 错误类型 | `NnError`, `NnResult` |
| `inference.rs` | Backend trait | `Backend`, `InferenceOptions` |
| `tensor.rs` | 张量类型 | `Tensor`, `TensorShape` |

### 4.2 外部调用方
| 调用方 | 路径 | 用途 |
|-------|------|------|
| `vital_signs_classifier.rs` | `wifi-densepose-mat` | 生命体征分类 ONNX 推理 |
| `debris_model.rs` | `wifi-densepose-mat` | 废墟材料检测 ONNX 推理 |
| `inference.rs` | `EngineBuilder::build_onnx()` | 引擎构建 |

### 4.3 关键代码路径
```
onnx.rs
├── OnnxSession                         [行 16-180]
│   ├── from_file()                     [行 37-77]
│   ├── from_bytes()                    [行 79-110]
│   ├── run()                           [行 122-179]
│   └── Debug impl                      [行 24-33]
├── OnnxBackend                         [行 182-294]
│   ├── from_file()                     [行 197-205]
│   ├── from_file_with_options()        [行 207-214]
│   ├── from_bytes()                    [行 216-224]
│   ├── from_bytes_with_options()       [行 226-233]
│   └── impl Backend                    [行 241-294]
│       ├── warmup()                    [行 270-293]
├── OnnxModelInfo                       [行 296-323]
│   └── load_model_info()               [行 324-363]
├── OnnxBackendBuilder                  [行 365-435]
│   ├── new()                           [行 373-381]
│   ├── model_path()                    [行 383-387]
│   ├── model_bytes()                   [行 389-393]
│   ├── gpu()                           [行 395-400]
│   ├── cpu()                           [行 402-406]
│   ├── threads()                       [行 408-412]
│   ├── optimize()                      [行 414-418]
│   └── build()                         [行 420-429]
└── Tests                               [行 437-463]
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖
| Crate | 用途 | 版本/特征 |
|-------|------|----------|
| `ort` | ONNX Runtime 绑定 | `workspace = true, optional = true` |
| `ndarray` | 张量数据转换 | 与 `ort` 兼容的版本 |
| `parking_lot` | 同步原语 | `RwLock` |
| `tracing` | 日志记录 | `info!` |

### 5.2 ort 2.0 API 变化
代码中使用的是 ort 2.0 API：
```rust
// ort 2.0 的 Session 创建
let session = Session::builder()?.commit_from_file(path)?;

// ort 2.0 的输入获取
let input_names: Vec<String> = session.inputs()
    .iter()
    .map(|input| input.name().to_string())
    .collect();

// ort 2.0 的张量创建
let ort_tensor = ort::value::Tensor::from_array((shape, data))?;

// ort 2.0 的输入构建宏
let session_inputs = ort::inputs![name => tensor];

// ort 2.0 的输出提取
let (shape, data) = output.try_extract_tensor::<f32>()?;
```

### 5.3 与 wifi-densepose-mat 的集成
```rust
// vital_signs_classifier.rs
#[cfg(feature = "onnx")]
use wifi_densepose_nn::{OnnxBackend, OnnxSession, InferenceOptions, Tensor, TensorShape};

// 创建会话
let options = InferenceOptions {
    use_gpu: config.use_gpu,
    num_threads: config.num_threads,
    ..Default::default()
};
let session = OnnxSession::from_file(path_ref, &options)?;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 功能限制
| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| 单输入限制 | **高** | `run()` 只处理第一个输入，多输入模型不支持 |
| 形状信息未填充 | 中 | `input_shapes`/`output_shapes` 始终为空 |
| 无动态形状支持 | 中 | 不支持动态 batch size 或图像尺寸 |
| 仅支持 f32 | 低 | 不支持 f16、int8 等量化类型 |

#### 6.1.2 性能风险
| 风险点 | 说明 |
|-------|------|
| 数据拷贝 | `arr.iter().cloned().collect()` 造成额外内存拷贝 |
| 锁竞争 | `RwLock` 在 `run()` 时需要写锁，可能成为瓶颈 |
| 无批处理优化 | 未针对批量推理优化内存布局 |

### 6.2 改进建议

#### 6.2.1 多输入支持
```rust
pub fn run(&mut self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
    let mut session_inputs = ort::inputs!();
    
    for (name, tensor) in inputs {
        let arr = tensor.as_array4()?;
        let shape: Vec<i64> = arr.shape().iter().map(|&d| d as i64).collect();
        let data: Vec<f32> = arr.iter().cloned().collect();
        let ort_tensor = ort::value::Tensor::from_array((shape, data))?;
        session_inputs.push((name, ort_tensor));
    }
    
    let session_outputs = self.session.run(session_inputs)?;
    // ...
}
```

#### 6.2.2 零拷贝优化
```rust
// 使用 ndarray 的 as_slice 避免拷贝
pub fn run_zero_copy(&mut self, input: &Tensor) -> NnResult<HashMap<String, Tensor>> {
    let arr = input.as_array4()?;
    let shape: Vec<i64> = arr.shape().iter().map(|&d| d as i64).collect();
    
    // 尝试获取连续内存切片
    if let Some(slice) = arr.as_slice() {
        let ort_tensor = ort::value::Tensor::from_array((shape, slice))?;
        // ...
    }
}
```

#### 6.2.3 Execution Provider 配置
```rust
pub fn from_file_with_ep<P: AsRef<Path>>(
    path: P, 
    options: &InferenceOptions
) -> NnResult<Self> {
    let builder = Session::builder()?;
    
    // 配置 GPU
    if options.use_gpu {
        #[cfg(feature = "cuda")]
        builder.with_execution_providers([CUDAExecutionProvider::default()])?;
        
        #[cfg(feature = "tensorrt")]
        builder.with_execution_providers([TensorRTExecutionProvider::default()])?;
    }
    
    // 配置线程数
    builder.with_intra_threads(options.num_threads)?;
    
    let session = builder.commit_from_file(path)?;
    // ...
}
```

#### 6.2.4 形状推断
```rust
// 从 ONNX 模型元数据提取形状
let inputs: Vec<TensorSpec> = session
    .inputs()
    .iter()
    .map(|input| {
        let shape: Vec<i64> = input.input_type.tensor_type()
            .map(|t| t.shape.iter().map(|d| d.dim_value).collect())
            .unwrap_or_default();
        TensorSpec {
            name: input.name().to_string(),
            shape,
            dtype: "float32".to_string(),
        }
    })
    .collect();
```

### 6.3 测试覆盖
当前测试覆盖：
- ✅ 构建器链式调用
- ✅ TensorSpec 创建
- ❌ 真实 ONNX 模型加载（需要模型文件）
- ❌ 推理正确性验证
- ❌ 多线程并发测试
- ❌ 内存泄漏测试

### 6.4 生产环境注意事项
1. **模型版本管理**：ONNX 模型版本与代码版本需匹配
2. **内存限制**：大模型可能导致 OOM，需设置 `memory_limit`
3. **线程池配置**：合理设置 `num_threads` 避免 CPU 过载
4. **错误重试**：网络/IO 错误时考虑重试机制
5. **模型加密**：生产环境模型文件应考虑加密存储
