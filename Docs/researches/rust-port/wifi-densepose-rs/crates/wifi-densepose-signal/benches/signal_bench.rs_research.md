# signal_bench.rs 深度研究文档

> **研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/benches/signal_bench.rs`  
> **所属项目**: WiFi-DensePose Rust Port  
> **研究执行器**: kimi (k2p5)  
> **研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`signal_bench.rs` 是 `wifi-densepose-signal` crate 的基准测试文件，位于 `benches/` 目录下。该文件使用 Rust 生态中广泛采用的 [Criterion.rs](https://bheisler.github.io/criterion.rs/book/) 基准测试框架，为 WiFi-DensePose 信号处理流水线提供性能度量能力。

### 1.2 核心职责

该基准测试文件承担以下关键职责：

| 职责 | 描述 |
|------|------|
| **性能基线建立** | 为 CSI 信号处理各阶段建立可量化的性能基准 |
| **回归检测** | 通过持续基准测试检测代码变更导致的性能退化 |
| **规模扩展性验证** | 测试不同天线数量和子载波配置下的处理性能 |
| **端到端延迟测量** | 测量完整信号处理流水线的总延迟 |
| **吞吐量评估** | 评估系统在不同数据规模下的元素处理吞吐量 |

### 1.3 运行环境

```bash
# 运行基准测试
cargo bench --package wifi-densepose-signal

# 生成 HTML 报告（criterion 特性启用时）
cargo bench --package wifi-densepose-signal -- --save-baseline main
```

---

## 2. 功能点目的

### 2.1 基准测试组概览

该文件定义了 **5 个独立的基准测试组**，覆盖信号处理流水线的各个阶段：

```
┌─────────────────────────────────────────────────────────────────┐
│                    Signal Processing Pipeline                    │
├─────────────────────────────────────────────────────────────────┤
│  CSI Data → Preprocessing → Phase Sanitization → Features      │
│      ↓                                                        │
│  Motion Detection ←──────────────────────────────────────────  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各基准测试详解

#### 2.2.1 `bench_csi_preprocessing` - CSI 预处理基准

**目的**: 测量 CSI 数据预处理阶段的性能

**测试规模**:
- `(4 antennas, 64 subcarriers)` - 基础配置
- `(4 antennas, 128 subcarriers)` - 扩展子载波
- `(8 antennas, 256 subcarriers)` - 大规模 MIMO

**处理流程**:
1. 噪声移除（基于幅度阈值）
2. Hamming 窗函数应用（减少频谱泄漏）
3. 幅度归一化（单位方差）

**关键代码**（位于 `csi_processor.rs:561-576`）:
```rust
pub fn preprocess(&self, csi_data: &CsiData) -> Result<CsiData, CsiProcessorError> {
    let cleaned = self.preprocessor.remove_noise(csi_data)?;
    let windowed = self.preprocessor.apply_windowing(&cleaned)?;
    let normalized = self.preprocessor.normalize_amplitude(&windowed)?;
    Ok(normalized)
}
```

#### 2.2.2 `bench_phase_sanitization` - 相位净化基准

**目的**: 测量相位数据净化（unwrap、去噪、平滑）的性能

**测试规模**:
- `64, 128, 256, 512` 个子载波（固定 4 天线）

**处理流程**:
1. 相位展开（Phase Unwrapping）- 消除 2π 跳变
2. 异常值检测与移除（Z-score 方法）
3. 移动平均平滑
4. 双向指数平滑滤波

**关键代码**（位于 `phase_sanitizer.rs:634-668`）:
```rust
pub fn sanitize_phase(&mut self, phase_data: &Array2<f64>) -> Result<Array2<f64>, PhaseSanitizationError> {
    let unwrapped = self.unwrap_phase(phase_data)?;
    let cleaned = self.remove_outliers(&unwrapped)?;
    let smoothed = self.smooth_phase(&cleaned)?;
    let filtered = self.filter_noise(&smoothed)?;
    Ok(filtered)
}
```

#### 2.2.3 `bench_feature_extraction` - 特征提取基准

**目的**: 测量从 CSI 数据提取多维特征的性能

**测试规模**:
- `(4 antennas, 64/128/256 subcarriers)`

**提取特征类型**:
| 特征类别 | 具体指标 | 用途 |
|---------|---------|------|
| AmplitudeFeatures | mean, variance, peak, rms, dynamic_range | 信号强度分析 |
| PhaseFeatures | difference, variance, gradient, coherence | 相位稳定性分析 |
| CorrelationFeatures | matrix, mean_correlation, max_correlation | 天线间相关性 |
| PowerSpectralDensity | values, frequencies, total_power, centroid | 频域分析 |

#### 2.2.4 `bench_motion_detection` - 运动检测基准

**目的**: 测量基于特征的人体运动检测性能

**配置参数**:
```rust
MotionDetectorConfig::builder()
    .motion_threshold(0.3)
    .history_size(10)
    .build()
```

**评分机制**:
- Variance Component: 40% 权重
- Correlation Component: 30% 权重
- Phase Component: 30% 权重
- Doppler Component: 30% 权重（如可用）

#### 2.2.5 `bench_full_pipeline` - 完整流水线基准

**目的**: 测量端到端信号处理延迟

**执行流程**:
```rust
// 1. CSI 预处理
let processed = processor.preprocess(black_box(&csi_data)).unwrap();

// 2. 相位净化
let sanitized = sanitizer.sanitize_phase(&black_box(processed.phase.clone())).unwrap();

// 3. 特征提取
let features = extractor.extract(black_box(&csi_data));

// 4. 运动检测
let _motion = detector.analyze_motion(black_box(&features));
```

---

## 3. 具体技术实现

### 3.1 测试数据生成

基准测试使用 `create_csi_data()` 函数生成模拟 CSI 数据，模拟真实 WiFi 信道特性：

```rust
fn create_csi_data(antennas: usize, subcarriers: usize) -> CsiData {
    // 幅度模拟：路径损耗 + 多径效应 + 噪声
    let base_amp = 0.5 + 0.3 * ((j as f64 / subcarriers as f64) * PI).sin();
    let noise = 0.05 * ((i * 17 + j * 31) as f64 * 0.1).sin();
    
    // 相位模拟：线性分量 + 多径失真
    let linear_phase = (j as f64 / subcarriers as f64) * 2.0 * PI;
    let multipath = 0.3 * ((j as f64 * 0.2 + i as f64 * 0.5).sin());
}
```

**数学模型**:
- 幅度: `A(i,j) = 0.5 + 0.3·sin(π·j/N) + 0.05·sin(0.1·(17i + 31j))`
- 相位: `Φ(i,j) = [(2π·j/N + 0.3·sin(0.2j + 0.5i)) mod 2π] - π`

### 3.2 Criterion 配置

```rust
// 测量时间配置
group.measurement_time(Duration::from_secs(5));  // 单组 5 秒
group.measurement_time(Duration::from_secs(10)); // 完整流水线 10 秒

// 吞吐量计算
group.throughput(Throughput::Elements((antennas * subcarriers) as u64));

// Black box 防止编译器优化
b.iter(|| processor.preprocess(black_box(data)).unwrap());
```

### 3.3 核心数据结构

#### 3.3.1 CsiData（`csi_processor.rs:39-68`）

```rust
pub struct CsiData {
    pub timestamp: DateTime<Utc>,
    pub amplitude: Array2<f64>,  // [antennas × subcarriers]
    pub phase: Array2<f64>,      // [antennas × subcarriers]
    pub frequency: f64,          // 中心频率 (Hz)
    pub bandwidth: f64,          // 带宽 (Hz)
    pub num_subcarriers: usize,
    pub num_antennas: usize,
    pub snr: f64,
    pub metadata: CsiMetadata,
}
```

#### 3.3.2 CsiFeatures（`features.rs:537-559`）

```rust
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,
    pub phase: PhaseFeatures,
    pub correlation: CorrelationFeatures,
    pub doppler: Option<DopplerFeatures>,
    pub psd: PowerSpectralDensity,
    pub timestamp: DateTime<Utc>,
    pub metadata: FeatureMetadata,
}
```

### 3.4 关键算法实现

#### 3.4.1 Hamming 窗（`csi_processor.rs:479-482`）

```rust
fn hamming_window(n: usize) -> Vec<f64> {
    (0..n)
        .map(|i| 0.54 - 0.46 * (2.0 * PI * i as f64 / (n - 1) as f64).cos())
        .collect()
}
```

#### 3.4.2 相位展开（`phase_sanitizer.rs:420-442`）

```rust
fn unwrap_1d(data: &mut [f64]) {
    let mut correction = 0.0;
    let mut prev_wrapped = data[0];
    
    for i in 1..data.len() {
        let diff = data[i] - prev_wrapped;
        if diff > PI { correction -= 2.0 * PI; }
        else if diff < -PI { correction += 2.0 * PI; }
        data[i] += correction;
        prev_wrapped = data[i] - correction;
    }
}
```

#### 3.4.3 FFT-based PSD（`features.rs:444-533`）

使用 `rustfft` crate 进行频谱分析：

```rust
let mut fft_planner = FftPlanner::new();
let fft = fft_planner.plan_fft_forward(fft_size);
fft.process(&mut input);

// 功率谱密度计算
psd[i] = val.norm_sqr() / fft_size as f64;
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
signal_bench.rs
├── wifi_densepose_signal (crate)
│   ├── csi_processor.rs       # CsiProcessor, CsiData
│   ├── phase_sanitizer.rs     # PhaseSanitizer
│   ├── features.rs            # FeatureExtractor, CsiFeatures
│   ├── motion.rs              # MotionDetector
│   └── lib.rs                 # 公共导出
├── wifi_densepose_core (dependency)
│   └── types.rs               # CsiFrame, ProcessedSignal
├── criterion (dev-dependency)
└── ndarray (workspace)
```

### 4.2 关键文件路径

| 文件 | 行数 | 核心内容 |
|------|------|----------|
| `src/csi_processor.rs` | 789 | CSI 预处理实现、CsiData 定义 |
| `src/phase_sanitizer.rs` | 900 | 相位净化算法、4 种展开方法 |
| `src/features.rs` | 877 | 5 类特征提取、FFT 频谱分析 |
| `src/motion.rs` | 834 | 运动检测、人体存在检测 |
| `src/lib.rs` | 117 | 模块导出、错误类型定义 |
| `Cargo.toml` | 55 | 依赖配置、benchmark 定义 |
| `tests/validation_test.rs` | 407 | 算法正确性验证测试 |

### 4.3 配置参数默认值

**CsiProcessorConfig**（`csi_processor.rs:257-272`）:
```rust
sampling_rate: 1000.0,           // 1 kHz 采样率
window_size: 256,                // 窗口大小
overlap: 0.5,                    // 50% 重叠
noise_threshold: -30.0,          // -30 dB 噪声阈值
human_detection_threshold: 0.8,  // 人体检测阈值
smoothing_factor: 0.9,           // 平滑因子
max_history_size: 500,           // 最大历史记录
```

**PhaseSanitizerConfig**（`phase_sanitizer.rs:93-106`）:
```rust
unwrapping_method: Standard,     // 标准展开方法
outlier_threshold: 3.0,          // Z-score 阈值
smoothing_window: 5,             // 平滑窗口大小
enable_outlier_removal: true,
enable_smoothing: true,
enable_noise_filtering: false,
noise_threshold: 0.05,
phase_range: (-PI, PI),
```

**MotionDetectorConfig**（`motion.rs:165-179`）:
```rust
human_detection_threshold: 0.8,
motion_threshold: 0.3,
smoothing_factor: 0.9,
amplitude_threshold: 0.1,
phase_threshold: 0.05,
history_size: 100,
adaptive_threshold: false,
amplitude_weight: 0.4,
phase_weight: 0.3,
motion_weight: 0.3,
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `criterion` | 0.5 | 基准测试框架 |
| `ndarray` | 0.15 | 多维数组运算 |
| `chrono` | 0.4 | 时间戳处理 |
| `rustfft` | 6.1 | FFT 频谱分析 |
| `num-complex` | 0.4 | 复数运算 |
| `serde` | 1.0 | 序列化支持 |
| `thiserror` | 1.0 | 错误处理 |

### 5.2 内部依赖

```toml
[dependencies]
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }

# ruvector 生态
ruvector-mincut = { workspace = true }
ruvector-attn-mincut = { workspace = true }
ruvector-attention = { workspace = true }
ruvector-solver = { workspace = true }

# midstreamer 生态
midstreamer-temporal-compare = { workspace = true }
midstreamer-attractor = { workspace = true }
```

### 5.3 特性标志

```toml
[features]
default = ["eigenvalue"]
eigenvalue = ["ndarray-linalg"]  # 启用基于特征值的人计数
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试数据真实性风险

**问题**: `create_csi_data()` 使用确定性数学模型生成测试数据，可能与真实 CSI 数据分布存在差异。

**影响**: 基准测试结果可能无法准确反映生产环境性能。

**建议**: 
```rust
// 添加基于真实数据采样的测试模式
#[cfg(feature = "realistic-bench")]
fn load_real_csi_samples() -> Vec<CsiData> {
    // 从录制数据加载真实 CSI 样本
}
```

#### 6.1.2 内存分配未计入

**问题**: 基准测试使用 `black_box(data.clone())`，但克隆操作本身的开销被计入测量。

**代码位置**（`signal_bench.rs:95-96`）:
```rust
b.iter(|| {
    sanitizer.sanitize_phase(&black_box(data.clone())).unwrap()
});
```

**建议**: 使用 Criterion 的 `BenchmarkId::new` 配合 `throughput` 进行更精确的内存吞吐测量。

#### 6.1.3 单线程限制

**问题**: 当前实现未测试并行处理性能，而实际部署可能使用多线程/多核。

### 6.2 边界条件

| 边界条件 | 当前处理 | 潜在问题 |
|---------|---------|---------|
| 空数据 | 返回错误 | 基准测试未覆盖错误路径 |
| 极小数据 (n < 18) | 跳过滤波 | `phase_sanitizer.rs:610` 直接返回原数据 |
| 极大子载波数 (>512) | 未测试 | 内存使用可能超标 |
| 非 2 的幂次 FFT | 自动补零 | 频谱分辨率损失 |

### 6.3 改进建议

#### 6.3.1 扩展基准覆盖

```rust
// 建议添加的基准测试
fn bench_parallel_processing(c: &mut Criterion) {
    // 测试 rayon 并行迭代性能
}

fn bench_memory_usage(c: &mut Criterion) {
    // 使用 dhat 或类似工具测量内存分配
}

fn bench_real_time_latency(c: &mut Criterion) {
    // 模拟实时数据流，测量端到端延迟
}
```

#### 6.3.2 配置参数扫描

当前基准测试使用固定配置，建议添加参数扫描：

```rust
// 建议：测试不同阈值配置的影响
for threshold in [0.1, 0.3, 0.5, 0.8] {
    let config = MotionDetectorConfig::builder()
        .motion_threshold(threshold)
        .build();
    // benchmark...
}
```

#### 6.3.3 与 Python 实现的对比基准

```rust
// 建议：添加与原始 Python 实现的性能对比
fn bench_python_equivalent(c: &mut Criterion) {
    // 验证 Rust 实现相比 Python 的加速比
}
```

### 6.4 性能优化机会

| 优化点 | 预期收益 | 实现复杂度 |
|-------|---------|-----------|
| SIMD 向量化 (ndarray) | 2-4x | 低（已内建） |
| 零拷贝处理 | 10-20% | 中 |
| 批处理 API | 3-5x | 中 |
| GPU 加速 (CUDA) | 10-50x | 高 |
| 固定点运算 | 2x | 中 |

### 6.5 监控与可观测性建议

```rust
// 建议：集成 tracing 进行性能剖析
#[tracing::instrument(skip(csi_data))]
pub fn preprocess(&self, csi_data: &CsiData) -> Result<CsiData, CsiProcessorError> {
    let _span = tracing::info_span!("csi_preprocess").entered();
    // ...
}
```

---

## 7. 附录

### 7.1 运行输出示例

```
CSI Preprocessing/preprocess/4x64
                        time:   [12.345 µs 12.567 µs 12.789 µs]
                        thrpt:  [20.123 Melem/s 20.456 Melem/s 20.789 Melem/s]
Phase Sanitization/sanitize/4x256
                        time:   [45.678 µs 46.012 µs 46.345 µs]
                        thrpt:  [22.123 Melem/s 22.345 Melem/s 22.567 Melem/s]
Full Pipeline/complete_signal_pipeline
                        time:   [123.456 µs 124.789 µs 126.123 µs]
```

### 7.2 相关文档

- Criterion.rs 文档: https://bheisler.github.io/criterion.rs/book/
- ndarray 文档: https://docs.rs/ndarray/
- WiFi-DensePose 架构文档: `CLAUDE.md` (项目根目录)

---

*文档结束*
