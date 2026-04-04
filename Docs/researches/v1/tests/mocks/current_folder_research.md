# v1/tests/mocks 目录深度研究报告

## 执行摘要

本文档是对 `v1/tests/mocks` 目录及其相关依赖的深度技术研究报告。该目录包含项目的硬件模拟测试框架，是 WiFi-DensePose 系统测试基础设施的核心组成部分。

**研究范围**: 代码、脚本、配置、测试及必要实现上下文  
**研究对象**: `v1/tests/mocks/hardware_mocks.py` (712行，唯一mock文件)  
**执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`v1/tests/mocks` 目录是 WiFi-DensePose 项目的**硬件模拟测试框架**，其核心职责是：

1. **硬件行为模拟**: 在没有真实硬件(路由器/传感器)的情况下，提供逼真的硬件行为模拟
2. **测试场景支持**: 支持单元测试、集成测试、性能测试和端到端测试
3. **故障注入**: 模拟网络分区、连接失败、信号干扰等异常场景
4. **数据生成**: 生成符合物理特性的 CSI (Channel State Information) 数据

### 1.2 使用场景

| 场景类型 | 使用方式 | 目的 |
|---------|---------|------|
| 单元测试 | 直接实例化 Mock 类 | 隔离测试单个组件，无需真实硬件 |
| 集成测试 | 组合多个 Mock 对象 | 测试组件间交互和数据流 |
| 性能测试 | 模拟高并发场景 | 评估系统吞吐量和响应时间 |
| 故障测试 | 注入网络/硬件故障 | 验证错误处理和恢复机制 |
| 开发调试 | 提供可预测的数据 | 加速开发和调试周期 |

### 1.3 架构位置

```
v1/tests/
├── mocks/                    # 本目录 - 硬件模拟
│   └── hardware_mocks.py     # 核心模拟实现
├── fixtures/                 # 测试夹具
│   ├── api_client.py         # API测试客户端 (MockAPIClient, MockWebSocketClient)
│   └── csi_data.py           # CSI数据生成器 (CSIDataGenerator)
├── unit/                     # 单元测试
├── integration/              # 集成测试
└── performance/              # 性能测试
```

**依赖关系**:
- `mocks/hardware_mocks.py` 被 `integration/test_hardware_integration.py` 等测试文件使用
- `fixtures/api_client.py` 和 `fixtures/csi_data.py` 提供配套的测试工具
- 与 `src/testing/mock_csi_generator.py` 形成互补关系

---

## 2. 功能点目的

### 2.1 核心功能模块

`hardware_mocks.py` 包含以下核心功能模块：

#### 2.1.1 枚举类型定义

| 枚举 | 用途 | 状态值 |
|-----|------|--------|
| `RouterStatus` | 路由器连接状态 | OFFLINE, CONNECTING, ONLINE, ERROR, MAINTENANCE |
| `SignalQuality` | 信号质量等级 | POOR, FAIR, GOOD, EXCELLENT |

#### 2.1.2 数据类

**`RouterConfig`** - 路由器配置数据类
```python
@dataclass
class RouterConfig:
    router_id: str
    frequency: float = 5.8e9      # 5.8 GHz 默认
    bandwidth: float = 80e6       # 80 MHz 默认
    num_antennas: int = 4
    num_subcarriers: int = 64
    tx_power: float = 20.0        # dBm
    location: Dict[str, float]    # 3D坐标
    firmware_version: str = "1.2.3"
```

#### 2.1.3 模拟类

| 类名 | 职责 | 关键特性 |
|-----|------|---------|
| `MockWiFiRouter` | 模拟单个 WiFi 路由器 | CSI数据流、心跳机制、温度模拟 |
| `MockRouterNetwork` | 模拟路由器网络 | 多路由器管理、网络分区、干扰源 |
| `MockSensorArray` | 模拟环境传感器阵列 | 多传感器类型、事件模拟 |

### 2.2 功能详细说明

#### 2.2.1 MockWiFiRouter 功能

**连接管理**:
- `connect()`: 异步连接，模拟 100ms 延迟，5% 失败率
- `disconnect()`: 清理资源，停止流和心跳
- 状态转换: OFFLINE → CONNECTING → ONLINE/ERROR

**CSI 数据流**:
- `start_csi_streaming(sample_rate)`: 启动 CSI 数据流
- `stop_csi_streaming()`: 停止数据流
- `_csi_streaming_loop()`: 后台数据生成循环
- 支持 1000Hz 采样率，带 10% 抖动模拟

**数据生成** (`_generate_csi_sample`):
- 生成 4×64 的幅值和相位矩阵 (天线×子载波)
- 根据信号质量添加不同级别噪声
- 模拟 1% 错误率的包损坏
- 包含时间戳、序列号、温度等元数据

**心跳机制** (`_heartbeat_loop`):
- 每秒心跳，更新运行时间
- 模拟温度变化 (30-80°C 范围)
- 高温警告 (>75°C) 触发信号质量降级

**回调系统**:
- `on_status_change`: 状态变更通知
- `on_csi_data`: CSI 数据到达通知
- `on_error`: 错误事件通知

**测试辅助方法**:
- `set_signal_quality()`: 设置信号质量
- `set_error_rate()`: 设置错误率
- `simulate_interference()`: 模拟干扰
- `get_csi_buffer()`: 获取 CSI 缓冲区

#### 2.2.2 MockRouterNetwork 功能

**网络管理**:
- `add_router()`: 添加路由器到网络
- `remove_router()`: 移除路由器
- `get_router()`: 获取指定路由器
- `get_all_routers()`: 获取所有路由器

**批量操作**:
- `connect_all_routers()`: 并发连接所有路由器
- `disconnect_all_routers()`: 断开所有连接
- `start_all_streaming()`: 启动所有路由器流
- `stop_all_streaming()`: 停止所有流

**网络级模拟**:
- `simulate_network_partition()`: 模拟网络分区 (指定路由器断开一段时间后重连)
- `add_interference_source()`: 添加干扰源 (影响 50 米内的路由器信号质量)
- `get_network_status()`: 获取整体网络健康状态

#### 2.2.3 MockSensorArray 功能

**传感器类型**:
- temperature: 温度 (15-35°C)
- humidity: 湿度 (30-70%)
- pressure: 气压 (980-1050 hPa)
- light: 光照 (0-1000 lux)
- motion: 运动检测 (布尔值)
- sound: 声音 (20-80 dB)

**事件模拟**:
- `simulate_event("motion_detected")`: 运动检测事件
- `simulate_event("temperature_spike")`: 温度飙升
- `simulate_event("loud_noise")`: 噪音事件

### 2.3 辅助函数

| 函数 | 用途 |
|-----|------|
| `create_test_router_network(num_routers)` | 创建测试路由器网络 |
| `create_test_sensor_array(num_sensors)` | 创建测试传感器阵列 |
| `setup_test_hardware_environment()` | 设置完整测试环境 |
| `teardown_test_hardware_environment()` | 清理测试环境 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据生成流程

```
_generate_csi_sample()
├── 生成基础幅值矩阵 (num_antennas × num_subcarriers)
│   └── np.random.uniform(0.2, 0.8, shape)
├── 生成基础相位矩阵
│   └── np.random.uniform(-π, π, shape)
├── 根据信号质量添加噪声
│   ├── POOR: noise_level=0.3
│   ├── FAIR: noise_level=0.2
│   ├── GOOD: noise_level=0.1
│   └── EXCELLENT: noise_level=0.05
├── 模拟包错误 (1% 概率)
│   └── 随机将部分数据置零
└── 返回结构化数据字典
    ├── timestamp (ISO格式)
    ├── router_id
    ├── amplitude (列表格式)
    ├── phase (列表格式)
    ├── frequency, bandwidth
    ├── num_antennas, num_subcarriers
    ├── signal_quality
    ├── temperature
    ├── tx_power
    └── sequence_number
```

#### 3.1.2 CSI 流循环流程

```python
async def _csi_streaming_loop(self, sample_rate: int):
    interval = 1.0 / sample_rate  # 1ms @ 1000Hz
    
    while self.is_streaming:
        # 1. 生成 CSI 样本
        csi_data = self._generate_csi_sample()
        
        # 2. 添加到缓冲区 (限制 1000 条)
        self.csi_data_buffer.append(csi_data)
        if len(self.csi_data_buffer) > 1000:
            self.csi_data_buffer = self.csi_data_buffer[-1000:]
        
        # 3. 通知回调
        await self._notify_csi_data(csi_data)
        
        # 4. 模拟处理延迟 (带抖动)
        actual_interval = interval * random.uniform(0.9, 1.1)
        await asyncio.sleep(actual_interval)
```

#### 3.1.3 心跳循环流程

```python
async def _heartbeat_loop(self):
    while self.status == RouterStatus.ONLINE:
        self.last_heartbeat = datetime.utcnow()
        self.uptime_seconds += 1
        
        # 模拟温度变化
        self.temperature_celsius += random.uniform(-1, 1)
        self.temperature_celsius = max(30, min(80, self.temperature_celsius))
        
        # 高温检查
        if self.temperature_celsius > 75:
            self.signal_quality = SignalQuality.POOR
            await self._notify_error("High temperature warning")
        
        await asyncio.sleep(1.0)
```

### 3.2 数据结构

#### 3.2.1 CSI 样本数据结构

```python
{
    "timestamp": "2026-04-05T05:30:00.000000",  # ISO 8601 格式
    "router_id": "router_001",
    "amplitude": [[0.5, 0.6, ...], ...],  # 4×64 嵌套列表
    "phase": [[0.1, -0.5, ...], ...],     # 4×64 嵌套列表，范围 [-π, π]
    "frequency": 5800000000.0,             # 5.8 GHz (Hz)
    "bandwidth": 80000000.0,               # 80 MHz (Hz)
    "num_antennas": 4,
    "num_subcarriers": 64,
    "signal_quality": "good",              # 枚举值
    "temperature": 45.0,                   # 摄氏度
    "tx_power": 20.0,                      # dBm
    "sequence_number": 1234                # 序列号
}
```

#### 3.2.2 路由器状态结构

```python
{
    "router_id": "router_001",
    "status": "online",                    # RouterStatus 枚举值
    "signal_quality": "good",              # SignalQuality 枚举值
    "is_streaming": True,
    "connected_devices": 0,
    "temperature": 45.0,
    "uptime_seconds": 3600,
    "last_heartbeat": "2026-04-05T05:30:00",
    "error_rate": 0.01,
    "latency_ms": 5.0,
    "throughput_mbps": 100.0,
    "firmware_version": "1.2.3",
    "location": {"x": 0, "y": 0, "z": 2.5}
}
```

#### 3.2.3 网络状态结构

```python
{
    "total_routers": 3,
    "online_routers": 2,
    "streaming_routers": 1,
    "network_health": 0.67,                # 在线比例
    "interference_sources": 1,
    "timestamp": "2026-04-05T05:30:00"
}
```

### 3.3 协议与接口

#### 3.3.1 回调接口

```python
# 状态变更回调
Callable[[RouterStatus], None] 或 Callable[[RouterStatus], Awaitable[None]]

# CSI 数据回调
Callable[[Dict[str, Any]], None] 或 Callable[[Dict[str, Any]], Awaitable[None]]

# 错误回调
Callable[[str], None] 或 Callable[[str], Awaitable[None]]
```

#### 3.3.2 全局网络回调

```python
# 路由器添加/移除回调
Callable[[MockWiFiRouter], None]
Callable[[str], None]  # router_id

# 网络事件回调
Callable[[str, Dict[str, Any]], Awaitable[None]]  # event_type, data
```

### 3.4 关键算法

#### 3.4.1 噪声添加算法

```python
# 根据信号质量确定噪声级别
noise_levels = {
    SignalQuality.POOR: 0.3,
    SignalQuality.FAIR: 0.2,
    SignalQuality.GOOD: 0.1,
    SignalQuality.EXCELLENT: 0.05
}

# 添加高斯噪声
amplitude += np.random.normal(0, noise_level, amplitude.shape)
phase += np.random.normal(0, noise_level * np.pi, phase.shape)

# 裁剪到有效范围
amplitude = np.clip(amplitude, 0, 1)
phase = np.mod(phase + np.pi, 2 * np.pi) - np.pi  # 包装到 [-π, π]
```

#### 3.4.2 干扰影响算法

```python
def add_interference_source(self, location, strength, frequency):
    for router in self.routers.values():
        distance = self._calculate_distance(router.config.location, location)
        if distance < 50:  # 50米影响范围
            if strength > 0.5:
                router.set_signal_quality(SignalQuality.POOR)
            elif strength > 0.3:
                router.set_signal_quality(SignalQuality.FAIR)
```

#### 3.4.3 传感器漂移算法

```python
# 连续传感器添加随机漂移
drift = random.uniform(-0.1, 0.1) * (max_val - min_val)
new_value = current_value + drift
new_value = max(min_val, min(max_val, new_value))  # 保持在范围内
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 职责 |
|---------|------|------|
| `v1/tests/mocks/hardware_mocks.py` | 712 | 硬件模拟核心实现 |
| `v1/tests/fixtures/api_client.py` | 661 | API/WS 测试客户端 |
| `v1/tests/fixtures/csi_data.py` | 487 | CSI 数据生成器 |

### 4.2 使用 Mock 的测试文件

| 测试文件 | 使用的 Mock 类型 | 测试目的 |
|---------|-----------------|---------|
| `v1/tests/integration/test_hardware_integration.py` | MockRouterInterface (本地定义) | 硬件集成测试 |
| `v1/tests/integration/test_csi_pipeline.py` | patch 模拟 | CSI 管道集成测试 |
| `v1/tests/integration/test_pose_pipeline.py` | MockCSIProcessor, MockPoseEstimator | 姿态估计管道测试 |
| `v1/tests/unit/test_router_interface.py` | Mock, patch | 路由器接口单元测试 |

### 4.3 相关生产代码

| 生产文件 | 与 Mock 的关系 |
|---------|---------------|
| `v1/src/core/router_interface.py` | Mock 模拟的目标接口 |
| `v1/src/hardware/router_interface.py` | 实际路由器接口实现 |
| `v1/src/services/hardware_service.py` | 使用 RouterInterface，可被 Mock 替代 |
| `v1/src/testing/mock_csi_generator.py` | 与 Mock 互补的 CSI 生成器 |

### 4.4 关键代码片段

#### 4.4.1 MockWiFiRouter 初始化

```python
# v1/tests/mocks/hardware_mocks.py:48-69
class MockWiFiRouter:
    def __init__(self, config: RouterConfig):
        self.config = config
        self.status = RouterStatus.OFFLINE
        self.signal_quality = SignalQuality.GOOD
        self.is_streaming = False
        self.connected_devices = []
        self.csi_data_buffer = []
        self.error_rate = 0.01
        self.latency_ms = 5.0
        self.throughput_mbps = 100.0
        self.temperature_celsius = 45.0
        self.uptime_seconds = 0
        self.last_heartbeat = None
        self.callbacks = {
            "on_status_change": [],
            "on_csi_data": [],
            "on_error": []
        }
        self._streaming_task = None
        self._heartbeat_task = None
```

#### 4.4.2 CSI 样本生成

```python
# v1/tests/mocks/hardware_mocks.py:192-236
def _generate_csi_sample(self) -> Dict[str, Any]:
    amplitude = np.random.uniform(0.2, 0.8, (self.config.num_antennas, self.config.num_subcarriers))
    phase = np.random.uniform(-np.pi, np.pi, (self.config.num_antennas, self.config.num_subcarriers))
    
    # 根据信号质量添加噪声
    if self.signal_quality == SignalQuality.POOR:
        noise_level = 0.3
    elif self.signal_quality == SignalQuality.FAIR:
        noise_level = 0.2
    elif self.signal_quality == SignalQuality.GOOD:
        noise_level = 0.1
    else:
        noise_level = 0.05
    
    amplitude += np.random.normal(0, noise_level, amplitude.shape)
    phase += np.random.normal(0, noise_level * np.pi, phase.shape)
    
    # 模拟包错误
    if random.random() < self.error_rate:
        corruption_mask = np.random.random(amplitude.shape) < 0.1
        amplitude[corruption_mask] = 0
        phase[corruption_mask] = 0
    
    return {
        "timestamp": datetime.utcnow().isoformat(),
        "router_id": self.config.router_id,
        "amplitude": amplitude.tolist(),
        "phase": phase.tolist(),
        # ... 其他字段
    }
```

#### 4.4.3 测试环境设置

```python
# v1/tests/mocks/hardware_mocks.py:677-702
async def setup_test_hardware_environment() -> Dict[str, Any]:
    router_network = create_test_router_network(3)
    sensor_arrays = create_test_sensor_array(2)
    
    router_results = await router_network.connect_all_routers()
    
    sensor_tasks = []
    for sensor in sensor_arrays:
        task = asyncio.create_task(sensor.start_monitoring(1.0))
        sensor_tasks.append(task)
    
    sensor_results = await asyncio.gather(*sensor_tasks)
    
    return {
        "router_network": router_network,
        "sensor_arrays": sensor_arrays,
        "router_connection_results": router_results,
        "sensor_start_results": sensor_results,
        "setup_timestamp": datetime.utcnow().isoformat()
    }
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 用途 | 版本要求 |
|-----|------|---------|
| `asyncio` | 异步操作支持 | Python 标准库 |
| `numpy` | 数值计算、矩阵操作 | >=1.20 |
| `datetime` | 时间戳生成 | Python 标准库 |
| `typing` | 类型注解 | Python 标准库 |
| `unittest.mock` | 模拟基类 | Python 标准库 |
| `json` | 数据序列化 | Python 标准库 |
| `random` | 随机数生成 | Python 标准库 |
| `dataclasses` | 数据类定义 | Python 标准库 |
| `enum` | 枚举定义 | Python 标准库 |

### 5.2 与 Fixtures 的关系

#### 5.2.1 api_client.py 中的 Mock 类

`v1/tests/fixtures/api_client.py` 提供了与 `hardware_mocks.py` 互补的测试工具：

| 类 | 职责 | 与 hardware_mocks 的关系 |
|---|------|------------------------|
| `MockAPIClient` | 模拟 HTTP API 客户端 | 独立，用于 API 层测试 |
| `MockWebSocketClient` | 模拟 WebSocket 客户端 | 独立，用于流式数据测试 |
| `APITestClient` | 组合 HTTP + WebSocket | 高层封装，可配合使用 |

#### 5.2.2 csi_data.py 中的生成器

`v1/tests/fixtures/csi_data.py` 提供了更专业的 CSI 数据生成：

| 功能 | 说明 |
|-----|------|
| `CSIDataGenerator` | 基于场景生成 CSI 数据 (空房间、单人、多人) |
| `generate_fall_detection_sequence()` | 生成跌倒检测场景序列 |
| `generate_multi_person_scenario()` | 生成多人员场景序列 |
| `validate_csi_sample()` | 验证 CSI 样本结构 |
| `extract_features_from_csi()` | 提取 CSI 特征 |

**与 hardware_mocks.py 的区别**:
- `hardware_mocks.py`: 模拟硬件行为，包括状态管理、网络效应
- `csi_data.py`: 专注于生成符合物理特性的 CSI 数据

### 5.3 与生产代码的交互

#### 5.3.1 被生产代码使用的方式

```python
# 生产代码通过 mock_mode 标志启用模拟
# v1/src/core/router_interface.py:27
class RouterInterface:
    def __init__(self, ..., mock_mode: bool = False):
        if mock_mode:
            from src.testing.mock_csi_generator import MockCSIGenerator
            self._mock_csi_generator = MockCSIGenerator()
```

#### 5.3.2 测试中使用 Mock

```python
# 测试代码直接使用 Mock
# v1/tests/integration/test_hardware_integration.py:17
class MockRouterInterface:
    """Mock WiFi router interface for testing."""
    # 本地定义的简化版本
```

**注意**: 当前测试文件主要使用本地定义的 Mock 类，而非 `hardware_mocks.py` 中的实现。这可能是历史原因或设计选择。

### 5.4 依赖图

```
v1/tests/mocks/hardware_mocks.py
    ├── 被测试文件引用
    │   └── (当前未直接引用，使用本地 Mock)
    ├── 与 fixtures 互补
    │   ├── api_client.py (API 层 Mock)
    │   └── csi_data.py (CSI 数据生成)
    ├── 模拟生产代码
    │   ├── src/core/router_interface.py
    │   ├── src/hardware/router_interface.py
    │   └── src/services/hardware_service.py
    └── 依赖外部库
        ├── numpy (数值计算)
        └── asyncio (异步)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码层面风险

| 风险 | 严重程度 | 说明 |
|-----|---------|------|
| 未被使用 | 中 | `hardware_mocks.py` 实现完善但测试文件使用本地 Mock，可能导致代码冗余 |
| 回调异常静默 | 中 | 回调函数异常被捕获后静默处理 (`except Exception: pass`)，可能隐藏问题 |
| 资源泄漏风险 | 低 | 任务取消后未等待完成，可能产生警告 |
| 随机性不可控 | 低 | 使用全局 `random` 模块，未提供种子设置，测试可重复性受限 |
| numpy 依赖 | 低 | 测试依赖 numpy，增加环境复杂度 |

#### 6.1.2 架构层面风险

| 风险 | 严重程度 | 说明 |
|-----|---------|------|
| Mock 与生产代码脱节 | 中 | Mock 实现可能与实际硬件行为差异较大 |
| 缺乏真实硬件测试 | 高 | 所有测试基于 Mock，无法验证真实硬件集成 |
| CSI 数据物理准确性 | 中 | 生成的 CSI 数据可能不符合真实物理特性 |

### 6.2 边界情况

#### 6.2.1 已处理的边界

| 边界情况 | 处理方式 |
|---------|---------|
| 缓冲区溢出 | CSI 缓冲区限制 1000 条，超出时截断 |
| 温度范围 | 限制在 30-80°C |
| 信号质量 | 高温自动降级到 POOR |
| 任务取消 | 使用 try/except 捕获 CancelledError |
| 并发连接 | 使用 asyncio.gather 处理 |

#### 6.2.2 未处理的边界

| 边界情况 | 潜在问题 |
|---------|---------|
| 极端采样率 | 未验证 sample_rate 范围 (可传入负数或极大值) |
| 回调阻塞 | 同步回调可能阻塞事件循环 |
| 内存增长 | 传感器历史记录无上限 |
| 时间回退 | 未处理系统时间回退情况 |

### 6.3 改进建议

#### 6.3.1 短期改进 (高优先级)

1. **统一 Mock 使用**
   ```python
   # 建议：将测试文件中的本地 Mock 替换为 hardware_mocks.py 的实现
   # 或删除 hardware_mocks.py 避免混淆
   ```

2. **增强错误处理**
   ```python
   # 当前
   except Exception:
       pass
   
   # 建议
   except Exception as e:
       logger.warning(f"Callback error: {e}")
   ```

3. **添加随机种子支持**
   ```python
   def __init__(self, config: RouterConfig, random_seed: Optional[int] = None):
       if random_seed is not None:
           self._random = random.Random(random_seed)
       else:
           self._random = random
   ```

4. **参数验证**
   ```python
   async def start_csi_streaming(self, sample_rate: int = 1000) -> bool:
       if not (1 <= sample_rate <= 10000):
           raise ValueError("sample_rate must be between 1 and 10000")
   ```

#### 6.3.2 中期改进 (中优先级)

1. **与 fixtures 整合**
   - 将 `hardware_mocks.py` 与 `csi_data.py` 整合，统一 CSI 数据生成
   - 使用 `CSIDataGenerator` 替代简单的随机生成

2. **场景化测试支持**
   ```python
   class MockScenario:
       """预定义测试场景"""
       FALL_DETECTION = "fall_detection"
       MULTI_PERSON = "multi_person"
       INTERFERENCE = "interference"
   
   # 使用
   router.load_scenario(MockScenario.FALL_DETECTION)
   ```

3. **性能监控**
   ```python
   class MockPerformanceMonitor:
       """监控 Mock 性能指标"""
       def get_latency_stats(self) -> Dict[str, float]:
           return {"mean": ..., "p99": ..., "max": ...}
   ```

#### 6.3.3 长期改进 (低优先级)

1. **录制/回放功能**
   ```python
   class MockRecorder:
       """录制真实硬件行为用于回放"""
       def record(self, duration: float) -> MockRecording
       def replay(self, recording: MockRecording)
   ```

2. **物理仿真增强**
   - 集成更真实的无线信道模型
   - 支持多径效应、多普勒频移等

3. **硬件在环测试支持**
   ```python
   class HybridMock:
       """混合模式：部分真实硬件 + 部分模拟"""
       def __init__(self, real_routers: List[str], mock_routers: List[str])
   ```

### 6.4 测试覆盖率建议

| 测试类型 | 当前状态 | 建议 |
|---------|---------|------|
| 单元测试 | 部分 | 为 `hardware_mocks.py` 添加专门单元测试 |
| 集成测试 | 存在 | 使用 `hardware_mocks.py` 替代本地 Mock |
| 性能测试 | 存在 | 验证 Mock 本身性能不成为瓶颈 |
| 故障注入 | 部分 | 增加更多故障场景 (带宽限制、丢包) |

---

## 7. 总结

### 7.1 核心发现

1. **`hardware_mocks.py` 是一个设计完善的硬件模拟框架**，包含路由器、网络和传感器三个层次的模拟，支持丰富的测试场景。

2. **当前存在实现与使用脱节的问题**：`hardware_mocks.py` 实现完善 (712 行)，但测试文件使用本地定义的简化 Mock，造成代码冗余。

3. **与 fixtures 形成互补**：`api_client.py` 和 `csi_data.py` 提供 API 层和数据层的 Mock，与 `hardware_mocks.py` 的硬件层模拟形成完整测试栈。

4. **生产代码有独立的 Mock 机制**：`src/testing/mock_csi_generator.py` 为生产环境提供 mock 支持，与测试目录的 Mock 独立。

### 7.2 技术债务

| 债务项 | 优先级 | 建议行动 |
|-------|--------|---------|
| Mock 代码冗余 | 中 | 统一 Mock 实现或删除未使用的代码 |
| 回调异常静默 | 中 | 添加日志记录 |
| 缺乏真实硬件测试 | 高 | 规划硬件在环测试方案 |
| 随机性不可控 | 低 | 添加随机种子支持 |

### 7.3 维护建议

1. **定期审查 Mock 与生产代码的一致性**，确保模拟行为反映真实硬件
2. **建立 Mock 使用规范**，明确何时使用 `hardware_mocks.py` vs 本地 Mock
3. **考虑引入契约测试**，验证 Mock 与实际接口的兼容性
4. **监控 Mock 性能**，确保不会成为测试瓶颈

---

## 附录 A: 文件引用索引

### A.1 本目录文件

| 文件 | 大小 | 最后修改 |
|-----|------|---------|
| `v1/tests/mocks/hardware_mocks.py` | 25,748 bytes | 2026-04-04 |

### A.2 相关测试文件

| 文件 | 大小 | 说明 |
|-----|------|------|
| `v1/tests/fixtures/api_client.py` | 661 行 | API 测试客户端 |
| `v1/tests/fixtures/csi_data.py` | 487 行 | CSI 数据生成 |
| `v1/tests/integration/test_hardware_integration.py` | 663 行 | 硬件集成测试 |
| `v1/tests/integration/test_csi_pipeline.py` | 353 行 | CSI 管道测试 |
| `v1/tests/integration/test_pose_pipeline.py` | 577 行 | 姿态估计测试 |
| `v1/tests/unit/test_router_interface.py` | 244 行 | 路由器接口单元测试 |

### A.3 相关生产文件

| 文件 | 大小 | 说明 |
|-----|------|------|
| `v1/src/core/router_interface.py` | 294 行 | 核心路由器接口 |
| `v1/src/hardware/router_interface.py` | 241 行 | 硬件路由器接口 |
| `v1/src/services/hardware_service.py` | 482 行 | 硬件服务 |
| `v1/src/testing/mock_csi_generator.py` | 178 行 | CSI 生成器 |

---

*文档生成时间: 2026-04-05*  
*研究执行器: kimi (k2p5)*
