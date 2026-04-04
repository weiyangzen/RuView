# ruv-neural-signal Benchmarks 研究文档

## 概述

本文档详细分析 `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/benches/` 目录下的基准测试代码，该目录包含使用 Criterion.rs 框架编写的性能测试套件。

**目标目录**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/benches/`  
**核心文件**: `benchmarks.rs` (105 行)  
**研究执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与目标

该 benchmarks 目录是 `ruv-neural-signal` crate 的性能测试基础设施，负责：

1. **性能回归检测**: 监测关键信号处理算法的性能变化
2. **算法优化验证**: 为 SIMD 优化、算法改进提供量化依据
3. **容量规划**: 确定系统可处理的数据规模（通道数、采样点数）
4. **性能特征分析**: 识别计算瓶颈，指导并行化策略

### 1.2 测试范围

基准测试覆盖三个核心计算密集型功能：

| 功能模块 | 测试函数 | 被测算法 | 典型应用场景 |
|---------|---------|---------|-------------|
| Hilbert 变换 | `bench_hilbert_transform` | FFT-based 解析信号计算 | 瞬时相位/幅度提取 |
| 功率谱密度 | `bench_compute_psd` | Welch 方法 PSD 估计 | 频域特征提取 |
| 连通性矩阵 | `bench_connectivity_matrix` | PLV 全通道对计算 | 脑网络功能连接分析 |

### 1.3 执行上下文

```
调用链:
cargo bench → Criterion.rs → benches/benchmarks.rs
                ↓
         被测 crate 的 pub 函数
                ↓
         ruv-neural-core 类型支持
```

---

## 2. 功能点目的

### 2.1 Hilbert 变换基准 (`bench_hilbert_transform`)

**目的**: 测量解析信号计算的吞吐量，这是相位锁定值 (PLV) 和幅度包络相关 (AEC) 的基础操作。

**测试参数**:
- 输入长度: 256, 1024, 4096 样本点
- 对应典型场景: 短时窗分析、中等长度 epoch、长时程数据

**性能关键指标**:
- FFT 计划缓存效率（通过 `thread_local!` 的 `FftPlanner`）
- 内存分配开销（每次调用分配复数向量）
- 逆 FFT 归一化计算成本

### 2.2 PSD 计算基准 (`bench_compute_psd`)

**目的**: 评估 Welch 方法功率谱密度估计的性能，用于频带功率特征提取。

**测试配置**:
- 信号长度: 1024 样本
- 窗口大小: 256 样本（4 个重叠段，50% 重叠）
- 采样率: 1000 Hz

**计算复杂度分析**:
- 段数: `(1024 - 256) / 128 + 1 = 7` 段
- 每段 FFT: 256 点
- 总 FFT 运算量: 7 × O(256 log 256)

### 2.3 连通性矩阵基准 (`bench_connectivity_matrix`)

**目的**: 测量全通道功能连接计算的扩展性，这是脑网络分析的核心瓶颈。

**测试规模**:
- 16 通道: 模拟小型传感器阵列（如 4×4 网格）
- 32 通道: 模拟中型传感器阵列

**计算特性**:
- 通道对数量: N×(N-1)/2 → 16 通道=120 对, 32 通道=496 对
- 使用 `sample_size(10)` 减少高方差测试的采样次数
- 预计算优化: 每个通道只进行一次滤波和 Hilbert 变换

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 Hilbert 变换算法流程

```rust
// hilbert.rs 核心实现
pub fn hilbert_transform(signal: &[f64]) -> Vec<Complex<f64>> {
    // 1. 获取线程本地 FFT 计划（缓存避免重复创建）
    let (fft_forward, fft_inverse) = FFT_PLANNER.with(|planner| {...});
    
    // 2. 正向 FFT
    let mut spectrum: Vec<Complex<f64>> = signal.iter()
        .map(|&x| Complex::new(x, 0.0))
        .collect();
    fft_forward.process(&mut spectrum);
    
    // 3. 频域构造解析信号
    //    - DC: ×1, 正频: ×2, 奈奎斯特: ×1, 负频: ×0
    for k in 1..half { spectrum[k] *= 2.0; }
    for k in (half+1)..n { spectrum[k] = Complex::new(0.0, 0.0); }
    
    // 4. 逆 FFT + 归一化
    fft_inverse.process(&mut spectrum);
    for s in &mut spectrum { *s *= inv_n; }
    
    spectrum
}
```

**复杂度**: O(N log N)， dominated by FFT

#### 3.1.2 Welch PSD 算法流程

```rust
// spectral.rs 核心实现
pub fn compute_psd(signal: &[f64], sample_rate: f64, window_size: usize) 
    -> (Vec<f64>, Vec<f64>) {
    
    // 1. 生成 Hann 窗
    let window = hann_window(win_size);
    let window_power: f64 = window.iter().map(|w| w * w).sum();
    
    // 2. 分段处理（50% 重叠）
    while start + win_size <= n {
        // 加窗
        let mut windowed: Vec<Complex<f64>> = ...;
        // FFT
        fft.process(&mut windowed);
        // 累加功率谱（单/双边转换）
        for k in 0..num_freqs {
            let scale = if k == 0 || k == win_size/2 { 1.0 } else { 2.0 };
            psd_accum[k] += windowed[k].norm_sqr() * scale;
        }
        start += hop;
    }
    
    // 3. 归一化: 除以 (段数 × 采样率 × 窗功率)
    let norm = num_segments as f64 * sample_rate * window_power;
    let psd: Vec<f64> = psd_accum.iter().map(|p| p / norm).collect();
    
    (freqs, psd)
}
```

#### 3.1.3 PLV 连通性矩阵计算流程

```rust
// connectivity.rs 核心实现
pub fn compute_all_pairs(
    data: &MultiChannelTimeSeries,
    metric: ConnectivityMetric,
    band: FrequencyBand,
) -> Vec<Vec<f64>> {
    match metric {
        ConnectivityMetric::Plv => {
            // 关键优化: 预计算所有通道的解析信号
            let analytic_signals: Vec<Vec<Complex<f64>>> = data.data
                .iter()
                .map(|ch| {
                    let filtered = bp.apply(&ch[..n.min(ch.len())]);
                    hilbert_transform(&filtered)
                })
                .collect();
            
            // 对称矩阵计算，只计算上三角
            for i in 0..nc {
                matrix[i][i] = 1.0;
                for j in (i + 1)..nc {
                    // 直接复用预计算的解析信号，避免重复 FFT
                    let mut sum = Complex::new(0.0, 0.0);
                    for k in 0..len {
                        let phase_a = analytic_signals[i][k].im.atan2(analytic_signals[i][k].re);
                        let phase_b = analytic_signals[j][k].im.atan2(analytic_signals[j][k].re);
                        let diff = phase_a - phase_b;
                        sum += Complex::new(diff.cos(), diff.sin());
                    }
                    let val = (sum / len as f64).norm();
                    matrix[i][j] = val;
                    matrix[j][i] = val; // 对称填充
                }
            }
        }
        ...
    }
}
```

### 3.2 数据结构

#### 3.2.1 核心输入数据结构

```rust
// 来自 ruv-neural-core/src/signal.rs
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,  // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,
}

#[derive(Debug, Clone, Copy, PartialEq, Serialize, Deserialize)]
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

#### 3.2.2 测试辅助数据结构

```rust
// benchmarks.rs 中的合成信号生成

/// 多频合成信号（用于 Hilbert/PSD 测试）
fn generate_signal(n: usize) -> Vec<f64> {
    (0..n).map(|i| {
        let t = i as f64 / 1000.0;
        (2.0 * PI * 10.0 * t).sin()           // 10 Hz 主频
            + 0.5 * (2.0 * PI * 25.0 * t).cos()  // 25 Hz 次频
            + 0.3 * (2.0 * PI * 40.0 * t).sin()  // 40 Hz 高频
    }).collect()
}

/// 多通道相关信号（用于连通性测试）
fn generate_multichannel(num_channels: usize, num_samples: usize) -> MultiChannelTimeSeries {
    let data: Vec<Vec<f64>> = (0..num_channels)
        .map(|ch| {
            (0..num_samples).map(|i| {
                let t = i as f64 / 1000.0;
                let freq = 8.0 + ch as f64 * 0.5;  // 通道间频率渐变
                (2.0 * PI * freq * t).sin() + rng.gen_range(-0.1..0.1)
            }).collect()
        }).collect();
    
    MultiChannelTimeSeries { data, sample_rate_hz: 1000.0, ... }
}
```

### 3.3 关键算法细节

#### 3.3.1 FFT 计划缓存机制

```rust
// hilbert.rs, spectral.rs, connectivity.rs 均使用相同模式
thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}

// 使用模式
let fft = FFT_PLANNER.with(|p| p.borrow_mut().plan_fft_forward(win_size));
```

**设计考量**:
- `thread_local!` 确保线程安全，避免跨线程竞争
- `RefCell` 提供内部可变性，允许运行时借用检查
- `FftPlanner` 缓存已计算的 FFT  twiddle factors，重复调用时 O(1) 获取

#### 3.3.2 滤波器设计（SOS 级联）

```rust
// filter.rs - Butterworth IIR 滤波器（二阶节级联）
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SecondOrderSection {
    pub b0: f64, pub b1: f64, pub b2: f64,  // 分子系数
    pub a1: f64, pub a2: f64,              // 分母系数（a0=1）
}

// 零相位滤波（forward-backward）
fn apply_sos_filtfilt(sections: &[SecondOrderSection], signal: &[f64]) -> Vec<f64> {
    // 正向通过所有节
    for sos in sections { result = sos.apply(&result); }
    // 反向消除相位失真
    result.reverse();
    for sos in sections { result = sos.apply(&result); }
    result.reverse();
    result
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
benches/benchmarks.rs
├── 导入依赖
│   ├── criterion (外部 crate)
│   ├── rand (外部 crate)
│   ├── ruv_neural_core::signal::{FrequencyBand, MultiChannelTimeSeries}
│   └── ruv_neural_signal::{compute_all_pairs, compute_psd, hilbert_transform, ConnectivityMetric}
│
└── 测试函数
    ├── bench_hilbert_transform
    │   └── → src/hilbert.rs::hilbert_transform()
    │       └── → rustfft::FftPlanner
    │
    ├── bench_compute_psd
    │   └── → src/spectral.rs::compute_psd()
    │       └── → rustfft::FftPlanner
    │
    └── bench_connectivity_matrix
        └── → src/connectivity.rs::compute_all_pairs()
            ├── → src/filter.rs::BandpassFilter
            └── → src/hilbert.rs::hilbert_transform()
```

### 4.2 关键文件清单

| 文件路径 | 行数 | 核心职责 |
|---------|------|---------|
| `benches/benchmarks.rs` | 105 | Criterion 基准测试定义 |
| `src/lib.rs` | 31 | Crate 公共 API 导出 |
| `src/hilbert.rs` | 146 | FFT-based Hilbert 变换 |
| `src/spectral.rs` | 303 | Welch PSD、STFT、频带功率 |
| `src/connectivity.rs` | 523 | PLV、相干性、连通性矩阵 |
| `src/filter.rs` | 511 | Butterworth IIR 滤波器 (SOS) |
| `src/artifact.rs` | 391 | 伪迹检测与剔除 |
| `src/preprocessing.rs` | 252 | 预处理流水线 |
| `Cargo.toml` | 30 | 依赖配置与 bench 声明 |
| `../../ruv-neural-core/src/signal.rs` | 157 | 核心信号类型定义 |

### 4.3 代码引用索引

**Hilbert 变换关键路径**:
```
benchmarks.rs:57 → hilbert_transform()
src/hilbert.rs:25-68 → FFT_PLANNER → fft_forward.process() → fft_inverse.process()
```

**PSD 计算关键路径**:
```
benchmarks.rs:69 → compute_psd()
src/spectral.rs:38-85 → hann_window() → FFT_PLANNER → segment loop → psd_accum
```

**连通性矩阵关键路径**:
```
benchmarks.rs:86-91 → compute_all_pairs()
src/connectivity.rs:296-369 → BandpassFilter::new() → hilbert_transform() → pairwise PLV
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本来源 |
|-------|------|---------|
| `criterion` | 基准测试框架 | workspace |
| `rand` | 合成测试数据生成 | workspace |
| `rustfft` | FFT 计算 | workspace |
| `num-complex` | 复数类型 | workspace |
| `num-traits` | 数值 trait | workspace |
| `ndarray` | 多维数组（预留） | workspace |
| `serde` | 序列化支持 | workspace |
| `tracing` | 日志追踪 | workspace |
| `approx` | 测试近似相等 | dev-dependencies |

### 5.2 Workspace 内部依赖

```toml
[dependencies]
ruv-neural-core = { workspace = true }
```

**依赖类型**:
- `FrequencyBand`: 频带枚举定义
- `MultiChannelTimeSeries`: 多通道时间序列容器
- `TimeFrequencyMap`: STFT 输出结构

### 5.3 Cargo.toml Bench 配置

```toml
[[bench]]
name = "benchmarks"
harness = false  # 禁用默认测试 harness，使用 Criterion 自定义 runner
```

### 5.4 执行命令

```bash
# 运行所有基准测试
cargo bench -p ruv-neural-signal

# 运行特定基准
cargo bench -p ruv-neural-signal -- hilbert_transform
cargo bench -p ruv-neural-signal -- connectivity_matrix

# 不保存基线（快速测试）
cargo bench -p ruv-neural-signal -- --nocapture
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 性能风险

| 风险点 | 严重程度 | 描述 |
|-------|---------|------|
| 内存分配热点 | 中 | `hilbert_transform` 每次调用分配 `Vec<Complex<f64>>`，高频调用时 GC 压力大 |
| FFT 计划竞争 | 低 | `RefCell` 在单线程内.borrow_mut() 有运行时检查开销，但影响微小 |
| 连通性 O(N²) 扩展 | 高 | 32 通道是 16 通道的 4 倍计算量，64 通道将是 16 倍，需要并行化 |

#### 6.1.2 正确性风险

| 风险点 | 描述 | 缓解措施 |
|-------|------|---------|
| NaN/Inf 传播 | 输入含非有限值时 PLV 返回 0.0，但可能掩盖数据质量问题 | 已添加 `contains_non_finite()` 检查 |
| 边缘效应 | Hilbert 变换首尾样本存在 Gibbs 现象 | 测试中排除边缘 10 个样本 |
| 滤波器稳定 | 高阶 IIR 滤波器可能数值不稳定 | 使用 SOS 级联而非直接形式 |

### 6.2 边界条件

```rust
// 已处理的边界条件（来自源码）

// 1. 空信号
if n == 0 { return Vec::new(); }

// 2. 窗口大小超过信号长度
let win_size = window_size.min(n);

// 3. 样本数不足（PLV 需要至少 4 个样本）
if n < 4 { return 0.0; }

// 4. 通道数为 0
if nc == 0 { return matrix; }

// 5. 除零保护
let denom = (var_a * var_b).sqrt();
if denom < 1e-30 { return 0.0; }
```

### 6.3 改进建议

#### 6.3.1 短期优化（已实现或未实现）

| 建议 | 优先级 | 预期收益 | 实现复杂度 |
|-----|-------|---------|-----------|
| SIMD 加速 | 高 | 2-4x 加速 | 中 |
| 输出缓冲区复用 | 高 | 减少 30-50% 内存分配 | 低 |
| 并行连通性计算 | 高 | 线性扩展到多核 | 中 |
| 增量 PSD 计算 | 中 | 流式数据实时处理 | 中 |

**SIMD 特性门控**（已在 Cargo.toml 预留）:
```toml
[features]
simd = []  # SIMD-accelerated processing
```

#### 6.3.2 中期改进

1. **GPU 加速**: 对于 64+ 通道的连通性矩阵计算，可考虑 CUDA/OpenCL
2. **自适应窗长**: PSD 计算根据信号非平稳性自适应调整窗口大小
3. **在线算法**: 支持流式数据的增量更新，而非批处理

#### 6.3.3 基准测试增强

```rust
// 建议添加的基准测试

// 1. 不同滤波器阶数的性能对比
fn bench_filter_order(c: &mut Criterion) {
    for order in [2, 4, 6, 8] {
        // 测试 BandpassFilter::new(order, ...)
    }
}

// 2. 伪迹检测吞吐量
fn bench_artifact_detection(c: &mut Criterion) {
    // 测试 detect_eye_blinks, detect_muscle_artifact
}

// 3. 端到端预处理流水线
fn bench_full_pipeline(c: &mut Criterion) {
    // 测试 PreprocessingPipeline::process()
}

// 4. 内存使用基准（使用 criterion-perf-events）
```

### 6.4 已知限制

1. **单精度支持**: 当前仅支持 `f64`，对嵌入式/边缘设备可能过重
2. **固定采样率**: 滤波器设计在构造时固定采样率，不支持变采样率信号
3. **线程扩展**: `thread_local!` FFT 计划限制多线程扩展性，每个线程独立缓存

---

## 7. 附录

### 7.1 算法复杂度汇总

| 算法 | 时间复杂度 | 空间复杂度 | 备注 |
|-----|-----------|-----------|------|
| Hilbert 变换 | O(N log N) | O(N) | N = 信号长度 |
| Welch PSD | O(M × W log W) | O(W) | M = 段数, W = 窗长 |
| PLV (单对) | O(N log N) | O(N) | 含滤波+Hilbert |
| PLV 矩阵 (Nch) | O(Nch × N log N) | O(Nch × N) | 预计算优化后 |
| 滤波 (SOS) | O(N × S) | O(N) | S = 二阶节数量 |

### 7.2 测试覆盖矩阵

| 功能 | 单元测试 | 基准测试 | 集成测试 |
|-----|---------|---------|---------|
| Hilbert 变换 | ✓ (3 tests) | ✓ | - |
| PSD 计算 | ✓ (4 tests) | ✓ | - |
| STFT | ✓ (1 test) | - | - |
| 连通性矩阵 | ✓ (4 tests) | ✓ | - |
| 滤波器 | ✓ (5 tests) | - | - |
| 伪迹检测 | ✓ (3 tests) | - | - |
| 预处理流水线 | ✓ (3 tests) | - | - |

---

*文档生成时间: 2026-04-05*  
*基于代码版本: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/*
