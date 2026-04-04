# ruv-neural-signal Cargo.toml 研究文档

> **研究对象**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/Cargo.toml`  
> **研究范围**: 代码、配置、测试、脚本及实现上下文  
> **执行器**: kimi (k2p5)  
> **时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与作用

`ruv-neural-signal` 是 **rUv Neural** 工作空间中的核心信号处理 crate，专门负责神经磁场数据（MEG、OPM、EEG）的数字信号处理。该 crate 位于 `wifi-densepose-rs` 项目的神经拓扑分析子系统中，为脑连接图构建、拓扑分析和认知状态解码提供底层信号处理能力。

### 1.2 核心职责

| 职责领域 | 具体功能 |
|---------|---------|
| **滤波处理** | Butterworth IIR 滤波器（带通、陷波、高通、低通），SOS（二阶节）形式实现 |
| **频谱分析** | Welch 法功率谱密度估计、STFT、频带功率、谱熵、峰值频率检测 |
| **Hilbert 变换** | FFT -based 解析信号提取，瞬时相位/幅度计算 |
| **伪迹处理** | 眼眨、肌电、心电伪迹检测与线性插值剔除 |
| **连接性分析** | PLV（相位锁定值）、相干、虚部相干、幅度包络相关 |
| **预处理管道** | 可配置的多阶段预处理流水线（Builder 模式） |

### 1.3 在架构中的位置

```
ruv-neural-core (基础类型/错误/Traits)
       ↑
ruv-neural-signal (本 crate) ← 被依赖
       ↑
ruv-neural-graph (脑图构建)
       ↑
ruv-neural-cli (命令行界面)
```

**调用方**:
- `ruv-neural-graph`: 使用 `compute_all_pairs` 构建连接矩阵
- `ruv-neural-cli`: 通过 info 命令展示功能可用性
- 未来可能的 `ruv-neural-embed` / `ruv-neural-decoder`

**被调用方**:
- `ruv-neural-core`: 提供 `MultiChannelTimeSeries`, `FrequencyBand`, `RuvNeuralError` 等基础类型

---

## 2. 功能点目的

### 2.1 Feature 标志

| Feature | 默认 | 用途 |
|---------|------|------|
| `std` | ✅ | 标准库支持（当前仅占位，无实际条件编译） |
| `simd` | ❌ | SIMD 加速处理（当前仅占位，预留扩展） |

**分析**: 当前 feature 设计较为简单，SIMD 标志已预留但未实现。实际代码中未使用 `#[cfg(feature = "simd")]` 条件编译。

### 2.2 模块功能矩阵

| 模块 | 核心类型/函数 | 算法/方法 | 用途 |
|------|--------------|-----------|------|
| `filter` | `BandpassFilter`, `NotchFilter`, `HighpassFilter`, `LowpassFilter` | Butterworth IIR, SOS 级联, filtfilt 零相位 | 频率选择性滤波，去除工频噪声 |
| `spectral` | `compute_psd`, `compute_stft`, `band_power`, `spectral_entropy`, `peak_frequency` | Welch 法, Hann 窗, FFT | 频域特征提取 |
| `hilbert` | `hilbert_transform`, `instantaneous_phase`, `instantaneous_amplitude` | FFT-based 解析信号 | 瞬时特征提取，PLV 计算基础 |
| `artifact` | `detect_eye_blinks`, `detect_muscle_artifact`, `detect_cardiac`, `reject_artifacts` | 阈值检测, Pan-Tompkins 简化版, 线性插值 | 生理伪迹自动检测与修复 |
| `connectivity` | `phase_locking_value`, `coherence`, `imaginary_coherence`, `amplitude_envelope_correlation`, `compute_all_pairs` | PLV, 相干, 虚相干, Pearson 相关 | 跨通道功能连接度量 |
| `preprocessing` | `PreprocessingPipeline` | Builder 模式管道 | 标准化预处理流程 |

---

## 3. 具体技术实现

### 3.1 关键数据结构与算法

#### 3.1.1 二阶节 (SecondOrderSection)

```rust
// File: src/filter.rs:21-28
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SecondOrderSection {
    pub b0: f64,
    pub b1: f64,
    pub b2: f64,
    pub a1: f64,
    pub a2: f64,
}
```

- **传递函数**: `H(z) = (b0 + b1*z^-1 + b2*z^-2) / (1 + a1*z^-1 + a2*z^-2)`
- **实现方式**: Direct Form II Transposed，数值稳定性优于直接型
- **零相位滤波**: `apply_sos_filtfilt` 采用前向-反向两次滤波，消除相位失真

#### 3.1.2 Butterworth 滤波器设计流程

```
butterworth_poles(order)  →  模拟原型极点（s 平面左半圆）
         ↓
prewarp(cutoff, fs)       →  频率预扭曲（双线性变换）
         ↓
design_lowpass_sos() / design_highpass_sos()  →  数字化 SOS
         ↓
cascade SOS sections      →  级联实现高阶滤波器
```

**关键代码路径**: `src/filter.rs:77-201`

#### 3.1.3 Welch 法 PSD 估计

```rust
// File: src/spectral.rs:38-85
pub fn compute_psd(signal: &[f64], sample_rate: f64, window_size: usize) -> (Vec<f64>, Vec<f64>)
```

- **分窗**: 50% 重叠 Hann 窗
- **周期图平均**: 多段平均降低方差
- **缩放**: 考虑窗函数功率和采样率，输出单位为 signal_units²/Hz
- **FFT 规划器缓存**: 使用 `thread_local!` 缓存 `FftPlanner`，避免重复创建

#### 3.1.4 Hilbert 变换实现

```rust
// File: src/hilbert.rs:25-68
pub fn hilbert_transform(signal: &[f64]) -> Vec<Complex<f64>>
```

**算法步骤**:
1. 前向 FFT 将信号转换到频域
2. 零化负频率分量，正频率分量 ×2
3. 逆 FFT 得到解析信号
4. 归一化（rustfft 使用非归一化变换）

**频率域操作** (`src/hilbert.rs:47-56`):
```rust
let half = n / 2;
for k in 1..half {
    spectrum[k] *= 2.0;  // 正频率 ×2
}
for k in (half + 1)..n {
    spectrum[k] = Complex::new(0.0, 0.0);  // 负频率置零
}
```

#### 3.1.5 伪迹检测算法

**眼眨检测** (`src/artifact.rs:28-75`):
- 5Hz 低通滤波提取慢变分量
- 绝对值信号均值+3σ 阈值
- 50ms 边界扩展与范围合并

**肌电检测** (`src/artifact.rs:87-142`):
- 30Hz 高通滤波提取高频分量
- 50ms 滑动窗 RMS 计算
- 均值+3σ 阈值检测

**心电检测** (`src/artifact.rs:154-218`):
- 5-15Hz 带通滤波（QRS 复杂波形频段）
- 差分-平方-移动积分（简化 Pan-Tompkins）
- 200ms 不应期避免重复检测

#### 3.1.6 连接性度量

**PLV 计算** (`src/connectivity.rs:64-99`):
```rust
PLV = |mean(exp(j * (phase_a - phase_b)))|
```
- 先带通滤波，再 Hilbert 变换提取相位
- 相位差复指数的平均模值
- 1.0 表示完全同步，0.0 表示无同步

**相干计算** (`src/connectivity.rs:109-171`):
- Welch 法估计互功率谱 `S_ab` 和自功率谱 `S_aa`, `S_bb`
- `Coh(f) = |S_ab(f)|² / (S_aa(f) * S_bb(f))`

**虚相干** (`src/connectivity.rs:182-244`):
- `ImCoh(f) = Im(S_ab(f)) / sqrt(S_aa(f) * S_bb(f))`
- 对容积传导伪迹鲁棒（零滞后相关为纯实数）

**全对连接矩阵** (`src/connectivity.rs:296-369`):
- 预计算优化：每个通道只进行一次滤波和 Hilbert 变换
- 支持 PLV 和 AEC 两种度量
- 对称矩阵，对角线为 1.0

### 3.2 预处理管道实现

```rust
// File: src/preprocessing.rs:34-37
pub struct PreprocessingPipeline {
    stages: Vec<PipelineStage>,
    sample_rate: f64,
}

enum PipelineStage {
    Notch(NotchFilter),
    Bandpass(BandpassFilter),
    ArtifactRejection,
}
```

**默认管道** (`src/preprocessing.rs:52-58`):
1. 50Hz 陷波（工频噪声，带宽 2Hz）
2. 1-200Hz 带通（4 阶 Butterworth）
3. 伪迹剔除（眼眨 + 肌电）

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构

```
src/
├── lib.rs           # 模块导出与 crate 文档
├── filter.rs        # 511 行 - IIR 滤波器实现
├── spectral.rs      # 303 行 - 频谱分析
├── hilbert.rs       # 146 行 - Hilbert 变换
├── artifact.rs      # 391 行 - 伪迹检测与剔除
├── connectivity.rs  # 523 行 - 连接性度量
└── preprocessing.rs # 252 行 - 预处理管道

benches/
└── benchmarks.rs    # 105 行 - Criterion 性能基准
```

### 4.2 核心算法代码行号

| 功能 | 文件 | 行号范围 |
|------|------|---------|
| SOS 滤波器应用 | `filter.rs` | 32-47 |
| filtfilt 零相位实现 | `filter.rs` | 52-75 |
| Butterworth 极点计算 | `filter.rs` | 79-86 |
| 双线性变换 SOS 设计 | `filter.rs` | 95-161 |
| Welch PSD | `spectral.rs` | 38-85 |
| STFT | `spectral.rs` | 97-147 |
| Hilbert 变换 | `hilbert.rs` | 25-68 |
| 眼眨检测 | `artifact.rs` | 28-75 |
| 肌电检测 | `artifact.rs` | 87-142 |
| 心电检测 | `artifact.rs` | 154-218 |
| 伪迹插值剔除 | `artifact.rs` | 231-268 |
| PLV 计算 | `connectivity.rs` | 64-99 |
| 相干计算 | `connectivity.rs` | 109-171 |
| 虚相干计算 | `connectivity.rs` | 182-244 |
| 全对连接矩阵 | `connectivity.rs` | 296-369 |
| 管道处理 | `preprocessing.rs` | 93-146 |

### 4.3 测试覆盖

每个模块包含内联 `#[cfg(test)]` 测试：

| 模块 | 测试数量 | 关键测试 |
|------|---------|---------|
| `filter` | 6 | 带通通带/阻带测试、陷波测试、空信号处理 |
| `spectral` | 5 | PSD 峰值频率、谱熵白噪声 vs 纯音、STFT 维度 |
| `hilbert` | 3 | cos→sin 变换验证、恒定幅度包络 |
| `artifact` | 3 | 眼眨检测、插值验证、心电峰值 |
| `connectivity` | 4 | PLV 相同信号=1、无关信号低 PLV、相干、矩阵对称性 |
| `preprocessing` | 3 | 管道流程、空数据错误处理、自定义管道 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖解析

```toml
[dependencies]
ruv-neural-core = { workspace = true }  # 内部核心类型
ndarray = { workspace = true }           # 多维数组（当前代码中未直接使用）
rustfft = { workspace = true }           # FFT 实现
num-complex = { workspace = true }       # 复数类型
num-traits = { workspace = true }        # 数值 trait
serde = { workspace = true }             # 序列化
tracing = { workspace = true }           # 日志追踪（当前代码中未使用）

[dev-dependencies]
approx = { workspace = true }            # 浮点近似比较
rand = { workspace = true }              # 随机数生成（benchmark）
criterion = { workspace = true }         # 性能基准测试
```

### 5.2 依赖使用分析

| 依赖 | 实际使用 | 说明 |
|------|---------|------|
| `ruv-neural-core` | ✅ 大量使用 | `MultiChannelTimeSeries`, `FrequencyBand`, `RuvNeuralError`, `TimeFrequencyMap` |
| `rustfft` | ✅ 核心依赖 | `FftPlanner`, FFT/IFFT 处理 |
| `num-complex` | ✅ 核心依赖 | `Complex<f64>` 类型 |
| `num-traits` | ⚠️ 间接使用 | 通过 `num-complex` 使用，代码中未直接引用 |
| `serde` | ✅ 使用 | `SecondOrderSection` 及滤波器类型的 `Serialize/Deserialize` |
| `ndarray` | ❌ 未使用 | 已声明但代码中使用原生 `Vec<Vec<f64>>` |
| `tracing` | ❌ 未使用 | 已声明但代码中无 `tracing::` 调用 |

### 5.3 工作空间依赖版本

```toml
# 来自 rust-port/wifi-densepose-rs/crates/ruv-neural/Cargo.toml
rustfft = "6.1"
num-complex = "0.4"
num-traits = "0.2"
ndarray = { version = "0.15", features = ["serde"] }
serde = { version = "1.0", features = ["derive"] }
tracing = "0.1"
```

### 5.4 外部 trait 实现

| 类型 | 实现 Trait | 用途 |
|------|-----------|------|
| `BandpassFilter` | `SignalProcessor` | 统一滤波器接口 |
| `NotchFilter` | `SignalProcessor` | 统一滤波器接口 |
| `HighpassFilter` | `SignalProcessor` | 统一滤波器接口 |
| `LowpassFilter` | `SignalProcessor` | 统一滤波器接口 |

**注意**: `SignalProcessor` trait 在 `ruv-neural-core` 中定义，但本 crate 中定义的滤波器实现的是本地 trait（`src/filter.rs:13-16`），而非 core 中的 trait。这是一个设计不一致点。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险类别 | 具体描述 | 严重程度 |
|---------|---------|---------|
| **未使用依赖** | `ndarray` 和 `tracing` 已声明但未使用，增加编译时间和维护负担 | 低 |
| **Trait 不一致** | 本地 `SignalProcessor` trait 与 `ruv-neural-core::traits::SignalProcessor` 不兼容 | 中 |
| **SIMD 占位** | `simd` feature 已定义但无实现，可能导致用户混淆 | 低 |
| **硬编码参数** | 伪迹检测阈值（3σ, 0.5σ）和窗口大小（50ms, 150ms）硬编码 | 中 |
| **NaN 处理** | `connectivity.rs` 中有 NaN/Inf 检查，但其他模块（如 `filter.rs`）缺乏 | 中 |
| **FFT 规划器竞争** | `thread_local!` FFT 规划器在单线程内安全，但多线程场景下每个线程独立缓存 | 低 |

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|---------|---------|
| 空信号输入 | 返回空向量 | 合理，但某些函数可能 panic（已检查） |
| 单样本输入 | 滤波器可能产生异常输出 | 未明确处理 |
| 极高采样率 | 双线性变换频率扭曲严重 | 预扭曲公式在 `fs >> fc` 时数值稳定 |
| 非有限值输入 | `connectivity.rs` 返回 0.0，其他模块未检查 | 可能导致 NaN 传播 |
| 内存限制 | 长信号 filtfilt 需要 2×内存（前向+后向） | 大信号可能 OOM |

### 6.3 改进建议

#### 短期（维护性）

1. **清理未使用依赖**
   ```toml
   # 考虑移除或实际使用
   ndarray = { workspace = true, optional = true }  # 改为 optional
   tracing = { workspace = true }  # 添加日志或移除
   ```

2. **统一 SignalProcessor trait**
   ```rust
   // 在 filter.rs 中
   use ruv_neural_core::traits::SignalProcessor;
   
   // 或者 core 中的 trait 应接受 &[f64] 而非 &MultiChannelTimeSeries
   ```

3. **添加更多日志**
   ```rust
   use tracing::{debug, warn};
   
   if contains_non_finite(signal) {
       warn!("Signal contains non-finite values, returning empty result");
       return Vec::new();
   }
   ```

#### 中期（功能性）

4. **可配置伪迹检测参数**
   ```rust
   pub struct ArtifactDetectionConfig {
       pub eye_blink_threshold_sigma: f64,  // 默认 3.0
       pub muscle_window_ms: f64,           // 默认 50.0
       pub cardiac_refractory_ms: f64,      // 默认 200.0
   }
   ```

5. **实现 SIMD 加速**
   - 使用 `std::simd` (Rust 1.64+) 或 `packed_simd`
   - 优先加速 SOS 滤波器循环和 FFT 后处理

6. **流式处理支持**
   ```rust
   pub struct StreamingFilter {
       sos: Vec<SecondOrderSection>,
       state: Vec<[f64; 2]>,  // 每个 SOS 的 w1, w2 状态
   }
   ```

#### 长期（架构）

7. **ndarray 迁移**
   - 将 `Vec<Vec<f64>>` 迁移到 `ndarray::Array2<f64>`
   - 利用 ndarray 的 BLAS/LAPACK 集成加速矩阵运算

8. **GPU 加速**
   - 大规模连接矩阵计算可考虑 CUDA/OpenCL
   - 使用 `cust` 或 `rust-gpu`  crate

9. **WASM 兼容性**
   - 当前 `rustfft` 支持 no_std（需 `default-features = false`）
   - 添加 `no_std` 支持以适配 `ruv-neural-wasm`

### 6.4 测试建议

| 测试类型 | 建议 |
|---------|------|
| 模糊测试 | 使用 `proptest` 生成随机信号，验证输出有限性 |
| 基准回归 | 在 CI 中运行 `cargo bench`，检测性能退化 |
| 数值精度 | 与 SciPy `scipy.signal` 结果对比验证 |
| 内存安全 | 使用 `miri` 检测未定义行为 |
| 并发安全 | 测试多线程 FFT 规划器使用场景 |

---

## 7. 总结

`ruv-neural-signal` 是一个设计良好的神经信号处理 crate，实现了从滤波到连接性分析的完整 pipeline。代码质量较高，包含完善的文档注释和单元测试。主要技术亮点包括：

1. **数值稳定性**: SOS 形式和 filtfilt 零相位滤波
2. **性能优化**: 线程本地 FFT 规划器缓存、连接矩阵预计算
3. **算法完整性**: 覆盖主流神经信号处理方法

主要改进方向为清理未使用依赖、统一 trait 设计、以及添加更多可配置参数。
