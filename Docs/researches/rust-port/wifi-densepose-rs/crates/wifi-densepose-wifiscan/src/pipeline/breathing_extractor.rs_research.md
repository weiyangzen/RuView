# breathing_extractor.rs 深度研究文档

## 场景与职责

`CoarseBreathingExtractor` 是 WiFi DensePose 信号智能管道的第五阶段（Stage 5），负责从多 BSSID 信号变化中提取粗略的呼吸频率估计。这是整个管道中唯一涉及生理信号提取的模块，专门用于检测静止状态下的人体呼吸。

### 应用场景

- **静止人员监测**：当运动估计器检测到 Minimal 运动级别时，尝试提取呼吸信号
- **健康监测**：粗略估计呼吸频率（正常成人静息状态：12-20 BPM）
- **存在确认**：呼吸检测可作为人员存在的强有力证据

### 设计约束

- 使用 0.1-0.5 Hz 带通滤波器（对应 6-30 BPM）
- 需要至少 10 秒的历史数据才能产生有效估计
- 仅在 Tier 1 采样率（~2 Hz）下工作

## 功能点目的

1. **呼吸频带滤波**：使用 2 阶 IIR 带通滤波器隔离呼吸频率成分
2. **频率估计**：通过过零率（Zero-Crossing Rate）计算信号频率
3. **置信度评估**：基于信噪比（SNR）估计结果的可靠性
4. **多 BSSID 加权融合**：结合注意力权重融合多个 BSSID 的信号

## 具体技术实现

### 核心数据结构

```rust
pub struct CoarseBreathingExtractor {
    filtered_history: Vec<f32>,  // 滤波后信号历史（30秒窗口）
    window: usize,               // 分析窗口大小
    n_bssids: usize,             // 最大追踪 BSSID 数
    freq_low: f32,               // 呼吸频带下限（默认 0.1 Hz）
    freq_high: f32,              // 呼吸频带上限（默认 0.5 Hz）
    sample_rate: f32,            // 采样率（Tier 1: 2 Hz）
    filter_state: IirState,      // IIR 滤波器状态
}

#[derive(Clone, Debug)]
struct IirState {
    x1: f32,  // 输入延迟 1
    x2: f32,  // 输入延迟 2
    y1: f32,  // 输出延迟 1
    y2: f32,  // 输出延迟 2
}
```

### 关键算法流程

**1. 主处理流程（extract）**

```rust
pub fn extract(&mut self, residuals: &[f32], weights: &[f32]) -> Option<BreathingEstimate>
```

处理步骤：
1. 计算加权残差和：`weighted_signal = Σ(residual_i * weight_i)`
2. 应用带通滤波器：`filtered = bandpass_filter(weighted_signal)`
3. 存储到历史缓冲区
4. 检查历史数据是否足够（≥10秒）
5. 计算过零率：`frequency_hz = crossings / (2 * duration)`
6. 验证频率在呼吸范围内
7. 计算置信度并返回估计

**2. IIR 带通滤波器（bandpass_filter）**

使用双线性变换近似的 Butterworth 带通滤波器：

```rust
// 计算归一化频率
omega_low = 2π * freq_low / sample_rate
omega_high = 2π * freq_high / sample_rate
bw = omega_high - omega_low        // 带宽
center = midpoint(omega_low, omega_high)  // 中心频率

// 滤波器系数
r = 1.0 - bw / 2.0
cos_w0 = cos(center)

// 差分方程（2阶IIR）
y[n] = (1-r)*(x[n] - x[n-2]) + 2*r*cos(w0)*y[n-1] - r^2*y[n-2]
```

**3. 过零率计算（count_zero_crossings）**

```rust
fn count_zero_crossings(signal: &[f32]) -> usize {
    signal.windows(2).filter(|w| w[0] * w[1] < 0.0).count()
}
```

原理：相邻样本符号变化表示一次过零，每周期有 2 次过零。

**4. 置信度计算（compute_confidence）**

基于 SNR 的置信度估计：
```rust
confidence = (peak / noise) / 5.0  // 归一化到 [0, 1]
```

### 输出结构

```rust
pub struct BreathingEstimate {
    pub bpm: f32,           // 呼吸频率（次/分钟）
    pub frequency_hz: f32,  // 呼吸频率（Hz）
    pub confidence: f32,    // 置信度 [0, 1]
}
```

## 关键代码路径与文件引用

### 文件内关键路径

| 行号 | 代码 | 说明 |
|------|------|------|
| 9-24 | `CoarseBreathingExtractor` 结构体 | 主结构体定义 |
| 27-33 | `IirState` 结构体 | IIR 滤波器状态 |
| 54-66 | `new()` 构造函数 | 创建提取器实例 |
| 69-135 | `extract()` 主方法 | 呼吸频率提取核心逻辑 |
| 138-161 | `bandpass_filter()` | IIR 带通滤波器实现 |
| 182-208 | `compute_confidence()` | 基于 SNR 的置信度计算 |
| 211-213 | `count_zero_crossings()` | 过零率计算 |

### 调用关系

**被调用方：**
- `orchestrator.rs` (Stage 8): 行 176-180
  ```rust
  let breathing = if self.config.enable_breathing && motion.level == MotionLevel::Minimal {
      self.breathing.extract(&residuals, &weights)
  } else {
      None
  };
  ```
  仅在静止状态（Minimal 运动级别）且启用呼吸提取时调用

**依赖类型（来自 domain/result.rs）：**
- 无直接依赖，使用本地定义的 `BreathingEstimate`
- `orchestrator.rs` 将其映射为 `DomainBreathingEstimate`

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `pipeline/mod.rs` | 模块 | 通过 `pub mod breathing_extractor` 暴露 |

### 外部 crate 依赖

- 纯 Rust 标准库实现
- 使用 `std::f32::consts::PI` 进行频率计算
- 使用 `f32::midpoint`（Rust 1.85+）计算中心频率

### 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| freq_low | 0.1 Hz | 呼吸频率下限（6 BPM） |
| freq_high | 0.5 Hz | 呼吸频率上限（30 BPM） |
| sample_rate | 2.0 Hz | Tier 1 采样率 |
| window | sample_rate * 30 | 30秒数据窗口 |

### 工厂方法

```rust
// Tier 1 默认配置
pub fn tier1_default(n_bssids: usize) -> Self {
    Self::new(n_bssids, 2.0, 0.1, 0.5)
}
```

## 风险、边界与改进建议

### 已知风险

1. **采样率限制**：
   - Tier 1 的 2 Hz 采样率远低于 Nyquist 要求（呼吸频率 0.5 Hz 需要 >1 Hz）
   - 实际处于临界状态，频率估计精度受限
   - 注释明确说明："accuracy is limited by the low sample rate"

2. **滤波器精度**：
   - 使用简化的 IIR 实现，非标准 Butterworth 设计
   - 双线性变换近似可能引入频率畸变

3. **运动干扰**：
   - 仅在 Minimal 运动级别下工作
   - 任何身体运动都会破坏呼吸信号提取

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 残差为空 | 返回 None |
| 历史数据 < 10秒 | 返回 None（积累中） |
| 频率超出 [0.1, 0.5] Hz | 返回 None（非呼吸频率） |
| 方差 < 1e-10 | 置信度 = 0（无信号） |

### 测试覆盖

测试文件位置：本文件底部 `#[cfg(test)]` 模块（行 215-277）

| 测试用例 | 目的 |
|----------|------|
| `no_data_returns_none` | 验证空输入处理 |
| `insufficient_history_returns_none` | 验证数据不足时返回 None |
| `sinusoidal_breathing_detected` | 验证正弦呼吸信号检测 |
| `zero_crossings_count` | 验证过零率计算 |
| `zero_crossings_constant` | 验证常数信号无过零 |
| `reset_clears_state` | 验证状态重置功能 |

### 改进建议

1. **算法改进**：
   - 使用 FFT 替代过零率进行更精确的频率估计
   - 实现自适应滤波器跟踪呼吸频率变化
   - 添加谐波分析以区分呼吸和心跳

2. **采样率适配**：
   - 为 Tier 2（10-20 Hz）实现更高精度的提取
   - 实现多采样率融合算法

3. **信号处理增强**：
   - 使用标准 scipy.signal 风格的滤波器设计
   - 添加陷波滤波器消除电源线干扰（50/60 Hz）
   - 实现卡尔曼滤波平滑频率估计

4. **多模态融合**：
   - 结合运动估计器的微动信号
   - 使用多个 BSSID 的独立估计进行投票

5. **生理约束**：
   - 添加呼吸频率变化率限制（生理上不会突变）
   - 实现呼吸暂停检测

### 与架构文档的对应

本模块对应 ADR-022 Phase 2 中的 Stage 5:
> "Coarse breathing rate extraction" - 从身体敏感的 BSSID 振荡中提取呼吸频率

注释明确说明不使用 `OscillatoryRouter`：
> "Uses a simple bandpass filter (0.1-0.5 Hz) and zero-crossing analysis rather than `OscillatoryRouter` (which is designed for gamma-band frequencies, not sub-Hz breathing)"
