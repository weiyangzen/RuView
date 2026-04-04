# benchmarks.rs 深度研究文档

> **研究目标**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/benches/benchmarks.rs`
> 
> **研究范围**: 代码、配置、测试及实现上下文
> 
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 文件定位

`benchmarks.rs` 是 `ruv-neural-signal` crate 的 **Criterion 性能基准测试文件**，位于 `benches/` 目录下。该文件使用 Rust 生态中广泛采用的 [Criterion.rs](https://github.com/bheisler/criterion.rs) 框架，对信号处理核心算法进行可重复、统计显著的性能测量。

### 1.2 核心职责

| 职责 | 描述 |
|------|------|
| **性能回归检测** | 通过持续基准测试，检测算法优化或代码变更导致的性能退化 |
| **算法复杂度验证** | 测量关键函数在不同输入规模下的时间复杂度表现 |
| **性能瓶颈识别** | 识别信号处理管道中的计算密集型操作 |
| **优化效果量化** | 为 SIMD、并行化等优化提供量化评估依据 |

### 1.3 测试覆盖范围

该基准测试覆盖 `ruv-neural-signal` crate 的三大核心算法类别：

1. **Hilbert 变换** (`hilbert_transform`) - 瞬时相位/幅度提取
2. **功率谱密度估计** (`compute_psd`) - Welch 方法频谱分析
3. **通道间连通性矩阵** (`compute_all_pairs`) - 多通道 PLV 计算

---

## 2. 功能点目的

### 2.1 被测功能详解

#### 2.1.1 Hilbert 变换 (`hilbert_transform`)

**算法目的**: 将实信号转换为解析信号，提取瞬时相位和幅度包络。

**数学原理**:
```
给定实信号 x(t)，解析信号 z(t) = x(t) + j·H[x](t)
其中 H[x] 是 Hilbert 变换

瞬时相位: φ(t) = arg(z(t))
瞬时幅度: A(t) = |z(t)|
```

**实现方式**: FFT-based 方法
1. 对信号进行 FFT
2. 零化负频率分量，正频率分量乘以 2
3. 奈奎斯特频率保持 1 倍
4. IFFT 还原得到解析信号

**基准测试场景**:
- 输入规模: 256 / 1024 / 4096 样本
- 模拟多频合成信号（10Hz + 25Hz + 40Hz）

#### 2.1.2 功率谱密度估计 (`compute_psd`)

**算法目的**: 使用 Welch 方法估计信号功率谱密度，降低周期图的方差。

**实现参数**:
- 窗口: Hann 窗
- 重叠率: 50%
- 归一化: 按窗口功率和采样率归一化

**基准测试场景**:
- 信号长度: 1024 样本
- 窗口大小: 256 样本
- 采样率: 1000 Hz

#### 2.1.3 连通性矩阵计算 (`compute_all_pairs`)

**算法目的**: 计算多通道神经信号的全通道对连通性矩阵，用于脑网络分析。

**支持的度量**:
- **PLV (Phase Locking Value)**: 相位锁定值，测量通道间相位同步
- **AEC (Amplitude Envelope Correlation)**: 幅度包络相关性

**优化策略**:
- 预计算: 对每个通道只进行一次滤波和 Hilbert 变换
- 避免 O(N²) 冗余计算

**基准测试场景**:
- 通道数: 16 / 32 通道
- 每通道样本数: 1024
- 频带: Alpha (8-13 Hz)
- 采样数: 10（因计算量大减少样本数）

### 2.2 测试数据生成策略

```rust
// 单频/多频合成信号（确定性，可复现）
fn generate_signal(n: usize) -> Vec<f64>

// 多通道带噪信号（随机噪声 + 通道相关频偏）
fn generate_multichannel(num_channels: usize, num_samples: usize) -> MultiChannelTimeSeries
```

**设计考量**:
- 使用 `rand::thread_rng()` 生成随机噪声，但主信号为确定性正弦波
- 通道间频率偏移 (`8.0 + ch * 0.5 Hz`) 模拟真实脑电信号的空间特性

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 Hilbert 变换实现流程

```rust
// File: src/hilbert.rs
pub fn hilbert_transform(signal: &[f64]) -> Vec<Complex<f64>> {
    // 1. 获取线程本地缓存的 FFT Planner（避免重复创建）
    let (fft_forward, fft_inverse) = FFT_PLANNER.with(|planner| { ... });
    
    // 2. 实信号 → 复信号（虚部为0）
    let mut spectrum: Vec<Complex<f64>> = signal.iter()
        .map(|&x| Complex::new(x, 0.0))
        .collect();
    
    // 3. 正向 FFT
    fft_forward.process(&mut spectrum);
    
    // 4. 构建解析信号频域表示
    //    - DC: ×1, 正频: ×2, 奈奎斯特: ×1, 负频: ×0
    for k in 1..half { spectrum[k] *= 2.0; }
    for k in (half+1)..n { spectrum[k] = Complex::new(0.0, 0.0); }
    
    // 5. 逆向 FFT
    fft_inverse.process(&mut spectrum);
    
    // 6. 归一化（rustfft 不做自动归一化）
    for s in &mut spectrum { *s *= inv_n; }
    
    spectrum
}
```

#### 3.1.2 Welch PSD 实现流程

```rust
// File: src/spectral.rs
pub fn compute_psd(signal: &[f64], sample_rate: f64, window_size: usize) 
    -> (Vec<f64>, Vec<f64>) 
{
    // 1. 生成 Hann 窗
    let window = hann_window(win_size);
    let window_power: f64 = window.iter().map(|w| w * w).sum();
    
    // 2. 分段处理（50% 重叠）
    while start + win_size <= n {
        // 加窗
        let mut windowed: Vec<Complex<f64>> = (0..win_size)
            .map(|i| Complex::new(signal[start + i] * window[i], 0.0))
            .collect();
        
        // FFT
        fft.process(&mut windowed);
        
        // 周期图累加（单边谱 ×2 补偿）
        for k in 0..num_freqs {
            let power = windowed[k].norm_sqr();
            let scale = if k == 0 || k == win_size/2 { 1.0 } else { 2.0 };
            psd_accum[k] += power * scale;
        }
        
        start += hop;  // hop = win_size / 2
    }
    
    // 3. 归一化: 除以 (段数 × 采样率 × 窗功率)
    let norm = num_segments as f64 * sample_rate * window_power;
    let psd: Vec<f64> = psd_accum.iter().map(|p| p / norm).collect();
    
    (freqs, psd)
}
```

#### 3.1.3 PLV 连通性矩阵实现流程

```rust
// File: src/connectivity.rs
pub fn compute_all_pairs(
    data: &MultiChannelTimeSeries,
    metric: ConnectivityMetric,
    band: FrequencyBand,
) -> Vec<Vec<f64>> {
    match metric {
        ConnectivityMetric::Plv => {
            // 关键优化: 预计算所有通道的解析信号
            let analytic_signals: Vec<Vec<Complex<f64>>> = data
                .data
                .iter()
                .map(|ch| {
                    let filtered = bp.apply(&ch[..n.min(ch.len())]);
                    hilbert_transform(&filtered)
                })
                .collect();
            
            // 对称矩阵计算，只算上三角
            for i in 0..nc {
                matrix[i][i] = 1.0;
                for j in (i + 1)..nc {
                    // PLV = |mean(exp(j·(φ_a - φ_b)))|
                    let mut sum = Complex::new(0.0, 0.0);
                    for k in 0..len {
                        let phase_a = analytic_signals[i][k].im.atan2(analytic_signals[i][k].re);
                        let phase_b = analytic_signals[j][k].im.atan2(analytic_signals[j][k].re);
                        let diff = phase_a - phase_b;
                        sum += Complex::new(diff.cos(), diff.sin());
                    }
                    let val = (sum / len as f64).norm();
                    matrix[i][j] = val;
                    matrix[j][i] = val;  // 对称填充
                }
            }
        }
        // ... AEC 分支类似，预计算幅度包络
    }
}
```

### 3.2 关键数据结构

#### 3.2.1 核心数据类型（来自 ruv-neural-core）

```rust
// File: ruv-neural-core/src/signal.rs

/// 多通道时间序列数据
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MultiChannelTimeSeries {
    /// data[channel][sample] 布局
    pub data: Vec<Vec<f64>>,
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,
}

/// 神经振荡频带定义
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

#### 3.2.2 连通性度量枚举

```rust
// File: ruv-neural-signal/src/connectivity.rs

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum ConnectivityMetric {
    Plv,  // Phase Locking Value
    Aec,  // Amplitude Envelope Correlation
}
```

### 3.3 性能优化机制

#### 3.3.1 线程本地 FFT Planner 缓存

```rust
// 每个线程只创建一个 FFT Planner，避免重复规划开销
thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}

// 使用方式
let fft = FFT_PLANNER.with(|p| p.borrow_mut().plan_fft_forward(win_size));
```

**性能影响**: FFT 规划涉及因子分解和算法选择，缓存后可消除 O(n) 规划开销。

#### 3.3.2 Criterion 基准测试配置

```rust
// 针对高复杂度操作减少样本数
fn bench_connectivity_matrix(c: &mut Criterion) {
    let mut group = c.benchmark_group("connectivity_matrix");
    group.sample_size(10);  // 默认 100，此处减少到 10
    // ...
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 完整调用链

```
benchmarks.rs
├── generate_signal() ─────────────────────────────────────────┐
├── generate_multichannel() ───────────────────────────────────┤
│                                                               │
├── bench_hilbert_transform() ──────────────────────────────────┤
│   └── hilbert_transform()                                    │
│       └── src/hilbert.rs:25-68                              │
│           └── rustfft::FftPlanner                           │
│                                                               │
├── bench_compute_psd() ────────────────────────────────────────┤
│   └── compute_psd()                                          │
│       └── src/spectral.rs:38-85                             │
│           └── rustfft::FftPlanner                           │
│                                                               │
└── bench_connectivity_matrix() ────────────────────────────────┤
    └── compute_all_pairs()                                    │
        └── src/connectivity.rs:296-369                       │
            ├── BandpassFilter::apply()                       │
            │   └── src/filter.rs:244-247                     │
            │       └── apply_sos_filtfilt()                  │
            │           └── src/filter.rs:52-75               │
            └── hilbert_transform()                           │
                └── src/hilbert.rs:25-68                      │
```

### 4.2 文件依赖图

```
ruv-neural-signal/benches/benchmarks.rs
│
├── 外部依赖
│   ├── criterion ──► 基准测试框架
│   ├── rand ───────► 随机数生成（测试数据）
│   └── std::f64::consts::PI
│
├── ruv-neural-core 依赖
│   ├── signal::FrequencyBand
│   └── signal::MultiChannelTimeSeries
│
└── ruv-neural-signal 内部
    ├── hilbert_transform
    ├── compute_psd
    ├── compute_all_pairs
    └── ConnectivityMetric
```

### 4.3 关键文件清单

| 文件路径 | 行数 | 核心内容 |
|---------|------|---------|
| `benches/benchmarks.rs` | 105 | 基准测试入口，3个 benchmark group |
| `src/lib.rs` | 31 | 模块导出，public API 定义 |
| `src/hilbert.rs` | 146 | Hilbert 变换实现 + 单元测试 |
| `src/spectral.rs` | 303 | PSD、STFT、频带功率、谱熵 |
| `src/connectivity.rs` | 523 | PLV、相干性、AEC、连通性矩阵 |
| `src/filter.rs` | 511 | Butterworth IIR 滤波器（SOS 形式） |
| `src/artifact.rs` | 391 | 伪迹检测（眨眼、肌电、心电） |
| `src/preprocessing.rs` | 252 | 预处理管道编排 |
| `Cargo.toml` | 30 | 依赖配置，bench 定义 |
| `../ruv-neural-core/src/signal.rs` | 157 | 核心数据类型定义 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖配置

```toml
[package]
name = "ruv-neural-signal"
description = "rUv Neural — Signal processing: filtering, spectral analysis, artifact rejection"

[features]
default = ["std"]
std = []
simd = []  # SIMD-accelerated processing (预留)

[dependencies]
ruv-neural-core = { workspace = true }    # 核心类型
ndarray = { workspace = true }             # 多维数组（当前未直接使用）
rustfft = { workspace = true }             # FFT 实现
num-complex = { workspace = true }         # 复数类型
num-traits = { workspace = true }          # 数值 trait
serde = { workspace = true }               # 序列化
tracing = { workspace = true }             # 日志/追踪

[dev-dependencies]
approx = { workspace = true }              # 近似相等断言（测试）
rand = { workspace = true }                # 随机数（测试/基准）
criterion = { workspace = true }           # 基准测试框架

[[bench]]
name = "benchmarks"
harness = false  # 禁用默认测试 harness，使用 Criterion
```

### 5.2 外部 crate 交互

#### 5.2.1 rustfft

- **用途**: 高性能 FFT 计算
- **交互方式**: 通过 `FftPlanner` 创建正向/逆向 FFT 实例
- **线程安全**: `FftPlanner` 非 `Sync`，使用 `thread_local!` 缓存

#### 5.2.2 criterion

- **用途**: 统计驱动的基准测试
- **关键 API**:
  - `criterion_group!` / `criterion_main!`: 定义测试组
  - `BenchmarkId::new()`: 参数化测试命名
  - `black_box()`: 防止编译器优化掉被测代码

#### 5.2.3 rand

- **用途**: 生成带噪测试数据
- **使用位置**: `generate_multichannel()` 中添加 `-0.1..0.1` 范围噪声

### 5.3 Workspace 依赖

```toml
# 来自上级 workspace Cargo.toml
[workspace.dependencies]
ruv-neural-core = { path = "crates/ruv-neural/ruv-neural-core" }
rustfft = "6.1"
num-complex = "0.4"
criterion = { version = "0.5", features = ["html_reports"] }
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 性能风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| **O(N²) 连通性计算** | 32 通道 PLV 矩阵计算涉及 496 对通道，每对需遍历 1024 样本 | 高延迟，实时处理受限 |
| **重复 FFT 规划** | 虽然使用 `thread_local` 缓存，但不同长度的信号仍触发重新规划 | 小批量处理效率低 |
| **零相位滤波代价** | `filtfilt` 前后向各一次滤波，2× 计算量 | 实时场景不适用 |
| **内存分配** | 每次调用都分配新 `Vec`，无对象池复用 | GC 压力，缓存不友好 |

#### 6.1.2 数值稳定性风险

```rust
// connectivity.rs:393-398
let denom = (var_a * var_b).sqrt();
if denom < 1e-30 {  // 硬编码阈值
    0.0
} else {
    cov / denom
}
```

- 阈值 `1e-30` 为经验值，极端信号条件下可能失效
- 无 `NaN/Inf` 传播检测（部分函数有，但不统一）

#### 6.1.3 测试覆盖风险

- 基准测试仅覆盖 3 个核心函数
- `filter`、`artifact`、`preprocessing` 模块无基准测试
- 缺少内存分配量基准（只测时间）

### 6.2 边界条件

```rust
// 已处理的边界条件（来自源码分析）

// hilbert.rs:27-29
if n == 0 { return Vec::new(); }  // 空信号

// spectral.rs:40-42
if n == 0 || window_size == 0 { return (Vec::new(), Vec::new()); }

// connectivity.rs:71-73
if n < 4 { return 0.0; }  // 样本不足

// connectivity.rs:76-78
if contains_non_finite(...) { return 0.0; }  // NaN/Inf 检查
```

**未处理的边界**:
- 极大输入（>1M 样本）的内存溢出风险
- 采样率与信号频率混叠（无抗混叠检查）

### 6.3 改进建议

#### 6.3.1 短期优化（低侵入）

| 建议 | 优先级 | 实现思路 |
|------|--------|---------|
| **增加 SIMD 加速** | P1 | 激活 `simd` feature，使用 `packed_simd` 或 `std::simd` 加速复数运算 |
| **对象池复用** | P2 | 使用 `object-pool` 或自定义 buffer pool 减少 `Vec` 分配 |
| **并行化连通性矩阵** | P2 | 使用 `rayon` 并行计算上三角矩阵的不同行 |
| **FFT 长度缓存** | P3 | 维护常用长度的 FFT plan LRU 缓存 |

#### 6.3.2 中期重构（架构级）

```rust
// 建议: 引入处理器 trait 统一接口
pub trait SignalProcessor {
    fn process(&mut self, input: &[f64], output: &mut [f64]) -> Result<()>;
    fn required_output_len(&self, input_len: usize) -> usize;
}

// 建议: 流式处理 API 支持实时场景
pub struct StreamingProcessor {
    state_buffer: RingBuffer<f64>,
    processor: Box<dyn SignalProcessor>,
}
```

#### 6.3.3 长期演进

| 方向 | 描述 |
|------|------|
| **GPU 加速** | 使用 `cust` (CUDA) 或 `wgpu` (WebGPU) 实现大规模并行 FFT |
| **WASM 目标** | 完善 `wasm` feature，支持浏览器端信号处理 |
| **嵌入式优化** | 针对 ESP32 等设备的 `no_std` 优化 |
| **自适应滤波** | 从固定 Butterworth 升级到自适应 LMS/RLS 滤波 |

### 6.4 基准测试改进

```rust
// 建议增加以下 benchmark

fn bench_filter_bandpass(c: &mut Criterion) { /* ... */ }
fn bench_artifact_detection(c: &mut Criterion) { /* ... */ }
fn bench_preprocessing_pipeline(c: &mut Criterion) { /* ... */ }

// 内存分配基准
criterion_group! {
    name = alloc_benches;
    config = Criterion::default().measurement_time(Duration::from_secs(10));
    targets = bench_hilbert_alloc, bench_psd_alloc
}
```

---

## 7. 附录

### 7.1 运行基准测试

```bash
# 运行所有基准测试
cargo bench -p ruv-neural-signal

# 运行特定基准
cargo bench -p ruv-neural-signal -- hilbert_transform

# 生成 HTML 报告
cargo bench -p ruv-neural-signal -- --plotting-backend plotters
```

### 7.2 性能基线参考

基于代码分析的预期复杂度：

| 函数 | 时间复杂度 | 空间复杂度 | 备注 |
|------|-----------|-----------|------|
| `hilbert_transform` | O(n log n) | O(n) | FFT 主导 |
| `compute_psd` | O(n log n) | O(n) | Welch 分段 FFT |
| `compute_all_pairs` (PLV) | O(c² × n log n) | O(c × n) | c=通道数，含滤波+Hilbert |

### 7.3 相关文档

- Criterion.rs 文档: https://bheisler.github.io/criterion.rs/book/
- rustfft 文档: https://docs.rs/rustfft/
- Welch's method: https://en.wikipedia.org/wiki/Welch%27s_method
- Phase Locking Value: https://doi.org/10.1007/s00422-002-0353-7

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
