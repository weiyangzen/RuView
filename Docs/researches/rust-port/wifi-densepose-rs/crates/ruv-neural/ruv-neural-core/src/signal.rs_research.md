# signal.rs 研究报告

## 场景与职责

`signal.rs` 是 `ruv-neural-core` crate 中定义神经信号数据结构的模块。该模块处理多通道时间序列数据，支持频带分析和时频表示，为后续的连接性分析和图构建提供原始信号数据容器。

**核心职责：**
1. 定义多通道时间序列数据结构（MultiChannelTimeSeries）
2. 提供标准神经振荡频带定义（Delta, Theta, Alpha, Beta, Gamma, HighGamma）
3. 支持频谱特征和时频图的表示
4. 实现信号数据的基本操作和验证

## 功能点目的

### 1. MultiChannelTimeSeries 结构体
神经信号采集的原始数据容器：
- `data`: 二维数组 `data[channel][sample]`，f64 类型
- `sample_rate_hz`: 采样率（Hz）
- `num_channels`, `num_samples`: 维度缓存
- `timestamp_start`: 首个样本的 Unix 时间戳

设计考虑：
- 使用 `Vec<Vec<f64>>` 而非连续数组，便于通道级别的操作
- 维度字段冗余存储，避免重复计算
- 支持变长时序（通过 `num_samples`）

### 2. FrequencyBand 枚举
神经科学标准频带定义：
- **Delta**: 1-4 Hz（深睡眠、无意识处理）
- **Theta**: 4-8 Hz（记忆、导航、冥想）
- **Alpha**: 8-13 Hz（放松、空闲、抑制）
- **Beta**: 13-30 Hz（主动思考、专注、运动规划）
- **Gamma**: 30-100 Hz（绑定、感知、意识）
- **HighGamma**: 100-200 Hz（皮层处理、精细运动）
- **Custom**: 用户自定义频带

### 3. SpectralFeatures 结构体
单通道单时间窗的频谱特征：
- `band_powers`: 各频带功率
- `spectral_entropy`: 频谱熵（信号复杂度度量）
- `peak_frequency_hz`: 峰值频率
- `total_power`: 总功率

### 4. TimeFrequencyMap 结构体
时频表示（类频谱图）：
- `data[time_window][frequency_bin]`: 时频矩阵
- `time_points`: 时间点（秒）
- `frequency_bins`: 频率 bin 中心（Hz）

## 具体技术实现

### 关键数据结构

```rust
// 多通道时间序列（行 8-20）
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,  // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,
}

// 频带枚举（行 73-94）
pub enum FrequencyBand {
    Delta,      // 1-4 Hz
    Theta,      // 4-8 Hz
    Alpha,      // 8-13 Hz
    Beta,       // 13-30 Hz
    Gamma,      // 30-100 Hz
    HighGamma,  // 100-200 Hz
    Custom { low_hz: f64, high_hz: f64 },
}

// 频谱特征（行 124-134）
pub struct SpectralFeatures {
    pub band_powers: Vec<(FrequencyBand, f64)>,
    pub spectral_entropy: f64,
    pub peak_frequency_hz: f64,
    pub total_power: f64,
}

// 时频图（行 137-145）
pub struct TimeFrequencyMap {
    pub data: Vec<Vec<f64>>,  // data[time][frequency]
    pub time_points: Vec<f64>,
    pub frequency_bins: Vec<f64>,
}
```

### 核心算法实现

**时间序列构造与验证**（行 23-53）：
```rust
pub fn new(data: Vec<Vec<f64>>, sample_rate_hz: f64, timestamp_start: f64) -> Result<Self> {
    // 1. 采样率验证
    if !sample_rate_hz.is_finite() || sample_rate_hz <= 0.0 {
        return Err(RuvNeuralError::Signal("sample_rate_hz must be finite and positive".into()));
    }
    
    // 2. 通道数验证
    let num_channels = data.len();
    if num_channels == 0 {
        return Err(RuvNeuralError::Signal("Time series must have at least one channel".into()));
    }
    
    // 3. 样本数一致性验证
    let num_samples = data[0].len();
    for (i, ch) in data.iter().enumerate() {
        if ch.len() != num_samples {
            return Err(RuvNeuralError::DimensionMismatch { expected: num_samples, got: ch.len() });
        }
    }
    
    Ok(Self { data, sample_rate_hz, num_channels, num_samples, timestamp_start })
}
```

**持续时间计算**（行 56-58）：
```rust
pub fn duration_s(&self) -> f64 {
    self.num_samples as f64 / self.sample_rate_hz
}
```

**通道访问**（行 61-69）：
```rust
pub fn channel(&self, index: usize) -> Result<&[f64]> {
    if index >= self.num_channels {
        return Err(RuvNeuralError::ChannelOutOfRange { 
            channel: index, 
            max: self.num_channels.saturating_sub(1) 
        });
    }
    Ok(&self.data[index])
}
```

**频带范围查询**（行 98-108）：
```rust
pub fn range_hz(&self) -> (f64, f64) {
    match self {
        FrequencyBand::Delta => (1.0, 4.0),
        FrequencyBand::Theta => (4.0, 8.0),
        FrequencyBand::Alpha => (8.0, 13.0),
        FrequencyBand::Beta => (13.0, 30.0),
        FrequencyBand::Gamma => (30.0, 100.0),
        FrequencyBand::HighGamma => (100.0, 200.0),
        FrequencyBand::Custom { low_hz, high_hz } => (*low_hz, *high_hz),
    }
}
```

**中心频率和带宽**（行 111-120）：
```rust
pub fn center_hz(&self) -> f64 {
    let (lo, hi) = self.range_hz();
    (lo + hi) / 2.0
}

pub fn bandwidth_hz(&self) -> f64 {
    let (lo, hi) = self.range_hz();
    hi - lo
}
```

## 关键代码路径与文件引用

| 功能 | 代码位置 | 说明 |
|------|----------|------|
| MultiChannelTimeSeries | 行 8-69 | 时间序列结构及方法 |
| FrequencyBand | 行 73-120 | 频带枚举及方法 |
| SpectralFeatures | 行 124-134 | 频谱特征结构 |
| TimeFrequencyMap | 行 137-157 | 时频图结构及方法 |

**测试覆盖**（位于 `lib.rs` 行 146-191）：
- `frequency_band_ranges`: 验证标准频带范围
- `frequency_band_center_and_bandwidth`: 验证中心频率和带宽计算
- `time_series_creation_valid`: 验证有效时序创建和持续时间计算
- `time_series_dimension_mismatch`: 验证通道长度不一致错误
- `time_series_channel_access`: 验证通道访问和越界错误

## 依赖与外部交互

### 内部依赖
- `error::{Result, RuvNeuralError}`（行 5）: 错误处理

### 外部依赖
- `serde`（行 3）: 序列化支持

### 被依赖情况
- `graph.rs`: `BrainEdge` 使用 `FrequencyBand`
- `traits.rs`: `SensorSource` trait 返回 `MultiChannelTimeSeries`
- `traits.rs`: `SignalProcessor` trait 处理 `MultiChannelTimeSeries`
- `lib.rs`: 重新导出所有公共类型

## 风险、边界与改进建议

### 潜在风险
1. **内存布局**: `Vec<Vec<f64>>` 非连续存储，缓存局部性差，数值计算性能低
2. **f64 精度**: 长时间序列（小时级）的时间戳可能丢失微秒级精度
3. **采样率假设**: 假设所有通道采样率相同，不支持异构采样
4. **无时钟漂移处理**: 未考虑多通道间的时间同步误差

### 边界情况
1. **单样本时序**: `num_samples = 1` 时，`duration_s()` 返回正值但无实际意义
2. **极高采样率**: `sample_rate_hz` 极大时，`duration_s()` 可能下溢为 0
3. **Custom 频带逆序**: `Custom { low_hz: 100.0, high_hz: 50.0 }` 无验证
4. **空时频图**: `TimeFrequencyMap` 的 `data` 可能为空但 `time_points` 非空
5. **负功率**: `SpectralFeatures` 的功率字段无非负约束

### 改进建议

1. **连续内存存储**: 
   ```rust
   pub struct MultiChannelTimeSeries {
       data: Vec<f64>,  // 连续存储
       num_channels: usize,
       num_samples: usize,
       // ...
   }
   impl MultiChannelTimeSeries {
       pub fn channel_view(&self, idx: usize) -> &[f64] { 
           &self.data[idx * self.num_samples..(idx + 1) * self.num_samples]
       }
   }
   ```

2. **采样率验证**: 
   ```rust
   const MAX_SAMPLE_RATE: f64 = 1_000_000.0;  // 1 MHz
   if sample_rate_hz > MAX_SAMPLE_RATE { ... }
   ```

3. **频带验证**: 
   ```rust
   impl FrequencyBand {
       pub fn validate(&self) -> Result<()> {
           let (lo, hi) = self.range_hz();
           if lo >= hi { Err(...) }
           if lo < 0.0 { Err(...) }
           Ok(())
       }
   }
   ```

4. **窗口操作**: 添加滑动窗口迭代器
   ```rust
   pub fn windows(&self, window_size: usize, step: usize) -> impl Iterator<Item = &[Vec<f64>]>;
   ```

5. **降采样**: 添加 `decimate(factor: usize)` 方法

6. **通道选择**: 添加 `select_channels(&self, indices: &[usize]) -> Result<Self>`

7. **时间范围裁剪**: 添加 `crop(&self, start_s: f64, end_s: f64) -> Result<Self>`

8. **统计摘要**: 添加 `statistics(&self) -> ChannelStatistics` 返回各通道的均值、方差等
