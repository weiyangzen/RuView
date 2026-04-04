# Fresnel (菲涅尔区) 模块研究文档

## 1. 场景与职责

### 1.1 使用场景
Fresnel 模块实现了 WiFi 感知中的菲涅尔区模型，主要用于：

- **呼吸检测**：利用胸部微小位移（5-10mm）在菲涅尔区边界产生的可测量相位变化
- **距离估计**：通过多子载波观测求解发射器-人体-接收器几何距离
- **生命体征监测**：区分呼吸（周期性小位移）与其他运动（如行走）

### 1.2 物理背景
在 5 GHz WiFi（λ ≈ 60mm）下，成人呼吸时的胸部位移（4-12mm）是波长的一个显著分数。当胸部穿过菲涅尔区边界时，会产生可测量的相位和幅度变化。

### 1.3 核心职责
1. **菲涅尔几何建模**：计算菲涅尔区半径和相位变化
2. **呼吸置信度评估**：判断信号变化是否符合呼吸特征
3. **呼吸率估计**：基于自相关和菲涅尔模型联合估计
4. **几何距离求解**：从多子载波观测反演 TX-body-RX 距离

## 2. 功能点目的

### 2.1 `FresnelGeometry` - 菲涅尔几何
**目的**：封装 TX-body-RX 几何配置

**核心方法**：
| 方法 | 公式 | 用途 |
|------|------|------|
| `wavelength()` | λ = c / f | 计算波长 |
| `fresnel_radius(n)` | F_n = √(n·λ·d1·d2/(d1+d2)) | 第 n 菲涅尔区半径 |
| `phase_change(Δd)` | ΔΦ = 2π·2Δd/λ | 位移引起的相位变化 |
| `expected_amplitude_variation(Δd)` | \|sin(ΔΦ/2)\| | 预期幅度变化 |

### 2.2 `FresnelBreathingEstimator` - 呼吸估计器
**目的**：基于菲涅尔模型估计呼吸率

**算法流程**：
1. 信号去均值（移除 DC）
2. 自相关计算寻找周期性
3. 菲涅尔置信度评估（幅度变化是否在呼吸范围）
4. 联合置信度计算

### 2.3 `solve_fresnel_geometry` - 几何求解
**目的**：从多子载波观测估计 TX-body 和 body-RX 距离

**数学方法**：
- 使用 NeumannSolver 求解超定线性系统
- Tikhonov 正则化（λ = 0.5 × Σ(1/w²)）
- 约束解在有效范围内

## 3. 具体技术实现

### 3.1 菲涅尔区半径计算

```rust
impl FresnelGeometry {
    /// 第 n 菲涅尔区半径
    /// F_n = sqrt(n * λ * d1 * d2 / (d1 + d2))
    pub fn fresnel_radius(&self, n: u32) -> f64 {
        let lambda = self.wavelength();
        let d1 = self.d_tx_body;
        let d2 = self.d_body_rx;
        (n as f64 * lambda * d1 * d2 / (d1 + d2)).sqrt()
    }

    /// 波长
    pub fn wavelength(&self) -> f64 {
        SPEED_OF_LIGHT / self.frequency  // 2.998e8 / f
    }
}
```

### 3.2 相位变化计算

```rust
/// 小位移引起的相位变化
/// ΔΦ = 2π * 2Δd / λ
/// 因子 2 是因为反射路径往返
pub fn phase_change(&self, displacement_m: f64) -> f64 {
    2.0 * PI * 2.0 * displacement_m / self.wavelength()
}

/// 预期幅度变化
/// 当反射点穿过菲涅尔区边界时，幅度变化为 |sin(ΔΦ/2)|
pub fn expected_amplitude_variation(&self, displacement_m: f64) -> f64 {
    let delta_phi = self.phase_change(displacement_m);
    (delta_phi / 2.0).sin().abs()
}
```

### 3.3 呼吸置信度评估

```rust
impl FresnelBreathingEstimator {
    /// 典型成人胸部位移范围: 4-12mm (0.004-0.012 m)
    pub fn new(geometry: FresnelGeometry) -> Self {
        Self {
            geometry,
            min_displacement: 0.003,   // 3mm
            max_displacement: 0.015,   // 15mm
        }
    }

    /// 评估观察到的幅度变化是否符合呼吸特征
    pub fn breathing_confidence(&self, observed_variation: f64) -> f64 {
        let min_expected = self.geometry.expected_amplitude_variation(self.min_displacement);
        let max_expected = self.geometry.expected_amplitude_variation(self.max_displacement);
        
        let (low, high) = if min_expected < max_expected {
            (min_expected, max_expected)
        } else {
            (max_expected, min_expected)
        };

        if observed_variation >= low && observed_variation <= high {
            1.0  // 在预期范围内
        } else if observed_variation < low {
            (observed_variation / low).clamp(0.0, 1.0)
        } else {
            (high / observed_variation).clamp(0.0, 1.0)
        }
    }
}
```

### 3.4 呼吸率估计

```rust
pub fn estimate_breathing_rate(
    &self,
    amplitude_signal: &[f64],
    sample_rate: f64,
) -> Result<BreathingEstimate, FresnelError> {
    // 1. 去均值
    let mean = amplitude_signal.iter().sum::<f64>() / amplitude_signal.len() as f64;
    let centered: Vec<f64> = amplitude_signal.iter().map(|x| x - mean).collect();

    // 2. 自相关寻找周期性
    // 呼吸频率范围: 6-40 BPM → 周期 1.5-10 秒
    let max_lag = (sample_rate * 10.0) as usize;  // 10 秒
    let min_lag = (sample_rate * 1.5) as usize;   // 1.5 秒
    
    let mut best_lag = min_lag;
    let mut best_corr = f64::NEG_INFINITY;
    let norm = centered.iter().map(|x| x * x).sum::<f64>();

    for lag in min_lag..max_lag {
        let mut corr = 0.0;
        for i in 0..(centered.len() - lag) {
            corr += centered[i] * centered[i + lag];
        }
        corr /= norm;
        
        if corr > best_corr {
            best_corr = corr;
            best_lag = lag;
        }
    }

    // 3. 计算呼吸率
    let period_seconds = best_lag as f64 / sample_rate;
    let rate_bpm = 60.0 / period_seconds;

    // 4. 菲涅尔置信度
    let amp_var = amplitude_variation(&centered);
    let fresnel_conf = self.breathing_confidence(amp_var);

    // 5. 联合置信度 (40% 菲涅尔 + 60% 自相关)
    let confidence = fresnel_conf * 0.4 + best_corr.max(0.0).min(1.0) * 0.6;

    Ok(BreathingEstimate {
        rate_bpm,
        confidence,
        period_seconds,
        autocorrelation_peak: best_corr,
        fresnel_confidence: fresnel_conf,
        amplitude_variation: amp_var,
    })
}
```

### 3.5 几何距离求解

```rust
/// 从多子载波观测求解 d1 (TX→body) 和 d2 (body→RX)
pub fn solve_fresnel_geometry(
    observations: &[(f32, f32)],  // (波长, 观测幅度变化)
    d_total: f32,                 // 已知的 TX-RX 总距离
) -> Option<(f32, f32)> {
    let n = observations.len();
    if n < 3 {
        return None;  // 至少需要 3 个观测
    }

    // 收集系数
    let inv_w_sq_sum: f32 = observations.iter().map(|(w, _)| 1.0 / (w * w)).sum();
    let a_over_w_sum: f32 = observations.iter().map(|(w, a)| a / w).sum();

    // Tikhonov 正则化
    let lambda = 0.5 * inv_w_sq_sum;
    let a00 = inv_w_sq_sum + lambda;
    let a11 = inv_w_sq_sum + lambda;
    let a01 = -inv_w_sq_sum;

    // 构建 CSR 矩阵
    let ata = CsrMatrix::<f32>::from_coo(
        2, 2,
        vec![(0, 0, a00), (0, 1, a01), (1, 0, a01), (1, 1, a11)],
    );
    let atb = vec![a_over_w_sum, -a_over_w_sum];

    // 使用 NeumannSolver 求解
    let solver = NeumannSolver::new(1e-5, 300);
    match solver.solve(&ata, &atb) {
        Ok(result) => {
            let d1 = result.solution[0].abs().clamp(0.1, d_total - 0.1);
            let d2 = (d_total - d1).clamp(0.1, d_total - 0.1);
            Some((d1, d2))
        }
        Err(_) => None,
    }
}
```

### 3.6 关键数据结构

```rust
/// 菲涅尔几何配置
pub struct FresnelGeometry {
    pub d_tx_body: f64,    // TX 到人体距离 (m)
    pub d_body_rx: f64,    // 人体到 RX 距离 (m)
    pub frequency: f64,    // 载波频率 (Hz)
}

/// 呼吸估计结果
pub struct BreathingEstimate {
    pub rate_bpm: f64,              // 呼吸率 (次/分钟)
    pub confidence: f64,            // 综合置信度 (0-1)
    pub period_seconds: f64,        // 周期 (秒)
    pub autocorrelation_peak: f64,  // 自相关峰值
    pub fresnel_confidence: f64,    // 菲涅尔置信度
    pub amplitude_variation: f64,   // 观测幅度变化
}

/// 菲涅尔错误类型
pub enum FresnelError {
    InvalidDistance,      // 距离必须为正
    InvalidFrequency,     // 频率必须为正
    InsufficientData,     // 数据不足
    NoSignal,             // 无信号（零方差）
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块位置
- **主文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/fresnel.rs`
- **模块导出**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/lib.rs` (第 38 行)

### 4.2 函数调用链

```
lib.rs::pub mod fresnel
    └── fresnel.rs
        ├── FresnelGeometry (行 20-77)
        │   ├── new() (行 32-44)
        │   ├── wavelength() (行 47-49)
        │   ├── fresnel_radius() (行 54-59)
        │   ├── phase_change() (行 65-67)
        │   └── expected_amplitude_variation() (行 73-76)
        ├── FresnelBreathingEstimator (行 80-206)
        │   ├── new() (行 88-98)
        │   ├── breathing_confidence() (行 105-125)
        │   └── estimate_breathing_rate() (行 131-205)
        ├── solve_fresnel_geometry() (行 248-288)
        │   └── NeumannSolver::solve()
        └── amplitude_variation() (行 226-233)
```

### 4.3 测试覆盖

| 测试函数 | 行号 | 测试目的 |
|---------|------|---------|
| `test_wavelength` | 344-348 | 5 GHz 波长计算 |
| `test_fresnel_radius` | 351-359 | 菲涅尔区半径公式 |
| `test_phase_change_from_displacement` | 362-370 | 相位变化计算 |
| `test_amplitude_variation_breathing_range` | 373-382 | 呼吸范围幅度变化 |
| `test_breathing_confidence` | 385-397 | 置信度评估 |
| `test_breathing_rate_estimation` | 400-429 | 完整呼吸率估计 |
| `test_invalid_geometry` | 432-436 | 无效参数处理 |
| `test_insufficient_data` | 439-447 | 数据不足处理 |
| `fresnel_geometry_insufficient_obs` | 295-299 | 几何求解观测不足 |
| `fresnel_geometry_returns_valid_distances` | 302-315 | 几何求解有效性 |

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 crate | 用途 | 版本来源 |
|-----------|------|---------|
| `ruvector_solver::NeumannSolver` | 线性系统求解 | workspace |
| `ruvector_solver::types::CsrMatrix` | 稀疏矩阵 | workspace |

### 5.2 内部依赖

- 无直接内部 crate 依赖

### 5.3 被调用方

```rust
// lib.rs 中公开导出
pub mod fresnel;

// 被以下模块潜在使用：
// - 上层应用代码（呼吸监测、生命体征检测）
```

### 5.4 依赖关系图

```
fresnel.rs
├── ruvector_solver (NeumannSolver, CsrMatrix)
└── std::f64::consts::PI
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 几何求解失败 | 中 | NeumannSolver 可能不收敛 |
| 观测不足 | 低 | 少于 3 个子载波无法求解几何 |
| 信号过弱 | 中 | 零方差信号导致除零 |
| 距离约束 | 低 | 解被强制限制在 (0.1, d_total-0.1) |

### 6.2 边界条件

1. **呼吸频率范围**: 6-40 BPM（周期 1.5-10 秒）
2. **胸部位移范围**: 3-15mm（可配置）
3. **最小样本数**: 10 个样本用于呼吸估计
4. **最小观测数**: 3 个子载波用于几何求解
5. **频率范围**: 支持任意正频率（典型 2.4/5 GHz）

### 6.3 性能特征

- **呼吸估计**: O(n_samples × max_lag)
  - n_samples: 信号长度
  - max_lag: 最大延迟（约 10×采样率）
- **几何求解**: O(1)（固定 2×2 矩阵）

### 6.4 改进建议

1. **算法优化**
   ```rust
   // 当前：线性搜索最佳延迟
   for lag in min_lag..max_lag { ... }
   
   // 建议：使用 FFT 加速自相关
   // 或使用峰值检测减少搜索范围
   ```

2. **多模态呼吸检测**
   ```rust
   // 添加对异常呼吸模式的支持
   pub enum BreathingPattern {
       Normal,      // 正常呼吸
       Apnea,       // 呼吸暂停
       Tachypnea,   // 呼吸急促
       Bradypnea,   // 呼吸缓慢
   }
   
   impl FresnelBreathingEstimator {
       pub fn classify_pattern(&self, signal: &[f64]) -> BreathingPattern {
           // 基于统计特征分类
       }
   }
   ```

3. **自适应阈值**
   ```rust
   // 根据环境噪声动态调整位移范围
   pub fn adapt_displacement_range(&mut self, noise_level: f64) {
       self.min_displacement = 0.003 * noise_level;
       self.max_displacement = 0.015 * noise_level;
   }
   ```

4. **多目标支持**
   ```rust
   // 支持多个人体目标
   pub struct MultiTargetFresnelEstimator {
       estimators: Vec<FresnelBreathingEstimator>,
   }
   ```

5. **实时处理优化**
   ```rust
   // 增量式自相关计算
   pub struct IncrementalBreathingEstimator {
       buffer: VecDeque<f64>,
       running_stats: RunningStatistics,
   }
   ```

6. **数值稳定性增强**
   ```rust
   // 添加对极端情况的保护
   if norm < 1e-15 {
       return Err(FresnelError::NoSignal);
   }
   ```

### 6.5 参考论文

- **FarSense**: "Pushing the Range Limit of WiFi-based Respiration Sensing with CSI Ratio of Two Antennas" (MobiCom 2019)
  - 菲涅尔区模型在呼吸检测中的应用
  
- **Wi-Sleep**: "Contactless Sleep Staging via WiFi Signal" (UbiComp 2021)
  - 使用菲涅尔模型进行睡眠阶段分类

### 6.6 物理常数

```rust
pub const SPEED_OF_LIGHT: f64 = 2.998e8;  // m/s

// 典型 WiFi 频率对应的波长
// 2.4 GHz → λ ≈ 125 mm
// 5.0 GHz → λ ≈ 60 mm
// 5.8 GHz → λ ≈ 52 mm
```
