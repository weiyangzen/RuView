# tmp_goap_autonomy.rs 深度研究文档

## 场景与职责

`tmp_goap_autonomy.rs` 是 WiFi-DensePose WASM Edge 模块中 **Temporal Analysis（时序分析）** 类别的核心组件，实现了基于 GOAP（Goal-Oriented Action Planning，目标导向行动规划）的自主决策引擎。该模块遵循 ADR-041 架构设计，专为 ESP32-S3 等边缘设备的 WASM 运行时环境优化。

### 核心职责
1. **目标选择**：从 6 个预定义目标中选择最高优先级的未满足目标
2. **行动规划**：使用 A* 搜索算法在 8 个动作中寻找达成目标的最优序列
3. **状态管理**：维护 8 位布尔世界状态，跟踪环境条件
4. **模块调度**：根据规划结果激活/停用功能模块

### 应用场景
- 智能安防系统的自主模式切换
- 健康监测的优先级调度
- 节能模式与功能模式的自动切换
- 多条件触发的复杂场景响应

---

## 功能点目的

### 1. 世界状态表示（World State）
- **目的**：紧凑表示环境条件，支持高效的条件判断
- **实现**：8 位无符号整数，每位代表一个布尔属性

| 位索引 | 属性 | 含义 |
|--------|------|------|
| 0 | P_PRES | 存在人员 |
| 1 | P_MOT | 检测到运动 |
| 2 | P_NITE | 夜间模式 |
| 3 | P_MULT | 多人场景 |
| 4 | P_LCOH | 低信号相干性 |
| 5 | P_THRT | 高威胁级别 |
| 6 | P_VIT | 生命体征监测中 |
| 7 | P_LRN | 学习模式激活 |

### 2. 目标系统（Goals）
- **目的**：定义系统需要达成的状态
- **优先级机制**：高优先级目标优先处理

| 目标 | 优先级 | 条件 | 说明 |
|------|--------|------|------|
| MonitorHealth | 0.9 | has_vitals = true | 健康监测 |
| SecureSpace | 0.8 | has_presence = true | 空间安全 |
| CountPeople | 0.7 | multi_person = false | 人数统计 |
| LearnPatterns | 0.5 | is_learning = true | 模式学习 |
| SaveEnergy | 0.3 | is_learning = false | 节能模式 |
| SelfTest | 0.1 | low_coherence = false | 自检 |

### 3. 动作系统（Actions）
- **目的**：定义可执行的操作及其前置条件和效果
- **成本机制**：支持最小成本规划

| 动作 | 前置条件 | 效果 | 成本 |
|------|----------|------|------|
| activate_vitals | has_presence | +has_vitals | 2 |
| activate_intrusion | - | +has_presence | 1 |
| activate_occupancy | has_presence | -multi_person | 2 |
| activate_gesture_learn | !low_coherence | +is_learning | 3 |
| deactivate_heavy | - | -is_learning, -has_vitals | 1 |
| run_coherence_check | - | -low_coherence | 2 |
| enter_low_power | - | -is_learning, -has_motion | 1 |
| run_self_test | - | -low_coherence, -high_threat | 3 |

### 4. A* 规划器
- **目的**：在有限搜索空间内找到最优动作序列
- **约束**：
  - 最大搜索深度：4 层
  - 开放集容量：32 个节点
  - 最大迭代次数：200 次

### 5. 事件输出系统
| Event ID | 名称 | 含义 |
|---------|------|------|
| 800 | GOAL_SELECTED | 选中的目标 ID |
| 801 | MODULE_ACTIVATED | 模块激活事件 |
| 802 | MODULE_DEACTIVATED | 模块停用事件 |
| 803 | PLAN_COST | 规划成本 |

---

## 具体技术实现

### 关键数据结构

```rust
// 世界状态类型别名
type WorldState = u8;

// 目标定义
#[derive(Clone, Copy)]
struct Goal {
    prop: usize,      // 目标属性位索引
    val: bool,        // 目标值
    priority: f32,    // 优先级 (0.0 - 1.0)
}

// 动作定义
#[derive(Clone, Copy)]
struct Action {
    pre_mask: u8,     // 前置条件掩码
    pre_vals: u8,     // 前置条件期望值
    eset: u8,         // 效果设置位
    eclr: u8,         // 效果清除位
    cost: u8,         // 动作成本
}

// A* 搜索节点
#[derive(Clone, Copy)]
struct PlanNode {
    ws: WorldState,                    // 当前世界状态
    g: u8,                             // 实际成本
    f: u8,                             // 估计总成本 (g + h)
    depth: u8,                         // 搜索深度
    acts: [u8; MAX_PLAN_DEPTH],        // 动作序列
}

// GOAP 规划器
pub struct GoapPlanner {
    world_state: WorldState,           // 当前世界状态
    current_goal: u8,                  // 当前目标 ID
    plan: [u8; MAX_PLAN_DEPTH],        // 规划结果
    plan_len: u8,                      // 规划长度
    plan_step: u8,                     // 当前执行步骤
    goal_priorities: [f32; NUM_GOALS], // 目标优先级（可动态调整）
    timer_count: u32,                  // 定时器计数
    replan_interval: u32,              // 重规划间隔（默认 60）
    open: [PlanNode; OPEN_SET_CAP],    // A* 开放集
}
```

### 核心算法

#### 1. 世界状态位操作
```rust
// 获取属性值
const fn ws_get(ws: WorldState, p: usize) -> bool {
    (ws >> p) & 1 != 0
}

// 设置属性值
const fn ws_set(ws: WorldState, p: usize, v: bool) -> WorldState {
    if v { ws | (1 << p) } else { ws & !(1 << p) }
}
```

#### 2. 动作前置条件检查
```rust
const fn ok(&self, ws: WorldState) -> bool {
    (ws & self.pre_mask) == (self.pre_vals & self.pre_mask)
}
```

#### 3. 动作效果应用
```rust
const fn apply(&self, ws: WorldState) -> WorldState {
    (ws | self.eset) & !self.eclr
}
```

#### 4. A* 搜索算法
```rust
fn plan_for_goal(&mut self, gid: usize) -> u8 {
    // 初始化开放集
    open[0] = PlanNode { ws: world_state, g: 0, f: h(world_state), ... };
    
    while olen > 0 && iter < 200 {
        // 1. 选择 f 值最小的节点
        let cur = open[find_min_f()];
        
        // 2. 目标检查
        if ws_get(cur.ws, goal.prop) == goal.val {
            // 找到解，保存动作序列
            self.plan = cur.acts;
            self.plan_len = cur.depth;
            return cur.g;
        }
        
        // 3. 扩展节点
        for each action in ACTIONS:
            if action.ok(cur.ws) && olen < OPEN_SET_CAP {
                let nws = action.apply(cur.ws);
                let ng = cur.g + action.cost;
                let node = PlanNode { ws: nws, g: ng, f: ng + h(nws), ... };
                open[olen] = node;
                olen += 1;
            }
    }
    
    255  // 未找到解
}

// 启发函数：若目标已满足则 0，否则 1
fn h(ws: WorldState) -> u8 {
    if ws_get(ws, goal.prop) == goal.val { 0 } else { 1 }
}
```

#### 5. 定时器执行流程
```rust
pub fn on_timer(&mut self) -> &[(i32, f32)] {
    self.timer_count += 1;
    
    // 1. 定期重规划
    if timer_count % replan_interval == 0 {
        let goal = self.select_goal();
        if goal < NUM_GOALS {
            emit(GOAL_SELECTED, goal as f32);
            let cost = self.plan_for_goal(goal as usize);
            emit(PLAN_COST, cost as f32);
        }
    }
    
    // 2. 执行规划中的下一步
    if plan_step < plan_len {
        let action = ACTIONS[plan[plan_step] as usize];
        if action.ok(world_state) {
            let old = world_state;
            world_state = action.apply(world_state);
            
            // 检测状态变化并发出事件
            if (world_state & !old) != 0 { emit(MODULE_ACTIVATED, ...); }
            if (old & !world_state) != 0 { emit(MODULE_DEACTIVATED, ...); }
        }
        plan_step += 1;
    }
}
```

---

## 关键代码路径与文件引用

### 本文件关键路径
| 行号 | 函数/结构 | 功能 |
|------|----------|------|
| 9-16 | 常量定义 | 配置参数 |
| 23-37 | 世界状态位操作 | ws_get, ws_set |
| 39-47 | GOALS 数组 | 目标定义 |
| 49-64 | ACTIONS 数组 | 动作定义 |
| 66-72 | PlanNode | A* 节点结构 |
| 74-85 | GoapPlanner | 主结构体 |
| 87-97 | new() | 构造函数 |
| 99-110 | update_world() | 世界状态更新 |
| 112-148 | on_timer() | 定时器主循环 |
| 150-162 | select_goal() | 目标选择 |
| 164-205 | plan_for_goal() | A* 规划核心 |
| 217-316 | 单元测试 | 11 个测试用例 |

### 依赖文件
| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 被调用 | 模块导出，事件类型注册（800-803） |
| `vendor_modules_test.rs` | 测试调用方 | 集成测试（行 758-790） |
| `vendor_modules_bench.rs` | 基准测试调用方 | 性能基准（行 274-280） |

### 调用关系图
```
ESP32 Firmware (WASM3 Runtime)
    │
    ▼
host_get_presence() / host_get_motion_energy()  [FFI Import]
    │
    ▼
lib.rs::on_timer()  [每秒调用]
    │
    ▼
GoapPlanner::update_world()  [更新传感器状态]
    │
    ▼
GoapPlanner::on_timer()
    ├── select_goal()          [目标选择]
    ├── plan_for_goal()        [A* 规划]
    │   └── A* 搜索循环
    └── 动作执行与事件发射
    │
    ▼
host_emit_event()  [FFI Export]
```

---

## 依赖与外部交互

### 外部依赖
- **无外部 crate 依赖**：纯 Rust 核心实现

### FFI 接口（由宿主提供）
- **输入**：通过 `update_world()` 方法接收传感器数据
  - presence: i32（人员存在）
  - motion: f32（运动能量）
  - n_persons: i32（人数）
  - coherence: f32（信号相干性）
  - threat: f32（威胁级别）
  - has_vitals: bool（生命体征状态）
  - is_night: bool（夜间模式）
- **输出**：`csi_emit_event(event_type: i32, value: f32)`

### 模块间交互
- **无向上依赖**：本模块独立运行，不依赖其他业务模块
- **事件驱动**：通过事件系统与其他模块间接交互

---

## 风险、边界与改进建议

### 已知风险

1. **搜索空间限制**
   - 最大深度 4 层可能不足以解决复杂问题
   - 开放集容量 32 可能在复杂场景下溢出
   - 风险：无法找到最优解或任何解

2. **静态动作/目标定义**
   - 动作和目标在编译期固定
   - 风险：无法适应运行时需求变化

3. **启发函数过于简单**
   - 当前启发函数仅为二元判断（满足/不满足）
   - 风险：A* 退化为 BFS，搜索效率降低

4. **优先级固定**
   - 虽然支持动态调整，但默认优先级固定
   - 风险：可能不符合特定场景需求

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 目标已满足 | 返回成本 0 | 无需规划 |
| 无可用动作 | 返回 255 | 规划失败 |
| 开放集满 | 丢弃新节点 | 可能错过最优解 |
| 达到最大深度 | 跳过扩展 | 截断搜索 |
| 动作前置条件不满足 | 跳过该动作 | 合法剪枝 |

### 改进建议

1. **动态启发函数**
   ```rust
   // 建议：基于距离目标的"距离"估计
   fn h(ws: WorldState, goal: &Goal) -> u8 {
       let mut distance = 0;
       // 计算需要翻转的位数
       for each action that affects goal.prop:
           if !action.ok(ws) { distance += 1; }
       distance as u8
   }
   ```

2. **增量式规划**
   - 当前每次重规划都从头开始
   - 建议：复用上次规划结果，仅调整变化部分

3. **动作失败恢复**
   - 当前动作执行失败仅跳过
   - 建议：添加重试机制或备选动作

4. **目标优先级学习**
   - 根据历史执行效果动态调整优先级
   - 实现自适应目标选择

5. **搜索参数自适应**
   ```rust
   // 建议：根据问题复杂度动态调整
   let dynamic_depth = if goal.priority > 0.8 { 6 } else { 4 };
   let dynamic_cap = if is_complex_scene { 64 } else { 32 };
   ```

6. **规划结果缓存**
   - 缓存常见世界状态到规划的映射
   - 减少重复计算

### 性能特征

| 指标 | 数值 | 说明 |
|------|------|------|
| 典型规划延迟 | ~100-500μs | 取决于问题复杂度 |
| 内存占用 | ~512 bytes | 结构体大小 |
| 最坏情况搜索 | 200 次迭代 | 硬限制 |
| 动作执行频率 | 1 Hz | 定时器调用频率 |

---

## 附录：事件 ID 注册表

```rust
// lib.rs 行 504-508
pub const GOAL_SELECTED: i32 = 800;
pub const MODULE_ACTIVATED: i32 = 801;
pub const MODULE_DEACTIVATED: i32 = 802;
pub const PLAN_COST: i32 = 803;
```

## 附录：常量配置

| 常量 | 值 | 说明 |
|------|-----|------|
| NUM_PROPS | 8 | 世界状态属性数 |
| NUM_GOALS | 6 | 目标数量 |
| NUM_ACTIONS | 8 | 动作数量 |
| MAX_PLAN_DEPTH | 4 | 最大规划深度 |
| OPEN_SET_CAP | 32 | A* 开放集容量 |
| MOTION_THRESH | 0.1 | 运动检测阈值 |
| COHERENCE_THRESH | 0.4 | 相干性阈值 |
| THREAT_THRESH | 0.7 | 威胁检测阈值 |
| replan_interval | 60 | 重规划间隔（秒） |
