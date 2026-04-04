# bld_lighting_zones.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位
`bld_lighting_zones.rs` 是 ADR-041 Category 3: Smart Building（智能建筑）模块的一部分，实现基于空间占用状态的照明分区控制。

### 1.2 核心职责
- 管理最多 4 个空间区域的照明状态
- 根据占用和活动水平自动调节照明（ON/DIM/OFF）
- 实现平滑的状态过渡，避免频繁闪烁
- 提供校准机制以适应不同环境

### 1.3 照明状态定义

| 状态 | 触发条件 | 照明行为 |
|------|----------|----------|
| `On` | 区域占用且活跃 | 100% 亮度 |
| `Dim` | 区域占用但久坐 >10分钟 | 调光模式（如30%） |
| `Off` | 区域空置 >30秒 | 关闭 |

### 1.4 应用场景
- 智能办公室分区照明
- 会议室自动调光
- 走廊感应照明
- 零售店铺区域照明

## 2. 功能点目的

### 2.1 分区策略

```rust
const MAX_ZONES: usize = 4;      // 最大分区数
const MAX_SC: usize = 32;        // 最大子载波数
const N_GROUPS: usize = 8;       // 子载波分组数
```

**分区算法**：
- 将子载波均匀分配到各区域
- 每个区域获得 `n_sc / zone_count` 个子载波
- 通过子载波方差检测区域占用

### 2.2 校准机制

```rust
const BASELINE_FRAMES: u32 = 200;  // 10秒校准期 (20Hz)
```

**校准流程**：
1. 收集 200 帧的环境基线方差
2. 计算每个区域的平均基线方差
3. 后续检测基于与基线的偏差

### 2.3 时序参数

```rust
const DIM_TIMEOUT: u32 = 12000;    // 10分钟久坐调光
const OFF_TIMEOUT: u32 = 600;      // 30秒空置关闭
const EMIT_INTERVAL: u32 = 20;     // 每秒状态报告
```

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 单区域照明状态跟踪
struct ZoneLight {
    state: LightState,           // 当前照明状态
    prev_state: LightState,      // 前一状态（用于转换检测）
    score: f32,                  // EMA 平滑后的方差得分
    baseline_var: f32,           // 校准基线方差
    occupied: bool,              // 是否占用
    active: bool,                // 是否活跃
    sedentary_frames: u32,       // 久坐帧计数
    vacant_frames: u32,          // 空置帧计数
}

/// 照明区域控制器
pub struct LightingZoneController {
    zones: [ZoneLight; MAX_ZONES],
    n_zones: usize,              // 实际激活的区域数
    calib_sum: [f32; MAX_ZONES], // 校准累加器
    calib_count: u32,            // 校准帧计数
    calibrated: bool,            // 校准完成标志
    frame_count: u32,
}
```

### 3.2 方差计算与占用检测

```rust
// 计算单区域方差
let mut mean = 0.0f32;
for i in start..end {
    mean += amplitudes[i];
}
mean /= count;

let mut var = 0.0f32;
for i in start..end {
    let d = amplitudes[i] - mean;
    var += d * d;
}
zone_vars[z] = var / count;
```

**占用检测**（带迟滞）：
```rust
const OCCUPANCY_THRESHOLD: f32 = 0.03;

if self.zones[z].occupied {
    // 已占用时，使用更低阈值防止频繁切换
    self.zones[z].occupied = self.zones[z].score > OCCUPANCY_THRESHOLD * 0.5;
} else {
    // 未占用时，使用正常阈值
    self.zones[z].occupied = self.zones[z].score > OCCUPANCY_THRESHOLD;
}
```

### 3.3 EMA 平滑

```rust
const ALPHA: f32 = 0.12;

// 偏差归一化
let deviation = fabsf(zone_vars[z] - self.zones[z].baseline_var);
let raw_score = if self.zones[z].baseline_var > 0.001 {
    deviation / self.zones[z].baseline_var
} else {
    deviation * 100.0
};

// EMA 平滑
self.zones[z].score = ALPHA * raw_score + (1.0 - ALPHA) * self.zones[z].score;
```

### 3.4 状态机转换

```rust
if self.zones[z].occupied {
    self.zones[z].vacant_frames = 0;
    if self.zones[z].active {
        // 活跃状态 -> On
        self.zones[z].sedentary_frames = 0;
        self.zones[z].state = LightState::On;
    } else {
        // 久坐计时
        self.zones[z].sedentary_frames += 1;
        if self.zones[z].sedentary_frames >= DIM_TIMEOUT {
            self.zones[z].state = LightState::Dim;
        }
    }
} else {
    // 空置处理
    self.zones[z].sedentary_frames = 0;
    self.zones[z].vacant_frames += 1;
    if self.zones[z].vacant_frames >= OFF_TIMEOUT {
        self.zones[z].state = LightState::Off;
    }
}
```

### 3.5 事件输出

**事件 ID**（320-322 范围）：

| 事件 | ID | 值编码 |
|------|-----|--------|
| `EVENT_LIGHT_ON` | 320 | zone_id + confidence |
| `EVENT_LIGHT_DIM` | 321 | zone_id + confidence |
| `EVENT_LIGHT_OFF` | 322 | zone_id + confidence |

**事件触发策略**：
1. **即时触发**：状态转换时立即发送
2. **周期性报告**：每 EMIT_INTERVAL 帧发送所有区域状态

```rust
// 状态转换即时事件
if self.zones[z].state != self.zones[z].prev_state {
    EVENTS[n_events] = (event_id, z as f32);
}

// 周期性事件（带置信度）
let val = z as f32 + self.zones[z].score.min(0.99);
```

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── bld_lighting_zones.rs      # 本文件
├── lib.rs                     # 模块注册 (行64)
└── vendor_common.rs           # 本模块未直接使用
```

### 4.2 关键代码路径

**初始化**：
```
LightingZoneController::new() -> Self
  └─ 初始化所有区域为 Off 状态
```

**主处理循环**：
```
process_frame(amplitudes, motion_energy) -> &[(i32, f32)]
  ├─ 计算每区域方差
  ├─ 校准阶段处理（如未校准）
  ├─ 占用检测（带迟滞）
  ├─ 活动水平判断
  ├─ 状态机更新
  ├─ 事件构建（转换 + 周期性）
  └─ 返回事件切片
```

**查询接口**：
```
zone_state(zone_id) -> LightState
n_zones() -> usize
is_calibrated() -> bool
```

### 4.3 测试覆盖

| 测试 | 目的 |
|------|------|
| `test_lighting_init` | 验证初始状态 |
| `test_calibration` | 验证校准流程 |
| `test_light_on_with_occupancy` | 验证占用触发开灯 |
| `test_light_dim_after_sedentary_timeout` | 验证久坐调光 |
| `test_light_off_after_vacancy` | 验证空置关灯 |
| `test_transition_events_emitted` | 验证转换事件 |
| `test_short_input_returns_empty` | 验证短输入处理 |

## 5. 依赖与外部交互

### 5.1 外部依赖

**Host API**：
- `csi_get_presence()` - 存在检测（间接使用）
- `csi_get_motion_energy()` - 运动能量
- `csi_get_variance()` - 方差数据

**外部 crate**：
```rust
use libm::fabsf;  // 浮点绝对值
```

### 5.2 数据流

```
Host CSI 数据
    │
    ├─ amplitudes[] ──> 区域方差计算
    └─ motion_energy ──> 活动水平判断
            │
            v
    LightingZoneController
            │
            v
    事件 (320-322) ──> Host 照明控制系统
```

### 5.3 模块关系

```
bld_lighting_zones.rs
  ├─ 与 bld_hvac_presence.rs 平行（同属 Smart Building）
  ├─ 与 bld_meeting_room.rs 互补（会议室专用 vs 通用照明）
  └─ 依赖 libm::fabsf
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| R1: 校准依赖 | 需要安静环境进行初始校准 | 提供手动校准触发和超时机制 |
| R2: 静态事件数组 | `static mut EVENTS[8]` 限制最大事件数 | 8 个事件足够（4区域 × 2事件类型） |
| R3: 硬编码分区 | 区域数量固定为 4 | 使用 const generic 支持配置 |

### 6.2 边界条件

```rust
// 最小子载波检查
if n_sc < 4 {
    return &[];  // 输入太短，无法分区
}

// 区域数计算
let zone_count = (n_sc / 4).min(MAX_ZONES).max(1);

// EMA 除零保护
if self.zones[z].baseline_var > 0.001 {
    deviation / self.zones[z].baseline_var
} else {
    deviation * 100.0
}
```

### 6.3 改进建议

**短期**：
1. **动态阈值**：根据环境噪声自适应调整 `OCCUPANCY_THRESHOLD`
2. **渐变调光**：增加调光过渡时间，避免突兀变化
   ```rust
   const DIM_TRANSITION_FRAMES: u32 = 60;  // 3秒渐变
   ```

3. **日光感应**：结合环境光传感器调整调光水平

**中期**：
4. **场景模式**：支持预设场景（会议、演示、清洁等）
   ```rust
   pub enum LightingScene {
       Normal, Meeting, Presentation, Cleaning,
   }
   ```

5. **人员追踪集成**：与人员定位系统结合，实现跟随照明

**长期**：
6. **能耗报告**：统计各区域照明能耗，生成报告
7. **预测性控制**：学习人员行为模式，提前调节

### 6.4 性能特征

| 指标 | 值 | 备注 |
|------|-----|------|
| 内存占用 | ~400 bytes | 4区域 × 约100 bytes |
| 每帧计算 | O(n_sc) | 与子载波数线性相关 |
| 校准时间 | 10秒 | 200帧 @ 20Hz |
| 响应延迟 | 0.5-30秒 | 占用检测到状态改变 |

### 6.5 与 HVAC 模块对比

| 特性 | HVAC Presence | Lighting Zones |
|------|---------------|----------------|
| 区域数 | 1 | 最多 4 |
| 状态数 | 4 | 3 |
| 校准 | 无 | 有（10秒） |
| 事件频率 | 1 Hz | 1 Hz + 即时 |
| 延迟 | 10s-5min | 0.5s-10min |

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/bld_lighting_zones.rs*
