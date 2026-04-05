# v1/src/services/hardware_service.py 研究文档

## 场景与职责

`HardwareService` 是 WiFi-DensePose 系统的硬件接口服务层，负责管理与 WiFi 路由器的连接、CSI（Channel State Information）数据收集和硬件状态监控。该服务作为硬件抽象层，屏蔽了底层路由器接口的复杂性，为上层应用提供统一的硬件数据访问接口。

**核心职责：**
- 路由器连接管理：通过 SSH 连接到多个 WiFi 路由器
- CSI 数据收集：定期从路由器获取 CSI 数据
- 硬件健康监控：监控路由器连接状态，自动重连
- 数据缓冲管理：维护最近采集的 CSI 数据样本
- 统计信息收集：记录数据采集的成功率和采样率

**适用场景：**
- 生产环境：连接真实的 WiFi 路由器进行 CSI 数据采集
- 开发/测试环境：通过 `mock_hardware` 模式使用模拟数据

## 功能点目的

| 功能点 | 目的 | 关键配置 |
|--------|------|----------|
| 路由器初始化 | 根据 DomainConfig 配置初始化所有启用的路由器接口 | `router_id`, `ip_address`, `ssh_port`, `interface` |
| 数据收集循环 | 后台异步任务，定期从所有路由器收集 CSI 数据 | `hardware_polling_interval` (默认 0.1s) |
| 健康监控循环 | 每 30 秒检查一次路由器连接健康状态，自动重连 | 固定 30s 间隔 |
| 数据缓冲区 | 维护最近 1000 个 CSI 样本，支持快速查询 | `max_recent_samples` |
| 统计跟踪 | 记录总样本数、成功/失败样本数、平均采样率 | 运行时统计 |

## 具体技术实现

### 关键数据结构

```python
# 行 37-44: 数据采集统计
self.stats = {
    "total_samples": 0,
    "successful_samples": 0,
    "failed_samples": 0,
    "average_sample_rate": 0.0,
    "last_sample_time": None,
    "connected_routers": 0
}

# 行 51-52: 数据缓冲区
self.recent_samples = []
self.max_recent_samples = 1000

# 行 30: 路由器接口字典
self.router_interfaces: Dict[str, RouterInterface] = {}
```

### 核心流程

#### 1. 服务启动流程 (行 58-82)

```
start()
├── _initialize_routers()
│   ├── 从 domain_config 获取所有路由器配置
│   ├── 为每个启用的路由器创建 RouterInterface
│   └── 建立 SSH 连接
├── 设置 is_running = True
├── 启动数据收集任务 (非 mock 模式)
└── 启动健康监控任务
```

#### 2. 数据收集流程 (行 198-219)

```
_collect_data_from_routers()
├── 遍历所有路由器接口
│   ├── 调用 interface.get_csi_data()
│   ├── 成功: 调用 _process_collected_data()
│   │   └── 将数据加入 recent_samples 缓冲区
│   └── 失败: 记录错误统计
└── 更新统计数据
```

#### 3. 健康监控流程 (行 253-277)

```
_monitor_router_health()
├── 遍历所有路由器接口
│   ├── 调用 interface.check_health()
│   ├── 不健康: 尝试重连 (非 mock 模式)
│   └── 记录健康路由器数量
└── 更新 connected_routers 统计
```

### 关键代码路径

**行 108-144: 路由器初始化**
```python
async def _initialize_routers(self):
    routers = self.domain_config.get_all_routers()
    for router_config in routers:
        if not router_config.enabled:
            continue
        router_interface = RouterInterface(
            router_id=router_id,
            host=router_config.ip_address,
            port=getattr(router_config, 'ssh_port', 22),
            username=getattr(router_config, 'ssh_username', None) or self.settings.router_ssh_username,
            password=getattr(router_config, 'ssh_password', None) or self.settings.router_ssh_password,
            interface=router_config.interface,
            mock_mode=self.settings.mock_hardware
        )
        await router_interface.connect()
        self.router_interfaces[router_id] = router_interface
```

**行 158-178: 数据收集循环**
```python
async def _data_collection_loop(self):
    while self.is_running:
        start_time = time.time()
        await self._collect_data_from_routers()
        elapsed = time.time() - start_time
        sleep_time = max(0, self.settings.hardware_polling_interval - elapsed)
        if sleep_time > 0:
            await asyncio.sleep(sleep_time)
```

**行 221-251: 数据处理**
```python
async def _process_collected_data(self, router_id: str, csi_data: np.ndarray):
    metadata = {
        "router_id": router_id,
        "timestamp": datetime.now().isoformat(),
        "sample_rate": self.stats["average_sample_rate"],
        "data_shape": csi_data.shape if hasattr(csi_data, 'shape') else None
    }
    sample = {
        "router_id": router_id,
        "timestamp": metadata["timestamp"],
        "data": csi_data,
        "metadata": metadata
    }
    self.recent_samples.append(sample)
    if len(self.recent_samples) > self.max_recent_samples:
        self.recent_samples.pop(0)
```

## 关键代码路径与文件引用

### 依赖的模块

| 模块路径 | 用途 | 导入位置 |
|----------|------|----------|
| `src.config.settings.Settings` | 应用配置（SSH 凭据、轮询间隔等） | 行 13 |
| `src.config.domains.DomainConfig` | 路由器配置管理 | 行 14 |
| `src.core.router_interface.RouterInterface` | 底层路由器接口 | 行 15 |

### 调用方

| 文件路径 | 调用方法 | 用途 |
|----------|----------|------|
| `v1/src/services/orchestrator.py:83-84` | `initialize()` | 编排器初始化硬件服务 |
| `v1/src/services/orchestrator.py:143-144` | `start()` | 编排器启动硬件服务 |
| `v1/src/api/dependencies.py:50-58` | `HardwareService()` | 依赖注入获取服务实例 |
| `v1/src/services/health_check.py:246-265` | `get_status()` | 健康检查服务检查硬件状态 |

### 配置项依赖

| 配置项 | 类型 | 默认值 | 用途 |
|--------|------|--------|------|
| `mock_hardware` | bool | False | 是否使用模拟硬件模式 |
| `hardware_polling_interval` | float | 0.1 | 数据轮询间隔（秒） |
| `router_ssh_username` | str | "admin" | 默认 SSH 用户名 |
| `router_ssh_password` | str | "" | 默认 SSH 密码 |
| `wifi_interface` | str | "wlan0" | WiFi 接口名称 |
| `csi_buffer_size` | int | 1000 | CSI 缓冲区大小 |

## 依赖与外部交互

### 与 RouterInterface 的交互

```
HardwareService
├── RouterInterface.connect() - 建立 SSH 连接
├── RouterInterface.get_csi_data() - 获取 CSI 数据
├── RouterInterface.check_health() - 健康检查
├── RouterInterface.reconnect() - 重连
└── RouterInterface.disconnect() - 断开连接
```

### 与 DomainConfig 的交互

```python
# 从 DomainConfig 获取路由器配置
routers = self.domain_config.get_all_routers()
router_config.ip_address
router_config.interface
router_config.enabled
```

### 异步任务管理

服务启动时创建两个后台任务：
1. **collection_task**: 数据收集循环（仅非 mock 模式）
2. **monitoring_task**: 健康监控循环

服务停止时（行 84-106）：
- 设置 `is_running = False`
- 取消所有后台任务
- 断开所有路由器连接

## 风险、边界与改进建议

### 潜在风险

1. **SSH 连接泄露**
   - 如果路由器连接异常断开，可能无法正确清理资源
   - 建议添加连接超时和自动清理机制

2. **内存泄漏**
   - `recent_samples` 缓冲区固定大小为 1000，但每个样本包含 numpy 数组
   - 高频率采集时可能占用大量内存

3. **异常处理不完善**
   - 行 217: `_collect_data_from_routers` 中单个路由器异常不影响其他路由器，但错误仅记录日志
   - 连续失败可能导致统计数据失真

4. **采样率计算不准确**
   - 行 279-303: 采样率基于最近 100 个样本的时间差计算
   - 如果采集间隔不均匀，计算结果可能不准确

### 边界情况

1. **Mock 模式行为差异**
   - Mock 模式下不启动数据收集任务（行 72-73）
   - 但健康监控任务仍然运行
   - 可能导致 mock 模式下健康检查通过但无数据

2. **无路由器配置**
   - 行 139-140: 如果没有配置路由器，仅记录警告
   - 服务仍然标记为运行中，可能导致调用方误判

3. **重连风暴**
   - 行 267-272: 每次健康检查失败都尝试重连
   - 如果路由器永久离线，可能产生大量重连尝试

### 改进建议

1. **添加指数退避重连策略**
   ```python
   self._reconnect_backoff = {}  # router_id -> (attempt_count, next_retry_time)
   
   async def _monitor_router_health(self):
       for router_id, interface in self.router_interfaces.items():
           if not await interface.check_health():
               backoff = self._reconnect_backoff.get(router_id, (0, 0))
               if time.time() >= backoff[1]:
                   await interface.reconnect()
                   self._reconnect_backoff[router_id] = (
                       backoff[0] + 1,
                       time.time() + min(2 ** backoff[0], 300)  # 最大 5 分钟
                   )
   ```

2. **添加数据持久化选项**
   ```python
   async def _process_collected_data(self, router_id: str, csi_data: np.ndarray):
       # 现有代码...
       if self.settings.enable_csi_persistence:
           await self._persist_csi_data(sample)
   ```

3. **改进采样率计算**
   ```python
   def _update_sample_rate_stats(self):
       if len(self.recent_samples) < 10:  # 最小样本数
           return
       # 使用中位数而非平均值，减少异常值影响
       time_diffs = [...]
       if time_diffs:
           avg_interval = np.median(time_diffs)
           self.stats["average_sample_rate"] = 1.0 / avg_interval
   ```

4. **添加路由器连接池**
   - 当前每个路由器一个连接，连接数可能过多
   - 考虑实现连接池，限制并发连接数

5. **增强错误分类**
   ```python
   class HardwareError(Exception):
       pass
   
   class ConnectionError(HardwareError):
       pass
   
   class DataCollectionError(HardwareError):
       pass
   ```

6. **添加指标导出**
   - 集成 MetricsService，导出硬件相关指标
   - 如：csi_collection_rate, router_connection_status 等
