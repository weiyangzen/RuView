# ret_shelf_engagement.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ret_shelf_engagement.rs`
- **大小**: 18,323 bytes
- **所属模块**: wifi-densepose-wasm-edge (WASM Edge 零售与酒店业算法)
- **事件ID范围**: 440-443 (Retail & Hospitality 系列)
- **ADR分类**: Category 4: Retail & Hospitality

---

## 一、场景与职责

### 1.1 功能定位
本模块实现了**货架互动检测**功能，通过CSI相位扰动分析检测顾客在货架前的停留和互动行为。核心洞察：**低平移运动 + 高频相位扰动**表示某人静止站立但与商品互动（伸手、查看）。

### 1.2 应用场景
- **零售门店**: 分析顾客对特定商品的关注度
- **超市**: 优化货架布局和商品摆放
- **图书馆**: 了解读者对书籍的兴趣
- **展厅**: 分析观众对各展品的互动深度

### 1.3 架构角色
- 属于ADR-041 Category 4: Retail & Hospitality (事件ID 400-499)
- 与 `ret_customer_flow.rs`、`ret_dwell_heatmap.rs`、`ret_queue_length.rs` 协同工作
- 使用Host API: presence, motion energy, variance, phase

---

## 二、功能点目的

### 2.1 核心功能

| 功能 | 描述 | 事件ID | 触发条件 |
|------|------|--------|----------|
| 浏览检测 | 短暂浏览(<5s) | 440 (SHELF_BROWSE) | 停留<5秒 |
| 考虑检测 | 中等考虑(5-30s) | 441 (SHELF_CONSIDER) | 停留5-30秒 |
| 深度互动 | 深度互动(>30s) | 442 (SHELF_ENGAGE) | 停留>30秒 |
| 伸手检测 | 伸手动作 | 443 (REACH_DETECTED) | 高频相位爆发 |

### 2.2 互动分级

```
互动级别 (EngagementLevel):
┌─────────────────┬─────────────────┬─────────────────┐
│     Browse      │    Consider     │   DeepEngage    │
│    (< 5s)       │    (5-30s)      │    (> 30s)      │
│   事件440       │    事件441      │    事件442      │
└─────────────────┴─────────────────┴─────────────────┘
         ↑                   ↑                  ↑
    100帧 @ 20Hz      600帧 @ 20Hz      600+帧 @ 20Hz
```

### 2.3 检测原理

| 指标 | 条件 | 含义 |
|------|------|------|
| 平移运动 | motion_energy < 0.08 | 人基本静止 |
| 相位扰动 | perturbation > 0.04 | 手/臂有小动作 |
| 伸手爆发 | perturbation > 0.15 | 明显的伸手动作 |

---

## 三、具体技术实现

### 3.1 相位扰动计算

#### 3.1.1 核心算法
```rust
// 计算每子载波相位差
let mut diffs = [0.0f32; MAX_SC];
let mut diff_mean = 0.0f32;
for i in 0..n_sc {
    diffs[i] = phases[i] - self.prev_phases[i];
    diff_mean += diffs[i];
}
diff_mean /= n_sc as f32;

// 计算相位差的标准差(方差)
let mut diff_var = 0.0f32;
for i in 0..n_sc {
    let d = diffs[i] - diff_mean;
    diff_var += d * d;
}
diff_var /= n_sc as f32;
let perturbation = sqrtf(diff_var);  // 高频扰动度量
```

#### 3.1.2 物理意义
- **低扰动**: 相位差在各子载波上一致（平移运动）
- **高扰动**: 相位差在各子载波上不一致（局部运动，如伸手）

### 3.2 状态机

```
┌──────────┐    presence=0     ┌──────────┐
│   None   │◄─────────────────│  任何状态 │
│  (无互动)│                   │          │
└────┬─────┘                   └──────────┘
     │ presence=1 & motion<0.08
     ▼
┌──────────┐  still_frames<10  ┌──────────┐
│  Debounce│──────────────────►│  Moving  │
│ (防抖中) │                   │ (运动中) │
└────┬─────┘                   └────┬─────┘
     │ still_frames>=10            │ motion>=0.08
     ▼                              │
┌──────────┐  perturbation<0.04   │
│ Engaging │◄─────────────────────┘
│ (互动中) │
└────┬─────┘
     │ perturbation>=0.04
     ▼
┌──────────┬──────────┬──────────┐
│  Browse  │ Consider │DeepEngage│
│  (<5s)   │ (5-30s)  │ (>30s)   │
│  事件440 │  事件441 │  事件442 │
└──────────┴──────────┴──────────┘
```

### 3.3 互动级别升级

```rust
// 分类互动级别
if self.engagement_frames >= CONSIDER_THRESH_FRAMES {  // 600帧
    self.level = EngagementLevel::DeepEngage;
} else if self.engagement_frames >= BROWSE_THRESH_FRAMES {  // 100帧
    self.level = EngagementLevel::Consider;
} else {
    self.level = EngagementLevel::Browse;
}

// 级别升级时发射事件
if self.level != self.prev_emitted_level && self.cooldown == 0 {
    let (event_id, duration) = match self.level {
        EngagementLevel::Browse => (EVENT_SHELF_BROWSE, frames / 20.0),
        EngagementLevel::Consider => (EVENT_SHELF_CONSIDER, frames / 20.0),
        EngagementLevel::DeepEngage => (EVENT_SHELF_ENGAGE, frames / 20.0),
        _ => (0, 0.0),
    };
    // 发射事件...
    self.cooldown = ENGAGEMENT_COOLDOWN;  // 60帧
}
```

### 3.4 伸手检测

```rust
// 伸手检测: 突然的相位爆发
if self.still_frames > STILL_DEBOUNCE && perturbation > REACH_BURST_THRESH {  // 0.15
    self.total_reaches += 1;
    emit EVENT_REACH_DETECTED(perturbation);
}
```

### 3.5 关键数据结构

```rust
pub struct ShelfEngagementDetector {
    prev_phases: [f32; MAX_SC],           // 上一帧相位
    perturbation_ema: Ema,                 // 扰动EMA平滑
    motion_ema: Ema,                       // 运动EMA平滑
    phase_diff_history: CircularBuffer<10>,// 相位差历史
    phase_init: bool,                      // 相位初始化标志
    engagement_frames: u32,                // 连续互动帧数
    still_frames: u32,                     // 连续静止帧数
    level: EngagementLevel,                // 当前互动级别
    prev_emitted_level: EngagementLevel,   // 上一发射级别
    cooldown: u16,                         // 冷却计数器
    frame_count: u32,                      // 帧计数
    total_browse: u32,                     // 累计浏览事件
    total_consider: u32,                   // 累计考虑事件
    total_engage: u32,                     // 累计深度互动
    total_reaches: u32,                    // 累计伸手检测
    n_sc: usize,                           // 子载波数
}
```

### 3.6 核心常量

| 常量 | 值 | 说明 |
|------|-----|------|
| MAX_SC | 32 | 最大子载波数 |
| FRAME_RATE | 20.0 | 帧率(Hz) |
| BROWSE_THRESH_S | 5.0 | 浏览阈值(秒) |
| CONSIDER_THRESH_S | 30.0 | 考虑阈值(秒) |
| BROWSE_THRESH_FRAMES | 100 | 浏览阈值(帧) |
| CONSIDER_THRESH_FRAMES | 600 | 考虑阈值(帧) |
| STILL_MOTION_THRESH | 0.08 | 静止运动阈值 |
| PHASE_PERTURBATION_THRESH | 0.04 | 相位扰动阈值 |
| REACH_BURST_THRESH | 0.15 | 伸手爆发阈值 |
| STILL_DEBOUNCE | 10 | 静止防抖帧数(0.5s) |
| ENGAGEMENT_COOLDOWN | 60 | 事件冷却帧数(3s) |
| PERTURBATION_EMA_ALPHA | 0.2 | 扰动EMA因子 |
| MOTION_EMA_ALPHA | 0.15 | 运动EMA因子 |
| PHASE_HISTORY | 10 | 相位历史深度(0.5s) |
| MAX_EVENTS | 4 | 每帧最大事件数 |

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
ret_shelf_engagement.rs
├── vendor_common::CircularBuffer (循环缓冲区)
├── vendor_common::Ema (指数移动平均)
└── libm::{fabsf, sqrtf} (no_std数学)
```

### 4.2 关键函数调用链

```
process_frame(presence, motion_energy, variance, phases)
├── 帧计数递增
├── 运动EMA平滑
├── 冷却递减
├── 相位初始化 (第一帧)
├── 计算相位扰动
│   ├── 计算每子载波相位差
│   ├── 计算相位差均值
│   └── 计算相位差标准差
├── 扰动EMA平滑
├── 历史记录push
├── 无presence处理
│   └── 重置所有状态
├── 运动检测
│   ├── motion < 0.08: 继续静止检测
│   └── motion >= 0.08: 重置互动状态
├── 静止防抖
│   └── still_frames >= 10 && perturbation > 0.04
│       ├── engagement_frames递增
│       ├── 分类互动级别
│       ├── 级别升级时发射事件
│       └── 伸手检测
└── 返回事件切片
```

### 4.3 依赖模块详解

#### 4.3.1 CircularBuffer<10>
- 容量: 10个f32 (0.5秒历史 @ 20Hz)
- 用途: 存储相位扰动历史
- 当前实现中实际未用于决策，预留用于未来扩展

#### 4.3.2 Ema (双实例)
```rust
perturbation_ema: Ema::new(0.2),  // 扰动平滑
motion_ema: Ema::new(0.15),       // 运动平滑
```

---

## 五、依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 | 路径 |
|------|------|------|
| vendor_common::CircularBuffer | 相位差历史 | `crate::vendor_common` |
| vendor_common::Ema | 扰动和运动平滑 | `crate::vendor_common` |

### 5.2 外部依赖

| 依赖 | 用途 | 特性 |
|------|------|------|
| libm::fabsf | 相位差计算 | no_std兼容 |
| libm::sqrtf | 扰动标准差 | no_std兼容 |

### 5.3 Host API使用

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| presence | i32 | Host DSP | 1=有人, 0=无人 |
| motion_energy | f32 | Host DSP | 聚合运动能量 |
| variance | f32 | Host DSP | 平均方差(未使用) |
| phases | &[f32] | Host CSI | 每子载波相位 |

### 5.4 事件输出

| 事件ID | 值 | 发射时机 |
|--------|-----|----------|
| 440 | duration_seconds | 升级到Browse级别 |
| 441 | duration_seconds | 升级到Consider级别 |
| 442 | duration_seconds | 升级到DeepEngage级别 |
| 443 | perturbation_value | 检测到伸手动作 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 variance参数未使用
```rust
pub fn process_frame(&mut self, ..., _variance: f32, ...)
```
- **风险**: 参数预留但未使用，可能让调用方困惑
- **建议**: 使用variance辅助判断或移除参数

#### 6.1.2 伸手检测与互动检测竞争
```rust
// 伸手检测可能在同一帧与互动事件同时发射
if perturbation > REACH_BURST_THRESH && ne < MAX_EVENTS {
    // 发射REACH_DETECTED
}
// 但MAX_EVENTS=4通常足够
```

#### 6.1.3 emit_engagement_end空实现
```rust
fn emit_engagement_end(&self, ne: usize) -> usize {
    // 当前为空实现
    ne
}
```
- **风险**: 互动结束时不发射事件，调用方无法知道互动何时结束
- **建议**: 实现结束事件或使用会话摘要模式

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| n_sc = 0 | perturbation = 0，无法检测互动 |
| motion_energy = 0 | 满足静止条件，可检测互动 |
| perturbation = 0 | 无互动检测，即使静止 |
| 快速进出 (<0.5s) | 被STILL_DEBOUNCE过滤 |
| 持续高扰动 | 可能连续发射REACH_DETECTED |
| 冷却期间升级 | 延迟到冷却结束后发射 |

### 6.3 改进建议

#### 6.3.1 互动结束事件
```rust
// 建议: 添加互动结束事件
pub const EVENT_SHELF_DISENGAGE: i32 = 444;

fn emit_engagement_end(&mut self, ne: usize) -> usize {
    if self.level != EngagementLevel::None {
        EVENTS[ne] = (EVENT_SHELF_DISENGAGE, self.engagement_frames as f32 / FRAME_RATE);
        ne + 1
    } else {
        ne
    }
}
```

#### 6.3.2 多货架支持
```rust
// 建议: 支持多个货架区域
pub struct MultiShelfDetector {
    shelves: [ShelfEngagementDetector; 4],
    zone_mapping: [usize; 32],  // 子载波到货架映射
}
```

#### 6.3.3 伸手方向检测
```rust
// 建议: 基于子载波分组检测伸手方向
fn detect_reach_direction(&self, diffs: &[f32]) -> ReachDirection {
    let left_perturbation = mean(&diffs[0..16]);
    let right_perturbation = mean(&diffs[16..32]);
    if left_perturbation > right_perturbation {
        ReachDirection::Left
    } else {
        ReachDirection::Right
    }
}
```

#### 6.3.4 机器学习增强
```rust
// 建议: 使用轻量级分类器区分不同互动类型
pub enum EngagementType {
    Browsing,      // 浏览
    PickingUp,     // 拿起
    PuttingBack,   // 放回
    Comparing,     // 比较
}
```

#### 6.3.5 自适应阈值
```rust
// 建议: 基于环境噪声自适应调整阈值
fn adaptive_perturbation_threshold(&self, history: &CircularBuffer<100>) -> f32 {
    let baseline = history.mean();
    let std = history.std();
    baseline + 2.0 * std
}
```

### 6.4 测试覆盖分析

当前测试包含:
- ✅ 初始化状态
- ✅ 无presence无互动
- ✅ 走过不停留 (高运动)
- ✅ 浏览检测 (>5s)
- ✅ 伸手检测
- ✅ 离开后重置
- ✅ 空相位处理
- ✅ 考虑级别升级 (>30s)

缺失测试:
- ❌ 正好5秒/30秒边界
- ❌ 冷却期间升级行为
- ❌ 多次伸手检测
- ❌ 快速presence切换
- ❌ 长时间运行稳定性

---

## 七、部署注意事项

### 7.1 硬件部署

| 参数 | 要求 |
|------|------|
| 帧率 | 20Hz |
| 子载波 | 至少8个，推荐16+ |
| 安装位置 | 货架正上方或侧面 |
| 覆盖范围 | 确保覆盖货架前互动区域 |

### 7.2 校准步骤

1. **阈值调优**: 根据实际环境调整STILL_MOTION_THRESH和PHASE_PERTURBATION_THRESH
2. **验证**: 模拟各种互动场景，验证检测准确性
3. **误报消除**: 识别并消除环境噪声源

---

## 八、相关文件引用

| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 模块注册 | Category 4模块声明 |
| `vendor_common.rs` | 依赖 | CircularBuffer, Ema |
| `ret_customer_flow.rs` | 同级模块 | 客流计数 |
| `ret_dwell_heatmap.rs` | 同级模块 | 停留热力图 |
| `ret_queue_length.rs` | 同级模块 | 队列长度 |
| `ret_table_turnover.rs` | 同级模块 | 餐桌周转 |

---

## 九、版本历史

- **当前版本**: 基于wifi-densepose-wasm-edge v0.3.0
- **ADR参考**: ADR-041 (Vendor-integrated modules)
- **事件ID分配**: 440-443 (Retail & Hospitality系列)
