# v1/scripts 目录深度研究文档

**研究范围**: `v1/scripts/` 目录下的所有脚本文件  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  

---

## 1. 场景与职责

### 1.1 目录定位

`v1/scripts/` 是 WiFi-DensePose 项目的**测试与验证脚本目录**，位于项目 v1 版本的根目录下。该目录包含用于 API 端点测试、监控验证、WebSocket 流测试以及部署/集成验证的独立可执行脚本。

### 1.2 核心职责

| 职责类别 | 说明 |
|---------|------|
| **API 功能测试** | 验证 REST API 端点的可用性、响应格式和性能 |
| **监控指标验证** | 检查系统健康状态、资源使用情况和性能指标 |
| **WebSocket 流测试** | 测试实时数据流的连接、消息传输和错误处理 |
| **部署验证** | Kubernetes 部署状态检查和资源验证 |
| **集成验证** | 端到端系统集成测试，包括包结构、依赖、配置和数据库 |

### 1.3 使用场景

1. **开发阶段**: 开发者在本地启动服务后运行 `test_api_endpoints.py` 快速验证功能
2. **CI/CD 流水线**: 在部署前运行 `validate-deployment.sh` 和 `validate-integration.sh`
3. **运维监控**: 使用 `test_monitoring.py` 定期检查系统健康状态
4. **实时流调试**: 使用 `test_websocket_streaming.py` 验证 WebSocket 连接和数据流

---

## 2. 功能点目的

### 2.1 文件清单与功能概述

```
v1/scripts/
├── test_api_endpoints.py          # API 端点综合测试脚本
├── test_monitoring.py             # 监控端点测试脚本
├── test_websocket_streaming.py    # WebSocket 流测试脚本
├── validate-deployment.sh         # Kubernetes 部署验证脚本
├── validate-integration.sh        # 系统集成验证脚本
└── api_test_results_*.json        # 历史测试结果文件（5个）
```

### 2.2 各脚本详细功能

#### 2.2.1 `test_api_endpoints.py` (376行)

**目的**: 全面测试 WiFi-DensePose REST API 的所有端点

**测试覆盖范围**:

| 端点类别 | 测试端点 | 说明 |
|---------|---------|------|
| **Health** | `GET /health/health`, `GET /health/ready` | 系统健康和就绪检查 |
| **Pose Estimation** | `GET /api/v1/pose/current`, `POST /api/v1/pose/analyze` | 姿态估计获取和分析 |
| **Zone Management** | `GET /api/v1/pose/zones/{id}/occupancy`, `GET /api/v1/pose/zones/summary` | 区域占用统计 |
| **Historical Data** | `POST /api/v1/pose/historical`, `GET /api/v1/pose/activities` | 历史数据查询 |
| **Calibration** | `GET /api/v1/pose/calibration/status`, `POST /api/v1/pose/calibrate` | 系统校准 |
| **Statistics** | `GET /api/v1/pose/stats` | 统计分析 |
| **Streaming** | `GET /api/v1/stream/status`, `POST /api/v1/stream/start/stop` | 流控制 |
| **WebSocket** | `WS /api/v1/stream/pose`, `WS /api/v1/stream/events` | WebSocket 连接测试 |
| **Documentation** | `GET /docs`, `GET /openapi.json` | API 文档 |
| **Error Cases** | `GET /nonexistent`, `POST /api/v1/pose/analyze` (无认证) | 错误处理 |

**核心特性**:
- 使用 `aiohttp` 进行异步 HTTP 请求
- 使用 `websockets` 库测试 WebSocket 连接
- 使用 `colorama` 提供彩色终端输出
- 自动生成带时间戳的 JSON 测试报告 (`api_test_results_{timestamp}.json`)
- 支持响应时间测量和成功率统计

#### 2.2.2 `test_monitoring.py` (366行)

**目的**: 验证系统监控和可观测性功能

**测试内容**:

| 测试方法 | 端点 | 验证内容 |
|---------|------|---------|
| `test_health_endpoint()` | `GET /health` | 响应结构包含 status、timestamp、components、system_metrics |
| `test_ready_endpoint()` | `GET /ready` | 响应结构包含 ready、timestamp、checks、message |
| `test_liveness_endpoint()` | `GET /live` | 响应结构包含 status、timestamp |
| `test_metrics_endpoint()` | `GET /metrics` | 响应包含 cpu、memory、disk、network 指标 |
| `test_version_endpoint()` | `GET /version` | 响应包含 name、version、environment、timestamp |
| `test_metrics_collection()` | 多次调用 `/metrics` | 验证指标随时间变化 |
| `test_system_load()` | 并发 20 个请求 | 验证系统在负载下的表现 |

**输出**: `monitoring_test_results.json` 包含详细测试结果和摘要

#### 2.2.3 `test_websocket_streaming.py` (157行)

**目的**: 测试 WebSocket 实时数据流功能

**测试场景**:

1. **`test_pose_streaming()`**: 姿态数据流测试
   - 连接 `ws://localhost:8000/api/v1/stream/pose`
   - 参数: `zone_ids=zone_1,zone_2`, `min_confidence=0.3`, `max_fps=10`
   - 发送 ping 消息并等待 pong 响应
   - 监听 10 秒，统计接收消息数
   - 处理 `pose_update`, `pong` 消息类型

2. **`test_event_streaming()`**: 事件流测试
   - 连接 `ws://localhost:8000/api/v1/stream/events`
   - 参数: `event_types=motion,presence`, `zone_ids=zone_1`
   - 发送 `get_status` 请求
   - 接收最多 5 条事件消息

3. **`test_websocket_errors()`**: 错误处理测试
   - 测试无效端点连接
   - 测试发送无效 JSON 数据

#### 2.2.4 `validate-deployment.sh` (398行)

**目的**: Kubernetes 部署状态验证

**验证流程**:

```bash
检查 kubectl 配置 → 验证命名空间 → 验证 Deployments → 验证 Services
    → 验证 Ingress → 验证 ConfigMaps/Secrets → 验证 HPA
    → 测试健康端点 → 验证监控栈 → 验证日志栈 → 检查资源使用
```

**检查项详情**:

| 检查函数 | 功能 | 命令/方法 |
|---------|------|----------|
| `check_kubectl()` | 验证 kubectl 可用性和集群连接 | `kubectl cluster-info` |
| `validate_namespace()` | 检查命名空间存在 | `kubectl get namespace` |
| `validate_deployments()` | 验证 Deployment 就绪状态 | `kubectl wait --for=condition=available` |
| `validate_services()` | 验证 Service 端点 | `kubectl get endpoints` |
| `validate_ingress()` | 验证 Ingress 配置和地址 | `kubectl get ingress` |
| `validate_config()` | 验证 ConfigMaps 和 Secrets | `kubectl get configmaps/secrets` |
| `validate_hpa()` | 验证 HPA 状态 | `kubectl get hpa` |
| `test_health_endpoints()` | 测试 Pod 健康端点 | `kubectl port-forward` + `curl` |
| `validate_monitoring()` | 验证 Prometheus/Grafana | `kubectl get deployment` |
| `validate_logging()` | 验证 Fluentd DaemonSet | `kubectl get daemonset` |
| `check_resource_usage()` | 检查节点和 Pod 资源使用 | `kubectl top nodes/pods` |

**配置变量**:
- `NAMESPACE="wifi-densepose"`
- `MONITORING_NAMESPACE="monitoring"`
- `TIMEOUT=300` (秒)

#### 2.2.5 `validate-integration.sh` (458行)

**目的**: 端到端系统集成验证

**验证阶段**:

```bash
检查前置条件 → 验证包结构 → 验证导入 → 验证配置
    → 验证数据库 → 验证 API 端点 → 验证 CLI
    → 验证后台任务 → 运行集成测试 → 验证包构建
    → 生成报告
```

**详细验证内容**:

| 阶段 | 验证项 | 实现方式 |
|------|--------|---------|
| **Prerequisites** | Python 3.9+, 虚拟环境, 依赖安装 | `python3 --version`, `pip list` |
| **Package Structure** | 必需文件和目录存在性检查 | `test -f/-d` |
| **Imports** | 核心模块可导入性 | `python -c "import module"` |
| **Configuration** | 配置加载和验证 | `python -c "from src.config.settings import get_settings"` |
| **Database** | 数据库连接和模型 | `asyncio.run(test_db())` |
| **API Endpoints** | 端点可用性 | `curl` 测试 |
| **CLI** | 命令行接口 | `python -m src.cli --help` |
| **Background Tasks** | 清理/监控/备份管理器 | `asyncio.run(test_tasks())` |
| **Integration Tests** | pytest 集成测试 | `python -m pytest tests/integration/` |
| **Package Build** | 包构建和检查 | `python -m build`, `twine check` |

**环境变量**:
- `WIFI_DENSEPOSE_ENVIRONMENT=test`
- `WIFI_DENSEPOSE_DATABASE_URL=sqlite+aiosqlite:///test_integration.db`

---

## 3. 具体技术实现

### 3.1 关键技术栈

| 技术 | 用途 | 版本要求 |
|------|------|---------|
| Python 3.9+ | 脚本执行环境 | >= 3.9 |
| aiohttp | 异步 HTTP 客户端 | - |
| websockets | WebSocket 客户端 | - |
| colorama | 终端彩色输出 | - |
| pytest | 测试框架 | - |
| kubectl | Kubernetes 控制 | - |
| curl | HTTP 请求工具 | - |

### 3.2 关键流程

#### 3.2.1 API 测试流程 (`test_api_endpoints.py`)

```python
class APITester:
    def __init__(self, base_url="http://localhost:8000"):
        self.results = {
            "total_tests": 0,
            "passed": 0,
            "failed": 0,
            "errors": [],
            "test_details": []
        }
    
    async def test_endpoint(self, method, endpoint, expected_status=200, ...):
        # 1. 构建请求 URL
        # 2. 发送异步请求并计时
        # 3. 解析 JSON 响应
        # 4. 验证状态码
        # 5. 记录结果到 self.results
        
    async def test_websocket_endpoint(self, endpoint, ...):
        # 1. 构建 ws:// URL
        # 2. 建立 WebSocket 连接
        # 3. 发送订阅消息
        # 4. 等待响应并验证
        # 5. 记录结果
```

#### 3.2.2 WebSocket 流处理流程

```python
# 连接建立
async with websockets.connect(uri) as websocket:
    # 1. 等待连接确认消息
    response = await websocket.recv()
    
    # 2. 发送 ping/订阅消息
    await websocket.send(json.dumps({"type": "ping"}))
    
    # 3. 消息接收循环
    while time_elapsed < timeout:
        try:
            message = await asyncio.wait_for(websocket.recv(), timeout=1.0)
            data = json.loads(message)
            # 处理不同消息类型
        except asyncio.TimeoutError:
            continue
```

#### 3.2.3 Kubernetes 验证流程

```bash
# 部署验证核心逻辑
for deployment in $(kubectl get deployments -n $NAMESPACE); do
    # 等待就绪条件
    kubectl wait --for=condition=available --timeout=${TIMEOUT}s deployment/$deployment
    
    # 检查副本数匹配
    ready=$(kubectl get deployment $deployment -o jsonpath='{.status.readyReplicas}')
    desired=$(kubectl get deployment $deployment -o jsonpath='{.spec.replicas}')
    [ "$ready" = "$desired" ] || failed=1
done
```

### 3.3 数据结构

#### 3.3.1 API 测试结果结构

```json
{
  "total_tests": 26,
  "passed": 18,
  "failed": 8,
  "errors": [],
  "test_details": [
    {
      "test_name": "GET /health/health",
      "description": "System health check",
      "url": "http://localhost:8000/health/health",
      "method": "GET",
      "expected_status": 200,
      "actual_status": 200,
      "response_time_ms": 1006.53,
      "response_data": { ... },
      "success": true,
      "timestamp": "2025-06-09T16:29:28.469277"
    }
  ]
}
```

#### 3.3.2 健康检查响应结构

```json
{
  "status": "healthy|degraded|unhealthy",
  "timestamp": "2025-06-09T16:29:27.466249",
  "uptime_seconds": 0.0,
  "components": {
    "hardware": { "name": "...", "status": "...", "message": "..." },
    "pose": { "name": "...", "status": "...", "message": "..." },
    "stream": { "name": "...", "status": "...", "message": "..." }
  },
  "system_metrics": {
    "cpu": { "percent": 21.0, "count": 2 },
    "memory": { "total_gb": 7.75, "available_gb": 3.97, "percent": 48.8 },
    "disk": { "total_gb": 31.33, "free_gb": 7.09, "percent": 72.21 },
    "network": { "bytes_sent": 165276815, "bytes_recv": 38388366888 }
  }
}
```

### 3.4 协议与命令

#### 3.4.1 WebSocket 消息协议

**客户端 → 服务器**:
```json
{"type": "ping"}
{"type": "update_config", "config": {...}}
{"type": "get_status"}
{"type": "disconnect"}
```

**服务器 → 客户端**:
```json
{"type": "connection_established", "client_id": "...", "timestamp": "...", "config": {...}}
{"type": "pong", "timestamp": "..."}
{"type": "pose_update", "frame_id": "...", "persons": [...], "zone_summary": {...}}
{"type": "error", "message": "..."}
```

#### 3.4.2 关键 Shell 命令

```bash
# 端口转发测试
kubectl port-forward pod/$pod 8080:8080 -n $NAMESPACE &
curl -f http://localhost:8080/health

# 资源使用检查
kubectl top nodes 2>/dev/null || echo "Metrics server not available"
kubectl top pods -n $NAMESPACE 2>/dev/null || echo "Metrics server not available"

# 虚拟环境激活和依赖安装
source "$VENV_PATH/bin/activate"
pip install -e ".[dev]"
```

---

## 4. 关键代码路径与文件引用

### 4.1 被测试的核心文件

| 脚本 | 测试目标文件 | 路径 |
|------|-------------|------|
| `test_api_endpoints.py` | API 主应用 | `v1/src/api/main.py` |
| | 健康检查路由 | `v1/src/api/routers/health.py` |
| | 姿态估计路由 | `v1/src/api/routers/pose.py` |
| | 流路由 | `v1/src/api/routers/stream.py` |
| | WebSocket 处理器 | `v1/src/api/websocket/pose_stream.py` |
| | 连接管理器 | `v1/src/api/websocket/connection_manager.py` |
| `test_monitoring.py` | 健康检查路由 | `v1/src/api/routers/health.py` |
| `test_websocket_streaming.py` | WebSocket 流路由 | `v1/src/api/routers/stream.py` |
| | 连接管理器 | `v1/src/api/websocket/connection_manager.py` |

### 4.2 依赖注入和服务层

```
v1/src/api/dependencies.py
├── get_pose_service() → PoseService
├── get_stream_service() → StreamService
├── get_hardware_service() → HardwareService
├── get_current_user() → Optional[Dict]
└── require_auth() → Dict
```

### 4.3 服务层实现

```
v1/src/services/
├── pose_service.py      # 姿态估计服务 (856行)
├── stream_service.py    # 流服务 (397行)
└── hardware_service.py  # 硬件服务
```

### 4.4 配置层

```
v1/src/config/
├── settings.py          # Pydantic 设置 (437行)
└── domains.py           # 域配置
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
scripts/
├── test_api_endpoints.py
│   └── 依赖: src.api.main, src.api.routers.*, src.api.websocket.*
├── test_monitoring.py
│   └── 依赖: src.api.routers.health
├── test_websocket_streaming.py
│   └── 依赖: src.api.websocket.connection_manager, src.api.routers.stream
├── validate-deployment.sh
│   └── 依赖: kubectl, curl, Kubernetes 集群
└── validate-integration.sh
    └── 依赖: python3, pip, venv, pytest, build, twine
```

### 5.2 外部系统交互

| 外部系统 | 交互方式 | 用途 |
|---------|---------|------|
| **WiFi-DensePose API** | HTTP/WebSocket | 功能测试 |
| **Kubernetes API** | kubectl | 部署验证 |
| **Prometheus** | kubectl port-forward | 监控验证 |
| **Grafana** | kubectl port-forward | 监控验证 |
| **Fluentd** | kubectl get daemonset | 日志验证 |
| **SQLite/PostgreSQL** | SQLAlchemy | 数据库验证 |
| **Redis** | redis-py | 缓存验证 |

### 5.3 Python 依赖包

```python
# test_api_endpoints.py
import aiohttp          # 异步 HTTP 客户端
import websockets       # WebSocket 客户端
import colorama         # 终端彩色输出

# test_monitoring.py
import aiohttp          # 异步 HTTP 客户端

# test_websocket_streaming.py
import websockets       # WebSocket 客户端
```

---

## 6. 风险、边界与改进建议

### 6.1 已知问题与风险

#### 6.1.1 从测试结果中发现的问题

根据 `api_test_results_20250609_162928.json`:

| 问题 | 影响 | 位置 |
|------|------|------|
| `CSIData.__init__() got an unexpected keyword argument 'raw_data'` | 姿态估计端点 500 错误 | `pose_service.py` |
| Pose Service 状态 unhealthy | 整体系统状态降级 | 健康检查端点 |
| Stream Service 状态 unhealthy | 流功能不可用 | 健康检查端点 |
| `/api/v1/pose/analyze` 返回 401 | 需要认证但未提供 | 认证中间件 |

#### 6.1.2 代码级风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| 硬编码 URL | 中 | `http://localhost:8000` 写死在多个脚本中 |
| 缺乏配置化 | 中 | 测试参数（如并发数、超时时间）不可配置 |
| 错误处理不完善 | 低 | 部分异常只打印未记录到结构化日志 |
| 资源清理 | 中 | `validate-deployment.sh` 的 port-forward 进程可能残留 |
| 测试数据残留 | 中 | `validate-integration.sh` 的测试数据库和日志清理依赖 trap |

### 6.2 边界条件

| 边界条件 | 当前处理 | 潜在问题 |
|---------|---------|---------|
| API 服务未启动 | 抛出异常，记录错误 | 缺乏优雅的重试机制 |
| WebSocket 连接超时 | 1-3 秒超时 | 在网络延迟高时可能误报失败 |
| Kubernetes 集群不可达 | kubectl 命令失败 | 脚本会退出但错误信息不够清晰 |
| 大量并发连接 | 20 并发测试 | 未测试更高并发场景 |
| 大数据量历史查询 | 限制 7 天范围 | 后端可能仍有性能问题 |

### 6.3 改进建议

#### 6.3.1 配置化改进

```python
# 建议: 添加配置文件支持
import os
from dataclasses import dataclass

@dataclass
class TestConfig:
    base_url: str = os.getenv("WIFI_DP_TEST_URL", "http://localhost:8000")
    ws_url: str = os.getenv("WIFI_DP_TEST_WS_URL", "ws://localhost:8000")
    timeout: int = int(os.getenv("WIFI_DP_TEST_TIMEOUT", "30"))
    concurrent_requests: int = int(os.getenv("WIFI_DP_TEST_CONCURRENT", "20"))
    output_dir: str = os.getenv("WIFI_DP_TEST_OUTPUT", "./test_results")
```

#### 6.3.2 重试机制

```python
# 建议: 添加指数退避重试
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
async def test_endpoint_with_retry(self, method, endpoint, ...):
    # 测试逻辑
```

#### 6.3.3 测试覆盖率扩展

| 建议添加的测试 | 优先级 | 说明 |
|---------------|--------|------|
| 压力测试 | 高 | 100+ 并发连接测试 |
| 长时间稳定性测试 | 中 | 24 小时持续运行测试 |
| 故障恢复测试 | 中 | 模拟服务重启后的恢复 |
| 安全测试 | 中 | SQL 注入、XSS、认证绕过 |
| 性能基准测试 | 低 | 响应时间 P50/P95/P99 |

#### 6.3.4 CI/CD 集成改进

```yaml
# 建议: GitHub Actions 工作流示例
name: Validation
on: [push, pull_request]
jobs:
  api-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Start services
        run: docker-compose up -d
      - name: Wait for healthy
        run: ./scripts/wait-for-healthy.sh
      - name: Run API tests
        run: python v1/scripts/test_api_endpoints.py
      - name: Upload results
        uses: actions/upload-artifact@v3
        with:
          name: api-test-results
          path: v1/scripts/api_test_results_*.json
```

#### 6.3.5 监控和告警

```python
# 建议: 集成 Prometheus 客户端
from prometheus_client import Counter, Histogram

api_test_total = Counter('wifi_dp_api_test_total', 'Total API tests', ['endpoint', 'method'])
api_test_duration = Histogram('wifi_dp_api_test_duration_seconds', 'Test duration')
```

### 6.4 文档改进建议

1. **添加 README.md**: 在 `v1/scripts/` 目录下添加使用说明
2. **参数说明文档**: 为每个脚本添加 `--help` 支持
3. **测试结果解读**: 添加如何分析 `api_test_results_*.json` 的指南
4. **故障排查手册**: 常见错误和解决方案

---

## 7. 附录

### 7.1 文件引用索引

| 文件路径 | 行数 | 类型 | 说明 |
|---------|------|------|------|
| `v1/scripts/test_api_endpoints.py` | 376 | Python | API 测试脚本 |
| `v1/scripts/test_monitoring.py` | 366 | Python | 监控测试脚本 |
| `v1/scripts/test_websocket_streaming.py` | 157 | Python | WebSocket 测试脚本 |
| `v1/scripts/validate-deployment.sh` | 398 | Bash | K8s 部署验证 |
| `v1/scripts/validate-integration.sh` | 458 | Bash | 集成验证脚本 |
| `v1/src/api/main.py` | 430 | Python | FastAPI 主应用 |
| `v1/src/api/routers/health.py` | 421 | Python | 健康检查路由 |
| `v1/src/api/routers/pose.py` | 420 | Python | 姿态估计路由 |
| `v1/src/api/routers/stream.py` | 465 | Python | 流路由 |
| `v1/src/api/websocket/connection_manager.py` | 461 | Python | WebSocket 连接管理 |
| `v1/src/api/websocket/pose_stream.py` | 384 | Python | 姿态流处理器 |
| `v1/src/services/pose_service.py` | 856 | Python | 姿态服务 |
| `v1/src/services/stream_service.py` | 397 | Python | 流服务 |
| `v1/src/config/settings.py` | 437 | Python | 配置设置 |
| `v1/src/api/dependencies.py` | 467 | Python | 依赖注入 |

### 7.2 测试结果摘要 (2025-06-09)

```
总测试数: 26
通过: 18 (69.2%)
失败: 8 (30.8%)

失败项:
- GET /api/v1/pose/current (CSIData 参数错误)
- GET /api/v1/pose/current (带参数)
- POST /api/v1/pose/analyze (401 未认证)
- POST /api/v1/pose/historical (401 未认证)
- GET /api/v1/pose/calibration/status (401 未认证)
- POST /api/v1/pose/calibrate (401 未认证)
- POST /api/v1/stream/start (401 未认证)
- POST /api/v1/stream/stop (401 未认证)
```

---

*文档生成时间: 2026-04-05*  
*研究完成状态: ✅ 完成*
