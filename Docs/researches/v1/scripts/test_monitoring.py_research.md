# Monitoring Test Script 研究文档

## 文件信息
- **文件路径**: `v1/scripts/test_monitoring.py`
- **文件大小**: 13,099 bytes
- **语言**: Python 3
- **执行方式**: `python test_monitoring.py [base_url]`

---

## 场景与职责

### 使用场景
此脚本是 WiFi-DensePose 系统的监控端点专用测试工具，专注于验证系统健康检查、指标收集和性能监控功能。主要使用场景包括：

1. **系统健康验证** - 部署后验证监控端点可用性
2. **运维监控** - 定期检查系统运行状态
3. **性能基线建立** - 收集正常状态下的系统指标
4. **故障排查** - 诊断系统健康检查失败原因
5. **负载测试** - 验证系统在压力下的监控能力

### 核心职责
- 测试 7 个监控相关端点
- 验证系统指标收集功能
- 执行并发负载测试
- 收集多时间点指标快照
- 生成结构化测试报告

---

## 功能点目的

### 1. MonitoringTester 类架构

```python
class MonitoringTester:
    """Test monitoring endpoints and metrics collection."""
    
    def __init__(self, base_url: str = "http://localhost:8000")
    async def setup()           # 初始化 aiohttp session
    async def teardown()        # 清理资源
    
    # 核心测试方法
    async def test_health_endpoint()     # 健康检查端点
    async def test_ready_endpoint()      # 就绪性检查
    async def test_liveness_endpoint()   # 存活检查
    async def test_metrics_endpoint()    # 指标端点
    async def test_version_endpoint()    # 版本信息
    async def test_metrics_collection()  # 指标收集测试
    async def test_system_load()         # 系统负载测试
    
    async def run_all_tests()   # 执行所有测试
```

### 2. 测试端点覆盖

| 端点 | 方法 | 测试目的 | 响应验证 |
|------|------|----------|----------|
| `/health` | GET | 系统整体健康状态 | status, timestamp, components, system_metrics |
| `/ready` | GET | 服务就绪性检查 | ready, timestamp, checks, message |
| `/live` | GET | 存活探针 | status, timestamp |
| `/metrics` | GET | 详细系统指标 | timestamp, metrics (cpu, memory, disk, network) |
| `/version` | GET | 版本信息 | name, version, environment, timestamp |

### 3. 测试结果数据结构

```python
self.results = []  # 测试结果列表

# 单个测试结果格式
{
    "test": "health_endpoint",      # 测试名称
    "status": "passed" | "failed",  # 测试状态
    "response_code": 200,           # HTTP 响应码
    "data": {...},                  # 响应数据
    "error": str                    # 错误信息（失败时）
}
```

### 4. 输出文件结构

```json
{
  "timestamp": "2025-06-09T16:29:28",
  "base_url": "http://localhost:8000",
  "summary": {
    "total": 7,
    "passed": 7,
    "failed": 0
  },
  "results": [...]
}
```

---

## 具体技术实现

### 关键流程

#### 1. 生命周期管理
```python
async def run_all_tests(self):
    await self.setup()  # 创建 aiohttp.ClientSession
    try:
        await self.test_health_endpoint()
        await self.test_ready_endpoint()
        # ... 其他测试
    finally:
        await self.teardown()  # 确保资源释放
```

#### 2. 健康检查端点测试
```python
async def test_health_endpoint(self):
    async with self.session.get(f"{self.base_url}/health") as response:
        status = response.status
        data = await response.json()
        
        # 验证响应结构
        assert "status" in data
        assert "timestamp" in data
        assert "components" in data
        assert "system_metrics" in data
```

#### 3. 多时间点指标收集
```python
async def test_metrics_collection(self):
    metrics_snapshots = []
    
    # 收集 3 次指标，间隔 2 秒
    for i in range(3):
        async with self.session.get(f"{self.base_url}/metrics") as response:
            data = await response.json()
            metrics_snapshots.append({
                "timestamp": time.time(),
                "metrics": data.get("metrics", {})
            })
        if i < 2:
            await asyncio.sleep(2)
    
    # 验证指标变化
    cpu_values = [s["metrics"].get("cpu", {}).get("percent", 0) 
                  for s in metrics_snapshots]
    assert not all(v == 0 for v in cpu_values), "All CPU metrics are zero"
```

#### 4. 并发负载测试
```python
async def test_system_load(self):
    # 生成 20 个并发请求
    tasks = []
    for i in range(20):
        tasks.append(self.session.get(f"{self.base_url}/health"))
    
    start_time = time.time()
    responses = await asyncio.gather(*tasks, return_exceptions=True)
    duration = time.time() - start_time
    
    # 统计成功率
    success_count = sum(
        1 for r in responses 
        if not isinstance(r, Exception) and r.status == 200
    )
```

### 数据结构验证

#### 1. Health 端点响应结构
```python
{
    "status": "healthy" | "degraded" | "unhealthy",
    "timestamp": "2025-06-09T16:29:27.466249",
    "uptime_seconds": 0.0,
    "components": {
        "hardware": {
            "name": "Hardware Service",
            "status": "healthy",
            "message": "...",
            "last_check": "...",
            "uptime_seconds": null,
            "metrics": {...}
        },
        "pose": {...},
        "stream": {...}
    },
    "system_metrics": {
        "cpu": {"percent": 21.0, "count": 2},
        "memory": {"total_gb": 7.75, "available_gb": 3.97, ...},
        "disk": {"total_gb": 31.33, "free_gb": 7.09, ...},
        "network": {"bytes_sent": 165276815, ...}
    }
}
```

#### 2. Ready 端点响应结构
```python
{
    "ready": True,
    "timestamp": "2025-06-09T16:29:28.469911",
    "checks": {
        "pose_ready": True,
        "stream_ready": False,
        "hardware_ready": True,
        "memory_available": True,
        "disk_space_available": True
    },
    "message": "System is ready"
}
```

#### 3. Metrics 端点响应结构
```python
{
    "timestamp": "2025-06-09T16:29:28",
    "metrics": {
        "cpu": {"percent": 21.0, "count": 2},
        "memory": {
            "total_gb": 7.75,
            "available_gb": 3.97,
            "used_gb": 3.42,
            "percent": 48.8
        },
        "disk": {
            "total_gb": 31.33,
            "free_gb": 7.09,
            "used_gb": 22.62,
            "percent": 72.21
        },
        "network": {
            "bytes_sent": 165276815,
            "bytes_recv": 38388366888,
            "packets_sent": 696551,
            "packets_recv": 27706705
        }
    }
}
```

---

## 关键代码路径与文件引用

### 脚本内部结构

| 行号范围 | 内容 | 说明 |
|----------|------|------|
| 1-13 | 导入语句 | asyncio, aiohttp, json, typing 等 |
| 15-21 | MonitoringTester 类定义 | 主测试类 |
| 23-30 | setup/teardown | 会话生命周期管理 |
| 32-64 | test_health_endpoint | 健康检查测试 |
| 66-98 | test_ready_endpoint | 就绪性检查测试 |
| 100-130 | test_liveness_endpoint | 存活检查测试 |
| 132-169 | test_metrics_endpoint | 指标端点测试 |
| 171-203 | test_version_endpoint | 版本信息测试 |
| 205-250 | test_metrics_collection | 指标收集测试 |
| 252-299 | test_system_load | 系统负载测试 |
| 301-352 | run_all_tests | 测试执行和报告生成 |
| 354-366 | main | 入口函数 |

### 被测试的服务端实现

#### Health Router
- **文件**: `v1/src/api/routers/health.py`
- **端点映射**:
  - `GET /health` → `health_check()` (第 56 行)
  - `GET /ready` → `readiness_check()` (第 191 行)
  - `GET /live` → `liveness_check()` (第 250 行)
  - `GET /metrics` → `get_health_metrics()` (第 259 行)
  - `GET /version` → `get_version_info()` (第 285 行)

#### 关键服务端函数

##### 系统指标收集
```python
# v1/src/api/routers/health.py:299-345
def get_system_metrics() -> Dict[str, Any]:
    """Get basic system metrics using psutil."""
    # CPU metrics
    cpu_percent = psutil.cpu_percent(interval=1)
    cpu_count = psutil.cpu_count()
    
    # Memory metrics
    memory = psutil.virtual_memory()
    memory_metrics = {
        "total_gb": round(memory.total / (1024**3), 2),
        "available_gb": round(memory.available / (1024**3), 2),
        "used_gb": round(memory.used / (1024**3), 2),
        "percent": memory.percent
    }
    
    # Disk metrics
    disk = psutil.disk_usage('/')
    
    # Network metrics
    network = psutil.net_io_counters()
```

##### 就绪性检查逻辑
```python
# v1/src/api/routers/health.py:191-247
async def readiness_check(request: Request):
    """Check if system is ready to serve requests."""
    checks = {}
    
    # 检查服务可用性
    if hasattr(request.app.state, 'pose_service'):
        checks["pose_ready"] = await request.app.state.pose_service.is_ready()
    
    # 检查系统资源
    checks["memory_available"] = check_memory_availability()  # < 90%
    checks["disk_space_available"] = check_disk_space()       # > 1GB
```

### 依赖服务

#### Hardware Service
- **文件**: `v1/src/services/hardware_service.py`
- **健康检查**: `health_check()` (第 445 行)

#### Pose Service
- **文件**: `v1/src/services/pose_service.py`
- **就绪检查**: `is_ready()` (第 854 行)
- **健康检查**: `health_check()` (第 830 行)

#### Stream Service
- **文件**: `v1/src/services/stream_service.py`
- **就绪检查**: `is_ready()` (第 395 行)

---

## 依赖与外部交互

### Python 依赖包

| 包名 | 用途 | 版本要求 |
|------|------|----------|
| aiohttp | 异步 HTTP 客户端 | >=3.8.0 |
| asyncio | 异步编程支持 | Python 标准库 |

### 服务端依赖

#### 1. psutil 库
服务端使用 `psutil` 收集系统指标：
```python
import psutil

# CPU
psutil.cpu_percent(interval=1)
psutil.cpu_count()

# Memory
psutil.virtual_memory()

# Disk
psutil.disk_usage('/')

# Network
psutil.net_io_counters()
```

#### 2. FastAPI 应用状态
```python
# 应用状态检查
request.app.state.hardware_service
request.app.state.pose_service
request.app.state.stream_service
```

### 数据交互流程

```
┌─────────────────────┐      HTTP GET       ┌─────────────────────┐
│   test_monitoring   │ ───────────────────→│   FastAPI Server    │
│        .py          │                     │   (localhost:8000)  │
│                     │ ←───────────────────│                     │
└─────────────────────┘    JSON Response    └─────────────────────┘
         │                                           │
         ↓                                           ↓
┌─────────────────────┐                     ┌─────────────────────┐
│  monitoring_test_   │                     │   psutil (system)   │
│  results.json       │                     │   - cpu_percent()   │
│                     │                     │   - virtual_memory()│
└─────────────────────┘                     │   - disk_usage()    │
                                            │   - net_io_counters()│
                                            └─────────────────────┘
```

---

## 风险、边界与改进建议

### 当前限制与风险

#### 1. 硬编码配置
```python
self.base_url = base_url  # 可从命令行传入，但有默认值
# 但以下参数硬编码：
- 并发请求数: 20
- 指标收集间隔: 2 秒
- 指标收集次数: 3 次
```

#### 2. 断言可能过于严格
```python
# 当前实现
assert not all(v == 0 for v in cpu_values), "All CPU metrics are zero"
```
- **风险**: 在空闲系统上可能失败
- **建议**: 允许一定容差或使用相对变化验证

#### 3. 缺少认证支持
- 未测试需要认证的 `/metrics` 端点（当认证启用时）
- 无法获取详细指标（需要 `current_user`）

#### 4. 错误恢复
```python
responses = await asyncio.gather(*tasks, return_exceptions=True)
# 仅统计成功数，未分析失败原因
```

### 边界情况

#### 1. 系统资源边界
| 检查项 | 当前阈值 | 说明 |
|--------|----------|------|
| 内存可用 | < 90% | `check_memory_availability()` |
| 磁盘空间 | > 1GB | `check_disk_space()` |
| CPU 采样 | 1 秒 | `cpu_percent(interval=1)` |

#### 2. 测试边界
- 并发请求数固定为 20
- 未测试极端负载（100+ 并发）
- 未测试长时间运行的指标收集

### 改进建议

#### 1. 命令行参数增强
```python
import argparse

def main():
    parser = argparse.ArgumentParser(description="WiFi-DensePose Monitoring Tests")
    parser.add_argument("--url", default="http://localhost:8000")
    parser.add_argument("--token", help="Auth token for protected endpoints")
    parser.add_argument("--concurrency", type=int, default=20)
    parser.add_argument("--collection-interval", type=float, default=2.0)
    parser.add_argument("--collection-count", type=int, default=3)
    parser.add_argument("--output", default="monitoring_test_results.json")
    args = parser.parse_args()
```

#### 2. 动态阈值支持
```python
async def test_metrics_collection(self):
    # 使用相对变化而非绝对值
    cpu_values = [...]
    
    # 检查是否有变化（而非全部非零）
    variance = max(cpu_values) - min(cpu_values)
    assert variance >= 0, "CPU metrics should vary over time"
```

#### 3. 认证支持
```python
async def test_metrics_endpoint(self):
    headers = {}
    if self.auth_token:
        headers["Authorization"] = f"Bearer {self.auth_token}"
    
    async with self.session.get(url, headers=headers) as response:
        # 测试认证后的详细指标
```

#### 4. 性能基准记录
```python
async def test_system_load(self):
    # 记录性能基线
    baseline = {
        "concurrent_requests": 20,
        "total_duration": duration,
        "success_rate": success_count / len(responses),
        "avg_response_time": duration / len(responses)
    }
    
    # 与历史基线比较
    if self.historical_baseline:
        degradation = baseline["avg_response_time"] / self.historical_baseline["avg_response_time"]
        if degradation > 1.5:
            self.log_warning(f"Performance degraded by {degradation:.1f}x")
```

#### 5. 健康检查深度验证
```python
async def test_health_endpoint(self):
    # 验证组件状态一致性
    components = data.get("components", {})
    
    # 检查是否有 unhealthy 组件
    unhealthy = [name for name, comp in components.items() 
                 if comp.get("status") == "unhealthy"]
    if unhealthy:
        self.log_warning(f"Unhealthy components: {unhealthy}")
```

#### 6. 实时监控模式
```python
async def monitor_continuously(self, interval=30):
    """持续监控模式"""
    while True:
        await self.test_health_endpoint()
        await self.test_metrics_endpoint()
        
        # 检查告警条件
        if self.should_alert():
            self.send_alert()
        
        await asyncio.sleep(interval)
```

### 优先级建议

| 优先级 | 改进项 | 预期收益 |
|--------|--------|----------|
| P1 | 命令行参数支持 | 提高灵活性 |
| P1 | 认证令牌支持 | 完整测试覆盖 |
| P2 | 动态阈值验证 | 减少误报 |
| P2 | 性能基准比较 | 性能回归检测 |
| P3 | 持续监控模式 | 运维支持 |
| P3 | 告警集成 | 主动监控 |
