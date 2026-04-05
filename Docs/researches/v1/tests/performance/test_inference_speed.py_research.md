# 研究文档：test_inference_speed.py

## 场景与职责

`test_inference_speed.py` 是 WiFi-DensePose 项目 v1 版本的 ML 模型推理速度性能测试模块，位于 `v1/tests/performance/` 目录下。该模块负责：

1. **模型推理速度测试**：验证不同复杂度模型（轻量/标准/高精度）的推理性能
2. **批处理性能测试**：评估批量推理的效率和吞吐量
3. **持续推理性能测试**：验证长时间运行下的推理稳定性
4. **内存使用监控**：检测推理过程中的内存泄漏和异常增长
5. **模型优化验证**：测试模型预热、并发推理等优化技术的效果
6. **推理准确性验证**：确保性能优化不影响预测质量

该测试模块针对 WiFi-DensePose 系统的核心 ML 组件——姿态估计模型，使用 Mock 对象模拟模型行为，避免对真实 PyTorch 模型和 GPU 硬件的依赖。

## 功能点目的

### 1. MockPoseModel 类
模拟姿态估计模型的核心类，用于在无真实模型依赖的情况下进行性能测试：

- **模型复杂度模拟**：支持轻量(lightweight/20ms)、标准(standard/50ms)、高精度(high_accuracy/150ms)三种模式
- **推理计时**：精确测量单次和批量推理时间
- **性能统计**：收集总推理次数、平均推理时间、吞吐量(FPS)等指标
- **批处理支持**：模拟不同批次大小的推理性能

### 2. TestInferenceSpeed 测试类
基础推理速度测试，包含：

- **单推理速度测试**：验证单次推理时间（目标 < 100ms）
- **模型复杂度对比**：比较三种复杂度模型的推理速度（轻量 < 标准 < 高精度）
- **批处理性能测试**：测试批次大小 1/4/8/16 的性能表现，验证批量效率
- **持续推理性能**：50 次连续推理，验证平均时间 < 100ms，标准差 < 20ms，吞吐量 > 10 FPS

### 3. TestInferenceOptimization 测试类
推理优化技术验证：

- **模型预热效果**：验证预热后推理速度是否提升
- **并发推理性能**：3 个模型实例并发推理，验证并行执行效率
- **内存使用监控**：20 次推理过程中监控内存增长（目标 < 50MB 增量，总计 < 100MB）

### 4. TestInferenceAccuracy 测试类
推理准确性验证（性能与质量平衡）：

- **预测一致性**：验证多次推理结果结构一致，时间方差 < 均值 50%
- **置信度分布**：验证置信度分数在合理范围（0.3-0.95 平均值）
- **关键点检测质量**：验证 17 个关键点格式正确，坐标和置信度有效

### 5. TestInferenceScaling 测试类
推理扩展特性测试：

- **输入尺寸扩展性**：测试不同输入尺寸（32×16 到 256×128）的推理时间变化
- **负载下吞吐量**：5 秒持续推理，验证吞吐量 > 5 FPS，完成 > 20 次推理

### 6. TestInferenceBenchmarks 测试类
基准测试（标记为 `@pytest.mark.benchmark`）：

- **轻量模型基准**：验证轻量模型推理 < 50ms
- **批处理基准**：验证 8 批次推理 < 200ms

## 具体技术实现

### 关键流程

#### 1. Mock 模型推理流程
```python
async def predict(self, features: np.ndarray) -> Dict[str, Any]:
    if not self.is_loaded:
        raise RuntimeError("Model not loaded")
    
    start_time = time.time()
    
    # 1. 计算批次大小
    batch_size = features.shape[0] if len(features.shape) > 2 else 1
    
    # 2. 计算推理时间（基于模型复杂度和批次大小）
    inference_time = self.base_inference_time * batch_size
    inference_time *= np.random.uniform(0.8, 1.2)  # 添加方差
    
    # 3. 模拟推理延迟
    await asyncio.sleep(inference_time)
    
    end_time = time.time()
    actual_inference_time = end_time - start_time
    
    # 4. 更新统计
    self.inference_count += batch_size
    self.total_inference_time += actual_inference_time
    
    # 5. 生成 Mock 预测结果
    predictions = self._generate_predictions(batch_size)
    
    return {
        "predictions": predictions,
        "inference_time_ms": actual_inference_time * 1000,
        "model_complexity": self.model_complexity,
        "batch_size": batch_size
    }
```

#### 2. 模型加载流程
```python
async def load_model(self):
    # 根据复杂度模拟不同的加载时间
    load_time = {
        "lightweight": 0.5,    # 0.5 秒
        "standard": 2.0,       # 2 秒
        "high_accuracy": 5.0   # 5 秒
    }.get(self.model_complexity, 2.0)
    
    await asyncio.sleep(load_time)
    self.is_loaded = True
```

#### 3. 性能统计计算流程
```python
def get_performance_stats(self) -> Dict[str, Any]:
    avg_inference_time = (
        self.total_inference_time / self.inference_count 
        if self.inference_count > 0 else 0
    )
    
    return {
        "total_inferences": self.inference_count,
        "total_time_seconds": self.total_inference_time,
        "average_inference_time_ms": avg_inference_time * 1000,
        "throughput_fps": 1.0 / avg_inference_time if avg_inference_time > 0 else 0,
        "model_complexity": self.model_complexity
    }
```

#### 4. 批处理性能测试流程
```python
async def test_batch_inference_performance_should_fail_initially(self, standard_model):
    batch_sizes = [1, 4, 8, 16]
    results = {}
    
    for batch_size in batch_sizes:
        # 创建批次特征
        batch_features = np.random.rand(batch_size, 64, 32)
        
        start_time = time.time()
        result = await standard_model.predict(batch_features)
        end_time = time.time()
        
        total_time = (end_time - start_time) * 1000
        per_sample_time = total_time / batch_size
        
        results[batch_size] = {
            "total_time_ms": total_time,
            "per_sample_time_ms": per_sample_time,
            "throughput_fps": 1000 / per_sample_time,
            "predictions": len(result["predictions"])
        }
    
    # 验证：批次越大，单样本处理时间越短
    assert results[1]["per_sample_time_ms"] > results[4]["per_sample_time_ms"]
    assert results[4]["per_sample_time_ms"] > results[8]["per_sample_time_ms"]
```

#### 5. 内存监控流程
```python
async def test_memory_usage_during_inference_should_fail_initially(self, standard_model, sample_features):
    process = psutil.Process(os.getpid())
    
    await standard_model.load_model()
    initial_memory = process.memory_info().rss
    
    # 运行多次推理并监控内存
    for i in range(20):
        await standard_model.predict(sample_features)
        
        if i % 5 == 0:
            current_memory = process.memory_info().rss
            memory_increase = current_memory - initial_memory
            
            # 每 5 次检查，内存增长应 < 50MB
            assert memory_increase < 50 * 1024 * 1024
    
    final_memory = process.memory_info().rss
    total_increase = final_memory - initial_memory
    
    # 总增长应 < 100MB
    assert total_increase < 100 * 1024 * 1024
```

### 数据结构

#### MockPoseModel 状态结构
```python
{
    "model_complexity": str,        # "lightweight" | "standard" | "high_accuracy"
    "is_loaded": bool,              # 模型加载状态
    "inference_count": int,         # 总推理次数
    "total_inference_time": float,  # 总推理时间（秒）
    "batch_size": int,              # 批次大小
    "base_inference_time": float    # 基础推理时间（秒）
}
```

#### 基础推理时间配置
```python
base_inference_time = {
    "lightweight": 0.02,    # 20ms - 适合实时应用
    "standard": 0.05,       # 50ms - 平衡性能与精度
    "high_accuracy": 0.15   # 150ms - 高精度但较慢
}
```

#### 模型加载时间配置
```python
load_time = {
    "lightweight": 0.5,     # 0.5 秒
    "standard": 2.0,        # 2 秒
    "high_accuracy": 5.0    # 5 秒
}
```

#### 预测结果结构
```python
{
    "predictions": [
        {
            "person_id": str,           # "person_0", "person_1", ...
            "confidence": float,        # 0.5 - 0.95
            "keypoints": List[List[float]],  # 17 x 3 (x, y, confidence)
            "bounding_box": {
                "x": float,             # 0 - 640
                "y": float,             # 0 - 480
                "width": float,         # 50 - 200
                "height": float         # 100 - 300
            }
        }
    ],
    "inference_time_ms": float,
    "model_complexity": str,
    "batch_size": int
}
```

#### 性能统计结构
```python
{
    "total_inferences": int,           # 总推理次数
    "total_time_seconds": float,       # 总时间
    "average_inference_time_ms": float, # 平均推理时间
    "throughput_fps": float,           # 吞吐量（帧/秒）
    "model_complexity": str            # 模型复杂度
}
```

### 关键算法

#### 1. 吞吐量计算
```python
throughput_fps = 1.0 / avg_inference_time if avg_inference_time > 0 else 0
```

#### 2. 推理时间随机化（模拟真实场景）
```python
inference_time = self.base_inference_time * batch_size
inference_time *= np.random.uniform(0.8, 1.2)  # ±20% 方差
```

#### 3. 预测结果生成
```python
def _generate_predictions(self, batch_size: int) -> List[Dict]:
    predictions = []
    for i in range(batch_size):
        predictions.append({
            "person_id": f"person_{i}",
            "confidence": np.random.uniform(0.5, 0.95),
            "keypoints": np.random.rand(17, 3).tolist(),  # COCO 格式 17 关键点
            "bounding_box": {
                "x": np.random.uniform(0, 640),
                "y": np.random.uniform(0, 480),
                "width": np.random.uniform(50, 200),
                "height": np.random.uniform(100, 300)
            }
        })
    return predictions
```

#### 4. 一致性检查算法
```python
# 标准差应小于均值的 50%
std_time < avg_time * 0.5
```

## 关键代码路径与文件引用

### 测试文件内部结构
```
v1/tests/performance/test_inference_speed.py
├── MockPoseModel (lines 18-104)
│   ├── __init__ (lines 21-33)
│   ├── load_model (lines 35-45)
│   ├── predict (lines 47-89)
│   └── get_performance_stats (lines 91-104)
├── TestInferenceSpeed (lines 107-247)
│   ├── lightweight_model/standard_model/high_accuracy_model fixtures (lines 111-123)
│   ├── sample_features fixture (lines 125-128)
│   ├── test_single_inference_speed_should_fail_initially (lines 130-145)
│   ├── test_model_complexity_comparison_should_fail_initially (lines 147-179)
│   ├── test_batch_inference_performance_should_fail_initially (lines 181-215)
│   └── test_sustained_inference_performance_should_fail_initially (lines 217-247)
├── TestInferenceOptimization (lines 250-332)
│   ├── test_model_warmup_effect_should_fail_initially (lines 253-276)
│   ├── test_concurrent_inference_performance_should_fail_initially (lines 278-305)
│   └── test_memory_usage_during_inference_should_fail_initially (lines 307-332)
├── TestInferenceAccuracy (lines 335-405)
│   ├── test_prediction_consistency_should_fail_initially (lines 338-361)
│   ├── test_confidence_score_distribution_should_fail_initially (lines 363-383)
│   └── test_keypoint_detection_quality_should_fail_initially (lines 385-405)
├── TestInferenceScaling (lines 408-472)
│   ├── test_input_size_scaling_should_fail_initially (lines 411-445)
│   └── test_throughput_under_load_should_fail_initially (lines 447-472)
└── TestInferenceBenchmarks (lines 475-507)
    ├── test_benchmark_lightweight_model_should_fail_initially (lines 479-492)
    └── test_benchmark_batch_processing_should_fail_initially (lines 494-507)
```

### 依赖的外部文件

#### 1. 被测试的目标代码
| 文件路径 | 关联性 | 说明 |
|---------|-------|------|
| `v1/src/models/densepose_head.py` | 高 | DensePose 模型头部实现，包含推理逻辑 |
| `v1/src/models/modality_translation.py` | 高 | 模态转换网络（CSI 到视觉特征） |
| `v1/src/services/pose_service.py` | 高 | 姿态检测服务，协调模型推理 |
| `v1/src/core/csi_processor.py` | 中 | CSI 数据处理器 |

#### 2. 配置和依赖
| 文件路径 | 关联性 | 说明 |
|---------|-------|------|
| `v1/src/config/settings.py` | 中 | 应用配置，包含模型路径和批处理大小 |
| `v1/src/testing/mock_pose_generator.py` | 中 | Mock 姿态数据生成器（生产代码中使用） |

### 关键调用链

#### Mock 推理调用链
```
test_inference_speed.py::MockPoseModel.predict()
    ├── load_model()           # 确保模型已加载
    ├── np.random.uniform()    # 生成随机延迟
    ├── asyncio.sleep()        # 模拟推理时间
    └── _generate_predictions() # 生成 Mock 结果
```

#### 真实推理调用链（对应生产代码）
```
v1/src/services/pose_service.py::process_csi_data()
    └── v1/src/services/pose_service.py::_estimate_poses()
        ├── v1/src/models/modality_translation.py::forward()  # CSI 到视觉特征
        └── v1/src/models/densepose_head.py::forward()        # 姿态估计
            ├── shared_conv()           # 共享特征提取
            ├── segmentation_head()     # 部位分割
            └── uv_regression_head()    # UV 坐标回归
```

### 关键点定义（COCO 格式）
测试代码中使用的 17 个关键点对应 COCO 人体姿态数据集格式：

| 索引 | 关键点名称 | 说明 |
|-----|-----------|------|
| 0 | nose | 鼻子 |
| 1 | left_eye | 左眼 |
| 2 | right_eye | 右眼 |
| 3 | left_ear | 左耳 |
| 4 | right_ear | 右耳 |
| 5 | left_shoulder | 左肩 |
| 6 | right_shoulder | 右肩 |
| 7 | left_elbow | 左肘 |
| 8 | right_elbow | 右肘 |
| 9 | left_wrist | 左手腕 |
| 10 | right_wrist | 右手腕 |
| 11 | left_hip | 左髋 |
| 12 | right_hip | 右髋 |
| 13 | left_knee | 左膝 |
| 14 | right_knee | 右膝 |
| 15 | left_ankle | 左脚踝 |
| 16 | right_ankle | 右脚踝 |

## 依赖与外部交互

### Python 依赖包
| 包名 | 用途 | 版本要求 |
|-----|------|---------|
| pytest | 测试框架 | >=7.0 |
| pytest-asyncio | 异步测试支持 | >=0.21.0 |
| numpy | 数值计算、随机数生成 | >=1.24.0 |
| psutil | 系统资源监控（内存测试） | >=5.9.0 |
| torch | 预留用于真实模型测试 | >=2.0.0 |

### 外部服务依赖
该测试模块为纯 Mock 测试，**不依赖**外部服务：
- ❌ 不依赖真实 PyTorch 模型
- ❌ 不依赖 GPU/CUDA
- ❌ 不依赖 CSI 硬件
- ❌ 不依赖数据库

### 测试固件（Fixtures）
```python
@pytest.fixture
def lightweight_model():
    """Create lightweight model."""
    return MockPoseModel("lightweight")

@pytest.fixture
def standard_model():
    """Create standard model."""
    return MockPoseModel("standard")

@pytest.fixture
def high_accuracy_model():
    """Create high accuracy model."""
    return MockPoseModel("high_accuracy")

@pytest.fixture
def sample_features():
    """Create sample feature data."""
    return np.random.rand(64, 32)  # 64x32 特征矩阵
```

## 风险、边界与改进建议

### 当前风险

#### 1. Mock 与真实模型性能差异风险
**风险描述**：MockPoseModel 使用固定的延迟模拟，无法反映真实模型的复杂计算特性（如 GPU 利用率、内存带宽瓶颈等）。

**影响**：测试通过不代表真实模型能达到相同性能指标。

**缓解措施**：
- 定期使用真实模型进行集成性能测试
- 根据真实模型性能数据校准 Mock 参数
- 添加 GPU 利用率监控（当使用真实模型时）

#### 2. 批处理效率假设风险
**风险描述**：测试假设批处理效率随批次大小线性提升，但真实模型可能存在内存限制或 GPU 并行度限制。

**影响**：大批量测试可能高估实际性能。

**建议**：
- 添加最大批次大小限制测试
- 模拟 GPU 内存不足场景
- 测试不同硬件配置下的批处理效率

#### 3. 内存测试环境依赖风险
**风险描述**：内存使用测试依赖 psutil 获取进程内存，但测试进程可能受其他测试或系统进程影响。

**影响**：内存测试结果可能不稳定。

**建议**：
- 多次运行取平均值
- 在隔离环境中运行内存测试
- 使用更精确的内存分析工具（如 tracemalloc）

### 边界条件

#### 1. 批次大小边界
- **测试范围**：1, 4, 8, 16
- **实际边界**：受 GPU 内存限制（通常 8-32 为实际生产批次大小）
- **建议**：添加 32、64 批次测试，验证内存边界

#### 2. 输入尺寸边界
- **测试范围**：32×16 到 256×128
- **实际边界**：CSI 数据通常为固定维度（如 56 子载波 × 3 天线）
- **建议**：使用实际 CSI 数据维度进行测试

#### 3. 并发推理边界
- **测试并发数**：3 个模型实例
- **实际边界**：受 GPU 并行度和内存限制
- **建议**：根据实际 GPU 配置调整并发测试

### 改进建议

#### 1. 增加真实模型测试模式
```python
@pytest.fixture
def model(request):
    """Create model - mock or real based on config."""
    if os.getenv("USE_REAL_MODEL"):
        return RealPoseModel(os.getenv("MODEL_PATH"))
    return MockPoseModel("standard")
```

#### 2. 增加 GPU 性能监控
```python
async def test_gpu_utilization():
    """Test GPU utilization during inference."""
    if torch.cuda.is_available():
        initial_memory = torch.cuda.memory_allocated()
        # 运行推理
        final_memory = torch.cuda.memory_allocated()
        assert final_memory - initial_memory < GPU_MEMORY_LIMIT
```

#### 3. 增加模型量化测试
```python
@pytest.mark.parametrize("quantization", ["fp32", "fp16", "int8"])
async def test_quantized_inference(quantization):
    """Test inference with different quantization levels."""
    model = load_model(quantization=quantization)
    # 验证精度和性能权衡
```

#### 4. 增加 ONNX/TensorRT 推理测试
```python
async def test_onnx_inference():
    """Test ONNX runtime inference performance."""
    onnx_model = convert_to_onnx(pytorch_model)
    # 比较 PyTorch 和 ONNX 推理速度
```

#### 5. 增加端到端延迟测试
```python
async def test_end_to_end_latency():
    """Test full pipeline: CSI data -> Pose estimation."""
    # 包含数据预处理、模型推理、后处理的全链路延迟
```

#### 6. 优化 Mock 实现
- 使用更真实的延迟分布（如对数正态分布模拟长尾延迟）
- 模拟偶发的推理失败和超时
- 模拟模型加载时的内存峰值

### 测试执行建议

```bash
# 运行所有推理性能测试
cd v1 && python -m pytest tests/performance/test_inference_speed.py -v

# 运行特定测试类
python -m pytest tests/performance/test_inference_speed.py::TestInferenceOptimization -v

# 运行基准测试
python -m pytest tests/performance/test_inference_speed.py::TestInferenceBenchmarks -v --benchmark-only

# 使用真实模型进行测试
USE_REAL_MODEL=1 MODEL_PATH=./models/pose_model.pth python -m pytest tests/performance/test_inference_speed.py

# 生成性能报告
python -m pytest tests/performance/test_inference_speed.py --benchmark-json=inference_perf.json
```

### 与 CI/CD 集成建议

```yaml
# .github/workflows/inference-performance.yml
name: Inference Performance Tests
on:
  schedule:
    - cron: '0 3 * * *'  # 每天凌晨 3 点运行
  pull_request:
    paths:
      - 'v1/src/models/**'
      - 'v1/src/services/pose_service.py'

jobs:
  inference-performance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: |
          cd v1
          pip install -r requirements.txt
          pip install pytest-benchmark
      - name: Run Inference Performance Tests
        run: |
          cd v1
          pytest tests/performance/test_inference_speed.py --benchmark-json=inference_perf.json
      - name: Compare with baseline
        run: |
          python scripts/compare_performance.py --current inference_perf.json --baseline baseline.json
      - name: Upload Results
        uses: actions/upload-artifact@v3
        with:
          name: inference-performance-results
          path: v1/inference_perf.json
```

### 性能目标参考

根据测试代码中的阈值，建议的生产环境性能目标：

| 指标 | 轻量模型 | 标准模型 | 高精度模型 |
|-----|---------|---------|-----------|
| 单推理延迟 | < 50ms | < 100ms | < 200ms |
| 吞吐量 | > 20 FPS | > 10 FPS | > 5 FPS |
| 批处理效率 | 线性提升 | 线性提升 | 线性提升 |
| 内存增长 | < 50MB | < 100MB | < 200MB |
| 模型加载时间 | < 1s | < 3s | < 6s |

### 与生产代码的对应关系

| 测试代码 | 生产代码 | 说明 |
|---------|---------|------|
| `MockPoseModel.load_model()` | `PoseService._initialize_models()` | 模型初始化 |
| `MockPoseModel.predict()` | `PoseService._estimate_poses()` | 推理执行 |
| `batch_size` 参数 | `settings.pose_processing_batch_size` | 批处理配置 |
| `model_complexity` | `DensePoseHead` 配置 | 模型复杂度 |
| `keypoints` 格式 | `PoseService._extract_keypoints_from_output()` | 关键点提取 |
