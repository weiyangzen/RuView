# v1/src/sensing/backend.py 研究文档

## 场景与职责

该文件定义了 WiFi-DensePose 感知系统的**后端抽象层**，实现 ADR-013 架构中的感知后端接口。核心职责包括：

1. **协议定义**：定义 `SensingBackend` 协议，规定所有感知后端必须实现的接口
2. **能力枚举**：定义 `Capability` 枚举，明确系统支持的所有感知能力层级
3. **后端实现**：提供 `CommodityBackend` 实现，将采集器、特征提取器、分类器整合为统一管道

该设计采用**策略模式 (Strategy Pattern)**，允许未来接入不同层级的硬件（如 CSI-capable 路由器）而无需修改上层代码。

## 功能点目的

### 1. Capability 枚举

定义五种感知能力层级，形成能力梯度：

| 能力 | 说明 | 硬件要求 |
|-----|------|---------|
| `PRESENCE` | 检测是否有人存在 | 商品级 WiFi (RSSI) |
| `MOTION` | 分类运动级别（静止/活动） | 商品级 WiFi (RSSI) |
| `RESPIRATION` | 检测呼吸频率 | CSI-capable 硬件 |
| `LOCATION` | 定位人员位置 | 多节点 CSI |
| `POSE` | 姿态估计 | 完整 DensePose 管道 |

### 2. SensingBackend 协议

定义后端必须实现的接口契约：

```python
@runtime_checkable
class SensingBackend(Protocol):
    def get_features(self) -> RssiFeatures: ...
    def get_capabilities(self) -> Set[Capability]: ...
```

使用 `@runtime_checkable` 装饰器支持运行时类型检查。

### 3. CommodityBackend 实现

商品级 WiFi 后端的具体实现，特性：
- **支持能力**：仅 `PRESENCE` 和 `MOTION`
- **管道整合**：采集器 → 提取器 → 分类器
- **生命周期管理**：`start()` / `stop()` 控制底层采集器
- **便捷方法**：`get_result()` 提供端到端分类结果

## 具体技术实现

### Capability 枚举实现

```python
class Capability(Enum):
    PRESENCE = auto()      # 基础存在检测
    MOTION = auto()        # 运动分类
    RESPIRATION = auto()   # 呼吸检测（需 CSI）
    LOCATION = auto()      # 定位（需多节点 CSI）
    POSE = auto()          # 姿态估计（需完整管道）
```

### CommodityBackend 架构

```
┌─────────────────────────────────────────────────────────────┐
│                    CommodityBackend                         │
├─────────────────────────────────────────────────────────────┤
│  SUPPORTED_CAPABILITIES = {PRESENCE, MOTION}               │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  Collector   │───→│  Extractor   │───→│  Classifier  │  │
│  │ (RSSI 采集)   │    │ (特征提取)    │    │ (分类决策)    │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 关键方法实现

#### get_features() - 特征提取

```python
def get_features(self) -> RssiFeatures:
    """从最新采集样本中提取特征。"""
    window = self._extractor.window_seconds      # 分析窗口时长
    sample_rate = self._collector.sample_rate_hz # 采样率
    n_needed = int(window * sample_rate)         # 所需样本数
    samples = self._collector.get_samples(n=n_needed)
    return self._extractor.extract(samples)
```

**关键逻辑**：
- 根据提取器的窗口时长和采集器采样率计算所需样本数
- 从采集器的环形缓冲区获取最近样本
- 委托特征提取器处理

#### get_result() - 端到端分类

```python
def get_result(self) -> SensingResult:
    """运行完整管道：采集 → 提取 → 分类。"""
    features = self.get_features()
    return self._classifier.classify(features)
```

**设计模式**：外观模式 (Facade Pattern)，简化复杂子系统的使用。

### 初始化与依赖注入

```python
def __init__(
    self,
    collector: LinuxWifiCollector | SimulatedCollector | WindowsWifiCollector,
    extractor: Optional[RssiFeatureExtractor] = None,
    classifier: Optional[PresenceClassifier] = None,
) -> None:
    self._collector = collector
    self._extractor = extractor or RssiFeatureExtractor()  # 默认实例
    self._classifier = classifier or PresenceClassifier()   # 默认实例
```

**设计特点**：
- 采集器为必需参数（不同平台需要不同实现）
- 提取器和分类器可选，使用默认配置
- 支持依赖注入，便于测试时传入 Mock 对象

## 关键代码路径与文件引用

### 内部依赖

```
backend.py
├── rssi_collector.py
│   ├── LinuxWifiCollector
│   ├── SimulatedCollector
│   ├── WindowsWifiCollector
│   └── WifiCollector (Protocol)
├── feature_extractor.py
│   ├── RssiFeatureExtractor
│   └── RssiFeatures
└── classifier.py
    ├── PresenceClassifier
    ├── SensingResult
    └── MotionLevel
```

### 外部调用方

| 文件 | 使用场景 |
|-----|---------|
| `v1/tests/unit/test_sensing.py` | 单元测试：验证后端能力、协议遵循、完整管道 |
| `v1/tests/integration/test_windows_live_sensing.py` | 集成测试：Windows 后端实时测试 |
| `v1/tests/integration/live_sense_monitor.py` | 监控工具：使用后端构建实时感知管道 |

## 依赖与外部交互

### 类型依赖

```python
from typing import List, Optional, Protocol, Set, runtime_checkable
from enum import Enum, auto
```

### 内部模块依赖

| 模块 | 导入内容 | 用途 |
|-----|---------|------|
| `v1.src.sensing.classifier` | `MotionLevel`, `PresenceClassifier`, `SensingResult` | 分类功能 |
| `v1.src.sensing.feature_extractor` | `RssiFeatureExtractor`, `RssiFeatures` | 特征提取 |
| `v1.src.sensing.rssi_collector` | 各类 Collector 和 Protocol | 数据采集 |

## 风险、边界与改进建议

### 风险

1. **能力报告与实际性能差距**
   ```python
   # 当前实现诚实报告仅支持 PRESENCE 和 MOTION
   SUPPORTED_CAPABILITIES: Set[Capability] = frozenset(
       {Capability.PRESENCE, Capability.MOTION}
   )
   ```
   - 但 RESPIRATION 检测在代码层面有基础（呼吸频段能量计算）
   - 建议添加 `RESPIRATION_ESTIMATED` 能力标识低置信度呼吸检测

2. **线程安全**
   - `get_features()` 和 `get_result()` 非线程安全
   - 多线程调用可能导致样本窗口不一致
   - 当前设计假设单线程或外部同步

3. **资源泄漏风险**
   ```python
   def stop(self) -> None:
       self._collector.stop()
       # 未处理 extractor 和 classifier 的资源（当前无资源需释放）
   ```

### 边界条件

1. **样本不足处理**
   - 当采集器缓冲区样本少于 4 个时，特征提取返回空特征
   - 分类器对空特征的处理依赖 `PresenceClassifier` 实现

2. **采样率不匹配**
   - 提取器的 `window_seconds` 与采集器 `sample_rate_hz` 组合可能产生非整数样本数
   - 当前使用 `int()` 截断，可能丢失最新样本

### 改进建议

1. **添加异步支持**
   ```python
   async def get_features_async(self) -> RssiFeatures:
       """异步版本，支持非阻塞 I/O。"""
       # 适用于网络采集器等异步场景
   ```

2. **增强能力查询**
   ```python
   def get_capability_details(self) -> Dict[Capability, Dict]:
       """返回详细的能力信息，包括置信度阈值。"""
       return {
           Capability.PRESENCE: {
               "supported": True,
               "confidence_threshold": 0.6,
               "typical_accuracy": 0.85,
           },
           Capability.RESPIRATION: {
               "supported": False,
               "reason": "Requires CSI-capable hardware",
           },
       }
   ```

3. **健康检查接口**
   ```python
   def health_check(self) -> Dict[str, Any]:
       """检查后端各组件状态。"""
       return {
           "collector_running": self._collector.is_running(),
           "buffer_fill_ratio": len(self._collector._buffer) / self._collector._buffer.max_size,
           "last_sample_age": time.time() - self._collector.get_samples(1)[-1].timestamp,
       }
   ```

4. **配置持久化**
   - 当前提取器和分类器的阈值在初始化时固定
   - 建议添加运行时配置更新能力：
   ```python
   def update_thresholds(self, presence_var: float, motion_energy: float) -> None:
       self._classifier = PresenceClassifier(
           presence_variance_threshold=presence_var,
           motion_energy_threshold=motion_energy,
       )
   ```
