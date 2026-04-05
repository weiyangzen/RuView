# v1/src/services/hardware_service.py 研究文档

## 场景与职责

`HardwareService` 是 WiFi-DensePose 系统的硬件接口服务层，负责管理与 WiFi 路由器的连接、CSI（Channel State Information）数据采集和硬件健康监控。该服务作为硬件抽象层，屏蔽底层硬件差异，为上层提供统一的 CSI 数据流。

**核心职责：**
- 路由器 SSH 连接管理（支持多路由器）
- CSI 数据轮询采集
- 硬件健康状态监控
- 数据缓冲区管理
- 采集统计与错误追踪

## 功能点目的

### 1. 路由器连接管理

通过 `RouterInterface` 封装与路由器的 SSH 连接，支持：
- 多路由器并发管理
- 连接健康检查与自动重连
- 模拟模式（mock mode）支持开发测试

### 2. CSI 数据采集

实现定时轮询机制，从所有连接的路由器收集 CSI 数据：
- 可配置的轮询间隔（默认 0.1s）
- 异步数据采集避免阻塞
- 采样率统计计算

### 3. 数据缓冲区

维护最近采集的 CSI 样本：
- 环形缓冲区（默认 1000 条）
- 支持按路由器过滤查询
- NumPy 数组自动序列化

### 4. 健康监控

30 秒间隔的健康检查循环：
- 路由器连接状态检测
- 自动重连机制
- 错误计数与追踪

## 具体技术实现

### 核心数据结构

```python
# 服务统计信息
self.stats = {
    "total_samples": 0,          # 总采样数
    "successful_samples": 0,     # 成功采样数
    "failed_samples": 0,         # 失败采样数
    "average_sample_rate": 0.0,  # 平均采样率 (Hz)
    "last_sample_time": None,    # 最后采样时间
    "connected_routers": 0       # 连接路由器数
}

# 样本数据结构
sample = {
    "router_id": str,
    "timestamp": str,            # ISO format
    "data": np.ndarray,          # CSI 数据
    "metadata": dict             # 元数据
}
```

### 关键流程

#### 1. 服务启动流程

```
start()
├── _initialize_routers()          # 初始化路由器连接
│   ├── domain_config.get_all_routers()  # 获取配置
│   ├── RouterInterface.connect()        # 建立连接
│   └── router_interfaces[router_id] = interface
├── is_running = True
├── _data_collection_loop()         # 启动采集任务
└── _monitoring_loop()              # 启动监控任务
```

#### 2. 数据采集流程

```
_data_collection_loop()
├── _collect_data_from_routers()
│   ├── interface.get_csi_data()    # 获取 CSI 数据
│   ├── _process_collected_data()   # 处理数据
│   │   ├── 创建元数据
│   │   ├── 添加到 recent_samples
│   │   └── 维护缓冲区大小
│   └── 更新统计信息
└── 计算睡眠间隔维持轮询频率
```

#### 3. 健康检查流程

```
_monitoring_loop() (每 30s)
├── _monitor_router_health()
│   ├── interface.check_health()    # 检查健康状态
│   └── 不健康时尝试 reconnect()
└── _update_sample_rate_stats()     # 更新采样率统计
```

### 配置参数

| 参数 | 来源 | 说明 |
|------|------|------|
| `mock_hardware` | Settings | 是否使用模拟硬件 |
| `hardware_polling_interval` | Settings | 轮询间隔（秒） |
| `csi_buffer_size` | Settings | CSI 缓冲区大小 |
| `router_ssh_username` | Settings | SSH 用户名 |
| `router_ssh_password` | Settings | SSH 密码 |

## 关键代码路径与文件引用

### 依赖关系

```
hardware_service.py
├── src.config.settings.Settings          # 配置管理
├── src.config.domains.DomainConfig       # 域配置（路由器列表）
├── src.core.router_interface.RouterInterface  # 路由器接口
└── numpy                                  # 数据处理
```

### 被调用方

| 模块 | 用途 |
|------|------|
| `src/services/orchestrator.py` | 服务编排器统一管理 |
| `src/api/dependencies.py` | FastAPI 依赖注入 |
| `src/api/routes/hardware.py` | 硬件相关 API 端点 |

### 关键方法清单

| 方法 | 行号 | 职责 |
|------|------|------|
| `__init__` | 23 | 初始化服务状态和统计 |
| `initialize/start` | 54/58 | 服务启动入口 |
| `stop` | 84 | 服务停止与资源清理 |
| `_initialize_routers` | 108 | 路由器连接初始化 |
| `_data_collection_loop` | 158 | 数据采集主循环 |
| `_monitoring_loop` | 180 | 健康监控循环 |
| `_collect_data_from_routers` | 198 | 多路由器数据采集 |
| `_process_collected_data` | 221 | 数据处理与缓冲 |
| `get_router_status` | 305 | 单路由器状态查询 |
| `get_recent_data` | 350 | 获取最近采集数据 |
| `trigger_manual_collection` | 416 | 手动触发采集 |

## 依赖与外部交互

### RouterInterface 交互

```python
# 创建连接
router_interface = RouterInterface(
    router_id=router_id,
    host=router_config.ip_address,
    port=getattr(router_config, 'ssh_port', 22),
    username=getattr(router_config, 'ssh_username', None) or self.settings.router_ssh_username,
    password=getattr(router_config, 'ssh_password', None) or self.settings.router_ssh_password,
    interface=router_config.interface,
    mock_mode=self.settings.mock_hardware
)

# 核心交互方法
await router_interface.connect()       # 建立连接
await router_interface.get_csi_data()  # 获取 CSI 数据
await router_interface.check_health()  # 健康检查
await router_interface.reconnect()     # 重新连接
```

### DomainConfig 交互

```python
# 从域配置获取路由器列表
routers = self.domain_config.get_all_routers()

# 过滤启用的路由器
for router_config in routers:
    if not router_config.enabled:
        continue
```

## 风险、边界与改进建议

### 潜在风险

1. **SSH 连接泄露**
   - 异常情况下可能未正确关闭连接
   - 建议：添加连接池管理，实现连接超时自动清理

2. **内存泄漏**
   - `recent_samples` 缓冲区在长时间运行后可能占用大量内存
   - 当前实现：环形缓冲区限制 1000 条，但每条 CSI 数据可能很大
   - 建议：添加数据大小限制，超出时压缩或持久化

3. **采样率计算不准确**
   - 基于最近 100 条样本计算，在流量波动时可能不准确
   - 建议：使用滑动窗口或指数加权移动平均

4. **异常处理不完善**
   - 部分异常仅记录日志，未触发告警机制
   - 建议：集成 MetricsService 上报异常指标

### 边界条件

| 场景 | 处理逻辑 |
|------|----------|
| 无路由器配置 | 记录警告日志，服务继续运行 |
| 所有路由器断开 | 统计信息归零，等待重连 |
| CSI 数据为 None | 计入 failed_samples |
| 模拟模式 | 跳过真实 SSH 连接，使用模拟数据 |
| 服务停止时 | 取消所有后台任务，断开所有连接 |

### 性能瓶颈

1. **轮询间隔精度**
   ```python
   elapsed = time.time() - start_time
   sleep_time = max(0, self.settings.hardware_polling_interval - elapsed)
   ```
   - Python asyncio 的 sleep 精度约 1-10ms
   - 高频采样（>100Hz）时精度不足

2. **NumPy 序列化**
   ```python
   if isinstance(sample_copy["data"], np.ndarray):
       sample_copy["data"] = sample_copy["data"].tolist()
   ```
   - 大数组转换耗时
   - 建议：使用更高效的序列化方式（如 msgpack + numpy 扩展）

### 改进建议

1. **连接池管理**
   ```python
   class RouterConnectionPool:
       def __init__(self, max_connections=10, idle_timeout=300):
           self.pool = {}
           self.max_connections = max_connections
           self.idle_timeout = idle_timeout
   ```

2. **批量数据采集**
   ```python
   async def _collect_batch_data(self, batch_size=10):
       """批量采集减少通信开销"""
       tasks = [
           interface.get_csi_data_batch(batch_size)
           for interface in self.router_interfaces.values()
       ]
       return await asyncio.gather(*tasks)
   ```

3. **智能重连策略**
   ```python
   class ReconnectStrategy:
       def __init__(self):
           self.attempts = 0
           self.backoff = ExponentialBackoff(base=1, max_delay=60)
       
       def should_reconnect(self) -> bool:
           delay = self.backoff.next()
           return time.time() - self.last_attempt > delay
   ```

4. **数据压缩存储**
   ```python
   def _compress_sample(self, sample: dict) -> bytes:
       """使用 blosc 压缩 CSI 数据"""
       import blosc
       data = sample["data"]
       compressed = blosc.compress(data.tobytes(), typesize=data.dtype.itemsize)
       return compressed
   ```

5. **指标暴露**
   ```python
   async def _emit_metrics(self):
       """向 MetricsService 上报硬件指标"""
       await self.metrics_service.set_gauge(
           "hardware_connected_routers",
           self.stats["connected_routers"]
       )
       await self.metrics_service.set_counter(
           "hardware_samples_total",
           self.stats["total_samples"]
       )
   ```

---

**文档生成时间**: 2026-04-05  
**对应代码版本**: v1/src/services/hardware_service.py (482 lines)
