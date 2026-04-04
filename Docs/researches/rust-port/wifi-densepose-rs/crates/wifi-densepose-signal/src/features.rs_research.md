# Features (特征提取) 模块研究文档

## 1. 场景与职责

### 1.1 使用场景
Features 模块是 WiFi-DensePose 信号处理系统的特征工程核心，负责从原始 CSI 数据中提取机器学习可用的特征向量。主要应用于：

- **人体姿态估计**：为 DensePose 模型提供输入特征
- **动作识别**：提取时频域特征用于分类任务
- **运动检测**：生成运动分数和置信度指标
- **异常检测**：通过特征统计识别异常模式

### 1.2 核心职责
1. **幅度特征提取**：均值、方差、峰值、RMS、动态范围
2. **相位特征提取**：相位差、方差、梯度、相干性
3. **相关性特征**：天线间相关性矩阵及统计
4. **多普勒特征**：频移估计、峰值频率、扩展
5. **功率谱密度**：PSD 计算及频谱统计

## 2. 功能点目的

### 2.1 `AmplitudeFeatures` - 幅度特征
**目的**：提取 CSI 幅度数据的统计特征

**特征列表**：
| 特征 | 计算方式 | 维度 |
|------|---------|------|
| mean | 每子载波跨天线平均 | n_subcarriers |
| variance | 每子载波跨天线方差 | n_subcarriers |
| peak | 全局最大值 | 1 |
| rms | 全局均方根 | 1 |
| dynamic_range | max - min | 1 |

### 2.2 `PhaseFeatures` - 相位特征
**目的**：提取 CSI 相位数据的结构和变化特征

**特征列表**：
| 特征 | 计算方式 | 维度 |
|------|---------|------|
| difference | 相邻子载波相位差 | n_subcarriers-1 |
| variance | 每子载波跨天线方差 | n_subcarriers |
| gradient | 二阶差分（变化率） | n_subcarriers-2 |
| coherence | 天线间相位相关性 | 1 |

### 2.3 `CorrelationFeatures` - 相关性特征
**目的**：量化天线间的信号相关性

**特征列表**：
| 特征 | 计算方式 |
|------|---------|
| matrix | 天线间皮尔逊相关系数矩阵 |
| mean_correlation | 非对角线元素均值 |
| max_correlation | 非对角线元素最大值 |
| correlation_spread | 非对角线元素标准差 |

### 2.4 `DopplerFeatures` - 多普勒特征
**目的**：从时序 CSI 数据中提取运动引起的频移

**算法**：
1. 对每个子载波的时间序列应用 FFT
2. 跳过 DC 分量，寻找峰值频率
3. 处理正负频率（FFT 对称性）

**特征列表**：
| 特征 | 说明 |
|------|------|
| shifts | 每子载波的多普勒频移 |
| peak_frequency | 最大频移幅度 |
| mean_magnitude | 平均频移幅度 |
| spread | 频移标准差 |

### 2.5 `PowerSpectralDensity` - 功率谱密度
**目的**：分析 CSI 数据的频域功率分布

**统计量**：
| 统计量 | 计算方式 |
|--------|---------|
| total_power | PSD 求和 |
| peak_power | PSD 最大值 |
| peak_frequency | 峰值对应频率 |
| centroid | 频谱质心（加权平均） |
| bandwidth | 频谱带宽（标准差） |

### 2.6 `FeatureExtractor` - 特征提取器
**目的**：协调所有特征提取流程

**方法**：
- `extract()`: 提取所有非时序特征
- `extract_with_history()`: 包含多普勒特征（需要历史数据）
- `extract_amplitude/phase/correlation/psd/doppler()`: 单独提取

## 3. 具体技术实现

### 3.1 幅度特征计算

```rust
impl AmplitudeFeatures {
    pub fn from_csi_data(csi_data: &CsiData) -> Self {
        let amplitude = &csi_data.amplitude;
        let (nrows, ncols) = amplitude.dim();

        // 1. 每子载波跨天线平均
        let mut mean = Array1::zeros(ncols);
        for j in 0..ncols {
            let mut sum = 0.0;
            for i in 0..nrows {
                sum += amplitude[[i, j]];
            }
            mean[j] = sum / nrows as f64;
        }

        // 2. 每子载波跨天线方差
        let mut variance = Array1::zeros(ncols);
        for j in 0..ncols {
            let mut var_sum = 0.0;
            for i in 0..nrows {
                var_sum += (amplitude[[i, j]] - mean[j]).powi(2);
            }
            variance[j] = var_sum / nrows as f64;
        }

        // 3. 全局统计
        let flat: Vec<f64> = amplitude.iter().copied().collect();
        let peak = flat.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
        let min_val = flat.iter().cloned().fold(f64::INFINITY, f64::min);
        let dynamic_range = peak - min_val;
        let rms = (flat.iter().map(|x| x * x).sum::<f64>() / flat.len() as f64).sqrt();

        Self { mean, variance, peak, rms, dynamic_range }
    }
}
```

### 3.2 相位相干性计算

```rust
fn calculate_coherence(phase: &Array2<f64>) -> f64 {
    let (nrows, ncols) = phase.dim();
    if nrows < 2 || ncols == 0 {
        return 0.0;
    }

    let mut coherence_sum = 0.0;
    let mut count = 0;

    // 计算所有天线对的皮尔逊相关系数
    for i in 0..nrows {
        for k in (i + 1)..nrows {
            let row_i: Vec<f64> = phase.row(i).to_vec();
            let row_k: Vec<f64> = phase.row(k).to_vec();

            let mean_i = row_i.iter().sum::<f64>() / ncols as f64;
            let mean_k = row_k.iter().sum::<f64>() / ncols as f64;

            let mut cov = 0.0;
            let mut var_i = 0.0;
            let mut var_k = 0.0;

            for j in 0..ncols {
                let diff_i = row_i[j] - mean_i;
                let diff_k = row_k[j] - mean_k;
                cov += diff_i * diff_k;
                var_i += diff_i * diff_i;
                var_k += diff_k * diff_k;
            }

            let std_prod = (var_i * var_k).sqrt();
            if std_prod > 1e-10 {
                coherence_sum += cov / std_prod;
                count += 1;
            }
        }
    }

    if count > 0 { coherence_sum / count as f64 } else { 0.0 }
}
```

### 3.3 多普勒特征计算

```rust
impl DopplerFeatures {
    pub fn from_csi_history(history: &[CsiData], sampling_rate: f64) -> Self {
        let num_subcarriers = history[0].num_subcarriers;
        let num_samples = history.len();
        let mut shifts = Array1::zeros(num_subcarriers);
        
        let mut fft_planner = FftPlanner::new();
        let fft = fft_planner.plan_fft_forward(num_samples);

        for j in 0..num_subcarriers {
            // 提取该子载波的时间序列
            let mut buffer: Vec<Complex64> = history
                .iter()
                .map(|csi| Complex64::new(csi.amplitude[[0, j]], 0.0))
                .collect();

            // FFT 变换
            fft.process(&mut buffer);

            // 寻找峰值频率（跳过 DC）
            let mut max_mag = 0.0;
            let mut max_idx = 0;
            for (idx, val) in buffer.iter().enumerate() {
                let mag = val.norm();
                if mag > max_mag && idx != 0 {
                    max_mag = mag;
                    max_idx = idx;
                }
            }

            // 转换为频率（处理 FFT 对称性）
            let freq_resolution = sampling_rate / num_samples as f64;
            let doppler_freq = if max_idx <= num_samples / 2 {
                max_idx as f64 * freq_resolution
            } else {
                (max_idx as i64 - num_samples as i64) as f64 * freq_resolution
            };

            shifts[j] = doppler_freq;
        }

        // 计算统计量...
        Self { shifts, peak_frequency, mean_magnitude, spread }
    }
}
```

### 3.4 功率谱密度计算

```rust
impl PowerSpectralDensity {
    pub fn from_csi_data(csi_data: &CsiData, fft_size: usize) -> Self {
        // 1. 准备输入（填充或截断）
        let mut input: Vec<Complex64> = flat
            .iter()
            .take(fft_size)
            .map(|&x| Complex64::new(x, 0.0))
            .collect();
        while input.len() < fft_size {
            input.push(Complex64::new(0.0, 0.0));
        }

        // 2. FFT
        let mut fft_planner = FftPlanner::new();
        let fft = fft_planner.plan_fft_forward(fft_size);
        fft.process(&mut input);

        // 3. 计算功率谱
        let mut psd = Array1::zeros(fft_size);
        for (i, val) in input.iter().enumerate() {
            psd[i] = val.norm_sqr() / fft_size as f64;
        }

        // 4. 计算频谱统计（仅正频率）
        let half = fft_size / 2;
        let positive_psd: Vec<f64> = psd.iter().take(half).copied().collect();
        
        let total_power = positive_psd.iter().sum();
        let peak_power = positive_psd.iter().cloned().fold(0.0, f64::max);
        
        // 频谱质心: Σ(f * P(f)) / Σ(P(f))
        let centroid = if total_power > 1e-10 {
            let weighted_sum = positive_psd
                .iter()
                .zip(positive_freq.iter())
                .map(|(p, f)| p * f)
                .sum::<f64>();
            weighted_sum / total_power
        } else { 0.0 };

        // 频谱带宽: sqrt(Σ(P(f) * (f - centroid)²) / Σ(P(f)))
        let bandwidth = if total_power > 1e-10 {
            let weighted_var = positive_psd
                .iter()
                .zip(positive_freq.iter())
                .map(|(p, f)| p * (f - centroid).powi(2))
                .sum::<f64>();
            (weighted_var / total_power).sqrt()
        } else { 0.0 };

        Self { values: psd, frequencies, total_power, peak_power, peak_frequency, centroid, bandwidth }
    }
}
```

### 3.5 完整特征集合

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,
    pub phase: PhaseFeatures,
    pub correlation: CorrelationFeatures,
    pub doppler: Option<DopplerFeatures>,  // 需要历史数据
    pub psd: PowerSpectralDensity,
    pub timestamp: DateTime<Utc>,
    pub metadata: FeatureMetadata,
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块位置
- **主文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/features.rs`
- **模块导出**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/lib.rs` (第 37, 52-55 行)

### 4.2 核心类型导出

```rust
// lib.rs 第 52-55 行
pub use features::{
    AmplitudeFeatures, CsiFeatures, CorrelationFeatures, DopplerFeatures, FeatureExtractor,
    FeatureExtractorConfig, PhaseFeatures, PowerSpectralDensity,
};
```

### 4.3 函数调用链

```
FeatureExtractor::extract(csi_data)
    ├── AmplitudeFeatures::from_csi_data() (行 34-73)
    ├── PhaseFeatures::from_csi_data() (行 94-152)
    │   └── calculate_coherence() (行 155-199)
    ├── CorrelationFeatures::from_csi_data() (行 220-263)
    │   └── correlation_matrix() (行 266-303)
    └── PowerSpectralDensity::from_csi_data() (行 444-533)

FeatureExtractor::extract_with_history(csi_data, history)
    ├── extract() (上述所有)
    └── DopplerFeatures::from_csi_history() (行 324-394)
```

### 4.4 测试覆盖

| 测试函数 | 行号 | 测试目的 |
|---------|------|---------|
| `test_amplitude_features` | 746-756 | 幅度特征维度验证 |
| `test_phase_features` | 758-766 | 相位特征及相干性 |
| `test_correlation_features` | 768-786 | 相关性矩阵属性 |
| `test_psd_features` | 788-797 | PSD 统计量验证 |
| `test_doppler_features` | 799-805 | 多普勒特征提取 |
| `test_feature_extractor` | 807-819 | 完整提取流程 |
| `test_feature_extractor_with_history` | 821-836 | 含历史数据的提取 |
| `test_individual_extraction` | 838-854 | 单独特征提取方法 |

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 crate | 用途 | 版本来源 |
|-----------|------|---------|
| `ndarray` | 数组操作 | workspace |
| `chrono` | 时间戳 | 0.4 |
| `serde` | 序列化 | workspace |
| `rustfft` | FFT 计算 | workspace |
| `num_complex` | 复数 | workspace |

### 5.2 内部依赖

```rust
// features.rs 第 6 行
use crate::csi_processor::CsiData;
```

### 5.3 被调用方

```rust
// lib.rs 中公开导出
pub use features::{CsiFeatures, FeatureExtractor, ...};

// 被以下模块使用：
// - motion.rs: MotionDetector 使用 CsiFeatures 进行运动分析
```

### 5.4 模块交互图

```
features.rs
    ├── CsiData (来自 csi_processor.rs)
    ├── rustfft (FFT 计算)
    └── CsiFeatures
        └── 被 motion.rs::MotionDetector 使用
            ├── analyze_motion()
            └── detect_human()
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 除零风险 | 低 | 标准差计算中已添加 1e-10 保护 |
| 空历史数据 | 低 | DopplerFeatures 返回空结构 |
| FFT 大小不匹配 | 中 | PSD 计算中填充/截断可能丢失信息 |
| 内存开销 | 中 | 每个特征类型都分配新数组 |

### 6.2 边界条件

1. **最小历史长度**: 多普勒特征需要至少 2 个样本
2. **配置参数**:
   - `fft_size`: 默认 128
   - `sampling_rate`: 默认 1000.0 Hz
   - `min_doppler_history`: 默认 10
3. **数组维度**: 所有特征计算假设 (天线 × 子载波) 布局

### 6.3 性能特征

- **时间复杂度**:
  - 幅度/相位特征: O(n_antennas × n_subcarriers)
  - 相关性特征: O(n_antennas² × n_subcarriers)
  - 多普勒特征: O(n_subcarriers × n_history × log(n_history))
  - PSD: O(fft_size × log(fft_size))

- **空间复杂度**: O(n_subcarriers + n_antennas² + fft_size)

### 6.4 改进建议

1. **并行化优化**
   ```rust
   // 当前：顺序计算各子载波
   for j in 0..num_subcarriers { ... }
   
   // 建议：使用 rayon 并行
   use rayon::prelude::*;
   (0..num_subcarriers).into_par_iter().map(|j| { ... });
   ```

2. **内存优化**
   - 使用对象池重用 Array1/Array2
   - 考虑特征计算的流式处理

3. **特征扩展**
   ```rust
   // 添加时域特征
   pub struct TemporalFeatures {
       pub zero_crossing_rate: f64,
       pub skewness: f64,
       pub kurtosis: f64,
   }
   
   // 添加熵特征
   pub struct EntropyFeatures {
       pub spectral_entropy: f64,
       pub sample_entropy: f64,
   }
   ```

4. **增量计算支持**
   ```rust
   pub struct IncrementalFeatureExtractor {
       // 维护滚动统计
       rolling_mean: Array1<f64>,
       rolling_var: Array1<f64>,
       history_buffer: VecDeque<CsiData>,
   }
   ```

5. **配置验证增强**
   ```rust
   impl FeatureExtractorConfig {
       pub fn validate(&self) -> Result<(), FeatureError> {
           if self.fft_size < 16 {
               return Err(FeatureError::FftSizeTooSmall);
           }
           if self.sampling_rate <= 0.0 {
               return Err(FeatureError::InvalidSamplingRate);
           }
           // ...
       }
   }
   ```

6. **特征选择支持**
   ```rust
   pub enum FeatureSelector {
       All,
       AmplitudeOnly,
       PhaseOnly,
       Custom(Vec<FeatureType>),
   }
   ```

### 6.5 与机器学习管道的集成

```rust
// 建议：添加特征向量展平方法
impl CsiFeatures {
    pub fn to_feature_vector(&self) -> Vec<f64> {
        let mut vec = Vec::new();
        vec.extend_from_slice(&self.amplitude.mean.to_vec());
        vec.extend_from_slice(&self.amplitude.variance.to_vec());
        vec.push(self.amplitude.peak);
        vec.push(self.amplitude.rms);
        // ... 其他特征
        vec
    }
    
    pub fn feature_names() -> Vec<String> {
        // 返回特征名称列表，用于模型解释
    }
}
```
