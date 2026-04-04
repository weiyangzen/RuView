# ind_structural_vibration.rs 研究文档

## 场景与职责

本模块实现**结构振动监测**功能，属于 ADR-041 Category 5 Industrial 模块（Event IDs 540-543）。主要用于检测建筑物振动、地震活动和结构应力，特别适用于无人值守空间的基础设施健康监控。

### 核心监控目标
1. **地震检测**：识别宽带能量增加（>1Hz），影响所有子载波
2. **机械共振检测**：检测窄带谐波、特定子载波组的周期性振动
3. **结构漂移检测**：检测缓慢单调相位变化（材料应力或热膨胀）
4. **振动频谱报告**：定期提供振动水平评估

### 信号特征分析

| 振动类型 | 频率特征 | 空间特征 | CSI表现 |
|----------|----------|----------|---------|
| **地震** | 宽带 >1Hz | 所有子载波同时受影响 | 相位RMS显著升高 |
| **机械共振** | 窄带谐波 | 特定子载波组 | 自相关出现峰值 |
| **结构漂移** | 极低频 <0.01Hz | 缓慢单调变化 | 持续同向相位偏移 |

### 性能预算
- **预算等级**：H (< 10 ms per frame)
- **帧率**：20 Hz
- **计算复杂度**：较高（包含自相关计算）

---

## 功能点目的

### 1. 地震检测 (EVENT_SEISMIC_DETECTED = 540)
- 当检测到宽带相位扰动时触发
- 触发条件：
  - RMS相位偏差 > 0.15 rad
  - >60%子载波同时受影响（宽带验证）
- 防抖4帧，冷却200帧（10秒）

### 2. 机械共振检测 (EVENT_MECHANICAL_RESONANCE = 541)
- 当检测到窄带周期性振动时触发
- 使用自相关分析识别主导频率
- 峰值/均值比 > 3.0 视为共振
- 防抖6帧，冷却200帧

### 3. 结构漂移检测 (EVENT_STRUCTURAL_DRIFT = 542)
- 当检测到缓慢单调相位变化时触发
- 触发条件：
  - 持续600帧（30秒）同向漂移
  - 漂移率 > 0.0005 rad/frame
- 冷却600帧（30秒）

### 4. 振动频谱报告 (EVENT_VIBRATION_SPECTRUM = 543)
- 每100帧（5秒）周期性报告
- 携带当前RMS振动水平
- 用于长期趋势分析

---

## 具体技术实现

### 关键常量定义

```rust
const MAX_SC: usize = 32;                      // 最大子载波数
const PHASE_HISTORY_LEN: usize = 40;           // 相位历史深度（2秒@20Hz）
const MAX_LAGS: usize = 20;                    // 自相关最大滞后

const PHASE_NOISE_FLOOR: f32 = 0.02;           // 相位噪声基底（弧度）
const SEISMIC_THRESH: f32 = 0.15;              // 地震检测RMS阈值
const RESONANCE_PEAK_RATIO: f32 = 3.0;         // 共振峰值比阈值
const DRIFT_RATE_THRESH: f32 = 0.0005;         // 漂移率阈值（rad/frame）
const DRIFT_MIN_FRAMES: u32 = 600;             // 最小漂移帧数（30秒）

const SEISMIC_DEBOUNCE: u8 = 4;                // 地震检测防抖
const RESONANCE_DEBOUNCE: u8 = 6;              // 共振检测防抖
const SEISMIC_COOLDOWN: u16 = 200;             // 地震冷却期
const RESONANCE_COOLDOWN: u16 = 200;           // 共振冷却期
const DRIFT_COOLDOWN: u16 = 600;               // 漂移冷却期
const SPECTRUM_REPORT_INTERVAL: u32 = 100;     // 频谱报告间隔
```

### 核心数据结构

```rust
pub struct StructuralVibrationMonitor {
    // 相位历史（环形缓冲区）
    phase_history: [[f32; MAX_SC]; PHASE_HISTORY_LEN],
    hist_idx: usize,                          // 当前写入索引
    hist_len: usize,                          // 有效历史长度
    
    // 基线校准
    baseline_phase: [f32; MAX_SC],            // 校准后的基线相位
    baseline_set: bool,                       // 校准完成标志
    calib_phase_sum: [f32; MAX_SC],           // 校准累加器
    calib_count: u32,                         // 校准帧计数
    
    // 漂移跟踪
    drift_accumulator: [f32; MAX_SC],         // 每子载波漂移累积
    drift_direction: [i8; MAX_SC],            // 漂移方向：+1增，-1减，0未知
    drift_frames: u32,                        // 连续漂移帧数
    
    // 防抖与冷却
    seismic_debounce: u8,
    resonance_debounce: u8,
    seismic_cooldown: u16,
    resonance_cooldown: u16,
    drift_cooldown: u16,
    
    frame_count: u32,                         // 帧计数器
    last_rms: f32,                            // 最新RMS振动水平
    last_dominant_lag: usize,                 // 最新主导滞后（频率）
}
```

### 校准流程

```rust
// 仅在空间无人时校准（presence == 0）
if !self.baseline_set {
    if presence == 0 {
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
    return &[];  // 校准期间无事件
}
```

### 有人时处理

```rust
// 有人时重置漂移跟踪（人体运动掩盖结构信号）
if presence > 0 {
    self.drift_frames = 0;
    for i in 0..n_sc {
        self.drift_direction[i] = 0;
        self.drift_accumulator[i] = 0.0;
    }
    return &[];
}
```

### 核心检测算法

#### 1. RMS相位偏差计算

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

#### 2. 宽带检测（地震）

```rust
fn check_broadband(&self, phases: &[f32], n_sc: usize) -> bool {
    let mut affected = 0u32;
    for i in 0..n_sc {
        let d = fabsf(phases[i] - self.baseline_phase[i]);
        if d > PHASE_NOISE_FLOOR * 3.0 {  // > 0.06 rad
            affected += 1;
        }
    }
    (affected as f32 / n_sc as f32) > 0.6  // > 60%子载波受影响
}
```

#### 3. 自相关分析（机械共振）

```rust
fn compute_autocorrelation_peak(&self, n_sc: usize) -> (f32, usize) {
    // 步骤1：提取平均相位时间序列
    let mut signal = [0.0f32; PHASE_HISTORY_LEN];
    for t in 0..self.hist_len {
        let mut mean = 0.0f32;
        for sc in 0..n_sc {
            mean += self.phase_history[idx][sc];
        }
        signal[t] = mean / n_sc as f32;
    }
    
    // 步骤2：去均值
    let sig_mean = signal.iter().sum::<f32>() / self.hist_len as f32;
    for t in 0..self.hist_len {
        signal[t] -= sig_mean;
    }
    
    // 步骤3：计算自相关
    let mut r0 = 0.0f32;  // 零滞后自相关（能量）
    for t in 0..self.hist_len {
        r0 += signal[t] * signal[t];
    }
    
    if r0 < 1e-10 {
        return (0.0, 0);
    }
    
    // 步骤4：计算滞后1..MAX_LAGS的自相关
    let mut peak_val = 0.0f32;
    let mut peak_lag = 1usize;
    let mut acorr_sum = 0.0f32;
    
    for lag in 1..MAX_LAGS.min(self.hist_len) {
        let mut r = 0.0f32;
        for t in 0..(self.hist_len - lag) {
            r += signal[t] * signal[t + lag];
        }
        let normalized = r / r0;  // 归一化自相关
        acorr_sum += fabsf(normalized);
        
        if fabsf(normalized) > fabsf(peak_val) {
            peak_val = normalized;
            peak_lag = lag;
        }
    }
    
    // 步骤5：计算峰值比
    let n_lags = (MAX_LAGS.min(self.hist_len) - 1) as f32;
    let mean_acorr = acorr_sum / n_lags;
    let ratio = fabsf(peak_val) / mean_acorr;
    
    (ratio, peak_lag)
}
```

#### 4. 漂移跟踪

```rust
fn update_drift_tracking(&mut self, phases: &[f32], n_sc: usize) {
    let mut consistent_drift = 0u32;
    
    for i in 0..n_sc {
        // 计算相对于基线的当前偏移
        let delta = phases[i] - self.baseline_phase[i] - self.drift_accumulator[i];
        self.drift_accumulator[i] = phases[i] - self.baseline_phase[i];
        
        // 确定漂移方向
        let new_dir = if delta > DRIFT_RATE_THRESH { 1 }
                     else if delta < -DRIFT_RATE_THRESH { -1 }
                     else { self.drift_direction[i] };
        
        // 检查方向一致性
        if new_dir == self.drift_direction[i] && new_dir != 0 {
            consistent_drift += 1;
        }
        self.drift_direction[i] = new_dir;
    }
    
    // >50%子载波显示一致漂移方向
    if (consistent_drift as f32 / n_sc as f32) > 0.5 {
        self.drift_frames += 1;
    } else {
        self.drift_frames = 0;  // 重置
    }
}
```

### 主处理流程

```rust
pub fn process_frame(
    &mut self,
    phases: &[f32],          // 每子载波相位
    amplitudes: &[f32],      // 每子载波幅度
    variance: &[f32],        // 每子载波方差
    presence: i32,           // 存在标志
) -> &[(i32, f32)]
```

**处理步骤**：

1. **更新相位历史**
   ```rust
   for i in 0..n_sc {
       self.phase_history[self.hist_idx][i] = phases[i];
   }
   self.hist_idx = (self.hist_idx + 1) % PHASE_HISTORY_LEN;
   ```

2. **校准检查** → 如未校准，返回空

3. **有人检查** → 如有人，重置漂移并返回空

4. **计算RMS**
   ```rust
   let rms = self.compute_phase_rms(phases, n_sc);
   self.last_rms = rms;
   ```

5. **地震检测**
   ```rust
   if rms > SEISMIC_THRESH && self.check_broadband(phases, n_sc) {
       self.seismic_debounce += 1;
       if self.seismic_debounce >= SEISMIC_DEBOUNCE 
           && self.seismic_cooldown == 0 {
           emit EVENT_SEISMIC_DETECTED(rms);
           self.seismic_cooldown = SEISMIC_COOLDOWN;
       }
   }
   ```

6. **共振检测**
   ```rust
   if self.hist_len >= PHASE_HISTORY_LEN {
       let (peak_ratio, dominant_lag) = self.compute_autocorrelation_peak(n_sc);
       if peak_ratio > RESONANCE_PEAK_RATIO && rms > PHASE_NOISE_FLOOR * 2.0 {
           // 计算近似频率: 20 Hz / lag
           let freq = 20.0 / dominant_lag as f32;
           emit EVENT_MECHANICAL_RESONANCE(freq);
       }
   }
   ```

7. **漂移检测**
   ```rust
   self.update_drift_tracking(phases, n_sc);
   if self.drift_frames >= DRIFT_MIN_FRAMES && self.drift_cooldown == 0 {
       let avg_drift = self.compute_average_drift(n_sc);
       if fabsf(avg_drift) > DRIFT_RATE_THRESH {
           emit EVENT_STRUCTURAL_DRIFT(avg_drift * 20.0);  // rad/s
       }
   }
   ```

8. **频谱报告**
   ```rust
   if self.frame_count % SPECTRUM_REPORT_INTERVAL == 0 {
       emit EVENT_VIBRATION_SPECTRUM(rms);
   }
   ```

---

## 关键代码路径与文件引用

### 本文件内关键路径

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 数学函数导入 | 19-23 | libm fabsf, sqrtf |
| 常量定义 | 26-71 | 所有阈值和事件ID |
| 结构体定义 | 74-102 | StructuralVibrationMonitor |
| new() | 104-126 | 构造函数 |
| process_frame() | 137-271 | 主处理逻辑 |
| compute_phase_rms() | 274-281 | RMS计算 |
| check_broadband() | 284-293 | 宽带检测 |
| compute_autocorrelation_peak() | 299-362 | 自相关分析 |
| update_drift_tracking() | 365-392 | 漂移跟踪 |
| compute_average_drift() | 395-404 | 平均漂移率 |
| 辅助方法 | 407-414 | 状态查询 |
| 单元测试 | 417-561 | 10个测试用例 |

### 事件ID定义

```rust
pub const EVENT_SEISMIC_DETECTED: i32 = 540;
pub const EVENT_MECHANICAL_RESONANCE: i32 = 541;
pub const EVENT_STRUCTURAL_DRIFT: i32 = 542;
pub const EVENT_VIBRATION_SPECTRUM: i32 = 543;
```

### 测试覆盖

| 测试用例 | 行号 | 验证功能 |
|----------|------|----------|
| test_init_state | 436-441 | 初始状态 |
| test_calibration | 443-459 | 校准流程 |
| test_quiet_no_events | 461-479 | 安静无事件 |
| test_seismic_detection | 481-501 | 地震检测 |
| test_no_events_when_occupied | 503-515 | 有人时无事件 |
| test_vibration_spectrum_report | 517-537 | 频谱报告 |
| test_phase_rms_computation | 539-546 | RMS计算 |
| test_broadband_check | 548-560 | 宽带检查 |

---

## 依赖与外部交互

### 输入依赖（Host API）

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| phases | &[f32] | csi_get_phase() | 每子载波相位值 |
| amplitudes | &[f32] | csi_get_amplitude() | 每子载波幅度值 |
| variance | &[f32] | csi_get_variance() | 每子载波方差 |
| presence | i32 | csi_get_presence() | 存在标志 |

### 数学库依赖

```rust
use libm::fabsf;
#[cfg(not(feature = "std"))]
use libm::sqrtf;
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
```

### 模块依赖

- **libm**：no_std 数学函数
- **no_std 兼容**：可在嵌入式环境运行

### 与 lib.rs 的关系

```rust
// lib.rs 第81行
pub mod ind_structural_vibration;
```

事件ID在 `lib.rs` 的 `event_types` 模块中定义：
```rust
// lib.rs 第341-345行
pub const SEISMIC_DETECTED: i32 = 540;
pub const MECHANICAL_RESONANCE: i32 = 541;
pub const STRUCTURAL_DRIFT: i32 = 542;
pub const VIBRATION_SPECTRUM: i32 = 543;
```

---

## 风险、边界与改进建议

### 潜在风险

1. **计算复杂度**
   - 自相关计算复杂度为 O(N²)，N=40
   - 每帧执行可能影响实时性
   - 建议：考虑降采样或增量计算

2. **校准依赖**
   - 需要100帧无人环境进行校准
   - 如果环境持续有人，无法完成校准
   - 建议：添加强制校准模式或默认基线

3. **有人时完全禁用**
   - 有人时所有结构检测停止
   - 可能错过真正的结构事件
   - 建议：添加信号分离算法

4. **浮点精度**
   - 自相关涉及大量浮点运算
   - 低端MCU可能精度不足
   - 建议：添加数值稳定性检查

### 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| n_sc < 4 | 返回空数组 | 合理 |
| r0 < 1e-10 | 返回(0, 0) | 合理（信号过弱） |
| 历史未满 | 跳过共振检测 | 合理 |
| 帧计数溢出 | 未处理 | 建议添加处理 |

### 改进建议

1. **信号分离**
   - 使用ICA或PCA分离人体运动和结构振动
   - 实现有人时的结构监测

2. **机器学习增强**
   - 训练分类器区分地震、机械振动、风载等
   - 提高检测准确率

3. **多节点协同**
   - 多个传感器节点数据融合
   - 提高定位精度和事件确认

4. **长期趋势分析**
   - 记录数月/数年的漂移数据
   - 预测结构老化和维护需求

5. **阈值自适应**
   - 基于环境噪声自适应调整阈值
   - 减少误报和漏报

6. **频率精确估计**
   - 使用FFT替代自相关进行频率分析
   - 更精确的频率分辨率

### 结构健康监测集成

1. **BIM集成**
   - 与建筑信息模型（BIM）集成
   - 可视化振动热点

2. **预测性维护**
   - 基于振动模式预测设备故障
   - 提前安排维护

3. **地震预警**
   - 与地震预警系统联动
   - 提供本地早期警报

### 性能优化

- 当前实现接近10ms预算上限
- 优化建议：
  - 使用定点数替代浮点数
  - 预计算环形缓冲区索引
  - 降采样减少计算量
