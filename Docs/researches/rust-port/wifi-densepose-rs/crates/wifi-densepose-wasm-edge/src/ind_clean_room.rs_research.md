# ind_clean_room.rs 研究文档

## 场景与职责

本模块实现**洁净室监控系统**，属于 ADR-041 Category 5 Industrial（工业与专业应用）模块。主要应用于半导体制造、制药、生物技术等对空气洁净度有严格要求的受控环境。

### 核心应用场景
- **半导体晶圆厂**：监控人员数量防止超量进入，避免扰乱层流气流
- **制药洁净室**：确保符合 ISO 14644 标准的污染控制
- **生物安全实验室**：监控人员流动，维持负压环境稳定性

### 合规标准
- 遵循 ISO 14644 洁净室标准
- 满足 OSHA 工业监控要求

---

## 功能点目的

### 1. 实时 occupancy 计数跟踪
- **目的**：精确统计洁净室内人员数量
- **重要性**：防止超员导致的交叉污染和气流扰动

### 2. 可配置最大 occupancy 限制（默认 4 人）
- **目的**：强制执行洁净室容量上限
- **默认阈值**：4 人（可通过 `with_max_occupancy()` 自定义）

### 3. 湍流运动检测
- **目的**：检测快速移动行为，这类行为会扰乱层流气流
- **原理**：监控 motion energy 是否超过阈值（0.6）

### 4. 周期性合规报告
- **目的**：生成合规率统计，用于审计和质量控制
- **频率**：每 600 帧（约 30 秒 @ 20Hz）

---

## 具体技术实现

### 关键常量定义

```rust
const DEFAULT_MAX_OCCUPANCY: u8 = 4;           // 默认最大 occupancy
const TURBULENT_MOTION_THRESH: f32 = 0.6;      // 湍流运动阈值
const VIOLATION_DEBOUNCE: u8 = 10;             // 违规检测防抖帧数
const TURBULENT_DEBOUNCE: u8 = 3;              // 湍流检测防抖帧数
const COMPLIANCE_REPORT_INTERVAL: u32 = 600;   // 合规报告间隔（~30秒）
const VIOLATION_COOLDOWN: u16 = 200;           // 违规告警冷却（10秒）
const TURBULENT_COOLDOWN: u16 = 100;           // 湍流告警冷却（5秒）
```

### Event ID 分配（520-523 系列）

| Event ID | 常量名 | 含义 |
|----------|--------|------|
| 520 | `EVENT_OCCUPANCY_COUNT` | occupancy 计数变化 |
| 521 | `EVENT_OCCUPANCY_VIOLATION` | occupancy 超限违规 |
| 522 | `EVENT_TURBULENT_MOTION` | 检测到湍流运动 |
| 523 | `EVENT_COMPLIANCE_REPORT` | 周期性合规报告 |

### 核心数据结构

```rust
pub struct CleanRoomMonitor {
    max_occupancy: u8,           // 最大允许 occupancy
    current_count: u8,           // 当前平滑后的人员计数
    prev_count: u8,              // 上次报告计数（用于变化检测）
    violation_debounce: u8,      // 违规防抖计数器
    turbulent_debounce: u8,      // 湍流防抖计数器
    violation_cooldown: u16,     // 违规冷却计时
    turbulent_cooldown: u16,     // 湍流冷却计时
    frame_count: u32,            // 帧计数器
    compliant_frames: u32,       // 合规帧数统计
    occupied_frames: u32,        // 占用帧数统计
    total_violations: u32,       // 总违规事件数
    total_turbulent: u32,        // 总湍流事件数
}
```

### 关键处理流程

#### `process_frame()` 主处理流程

```rust
pub fn process_frame(
    &mut self,
    n_persons: i32,        // 主机报告的人员数量
    presence: i32,         // 主机报告的存在标志
    motion_energy: f32,    // 主机报告的运动能量
) -> &[(i32, f32)]
```

**处理步骤：**

1. **冷却计时递减**
   - 递减 `violation_cooldown` 和 `turbulent_cooldown`

2. **人员计数限幅**
   - 将 `n_persons` 限制在 [0, 255] 范围
   - 防止异常值导致的状态错误

3. **计数变化事件**
   - 如果 `count != prev_count`，发送 `EVENT_OCCUPANCY_COUNT`

4. **Occupancy 违规检测**
   - 条件：`count > max_occupancy`
   - 防抖：需持续 10 帧
   - 冷却：200 帧内不重复告警
   - 事件：`EVENT_OCCUPANCY_VIOLATION`

5. **湍流运动检测**
   - 条件：`motion_energy > 0.6 && presence > 0`
   - 防抖：需持续 3 帧
   - 冷却：100 帧内不重复告警
   - 事件：`EVENT_TURBULENT_MOTION`

6. **周期性合规报告**
   - 每 600 帧计算合规率：`compliant_frames / occupied_frames * 100%`
   - 事件：`EVENT_COMPLIANCE_REPORT`

### 防抖与冷却机制

```rust
// 防抖实现示例（违规检测）
if count > self.max_occupancy {
    self.violation_debounce = self.violation_debounce.saturating_add(1);
    if self.violation_debounce >= VIOLATION_DEBOUNCE
        && self.violation_cooldown == 0
    {
        // 触发告警
        self.violation_cooldown = VIOLATION_COOLDOWN;
    }
} else {
    self.violation_debounce = 0;  // 重置防抖
}
```

---

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ind_clean_room.rs
```

### 模块导出
在 `lib.rs` 中导出：
```rust
// Category 5: Industrial & Specialized (ADR-041, event IDs 500-599)
pub mod ind_clean_room;
```

### Event Type 注册
在 `lib.rs` 的 `event_types` 模块中：
```rust
// ind_clean_room (520-523)
pub const OCCUPANCY_COUNT: i32 = 520;
pub const OCCUPANCY_VIOLATION: i32 = 521;
pub const TURBULENT_MOTION: i32 = 522;
pub const COMPLIANCE_REPORT: i32 = 523;
```

### 关键函数调用路径

```
Host (ESP32) → on_frame() → process_frame(n_persons, presence, motion_energy)
    ↓
返回事件数组 [(event_id, value), ...]
    ↓
Host 通过 csi_emit_event() 发送到云端/本地处理
```

---

## 依赖与外部交互

### 外部依赖
- **libm**: 无（本模块仅使用基本数值运算）

### 主机 API 输入
本模块依赖主机（ESP32 固件）提供的预处理数据：

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `n_persons` | `i32` | 主机人员计数算法 | 检测到的人员数量 |
| `presence` | `i32` | 主机存在检测 | 0/1 存在标志 |
| `motion_energy` | `f32` | 主机运动分析 | 归一化运动能量 |

### 输出事件
通过 `process_frame()` 返回的事件数组，由主机通过 `csi_emit_event()` 发送。

### 模块间依赖
- **无直接依赖**：本模块为独立监控器，不依赖其他 WASM 模块
- **与主机关系**：纯计算模块，所有输入来自主机预处理结果

---

## 风险、边界与改进建议

### 潜在风险

#### 1. 使用 `unsafe` 的静态事件数组
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```
- **风险**：虽然在本单线程 WASM 环境中相对安全，但仍是未定义行为隐患
- **影响**：如果未来支持多线程，可能导致数据竞争

#### 2. 防抖与冷却的硬编码阈值
- **风险**：不同洁净室环境可能需要不同的灵敏度
- **影响**：过于严格的阈值可能导致漏报，过于宽松可能导致误报

#### 3. 人员计数依赖主机算法
- **风险**：如果主机的人员计数算法不准确，本模块的决策也会出错
- **影响**：occupancy 违规检测的可靠性取决于上游数据质量

### 边界条件

| 场景 | 行为 |
|------|------|
| `n_persons < 0` | 截断为 0 |
| `n_persons > 255` | 截断为 255 |
| 空房间（count=0） | 不计入合规统计 |
| 冷却期内违规 | 静默忽略，不重复告警 |
| 帧率非 20Hz | 所有时间相关阈值需要按比例调整 |

### 性能预算
- **目标**：< 2ms 每帧（ADR-041 Category 5 要求）
- **实际**：纯数值运算，无循环，预计 < 0.1ms

### 改进建议

#### 1. 配置化阈值
```rust
pub struct CleanRoomConfig {
    pub max_occupancy: u8,
    pub turbulent_threshold: f32,
    pub violation_debounce: u8,
    pub cooldown_frames: u16,
}
```

#### 2. 消除 `unsafe` 代码
使用小型固定数组返回事件，避免静态可变变量：
```rust
pub fn process_frame(&mut self, ...) -> [(i32, f32); 4] {
    let mut events = [(0, 0.0); 4];
    let mut n_events = 0;
    // ... 填充 events ...
    events[n_events] = (event_id, value);
    events  // 返回数组，由调用者处理有效长度
}
```

#### 3. 添加历史趋势分析
- 记录 occupancy 变化趋势
- 预测高峰期，提前预警

#### 4. 自适应阈值
- 基于历史数据自动调整 `TURBULENT_MOTION_THRESH`
- 适应不同洁净室的正常活动基线

#### 5. 增强测试覆盖
- 添加边界条件测试（如帧率变化场景）
- 添加长时间运行稳定性测试

### 测试覆盖
当前测试包含：
- 初始化状态验证
- 自定义最大 occupancy
- Occupancy 计数变化检测
- 违规检测（超限）
- 正常情况（未超限）
- 湍流运动检测
- 合规报告生成
- 合规率计算

**建议补充**：
- 冷却机制测试
- 防抖边界测试
- 数值截断边界测试
