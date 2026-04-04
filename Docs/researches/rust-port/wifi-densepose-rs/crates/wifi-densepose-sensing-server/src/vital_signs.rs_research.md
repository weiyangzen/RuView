# vital_signs.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/vital_signs.rs`
- **大小**: 27,767 bytes (约 774 行)
- **所属模块**: `wifi-densepose-sensing-server`

---

## 一、场景与职责

### 1.1 核心定位
`vital_signs.rs` 是 WiFi-DensePose 感知服务器的**生命体征检测模块**，实现了基于 WiFi CSI (Channel State Information) 数据的**呼吸率**和**心率**估计。该模块遵循 ADR-021 (rvdna vital sign pipeline) 设计，完全使用纯 Rust 实现，不依赖外部 FFT 库。

### 1.2 主要应用场景
1. **实时健康监测**: 从 WiFi 信号中提取用户的呼吸和心跳信息
2. **存在检测**: 通过信号质量评估判断环境中是否有人
3. **睡眠质量分析**: 长时间监测呼吸和心率变化
4. **异常检测**: 检测呼吸暂停、心律不齐等异常情况

### 1.3 技术原理
WiFi CSI 信号对人体微小位移（呼吸时胸部 1-5mm 位移，心跳时 <0.5mm 表面位移）敏感：
- **呼吸检测**: 使用 CSI 幅度均值（mean amplitude）捕捉胸部运动
- **心跳检测**: 使用子载波间相位方差（phase variance）捕捉微小相位变化

### 1.4 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    Sensing Server (Axum)                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────────┐      ┌──────────────────────────────┐    │
│   │  CSI Source  │─────►│      vital_signs.rs          │    │
│   │  (UDP/ESP32) │      │  ┌────────────────────────┐  │    │
│   └──────────────┘      │  │ VitalSignDetector      │  │    │
│                         │  │ ├─ breathing_buffer    │  │    │
│   ┌──────────────┐      │  │ ├─ heartbeat_buffer    │  │    │
│   │   main.rs    │◄─────│  │ └─ process_frame()     │  │    │
│   │ (聚合输出)    │      │  └────────────────────────┘  │    │
│   └──────────────┘      │  ┌────────────────────────┐  │    │
│                         │  │ Bandpass Filter (FIR)  │  │    │
│   ┌──────────────┐      │  │ ├─ windowed-sinc       │  │    │
│   │ WebSocket    │◄─────│  │ └─ BPF = LPF_high -    │  │    │
│   │ /ws/sensing  │      │  │          LPF_low       │  │    │
│   └──────────────┘      │  └────────────────────────┘  │    │
│                         │  ┌────────────────────────┐  │    │
│                         │  │ FFT (radix-2 DIT)      │  │    │
│                         │  │ ├─ bit-reverse permute │  │    │
│                         │  │ └─ Cooley-Tukey        │  │    │
│                         │  └────────────────────────┘  │    │
│                         └──────────────────────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能模块概览

| 功能模块 | 目的 | 关键特性 |
|---------|------|---------|
| **VitalSignDetector** | 有状态检测器 | 维护滚动缓冲区，逐帧处理 |
| **呼吸检测** | 估计呼吸率 (6-30 BPM) | 基于幅度，0.1-0.5 Hz 频带 |
| **心跳检测** | 估计心率 (40-120 BPM) | 基于相位方差，0.8-2.0 Hz 频带 |
| **带通滤波** | 滤除噪声和干扰 | FIR 窗 sinc 设计，零依赖 |
| **FFT 分析** | 频谱峰值检测 | 纯 Rust radix-2 DIT 实现 |
| **信号质量** | 评估数据可靠性 | 基于变异系数 (CV) |
| **基准测试** | 性能评估 | 合成信号注入测试 |

### 2.2 生理频带定义

```rust
// 呼吸率: 6-30 次/分钟
const BREATHING_MIN_HZ: f64 = 0.1;   // 6 BPM
const BREATHING_MAX_HZ: f64 = 0.5;   // 30 BPM

// 心率: 40-120 次/分钟
const HEARTBEAT_MIN_HZ: f64 = 0.667; // 40 BPM
const HEARTBEAT_MAX_HZ: f64 = 2.0;   // 120 BPM
```

### 2.3 最小样本要求

```rust
const MIN_BREATHING_SAMPLES: usize = 40;  // ~2s @ 20 Hz
const MIN_HEARTBEAT_SAMPLES: usize = 30;  // ~1.5s @ 20 Hz
```

---

## 三、具体技术实现

### 3.1 核心数据结构

#### 3.1.1 生命体征输出 (`VitalSigns`)
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct VitalSigns {
    pub breathing_rate_bpm: Option<f64>,   // 呼吸率 (BPM)
    pub heart_rate_bpm: Option<f64>,       // 心率 (BPM)
    pub breathing_confidence: f64,         // 呼吸检测置信度 [0, 1]
    pub heartbeat_confidence: f64,         // 心跳检测置信度 [0, 1]
    pub signal_quality: f64,               // 整体信号质量 [0, 1]
}
```

#### 3.1.2 检测器状态 (`VitalSignDetector`)
```rust
pub struct VitalSignDetector {
    breathing_buffer: VecDeque<f64>,    // 呼吸信号缓冲区
    heartbeat_buffer: VecDeque<f64>,    // 心跳信号缓冲区
    sample_rate: f64,                   // 采样率 (Hz)
    breathing_window_secs: f64,         // 呼吸分析窗口 (默认 30s)
    heartbeat_window_secs: f64,         // 心跳分析窗口 (默认 15s)
    breathing_capacity: usize,          // 呼吸缓冲区容量
    heartbeat_capacity: usize,          // 心跳缓冲区容量
    frame_count: u64,                   // 处理帧计数
}
```

### 3.2 特征提取流程

#### 3.2.1 单帧处理 (`process_frame`)
```rust
pub fn process_frame(&mut self, amplitude: &[f64], phase: &[f64]) -> VitalSigns {
    // 1. 提取呼吸特征: 平均幅度
    let mean_amp = amplitude.iter().sum::<f64>() / n;
    self.breathing_buffer.push_back(mean_amp);
    
    // 2. 提取心跳特征: 相位方差
    let phase_var = if phase.len() > 1 {
        // 计算相位方差
    } else {
        // 备选: 使用高频幅度方差
    };
    self.heartbeat_buffer.push_back(phase_var);
    
    // 3. 执行频谱分析
    let (breathing_rate, breathing_conf) = self.extract_breathing();
    let (heart_rate, heartbeat_conf) = self.extract_heartbeat();
    
    // 4. 计算信号质量
    let signal_quality = self.compute_signal_quality(amplitude);
    
    VitalSigns { ... }
}
```

#### 3.2.2 物理原理解释

| 特征 | 信号源 | 物理机制 | 灵敏度 |
|-----|-------|---------|-------|
| **呼吸** | 平均幅度 | 胸部 1-5mm 位移调制路径损耗 | 高 |
| **心跳** | 相位方差 | <0.5mm 表面位移产生相位变化 | 低 |

**为什么相位方差对心跳更敏感？**
- 心跳引起的位移极小，幅度变化被噪声淹没
- 但相位对微小距离变化敏感: `Δφ = 2π × Δd / λ`
- 跨子载波相位方差放大了这一微弱信号

### 3.3 带通滤波器实现

#### 3.3.1 FIR 窗 sinc 设计
```rust
pub fn bandpass_filter(data: &[f64], low_hz: f64, high_hz: f64, sample_rate: f64) -> Vec<f64> {
    // 归一化截止频率
    let low_norm = low_hz / sample_rate;
    let high_norm = high_hz / sample_rate;
    
    // 滤波器阶数: ~3 周期最低频率，限制在 [5, 127]
    let filter_order = ((3.0 / low_norm).ceil() as usize).clamp(5, 127);
    // 确保奇数 (Type-I FIR 对称性)
    let filter_order = if filter_order % 2 == 0 { filter_order + 1 } else { filter_order };
    
    // BPF = LPF(high) - LPF(low)，使用 Hamming 窗
    for i in 0..filter_order {
        let n = i as f64 - half as f64;
        let lp_high = sinc(2.0 * high_norm * n);
        let lp_low = sinc(2.0 * low_norm * n);
        let w = hamming_window(i, filter_order);
        coeffs[i] = (lp_high - lp_low) * w;
    }
    
    // 卷积应用滤波器
    // ...
}
```

#### 3.3.2 滤波器特性

| 参数 | 值 | 说明 |
|-----|---|------|
| 设计方法 | 窗 sinc | 简单、零依赖 |
| 窗函数 | Hamming | 旁瓣抑制 -43dB |
| 阶数范围 | [5, 127] | 自适应于截止频率 |
| 类型 | Type-I FIR | 线性相位 |

### 3.4 FFT 实现

#### 3.4.1 Radix-2 DIT Cooley-Tukey 算法
```rust
fn fft_magnitude(signal: &[f64]) -> Vec<f64> {
    let n = signal.len();
    // 输入必须是 2 的幂次
    debug_assert!(n.is_power_of_two());
    
    // 转换为复数 (实部=信号, 虚部=0)
    let mut real = signal.to_vec();
    let mut imag = vec![0.0f64; n];
    
    // 1. 位反转置换 (Bit-reversal permutation)
    bit_reverse_permute(&mut real, &mut imag);
    
    // 2. 蝶形运算 (Butterfly operations)
    let mut size = 2;
    while size <= n {
        let half = size / 2;
        let angle_step = -2.0 * PI / size as f64;
        
        for start in (0..n).step_by(size) {
            for k in 0..half {
                let angle = angle_step * k as f64;
                let wr = angle.cos();  // 旋转因子实部
                let wi = angle.sin();  // 旋转因子虚部
                
                // 蝶形运算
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
    
    // 计算幅度谱 (仅正频率 0..N/2+1)
    // ...
}
```

#### 3.4.2 位反转算法
```rust
fn bit_reverse_permute(real: &mut [f64], imag: &mut [f64]) {
    let n = real.len();
    let bits = (n as f64).log2() as u32;
    
    for i in 0..n {
        let j = reverse_bits(i as u32, bits) as usize;
        if i < j {
            real.swap(i, j);
            imag.swap(i, j);
        }
    }
}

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

### 3.5 峰值检测与置信度计算

#### 3.5.1 频谱峰值检测流程
```rust
pub fn compute_fft_peak(&self, buffer: &[f64], min_hz: f64, max_hz: f64) 
    -> (Option<f64>, f64) {  // (rate_bpm, confidence)
    
    // 1. 零填充到 2 的幂次
    let fft_len = buffer.len().next_power_of_two();
    
    // 2. 应用 Hann 窗减少频谱泄漏
    for i in 0..buffer.len() {
        let w = 0.5 * (1.0 - (2.0 * PI * i as f64 / (buffer.len() as f64 - 1.0)).cos());
        signal[i] *= w;
    }
    
    // 3. FFT 得到幅度谱
    let spectrum = fft_magnitude(&signal);
    
    // 4. 在目标频带内找峰值
    let min_bin = (min_hz / freq_res).ceil() as usize;
    let max_bin = (max_hz / freq_res).floor() as usize;
    
    // 5. 抛物线插值提高频率精度
    let peak_freq = parabolic_interpolation(spectrum, peak_bin);
    
    // 6. 计算置信度
    let confidence = compute_confidence(peak_mag, band_mean);
    
    (Some(peak_freq * 60.0), confidence)  // Hz -> BPM
}
```

#### 3.5.2 置信度计算
```rust
const CONFIDENCE_THRESHOLD: f64 = 2.0;

let confidence = if peak_ratio >= CONFIDENCE_THRESHOLD {
    // 高峰值比 -> 高置信度 [0.5, 1.0]
    ((peak_ratio - 1.0) / (CONFIDENCE_THRESHOLD * 2.0 - 1.0)).clamp(0.0, 1.0)
} else {
    // 低峰值比 -> 低置信度 [0.0, 0.5]
    ((peak_ratio - 1.0) / (CONFIDENCE_THRESHOLD - 1.0) * 0.5).clamp(0.0, 0.5)
};
```

### 3.6 信号质量评估

```rust
fn compute_signal_quality(&self, amplitude: &[f64]) -> f64 {
    let mean = amplitude.iter().sum::<f64>() / n;
    let variance = amplitude.iter().map(|a| (a - mean).powi(2)).sum::<f64>() / n;
    let cv = variance.sqrt() / mean;  // 变异系数
    
    // 理想 CV 范围: 0.05 - 0.3
    let quality = if cv < 0.01 {
        // 信号过于稳定，可能无人
        cv / 0.01 * 0.3
    } else if cv < 0.3 {
        // 理想范围，峰值在 0.15
        0.3 + 0.7 * (1.0 - ((cv - 0.15) / 0.15).abs()).max(0.0)
    } else {
        // 噪声过大
        (1.0 - (cv - 0.3) / 0.7).clamp(0.1, 0.5)
    };
    
    // 考虑缓冲区填充程度
    let fill_factor = self.breathing_buffer.len() as f64 / self.breathing_capacity as f64;
    (quality * (0.3 + 0.7 * fill_factor)).clamp(0.0, 1.0)
}
```

### 3.7 基准测试

```rust
pub fn run_benchmark(n_frames: usize) -> (Duration, Duration) {
    let sample_rate = 20.0;
    let mut detector = VitalSignDetector::new(sample_rate);
    
    // 生成合成 CSI 数据
    // - 呼吸信号: 0.25 Hz (15 BPM)，幅度 2.0
    // - 心跳信号: 1.2 Hz (72 BPM)，幅度 0.3
    // - 基础信号 + 噪声
    
    let frames: Vec<(Vec<f64>, Vec<f64>)> = (0..n_frames)
        .map(|tick| {
            let t = tick as f64 / sample_rate;
            for i in 0..n_sub {
                let breathing = 2.0 * (2.0 * PI * 0.25 * t).sin();
                let heartbeat = 0.3 * (2.0 * PI * 1.2 * t).sin();
                // ...
            }
        })
        .collect();
    
    // 计时处理
    let start = Instant::now();
    for (amp, phase) in &frames {
        detector.process_frame(amp, phase);
    }
    // 返回总时间和每帧时间
}
```

---

## 四、关键代码路径与文件引用

### 4.1 代码结构

```
vital_signs.rs
├── 常量定义 (lines 17-32)
│   ├── BREATHING_MIN_HZ / MAX_HZ (0.1 - 0.5 Hz)
│   ├── HEARTBEAT_MIN_HZ / MAX_HZ (0.667 - 2.0 Hz)
│   ├── MIN_BREATHING_SAMPLES (40)
│   ├── MIN_HEARTBEAT_SAMPLES (30)
│   └── CONFIDENCE_THRESHOLD (2.0)
│
├── 类型定义 (lines 34-61)
│   └── VitalSigns 结构体
│
├── VitalSignDetector (lines 63-361)
│   ├── new() - 构造函数
│   ├── process_frame() - 主处理入口
│   ├── extract_breathing() - 呼吸检测
│   ├── extract_heartbeat() - 心跳检测
│   ├── compute_fft_peak() - 频谱峰值检测
│   ├── compute_signal_quality() - 信号质量
│   ├── reset() - 重置状态
│   └── buffer_status() - 诊断信息
│
├── 带通滤波器 (lines 363-441)
│   └── bandpass_filter() - FIR 窗 sinc 实现
│
├── FFT 实现 (lines 443-525)
│   ├── fft_magnitude() - radix-2 DIT
│   ├── bit_reverse_permute() - 位反转置换
│   └── reverse_bits() - 位反转工具
│
├── 基准测试 (lines 527-600)
│   └── run_benchmark()
│
└── 测试 (lines 602-774)
    ├── test_fft_magnitude_dc() - 直流分量测试
    ├── test_fft_magnitude_sine() - 正弦信号测试
    ├── test_bandpass_filter_passthrough() - 通带测试
    ├── test_bandpass_filter_rejects_out_of_band() - 阻带测试
    ├── test_vital_sign_detector_breathing() - 端到端呼吸检测
    └── test_benchmark_runs() - 基准测试
```

### 4.2 关键算法复杂度

| 函数 | 时间复杂度 | 空间复杂度 | 说明 |
|-----|-----------|-----------|------|
| `process_frame` | O(n_sub) | O(1) | n_sub = 子载波数 |
| `bandpass_filter` | O(n × m) | O(n) | n = 样本数, m = 滤波器阶数 |
| `fft_magnitude` | O(n log n) | O(n) | n = FFT 长度 (2的幂次) |
| `compute_fft_peak` | O(n log n) | O(n) | 包含 FFT |

### 4.3 外部引用

| 引用目标 | 用途 |
|---------|------|
| `main.rs` | 创建 `VitalSignDetector` 实例，调用 `process_frame` |
| `main.rs:SensingUpdate` | `VitalSigns` 被序列化到 WebSocket 消息 |

---

## 五、依赖与外部交互

### 5.1 外部依赖

```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
# 注意: 无 FFT 库依赖，纯 Rust 实现
```

### 5.2 与主程序的交互

```rust
// main.rs 中的典型使用
use vital_signs::{VitalSignDetector, VitalSigns};

// 初始化检测器 (20 Hz 采样率)
let mut vital_detector = VitalSignDetector::new(20.0);

// 每帧处理
loop {
    let csi_frame = receive_csi();
    let vitals = vital_detector.process_frame(
        &csi_frame.amplitudes,
        &csi_frame.phases
    );
    
    // 发送到 WebSocket 客户端
    let update = SensingUpdate {
        vital_signs: Some(vitals),
        // ...
    };
    ws_sender.send(update);
}
```

### 5.3 输出 JSON 格式

```json
{
  "type": "sensing",
  "vital_signs": {
    "breathing_rate_bpm": 15.2,
    "heart_rate_bpm": 72.5,
    "breathing_confidence": 0.87,
    "heartbeat_confidence": 0.62,
    "signal_quality": 0.75
  }
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 相位数据缺失
- **问题**: 部分 CSI 源（如 Windows WiFi）不提供相位数据
- **当前处理**: 使用高频幅度方差作为心跳备选特征 (lines 150-163)
- **影响**: 心率检测精度下降
- **建议**: 明确标记数据来源，对无相位场景降低心率置信度

#### 6.1.2 采样率限制
- **问题**: Windows WiFi RSSI 仅 2 Hz，远低于 Nyquist 要求 (4 Hz 对于 2 Hz 心率)
- **代码**: 注释中已说明 (lines 91-92)
- **建议**: 添加采样率检查，低于阈值时禁用心率检测

#### 6.1.3 频谱泄漏
- **问题**: 短缓冲区 FFT 存在频谱泄漏
- **当前缓解**: 使用 Hann 窗 (lines 228-231)
- **改进**: 考虑使用更高阶的 Blackman-Harris 窗

### 6.2 边界条件

| 边界条件 | 处理 | 代码位置 |
|---------|------|---------|
| 空幅度输入 | 返回默认 `VitalSigns` | line 123-125 |
| 单个子载波 | 正常处理（退化情况） | 测试覆盖 |
| 缓冲区未满 | 返回 `None` 率和 0 置信度 | lines 189-191, 201-203 |
| FFT 长度 < 4 | 返回空结果 | line 218-220 |
| 采样率 <= 0 | 滤波器直通 | line 371 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加采样率验证**
   ```rust
   pub fn new(sample_rate: f64) -> Self {
       assert!(sample_rate > 0.0, "Sample rate must be positive");
       // 添加警告: 如果 < 10 Hz，心率检测可能不准确
   }
   ```

2. **优化 FFT 内存分配**
   - 当前每帧分配新 Vec
   - 建议：使用 `SmallVec` 或对象池

3. **添加谐波检测**
   - 心率通常有谐波在呼吸频带
   - 可用于交叉验证

#### 6.3.2 中期改进

1. **自适应滤波器**
   - 当前使用固定阶数 FIR
   - 建议：根据信号特性自适应调整

2. **多分辨率分析**
   - 使用小波变换替代 FFT
   - 更好处理非平稳信号

3. **运动伪影消除**
   - 添加加速度计数据融合
   - 区分身体运动和生理信号

#### 6.3.3 长期改进

1. **机器学习增强**
   - 使用 CNN 或 LSTM 进行端到端检测
   - 训练数据：同步的 ECG/胸带数据

2. **多人体分离**
   - 当前假设单目标
   - 使用波束成形或 ICA 分离多人信号

3. **健康监测集成**
   - 呼吸暂停检测
   - 心律不齐警报
   - 睡眠质量评分

### 6.4 测试覆盖分析

当前测试 (lines 602-774)：

| 测试 | 覆盖点 | 状态 |
|-----|-------|------|
| `test_fft_magnitude_dc` | FFT 直流分量 | ✅ |
| `test_fft_magnitude_sine` | FFT 正弦峰值 | ✅ |
| `test_bit_reverse` | 位反转算法 | ✅ |
| `test_bandpass_filter_passthrough` | 滤波器通带 | ✅ |
| `test_bandpass_filter_rejects_out_of_band` | 滤波器阻带 | ✅ |
| `test_vital_sign_detector_breathing` | 端到端呼吸 | ✅ |
| `test_vital_sign_detector_reset` | 状态重置 | ✅ |
| `test_vital_signs_default` | 默认值 | ✅ |
| `test_empty_amplitude` | 空输入 | ✅ |
| `test_single_subcarrier` | 单载波 | ✅ |
| `test_benchmark_runs` | 基准测试 | ✅ |

**建议补充测试**:
- 心跳检测精度测试（合成 72 BPM 信号）
- 噪声鲁棒性测试
- 长时间稳定性测试
- 多采样率兼容性测试

---

## 七、附录

### 7.1 相关 ADR

| ADR | 描述 | 关联 |
|-----|------|------|
| ADR-021 | Vital Sign Pipeline | 本模块的设计依据 |

### 7.2 性能基准

基于 `run_benchmark(1000)` 的典型性能：

| 指标 | 值 |
|-----|---|
| 采样率 | 20 Hz |
| 子载波数 | 56 |
| 总处理时间 | ~50-150 ms (取决于 CPU) |
| 每帧时间 | ~50-150 μs |
| 吞吐量 | >6000 frames/sec |

### 7.3 精度预期

| 指标 | 理想条件 | 一般条件 |
|-----|---------|---------|
| 呼吸率精度 | ±1 BPM | ±3 BPM |
| 心率精度 | ±3 BPM | ±10 BPM |
| 检测延迟 | 10-30s | 30-60s |

**理想条件**: 20+ Hz 采样率，56 子载波，静态环境，2m 距离

### 7.4 文件引用索引

```
核心检测流程:
  vital_signs.rs:120-184   -> process_frame()
  vital_signs.rs:188-196   -> extract_breathing()
  vital_signs.rs:200-208   -> extract_heartbeat()
  vital_signs.rs:212-306   -> compute_fft_peak()
  
信号处理:
  vital_signs.rs:370-441   -> bandpass_filter()
  vital_signs.rs:449-500   -> fft_magnitude()
  vital_signs.rs:503-525   -> bit_reverse_permute()
  
质量评估:
  vital_signs.rs:309-342   -> compute_signal_quality()
  
基准测试:
  vital_signs.rs:535-600   -> run_benchmark()
```
