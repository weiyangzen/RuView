# 研究文档: test_inference_speed.py

## 场景与职责

`test_inference_speed.py` 是 WiFi-DensePose 项目的 ML 模型推理性能测试模块，专注于测试姿态估计模型（Pose Estimation Model）的推理速度、吞吐量和优化效果。该测试文件与 `test_api_throughput.py` 共同构成完整的性能测试体系，但专注于模型层面的性能而非 API 层面。

**核心职责**:

1. **模型推理速度基准测试** - 测量不同复杂度模型的单次推理时间
2. **批处理性能评估** - 验证批处理（batch processing）的效率提升
3. **持续推理稳定性** - 测试长时间运行的性能一致性
4. **优化技术验证** - 验证模型预热（warmup）、并发推理等优化手段的效果
5. **资源使用监控** - 监控推理过程中的内存占用

**与 API 测试的区别**:
- `test_api_throughput.py`: 测试 HTTP API 层的性能（网络、并发、限流）
- `test_inference_speed.py`: 测试 ML 模型层的性能（推理延迟、批处理、内存）

## 功能点目的

### 1. MockPoseModel - 模拟姿态估计模型

**目的**: 提供一个可控的模拟 ML 模型，用于在没有真实模型权重的情况下进行推理性能测试。

**核心功能**:
- 模拟三种模型复杂度：轻量级（20ms）、标准（50ms）、高精度（150ms）
- 模拟模型加载时间（0.5s - 5s，取决于复杂度）
- 支持批处理推理（batch inference）
- 生成模拟预测结果（17 个关键点、边界框、置信度）
- 收集推理统计信息（总推理次数、平均时间、吞吐量 FPS）

**模型复杂度配置**:
```python
base_inference_time = {
    "lightweight": 0.02,     # 20ms - 适合边缘设备
    "standard": 0.05,        # 50ms - 平衡精度和速度
    "high_accuracy": 0.15    # 150ms - 高精度场景
}
```

### 2. TestInferenceSpeed - 基础推理速度测试

**目的**: 测试不同配置下的模型推理性能。

**测试场景**:
- 单次推理速度 (`test_single_inference_speed_should_fail_initially`) - 验证 < 100ms
- 模型复杂度对比 (`test_model_complexity_comparison_should_fail_initially`) - 验证 lightweight < standard < high_accuracy
- 批处理性能 (`test_batch_inference_performance_should_fail_initially`) - 测试 batch sizes [1, 4, 8, 16]
- 持续推理性能 (`test_sustained_inference_performance_should_fail_initially`) - 50 次连续推理的一致性

### 3. TestInferenceOptimization - 推理优化测试

**目的**: 验证各种推理优化技术的效果。

**测试场景**:
- 模型预热效果 (`test_model_warmup_effect_should_fail_initially`) - 冷启动 vs 预热后性能对比
- 并发推理性能 (`test_concurrent_inference_performance_should_fail_initially`) - 3 个模型实例并行推理
- 内存使用监控 (`test_memory_usage_during_inference_should_fail_initially`) - 20 次推理的内存增长 < 50MB

### 4. TestInferenceAccuracy - 推理准确性测试

**目的**: 确保推理结果的质量和一致性。

**测试场景**:
- 预测一致性 (`test_prediction_consistency_should_fail_initially`) - 相同输入多次推理结果结构一致
- 置信度分布 (`test_confidence_score_distribution_should_fail_initially`) - 置信度在合理范围 [0.3, 0.95]
- 关键点检测质量 (`test_keypoint_detection_quality_should_fail_initially`) - 17 个关键点格式正确

### 5. TestInferenceScaling - 扩展性测试

**目的**: 测试模型在不同输入规模下的表现。

**测试场景**:
- 输入尺寸扩展 (`test_input_size_scaling_should_fail_initially`) - 测试输入尺寸 [(32,16), (64,32), (128,64), (256,128)]
- 负载下的吞吐量 (`test_throughput_under_load_should_fail_initially`) - 5 秒持续负载，验证 > 5 FPS

### 6. TestInferenceBenchmarks - 基准测试

**目的**: 提供标准化的性能基准。

**测试场景**:
- 轻量级模型基准 (`test_benchmark_lightweight_model_should_fail_initially`) - 目标 < 50ms
- 批处理基准 (`test_benchmark_batch_processing_should_fail_initially`) - 8 样本批处理 < 200ms

## 具体技术实现

### 关键数据结构

```python
# MockPoseModel 核心状态
class MockPoseModel:
    model_complexity: str           # "lightweight" | "standard" | "high_accuracy"
    is_loaded: bool                 # 模型是否已加载
    inference_count: int            # 总推理次数
    total_inference_time: float     # 累计推理时间（秒）
    batch_size: int                 # 当前批大小
    base_inference_time: float      # 基础推理时间（由复杂度决定）

# 推理结果格式
{
    "predictions": [
        {
            "person_id": str,
            "confidence": float,      # 0.5 - 0.95
            "keypoints": [[x, y, conf], ...],  # 17 个关键点
            "bounding_box": {
                "x": float, "y": float,
                "width": float, "height": float
            }
        }
    ],
    "inference_time_ms": float,
    "model_complexity": str,
    "batch_size": int
}

# 性能统计返回格式
{
    "total_inferences": int,
    "total_time_seconds": float,
    "average_inference_time_ms": float,
    "throughput_fps": float,
    "model_complexity": str
}
```

### 关键流程

#### 1. 模型加载流程

```python
async def load_model(self):
    # 根据复杂度模拟加载时间
    load_time = {
        "lightweight": 0.5,      # 500ms
        "standard": 2.0,         # 2s
        "high_accuracy": 5.0     # 5s
    }.get(self.model_complexity, 2.0)
    
    await asyncio.sleep(load_time)
    self.is_loaded = True
```

#### 2. 推理流程（含批处理）

```python
async def predict(self, features: np.ndarray) -> Dict[str, Any]:
    if not self.is_loaded:
        raise RuntimeError("Model not loaded")
    
    start_time = time.time()
    
    # 计算批大小
    batch_size = features.shape[0] if len(features.shape) > 2 else 1
    
    # 基础推理时间 × 批大小 × 随机方差 (0.8-1.2)
    inference_time = self.base_inference_time * batch_size
    inference_time *= np.random.uniform(0.8, 1.2)
    
    await asyncio.sleep(inference_time)
    
    # 生成模拟预测结果
    predictions = []
    for i in range(batch_size):
        predictions.append({
            "person_id": f"person_{i}",
            "confidence": np.random.uniform(0.5, 0.95),
            "keypoints": np.random.rand(17, 3).tolist(),
            "bounding_box": {...}
        })
    
    # 更新统计
    self.inference_count += batch_size
    self.total_inference_time += (time.time() - start_time)
    
    return {
        "predictions": predictions,
        "inference_time_ms": actual_inference_time * 1000,
        "model_complexity": self.model_complexity,
        "batch_size": batch_size
    }
```

#### 3. 批处理效率验证

```python
# 测试逻辑：验证批处理的每样本时间随批大小增加而减少
batch_sizes = [1, 4, 8, 16]
results = {}

for batch_size in batch_sizes:
    batch_features = np.random.rand(batch_size, 64, 32)
    
    start_time = time.time()
    result = await model.predict(batch_features)
    total_time = (time.time() - start_time) * 1000
    
    per_sample_time = total_time / batch_size
    results[batch_size] = {
        "total_time_ms": total_time,
        "per_sample_time_ms": per_sample_time,
        "throughput_fps": 1000 / per_sample_time
    }

# 断言：批处理应该更高效
assert results[1]["per_sample_time_ms"] > results[4]["per_sample_time_ms"]
assert results[4]["per_sample_time_ms"] > results[8]["per_sample_time_ms"]
```

#### 4. 内存监控流程

```python
import psutil
import os

process = psutil.Process(os.getpid())
initial_memory = process.memory_info().rss

# 执行推理...
for i in range(20):
    await model.predict(sample_features)
    
    if i % 5 == 0:
        current_memory = process.memory_info().rss
        memory_increase = current_memory - initial_memory
        assert memory_increase < 50 * 1024 * 1024  # < 50MB
```

### 依赖库

| 库 | 用途 |
|---|---|
| `pytest` | 测试框架 |
| `pytest-asyncio` | 异步测试支持 |
| `numpy` | 数值计算、随机分布、特征数据生成 |
| `psutil` | 系统资源监控（内存使用） |
| `torch` | 实际生产代码使用（测试中模拟） |

## 关键代码路径与文件引用

### 被测模型文件

| 文件 | 路径 | 说明 |
|-----|------|------|
| DensePose Head | `v1/src/models/densepose_head.py` | 实际 DensePose 模型实现 |
| Pose Service | `v1/src/services/pose_service.py` | 姿态估计服务，使用模型进行推理 |
| Modality Translation | `v1/src/models/modality_translation.py` | 模态转换网络（CSI → 视觉特征） |

### DensePoseHead 模型结构（实际实现）

```python
# v1/src/models/densepose_head.py
class DensePoseHead(nn.Module):
    def __init__(self, config: Dict[str, Any]):
        self.input_channels = config['input_channels']
        self.num_body_parts = config['num_body_parts']
        self.num_uv_coordinates = config['num_uv_coordinates']
        
        # 共享特征处理层
        self.shared_conv = self._build_shared_layers()
        
        # 分割头（身体部位分类）
        self.segmentation_head = self._build_segmentation_head()
        
        # UV 回归头（坐标预测）
        self.uv_regression_head = self._build_uv_regression_head()
```

### PoseService 推理流程（实际实现）

```python
# v1/src/services/pose_service.py
async def _estimate_poses(self, csi_data: np.ndarray, metadata: Dict) -> List[Dict]:
    # CSI 数据转换为张量
    csi_tensor = torch.from_numpy(csi_data).float()
    
    # 模态转换（CSI → 视觉特征）
    with torch.no_grad():
        visual_features = self.modality_translator(csi_tensor)
        
        # DensePose 推理
        pose_outputs = self.densepose_model(visual_features)
    
    # 解析输出
    poses = self._parse_pose_outputs(pose_outputs)
    
    # 置信度过滤
    filtered_poses = [
        pose for pose in poses 
        if pose.get("confidence", 0.0) >= self.settings.pose_confidence_threshold
    ]
    
    return filtered_poses
```

### 代码引用关系

```
test_inference_speed.py
    ├── MockPoseModel (本地实现)
    │   ├── load_model() - 模拟模型加载
    │   ├── predict() - 模拟推理
    │   └── get_performance_stats() - 统计计算
    ├── TestInferenceSpeed
    │   ├── test_single_inference_speed_should_fail_initially
    │   ├── test_model_complexity_comparison_should_fail_initially
    │   ├── test_batch_inference_performance_should_fail_initially
    │   └── test_sustained_inference_performance_should_fail_initially
    ├── TestInferenceOptimization
    │   ├── test_model_warmup_effect_should_fail_initially
    │   ├── test_concurrent_inference_performance_should_fail_initially
    │   └── test_memory_usage_during_inference_should_fail_initially
    ├── TestInferenceAccuracy
    │   ├── test_prediction_consistency_should_fail_initially
    │   ├── test_confidence_score_distribution_should_fail_initially
    │   └── test_keypoint_detection_quality_should_fail_initially
    ├── TestInferenceScaling
    │   ├── test_input_size_scaling_should_fail_initially
    │   └── test_throughput_under_load_should_fail_initially
    └── TestInferenceBenchmarks
        ├── test_benchmark_lightweight_model_should_fail_initially
        └── test_benchmark_batch_processing_should_fail_initially
```

## 依赖与外部交互

### 内部依赖

1. **模型架构** (`v1/src/models/`)
   - `densepose_head.py`: DensePose 模型实现
   - `modality_translation.py`: CSI 到视觉特征的模态转换

2. **推理服务** (`v1/src/services/pose_service.py`)
   - 实际生产环境的推理流程
   - 包含模型初始化、预处理、后处理

3. **配置系统** (`v1/src/config/settings.py`)
   - `pose_confidence_threshold`: 默认 0.5
   - `pose_max_persons`: 默认 10
   - `pose_processing_batch_size`: 默认 32

### 外部依赖

1. **PyTorch** - 深度学习框架
   - 实际模型使用 `torch.nn.Module`
   - 推理使用 `torch.no_grad()` 上下文

2. **NumPy** - 数值计算
   - 特征数据生成：`np.random.rand(64, 32)`
   - 批处理数据：`np.random.rand(batch_size, 64, 32)`

3. **psutil** - 系统监控
   - 内存使用监控：`process.memory_info().rss`

4. **pytest-benchmark** (标记但未使用)
   - `TestInferenceBenchmarks` 类使用 `@pytest.mark.benchmark` 标记
   - 实际测试代码未使用 `benchmark` fixture 的功能

### 数据流

```
测试用例 → MockPoseModel.predict(features) →
    ├── 批大小计算 → features.shape 分析
    ├── 推理时间模拟 → asyncio.sleep(base_time × batch_size × variance)
    └── 预测结果生成 → {
            predictions: [...],
            inference_time_ms: ...,
            model_complexity: ...,
            batch_size: ...
        }

性能统计 ← get_performance_stats() ←
    ├── inference_count 计数
    ├── total_inference_time 累计
    └── throughput_fps 计算 (1.0 / avg_time)
```

## 风险、边界与改进建议

### 当前风险

1. **Mock 模型与实际模型差异**
   - `MockPoseModel` 使用固定的 `base_inference_time` 和随机方差
   - 真实模型的推理时间受硬件（GPU/CPU）、批大小、输入尺寸等多因素影响
   - **风险**: 测试通过不代表真实模型性能达标

2. **批处理效率假设**
   - 测试假设批处理的每样本时间随批大小增加而单调递减
   - 实际中，过大批大小可能导致内存瓶颈，效率反而下降
   - **风险**: 未测试批大小的上限边界

3. **内存测试粒度不足**
   - 仅监控进程级内存使用，无法定位具体模块
   - PyTorch 的显存管理（CUDA cache）未被监控
   - **风险**: GPU 内存泄漏无法被检测

4. **并发测试局限性**
   - 使用多个 `MockPoseModel` 实例模拟并发
   - 真实场景的并发是多个请求共享模型实例
   - **风险**: 未测试模型线程安全性

5. **测试标记不一致**
   - `TestInferenceBenchmarks` 使用 `@pytest.mark.benchmark` 但未使用 benchmark fixture
   - 其他测试类未使用该标记
   - **风险**: 无法通过 `-m benchmark` 单独运行基准测试

### 边界条件

1. **批大小边界**
   - 测试范围: [1, 4, 8, 16]
   - 边界: 未测试 32、64 等更大批大小
   - 未测试批大小不是 2 的幂的情况

2. **输入尺寸边界**
   - 测试范围: [(32,16), (64,32), (128,64), (256,128)]
   - 边界: 未测试非对称尺寸、极小尺寸 (<16) 或极大尺寸 (>512)

3. **推理时间方差**
   - 使用 `np.random.uniform(0.8, 1.2)` 模拟 20% 方差
   - 边界: 真实场景的方差可能更大（受系统负载影响）

4. **并发数边界**
   - 并发测试使用 3 个模型实例
   - 边界: 未测试更高并发（10+ 实例）

### 改进建议

1. **引入真实模型推理测试**
   ```python
   @pytest.fixture(params=["mock", "real"])
   def pose_model(request):
       if request.param == "mock":
           return MockPoseModel("standard")
       else:
           from src.models.densepose_head import DensePoseHead
           model = DensePoseHead(config={...})
           model.eval()
           return model
   ```

2. **添加 GPU 内存监控**
   ```python
   import torch
   
   def test_gpu_memory_usage():
       if torch.cuda.is_available():
           torch.cuda.reset_peak_memory_stats()
           # ... 执行推理 ...
           peak_memory = torch.cuda.max_memory_allocated()
           assert peak_memory < 2 * 1024**3  # < 2GB
   ```

3. **扩展批大小测试范围**
   ```python
   @pytest.mark.parametrize("batch_size", [1, 2, 4, 8, 16, 32, 64])
   async def test_batch_scaling(batch_size):
       # 测试更大范围的批大小
       # 验证效率曲线是否存在最优值
   ```

4. **添加模型线程安全测试**
   ```python
   async def test_thread_safe_inference():
       """验证模型可被多个线程安全共享"""
       model = MockPoseModel("standard")
       await model.load_model()
       
       # 多个任务共享同一模型实例
       tasks = [
           model.predict(features) 
           for _ in range(10)
       ]
       results = await asyncio.gather(*tasks)
       assert all(r["status"] == "success" for r in results)
   ```

5. **集成 pytest-benchmark**
   ```python
   @pytest.mark.benchmark
   async def test_benchmark_lightweight_model(benchmark):
       model = MockPoseModel("lightweight")
       await model.load_model()
       features = np.random.rand(64, 32)
       
       # 使用 benchmark fixture
       result = benchmark(await model.predict, features)
       assert result["inference_time_ms"] < 50
   ```

6. **添加性能回归检测**
   ```python
   def test_inference_performance_regression():
       """与历史基线对比"""
       baseline = load_baseline("inference_speed")
       current = run_inference_benchmark()
       
       # 允许 10% 的性能退化
       assert current["avg_inference_time_ms"] <= baseline["avg_inference_time_ms"] * 1.1
       assert current["throughput_fps"] >= baseline["throughput_fps"] * 0.9
   ```

7. **添加端到端推理测试**
   ```python
   async def test_end_to_end_inference_pipeline():
       """测试从 CSI 数据到姿态估计的完整流程"""
       from src.services.pose_service import PoseService
       
       service = PoseService(settings, domain_config)
       await service.initialize()
       
       # 模拟真实 CSI 数据
       csi_data = generate_realistic_csi_data()
       result = await service.process_csi_data(csi_data, metadata={})
       
       assert result["processing_time_ms"] < 100
       assert len(result["poses"]) > 0
   ```

### 监控建议

1. **关键指标告警阈值**
   - 单次推理时间 > 100ms（标准模型）：告警
   - 批处理效率提升 < 20%（对比单样本）：告警
   - 内存增长 > 50MB/100 次推理：告警
   - 推理结果置信度 < 0.5：记录警告

2. **长期趋势分析**
   - 建议将推理性能指标（延迟、吞吐量、内存）记录到 Prometheus
   - 设置 Grafana 仪表板跟踪模型性能趋势
   - 在 CI 中保存性能基线，自动检测回归

3. **生产环境监控**
   - 实际推理时间分布（P50, P95, P99）
   - GPU 利用率（如果使用 CUDA）
   - 批处理队列长度和等待时间
   - 模型加载/卸载次数（应最小化）
