# v1/src/testing/mock_csi_generator.py 深度研究文档

## 场景与职责

`MockCSIGenerator` 是 WiFi-DensePose 项目中用于生成合成信道状态信息 (Channel State Information, CSI) 数据的测试工具类。该类专门用于开发和测试环境，模拟真实的 WiFi CSI 数据特征，包括多径效应、人体运动特征和噪声特性。

### 核心职责
1. **合成 CSI 数据生成**: 生成复数值 CSI 矩阵，模拟真实 WiFi 信道特性
2. **人体运动模拟**: 通过正弦波模拟人体运动对 CSI 信号的影响
3. **时序一致性**: 维护内部相位状态，确保连续帧之间的时间相干性
4. **开发环境支持**: 在无硬件环境下支持系统开发和 API 测试

---

## 功能点目的

### 1. MockCSI 数据生成 (`generate()`)

生成三维复数数组，形状为 `(num_antennas, num_subcarriers, num_samples)`，模拟：
- **天线间幅度变化**: 不同天线接收信号的幅度差异
- **子载波频率响应**: OFDM 子载波间的相位和幅度变化
- **人体运动签名**: 模拟人体移动引起的信号波动
- **高斯噪声**: 模拟真实信道中的加性噪声

### 2. 配置管理 (`configure()`)

支持运行时动态调整生成参数：
- 采样率调整
- 噪声水平控制
- 子载波和天线数量修改
- 运动频率和幅度调整

### 3. 模拟硬件信息 (`get_router_info()`)

返回模拟的路由器硬件信息字典，用于测试状态查询接口。

### 4. 安全警告机制 (`show_banner()`)

首次生成数据时显示警告横幅，提醒用户当前使用合成数据。

---

## 具体技术实现

### 核心数据结构

```python
# CSI 数据数组形状: (num_antennas, num_subcarriers, num_samples)
csi_data = np.zeros(
    (self.num_antennas, self.num_subcarriers, self.num_samples),
    dtype=complex,
)
```

### 信号生成算法

#### 1. 基础幅度计算
```python
amplitude = (
    self._amplitude_base
    * (1 + 0.2 * np.sin(2 * np.pi * subcarrier / self.num_subcarriers))  # 子载波变化
    * (1 + 0.1 * antenna)  # 天线间差异
)
```

#### 2. 相位计算
```python
phase_offset = (
    self._phase  # 时序相位 (随时间递增)
    + 2 * np.pi * subcarrier / self.num_subcarriers  # 子载波相位
    + np.pi * antenna / self.num_antennas  # 天线间相位差
)
```

#### 3. 人体运动模拟
```python
movement = self.movement_amplitude * np.sin(
    2 * np.pi * self.movement_freq * time_axis
)
signal_amplitude = amplitude * (1 + movement)
signal_phase = phase_offset + movement * 0.5
```

#### 4. 复高斯噪声
```python
noise = np.random.normal(0, self.noise_level, self.num_samples) + \
        1j * np.random.normal(0, self.noise_level, self.num_samples)
```

### 时序相干性维护

```python
def generate(self) -> np.ndarray:
    self._phase += self._frequency  # 每次生成递增相位
    # ... 信号生成
```

### 默认参数配置

| 参数 | 默认值 | 说明 |
|-----|-------|------|
| `num_subcarriers` | 64 | OFDM 子载波数量 |
| `num_antennas` | 4 | 天线元素数量 |
| `num_samples` | 100 | 每帧时间样本数 |
| `noise_level` | 0.1 | 高斯噪声标准差 |
| `movement_freq` | 0.5 Hz | 模拟人体运动频率 |
| `movement_amplitude` | 0.3 | 运动引起的信号变化幅度 |

---

## 关键代码路径与文件引用

### 类定义位置

```
v1/src/testing/mock_csi_generator.py:30-178
```

### 调用方依赖

| 调用模块 | 调用位置 | 使用场景 |
|---------|---------|---------|
| `src/core/router_interface.py` | 第 67-68 行 | `mock_mode=True` 时初始化 |
| `src/core/router_interface.py` | 第 142-150 行 | `_generate_mock_csi_data()` 委托调用 |
| `src/core/router_interface.py` | 第 221-224 行 | `get_router_info()` 委托调用 |
| `src/core/router_interface.py` | 第 250-253 行 | `configure_csi_collection()` 委托调用 |

### 调用流程

```
RouterInterface(mock_mode=True)
├── __init__()
│   └── _initialize_mock_generator()
│       └── from src.testing.mock_csi_generator import MockCSIGenerator
│       └── MockCSIGenerator()  # 实例化
│       └── show_banner()  # 显示警告
│
├── get_csi_data()
│   └── _generate_mock_csi_data()
│       └── MockCSIGenerator.generate()  # 生成合成数据
│
├── get_router_info()
│   └── MockCSIGenerator.get_router_info()  # 返回模拟硬件信息
│
└── configure_csi_collection(config)
    └── MockCSIGenerator.configure(config)  # 更新参数
```

---

## 依赖与外部交互

### 外部依赖

| 依赖包 | 用途 |
|-------|------|
| `numpy` | 数组操作、数学计算、随机数生成 |
| `logging` | 警告横幅日志输出 |
| `typing` | 类型注解支持 |

### 内部依赖

无直接内部依赖，为底层测试工具模块。

### 配置交互

通过 `configure()` 方法接收以下配置参数：

```python
{
    "sampling_rate": int,      # 调整内部频率
    "noise_level": float,      # 噪声标准差
    "num_subcarriers": int,    # 子载波数量
    "num_antennas": int,       # 天线数量
    "movement_freq": float,    # 运动频率
    "movement_amplitude": float,  # 运动幅度
}
```

---

## 风险、边界与改进建议

### 风险识别

1. **随机数状态污染**
   - 风险等级: 中
   - 描述: 使用 `np.random` 全局随机状态，可能影响其他依赖随机性的测试
   - 代码位置: 第 126-128 行
   - 缓解建议: 使用 `np.random.default_rng()` 创建独立随机数生成器

2. **相位溢出**
   - 风险等级: 低
   - 描述: `_phase` 随时间无限递增，理论上可能导致浮点数精度问题
   - 代码位置: 第 92 行
   - 缓解建议: 对 `_phase` 取模 `2π` 保持有界

3. **物理真实性局限**
   - 风险等级: 中
   - 描述: 简化的正弦运动模型无法准确反映真实人体运动的复杂性
   - 影响: 基于 mock 数据训练的模型可能在真实数据上表现不佳

### 边界条件

| 边界 | 说明 | 当前处理 |
|-----|------|---------|
| 最小子载波数 | 1 | 未验证，可能导致除零 |
| 最小时样本数 | 1 | 未验证，time_axis 可能退化 |
| 噪声水平 | 负值 | 未验证，可能产生非预期行为 |
| 相位累积 | 长时间运行 | 无限增长，未做回绕处理 |

### 改进建议

1. **独立随机数生成器**
   ```python
   def __init__(self, ...):
       self._rng = np.random.default_rng(seed)
       
   def generate(self):
       noise = self._rng.normal(0, self.noise_level, self.num_samples) + \
               1j * self._rng.normal(0, self.noise_level, self.num_samples)
   ```

2. **参数验证**
   ```python
   def __init__(self, num_subcarriers: int = 64, ...):
       if num_subcarriers < 1:
           raise ValueError("num_subcarriers must be >= 1")
       if noise_level < 0:
           raise ValueError("noise_level must be non-negative")
       # ...
   ```

3. **相位回绕**
   ```python
   def generate(self):
       self._phase = (self._phase + self._frequency) % (2 * np.pi)
       # ...
   ```

4. **更真实的运动模型**
   - 考虑引入多频率分量模拟更复杂的人体运动
   - 添加随机游走成分模拟运动的不规则性
   - 参考真实 CSI 数据集统计特征校准参数

5. **性能优化**
   - 当前使用嵌套循环生成数据，可考虑向量化优化
   ```python
   # 当前: 双重循环 O(n*m)
   for antenna in range(self.num_antennas):
       for subcarrier in range(self.num_subcarriers):
           # ...
   
   # 优化: 向量化操作
   antennas = np.arange(self.num_antennas).reshape(-1, 1, 1)
   subcarriers = np.arange(self.num_subcarriers).reshape(1, -1, 1)
   # 广播运算
   ```

---

## 文件元信息

- **文件路径**: `/home/sansha/Github/RuView/v1/src/testing/mock_csi_generator.py`
- **文件大小**: 6,577 bytes
- **行数**: 178 行
- **核心类**: `MockCSIGenerator`
- **关键方法**: `generate()`, `configure()`, `get_router_info()`, `show_banner()`
- **研究文档版本**: 1.0
