# csi_data.py 深度研究文档

## 文件信息
- **路径**: `v1/tests/fixtures/csi_data.py`
- **大小**: 18,475 bytes
- **类型**: Python 测试夹具模块
- **所属模块**: WiFi-DensePose v1 测试基础设施

---

## 1. 场景与职责

### 1.1 核心定位
`csi_data.py` 是 WiFi-DensePose 项目的**CSI（Channel State Information）测试数据生成引擎**，专门用于生成逼真的 WiFi CSI 数据样本，支持姿态估计流水线的测试。该模块是测试基础设施的关键组成部分，为单元测试、集成测试和验证脚本提供可控的、可重复的测试数据。

### 1.2 使用场景

| 场景类型 | 具体用途 |
|---------|---------|
| **单元测试** | 为 CSI 处理器、相位消毒器等组件提供输入数据 |
| **集成测试** | 模拟完整的 CSI 数据流，测试端到端流水线 |
| **验证脚本** | 为 `verify.py` 提供参考信号生成能力 |
| **性能测试** | 生成大规模数据集测试处理性能 |
| **算法开发** | 生成特定场景数据（跌倒检测、多人场景）用于算法调优 |

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────────────┐
│                         测试数据层                                   │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                     csi_data.py (本模块)                      │   │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐  │   │
│  │  │ CSIDataGenerator │  │ 场景生成函数    │  │ 验证工具函数  │  │   │
│  │  │  (核心生成器)    │  │ (跌倒/多人等)   │  │ (validate_*) │  │   │
│  │  └────────┬────────┘  └────────┬────────┘  └──────┬───────┘  │   │
│  │           │                    │                  │          │   │
│  │           └────────────────────┴──────────────────┘          │   │
│  │                              │                               │   │
│  └──────────────────────────────┼───────────────────────────────┘   │
│                                 │                                    │
│  ┌──────────────────────────────┼───────────────────────────────┐   │
│  │                      消费者层                                 │   │
│  │  ┌──────────────┐  ┌─────────┴──────┐  ┌──────────────────┐  │   │
│  │  │ api_client.py │  │ test_csi_*.py  │  │ verify.py        │  │   │
│  │  │ (测试夹具)    │  │ (CSI 测试)      │  │ (验证脚本)        │  │   │
│  │  └──────────────┘  └────────────────┘  └──────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.4 CSI 数据在系统中的作用

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   路由器      │────▶│ CSI 提取器    │────▶│ CSI 处理器    │────▶│ 姿态估计模型  │
│ (真实/模拟)   │     │  (硬件接口)   │     │ (信号处理)    │     │ (DensePose)  │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  csi_data.py     │
                    │ (测试数据生成)    │
                    └──────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能清单

| 功能类别 | 功能点 | 目的说明 |
|---------|-------|---------|
| **数据生成器** | `CSIDataGenerator` | 核心类，生成各种场景的 CSI 数据 |
| **场景生成** | `generate_fall_detection_sequence()` | 生成跌倒检测时间序列 |
| **场景生成** | `generate_multi_person_scenario()` | 生成多人进入场景序列 |
| **场景生成** | `generate_noisy_environment_data()` | 生成不同噪声级别数据 |
| **场景生成** | `generate_hardware_test_data()` | 生成带硬件伪影的数据 |
| **验证工具** | `validate_csi_sample()` | 验证 CSI 样本结构 |
| **特征提取** | `extract_features_from_csi()` | 提取 CSI 统计特征 |

### 2.2 CSIDataGenerator 详细功能

```python
class CSIDataGenerator:
    # 配置参数
    - frequency: 5.8e9 Hz (5.8 GHz WiFi)
    - bandwidth: 80e6 Hz (80 MHz)
    - num_antennas: 4
    - num_subcarriers: 64
    - sample_rate: 1000 Hz
    - noise_level: 0.1
    
    # 生成方法
    - generate_empty_room_sample()      # 空房间基线
    - generate_single_person_sample()   # 单人活动 (standing/walking/sitting/fallen)
    - generate_multi_person_sample()    # 多人场景 (2-4人)
    - generate_time_series()            # 时间序列生成
    - add_noise()                       # 添加噪声
    - simulate_hardware_artifacts()     # 模拟硬件伪影
```

### 2.3 预定义场景模式

#### 2.3.1 空房间模式
```python
empty_room_pattern = {
    "amplitude_mean": 0.3,      # 低幅度
    "amplitude_std": 0.05,      # 低方差
    "phase_variance": 0.1,      # 低相位变化
    "temporal_stability": 0.95   # 高时间稳定性
}
```

#### 2.3.2 单人活动模式

| 活动 | 幅度均值 | 幅度方差 | 相位方差 | 时间稳定性 | 运动频率 |
|-----|---------|---------|---------|-----------|---------|
| standing | 0.5 | 0.08 | 0.2 | 0.85 | 0.1 Hz |
| walking | 0.6 | 0.15 | 0.4 | 0.6 | 2.0 Hz |
| sitting | 0.4 | 0.06 | 0.15 | 0.9 | 0.05 Hz |
| fallen | 0.35 | 0.04 | 0.08 | 0.95 | 0.02 Hz |

#### 2.3.3 多人模式
```python
multi_person_patterns = {
    2: {"amplitude_multiplier": 1.4, "phase_complexity": 1.6},
    3: {"amplitude_multiplier": 1.7, "phase_complexity": 2.1},
    4: {"amplitude_multiplier": 2.0, "phase_complexity": 2.8}
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 样本结构
```python
{
    "timestamp": "2026-04-05T08:30:00.000000",  # ISO 格式时间戳
    "router_id": "router_001",                  # 路由器标识
    "amplitude": [[...], [...], [...], [...]],  # (num_antennas, num_subcarriers)
    "phase": [[...], [...], [...], [...]],      # (num_antennas, num_subcarriers)
    "frequency": 5800000000.0,                  # 5.8 GHz
    "bandwidth": 80000000.0,                    # 80 MHz
    "num_antennas": 4,
    "num_subcarriers": 64,
    "sample_rate": 1000,
    "scenario": "single_person_walking",        # 场景标签
    "signal_quality": 0.85,                     # 信号质量 0-1
    "activity": "walking"                       # 活动标签 (可选)
}
```

#### 3.1.2 特征提取输出
```python
{
    "amplitude_mean": float,           # 幅度均值
    "amplitude_std": float,            # 幅度标准差
    "amplitude_max": float,            # 幅度最大值
    "amplitude_min": float,            # 幅度最小值
    "phase_variance": float,           # 相位方差
    "phase_range": float,              # 相位范围
    "signal_energy": float,            # 信号能量
    "phase_coherence": float,          # 相位相干性
    "spatial_correlation": float,      # 空间相关性
    "frequency_diversity": float       # 频率分集
}
```

### 3.2 核心算法实现

#### 3.2.1 幅度生成算法
```python
def generate_single_person_sample(self, activity: str, timestamp: datetime):
    pattern = self.single_person_patterns[activity]
    
    # 1. 生成基础幅度（正态分布）
    amplitude = np.random.normal(
        pattern["amplitude_mean"],
        pattern["amplitude_std"],
        (self.num_antennas, self.num_subcarriers)
    )
    
    # 2. 添加运动调制（正弦波）
    movement_freq = pattern["movement_frequency"]
    time_factor = timestamp.timestamp()
    movement_modulation = 0.1 * np.sin(2 * np.pi * movement_freq * time_factor)
    amplitude += movement_modulation
    
    # 3. 裁剪到有效范围
    amplitude = np.clip(amplitude, 0, 1)
    
    # 4. 添加时间相关性（指数平滑）
    if hasattr(self, f'_last_{activity}_sample'):
        stability = pattern["temporal_stability"]
        last_sample = getattr(self, f'_last_{activity}_sample')
        amplitude = stability * last_sample["amplitude"] + (1 - stability) * amplitude
```

#### 3.2.2 相位生成算法
```python
# 生成基础相位（均匀分布）
phase_base = np.random.uniform(-np.pi, np.pi, (self.num_antennas, self.num_subcarriers))

# 添加活动特定的相位噪声
phase_variance = pattern["phase_variance"]
phase_noise = np.random.normal(0, phase_variance, (self.num_antennas, self.num_subcarriers))
phase = phase_base + phase_noise

# 相位包裹到 [-π, π]
phase = np.mod(phase + np.pi, 2 * np.pi) - np.pi
```

#### 3.2.3 多人场景合成算法
```python
def generate_multi_person_sample(self, num_persons: int, activities: List[str]):
    # 1. 从空房间基线开始
    amplitude = np.random.normal(empty_room_mean, empty_room_std, ...)
    phase = np.random.uniform(-np.pi, np.pi, ...)
    
    # 2. 叠加每个人的贡献
    for i, activity in enumerate(activities):
        person_pattern = self.single_person_patterns[activity]
        
        # 生成个人贡献（幅度降低 30%）
        person_amplitude = np.random.normal(
            person_pattern["amplitude_mean"] * 0.7,
            person_pattern["amplitude_std"],
            ...
        )
        
        # 空间偏移（不同位置）
        spatial_offset = i * self.num_subcarriers // num_persons
        person_amplitude = np.roll(person_amplitude, spatial_offset, axis=1)
        
        # 叠加到总幅度
        amplitude += person_amplitude
    
    # 3. 应用多人复杂度因子
    pattern = self.multi_person_patterns[num_persons]
    amplitude *= pattern["amplitude_multiplier"]
    phase *= pattern["phase_complexity"]
```

#### 3.2.4 硬件伪影模拟
```python
def simulate_hardware_artifacts(self, sample: Dict[str, Any]):
    # 1. 天线耦合效应（矩阵乘法）
    coupling_matrix = np.random.uniform(0.95, 1.05, (num_antennas, num_antennas))
    amplitude = coupling_matrix @ amplitude
    
    # 2. 频率响应变化（正弦调制）
    freq_response = 1 + 0.1 * np.sin(np.linspace(0, 2*np.pi, num_subcarriers))
    amplitude *= freq_response[np.newaxis, :]
    
    # 3. 相位漂移（线性漂移）
    phase_drift = np.random.uniform(-0.1, 0.1) * np.arange(num_subcarriers)
    phase += phase_drift[np.newaxis, :]
```

### 3.3 时间序列生成

```python
def generate_time_series(self, duration_seconds: int, scenario: str):
    samples = []
    start_time = datetime.utcnow()
    
    # 根据采样率生成样本
    for i in range(duration_seconds * self.sample_rate):
        timestamp = start_time + timedelta(seconds=i / self.sample_rate)
        
        if scenario == "empty_room":
            sample = self.generate_empty_room_sample(timestamp)
        elif scenario.startswith("single_person_"):
            activity = scenario.replace("single_person_", "")
            sample = self.generate_single_person_sample(activity, timestamp)
        elif scenario.startswith("multi_person_"):
            num_persons = int(scenario.split("_")[-1])
            sample = self.generate_multi_person_sample(num_persons, timestamp=timestamp)
        
        samples.append(sample)
    
    return samples
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
csi_data.py
    ├── 导入: numpy, datetime, typing, json, random
    ├── 被 api_client.py 使用:
    │       └── generate_test_csi_data() (内联实现，非直接导入)
    ├── 被 verify.py 使用:
    │       └── 位于: v1/data/proof/verify.py
    │       └── 用途: 生成参考信号进行验证
    ├── 被 pose_service.py 使用:
    │       └── 位于: v1/src/services/pose_service.py
    │       └── 用途: mock_pose_data 模式下的数据生成
    ├── 被 hardware_service.py 使用:
    │       └── 位于: v1/src/services/hardware_service.py
    │       └── 用途: mock_hardware 模式下的数据生成
    └── 被以下测试文件使用:
        ├── v1/tests/unit/test_csi_processor.py
        ├── v1/tests/unit/test_csi_extractor.py
        ├── v1/tests/integration/test_csi_pipeline.py
        └── v1/tests/integration/test_pose_pipeline.py
```

### 4.2 关键代码位置

| 行号范围 | 代码内容 | 说明 |
|---------|---------|------|
| 14-355 | `CSIDataGenerator` 类 | 核心数据生成器 |
| 17-27 | `__init__()` | 初始化默认参数 |
| 32-79 | `_initialize_patterns()` | 预定义场景模式 |
| 81-127 | `generate_empty_room_sample()` | 空房间样本生成 |
| 129-189 | `generate_single_person_sample()` | 单人活动样本 |
| 191-274 | `generate_multi_person_sample()` | 多人场景样本 |
| 276-300 | `generate_time_series()` | 时间序列生成 |
| 302-326 | `add_noise()` | 噪声添加 |
| 328-354 | `simulate_hardware_artifacts()` | 硬件伪影模拟 |
| 358-376 | `generate_fall_detection_sequence()` | 跌倒检测场景 |
| 379-399 | `generate_multi_person_scenario()` | 多人进入场景 |
| 402-418 | `generate_noisy_environment_data()` | 噪声环境数据 |
| 421-434 | `generate_hardware_test_data()` | 硬件测试数据 |
| 438-466 | `validate_csi_sample()` | 样本验证 |
| 469-487 | `extract_features_from_csi()` | 特征提取 |

### 4.3 使用示例

**在 `verify.py` 中的使用**:
```python
# 注意: verify.py 实际使用 generate_reference_signal.py 生成参考信号
# 但设计理念与本模块一致：生成确定性合成数据

# 参考信号生成器配置
SIGNAL_CONFIG = {
    "frequency_hz": 5.21e9,
    "bandwidth_hz": 17.5e6,
    "num_subcarriers": 56,
    "num_antennas": 3,
    "sampling_rate_hz": 100,
}
```

**在 `test_csi_processor.py` 中的使用**:
```python
import numpy as np
from src.core.csi_processor import CSIProcessor

def make_csi_data(amplitude=None, phase=None, n_ant=3, n_sub=56):
    """Build a CSIData test fixture."""
    if amplitude is None:
        amplitude = np.random.uniform(0.1, 2.0, (n_ant, n_sub))
    if phase is None:
        phase = np.random.uniform(-np.pi, np.pi, (n_ant, n_sub))
    return CSIData(...)
```

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 包名 | 用途 | 版本要求 |
|-----|------|---------|
| `numpy` | 数值计算、随机数生成、矩阵操作 | ^1.24.0 |
| `json` | 数据序列化（标准库） | - |
| `random` | 随机选择（标准库） | - |

### 5.2 项目内部依赖

```python
# 无直接项目内部依赖
# 本模块为纯测试数据生成器，不依赖业务逻辑代码
```

### 5.3 被调用方（消费者）

| 消费者 | 使用方式 | 导入路径 |
|-------|---------|---------|
| `api_client.py` | `generate_test_csi_data()` | 内联实现，非导入 |
| `verify.py` | 参考信号生成 | `v1/data/proof/verify.py` |
| `pose_service.py` | mock 数据生成 | `v1/src/services/pose_service.py` |
| `hardware_service.py` | mock 数据生成 | `v1/src/services/hardware_service.py` |
| `test_csi_processor.py` | 测试数据 | `v1/tests/unit/test_csi_processor.py` |
| `test_csi_pipeline.py` | 集成测试 | `v1/tests/integration/test_csi_pipeline.py` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体风险 | 影响等级 |
|---------|---------|---------|
| **随机性控制** | 未设置 numpy 随机种子，测试结果不可完全复现 | 🔴 高 |
| **物理准确性** | 生成的 CSI 数据基于统计模型，非真实物理传播 | 🟡 中 - 测试用途可接受 |
| **内存占用** | `generate_time_series()` 生成大量样本时内存消耗大 | 🟡 中 |
| **时间相关性** | 简单指数平滑可能不足以模拟真实 CSI 时间动态 | 🟡 中 |
| **多人干扰** | 多人场景使用简单叠加，未考虑真实多径干扰 | 🟢 低 - 测试用途 |

### 6.2 边界条件

```python
# 1. 人数限制
- 多人场景仅支持 2-4 人
- 超出范围抛出 ValueError

# 2. 活动类型限制
- 单人活动仅支持: standing, walking, sitting, fallen
- 未知活动抛出 ValueError

# 3. 数据范围约束
- 幅度: [0, 1] 通过 np.clip 强制
- 相位: [-π, π] 通过 np.mod 包裹

# 4. 时间分辨率
- 固定 1000 Hz 采样率
- 不支持动态采样率调整
```

### 6.3 改进建议

#### 6.3.1 立即修复
```python
# 1. 添加随机种子控制
class CSIDataGenerator:
    def __init__(self, ..., seed: Optional[int] = None):
        if seed is not None:
            np.random.seed(seed)
            random.seed(seed)

# 2. 添加生成器状态保存/恢复
def save_state(self) -> Dict[str, Any]:
    return {
        "numpy_state": np.random.get_state(),
        "random_state": random.getstate(),
        "last_samples": {k: v for k, v in self.__dict__.items() if k.startswith('_last_')}
    }

def restore_state(self, state: Dict[str, Any]):
    np.random.set_state(state["numpy_state"])
    random.setstate(state["random_state"])
    for k, v in state["last_samples"].items():
        setattr(self, k, v)
```

#### 6.3.2 功能增强

| 优先级 | 改进项 | 说明 |
|-------|-------|------|
| P1 | 物理传播模型 | 添加基于射线追踪的简单传播模型 |
| P2 | 动态采样率 | 支持可变采样率生成 |
| P3 | 流式生成器 | 实现 `generate_stream()` 支持大时间序列的迭代生成 |
| P4 | 真实数据拟合 | 从真实 CSI 捕获中学习统计参数 |
| P5 | 更多活动类型 | 添加 running, bending, waving 等活动 |
| P6 | 环境干扰 | 添加微波炉、蓝牙等干扰源模拟 |

#### 6.3.3 架构优化

```python
# 建议添加场景配置类
from dataclasses import dataclass

@dataclass
class ScenarioConfig:
    name: str
    duration_seconds: float
    activities: List[Tuple[str, float]]  # (activity, probability)
    num_persons_range: Tuple[int, int]
    noise_level_range: Tuple[float, float]

# 预定义场景
FALL_DETECTION_SCENARIO = ScenarioConfig(
    name="fall_detection",
    duration_seconds=12,
    activities=[("standing", 0.4), (walking", 0.3), ("fallen", 0.3)],
    num_persons_range=(1, 1),
    noise_level_range=(0.05, 0.15)
)
```

### 6.4 测试覆盖建议

当前模块本身缺乏单元测试，建议添加:

```python
# tests/unit/test_csi_data_generator.py
class TestCSIDataGenerator:
    def test_reproducibility_with_seed(self):
        """相同种子应产生相同序列"""
        gen1 = CSIDataGenerator(seed=42)
        gen2 = CSIDataGenerator(seed=42)
        
        sample1 = gen1.generate_single_person_sample("standing")
        sample2 = gen2.generate_single_person_sample("standing")
        
        np.testing.assert_array_equal(sample1["amplitude"], sample2["amplitude"])
    
    def test_temporal_correlation(self):
        """连续样本应具有时间相关性"""
        gen = CSIDataGenerator(seed=42)
        
        samples = []
        for i in range(10):
            sample = gen.generate_single_person_sample("standing")
            samples.append(np.array(sample["amplitude"]))
        
        # 计算相邻样本的相关系数
        correlations = [np.corrcoef(samples[i].flatten(), samples[i+1].flatten())[0,1] 
                       for i in range(9)]
        
        # 相关系数应显著为正
        assert np.mean(correlations) > 0.5
    
    def test_multi_person_amplitude_scaling(self):
        """多人场景幅度应随人数增加"""
        gen = CSIDataGenerator(seed=42)
        
        single = gen.generate_single_person_sample("standing")
        multi2 = gen.generate_multi_person_sample(2, ["standing", "standing"])
        
        single_amp = np.mean(single["amplitude"])
        multi_amp = np.mean(multi2["amplitude"])
        
        assert multi_amp > single_amp
```

---

## 7. 附录

### 7.1 CSI 数据格式规范

**幅度矩阵**: `shape = (num_antennas, num_subcarriers)`
- 值范围: [0, 1]
- 物理意义: 每个子载波在每个天线上的信号强度

**相位矩阵**: `shape = (num_antennas, num_subcarriers)`
- 值范围: [-π, π]
- 物理意义: 每个子载波在每个天线上的信号相位

### 7.2 与 802.11 标准的对应关系

| 参数 | 默认值 | 802.11 标准 |
|-----|-------|------------|
| frequency | 5.8 GHz | 802.11ac/n (UNII-3 频段) |
| bandwidth | 80 MHz | 802.11ac VHT80 |
| num_subcarriers | 64 | 包含导频和数据子载波 |
| sample_rate | 1000 Hz | 取决于驱动和固件 |

### 7.3 相关文档
- `v1/docs/hardware/csi-format.md` (假设存在)
- `v1/docs/testing/test-data-guidelines.md` (假设存在)
- `v1/data/proof/README.md` - 验证脚本说明

### 7.4 研究时间戳
- 研究日期: 2026-04-05
- 代码版本: 基于当前工作目录 HEAD
