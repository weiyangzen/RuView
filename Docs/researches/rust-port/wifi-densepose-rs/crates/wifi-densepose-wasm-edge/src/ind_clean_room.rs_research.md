# ind_clean_room.rs 研究文档

## 场景与职责

本模块实现**洁净室监控**功能，属于 ADR-041 Category 5 Industrial 模块（Event IDs 520-523）。主要应用于半导体制造、制药、生物实验室等需要严格控制污染的环境。

### 核心监控目标
1. **人员数量追踪**：实时统计洁净室内人员数量
2. **最大容量管控**：可配置的最大容纳人数（默认4人），防止过度拥挤
3. **湍流运动检测**：检测快速移动（扰乱层流气流），洁净室要求动作缓慢、谨慎
4. **合规性报告**：定期生成合规率统计报告

### 性能预算
- **预算等级**：L (< 2 ms per frame)
- **帧率**：20 Hz（每帧50ms处理窗口）

---

## 功能点目的

### 1. 实时人数统计 (EVENT_OCCUPANCY_COUNT = 520)
- 追踪当前洁净室内人员数量变化
- 当人数发生变化时触发事件

### 2. 超员违规检测 (EVENT_OCCUPANCY_VIOLATION = 521)
- 当人数超过 `max_occupancy` 阈值时触发
- 使用防抖机制（10帧）避免误报
- 触发后进入冷却期（200帧 ≈ 10秒）防止事件洪泛

### 3. 湍流运动检测 (EVENT_TURBULENT_MOTION = 522)
- 检测 `motion_energy > 0.6` 的快速移动
- 洁净室标准要求动作缓慢以避免扰乱层流
- 防抖3帧，冷却100帧

### 4. 合规性报告 (EVENT_COMPLIANCE_REPORT = 523)
- 每600帧（约30秒）生成一次合规率报告
- 计算公式：`compliant_frames / occupied_frames * 100%`
- 用于ISO 14644标准合规审计

---

## 具体技术实现

### 关键常量定义

```rust
const DEFAULT_MAX_OCCUPANCY: u8 = 4;           // 默认最大容纳人数
const TURBULENT_MOTION_THRESH: f32 = 0.6;      // 湍流运动能量阈值
const VIOLATION_DEBOUNCE: u8 = 10;             // 违规检测防抖帧数
const TURBULENT_DEBOUNCE: u8 = 3;              // 湍流检测防抖帧数
const COMPLIANCE_REPORT_INTERVAL: u32 = 600;   // 合规报告间隔（30秒@20Hz）
const VIOLATION_COOLDOWN: u16 = 200;           // 违规冷却帧数（10秒）
const TURBULENT_COOLDOWN: u16 = 100;           // 湍流冷却帧数（5秒）
```

### 核心数据结构

```rust
pub struct CleanRoomMonitor {
    max_occupancy: u8,           // 最大允许人数
    current_count: u8,           // 当前人数
    prev_count: u8,              // 上一帧人数（用于变化检测）
    violation_debounce: u8,      // 违规防抖计数器
    turbulent_debounce: u8,      // 湍流防抖计数器
    violation_cooldown: u16,     // 违规冷却计数器
    turbulent_cooldown: u16,     // 湍流冷却计数器
    frame_count: u32,            // 帧计数器
    compliant_frames: u32,       // 合规帧数统计
    occupied_frames: u32,        // 占用帧数统计
    total_violations: u32,       // 总违规次数
    total_turbulent: u32,        // 总湍流事件次数
}
```

### 关键处理流程

#### process_frame 主流程

```rust
pub fn process_frame(
    &mut self,
    n_persons: i32,          // 主机报告的人数
    presence: i32,           // 主机报告的存在标志
    motion_energy: f32,      // 主机报告的运动能量
) -> &[(i32, f32)]          // 返回事件数组
```

**处理步骤**：

1. **帧计数与冷却更新**
   - 递增 `frame_count`
   - 递减 `violation_cooldown` 和 `turbulent_cooldown`

2. **人数边界处理**
   - 将 `n_persons` 限制在 0-255 范围
   - 更新 `current_count` 和 `prev_count`

3. **合规性统计**
   - 如果 `count > 0`，递增 `occupied_frames`
   - 如果 `count <= max_occupancy`，递增 `compliant_frames`

4. **事件生成**（最多4个事件）
   - **人数变化事件**：当 `count != prev_count`
   - **超员违规事件**：当 `count > max_occupancy` 且防抖/冷却条件满足
   - **湍流运动事件**：当 `motion_energy > TURBULENT_MOTION_THRESH` 且防抖/冷却条件满足
   - **合规报告事件**：每600帧触发一次

### 防抖与冷却机制

```rust
// 超员违规检测逻辑
if count > self.max_occupancy {
    self.violation_debounce = self.violation_debounce.saturating_add(1);
    if self.violation_debounce >= VIOLATION_DEBOUNCE
        && self.violation_cooldown == 0
    {
        // 触发违规事件
        self.violation_cooldown = VIOLATION_COOLDOWN;
    }
} else {
    self.violation_debounce = 0;  // 重置防抖
}
```

---

## 关键代码路径与文件引用

### 本文件内关键路径

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 常量定义 | 14-40 | 所有阈值和事件ID |
| 结构体定义 | 43-68 | CleanRoomMonitor 字段 |
| new() | 70-86 | 默认构造函数 |
| with_max_occupancy() | 88-104 | 自定义容量构造函数 |
| process_frame() | 114-204 | 主处理逻辑 |
| 辅助方法 | 206-233 | 状态查询方法 |
| 单元测试 | 235-359 | 8个测试用例 |

### 事件ID定义

```rust
pub const EVENT_OCCUPANCY_COUNT: i32 = 520;
pub const EVENT_OCCUPANCY_VIOLATION: i32 = 521;
pub const EVENT_TURBULENT_MOTION: i32 = 522;
pub const EVENT_COMPLIANCE_REPORT: i32 = 523;
```

### 测试覆盖

| 测试用例 | 行号 | 验证功能 |
|----------|------|----------|
| test_init_state | 239-246 | 初始状态验证 |
| test_custom_max_occupancy | 248-252 | 自定义容量 |
| test_occupancy_count_change | 254-269 | 人数变化检测 |
| test_occupancy_violation | 271-289 | 超员违规检测 |
| test_no_violation_under_limit | 291-302 | 正常情况无违规 |
| test_turbulent_motion | 304-321 | 湍流运动检测 |
| test_compliance_report | 323-340 | 合规报告生成 |
| test_compliance_degrades_with_violations | 342-358 | 合规率计算 |

---

## 依赖与外部交互

### 输入依赖（Host API）

本模块依赖主机（ESP32固件）提供的以下数据：

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| n_persons | i32 | csi_get_n_persons() | 检测到的人数 |
| presence | i32 | csi_get_presence() | 存在标志（0/1） |
| motion_energy | f32 | csi_get_motion_energy() | 运动能量值 |

### 输出事件

通过 `process_frame` 返回 `&[(i32, f32)]` 事件数组，由主机通过 `csi_emit_event` 发送。

### 模块依赖

- **无外部模块依赖**：纯自包含实现，仅使用 `core` 标准库
- **no_std 兼容**：可在嵌入式环境运行

### 与 lib.rs 的关系

```rust
// lib.rs 第77-79行
pub mod ind_clean_room;
```

事件ID在 `lib.rs` 的 `event_types` 模块中重复定义：
```rust
// lib.rs 第329-333行
pub const OCCUPANCY_COUNT: i32 = 520;
pub const OCCUPANCY_VIOLATION: i32 = 521;
pub const TURBULENT_MOTION: i32 = 522;
pub const COMPLIANCE_REPORT: i32 = 523;
```

---

## 风险、边界与改进建议

### 潜在风险

1. **unsafe 代码使用**
   - 使用 `static mut EVENTS` 数组返回事件（第149行）
   - 风险：虽然在本单线程WASM环境中相对安全，但存在潜在的并发问题
   - 建议：考虑使用 `core::cell::Cell` 或重构为返回固定大小数组

2. **整数溢出处理**
   - 使用 `saturating_add` 处理防抖计数器，但 `frame_count` 可能溢出
   - 建议：考虑添加 `frame_count` 溢出处理或文档说明

3. **输入验证**
   - `n_persons` 仅做简单边界检查（<0 和 >255）
   - 不验证输入数据的合理性（如突然从0跳到100）

### 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| n_persons < 0 | 视为0 | 合理 |
| n_persons > 255 | 视为255 | 合理 |
| motion_energy 为 NaN/Inf | 未处理 | 添加异常值检查 |
| 长时间运行（frame_count溢出） | 未处理 | 添加重置逻辑 |

### 改进建议

1. **配置持久化**
   - 当前 `max_occupancy` 仅在构造时设置
   - 建议：支持运行时通过 Host API 动态调整

2. **历史数据记录**
   - 当前仅记录总计数，不保留时间序列
   - 建议：添加环形缓冲区存储历史合规率趋势

3. **多区域支持**
   - 当前仅支持单区域监控
   - 建议：支持多洁净室区域独立监控

4. **阈值自适应**
   - 湍流阈值固定为0.6
   - 建议：基于历史数据自适应调整阈值

5. **事件优先级**
   - 当前事件按固定顺序生成，可能丢弃重要事件
   - 建议：添加事件优先级队列，确保违规事件优先发送

### 性能优化

- 当前实现已满足 <2ms 预算
- 可进一步优化：使用位运算替代部分除法运算（合规率计算）

### 标准合规

- 当前实现参考 ISO 14644 标准
- 建议：添加与具体ISO等级（如ISO 5、ISO 7）的映射配置
