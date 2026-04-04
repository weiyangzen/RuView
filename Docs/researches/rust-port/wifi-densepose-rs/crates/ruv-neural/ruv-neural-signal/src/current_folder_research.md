# ruv-neural-signal 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-signal` 是 rUv Neural 生态系统的**数字信号处理核心 crate**，专门处理多通道神经时间序列数据（MEG、OPM、EEG）。该 crate 位于数据流管道的核心位置：

```
传感器数据采集 → [ruv-neural-signal: 预处理/滤波/特征提取] → 脑图构建 → 拓扑分析 → 解码
```

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **滤波处理** | Butterworth IIR 滤波器（带通、陷波、高通、低通），采用 SOS（二阶节）形式保证数值稳定性 |
| **频谱分析** | Welch 方法 PSD、STFT、频带功率、谱熵、峰值频率检测 |
| **希尔伯特变换** | FFT -based 解析信号计算，提取瞬时相位和幅度包络 |
| **伪影检测/剔除** | 眼眨、肌肉伪影、心电伪影的检测与线性插值修复 |
| **连通性分析** | 相位锁定值(PLV)、相干度、虚部相干、幅度包络相关 |
| **预处理管道** | 可配置的多阶段处理流水线（Builder 模式） |

### 1.3 目标数据类型

- **输入**: `MultiChannelTimeSeries`（来自 `ruv-neural-core`）
- **采样率**: 支持任意采样率（典型值 500-2000 Hz）
- **通道数**: 无硬性限制（典型 16-256 通道）

---

## 2. 功能点目的

### 2.1 模块功能矩阵

| 模块 | 文件 | 核心功能 | 算法/方法 |
|------|------|---------|-----------|
| `filter` | `filter.rs` (511 lines) | 数字滤波 | Butterworth IIR (SOS), 零相位 filtfilt |
| `spectral` | `spectral.rs` (303 lines) | 频谱分析 | Welch PSD, STFT, Hann 窗 |
| `hilbert` | `hilbert.rs` (146 lines) | 解析信号 | FFT-based Hilbert, 线程本地 FFT 规划器缓存 |
| `artifact` | `artifact.rs` (391 lines) | 伪影处理 | 阈值检测 + 线性插值修复 |
| `connectivity` | `connectivity.rs` (523 lines) | 连通性度量 | PLV, Coherence, ImCoh, AEC |
| `preprocessing` | `preprocessing.rs` (252 lines) | 预处理管道 | Builder 模式多阶段流水线 |

### 2.2 各功能点详细说明

#### 2.2.1 滤波模块 (`filter.rs`)

**目的**: 去除噪声和提取特定频带信号

**支持的滤波器类型**:
- `BandpassFilter`: 带通滤波（级联高通+低通）
- `NotchFilter`: 陷波滤波（去除工频 50/60 Hz）
- `HighpassFilter`: 高通滤波
- `LowpassFilter`: 低通滤波

**关键技术**:
- 双线性变换（Bilinear Transform）进行模拟到数字转换
- 频率预畸变（Prewarping）处理
- 正向-反向滤波（filtfilt）实现零相位失真

#### 2.2.2 频谱分析模块 (`spectral.rs`)

**目的**: 分析信号频域特征

**功能函数**:
- `compute_psd()`: Welch 方法功率谱密度估计
- `compute_stft()`: 短时傅里叶变换（时频图）
- `band_power()`: 特定频带功率积分
- `spectral_entropy()`: 谱熵（信号复杂度度量）
- `peak_frequency()`: 峰值频率检测

#### 2.2.3 希尔伯特变换模块 (`hilbert.rs`)

**目的**: 提取解析信号用于相位分析

**算法流程**:
1. FFT 变换到频域
2. 零化负频率，正频率乘以 2
3. IFFT 回到时域得到解析信号
4. 提取瞬时幅度 `|z(t)|` 和瞬时相位 `arg(z(t))`

**性能优化**: 使用线程本地存储（TLS）缓存 `FftPlanner`，避免重复创建 FFT 计划

#### 2.2.4 伪影检测模块 (`artifact.rs`)

**目的**: 自动检测并修复生理/环境伪影

**检测算法**:

| 伪影类型 | 检测方法 | 参数 |
|---------|---------|------|
| 眼眨 | 低通 5 Hz + 幅度阈值 (mean + 3σ) | 50ms 边界扩展 |
| 肌肉 | 高通 30 Hz + 滑动窗口 RMS 阈值 | 25ms 边界扩展 |
| 心电 | Pan-Tompkins 简化版（5-15 Hz 带通 + 微分平方 + 移动积分） | 200ms 不应期 |

**修复方法**: 线性插值（`reject_artifacts()`）

#### 2.2.5 连通性分析模块 (`connectivity.rs`)

**目的**: 量化通道间功能连接强度

**连通性指标**:

| 指标 | 公式/方法 | 特点 |
|------|----------|------|
| PLV | \|mean(exp(j·Δφ))\| | 相位同步，对幅度不敏感 |
| Coherence | \|S_ab\|²/(S_aa·S_bb) | 经典相干，Welch 估计 |
| Imaginary Coherence | Im(S_ab)/√(S_aa·S_bb) | 抗容积传导伪影 |
| AEC | corr(\|z_a\|, \|z_b\|) | 幅度包络相关 |

**优化策略**: `compute_all_pairs()` 预计算所有通道的解析信号/包络，避免 O(N²) 重复 FFT

#### 2.2.6 预处理管道模块 (`preprocessing.rs`)

**目的**: 提供可配置的标准化处理流程

**默认管道**:
1. 50 Hz 陷波（带宽 2 Hz）- 去除工频干扰
2. 1-200 Hz 带通（4 阶）- 提取神经信号频带
3. 伪影剔除（眼眨 + 肌肉）

**使用模式**: Builder 模式支持自定义管道组装

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 二阶节 (SecondOrderSection)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SecondOrderSection {
    pub b0: f64,  // 分子系数
    pub b1: f64,
    pub b2: f64,
    pub a1: f64,  // 分母系数（a0 归一化为 1）
    pub a2: f64,
}
```

**传递函数**: H(z) = (b0 + b1·z⁻¹ + b2·z⁻²) / (1 + a1·z⁻¹ + a2·z⁻²)

**实现形式**: Direct Form II Transposed（节省延迟单元）

#### 3.1.2 滤波器结构

```rust
pub struct BandpassFilter {
    pub order: usize,
    pub low_hz: f64,
    pub high_hz: f64,
    pub sample_rate: f64,
    hp_sections: Vec<SecondOrderSection>,  // 高通节
    lp_sections: Vec<SecondOrderSection>,  // 低通节
}
```

#### 3.1.3 连通性指标枚举

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum ConnectivityMetric {
    Plv,  // Phase Locking Value
    Aec,  // Amplitude Envelope Correlation
}
```

### 3.2 关键流程

#### 3.2.1 零相位滤波流程 (`apply_sos_filtfilt`)

```
输入信号
    ↓
正向通过所有 SOS 节
    ↓
信号反转
    ↓
反向通过所有 SOS 节
    ↓
信号反转（恢复原序）
    ↓
输出（零相位失真）
```

**数学原理**: 正向滤波相位响应 φ(ω)，反向滤波相位响应 -φ(ω)，总响应 φ(ω) - φ(ω) = 0

#### 3.2.2 Hilbert 变换流程

```
实信号 x[n]
    ↓
FFT → X[k]
    ↓
频域处理:
  - DC (k=0): ×1
  - 正频 (1≤k<n/2): ×2
  - 奈奎斯特 (k=n/2, n even): ×1
  - 负频 (k>n/2): ×0
    ↓
IFFT → z[n] (解析信号)
    ↓
|z[n]| = 瞬时幅度
arg(z[n]) = 瞬时相位
```

#### 3.2.3 Welch PSD 估计流程

```
信号分段（50% 重叠）
    ↓
每段加 Hann 窗
    ↓
FFT 计算周期图
    ↓
所有段周期图平均
    ↓
功率归一化 (/(N·fs·窗功率))
    ↓
输出 (频率, PSD) 对
```

#### 3.2.4 PLV 计算流程

```
信号 A, B
    ↓
带通滤波（指定频带）
    ↓
Hilbert 变换 → 解析信号
    ↓
提取瞬时相位 φ_a(t), φ_b(t)
    ↓
计算相位差 Δφ = φ_a - φ_b
    ↓
PLV = |mean(exp(j·Δφ))|
```

### 3.3 性能优化策略

| 优化点 | 实现方式 | 效果 |
|-------|---------|------|
| FFT 计划缓存 | 线程本地 `RefCell<FftPlanner>` | 避免重复规划 FFT |
| 连通性矩阵计算 | 预计算所有通道解析信号 | O(N) FFT 而非 O(N²) |
| 零相位滤波 | filtfilt 双次处理 | 无相位失真 |
| SIMD 预留 | `features = ["simd"]` | 未来扩展 |

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构

```
ruv-neural-signal/src/
├── lib.rs              (31 lines) - 模块导出与公共 API
├── filter.rs           (511 lines) - 数字滤波器实现
├── spectral.rs         (303 lines) - 频谱分析
├── hilbert.rs          (146 lines) - 希尔伯特变换
├── artifact.rs         (391 lines) - 伪影检测/修复
├── connectivity.rs     (523 lines) - 连通性度量
└── preprocessing.rs    (252 lines) - 预处理管道
```

### 4.2 关键代码路径

#### 4.2.1 滤波器设计路径

```
filter.rs:164-181  design_butterworth_lowpass()
    ↓
filter.rs:79-86   butterworth_poles() - 计算模拟原型极点
    ↓
filter.rs:88-91   prewarp() - 频率预畸变
    ↓
filter.rs:95-126  design_lowpass_sos() - 双线性变换设计 SOS
```

#### 4.2.2 伪影检测路径

```
artifact.rs:28-75   detect_eye_blinks()
    ↓
filter.rs:363-379   LowpassFilter::apply(5 Hz)
    ↓
artifact.rs:37-68   幅度阈值检测
    ↓
artifact.rs:271-302 merge_ranges_with_padding() - 合并重叠区域
```

#### 4.2.3 连通性矩阵路径

```
connectivity.rs:296-369  compute_all_pairs()
    ↓
connectivity.rs:313-343  PLV 分支: 预计算解析信号
    ↓
connectivity.rs:345-365  AEC 分支: 预计算幅度包络
    ↓
connectivity.rs:371-399  pearson_correlation() - 皮尔逊相关
```

#### 4.2.4 预处理管道路径

```
preprocessing.rs:52-58   PreprocessingPipeline::default_pipeline()
    ↓
preprocessing.rs:65-68   add_notch(50 Hz, 2 Hz)
    ↓
preprocessing.rs:76-79   add_bandpass(1-200 Hz, order 4)
    ↓
preprocessing.rs:93-146  process() - 顺序执行各阶段
    ↓
preprocessing.rs:126-141 ArtifactRejection 阶段
```

### 4.3 测试覆盖

| 模块 | 测试数量 | 关键测试 |
|------|---------|---------|
| filter.rs | 6 | 带通/陷波/高低通频率响应验证 |
| spectral.rs | 5 | PSD 峰值检测、谱熵、STFT 维度 |
| hilbert.rs | 3 | cos→sin 变换、恒定幅度验证 |
| artifact.rs | 3 | 眼眨检测、插值修复、心电峰值 |
| connectivity.rs | 4 | PLV=1 自相关、矩阵对称性 |
| preprocessing.rs | 3 | 管道执行、空数据处理 |

---

## 5. 依赖与外部交互

### 5.1 依赖关系图

```
ruv-neural-signal
├── 外部依赖
│   ├── rustfft          (FFT 实现)
│   ├── num-complex      (复数运算)
│   ├── num-traits       (数值 trait)
│   ├── ndarray          (n 维数组)
│   ├── serde            (序列化)
│   └── tracing          (日志追踪)
├── 内部依赖
│   └── ruv-neural-core  (核心类型定义)
│       ├── signal.rs    (MultiChannelTimeSeries, FrequencyBand)
│       ├── error.rs     (RuvNeuralError)
│       └── traits.rs    (SignalProcessor trait)
└── 被依赖
    ├── ruv-neural-cli   (pipeline 命令)
    ├── ruv-neural-graph (连通性矩阵构建)
    └── tests/           (集成测试)
```

### 5.2 核心外部类型

#### 5.2.1 MultiChannelTimeSeries

**来源**: `ruv-neural-core/src/signal.rs:8-20`

```rust
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,  // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,
}
```

#### 5.2.2 FrequencyBand

**来源**: `ruv-neural-core/src/signal.rs:73-94`

```rust
pub enum FrequencyBand {
    Delta,      // 1-4 Hz
    Theta,      // 4-8 Hz
    Alpha,      // 8-13 Hz
    Beta,       // 13-30 Hz
    Gamma,      // 30-100 Hz
    HighGamma,  // 100-200 Hz
    Custom { low_hz: f64, high_hz: f64 },
}
```

### 5.3 跨 crate 调用示例

#### 5.3.1 CLI Pipeline 调用

**来源**: `ruv-neural-cli/src/commands/pipeline.rs:37-44`

```rust
use ruv_neural_signal::filter::{BandpassFilter, SignalProcessor};

let filter = BandpassFilter::new(4, 1.0, 100.0, sample_rate);
let filtered: Vec<Vec<f64>> = raw_data
    .iter()
    .map(|ch| filter.process(ch))
    .collect();
```

#### 5.3.2 集成测试调用

**来源**: `tests/integration.rs:107-137`

```rust
use ruv_neural_signal::{compute_all_pairs, ConnectivityMetric};

let matrix = compute_all_pairs(&channels, &ConnectivityMetric::PhaseLockingValue);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **NaN/Inf 污染** | 中 | `contains_non_finite()` 检查存在但可能遗漏边界情况 |
| **FFT 规划器线程安全** | 低 | `RefCell` 非线程安全，但 TLS 保证每线程独立 |
| **内存分配** | 中 | 每次滤波都分配新 Vec，高频调用 GC 压力大 |
| **硬编码阈值** | 中 | 伪影检测阈值 (mean + 3σ) 可能不适合所有信号 |
| **心电检测简化** | 低 | Pan-Tompkins 简化版可能漏检异常心律 |

### 6.2 边界条件

| 边界 | 处理方式 | 代码位置 |
|------|---------|---------|
| 空信号 | 返回空结果 | 各函数早期返回 |
| 单点信号 | 滤波器直通 | `apply_sos_filtfilt()` 空检查 |
| 极小采样率 | 无显式检查 | 依赖 `prewarp()` 数值稳定性 |
| 极大通道数 | O(N²) 矩阵 | `compute_all_pairs()` 内存线性增长 |
| 频带边界 | 闭区间 [low, high] | `band_power()` 过滤条件 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **零拷贝处理**: 使用 `ndarray::ArrayViewMut` 避免中间 Vec 分配
   ```rust
   // 当前
   let filtered = bp.apply(&signal[..n]);  // 新分配
   
   // 建议
   bp.apply_in_place(&mut signal);  // 原地处理
   ```

2. **并行化**: 多通道处理使用 `rayon` 并行迭代
   ```rust
   use rayon::prelude::*;
   
   let filtered: Vec<Vec<f64>> = data
       .par_iter()  // 并行
       .map(|ch| bp.apply(ch))
       .collect();
   ```

3. **SIMD 加速**: 实现 `std::simd` 加速 SOS 滤波内循环

#### 6.3.2 功能增强

1. **自适应阈值**: 伪影检测使用鲁棒统计（中位数 + MAD）替代 mean + std
   ```rust
   let median = abs_signal.median();
   let mad = abs_signal.mad();  // 中位数绝对偏差
   let threshold = median + 3.0 * 1.4826 * mad;  // 正态分布一致估计
   ```

2. **多频带 PLV**: `compute_all_pairs` 支持同时计算多频带连通性

3. **增量处理**: 支持流式数据分块处理，降低延迟

#### 6.3.3 代码质量

1. **错误处理细化**: 区分可恢复错误（如空输入）和编程错误
2. **文档完善**: 添加更多数学公式和参考文献
3. **基准测试扩展**: 添加与 SciPy 的对比基准

### 6.4 安全考虑

| 方面 | 现状 | 建议 |
|------|------|------|
| 除零保护 | 有（1e-30 阈值） | 统一使用 `f64::EPSILON` |
| 索引越界 | 有边界检查 | 使用 `get_unchecked` 释放性能（unsafe） |
| 数值溢出 | 未显式处理 | 添加 `checked_add` 调试断言 |

---

## 7. 总结

`ruv-neural-signal` 是一个设计精良的神经信号处理 crate，具有以下特点：

**优势**:
- 算法实现准确（Butterworth SOS、Welch PSD、FFT Hilbert）
- 零相位滤波保证时序分析准确性
- Builder 模式管道易于配置
- 充分的单元测试覆盖

**适用场景**:
- 实时/近实时神经信号预处理
- 脑功能连通性分析
- 伪影自动检测与修复

**使用注意**:
- 注意采样率与滤波器参数的兼容性
- 伪影检测阈值可能需要针对具体数据调优
- 大规模数据考虑内存分配优化
