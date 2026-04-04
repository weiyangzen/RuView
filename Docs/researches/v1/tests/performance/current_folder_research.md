# v1/tests/performance 性能测试目录研究文档

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/performance/` 是 WiFi-DensePose 系统的性能测试目录，专门用于验证系统的性能指标和负载能力。该目录包含两类核心性能测试：

1. **API 吞吐量测试** (`test_api_throughput.py`) - 测试 REST API 在高并发、持续负载下的性能表现
2. **推理速度测试** (`test_inference_speed.py`) - 测试 ML 模型推理性能，包括单次推理、批量推理、并发推理等场景

### 1.2 测试目标

| 测试类型 | 目标指标 | 关键场景 |
|---------|---------|---------|
| API 吞吐量 | RPS (Requests Per Second)、响应时间 P95/P99 | 高并发请求、持续负载、混合端点负载 |
| 推理速度 | 推理延迟 (ms)、吞吐量 (FPS) | 模型加载、单次/批量推理、并发推理、内存使用 |

### 1.3 与系统其他部分的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose System                        │
├─────────────────────────────────────────────────────────────────┤
│  Performance Tests (v1/tests/performance/)                      │
│  ├── test_api_throughput.py  ──────┐                           │
│  │   - MockAPIServer (模拟 API)    │                           │
│  │   - 测试目标: src/api/main.py   │                           │
│  │   - 依赖: src/services/pose_service.py                       │
│  │   - 依赖: src/api/routers/pose.py                           │
│  └── test_inference_speed.py ──────┘                           │
│      - MockPoseModel (模拟姿态模型)                             │
│      - 测试目标: src/models/densepose_head.py                   │
│      - 测试目标: src/models/modality_translation.py             │
│      - 依赖: src/core/csi_processor.py                          │
│      - 依赖: src/services/pose_service.py                       │
├─────────────────────────────────────────────────────────────────┤
│  Core Services                                                  │
│  ├── src/api/main.py           (FastAPI 应用入口)               │
│  ├── src/services/pose_service.py    (姿态估计服务)             │
│  ├── src/models/densepose_head.py    (DensePose 模型头)         │
│  ├── src/models/modality_translation.py (模态转换网络)          │
│  └── src/core/csi_processor.py       (CSI 数据处理器)           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 API 吞吐量测试 (test_api_throughput.py)

#### 2.1.1 测试目的
验证 API 服务器在各种负载条件下的性能表现，确保系统能够处理预期的请求量。

#### 2.1.2 测试场景覆盖

| 测试类 | 测试方法 | 目的 |
|-------|---------|------|
| `TestAPIThroughput` | `test_single_request_performance` | 验证单请求响应时间 < 50ms |
| | `test_concurrent_request_handling` | 验证 10 并发请求能在 200ms 内完成 |
| | `test_sustained_load_performance` | 验证持续负载下 RPS ≥ 40 (目标 50 的 80%) |
| | `test_different_endpoint_performance` | 验证不同端点性能差异 (health 最快) |
| | `test_rate_limiting_behavior` | 验证限流功能正确性 |
| `TestAPILoadTesting` | `test_high_concurrency_load` | 50 并发用户，每用户 5 请求，RPS > 100 |
| | `test_mixed_endpoint_load` | 混合端点负载测试，成功率 ≥ 90% |
| | `test_stress_testing` | 渐进式压力测试到 200 并发 |
| | `test_memory_usage_under_load` | 5 秒 100 RPS 负载，内存增长 < 100MB |
| `TestAPIPerformanceOptimization` | `test_response_caching_effect` | 验证缓存响应更快 |
| | `test_connection_pooling_effect` | 验证连接池提升性能 |
| | `test_request_batching_performance` | 验证批量请求更高效 |

### 2.2 推理速度测试 (test_inference_speed.py)

#### 2.2.1 测试目的
验证 ML 模型推理性能，确保实时姿态估计的延迟要求得到满足。

#### 2.2.2 测试场景覆盖

| 测试类 | 测试方法 | 目的 |
|-------|---------|------|
| `TestInferenceSpeed` | `test_single_inference_speed` | 单次推理 < 100ms |
| | `test_model_complexity_comparison` | 轻量/标准/高精度模型性能对比 |
| | `test_batch_inference_performance` | 批量推理效率验证 (1/4/8/16 batch) |
| | `test_sustained_inference_performance` | 50 次连续推理，平均 < 100ms，吞吐量 > 10 FPS |
| `TestInferenceOptimization` | `test_model_warmup_effect` | 验证 warm 推理比 cold start 快 |
| | `test_concurrent_inference_performance` | 3 并发模型实例，各 < 200ms |
| | `test_memory_usage_during_inference` | 20 次推理内存增长 < 50MB |
| `TestInferenceAccuracy` | `test_prediction_consistency` | 预测一致性验证 |
| | `test_confidence_score_distribution` | 置信度分布合理性验证 |
| | `test_keypoint_detection_quality` | 17 关键点检测质量验证 |
| `TestInferenceScaling` | `test_input_size_scaling` | 输入尺寸对推理时间的影响 |
| | `test_throughput_under_load` | 5 秒持续负载，吞吐量 > 5 FPS |
| `TestInferenceBenchmarks` | `test_benchmark_lightweight_model` | 轻量模型 < 50ms |
| | `test_benchmark_batch_processing` | 8 样本批量 < 200ms |

---

## 3. 具体技术实现

### 3.1 Mock 实现架构

#### 3.1.1 MockAPIServer (test_api_throughput.py:19-176)

```python
class MockAPIServer:
    """模拟 API 服务器用于负载测试"""
    
    # 核心属性
    - request_count: int          # 请求计数
    - response_times: List[float] # 响应时间记录
    - error_count: int            # 错误计数
    - concurrent_requests: int    # 当前并发数
    - max_concurrent: int         # 最大并发数
    - rate_limit_enabled: bool    # 限流开关
    - rate_limit_per_second: int  # 每秒限流阈值
    
    # 核心方法
    - handle_request(endpoint, method, data) -> Dict  # 处理请求
    - _get_processing_time(endpoint) -> float         # 获取端点处理时间
    - _generate_response(endpoint) -> Dict            # 生成响应
    - get_performance_stats() -> Dict                 # 获取性能统计
    - _calculate_rps() -> float                       # 计算 RPS
```

**端点处理时间配置** (行 83-97):
```python
processing_times = {
    "/health": 0.001,        # 1ms - 健康检查最快
    "/pose/detect": 0.05,    # 50ms - 姿态检测最慢
    "/pose/stream": 0.02,    # 20ms
    "/auth/login": 0.01,     # 10ms
    "/auth/refresh": 0.005,  # 5ms
    "/config": 0.003         # 3ms
}
```

#### 3.1.2 MockPoseModel (test_inference_speed.py:18-105)

```python
class MockPoseModel:
    """模拟姿态估计模型用于性能测试"""
    
    # 模型复杂度配置
    base_inference_time = {
        "lightweight": 0.02,     # 20ms
        "standard": 0.05,        # 50ms
        "high_accuracy": 0.15    # 150ms
    }
    
    # 模型加载时间
    load_time = {
        "lightweight": 0.5,
        "standard": 2.0,
        "high_accuracy": 5.0
    }
    
    # 核心方法
    - load_model() -> None                    # 异步加载模型
    - predict(features: np.ndarray) -> Dict   # 执行推理
    - get_performance_stats() -> Dict         # 获取性能统计
```

**预测输出结构** (行 70-89):
```python
{
    "predictions": [
        {
            "person_id": str,
            "confidence": float (0.5-0.95),
            "keypoints": List[17, 3],  # 17 关键点，每点 (x, y, conf)
            "bounding_box": {"x", "y", "width", "height"}
        }
    ],
    "inference_time_ms": float,
    "model_complexity": str,
    "batch_size": int
}
```

### 3.2 关键测试流程

#### 3.2.1 API 负载测试流程

```
┌─────────────────────────────────────────────────────────────┐
│  TestAPIThroughput.test_sustained_load_performance          │
├─────────────────────────────────────────────────────────────┤
│  1. 配置目标 RPS = 50，测试持续时间 = 3 秒                   │
│  2. 计算请求间隔 interval = 1.0 / 50 = 0.02s                │
│  3. 循环发送请求直到时间结束                                  │
│     while time.time() < end_time:                           │
│         await api_server.handle_request("/health")          │
│         await asyncio.sleep(interval)                       │
│  4. 收集性能统计                                             │
│     - actual_rps = stats["requests_per_second"]             │
│     - error_rate = stats["error_rate"]                      │
│     - avg_response_time = stats["avg_response_time_ms"]     │
│  5. 断言验证                                                 │
│     - assert actual_rps >= 50 * 0.8 (40 RPS)               │
│     - assert error_rate < 0.05                              │
│     - assert avg_response_time < 100ms                      │
└─────────────────────────────────────────────────────────────┘
```

#### 3.2.2 推理性能测试流程

```
┌─────────────────────────────────────────────────────────────┐
│  TestInferenceSpeed.test_batch_inference_performance        │
├─────────────────────────────────────────────────────────────┤
│  1. 定义测试 batch_sizes = [1, 4, 8, 16]                    │
│  2. 对每个 batch_size:                                      │
│     a. 生成随机特征数据: np.random.rand(batch_size, 64, 32) │
│     b. 记录开始时间                                          │
│     c. 执行推理: await model.predict(batch_features)        │
│     d. 记录结束时间                                          │
│     e. 计算指标:                                             │
│        - total_time_ms = (end - start) * 1000               │
│        - per_sample_time_ms = total_time_ms / batch_size    │
│        - throughput_fps = 1000 / per_sample_time_ms         │
│  3. 断言验证                                                 │
│     - 批量处理应该比单样本更高效                              │
│     - assert per_sample_time(1) > per_sample_time(4)        │
│     - assert per_sample_time(4) > per_sample_time(8)        │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 性能指标计算

#### 3.3.1 API 性能统计 (test_api_throughput.py:128-161)

```python
def get_performance_stats(self) -> Dict[str, Any]:
    return {
        "total_requests": self.request_count,
        "error_count": self.error_count,
        "error_rate": self.error_count / self.request_count,
        "avg_response_time_ms": statistics.mean(self.response_times),
        "median_response_time_ms": statistics.median(self.response_times),
        "p95_response_time_ms": np.percentile(self.response_times, 95),
        "p99_response_time_ms": np.percentile(self.response_times, 99),
        "max_concurrent_requests": self.max_concurrent,
        "requests_per_second": self._calculate_rps()
    }

def _calculate_rps(self) -> float:
    if len(self.request_timestamps) < 2:
        return 0
    duration = self.request_timestamps[-1] - self.request_timestamps[0]
    return len(self.request_timestamps) / max(duration, 0.001)
```

#### 3.3.2 推理性能统计 (test_inference_speed.py:91-105)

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

### 3.4 限流算法实现

```python
# test_api_throughput.py:42-54
async def handle_request(self, endpoint: str, ...) -> Dict[str, Any]:
    if self.rate_limit_enabled:
        # 计算最近 1 秒内的请求数
        recent_requests = [
            ts for ts in self.request_timestamps 
            if start_time - ts <= 1.0
        ]
        if len(recent_requests) > self.rate_limit_per_second:
            self.error_count += 1
            return {
                "status": 429,
                "error": "Rate limit exceeded",
                "response_time_ms": 1.0
            }
    # ... 正常处理
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件内部结构

```
v1/tests/performance/
├── test_api_throughput.py (649 lines)
│   ├── MockAPIServer (lines 19-176)
│   │   ├── __init__ (lines 22-31)
│   │   ├── handle_request (lines 33-81)
│   │   ├── _get_processing_time (lines 83-97)
│   │   ├── _generate_response (lines 99-126)
│   │   ├── get_performance_stats (lines 128-153)
│   │   ├── _calculate_rps (lines 155-161)
│   │   ├── enable_rate_limiting (lines 163-166)
│   │   └── reset_stats (lines 168-175)
│   ├── TestAPIThroughput (lines 178-321)
│   │   ├── test_single_request_performance (lines 186-202)
│   │   ├── test_concurrent_request_handling (lines 204-230)
│   │   ├── test_sustained_load_performance (lines 232-257)
│   │   ├── test_different_endpoint_performance (lines 259-292)
│   │   └── test_rate_limiting_behavior (lines 294-320)
│   ├── TestAPILoadTesting (lines 323-493)
│   │   ├── test_high_concurrency_load (lines 333-369)
│   │   ├── test_mixed_endpoint_load (lines 371-419)
│   │   ├── test_stress_testing (lines 421-459)
│   │   └── test_memory_usage_under_load (lines 461-493)
│   └── TestAPIPerformanceOptimization (lines 496-649)
│       ├── test_response_caching_effect (lines 499-540)
│       ├── test_connection_pooling_effect (lines 542-586)
│       └── test_request_batching_performance (lines 588-649)
│
└── test_inference_speed.py (507 lines)
    ├── MockPoseModel (lines 18-105)
    │   ├── __init__ (lines 21-33)
    │   ├── load_model (lines 35-45)
    │   ├── predict (lines 47-89)
    │   └── get_performance_stats (lines 91-104)
    ├── TestInferenceSpeed (lines 107-248)
    │   ├── test_single_inference_speed (lines 130-145)
    │   ├── test_model_complexity_comparison (lines 147-179)
    │   ├── test_batch_inference_performance (lines 181-215)
    │   └── test_sustained_inference_performance (lines 217-247)
    ├── TestInferenceOptimization (lines 250-333)
    │   ├── test_model_warmup_effect (lines 253-276)
    │   ├── test_concurrent_inference_performance (lines 278-305)
    │   └── test_memory_usage_during_inference (lines 307-332)
    ├── TestInferenceAccuracy (lines 335-405)
    │   ├── test_prediction_consistency (lines 338-361)
    │   ├── test_confidence_score_distribution (lines 363-383)
    │   └── test_keypoint_detection_quality (lines 385-405)
    ├── TestInferenceScaling (lines 408-472)
    │   ├── test_input_size_scaling (lines 411-445)
    │   └── test_throughput_under_load (lines 447-472)
    └── TestInferenceBenchmarks (lines 475-507)
        ├── test_benchmark_lightweight_model (lines 479-492)
        └── test_benchmark_batch_processing (lines 494-507)
```

### 4.2 被测试系统的关键代码路径

#### 4.2.1 API 层 (v1/src/api/main.py)

```python
# 请求处理时间记录 (lines 223-244)
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = asyncio.get_event_loop().time()
    response = await call_next(request)
    process_time = asyncio.get_event_loop().time() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

#### 4.2.2 Pose 服务层 (v1/src/services/pose_service.py)

```python
# CSI 数据处理 (lines 151-181)
async def process_csi_data(self, csi_data: np.ndarray, metadata: Dict) -> Dict:
    start_time = datetime.now()
    processed_csi = await self._process_csi(csi_data, metadata)
    poses = await self._estimate_poses(processed_csi, metadata)
    processing_time = (datetime.now() - start_time).total_seconds() * 1000
    return {
        "timestamp": start_time.isoformat(),
        "poses": poses,
        "processing_time_ms": processing_time,
        ...
    }

# 推理核心 (lines 234-275)
async def _estimate_poses(self, csi_data: np.ndarray, ...) -> List[Dict]:
    with torch.no_grad():
        visual_features = self.modality_translator(csi_tensor)
        pose_outputs = self.densepose_model(visual_features)
    return self._parse_pose_outputs(pose_outputs)
```

#### 4.2.3 DensePose 模型 (v1/src/models/densepose_head.py)

```python
# 前向传播 (lines 151-184)
def forward(self, x: torch.Tensor) -> Dict[str, torch.Tensor]:
    if self.use_fpn:
        x = self.fpn['level_2'](x)
    shared_features = self.shared_conv(x)
    segmentation_logits = self.segmentation_head(shared_features)
    uv_coordinates = self.uv_regression_head(shared_features)
    uv_coordinates = torch.sigmoid(uv_coordinates)
    return {
        'segmentation': segmentation_logits,
        'uv_coordinates': uv_coordinates
    }
```

#### 4.2.4 模态转换网络 (v1/src/models/modality_translation.py)

```python
# 编码器-解码器架构 (lines 69-145)
def _build_encoder(self) -> nn.ModuleList:
    for out_channels in self.hidden_channels:
        layer_block = nn.Sequential(
            nn.Conv2d(in_channels, out_channels, ...),
            self._get_normalization(out_channels),
            self._get_activation(),
            nn.Dropout2d(self.dropout_rate)
        )
        layers.append(layer_block)

def _build_decoder(self) -> nn.ModuleList:
    # 反向构建，使用 ConvTranspose2d 上采样
    for out_channels in reversed(self.hidden_channels[:-1]):
        layer_block = nn.Sequential(
            nn.ConvTranspose2d(in_channels, out_channels, 
                              kernel_size=self.kernel_size,
                              stride=2,  # 上采样
                              ...),
            ...
        )
```

---

## 5. 依赖与外部交互

### 5.1 测试文件依赖关系

```
test_api_throughput.py
├── pytest (测试框架)
├── asyncio (异步测试)
├── aiohttp (HTTP 客户端 - 虽然 Mock 中未直接使用，但保留在导入中)
├── numpy (数值计算，用于随机延迟)
├── statistics (统计计算)
└── json (JSON 处理)

test_inference_speed.py
├── pytest (测试框架)
├── pytest-asyncio (异步测试支持)
├── asyncio (异步 I/O)
├── numpy (数值计算，特征数据生成)
├── psutil (内存监控)
├── os (进程信息)
└── time (时间测量)
```

### 5.2 被测试系统依赖

```
v1/src/api/main.py
├── fastapi (Web 框架)
├── uvicorn (ASGI 服务器)
├── src.config.settings (配置管理)
├── src.api.routers.pose (Pose API 路由)
├── src.services.pose_service (姿态服务)
└── src.api.websocket.connection_manager (WebSocket 管理)

v1/src/services/pose_service.py
├── torch (PyTorch 深度学习)
├── numpy (数值计算)
├── src.models.densepose_head (DensePose 模型)
├── src.models.modality_translation (模态转换)
├── src.core.csi_processor (CSI 处理)
└── src.core.phase_sanitizer (相位清洗)

v1/src/models/densepose_head.py
├── torch
├── torch.nn
└── torch.nn.functional

v1/src/models/modality_translation.py
├── torch
├── torch.nn
└── torch.nn.functional
```

### 5.3 配置依赖

性能测试依赖的关键配置项 (v1/src/config/settings.py):

| 配置项 | 默认值 | 用途 |
|-------|-------|------|
| `pose_model_path` | None | 模型加载路径 |
| `pose_confidence_threshold` | 0.5 | 置信度阈值 |
| `pose_processing_batch_size` | 32 | 批处理大小 |
| `pose_max_persons` | 10 | 最大检测人数 |
| `mock_pose_data` | False | 是否使用模拟数据 |
| `csi_sampling_rate` | 1000 | CSI 采样率 |
| `csi_window_size` | 512 | 窗口大小 |
| `rate_limit_requests` | 100 | 限流请求数 |
| `rate_limit_window` | 3600 | 限流窗口(秒) |

---

## 6. 风险、边界与改进建议

### 6.1 当前实现的风险

#### 6.1.1 Mock 实现的局限性

| 风险点 | 描述 | 影响 |
|-------|------|------|
| 固定延迟模拟 | MockAPIServer 使用固定的处理时间范围 (0.8-1.2x) | 无法反映真实系统的长尾延迟 |
| 无真实网络开销 | 未模拟网络延迟、丢包、抖动 | 生产环境性能可能显著不同 |
| 简化模型推理 | MockPoseModel 使用 sleep 模拟推理 | 未考虑 GPU/CPU 差异、内存带宽限制 |
| 无资源竞争 | 测试在隔离环境运行 | 未考虑多服务共享资源的场景 |

#### 6.1.2 测试覆盖盲区

```
┌─────────────────────────────────────────────────────────────────┐
│  当前未覆盖的性能测试场景                                        │
├─────────────────────────────────────────────────────────────────┤
│  1. 真实硬件 CSI 数据流性能                                      │
│     - ESP32 数据采集速率                                         │
│     - 路由器 CSI 数据包丢失率                                    │
│     - USB/UART 传输带宽限制                                      │
│                                                                  │
│  2. 数据库性能                                                   │
│     - PostgreSQL/SQLite 写入吞吐量                               │
│     - 历史数据查询性能                                           │
│     - 数据保留策略执行性能                                       │
│                                                                  │
│  3. WebSocket 流性能                                             │
│     - 并发连接数限制                                             │
│     - 消息广播延迟                                               │
│     - 连接保活机制开销                                           │
│                                                                  │
│  4. 端到端延迟                                                   │
│     - CSI 采集 -> 姿态输出 完整链路延迟                          │
│     - 多路由器数据融合延迟                                       │
│     - 多区域协同处理延迟                                         │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 边界条件

#### 6.2.1 API 吞吐量边界

| 边界条件 | 当前测试值 | 预期系统极限 | 风险等级 |
|---------|-----------|-------------|---------|
| 并发连接数 | 200 | 1000+ | 中 |
| 单端点 RPS | 100 | 500+ | 低 |
| 响应时间 P99 | < 1000ms | < 500ms | 中 |
| 内存增长 | < 100MB | 视负载而定 | 高 |

#### 6.2.2 推理性能边界

| 边界条件 | 当前测试值 | 预期系统极限 | 风险等级 |
|---------|-----------|-------------|---------|
| Batch Size | 16 | 64+ | 低 |
| 输入尺寸 | 256x128 | 512x512 | 中 |
| 并发模型实例 | 3 | 视 GPU 显存 | 高 |
| 持续推理时间 | 5 秒 | 24 小时 | 高 |

### 6.3 改进建议

#### 6.3.1 短期改进 (1-2 周)

1. **添加真实 API 客户端测试**
   ```python
   # 建议添加 test_api_integration_performance.py
   class RealAPIPerformanceTest:
       """使用真实 HTTP 客户端的集成性能测试"""
       
       async def test_with_httpx_client(self):
           """使用 httpx 进行真实 HTTP 性能测试"""
           import httpx
           async with httpx.AsyncClient() as client:
               # 真实网络请求测试
               ...
   ```

2. **添加 GPU 性能监控**
   ```python
   # 在 test_inference_speed.py 中添加
   def test_gpu_utilization(self):
       """测试 GPU 利用率"""
       if torch.cuda.is_available():
           torch.cuda.reset_peak_memory_stats()
           # 执行推理
           memory_allocated = torch.cuda.max_memory_allocated()
           assert memory_allocated < GPU_MEMORY_LIMIT
   ```

3. **扩展压力测试持续时间**
   ```python
   # 当前 5 秒 -> 建议 5 分钟
   duration_seconds = 300  # 5 分钟持续负载
   ```

#### 6.3.2 中期改进 (1 个月)

1. **引入 Locust 负载测试框架**
   ```python
   # locustfile.py
   from locust import HttpUser, task, between
   
   class PoseAPIUser(HttpUser):
       wait_time = between(1, 5)
       
       @task(3)
       def get_pose(self):
           self.client.post("/api/v1/pose/detect", json={...})
       
       @task(1)
       def health_check(self):
           self.client.get("/health")
   ```

2. **添加端到端延迟测试**
   ```python
   # test_e2e_latency.py
   class TestEndToEndLatency:
       """测试 CSI 采集到姿态输出的完整链路延迟"""
       
       async def test_full_pipeline_latency(self):
           """完整链路延迟应 < 200ms"""
           csi_data = generate_realistic_csi()
           start = time.time()
           result = await pose_service.process_csi_data(csi_data, {})
           latency = (time.time() - start) * 1000
           assert latency < 200
   ```

3. **添加内存泄漏检测**
   ```python
   # 使用 tracemalloc 或 memory_profiler
   import tracemalloc
   
   def test_no_memory_leak(self):
       tracemalloc.start()
       initial = tracemalloc.take_snapshot()
       
       # 执行 1000 次推理
       for _ in range(1000):
           await model.predict(features)
       
       current = tracemalloc.take_snapshot()
       diff = current.compare_to(initial, 'lineno')
       # 验证无显著内存增长
   ```

#### 6.3.3 长期改进 (3 个月)

1. **建立性能基准 CI/CD 流程**
   ```yaml
   # .github/workflows/performance.yml
   name: Performance Benchmarks
   on: [push, pull_request]
   jobs:
     benchmark:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v3
         - name: Run benchmarks
           run: pytest v1/tests/performance/ --benchmark-only
         - name: Compare with baseline
           run: |
             # 与基准性能对比，退化 > 10% 则失败
             python scripts/compare_benchmark.py
   ```

2. **建立性能监控 Dashboard**
   - 集成 Prometheus + Grafana
   - 实时展示 API RPS、延迟分布
   - 推理吞吐量、GPU 利用率监控

3. **添加混沌测试**
   ```python
   # 模拟网络分区、服务故障
   class TestChaosPerformance:
       def test_with_network_partition(self):
           """测试网络分区下的性能降级"""
           ...
       
       def test_with_service_degradation(self):
           """测试服务降级场景"""
           ...
   ```

### 6.4 测试命名规范问题

当前测试方法名包含 `_should_fail_initially` 后缀，这是 TDD (测试驱动开发) 过程中的临时命名，建议：

```python
# 当前命名 (TDD 临时)
async def test_single_inference_speed_should_fail_initially(self, ...):

# 建议改为 (生产就绪)
async def test_single_inference_speed_meets_sla(self, ...):
# 或
async def test_single_inference_speed_under_100ms(self, ...):
```

---

## 7. 附录

### 7.1 性能测试执行命令

```bash
# 运行所有性能测试
cd /home/sansha/Github/RuView/v1
pytest tests/performance/ -v

# 运行特定测试类
pytest tests/performance/test_api_throughput.py::TestAPIThroughput -v
pytest tests/performance/test_inference_speed.py::TestInferenceSpeed -v

# 运行基准测试 (带 benchmark 标记)
pytest tests/performance/ -m benchmark -v

# 生成性能报告
pytest tests/performance/ --benchmark-json=benchmark_report.json
```

### 7.2 关键性能指标汇总

| 指标 | 目标值 | 当前测试验证 |
|-----|-------|-------------|
| API 单请求响应时间 | < 50ms | ✓ |
| API 并发 10 请求 | < 200ms | ✓ |
| API 持续 RPS | ≥ 40 | ✓ |
| API P95 响应时间 | < 100ms | ✓ |
| 推理单次延迟 | < 100ms | ✓ |
| 推理吞吐量 | > 10 FPS | ✓ |
| 轻量模型推理 | < 50ms | ✓ |
| 批量 8 推理 | < 200ms | ✓ |
| 内存增长 | < 100MB | ✓ |

---

*文档生成时间: 2026-04-05*
*研究范围: v1/tests/performance/*
*相关代码: v1/src/api/, v1/src/services/, v1/src/models/, v1/src/core/*
