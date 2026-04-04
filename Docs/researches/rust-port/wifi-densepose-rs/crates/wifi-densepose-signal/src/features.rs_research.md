# Features (特征提取) 模块研究文档

## 场景与职责

Features 模块是 WiFi-DensePose 信号处理库的核心特征工程组件，负责从 CSI (Channel State Information) 数据中提取多维度、多尺度的特征表示。这些特征是后续机器学习模型（如人体姿态估计、动作识别）的输入。

### 核心职责
1. **幅度特征提取**：统计幅度分布、动态范围、RMS 等
2. **相位特征提取**：相位差、梯度、相干性等
3. **相关性特征**：天线间相关性矩阵及其统计量
4. **多普勒特征**：基于时序历史的频移估计
5. **功率谱密度**：频域能量分布特征
6. **特征聚合**：整合多种特征为统一的特征向量

### 应用场景
- 人体存在检测
- 动作/手势识别
- 呼吸/心率监测
- 室内定位
- 行为分析

---

## 功能点目的

### 1. `AmplitudeFeatures` - 幅度特征
**目的**：描述 CSI 幅度的统计特性

**特征列表**：
| 特征 | 计算方式 | 用途 |
|------|----------|------|
| `mean` | 天线间平均 | 信号强度基准 |
| `variance` | 天线间方差 | 空间多样性 |
| `peak` | 全局最大值 | 峰值信号强度 |
| `rms` | 均方根 | 信号能量 |
| `dynamic_range` | max - min | 信号动态范围 |

**计算维度**：(n_subcarriers,) 或标量

### 2. `PhaseFeatures` - 相位特征
**目的**：描述 CSI 相位的变化特性

**特征列表**：
| 特征 | 计算方式 | 用途 |
|------|----------|------|
| `difference` | 相邻子载波相位差 | 线性相位趋势 |
| `variance` | 天线间相位方差 | 相位稳定性 |
| `gradient` | 二阶差分 | 相位变化率 |
| `coherence` | 天线间相关系数 | 信号相干性 |

### 3. `CorrelationFeatures` - 相关性特征
**目的**：描述多天线间的信号相关性

**特征列表**：
| 特征 | 计算方式 | 用途 |
|------|----------|------|
| `matrix` | 天线间相关系数矩阵 | 完整相关性 |
| `mean_correlation` | 非对角线元素均值 | 平均相关性 |
| `max_correlation` | 非对角线最大值 | 最强相关性 |
| `correlation_spread` | 非对角线标准差 | 相关性分散度 |

### 4. `DopplerFeatures` - 多普勒特征
**目的**：从时序 CSI 数据中提取运动引起的频移

**特征列表**：
| 特征 | 计算方式 | 用途 |
|------|----------|------|
| `shifts` | 每子载波峰值频率 | 速度分布 |
| `peak_frequency` | 最大频移 | 最快速度 |
| `mean_magnitude` | 平均频移幅度 | 整体运动强度 |
| `spread` | 频移标准差 | 速度分散度 |

**依赖**：需要时序历史数据（`Vec<CsiData>`）

### 5. `PowerSpectralDensity` - 功率谱密度
**目的**：描述 CSI 信号的频域能量分布

**特征列表**：
| 特征 | 计算方式 | 用途 |
|------|----------|------|
| `values` | FFT 功率谱 | 频域能量 |
| `frequencies` | 频率分箱 | 频率轴 |
| `total_power` | 总功率 | 信号能量 |
| `peak_power` | 峰值功率 | 主导频率能量 |
| `peak_frequency` | 峰值频率 | 主导频率 |
| `centroid` | 质心频率 | 频谱重心 |
| `bandwidth` | 有效带宽 | 频谱分散度 |

### 6. `FeatureExtractor` - 特征提取器
**目的**：提供统一的特征提取接口

**主要方法**：
- `extract()`: 从单帧 CSI 提取所有非时序特征
- `extract_with_history()`: 包含多普勒特征的完整提取
- `extract_amplitude()`: 仅提取幅度特征
- `extract_phase()`: 仅提取相位特征
- `extract_correlation()`: 仅提取相关性特征
- `extract_psd()`: 仅提取 PSD 特征
- `extract_doppler()`: 仅提取多普勒特征

---

## 具体技术实现

### 关键流程：完整特征提取

```rust
pub fn extract_with_history(&self, csi_data: &CsiData, history: &[CsiData]) -> CsiFeatures {
    // 1. 基础特征（无时序依赖）
    let amplitude = AmplitudeFeatures::from_csi_data(csi_data);
    let phase = PhaseFeatures::from_csi_data(csi_data);
    let correlation = CorrelationFeatures::from_csi_data(csi_data);
    let psd = PowerSpectralDensity::from_csi_data(csi_data, self.config.fft_size);
    
    // 2. 时序特征（多普勒）
    let doppler = if self.config.enable_doppler && 
                     history.len() >= self.config.min_doppler_history {
        Some(DopplerFeatures::from_csi_history(history, self.config.sampling_rate))
    } else {
        None
    };
    
    CsiFeatures {
        amplitude,
        phase,
        correlation,
        doppler,
        psd,
        timestamp: Utc::now(),
        metadata: FeatureMetadata { ... },
    }
}
```

### 技术细节

#### 1. 幅度特征计算
```rust
impl AmplitudeFeatures {
    pub fn from_csi_data(csi_data: &CsiData) -> Self {
        let (nrows, ncols) = amplitude.dim();
        
        // 天线间均值
        let mut mean = Array1::zeros(ncols);
        for j in 0..ncols {
            let mut sum = 0.0;
            for i in 0..nrows {
                sum += amplitude[[i, j]];
            }
            mean[j] = sum / nrows as f64;
        }
        
        // 天线间方差
        let mut variance = Array1::zeros(ncols);
        for j in 0..ncols {
            let mut var_sum = 0.0;
            for i in 0..nrows {
                var_sum += (amplitude[[i, j]] - mean[j]).powi(2);
            }
            variance[j] = var_sum / nrows as f64;
        }
        
        // 全局统计
        let flat: Vec<f64> = amplitude.iter().copied().collect();
        let peak = flat.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
        let min_val = flat.iter().cloned().fold(f64::INFINITY, f64::min);
        let dynamic_range = peak - min_val;
        let rms = (flat.iter().map(|x| x * x).sum::<f64>() / flat.len() as f64).sqrt();
        
        Self { mean, variance, peak, rms, dynamic_range }
    }
}
```

#### 2. 相位相干性计算
```rust
fn calculate_coherence(phase: &Array2<f64>) -> f64 {
    // 计算所有天线对的相关系数平均
    let mut coherence_sum = 0.0;
    let mut count = 0;
    
    for i in 0..nrows {
        for k in (i + 1)..nrows {
            // 计算天线 i 和 k 的相关系数
            let row_i = phase.row(i).to_vec();
            let row_k = phase.row(k).to_vec();
            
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

#### 3. 多普勒特征计算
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
            
            // FFT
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
            
            // 转换为频率
            let freq_resolution = sampling_rate / num_samples as f64;
            shifts[j] = if max_idx <= num_samples / 2 {
                max_idx as f64 * freq_resolution
            } else {
                (max_idx as i64 - num_samples as i64) as f64 * freq_resolution
            };
        }
        
        // 计算统计量...
    }
}
```

#### 4. 功率谱密度计算
```rust
impl PowerSpectralDensity {
    pub fn from_csi_data(csi_data: &CsiData, fft_size: usize) -> Self {
        // 展平幅度数据
        let flat: Vec<f64> = amplitude.iter().copied().collect();
        
        // 填充或截断到 FFT 大小
        let mut input: Vec<Complex64> = flat
            .iter()
            .take(fft_size)
            .map(|&x| Complex64::new(x, 0.0))
            .collect();
        while input.len() < fft_size {
            input.push(Complex64::new(0.0, 0.0));
        }
        
        // FFT
        let mut fft_planner = FftPlanner::new();
        let fft = fft_planner.plan_fft_forward(fft_size);
        fft.process(&mut input);
        
        // 计算功率谱
        let mut psd = Array1::zeros(fft_size);
        for (i, val) in input.iter().enumerate() {
            psd[i] = val.norm_sqr() / fft_size as f64;
        }
        
        // 计算频谱统计量（质心、带宽等）...
    }
}
```

### 配置参数

```rust
pub struct FeatureExtractorConfig {
    pub fft_size: usize,              // PSD FFT 大小，默认 128
    pub sampling_rate: f64,           // 多普勒采样率，默认 1000.0
    pub min_doppler_history: usize,   // 最小历史长度，默认 10
    pub enable_doppler: bool,         // 启用多普勒，默认 true
}
```

---

## 关键代码路径与文件引用

### 本文件关键组件

| 组件 | 行号 | 功能 |
|------|------|------|
| `AmplitudeFeatures` | 14-74 | 幅度特征结构 |
| `PhaseFeatures` | 76-200 | 相位特征结构 |
| `CorrelationFeatures` | 202-304 | 相关性特征结构 |
| `DopplerFeatures` | 306-415 | 多普勒特征结构 |
| `PowerSpectralDensity` | 417-534 | PSD 特征结构 |
| `CsiFeatures` | 536-559 | 完整特征集合 |
| `FeatureExtractor` | 607-700 | 特征提取器 |

### 模块导出 (lib.rs)
```rust
pub use features::{
    AmplitudeFeatures, CsiFeatures, CorrelationFeatures, 
    DopplerFeatures, FeatureExtractor, FeatureExtractorConfig, 
    PhaseFeatures, PowerSpectralDensity,
};
```

### 调用关系
```
features.rs
  ├── 依赖 csi_processor::CsiData (输入)
  ├── 被 lib.rs 导出为公共 API
  ├── 被 motion.rs 使用 (特征输入)
  └── 被 bvp.rs 使用 (时序特征)
```

---

## 依赖与外部交互

### 直接依赖
| 依赖 | 用途 |
|------|------|
| `chrono` | 时间戳处理 |
| `ndarray` | 多维数组操作 |
| `num_complex` | 复数运算 |
| `rustfft` | FFT 计算 |
| `serde` | 序列化支持 |

### 内部模块依赖
```
features.rs
  └── use crate::csi_processor::CsiData
```

### 数据流
```
原始 CSI → CsiProcessor → CsiData → FeatureExtractor → CsiFeatures → ML Model
                ↓                                        ↓
         (预处理/清洗)                          (多维度特征)
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 性能瓶颈：嵌套循环
**风险**：幅度/相位特征计算使用嵌套循环，大数据量时性能差
**代码位置**：第 40-56 行（幅度均值计算）
**建议**：使用 `ndarray` 的轴迭代或 `rayon` 并行化

#### 2. 多普勒特征仅使用第一天线
**风险**：`DopplerFeatures::from_csi_history` 只使用 `amplitude[[0, j]]`
**代码位置**：第 343-346 行
**影响**：未利用多天线多样性，可能丢失信息
**建议**：添加多天线聚合策略（平均、最大、或注意力加权）

#### 3. PSD 频率分辨率限制
**风险**：`fft_size` 固定为 128，频率分辨率可能不足
**计算**：频率分辨率 = bandwidth / fft_size
对于 20 MHz 带宽：20MHz / 128 ≈ 156 kHz/分箱
**建议**：根据应用需求支持自适应 FFT 大小

#### 4. 相位梯度边界处理
**风险**：`gradient` 数组长度比 `difference` 少 1，边界处理简单
**代码位置**：第 133-141 行
**建议**：添加更健壮的边界填充策略

### 边界条件处理

| 边界条件 | 当前处理 | 评估 |
|----------|----------|------|
| 空历史数据 | 返回 `empty()` | ✅ 良好 |
| 历史数据不足 | 返回 `empty_with_size()` | ✅ 良好 |
| 单样本历史 | 返回空多普勒特征 | ✅ 良好 |
| 相位数据 < 3 点 | gradient 返回 `[0.0]` | ⚠️ 需改进 |

### 改进建议

#### 1. 性能优化
```rust
// 当前：手动循环计算均值
for j in 0..ncols {
    for i in 0..nrows { sum += ... }
    mean[j] = sum / nrows;
}

// 建议：使用 ndarray 的 mean_axis
let mean = amplitude.mean_axis(Axis(0)).unwrap();
```

#### 2. 特征工程增强
- **时序特征**：添加滑动窗口统计（移动平均、移动方差）
- **频域特征**：添加梅尔频谱特征（Mel-spectrogram）
- **空间特征**：添加子载波间相关性
- **熵特征**：添加谱熵、近似熵等复杂度指标

#### 3. 配置灵活性
```rust
pub struct FeatureExtractorConfig {
    // 现有字段...
    
    // 新增
    pub amplitude_feature_weights: Vec<f64>,
    pub phase_feature_weights: Vec<f64>,
    pub enable_temporal_features: bool,
    pub window_sizes: Vec<usize>, // 多尺度分析
}
```

#### 4. 特征选择/降维
- 添加 PCA 降维支持
- 实现基于互信息的特征选择
- 支持特征重要性评估

#### 5. 数值稳定性
- 添加 NaN/Inf 检查
- 实现异常值鲁棒的统计量（如中位数代替均值）
- 添加数值范围裁剪

### 测试覆盖分析

当前测试：
- ✅ 幅度特征维度验证
- ✅ 相位特征维度验证
- ✅ 相关性矩阵对称性
- ✅ PSD 特征值范围
- ✅ 多普勒特征维度
- ✅ 完整提取流程
- ✅ 历史数据不足处理

建议添加：
- 特征数值正确性验证（与参考实现对比）
- 大规模数据性能测试
- 不同 WiFi 标准数据测试
- 特征稳定性测试（噪声敏感性）

### 参考实现对比
建议与以下实现进行对比验证：
- Widar 2.0/3.0 官方实现
- CSI Tool (Linux 802.11n CSI Tool)
- Nexmon CSI Extractor
