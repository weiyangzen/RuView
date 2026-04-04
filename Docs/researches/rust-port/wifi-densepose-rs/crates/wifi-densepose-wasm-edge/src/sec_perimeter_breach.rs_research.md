# sec_perimeter_breach.rs 深度研究文档

## 1. 场景与职责

### 1.1 业务场景
`sec_perimeter_breach.rs` 实现**多区域周界入侵检测**模块，属于 ADR-041 Category 2 Security（安全与防护）类别。该模块通过分析 CSI 子载波组的相位梯度变化，检测以下场景：
- **周界入侵**: 人员穿越安全边界（如围栏、警戒线）
- **接近检测**: 人员从外部接近受保护区域
- **离开检测**: 人员从内部离开区域
- **区域间移动**: 追踪人员在多个监控区域间的移动轨迹

### 1.2 核心职责
- **多区域监控**: 支持最多 4 个独立的周界区域
- **方向判定**: 通过相位梯度时序分析判断运动方向（接近 vs 离开）
- **基线校准**: 自动学习环境基线，适应不同部署场景
- **区域转换追踪**: 检测人员在不同区域间的移动

### 1.3 事件定义（210系列）
| 事件ID | 事件名称 | 说明 | 值含义 |
|--------|----------|------|--------|
| 210 | PERIMETER_BREACH | 周界入侵 | 干扰能量值 |
| 211 | APPROACH_DETECTED | 接近检测 | 区域索引 |
| 212 | DEPARTURE_DETECTED | 离开检测 | 区域索引 |
| 213 | ZONE_TRANSITION | 区域转换 | 编码值 (from*10 + to) |

### 1.4 性能预算
- **预算类别**: S (<5ms)
- **实际复杂度**: O(MAX_ZONES × subs_per_zone) = O(32) 每帧

---

## 2. 功能点目的

### 2.1 多区域设计

将子载波划分为最多 4 个区域（zones）：
```
子载波索引: [0-7] [8-15] [16-23] [24-31]
区域:        Zone0  Zone1  Zone2   Zone3
```

**区域化优势**：
- 空间分辨率：不同子载波组对应不同空间位置
- 并行检测：同时监控多个入侵点
- 轨迹追踪：通过区域间转换重建移动路径

### 2.2 相位梯度分析

**核心原理**：
- 人体移动引起多径信号变化
- 相位梯度（相邻子载波相位差）对运动敏感
- 梯度幅度和方差比率反映干扰强度

**检测指标**：
1. **Phase Gradient**: 相邻子载波相位差的平均值
2. **Variance Ratio**: 当前方差与基线方差的比率
3. **Energy**: 综合指标 = 0.6 × gradient_ratio + 0.4 × var_ratio

### 2.3 方向判定

通过能量历史趋势判断方向：
- **Approach（接近）**: 能量递增趋势（干扰源靠近）
- **Departure（离开）**: 能量递减趋势（干扰源远离）

使用线性回归计算趋势斜率：
```rust
// 最小二乘法拟合能量历史
let trend = (n * sxy - sx * sy) / (n * sxx - sx * sx);
```

### 2.4 关键阈值参数

| 参数 | 值 | 说明 |
|------|-----|------|
| MAX_ZONES | 4 | 最大区域数 |
| MAX_SC | 32 | 最大子载波数 |
| BASELINE_FRAMES | 100 | 基线校准帧数（5秒@20Hz）|
| BREACH_GRADIENT_THRESH | 0.6 rad/subcarrier | 入侵梯度阈值 |
| VARIANCE_RATIO_THRESH | 2.5 | 方差比率阈值 |
| DIRECTION_DEBOUNCE | 3 帧 | 方向确认防抖 |
| COOLDOWN | 40 帧 (2秒) | 事件冷却期 |
| HISTORY_LEN | 8 | 能量历史缓冲区大小 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 区域状态（ZoneState）
```rust
struct ZoneState {
    baseline_grad: f32,              // 基线梯度幅度
    baseline_var: f32,               // 基线方差
    energy_history: [f32; 8],        // 能量历史（用于趋势分析）
    hist_idx: usize,                 // 历史缓冲区索引
    disturb_run: u8,                 // 连续干扰帧计数
}
```

#### 3.1.2 检测器主体
```rust
pub struct PerimeterBreachDetector {
    zones: [ZoneState; 4],           // 4个区域状态
    cal_grad_sum: [f32; 4],          // 校准梯度累加
    cal_var_sum: [f32; 4],           // 校准方差累加
    cal_count: u32,                  // 校准帧计数
    calibrated: bool,                // 校准完成标志
    prev_phases: [f32; 32],          // 上一帧相位值
    phase_init: bool,                // 相位初始化标志
    last_active_zone: i32,           // 最后活跃区域
    cd_breach: u16,                  // 入侵事件冷却
    cd_approach: u16,                // 接近事件冷却
    cd_departure: u16,               // 离开事件冷却
    cd_transition: u16,              // 转换事件冷却
    approach_run: [u8; 4],           // 接近确认计数
    departure_run: [u8; 4],          // 离开确认计数
}
```

### 3.2 关键流程

#### 3.2.1 主处理流程（process_frame）
```rust
pub fn process_frame(
    &mut self,
    phases: &[f32],          // 子载波相位
    amplitudes: &[f32],      // 子载波幅度
    variance: &[f32],        // 子载波方差
    _motion_energy: f32,     // 运动能量（预留）
) -> &[(i32, f32)]
```

**处理步骤**：
1. 验证输入长度（至少 4 个子载波）
2. 更新冷却计数器
3. 计算每区域相位梯度和方差
4. 保存相位值供下一帧使用
5. 执行基线校准（如未完成）
6. 检测入侵和方向
7. 检测区域转换
8. 返回事件数组

#### 3.2.2 区域指标计算

```rust
for z in 0..MAX_ZONES {
    let start = z * subs_per_zone;
    let end = if z == MAX_ZONES - 1 { n_sc } else { start + subs_per_zone };
    
    // 相位梯度：相邻子载波相位差的平均值
    let mut grad_sum = 0.0;
    if self.phase_init {
        for i in start..end {
            grad_sum += fabsf(phases[i] - self.prev_phases[i]);
        }
    }
    zone_grad[z] = grad_sum / count;
    
    // 方差均值
    let mut var_sum = 0.0;
    for i in start..end { var_sum += variance[i]; }
    zone_var[z] = var_sum / count;
}
```

#### 3.2.3 基线校准

```rust
if !self.calibrated {
    for z in 0..MAX_ZONES {
        self.cal_grad_sum[z] += zone_grad[z];
        self.cal_var_sum[z] += zone_var[z];
    }
    self.cal_count += 1;
    
    if self.cal_count >= BASELINE_FRAMES {
        for z in 0..MAX_ZONES {
            self.zones[z].baseline_grad = cal_grad_sum[z] / n;
            self.zones[z].baseline_var = (cal_var_sum[z] / n).max(0.001);
        }
        self.calibrated = true;
    }
    return &[];  // 校准期间无事件
}
```

#### 3.2.4 入侵检测

```rust
let grad_ratio = zone_grad[z] / self.zones[z].baseline_grad;
let var_ratio = zone_var[z] / self.zones[z].baseline_var;
let energy = grad_ratio * 0.6 + var_ratio * 0.4;

let is_breach = zone_grad[z] > BREACH_GRADIENT_THRESH
    && var_ratio > VARIANCE_RATIO_THRESH;

if is_breach {
    // 记录最活跃区域
    if energy > max_energy {
        max_energy = energy;
        most_disturbed_zone = z as i32;
    }
}
```

#### 3.2.5 方向检测（能量趋势分析）

```rust
fn energy_trend(&self) -> f32 {
    // 线性回归计算趋势斜率
    let n = HISTORY_LEN as f32;
    let mut sx = 0.0f32;
    let mut sy = 0.0f32;
    let mut sxy = 0.0f32;
    let mut sxx = 0.0f32;
    
    for k in 0..HISTORY_LEN {
        let idx = (self.hist_idx + k) % HISTORY_LEN;  // 时序读取
        let x = k as f32;
        let y = self.energy_history[idx];
        sx += x;
        sy += y;
        sxy += x * y;
        sxx += x * x;
    }
    
    let denom = n * sxx - sx * sx;
    if fabsf(denom) < 1e-6 { return 0.0; }
    (n * sxy - sx * sy) / denom
}
```

**方向判定**：
```rust
let trend = self.zones[z].energy_trend();
if trend > 0.05 {
    // 能量递增 = 接近
    self.approach_run[z] += 1;
} else if trend < -0.05 {
    // 能量递减 = 离开
    self.departure_run[z] += 1;
}

// 防抖确认后发送事件
if self.approach_run[z] >= DIRECTION_DEBOUNCE && is_breach {
    EVENTS[ne] = (EVENT_APPROACH_DETECTED, z as f32);
}
```

#### 3.2.6 区域转换检测

```rust
if most_disturbed_zone >= 0
    && self.last_active_zone >= 0
    && most_disturbed_zone != self.last_active_zone
{
    // 编码: from*10 + to
    let transition_code = self.last_active_zone as f32 * 10.0
        + most_disturbed_zone as f32;
    EVENTS[ne] = (EVENT_ZONE_TRANSITION, transition_code);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── sec_perimeter_breach.rs     # 本文件
├── lib.rs                      # 事件类型常量定义
└── vendor_common.rs            # 共享工具
```

### 4.2 关键代码片段

**数学函数导入**（行11-16）：
```rust
#[cfg(not(feature = "std"))]
use libm::{fabsf, sqrtf};
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
#[cfg(feature = "std")]
fn fabsf(x: f32) -> f32 { x.abs() }
```

**事件定义**（行34-37）：
```rust
pub const EVENT_PERIMETER_BREACH: i32 = 210;
pub const EVENT_APPROACH_DETECTED: i32 = 211;
pub const EVENT_DEPARTURE_DETECTED: i32 = 212;
pub const EVENT_ZONE_TRANSITION: i32 = 213;
```

**趋势计算**（行70-90）：
- 最小二乘法线性回归
- 8帧历史数据
- 返回斜率值（正=接近，负=离开）

**区域划分**（行161-164）：
```rust
let subs_per_zone = n_sc / MAX_ZONES;
if subs_per_zone < 1 { return &[]; }
```

### 4.3 测试覆盖
测试模块（行315-478）包含7个测试用例：
- `test_init`: 初始化状态验证
- `test_calibration_completes`: 校准完成测试
- `test_no_events_during_calibration`: 校准期间无事件
- `test_breach_detection`: 入侵检测验证
- `test_zone_transition`: 区域转换检测
- `test_approach_detection`: 接近检测验证
- `test_quiet_no_breach`: 安静环境不误报

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 条件 |
|------|------|------|
| libm::fabsf | 绝对值计算 | no_std |
| libm::sqrtf | 平方根（趋势计算）| no_std |

### 5.2 外部输入（Host API）
模块期望从 ESP32 主机接收 CSI 数据：
- `phases`: 子载波相位数组
- `amplitudes`: 子载波幅度数组
- `variance`: 子载波方差数组
- `motion_energy`: 运动能量（预留，当前未使用）

### 5.3 数学基础
- **相位梯度**: 反映子载波间相位变化率
- **线性回归**: 最小二乘法拟合能量趋势
- **阈值检测**: 基于统计显著性的异常检测

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 基线漂移
- **风险**: 环境变化（如家具移动）导致基线过时
- **影响**: 误报或漏报
- **现状**: 无自动重新校准机制

#### 6.1.2 区域边界效应
- **风险**: 人员位于区域边界时，可能同时在两个区域产生干扰
- **影响**: 区域转换事件可能不准确

#### 6.1.3 静态变量使用
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```
- **风险**: unsafe 代码块
- **缓解**: WASM 单线程环境

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 子载波 < 4 | 返回空数组（无法分区）|
| 子载波不是 4 的倍数 | 最后一个区域获得更多子载波 |
| 校准期间 | 无事件输出 |
| 多个区域同时入侵 | 报告能量最高的区域 |
| 方向趋势 ≈ 0 | 不判定方向 |

### 6.3 改进建议

#### 6.3.1 自适应基线
```rust
// 定期更新基线，适应环境变化
pub fn update_baseline(&mut self, alpha: f32) {
    for z in 0..MAX_ZONES {
        self.zones[z].baseline_grad = 
            alpha * new_grad + (1.0 - alpha) * self.zones[z].baseline_grad;
    }
}
```

#### 6.3.2 区域重叠处理
```rust
// 允许区域间有重叠，减少边界效应
const ZONE_OVERLAP: usize = 2;  // 每边界重叠 2 个子载波
```

#### 6.3.3 轨迹重建
```rust
// 维护区域访问序列，重建完整轨迹
pub fn get_trajectory(&self) -> Vec<ZoneVisit> { ... }
```

#### 6.3.4 置信度评分
```rust
// 为每个事件增加置信度值
pub struct DetectionEvent {
    event_type: i32,
    value: f32,
    confidence: f32,  // 0.0 - 1.0
}
```

#### 6.3.5 多尺度分析
```rust
// 不同时间尺度的趋势分析
const HISTORY_SHORT: usize = 4;   // 快速方向变化
const HISTORY_MEDIUM: usize = 8;  // 当前
const HISTORY_LONG: usize = 16;   // 长期趋势
```

### 6.4 性能特征
- **时间复杂度**: O(MAX_SC) = O(32) 每帧
- **空间复杂度**: 
  - 区域状态: 4 × ~50B = 200B
  - 相位历史: 32 × 4B = 128B
  - 总计: < 500B
- **校准延迟**: 5秒
- **预算符合性**: S (<5ms)，符合要求

---

## 7. 相关文档与参考

- **ADR-041**: Category 2 Security 模块规范
- **lib.rs**: 事件类型常量（PERIMETER_BREACH = 210 等）
- **sec_loitering.rs**: 相关安全模块（徘徊检测）
- **sec_panic_motion.rs**: 相关安全模块（恐慌运动检测）
- **CSI 信号处理**: 相位梯度分析理论基础
- **线性回归**: 最小二乘法趋势分析
