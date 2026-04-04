# quality.rs 深度研究文档

## 场景与职责

`quality.rs` 实现神经传感器通道的实时信号质量监控功能，是 rUv Neural Sensor crate 的数据质量保证模块。该模块提供：

1. **信噪比（SNR）估计**：基于一阶差分的噪声估计方法
2. **饱和检测**：识别信号削波/溢出情况
3. **伪影概率评估**：标记可能受运动或电磁干扰影响的通道
4. **质量阈值判断**：提供统一的合格/不合格决策接口

该模块在神经信号处理 pipeline 中扮演质量关卡角色，可在数据进入下游分析（图构建、拓扑分析、嵌入生成）前识别并标记问题通道。

## 功能点目的

### 1. SignalQuality 质量指标结构

```rust
pub struct SignalQuality {
    pub snr_db: f64,                    // 信噪比（dB）
    pub artifact_probability: f64,      // 伪影概率 [0, 1]
    pub saturated: bool,                // 是否饱和
}
```

**设计目的**：
- 封装单通道质量的完整评估结果
- 支持基于阈值的快速决策（`below_threshold()` 方法）
- 为下游处理提供质量权重依据

**阈值标准**：
- SNR < 3 dB：信号功率低于噪声功率的 2 倍
- artifact_probability > 0.5：超过 50% 概率受污染

### 2. QualityMonitor 质量监控器

```rust
pub struct QualityMonitor {
    num_channels: usize,  // 监控通道数
}
```

**设计目的**：
- 维护监控状态（可扩展为带历史窗口的滑动监控）
- 提供批量质量检查接口
- 支持多通道并行评估

### 3. SNR 估计算法

**方法**：一阶差分法（First-difference method）

```rust
// 信号功率: var(x)
let variance = mean((x - mean(x))²);

// 噪声功率估计: var(diff(x)) / 2
let diff_var = mean((x[i] - x[i-1])²);
let noise_power = diff_var / 2.0;

// SNR = 10 × log10(signal_power / noise_power)
```

**原理**：
- 相邻采样点的一阶差分主要包含高频噪声成分
- 假设信号为低频，差分后信号成分被抑制
- 除以 2 是因为差分的方差是原始信号方差的 2 倍（独立同分布假设）

**边界处理**：
- 信号长度 < 4：退化为简单 RMS（20×log10(rms)）
- 噪声功率接近零：返回 60 dB（上限）

### 4. 饱和检测算法

**方法**：峰值重复检测

```rust
// 1. 找出最大绝对值
let max_abs = max(|x[i]|);

// 2. 定义阈值（最大值的 99.9%）
let threshold = max_abs × 0.999;

// 3. 统计超过阈值的样本比例
let clipped_ratio = count(|x[i]| >= threshold) / N;

// 4. 超过 10% 认为饱和
saturated = clipped_ratio > 0.1;
```

**设计目的**：
- 检测 ADC 削波或放大器饱和
- 对正弦波的峰值不敏感（正常信号峰值占比低）
- 对方波/削波信号敏感

## 具体技术实现

### 关键流程

#### 质量检查流程（check_quality）
```
输入: signals (channels × samples)
  ↓
确定有效通道数: n = min(signals.len(), num_channels)
  ↓
对每个通道 i:
  ├─ 提取信号: signal = signals[i]
  ├─ 估计 SNR: snr_db = estimate_snr_db(signal)
  ├─ 检测饱和: saturated = detect_saturation(signal)
  ├─ 评估伪影: artifact_prob = if saturated { 0.9 } else { 0.0 }
  └─ 构建 SignalQuality { snr_db, artifact_prob, saturated }
  ↓
返回 Vec<SignalQuality>
```

#### SNR 估计流程（estimate_snr_db）
```
输入: signal
  ↓
检查空信号 → 返回 0.0
  ↓
计算信号均值: mean = sum(x) / N
  ↓
计算信号方差: var = sum((x - mean)²) / N
  ↓
计算 RMS: rms = sqrt(var)
  ↓
if N < 4:
  返回 20.0 × log10(rms)  // 简化估计
  ↓
计算一阶差分方差:
  diff_var = sum((x[i] - x[i-1])²) / (N-1)
  ↓
噪声功率: noise_power = diff_var / 2.0
信号功率: signal_power = var
  ↓
if noise_power < 1e-15:
  返回 60.0  // 上限保护
  ↓
返回 10.0 × log10(signal_power / noise_power)
```

#### 饱和检测流程（detect_saturation）
```
输入: signal
  ↓
检查长度 < 10 → 返回 false
  ↓
计算最大绝对值: max_abs
  ↓
if max_abs < 1e-10:
  返回 false  // 避免除以零
  ↓
阈值: threshold = max_abs × 0.999
  ↓
统计: clipped = count(|x[i]| >= threshold)
  ↓
返回 clipped / N > 0.1
```

### 数据结构

| 结构/类型 | 字段/签名 | 说明 |
|-----------|-----------|------|
| `SignalQuality` | `snr_db: f64` | 信噪比，典型范围 -20 到 60 dB |
| | `artifact_probability: f64` | 伪影概率，当前仅 0.0 或 0.9 |
| | `saturated: bool` | 饱和标志 |
| `QualityMonitor` | `num_channels: usize` | 监控通道数 |

### 算法复杂度

| 函数 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| `check_quality` | O(C × N) | O(C) | C=通道数, N=每通道样本数 |
| `estimate_snr_db` | O(N) | O(1) | 单遍计算 |
| `detect_saturation` | O(N) | O(1) | 单遍计算 |
| `below_threshold` | O(1) | O(1) | 简单比较 |

### 数值处理

| 边界条件 | 处理方式 |
|----------|----------|
| 空信号 | SNR 返回 0.0，饱和返回 false |
| 信号长度 < 4 | SNR 使用简化 RMS 公式 |
| 噪声功率 ≈ 0 | SNR 返回上限 60 dB |
| 信号长度 < 10 | 饱和检测返回 false |
| 最大幅值 ≈ 0 | 饱和检测返回 false |

## 关键代码路径与文件引用

### 当前文件内引用

```
quality.rs
├── SignalQuality (struct, line 4-11)
│   └── below_threshold (fn, line 14-19)
├── QualityMonitor (struct, line 23-25)
│   ├── new (fn, line 28-31)
│   └── check_quality (fn, line 34-51)
├── estimate_snr_db (fn, line 54-81)
└── detect_saturation (fn, line 84-95)
```

### 外部调用方

| 调用方 | 位置 | 用途 |
|--------|------|------|
| `lib.rs` 单元测试 | `tests::quality_detects_low_snr` | 验证 SNR 检测 |
| | `tests::quality_saturation_detection` | 验证饱和检测 |
| | `tests::quality_alert_thresholds` | 验证阈值判断 |
| 潜在下游模块 | 数据处理 pipeline | 通道质量筛选 |
| | 实时监控系统 | 质量告警 |

### 依赖关系

```rust
// 无外部 crate 依赖，仅使用标准库
// 标准库使用: f64 数学运算、迭代器
```

## 依赖与外部交互

### 编译依赖

```toml
# Cargo.toml - 本模块无额外依赖
[dependencies]
# 仅依赖标准库
```

### 运行时集成

```
┌─────────────────────────────────────────────────────────┐
│                   传感器数据源                            │
│              (SimulatedSensorArray/OPM/EEG)              │
└─────────────────────────┬───────────────────────────────┘
                          │ MultiChannelTimeSeries
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   quality.rs (本模块)                     │
│  ┌─────────────────┐    ┌─────────────────────────────┐ │
│  │  QualityMonitor │───▶│      check_quality()        │ │
│  │   (状态管理)     │    │                             │ │
│  └─────────────────┘    │  ┌─────────────────────┐    │ │
│                         │  │  estimate_snr_db()  │    │ │
│                         │  │  (一阶差分法)        │    │ │
│                         │  └─────────────────────┘    │ │
│                         │  ┌─────────────────────┐    │ │
│                         │  │ detect_saturation() │    │ │
│                         │  │ (峰值重复检测)       │    │ │
│                         │  └─────────────────────┘    │ │
│                         └─────────────────────────────┘ │
│                                    │                    │
│                                    ▼                    │
│                         ┌─────────────────────┐         │
│                         │   SignalQuality     │         │
│                         │  (snr/artifact/sat) │         │
│                         └─────────────────────┘         │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   下游处理模块                            │
│         (通道筛选/加权/标记/告警)                          │
└─────────────────────────────────────────────────────────┘
```

### 与 lib.rs 的集成

```rust
// lib.rs 中的测试用例
#[test]
fn quality_detects_low_snr() {
    let mut monitor = quality::QualityMonitor::new(2);
    
    // 通道 0: 强正弦信号（高 SNR）
    let good_signal: Vec<f64> = (0..1000)
        .map(|i| 100.0 * sin(2π × 10Hz × i / 1000))
        .collect();
    
    // 通道 1: 高频交替噪声（低 SNR）
    let bad_signal: Vec<f64> = (0..1000)
        .map(|i| if i % 2 == 0 { 1.0 } else { -1.0 })
        .collect();
    
    let qualities = monitor.check_quality(&[&good_signal, &bad_signal]);
    assert!(qualities[0].snr_db > qualities[1].snr_db);
}

#[test]
fn quality_saturation_detection() {
    let mut monitor = quality::QualityMonitor::new(1);
    
    // 饱和信号：在 ±1e6 之间交替
    let saturated: Vec<f64> = (0..1000)
        .map(|i| if i % 2 == 0 { 1e6 } else { -1e6 })
        .collect();
    
    let qualities = monitor.check_quality(&[&saturated]);
    assert!(qualities[0].saturated);
}
```

## 风险、边界与改进建议

### 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 伪影概率简化 | 中 | 当前仅基于饱和标志（0.0 或 0.9），缺乏精细评估 |
| 一阶差分假设 | 中 | 假设信号为低频，对高频信号会低估 SNR |
| 无历史状态 | 低 | `QualityMonitor` 无滑动窗口，每次检查独立 |
| 固定阈值 | 低 | SNR < 3 dB 和 artifact > 0.5 为硬编码 |

### 边界条件

1. **极短信号**：长度 < 4 的 SNR 估计使用简化公式，可能不准确
2. **直流信号**：常数信号的差分为零，会被误判为无限 SNR（受 60 dB 上限限制）
3. **非高斯噪声**：一阶差分法假设白噪声，对有色噪声估计偏差
4. **通道数不匹配**：`check_quality` 自动取最小值，可能静默忽略多余通道

### 改进建议

#### 短期改进

1. **精细化伪影检测**：
```rust
fn estimate_artifact_probability(signal: &[f64]) -> f64 {
    // 基于多特征的综合评估
    let kurtosis = compute_kurtosis(signal);  // 峰度检测异常值
    let zero_crossings = count_zero_crossings(signal);  // 过零率
    let envelope_variation = compute_envelope_variation(signal);  // 包络变化
    
    // 综合评分
    let mut prob = 0.0;
    if kurtosis > 10.0 { prob += 0.3; }  // 高峰度 → 脉冲噪声
    if zero_crossings > expected_rate * 2.0 { prob += 0.3; }  // 过高频率
    if envelope_variation > threshold { prob += 0.3; }  // 非平稳
    
    prob.min(0.95)
}
```

2. **滑动窗口监控**：
```rust
pub struct QualityMonitor {
    num_channels: usize,
    history: Vec<VecDeque<SignalQuality>>,  // 每通道历史
    window_size: usize,
}

impl QualityMonitor {
    pub fn check_quality_smoothed(&mut self, signals: &[&[f64]]) -> Vec<SignalQuality> {
        let instant = self.check_quality(signals);
        
        // 更新历史并计算滑动平均
        for (i, q) in instant.iter().enumerate() {
            self.history[i].push_back(q.clone());
            if self.history[i].len() > self.window_size {
                self.history[i].pop_front();
            }
        }
        
        // 返回平滑后的质量指标
        self.compute_smoothed_quality()
    }
}
```

3. **自适应阈值**：
```rust
impl SignalQuality {
    pub fn below_threshold_adaptive(&self, baseline_snr: f64) -> bool {
        // 相对于基线 SNR 的下降幅度
        let snr_drop = baseline_snr - self.snr_db;
        snr_drop > 10.0 || self.artifact_probability > 0.5 || self.saturated
    }
}
```

#### 中期改进

4. **频域 SNR 估计**：
   - 实现 Welch 周期图法估计功率谱密度
   - 在频域分离信号带和噪声带
   - 支持特定频带的 SNR 估计（如仅评估 α 波段）

5. **机器学习伪影检测**：
   - 训练分类器识别典型伪影模式（眼动、肌电、心跳）
   - 使用轻量级模型（如随机森林）实现实时推理
   - 支持在线学习和模型更新

6. **通道间相关性分析**：
   - 检测异常的低相关性（电极脱落）
   - 检测异常的高相关性（短路或串扰）
   - 利用空间信息辅助质量评估

#### 长期改进

7. **实时质量反馈**：
   - 与硬件集成实现自动增益调整
   - 支持动态范围优化
   - 实现闭环质量控制

8. **多模态质量融合**：
   - 融合 OPM/EEG/加速度计的质量指标
   - 实现跨模态伪影识别
   - 支持最优通道选择算法

### 测试覆盖建议

当前测试覆盖：
- ✅ SNR 高低对比检测
- ✅ 饱和信号识别
- ✅ 阈值判断逻辑

建议补充：
- 白噪声 SNR 估计准确性（已知输入 SNR，验证输出）
- 有色噪声处理（粉红噪声、工频干扰）
- 边界条件（空信号、单点信号、极大值）
- 实时性能（大数据量的处理延迟）
- 数值稳定性（极端值、NaN/Inf 处理）

### 性能优化路径

| 优化 | 预期加速 | 适用场景 |
|------|----------|----------|
| SIMD 并行 | 2-4× | 长信号批量处理 |
| GPU 加速 | 10-50× | 超大规模通道数 |
| 增量计算 | 10-100× | 滑动窗口实时处理 |
| 频域方法 | 等效 | 需要频带选择性时 |

对于典型应用（<100 通道，1 kHz 采样率），当前实现已满足实时性要求。
