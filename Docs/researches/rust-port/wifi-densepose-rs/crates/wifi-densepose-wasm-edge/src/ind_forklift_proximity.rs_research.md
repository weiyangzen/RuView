# ind_forklift_proximity.rs 研究文档

## 场景与职责

本模块实现**叉车/AGV（自动导引车）接近检测**功能，属于 ADR-041 Category 5 Industrial 模块（Event IDs 500-502）。主要用于工业仓库、制造车间等环境中检测叉车与行人之间的危险接近情况，预防碰撞事故。

### 核心监控目标
1. **叉车/AGV 检测**：通过CSI信号特征识别大型金属车辆
2. **行人接近检测**：检测人员靠近车辆
3. **危险接近警报**：当车辆和人员同时存在时触发分级警报
4. **距离估计**：基于信号强度估计相对距离

### 信号特征分析

| 目标类型 | 信号特征 | 检测方法 |
|----------|----------|----------|
| **叉车/AGV** | 高幅度、低频（<0.3Hz）相位调制 + 电机振动谐波 | 幅度比 + 低频主导检测 |
| **人员** | 中等幅度、较高频率（0.5-2Hz）相位调制（步态） | 运动能量 + 存在检测 |

### 性能预算
- **预算等级**：S (< 5 ms per frame)
- **帧率**：20 Hz

---

## 功能点目的

### 1. 接近警告 (EVENT_PROXIMITY_WARNING = 500)
- 当检测到车辆与人员同时存在时触发
- 包含距离分级：
  - `0.0` = 临界距离（幅度比 > 4.0）
  - `1.0` = 警告距离（幅度比 > 3.0）
  - `2.0` = 注意距离（幅度比 <= 3.0）
- 冷却期40帧（2秒）防止事件洪泛

### 2. 车辆检测 (EVENT_VEHICLE_DETECTED = 501)
- 当检测到叉车/AGV进入监控区域时触发
- 触发条件：
  - 幅度比 > 2.5（相对于基线）
  - 低频主导（>55%能量在<0.3Hz）
  - 振动特征 > 0.08
- 防抖4帧

### 3. 人员靠近车辆 (EVENT_HUMAN_NEAR_VEHICLE = 502)
- 当检测到人员靠近已识别的车辆时触发
- 独立于距离警告，用于统计和分析
- 防抖2帧

---

## 具体技术实现

### 关键常量定义

```rust
const MAX_SC: usize = 32;                    // 最大子载波数
const PHASE_HISTORY: usize = 20;             // 相位历史深度（1秒@20Hz）
const FORKLIFT_AMP_RATIO: f32 = 2.5;         // 叉车幅度比阈值
const HUMAN_MOTION_THRESH: f32 = 0.15;       // 人员运动能量阈值
const LOW_FREQ_RATIO_THRESH: f32 = 0.55;     // 低频主导阈值（55%）
const VIBRATION_VAR_THRESH: f32 = 0.08;      // 振动方差阈值
const VEHICLE_DEBOUNCE: u8 = 4;              // 车辆检测防抖帧数
const PROXIMITY_DEBOUNCE: u8 = 2;            // 接近检测防抖帧数
const ALERT_COOLDOWN: u16 = 40;              // 警报冷却帧数（2秒）
const DIST_CRITICAL: f32 = 4.0;              // 临界距离幅度比
const DIST_WARNING: f32 = 3.0;               // 警告距离幅度比
```

### 核心数据结构

```rust
pub struct ForkliftProximityDetector {
    // 校准数据
    baseline_amp: [f32; MAX_SC],              // 每子载波基线幅度
    calib_amp_sum: [f32; MAX_SC],             // 校准累加器
    calib_count: u32,                         // 校准帧计数
    calibrated: bool,                         // 校准完成标志
    
    // 相位历史（用于频域分析）
    phase_history: [[f32; MAX_SC]; PHASE_HISTORY],  // 环形缓冲区
    phase_hist_idx: usize,                    // 当前索引
    phase_hist_len: usize,                    // 有效长度
    
    // 车辆检测状态
    vehicle_present: bool,                    // 当前是否有车辆
    vehicle_debounce: u8,                     // 车辆检测防抖计数
    vehicle_amp_ratio: f32,                   // 当前幅度比
    
    // 接近警报状态
    proximity_debounce: u8,                   // 接近检测防抖计数
    cooldown: u16,                            // 警报冷却计数
    
    frame_count: u32,                         // 帧计数器
}
```

### 校准流程

```rust
// 校准阶段：100帧（约5秒）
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
    return &[];  // 校准期间不生成事件
}
```

### 车辆检测算法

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

#### 2. 低频主导检测

使用相位历史计算高频能量比例：

```rust
fn check_low_frequency_dominance(&self, n_sc: usize) -> bool {
    // 计算总相位方差和高频分量
    let mut total_var = 0.0f32;
    let mut hf_energy = 0.0f32;
    
    for sc in 0..n_sc {
        // 计算该子载波的相位均值
        let mut sum = 0.0f32;
        for t in 0..self.phase_hist_len {
            sum += self.phase_history[idx][sc];
        }
        let mean = sum / self.phase_hist_len as f32;
        
        // 总方差
        let mut var = 0.0f32;
        for t in 0..self.phase_hist_len {
            let d = self.phase_history[idx][sc] - mean;
            var += d * d;
        }
        total_var += var;
        
        // 高频能量：一阶差分的方差（近似>1Hz）
        let mut diff_var = 0.0f32;
        for t in 1..self.phase_hist_len {
            let d = phase[t] - phase[t-1];
            diff_var += d * d;
        }
        hf_energy += diff_var;
    }
    
    // 低频比例 = 1 - (高频能量 / 总能量)
    let lf_ratio = 1.0 - (hf_energy / (total_var + 0.001));
    lf_ratio > LOW_FREQ_RATIO_THRESH  // > 0.55
}
```

#### 3. 振动特征计算

```rust
fn compute_vibration_signature(&self, variance: &[f32], n_sc: usize) -> f32 {
    let mut sum = 0.0f32;
    for i in 0..n_sc {
        sum += variance[i];
    }
    sum / n_sc as f32  // 平均方差
}
```

#### 4. 综合车辆判断

```rust
let is_vehicle = amp_ratio > FORKLIFT_AMP_RATIO      // > 2.5
    && low_freq_dominant                              // > 55%低频
    && vibration_sig > VIBRATION_VAR_THRESH;          // > 0.08
```

### 接近检测流程

```rust
// 步骤1：检测车辆
if is_vehicle {
    self.vehicle_debounce = self.vehicle_debounce.saturating_add(1);
} else {
    self.vehicle_debounce = self.vehicle_debounce.saturating_sub(1);
}
let was_vehicle = self.vehicle_present;
self.vehicle_present = self.vehicle_debounce >= VEHICLE_DEBOUNCE;

// 步骤2：检测人员
let human_present = (presence > 0 || n_persons > 0)
    && motion_energy > HUMAN_MOTION_THRESH;

// 步骤3：接近警报
if self.vehicle_present && human_present {
    self.proximity_debounce = self.proximity_debounce.saturating_add(1);
    
    // 触发接近事件
    if self.proximity_debounce == PROXIMITY_DEBOUNCE {
        emit EVENT_HUMAN_NEAR_VEHICLE
    }
    
    // 触发距离分级警告
    if self.proximity_debounce >= PROXIMITY_DEBOUNCE
        && self.cooldown == 0
    {
        let dist_cat = if amp_ratio > DIST_CRITICAL { 0.0 }
                      else if amp_ratio > DIST_WARNING { 1.0 }
                      else { 2.0 };
        emit EVENT_PROXIMITY_WARNING(dist_cat);
        self.cooldown = ALERT_COOLDOWN;
    }
}
```

---

## 关键代码路径与文件引用

### 本文件内关键路径

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 数学函数导入 | 16-19 | libm sqrtf 适配 |
| 常量定义 | 22-58 | 所有阈值和事件ID |
| 结构体定义 | 61-81 | ForkliftProximityDetector |
| new() | 83-100 | 构造函数 |
| process_frame() | 113-229 | 主处理逻辑 |
| compute_amplitude_ratio() | 232-242 | 幅度比计算 |
| check_low_frequency_dominance() | 245-294 | 低频主导检测 |
| compute_vibration_signature() | 297-304 | 振动特征计算 |
| 辅助方法 | 307-314 | 状态查询 |
| 单元测试 | 317-447 | 8个测试用例 |

### 事件ID定义

```rust
pub const EVENT_PROXIMITY_WARNING: i32 = 500;
pub const EVENT_VEHICLE_DETECTED: i32 = 501;
pub const EVENT_HUMAN_NEAR_VEHICLE: i32 = 502;
```

### 测试覆盖

| 测试用例 | 行号 | 验证功能 |
|----------|------|----------|
| test_init_state | 334-339 | 初始状态 |
| test_calibration | 342-357 | 校准流程 |
| test_no_alert_quiet_scene | 359-371 | 安静场景无警报 |
| test_vehicle_detection | 373-393 | 车辆检测 |
| test_proximity_warning | 395-416 | 接近警告 |
| test_cooldown_prevents_flood | 418-437 | 冷却防洪泛 |
| test_amplitude_ratio_computation | 439-446 | 幅度比计算 |

---

## 依赖与外部交互

### 输入依赖（Host API）

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| phases | &[f32] | csi_get_phase() | 每子载波相位值 |
| amplitudes | &[f32] | csi_get_amplitude() | 每子载波幅度值 |
| variance | &[f32] | csi_get_variance() | 每子载波方差 |
| motion_energy | f32 | csi_get_motion_energy() | 运动能量 |
| presence | i32 | csi_get_presence() | 存在标志 |
| n_persons | i32 | csi_get_n_persons() | 检测到的人数 |

### 数学库依赖

```rust
#[cfg(not(feature = "std"))]
use libm::sqrtf;
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
```

### 模块依赖

- **libm**：no_std 环境下的数学函数
- **no_std 兼容**：可在嵌入式环境运行

### 与 lib.rs 的关系

```rust
// lib.rs 第77行
pub mod ind_forklift_proximity;
```

事件ID在 `lib.rs` 的 `event_types` 模块中定义：
```rust
// lib.rs 第317-320行
pub const PROXIMITY_WARNING: i32 = 500;
pub const VEHICLE_DETECTED: i32 = 501;
pub const HUMAN_NEAR_VEHICLE: i32 = 502;
```

---

## 风险、边界与改进建议

### 潜在风险

1. **校准依赖**
   - 需要100帧（5秒）安静环境进行校准
   - 如果初始环境有车辆，基线会偏差
   - 建议：添加校准质量检查和重新校准机制

2. **信号特征重叠**
   - 大型金属物体（如货架）可能被误判为车辆
   - 人员携带大型金属物品可能触发车辆检测
   - 建议：添加更多区分特征（如运动模式）

3. **距离估计精度**
   - 基于幅度比的距离估计受多径效应影响
   - 实际距离与信号强度非线性关系
   - 建议：添加环境特定的距离校准

4. **unsafe 代码**
   - 使用 `static mut EVENTS` 返回事件
   - 风险：潜在的并发问题

### 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| n_sc < 4 | 返回空数组 | 合理（子载波不足） |
| 校准期间 | 无事件输出 | 合理 |
| 多车辆同时存在 | 视为单一车辆 | 建议支持多车辆追踪 |
| 快速移动车辆 | 可能检测延迟 | 建议降低防抖阈值 |

### 改进建议

1. **多车辆追踪**
   - 当前仅支持单车检测
   - 建议：添加多目标追踪（如基于子载波分组）

2. **自适应阈值**
   - 固定阈值可能不适用于所有环境
   - 建议：基于历史数据自适应调整

3. **轨迹预测**
   - 当前仅检测当前状态
   - 建议：添加轨迹预测，提前预警碰撞风险

4. **车辆类型识别**
   - 区分叉车、AGV、卡车等
   - 不同车辆类型设置不同安全距离

5. **环境学习**
   - 学习正常环境模式
   - 减少固定物体（如货架）的误报

6. **多传感器融合**
   - 结合摄像头、雷达等其他传感器
   - 提高检测可靠性

### 性能优化

- 当前实现满足 <5ms 预算
- 可优化：
  - 使用SIMD加速相位历史计算
  - 预计算环形缓冲区索引

### 安全增强

1. **冗余检测**
   - 多帧确认机制已存在
   - 可考虑添加多区域交叉验证

2. **故障安全模式**
   - 当检测失效时默认安全状态
   - 添加心跳检测机制
