# v1/data/proof 目录深度研究报告

**研究对象**: `v1/data/proof/`  
**研究范围**: 代码、脚本、配置、测试及必要实现上下文  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`v1/data/proof/` 是 WiFi-DensePose 项目的**信任验证核心模块**（Trust Kill Switch），其设计目标是提供一个可验证的、确定性的信号处理管道证明机制。该目录解决了以下关键问题：

1. **可证伪性**: 将"代码是模拟的(mocked)"这一声称转化为可测量、可证伪的声明
2. **确定性验证**: 通过 SHA-256 哈希比对验证信号处理管道的确定性输出
3. **代码真实性**: 证明生产环境中使用的信号处理代码是真实运行的，而非随机数据生成器

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 参考信号生成 | 生成确定性的合成 CSI 信号用于管道验证 |
| 管道验证 | 运行生产级 CSI 处理管道并计算特征哈希 |
| 完整性审计 | 扫描代码库中的随机数生成器和模拟模式 |
| 信任锚定 | 提供可重复运行的单一命令验证 (`./verify`) |

### 1.3 使用场景

```bash
# 场景1: 基础验证（最常用）
./verify

# 场景2: 详细统计输出
./verify --verbose

# 场景3: 代码库审计
./verify --audit

# 场景4: 重新生成期望哈希（代码变更后）
python v1/data/proof/verify.py --generate-hash
```

---

## 2. 功能点目的

### 2.1 功能架构图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Trust Kill Switch 架构                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────────────────┐      ┌─────────────────────┐                 │
│   │ generate_reference_ │      │      verify.py      │                 │
│   │    _signal.py       │─────▶│   (管道验证核心)     │                 │
│   │  (参考信号生成器)    │      │                     │                 │
│   └─────────────────────┘      │  ┌───────────────┐  │                 │
│            │                   │  │  信号加载     │  │                 │
│            ▼                   │  │  预处理       │  │                 │
│   ┌─────────────────────┐      │  │  特征提取     │  │                 │
│   │ sample_csi_data.json│─────▶│  │  哈希计算     │  │                 │
│   │   (1000帧CSI数据)    │      │  │  哈希比对     │  │                 │
│   └─────────────────────┘      │  └───────────────┘  │                 │
│            │                   │         │           │                 │
│            ▼                   │         ▼           │                 │
│   ┌─────────────────────┐      │  ┌───────────────┐  │                 │
│   │ sample_csi_meta.json│      │  │expected_feat..│  │                 │
│   │   (元数据文档)       │      │  │   .sha256     │  │                 │
│   └─────────────────────┘      │  └───────────────┘  │                 │
│                                └─────────────────────┘                 │
│                                          │                              │
│                                          ▼                              │
│   ┌─────────────────────────────────────────────────────────────┐     │
│   │                      verify (Shell脚本)                      │     │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │     │
│   │  │ 环境检查    │─▶│ 管道重放    │─▶│ 生产代码完整性扫描   │  │     │
│   │  └─────────────┘  └─────────────┘  └─────────────────────┘  │     │
│   └─────────────────────────────────────────────────────────────┘     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 各文件功能详解

#### 2.2.1 `generate_reference_signal.py` - 参考信号生成器

**目的**: 生成确定性的合成 CSI 信号，用于验证信号处理管道的确定性输出。

**核心设计决策**:
- 使用固定的 numpy 随机种子 (seed=42) 生成参数，但生成循环本身不使用随机数
- 模拟 3 天线、56 子载波的 WiFi 系统
- 包含人体呼吸 (0.3 Hz) 和行走 (1.2 Hz) 调制信号
- 5 路径室内多径传播模型

**数学模型**:
```
CSI[antenna_a, subcarrier_k] = Σ_paths {
    A_p * exp(j * (2π*f_k*τ_p + φ_{p,a}))
    * (1 + α_breathe * sin(2π * 0.3 * t + ψ_breathe_a))
    * (1 + α_walk * sin(2π * 1.2 * t + ψ_walk_a))
}
```

**输出**:
- `sample_csi_data.json`: 1000 帧 CSI 数据 (约 10MB)
- `sample_csi_meta.json`: 完整的生成参数文档

#### 2.2.2 `verify.py` - 管道验证核心

**目的**: 运行生产级 CSI 处理管道，计算特征哈希并与期望值比对。

**验证流程**:

```python
# 1. 加载参考信号 (sample_csi_data.json)
signal_data = load_reference_signal(data_path)
frames = signal_data["frames"][:VERIFICATION_FRAME_COUNT]  # 前100帧

# 2. 初始化生产级 CSI 处理器
processor = CSIProcessor(PROCESSOR_CONFIG)

# 3. 逐帧处理并累积特征哈希
for frame in frames:
    csi_data = frame_to_csi_data(frame, signal_data)
    preprocessed = processor.preprocess_csi_data(csi_data)
    features = processor.extract_features(preprocessed)
    feature_bytes = features_to_bytes(features)  # 规范化字节表示
    hasher.update(feature_bytes)
    processor.add_to_history(csi_data)  # 用于 Doppler 计算

# 4. 哈希比对
computed_hash = hasher.hexdigest()
assert computed_hash == expected_hash  # 必须匹配
```

**关键配置** (`PROCESSOR_CONFIG`):
```python
{
    "sampling_rate": 100,           # 100 Hz 采样率
    "window_size": 56,              # 窗口大小（子载波数）
    "overlap": 0.5,                 # 50% 重叠
    "noise_threshold": -60,         # 噪声阈值 (dB)
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
    "enable_preprocessing": True,
    "enable_feature_extraction": True,
    "enable_human_detection": True,
}
```

**特征序列化** (`features_to_bytes`):
- 使用小端序 float64 表示
- 按声明顺序序列化各特征数组
- 确保跨平台一致性（IEEE 754 兼容系统）

#### 2.2.3 `verify` (Shell 脚本) - 信任开关入口

**目的**: 提供用户友好的单一命令入口，整合环境检查、管道验证和代码审计。

**三阶段执行**:

1. **环境检查阶段**: 验证 Python、numpy、scipy 安装及证明文件存在性
2. **管道重放阶段**: 调用 `verify.py` 执行实际验证
3. **完整性扫描阶段**: 扫描生产代码中的 `np.random.rand/randn` 调用

**退出码**:
- `0`: PASS - 哈希匹配，验证通过
- `1`: FAIL - 哈希不匹配或错误
- `2`: SKIP - 无期望哈希文件可比对

#### 2.2.4 `expected_features.sha256` - 信任锚点

**内容**: 单行 SHA-256 哈希值
```
8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6
```

**作用**: 作为"黄金标准"哈希值，任何对信号处理代码的修改都会导致哈希变化，从而触发验证失败。

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 参考信号生成流程

```python
def generate_deterministic_parameters():
    """使用 seed=42 生成固定参数"""
    rng = np.random.RandomState(42)
    
    # 系统参数（固定设计值）
    num_antennas = 3
    num_subcarriers = 56
    sampling_rate_hz = 100
    duration_s = 10.0
    center_freq_hz = 5.21e9  # WiFi 5 GHz 信道 42
    subcarrier_spacing_hz = 312.5e3  # 标准 802.11n/ac
    
    # 多径信道: 5 条确定性路径
    path_delays_ns = np.array([0.0, 15.0, 42.0, 78.0, 120.0])
    path_amplitudes = np.array([1.0, 0.6, 0.35, 0.18, 0.08])
    
    # 从 seed=42 生成，但后续固定不变
    path_phase_offsets = rng.uniform(-np.pi, np.pi, size=(5, 3))
    breathing_phase_offsets = rng.uniform(0, 2 * np.pi, size=3)
    walking_phase_offsets = rng.uniform(0, 2 * np.pi, size=3)
    
    return params

def generate_csi_frames(params):
    """确定性生成循环 - 无随机数调用"""
    for frame_idx in range(1000):  # 10秒 @ 100Hz
        t = frame_idx / 100.0
        
        # 计算人体运动调制因子
        breathing_mod = 1.0 + 0.02 * sin(2π * 0.3 * t + breathing_phase[a])
        walking_mod = 1.0 + 0.08 * sin(2π * 1.2 * t + walking_phase[a])
        motion_factor = breathing_mod * walking_mod
        
        # 累加各路径贡献
        for each path:
            phase_from_delay = 2π * subcarrier_freqs * path_delay
            total_phase = phase_from_delay + path_phase_offset
            csi_complex += amplitude * motion_factor * exp(1j * total_phase)
        
        amplitude = np.abs(csi_complex)
        phase = np.angle(csi_complex)
```

#### 3.1.2 管道验证流程

```python
def compute_pipeline_hash(data_path, verbose=False):
    """核心验证流程"""
    
    # 加载并截取前 100 帧（1秒数据）
    signal_data = load_reference_signal(data_path)
    frames = signal_data["frames"][:VERIFICATION_FRAME_COUNT]
    
    # 初始化生产级处理器
    processor = CSIProcessor(PROCESSOR_CONFIG)
    
    hasher = hashlib.sha256()
    
    for i, frame in enumerate(frames):
        # JSON -> CSIData 转换
        csi_data = frame_to_csi_data(frame, signal_meta)
        
        # 生产级预处理流程
        preprocessed = processor.preprocess_csi_data(csi_data)
        #   └─ _remove_noise(): 基于阈值 -60dB 的噪声过滤
        #   └─ _apply_windowing(): Hamming 窗减少频谱泄漏
        #   └─ _normalize_amplitude(): 单位方差归一化
        
        # 生产级特征提取
        features = processor.extract_features(preprocessed)
        #   └─ _extract_amplitude_features(): 幅度均值/方差
        #   └─ _extract_phase_features(): 子载波间相位差
        #   └─ _extract_correlation_features(): 天线间相关矩阵
        #   └─ _extract_doppler_features(): FFT 多普勒频移 + PSD
        
        # 特征序列化并更新哈希
        feature_bytes = features_to_bytes(features)
        hasher.update(feature_bytes)
        
        # 添加到历史（用于 Doppler 计算的时序依赖）
        processor.add_to_history(csi_data)
    
    return hasher.hexdigest()
```

### 3.2 数据结构

#### 3.2.1 CSIData (来自 `src/hardware/csi_extractor.py`)

```python
@dataclass
class CSIData:
    timestamp: datetime          # UTC 时间戳
    amplitude: np.ndarray        # 形状: (num_antennas, num_subcarriers)
    phase: np.ndarray            # 形状: (num_antennas, num_subcarriers)
    frequency: float             # 中心频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量 (56)
    num_antennas: int            # 天线数量 (3)
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 附加元数据
```

#### 3.2.2 CSIFeatures (来自 `src/core/csi_processor.py`)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 形状: (num_subcarriers,)
    amplitude_variance: np.ndarray       # 形状: (num_subcarriers,)
    phase_difference: np.ndarray         # 形状: (num_subcarriers-1,)
    correlation_matrix: np.ndarray       # 形状: (num_antennas, num_antennas)
    doppler_shift: np.ndarray            # 形状: (64,) - FFT 输出
    power_spectral_density: np.ndarray   # 形状: (128,) - FFT 输出
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 JSON 帧格式 (`sample_csi_data.json`)

```json
{
  "description": "...",
  "generator": "generate_reference_signal.py",
  "generator_version": "1.0.0",
  "numpy_seed": 42,
  "num_frames": 1000,
  "num_antennas": 3,
  "num_subcarriers": 56,
  "sampling_rate_hz": 100,
  "frequency_hz": 5210000000.0,
  "bandwidth_hz": 17500000.0,
  "frames": [
    {
      "frame_index": 0,
      "timestamp_s": 0.0,
      "amplitude": [[...56 floats...], [...56...], [...56...]],  # 3x56
      "phase": [[...56 floats...], [...56...], [...56...]]       # 3x56
    },
    ...
  ]
}
```

### 3.3 协议与命令

#### 3.3.1 verify.py CLI 接口

```bash
# 基础验证
python verify.py

# 详细模式 - 显示特征统计和多普勒频谱
python verify.py --verbose

# 审计模式 - 扫描代码库中的模拟/随机模式
python verify.py --audit

# 生成哈希 - 更新 expected_features.sha256
python verify.py --generate-hash
```

#### 3.3.2 verify Shell 脚本接口

```bash
# 基础验证
./verify

# 透传参数到 verify.py
./verify --verbose
./verify --audit
./verify --verbose --audit
```

### 3.4 关键代码路径

#### 3.4.1 信号处理管道（生产代码）

```
src/core/csi_processor.py
├── CSIProcessor.__init__(config)          # 验证配置，初始化状态
├── preprocess_csi_data(csi_data)          # 主预处理入口
│   ├── _remove_noise()                    # 噪声过滤
│   ├── _apply_windowing()                 # Hamming 窗
│   └── _normalize_amplitude()             # 幅度归一化
├── extract_features(csi_data)             # 主特征提取入口
│   ├── _extract_amplitude_features()      # 幅度统计
│   ├── _extract_phase_features()          # 相位差分
│   ├── _extract_correlation_features()    # 天线相关
│   └── _extract_doppler_features()        # 多普勒/PSD (使用 scipy.fft)
└── add_to_history(csi_data)               # 更新时序缓存

src/hardware/csi_extractor.py
└── CSIData (dataclass)                    # 核心数据结构
```

#### 3.4.2 验证管道（proof 目录）

```
v1/data/proof/
├── verify.py
│   ├── load_reference_signal()            # JSON 加载
│   ├── frame_to_csi_data()                # JSON -> CSIData 转换
│   ├── compute_pipeline_hash()            # 主验证流程
│   ├── features_to_bytes()                # 特征序列化
│   └── audit_codebase()                   # 代码审计
├── generate_reference_signal.py
│   ├── generate_deterministic_parameters() # 参数生成 (seed=42)
│   ├── generate_csi_frames()              # 确定性信号生成
│   └── save_data()                        # JSON 输出
└── verify (shell)
    ├── 环境检查 (Python/numpy/scipy/文件存在性)
    ├── 管道重放 (调用 verify.py)
    └── 完整性扫描 (grep np.random)
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 类型 | 职责 |
|---------|------|------|
| `v1/data/proof/verify.py` | Python | 管道验证核心实现 |
| `v1/data/proof/generate_reference_signal.py` | Python | 参考信号生成器 |
| `v1/data/proof/verify` | Shell | 用户入口脚本 |
| `v1/data/proof/sample_csi_data.json` | JSON | 参考 CSI 数据 (1000帧) |
| `v1/data/proof/sample_csi_meta.json` | JSON | 生成参数文档 |
| `v1/data/proof/expected_features.sha256` | Text | 期望哈希锚点 |
| `v1/src/core/csi_processor.py` | Python | 生产级 CSI 处理器 |
| `v1/src/hardware/csi_extractor.py` | Python | CSI 数据结构和解析器 |
| `v1/requirements-lock.txt` | Text | 锁定依赖版本 |
| `verify` (根目录) | Shell | 项目根入口 |

### 4.2 关键代码片段

#### 4.2.1 特征序列化（确定性保证）

```python
# v1/data/proof/verify.py:167-196
def features_to_bytes(features):
    """Convert CSIFeatures to a deterministic byte representation.
    
    We serialize each numpy array to bytes in a canonical order
    using little-endian float64 representation. This ensures the
    hash is platform-independent for IEEE 754 compliant systems.
    """
    parts = []
    
    # Serialize each feature array in declaration order
    for array in [
        features.amplitude_mean,
        features.amplitude_variance,
        features.phase_difference,
        features.correlation_matrix,
        features.doppler_shift,
        features.power_spectral_density,
    ]:
        flat = np.asarray(array, dtype=np.float64).ravel()
        # Pack as little-endian double (8 bytes each)
        parts.append(struct.pack(f"<{len(flat)}d", *flat))
    
    return b"".join(parts)
```

#### 4.2.2 多普勒特征提取（FFT 使用点）

```python
# v1/src/core/csi_processor.py:397-437
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    """Extract Doppler and frequency domain features from temporal CSI history.
    
    Uses cached mean-phase values for O(1) access instead of recomputing
    from raw CSI frames. Only uses the last `doppler_window` frames
    (default 64) for bounded computation time.
    """
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # Use cached mean-phase values (pre-computed in add_to_history)
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # Temporal phase differences between consecutive frames
        phase_diffs = np.diff(phase_matrix, axis=0)
        
        # Average across subcarriers for each time step
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT for Doppler spectrum
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        
        # Normalize
        max_val = np.max(doppler_spectrum)
        if max_val > 0:
            doppler_spectrum = doppler_spectrum / max_val
        
        doppler_shift = doppler_spectrum
    else:
        doppler_shift = np.zeros(n_doppler_bins)
    
    # Power spectral density of the current frame
    psd = np.abs(scipy.fft.fft(csi_data.amplitude.flatten(), n=128)) ** 2
    
    return doppler_shift, psd
```

#### 4.2.3 代码审计扫描

```python
# v1/data/proof/verify.py:327-384
def audit_codebase(base_dir=None):
    """Scan the production codebase for mock/random patterns.
    
    Looks for:
      - np.random.rand / np.random.randn calls (outside testing/)
      - mock/Mock imports (outside testing/)
      - random.random() calls (outside testing/)
    """
    suspicious_patterns = [
        ("np.random.rand", "RANDOM_GENERATOR"),
        ("np.random.randn", "RANDOM_GENERATOR"),
        ("np.random.random", "RANDOM_GENERATOR"),
        ("np.random.uniform", "RANDOM_GENERATOR"),
        ("np.random.normal", "RANDOM_GENERATOR"),
        ("np.random.choice", "RANDOM_GENERATOR"),
        ("random.random(", "RANDOM_GENERATOR"),
        ("random.randint(", "RANDOM_GENERATOR"),
        ("from unittest.mock import", "MOCK_IMPORT"),
        ("from unittest import mock", "MOCK_IMPORT"),
        ("import mock", "MOCK_IMPORT"),
        ("MagicMock", "MOCK_USAGE"),
        ("@patch(", "MOCK_USAGE"),
        ("@mock.patch", "MOCK_USAGE"),
    ]
    
    excluded_dirs = {"testing", "tests", "test", "__pycache__", ".git"}
    # ... 扫描实现
```

---

## 5. 依赖与外部交互

### 5.1 依赖关系图

```
v1/data/proof/
│
├── 运行时依赖
│   ├── numpy (1.26.4) ─────────────────┐
│   ├── scipy (1.14.1) ─────────────────┤── 版本锁定在 requirements-lock.txt
│   └── Python 3.9+                     │
│                                       │
├── 生产代码依赖                        │
│   ├── src.core.csi_processor ─────────┤── 导入 CSIProcessor, CSIFeatures
│   │   ├── scipy.signal                │
│   │   └── scipy.fft ◄─────────────────┘
│   └── src.hardware.csi_extractor ─────┘── 导入 CSIData
│
└── 调用关系
    ├── verify (shell) ────────▶ verify.py
    └── verify.py ─────────────▶ src.core.csi_processor
                              ──▶ src.hardware.csi_extractor
```

### 5.2 外部模块调用

#### 5.2.1 从 proof 到生产代码的调用

```python
# v1/data/proof/verify.py:54-57
# Add the v1 directory to sys.path so we can import the actual modules
SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))
V1_DIR = os.path.abspath(os.path.join(SCRIPT_DIR, "..", ".."))
if V1_DIR not in sys.path:
    sys.path.insert(0, V1_DIR)

# Import the actual pipeline modules -- these are the PRODUCTION modules
from src.hardware.csi_extractor import CSIData
from src.core.csi_processor import CSIProcessor, CSIFeatures
```

#### 5.2.2 生产代码依赖的库

```python
# v1/src/core/csi_processor.py
import scipy.signal    # 用于 Hamming 窗
import scipy.fft       # 用于 Doppler/PSD 计算

# v1/src/hardware/csi_extractor.py
import numpy as np     # 基础数组操作
import struct          # 二进制解析 (ESP32BinaryParser)
```

### 5.3 版本锁定机制

```
# v1/requirements-lock.txt
# The proof bundle (v1/data/proof/) depends on exact numerical behavior
# from these libraries. Changing versions may alter floating-point results
# and require regenerating the expected hash.

numpy==1.26.4
scipy==1.14.1
```

**重要**: 由于浮点数运算的细微差异可能来自库版本变化，证明包依赖精确的库版本。升级库版本后必须重新生成期望哈希。

### 5.4 测试关联

| 测试文件 | 与 proof 的关系 |
|---------|----------------|
| `v1/tests/unit/test_csi_processor.py` | 测试 CSIProcessor 的基础功能 |
| `v1/tests/unit/test_csi_processor_tdd.py` | TDD 风格的完整测试套件 |
| `v1/scripts/validate-integration.sh` | 集成验证脚本，可能调用 proof 机制 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 浮点数确定性风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| 库版本差异 | numpy/scipy 版本变化可能导致浮点结果微变 | requirements-lock.txt 锁定版本 |
| 平台差异 | 不同 CPU 架构的浮点实现差异 | 使用 IEEE 754 标准格式，小端序序列化 |
| 并行计算 | 多线程/多进程的浮点累加顺序差异 | 当前实现为单线程，无此问题 |

#### 6.1.2 代码变更风险

```
场景: 开发者修改了 CSIProcessor 的预处理逻辑
影响: 特征输出变化 → 哈希不匹配 → 验证失败
应对: 这是设计行为，验证失败提示重新评估变更
```

#### 6.1.3 文件完整性风险

| 文件 | 风险 | 检测机制 |
|------|------|---------|
| sample_csi_data.json | 文件损坏或被篡改 | 验证时加载并解析 JSON |
| expected_features.sha256 | 哈希值丢失 | 文件存在性检查，缺失时退出码 2 |
| verify.py | 脚本被篡改 | 代码审计扫描（有限） |

### 6.2 边界条件

#### 6.2.1 验证帧数边界

```python
VERIFICATION_FRAME_COUNT = 100  # 前 100 帧 = 1 秒
```

- **下限**: 至少需要 2 帧才能计算 Doppler 特征（需要时序差分）
- **上限**: 100 帧是权衡选择（验证速度 vs 覆盖时序动态）
- **历史窗口**: Doppler 计算使用 `_doppler_window = 64` 帧

#### 6.2.2 内存边界

```python
# sample_csi_data.json 约 10MB
# 100 帧处理内存占用估计:
# - 原始数据: ~1MB
# - 处理后特征: ~100KB
# - 历史缓存: 64帧 * ~10KB = ~640KB
# 总计: < 5MB（可忽略）
```

#### 6.2.3 时间边界

```python
# 处理速度（从 verify.py 输出）
# Processing time: ~0.5s (200 frames/sec)
# 验证应在 1-2 秒内完成
```

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **哈希算法升级**
   ```python
   # 当前: SHA-256 (足够安全)
   # 建议: 考虑添加 Blake3 选项以加速（如需要）
   hasher = hashlib.sha256()  # 当前
   ```

2. **增强审计覆盖**
   ```python
   # 当前仅扫描 np.random.*
   # 建议增加:
   - torch.random.* (如果使用 PyTorch)
   - tensorflow.random.* (如果使用 TensorFlow)
   - os.urandom() 调用
   ```

3. **详细失败诊断**
   ```python
   # 当哈希不匹配时，输出:
   - 哪个特征数组导致差异
   - 差异的统计信息 (max diff, mean diff)
   - 建议操作 (检查版本/重新生成哈希)
   ```

#### 6.3.2 中期改进（中优先级）

1. **多平台 CI 验证**
   ```yaml
   # .github/workflows/proof.yml
   strategy:
     matrix:
       os: [ubuntu-latest, macos-latest, windows-latest]
       python: ["3.9", "3.10", "3.11", "3.12"]
   steps:
     - run: ./verify
   ```

2. **增量验证模式**
   ```python
   # 仅验证新增/修改的帧
   python verify.py --incremental --since-commit HEAD~5
   ```

3. **可视化输出**
   ```python
   # --visualize 选项生成特征对比图
   python verify.py --visualize --output proof_report.html
   ```

#### 6.3.3 长期改进（低优先级）

1. **区块链锚定**
   ```
   # 将期望哈希提交到区块链以获得时间证明
   # 防止哈希值被回溯性篡改
   ```

2. **远程证明**
   ```
   # 在可信执行环境 (TEE) 中运行验证
   # 提供硬件级别的执行证明
   ```

3. **形式化验证**
   ```
   # 使用 Coq/Isabelle 证明信号处理算法的数学性质
   # 最高级别的可信度
   ```

### 6.4 维护检查清单

```markdown
## 代码变更后检查清单

- [ ] 运行 `./verify` 确认哈希是否变化
- [ ] 如果哈希变化是预期的:
  - [ ] 运行 `python v1/data/proof/verify.py --generate-hash`
  - [ ] 在提交消息中说明哈希变更原因
  - [ ] 更新 CHANGELOG.md
- [ ] 如果哈希变化是非预期的:
  - [ ] 检查 numpy/scipy 版本是否匹配 requirements-lock.txt
  - [ ] 检查是否有未预期的代码修改
  - [ ] 运行 `./verify --verbose` 查看详细差异
- [ ] 运行 `./verify --audit` 确认无新增的随机数调用
```

---

## 附录 A: 文件内容速查

### A.1 expected_features.sha256

```
8c0680d7d285739ea9597715e84959d9c356c87ee3ad35b5f1e69a4ca41151c6
```

### A.2 参考信号元数据 (sample_csi_meta.json)

```json
{
  "is_synthetic": true,
  "is_real_capture": false,
  "numpy_seed": 42,
  "system_parameters": {
    "num_antennas": 3,
    "num_subcarriers": 56,
    "sampling_rate_hz": 100,
    "duration_s": 10.0,
    "center_frequency_hz": 5210000000.0,
    "subcarrier_spacing_hz": 312500.0,
    "total_frames": 1000
  },
  "multipath_channel": {
    "num_paths": 5,
    "path_delays_ns": [0.0, 15.0, 42.0, 78.0, 120.0],
    "path_amplitudes": [1.0, 0.6, 0.35, 0.18, 0.08]
  },
  "human_motion_signals": {
    "breathing": {"frequency_hz": 0.3, "modulation_depth": 0.02},
    "walking": {"frequency_hz": 1.2, "modulation_depth": 0.08}
  }
}
```

---

## 附录 B: 相关 ADR/文档引用

| 文档 | 关系 |
|------|------|
| `v1/requirements-lock.txt` | 版本锁定说明 |
| `v1/src/core/csi_processor.py` | 生产级处理器实现 |
| `v1/src/hardware/csi_extractor.py` | CSI 数据结构和解析 |
| `v1/tests/unit/test_csi_processor*.py` | 处理器单元测试 |
| `verify` (根目录) | 项目级验证入口 |

---

*研究完成。本文档涵盖了 v1/data/proof 目录的全部实现细节、依赖关系和改进建议。*
