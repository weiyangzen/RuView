# wifi-densepose-vitals 深度研究文档

> 研究范围：`rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals`
> 研究日期：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与目标场景

`wifi-densepose-vitals` 是 WiFi-DensePose Rust 移植版的核心子 crate，专门负责**从 WiFi 信道状态信息 (CSI) 中提取生命体征信号**。该 crate 实现了 ADR-021 架构决策，目标场景包括：

- **ESP32 CSI 数据采集**：处理来自 ESP32 设备的 56 子载波 CSI 帧（100Hz 采样率）
- **灾难救援场景 (MAT)**：为 Mass Casualty Assessment Tool 提供实时生命体征监测
- **边缘计算部署**：zero-unsafe 代码，极轻量级依赖，适合资源受限设备
- **临床级监测**：提供呼吸率、心率检测及异常告警（呼吸暂停、心动过速等）

### 1.2 核心职责

| 职责模块 | 功能描述 |
|---------|---------|
| **预处理** | EMA 滤波抑制静态环境信号，提取人体运动引起的残差 |
| **呼吸提取** | 0.1-0.5 Hz 带通滤波 + 过零率分析，估算呼吸频率 |
| **心率提取** | 0.8-2.0 Hz 带通滤波 + 自相关峰值检测 + 子载波相位相干加权 |
| **异常检测** | Z-score 统计异常检测，基于 Welford 在线算法 |
| **数据存储** | 环形缓冲区存储历史读数，支持统计聚合 |

---

## 2. 功能点目的

### 2.1 四阶段处理流水线

```
CsiFrame (CSI原始帧)
    ↓
[CsiVitalPreprocessor] ──→ 静态抑制残差 (per-subcarrier residuals)
    ↓
[BreathingExtractor] ────→ 呼吸率 (Respiratory Rate, BPM)
    ↓
[HeartRateExtractor] ────→ 心率 (Heart Rate, BPM)
    ↓
[VitalAnomalyDetector] ──→ 异常告警 (Apnea/Tachycardia/Bradycardia)
    ↓
[VitalSignStore] ────────→ 历史存储与统计
```

### 2.2 各功能点详细目的

#### 2.2.1 CsiVitalPreprocessor（静态抑制）

**目的**：消除环境中的静态反射（墙壁、家具），仅保留人体运动引起的信号变化。

**原理**：使用指数移动平均 (EMA) 预测每个子载波的基准值，输出观测值与预测值的残差。

**关键参数**：
- `alpha`: EMA 平滑因子 (默认 0.05，越低静态抑制越强)
- `n_subcarriers`: 子载波数量 (ESP32 默认 56)

#### 2.2.2 BreathingExtractor（呼吸提取）

**目的**：从残差信号中提取呼吸频率（成人正常范围 6-30 次/分钟）。

**技术选型原因**：
- 呼吸信号频率低 (0.1-0.5 Hz = 6-30 BPM)
- 胸部位移大 (1-5mm)，信号相对较强
- 使用零交叉率而非自相关，计算更简单且对低频信号有效

**关键参数**：
- 带通频段：0.1-0.5 Hz
- 最小分析窗口：10 秒
- 默认窗口：30 秒

#### 2.2.3 HeartRateExtractor（心率提取）

**目的**：提取心率（正常范围 48-120 BPM，可扩展至 40-180 BPM）。

**技术挑战**：
- 心跳引起的体表位移极小 (0.1-0.5mm)，信号比呼吸弱约 10 倍
- 需要利用多子载波相位相干性增强微弱信号

**技术创新**：
- 相位相干加权：相邻子载波相位差越小，相干性权重越高 (weight = exp(-|Δphase|))
- 自相关峰值检测：在心脏频段 (0.8-2.0 Hz) 内寻找主导周期

**关键参数**：
- 带通频段：0.8-2.0 Hz (48-120 BPM)
- 最小子载波数：4
- 最小分析窗口：5 秒
- 默认窗口：15 秒

#### 2.2.4 VitalAnomalyDetector（异常检测）

**目的**：实时检测生命体征异常，输出临床级告警。

**检测类型**：

| 告警类型 | 触发条件 | 严重程度计算 |
|---------|---------|-------------|
| Apnea (呼吸暂停) | RR < 4 BPM | 固定 0.9 |
| Tachypnea (呼吸过速) | RR > 30 BPM | (RR-30)/20, clamp 0.3-1.0 |
| Bradypnea (呼吸过缓) | RR < 8 BPM | (8-RR)/8, clamp 0.3-0.8 |
| Tachycardia (心动过速) | HR > 100 BPM | (HR-100)/80, clamp 0.3-1.0 |
| Bradycardia (心动过缓) | HR < 50 BPM | (50-HR)/30, clamp 0.3-1.0 |
| Sudden Change (突变) | \|z-score\| > threshold | \|z\|/(2*threshold), clamp 0.2-1.0 |

#### 2.2.5 VitalSignStore（数据存储）

**目的**：存储历史读数，支持趋势分析和统计聚合。

**设计特点**：
- 环形缓冲区语义，自动淘汰最旧数据
- 默认容量 3600 条（约 1 小时 @ 1Hz）
- 预留升级到 TieredStore 的接口（ADR-021 Phase 2）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 核心类型定义 (`types.rs`)

```rust
/// CSI 输入帧
pub struct CsiFrame {
    pub amplitudes: Vec<f64>,      // 每子载波幅度
    pub phases: Vec<f64>,          // 每子载波相位（弧度）
    pub n_subcarriers: usize,      // 子载波数量
    pub sample_index: u64,         // 单调递增样本索引
    pub sample_rate_hz: f64,       // 采样率
}

/// 单一生理指标估计
pub struct VitalEstimate {
    pub value_bpm: f64,            // BPM 值
    pub confidence: f64,           // 置信度 [0.0, 1.0]
    pub status: VitalStatus,       // Valid/Degraded/Unreliable/Unavailable
}

/// 综合生命体征读数
pub struct VitalReading {
    pub respiratory_rate: VitalEstimate,
    pub heart_rate: VitalEstimate,
    pub subcarrier_count: usize,
    pub signal_quality: f64,
    pub timestamp_secs: f64,
}
```

#### 3.1.2 IIR 滤波器状态

```rust
/// 二阶 IIR 带通滤波器状态（谐振器拓扑）
struct IirState {
    x1: f64, x2: f64,  // 输入延迟线
    y1: f64, y2: f64,  // 输出延迟线
}
```

#### 3.1.3 Welford 在线统计

```rust
/// Welford 在线均值/方差计算
struct WelfordStats {
    count: u64,   // 样本数
    mean: f64,    // 均值
    m2: f64,      // 平方差之和（用于计算方差）
}
```

### 3.2 关键算法流程

#### 3.2.1 EMA 预处理流程

```
输入: frame.amplitudes[0..n-1]
输出: residuals[0..n-1] 或 None

for i in 0..n-1:
    if initialized[i]:
        residual[i] = amplitude[i] - prediction[i]
        prediction[i] = alpha * amplitude[i] + (1-alpha) * prediction[i]
    else:
        prediction[i] = amplitude[i]
        initialized[i] = true
        residual[i] = 0.0  // 首帧无残差
```

**文件位置**: `src/preprocessor.rs:59-84`

#### 3.2.2 IIR 带通滤波器

差分方程（二阶谐振器）：
```
y[n] = (1-r)*(x[n] - x[n-2]) + 2*r*cos(w0)*y[n-1] - r^2*y[n-2]

其中:
- w0 = midpoint(omega_low, omega_high)
- r = 1 - bandwidth/2
- omega = 2π * freq / sample_rate
```

**文件位置**: 
- 呼吸: `src/breathing.rs:152-172`
- 心率: `src/heartrate.rs:157-177`

#### 3.2.3 零交叉率频率估计

```rust
fn count_zero_crossings(signal: &[f64]) -> usize {
    signal.windows(2).filter(|w| w[0] * w[1] < 0.0).count()
}

frequency_hz = crossings / (2.0 * duration_s)
bpm = frequency_hz * 60.0
```

**文件位置**: `src/breathing.rs:194-196`

#### 3.2.4 自相关峰值检测

```rust
// 在心脏频段对应的滞后范围内搜索
min_lag = sample_rate / freq_high  // 最短周期
max_lag = sample_rate / freq_low   // 最长周期

for lag in min_lag..=max_lag:
    acf = sum((x[i] - mean) * (x[i+lag] - mean))
    normalized_acf = acf / acf0
    // 跟踪最大峰值

period = best_lag
frequency = sample_rate / period
```

**文件位置**: `src/heartrate.rs:240-293`

#### 3.2.5 相位相干加权

```rust
fn compute_phase_coherence_signal(residuals, phases, n) -> f64 {
    for i in 0..n:
        // 计算相邻子载波相位差
        phase_diff = |phases[i+1] - phases[i]|
        // 相位差越小，相干性越高
        coherence = exp(-phase_diff)
        weighted_sum += residuals[i] * coherence
        weight_total += coherence
    
    weighted_sum / weight_total
}
```

**文件位置**: `src/heartrate.rs:203-234`

#### 3.2.6 Welford 在线统计与 Z-score

```rust
fn update(&mut self, value: f64) {
    self.count += 1;
    let delta = value - self.mean;
    self.mean += delta / self.count as f64;
    let delta2 = value - self.mean;
    self.m2 += delta * delta2;
}

fn variance(&self) -> f64 {
    self.m2 / (self.count - 1)  // 样本方差
}

fn z_score(&self, value: f64) -> f64 {
    (value - self.mean) / self.std_dev()
}
```

**文件位置**: `src/anomaly.rs:48-73`

### 3.3 协议与接口

#### 3.3.1 公共 API

```rust
// 主要导出类型
pub use anomaly::{AnomalyAlert, VitalAnomalyDetector};
pub use breathing::BreathingExtractor;
pub use heartrate::HeartRateExtractor;
pub use preprocessor::CsiVitalPreprocessor;
pub use store::{VitalSignStore, VitalStats};
pub use types::{CsiFrame, VitalEstimate, VitalReading, VitalStatus};
```

#### 3.3.2 Feature Flags

| Flag | 默认 | 说明 |
|-----|------|-----|
| `serde` | yes | 启用生命体征类型的序列化支持 |

#### 3.3.3 配置预设

```rust
// ESP32 默认配置
CsiVitalPreprocessor::esp32_default()     // 56 subcarriers, alpha=0.05
BreathingExtractor::esp32_default()       // 56 subcarriers, 100Hz, 30s window
HeartRateExtractor::esp32_default()       // 56 subcarriers, 100Hz, 15s window
VitalAnomalyDetector::default_config()    // window=60, z_threshold=2.5
VitalSignStore::default_capacity()        // 3600 readings (~1 hour)
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
src/
├── lib.rs              # 模块声明与公共导出
├── types.rs            # 核心数据结构 (174 lines)
├── preprocessor.rs     # EMA 预处理器 (206 lines)
├── breathing.rs        # 呼吸提取器 (318 lines)
├── heartrate.rs        # 心率提取器 (396 lines)
├── anomaly.rs          # 异常检测器 (399 lines)
└── store.rs            # 数据存储 (290 lines)
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号范围 |
|-----|------|---------|
| EMA 残差计算 | `preprocessor.rs` | 59-84 |
| IIR 带通滤波 (呼吸) | `breathing.rs` | 152-172 |
| 零交叉率计算 | `breathing.rs` | 194-196 |
| 置信度计算 | `breathing.rs` | 199-222 |
| 相位相干加权 | `heartrate.rs` | 203-234 |
| 自相关峰值检测 | `heartrate.rs` | 240-293 |
| IIR 带通滤波 (心率) | `heartrate.rs` | 157-177 |
| Welford 统计更新 | `anomaly.rs` | 48-54 |
| Z-score 计算 | `anomaly.rs` | 67-73 |
| 异常检测逻辑 | `anomaly.rs` | 120-216 |
| 环形缓冲区存储 | `store.rs` | 56-64 |
| 统计聚合 | `store.rs` | 85-126 |

### 4.3 测试覆盖

每个模块包含全面的单元测试：

| 模块 | 测试数量 | 关键测试 |
|-----|---------|---------|
| types.rs | 6 | serde 往返、帧验证 |
| preprocessor.rs | 7 | 静态收敛、阶跃响应、重置 |
| breathing.rs | 9 | 正弦呼吸检测、零交叉计数 |
| heartrate.rs | 9 | 自相关周期检测、相位相干 |
| anomaly.rs | 12 | 各类异常检测、Welford 统计 |
| store.rs | 8 | 容量淘汰、统计计算 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
wifi-densepose-vitals
    ↑ (被依赖)
    │
    ├── wifi-densepose-mat (Mass Casualty Assessment Tool)
    │   └── 使用 vital signs 进行幸存者分类
    │
    └── wifi-densepose-hardware (潜在)
        └── 提供 CsiFrame 输入数据
```

### 5.2 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `tracing` | 日志/追踪 | workspace |
| `serde` | 序列化 (optional) | workspace |

**设计特点**：
- 仅依赖 `tracing` 和可选的 `serde`
- 无标准库外依赖（no_std 兼容潜力）
- 纯 Rust 实现，无 FFI

### 5.3 相关 Crate 模式对比

#### 与 `wifi-densepose-wifiscan` 的关系

| 特性 | wifi-densepose-vitals | wifi-densepose-wifiscan |
|-----|----------------------|------------------------|
| 输入 | CSI 帧 (56 subcarriers) | RSSI/BSSID 扫描 |
| 采样率 | 100 Hz | ~2 Hz (Tier 1) |
| 预处理 | `CsiVitalPreprocessor` (f64) | `PredictiveGate` (f32) |
| 呼吸提取 | `BreathingExtractor` (f64) | `CoarseBreathingExtractor` (f32) |
| 心率提取 | 有 (相位相干) | 无 |
| 精度 | 临床级 | 粗粒度 |

**代码复用模式**：
- `CsiVitalPreprocessor` 与 `PredictiveGate` 使用相同的 EMA 模式
- `BreathingExtractor` 与 `CoarseBreathingExtractor` 使用相同的 IIR 带通 + 零交叉模式
- vitals 使用 f64 精度，wifiscan 使用 f32 精度（资源/精度权衡）

### 5.4 上游调用方

通过 grep 搜索，目前 `wifi_densepose_vitals` 仅在自身内部使用：
- `lib.rs` 中的文档示例
- `README.md` 中的使用示例

该 crate 设计为独立库，等待与 MAT 等上层模块集成。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| **呼吸-心率频谱重叠** | 呼吸谐波可能落入心率频段 (0.8-2.0 Hz) | 心率估计偏差 |
| **相位解缠绕缺失** | 未实现相位解缠绕，大相位跳变影响相干计算 | 心率置信度下降 |
| **静态假设失效** | EMA 假设环境静态，多人或移动环境性能下降 | 残差含干扰 |
| **最小窗口限制** | 呼吸需 10s、心率需 5s 数据才能首次输出 | 启动延迟 |

#### 6.1.2 实现风险

| 风险 | 描述 | 位置 |
|-----|------|------|
| **f64 转 usize 截断** | `as usize` 转换在极端值时可能溢出 | breathing.rs:60, heartrate.rs:63 |
| **除零保护不足** | `weight_total > 1e-15` 阈值可能不足 | heartrate.rs:229 |
| **Z-score 冷启动** | 前 5 个样本不检测异常，可能漏检初始异常 | anomaly.rs:141-143 |

### 6.2 边界条件

| 边界 | 处理 | 状态 |
|-----|------|------|
| 空输入 | 返回 `None` | ✅ 已处理 |
| 单个子载波 | 心率提取降级，呼吸仍可用 | ✅ 已处理 |
| 子载波数 < 4 | 心率置信度降低 | ✅ 已处理 |
| 采样率不匹配 | 滤波器系数按实际 sample_rate 计算 | ✅ 已处理 |
| 频率越界 | 返回 `None` | ✅ 已处理 |
| BPM 越界 | 返回 `None` | ✅ 已处理 |
| 存储满 | 环形淘汰最旧数据 | ✅ 已处理 |

### 6.3 改进建议

#### 6.3.1 算法改进

1. **自适应 EMA 因子**
   - 当前：固定 alpha = 0.05
   - 建议：根据信号方差动态调整 alpha，快速适应环境变化

2. **呼吸谐波抑制**
   - 当前：简单带通滤波
   - 建议：添加自适应陷波器抑制呼吸谐波对心率的干扰

3. **相位解缠绕**
   - 当前：原始相位直接计算相位差
   - 建议：实现 `numpy.unwrap` 等效算法处理 2π 跳变

4. **多尺度分析**
   - 当前：固定窗口分析
   - 建议：实现多时间尺度融合，结合短窗口响应速度和平滑度

#### 6.3.2 工程改进

1. **no_std 支持**
   - 当前：依赖 `std` (Vec, String)
   - 建议：添加 `alloc` feature 支持嵌入式 no_std 环境

2. **常量泛型优化**
   - 当前：运行时 n_subcarriers 参数
   - 建议：使用 `const N: usize` 泛型，编译时优化数组大小

3. **SIMD 加速**
   - 当前：纯标量运算
   - 建议：使用 `std::simd` 或 `packed_simd` 加速残差计算和滤波

4. **流式 API**
   - 当前：手动调用 `process()` / `extract()`
   - 建议：实现 `Iterator` 或 `Stream` trait 支持异步流水线

#### 6.3.3 测试改进

1. **真实 CSI 数据集测试**
   - 当前：仅合成正弦信号测试
   - 建议：集成真实 ESP32 CSI 录音数据验证算法

2. **边界压力测试**
   - 添加极端值测试（NaN, Inf, 极大/极小采样率）

3. **性能基准测试**
   - 添加 criterion benchmark 测量处理延迟

#### 6.3.4 文档改进

1. **算法推导文档**
   - 补充 IIR 滤波器系数推导过程
   - 解释相位相干加权的物理意义

2. **临床验证数据**
   - 添加与医疗级设备的对比验证数据

---

## 7. 总结

`wifi-densepose-vitals` 是一个设计精良、实现严谨的生命体征提取库。其核心优势包括：

1. **算法完整性**：四阶段流水线覆盖从原始 CSI 到临床告警的全流程
2. **零依赖设计**：仅依赖 tracing/serde，适合边缘部署
3. **安全保证**：`#[forbid(unsafe_code)]` 确保内存安全
4. **测试充分**：每个模块都有全面的单元测试覆盖
5. **架构一致性**：与 wifiscan crate 保持设计模式一致

主要限制在于当前仅通过合成数据测试，建议后续集成真实 CSI 数据验证，并针对特定应用场景（如多人环境、移动场景）进行算法优化。

---

*文档结束*
