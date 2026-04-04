# ruv-neural-esp32/src/tdm.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`tdm.rs` 是 rUv Neural ESP32 边缘计算 crate 的时分复用（Time-Division Multiplexing, TDM）调度模块，负责协调多个 ESP32 传感器节点的时间同步和传输调度。通过将时间划分为固定长度的时隙，确保各节点在不同时隙发送数据，避免无线信道冲突。

### 1.2 应用场景
- **多节点传感器阵列**: 多个 ESP32 节点共享同一无线信道
- **确定性延迟**: 需要保证数据传输的实时性和可预测性
- **电池优化**: 节点在非活动时隙进入睡眠节省电量
- **避免冲突**: 防止多个节点同时发送导致的数据碰撞

### 1.3 架构角色
```
┌─────────┐    ┌─────────┐    ┌─────────┐
│ Node 0  │    │ Node 1  │    │ Node 2  │
│ Slot 0  │    │ Slot 1  │    │ Slot 2  │
└────┬────┘    └────┬────┘    └────┬────┘
     │              │              │
     └──────────────┼──────────────┘
                    │
            ┌───────┴───────┐
            │   TDM Frame   │
            │  (时隙轮转)    │
            └───────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 使用场景 |
|------|------|----------|
| `SyncMethod` 枚举 | 定义时间同步方式 | 根据部署环境选择 |
| `TdmNode` 结构体 | 节点配置信息 | 节点注册和管理 |
| `TdmScheduler` 结构体 | TDM 调度器 | 主调度逻辑 |
| `new()` | 创建调度器 | 系统初始化 |
| `get_slot()` | 查询当前时隙 | 调度决策 |
| `is_my_slot()` | 判断是否可发送 | 发送前检查 |
| `time_until_slot()` | 计算距离下次发送时间 | 睡眠定时 |
| `add_node()` | 动态添加节点 | 热插拔支持 |

### 2.2 同步方式对比

| 方式 | 精度 | 复杂度 | 适用场景 |
|------|------|--------|----------|
| `GpsPps` | ~100ns | 高 | 户外，有 GPS 信号 |
| `NtpSync` | ~1-10ms | 中 | 有 WiFi/网络接入 |
| `WifiBeacon` | ~1ms | 低 | 标准 WiFi 基础设施 |
| `LeaderFollower` | ~100μs | 低 | 小规模自组织网络 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 时间同步方法
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum SyncMethod {
    GpsPps,         // GPS 秒脉冲
    NtpSync,        // NTP 网络时间
    WifiBeacon,     // WiFi 信标同步
    LeaderFollower, // 主从同步（默认）
}
```

```rust
/// TDM 节点配置
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TdmNode {
    pub node_id: u8,       // 唯一节点标识
    pub slot_index: u8,    // 分配的时隙索引
    pub channels: Vec<u8>, // 该节点负责的 ADC 通道
}
```

```rust
/// TDM 调度器
pub struct TdmScheduler {
    pub nodes: Vec<TdmNode>,           // 注册节点列表
    pub slot_duration_us: u32,         // 时隙长度（微秒）
    pub frame_duration_us: u32,        // 帧长度（微秒）
    pub sync_method: SyncMethod,       // 同步方法
}
```

### 3.2 调度算法

#### 3.2.1 时隙计算
```rust
pub fn get_slot(&self, node_id: u8, current_time_us: u64) -> Option<u32> {
    // 1. 查找节点配置
    let node = self.nodes.iter().find(|n| n.node_id == node_id)?;
    
    // 2. 计算当前在帧中的位置
    let position_in_frame = (current_time_us % self.frame_duration_us as u64) as u32;
    
    // 3. 计算当前时隙索引
    let current_slot = position_in_frame / self.slot_duration_us;
    
    // 4. 检查是否匹配该节点的时隙
    if current_slot == node.slot_index as u32 {
        Some(current_slot)
    } else {
        None
    }
}
```

#### 3.2.2 发送权限检查
```rust
pub fn is_my_slot(&self, node_id: u8, current_time_us: u64) -> bool {
    self.get_slot(node_id, current_time_us).is_some()
}
```

#### 3.2.3 下次发送时间计算
```rust
pub fn time_until_slot(&self, node_id: u8, current_time_us: u64) -> Option<u64> {
    let node = self.nodes.iter().find(|n| n.node_id == node_id)?;
    
    let position_in_frame = (current_time_us % self.frame_duration_us as u64) as u32;
    let slot_start = node.slot_index as u32 * self.slot_duration_us;

    if position_in_frame < slot_start {
        // 时隙尚未开始
        Some((slot_start - position_in_frame) as u64)
    } else if position_in_frame < slot_start + self.slot_duration_us {
        // 当前正在时隙中
        Some(0)
    } else {
        // 时隙已过，计算下一帧
        Some((self.frame_duration_us - position_in_frame + slot_start) as u64)
    }
}
```

### 3.3 帧结构示例

```
4 节点，每时隙 1ms:

时间:  0ms      1ms      2ms      3ms      4ms
       │<──────>│<──────>│<──────>│<──────>│
       │ Slot 0 │ Slot 1 │ Slot 2 │ Slot 3 │
       │        │        │        │        │
Node 0 │████████│        │        │        │
Node 1 │        │████████│        │        │
Node 2 │        │        │████████│        │
Node 3 │        │        │        │████████│
       │<────────── 4ms Frame ────────────>│
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块内部路径

| 功能 | 代码行 | 说明 |
|------|--------|------|
| 同步方法 | 10-21 | `SyncMethod` 枚举 |
| 节点定义 | 23-32 | `TdmNode` 结构体 |
| 调度器定义 | 34-48 | `TdmScheduler` 结构体 |
| 构造函数 | 50-73 | `new()` 初始化 |
| 时隙查询 | 75-86 | `get_slot()` |
| 发送检查 | 88-92 | `is_my_slot()` |
| 添加节点 | 94-98 | `add_node()` |
| 节点计数 | 100-103 | `num_nodes()` |
| 时间计算 | 105-120 | `time_until_slot()` |
| 单元测试 | 123-187 | 6 个测试用例 |

### 4.2 外部依赖引用

```rust
use serde::{Deserialize, Serialize};  // 配置序列化
```

### 4.3 测试覆盖

| 测试函数 | 测试内容 |
|----------|----------|
| `test_tdm_scheduler_slot_assignment` | 基础时隙分配 |
| `test_tdm_frame_wraps` | 帧循环行为 |
| `test_get_slot_returns_none_for_unknown_node` | 未知节点处理 |
| `test_time_until_slot` | 下次时隙时间计算 |
| `test_add_node_updates_frame` | 动态添加节点 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（输入）

| 依赖 | 来源 | 用途 |
|------|------|------|
| `serde` | 外部 crate | 配置持久化 |

### 5.2 下游消费者（输出）

| 消费者 | 消费方式 | 用途 |
|--------|----------|------|
| 主应用循环 | `is_my_slot()` | 发送决策 |
| 电源管理 | `time_until_slot()` | 睡眠定时 |
| 网络层 | 时隙信息 | 传输调度 |

### 5.3 与 power.rs 的协同

```rust
// 在主循环中的典型用法
let tdm = TdmScheduler::new(4, 1000);  // 4 节点，1ms 时隙
let power = PowerManager::new(config);

loop {
    let now = get_time_us();
    
    if tdm.is_my_slot(node_id, now) {
        // 我的时隙，发送数据
        send_data();
    } else {
        // 计算可以睡眠的时间
        if let Some(sleep_us) = tdm.time_until_slot(node_id, now) {
            if power.should_sleep(now) {
                light_sleep(sleep_us);
            }
        }
    }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 无冲突检测 | **高** | 依赖时间同步，无实际载波监听 |
| 时钟漂移 | **高** | 长期运行后节点时钟可能失步 |
| 单点故障 | 中 | Leader 节点故障影响整个网络 |
| 动态节点 | 中 | `add_node()` 不处理运行时变化 |
| 时隙浪费 | 低 | 节点无数据时隙仍被占用 |

### 6.2 边界限制

- **最大节点数**: u8 限制 255 节点，实际受帧长度限制
- **时隙粒度**: 微秒级，受 ESP32 定时器精度限制
- **帧长度**: u32 微秒，最大约 71 分钟
- **时间同步**: 精度取决于 `SyncMethod`， Leader-Follower 约 100μs
- **无优先级**: 所有节点时隙等长，无 QoS 区分

### 6.3 改进建议

#### 6.3.1 短期改进
1. **时隙长度配置**: 支持每节点不同时隙长度

```rust
pub struct TdmNode {
    node_id: u8,
    slot_index: u8,
    slot_duration_us: u32,  // 新增：自定义时隙长度
    channels: Vec<u8>,
}
```

2. **时钟漂移补偿**: 定期同步，记录漂移率
3. **冲突回退**: 添加 CSMA/CA 作为 TDM 失效时的回退

#### 6.3.2 中期改进
1. **动态时隙分配**: 根据负载动态调整时隙
2. **优先级队列**: 支持高优先级节点的抢占式调度
3. **多帧类型**: 数据帧、控制帧、信标帧分离

#### 6.3.3 长期改进
1. **分布式同步**: 去中心化的共识算法
2. **自适应帧**: 根据网络状况自动调整帧结构
3. **与 802.11 集成**: 利用 WiFi 的 Power Save 机制

### 6.4 与 Python 原版的差异

| 方面 | Rust 实现 | Python 原版 |
|------|-----------|-------------|
| 精度 | 微秒级整数 | 可能使用浮点秒 |
| 性能 | 零分配，适合中断上下文 | 可能有 GC 延迟 |
| 序列化 | serde 支持 | 可能使用字典 |
| 并发 | 需外部同步 | GIL 保护 |

### 6.5 生产环境注意事项

1. **时间源选择**: 根据部署环境选择适当的 `SyncMethod`
2. **容错设计**: Leader 故障时的快速切换机制
3. **调试接口**: 提供时隙利用率和同步状态监控
4. **边界测试**: 验证帧边界附近的时隙切换
5. **功耗平衡**: 时隙长度与睡眠深度的权衡

---

## 附录：代码统计

- **总行数**: 187 行
- **代码行**: ~120 行
- **文档/注释**: ~35 行
- **测试代码**: ~65 行
- **测试覆盖率**: 6 个测试用例

## 附录：TDM 配置示例

### 4 节点均匀分配
```rust
let mut scheduler = TdmScheduler::new(4, 1000);  // 1ms 时隙
// Frame = 4ms
// Node 0: 0-1ms
// Node 1: 1-2ms
// Node 2: 2-3ms
// Node 3: 3-4ms
```

### 非均匀时隙（建议改进）
```rust
// 高带宽节点分配更多时隙
let mut scheduler = TdmScheduler::new(3, 1000);
scheduler.add_node(TdmNode {
    node_id: 3,
    slot_index: 0,  // 占用 Slot 0
    slot_duration_us: 2000,  // 2ms（建议改进）
    channels: vec![0, 1, 2],
});
```

## 附录：与其他协议的比较

| 特性 | TDM (本模块) | CSMA/CA (WiFi) | TDMA (GSM) |
|------|-------------|----------------|------------|
| 冲突避免 | 时间分离 | 载波监听 | 时间分离 |
| 延迟确定性 | 高 | 低 | 高 |
| 带宽效率 | 中 | 高（低负载） | 中 |
| 实现复杂度 | 低 | 中 | 高 |
| 适用场景 | 固定节点数 | 随机接入 | 蜂窝网络 |
