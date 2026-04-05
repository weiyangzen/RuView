# v1/src/services/hardware_service.py 研究文档

## 场景与职责

`HardwareService` 是 WiFi-DensePose 系统的硬件接口服务层，负责管理与 WiFi 路由器的连接、CSI（Channel State Information）数据采集和硬件健康监控。它是系统与物理硬件之间的桥梁，将底层的 CSI 数据抽象为上层可用的数据流。

**核心职责：**
1. **路由器连接管理** - 通过 SSH 连接到多个 WiFi 路由器
2. **CSI 数据采集** - 定期从路由器获取 CSI 数据
3. **数据缓冲管理** - 维护最近采集的数据样本缓冲区
4. **健康监控** - 监控路由器连接状态，自动重连
5. **统计信息** - 跟踪采集成功率、采样率等指标

## 功能点目的

### 1. 路由器接口管理

通过 `RouterInterface` 类与路由器建立连接，支持：
- SSH 连接管理
- 多路由器并发管理
- 模拟模式（开发/测试时使用）

### 2. CSI 数据采集

- **轮询机制**：按配置的间隔定期采集数据
- **异步处理**：使用 asyncio 实现非阻塞数据采集
- **错误处理**：采集失败时记录错误并继续

### 3. 数据缓冲与处理

- **循环缓冲区**：维护最多 1000 个最近样本
- **元数据记录**：记录时间戳、路由器 ID、数据形状等信息
- **格式转换**：numpy 数组转 JSON 序列化

### 4. 健康监控

- **连接健康检查**：每 30 秒检查一次路由器状态
- **自动重连**：检测到连接断开时自动重连
- **统计更新**：计算平均采样率

## 具体技术实现

### 核心数据结构

```python
class HardwareService:
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        self.router_interfaces: Dict[str, RouterInterface] = {}
        self.stats = {
            "total_samples": 0,
            "successful_samples": 0,
            "failed_samples": 0,
            "average_sample_rate": 0.0,
            "last_sample_time": None,
            "connected_routers": 0
        }
        self.recent_samples = []  # 循环缓冲区，max 1000
        self.max_recent_samples = 1000
```

### 关键流程

#### 1. 服务启动流程

```
start()
├── _initialize_routers()
│   ├── domain_config.get_all_routers()
│   ├── 为每个路由器创建 RouterInterface
│   └── 建立 SSH 连接
├── is_running = True
├── 启动 collection_task（数据收集循环）
└── 启动 monitoring_task（监控循环）
```

#### 2. 数据收集流程

```
_data_collection_loop()
├── while is_running:
│   ├── _collect_data_from_routers()
│   │   ├── 遍历所有 router_interfaces
│   │   ├── interface.get_csi_data()
│   │   └── _process_collected_data()
│   │       ├── 创建样本元数据
│   │       ├── 添加到 recent_samples
│   │       └── 维护缓冲区大小
│   └── asyncio.sleep(polling_interval)
```

#### 3. 健康监控流程

```
_monitoring_loop()
├── while is_running:
│   ├── _monitor_router_health()
│   │   ├── 遍历所有接口检查健康状态
│   │   └── 不健康时尝试重连
│   ├── _update_sample_rate_stats()
│   └── asyncio.sleep(30)
```

### 配置参数

| 参数 | 来源 | 说明 |
|------|------|------|
| `mock_hardware` | settings | 是否使用模拟硬件模式 |
| `hardware_polling_interval` | settings | 数据采集间隔（秒） |
| `wifi_interface` | settings | WiFi 接口名称 |
| `csi_buffer_size` | settings | CSI 缓冲区大小 |
| `router_ssh_username` | settings | SSH 用户名 |
| `router_ssh_password` | settings | SSH 密码 |

## 关键代码路径与文件引用

### 依赖导入

```python
from src.config.settings import Settings
from src.config.domains import DomainConfig
from src.core.router_interface import RouterInterface
```

### 被调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| `ServiceOrchestrator` | 直接实例化 | 服务编排管理 |
| `api/dependencies.py` | `get_hardware_service()` | API 依赖注入 |
| `health_check.py` | 健康检查接口 | 硬件健康状态检查 |

### 调用下游

| 被调用模块 | 用途 |
|------------|------|
| `RouterInterface` | 路由器连接和 CSI 数据采集 |
| `DomainConfig.get_all_routers()` | 获取路由器配置 |

## 依赖与外部交互

### 核心依赖

1. **Settings** (`src/config/settings.py`)
   - 硬件轮询间隔
   - 模拟模式开关
   - SSH 认证信息
   - 缓冲区大小配置

2. **DomainConfig** (`src/config/domains.py`)
   - 路由器配置列表
   - 路由器启用状态
   - IP 地址、端口、接口信息

3. **RouterInterface** (`src/core/router_interface.py`)
   - SSH 连接管理
   - CSI 数据获取
   - 健康检查

### 外部交互

```
┌─────────────────┐     SSH      ┌─────────────┐
│ HardwareService │◄────────────►│ WiFi Router │
│                 │   CSI Data   │             │
└─────────────────┘              └─────────────┘
         │
         │ 采集的数据
         ▼
┌─────────────────┐
│  recent_samples │ (循环缓冲区)
└─────────────────┘
         │
         │ 查询请求
         ▼
┌─────────────────┐
│   API 端点      │
└─────────────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **SSH 连接泄漏**
   - 风险：路由器连接未正确关闭可能导致资源泄漏
   - 当前处理：`stop()` 方法会调用 `_disconnect_routers()`
   - 建议：添加连接超时和心跳检测

2. **内存泄漏**
   - 风险：`recent_samples` 缓冲区可能占用大量内存
   - 当前处理：限制最多 1000 个样本
   - 建议：根据数据大小动态调整缓冲区大小

3. **异常处理不完善**
   ```python
   # 当前代码中某些异常只记录日志，未做恢复处理
   except Exception as e:
       self.logger.error(f"Error collecting data from router {router_id}: {e}")
       self.stats["failed_samples"] += 1
   ```

4. **采样率计算精度**
   - 使用 ISO 格式时间戳字符串计算时间差，存在解析开销
   - 建议：直接存储 datetime 对象

### 边界情况

1. **无路由器配置**
   - 处理：记录警告日志，服务仍可启动
   - 代码：`if not self.router_interfaces: self.logger.warning("No router interfaces configured")`

2. **所有路由器离线**
   - 处理：继续运行，定期尝试重连
   - 影响：统计数据中失败样本增加

3. **模拟模式**
   - 处理：`mock_hardware=True` 时不启动数据收集任务
   - 用途：开发和测试环境

### 改进建议

1. **连接池管理**
   ```python
   # 当前：每个路由器一个连接
   # 建议：实现连接池，支持连接复用
   class RouterConnectionPool:
       def acquire(self, router_id): ...
       def release(self, connection): ...
   ```

2. **背压机制**
   ```python
   # 当数据处理速度慢于采集速度时，需要背压控制
   async def _collect_data_from_routers(self):
       if len(self.recent_samples) >= self.max_recent_samples * 0.9:
           self.logger.warning("Buffer near full, skipping collection")
           return
   ```

3. **批量采集**
   ```python
   # 当前：逐个路由器采集
   # 建议：使用 asyncio.gather 并发采集
   results = await asyncio.gather(*[
       self._collect_from_router(router_id, interface)
       for router_id, interface in self.router_interfaces.items()
   ], return_exceptions=True)
   ```

4. **数据持久化**
   - 当前：仅保存在内存缓冲区
   - 建议：添加可选的持久化到数据库或文件系统

5. **配置热更新**
   ```python
   async def reload_router_config(self):
       """支持运行时重新加载路由器配置"""
       await self._disconnect_routers()
       await self._initialize_routers()
   ```

6. **指标暴露**
   - 当前：通过 `get_metrics()` 方法返回
   - 建议：集成 Prometheus 格式指标导出
