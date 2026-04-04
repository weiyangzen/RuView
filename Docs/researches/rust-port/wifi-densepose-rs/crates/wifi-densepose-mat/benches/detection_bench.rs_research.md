# detection_bench.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位

`detection_bench.rs` 是 `wifi-densepose-mat` crate 的基准测试文件，位于 `benches/` 目录下。该文件使用 Criterion.rs 框架对 Mass Casualty Assessment Tool (MAT) 的核心检测算法进行性能基准测试。

### 1.2 核心职责

该 benchmark 文件承担以下职责：

1. **性能基准测量**：测量关键检测算法的执行时间和吞吐量
2. **算法对比评估**：对比不同配置、不同输入条件下的算法性能
3. **回归检测**：为持续集成提供性能回归检测基准
4. **容量规划**：为生产环境部署提供性能数据支撑

### 1.3 测试覆盖范围

| 测试类别 | 描述 | 对应业务场景 |
|---------|------|-------------|
| 呼吸检测 | 不同信号长度、噪声水平、呼吸频率下的检测性能 | 灾难现场生命体征监测 |
| 心跳检测 | 微多普勒信号处理性能，不同心率范围 | 被困人员心跳识别 |
| 运动分类 | 不同类型运动信号的识别性能 | 幸存者活动状态评估 |
| 完整检测流水线 | 端到端检测流程性能 | 实时扫描作业 |
| 三角定位 | RSSI/ToA 定位算法性能 | 幸存者位置估算 |
| 深度估计 | 废墟穿透深度估算性能 | 救援深度评估 |
| 警报生成 | 警报创建与格式化性能 | 救援指挥通知 |
| CSI 缓冲区操作 | 数据缓冲与增量处理性能 | 实时数据流处理 |

---

## 2. 功能点目的

### 2.1 呼吸检测基准 (bench_breathing_detection)

**目的**：验证呼吸检测算法在各种现实场景下的性能表现。

**测试维度**：
- **信号长度**：5s, 10s, 30s, 60s - 模拟不同扫描持续时间
- **噪声水平**：0%, 10%, 30%, 50% - 模拟不同环境干扰
- **呼吸频率**：8, 16, 25, 35 BPM - 覆盖正常到异常呼吸
- **灵敏度配置**：高灵敏度配置 vs 默认配置

**业务价值**：确保在地震废墟等高噪声环境下仍能保持实时检测能力。

### 2.2 心跳检测基准 (bench_heartbeat_detection)

**目的**：评估微多普勒心跳检测算法的计算开销。

**测试维度**：
- **信号长度**：5s, 10s, 30s
- **先验知识**：已知呼吸频率 vs 未知（影响滤波性能）
- **心率范围**：50, 72, 100, 150 BPM
- **增强处理**：标准窗口 vs 大窗口(2048)增强处理

**技术特点**：心跳检测使用 1kHz 采样率（高于呼吸检测的 100Hz），计算密集度更高。

### 2.3 运动分类基准 (bench_movement_classification)

**目的**：测量运动类型识别算法的吞吐能力。

**测试维度**：
- **运动类型**：无运动、大幅度运动(gross)、震颤(tremor)、周期性运动
- **信号长度**：2s, 5s, 10s, 30s
- **灵敏度配置**：高灵敏度震颤检测

**业务价值**：区分幸存者自主活动与无意识震颤，指导救援优先级。

### 2.4 完整检测流水线基准 (bench_detection_pipeline)

**目的**：评估端到端检测流程的综合性能。

**测试维度**：
- **标准流水线**：呼吸 + 运动（100Hz采样）
- **完整流水线**：呼吸 + 心跳 + 运动（1kHz采样）
- **数据长度**：5s, 10s, 30s
- **多人场景**：1, 2, 3, 5人信号叠加

**关键指标**：确保在 500ms 扫描间隔内完成处理（`scan_interval_ms: 500`）。

### 2.5 三角定位基准 (bench_triangulation)

**目的**：验证位置估计算法的可扩展性。

**测试维度**：
- **传感器数量**：3, 4, 5, 8, 12个传感器
- **测量类型**：RSSI路径损耗模型 vs ToA时间到达
- **噪声影响**：0%, 5%, 10%, 20% RSSI噪声

**算法核心**：线性化最小二乘求解，使用 Cramer 法则解 2×2 系统。

### 2.6 深度估计基准 (bench_depth_estimation)

**目的**：评估废墟穿透深度估算性能。

**测试维度**：
- **信号衰减**：10, 20, 40, 60 dB
- **废墟类型**：雪、木材、轻质混凝土、重质混凝土、混合材料
- **多路径**：1, 2, 4, 8条反射路径
- **剖面估计**：基于信号特征估计废墟材质

**物理模型**：
```
depth = debris_attenuation / attenuation_per_meter
其中 debris_attenuation = total_attenuation - free_space_path_loss
```

### 2.7 警报生成基准 (bench_alert_generation)

**目的**：测量警报系统处理延迟。

**测试维度**：
- **基础警报**：标准幸存者检测警报
- **升级警报**：生命体征恶化升级
- **状态变更**：分诊状态变化通知
- **区域查找**：100个注册区域下的查找性能
- **批量生成**：10个警报并发生成

**业务价值**：确保关键警报在秒级内生成并分发。

### 2.8 CSI 缓冲区基准 (bench_csi_buffer)

**目的**：评估实时数据流缓冲性能。

**测试维度**：
- **批量写入**：1000, 5000, 10000, 30000样本
- **增量写入**：100个分块模拟实时流
- **数据检查**：足够数据判断、时长计算

**内存管理**：缓冲区自动维护 30 秒滑动窗口（`max_samples = 30.0 * sample_rate`）。

---

## 3. 具体技术实现

### 3.1 测试数据生成器

#### 3.1.1 呼吸信号生成
```rust
fn generate_breathing_signal(rate_bpm: f64, sample_rate: f64, duration_secs: f64) -> Vec<f64>
```
- **原理**：纯音正弦波模拟 `(2π * freq * t).sin()`
- **频率转换**：`freq = rate_bpm / 60.0`
- **典型参数**：16 BPM = 0.267 Hz

#### 3.1.2 带噪声呼吸信号
```rust
fn generate_noisy_breathing_signal(
    rate_bpm: f64, sample_rate: f64, duration_secs: f64, noise_level: f64
) -> Vec<f64>
```
- **噪声模型**：确定性伪随机 `(i * 12345.6789).sin() * 2 - 1`
- **信噪比控制**：噪声幅度相对于信号幅度

#### 3.1.3 心跳信号生成
```rust
fn generate_heartbeat_signal(rate_bpm: f64, sample_rate: f64, duration_secs: f64) -> Vec<f64>
```
- **谐波成分**：基波 + 2次谐波 + 3次谐波
- **系数配比**：`0.3 * sin(phase) + 0.1 * sin(2*phase) + 0.05 * sin(3*phase)`
- **物理意义**：模拟心跳的脉冲特性（非纯正弦）

#### 3.1.4 多人信号叠加
```rust
fn generate_multi_person_signal(person_count: usize, sample_rate: f64, duration_secs: f64) -> Vec<f64>
```
- **频率分布**：12, 15.5, 19, 22.5... BPM（每人+3.5 BPM）
- **幅度衰减**：`1.0 / (idx + 1)` 模拟距离衰减
- **相位偏移**：`idx * π / 4` 模拟不同起始相位

#### 3.1.5 运动信号生成
```rust
fn generate_movement_signal(movement_type: &str, sample_rate: f64, duration_secs: f64) -> Vec<f64>
```

| 运动类型 | 信号特征 | 模拟场景 |
|---------|---------|---------|
| gross | 矩形脉冲，幅度±2.0 | 肢体大幅度活动 |
| tremor | 10Hz 正弦，幅度0.3 | 病理性震颤 |
| periodic | 0.25Hz 低频正弦 | 呼吸相关运动 |
| none | 全零信号 | 静止状态 |

### 3.2 Criterion 配置策略

```rust
criterion_group!(
    name = detection_benches;
    config = Criterion::default()
        .warm_up_time(std::time::Duration::from_millis(500))
        .measurement_time(std::time::Duration::from_secs(2));
    targets = bench_breathing_detection, bench_heartbeat_detection, bench_movement_classification
);
```

| 测试组 | 预热时间 | 测量时间 | 样本数 | 原因 |
|-------|---------|---------|-------|------|
| detection_benches | 500ms | 2s | 默认 | 单次检测耗时短 |
| pipeline_benches | 500ms | 3s | 50 | 流水线较慢，减少样本 |
| localization_benches | 500ms | 2s | 默认 | 矩阵运算中等耗时 |
| alerting_benches | 300ms | 1s | 默认 | 警报生成快速 |
| buffer_benches | 300ms | 1s | 默认 | 内存操作快速 |

### 3.3 Throughput 测量

```rust
group.throughput(Throughput::Elements(num_samples as u64));
```

吞吐量以**元素数/秒**计量，用于对比不同数据规模下的处理效率。

### 3.4 black_box 使用

```rust
b.iter(|| detector.detect(black_box(signal), black_box(sample_rate)))
```

使用 `black_box` 防止编译器优化消除被测代码，确保测量结果反映真实执行时间。

---

## 4. 关键代码路径与文件引用

### 4.1 被测代码文件树

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/
├── lib.rs                          # 库入口，DisasterResponse 协调器
├── detection/
│   ├── mod.rs                      # 检测模块导出
│   ├── breathing.rs                # BreathingDetector - FFT频谱分析
│   ├── heartbeat.rs                # HeartbeatDetector - 微多普勒分析
│   ├── movement.rs                 # MovementClassifier - 方差/自相关
│   └── pipeline.rs                 # DetectionPipeline - 流水线编排
├── localization/
│   ├── mod.rs                      # 定位模块导出
│   ├── triangulation.rs            # Triangulator - 最小二乘三角定位
│   └── depth.rs                    # DepthEstimator - 衰减深度模型
├── alerting/
│   ├── mod.rs                      # 警报模块导出
│   └── generator.rs                # AlertGenerator - 警报格式化
└── domain/
    ├── mod.rs                      # 领域类型导出
    ├── vital_signs.rs              # VitalSignsReading, BreathingPattern
    ├── survivor.rs                 # Survivor 实体
    └── scan_zone.rs                # ScanZone 扫描区域
```

### 4.2 关键调用链

#### 4.2.1 呼吸检测调用链
```
detection_bench.rs:263
  └── BreathingDetector::detect()
      └── breathing.rs:138
          ├── compute_spectrum()      # FFT频谱计算 (rustfft)
          ├── find_dominant_frequency()  # 峰值检测
          ├── calculate_regularity()     # 周期性评估
          └── classify_pattern()         # 呼吸类型分类
```

#### 4.2.2 心跳检测调用链
```
detection_bench.rs:337
  └── HeartbeatDetector::detect()
      └── heartbeat.rs:140
          ├── remove_breathing_component()  # 陷波滤波器
          ├── compute_micro_doppler_spectrum()  # Blackman窗FFT
          ├── find_heartbeat_frequency()    # 峰值检测
          └── estimate_hrv()                # 心率变异性
```

#### 4.2.3 三角定位调用链
```
detection_bench.rs:557
  └── Triangulator::estimate_position()
      └── triangulation.rs:63
          ├── rssi_to_distance()      # 路径损耗模型
          └── trilaterate()           # 最小二乘求解
              └── solve_least_squares()   # Cramer法则 2×2
```

### 4.3 核心数据结构

#### 4.3.1 BreathingPattern (domain/vital_signs.rs:135)
```rust
pub struct BreathingPattern {
    pub rate_bpm: f32,          // 呼吸频率 (6-40 BPM)
    pub amplitude: f32,         // 信号幅度
    pub regularity: f32,        // 规律性 (0-1)
    pub pattern_type: BreathingType,  // Normal/Shallow/Labored/Irregular/Agonal
}
```

#### 4.3.2 CsiDataBuffer (detection/pipeline.rs:89)
```rust
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,   # CSI幅度样本
    pub phases: Vec<f64>,       # CSI相位样本（解卷绕）
    pub timestamps: Vec<f64>,   # 时间戳
    pub sample_rate: f64,       # 采样率 (Hz)
}
```

#### 4.3.3 DetectionConfig (detection/pipeline.rs:16)
```rust
pub struct DetectionConfig {
    pub breathing: BreathingDetectorConfig,
    pub heartbeat: HeartbeatDetectorConfig,
    pub movement: MovementClassifierConfig,
    pub sample_rate: f64,
    pub enable_heartbeat: bool,     # 默认false（性能考虑）
    pub min_confidence: f64,
    pub enable_ml: bool,            # ML增强开关
    pub ml_config: Option<MlDetectionConfig>,
}
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| criterion | 基准测试框架 | 0.5 |
| chrono | 时间戳处理 | 0.4 |
| rustfft | FFT频谱分析 | 6.1 |
| ndarray | 数值数组 | 0.15 |
| num-complex | 复数运算 | 0.4 |
| parking_lot | 读写锁 (CsiDataBuffer) | 0.12 |
| tokio | 异步运行时 | 1.35 |

### 5.2 Workspace 依赖

```toml
[dependencies]
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }
```

### 5.3 可选特性依赖

```toml
ruvector = ["dep:ruvector-solver", "dep:ruvector-temporal-tensor"]
```

启用 `ruvector` 特性时：
- `CompressedBreathingBuffer`：分层时序压缩（50-75%内存节省）
- `CompressedHeartbeatSpectrogram`：频谱图压缩
- `solve_tdoa_triangulation()`：NeumannSolver TDoA定位

### 5.4 信号处理算法细节

#### 5.4.1 FFT 配置 (breathing.rs:187)
```rust
let n = signal.len().next_power_of_two();  # 零填充到2的幂
let fft = planner.plan_fft_forward(n);
# Hanning窗: 0.5 * (1 - cos(2πi/N))
```

#### 5.4.2 陷波滤波器 (heartbeat.rs:218)
```rust
# 二阶IIR陷波器，去除呼吸基频及谐波
# 传递函数: H(z) = (1 - 2cos(ω₀)z⁻¹ + z⁻²) / (1 - 2r*cos(ω₀)z⁻¹ + r²z⁻²)
# 其中 r = 1 - bandwidth/2
```

#### 5.4.3 路径损耗模型 (triangulation.rs:118)
```rust
# Log-distance path loss model:
# RSSI = RSSI₀ - 10*n*log₁₀(d/d₀)
# 解得: d = d₀ * 10^((RSSI₀ - RSSI) / (10*n))
# 默认 n=3.0 (室内多障碍环境)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试数据局限性
| 风险 | 描述 | 影响 |
|-----|------|------|
| 合成数据偏差 | 使用正弦波模拟生理信号，与真实CSI差异大 | 性能数据可能不反映真实场景 |
| 噪声模型简单 | 确定性伪随机噪声，非真实环境噪声 | 抗干扰能力评估不准确 |
| 缺乏多径仿真 | 未模拟废墟多径反射效应 | 定位算法性能评估不完整 |

#### 6.1.2 测试覆盖盲区
- **并发测试缺失**：未测试多线程/多区域并发扫描
- **内存压力测试**：未测试长时间运行内存增长
- **ML流水线**：`enable_ml=true` 路径未在基准中测试
- **错误处理**：未测试异常输入下的性能

#### 6.1.3 性能边界
```rust
# 当前配置限制
const MAX_DEPTH: f64 = 10.0;           # 深度估计上限
const MAX_SAMPLES: usize = 30s * fs;   # 缓冲区滑动窗口
const MIN_SENSORS: usize = 3;          # 三角定位最小传感器数
```

### 6.2 边界条件

#### 6.2.1 呼吸检测边界
- **最小窗口**：512样本（`window_size`），低于此返回 None
- **频率范围**：4-40 BPM（`min_rate_bpm` - `max_rate_bpm`）
- **置信度阈值**：默认 0.3，低于此视为无效检测

#### 6.2.2 心跳检测边界
- **采样率要求**：1kHz（micro-Doppler需要）
- **滤波依赖**：已知呼吸频率可提升检测率（陷波滤波）
- **信号强度**：默认阈值 0.05，废墟环境可能需要降低

#### 6.2.3 三角定位边界
- **GDOP限制**：传感器几何分布影响精度
- **不确定性上限**：默认 5m，超出视为无效定位
- **最少传感器**：3个（2D定位），4个（3D定位）

### 6.3 改进建议

#### 6.3.1 测试数据增强
```rust
// 建议：添加真实CSI数据回放支持
fn load_real_csi_trace(path: &str) -> (Vec<f64>, Vec<f64>) {
    // 从文件加载预先录制的CSI数据
}

// 建议：添加多径信道模拟
fn apply_multipath_channel(signal: &[f64], taps: &[f64]) -> Vec<f64> {
    // 卷积模拟多径效应
}
```

#### 6.3.2 并发性能测试
```rust
// 建议：添加并发扫描测试
fn bench_concurrent_detection(c: &mut Criterion) {
    let mut group = c.benchmark_group("concurrent");
    for zone_count in [1, 5, 10, 20] {
        group.bench_with_input(
            BenchmarkId::new("parallel_zones", zone_count),
            &zone_count,
            |b, &n| b.iter(|| process_zones_parallel(n)),
        );
    }
}
```

#### 6.3.3 内存 profiling
```rust
// 建议：添加内存使用基准
fn bench_memory_usage(c: &mut Criterion) {
    let mut group = c.benchmark_group("memory");
    group.sample_size(10);
    // 使用 dhat 或类似工具测量峰值内存
}
```

#### 6.3.4 配置参数矩阵测试
```rust
// 建议：系统化参数扫描
fn bench_parameter_sweep(c: &mut Criterion) {
    for window_size in [256, 512, 1024, 2048] {
        for overlap in [0.25, 0.5, 0.75] {
            // 测试配置组合
        }
    }
}
```

#### 6.3.5 端到端延迟测试
```rust
// 建议：添加系统级延迟测试
fn bench_end_to_end_latency(c: &mut Criterion) {
    // 模拟完整流程: CSI接收 -> 检测 -> 定位 -> 警报
    // 目标: p99 < 500ms (满足 scan_interval_ms 要求)
}
```

### 6.4 性能优化机会

| 组件 | 当前实现 | 优化方向 | 预期收益 |
|-----|---------|---------|---------|
| FFT计算 | rustfft单线程 | 复用FFT planner，批处理 | 10-20% |
| 缓冲区 | Vec动态扩展 | 预分配环形缓冲区 | 减少分配开销 |
| 三角定位 | 纯Rust实现 | SIMD加速矩阵运算 | 2-5x |
| 频谱分析 | 全量FFT | STFT滑动窗口复用 | 50%+ |

### 6.5 监控建议

生产环境应监控以下指标（基于benchmark定义）：

```rust
// 建议指标
mat_detection_duration_seconds{algorithm="breathing"}
mat_detection_duration_seconds{algorithm="heartbeat"}
mat_pipeline_duration_seconds{type="standard|full"}
mat_triangulation_duration_seconds{sensors="3|4|5|8|12"}
mat_buffer_size_bytes
mat_alerts_generated_total
```

---

## 7. 附录：关键配置默认值

### 7.1 BreathingDetectorConfig
```rust
min_rate_bpm: 4.0,           # 极慢呼吸（濒死状态）
max_rate_bpm: 40.0,          # 极快呼吸（严重应激）
min_amplitude: 0.1,
window_size: 512,            # 约5秒@100Hz
window_overlap: 0.5,         # 50%重叠
confidence_threshold: 0.3,
```

### 7.2 HeartbeatDetectorConfig
```rust
min_rate_bpm: 30.0,          # 严重心动过缓
max_rate_bpm: 200.0,         # 严重心动过速
min_signal_strength: 0.05,
window_size: 1024,           # 约1秒@1kHz
enhanced_processing: true,
confidence_threshold: 0.4,
```

### 7.3 TriangulationConfig
```rust
min_sensors: 3,
max_uncertainty: 5.0,        # 米
path_loss_exponent: 3.0,     # 室内多障碍
reference_distance: 1.0,     # 米
reference_rssi: -30.0,       # dBm
weighted: true,
```

### 7.4 DepthEstimatorConfig
```rust
max_depth: 10.0,             # 米
min_attenuation: 3.0,        # dB
frequency_ghz: 5.8,          # 5.8 GHz WiFi
free_space_loss_1m: 47.0,    # dB
```

---

## 8. 运行指南

### 8.1 执行基准测试
```bash
# 运行所有基准
cargo bench --package wifi-densepose-mat

# 运行特定测试组
cargo bench --package wifi-densepose-mat detection_benches
cargo bench --package wifi-densepose-mat pipeline_benches

# 生成HTML报告
cargo bench --package wifi-densepose-mat -- --output-format html
```

### 8.2 启用可选特性测试
```bash
# 测试 ruvector 压缩功能
cargo bench --package wifi-densepose-mat --features ruvector
```

---

*文档生成时间：2026-04-05*  
*研究范围：代码实现、算法逻辑、性能特征*  
*排除范围：README、用户文档、API文档*
