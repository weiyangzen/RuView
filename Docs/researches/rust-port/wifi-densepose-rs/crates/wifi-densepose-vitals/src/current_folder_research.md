# wifi-densepose-vitals 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals/src`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 模块定位

`wifi-densepose-vitals` 是 WiFi-DensePose 系统的**生命体征提取核心 crate**，专门负责从 WiFi 信道状态信息 (CSI) 中提取**呼吸率**和**心率**。该 crate 实现了 ADR-021 架构决策，面向 ESP32 硬件平台优化，设计目标是在资源受限的边缘设备上实现临床级别的生命体征监测。

### 1.2 核心职责

| 职责领域 | 具体功能 |
|---------|---------|
| **信号预处理** | 使用 EMA (指数移动平均) 滤波器抑制静态环境分量，提取人体运动引起的信号残差 |
| **呼吸率提取** | 在 0.1-0.5 Hz 频段进行带通滤波，通过过零率分析计算呼吸频率 (6-30 BPM) |
| **心率提取** | 在 0.8-2.0 Hz 频段进行带通滤波，使用自相关峰值检测计算心率 (48-120 BPM) |
| **异常检测** | 基于 Welford 在线统计算法进行 Z-score 分析，检测呼吸暂停、心动过速/过缓等异常 |
| **数据存储** | 提供带容量限制的环形缓冲区存储生命体征读数，支持历史趋势分析 |

### 1.3 应用场景

1. **灾难救援 (MAT)**: 在 `wifi-densepose-mat` crate 中用于检测被困幸存者的生命体征
2. **临床监测**: 非接触式患者呼吸和心率持续监测
3. **智能家居**: 老人跌倒检测和健康监测
4. **安防监控**: 隐蔽区域的人员存在检测和生命体征确认

---

## 2. 功能点目的

### 2.1 四阶段处理流水线

```
┌─────────────────┐    ┌──────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Preprocessor   │ -> │ Breathing Extract│ -> │ HeartRate Extract│ -> │Anomaly Detector │
│   (EMA滤波)      │    │ (0.1-0.5 Hz BPF) │    │ (0.8-2.0 Hz ACF) │    │ (Z-score检测)    │
└─────────────────┘    └──────────────────┘    └──────────────────┘    └─────────────────┘
        │                       │                       │                      │
        v                       v                       v                      v
   静态抑制残差            呼吸频率(BPM)            心率(BPM)            临床异常告警
```

### 2.2 各模块功能详解

#### 2.2.1 CsiVitalPreprocessor (preprocessor.rs)

**目的**: 消除静态环境（墙壁、家具等）对 CSI 信号的影响，分离出由人体呼吸和心跳引起的微弱信号变化。

**核心机制**:
- 对每个子载波独立维护 EMA 预测值
- 计算观测值与预测值的残差: `residual = observed - predicted`
- 使用较小的 alpha 值 (默认 0.05) 实现慢速跟踪，更好地抑制静态分量
- 第一帧作为基线，残差为零

**配置参数**:
```rust
pub struct CsiVitalPreprocessor {
    predictions: Vec<f64>,      // 每子载波EMA预测值
    initialized: Vec<bool>,     // 初始化状态标记
    alpha: f64,                 // EMA平滑因子 (0.001-0.999)
    n_subcarriers: usize,       // 子载波数量 (ESP32默认56)
}
```

#### 2.2.2 BreathingExtractor (breathing.rs)

**目的**: 从预处理后的残差信号中提取呼吸频率。

**技术原理**:
- **频段选择**: 成人正常呼吸频率为 6-30 BPM，对应 0.1-0.5 Hz
- **滤波器**: 2阶 IIR 带通滤波器，使用谐振器拓扑结构
- **频率估计**: 过零率分析 (Zero-crossing rate)
- **置信度计算**: 基于信噪比 (SNR) 的置信度评估

**算法流程**:
1. 对多子载波残差进行加权融合 (使用注意力权重)
2. 应用 IIR 带通滤波器: `y[n] = (1-r)*(x[n]-x[n-2]) + 2*r*cos(w0)*y[n-1] - r^2*y[n-2]`
3. 累积至少 10 秒数据后进行过零率分析
4. 验证频率在呼吸带内后计算 BPM

#### 2.2.3 HeartRateExtractor (heartrate.rs)

**目的**: 从 CSI 相位相干性中提取心率信号。

**技术挑战**: 心跳引起的体表位移 (~0.1-0.5mm) 比呼吸 (~1-5mm) 弱约 10 倍，需要利用多子载波相位相干性增强信号。

**核心算法**:
- **相位相干加权**: 相邻子载波相位差越小，相干性越高，权重越大
  ```rust
  coherence = exp(-|phase_diff|)
  ```
- **自相关峰值检测**: 在心脏频段 (0.8-2.0 Hz) 内搜索自相关峰值
- **滞后范围计算**: 
  - min_lag = sample_rate / freq_high (最高频率 = 最短周期)
  - max_lag = sample_rate / freq_low (最低频率 = 最长周期)

**信号处理流程**:
1. 计算相位相干加权信号
2. 应用心脏频段 IIR 带通滤波
3. 累积至少 5 秒数据
4. 自相关分析寻找主导周期性
5. 验证 BPM 在生理范围 (40-180)

#### 2.2.4 VitalAnomalyDetector (anomaly.rs)

**目的**: 实时监测生命体征异常，生成临床告警。

**检测机制**:
- **Welford 在线统计算法**: 数值稳定地计算运行均值和方差
  ```rust
  // 增量更新公式
  delta = value - mean
  mean += delta / count
  delta2 = value - mean
  m2 += delta * delta2
  variance = m2 / (count - 1)
  ```

**异常类型**:

| 异常类型 | 触发条件 | 严重程度计算 |
|---------|---------|-------------|
| Apnea (呼吸暂停) | RR < 4 BPM | 固定 0.9 |
| Tachypnea (呼吸过速) | RR > 30 BPM | `(RR-30)/20` clamp 到 [0.3, 1.0] |
| Bradypnea (呼吸过缓) | RR < 8 BPM | `(8-RR)/8` clamp 到 [0.3, 0.8] |
| Tachycardia (心动过速) | HR > 100 BPM | `(HR-100)/80` clamp 到 [0.3, 1.0] |
| Bradycardia (心动过缓) | HR < 50 BPM | `(50-HR)/30` clamp 到 [0.3, 1.0] |
| Sudden Change (突变) | \|z-score\| > threshold | `\|z\|/(threshold*2)` clamp 到 [0.2, 1.0] |

**Z-score 阈值**: 默认 2.5，可通过 `new(window, z_threshold)` 配置

#### 2.2.5 VitalSignStore (store.rs)

**目的**: 存储生命体征读数，支持历史趋势分析和统计查询。

**设计特点**:
- 环形缓冲区语义，自动淘汰最旧数据
- 默认容量 3600 条读数 (~1小时@1Hz)
- 提供统计摘要: 均值、最小/最大值、有效读数比例

**数据结构**:
```rust
pub struct VitalStats {
    pub count: usize,           // 读数数量
    pub rr_mean: f64,           // 平均呼吸率
    pub hr_mean: f64,           // 平均心率
    pub rr_min/max: f64,        // 呼吸率范围
    pub hr_min/max: f64,        // 心率范围
    pub valid_fraction: f64,    // 有效读数比例
}
```

---

## 3. 具体技术实现

### 3.1 关键数据类型 (types.rs)

```rust
/// CSI帧输入结构
pub struct CsiFrame {
    pub amplitudes: Vec<f64>,      // 每子载波幅度
    pub phases: Vec<f64>,          // 每子载波相位 (弧度)
    pub n_subcarriers: usize,      // 子载波数量
    pub sample_index: u64,         // 单调递增采样索引
    pub sample_rate_hz: f64,       // 采样率 (ESP32通常为100Hz)
}

/// 单一生理参数估计
pub struct VitalEstimate {
    pub value_bpm: f64,            // BPM值
    pub confidence: f64,           // 置信度 [0.0, 1.0]
    pub status: VitalStatus,       // Valid/Degraded/Unreliable/Unavailable
}

/// 组合生命体征读数
pub struct VitalReading {
    pub respiratory_rate: VitalEstimate,
    pub heart_rate: VitalEstimate,
    pub subcarrier_count: usize,
    pub signal_quality: f64,
    pub timestamp_secs: f64,
}
```

### 3.2 IIR 带通滤波器实现

两个提取器 (`BreathingExtractor` 和 `HeartRateExtractor`) 使用相同的 2阶 IIR 谐振器结构:

```rust
// 滤波器系数计算
let omega_low = 2.0 * PI * freq_low / sample_rate;
let omega_high = 2.0 * PI * freq_high / sample_rate;
let bw = omega_high - omega_low;           // 带宽
let center = midpoint(omega_low, omega_high); // 中心频率
let r = 1.0 - bw / 2.0;                    // 极点半径
let cos_w0 = center.cos();

// 差分方程
output = (1.0 - r) * (input - x2) + 2.0 * r * cos_w0 * y1 - r * r * y2;
```

**状态变量** (`IirState`):
- `x1, x2`: 输入延迟线 (前一、前二采样)
- `y1, y2`: 输出延迟线 (前一、前二采样)

### 3.3 自相关峰值检测算法

```rust
fn autocorrelation_peak(signal, sample_rate, freq_low, freq_high) -> (period_samples, peak_acf) {
    // 1. 计算滞后范围
    min_lag = floor(sample_rate / freq_high);  // 最短周期
    max_lag = ceil(sample_rate / freq_low);    // 最长周期
    
    // 2. 零均值化
    mean = signal.sum() / n;
    
    // 3. 计算lag=0处的ACF用于归一化
    acf0 = sum((x - mean)^2);
    
    // 4. 在滞后范围内搜索峰值
    for lag in min_lag..=max_lag {
        acf = sum((x[i] - mean) * (x[i+lag] - mean));
        normalized_acf = acf / acf0;
        // 跟踪最大归一化ACF
    }
    
    // 5. 返回最佳滞后和峰值强度
    (best_lag, best_acf)
}
```

### 3.4 置信度计算

**呼吸率置信度**:
```rust
confidence = (peak / noise).min(1.0) / 5.0
// 其中 peak = max(|signal|), noise = sqrt(variance)
```

**心率置信度**:
```rust
subcarrier_factor = if n >= min_subcarriers { 1.0 } else { n / min_subcarriers };
confidence = (acf_peak * subcarrier_factor).clamp(0.0, 1.0);
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
wifi-densepose-vitals/src/
├── lib.rs           # 模块导出和文档示例
├── types.rs         # 核心数据类型定义 (174行)
├── preprocessor.rs  # EMA预处理器 (206行)
├── breathing.rs     # 呼吸率提取器 (318行)
├── heartrate.rs     # 心率提取器 (396行)
├── anomaly.rs       # 异常检测器 (399行)
└── store.rs         # 数据存储 (290行)
```

### 4.2 关键代码路径

#### 4.2.1 完整处理流程

**入口**: `lib.rs` 中的使用示例 (lines 28-66)

```rust
// 1. 初始化各阶段处理器
let mut preprocessor = CsiVitalPreprocessor::new(56, 0.05);
let mut breathing = BreathingExtractor::new(56, 100.0, 30.0);
let mut heartrate = HeartRateExtractor::new(56, 100.0, 15.0);
let mut anomaly = VitalAnomalyDetector::default_config();
let mut store = VitalSignStore::new(3600);

// 2. 处理CSI帧
if let Some(residuals) = preprocessor.process(&frame) {
    let weights = vec![1.0 / 56.0; 56];
    let rr = breathing.extract(&residuals, &weights);
    let hr = heartrate.extract(&residuals, &frame.phases);
    
    // 3. 组合读数
    let reading = VitalReading { ... };
    
    // 4. 异常检测和存储
    let alerts = anomaly.check(&reading);
    store.push(reading);
}
```

#### 4.2.2 预处理器关键路径

**文件**: `preprocessor.rs`
- **初始化**: `CsiVitalPreprocessor::new()` (lines 35-42)
- **处理**: `process()` (lines 59-84)
  - 首次观测初始化 (lines 74-79)
  - EMA更新公式 (lines 72-73)
- **ESP32默认配置**: `esp32_default()` (lines 47-49)

#### 4.2.3 呼吸提取关键路径

**文件**: `breathing.rs`
- **提取主函数**: `extract()` (lines 87-147)
  - 加权融合 (lines 95-103)
  - 带通滤波 (line 106)
  - 历史窗口管理 (lines 109-113)
  - 过零率计算 (lines 122-124)
- **IIR滤波器**: `bandpass_filter()` (lines 152-172)
- **置信度计算**: `compute_confidence()` (lines 199-222)

#### 4.2.4 心率提取关键路径

**文件**: `heartrate.rs`
- **提取主函数**: `extract()` (lines 90-154)
  - 相位相干信号计算 (line 99)
  - 自相关峰值检测 (lines 118-119)
- **相位相干加权**: `compute_phase_coherence_signal()` (lines 203-234)
- **自相关分析**: `autocorrelation_peak()` (lines 240-293)

#### 4.2.5 异常检测关键路径

**文件**: `anomaly.rs`
- **检测主函数**: `check()` (lines 120-216)
  - 呼吸异常检测 (lines 145-182)
  - 心率异常检测 (lines 184-213)
- **Welford统计**: `WelfordStats` 结构体 (lines 32-74)

### 4.3 测试覆盖

每个模块都包含全面的单元测试:

| 模块 | 测试数量 | 关键测试 |
|-----|---------|---------|
| types.rs | 5 | serde_roundtrip, csi_frame_validation |
| preprocessor.rs | 7 | static_signal_converge, step_change_produces_large_residual |
| breathing.rs | 9 | sinusoidal_breathing_detected, confidence_computation |
| heartrate.rs | 9 | sinusoidal_heartbeat_detected, autocorrelation_finds_known_period |
| anomaly.rs | 12 | detects_tachycardia, detects_apnea, welford_stats_basic |
| store.rs | 9 | eviction_at_capacity, stats_computation |

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
                    ┌─────────────────────┐
                    │  wifi-densepose-vitals │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        v                      v                      v
┌───────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ wifi-densepose│    │ wifi-densepose  │    │ wifi-densepose  │
│   -hardware   │    │      -mat       │    │   -wifiscan     │
│  (CSI数据源)   │    │  (灾难救援应用)  │    │ (信号处理管道)  │
└───────────────┘    └─────────────────┘    └─────────────────┘
```

### 5.2 上游依赖 (调用方)

#### 5.2.1 wifi-densepose-mat (主要调用方)

**文件**: `crates/wifi-densepose-mat/src/lib.rs`

MAT crate 在 `DisasterResponse` 结构体中集成生命体征检测:

```rust
pub struct DisasterResponse {
    detection_pipeline: DetectionPipeline,
    // ...
}

async fn scan_cycle(&mut self) -> Result<()> {
    // 处理CSI数据通过检测管道
    let detection_result = self.detection_pipeline.process_zone(zone).await?;
    if let Some(vital_signs) = detection_result {
        // 使用ensemble分类器结合呼吸+心跳+运动信号
        let ensemble_result = self.ensemble_classifier.classify(&vital_signs);
        // ...
    }
}
```

#### 5.2.2 wifi-densepose-hardware (数据源)

**文件**: `crates/wifi-densepose-hardware/src/csi_frame.rs`

Hardware crate 提供原始 CSI 帧，通过 `to_amplitude_phase()` 转换为 vitals crate 可用的格式:

```rust
impl CsiFrame {
    pub fn to_amplitude_phase(&self) -> (Vec<f64>, Vec<f64>) {
        let amplitudes = self.subcarriers.iter()
            .map(|sc| sqrt(I² + Q²))
            .collect();
        let phases = self.subcarriers.iter()
            .map(|sc| atan2(Q, I))
            .collect();
        (amplitudes, phases)
    }
}
```

#### 5.2.3 wifi-densepose-wifiscan (算法参考)

**文件**: `crates/wifi-densepose-wifiscan/src/pipeline/`

Vitals crate 的算法设计与 wifiscan crate 的管道组件共享相同的设计模式:

| Vitals组件 | Wifiscan参考实现 | 关系 |
|-----------|-----------------|------|
| `CsiVitalPreprocessor` | `PredictiveGate` | 相同的EMA残差模式，f64 vs f32 |
| `BreathingExtractor` | `CoarseBreathingExtractor` | 相同的IIR带通+过零率算法 |

**关键差异**:
- wifiscan 使用 `f32` 和 RSSI 数据，面向多 BSSID 扫描
- vitals 使用 `f64` 和 CSI 子载波数据，面向 ESP32 高分辨率 CSI

### 5.3 下游依赖 (被调用方)

Vitals crate 是叶节点 crate，没有内部下游依赖。它只依赖于:

**Cargo.toml 依赖**:
```toml
[dependencies]
tracing.workspace = true
serde = { workspace = true, optional = true }
```

**特性标志**:
- `serde` (默认启用): 支持生命体征类型的序列化/反序列化

### 5.4 外部 crate 依赖

| Crate | 用途 | 是否必须 |
|-------|------|---------|
| tracing | 日志和性能追踪 | 是 |
| serde | 序列化支持 | 可选 (默认启用) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性风险

**风险点**: IIR 滤波器在长时间运行后可能积累数值误差

**证据**: 
- `breathing.rs` line 153-171: IIR 滤波器使用递归结构
- 没有定期重置机制（仅在显式调用 `reset()` 时重置）

**缓解措施**:
- 当前实现依赖 `f64` 精度提供足够的数值范围
- 建议在实际部署中添加定期自动重置或数值溢出检测

#### 6.1.2 内存分配风险

**风险点**: 使用 `Vec::remove(0)` 实现 FIFO，导致 O(n) 时间复杂度

**代码位置**:
- `breathing.rs` line 112-113: `self.filtered_history.remove(0)`
- `heartrate.rs` line 107-109: 相同模式
- `anomaly.rs` line 129, 133: 历史记录移除
- `store.rs` line 61: 读数淘汰

**影响**: 在高频采样场景下，历史缓冲区维护可能成为性能瓶颈

#### 6.1.3 多子载波依赖风险

**风险点**: 心率提取要求至少 4 个子载波 (`min_subcarriers: 4`)

**代码位置**: `heartrate.rs` line 52, 134-138

**影响**: 单天线或低带宽模式可能无法可靠检测心率

### 6.2 边界条件

#### 6.2.1 采样率边界

| 参数 | 最小值 | 默认值 | 最大值 | 说明 |
|-----|-------|-------|-------|------|
| 呼吸提取采样率 | > 1 Hz | 100 Hz | 无限制 | 需满足奈奎斯特准则 (>1 Hz) |
| 心率提取采样率 | > 4 Hz | 100 Hz | 无限制 | 需满足奈奎斯特准则 (>4 Hz) |
| 分析窗口 (呼吸) | 10 秒 | 30 秒 | 无限制 | 少于10秒返回 None |
| 分析窗口 (心率) | 5 秒 | 15 秒 | 无限制 | 少于5秒返回 None |

#### 6.2.2 生理范围边界

| 参数 | 有效范围 | 异常触发 |
|-----|---------|---------|
| 呼吸率 | 6-30 BPM | < 4 (Apnea), > 30 (Tachypnea), < 8 (Bradypnea) |
| 心率 | 40-180 BPM | > 100 (Tachycardia), < 50 (Bradycardia) |

#### 6.2.3 置信度阈值

| 状态 | 呼吸率阈值 | 心率阈值 |
|-----|-----------|---------|
| Valid | >= 0.7 | >= 0.6 且子载波 >= 4 |
| Degraded | >= 0.4 | >= 0.3 |
| Unreliable | < 0.4 | < 0.3 |

### 6.3 改进建议

#### 6.3.1 性能优化

**优先级: 高**

1. **环形缓冲区替换 Vec**
   ```rust
   // 当前 (O(n) 移除)
   self.filtered_history.remove(0);
   
   // 建议: 使用 ringbuf 或自定义环形缓冲区实现 O(1) 操作
   ```

2. **批量处理接口**
   - 当前 API 设计为逐帧处理
   - 建议添加 `process_batch(frames: &[CsiFrame])` 接口减少函数调用开销

#### 6.3.2 功能增强

**优先级: 中**

1. **自适应阈值**
   - 当前 Z-score 阈值固定为 2.5
   - 建议实现基于历史数据的自适应阈值调整

2. **多频段心率检测**
   - 当前仅使用 0.8-2.0 Hz 频段
   - 建议添加对运动员心动过缓 (< 40 BPM) 的支持

3. **信号质量评估**
   - 当前 `signal_quality` 由调用方提供
   - 建议基于 CSI 幅度方差和相位连续性自动计算

#### 6.3.3 可靠性改进

**优先级: 中**

1. **数值溢出保护**
   ```rust
   // 在 IIR 滤波器中添加饱和检查
   if output.is_nan() || output.is_infinite() {
       self.reset();
       return 0.0;
   }
   ```

2. **异常检测滞后避免**
   - 当前需要至少 5 个读数才开始异常检测
   - 建议添加基于先验知识的初始阈值

3. **子载波选择策略**
   - 当前使用统一权重或外部提供权重
   - 建议实现基于 SNR 的自适应子载波选择

#### 6.3.4 代码质量

**优先级: 低**

1. **统一错误类型**
   - 当前使用 `Option<T>` 返回结果
   - 建议定义 `VitalError` 枚举提供更详细的错误信息

2. **常量提取**
   - 许多魔法数字分散在代码中 (如 0.05, 2.5, 10.0)
   - 建议提取为模块级常量或配置参数

3. **文档完善**
   - 添加更多关于算法参数选择的文档
   - 提供不同场景 (临床/救援/家居) 的配置建议

---

## 7. 附录

### 7.1 算法参考

| 算法 | 来源 | 用途 |
|-----|------|------|
| EMA Predictor | wifiscan::PredictiveGate | 静态抑制 |
| IIR Bandpass | 2nd-order resonator | 频段分离 |
| Welford's Algorithm | vendor/ruvector/examples/dna | 在线统计 |
| Zero-crossing Rate | DSP standard | 频率估计 |
| Autocorrelation | DSP standard | 周期性检测 |

### 7.2 相关 ADR

- **ADR-021**: ESP32 CSI-grade vital sign extraction (本 crate 的实现依据)
- **ADR-018**: CSI 数据格式和传输协议
- **ADR-022**: Signal Intelligence pipeline (wifiscan crate)

### 7.3 测试执行

```bash
# 运行本 crate 的所有测试
cd rust-port/wifi-densepose-rs
cargo test -p wifi-densepose-vitals

# 运行带 serde 特性的测试
cargo test -p wifi-densepose-vitals --features serde
```

---

*文档结束*
