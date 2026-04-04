# heartrate.rs 深度研究文档

## 场景与职责

`heartrate.rs` 是 `wifi-densepose-vitals` crate 的心率提取模块，负责从 WiFi CSI（Channel State Information）相位数据中提取心脏频率。该模块是四阶段生命体征处理管道的第三阶段：

1. **预处理** (`CsiVitalPreprocessor`) - EMA 静态分量抑制
2. **呼吸提取** (`BreathingExtractor`) - 呼吸率估计
3. **心率提取** (`HeartRateExtractor`) - **本模块**
4. **异常检测** (`VitalAnomalyDetector`) - 临床警报

### 核心职责
- 从多子载波 CSI 相位相干性数据中提取心率信号
- 使用带通滤波器隔离 0.8-2.0 Hz 的心脏频段（对应 48-120 BPM）
- 通过自相关分析检测心跳周期性
- 利用子载波间相位相干性增强微弱心脏信号

### 技术挑战
心脏信号比呼吸信号弱约 10 倍（0.1-0.5 mm vs 1-5 mm 体表位移），因此本模块：
- 依赖子载波间相位相干性而非单通道幅度
- 需要至少 4 个子载波进行可靠估计
- 使用自相关而非过零率检测周期性

## 功能点目的

### 1. IIR 带通滤波器 (`IirState`)
与 `breathing.rs` 相同的二阶 IIR 谐振器实现，但针对心脏频段优化：
- 频段：0.8-2.0 Hz（48-120 BPM）
- 状态保持实现实时流处理

### 2. 心率提取器 (`HeartRateExtractor`)
核心提取引擎，特色功能：
- 相位相干性加权融合
- 自相关峰值检测周期性
- 子载波数量因子置信度调整
- 生理范围验证（40-180 BPM）

### 3. 相位相干性信号计算 (`compute_phase_coherence_signal`)
关键创新算法：
- 计算相邻子载波相位差
- 使用指数衰减函数将相位差转换为相干性权重
- 相干性高的子载波（感知同一体表区域）获得更高权重

### 4. 自相关峰值检测 (`autocorrelation_peak`)
- 在心脏频段对应的延迟范围内搜索自相关峰值
- 归一化自相关用于置信度计算
- 返回最佳周期和峰值强度

## 具体技术实现

### 关键数据结构

```rust
// IIR 滤波器状态（与 breathing.rs 相同）
#[derive(Clone, Debug)]
struct IirState {
    x1: f64, x2: f64,  // 输入延迟线
    y1: f64, y2: f64,  // 输出延迟线
}

// 心率提取器
pub struct HeartRateExtractor {
    filtered_history: Vec<f64>,  // 滤波后信号历史
    sample_rate: f64,            // 采样率 (Hz)
    window_secs: f64,            // 分析窗口（秒）
    n_subcarriers: usize,        // 最大子载波数
    freq_low: f64,               // 低频截止 (0.8 Hz = 48 BPM)
    freq_high: f64,              // 高频截止 (2.0 Hz = 120 BPM)
    filter_state: IirState,      // IIR 滤波器状态
    min_subcarriers: usize,      // 最小子载波数 (4)
}

// 输出使用 VitalEstimate（与 breathing.rs 共享）
pub struct VitalEstimate {
    pub value_bpm: f64,
    pub confidence: f64,
    pub status: VitalStatus,
}
```

### 关键流程

#### 1. 相位相干性信号计算
```rust
fn compute_phase_coherence_signal(residuals: &[f64], phases: &[f64], n: usize) -> f64 {
    let mut weighted_sum = 0.0;
    let mut weight_total = 0.0;

    for i in 0..n {
        // 计算与相邻子载波的相位差
        let coherence = if i + 1 < n {
            let phase_diff = (phases[i + 1] - phases[i]).abs();
            (-phase_diff).exp()  // 小相位差 -> 高相干性
        } else if i > 0 {
            let phase_diff = (phases[i] - phases[i - 1]).abs();
            (-phase_diff).exp()
        } else {
            1.0
        };

        weighted_sum += residuals[i] * coherence;
        weight_total += coherence;
    }

    if weight_total > 1e-15 {
        weighted_sum / weight_total
    } else {
        0.0
    }
}
```

**原理说明**：
- 相邻子载波相位差小 → 可能感知同一体表区域 → 高相干性
- 使用 `exp(-phase_diff)` 将相位差映射到 (0,1] 权重
- 边缘子载波使用单侧邻居

#### 2. 自相关峰值检测
```rust
fn autocorrelation_peak(signal: &[f64], sample_rate: f64, freq_low: f64, freq_high: f64) 
    -> (usize, f64) {
    // 延迟范围对应心脏频段
    let min_lag = (sample_rate / freq_high).floor() as usize;  // 最短周期
    let max_lag = (sample_rate / freq_low).ceil() as usize;    // 最长周期
    let max_lag = max_lag.min(n / 2);  // 不超过信号一半

    // 计算零延迟自相关用于归一化
    let mean = signal.iter().sum::<f64>() / n as f64;
    let acf0 = signal.iter().map(|&x| (x - mean) * (x - mean)).sum();

    // 在延迟范围内搜索峰值
    let mut best_lag = 0;
    let mut best_acf = f64::MIN;

    for lag in min_lag..=max_lag {
        let acf = signal.iter().take(n - lag).enumerate()
            .map(|(i, &x)| (x - mean) * (signal[i + lag] - mean))
            .sum();
        let normalized = acf / acf0;
        
        if normalized > best_acf {
            best_acf = normalized;
            best_lag = lag;
        }
    }

    if best_acf > 0.0 {
        (best_lag, best_acf)
    } else {
        (0, 0.0)
    }
}
```

#### 3. 提取流程 (`extract` 方法)
1. **输入验证**：检查子载波数量
2. **相位相干性融合**：`compute_phase_coherence_signal()`
3. **IIR 带通滤波**：心脏频段滤波
4. **历史管理**：维护滑动窗口
5. **数据充足性检查**：至少 5 秒数据
6. **自相关峰值检测**：`autocorrelation_peak()`
7. **频率计算**：`frequency = sample_rate / period`
8. **生理范围验证**：40-180 BPM
9. **置信度计算**：
   ```rust
   let subcarrier_factor = if n >= min_subcarriers { 1.0 } 
                           else { n as f64 / min_subcarriers as f64 };
   let confidence = (acf_peak * subcarrier_factor).clamp(0.0, 1.0);
   ```
10. **状态判定**：基于置信度和子载波数

### 协议与配置

#### 默认配置
```rust
pub fn esp32_default() -> Self {
    Self::new(56, 100.0, 15.0)  // 56子载波，100Hz采样，15秒窗口
}
```

#### 频段与参数
| 参数 | 值 | 说明 |
|-----|-----|------|
| freq_low | 0.8 Hz | 48 BPM |
| freq_high | 2.0 Hz | 120 BPM |
| min_subcarriers | 4 | 可靠估计所需最小子载波数 |
| 最小数据 | 5秒 | 保证自相关可靠性 |
| 生理范围 | 40-180 BPM | 有效心率范围 |

#### 状态判定逻辑
```rust
let status = if confidence >= 0.6 && n >= min_subcarriers {
    VitalStatus::Valid
} else if confidence >= 0.3 {
    VitalStatus::Degraded
} else {
    VitalStatus::Unreliable
};
```

## 关键代码路径与文件引用

### 内部依赖
- `crate::types::{VitalEstimate, VitalStatus}` - 输出类型定义

### 文件结构
```
wifi-densepose-vitals/src/
├── heartrate.rs        # 本文件
├── types.rs            # VitalEstimate, VitalStatus 定义
├── lib.rs              # 模块导出
```

### 关键方法调用链
```
HeartRateExtractor::extract()
  ├── compute_phase_coherence_signal()  # 相位相干性融合
  ├── bandpass_filter()                 # IIR 心脏频段滤波
  ├── autocorrelation_peak()            # 自相关周期检测
  │   ├── 计算延迟范围 [min_lag, max_lag]
  │   ├── 零延迟自相关归一化
  │   └── 峰值搜索
  └── 返回 VitalEstimate
```

### 测试覆盖
模块包含 10 个单元测试：
- `no_data_returns_none` - 空数据返回 None
- `insufficient_history_returns_none` - 数据不足返回 None
- `sinusoidal_heartbeat_detected` - 正弦心跳信号检测
- `reset_clears_state` - 重置功能
- `band_returns_correct_values` - 频段参数正确
- `autocorrelation_finds_known_period` - 自相关周期检测正确性
- `phase_coherence_single_subcarrier` - 单子载波相干性
- `phase_coherence_multi_subcarrier` - 多子载波相干性
- `esp32_default_creates_correctly` - 默认配置正确

## 依赖与外部交互

### 外部依赖
- 无外部 crate 依赖（核心库仅使用标准库）

### 被调用方
- 通过 `lib.rs` 导出供外部使用
- 典型调用：生命体征监测系统的心率估计

### 输入数据格式
```rust
/// 提取心率
/// 
/// # 参数
/// - `residuals`: 每个子载波的幅度残差
/// - `phases`: 每个子载波的展开相位（弧度）
pub fn extract(&mut self, residuals: &[f64], phases: &[f64]) -> Option<VitalEstimate>
```

### 与呼吸提取的区别
| 特性 | BreathingExtractor | HeartRateExtractor |
|-----|-------------------|-------------------|
| 频段 | 0.1-0.5 Hz | 0.8-2.0 Hz |
| 分析方法 | 过零率 | 自相关 |
| 信号融合 | 注意力权重 | 相位相干性 |
| 最小数据 | 10秒 | 5秒 |
| 最小子载波 | 1 | 4 |
| 生理范围 | 6-30 BPM | 40-180 BPM |

## 风险、边界与改进建议

### 已知风险

1. **子载波数量依赖**
   - 需要至少 4 个子载波进行可靠估计
   - 单个子载波场景下性能显著下降

2. **相位展开假设**
   - 假设输入相位已正确展开（无 2π 跳变）
   - 未展开相位可能导致相干性计算错误

3. **自相关模糊性**
   - 谐波关系可能导致周期检测歧义
   - 呼吸谐波可能干扰心率检测

4. **固定频段限制**
   - 运动员心率可能低于 48 BPM
   - 婴幼儿心率可能高于 120 BPM

5. **性能问题**
   - 自相关计算 O(n²) 复杂度
   - `Vec::remove(0)` O(n) 滑动窗口

### 边界条件

| 边界场景 | 处理方式 |
|---------|---------|
| 子载波 < 1 | 返回 None |
| 数据 < 5秒 | 返回 None |
| 无自相关峰值 | 返回 None |
| BPM 超出 40-180 | 返回 None |
| acf0 < 1e-15 | 返回 (0, 0.0) |
| min_lag >= max_lag | 返回 (0, 0.0) |

### 改进建议

1. **算法优化**
   - 实现快速自相关算法（FFT-based）
   - 添加谐波抑制滤波器（消除呼吸谐波干扰）
   - 考虑使用 MUSIC 或 ESPRIT 等超分辨率频率估计算法

2. **功能增强**
   - 实现心率变异性（HRV）分析
   - 添加心律不齐检测（如房颤筛查）
   - 支持多频段配置（运动员/婴幼儿模式）

3. **鲁棒性提升**
   - 添加相位展开验证/修正
   - 实现自适应子载波选择（选择最相干子载波）
   - 添加运动伪影检测和抑制

4. **性能优化**
   - 使用环形缓冲区替代 `Vec::remove(0)`
   - 考虑增量自相关更新（避免每次全量计算）

5. **可观测性**
   - 添加 `tracing` 日志记录关键事件
   - 导出中间信号（滤波后信号、自相关函数）用于调试
