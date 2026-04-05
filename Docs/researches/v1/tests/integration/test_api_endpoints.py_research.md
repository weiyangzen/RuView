# test_api_endpoints.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`v1/tests/integration/test_api_endpoints.py` 是WiFi-DensePose API的**集成测试套件**，采用London School TDD（测试驱动开发）方法论。测试设计遵循"测试先行，驱动实现"的原则，所有测试初始状态为失败，驱动开发者实现对应功能。

### 1.2 核心职责
- **端点覆盖测试**：验证Health、Pose、Stream三大路由的所有端点
- **依赖注入测试**：验证FastAPI依赖注入系统（服务Mock）
- **错误处理测试**：验证异常场景下的API行为
- **认证授权测试**：验证JWT认证流程
- **请求验证测试**：验证Pydantic模型校验

### 1.3 测试哲学
```
London School TDD 原则：
1. 测试应该失败（初始状态）
2. 测试驱动实现（红-绿-重构循环）
3. 测试即文档（描述期望行为）
4. 隔离外部依赖（使用Mock）
```

---

## 2. 功能点目的

### 2.1 测试类结构
```
TestAPIEndpoints              # 核心端点测试
├── Health端点测试
│   ├── test_health_check_endpoint_should_fail_initially
│   ├── test_readiness_check_endpoint_should_fail_initially
│   ├── test_liveness_check_endpoint_should_fail_initially
│   └── test_version_info_endpoint_should_fail_initially
├── Pose端点测试
│   ├── test_pose_current_endpoint_should_fail_initially
│   ├── test_pose_analyze_endpoint_should_fail_initially
│   ├── test_zone_occupancy_endpoint_should_fail_initially
│   └── test_zones_summary_endpoint_should_fail_initially
└── Stream端点测试
    ├── test_stream_status_endpoint_should_fail_initially
    ├── test_stream_start_endpoint_should_fail_initially
    └── test_stream_stop_endpoint_should_fail_initially

TestAPIErrorHandling          # 错误处理测试
└── test_health_check_with_failing_service_should_fail_initially

TestAPIAuthentication         # 认证测试
└── test_authenticated_endpoint_access_should_fail_initially

TestAPIValidation             # 请求验证测试
├── test_invalid_confidence_threshold_should_fail_initially
└── test_invalid_max_persons_should_fail_initially
```

### 2.2 测试覆盖矩阵
| 端点 | 方法 | 测试目的 | 期望状态码 |
|------|------|----------|------------|
| `/health/health` | GET | 系统健康检查 | 200 |
| `/health/ready` | GET | 就绪探针 | 200 |
| `/health/live` | GET | 存活探针 | 200 |
| `/health/version` | GET | 版本信息 | 200 |
| `/pose/current` | GET | 当前姿态估计 | 200 |
| `/pose/analyze` | POST | 自定义姿态分析 | 200 |
| `/pose/zones/{id}/occupancy` | GET | 区域占用率 | 200 |
| `/pose/zones/summary` | GET | 区域汇总 | 200 |
| `/stream/status` | GET | 流状态 | 200 |
| `/stream/start` | POST | 启动流 | 200 |
| `/stream/stop` | POST | 停止流 | 200 |

---

## 3. 具体技术实现

### 3.1 测试基础设施

#### 3.1.1 Fixture定义
```python
@pytest.fixture
def app(self):
    """创建带测试依赖的FastAPI应用"""
    app = FastAPI()
    app.include_router(health_router, prefix="/health", tags=["health"])
    app.include_router(pose_router, prefix="/pose", tags=["pose"])
    app.include_router(stream_router, prefix="/stream", tags=["stream"])
    return app

@pytest.fixture
def mock_pose_service(self):
    """Mock姿态服务"""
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

@pytest.fixture
def client(self, app, mock_pose_service, mock_stream_service, 
           mock_hardware_service, mock_user):
    """创建带Mock依赖的测试客户端"""
    app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
    app.dependency_overrides[get_stream_service] = lambda: mock_stream_service
    app.dependency_overrides[get_hardware_service] = lambda: mock_hardware_service
    app.dependency_overrides[get_current_user] = lambda: mock_user
    
    with TestClient(app) as client:
        yield client
```

#### 3.1.2 依赖注入覆盖机制
```python
# FastAPI依赖注入覆盖
app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
app.dependency_overrides[get_stream_service] = lambda: mock_stream_service
app.dependency_overrides[get_hardware_service] = lambda: mock_hardware_service
app.dependency_overrides[get_current_user] = lambda: mock_user
```

### 3.2 典型测试用例

#### 3.2.1 Health端点测试
```python
def test_health_check_endpoint_should_fail_initially(self, client):
    """测试健康检查端点 - 初始应失败"""
    response = client.get("/health/health")
    
    # 此断言初始会失败，驱动实现端点
    assert response.status_code == 200
    assert "status" in response.json()
    assert "components" in response.json()
    assert "system_metrics" in response.json()
```

#### 3.2.2 Pose分析端点测试
```python
def test_pose_analyze_endpoint_should_fail_initially(self, client):
    """测试姿态分析端点 - 初始应失败"""
    request_data = {
        "zone_ids": ["zone1", "zone2"],
        "confidence_threshold": 0.7,
        "max_persons": 10,
        "include_keypoints": True,
        "include_segmentation": False
    }
    
    response = client.post("/pose/analyze", json=request_data)
    
    assert response.status_code == 200
    data = response.json()
    assert "timestamp" in data
    assert "persons" in data
```

#### 3.2.3 验证测试
```python
def test_invalid_confidence_threshold_should_fail_initially(self, validation_app):
    """测试无效置信度阈值验证 - 初始应失败"""
    with TestClient(validation_app) as client:
        response = client.post("/pose/analyze", json={
            "confidence_threshold": 1.5,  # 无效: > 1.0
            "include_keypoints": True
        })
        
        assert response.status_code == 422
        assert "validation error" in response.json()["detail"][0]["msg"].lower()
```

### 3.3 错误场景测试
```python
def test_health_check_with_failing_service_should_fail_initially(self, app_with_failing_services):
    """测试服务失败时的健康检查"""
    with TestClient(app_with_failing_services) as client:
        response = client.get("/health/health")
        
        assert response.status_code == 200
        data = response.json()
        assert data["status"] == "unhealthy"
        assert "hardware" in data["components"]
        assert data["components"]["pose"]["status"] == "unhealthy"
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图
```
test_api_endpoints.py
├── FastAPI测试基础设施
│   ├── fastapi.testclient.TestClient
│   ├── fastapi.FastAPI
│   └── pytest fixtures
├── API路由（被测试对象）
│   ├── src.api.routers.health (health_router)
│   ├── src.api.routers.pose (pose_router)
│   └── src.api.routers.stream (stream_router)
├── 依赖注入（被覆盖）
│   ├── src.api.dependencies.get_pose_service
│   ├── src.api.dependencies.get_stream_service
│   ├── src.api.dependencies.get_hardware_service
│   └── src.api.dependencies.get_current_user
└── 服务Mock
    ├── mock_pose_service (AsyncMock)
    ├── mock_stream_service (AsyncMock)
    ├── mock_hardware_service (AsyncMock)
    └── mock_user (dict)
```

### 4.2 关键文件路径
| 文件 | 路径 | 用途 |
|------|------|------|
| 测试文件 | `v1/tests/integration/test_api_endpoints.py` | 集成测试套件 |
| Health路由 | `v1/src/api/routers/health.py` | 健康检查端点实现 |
| Pose路由 | `v1/src/api/routers/pose.py` | 姿态估计端点实现 |
| Stream路由 | `v1/src/api/routers/stream.py` | 流处理端点实现 |
| 依赖注入 | `v1/src/api/dependencies.py` | 服务依赖定义 |

### 4.3 路由实现详情

#### Health路由 (`v1/src/api/routers/health.py`)
```python
router = APIRouter()

@router.get("/health", response_model=SystemHealth)
async def health_check(request: Request):
    """综合系统健康检查"""
    # 检查硬件、姿态、流服务状态
    # 返回SystemHealth模型

@router.get("/ready", response_model=ReadinessCheck)
async def readiness_check(request: Request):
    """系统就绪检查"""
    # 检查服务就绪状态

@router.get("/live")
async def liveness_check():
    """简单存活检查"""
    return {"status": "alive", "timestamp": datetime.utcnow().isoformat()}

@router.get("/version")
async def get_version_info():
    """版本信息"""
    settings = get_settings()
    return {"name": settings.app_name, "version": settings.version, ...}
```

#### Pose路由 (`v1/src/api/routers/pose.py`)
```python
@router.get("/current", response_model=PoseEstimationResponse)
async def get_current_pose_estimation(
    request: PoseEstimationRequest = Depends(),
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Optional[Dict] = Depends(get_current_user)
):
    """获取当前姿态估计"""

@router.post("/analyze", response_model=PoseEstimationResponse)
async def analyze_pose_data(
    request: PoseEstimationRequest,
    background_tasks: BackgroundTasks,
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Dict = Depends(require_auth)
):
    """触发自定义姿态分析"""

@router.get("/zones/{zone_id}/occupancy")
async def get_zone_occupancy(
    zone_id: str,
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Optional[Dict] = Depends(get_current_user)
):
    """获取特定区域占用率"""
```

---

## 5. 依赖与外部交互

### 5.1 测试依赖
| 依赖 | 版本 | 用途 |
|------|------|------|
| pytest | ^7.0 | 测试框架 |
| pytest-asyncio | ^0.21 | 异步测试支持 |
| fastapi | ^0.100 | API框架 |
| httpx | ^0.24 | HTTP客户端（TestClient底层） |
| unittest.mock | 内置 | Mock对象 |

### 5.2 被测服务接口

#### PoseService接口
```python
class PoseService:
    async def health_check(self) -> Dict[str, Any]:
        return {
            "status": "healthy|unhealthy",
            "message": str,
            "uptime_seconds": float,
            "metrics": Dict
        }
    
    async def is_ready(self) -> bool:
        """服务是否就绪"""
    
    async def estimate_poses(self, **kwargs) -> Dict[str, Any]:
        """姿态估计"""
```

#### StreamService接口
```python
class StreamService:
    async def health_check(self) -> Dict[str, Any]
    async def is_ready(self) -> bool
    async def get_status(self) -> Dict[str, Any]
    async def is_active(self) -> bool
```

#### HardwareService接口
```python
class HardwareService:
    async def health_check(self) -> Dict[str, Any]
    async def is_ready(self) -> bool
```

### 5.3 测试执行流程
```
1. pytest收集测试
   └── 发现TestAPIEndpoints等测试类

2. 执行fixture
   ├── app() -> 创建FastAPI实例
   ├── mock_pose_service() -> 创建Mock
   ├── mock_stream_service() -> 创建Mock
   ├── mock_hardware_service() -> 创建Mock
   ├── mock_user() -> 创建用户字典
   └── client() -> 创建TestClient并覆盖依赖

3. 执行测试用例
   ├── 发送HTTP请求（通过TestClient）
   ├── 验证响应状态码
   └── 验证响应数据结构

4. 清理
   └── TestClient上下文退出
```

---

## 6. 风险、边界与改进建议

### 6.1 当前测试限制

#### 6.1.1 测试范围限制
| 限制 | 说明 | 影响 |
|------|------|------|
| 仅测试路由层 | 服务层使用Mock | 无法发现服务层集成问题 |
| 无数据库测试 | 未使用真实数据库 | 无法发现ORM/查询问题 |
| 无WebSocket测试 | 仅测试HTTP端点 | 流功能覆盖不完整 |
| 静态Mock数据 | Mock返回值固定 | 无法测试动态行为 |

#### 6.1.2 测试命名约定
测试命名遵循`test_<功能>_<条件>_should_fail_initially`模式，明确表达：
- 测试目标功能
- 测试条件/场景
- 初始期望（失败）

### 6.2 边界条件

#### 6.2.1 输入验证边界
```python
# 置信度阈值边界
confidence_threshold: Optional[float] = Field(
    default=None,
    ge=0.0,  # >= 0
    le=1.0,  # <= 1
)

# 最大人数边界
max_persons: Optional[int] = Field(
    default=None,
    ge=1,    # >= 1
    le=50,   # <= 50
)
```

#### 6.2.2 响应时间边界
```python
# 处理时间期望
assert result["processing_time_ms"] < 1000  # 1秒内响应
```

### 6.3 改进建议

#### 6.3.1 测试覆盖增强
```python
# 建议添加的测试类

class TestAPIPerformance:
    """API性能测试"""
    
    def test_health_check_response_time(self, client):
        """健康检查响应时间应<100ms"""
        import time
        start = time.time()
        response = client.get("/health/health")
        elapsed = (time.time() - start) * 1000
        assert elapsed < 100

class TestAPIConcurrency:
    """API并发测试"""
    
    @pytest.mark.asyncio
    async def test_concurrent_pose_requests(self, client):
        """并发姿态估计请求"""
        import asyncio
        
        async def request():
            return client.get("/pose/current")
        
        responses = await asyncio.gather(*[request() for _ in range(10)])
        assert all(r.status_code == 200 for r in responses)

class TestAPIWebSocket:
    """WebSocket流测试"""
    
    @pytest.mark.asyncio
    async def test_websocket_pose_stream(self, client):
        """测试姿态数据流"""
        with client.websocket_connect("/stream/pose") as websocket:
            # 验证连接建立
            data = websocket.receive_json()
            assert data["type"] == "connection_established"
            
            # 验证数据接收
            data = websocket.receive_json()
            assert data["type"] == "pose_update"
```

#### 6.3.2 契约测试
```python
# 建议添加API契约测试
class TestAPIContract:
    """API契约测试 - 验证前后端契约"""
    
    def test_health_response_schema(self, client):
        """验证健康检查响应Schema"""
        response = client.get("/health/health")
        schema = {
            "type": "object",
            "required": ["status", "timestamp", "uptime_seconds", "components"],
            "properties": {
                "status": {"enum": ["healthy", "degraded", "unhealthy"]},
                "timestamp": {"type": "string", "format": "date-time"},
                "uptime_seconds": {"type": "number"},
                "components": {"type": "object"}
            }
        }
        jsonschema.validate(response.json(), schema)
```

#### 6.3.3 集成测试增强
```python
# 建议添加真实服务集成测试
@pytest.fixture
def real_services():
    """提供真实服务实例（非Mock）"""
    from src.config.settings import get_test_settings
    from src.config.domains import get_domain_config
    
    settings = get_test_settings()
    domain_config = get_domain_config()
    
    pose_service = PoseService(settings, domain_config)
    # ... 初始化其他服务
    
    yield {
        "pose": pose_service,
        "stream": stream_service,
        "hardware": hardware_service
    }
    
    # 清理
    # ...

class TestAPIIntegrationWithRealServices:
    """使用真实服务的集成测试"""
    
    def test_end_to_end_pose_estimation(self, client_with_real_services):
        """端到端姿态估计流程"""
        # 1. 启动硬件服务
        # 2. 采集CSI数据
        # 3. 执行姿态估计
        # 4. 验证结果
```

### 6.4 测试数据管理建议
```python
# 建议：使用Factory Boy生成测试数据
import factory

class PoseEstimationRequestFactory(factory.Factory):
    class Meta:
        model = dict
    
    zone_ids = factory.List([factory.Faker("uuid4") for _ in range(2)])
    confidence_threshold = factory.Faker("pyfloat", min_value=0.0, max_value=1.0)
    max_persons = factory.Faker("pyint", min_value=1, max_value=50)
    include_keypoints = factory.Faker("boolean")
    include_segmentation = factory.Faker("boolean")
```

### 6.5 CI/CD集成建议
```yaml
# 建议的GitHub Actions配置
name: API Integration Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run API Tests
        run: |
          pytest v1/tests/integration/test_api_endpoints.py -v \
            --cov=v1/src/api \
            --cov-report=xml \
            --cov-fail-under=80
      - name: Upload Coverage
        uses: codecov/codecov-action@v3
```
