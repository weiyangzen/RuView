# Research: hardware_mocks.py

## 文件信息
- **目标文件**: `/home/sansha/Github/RuView/v1/tests/mocks/hardware_mocks.py`
- **文件类型**: Python Mock/测试辅助模块
- **代码行数**: 712 行
- **研究日期**: 2026-04-05
- **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与目标

`hardware_mocks.py` 是 WiFi-DensePose 项目的硬件模拟层，专为测试环境设计。该模块提供了一套完整的硬件行为模拟系统，用于：

1. **替代真实硬件依赖**: 在无实际 WiFi 路由器/传感器硬件的环境下进行开发和测试
2. **可控测试环境**: 提供确定性的硬件行为模拟，支持错误注入、网络分区等边界场景
3. **并行测试执行**: 避免真实硬件的串行访问限制，支持大规模并发测试
4. **CI/CD 集成**: 在自动化测试流水线中无需配置物理硬件即可运行完整测试套件

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| 路由器模拟 | 模拟 WiFi 路由器的连接、CSI 数据流、状态管理 |
| 网络模拟 | 模拟多路由器网络拓扑、干扰源、网络分区 |
| 传感器模拟 | 模拟环境传感器阵列（温度、湿度、运动等） |
| 测试工具 | 提供便捷的测试环境搭建和拆卸工具函数 |

### 1.3 使用场景

```python
# 典型使用场景 1: 单元测试中的路由器模拟
from v1.tests.mocks.hardware_mocks import MockWiFiRouter, RouterConfig

config = RouterConfig(router_id="test_router_001")
router = MockWiFiRouter(config)
await router.connect()
await router.start_csi_streaming(sample_rate=1000)
```

```python
# 典型使用场景 2: 集成测试中的网络模拟
from v1.tests.mocks.hardware_mocks import create_test_router_network

network = create_test_router_network(num_routers=3)
await network.connect_all_routers()
status = network.get_network_status()
```

```python
# 典型使用场景 3: 完整测试环境搭建
from v1.tests.mocks.hardware_mocks import (
    setup_test_hardware_environment,
    teardown_test_hardware_environment
)

env = await setup_test_hardware_environment()
# ... 执行测试 ...
await teardown_test_hardware_environment(env)
```

---

## 2. 功能点目的

### 2.1 枚举定义

#### RouterStatus (L18-L25)
路由器状态枚举，模拟真实路由器的状态机：
- `OFFLINE`: 初始/断开状态
- `CONNECTING`: 连接中过渡状态
- `ONLINE`: 正常运行状态
- `ERROR`: 错误状态
- `MAINTENANCE`: 维护模式

#### SignalQuality (L27-L33)
信号质量等级，影响 CSI 数据生成时的噪声水平：
- `POOR`: 高噪声 (noise_level=0.3)
- `FAIR`: 中等噪声 (noise_level=0.2)
- `GOOD`: 低噪声 (noise_level=0.1)
- `EXCELLENT`: 极低噪声 (noise_level=0.05)

### 2.2 核心类功能

#### RouterConfig (L35-L46)
路由器配置数据类，定义模拟路由器的硬件参数：
- 射频参数: frequency (5.8GHz), bandwidth (80MHz)
- 天线配置: num_antennas (4), num_subcarriers (64)
- 发射功率: tx_power (20 dBm)
- 空间位置: location (x, y, z)

#### MockWiFiRouter (L48-L324)
核心路由器模拟类，功能包括：

| 功能类别 | 方法 | 说明 |
|----------|------|------|
| 连接管理 | `connect()` / `disconnect()` | 模拟 SSH/TCP 连接建立和断开 |
| CSI 流控制 | `start_csi_streaming()` / `stop_csi_streaming()` | 控制 CSI 数据生成任务 |
| 数据生成 | `_generate_csi_sample()` | 生成带噪声的振幅/相位矩阵 |
| 状态监控 | `_heartbeat_loop()` | 模拟心跳、温度变化、运行时间 |
| 事件回调 | `register_callback()` | 支持状态变更、CSI 数据、错误事件 |
| 测试辅助 | `simulate_interference()` | 模拟干扰场景 |

#### MockRouterNetwork (L326-L516)
多路由器网络管理类：
- 路由器生命周期管理 (add/remove)
- 批量操作 (connect_all, start_all_streaming)
- 网络级事件模拟 (network partition, interference)
- 网络健康度统计

#### MockSensorArray (L518-L646)
环境传感器阵列模拟：
- 6 类传感器: temperature, humidity, pressure, light, motion, sound
- 实时数据生成带随机漂移
- 事件模拟 (motion_detected, temperature_spike, loud_noise)

### 2.3 工具函数

| 函数 | 用途 |
|------|------|
| `create_test_router_network()` | 快速创建预设拓扑的测试网络 |
| `create_test_sensor_array()` | 快速创建传感器阵列 |
| `setup_test_hardware_environment()` | 一键搭建完整测试环境 |
| `teardown_test_hardware_environment()` | 清理测试环境资源 |

---

## 3. 具体技术实现

### 3.1 CSI 数据生成算法

```python
# _generate_csi_sample() 核心逻辑 (L192-L236)

# 1. 基础矩阵生成
amplitude = np.random.uniform(0.2, 0.8, (num_antennas, num_subcarriers))
phase = np.random.uniform(-np.pi, np.pi, (num_antennas, num_subcarriers))

# 2. 信号质量影响噪声水平
noise_level = {
    SignalQuality.POOR: 0.3,
    SignalQuality.FAIR: 0.2,
    SignalQuality.GOOD: 0.1,
    SignalQuality.EXCELLENT: 0.05
}[self.signal_quality]

# 3. 添加高斯噪声
amplitude += np.random.normal(0, noise_level, amplitude.shape)
phase += np.random.normal(0, noise_level * np.pi, phase.shape)

# 4. 包错误模拟 (error_rate 默认 1%)
if random.random() < self.error_rate:
    corruption_mask = np.random.random(amplitude.shape) < 0.1
    amplitude[corruption_mask] = 0
    phase[corruption_mask] = 0
```

### 3.2 异步流式架构

```
start_csi_streaming()
    └── 创建 _streaming_task (asyncio.Task)
        └── _csi_streaming_loop()
            ├── 生成 CSI 样本
            ├── 缓冲管理 (max 1000 samples)
            ├── 回调通知
            └── 抖动模拟 (interval ±10%)
```

### 3.3 心跳与状态维护

```python
# _heartbeat_loop() (L171-L190)
while status == ONLINE:
    - 更新 last_heartbeat
    - 递增 uptime_seconds
    - 模拟温度漂移 (±1°C, 范围 30-80°C)
    - 过热检测 (>75°C) -> 降低信号质量
    - 每秒执行一次
```

### 3.4 网络分区模拟

```python
# simulate_network_partition() (L454-L472)
async def partition_task():
    # 1. 将指定路由器置为 ERROR 状态
    for router in affected_routers:
        router.status = RouterStatus.ERROR
    
    # 2. 等待指定时长
    await asyncio.sleep(duration_seconds)
    
    # 3. 自动恢复连接
    for router in affected_routers:
        await router.connect()
```

### 3.5 传感器数据生成

```python
# _generate_sensor_reading() (L575-L606)
# 连续传感器: 添加随机漂移，保持在有效范围内
for sensor in continuous_sensors:
    drift = random.uniform(-0.1, 0.1) * (max_val - min_val)
    new_value = current_value + drift
    new_value = clamp(new_value, min_val, max_val)

# 运动传感器: 10% 概率触发
motion_detected = random.random() < 0.1
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
hardware_mocks.py
├── RouterConfig (dataclass)
├── RouterStatus (Enum)
├── SignalQuality (Enum)
├── MockWiFiRouter
│   ├── _generate_csi_sample()
│   ├── _csi_streaming_loop() [async]
│   └── _heartbeat_loop() [async]
├── MockRouterNetwork
│   ├── add_router() -> MockWiFiRouter
│   └── _calculate_distance()
└── MockSensorArray
    └── _generate_sensor_reading()
```

### 4.2 外部调用方

| 调用方文件 | 使用方式 | 说明 |
|------------|----------|------|
| `v1/tests/integration/test_hardware_integration.py` | 内联定义类似 MockRouterInterface | 实际未直接导入，但功能类似 |
| `v1/tests/fixtures/csi_data.py` | CSIDataGenerator 类 | 更专业的 CSI 数据生成，与 hardware_mocks 互补 |
| `v1/tests/integration/test_csi_pipeline.py` | 使用 unittest.mock | 使用标准 mock 而非本模块 |

### 4.3 被模拟的真实实现

| 真实模块 | 被模拟功能 | 位置 |
|----------|------------|------|
| `v1/src/hardware/router_interface.py` | RouterInterface 类 | SSH 连接、CSI 获取 |
| `v1/src/core/router_interface.py` | RouterInterface 类 | mock_mode 支持 |
| `v1/src/hardware/csi_extractor.py` | CSIExtractor 类 | CSI 数据提取 |
| `v1/src/services/hardware_service.py` | HardwareService 类 | 硬件服务层 |

### 4.4 配置关联

```
v1/src/config/settings.py
├── mock_hardware: bool (L146)  # 控制是否使用 mock
├── wifi_interface: str (L77)
├── csi_buffer_size: int (L78)
└── hardware_polling_interval: float (L79)

v1/src/config/domains.py
├── RouterConfig (L86-L149)  # 生产配置类
├── HardwareType (L39-L46)
└── ZoneConfig (L48-L83)
```

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖

| 模块 | 用途 |
|------|------|
| `asyncio` | 异步任务管理 (流式、心跳) |
| `datetime` | 时间戳生成 |
| `typing` | 类型注解 |
| `unittest.mock` | AsyncMock, MagicMock (未直接使用但导入) |
| `json` | 数据序列化支持 |
| `random` | 随机噪声生成 |
| `dataclasses` | RouterConfig 定义 |
| `enum` | 状态枚举定义 |

### 5.2 第三方依赖

| 包 | 用途 |
|----|------|
| `numpy` | 矩阵运算、CSI 数据生成 |

### 5.3 项目内部依赖

**无直接导入** - 本模块为纯 mock 实现，不依赖项目内部其他模块，确保：
1. 测试时无循环依赖风险
2. 可独立使用于任何测试场景
3. 真实实现变更不影响 mock

### 5.4 数据协议

#### CSI 样本数据结构 (L223-L236)
```python
{
    "timestamp": str,           # ISO 格式 UTC 时间
    "router_id": str,           # 路由器唯一标识
    "amplitude": List[List[float]],  # (num_antennas, num_subcarriers)
    "phase": List[List[float]],      # (num_antennas, num_subcarriers)
    "frequency": float,         # Hz (默认 5.8e9)
    "bandwidth": float,         # Hz (默认 80e6)
    "num_antennas": int,
    "num_subcarriers": int,
    "signal_quality": str,      # "poor"|"fair"|"good"|"excellent"
    "temperature": float,       # 摄氏度
    "tx_power": float,          # dBm
    "sequence_number": int      # 缓冲区索引
}
```

#### 传感器读数数据结构 (L577-L606)
```python
{
    "sensor_id": str,
    "timestamp": str,
    "location": {"x": float, "y": float, "z": float},
    "readings": {
        "temperature": {"value": float, "unit": "celsius"},
        "humidity": {"value": float, "unit": "percent"},
        "pressure": {"value": float, "unit": "hPa"},
        "light": {"value": float, "unit": "lux"},
        "motion": bool,
        "sound": {"value": float, "unit": "dB"}
    }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 回调异常吞没
```python
# L256-L257, L267-L268, L277-L279
async def _notify_status_change(self):
    for callback in self.callbacks["on_status_change"]:
        try:
            await callback(self.status)
        except Exception:
            pass  # 异常被静默吞没
```
**影响**: 测试中的回调异常难以定位  
**建议**: 添加日志记录或提供严格模式选项

#### 风险 2: 缓冲区无限增长 (已缓解)
```python
# L158-L159
if len(self.csi_data_buffer) > 1000:
    self.csi_data_buffer = self.csi_data_buffer[-1000:]
```
**现状**: 已设置 1000 样本上限  
**潜在问题**: 高频采样时内存仍可能累积

#### 风险 3: 异步任务泄漏
```python
# L315: simulate_interference()
asyncio.create_task(interference_task())  # 无引用保存
```
**影响**: 任务可能因异常而成为孤儿任务

#### 风险 4: 随机性导致测试不稳定
```python
# L84: 5% 连接失败率
if random.random() < 0.05:
    self.status = RouterStatus.ERROR
```
**影响**: 依赖连接成功的测试可能偶发失败  
**建议**: 提供种子设置或确定性模式

### 6.2 边界条件

| 边界场景 | 当前行为 | 评估 |
|----------|----------|------|
| 连接时调用 `start_csi_streaming()` | 返回 False | ✅ 正确 |
| 重复调用 `connect()` | 返回 False (非 OFFLINE 状态) | ✅ 正确 |
| 缓冲区满时新样本 | 滑动窗口丢弃旧数据 | ✅ 正确 |
| 温度超出范围 | 强制 clamp 到 30-80°C | ⚠️ 应触发过热错误 |
| 网络分区期间的状态查询 | 返回 ERROR | ✅ 正确 |
| 传感器历史超过 1000 | 滑动窗口丢弃 | ✅ 正确 |

### 6.3 改进建议

#### 建议 1: 添加确定性模式
```python
class MockWiFiRouter:
    def __init__(self, config: RouterConfig, deterministic: bool = False):
        self.deterministic = deterministic
        if deterministic:
            self._rng = random.Random(42)
            np.random.seed(42)
```

#### 建议 2: 增强错误模拟能力
```python
def simulate_packet_loss(self, loss_rate: float, duration: float):
    """模拟特定丢包率"""
    
def simulate_latency_spike(self, latency_ms: float, duration: float):
    """模拟延迟尖峰"""
```

#### 建议 3: 与真实配置对齐
当前 `RouterConfig` 与 `v1/src/config/domains.py` 中的 `RouterConfig` 不完全一致：
- mock: `frequency: float = 5.8e9` (Hz)
- real: `frequency: float = 2.4` (GHz)

建议统一单位或添加转换层。

#### 建议 4: 添加性能指标收集
```python
class MockWiFiRouter:
    def __init__(self, config):
        self.metrics = {
            "total_samples_generated": 0,
            "callback_invocations": 0,
            "callback_errors": 0,
            "avg_generation_time_ms": 0.0
        }
```

#### 建议 5: 支持更多 CSI 格式
当前仅生成振幅/相位格式，可考虑支持：
- I/Q 原始数据格式
- 复数矩阵格式 (与 `mock_csi_generator.py` 对齐)

### 6.4 与相关模块对比

| 特性 | hardware_mocks.py | mock_csi_generator.py | csi_data.py (fixtures) |
|------|-------------------|----------------------|------------------------|
| 定位 | 硬件行为模拟 | CSI 数据生成 | 测试数据构造 |
| 范围 | 路由器+网络+传感器 | 纯 CSI 矩阵 | 场景化 CSI 序列 |
| 异步支持 | ✅ 完整 | ❌ 无 | ❌ 无 |
| 网络模拟 | ✅ 支持 | ❌ 无 | ❌ 无 |
| 使用场景 | 集成测试 | 单元测试 | 场景测试 |

### 6.5 测试覆盖率建议

当前模块自身无单元测试，建议添加：
1. `test_mock_wifi_router.py`: 测试路由器状态机转换
2. `test_mock_router_network.py`: 测试网络级操作
3. `test_mock_sensor_array.py`: 测试传感器数据生成
4. `test_setup_teardown.py`: 测试环境生命周期

---

## 7. 附录

### 7.1 文件引用清单

- `/home/sansha/Github/RuView/v1/tests/mocks/hardware_mocks.py` (目标文件)
- `/home/sansha/Github/RuView/v1/src/hardware/router_interface.py`
- `/home/sansha/Github/RuView/v1/src/core/router_interface.py`
- `/home/sansha/Github/RuView/v1/src/hardware/csi_extractor.py`
- `/home/sansha/Github/RuView/v1/src/services/hardware_service.py`
- `/home/sansha/Github/RuView/v1/src/config/settings.py`
- `/home/sansha/Github/RuView/v1/src/config/domains.py`
- `/home/sansha/Github/RuView/v1/src/testing/mock_csi_generator.py`
- `/home/sansha/Github/RuView/v1/tests/fixtures/csi_data.py`
- `/home/sansha/Github/RuView/v1/tests/integration/test_hardware_integration.py`
- `/home/sansha/Github/RuView/v1/tests/integration/test_csi_pipeline.py`
- `/home/sansha/Github/RuView/v1/tests/unit/test_csi_extractor.py`
- `/home/sansha/Github/RuView/v1/tests/unit/test_router_interface.py`
- `/home/sansha/Github/RuView/v1/tests/unit/test_router_interface_tdd.py`

### 7.2 关键行号索引

| 组件 | 起始行 | 结束行 |
|------|--------|--------|
| RouterStatus Enum | 18 | 25 |
| SignalQuality Enum | 27 | 33 |
| RouterConfig dataclass | 35 | 46 |
| MockWiFiRouter class | 48 | 324 |
| MockRouterNetwork class | 326 | 516 |
| MockSensorArray class | 518 | 646 |
| 工具函数 | 649 | 712 |
| _generate_csi_sample | 192 | 236 |
| _csi_streaming_loop | 145 | 169 |
| _heartbeat_loop | 171 | 190 |
