# Fresnel Zone (菲涅尔区) 模块研究文档

## 场景与职责

Fresnel 模块实现了基于菲涅尔区理论的 WiFi 信号传播模型，专门用于建模人体微小位移（如呼吸引起的胸部运动）对 WiFi 信号的影响。该模块是 FarSense、Wi-Sleep 等呼吸监测系统的理论基础。

### 核心职责
1. **菲涅尔区几何建模**：计算给定配置的菲涅尔区半径
2. **相位变化预测**：根据位移计算预期相位变化
3. **幅度变化预测**：根据位移计算预期幅度变化
4. **呼吸率估计**：基于自相关和菲涅尔模型验证的呼吸频率检测
5. **几何参数反演**：从多子载波观测求解 TX-body-RX 距离

### 应用场景
- 非接触式呼吸监测
- 睡眠质量评估
- 生理信号检测（心跳、呼吸）
- 微小运动检测
- 室内定位辅助

### 物理背景

#### 菲涅尔区定义
菲涅尔区是以 TX-RX 连线为轴的一系列椭球区域，第 n 个菲涅尔区的边界满足：
```
路径差 = n * λ / 2
```

#### 菲涅尔区半径公式
```
F_n = sqrt(n * λ * d1 * d2 / (d1 + d2))

其中:
- λ: 波长
- d1: TX 到反射点距离
- d2: 反射点到 RX 距离
```

#### 呼吸检测原理
- 5 GHz WiFi 波长约 60mm
- 成人呼吸时胸部位移 4-12mm
- 位移占波长比例显著，产生可检测的相位/幅度变化

---

## 功能点目的

### 1. `FresnelGeometry` - 菲涅尔几何结构
**目的**：描述 TX-body-RX 配置的物理几何

**字段**：
| 字段 | 类型 | 说明 |
|------|------|------|
| `d_tx_body` | `f64` | TX 到人体反射点距离 (m) |
| `d_body_rx` | `f64` | 人体反射点到 RX 距离 (m) |
| `frequency` | `f64` | 载波频率 (Hz) |

**方法**：
- `wavelength()`: 计算波长 λ = c / f
- `fresnel_radius(n)`: 计算第 n 菲涅尔区半径
- `phase_change(Δd)`: 计算位移 Δd 引起的相位变化
- `expected_amplitude_variation(Δd)`: 计算预期幅度变化

### 2. `FresnelBreathingEstimator` - 呼吸估计器
**目的**：基于菲涅尔模型估计呼吸率

**核心方法**：
- `breathing_confidence(variation)`: 根据幅度变化计算呼吸置信度
- `estimate_breathing_rate(signal, sample_rate)`: 估计呼吸率 (BPM)

**算法流程**：
1. 移除直流分量（中心化信号）
2. 计算自相关寻找周期性
3. 在呼吸频率范围内（6-40 BPM）搜索峰值
4. 结合菲涅尔模型验证置信度

### 3. `solve_fresnel_geometry` - 几何反演
**目的**：从多子载波观测反演 TX-body 和 body-RX 距离

**数学模型**：
```
对于多个波长 λ_i 的观测，建立线性方程组:
A * [d1, d2]^T = b

使用 Tikhonov 正则化求解:
(A^T A + λI) x = A^T b
```

**求解器**：`ruvector_solver::NeumannSolver`（Neumann 级数迭代）

---

## 具体技术实现

### 关键流程：呼吸率估计

```rust
pub fn estimate_breathing_rate(
    &self,
    amplitude_signal: &[f64],
    sample_rate: f64,
) -> Result<BreathingEstimate, FresnelError> {
    // 1. 参数验证
    if amplitude_signal.len() < 10 { ... }
    if sample_rate <= 0.0 { ... }
    
    // 2. 移除直流分量
    let mean = amplitude_signal.iter().sum::<f64>() / amplitude_signal.len() as f64;
    let centered: Vec<f64> = amplitude_signal.iter().map(|x| x - mean).collect();
    
    // 3. 计算自相关
    let n = centered.len();
    let max_lag = (sample_rate * 10.0) as usize;  // 6 BPM 下限
    let min_lag = (sample_rate * 1.5) as usize;   // 40 BPM 上限
    
    let mut best_lag = min_lag;
    let mut best_corr = f64::NEG_INFINITY;
    let norm = centered.iter().map(|x| x * x).sum::<f64>();
    
    for lag in min_lag..max_lag {
        let mut corr = 0.0;
        for i in 0..(n - lag) {
            corr += centered[i] * centered[i + lag];
        }
        corr /= norm;
        
        if corr > best_corr {
            best_corr = corr;
            best_lag = lag;
        }
    }
    
    // 4. 计算呼吸率
    let period_seconds = best_lag as f64 / sample_rate;
    let rate_bpm = 60.0 / period_seconds;
    
    // 5. 菲涅尔置信度
    let amp_var = amplitude_variation(&centered);
    let fresnel_conf = self.breathing_confidence(amp_var);
    
    // 6. 综合置信度
    let confidence = fresnel_conf * 0.4 + autocorr_conf * 0.6;
    
    Ok(BreathingEstimate { ... })
}
```

### 技术细节

#### 1. 相位变化计算
```rust
pub fn phase_change(&self, displacement_m: f64) -> f64 {
    // 反射路径变化 = 2 * Δd (来回)
    // 相位变化 = 2π * 路径变化 / 波长
    2.0 * PI * 2.0 * displacement_m / self.wavelength()
}
```

**示例**：
- 5 GHz WiFi (λ = 60mm)
- 5mm 胸部位移
- 相位变化 = 2π × 2 × 5 / 60 ≈ 1.05 rad ≈ 60°

#### 2. 幅度变化模型
```rust
pub fn expected_amplitude_variation(&self, displacement_m: f64) -> f64 {
    let delta_phi = self.phase_change(displacement_m);
    // 信号幅度随 |sin(ΔΦ/2)| 变化
    (delta_phi / 2.0).sin().abs()
}
```

**物理意义**：当反射点跨越菲涅尔区边界时，信号幅度呈正弦变化。

#### 3. 呼吸置信度计算
```rust
pub fn breathing_confidence(&self, observed_amplitude_variation: f64) -> f64 {
    // 预期呼吸位移范围: 3-15mm
    let min_expected = self.geometry.expected_amplitude_variation(0.003);
    let max_expected = self.geometry.expected_amplitude_variation(0.015);
    
    if observed_amplitude_variation >= low && observed_amplitude_variation <= high {
        1.0  // 在预期范围内
    } else if observed_amplitude_variation < low {
        (observed_amplitude_variation / low).clamp(0.0, 1.0)
    } else {
        (high / observed_amplitude_variation).clamp(0.0, 1.0)
    }
}
```

#### 4. 几何反演求解
```rust
pub fn solve_fresnel_geometry(
    observations: &[(f32, f32)],  // (波长, 观测幅度变化)
    d_total: f32,                 // TX-RX 总距离
) -> Option<(f32, f32)> {
    if observations.len() < 3 { return None; }
    
    // 构建正规方程
    let inv_w_sq_sum = observations.iter().map(|(w, _)| 1.0 / (w * w)).sum();
    let a_over_w_sum = observations.iter().map(|(w, a)| a / w).sum();
    
    // Tikhonov 正则化，λ = 0.5 * inv_w_sq_sum
    // 确保 Jacobi 迭代矩阵谱半径 ~0.667
    let lambda = 0.5 * inv_w_sq_sum;
    let a00 = inv_w_sq_sum + lambda;
    let a11 = inv_w_sq_sum + lambda;
    let a01 = -inv_w_sq_sum;
    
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

### 数据结构

```rust
/// 菲涅尔几何配置
pub struct FresnelGeometry {
    pub d_tx_body: f64,      // TX 到人体距离 (m)
    pub d_body_rx: f64,      // 人体到 RX 距离 (m)
    pub frequency: f64,      // 载波频率 (Hz)
}

/// 呼吸估计结果
pub struct BreathingEstimate {
    pub rate_bpm: f64,               // 呼吸率 (次/分钟)
    pub confidence: f64,             // 综合置信度 (0-1)
    pub period_seconds: f64,         // 呼吸周期 (秒)
    pub autocorrelation_peak: f64,   // 自相关峰值
    pub fresnel_confidence: f64,     // 菲涅尔模型置信度
    pub amplitude_variation: f64,    // 观测幅度变化
}

/// 菲涅尔计算错误
pub enum FresnelError {
    InvalidDistance,      // 距离必须为正
    InvalidFrequency,     // 频率必须为正
    InsufficientData { needed: usize, got: usize },
    NoSignal,             // 零方差（无信号）
}
```

---

## 关键代码路径与文件引用

### 本文件关键组件

| 组件 | 行号 | 功能 |
|------|------|------|
| `SPEED_OF_LIGHT` | 17 | 光速常量 2.998e8 m/s |
| `FresnelGeometry` | 20-77 | 菲涅尔几何结构 |
| `FresnelBreathingEstimator` | 80-206 | 呼吸估计器 |
| `BreathingEstimate` | 209-223 | 估计结果结构 |
| `solve_fresnel_geometry` | 248-288 | 几何反演函数 |
| `FresnelError` | 319-332 | 错误类型 |

### 模块导出 (lib.rs)
```rust
pub mod fresnel;
// 注意：当前 lib.rs 中没有 re-export fresnel 的具体类型
```

### 调用关系
```
fresnel.rs
  ├── 被 lib.rs 导出为子模块
  ├── 依赖 ruvector_solver::NeumannSolver
  └── 可能被上层呼吸监测应用调用
```

---

## 依赖与外部交互

### 直接依赖
| 依赖 | 用途 |
|------|------|
| `ruvector_solver::neumann::NeumannSolver` | 线性方程组求解 |
| `ruvector_solver::types::CsrMatrix` | 稀疏矩阵存储 |
| `std::f64::consts::PI` | 数学常量 |

### 无内部模块依赖
本模块是独立的物理模型模块，不依赖库内其他信号处理模块。

### 物理参数
| 参数 | 值 | 说明 |
|------|-----|------|
| `SPEED_OF_LIGHT` | 2.998e8 m/s | 光速 |
| 默认频率 | 5.0 GHz | WiFi 5 |
| 默认波长 | ~60 mm | 5 GHz 对应波长 |
| 呼吸位移范围 | 3-15 mm | 成人胸部运动 |
| 呼吸频率范围 | 6-40 BPM | 正常范围 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 单一路径假设
**风险**：模型假设单一反射路径，实际环境多径复杂
**影响**：多径干扰可能导致幅度/相位变化不符合模型
**建议**：结合多径消除技术或统计模型

#### 2. 几何参数敏感性
**风险**：`d_tx_body` 和 `d_body_rx` 需要精确已知
**影响**：几何误差会直接影响呼吸置信度计算
**建议**：使用 `solve_fresnel_geometry` 进行在线校准

#### 3. 运动干扰
**风险**：大幅度身体运动（如翻身）会淹没呼吸信号
**当前处理**：置信度会下降，但可能误判
**建议**：添加运动检测和信号质量评估

#### 4. 自相关计算复杂度
**风险**：O(n²) 的自相关计算，长信号时性能差
**代码位置**：第 172-183 行
**建议**：使用 FFT 加速自相关计算

### 边界条件处理

| 边界条件 | 当前处理 | 评估 |
|----------|----------|------|
| 信号长度 < 10 | 返回 `InsufficientData` | ✅ 良好 |
| 采样率 <= 0 | 返回 `InvalidFrequency` | ✅ 良好 |
| 零方差信号 | 返回 `NoSignal` | ✅ 良好 |
| min_lag >= max_lag | 返回 `InsufficientData` | ✅ 良好 |
| 观测数 < 3 | `solve_fresnel_geometry` 返回 None | ✅ 良好 |

### 改进建议

#### 1. 算法优化
```rust
// 当前：时域自相关 O(n²)
for lag in min_lag..max_lag {
    for i in 0..(n - lag) {
        corr += centered[i] * centered[i + lag];
    }
}

// 建议：FFT 加速 O(n log n)
use rustfft::FftPlanner;
// 计算 IFFT(FFT(signal) * conj(FFT(signal)))
```

#### 2. 多尺度分析
- 添加多分辨率呼吸检测（适应不同呼吸深度）
- 实现呼吸模式分类（正常、急促、暂停）
- 添加心率提取（从呼吸调制中分离）

#### 3. 鲁棒性增强
```rust
pub struct RobustBreathingEstimator {
    // 当前字段...
    
    // 新增
    motion_detector: MotionDetector,  // 运动检测
    quality_filter: QualityFilter,    // 信号质量滤波
    multi_path_cancel: MpcModule,     // 多径消除
}
```

#### 4. 配置灵活性
```rust
pub struct FresnelBreathingConfig {
    pub min_breathing_rate: f64,      // 默认 6 BPM
    pub max_breathing_rate: f64,      // 默认 40 BPM
    pub min_displacement: f64,        // 默认 3 mm
    pub max_displacement: f64,        // 默认 15 mm
    pub confidence_weights: (f64, f64), // (菲涅尔, 自相关)
    pub use_fft_autocorr: bool,       // 使用 FFT 加速
}
```

#### 5. 几何反演改进
- 添加对多人体场景的支持
- 实现增量式几何更新
- 添加几何不确定性量化

### 测试覆盖分析

当前测试：
- ✅ 波长计算
- ✅ 菲涅尔区半径
- ✅ 相位变化计算
- ✅ 幅度变化预测
- ✅ 呼吸置信度
- ✅ 呼吸率估计
- ✅ 无效几何处理
- ✅ 数据不足处理
- ✅ 几何反演（求解器测试）

建议添加：
- 多径环境模拟测试
- 运动干扰场景测试
- 长时间稳定性测试
- 不同体型/年龄参数测试
- 实时性能基准测试

### 参考论文
- **FarSense**: "Pushing the Range Limit of WiFi-based Respiration Sensing" (MobiCom 2019)
- **Wi-Sleep**: "Contactless Sleep Staging via WiFi" (UbiComp 2021)
- **BreathTrack**: 系列呼吸监测研究

### 临床应用考虑
- 呼吸率精度要求：±1 BPM
- 最低检测幅度：2-3 mm
- 响应延迟：< 10 秒
- 连续监测稳定性：> 8 小时
