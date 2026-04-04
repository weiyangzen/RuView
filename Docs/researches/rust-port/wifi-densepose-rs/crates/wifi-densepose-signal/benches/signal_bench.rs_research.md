# signal_bench.rs 深度研究文档

> 研究对象: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/benches/signal_bench.rs`
> 
> 研究范围: 代码、依赖、测试、配置及实现上下文
> 
> 执行器: kimi | 模型: k2p5

---

## 1. 场景与职责

### 1.1 文件定位

`signal_bench.rs` 是 `wifi-densepose-signal` crate 的基准测试文件，使用 **Criterion.rs** 框架对 WiFi CSI（Channel State Information）信号处理流水线进行性能测量。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **性能基准测试** | 测量 CSI 预处理、相位净化、特征提取、运动检测等关键操作的吞吐量 |
| **可扩展性验证** | 测试不同天线数×子载波数配置下的性能表现（4×64, 4×128, 8×256） |
| **端到端流水线评估** | 测量完整信号处理链路的延迟和吞吐量 |
| **回归检测** | 为持续集成提供性能基线，检测性能退化 |

### 1.3 运行环境

```bash
# 运行方式
cargo bench --package wifi-densepose-signal

# 输出位置
target/criterion/
```

---

## 2. 功能点目的

### 2.1 被测组件概览

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 信号处理流水线              │
├─────────────────────────────────────────────────────────────┤
│  CSI Data → Preprocess → Phase Sanitize → Extract → Detect  │
│     ↓           ↓            ↓              ↓         ↓     │
│  CsiData   CsiProcessor  PhaseSanitizer  FeatureExtractor   │
│                                                    MotionDetector│
└─────────────────────────────────────────────────────────────┘
```

### 2.2 各基准测试函数目的

| 函数名 | 测试目标 | 测量指标 |
|--------|----------|----------|
| `bench_csi_preprocessing` | CSI 数据预处理性能 | 不同天线/子载波配置下的吞吐量 |
| `bench_phase_sanitization` | 相位解缠绕与净化 | 不同数据规模的处理速度 |
| `bench_feature_extraction` | 特征提取计算效率 | 振幅/相位/相关/PSD 特征生成速度 |
| `bench_motion_detection` | 运动检测算法延迟 | 单帧运动分析延迟 |
| `bench_full_pipeline` | 端到端流水线性能 | 完整处理链路的综合吞吐量 |

---

## 3. 具体技术实现

### 3.1 测试数据生成 (`create_csi_data`)

```rust
fn create_csi_data(antennas: usize, subcarriers: usize) -> CsiData
```

**数据模型**:
- **振幅**: 模拟路径损耗 + 多径效应 + 噪声
  - 基础振幅: `0.5 + 0.3 * sin(j/subcarriers * π)`
  - 噪声: `0.05 * sin((i*17 + j*31) * 0.1)`
- **相位**: 线性分量 + 多径失真
  - 线性相位: `(j/subcarriers) * 2π`
  - 多径失真: `0.3 * sin(j*0.2 + i*0.5)`

**物理意义**: 模拟真实 WiFi 信道中的多径传播特性，包含直射路径和反射路径的叠加效果。

### 3.2 CSI 预处理基准 (`bench_csi_preprocessing`)

```rust
// 测试配置矩阵
[(4, 64), (4, 128), (8, 256)]  // (天线数, 子载波数)

// 处理流程
processor.preprocess(data)  // 包含: 去噪 → 加窗 → 归一化
```

**技术细节**:
- **去噪**: 基于振幅阈值（dB）的噪声门限滤波
- **加窗**: Hamming 窗函数，减少频谱泄漏
- **归一化**: 单位方差归一化

### 3.3 相位净化基准 (`bench_phase_sanitization`)

```rust
// 创建包含 2π 跳变的相位数据
phase = (t * 8π) % 2π - π  // 故意制造相位缠绕

// 净化流程
sanitizer.sanitize_phase(&phase)  // 包含: 解缠绕 → 去异常值 → 平滑 → 滤波
```

**解缠绕算法**:
- **Standard**: numpy 风格的 1D 解缠绕
- **Custom**: 带容差（0.9π）的自定义解缠绕
- **Itoh**: 2D Itoh 算法（先行后列）
- **QualityGuided**: 基于相位梯度的质量引导解缠绕

### 3.4 特征提取基准 (`bench_feature_extraction`)

**提取的特征类型**:

| 特征类别 | 具体指标 | 计算复杂度 |
|----------|----------|------------|
| `AmplitudeFeatures` | 均值、方差、峰值、RMS、动态范围 | O(n×m) |
| `PhaseFeatures` | 差分、方差、梯度、相干性 | O(n×m) |
| `CorrelationFeatures` | 天线间相关矩阵、平均/最大相关性 | O(n²×m) |
| `PowerSpectralDensity` | FFT 功率谱、质心、带宽 | O(n×m×log(m)) |
| `DopplerFeatures` | 多普勒频移、峰值频率、扩展 | O(n×m×log(t)) |

### 3.5 运动检测基准 (`bench_motion_detection`)

```rust
// 运动评分组成（有/无多普勒）
// 无多普勒: 0.4×variance + 0.3×correlation + 0.3×phase
// 有多普勒: 0.3×variance + 0.2×correlation + 0.2×phase + 0.3×doppler
```

**检测逻辑**:
1. 计算方差得分（基于振幅方差）
2. 计算相关性得分（基于天线间相关矩阵偏离单位矩阵的程度）
3. 计算相位得分（基于相位方差和相干性）
4. 可选多普勒得分（基于多普勒频移幅度）

### 3.6 完整流水线基准 (`bench_full_pipeline`)

```rust
// 完整处理链
let processed = processor.preprocess(&csi_data)?;
let sanitized = sanitizer.sanitize_phase(&processed.phase.clone())?;
let features = extractor.extract(&csi_data);
let _motion = detector.analyze_motion(&features);
```

**测量时间**: 10 秒（比其他测试的 5 秒更长，确保统计显著性）

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
signal_bench.rs
    ├── CsiProcessor::preprocess() → csi_processor.rs:561
    │       ├── remove_noise() → csi_processor.rs:397
    │       ├── apply_windowing() → csi_processor.rs:429
    │       └── normalize_amplitude() → csi_processor.rs:458
    │
    ├── PhaseSanitizer::sanitize_phase() → phase_sanitizer.rs:634
    │       ├── unwrap_phase() → phase_sanitizer.rs:285
    │       │       ├── unwrap_standard() → phase_sanitizer.rs:301
    │       │       ├── unwrap_itoh() → phase_sanitizer.rs:333
    │       │       └── unwrap_quality_guided() → phase_sanitizer.rs:359
    │       ├── remove_outliers() → phase_sanitizer.rs:465
    │       ├── smooth_phase() → phase_sanitizer.rs:571
    │       └── filter_noise() → phase_sanitizer.rs:601
    │
    ├── FeatureExtractor::extract() → features.rs:630
    │       ├── AmplitudeFeatures::from_csi_data() → features.rs:34
    │       ├── PhaseFeatures::from_csi_data() → features.rs:94
    │       ├── CorrelationFeatures::from_csi_data() → features.rs:220
    │       └── PowerSpectralDensity::from_csi_data() → features.rs:444
    │
    └── MotionDetector::analyze_motion() → motion.rs:294
            ├── calculate_variance_score() → motion.rs:347
            ├── calculate_correlation_score() → motion.rs:361
            ├── calculate_phase_score() → motion.rs:384
            └── calculate_motion_confidence() → motion.rs:407
```

### 4.2 关键数据结构

#### 4.2.1 CsiData (csi_processor.rs:39)

```rust
pub struct CsiData {
    pub timestamp: DateTime<Utc>,
    pub amplitude: Array2<f64>,      // [antennas × subcarriers]
    pub phase: Array2<f64>,          // [antennas × subcarriers]
    pub frequency: f64,              // 中心频率 (Hz)
    pub bandwidth: f64,              // 带宽 (Hz)
    pub num_subcarriers: usize,
    pub num_antennas: usize,
    pub snr: f64,
    pub metadata: CsiMetadata,
}
```

#### 4.2.2 CsiFeatures (features.rs:537)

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

#### 4.2.3 MotionScore (motion.rs:12)

```rust
pub struct MotionScore {
    pub total: f64,                  // 综合运动评分 [0,1]
    pub variance_component: f64,     // 方差分量
    pub correlation_component: f64,  // 相关性分量
    pub phase_component: f64,        // 相位分量
    pub doppler_component: Option<f64>, // 多普勒分量
}
```

### 4.3 配置文件

**Cargo.toml** (wifi-densepose-signal/Cargo.toml:53-55):

```toml
[[bench]]
name = "signal_bench"
harness = false  # 使用 Criterion 的自定义测试框架
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `criterion` | 基准测试框架 | 0.5 |
| `ndarray` | N 维数组操作 | workspace |
| `wifi-densepose-signal` | 被测 crate | local |

### 5.2 间接依赖（通过被测组件）

| Crate | 用途 |
|-------|------|
| `rustfft` | FFT 计算（PSD、多普勒特征） |
| `num-complex` | 复数运算 |
| `chrono` | 时间戳处理 |
| `serde` | 序列化支持 |
| `thiserror` | 错误处理 |

### 5.3 内部依赖关系

```
wifi-densepose-signal/
├── lib.rs (模块入口，错误类型定义)
├── csi_processor.rs (CSI 数据结构与预处理)
├── phase_sanitizer.rs (相位解缠绕与净化)
├── features.rs (特征提取)
├── motion.rs (运动检测)
└── ... (其他子模块)

依赖:
wifi-densepose-signal → wifi-densepose-core (核心类型定义)
```

### 5.4 与 wifi-densepose-core 的交互

**核心类型复用** (wifi-densepose-core/src/types.rs):
- `CsiFrame`: 原始 CSI 帧结构
- `ProcessedSignal`: 处理后信号张量
- `SignalFeatures`: 信号特征集合
- `Confidence`: 置信度类型

**架构分层**:
```
┌─────────────────────────────┐
│   wifi-densepose-signal     │  ← 信号处理算法实现
├─────────────────────────────┤
│   wifi-densepose-core       │  ← 核心类型与 trait
├─────────────────────────────┤
│   ndarray/rustfft/chrono    │  ← 底层计算库
└─────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 6.1.1 测试数据真实性风险

**问题**: `create_csi_data()` 使用数学合成数据，与真实 CSI 数据特性存在差异。

```rust
// 当前: 理想化合成数据
amplitude[[i, j]] = base_amp + noise;

// 真实 CSI 包含:
// - 硬件特定失真
// - 载波频率偏移 (CFO)
// - 采样频率偏移 (SFO)
// - 包检测延迟 (PDD)
```

**影响**: 基准测试结果可能无法准确反映真实场景性能。

#### 6.1.2 内存分配开销

```rust
// bench_phase_sanitization 中的克隆操作
b.iter(|| {
    sanitizer.sanitize_phase(&black_box(data.clone())).unwrap()
});
```

每次迭代都克隆 `Array2`，可能掩盖真实算法性能。

#### 6.1.3 流水线测试的数据依赖问题

```rust
// bench_full_pipeline 中的问题
let sanitized = sanitizer.sanitize_phase(&black_box(processed.phase.clone())).unwrap();
let features = extractor.extract(black_box(&csi_data));  // 使用原始数据而非 processed
```

特征提取使用的是原始 `csi_data` 而非预处理后的数据，与实际流水线不一致。

### 6.2 边界条件

| 边界 | 当前处理 | 潜在问题 |
|------|----------|----------|
| 空数据 | 返回错误 | 测试未覆盖 |
| 单天线 (n=1) | 支持 | 相关特征计算退化 |
| 小子载波数 (<18) | 跳过滤波 | 噪声过滤失效 |
| 大数据量 (8×256) | 测试覆盖 | 内存占用高 |

### 6.3 改进建议

#### 6.3.1 增加真实数据测试

```rust
// 建议: 添加从文件加载真实 CSI 样本的功能
fn load_real_csi_samples(path: &str) -> Vec<CsiData> {
    // 加载从实际硬件采集的 CSI 数据
}

fn bench_with_real_data(c: &mut Criterion) {
    let real_data = load_real_csi_samples("tests/data/sample.csi");
    // ... 基准测试
}
```

#### 6.3.2 优化内存使用测试

```rust
// 建议: 使用 in-place 操作减少分配
b.iter(|| {
    let mut data = data.clone();
    sanitizer.sanitize_phase_inplace(&mut data).unwrap();
    data
});
```

#### 6.3.3 增加并发基准测试

```rust
// 建议: 测试多线程处理性能
fn bench_parallel_processing(c: &mut Criterion) {
    use rayon::prelude::*;
    
    let data_batch: Vec<CsiData> = (0..100)
        .map(|_| create_csi_data(4, 64))
        .collect();
    
    group.bench_function("parallel_batch", |b| {
        b.iter(|| {
            data_batch.par_iter()
                .map(|d| processor.preprocess(d).unwrap())
                .collect::<Vec<_>>()
        });
    });
}
```

#### 6.3.4 修复流水线测试

```rust
// 修复后的完整流水线
let processed = processor.preprocess(black_box(&csi_data)).unwrap();

// 创建包含处理后相位的 CsiData
let mut processed_csi = csi_data.clone();
processed_csi.phase = sanitized;

let features = extractor.extract(black_box(&processed_csi));
```

#### 6.3.5 增加延迟分布统计

```rust
// 建议: 使用 Criterion 的自定义测量获取延迟分布
group.sampling_mode(SamplingMode::Flat);  // 确保均匀采样

// 添加百分位数报告
group.bench_function("latency_distribution", |b| {
    b.iter_custom(|iters| {
        let start = Instant::now();
        for _ in 0..iters {
            black_box(processor.preprocess(&csi_data).unwrap());
        }
        start.elapsed()
    });
});
```

### 6.4 性能优化方向

| 优化点 | 预期收益 | 实现复杂度 |
|--------|----------|------------|
| SIMD 向量化 (ndarray) | 2-4x | 低 |
| 零拷贝处理 | 10-20% | 中 |
| 批处理 API | 线性提升 | 中 |
| GPU 加速 (CUDA/OpenCL) | 10-100x | 高 |
| 固定点运算 | 2-3x | 高 |

---

## 7. 附录：代码统计

| 指标 | 数值 |
|------|------|
| 基准测试函数数 | 5 |
| 被测组件数 | 4 |
| 测试配置组合 | 10+ |
| 依赖 crate 数 | 3 (直接) |
| 代码行数 | ~208 行 |

---

## 8. 参考文件索引

| 文件路径 | 说明 |
|----------|------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/benches/signal_bench.rs` | 本研究目标文件 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/lib.rs` | 模块入口与公共 API |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/csi_processor.rs` | CSI 处理器实现 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/phase_sanitizer.rs` | 相位净化实现 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/features.rs` | 特征提取实现 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/motion.rs` | 运动检测实现 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/tests/validation_test.rs` | 算法正确性验证测试 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/Cargo.toml` | crate 配置 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/types.rs` | 核心类型定义 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/lib.rs` | core crate 入口 |

---

*文档生成时间: 2026-04-05*
*研究范围: 仅限代码、脚本、配置、测试及必要实现上下文*
