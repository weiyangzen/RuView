# test_api_endpoints.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`test_api_endpoints.py` 是 WiFi-DensePose 项目的 API 端点集成测试文件，位于 `v1/tests/integration/` 目录下。该文件采用 **London School TDD（测试驱动开发）** 原则编写，所有测试初始状态为失败（`should_fail_initially`），驱动开发者实现对应功能。

### 1.2 核心职责
- **端点功能验证**：验证 Health、Pose、Stream 三大类 API 端点的正确性
- **依赖注入测试**：测试 FastAPI 依赖注入系统的正确配置
- **错误处理验证**：验证服务故障时的错误响应行为
- **认证授权测试**：验证 JWT 认证和权限控制的集成
- **请求校验测试**：验证 Pydantic 模型校验的正确性

### 1.3 测试策略
该文件采用 **Mock-based Integration Testing** 策略：
- 使用 `AsyncMock` 和 `MagicMock` 模拟服务层
- 使用 `TestClient` 进行 HTTP 级别的集成测试
- 通过 `app.dependency_overrides` 注入模拟依赖

---

## 2. 功能点目的

### 2.1 Health 端点测试 (TestAPIEndpoints)
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_health_check_endpoint_should_fail_initially` | 验证健康检查端点 | 返回 200，包含 status/components/system_metrics |
| `test_readiness_check_endpoint_should_fail_initially` | 验证就绪检查端点 | 返回 200，包含 ready/checks |
| `test_liveness_check_endpoint_should_fail_initially` | 验证存活检查端点 | 返回 200，status=alive |
| `test_version_info_endpoint_should_fail_initially` | 验证版本信息端点 | 返回 200，包含 name/version/environment |

### 2.2 Pose 端点测试 (TestAPIEndpoints)
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_pose_current_endpoint_should_fail_initially` | 验证当前姿态估计 | 返回 200，包含 timestamp/frame_id/persons/zone_summary |
| `test_pose_analyze_endpoint_should_fail_initially` | 验证姿态分析 | POST 请求，返回分析结果 |
| `test_zone_occupancy_endpoint_should_fail_initially` | 验证区域占用查询 | 返回 zone_id/current_occupancy |
| `test_zones_summary_endpoint_should_fail_initially` | 验证区域汇总 | 返回 total_persons/zones |

### 2.3 Stream 端点测试 (TestAPIEndpoints)
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_stream_status_endpoint_should_fail_initially` | 验证流状态查询 | 返回 is_active/connected_clients |
| `test_stream_start_endpoint_should_fail_initially` | 验证流启动 | POST 请求，返回成功消息 |
| `test_stream_stop_endpoint_should_fail_initially` | 验证流停止 | POST 请求，返回成功消息 |

### 2.4 错误处理测试 (TestAPIErrorHandling)
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_health_check_with_failing_service_should_fail_initially` | 验证服务故障时的降级响应 | 返回 200，status=unhealthy，组件状态详细 |

### 2.5 认证测试 (TestAPIAuthentication)
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_authenticated_endpoint_access_should_fail_initially` | 验证认证端点访问 | 带认证信息请求成功 |

### 2.6 请求校验测试 (TestAPIValidation)
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_invalid_confidence_threshold_should_fail_initially` | 验证置信度阈值校验 | confidence_threshold > 1.0 返回 422 |
| `test_invalid_max_persons_should_fail_initially` | 验证人数限制校验 | max_persons < 1 返回 422 |

---

## 3. 具体技术实现

### 3.1 测试架构
```
┌─────────────────────────────────────────────────────────────┐
│                    TestAPIEndpoints                         │
├─────────────────────────────────────────────────────────────┤
│  Fixtures                                                   │
│  ├── app()              # FastAPI 应用实例                  │
│  ├── mock_pose_service  # 模拟姿态服务                      │
│  ├── mock_stream_service # 模拟流服务                       │
│  ├── mock_hardware_service # 模拟硬件服务                   │
│  ├── mock_user          # 模拟认证用户                      │
│  └── client()           # TestClient 实例                   │
├─────────────────────────────────────────────────────────────┤
│  Test Methods (12个测试方法)                                │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Fixture 实现详解

#### 3.2.1 App Fixture (行 31-38)
```python
@pytest.fixture
def app(self):
    """Create FastAPI app with test dependencies."""
    app = FastAPI()
    app.include_router(health_router, prefix="/health", tags=["health"])
    app.include_router(pose_router, prefix="/pose", tags=["pose"])
    app.include_router(stream_router, prefix="/stream", tags=["stream"])
    return app
```

#### 3.2.2 Mock Service Fixtures (行 40-90)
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

#### 3.2.3 Client Fixture (行 104-113)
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

### 3.3 依赖注入系统

#### 3.3.1 被覆盖的依赖项 (src/api/dependencies.py)
| 依赖函数 | 用途 | 返回值 |
|----------|------|--------|
| `get_pose_service` | 获取姿态服务实例 | `PoseService` |
| `get_stream_service` | 获取流服务实例 | `StreamService` |
| `get_hardware_service` | 获取硬件服务实例 | `HardwareService` |
| `get_current_user` | 获取当前认证用户 | `Dict[str, Any]` |

#### 3.3.2 依赖注入代码 (dependencies.py:24-58)
```python
@lru_cache()
def get_pose_service() -> PoseService:
    """Get pose service instance."""
    settings = get_settings()
    domain_config = get_domain_config()
    return PoseService(settings=settings, domain_config=domain_config)

@lru_cache()
def get_stream_service() -> StreamService:
    """Get stream service instance."""
    settings = get_settings()
    domain_config = get_domain_config()
    return StreamService(settings=settings, domain_config=domain_config)

@lru_cache()
def get_hardware_service() -> HardwareService:
    """Get hardware service instance."""
    settings = get_settings()
    domain_config = get_domain_config()
    return HardwareService(settings=settings, domain_config=domain_config)
```

### 3.4 路由端点实现

#### 3.4.1 Health Router (src/api/routers/health.py:54-188)
```python
@router.get("/health", response_model=SystemHealth)
async def health_check(request: Request):
    """Comprehensive system health check."""
    # 获取服务实例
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
    
    # 返回系统健康状态
    return SystemHealth(
        status=overall_status,
        timestamp=timestamp,
        components=components,
        system_metrics=system_metrics
    )
```

#### 3.4.2 Pose Router (src/api/routers/pose.py:115-141)
```python
@router.get("/current", response_model=PoseEstimationResponse)
async def get_current_pose_estimation(
    request: PoseEstimationRequest = Depends(),
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Optional[Dict] = Depends(get_current_user)
):
    """Get current pose estimation from WiFi signals."""
    result = await pose_service.estimate_poses(
        zone_ids=request.zone_ids,
        confidence_threshold=request.confidence_threshold,
        max_persons=request.max_persons,
        include_keypoints=request.include_keypoints,
        include_segmentation=request.include_segmentation
    )
    return PoseEstimationResponse(**result)
```

#### 3.4.3 Stream Router (src/api/routers/stream.py:268-298)
```python
@router.get("/status", response_model=StreamStatus)
async def get_stream_status(
    stream_service: StreamService = Depends(get_stream_service)
):
    """Get current streaming status."""
    status = await stream_service.get_status()
    connections = await connection_manager.get_connection_stats()
    
    return StreamStatus(
        is_active=status.get("running", False),
        connected_clients=connections.get("total_clients", ...),
        streams=[...],
        uptime_seconds=uptime_seconds
    )
```

### 3.5 请求/响应模型

#### 3.5.1 PoseEstimationRequest (pose.py:27-55)
```python
class PoseEstimationRequest(BaseModel):
    zone_ids: Optional[List[str]] = None
    confidence_threshold: Optional[float] = Field(default=None, ge=0.0, le=1.0)
    max_persons: Optional[int] = Field(default=None, ge=1, le=50)
    include_keypoints: bool = True
    include_segmentation: bool = False
```

#### 3.5.2 PoseEstimationResponse (pose.py:82-91)
```python
class PoseEstimationResponse(BaseModel):
    timestamp: datetime
    frame_id: str
    persons: List[PersonPose]
    zone_summary: Dict[str, int]
    processing_time_ms: float
    metadata: Dict[str, Any] = default_factory=dict
```

#### 3.5.3 SystemHealth (health.py:35-43)
```python
class SystemHealth(BaseModel):
    status: str
    timestamp: datetime
    uptime_seconds: float
    components: Dict[str, ComponentHealth]
    system_metrics: Dict[str, Any]
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件结构
```
v1/tests/integration/test_api_endpoints.py
├── TestAPIEndpoints (主测试类)
│   ├── Fixtures (6个)
│   └── Test Methods (12个)
├── TestAPIErrorHandling (错误处理测试)
│   └── Fixtures & Tests
├── TestAPIAuthentication (认证测试)
│   └── Fixtures & Tests
└── TestAPIValidation (校验测试)
    └── Fixtures & Tests
```

### 4.2 被测代码路径
| 测试文件 | 被测代码 | 关系 |
|----------|----------|------|
| `test_api_endpoints.py` | `src/api/routers/health.py` | 测试 Health 端点 |
| `test_api_endpoints.py` | `src/api/routers/pose.py` | 测试 Pose 端点 |
| `test_api_endpoints.py` | `src/api/routers/stream.py` | 测试 Stream 端点 |
| `test_api_endpoints.py` | `src/api/dependencies.py` | 测试依赖注入 |

### 4.3 核心代码引用

#### 4.3.1 Health Check 端点 (health.py:54-188)
```python
@router.get("/health", response_model=SystemHealth)
async def health_check(request: Request):
    """Comprehensive system health check."""
    # 获取服务
    hardware_service = getattr(request.app.state, 'hardware_service', None)
    pose_service = getattr(request.app.state, 'pose_service', None)
    stream_service = getattr(request.app.state, 'stream_service', None)
    
    # 检查各组件
    components = {}
    overall_status = "healthy"
    
    # Hardware service check
    if hardware_service:
        try:
            hw_health = await hardware_service.health_check()
            components["hardware"] = ComponentHealth(...)
        except Exception as e:
            components["hardware"] = ComponentHealth(status="unhealthy", ...)
    
    return SystemHealth(...)
```

#### 4.3.2 Readiness Check 端点 (health.py:191-247)
```python
@router.get("/ready", response_model=ReadinessCheck)
async def readiness_check(request: Request):
    """Check if system is ready to serve requests."""
    checks = {}
    
    # Check services availability
    if hasattr(request.app.state, 'pose_service'):
        checks["pose_ready"] = await request.app.state.pose_service.is_ready()
    
    if hasattr(request.app.state, 'stream_service'):
        checks["stream_ready"] = await request.app.state.stream_service.is_ready()
    
    # System resources
    checks["memory_available"] = check_memory_availability()
    checks["disk_space_available"] = check_disk_space()
    
    ready = True  # Basic readiness
    
    return ReadinessCheck(ready=ready, checks=checks, ...)
```

#### 4.3.3 Pose Analyze 端点 (pose.py:144-178)
```python
@router.post("/analyze", response_model=PoseEstimationResponse)
async def analyze_pose_data(
    request: PoseEstimationRequest,
    background_tasks: BackgroundTasks,
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Dict = Depends(require_auth)
):
    """Trigger pose analysis with custom parameters."""
    result = await pose_service.analyze_with_params(
        zone_ids=request.zone_ids,
        confidence_threshold=request.confidence_threshold,
        ...
    )
    
    # Background task for segmentation
    if request.include_segmentation:
        background_tasks.add_task(
            pose_service.process_segmentation_data,
            result["frame_id"]
        )
    
    return PoseEstimationResponse(**result)
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖
```python
# 测试框架
import pytest
from fastapi.testclient import TestClient
from unittest.mock import AsyncMock, MagicMock

# FastAPI
from fastapi import FastAPI
import httpx

# 被测模块
from src.api.dependencies import (
    get_pose_service,
    get_stream_service,
    get_hardware_service,
    get_current_user
)
from src.api.routers.health import router as health_router
from src.api.routers.pose import router as pose_router
from src.api.routers.stream import router as stream_router
```

### 5.2 服务层依赖
| 服务 | 模拟方法 | 实际实现位置 |
|------|----------|--------------|
| PoseService | `AsyncMock` | `src/services/pose_service.py` |
| StreamService | `AsyncMock` | `src/services/stream_service.py` |
| HardwareService | `AsyncMock` | `src/services/hardware_service.py` |

### 5.3 外部服务交互
测试中使用 Mock 对象隔离外部依赖：
- 数据库访问 → Mock
- 硬件接口 → Mock
- 外部 API → Mock

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 测试覆盖风险
- **Mock 过度使用**：测试仅验证接口契约，不验证实际业务逻辑
- **状态同步问题**：Mock 返回值与实际服务行为可能不一致
- **异步测试复杂性**：`AsyncMock` 可能掩盖真实的异步问题

#### 6.1.2 集成风险
- **路由前缀不一致**：测试中使用 `/health/health`，实际可能为 `/health`
- **依赖注入失败**：`dependency_overrides` 配置错误导致测试通过但生产失败
- **Pydantic 模型不匹配**：请求/响应模型变更未同步更新测试

### 6.2 边界条件

| 边界条件 | 测试覆盖 | 风险等级 |
|----------|----------|----------|
| 服务返回 None | 未覆盖 | 中 |
| 数据库连接超时 | 未覆盖 | 高 |
| 并发请求处理 | 未覆盖 | 高 |
| 大负载响应 | 未覆盖 | 中 |
| 认证令牌过期 | 部分覆盖 | 中 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **添加边界测试**
   ```python
   def test_health_check_with_none_service(self, client):
       """Test health check when service returns None."""
       mock_pose_service.health_check.return_value = None
       response = client.get("/health/health")
       assert response.status_code == 503
   ```

2. **添加并发测试**
   ```python
   import asyncio
   
   async def test_concurrent_health_checks(self, client):
       """Test concurrent health check requests."""
       tasks = [client.get("/health/health") for _ in range(10)]
       responses = await asyncio.gather(*tasks)
       assert all(r.status_code == 200 for r in responses)
   ```

3. **添加性能基准测试**
   ```python
   def test_health_check_response_time(self, client):
       """Test health check responds within 100ms."""
       import time
       start = time.time()
       response = client.get("/health/health")
       elapsed = time.time() - start
       assert elapsed < 0.1
   ```

#### 6.3.2 中期改进
1. **契约测试**：使用 Pact 或类似工具验证服务间契约
2. **端到端测试**：添加真实数据库和服务的集成测试
3. **混沌测试**：模拟服务故障和网络分区

#### 6.3.3 长期改进
1. **测试数据工厂**：使用 Factory Boy 生成测试数据
2. **API 文档测试**：验证 OpenAPI 文档与实际端点一致
3. **安全测试**：添加 OWASP Top 10 相关测试

### 6.4 测试运行建议

```bash
# 运行所有 API 测试
pytest v1/tests/integration/test_api_endpoints.py -v

# 运行特定测试类
pytest v1/tests/integration/test_api_endpoints.py::TestAPIEndpoints -v

# 运行失败测试（TDD 模式）
pytest v1/tests/integration/test_api_endpoints.py --tb=short

# 生成覆盖率报告
pytest v1/tests/integration/test_api_endpoints.py --cov=src.api --cov-report=html
```

---

## 7. 相关文档与资源

- **FastAPI Testing**: https://fastapi.tiangolo.com/tutorial/testing/
- **pytest-asyncio**: https://pytest-asyncio.readthedocs.io/
- **London School TDD**: 测试驱动开发经典方法
- `src/api/dependencies.py`: 依赖注入实现
- `src/api/routers/health.py`: Health 端点实现
- `src/api/routers/pose.py`: Pose 端点实现
- `src/api/routers/stream.py`: Stream 端点实现
