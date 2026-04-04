# filter.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/filter.rs`
- **大小**: 15,452 bytes
- **所属 crate**: `ruv-neural-signal`
- **模块角色**: 数字滤波器实现（IIR 滤波器）

---

## 1. 场景与职责

### 1.1 核心职责
`filter.rs` 实现用于神经信号处理的数字 IIR 滤波器，包括：
- **带通滤波器 (BandpassFilter)**: 提取特定频带信号
- **陷波滤波器 (NotchFilter)**: 消除工频干扰（50/60 Hz）
- **高通滤波器 (HighpassFilter)**: 消除基线漂移
- **低通滤波器 (LowpassFilter)**: 消除高频噪声

### 1.2 技术特点
- **Butterworth 响应**: 最大平坦幅度响应
- **SOS (Second-Order Sections) 形式**: 数值稳定性优化
- **零相位滤波 (filtfilt)**: 前向-后向处理消除相位失真
- **双线性变换**: 模拟到数字域转换

### 1.3 应用场景
- 神经信号频带提取（Delta, Theta, Alpha, Beta, Gamma）
- 工频噪声抑制
- 基线漂移消除
- 抗混叠预处理

### 1.4 在系统架构中的位置
```
原始信号 → [filter.rs 预处理] → artifact.rs / connectivity.rs / spectral.rs
                ↑
    被 hilbert.rs, preprocessing.rs 等模块调用
```

---

## 2. 功能点目的

### 2.1 Butterworth IIR 滤波器设计
**目的**: 提供最大平坦幅度响应的数字滤波

**特点**:
- 通带内无纹波
- 单调递减的频率响应
- 适中的滚降速率（-20n dB/decade，n 为阶数）

### 2.2 二阶节 (SOS) 实现
**目的**: 提高数值稳定性

**原理**: 将高阶滤波器分解为多个二阶节的级联
```
H(z) = H1(z) * H2(z) * ... * Hn(z)
```

**优势**:
- 避免高阶多项式系数敏感性
- 降低量化误差累积
- 便于实现零相位滤波

### 2.3 零相位滤波 (filtfilt)
**目的**: 消除 IIR 滤波器的非线性相位失真

**实现**:
1. 正向通过滤波器
2. 时间反转
3. 反向通过滤波器
4. 再次时间反转

**效果**: 幅度响应平方，相位响应抵消为零

### 2.4 陷波滤波器
**目的**: 精确消除特定频率（如 50/60 Hz 工频干扰）

**设计参数**:
- 中心频率 (center_hz): 50.0 或 60.0
- 带宽 (bandwidth_hz): 通常 2.0 Hz
- Q 值: Q = f0 / BW

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 信号处理器 trait
pub trait SignalProcessor {
    fn process(&self, signal: &[f64]) -> Vec<f64>;
}

/// 二阶节 (Biquad)
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SecondOrderSection {
    pub b0: f64,
    pub b1: f64,
    pub b2: f64,
    pub a1: f64,
    pub a2: f64,
}

/// 带通滤波器
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct BandpassFilter {
    pub order: usize,
    pub low_hz: f64,
    pub high_hz: f64,
    pub sample_rate: f64,
    hp_sections: Vec<SecondOrderSection>,  // 高通部分
    lp_sections: Vec<SecondOrderSection>,  // 低通部分
}
```

### 3.2 滤波器设计流程

#### Butterworth 极点计算
```rust
fn butterworth_poles(order: usize) -> Vec<(f64, f64)> {
    let mut poles = Vec::new();
    for k in 0..order {
        let theta = PI * (2 * k + order + 1) as f64 / (2 * order) as f64;
        poles.push((theta.cos(), theta.sin()));
    }
    poles
}
```

**原理**: 在 s 平面左半单位圆上均匀分布极点

#### 频率预扭曲 (Pre-warping)
```rust
fn prewarp(freq_hz: f64, sample_rate: f64) -> f64 {
    2.0 * sample_rate * (PI * freq_hz / sample_rate).tan()
}
```

**目的**: 补偿双线性变换的频率畸变

#### 双线性变换
```rust
// 低通 SOS 设计
fn design_lowpass_sos(pole_re: f64, pole_im: f64, wc: f64, fs: f64) -> SecondOrderSection {
    let t = 1.0 / (2.0 * fs);
    
    if pole_im.abs() < 1e-14 {
        // 实极点处理
        let s_re = wc * pole_re;
        let d = 1.0 - s_re * t;
        SecondOrderSection { b0: n/d, b1: n/d, b2: 0.0, a1: -(1.0+s_re*t)/d, a2: 0.0 }
    } else {
        // 共轭复极点对
        let s_re = wc * pole_re;
        let s_im = wc * pole_im;
        let denom = (1.0 - s_re * t).powi(2) + (s_im * t).powi(2);
        // ... 系数计算
    }
}
```

### 3.3 滤波实现

#### 单二阶节处理 (Direct Form II Transposed)
```rust
impl SecondOrderSection {
    fn apply(&self, signal: &[f64]) -> Vec<f64> {
        let mut output = vec![0.0; n];
        let mut w1 = 0.0;  // 状态变量 1
        let mut w2 = 0.0;  // 状态变量 2
        
        for i in 0..n {
            let x = signal[i];
            let y = self.b0 * x + w1;
            w1 = self.b1 * x - self.a1 * y + w2;
            w2 = self.b2 * x - self.a2 * y;
            output[i] = y;
        }
        output
    }
}
```

#### 零相位滤波 (filtfilt)
```rust
fn apply_sos_filtfilt(sections: &[SecondOrderSection], signal: &[f64]) -> Vec<f64> {
    // 正向通过
    let mut result = signal.to_vec();
    for sos in sections {
        result = sos.apply(&result);
    }
    
    // 反转
    result.reverse();
    
    // 反向通过
    for sos in sections {
        result = sos.apply(&result);
    }
    
    // 恢复原始顺序
    result.reverse();
    result
}
```

### 3.4 陷波滤波器设计

```rust
impl NotchFilter {
    pub fn new(center_hz: f64, bandwidth_hz: f64, sample_rate: f64) -> Self {
        let w0 = 2.0 * PI * center_hz / sample_rate;
        let bw = 2.0 * PI * bandwidth_hz / sample_rate;
        let q = w0.sin() / bw;
        let alpha = w0.sin() / (2.0 * q);
        
        let a0 = 1.0 + alpha;
        let section = SecondOrderSection {
            b0: 1.0 / a0,
            b1: -2.0 * w0.cos() / a0,
            b2: 1.0 / a0,
            a1: -2.0 * w0.cos() / a0,
            a2: (1.0 - alpha) / a0,
        };
        // ...
    }
}
```

**传递函数**:
```
H(z) = (1 - 2cos(w0)z^-1 + z^-2) / (1 - 2cos(w0)z^-1 + (1-alpha)z^-2)
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `SignalProcessor` trait | 本文件 | 统一处理器接口 |
| `SecondOrderSection` | 本文件 | 滤波器核心实现 |

### 4.2 调用方
| 调用方 | 路径 | 调用类型 |
|--------|------|----------|
| `artifact.rs` | `src/artifact.rs` | `LowpassFilter`, `HighpassFilter`, `BandpassFilter` |
| `connectivity.rs` | `src/connectivity.rs` | `BandpassFilter` |
| `hilbert.rs` | `src/hilbert.rs` | 无直接调用（频域处理） |
| `preprocessing.rs` | `src/preprocessing.rs` | `NotchFilter`, `BandpassFilter` |
| `pipeline.rs` | `ruv-neural-cli/src/commands/pipeline.rs` | `BandpassFilter` |

### 4.3 关键代码行

**Butterworth 极点计算** (行 79-86):
```rust
fn butterworth_poles(order: usize) -> Vec<(f64, f64)> {
    let mut poles = Vec::new();
    for k in 0..order {
        let theta = PI * (2 * k + order + 1) as f64 / (2 * order) as f64;
        poles.push((theta.cos(), theta.sin()));
    }
    poles
}
```

**预扭曲公式** (行 89-91):
```rust
fn prewarp(freq_hz: f64, sample_rate: f64) -> f64 {
    2.0 * sample_rate * (PI * freq_hz / sample_rate).tan()
}
```

**Direct Form II Transposed** (行 32-47):
```rust
let y = self.b0 * x + w1;
w1 = self.b1 * x - self.a1 * y + w2;
w2 = self.b2 * x - self.a2 * y;
```

**带通级联结构** (行 244-247):
```rust
pub fn apply(&self, signal: &[f64]) -> Vec<f64> {
    let hp_out = apply_sos_filtfilt(&self.hp_sections, signal);
    apply_sos_filtfilt(&self.lp_sections, &hp_out)
}
```

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖
| crate | 用途 |
|-------|------|
| `serde` | 滤波器参数序列化/反序列化 |

### 5.2 公共 API
```rust
// Trait
pub trait SignalProcessor {
    fn process(&self, signal: &[f64]) -> Vec<f64>;
}

// 滤波器类型
pub struct BandpassFilter { ... }
pub struct NotchFilter { ... }
pub struct HighpassFilter { ... }
pub struct LowpassFilter { ... }
pub struct SecondOrderSection { ... }

// 方法
impl BandpassFilter {
    pub fn new(order: usize, low_hz: f64, high_hz: f64, sample_rate: f64) -> Self;
    pub fn apply(&self, signal: &[f64]) -> Vec<f64>;
}

impl SignalProcessor for BandpassFilter {
    fn process(&self, signal: &[f64]) -> Vec<f64> { self.apply(signal) }
}
```

### 5.3 设计模式
- **Strategy Pattern**: `SignalProcessor` trait 允许统一处理不同滤波器
- **Builder Pattern**: 滤波器通过 `new()` 构建，参数明确

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 状态初始化 | 每次滤波状态变量初始化为 0 | 瞬态响应影响信号起始段 |
| 无稳定性检查 | 设计时未验证极点是否在单位圆内 | 极端参数可能导致不稳定 |
| 固定滤波器阶数 | 阶数参数化但未验证合理性 | 过高阶数导致数值问题 |
| 无增益归一化 | Butterworth 直流增益未精确归一化 | 通带幅度可能偏离 1.0 |

### 6.2 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 空信号 | `apply_sos_filtfilt` 返回空 Vec |
| 截止频率 = 0 | 预扭曲公式可能产生数值问题 |
| 截止频率 > Nyquist | 未明确检查，可能产生意外行为 |
| 阶数 = 0 | 未明确禁止，可能产生空级联 |

### 6.3 改进建议

#### 高优先级
1. **瞬态处理**: 实现信号扩展（如镜像扩展）减少边界效应
   ```rust
   fn pad_signal(signal: &[f64], pad_len: usize) -> Vec<f64> {
       // 镜像扩展或常数扩展
   }
   ```

2. **参数验证**: 添加滤波器参数合理性检查
   ```rust
   pub fn new(order: usize, low_hz: f64, high_hz: f64, sample_rate: f64) -> Result<Self, Error> {
       if low_hz >= high_hz { return Err(...); }
       if high_hz >= sample_rate / 2.0 { return Err(...); }
       if order == 0 { return Err(...); }
       // ...
   }
   ```

3. **增益归一化**: 确保通带增益精确为 1.0
   ```rust
   // 在滤波器设计后测量直流增益并归一化
   let dc_gain = estimate_dc_gain(&sections);
   for sos in &mut sections { sos.normalize(dc_gain); }
   ```

#### 中优先级
4. **FIR 选项**: 添加线性相位 FIR 滤波器作为替代
5. **自适应陷波**: 支持跟踪工频漂移的自适应陷波
6. **级联优化**: 根据极点位置优化 SOS 排序

#### 低优先级
7. **SIMD 加速**: 使用 SIMD 加速滤波运算
8. **多速率处理**: 支持抽取/插值的多速率滤波

### 6.4 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| 滤波器设计 | O(order) | O(order) | 一次性开销 |
| 单 SOS 应用 | O(N) | O(N) | N = 信号长度 |
| filtfilt (完整) | O(order * N) | O(N) | 正向+反向各 order 个 SOS |
| 带通 filtfilt | O(2 * order * N) | O(N) | 高通+低通级联 |

### 6.5 测试覆盖

当前测试 (行 387-511):
- `bandpass_passes_correct_frequency`: 带通通带测试
- `bandpass_rejects_out_of_band`: 带带阻带测试
- `notch_removes_target_frequency`: 陷波效果测试
- `lowpass_passes_low_frequency`: 低通测试
- `highpass_passes_high_frequency`: 高通测试
- `empty_signal_returns_empty`: 空信号处理

**测试缺口**:
- 相位响应测试（验证零相位特性）
- 数值稳定性测试（高阶滤波器）
- 边界效应测试
- 不同采样率测试

---

## 7. 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 滤波器理论实现清晰，注释充分 |
| 可维护性 | ★★★★☆ | SOS 结构良好，但缺少参数验证 |
| 性能 | ★★★☆☆ | 基础实现，无 SIMD 优化 |
| 健壮性 | ★★★☆☆ | 边界检查不足，参数验证缺失 |
| 测试覆盖 | ★★★★☆ | 功能测试完善，边界测试不足 |

---

## 8. 滤波器设计数学参考

### 8.1 Butterworth 模拟原型
```
|H(s)|^2 = 1 / (1 + (s/wc)^(2n))
```

### 8.2 双线性变换
```
s = (2/T) * (1 - z^-1) / (1 + z^-1)
```

### 8.3 频率映射
```
wd = 2 * fs * tan(wa * T / 2)
```
- `wd`: 数字频率 (rad/s)
- `wa`: 模拟频率 (rad/s)
- `fs`: 采样率 (Hz)
- `T = 1/fs`: 采样周期

---

*文档生成时间: 2026-04-05*
*分析器: executor=kimi; model=k2p5*
