# ind_livestock_monitor.rs 研究文档

## 场景与职责

本模块实现** livestock（牲畜）监控**功能，属于 ADR-041 Category 5 Industrial 模块（Event IDs 530-533）。主要用于农业环境中（牛棚、羊圈、禽舍）的动物健康监控，通过WiFi CSI传感技术实现非接触式监测。

### 核心监控目标
1. **动物存在检测**：检测动物是否在围栏/畜棚内
2. **异常静止检测**：识别可能疾病的长时间静止（动物通常不会完全静止超过5分钟）
3. **呼吸困难检测**：监测呼吸频率是否超出物种正常范围
4. **逃逸警报**：检测动物突然离开（在确认占用后突然失去存在信号）

### 支持的物种

| 物种 | 正常呼吸范围（BPM） | 检测阈值 |
|------|---------------------|----------|
| 牛 (Cattle) | 12-30 | < 8.4 或 > 39 为异常 |
| 羊 (Sheep) | 12-20 | < 8.4 或 > 26 为异常 |
| 禽类 (Poultry) | 15-30 | < 10.5 或 > 39 为异常 |
| 自定义 | 用户指定 | 用户指定范围的70%-130% |

### 性能预算
- **预算等级**：L (< 2 ms per frame)
- **帧率**：20 Hz

---

## 功能点目的

### 1. 动物存在报告 (EVENT_ANIMAL_PRESENT = 530)
- 每200帧（约10秒）周期性报告
- 携带当前呼吸频率值
- 用于确认监控对象在场

### 2. 异常静止警报 (EVENT_ABNORMAL_STILLNESS = 531)
- 当动物静止超过5分钟（6000帧@20Hz）时触发
- 可能表示疾病、受伤或死亡
- 触发后进入冷却期（6000帧），防止重复警报

### 3. 呼吸困难警报 (EVENT_LABORED_BREATHING = 532)
- 当呼吸频率超出正常范围的70%-130%时触发
- 防抖20帧（1秒）避免瞬时波动误报
- 重置后允许重复警报（持续监控）

### 4. 逃逸警报 (EVENT_ESCAPE_ALERT = 533)
- 当动物在确认占用超过10秒后突然消失时触发
- 需要至少200帧（10秒）确认占用
- 冷却期400帧（20秒）防止重复警报

---

## 具体技术实现

### 关键常量定义

```rust
const MIN_MOTION_ACTIVE: f32 = 0.03;           // 活跃运动能量阈值
const STILLNESS_FRAMES: u32 = 6000;            // 静止阈值（5分钟@20Hz）
const MIN_PRESENCE_FOR_ESCAPE: u32 = 200;      // 逃逸检测最小占用帧数（10秒）
const ESCAPE_ABSENCE_FRAMES: u32 = 20;         // 逃逸确认缺席帧数（1秒）
const LABORED_DEBOUNCE: u8 = 20;               // 呼吸困难防抖帧数
const STILLNESS_COOLDOWN: u32 = 6000;          // 静止警报冷却期
const ESCAPE_COOLDOWN: u16 = 400;              // 逃逸警报冷却期
const PRESENCE_REPORT_INTERVAL: u32 = 200;     // 存在报告间隔（10秒）
```

### 核心数据结构

```rust
/// 物种类型枚举
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum Species {
    Cattle,
    Sheep,
    Poultry,
    Custom { min_bpm: f32, max_bpm: f32 },
}

impl Species {
    /// 获取正常呼吸范围
    pub const fn breathing_range(&self) -> (f32, f32) {
        match self {
            Species::Cattle => (12.0, 30.0),
            Species::Sheep => (12.0, 20.0),
            Species::Poultry => (15.0, 30.0),
            Species::Custom { min_bpm, max_bpm } => (*min_bpm, *max_bpm),
        }
    }
}

pub struct LivestockMonitor {
    species: Species,                 // 配置的物种类型
    animal_present: bool,             // 动物是否在场（防抖后）
    presence_frames: u32,             // 连续存在帧计数
    absence_frames: u32,              // 连续缺席帧计数
    still_frames: u32,                // 连续静止帧计数
    labored_debounce: u8,             // 呼吸困难防抖计数
    stillness_alerted: bool,          // 已触发静止警报标志
    escape_cooldown: u16,             // 逃逸冷却计数
    frame_count: u32,                 // 帧计数器
    last_bpm: f32,                    // 最后记录的呼吸频率
}
```

### 存在检测状态机

```
┌─────────────┐     presence > 10帧      ┌─────────────┐
│   Absent    │─────────────────────────►│   Present   │
│  (缺席)      │◄─────────────────────────│   (在场)    │
└─────────────┘   absence >= 20帧        └──────┬──────┘
                                                │
                    ┌───────────────────────────┼───────────┐
                    │                           │           │
                    ▼                           ▼           ▼
            ┌──────────────┐          ┌──────────────┐ ┌──────────┐
            │  Escape Alert │          │ Stillness    │ │ Labored  │
            │   (逃逸警报)   │          │ Alert (静止)  │ │ Breathing│
            └──────────────┘          └──────────────┘ └──────────┘
```

### 关键处理流程

#### process_frame 主流程

```rust
pub fn process_frame(
    &mut self,
    presence: i32,           // 主机报告的存在标志
    breathing_bpm: f32,      // 主机报告的呼吸频率
    motion_energy: f32,      // 主机报告的运动能量
    _variance: f32,          // 平均CSI方差（预留）
) -> &[(i32, f32)]
```

**处理步骤**：

1. **原始存在检测**
   ```rust
   let raw_present = presence > 0 || motion_energy > MIN_MOTION_ACTIVE;
   ```

2. **存在状态跟踪**
   ```rust
   if raw_present {
       self.presence_frames += 1;
       self.absence_frames = 0;
       if !self.animal_present && self.presence_frames >= 10 {
           self.animal_present = true;
           self.still_frames = 0;
           self.stillness_alerted = false;
       }
   } else {
       self.absence_frames += 1;
       if self.absence_frames >= ESCAPE_ABSENCE_FRAMES {
           // 检查是否需要触发逃逸警报
           let was_present = self.animal_present;
           let had_enough_presence = self.presence_frames >= MIN_PRESENCE_FOR_ESCAPE;
           self.animal_present = false;
           
           if was_present && had_enough_presence && self.escape_cooldown == 0 {
               self.escape_cooldown = ESCAPE_COOLDOWN;
               emit EVENT_ESCAPE_ALERT(minutes_present);
           }
           self.presence_frames = 0;
       }
   }
   ```

3. **周期性存在报告**
   ```rust
   if self.animal_present
       && self.frame_count % PRESENCE_REPORT_INTERVAL == 0
   {
       emit EVENT_ANIMAL_PRESENT(breathing_bpm);
   }
   ```

4. **静止检测**
   ```rust
   if self.animal_present {
       if motion_energy < MIN_MOTION_ACTIVE {
           self.still_frames += 1;
       } else {
           self.still_frames = 0;
           self.stillness_alerted = false;  // 运动恢复，重置警报
       }
       
       if self.still_frames >= STILLNESS_FRAMES
           && !self.stillness_alerted
       {
           self.stillness_alerted = true;
           emit EVENT_ABNORMAL_STILLNESS(minutes_still);
       }
   }
   ```

5. **呼吸困难检测**
   ```rust
   if self.animal_present && breathing_bpm > 0.5 {
       self.last_bpm = breathing_bpm;
       let (min_bpm, max_bpm) = self.species.breathing_range();
       
       // 异常：低于70%或高于130%正常范围
       let is_labored = breathing_bpm < min_bpm * 0.7
           || breathing_bpm > max_bpm * 1.3;
       
       if is_labored {
           self.labored_debounce = self.labored_debounce.saturating_add(1);
           if self.labored_debounce >= LABORED_DEBOUNCE {
               emit EVENT_LABORED_BREATHING(breathing_bpm);
               self.labored_debounce = 0;  // 重置允许重复警报
           }
       } else {
           self.labored_debounce = 0;
       }
   }
   ```

### 物种配置示例

```rust
// 默认使用牛
let monitor = LivestockMonitor::new();

// 指定物种
let sheep_monitor = LivestockMonitor::with_species(Species::Sheep);

// 自定义物种
let custom_monitor = LivestockMonitor::with_species(
    Species::Custom { min_bpm: 10.0, max_bpm: 25.0 }
);
```

---

## 关键代码路径与文件引用

### 本文件内关键路径

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 常量定义 | 19-50 | 所有阈值和事件ID |
| Species 枚举 | 53-71 | 物种类型定义 |
| 结构体定义 | 74-95 | LivestockMonitor |
| new() | 97-111 | 默认构造函数（牛） |
| with_species() | 113-127 | 指定物种构造函数 |
| process_frame() | 138-239 | 主处理逻辑 |
| 辅助方法 | 241-259 | 状态查询方法 |
| 单元测试 | 262-403 | 10个测试用例 |

### 事件ID定义

```rust
pub const EVENT_ANIMAL_PRESENT: i32 = 530;
pub const EVENT_ABNORMAL_STILLNESS: i32 = 531;
pub const EVENT_LABORED_BREATHING: i32 = 532;
pub const EVENT_ESCAPE_ALERT: i32 = 533;
```

### 测试覆盖

| 测试用例 | 行号 | 验证功能 |
|----------|------|----------|
| test_init_state | 266-272 | 初始状态 |
| test_species_breathing_ranges | 274-281 | 物种呼吸范围 |
| test_animal_presence_detection | 284-294 | 存在检测 |
| test_labored_breathing_cattle | 296-318 | 牛呼吸困难检测 |
| test_normal_breathing_no_alert | 320-331 | 正常呼吸无警报 |
| test_escape_alert | 333-355 | 逃逸检测 |
| test_sheep_low_breathing_labored | 357-378 | 羊低呼吸检测 |
| test_abnormal_stillness | 380-402 | 静止检测 |

---

## 依赖与外部交互

### 输入依赖（Host API）

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| presence | i32 | csi_get_presence() | 存在标志（0/1） |
| breathing_bpm | f32 | csi_get_bpm_breathing() | 呼吸频率（BPM） |
| motion_energy | f32 | csi_get_motion_energy() | 运动能量 |
| variance | f32 | csi_get_variance() | CSI方差（预留） |

### 输出事件

通过 `process_frame` 返回 `&[(i32, f32)]` 事件数组。

### 模块依赖

- **无外部模块依赖**：纯自包含实现
- **no_std 兼容**：使用 `core` 标准库

### 与 lib.rs 的关系

```rust
// lib.rs 第80行
pub mod ind_livestock_monitor;
```

事件ID在 `lib.rs` 的 `event_types` 模块中定义：
```rust
// lib.rs 第335-339行
pub const ANIMAL_PRESENT: i32 = 530;
pub const ABNORMAL_STILLNESS: i32 = 531;
pub const LABORED_BREATHING: i32 = 532;
pub const ESCAPE_ALERT: i32 = 533;
```

---

## 风险、边界与改进建议

### 潜在风险

1. **多动物干扰**
   - 当前设计假设监控单只动物
   - 多只动物同时存在时，呼吸和运动信号会混合
   - 建议：添加多目标分离或区域划分

2. **物种特异性限制**
   - 预定义物种可能不覆盖所有养殖动物
   - 自定义物种需要硬编码或外部配置
   - 建议：支持运行时动态配置物种参数

3. **呼吸检测依赖**
   - 依赖主机提供的 `breathing_bpm` 数据
   - 动物体型、毛发可能影响检测精度
   - 建议：添加信号质量评估和备用检测方法

4. **逃逸检测局限**
   - 需要10秒确认占用后才能检测逃逸
   - 快速进出（<10秒）不会触发逃逸警报
   - 建议：添加快速进出检测模式

### 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| breathing_bpm <= 0.5 | 跳过呼吸困难检测 | 合理（视为无效数据） |
| 运动能量恰好为0.03 | 视为活跃 | 边界值处理清晰 |
| 静止后运动恢复 | 重置静止计数和警报 | 合理 |
| 帧计数器溢出 | 未处理 | 建议添加处理 |

### 改进建议

1. **多动物追踪**
   - 支持同时监控多只动物
   - 基于子载波分组或空间位置分离

2. **行为模式学习**
   - 学习每只动物的正常行为模式
   - 个体化异常检测（而非固定阈值）

3. **健康趋势分析**
   - 记录呼吸频率历史
   - 检测逐渐恶化的健康趋势

4. **环境补偿**
   - 温度、湿度对动物呼吸的影响
   - 自适应调整阈值

5. **繁殖期特殊处理**
   - 怀孕、哺乳期动物呼吸模式不同
   - 添加特殊监控模式

6. **夜间模式**
   - 动物夜间行为模式不同
   - 不同时间段使用不同阈值

### 农业集成

1. **农场管理系统接口**
   - 与现有农场管理软件集成
   - 自动记录和报告生成

2. **兽医警报**
   - 直接通知兽医紧急情况
   - 提供历史数据辅助诊断

3. **饲料/环境关联**
   - 关联饲料变化与健康指标
   - 优化养殖环境

### 性能优化

- 当前实现满足 <2ms 预算
- 可优化：
  - 使用查找表加速物种范围检查
  - 预计算70%/130%阈值
