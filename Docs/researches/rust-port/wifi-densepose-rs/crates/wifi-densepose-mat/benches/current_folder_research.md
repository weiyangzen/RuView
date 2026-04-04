# wifi-densepose-mat Benchmarks 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/benches/`  
**目标文件**: `detection_bench.rs`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`benches/detection_bench.rs` 是 **wifi-densepose-mat** crate 的性能基准测试套件，属于 WiFi-DensePose 项目的 **Mass Casualty Assessment Tool (MAT)** 组件。该 crate 是一个基于 WiFi CSI (Channel State Information) 的灾难幸存者检测与定位系统，用于地震、建筑倒塌、雪崩等灾害场景。

### 1.2 核心职责

该 benchmark 文件承担以下关键职责：

1. **算法性能基准**: 为生命体征检测算法建立性能基线，包括呼吸检测、心跳检测、运动分类
2. **管道吞吐量测试**: 测量完整检测管道的处理能力（标准管道 vs 完整管道）
3. **定位算法评估**: 评估三角测量和深度估计算法的计算效率
4. **警报生成性能**: 测试警报生成系统的响应速度
5. **CSI 缓冲区操作**: 测量数据缓冲和增量处理的性能特征

### 1.3 运行环境

```bash
# 运行所有 benchmarks
cargo bench --package wifi-densepose-mat

# 运行特定 benchmark 组
cargo bench --package wifi-densepose-mat breathing_detection
cargo bench --package wifi-densepose-mat detection_pipeline
```

---

## 2. 功能点目的

### 2.1 生命体征检测 Benchmarks

| Benchmark Group | 目的 | 关键指标 |
|----------------|------|---------|
| `breathing_detection` | 评估呼吸检测算法在不同信号长度、噪声水平、呼吸频率下的性能 | 吞吐量 (samples/sec), 延迟 |
| `heartbeat_detection` | 评估心跳检测（微多普勒分析）的性能 | 处理速度, 不同心率下的稳定性 |
| `movement_classification` | 评估运动分类器对不同类型运动的识别性能 | 分类延迟, 准确性 |

### 2.2 管道与定位 Benchmarks

| Benchmark Group | 目的 | 关键指标 |
|----------------|------|---------|
| `detection_pipeline` | 测量完整检测管道的端到端性能 | 整体吞吐量, 多人场景扩展性 |
| `triangulation` | 评估基于 RSSI/ToA 的定位算法 | 定位计算延迟, 传感器数量扩展性 |
| `depth_estimation` | 评估穿透废墟的深度估计算法 | 深度计算速度, 不同材料类型下的性能 |

### 2.3 系统组件 Benchmarks

| Benchmark Group | 目的 | 关键指标 |
|----------------|------|---------|
| `alert_generation` | 测量警报生成和分派的性能 | 警报生成延迟, 批量处理能力 |
| `csi_buffer` | 评估 CSI 数据缓冲区操作 | 数据追加速度, 内存效率 |

---

## 3. 具体技术实现

### 3.1 测试数据生成器

Benchmark 使用确定性合成信号生成器，避免随机性导致的测量偏差：

```rust
// 生成干净呼吸信号（正弦波）
fn generate_breathing_signal(rate_bpm: f64, sample_rate: f64, duration_secs: f64) -> Vec<f64>

// 生成带噪声的呼吸信号
fn generate_noisy_breathing_signal(rate_bpm, sample_rate, duration_secs, noise_level) -> Vec<f64>

// 生成心跳信号（微多普勒特征）
fn generate_heartbeat_signal(rate_bpm, sample_rate, duration_secs) -> Vec<f64>
// 使用复合波形: 0.3*sin(phase) + 0.1*sin(2*phase) + 0.05*sin(3*phase)

// 生成组合生命体征信号（呼吸+心跳）
fn generate_combined_vital_signal(breathing_rate, heart_rate, sample_rate, duration_secs) -> (Vec<f64>, Vec<f64>)

// 生成多人场景信号（叠加多个不同频率的信号）
fn generate_multi_person_signal(person_count, sample_rate, duration_secs) -> Vec<f64>

// 生成运动信号（粗大运动/震颤/周期性）
fn generate_movement_signal(movement_type, sample_rate, duration_secs) -> Vec<f64>
```

### 3.2 关键数据结构

#### 3.2.1 CSI 数据缓冲区 (`CsiDataBuffer`)

```rust
#[derive(Debug, Default)]
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,   // 幅度样本
    pub phases: Vec<f64>,       // 相位样本（已解卷绕）
    pub timestamps: Vec<f64>,   // 样本时间戳
    pub sample_rate: f64,       // 采样率 (Hz)
}
```

缓冲区操作：
- `add_samples()`: 批量添加样本，自动生成时间戳
- `duration()`: 计算缓冲区数据时长
- `has_sufficient_data(min_duration)`: 检查是否有足够数据进行分析

#### 3.2.2 检测器配置

**呼吸检测器配置** (`BreathingDetectorConfig`):
```rust
pub struct BreathingDetectorConfig {
    pub min_rate_bpm: f32,        // 4.0 (最慢呼吸)
    pub max_rate_bpm: f32,        // 40.0 (应激快速呼吸)
    pub min_amplitude: f32,       // 0.1
    pub window_size: usize,       // 512 样本
    pub window_overlap: f32,      // 0.5 (50% 重叠)
    pub confidence_threshold: f32, // 0.3
}
```

**心跳检测器配置** (`HeartbeatDetectorConfig`):
```rust
pub struct HeartbeatDetectorConfig {
    pub min_rate_bpm: f32,         // 30.0 (心动过缓)
    pub max_rate_bpm: f32,         // 200.0 (极端心动过速)
    pub min_signal_strength: f64,  // 0.05
    pub window_size: usize,        // 1024
    pub enhanced_processing: bool, // true
    pub confidence_threshold: f32, // 0.4
}
```

**运动分类器配置** (`MovementClassifierConfig`):
```rust
pub struct MovementClassifierConfig {
    pub movement_threshold: f64,      // 0.1
    pub gross_movement_threshold: f64, // 0.5
    pub window_size: usize,           // 100
    pub periodicity_threshold: f64,   // 0.3
}
```

### 3.3 核心算法流程

#### 3.3.1 呼吸检测算法

```
输入: CSI 幅度样本, 采样率
输出: BreathingPattern (可选)

1. 检查样本数 >= window_size (512)
2. 应用 Hanning 窗进行 FFT 计算频谱
3. 在呼吸频率范围 (0.067-0.67 Hz) 内寻找主导频率
4. 计算频谱峰值和幅度
5. 检查幅度阈值 (min_amplitude)
6. 计算规律性 (regularity) - 基于峰值能量集中度
7. 根据频率和规律性分类呼吸类型
8. 计算综合置信度 = 0.4*幅度分数 + 0.6*规律性分数
9. 返回检测结果（如果置信度 >= threshold）
```

关键代码路径：`src/detection/breathing.rs:138-184`

#### 3.3.2 心跳检测算法（微多普勒分析）

```
输入: CSI 相位样本, 采样率, 已知呼吸频率 (可选)
输出: HeartbeatSignature (可选)

1. 检查样本数 >= window_size (1024)
2. 如果已知呼吸频率：
   - 应用陷波滤波器去除呼吸基频和谐波
3. 否则：应用高通滤波器 (0.8 Hz 截止)
4. 应用 Blackman 窗进行 FFT
5. 在心跳频率范围 (0.5-3.3 Hz) 寻找主导频率
6. 验证峰值是真实局部最大值
7. 计算心率变异性 (HRV) - 基于 -3dB 带宽
8. 分类信号强度 (Strong/Moderate/Weak/VeryWeak)
9. 计算置信度 = 0.7*强度分数 + 0.3*HRV分数
10. 返回检测结果
```

关键代码路径：`src/detection/heartbeat.rs:140-195`

#### 3.3.3 三角测量算法

**RSSI 定位**:
```
输入: 传感器位置列表, RSSI 测量值列表
输出: Coordinates3D (可选)

1. 使用对数距离路径损耗模型将 RSSI 转换为距离
   d = d_0 * 10^((RSSI_0 - RSSI) / (10 * n))
   
2. 构建线性化最小二乘系统 A * [x, y]^T = b
   - 使用第一个传感器作为参考点
   
3. 求解正规方程: (A^T * A)^-1 * A^T * b
   - 使用 Cramer 法则求解 2x2 系统
   
4. 计算位置不确定性 (基于残差 RMSE)
5. 计算 GDOP (几何精度因子)
6. 返回位置（如果不确定性在阈值内）
```

关键代码路径：`src/localization/triangulation.rs:63-177`

**ToA 定位**:
```
输入: 传感器位置列表, ToA 测量值列表 (纳秒)
输出: Coordinates3D (可选)

1. 将 ToA 转换为距离: d = (toa * 1e-9 * c) / 2 (往返)
2. 复用 trilaterate() 方法进行定位
```

#### 3.3.4 深度估计算法

```
输入: 信号衰减 (dB), 水平距离 (m), 废墟剖面
输出: DepthEstimate (可选)

1. 计算自由空间路径损耗 FSPL
2. 废墟衰减 = 总衰减 - FSPL
3. 获取材料衰减系数 (DebrisProfile::attenuation_factor())
4. 深度 = 废墟衰减 / 衰减系数
5. 计算不确定性 = 基础不确定性 + 深度*0.15 + 材料不确定性
6. 置信度 = (1 - 深度/max_depth).max(0.3)
```

材料衰减系数表：
| 材料 | 衰减系数 (dB/m) |
|------|----------------|
| Snow | 0.5 |
| Wood | 1.5 |
| LightConcrete | 3.0 |
| Soil | 4.0 |
| Mixed | 4.5 |
| HeavyConcrete | 6.0 |
| Metal | 20.0 |

### 3.4 Criterion 配置

Benchmark 使用 5 个独立的 Criterion 组，每组有不同的配置：

```rust
// 检测类 benchmarks - 2秒测量时间
detection_benches: warm_up=500ms, measurement=2s
  - bench_breathing_detection
  - bench_heartbeat_detection  
  - bench_movement_classification

// 管道 benchmark - 3秒测量时间, 50样本
pipeline_benches: warm_up=500ms, measurement=3s, sample_size=50
  - bench_detection_pipeline

// 定位类 benchmarks - 2秒测量时间
localization_benches: warm_up=500ms, measurement=2s
  - bench_triangulation
  - bench_depth_estimation

// 警报 benchmark - 1秒测量时间
alerting_benches: warm_up=300ms, measurement=1s
  - bench_alert_generation

// 缓冲区 benchmark - 1秒测量时间
buffer_benches: warm_up=300ms, measurement=1s
  - bench_csi_buffer
```

---

## 4. 关键代码路径与文件引用

### 4.1 Benchmark 文件结构

```
benches/
└── detection_bench.rs (906 lines)
    ├── 测试数据生成器 (lines 46-242)
    ├── breathing_detection benchmarks (lines 247-315)
    ├── heartbeat_detection benchmarks (lines 321-392)
    ├── movement_classification benchmarks (lines 398-451)
    ├── detection_pipeline benchmarks (lines 457-528)
    ├── triangulation benchmarks (lines 534-614)
    ├── depth_estimation benchmarks (lines 620-723)
    ├── alert_generation benchmarks (lines 729-783)
    ├── csi_buffer benchmarks (lines 789-848)
    └── Criterion 组配置 (lines 854-906)
```

### 4.2 被测试组件的源码路径

| 组件 | 文件路径 | 关键结构体/函数 |
|------|---------|----------------|
| 呼吸检测 | `src/detection/breathing.rs` | `BreathingDetector::detect()` |
| 心跳检测 | `src/detection/heartbeat.rs` | `HeartbeatDetector::detect()` |
| 运动分类 | `src/detection/movement.rs` | `MovementClassifier::classify()` |
| 检测管道 | `src/detection/pipeline.rs` | `DetectionPipeline::detect()` |
| 三角测量 | `src/localization/triangulation.rs` | `Triangulator::estimate_position()` |
| 深度估计 | `src/localization/depth.rs` | `DepthEstimator::estimate_depth()` |
| 警报生成 | `src/alerting/generator.rs` | `AlertGenerator::generate()` |
| CSI 缓冲区 | `src/detection/pipeline.rs` | `CsiDataBuffer::add_samples()` |

### 4.3 领域模型定义

| 类型 | 文件路径 | 定义 |
|------|---------|------|
| `BreathingPattern` | `src/domain/vital_signs.rs:135-166` | 呼吸模式结构体 |
| `HeartbeatSignature` | `src/domain/vital_signs.rs:187-223` | 心跳特征结构体 |
| `MovementProfile` | `src/domain/vital_signs.rs:240-280` | 运动剖面结构体 |
| `Coordinates3D` | `src/domain/coordinates.rs:4-62` | 3D 坐标 |
| `DebrisProfile` | `src/domain/coordinates.rs:192-231` | 废墟剖面 |
| `Survivor` | `src/domain/survivor.rs:173-356` | 幸存者实体 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖

```toml
[dev-dependencies]
tokio-test = "0.4"
criterion = { version = "0.5", features = ["html_reports"] }
proptest = "1.4"
approx = "0.5"
```

### 5.2 运行时依赖

| Crate | 用途 | 在 Benchmark 中的使用 |
|-------|------|---------------------|
| `criterion` | 基准测试框架 | 核心 benchmark 基础设施 |
| `chrono` | 时间处理 | `Utc::now()` 用于测试数据 |
| `wifi-densepose-mat` | 被测 crate | 所有检测/定位/警报组件 |

### 5.3 被测 crate 的关键依赖

| Crate | 用途 |
|-------|------|
| `rustfft` | FFT 计算（呼吸/心跳频谱分析） |
| `ndarray` | 数值数组操作 |
| `num-complex` | 复数运算 |
| `parking_lot` | 读写锁 (`RwLock<CsiDataBuffer>`) |
| `tokio` | 异步运行时（管道处理） |
| `geo` | 地理计算 |

### 5.4 可选特性依赖

| Feature | 依赖 | 用途 |
|---------|------|------|
| `ruvector` | `ruvector-solver`, `ruvector-temporal-tensor` | TDoA 三角测量, 压缩缓冲区 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险与边界

#### 6.1.1 测试数据局限性

**风险**: Benchmark 使用合成正弦波信号，可能与真实 CSI 数据特征不符。

```rust
// 当前：理想正弦波
(0..num_samples).map(|i| {
    let t = i as f64 / sample_rate;
    (2.0 * PI * freq * t).sin()
})

// 真实 CSI 数据包含：
// - 多径效应
// - 载波频率偏移
// - 采样时钟偏移
// - 硬件噪声
// - 环境干扰
```

**建议**: 添加基于真实 CSI 数据集（如 ESP32/Intel 5300 采集数据）的 benchmark。

#### 6.1.2 FFT 性能瓶颈

**风险**: 呼吸和心跳检测都依赖 FFT，对于大窗口尺寸可能成为瓶颈。

```rust
// 当前实现使用 rustfft，每次检测都重新创建 FftPlanner
let mut planner = FftPlanner::new();
let fft = planner.plan_fft_forward(n);
```

**建议**: 
- 使用 FFT 计划缓存（`Arc<dyn Fft<f64>>`）
- 考虑使用 `realfft` crate 进行实数 FFT 优化
- 评估 `rustfft` vs `fftw` 性能差异

#### 6.1.3 内存分配模式

**风险**: Benchmark 中频繁分配临时 Vec。

```rust
// detection_bench.rs:195-196
let amplitudes: Vec<f64> = (0..sample_count).map(...).collect();
let phases: Vec<f64> = (0..sample_count).map(...).collect();
```

**建议**: 
- 使用 `criterion::BatchSize` 控制批量处理
- 考虑使用对象池重用缓冲区

#### 6.1.4 多线程安全性未测试

**风险**: `DetectionPipeline` 使用 `parking_lot::RwLock`，但 benchmark 未测试并发场景。

**建议**: 添加并发 benchmark 测试多线程数据推送和检测的竞争条件。

### 6.2 改进建议

#### 6.2.1 扩展 Benchmark 覆盖

| 新增 Benchmark | 目的 |
|---------------|------|
| `concurrent_detection` | 测试多线程数据推送性能 |
| `memory_usage` | 测量长时间运行的内存占用 |
| `ml_enhanced_pipeline` | 测试 ML 增强管道的性能开销 |
| `real_csi_dataset` | 使用真实 CSI 数据验证性能 |
| `debris_penetration` | 测试不同废墟深度/材料的检测极限 |

#### 6.2.2 性能优化机会

1. **SIMD 优化**: 信号处理循环可使用 `packed_simd` 或 `std::simd` 加速
2. **GPU 加速**: 大批量 FFT 可考虑 `cufft` 或 `vkfft`
3. **编译时配置**: 使用 `const generics` 将窗口大小参数化，允许编译时优化

#### 6.2.3 监控与可观测性

建议添加以下性能监控点：

```rust
// 在 DetectionPipeline 中添加
pub struct PipelineMetrics {
    pub detection_latency_ms: Histogram,
    pub buffer_utilization: Gauge,
    pub detection_rate: Counter,
    pub false_positive_rate: Gauge,
}
```

### 6.3 关键阈值与约束

| 参数 | 当前值 | 约束说明 |
|------|--------|---------|
| 最小检测数据时长 | 5.0s | `pipeline.rs:201` - 影响实时性 |
| 最大缓冲区时长 | 30.0s | `pipeline.rs:274` - 影响内存使用 |
| 呼吸检测窗口 | 512 样本 | 影响频率分辨率 |
| 心跳检测窗口 | 1024 样本 | 影响微多普勒分辨率 |
| 最小置信度阈值 | 0.3 | 影响检测灵敏度 vs 误报率 |

---

## 7. 总结

`detection_bench.rs` 是一个全面的性能基准测试套件，覆盖了 wifi-densepose-mat crate 的核心功能：

1. **生命体征检测**: 呼吸、心跳、运动分类的独立性能测试
2. **完整管道**: 端到端检测流程的吞吐量评估
3. **定位算法**: RSSI/ToA 三角测量和深度估计的计算效率
4. **系统组件**: 警报生成和 CSI 缓冲区操作的性能特征

该 benchmark 使用确定性合成数据，确保了测试结果的可重复性，但可能无法完全反映真实 CSI 数据的复杂性。建议未来扩展真实数据集测试和并发场景测试。

---

**文档版本**: 1.0  
**最后更新**: 2026-04-05
