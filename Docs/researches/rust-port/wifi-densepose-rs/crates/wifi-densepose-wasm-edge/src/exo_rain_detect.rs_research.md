# exo_rain_detect.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_rain_detect.rs`
- **大小**: 15,427 bytes
- **所属模块**: WiFi-DensePose WASM Edge (Exotic/Research 类别)
- **ADR 参考**: ADR-041
- **事件 ID 范围**: 660-662

---

## 一、场景与职责

### 1.1 功能定位
`exo_rain_detect` 是一个**降雨检测器**，通过分析 WiFi CSI 的宽带相位扰动来检测降雨事件。雨滴撞击建筑物表面（屋顶、窗户、墙壁）产生的宽带脉冲振动会调制 CSI 相位，该模块通过识别这些特征性扰动实现：
- 降雨开始检测 (Rain Onset)
- 降雨强度分级 (Light/Moderate/Heavy)
- 降雨停止检测 (Rain Cessation)

### 1.2 核心应用场景
- **智能建筑**: 自动关闭窗户、调整 HVAC 系统
- **农业监测**: 辅助灌溉决策
- **气象研究**: 低成本降雨传感器网络
- **保险科技**: 验证降雨事件用于理赔

### 1.3 设计原理
降雨 CSI 特征与人类运动的区别：

| 特征 | 降雨 | 人类运动 |
|------|------|----------|
| 频谱特性 | 宽带 (所有子载波均匀影响) | 窄带 (空间选择性) |
| 时间特性 | 泊松分布脉冲 | 准周期性 |
| 空间特性 | 小幅度、无相干相位偏移 | 大幅度、相干相位变化 |

检测策略：要求房间无人 (`presence == 0`)，检测宽带方差升高。

---

## 二、功能点目的

### 2.1 主要功能点

| 功能点 | 目的 | 输出事件 | 事件 ID |
|--------|------|----------|---------|
| 降雨开始 | 检测从安静到降雨的转换 | RAIN_ONSET | 660 |
| 降雨强度 | 分级振动能量 (轻/中/重) | RAIN_INTENSITY | 661 |
| 降雨停止 | 检测从降雨到安静的转换 | RAIN_CESSATION | 662 |

### 2.2 事件定义
```rust
pub const EVENT_RAIN_ONSET: i32 = 660;      // 降雨开始 (1.0)
pub const EVENT_RAIN_INTENSITY: i32 = 661;  // 强度级别 (1=轻, 2=中, 3=重)
pub const EVENT_RAIN_CESSATION: i32 = 662;  // 降雨停止 (1.0)
```

### 2.3 强度分级枚举
```rust
#[repr(u8)]
pub enum RainIntensity {
    None = 0,
    Light = 1,      // energy < 0.3
    Moderate = 2,   // 0.3 <= energy < 0.7
    Heavy = 3,      // energy >= 0.7
}
```

---

## 三、具体技术实现

### 3.1 核心数据结构

```rust
pub struct RainDetector {
    baseline_var: [Ema; N_GROUPS],   // 慢速方差基线 (α=0.0005)
    short_var: [Ema; N_GROUPS],      // 快速方差 (α=0.05)
    energy_ema: Ema,                 // 能量平滑 (α=0.03)
    raining: bool,                   // 当前降雨状态
    intensity: RainIntensity,        // 当前强度级别
    rain_frames: u32,                // 连续降雨帧计数
    quiet_frames: u32,               // 连续安静帧计数
    empty_frames: u32,               // 空房间帧计数
    frame_count: u32,                // 总帧数
}
```

### 3.2 关键常量定义

```rust
const N_GROUPS: usize = 8;           // 子载波组数
const MAX_SC: usize = 32;            // 最大子载波数

// EWMA 参数
const BASELINE_ALPHA: f32 = 0.0005;  // 基线适应 (极慢)
const SHORT_ALPHA: f32 = 0.05;       // 短期方差 (快)
const ENERGY_ALPHA: f32 = 0.03;      // 能量平滑

// 检测阈值
const VARIANCE_RATIO_THRESHOLD: f32 = 2.5;  // 方差比阈值
const MIN_GROUP_FRACTION: f32 = 0.75;       // 最小宽带组比例 (6/8)
const ONSET_FRAMES: u32 = 10;        // 开始确认帧数 (0.5s)
const CESSATION_FRAMES: u32 = 20;    // 停止确认帧数 (1.0s)

// 强度阈值
const INTENSITY_LIGHT_MAX: f32 = 0.3;
const INTENSITY_MODERATE_MAX: f32 = 0.7;

// 最小数据量
const MIN_EMPTY_FRAMES: u32 = 40;    // 2秒 @ 20Hz
```

### 3.3 处理流程

#### Step 1: 空房间检查
```rust
if presence != 0 {
    return &[];  // 有人时不检测
}
self.empty_frames += 1;
```

#### Step 2: 子载波分组方差计算
```rust
let n_sc = min(phases.len(), MAX_SC);
let subs_per = n_sc / N_GROUPS;

let mut group_var = [0.0f32; N_GROUPS];
for g in 0..N_GROUPS {
    let start = g * subs_per;
    let end = if g == N_GROUPS - 1 { n_sc } else { start + subs_per };
    group_var[g] = mean(&variance[start..end]);
}
```

#### Step 3: EWMA 更新与方差比较
```rust
let mut elevated_count = 0u32;
let mut total_energy = 0.0f32;

for g in 0..N_GROUPS {
    self.baseline_var[g].update(group_var[g]);
    self.short_var[g].update(group_var[g]);
    
    let baseline = self.baseline_var[g].value;
    let short = self.short_var[g].value;
    
    // 检查方差是否显著升高
    if baseline > 1e-10 && short > baseline * VARIANCE_RATIO_THRESHOLD {
        elevated_count += 1;
    }
    
    // 计算超额能量
    if baseline > 1e-10 {
        let excess = if short > baseline {
            (short - baseline) / baseline
        } else { 0.0 };
        total_energy += excess;
    }
}

// 归一化能量
let avg_energy = total_energy / N_GROUPS as f32;
let norm_energy = min(avg_energy, 1.0);
self.energy_ema.update(norm_energy);
```

#### Step 4: 宽带检测判定
```rust
let fraction = elevated_count as f32 / N_GROUPS as f32;
let broadband = fraction >= MIN_GROUP_FRACTION;  // 至少 6/8 组
```

#### Step 5: 状态机更新 (带滞后)
```rust
if broadband {
    self.rain_frames += 1;
    self.quiet_frames = 0;
} else {
    self.quiet_frames += 1;
    self.rain_frames = 0;
}
```

#### Step 6: 事件触发
```rust
let was_raining = self.raining;

// 降雨开始
if !self.raining && self.rain_frames >= ONSET_FRAMES {
    self.raining = true;
    EVENTS[n_ev++] = (EVENT_RAIN_ONSET, 1.0);
}

// 降雨停止
if was_raining && self.quiet_frames >= CESSATION_FRAMES {
    self.raining = false;
    self.intensity = RainIntensity::None;
    EVENTS[n_ev++] = (EVENT_RAIN_CESSATION, 1.0);
}
```

#### Step 7: 强度分级
```rust
if self.raining {
    let energy = self.energy_ema.value;
    self.intensity = if energy < INTENSITY_LIGHT_MAX {
        RainIntensity::Light
    } else if energy < INTENSITY_MODERATE_MAX {
        RainIntensity::Moderate
    } else {
        RainIntensity::Heavy
    };
    EVENTS[n_ev++] = (EVENT_RAIN_INTENSITY, self.intensity as u8 as f32);
}
```

### 3.4 状态机图示

```
        ┌─────────────┐
        │   QUIET     │
        │  (raining   │
        │   = false)  │
        └──────┬──────┘
               │ broadband && rain_frames >= 10
               ▼
        ┌─────────────┐
        │   ONSET     │─── emit RAIN_ONSET
        │  (raining   │
        │   = true)   │
        └──────┬──────┘
               │ !broadband && quiet_frames >= 20
               ▼
        ┌─────────────┐
        │  CESSATION  │─── emit RAIN_CESSATION
        │  (raining   │
        │   = false)  │
        └─────────────┘
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| Ema | `vendor_common.rs` | 方差基线平滑 |
| RainIntensity | 本模块 | 强度分级枚举 |

### 4.2 代码调用图
```
process_frame(phases, variance, amplitudes, presence)
├── 空房间检查
├── 子载波分组 (8 组)
├── EWMA 更新 (baseline + short)
├── 方差升高计数
├── 能量计算与平滑
├── 宽带判定 (>= 75% 组)
├── 状态机更新
├── 开始/停止检测 (带滞后)
├── 强度分级 (如果 raining)
└── 事件发射 (0-2 个事件)
```

### 4.3 关键函数清单

| 函数 | 行号 | 复杂度 | 说明 |
|------|------|--------|------|
| `new()` | 123 | O(1) | const 构造函数 |
| `process_frame()` | 155 | O(N_GROUPS) | 主处理流程 |
| `is_raining()` | 290 | O(1) | 状态查询 |
| `intensity()` | 295 | O(1) | 强度查询 |
| `energy()` | 300 | O(1) | 能量查询 |
| `reset()` | 315 | O(1) | 状态重置 |

---

## 五、依赖与外部交互

### 5.1 外部依赖
无额外外部依赖，仅使用 `vendor_common::Ema`。

### 5.2 与 vendor_common 的交互
```rust
// 16 个 EMA 实例
baseline_var: [Ema::new(BASELINE_ALPHA); 8],
short_var: [Ema::new(SHORT_ALPHA); 8],
energy_ema: Ema::new(ENERGY_ALPHA),
```

### 5.3 宿主环境交互
输入参数：
- `phases`: 每子载波相位值 (用于长度检查)
- `variance`: 每子载波方差值 (核心输入)
- `amplitudes`: 每子载波幅度值 (用于长度检查)
- `presence`: 房间占用状态

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 风险 1: 宽带假设的局限性
```rust
const MIN_GROUP_FRACTION: f32 = 0.75;  // 6/8 组
```
- **问题**: 要求 75% 子载波组同时升高，可能漏检局部降雨
- **影响**: 小雨或远离窗户的降雨可能检测不到
- **缓解**: 可降低阈值或添加局部检测模式

#### 风险 2: 基线适应过慢
```rust
const BASELINE_ALPHA: f32 = 0.0005;  // 半衰期 ~23 分钟
```
- **问题**: 环境噪声缓慢变化时，基线跟不上
- **影响**: 可能产生持续误检
- **缓解**: 添加基线重置机制或自适应 alpha

#### 风险 3: 无法区分其他振动源
- **问题**: 施工、交通、空调等也可能产生宽带振动
- **影响**: 假阳性
- **缓解**: 添加频谱特征分析或机器学习分类器

#### 风险 4: 静态事件缓冲区
```rust
static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];
```
- **问题**: mutable static 的线程安全问题
- **影响**: 单线程 WASM 可接受

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| presence != 0 | 立即返回空事件 |
| n_sc < N_GROUPS (8) | 返回空事件 |
| empty_frames < 40 | 返回空事件 |
| fraction < 0.75 | 视为非降雨 |
| 能量 > 1.0 | 截断到 1.0 |

### 6.3 性能特征
- **时间复杂度**: O(N_GROUPS) = 8 操作/帧
- **空间复杂度**: ~400 bytes
- **预算等级**: L (light, < 2ms)
- **实际估算**: < 0.1ms

### 6.4 改进建议

#### 建议 1: 频谱特征分析
```rust
pub fn analyze_spectral_signature(&mut self, spectrum: &[f32]) -> VibrationType {
    // 区分降雨、交通、施工等
    match classify(spectrum) {
        Rain => RainIntensity::Light,
        Traffic => VibrationType::Traffic,
        Construction => VibrationType::Construction,
        _ => VibrationType::Unknown,
    }
}
```

#### 建议 2: 自适应阈值
```rust
pub fn adapt_threshold(&mut self) {
    // 根据历史数据调整 VARIANCE_RATIO_THRESHOLD
    let noise_floor = self.baseline_history.percentile(95);
    self.adaptive_threshold = noise_floor * 2.0;
}
```

#### 建议 3: 多房间关联
```rust
pub fn correlate_with_neighbors(&mut self, neighbor_states: &[RainState]) {
    // 如果邻居都检测降雨，提高置信度
    let confidence = neighbor_states.iter().filter(|s| s.raining).count();
    if confidence >= 2 { self.confidence_boost(); }
}
```

#### 建议 4: 降雨量估计
```rust
pub fn estimate_rainfall_mm(&self) -> f32 {
    // 基于能量和持续时间估算降雨量
    self.energy_ema.value * self.rain_duration.as_secs_f32() * CALIBRATION_FACTOR
}
```

#### 建议 5: 天气 API 融合
```rust
pub fn fuse_with_forecast(&mut self, forecast: &WeatherForecast) {
    // 如果预报无雨但检测到，标记为异常
    // 如果预报有雨但未检测到，降低阈值
}
```

### 6.5 测试覆盖分析

现有测试覆盖：
- ✅ const 构造函数
- ✅ 有人时阻止检测
- ✅ 安静房间无降雨
- ✅ 宽带方差触发降雨
- ✅ 降雨停止检测
- ✅ 强度级别枚举
- ✅ 不足子载波处理
- ✅ reset 功能

缺失测试：
- ❌ 边界阈值 (2.5 倍方差比)
- ❌ 滞后行为 (10/20 帧)
- ❌ 强度分级边界 (0.3, 0.7)
- ❌ 基线适应过程
- ❌ 与其他振动源区分

---

## 七、总结

`exo_rain_detect` 是一个实用的环境感知模块，展示了 WiFi CSI 在非传统应用中的潜力。其核心优势：

1. **算法简洁**: 基于方差比和滞后状态机，易于理解和调试
2. **计算高效**: O(8) 复杂度，几乎零开销
3. **鲁棒设计**: 75% 宽带要求减少误检
4. **分级输出**: 提供轻/中/重三级强度

主要限制在于无法区分降雨与其他宽带振动源，以及固定阈值可能不适应所有环境。频谱特征分析或机器学习增强是主要改进方向。
