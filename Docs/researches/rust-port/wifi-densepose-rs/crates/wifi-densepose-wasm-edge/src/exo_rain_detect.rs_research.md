# exo_rain_detect.rs 研究文档

## 场景与职责

本模块实现**降雨检测器**，从WiFi CSI微扰动中检测降雨事件及其强度。作为 ADR-041 规范下的"异域/研究"类别模块（事件 ID 660-662），它利用雨滴撞击建筑物表面（屋顶、窗户、墙壁）产生的宽带脉冲振动特征，这些振动通过建筑结构传播并调制CSI相位，从而实现在室内无接触检测室外降雨。

### 核心应用场景
- **智能建筑自动化**：根据降雨自动关闭窗户、调整HVAC
- **农业气象监测**：为温室提供降雨预警
- **能源管理**：预测太阳能发电下降
- **安全系统**：降雨期间调整室外传感器灵敏度

---

## 功能点目的

### 1. 降雨检测（Rain Onset/Cessation）
- **目的**：检测降雨开始和结束事件
- **原理**：雨滴产生宽带、随机定时的CSI相位扰动
- **区分特征**：
  - **宽带性**：影响所有子载波（vs 人体运动的空间选择性）
  - **随机性**：泊松分布的脉冲到达（vs 人体运动的准周期性）
  - **小幅度**：缺乏人体运动的大尺度相干相移
- **方法**：
  - 要求房间无人（`presence == 0`）
  - 检测宽带相位方差升高（多数子载波组同时升高）
  - 使用滞后避免抖动（10帧确认降雨，20帧确认停止）

### 2. 降雨强度分类
- **目的**：区分小雨、中雨、大雨
- **方法**：
  - 计算聚合振动能量（各组方差超出基线的总和）
  - EMA平滑能量值
  - 阈值分类：
    - Light（轻雨）：energy < 0.3
    - Moderate（中雨）：0.3 ≤ energy < 0.7
    - Heavy（大雨）：energy ≥ 0.7

### 3. 状态机管理
- **目的**：稳定跟踪降雨状态，避免频繁切换
- **实现**：
  - 非降雨→降雨：需连续10帧宽带方差升高
  - 降雨→非降雨：需连续20帧安静
  - 状态持久化直到满足切换条件

---

## 具体技术实现

### 关键数据结构

```rust
#[repr(u8)]
pub enum RainIntensity {
    None = 0,
    Light = 1,
    Moderate = 2,
    Heavy = 3,
}

pub struct RainDetector {
    baseline_var: [Ema; N_GROUPS],    // 慢速基线方差（alpha=0.0005）
    short_var: [Ema; N_GROUPS],       // 快速方差跟踪（alpha=0.05）
    energy_ema: Ema,                  // 聚合能量EMA（alpha=0.03）
    raining: bool,                    // 当前降雨状态
    intensity: RainIntensity,         // 当前强度等级
    rain_frames: u32,                 // 连续降雨帧计数
    quiet_frames: u32,                // 连续安静帧计数
    empty_frames: u32,                // 空房间帧计数
    frame_count: u32,                 // 总帧计数
}
```

### 核心算法流程

#### 1. 房间占用检查 [line 167-170]
```rust
// 仅在人不在房间时检测
if presence != 0 {
    return &[];
}
```

#### 2. 子载波分组方差计算 [line 181-197]
```rust
let n_sc = min(phases.len(), MAX_SC);  // 最多32个子载波
let subs_per = n_sc / N_GROUPS;        // 每组子载波数

for g in 0..N_GROUPS {
    let start = g * subs_per;
    let end = if g == N_GROUPS - 1 { n_sc } else { start + subs_per };
    group_var[g] = mean(variance[start..end]);
}
```

#### 3. 基线与短期方差更新 [line 199-223]
```rust
let mut elevated_count = 0u32;
let mut total_energy = 0.0f32;

for g in 0..N_GROUPS {
    self.baseline_var[g].update(group_var[g]);
    self.short_var[g].update(group_var[g]);
    
    let baseline = self.baseline_var[g].value;
    let short = self.short_var[g].value;
    
    // 检查该组方差是否升高
    if baseline > 1e-10 && short > baseline * VARIANCE_RATIO_THRESHOLD {
        elevated_count += 1;
    }
    
    // 累积超出基线的能量
    if baseline > 1e-10 {
        let excess = if short > baseline {
            (short - baseline) / baseline
        } else { 0.0 };
        total_energy += excess;
    }
}

// 归一化并平滑能量
let avg_energy = total_energy / N_GROUPS as f32;
let norm_energy = min(avg_energy, 1.0);
self.energy_ema.update(norm_energy);
```

#### 4. 宽带检测判定 [line 235-237]
```rust
// 检查是否多数组方差升高（≥75% = 6/8）
let fraction = elevated_count as f32 / N_GROUPS as f32;
let broadband = fraction >= MIN_GROUP_FRACTION;
```

#### 5. 状态机更新 [line 239-267]
```rust
// 更新计数器
if broadband {
    self.rain_frames += 1;
    self.quiet_frames = 0;
} else {
    self.quiet_frames += 1;
    self.rain_frames = 0;
}

let was_raining = self.raining;

// 降雨开始检测
if !self.raining && self.rain_frames >= ONSET_FRAMES {
    self.raining = true;
    emit(EVENT_RAIN_ONSET, 1.0);
}

// 降雨结束检测
if was_raining && self.quiet_frames >= CESSATION_FRAMES {
    self.raining = false;
    self.intensity = RainIntensity::None;
    emit(EVENT_RAIN_CESSATION, 1.0);
}
```

#### 6. 强度分类 [line 269-284]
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
    emit(EVENT_RAIN_INTENSITY, self.intensity as u8 as f32);
}
```

### 事件输出

| 事件ID | 名称 | 值范围 | 说明 |
|--------|------|--------|------|
| 660 | RAIN_ONSET | 0或1 | 降雨开始事件 |
| 661 | RAIN_INTENSITY | 1-3 | 1=小雨, 2=中雨, 3=大雨 |
| 662 | RAIN_CESSATION | 0或1 | 降雨结束事件 |

---

## 关键代码路径与文件引用

### 文件内关键路径

```
process_frame() [line 155]
├── 占用检查 [line 167-170]
├── 子载波分组 [line 181-197]
├── 方差更新与检测 [line 199-223]
├── 宽带判定 [line 235-237]
├── 状态机更新 [line 239-267]
├── 强度分类 [line 269-284]
└── 事件返回 [line 286]

is_raining() [line 290]            // 降雨状态查询
intensity() [line 295]             // 强度查询
energy() [line 300]                // 能量值查询
frame_count() [line 305]           // 帧数查询
empty_frames() [line 310]          // 空房间帧数查询
reset() [line 315]                 // 状态重置
```

### 关键常量定义 [line 42-79]

```rust
const N_GROUPS: usize = 8;                    // 子载波组数
const MAX_SC: usize = 32;                     // 最大子载波数
const BASELINE_ALPHA: f32 = 0.0005;           // 基线EWMA因子
const SHORT_ALPHA: f32 = 0.05;                // 短期EWMA因子
const ENERGY_ALPHA: f32 = 0.03;               // 能量EMA因子
const VARIANCE_RATIO_THRESHOLD: f32 = 2.5;    // 方差升高阈值
const MIN_GROUP_FRACTION: f32 = 0.75;         // 最小宽带比例（6/8）
const ONSET_FRAMES: u32 = 10;                 // 降雨确认帧（0.5秒）
const CESSATION_FRAMES: u32 = 20;             // 停止确认帧（1秒）
const INTENSITY_LIGHT_MAX: f32 = 0.3;         // 小雨阈值
const INTENSITY_MODERATE_MAX: f32 = 0.7;      // 中雨阈值
const MIN_EMPTY_FRAMES: u32 = 40;             // 最小空房间帧（2秒）
```

### EWMA半衰期计算

- **基线EWMA**（alpha=0.0005 @ 20Hz）：
  - 半衰期 ≈ ln(0.5) / ln(0.9995) ≈ 1386帧 ≈ 69秒 ≈ 1.15分钟
- **短期EWMA**（alpha=0.05 @ 20Hz）：
  - 半衰期 ≈ ln(0.5) / ln(0.95) ≈ 13.5帧 ≈ 0.68秒
- **能量EMA**（alpha=0.03 @ 20Hz）：
  - 半衰期 ≈ ln(0.5) / ln(0.97) ≈ 23帧 ≈ 1.15秒

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `Ema` | `crate::vendor_common::Ema` | 多时间尺度EWMA平滑 |

### 外部输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `phases` | `&[f32]` | CSI帧 | 每子载波相位值（未直接使用） |
| `variance` | `&[f32]` | CSI帧 | 每子载波方差值（核心输入） |
| `amplitudes` | `&[f32]` | CSI帧 | 每子载波幅度值（未直接使用） |
| `presence` | `i32` | Tier 2 DSP | 房间占用状态（0=空） |

**注意**：虽然接受phases和amplitudes参数，但实际检测仅使用variance。

### 外部输出

通过返回值 `&[(i32, f32)]` 返回事件元组数组。

---

## 风险、边界与改进建议

### 已知风险

1. **静态缓冲区不安全使用** [line 162]
   - 使用 `static mut EVENTS` 存储事件结果
   - **建议**：使用线程局部存储或调用方提供缓冲区

2. **presence参数依赖**
   - 完全依赖外部传入的presence状态
   - 如果presence检测有误，可能将人体运动误判为降雨
   - **建议**：添加内部运动模式分析作为交叉验证

3. **建筑结构差异**
   - 不同建筑结构对雨滴振动的传导特性不同
   - 当前参数可能不适用于所有建筑类型
   - **建议**：添加校准模式学习特定环境的基线

4. **其他振动源干扰**
   - 交通、施工、空调等也可能产生宽带振动
   - **建议**：结合多特征（频谱特征、时间模式）提高区分度

### 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 房间有人 | 立即返回空数组 | line 167-170 |
| 子载波不足 | 返回空数组 | line 175-177 |
| 空房间帧不足 | 返回空数组 | line 231-233 |
| 基线接近零 | 跳过该组计算 | line 210, 215 |

### 性能特征

- **时间复杂度**：O(N_GROUPS) = O(8) 每帧
- **空间复杂度**：O(N_GROUPS) = O(8) 用于EWMA状态
- **预算等级**：L（轻量，< 2ms）

### 改进建议

1. **频谱分析增强**
   - 当前仅使用时域方差，可添加频域特征
   - 雨滴振动有特定的频谱特征（ broadband + 特定峰值）

2. **多传感器融合**
   - 结合声音传感器（麦克风）检测雨声
   - 结合光传感器检测光照变化（乌云）

3. **自适应基线**
   - 当前基线EWMA固定，可改为根据天气季节自适应
   - 添加长期趋势跟踪（如雨季基线可能整体升高）

4. **降雨类型区分**
   - 区分雨、雪、冰雹等不同降水类型
   - 每种类型有不同的CSI特征签名

5. **预测能力**
   - 根据趋势预测降雨开始/结束
   - 提前几秒预警，给自动化系统更多响应时间

6. **置信度输出**
   - 添加检测置信度值
   - 在边界情况下（如接近阈值的能量）给出低置信度警告

### 测试覆盖

模块包含12个单元测试，覆盖：
- 构造函数和初始状态
- 占用状态阻止检测
- 安静房间不产生误报
- 宽带方差触发降雨检测
- 降雨停止检测
- 强度等级枚举验证
- 子载波数量不足处理
- 重置功能

测试文件位置：内联测试模块 `[line 322-456]`
