# inference.rs 深度研究文档

## 场景与职责

`inference.rs` 是 WiFi-DensePose 神经网络 crate 的推理引擎抽象层，提供统一的接口用于在不同后端（ONNX Runtime、tch-rs、Candle）上执行神经网络推理。该模块实现了后端无关的推理流程和性能统计。

### 核心职责
1. **后端抽象**：定义 `Backend` trait，统一不同推理引擎的接口
2. **推理引擎**：实现 `InferenceEngine`，包装后端并提供高级功能
3. **管道编排**：实现 `WiFiDensePosePipeline`，组合 ModalityTranslator 和 DensePose
4. **性能监控**：收集推理统计信息（延迟、吞吐量）
5. **引擎构建**：提供 `EngineBuilder` 简化引擎创建

### 在项目中的位置
```
输入数据 → InferenceEngine → Backend → 输出结果
                ↓
        WiFiDensePosePipeline (两阶段：Translator → DensePose)
```

---

## 功能点目的

### 1. InferenceOptions - 推理配置
- **目的**：配置推理执行参数
- **关键字段**：
  - `batch_size`: 批处理大小（默认 1）
  - `use_gpu`: GPU 加速开关
  - `gpu_device_id`: GPU 设备 ID
  - `num_threads`: CPU 线程数（默认 4）
  - `optimize`: 模型优化开关（默认 true）
  - `memory_limit`: 内存限制（字节）
  - `profiling`: 性能分析开关

### 2. Backend Trait - 后端抽象
- **目的**：定义所有推理后端必须实现的接口
- **核心方法**：
  - `run()`: 执行多输入推理
  - `run_single()`: 执行单输入推理（默认实现）
  - `input_names/output_names`: 获取张量名称
  - `input_shape/output_shape`: 获取张量形状
  - `warmup()`: 预热模型

### 3. MockBackend - 测试后端
- **目的**：提供不依赖实际模型的测试实现
- **用途**：单元测试、基准测试、CI/CD

### 4. InferenceEngine - 推理引擎
- **目的**：包装 Backend，提供统计和异步功能
- **功能**：
  - 自动计时和统计收集
  - 异步统计更新（使用 tokio）
  - 批处理推理

### 5. WiFiDensePosePipeline - 完整管道
- **目的**：实现 CSI → 视觉特征 → DensePose 的端到端推理
- **两阶段**：
  1. ModalityTranslator: CSI → 视觉特征
  2. DensePose: 视觉特征 → 部位分割 + UV

### 6. EngineBuilder - 引擎构建器
- **目的**：简化引擎创建，支持链式配置
- **方法**：`cpu()`, `gpu()`, `batch_size()`, `threads()`, `build_mock()`, `build_onnx()`

---

## 具体技术实现

### 关键数据结构

```rust
// 推理选项
pub struct InferenceOptions {
    pub batch_size: usize,
    pub use_gpu: bool,
    pub gpu_device_id: usize,
    pub num_threads: usize,
    pub optimize: bool,
    pub memory_limit: usize,
    pub profiling: bool,
}

// 推理统计
pub struct InferenceStats {
    pub total_inferences: u64,
    pub total_time_ms: f64,
    pub avg_time_ms: f64,
    pub min_time_ms: f64,
    pub max_time_ms: f64,
    pub last_time_ms: f64,
}

// 推理引擎
pub struct InferenceEngine<B: Backend> {
    backend: B,
    options: InferenceOptions,
    stats: Arc<RwLock<InferenceStats>>,  // 线程安全统计
}

// WiFi-DensePose 管道
pub struct WiFiDensePosePipeline<B: Backend> {
    translator_backend: B,
    densepose_backend: B,
    translator_config: TranslatorConfig,
    densepose_config: DensePoseConfig,
    options: InferenceOptions,
}
```

### 关键流程

#### 1. 推理执行流程（infer）
```rust
pub fn infer(&self, input: &Tensor) -> NnResult<Tensor> {
    let start = std::time::Instant::now();
    
    // 执行推理
    let result = self.backend.run_single(input)?;
    
    // 计算耗时
    let elapsed_ms = start.elapsed().as_secs_f64() * 1000.0;
    
    // 异步更新统计
    let stats = self.stats.clone();
    tokio::spawn(async move {
        let mut stats = stats.write().await;
        stats.record(elapsed_ms);
    });
    
    Ok(result)
}
```

#### 2. 管道执行流程（WiFiDensePosePipeline::run）
```
CSI 输入 (B, C_csi, H, W)
    ↓
translator_backend.run_single() → 视觉特征 (B, C_vis, H', W')
    ↓
densepose_backend.run() → {segmentation, uv_coordinates}
    ↓
DensePoseOutput
```

**代码路径**：行 389-415

```rust
pub fn run(&self, csi_input: &Tensor) -> NnResult<DensePoseOutput> {
    // Step 1: CSI → 视觉特征
    let visual_features = self.translator_backend.run_single(csi_input)?;
    
    // Step 2: 视觉特征 → DensePose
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

#### 3. 统计更新流程
```rust
impl InferenceStats {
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
}
```

### Backend Trait 默认实现

```rust
pub trait Backend: Send + Sync {
    fn run_single(&self, input: &Tensor) -> NnResult<Tensor> {
        // 默认实现：包装为 HashMap 调用 run()
        let input_names = self.input_names();
        let output_names = self.output_names();
        
        let mut inputs = HashMap::new();
        inputs.insert(input_names[0].clone(), input.clone());
        
        let outputs = self.run(inputs)?;
        outputs.into_iter().next().map(|(_, v)| v)
            .ok_or_else(|| NnError::inference("No outputs returned"))
    }
    
    fn warmup(&self) -> NnResult<()> { Ok(()) }
    fn memory_usage(&self) -> usize { 0 }
}
```

---

## 关键代码路径与文件引用

### 核心方法路径
| 方法 | 行号 | 描述 |
|------|------|------|
| `InferenceOptions::cpu` | 70-72 | 创建 CPU 配置 |
| `InferenceOptions::gpu` | 75-81 | 创建 GPU 配置 |
| `Backend::run_single` | 120-140 | 单输入推理默认实现 |
| `MockBackend::run` | 209-223 | Mock 后端实现 |
| `InferenceStats::record` | 253-266 | 统计记录 |
| `InferenceEngine::infer` | 302-318 | 推理执行（带计时） |
| `InferenceEngine::infer_batch` | 334-336 | 批处理推理 |
| `WiFiDensePosePipeline::run` | 389-415 | 端到端管道 |
| `EngineBuilder::build_mock` | 481-487 | 构建 Mock 引擎 |
| `EngineBuilder::build_onnx` | 490-498 | 构建 ONNX 引擎 |

### 测试覆盖
| 测试 | 行号 | 覆盖功能 |
|------|------|----------|
| `test_inference_options` | 512-521 | 选项创建 |
| `test_mock_backend` | 524-533 | Mock 后端 |
| `test_engine_builder` | 536-545 | 引擎构建 |
| `test_inference_stats` | 548-558 | 统计计算 |
| `test_inference_engine` | 561-568 | 引擎推理 |

---

## 依赖与外部交互

### 内部依赖
| 模块 | 用途 |
|------|------|
| `crate::densepose::{DensePoseConfig, DensePoseOutput}` | DensePose 配置和输出 |
| `crate::error::{NnError, NnResult}` | 错误处理 |
| `crate::tensor::{Tensor, TensorShape}` | 张量抽象 |
| `crate::translator::TranslatorConfig` | 翻译器配置 |

### 外部依赖
| Crate | 用途 |
|-------|------|
| `serde::{Deserialize, Serialize}` | 配置序列化 |
| `std::collections::HashMap` | 输入/输出映射 |
| `std::sync::Arc` | 共享所有权 |
| `tokio::sync::RwLock` | 异步读写锁 |
| `tracing::{debug, info, instrument}` | 日志和追踪 |

### 调用关系
```
inference.rs
    ↑ 使用
    ├── densepose.rs (DensePoseConfig, DensePoseOutput)
    ├── error.rs (NnError, NnResult)
    ├── tensor.rs (Tensor, TensorShape)
    └── translator.rs (TranslatorConfig)
    
    ↓ 被使用
    ├── lib.rs (pub mod inference, 重导出 Backend, InferenceEngine, InferenceOptions)
    └── benches/inference_bench.rs (基准测试)
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 异步统计更新的可靠性
- **问题**：`infer()` 使用 `tokio::spawn` 异步更新统计，可能丢失更新
- **代码**：行 312-315
- **影响**：高并发时统计可能不准确
- **建议**：考虑使用 `tokio::sync::mpsc` 或原子操作

#### 2. 管道错误处理
- **问题**：`WiFiDensePosePipeline::run` 在第一阶段失败时直接返回，不清理资源
- **代码**：行 391
- **建议**：添加资源清理或状态恢复机制

#### 3. MockBackend 的局限性
- **问题**：`MockBackend::run` 只处理 4D 张量，忽略其他维度
- **代码**：行 214-219
- **影响**：测试覆盖不完整

#### 4. 批处理推理效率
- **问题**：`infer_batch` 是顺序执行，未利用并行性
- **代码**：行 334-336
- **建议**：使用 `rayon` 或 `tokio::join!` 并行化

### 边界条件

| 边界 | 处理 | 状态 |
|------|------|------|
| 空输入列表 | `run_single` 检查 | ✅ 已处理 |
| 空输出 | 返回错误 | ✅ 已处理 |
| stats 未初始化 | 使用 Default | ✅ 已处理 |
| 异步运行时未启动 | 统计更新失败 | ⚠️ 潜在问题 |

### 改进建议

#### 高优先级
1. **添加推理超时机制**
   ```rust
   pub fn infer_with_timeout(&self, input: &Tensor, timeout: Duration) 
       -> NnResult<Tensor> {
       tokio::time::timeout(timeout, self.infer(input)).await?
   }
   ```

2. **实现真正的批处理**
   ```rust
   pub fn infer_batch_parallel(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
       use rayon::prelude::*;
       inputs.par_iter().map(|input| self.infer(input)).collect()
   }
   ```

3. **添加推理队列**
   ```rust
   pub struct InferenceQueue<B: Backend> {
       engine: InferenceEngine<B>,
       queue: mpsc::Receiver<InferenceRequest>,
   }
   ```

#### 中优先级
4. **支持动态批次**
   ```rust
   pub fn infer_dynamic(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
       // 根据 memory_limit 自动分批
   }
   ```

5. **添加模型版本管理**
   ```rust
   pub struct VersionedBackend<B: Backend> {
       backend: B,
       version: String,
       checksum: String,
   }
   ```

6. **实现 A/B 测试支持**
   ```rust
   pub struct ABTestBackend<A: Backend, B: Backend> {
       backend_a: A,
       backend_b: B,
       split_ratio: f64,
   }
   ```

#### 低优先级
7. **添加更多指标**
   - GPU 利用率
   - 内存带宽使用
   - 缓存命中率

8. **支持推理缓存**
   ```rust
   pub struct CachedBackend<B: Backend> {
       backend: B,
       cache: LruCache<TensorHash, Tensor>,
   }
   ```

### 性能优化建议

#### 当前瓶颈
1. **统计锁竞争**：`Arc<RwLock<InferenceStats>>` 可能成为瓶颈
2. **HashMap 分配**：每次推理都创建新的 HashMap

#### 优化方案
```rust
// 使用原子统计避免锁
pub struct AtomicStats {
    total_inferences: AtomicU64,
    total_time_ns: AtomicU64,
}

// 复用 HashMap
pub fn infer_with_reused_map(&self, input: &Tensor, 
    inputs: &mut HashMap<String, Tensor>) -> NnResult<Tensor> {
    inputs.clear();
    inputs.insert("input".to_string(), input.clone());
    // ...
}
```

### 测试改进建议
1. 添加并发测试
2. 添加性能回归测试
3. 添加内存泄漏测试
