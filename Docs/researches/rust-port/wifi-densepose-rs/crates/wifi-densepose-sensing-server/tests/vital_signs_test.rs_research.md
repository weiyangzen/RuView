# vital_signs_test.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/tests/vital_signs_test.rs`
- **类型**: 集成测试文件（Integration Test）
- **关联模块**: `vital_signs.rs` (生命体征检测实现)
- **关联 ADR**: ADR-021 (rvdna 生命体征管道)

### 1.2 核心职责
本测试文件全面验证 **WiFi CSI 信号到生命体征（呼吸率、心率）的提取算法**：

1. **呼吸率检测**: 从 0.1-0.5 Hz (6-30 BPM) 频带提取呼吸频率
2. **心率检测**: 从 0.67-2.0 Hz (40-120 BPM) 频带提取心率
3. **信号质量评估**: 基于幅度变异系数 (CV) 评估信号可信度
4. **置信度计算**: 基于 FFT 峰值与频带均值比率的置信度估计
5. **性能基准**: 验证处理吞吐量 (>100 fps)

### 1.3 技术特点
- **纯 Rust 实现**: 不依赖外部 FFT 库 (如 rustfft)
- **零外部依赖**: 自定义 radix-2 DIT FFT 实现
- **实时处理**: 设计目标 20-100 Hz CSI 采样率
- **生理约束**: 检测结果限制在生理合理范围内

---

## 2. 功能点目的

### 2.1 生命体征检测原理

#### 2.1.1 呼吸检测 (Breathing Detection)
- **信号源**: CSI 幅度均值的时间序列
- **物理原理**: 胸部呼吸运动 (1-5mm 位移) 调制 WiFi 信号路径损耗
- **频带**: 0.1-0.5 Hz (6-30 BPM，正常成人呼吸频率)
- **特征**: 幅度随呼吸周期性变化

#### 2.1.2 心率检测 (Heartbeat Detection)
- **信号源**: CSI 相位跨子载波方差的时间序列
- **物理原理**: 心脏搏动引起的体表微位移 (<0.5mm) 产生相位变化
- **频带**: 0.67-2.0 Hz (40-120 BPM，正常成人心率)
- **特征**: 相位方差对微小位移更敏感

### 2.2 算法流程

```
输入: CSI 帧 (amplitude[56], phase[56])
      ↓
特征提取:
  - mean_amplitude = mean(amplitude)  → 呼吸信号
  - phase_variance = var(phase)       → 心跳信号
      ↓
缓冲积累:
  - breathing_buffer: 30s 窗口 (600 samples @ 20Hz)
  - heartbeat_buffer: 15s 窗口 (300 samples @ 20Hz)
      ↓
带通滤波:
  - FIR 窗化 sinc 滤波器 (Hamming 窗)
  - 呼吸: 0.1-0.5 Hz
  - 心跳: 0.67-2.0 Hz
      ↓
FFT 频谱分析:
  - Radix-2 DIT Cooley-Tukey
  - Hann 窗减少频谱泄漏
  - 抛物线插值提高频率精度
      ↓
峰值检测与置信度:
  - 寻找频带内峰值
  - confidence = peak / band_mean
      ↓
输出: VitalSigns { breathing_rate_bpm, heart_rate_bpm, ... }
```

### 2.3 测试用例矩阵

| 测试函数 | 目的 | 关键验证点 |
|---------|------|-----------|
| `test_vital_detector_creation` | 初始化验证 | 缓冲区容量计算 (20Hz × 30s = 600) |
| `test_breathing_detection_synthetic` | 呼吸检测 | 0.25 Hz (15 BPM) 正弦信号 |
| `test_heartbeat_detection_synthetic` | 心率检测 | 1.2 Hz (72 BPM) 相位方差信号 |
| `test_combined_vital_signs` | 联合检测 | 呼吸+心跳同时存在 |
| `test_no_signal_lower_confidence_than_true_signal` | 无信号处理 | 恒定幅度 vs 真实信号置信度对比 |
| `test_out_of_range_lower_confidence_than_in_band` | 频带外抑制 | 5 Hz 信号不应被误判为呼吸 |
| `test_confidence_increases_with_snr` | 信噪比影响 | 高 SNR 信号置信度更高 |
| `test_reset_clears_buffers` | 状态重置 | reset() 清空所有缓冲区 |
| `test_minimum_samples_required` | 最小样本 | <40 样本不返回结果 |
| `test_benchmark_throughput` | 性能基准 | 10,000 帧处理速度 >100 fps |
| `test_vital_signs_default` | 默认值 | Option 字段为 None |
| `test_empty_amplitude_frame` | 空输入处理 | 不 panic，返回默认值 |
| `test_single_subcarrier_no_panic` | 边界输入 | 单个子载波不 panic |
| `test_signal_quality_varies_with_input` | 信号质量 | 变化信号质量 > 静态信号 |
| `test_buffer_capacity_respected` | 缓冲区管理 | 长度不超过容量 |
| `test_run_benchmark_function` | 公共 API | run_benchmark() 导出函数 |
| `test_breathing_rate_in_physiological_range` | 生理约束 | 结果在 6-30 BPM 范围内 |
| `test_multiple_detectors_independent` | 独立性 | 多个检测器实例互不干扰 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 VitalSigns (输出结构)
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct VitalSigns {
    pub breathing_rate_bpm: Option<f64>,  // 呼吸率 (6-30 BPM)
    pub heart_rate_bpm: Option<f64>,      // 心率 (40-120 BPM)
    pub breathing_confidence: f64,        // 呼吸置信度 [0, 1]
    pub heartbeat_confidence: f64,        // 心率置信度 [0, 1]
    pub signal_quality: f64,              // 整体信号质量 [0, 1]
}
```

#### 3.1.2 VitalSignDetector (检测器状态)
```rust
pub struct VitalSignDetector {
    breathing_buffer: VecDeque<f64>,      // 呼吸信号缓冲区
    heartbeat_buffer: VecDeque<f64>,      // 心跳信号缓冲区
    sample_rate: f64,                     // 采样率 (Hz)
    breathing_window_secs: f64,           // 呼吸窗口 (30s)
    heartbeat_window_secs: f64,           // 心跳窗口 (15s)
    breathing_capacity: usize,            // 呼吸缓冲容量
    heartbeat_capacity: usize,            // 心跳缓冲容量
    frame_count: u64,                     // 帧计数
}
```

#### 3.1.3 配置常量
```rust
const BREATHING_MIN_HZ: f64 = 0.1;   // 6 BPM
const BREATHING_MAX_HZ: f64 = 0.5;   // 30 BPM
const HEARTBEAT_MIN_HZ: f64 = 0.667; // 40 BPM
const HEARTBEAT_MAX_HZ: f64 = 2.0;   // 120 BPM
const MIN_BREATHING_SAMPLES: usize = 40;  // ~2s @ 20Hz
const MIN_HEARTBEAT_SAMPLES: usize = 30;  // ~1.5s @ 20Hz
const CONFIDENCE_THRESHOLD: f64 = 2.0;    // 峰值/均值比阈值
```

### 3.2 关键算法实现

#### 3.2.1 帧处理流程
```rust
pub fn process_frame(&mut self, amplitude: &[f64], phase: &[f64]) -> VitalSigns {
    1. 检查空输入，返回默认值
    2. 计算 mean_amplitude → breathing_buffer
    3. 计算 phase_variance → heartbeat_buffer
    4. 维护缓冲区大小 (pop_front 当超过 capacity)
    5. 调用 extract_breathing() → (rate, confidence)
    6. 调用 extract_heartbeat() → (rate, confidence)
    7. 计算 signal_quality
    8. 返回 VitalSigns
}
```

#### 3.2.2 带通滤波器 (FIR Windowed-Sinc)
```rust
pub fn bandpass_filter(data: &[f64], low_hz: f64, high_hz: f64, sample_rate: f64) -> Vec<f64> {
    1. 计算归一化截止频率: low_norm = low_hz / sample_rate
    2. 确定滤波器阶数: order = clamp(3/low_norm, 5, 127)，确保奇数
    3. 构造 BPF 系数: LPF(high) - LPF(low)，加 Hamming 窗
    4. 归一化增益到中心频率
    5. 卷积应用滤波器
}

// Hamming 窗: w(n) = 0.54 - 0.46 * cos(2πn/(N-1))
// Sinc 函数: sinc(x) = sin(πx)/(πx)
```

#### 3.2.3 FFT 实现 (Radix-2 DIT)
```rust
fn fft_magnitude(signal: &[f64]) -> Vec<f64> {
    1. 验证输入长度是 2 的幂
    2. 分离实部和虚部 (imag = 0)
    3. 位反转置换 (bit-reverse permutation)
    4. Cooley-Tukey 蝶形运算 (迭代，size = 2, 4, 8, ...)
    5. 计算正频率幅度 (0..N/2+1)
}

// 蝶形运算:
// for size in [2, 4, 8, ..., N]:
//     half = size / 2
//     for start in (0..N).step_by(size):
//         for k in 0..half:
//             angle = -2π * k / size
//             twiddle = cos(angle) + i*sin(angle)
//             butterfly(real[i], imag[i], real[j], imag[j], twiddle)
```

#### 3.2.4 置信度计算
```rust
fn compute_fft_peak(&self, buffer: &[f64], min_hz: f64, max_hz: f64) -> (Option<f64>, f64) {
    1. 零填充到下一个 2 的幂
    2. 加 Hann 窗: w(n) = 0.5 * (1 - cos(2πn/(N-1)))
    3. FFT 得到频谱
    4. 计算频带内 [min_hz, max_hz] 的峰值和均值
    5. 抛物线插值提高频率精度
    6. 计算置信度:
       - peak_ratio = peak / band_mean
       - if peak_ratio >= 2.0: high_confidence
       - else: low_confidence (线性映射到 [0, 0.5])
    7. 返回 (bpm, confidence)
}
```

#### 3.2.5 信号质量计算
```rust
fn compute_signal_quality(&self, amplitude: &[f64]) -> f64 {
    1. 计算幅度均值 (mean)
    2. 计算变异系数: CV = std_dev / mean
    3. 质量映射:
       - CV < 0.01: 低质量 (静态信号)
       - 0.01 <= CV < 0.3: 高质量 (适度变化)
       - CV >= 0.3: 中等质量 (过于嘈杂)
    4. 乘以缓冲区填充因子
}
```

### 3.3 测试辅助函数

#### 3.3.1 合成呼吸信号
```rust
fn make_breathing_frame(freq_hz: f64, t: f64) -> Vec<f64> {
    // 56 子载波，每个子载波有基线 + 呼吸调制
    (0..56).map(|i| {
        let base = 15.0 + 5.0 * (i as f64 * 0.1).sin();
        let breathing = 2.0 * (2π * freq_hz * t).sin();
        base + breathing
    }).collect()
}
```

#### 3.3.2 合成心跳相位方差
```rust
fn make_heartbeat_phase_variance(freq_hz: f64, t: f64) -> Vec<f64> {
    // 调制因子在 freq_hz 频率振荡
    let modulation = 0.5 * (1.0 + (2π * freq_hz * t).sin());
    (0..56).map(|i| {
        let base = (i as f64 * 0.2).sin();
        base * modulation  // 方差随 modulation 变化
    }).collect()
}
```

#### 3.3.3 信号注入
```rust
fn feed_breathing_signal(detector: &mut VitalSignDetector, 
                         freq_hz: f64, 
                         sample_rate: f64, 
                         n_frames: usize) -> VitalSigns {
    let phase = make_static_phase();
    let mut vitals = VitalSigns::default();
    for frame in 0..n_frames {
        let t = frame as f64 / sample_rate;
        let amp = make_breathing_frame(freq_hz, t);
        vitals = detector.process_frame(&amp, &phase);
    }
    vitals
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件调用图
```
vital_signs_test.rs
├── Helpers
│   ├── make_breathing_frame() ───────────► 合成呼吸信号
│   ├── make_heartbeat_phase_variance() ──► 合成心跳相位
│   ├── make_static_phase() ──────────────► 静态相位
│   └── feed_breathing_signal() ──────────► 批量注入信号
│
└── Tests
    ├── test_vital_detector_creation() ───► 容量计算验证
    ├── test_breathing_detection_synthetic() ──► 15 BPM 检测
    ├── test_heartbeat_detection_synthetic() ──► 72 BPM 检测
    ├── test_combined_vital_signs() ──────► 联合检测
    ├── test_no_signal_* ─────────────────► 无信号/频带外测试
    ├── test_confidence_increases_with_snr() ──► SNR 影响
    ├── test_reset_clears_buffers() ──────► 状态重置
    ├── test_minimum_samples_required() ──► 最小样本
    ├── test_benchmark_throughput() ──────► 性能测试
    └── ... (其他边界测试)
```

### 4.2 被测模块代码路径
```
src/vital_signs.rs
├── Constants @ line 17-32
│   ├── BREATHING_MIN/MAX_HZ: 0.1-0.5 Hz
│   ├── HEARTBEAT_MIN/MAX_HZ: 0.667-2.0 Hz
│   ├── MIN_BREATHING_SAMPLES: 40
│   └── CONFIDENCE_THRESHOLD: 2.0
│
├── VitalSigns @ line 37-61
│   └── Default: 全 None/0.0
│
├── VitalSignDetector @ line 65-361
│   ├── new(sample_rate) @ line 94-110
│   │   └── 计算 capacity = sample_rate * window_secs
│   ├── process_frame() @ line 120-184
│   │   ├── 提取 mean_amplitude
│   │   ├── 提取 phase_variance
│   │   ├── 维护 buffers
│   │   └── 调用 extract_* 和 compute_signal_quality
│   ├── extract_breathing() @ line 188-196
│   ├── extract_heartbeat() @ line 200-208
│   ├── compute_fft_peak() @ line 212-306
│   │   ├── 零填充 + Hann 窗
│   │   ├── fft_magnitude()
│   │   ├── 频带峰值检测
│   │   └── 抛物线插值
│   ├── compute_signal_quality() @ line 309-342
│   ├── reset() @ line 345-349
│   └── buffer_status() @ line 353-360
│
├── bandpass_filter() @ line 370-441
│   ├── 窗化 sinc 设计
│   ├── Hamming 窗
│   └── 卷积实现
│
├── FFT implementation @ line 443-525
│   ├── fft_magnitude() @ line 449-500
│   ├── bit_reverse_permute() @ line 503-514
│   └── reverse_bits() @ line 517-525
│
├── run_benchmark() @ line 535-600
│   └── 生成合成 CSI 数据并计时
│
└── Unit tests @ line 604-774
    └── (与被测函数对应的单元测试)
```

### 4.3 相关文件引用

| 文件 | 关联内容 |
|------|---------|
| `src/vital_signs.rs` | 完整检测算法实现 (774 行) |
| `src/main.rs` | VitalSignDetector 集成到服务器状态 |
| `src/lib.rs` | `pub mod vital_signs` 导出 |
| `src/rvf_container.rs` | VitalSignConfig 持久化 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 用途 |
|------|------|
| `wifi_densepose_sensing_server::vital_signs::*` | 被测公共 API |
| `std::f64::consts::PI` | 三角函数计算 |

### 5.2 被测模块依赖

| 依赖 | 用途 |
|------|------|
| `std::collections::VecDeque` | 循环缓冲区 |
| `std::f64::consts::PI` | FFT 和滤波器 |
| `serde::{Serialize, Deserialize}` | 结果序列化 |

### 5.3 零外部 FFT 库

与大多数信号处理库不同，本实现**不依赖** `rustfft`、`realfft` 等外部 crate：

| 组件 | 自实现 | 典型外部库 |
|------|--------|-----------|
| FFT | `fft_magnitude()` (radix-2 DIT) | `rustfft` |
| 滤波器 | `bandpass_filter()` (FIR windowed-sinc) | `butterworth` |
| 窗函数 | Hann, Hamming (内联) | `window` |

**优势**:
- 减少依赖树复杂度
- 编译时间更短
- 代码体积更小 (适合边缘设备)

**劣势**:
- 性能可能不如优化库 (如 Intel MKL)
- 功能有限 (仅 radix-2, 仅实数输入)

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 算法局限性
- **FFT 分辨率**: 30s 窗口 @ 20Hz = 600 样本 → FFT 长度 1024 → 分辨率 ~0.02 Hz (~1 BPM)
- **频谱泄漏**: Hann 窗减少但未消除，强信号可能泄漏到邻近频带
- **相位方差近似**: 心跳检测使用相位方差作为代理，非直接测量

#### 6.1.2 边界条件
- **低采样率**: <10 Hz 无法可靠检测心跳 (Nyquist 限制)
- **单个子载波**: 相位方差计算退化，回退到幅度方差
- **极短窗口**: <2s 数据无法通过最小样本检查

#### 6.1.3 测试盲区
- **真实 CSI 数据**: 测试使用合成正弦，未覆盖真实环境噪声
- **多径干扰**: 未测试多径环境下的频率混叠
- **运动伪影**: 未测试大运动对呼吸/心率检测的干扰

### 6.2 改进建议

#### 6.2.1 算法增强
```rust
// 建议: 自适应窗口长度
pub fn extract_breathing_adaptive(&self) -> (Option<f64>, f64) {
    // 根据信号稳定性动态调整窗口
    // 稳定信号: 缩短窗口提高响应速度
    // 不稳定信号: 延长窗口提高精度
}

// 建议: 多分辨率 FFT
pub fn extract_breathing_multires(&self) -> (Option<f64>, f64) {
    // 同时运行多个窗口长度
    // 短窗口: 快速响应
    // 长窗口: 高精度
    // 融合结果
}
```

#### 6.2.2 机器学习增强
```rust
// 建议: 神经网络后处理
pub fn extract_with_ml(&self, ml_model: &Model) -> VitalSigns {
    let fft_features = self.compute_fft_features();
    let traditional = self.extract_traditional();
    ml_model.fuse(fft_features, traditional)
}
```

#### 6.2.3 测试扩展
```rust
// 建议: 真实数据回归测试
#[test]
fn test_real_csi_dataset() {
    let dataset = load_mmfi_dataset("subject_01_sitting");
    let detector = VitalSignDetector::new(20.0);
    let results = process_dataset(&detector, &dataset);
    assert_mae(results.breathing, dataset.ground_truth.breathing, 2.0); // BPM
    assert_mae(results.heartbeat, dataset.ground_truth.heartbeat, 5.0); // BPM
}

// 建议: 压力测试
#[test]
fn test_continuous_operation_24h() {
    // 模拟 24 小时连续运行
    // 验证无内存泄漏
    // 验证长期精度稳定
}
```

#### 6.2.4 性能优化
```rust
// 建议: SIMD 加速 FFT
#[cfg(target_arch = "x86_64")]
use std::arch::x86_64::*;

fn fft_magnitude_simd(signal: &[f64]) -> Vec<f64> {
    // 使用 AVX2 加速蝶形运算
    // 预期 2-4x 加速
}

// 建议: 固定点运算 (边缘设备)
pub struct FixedPointDetector {
    // 使用 i16/i32 代替 f64
    // 适合无 FPU 的微控制器
}
```

### 6.3 校准与个性化

| 问题 | 解决方案 |
|------|---------|
| 个体差异 | 添加用户校准模式，学习个人基线 |
| 环境变化 | 自适应基线跟踪 (已实现，可调整 alpha) |
| 姿势影响 | 多姿势校准，姿势检测后选择对应模型 |

---

## 7. 性能基准分析

### 7.1 当前基准 (`test_benchmark_throughput`)

| 指标 | 数值 | 测试条件 |
|------|------|---------|
| 帧数 | 10,000 | |
| 子载波 | 56 | 典型 ESP32 CSI |
| 采样率 | 20 Hz | 模拟 |
| 断言阈值 | >100 fps | 单线程 |
| 典型结果 | 500-2000 fps | 现代 x86_64 |

### 7.2 性能分解

| 阶段 | 占比 | 优化方向 |
|------|------|---------|
| 特征提取 | ~10% | 已优化 |
| 带通滤波 | ~30% | SIMD 卷积 |
| FFT | ~50% | SIMD 蝶形运算 |
| 峰值检测 | ~10% | 已优化 |

---

## 8. 临床应用考虑

### 8.1 监管要求 (如 FDA)

| 要求 | 当前状态 | 差距 |
|------|---------|------|
| 精度验证 | 合成数据测试 | 需要临床试验 |
| 安全性 | 无伤害风险 | 符合 |
| 软件生命周期 | 未定义 | 需要 IEC 62304 |
| 风险管理 | 未系统分析 | 需要 ISO 14971 |

### 8.2 医疗级改进
```rust
// 建议: 不确定性量化
pub struct MedicalVitalSigns {
    pub breathing_rate_bpm: Option<f64>,
    pub breathing_ci_95: (f64, f64),  // 95% 置信区间
    pub signal_quality: SignalQuality, // 明确分级
    pub clinical_reliability: ReliabilityLevel, // 临床可用性评估
}
```

---

## 9. 总结

`vital_signs_test.rs` 是 WiFi-DensePose 生命体征检测模块的核心测试，验证：

1. **算法正确性**: 呼吸/心率提取在合成信号上工作
2. **生理合理性**: 结果限制在 6-30 BPM (呼吸) 和 40-120 BPM (心率)
3. **置信度校准**: 真实信号置信度 > 噪声/频带外信号
4. **性能达标**: >100 fps 处理能力满足实时需求
5. **鲁棒性**: 空输入、单载波、重置等边界条件处理

当前实现采用**纯 Rust、零外部依赖**策略，适合资源受限的边缘设备。未来可通过 SIMD 优化、机器学习增强和临床验证进一步提升实用价值。
