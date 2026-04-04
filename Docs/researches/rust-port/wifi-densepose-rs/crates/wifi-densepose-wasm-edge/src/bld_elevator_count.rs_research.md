# bld_elevator_count.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`bld_elevator_count.rs` 是 ADR-041 Category 3: Smart Building 类别的电梯乘员计数模块，实现基于受限空间多径分析的 occupancy 检测。该模块在 ESP32-S3 的 WASM3 解释器上运行，专门设计用于电梯轿厢环境。

### 1.2 核心职责
- **乘员计数**: 估计电梯轿厢内人数 (1-12 人)
- **门状态检测**: 识别电梯门开关事件
- **超载预警**: 检测超过阈值的人数
- **多源融合**: 结合 CSI 特征和 host 提示

### 1.3 应用场景
| 场景 | 应用目标 |
|------|----------|
| 智能楼宇 | 电梯调度优化 |
| 安全管理 | 超载预警和阻止 |
| 能源优化 | 空梯节能模式 |
| 人流分析 | 高峰时段统计 |

### 1.4 核心假设
- **受限空间**: 电梯轿厢形成独特的多径环境
- **幅度-人数关系**: 多径方差与人数近似线性
- **门事件特征**: 门开关导致多径几何突变

---

## 2. 功能点目的

### 2.1 乘员计数
- **目的**: 估计轿厢内人数
- **方法**: 方差比率映射 + 运动能量修正
- **融合**: 60% host 提示 + 40% 自主估计
- **范围**: 0-12 人

### 2.2 门状态检测
- **目的**: 检测电梯门开关
- **方法**: 帧间幅度变化率
- **阈值**: sqrt(baseline_variance) * 4.0
- **防抖**: 3 帧确认 + 40 帧冷却

### 2.3 超载检测
- **目的**: 预警超载情况
- **阈值**: 默认 10 人（可配置）
- **输出**: OVERLOAD_WARNING 事件

### 2.4 事件系统
| 事件 ID | 事件名称 | 触发条件 | 值含义 |
|---------|----------|----------|--------|
| 330 | ELEVATOR_COUNT | 每 10 帧 | 估计人数 |
| 331 | DOOR_OPEN | 门开检测 | 当前人数 |
| 332 | DOOR_CLOSE | 门关检测 | 当前人数 |
| 333 | OVERLOAD_WARNING | 人数 ≥ 阈值 | 当前人数 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct ElevatorCounter {
    // 基线数据
    baseline_amp: [f32; MAX_SC],     // 空轿厢幅度基线
    baseline_var: [f32; MAX_SC],     // 空轿厢方差基线
    
    // 状态跟踪
    prev_amp: [f32; MAX_SC],         // 上一帧幅度
    smoothed_var: f32,               // EMA 平滑方差
    smoothed_spread: f32,            // EMA 平滑幅度分布
    
    // 校准状态
    calib_amp_sum: [f32; MAX_SC],    // 幅度累加
    calib_amp_sq_sum: [f32; MAX_SC], // 幅度平方累加
    calib_count: u32,                // 校准计数
    calibrated: bool,                // 校准完成
    
    // 计数状态
    count: u8,                       // 当前估计人数
    overload_thresh: u8,             // 超载阈值
    
    // 门状态
    door: DoorState,                 // 当前门状态
    door_debounce: u8,               // 防抖计数
    door_pending_open: bool,         // 待处理门事件
    door_cooldown: u16,              // 冷却计数
    
    frame_count: u32,                // 帧计数
}

pub enum DoorState {
    Closed,
    Open,
}
```

### 3.2 关键常量
```rust
const MAX_SC: usize = 32;              // 最大子载波数
const MAX_OCCUPANTS: usize = 12;       // 最大乘员数
const DEFAULT_OVERLOAD: u8 = 10;       // 默认超载阈值
const BASELINE_FRAMES: u32 = 200;      // 校准帧数
const ALPHA: f32 = 0.15;               // EMA 因子
const DOOR_VARIANCE_RATIO: f32 = 4.0;  // 门检测阈值倍数
const DOOR_DEBOUNCE: u8 = 3;           // 门事件防抖帧数
const DOOR_COOLDOWN: u16 = 40;         // 门事件冷却帧数
const EMIT_INTERVAL: u32 = 10;         // 计数事件间隔
```

### 3.3 关键流程

#### 3.3.1 校准阶段
```rust
if !self.calibrated {
    for i in 0..n_sc {
        self.calib_amp_sum[i] += amplitudes[i];
        self.calib_amp_sq_sum[i] += amplitudes[i] * amplitudes[i];
    }
    self.calib_count += 1;
    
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
            self.prev_amp[i] = amplitudes[i];
        }
        self.calibrated = true;
    }
    return &[];  // 校准期间无输出
}
```

#### 3.3.2 多径统计计算
```rust
// 1. 计算帧统计
let mut var_sum = 0.0f32;
let mut spread_sum = 0.0f32;
let mut delta_sum = 0.0f32;

for i in 0..n_sc {
    let dev = amplitudes[i] - self.baseline_amp[i];
    var_sum += dev * dev;                          // 方差贡献
    spread_sum += fabsf(dev);                       // 分布贡献
    delta_sum += fabsf(amplitudes[i] - self.prev_amp[i]);  // 帧间变化
    self.prev_amp[i] = amplitudes[i];
}

let frame_var = var_sum / n_f;
let frame_spread = spread_sum / n_f;
let frame_delta = delta_sum / n_f;

// 2. EMA 平滑
self.smoothed_var = ALPHA * frame_var + (1.0 - ALPHA) * self.smoothed_var;
self.smoothed_spread = ALPHA * frame_spread + (1.0 - ALPHA) * self.smoothed_spread;
```

#### 3.3.3 门状态检测
```rust
// 计算基线平均方差
let baseline_avg_var = sum(self.baseline_var) / n_f;
let door_threshold = sqrtf(baseline_avg_var) * DOOR_VARIANCE_RATIO;
let is_door_event = frame_delta > door_threshold;

if is_door_event && self.door_cooldown == 0 {
    let pending_open = self.door == DoorState::Closed;
    if self.door_pending_open == pending_open {
        self.door_debounce += 1;
    } else {
        self.door_pending_open = pending_open;
        self.door_debounce = 1;
    }
} else {
    self.door_debounce = 0;
}

// 防抖确认
if self.door_debounce >= DOOR_DEBOUNCE {
    if self.door_pending_open {
        self.door = DoorState::Open;
        emit EVENT_DOOR_OPEN;
    } else {
        self.door = DoorState::Closed;
        emit EVENT_DOOR_CLOSE;
    }
    self.door_cooldown = DOOR_COOLDOWN;
}
```

#### 3.3.4 乘员计数
```rust
// 1. 方差比率估计
let var_ratio = if baseline_avg_var > 0.001 {
    self.smoothed_var / baseline_avg_var
} else {
    self.smoothed_var * 100.0
};

// 2. 经验映射: 每人约增加 1.0 方差比率
let var_estimate = (var_ratio * 1.2) as u8;

// 3. 运动能量修正
let motion_bonus = if motion_energy > 0.5 { 1u8 } else { 0u8 };
let own_estimate = var_estimate.saturating_add(motion_bonus);
let clamped_estimate = min(own_estimate, MAX_OCCUPANTS as u8);

// 4. 与 host 提示融合
if host_n_persons > 0 {
    let host_val = host_n_persons as u8;
    // 加权平均: 60% host, 40% own
    let fused = ((host_val as u16 * 6 + clamped_estimate as u16 * 4) / 10) as u8;
    self.count = min(fused, MAX_OCCUPANTS as u8);
} else {
    self.count = clamped_estimate;
}
```

### 3.4 算法详解

#### 3.4.1 多径-人数关系
在受限电梯空间中：
- **空轿厢**: 稳定的反射路径，低方差
- **有人**: 身体作为散射体，增加多径复杂度
- **人数增加**: 更多散射体 → 更高方差

经验公式: `occupants ≈ 1.2 * (var_current / var_baseline)`

#### 3.4.2 门事件检测原理
门开关导致：
- **门开**: 外部信号进入，多径几何突变
- **门关**: 封闭空间恢复，多径稳定
- **检测**: 帧间幅度变化率 > 阈值

#### 3.4.3 EMA 平滑特性
```
时间常数 τ = 1/α ≈ 6.67 帧
响应延迟: 约 10 帧达到 80% 稳态
作用: 抑制瞬时噪声，稳定计数
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── src/
│   ├── bld_elevator_count.rs     # 本模块
│   ├── bld_energy_audit.rs       # 相关楼宇模块
│   ├── bld_hvac_presence.rs      # 相关楼宇模块
│   ├── lib.rs                     # 模块导出和事件定义
│   └── ...
└── tests/
    └── ...                        # 内联测试
```

### 4.2 关键代码路径

#### 4.2.1 初始化路径
```rust
// bld_elevator_count.rs:94-113
pub const fn new() -> Self {
    Self {
        baseline_amp: [0.0; MAX_SC],
        baseline_var: [0.0; MAX_SC],
        prev_amp: [0.0; MAX_SC],
        smoothed_var: 0.0,
        smoothed_spread: 0.0,
        calib_amp_sum: [0.0; MAX_SC],
        calib_amp_sq_sum: [0.0; MAX_SC],
        calib_count: 0,
        calibrated: false,
        count: 0,
        overload_thresh: DEFAULT_OVERLOAD,
        door: DoorState::Closed,
        door_debounce: 0,
        door_pending_open: false,
        door_cooldown: 0,
        frame_count: 0,
    }
}
```

#### 4.2.2 主处理路径
```rust
// bld_elevator_count.rs:123-303
pub fn process_frame(
    &mut self,
    amplitudes: &[f32],
    phases: &[f32],
    motion_energy: f32,
    host_n_persons: i32,
) -> &[(i32, f32)]
```

#### 4.2.3 在 lib.rs 中的事件定义
```rust
// lib.rs:266-270
pub const ELEVATOR_COUNT: i32 = 330;
pub const DOOR_OPEN: i32 = 331;
pub const DOOR_CLOSE: i32 = 332;
pub const OVERLOAD_WARNING: i32 = 333;
```

### 4.3 测试覆盖
```rust
// bld_elevator_count.rs:326-461
#[cfg(test)]
mod tests {
    #[test]
    fn test_elevator_init() { ... }
    #[test]
    fn test_calibration() { ... }
    #[test]
    fn test_occupancy_increases_with_variance() { ... }
    #[test]
    fn test_host_hint_fusion() { ... }
    #[test]
    fn test_overload_event() { ... }
    #[test]
    fn test_door_detection() { ... }
    #[test]
    fn test_short_input() { ... }
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| libm | fabsf, sqrtf | 0.2 |

### 5.2 条件编译
```rust
#[cfg(not(feature = "std"))]
use libm::{fabsf, sqrtf};
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
```

### 5.3 宿主 API 交互
```rust
// Host API 使用 (文档说明)
// csi_get_amplitude()    → amplitudes[]
// csi_get_phase()        → phases[]
// csi_get_motion_energy() → motion_energy
// csi_get_n_persons()    → host_n_persons
```

### 5.4 与其他模块关系
```
bld_elevator_count.rs
├── 输入: amplitudes[], phases[], motion_energy, host_n_persons
├── 相关: bld_energy_audit.rs (同属 Smart Building)
├── 相关: bld_hvac_presence.rs (同属 Smart Building)
└── 输出: 330-333 系列事件
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 静态可变事件缓冲区
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```
- **风险**: 使用 `unsafe` 和 `static mut`
- **缓解**: 单线程 WASM 环境相对安全

#### 6.1.2 校准依赖
- **风险**: 200 帧校准需要空轿厢
- **影响**: 非空初始化导致基线错误
- **缓解**: 预校准值或动态校准检测

#### 6.1.3 方差-人数线性假设
- **风险**: 实际关系可能非线性
- **影响**: 高人数时估计偏差
- **缓解**: 分段线性或查表法

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| n_sc < 2 | 返回空事件列表 |
| baseline_avg_var < 0.001 | 使用替代计算 |
| host_n_persons = 0 | 纯自主估计 |
| 门冷却期 | 抑制门事件检测 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **自适应校准**: 检测非空初始化并警告
2. **多区域检测**: 区分轿厢不同区域的 occupancy
3. **方向检测**: 识别进出方向

#### 6.3.2 长期改进
1. **机器学习**: 使用轻量级模型提升计数精度
2. **多传感器融合**: 结合重量传感器、红外等
3. **人群密度**: 区分紧密聚集 vs 分散站立

#### 6.3.3 代码优化
```rust
// 建议: 添加方向检测
pub enum Direction {
    Entering,
    Leaving,
    Stationary,
}

// 建议: 区域化分析
pub struct ZoneCounter {
    zones: [OccupancyZone; 4],  // 轿厢分区
}
```

### 6.4 性能特征
- **时间复杂度**: O(n_sc) 每帧
- **空间复杂度**: O(MAX_SC) ≈ 256 字节
- **校准时间**: 200 帧 (10 秒 @ 20Hz)
- **门检测延迟**: 3 帧确认 + 响应时间

### 6.5 物理模型分析

#### 6.5.1 多径模型
电梯轿厢可建模为金属腔体：
- **空载**: 固定的驻波模式
- **载人**: 散射体引入新的传播路径
- **方差增加**: 路径多样性增加

#### 6.5.2 经验系数
```rust
let var_estimate = (var_ratio * 1.2) as u8;
```
系数 1.2 来源于：
- 方差比率到人数的映射
- 考虑人体散射截面
- 电梯尺寸和材质影响

#### 6.5.3 融合权重
```rust
let fused = ((host_val * 6 + own_estimate * 4) / 10) as u8;
```
60/40 权重设计：
- Host 提示通常更可靠（专用传感器）
- CSI 提供独立验证
- 加权平均降低方差

---

## 7. 参考文档

- [ADR-041] Smart Building Module Specification
- Multipath Propagation in Indoor Environments (Rappaport)
- ESP32-S3 Technical Reference Manual
- Elevator Traffic Analysis (Barney & dos Santos)
