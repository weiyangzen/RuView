# ind_livestock_monitor.rs 研究文档

## 场景与职责

本模块实现** livestock（牲畜）监控**，属于 ADR-041 Category 5 Industrial（工业与专业应用）模块。主要用于农业环境中使用 WiFi CSI 感应监控动物的存在和健康状态。

### 核心应用场景
- **智能牧场**：牛群/羊群健康监控和位置跟踪
- **家禽养殖**：鸡舍环境监控和异常行为检测
- **养猪场**：猪只健康状态监控
- **兽医研究**：动物行为模式分析

### 监控目标
- **存在检测**：确认动物在围栏/畜舍内
- **健康预警**：通过呼吸频率和运动模式识别异常
- **逃逸检测**：动物突然离开监控区域
- **疾病早期发现**：异常静止或呼吸困难可能是疾病征兆

---

## 功能点目的

### 1. 动物存在检测（Animal Presence Detection）
- **目的**：确认动物在监控区域内
- **机制**：presence 标志或运动能量超过阈值持续 10 帧
- **报告频率**：每 200 帧（约 10 秒）发送一次存在确认

### 2. 异常静止检测（Abnormal Stillness Detection）
- **目的**：检测动物长时间静止（可能生病或死亡）
- **阈值**：5 分钟（6000 帧 @ 20Hz）无运动
- **原理**：健康动物很少完全静止超过 5 分钟

### 3. 呼吸困难检测（Labored Breathing Detection）
- **目的**：检测呼吸频率异常（过快或过慢）
- **物种特定阈值**：
  - 牛：12-30 BPM，异常阈值 < 8.4 或 > 39 BPM
  - 羊：12-20 BPM，异常阈值 < 8.4 或 > 26 BPM
  - 家禽：15-30 BPM，异常阈值 < 10.5 或 > 39 BPM

### 4. 逃逸检测（Escape Alert）
- **目的**：动物突然离开监控区域时发出告警
- **触发条件**：持续存在 200 帧（10 秒）后突然消失
- **冷却期**：400 帧（20 秒）内不重复告警

---

## 具体技术实现

### 关键常量定义

```rust
const MIN_MOTION_ACTIVE: f32 = 0.03;           // 最小活动运动能量
const STILLNESS_FRAMES: u32 = 6000;            // 静止阈值（5分钟 @ 20Hz）
const MIN_PRESENCE_FOR_ESCAPE: u32 = 200;      // 逃逸检测最小存在帧数
const ESCAPE_ABSENCE_FRAMES: u32 = 20;         // 逃逸确认缺席帧数（1秒）
const LABORED_DEBOUNCE: u8 = 20;               // 呼吸困难防抖帧数
const STILLNESS_COOLDOWN: u32 = 6000;          // 静止告警冷却
const ESCAPE_COOLDOWN: u16 = 400;              // 逃逸告警冷却（20秒）
const PRESENCE_REPORT_INTERVAL: u32 = 200;     // 存在报告间隔（~10秒）
```

### Event ID 分配（530-533 系列）

| Event ID | 常量名 | 含义 | 值编码 |
|----------|--------|------|--------|
| 530 | `EVENT_ANIMAL_PRESENT` | 动物存在 | 呼吸频率 BPM |
| 531 | `EVENT_ABNORMAL_STILLNESS` | 异常静止 | 静止时间（分钟） |
| 532 | `EVENT_LABORED_BREATHING` | 呼吸困难 | 当前呼吸频率 |
| 533 | `EVENT_ESCAPE_ALERT` | 逃逸告警 | 存在时间（分钟） |

### 核心数据结构

#### Species 枚举
```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum Species {
    Cattle,                           // 牛
    Sheep,                            // 羊
    Poultry,                          // 家禽
    Custom { min_bpm: f32, max_bpm: f32 },  // 自定义物种
}

impl Species {
    pub const fn breathing_range(&self) -> (f32, f32) {
        match self {
            Species::Cattle => (12.0, 30.0),
            Species::Sheep => (12.0, 20.0),
            Species::Poultry => (15.0, 30.0),
            Species::Custom { min_bpm, max_bpm } => (*min_bpm, *max_bpm),
        }
    }
}
```

#### LivestockMonitor 结构
```rust
pub struct LivestockMonitor {
    species: Species,                 // 配置的物种类型
    animal_present: bool,             // 动物当前是否存在（防抖后）
    presence_frames: u32,             // 连续存在帧计数
    absence_frames: u32,              // 连续缺席帧计数
    still_frames: u32,                // 连续静止帧计数
    labored_debounce: u8,             // 呼吸困难防抖计数
    stillness_alerted: bool,          // 静止告警已触发标志
    escape_cooldown: u16,             // 逃逸冷却计时
    frame_count: u32,                 // 帧计数器
    last_bpm: f32,                    // 上次报告的呼吸频率
}
```

### 关键处理流程

#### `process_frame()` 主处理流程

```rust
pub fn process_frame(
    &mut self,
    presence: i32,           // 主机报告的存在标志
    breathing_bpm: f32,      // 主机报告的呼吸频率
    motion_energy: f32,     // 主机报告的运动能量
    _variance: f32,         // CSI 平均方差（当前未使用）
) -> &[(i32, f32)]
```

**处理步骤详解：**

##### Step 1: 存在状态更新
```rust
let raw_present = presence > 0 || motion_energy > MIN_MOTION_ACTIVE;

if raw_present {
    self.presence_frames += 1;
    self.absence_frames = 0;
    
    // 确认存在（防抖 10 帧）
    if !self.animal_present && self.presence_frames >= 10 {
        self.animal_present = true;
        self.still_frames = 0;
        self.stillness_alerted = false;
    }
} else {
    self.absence_frames += 1;
    
    // 确认缺席（1 秒后）
    if self.absence_frames >= ESCAPE_ABSENCE_FRAMES {
        let was_present = self.animal_present;
        let had_enough_presence = self.presence_frames >= MIN_PRESENCE_FOR_ESCAPE;
        self.animal_present = false;
        
        // 逃逸检测
        if was_present && had_enough_presence && self.escape_cooldown == 0 {
            self.escape_cooldown = ESCAPE_COOLDOWN;
            let minutes_present = self.presence_frames as f32 / (20.0 * 60.0);
            emit EVENT_ESCAPE_ALERT(minutes_present);
        }
        
        self.presence_frames = 0;
    }
}
```

##### Step 2: 周期性存在报告
```rust
if self.animal_present
    && self.frame_count % PRESENCE_REPORT_INTERVAL == 0
{
    emit EVENT_ANIMAL_PRESENT(breathing_bpm);
}
```

##### Step 3: 静止检测
```rust
if self.animal_present {
    if motion_energy < MIN_MOTION_ACTIVE {
        self.still_frames += 1;
    } else {
        self.still_frames = 0;
        self.stillness_alerted = false;  // 运动恢复，重置告警
    }
    
    // 异常静止告警
    if self.still_frames >= STILLNESS_FRAMES
        && !self.stillness_alerted
    {
        self.stillness_alerted = true;
        let minutes_still = self.still_frames as f32 / (20.0 * 60.0);
        emit EVENT_ABNORMAL_STILLNESS(minutes_still);
    }
}
```

##### Step 4: 呼吸困难检测
```rust
if self.animal_present && breathing_bpm > 0.5 {
    self.last_bpm = breathing_bpm;
    let (min_bpm, max_bpm) = self.species.breathing_range();
    
    // 异常呼吸：低于 70% 下限或高于 130% 上限
    let is_labored = breathing_bpm < min_bpm * 0.7
        || breathing_bpm > max_bpm * 1.3;
    
    if is_labored {
        self.labored_debounce = self.labored_debounce.saturating_add(1);
        if self.labored_debounce >= LABORED_DEBOUNCE {
            emit EVENT_LABORED_BREATHING(breathing_bpm);
            self.labored_debounce = 0;  // 重置以允许重复告警
        }
    } else {
        self.labored_debounce = 0;
    }
}
```

### 物种特定参数

| 物种 | 正常呼吸范围 (BPM) | 异常下限 (70%) | 异常上限 (130%) |
|------|-------------------|----------------|-----------------|
| 牛 (Cattle) | 12-30 | < 8.4 | > 39 |
| 羊 (Sheep) | 12-20 | < 8.4 | > 26 |
| 家禽 (Poultry) | 15-30 | < 10.5 | > 39 |
| 自定义 | 可配置 | 可配置 | 可配置 |

---

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ind_livestock_monitor.rs
```

### 模块导出
在 `lib.rs` 中导出：
```rust
// Category 5: Industrial & Specialized (ADR-041, event IDs 500-599)
pub mod ind_livestock_monitor;
```

### Event Type 注册
在 `lib.rs` 的 `event_types` 模块中：
```rust
// ind_livestock_monitor (530-533)
pub const ANIMAL_PRESENT: i32 = 530;
pub const ABNORMAL_STILLNESS: i32 = 531;
pub const LABORED_BREATHING: i32 = 532;
pub const ESCAPE_ALERT: i32 = 533;
```

---

## 依赖与外部交互

### 外部依赖
- **libm**: 无（本模块仅使用基本数值运算）

### 主机 API 输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `presence` | `i32` | 主机存在检测 | 0/1 存在标志 |
| `breathing_bpm` | `f32` | 主机呼吸检测 | 呼吸频率（次/分钟） |
| `motion_energy` | `f32` | 主机运动分析 | 归一化运动能量 |
| `_variance` | `f32` | 主机 CSI 处理 | 当前未使用 |

### 输入数据质量要求
- **呼吸检测**：需要能够区分动物呼吸频率（12-30 BPM）
- **运动检测**：需要能够检测动物的微小运动（如咀嚼、尾巴摆动）
- **存在检测**：需要能够在动物静止时通过呼吸检测维持存在状态

### 输出事件
通过 `process_frame()` 返回的事件数组，由主机通过 `csi_emit_event()` 发送。

### 模块间依赖
- **无直接依赖**：本模块为独立监控器

---

## 风险、边界与改进建议

### 潜在风险

#### 1. 多动物场景
- **风险**：当前设计假设监控单只动物或动物群体作为一个整体
- **影响**：无法区分群体中的个体异常

#### 2. 呼吸检测在大型动物上的挑战
- **风险**：牛的呼吸引起的胸部运动可能难以与整体身体运动区分
- **影响**：可能导致呼吸频率检测不准确

#### 3. 环境干扰
- **风险**：农场环境（如风、机械振动）可能干扰 CSI 信号
- **影响**：可能导致误报或漏报

#### 4. 物种参数准确性
- **风险**：呼吸频率范围基于一般数据，特定品种可能有差异
- **影响**：可能导致对正常动物的误报或对异常动物的漏报

#### 5. 使用 `unsafe` 的静态事件数组
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```

### 边界条件

| 场景 | 行为 |
|------|------|
| `breathing_bpm <= 0.5` | 不检测呼吸困难（视为无效数据） |
| 存在 < 10 帧 | 不确认存在 |
| 缺席 < 20 帧 | 不确认缺席，不触发逃逸 |
| 静止告警后运动恢复 | 重置告警标志，可再次触发 |
| 呼吸困难告警后 | 防抖计数器重置，允许重复告警 |

### 性能预算
- **目标**：< 2ms 每帧（ADR-041 Category 5 要求）
- **实际**：纯数值运算，预计 < 0.1ms

### 改进建议

#### 1. 多动物个体识别
```rust
pub struct MultiAnimalMonitor {
    animals: [AnimalState; MAX_ANIMALS],
    // 基于位置或特征区分个体
}
```

#### 2. 机器学习辅助分类
- 训练模型区分不同物种的 CSI 特征
- 自动识别未知物种的呼吸模式

#### 3. 环境自适应
```rust
pub fn adapt_to_environment(&mut self, baseline_motion: f32) {
    // 基于环境噪声调整阈值
}
```

#### 4. 健康趋势分析
- 记录呼吸频率和运动模式的历史数据
- 检测渐进性变化（如呼吸频率逐渐升高可能预示疾病）

#### 5. 集成温度监控
- 结合环境温度数据（如果可用）
- 高温环境下调整呼吸频率预期（动物可能呼吸加快以散热）

#### 6. 消除 `unsafe` 代码
使用返回固定数组的方式。

#### 7. 扩展物种支持
添加更多预设物种：
```rust
pub enum Species {
    // ... 现有物种 ...
    Pig,           // 猪：10-20 BPM
    Horse,         // 马：8-16 BPM
    Goat,          // 山羊：15-30 BPM
}
```

### 测试覆盖
当前测试包含：
- 初始化状态验证
- 物种呼吸范围验证
- 动物存在检测
- 呼吸困难检测（牛、羊）
- 正常呼吸无告警
- 逃逸检测
- 异常静止检测

**建议补充**：
- 多动物场景测试
- 环境干扰测试
- 长时间运行稳定性测试
- 物种切换测试
