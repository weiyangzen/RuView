# onnx.rs 深度研究文档

## 场景与职责

`onnx.rs` 是 `wifi-densepose-nn` crate 的 ONNX Runtime 后端实现模块，提供 ONNX 模型的加载、执行和管理功能。该模块通过 `ort` crate 与 ONNX Runtime 交互，支持从文件或内存加载模型，并提供统一的 Backend trait 实现。

### 核心职责
1. **模型加载**：从文件系统或内存字节加载 ONNX 模型
2. **会话管理**：管理 ONNX Runtime 会话的生命周期
3. **张量转换**：在 crate 的 Tensor 类型和 ORT 张量之间转换
4. **后端实现**：实现 Backend trait，集成到推理引擎
5. **元数据提取**：获取模型输入/输出信息

### 在项目中的位置
```
输入数据 → OnnxBackend → OnnxSession → ONNX Runtime → 输出数据
                ↑
        InferenceEngine (通过 Backend trait)
```

---

## 功能点目的

### 1. OnnxSession - ONNX 会话包装
- **目的**：包装 `ort::Session`，管理模型会话
- **功能**：
  - 从文件加载模型
  - 从内存字节加载模型
  - 执行推理
  - 提取输入/输出元数据

### 2. OnnxBackend - 后端实现
- **目的**：实现 `Backend` trait，提供统一的推理接口
- **特性**：
  - 线程安全（使用 `Arc<RwLock<OnnxSession>>`）
  - 支持预热（warmup）
  - 支持配置选项

### 3. OnnxModelInfo - 模型元数据
- **目的**：提供模型信息而不创建完整会话
- **信息**：生产者名称、版本、域、描述、输入/输出规范

### 4. TensorSpec - 张量规范
- **目的**：描述模型输入/输出的张量形状和数据类型
- **字段**：名称、形状、数据类型

### 5. OnnxBackendBuilder - 后端构建器
- **目的**：简化 ONNX 后端的创建
- **方法**：支持文件路径、内存字节、GPU/CPU 配置

---

## 具体技术实现

### 关键数据结构

```rust
// ONNX 会话包装
pub struct OnnxSession {
    session: Session,
    input_names: Vec<String>,
    output_names: Vec<String>,
    input_shapes: HashMap<String, TensorShape>,
    output_shapes: HashMap<String, TensorShape>,
}

// ONNX 后端
pub struct OnnxBackend {
    session: Arc<parking_lot::RwLock<OnnxSession>>,
    options: InferenceOptions,
}

// 模型元数据
pub struct OnnxModelInfo {
    pub producer_name: Option<String>,
    pub model_version: Option<i64>,
    pub domain: Option<String>,
    pub description: Option<String>,
    pub inputs: Vec<TensorSpec>,
    pub outputs: Vec<TensorSpec>,
}

// 张量规范
pub struct TensorSpec {
    pub name: String,
    pub shape: Vec<i64>,
    pub dtype: String,
}
```

### 关键流程

#### 1. 模型加载流程（from_file）
```rust
pub fn from_file<P: AsRef<Path>>(path: P, _options: &InferenceOptions) -> NnResult<Self> {
    // 1. 创建会话构建器
    let session = Session::builder()
        .map_err(|e| NnError::model_load(format!("Failed to create session builder: {}", e)))?
        // 2. 从文件加载模型
        .commit_from_file(path)
        .map_err(|e| NnError::model_load(format!("Failed to load model: {}", e)))?;
    
    // 3. 提取输入/输出名称
    let input_names: Vec<String> = session.inputs()
        .iter()
        .map(|input| input.name().to_string())
        .collect();
    
    let output_names: Vec<String> = session.outputs()
        .iter()
        .map(|output| output.name().to_string())
        .collect();
    
    // 4. 返回会话
    Ok(Self { session, input_names, output_names, input_shapes: HashMap::new(), output_shapes: HashMap::new() })
}
```

#### 2. 推理执行流程（run）
```rust
pub fn run(&mut self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
    // 1. 获取第一个输入张量
    let first_input_name = self.input_names.first()
        .ok_or_else(|| NnError::inference("No input names defined"))?;
    
    let tensor = inputs.get(first_input_name)
        .ok_or_else(|| NnError::invalid_input(format!("Missing input: {}", first_input_name)))?;
    
    // 2. 转换为 ndarray
    let arr = tensor.as_array4()?;
    let shape: Vec<i64> = arr.shape().iter().map(|&d| d as i64).collect();
    let data: Vec<f32> = arr.iter().cloned().collect();
    
    // 3. 创建 ORT 张量
    let ort_tensor = ort::value::Tensor::from_array((shape, data))
        .map_err(|e| NnError::tensor_op(format!("Failed to create ORT tensor: {}", e)))?;
    
    // 4. 构建输入
    let session_inputs = ort::inputs![first_input_name.as_str() => ort_tensor];
    
    // 5. 执行推理
    let session_outputs = self.session
        .run(session_inputs)
        .map_err(|e| NnError::inference(format!("Inference failed: {}", e)))?;
    
    // 6. 提取输出
    let mut result = HashMap::new();
    for name in self.output_names.iter() {
        if let Some(output) = session_outputs.get(name.as_str()) {
            if let Ok((shape, data)) = output.try_extract_tensor::<f32>() {
                // 转换为 Tensor 并插入结果
            }
        }
    }
    
    Ok(result)
}
```

#### 3. Backend trait 实现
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
        self.session.write().run(inputs)
    }
    
    fn warmup(&self) -> NnResult<()> {
        // 使用虚拟输入预热
        let session = self.session.read();
        let mut dummy_inputs = HashMap::new();
        // ... 创建虚拟输入
        drop(session);
        
        if !dummy_inputs.is_empty() {
            let _ = self.run(dummy_inputs)?;
            info!("ONNX warmup completed");
        }
        Ok(())
    }
}
```

### 张量转换实现

```rust
// 从 crate Tensor 到 ORT Tensor
let shape: Vec<i64> = arr.shape().iter().map(|&d| d as i64).collect();
let data: Vec<f32> = arr.iter().cloned().collect();
let ort_tensor = ort::value::Tensor::from_array((shape, data))?;

// 从 ORT Tensor 到 crate Tensor
if let Ok((shape, data)) = output.try_extract_tensor::<f32>() {
    let dims: Vec<usize> = shape.iter().map(|&d| d as usize).collect();
    if dims.len() == 4 {
        let arr4 = ndarray::Array4::from_shape_vec(
            (dims[0], dims[1], dims[2], dims[3]),
            data.to_vec(),
        )?;
        result.insert(name.clone(), Tensor::Float4D(arr4));
    }
}
```

---

## 关键代码路径与文件引用

### 核心方法路径
| 方法 | 行号 | 描述 |
|------|------|------|
| `OnnxSession::from_file` | 37-77 | 从文件加载模型 |
| `OnnxSession::from_bytes` | 80-110 | 从内存加载模型 |
| `OnnxSession::run` | 123-179 | 执行推理 |
| `OnnxBackend::from_file` | 198-205 | 创建后端（文件） |
| `OnnxBackend::from_file_with_options` | 208-214 | 创建后端（带选项） |
| `Backend::run` | 266-268 | Backend trait 实现 |
| `Backend::warmup` | 270-293 | 预热实现 |
| `load_model_info` | 325-363 | 加载模型元数据 |
| `OnnxBackendBuilder::build` | 420-428 | 构建后端 |

### 测试覆盖
| 测试 | 行号 | 覆盖功能 |
|------|------|----------|
| `test_onnx_backend_builder` | 442-450 | 构建器配置 |
| `test_tensor_spec` | 453-462 | 张量规范 |

---

## 依赖与外部交互

### 内部依赖
| 模块 | 用途 |
|------|------|
| `crate::error::{NnError, NnResult}` | 错误处理 |
| `crate::inference::InferenceOptions` | 推理选项 |
| `crate::tensor::{Tensor, TensorShape}` | 张量类型 |

### 外部依赖
| Crate | 用途 |
|-------|------|
| `ort::session::Session` | ONNX Runtime 会话 |
| `ort::value::Tensor` | ORT 张量类型 |
| `ort::inputs!` | 输入构建宏 |
| `parking_lot::RwLock` | 读写锁 |
| `tracing::info` | 日志记录 |

### 调用关系
```
onnx.rs
    ↑ 使用
    ├── error.rs (NnError, NnResult)
    ├── inference.rs (InferenceOptions, Backend)
    └── tensor.rs (Tensor, TensorShape)
    
    ↓ 被使用
    └── lib.rs (条件重导出 OnnxBackend, OnnxSession)
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 单输入限制
- **问题**：`run()` 方法只处理第一个输入，不支持多输入模型
- **代码**：行 125-130
- **影响**：无法处理具有多个输入的 ONNX 模型
- **建议**：遍历所有输入名称，构建完整的输入映射

#### 2. 张量转换性能
- **问题**：每次推理都进行数据拷贝（`arr.iter().cloned().collect()`）
- **代码**：行 136
- **影响**：大数据量时性能下降
- **建议**：使用 `as_slice()` 避免拷贝，或实现零拷贝转换

#### 3. 形状信息不完整
- **问题**：`input_shapes` 和 `output_shapes` 初始化为空，未从模型提取
- **代码**：行 61-62, 100-101
- **影响**：`warmup()` 无法创建正确形状的虚拟输入
- **建议**：从 ONNX 模型元数据提取形状信息

#### 4. 锁竞争
- **问题**：`run()` 需要获取写锁，阻塞并发推理
- **代码**：行 267
- **影响**：高并发场景性能受限
- **建议**：考虑使用 `Session::run_async` 或连接池

#### 5. 错误处理粒度
- **问题**：ORT 错误转换为通用字符串错误，丢失错误类型信息
- **代码**：行 44-45
- **影响**：调用方无法根据错误类型做出特定响应

### 边界条件

| 边界 | 处理 | 状态 |
|------|------|------|
| 空输入名称列表 | 返回错误 | ✅ 已处理 |
| 缺失输入张量 | 返回错误 | ✅ 已处理 |
| 输出提取失败 | 跳过该输出 | ⚠️ 静默忽略 |
| 非 4D 输出 | 转为 FloatND | ✅ 已处理 |
| 会话创建失败 | 返回 ModelLoad 错误 | ✅ 已处理 |

### 改进建议

#### 高优先级
1. **支持多输入模型**
   ```rust
   pub fn run(&mut self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
       let mut session_inputs = Vec::new();
       for name in &self.input_names {
           let tensor = inputs.get(name)
               .ok_or_else(|| NnError::invalid_input(format!("Missing input: {}", name)))?;
           let ort_tensor = convert_to_ort(tensor)?;
           session_inputs.push((name.as_str(), ort_tensor));
       }
       // ...
   }
   ```

2. **优化张量转换**
   ```rust
   // 使用 as_slice 避免拷贝
   let data = arr.as_slice()
       .ok_or_else(|| NnError::tensor_op("Non-contiguous array"))?;
   let ort_tensor = ort::value::Tensor::from_array((shape, data.to_vec()))?;
   ```

3. **提取模型形状信息**
   ```rust
   let input_shapes: HashMap<String, TensorShape> = session.inputs()
       .iter()
       .map(|input| {
           let shape = input.input_type.tensor_dimensions()
               .map(|dims| TensorShape::new(dims.iter().map(|&d| d as usize).collect()))
               .unwrap_or_default();
           (input.name().to_string(), shape)
       })
       .collect();
   ```

#### 中优先级
4. **实现异步推理**
   ```rust
   pub async fn run_async(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
       // 使用 tokio::task::spawn_blocking 或 ort 的异步 API
   }
   ```

5. **添加执行提供程序配置**
   ```rust
   pub fn with_execution_provider(mut self, provider: ExecutionProvider) -> Self {
       self.execution_provider = Some(provider);
       self
   }
   ```

6. **支持动态形状**
   ```rust
   pub fn run_with_shapes(&mut self, inputs: HashMap<String, Tensor>, 
                          input_shapes: HashMap<String, Vec<i64>>) -> NnResult<HashMap<String, Tensor>> {
       // 处理动态批次大小
   }
   ```

#### 低优先级
7. **添加模型优化选项**
   ```rust
   pub fn with_optimization_level(mut self, level: GraphOptimizationLevel) -> Self {
       self.optimization_level = level;
       self
   }
   ```

8. **实现模型序列化缓存**
   ```rust
   pub struct CachedOnnxBackend {
       session_cache: LruCache<String, Arc<RwLock<OnnxSession>>>,
   }
   ```

### 性能优化建议

#### 当前瓶颈
1. **数据拷贝**：张量转换时的 `cloned().collect()`
2. **锁粒度**：整个推理过程持有写锁
3. **内存分配**：每次推理都创建新的 HashMap

#### 优化方案
```rust
// 1. 使用对象池复用张量缓冲区
pub struct TensorPool {
    buffers: Vec<Vec<f32>>,
}

// 2. 使用读锁优化并发
impl OnnxBackend {
    pub fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
        // 使用 read lock 检查，只在必要时获取 write lock
    }
}

// 3. 预分配输出缓冲区
pub fn run_with_preallocated(&mut self, inputs: HashMap<String, Tensor>,
                             outputs: &mut HashMap<String, Tensor>) -> NnResult<()> {
    // 复用输出缓冲区
}
```

### 测试改进建议
1. 添加真实 ONNX 模型测试（使用小型测试模型）
2. 添加性能基准测试
3. 添加并发安全测试
4. 添加内存泄漏测试
