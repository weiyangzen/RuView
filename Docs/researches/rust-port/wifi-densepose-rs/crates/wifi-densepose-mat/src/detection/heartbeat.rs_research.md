# heartbeat.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`heartbeat.rs` 是 WiFi-DensePose MAT 系统中**心跳检测模块**的实现，位于 `wifi-densepose-mat` crate 的 `detection` 模块内。该模块负责从 WiFi CSI（Channel State Information）相位数据中提取微弱的心跳信号，是幸存者生命体征检测的关键组件之一。

### 1.2 核心职责
- **心跳信号检测**：从 CSI 相位变化中检测人体心跳引起的微多普勒效应
- **心率计算**：将检测到的信号频率转换为 BPM（每分钟心跳次数）
- **心率变异性分析**：评估心跳的规律性，用于判断信号质量和生理状态
- **信号质量评估**：对检测到的信号进行强度分级（强/中/弱/极弱）
- **内存优化存储**（ruvector feature）：使用分层时序压缩存储心跳频谱数据

### 1.3 业务场景
在灾难救援场景中，心跳检测用于：
1. **确认生命体征**：在呼吸信号微弱或不可靠时，心跳提供独立的生命确认
2. **健康状态评估**：心率变异性可反映受困者的应激状态和健康状况
3. **深度穿透检测**：心跳信号在某些材料中的穿透能力优于呼吸信号
4. **长时间监测**：持续监测心率变化，发现病情恶化趋势

**技术挑战**：
- 心跳引起的胸腔位移仅约 **0.5mm**，远低于呼吸的 **~10mm**
- 心跳频率（0.8-3.3 Hz，48-200 BPM）容易被呼吸谐波掩盖
- 信噪比极低，需要复杂的信号处理

---

## 2. 功能点目的

### 2.1 心跳检测器配置 (HeartbeatDetectorConfig)
```rust
pub struct HeartbeatDetectorConfig {
    pub min_rate_bpm: f32,        // 默认 30.0（严重心动过缓）
    pub max_rate_bpm: f32,        // 默认 200.0（极端心动过速）
    pub min_signal_strength: f64, // 默认 0.05
    pub window_size: usize,       // 默认 1024
    pub enhanced_processing: bool,// 默认 true
    pub confidence_threshold: f32,// 默认 0.4
}
```

**设计意图**：
- 宽心率范围覆盖极端生理状态（30-200 BPM）
- 较大的窗口大小（1024）确保足够的频率分辨率
- 增强处理模式启用更复杂的滤波和频谱分析
- 相对较高的置信度阈值（0.4）降低误报率

### 2.2 压缩心跳频谱 (CompressedHeartbeatSpectrogram)
```rust
#[cfg(feature = "ruvector")]
pub struct CompressedHeartbeatSpectrogram {
    bin_buffers: Vec<TemporalTensorCompressor>,
    encoded: Vec<Vec<u8>>,
    n_freq_bins: usize,
    frame_count: u64,
}
```

**设计意图**（ADR-017）：
- 解决内存瓶颈：60秒窗口 × 100Hz × 56子载波 = 13.4MB/区域
- 分层压缩：热数据（最近10秒）8位精度，温数据 5-7位，冷数据 3位
- 压缩率 50-75%，压缩后约 3.4-6.7MB/区域
- 支持实时频段功率计算，用于快速分诊

### 2.3 心跳特征签名 (HeartbeatSignature)
```rust
pub struct HeartbeatSignature {
    pub rate_bpm: f32,        // 心率（正常 60-100）
    pub variability: f32,     // 心率变异性（0.0-1.0）
    pub strength: SignalStrength, // 信号强度分级
}
```

**设计意图**：
- 心率变异性反映自主神经系统状态，高变异性通常表示健康
- 信号强度分级用于置信度映射（Strong=0.9, Moderate=0.7, Weak=0.4, VeryWeak=0.2）
- 支持生理状态判断（心动过缓 <50 BPM，心动过速 >120 BPM）

---

## 3. 具体技术实现

### 3.1 信号处理流程

```
CSI Phase Data
    │
    ▼
[呼吸成分移除] ──► 陷波滤波器（基频+2次谐波）
    │
    ▼
[高通滤波] ──► 一阶IIR，截止频率 0.8 Hz
    │
    ▼
[加窗FFT] ──► Blackman窗，提高频率分辨率
    │
    ▼
[频谱分析] ──► 在 0.8-3.3 Hz 范围内寻找峰值
    │
    ▼
[峰值验证] ──► 局部最大值检查
    │
    ▼
[HRV估计] ──► -3dB带宽计算
    │
    ▼
[置信度计算] ──► 基于信号强度和HRV
```

### 3.2 呼吸成分移除（陷波滤波器）

```rust
fn remove_breathing_component(
    &self,
    signal: &[f64],
    sample_rate: f64,
    breathing_rate: f64,
) -> Vec<f64> {
    let mut filtered = signal.to_vec();
    let breathing_freq = breathing_rate / 60.0;

    // 在基频和前两次谐波处陷波
    for harmonic in 1..=3 {
        let notch_freq = breathing_freq * harmonic as f64;
        filtered = self.apply_notch_filter(&filtered, sample_rate, notch_freq, 0.05);
    }
    filtered
}
```

**技术细节**：
- 使用二阶IIR陷波滤波器
- 带宽 0.05（相对频率）
- 陷波频率：breathing_freq × 1, 2, 3
- 滤波器系数计算：
  ```
  w0 = 2π × center_freq / sample_rate
  bw = 2π × bandwidth / sample_rate
  r = 1 - bw/2
  b = [1, -2cos(w0), 1]
  a = [1, -2r·cos(w0), r²]
  ```

### 3.3 微多普勒频谱计算

```rust
fn compute_micro_doppler_spectrum(&self, signal: &[f64], _sample_rate: f64) -> Vec<f64> {
    use rustfft::{FftPlanner, num_complex::Complex};

    let n = signal.len().next_power_of_two();
    let mut planner = FftPlanner::new();
    let fft = planner.plan_fft_forward(n);

    // Blackman窗函数
    let mut buffer: Vec<Complex<f64>> = signal
        .iter()
        .enumerate()
        .map(|(i, &x)| {
            let n_f = signal.len() as f64;
            let window = 0.42
                - 0.5 * (2π × i / n_f).cos()
                + 0.08 * (4π × i / n_f).cos();
            Complex::new(x * window, 0.0)
        })
        .collect();
    buffer.resize(n, Complex::new(0.0, 0.0));

    fft.process(&mut buffer);

    // 返回功率谱（仅正频率）
    buffer.iter()
        .take(n / 2)
        .map(|c| c.norm_sqr())
        .collect()
}
```

**技术要点**：
- Blackman窗提供优良的旁瓣抑制（-58dB），适合检测弱信号
- 零填充到下一个2的幂次，提高频谱插值精度
- 返回功率谱（幅度平方）用于峰值检测

### 3.4 心率变异性 (HRV) 估计

```rust
fn estimate_hrv(&self, spectrum: &[f64], peak_freq: f64, sample_rate: f64) -> f32 {
    let n = spectrum.len() * 2;
    let freq_resolution = sample_rate / n as f64;
    let peak_bin = (peak_freq / freq_resolution).round() as usize;

    let peak_power = spectrum[peak_bin];
    let half_power = peak_power / 2.0; // -3dB 点

    // 寻找半功率点
    let mut left = peak_bin;
    let mut right = peak_bin;
    while left > 0 && spectrum[left] > half_power { left -= 1; }
    while right < spectrum.len() - 1 && spectrum[right] > half_power { right += 1; }

    // 带宽转换为BPM变化
    let bandwidth = (right - left) as f64 * freq_resolution;
    let hrv_estimate = bandwidth * 60.0;

    // 归一化到 0-1（典型HRV为 2-20 BPM）
    (hrv_estimate / 20.0).min(1.0) as f32
}
```

**原理**：
- 使用 -3dB 带宽（半功率点）估计频谱峰的宽度
- 频谱峰越窄，心率越规律，HRV越低
- 典型健康成人的HRV对应 2-20 BPM 的变化范围

### 3.5 置信度计算

```rust
fn calculate_confidence(&self, strength: f64, hrv: f32) -> f32 {
    // 信号强度评分（饱和于 0.5 强度 = 1.0 分）
    let strength_score = (strength / 0.5).min(1.0) as f32;

    // HRV评分：中等HRV（0.05-0.5）表示真实心跳
    let hrv_score = if hrv > 0.05 && hrv < 0.5 { 1.0 } else { 0.5 };

    strength_score * 0.7 + hrv_score * 0.3
}
```

**权重设计**：
- 信号强度权重 70%：直接反映检测质量
- HRV权重 30%：用于区分真实心跳和噪声（噪声通常HRV极高或极低）

### 3.6 压缩频谱存储（ruvector feature）

```rust
#[cfg(feature = "ruvector")]
pub struct CompressedHeartbeatSpectrogram {
    bin_buffers: Vec<TemporalTensorCompressor>, // 每个频率bin一个压缩器
    encoded: Vec<Vec<u8>>,                      // 压缩后的数据
    n_freq_bins: usize,
    frame_count: u64,
}

impl CompressedHeartbeatSpectrogram {
    pub fn push_column(&mut self, column: &[f32]) {
        let ts = self.frame_count as u32;
        for (i, &val) in column.iter().enumerate() {
            // 同步访问时间戳，避免除零
            self.bin_buffers[i].set_access(ts, ts);
            self.bin_buffers[i].push_frame(&[val], ts, &mut self.encoded[i]);
        }
        self.frame_count += 1;
    }

    pub fn band_power(&self, low_bin: usize, high_bin: usize, n_recent: usize) -> f32 {
        // 解码并计算指定频段的平均功率
        for b in low_bin..=high {
            let mut out = Vec::new();
            segment::decode(&self.encoded[b], &mut out);
            let recent: f32 = out.iter().rev().take(n_recent).map(|x| x * x).sum();
            // ... 累加计算
        }
    }
}
```

**压缩策略**（TierPolicy）：
- 热数据（最近10秒）：8位精度
- 温数据（10-60秒）：5-7位精度
- 冷数据（>60秒）：3位精度

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
DetectionPipeline::detect_from_buffer() [pipeline.rs:289]
    ├── breathing_detector.detect() [breathing.rs:138]
    ├── heartbeat_detector.detect() [本文件:140] ← 入口
    │   ├── remove_breathing_component() [本文件:198]
    │   │   └── apply_notch_filter() [本文件:218]
    │   ├── highpass_filter() [本文件:258]（备选路径）
    │   ├── compute_micro_doppler_spectrum() [本文件:278]
    │   ├── find_heartbeat_frequency() [本文件:309]
    │   ├── estimate_hrv() [本文件:354]
    │   ├── categorize_strength() [本文件:389]
    │   └── calculate_confidence() [本文件:402]
    └── movement_classifier.classify()
```

### 4.2 模块依赖

```rust
// 本文件导入
crate::domain::{
    HeartbeatSignature,  // domain/vital_signs.rs:187
    SignalStrength,      // domain/vital_signs.rs:226
}

// ruvector feature 依赖（可选）
#[cfg(feature = "ruvector")]
ruvector_temporal_tensor::segment;
ruvector_temporal_tensor::{TemporalTensorCompressor, TierPolicy};
```

### 4.3 测试覆盖

```rust
#[cfg(all(test, feature = "ruvector"))]
mod heartbeat_buffer_tests {
    // 测试压缩频谱的推入和频段功率计算
    fn compressed_heartbeat_push_and_band_power()
}

#[cfg(test)]
mod tests {
    // 生成模拟心跳信号
    fn generate_heartbeat_signal(rate_bpm, sample_rate, duration) -> Vec<f64>
    
    // 测试心跳检测（72 BPM）
    fn test_detect_heartbeat()
    
    // 测试高通滤波器（DC偏移移除）
    fn test_highpass_filter()
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|---------|------|------|
| domain::vital_signs | domain/vital_signs.rs | HeartbeatSignature, SignalStrength |
| rustfft | Cargo.toml | FFT频谱计算 |
| ruvector_temporal_tensor | 条件编译 | 时序数据压缩（可选feature） |

### 5.2 外部 crate 依赖

```toml
[dependencies]
rustfft = "6.0"  # FFT计算
num-complex = "0.4"  # 复数运算（通过rustfft依赖）

[dependencies.ruvector_temporal_tensor]
optional = true  # ruvector feature
```

### 5.3 调用方

| 调用方 | 路径 | 调用方式 |
|-------|------|---------|
| DetectionPipeline | pipeline.rs:301 | heartbeat_detector.detect(&phases, sample_rate, breathing_rate) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：呼吸谐波干扰
**问题**：即使使用陷波滤波器，高次谐波和互调产物仍可能干扰心跳检测。

**当前缓解**：
- 陷波基频+前两次谐波
- 高通滤波作为备选路径

**建议改进**：
```rust
// 自适应陷波：根据呼吸信号质量动态调整陷波深度
fn adaptive_notch_filter(&self, signal: &[f64], breathing_quality: f32) -> Vec<f64> {
    let depth = if breathing_quality > 0.8 { 0.95 } else { 0.7 };
    // 深度越大的陷波器，对呼吸抑制越强
}
```

#### 风险 2：窗函数导致的频谱泄漏
**问题**：Blackman窗虽然旁瓣抑制好，但主瓣较宽（-3dB带宽约1.5 bins），可能降低频率分辨率。

**当前缓解**：
- 使用1024点大窗口
- 频率插值（虽然没有显式实现）

**建议改进**：
```rust
// 使用抛物线插值提高频率估计精度
fn interpolate_peak(&self, spectrum: &[f64], peak_bin: usize) -> f64 {
    let alpha = spectrum[peak_bin - 1];
    let beta = spectrum[peak_bin];
    let gamma = spectrum[peak_bin + 1];
    let p = 0.5 * (alpha - gamma) / (alpha - 2.0*beta + gamma);
    (peak_bin as f64 + p) * freq_resolution
}
```

#### 风险 3：压缩数据的时间戳同步
**问题**：`set_access(ts, ts)` 的调用模式可能导致 tier policy 的年龄计算异常。

**当前实现**：
```rust
self.bin_buffers[i].set_access(ts, ts); // now_ts = last_access_ts
```

**分析**：
- 注释说明这是为了避免 `wrapping_div` 中的除零
- 但可能导致所有数据被视为"热数据"，影响压缩效率

**建议改进**：
```rust
// 显式管理时间戳偏移
let last_access = self.last_access_ts;
self.bin_buffers[i].set_access(ts, last_access);
self.last_access_ts = ts;
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 信号长度 < window_size | 返回 None | 合理，但应记录警告 |
| 检测到的频率在边界（30或200 BPM） | 正常处理 | 边界值可能不准确 |
| 信号强度恰好等于 min_signal_strength | 返回 None（< 判断） | 应使用 <= 确保边界包含 |
| HRV 恰好为 0.05 或 0.5 | hrv_score = 0.5 | 边界值落入低置信度区间 |
| 多峰值频谱 | 仅取最大峰值 | 可能错过真实心跳的谐波 |

### 6.3 改进建议

#### 建议 1：多假设跟踪
当前实现只跟踪单一峰值，建议同时跟踪多个候选峰值：
```rust
pub struct HeartbeatCandidate {
    pub frequency: f64,
    pub strength: f64,
    pub confidence: f32,
    pub frames_tracked: u32,  // 连续跟踪帧数
}

// 只有当候选者在多帧中一致出现时才确认
```

#### 建议 2：自适应阈值
根据环境噪声动态调整检测阈值：
```rust
fn adaptive_threshold(&self, spectrum: &[f64]) -> f64 {
    let noise_floor = compute_percentile(spectrum, 50.0); // 中位数
    let noise_std = compute_mad(spectrum); // 中位数绝对偏差
    noise_floor + 3.0 * noise_std // 3-sigma 阈值
}
```

#### 建议 3：相位一致性检查
利用心跳信号的相位特性增强检测：
```rust
// 心跳信号在相位域呈现特定模式
fn phase_consistency_check(&self, phases: &[f64], peak_freq: f64) -> f32 {
    // 计算相位随时间的 unwrap 一致性
    // 真实心跳应呈现稳定的相位累积
}
```

#### 建议 4：生理合理性约束
添加生理先验知识约束检测结果：
```rust
fn physiological_plausibility(&self, rate_bpm: f32, hrv: f32) -> f32 {
    // 心率与HRV的联合概率
    // 极高心率+极低HRV 或 极低心率+极高HRV 应降低置信度
}
```

### 6.4 测试缺口

当前测试覆盖：
- ✅ 基本检测流程
- ✅ 高通滤波器功能
- ✅ 压缩缓冲区操作（ruvector feature）

缺失测试：
1. 陷波滤波器效果验证（输入已知呼吸频率，验证输出中该频率被抑制）
2. 频率分辨率测试（两个接近频率的分离能力）
3. 噪声鲁棒性测试（不同SNR下的检测率）
4. 边界条件测试（恰好30 BPM、恰好200 BPM）
5. 性能基准测试（实时性要求：1000Hz采样率下的处理延迟）
6. 长时间稳定性测试（连续运行数小时的漂移）

---

## 7. 总结

`heartbeat.rs` 实现了从 WiFi CSI 数据中提取微弱心跳信号的复杂信号处理流程。其核心挑战在于从强呼吸信号和噪声中分离出极弱的心跳信号（~0.5mm 位移）。模块采用了陷波滤波、Blackman窗FFT、峰值检测和HRV分析等技术组合，并可选使用 ruvector 压缩解决内存瓶颈。

该模块是系统中技术复杂度最高的组件之一，其检测性能直接影响系统对静止、微弱呼吸幸存者的检测能力。建议重点关注多假设跟踪和自适应阈值改进，以提升复杂环境下的检测率。
