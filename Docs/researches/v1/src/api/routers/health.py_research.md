# v1/src/api/routers/health.py 研究文档

## 场景与职责

该文件实现 WiFi-DensePose API 的健康检查与系统监控端点，为负载均衡器、容器编排系统（如 Kubernetes）和运维监控提供关键的可观测性接口。

**核心职责：**
- 提供系统健康状态检查（/health）
- 提供服务就绪状态检查（/ready）
- 提供存活状态检查（/live）
- 提供系统指标查询（/metrics）
- 提供应用版本信息（/version）

## 功能点目的

| 端点 | 方法 | 目的 | 使用场景 |
|------|------|------|----------|
| `/health` | GET | 综合健康检查，返回各组件状态 | Kubernetes livenessProbe、负载均衡器健康检查 |
| `/ready` | GET | 服务就绪检查，验证依赖服务可用性 | Kubernetes readinessProbe |
| `/live` | GET | 简单存活检查 | 快速确认服务是否响应 |
| `/metrics` | GET | 详细系统指标（需认证） | 监控面板、性能分析 |
| `/version` | GET | 应用版本信息 | 版本追踪、兼容性检查 |

## 具体技术实现

### 关键流程

#### 1. 健康检查流程 (/health)

```python
@router.get("/health", response_model=SystemHealth)
async def health_check(request: Request):
    # 1. 从 app.state 获取服务实例
    hardware_service = getattr(request.app.state, 'hardware_service', None)
    pose_service = getattr(request.app.state, 'pose_service', None)
    stream_service = getattr(request.app.state, 'stream_service', None)
    
    # 2. 并行检查各服务健康状态
    # 3. 聚合状态：任一服务 unhealthy → overall unhealthy
    # 4. 收集系统指标（CPU、内存、磁盘、网络）
    # 5. 返回 SystemHealth 响应
```

**状态聚合规则：**
- `healthy` → 所有服务正常
- `degraded` → 部分服务 unavailable 但无 unhealthy
- `unhealthy` → 任一服务 unhealthy

#### 2. 就绪检查流程 (/ready)

```python
@router.get("/ready", response_model=ReadinessCheck)
async def readiness_check(request: Request):
    # 检查项：
    checks = {
        "pose_ready": await pose_service.is_ready(),
        "stream_ready": await stream_service.is_ready(),
        "hardware_ready": True,  # 基础就绪
        "memory_available": check_memory_availability(),  # < 90%
        "disk_space_available": check_disk_space(),  # > 1GB
    }
    # 当前实现：始终返回 ready=True（基础就绪）
```

#### 3. 系统指标采集

```python
def get_system_metrics() -> Dict[str, Any]:
    # CPU: psutil.cpu_percent(interval=1), cpu_count
    # Memory: total/available/used GB, percent
    # Disk: total/free/used GB, percent
    # Network: bytes_sent/recv, packets_sent/recv
```

```python
def get_detailed_metrics() -> Dict[str, Any]:
    # Process: PID, CPU%, memory MB, threads, create_time
    # Load Average: 1min/5min/15min (Unix only)
    # Temperatures: sensors_temperatures (if available)
```

### 数据结构

#### ComponentHealth (Pydantic Model)
```python
class ComponentHealth(BaseModel):
    name: str                    # 组件名称
    status: str                  # healthy/degraded/unhealthy
    message: Optional[str]       # 状态消息
    last_check: datetime         # 检查时间戳
    uptime_seconds: Optional[float]
    metrics: Optional[Dict[str, Any]]
```

#### SystemHealth (Pydantic Model)
```python
class SystemHealth(BaseModel):
    status: str                  # 整体状态
    timestamp: datetime
    uptime_seconds: float        # 应用运行时间
    components: Dict[str, ComponentHealth]  # 各组件状态
    system_metrics: Dict[str, Any]          # 系统级指标
```

#### ReadinessCheck (Pydantic Model)
```python
class ReadinessCheck(BaseModel):
    ready: bool                  # 是否就绪
    timestamp: datetime
    checks: Dict[str, bool]      # 各项检查状态
    message: str                 # 状态描述
```

### 阈值配置

| 检查项 | 阈值 | 说明 |
|--------|------|------|
| 内存可用 | < 90% | 超过则认为内存不足 |
| 磁盘空间 | > 1GB | 可用空间低于 1GB 认为不足 |
| 应用启动时间 | 模块导入时记录 | `_APP_START_TIME = datetime.now()` |

## 关键代码路径与文件引用

### 依赖导入

```python
from src.api.dependencies import get_current_user
from src.config.settings import get_settings
```

### 服务状态获取

```python
# 从 FastAPI 应用状态获取服务实例
hardware_service = getattr(request.app.state, 'hardware_service', None)
pose_service = getattr(request.app.state, 'pose_service', None)
stream_service = getattr(request.app.state, 'stream_service', None)
```

### 调用关系图

```
health.py
├── /health
│   ├── request.app.state.hardware_service.health_check()
│   ├── request.app.state.pose_service.health_check()
│   ├── request.app.state.stream_service.health_check()
│   └── get_system_metrics() → psutil
├── /ready
│   ├── request.app.state.pose_service.is_ready()
│   ├── request.app.state.stream_service.is_ready()
│   ├── check_memory_availability() → psutil.virtual_memory()
│   └── check_disk_space() → psutil.disk_usage('/')
├── /metrics
│   ├── get_system_metrics()
│   └── get_detailed_metrics() → psutil.Process, psutil.getloadavg()
└── /version
    └── get_settings() → Settings.app_name/version/environment
```

## 依赖与外部交互

### 外部库依赖

| 库 | 用途 |
|----|------|
| `psutil` | 系统资源监控（CPU、内存、磁盘、网络、进程） |
| `fastapi` | APIRouter、HTTPException、Request、Depends |
| `pydantic` | BaseModel、Field 用于请求/响应验证 |

### 项目内部依赖

| 模块 | 用途 |
|------|------|
| `src.api.dependencies.get_current_user` | /metrics 端点的可选认证 |
| `src.config.settings.get_settings` | 获取应用配置信息 |

### 服务依赖（运行时）

服务实例从 `request.app.state` 获取，需要在应用启动时注入：
- `hardware_service`: HardwareService 实例
- `pose_service`: PoseService 实例
- `stream_service`: StreamService 实例

## 风险、边界与改进建议

### 当前风险

1. **同步阻塞风险**: `psutil.cpu_percent(interval=1)` 会阻塞 1 秒
   ```python
   # 问题代码
   cpu_percent = psutil.cpu_percent(interval=1)  # 阻塞 1s
   ```

2. **服务状态强耦合**: 健康检查依赖所有服务，任一服务故障影响整体状态

3. **硬编码阈值**: 内存 90%、磁盘 1GB 阈值无法配置

4. **就绪检查逻辑简化**: 当前始终返回 `ready=True`
   ```python
   ready = True  # Basic readiness
   ```

5. **无超时控制**: 服务健康检查无超时机制，可能长时间阻塞

### 边界情况

1. **服务未初始化**: 服务为 None 时返回 `unavailable` 状态
2. **psutil 异常**: 部分平台不支持某些指标（如 Windows 无 loadavg）
3. **认证失败**: /metrics 端点未认证时返回基础指标

### 改进建议

1. **异步化 psutil 调用**:
   ```python
   import asyncio
   
   async def get_system_metrics_async():
       loop = asyncio.get_event_loop()
       return await loop.run_in_executor(
           None, get_system_metrics
       )
   ```

2. **可配置阈值**:
   ```python
   # 添加到 Settings
   health_memory_threshold: float = 90.0
   health_disk_threshold_gb: float = 1.0
   ```

3. **健康检查超时**:
   ```python
   import asyncio
   
   async def health_check_with_timeout(service, timeout=5.0):
       try:
           return await asyncio.wait_for(
               service.health_check(), timeout=timeout
           )
       except asyncio.TimeoutError:
           return {"status": "unhealthy", "message": "Timeout"}
   ```

4. **分级健康检查**:
   ```python
   # 区分关键服务和非关键服务
   CRITICAL_SERVICES = ["pose_service"]
   OPTIONAL_SERVICES = ["stream_service"]
   ```

5. **缓存机制**:
   ```python
   # 避免频繁调用 psutil
   @lru_cache(maxsize=1)
   @ttl_cache(ttl=5)  # 5秒缓存
   def get_cached_system_metrics():
       return get_system_metrics()
   ```

6. **扩展指标**:
   ```python
   # 添加更多可观测性指标
   - 数据库连接池状态
   - Redis 连接状态
   - 队列深度
   - 错误率统计
   ```

7. **健康检查端点分离**:
   ```python
   # 提供单独的组件健康检查
   @router.get("/health/{component}")
   async def component_health(component: str):
       # 仅检查指定组件
   ```
