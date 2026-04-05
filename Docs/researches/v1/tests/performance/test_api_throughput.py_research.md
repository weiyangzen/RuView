# 研究文档: test_api_throughput.py

## 场景与职责

`test_api_throughput.py` 是 WiFi-DensePose 项目的 API 性能测试模块，专注于测试 API 在各种负载条件下的吞吐量和性能表现。该测试文件属于性能测试套件的核心组成部分，主要目标是：

1. **验证 API 在高并发场景下的稳定性** - 确保系统能够处理大量并发请求而不崩溃
2. **测量 API 响应时间和吞吐量** - 建立性能基线，识别性能瓶颈
3. **测试限流机制** - 验证 API 的速率限制功能是否按预期工作
4. **评估内存使用** - 确保长时间运行不会导致内存泄漏

该测试文件位于 `v1/tests/performance/` 目录，与 `test_inference_speed.py` 共同构成完整的性能测试体系。

## 功能点目的

### 1. MockAPIServer - 模拟 API 服务器

**目的**: 提供一个可控的模拟 API 服务器，用于在没有真实后端的情况下进行性能测试。

**核心功能**:
- 模拟多个 API 端点的处理时间 (`/health`, `/pose/detect`, `/auth/login`, `/config` 等)
- 实现基于滑动窗口的速率限制机制
- 收集详细的性能统计信息（响应时间、错误率、并发数等）
- 支持可变处理时间（通过 numpy 随机分布模拟真实场景）

### 2. TestAPIThroughput - 基础吞吐量测试

**目的**: 测试 API 在基础负载条件下的性能表现。

**测试场景**:
- 单请求性能测试 (`test_single_request_performance_should_fail_initially`)
- 并发请求处理 (`test_concurrent_request_handling_should_fail_initially`)
- 持续负载性能 (`test_sustained_load_performance_should_fail_initially`)
- 不同端点性能对比 (`test_different_endpoint_performance_should_fail_initially`)
- 限流行为验证 (`test_rate_limiting_behavior_should_fail_initially`)

### 3. TestAPILoadTesting - 重载测试

**目的**: 模拟生产环境中的高负载场景，测试系统的极限性能。

**测试场景**:
- 高并发负载测试 (`test_high_concurrency_load_should_fail_initially`) - 50 并发用户，每用户 5 个请求
- 混合端点负载 (`test_mixed_endpoint_load_should_fail_initially`) - 模拟真实使用模式（40% 健康检查、30% 姿态检测等）
- 压力测试 (`test_stress_testing_should_fail_initially`) - 逐步增加负载至 200 并发请求
- 内存使用监控 (`test_memory_usage_under_load_should_fail_initially`) - 使用 psutil 监控内存增长

### 4. TestAPIPerformanceOptimization - 性能优化测试

**目的**: 验证各种性能优化技术的效果。

**测试场景**:
- 响应缓存效果 (`test_response_caching_effect_should_fail_initially`)
- 连接池效果 (`test_connection_pooling_effect_should_fail_initially`)
- 请求批处理性能 (`test_request_batching_performance_should_fail_initially`)

## 具体技术实现

### 关键数据结构

```python
# MockAPIServer 核心状态
class MockAPIServer:
    request_count: int              # 总请求计数
    response_times: List[float]     # 响应时间记录列表
    error_count: int                # 错误计数
    concurrent_requests: int        # 当前并发请求数
    max_concurrent: int             # 最大并发数记录
    rate_limit_enabled: bool        # 是否启用限流
    rate_limit_per_second: int      # 每秒请求限制
    request_timestamps: List[float] # 请求时间戳（用于 RPS 计算）

# 性能统计返回格式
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
```

### 关键流程

#### 1. 速率限制算法（滑动窗口）

```python
# 伪代码表示实际实现逻辑
if rate_limit_enabled:
    recent_requests = [
        ts for ts in request_timestamps 
        if current_time - ts <= 1.0  # 1秒窗口
    ]
    if len(recent_requests) > rate_limit_per_second:
        return {"status": 429, "error": "Rate limit exceeded"}
```

#### 2. 性能统计计算

```python
# RPS 计算
def _calculate_rps() -> float:
    if len(request_timestamps) < 2:
        return 0
    duration = request_timestamps[-1] - request_timestamps[0]
    return len(request_timestamps) / max(duration, 0.001)

# 百分位数计算（使用 numpy）
p95_response_time_ms = np.percentile(response_times, 95)
p99_response_time_ms = np.percentile(response_times, 99)
```

#### 3. 混合负载模拟

```python
# 端点分布配置
endpoint_mix = [
    ("/health", 0.4),      # 40% 健康检查
    ("/pose/detect", 0.3), # 30% 姿态检测
    ("/auth/login", 0.1),  # 10% 认证
    ("/config", 0.2)       # 20% 配置
]

# 基于概率的端点选择
rand = np.random.random()
cumulative = 0
for endpoint, probability in endpoint_mix:
    cumulative += probability
    if rand <= cumulative:
        # 选择该端点
        break
```

### 依赖库

| 库 | 用途 |
|---|---|
| `pytest` | 测试框架 |
| `pytest-asyncio` | 异步测试支持 |
| `aiohttp` | 异步 HTTP 客户端（虽然测试中主要使用 Mock） |
| `numpy` | 数值计算、随机分布、百分位数计算 |
| `statistics` | 标准统计函数（mean, median） |
| `psutil` | 系统资源监控（内存使用） |

## 关键代码路径与文件引用

### 测试目标文件

| 被测文件 | 路径 | 说明 |
|---------|------|------|
| API Main | `v1/src/api/main.py` | FastAPI 应用主入口，包含中间件和路由配置 |
| Rate Limit Middleware | `v1/src/api/middleware/rate_limit.py` | 实际限流中间件实现 |
| Health Router | `v1/src/api/routers/health.py` | 健康检查端点 |
| Pose Router | `v1/src/api/routers/pose.py` | 姿态检测端点 |

### 相关测试基础设施

| 文件 | 路径 | 说明 |
|-----|------|------|
| API Client Fixture | `v1/tests/fixtures/api_client.py` | Mock API 客户端，提供 `MockAPIClient` 类 |
| Settings | `v1/src/config/settings.py` | 应用配置，包含限流参数 |

### 代码引用关系

```
test_api_throughput.py
    ├── MockAPIServer (本地实现)
    │   ├── _get_processing_time() - 端点处理时间映射
    │   ├── _generate_response() - 响应生成
    │   └── get_performance_stats() - 统计计算
    ├── TestAPIThroughput
    │   ├── test_single_request_performance_should_fail_initially
    │   ├── test_concurrent_request_handling_should_fail_initially
    │   ├── test_sustained_load_performance_should_fail_initially
    │   ├── test_different_endpoint_performance_should_fail_initially
    │   └── test_rate_limiting_behavior_should_fail_initially
    ├── TestAPILoadTesting
    │   ├── test_high_concurrency_load_should_fail_initially
    │   ├── test_mixed_endpoint_load_should_fail_initially
    │   ├── test_stress_testing_should_fail_initially
    │   └── test_memory_usage_under_load_should_fail_initially
    └── TestAPIPerformanceOptimization
        ├── test_response_caching_effect_should_fail_initially
        ├── test_connection_pooling_effect_should_fail_initially
        └── test_request_batching_performance_should_fail_initially
```

## 依赖与外部交互

### 内部依赖

1. **FastAPI 应用结构** (`v1/src/api/`)
   - 测试模拟的端点路径与实际 API 路由保持一致
   - `/health`, `/pose/detect`, `/auth/login`, `/config` 等

2. **限流中间件** (`v1/src/api/middleware/rate_limit.py`)
   - 实际生产环境使用滑动窗口算法
   - 支持路径特定限流、用户类型限流（anonymous/authenticated/admin）
   - 测试中的 `MockAPIServer` 模拟了类似的限流逻辑

3. **配置系统** (`v1/src/config/settings.py`)
   - `rate_limit_requests`: 默认 100 请求/窗口
   - `rate_limit_window`: 默认 3600 秒
   - `rate_limit_authenticated_requests`: 认证用户 1000 请求/窗口

### 外部依赖

1. **psutil** - 系统资源监控
   - 用于 `test_memory_usage_under_load_should_fail_initially`
   - 监控进程内存使用：`process.memory_info().rss`

2. **numpy** - 数值计算
   - 随机分布：`np.random.uniform(0.8, 1.2)` 用于模拟处理时间方差
   - 百分位数计算：`np.percentile(response_times, 95)`

3. **pytest-asyncio** - 异步测试
   - 所有测试方法使用 `@pytest.mark.asyncio` 装饰器
   - 使用 `asyncio.create_task()` 和 `asyncio.gather()` 实现并发

### 数据流

```
测试用例 → MockAPIServer.handle_request() → 
    ├── 限流检查 → 可能返回 429
    ├── 处理时间模拟 → asyncio.sleep()
    └── 响应生成 → _generate_response()
        
性能统计 ← get_performance_stats() ← 
    ├── response_times 列表
    ├── request_timestamps 列表
    └── error_count 计数
```

## 风险、边界与改进建议

### 当前风险

1. **测试名称误导性**
   - 所有测试方法名包含 `should_fail_initially`，这是 TDD 风格的占位符
   - 实际测试逻辑是验证性能指标，但命名暗示测试会失败
   - **风险**: 新开发者可能误解测试意图

2. **Mock 与真实实现差异**
   - `MockAPIServer` 的处理时间是硬编码的模拟值
   - 真实 API 的处理时间受多种因素影响（模型复杂度、硬件性能等）
   - **风险**: 测试通过不代表生产环境性能达标

3. **内存测试局限性**
   - `test_memory_usage_under_load_should_fail_initially` 使用 psutil 监控整个进程
   - 无法精确定位内存泄漏源
   - **风险**: 可能漏检特定模块的内存问题

4. **并发测试非确定性**
   - 使用 `asyncio.gather()` 的并发执行顺序不确定
   - 测试断言使用宽松阈值（如 `< 200ms`）来容忍方差
   - **风险**: 在慢速 CI 环境可能出现 flaky test

### 边界条件

1. **速率限制边界**
   - 测试验证 10 req/s 的限流，发送 20 个并发请求
   - 边界: 正好在阈值上的请求处理可能存在竞态条件

2. **内存增长边界**
   - 断言内存增长 `< 100MB`（5 秒持续负载）
   - 边界: 不同 Python 版本/平台的内存管理机制差异

3. **并发数边界**
   - 压力测试最高到 200 并发请求
   - 边界: 超过此数量可能触发系统级限制（文件描述符、线程池等）

### 改进建议

1. **测试命名规范化**
   ```python
   # 建议修改
   test_single_request_performance_should_fail_initially
   # 改为
   test_single_request_response_time_under_50ms
   ```

2. **引入真实 API 测试模式**
   ```python
   @pytest.fixture(params=["mock", "real"])
   def api_server(request):
       if request.param == "mock":
           return MockAPIServer()
       else:
           return RealAPIServer()  # 需要额外实现
   ```

3. **增加性能基线对比**
   ```python
   # 建议添加
   def test_performance_regression_check():
       """与历史基线对比，检测性能退化"""
       baseline_rps = load_baseline("api_throughput")
       current_rps = run_load_test()
       assert current_rps >= baseline_rps * 0.9  # 允许 10% 退化
   ```

4. **增强内存测试精度**
   ```python
   # 建议添加对象级监控
   import tracemalloc
   tracemalloc.start()
   # ... 执行测试 ...
   snapshot = tracemalloc.take_snapshot()
   top_stats = snapshot.statistics('lineno')
   ```

5. **添加性能测试报告生成**
   ```python
   # 建议添加 pytest 钩子
   def pytest_sessionfinish(session, exitstatus):
       generate_performance_report()
       compare_with_previous_runs()
   ```

6. **与 CI/CD 集成**
   - 在 CI 中运行性能测试时，应使用固定资源配置
   - 建议添加 `--benchmark-only` 标记，区分功能测试和性能测试
   - 考虑使用 `pytest-benchmark` 插件获取更详细的性能数据

### 监控建议

1. **关键指标告警阈值**
   - P95 响应时间 > 100ms：告警
   - 错误率 > 1%：告警
   - RPS < 50：告警
   - 内存增长 > 50MB/分钟：告警

2. **长期趋势分析**
   - 建议将性能测试结果存储到时间序列数据库（如 Prometheus）
   - 设置 Grafana 仪表板可视化性能趋势
