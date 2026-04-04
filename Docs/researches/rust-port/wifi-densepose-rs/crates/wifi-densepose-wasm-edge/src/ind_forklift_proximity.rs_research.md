# ind_forklift_proximity.rs 研究文档

## 场景与职责

本模块实现**叉车/AGV 接近检测**，属于 ADR-041 Category 5 Industrial（工业与专业应用）模块。主要用于检测行人与叉车/自动导引车（AGV）之间的危险接近，预防工业环境中的碰撞事故。

### 核心应用场景
- **仓储物流**：叉车作业区域行人安全监控
- **制造业**：生产线旁叉车/AGV 与工人的安全距离管理
- **港口码头**：集装箱搬运车辆与作业人员的安全防护
- **矿山**：大型矿用车辆与人员的安全监控

### 技术原理
基于 WiFi CSI 信号特征区分不同目标：
- **叉车特征**：高幅度、低频（<0.3 Hz）相位调制 + 电机振动谐波，大型金属车身产生显著的宽带幅度增加
- **行人特征**：中等幅度、较高频率（0.5-2 Hz）相位调制（来自步态）
- **接近告警**：当两种特征同时存在时，根据信号强度判断距离类别并发出警告

---

## 功能点目的

### 1. 车辆检测（Vehicle Detection）
- **目的**：识别叉车/AGV 的存在
- **依据**：幅度比、低频主导性、振动特征三要素

### 2. 接近告警（Proximity Warning）
- **目的**：当行人与车辆同时存在且距离过近时发出警告
- **距离分类**：
  - Critical（危险）：幅度比 > 4.0
  - Warning（警告）：幅度比 > 3.0
  - Caution（注意）：其他情况

### 3. 人-车共现检测（Human Near Vehicle）
- **目的**：检测行人在车辆附近的活动
- **触发条件**：presence > 0 或 n_persons > 0，且 motion_energy > 0.15

---

## 具体技术实现

### 关键常量定义

```rust
const MAX_SC: usize = 32;                    // 最大子载波数
const PHASE_HISTORY: usize = 20;             // 相位历史深度（1秒 @ 20Hz）
const FORKLIFT_AMP_RATIO: f32 = 2.5;         // 叉车幅度比阈值
const HUMAN_MOTION_THRESH: f32 = 0.15;       // 行人运动能量阈值
const LOW_FREQ_RATIO_THRESH: f32 = 0.55;     // 低频主导比例阈值
const VIBRATION_VAR_THRESH: f32 = 0.08;      // 振动方差阈值
const VEHICLE_DEBOUNCE: u8 = 4;              // 车辆检测防抖帧数
const PROXIMITY_DEBOUNCE: u8 = 2;            // 接近检测防抖帧数
const ALERT_COOLDOWN: u16 = 40;              // 告警冷却（2秒 @ 20Hz）
const DIST_CRITICAL: f32 = 4.0;              // 危险距离阈值
const DIST_WARNING: f32 = 3.0;               // 警告距离阈值
```

### Event ID 分配（500-502 系列）

| Event ID | 常量名 | 含义 | 值编码 |
|----------|--------|------|--------|
| 500 | `EVENT_PROXIMITY_WARNING` | 接近告警 | 0=Critical, 1=Warning, 2=Caution |
| 501 | `EVENT_VEHICLE_DETECTED` | 车辆检测 | 幅度比 |
| 502 | `EVENT_HUMAN_NEAR_VEHICLE` | 人-车共现 | 运动能量 |

### 核心数据结构

```rust
pub struct ForkliftProximityDetector {
    // 校准数据
    baseline_amp: [f32; MAX_SC],        // 每子载波基线幅度
    calib_amp_sum: [f32; MAX_SC],       // 校准累加器
    calib_count: u32,                   // 校准帧计数
    calibrated: bool,                   // 校准完成标志
    
    // 相位历史（用于频域分析）
    phase_history: [[f32; MAX_SC]; PHASE_HISTORY],  // 环形缓冲区
    phase_hist_idx: usize,              // 当前写入位置
    phase_hist_len: usize,              // 当前历史长度
    
    // 车辆检测状态
    vehicle_present: bool,              // 当前检测到车辆
    vehicle_debounce: u8,               // 车辆检测防抖计数
    vehicle_amp_ratio: f32,             // 当前幅度比
    
    // 接近告警状态
    proximity_debounce: u8,             // 接近检测防抖计数
    cooldown: u16,                      // 告警冷却计时
    
    frame_count: u32,                   // 帧计数器
}
```

### 关键处理流程

#### `process_frame()` 主处理流程

```rust
pub fn process_frame(
    &mut self,
    phases: &[f32],           // 每子载波相位值
    amplitudes: &[f32],       // 每子载波幅度值
    variance: &[f32],         // 每子载波方差值
    motion_energy: f32,       // 主机报告的运动能量
    presence: i32,            // 主机报告的存在标志
    n_persons: i32,           // 主机报告的人员数量
) -> &[(i32, f32)]
```

**处理步骤详解：**

##### Step 0: 输入验证与历史存储
```rust
let n_sc = phases.len().min(amplitudes.len()).min(variance.len()).min(MAX_SC);
if n_sc < 4 {
    return &[];  // 子载波不足，无法处理
}

// 存储相位历史
for i in 0..n_sc {
    self.phase_history[self.phase_hist_idx][i] = phases[i];
}
self.phase_hist_idx = (self.phase_hist_idx + 1) % PHASE_HISTORY;
```

##### Step 1: 校准阶段（前 100 帧）
```rust
if !self.calibrated {
    for i in 0..n_sc {
        self.calib_amp_sum[i] += amplitudes[i];
    }
    self.calib_count += 1;
    
    if self.calib_count >= 100 {
        let n = self.calib_count as f32;
        for i in 0..n_sc {
            self.baseline_amp[i] = self.calib_amp_sum[i] / n;
            if self.baseline_amp[i] < 0.01 {
                self.baseline_amp[i] = 0.01;  // 防止除零
            }
        }
        self.calibrated = true;
    }
    return &[];  // 校准期间不输出事件
}
```

##### Step 2: 车辆签名检测
```rust
// 计算三个特征
let amp_ratio = self.compute_amplitude_ratio(amplitudes, n_sc);
let low_freq_dominant = self.check_low_frequency_dominance(n_sc);
let vibration_sig = self.compute_vibration_signature(variance, n_sc);

// 车辆判定：三个条件同时满足
let is_vehicle = amp_ratio > FORKLIFT_AMP_RATIO
    && low_freq_dominant
    && vibration_sig > VIBRATION_VAR_THRESH;

// 防抖处理
if is_vehicle {
    self.vehicle_debounce = self.vehicle_debounce.saturating_add(1);
} else {
    self.vehicle_debounce = self.vehicle_debounce.saturating_sub(1);
}

let was_vehicle = self.vehicle_present;
self.vehicle_present = self.vehicle_debounce >= VEHICLE_DEBOUNCE;

// 状态转换时发送事件
if self.vehicle_present && !was_vehicle {
    emit EVENT_VEHICLE_DETECTED(amp_ratio);
}
```

##### Step 3: 人-车共现与接近告警
```rust
let human_present = (presence > 0 || n_persons > 0)
    && motion_energy > HUMAN_MOTION_THRESH;

if self.vehicle_present && human_present {
    self.proximity_debounce = self.proximity_debounce.saturating_add(1);
    
    // 共现事件（首次达到防抖阈值）
    if self.proximity_debounce == PROXIMITY_DEBOUNCE {
        emit EVENT_HUMAN_NEAR_VEHICLE(motion_energy);
    }
    
    // 接近告警（带冷却）
    if self.proximity_debounce >= PROXIMITY_DEBOUNCE
        && self.cooldown == 0
    {
        let dist_cat = if amp_ratio > DIST_CRITICAL {
            0.0  // Critical
        } else if amp_ratio > DIST_WARNING {
            1.0  // Warning
        } else {
            2.0  // Caution
        };
        emit EVENT_PROXIMITY_WARNING(dist_cat);
        self.cooldown = ALERT_COOLDOWN;
    }
} else {
    self.proximity_debounce = 0;
}
```

### 核心算法详解

#### 1. 幅度比计算
```rust
fn compute_amplitude_ratio(&self, amplitudes: &[f32], n_sc: usize) -> f32 {
    let mut ratio_sum = 0.0f32;
    let mut count = 0u32;
    for i in 0..n_sc {
        if self.baseline_amp[i] > 0.01 {
            ratio_sum += amplitudes[i] / self.baseline_amp[i];
            count += 1;
        }
    }
    if count == 0 { 1.0 } else { ratio_sum / count as f32 }
}
```
**原理**：计算当前幅度相对于基线的平均比值，反映目标接近程度。

#### 2. 低频主导性检测
```rust
fn check_low_frequency_dominance(&self, n_sc: usize) -> bool {
    if self.phase_hist_len < 6 {
        return false;
    }
    
    for sc in 0..n_sc {
        // 计算总方差
        let mut total_var = 0.0f32;
        // ... 计算相位方差 ...
        
        // 计算高频能量（一阶差分方差，近似 >1Hz）
        let mut hf_energy = 0.0f32;
        // ... 计算差分方差 ...
        
        total_var += var;
        hf_energy += diff_var;
    }
    
    // 低频比例 = 1 - (高频能量 / 总能量)
    let lf_ratio = 1.0 - (hf_energy / (total_var + 0.001));
    lf_ratio > LOW_FREQ_RATIO_THRESH  // > 0.55
}
```
**原理**：叉车运动慢，相位变化频率低；行人步态快，相位变化频率高。

#### 3. 振动签名计算
```rust
fn compute_vibration_signature(&self, variance: &[f32], n_sc: usize) -> f32 {
    let mut sum = 0.0f32;
    for i in 0..n_sc {
        sum += variance[i];
    }
    sum / n_sc as f32
}
```
**原理**：叉车电机产生持续的机械振动，表现为方差的均匀升高。

---

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ind_forklift_proximity.rs
```

### 模块导出
在 `lib.rs` 中导出：
```rust
// Category 5: Industrial & Specialized (ADR-041, event IDs 500-599)
pub mod ind_forklift_proximity;
```

### Event Type 注册
在 `lib.rs` 的 `event_types` 模块中：
```rust
// ind_forklift_proximity (500-502)
pub const PROXIMITY_WARNING: i32 = 500;
pub const VEHICLE_DETECTED: i32 = 501;
pub const HUMAN_NEAR_VEHICLE: i32 = 502;
```

### 数学库依赖
```rust
#[cfg(not(feature = "std"))]
use libm::sqrtf;
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
```

---

## 依赖与外部交互

### 外部依赖
- **libm**: 提供 `sqrtf` 函数（no_std 环境）

### 主机 API 输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `phases` | `&[f32]` | 主机 CSI 处理 | 每子载波相位值 |
| `amplitudes` | `&[f32]` | 主机 CSI 处理 | 每子载波幅度值 |
| `variance` | `&[f32]` | 主机 CSI 处理 | 每子载波方差值 |
| `motion_energy` | `f32` | 主机运动分析 | 行人运动能量 |
| `presence` | `i32` | 主机存在检测 | 0/1 存在标志 |
| `n_persons` | `i32` | 主机人员计数 | 检测到的人员数量 |

### 与其他模块的关系
- **依赖 `libm`**: 数学函数库
- **独立运行**: 不依赖其他 WASM 模块

---

## 风险、边界与改进建议

### 潜在风险

#### 1. 校准阶段的环境要求
- **风险**：校准期间（前 5 秒）需要环境稳定，无车辆通过
- **影响**：如果校准期间有车辆，基线会偏高，导致后续检测灵敏度下降

#### 2. 多径环境影响
- **风险**：在复杂多径环境（如金属货架密集区域），CSI 信号可能不稳定
- **影响**：可能导致车辆检测的误报或漏报

#### 3. 车辆类型差异
- **风险**：不同类型的叉车（电动 vs 内燃）可能有不同的振动特征
- **影响**：当前阈值可能不适用于所有车辆类型

#### 4. 距离估计的准确性
- **风险**：使用幅度比作为距离代理是一种简化模型
- **影响**：实际距离与幅度比的关系受天线方向、环境反射等因素影响

#### 5. 使用 `unsafe` 的静态事件数组
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```

### 边界条件

| 场景 | 行为 |
|------|------|
| 子载波数 < 4 | 返回空事件数组 |
| 校准期间 | 不输出任何事件 |
| 基线幅度 < 0.01 | 设置为 0.01 防止除零 |
| 历史长度 < 6 | 低频检测返回 false |
| 冷却期内 | 接近告警被抑制 |

### 性能预算
- **目标**：< 5ms 每帧（ADR-041 标记为 S - Small）
- **实际**：包含频域分析，预计 1-3ms

### 改进建议

#### 1. 动态校准改进
```rust
// 支持运行时重新校准
pub fn recalibrate(&mut self) {
    self.calibrated = false;
    self.calib_count = 0;
    self.calib_amp_sum = [0.0; MAX_SC];
}
```

#### 2. 自适应阈值
```rust
pub struct AdaptiveThresholds {
    pub amp_ratio: Ema,       // 基于历史数据调整
    pub vibration: Ema,
}
```

#### 3. 车辆类型识别
- 基于振动频谱特征区分电动叉车、内燃叉车、AGV
- 为不同类型设置专门的检测参数

#### 4. 多区域监控
- 将空间划分为多个监控区域
- 独立跟踪每个区域的车辆接近情况

#### 5. 预测性告警
- 基于运动趋势预测接近轨迹
- 提前发出告警，增加反应时间

#### 6. 消除 `unsafe` 代码
使用返回固定数组的方式。

### 测试覆盖
当前测试包含：
- 初始化状态验证
- 校准过程验证
- 安静场景无告警
- 车辆检测
- 接近告警
- 冷却机制验证
- 幅度比计算

**建议补充**：
- 多径环境模拟测试
- 不同类型车辆测试
- 校准失败恢复测试
- 长时间运行稳定性测试
