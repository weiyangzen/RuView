# ret_table_turnover.rs 深度研究文档

## 1. 场景与职责

### 1.1 业务场景
`ret_table_turnover.rs` 实现的是**餐厅/酒店餐桌周转率追踪**模块，属于 ADR-041 Category 4: Retail & Hospitality（零售与酒店业）类别。该模块专为 ESP32 节点设计的单桌感应区域场景，通过 WiFi CSI（Channel State Information）信号分析来追踪餐桌状态变化。

### 1.2 核心职责
- **餐桌状态追踪**：监控餐桌从空桌→就座→用餐→离开→空桌的完整生命周期
- **周转事件检测**：检测顾客就座、离开、餐桌可用等关键事件
- **周转率统计**：计算每小时餐桌周转次数，为餐厅运营提供数据支持
- **用餐时长记录**：追踪每桌顾客的用餐持续时间

### 1.3 事件定义（430系列）
| 事件ID | 事件名称 | 说明 |
|--------|----------|------|
| 430 | TABLE_SEATED | 有人就座 |
| 431 | TABLE_VACATED | 餐桌已清空 |
| 432 | TABLE_AVAILABLE | 餐桌已清洁/可用（离开后冷却期结束）|
| 433 | TURNOVER_RATE | 每小时周转率（滚动计算）|

---

## 2. 功能点目的

### 2.1 状态机设计
模块采用五状态状态机管理餐桌生命周期：

```
Empty ──(检测到 presence)──> Seating ──(确认 debounce)──> Eating
  ^                                                            │
  │                                                            │
  └──(cooldown 结束)── Cooldown <──(确认离开)── Departing <────┘
```

**状态说明**：
- **Empty**：餐桌空闲，等待客人
- **Seating**：检测到 presence，正在确认就座（实际逻辑中直接转入 Eating）
- **Eating**：客人正在用餐（低 motion，持续 presence）
- **Departing**：客人正在离开（高 motion，presence 下降）
- **Cooldown**：餐桌已清空，进入清洁冷却期

### 2.2 防抖机制
| 参数 | 帧数 | 时间（@20Hz）| 用途 |
|------|------|--------------|------|
| SEATED_DEBOUNCE_FRAMES | 40 | ~2秒 | 就座确认防抖 |
| VACATED_DEBOUNCE_FRAMES | 100 | ~5秒 | 离开确认防抖（避免短暂离开误判）|
| AVAILABLE_COOLDOWN_FRAMES | 600 | ~30秒 | 清洁冷却期 |

### 2.3 用餐行为检测
- **Eating 状态判定**：motion_energy < 0.1（低运动能量表示 settled）
- **Departing 状态判定**：motion_energy > 0.3 且 n_persons < peak_persons（高运动+人数减少）

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 餐桌状态枚举
pub enum TableState {
    Empty,      // 空闲
    Seating,    // 正在就座（过渡状态）
    Eating,     // 用餐中
    Departing,  // 正在离开
    Cooldown,   // 清洁冷却
}

/// 餐桌周转追踪器
pub struct TableTurnoverTracker {
    state: TableState,                    // 当前状态
    motion_ema: Ema,                      // 运动能量平滑（alpha=0.15）
    presence_frames: u32,                 // 连续 presence 帧计数
    absence_frames: u32,                  // 连续 absence 帧计数
    session_frames: u32,                  // 当前用餐会话帧数
    cooldown_counter: u32,                // 冷却期计数器
    frame_count: u32,                     // 总帧计数
    total_turnovers: u32,                 // 总周转次数
    turnover_timestamps: [u32; 50],       // 周转时间戳环形缓冲区
    turnover_count: usize,                // 有效时间戳数量
    turnover_idx: usize,                  // 环形缓冲区索引
    peak_persons: i32,                    // 会话期间峰值人数
}
```

### 3.2 关键流程

#### 3.2.1 主处理流程（process_frame）
```rust
pub fn process_frame(&mut self, presence: i32, motion_energy: f32, n_persons: i32) 
    -> &[(i32, f32)]
```

**输入参数**：
- `presence`: 主机 presence 标志（0=无人，1+=有人）
- `motion_energy`: 聚合运动能量
- `n_persons`: 估计人数

**处理步骤**：
1. 帧计数器递增
2. 计算 presence 状态和 smooth motion
3. 根据当前状态执行对应逻辑
4. 检查周期性周转率报告（每6000帧=5分钟）
5. 返回事件数组

#### 3.2.2 状态转换逻辑

**Empty → Eating**：
```rust
if is_present {
    self.presence_frames += 1;
    if self.presence_frames >= SEATED_DEBOUNCE_FRAMES {
        self.state = TableState::Eating;
        self.session_frames = 0;
        self.peak_persons = n;
        // 发送 TABLE_SEATED 事件
    }
}
```

**Eating → Cooldown**：
```rust
if !is_present {
    self.absence_frames += 1;
    if self.absence_frames >= VACATED_DEBOUNCE_FRAMES {
        self.state = TableState::Cooldown;
        self.cooldown_counter = AVAILABLE_COOLDOWN_FRAMES;
        self.total_turnovers += 1;
        // 记录周转时间戳，发送 TABLE_VACATED 事件
    }
}
```

**Eating → Departing → Eating（回退）**：
```rust
// 检测到高运动但仍有 presence
if smoothed_motion > ACTIVE_MOTION_THRESH && n < self.peak_persons {
    self.state = TableState::Departing;
}
// 如果 motion 重新 settle，回到 Eating
if smoothed_motion < EATING_MOTION_THRESH {
    self.state = TableState::Eating;
}
```

#### 3.2.3 周转率计算
```rust
pub fn turnover_rate(&self) -> f32 {
    // 计算最近1小时内的周转次数
    let window_start = if self.frame_count > TURNOVER_WINDOW_FRAMES {
        self.frame_count - TURNOVER_WINDOW_FRAMES
    } else { 0 };
    
    // 统计窗口内的时间戳数量
    let count = turnover_timestamps.iter()
        .filter(|&&ts| ts >= window_start)
        .count();
    
    // 转换为每小时速率
    count as f32 / window_hours
}
```

### 3.3 使用的外部组件

**Ema（指数移动平均）**：
- 来自 `vendor_common::Ema`
- 用于平滑 motion_energy，alpha = 0.15
- 减少瞬时噪声对状态判断的影响

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── ret_table_turnover.rs      # 本文件
├── vendor_common.rs            # Ema 定义
└── lib.rs                      # 模块导出
```

### 4.2 关键代码片段

**事件定义**（行17-22）：
```rust
pub const EVENT_TABLE_SEATED: i32 = 430;
pub const EVENT_TABLE_VACATED: i32 = 431;
pub const EVENT_TABLE_AVAILABLE: i32 = 432;
pub const EVENT_TURNOVER_RATE: i32 = 433;
```

**状态机核心**（行149-298）：
- 使用 `match self.state` 实现状态分发
- 每个 arm 处理特定状态的逻辑和转换

**事件返回机制**（行146-147, 311）：
```rust
static mut EVENTS: [(i32, f32); MAX_EVENTS] = [(0, 0.0); MAX_EVENTS];
// ... 填充事件 ...
unsafe { &EVENTS[..ne] }
```
使用静态可变数组避免堆分配，符合 no_std 环境要求。

### 4.3 测试覆盖
测试模块（行366-533）包含8个测试用例：
- `test_init_state`: 初始状态验证
- `test_seated_after_debounce`: 就座防抖测试
- `test_vacated_after_absence`: 离开检测测试
- `test_available_after_cooldown`: 冷却期测试
- `test_brief_absence_doesnt_vacate`: 短暂离开不触发离开事件
- `test_turnover_rate_computation`: 周转率计算测试
- `test_session_duration`: 用餐时长记录测试
- `test_negative_inputs`: 负输入处理测试

---

## 5. 依赖与外部交互

### 5.1 内部依赖
| 依赖项 | 来源 | 用途 |
|--------|------|------|
| `crate::vendor_common::Ema` | vendor_common.rs | 运动能量平滑 |

### 5.2 外部输入（Host API）
模块期望从 ESP32 主机接收以下信号：
- `presence`: 人员存在检测标志
- `motion_energy`: 运动能量值
- `n_persons`: 估计人数

### 5.3 编译配置
- **目标平台**: `wasm32-unknown-unknown`
- **crate-type**: `cdylib`, `rlib`
- **关键特性**: `no_std` 兼容（默认启用）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 静态变量使用（Unsafe）
```rust
static mut EVENTS: [(i32, f32); MAX_EVENTS] = [(0, 0.0); MAX_EVENTS];
```
- **风险**: 使用 `static mut` 和 `unsafe` 代码块
- **影响**: 单线程 WASM 环境安全，但代码审查需要特别注意
- **缓解**: 确保 WASM 运行时单线程执行

#### 6.1.2 状态机竞争条件
- **风险**: 快速连续的状态变化可能导致事件丢失
- **场景**: 顾客快速就座→离开→就座
- **影响**: 可能丢失中间状态事件

#### 6.1.3 阈值硬编码
- **风险**: 所有阈值（0.1, 0.3, 2秒, 5秒等）都是编译时常量
- **影响**: 不同餐厅环境（快餐厅vs西餐厅）可能需要不同参数

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 负输入值 | 通过 `n_persons < 0 { 0 }` 处理，不会 panic |
| 极高帧率 | 假设 20Hz，其他帧率需要重新计算阈值 |
| 长时间运行 | 帧计数器 u32 约 2.3年后溢出，需测试回绕行为 |
| 多人同时就座 | 记录 peak_persons，但状态机不区分单人/多人 |

### 6.3 改进建议

#### 6.3.1 可配置化
```rust
// 建议：将阈值改为运行时配置
pub struct TableTurnoverConfig {
    pub seated_debounce_ms: u32,
    pub vacated_debounce_ms: u32,
    pub cooldown_ms: u32,
    pub eating_motion_thresh: f32,
    pub active_motion_thresh: f32,
}
```

#### 6.3.2 多人桌支持
- 当前实现仅追踪 peak_persons
- 建议：增加多人分别追踪能力，检测部分离开场景

#### 6.3.3 预测性清洁
- 基于历史数据预测用餐结束时间
- 提前通知服务人员准备清洁

#### 6.3.4 事件持久化
- 当前事件仅通过返回值传递
- 建议：增加事件队列，防止高并发时事件丢失

#### 6.3.5 自适应阈值
- 基于历史数据自动调整 motion 阈值
- 适应不同餐厅环境（安静咖啡厅 vs 嘈杂快餐厅）

### 6.4 性能特征
- **时间复杂度**: O(1) 每帧处理
- **空间复杂度**: 固定 ~500 字节（无堆分配）
- **预算符合性**: L (<2ms)，实际远低于预算

---

## 7. 相关文档与参考

- **ADR-041**: 模块分类与事件ID分配规范
- **ADR-040**: WASM Edge 架构设计
- **vendor_common.rs**: Ema 和其他共享工具定义
- **lib.rs**: 事件类型常量和 Host API 定义
