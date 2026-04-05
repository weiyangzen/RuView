# hardware_mocks.py 深度研究文档

> **研究对象**: `/home/sansha/Github/RuView/v1/tests/mocks/hardware_mocks.py`  
> **研究范围**: 代码、测试、配置、依赖关系  
> **执行器**: kimi (k2p5)  
> **时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`hardware_mocks.py` 是 WiFi-DensePose 系统的**硬件模拟测试层**，位于 `v1/tests/mocks/` 目录下，为整个系统提供模拟硬件环境，用于：

- **单元测试**: 无需真实硬件即可测试 CSI 数据流、路由器接口、传感器阵列
- **集成测试**: 模拟多路由器网络拓扑，测试网络分区、干扰场景
- **开发环境**: 提供 mock 数据生成，支持无硬件开发
- **CI/CD**: 自动化测试流水线中的硬件替代

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 模拟 WiFi 路由器 | 生成 CSI (Channel State Information) 数据，模拟连接/断开、心跳、信号质量变化 |
| 模拟路由器网络 | 管理多路由器拓扑，支持网络分区、干扰源模拟 |
| 模拟环境传感器 | 生成温度、湿度、压力、光照、运动、声音等传感器数据 |
| 测试工具函数 | 提供便捷的测试环境搭建和拆卸函数 |

### 1.3 与真实硬件的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                     真实硬件层 (Production)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ ESP32 Node  │  │ WiFi Router │  │ Atheros CSI Tool        │  │
│  │ (CSI数据)    │  │ (SSH连接)   │  │ (Binary Frame)          │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
└─────────┼────────────────┼─────────────────────┼────────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                     硬件接口层 (Hardware Interface)                │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  src/hardware/router_interface.py  (SSH + asyncssh)     │    │
│  │  src/hardware/csi_extractor.py     (ESP32/路由器解析器)  │    │
│  │  src/core/router_interface.py      (核心路由器接口)      │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼ (mock_mode=True 或测试环境)
┌─────────────────────────────────────────────────────────────────┐
│                     模拟硬件层 (Test Mocks)                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  v1/tests/mocks/hardware_mocks.py  <-- 本研究对象        │    │
│  │  ├─ MockWiFiRouter      (单路由器模拟)                  │    │
│  │  ├─ MockRouterNetwork   (网络拓扑模拟)                  │    │
│  │  ├─ MockSensorArray     (环境传感器模拟)                │    │
│  │  └─ Utility Functions   (测试辅助函数)                  │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 枚举类型定义

#### `RouterStatus` - 路由器状态机
```python
class RouterStatus(Enum):
    OFFLINE = "offline"         # 离线状态
    CONNECTING = "connecting"   # 连接中
    ONLINE = "online"           # 在线运行
    ERROR = "error"             # 错误状态
    MAINTENANCE = "maintenance" # 维护模式
```

**目的**: 提供完整的路由器生命周期状态管理，支持测试各种状态转换场景。

#### `SignalQuality` - 信号质量等级
```python
class SignalQuality(Enum):
    POOR = "poor"         # 差 (< 50%)
    FAIR = "fair"         # 一般 (50-70%)
    GOOD = "good"         # 良好 (70-85%)
    EXCELLENT = "excellent" # 优秀 (> 85%)
```

**目的**: 模拟不同信号质量对 CSI 数据噪声水平的影响，测试算法在恶劣信号下的鲁棒性。

### 2.2 数据类定义

#### `RouterConfig` - 路由器配置
```python
@dataclass
class RouterConfig:
    router_id: str
    frequency: float = 5.8e9      # 5.8 GHz (WiFi 5/6)
    bandwidth: float = 80e6       # 80 MHz
    num_antennas: int = 4         # 4x4 MIMO
    num_subcarriers: int = 64     # OFDM 子载波数
    tx_power: float = 20.0        # dBm
    location: Dict[str, float]    # 3D 空间位置
    firmware_version: str = "1.2.3"
```

**目的**: 与真实配置 `src/config/domains.py::RouterConfig` 保持兼容，确保测试配置可无缝迁移到生产环境。

### 2.3 核心类功能

#### `MockWiFiRouter` - 单路由器模拟

| 功能模块 | 方法 | 目的 |
|----------|------|------|
| 连接管理 | `connect()` / `disconnect()` | 模拟 SSH/TCP 连接建立和断开 |
| CSI 流控制 | `start_csi_streaming()` / `stop_csi_streaming()` | 模拟 CSI 数据流启动/停止 |
| 数据生成 | `_generate_csi_sample()` | 生成逼真的 CSI 幅度/相位矩阵 |
| 心跳维护 | `_heartbeat_loop()` | 模拟设备保活机制 |
| 事件回调 | `register_callback()` | 支持异步事件通知 |
| 状态查询 | `get_status()` | 提供完整设备状态 |
| 干扰模拟 | `simulate_interference()` | 测试抗干扰能力 |

#### `MockRouterNetwork` - 网络拓扑模拟

| 功能模块 | 方法 | 目的 |
|----------|------|------|
| 设备管理 | `add_router()` / `remove_router()` | 动态增删路由器 |
| 批量操作 | `connect_all_routers()` | 并发连接测试 |
| 流控制 | `start_all_streaming()` | 批量 CSI 流启动 |
| 网络分区 | `simulate_network_partition()` | 测试网络故障恢复 |
| 干扰模拟 | `add_interference_source()` | 模拟电磁干扰场景 |
| 距离计算 | `_calculate_distance()` | 基于 3D 位置的信号衰减 |

#### `MockSensorArray` - 环境传感器模拟

| 传感器类型 | 单位 | 范围 | 用途 |
|------------|------|------|------|
| temperature | celsius | 15-35°C | 环境温度监测 |
| humidity | percent | 30-70% | 湿度监测 |
| pressure | hPa | 980-1050 | 气压监测 |
| light | lux | 0-1000 | 光照强度 |
| motion | boolean | True/False | 运动检测 |
| sound | dB | 20-80 | 噪音监测 |

**目的**: 模拟多模态传感器融合场景，测试环境感知与姿态估计的联合算法。

---

## 3. 具体技术实现

### 3.1 CSI 数据生成算法

#### 核心算法: `_generate_csi_sample()`

```python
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
    
    # 3. 数据裁剪和归一化
    amplitude = np.clip(amplitude, 0, 1)
    phase = np.mod(phase + np.pi, 2 * np.pi) - np.pi
    
    # 4. 模拟数据包错误
    if random.random() < self.error_rate:
        corruption_mask = np.random.random(amplitude.shape) < 0.1
        amplitude[corruption_mask] = 0
        phase[corruption_mask] = 0
```

**技术要点**:
- 使用 NumPy 进行矩阵运算，与真实 CSI 数据结构一致
- 噪声水平与信号质量等级关联，模拟真实信道特性
- 支持可配置的误码率 (`error_rate`)，测试数据完整性校验

### 3.2 异步流控制

#### CSI 流循环: `_csi_streaming_loop()`

```python
async def _csi_streaming_loop(self, sample_rate: int):
    interval = 1.0 / sample_rate  # 采样间隔
    
    while self.is_streaming:
        # 生成 CSI 数据
        csi_data = self._generate_csi_sample()
        self.csi_data_buffer.append(csi_data)
        
        # 缓冲区管理 (最大 1000 条)
        if len(self.csi_data_buffer) > 1000:
            self.csi_data_buffer = self.csi_data_buffer[-1000:]
        
        # 通知回调
        await self._notify_csi_data(csi_data)
        
        # 模拟处理抖动 (±10%)
        actual_interval = interval * random.uniform(0.9, 1.1)
        await asyncio.sleep(actual_interval)
```

**技术要点**:
- 使用 `asyncio` 实现异步数据流
- 环形缓冲区防止内存无限增长
- 引入随机抖动模拟真实网络延迟

### 3.3 心跳与状态维护

```python
async def _heartbeat_loop(self):
    while self.status == RouterStatus.ONLINE:
        self.last_heartbeat = datetime.utcnow()
        self.uptime_seconds += 1
        
        # 温度波动模拟 (-1°C ~ +1°C)
        self.temperature_celsius += random.uniform(-1, 1)
        self.temperature_celsius = max(30, min(80, self.temperature_celsius))
        
        # 过热检测
        if self.temperature_celsius > 75:
            self.signal_quality = SignalQuality.POOR
            await self._notify_error("High temperature warning")
        
        await asyncio.sleep(1.0)
```

### 3.4 网络分区模拟

```python
def simulate_network_partition(self, router_ids: List[str], duration_seconds: float = 10.0):
    async def partition_task():
        # 1. 将指定路由器置为 ERROR 状态
        for router in affected_routers:
            router.status = RouterStatus.ERROR
            await router._notify_status_change()
        
        await asyncio.sleep(duration_seconds)
        
        # 2. 自动恢复连接
        for router in affected_routers:
            if router.status == RouterStatus.ERROR:
                await router.connect()
```

**用途**: 测试系统在路由器离线/恢复时的容错能力。

### 3.5 干扰源模拟

```python
def add_interference_source(self, location: Dict[str, float], strength: float, frequency: float):
    interference = {
        "id": f"interference_{len(self.interference_sources)}",
        "location": location,
        "strength": strength,      # 0.0 - 1.0
        "frequency": frequency,    # Hz
        "active": True
    }
    
    # 基于距离的信号质量降级
    for router in self.routers.values():
        distance = self._calculate_distance(router.config.location, location)
        if distance < 50:  # 50米内受影响
            if strength > 0.5:
                router.set_signal_quality(SignalQuality.POOR)
            elif strength > 0.3:
                router.set_signal_quality(SignalQuality.FAIR)
```

### 3.6 传感器数据生成

```python
def _generate_sensor_reading(self) -> Dict[str, Any]:
    for sensor_name, config in self.sensors.items():
        if sensor_name == "motion":
            # 运动检测: 10% 概率触发
            reading["readings"][sensor_name] = random.random() < 0.1
        else:
            # 连续传感器: 随机漂移
            drift = random.uniform(-0.1, 0.1) * (max_val - min_val)
            new_value = current_value + drift
            new_value = max(min_val, min(max_val, new_value))
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系

```
hardware_mocks.py
├── 枚举定义
│   ├── RouterStatus (L18-25)
│   ├── SignalQuality (L27-33)
│   └── RouterConfig (L35-46)
│
├── MockWiFiRouter (L48-324)
│   ├── __init__ (L51-70)
│   ├── connect() (L72-96) → _notify_status_change()
│   ├── disconnect() (L98-116)
│   ├── start_csi_streaming() (L118-129) → _csi_streaming_loop()
│   ├── stop_csi_streaming() (L131-143)
│   ├── _csi_streaming_loop() (L145-169) → _generate_csi_sample() → _notify_csi_data()
│   ├── _heartbeat_loop() (L171-190)
│   ├── _generate_csi_sample() (L192-236)
│   ├── 回调管理 (L238-279)
│   └── 状态/控制方法 (L281-323)
│
├── MockRouterNetwork (L326-516)
│   ├── 路由器管理 (L339-383)
│   ├── 批量操作 (L384-437)
│   ├── 网络模拟 (L454-500)
│   └── 回调系统 (L502-516)
│
├── MockSensorArray (L518-646)
│   ├── 传感器定义 (L525-532)
│   ├── _monitoring_loop() (L549-573)
│   ├── _generate_sensor_reading() (L575-606)
│   └── 事件模拟 (L625-645)
│
└── 工具函数 (L648-712)
    ├── create_test_router_network() (L649-660)
    ├── create_test_sensor_array() (L663-674)
    ├── setup_test_hardware_environment() (L677-702)
    └── teardown_test_hardware_environment() (L705-712)
```

### 4.2 外部依赖文件

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `v1/src/hardware/router_interface.py` | 被模拟 | 真实路由器 SSH 接口 |
| `v1/src/core/router_interface.py` | 被模拟 | 核心路由器接口 (mock_mode 支持) |
| `v1/src/hardware/csi_extractor.py` | 数据格式参考 | CSI 数据结构定义 |
| `v1/src/testing/mock_csi_generator.py` | 协同工作 | 更复杂的 CSI 数据生成 |
| `v1/tests/fixtures/csi_data.py` | 功能相似 | CSI 测试数据生成器 |
| `v1/src/services/hardware_service.py` | 调用方 | 使用 mock 进行服务测试 |
| `v1/tests/integration/test_hardware_integration.py` | 调用方 | 硬件集成测试 |
| `v1/src/config/domains.py` | 配置参考 | RouterConfig 定义 |
| `v1/src/config/settings.py` | 配置参考 | mock_hardware 设置 |

### 4.3 关键数据结构

#### CSI 样本格式 (与生产环境兼容)
```python
{
    "timestamp": "2026-04-05T08:30:00.000000",  # ISO 8601
    "router_id": "router_001",
    "amplitude": [[0.5, 0.6, ...], ...],       # (num_antennas, num_subcarriers)
    "phase": [[0.1, -0.5, ...], ...],          # (num_antennas, num_subcarriers)
    "frequency": 5800000000.0,                  # Hz
    "bandwidth": 80000000.0,                    # Hz
    "num_antennas": 4,
    "num_subcarriers": 64,
    "signal_quality": "good",
    "temperature": 45.0,                        # °C
    "tx_power": 20.0,                           # dBm
    "sequence_number": 123
}
```

#### 传感器读数格式
```python
{
    "sensor_id": "sensor_001",
    "timestamp": "2026-04-05T08:30:00.000000",
    "location": {"x": 0.0, "y": 5.0, "z": 1.0},
    "readings": {
        "temperature": {"value": 22.5, "unit": "celsius"},
        "humidity": {"value": 45.0, "unit": "percent"},
        "motion": True
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖

```python
import asyncio        # 异步流控制
import json           # 数据序列化
import random         # 随机数据生成
from datetime import datetime, timedelta  # 时间戳管理
from dataclasses import dataclass, field  # 配置数据结构
from enum import Enum # 状态枚举
from typing import ... # 类型提示
from unittest.mock import AsyncMock, MagicMock  # 测试工具
```

### 5.2 第三方库依赖

```python
import numpy as np    # 矩阵运算 (CSI 数据生成)
```

**注意**: NumPy 是唯一外部依赖，确保轻量级和可移植性。

### 5.3 与系统其他部分的交互

```
┌─────────────────────────────────────────────────────────────┐
│                     测试场景                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 单元测试 (tests/unit/)                                   │
│     ├─ test_router_interface.py                             │
│     ├─ test_router_interface_tdd.py                         │
│     └─ test_csi_extractor*.py                               │
│        ↑ 使用 MockWiFiRouter 模拟路由器响应                  │
│                                                             │
│  2. 集成测试 (tests/integration/)                            │
│     ├─ test_hardware_integration.py                         │
│     └─ test_csi_pipeline.py                                 │
│        ↑ 使用 MockRouterNetwork 模拟多路由器场景             │
│                                                             │
│  3. 硬件服务 (src/services/hardware_service.py)              │
│     ↑ 通过 settings.mock_hardware 控制是否使用模拟           │
│                                                             │
│  4. 核心接口 (src/core/router_interface.py)                  │
│     ↑ mock_mode=True 时委托给 MockCSIGenerator              │
│                                                             │
│  5. 测试固件 (tests/fixtures/csi_data.py)                    │
│     ↑ 功能相似但独立，提供更复杂的场景数据生成               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 配置集成

在 `src/config/settings.py` 中：

```python
class Settings(BaseSettings):
    mock_hardware: bool = Field(default=False, description="Use mock hardware for development")
    mock_pose_data: bool = Field(default=False, description="Use mock pose data for development")
```

在 `src/services/hardware_service.py` 中：

```python
if not self.settings.mock_hardware:
    self.collection_task = asyncio.create_task(self._data_collection_loop())
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 问题 | 影响 | 缓解措施 |
|----------|------|------|----------|
| 🔴 高 | `simulate_interference()` 和 `simulate_network_partition()` 使用 `asyncio.create_task()` 但没有保存任务引用 | 可能导致未捕获的异常和内存泄漏 | 保存任务引用并添加错误处理 |
| 🔴 高 | `_notify_*` 方法捕获所有异常并静默忽略 | 回调错误难以调试 | 添加日志记录或错误统计 |
| 🟡 中 | CSI 数据生成使用全局随机状态 | 测试结果不可复现 | 支持设置随机种子 |
| 🟡 中 | 缓冲区大小硬编码为 1000 | 长时间运行测试可能内存不足 | 可配置缓冲区大小 |
| 🟢 低 | `RouterConfig` 与 `src/config/domains.py::RouterConfig` 字段不完全一致 | 配置迁移时可能出错 | 统一配置类或使用转换器 |

### 6.2 边界情况

#### 6.2.1 并发边界

```python
# 当前实现: 非线程安全
async def connect(self) -> bool:
    if self.status != RouterStatus.OFFLINE:  # 竞态条件
        return False
    self.status = RouterStatus.CONNECTING
    # ... 如果此时另一个协程调用 connect()?
```

**建议**: 添加锁保护状态转换

```python
async def connect(self) -> bool:
    async with self._state_lock:
        if self.status != RouterStatus.OFFLINE:
            return False
        self.status = RouterStatus.CONNECTING
    # ...
```

#### 6.2.2 资源边界

- **内存**: CSI 缓冲区最大 1000 条，每条包含 (4, 64) 的 float64 矩阵 ≈ 2KB，总内存约 2MB/路由器
- **协程**: 每个路由器创建 2 个长期运行任务 (heartbeat + streaming)
- **并发**: `connect_all_routers()` 使用 `asyncio.create_task()` 并发连接，可能产生大量并发

### 6.3 改进建议

#### 6.3.1 功能增强

1. **CSI 数据真实性提升**
   ```python
   # 当前: 纯随机数据
   # 建议: 基于物理模型的信道模拟
   def _generate_csi_with_physics(self, person_positions: List[Dict]):
       # 实现多径传播模型
       # 考虑人体反射/吸收
       # 参考: tests/fixtures/csi_data.py 中的活动模式
   ```

2. **网络拓扑可视化支持**
   ```python
   def export_network_topology(self) -> Dict:
       """导出为可视化格式 (如 Cytoscape.js)"""
       return {
           "nodes": [...],
           "edges": [...]
       }
   ```

3. **性能指标收集**
   ```python
   @dataclass
   class MockPerformanceMetrics:
       latency_ms: List[float]  # 记录每次回调延迟
       dropped_samples: int     # 缓冲区溢出计数
       callback_errors: int     # 回调错误统计
   ```

#### 6.3.2 代码质量改进

1. **类型注解完善**
   ```python
   # 当前
   callbacks: Dict[str, List[Callable]]
   
   # 改进
   from typing import Protocol
   
   class StatusCallback(Protocol):
       async def __call__(self, status: RouterStatus) -> None: ...
   
   callbacks: Dict[str, List[StatusCallback]]
   ```

2. **文档字符串补充**
   - 为所有公共方法添加 Args/Returns/Raises 文档
   - 添加使用示例

3. **测试覆盖率**
   - 当前无直接单元测试覆盖 `hardware_mocks.py` 本身
   - 建议添加: `tests/unit/test_hardware_mocks.py`

#### 6.3.3 架构改进

1. **与 fixtures/csi_data.py 合并**
   ```
   当前问题:
   - tests/fixtures/csi_data.py 和 tests/mocks/hardware_mocks.py 功能重叠
   - CSIDataGenerator 和 MockWiFiRouter 都生成 CSI 数据
   
   建议:
   - 将 CSIDataGenerator 作为 MockWiFiRouter 的数据源
   - 统一 CSI 生成逻辑
   ```

2. **与 src/testing/mock_csi_generator.py 协同**
   ```
   当前问题:
   - src/testing/mock_csi_generator.py 生成复杂 CSI 数据
   - hardware_mocks.py 生成简单随机数据
   
   建议:
   - MockWiFiRouter 可配置使用 MockCSIGenerator
   - 支持更真实的测试场景
   ```

### 6.4 兼容性注意事项

| 方面 | 当前状态 | 注意事项 |
|------|----------|----------|
| Python 版本 | 3.8+ | 使用 `datetime.utcnow()` 在 Python 3.12 中已弃用，建议改用 `datetime.now(timezone.utc)` |
| NumPy | 任意 | CSI 数据使用 `tolist()` 转换，确保 JSON 序列化 |
| asyncio | 3.8+ | 使用 `asyncio.create_task()`，需要 Python 3.7+ |

---

## 7. 总结

`hardware_mocks.py` 是 WiFi-DensePose 系统的关键测试基础设施，提供了：

1. **完整的路由器模拟**: 支持连接管理、CSI 流、心跳、状态监控
2. **网络拓扑模拟**: 支持多路由器、网络分区、干扰模拟
3. **环境传感器模拟**: 支持 6 类传感器数据生成
4. **便捷的测试工具**: 一键搭建/拆卸测试环境

该文件与系统的硬件接口层 (`src/hardware/`, `src/core/`) 和配置层 (`src/config/`) 紧密协作，为单元测试、集成测试和开发环境提供了可靠的硬件替代方案。

**关键改进方向**:
- 修复异步任务引用和异常处理问题
- 统一 CSI 数据生成逻辑，提升真实性
- 添加性能指标收集，支持压力测试
- 完善类型注解和文档
