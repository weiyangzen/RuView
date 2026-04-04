# sample_csi_meta.json 研究文档

## 场景与职责

`sample_csi_meta.json` 是 WiFi-DensePose 项目中 **Proof-of-Reality** 验证体系的核心元数据文件。该文件记录了用于管道验证的合成 CSI（Channel State Information）参考信号的完整生成参数，确保信号的可重现性和可验证性。

### 核心职责

1. **参数文档化**：完整记录合成 CSI 信号的生成参数，包括系统参数、多径信道模型、人体运动调制参数
2. **可重现性保证**：通过记录 numpy 种子值（seed=42）和所有确定性参数，使任何第三方都能独立复现相同的信号
3. **验证支持**：为 `verify.py` 脚本提供信号元数据，支持管道确定性验证
4. **透明度声明**：明确声明信号为合成生成（`is_synthetic: true`），避免与真实捕获数据混淆

### 使用场景

- **开发测试**：为 CSI 处理管道提供已知输入，验证算法正确性
- **回归测试**：检测代码变更是否影响处理管道的数值输出
- **信任验证**：作为 "Trust Kill Switch" 机制的一部分，证明管道代码的真实性

---

## 功能点目的

### 1. 系统参数定义

```json
"system_parameters": {
  "num_antennas": 3,
  "num_subcarriers": 56,
  "sampling_rate_hz": 100,
  "duration_s": 10.0,
  "center_frequency_hz": 5210000000.0,
  "subcarrier_spacing_hz": 312500.0,
  "total_frames": 1000
}
```

**目的**：
- 定义模拟的 WiFi 系统配置，模拟 802.11n/ac 标准
- 3 天线、56 子载波对应典型的 20MHz 带宽 WiFi 配置
- 100 Hz 采样率、10 秒持续时间生成 1000 帧数据
- 5.21 GHz 中心频率对应 WiFi 5GHz 频段信道 42

### 2. 多径信道模型

```json
"multipath_channel": {
  "num_paths": 5,
  "path_delays_ns": [0.0, 15.0, 42.0, 78.0, 120.0],
  "path_amplitudes": [1.0, 0.6, 0.35, 0.18, 0.08],
  "path_phase_offsets_rad": [...]
}
```

**目的**：
- 模拟室内多径传播环境（5 条路径）
- 路径延迟和幅度基于典型室内场景建模
- 路径幅度随延迟递减（符合物理规律）
- 每路径每天线的相位偏移使用 seed=42 生成后固定

### 3. 人体运动信号调制

```json
"human_motion_signals": {
  "breathing": {
    "frequency_hz": 0.3,
    "modulation_depth": 0.02,
    "per_antenna_phase_offsets_rad": [...]
  },
  "walking": {
    "frequency_hz": 1.2,
    "modulation_depth": 0.08,
    "per_antenna_phase_offsets_rad": [...]
  }
}
```

**目的**：
- **呼吸信号**：0.3 Hz 对应成年人静息呼吸频率（12-20 次/分钟）
- **行走信号**：1.2 Hz 对应典型步态频率（1.0-1.4 Hz 范围）
- 调制深度反映 CSI 幅度变化程度（呼吸 2%，行走 8%）
- 每天线相位偏移模拟信号在不同天线上的相位差异

---

## 具体技术实现

### 生成公式

```
CSI[a,k,t] = sum_p { 
  A_p * exp(j*(2*pi*f_k*tau_p + phi_{p,a})) 
  * (1 + d_breathe * sin(2*pi*0.3*t + psi_breathe_a)) 
  * (1 + d_walk * sin(2*pi*1.2*t + psi_walk_a)) 
}
```

**公式解析**：
- `a`: 天线索引 (0-2)
- `k`: 子载波索引 (0-55)
- `t`: 时间（秒）
- `p`: 多径路径索引 (0-4)
- `A_p`: 路径 p 的幅度
- `f_k`: 子载波 k 的频率
- `tau_p`: 路径 p 的延迟（秒）
- `phi_{p,a}`: 路径 p 在天线 a 上的相位偏移
- `d_breathe/d_walk`: 呼吸/行走调制深度
- `psi_breathe_a/psi_walk_a`: 天线 a 上的运动相位偏移

### 确定性保证机制

```json
"determinism_guarantee": "All parameters are derived from numpy.random.RandomState(42) at script initialization. The generation loop itself uses NO randomness."
```

**实现细节**：
1. **初始化阶段**：使用 `np.random.RandomState(42)` 生成所有随机参数（相位偏移等）
2. **生成阶段**：仅使用固定的数学公式计算 CSI 值，不再引入随机性
3. **跨平台一致性**：相同 numpy 版本下，任何平台都能生成位级一致的结果

---

## 关键代码路径与文件引用

### 生成端代码

| 文件路径 | 职责 |
|---------|------|
| `v1/data/proof/generate_reference_signal.py` | 生成合成 CSI 信号和本元数据文件 |
| `v1/data/proof/sample_csi_data.json` | 生成的 1000 帧 CSI 数据（约 10MB） |
| `v1/data/proof/expected_features.sha256` | 预期特征哈希值（验证用） |

### 消费端代码

| 文件路径 | 职责 |
|---------|------|
| `v1/data/proof/verify.py` | 读取元数据，验证管道输出 |
| `v1/src/core/csi_processor.py` | 实际处理 CSI 数据的生产代码 |
| `v1/src/hardware/csi_extractor.py` | CSIData 数据结构定义 |

### 数据流向

```
generate_reference_signal.py
    ├──> sample_csi_data.json (1000 frames)
    └──> sample_csi_meta.json (this file)
            └──> verify.py (读取元数据用于验证)
                    └──> CSIProcessor (实际处理管道)
                            └──> SHA-256 hash comparison
```

---

## 依赖与外部交互

### 直接依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `generate_reference_signal.py` | 生成器 | 创建本文件和对应数据文件 |
| `verify.py` | 消费者 | 读取元数据进行验证 |

### 间接依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `numpy` | 库 | 生成阶段使用 RandomState(42) |
| `v1/src/core/csi_processor.py` | 模块 | 验证时实际处理数据 |
| `v1/src/hardware/csi_extractor.py` | 模块 | CSIData 数据结构 |

### 文件关联图

```
sample_csi_meta.json
    ├── references ──> generate_reference_signal.py (generator_script)
    ├── describes ──> sample_csi_data.json (synthetic data)
    └── used by ──> verify.py (for verification context)
```

---

## 风险、边界与改进建议

### 风险识别

| 风险 | 严重性 | 说明 |
|------|--------|------|
| numpy 版本差异 | 中 | 不同 numpy 版本的随机数生成可能不同，影响可重现性 |
| 浮点精度差异 | 低 | IEEE 754 标准下跨平台一致性较好，但极端情况下可能有差异 |
| 元数据与数据不同步 | 中 | 若重新生成数据但未更新元数据，会导致验证失败 |
| 信号非真实性误解 | 低 | 明确标记 `is_synthetic: true`，但仍需文档说明 |

### 边界条件

1. **参数范围**：
   - 天线数：3（固定）
   - 子载波数：56（固定）
   - 帧数：1000（10秒 @ 100Hz）
   - 多径路径：5 条

2. **数值精度**：
   - 相位偏移：双精度浮点（~15位小数）
   - 时间戳：4位小数精度

3. **验证限制**：
   - 仅验证前 100 帧用于哈希计算（`VERIFICATION_FRAME_COUNT = 100`）
   - 需要 numpy 版本一致性

### 改进建议

1. **版本锁定**：
   ```json
   "numpy_version": "1.24.3",
   "python_version": "3.10.12"
   ```
   建议添加生成时使用的 numpy/python 版本信息，提高可重现性。

2. **扩展元数据**：
   ```json
   "generation_timestamp": "2024-01-15T10:30:00Z",
   "platform": "Linux x86_64",
   "checksum": "sha256:..."
   ```
   添加生成时间戳和平台信息，便于追溯。

3. **参数化验证**：
   当前 `verify.py` 硬编码了部分参数（如 `VERIFICATION_FRAME_COUNT = 100`），建议从元数据读取：
   ```json
   "verification_params": {
     "frame_count": 100,
     "hash_algorithm": "sha256"
   }
   ```

4. **多场景支持**：
   当前仅支持单一合成场景，建议扩展支持：
   - 不同运动模式（跑步、坐下、挥手等）
   - 不同环境（空旷、多障碍物、多人等）
   - 不同信噪比条件

5. **文档化改进**：
   - 添加生成公式的 LaTeX 版本
   - 提供参数可视化图表（多径延迟剖面、运动调制波形等）
   - 添加与真实 CSI 数据的对比说明

---

## 附录：关键参数速查

| 参数 | 值 | 说明 |
|------|-----|------|
| numpy_seed | 42 | 随机数种子 |
| num_antennas | 3 | 天线数量 |
| num_subcarriers | 56 | 子载波数量 |
| sampling_rate_hz | 100 | 采样率 |
| duration_s | 10.0 | 持续时间 |
| total_frames | 1000 | 总帧数 |
| center_frequency_hz | 5.21e9 | 中心频率 (5GHz WiFi) |
| subcarrier_spacing_hz | 312.5e3 | 子载波间隔 |
| breathing_freq_hz | 0.3 | 呼吸频率 |
| walking_freq_hz | 1.2 | 行走频率 |
| num_paths | 5 | 多径路径数 |
