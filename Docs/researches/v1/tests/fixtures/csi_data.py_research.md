# csi_data.py 深度研究文档

## 文件基本信息

- **文件路径**: `v1/tests/fixtures/csi_data.py`
- **文件大小**: 18,475 bytes
- **文件类型**: Python 测试 Fixtures
- **所属模块**: WiFi-DensePose v1 测试基础设施

---

## 一、场景与职责

### 1.1 定位与目标

`csi_data.py` 是 WiFi-DensePose 项目的 CSI（Channel State Information，信道状态信息）测试数据生成模块。该模块专门用于生成逼真的 CSI 数据样本，以支持姿态估计管道的测试。CSI 数据是 WiFi 信号在传输过程中受到环境影响（如人体移动）而产生的信道变化信息，是 WiFi-DensePose 技术的核心输入数据。

### 1.2 核心职责

| 职责领域 | 具体说明 |
|---------|---------|
| CSI 数据生成 | 生成模拟的 CSI 振幅和相位数据 |
| 场景模拟 | 支持空房间、单人活动、多人活动等多种场景 |
| 活动模式 | 模拟站立、行走、坐下、跌倒等不同人体活动 |
| 噪声注入 | 添加可控级别的高斯噪声模拟真实环境 |
| 硬件仿真 | 模拟天线耦合、频率响应、相位漂移等硬件特性 |
| 时序数据 | 生成连续时间序列数据支持时序分析测试 |
| 数据验证 | 提供 CSI 数据结构验证功能 |
| 特征提取 | 从 CSI 数据中提取统计特征用于测试验证 |

### 1.3 使用场景

1. **单元测试**: 为 CSI 处理器、相位消毒器等组件提供输入数据
2. **集成测试**: 验证 CSI 管道端到端数据处理流程
3. **算法验证**: 测试姿态估计算法对不同场景和活动的响应
4. **模型训练**: 生成合成训练数据扩充数据集
5. **硬件仿真**: 在实际硬件不可用时的软件在环测试
6. **边界测试**: 生成极端条件数据（高噪声、多人干扰等）

---

## 二、功能点目的

### 2.1 CSIDataGenerator 核心类

#### 2.1.1 配置参数

```python
def __init__(self, 
             frequency: float = 5.8e9,      # 5.8 GHz WiFi 频段
             bandwidth: float = 80e6,        # 80 MHz 带宽
             num_antennas: int = 4,          # 4 天线 MIMO
             num_subcarriers: int = 64):     # 64 个子载波
```

**参数设计依据**:
- 5.8 GHz: 现代 WiFi 路由器常用频段，波长适合人体尺度感知
- 80 MHz: 802.11ac/ax 标准带宽，提供足够的频率分辨率
- 4 天线: 典型的 MIMO 配置，提供空间多样性
- 64 子载波: 对应 80 MHz 带宽的 OFDM 子载波数量

#### 2.1.2 预定义模式

| 模式类别 | 具体模式 | 用途 |
|---------|---------|------|
| 空房间 | `empty_room_pattern` | 基线噪声参考 |
| 单人活动 | `standing`, `walking`, `sitting`, `fallen` | 基本活动分类 |
| 多人场景 | 2人/3人/4人模式 | 多人干扰测试 |

**模式参数说明**:
- `amplitude_mean`: 振幅均值（反映信号强度）
- `amplitude_std`: 振幅标准差（反映信号波动）
- `phase_variance`: 相位方差（反映多径效应）
- `temporal_stability`: 时间稳定性（0-1，高值表示变化缓慢）
- `movement_frequency`: 运动频率（Hz，用于调制信号）

### 2.2 数据生成方法

| 方法 | 功能 | 输出格式 |
|-----|------|---------|
| `generate_empty_room_sample()` | 空房间基线数据 | Dict[str, Any] |
| `generate_single_person_sample()` | 单人活动数据 | Dict[str, Any] |
| `generate_multi_person_sample()` | 多人活动数据 | Dict[str, Any] |
| `generate_time_series()` | 连续时序数据 | List[Dict] |

### 2.3 数据增强方法

| 方法 | 功能 | 应用场景 |
|-----|------|---------|
| `add_noise()` | 添加高斯噪声 | 信噪比测试 |
| `simulate_hardware_artifacts()` | 模拟硬件伪影 | 硬件兼容性测试 |

### 2.4 便捷场景生成函数

| 函数 | 场景描述 | 测试用途 |
|-----|---------|---------|
| `generate_fall_detection_sequence()` | 正常→行走→跌倒→静止 | 跌倒检测算法验证 |
| `generate_multi_person_scenario()` | 空房间→1人→2人→3人 | 多人计数算法验证 |
| `generate_noisy_environment_data()` | 不同噪声级别数据 | 鲁棒性测试 |
| `generate_hardware_test_data()` | 带硬件伪影数据 | 硬件校准验证 |

### 2.5 数据验证与特征提取

| 函数 | 功能 |
|-----|------|
| `validate_csi_sample()` | 验证 CSI 数据结构完整性和数值范围 |
| `extract_features_from_csi()` | 提取统计特征（均值、方差、能量等） |

---

## 三、具体技术实现

### 3.1 关键流程

#### 3.1.1 单人活动数据生成流程

```
generate_single_person_sample(activity, timestamp)
    ├── 获取活动模式参数
    ├── 生成基础振幅 (正态分布)
    ├── 添加运动调制 (正弦波)
    │   └── movement_modulation = 0.1 * sin(2π * f * t)
    ├── 生成相位 (均匀分布 + 活动方差)
    ├── 应用时间相关性 (temporal stability)
    │   └── new = stability * old + (1-stability) * new
    └── 返回结构化数据字典
```

#### 3.1.2 多人数据生成流程

```
generate_multi_person_sample(num_persons, activities, timestamp)
    ├── 验证参数 (2-4人)
    ├── 生成空房间基线
    ├── 对每个 person:
    │   ├── 生成个人贡献 (振幅 + 相位)
    │   ├── 应用空间偏移 (np.roll)
    │   └── 添加个人运动调制
    ├── 叠加所有个人贡献
    ├── 应用多人复杂度乘数
    │   ├── amplitude *= amplitude_multiplier
    │   └── phase *= phase_complexity
    └── 裁剪和归一化
```

#### 3.1.3 硬件伪影模拟流程

```
simulate_hardware_artifacts(sample)
    ├── 天线耦合模拟
    │   └── amplitude = coupling_matrix @ amplitude
    ├── 频率响应模拟
    │   └── freq_response = 1 + 0.1 * sin(linspace(0, 2π, subcarriers))
    ├── 相位漂移模拟
    │   └── phase_drift = uniform(-0.1, 0.1) * arange(subcarriers)
    └── 裁剪和相位包裹
```

### 3.2 数据结构

#### 3.2.1 CSI 样本标准格式

```python
{
    "timestamp": "2024-01-01T00:00:00",  # ISO 格式时间戳
    "router_id": "router_001",            # 路由器标识
    "amplitude": [[...], [...], ...],     # (antennas, subcarriers) 矩阵
    "phase": [[...], [...], ...],         # (antennas, subcarriers) 矩阵
    "frequency": 5800000000.0,            # 中心频率 (Hz)
    "bandwidth": 80000000.0,              # 带宽 (Hz)
    "num_antennas": 4,                    # 天线数量
    "num_subcarriers": 64,                # 子载波数量
    "sample_rate": 1000,                  # 采样率 (Hz)
    "scenario": "single_person_standing", # 场景标签
    "signal_quality": 0.85,               # 信号质量 (0-1)
    "activity": "standing"                # 活动标签 (可选)
}
```

#### 3.2.2 活动模式参数结构

```python
single_person_patterns = {
    "standing": {
        "amplitude_mean": 0.5,      # 中等信号强度
        "amplitude_std": 0.08,      # 较小波动
        "phase_variance": 0.2,      # 中等相位变化
        "temporal_stability": 0.85, # 相对稳定
        "movement_frequency": 0.1   # 缓慢呼吸/微动
    },
    "walking": {
        "amplitude_mean": 0.6,
        "amplitude_std": 0.15,      # 较大波动
        "phase_variance": 0.4,      # 大幅相位变化
        "temporal_stability": 0.6,  # 变化较快
        "movement_frequency": 2.0   # 行走频率 (~2Hz)
    },
    "fallen": {
        "amplitude_mean": 0.35,     # 较低信号
        "amplitude_std": 0.04,      # 很小波动
        "phase_variance": 0.08,     # 稳定相位
        "temporal_stability": 0.95, # 非常稳定
        "movement_frequency": 0.02  # 几乎不动
    }
}
```

### 3.3 核心算法

#### 3.3.1 时间相关性算法

```python
# 实现时序连续性
if hasattr(self, '_last_activity_sample'):
    stability = pattern["temporal_stability"]
    last_sample = getattr(self, f'_last_{activity}_sample')
    # 指数移动平均
    amplitude = stability * last_sample["amplitude"] + (1 - stability) * amplitude
    phase = stability * last_sample["phase"] + (1 - stability) * phase

# 保存当前样本用于下次迭代
setattr(self, f'_last_{activity}_sample', {
    "amplitude": amplitude,
    "phase": phase
})
```

**算法目的**: 确保连续样本之间的平滑过渡，避免不自然的跳变。

#### 3.3.2 运动调制算法

```python
movement_freq = pattern["movement_frequency"]
time_factor = timestamp.timestamp()
# 正弦调制模拟周期性运动（如行走）
movement_modulation = 0.1 * np.sin(2 * np.pi * movement_freq * time_factor)
amplitude += movement_modulation
```

#### 3.3.3 空间偏移算法（多人场景）

```python
# 不同人员在空间上分离
spatial_offset = i * self.num_subcarriers // num_persons
person_amplitude = np.roll(person_amplitude, spatial_offset, axis=1)
```

**物理意义**: 模拟不同位置的人员对 CSI 子载波的不同影响。

#### 3.3.4 相位包裹

```python
# 确保相位在 [-π, π] 范围内
phase = np.mod(phase + np.pi, 2 * np.pi) - np.pi
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖关系

```
csi_data.py
    ├── 导入标准库: datetime, typing, json, random
    ├── 导入数值计算: numpy
    └── 无内部项目依赖（纯 fixtures 模块）
```

### 4.2 被引用关系

通过 Grep 搜索发现以下文件引用或使用了该 fixtures:

| 引用文件 | 引用方式 | 用途 |
|---------|---------|------|
| `v1/tests/fixtures/api_client.py` | `generate_test_csi_data()` | API 测试 CSI 数据生成 |
| `v1/tests/e2e/test_healthcare_scenario.py` | 概念模式 | 跌倒检测场景数据 |
| `v1/tests/integration/test_csi_pipeline.py` | 测试数据模式 | CSI 管道测试 |
| `v1/src/services/pose_service.py` | 数据引用 | CSI 数据处理参考 |
| `v1/src/services/hardware_service.py` | 数据引用 | 硬件服务参考 |
| `v1/data/proof/verify.py` | 验证逻辑 | 数据验证参考 |

### 4.3 关键代码段

#### 4.3.1 跌倒检测序列生成

```python
def generate_fall_detection_sequence() -> List[Dict[str, Any]]:
    """Generate CSI sequence showing fall detection scenario."""
    generator = CSIDataGenerator()
    sequence = []
    
    # Normal standing (5 seconds)
    sequence.extend(generator.generate_time_series(5, "single_person_standing"))
    
    # Walking (3 seconds)
    sequence.extend(generator.generate_time_series(3, "single_person_walking"))
    
    # Fall event (1 second transition)
    sequence.extend(generator.generate_time_series(1, "single_person_fallen"))
    
    # Fallen state (3 seconds)
    sequence.extend(generator.generate_time_series(3, "single_person_fallen"))
    
    return sequence
```

**场景设计**: 模拟真实跌倒事件的时间线：正常活动 → 行走 → 跌倒过渡 → 静止倒地。

#### 4.3.2 数据验证实现

```python
def validate_csi_sample(sample: Dict[str, Any]) -> bool:
    """Validate CSI sample structure and data ranges."""
    required_fields = [
        "timestamp", "router_id", "amplitude", "phase",
        "frequency", "bandwidth", "num_antennas", "num_subcarriers"
    ]
    
    # Check required fields
    for field in required_fields:
        if field not in sample:
            return False
    
    # Validate data types and ranges
    amplitude = np.array(sample["amplitude"])
    phase = np.array(sample["phase"])
    
    # Check shapes
    expected_shape = (sample["num_antennas"], sample["num_subcarriers"])
    if amplitude.shape != expected_shape or phase.shape != expected_shape:
        return False
    
    # Check value ranges
    if not (0 <= amplitude.min() and amplitude.max() <= 1):
        return False
    
    if not (-np.pi <= phase.min() and phase.max() <= np.pi):
        return False
    
    return True
```

**验证维度**: 字段完整性、数组形状、数值范围。

#### 4.3.3 特征提取实现

```python
def extract_features_from_csi(sample: Dict[str, Any]) -> Dict[str, Any]:
    """Extract features from CSI sample for testing."""
    amplitude = np.array(sample["amplitude"])
    phase = np.array(sample["phase"])
    
    features = {
        "amplitude_mean": float(np.mean(amplitude)),
        "amplitude_std": float(np.std(amplitude)),
        "amplitude_max": float(np.max(amplitude)),
        "amplitude_min": float(np.min(amplitude)),
        "phase_variance": float(np.var(phase)),
        "phase_range": float(np.max(phase) - np.min(phase)),
        "signal_energy": float(np.sum(amplitude ** 2)),
        "phase_coherence": float(np.abs(np.mean(np.exp(1j * phase)))),
        "spatial_correlation": float(np.mean(np.corrcoef(amplitude))),
        "frequency_diversity": float(np.std(np.mean(amplitude, axis=0)))
    }
    
    return features
```

**特征说明**:
- `phase_coherence`: 相位相干性，反映多径分量的相位一致性
- `spatial_correlation`: 空间相关性，反映天线间的信号相关性
- `frequency_diversity`: 频率分集，反映子载波间的变化程度

---

## 五、依赖与外部交互

### 5.1 第三方依赖

| 依赖包 | 版本要求 | 用途 |
|-------|---------|------|
| `numpy` | ^1.20 | 数值计算、矩阵操作、随机数生成 |

### 5.2 外部系统交互

该模块为纯数据生成模块，**不**与任何外部系统直接交互。所有数据在内存中生成和处理。

### 5.3 配置依赖

该模块不依赖外部配置文件，所有配置通过构造函数参数传递或硬编码在类中。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体描述 | 严重程度 |
|---------|---------|---------|
| 物理模型简化 | CSI 生成基于统计模型，未考虑真实物理传播 | 中 |
| 固定参数 | 频率、带宽等参数固定，不支持灵活配置 | 低 |
| 时序状态管理 | 使用 `hasattr` 动态属性检查，易出错 | 中 |
| 内存占用 | 长时间序列生成可能占用大量内存 | 低 |

### 6.2 边界条件

#### 6.2.1 多人场景边界

```python
def generate_multi_person_sample(self, num_persons: int = 2, ...):
    if num_persons < 2 or num_persons > 4:
        raise ValueError("Number of persons must be between 2 and 4")
```

**边界限制**: 仅支持 2-4 人场景，超出范围抛出异常。

#### 6.2.2 活动模式边界

```python
def generate_single_person_sample(self, activity: str = "standing", ...):
    if activity not in self.single_person_patterns:
        raise ValueError(f"Unknown activity: {activity}")
```

**支持活动**: `standing`, `walking`, `sitting`, `fallen`

#### 6.2.3 数值范围边界

| 参数 | 最小值 | 最大值 | 说明 |
|-----|-------|-------|------|
| amplitude | 0 | 1 | 归一化振幅 |
| phase | -π | π | 弧度相位 |
| signal_quality | 0 | 1 | 信号质量指标 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **使用显式状态管理替代动态属性**:
   ```python
   # 当前实现
   if hasattr(self, '_last_empty_sample'):
       ...
   
   # 建议改进
   def __init__(self, ...):
       self._last_samples = {}  # 显式字典存储
   
   def generate_empty_room_sample(self, ...):
       if "empty" in self._last_samples:
           last_sample = self._last_samples["empty"]
   ```

2. **添加更多活动类型**:
   ```python
   single_person_patterns = {
       "standing", "walking", "sitting", "fallen",
       "running",      # 新增
       "crawling",     # 新增
       "jumping"       # 新增
   }
   ```

3. **支持流式生成器**:
   ```python
   def generate_time_series_stream(self, duration_seconds: int, scenario: str):
       """生成器模式，节省内存"""
       for i in range(duration_seconds * self.sample_rate):
           yield self.generate_single_person_sample(scenario)
   ```

#### 6.3.2 长期优化

4. **基于物理的 CSI 模型**: 引入射线追踪或有限差分时域（FDTD）方法生成更真实的 CSI 数据
5. **参数化人体模型**: 使用 SMPL 等人体模型参数化生成 CSI
6. **环境场景库**: 支持不同房间布局、家具配置的场景生成
7. **与硬件数据对齐**: 使用真实 CSI 数据校准生成器参数

### 6.4 测试覆盖建议

| 测试场景 | 优先级 | 说明 |
|---------|-------|------|
| 边界值测试 | 高 | 验证 2-4 人边界、振幅/相位范围 |
| 时序连续性 | 高 | 验证 temporal_stability 效果 |
| 统计分布 | 中 | 验证生成数据符合预期分布 |
| 长时间序列 | 中 | 验证内存不泄漏 |
| 并发生成 | 低 | 验证线程安全 |

---

## 七、关联文件索引

### 7.1 同目录文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `api_client.py` | 调用方 | 使用 `generate_test_csi_data()` 函数 |

### 7.2 测试文件引用

| 文件 | 引用方式 | 用途 |
|-----|---------|------|
| `v1/tests/integration/test_csi_pipeline.py` | 测试数据 | CSI 管道集成测试 |
| `v1/tests/e2e/test_healthcare_scenario.py` | 场景模式 | 跌倒检测 E2E 测试 |
| `v1/tests/unit/test_csi_processor.py` | 输入数据 | CSI 处理器单元测试 |
| `v1/tests/unit/test_csi_extractor*.py` | 验证数据 | CSI 提取器测试 |

### 7.3 被测系统

| 文件 | 被测功能 | 说明 |
|-----|---------|------|
| `v1/src/core/csi_processor.py` | CSI 数据处理 | 主要被测组件 |
| `v1/src/core/phase_sanitizer.py` | 相位消毒 | 相位处理验证 |
| `v1/src/hardware/csi_extractor.py` | CSI 提取 | 数据格式参考 |
| `v1/src/hardware/router_interface.py` | 硬件接口 | 数据流验证 |

### 7.4 跨语言引用

| 文件 | 语言 | 引用说明 |
|-----|------|---------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/features.rs` | Rust | CSI 特征提取参考 |

---

## 八、CSI 数据物理背景

### 8.1 CSI 基本原理

CSI（Channel State Information）描述了无线信道的频率响应。在 OFDM 系统中，CSI 表示为：

```
H(f, t) = |H(f, t)| * e^(j*φ(f, t))
```

其中：
- `|H(f, t)|`: 振幅响应（本模块中的 `amplitude`）
- `φ(f, t)`: 相位响应（本模块中的 `phase`）
- `f`: 子载波频率
- `t`: 时间

### 8.2 人体活动对 CSI 的影响

| 活动类型 | 振幅影响 | 相位影响 |
|---------|---------|---------|
| 站立 | 小幅波动（呼吸） | 缓慢变化 |
| 行走 | 周期性波动（~2Hz） | 周期性相位变化 |
| 跌倒 | 快速变化后稳定 | 大幅跳变后稳定 |
| 多人 | 叠加干扰 | 复杂干涉模式 |

### 8.3 生成模型局限性

本模块使用统计模型生成 CSI 数据，与真实 CSI 的差异：

1. **简化多径模型**: 未考虑墙壁反射、散射等复杂多径效应
2. **固定天线配置**: 未考虑天线方向图和极化
3. **均匀噪声**: 使用高斯噪声，实际噪声可能非平稳
4. **独立子载波**: 未考虑子载波间的频率相关性

---

## 九、总结

`csi_data.py` 是 WiFi-DensePose 项目测试基础设施的关键组件，提供了灵活且可扩展的 CSI 数据生成能力。该模块设计良好，支持多种测试场景（单人/多人、不同活动、噪声/硬件仿真），但存在以下需要关注的问题：

1. **状态管理**: 使用动态属性检查（`hasattr`）不够健壮
2. **物理模型**: 统计模型简化，与真实 CSI 存在差距
3. **扩展性**: 活动类型和人数限制较严格

建议在使用中注意这些限制，并考虑长期优化方向，特别是引入更物理真实的 CSI 生成模型。
