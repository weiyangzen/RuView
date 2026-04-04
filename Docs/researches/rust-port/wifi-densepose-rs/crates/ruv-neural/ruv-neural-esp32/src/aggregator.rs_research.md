# ruv-neural-esp32/src/aggregator.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`aggregator.rs` 是 rUv Neural ESP32 边缘计算 crate 的多节点数据聚合模块，负责收集来自多个 ESP32 传感器节点的 `NeuralDataPacket` 数据包，并在时间同步的基础上将它们组装成统一的 `MultiChannelTimeSeries` 时间序列数据。

### 1.2 应用场景
- **分布式传感器阵列**: 多个 ESP32 节点分别采集不同位置的神经信号
- **时间同步聚合**: 确保来自不同节点的数据在时间上对齐
- **多通道合并**: 将分散在各节点的通道数据合并为单一时间序列
- **数据完整性检查**: 确保所有节点都贡献了数据后才进行组装

### 1.3 架构角色
```
Node 0 ──> NeuralDataPacket ──┐
Node 1 ──> NeuralDataPacket ──┼──> aggregator.rs ──> MultiChannelTimeSeries
Node 2 ──> NeuralDataPacket ──┘     (时间同步聚合)      (统一数据格式)
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 使用场景 |
|------|------|----------|
| `NodeAggregator` 结构体 | 管理多节点数据缓冲和同步 | 多节点系统主控制器 |
| `receive_packet()` | 接收并缓存来自特定节点的数据包 | 网络接收回调 |
| `try_assemble()` | 尝试组装时间对齐的多通道时间序列 | 数据处理循环 |
| `set_sync_tolerance()` | 配置时间同步容差 | 适应不同网络延迟 |
| `buffered_count()` | 查询指定节点的缓冲数据包数量 | 流控和监控 |

### 2.2 时间同步机制

聚合器使用**时间戳匹配**策略：
1. 以第一个节点的最早数据包时间戳为参考
2. 在其他节点的缓冲区中查找时间戳差值在容差范围内的数据包
3. 容差默认 1ms，可配置

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
pub struct NodeAggregator {
    node_count: usize,              // 期望的节点总数
    buffers: Vec<Vec<NeuralDataPacket>>,  // 每节点的数据包队列
    sync_tolerance_us: u64,         // 时间同步容差（微秒）
}
```

**缓冲区组织**: `buffers[node_id]` 是第 `node_id` 个节点的数据包队列

### 3.2 核心算法

#### 3.2.1 数据包接收
```rust
pub fn receive_packet(&mut self, node_id: usize, packet: NeuralDataPacket) -> Result<()> {
    // 1. 验证 node_id 在有效范围
    // 2. 将数据包推入对应节点的缓冲区
}
```

#### 3.2.2 时间同步组装（关键算法）
```rust
pub fn try_assemble(&mut self) -> Option<MultiChannelTimeSeries> {
    // 1. 检查所有节点是否都有至少一个数据包
    if self.buffers.iter().any(|b| b.is_empty()) {
        return None;
    }

    // 2. 使用第一个节点的最早数据包作为参考时间戳
    let ref_ts = self.buffers[0][0].header.timestamp_us;

    // 3. 在每个节点的缓冲区中查找时间戳匹配的数据包
    for buf in &self.buffers {
        let found = buf.iter().position(|p| {
            let diff = abs(p.header.timestamp_us - ref_ts);
            diff <= self.sync_tolerance_us
        });
        // 如果任一节点没有匹配的数据包，返回 None
    }

    // 4. 移除匹配的数据包并合并通道数据
    // 5. 转换为 MultiChannelTimeSeries
}
```

### 3.3 数据转换流程

```rust
// 从 NeuralDataPacket 提取并转换数据
for ch in &pkt.channels {
    let channel_data: Vec<f64> = ch
        .samples
        .iter()
        .map(|&s| s as f64 * ch.scale_factor as f64)
        .collect();
    all_data.push(channel_data);
}
```

**注意**: 使用 `scale_factor` 将固定点样本转换为浮点 femtotesla 值

---

## 4. 关键代码路径与文件引用

### 4.1 模块内部路径

| 功能 | 代码行 | 说明 |
|------|--------|------|
| 结构体定义 | 18-22 | `NodeAggregator` 定义 |
| 构造函数 | 24-32 | `new()` 初始化 |
| 数据包接收 | 34-48 | `receive_packet()` |
| 同步组装 | 50-104 | `try_assemble()` 核心算法 |
| 容差设置 | 106-110 | `set_sync_tolerance()` |
| 状态查询 | 112-120 | `buffered_count()`, `node_count()` |
| 测试辅助 | 128-151 | `make_packet()` 测试数据生成 |
| 单元测试 | 153-214 | 6 个测试用例 |

### 4.2 外部依赖引用

```rust
// 来自 ruv_neural_core
use ruv_neural_core::signal::MultiChannelTimeSeries;  // signal.rs
use ruv_neural_core::{Result, RuvNeuralError};        // error.rs

// 来自本 crate
use crate::protocol::NeuralDataPacket;                // protocol.rs
```

### 4.3 测试覆盖

| 测试函数 | 测试内容 |
|----------|----------|
| `test_assemble_two_nodes` | 基础两节点聚合流程 |
| `test_assemble_with_tolerance` | 时间容差内的成功聚合 |
| `test_assemble_exceeds_tolerance` | 超出容差时的拒绝聚合 |
| `test_receive_invalid_node` | 无效节点 ID 错误处理 |
| `test_buffers_consumed_after_assembly` | 验证数据包消费后移除 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（输入）

| 依赖 | 来源 | 用途 |
|------|------|------|
| `NeuralDataPacket` | `protocol.rs` | 输入数据格式 |
| `PacketHeader` | `protocol.rs` | 时间戳访问 |
| `ChannelData` | `protocol.rs` | 通道数据提取 |
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 输出数据格式 |
| `RuvNeuralError` | `ruv_neural_core::error` | 错误处理 |

### 5.2 下游消费者（输出）

| 消费者 | 消费方式 | 数据类型 |
|--------|----------|----------|
| 上层应用/网络层 | 调用 `try_assemble()` | `MultiChannelTimeSeries` |
| 可能的存储模块 | 序列化后存储 | JSON/Binary |

### 5.3 交互流程

```
网络接收线程
    │
    ▼
┌─────────────────┐
│ receive_packet()│ <── 每个节点独立调用
│   (node_id, pkt)│
└─────────────────┘
    │
    ▼
┌─────────────────┐
│   try_assemble()│ <── 主循环定期调用
│   (检查+聚合)    │
└─────────────────┘
    │
    ▼
MultiChannelTimeSeries
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 内存无限增长 | **高** | 缓冲区无上限，慢节点可能导致内存耗尽 |
| 队首阻塞 | **高** | 第一个节点的旧数据包会阻塞整个聚合 |
| 时间戳回绕 | 中 | 微秒时间戳约 584,000 年后回绕，但需考虑 |
| 单点依赖 | 中 | 过度依赖节点 0 作为时间参考 |
| 无超时机制 | 中 | 缺失数据包无超时处理 |

### 6.2 边界限制

- **最大节点数**: 无硬限制，但受内存和线性搜索复杂度影响
- **时间容差**: 默认 1ms，适合局域网环境
- **数据包顺序**: 假设每个节点的数据包按时间顺序到达
- **通道一致性**: 不检查不同节点间通道数一致性

### 6.3 改进建议

#### 6.3.1 短期改进
1. **缓冲区上限**: 添加 `max_buffered_packets` 限制，超限时丢弃最旧数据
2. **队首清理**: 当数据包过旧时自动丢弃，避免阻塞
3. **超时机制**: 添加 `assemble_timeout_us`，超时时部分聚合可用数据

```rust
// 建议添加
pub fn try_assemble_partial(&mut self) -> Option<MultiChannelTimeSeries> {
    // 仅聚合有数据的节点，标记缺失节点
}
```

#### 6.3.2 中期改进
1. **分布式时间参考**: 不固定使用节点 0，而是取中位数时间戳
2. **优先级队列**: 按时间戳排序，优化查找效率
3. **统计信息**: 添加聚合成功率、平均延迟等指标

#### 6.3.3 长期改进
1. **滑动窗口聚合**: 支持重叠时间窗口的流式聚合
2. **插值补全**: 对缺失节点使用插值估计
3. **自适应容差**: 根据网络状况动态调整同步容差

### 6.4 与 Python 原版的差异

| 方面 | Rust 实现 | Python 原版 |
|------|-----------|-------------|
| 数据结构 | `Vec` 队列 | 可能使用 `deque` |
| 时间戳类型 | `u64` 微秒 | 可能使用 `float` 秒 |
| 错误处理 | `Result` 类型 | 异常抛出 |
| 内存管理 | 显式控制 | GC 管理 |
| 并发安全 | 需外部同步 | GIL 保护 |

### 6.5 生产环境注意事项

1. **内存监控**: 必须监控 `buffered_count()`，防止内存泄漏
2. **网络监控**: 监控各节点数据包到达延迟
3. **容错设计**: 考虑节点离线时的降级策略
4. **时间同步**: 确保 NTP 或 PPS 同步精度满足容差要求

---

## 附录：代码统计

- **总行数**: 214 行
- **代码行**: ~140 行
- **文档/注释**: ~30 行
- **测试代码**: ~85 行
- **测试覆盖率**: 6 个测试用例，覆盖主要场景
