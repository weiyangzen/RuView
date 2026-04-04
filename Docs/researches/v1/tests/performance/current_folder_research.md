# v1/tests/performance 目录研究报告

> 研究范围：`v1/tests/performance` 目录下的性能测试代码
> 研究执行器：kimi (k2p5)
> 研究时间：2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/performance/` 是 WiFi-DensePose 项目的**性能测试模块**，专门负责验证系统的性能指标，包括：
- ML 模型推理速度测试
- API 吞吐量和负载测试
- 并发处理能力验证
- 内存使用监控

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 推理性能测试 | 验证姿态估计模型在不同复杂度配置下的推理速度 |
| API 负载测试 | 测试 API 端点在高并发场景下的响应能力 |
| 吞吐量测试 | 测量系统每秒可处理的请求/推理数量 |
| 资源监控 | 监控内存使用、CPU 占用等资源消耗指标 |
| 优化验证 | 验证缓存、批处理、连接池等优化技术的效果 |

### 1.3 测试策略

该目录采用 **TDD (Test-Driven Development)** 风格编写测试，所有测试方法命名遵循 `test_*_should_fail_initially` 模式，表明这些测试在初始阶段会失败，驱动后续实现优化。

---

## 2. 功能点目的

### 2.1 test_inference_speed.py - 推理速度测试

#### 2.1.1 MockPoseModel 模拟器

```python
class MockPoseModel:
    """Mock pose estimation model for performance testing."""
```

**核心功能**：
- 模拟三种模型复杂度：`lightweight` (20ms)、`standard` (50ms)、`high_accuracy` (150ms)
- 模拟模型加载时间：0.5s ~ 5s
- 支持批处理推理，批大小影响推理时间
- 提供性能统计：`get_performance_stats()` 返回吞吐量、平均推理时间等

**关键参数**：
```python
self.base_inference_time = {
    "lightweight": 0.02,    # 20ms
    "standard": 0.05,       # 50ms
    "high_accuracy": 0.15   # 150ms
}
```

#### 2.1.2 测试类职责

| 测试类 | 目的 |
|--------|------|
| `TestInferenceSpeed` | 测试不同配置下的单点/批量推理速度 |
| `TestInferenceOptimization` | 验证模型预热、并发推理、内存优化 |
| `TestInferenceAccuracy` | 验证推理结果的一致性和质量 |
| `TestInferenceScaling` | 测试输入规模变化时的性能表现 |
| `TestInferenceBenchmarks` | 基准测试，使用 pytest-benchmark |

#### 2.1.3 关键测试场景

1. **单推理速度测试** (`test_single_inference_speed_should_fail_initially`)
   - 目标：< 100ms
   - 验证：推理时间、预测结果完整性

2. **模型复杂度对比** (`test_model_complexity_comparison_should_fail_initially`)
   - 验证：lightweight < standard < high_accuracy 的耗时顺序

3. **批处理性能** (`test_batch_inference_performance_should_fail_initially`)
   - 测试批大小：1, 4, 8, 16
   - 验证：批处理比单样本更高效

4. **持续推理性能** (`test_sustained_inference_performance_should_fail_initially`)
   - 50 次连续推理
   - 验证：平均时间 < 100ms，标准差 < 20ms，吞吐量 > 10 FPS

5. **模型预热效果** (`test_model_warmup_effect_should_fail_initially`)
   - 对比冷启动和预热后的推理速度

6. **内存使用监控** (`test_memory_usage_during_inference_should_fail_initially`)
   - 使用 `psutil` 监控进程内存
   - 验证：单次增长 < 50MB，总增长 < 100MB

### 2.2 test_api_throughput.py - API 吞吐量测试

#### 2.2.1 MockAPIServer 模拟器

```python
class MockAPIServer:
    """Mock API server for load testing."""
```

**核心功能**：
- 模拟多个 API 端点：/health, /pose/detect, /auth/login, /config
- 模拟处理延迟：1ms ~ 50ms
- 支持速率限制 (Rate Limiting)
- 收集性能指标：响应时间、错误率、并发数、RPS

**端点延迟配置**：
```python
processing_times = {
    "/health": 0.001,       # 1ms
    "/pose/detect": 0.05,   # 50ms
    "/pose/stream": 0.02,   # 20ms
    "/auth/login": 0.01,    # 10ms
    "/config": 0.003        # 3ms
}
```

#### 2.2.2 测试类职责

| 测试类 | 目的 |
|--------|------|
| `TestAPIThroughput` | 基础吞吐量测试，单请求、并发、持续负载 |
| `TestAPILoadTesting` | 高并发负载测试、压力测试、混合端点负载 |
| `TestAPIPerformanceOptimization` | 验证缓存、连接池、批处理等优化技术 |

#### 2.2.3 关键测试场景

1. **单请求性能** (`test_single_request_performance_should_fail_initially`)
   - 目标：响应时间 < 50ms

2. **并发请求处理** (`test_concurrent_request_handling_should_fail_initially`)
   - 10 个并发请求
   - 目标：总时间 < 200ms

3. **持续负载性能** (`test_sustained_load_performance_should_fail_initially`)
   - 目标 RPS：50
   - 验证：实际 RPS >= 目标 80%，错误率 < 5%

4. **速率限制测试** (`test_rate_limiting_behavior_should_fail_initially`)
   - 限制：10 req/s
   - 发送 20 个快速请求
   - 验证：部分请求返回 429 状态码

5. **高并发负载** (`test_high_concurrency_load_should_fail_initially`)
   - 50 并发用户，每用户 5 个请求
   - 目标：RPS > 100，错误率 < 10%

6. **压力测试** (`test_stress_testing_should_fail_initially`)
   - 逐步增加负载：10 → 25 → 50 → 100 → 200 并发
   - 验证：错误率 < 20%，响应时间 < 1s

7. **响应缓存效果** (`test_response_caching_effect_should_fail_initially`)
   - 验证：缓存命中响应更快

8. **请求批处理性能** (`test_request_batching_performance_should_fail_initially`)
   - 对比单独请求 vs 批处理
   - 验证：批处理更高效

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 推理性能测试流程

```
┌─────────────────┐
│  创建 MockModel  │
│ (lightweight/   │
│  standard/high) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   load_model()  │  ◄── 模拟加载延迟 (0.5s - 5s)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   predict()     │  ◄── 模拟推理延迟
│                 │      lightweight: 20ms
│                 │      standard: 50ms
│                 │      high_accuracy: 150ms
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  收集性能指标    │
│  - inference_time
│  - throughput_fps
│  - total_inferences
└─────────────────┘
```

#### 3.1.2 API 负载测试流程

```
┌─────────────────┐
│ 创建 MockServer │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ handle_request()│  ◄── 根据端点模拟不同延迟
│                 │      /health: 1ms
│                 │      /pose/detect: 50ms
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  速率限制检查    │  ◄── 可选，超限返回 429
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  并发计数管理    │  ◄── 跟踪最大并发数
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  记录响应时间    │  ◄── 用于计算 p95/p99
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ get_performance_│
│     stats()     │  ◄── 返回完整统计信息
└─────────────────┘
```

### 3.2 数据结构

#### 3.2.1 MockPoseModel 内部状态

```python
{
    "model_complexity": str,      # "lightweight" | "standard" | "high_accuracy"
    "is_loaded": bool,
    "inference_count": int,       # 总推理次数
    "total_inference_time": float,# 总推理时间(秒)
    "batch_size": int,
    "base_inference_time": float  # 基础推理时间
}
```

#### 3.2.2 MockAPIServer 统计信息

```python
{
    "request_count": int,
    "response_times": List[float],   # 所有响应时间(ms)
    "error_count": int,
    "concurrent_requests": int,      # 当前并发数
    "max_concurrent": int,           # 最大并发数
    "request_timestamps": List[float] # 用于计算 RPS
}
```

#### 3.2.3 性能统计输出

```python
# API 性能统计
{
    "total_requests": int,
    "error_count": int,
    "error_rate": float,
    "avg_response_time_ms": float,
    "median_response_time_ms": float,
    "p95_response_time_ms": float,
    "p99_response_time_ms": float,
    "max_concurrent_requests": int,
    "requests_per_second": float
}

# 推理性能统计
{
    "total_inferences": int,
    "total_time_seconds": float,
    "average_inference_time_ms": float,
    "throughput_fps": float,
    "model_complexity": str
}
```

### 3.3 核心算法

#### 3.3.1 RPS 计算

```python
def _calculate_rps(self) -> float:
    """Calculate requests per second."""
    if len(self.request_timestamps) < 2:
        return 0
    
    duration = self.request_timestamps[-1] - self.request_timestamps[0]
    return len(self.request_timestamps) / max(duration, 0.001)
```

#### 3.3.2 速率限制算法

```python
# 滑动窗口计数
recent_requests = [
    ts for ts in self.request_timestamps 
    if start_time - ts <= 1.0  # 1秒窗口
]
if len(recent_requests) > self.rate_limit_per_second:
    return {"status": 429, "error": "Rate limit exceeded"}
```

#### 3.3.3 响应时间百分位计算

```python
import numpy as np

p95 = np.percentile(self.response_times, 95)
p99 = np.percentile(self.response_times, 99)
```

### 3.4 关键命令/接口

#### 3.4.1 pytest 运行命令

```bash
# 运行所有性能测试
cd /home/sansha/Github/RuView/v1
pytest tests/performance/ -v

# 只运行基准测试
pytest tests/performance/ -m benchmark -v

# 运行特定测试文件
pytest tests/performance/test_inference_speed.py -v
pytest tests/performance/test_api_throughput.py -v

# 异步测试支持
pytest tests/performance/ --asyncio-mode=auto
```

#### 3.4.2 pytest 标记使用

```python
@pytest.mark.benchmark  # 标记为基准测试
@pytest.mark.asyncio    # 标记为异步测试
@pytest.mark.slow       # 标记为慢测试
```

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 行数 | 核心内容 |
|------|------|----------|
| `test_inference_speed.py` | 507 | MockPoseModel 类 + 5 个测试类 |
| `test_api_throughput.py` | 649 | MockAPIServer 类 + 3 个测试类 |

### 4.2 被测系统代码路径

| 被测组件 | 文件路径 | 关键类/函数 |
|----------|----------|-------------|
| PoseService | `v1/src/services/pose_service.py` | `PoseService.process_csi_data()`, `_estimate_poses()` |
| DensePoseHead | `v1/src/models/densepose_head.py` | `DensePoseHead.forward()` |
| ModalityTranslationNetwork | `v1/src/models/modality_translation.py` | `ModalityTranslationNetwork.forward()` |
| CSIProcessor | `v1/src/core/csi_processor.py` | `CSIProcessor.process_csi_data()` |
| API Main | `v1/src/api/main.py` | FastAPI 应用生命周期管理 |
| Pose Router | `v1/src/api/routers/pose.py` | `/pose/detect` 端点 |
| Settings | `v1/src/config/settings.py` | `Settings` 配置类 |

### 4.3 测试支持文件

| 文件 | 路径 | 用途 |
|------|------|------|
| hardware_mocks.py | `v1/tests/mocks/hardware_mocks.py` | MockWiFiRouter, MockRouterNetwork |
| test_inference_pipeline.py | `v1/tests/integration/test_inference_pipeline.py` | 端到端推理管道测试 |
| test_application.py | `v1/test_application.py` | API 端点集成测试 |

### 4.4 关键代码引用

#### 4.4.1 推理性能测试核心代码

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
        "predictions": predictions,
        "inference_time_ms": actual_inference_time * 1000,
        "model_complexity": self.model_complexity,
        "batch_size": batch_size
    }
```

#### 4.4.2 API 吞吐量测试核心代码

```python
# v1/tests/performance/test_api_throughput.py:33-81
async def handle_request(self, endpoint: str, method: str = "GET", 
                        data: Dict[str, Any] = None) -> Dict[str, Any]:
    """Handle API request."""
    start_time = time.time()
    self.concurrent_requests += 1
    self.max_concurrent = max(self.max_concurrent, self.concurrent_requests)
    
    try:
        # Check rate limiting
        if self.rate_limit_enabled:
            recent_requests = [...]
            if len(recent_requests) > self.rate_limit_per_second:
                return {"status": 429, "error": "Rate limit exceeded"}
        
        # Simulate processing time
        processing_time = self._get_processing_time(endpoint, method)
        await asyncio.sleep(processing_time)
        
        end_time = time.time()
        response_time = (end_time - start_time) * 1000
        self.response_times.append(response_time)
        
        return {"status": 200, "data": response, "response_time_ms": response_time}
    finally:
        self.concurrent_requests -= 1
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

#### 5.1.1 核心依赖（来自 pyproject.toml）

| 依赖包 | 版本 | 用途 |
|--------|------|------|
| pytest | >=7.4.0 | 测试框架 |
| pytest-asyncio | >=0.21.0 | 异步测试支持 |
| numpy | >=1.24.0 | 数值计算、百分位统计 |
| psutil | >=5.9.0 | 内存/CPU 监控 |
| torch | >=2.1.0 | 神经网络推理（被测系统） |
| fastapi | >=0.104.0 | API 框架（被测系统） |
| aiohttp | (测试文件导入) | 异步 HTTP 客户端 |
| asyncio | (内置) | 异步编程 |

#### 5.1.2 测试文件导入分析

```python
# test_inference_speed.py 导入
time, datetime, typing, unittest.mock, psutil, os, numpy, pytest, asyncio

# test_api_throughput.py 导入  
time, datetime, typing, unittest.mock, json, statistics, numpy, pytest, asyncio, aiohttp
```

### 5.2 外部系统交互

#### 5.2.1 无外部依赖设计

性能测试采用 **纯模拟 (Mock-based)** 设计，不依赖：
- ❌ 真实 GPU/CPU 推理
- ❌ 真实 API 服务器
- ❌ 真实数据库
- ❌ 真实 Redis
- ❌ 真实 CSI 硬件

#### 5.2.2 模拟交互

| 被模拟组件 | 模拟方式 | 交互接口 |
|------------|----------|----------|
| PoseModel | MockPoseModel 类 | `load_model()`, `predict()` |
| APIServer | MockAPIServer 类 | `handle_request()` |
| 内存监控 | psutil.Process | `memory_info().rss` |
| 时间测量 | time.time() | 计算耗时 |

### 5.3 配置依赖

```python
# 来自 v1/src/config/settings.py 的关键配置
{
    "pose_confidence_threshold": 0.5,
    "pose_processing_batch_size": 32,
    "pose_max_persons": 10,
    "rate_limit_requests": 100,
    "rate_limit_window": 3600,
    "stream_fps": 30,
    "mock_pose_data": False  # 性能测试时通常为 False
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试设计风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 模拟与真实差距 | Mock 模型使用固定延迟模拟，与真实神经网络推理特征不符 | 测试结果可能无法反映真实性能瓶颈 |
| 无 GPU 测试 | 未测试 CUDA/GPU 推理性能 | 生产环境 GPU 性能未知 |
| 单进程测试 | 测试在单进程中运行，未模拟多 worker 部署 | 无法发现多进程竞争问题 |
| 理想环境假设 | 测试在无负载的理想环境中运行 | 无法反映真实场景的资源竞争 |

#### 6.1.2 代码风险

| 风险 | 位置 | 描述 |
|------|------|------|
| 硬编码阈值 | 多处 | 性能阈值（如 100ms, 10 FPS）硬编码，缺乏配置化 |
| 随机性未控制 | MockPoseModel | `np.random.uniform(0.8, 1.2)` 引入不可控方差 |
| 资源泄漏风险 | 测试方法 | 部分测试未确保资源清理（如大数组） |

### 6.2 边界条件

#### 6.2.1 已测试边界

- ✅ 批大小边界：1, 4, 8, 16
- ✅ 并发边界：10, 25, 50, 100, 200
- ✅ 持续负载边界：3秒、5秒
- ✅ 内存边界：50MB 增量、100MB 总量

#### 6.2.2 未覆盖边界

- ❌ 超大输入：> 256x128 特征矩阵
- ❌ 极端并发：> 1000 并发连接
- ❌ 长时间运行：> 1小时持续测试
- ❌ 内存不足：低内存环境下的行为
- ❌ 网络延迟：高延迟网络环境下的 API 表现

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **引入真实模型推理测试**
   ```python
   # 建议添加
   @pytest.mark.gpu
   @pytest.mark.skipif(not torch.cuda.is_available(), reason="No GPU")
   async def test_real_model_inference_performance(self):
       """使用真实模型权重测试推理性能"""
   ```

2. **配置化性能阈值**
   ```python
   # 建议从 settings 读取
   INFERENCE_TIME_THRESHOLD = settings.perf_inference_threshold_ms
   THROUGHPUT_THRESHOLD = settings.perf_throughput_fps
   ```

3. **增加内存泄漏检测**
   ```python
   # 建议添加
   import tracemalloc
   tracemalloc.start()
   # ... 测试代码 ...
   current, peak = tracemalloc.get_traced_memory()
   ```

#### 6.3.2 中期改进

4. **分布式负载测试**
   - 使用 `locust` 或 `k6` 进行真实分布式负载测试
   - 模拟多客户端、多地域访问

5. **性能回归测试**
   ```python
   # 建议添加基准对比
   @pytest.mark.benchmark
   def test_inference_performance_regression(benchmark):
       result = benchmark(run_inference)
       assert result.stats["mean"] < BASELINE * 1.1  # 不超过基线 110%
   ```

6. **全链路性能测试**
   - 从 CSI 数据采集到姿态估计输出的端到端延迟测试
   - 包含 WebSocket 流式传输性能

#### 6.3.3 长期改进

7. **性能监控集成**
   - 集成 Prometheus 指标收集
   - 实时性能 Dashboard

8. **混沌工程测试**
   - 模拟网络分区、服务降级
   - 测试系统在异常条件下的性能表现

9. **自动性能报告**
   ```python
   # 生成性能测试报告
   pytest tests/performance/ --benchmark-json=perf.json
   # 对比历史数据，自动标记性能退化
   ```

### 6.4 测试覆盖率建议

| 模块 | 当前覆盖 | 目标覆盖 | 优先级 |
|------|----------|----------|--------|
| 推理速度测试 | Mock 层 | 真实模型 | 高 |
| API 吞吐量 | 模拟服务器 | 真实服务器 | 高 |
| 内存监控 | 进程级 | 细粒度分配追踪 | 中 |
| GPU 性能 | 无 | CUDA 推理 | 高 |
| 并发测试 | 单进程 | 多进程/分布式 | 中 |

---

## 7. 附录

### 7.1 文件清单

```
v1/tests/performance/
├── test_inference_speed.py    # 507 lines
└── test_api_throughput.py     # 649 lines

Total: 2 files, 1156 lines
```

### 7.2 测试统计

| 测试文件 | 测试类 | 测试方法 |
|----------|--------|----------|
| test_inference_speed.py | 5 | ~20 |
| test_api_throughput.py | 3 | ~15 |
| **合计** | **8** | **~35** |

### 7.3 相关文档

- 项目配置：`/home/sansha/Github/RuView/pyproject.toml`
- 被测服务：`/home/sansha/Github/RuView/v1/src/services/pose_service.py`
- API 路由：`/home/sansha/Github/RuView/v1/src/api/routers/pose.py`
- 模型定义：`/home/sansha/Github/RuView/v1/src/models/densepose_head.py`

---

*文档结束*
