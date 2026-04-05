# v1/src/testing/mock_csi_generator.py 深度研究文档

## 场景与职责

`MockCSIGenerator` 是 WiFi-DensePose 项目中用于生成合成信道状态信息（Channel State Information, CSI）数据的核心测试工具类。该类专门用于开发和测试环境，模拟真实的 WiFi CSI 数据特征。

### 核心职责

1. **合成 CSI 数据生成**：生成复杂数值的 CSI 矩阵，模拟真实 WiFi 信道特性
2. **人体运动特征模拟**：通过正弦波模拟人体运动对 CSI 信号的影响
3. **噪声建模**：添加高斯噪声模拟真实环境的信号干扰
4. **时序一致性维护**：通过内部相位状态保持连续帧之间的时序连贯性

### 使用场景

| 场景 | 说明 | 典型调用方 |
|------|------|------------|
| 无硬件开发 | 开发者没有 WiFi 路由器硬件时，使用 Mock 数据开发 CSI 处理逻辑 | `RouterInterface` |
| 算法验证 | 验证 CSI 处理算法（如人体检测、运动识别）的正确性 | 单元测试 |
| API 测试 | 测试 REST API 或 WebSocket 数据流接口 | 集成测试 |
| 演示环境 | 产品演示时无需真实硬件即可展示功能 | 演示系统 |

---

## 功能点目的

### 1. MockCSIGenerator 类

#### 初始化参数 (`__init__`)

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `num_subcarriers` | int | 64 | OFDM 子载波数量，影响频率分辨率 |
| `num_antennas` | int | 4 | 天线元素数量，影响空间分辨率 |
| `num_samples` | int | 100 | 每帧的时间采样点数 |
| `noise_level` | float | 0.1 | 高斯噪声标准差，控制信噪比 |
| `movement_freq` | float | 0.5 | 模拟人体运动频率（Hz）|
| `movement_amplitude` | float | 0.3 | 运动引起的 CSI 变化幅度 |

**目的**：提供灵活的配置接口，允许模拟不同硬件配置和环境条件。

#### 数据生成 (`generate`)

**目的**：生成单帧合成 CSI 数据，包含以下物理特征：
- **子载波频率响应**：不同子载波上的幅度/相位变化
- **天线阵列响应**：不同天线元素的空间相位差
- **人体运动调制**：模拟人体移动对信号的时变影响
- **加性噪声**：模拟环境噪声和硬件噪声

#### 参数配置 (`configure`)

**目的**：运行时动态调整生成器参数，支持：
- 采样率调整
- 噪声水平修改
- 子载波/天线数量变更
- 运动特征调整

#### 硬件信息 (`get_router_info`)

**目的**：返回模拟的路由器硬件信息，用于：
- API 响应格式一致性测试
- 前端 UI 硬件信息显示测试
- 配置验证逻辑测试

### 2. 警告横幅 (MOCK_MODE_BANNER)

**目的**：
- 在日志中明确标识当前使用合成数据
- 提醒开发者/用户这不是真实 WiFi 信号
- 引导用户查看硬件配置文档

---

## 具体技术实现

### 关键流程

#### CSI 数据生成流程

```
generate() 调用
    │
    ├──▶ 显示警告横幅（首次调用）
    │
    ├──▶ 更新内部相位状态
    │       self._phase += self._frequency
    │
    ├──▶ 初始化输出数组
    │       shape: (num_antennas, num_subcarriers, num_samples)
    │       dtype: complex
    │
    ├──▶ 嵌套循环生成数据
    │       for antenna in range(num_antennas):
    │           for subcarrier in range(num_subcarriers):
    │               ├──▶ 计算基础幅度
    │               │       amplitude = base * (1 + 0.2*sin(subcarrier)) * (1 + 0.1*antenna)
    │               │
    │               ├──▶ 计算相位偏移
    │               │       phase = _phase + 2π*subcarrier/num_subcarriers + π*antenna/num_antennas
    │               │
    │               ├──▶ 添加运动调制
    │               │       movement = amplitude * sin(2π * movement_freq * time)
    │               │
    │               └──▶ 添加复高斯噪声
    │                       noise = N(0, noise_level) + j*N(0, noise_level)
    │
    └──▶ 返回 CSI 数据数组
```

### 数据结构

#### 输出数组结构

```python
np.ndarray[
    shape=(num_antennas, num_subcarriers, num_samples),
    dtype=complex
]
```

**维度说明**：
- **维度 0 (antennas)**：空间维度，不同天线接收的信号
- **维度 1 (subcarriers)**：频率维度，OFDM 各子载波上的信道响应
- **维度 2 (samples)**：时间维度，连续采样点

#### 内部状态

```python
{
    "_phase": float,           # 当前相位状态，用于时序连贯性
    "_frequency": float,       # 相位递增频率
    "_amplitude_base": float,  # 基础幅度
    "_banner_shown": bool      # 横幅显示状态（避免重复）
}
```

### 物理模型

#### 信号模型

生成的 CSI 信号遵循以下数学模型：

```
H(a, s, t) = A(a, s) * (1 + M(t)) * exp(j * Φ(a, s, t)) + N(t)

其中：
- A(a, s) = base * (1 + 0.2*sin(2π*s/S)) * (1 + 0.1*a)  # 幅度
- Φ(a, s, t) = phase + 2π*s/S + π*a/A + 0.5*M(t)        # 相位
- M(t) = movement_amplitude * sin(2π*movement_freq*t)   # 运动调制
- N(t) = N(0, noise_level) + j*N(0, noise_level)        # 复高斯噪声
- a: 天线索引, s: 子载波索引, t: 时间索引
- S: 子载波总数, A: 天线总数
```

---

## 关键代码路径与文件引用

### 内部代码路径

| 方法 | 行号范围 | 功能 |
|------|----------|------|
| `__init__` | 43-74 | 初始化生成器参数和内部状态 |
| `show_banner` | 76-80 | 显示 Mock 模式警告 |
| `generate` | 82-134 | 核心数据生成逻辑 |
| `configure` | 136-159 | 运行时参数配置 |
| `get_router_info` | 161-178 | 返回模拟硬件信息 |

### 外部调用方

#### 主要调用方：`src/core/router_interface.py`

```python
# 行 67-68: Mock 生成器初始化
def _initialize_mock_generator(self):
    from src.testing.mock_csi_generator import MockCSIGenerator
    self._mock_csi_generator = MockCSIGenerator()
    self._mock_csi_generator.show_banner()

# 行 148-150: 生成 Mock CSI 数据
def _generate_mock_csi_data(self) -> np.ndarray:
    if self._mock_csi_generator is None:
        self._initialize_mock_generator()
    return self._mock_csi_generator.generate()

# 行 221-224: 获取路由器信息
async def get_router_info(self) -> Dict[str, Any]:
    if self.mock_mode:
        if self._mock_csi_generator is None:
            self._initialize_mock_generator()
        return self._mock_csi_generator.get_router_info()

# 行 250-253: 配置 CSI 采集
async def configure_csi_collection(self, config: Dict[str, Any]) -> bool:
    if self.mock_mode:
        if self._mock_csi_generator is None:
            self._initialize_mock_generator()
        self._mock_csi_generator.configure(config)
```

### 调用时序图

```
RouterInterface.__init__(mock_mode=True)
    │
    ├──▶ _initialize_mock_generator()
    │       │
    │       ├──▶ MockCSIGenerator.__init__()
    │       │       └── 初始化参数和状态
    │       │
    │       └──▶ MockCSIGenerator.show_banner()
    │               └── 记录警告日志
    │
    ▼
RouterInterface.get_csi_data()
    │
    ├──▶ _generate_mock_csi_data()
    │       │
    │       └──▶ MockCSIGenerator.generate()
    │               ├──▶ 更新 _phase
    │               ├──▶ 嵌套循环计算
    │               └──▶ 返回 np.ndarray
    │
    ▼
返回 CSI 数据给调用方
```

---

## 依赖与外部交互

### 依赖库

| 库 | 用途 | 版本要求 |
|----|------|----------|
| `numpy` | 数值计算、数组操作、复数运算 | >=1.20 |
| `logging` | 警告横幅日志输出 | 标准库 |
| `typing` | 类型提示（Dict, Any, Optional）| 标准库 |

### 配置关联

通过 `RouterInterface` 间接关联配置：

| 配置项 | 来源 | 影响 |
|--------|------|------|
| `mock_hardware` | `settings.py:146` | 控制是否实例化 MockCSIGenerator |
| `csi_sampling_rate` | `settings.py:84` | 通过 `configure()` 影响生成器频率 |
| `csi_noise_threshold` | `settings.py:87` | 通过 `configure()` 影响噪声水平 |

### 外部交互

```
MockCSIGenerator
    │
    ├──▶ numpy (数组操作、随机数生成、数学函数)
    │       ├── np.zeros() - 初始化输出数组
    │       ├── np.linspace() - 生成时间轴
    │       ├── np.sin() - 信号调制
    │       ├── np.exp() - 复指数转换
    │       └── np.random.normal() - 噪声生成
    │
    └──▶ logging (日志记录)
            └── logger.warning() - 显示 Mock 横幅
```

---

## 风险、边界与改进建议

### 当前风险

1. **随机数种子未固定**
   - 问题：每次运行生成不同的数据，不利于回归测试
   - 影响：单元测试结果不可重复
   - 建议：添加可选的 `random_seed` 参数

2. **无数据验证**
   - 问题：不验证输出数据的物理合理性
   - 影响：可能生成异常值导致下游处理失败
   - 建议：添加数值范围检查

3. **性能瓶颈**
   - 问题：嵌套循环实现，大数据量时效率低
   - 影响：高采样率场景下生成延迟大
   - 建议：使用 NumPy 向量化操作替代循环

### 边界条件

| 边界 | 当前行为 | 潜在问题 |
|------|----------|----------|
| `num_subcarriers=0` | 数组形状为 0，循环不执行 | 返回空数组，可能导致除零错误 |
| `num_antennas=0` | 同上 | 同上 |
| `num_samples=0` | 返回形状为 (A, S, 0) 的数组 | 下游处理可能异常 |
| `noise_level < 0` | 噪声标准差为负，行为未定义 | 应添加参数验证 |
| `movement_freq=0` | 运动调制为常数 | 合理，但可能非预期 |

### 改进建议

1. **添加参数验证**
   ```python
   def __init__(self, ...):
       if num_subcarriers <= 0 or num_antennas <= 0 or num_samples <= 0:
           raise ValueError("Dimensions must be positive")
       if noise_level < 0:
           raise ValueError("Noise level must be non-negative")
       # ...
   ```

2. **向量化优化**
   当前嵌套循环可优化为向量化操作：
   ```python
   def generate(self) -> np.ndarray:
       self.show_banner()
       self._phase += self._frequency
       
       # 向量化生成网格
       antennas = np.arange(self.num_antennas)
       subcarriers = np.arange(self.num_subcarriers)
       time_axis = np.linspace(0, 1, self.num_samples)
       
       # 广播计算
       amplitude = self._amplitude_base * (
           1 + 0.2 * np.sin(2 * np.pi * subcarriers[None, :, None] / self.num_subcarriers)
       ) * (1 + 0.1 * antennas[:, None, None])
       
       # ... 类似向量化其他计算
   ```

3. **添加随机种子支持**
   ```python
   def __init__(self, ..., random_seed: Optional[int] = None):
       if random_seed is not None:
           np.random.seed(random_seed)
       # ...
   ```

4. **数据验证方法**
   ```python
   def validate_output(self, data: np.ndarray) -> bool:
       """验证生成的 CSI 数据是否合理。"""
       if not np.isfinite(data).all():
           return False
       if np.abs(data).max() > 1e6:  # 异常大值
           return False
       return True
   ```

5. **添加统计信息接口**
   ```python
   def get_generation_stats(self) -> Dict[str, Any]:
       """返回生成统计信息，用于调试。"""
       return {
           "frames_generated": self._frame_count,
           "current_phase": self._phase,
           "config": {
               "num_subcarriers": self.num_subcarriers,
               "num_antennas": self.num_antennas,
               # ...
           }
       }
   ```

---

## 附录：代码示例

### 基础使用示例

```python
from src.testing import MockCSIGenerator

# 创建生成器
generator = MockCSIGenerator(
    num_subcarriers=64,
    num_antennas=4,
    num_samples=100,
    noise_level=0.1,
    movement_freq=0.5,
    movement_amplitude=0.3
)

# 生成一帧 CSI 数据
csi_data = generator.generate()
print(f"CSI shape: {csi_data.shape}")  # (4, 64, 100)
print(f"CSI dtype: {csi_data.dtype}")  # complex128

# 动态调整参数
generator.configure({
    "noise_level": 0.05,
    "movement_freq": 1.0
})

# 获取硬件信息
info = generator.get_router_info()
print(info["model"])  # "Mock Router"
```

### 批量生成示例

```python
# 生成 10 帧连续 CSI 数据
frames = [generator.generate() for _ in range(10)]

# 验证时序连贯性（相位连续性）
phases = [np.angle(frame[0, 0, :].mean()) for frame in frames]
phase_diffs = np.diff(phases)
print(f"Phase continuity check: {np.std(phase_diffs):.4f}")
```
