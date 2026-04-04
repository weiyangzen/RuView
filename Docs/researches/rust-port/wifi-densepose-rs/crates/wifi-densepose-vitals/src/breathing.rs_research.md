# breathing.rs 深度研究文档

## 场景与职责

`breathing.rs` 是 `wifi-densepose-vitals` crate 的呼吸率提取模块，负责从 WiFi CSI（Channel State Information）残差数据中估计呼吸频率。该模块是四阶段生命体征处理管道的第二阶段：

1. **预处理** (`CsiVitalPreprocessor`) - EMA 静态分量抑制
2. **呼吸提取** (`BreathingExtractor`) - **本模块**
3. **心率提取** (`HeartRateExtractor`) - 心率估计
4. **异常检测** (`VitalAnomalyDetector`) - 临床警报

### 核心职责
- 从多子载波 CSI 幅度残差中提取呼吸信号
- 使用带通滤波器隔离 0.1-0.5 Hz 的呼吸频段（对应 6-30 BPM）
- 通过过零率分析估计呼吸频率
- 提供置信度评估

该模块设计参考了 `wifi-densepose-wifiscan` crate 中的 `CoarseBreathingExtractor`，但针对 ESP32 的多子载波 f64 处理进行了优化。

## 功能点目的

### 1. IIR 带通滤波器 (`IirState`)
实现二阶 IIR 谐振器带通滤波器：
- 滤除呼吸频段外的噪声
- 状态保持实现实时流处理
- 差分方程实现高效计算

### 2. 呼吸提取器 (`BreathingExtractor`)
核心提取引擎：
- 多子载波加权融合（基于注意力权重）
- 滑动窗口信号历史管理
- 过零率频率估计
- 置信度计算（基于 SNR）

### 3. 辅助函数
- `count_zero_crossings`: 信号过零计数
- `compute_confidence`: 基于信噪比的置信度评估

## 具体技术实现

### 关键数据结构

```rust
// IIR 滤波器状态（二阶）
#[derive(Clone, Debug)]
struct IirState {
    x1: f64,  // x[n-1]
    x2: f64,  // x[n-2]
    y1: f64,  // y[n-1]
    y2: f64,  // y[n-2]
}

// 呼吸提取器
pub struct BreathingExtractor {
    filtered_history: Vec<f64>,  // 滤波后信号历史
    sample_rate: f64,            // 采样率 (Hz)
    window_secs: f64,            // 分析窗口（秒）
    n_subcarriers: usize,        // 最大子载波数
    freq_low: f64,               // 低频截止 (0.1 Hz)
    freq_high: f64,              // 高频截止 (0.5 Hz)
    filter_state: IirState,      // IIR 滤波器状态
}

// 输出结构
pub struct VitalEstimate {
    pub value_bpm: f64,      // 呼吸率 (BPM)
    pub confidence: f64,     // 置信度 [0,1]
    pub status: VitalStatus, // 状态枚举
}
```

### 关键流程

#### 1. 带通滤波器实现
使用二阶 IIR 谐振器拓扑：

```
y[n] = (1-r)*(x[n] - x[n-2]) + 2*r*cos(w0)*y[n-1] - r^2*y[n-2]
```

其中：
- `omega_low = 2π * freq_low / sample_rate`
- `omega_high = 2π * freq_high / sample_rate`
- `bw = omega_high - omega_low`（带宽）
- `center = (omega_low + omega_high) / 2`（中心频率）
- `r = 1.0 - bw / 2.0`（极点半径）

代码实现：
```rust
fn bandpass_filter(&mut self, input: f64) -> f64 {
    let omega_low = 2.0 * PI * self.freq_low / self.sample_rate;
    let omega_high = 2.0 * PI * self.freq_high / self.sample_rate;
    let bw = omega_high - omega_low;
    let center = f64::midpoint(omega_low, omega_high);
    
    let r = 1.0 - bw / 2.0;
    let cos_w0 = center.cos();
    
    let output = (1.0 - r) * (input - state.x2) 
                + 2.0 * r * cos_w0 * state.y1 
                - r * r * state.y2;
    
    // 更新状态
    state.x2 = state.x1;
    state.x1 = input;
    state.y2 = state.y1;
    state.y1 = output;
    
    output
}
```

#### 2. 提取流程 (`extract` 方法)
1. **子载波加权融合**：
   ```rust
   let weighted_signal: f64 = residuals
       .iter()
       .enumerate()
       .take(n)
       .map(|(i, &r)| {
           let w = weights.get(i).copied().unwrap_or(uniform_w);
           r * w
       })
       .sum();
   ```

2. **IIR 带通滤波**：应用上述滤波器

3. **历史管理**：维护滑动窗口，最大长度 = `sample_rate * window_secs`

4. **数据充足性检查**：至少需要 10 秒数据
   ```rust
   let min_samples = (self.sample_rate * 10.0) as usize;
   ```

5. **过零率频率估计**：
   ```rust
   let crossings = count_zero_crossings(&self.filtered_history);
   let duration_s = self.filtered_history.len() as f64 / self.sample_rate;
   let frequency_hz = crossings as f64 / (2.0 * duration_s);
   let bpm = frequency_hz * 60.0;
   ```

6. **频率验证**：确保在呼吸频段内

7. **置信度计算**：基于 SNR

#### 3. 置信度计算
```rust
fn compute_confidence(history: &[f64]) -> f64 {
    let mean = history.iter().sum::<f64>() / n;
    let variance = history.iter().map(|x| (x - mean) * (x - mean)).sum::<f64>() / n;
    
    if variance < 1e-15 {
        return 0.0;
    }
    
    let peak = history.iter().map(|x| x.abs()).fold(0.0_f64, f64::max);
    let noise = variance.sqrt();
    let snr = peak / noise;
    
    (snr / 5.0).min(1.0)  // 映射到 [0,1]
}
```

#### 4. 状态判定
```rust
let status = if confidence >= 0.7 {
    VitalStatus::Valid
} else if confidence >= 0.4 {
    VitalStatus::Degraded
} else {
    VitalStatus::Unreliable
};
```

### 协议与配置

#### 默认配置
```rust
pub fn esp32_default() -> Self {
    Self::new(56, 100.0, 30.0)  // 56子载波，100Hz采样，30秒窗口
}
```

#### 频段参数
| 参数 | 值 | 说明 |
|-----|-----|------|
| freq_low | 0.1 Hz | 6 BPM |
| freq_high | 0.5 Hz | 30 BPM |
| 最小数据 | 10秒 | 保证频率分辨率 |
| 分析窗口 | 30秒 | 默认滑动窗口 |

## 关键代码路径与文件引用

### 内部依赖
- `crate::types::{VitalEstimate, VitalStatus}` - 输出类型定义

### 外部关联
- `wifi-densepose-wifiscan/src/pipeline/breathing_extractor.rs` - 参考实现（f32 版本）

### 文件结构
```
wifi-densepose-vitals/src/
├── breathing.rs        # 本文件
├── types.rs            # VitalEstimate, VitalStatus 定义
├── lib.rs              # 模块导出
```

### 关键方法调用链
```
BreathingExtractor::extract()
  ├── 加权融合子载波残差
  ├── bandpass_filter()       # IIR 滤波
  ├── count_zero_crossings()  # 过零计数
  ├── compute_confidence()    # SNR 置信度
  └── 返回 VitalEstimate
```

### 测试覆盖
模块包含 10 个单元测试：
- `no_data_returns_none` - 空数据返回 None
- `insufficient_history_returns_none` - 数据不足返回 None
- `zero_crossings_count` - 过零计数正确性
- `zero_crossings_constant` - 恒定信号无过零
- `sinusoidal_breathing_detected` - 正弦呼吸信号检测
- `reset_clears_state` - 重置功能
- `band_returns_correct_values` - 频段参数正确
- `confidence_zero_for_flat_signal` - 平坦信号零置信度
- `confidence_positive_for_oscillating_signal` - 振荡信号正置信度
- `esp32_default_creates_correctly` - 默认配置正确

## 依赖与外部交互

### 外部依赖
- 无外部 crate 依赖（核心库仅使用标准库）

### 被调用方
- 通过 `lib.rs` 导出供外部使用
- 典型调用：生命体征监测系统的呼吸率估计

### 输入数据格式
```rust
// residuals: 每个子载波的幅度残差
// weights: 每个子载波的注意力权重（来自预处理阶段）
pub fn extract(&mut self, residuals: &[f64], weights: &[f64]) -> Option<VitalEstimate>
```

### 与 wifiscan crate 的关系
| 特性 | wifiscan (Tier 1) | vitals (ESP32) |
|-----|------------------|----------------|
| 数据类型 | f32 | f64 |
| 子载波数 | 最多 32 (BSSID) | 56 (ESP32 CSI) |
| 采样率 | 2 Hz | 100 Hz |
| 应用场景 | Windows 扫描 | ESP32 硬件 |

## 风险、边界与改进建议

### 已知风险

1. **频率分辨率限制**
   - 10 秒最小数据窗口提供 0.1 Hz 频率分辨率
   - 短窗口可能导致频率估计误差

2. **IIR 滤波器瞬态响应**
   - 滤波器启动阶段存在瞬态响应
   - 前几个样本可能不准确

3. **过零率假设**
   - 假设呼吸信号近似正弦
   - 非正弦波形（如哮喘患者的呼吸）可能导致误差

4. **固定频段限制**
   - 0.1-0.5 Hz 覆盖 6-30 BPM
   - 运动员或特殊人群可能超出此范围

5. **性能问题**
   - `Vec::remove(0)` 实现 FIFO，时间复杂度 O(n)
   - 100 Hz 采样率下 30 秒窗口 = 3000 个样本，频繁移动开销大

### 边界条件

| 边界场景 | 处理方式 |
|---------|---------|
| 空残差 | 返回 None |
| 数据 < 10秒 | 返回 None |
| 频率超出频段 | 返回 None |
| 方差 < 1e-15 | 置信度 = 0 |
| 权重缺失 | 使用均匀权重 |

### 改进建议

1. **性能优化**
   - 使用环形缓冲区（`VecDeque` 或固定数组 + 索引）替代 `Vec::remove(0)`
   - 考虑使用 `rustfft` 进行频谱分析替代过零率

2. **算法增强**
   - 实现自适应频段（根据历史数据动态调整）
   - 添加谐波分析检测非正弦呼吸模式
   - 引入卡尔曼滤波平滑频率估计

3. **功能扩展**
   - 添加呼吸深度估计（基于信号幅度）
   - 检测呼吸模式异常（如 Cheyne-Stokes 呼吸）
   - 支持多频段并行分析（儿童/成人不同频段）

4. **数值稳定性**
   - 添加 IIR 滤波器稳定性检查（确保 |r| < 1）
   - 实现滤波器状态饱和保护

5. **可配置性**
   - 支持运行时调整频段参数
   - 添加不同应用场景的预设配置（睡眠监测、运动监测等）
