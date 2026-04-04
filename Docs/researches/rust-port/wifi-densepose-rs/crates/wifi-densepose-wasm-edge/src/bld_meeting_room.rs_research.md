# bld_meeting_room.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位
`bld_meeting_room.rs` 是 ADR-041 Category 3: Smart Building（智能建筑）模块的一部分，专门用于会议室状态跟踪和会议生命周期管理。

### 1.2 核心职责
- 区分真实会议（多人、持续 >5分钟）与短暂占用（路过、单人使用）
- 跟踪会议开始/结束、峰值人数、利用率
- 提供会议室可用性状态
- 生成会议统计数据用于设施管理

### 1.3 状态机生命周期

```
Empty ──[有人进入]──> PreMeeting ──[多人+持续]──> Active
  ^                                              │
  │                                              │
  └────────[清空超时]──────── PostMeeting <──────[所有人离开]
```

| 状态 | 描述 |
|------|------|
| `Empty` | 空闲，可用 |
| `PreMeeting` | 有人进入，等待确认为会议 |
| `Active` | 确认会议进行中 |
| `PostMeeting` | 会议结束，清空期 |

### 1.4 应用场景
- 智能会议室预订系统
- 办公室空间利用率分析
- 会议室自动释放
- 设施管理报告

## 2. 功能点目的

### 2.1 会议判定标准

```rust
const MEETING_MIN_FRAMES: u32 = 6000;    // 5分钟 (20Hz)
const MEETING_MIN_PERSONS: u8 = 2;        // 至少2人
```

**判定逻辑**：
- 单人使用或短暂停留不被视为会议
- 防止误报，提高数据质量

### 2.2 超时机制

```rust
const PRE_MEETING_TIMEOUT: u32 = 3600;    // 3分钟预会议超时
const POST_MEETING_TIMEOUT: u32 = 2400;   // 2分钟会后清空超时
```

**设计 rationale**：
- 预会议超时：单人长时间使用不升级为会议
- 会后超时：允许短暂离开（如取资料）不结束会议

### 2.3 统计数据收集

```rust
pub struct MeetingRoomTracker {
    meeting_count: u32,           // 会议总数
    total_meeting_frames: u32,    // 会议总帧数
    total_frames: u32,            // 总跟踪帧数
    peak_headcount: u8,           // 峰值人数
    // ...
}
```

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct MeetingRoomTracker {
    state: MeetingState,              // 当前状态
    state_frames: u32,                // 当前状态持续帧数
    n_persons: u8,                    // 当前人数
    peak_headcount: u8,               // 峰值人数
    multi_person_frames: u32,         // 多人同时存在帧数
    meeting_count: u32,               // 会议计数
    total_meeting_frames: u32,        // 会议总时长（帧）
    total_frames: u32,                // 总运行帧数
    frame_count: u32,                 // 帧计数器
}
```

### 3.2 状态机实现

**Empty -> PreMeeting**：
```rust
MeetingState::Empty => {
    if is_present {
        self.state = MeetingState::PreMeeting;
        self.state_frames = 0;
        self.peak_headcount = self.n_persons;
        self.multi_person_frames = 0;
    }
}
```

**PreMeeting -> Active**：
```rust
MeetingState::PreMeeting => {
    if !is_present {
        // 人员离开，回到 Empty
        self.state = MeetingState::Empty;
    } else if self.n_persons >= MEETING_MIN_PERSONS
        && self.state_frames >= 60  // 至少3秒多人
    {
        // 确认为会议
        self.state = MeetingState::Active;
        self.meeting_count += 1;
        // 发送 MEETING_START 事件
    } else if self.state_frames >= PRE_MEETING_TIMEOUT {
        // 超时，保持单人使用状态
        if !is_present {
            self.state = MeetingState::Empty;
        }
    }
}
```

**Active -> PostMeeting**：
```rust
MeetingState::Active => {
    self.total_meeting_frames += 1;
    
    if !is_present || self.n_persons == 0 {
        // 所有人离开
        self.state = MeetingState::PostMeeting;
        self.state_frames = 0;
        
        // 发送 MEETING_END 和 PEAK_HEADCOUNT 事件
        let duration_mins = self.total_meeting_frames as f32 / (20.0 * 60.0);
        // ...
    }
}
```

### 3.3 事件输出系统

**事件 ID**（340-343 范围）：

| 事件 | ID | 值含义 |
|------|-----|--------|
| `EVENT_MEETING_START` | 340 | 初始人数 |
| `EVENT_MEETING_END` | 341 | 会议时长（分钟） |
| `EVENT_PEAK_HEADCOUNT` | 342 | 峰值人数 |
| `EVENT_ROOM_AVAILABLE` | 343 | 1.0 = 可用 |

**事件触发时机**：
- `MEETING_START`：进入 Active 状态时
- `MEETING_END`：进入 PostMeeting 状态时
- `PEAK_HEADCOUNT`：会议结束时 + 周期性（Active 状态每 20 帧）
- `ROOM_AVAILABLE`：回到 Empty 状态时

### 3.4 利用率计算

```rust
pub fn utilization_rate(&self) -> f32 {
    if self.total_frames == 0 {
        return 0.0;
    }
    self.total_meeting_frames as f32 / self.total_frames as f32
}
```

**用途**：
- 设施管理报告
- 空间规划决策
- ROI 分析

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── bld_meeting_room.rs        # 本文件
├── lib.rs                     # 模块注册 (行66)
└── vendor_common.rs           # 本模块未直接使用
```

### 4.2 关键代码路径

**初始化**：
```
MeetingRoomTracker::new() -> Self
  └─ 初始状态 Empty，所有计数器归零
```

**主处理循环**：
```
process_frame(presence, n_persons, motion_energy) -> &[(i32, f32)]
  ├─ 更新帧计数
  ├─ 更新峰值人数
  ├─ 更新多人存在帧计数
  ├─ 状态机转换
  ├─ 构建事件
  └─ 返回事件切片
```

**统计查询**：
```
meeting_count() -> u32
utilization_rate() -> f32
peak_headcount() -> u8
```

### 4.3 测试覆盖

| 测试 | 目的 |
|------|------|
| `test_meeting_room_init` | 验证初始状态 |
| `test_empty_to_pre_meeting` | 验证进入预会议状态 |
| `test_pre_meeting_to_active` | 验证会议确认 |
| `test_meeting_end_and_room_available` | 验证会议结束流程 |
| `test_transient_occupancy_not_meeting` | 验证短暂占用过滤 |
| `test_peak_headcount_tracked` | 验证峰值人数跟踪 |
| `test_meeting_events_emitted` | 验证事件发送 |
| `test_utilization_rate` | 验证利用率计算 |

## 5. 依赖与外部交互

### 5.1 外部依赖

**Host API**：
- `csi_get_presence()` - 存在检测
- `csi_get_n_persons()` - 人数统计
- `csi_get_motion_energy()` - 运动能量（预留，当前未使用）

**标准库**：
- 纯 `no_std` 实现
- 无外部 crate 依赖

### 5.2 数据流

```
Host CSI 数据
    │
    ├─ presence ──────┐
    ├─ n_persons ─────┼──> MeetingRoomTracker
    └─ motion_energy ─┘         │
                                v
                    事件 (340-343)
                        │
            ┌───────────┼───────────┐
            v           v           v
      会议开始     会议结束      房间可用
      通知系统     统计时长      释放预订
```

### 5.3 集成点

**与预订系统集成**：
- `MEETING_START` 可触发实际使用确认
- `ROOM_AVAILABLE` 可提前释放会议室预订

**与报表系统集成**：
- `utilization_rate()` 提供空间利用率数据
- `peak_headcount` 支持容量规划

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| R1: 静态事件数组 | `static mut EVENTS[4]` 限制 | 4 个事件足够单次处理 |
| R2: 硬编码阈值 | 5分钟/2人可能不适合所有场景 | 考虑配置化 |
| R3: 人数精度 | 依赖 Host 的人数检测精度 | 文档化假设 |

### 6.2 边界条件

```rust
// 人数处理边界
self.n_persons = if n_persons > 0 { n_persons as u8 } else { 0 };

// 除零保护
if self.total_frames == 0 { return 0.0; }

// 状态帧溢出（u32 足够大，实际不会溢出）
self.state_frames += 1;  // 约 2 年才会溢出 @ 20Hz
```

### 6.3 改进建议

**短期**：
1. **配置化阈值**：
   ```rust
   pub struct MeetingConfig {
       min_duration_secs: u32,
       min_persons: u8,
       pre_meeting_timeout_secs: u32,
       post_meeting_timeout_secs: u32,
   }
   ```

2. **会议主题检测**：结合日历 API 获取会议主题

**中期**：
3. **多会议室管理**：
   ```rust
   pub struct MeetingRoomManager {
       rooms: [MeetingRoomTracker; MAX_ROOMS],
   }
   ```

4. **预测性释放**：基于历史模式预测会议提前结束

5. **匿名热力图**：生成会议室使用热力图（不记录个人身份）

**长期**：
6. **与楼宇自动化集成**：
   - 会议开始时自动调节 HVAC、照明
   - 会议结束时自动关闭设备

7. **健康合规**：COVID-19 后的社交距离监控（人数上限警告）

### 6.4 性能特征

| 指标 | 值 | 备注 |
|------|-----|------|
| 内存占用 | ~48 bytes | 单会议室 |
| 每帧计算 | O(1) | 固定时间 |
| 事件频率 | 变化 | 状态转换时 + 周期性 |
| 数据持久化 | 无 | 内存中统计，需外部持久化 |

### 6.5 与其他 Smart Building 模块对比

| 特性 | HVAC Presence | Lighting Zones | Meeting Room |
|------|---------------|----------------|--------------|
| 复杂度 | 中 | 高 | 中 |
| 状态数 | 4 | 3 × N | 4 |
| 统计功能 | 无 | 无 | 有 |
| 事件类型 | 3 | 3 | 4 |
| 应用场景 | 环境控制 | 照明控制 | 空间管理 |

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/bld_meeting_room.rs*
