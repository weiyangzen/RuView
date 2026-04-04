# intrusion.rs 研究文档

## 场景与职责

本模块实现**入侵检测**功能，属于 ADR-041 Phase 1 Security 类别模块（Event IDs 200-203）。主要用于安全监控场景，通过CSI相位扰动模式检测未经授权的进入行为。

### 核心监控目标
1. **未授权进入检测**：检测从"空"到"占用"的状态转换
2. **异常运动检测**：识别超出正常人体运动范围的相位速度
3. **区域定位**：确定入侵发生的子载波区域
4. **安全级检测**：以低漏报率为优先（允许较高误报率）

### 检测原理

| 检测指标 | 原理 | 阈值 |
|----------|------|------|
| **相位速度** | 快速移动产生高相位变化率 | > 1.5 rad/frame |
| **幅度变化** | 入侵导致信号幅度突变 | > 3σ（相对于基线） |
| **状态转换** | 从安静到扰动的突变 | 综合评分 > 0.8 |

### 性能预算
- **预算等级**：未明确指定（估计 M: < 5 ms per frame）
- **帧率**：20 Hz

---

## 功能点目的

### 1. 入侵警报 (EVENT_INTRUSION_ALERT = 200)
- 当检测到入侵行为时触发
- 携带扰动评分（0.0-1.0+）
- 防抖3帧，冷却100帧（5秒）

### 2. 入侵区域 (EVENT_INTRUSION_ZONE = 201)
- 随入侵警报一起触发
- 指示最可能的发生区域（子载波分组）
- 用于指导摄像头或安保人员

### 3. 系统布防 (EVENT_INTRUSION_ARMED = 202)
- 当系统完成校准并进入布防状态时触发
- 表示系统已准备好检测入侵
- 需要100帧（5秒）安静环境

### 4. 系统撤防 (EVENT_INTRUSION_DISARMED = 203)
- 当前实现中未使用（预留）
- 可用于手动撤防或故障状态

---

## 具体技术实现

### 关键常量定义

```rust
const MAX_SC: usize = 32;                      // 最大子载波数
const INTRUSION_VELOCITY_THRESH: f32 = 1.5;    // 入侵相位速度阈值（rad/frame）
const AMPLITUDE_CHANGE_THRESH: f32 = 3.0;      // 幅度变化阈值（σ倍数）
const ARM_FRAMES: u32 = 100;                   // 布防所需安静帧数（5秒）
const DETECT_DEBOUNCE: u8 = 3;                 // 检测防抖帧数
const ALERT_COOLDOWN: u16 = 100;               // 警报冷却帧数（5秒）
const BASELINE_FRAMES: u32 = 200;              // 基线校准帧数（10秒）
```

### 核心数据结构

```rust
/// 检测器状态枚举
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum DetectorState {
    Calibrating,     // 校准中（学习环境基线）
    Monitoring,      // 监控中（等待环境稳定）
    Armed,           // 已布防（可触发警报）
    Alert,           // 警报中（入侵已检测）
}

pub struct IntrusionDetector {
    // 基线统计
    baseline_amp: [f32; MAX_SC],      // 每子载波基线幅度
    baseline_var: [f32; MAX_SC],      // 每子载波基线方差
    
    // 校准累加器
    calib_amp_sum: [f32; MAX_SC],     // 幅度累加
    calib_amp_sq_sum: [f32; MAX_SC],  // 幅度平方累加
    calib_count: u32,                 // 校准帧计数
    
    // 状态跟踪
    prev_phases: [f32; MAX_SC],       // 上一帧相位
    phase_init: bool,                 // 相位初始化标志
    state: DetectorState,             // 当前状态
    
    // 防抖与冷却
    quiet_frames: u32,                // 连续安静帧数
    detect_frames: u8,                // 连续检测帧数
    cooldown: u16,                    // 冷却计数器
    
    // 统计
    alert_count: u32,                 // 总警报次数
    frame_count: u32,                 // 帧计数器
}
```

### 状态机

```
┌─────────────┐    200帧校准完成    ┌─────────────┐
│ Calibrating │────────────────────►│  Monitoring │
│   (校准中)   │                    │  (监控中)    │
└─────────────┘                    └──────┬──────┘
                                          │
                         100帧安静环境     │
                                          ▼
                                   ┌─────────────┐
              ┌────────────────────│    Armed    │
              │    扰动<0.3持续50帧  │   (已布防)   │
              │                    └──────┬──────┘
              │                           │
              │     扰动>=0.8持续3帧       │
              │                           ▼
              │                    ┌─────────────┐
              └────────────────────│    Alert    │
                                   │  (警报中)    │
                                   └─────────────┘
```

### 关键处理流程

#### process_frame 主流程

```rust
pub fn process_frame(
    &mut self,
    phases: &[f32],          // 当前帧相位
    amplitudes: &[f32],      // 当前帧幅度
) -> &[(i32, f32)]
```

**状态处理**：

1. **Calibrating（校准中）**
   ```rust
   DetectorState::Calibrating => {
       // 累积基线统计
       for i in 0..n_sc {
           self.calib_amp_sum[i] += amplitudes[i];
           self.calib_amp_sq_sum[i] += amplitudes[i] * amplitudes[i];
       }
       self.calib_count += 1;
       
       // 初始化相位参考
       if !self.phase_init {
           for i in 0..n_sc { self.prev_phases[i] = phases[i]; }
           self.phase_init = true;
       }
       
       // 200帧后转入Monitoring
       if self.calib_count >= BASELINE_FRAMES {
           let n = self.calib_count as f32;
           for i in 0..n_sc {
               self.baseline_amp[i] = self.calib_amp_sum[i] / n;
               let mean_sq = self.calib_amp_sq_sum[i] / n;
               let mean = self.baseline_amp[i];
               self.baseline_var[i] = mean_sq - mean * mean;
               if self.baseline_var[i] < 0.001 {
                   self.baseline_var[i] = 0.001;  // 防止除零
               }
           }
           self.state = DetectorState::Monitoring;
       }
   }
   ```

2. **Monitoring（监控中）**
   ```rust
   DetectorState::Monitoring => {
       let disturbance = self.compute_disturbance(phases, amplitudes, n_sc);
       
       if disturbance < 0.5 {
           self.quiet_frames += 1;
       } else {
           self.quiet_frames = 0;  // 重置
       }
       
       // 100帧安静后布防
       if self.quiet_frames >= ARM_FRAMES {
           self.state = DetectorState::Armed;
           emit EVENT_INTRUSION_ARMED(1.0);
       }
       
       // 更新相位参考
       for i in 0..n_sc { self.prev_phases[i] = phases[i]; }
   }
   ```

3. **Armed（已布防）**
   ```rust
   DetectorState::Armed => {
       let disturbance = self.compute_disturbance(phases, amplitudes, n_sc);
       
       if disturbance >= 0.8 {
           self.detect_frames = self.detect_frames.saturating_add(1);
           
           if self.detect_frames >= DETECT_DEBOUNCE && self.cooldown == 0 {
               self.state = DetectorState::Alert;
               self.alert_count += 1;
               self.cooldown = ALERT_COOLDOWN;
               
               emit EVENT_INTRUSION_ALERT(disturbance);
               
               let zone = self.find_disturbed_zone(amplitudes, n_sc);
               emit EVENT_INTRUSION_ZONE(zone as f32);
           }
       } else {
           self.detect_frames = 0;
       }
       
       for i in 0..n_sc { self.prev_phases[i] = phases[i]; }
   }
   ```

4. **Alert（警报中）**
   ```rust
   DetectorState::Alert => {
       let disturbance = self.compute_disturbance(phases, amplitudes, n_sc);
       
       // 扰动消退后返回Armed
       if disturbance < 0.3 {
           self.quiet_frames += 1;
           if self.quiet_frames >= ARM_FRAMES / 2 {  // 50帧
               self.state = DetectorState::Armed;
               self.detect_frames = 0;
               self.quiet_frames = 0;
           }
       } else {
           self.quiet_frames = 0;
       }
       
       for i in 0..n_sc { self.prev_phases[i] = phases[i]; }
   }
   ```

### 扰动评分计算

```rust
fn compute_disturbance(&self, phases: &[f32], amplitudes: &[f32], n_sc: usize) -> f32 {
    let mut phase_score = 0.0f32;
    let mut amp_score = 0.0f32;
    
    for i in 0..n_sc {
        // 相位速度评分
        let phase_vel = fabsf(phases[i] - self.prev_phases[i]);
        if phase_vel > INTRUSION_VELOCITY_THRESH {  // > 1.5 rad/frame
            phase_score += 1.0;
        }
        
        // 幅度偏差评分
        let amp_dev = fabsf(amplitudes[i] - self.baseline_amp[i]);
        let sigma = sqrtf(self.baseline_var[i]);
        if amp_dev > AMPLITUDE_CHANGE_THRESH * sigma {  // > 3σ
            amp_score += 1.0;
        }
    }
    
    let n = n_sc as f32;
    // 综合评分：相位60% + 幅度40%
    (phase_score / n) * 0.6 + (amp_score / n) * 0.4
}
```

### 区域定位

```rust
fn find_disturbed_zone(&self, amplitudes: &[f32], n_sc: usize) -> usize {
    // 将子载波分为若干区域（每区4个子载波）
    let zone_count = (n_sc / 4).max(1);
    let subs_per_zone = n_sc / zone_count;
    
    let mut max_dev = 0.0f32;
    let mut max_zone = 0usize;
    
    for z in 0..zone_count {
        let start = z * subs_per_zone;
        let end = if z == zone_count - 1 { n_sc } else { start + subs_per_zone };
        
        let mut zone_dev = 0.0f32;
        for i in start..end {
            zone_dev += fabsf(amplitudes[i] - self.baseline_amp[i]);
        }
        
        if zone_dev > max_dev {
            max_dev = zone_dev;
            max_zone = z;
        }
    }
    
    max_zone
}
```

---

## 关键代码路径与文件引用

### 本文件内关键路径

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 数学函数导入 | 11-16 | libm fabsf, sqrtf 适配 |
| 常量定义 | 19-43 | 所有阈值和事件ID |
| DetectorState 枚举 | 46-56 | 检测器状态 |
| 结构体定义 | 59-84 | IntrusionDetector |
| new() | 86-103 | 构造函数 |
| process_frame() | 106-239 | 主处理逻辑（状态机） |
| compute_disturbance() | 242-264 | 扰动评分计算 |
| find_disturbed_zone() | 267-289 | 区域定位 |
| 辅助方法 | 291-299 | 状态查询 |
| 单元测试 | 302-379 | 6个测试用例 |

### 事件ID定义

```rust
pub const EVENT_INTRUSION_ALERT: i32 = 200;
pub const EVENT_INTRUSION_ZONE: i32 = 201;
pub const EVENT_INTRUSION_ARMED: i32 = 202;
pub const EVENT_INTRUSION_DISARMED: i32 = 203;
```

### 测试覆盖

| 测试用例 | 行号 | 验证功能 |
|----------|------|----------|
| test_intrusion_init | 306-311 | 初始状态 |
| test_calibration_phase | 313-324 | 校准流程 |
| test_arm_after_quiet | 326-343 | 布防流程 |
| test_intrusion_detection | 345-378 | 入侵检测 |

---

## 依赖与外部交互

### 输入依赖（Host API）

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| phases | &[f32] | csi_get_phase() | 每子载波相位值 |
| amplitudes | &[f32] | csi_get_amplitude() | 每子载波幅度值 |

### 数学库依赖

```rust
#[cfg(not(feature = "std"))]
use libm::{fabsf, sqrtf};
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
#[cfg(feature = "std")]
fn fabsf(x: f32) -> f32 { x.abs() }
```

### 模块依赖

- **libm**：no_std 数学函数
- **no_std 兼容**：可在嵌入式环境运行

### 与 lib.rs 的关系

```rust
// lib.rs 第46行
pub mod intrusion;
```

事件ID在 `lib.rs` 的 `event_types` 模块中定义：
```rust
// lib.rs 第221-223行
pub const INTRUSION_ALERT: i32 = 200;
pub const INTRUSION_ZONE: i32 = 201;
```

注意：`INTRUSION_ARMED` 和 `INTRUSION_DISARMED` 在 `lib.rs` 中未定义，仅在模块内部使用。

---

## 风险、边界与改进建议

### 潜在风险

1. **校准依赖**
   - 需要200帧（10秒）进行初始校准
   - 需要额外100帧（5秒）安静环境才能布防
   - 在繁忙环境中可能难以完成布防
   - 建议：添加手动校准或预设基线选项

2. **基线漂移**
   - 环境变化（温度、湿度）可能导致基线漂移
   - 当前实现无自适应基线更新
   - 建议：添加缓慢基线跟踪机制

3. **宠物/小动物误报**
   - 小动物可能触发相位速度阈值
   - 建议：添加上下限过滤或体型估计

4. **unsafe 代码**
   - 使用 `static mut EVENTS` 返回事件
   - 风险：潜在的并发问题

### 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| n_sc < 2 | 返回空数组 | 合理 |
| variance < 0.001 | 强制设为0.001 | 防止除零 |
| 持续高扰动 | 触发一次后进入冷却 | 合理 |
| 快速状态切换 | 需要50帧安静才能恢复 | 合理 |

### 改进建议

1. **自适应阈值**
   - 基于环境噪声动态调整阈值
   - 减少固定阈值带来的误报/漏报

2. **模式识别**
   - 区分人体入侵、宠物、风吹门等不同模式
   - 使用简单的模板匹配或机器学习

3. **多区域独立**
   - 当前仅报告最扰动区域
   - 建议：支持多区域同时监控和独立警报

4. **时间模式学习**
   - 学习正常活动时间（如工作时间有人是正常的）
   - 仅在异常时间段触发警报

5. **视频联动**
   - 入侵警报触发摄像头转向该区域
   - 提高取证能力

6. **移动应用集成**
   - 实时推送入侵警报
   - 远程布防/撤防控制

### 安全增强

1. **防欺骗检测**
   - 检测可能的信号干扰或欺骗
   - 确保系统完整性

2. **冗余验证**
   - 多传感器交叉验证
   - 减少单一传感器误报

3. **安全启动**
   - 校准期间如果有人立即警报
   - 防止在校准期间潜入

### 性能优化

- 当前实现性能良好
- 可优化：
  - 使用SIMD加速扰动计算
  - 缓存区域边界计算
