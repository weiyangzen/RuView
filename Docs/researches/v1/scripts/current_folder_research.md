# v1/scripts 目录深度研究报告

> **研究范围**: `v1/scripts/` 目录下的所有脚本、配置及相关依赖
> **研究时间**: 2026-04-05
> **执行器**: kimi (k2p5)

---

## 一、场景与职责

### 1.1 目录定位

`v1/scripts/` 目录是 WiFi-DensePose 项目的**测试与验证脚本集合**，位于项目 `v1/` 版本目录下。该目录包含用于 API 端点测试、监控验证、WebSocket 流测试以及部署/集成验证的脚本。

### 1.2 核心职责

| 职责类别 | 说明 |
|---------|------|
| **API 功能测试** | 验证 REST API 端点的可用性、响应正确性和性能 |
| **监控指标验证** | 测试系统健康检查、指标收集和系统负载监控 |
| **WebSocket 流测试** | 验证实时姿态数据流和事件流的正确性 |
| **部署验证** | Kubernetes 部署状态检查和组件健康验证 |
| **集成验证** | 完整的系统集成测试，包括包结构、导入、配置、数据库等 |

### 1.3 使用场景

1. **开发阶段**: 开发者在本地运行 `test_api_endpoints.py` 验证新功能
2. **CI/CD 流程**: 在持续集成中运行验证脚本确保代码质量
3. **部署前检查**: 使用 `validate-deployment.sh` 验证 K8s 部署状态
4. **集成测试**: 使用 `validate-integration.sh` 进行完整的系统集成验证

---

## 二、功能点目的

### 2.1 脚本功能概览

| 脚本文件 | 类型 | 核心功能 | 目标用户 |
|---------|------|---------|---------|
| `test_api_endpoints.py` | Python | 全面的 API 端点测试 | 开发者、测试人员 |
| `test_monitoring.py` | Python | 监控端点和指标收集测试 | 运维人员 |
| `test_websocket_streaming.py` | Python | WebSocket 实时流测试 | 开发者 |
| `validate-deployment.sh` | Bash | K8s 部署验证 | DevOps |
| `validate-integration.sh` | Bash | 系统集成验证 | 开发者、CI/CD |

### 2.2 详细功能分析

#### 2.2.1 test_api_endpoints.py

**测试覆盖范围**:
- Health 端点 (`/health/health`, `/health/ready`)
- 姿态估计端点 (`/api/v1/pose/current`, `/api/v1/pose/analyze`)
- 历史数据端点 (`/api/v1/pose/historical`)
- 区域管理端点 (`/api/v1/pose/zones/{zone_id}/occupancy`)
- 校准端点 (`/api/v1/pose/calibration/status`)
- 统计端点 (`/api/v1/pose/stats`)
- 流控制端点 (`/api/v1/stream/start`, `/api/v1/stream/stop`)
- WebSocket 端点 (`/api/v1/stream/pose`, `/api/v1/stream/events`)
- 文档端点 (`/docs`, `/openapi.json`)

**核心类 `APITester`**:
```python
class APITester:
    - __init__(base_url): 初始化测试器
    - test_endpoint(): 测试单个 HTTP 端点
    - test_websocket_endpoint(): 测试 WebSocket 端点
    - run_all_tests(): 运行所有测试
    - print_summary(): 输出测试摘要
```

**输出产物**:
- 控制台彩色输出（使用 colorama）
- JSON 格式的详细测试结果（`api_test_results_{timestamp}.json`）

#### 2.2.2 test_monitoring.py

**测试覆盖范围**:
- Health 端点 (`/health`)
- Readiness 端点 (`/ready`)
- Liveness 端点 (`/live`)
- Metrics 端点 (`/metrics`)
- Version 端点 (`/version`)

**特殊功能**:
- 指标随时间变化的收集测试
- 系统负载测试（20 并发请求）
- 响应结构验证（字段存在性检查）

**输出产物**:
- `monitoring_test_results.json`

#### 2.2.3 test_websocket_streaming.py

**测试功能**:
- 姿态数据流测试（10 秒持续接收）
- 事件流测试（5 条消息接收）
- 错误处理测试（无效端点、无效 JSON）

**WebSocket 消息类型**:
- `pose_update`: 姿态更新数据
- `pong`: 心跳响应
- `connection_established`: 连接确认

#### 2.2.4 validate-deployment.sh

**验证阶段**:
1. kubectl 配置检查
2. Namespace 存在性验证
3. Deployment 就绪状态检查
4. Service Endpoint 验证
5. Ingress 配置验证
6. ConfigMap/Secret 验证
7. HPA 配置验证
8. 健康端点测试（Port Forward）
9. 监控栈验证（Prometheus/Grafana）
10. 日志栈验证（Fluentd）
11. 资源使用检查

**关键配置**:
```bash
NAMESPACE="wifi-densepose"
MONITORING_NAMESPACE="monitoring"
TIMEOUT=300
```

#### 2.2.5 validate-integration.sh

**验证阶段**:
1. 前置条件检查（Python 版本、虚拟环境、依赖）
2. 包结构验证（文件和目录存在性）
3. Python 导入验证
4. 配置验证
5. 数据库集成验证
6. API 端点验证（启动 uvicorn 后台服务）
7. CLI 接口验证
8. 后台任务验证
9. 集成测试运行
10. 包构建验证

**环境变量**:
```bash
WIFI_DENSEPOSE_ENVIRONMENT=test
WIFI_DENSEPOSE_DATABASE_URL="sqlite+aiosqlite:///test_integration.db"
```

---

## 三、具体技术实现

### 3.1 关键流程

#### 3.1.1 API 测试流程 (test_api_endpoints.py)

```
1. 初始化 APITester 实例
   └─ 创建 aiohttp ClientSession
   
2. 运行测试套件
   ├─ Health 端点测试
   ├─ Pose 端点测试
   ├─ Historical 数据测试
   ├─ Calibration 端点测试
   ├─ Statistics 端点测试
   ├─ Stream 端点测试
   ├─ WebSocket 端点测试
   ├─ Documentation 端点测试
   └─ Error Cases 测试

3. 结果收集与输出
   ├─ 计算成功率
   ├─ 生成 JSON 报告
   └─ 控制台彩色输出
```

#### 3.1.2 WebSocket 测试流程

```
1. 建立 WebSocket 连接
   └─ ws://localhost:8000/api/v1/stream/pose
   
2. 等待连接确认消息
   └─ 解析 JSON 响应
   
3. 发送测试消息
   ├─ ping 消息
   └─ disconnect 消息
   
4. 持续接收数据（10秒）
   ├─ pose_update 消息处理
   ├─ pong 消息处理
   └─ 超时处理
```

#### 3.1.3 K8s 部署验证流程

```
1. 检查 kubectl 可用性
2. 验证 Namespace 存在
3. 检查 Deployment 状态
   └─ kubectl wait --for=condition=available
4. 验证 Service Endpoints
   └─ kubectl get endpoints
5. 检查 Ingress 配置
6. 验证 ConfigMap/Secret
7. 检查 HPA 状态
8. 测试应用健康端点
   └─ kubectl port-forward + curl
9. 验证监控栈
10. 检查资源使用
    └─ kubectl top nodes/pods
```

### 3.2 数据结构

#### 3.2.1 API 测试结果结构

```python
{
    "total_tests": int,
    "passed": int,
    "failed": int,
    "errors": List[str],
    "test_details": [
        {
            "test_name": str,           # "GET /health/health"
            "description": str,         # "System health check"
            "url": str,
            "method": str,              # "GET", "POST", "WebSocket"
            "expected_status": int,
            "actual_status": int,
            "response_time_ms": float,
            "response_data": Dict,
            "success": bool,
            "timestamp": str
        }
    ]
}
```

#### 3.2.2 健康检查响应结构

```python
# /health/health 响应
{
    "status": "healthy|degraded|unhealthy",
    "timestamp": "2025-06-09T16:29:27.466249",
    "uptime_seconds": float,
    "components": {
        "hardware": {
            "name": "Hardware Service",
            "status": "healthy",
            "message": str,
            "last_check": str,
            "uptime_seconds": float,
            "metrics": Dict
        },
        "pose": {...},
        "stream": {...}
    },
    "system_metrics": {
        "cpu": {"percent": float, "count": int},
        "memory": {"total_gb": float, "available_gb": float, ...},
        "disk": {...},
        "network": {...}
    }
}
```

#### 3.2.3 WebSocket 消息结构

```python
# 连接确认
{
    "type": "connection_established",
    "client_id": str,
    "timestamp": str,
    "config": {
        "zone_ids": List[str],
        "min_confidence": float,
        "max_fps": int
    }
}

# 姿态更新
{
    "type": "pose_update",
    "frame_id": str,
    "persons": List[Dict],
    "zone_summary": Dict[str, int]
}

# Ping/Pong
{"type": "ping"} / {"type": "pong", "timestamp": str}
```

### 3.3 协议与命令

#### 3.3.1 HTTP API 协议

| 端点 | 方法 | 认证 | 描述 |
|-----|------|------|------|
| `/health/health` | GET | 否 | 系统健康检查 |
| `/health/ready` | GET | 否 | 就绪检查 |
| `/health/live` | GET | 否 | 存活检查 |
| `/health/metrics` | GET | 可选 | 系统指标 |
| `/api/v1/pose/current` | GET | 否 | 当前姿态估计 |
| `/api/v1/pose/analyze` | POST | 是 | 姿态分析 |
| `/api/v1/pose/historical` | POST | 是 | 历史数据查询 |
| `/api/v1/stream/start` | POST | 是 | 启动流服务 |
| `/api/v1/stream/stop` | POST | 是 | 停止流服务 |

#### 3.3.2 WebSocket 协议

```
握手: GET /api/v1/stream/pose?zone_ids=zone_1&min_confidence=0.3&max_fps=10
      Connection: Upgrade
      Upgrade: websocket

客户端消息:
  - {"type": "ping"}
  - {"type": "update_config", "config": {...}}
  - {"type": "get_status"}
  - {"type": "disconnect"}

服务端消息:
  - {"type": "connection_established", ...}
  - {"type": "pose_update", ...}
  - {"type": "pong", ...}
  - {"type": "error", "message": ...}
```

#### 3.3.3 K8s 验证命令

```bash
# Deployment 状态检查
kubectl wait --for=condition=available --timeout=300s deployment/{name}

# Service Endpoint 检查
kubectl get endpoints {service} -o jsonpath='{.subsets[*].addresses[*].ip}'

# Pod 健康检查
kubectl port-forward pod/{pod} 8080:8080
curl -f http://localhost:8080/health

# 资源使用
kubectl top nodes
kubectl top pods -n wifi-densepose
```

---

## 四、关键代码路径与文件引用

### 4.1 脚本文件引用关系

```
v1/scripts/
├── test_api_endpoints.py
│   └── 依赖: aiohttp, websockets, colorama
│   └── 测试目标: src/api/main.py, src/api/routers/*.py
│   
├── test_monitoring.py
│   └── 依赖: aiohttp
│   └── 测试目标: src/api/routers/health.py
│   
├── test_websocket_streaming.py
│   └── 依赖: websockets
│   └── 测试目标: src/api/websocket/connection_manager.py
│   
├── validate-deployment.sh
│   └── 依赖: kubectl, curl
│   └── 验证目标: K8s deployments, services, ingress
│   
└── validate-integration.sh
    └── 依赖: python3, pip, pytest
    └── 验证目标: 整个 v1/ 代码库
```

### 4.2 核心被测代码路径

| 被测功能 | 代码路径 | 关键类/函数 |
|---------|---------|------------|
| Health API | `v1/src/api/routers/health.py` | `health_check()`, `readiness_check()`, `liveness_check()` |
| Pose API | `v1/src/api/routers/pose.py` | `get_current_pose_estimation()`, `analyze_pose_data()` |
| Stream API | `v1/src/api/routers/stream.py` | `websocket_pose_stream()`, `get_stream_status()` |
| WebSocket 管理 | `v1/src/api/websocket/connection_manager.py` | `ConnectionManager`, `WebSocketConnection` |
| 依赖注入 | `v1/src/api/dependencies.py` | `get_pose_service()`, `get_current_user()` |
| 姿态服务 | `v1/src/services/pose_service.py` | `PoseService.estimate_poses()` |
| 流服务 | `v1/src/services/stream_service.py` | `StreamService.start()` |
| 配置 | `v1/src/config/settings.py` | `Settings`, `get_settings()` |

### 4.3 关键代码片段

#### 4.3.1 API 测试核心逻辑

```python
# v1/scripts/test_api_endpoints.py:62-153
async def test_endpoint(self, method, endpoint, expected_status=200, ...):
    self.results["total_tests"] += 1
    url = f"{self.base_url}{endpoint}"
    
    start_time = time.time()
    async with self.session.request(method, url, **kwargs) as response:
        response_time = (time.time() - start_time) * 1000
        response_text = await response.text()
        
        # 状态码检查
        status_ok = response.status == expected_status
        
        test_result = {
            "test_name": test_name,
            "expected_status": expected_status,
            "actual_status": response.status,
            "response_time_ms": round(response_time, 2),
            "success": status_ok,
            ...
        }
```

#### 4.3.2 WebSocket 连接管理

```python
# v1/src/api/websocket/connection_manager.py:125-164
async def connect(self, websocket, stream_type, zone_ids=None, **config):
    client_id = str(uuid.uuid4())
    
    connection = WebSocketConnection(
        websocket=websocket,
        client_id=client_id,
        stream_type=stream_type,
        zone_ids=zone_ids,
        **config
    )
    
    self.connections[client_id] = connection
    self.connections_by_type[stream_type].add(client_id)
    
    # 按 zone 索引
    if zone_ids:
        for zone_id in zone_ids:
            self.connections_by_zone[zone_id].add(client_id)
```

#### 4.3.3 健康检查实现

```python
# v1/src/api/routers/health.py:55-189
@router.get("/health", response_model=SystemHealth)
async def health_check(request: Request):
    # 从 app state 获取服务
    hardware_service = getattr(request.app.state, 'hardware_service', None)
    pose_service = getattr(request.app.state, 'pose_service', None)
    stream_service = getattr(request.app.state, 'stream_service', None)
    
    # 检查各服务健康状态
    components = {}
    overall_status = "healthy"
    
    if hardware_service:
        hw_health = await hardware_service.health_check()
        components["hardware"] = ComponentHealth(...)
        if hw_health["status"] != "healthy":
            overall_status = "degraded"
```

---

## 五、依赖与外部交互

### 5.1 Python 依赖

#### 5.1.1 脚本直接依赖

| 包名 | 版本要求 | 用途 |
|-----|---------|------|
| aiohttp | - | 异步 HTTP 客户端 |
| websockets | - | WebSocket 客户端 |
| colorama | - | 控制台彩色输出 |

#### 5.1.2 项目依赖（被测代码）

| 包名 | 用途 |
|-----|------|
| fastapi | Web 框架 |
| uvicorn | ASGI 服务器 |
| pydantic | 数据验证 |
| pydantic-settings | 配置管理 |
| psutil | 系统指标收集 |
| torch | 姿态估计模型 |
| numpy | 数值计算 |
| sqlalchemy | 数据库 ORM |
| aiosqlite | 异步 SQLite |

### 5.2 外部系统交互

#### 5.2.1 validate-deployment.sh 交互

```
┌─────────────────────┐
│ validate-deployment │
└─────────┬───────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
┌───────┐   ┌────────┐
│kubectl│   │  curl  │
└───┬───┘   └───┬────┘
    │           │
    ▼           ▼
┌─────────────────────┐
│   Kubernetes API    │
│  - deployments      │
│  - services         │
│  - ingress          │
│  - pods             │
└─────────────────────┘
```

#### 5.2.2 validate-integration.sh 交互

```
┌─────────────────────┐
│validate-integration │
└─────────┬───────────┘
          │
    ┌─────┴─────┬──────────┐
    ▼           ▼          ▼
┌───────┐  ┌────────┐  ┌────────┐
│python3│  │  pip   │  │ pytest │
└───┬───┘  └───┬────┘  └───┬────┘
    │          │           │
    ▼          ▼           ▼
┌─────────────────────────────────┐
│         WiFi-DensePose          │
│  - Package structure            │
│  - Python imports               │
│  - Database (SQLite/PostgreSQL) │
│  - API endpoints (uvicorn)      │
└─────────────────────────────────┘
```

### 5.3 配置文件依赖

| 配置文件 | 用途 |
|---------|------|
| `v1/pyproject.toml` | 包元数据、依赖 |
| `v1/.env` | 环境变量配置 |
| K8s YAML manifests | Deployment 配置（validate-deployment.sh） |

---

## 六、风险、边界与改进建议

### 6.1 已知问题

#### 6.1.1 从测试结果中发现的问题

根据 `api_test_results_20250609_162928.json` 分析：

1. **CSIData 初始化错误**
   ```
   Error: CSIData.__init__() got an unexpected keyword argument 'raw_data'
   影响端点: /api/v1/pose/current, /api/v1/pose/analyze
   状态: 500 Internal Server Error
   ```

2. **认证失败**
   ```
   POST /api/v1/pose/analyze 返回 401
   原因: JWT authentication is not configured
   ```

3. **服务健康状态**
   ```
   Pose Service: unhealthy (CSIData 错误)
   Stream Service: unhealthy
   Hardware Service: healthy
   ```

#### 6.1.2 代码层面问题

1. **硬编码配置**
   - `test_api_endpoints.py:335` 结果文件路径硬编码为 `scripts/api_test_results_{timestamp}.json`
   - `test_monitoring.py:338` 结果文件路径硬编码为 `monitoring_test_results.json`

2. **异常处理不足**
   - WebSocket 测试中某些异常仅打印日志，未记录到结果中
   - 部分测试失败时未提供详细的错误堆栈

3. **资源清理**
   - `validate-integration.sh` 使用 `pkill` 清理进程，可能误杀其他进程

### 6.2 边界条件

| 边界场景 | 当前行为 | 风险等级 |
|---------|---------|---------|
| 服务未启动时运行测试 | 连接失败，记录错误 | 低 |
| WebSocket 连接超时 | asyncio.TimeoutError，继续执行 | 中 |
| K8s 集群不可访问 | validate-deployment.sh 失败 | 低 |
| 数据库连接失败 | 集成验证失败 | 中 |
| 并发运行多个测试实例 | 端口冲突（8888/8000） | 中 |
| 大流量测试 | 未限制请求速率 | 中 |

### 6.3 改进建议

#### 6.3.1 功能改进

1. **增加测试覆盖率**
   ```python
   # 建议添加
   - 认证流程测试（JWT token 获取/刷新）
   - 速率限制测试
   - 错误恢复测试
   - 长时间稳定性测试
   ```

2. **增强报告功能**
   ```python
   # 建议添加
   - HTML 格式测试报告
   - 趋势分析（与历史结果对比）
   - 性能基准测试
   - 可视化图表
   ```

3. **配置外部化**
   ```python
   # 建议
   - 使用配置文件或环境变量指定测试参数
   - 支持多环境配置（dev/staging/prod）
   - 可配置的测试超时时间
   ```

#### 6.3.2 代码质量改进

1. **重构建议**
   ```python
   # 当前
   results_file = f"scripts/api_test_results_{timestamp}.json"
   
   # 建议
   results_dir = os.environ.get("TEST_RESULTS_DIR", "./results")
   results_file = os.path.join(results_dir, f"api_test_results_{timestamp}.json")
   ```

2. **增加类型提示**
   ```python
   # 建议为所有函数添加完整类型提示
   async def test_endpoint(
       self,
       method: str,
       endpoint: str,
       expected_status: int = 200,
       data: Optional[Dict[str, Any]] = None,
       ...
   ) -> Dict[str, Any]:
   ```

3. **统一日志格式**
   ```python
   # 建议使用标准 logging 替代 print
   import logging
   logger = logging.getLogger(__name__)
   logger.info("Test completed: %s", test_name)
   ```

#### 6.3.3 架构改进

1. **测试框架迁移**
   - 考虑使用 pytest + pytest-asyncio 替代原生 asyncio
   - 集成 pytest-html 生成可视化报告

2. **容器化测试环境**
   ```dockerfile
   # 建议添加 Dockerfile.test
   FROM python:3.11-slim
   COPY requirements.txt .
   RUN pip install -r requirements.txt
   COPY . .
   CMD ["python", "-m", "pytest", "v1/scripts/"]
   ```

3. **CI/CD 集成**
   ```yaml
   # 建议添加 .github/workflows/test.yml
   - name: Run API Tests
     run: |
       cd v1
       python scripts/test_api_endpoints.py
   - name: Upload Test Results
     uses: actions/upload-artifact@v3
     with:
       path: v1/scripts/api_test_results_*.json
   ```

### 6.4 安全建议

1. **敏感信息处理**
   - 测试结果中可能包含敏感配置，建议添加脱敏处理
   - 认证测试使用专门的测试账号

2. **资源隔离**
   - 集成测试使用独立的测试数据库
   - 避免在生产环境运行验证脚本

---

## 七、附录

### 7.1 脚本执行示例

```bash
# API 测试
cd v1
python scripts/test_api_endpoints.py

# 监控测试
python scripts/test_monitoring.py http://localhost:8000

# WebSocket 测试
python scripts/test_websocket_streaming.py

# 部署验证
./scripts/validate-deployment.sh

# 集成验证
./scripts/validate-integration.sh
```

### 7.2 相关文档引用

| 文档 | 路径 | 说明 |
|-----|------|------|
| API 路由 | `v1/src/api/routers/*.py` | REST API 实现 |
| WebSocket 管理 | `v1/src/api/websocket/*.py` | 连接管理实现 |
| 服务层 | `v1/src/services/*.py` | 业务逻辑实现 |
| 配置 | `v1/src/config/settings.py` | 应用配置 |
| 集成测试 | `v1/tests/integration/*.py` | 单元/集成测试 |

### 7.3 历史测试结果摘要

基于 `api_test_results_20250609_162928.json`:

| 指标 | 数值 |
|-----|------|
| 总测试数 | 26 |
| 通过 | 18 (69.2%) |
| 失败 | 8 (30.8%) |
| 平均响应时间 | ~50ms (成功请求) |
| 主要失败原因 | CSIData 错误、认证失败 |

---

*文档生成时间: 2026-04-05*
*研究范围: v1/scripts/ 目录及其依赖*
