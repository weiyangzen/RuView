# vital_signs.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/vital_signs.rs`
- **大小**: 27,767 bytes (约 774 行)
- **所属 crate**: `wifi-densepose-sensing-server`
- **设计依据**: ADR-021 (rvdna vital sign pipeline)

---

## 1. 场景与职责

### 1.1 核心定位
`vital_signs.rs` 是 WiFi-DensePose 感知服务器的**生命体征检测模块**，实现基于 WiFi CSI (Channel State Information) 数据的：

1. **呼吸率检测** - 0.1-0.5 Hz (6-30 次/分钟)
2. **心率检测** - 0.667-2.0 Hz (40-120 次/分钟)
3. **信号质量评估** - 综合质量指标 0.0-1.0

### 1.2 业务场景

| 场景 | 说明 |
|------|------|
| 健康监测 | 非接触式呼吸/心率监测 |
| 睡眠监测 | 夜间持续生命体征追踪 |
| 跌倒检测 | 结合生命体征异常检测 |
| 存在感检测 | 通过呼吸信号确认人员存在 |

### 1.3 技术特点

- **纯 Rust 实现** - 零外部 FFT 依赖
- **radix-2 DIT FFT** - 零填充到 2 的幂次长度
- **FIR 带通滤波** - 汉明窗 sinc 设计
- **实时处理** - 支持 20-100 Hz CSI 采样率

### 1.4 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    Sensing Server (Axum)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  CSI Source  │  │  Feature     │  │  Vital Sign      │  │
│  │  (ESP32/     │  │  Extraction  │  │  Detection       │  │
│  │   WiFi/      │  │              │  │  (this file)     │  │
│  │   Simulate)  │  │              │  │                  │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│           │                │                   │            │
│           ▼                ▼                   ▼            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              VitalSignDetector                        │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌───────────────┐ │  │
│  │  │  Breathing  │  │  Heartbeat  │  │  Signal       │ │  │
│  │  │  Buffer     │  │  Buffer     │  │  Quality      │ │  │
│  │  │  (30s)      │  │  (15s)      │  │  Computation  │ │  │
│  │  └─────────────┘  └─────────────┘  └───────────────┘ │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 生理频段定义

```rust
// 呼吸率: 6-30 次/分钟
const BREATHING_MIN_HZ: f64 = 0.1;   // 6 BPM
const BREATHING_MAX_HZ: f64 = 0.5;   // 30 BPM

// 心率: 40-120 次/分钟
const HEARTBEAT_MIN_HZ: f64 = 0.667; // 40 BPM
const HEARTBEAT_MAX_HZ: f64 = 2.0;   // 120 BPM
```

### 2.2 输出数据结构

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct VitalSigns {
    pub breathing_rate_bpm: Option<f64>,   // 呼吸率 (次/分钟)
    pub heart_rate_bpm: Option<f64>,       // 心率 (次/分钟)
    pub breathing_confidence: f64,         // 呼吸检测置信度 0.0-1.0
    pub heartbeat_confidence: f64,         // 心率检测置信度 0.0-1.0
    pub signal_quality: f64,               // 综合信号质量 0.0-1.0
}
```

### 2.3 最小样本要求

```rust
const MIN_BREATHING_SAMPLES: usize = 40;  // ~2s at 20 Hz
const MIN_HEARTBEAT_SAMPLES: usize = 30;  // ~1.5s at 20 Hz
```

---

## 3. 具体技术实现

### 3.1 VitalSignDetector 结构

```rust
pub struct VitalSignDetector {
    breathing_buffer: VecDeque<f64>,     // 呼吸检测滚动缓冲区
    heartbeat_buffer: VecDeque<f64>,     // 心率检测滚动缓冲区
    sample_rate: f64,                     // CSI 采样率 (Hz)
    breathing_window_secs: f64,          // 呼吸窗口时长 (默认 30s)
    heartbeat_window_secs: f64,          // 心率窗口时长 (默认 15s)
    breathing_capacity: usize,           // 呼吸缓冲区容量
    heartbeat_capacity: usize,           // 心率缓冲区容量
    frame_count: u64,                    // 处理帧计数
}
```

### 3.2 特征提取

#### 呼吸信号特征 - 平均幅度
```rust
// 呼吸引起的胸部位移 (1-5mm) 调制所有子载波的幅度
// 平均幅度能有效捕获这一信号
let mean_amp: f64 = amplitude.iter().sum::<f64>() / n;
self.breathing_buffer.push_back(mean_amp);
```

#### 心率信号特征 - 相位方差
```rust
// 心脏引起的体表位移 (<0.5mm) 产生微小相位变化
// 跨子载波相位方差比幅度更敏感
let phase_var = if phase.len() > 1 {
    let mean_phase = phase.iter().sum::<f64>() / phase.len() as f64;
    phase.iter()
        .map(|p| (p - mean_phase).powi(2))
        .sum::<f64>() / phase.len() as f64
} else {
    // 回退: 使用幅度高通残差
    amplitude[half..].iter()
        .map(|a| (a - hi_mean).powi(2))
        .sum::<f64>() / (amplitude.len() - half) as f64
};
```

### 3.3 FFT 频谱分析

#### 零填充与汉宁窗
```rust
fn compute_fft_peak(&self, buffer: &[f64], min_hz: f64, max_hz: f64) -> (Option<f64>, f64) {
    // 零填充到下一个 2 的幂次
    let fft_len = buffer.len().next_power_of_two();
    let mut signal = vec![0.0; fft_len];
    signal[..buffer.len()].copy_from_slice(buffer);
    
    // 应用汉宁窗减少频谱泄漏
    for i in 0..buffer.len() {
        let w = 0.5 * (1.0 - (2.0 * PI * i as f64 / (buffer.len() as f64 - 1.0)).cos());
        signal[i] *= w;
    }
    
    // 计算 FFT 幅度谱
    let spectrum = fft_magnitude(&signal);
    // ...
}
```

#### Radix-2 DIT Cooley-Tukey FFT
```rust
fn fft_magnitude(signal: &[f64]) -> Vec<f64> {
    let n = signal.len();
    let mut real = signal.to_vec();
    let mut imag = vec![0.0f64; n];
    
    // 位反转置换
    bit_reverse_permute(&mut real, &mut imag);
    
    // 蝶形运算
    let mut size = 2;
    while size <= n {
        let half = size / 2;
        let angle_step = -2.0 * PI / size as f64;
        
        for start in (0..n).step_by(size) {
            for k in 0..half {
                let angle = angle_step * k as f64;
                let wr = angle.cos();
                let wi = angle.sin();
                
                let i = start + k;
                let j = start + k + half;
                
                let tr = wr * real[j] - wi * imag[j];
                let ti = wr * imag[j] + wi * real[j];
                
                real[j] = real[i] - tr;
                imag[j] = imag[i] - ti;
                real[i] += tr;
                imag[i] += ti;
            }
        }
        size *= 2;
    }
    
    // 计算正频率幅度 (0..N/2+1)
    (0..n/2+1).map(|i| (real[i]*real[i] + imag[i]*imag[i]).sqrt()).collect()
}
```

### 3.4 峰值检测与频率估计

#### 频带峰值搜索
```rust
let freq_res = self.sample_rate / fft_len as f64;
let min_bin = (min_hz / freq_res).ceil() as usize;
let max_bin = ((max_hz / freq_res).floor() as usize).min(spectrum.len().saturating_sub(1));

// 在频带内寻找峰值
let mut peak_mag = 0.0f64;
let mut peak_bin = min_bin;
let mut band_sum = 0.0f64;
let mut band_count = 0usize;

for bin in min_bin..=max_bin {
    let mag = spectrum[bin];
    band_sum += mag;
    band_count += 1;
    if mag > peak_mag {
        peak_mag = mag;
        peak_bin = bin;
    }
}
```

#### 抛物线插值 (子 bin 精度)
```rust
let peak_freq = if peak_bin > min_bin && peak_bin < max_bin {
    let alpha = spectrum[peak_bin - 1];
    let beta = spectrum[peak_bin];
    let gamma = spectrum[peak_bin + 1];
    let denom = alpha - 2.0 * beta + gamma;
    if denom.abs() > f64::EPSILON {
        let p = 0.5 * (alpha - gamma) / denom;
        (peak_bin as f64 + p) * freq_res  // 插值后的频率
    } else {
        peak_bin as f64 * freq_res
    }
} else {
    peak_bin as f64 * freq_res
};
```

### 3.5 置信度计算

```rust
let band_mean = band_sum / band_count as f64;
let peak_ratio = peak_mag / band_mean;  // 峰值与均值比

// 置信度映射
let confidence = if peak_ratio >= CONFIDENCE_THRESHOLD {  // 2.0
    ((peak_ratio - 1.0) / (CONFIDENCE_THRESHOLD * 2.0 - 1.0)).clamp(0.0, 1.0)
} else {
    ((peak_ratio - 1.0) / (CONFIDENCE_THRESHOLD - 1.0) * 0.5).clamp(0.0, 0.5)
};
```

### 3.6 FIR 带通滤波器

#### 窗函数法设计
```rust
pub fn bandpass_filter(data: &[f64], low_hz: f64, high_hz: f64, sample_rate: f64) -> Vec<f64> {
    // 归一化截止频率
    let low_norm = low_hz / sample_rate;
    let high_norm = high_hz / sample_rate;
    
    // FIR 阶数: ~3 个最低频率周期，限制在 [5, 127]
    let filter_order = ((3.0 / low_norm).ceil() as usize).clamp(5, 127);
    let filter_order = if filter_order % 2 == 0 { filter_order + 1 } else { filter_order };
    
    let half = filter_order / 2;
    let mut coeffs = vec![0.0f64; filter_order];
    
    // BPF = LPF(high) - LPF(low) + 汉明窗
    for i in 0..filter_order {
        let n = i as f64 - half as f64;
        let lp_high = if n.abs() < f64::EPSILON {
            2.0 * high_norm
        } else {
            (2.0 * PI * high_norm * n).sin() / (PI * n)
        };
        let lp_low = if n.abs() < f64::EPSILON {
            2.0 * low_norm
        } else {
            (2.0 * PI * low_norm * n).sin() / (PI * n)
        };
        
        // 汉明窗
        let w = 0.54 - 0.46 * (2.0 * PI * i as f64 / (filter_order as f64 - 1.0)).cos();
        coeffs[i] = (lp_high - lp_low) * w;
    }
    
    // 归一化到中心频率单位增益
    // ...
    
    // 卷积实现滤波
    // ...
}
```

### 3.7 信号质量评估

```rust
fn compute_signal_quality(&self, amplitude: &[f64]) -> f64 {
    let mean = amplitude.iter().sum::<f64>() / n;
    let variance = amplitude.iter().map(|a| (a - mean).powi(2)).sum::<f64>() / n;
    let cv = variance.sqrt() / mean;  // 变异系数
    
    // 质量映射
    // - CV ~0: 静态，无人存在 → 低质量
    // - CV 0.05-0.3: 理想范围 → 高质量
    // - CV >1: 噪声过大 → 低质量
    let quality = if cv < 0.01 {
        cv / 0.01 * 0.3
    } else if cv < 0.3 {
        0.3 + 0.7 * (1.0 - ((cv - 0.15) / 0.15).abs()).max(0.0)
    } else {
        (1.0 - (cv - 0.3) / 0.7).clamp(0.1, 0.5)
    };
    
    // 考虑缓冲区填充程度
    let fill = self.breathing_buffer.len() as f64 / self.breathing_capacity as f64;
    (quality * (0.3 + 0.7 * fill)).clamp(0.0, 1.0)
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用图

```
vital_signs.rs
├── VitalSignDetector::new(sample_rate)
│   └── 计算缓冲区容量
│
├── process_frame(amplitude, phase)
│   ├── 计算 mean_amp → breathing_buffer
│   ├── 计算 phase_var → heartbeat_buffer
│   ├── extract_breathing()
│   │   ├── bandpass_filter()  # FIR 滤波
│   │   └── compute_fft_peak() # FFT 峰值检测
│   └── extract_heartbeat()
│       ├── bandpass_filter()
│       └── compute_fft_peak()
│
├── compute_fft_peak(buffer, min_hz, max_hz)
│   ├── 零填充
│   ├── 汉宁窗
│   ├── fft_magnitude()
│   │   ├── bit_reverse_permute()
│   │   └── Cooley-Tukey 蝶形运算
│   ├── 频带峰值搜索
│   └── 抛物线插值
│
└── run_benchmark(n_frames)  # 性能测试
    └── 生成合成 CSI 数据
```

### 4.2 外部调用关系

```
main.rs
├── VitalSignDetector::new(10.0)  # 创建检测器
│
├── process_frame(&amplitudes, &phases)  # 每帧处理
│   └── 返回 VitalSigns
│
└── smooth_vitals()  # 平滑处理 (EMA + 中值滤波)
    └── 最终输出到 WebSocket
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `std::collections::VecDeque` | 滚动缓冲区实现 |
| `std::f64::consts::PI` | 数学常数 |
| `serde` | 序列化/反序列化 |

### 5.2 零外部依赖设计

模块设计目标：**不依赖外部 FFT 库**

```rust
// 不使用:
// - rustfft
// - realfft
// - ndarray + FFT

// 使用:
// - 纯 Rust 实现的 radix-2 DIT FFT
// - 编译期计算的位反转表
```

### 5.3 与 main.rs 的交互

```rust
// AppStateInner 中的生命体征字段
pub struct AppStateInner {
    vital_detector: VitalSignDetector,     // 检测器实例
    latest_vitals: VitalSigns,             // 最新读数
    // 平滑处理相关字段
    smoothed_hr: f64,
    smoothed_br: f64,
    hr_buffer: VecDeque<f64>,
    br_buffer: VecDeque<f64>,
}
```

### 5.4 数据流向

```
ESP32 CSI Frame
    │
    ▼
┌─────────────────┐
│  parse_esp32_frame  │
└─────────────────┘
    │
    ▼
┌─────────────────┐     ┌─────────────────┐
│  process_frame()      │────▶│  extract_features()   │ (main.rs)
│  (vital_signs.rs)     │     │  (运动检测等)         │
└─────────────────┘     └─────────────────┘
    │
    ▼
┌─────────────────┐
│  VitalSigns {   │
│    breathing_rate_bpm,
│    heart_rate_bpm,
│    breathing_confidence,
│    heartbeat_confidence,
│    signal_quality
│  }
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  smooth_vitals()    │ (EMA + 中值滤波)
│  (main.rs)          │
└─────────────────┘
    │
    ▼
WebSocket Broadcast
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 采样率不足 | 高 | Windows WiFi RSSI 仅 2Hz，无法检测心率 |
| 多径干扰 | 高 | 复杂环境导致信号失真 |
| 运动伪影 | 中 | 大幅度运动干扰生命体征检测 |
| FFT 精度 | 低 | 纯 Rust FFT 比优化库慢 2-5x |

### 6.2 边界条件

```rust
// 空输入处理
if amplitude.is_empty() {
    return VitalSigns::default();
}

// 最小样本检查
if self.breathing_buffer.len() < MIN_BREATHING_SAMPLES {
    return (None, 0.0);
}

// 缓冲区溢出保护
while self.breathing_buffer.len() > self.breathing_capacity {
    self.breathing_buffer.pop_front();
}

// 除零保护
if band_count == 0 || band_sum < f64::EPSILON {
    return (None, 0.0);
}
```

### 6.3 改进建议

#### 6.3.1 算法优化
```rust
// 当前: 固定窗口 FFT
// 建议: 实现 STFT (短时傅里叶变换) 进行时频分析
// 建议: 添加自适应滤波器跟踪频率变化
```

#### 6.3.2 多目标检测
```rust
// 当前: 假设单目标
// 建议: 使用波束成形或 ICA 分离多目标信号
```

#### 6.3.3 机器学习增强
```rust
// 当前: 基于规则的峰值检测
// 建议: 训练 CNN/LSTM 模型直接预测生命体征
```

#### 6.3.4 性能优化
```rust
// 当前: 每帧重新分配 FFT 缓冲区
// 建议: 使用对象池复用缓冲区
// 建议: 对固定长度 FFT 预计算旋转因子
```

### 6.4 测试覆盖

模块包含 12+ 单元测试，覆盖：

| 测试 | 说明 |
|------|------|
| `test_fft_magnitude_dc` | DC 分量检测 |
| `test_fft_magnitude_sine` | 正弦信号峰值位置 |
| `test_bit_reverse` | 位反转置换正确性 |
| `test_bandpass_filter_passthrough` | 带通滤波器通带特性 |
| `test_bandpass_filter_rejects_out_of_band` | 带通滤波器阻带衰减 |
| `test_vital_sign_detector_breathing` | 呼吸检测精度 (误差 <3 BPM) |
| `test_vital_sign_detector_reset` | 状态重置功能 |
| `test_vital_signs_default` | 默认值验证 |
| `test_empty_amplitude` | 空输入处理 |
| `test_single_subcarrier` | 单载波不崩溃 |
| `test_benchmark_runs` | 性能基准测试 |

---

## 7. 关键算法详解

### 7.1 位反转置换

```
输入索引:  0  1  2  3  4  5  6  7  (二进制: 000, 001, 010, 011, 100, 101, 110, 111)
位反转后:  0  4  2  6  1  5  3  7  (二进制: 000, 100, 010, 110, 001, 101, 011, 111)
```

```rust
fn reverse_bits(val: u32, bits: u32) -> u32 {
    let mut result = 0u32;
    let mut v = val;
    for _ in 0..bits {
        result = (result << 1) | (v & 1);
        v >>= 1;
    }
    result
}
```

### 7.2 Cooley-Tukey 蝶形运算

```
阶段 1 (size=2):  (0,1), (2,3), (4,5), (6,7)
阶段 2 (size=4):  (0,2), (1,3), (4,6), (5,7)
阶段 3 (size=8):  (0,4), (1,5), (2,6), (3,7)

蝶形运算:
    X[i] = X[i] + W * X[j]
    X[j] = X[i] - W * X[j]
其中 W = e^(-2πi * k / size) 是旋转因子
```

### 7.3 汉明窗函数

```
w[n] = 0.54 - 0.46 * cos(2πn / (N-1))

作用:
- 减少频谱泄漏
- 降低旁瓣电平
- 改善频率分辨率
```

### 7.4 抛物线插值原理

```
已知三个点: (α, y_{k-1}), (β, y_k), (γ, y_{k+1})
拟合抛物线 y = ax² + bx + c

峰值位置偏移:
p = 0.5 * (α - γ) / (α - 2β + γ)

插值后频率:
f_peak = (k + p) * Δf
```

---

## 8. 使用示例

### 8.1 基本使用

```rust
use wifi_densepose_sensing_server::vital_signs::VitalSignDetector;

// 创建检测器 (20 Hz 采样率)
let mut detector = VitalSignDetector::new(20.0);

// 处理 CSI 帧
for (amplitudes, phases) in csi_frames {
    let vitals = detector.process_frame(&amplitudes, &phases);
    
    if let Some(br) = vitals.breathing_rate_bpm {
        println!("呼吸率: {:.1} BPM (置信度: {:.2})", 
                 br, vitals.breathing_confidence);
    }
    
    if let Some(hr) = vitals.heart_rate_bpm {
        println!("心率: {:.1} BPM (置信度: {:.2})", 
                 hr, vitals.heartbeat_confidence);
    }
}
```

### 8.2 性能基准测试

```rust
use wifi_densepose_sensing_server::vital_signs::run_benchmark;

let (total, per_frame) = run_benchmark(1000);
println!("处理 1000 帧总时间: {:?}", total);
println!("每帧平均时间: {:?}", per_frame);
println!("吞吐量: {:.0} 帧/秒", 1000.0 / total.as_secs_f64());
```

### 8.3 不同采样率配置

| 采样率 | 呼吸窗口 | 心率窗口 | 适用场景 |
|--------|----------|----------|----------|
| 20 Hz | 600 样本 (30s) | 300 样本 (15s) | ESP32 CSI |
| 100 Hz | 3000 样本 | 1500 样本 | 高速采集 |
| 2 Hz | 60 样本 | 不支持 | Windows WiFi (仅呼吸) |

---

*文档生成时间: 2026-04-05*
*基于代码版本: wifi-densepose-rs 最新主干*
*设计依据: ADR-021 (rvdna vital sign pipeline)*
