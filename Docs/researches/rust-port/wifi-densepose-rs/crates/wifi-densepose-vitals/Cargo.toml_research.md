# wifi-densepose-vitals Cargo.toml 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals/Cargo.toml`  
**所属项目**: WiFi-DensePose Rust Port  
**研究日期**: 2026-04-05  
**执行器**: executor=kimi; model=k2p5

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-vitals` 是 WiFi-DensePose Rust 项目中的一个**专用信号处理 crate**，负责从 ESP32 采集的 WiFi CSI (Channel State Information) 数据中提取人体生命体征信号。该 crate 实现了 ADR-021 架构决策中定义的生命体征提取管道。

### 1.2 核心职责

1. **呼吸率提取**: 从 CSI 残差信号中提取呼吸频率 (6-30 BPM 范围)
2. **心率提取**: 从多子载波相位相干性中提取心率 (40-120 BPM 范围)
3. **异常检测**: 基于 Z-score 统计方法检测呼吸/心率异常（呼吸暂停、心动过速、心动过缓等）
4. **数据存储**: 提供带容量限制的环形缓冲区存储生命体征读数

### 1.3 架构位置

```
wifi-densepose-wifiscan (CSI 数据采集)
            ↓
wifi-densepose-vitals (生命体征提取) ← 本研究对象
            ↓
    [BreathingExtractor] → 呼吸率
    [HeartRateExtractor] → 心率
    [VitalAnomalyDetector] → 异常告警
            ↓
wifi-densepose-api (REST API 输出)
```

### 1.4 目标硬件

- **ESP32**: 56 子载波、100Hz 采样率（默认配置）
- **Windows WiFi API**: 通过 `wifi-densepose-wifiscan` 提供 CSI 数据

---

## 2. 功能点目的

### 2.1 功能模块概览

| 模块 | 源文件 | 功能描述 |
|------|--------|----------|
| `types` | `src/types.rs` | 定义生命体征领域类型（VitalStatus, VitalEstimate, VitalReading, CsiFrame） |
| `preprocessor` | `src/preprocessor.rs` | EMA 预处理器，抑制静态环境分量，提取人体调制残差 |
| `breathing` | `src/breathing.rs` | 呼吸率提取器，使用 IIR 带通滤波 + 过零检测 |
| `heartrate` | `src/heartrate.rs` | 心率提取器，使用相位相干性加权 + 自相关峰值检测 |
| `anomaly` | `src/anomaly.rs` | 异常检测器，基于 Welford 在线算法计算 Z-score |
| `store` | `src/store.rs` | 生命体征存储，带容量限制的环形缓冲区 |

### 2.2 处理管道流程

```
CsiFrame (CSI 数据帧)
    ↓
CsiVitalPreprocessor::process() → Vec<f64> (残差信号)
    ↓
    ├─→ BreathingExtractor::extract() → VitalEstimate (呼吸率)
    └─→ HeartRateExtractor::extract() → VitalEstimate (心率)
            ↓
    VitalReading (组合读数)
            ↓
    ├─→ VitalAnomalyDetector::check() → Vec<AnomalyAlert>
    └─→ VitalSignStore::push() → 历史存储
```

### 2.3 各功能点详细目的

#### 2.3.1 预处理 (CsiVitalPreprocessor)

- **目的**: 消除静态环境（墙壁、家具）的 CSI 信号分量，保留人体运动引起的调制信号
- **算法**: EMA (指数移动平均) 预测滤波器
- **公式**: `prediction[n] = α * amplitude[n] + (1-α) * prediction[n-1]`
- **残差**: `residual = amplitude - prediction`
- **默认 α**: 0.05（慢跟踪，有效抑制静态分量）

#### 2.3.2 呼吸提取 (BreathingExtractor)

- **目的**: 从残差信号中提取呼吸引起的周期性位移（1-5mm 胸部运动）
- **频段**: 0.1-0.5 Hz (6-30 BPM)
- **算法**: 
  1. 多子载波加权融合（基于注意力权重）
  2. 2 阶 IIR 带通滤波器（谐振器拓扑）
  3. 过零率计算频率
- **最小数据**: 10 秒历史数据

#### 2.3.3 心率提取 (HeartRateExtractor)

- **目的**: 从相位相干性中提取心跳引起的微小位移（0.1-0.5mm 体表运动）
- **频段**: 0.8-2.0 Hz (48-120 BPM)
- **算法**:
  1. 相位相干性加权（相邻子载波相位差越小，相干性越高）
  2. 2 阶 IIR 带通滤波器
  3. 自相关峰值检测周期性
- **最小数据**: 5 秒历史数据
- **最小子载波**: 4 个（用于可靠估计）

#### 2.3.4 异常检测 (VitalAnomalyDetector)

- **目的**: 实时监测生命体征异常并生成临床告警
- **检测类型**:
  - **呼吸**: 呼吸暂停 (RR < 4)、呼吸过速 (RR > 30)、呼吸过缓 (RR < 8)
  - **心脏**: 心动过速 (HR > 100)、心动过缓 (HR < 50)
  - **统计**: 突变检测 (|Z-score| > threshold)
- **算法**: Welford 在线均值/方差计算

#### 2.3.5 数据存储 (VitalSignStore)

- **目的**: 存储历史生命体征读数，支持统计分析
- **容量**: 默认 3600 条（约 1 小时 @ 1Hz）
- **策略**: FIFO 淘汰（环形缓冲区语义）
- **统计**: 均值、极值、有效读数比例

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CsiFrame (CSI 数据帧)

```rust
pub struct CsiFrame {
    pub amplitudes: Vec<f64>,      // 每子载波幅度
    pub phases: Vec<f64>,          // 每子载波相位（弧度）
    pub n_subcarriers: usize,      // 子载波数量
    pub sample_index: u64,         // 单调递增采样索引
    pub sample_rate_hz: f64,       // 采样率 (Hz)
}
```

#### 3.1.2 VitalEstimate (单一生理参数估计)

```rust
pub struct VitalEstimate {
    pub value_bpm: f64,            // BPM 估计值
    pub confidence: f64,           // 置信度 [0.0, 1.0]
    pub status: VitalStatus,       // Valid/Degraded/Unreliable/Unavailable
}

pub enum VitalStatus {
    Valid,       // 临床级置信度
    Degraded,    // 置信度降低
    Unreliable,  // 不可靠（如单 RSSI 源）
    Unavailable, // 无法测量
}
```

#### 3.1.3 VitalReading (组合生命体征读数)

```rust
pub struct VitalReading {
    pub respiratory_rate: VitalEstimate,
    pub heart_rate: VitalEstimate,
    pub subcarrier_count: usize,   // 使用的子载波数量
    pub signal_quality: f64,       // 信号质量 [0.0, 1.0]
    pub timestamp_secs: f64,       // 时间戳（秒级 Unix）
}
```

#### 3.1.4 AnomalyAlert (异常告警)

```rust
pub struct AnomalyAlert {
    pub vital_type: String,        // "respiratory" | "cardiac"
    pub alert_type: String,        // "apnea" | "tachypnea" | "bradypnea" | "tachycardia" | "bradycardia" | "sudden_change"
    pub severity: f64,             // 严重度 [0.0, 1.0]
    pub message: String,           // 人类可读描述
}
```

### 3.2 关键算法实现

#### 3.2.1 IIR 带通滤波器（2 阶谐振器）

```rust
// 差分方程:
// y[n] = (1-r)*(x[n] - x[n-2]) + 2*r*cos(w0)*y[n-1] - r^2*y[n-2]
// 
// 其中:
// - r = 1 - bandwidth/2 (极点半径)
// - w0 = 中心频率 (band 中点)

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

#### 3.2.2 相位相干性计算

```rust
fn compute_phase_coherence_signal(residuals: &[f64], phases: &[f64], n: usize) -> f64 {
    let mut weighted_sum = 0.0;
    let mut weight_total = 0.0;
    
    for i in 0..n {
        // 计算相邻子载波相位差作为相干性权重
        let coherence = if i + 1 < n {
            let phase_diff = (phases[i + 1] - phases[i]).abs();
            (-phase_diff).exp()  // 相位差越小，相干性越高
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

#### 3.2.3 自相关峰值检测

```rust
fn autocorrelation_peak(signal: &[f64], sample_rate: f64, freq_low: f64, freq_high: f64) -> (usize, f64) {
    // 滞后范围对应目标频段
    let min_lag = (sample_rate / freq_high).floor() as usize;  // 高频 = 短周期
    let max_lag = (sample_rate / freq_low).ceil() as usize;    // 低频 = 长周期
    
    let mean = signal.iter().sum::<f64>() / signal.len() as f64;
    let acf0: f64 = signal.iter().map(|&x| (x - mean) * (x - mean)).sum();
    
    // 在滞后范围内搜索最大自相关
    let mut best_lag = 0;
    let mut best_acf = f64::MIN;
    
    for lag in min_lag..=max_lag {
        let acf: f64 = signal.iter().take(signal.len() - lag)
            .enumerate()
            .map(|(i, &x)| (x - mean) * (signal[i + lag] - mean))
            .sum();
        
        let normalized = acf / acf0;
        if normalized > best_acf {
            best_acf = normalized;
            best_lag = lag;
        }
    }
    
    (best_lag, best_acf)
}

// 频率计算: frequency = sample_rate / period_samples
// BPM 计算: bpm = frequency * 60.0
```

#### 3.2.4 Welford 在线统计

```rust
struct WelfordStats {
    count: u64,
    mean: f64,
    m2: f64,  // 方差计算的中间值
}

fn update(&mut self, value: f64) {
    self.count += 1;
    let delta = value - self.mean;
    self.mean += delta / self.count as f64;
    let delta2 = value - self.mean;
    self.m2 += delta * delta2;
}

fn variance(&self) -> f64 {
    if self.count < 2 { return 0.0; }
    self.m2 / (self.count - 1) as f64
}

fn z_score(&self, value: f64) -> f64 {
    let sd = self.variance().sqrt();
    if sd < 1e-10 { return 0.0; }
    (value - self.mean) / sd
}
```

### 3.3 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `n_subcarriers` | 56 | ESP32 子载波数量 |
| `sample_rate_hz` | 100.0 | CSI 采样率 |
| `breathing_window_secs` | 30.0 | 呼吸分析窗口 |
| `heart_window_secs` | 15.0 | 心率分析窗口 |
| `breathing_band` | 0.1-0.5 Hz | 呼吸频段 |
| `heart_band` | 0.8-2.0 Hz | 心率频段 |
| `ema_alpha` | 0.05 | EMA 平滑因子 |
| `z_threshold` | 2.5 | Z-score 异常阈值 |
| `min_subcarriers_hr` | 4 | 心率估计最小子载波数 |
| `store_capacity` | 3600 | 存储容量（约 1 小时） |

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals/src/
├── lib.rs           # 模块导出与文档
├── types.rs         # 领域类型定义 (174 行)
├── preprocessor.rs  # EMA 预处理器 (206 行)
├── breathing.rs     # 呼吸率提取器 (318 行)
├── heartrate.rs     # 心率提取器 (396 行)
├── anomaly.rs       # 异常检测器 (399 行)
└── store.rs         # 数据存储 (290 行)
```

### 4.2 公共 API 导出

```rust
// lib.rs 中导出的公共接口
pub use anomaly::{AnomalyAlert, VitalAnomalyDetector};
pub use breathing::BreathingExtractor;
pub use heartrate::HeartRateExtractor;
pub use preprocessor::CsiVitalPreprocessor;
pub use store::{VitalSignStore, VitalStats};
pub use types::{CsiFrame, VitalEstimate, VitalReading, VitalStatus};
```

### 4.3 关键代码路径

#### 4.3.1 预处理流程

```
CsiVitalPreprocessor::new(n_subcarriers, alpha)
    → process(&CsiFrame) → Option<Vec<f64>>
        → 首次调用: 初始化预测值，返回零残差
        → 后续调用: 计算 residual = amplitude - prediction
                  更新 prediction = α*amplitude + (1-α)*prediction
```

#### 4.3.2 呼吸提取流程

```
BreathingExtractor::new(n_subcarriers, sample_rate, window_secs)
    → extract(&residuals, &weights) → Option<VitalEstimate>
        → 多子载波加权融合
        → IIR 带通滤波 (0.1-0.5 Hz)
        → 历史缓冲区管理
        → 过零检测计算频率
        → 置信度评估 (SNR-based)
        → 返回 BPM + confidence + status
```

#### 4.3.3 心率提取流程

```
HeartRateExtractor::new(n_subcarriers, sample_rate, window_secs)
    → extract(&residuals, &phases) → Option<VitalEstimate>
        → 相位相干性加权融合
        → IIR 带通滤波 (0.8-2.0 Hz)
        → 历史缓冲区管理
        → 自相关峰值检测
        → 生理范围验证 (40-180 BPM)
        → 置信度评估 (ACF peak * subcarrier_factor)
        → 返回 BPM + confidence + status
```

#### 4.3.4 异常检测流程

```
VitalAnomalyDetector::new(window, z_threshold)
    → check(&VitalReading) → Vec<AnomalyAlert>
        → 更新历史缓冲区
        → Welford 更新统计量
        → 临床阈值检测 (apnea, tachycardia, etc.)
        → Z-score 突变检测
        → 返回告警列表
```

### 4.4 测试覆盖

每个模块都包含全面的单元测试：

| 测试文件 | 测试数量 | 关键测试 |
|----------|----------|----------|
| `types.rs` | 6 | 序列化往返、帧验证、克隆 |
| `preprocessor.rs` | 8 | 静态信号收敛、阶跃响应、重置 |
| `breathing.rs` | 10 | 正弦呼吸检测、过零计数、ESP32 默认配置 |
| `heartrate.rs` | 10 | 正弦心跳检测、自相关周期、相位相干性 |
| `anomaly.rs` | 12 | 心动过速/过缓检测、呼吸暂停、突变检测 |
| `store.rs` | 10 | 容量淘汰、统计计算、有效分数 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖配置

```toml
[dependencies]
tracing.workspace = true              # 日志/追踪
serde = { workspace = true, optional = true }  # 序列化（可选）

[dev-dependencies]
serde_json.workspace = true           # 测试用 JSON 序列化

[features]
default = ["serde"]
serde = ["dep:serde"]                 # 启用 serde 支持

[lints.rust]
unsafe_code = "forbid"                # 禁止 unsafe 代码

[lints.clippy]
all = "warn"
pedantic = "warn"
# ... 其他 lint 配置
```

### 5.2 工作空间依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `tracing` | workspace | 结构化日志记录 |
| `serde` | workspace | 类型序列化/反序列化 |
| `serde_json` | workspace | 测试中的 JSON 处理 |

### 5.3 内部 crate 关系

```
wifi-densepose-vitals
    ↑
    │ (被依赖)
    ├── wifi-densepose-wifiscan (CSI 数据源)
    ├── wifi-densepose-core (核心类型)
    └── wifi-densepose-hardware (硬件抽象)
```

**注意**: 当前 Cargo.toml 未显式声明对 `wifi-densepose-wifiscan` 的依赖，但通过文档引用表明设计意图上的关联。`CsiFrame` 类型在 `types.rs` 中本地定义，而非从其他 crate 导入。

### 5.4 外部 crate 引用

代码中通过文档注释引用了外部 crate 的实现模式：

- `wifi_densepose_wifiscan::pipeline::CoarseBreathingExtractor` - 呼吸提取参考实现
- `wifi_densepose_wifiscan::pipeline::PredictiveGate` - EMA 预处理器参考模式
- `vendor/ruvector/examples/dna` - 异常检测的 DNA 生物标记模式

### 5.5 序列化支持

当启用 `serde` feature 时，以下类型支持序列化：

- `VitalStatus` - 状态枚举
- `VitalEstimate` - 估计值
- `VitalReading` - 组合读数
- `AnomalyAlert` - 异常告警

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 算法风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **IIR 滤波器稳定性** | 2 阶 IIR 在极端参数下可能不稳定 | 可能产生 NaN 输出 |
| **自相关混叠** | 低采样率时可能出现频率混叠 | 心率估计错误 |
| **相位跳变** | 未处理相位卷绕 | 相位相干性计算误差 |
| **Z-score 冷启动** | 前 5 个样本无法检测异常 | 早期异常漏检 |

#### 6.1.2 实现风险

| 风险 | 位置 | 描述 |
|------|------|------|
| **f64 精度累积** | `WelfordStats` | 大量样本后均值精度下降 |
| **Vec 频繁 realloc** | `filtered_history` | `remove(0)` 导致 O(n) 移动 |
| **无边界检查** | `bandpass_filter` | 依赖 `n_subcarriers` 参数正确性 |
| **硬编码阈值** | `anomaly.rs` | 临床阈值固定，不适合所有人群 |

### 6.2 边界条件

#### 6.2.1 输入边界

```rust
// 最小子载波数量
assert!(n_subcarriers >= 1);  // preprocessor
assert!(n_subcarriers >= 4);  // heartrate (min_subcarriers)

// 最小历史数据
assert!(history_len >= sample_rate * 10.0);  // breathing
assert!(history_len >= sample_rate * 5.0);   // heartrate
assert!(count >= 5);  // anomaly detection warmup

// 有效频率范围
assert!(0.1 <= freq <= 0.5);  // breathing band (Hz)
assert!(0.8 <= freq <= 2.0);  // heart band (Hz)
assert!(40.0 <= bpm <= 180.0); // physiological range
```

#### 6.2.2 资源边界

- **内存**: `filtered_history` 最大 `sample_rate * window_secs * sizeof(f64)`
  - 呼吸: 100 * 30 * 8 = 24KB
  - 心率: 100 * 15 * 8 = 12KB
- **存储**: `VitalSignStore` 最大 `max_readings * sizeof(VitalReading)`
  - 默认 3600 条 ≈ 3600 * (估计 100 字节) ≈ 360KB

### 6.3 改进建议

#### 6.3.1 性能优化

1. **环形缓冲区替换 Vec**
   ```rust
   // 当前: O(n) remove(0)
   self.filtered_history.remove(0);
   
   // 建议: 使用 ringbuf crate 或自定义环形缓冲区
   // 实现 O(1) 插入/淘汰
   ```

2. **SIMD 优化**
   - 子载波加权融合可使用 `std::simd` 或 `packed_simd`
   - 自相关计算可并行化

3. **增量计算**
   - 自相关可使用 FFT 加速（大窗口时）
   - 零交叉检测可增量更新

#### 6.3.2 功能增强

1. **自适应阈值**
   ```rust
   // 当前: 固定临床阈值
   if hr > 100.0 { /* tachycardia */ }
   
   // 建议: 基于人口统计学的自适应阈值
   fn adaptive_threshold(age: u8, activity_level: Activity) -> Thresholds;
   ```

2. **多频段分析**
   - 添加儿童/婴儿频段支持
   - 运动员心动过缓检测模式

3. **信号质量评估**
   - 添加 CSI 子载波质量度量
   - 动态权重调整

4. **持久化存储**
   ```rust
   // 当前: 内存存储
   // 建议: 集成 ruvector-temporal-tensor (ADR-021 phase 2)
   pub struct TieredStore {
       hot: VitalSignStore,      // 内存
       warm: TemporalTensor,     // 本地磁盘
       cold: ObjectStorage,      // 云存储
   }
   ```

#### 6.3.3 代码质量

1. **错误处理**
   - 当前使用 `Option` 返回，建议添加具体错误类型
   ```rust
   pub enum VitalError {
       InsufficientData { required: usize, have: usize },
       InvalidSubcarrierCount { min: usize, got: usize },
       FilterUnstable { poles: Complex<f64> },
   }
   ```

2. **配置结构体**
   - 当前使用构造函数参数，建议添加配置结构体
   ```rust
   pub struct VitalsConfig {
       pub preprocessor: PreprocessorConfig,
       pub breathing: BreathingConfig,
       pub heart_rate: HeartRateConfig,
       pub anomaly: AnomalyConfig,
   }
   ```

3. **trait 抽象**
   - 定义 `Extractor` trait 统一呼吸/心率提取器接口
   ```rust
   pub trait Extractor {
       type Input;
       type Output;
       fn extract(&mut self, input: &Self::Input) -> Option<Self::Output>;
       fn reset(&mut self);
   }
   ```

#### 6.3.4 测试增强

1. **模糊测试**
   - 使用 `proptest` 生成随机 CSI 数据
   - 测试数值稳定性

2. **基准测试**
   - 添加 `criterion` 基准测试
   - 测量端到端延迟

3. **集成测试**
   - 与 `wifi-densepose-wifiscan` 集成测试
   - 使用真实 ESP32 CSI 数据

### 6.4 安全考虑

1. **数值安全**
   - 当前已禁止 `unsafe_code`
   - 建议添加 `debug_assert!` 检查 NaN/Inf

2. **DoS 防护**
   - 限制最大子载波数量
   - 限制最大窗口大小

---

## 7. 总结

`wifi-densepose-vitals` 是一个设计精良的生命体征提取 crate，实现了从 WiFi CSI 数据中提取呼吸率和心率的完整管道。其核心优势包括：

1. **纯 Rust 实现**: 无 unsafe 代码，内存安全
2. **模块化设计**: 清晰的四阶段管道（预处理 → 呼吸提取 → 心率提取 → 异常检测）
3. **临床级检测**: 支持呼吸暂停、心动过速/过缓等异常检测
4. **ESP32 优化**: 针对 56 子载波、100Hz 采样率优化

主要改进方向包括性能优化（环形缓冲区、SIMD）、功能增强（自适应阈值、多频段）和代码质量提升（错误处理、trait 抽象）。

---

**文档生成信息**:
- 源文件总行数: ~1783 行（含测试）
- 测试覆盖率: 每个公共模块均有单元测试
- 文档完整性: 所有公共 API 均有 rustdoc 注释
