# test_api_endpoints.py 研究文档

## 场景与职责

`test_api_endpoints.py` 是 WiFi-DensePose API 的集成测试套件，基于 London School TDD 原则设计。该测试文件验证 REST API 端点的功能正确性、错误处理和认证授权机制，通过 "should_fail_initially" 模式驱动 API 实现。

### 核心职责
1. **端点功能测试**: 验证 Health、Pose、Stream 等端点的基本功能
2. **错误处理测试**: 验证服务故障时的错误响应
3. **认证授权测试**: 验证 JWT 认证和权限控制
4. **请求验证测试**: 验证输入参数校验

## 功能点目的

### 1. Health 端点测试
- **目的**: 验证系统健康检查功能
- **端点**: `/health/health`, `/health/ready`, `/health/live`, `/health/version`
- **预期**: 返回 200 状态码和正确的 JSON 结构

### 2. Pose 端点测试
- **目的**: 验证姿态估计相关 API
- **端点**: `/pose/current`, `/pose/analyze`, `/pose/zones/{zone_id}/occupancy`, `/pose/zones/summary`
- **预期**: 正确处理 GET/POST 请求，返回姿态数据

### 3. Stream 端点测试
- **目的**: 验证流服务管理 API
- **端点**: `/stream/status`, `/stream/start`, `/stream/stop`
- **预期**: 控制流服务的启停和状态查询

### 4. 错误处理测试
- **目的**: 验证服务故障时的优雅降级
- **场景**: 服务不可用、依赖故障
- **预期**: 返回适当的错误状态码和消息

### 5. 认证与验证测试
- **目的**: 验证安全机制
- **场景**: JWT 认证、权限检查、输入验证
- **预期**: 401/403/422 状态码的正确返回

## 具体技术实现

### 测试架构

```
┌─────────────────────────────────────────────────────────────┐
│                    TestAPIEndpoints                         │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - app: FastAPI 应用实例                                   │
│    - mock_pose_service: 模拟姿态服务                         │
│    - mock_stream_service: 模拟流服务                         │
│    - mock_hardware_service: 模拟硬件服务                     │
│    - mock_user: 模拟认证用户                                 │
│    - client: 配置好的 TestClient                             │
├─────────────────────────────────────────────────────────────┤
│  Test Methods:                                              │
│    - test_health_check_endpoint_should_fail_initially       │
│    - test_readiness_check_endpoint_should_fail_initially    │
│    - test_liveness_check_endpoint_should_fail_initially     │
│    - test_version_info_endpoint_should_fail_initially       │
│    - test_pose_current_endpoint_should_fail_initially       │
│    - test_pose_analyze_endpoint_should_fail_initially       │
│    - test_zone_occupancy_endpoint_should_fail_initially     │
│    - test_zones_summary_endpoint_should_fail_initially      │
│    - test_stream_status_endpoint_should_fail_initially      │
│    - test_stream_start_endpoint_should_fail_initially       │
│    - test_stream_stop_endpoint_should_fail_initially        │
└─────────────────────────────────────────────────────────────┘
```

### 关键代码结构

**Fixture 配置**:
```python
@pytest.fixture
def client(self, app, mock_pose_service, mock_stream_service, 
           mock_hardware_service, mock_user):
    """Create test client with mocked dependencies."""
    app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
    app.dependency_overrides[get_stream_service] = lambda: mock_stream_service
    app.dependency_overrides[get_hardware_service] = lambda: mock_hardware_service
    app.dependency_overrides[get_current_user] = lambda: mock_user
    
    with TestClient(app) as client:
        yield client
```

**Mock 服务定义**:
```python
@pytest.fixture
def mock_pose_service(self):
    """Mock pose service."""
    service = AsyncMock()
    service.health_check.return_value = {
        "status": "healthy",
        "message": "Service operational",
        "uptime_seconds": 3600.0,
        "metrics": {"processed_frames": 1000}
    }
    service.is_ready.return_value = True
    service.estimate_poses.return_value = {
        "timestamp": datetime.utcnow(),
        "frame_id": "test-frame-001",
        "persons": [],
        "zone_summary": {"zone1": 0},
        "processing_time_ms": 50.0,
        "metadata": {}
    }
    return service
```

### 测试类结构

| 测试类 | 职责 | 测试方法数 |
|-------|------|-----------|
| `TestAPIEndpoints` | 基础端点功能测试 | 11 |
| `TestAPIErrorHandling` | 错误处理场景 | 1 |
| `TestAPIAuthentication` | 认证流程测试 | 1 |
| `TestAPIValidation` | 输入验证测试 | 2 |

## 关键代码路径与文件引用

### 被测代码
| 文件路径 | 用途 |
|---------|------|
| `v1/src/api/routers/health.py` | Health 端点实现 |
| `v1/src/api/routers/pose.py` | Pose 端点实现 |
| `v1/src/api/routers/stream.py` | Stream 端点实现 |
| `v1/src/api/dependencies.py` | 依赖注入配置 |

### 依赖模块详细说明

**health.py**:
- `health_check()`: 综合健康检查，返回组件状态
- `readiness_check()`: 就绪检查，验证服务可用性
- `liveness_check()`: 存活检查，简单心跳
- `get_version_info()`: 版本信息

**pose.py**:
- `get_current_pose_estimation()`: 当前姿态估计
- `analyze_pose_data()`: 自定义参数分析
- `get_zone_occupancy()`: 区域占用查询
- `get_zones_summary()`: 区域汇总

**stream.py**:
- `get_stream_status()`: 流状态查询
- `start_streaming()`: 启动流服务
- `stop_streaming()`: 停止流服务

**dependencies.py**:
- `get_pose_service()`: 姿态服务依赖
- `get_stream_service()`: 流服务依赖
- `get_hardware_service()`: 硬件服务依赖
- `get_current_user()`: 当前用户依赖

## 依赖与外部交互

### 测试框架依赖
| 依赖项 | 用途 | 版本 |
|-------|------|------|
| pytest | 测试框架 | - |
| fastapi.testclient | 测试客户端 | - |
| httpx | HTTP 客户端 | - |
| unittest.mock | Mock 工具 | - |

### FastAPI 依赖
```python
from fastapi.testclient import TestClient
from fastapi import FastAPI
from src.api.dependencies import (
    get_pose_service,
    get_stream_service,
    get_hardware_service,
    get_current_user
)
```

### Mock 数据示例

**Mock 用户**:
```python
{
    "id": "test-user-001",
    "username": "testuser",
    "email": "test@example.com",
    "is_admin": False,
    "is_active": True,
    "permissions": ["read", "write"]
}
```

**Pose 分析请求**:
```python
{
    "zone_ids": ["zone1", "zone2"],
    "confidence_threshold": 0.7,
    "max_persons": 10,
    "include_keypoints": True,
    "include_segmentation": False
}
```

## 风险、边界与改进建议

### 已知风险

**1. 测试驱动开发模式**
- **风险**: 测试设计为 "should_fail_initially"，初始运行会失败
- **影响**: CI/CD 集成时需要特殊处理
- **缓解**: 实现对应端点后测试通过

**2. Mock 依赖完整性**
- **风险**: Mock 服务与实际服务行为可能不一致
- **影响**: 测试通过但生产环境失败
- **缓解**: 定期更新 Mock 以匹配实际服务

**3. 异步测试覆盖**
- **风险**: 部分异步场景可能测试不足
- **影响**: 并发问题未被发现
- **缓解**: 添加 `@pytest.mark.asyncio` 装饰器

### 边界条件

| 边界条件 | 测试覆盖 |
|---------|---------|
| 无效认证令牌 | `test_authenticated_endpoint_access_should_fail_initially` |
| 无效置信度阈值 (>1.0) | `test_invalid_confidence_threshold_should_fail_initially` |
| 无效 max_persons (0) | `test_invalid_max_persons_should_fail_initially` |
| 服务故障 | `test_health_check_with_failing_service_should_fail_initially` |

### 改进建议

**1. 增加异步测试**
```python
@pytest.mark.asyncio
async def test_async_endpoint(self, client):
    """Test async endpoint behavior."""
    response = await client.get("/async-endpoint")
    assert response.status_code == 200
```

**2. 参数化测试**
```python
@pytest.mark.parametrize("endpoint,expected_status", [
    ("/health/health", 200),
    ("/health/ready", 200),
    ("/health/live", 200),
])
def test_health_endpoints(self, client, endpoint, expected_status):
    """Test all health endpoints."""
    response = client.get(endpoint)
    assert response.status_code == expected_status
```

**3. 集成真实服务**
```python
@pytest.fixture
def real_services(app):
    """Use real services instead of mocks for integration tests."""
    # Clear overrides to use real implementations
    app.dependency_overrides.clear()
    yield
```

**4. 性能测试**
```python
def test_api_response_time(self, client):
    """Test API response time under load."""
    import time
    start = time.time()
    response = client.get("/health")
    elapsed = time.time() - start
    assert elapsed < 0.1  # 100ms threshold
```

**5. 契约测试**
```python
def test_api_contract(self, client):
    """Verify API contract matches OpenAPI spec."""
    response = client.get("/openapi.json")
    spec = response.json()
    # Validate endpoints match spec
```
