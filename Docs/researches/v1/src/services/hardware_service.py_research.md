# v1/src/services/hardware_service.py 研究文档

## 场景与职责

`HardwareService` 是 WiFi-DensePose 系统的硬件接口层核心组件，负责管理与 WiFi 路由器的连接、CSI（Channel State Information）数据采集、以及硬件健康监控。该服务是系统数据输入的源头，将物理世界的 WiFi 信号转换为可供姿态估计处理的数字信号。

### 核心职责
1. **路由器连接管理**: 通过 SSH 与多个 WiFi 路由器建立和维护连接
2. **CSI 数据采集**: 定期从路由器获取 CSI 数据（信道状态信息）
3. **数据缓冲管理**: 维护最近采集的 CSI 样本缓冲区（默认 1000 条）
4. **健康监控**: 监控路由器连接状态，自动重连异常设备
5. **统计追踪**: 记录采集成功率、采样率等关键指标

## 功能点目的

### 1. 路由器接口管理
- **目的**: 抽象不同品牌/型号路由器的差异，提供统一的 CSI 数据访问接口
- **实现**: 通过 `RouterInterface` 类封装 SSH 连接和 CSI 命令执行
- **配置来源**: `DomainConfig.get_all_routers()` 提供路由器列表

### 2. 数据采集循环
- **目的**: 持续、稳定地从所有配置的路由器采集 CSI 数据
- **实现**: `_data_collection_loop()` 后台任务，按 `hardware_polling_interval` 间隔执行
- **异常处理**: 单路由器采集失败不影响其他路由器，记录错误并继续

### 3. 数据样本缓冲
- **目的**: 支持历史数据查询和实时流处理
- **实现**: `recent_samples` 列表（maxlen=1000），存储带时间戳的 CSI 样本
- **数据结构**: `{"router_id": str, "timestamp": str, "data": np.ndarray, "metadata": dict}`

### 4. 健康监控与自动恢复
- **目的**: 确保硬件层的高可用性
- **实现**: `_monitoring_loop()` 每 30 秒检查一次路由器健康状态
- **恢复机制**: 检测到不健康连接时自动尝试重连

## 具体技术实现

### 关键数据结构

```python
# 行 37-44: 采集统计
self.stats = {
    "total_samples": 0,           # 总采集次数
    "successful_samples": 0,      # 成功次数
    "failed_samples": 0,          # 失败次数
    "average_sample_rate": 0.0,   # 平均采样率（Hz）
    "last_sample_time": None,     # 最后采集时间
    "connected_routers": 0        # 当前连接的路由器数
}

# 行 51-52: 数据缓冲区
self.recent_samples = []          # CSI 样本列表
self.max_recent_samples = 1000    # 缓冲区上限
```

### 核心流程

#### 1. 服务启动流程（`start()` 方法，行 58-82）
```
1. 检查 is_running 状态，避免重复启动
2. 调用 _initialize_routers() 初始化所有路由器连接
3. 创建数据采集中断任务（非 mock 模式）
4. 创建监控循环后台任务
5. 设置 is_running = True
```

#### 2. 路由器初始化（`_initialize_routers()` 方法，行 108-144）
```python
# 关键代码（行 121-134）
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

#### 3. 数据采集流程（`_collect_data_from_routers()` 方法，行 198-219）
```python
for router_id, interface in self.router_interfaces.items():
    csi_data = await interface.get_csi_data()
    if csi_data is not None:
        await self._process_collected_data(router_id, csi_data)
        self.stats["successful_samples"] += 1
    else:
        self.stats["failed_samples"] += 1
```

#### 4. 采样率计算（`_update_sample_rate_stats()` 方法，行 279-303）
```python
# 基于最近 100 个样本的时间戳计算平均采样间隔
recent_count = min(100, len(self.recent_samples))
recent_samples = self.recent_samples[-recent_count:]

# 计算时间差并求平均
time_diffs = []
for i in range(1, len(recent_samples)):
    t1 = datetime.fromisoformat(recent_samples[i-1]["timestamp"])
    t2 = datetime.fromisoformat(recent_samples[i]["timestamp"])
    diff = (t2 - t1).total_seconds()
    if diff > 0:
        time_diffs.append(diff)

avg_interval = sum(time_diffs) / len(time_diffs)
self.stats["average_sample_rate"] = 1.0 / avg_interval
```

### 配置依赖

| 配置项 | 来源 | 用途 |
|-------|------|------|
| `mock_hardware` | `Settings` | 是否使用模拟硬件（开发模式）|
| `hardware_polling_interval` | `Settings` | 数据采集间隔（秒）|
| `router_ssh_username` | `Settings` | 默认 SSH 用户名 |
| `router_ssh_password` | `Settings` | 默认 SSH 密码 |
| `wifi_interface` | `Settings` | WiFi 接口名称 |
| `csi_buffer_size` | `Settings` | CSI 缓冲区大小 |

## 关键代码路径与文件引用

### 内部依赖
```
hardware_service.py
├── src.config.settings.Settings
├── src.config.domains.DomainConfig
└── src.core.router_interface.RouterInterface
```

### 被调用路径
```
src/api/dependencies.py::get_hardware_service()  # 服务实例化
src/services/orchestrator.py::_initialize_application_services()  # 编排器初始化
src/services/health_check.py::_check_hardware_health()  # 健康检查
```

### 关键方法清单

| 方法名 | 行号 | 职责 | 调用频率 |
|-------|------|------|---------|
| `start()` | 58 | 启动服务 | 服务启动时一次 |
| `stop()` | 84 | 停止服务 | 服务关闭时一次 |
| `_initialize_routers()` | 108 | 初始化路由器连接 | 启动时 |
| `_data_collection_loop()` | 158 | 数据采集主循环 | 持续运行 |
| `_monitoring_loop()` | 180 | 健康监控循环 | 每 30 秒 |
| `_collect_data_from_routers()` | 198 | 执行单次采集 | 每 polling_interval |
| `_process_collected_data()` | 221 | 处理采集数据 | 每次采集成功 |
| `get_recent_data()` | 350 | 获取最近样本 | API 调用时 |
| `health_check()` | 445 | 健康检查 | 健康检查触发时 |

## 依赖与外部交互

### 依赖模块详情

#### 1. RouterInterface (`src/core/router_interface.py`)
- **职责**: 封装单个路由器的连接和 CSI 数据获取
- **交互方式**: `HardwareService` 维护 `Dict[str, RouterInterface]` 字典
- **关键方法**: `connect()`, `disconnect()`, `get_csi_data()`, `check_health()`

#### 2. Settings (`src/config/settings.py`)
- **配置项使用**:
  - `mock_hardware`: 控制是否使用模拟模式
  - `hardware_polling_interval`: 控制采集频率
  - `router_ssh_username/password`: SSH 认证信息

#### 3. DomainConfig (`src/config/domains.py`)
- **使用方法**: `domain_config.get_all_routers()` 获取路由器配置列表
- **返回类型**: `List[RouterConfig]`

### 异常处理策略

```python
# 行 79-82: 启动异常处理
try:
    # 初始化逻辑
except Exception as e:
    self.last_error = str(e)
    self.logger.error(f"Failed to start hardware service: {e}")
    raise

# 行 216-219: 单路由器采集异常处理
try:
    csi_data = await interface.get_csi_data()
except Exception as e:
    self.logger.error(f"Error collecting data from router {router_id}: {e}")
    self.stats["failed_samples"] += 1
```

## 风险、边界与改进建议

### 当前风险

#### 1. **SSH 连接稳定性**
- **风险**: 路由器 SSH 连接可能因网络波动断开，导致采集中断
- **当前缓解**: `_monitoring_loop()` 每 30 秒检查并重连
- **潜在问题**: 30 秒间隔内可能丢失数据

#### 2. **内存泄漏风险**
- **风险**: `recent_samples` 缓冲区固定 1000 条，但每条包含 numpy 数组
- **计算**: 假设 CSI 数据为 (3, 56) 的 float64 数组，每条约 1.3KB，总计约 1.3MB，可控

#### 3. **并发采集阻塞**
- **风险**: `_collect_data_from_routers()` 顺序遍历路由器，单路由器慢响应影响整体
- **改进建议**: 使用 `asyncio.gather()` 并行采集

#### 4. **Mock 模式与生产模式差异**
- **风险**: `mock_mode` 下 `RouterInterface` 行为差异大，可能导致测试通过但生产失败
- **当前缓解**: 模拟数据生成在 `src/testing` 模块，与生产代码分离

### 边界条件

| 边界条件 | 处理方式 |
|---------|---------|
| 无路由器配置 | 记录警告日志，服务仍启动（行 139-140）|
| 路由器认证失败 | 抛出异常，启动失败 |
| CSI 数据为 None | 计入失败统计，继续下一台（行 211-212）|
| 缓冲区满 | 自动丢弃最旧数据（Python list 切片）|
| 服务未启动时调用 | 部分方法检查 `is_running`，部分直接操作 |

### 改进建议

#### 1. **并行采集优化**
```python
# 当前（顺序）
for router_id, interface in self.router_interfaces.items():
    csi_data = await interface.get_csi_data()

# 建议（并行）
results = await asyncio.gather(
    *[interface.get_csi_data() for interface in self.router_interfaces.values()],
    return_exceptions=True
)
```

#### 2. **采集速率自适应**
```python
# 根据系统负载动态调整 polling_interval
if self.stats["average_sample_rate"] < target_rate * 0.8:
    self.settings.hardware_polling_interval *= 0.9  # 加快采集
```

#### 3. **数据持久化**
```python
# 当前仅内存缓冲，建议添加可选的磁盘/数据库存储
async def _persist_sample(self, sample: dict):
    if self.settings.enable_csi_persistence:
        await self.db.save_csi_sample(sample)
```

#### 4. **健康检查细化**
```python
# 当前仅检查连接状态，建议添加：
- CSI 数据质量检查（信噪比、丢包率）
- 路由器负载监控
- 采集延迟监控
```

#### 5. **配置热更新**
```python
# 支持运行时添加/删除路由器
async def add_router(self, router_config: RouterConfig):
    """动态添加路由器"""
    
async def remove_router(self, router_id: str):
    """动态移除路由器"""
```

### 文件元数据
- **文件大小**: 18,523 bytes
- **行数**: 482 行
- **类数量**: 1（HardwareService）
- **方法数量**: 21 个公共/私有方法
- **复杂度**: 中等（涉及异步 I/O、状态管理、错误恢复）
- **维护优先级**: 高（核心数据输入层）
