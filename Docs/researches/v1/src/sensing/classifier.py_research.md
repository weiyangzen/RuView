# v1/src/sensing/classifier.py 研究文档

## 场景与职责

该文件实现 WiFi-DensePose 感知管道的**决策层**，负责将提取的 RSSI 特征转换为可解释的感知结果。核心职责：

1. **运动级别枚举**：定义 `MotionLevel` 枚举，将连续信号空间离散化为三种状态
2. **分类器实现**：`PresenceClassifier` 基于规则实现存在检测和运动分类
3. **置信度计算**：提供多维度置信度模型，支持跨接收器一致性增强

该模块是感知管道的最终环节，输出结果直接面向用户应用（如 occupancy 检测、入侵报警等）。

## 功能点目的

### 1. MotionLevel 枚举

将感知状态离散化为三个级别：

| 级别 | 值 | 含义 | 典型场景 |
|-----|---|------|---------|
| `ABSENT` | `"absent"` | 无人存在 | 房间空置 |
| `PRESENT_STILL` | `"present_still"` | 有人静止 | 坐着工作、睡觉 |
| `ACTIVE` | `"active"` | 有人活动 | 走动、挥手 |

### 2. SensingResult 数据类

分类结果的完整容器，包含：
- **决策结果**：`motion_level`, `presence_detected`
- **置信度**：`confidence` (0.0-1.0)
- **原始特征**：`rssi_variance`, `motion_band_energy`, `breathing_band_energy`
- **诊断信息**：`n_change_points`, `details`

### 3. PresenceClassifier 分类器

基于规则的分类器，核心决策逻辑：

```
IF variance < presence_threshold:
    → ABSENT
ELIF motion_band_energy >= motion_threshold:
    → ACTIVE
ELSE:
    → PRESENT_STILL
```

### 4. 置信度模型

三维度加权置信度：
- **基础置信度 (60%)**：方差与阈值的偏离程度
- **频谱置信度 (20%)**：相关频段能量强度
- **跨接收器一致性 (20%)**：多接收器决策一致性

## 具体技术实现

### 分类决策流程

```python
def classify(self, features: RssiFeatures, other_receiver_results: Optional[List[SensingResult]] = None) -> SensingResult:
    # 1. 提取特征值
    variance = features.variance
    motion_energy = features.motion_band_power
    breathing_energy = features.breathing_band_power
    
    # 2. 存在性决策
    presence = variance >= self._var_thresh
    
    # 3. 运动级别决策
    if not presence:
        level = MotionLevel.ABSENT
    elif motion_energy >= self._motion_thresh:
        level = MotionLevel.ACTIVE
    else:
        level = MotionLevel.PRESENT_STILL
    
    # 4. 置信度计算
    confidence = self._compute_confidence(...)
    
    # 5. 构建结果
    return SensingResult(...)
```

### 置信度计算算法

#### 基础置信度 (Base Confidence)

```python
if level == MotionLevel.ABSENT:
    # 方差越小，对"无人"的置信度越高
    if self._var_thresh > 0:
        base = max(0.0, 1.0 - variance / self._var_thresh)
    else:
        base = 1.0
else:
    # 方差超过阈值越多，对"有人"的置信度越高
    ratio = variance / self._var_thresh if self._var_thresh > 0 else 10.0
    base = min(1.0, ratio)
```

**数学原理**：
- ABSENT：线性衰减，方差接近阈值时置信度趋近 0
- PRESENT/ACTIVE：线性增长，方差是阈值的 2 倍时置信度为 1.0

#### 频谱置信度 (Spectral Confidence)

```python
if level == MotionLevel.ACTIVE:
    spectral = min(1.0, motion_energy / max(self._motion_thresh, 1e-12))
elif level == MotionLevel.PRESENT_STILL:
    # 静止状态下，呼吸频段能量更有意义
    spectral = min(1.0, breathing_energy / max(self._motion_thresh, 1e-12))
else:
    spectral = 1.0  # 无人状态无频谱要求
```

**设计意图**：
- ACTIVE 状态依赖运动频段能量
- PRESENT_STILL 状态依赖呼吸频段能量（微动检测）

#### 跨接收器一致性 (Cross-Receiver Agreement)

```python
agreement = 1.0  # 单接收器默认满分
if other_results:
    same_level = sum(1 for r in other_results if r.motion_level == level)
    agreement = (same_level + 1) / (len(other_results) + 1)
```

**数学原理**：拉普拉斯平滑的一致性计算，避免除以零。

#### 加权合成

```python
confidence = 0.6 * base + 0.2 * spectral + 0.2 * agreement
return max(0.0, min(1.0, confidence))  # 裁剪到 [0, 1]
```

### 默认参数选择依据

| 参数 | 默认值 | 选择依据 |
|-----|-------|---------|
| `presence_variance_threshold` | 0.5 dBm² | 经验值：环境噪声方差通常 < 0.3 |
| `motion_energy_threshold` | 0.1 | 归一化频谱功率，经验阈值 |
| `max_receivers` | 1 | 单节点部署默认配置 |

## 关键代码路径与文件引用

### 内部依赖

```
classifier.py
└── feature_extractor.py
    └── RssiFeatures  # 输入特征结构
```

### 外部调用方

| 文件 | 使用方式 | 场景 |
|-----|---------|------|
| `backend.py` | `self._classifier.classify(features)` | 后端完整管道 |
| `ws_server.py` | `classifier.classify(features)` | WebSocket 实时分类 |
| `test_sensing.py` | 单元测试 | 验证分类逻辑和置信度 |
| `live_sense_monitor.py` | 直接实例化 | 实时监控工具 |

### 调用链示例

```
WebSocket 服务器调用链:
ws_server.py:_tick_loop()
  → collector.get_samples()
  → extractor.extract(samples)
  → classifier.classify(features)  # 本模块
    → _compute_confidence()
  → _build_message()
  → _broadcast()
```

## 依赖与外部交互

### Python 标准库

```python
from dataclasses import dataclass
from enum import Enum
from typing import List, Optional
```

### 内部模块

```python
from v1.src.sensing.feature_extractor import RssiFeatures
```

### 无外部系统依赖

该模块纯计算，无 I/O 操作，完全可测试。

## 风险、边界与改进建议

### 风险

1. **阈值敏感性**
   - 固定阈值对环境变化敏感
   - 不同房间、不同路由器需要重新调参
   - 建议：添加自适应阈值机制

2. **频谱泄漏影响**
   - 呼吸频段 (0.1-0.5 Hz) 和运动频段 (0.5-3.0 Hz) 边界可能存在泄漏
   - 快速呼吸 (~0.5 Hz) 可能被误判为微动

3. **置信度模型局限**
   - 当前权重 (60/20/20) 为经验值，未经验证
   - 跨接收器一致性在低接收器数量时影响有限

### 边界条件

1. **零方差处理**
   ```python
   # 当 variance = 0 且 level = ABSENT
   base = max(0.0, 1.0 - 0 / threshold) = 1.0
   # 结果：对"无人"有最高置信度（合理）
   ```

2. **极大方差处理**
   ```python
   # 当 variance >> threshold
   base = min(1.0, variance / threshold) = 1.0
   # 结果：置信度封顶于 1.0
   ```

3. **空特征输入**
   - 依赖 `RssiFeatures` 的默认值（0.0）
   - 会导致 `presence = False`（ABSENT）

### 改进建议

1. **自适应阈值**
   ```python
   class AdaptivePresenceClassifier(PresenceClassifier):
       def __init__(self, ...):
           super().__init__(...)
           self._variance_history = deque(maxlen=100)
       
       def classify(self, features):
           # 基于历史数据动态调整阈值
           if len(self._variance_history) > 10:
               baseline = np.percentile(self._variance_history, 10)
               self._var_thresh = baseline * 2.0
           self._variance_history.append(features.variance)
           return super().classify(features)
   ```

2. **机器学习分类器**
   ```python
   class MLPresenceClassifier:
       """基于训练数据的神经网络分类器。"""
       def __init__(self, model_path: str):
           self.model = torch.load(model_path)
       
       def classify(self, features: RssiFeatures) -> SensingResult:
           x = self._features_to_tensor(features)
           with torch.no_grad():
               probs = self.model(x)
           level = MotionLevel(torch.argmax(probs).item())
           confidence = float(torch.max(probs))
           return SensingResult(...)
   ```

3. **时间一致性过滤**
   ```python
   class TemporalSmoothedClassifier:
       """添加时间平滑，避免瞬时误判。"""
       def __init__(self, classifier: PresenceClassifier, window_size: int = 5):
           self._clf = classifier
           self._history = deque(maxlen=window_size)
       
       def classify(self, features):
           result = self._clf.classify(features)
           self._history.append(result.motion_level)
           # 多数投票
           most_common = Counter(self._history).most_common(1)[0][0]
           result.motion_level = most_common
           return result
   ```

4. **更细粒度的运动分类**
   ```python
   class MotionLevel(Enum):
       ABSENT = "absent"
       PRESENT_STILL = "present_still"
       PRESENT_BREATHING = "present_breathing"  # 新增：仅呼吸微动
       ACTIVE_LIGHT = "active_light"             # 新增：轻微活动
       ACTIVE = "active"                         # 剧烈运动
   ```

5. **置信度校准**
   ```python
   def _compute_confidence(self, ...) -> float:
       raw_confidence = 0.6 * base + 0.2 * spectral + 0.2 * agreement
       # 使用温度缩放校准置信度
       temperature = 0.8
       calibrated = 1 / (1 + np.exp(-(raw_confidence - 0.5) / temperature))
       return float(calibrated)
   ```
