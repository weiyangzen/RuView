# spectrogram.rs 研究文档

## 场景与职责

本模块实现 CSI (Channel State Information) 时频谱图（Spectrogram）的生成和注意力门控功能。时频谱图是 WiFi 感知中 CNN 模型的标准输入格式，能够同时展示信号的频率成分和时间演变。

**核心场景：**
- CNN-based WiFi 活动识别（手势、姿态、行为）
- 时频特征可视化
- 基于注意力机制的运动帧增强

**技术背景：**
短时傅里叶变换（STFT）将时域信号转换为时频表示，通过滑动窗口 FFT 计算每个时间帧的频谱。这是自 2018 年以来几乎所有基于 CNN 的 WiFi 感知论文的标准做法。

## 功能点目的

### 1. 单信号时频谱图生成
对一维时域信号计算 STFT，生成 (频率 bins × 时间帧) 的二维矩阵。

### 2. 多子载波时频谱图
对 CSI 的多个子载波分别计算时频谱图，生成谱图集合。

### 3. 注意力门控 (Attention Gating)
使用 `ruvector-attn-mincut` 库对时频谱图进行自注意力门控，增强与人体运动相关的时频区域，抑制噪声和干扰。

### 4. 多种窗函数支持
支持 Hann、Hamming、Blackman、Rectangular 等窗函数，适应不同频谱泄漏要求。

## 具体技术实现

### 核心数据结构

```rust
/// 时频谱图配置
#[derive(Debug, Clone)]
pub struct SpectrogramConfig {
    pub window_size: usize,    // FFT 窗口大小（默认 256）
    pub hop_size: usize,       // 帧移（默认 64）
    pub window_fn: WindowFunction,  // 窗函数类型
    pub power: bool,           // 是否输出功率（否则输出幅度）
}

/// 窗函数类型
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum WindowFunction {
    Rectangular,  // 矩形窗（无窗）
    Hann,         // Hann 窗（余弦平方）
    Hamming,      // Hamming 窗
    Blackman,     // Blackman 窗（低旁瓣）
}

/// 时频谱图结果
#[derive(Debug, Clone)]
pub struct Spectrogram {
    pub data: Array2<f64>,     // 功率/幅度值（频率 × 时间）
    pub n_freq: usize,         // 频率 bins 数
    pub n_time: usize,         // 时间帧数
    pub freq_resolution: f64,  // 频率分辨率 (Hz/bin)
    pub time_resolution: f64,  // 时间分辨率 (s/frame)
}
```

### STFT 算法实现

```rust
pub fn compute_spectrogram(
    signal: &[f64],
    sample_rate: f64,
    config: &SpectrogramConfig,
) -> Result<Spectrogram, SpectrogramError> {
    // 参数验证
    if signal.len() < config.window_size { ... }
    if config.hop_size == 0 { ... }
    
    // 计算帧数
    let n_frames = (signal.len() - config.window_size) / config.hop_size + 1;
    let n_freq = config.window_size / 2 + 1;  // 仅正频率
    
    // 生成窗函数
    let window = make_window(config.window_fn, config.window_size);
    
    // 创建 FFT 规划器
    let mut planner = FftPlanner::new();
    let fft = planner.plan_fft_forward(config.window_size);
    
    // 逐帧计算
    for frame in 0..n_frames {
        let start = frame * config.hop_size;
        let end = start + config.window_size;
        
        // 加窗并转为复数
        let mut buffer: Vec<Complex64> = signal[start..end]
            .iter()
            .zip(window.iter())
            .map(|(&s, &w)| Complex64::new(s * w, 0.0))
            .collect();
        
        // 执行 FFT
        fft.process(&mut buffer);
        
        // 存储正频率部分
        for bin in 0..n_freq {
            let mag = buffer[bin].norm();
            data[[bin, frame]] = if config.power { mag * mag } else { mag };
        }
    }
}
```

### 窗函数实现

```rust
fn make_window(kind: WindowFunction, size: usize) -> Vec<f64> {
    match kind {
        Rectangular => vec![1.0; size],
        
        Hann => (0..size)
            .map(|i| 0.5 * (1.0 - (2.0 * PI * i as f64 / (size - 1) as f64).cos()))
            .collect(),
        
        Hamming => (0..size)
            .map(|i| 0.54 - 0.46 * (2.0 * PI * i as f64 / (size - 1) as f64).cos())
            .collect(),
        
        Blackman => (0..size)
            .map(|i| {
                let n = (size - 1) as f64;
                0.42 - 0.5 * (2.0 * PI * i as f64 / n).cos()
                     + 0.08 * (4.0 * PI * i as f64 / n).cos()
            })
            .collect(),
    }
}
```

**窗函数特性对比：**

| 窗函数 | 主瓣宽度 | 旁瓣衰减 | 适用场景 |
|--------|----------|----------|----------|
| Rectangular | 最窄 | 最差 (-13dB) | 频率分辨率优先 |
| Hann | 较宽 | 较好 (-31dB) | 通用场景 |
| Hamming | 较宽 | 好 (-41dB) | 旁瓣抑制优先 |
| Blackman | 最宽 | 最好 (-57dB) | 强干扰环境 |

### 多子载波时频谱图

```rust
pub fn compute_multi_subcarrier_spectrogram(
    csi_temporal: &Array2<f64>,  // (样本数 × 子载波数)
    sample_rate: f64,
    config: &SpectrogramConfig,
) -> Result<Vec<Spectrogram>, SpectrogramError> {
    let (_, n_sc) = csi_temporal.dim();
    let mut spectrograms = Vec::with_capacity(n_sc);
    
    for sc in 0..n_sc {
        let col: Vec<f64> = csi_temporal.column(sc).to_vec();
        spectrograms.push(compute_spectrogram(&col, sample_rate, config)?);
    }
    
    Ok(spectrograms)
}
```

### 注意力门控

```rust
/// 使用 ruvector-attn-mincut 进行时频谱图注意力门控
/// 
/// 将每个时间帧视为注意力 token（特征维度 = 频率 bins，
/// 序列长度 = 时间帧数）。自注意力（Q=K=V）门控相干
/// 的人体运动时频帧，抑制不相关的噪声/干扰帧。
pub fn gate_spectrogram(
    spectrogram: &[f32],  // 行优先 [n_freq × n_time]
    n_freq: usize,        // 特征维度 d
    n_time: usize,        // 序列长度（时间帧数）
    lambda: f32,          // 门控强度：0.1=轻度, 0.3=中度, 0.5=强
) -> Vec<f32> {
    // Q = K = V = spectrogram（时间帧上的自注意力）
    let result = attn_mincut(
        spectrogram,      // Query
        spectrogram,      // Key
        spectrogram,      // Value
        n_freq,           // d = 特征维度
        n_time,           // seq_len = 时间 token 数
        lambda,           // 门控强度
        /*tau=*/ 2,       // 温度参数
        /*eps=*/ 1e-7_f32, // 数值稳定性
    );
    
    result.output
}
```

**注意力门控原理：**
- 将时频谱图视为时间序列，每个时间帧是一个特征向量（频率 bins 作为特征）
- 使用自注意力机制计算帧间相关性
- 与人体运动相关的帧通常具有时间相干性，会得到更高的注意力权重
- 随机噪声帧相关性低，被抑制

## 关键代码路径与文件引用

### 核心函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `compute_spectrogram` | 72 | 单信号 STFT 计算 |
| `compute_multi_subcarrier_spectrogram` | 132 | 多子载波批量计算 |
| `make_window` | 149 | 窗函数生成 |
| `gate_spectrogram` | 182 | 注意力门控 |

### 错误类型

| 错误 | 行号 | 触发条件 |
|------|------|----------|
| `SignalTooShort` | 212 | 信号长度 < 窗口大小 |
| `InvalidHopSize` | 216 | hop_size == 0 |
| `InvalidWindowSize` | 219 | window_size == 0 |

### 测试覆盖

| 测试函数 | 行号 | 测试内容 |
|----------|------|----------|
| `test_spectrogram_dimensions` | 227 | 输出维度验证 |
| `test_single_frequency_peak` | 247 | 单频信号峰值检测 |
| `test_window_functions_symmetric` | 283 | 窗函数对称性 |
| `test_rectangular_window_all_ones` | 302 | 矩形窗验证 |
| `test_signal_too_short` | 308 | 错误处理 |
| `test_multi_subcarrier` | 321 | 多子载波计算 |
| `gate_spectrogram_preserves_shape` | 347 | 门控输出形状 |
| `gate_spectrogram_zero_lambda_is_identity_ish` | 357 | 弱门控效果 |

## 依赖与外部交互

### 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `ndarray::Array2` | 2D 数组存储时频谱图 |
| `num_complex::Complex64` | FFT 复数运算 |
| `rustfft::FftPlanner` | FFT 规划器和执行 |
| `ruvector_attn_mincut::attn_mincut` | 注意力门控核心算法 |

### 调用方关系

```
上层应用
    ↓
spectrogram.rs
    ├── compute_spectrogram (基础 STFT)
    ├── compute_multi_subcarrier_spectrogram (批量处理)
    └── gate_spectrogram (注意力增强)
        ↓
    ruvector-attn-mincut (外部 crate)
```

### 与 CNN 模型集成

生成的时频谱图 `Spectrogram.data` 可直接作为 CNN 输入：
```rust
// 典型 CNN 输入形状: [batch, channels, height, width]
// 对于单个子载波:
//   channels = 1 (幅度/功率)
//   height = n_freq (频率维度)
//   width = n_time (时间维度)
```

## 风险、边界与改进建议

### 已知风险

1. **FFT 计算开销**
   - 每个时间帧都需要一次 FFT
   - 高采样率、大窗口时计算量较大
   - **缓解**: 使用 `rustfft` 的优化实现，可考虑 GPU 加速

2. **窗函数选择影响**
   - 不同窗函数对频谱泄漏和频率分辨率有不同影响
   - 用户可能不清楚如何选择
   - **建议**: 提供自动窗函数选择建议

3. **注意力门控参数敏感**
   - `lambda` 参数需要根据数据调整
   - 过小：门控效果不明显
   - 过大：可能过度抑制有用信号
   - **建议**: 提供自适应 lambda 选择

4. **内存使用**
   - 多子载波时频谱图可能占用大量内存
   - 64 子载波 × 256 窗口 × 1000 帧 ≈ 64MB (f64)
   - **建议**: 提供流式处理选项

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 信号长度 < 窗口大小 | 返回 `SignalTooShort` 错误 |
| hop_size = 0 | 返回 `InvalidHopSize` 错误 |
| window_size = 0 | 返回 `InvalidWindowSize` 错误 |
| n_freq = 0 或 n_time = 0 | 门控直接返回原数据拷贝 |
| 窗函数大小 = 1 | 所有窗函数退化为 [1.0] |

### 改进建议

1. **梅尔频谱图支持**
   ```rust
   pub enum SpectrogramType {
       Linear,     // 当前线性频率刻度
       Mel,        // 梅尔刻度（更符合人耳感知）
       Bark,       // Bark 刻度
   }
   ```

2. **多尺度时频分析**
   ```rust
   pub fn compute_multiscale_spectrogram(
       signal: &[f64],
       sample_rate: f64,
       window_sizes: &[usize],  // 多窗口大小
   ) -> Vec<Spectrogram>
   ```

3. **实时流式处理**
   ```rust
   pub struct StreamingSpectrogram {
       buffer: VecDeque<f64>,
       config: SpectrogramConfig,
   }
   
   impl StreamingSpectrogram {
       pub fn process_chunk(&mut self, chunk: &[f64]) -> Option<Spectrogram>;
   }
   ```

4. **可视化支持**
   ```rust
   pub fn to_db_scale(&self, ref_value: Option<f64>) -> Array2<f64>;
   pub fn export_image(&self, path: &Path, colormap: Colormap) -> Result<()>;
   ```

5. **参数自适应**
   ```rust
   pub fn auto_config(sample_rate: f64, signal_duration: f64) -> SpectrogramConfig {
       // 根据信号特性自动选择窗口大小和 hop 大小
       // 例如：窗口覆盖 20-40ms 典型人体运动周期
   }
   ```

6. **与 phase_sanitizer 整合**
   - 在时频分析前自动进行相位清洗
   - 提供更完整的预处理流水线
