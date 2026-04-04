# Research Document: sample_csi_data.json

## Executive Summary

`sample_csi_data.json` 是 WiFi-DensePose 项目中的**合成确定性CSI参考信号**，用于管道验证和可重复性测试。该文件包含 1000 帧数学生成的 CSI（Channel State Information）数据，模拟 3 天线、56 子载波的 WiFi 系统，具有人体呼吸（0.3 Hz）和行走（1.2 Hz）运动调制特征。

---

## 1. 场景与职责

### 1.1 核心定位

| 属性 | 说明 |
|------|------|
| **文件类型** | 合成参考信号数据（非真实WiFi捕获） |
| **主要用途** | CSI处理管道的确定性验证 |
| **数据性质** | 数学生成、完全可复现、无随机性 |
| **验证目标** | 证明管道代码的真实性和一致性 |

### 1.2 使用场景

1. **管道验证（Trust Kill Switch）**
   - 通过 `verify.py` 脚本验证 CSIProcessor 的输出确定性
   - 计算特征提取结果的 SHA-256 哈希值，与预期值比对
   - 证明"代码未被模拟/伪造"是可证伪的声明

2. **CI/CD 测试基准**
   - 作为单元测试和集成测试的输入数据
   - 确保代码修改不会破坏处理管道的数值稳定性

3. **开发调试**
   - 提供已知参数的CSI数据用于算法开发
   - 无需真实硬件即可测试处理流程

### 1.3 关键职责

- **确定性保证**：相同输入始终产生相同输出
- **可验证性**：任何人都可以独立重新生成数据
- **文档化**：完整记录生成参数，支持审计

---

## 2. 功能点目的

### 2.1 数据结构设计

```json
{
  "description": "合成CSI参考信号描述",
  "generator": "generate_reference_signal.py",
  "generator_version": "1.0.0",
  "numpy_seed": 42,
  "num_frames": 1000,
  "num_antennas": 3,
  "num_subcarriers": 56,
  "sampling_rate_hz": 100,
  "frequency_hz": 5210000000.0,
  "bandwidth_hz": 17500000.0,
  "frames": [...]
}
```

### 2.2 单帧数据结构

```json
{
  "frame_index": 0,
  "timestamp_s": 0.0,
  "amplitude": [[3x56 float array]],
  "phase": [[3x56 float array]]
}
```

| 字段 | 类型 | 维度 | 说明 |
|------|------|------|------|
| `frame_index` | int | - | 帧序号 (0-999) |
| `timestamp_s` | float | - | 时间戳（秒），步长 0.01s |
| `amplitude` | float[][] | (3, 56) | 各天线各子载波幅度值 |
| `phase` | float[][] | (3, 56) | 各天线各子载波相位值（弧度） |

### 2.3 合成信号特征

**多径信道模型（5路径室内模型）**：
- 路径延迟：`[0.0, 15.0, 42.0, 78.0, 120.0]` ns
- 路径幅度：`[1.0, 0.6, 0.35, 0.18, 0.08]`（随延迟递减）
- 路径相位偏移：由 numpy seed=42 确定性生成

**人体运动调制**：
- **呼吸信号**：0.3 Hz，调制深度 2%，模拟成人静息呼吸（12-20次/分钟）
- **行走信号**：1.2 Hz，调制深度 8%，模拟典型步态频率（1.0-1.4 Hz）

---

## 3. 具体技术实现

### 3.1 信号生成公式

```
CSI[antenna_a, subcarrier_k] = sum over P paths of:
    A_p * exp(j * (2*pi*f_k*tau_p + phi_p,a))
    * (1 + alpha_breathe * sin(2*pi * 0.3 * t + psi_breathe_a))
    * (1 + alpha_walk * sin(2*pi * 1.2 * t + psi_walk_a))
```

其中：
- `f_k = center_freq + (k - 28) * subcarrier_spacing`：子载波频率
- `tau_p`：路径p的确定性延迟
- `A_p`：路径p的确定性幅度
- `phi_p,a`：路径p天线a的相位偏移
- `alpha_breathe = 0.02`，`alpha_walk = 0.08`：调制深度
- `psi_breathe_a`，`psi_walk_a`：天线特定的相位偏移

### 3.2 生成流程（generate_reference_signal.py）

```python
# Step 1: 生成确定性参数（seed=42）
params = generate_deterministic_parameters()
# - 系统参数：3天线、56子载波、100Hz采样率、10秒时长
# - 多径参数：5路径、延迟、幅度、相位偏移
# - 运动参数：呼吸/行走频率、深度、天线相位偏移

# Step 2: 生成1000帧CSI数据
frames = generate_csi_frames(params)
# - 对每个时间步t，计算复数CSI矩阵
# - 提取幅度(abs)和相位(angle)

# Step 3: 保存数据和元数据
save_data(frames, params, output_dir)
# - sample_csi_data.json: 完整帧数据
# - sample_csi_meta.json: 生成参数文档
```

### 3.3 验证流程（verify.py）

```python
# 配置生产级CSI处理器
PROCESSOR_CONFIG = {
    "sampling_rate": 100,
    "window_size": 56,
    "overlap": 0.5,
    "noise_threshold": -60,
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
    "enable_preprocessing": True,
    "enable_feature_extraction": True,
    "enable_human_detection": True,
}

# 处理前100帧（1秒数据）
for frame in frames[:100]:
    csi_data = frame_to_csi_data(frame, signal_meta)
    preprocessed = processor.preprocess_csi_data(csi_data)
    features = processor.extract_features(preprocessed)
    hasher.update(features_to_bytes(features))
    processor.add_to_history(csi_data)

# 比对SHA-256哈希
assert computed_hash == expected_hash
```

### 3.4 特征提取流程（CSIProcessor）

```python
class CSIProcessor:
    def preprocess_csi_data(self, csi_data):
        # 1. 噪声移除：基于阈值过滤
        cleaned = self._remove_noise(csi_data)
        # 2. 加窗：Hamming窗减少频谱泄漏
        windowed = self._apply_windowing(cleaned)
        # 3. 幅度归一化：单位方差
        normalized = self._normalize_amplitude(windowed)
        return normalized

    def extract_features(self, csi_data):
        # 1. 幅度特征：均值、方差
        amplitude_mean, amplitude_variance = self._extract_amplitude_features(csi_data)
        # 2. 相位特征：相邻子载波相位差
        phase_difference = self._extract_phase_features(csi_data)
        # 3. 相关性特征：天线间相关矩阵
        correlation_matrix = self._extract_correlation_features(csi_data)
        # 4. 多普勒特征：基于时序历史的FFT
        doppler_shift, power_spectral_density = self._extract_doppler_features(csi_data)
        return CSIFeatures(...)
```

### 3.5 数据协议与格式

**CSIData 数据类**（`src/hardware/csi_extractor.py`）：
```python
@dataclass
class CSIData:
    timestamp: datetime      # UTC时间戳
    amplitude: np.ndarray    # 形状 (num_antennas, num_subcarriers)
    phase: np.ndarray        # 形状 (num_antennas, num_subcarriers)
    frequency: float         # 中心频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量
    num_antennas: int        # 天线数量
    snr: float              # 信噪比 (dB)
    metadata: Dict[str, Any] # 附加元数据
```

**CSIFeatures 数据类**（`src/core/csi_processor.py`）：
```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 形状 (num_subcarriers,)
    amplitude_variance: np.ndarray       # 形状 (num_subcarriers,)
    phase_difference: np.ndarray         # 形状 (num_subcarriers-1,)
    correlation_matrix: np.ndarray       # 形状 (num_antennas, num_antennas)
    doppler_shift: np.ndarray            # 形状 (64,) - FFT bins
    power_spectral_density: np.ndarray   # 形状 (128,) - FFT bins
    timestamp: datetime
    metadata: Dict[str, Any]
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件依赖图

```
sample_csi_data.json
    ├── generate_reference_signal.py    # 生成器
    │   └── numpy (seed=42)
    ├── verify.py                       # 验证脚本
    │   ├── src/hardware/csi_extractor.py::CSIData
    │   └── src/core/csi_processor.py::CSIProcessor
    └── 测试文件
        ├── tests/unit/test_csi_processor_tdd.py
        ├── tests/unit/test_csi_standalone.py
        ├── tests/unit/test_csi_extractor_direct.py
        └── tests/integration/test_pose_pipeline.py
```

### 4.2 调用方（Consumers）

| 文件 | 用途 | 调用方式 |
|------|------|----------|
| `verify.py` | 管道验证 | `json.load()` 直接读取 |
| `test_csi_processor_tdd.py` | 单元测试 | 通过 fixtures 生成类似数据 |
| `test_csi_standalone.py` | CSI提取器测试 | 生成模拟数据 |
| `test_pose_pipeline.py` | 集成测试 | 使用 MockCSIProcessor |

### 4.3 被调用方（Dependencies）

| 文件 | 功能 | 被依赖方式 |
|------|------|------------|
| `generate_reference_signal.py` | 生成数据 | 生成此文件 |
| `sample_csi_meta.json` | 元数据 | 配套文档 |

### 4.4 关键代码路径

**路径1：数据生成**
```
generate_reference_signal.py:51-107  generate_deterministic_parameters()
generate_reference_signal.py:110-183 generate_csi_frames()
generate_reference_signal.py:186-284 save_data()
```

**路径2：数据验证**
```
verify.py:119-134   load_reference_signal()
verify.py:137-164   frame_to_csi_data()
verify.py:198-324   compute_pipeline_hash()
verify.py:167-195   features_to_bytes()
```

**路径3：特征提取**
```
csi_processor.py:118-146  preprocess_csi_data()
csi_processor.py:148-188  extract_features()
csi_processor.py:323-377  _remove_noise(), _apply_windowing(), _normalize_amplitude()
csi_processor.py:379-437  _extract_*_features()
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| numpy | >=1.20 | 数组操作、FFT、随机数生成 |
| scipy | >=1.7 | 信号处理（Hamming窗、FFT） |
| json | stdlib | 数据序列化/反序列化 |

### 5.2 内部依赖

```python
# verify.py 中的导入链
from src.hardware.csi_extractor import CSIData
from src.core.csi_processor import CSIProcessor, CSIFeatures
```

### 5.3 硬件接口

虽然 `sample_csi_data.json` 是合成数据，但其格式与真实硬件输出一致：

**ESP32 CSI 格式**（`src/hardware/csi_extractor.py:53-131`）：
```
CSI_DATA:timestamp_ms,n_antennas,n_subcarriers,freq_mhz,bw_mhz,snr,[amplitude...],[phase...]
```

**ESP32 二进制格式**（ADR-018）：
```
Offset  Size  Field
0       4     Magic: 0xC5110001
4       1     Node ID
5       1     Number of antennas
6       2     Number of subcarriers
8       4     Frequency MHz
12      4     Sequence number
16      1     RSSI
17      1     Noise floor
18      2     Reserved
20      N*2   I/Q pairs
```

### 5.4 配置参数

**CSIProcessor 配置**（`verify.py:61-72`）：
```python
PROCESSOR_CONFIG = {
    "sampling_rate": 100,           # 与数据采样率匹配
    "window_size": 56,              # 子载波数量
    "overlap": 0.5,                 # 窗口重叠率
    "noise_threshold": -60,         # 噪声阈值 (dB)
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
    "enable_preprocessing": True,
    "enable_feature_extraction": True,
    "enable_human_detection": True,
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **数值精度差异** | 中 | 不同numpy/scipy版本可能产生微小浮点差异，导致哈希不匹配 |
| **平台依赖性** | 低 | IEEE 754标准应保证跨平台一致性，但极端情况下可能有差异 |
| **文件大小** | 低 | 356KB，1000帧数据，随帧数线性增长 |
| **硬编码参数** | 低 | 系统参数（3天线/56子载波）与特定硬件配置绑定 |

### 6.2 边界条件

**数据边界**：
- 帧数：1000帧（10秒 @ 100Hz）
- 幅度值：非负实数（典型范围 0.0-2.0）
- 相位值：弧度制，范围 [-π, π]

**处理边界**：
- 多普勒特征需要至少2帧历史数据
- 验证脚本仅处理前100帧（1秒）以平衡速度和覆盖

### 6.3 改进建议

#### 6.3.1 短期改进

1. **版本兼容性检查**
   ```python
   # verify.py 中添加版本检查
   if np.__version__ != expected_numpy_version:
       warnings.warn(f"Numpy version mismatch: {np.__version__} vs {expected_numpy_version}")
   ```

2. **增量哈希验证**
   - 支持部分帧验证（如每10帧验证1帧）以加速CI

3. **可视化工具**
   - 添加脚本生成CSI数据的时频图，便于人工验证

#### 6.3.2 中长期改进

1. **多场景参考信号**
   - 生成不同场景数据：空房间、多人、跌倒检测等
   - 支持不同硬件配置（2天线/114子载波等）

2. **压缩存储**
   - 使用二进制格式（如NPZ）替代JSON，减少文件大小
   - 添加流式读取支持，减少内存占用

3. **智能差异分析**
   - 哈希不匹配时，自动分析差异来源（数值精度 vs 逻辑错误）
   - 提供详细的差异报告

4. **硬件在环验证**
   - 添加真实CSI捕获数据作为额外验证层
   - 建立合成数据与真实数据的映射关系

### 6.4 测试覆盖建议

| 测试类型 | 覆盖率 | 优先级 |
|----------|--------|--------|
| 单元测试 | CSIProcessor各方法 | 高 |
| 集成测试 | 完整管道流程 | 高 |
| 回归测试 | 哈希值比对 | 高 |
| 性能测试 | 大规模数据处理 | 中 |
| 模糊测试 | 异常输入处理 | 中 |

---

## 7. 附录

### 7.1 文件元数据

| 属性 | 值 |
|------|-----|
| 文件路径 | `v1/data/proof/sample_csi_data.json` |
| 文件大小 | 356,013 字节 |
| 帧数 | 1000 |
| 时长 | 10 秒 |
| 生成器 | `generate_reference_signal.py` v1.0.0 |
| 随机种子 | 42 |

### 7.2 相关文件清单

```
v1/data/proof/
├── sample_csi_data.json          # 本文件（CSI数据）
├── sample_csi_meta.json          # 生成参数元数据
├── generate_reference_signal.py  # 生成脚本
├── verify.py                     # 验证脚本
└── expected_features.sha256      # 预期哈希值（如存在）
```

### 7.3 参考文档

- `CLAUDE.md` - 项目架构文档
- `src/core/csi_processor.py` - CSI处理器实现
- `src/hardware/csi_extractor.py` - CSI提取器实现
- `tests/fixtures/csi_data.py` - 测试数据生成工具

---

*文档生成时间: 2026-04-05*
*研究执行器: executor=kimi; model=k2p5*
