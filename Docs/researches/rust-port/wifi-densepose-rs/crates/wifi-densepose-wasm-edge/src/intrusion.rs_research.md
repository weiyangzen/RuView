# intrusion.rs 研究文档

## 场景与职责

本模块实现**入侵检测**，属于 ADR-041 Phase 1 Security（安全类别）模块。主要用于检测未经授权的进入，通过监控 CSI 相位扰动模式识别入侵行为。

### 核心应用场景
- **周界防护**：建筑物、园区边界入侵检测
- **室内安防**：办公室、仓库、住宅的非法进入检测
- **关键基础设施**：数据中心、变电站、通信基站的安全监控
- **临时安保**：活动场地、施工区域的临时安防部署

### 安全策略
- **低漏报率优先**：宁可误报也不漏报真正的入侵事件
- **高灵敏度**：能够检测各种入侵方式（攀爬、挖掘、快速穿越等）

---

## 功能点目的

### 1. 基线校准（Baseline Calibration）
- **目的**：学习环境背景，建立正常状态的参考基线
- **时长**：200 帧（10 秒 @ 20Hz）
- **统计量**：每子载波幅度均值和方差

### 2. 布防/撤防状态管理
- **目的**：控制检测系统的敏感状态
- **状态流转**：
  - Calibrating → Monitoring → Armed → Alert → Armed

### 3. 入侵检测（Intrusion Detection）
- **目的**：检测异常扰动，识别潜在入侵
- **检测依据**：
  - 相位速度超过阈值（1.5 rad/帧）
  - 幅度变化超过阈值（3 倍标准差）
- **防抖**：3 帧确认
- **冷却**：100 帧（5 秒）

### 4. 区域定位（Zone Localization）
- **目的**：确定入侵发生的区域，辅助响应
- **方法**：将子载波分组，找出扰动最大的区域

---

## 具体技术实现

### 关键常量定义

```rust
const MAX_SC: usize = 32;                     // 最大子载波数
const INTRUSION_VELOCITY_THRESH: f32 = 1.5;   // 入侵相位速度阈值（rad/帧）
const AMPLITUDE_CHANGE_THRESH: f32 = 3.0;     // 幅度变化阈值（倍标准差）
const ARM_FRAMES: u32 = 100;                  // 布防前安静帧数（5秒）
const DETECT_DEBOUNCE: u8 = 3;                // 检测防抖帧数
const ALERT_COOLDOWN: u16 = 100;              // 告警冷却（5秒）
const BASELINE_FRAMES: u32 = 200;             // 基线校准帧数（10秒）
```

### Event ID 分配（200-203 系列）

| Event ID | 常量名 | 含义 | 值编码 |
|----------|--------|------|--------|
| 200 | `EVENT_INTRUSION_ALERT` | 入侵告警 | 扰动分数 (0-1) |
| 201 | `EVENT_INTRUSION_ZONE` | 入侵区域 | 区域编号 |
| 202 | `EVENT_INTRUSION_ARMED` | 系统布防 | 1.0 |
| 203 | `EVENT_INTRUSION_DISARMED` | 系统撤防 | 1.0 |

### 核心数据结构

#### DetectorState 枚举
```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum DetectorState {
    Calibrating,    // 校准基线（学习背景环境）
    Monitoring,     // 监控但未布防（等待环境稳定）
    Armed,          // 已布防 - 将触发入侵检测
    Alert,          // 告警状态 - 入侵已检测
}
```

#### IntrusionDetector 结构
```rust
pub struct IntrusionDetector {
    // 基线统计
    baseline_amp: [f32; MAX_SC],      // 每子载波基线幅度
    baseline_var: [f32; MAX_SC],      // 每子载波基线方差
    
    // 校准累加器
    calib_amp_sum: [f32; MAX_SC],     // 幅度累加
    calib_amp_sq_sum: [f32; MAX_SC],  // 幅度平方累加
    calib_count: u32,                 // 校准帧计数
    
    // 历史数据
    prev_phases: [f32; MAX_SC],       // 上一帧相位值
    phase_init: bool,                 // 相位初始化标志
    
    // 状态管理
    state: DetectorState,             // 当前状态
    quiet_frames: u32,                // 连续安静帧计数
    detect_frames: u8,                // 连续检测帧计数（防抖）
    cooldown: u16,                    // 冷却计时器
    
    // 统计
    alert_count: u32,                 // 总告警次数
    frame_count: u32,                 // 帧计数器
}
```

### 状态机转换

```
┌─────────────┐
│ Calibrating │◄─────────────────────────┐
└──────┬──────┘                          │
       │ 200 frames                      │
       ▼                                  │
┌─────────────┐     disturbance         │
│  Monitoring │◄─────────────────────────┤
└──────┬──────┘                          │
       │ 100 quiet frames                │
       ▼                                  │
┌─────────────┐     detection           │
│    Armed    │──────────────────────────┤
└──────┬──────┘                          │
       │                                  │
       ▼                                  │
┌─────────────┐     disturbance subsides │
│    Alert    │──────────────────────────┘
└─────────────┘     (50 quiet frames)
```

### 关键处理流程

#### `process_frame()` 主处理流程

```rust
pub fn process_frame(
    &mut self,
    phases: &[f32],           // 每子载波相位值
    amplitudes: &[f32],       // 每子载波幅度值
) -> &[(i32, f32)]
```

**处理步骤详解（按状态）：**

##### State: Calibrating
```rust
DetectorState::Calibrating => {
    // 累积基线统计
    for i in 0..n_sc {
        self.calib_amp_sum[i] += amplitudes[i];
        self.calib_amp_sq_sum[i] += amplitudes[i] * amplitudes[i];
    }
    self.calib_count += 1;
    
    // 初始化相位历史
    if !self.phase_init {
        for i in 0..n_sc {
            self.prev_phases[i] = phases[i];
        }
        self.phase_init = true;
    }
    
    // 校准完成，计算统计量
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

##### State: Monitoring
```rust
DetectorState::Monitoring => {
    let disturbance = self.compute_disturbance(phases, amplitudes, n_sc);
    
    if disturbance < 0.5 {
        self.quiet_frames += 1;
    } else {
        self.quiet_frames = 0;  // 重置安静计数
    }
    
    // 环境稳定后布防
    if self.quiet_frames >= ARM_FRAMES {
        self.state = DetectorState::Armed;
        emit EVENT_INTRUSION_ARMED(1.0);
    }
    
    // 更新相位历史
    for i in 0..n_sc {
        self.prev_phases[i] = phases[i];
    }
}
```

##### State: Armed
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
            
            // 定位扰动区域
            let zone = self.find_disturbed_zone(amplitudes, n_sc);
            emit EVENT_INTRUSION_ZONE(zone as f32);
        }
    } else {
        self.detect_frames = 0;
    }
    
    for i in 0..n_sc {
        self.prev_phases[i] = phases[i];
    }
}
```

##### State: Alert
```rust
DetectorState::Alert => {
    let disturbance = self.compute_disturbance(phases, amplitudes, n_sc);
    
    // 扰动消退后返回布防状态
    if disturbance < 0.3 {
        self.quiet_frames += 1;
        if self.quiet_frames >= ARM_FRAMES / 2 {  // 50 帧
            self.state = DetectorState::Armed;
            self.detect_frames = 0;
            self.quiet_frames = 0;
        }
    } else {
        self.quiet_frames = 0;
    }
    
    for i in 0..n_sc {
        self.prev_phases[i] = phases[i];
    }
}
```

### 核心算法详解

#### 1. 扰动分数计算
```rust
fn compute_disturbance(&self, phases: &[f32], amplitudes: &[f32], n_sc: usize) -> f32 {
    let mut phase_score = 0.0f32;
    let mut amp_score = 0.0f32;
    
    for i in 0..n_sc {
        // 相位速度（帧间相位差）
        let phase_vel = fabsf(phases[i] - self.prev_phases[i]);
        if phase_vel > INTRUSION_VELOCITY_THRESH {
            phase_score += 1.0;
        }
        
        // 幅度偏差（相对于基线标准差）
        let amp_dev = fabsf(amplitudes[i] - self.baseline_amp[i]);
        let sigma = sqrtf(self.baseline_var[i]);
        if amp_dev > AMPLITUDE_CHANGE_THRESH * sigma {
            amp_score += 1.0;
        }
    }
    
    let n = n_sc as f32;
    // 综合分数：相位扰动权重 0.6，幅度扰动权重 0.4
    (phase_score / n) * 0.6 + (amp_score / n) * 0.4
}
```

#### 2. 扰动区域定位
```rust
fn find_disturbed_zone(&self, amplitudes: &[f32], n_sc: usize) -> usize {
    let zone_count = (n_sc / 4).max(1);  // 每区 4 个子载波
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

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/intrusion.rs
```

### 模块导出
在 `lib.rs` 中导出：
```rust
// ADR-040 flagship modules
pub mod intrusion;
```

### Event Type 注册
在 `lib.rs` 的 `event_types` 模块中：
```rust
// Security (200-299)
pub const INTRUSION_ALERT: i32 = 200;
pub const INTRUSION_ZONE: i32 = 201;
```

### 数学库依赖
```rust
#[cfg(not(feature = "std"))]
use libm::{fabsf, sqrtf};
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
#[cfg(feature = "std")]
fn fabsf(x: f32) -> f32 { x.abs() }
```

---

## 依赖与外部交互

### 外部依赖
- **libm**: 提供 `fabsf` 和 `sqrtf` 函数（no_std 环境）

### 主机 API 输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `phases` | `&[f32]` | 主机 CSI 处理 | 每子载波相位值 |
| `amplitudes` | `&[f32]` | 主机 CSI 处理 | 每子载波幅度值 |

### 与其他模块的关系
- **独立模块**：不依赖其他 WASM 模块
- **与 `sec_perimeter_breach` 等的关系**：同属安全类别，但针对不同场景

### 输出事件
通过 `process_frame()` 返回的事件数组，由主机通过 `csi_emit_event()` 发送。

---

## 风险、边界与改进建议

### 潜在风险

#### 1. 环境变化敏感性
- **风险**：校准后环境变化（如温度、湿度、物体移动）可能导致基线失效
- **影响**：可能产生大量误报或漏报

#### 2. 相位缠绕问题
- **风险**：CSI 相位是周期性的（-π 到 +π），快速运动可能导致相位缠绕
- **影响**：`phases[i] - self.prev_phases[i]` 可能计算错误

#### 3. 多径环境复杂性
- **风险**：复杂多径环境可能导致基线不稳定
- **影响**：难以区分正常多径变化和真实入侵

#### 4. 小动物/物体干扰
- **风险**：小动物、风吹动的物体可能触发检测
- **影响**：误报率升高

#### 5. 使用 `unsafe` 的静态事件数组
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```

### 边界条件

| 场景 | 行为 |
|------|------|
| 子载波数 < 2 | 返回空事件数组 |
| 校准期间 | 不输出任何事件 |
| 基线方差 < 0.001 | 设置为 0.001 防止除零 |
| 冷却期内 | 入侵告警被抑制 |
| 扰动分数 < 0.8 | 不触发告警 |
| 告警后扰动 < 0.3 | 开始计算安静帧数 |

### 性能预算
- **目标**：未明确指定，但应 < 5ms
- **实际**：纯数值运算，预计 < 0.5ms

### 改进建议

#### 1. 相位解缠绕
```rust
fn unwrap_phase(prev: f32, curr: f32) -> f32 {
    let diff = curr - prev;
    if diff > PI { curr - 2.0 * PI }
    else if diff < -PI { curr + 2.0 * PI }
    else { curr }
}
```

#### 2. 自适应基线更新
```rust
pub fn update_baseline(&mut self, alpha: f32) {
    // 使用 EMA 缓慢更新基线，适应环境变化
    for i in 0..MAX_SC {
        self.baseline_amp[i] = alpha * self.baseline_amp[i] 
                               + (1.0 - alpha) * new_amp;
    }
}
```

#### 3. 机器学习分类
- 训练模型区分人类入侵、小动物、环境噪声
- 减少误报率

#### 4. 多区域独立监控
```rust
pub struct MultiZoneDetector {
    zones: [ZoneDetector; MAX_ZONES],
    // 每个区域独立校准和检测
}
```

#### 5. 时间模式分析
- 分析入侵事件的时间模式
- 区分一次性事件和持续威胁

#### 6. 消除 `unsafe` 代码
使用返回固定数组的方式。

#### 7. 远程布防/撤防接口
```rust
pub fn arm(&mut self) { /* 手动布防 */ }
pub fn disarm(&mut self) { /* 手动撤防 */ }
```

### 测试覆盖
当前测试包含：
- 初始化状态验证
- 校准阶段验证
- 布防过程验证
- 入侵检测验证

**建议补充**：
- 相位缠绕场景测试
- 环境变化适应性测试
- 多区域定位精度测试
- 长时间运行稳定性测试
- 不同类型入侵方式测试（攀爬、穿越、挖掘）
