# 研究文档：test_inference_speed.py

## 1. 场景与职责

### 1.1 文件定位
- **路径**: `v1/tests/performance/test_inference_speed.py`
- **类型**: 性能测试模块（ML 模型推理性能）
- **测试框架**: pytest + pytest-asyncio
- **总代码行数**: 507 行

### 1.2 核心职责
本测试模块负责验证 WiFi-DensePose 系统中姿态估计模型的推理性能，包括：
- 单次推理速度测试
- 不同模型复杂度（轻量/标准/高精度）性能对比
- 批处理推理性能优化测试
- 持续推理性能稳定性测试
- 模型预热效果测试
- 并发推理性能测试
- 内存使用监控
- 推理准确性和一致性测试
- 输入规模扩展性测试
- 基准性能测试

### 1.3 测试目标系统
被测系统为 WiFi-DensePose 的姿态估计 ML 模型，包括：
- **轻量级模型** (lightweight): 20ms 基础推理时间，0.5s 加载时间
- **标准模型** (standard): 50ms 基础推理时间，2.0s 加载时间
- **高精度模型** (high_accuracy): 150ms 基础推理时间，5.0s 加载时间

模型基于 DensePose 架构，处理 CSI（Channel State Information）数据生成人体姿态估计。

## 2. 功能点目的

### 2.1 MockPoseModel 类（行 18-104）
**目的**: 提供一个模拟的姿态估计模型用于性能测试，无需加载真实深度学习模型。

**核心功能**:
| 功能 | 说明 |
|------|------|
| 模型复杂度配置 | 支持 lightweight/standard/high_accuracy 三档 |
| 异步模型加载 | `load_model()` 模拟模型加载延迟 |
| 推理模拟 | `predict()` 模拟推理计算延迟 |
| 批处理支持 | 支持批量输入推理 |
| 性能统计 | 收集推理次数、总时间、平均时间、吞吐量 |

**模型复杂度配置**（行 29-33）:
```python
self.base_inference_time = {
    "lightweight": 0.02,      # 20ms - 适合实时应用
    "standard": 0.05,         # 50ms - 平衡精度速度
    "high_accuracy": 0.15     # 150ms - 最高精度
}.get(model_complexity, 0.05)
```

**模型加载时间**（行 38-44）:
```python
load_time = {
    "lightweight": 0.5,       # 0.5秒
    "standard": 2.0,          # 2秒
    "high_accuracy": 5.0      # 5秒
}.get(self.model_complexity, 2.0)
```

**推理输出格式**（行 69-89）:
```python
{
    "predictions": [
        {
            "person_id": str,
            "confidence": float (0.5-0.95),
            "keypoints": [[x, y, conf], ...] * 17,  # 17个关键点
            "bounding_box": {"x", "y", "width", "height"}
        }
    ],
    "inference_time_ms": float,
    "model_complexity": str,
    "batch_size": int
}
```

### 2.2 TestInferenceSpeed 类（行 107-247）
**目的**: 测试不同模型配置下的推理速度。

**测试用例**:
1. **单次推理速度测试** (`test_single_inference_speed_should_fail_initially`)
   - 使用标准模型
   - 验证推理时间 < 100ms
   - 验证返回结果包含预测数据

2. **模型复杂度对比测试** (`test_model_complexity_comparison_should_fail_initially`)
   - 对比三种模型复杂度
   - 验证性能排序: lightweight < standard < high_accuracy
   - 所有模型推理 < 500ms

3. **批处理推理性能测试** (`test_batch_inference_performance_should_fail_initially`)
   - 测试批大小: 1, 4, 8, 16
   - 验证批处理效率: 每样本时间随批大小增加而减少
   - 计算吞吐量 FPS

4. **持续推理性能测试** (`test_sustained_inference_performance_should_fail_initially`)
   - 50 次连续推理
   - 验证平均时间 < 100ms
   - 验证标准差 < 20ms（一致性）
   - 验证最大时间 < 2倍平均时间（无异常延迟）
   - 验证吞吐量 > 10 FPS

### 2.3 TestInferenceOptimization 类（行 250-332）
**目的**: 测试推理优化技术的效果。

**测试用例**:
1. **模型预热效果测试** (`test_model_warmup_effect_should_fail_initially`)
   - 对比冷启动 vs 预热后推理时间
   - 验证预热后推理更快

2. **并发推理性能测试** (`test_concurrent_inference_performance_should_fail_initially`)
   - 3 个模型实例并发推理
   - 验证所有推理完成
   - 平均时间 < 200ms

3. **内存使用测试** (`test_memory_usage_during_inference_should_fail_initially`)
   - 20 次推理过程中监控内存
   - 每 5 次检查内存增长 < 50MB
   - 总增长 < 100MB

### 2.4 TestInferenceAccuracy 类（行 335-405）
**目的**: 测试推理准确性和质量指标。

**测试用例**:
1. **预测一致性测试** (`test_prediction_consistency_should_fail_initially`)
   - 相同输入推理 5 次
   - 验证结果结构一致
   - 推理时间标准差 < 50% 平均值

2. **置信度分布测试** (`test_confidence_score_distribution_should_fail_initially`)
   - 20 次推理收集置信度
   - 验证范围 [0, 1]
   - 平均置信度在 [0.3, 0.95]

3. **关键点检测质量测试** (`test_keypoint_detection_quality_should_fail_initially`)
   - 验证 17 个关键点（COCO 格式）
   - 每个关键点包含 x, y, confidence
   - 坐标为数值类型

### 2.5 TestInferenceScaling 类（行 408-472）
**目的**: 测试推理的扩展特性。

**测试用例**:
1. **输入规模扩展测试** (`test_input_size_scaling_should_fail_initially`)
   - 测试输入尺寸: (32,16), (64,32), (128,64), (256,128)
   - 验证更大输入通常需要更长时间
   - 允许 20% 方差

2. **负载下吞吐量测试** (`test_throughput_under_load_should_fail_initially`)
   - 5 秒持续推理
   - 验证吞吐量 > 5 FPS
   - 验证至少完成 20 次推理

### 2.6 TestInferenceBenchmarks 类（行 475-507）
**目的**: 基准性能测试。

**测试用例**:
1. **轻量级模型基准** (`test_benchmark_lightweight_model_should_fail_initially`)
   - 轻量级模型推理
   - 验证 < 50ms

2. **批处理基准** (`test_benchmark_batch_processing_should_fail_initially`)
   - 批大小 8
   - 验证批处理 < 200ms
   - 验证返回 8 个预测

## 3. 具体技术实现

### 3.1 关键数据结构

**姿态估计输出**（行 69-89）:
```python
{
    "predictions": [
        {
            "person_id": f"person_{i}",
            "confidence": np.random.uniform(0.5, 0.95),
            "keypoints": np.random.rand(17, 3).tolist(),  # 17关键点
            "bounding_box": {
                "x": np.random.uniform(0, 640),
                "y": np.random.uniform(0, 480),
                "width": np.random.uniform(50, 200),
                "height": np.random.uniform(100, 300)
            }
        }
    ],
    "inference_time_ms": actual_inference_time * 1000,
    "model_complexity": self.model_complexity,
    "batch_size": batch_size
}
```

**性能统计字典**（行 91-104）:
```python
{
    "total_inferences": int,           # 总推理次数
    "total_time_seconds": float,       # 总时间
    "average_inference_time_ms": float,# 平均推理时间
    "throughput_fps": float,           # 吞吐量（帧/秒）
    "model_complexity": str            # 模型复杂度
}
```

**17 个关键点名称**（行 335-340）:
```python
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]
```

### 3.2 关键流程

**推理流程**:
```
1. 检查模型是否加载
2. 记录开始时间
3. 计算批大小
4. 计算推理时间（基础时间 * 批大小 * 随机波动 0.8-1.2）
5. 模拟推理（asyncio.sleep）
6. 生成预测结果
7. 更新统计信息
8. 返回结果
```

**批处理推理时间计算**（行 55-61）:
```python
batch_size = features.shape[0] if len(features.shape) > 2 else 1
inference_time = self.base_inference_time * batch_size
inference_time *= np.random.uniform(0.8, 1.2)  # 添加方差
await asyncio.sleep(inference_time)
```

**吞吐量计算**（行 102）:
```python
"throughput_fps": 1.0 / avg_inference_time if avg_inference_time > 0 else 0
```

### 3.3 依赖库

| 库 | 用途 |
|----|------|
| pytest | 测试框架 |
| pytest-asyncio | 异步测试支持 |
| numpy | 数值计算、随机数生成、统计计算 |
| psutil | 内存监控 |
| asyncio | 异步编程 |
| unittest.mock | 模拟对象 |

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

**被测系统文件**:
| 文件路径 | 关联说明 |
|----------|----------|
| `v1/src/models/densepose_head.py` | DensePose 模型头实现（行 14-279） |
| `v1/src/services/pose_service.py` | 姿态估计服务（行 27-856） |
| `v1/src/models/modality_translation.py` | 模态转换网络 |
| `v1/src/core/csi_processor.py` | CSI 数据处理 |
| `v1/src/testing/mock_pose_generator.py` | 模拟姿态生成器 |

**DensePoseHead 关键方法**:
```python
# v1/src/models/densepose_head.py
class DensePoseHead(nn.Module):
    def forward(self, x: torch.Tensor) -> Dict[str, torch.Tensor]:
        # 输入: (batch_size, channels, height, width)
        # 输出: {"segmentation": ..., "uv_coordinates": ...}
    
    def post_process_predictions(self, predictions: Dict) -> Dict:
        # 后处理预测结果
```

**PoseService 关键方法**:
```python
# v1/src/services/pose_service.py
class PoseService:
    async def predict(self, features: np.ndarray) -> Dict[str, Any]:
        # 执行推理
    
    async def _estimate_poses(self, csi_data: np.ndarray, ...) -> List[Dict]:
        # 估计姿态
    
    def _parse_pose_outputs(self, outputs: torch.Tensor) -> List[Dict]:
        # 解析模型输出
```

### 4.2 测试执行路径

```
test_inference_speed.py
├── MockPoseModel (模拟模型)
│   ├── load_model() → 异步加载
│   ├── predict() → 推理入口
│   └── get_performance_stats() → 获取统计
│
├── TestInferenceSpeed
│   ├── test_single_inference_speed_should_fail_initially
│   ├── test_model_complexity_comparison_should_fail_initially
│   ├── test_batch_inference_performance_should_fail_initially
│   └── test_sustained_inference_performance_should_fail_initially
│
├── TestInferenceOptimization
│   ├── test_model_warmup_effect_should_fail_initially
│   ├── test_concurrent_inference_performance_should_fail_initially
│   └── test_memory_usage_during_inference_should_fail_initially
│
├── TestInferenceAccuracy
│   ├── test_prediction_consistency_should_fail_initially
│   ├── test_confidence_score_distribution_should_fail_initially
│   └── test_keypoint_detection_quality_should_fail_initially
│
├── TestInferenceScaling
│   ├── test_input_size_scaling_should_fail_initially
│   └── test_throughput_under_load_should_fail_initially
│
└── TestInferenceBenchmarks
    ├── test_benchmark_lightweight_model_should_fail_initially
    └── test_benchmark_batch_processing_should_fail_initially
```

## 5. 依赖与外部交互

### 5.1 直接依赖

```python
import pytest          # 测试框架
import asyncio         # 异步编程
import numpy as np     # 数值计算
import time            # 时间测量
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional
from unittest.mock import AsyncMock, MagicMock, patch
import psutil          # 内存监控
import os              # 进程信息
```

### 5.2 运行时依赖

**测试执行要求**:
- Python 3.8+
- pytest 及 pytest-asyncio 插件
- numpy 用于数值计算
- psutil 用于内存监控

**被测系统要求**:
- PyTorch（真实模型推理）
- DensePose 模型权重
- CSI 数据处理器

### 5.3 与真实模型的关联

**MockPoseModel 与 DensePoseHead 的映射关系**:

| MockPoseModel | DensePoseHead |
|---------------|---------------|
| `load_model()` | `__init__()` + 权重加载 |
| `predict()` | `forward()` + `post_process_predictions()` |
| `base_inference_time` | 实际模型 FLOPs / 硬件算力 |
| `keypoints` (17个) | COCO 人体关键点格式 |

**关键点索引映射**（COCO 格式）:
```
0: nose
1-2: left/right eye
3-4: left/right ear
5-6: left/right shoulder
7-8: left/right elbow
9-10: left/right wrist
11-12: left/right hip
13-14: left/right knee
15-16: left/right ankle
```

## 6. 风险、边界与改进建议

### 6.1 当前风险

1. **测试名称误导性**
   - 所有测试名称包含 `should_fail_initially`，这是 TDD 模式的遗留
   - 实际测试逻辑是验证性能指标
   - **风险**: 新开发者可能误解测试意图

2. **模拟与真实模型差异**
   - `MockPoseModel` 使用固定延迟 + 随机波动
   - 真实模型性能受 GPU/CPU、批大小、输入尺寸等复杂因素影响
   - **风险**: 测试通过不代表真实模型满足性能要求

3. **批处理测试局限性**
   - 模拟的批处理时间是线性增长的（`base_time * batch_size`）
   - 真实 GPU 批处理通常有亚线性扩展性
   - **风险**: 测试结果与 GPU 推理差异较大

4. **内存测试不确定性**
   - Python 垃圾回收非确定性
   - PyTorch 显存管理复杂
   - **风险**: 内存测试可能不稳定

5. **并发测试局限性**
   - 使用 `asyncio.gather` 模拟并发
   - Python GIL 限制真实并行
   - 真实模型并发需要多进程/GPU 并行

### 6.2 边界条件

1. **批大小边界**
   - 测试最大批大小为 16
   - 未测试更大批大小（32, 64, 128）
   - 未测试批大小对显存的影响

2. **输入尺寸边界**
   - 测试最大输入 (256, 128)
   - 未测试极端大输入
   - 未测试非 2 的幂次尺寸

3. **时间测量精度**
   - 使用 `time.time()`，精度约 1ms
   - 对于 < 20ms 的轻量级模型可能不准确

### 6.3 改进建议

1. **测试名称规范化**
   ```python
   # 建议修改
   test_single_inference_speed_should_fail_initially
   # → test_single_inference_latency_under_100ms
   ```

2. **引入真实模型测试**
   ```python
   # 建议添加真实模型性能测试
   @pytest.mark.slow
   @pytest.mark.gpu
   async def test_real_model_inference_speed(self):
       """Test with actual DensePose model."""
       model = DensePoseHead(config)
       model.load_state_dict(torch.load('weights.pth'))
       # 使用真实 CSI 数据测试
   ```

3. **增加 GPU 性能测试**
   ```python
   # 建议添加 GPU 批处理扩展性测试
   def test_gpu_batch_scaling(self):
       """Test GPU batch processing efficiency."""
       batch_sizes = [1, 2, 4, 8, 16, 32, 64]
       for bs in batch_sizes:
           throughput = measure_gpu_throughput(bs)
           # 验证 GPU 利用率随批大小增加
   ```

4. **改进内存监控**
   ```python
   # 建议添加显存监控
   import torch
   
   def test_gpu_memory_usage(self):
       """Monitor GPU memory during inference."""
       torch.cuda.reset_peak_memory_stats()
       for _ in range(100):
           await model.predict(features)
       peak_memory = torch.cuda.max_memory_allocated()
       assert peak_memory < 4 * 1024**3  # < 4GB
   ```

5. **添加模型精度测试**
   ```python
   # 建议添加与真实输出的对比
   def test_model_accuracy(self):
       """Verify model output matches expected."""
       test_input = load_test_csi_data()
       expected_output = load_expected_output()
       actual_output = model.predict(test_input)
       assert cosine_similarity(actual_output, expected_output) > 0.95
   ```

6. **增加生产环境性能基线**
   ```python
   # 建议添加性能基线
   @pytest.mark.benchmark
   def test_inference_performance_baseline(self, benchmark):
       """Benchmark against performance baseline."""
       result = benchmark(model.predict, test_input)
       assert result.stats['mean'] < BASELINE_LATENCY_MS
   ```

7. **添加推理优化测试**
   ```python
   # 建议添加 TensorRT/ONNX 优化测试
   def test_tensorrt_optimization(self):
       """Test TensorRT optimized model."""
       trt_model = convert_to_tensorrt(model)
       speedup = measure_speedup(trt_model, model)
       assert speedup > 2.0  # 至少 2 倍加速
   ```

### 6.4 测试覆盖建议

当前测试覆盖场景：
- ✅ 单次推理速度
- ✅ 模型复杂度对比
- ✅ 批处理性能
- ✅ 持续推理稳定性
- ✅ 模型预热
- ✅ 并发推理
- ✅ 内存使用
- ✅ 预测一致性
- ✅ 关键点质量
- ✅ 输入规模扩展
- ✅ 基准测试

建议补充：
- ⬜ GPU 显存使用测试
- ⬜ 多 GPU 并行推理测试
- ⬜ 模型量化后性能测试
- ⬜ TensorRT/ONNX 优化测试
- ⬜ 端到端延迟测试（CSI 采集到姿态输出）
- ⬜ 长时间运行稳定性测试
- ⬜ 不同硬件配置性能测试（CPU/GPU/边缘设备）
- ⬜ 模型热更新性能影响测试
