# v1/tests/performance 性能测试目录研究文档

> 研究范围：v1/tests/performance 目录及其上下文依赖
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/performance/` 是 WiFi-DensePose 项目的**性能测试与基准测试模块**，专注于验证系统在以下维度的性能表现：

- **API 吞吐量测试**：REST API 在高并发负载下的响应能力和稳定性
- **推理速度测试**：ML 模型（DensePose）的推理延迟、吞吐量和资源消耗

### 1.2 测试场景

| 场景类别 | 具体场景 | 目标指标 |
|---------|---------|---------|
| API 负载测试 | 单请求性能、并发请求处理、持续负载 | 响应时间 < 100ms, RPS > 100 |
| API 压力测试 | 高并发用户会话、混合端点负载、渐进式负载 | 错误率 < 5%, 优雅降级 |
| 模型推理测试 | 单帧推理、批量推理、持续推理 | 延迟 < 50ms, 吞吐 > 10 FPS |
| 资源监控 | 内存使用、CPU 占用、连接池效率 | 内存增长 < 100MB |

### 1.3 职责边界

- **不负责**功能正确性验证（由 unit/integration 测试覆盖）
- **不负责**端到端流程验证（由 e2e 测试覆盖）
- **专注**性能指标量化和瓶颈识别

---

## 2. 功能点目的

### 2.1 test_api_throughput.py

**目的**：验证 API 层在不同负载条件下的性能表现和限流行为。

**核心功能点**：

| 功能点 | 测试目标 | 预期行为 |
|-------|---------|---------|
| `MockAPIServer` | 模拟 API 服务器行为 | 提供可控的延迟、错误率、限流模拟 |
| `TestAPIThroughput` | 基础吞吐量测试 | 单请求 < 50ms, 并发 10 请求 < 200ms |
| `TestAPILoadTesting` | 高负载场景测试 | 50 并发用户, 混合端点负载 |
| `TestAPIPerformanceOptimization` | 优化技术验证 | 缓存、连接池、批量请求效果 |

**MockAPIServer 核心能力**：
- 端点特定的处理时间模拟（/health: 1ms, /pose/detect: 50ms）
- 滑动窗口限流实现（requests_per_second 配置）
- 性能统计收集（P95/P99 延迟、RPS、错误率）

### 2.2 test_inference_speed.py

**目的**：验证 DensePose 模型推理管道的性能特征和优化效果。

**核心功能点**：

| 功能点 | 测试目标 | 预期指标 |
|-------|---------|---------|
| `MockPoseModel` | 模拟姿态估计模型 | 轻量/标准/高精度三档复杂度 |
| `TestInferenceSpeed` | 推理速度基准测试 | 单帧 < 100ms, 批量效率递增 |
| `TestInferenceOptimization` | 优化技术验证 | Warmup 效果、并发推理、内存稳定 |
| `TestInferenceAccuracy` | 输出质量验证 | 置信度分布、关键点一致性 |
| `TestInferenceScaling` | 规模扩展测试 | 输入尺寸扩展、持续负载吞吐 |

**MockPoseModel 核心能力**：
- 三档模型复杂度（lightweight: 20ms, standard: 50ms, high_accuracy: 150ms）
- 批量推理支持（batch_size 影响延迟计算）
- 模拟 GPU/CPU 推理延迟（asyncio.sleep 模拟）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 API 吞吐量测试流程

```
┌─────────────────────────────────────────────────────────────┐
│                    TestAPIThroughput                        │
├─────────────────────────────────────────────────────────────┤
│  1. 初始化 MockAPIServer                                    │
│     - 配置端点处理时间映射表                                │
│     - 初始化限流器（可选）                                  │
│                                                             │
│  2. 执行测试场景                                            │
│     a) 单请求性能测试                                       │
│        - 发送单个请求，测量端到端延迟                       │
│        - 验证响应时间 < 50ms                                │
│                                                             │
│     b) 并发请求测试                                         │
│        - 创建 N 个并发 asyncio.Task                         │
│        - 使用 asyncio.gather() 并行执行                     │
│        - 验证总完成时间 < 200ms                             │
│                                                             │
│     c) 持续负载测试                                         │
│        - 以目标 RPS 持续发送请求（如 50 RPS）               │
│        - 持续 3 秒，验证实际 RPS >= 目标 * 0.8              │
│                                                             │
│  3. 收集性能统计                                            │
│     - 计算平均/中位数/P95/P99 延迟                          │
│     - 计算实际 RPS                                          │
│     - 计算错误率                                            │
└─────────────────────────────────────────────────────────────┘
```

#### 3.1.2 推理速度测试流程

```
┌─────────────────────────────────────────────────────────────┐
│                   TestInferenceSpeed                        │
├─────────────────────────────────────────────────────────────┤
│  1. 初始化 MockPoseModel                                    │
│     - 选择模型复杂度（lightweight/standard/high_accuracy）  │
│     - 加载模型（模拟加载时间）                              │
│                                                             │
│  2. 执行推理测试                                            │
│     a) 单帧推理                                             │
│        - 生成随机特征输入 (64x32)                           │
│        - 测量推理延迟                                       │
│                                                             │
│     b) 批量推理                                             │
│        - 测试 batch_size = [1, 4, 8, 16]                    │
│        - 验证每样本延迟随 batch 增大而降低                  │
│                                                             │
│     c) 持续推理                                             │
│        - 连续执行 50 次推理                                 │
│        - 验证平均延迟 < 100ms，标准差 < 20ms                │
│                                                             │
│  3. 收集性能统计                                            │
│     - 总推理次数、总时间                                    │
│     - 平均延迟、吞吐 FPS                                    │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 数据结构

#### 3.2.1 MockAPIServer 状态结构

```python
class MockAPIServer:
    # 请求统计
    request_count: int              # 总请求数
    response_times: List[float]     # 响应时间列表（ms）
    error_count: int                # 错误计数
    concurrent_requests: int        # 当前并发数
    max_concurrent: int             # 最大并发数
    
    # 限流状态
    rate_limit_enabled: bool
    rate_limit_per_second: int
    request_timestamps: List[float] # 用于滑动窗口限流
    
    # 端点处理时间配置（毫秒）
    processing_times = {
        "/health": 1,
        "/pose/detect": 50,
        "/pose/stream": 20,
        "/auth/login": 10,
        "/auth/refresh": 5,
        "/config": 3
    }
```

#### 3.2.2 MockPoseModel 状态结构

```python
class MockPoseModel:
    # 模型配置
    model_complexity: str           # lightweight/standard/high_accuracy
    base_inference_time: float      # 基础推理时间（秒）
    batch_size: int = 1
    
    # 运行时统计
    inference_count: int
    total_inference_time: float
    
    # 复杂度-延迟映射
    complexity_latency = {
        "lightweight": 0.02,        # 20ms
        "standard": 0.05,           # 50ms
        "high_accuracy": 0.15       # 150ms
    }
    
    # 输出结构
    prediction_output = {
        "predictions": List[{
            "person_id": str,
            "confidence": float,
            "keypoints": List[List[float]],  # 17 x 3 (x, y, conf)
            "bounding_box": Dict[str, float]
        }],
        "inference_time_ms": float,
        "model_complexity": str,
        "batch_size": int
    }
```

### 3.3 协议与命令

#### 3.3.1 测试执行命令

```bash
# 执行所有性能测试
cd /home/sansha/Github/RuView/v1
python -m pytest tests/performance/ -v

# 执行特定测试文件
python -m pytest tests/performance/test_api_throughput.py -v
python -m pytest tests/performance/test_inference_speed.py -v

# 执行带基准标记的测试
python -m pytest tests/performance/ -m benchmark -v

# 生成性能报告
python -m pytest tests/performance/ --benchmark-json=perf_report.json
```

#### 3.3.2 pytest 标记使用

```python
# test_inference_speed.py 中使用的标记
@pytest.mark.benchmark
class TestInferenceBenchmarks:
    """Benchmark tests for inference performance."""
    ...

# 运行时可按标记筛选
# pytest -m benchmark 只运行基准测试
```

---

## 4. 关键代码路径与文件引用

### 4.1 被测系统关键路径

| 被测组件 | 实现文件 | 关键类/函数 |
|---------|---------|------------|
| API 服务 | `v1/src/api/main.py` | `FastAPI app`, `lifespan` |
| Pose 路由 | `v1/src/api/routers/pose.py` | `PoseEstimationRequest`, `get_current_pose_estimation` |
| Pose 服务 | `v1/src/services/pose_service.py` | `PoseService`, `estimate_poses`, `process_csi_data` |
| 限流中间件 | `v1/src/api/middleware/rate_limit.py` | `RateLimitMiddleware`, `_check_rate_limits` |
| 流服务 | `v1/src/services/stream_service.py` | `StreamService`, `broadcast_pose_data` |
| DensePose 模型 | `v1/src/models/densepose_head.py` | `DensePoseHead`, `forward` |
| 模态转换网络 | `v1/src/models/modality_translation.py` | `ModalityTranslationNetwork` |
| CSI 处理器 | `v1/src/core/csi_processor.py` | `CSIProcessor`, `process_csi_data` |
| 相位清理器 | `v1/src/core/phase_sanitizer.py` | `PhaseSanitizer`, `sanitize_phase` |

### 4.2 测试依赖路径

| 依赖类型 | 文件路径 | 用途 |
|---------|---------|------|
| API 客户端 | `v1/tests/fixtures/api_client.py` | `MockAPIClient`, `MockWebSocketClient` |
| 集成测试 | `v1/tests/integration/test_pose_pipeline.py` | 端到端管道验证 |
| 集成测试 | `v1/tests/integration/test_inference_pipeline.py` | 推理管道验证 |
| 集成测试 | `v1/tests/integration/test_rate_limiting.py` | 限流功能验证 |
| 集成测试 | `v1/tests/integration/test_api_endpoints.py` | API 端点验证 |
| 配置 | `v1/src/config/settings.py` | `Settings`, `get_settings` |

### 4.3 关键代码引用

**API 限流配置**（`v1/src/api/middleware/rate_limit.py:32-57`）：
```python
self.rate_limits = {
    "anonymous": {
        "requests": self.settings.rate_limit_requests,      # 100
        "window": self.settings.rate_limit_window,          # 3600s
        "burst": 10
    },
    "authenticated": {
        "requests": self.settings.rate_limit_authenticated_requests,  # 1000
        "window": self.settings.rate_limit_window,
        "burst": 50
    },
    "admin": {
        "requests": 10000,
        "window": self.settings.rate_limit_window,
        "burst": 100
    }
}
```

**Pose 服务推理流程**（`v1/src/services/pose_service.py:234-275`）：
```python
async def _estimate_poses(self, csi_data: np.ndarray, metadata: Dict[str, Any]) -> List[Dict[str, Any]]:
    # Convert CSI data to tensor
    csi_tensor = torch.from_numpy(csi_data).float()
    
    # Translate modality (CSI to visual-like features)
    with torch.no_grad():
        visual_features = self.modality_translator(csi_tensor)
        pose_outputs = self.densepose_model(visual_features)
    
    # Parse and filter results
    poses = self._parse_pose_outputs(pose_outputs)
    filtered_poses = [p for p in poses if p.get("confidence", 0.0) >= threshold]
    return filtered_poses
```

**CSI 处理配置**（`v1/src/core/csi_processor.py:68-88`）：
```python
csi_config = {
    'buffer_size': self.settings.csi_buffer_size,           # 1000
    'sampling_rate': self.settings.csi_sampling_rate,       # 1000
    'window_size': self.settings.csi_window_size,           # 512
    'overlap': self.settings.csi_overlap,                   # 0.5
    'noise_threshold': self.settings.csi_noise_threshold,   # 0.1
    'human_detection_threshold': self.settings.csi_human_detection_threshold,  # 0.8
    'smoothing_factor': self.settings.csi_smoothing_factor, # 0.9
    'max_history_size': self.settings.csi_max_history_size, # 500
    'num_subcarriers': 56,
    'num_antennas': 3
}
```

---

## 5. 依赖与外部交互

### 5.1 测试框架依赖

| 依赖包 | 版本要求 | 用途 |
|-------|---------|------|
| pytest | >=7.0 | 测试框架基础 |
| pytest-asyncio | >=0.21 | 异步测试支持 |
| pytest-benchmark | >=4.0 | 基准测试（可选） |
| aiohttp | >=3.8 | HTTP 客户端模拟 |
| numpy | >=1.24 | 数值计算、数据生成 |
| psutil | >=5.9 | 内存/CPU 监控 |

### 5.2 被测系统依赖

| 依赖类型 | 组件 | 交互方式 |
|---------|------|---------|
| Web 框架 | FastAPI | 路由、中间件、依赖注入 |
| 模型框架 | PyTorch | 模型推理、张量操作 |
| 数据处理 | NumPy/SciPy | CSI 数据处理、FFT |
| 配置管理 | Pydantic Settings | 环境配置、验证 |

### 5.3 外部服务依赖（测试时模拟）

| 服务 | 模拟方式 | 说明 |
|-----|---------|------|
| 数据库 | SQLite in-memory | `get_test_settings()` 配置 |
| Redis | 禁用/模拟 | `redis_enabled=False` |
| 硬件设备 | MockHardwareService | CSI 数据模拟生成 |
| 模型权重 | 随机初始化 | 不加载真实权重 |

### 5.4 调用关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                     Performance Tests                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────┐      ┌─────────────────────┐          │
│  │ test_api_throughput │      │ test_inference_speed│          │
│  └──────────┬──────────┘      └──────────┬──────────┘          │
│             │                            │                     │
│             ▼                            ▼                     │
│  ┌─────────────────────┐      ┌─────────────────────┐          │
│  │   MockAPIServer     │      │   MockPoseModel     │          │
│  │  - 限流模拟         │      │  - 复杂度模拟       │          │
│  │  - 延迟模拟         │      │  - 批量推理         │          │
│  │  - 统计收集         │      │  - 统计收集         │          │
│  └──────────┬──────────┘      └──────────┬──────────┘          │
│             │                            │                     │
│             └────────────┬───────────────┘                     │
│                          │                                     │
│                          ▼                                     │
│  ┌─────────────────────────────────────────────────────┐      │
│  │              被测系统（SUT）                         │      │
│  ├─────────────────────────────────────────────────────┤      │
│  │  v1/src/api/main.py          - FastAPI 应用         │      │
│  │  v1/src/api/routers/pose.py  - Pose 路由            │      │
│  │  v1/src/services/pose_service.py - 业务逻辑         │      │
│  │  v1/src/models/densepose_head.py - 模型推理         │      │
│  │  v1/src/core/csi_processor.py - CSI 处理            │      │
│  └─────────────────────────────────────────────────────┘      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险类别 | 具体风险 | 影响程度 | 缓解措施 |
|---------|---------|---------|---------|
| 模拟偏差 | Mock 模型延迟为固定值，未考虑真实 GPU 波动 | 中 | 增加随机抖动模拟 |
| 环境差异 | 测试在 CPU 环境运行，与生产 GPU 环境差异大 | 高 | 增加 GPU 环境 CI 测试 |
| 数据缺失 | 未测试真实 CSI 数据吞吐量 | 中 | 添加真实数据回放测试 |
| 并发模型 | asyncio 并发与真实多线程/多进程差异 | 中 | 增加多 worker 测试 |
| 内存泄漏 | 仅简单检查内存增长，未深度分析 | 低 | 集成 memory_profiler |

### 6.2 边界条件

| 边界类型 | 当前边界 | 说明 |
|---------|---------|------|
| 并发上限 | 200 并发请求 | test_stress_testing 中定义 |
| 批量上限 | batch_size=16 | 受显存限制 |
| 限流阈值 | 100 req/hour (anonymous) | 可配置 |
| 内存阈值 | 100MB 增长上限 | 持续负载测试 |
| 延迟阈值 | 50ms (单请求) | 理想目标，实际可能更高 |

### 6.3 改进建议

#### 6.3.1 测试覆盖增强

```python
# 建议添加的测试场景

# 1. 真实模型推理测试（非 Mock）
class TestRealModelInference:
    """使用真实模型权重进行推理测试"""
    @pytest.mark.skipif(not os.getenv("MODEL_PATH"), reason="Model not available")
    async def test_real_model_latency(self):
        ...

# 2. 长时稳定性测试
class TestLongTermStability:
    """24小时持续运行测试"""
    async def test_24h_stability(self):
        # 持续运行并监控内存泄漏、性能衰减
        ...

# 3. 故障恢复性能测试
class TestRecoveryPerformance:
    """测试服务故障恢复后的性能"""
    async def test_recovery_time(self):
        # 模拟服务中断，测量恢复时间
        ...
```

#### 6.3.2 监控指标增强

| 建议指标 | 当前状态 | 优先级 |
|---------|---------|-------|
| GPU 利用率 | 未监控 | 高 |
| 显存占用 | 未监控 | 高 |
| 推理队列深度 | 未监控 | 中 |
| 端到端延迟分布 | 基础 P95/P99 | 中 |
| 冷热启动时间对比 | 已覆盖 | - |

#### 6.3.3 性能优化建议

基于代码分析，以下组件存在优化空间：

1. **CSIProcessor** (`v1/src/core/csi_processor.py`):
   - `_extract_doppler_features` 使用缓存优化，但 FFT 计算仍可并行化
   - 建议添加 `numba` JIT 编译加速关键路径

2. **PoseService** (`v1/src/services/pose_service.py`):
   - `_estimate_poses` 中的 `torch.no_grad()` 上下文已正确使用
   - 建议添加模型量化（INT8）测试分支

3. **RateLimitMiddleware** (`v1/src/api/middleware/rate_limit.py`):
   - 当前使用内存存储，生产环境应使用 Redis
   - 建议添加分布式限流测试

#### 6.3.4 CI/CD 集成建议

```yaml
# .github/workflows/performance.yml 建议配置
name: Performance Tests

on:
  schedule:
    - cron: '0 2 * * *'  # 每日凌晨 2 点运行
  workflow_dispatch:

jobs:
  performance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run API Throughput Tests
        run: |
          pytest tests/performance/test_api_throughput.py -v \
            --benchmark-json=api_perf.json
      
      - name: Run Inference Speed Tests
        run: |
          pytest tests/performance/test_inference_speed.py -v \
            --benchmark-json=inference_perf.json
      
      - name: Compare with Baseline
        run: |
          python scripts/compare_perf.py \
            --baseline benchmark_baseline.json \
            --current api_perf.json \
            --threshold 10%  # 10% 退化即告警
```

---

## 7. 附录

### 7.1 文件清单

| 文件路径 | 行数 | 说明 |
|---------|------|------|
| `v1/tests/performance/test_api_throughput.py` | 649 | API 吞吐量测试 |
| `v1/tests/performance/test_inference_speed.py` | 507 | 推理速度测试 |

### 7.2 关键配置参数

```python
# 性能测试相关配置（v1/src/config/settings.py）

# 限流配置
RATE_LIMIT_REQUESTS = 100
RATE_LIMIT_AUTHENTICATED_REQUESTS = 1000
RATE_LIMIT_WINDOW = 3600

# CSI 处理配置
CSI_SAMPLING_RATE = 1000
CSI_WINDOW_SIZE = 512
CSI_OVERLAP = 0.5
CSI_BUFFER_SIZE = 1000

# Pose 处理配置
POSE_CONFIDENCE_THRESHOLD = 0.5
POSE_PROCESSING_BATCH_SIZE = 32
POSE_MAX_PERSONS = 10

# 流配置
STREAM_FPS = 30
STREAM_BUFFER_SIZE = 100
```

### 7.3 参考文档

- 测试 fixtures: `v1/tests/fixtures/api_client.py`
- 集成测试: `v1/tests/integration/test_pose_pipeline.py`
- 集成测试: `v1/tests/integration/test_inference_pipeline.py`
- 集成测试: `v1/tests/integration/test_rate_limiting.py`
