# hardware_mocks.py 深度研究文档

## 文件基本信息

- **文件路径**: `/home/sansha/Github/RuView/v1/tests/mocks/hardware_mocks.py`
- **文件行数**: 712 行
- **文件用途**: WiFi-DensePose 项目的硬件模拟 Mock 模块，用于测试环境中模拟路由器和传感器硬件行为

---

## 1. 场景与职责

### 1.1 核心定位

`hardware_mocks.py` 是 WiFi-DensePose 项目测试基础设施的核心组件，专门用于：

1. **硬件依赖隔离**: 在测试环境中模拟真实 WiFi 路由器和传感器硬件的行为，无需实际硬件即可运行测试
2. **CSI 数据模拟**: 生成逼真的 Channel State Information (CSI) 数据，用于测试姿态估计算法
3. **网络拓扑模拟**: 模拟多路由器网络环境，支持网络分区、干扰等复杂场景测试
4. **环境传感器模拟**: 模拟温度、湿度、运动等环境传感器数据

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 单元测试 | 为 `test_router_interface.py`, `test_csi_processor.py` 等提供 Mock 数据 |
| 集成测试 | 在 `test_hardware_integration.py`, `test_csi_pipeline.py` 中模拟硬件交互 |
| E2E 测试 | 在 `test_healthcare_scenario.py` 中模拟完整硬件环境 |
| 开发调试 | 开发者无需配置真实路由器即可进行功能开发 |
| CI/CD 流水线 | 自动化测试环境中提供一致的硬件模拟 |

### 1.3 架构位置

```
v1/tests/mocks/hardware_mocks.py
├── 被调用方: 测试文件 (test_*.py)
├── 调用方: 无 (作为被依赖模块)
├── 相关配置: v1/src/config/settings.py (mock_hardware 设置)
├── 相关实现: v1/src/hardware/router_interface.py
├── 相关实现: v1/src/hardware/csi_extractor.py
└── 替代实现: v1/src/testing/mock_csi_generator.py
```

---

## 2. 功能点目的

### 2.1 枚举类型定义

#### `RouterStatus` (行 18-25)
```python
class RouterStatus(Enum):
    OFFLINE = "offline"
    CONNECTING = "connecting"
    ONLINE = "online"
    ERROR = "error"
    MAINTENANCE = "maintenance"
```
**目的**: 定义路由器生命周期状态，支持状态机转换测试。

#### `SignalQuality` (行 27-33)
```python
class SignalQuality(Enum):
    POOR = "poor"
    FAIR = "fair"
    GOOD = "good"
    EXCELLENT = "excellent"
```
**目的**: 模拟不同信号质量对 CSI 数据的影响，测试算法在差信号下的鲁棒性。

### 2.2 数据类定义

#### `RouterConfig` (行 35-46)
```python
@dataclass
class RouterConfig:
    router_id: str
    frequency: float = 5.8e9      # 5.8 GHz 默认频率
    bandwidth: float = 80e6       # 80 MHz 默认带宽
    num_antennas: int = 4
    num_subcarriers: int = 64
    tx_power: float = 20.0        # dBm
    location: Dict[str, float] = field(default_factory=lambda: {"x": 0, "y": 0, "z": 0})
    firmware_version: str = "1.2.3"
```
**目的**: 提供路由器硬件配置的数据结构，与 `v1/src/config/domains.py` 中的 `RouterConfig` 形成互补（后者更侧重网络配置，前者更侧重 CSI 采集配置）。

### 2.3 核心 Mock 类

#### `MockWiFiRouter` (行 48-324)

**职责**: 模拟单个 WiFi 路由器的完整行为，包括连接管理、CSI 数据流、心跳维护。

**关键属性**:
| 属性 | 类型 | 说明 |
|------|------|------|
| `config` | RouterConfig | 路由器配置 |
| `status` | RouterStatus | 当前状态 |
| `signal_quality` | SignalQuality | 信号质量等级 |
| `is_streaming` | bool | CSI 流是否活跃 |
| `csi_data_buffer` | List | CSI 数据缓冲区（最大 1000 条）|
| `error_rate` | float | 模拟数据错误率 (默认 1%) |
| `temperature_celsius` | float | 模拟设备温度 |
| `callbacks` | Dict | 事件回调注册表 |

**核心方法**:

| 方法 | 行号 | 功能 |
|------|------|------|
| `connect()` | 72-96 | 模拟连接流程，5% 概率失败，带 0.1s 延迟 |
| `disconnect()` | 98-116 | 断开连接，清理任务 |
| `start_csi_streaming()` | 118-129 | 启动 CSI 数据流 |
| `stop_csi_streaming()` | 131-143 | 停止 CSI 数据流 |
| `_csi_streaming_loop()` | 145-169 | CSI 数据生成循环，带抖动延迟 |
| `_heartbeat_loop()` | 171-190 | 心跳维护循环，模拟温度变化 |
| `_generate_csi_sample()` | 192-236 | 生成 CSI 样本数据 |
| `get_status()` | 281-297 | 获取路由器状态 |

#### `MockRouterNetwork` (行 326-516)

**职责**: 管理多个路由器的网络拓扑，支持网络级模拟（分区、干扰）。

**关键属性**:
| 属性 | 说明 |
|------|------|
| `routers` | 路由器实例字典 |
| `network_topology` | 网络拓扑结构 |
| `interference_sources` | 干扰源列表 |
| `global_callbacks` | 全局事件回调 |

**核心方法**:

| 方法 | 行号 | 功能 |
|------|------|------|
| `add_router()` | 339-355 | 添加路由器到网络 |
| `remove_router()` | 357-374 | 从网络移除路由器 |
| `connect_all_routers()` | 384-400 | 并发连接所有路由器 |
| `start_all_streaming()` | 414-425 | 启动所有路由器的 CSI 流 |
| `simulate_network_partition()` | 454-472 | 模拟网络分区故障 |
| `add_interference_source()` | 474-493 | 添加干扰源影响附近路由器 |
| `get_network_status()` | 439-452 | 获取整体网络健康状态 |

#### `MockSensorArray` (行 518-646)

**职责**: 模拟环境传感器阵列，生成温度、湿度、压力、光照、运动、声音数据。

**传感器类型**:
```python
self.sensors = {
    "temperature": {"value": 22.0, "unit": "celsius", "range": (15, 35)},
    "humidity": {"value": 45.0, "unit": "percent", "range": (30, 70)},
    "pressure": {"value": 1013.25, "unit": "hPa", "range": (980, 1050)},
    "light": {"value": 300.0, "unit": "lux", "range": (0, 1000)},
    "motion": {"value": False, "unit": "boolean", "range": (False, True)},
    "sound": {"value": 35.0, "unit": "dB", "range": (20, 80)}
}
```

**事件模拟方法**:
- `simulate_event("motion_detected")`: 模拟运动检测
- `simulate_event("temperature_spike")`: 模拟温度飙升
- `simulate_event("loud_noise")`: 模拟噪音事件

### 2.4 工具函数

| 函数 | 行号 | 功能 |
|------|------|------|
| `create_test_router_network()` | 649-660 | 创建测试路由器网络（默认 3 个）|
| `create_test_sensor_array()` | 663-674 | 创建测试传感器阵列（默认 2 个）|
| `setup_test_hardware_environment()` | 677-702 | 设置完整测试硬件环境 |
| `teardown_test_hardware_environment()` | 705-712 | 清理测试硬件环境 |

---

## 3. 具体技术实现

### 3.1 CSI 数据生成算法

#### 核心算法 (行 192-236)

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
    
    # 4. 模拟数据错误（根据 error_rate）
    if random.random() < self.error_rate:
        corruption_mask = np.random.random(amplitude.shape) < 0.1
        amplitude[corruption_mask] = 0
        phase[corruption_mask] = 0
```

**技术要点**:
- 使用 NumPy 生成符合 WiFi CSI 特性的数据
- 信号质量直接影响噪声水平（POOR: 30% 噪声，EXCELLENT: 5% 噪声）
- 支持模拟数据损坏场景（1% 错误率，10% 数据点损坏）

### 3.2 异步任务管理

#### CSI 流循环 (行 145-169)

```python
async def _csi_streaming_loop(self, sample_rate: int):
    interval = 1.0 / sample_rate  # 计算采样间隔
    
    while self.is_streaming:
        # 生成 CSI 数据
        csi_data = self._generate_csi_sample()
        self.csi_data_buffer.append(csi_data)
        
        # 缓冲区管理（滑动窗口，最大 1000 条）
        if len(self.csi_data_buffer) > 1000:
            self.csi_data_buffer = self.csi_data_buffer[-1000:]
        
        # 通知回调
        await self._notify_csi_data(csi_data)
        
        # 模拟处理抖动（±10%）
        actual_interval = interval * random.uniform(0.9, 1.1)
        await asyncio.sleep(actual_interval)
```

**技术要点**:
- 使用 `asyncio` 实现异步数据流
- 缓冲区实现滑动窗口机制
- 引入随机抖动模拟真实网络延迟

#### 心跳循环 (行 171-190)

```python
async def _heartbeat_loop(self):
    while self.status == RouterStatus.ONLINE:
        self.last_heartbeat = datetime.utcnow()
        self.uptime_seconds += 1
        
        # 模拟温度变化（随机游走，边界限制）
        self.temperature_celsius += random.uniform(-1, 1)
        self.temperature_celsius = max(30, min(80, self.temperature_celsius))
        
        # 过热检测（>75°C）触发信号降级
        if self.temperature_celsius > 75:
            self.signal_quality = SignalQuality.POOR
            await self._notify_error("High temperature warning")
        
        await asyncio.sleep(1.0)
```

### 3.3 事件回调机制

```python
callbacks = {
    "on_status_change": [],
    "on_csi_data": [],
    "on_error": []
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

**技术要点**:
- 支持同步和异步回调函数
- 回调错误隔离，不影响主流程

### 3.4 网络干扰模拟

```python
def add_interference_source(self, location: Dict[str, float], strength: float, frequency: float):
    interference = {
        "id": f"interference_{len(self.interference_sources)}",
        "location": location,
        "strength": strength,
        "frequency": frequency,
        "active": True
    }
    self.interference_sources.append(interference)
    
    # 影响 50 米内的路由器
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

### 4.1 内部依赖关系

```
hardware_mocks.py
├── 使用: asyncio, numpy, datetime, typing, unittest.mock, json, random, dataclass, enum
├── 被引用: 
│   ├── v1/tests/integration/test_hardware_integration.py (间接使用)
│   ├── v1/tests/integration/test_csi_pipeline.py (通过 fixtures)
│   ├── v1/tests/e2e/test_healthcare_scenario.py (模拟硬件环境)
│   └── v1/tests/fixtures/csi_data.py (数据生成互补)
└── 配置关联:
    └── v1/src/config/settings.py (mock_hardware 标志)
```

### 4.2 与生产代码的对应关系

| Mock 组件 | 对应生产代码 | 对应关系 |
|-----------|-------------|---------|
| `MockWiFiRouter` | `v1/src/core/router_interface.py` | 模拟 `RouterInterface` 类 |
| `MockWiFiRouter` | `v1/src/hardware/router_interface.py` | 模拟 SSH 连接和 CSI 获取 |
| `MockRouterNetwork` | `v1/src/services/hardware_service.py` | 模拟多路由器管理 |
| `_generate_csi_sample()` | `v1/src/testing/mock_csi_generator.py` | 与 `MockCSIGenerator.generate()` 类似 |
| `MockSensorArray` | 无直接对应 | 用于环境感知测试 |

### 4.3 关键代码路径

#### 路径 1: CSI 数据流生成
```
MockWiFiRouter.start_csi_streaming()
  → _csi_streaming_loop() [异步任务]
    → _generate_csi_sample()
      → np.random.uniform() [幅度/相位生成]
      → 信号质量噪声注入
      → 错误模拟
    → csi_data_buffer.append()
    → _notify_csi_data() [回调通知]
```

#### 路径 2: 网络状态管理
```
MockRouterNetwork.connect_all_routers()
  → asyncio.gather() [并发连接]
    → MockWiFiRouter.connect()
      → 状态转换: OFFLINE → CONNECTING → ONLINE
      → _heartbeat_loop() [启动心跳]
      → _notify_status_change()
```

#### 路径 3: 干扰模拟
```
MockRouterNetwork.add_interference_source()
  → _calculate_distance() [距离计算]
  → 信号质量降级
    → router.set_signal_quality(POOR/FAIR)
  → 影响 CSI 数据生成噪声水平
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖包 | 用途 | 版本要求 |
|--------|------|---------|
| `asyncio` | 异步任务管理 | Python 标准库 |
| `numpy` | CSI 数据矩阵运算 | >=1.20.0 |
| `datetime` | 时间戳生成 | Python 标准库 |
| `typing` | 类型注解 | Python 3.8+ |
| `unittest.mock` | Mock 基础类 | Python 标准库 |
| `json` | 数据序列化 | Python 标准库 |
| `random` | 随机数生成 | Python 标准库 |
| `dataclasses` | 数据类定义 | Python 3.7+ |
| `enum` | 枚举类型 | Python 标准库 |

### 5.2 配置依赖

```python
# v1/src/config/settings.py 相关设置
mock_hardware: bool = Field(default=False, description="Use mock hardware for development")
mock_pose_data: bool = Field(default=False, description="Use mock pose data for development")
```

### 5.3 与测试框架集成

```python
# 典型使用模式 (基于 test_hardware_integration.py 分析)
@pytest.fixture
def router_interface():
    return MockRouterInterface("router_001", "192.168.1.100")

@pytest.mark.asyncio
async def test_router_connection(router_interface):
    result = await router_interface.connect()
    assert result is True
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: 命名冲突
**问题**: `RouterConfig` 类在 `hardware_mocks.py` 和 `v1/src/config/domains.py` 中同时存在，字段定义不同：
- `hardware_mocks.RouterConfig`: 侧重 CSI 采集参数（frequency, bandwidth, num_antennas）
- `domains.RouterConfig`: 侧重网络配置（ip_address, mac_address, hardware_type）

**影响**: 可能导致导入混淆，特别是在同时使用的场景中。

**建议**: 
- 重命名为 `MockRouterConfig` 或 `CSIRouterConfig`
- 或合并两个配置类，使用可选字段

#### 风险 2: 缓冲区内存泄漏
**问题**: CSI 数据缓冲区使用 Python List，在长时间运行测试中可能占用大量内存。

**代码位置**: 行 155-159
```python
if len(self.csi_data_buffer) > 1000:
    self.csi_data_buffer = self.csi_data_buffer[-1000:]
```

**影响**: 虽然限制了 1000 条，但每条 CSI 数据包含大型 NumPy 数组，内存占用仍可观。

**建议**: 
- 使用 `collections.deque` 替代 List，自动维护容量
- 或添加显式内存限制配置

#### 风险 3: 异步任务清理不彻底
**问题**: `disconnect()` 方法中取消任务后，未等待任务完全结束就继续执行。

**代码位置**: 行 108-113
```python
if self._heartbeat_task:
    self._heartbeat_task.cancel()
    try:
        await self._heartbeat_task
    except asyncio.CancelledError:
        pass
```

**影响**: 在快速创建/销毁路由器的测试中，可能产生孤儿任务。

**建议**: 添加超时机制，确保任务在指定时间内完成清理。

#### 风险 4: 回调异常静默处理
**问题**: 回调函数异常被完全忽略，不利于调试。

**代码位置**: 行 256-257
```python
except Exception:
    pass  # Ignore callback errors
```

**建议**: 至少记录警告日志，帮助排查回调问题。

### 6.2 边界情况

| 边界情况 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| sample_rate = 0 | 除零错误 | 未验证参数 |
| 并发修改 callbacks | 可能产生竞争条件 | 未加锁保护 |
| 极大量路由器 (>100) | `connect_all_routers()` 可能内存溢出 | 未限制并发数 |
| 温度持续升高 | 只会降级到 POOR，不会自动恢复 | 缺少恢复逻辑 |

### 6.3 改进建议

#### 建议 1: 添加类型注解完善
```python
# 当前
async def _notify_csi_data(self, data: Dict[str, Any]):

# 建议
from typing import TypedDict

class CSISample(TypedDict):
    timestamp: str
    router_id: str
    amplitude: List[List[float]]
    phase: List[List[float]]
    frequency: float
    bandwidth: float
    num_antennas: int
    num_subcarriers: int
    signal_quality: str
    temperature: float
    tx_power: float
    sequence_number: int

async def _notify_csi_data(self, data: CSISample) -> None:
```

#### 建议 2: 添加性能指标收集
```python
@dataclass
class MockRouterMetrics:
    samples_generated: int = 0
    samples_dropped: int = 0
    callback_errors: int = 0
    avg_generation_time_ms: float = 0.0
    
    def record_generation(self, duration_ms: float):
        self.samples_generated += 1
        # 移动平均
        self.avg_generation_time_ms = (
            0.9 * self.avg_generation_time_ms + 0.1 * duration_ms
        )
```

#### 建议 3: 支持更真实的信道模型
```python
# 当前使用简单随机噪声
# 建议添加多径衰落模型
def _apply_multipath_effect(self, amplitude: np.ndarray) -> np.ndarray:
    """应用多径衰落效果"""
    # 瑞利衰落或莱斯衰落模型
    k_factor = 6  # 莱斯因子
    los_component = np.sqrt(k_factor / (k_factor + 1))
    scatter_component = np.sqrt(1 / (k_factor + 1))
    
    rayleigh = np.random.rayleigh(scatter_component, amplitude.shape)
    amplitude = amplitude * (los_component + rayleigh)
    return np.clip(amplitude, 0, 1)
```

#### 建议 4: 与生产代码 Mock 生成器统一
```python
# 当前 hardware_mocks.py 和 mock_csi_generator.py 各自实现 CSI 生成
# 建议统一接口

class CSIGeneratorProtocol(Protocol):
    def generate(self) -> np.ndarray: ...
    def configure(self, config: Dict[str, Any]) -> None: ...

# MockWiFiRouter 使用统一的生成器
class MockWiFiRouter:
    def __init__(self, config: RouterConfig, generator: Optional[CSIGeneratorProtocol] = None):
        self._csi_generator = generator or MockCSIGenerator()
```

### 6.4 测试覆盖建议

当前测试文件 `test_hardware_integration.py` 使用的是内嵌的 `MockRouterInterface` 类，而非本文件的 `MockWiFiRouter`。建议：

1. 添加针对 `hardware_mocks.py` 的专门单元测试
2. 测试边界条件（0 采样率、极端温度等）
3. 测试并发场景下的稳定性
4. 测试内存使用是否稳定

---

## 7. 总结

`hardware_mocks.py` 是 WiFi-DensePose 项目测试基础设施的重要组成部分，提供了：

1. **完整的路由器模拟**: 支持连接管理、CSI 数据流、心跳维护
2. **网络级模拟**: 支持多路由器拓扑、网络分区、干扰模拟
3. **环境传感器模拟**: 支持多种传感器类型和事件模拟
4. **逼真的 CSI 数据**: 基于信号质量和噪声模型的数据生成

**主要优点**:
- 代码结构清晰，职责分离明确
- 异步设计符合生产代码模式
- 支持丰富的测试场景（故障注入、干扰模拟）

**主要改进空间**:
- 解决 `RouterConfig` 命名冲突
- 优化内存管理（使用 deque）
- 增强错误处理和日志记录
- 统一 CSI 生成逻辑

---

*文档生成时间: 2026-04-05*
*研究范围: v1/tests/mocks/hardware_mocks.py 及其直接依赖*
*executor: kimi | model: k2p5*
