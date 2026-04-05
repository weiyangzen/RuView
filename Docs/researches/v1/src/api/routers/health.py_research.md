# v1/src/api/routers/health.py 研究文档

## 场景与职责

`health.py` 是 WiFi-DensePose API 的健康检查路由模块，提供系统健康状态监控、就绪性检查、存活检查及系统指标收集功能。该模块主要用于：

- **负载均衡器健康探测**：提供 `/health/live` 端点供负载均衡器判断服务是否存活
- **Kubernetes 探针**：支持 livenessProbe 和 readinessProbe 配置
- **运维监控**：提供系统资源使用情况和组件健康状态
- **故障诊断**：详细的组件级健康检查和系统指标

**核心职责：**
- 综合健康检查（/health）
- 就绪性检查（/ready）
- 存活检查（/live）
- 系统指标获取（/metrics）
- 版本信息查询（/version）

## 功能点目的

| 端点 | 方法 | 功能目的 |
|------|------|----------|
| `/health` | GET | 综合系统健康检查，返回各组件状态和系统指标 |
| `/ready` | GET | 就绪性检查，判断系统是否准备好接收请求 |
| `/live` | GET | 存活检查，简单的服务存活状态 |
| `/metrics` | GET | 获取详细系统指标（支持认证） |
| `/version` | GET | 获取应用版本和配置信息 |

## 具体技术实现

### 关键数据结构

```python
class ComponentHealth(BaseModel):
    """组件健康状态模型"""
    name: str                    # 组件名称
    status: str                  # 状态: healthy/degraded/unhealthy
    message: Optional[str]       # 状态消息
    last_check: datetime         # 最后检查时间
    uptime_seconds: Optional[float]  # 组件运行时间
    metrics: Optional[Dict[str, Any]] # 组件指标

class SystemHealth(BaseModel):
    """系统整体健康状态模型"""
    status: str                  # 整体状态
    timestamp: datetime          # 检查时间戳
    uptime_seconds: float        # 系统运行时间
    components: Dict[str, ComponentHealth]  # 各组件状态
    system_metrics: Dict[str, Any]          # 系统级指标

class ReadinessCheck(BaseModel):
    """就绪性检查模型"""
    ready: bool                  # 是否就绪
    timestamp: datetime          # 检查时间戳
    checks: Dict[str, bool]      # 各项检查状态
    message: str                 # 状态消息
```

### 核心流程

#### 1. 综合健康检查流程

```
GET /health
    │
    ├── 从 app.state 获取服务实例
    │   ├── hardware_service
    │   ├── pose_service
    │   └── stream_service
    │
    ├── 并行检查各组件健康状态
    │   ├── hardware_service.health_check()
    │   ├── pose_service.health_check()
    │   └── stream_service.health_check()
    │
    ├── 聚合状态判断
    │   ├── 任一组件 unhealthy → overall_status = unhealthy
    │   ├── 任一组件 degraded → overall_status = degraded
    │   └── 全部 healthy → overall_status = healthy
    │
    └── 返回 SystemHealth 响应
```

#### 2. 就绪性检查流程

```
GET /ready
    │
    ├── 检查 pose_service.is_ready()
    ├── 检查 stream_service.is_ready()
    ├── 检查 memory_available (内存 < 90%)
    ├── 检查 disk_space_available (> 1GB)
    │
    └── 返回 ReadinessCheck 响应
```

#### 3. 系统指标收集

```python
def get_system_metrics() -> Dict[str, Any]:
    """使用 psutil 收集系统指标"""
    return {
        "cpu": {
            "percent": psutil.cpu_percent(interval=1),
            "count": psutil.cpu_count()
        },
        "memory": {
            "total_gb": round(memory.total / (1024**3), 2),
            "available_gb": round(memory.available / (1024**3), 2),
            "used_gb": round(memory.used / (1024**3), 2),
            "percent": memory.percent
        },
        "disk": {
            "total_gb": round(disk.total / (1024**3), 2),
            "free_gb": round(disk.free / (1024**3), 2),
            "used_gb": round(disk.used / (1024**3), 2),
            "percent": round((disk.used / disk.total) * 100, 2)
        },
        "network": {
            "bytes_sent": network.bytes_sent,
            "bytes_recv": network.bytes_recv,
            "packets_sent": network.packets_sent,
            "packets_recv": network.packets_recv
        }
    }
```

### 状态判定逻辑

```python
# 组件状态优先级：unhealthy > degraded > healthy
if hw_health["status"] != "healthy":
    overall_status = "degraded" if overall_status == "healthy" else "unhealthy"

# 服务未初始化标记为 degraded
if not hardware_service:
    components["hardware"] = ComponentHealth(
        name="Hardware Service",
        status="unavailable",
        message="Service not initialized"
    )
    overall_status = "degraded"
```

## 关键代码路径与文件引用

### 内部依赖

```
health.py
    ├── src.api.dependencies
    │   └── get_current_user          # 可选认证依赖
    └── src.config.settings
        └── get_settings              # 获取应用配置
```

### 外部服务依赖

```
health.py
    ├── request.app.state.hardware_service
    │   └── health_check()            # 硬件服务健康检查
    ├── request.app.state.pose_service
    │   └── health_check()            # 姿态服务健康检查
    └── request.app.state.stream_service
        └── health_check()            # 流服务健康检查
```

### 被引用路径

```
v1/src/api/main.py
    └── from src.api.routers import health
        └── app.include_router(health.router, prefix="/health", tags=["Health"])
```

## 依赖与外部交互

### 第三方依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| psutil | - | 系统资源监控（CPU、内存、磁盘、网络） |
| fastapi | - | APIRouter、HTTPException、Request |
| pydantic | - | BaseModel、Field 数据验证 |

### 服务交互

```
┌─────────────────────────────────────────────────────────────┐
│                        health.py                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Hardware   │  │    Pose      │  │   Stream     │      │
│  │   Service    │  │   Service    │  │   Service    │      │
│  │              │  │              │  │              │      │
│  │ health_check │  │ health_check │  │ health_check │      │
│  │ is_ready     │  │ is_ready     │  │ is_ready     │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
│         └─────────────────┼─────────────────┘               │
│                           ▼                                 │
│                   ┌──────────────┐                         │
│                   │   状态聚合    │                         │
│                   │   响应生成    │                         │
│                   └──────────────┘                         │
│                           │                                 │
│                           ▼                                 │
│                   ┌──────────────┐                         │
│                   │  JSON 响应   │                         │
│                   └──────────────┘                         │
└─────────────────────────────────────────────────────────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **CPU 采样阻塞**：`psutil.cpu_percent(interval=1)` 会阻塞 1 秒，在高并发场景下可能影响响应时间
   - **位置**：`get_system_metrics()` 函数第 303 行
   - **建议**：使用 `interval=0` 或改为异步采样

2. **服务状态强依赖**：如果某个服务健康检查方法抛出异常，会导致整体健康检查失败
   - **当前处理**：已使用 try-except 捕获，但会标记为 unhealthy

3. **内存阈值硬编码**：内存检查阈值 90% 和磁盘 1GB 为硬编码
   - **位置**：`check_memory_availability()` 和 `check_disk_space()`
   - **建议**：移至配置文件

### 边界条件

| 场景 | 行为 |
|------|------|
| 服务未初始化 | 返回 degraded 状态，组件标记为 unavailable |
| psutil 调用失败 | 返回空字典或 False，记录错误日志 |
| 认证失败（/metrics） | 仍返回基础指标，详细指标需要认证 |
| 高并发健康检查 | CPU 采样可能导致响应延迟 |

### 改进建议

1. **异步系统指标收集**

```python
async def get_system_metrics_async() -> Dict[str, Any]:
    """异步获取系统指标，避免阻塞"""
    loop = asyncio.get_event_loop()
    
    # 在线程池中执行阻塞调用
    cpu_percent = await loop.run_in_executor(
        None, psutil.cpu_percent, 0.1  # 减少采样时间
    )
    # ... 其他指标
```

2. **健康检查缓存机制**

```python
# 添加缓存避免频繁检查
@lru_cache(maxsize=1)
def get_cached_health_status(ttl: int = 5) -> Dict[str, Any]:
    """缓存健康检查结果 5 秒"""
    return _perform_health_check()
```

3. **可配置阈值**

```python
# 在 settings.py 中添加
class Settings(BaseSettings):
    health_memory_threshold: float = 90.0  # 内存阈值百分比
    health_disk_threshold_gb: float = 1.0  # 磁盘阈值 GB
    health_check_timeout: float = 5.0      # 健康检查超时
```

4. **健康检查并行化**

```python
async def health_check(request: Request):
    """并行执行各组件健康检查"""
    services = {
        'hardware': getattr(request.app.state, 'hardware_service', None),
        'pose': getattr(request.app.state, 'pose_service', None),
        'stream': getattr(request.app.state, 'stream_service', None),
    }
    
    # 并行执行
    results = await asyncio.gather(
        *[check_service_health(name, svc) for name, svc in services.items()],
        return_exceptions=True
    )
    # ... 处理结果
```

5. **添加数据库健康检查**

```python
# 如果配置了数据库，添加数据库连接检查
if settings.database_url:
    checks["database_ready"] = await check_database_connection()
```

6. **健康检查端点分层**

```python
# 添加轻量级快速检查端点
@router.get("/health/quick")
async def quick_health_check():
    """快速健康检查，不执行耗时操作"""
    return {"status": "alive", "timestamp": datetime.utcnow()}
```
