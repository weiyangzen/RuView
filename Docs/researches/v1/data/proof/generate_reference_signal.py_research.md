# 研究报告：generate_reference_signal.py

> **目标文件**: `v1/data/proof/generate_reference_signal.py`  
> **研究范围**: 代码、依赖、测试、配置及实现上下文  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`generate_reference_signal.py` 是 WiFi-DensePose 项目中 **Proof Bundle（证据包）** 的核心组件，位于 `v1/data/proof/` 目录。该模块属于**确定性参考信号生成器**，用于创建合成但完全确定性的 CSI（Channel State Information，信道状态信息）数据，以支持管道验证和可复现性测试。

### 1.2 核心职责

| 职责 | 描述 |
|------|------|
| **合成信号生成** | 生成模拟 3 天线、56 子载波 WiFi 系统的合成 CSI 数据 |
| **确定性保证** | 使用固定随机种子（seed=42）确保输出完全可复现 |
| **人体运动建模** | 模拟呼吸（0.3 Hz）和行走（1.2 Hz）运动对 CSI 的调制 |
| **多径信道建模** | 实现 5 路径室内多径传播模型 |
| **验证数据输出** | 生成 `sample_csi_data.json` 和 `sample_csi_meta.json` 供验证脚本使用 |

### 1.3 使用场景

1. **管道验证**：与 `verify.py` 配合，验证 CSI 处理管道的确定性输出
2. **回归测试**：确保代码修改不会意外改变信号处理结果
3. **开发调试**：为开发者提供可预测的测试数据
4. **信任机制**：作为 "Trust Kill Switch" 的一部分，证明管道代码的真实性

---

## 2. 功能点目的

### 2.1 功能架构

```
generate_reference_signal.py
├── generate_deterministic_parameters()  # 生成固定参数
├── generate_csi_frames()                # 生成 CSI 帧序列
├── save_data()                          # 保存输出文件
└── main()                               # 主入口
```

### 2.2 各功能点详细说明

#### 2.2.1 `generate_deterministic_parameters()`

**目的**：生成所有通道模型和人体运动参数，确保完全确定性。

**关键参数**：

| 参数类别 | 参数名 | 值 | 说明 |
|---------|--------|-----|------|
| 系统参数 | `num_antennas` | 3 | 天线数量 |
| | `num_subcarriers` | 56 | 子载波数量（802.11n/ac 标准） |
| | `sampling_rate_hz` | 100 | 采样率 100 Hz |
| | `duration_s` | 10.0 | 总时长 10 秒 |
| | `center_freq_hz` | 5.21e9 | 中心频率 5.21 GHz（WiFi 5GHz 信道 42） |
| | `subcarrier_spacing_hz` | 312.5e3 | 子载波间隔 312.5 kHz |
| 多径信道 | `num_paths` | 5 | 5 条传播路径 |
| | `path_delays_ns` | [0, 15, 42, 78, 120] | 路径延迟（纳秒） |
| | `path_amplitudes` | [1.0, 0.6, 0.35, 0.18, 0.08] | 路径幅度（随延迟递减） |
| | `path_phase_offsets` | 5×3 矩阵 | 每路径每天线相位偏移（seed=42 生成） |
| 人体运动 | `breathing_freq_hz` | 0.3 | 呼吸频率（~18 次/分钟） |
| | `walking_freq_hz` | 1.2 | 行走频率（典型步态） |
| | `breathing_depth` | 0.02 | 呼吸调制深度 2% |
| | `walking_depth` | 0.08 | 行走调制深度 8% |
| | `breathing_phase_offsets` | 3 元素数组 | 每天线呼吸相位偏移 |
| | `walking_phase_offsets` | 3 元素数组 | 每天线行走相位偏移 |

**随机种子使用**：
- 仅使用 `np.random.RandomState(42)` 生成相位偏移参数
- 生成后参数固定，主循环不使用任何随机性

#### 2.2.2 `generate_csi_frames(params)`

**目的**：基于参数生成 1000 帧 CSI 数据（10 秒 × 100 Hz）。

**信号生成公式**：

```
CSI[antenna_a, subcarrier_k] = Σ_p {
    A_p × exp(j × (2π×f_k×τ_p + φ_{p,a}))
    × (1 + α_breathe × sin(2π × 0.3 × t + ψ_breathe_a))
    × (1 + α_walk × sin(2π × 1.2 × t + ψ_walk_a))
}
```

其中：
- `f_k = center_freq + (k - 28) × subcarrier_spacing` — 子载波频率
- `τ_p` — 路径延迟（秒）
- `A_p` — 路径幅度
- `φ_{p,a}` — 每路径每天线相位偏移
- `α_breathe = 0.02`, `α_walk = 0.08` — 调制深度
- `ψ_breathe_a`, `ψ_walk_a` — 每天线运动相位偏移

**输出数据结构**：
```python
{
    "frame_index": int,      # 帧索引 0-999
    "timestamp_s": float,    # 时间戳（秒）
    "amplitude": [[...]],    # 3×56 幅度矩阵
    "phase": [[...]]         # 3×56 相位矩阵（弧度）
}
```

#### 2.2.3 `save_data(frames, params, output_dir)`

**目的**：将生成的 CSI 数据和元数据保存为 JSON 文件。

**输出文件**：

| 文件 | 大小（典型） | 内容 |
|------|-------------|------|
| `sample_csi_data.json` | ~10 MB | 1000 帧 CSI 数据（幅度+相位） |
| `sample_csi_meta.json` | ~3 KB | 生成参数和文档元数据 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 生成流程图

```
┌─────────────────────────────────────────────────────────────────┐
│                         main()                                  │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│           generate_deterministic_parameters()                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ 系统参数    │  │ 多径信道    │  │ 人体运动参数            │  │
│  │ (固定值)    │  │ (seed=42)   │  │ (seed=42)               │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              generate_csi_frames(params)                        │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  for frame_idx in range(1000):                          │    │
│  │    1. 计算时间 t = frame_idx / 100                      │    │
│  │    2. 计算呼吸调制因子                                  │    │
│  │    3. 计算行走调制因子                                  │    │
│  │    4. 遍历 3 天线 × 5 路径                              │    │
│  │    5. 累加路径贡献到复数 CSI 矩阵                       │    │
│  │    6. 提取幅度和相位                                    │    │
│  └─────────────────────────────────────────────────────────┘    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   save_data()                                   │
│         ┌────────────────┬────────────────┐                     │
│         ▼                ▼                ▼                     │
│   sample_csi_data.json  sample_csi_meta.json                    │
│   (CSI 帧数据)          (参数文档)                              │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 数据结构

#### 3.2.1 内部数据流

```python
# 参数字典结构（generate_deterministic_parameters 返回）
params = {
    "num_antennas": int,              # 3
    "num_subcarriers": int,           # 56
    "sampling_rate_hz": int,          # 100
    "duration_s": float,              # 10.0
    "center_freq_hz": float,          # 5.21e9
    "subcarrier_spacing_hz": float,   # 312.5e3
    "num_paths": int,                 # 5
    "path_delays_ns": np.ndarray,     # shape (5,)
    "path_amplitudes": np.ndarray,    # shape (5,)
    "path_phase_offsets": np.ndarray, # shape (5, 3)
    "breathing_freq_hz": float,       # 0.3
    "walking_freq_hz": float,         # 1.2
    "breathing_depth": float,         # 0.02
    "walking_depth": float,           # 0.08
    "breathing_phase_offsets": np.ndarray,  # shape (3,)
    "walking_phase_offsets": np.ndarray,    # shape (3,)
}

# 帧数据结构（generate_csi_frames 生成）
frame = {
    "frame_index": int,       # 0-999
    "timestamp_s": float,     # 0.0, 0.01, 0.02, ...
    "amplitude": List[List[float]],  # 3×56 嵌套列表
    "phase": List[List[float]],      # 3×56 嵌套列表（弧度）
}
```

#### 3.2.2 输出 JSON 结构

**sample_csi_data.json**（数据文件）：
```json
{
  "description": "SYNTHETIC deterministic CSI reference signal...",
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
      "amplitude": [[...], [...], [...]],  // 3×56
      "phase": [[...], [...], [...]]       // 3×56
    },
    ...
  ]
}
```

**sample_csi_meta.json**（元数据文件）：
```json
{
  "description": "Metadata for the SYNTHETIC deterministic CSI...",
  "is_synthetic": true,
  "is_real_capture": false,
  "numpy_seed": 42,
  "system_parameters": { ... },
  "multipath_channel": { ... },
  "human_motion_signals": { ... },
  "generation_formula": "CSI[a,k,t] = sum_p { ... }",
  "determinism_guarantee": "All parameters are derived from..."
}
```

### 3.3 核心算法实现

#### 3.3.1 子载波频率预计算

```python
k_indices = np.arange(num_subcarriers) - num_subcarriers // 2  # [-28, -27, ..., 27]
subcarrier_freqs = center_freq + k_indices * subcarrier_spacing
```

#### 3.3.2 运动调制计算

```python
# 每帧每天线计算
breathing_mod = 1.0 + breathing_depth * np.sin(
    2.0 * np.pi * breathing_freq * t + breathing_phase[a]
)
walking_mod = 1.0 + walking_depth * np.sin(
    2.0 * np.pi * walking_freq * t + walking_phase[a]
)
motion_factor = breathing_mod * walking_mod
```

#### 3.3.3 多径累加

```python
csi_complex = np.zeros((num_antennas, num_subcarriers), dtype=complex)

for a in range(num_antennas):
    # 计算运动调制因子
    motion_factor = ...
    
    for p in range(num_paths):
        # 路径延迟导致的相位偏移
        phase_from_delay = 2.0 * np.pi * subcarrier_freqs * path_delays_s[p]
        # 加上固定相位偏移
        total_phase = phase_from_delay + path_phase_offsets[p, a]
        # 累加路径贡献
        csi_complex[a, :] += path_amplitudes[p] * motion_factor * np.exp(1j * total_phase)
```

---

## 4. 关键代码路径与文件引用

### 4.1 目标文件内部结构

```
v1/data/proof/generate_reference_signal.py (324 lines)
├── 模块文档字符串 (lines 1-42)
│   └── 信号生成公式、参数说明、输出描述
├── 导入语句 (lines 44-48)
├── generate_deterministic_parameters() (lines 51-107)
│   ├── 系统参数定义 (lines 64-69)
│   ├── 多径信道参数 (lines 72-78)
│   └── 人体运动参数 (lines 81-88)
├── generate_csi_frames() (lines 110-183)
│   ├── 参数解包 (lines 120-135)
│   ├── 子载波频率预计算 (lines 140-141)
│   └── 帧生成循环 (lines 147-182)
├── save_data() (lines 186-284)
│   ├── CSI 数据保存 (lines 195-216)
│   └── 元数据保存 (lines 219-284)
└── main() (lines 287-324)
```

### 4.2 直接调用方

| 调用方 | 路径 | 调用方式 | 用途 |
|--------|------|---------|------|
| **verify.py** | `v1/data/proof/verify.py` | 读取输出文件 | 验证管道确定性 |
| **测试脚本** | `v1/tests/**` | 读取 `sample_csi_data.json` | 单元/集成测试 |

### 4.3 相关文件引用

| 文件路径 | 关系类型 | 说明 |
|---------|---------|------|
| `v1/data/proof/verify.py` | 调用方/验证者 | 使用生成的数据验证 CSI 处理器 |
| `v1/data/proof/sample_csi_data.json` | 输出文件 | 1000 帧 CSI 数据 (~10MB) |
| `v1/data/proof/sample_csi_meta.json` | 输出文件 | 生成参数元数据 |
| `v1/data/proof/expected_features.sha256` | 关联文件 | 期望的 SHA-256 哈希值 |
| `v1/src/core/csi_processor.py` | 被验证模块 | CSI 处理器，处理生成的数据 |
| `v1/src/hardware/csi_extractor.py` | 数据模型 | 提供 `CSIData` dataclass |
| `v1/tests/unit/test_csi_processor_tdd.py` | 测试引用 | 使用参考数据进行测试 |
| `v1/tests/integration/test_csi_pipeline.py` | 测试引用 | 集成测试使用 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本要求 | 用途 |
|------|---------|------|
| `numpy` | 未指定 | 数值计算、数组操作、随机数生成 |
| `json` | 标准库 | JSON 序列化 |
| `os` | 标准库 | 文件路径操作 |
| `sys` | 标准库 | 系统相关（未实际使用） |

### 5.2 依赖注入与配置

该模块**不依赖外部配置**，所有参数硬编码在代码中以确保确定性：

```python
# 硬编码参数示例
center_freq_hz = 5.21e9  # WiFi 5 GHz channel 42
numpy_seed = 42          # 固定随机种子
```

### 5.3 与验证管道的交互

```
┌─────────────────────────────────────────────────────────────────┐
│                    验证管道数据流                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────┐      ┌─────────────────────┐         │
│   │ generate_reference_ │      │     verify.py       │         │
│   │    _signal.py       │ ───> │  (Trust Kill Switch)│         │
│   │                     │      │                     │         │
│   │ 生成 sample_csi_    │      │  1. 加载参考信号    │         │
│   │    data.json        │      │  2. 调用 CSIProcessor│         │
│   └─────────────────────┘      │  3. 提取特征        │         │
│                                │  4. 计算 SHA-256    │         │
│                                │  5. 比对期望哈希    │         │
│                                └─────────────────────┘         │
│                                          │                      │
│                                          ▼                      │
│                                ┌─────────────────────┐         │
│                                │  CSIProcessor       │         │
│                                │  (src/core/...)     │         │
│                                │                     │         │
│                                │  - preprocess       │         │
│                                │  - extract_features │         │
│                                │  - Doppler/PSD      │         │
│                                └─────────────────────┘         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 描述 | 影响 | 缓解措施 |
|---------|------|------|---------|
| **数值稳定性** | 浮点数计算在不同平台/NumPy 版本间可能有微小差异 | 哈希验证失败 | 使用固定 NumPy 版本；文档记录期望版本 |
| **文件大小** | 输出文件约 10MB，可能占用较多存储 | 存储成本 | 可考虑压缩存储；仅保留必要帧数 |
| **硬编码参数** | 所有参数硬编码，缺乏灵活性 | 难以适应不同场景 | 这是设计选择，确保确定性 |
| **无输入验证** | 模块不接受外部输入，无需验证 | N/A | 不适用 |

### 6.2 边界条件

| 边界条件 | 当前处理 | 说明 |
|---------|---------|------|
| 帧数 | 固定 1000 帧 | 10 秒 × 100 Hz |
| 天线数 | 固定 3 天线 | 典型 MIMO 配置 |
| 子载波数 | 固定 56 子载波 | 20MHz 802.11n/ac |
| 频率范围 | 5.21 GHz | WiFi 5GHz 频段 |
| 相位范围 | [-π, π] | `np.angle()` 输出范围 |
| 幅度范围 | 无显式限制 | 取决于路径累加结果 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **添加命令行参数支持**
   ```python
   # 建议添加
   parser.add_argument('--frames', type=int, default=1000)
   parser.add_argument('--output-dir', type=str, default=None)
   parser.add_argument('--seed', type=int, default=42)
   ```

2. **输出压缩支持**
   ```python
   # 建议添加 JSON 压缩选项
   import gzip
   with gzip.open('sample_csi_data.json.gz', 'wt') as f:
       json.dump(csi_data, f)
   ```

3. **版本兼容性检查**
   ```python
   # 建议添加 NumPy 版本警告
   import numpy as np
   if np.__version__ != EXPECTED_NUMPY_VERSION:
       warnings.warn(f"NumPy version mismatch: {np.__version__}")
   ```

#### 6.3.2 中优先级

4. **增量生成支持**
   - 支持从中间状态恢复生成
   - 适用于需要生成大量数据的场景

5. **并行生成**
   - 使用多进程加速帧生成
   - 注意保持确定性（固定任务分配）

6. **更多信道模型**
   - 添加室外模型
   - 添加不同房间大小模型

#### 6.3.3 低优先级

7. **可视化输出**
   - 生成 CSI 时频图
   - 生成多径剖面图

8. **格式多样化**
   - 支持 HDF5 格式输出
   - 支持二进制格式输出

### 6.4 测试覆盖建议

当前模块缺乏直接测试，建议添加：

```python
# 建议测试用例
def test_determinism():
    """验证两次运行产生相同输出"""
    pass

def test_output_structure():
    """验证输出 JSON 结构正确"""
    pass

def test_frame_count():
    """验证生成正确帧数"""
    pass

def test_amplitude_phase_shapes():
    """验证幅度相位矩阵形状"""
    pass
```

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| **CSI** | Channel State Information，信道状态信息 |
| **OFDM** | Orthogonal Frequency Division Multiplexing，正交频分复用 |
| **MIMO** | Multiple-Input Multiple-Output，多输入多输出 |
| **多径传播** | 信号通过多条路径到达接收机的现象 |
| **子载波** | OFDM 系统中独立的正交载波 |
| **确定性** | 给定相同输入，总是产生相同输出 |

### 7.2 参考文档

- 模块内联文档（lines 1-42）
- `v1/data/proof/sample_csi_meta.json` — 完整参数文档
- `v1/data/proof/verify.py` — 验证逻辑

### 7.3 文件统计

| 指标 | 值 |
|------|-----|
| 代码行数 | 324 行 |
| 函数数量 | 4 个 |
| 输出文件大小 | ~10 MB (sample_csi_data.json) |
| 生成帧数 | 1000 帧 |
| 随机种子 | 42 |

---

*文档结束*
