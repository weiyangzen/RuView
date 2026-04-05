# test_full_system_integration.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`v1/tests/integration/test_full_system_integration.py` 是WiFi-DensePose系统的**全系统集成测试套件**，验证所有组件（API、数据库、服务、后台任务）的协同工作。该测试文件采用端到端测试方法，模拟真实用户场景。

### 1.2 核心职责
- **应用生命周期测试**：启动、初始化、关闭完整流程
- **API端点集成测试**：验证端点与数据库的集成
- **数据处理流水线测试**：CSI数据提交到姿态检测的完整流程
- **后台任务集成测试**：清理、监控、备份任务的协调
- **错误处理集成测试**：系统级错误处理和恢复
- **认证授权集成测试**：JWT认证与资源访问控制
- **限流集成测试**：速率限制中间件验证
- **监控指标集成测试**：Prometheus指标收集
- **数据库迁移集成测试**：表结构和数据迁移
- **并发操作集成测试**：多用户并发场景
- **资源管理集成测试**：连接池和资源清理

### 1.3 测试范围
| 测试类 | 测试场景 | 关键验证点 |
|--------|----------|------------|
| `TestFullSystemIntegration` | 完整系统集成 | 所有组件协同工作 |
| `TestSystemPerformance` | 系统性能 | 响应时间、内存稳定 |

---

## 2. 功能点目的

### 2.1 系统架构概览
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        WiFi-DensePose Full System                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         API Layer (FastAPI)                          │   │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐   │   │
│  │  │   Health    │ │    Pose     │ │   Stream    │ │   Admin     │   │   │
│  │  │   Router    │ │   Router    │ │   Router    │ │   Router    │   │   │
│  │  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      Service Layer                                   │   │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐          │   │
│  │  │ PoseService    │ │ StreamService  │ │ HardwareService│          │   │
│  │  │ (姿态估计)      │ │ (实时流)        │ │ (硬件接口)      │          │   │
│  │  └────────────────┘ └────────────────┘ └────────────────┘          │   │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐          │   │
│  │  │HealthCheckSvc  │ │ MetricsService │ │ServiceOrchestrator       │   │
│  │  │ (健康检查)      │ │ (指标收集)      │ │ (服务编排)      │          │   │
│  │  └────────────────┘ └────────────────┘ └────────────────┘          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      Data Layer                                      │   │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐          │   │
│  │  │   Database     │ │     Redis      │ │   File Store   │          │   │
│  │  │  (SQLite/PG)   │ │   (Cache)      │ │   (Models)     │          │   │
│  │  └────────────────┘ └────────────────┘ └────────────────┘          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Background Tasks                                  │   │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐          │   │
│  │  │ CleanupManager │ │MonitoringManager│ │ BackupManager  │          │   │
│  │  │ (数据清理)      │ │ (系统监控)      │ │ (数据备份)      │          │   │
│  │  └────────────────┘ └────────────────┘ └────────────────┘          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 核心测试流程
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     Full System Integration Test Flow                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. Application Startup & Shutdown                                           │
│     ├── Initialize database manager                                          │
│     ├── Initialize service orchestrator                                      │
│     ├── Verify services running                                              │
│     └── Test graceful shutdown                                               │
│                                                                              │
│  2. API Endpoints Integration                                                │
│     ├── GET /health (health check)                                           │
│     ├── GET /metrics (Prometheus metrics)                                    │
│     ├── GET /api/v1/devices (device list)                                    │
│     └── GET /api/v1/sessions (session list)                                  │
│                                                                              │
│  3. Data Processing Pipeline                                                 │
│     ├── Register device                                                      │
│     ├── Create session                                                       │
│     ├── Submit CSI data                                                      │
│     ├── Get pose detections                                                  │
│     └── Complete session                                                     │
│                                                                              │
│  4. Background Tasks                                                         │
│     ├── Run cleanup tasks                                                    │
│     ├── Run monitoring tasks                                                 │
│     └── Run backup tasks                                                     │
│                                                                              │
│  5. Error Handling                                                           │
│     ├── Invalid device creation (422)                                        │
│     ├── Non-existent resource (404)                                          │
│     └── Invalid session creation (422)                                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.3 测试数据流
```python
# 典型测试数据流
device_data = {
    "name": "test_router",
    "ip_address": "192.168.1.1",
    "device_type": "router",
    "model": "test_model"
}

session_data = {
    "device_id": device_id,  # 从device创建响应获取
    "session_type": "pose_detection",
    "configuration": {
        "sampling_rate": 1000,
        "duration": 60
    }
}

csi_data = {
    "session_id": session_id,  # 从session创建响应获取
    "timestamp": time.time(),
    "csi_matrix": [[1.0, 2.0], [3.0, 4.0]],
    "rssi": -45,
    "noise_floor": -90
}
```

---

## 3. 具体技术实现

### 3.1 测试基础设施

#### 3.1.1 Fixture定义
```python
@pytest.fixture
async def settings(self):
    """获取测试配置"""
    settings = get_settings()
    settings.environment = "test"
    settings.debug = True
    settings.database_url = "sqlite+aiosqlite:///test_integration.db"
    settings.redis_enabled = False
    return settings

@pytest.fixture
async def db_manager(self, settings):
    """获取数据库管理器"""
    manager = get_database_manager(settings)
    await manager.initialize()
    yield manager
    await manager.close_all_connections()

@pytest.fixture
async def client(self, settings):
    """获取测试HTTP客户端"""
    async with httpx.AsyncClient(app=app, base_url="http://test") as client:
        yield client

@pytest.fixture
async def orchestrator(self, settings, db_manager):
    """获取服务编排器"""
    orchestrator = get_service_orchestrator(settings)
    await orchestrator.initialize()
    yield orchestrator
    await orchestrator.shutdown()
```

#### 3.1.2 数据处理流水线Mock
```python
@patch('src.core.router_interface.RouterInterface')
@patch('src.core.csi_processor.CSIProcessor')
@patch('src.core.pose_estimator.PoseEstimator')
async def test_data_processing_pipeline(
    self, 
    mock_pose_estimator,
    mock_csi_processor, 
    mock_router_interface,
    client, 
    settings, 
    db_manager
):
    """测试完整数据处理流水线"""
    # Setup mocks
    mock_router = MagicMock()
    mock_router_interface.return_value = mock_router
    mock_router.connect.return_value = True
    mock_router.start_capture.return_value = True
    mock_router.get_csi_data.return_value = {
        "timestamp": time.time(),
        "csi_matrix": [[1.0, 2.0], [3.0, 4.0]],
        "rssi": -45,
        "noise_floor": -90
    }
    
    mock_processor = MagicMock()
    mock_csi_processor.return_value = mock_processor
    mock_processor.process_csi_data.return_value = {
        "processed_csi": [[1.1, 2.1], [3.1, 4.1]],
        "quality_score": 0.85,
        "phase_sanitized": True
    }
    
    mock_estimator = MagicMock()
    mock_pose_estimator.return_value = mock_estimator
    mock_estimator.estimate_pose.return_value = {
        "pose_data": {
            "keypoints": [[100, 200], [150, 250]],
            "confidence": 0.9
        },
        "processing_time": 0.05
    }
    
    # 执行测试流程...
```

### 3.2 核心测试用例

#### 3.2.1 应用生命周期测试
```python
async def test_application_startup_and_shutdown(self, settings, db_manager):
    """测试完整应用启动和关闭流程"""
    # 测试数据库初始化
    await db_manager.test_connection()
    stats = await db_manager.get_connection_stats()
    assert stats["database"]["connected"] is True
    
    # 测试服务编排器初始化
    orchestrator = get_service_orchestrator(settings)
    await orchestrator.initialize()
    
    # 验证服务运行
    health_status = await orchestrator.get_health_status()
    assert health_status["status"] in ["healthy", "warning"]
    
    # 测试优雅关闭
    await orchestrator.shutdown()
    
    # 验证清理
    final_stats = await db_manager.get_connection_stats()
    assert final_stats is not None
```

#### 3.2.2 API端点集成测试
```python
async def test_api_endpoints_integration(self, client, settings, db_manager):
    """测试API端点与数据库集成"""
    # 健康检查端点
    response = await client.get("/health")
    assert response.status_code == 200
    health_data = response.json()
    assert "status" in health_data
    assert "timestamp" in health_data
    
    # 指标端点
    response = await client.get("/metrics")
    assert response.status_code == 200
    
    # 设备端点
    response = await client.get("/api/v1/devices")
    assert response.status_code == 200
    devices_data = response.json()
    assert "devices" in devices_data
    assert isinstance(devices_data["devices"], list)
    
    # 会话端点
    response = await client.get("/api/v1/sessions")
    assert response.status_code == 200
    sessions_data = response.json()
    assert "sessions" in sessions_data
    assert isinstance(sessions_data["sessions"], list)
```

#### 3.2.3 后台任务集成测试
```python
async def test_background_tasks_integration(self, settings, db_manager):
    """测试后台任务集成"""
    # 清理管理器
    cleanup_manager = get_cleanup_manager(settings)
    cleanup_stats = cleanup_manager.get_stats()
    assert "manager" in cleanup_stats
    
    cleanup_result = await cleanup_manager.run_all_tasks()
    assert cleanup_result["success"] is True
    
    # 监控管理器
    monitoring_manager = get_monitoring_manager(settings)
    monitoring_stats = monitoring_manager.get_stats()
    assert "manager" in monitoring_stats
    
    monitoring_result = await monitoring_manager.run_all_tasks()
    assert monitoring_result["success"] is True
    
    # 备份管理器
    backup_manager = get_backup_manager(settings)
    backup_stats = backup_manager.get_stats()
    assert "manager" in backup_stats
    
    backup_result = await backup_manager.run_all_tasks()
    assert backup_result["success"] is True
```

#### 3.2.4 数据库迁移测试
```python
async def test_database_migration_integration(self, settings, db_manager):
    """测试数据库迁移集成"""
    # 测试数据库连接
    await db_manager.test_connection()
    
    # 测试表创建
    async with db_manager.get_async_session() as session:
        from sqlalchemy import text
        
        # 检查表是否存在
        tables_query = text("""
            SELECT name FROM sqlite_master 
            WHERE type='table' AND name NOT LIKE 'sqlite_%'
        """)
        
        result = await session.execute(tables_query)
        tables = [row[0] for row in result.fetchall()]
        
        # 验证主要表存在
        expected_tables = ["devices", "sessions", "csi_data", "pose_detections"]
        for table in expected_tables:
            assert table in tables
```

#### 3.2.5 并发操作测试
```python
async def test_concurrent_operations_integration(self, client, settings, db_manager):
    """测试并发操作集成"""
    async def create_device(name: str):
        device_data = {
            "name": f"test_device_{name}",
            "ip_address": f"192.168.1.{name}",
            "device_type": "router",
            "model": "test_model"
        }
        response = await client.post("/api/v1/devices", json=device_data)
        return response.status_code
    
    # 并发创建5个设备
    tasks = [create_device(str(i)) for i in range(5)]
    results = await asyncio.gather(*tasks)
    
    # 全部成功
    assert all(status == 201 for status in results)
    
    # 验证所有设备已创建
    response = await client.get("/api/v1/devices")
    assert response.status_code == 200
    devices_data = response.json()
    assert len(devices_data["devices"]) >= 5
```

### 3.3 性能测试
```python
class TestSystemPerformance:
    """系统性能测试"""
    
    async def test_api_response_times(self, client):
        """测试API响应时间"""
        start_time = time.time()
        response = await client.get("/health")
        end_time = time.time()
        
        assert response.status_code == 200
        assert (end_time - start_time) < 1.0  # 1秒内响应
    
    async def test_database_query_performance(self, db_manager):
        """测试数据库查询性能"""
        async with db_manager.get_async_session() as session:
            from sqlalchemy import text
            
            start_time = time.time()
            result = await session.execute(text("SELECT 1"))
            end_time = time.time()
            
            assert result.scalar() == 1
            assert (end_time - start_time) < 0.1  # 100ms内完成
    
    async def test_memory_usage_stability(self, orchestrator):
        """测试内存使用稳定性"""
        import psutil
        import os
        
        process = psutil.Process(os.getpid())
        initial_memory = process.memory_info().rss
        
        # 执行一些操作
        for _ in range(10):
            health_status = await orchestrator.get_health_status()
            assert health_status is not None
        
        final_memory = process.memory_info().rss
        memory_increase = final_memory - initial_memory
        
        # 内存增长应合理（小于50MB）
        assert memory_increase < 50 * 1024 * 1024
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图
```
test_full_system_integration.py
├── FastAPI应用
│   └── src.app.app
├── 配置系统
│   ├── src.config.settings.get_settings
│   └── src.config.domains.get_domain_config
├── 数据库
│   └── src.database.connection.get_database_manager
├── 服务层
│   ├── src.services.orchestrator.get_service_orchestrator
│   ├── src.services.pose_service.PoseService
│   ├── src.services.stream_service.StreamService
│   └── src.services.hardware_service.HardwareService
├── 后台任务
│   ├── src.tasks.cleanup.get_cleanup_manager
│   ├── src.tasks.monitoring.get_monitoring_manager
│   └── src.tasks.backup.get_backup_manager
└── 测试工具
    ├── httpx.AsyncClient
    ├── unittest.mock.patch
    └── pytest fixtures
```

### 4.2 关键文件路径
| 文件 | 路径 | 用途 |
|------|------|------|
| 测试文件 | `v1/tests/integration/test_full_system_integration.py` | 全系统集成测试 |
| FastAPI应用 | `v1/src/app.py` | 应用实例 |
| 配置 | `v1/src/config/settings.py` | 应用配置 |
| 域配置 | `v1/src/config/domains.py` | 区域/路由器配置 |
| 数据库 | `v1/src/database/connection.py` | 数据库连接管理 |
| 服务编排 | `v1/src/services/orchestrator.py` | 服务生命周期管理 |
| 姿态服务 | `v1/src/services/pose_service.py` | 姿态估计服务 |
| 流服务 | `v1/src/services/stream_service.py` | 实时流服务 |
| 硬件服务 | `v1/src/services/hardware_service.py` | 硬件接口服务 |
| 清理任务 | `v1/src/tasks/cleanup.py` | 数据清理 |
| 监控任务 | `v1/src/tasks/monitoring.py` | 系统监控 |
| 备份任务 | `v1/src/tasks/backup.py` | 数据备份 |

### 4.3 ServiceOrchestrator实现 (`v1/src/services/orchestrator.py`)
```python
class ServiceOrchestrator:
    """主服务编排器，管理所有应用服务"""
    
    def __init__(self, settings: Settings):
        self.settings = settings
        self._services: Dict[str, Any] = {}
        self._background_tasks: List[asyncio.Task] = []
        self._initialized = False
        self._started = False
        
        # 核心服务
        self.health_service = HealthCheckService(settings)
        self.metrics_service = MetricsService(settings)
        
        # 应用服务
        self.hardware_service = None
        self.pose_service = None
        self.stream_service = None
    
    async def initialize(self):
        """初始化所有服务"""
        # 初始化核心服务
        await self.health_service.initialize()
        await self.metrics_service.initialize()
        
        # 初始化应用服务
        await self._initialize_application_services()
        
        self._initialized = True
    
    async def _initialize_application_services(self):
        """初始化应用特定服务"""
        self.hardware_service = get_hardware_service()
        await self.hardware_service.initialize()
        
        self.pose_service = get_pose_service()
        await self.pose_service.initialize()
        
        self.stream_service = get_stream_service()
        await self.stream_service.initialize()
    
    async def start(self):
        """启动所有服务"""
        # 启动核心服务
        await self.health_service.start()
        await self.metrics_service.start()
        
        # 启动应用服务
        await self._start_application_services()
        
        # 启动后台任务
        await self._start_background_tasks()
        
        self._started = True
    
    async def shutdown(self):
        """关闭所有服务"""
        # 取消后台任务
        for task in self._background_tasks:
            if not task.done():
                task.cancel()
        
        # 关闭应用服务
        await self._shutdown_application_services()
        
        # 关闭核心服务
        await self.health_service.shutdown()
        await self.metrics_service.shutdown()
        
        self._started = False
        self._initialized = False
```

---

## 5. 依赖与外部交互

### 5.1 Python依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| fastapi | API框架 | ^0.100 |
| httpx | 异步HTTP客户端 | ^0.24 |
| pytest-asyncio | 异步测试 | ^0.21 |
| sqlalchemy | ORM | ^2.0 |
| aiosqlite | 异步SQLite | ^0.19 |
| psutil | 系统监控 | ^5.9 |

### 5.2 外部服务
| 服务 | 协议 | 用途 |
|------|------|------|
| SQLite | SQL | 测试数据库 |
| Redis | RESP | 缓存（测试中禁用） |
| Prometheus | HTTP | 指标收集 |

### 5.3 测试数据库配置
```python
# 测试使用SQLite内存数据库
settings.database_url = "sqlite+aiosqlite:///test_integration.db"
settings.redis_enabled = False

# 数据库表结构
expected_tables = [
    "devices",           # 设备表
    "sessions",          # 会话表
    "csi_data",          # CSI数据表
    "pose_detections"    # 姿态检测结果表
]
```

---

## 6. 风险、边界与改进建议

### 6.1 当前实现限制

#### 6.1.1 测试范围限制
| 限制 | 说明 | 影响 |
|------|------|------|
| Mock依赖 | 核心服务使用Mock | 无法发现真实集成问题 |
| 单数据库 | 仅测试SQLite | 无法验证PostgreSQL兼容性 |
| 无Redis | 测试中禁用Redis | 缓存逻辑未测试 |
| 无真实硬件 | 硬件服务Mock | CSI采集未真实测试 |

#### 6.1.2 性能限制
| 限制 | 说明 | 影响 |
|------|------|------|
| 单进程 | 测试串行执行 | 无法发现并发问题 |
| 小数据集 | 使用小批量数据 | 大数据集问题未暴露 |
| 短运行时间 | 测试快速完成 | 内存泄漏未暴露 |

### 6.2 边界条件

#### 6.2.1 资源边界
```python
# 内存边界
max_memory_increase = 50 * 1024 * 1024  # 50MB

# 响应时间边界
max_api_response_time = 1.0  # 1秒
max_db_query_time = 0.1      # 100ms

# 并发边界
max_concurrent_devices = 5
```

#### 6.2.2 数据边界
```python
# 设备数据边界
device_name_max_length = 255
ip_address_pattern = r"^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$"

# 会话配置边界
sampling_rate_range = (100, 10000)  # Hz
duration_range = (1, 3600)          # seconds
```

### 6.3 改进建议

#### 6.3.1 测试覆盖增强
```python
# 建议：添加混沌测试
class TestSystemChaos:
    """系统混沌测试"""
    
    async def test_database_connection_failure_recovery(self):
        """测试数据库连接失败恢复"""
        # 模拟数据库断开
        # 验证系统降级行为
        # 验证恢复后正常工作
    
    async def test_service_crash_recovery(self):
        """测试服务崩溃恢复"""
        # 模拟服务崩溃
        # 验证自动重启
        # 验证数据一致性

# 建议：添加长时间运行测试
class TestSystemLongRunning:
    """系统长时间运行测试"""
    
    async def test_24_hour_stability(self):
        """测试24小时稳定性"""
        # 持续运行24小时
        # 监控内存使用
        # 监控响应时间
        # 验证数据一致性
```

#### 6.3.2 生产环境模拟
```python
# 建议：使用Testcontainers
import pytest
from testcontainers.postgres import PostgresContainer
from testcontainers.redis import RedisContainer

@pytest.fixture(scope="module")
def postgres():
    """提供PostgreSQL测试容器"""
    with PostgresContainer("postgres:15") as postgres:
        yield postgres

@pytest.fixture(scope="module")
def redis():
    """提供Redis测试容器"""
    with RedisContainer("redis:7") as redis:
        yield redis

# 使用真实服务而非Mock
@pytest.fixture
async def real_services(postgres, redis):
    """提供真实服务实例"""
    settings = Settings(
        database_url=postgres.get_connection_url(),
        redis_url=redis.get_connection_url(),
        mock_hardware=False  # 使用真实硬件服务
    )
    
    orchestrator = ServiceOrchestrator(settings)
    await orchestrator.initialize()
    await orchestrator.start()
    
    yield orchestrator
    
    await orchestrator.shutdown()
```

#### 6.3.3 性能测试增强
```python
# 建议：使用Locust进行负载测试
from locust import HttpUser, task, between

class WiFiDensePoseUser(HttpUser):
    """Locust负载测试用户"""
    wait_time = between(1, 5)
    
    @task(3)
    def get_health(self):
        self.client.get("/health")
    
    @task(2)
    def get_devices(self):
        self.client.get("/api/v1/devices")
    
    @task(1)
    def create_session(self):
        self.client.post("/api/v1/sessions", json={
            "device_id": "test-device",
            "session_type": "pose_detection",
            "configuration": {"sampling_rate": 1000, "duration": 60}
        })

# 建议：使用K6进行压力测试
"""
// k6脚本
import http from 'k6/http';
import { check } from 'k6';

export let options = {
    stages: [
        { duration: '2m', target: 100 },
        { duration: '5m', target: 100 },
        { duration: '2m', target: 200 },
        { duration: '5m', target: 200 },
        { duration: '2m', target: 0 },
    ],
};

export default function() {
    let response = http.get('http://localhost:8000/health');
    check(response, {
        'status is 200': (r) => r.status === 200,
        'response time < 500ms': (r) => r.timings.duration < 500,
    });
}
"""
```

### 6.4 CI/CD集成建议
```yaml
# 建议的GitHub Actions配置
name: Full System Integration Tests

on: [push, pull_request]

jobs:
  integration-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
      redis:
        image: redis:7
        ports:
          - 6379:6379
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Integration Tests
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test
          REDIS_URL: redis://localhost:6379/0
        run: |
          pytest v1/tests/integration/test_full_system_integration.py -v \
            --cov=v1/src \
            --cov-report=xml
      
      - name: Upload Coverage
        uses: codecov/codecov-action@v3
```
