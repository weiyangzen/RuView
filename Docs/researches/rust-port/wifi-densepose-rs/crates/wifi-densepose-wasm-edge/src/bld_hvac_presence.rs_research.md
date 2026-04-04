# bld_hvac_presence.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位
`bld_hvac_presence.rs` 是 ADR-041 Category 3: Smart Building（智能建筑）模块的一部分，专门用于 HVAC（暖通空调）系统优化的存在检测。

### 1.2 核心职责
- 为 HVAC 能源管理提供精细化的存在信息
- 区分人员活动水平（久坐 vs 活跃）
- 避免过早关闭 HVAC 导致的舒适度下降
- 快速检测人员进入以实现及时响应

### 1.3 应用场景
- 办公室 HVAC 自动调节
- 会议室空调预冷/预热
- 家庭智能恒温器
- 商业建筑能源管理系统

## 2. 功能点目的

### 2.1 状态机设计
模块采用四级状态机管理空间占用状态：

| 状态 | 描述 | HVAC 行为 |
|------|------|-----------|
| `Vacant` | 无人 | 节能模式 |
| `ArrivalPending` | 检测到存在但仍在防抖窗口 | 保持当前状态 |
| `Occupied` | 确认占用 | 正常运行模式 |
| `DeparturePending` | 失去存在信号，倒计时中 | 保持运行，准备切换 |

### 2.2 关键时序参数

```rust
const ARRIVAL_DEBOUNCE: u32 = 200;      // 10秒 (20Hz = 200帧)
const DEPARTURE_TIMEOUT: u32 = 6000;    // 5分钟 (20Hz = 6000帧)
const EMIT_INTERVAL: u32 = 20;          // 每秒事件输出
```

**设计 rationale**：
- 到达防抖短（10秒）：确保快速响应，避免 HVAC 延迟启动
- 离开超时 long（5分钟）：防止短暂离开（如取咖啡）导致 HVAC 关闭

### 2.3 活动水平分类

```rust
pub enum ActivityLevel {
    Sedentary,  // 低运动能量（阅读、办公、睡眠）
    Active,     // 高运动能量（行走、锻炼、清洁）
}
```

阈值：`ACTIVITY_THRESHOLD: f32 = 0.3`

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct HvacPresenceDetector {
    state: HvacState,              // 当前状态机状态
    motion_ema: f32,               // EMA 平滑后的运动能量
    activity: ActivityLevel,       // 当前活动水平
    presence_frames: u32,          // 连续存在帧计数
    absence_frames: u32,           // 连续缺席帧计数
    frame_count: u32,              // 总帧计数
}
```

### 3.2 EMA 平滑算法

```rust
const MOTION_ALPHA: f32 = 0.1;

// 更新公式
self.motion_ema = MOTION_ALPHA * motion_energy + (1.0 - MOTION_ALPHA) * self.motion_ema;
```

- Alpha = 0.1 提供平滑但响应迅速的运动能量跟踪
- 有效抑制瞬时噪声，保留趋势信息

### 3.3 状态机转换逻辑

```rust
match self.state {
    HvacState::Vacant => {
        if is_present {
            self.presence_frames += 1;
            if self.presence_frames >= ARRIVAL_DEBOUNCE {
                self.state = HvacState::Occupied;
            } else {
                self.state = HvacState::ArrivalPending;
            }
        }
    }
    HvacState::DeparturePending => {
        if is_present {
            // 人员返回，取消离开倒计时
            self.absence_frames = 0;
            self.state = HvacState::Occupied;
        } else if self.absence_frames >= DEPARTURE_TIMEOUT {
            self.state = HvacState::Vacant;
        }
    }
    // ... 其他状态处理
}
```

### 3.4 事件输出系统

**事件 ID 定义**（310-312 范围）：

| 事件 | ID | 值含义 |
|------|-----|--------|
| `EVENT_HVAC_OCCUPIED` | 310 | 1.0=占用/离开倒计时中, 0.0=空置 |
| `EVENT_ACTIVITY_LEVEL` | 311 | 0.0-0.99=久坐(+原始EMA), 1.0=活跃 |
| `EVENT_DEPARTURE_COUNTDOWN` | 312 | 剩余时间比例 (0.0-1.0) |

**事件输出优化**：
- 使用静态数组避免堆分配
- 每 EMIT_INTERVAL (20帧) 输出一次，限制带宽

```rust
static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];
```

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── bld_hvac_presence.rs      # 本文件
├── lib.rs                     # 模块注册 (行63)
└── vendor_common.rs           # 共享工具（本模块未直接使用）
```

### 4.2 关键代码路径

**初始化路径**：
```
HvacPresenceDetector::new() -> Self
  └─ 初始化所有状态为 Vacant/零值
```

**主处理路径**：
```
process_frame(presence_score, motion_energy) -> &[(i32, f32)]
  ├─ EMA 更新 motion_ema
  ├─ 活动水平分类
  ├─ 状态机转换
  ├─ 事件构建
  └─ 返回事件切片
```

**状态查询路径**：
```
is_occupied() -> bool
  └─ matches!(state, Occupied | DeparturePending)
```

### 4.3 测试覆盖

模块包含 7 个单元测试：

| 测试 | 目的 |
|------|------|
| `test_hvac_init` | 验证初始状态 |
| `test_arrival_debounce` | 验证到达防抖逻辑 |
| `test_departure_timeout` | 验证离开超时逻辑 |
| `test_departure_cancelled_on_return` | 验证返回取消离开 |
| `test_activity_level_classification` | 验证活动分类 |
| `test_events_emitted_periodically` | 验证事件输出频率 |
| `test_false_presence_does_not_trigger` | 验证误触发防护 |

## 5. 依赖与外部交互

### 5.1 外部依赖

**Host API**（通过 FFI）：
- `csi_get_presence()` - 获取存在检测结果
- `csi_get_motion_energy()` - 获取运动能量

**标准库**：
- 纯 `no_std` 实现
- 无 `libm` 依赖（纯算术和比较）

### 5.2 模块间依赖

```
bld_hvac_presence.rs
  ├── 输入: Host CSI 数据 (presence, motion_energy)
  └── 输出: 事件 (310-312) -> Host 事件系统
```

### 5.3 Cargo.toml 依赖

```toml
[dependencies]
# 无特殊依赖，纯 Rust 实现
libm = { workspace = true }  # 本模块未使用
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| R1: 静态可变状态 | `static mut EVENTS` 使用 unsafe | 单线程 WASM 环境安全，但需仔细审查 |
| R2: 硬编码阈值 | 阈值固定可能不适应所有场景 | 考虑运行时配置或自适应阈值 |
| R3: 单区域假设 | 仅支持单一空间区域 | 多区域需实例化多个 detector |

### 6.2 边界条件

```rust
// 边界处理示例
if presence_score > PRESENCE_THRESHOLD {  // 0.5
    // 处理存在
}

// 除零保护（本模块无除法操作，天然安全）
// 空输入处理（通过参数类型保证）
```

### 6.3 改进建议

**短期（维护）**：
1. **配置化阈值**：将常量改为可配置参数
   ```rust
   pub struct HvacConfig {
       arrival_debounce: u32,
       departure_timeout: u32,
       activity_threshold: f32,
   }
   ```

2. **事件批量输出**：当前每帧可能输出 0-3 个事件，考虑批量缓冲

**中期（功能）**：
3. **多区域支持**：扩展为支持多区域 HVAC 控制
   ```rust
   pub struct MultiZoneHvacController {
       zones: [HvacPresenceDetector; MAX_ZONES],
   }
   ```

4. **预测性控制**：基于历史模式预测占用，提前调节 HVAC

**长期（架构）**：
5. **与 BMS 集成**：直接输出 BACnet/Modbus 控制信号
6. **能耗优化算法**：结合电价、天气预报进行智能调度

### 6.4 性能特征

| 指标 | 值 | 备注 |
|------|-----|------|
| 内存占用 | ~48 bytes | 单实例 |
| 每帧计算 | O(1) | 固定时间操作 |
| 事件频率 | 1 Hz | 20帧间隔 |
| 延迟 | 10s-5min | 到达/离开检测延迟 |

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/bld_hvac_presence.rs*
