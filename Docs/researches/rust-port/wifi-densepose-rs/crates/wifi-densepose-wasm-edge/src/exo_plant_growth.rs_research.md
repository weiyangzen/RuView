# exo_plant_growth.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_plant_growth.rs`
- **大小**: 18,311 bytes
- **所属模块**: WiFi-DensePose WASM Edge (Exotic/Research 类别)
- **ADR 参考**: ADR-041
- **事件 ID 范围**: 640-643

---

## 一、场景与职责

### 1.1 功能定位
`exo_plant_growth` 是一个**植物生长与叶片运动检测器**，通过分析 WiFi CSI 的微小长期变化来监测植物状态。这是 WiFi 感知领域的前沿应用，利用植物引起的射频信号微小扰动来推断：
- 植物生长速率 (Growth Rate)
- 昼夜节律相位 (Circadian Phase)
- 植物萎蔫检测 (Wilting Detection)
- 浇水事件检测 (Watering Event)

### 1.2 核心应用场景
- **智能农业**: 远程监测作物生长状态，无需专用传感器
- **室内植物护理**: 自动提醒浇水或检测植物健康问题
- **植物学研究**: 非侵入式监测植物生理节律
- **智慧温室**: 集成灌溉系统实现自动化管理

### 1.3 设计原理
植物对 WiFi 信号的影响机制：
- **生长**: 新叶片增加射频能量吸收，导致幅度缓慢下降 (~0.01 dB/小时)
- **昼夜节律**: 叶片折叠/展开引起相位周期性变化 (nyctinastic movement)
- **萎蔫**: 失水导致叶片下垂，幅度增加且相位方差降低
- **浇水**: 水分增加吸收，幅度突然下降后恢复

关键约束：**仅在房间无人时检测** (`presence == 0`)，以隔离植物尺度扰动与人类运动。

---

## 二、功能点目的

### 2.1 主要功能点

| 功能点 | 目的 | 输出事件 | 事件 ID |
|--------|------|----------|---------|
| 生长速率 | 检测幅度基线的缓慢漂移 | GROWTH_RATE | 640 |
| 昼夜相位 | 检测相位的 24 小时周期性振荡 | CIRCADIAN_PHASE | 641 |
| 萎蔫检测 | 识别植物失水状态 | WILT_DETECTED | 642 |
| 浇水事件 | 检测浇水导致的幅度突变 | WATERING_EVENT | 643 |

### 2.2 事件定义
```rust
pub const EVENT_GROWTH_RATE: i32 = 640;        // 幅度漂移率 (dB/小时等效)
pub const EVENT_CIRCADIAN_PHASE: i32 = 641;    // 昼夜振荡幅度 [0, 1]
pub const EVENT_WILT_DETECTED: i32 = 642;      // 萎蔫检测 (1.0)
pub const EVENT_WATERING_EVENT: i32 = 643;     // 浇水事件 (1.0)
```

---

## 三、具体技术实现

### 3.1 核心数据结构

```rust
pub struct PlantGrowthDetector {
    // 每子载波组 (8组) 的 EWMA
    amp_baseline: [Ema; N_GROUPS],      // 慢速幅度基线 (α=0.0001)
    amp_short: [Ema; N_GROUPS],         // 快速幅度 (α=0.01)
    phase_baseline: [Ema; N_GROUPS],    // 慢速相位基线
    phase_var_ema: [Ema; N_GROUPS],     // 快速相位方差
    
    // 昼夜检测窗口
    phase_window: [[f32; DIURNAL_WINDOW]; N_GROUPS],  // 50 点滚动窗口
    phase_window_idx: usize,
    phase_window_fill: usize,
    
    // 漂移计算
    prev_baseline_amp: [f32; N_GROUPS],
    baseline_initialized: bool,
    
    // 计数器
    empty_frames: u32,          // 空房间帧数
    frame_count: u32,           // 总帧数
    drift_interval_count: u32,  // 漂移计算间隔计数
}
```

### 3.2 关键常量定义

```rust
const N_GROUPS: usize = 8;               // 子载波组数
const MAX_SC: usize = 32;                // 最大子载波数

// EWMA 参数
const BASELINE_ALPHA: f32 = 0.0001;      // 极慢适应 (半衰期 ~175秒)
const SHORT_ALPHA: f32 = 0.01;           // 快速跟踪

// 检测阈值
const MIN_EMPTY_FRAMES: u32 = 200;       // 最小校准帧数 (10s @ 20Hz)
const GROWTH_THRESHOLD: f32 = 0.005;     // 生长检测阈值
const WATERING_DROP_THRESHOLD: f32 = 0.15;  // 浇水幅度下降阈值
const WILT_RISE_THRESHOLD: f32 = 0.10;   // 萎蔫幅度上升阈值
const WILT_VARIANCE_FACTOR: f32 = 0.5;   // 萎蔫方差下降因子

// 昼夜检测
const DIURNAL_WINDOW: usize = 50;        // 2.5 秒窗口 @ 20Hz
const CIRCADIAN_MIN_MAGNITUDE: f32 = 0.01;  // 最小振荡幅度
```

### 3.3 处理流程

#### Step 1: 空房间检查
```rust
if presence != 0 {
    return &[];  // 有人时不积累数据
}
self.empty_frames += 1;
```

#### Step 2: 子载波分组平均
```rust
let n_sc = min(amplitudes.len(), MAX_SC);
let subs_per = n_sc / N_GROUPS;  // 每组 4 个子载波

for g in 0..N_GROUPS {
    let start = g * subs_per;
    let end = if g == N_GROUPS - 1 { n_sc } else { start + subs_per };
    group_amp[g] = mean(&amplitudes[start..end]);
    group_phase[g] = mean(&phases[start..end]);
    group_var[g] = mean(&variance[start..end]);
}
```

#### Step 3: EWMA 更新
```rust
for g in 0..N_GROUPS {
    self.amp_baseline[g].update(group_amp[g]);
    self.amp_short[g].update(group_amp[g]);
    self.phase_baseline[g].update(group_phase[g]);
    self.phase_var_ema[g].update(group_var[g]);
    
    // 记录相位基线到滚动窗口
    self.phase_window[g][self.phase_window_idx] = self.phase_baseline[g].value;
}
self.phase_window_idx = (self.phase_window_idx + 1) % DIURNAL_WINDOW;
```

#### Step 4: 校准检查
```rust
if self.empty_frames < MIN_EMPTY_FRAMES {
    return &[];
}
if !self.baseline_initialized {
    for g in 0..N_GROUPS {
        self.prev_baseline_amp[g] = self.amp_baseline[g].value;
    }
    self.baseline_initialized = true;
    return &[];
}
```

#### Step 5: 生长速率检测 (每 100 帧 = 5 秒)
```rust
if self.drift_interval_count >= 100 {
    let mut total_drift = 0.0f32;
    for g in 0..N_GROUPS {
        let drift = self.amp_baseline[g].value - self.prev_baseline_amp[g];
        total_drift += drift;
        self.prev_baseline_amp[g] = self.amp_baseline[g].value;
    }
    let avg_drift = total_drift / N_GROUPS as f32;
    
    if fabsf(avg_drift) > GROWTH_THRESHOLD {
        EVENTS[n_ev++] = (EVENT_GROWTH_RATE, avg_drift);
    }
}
```

#### Step 6: 昼夜相位检测
```rust
if self.phase_window_fill >= DIURNAL_WINDOW {
    let mut total_osc = 0.0f32;
    for g in 0..N_GROUPS {
        let mut min_v = f32::MAX;
        let mut max_v = f32::MIN;
        for i in 0..DIURNAL_WINDOW {
            let v = self.phase_window[g][i];
            if v < min_v { min_v = v; }
            if v > max_v { max_v = v; }
        }
        total_osc += max_v - min_v;  // 峰谷差
    }
    let avg_osc = total_osc / N_GROUPS as f32;
    if avg_osc > CIRCADIAN_MIN_MAGNITUDE {
        let normalized = min(avg_osc, 1.0);
        EVENTS[n_ev++] = (EVENT_CIRCADIAN_PHASE, normalized);
    }
}
```

#### Step 7: 萎蔫检测
```rust
let mut amp_rise_count = 0u8;
let mut var_drop_count = 0u8;

for g in 0..N_GROUPS {
    // 短期幅度高于基线 (失水导致反射增加)
    let rise = self.amp_short[g].value - self.amp_baseline[g].value;
    if rise > WILT_RISE_THRESHOLD {
        amp_rise_count += 1;
    }
    
    // 相位方差显著下降 (叶片下垂减少运动)
    if self.phase_var_ema[g].value < self.amp_baseline[g].value * WILT_VARIANCE_FACTOR
        && self.phase_var_ema[g].value < 0.1 {
        var_drop_count += 1;
    }
}

// 多数组同意才触发
if amp_rise_count >= (N_GROUPS / 2) as u8 && var_drop_count >= 2 {
    EVENTS[n_ev++] = (EVENT_WILT_DETECTED, 1.0);
}
```

#### Step 8: 浇水事件检测
```rust
let mut drop_count = 0u8;
for g in 0..N_GROUPS {
    // 短期幅度显著低于基线 (水分增加吸收)
    let drop = self.amp_baseline[g].value - self.amp_short[g].value;
    if drop > WATERING_DROP_THRESHOLD {
        drop_count += 1;
    }
}
if drop_count >= (N_GROUPS / 2) as u8 {
    EVENTS[n_ev++] = (EVENT_WATERING_EVENT, 1.0);
}
```

### 3.4 EWMA 时间常数分析

| EWMA 类型 | Alpha | 半衰期 (帧) | 半衰期 (时间 @ 20Hz) | 用途 |
|-----------|-------|-------------|----------------------|------|
| BASELINE | 0.0001 | ~6931 | ~346 秒 (~5.8 分钟) | 长期基线 |
| SHORT | 0.01 | ~69 | ~3.5 秒 | 短期跟踪 |

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| Ema | `vendor_common.rs` | 多时间尺度平滑 |
| libm::fabsf | 外部 crate | 绝对值计算 |

### 4.2 代码调用图
```
process_frame(amplitudes, phases, variance, presence)
├── 空房间检查 (presence == 0)
├── 子载波分组 (8 组)
├── EWMA 更新 (4 组 × 8)
├── 相位窗口更新
├── 校准检查 (200 帧)
├── 生长检测 (每 100 帧)
├── 昼夜检测 (窗口满 50)
├── 萎蔫检测 (阈值比较)
├── 浇水检测 (阈值比较)
└── 事件发射 (0-4 个事件)
```

### 4.3 关键函数清单

| 函数 | 行号 | 复杂度 | 说明 |
|------|------|--------|------|
| `new()` | 125 | O(1) | const 构造函数，初始化 32 个 EMA |
| `process_frame()` | 170 | O(N_GROUPS × DIURNAL_WINDOW) | 主处理流程 |
| `empty_frames()` | 347 | O(1) | 查询空房间帧数 |
| `is_calibrated()` | 357 | O(1) | 检查校准状态 |
| `reset()` | 362 | O(1) | 状态重置 |

---

## 五、依赖与外部交互

### 5.1 外部依赖
```toml
[dependencies]
libm = "0.2"  # fabsf 函数
```

### 5.2 与 vendor_common 的交互
大量使用 Ema 结构：
```rust
// 32 个 EMA 实例 (4 类型 × 8 组)
amp_baseline: [Ema::new(BASELINE_ALPHA); 8],
amp_short: [Ema::new(SHORT_ALPHA); 8],
phase_baseline: [Ema::new(BASELINE_ALPHA); 8],
phase_var_ema: [Ema::new(SHORT_ALPHA); 8],
```

### 5.3 宿主环境交互
输入参数：
- `amplitudes`: 每子载波幅度值 (最多 32 个)
- `phases`: 每子载波相位值
- `variance`: 每子载波方差值
- `presence`: 房间占用状态 (0=空，>0=有人)

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 风险 1: 极慢基线适应
```rust
const BASELINE_ALPHA: f32 = 0.0001;  // 半衰期 ~6 分钟
```
- **问题**: 基线适应极慢，环境变化时校准困难
- **影响**: 温度/湿度变化可能导致误检
- **缓解**: 考虑环境补偿或自适应 alpha

#### 风险 2: 有人时完全停止检测
```rust
if presence != 0 { return &[]; }
```
- **问题**: 无法检测有人时的植物状态
- **影响**: 家庭环境适用性受限
- **缓解**: 可添加"有人模式"使用更保守的阈值

#### 风险 3: 昼夜检测窗口过短
```rust
const DIURNAL_WINDOW: usize = 50;  // 仅 2.5 秒
```
- **问题**: 2.5 秒窗口无法捕捉真正的 24 小时周期
- **影响**: "昼夜"命名具有误导性，实际检测的是短期相位波动
- **缓解**: 应扩展至数小时窗口，或使用频域分析

#### 风险 4: 静态事件缓冲区
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```
- **问题**: mutable static 线程安全问题
- **影响**: 单线程 WASM 可接受

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| presence != 0 | 立即返回空事件 |
| n_sc < N_GROUPS (8) | 返回空事件 |
| empty_frames < 200 | 返回空事件 |
| !baseline_initialized | 初始化基线后返回 |
| 稳定信号 | 不触发任何事件 |

### 6.3 性能特征
- **时间复杂度**: O(N_GROUPS × DIURNAL_WINDOW) = 8 × 50 = 400 操作/帧
- **空间复杂度**:
  - 4 × 8 = 32 个 EMA: ~256 bytes
  - phase_window: 8 × 50 × 4 = 1600 bytes
  - 其他字段: ~100 bytes
  - 总计: ~2KB
- **预算等级**: L (light, < 2ms)

### 6.4 改进建议

#### 建议 1: 真正的 24 小时周期检测
```rust
// 使用小时级缓冲区检测真正的昼夜节律
const HOUR_WINDOW: usize = 72000;  // 1 小时 @ 20Hz
const DAY_HISTORY: usize = 24;     // 24 小时历史

pub fn detect_true_circadian(&mut self) -> Option<f32> {
    // 计算 24 小时相关系数
    // 检测峰值时间是否对应昼夜周期
}
```

#### 建议 2: 多时间尺度生长模型
```rust
pub enum GrowthTimescale {
    Hourly,    // 短期波动
    Daily,     // 日生长
    Weekly,    // 周趋势
}

pub fn get_growth_rate(&self, scale: GrowthTimescale) -> f32 {
    match scale { ... }
}
```

#### 建议 3: 有人模式 (保守检测)
```rust
pub fn process_frame_with_presence(&mut self, ...) -> &[(i32, f32)] {
    // 使用更高的阈值，仅检测剧烈变化 (如浇水)
    const WATERING_DROP_PRESENCE: f32 = 0.25;  // 更严格
    ...
}
```

#### 建议 4: 环境补偿
```rust
pub fn compensate_environment(&mut self, temperature: f32, humidity: f32) {
    // 根据温湿度调整基线预期
    let expected_drift = self.environment_model.predict(temperature, humidity);
    self.amp_baseline.adjust_for_environment(expected_drift);
}
```

#### 建议 5: 机器学习分类器
```rust
// 使用预训练模型替代阈值
pub fn detect_with_model(&mut self, features: &[f32]) -> PlantState {
    self.classifier.predict(features)  // 生长/萎蔫/正常/浇水
}
```

### 6.5 测试覆盖分析

现有测试覆盖：
- ✅ const 构造函数
- ✅ 有人时阻止数据积累
- ✅ 不足子载波处理
- ✅ 空房间帧数统计
- ✅ 校准过程
- ✅ 稳定信号无事件
- ✅ 浇水事件检测
- ✅ reset 功能

缺失测试：
- ❌ 生长速率检测 (需要长时间模拟)
- ❌ 昼夜相位检测 (需要振荡输入)
- ❌ 萎蔫检测 (需要特定模式)
- ❌ 多组不一致场景
- ❌ 环境变化鲁棒性

---

## 七、总结

`exo_plant_growth` 是 WiFi 感知领域的前沿探索，尝试从射频信号中提取植物生理信息。其核心创新：

1. **多时间尺度分析**: 快慢 EWMA 分离长期趋势与短期事件
2. **多特征融合**: 幅度、相位、方差联合判断
3. **非侵入式**: 无需专用传感器，利用现有 WiFi 基础设施
4. **边缘计算**: 完全在设备端运行，保护隐私

主要限制在于"昼夜"检测的实际时间窗口与命名不符，以及有人时完全停止检测的设计。这些是产品化前需要解决的关键问题。
