# v1/src/core/router_interface.py 研究文档

## 场景与职责

`v1/src/core/router_interface.py` 是 WiFi-DensePose 系统的路由器接口模块，负责与 WiFi 路由器建立连接并采集 CSI（Channel State Information）数据。该模块提供了硬件抽象层，支持真实硬件连接（通过 SSH）和模拟模式（Mock Mode）两种工作方式，使系统能够在开发和生产环境中灵活运行。

该模块在系统中的定位：
- **所属层级**：硬件接口层（Hardware Interface Layer）
- **上游调用方**：`hardware_service.py`（硬件服务，管理多个路由器接口）
- **下游依赖**：`testing/mock_csi_generator.py`（模拟数据生成器）、`hardware/csi_extractor.py`（CSIData 定义）
- **设计模式**：适配器模式（Adapter Pattern）+ 策略模式（Mock/Real 模式切换）

**核心职责**：
1. 路由器连接管理（SSH 连接建立、断开、重连）
2. CSI 数据采集（真实硬件或模拟数据）
3. 路由器状态监控（健康检查、状态查询）
4. CSI 采集配置（信道配置等）
5. 统计信息收集（采样计数、错误追踪）

## 功能点目的

### 1. 连接管理 (`connect` / `disconnect` / `reconnect`)
- **目的**：管理与路由器的 SSH 连接生命周期
- **Mock 模式**：模拟连接，无实际网络操作
- **真实模式**：通过 `asyncssh` 建立异步 SSH 连接

### 2. CSI 数据采集 (`get_csi_data`)
- **目的**：从路由器获取 CSI 数据
- **Mock 模式**：委托给 `MockCSIGenerator` 生成合成数据
- **真实模式**：当前实现抛出 `RuntimeError`，提示需要硬件配置

### 3. 健康检查 (`check_health`)
- **目的**：监控路由器连接状态
- **Mock 模式**：始终返回健康
- **真实模式**：基于错误计数判断（错误 < 5 视为健康）

### 4. 状态查询 (`get_status` / `get_router_info`)
- **目的**：获取路由器和接口的运行时信息
- **返回信息**：连接状态、配置参数、采样统计、错误记录等

### 5. CSI 配置 (`configure_csi_collection`)
- **目的**：配置 CSI 采集参数（如信道）
- **Mock 模式**：委托给模拟生成器
- **真实模式**：当前返回 `False`，提示未实现

## 具体技术实现

### 关键流程

```
路由器接口工作流程：

1. 初始化阶段
   ┌─────────────────┐
   │   __init__()    │
   └────────┬────────┘
            │
            ▼
   ┌─────────────────┐
   │  mock_mode=True │────────▶ 初始化 MockCSIGenerator
   │  mock_mode=False│────────▶ 保存 SSH 连接参数
   └─────────────────┘

2. 连接阶段
   ┌─────────────────┐
   │    connect()    │
   └────────┬────────┘
            │
      ┌─────┴─────┐
      ▼           ▼
┌──────────┐  ┌──────────┐
│Mock Mode │  │Real Mode │
│(模拟连接) │  │(SSH连接) │
└──────────┘  └──────────┘

3. 数据采集阶段
   ┌─────────────────┐
   │  get_csi_data() │
   └────────┬────────┘
            │
      ┌─────┴─────┐
      ▼           ▼
┌──────────┐  ┌──────────────────────────┐
│Mock Mode │  │Real Mode                 │
│生成合成  │  │抛出 RuntimeError          │
│CSI数据   │  │提示需要硬件配置           │
└──────────┘  └──────────────────────────┘

4. 监控阶段
   ┌─────────────────┐
   │  check_health() │
   └────────┬────────┘
            │
      ┌─────┴─────┐
      ▼           ▼
┌──────────┐  ┌──────────┐
│Mock Mode │  │Real Mode │
│始终健康  │  │检查错误数│
└──────────┘  └──────────┘
```

### 数据结构

#### RouterInterface (路由器接口类)
```python
class RouterInterface:
    # 身份标识
    router_id: str          # 路由器唯一标识
    
    # SSH 连接参数
    host: str               # 路由器 IP 或主机名
    port: int               # SSH 端口（默认 22）
    username: str           # SSH 用户名
    password: str           # SSH 密码
    interface: str          # WiFi 接口名（默认 wlan0）
    
    # 工作模式
    mock_mode: bool         # 模拟模式开关
    
    # 连接状态
    is_connected: bool      # 连接状态
    connection: Any         # 连接对象（当前未使用）
    last_error: Optional[str]  # 最后错误信息
    
    # 数据采集统计
    last_data_time: Optional[datetime]  # 最后数据时间
    error_count: int        # 错误计数
    sample_count: int       # 采样计数
    
    # Mock 模式依赖
    _mock_csi_generator: Optional[MockCSIGenerator]  # 模拟数据生成器
```

### 关键方法实现

#### 1. Mock 生成器初始化 (`_initialize_mock_generator`)
```python
def _initialize_mock_generator(self):
    """从测试模块初始化模拟数据生成器"""
    from src.testing.mock_csi_generator import MockCSIGenerator
    self._mock_csi_generator = MockCSIGenerator()
    self._mock_csi_generator.show_banner()  # 显示警告横幅
```

#### 2. 异步连接 (`connect`)
```python
async def connect(self):
    """建立到路由器的连接"""
    if self.mock_mode:
        self.is_connected = True
        self.logger.info(f"Mock connection established to router {self.router_id}")
        return
    
    try:
        self.logger.info(f"Connecting to router {self.router_id} at {self.host}:{self.port}")
        await asyncio.sleep(0.1)  # 模拟连接延迟
        self.is_connected = True
        self.error_count = 0
        self.logger.info(f"Connected to router {self.router_id}")
    except Exception as e:
        self.last_error = str(e)
        self.error_count += 1
        self.logger.error(f"Failed to connect to router {self.router_id}: {e}")
        raise
```

#### 3. 真实 CSI 数据采集 (`_collect_real_csi_data`)
```python
async def _collect_real_csi_data(self) -> Optional[np.ndarray]:
    """
    收集真实 CSI 数据。
    
    当前实现明确抛出 RuntimeError，因为：
    1. 真实 CSI 采集需要特定的硬件固件（Atheros CSI Tool、Nexmon CSI 等）
    2. 需要配置 SSH 连接到路由器
    3. 需要针对特定固件实现 CSI 提取命令
    
    这种显式失败比返回随机/占位数据更安全，避免误导用户。
    """
    raise RuntimeError(
        f"Real CSI data collection from router '{self.router_id}' requires "
        "hardware setup that is not configured. You must: "
        "(1) install CSI-capable firmware (e.g., Atheros CSI Tool, Nexmon CSI) on the router, "
        "(2) configure the SSH connection to the router, and "
        "(3) implement the CSI extraction command for your specific firmware. "
        "For development/testing, use mock_mode=True. "
        "See docs/hardware-setup.md for complete setup instructions."
    )
```

#### 4. 模拟 CSI 数据生成 (`_generate_mock_csi_data`)
```python
def _generate_mock_csi_data(self) -> np.ndarray:
    """委托给 MockCSIGenerator 生成合成 CSI 数据"""
    if self._mock_csi_generator is None:
        self._initialize_mock_generator()
    return self._mock_csi_generator.generate()
```

#### 5. 健康检查 (`check_health`)
```python
async def check_health(self) -> bool:
    """检查路由器连接健康状态"""
    if not self.is_connected:
        return False
    
    try:
        if self.mock_mode:
            return True  # Mock 模式始终健康
        
        # 真实模式：基于错误计数判断
        return self.error_count < 5
    except Exception as e:
        self.logger.error(f"Error checking health of router {self.router_id}: {e}")
        return False
```

#### 6. 指标收集 (`get_metrics`)
```python
def get_metrics(self) -> Dict[str, Any]:
    """获取接口指标"""
    uptime = 0
    if self.last_data_time:
        uptime = (datetime.now() - self.last_data_time).total_seconds()
    
    success_rate = 0
    if self.sample_count > 0:
        success_rate = (self.sample_count - self.error_count) / self.sample_count
    
    return {
        "router_id": self.router_id,
        "sample_count": self.sample_count,
        "error_count": self.error_count,
        "success_rate": success_rate,
        "uptime_seconds": uptime,
        "is_connected": self.is_connected,
        "mock_mode": self.mock_mode
    }
```

## 关键代码路径与文件引用

### 内部文件引用

| 引用路径 | 类型 | 说明 |
|----------|------|------|
| `src.testing.mock_csi_generator` | 条件导入 | MockCSI 数据生成器（仅 Mock 模式） |
| `src.hardware.csi_extractor` | 条件导入 | CSIData 类定义（类型检查用） |

### 被引用位置

| 引用方 | 文件路径 | 引用方式 |
|--------|----------|----------|
| HardwareService | `v1/src/services/hardware_service.py:15` | `from src.core.router_interface import RouterInterface` |
| HardwareService | `v1/src/services/hardware_service.py:121` | 创建 RouterInterface 实例 |
| 单元测试 | `v1/tests/unit/test_router_interface.py` | 基础功能测试 |
| 单元测试 | `v1/tests/unit/test_router_interface_tdd.py` | TDD 测试套件 |
| 集成测试 | `v1/tests/integration/test_hardware_integration.py` | 硬件集成测试 |

### 版本差异说明

项目中有两个 `router_interface.py` 文件：

| 文件路径 | 用途 | 差异 |
|----------|------|------|
| `v1/src/core/router_interface.py` | **当前研究对象** | 面向 CSI 数据采集，支持 Mock 模式，使用 `asyncssh` |
| `v1/src/hardware/router_interface.py` | 硬件抽象层 | 面向通用路由器管理，使用 `paramiko`，功能更完整 |

**注意**：`hardware_service.py` 引用的是 `src.core.router_interface`，而非 `src.hardware.router_interface`。

## 依赖与外部交互

### 直接依赖

```python
import logging              # 日志记录
import asyncio              # 异步 I/O
import time                 # 时间操作
from typing import Dict, List, Optional, Any  # 类型提示
from datetime import datetime  # 时间戳
import numpy as np          # 数值计算（CSI 数据格式）
```

### Mock 模式依赖

```python
# 仅在 mock_mode=True 时动态导入
from src.testing.mock_csi_generator import MockCSIGenerator
```

### 配置参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `router_id` | str | 必需 | 路由器唯一标识 |
| `host` | str | 必需 | 路由器 IP 或主机名 |
| `port` | int | 22 | SSH 端口 |
| `username` | str | "admin" | SSH 用户名 |
| `password` | str | "" | SSH 密码 |
| `interface` | str | "wlan0" | WiFi 接口名 |
| `mock_mode` | bool | False | 模拟模式开关 |

### 数据流交互

```
Mock 模式数据流：
┌─────────────────────────────────────────────────────────────┐
│ MockCSIGenerator                                            │
│ - generate() -> np.ndarray                                  │
│   Shape: (n_antennas, n_subcarriers, n_samples)             │
│   Dtype: complex64                                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ RouterInterface   │
                    │ _generate_mock_   │
                    │ csi_data()        │
                    └───────────────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ HardwareService   │
                    │ _process_collected│
                    │ _data()           │
                    └───────────────────┘

真实模式数据流（当前未实现）：
┌─────────────────────────────────────────────────────────────┐
│ Router (SSH)                                                │
│ - CSI-capable firmware                                      │
│ - Atheros CSI Tool / Nexmon CSI / etc.                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ RouterInterface   │
                    │ _collect_real_    │
                    │ csi_data()        │
                    │ [抛出异常]        │
                    └───────────────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **真实 CSI 采集未实现**
   - **风险等级**：高（影响生产部署）
   - **当前状态**：`_collect_real_csi_data()` 始终抛出 `RuntimeError`
   - **建议**：实现基于 SSH 的 CSI 命令执行和解析

2. **SSH 库未导入**
   - **风险等级**：中
   - **当前状态**：代码中引用了 SSH 连接逻辑，但未导入 `asyncssh` 或 `paramiko`
   - **建议**：添加 `import asyncssh` 并实现真实连接逻辑

3. **Mock 生成器单例问题**
   - **风险等级**：低
   - **问题**：每个 RouterInterface 实例创建独立的 MockCSIGenerator
   - **影响**：多个路由器实例时，CSI 数据不相关（可能不符合真实场景）
   - **建议**：考虑使用单例模式或共享生成器

4. **错误恢复机制不完善**
   - **风险等级**：中
   - **问题**：`get_csi_data()` 失败时返回 `None`，但没有自动重连逻辑
   - **建议**：在错误计数超过阈值时触发自动重连

### 边界条件

| 边界条件 | 处理逻辑 | 状态 |
|----------|----------|------|
| 未连接调用 `get_csi_data` | 抛出 `RuntimeError` | ✅ 已处理 |
| Mock 模式连接失败 | 记录错误日志，抛出异常 | ✅ 已处理 |
| 错误计数 >= 5 | `check_health()` 返回 False | ✅ 已处理 |
| 长时间无数据 | `uptime_seconds` 计算可能为负 | ⚠️ 需检查 |
| `mock_csi_generator` 为 None | `_generate_mock_csi_data()` 自动初始化 | ✅ 已处理 |

### 与 HardwareService 的交互问题

```python
# hardware_service.py 中的调用
router_interface = RouterInterface(
    router_id=router_id,
    host=router_config.ip_address,
    port=getattr(router_config, 'ssh_port', 22),
    username=getattr(router_config, 'ssh_username', None) or self.settings.router_ssh_username,
    password=getattr(router_config, 'ssh_password', None) or self.settings.router_ssh_password,
    interface=router_config.interface,
    mock_mode=self.settings.mock_hardware
)
```

**问题**：`hardware_service.py` 传递的参数与 `RouterInterface.__init__` 签名不完全匹配：
- `hardware_service` 使用 `router_config.ip_address`，但 `RouterInterface` 期望 `host`
- `hardware_service` 使用 `router_config.interface`，但 `RouterInterface` 期望 `interface`

**实际**：`RouterInterface` 的 `__init__` 签名使用 `host` 而非 `ip_address`，这是正确的。

### 改进建议

1. **实现真实 SSH 连接**
```python
import asyncssh

async def connect(self):
    """建立真实的 SSH 连接"""
    if self.mock_mode:
        self.is_connected = True
        return
    
    try:
        self._ssh_conn = await asyncssh.connect(
            self.host,
            port=self.port,
            username=self.username,
            password=self.password,
            known_hosts=None  # 生产环境应配置 known_hosts
        )
        self.is_connected = True
    except asyncssh.Error as e:
        self.logger.error(f"SSH connection failed: {e}")
        raise
```

2. **实现真实 CSI 采集**
```python
async def _collect_real_csi_data(self) -> Optional[np.ndarray]:
    """通过 SSH 执行 CSI 采集命令"""
    if not self.is_connected:
        raise RuntimeError("Not connected to router")
    
    # 示例：执行 CSI 采集命令（需根据实际固件调整）
    command = f"cat /sys/kernel/debug/ieee80211/phy0/{self.interface}/csi"
    
    try:
        result = await self._ssh_conn.run(command)
        if result.returncode == 0:
            return self._parse_csi_output(result.stdout)
        else:
            self.logger.error(f"CSI command failed: {result.stderr}")
            return None
    except Exception as e:
        self.error_count += 1
        self.logger.error(f"CSI collection failed: {e}")
        return None

def _parse_csi_output(self, output: str) -> np.ndarray:
    """解析 CSI 命令输出（需根据实际格式实现）"""
    # 实现特定固件的解析逻辑
    pass
```

3. **添加连接池支持**
```python
class RouterConnectionPool:
    """管理多个路由器连接，支持连接复用"""
    def __init__(self):
        self._connections: Dict[str, RouterInterface] = {}
    
    async def get_connection(self, router_id: str, config: Dict) -> RouterInterface:
        if router_id not in self._connections:
            self._connections[router_id] = RouterInterface(**config)
            await self._connections[router_id].connect()
        return self._connections[router_id]
```

4. **增强错误恢复**
```python
async def get_csi_data(self) -> Optional[np.ndarray]:
    """增强版 CSI 采集，支持自动重连"""
    if not self.is_connected:
        raise RuntimeError("Router not connected")
    
    try:
        if self.mock_mode:
            csi_data = self._generate_mock_csi_data()
        else:
            csi_data = await self._collect_real_csi_data()
        
        if csi_data is not None:
            self.last_data_time = datetime.now()
            self.sample_count += 1
            self.error_count = 0  # 重置错误计数
        else:
            self.error_count += 1
            # 自动重连逻辑
            if self.error_count >= 3:
                self.logger.warning("Too many errors, attempting reconnect")
                await self.reconnect()
        
        return csi_data
        
    except Exception as e:
        self.last_error = str(e)
        self.error_count += 1
        self.logger.error(f"Error getting CSI data: {e}")
        return None
```

5. **添加配置验证**
```python
def _validate_config(self, config: Dict[str, Any]) -> None:
    """增强配置验证"""
    required_fields = ['router_id', 'host']
    missing = [f for f in required_fields if f not in config]
    if missing:
        raise ValueError(f"Missing required fields: {missing}")
    
    # 验证主机名/IP
    import ipaddress
    try:
        ipaddress.ip_address(config['host'])
    except ValueError:
        # 可能是主机名，验证格式
        if not config['host'] or '.' not in config['host']:
            raise ValueError(f"Invalid host: {config['host']}")
    
    # 验证端口范围
    port = config.get('port', 22)
    if not (1 <= port <= 65535):
        raise ValueError(f"Invalid port: {port}")
```

6. **支持多种 CSI 固件**
```python
from enum import Enum

class CSIFirmwareType(Enum):
    ATHEROS = "atheros"
    NEXMON = "nexmon"
    ESP32 = "esp32"
    MOCK = "mock"

class RouterInterface:
    def __init__(self, ..., firmware_type: CSIFirmwareType = CSIFirmwareType.MOCK):
        self.firmware_type = firmware_type
        self._csi_parser = self._get_csi_parser()
    
    def _get_csi_parser(self):
        """根据固件类型获取对应的 CSI 解析器"""
        parsers = {
            CSIFirmwareType.ATHEROS: AtherosCSIParser(),
            CSIFirmwareType.NEXMON: NexmonCSIParser(),
            CSIFirmwareType.ESP32: ESP32CSIParser(),
            CSIFirmwareType.MOCK: MockCSIParser(),
        }
        return parsers.get(self.firmware_type)
```
