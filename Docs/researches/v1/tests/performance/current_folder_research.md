# v1/tests/performance 深度研究文档

## 1. 场景与职责

### 1.1 目录定位
`v1/tests/performance/` 是 WiFi-DensePose 系统的**性能测试模块**，专注于验证系统在推理速度和 API 吞吐量方面的性能表现。该目录属于 TDD（测试驱动开发）架构中的性能测试层，与单元测试（`v1/tests/unit/`）、集成测试（`v1/tests/integration/`）和端到端测试（`v1/tests/e2e/`）并列。

### 1.2 核心职责

| 职责维度 | 具体内容 |
|---------|---------|
| **推理性能验证** | 测试 ML 模型（DensePose）的推理速度、批处理效率、并发处理能力 |
| **API 吞吐量测试** | 验证 REST API 在不同负载条件下的响应能力和稳定性 |
| **性能基准建立** | 为系统建立性能基线，用于回归测试和优化验证 |
| **瓶颈识别** | 通过压力测试发现系统性能瓶颈 |

### 1.3 被测系统上下文

被测系统是一个基于 WiFi CSI（Channel State Information）信号的人体姿态估计系统，核心流程为：

```
CSI 数据采集 → CSI 处理 → 模态转换 → DensePose 推理 → 姿态输出
     ↓              ↓           ↓              ↓            ↓
硬件接口      csi_processor  modality   densepose_head   17个关键点
             phase_sanitizer_translation    + UV坐标
```

### 1.4 测试策略特点

- **Mock 优先**：使用 `MockPoseModel` 和 `MockAPIServer` 模拟真实组件，隔离被测逻辑
- **渐进式验证**：测试用例命名采用 `*_should_fail_initially` 模式，符合 TDD 红-绿-重构循环
- **多维度覆盖**：涵盖延迟、吞吐量、并发、内存、稳定性等多个性能维度

---

## 2. 功能点目的

### 2.1 test_inference_speed.py - 推理速度测试

#### 2.1.1 MockPoseModel 设计目的

```python
class MockPoseModel:
    """模拟姿态估计模型，支持三种复杂度级别"""
    base_inference_time = {
        "lightweight": 0.02,     # 20ms - 轻量级模型
        "standard": 0.05,        # 50ms - 标准模型
        "high_accuracy": 0.15    # 150ms - 高精度模型
    }
```

| 复杂度级别 | 目标推理时间 | 适用场景 |
|-----------|-------------|---------|
| lightweight | 20ms | 边缘设备、实时性要求高 |
| standard | 50ms | 平衡精度与速度 |
| high_accuracy | 150ms | 高精度需求、离线处理 |

#### 2.1.2 测试类职责矩阵

| 测试类 | 测试目标 | 关键指标 |
|-------|---------|---------|
| `TestInferenceSpeed` | 基础推理性能 | 单帧延迟 < 100ms |
| `TestInferenceOptimization` | 优化技术验证 | 预热效果、并发效率、内存稳定 |
| `TestInferenceAccuracy` | 输出质量一致性 | 置信度分布、关键点完整性 |
| `TestInferenceScaling` | 规模扩展性 | 输入尺寸影响、持续负载吞吐 |
| `TestInferenceBenchmarks` | 基准测试 | 轻量模型 < 50ms、批处理 < 200ms |

#### 2.1.3 关键测试场景

1. **批处理效率验证**：验证批处理比单样本处理更高效（`test_batch_inference_performance`）
2. **模型预热效应**：验证第一次推理（冷启动）比后续推理慢（`test_model_warmup_effect`）
3. **内存泄漏检测**：监控 20 次推理后的内存增长 < 50MB（`test_memory_usage_during_inference`）
4. **持续负载吞吐**：5 秒负载测试，验证维持 > 5 FPS（`test_throughput_under_load`）

### 2.2 test_api_throughput.py - API 吞吐量测试

#### 2.2.1 MockAPIServer 设计目的

```python
class MockAPIServer:
    """模拟 API 服务器，支持速率限制和性能统计"""
    # 端点处理时间配置（秒）
    processing_times = {
        "/health": 0.001,        # 1ms - 健康检查
        "/pose/detect": 0.05,   # 50ms - 姿态检测（核心）
        "/pose/stream": 0.02,   # 20ms - 流式处理
        "/auth/login": 0.01,    # 10ms - 认证
    }
```

#### 2.2.2 测试类职责矩阵

| 测试类 | 测试目标 | 关键指标 |
|-------|---------|---------|
| `TestAPIThroughput` | 基础吞吐量 | 单请求 < 50ms、并发 < 200ms |
| `TestAPILoadTesting` | 压力测试 | 50 并发用户、100 RPS、错误率 < 10% |
| `TestAPIPerformanceOptimization` | 优化技术 | 缓存命中、连接池、请求批处理 |

#### 2.2.3 关键测试场景

1. **速率限制验证**：验证 10 RPS 限制下，20 个快速请求部分被拒绝（429 状态码）
2. **混合负载测试**：模拟真实场景（40% 健康检查、30% 姿态检测、10% 认证、20% 配置）
3. **渐进式压力测试**：从 10 并发逐步增加到 200 并发，验证性能衰减曲线
4. **缓存优化效果**：验证缓存响应时间 < 原始响应时间

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 推理性能测试流程

```python
# test_inference_speed.py 核心测试流程
async def test_single_inference_speed_should_fail_initially(model, features):
    await model.load_model()          # 1. 模型加载（模拟 0.5-5s）
    
    start_time = time.time()
    result = await model.predict(features)  # 2. 执行推理
    end_time = time.time()
    
    inference_time = (end_time - start_time) * 1000
    assert inference_time < 100       # 3. 验证 < 100ms
```

#### 3.1.2 API 吞吐量测试流程

```python
# test_api_throughput.py 核心测试流程
async def test_concurrent_request_handling_should_fail_initially(server):
    tasks = [asyncio.create_task(server.handle_request("/health")) 
             for _ in range(10)]      # 1. 创建并发任务
    
    start_time = time.time()
    responses = await asyncio.gather(*tasks)  # 2. 并发执行
    end_time = time.time()
    
    total_time = (end_time - start_time) * 1000
    assert total_time < 200           # 3. 验证总时间 < 200ms
```

### 3.2 数据结构

#### 3.2.1 推理结果数据结构

```python
# MockPoseModel.predict 返回结构
{
    "predictions": [
        {
            "person_id": "person_0",
            "confidence": 0.85,           # 置信度 0-1
            "keypoints": [[x, y, conf], ...],  # 17 个关键点
            "bounding_box": {
                "x": 100.0, "y": 150.0,
                "width": 80.0, "height": 180.0
            }
        }
    ],
    "inference_time_ms": 52.3,        # 实际推理时间
    "model_complexity": "standard",   # 模型复杂度
    "batch_size": 1                   # 批大小
}
```

#### 3.2.2 API 响应数据结构

```python
# MockAPIServer.handle_request 返回结构
{
    "status": 200,                    # HTTP 状态码
    "data": {...},                    # 响应数据
    "response_time_ms": 45.2          # 响应时间
}

# 性能统计数据结构
{
    "total_requests": 100,
    "error_count": 2,
    "error_rate": 0.02,               # 错误率
    "avg_response_time_ms": 45.5,
    "median_response_time_ms": 42.0,
    "p95_response_time_ms": 78.0,     # P95 延迟
    "p99_response_time_ms": 95.0,     # P99 延迟
    "max_concurrent_requests": 50,
    "requests_per_second": 120.5      # RPS
}
```

### 3.3 性能指标协议

#### 3.3.1 推理性能 SLA

| 指标 | 目标值 | 测试用例 |
|-----|-------|---------|
| 单帧推理延迟 | < 100ms | `test_single_inference_speed` |
| 轻量模型延迟 | < 50ms | `test_benchmark_lightweight_model` |
| 批处理延迟 (8帧) | < 200ms | `test_benchmark_batch_processing` |
| 持续吞吐 | > 10 FPS | `test_sustained_inference_performance` |
| 内存增长 | < 100MB/20帧 | `test_memory_usage_during_inference` |
| 延迟标准差 | < 20ms | `test_sustained_inference_performance` |

#### 3.3.2 API 吞吐量 SLA

| 指标 | 目标值 | 测试用例 |
|-----|-------|---------|
| 单请求响应 | < 50ms | `test_single_request_performance` |
| 并发响应 (10) | < 200ms | `test_concurrent_request_handling` |
| 持续 RPS | > 40 (80% of 50) | `test_sustained_load_performance` |
| 错误率 | < 5% | `test_sustained_load_performance` |
| 高并发 (50用户) | > 100 RPS | `test_high_concurrency_load` |
| 内存增长 | < 100MB/5s | `test_memory_usage_under_load` |

### 3.4 测试命令

```bash
# 运行所有性能测试
cd /home/sansha/Github/RuView/v1
pytest tests/performance/ -v

# 运行特定测试文件
pytest tests/performance/test_inference_speed.py -v
pytest tests/performance/test_api_throughput.py -v

# 运行基准测试（带 benchmark 标记）
pytest tests/performance/ -m benchmark -v

# 运行异步测试
pytest tests/performance/ --asyncio-mode=auto -v

# 生成性能报告
pytest tests/performance/ --benchmark-json=performance_report.json
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件内部结构

```
v1/tests/performance/
├── test_inference_speed.py          # 507 行
│   ├── MockPoseModel                # 模拟姿态估计模型
│   │   ├── __init__                 # 复杂度配置
│   │   ├── load_model()             # 模拟模型加载
│   │   ├── predict()                # 模拟推理
│   │   └── get_performance_stats()  # 性能统计
│   ├── TestInferenceSpeed           # 基础推理测试（5 个测试）
│   ├── TestInferenceOptimization    # 优化技术测试（3 个测试）
│   ├── TestInferenceAccuracy        # 精度一致性测试（3 个测试）
│   ├── TestInferenceScaling         # 扩展性测试（2 个测试）
│   └── TestInferenceBenchmarks      # 基准测试（2 个测试）
│
└── test_api_throughput.py           # 649 行
    ├── MockAPIServer                # 模拟 API 服务器
    │   ├── __init__                 # 状态初始化
    │   ├── handle_request()         # 请求处理
    │   ├── _get_processing_time()   # 端点延迟配置
    │   ├── _generate_response()     # 响应生成
    │   ├── get_performance_stats()  # 性能统计
    │   ├── enable_rate_limiting()   # 速率限制
    │   └── reset_stats()            # 统计重置
    ├── TestAPIThroughput            # 基础吞吐量测试（5 个测试）
    ├── TestAPILoadTesting           # 压力测试（4 个测试）
    └── TestAPIPerformanceOptimization  # 优化技术测试（3 个测试）
```

### 4.2 被测系统关联文件

#### 4.2.1 推理管道核心实现

| 文件路径 | 职责 | 与性能测试的关联 |
|---------|------|----------------|
| `v1/src/services/pose_service.py` | 姿态估计服务 | 被 `MockPoseModel` 模拟，包含 `process_csi_data` 和 `_estimate_poses` |
| `v1/src/models/densepose_head.py` | DensePose 模型头 | 被模拟的目标模型，实际推理延迟来源 |
| `v1/src/models/modality_translation.py` | 模态转换网络 | CSI 到视觉特征的转换，影响整体延迟 |
| `v1/src/core/csi_processor.py` | CSI 处理器 | 数据预处理，包含 `_extract_doppler_features` 等 |
| `v1/src/core/phase_sanitizer.py` | 相位清洗 | 相位数据预处理 |

#### 4.2.2 API 核心实现

| 文件路径 | 职责 | 与性能测试的关联 |
|---------|------|----------------|
| `v1/src/api/main.py` | FastAPI 应用主入口 | 被 `MockAPIServer` 模拟，包含中间件和路由 |
| `v1/src/api/routers/pose.py` | 姿态估计端点 | `/pose/detect` 端点实现 |
| `v1/src/api/middleware/rate_limit.py` | 速率限制中间件 | 被 `MockAPIServer.enable_rate_limiting` 模拟 |
| `v1/src/services/metrics.py` | 指标收集服务 | 性能数据统计逻辑参考 |

#### 4.2.3 配置与依赖

| 文件路径 | 职责 | 关键配置项 |
|---------|------|-----------|
| `v1/src/config/settings.py` | 应用配置 | `pose_processing_batch_size`, `pose_confidence_threshold`, `rate_limit_requests` |
| `v1/tests/fixtures/csi_data.py` | CSI 测试数据生成 | `CSIDataGenerator` 生成性能测试用的 CSI 数据 |
| `v1/tests/integration/test_inference_pipeline.py` | 推理管道集成测试 | 与性能测试互补，验证端到端功能 |

### 4.3 关键代码引用

#### 4.3.1 推理性能测试核心代码

```python
# v1/tests/performance/test_inference_speed.py:47-89
async def predict(self, features: np.ndarray) -> Dict[str, Any]:
    """Run inference on features."""
    start_time = time.time()
    
    # Simulate inference computation
    batch_size = features.shape[0] if len(features.shape) > 2 else 1
    inference_time = self.base_inference_time * batch_size
    inference_time *= np.random.uniform(0.8, 1.2)  # Add variance
    
    await asyncio.sleep(inference_time)
    
    end_time = time.time()
    actual_inference_time = end_time - start_time
    
    self.inference_count += batch_size
    self.total_inference_time += actual_inference_time
    
    return {
        "predictions": [...],
        "inference_time_ms": actual_inference_time * 1000,
        ...
    }
```

#### 4.3.2 API 吞吐量测试核心代码

```python
# v1/tests/performance/test_api_throughput.py:33-81
async def handle_request(self, endpoint: str, method: str = "GET", 
                        data: Dict[str, Any] = None) -> Dict[str, Any]:
    """Handle API request."""
    start_time = time.time()
    self.concurrent_requests += 1
    self.max_concurrent = max(self.max_concurrent, self.concurrent_requests)
    
    # Check rate limiting
    if self.rate_limit_enabled:
        recent_requests = [ts for ts in self.request_timestamps 
                          if start_time - ts <= 1.0]
        if len(recent_requests) > self.rate_limit_per_second:
            return {"status": 429, "error": "Rate limit exceeded", ...}
    
    # Simulate processing time
    processing_time = self._get_processing_time(endpoint, method)
    await asyncio.sleep(processing_time)
    
    end_time = time.time()
    response_time = (end_time - start_time) * 1000
    self.response_times.append(response_time)
    
    return {"status": 200, "data": response, "response_time_ms": response_time}
```

---

## 5. 依赖与外部交互

### 5.1 测试依赖

```python
# test_inference_speed.py 依赖
import pytest
import asyncio
import numpy as np
import time
import psutil
from typing import Dict, Any, List, Optional
from unittest.mock import AsyncMock, MagicMock, patch

# test_api_throughput.py 依赖
import pytest
import asyncio
import aiohttp
import time
import numpy as np
import statistics
import json
```

### 5.2 外部库依赖

| 库 | 用途 | 版本要求 |
|---|------|---------|
| pytest | 测试框架 | >=7.0 |
| pytest-asyncio | 异步测试支持 | >=0.21.0 |
| numpy | 数值计算、数据生成 | >=1.24.0 |
| psutil | 系统资源监控（内存、CPU） | >=5.9.0 |
| aiohttp | 异步 HTTP 客户端（预留） | >=3.8.0 |
| statistics | 统计计算（P95/P99） | 标准库 |

### 5.3 与生产代码的交互边界

```
┌─────────────────────────────────────────────────────────────┐
│                    Performance Tests                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ MockPoseModel│  │MockAPIServer │  │  Test Fixtures   │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
└─────────┼────────────────┼──────────────────┼────────────┘
          │                │                  │
          ▼                ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│                    Production Code (被测对象)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │PoseService   │  │ FastAPI App  │  │  CSI Processor   │  │
│  │DensePoseHead │  │ API Routers  │  │ Phase Sanitizer  │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 测试数据流

```
┌──────────────────────────────────────────────────────────────┐
│  test_inference_speed.py 数据流                               │
├──────────────────────────────────────────────────────────────┤
│  np.random.rand(64, 32)                                       │
│         ↓                                                    │
│  MockPoseModel.predict(features)                             │
│         ↓                                                    │
│  {predictions, inference_time_ms, batch_size}                │
│         ↓                                                    │
│  Assertions (time < 100ms, throughput > 10 FPS)              │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  test_api_throughput.py 数据流                                │
├──────────────────────────────────────────────────────────────┤
│  endpoint: "/pose/detect", method: "GET"                     │
│         ↓                                                    │
│  MockAPIServer.handle_request(endpoint, method)              │
│         ↓                                                    │
│  {status: 200, data: {...}, response_time_ms}                │
│         ↓                                                    │
│  Performance Stats (RPS, P95, P99, error_rate)               │
│         ↓                                                    │
│  Assertions (RPS > 100, error_rate < 5%)                     │
└──────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试实现风险

| 风险项 | 严重程度 | 描述 |
|-------|---------|------|
| Mock 与真实实现偏差 | 中 | `MockPoseModel` 使用 `asyncio.sleep` 模拟延迟，未考虑实际 GPU/CPU 计算特性 |
| 缺乏真实负载模拟 | 中 | 测试使用随机数据，未使用真实 CSI 数据分布 |
| 内存测试局限性 | 低 | `psutil.Process.memory_info()` 仅监控进程级内存，无法检测 GPU 内存泄漏 |
| 并发测试简化 | 低 | 使用 `asyncio.gather` 模拟并发，非真实多进程/多线程负载 |

#### 6.1.2 性能基准风险

| 风险项 | 严重程度 | 描述 |
|-------|---------|------|
| 硬编码阈值 | 中 | 性能阈值（如 < 100ms）硬编码在测试用例中，缺乏环境自适应 |
| 无历史趋势分析 | 中 | 未与历史性能数据对比，无法检测渐进式性能衰退 |
| 平台依赖性 | 低 | 性能结果高度依赖运行硬件，CI 环境可能与生产环境差异大 |

### 6.2 边界条件

#### 6.2.1 已处理的边界

```python
# 批处理边界（test_batch_inference_performance）
batch_sizes = [1, 4, 8, 16]  # 测试不同批大小

# 并发边界（test_high_concurrency_load）
concurrent_users = 50        # 50 并发用户
requests_per_user = 5        # 每用户 5 请求

# 负载边界（test_stress_testing）
load_levels = [10, 25, 50, 100, 200]  # 渐进式负载

# 内存边界（test_memory_usage_during_inference）
memory_increase < 50 * 1024 * 1024    # 50MB 阈值
```

#### 6.2.2 未覆盖的边界

| 边界场景 | 风险描述 | 建议补充 |
|---------|---------|---------|
| 超大输入尺寸 | 未测试 > 256x128 的输入 | 添加 512x512、1024x1024 测试 |
| 超长运行时间 | 最长测试 5 秒持续负载 | 添加 1 小时稳定性测试 |
| 极端并发 | 最高 200 并发 | 添加 1000+ 并发测试 |
| 网络延迟 | Mock 未模拟网络延迟 | 添加 `asyncio.sleep` 随机延迟 |
| 数据库压力 | API 测试未涉及数据库 | 添加数据库连接池耗尽测试 |

### 6.3 改进建议

#### 6.3.1 短期改进（1-2 周）

1. **参数化性能阈值**
   ```python
   # 当前
   assert inference_time < 100
   
   # 建议
   INFERENCE_SLA_MS = int(os.getenv("INFERENCE_SLA_MS", 100))
   assert inference_time < INFERENCE_SLA_MS
   ```

2. **添加真实数据测试**
   ```python
   # 使用 fixtures/csi_data.py 生成真实分布数据
   from tests.fixtures.csi_data import CSIDataGenerator
   
   def test_inference_with_realistic_csi(self):
       generator = CSIDataGenerator()
       realistic_data = generator.generate_single_person_sample("walking")
       # 使用 realistic_data 进行性能测试
   ```

3. **增强内存测试**
   ```python
   # 添加 GPU 内存监控（如果可用）
   if torch.cuda.is_available():
       torch.cuda.reset_peak_memory_stats()
       # ... 执行推理 ...
       gpu_memory = torch.cuda.max_memory_allocated() / 1024**2
       assert gpu_memory < GPU_MEMORY_LIMIT_MB
   ```

#### 6.3.2 中期改进（1-2 月）

1. **性能回归测试框架**
   - 集成 `pytest-benchmark` 插件
   - 建立性能数据库存储历史结果
   - 自动检测性能衰退（> 10% 触发告警）

2. **真实环境测试**
   - 添加 `locust` 或 `k6` 负载测试脚本
   - 在 staging 环境执行真实压力测试
   - 集成 CI/CD 流水线，标记性能回归

3. **多维度性能分析**
   ```python
   # 添加火焰图生成
   import cProfile
   import pstats
   
   def test_inference_profile(self):
       profiler = cProfile.Profile()
       profiler.enable()
       # ... 执行推理 ...
       profiler.disable()
       stats = pstats.Stats(profiler)
       stats.dump_stats("inference_profile.prof")
   ```

#### 6.3.3 长期改进（3-6 月）

1. **分布式负载测试**
   - 搭建分布式负载测试集群
   - 模拟 10万+ 并发连接
   - 测试系统横向扩展能力

2. **智能性能优化建议**
   - 基于测试结果自动生成优化建议
   - 集成模型量化、剪枝技术验证
   - A/B 测试不同优化策略

3. **生产环境性能监控**
   - 集成 Prometheus + Grafana
   - 实时采集生产环境性能指标
   - 与测试基准对比，持续优化

### 6.4 关键监控指标

| 指标类别 | 指标名称 | 告警阈值 | 数据来源 |
|---------|---------|---------|---------|
| 推理性能 | P99 延迟 | > 150ms | `test_inference_speed` |
| 推理性能 | 吞吐下降 | < 8 FPS | `test_throughput_under_load` |
| API 性能 | P99 响应 | > 200ms | `test_api_throughput` |
| API 性能 | 错误率 | > 1% | `test_sustained_load_performance` |
| 资源使用 | 内存泄漏 | > 100MB/小时 | `test_memory_usage_during_inference` |
| 资源使用 | CPU 使用率 | > 80% | `test_stress_testing` |

---

## 7. 附录

### 7.1 测试用例清单

#### test_inference_speed.py（15 个测试）

| # | 测试方法 | 所属类 | 目标 |
|---|---------|-------|------|
| 1 | `test_single_inference_speed_should_fail_initially` | TestInferenceSpeed | 单帧延迟 < 100ms |
| 2 | `test_model_complexity_comparison_should_fail_initially` | TestInferenceSpeed | 复杂度影响验证 |
| 3 | `test_batch_inference_performance_should_fail_initially` | TestInferenceSpeed | 批处理效率 |
| 4 | `test_sustained_inference_performance_should_fail_initially` | TestInferenceSpeed | 持续吞吐 > 10 FPS |
| 5 | `test_model_warmup_effect_should_fail_initially` | TestInferenceOptimization | 预热效果 |
| 6 | `test_concurrent_inference_performance_should_fail_initially` | TestInferenceOptimization | 并发性能 |
| 7 | `test_memory_usage_during_inference_should_fail_initially` | TestInferenceOptimization | 内存稳定 |
| 8 | `test_prediction_consistency_should_fail_initially` | TestInferenceAccuracy | 输出一致性 |
| 9 | `test_confidence_score_distribution_should_fail_initially` | TestInferenceAccuracy | 置信度分布 |
| 10 | `test_keypoint_detection_quality_should_fail_initially` | TestInferenceAccuracy | 关键点质量 |
| 11 | `test_input_size_scaling_should_fail_initially` | TestInferenceScaling | 输入尺寸影响 |
| 12 | `test_throughput_under_load_should_fail_initially` | TestInferenceScaling | 负载下吞吐 |
| 13 | `test_benchmark_lightweight_model_should_fail_initially` | TestInferenceBenchmarks | 轻量模型 < 50ms |
| 14 | `test_benchmark_batch_processing_should_fail_initially` | TestInferenceBenchmarks | 批处理 < 200ms |

#### test_api_throughput.py（12 个测试）

| # | 测试方法 | 所属类 | 目标 |
|---|---------|-------|------|
| 1 | `test_single_request_performance_should_fail_initially` | TestAPIThroughput | 单请求 < 50ms |
| 2 | `test_concurrent_request_handling_should_fail_initially` | TestAPIThroughput | 10 并发 < 200ms |
| 3 | `test_sustained_load_performance_should_fail_initially` | TestAPIThroughput | 50 RPS 持续负载 |
| 4 | `test_different_endpoint_performance_should_fail_initially` | TestAPIThroughput | 端点性能对比 |
| 5 | `test_rate_limiting_behavior_should_fail_initially` | TestAPIThroughput | 速率限制验证 |
| 6 | `test_high_concurrency_load_should_fail_initially` | TestAPILoadTesting | 50 用户高并发 |
| 7 | `test_mixed_endpoint_load_should_fail_initially` | TestAPILoadTesting | 混合负载 |
| 8 | `test_stress_testing_should_fail_initially` | TestAPILoadTesting | 渐进式压力测试 |
| 9 | `test_memory_usage_under_load_should_fail_initially` | TestAPILoadTesting | 负载下内存 |
| 10 | `test_response_caching_effect_should_fail_initially` | TestAPIPerformanceOptimization | 缓存效果 |
| 11 | `test_connection_pooling_effect_should_fail_initially` | TestAPIPerformanceOptimization | 连接池效果 |
| 12 | `test_request_batching_performance_should_fail_initially` | TestAPIPerformanceOptimization | 请求批处理 |

### 7.2 相关文档引用

- **项目架构**：`v1/src/` 目录下的 DDD 分层架构
- **API 文档**：`v1/src/api/main.py` FastAPI 应用
- **模型文档**：`v1/src/models/densepose_head.py` DensePose 实现
- **配置文档**：`v1/src/config/settings.py` 性能相关配置
- **集成测试**：`v1/tests/integration/test_inference_pipeline.py` 端到端验证

---

*文档生成时间：2026-04-05*  
*研究范围：v1/tests/performance/*  
*执行器：kimi (k2p5)*
