# v1/tests/mocks 深度研究文档

**研究范围**: `v1/tests/mocks/` 目录及其上下文依赖  
**研究对象**: `hardware_mocks.py` - 硬件模拟Mock实现  
**执行器**: kimi (k2p5)  
**文档版本**: 1.0  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/mocks/` 是 RuView 项目测试基础设施的核心组成部分，专门提供**硬件模拟Mock实现**，用于在脱离真实硬件环境的情况下进行WiFi CSI（Channel State Information）姿态估计系统的全面测试。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **路由器硬件模拟** | 模拟WiFi路由器的连接、认证、CSI数据流等功能 |
| **传感器阵列模拟** | 模拟环境传感器（温度、湿度、光照、运动等）的数据采集 |
| **网络拓扑模拟** | 模拟多路由器网络环境，支持网络分区、干扰等场景 |
| **CSI数据生成** | 生成符合物理特性的合成CSI数据（幅度/相位矩阵） |
| **故障场景模拟** | 模拟连接失败、数据损坏、网络分区等异常场景 |

### 1.3 使用场景

1. **单元测试**: 为 `v1/tests/unit/` 中的测试提供隔离的硬件依赖
2. **集成测试**: 支持 `v1/tests/integration/` 中的端到端流程测试
3. **性能测试**: 为 `v1/tests/performance/` 提供可控的数据生成
4. **开发调试**: 开发者无需真实硬件即可调试CSI处理流程
5. **CI/CD流水线**: 在自动化测试环境中替代真实硬件

---

## 2. 功能点目的

### 2.1 MockWiFiRouter - 单路由器模拟

**目的**: 模拟单个WiFi路由器的完整生命周期和行为

**核心功能**:
- 连接状态管理（OFFLINE → CONNECTING → ONLINE → ERROR → MAINTENANCE）
- CSI数据流控制（start/stop streaming）
- 心跳保活机制
- 信号质量模拟（POOR/FAIR/GOOD/EXCELLENT）
- 温度监控与过热告警
- 错误率模拟（可配置的包损坏）

**测试价值**:
- 验证路由器连接管理逻辑
- 测试CSI数据流的生命周期
- 模拟信号质量变化对系统的影响
- 验证错误恢复机制

### 2.2 MockRouterNetwork - 多路由器网络模拟

**目的**: 模拟由多个路由器组成的分布式网络环境

**核心功能**:
- 多路由器管理（添加/删除/获取）
- 批量连接/断开操作
- 网络拓扑维护
- 干扰源模拟（位置、强度、频率）
- 网络分区模拟（Network Partition）
- 全局事件回调

**测试价值**:
- 验证多路由器协调逻辑
- 测试网络分区容错能力
- 评估干扰对定位精度的影响
- 验证网络健康度监控

### 2.3 MockSensorArray - 环境传感器模拟

**目的**: 模拟环境传感器阵列的数据采集

**核心功能**:
- 6类传感器模拟：温度、湿度、气压、光照、运动、声音
- 传感器数据漂移模拟
- 环境事件模拟（运动检测、温度尖峰、噪音）
- 历史数据缓存（最多1000条）

**测试价值**:
- 验证传感器数据融合逻辑
- 测试环境异常检测算法
- 验证多模态数据时间对齐

### 2.4 辅助函数

| 函数 | 目的 |
|------|------|
| `create_test_router_network()` | 快速创建包含N个路由器的测试网络 |
| `create_test_sensor_array()` | 快速创建包含N个传感器的测试阵列 |
| `setup_test_hardware_environment()` | 一键初始化完整的测试硬件环境 |
| `teardown_test_hardware_environment()` | 清理测试硬件环境 |

---

## 3. 具体技术实现

### 3.1 关键数据结构与协议

#### 3.1.1 RouterConfig (Dataclass)

```python
@dataclass
class RouterConfig:
    router_id: str              # 路由器唯一标识
    frequency: float = 5.8e9    # 默认5.8GHz
    bandwidth: float = 80e6     # 默认80MHz
    num_antennas: int = 4       # 天线数量
    num_subcarriers: int = 64   # 子载波数量
    tx_power: float = 20.0      # 发射功率(dBm)
    location: Dict[str, float]  # 3D空间位置
    firmware_version: str       # 固件版本
```

#### 3.1.2 CSI数据格式

```python
{
    "timestamp": "2026-04-05T05:38:12.118366",  # ISO格式时间戳
    "router_id": "router_001",
    "amplitude": [[0.5, 0.6, ...], ...],        # (num_antennas, num_subcarriers)
    "phase": [[0.1, -0.5, ...], ...],           # (num_antennas, num_subcarriers)
    "frequency": 5800000000.0,
    "bandwidth": 80000000.0,
    "num_antennas": 4,
    "num_subcarriers": 64,
    "signal_quality": "good",
    "temperature": 45.0,
    "tx_power": 20.0,
    "sequence_number": 123
}
```

#### 3.1.3 状态枚举

```python
class RouterStatus(Enum):
    OFFLINE = "offline"
    CONNECTING = "connecting"
    ONLINE = "online"
    ERROR = "error"
    MAINTENANCE = "maintenance"

class SignalQuality(Enum):
    POOR = "poor"       # 噪声水平0.3
    FAIR = "fair"       # 噪声水平0.2
    GOOD = "good"       # 噪声水平0.1
    EXCELLENT = "excellent"  # 噪声水平0.05
```

### 3.2 关键流程实现

#### 3.2.1 CSI数据生成流程

```
_generate_csi_sample()
├── 生成基础幅度矩阵 (num_antennas × num_subcarriers)
│   └── 随机均匀分布 [0.2, 0.8]
├── 生成基础相位矩阵
│   └── 随机均匀分布 [-π, π]
├── 根据signal_quality添加噪声
│   ├── POOR:   noise_level = 0.3
│   ├── FAIR:   noise_level = 0.2
│   ├── GOOD:   noise_level = 0.1
│   └── EXCELLENT: noise_level = 0.05
├── 数据裁剪
│   ├── 幅度裁剪到 [0, 1]
│   └── 相位包装到 [-π, π]
└── 模拟包错误（根据error_rate）
    └── 随机将10%的数据置零
```

#### 3.2.2 CSI流式传输循环

```python
async def _csi_streaming_loop(self, sample_rate: int):
    interval = 1.0 / sample_rate  # 默认1000Hz = 1ms间隔
    while self.is_streaming:
        csi_data = self._generate_csi_sample()
        self.csi_data_buffer.append(csi_data)
        # 缓冲区限制1000条
        if len(self.csi_data_buffer) > 1000:
            self.csi_data_buffer = self.csi_data_buffer[-1000:]
        await self._notify_csi_data(csi_data)
        # 添加±10%的抖动模拟真实网络
        actual_interval = interval * random.uniform(0.9, 1.1)
        await asyncio.sleep(actual_interval)
```

#### 3.2.3 心跳保活机制

```python
async def _heartbeat_loop(self):
    while self.status == RouterStatus.ONLINE:
        self.last_heartbeat = datetime.utcnow()
        self.uptime_seconds += 1
        # 温度波动模拟 [-1, +1] 度
        self.temperature_celsius += random.uniform(-1, 1)
        self.temperature_celsius = max(30, min(80, self.temperature_celsius))
        # 过热检测（>75度触发告警）
        if self.temperature_celsius > 75:
            self.signal_quality = SignalQuality.POOR
            await self._notify_error("High temperature warning")
        await asyncio.sleep(1.0)
```

### 3.3 干扰模拟算法

```python
def add_interference_source(self, location: Dict[str, float], 
                           strength: float, frequency: float):
    # 计算干扰源与所有路由器的距离
    for router in self.routers.values():
        distance = self._calculate_distance(router.config.location, location)
        if distance < 50:  # 50米范围内受影响
            if strength > 0.5:
                router.set_signal_quality(SignalQuality.POOR)
            elif strength > 0.3:
                router.set_signal_quality(SignalQuality.FAIR)
```

### 3.4 传感器数据生成

```python
def _generate_sensor_reading(self) -> Dict[str, Any]:
    reading = {
        "sensor_id": self.sensor_id,
        "timestamp": datetime.utcnow().isoformat(),
        "location": self.location,
        "readings": {}
    }
    for sensor_name, config in self.sensors.items():
        if sensor_name == "motion":
            # 运动检测：10%概率触发
            reading["readings"][sensor_name] = random.random() < 0.1
        else:
            # 连续传感器：添加随机漂移
            drift = random.uniform(-0.1, 0.1) * (max_val - min_val)
            new_value = current_value + drift
            new_value = max(min_val, min(max_val, new_value))
            reading["readings"][sensor_name] = {
                "value": round(new_value, 2),
                "unit": config["unit"]
            }
    return reading
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 核心类/函数 |
|----------|------|-------------|
| `v1/tests/mocks/hardware_mocks.py` | 712 | MockWiFiRouter, MockRouterNetwork, MockSensorArray |

### 4.2 关键类定义位置

```
v1/tests/mocks/hardware_mocks.py
├── Line 18-33:   枚举定义 (RouterStatus, SignalQuality)
├── Line 35-46:   RouterConfig Dataclass
├── Line 48-324:  MockWiFiRouter 类
│   ├── Line 72-96:   connect() 方法
│   ├── Line 118-129: CSI流控制
│   ├── Line 145-169: CSI流循环
│   ├── Line 171-190: 心跳循环
│   └── Line 192-236: CSI数据生成
├── Line 326-516: MockRouterNetwork 类
│   ├── Line 339-355: add_router()
│   ├── Line 384-399: connect_all_routers()
│   └── Line 454-472: simulate_network_partition()
├── Line 518-646: MockSensorArray 类
└── Line 649-712: 辅助函数
```

### 4.3 调用方文件（使用者）

| 文件路径 | 使用方式 |
|----------|----------|
| `v1/tests/fixtures/csi_data.py` | CSIDataGenerator 类，生成测试CSI数据 |
| `v1/tests/fixtures/api_client.py` | MockAPIClient, MockWebSocketClient |
| `v1/tests/integration/test_hardware_integration.py` | 内联MockRouterInterface类 |
| `v1/tests/integration/test_csi_pipeline.py` | 使用mock数据测试CSI处理流程 |
| `v1/tests/unit/test_router_interface.py` | 测试真实RouterInterface |
| `v1/tests/unit/test_sensing.py` | 使用SimulatedCollector |
| `v1/src/testing/mock_csi_generator.py` | MockCSIGenerator 类 |

### 4.4 被调用方/依赖

| 依赖 | 用途 |
|------|------|
| `asyncio` | 异步操作支持 |
| `numpy` | 矩阵运算、随机数生成 |
| `datetime` | 时间戳生成 |
| `unittest.mock` | AsyncMock, MagicMock |
| `random` | 随机行为模拟 |
| `dataclasses` | 配置数据结构 |
| `enum` | 状态枚举 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
v1/tests/mocks/hardware_mocks.py
    ├── 被 v1/tests/fixtures/csi_data.py 概念依赖
    ├── 被 v1/tests/integration/test_hardware_integration.py 平行实现
    ├── 被 v1/src/testing/mock_csi_generator.py 概念依赖
    └── 依赖 v1/src/hardware/router_interface.py (被Mock的真实接口)
```

### 5.2 与真实硬件接口的关系

```
真实接口: v1/src/hardware/router_interface.py (RouterInterface)
    ├── 方法: connect(), disconnect(), execute_command()
    ├── 方法: get_csi_data(), get_router_status()
    └── 异常: RouterConnectionError

Mock接口: v1/tests/mocks/hardware_mocks.py (MockWiFiRouter)
    ├── 模拟: connect(), disconnect()
    ├── 模拟: start_csi_streaming(), stop_csi_streaming()
    └── 模拟: 状态管理和数据生成
```

### 5.3 与CSI数据处理的关系

```
v1/tests/mocks/hardware_mocks.py (数据生成)
    └── 生成CSI数据格式
        ├── amplitude: (num_antennas, num_subcarriers)
        ├── phase: (num_antennas, num_subcarriers)
        └── metadata: timestamp, router_id, etc.

    └── 被 v1/src/core/csi_processor.py 消费
    └── 被 v1/src/core/phase_sanitizer.py 消费
    └── 被 v1/src/models/densepose_head.py 消费
```

### 5.4 测试框架集成

```python
# pytest.ini 配置 (pyproject.toml)
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py", "*_test.py"]
python_functions = ["test_*", "it_*", "should_*"]
markers = [
    "slow: marks tests as slow",
    "integration: marks tests as integration tests",
    "unit: marks tests as unit tests",
    "hardware: marks tests that require hardware",
]
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 风险描述 | 影响 |
|----------|----------|------|
| **高** | CSI数据生成缺乏真实物理模型 | 生成的CSI数据可能无法覆盖真实场景的边缘情况 |
| **中** | 异步任务取消处理不完善 | `_heartbeat_loop` 和 `_csi_streaming_loop` 中异常处理过于简单 |
| **中** | 回调错误静默处理 | `_notify_*` 方法中异常被忽略，可能掩盖测试问题 |
| **低** | 缓冲区硬编码限制 | CSI缓冲区固定1000条，无法配置 |
| **低** | 缺少类型检查 | 部分方法参数缺少运行时类型验证 |

### 6.2 边界情况

1. **并发边界**: `MockRouterNetwork` 的批量操作使用 `asyncio.gather`，但没有限制并发数
2. **资源边界**: 传感器历史记录和CSI缓冲区都有固定上限，超出后采用滑动窗口
3. **时间边界**: 心跳间隔和CSI采样间隔固定，不支持动态调整
4. **网络边界**: 干扰模拟仅考虑50米范围，没有衰减模型

### 6.3 改进建议

#### 6.3.1 高优先级

1. **增强CSI物理模型**
   ```python
   # 建议：添加基于多径传播的CSI生成
   def _generate_multipath_csi(self, person_positions: List[Dict]):
       # 模拟人体反射、衍射对CSI的影响
       pass
   ```

2. **完善异常处理**
   ```python
   # 建议：添加异常日志和统计
   async def _notify_csi_data(self, data: Dict[str, Any]):
       for callback in self.callbacks["on_csi_data"]:
           try:
               if asyncio.iscoroutinefunction(callback):
                   await callback(data)
               else:
                   callback(data)
           except Exception as e:
               self._callback_errors.append((callback, e, datetime.utcnow()))
               logger.warning(f"Callback failed: {e}")
   ```

3. **添加配置验证**
   ```python
   @dataclass
   class RouterConfig:
       def __post_init__(self):
           if not (2.4e9 <= self.frequency <= 6e9):
               raise ValueError("Frequency must be between 2.4GHz and 6GHz")
           if self.num_antennas < 1 or self.num_antennas > 8:
               raise ValueError("num_antennas must be between 1 and 8")
   ```

#### 6.3.2 中优先级

4. **支持动态参数调整**
   - 允许运行时修改采样率、缓冲区大小
   - 支持动态添加/移除干扰源

5. **添加性能指标收集**
   ```python
   class MockWiFiRouter:
       def __init__(self, config: RouterConfig):
           # ... existing code ...
           self.metrics = {
               "csi_samples_generated": 0,
               "callback_invocations": 0,
               "callback_failures": 0,
               "avg_generation_time_ms": 0.0
           }
   ```

6. **增强网络模拟**
   - 添加网络延迟模拟
   - 支持丢包率配置
   - 添加带宽限制模拟

#### 6.3.3 低优先级

7. **代码组织优化**
   - 将三个主要类拆分到独立文件
   - 添加抽象基类定义接口契约

8. **文档和示例**
   - 添加使用示例代码
   - 完善docstring中的示例

### 6.4 与相关组件的协同改进

| 相关组件 | 协同改进建议 |
|----------|--------------|
| `v1/tests/fixtures/csi_data.py` | 统一CSI数据生成接口，避免重复实现 |
| `v1/src/testing/mock_csi_generator.py` | 合并或明确职责分工 |
| `v1/tests/integration/test_hardware_integration.py` | 使用 `hardware_mocks.py` 替代内联Mock |
| `v1/src/hardware/router_interface.py` | 确保Mock与真实接口保持API一致性 |

---

## 7. 附录

### 7.1 测试覆盖率建议

针对 `hardware_mocks.py` 的测试应覆盖：

1. **状态转换**: 所有RouterStatus状态的转换路径
2. **并发场景**: 多个路由器同时连接/断开
3. **边界条件**: 缓冲区满、温度超限、错误率100%
4. **异常场景**: 回调抛出异常、任务取消
5. **性能基准**: 数据生成速率、内存使用

### 7.2 相关配置参考

```python
# 典型测试配置示例
router_config = RouterConfig(
    router_id="test_router_001",
    frequency=5.8e9,      # 5.8GHz频段
    bandwidth=80e6,       # 80MHz带宽
    num_antennas=4,       # 4x4 MIMO
    num_subcarriers=64,   # 64子载波
    tx_power=20.0,
    location={"x": 0, "y": 0, "z": 2.5},
    firmware_version="1.2.3"
)
```

### 7.3 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.0 | 2026-04-05 | 初始研究文档 |

---

*本文档由 kimi (k2p5) 自动生成，基于对代码的静态分析。*
