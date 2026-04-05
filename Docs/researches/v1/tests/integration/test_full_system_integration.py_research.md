# test_full_system_integration.py 研究文档

## 场景与职责

`test_full_system_integration.py` 是 WiFi-DensePose 系统的全系统集成测试套件。该测试文件验证所有组件协同工作的正确性，包括应用启动/关闭、API 端点集成、数据处理管道、后台任务、错误处理、认证授权、限流、监控指标、配置管理和数据库迁移等完整系统功能。

### 核心职责
1. **应用生命周期**: 验证启动和关闭序列的正确性
2. **API 集成**: 验证所有 API 端点与数据库的集成
3. **数据处理管道**: 验证 CSI 到姿态估计的完整数据流
4. **后台任务**: 验证清理、监控、备份任务
5. **系统性能**: 验证响应时间和资源使用

## 功能点目的

### 1. 应用启动与关闭
- **目的**: 验证系统初始化和优雅关闭
- **验证**: 数据库连接、服务编排器、资源清理
- **指标**: 启动时间、内存使用、连接池状态

### 2. API 端点集成
- **目的**: 验证 API 与数据库的集成
- **端点**: Health、Metrics、Devices、Sessions
- **验证**: 状态码、响应格式、数据一致性

### 3. 数据处理管道
- **目的**: 验证 CSI 到姿态的完整处理链
- **组件**: RouterInterface → CSIProcessor → PoseEstimator
- **验证**: 数据流完整性、处理时间、结果质量

### 4. 后台任务集成
- **目的**: 验证异步任务执行
- **任务**: Cleanup、Monitoring、Backup
- **验证**: 任务调度、执行结果、统计信息

### 5. 系统性能
- **目的**: 验证性能指标满足要求
- **指标**: 响应时间 < 1s、内存增长 < 50MB
- **负载**: 并发请求、大数据集

## 具体技术实现

### 测试架构

```
┌─────────────────────────────────────────────────────────────┐
│              TestFullSystemIntegration                      │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - settings: 测试配置                                      │
│    - db_manager: 数据库管理器                                │
│    - client: HTTP 异步客户端                                 │
│    - orchestrator: 服务编排器                                │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_application_startup_and_shutdown                  │
│    - test_api_endpoints_integration                         │
│    - test_data_processing_pipeline                          │
│    - test_background_tasks_integration                      │
│    - test_error_handling_integration                        │
│    - test_authentication_and_authorization                  │
│    - test_rate_limiting_integration                         │
│    - test_monitoring_and_metrics_integration                │
│    - test_configuration_management_integration              │
│    - test_database_migration_integration                    │
│    - test_concurrent_operations_integration                 │
│    - test_system_resource_management                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                 TestSystemPerformance                       │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_api_response_times                                │
│    - test_database_query_performance                        │
│    - test_memory_usage_stability                            │
└─────────────────────────────────────────────────────────────┘
```

### 配置结构

**测试配置**:
```python
settings.environment = "test"
settings.debug = True
settings.database_url = "sqlite+aiosqlite:///test_integration.db"
settings.redis_enabled = False
```

**数据库管理器**:
```python
manager = get_database_manager(settings)
await manager.initialize()
# 测试后清理
await manager.close_all_connections()
```

**服务编排器**:
```python
orchestrator = get_service_orchestrator(settings)
await orchestrator.initialize()
health_status = await orchestrator.get_health_status()
await orchestrator.shutdown()
```

### 关键测试实现

**应用生命周期测试**:
```python
async def test_application_startup_and_shutdown(self, settings, db_manager):
    # Test database initialization
    await db_manager.test_connection()
    stats = await db_manager.get_connection_stats()
    assert stats["database"]["connected"] is True
    
    # Test service orchestrator initialization
    orchestrator = get_service_orchestrator(settings)
    await orchestrator.initialize()
    
    # Verify services are running
    health_status = await orchestrator.get_health_status()
    assert health_status["status"] in ["healthy", "warning"]
    
    # Test graceful shutdown
    await orchestrator.shutdown()
```

**数据处理管道测试**:
```python
@patch('src.core.router_interface.RouterInterface')
@patch('src.core.csi_processor.CSIProcessor')
@patch('src.core.pose_estimator.PoseEstimator')
async def test_data_processing_pipeline(
    self, mock_pose_estimator, mock_csi_processor, mock_router_interface,
    client, settings, db_manager
):
    # Setup mocks
    mock_router = MagicMock()
    mock_router_interface.return_value = mock_router
    mock_router.connect.return_value = True
    mock_router.get_csi_data.return_value = {
        "timestamp": time.time(),
        "csi_matrix": [[1.0, 2.0], [3.0, 4.0]],
        "rssi": -45,
        "noise_floor": -90
    }
    
    # Test device registration
    device_data = {
        "name": "test_router",
        "ip_address": "192.168.1.1",
        "device_type": "router",
        "model": "test_model"
    }
    response = await client.post("/api/v1/devices", json=device_data)
    assert response.status_code == 201
```

**并发操作测试**:
```python
async def test_concurrent_operations_integration(self, client, settings, db_manager):
    async def create_device(name: str):
        device_data = {
            "name": f"test_device_{name}",
            "ip_address": f"192.168.1.{name}",
            "device_type": "router",
            "model": "test_model"
        }
        response = await client.post("/api/v1/devices", json=device_data)
        return response.status_code
    
    # Create multiple devices concurrently
    tasks = [create_device(str(i)) for i in range(5)]
    results = await asyncio.gather(*tasks)
    
    # All should succeed
    assert all(status == 201 for status in results)
```

**性能测试**:
```python
async def test_api_response_times(self, client):
    start_time = time.time()
    response = await client.get("/health")
    end_time = time.time()
    
    assert response.status_code == 200
    assert (end_time - start_time) < 1.0  # Should respond within 1 second

async def test_memory_usage_stability(self, orchestrator):
    import psutil
    import os
    
    process = psutil.Process(os.getpid())
    initial_memory = process.memory_info().rss
    
    # Perform some operations
    for _ in range(10):
        health_status = await orchestrator.get_health_status()
        assert health_status is not None
    
    final_memory = process.memory_info().rss
    memory_increase = final_memory - initial_memory
    
    # Memory increase should be reasonable (less than 50MB)
    assert memory_increase < 50 * 1024 * 1024
```

## 关键代码路径与文件引用

### 被测代码
| 文件路径 | 用途 |
|---------|------|
| `v1/src/app.py` | FastAPI 应用实例 |
| `v1/src/config/settings.py` | 应用配置 |
| `v1/src/database/connection.py` | 数据库连接管理 |
| `v1/src/services/orchestrator.py` | 服务编排器 |
| `v1/src/tasks/cleanup.py` | 清理任务 |
| `v1/src/tasks/monitoring.py` | 监控任务 |
| `v1/src/tasks/backup.py` | 备份任务 |

### 依赖模块详细说明

**settings.py**:
- `Settings` 类：Pydantic 配置模型
- `get_settings()`: 缓存配置实例
- 数据库、Redis、硬件、CSI 处理、姿态估计等配置

**connection.py**:
- `DatabaseManager` 类：异步数据库管理
- `initialize()`: 初始化连接池
- `test_connection()`: 测试连接
- `get_connection_stats()`: 连接统计

**orchestrator.py**:
- `ServiceOrchestrator` 类：服务生命周期管理
- `initialize()`: 启动所有服务
- `shutdown()`: 优雅关闭
- `get_health_status()`: 健康状态查询

**cleanup.py / monitoring.py / backup.py**:
- `get_cleanup_manager()`: 清理管理器
- `get_monitoring_manager()`: 监控管理器
- `get_backup_manager()`: 备份管理器
- `run_all_tasks()`: 执行所有任务

## 依赖与外部交互

### 测试依赖
| 依赖项 | 用途 | 版本 |
|-------|------|------|
| pytest | 测试框架 | - |
| pytest-asyncio | 异步测试 | - |
| httpx | HTTP 客户端 | - |
| aiosqlite | SQLite 异步驱动 | - |
| psutil | 系统监控 | - |
| sqlalchemy | ORM | - |

### Python 导入
```python
import asyncio
import pytest
import httpx
import time
from pathlib import Path
from unittest.mock import AsyncMock, MagicMock, patch
from src.config.settings import get_settings
from src.app import app
from src.database.connection import get_database_manager
from src.services.orchestrator import get_service_orchestrator
from src.tasks.cleanup import get_cleanup_manager
from src.tasks.monitoring import get_monitoring_manager
from src.tasks.backup import get_backup_manager
```

### 数据库表结构

**预期表**:
```sql
devices          -- 设备信息
sessions         -- 会话信息
csi_data         -- CSI 数据
pose_detections  -- 姿态检测结果
```

### API 端点

| 端点 | 方法 | 用途 |
|-----|------|------|
| `/health` | GET | 健康检查 |
| `/metrics` | GET | 监控指标 |
| `/api/v1/devices` | GET/POST | 设备管理 |
| `/api/v1/sessions` | GET/POST | 会话管理 |
| `/api/v1/csi-data` | POST | CSI 数据提交 |
| `/api/v1/admin/system-info` | GET | 系统信息（受保护） |

## 风险、边界与改进建议

### 已知风险

**1. 外部依赖**
- **风险**: 依赖外部服务（数据库、Redis）
- **影响**: 外部服务不可用导致测试失败
- **缓解**: 使用 SQLite 内存数据库、禁用 Redis

**2. 测试隔离**
- **风险**: 测试间状态共享可能导致干扰
- **影响**: 测试不稳定、随机失败
- **缓解**: 每个测试使用独立数据库、事务回滚

**3. 性能波动**
- **风险**: CI 环境性能不稳定
- **影响**: 性能测试阈值难以设定
- **缓解**: 使用相对阈值、多次采样取平均

### 边界条件

| 边界条件 | 测试覆盖 | 预期行为 |
|---------|---------|---------|
| 无效设备数据 | `test_error_handling_integration` | HTTP 422 |
| 不存在资源 | `test_error_handling_integration` | HTTP 404 |
| 无效会话类型 | `test_error_handling_integration` | HTTP 422 |
| 未认证访问 | `test_authentication_and_authorization` | HTTP 401/403 |
| 无效令牌 | `test_authentication_and_authorization` | HTTP 401/403 |
| 并发设备创建 | `test_concurrent_operations_integration` | 全部成功 |
| 内存泄漏 | `test_memory_usage_stability` | 增长 < 50MB |
| 慢查询 | `test_database_query_performance` | < 100ms |

### 改进建议

**1. 测试数据工厂**
```python
# 使用工厂模式生成测试数据
@pytest.fixture
def device_factory():
    def _create_device(**kwargs):
        defaults = {
            "name": f"device_{uuid.uuid4().hex[:8]}",
            "ip_address": "192.168.1.1",
            "device_type": "router",
            "model": "test_model"
        }
        defaults.update(kwargs)
        return defaults
    return _create_device
```

**2. 性能基准持续集成**
```python
@pytest.mark.benchmark
@pytest.mark.skipif(not CI_ENV, reason="Benchmark only in CI")
async def test_performance_regression(self, client):
    """Detect performance regressions."""
    baseline = load_performance_baseline()
    
    start = time.time()
    for _ in range(100):
        await client.get("/health")
    elapsed = time.time() - start
    
    assert elapsed < baseline * 1.2, f"Performance regression: {elapsed:.2f}s vs {baseline:.2f}s"
```

**3. 混沌测试**
```python
@pytest.mark.chaos
async def test_database_failure_recovery(self, client, db_manager):
    """Test system behavior during database failures."""
    # Simulate database failure
    await db_manager.simulate_failure()
    
    # System should return 503 or use fallback
    response = await client.get("/health")
    assert response.status_code in [200, 503]
    
    # Recovery
    await db_manager.recover()
    response = await client.get("/health")
    assert response.status_code == 200
```

**4. 契约测试**
```python
def test_api_contract_compliance(self, client):
    """Verify API matches OpenAPI specification."""
    from openapi_spec_validator import validate_spec
    
    response = client.get("/openapi.json")
    spec = response.json()
    
    # Validate spec is valid OpenAPI
    validate_spec(spec)
    
    # Verify all endpoints are implemented
    for path in spec["paths"]:
        for method in spec["paths"][path]:
            response = getattr(client, method)(path)
            assert response.status_code not in [404, 501]
```

**5. 安全扫描**
```python
def test_security_headers(self, client):
    """Verify security headers are set."""
    response = client.get("/health")
    
    assert "X-Content-Type-Options" in response.headers
    assert "X-Frame-Options" in response.headers
    assert "X-XSS-Protection" in response.headers
```
