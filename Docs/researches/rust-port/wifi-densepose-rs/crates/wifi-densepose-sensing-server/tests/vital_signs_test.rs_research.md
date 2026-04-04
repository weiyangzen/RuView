# vital_signs_test.rs 深入研究

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/tests/vital_signs_test.rs`
- **大小**: 21,916 bytes
- **类型**: Rust 集成测试文件
- **关联模块**: `vital_signs` (生命体征检测)
- **关联 ADR**: ADR-021 (rvdna 生命体征管道)

---

## 场景与职责

### 测试目标
本测试文件对 **VitalSignDetector** 模块进行全面的集成测试，通过合成 CSI（Channel State Information）数据验证呼吸率和心率的检测准确性。

### 核心场景
1. **呼吸检测**: 从 CSI 幅度数据中提取呼吸频率 (0.1-0.5 Hz = 6-30 BPM)
2. **心跳检测**: 从 CSI 相位方差中提取心率 (0.8-2.0 Hz = 48-120 BPM)
3. **信号质量评估**: 根据幅度变异系数评估信号可靠性
4. **实时处理**: 模拟 20-100 Hz 的 CSI 帧流处理

### 测试特点
- **纯软件测试**: 使用合成正弦信号，无需真实 WiFi 硬件
- **生理约束验证**: 检测结果必须在合理生理范围内
- **置信度评估**: 验证信号质量与检测置信度的相关性

---

## 功能点目的

### 测试矩阵概览

| 测试函数 | 目的 | 关键验证点 |
|---------|------|-----------|
| `test_vital_detector_creation` | 检测器初始化 | 缓冲区容量计算正确 |
| `test_breathing_detection_synthetic` | 呼吸检测 | 0.25 Hz (15 BPM) 正弦波检测 |
| `test_heartbeat_detection_synthetic` | 心跳检测 | 1.2 Hz (72 BPM) 相位方差检测 |
| `test_combined_vital_signs` | 联合检测 | 同时存在呼吸和心跳信号 |
| `test_no_signal_lower_confidence_than_true_signal` | 信号 vs 无信号 | 真实信号置信度更高 |
| `test_out_of_range_lower_confidence_than_in_band` | 带内 vs 带外 | 生理频段内信号置信度更高 |
| `test_confidence_increases_with_snr` | 信噪比影响 | 高 SNR 信号置信度更高 |
| `test_reset_clears_buffers` | 重置功能 | 缓冲区清空，状态重置 |
| `test_minimum_samples_required` | 最小样本 | 少于 40 样本返回 None |
| `test_benchmark_throughput` | 性能基准 | 10000 帧处理吞吐量 |
| `test_vital_signs_default` | 默认值 | 结构体默认值正确 |
| `test_empty_amplitude_frame` | 空帧处理 | 空输入返回默认 VitalSigns |
| `test_single_subcarrier_no_panic` | 单载波鲁棒性 | 单载波不 panic |
| `test_signal_quality_varies_with_input` | 信号质量 | 变异信号质量更高 |
| `test_buffer_capacity_respected` | 缓冲区限制 | 容量上限不被突破 |
| `test_run_benchmark_function` | 基准函数 | 公共 API `run_benchmark` 可用 |
| `test_breathing_rate_in_physiological_range` | 生理范围 | 检测结果在 6-30 BPM |
| `test_multiple_detectors_independent` | 独立性 | 多检测器互不干扰 |

### 核心算法验证

#### 1. 呼吸检测算法
```rust
// 特征提取: 每帧幅度均值
let mean_amp: f64 = amplitude.iter().sum::<f64>() / n;

// 带通滤波: 0.1-0.5 Hz (FIR 窗化 sinc)
let filtered = bandpass_filter(&data, BREATHING_MIN_HZ, BREATHING_MAX_HZ, sample_rate);

// FFT 峰值检测 + 抛物线插值
let (peak_freq, confidence) = compute_fft_peak(&filtered, min_hz, max_hz);
let bpm = peak_freq * 60.0;
```

#### 2. 心跳检测算法
```rust
// 特征提取: 跨子载波相位方差
let phase_var = if phase.len() > 1 {
    let mean_phase = phase.iter().sum::<f64>() / phase.len() as f64;
    phase.iter().map(|p| (p - mean_phase).powi(2)).sum::<f64>() / phase.len() as f64
} else { /* 备用: 幅度高通残差 */ };

// 带通滤波: 0.667-2.0 Hz
let filtered = bandpass_filter(&data, HEARTBEAT_MIN_HZ, HEARTBEAT_MAX_HZ, sample_rate);
```

#### 3. 信号质量评估
```rust
// 变异系数 (CV) = std / mean
let cv = variance.sqrt() / mean;

// 质量映射:
// - CV < 0.01: 低质量 (静态信号)
// - 0.01 <= CV < 0.3: 高质量 (最佳 around 0.15)
// - CV >= 0.3: 中等质量 (噪声)
```

---

## 具体技术实现

### 关键流程

#### 1. 合成数据生成流程
```rust
// 呼吸帧生成 (幅度调制)
fn make_breathing_frame(freq_hz: f64, t: f64) -> Vec<f64> {
    (0..N_SUBCARRIERS)
        .map(|i| {
            let base = 15.0 + 5.0 * (i as f64 * 0.1).sin();  // 子载波基线
            let breathing = 2.0 * (2.0 * PI * freq_hz * t).sin();  // 呼吸调制
            base + breathing
        })
        .collect()
}

// 心跳相位方差生成
fn make_heartbeat_phase_variance(freq_hz: f64, t: f64) -> Vec<f64> {
    let modulation = 0.5 * (1.0 + (2.0 * PI * freq_hz * t).sin());
    (0..N_SUBCARRIERS)
        .map(|i| {
            let base = (i as f64 * 0.2).sin();
            base * modulation  // 方差随心跳频率变化
        })
        .collect()
}
```

#### 2. 检测器处理流程
```rust
pub fn process_frame(&mut self, amplitude: &[f64], phase: &[f64]) -> VitalSigns {
    // 1. 更新呼吸缓冲区 (幅度均值)
    let mean_amp = amplitude.iter().sum::<f64>() / amplitude.len() as f64;
    self.breathing_buffer.push_back(mean_amp);
    
    // 2. 更新心跳缓冲区 (相位方差)
    let phase_var = compute_phase_variance(phase);
    self.heartbeat_buffer.push_back(phase_var);
    
    // 3. 提取生命体征
    let (breathing_rate, breathing_confidence) = self.extract_breathing();
    let (heart_rate, heartbeat_confidence) = self.extract_heartbeat();
    
    // 4. 计算信号质量
    let signal_quality = self.compute_signal_quality(amplitude);
    
    VitalSigns { /* ... */ }
}
```

#### 3. FFT 峰值检测流程
```rust
fn compute_fft_peak(&self, buffer: &[f64], min_hz: f64, max_hz: f64) -> (Option<f64>, f64) {
    // 1. 零填充至 2 的幂
    let fft_len = buffer.len().next_power_of_two();
    let mut signal = vec![0.0; fft_len];
    signal[..buffer.len()].copy_from_slice(buffer);
    
    // 2. Hann 窗减少频谱泄漏
    for i in 0..buffer.len() {
        let w = 0.5 * (1.0 - (2.0 * PI * i as f64 / (buffer.len() as f64 - 1.0)).cos());
        signal[i] *= w;
    }
    
    // 3. 基 2 DIT FFT
    let spectrum = fft_magnitude(&signal);
    
    // 4. 在目标频段内找峰值
    let min_bin = (min_hz / freq_res).ceil() as usize;
    let max_bin = (max_hz / freq_res).floor() as usize;
    let (peak_bin, peak_mag) = find_peak_in_range(&spectrum, min_bin, max_bin);
    
    // 5. 抛物线插值提高精度
    let peak_freq = parabolic_interpolate(&spectrum, peak_bin) * freq_res;
    
    // 6. 置信度 = 峰值 / 频段均值
    let confidence = compute_confidence(peak_mag, band_mean);
    
    (Some(peak_freq * 60.0), confidence)
}
```

### 数据结构

#### VitalSigns (输出结构)
```rust
pub struct VitalSigns {
    pub breathing_rate_bpm: Option<f64>,   // 呼吸率 (BPM)
    pub heart_rate_bpm: Option<f64>,      // 心率 (BPM)
    pub breathing_confidence: f64,         // 0.0 - 1.0
    pub heartbeat_confidence: f64,         // 0.0 - 1.0
    pub signal_quality: f64,               // 0.0 - 1.0
}
```

#### VitalSignDetector (检测器状态)
```rust
pub struct VitalSignDetector {
    breathing_buffer: VecDeque<f64>,    // 呼吸信号历史
    heartbeat_buffer: VecDeque<f64>,    // 心跳信号历史
    sample_rate: f64,                    // CSI 采样率 (Hz)
    breathing_window_secs: f64,          // 30s
    heartbeat_window_secs: f64,          // 15s
    breathing_capacity: usize,           // sample_rate * 30
    heartbeat_capacity: usize,           // sample_rate * 15
    frame_count: u64,
}
```

### 核心算法参数

| 参数 | 值 | 说明 |
|------|-----|------|
| `BREATHING_MIN_HZ` | 0.1 | 6 BPM 下限 |
| `BREATHING_MAX_HZ` | 0.5 | 30 BPM 上限 |
| `HEARTBEAT_MIN_HZ` | 0.667 | 40 BPM 下限 |
| `HEARTBEAT_MAX_HZ` | 2.0 | 120 BPM 上限 |
| `MIN_BREATHING_SAMPLES` | 40 | ~2s @ 20Hz |
| `MIN_HEARTBEAT_SAMPLES` | 30 | ~1.5s @ 20Hz |
| `CONFIDENCE_THRESHOLD` | 2.0 | 峰值/均值比阈值 |
| `N_SUBCARRIERS` | 56 | 802.11n 子载波数 |

### 信号处理算法

#### 带通滤波器 (FIR 窗化 Sinc)
```rust
pub fn bandpass_filter(data: &[f64], low_hz: f64, high_hz: f64, sample_rate: f64) -> Vec<f64> {
    // 滤波器阶数: ~3 周期最低频率，限制在 [5, 127]
    let filter_order = ((3.0 / low_norm).ceil() as usize).clamp(5, 127);
    
    // BPF = LPF(high) - LPF(low)，加 Hamming 窗
    for i in 0..filter_order {
        let n = i as f64 - half as f64;
        let lp_high = sinc(2.0 * PI * high_norm * n);
        let lp_low = sinc(2.0 * PI * low_norm * n);
        let w = 0.54 - 0.46 * cos(2.0 * PI * i / (order - 1));  // Hamming
        coeffs[i] = (lp_high - lp_low) * w;
    }
    
    // 卷积应用滤波器
    convolution(data, &coeffs)
}
```

#### FFT 实现 (基 2 DIT Cooley-Tukey)
```rust
fn fft_magnitude(signal: &[f64]) -> Vec<f64> {
    let n = signal.len();
    let mut real = signal.to_vec();
    let mut imag = vec![0.0f64; n];
    
    // 1. 位反转置换
    bit_reverse_permute(&mut real, &mut imag);
    
    // 2. 蝶形运算
    let mut size = 2;
    while size <= n {
        let half = size / 2;
        let angle_step = -2.0 * PI / size as f64;
        for start in (0..n).step_by(size) {
            for k in 0..half {
                let angle = angle_step * k as f64;
                let (wr, wi) = (angle.cos(), angle.sin());
                // 蝶形: (a, b) -> (a + w*b, a - w*b)
                butterfly(&mut real, &mut imag, start + k, start + k + half, wr, wi);
            }
        }
        size *= 2;
    }
    
    // 3. 计算幅度谱 (仅正频率)
    (0..n/2+1).map(|i| sqrt(real[i]^2 + imag[i]^2)).collect()
}
```

---

## 关键代码路径与文件引用

### 测试文件结构
```
vital_signs_test.rs
├── 导入
│   ├── std::f64::consts::PI
│   └── wifi_densepose_sensing_server::vital_signs::{VitalSignDetector, VitalSigns}
├── 常量
│   └── N_SUBCARRIERS = 56
├── 辅助函数
│   ├── make_breathing_frame()              [行 33-41]
│   ├── make_heartbeat_phase_variance()     [行 49-59]
│   ├── make_static_phase()                 [行 62-66]
│   └── feed_breathing_signal()             [行 69-83]
└── 测试用例 (18 个)
    ├── 基础功能 (4 个)
    ├── 检测精度 (5 个)
    ├── 边界情况 (4 个)
    ├── 性能基准 (2 个)
    └── 鲁棒性 (3 个)
```

### 被测模块结构
```
src/vital_signs.rs
├── 常量定义
│   ├── BREATHING_MIN/MAX_HZ
│   ├── HEARTBEAT_MIN/MAX_HZ
│   └── MIN_SAMPLES, CONFIDENCE_THRESHOLD
├── VitalSigns (结构体)
├── VitalSignDetector (结构体)
│   ├── new(sample_rate) -> Self
│   ├── process_frame(&mut self, amp, phase) -> VitalSigns
│   ├── extract_breathing(&self) -> (Option<f64>, f64)
│   ├── extract_heartbeat(&self) -> (Option<f64>, f64)
│   ├── compute_fft_peak(&self, buffer, min_hz, max_hz) -> (Option<f64>, f64)
│   ├── compute_signal_quality(&self, amplitude) -> f64
│   ├── reset(&mut self)
│   └── buffer_status(&self) -> (usize, usize, usize, usize)
├── bandpass_filter() -> Vec<f64>
├── fft_magnitude() -> Vec<f64>
├── bit_reverse_permute()
├── reverse_bits() -> u32
└── run_benchmark() -> (Duration, Duration)
```

### 依赖关系
```
vital_signs_test.rs (集成测试)
├── 被测库: wifi_densepose_sensing_server::vital_signs
│   └── src/vital_signs.rs
├── 外部依赖: 无 (纯标准库测试)
└── 标准库: std::f64::consts::PI
```

---

## 依赖与外部交互

### 编译时依赖
| Crate | 用途 |
|-------|------|
| `serde` | `VitalSigns` 序列化 (derive) |

### 被测模块依赖
| 组件 | 用途 |
|------|------|
| `VecDeque<f64>` | 滚动缓冲区实现 |
| 纯 Rust FFT | 零外部依赖的信号处理 |

### 外部接口
| 接口 | 类型 | 说明 |
|------|------|------|
| `VitalSignDetector::new()` | 构造 | 创建检测器实例 |
| `process_frame()` | 处理 | 输入 CSI 帧，输出生命体征 |
| `run_benchmark()` | 基准 | 公共性能测试函数 |

---

## 风险、边界与改进建议

### 当前风险

1. **心跳检测精度较低**
   ```rust
   // 测试中仅验证心率在 40-120 BPM 范围内，无精确度要求
   if let Some(bpm) = vitals.heart_rate_bpm {
       assert!(bpm >= 40.0 && bpm <= 120.0);  // 范围过宽
   }
   ```
   - 原因：相位方差信号弱，FFT 分辨率有限
   - **建议**: 增加窗口长度或添加自适应滤波

2. **采样率硬编码假设**
   ```rust
   // 测试中固定 20 Hz
   let sample_rate = 20.0;
   ```
   - ESP32 CSI 可达 100+ Hz
   - **建议**: 参数化测试多种采样率

3. **单载波处理鲁棒性**
   ```rust
   // test_single_subcarrier_no_panic 仅验证不 panic
   // 但检测质量未验证
   ```

4. **性能基准阈值保守**
   ```rust
   assert!(fps > 100.0, "...");  // 100 fps 在现代 CPU 上过低
   ```
   - 实际应达到 1000+ fps
   - **建议**: 根据 CI 环境动态调整

### 边界情况分析

| 边界 | 当前覆盖 | 状态 |
|------|----------|------|
| 空幅度帧 | `test_empty_amplitude_frame` | ✅ 良好 |
| 单载波 | `test_single_subcarrier_no_panic` | ⚠️ 仅验证不 panic |
| 最小样本 | `test_minimum_samples_required` | ✅ 良好 |
| 缓冲区满 | `test_buffer_capacity_respected` | ✅ 良好 |
| 重置 | `test_reset_clears_buffers` | ✅ 良好 |
| 高 SNR | `test_confidence_increases_with_snr` | ✅ 良好 |
| 带外信号 | `test_out_of_range_lower_confidence_than_in_band` | ✅ 良好 |
| 多检测器 | `test_multiple_detectors_independent` | ✅ 良好 |

### 未覆盖边界

| 边界 | 风险 | 建议 |
|------|------|------|
| 极高采样率 (>100Hz) | 缓冲区过大 | 添加最大容量限制测试 |
| 极低采样率 (<5Hz) | 无法满足奈奎斯特 | 添加采样率验证 |
| 相位数据全零 | 心跳检测失效 | 添加退化情况测试 |
| 幅度饱和 | 信号质量计算异常 | 添加极限值测试 |
| 长时间运行 | 数值溢出 | 添加长时间稳定性测试 |

### 改进建议

1. **添加生理异常检测测试**
   ```rust
   #[test]
   fn test_arrhythmia_detection() {
       // 模拟心律不齐信号
       // 验证检测器报告低置信度或异常标记
   }
   ```

2. **添加多采样率测试矩阵**
   ```rust
   #[test_case(10.0)]
   #[test_case(20.0)]
   #[test_case(50.0)]
   #[test_case(100.0)]
   fn test_breathing_at_sample_rate(sr: f64) {
       // 验证不同采样率下的检测精度
   }
   ```

3. **添加真实数据验证**
   ```rust
   // 建议：使用录制的真实 CSI 数据
   #[test]
   #[ignore = "requires recorded data"]
   fn test_with_recorded_csi() {
       let recorded = include_bytes!("test_data/csi_recording.bin");
       // 验证与已知参考值的匹配
   }
   ```

4. **改进心跳检测精度**
   ```rust
   // 建议：添加自适应滤波或机器学习后处理
   pub fn extract_heartbeat_ml(&self) -> (Option<f64>, f64) {
       // 使用预训练模型提高精度
   }
   ```

5. **添加并发处理测试**
   ```rust
   #[test]
   fn test_concurrent_detectors() {
       use std::thread;
       let handles: Vec<_> = (0..4).map(|_| {
           thread::spawn(|| run_benchmark(1000))
       }).collect();
       // 验证并发安全
   }
   ```

6. **添加内存使用监控**
   ```rust
   #[test]
   fn test_memory_usage_bounded() {
       let detector = VitalSignDetector::new(100.0);  // 高采样率
       // 验证内存使用不随运行时间无限增长
   }
   ```

### 代码质量评分
- **覆盖率**: ★★★★★ (18 个测试覆盖主要场景)
- **算法验证**: ★★★★☆ (呼吸检测充分，心跳检测较弱)
- **边界测试**: ★★★★☆ (主要边界覆盖，缺少极端情况)
- **性能意识**: ★★★☆☆ (有基准但阈值保守)
- **文档**: ★★★★★ (详细注释和测试矩阵)

### 与实现模块的协作

| 组件 | 测试职责 | 实现职责 |
|------|----------|----------|
| `vital_signs_test.rs` | 验证公共 API 行为 | - |
| `rvf_container.rs` | - | 存储/加载检测器配置 |
| `rvf_pipeline.rs` | - | 集成到推理管道 |

测试文件与实现文件形成良好的分层：测试关注行为契约，实现关注算法优化。
