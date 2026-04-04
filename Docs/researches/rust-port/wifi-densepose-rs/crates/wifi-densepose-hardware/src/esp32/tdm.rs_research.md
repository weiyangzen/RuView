# TDM (Time-Division Multiplexed) Sensing Protocol - 研究文档

## 文件信息
- **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-hardware/src/esp32/tdm.rs`
- **文件大小**: 26,780 bytes (814 行)
- **所属模块**: `wifi-densepose-hardware::esp32`

---

## 场景与职责

### 模块定位
`tdm` 模块实现多静态 WiFi 感知的时分复用（TDM）协议，遵循 ADR-029 (RuvSense) 和 ADR-031 (RuView) 规范。该模块是 ESP32 mesh 网络的核心调度引擎，负责协调多个节点按时间片轮流发送 NDP（Null Data Packet）帧，从而产生 N*(N-1) 个双静态 CSI 链路。

### 核心职责
1. **TDM 调度管理**: 为每个节点分配唯一的 TX 时隙，确保无冲突传输
2. **周期协调**: 管理感知周期的开始、进行和完成
3. **时钟漂移补偿**: 跟踪和补偿 ESP32 晶振漂移（±10 ppm）
4. **同步信标生成**: 广播周期开始信标，同步所有节点时钟

### 应用场景
- **4 节点 20Hz 感知**: 默认配置，50ms 周期（4×4ms TX + 1ms 保护间隔 + 30ms 处理）
- **可扩展部署**: 支持最多 16 个节点，可配置时隙时长和保护间隔
- **多静态成像**: 产生 N*(N-1) 个 CSI 链路用于 DensePose 重建

---

## 功能点目的

### 1. TDM 调度示例 (ADR-029)

4 节点 20Hz 配置:
```
Slot 0: Node A TX, B/C/D RX (4 ms)
Slot 1: Node B TX, A/C/D RX (4 ms)
Slot 2: Node C TX, A/B/D RX (4 ms)
Slot 3: Node D TX, A/B/C RX (4 ms)
Slot 4: Processing + fusion  (30 ms)
─────────────────────────────────────
Total: 50 ms = 20 Hz 更新率
```

**CSI 链路产生**: 4 节点产生 4×3=12 个双静态链路，每个周期收集 12 组 CSI 数据。

### 2. 时钟漂移补偿

ESP32 晶振规格: ±10 ppm

```
漂移计算:
  单周期漂移 = 10e-6 × 50e-3 = 0.5 微秒
  
累积漂移管理:
  - coordinator 跟踪 cumulative_drift_us
  - 每个信标包含 drift_correction_us (i16, 微秒)
  - 节点根据校正值调整 TX 时机
```

**设计决策**: 0.5 μs 漂移远小于 1ms 保护间隔，无需跨节点相位对齐。

### 3. 同步信标 (SyncBeacon)

Wire format (16 bytes):
```
[0..7]   cycle_id (LE u64)              - 周期标识符
[8..11]  cycle_period_us (LE u32)       - 周期时长（微秒）
[12..13] drift_correction_us (LE i16)   - 漂移校正值
[14..15] reserved                       - 保留
```

**用途**:
- 所有节点使用信标时间戳对齐本地时钟
- `drift_correction_us` 允许 coordinator 补偿累积漂移
- `cycle_id` 用于检测丢周期和同步状态

### 4. 时隙完成事件 (TdmSlotCompleted)

```rust
pub struct TdmSlotCompleted {
    pub cycle_id: u64,           // 周期编号
    pub slot_index: usize,       // 时隙索引
    pub tx_node_id: u8,          // 发送节点
    pub capture_quality: f32,    // CSI 接收质量 (0.0-1.0)
    pub completed_at: Instant,   // 完成时间戳
}
```

**使用场景**: Aggregator 监听此事件，知道何时期待该时隙的 CSI 数据到达。

---

## 具体技术实现

### 常量定义

```rust
const MAX_NODES: usize = 16;              // 最大支持节点数
const DEFAULT_GUARD_US: u64 = 1_000;      // 默认保护间隔 1ms
const DEFAULT_PROCESSING_MS: u64 = 30;    // 默认处理窗口 30ms
const DEFAULT_SLOT_MS: u64 = 4;           // 默认时隙 4ms
const CRYSTAL_DRIFT_PPM: f64 = 10.0;      // ESP32 晶振漂移 ±10ppm
```

### 错误处理

```rust
pub enum TdmError {
    InvalidNodeCount { count: usize, max: usize },      // 节点数无效
    SlotIndexOutOfBounds { index: usize, num_slots: usize },
    UnknownNode { node_id: u8 },
    GuardIntervalTooLarge { guard_us: u64, slot_us: u64 },
    CycleTooShort { needed_us: u64, available_us: u64 },
    DriftExceedsGuard { drift_us: f64, guard_us: u64 },
}
```

### TDM 时隙结构

```rust
pub struct TdmSlot {
    pub index: usize,            // 时隙索引
    pub tx_node_id: u8,          // 发送节点 ID
    pub duration: Duration,      // TX 窗口时长
    pub guard_interval: Duration, // 保护间隔
}

impl TdmSlot {
    pub fn total_duration(&self) -> Duration {
        self.duration + self.guard_interval
    }
    
    pub fn start_offset(slots: &[TdmSlot], index: usize) -> Option<Duration> {
        // 计算累积偏移量
        slots[..index].iter().map(|s| s.total_duration()).sum()
    }
}
```

### TDM 调度创建

```rust
impl TdmSchedule {
    pub fn uniform(
        node_ids: &[u8],
        slot_duration: Duration,
        guard_interval: Duration,
        processing_window: Duration,
    ) -> Result<Self, TdmError> {
        // 1. 验证节点数 (1..=MAX_NODES)
        // 2. 验证保护间隔 < 时隙时长
        // 3. 为每个节点创建 TdmSlot
        // 4. 计算总周期: sum(slots) + processing_window
    }
    
    pub fn default_4node() -> Self {
        // 4 节点，4ms 时隙，1ms 保护，30ms 处理 = 50ms 周期 = 20Hz
        Self::uniform(&[0, 1, 2, 3], 
            Duration::from_millis(4),
            Duration::from_micros(1_000),
            Duration::from_millis(30))
    }
}
```

### 同步信标序列化

```rust
impl SyncBeacon {
    pub fn to_bytes(&self) -> [u8; 16] {
        let mut buf = [0u8; 16];
        buf[0..8].copy_from_slice(&self.cycle_id.to_le_bytes());
        let period_us = self.cycle_period.as_micros() as u32;
        buf[8..12].copy_from_slice(&period_us.to_le_bytes());
        buf[12..14].copy_from_slice(&self.drift_correction_us.to_le_bytes());
        // [14..15] reserved = 0
        buf
    }
    
    pub fn from_bytes(buf: &[u8]) -> Option<Self> {
        if buf.len() < 16 { return None; }
        // 解析各字段，使用 Instant::now() 作为生成时间
    }
}
```

### TDM 协调器状态机

```rust
pub struct TdmCoordinator {
    schedule: TdmSchedule,           // 调度配置
    cycle_id: u64,                   // 当前周期
    next_slot: usize,                // 下一个期待完成的时隙
    cycle_active: bool,              // 周期是否进行中
    received: Vec<bool>,             // 各时隙完成标志
    cumulative_drift_us: f64,        // 累积漂移
    last_cycle_start: Option<Instant>, // 上次周期开始时间
}
```

**周期管理**:

```rust
impl TdmCoordinator {
    pub fn begin_cycle(&mut self) -> SyncBeacon {
        // 1. 如有活跃周期，自动结束
        // 2. 递增 cycle_id（首次为 0）
        // 3. 重置时隙跟踪
        // 4. 测量与上次周期的实际间隔，计算漂移
        // 5. 生成包含漂移校正的信标
    }
    
    pub fn complete_slot(&mut self, slot_index: usize, capture_quality: f32) -> TdmSlotCompleted {
        // 1. 限制 capture_quality 到 [0.0, 1.0]
        // 2. 标记时隙完成
        // 3. 更新 next_slot
        // 4. 返回完成事件
    }
    
    pub fn is_cycle_complete(&self) -> bool {
        self.received.iter().all(|&r| r)
    }
}
```

**漂移计算**:

```rust
let now = Instant::now();
if let Some(prev) = self.last_cycle_start {
    let actual_us = now.duration_since(prev).as_micros() as f64;
    let expected_us = self.schedule.cycle_period().as_micros() as f64;
    let drift = actual_us - expected_us;
    self.cumulative_drift_us += drift;
}
self.last_cycle_start = Some(now);

// 计算校正值: 负的累积漂移，限制在 i16 范围
let correction = (-self.cumulative_drift_us)
    .round()
    .clamp(i16::MIN as f64, i16::MAX as f64) as i16;
```

---

## 关键代码路径与文件引用

### 核心数据结构

| 结构体/枚举 | 行号 | 用途 |
|-------------|------|------|
| `MAX_NODES` | 32 | 最大节点数常量 |
| `DEFAULT_GUARD_US` | 35 | 默认保护间隔 |
| `DEFAULT_PROCESSING_MS` | 38 | 默认处理窗口 |
| `DEFAULT_SLOT_MS` | 41 | 默认时隙时长 |
| `CRYSTAL_DRIFT_PPM` | 44 | 晶振漂移规格 |
| `TdmError` | 47-61 | 错误类型 |
| `TdmSlot` | 91-101 | 时隙定义 |
| `TdmSchedule` | 149-156 | 调度配置 |
| `TdmSlotCompleted` | 287-299 | 完成事件 |
| `SyncBeacon` | 317-329 | 同步信标 |
| `TdmCoordinator` | 396-411 | 协调器状态 |

### 关键方法

| 方法 | 行号 | 描述 |
|------|------|------|
| `TdmSlot::total_duration()` | 105-107 | 计算总时长 |
| `TdmSlot::start_offset()` | 112-121 | 计算起始偏移 |
| `TdmSchedule::uniform()` | 173-211 | 创建均匀调度 |
| `TdmSchedule::default_4node()` | 222-230 | 默认 4 节点配置 |
| `TdmSchedule::max_drift_us()` | 267-272 | 计算最大漂移 |
| `TdmSchedule::drift_within_guard()` | 275-279 | 检查漂移是否在保护间隔内 |
| `SyncBeacon::to_bytes()` | 333-341 | 序列化信标 |
| `SyncBeacon::from_bytes()` | 346-362 | 反序列化信标 |
| `TdmCoordinator::new()` | 415-426 | 创建协调器 |
| `TdmCoordinator::begin_cycle()` | 432-469 | 开始新周期 |
| `TdmCoordinator::complete_slot()` | 483-506 | 完成时隙 |
| `TdmCoordinator::current_beacon()` | 548-559 | 获取当前信标（不重开周期） |

### 测试覆盖

测试模块位于 562-814 行，包含:

**TdmSchedule 测试** (567-680):
- 默认 4 节点调度验证
- 均匀调度时序计算
- 节点时隙查找
- 起始偏移计算
- 空节点列表拒绝
- 过多节点拒绝
- 保护间隔过大检测
- 最大漂移计算

**SyncBeacon 测试** (682-718):
- 序列化/反序列化
- 短缓冲区处理
- 零漂移验证

**TdmCoordinator 测试** (720-813):
- 周期开始
- 完成所有时隙
- 周期 ID 递增
- 捕获质量限制
- 当前信标获取
- 漂移初始值
- 单周期最大漂移

---

## 依赖与外部交互

### 内部依赖

| 依赖 | 用途 |
|------|------|
| `std::fmt` | Display trait 实现 |
| `std::time::{Duration, Instant}` | 时间类型 |

### 外部依赖

本模块仅使用 Rust 标准库，无外部 crate 依赖。

### 调用关系图

```
TdmCoordinator
└── TdmSchedule
    └── Vec<TdmSlot>

begin_cycle()
├── 更新 cycle_id
├── 计算漂移
├── 生成 SyncBeacon
└── 重置 received 标志

complete_slot()
├── 更新 received[slot_index]
├── 更新 next_slot
└── 返回 TdmSlotCompleted

is_cycle_complete()
└── received.iter().all(|&r| r)
```

### 与 secure_tdm.rs 的交互

```rust
// secure_tdm.rs 导入
use super::tdm::{SyncBeacon, TdmCoordinator, TdmSchedule, TdmSlotCompleted};
```

**交互方式**:
- `SecureTdmCoordinator` 包装 `TdmCoordinator`
- 调用 `inner.begin_cycle()` 获取基础信标
- 对信标进行认证包装（HMAC 或 QUIC）
- 委托 `complete_slot()` 和 `is_cycle_complete()` 调用

### 与 aggregator/mod.rs 的交互

Aggregator 使用 TDM 协调器管理多节点 CSI 收集周期:
```rust
// 概念性交互
let schedule = TdmSchedule::default_4node();
let mut coordinator = TdmCoordinator::new(schedule);

loop {
    let beacon = coordinator.begin_cycle();
    broadcast_beacon(&beacon);
    
    for i in 0..schedule.node_count() {
        let event = wait_for_slot_completion(i).await;
        coordinator.complete_slot(i, event.quality);
    }
    
    assert!(coordinator.is_cycle_complete());
    process_csi_data().await;
}
```

---

## 风险、边界与改进建议

### 当前限制

1. **单线程假设**: `TdmCoordinator` 未实现 `Send`/`Sync`，假设单线程访问
2. **漂移累积**: 长期运行后 `cumulative_drift_us` 可能累积较大误差
3. **无网络层**: 仅生成信标字节，不处理实际 UDP 发送/接收

### 潜在风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| 时隙冲突 | 高 | 漂移累积导致 TX 时隙重叠 | 定期校准，确保 drift_correction 有效 |
| 周期漂移 | 中 | 软件调度 jitter 影响周期精度 | 使用实时调度器（midstreamer-scheduler） |
| 节点失效 | 中 | 某节点持续不响应导致周期卡住 | 添加超时机制和故障转移 |
| 内存分配 | 低 | `Vec<bool>` 动态分配 | 使用固定大小数组 `[bool; MAX_NODES]` |

### 边界条件

1. **最大节点**: 16 个（受 `MAX_NODES` 限制）
2. **周期范围**: 受 `u64` 限制（约 585 百万年 @ 20Hz）
3. **漂移校正**: ±32,767 微秒（i16 范围）
4. **保护间隔**: 必须小于时隙时长

### 改进建议

1. **实时调度集成**:
   ```rust
   use midstreamer_scheduler::RealTimeScheduler;
   
   pub struct RtTdmCoordinator {
       inner: TdmCoordinator,
       scheduler: RealTimeScheduler,
   }
   ```

2. **固定大小数组**:
   ```rust
   pub struct TdmCoordinator {
       // Vec<bool> -> [bool; MAX_NODES]
       received: [bool; MAX_NODES],
       node_count: usize,  // 实际使用节点数
   }
   ```

3. **漂移补偿增强**:
   ```rust
   pub struct DriftCompensator {
       cumulative_drift_us: f64,
       // 添加 PID 控制器
       kp: f64, ki: f64, kd: f64,
       integral: f64,
       last_error: f64,
   }
   ```

4. **时隙超时**:
   ```rust
   pub fn complete_slot_with_timeout(
       &mut self,
       slot_index: usize,
       timeout: Duration,
   ) -> Result<TdmSlotCompleted, TimeoutError> {
       // 实现超时逻辑
   }
   ```

5. **统计导出**:
   ```rust
   pub struct TdmStats {
       pub cycles_completed: u64,
       pub avg_cycle_duration_ms: f64,
       pub max_observed_drift_us: f64,
       pub slot_completion_rates: Vec<f32>,
   }
   ```

6. **自适应调度**:
   ```rust
   impl TdmSchedule {
       pub fn adaptive(
           node_ids: &[u8],
           target_rate_hz: f64,
           min_slot_ms: u64,
       ) -> Result<Self, TdmError> {
           // 根据目标帧率自动计算时隙分配
       }
   }
   ```

### 性能优化

1. **无锁设计**: 考虑使用 `crossbeam` 的 lock-free 数据结构
2. **预分配**: 预分配所有 Vec 容量避免运行时分配
3. **SIMD**: 批量处理 CSI 数据时使用 SIMD 加速

### 测试增强

1. **长时运行测试**: 验证 24 小时连续运行的漂移稳定性
2. **网络分区测试**: 模拟节点断线和重连
3. **负载测试**: 测试 16 节点满负载场景
4. **混沌测试**: 随机注入延迟和丢包
