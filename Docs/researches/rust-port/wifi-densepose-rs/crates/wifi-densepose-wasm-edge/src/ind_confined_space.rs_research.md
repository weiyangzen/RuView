# ind_confined_space.rs 研究文档

## 场景与职责

本模块实现**密闭空间监控**功能，属于 ADR-041 Category 5 Industrial 模块（Event IDs 510-514）。主要用于满足 OSHA（美国职业安全与健康管理局）密闭空间监控要求，适用于储罐、人孔、船舱等危险密闭环境。

### 核心监控目标
1. **人员进出检测**：通过存在状态转换检测工人进入/离开密闭空间
2. **持续呼吸确认**："生命迹象"监控，确保工人仍在呼吸
3. **紧急救援警报**：当呼吸停止超过15秒时触发提取警报
4. **静止警报**：当所有运动停止超过60秒时触发（可能失去意识）

### 性能预算
- **预算等级**：L (< 2 ms per frame)
- **帧率**：20 Hz（每帧50ms处理窗口）

### OSHA 合规映射
| 功能 | OSHA 要求 | 实现方式 |
|------|-----------|----------|
| 进入/退出记录 | 人员追踪 | EVENT_WORKER_ENTRY/EXIT |
| 持续监控 | 定期确认 | EVENT_BREATHING_OK |
| 紧急响应 | 快速救援 | EVENT_EXTRACTION_ALERT (15s) |
| 失去意识检测 | 无响应检测 | EVENT_IMMOBILE_ALERT (60s) |

---

## 功能点目的

### 1. 工人进入检测 (EVENT_WORKER_ENTRY = 510)
- 当检测到工人进入密闭空间时触发
- 使用10帧防抖避免误报
- 重置所有监控状态（呼吸、运动计时器）

### 2. 工人离开检测 (EVENT_WORKER_EXIT = 511)
- 当检测到工人离开密闭空间时触发
- 清除所有警报状态
- 停止生命体征监控

### 3. 呼吸正常确认 (EVENT_BREATHING_OK = 512)
- 每100帧（约5秒）周期性报告
- 确认工人呼吸频率在有效范围（>= 4 BPM）
- 用于证明持续监控

### 4. 紧急提取警报 (EVENT_EXTRACTION_ALERT = 513)
- 当呼吸停止超过15秒（300帧@20Hz）时触发
- 最高优先级安全警报
- 触发后设置标志防止重复警报

### 5. 静止警报 (EVENT_IMMOBILE_ALERT = 514)
- 当运动停止超过60秒（1200帧@20Hz）时触发
- 可能表示工人失去意识或受伤
- 与呼吸警报独立（保持呼吸但无运动）

---

## 具体技术实现

### 关键常量定义

```rust
const BREATHING_CEASE_FRAMES: u32 = 300;      // 15秒呼吸停止阈值
const IMMOBILE_FRAMES: u32 = 1200;            // 60秒静止阈值
const MIN_BREATHING_BPM: f32 = 4.0;           // 最小有效呼吸频率
const MIN_MOTION_ENERGY: f32 = 0.02;          // 最小运动能量阈值
const ENTRY_EXIT_DEBOUNCE: u8 = 10;           // 进出检测防抖帧数
const BREATHING_REPORT_INTERVAL: u32 = 100;   // 呼吸报告间隔（5秒）
const MIN_PRESENCE_VAR: f32 = 0.005;          // 最小存在方差（排除噪声）
```

### 核心数据结构

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum WorkerState {
    Empty,            // 无工人在空间内
    Present,          // 工人存在，生命体征正常
    BreathingCeased,  // 工人存在但无呼吸（危险）
    Immobile,         // 工人存在但完全静止（危险）
}

pub struct ConfinedSpaceMonitor {
    state: WorkerState,              // 当前工人状态
    present_count: u8,               // 连续存在帧计数（防抖）
    absent_count: u8,                // 连续不存在帧计数（防抖）
    worker_inside: bool,             // 防抖后的工人存在状态
    no_breathing_frames: u32,        // 无呼吸帧计数
    no_motion_frames: u32,           // 无运动帧计数
    frame_count: u32,                // 帧计数器
    last_breathing_bpm: f32,         // 最后报告的呼吸频率
    extraction_alerted: bool,        // 已触发提取警报标志
    immobile_alerted: bool,          // 已触发静止警报标志
}
```

### 状态机转换

```
                    ┌─────────────┐
     检测到存在10帧  │   Empty     │  检测不到10帧
    ┌───────────────│   (空闲)    │◄──────────────┐
    │               └──────┬──────┘               │
    │                      │                      │
    ▼                      │ 进入事件             │ 离开事件
┌─────────┐                │                      │
│ Present │◄───────────────┘                      │
│(正常)   │──────────────────┐                    │
└───┬─────┘                  │                    │
    │                        │                    │
    │ 呼吸停止300帧          │ 运动恢复           │
    ▼                        │                    │
┌──────────────┐             │                    │
│BreathingCeased│────────────┘                    │
│(呼吸停止)      │                                │
└──────────────┘                                  │
                                                  │
    运动停止1200帧                                  │
    ┌─────────────────────────────────────────────┘
    ▼
┌──────────┐
│ Immobile │───────────────────────────────────────┐
│ (静止)    │                                      │
└──────────┘                                      │
    ▲                                             │
    └─────────────────────────────────────────────┘
```

### 关键处理流程

#### process_frame 主流程

```rust
pub fn process_frame(
    &mut self,
    presence: i32,           // 主机报告的存在标志
    breathing_bpm: f32,      // 主机报告的呼吸频率
    motion_energy: f32,      // 主机报告的运动能量
    variance: f32,           // 平均CSI方差
) -> &[(i32, f32)]
```

**处理步骤**：

1. **防抖存在检测**
   ```rust
   let raw_present = presence > 0 && variance > MIN_PRESENCE_VAR;
   
   if raw_present {
       self.present_count = self.present_count.saturating_add(1);
       self.absent_count = 0;
   } else {
       self.absent_count = self.absent_count.saturating_add(1);
       self.present_count = 0;
   }
   ```

2. **状态转换检测**
   - `present_count >= 10` → 设置 `worker_inside = true`，触发 ENTRY 事件
   - `absent_count >= 10` → 设置 `worker_inside = false`，触发 EXIT 事件

3. **生命体征监控**（仅当 `worker_inside = true`）
   - **呼吸检查**：`breathing_bpm >= 4.0` 重置 `no_breathing_frames`
   - **运动检查**：`motion_energy > 0.02` 重置 `no_motion_frames`
   - **周期性报告**：每100帧发送 BREATHING_OK 事件

4. **紧急警报检测**
   - **提取警报**：`no_breathing_frames >= 300` 且未警报过
   - **静止警报**：`no_motion_frames >= 1200` 且未警报过

### 状态恢复机制

```rust
// 呼吸恢复
if breathing_bpm >= MIN_BREATHING_BPM {
    self.no_breathing_frames = 0;
    self.extraction_alerted = false;
    if self.state == WorkerState::BreathingCeased {
        self.state = WorkerState::Present;  // 恢复正常
    }
}

// 运动恢复
if motion_energy > MIN_MOTION_ENERGY {
    self.no_motion_frames = 0;
    self.immobile_alerted = false;
    if self.state == WorkerState::Immobile {
        self.state = WorkerState::Present;  // 恢复正常
    }
}
```

---

## 关键代码路径与文件引用

### 本文件内关键路径

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 常量定义 | 14-41 | 所有阈值和事件ID |
| WorkerState 枚举 | 44-54 | 工人状态定义 |
| 结构体定义 | 57-77 | ConfinedSpaceMonitor 字段 |
| new() | 79-93 | 构造函数 |
| process_frame() | 104-218 | 主处理逻辑 |
| 辅助方法 | 220-238 | 状态查询方法 |
| 单元测试 | 241-380 | 9个测试用例 |

### 事件ID定义

```rust
pub const EVENT_WORKER_ENTRY: i32 = 510;
pub const EVENT_WORKER_EXIT: i32 = 511;
pub const EVENT_BREATHING_OK: i32 = 512;
pub const EVENT_EXTRACTION_ALERT: i32 = 513;
pub const EVENT_IMMOBILE_ALERT: i32 = 514;
```

### 测试覆盖

| 测试用例 | 行号 | 验证功能 |
|----------|------|----------|
| test_init_state | 245-251 | 初始状态验证 |
| test_worker_entry | 253-270 | 进入检测 |
| test_worker_exit | 272-296 | 离开检测 |
| test_breathing_ok_periodic | 298-315 | 周期性呼吸确认 |
| test_extraction_alert_no_breathing | 317-340 | 无呼吸提取警报 |
| test_immobile_alert | 342-364 | 静止警报 |
| test_no_alert_when_empty | 366-379 | 无人时不触发警报 |

---

## 依赖与外部交互

### 输入依赖（Host API）

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| presence | i32 | csi_get_presence() | 存在标志（0/1） |
| breathing_bpm | f32 | csi_get_bpm_breathing() | 呼吸频率（BPM） |
| motion_energy | f32 | csi_get_motion_energy() | 运动能量值 |
| variance | f32 | csi_get_variance() | CSI方差 |

### 输出事件

通过 `process_frame` 返回 `&[(i32, f32)]` 事件数组。

### 模块依赖

- **无外部模块依赖**：纯自包含实现
- **no_std 兼容**：使用 `core` 标准库

### 与 lib.rs 的关系

```rust
// lib.rs 第78行
pub mod ind_confined_space;
```

事件ID在 `lib.rs` 的 `event_types` 模块中定义：
```rust
// lib.rs 第322-327行
pub const WORKER_ENTRY: i32 = 510;
pub const WORKER_EXIT: i32 = 511;
pub const BREATHING_OK: i32 = 512;
pub const EXTRACTION_ALERT: i32 = 513;
pub const IMMOBILE_ALERT: i32 = 514;
```

---

## 风险、边界与改进建议

### 潜在风险

1. **unsafe 代码使用**
   - 使用 `static mut EVENTS` 数组返回事件（第113行）
   - 风险：潜在的并发安全问题
   - 缓解：WASM单线程环境相对安全

2. **呼吸检测依赖**
   - 依赖主机提供的 `breathing_bpm` 数据
   - 如果主机算法失效，本模块无法独立检测
   - 建议：添加备用检测逻辑（如原始CSI变化）

3. **时间精度**
   - 假设固定20Hz帧率计算时间
   - 实际帧率波动会导致时间阈值偏差
   - 建议：使用 `csi_get_timestamp()` 获取实际时间

### 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| breathing_bpm = 0 | 视为无呼吸 | 合理 |
| motion_energy 极小 | 视为静止 | 合理 |
| variance < 0.005 | 视为噪声/无人 | 合理 |
| 快速进出（<10帧） | 不检测 | 可能遗漏 |

### 改进建议

1. **多工人支持**
   - 当前仅支持单工人监控
   - 建议：扩展为支持多工人独立追踪

2. **预测性警报**
   - 当前仅在阈值触发后警报
   - 建议：添加趋势分析，预测性警报（如呼吸逐渐减弱）

3. **环境自适应**
   - 固定阈值可能不适用于所有环境
   - 建议：基于历史数据自适应调整 `MIN_MOTION_ENERGY`

4. **通信冗余**
   - 关键安全警报应确保送达
   - 建议：添加警报确认机制和重试逻辑

5. **数据记录**
   - 当前不保留历史数据
   - 建议：添加环形缓冲区记录关键事件时间线

6. **OSHA 报告生成**
   - 建议：添加自动OSHA合规报告导出功能

### 安全增强

1. **双因素确认**
   - 呼吸停止 + CSI信号变化双重确认
   - 减少误报率

2. **分级警报**
   - 预警（呼吸减慢）→ 警报（呼吸停止）
   - 给救援人员更多响应时间

### 性能优化

- 当前实现满足 <2ms 预算
- 可优化：状态机使用枚举而非布尔标志组合
