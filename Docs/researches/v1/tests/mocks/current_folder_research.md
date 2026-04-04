# v1/tests/mocks 目录深度研究文档

## 目录

- [1. 场景与职责](#1-场景与职责)
- [2. 功能点目的](#2-功能点目的)
- [3. 具体技术实现](#3-具体技术实现)
- [4. 关键代码路径与文件引用](#4-关键代码路径与文件引用)
- [5. 依赖与外部交互](#5-依赖与外部交互)
- [6. 风险、边界与改进建议](#6-风险边界与改进建议)

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/mocks/` 目录是 WiFi-DensePose 项目的硬件模拟测试基础设施，专门用于在没有真实硬件（WiFi路由器、CSI采集设备）的情况下进行系统测试和开发。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **硬件行为模拟** | 模拟真实WiFi路由器的CSI数据流、连接状态、心跳机制 |
| **网络拓扑模拟** | 支持多路由器网络环境的构建和测试 |
| **环境传感器模拟** | 模拟温度、湿度、光照等环境传感器数据 |
| **故障场景模拟** | 模拟网络分区、信号干扰、连接断开等异常场景 |
| **测试环境搭建** | 提供便捷的测试环境初始化和清理工具函数 |

### 1.3 使用场景

1. **单元测试**: 为 `RouterInterface`, `HardwareService` 等组件提供隔离的测试依赖
2. **集成测试**: 在 `test_hardware_integration.py` 中模拟完整硬件交互流程
3. **开发环境**: 当 `mock_hardware=True` 时，替代真实硬件进行功能开发
4. **CI/CD流水线**: 无需真实硬件即可运行完整测试套件

---

## 2. 功能点目的

### 2.1 核心类功能矩阵

```
┌─────────────────────┬─────────────────────────────────────────────────────────┐
│ 类名                │ 功能目的                                                │
├─────────────────────┼─────────────────────────────────────────────────────────┤
│ RouterStatus        │ 定义路由器状态枚举 (OFFLINE/CONNECTING/ONLINE/ERROR)   │
│ SignalQuality       │ 定义信号质量等级 (POOR/FAIR/GOOD/EXCELLENT)            │
│ RouterConfig        │ 路由器配置数据类 (频率、带宽、天线数等)                 │
│ MockWiFiRouter      │ 核心模拟路由器，实现CSI数据生成和流式传输               │
│ MockRouterNetwork   │ 多路由器网络管理，支持拓扑操作和网络事件                │
│ MockSensorArray     │ 环境传感器阵列模拟 (温度/湿度/压力/光照/运动/声音)      │
└─────────────────────┴─────────────────────────────────────────────────────────┘
```

### 2.2 工具函数功能

| 函数 | 目的 |
|------|------|
| `create_test_router_network()` | 快速创建包含N个路由器的测试网络 |
| `create_test_sensor_array()` | 快速创建包含N个传感器的测试阵列 |
| `setup_test_hardware_environment()` | 一键初始化完整测试环境（异步） |
| `teardown_test_hardware_environment()` | 清理测试环境，断开连接、停止监控 |

---

## 3. 具体技术实现

### 3.1 关键数据结构与协议

#### 3.1.1 CSI数据样本结构

```python
# v1/tests/mocks/hardware_mocks.py:223-236
csi_sample = {
    "timestamp": datetime.utcnow().isoformat(),      # ISO格式时间戳
    "router_id": self.config.router_id,              # 路由器标识
    "amplitude": amplitude.tolist(),                 # (num_antennas, num_subcarriers) 幅度矩阵
    "phase": phase.tolist(),                         # (num_antennas, num_subcarriers) 相位矩阵
    "frequency": self.config.frequency,              # 载波频率 (默认5.8GHz)
    "bandwidth": self.config.bandwidth,              # 带宽 (默认80MHz)
    "num_antennas": self.config.num_antennas,        # 天线数量 (默认4)
    "num_subcarriers": self.config.num_subcarriers,  # 子载波数量 (默认64)
    "signal_quality": self.signal_quality.value,     # 信号质量等级
    "temperature": self.temperature_celsius,         # 设备温度
    "tx_power": self.config.tx_power,                # 发射功率 (dBm)
    "sequence_number": len(self.csi_data_buffer)     # 序列号
}
```

#### 3.1.2 路由器配置结构

```python
# v1/tests/mocks/hardware_mocks.py:35-46
@dataclass
class RouterConfig:
    router_id: str
    frequency: float = 5.8e9      # 5.8 GHz (WiFi 5GHz频段)
    bandwidth: float = 80e6       # 80 MHz (WiFi信道带宽)
    num_antennas: int = 4         # 4x4 MIMO配置
    num_subcarriers: int = 64     # 64个子载波 (OFDM)
    tx_power: float = 20.0        # 20 dBm发射功率
    location: Dict[str, float] = field(default_factory=lambda: {"x": 0, "y": 0, "z": 0})
    firmware_version: str = "1.2.3"
```

#### 3.1.3 传感器数据结构

```python
# v1/tests/mocks/hardware_mocks.py:525-532
self.sensors = {
    "temperature": {"value": 22.0, "unit": "celsius", "range": (15, 35)},
    "humidity": {"value": 45.0, "unit": "percent", "range": (30, 70)},
    "pressure": {"value": 1013.25, "unit": "hPa", "range": (980, 1050)},
    "light": {"value": 300.0, "unit": "lux", "range": (0, 1000)},
    "motion": {"value": False, "unit": "boolean", "range": (False, True)},
    "sound": {"value": 35.0, "unit": "dB", "range": (20, 80)}
}
```

### 3.2 关键流程实现

#### 3.2.1 CSI数据生成算法

```python
# v1/tests/mocks/hardware_mocks.py:192-236
def _generate_csi_sample(self) -> Dict[str, Any]:
    # 1. 基础幅度和相位矩阵生成
    amplitude = np.random.uniform(0.2, 0.8, (num_antennas, num_subcarriers))
    phase = np.random.uniform(-np.pi, np.pi, (num_antennas, num_subcarriers))
    
    # 2. 根据信号质量添加噪声
    noise_level = {
        SignalQuality.POOR: 0.3,
        SignalQuality.FAIR: 0.2,
        SignalQuality.GOOD: 0.1,
        SignalQuality.EXCELLENT: 0.05
    }[self.signal_quality]
    
    amplitude += np.random.normal(0, noise_level, amplitude.shape)
    phase += np.random.normal(0, noise_level * np.pi, phase.shape)
    
    # 3. 数据裁剪和相位包裹
    amplitude = np.clip(amplitude, 0, 1)
    phase = np.mod(phase + np.pi, 2 * np.pi) - np.pi
    
    # 4. 模拟数据包错误 (根据error_rate)
    if random.random() < self.error_rate:
        corruption_mask = np.random.random(amplitude.shape) < 0.1
        amplitude[corruption_mask] = 0
        phase[corruption_mask] = 0
```

#### 3.2.2 CSI流式传输循环

```python
# v1/tests/mocks/hardware_mocks.py:145-169
async def _csi_streaming_loop(self, sample_rate: int):
    interval = 1.0 / sample_rate  # 采样间隔 (默认1ms @ 1000Hz)
    
    while self.is_streaming:
        # 生成CSI样本
        csi_data = self._generate_csi_sample()
        self.csi_data_buffer.append(csi_data)
        
        # 缓冲区管理 (限制1000条)
        if len(self.csi_data_buffer) > 1000:
            self.csi_data_buffer = self.csi_data_buffer[-1000:]
        
        # 通知回调
        await self._notify_csi_data(csi_data)
        
        # 模拟处理抖动 (±10%)
        actual_interval = interval * random.uniform(0.9, 1.1)
        await asyncio.sleep(actual_interval)
```

#### 3.2.3 心跳维护循环

```python
# v1/tests/mocks/hardware_mocks.py:171-190
async def _heartbeat_loop(self):
    while self.status == RouterStatus.ONLINE:
        self.last_heartbeat = datetime.utcnow()
        self.uptime_seconds += 1
        
        # 模拟温度变化 (-1°C to +1°C)
        self.temperature_celsius += random.uniform(-1, 1)
        self.temperature_celsius = max(30, min(80, self.temperature_celsius))
        
        # 过热检测 (>75°C)
        if self.temperature_celsius > 75:
            self.signal_quality = SignalQuality.POOR
            await self._notify_error("High temperature warning")
        
        await asyncio.sleep(1.0)
```

### 3.3 事件回调机制

```python
# v1/tests/mocks/hardware_mocks.py:64-68, 238-279
self.callbacks = {
    "on_status_change": [],  # 状态变更回调
    "on_csi_data": [],       # CSI数据回调
    "on_error": []           # 错误回调
}

def register_callback(self, event: str, callback: Callable):
    if event in self.callbacks:
        self.callbacks[event].append(callback)

async def _notify_csi_data(self, data: Dict[str, Any]):
    for callback in self.callbacks["on_csi_data"]:
        try:
            if asyncio.iscoroutinefunction(callback):
                await callback(data)
            else:
                callback(data)
        except Exception:
            pass  # 忽略回调错误，防止级联故障
```

### 3.4 网络故障模拟

#### 3.4.1 网络分区模拟

```python
# v1/tests/mocks/hardware_mocks.py:454-472
def simulate_network_partition(self, router_ids: List[str], duration_seconds: float = 10.0):
    async def partition_task():
        # 断开指定路由器
        for router in affected_routers:
            if router.status == RouterStatus.ONLINE:
                router.status = RouterStatus.ERROR
                await router._notify_status_change()
        
        await asyncio.sleep(duration_seconds)
        
        # 恢复连接
        for router in affected_routers:
            if router.status == RouterStatus.ERROR:
                await router.connect()
    
    asyncio.create_task(partition_task())
```

#### 3.4.2 干扰源模拟

```python
# v1/tests/mocks/hardware_mocks.py:474-494
def add_interference_source(self, location: Dict[str, float], strength: float, frequency: float):
    # 计算距离影响 (50米内)
    for router in self.routers.values():
        distance = self._calculate_distance(router.config.location, location)
        if distance < 50:
            if strength > 0.5:
                router.set_signal_quality(SignalQuality.POOR)
            elif strength > 0.3:
                router.set_signal_quality(SignalQuality.FAIR)
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
v1/tests/mocks/
└── hardware_mocks.py          # 712行，唯一mock实现文件

v1/tests/
├── fixtures/
│   ├── api_client.py          # MockAPIClient, MockWebSocketClient
│   └── csi_data.py            # CSIDataGenerator (数据生成器)
├── integration/
│   ├── test_hardware_integration.py   # 使用内联MockRouterInterface
│   └── test_full_system_integration.py # 使用unittest.mock
├── unit/
│   └── test_router_interface.py       # 使用unittest.mock
└── mocks/
    └── hardware_mocks.py              # 本研究目标
```

### 4.2 被引用路径

```
引用方向分析:
┌─────────────────────────────────────────────────────────────────┐
│ hardware_mocks.py                                               │
│   ├── 被引用: 0 次 (当前未被发现被其他文件直接import)            │
│   └── 相关实现:                                                 │
│       ├── src/core/router_interface.py (使用MockCSIGenerator)   │
│       ├── src/testing/mock_csi_generator.py (独立实现)          │
│       └── tests/fixtures/csi_data.py (CSIDataGenerator)         │
└─────────────────────────────────────────────────────────────────┘
```

**重要发现**: `hardware_mocks.py` 当前处于**孤立状态**，没有被其他测试文件直接引用。项目实际使用的是：

1. `src/testing/mock_csi_generator.py` - 生产代码使用的Mock
2. `tests/fixtures/csi_data.py` - 测试数据生成
3. 内联Mock类（如 `test_hardware_integration.py` 中的 `MockRouterInterface`）

### 4.3 配置关联

```python
# v1/src/config/settings.py:146-148
mock_hardware: bool = Field(default=False, description="Use mock hardware for development")
mock_pose_data: bool = Field(default=False, description="Use mock pose data for development")

# v1/src/config/settings.py:391-402
def get_test_settings() -> Settings:
    return Settings(
        environment="testing",
        mock_hardware=True,      # 测试环境默认启用
        mock_pose_data=True,
        enable_test_endpoints=True,
    )
```

### 4.4 核心代码行号索引

| 功能 | 文件路径 | 行号范围 |
|------|----------|----------|
| RouterStatus枚举 | v1/tests/mocks/hardware_mocks.py | 18-25 |
| SignalQuality枚举 | v1/tests/mocks/hardware_mocks.py | 27-33 |
| RouterConfig数据类 | v1/tests/mocks/hardware_mocks.py | 35-46 |
| MockWiFiRouter类定义 | v1/tests/mocks/hardware_mocks.py | 48-324 |
| MockWiFiRouter.connect() | v1/tests/mocks/hardware_mocks.py | 72-96 |
| MockWiFiRouter.start_csi_streaming() | v1/tests/mocks/hardware_mocks.py | 118-129 |
| MockWiFiRouter._generate_csi_sample() | v1/tests/mocks/hardware_mocks.py | 192-236 |
| MockRouterNetwork类定义 | v1/tests/mocks/hardware_mocks.py | 326-516 |
| MockSensorArray类定义 | v1/tests/mocks/hardware_mocks.py | 518-646 |
| create_test_router_network() | v1/tests/mocks/hardware_mocks.py | 649-660 |
| setup_test_hardware_environment() | v1/tests/mocks/hardware_mocks.py | 677-702 |

---

## 5. 依赖与外部交互

### 5.1 依赖库

```python
# v1/tests/mocks/hardware_mocks.py:1-16
import asyncio           # 异步IO核心
import numpy as np       # CSI矩阵运算
from datetime import datetime, timedelta  # 时间戳
from typing import Dict, Any, List, Optional, Callable, AsyncGenerator  # 类型注解
from unittest.mock import AsyncMock, MagicMock  # 未实际使用
import json              # 未实际使用
import random            # 随机噪声生成
from dataclasses import dataclass, field  # 配置类
from enum import Enum    # 状态枚举
```

### 5.2 与生产代码的交互关系

```
┌──────────────────────────────────────────────────────────────────────┐
│                         生产代码层                                    │
├──────────────────────────────────────────────────────────────────────┤
│  src/core/router_interface.py                                        │
│    └── mock_mode=True 时:                                            │
│        └── src/testing/mock_csi_generator.py (MockCSIGenerator)     │
│                                                                      │
│  src/services/hardware_service.py                                    │
│    └── 读取 settings.mock_hardware                                   │
│    └── 调用 RouterInterface(mock_mode=...)                           │
└──────────────────────────────────────────────────────────────────────┘
                              │
                              ▼ (隔离层)
┌──────────────────────────────────────────────────────────────────────┐
│                         测试Mock层                                    │
├──────────────────────────────────────────────────────────────────────┤
│  tests/mocks/hardware_mocks.py (孤立，未使用)                        │
│  tests/fixtures/csi_data.py (CSIDataGenerator - 被测试使用)          │
└──────────────────────────────────────────────────────────────────────┘
```

### 5.3 与测试框架的集成

```python
# 典型的测试使用模式 (来自 test_hardware_integration.py)
class MockRouterInterface:
    """内联Mock实现，而非使用 hardware_mocks.py"""
    def __init__(self, router_id: str, ip_address: str = "192.168.1.1"):
        self.router_id = router_id
        self.is_connected = False
        # ...

# 使用 pytest-asyncio 进行异步测试
@pytest.mark.asyncio
async def test_router_connection(self, router_interface):
    result = await router_interface.connect()
    assert result is True
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 问题描述 | 影响 |
|----------|----------|------|
| **高** | `hardware_mocks.py` 完全孤立，712行代码零引用 | 维护负担、代码冗余 |
| **中** | 存在两套并行的Mock实现 (`hardware_mocks.py` vs `mock_csi_generator.py`) | 行为不一致风险 |
| **中** | CSI数据生成算法未与生产代码对齐 | 测试结果可能不反映真实情况 |
| **低** | 缺少CSI数据验证机制 | 可能生成无效测试数据 |

### 6.2 边界情况

#### 6.2.1 已知边界

```python
# 缓冲区上限 (hardware_mocks.py:158-159)
if len(self.csi_data_buffer) > 1000:
    self.csi_data_buffer = self.csi_data_buffer[-1000:]

# 温度范围限制 (hardware_mocks.py:180)
self.temperature_celsius = max(30, min(80, self.temperature_celsius))

# 错误率限制 (hardware_mocks.py:305)
self.error_rate = max(0, min(1, error_rate))

# 连接失败概率 (hardware_mocks.py:84)
if random.random() < 0.05:  # 固定5%失败率
```

#### 6.2.2 未处理边界

1. **内存泄漏**: 未限制 `reading_history` 和 `csi_data_buffer` 的总内存占用
2. **并发安全**: 回调列表修改非线程安全
3. **资源清理**: `asyncio.create_task()` 创建的干扰任务无取消机制

### 6.3 改进建议

#### 6.3.1 短期改进 (高优先级)

```python
# 建议1: 统一Mock实现
# 将 hardware_mocks.py 整合到 src/testing/ 或删除

# 建议2: 添加使用示例文档
"""
Usage Example:
    from v1.tests.mocks.hardware_mocks import create_test_router_network
    
    network = create_test_router_network(num_routers=3)
    await network.connect_all_routers()
    await network.start_all_streaming(sample_rate=1000)
"""

# 建议3: 添加数据验证
from pydantic import BaseModel, validator

class CSISample(BaseModel):
    amplitude: List[List[float]]
    phase: List[List[float]]
    
    @validator('amplitude')
    def validate_amplitude_range(cls, v):
        assert all(0 <= x <= 1 for row in v for x in row)
        return v
```

#### 6.3.2 中期改进

1. **与生产Mock统一**: 将 `MockWiFiRouter` 的功能合并到 `MockCSIGenerator`
2. **添加性能指标**: 模拟延迟、丢包率、抖动等真实网络特性
3. **场景库**: 预定义常见测试场景（空旷房间、多人走动、跌倒检测等）

#### 6.3.3 长期改进

```python
# 建议: 实现与 fixtures/csi_data.py 的互操作
class MockWiFiRouter:
    """改进版：支持场景注入"""
    
    def inject_scenario(self, scenario_name: str):
        """从CSIDataGenerator加载预定义场景"""
        from tests.fixtures.csi_data import CSIDataGenerator
        generator = CSIDataGenerator()
        self._scenario_generator = generator
        
    def _generate_csi_sample(self) -> Dict[str, Any]:
        """使用场景生成器替代随机生成"""
        if hasattr(self, '_scenario_generator'):
            return self._scenario_generator.generate_single_person_sample(
                activity=self.current_activity
            )
        # 回退到默认随机生成
        return self._generate_random_sample()
```

### 6.4 测试覆盖率建议

当前 `hardware_mocks.py` 缺少直接测试，建议添加：

```python
# tests/unit/test_hardware_mocks.py (建议新建)
class TestMockWiFiRouter:
    @pytest.mark.asyncio
    async def test_csi_streaming_generates_valid_samples(self):
        router = MockWiFiRouter(RouterConfig(router_id="test"))
        await router.connect()
        await router.start_csi_streaming(sample_rate=100)
        
        await asyncio.sleep(0.1)  # 收集10个样本
        await router.stop_csi_streaming()
        
        samples = router.get_csi_buffer()
        assert len(samples) >= 10
        assert all("amplitude" in s and "phase" in s for s in samples)
        
    @pytest.mark.asyncio
    async def test_temperature_affects_signal_quality(self):
        router = MockWiFiRouter(RouterConfig(router_id="test"))
        router.temperature_celsius = 80  # 超温
        await router.connect()
        
        # 等待心跳循环检测
        await asyncio.sleep(1.1)
        assert router.signal_quality == SignalQuality.POOR
```

---

## 附录：代码统计

| 指标 | 数值 |
|------|------|
| 文件总行数 | 712 |
| 类定义数量 | 5 (RouterStatus, SignalQuality, RouterConfig, MockWiFiRouter, MockRouterNetwork, MockSensorArray) |
| 函数/方法数量 | 47 |
| 外部依赖 | 8 (asyncio, numpy, datetime, typing, unittest.mock, json, random, dataclasses, enum) |
| 被引用次数 | 0 |
| 测试覆盖 | 无直接测试 |

---

*文档生成时间: 2026-04-05*
*研究范围: v1/tests/mocks/hardware_mocks.py 及其上下文依赖*
