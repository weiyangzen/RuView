# ind_structural_vibration.rs 研究文档

## 场景与职责

本模块实现**结构振动监控**，属于 ADR-041 Category 5 Industrial（工业与专业应用）模块。主要用于检测建筑物振动、地震活动和结构应力，特别适用于无人值守空间的安全监控。

### 核心应用场景
- **地震监测**：建筑物地震响应检测和结构健康评估
- **工业设施**：工厂、发电站的机械振动监控
- **桥梁/隧道**：基础设施结构完整性监测
- **数据中心**：服务器机房环境振动检测（可能影响硬盘性能）
- **博物馆/档案馆**：珍贵文物保存环境的微振动监控

### 技术原理
当空间无人时，CSI 相位应该高度稳定（噪声底约 0.02 弧度）。偏离此基线表明存在结构事件：
- **地震**：宽带能量增加（>1 Hz），影响所有子载波
- **机械共振**：窄带谐波，特定子载波组周期性变化
- **结构漂移**：缓慢的单调相位变化，表明材料应力或热膨胀

---

## 功能点目的

### 1. 地震检测（Seismic Detection）
- **目的**：检测地震引起的宽带振动
- **触发条件**：RMS > 0.15 且 >60% 子载波受影响
- **防抖**：4 帧确认
- **冷却**：200 帧（10 秒）

### 2. 机械共振检测（Mechanical Resonance Detection）
- **目的**：检测机械设备的窄带振动（如电机、泵、压缩机）
- **触发条件**：自相关峰值比 > 3.0 且 RMS > 噪声底 2 倍
- **频率估计**：通过自相关滞后计算主导频率（20 Hz / lag）
- **防抖**：6 帧确认

### 3. 结构漂移检测（Structural Drift Detection）
- **目的**：检测缓慢的结构变形（材料应力、热膨胀）
- **触发条件**：持续 600 帧（30 秒）单调变化，平均漂移率 > 0.0005 rad/帧
- **冷却**：600 帧（30 秒）

### 4. 振动频谱报告（Vibration Spectrum Report）
- **目的**：周期性输出振动水平用于趋势分析
- **频率**：每 100 帧（5 秒）

---

## 具体技术实现

### 关键常量定义

```rust
const MAX_SC: usize = 32;                     // 最大子载波数
const PHASE_HISTORY_LEN: usize = 40;          // 相位历史深度（2秒 @ 20Hz）
const MAX_LAGS: usize = 20;                   // 自相关滞后数
const PHASE_NOISE_FLOOR: f32 = 0.02;          // 相位噪声底（弧度）
const SEISMIC_THRESH: f32 = 0.15;             // 地震检测阈值
const RESONANCE_PEAK_RATIO: f32 = 3.0;        // 共振峰值比阈值
const DRIFT_RATE_THRESH: f32 = 0.0005;        // 漂移率阈值（rad/帧）
const DRIFT_MIN_FRAMES: u32 = 600;            // 最小漂移持续时间（30秒）
const SEISMIC_DEBOUNCE: u8 = 4;               // 地震检测防抖
const RESONANCE_DEBOUNCE: u8 = 6;             // 共振检测防抖
const SEISMIC_COOLDOWN: u16 = 200;            // 地震告警冷却
const RESONANCE_COOLDOWN: u16 = 200;          // 共振告警冷却
const DRIFT_COOLDOWN: u16 = 600;              // 漂移告警冷却
const SPECTRUM_REPORT_INTERVAL: u32 = 100;    // 频谱报告间隔（5秒）
```

### Event ID 分配（540-543 系列）

| Event ID | 常量名 | 含义 | 值编码 |
|----------|--------|------|--------|
| 540 | `EVENT_SEISMIC_DETECTED` | 地震检测 | RMS 振动水平 |
| 541 | `EVENT_MECHANICAL_RESONANCE` | 机械共振 | 主导频率（Hz） |
| 542 | `EVENT_STRUCTURAL_DRIFT` | 结构漂移 | 漂移率（rad/秒） |
| 543 | `EVENT_VIBRATION_SPECTRUM` | 振动频谱 | RMS 水平 |

### 核心数据结构

```rust
pub struct StructuralVibrationMonitor {
    // 相位历史（环形缓冲区）
    phase_history: [[f32; MAX_SC]; PHASE_HISTORY_LEN],
    hist_idx: usize,                    // 当前写入位置
    hist_len: usize,                    // 当前历史长度
    
    // 基线校准
    baseline_phase: [f32; MAX_SC],      // 基线相位
    baseline_set: bool,                 // 校准完成标志
    calib_phase_sum: [f32; MAX_SC],     // 校准累加器
    calib_count: u32,                   // 校准帧计数
    
    // 漂移跟踪
    drift_accumulator: [f32; MAX_SC],   // 每子载波累积漂移
    drift_direction: [i8; MAX_SC],      // 漂移方向：+1/-1/0
    drift_frames: u32,                  // 连续漂移帧计数
    
    // 防抖与冷却
    seismic_debounce: u8,
    resonance_debounce: u8,
    seismic_cooldown: u16,
    resonance_cooldown: u16,
    drift_cooldown: u16,
    
    frame_count: u32,                   // 帧计数器
    last_rms: f32,                      // 最近 RMS 水平
    last_dominant_lag: usize,           // 最近主导滞后
}
```

### 关键处理流程

#### `process_frame()` 主处理流程

```rust
pub fn process_frame(
    &mut self,
    phases: &[f32],           // 每子载波相位值
    amplitudes: &[f32],       // 每子载波幅度值（当前未使用）
    variance: &[f32],         // 每子载波方差值（当前未使用）
    presence: i32,            // 主机报告的存在标志
) -> &[(i32, f32)]
```

**处理步骤详解：**

##### Step 0: 输入验证与冷却递减
```rust
let n_sc = phases.len().min(amplitudes.len()).min(variance.len()).min(MAX_SC);
if n_sc < 4 {
    return &[];
}

// 递减冷却计时器
if self.seismic_cooldown > 0 { self.seismic_cooldown -= 1; }
if self.resonance_cooldown > 0 { self.resonance_cooldown -= 1; }
if self.drift_cooldown > 0 { self.drift_cooldown -= 1; }
```

##### Step 1: 存储相位历史
```rust
for i in 0..n_sc {
    self.phase_history[self.hist_idx][i] = phases[i];
}
self.hist_idx = (self.hist_idx + 1) % PHASE_HISTORY_LEN;
if self.hist_len < PHASE_HISTORY_LEN {
    self.hist_len += 1;
}
```

##### Step 2: 基线校准
```rust
if !self.baseline_set {
    if presence == 0 {  // 只在空间为空时校准
        for i in 0..n_sc {
            self.calib_phase_sum[i] += phases[i];
        }
        self.calib_count += 1;
        
        if self.calib_count >= 100 {
            let n = self.calib_count as f32;
            for i in 0..n_sc {
                self.baseline_phase[i] = self.calib_phase_sum[i] / n;
            }
            self.baseline_set = true;
        }
    }
    return &[];
}
```

##### Step 3: 有人时跳过分析
```rust
if presence > 0 {
    // 人类存在会掩盖结构信号
    self.drift_frames = 0;
    for i in 0..n_sc {
        self.drift_direction[i] = 0;
        self.drift_accumulator[i] = 0.0;
    }
    return &[];
}
```

##### Step 4: 计算相位偏差 RMS
```rust
let rms = self.compute_phase_rms(phases, n_sc);
self.last_rms = rms;
```

##### Step 5: 地震检测
```rust
if rms > SEISMIC_THRESH {
    let broadband = self.check_broadband(phases, n_sc);
    if broadband {
        self.seismic_debounce = self.seismic_debounce.saturating_add(1);
        if self.seismic_debounce >= SEISMIC_DEBOUNCE
            && self.seismic_cooldown == 0
        {
            self.seismic_cooldown = SEISMIC_COOLDOWN;
            emit EVENT_SEISMIC_DETECTED(rms);
        }
    }
} else {
    self.seismic_debounce = 0;
}
```

##### Step 6: 机械共振检测
```rust
if self.hist_len >= PHASE_HISTORY_LEN {
    let (peak_ratio, dominant_lag) = self.compute_autocorrelation_peak(n_sc);
    self.last_dominant_lag = dominant_lag;
    
    if peak_ratio > RESONANCE_PEAK_RATIO && rms > PHASE_NOISE_FLOOR * 2.0 {
        self.resonance_debounce = self.resonance_debounce.saturating_add(1);
        if self.resonance_debounce >= RESONANCE_DEBOUNCE
            && self.resonance_cooldown == 0
        {
            self.resonance_cooldown = RESONANCE_COOLDOWN;
            let freq = if dominant_lag > 0 {
                20.0 / dominant_lag as f32
            } else { 0.0 };
            emit EVENT_MECHANICAL_RESONANCE(freq);
        }
    } else {
        self.resonance_debounce = 0;
    }
}
```

##### Step 7: 结构漂移检测
```rust
self.update_drift_tracking(phases, n_sc);
if self.drift_frames >= DRIFT_MIN_FRAMES
    && self.drift_cooldown == 0
{
    let avg_drift = self.compute_average_drift(n_sc);
    if fabsf(avg_drift) > DRIFT_RATE_THRESH {
        self.drift_cooldown = DRIFT_COOLDOWN;
        emit EVENT_STRUCTURAL_DRIFT(avg_drift * 20.0);  // 转换为 rad/秒
    }
}
```

##### Step 8: 周期性频谱报告
```rust
if self.frame_count % SPECTRUM_REPORT_INTERVAL == 0
    && self.hist_len >= MAX_LAGS + 1
{
    emit EVENT_VIBRATION_SPECTRUM(rms);
}
```

### 核心算法详解

#### 1. RMS 相位偏差计算
```rust
fn compute_phase_rms(&self, phases: &[f32], n_sc: usize) -> f32 {
    let mut sum_sq = 0.0f32;
    for i in 0..n_sc {
        let d = phases[i] - self.baseline_phase[i];
        sum_sq += d * d;
    }
    sqrtf(sum_sq / n_sc as f32)
}
```

#### 2. 宽带检测
```rust
fn check_broadband(&self, phases: &[f32], n_sc: usize) -> bool {
    let mut affected = 0u32;
    for i in 0..n_sc {
        let d = fabsf(phases[i] - self.baseline_phase[i]);
        if d > PHASE_NOISE_FLOOR * 3.0 {
            affected += 1;
        }
    }
    (affected as f32 / n_sc as f32) > 0.6  // >60% 子载波受影响
}
```

#### 3. 自相关峰值检测
```rust
fn compute_autocorrelation_peak(&self, n_sc: usize) -> (f32, usize) {
    // 提取平均相位时间序列
    let mut signal = [0.0f32; PHASE_HISTORY_LEN];
    for t in 0..self.hist_len {
        // ... 计算每帧的平均相位 ...
        signal[t] = mean / n_sc as f32;
    }
    
    // 去均值
    let sig_mean = signal.iter().sum::<f32>() / self.hist_len as f32;
    for t in 0..self.hist_len {
        signal[t] -= sig_mean;
    }
    
    // 计算自相关
    let mut autocorr = [0.0f32; MAX_LAGS];
    let mut r0 = 0.0f32;
    for t in 0..self.hist_len {
        r0 += signal[t] * signal[t];
    }
    
    let mut peak_val = 0.0f32;
    let mut peak_lag = 1usize;
    
    for lag in 1..MAX_LAGS.min(self.hist_len) {
        let mut r = 0.0f32;
        for t in 0..(self.hist_len - lag) {
            r += signal[t] * signal[t + lag];
        }
        let normalized = r / r0;
        autocorr[lag] = normalized;
        
        if fabsf(normalized) > fabsf(peak_val) {
            peak_val = normalized;
            peak_lag = lag;
        }
    }
    
    // 峰值比 = 峰值 / 平均自相关
    let mean_acorr = autocorr.iter().map(|x| fabsf(*x)).sum::<f32>() 
                     / (MAX_LAGS - 1) as f32;
    let ratio = fabsf(peak_val) / mean_acorr;
    
    (ratio, peak_lag)
}
```

#### 4. 漂移跟踪
```rust
fn update_drift_tracking(&mut self, phases: &[f32], n_sc: usize) {
    let mut consistent_drift = 0u32;
    
    for i in 0..n_sc {
        let delta = phases[i] - self.baseline_phase[i] 
                    - self.drift_accumulator[i];
        self.drift_accumulator[i] = phases[i] - self.baseline_phase[i];
        
        // 确定漂移方向
        let new_dir = if delta > DRIFT_RATE_THRESH { 1i8 }
                     else if delta < -DRIFT_RATE_THRESH { -1i8 }
                     else { self.drift_direction[i] };
        
        if new_dir == self.drift_direction[i] && new_dir != 0 {
            consistent_drift += 1;
        }
        self.drift_direction[i] = new_dir;
    }
    
    // >50% 子载波显示一致漂移方向
    if (consistent_drift as f32 / n_sc as f32) > 0.5 {
        self.drift_frames += 1;
    } else {
        self.drift_frames = 0;
    }
}
```

---

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ind_structural_vibration.rs
```

### 模块导出
在 `lib.rs` 中导出：
```rust
// Category 5: Industrial & Specialized (ADR-041, event IDs 500-599)
pub mod ind_structural_vibration;
```

### Event Type 注册
在 `lib.rs` 的 `event_types` 模块中：
```rust
// ind_structural_vibration (540-543)
pub const SEISMIC_DETECTED: i32 = 540;
pub const MECHANICAL_RESONANCE: i32 = 541;
pub const STRUCTURAL_DRIFT: i32 = 542;
pub const VIBRATION_SPECTRUM: i32 = 543;
```

### 数学库依赖
```rust
use libm::fabsf;
#[cfg(not(feature = "std"))]
use libm::sqrtf;
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
```

---

## 依赖与外部交互

### 外部依赖
- **libm**: 提供 `fabsf` 和 `sqrtf` 函数（no_std 环境）

### 主机 API 输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `phases` | `&[f32]` | 主机 CSI 处理 | 每子载波相位值 |
| `amplitudes` | `&[f32]` | 主机 CSI 处理 | 当前未使用 |
| `variance` | `&[f32]` | 主机 CSI 处理 | 当前未使用 |
| `presence` | `i32` | 主机存在检测 | 0/1 存在标志 |

### 关键依赖说明
- **空间必须无人**：有人时所有结构分析暂停，因为人体运动信号会掩盖结构信号
- **需要基线校准**：前 100 帧需要空间为空以建立相位基线

### 输出事件
通过 `process_frame()` 返回的事件数组，由主机通过 `csi_emit_event()` 发送。

---

## 风险、边界与改进建议

### 潜在风险

#### 1. 基线校准依赖
- **风险**：需要空间为空才能校准，如果部署时无法满足此条件，模块无法正常工作
- **影响**：无法检测结构振动

#### 2. 温度漂移影响
- **风险**：WiFi 设备温度变化可能导致相位漂移，被误判为结构漂移
- **影响**：可能导致误报

#### 3. 自相关计算复杂度
- **风险**：O(n²) 的自相关计算在 32 子载波、40 帧历史上可能较重
- **影响**：可能超出 10ms 性能预算

#### 4. 有人/无人切换
- **风险**：人员频繁进出可能导致分析频繁中断
- **影响**：可能错过重要的结构事件

#### 5. 使用 `unsafe` 的静态事件数组
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```

### 边界条件

| 场景 | 行为 |
|------|------|
| 子载波数 < 4 | 返回空事件数组 |
| 校准期间有人 | 校准暂停，直到空间为空 |
| 有人时 | 重置漂移跟踪，不输出事件 |
| 历史长度 < 40 | 共振检测跳过 |
| 主导滞后 = 0 | 频率估计返回 0 |

### 性能预算
- **目标**：< 10ms 每帧（ADR-041 标记为 H - Heavy）
- **实际**：包含自相关计算，预计 5-10ms

### 改进建议

#### 1. 温度补偿
```rust
pub fn compensate_temperature(&mut self, temp_delta: f32) {
    // 根据温度变化调整基线
    for i in 0..MAX_SC {
        self.baseline_phase[i] += temp_coefficient * temp_delta;
    }
}
```

#### 2. 渐进式校准
```rust
pub fn enable_progressive_calibration(&mut self) {
    // 允许在有人时进行部分校准
    // 使用统计方法区分人体运动和结构基线
}
```

#### 3. FFT 替代自相关
对于周期性信号检测，FFT 可能比自相关更高效：
```rust
// 使用固定大小的 FFT（如 64 点）
// 检测频谱峰值
```

#### 4. 多传感器融合
- 集成加速度计数据（如果可用）
- 交叉验证 CSI 和 MEMS 传感器的结果

#### 5. 机器学习分类
- 训练模型区分地震、机械振动、风载等不同类型的振动
- 减少误报率

#### 6. 消除 `unsafe` 代码
使用返回固定数组的方式。

#### 7. 自适应阈值
```rust
pub fn adapt_thresholds(&mut self, historical_rms: &[f32]) {
    // 基于历史数据自动调整 SEISMIC_THRESH
}
```

### 测试覆盖
当前测试包含：
- 初始化状态验证
- 校准过程验证
- 安静场景无告警
- 地震检测
- 有人时无事件
- 振动频谱报告
- RMS 计算
- 宽带检测

**建议补充**：
- 机械共振检测测试
- 结构漂移检测测试
- 温度漂移影响测试
- 长时间运行稳定性测试
- 多径环境测试
