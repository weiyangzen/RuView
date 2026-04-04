# WiFi-DensePose Signal Processing Benchmarks 研究文档

## 研究对象

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/benches/`

**核心文件**: `signal_bench.rs` - 综合性能基准测试套件

---

## 1. 场景与职责

### 1.1 定位与用途

该基准测试目录属于 `wifi-densepose-signal` crate 的性能测试基础设施，使用 **Criterion.rs** 框架实现。其核心职责包括：

1. **性能回归检测**: 监控 CSI 信号处理各阶段的执行时间，防止性能退化
2. **吞吐量评估**: 测量不同天线配置（4x64, 4x128, 8x256）下的数据处理能力
3. **算法优化验证**: 为相位解包裹、特征提取等计算密集型操作提供量化指标
4. **CI/CD 集成**: 生成 HTML 报告（`criterion` feature 启用），支持持续集成中的性能门禁

### 1.2 测试覆盖范围

基准测试覆盖 WiFi-DensePose 信号处理流水线的四个核心阶段：

```
原始 CSI 数据 → CSI 预处理 → 相位净化 → 特征提取 → 运动检测
                    ↓              ↓            ↓            ↓
              bench_csi_     bench_phase_  bench_feature_  bench_motion_
              preprocessing  sanitization  extraction      detection
```

### 1.3 执行上下文

- **触发方式**: `cargo bench --package wifi-densepose-signal`
- **测量时长**: 各基准组默认 5 秒，完整流水线 10 秒
- **输出位置**: `target/criterion/` 目录下生成 HTML 报告与图表

---

## 2. 功能点目的

### 2.1 基准测试函数详解

| 函数名 | 测试目标 | 输入规模 | 核心指标 |
|--------|----------|----------|----------|
| `bench_csi_preprocessing` | CSI 预处理管道性能 | (4,64), (4,128), (8,256) 天线×子载波 | 每元素处理时间 |
| `bench_phase_sanitization` | 相位解包裹与净化 | 64/128/256/512 子载波 | 相位数据吞吐量 |
| `bench_feature_extraction` | 特征提取计算效率 | 64/128/256 子载波 | 特征生成速率 |
| `bench_motion_detection` | 运动检测延迟 | 固定 4x64 配置 | 单次检测耗时 |
| `bench_full_pipeline` | 端到端流水线性能 | 4x64 配置 | 完整处理周期 |

### 2.2 测试数据生成策略

`create_csi_data()` 函数生成模拟真实 WiFi 信道的合成数据：

```rust
// 幅度模型: 路径损耗 + 多径效应 + 噪声
base_amp = 0.5 + 0.3 * sin(j/subcarriers * π)
noise = 0.05 * sin((i*17 + j*31) * 0.1)
amplitude = base_amp + noise

// 相位模型: 线性分量 + 多径失真
linear_phase = (j/subcarriers) * 2π
multipath = 0.3 * sin(j*0.2 + i*0.5)
phase = wrap(linear_phase + multipath, [-π, π])
```

该模型模拟了 IEEE 802.11 标准 WiFi 信号的典型特征，包括：
- **频率选择性衰落**: 通过子载波间的正弦变化模拟
- **空间多样性**: 不同天线间的相位偏移
- **加性噪声**: 高斯分布的随机扰动

### 2.3 吞吐量计算逻辑

```rust
// 以 CSI 预处理为例
group.throughput(Throughput::Elements((antennas * subcarriers) as u64));
// 报告单位: 元素/秒 (elements/s)
```

吞吐量基于天线数×子载波数的乘积计算，而非原始字节数，这反映了 CSI 处理算法的计算复杂度与矩阵尺寸的直接关联。

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 预处理流程 (`CsiProcessor::preprocess`)

```rust
pub fn preprocess(&self, csi_data: &CsiData) -> Result<CsiData, CsiProcessorError> {
    // 1. 噪声移除: 基于 dB 阈值创建掩码，过滤低幅度样本
    let cleaned = self.preprocessor.remove_noise(csi_data)?;
    
    // 2. 加窗处理: 应用 Hamming 窗减少频谱泄漏
    let windowed = self.preprocessor.apply_windowing(&cleaned)?;
    
    // 3. 幅度归一化: 单位方差标准化
    let normalized = self.preprocessor.normalize_amplitude(&windowed)?;
    
    Ok(normalized)
}
```

**技术细节**:
- **Hamming 窗公式**: `w[n] = 0.54 - 0.46 * cos(2πn/(N-1))`
- **噪声阈值**: 默认 -30 dB，通过 `CsiProcessorConfig` 配置
- **复杂度**: O(antennas × subcarriers) 每帧

#### 3.1.2 相位净化流程 (`PhaseSanitizer::sanitize_phase`)

```rust
pub fn sanitize_phase(&mut self, phase_data: &Array2<f64>) -> Result<Array2<f64>, PhaseSanitizationError> {
    // 1. 输入验证: 检查空数据和范围边界
    self.validate_phase_data(phase_data)?;
    
    // 2. 相位解包裹: 消除 2π 跳变
    let unwrapped = self.unwrap_phase(phase_data)?;
    
    // 3. 异常值移除: Z-score 检测 + 线性插值
    let cleaned = self.remove_outliers(&unwrapped)?;
    
    // 4. 平滑处理: 移动平均滤波
    let smoothed = self.smooth_phase(&cleaned)?;
    
    // 5. 噪声过滤: 双向指数平滑（零相位滤波）
    let filtered = self.filter_noise(&smoothed)?;
    
    Ok(filtered)
}
```

**解包裹算法实现**:

```rust
fn unwrap_1d(data: &mut [f64]) {
    let mut correction = 0.0;
    let mut prev_wrapped = data[0];
    
    for i in 1..data.len() {
        let diff = data[i] - prev_wrapped;
        if diff > PI {
            correction -= 2.0 * PI;  // 检测到正向跳变
        } else if diff < -PI {
            correction += 2.0 * PI;  // 检测到负向跳变
        }
        data[i] += correction;
        prev_wrapped = data[i] - correction;  // 保留原始包裹值
    }
}
```

**支持的解包裹方法**:
- `Standard`: numpy 风格行优先解包裹
- `Custom`: 带容差 (0.9π) 的鲁棒解包裹
- `Itoh`: 2D Itoh 方法（先行后列）
- `QualityGuided`: 基于相位梯度的质量引导解包裹

#### 3.1.3 特征提取流程 (`FeatureExtractor::extract`)

```rust
pub fn extract(&self, csi_data: &CsiData) -> CsiFeatures {
    CsiFeatures {
        amplitude: AmplitudeFeatures::from_csi_data(csi_data),      // 幅度统计
        phase: PhaseFeatures::from_csi_data(csi_data),              // 相位特征
        correlation: CorrelationFeatures::from_csi_data(csi_data),  // 天线相关性
        doppler: None,  // 需要历史数据
        psd: PowerSpectralDensity::from_csi_data(csi_data, self.config.fft_size),
        timestamp: Utc::now(),
        metadata: FeatureMetadata { ... },
    }
}
```

**特征类型详解**:

| 特征类别 | 计算内容 | 输出维度 |
|----------|----------|----------|
| `AmplitudeFeatures` | 每子载波均值/方差、全局峰值/RMS/动态范围 | mean[subcarriers], variance[subcarriers] |
| `PhaseFeatures` | 相邻子载波相位差、方差、梯度、相干性 | difference[subcarriers-1], variance[subcarriers] |
| `CorrelationFeatures` | 天线间相关系数矩阵 | matrix[antennas×antennas] |
| `DopplerFeatures` | 基于时序 FFT 的多普勒频移估计 | shifts[subcarriers] |
| `PowerSpectralDensity` | 功率谱密度、质心、带宽 | values[fft_size] |

**多普勒特征计算**:

```rust
// 对每个子载波执行 FFT 检测频率偏移
for j in 0..num_subcarriers {
    let mut buffer: Vec<Complex64> = history
        .iter()
        .map(|csi| Complex64::new(csi.amplitude[[0, j]], 0.0))
        .collect();
    
    fft.process(&mut buffer);
    
    // 寻找非 DC 峰值
    let (max_idx, max_mag) = find_peak(&buffer[1..]);
    let doppler_freq = if max_idx <= num_samples/2 {
        max_idx * freq_resolution
    } else {
        (max_idx - num_samples) * freq_resolution  // 负频率
    };
    shifts[j] = doppler_freq;
}
```

#### 3.1.4 运动检测流程 (`MotionDetector::analyze_motion`)

```rust
pub fn analyze_motion(&self, features: &CsiFeatures) -> MotionAnalysis {
    // 多维度运动评分计算
    let variance_score = self.calculate_variance_score(&features.amplitude);
    let correlation_score = self.calculate_correlation_score(&features.correlation);
    let phase_score = self.calculate_phase_score(&features.phase);
    let doppler_score = features.doppler.as_ref().map(|d| {
        (d.mean_magnitude / 100.0).clamp(0.0, 1.0)
    });
    
    // 加权融合
    let motion_score = MotionScore::new(
        variance_score, 
        correlation_score, 
        phase_score, 
        doppler_score
    );
    
    MotionAnalysis { score: motion_score, ... }
}
```

**权重配置**:
- 无多普勒: `0.4×variance + 0.3×correlation + 0.3×phase`
- 有多普勒: `0.3×variance + 0.2×correlation + 0.2×phase + 0.3×doppler`

### 3.2 关键数据结构

#### 3.2.1 CSI 数据容器 (`CsiData`)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiData {
    pub timestamp: DateTime<Utc>,           // UTC 时间戳
    pub amplitude: Array2<f64>,             // [antennas, subcarriers]
    pub phase: Array2<f64>,                 // [antennas, subcarriers], radians
    pub frequency: f64,                     // 中心频率 (Hz), 默认 5GHz
    pub bandwidth: f64,                     // 带宽 (Hz), 默认 20MHz
    pub num_subcarriers: usize,             // 子载波数量
    pub num_antennas: usize,                // 天线数量
    pub snr: f64,                           // 信噪比 (dB)
    pub metadata: CsiMetadata,              // 处理状态标记
}
```

#### 3.2.2 配置结构体

```rust
// CSI 处理器配置
pub struct CsiProcessorConfig {
    pub sampling_rate: f64,                 // 采样率 (Hz), 默认 1000
    pub window_size: usize,                 // 处理窗口大小, 默认 256
    pub overlap: f64,                       // 重叠率 (0-1), 默认 0.5
    pub noise_threshold: f64,               // 噪声阈值 (dB), 默认 -30
    pub human_detection_threshold: f64,     // 人体检测阈值, 默认 0.8
    pub smoothing_factor: f64,              // 平滑因子, 默认 0.9
    pub max_history_size: usize,            // 历史缓存大小, 默认 500
}

// 相位净化器配置
pub struct PhaseSanitizerConfig {
    pub unwrapping_method: UnwrappingMethod, // 解包裹算法
    pub outlier_threshold: f64,              // Z-score 阈值, 默认 3.0
    pub smoothing_window: usize,             // 平滑窗口, 默认 5
    pub enable_outlier_removal: bool,        // 启用异常值移除
    pub enable_smoothing: bool,              // 启用平滑
    pub enable_noise_filtering: bool,        // 启用噪声过滤
    pub noise_threshold: f64,                // 噪声截止频率 (0-1)
    pub phase_range: (f64, f64),             // 有效相位范围, 默认 [-π, π]
}
```

#### 3.2.3 统计跟踪结构

```rust
// 处理统计
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct ProcessingStatistics {
    pub total_processed: usize,
    pub processing_errors: usize,
    pub human_detections: usize,
    pub history_size: usize,
}

// 净化统计
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct SanitizationStatistics {
    pub total_processed: usize,
    pub outliers_removed: usize,
    pub sanitization_errors: usize,
}
```

### 3.3 核心算法协议

#### 3.3.1 异常值检测协议 (Z-Score)

```rust
fn detect_outliers(&mut self, phase_data: &Array2<f64>) -> Result<Array2<bool>, _> {
    for i in 0..nrows {
        let row = phase_data.row(i);
        let mean = row.mean().unwrap_or(0.0);
        let std = calculate_std(&row.to_vec());
        
        for j in 0..ncols {
            let z_score = (phase_data[[i, j]] - mean).abs() / (std + 1e-8);
            if z_score > self.config.outlier_threshold {
                outlier_mask[[i, j]] = true;
                self.statistics.outliers_removed += 1;
            }
        }
    }
}
```

#### 3.3.2 线性插值协议

```rust
fn linear_interpolate(&self, x: usize, xs: &[usize], ys: &[f64]) -> f64 {
    // 二分查找定位相邻有效点
    let (lower_idx, upper_idx) = binary_search_bounds(x, xs);
    
    if lower_idx == upper_idx {
        return ys[lower_idx];
    }
    
    // 线性插值公式
    let x0 = xs[lower_idx] as f64;
    let x1 = xs[upper_idx] as f64;
    y0 + (y1 - y0) * (x as f64 - x0) / (x1 - x0)
}
```

#### 3.3.3 时序平滑协议 (指数移动平均)

```rust
fn apply_temporal_smoothing(&mut self, raw_confidence: f64) -> f64 {
    let smoothed = self.config.smoothing_factor * self.previous_confidence
        + (1.0 - self.config.smoothing_factor) * raw_confidence;
    self.previous_confidence = smoothed;
    smoothed
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 基准测试文件

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/benches/
└── signal_bench.rs          # 主基准测试文件 (208 行)
```

### 4.2 被测试模块

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/
├── lib.rs                    # 库入口，类型重导出
├── csi_processor.rs          # CSI 预处理 (789 行)
│   ├── CsiData               # 数据容器
│   ├── CsiProcessor          # 主处理器
│   ├── CsiPreprocessor       # 预处理实现
│   └── ProcessingStatistics  # 统计跟踪
├── phase_sanitizer.rs        # 相位净化 (900 行)
│   ├── PhaseSanitizer        # 主净化器
│   ├── UnwrappingMethod      # 解包裹方法枚举
│   └── SanitizationStatistics
├── features.rs               # 特征提取 (877 行)
│   ├── FeatureExtractor      # 特征提取器
│   ├── AmplitudeFeatures     # 幅度特征
│   ├── PhaseFeatures         # 相位特征
│   ├── CorrelationFeatures   # 相关性特征
│   ├── DopplerFeatures       # 多普勒特征
│   └── PowerSpectralDensity  # 功率谱密度
├── motion.rs                 # 运动检测 (834 行)
│   ├── MotionDetector        # 运动检测器
│   ├── MotionScore           # 运动评分
│   └── HumanDetectionResult  # 检测结果
└── ruvsense/                 # RuvSense 多静态感知模块
    ├── mod.rs                # 模块入口 (327 行)
    ├── multiband.rs          # 多频段融合
    ├── phase_align.rs        # 相位对齐
    ├── multistatic.rs        # 多静态融合
    ├── coherence.rs          # 相干性评分
    ├── coherence_gate.rs     # 相干门控
    └── pose_tracker.rs       # 姿态跟踪
```

### 4.3 依赖 Crate

```
rust-port/wifi-densepose-rs/crates/
├── wifi-densepose-core/      # 核心类型定义
│   ├── src/types.rs          # CsiFrame, ProcessedSignal, PoseEstimate
│   ├── src/traits.rs         # SignalProcessor, NeuralInference
│   └── src/error.rs          # 错误类型
└── wifi-densepose-signal/
    └── Cargo.toml            # 依赖声明
```

### 4.4 外部依赖

```toml
[dependencies]
# 核心数学/数组处理
ndarray = "..."               # N 维数组
ndarray-linalg = "..."        # BLAS/LAPACK 线性代数 (可选 eigenvalue feature)
num-complex = "..."           # 复数运算
num-traits = "..."            # 数值 trait

# 信号处理
rustfft = "..."               # FFT 实现

# 图算法/注意力机制
ruvector-mincut = "..."       # 最小割
ruvector-attn-mincut = "..."  # 注意力最小割
ruvector-attention = "..."    # 注意力机制
ruvector-solver = "..."       # Neumann 求解器

# 时序分析 (ADR-032a)
midstreamer-temporal-compare = "..."
midstreamer-attractor = "..."

[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
proptest = "..."              # 属性测试
```

---

## 5. 依赖与外部交互

### 5.1 与 wifi-densepose-core 的交互

```rust
// wifi-densepose-signal 使用 core 中的基础类型
use wifi_densepose_core::{
    CsiFrame, ProcessedSignal, SignalFeatures,
    PoseEstimate, PersonPose, Keypoint, KeypointType,
    Confidence, Timestamp, FrameId, DeviceId,
};
```

**数据流向**:

```
硬件 CSI 采集 → CsiFrame (core) → CsiData (signal)
                                    ↓
                            信号处理流水线
                                    ↓
                            ProcessedSignal (core) → 神经网络推理
```

### 5.2 与 RuvSense 子系统的交互

RuvSense 模块（ADR-029）实现了多静态 WiFi 感知的高级功能：

```rust
// RuvSensePipeline 协调完整感知流程
pub struct RuvSensePipeline {
    config: RuvSenseConfig,
    phase_aligner: PhaseAligner,           // 相位对齐
    coherence_state: CoherenceState,       // 相干性状态
    gate_policy: GatePolicy,               // 门控策略
    frame_counter: u64,
}
```

**流水线阶段**:

1. **Multi-Band Fusion** (`multiband.rs`): 聚合信道跳变的 CSI 帧
2. **Phase Alignment** (`phase_align.rs`): 使用 `ruvector-solver::NeumannSolver` 校正 LO 相位旋转
3. **Multistatic Fusion** (`multistatic.rs`): N 节点观测融合为 `FusedSensingFrame`
4. **Coherence Scoring** (`coherence.rs`): 计算子载波 z-score 相干性
5. **Coherence Gating** (`coherence_gate.rs`): 门控决策 (Accept/PredictOnly/Reject/Recalibrate)
6. **Pose Tracking** (`pose_tracker.rs`): 17 关键点 Kalman 跟踪

### 5.3 Criterion.rs 集成细节

```rust
// 基准组配置
let mut group = c.benchmark_group("CSI Preprocessing");
group.measurement_time(Duration::from_secs(5));
group.throughput(Throughput::Elements(elements as u64));

// 参数化基准
group.bench_with_input(
    BenchmarkId::new("preprocess", format!("{}x{}", antennas, subcarriers)),
    &csi_data,
    |b, data| {
        b.iter(|| {
            processor.preprocess(black_box(data)).unwrap()
        });
    },
);
```

**关键配置**:
- `black_box`: 防止编译器优化消除被测代码
- `Throughput::Elements`: 基于处理元素数量而非时间报告吞吐量
- `BenchmarkId`: 生成结构化输出 ID，支持参数化比较

---

## 6. 风险、边界与改进建议

### 6.1 当前限制与风险

#### 6.1.1 测试数据局限性

**风险**: 基准测试使用合成数据，可能与真实硬件 CSI 特征不符

```rust
// 当前: 理想化正弦模型
amplitude[[i, j]] = base_amp + noise;

// 真实 CSI 可能包含:
// - 载波频率偏移 (CFO)
// - 采样频率偏移 (SFO)
// - 包检测延迟 (PDD)
// - 硬件特定相位偏移
```

**影响**: 性能测量可能无法反映真实场景的计算负载

#### 6.1.2 内存分配模式

**风险**: 基准测试中频繁克隆数据影响测量精度

```rust
// signal_bench.rs:95
b.iter(|| {
    sanitizer.sanitize_phase(&black_box(data.clone())).unwrap()
    //                              ^^^^^ 每次迭代都克隆
});
```

**影响**: 克隆开销可能被计入被测函数时间

#### 6.1.3 单线程假设

**风险**: 当前实现假设单线程执行，未评估并行化潜力

```rust
// 特征提取中的串行循环
for j in 0..ncols {
    for i in 0..nrows {
        // 天线/子载波处理可并行
    }
}
```

### 6.2 边界条件

| 边界 | 当前处理 | 潜在问题 |
|------|----------|----------|
| 空输入 | 返回错误 | 需调用方处理 |
| 单天线 (n=1) | 支持 | 相关性特征退化 |
| 单个子载波 | 支持 | 相位差特征为空 |
| 历史不足 (Doppler) | 返回 None | 调用方需检查 Option |
| 相位越界 | 返回错误 | 需预处理归一化 |

### 6.3 改进建议

#### 6.3.1 基准测试增强

1. **真实数据基准**: 添加从硬件采集的 CSI 样本作为测试输入

```rust
// 建议添加
fn load_real_csi_samples() -> Vec<CsiData> {
    // 从文件加载真实 CSI 数据
    serde_json::from_str(include_str!("../test_data/real_csi.json"))
}
```

2. **内存池基准**: 评估使用对象池减少分配的性能收益

3. **并发基准**: 添加多线程处理基准

```rust
#[cfg(feature = "parallel")]
fn bench_parallel_preprocessing(c: &mut Criterion) {
    // 使用 rayon 并行处理多天线数据
}
```

#### 6.3.2 算法优化机会

1. **SIMD 优化**: 相位解包裹和特征提取可使用 SIMD 加速

```rust
// 当前: 标量循环
for j in 0..ncols { ... }

// 优化: 使用 ndarray 的 SIMD 后端或 packed_simd
```

2. **增量计算**: 历史相关的 Doppler 特征可增量更新而非全量重算

3. **缓存优化**: 相关系数矩阵计算可复用中间结果

#### 6.3.3 可观测性增强

1. **火焰图集成**: 添加 `pprof` 支持生成 CPU 火焰图

```toml
[dev-dependencies]
pprof = { version = "0.13", features = ["criterion", "flamegraph"] }
```

2. **内存分析**: 集成 `dhat` 进行堆分配分析

3. **缓存命中率**: 使用 `cachegrind` 评估缓存效率

#### 6.3.4 配置建议

```rust
// 建议添加自适应配置
pub struct AdaptiveConfig {
    /// 根据 CPU 负载动态调整处理精度
    pub quality_preset: QualityPreset,  // Fast/Balanced/HighQuality
    /// 自动选择最优解包裹算法
    pub auto_select_unwrap: bool,
    /// 根据数据特征跳过不必要的处理阶段
    pub stage_skip_heuristics: bool,
}
```

### 6.4 测试覆盖缺口

当前基准测试未覆盖：

1. **RuvSense 完整流水线**: `RuvSensePipeline` 的端到端性能
2. **多节点融合**: `multistatic.rs` 的 N 节点融合性能
3. **姿态跟踪**: `pose_tracker.rs` 的 Kalman 滤波性能
4. **错误处理路径**: 异常输入的处理开销

**建议添加**:

```rust
fn bench_ruvsense_pipeline(c: &mut Criterion) {
    let mut pipeline = RuvSensePipeline::new();
    let multi_node_csi = create_multi_node_csi(4, 3); // 4 节点, 3 信道
    
    c.bench_function("ruvsense_full_pipeline", |b| {
        b.iter(|| pipeline.process(black_box(&multi_node_csi)));
    });
}
```

---

## 7. 总结

`wifi-densepose-signal/benches/signal_bench.rs` 是一个结构良好的性能基准测试套件，使用 Criterion.rs 框架对 WiFi-DensePose 信号处理的核心流水线进行全面性能评估。测试覆盖了 CSI 预处理、相位净化、特征提取和运动检测四个关键阶段，通过参数化基准支持不同天线配置的吞吐量测量。

主要技术亮点包括：
- 基于物理模型的合成 CSI 数据生成
- 多种相位解包裹算法的性能对比
- 多维度运动评分的计算效率评估
- HTML 报告生成支持 CI/CD 集成

改进方向应聚焦于真实数据基准、SIMD 优化、并发性能评估以及 RuvSense 高级功能的基准覆盖。

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/benches/ 及其直接依赖*
*代码版本: 基于当前工作目录状态*
