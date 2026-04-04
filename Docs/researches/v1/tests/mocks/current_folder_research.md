# v1/tests/mocks 目录深度研究文档

**研究范围**: `v1/tests/mocks/` 目录及其上下文依赖  
**研究对象**: `hardware_mocks.py` - 硬件模拟Mock实现  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/mocks/` 目录是 WiFi-DensePose 项目测试基础设施的核心组成部分，专门提供**硬件行为的模拟实现**。该目录通过软件方式模拟真实硬件（WiFi路由器、传感器阵列）的行为，使得测试可以在没有实际硬件的情况下进行。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **硬件模拟** | 模拟WiFi路由器的CSI数据采集、连接管理、状态监控 |
| **网络模拟** | 模拟多路由器网络拓扑、干扰源、网络分区 |
| **传感器模拟** | 模拟环境传感器阵列（温度、湿度、运动等） |
| **测试数据生成** | 生成符合真实物理特性的CSI数据样本 |
| **故障模拟** | 模拟连接失败、数据损坏、超时等异常情况 |

### 1.3 使用场景

1. **单元测试**: 隔离测试CSI处理器、相位消毒器等组件
2. **集成测试**: 测试路由器接口、CSI提取器与处理管道的集成
3. **端到端测试**: 模拟完整的姿态检测流程
4. **性能测试**: 模拟高负载场景下的系统表现
5. **故障恢复测试**: 模拟网络中断、硬件故障后的系统恢复

---

## 2. 功能点目的

### 2.1 MockWiFiRouter - 单路由器模拟

**目的**: 模拟单个WiFi路由器的完整生命周期和CSI数据采集能力

**核心功能**:
- 连接状态管理 (OFFLINE → CONNECTING → ONLINE)
- CSI数据流生成与推送
- 心跳机制维护
- 信号质量模拟 (POOR/FAIR/GOOD/EXCELLENT)
- 温度监控与过热告警
- 错误率模拟

**关键设计决策**:
```python
# 使用numpy生成符合物理特性的CSI数据
def _generate_csi_sample(self) -> Dict[str, Any]:
    # 基础幅度和相位矩阵
    amplitude = np.random.uniform(0.2, 0.8, (num_antennas, num_subcarriers))
    phase = np.random.uniform(-np.pi, np.pi, (num_antennas, num_subcarriers))
    
    # 根据信号质量添加噪声
    noise_level = self._get_noise_level_by_quality()
    amplitude += np.random.normal(0, noise_level, amplitude.shape)
    
    # 模拟数据包错误
    if random.random() < self.error_rate:
        corruption_mask = np.random.random(amplitude.shape) < 0.1
        amplitude[corruption_mask] = 0
```

### 2.2 MockRouterNetwork - 网络拓扑模拟

**目的**: 模拟多路由器协同工作的网络环境

**核心功能**:
- 路由器注册与发现
- 批量连接/断开管理
- 网络健康度计算
- 网络分区模拟 (Network Partition)
- 干扰源建模

**距离计算与干扰传播**:
```python
def _calculate_distance(self, loc1: Dict[str, float], loc2: Dict[str, float]) -> float:
    """三维欧几里得距离计算"""
    dx = loc1.get("x", 0) - loc2.get("x", 0)
    dy = loc1.get("y", 0) - loc2.get("y", 0)
    dz = loc1.get("z", 0) - loc2.get("z", 0)
    return np.sqrt(dx**2 + dy**2 + dz**2)

# 干扰源影响范围: 50米内
if distance < 50:
    if strength > 0.5:
        router.set_signal_quality(SignalQuality.POOR)
```

### 2.3 MockSensorArray - 环境传感器模拟

**目的**: 模拟环境传感器阵列，用于多模态融合测试

**支持的传感器类型**:
| 传感器 | 单位 | 范围 | 模拟特性 |
|--------|------|------|----------|
| temperature | celsius | 15-35 | 随机漂移 |
| humidity | percent | 30-70 | 随机漂移 |
| pressure | hPa | 980-1050 | 随机漂移 |
| light | lux | 0-1000 | 随机漂移 |
| motion | boolean | True/False | 10%触发概率 |
| sound | dB | 20-80 | 随机漂移 |

**事件模拟能力**:
- `motion_detected`: 运动检测事件
- `temperature_spike`: 温度飙升
- `loud_noise`: 噪音检测

### 2.4 工具函数 - 测试环境快速搭建

| 函数 | 用途 |
|------|------|
| `create_test_router_network()` | 快速创建N个路由器的测试网络 |
| `create_test_sensor_array()` | 快速创建N个传感器的阵列 |
| `setup_test_hardware_environment()` | 一键搭建完整测试环境 |
| `teardown_test_hardware_environment()` | 清理测试环境 |

---

## 3. 具体技术实现

### 3.1 关键数据结构与协议

#### 3.1.1 RouterConfig 数据类
```python
@dataclass
class RouterConfig:
    router_id: str
    frequency: float = 5.8e9      # 5.8 GHz 默认
    bandwidth: float = 80e6        # 80 MHz 默认
    num_antennas: int = 4
    num_subcarriers: int = 64
    tx_power: float = 20.0         # dBm
    location: Dict[str, float] = field(default_factory=lambda: {"x": 0, "y": 0, "z": 0})
    firmware_version: str = "1.2.3"
```

#### 3.1.2 CSI数据输出格式
```python
{
    "timestamp": "2026-04-05T05:42:14.069866",  # ISO格式
    "router_id": "router_001",
    "amplitude": [[0.5, 0.6, ...], ...],        # (num_antennas, num_subcarriers)
    "phase": [[0.1, -0.5, ...], ...],           # (num_antennas, num_subcarriers)
    "frequency": 5800000000.0,                   # Hz
    "bandwidth": 80000000.0,                     # Hz
    "num_antennas": 4,
    "num_subcarriers": 64,
    "signal_quality": "good",
    "temperature": 45.0,                         # 摄氏度
    "tx_power": 20.0,
    "sequence_number": 42
}
```

#### 3.1.3 状态机枚举
```python
class RouterStatus(Enum):
    OFFLINE = "offline"
    CONNECTING = "connecting"
    ONLINE = "online"
    ERROR = "error"
    MAINTENANCE = "maintenance"

class SignalQuality(Enum):
    POOR = "poor"         # 噪声水平 0.3
    FAIR = "fair"         # 噪声水平 0.2
    GOOD = "good"         # 噪声水平 0.1
    EXCELLENT = "excellent"  # 噪声水平 0.05
```

### 3.2 关键流程实现

#### 3.2.1 CSI流生成流程
```
start_csi_streaming(sample_rate)
    ↓
创建 _streaming_task (asyncio.Task)
    ↓
_csi_streaming_loop(sample_rate)
    ├── 计算 interval = 1.0 / sample_rate
    ├── while is_streaming:
    │     ├── _generate_csi_sample()
    │     ├── 存入 buffer (限制1000条)
    │     ├── 触发 on_csi_data 回调
    │     └── await asyncio.sleep(interval * random.uniform(0.9, 1.1))  # 添加抖动
    └── 处理 CancelledError
```

#### 3.2.2 心跳维护流程
```
connect() 成功
    ↓
创建 _heartbeat_task
    ↓
_heartbeat_loop()
    ├── while status == ONLINE:
    │     ├── 更新 last_heartbeat
    │     ├── 递增 uptime_seconds
    │     ├── 模拟温度变化 (±1°C, 限制30-80°C范围)
    │     ├── 温度>75°C时触发告警并降级信号质量
    │     └── await asyncio.sleep(1.0)
    └── 处理 CancelledError
```

#### 3.2.3 网络分区模拟流程
```
simulate_network_partition(router_ids, duration_seconds)
    ↓
创建异步任务 partition_task
    ↓
将指定路由器状态设为 ERROR
    ↓
触发 on_status_change 回调
    ↓
await asyncio.sleep(duration_seconds)
    ↓
重新连接受影响的路由器
```

### 3.3 回调机制设计

```python
self.callbacks = {
    "on_status_change": [],  # 状态变更回调
    "on_csi_data": [],       # CSI数据回调
    "on_error": []           # 错误回调
}

# 回调支持同步和异步函数
async def _notify_csi_data(self, data: Dict[str, Any]):
    for callback in self.callbacks["on_csi_data"]:
        try:
            if asyncio.iscoroutinefunction(callback):
                await callback(data)
            else:
                callback(data)
        except Exception:
            pass  # 忽略回调错误，避免影响主流程
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 核心内容 |
|----------|------|----------|
| `v1/tests/mocks/hardware_mocks.py` | 712 | 完整的硬件模拟实现 |

### 4.2 相关测试文件

| 文件路径 | 用途 | 与mocks的关系 |
|----------|------|---------------|
| `v1/tests/integration/test_hardware_integration.py` | 硬件集成测试 | 内嵌了独立的MockRouterInterface，未直接使用hardware_mocks |
| `v1/tests/integration/test_csi_pipeline.py` | CSI管道集成测试 | 使用unittest.mock进行patch，未使用hardware_mocks |
| `v1/tests/unit/test_router_interface.py` | 路由器接口单元测试 | 使用unittest.mock.Mock |
| `v1/tests/fixtures/csi_data.py` | CSI数据生成器 | 独立的CSIDataGenerator，与hardware_mocks功能重叠 |
| `v1/tests/fixtures/api_client.py` | API测试客户端 | MockAPIClient、MockWebSocketClient |

### 4.3 生产代码依赖

| 文件路径 | 用途 | 说明 |
|----------|------|------|
| `v1/src/hardware/router_interface.py` | 真实路由器接口 | 通过SSH与路由器通信 |
| `v1/src/hardware/csi_extractor.py` | CSI数据提取器 | 支持ESP32和路由器格式解析 |
| `v1/src/config/domains.py` | 配置数据类 | 定义了生产环境用的RouterConfig |

### 4.4 关键代码片段引用

**文件**: `v1/tests/mocks/hardware_mocks.py:48-71`
```python
class MockWiFiRouter:
    """Mock WiFi router with CSI capabilities."""
    
    def __init__(self, config: RouterConfig):
        self.config = config
        self.status = RouterStatus.OFFLINE
        self.signal_quality = SignalQuality.GOOD
        self.is_streaming = False
        self.connected_devices = []
        self.csi_data_buffer = []
        self.error_rate = 0.01  # 1% error rate
        self.latency_ms = 5.0
        self.throughput_mbps = 100.0
        self.temperature_celsius = 45.0
        self.uptime_seconds = 0
```

**文件**: `v1/tests/mocks/hardware_mocks.py:192-236`
```python
def _generate_csi_sample(self) -> Dict[str, Any]:
    """Generate realistic CSI sample."""
    # Base amplitude and phase matrices
    amplitude = np.random.uniform(0.2, 0.8, (self.config.num_antennas, self.config.num_subcarriers))
    phase = np.random.uniform(-np.pi, np.pi, (self.config.num_antennas, self.config.num_subcarriers))
    
    # Add signal quality effects
    if self.signal_quality == SignalQuality.POOR:
        noise_level = 0.3
    elif self.signal_quality == SignalQuality.FAIR:
        noise_level = 0.2
    elif self.signal_quality == SignalQuality.GOOD:
        noise_level = 0.1
    else:  # EXCELLENT
        noise_level = 0.05
    
    # Add noise
    amplitude += np.random.normal(0, noise_level, amplitude.shape)
    phase += np.random.normal(0, noise_level * np.pi, phase.shape)
```

**文件**: `v1/tests/mocks/hardware_mocks.py:326-356`
```python
class MockRouterNetwork:
    """Mock network of WiFi routers."""
    
    def __init__(self):
        self.routers = {}
        self.network_topology = {}
        self.interference_sources = []
        self.global_callbacks = {
            "on_router_added": [],
            "on_router_removed": [],
            "on_network_event": []
        }
    
    def add_router(self, config: RouterConfig) -> MockWiFiRouter:
        """Add router to network."""
        if config.router_id in self.routers:
            raise ValueError(f"Router {config.router_id} already exists")
        
        router = MockWiFiRouter(config)
        self.routers[config.router_id] = router
        
        # Register for router events
        router.register_callback("on_status_change", self._on_router_status_change)
        router.register_callback("on_error", self._on_router_error)
```

---

## 5. 依赖与外部交互

### 5.1 依赖库

```python
import asyncio          # 异步IO核心
import numpy as np      # 数值计算，CSI数据生成
from datetime import datetime, timedelta  # 时间戳
from typing import Dict, Any, List, Optional, Callable, AsyncGenerator
from unittest.mock import AsyncMock, MagicMock  # 未实际使用
import json             # 未实际使用
import random           # 随机数生成
from dataclasses import dataclass, field
from enum import Enum
```

### 5.2 与生产代码的关联

#### 5.2.1 RouterConfig 命名冲突

**测试Mock中的定义** (`v1/tests/mocks/hardware_mocks.py:36-46`):
```python
@dataclass
class RouterConfig:
    router_id: str
    frequency: float = 5.8e9
    bandwidth: float = 80e6
    # ...
```

**生产代码中的定义** (`v1/src/config/domains.py:86-150`):
```python
@dataclass
class RouterConfig:
    router_id: str
    name: str
    hardware_type: HardwareType
    ip_address: str
    mac_address: str
    # ...
```

**分析**: 两个`RouterConfig`定义不兼容。Mock版本专注于CSI参数，生产版本包含网络配置和管理字段。这导致`hardware_mocks`无法直接与生产代码的配置系统互操作。

#### 5.2.2 CSI数据格式兼容性

Mock生成的CSI数据格式:
```python
{
    "amplitude": [...],  # list of lists
    "phase": [...],      # list of lists
    "frequency": float,
    # ...
}
```

生产代码`CSIData` dataclass (`v1/src/hardware/csi_extractor.py:31-42`):
```python
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray  # numpy array
    phase: np.ndarray      # numpy array
    frequency: float
    # ...
```

**兼容性**: 基本兼容，但Mock输出list而生产代码使用numpy array，需要转换。

### 5.3 测试框架集成

当前`hardware_mocks.py`中的类**未被任何测试文件直接导入使用**。测试文件采用以下替代方案:

1. **`test_hardware_integration.py`**: 内嵌了独立的`MockRouterInterface`类
2. **`test_csi_pipeline.py`**: 使用`unittest.mock.Mock`和`patch`
3. **`test_router_interface.py`**: 使用`unittest.mock.Mock`模拟SSH客户端
4. **`csi_data.py`**: 独立的`CSIDataGenerator`类，功能与`hardware_mocks`重叠

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码孤儿问题 (High)

**风险**: `hardware_mocks.py`中的类未被任何测试实际使用，成为"孤儿代码"

**证据**:
```bash
$ grep -r "from tests.mocks" v1/
# 无结果

$ grep -r "hardware_mocks" v1/ --include="*.py"
# 仅文件自身和文档引用
```

**影响**: 
- 维护成本浪费
- 代码与实际测试需求脱节
- 无法保证Mock行为与生产代码一致

#### 6.1.2 配置不兼容问题 (Medium)

**风险**: Mock的`RouterConfig`与生产代码`RouterConfig`字段完全不同

**影响**:
- 无法使用Mock进行配置相关的集成测试
- 需要额外的适配层才能互通

#### 6.1.3 物理模型简化 (Low)

**风险**: CSI数据生成使用简化的随机模型，缺乏真实物理特性

**当前实现**:
```python
amplitude = np.random.uniform(0.2, 0.8, (num_antennas, num_subcarriers))
```

**真实CSI特性缺失**:
- 子载波间相关性
- 天线阵列几何效应
- 多径传播模型
- 人体运动对信号的特定影响模式

### 6.2 边界情况

#### 6.2.1 资源管理边界

```python
# CSI buffer 上限硬编码为1000
def _csi_streaming_loop(self, sample_rate: int):
    if len(self.csi_data_buffer) > 1000:
        self.csi_data_buffer = self.csi_data_buffer[-1000:]
```

**边界问题**: 高采样率(10kHz)下，1000样本仅0.1秒数据，可能不足以支持某些分析场景。

#### 6.2.2 并发边界

```python
async def connect_all_routers(self) -> Dict[str, bool]:
    tasks = []
    for router_id, router in self.routers.items():
        task = asyncio.create_task(router.connect())
        tasks.append((router_id, task))
```

**边界问题**: 大量路由器并发连接时，可能触发系统连接数限制。

#### 6.2.3 异常处理边界

```python
async def _notify_error(self, error_message: str):
    for callback in self.callbacks["on_error"]:
        try:
            # ...
        except Exception:
            pass  # 完全静默处理异常
```

**边界问题**: 回调异常被完全吞没，可能导致调试困难。

### 6.3 改进建议

#### 6.3.1 短期改进 (立即实施)

1. **整合测试Mock**
   - 将`test_hardware_integration.py`中的`MockRouterInterface`迁移到`hardware_mocks.py`
   - 统一使用`hardware_mocks`中的实现

2. **修复导入问题**
   ```python
   # 当前测试文件使用内嵌Mock
   class MockRouterInterface:
       ...
   
   # 应改为
   from tests.mocks.hardware_mocks import MockWiFiRouter, MockRouterNetwork
   ```

3. **添加__init__.py**
   ```bash
   touch v1/tests/mocks/__init__.py
   ```
   使mocks成为可导入的Python包

#### 6.3.2 中期改进 (1-2周)

1. **配置对齐**
   ```python
   # 建议: Mock RouterConfig继承或适配生产配置
   from src.config.domains import RouterConfig as ProductionRouterConfig
   
   class MockRouterConfig:
       def __init__(self, production_config: ProductionRouterConfig):
           self.router_id = production_config.router_id
           # 映射字段...
   ```

2. **增强物理模型**
   - 引入`CSIDataGenerator` (`v1/tests/fixtures/csi_data.py`) 的物理模型
   - 支持场景化数据生成（空房间、单人、多人）

3. **添加健康检查**
   ```python
   def validate_mock_consistency(self) -> List[str]:
       """验证Mock行为与生产代码一致性"""
       errors = []
       # 检查CSI数据格式
       # 检查状态转换
       # 检查回调触发
       return errors
   ```

#### 6.3.3 长期改进 (1月+)

1. **硬件抽象层 (HAL)**
   ```python
   # 定义统一接口
   class HardwareInterface(Protocol):
       async def connect(self) -> bool: ...
       async def get_csi_data(self) -> CSIData: ...
   
   # 真实实现
   class RealRouter(HardwareInterface): ...
   
   # Mock实现
   class MockRouter(HardwareInterface, MockWiFiRouter): ...
   ```

2. **场景化测试框架**
   ```python
   @scenario("fall_detection")
   async def test_fall_detection():
       env = await setup_scenario("living_room", num_people=1)
       await env.simulate_fall()
       assert env.detected_fall is True
   ```

3. **性能基准**
   - 记录Mock生成CSI数据的性能基准
   - 对比真实硬件性能，确保Mock不会给出不切实际的性能预期

### 6.4 技术债务追踪

| 债务项 | 严重程度 | 工作量 | 建议解决时间 |
|--------|----------|--------|--------------|
| 孤儿代码 | High | 2天 | 立即 |
| 配置不兼容 | Medium | 3天 | 1周内 |
| 物理模型简化 | Low | 5天 | 1月内 |
| 缺少__init__.py | Low | 10分钟 | 立即 |
| 异常静默处理 | Medium | 1天 | 1周内 |

---

## 7. 总结

`v1/tests/mocks/hardware_mocks.py` 是一个设计良好的硬件模拟实现，具备以下特点:

**优点**:
- 完整的路由器生命周期模拟
- 支持多路由器网络拓扑
- 环境传感器模拟能力
- 故障和干扰模拟
- 异步设计符合生产代码模式

**问题**:
- **未被实际使用** - 这是最严重的问题
- 与生产代码配置不兼容
- 物理模型过于简化

**建议优先级**:
1. 立即整合到现有测试中，消除孤儿代码状态
2. 对齐配置系统，确保Mock与生产代码兼容
3. 逐步增强物理模型，提高测试真实性

---

*文档结束*
