# inference.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`inference.rs` 是 `wifi-densepose-nn` crate 的**推理引擎抽象层**，提供统一的神经网络推理接口。该模块实现了：
- **后端抽象 trait**：`Backend` trait 统一不同推理引擎（ONNX、Mock、未来扩展）
- **推理引擎**：`InferenceEngine<B>` 包装后端并提供统计和异步功能
- **流水线组合**：`WiFiDensePosePipeline` 组合 Translator 和 DensePose 的端到端推理
- **引擎构建器**：`EngineBuilder` 提供流畅的 API 创建推理引擎

### 1.2 应用场景
1. **多后端部署**：同一套代码支持 ONNX Runtime、PyTorch (tch-rs)、Candle 等后端
2. **性能监控**：自动收集推理延迟统计（min/max/avg）
3. **批量推理**：支持批量输入的高效处理
4. **端到端流水线**：CSI → 视觉特征 → DensePose 的完整链路

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────┐
│                    InferenceEngine<B>                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Backend   │  │   Stats     │  │  InferenceOptions   │  │
│  │   (trait)   │  │  (RwLock)   │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
         ▲
         │ implements
    ┌────┴────┬──────────┬──────────┐
    ▼         ▼          ▼          ▼
OnnxBackend MockBackend  TchBackend CandleBackend
 (onnx.rs)  (inference.rs) (future)  (future)
```

---

## 2. 功能点目的

### 2.1 核心组件

| 组件 | 目的 | 关键特性 |
|------|------|---------|
| `InferenceOptions` | 推理配置参数 | GPU/CPU、线程数、批大小、内存限制 |
| `Backend` trait | 后端抽象接口 | 统一不同推理引擎的调用方式 |
| `MockBackend` | 测试用模拟后端 | 无需真实模型即可测试 |
| `InferenceEngine<B>` | 推理引擎包装器 | 统计收集、异步支持 |
| `InferenceStats` | 性能统计 | 延迟分布、调用次数 |
| `WiFiDensePosePipeline` | 端到端流水线 | CSI → DensePose 完整链路 |
| `EngineBuilder` | 引擎构建器 | 流畅 API、类型安全 |

### 2.2 InferenceOptions 配置

```rust
pub struct InferenceOptions {
    pub batch_size: usize,        // 批大小（默认 1）
    pub use_gpu: bool,            // 是否使用 GPU
    pub gpu_device_id: usize,     // GPU 设备 ID
    pub num_threads: usize,       // CPU 线程数（默认 4）
    pub optimize: bool,           // 启用模型优化（默认 true）
    pub memory_limit: usize,      // 内存限制（0 = 无限制）
    pub profiling: bool,          // 启用性能分析
}
```

### 2.3 Backend Trait 接口

```rust
pub trait Backend: Send + Sync {
    fn name(&self) -> &str;
    fn is_available(&self) -> bool;
    fn input_names(&self) -> Vec<String>;
    fn output_names(&self) -> Vec<String>;
    fn input_shape(&self, name: &str) -> Option<TensorShape>;
    fn output_shape(&self, name: &str) -> Option<TensorShape>;
    fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>>;
    fn run_single(&self, input: &Tensor) -> NnResult<Tensor>;  // 默认实现
    fn warmup(&self) -> NnResult<()>;  // 默认空实现
    fn memory_usage(&self) -> usize;   // 默认 0
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 InferenceStats
```rust
#[derive(Debug, Default, Clone)]
pub struct InferenceStats {
    pub total_inferences: u64,    // 总推理次数
    pub total_time_ms: f64,       // 总耗时（毫秒）
    pub avg_time_ms: f64,         // 平均耗时
    pub min_time_ms: f64,         // 最小耗时
    pub max_time_ms: f64,         // 最大耗时
    pub last_time_ms: f64,        // 上次耗时
}
```

统计更新逻辑：
```rust
pub fn record(&mut self, time_ms: f64) {
    self.total_inferences += 1;
    self.total_time_ms += time_ms;
    self.last_time_ms = time_ms;
    self.avg_time_ms = self.total_time_ms / self.total_inferences as f64;

    if self.total_inferences == 1 {
        self.min_time_ms = time_ms;
        self.max_time_ms = time_ms;
    } else {
        self.min_time_ms = self.min_time_ms.min(time_ms);
        self.max_time_ms = self.max_time_ms.max(time_ms);
    }
}
```

#### 3.1.2 InferenceEngine
```rust
pub struct InferenceEngine<B: Backend> {
    backend: B,
    options: InferenceOptions,
    stats: Arc<RwLock<InferenceStats>>,  // 线程安全统计
}
```

### 3.2 关键流程

#### 3.2.1 单输入推理流程
```rust
#[instrument(skip(self, input))]
pub fn infer(&self, input: &Tensor) -> NnResult<Tensor> {
    let start = std::time::Instant::now();

    // 执行推理
    let result = self.backend.run_single(input)?;

    let elapsed_ms = start.elapsed().as_secs_f64() * 1000.0;
    debug!(elapsed_ms = %elapsed_ms, "Inference completed");

    // 异步更新统计（best effort）
    let stats = self.stats.clone();
    tokio::spawn(async move {
        let mut stats = stats.write().await;
        stats.record(elapsed_ms);
    });

    Ok(result)
}
```

#### 3.2.2 批量推理流程
```rust
pub fn infer_batch(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
    inputs.iter().map(|input| self.infer(input)).collect()
}
```
注意：当前实现是顺序执行，未实现真正的并行批量推理。

#### 3.2.3 WiFiDensePosePipeline 流程
```rust
pub fn run(&self, csi_input: &Tensor) -> NnResult<DensePoseOutput> {
    // Step 1: CSI -> 视觉特征
    let visual_features = self.translator_backend.run_single(csi_input)?;

    // Step 2: 视觉特征 -> DensePose
    let mut inputs = HashMap::new();
    inputs.insert("features".to_string(), visual_features);
    let outputs = self.densepose_backend.run(inputs)?;

    // 提取输出
    let segmentation = outputs.get("segmentation").cloned()
        .ok_or_else(|| NnError::inference("Missing segmentation output"))?;
    let uv_coordinates = outputs.get("uv_coordinates").cloned()
        .ok_or_else(|| NnError::inference("Missing uv_coordinates output"))?;

    Ok(DensePoseOutput { segmentation, uv_coordinates, confidence: None })
}
```

#### 3.2.4 EngineBuilder 构建流程
```rust
let engine = EngineBuilder::new()
    .cpu()                    // 使用 CPU
    .batch_size(2)            // 批大小 2
    .threads(4)               // 4 线程
    .build_mock();            // 构建 Mock 引擎
```

### 3.3 MockBackend 实现

```rust
#[derive(Debug)]
pub struct MockBackend {
    name: String,
    input_shapes: HashMap<String, TensorShape>,
    output_shapes: HashMap<String, TensorShape>,
}

impl Backend for MockBackend {
    fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
        let mut outputs = HashMap::new();
        // 根据配置的输出形状生成零张量
        for (name, shape) in &self.output_shapes {
            let dims: Vec<usize> = shape.dims().to_vec();
            if dims.len() == 4 {
                outputs.insert(name.clone(), Tensor::zeros_4d([dims[0], dims[1], dims[2], dims[3]]));
            }
        }
        Ok(outputs)
    }
    // ...
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖模块 | 用途 | 关键引用 |
|---------|------|---------|
| `error.rs` | 错误类型 | `NnError`, `NnResult` |
| `tensor.rs` | 张量类型 | `Tensor`, `TensorShape` |
| `densepose.rs` | DensePose 输出 | `DensePoseConfig`, `DensePoseOutput` |
| `translator.rs` | Translator 配置 | `TranslatorConfig` |
| `onnx.rs` | ONNX 后端 | `OnnxBackend`（条件编译） |

### 4.2 外部调用方
| 调用方 | 路径 | 用途 |
|-------|------|------|
| `inference_bench.rs` | 基准测试 | 性能测试 |
| `vital_signs_classifier.rs` | `wifi-densepose-mat` | 生命体征分类 |
| `debris_model.rs` | `wifi-densepose-mat` | 废墟穿透模型 |

### 4.3 关键代码路径
```
inference.rs
├── InferenceOptions                    [行 17-66]
│   ├── default_batch_size()            [行 42-44]
│   ├── default_num_threads()           [行 46-48]
│   ├── default_optimize()              [行 50-52]
│   └── impl InferenceOptions           [行 68-94]
├── Backend trait                       [行 96-151]
│   ├── run_single() 默认实现           [行 120-140]
│   ├── warmup() 默认实现               [行 142-145]
│   └── memory_usage() 默认实现         [行 147-150]
├── MockBackend                         [行 153-224]
│   ├── new()                           [行 161-169]
│   ├── with_input()                    [行 171-175]
│   ├── with_output()                   [行 177-181]
│   └── impl Backend                    [行 184-223]
├── InferenceStats                      [行 234-267]
│   └── record()                        [行 253-266]
├── InferenceEngine<B>                  [行 226-353]
│   ├── new()                           [行 269-277]
│   ├── infer()                         [行 301-318]
│   ├── infer_named()                   [行 321-331]
│   ├── infer_batch()                   [行 334-336]
│   ├── stats()                         [行 339-341]
│   └── reset_stats()                   [行 344-347]
├── WiFiDensePosePipeline               [行 355-426]
│   ├── new()                           [行 369-385]
│   └── run()                           [行 388-415]
├── EngineBuilder                       [行 428-505]
│   ├── new()                           [行 434-441]
│   ├── options()                       [行 443-447]
│   ├── model_path()                    [行 449-453]
│   ├── gpu()                           [行 455-460]
│   ├── cpu()                           [行 462-466]
│   ├── batch_size()                    [行 468-472]
│   ├── threads()                       [行 474-478]
│   ├── build_mock()                    [行 480-487]
│   └── build_onnx()                    [行 489-498]
└── Tests                               [行 507-569]
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖
| Crate | 用途 | 特征 |
|-------|------|------|
| `serde` | 配置序列化 | `Serialize`, `Deserialize` |
| `tokio` | 异步运行时 | `sync::RwLock`, `spawn` |
| `tracing` | 日志追踪 | `#[instrument]`, `debug!` |
| `parking_lot` | 同步原语（onnx.rs 使用） | `RwLock` |

### 5.2 与 onnx.rs 的集成
```rust
// EngineBuilder 中的条件编译方法
#[cfg(feature = "onnx")]
pub fn build_onnx(self) -> NnResult<InferenceEngine<crate::onnx::OnnxBackend>> {
    let model_path = self.model_path
        .ok_or_else(|| NnError::config("Model path required for ONNX backend"))?;
    let backend = crate::onnx::OnnxBackend::from_file(&model_path)?;
    Ok(InferenceEngine::new(backend, self.options))
}
```

### 5.3 与 wifi-densepose-mat 的集成
```rust
// vital_signs_classifier.rs
use wifi_densepose_nn::{OnnxBackend, OnnxSession, InferenceOptions, Tensor, TensorShape};

// debris_model.rs
use wifi_densepose_nn::{OnnxBackend, OnnxSession, InferenceOptions, Tensor, TensorShape};
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险
| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| 统计更新异步但无上限 | 中 | `tokio::spawn` 可能堆积大量任务 |
| 批量推理未并行化 | 中 | `infer_batch` 是顺序执行 |
| 无内存池 | 低 | 每次推理分配新张量 |

#### 6.1.2 功能边界
| 边界 | 说明 |
|------|------|
| Pipeline 同步执行 | `WiFiDensePosePipeline::run` 是同步方法 |
| 单输入限制 | `run_single` 只使用第一个输入/输出 |
| 无动态批处理 | 批大小固定，不支持动态批处理 |
| 无超时机制 | 推理可能无限阻塞 |

### 6.2 改进建议

#### 6.2.1 批量推理并行化
```rust
pub async fn infer_batch_parallel(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
    use futures::future::join_all;
    
    let futures: Vec<_> = inputs.iter()
        .map(|input| self.infer_async(input))
        .collect();
    
    join_all(futures).await.into_iter().collect()
}
```

#### 6.2.2 添加超时机制
```rust
pub async fn infer_with_timeout(
    &self, 
    input: &Tensor,
    timeout: Duration
) -> NnResult<Tensor> {
    tokio::time::timeout(timeout, self.infer_async(input))
        .await
        .map_err(|_| NnError::inference("Inference timeout"))?
}
```

#### 6.2.3 动态批处理
```rust
pub struct DynamicBatcher<B: Backend> {
    engine: InferenceEngine<B>,
    pending: VecDeque<(Tensor, oneshot::Sender<NnResult<Tensor>>)>,
    max_batch_size: usize,
    max_wait_time: Duration,
}

impl<B: Backend> DynamicBatcher<B> {
    pub async fn submit(&self, input: Tensor) -> NnResult<Tensor> {
        let (tx, rx) = oneshot::channel();
        self.pending.push_back((input, tx));
        rx.await.map_err(|_| NnError::inference("Channel closed"))?
    }
}
```

#### 6.2.4 内存池优化
```rust
pub struct TensorPool {
    available: Vec<Tensor>,
    max_size: usize,
}

impl TensorPool {
    pub fn acquire(&mut self, shape: TensorShape) -> Tensor {
        // 从池中获取或创建新张量
    }
    
    pub fn release(&mut self, tensor: Tensor) {
        // 归还到池中
    }
}
```

### 6.3 测试覆盖
当前测试覆盖：
- ✅ InferenceOptions 构建
- ✅ MockBackend 基本功能
- ✅ EngineBuilder 构建
- ✅ InferenceStats 统计
- ❌ 异步统计更新测试
- ❌ 并发推理测试
- ❌ 错误恢复测试
- ❌ 内存压力测试

### 6.4 生产环境建议
1. **监控集成**：将 `InferenceStats` 导出到 Prometheus/StatsD
2. **限流保护**：添加最大并发推理限制
3. **优雅降级**：后端失败时自动切换到 MockBackend
4. **预热策略**：服务启动时执行 `warmup()`
