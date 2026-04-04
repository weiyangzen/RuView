# state.rs 深度研究文档

## 场景与职责

`state.rs` 是 WiFi-DensePose MAT REST API 的应用状态管理模块。该文件的核心职责是：

1. **共享状态管理**：提供线程安全的共享状态，供所有 HTTP 处理函数访问
2. **数据存储**：管理灾难事件、警报的内存存储（HashMap）
3. **实时广播**：通过广播通道实现 WebSocket 实时消息推送
4. **检测管道集成**：提供对 CSI 数据处理管道的访问
5. **领域事件存储**：集成事件溯源存储

该模块是 API 层的核心基础设施，确保请求处理之间的状态一致性和数据共享。

## 功能点目的

### 1. AppState 结构

```rust
#[derive(Clone)]
pub struct AppState {
    inner: Arc<AppStateInner>,  // 使用 Arc 实现共享所有权
}

struct AppStateInner {
    events: RwLock<HashMap<Uuid, DisasterEvent>>,           // 事件存储
    alerts: RwLock<HashMap<Uuid, AlertWithEventId>>,       // 警报存储
    broadcast_tx: broadcast::Sender<WebSocketMessage>,     // 广播发送器
    config: ApiConfig,                                      // API 配置
    detection_pipeline: Arc<DetectionPipeline>,            // 检测管道
    event_store: Arc<dyn EventStore>,                      // 领域事件存储
    scanning: AtomicBool,                                   // 扫描状态标志
}
```

### 2. 存储容量管理

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `max_events` | 1000 | 最大存储事件数 |
| `max_survivors_per_event` | 10000 | 每事件最大幸存者数 |
| `broadcast_capacity` | 1024 | 广播通道容量 |

### 3. 核心操作

#### 事件操作

| 方法 | 功能 | 线程安全 |
|------|------|----------|
| `store_event(event)` | 存储事件，自动清理最旧的已关闭事件 | 是（RwLock） |
| `get_event(id)` | 获取事件克隆 | 是（RwLock 读锁） |
| `update_event(id, f)` | 原子更新事件 | 是（RwLock 写锁） |
| `list_events()` | 获取所有事件列表 | 是（RwLock 读锁） |
| `event_count()` | 获取事件数量 | 是（RwLock 读锁） |

#### 警报操作

| 方法 | 功能 | 线程安全 |
|------|------|----------|
| `store_alert(alert, event_id)` | 存储警报 | 是（RwLock） |
| `get_alert(id)` | 获取警报（包含事件 ID） | 是（RwLock 读锁） |
| `update_alert(id, f)` | 原子更新警报 | 是（RwLock 写锁） |
| `list_alerts_for_event(event_id)` | 获取指定事件的所有警报 | 是（RwLock 读锁） |

#### 广播操作

| 方法 | 功能 | 说明 |
|------|------|------|
| `subscribe()` | 订阅广播频道 | 返回 Receiver，可接收实时消息 |
| `broadcast(message)` | 广播消息 | 忽略发送错误（无订阅者时） |
| `subscriber_count()` | 获取订阅者数量 | 用于监控 |

#### 检测管道操作

| 方法 | 功能 |
|------|------|
| `detection_pipeline()` | 获取检测管道引用 |
| `event_store()` | 获取领域事件存储引用 |
| `is_scanning()` | 获取扫描状态 |
| `set_scanning(state)` | 设置扫描状态 |

## 具体技术实现

### 线程安全设计

```rust
// 使用 parking_lot::RwLock 提供高性能读写锁
use parking_lot::RwLock;

// 读操作（并发）
pub fn get_event(&self, id: Uuid) -> Option<DisasterEvent> {
    self.inner.events.read().get(&id).cloned()
}

// 写操作（独占）
pub fn store_event(&self, event: DisasterEvent) -> Uuid {
    let id = *event.id().as_uuid();
    let mut events = self.inner.events.write();
    // ... 写入逻辑
    events.insert(id, event);
    id
}

// 原子更新
pub fn update_event<F, R>(&self, id: Uuid, f: F) -> Option<R>
where
    F: FnOnce(&mut DisasterEvent) -> R,
{
    let mut events = self.inner.events.write();
    events.get_mut(&id).map(f)
}
```

### 容量管理策略

```rust
pub fn store_event(&self, event: DisasterEvent) -> Uuid {
    let id = *event.id().as_uuid();
    let mut events = self.inner.events.write();

    // 检查容量
    if events.len() >= self.inner.config.max_events {
        // 移除最旧的已关闭事件
        let oldest_closed = events
            .iter()
            .filter(|(_, e)| matches!(e.status(), crate::EventStatus::Closed))
            .min_by_key(|(_, e)| e.start_time())
            .map(|(id, _)| *id);

        if let Some(old_id) = oldest_closed {
            events.remove(&old_id);
        }
    }

    events.insert(id, event);
    id
}
```

### 广播通道使用

```rust
use tokio::sync::broadcast;

pub fn with_config(config: ApiConfig) -> Self {
    let (broadcast_tx, _) = broadcast::channel(config.broadcast_capacity);
    // ...
}

pub fn subscribe(&self) -> broadcast::Receiver<WebSocketMessage> {
    self.inner.broadcast_tx.subscribe()
}

pub fn broadcast(&self, message: WebSocketMessage) {
    // 忽略发送错误（无订阅者时）
    let _ = self.inner.broadcast_tx.send(message);
}
```

### 扫描状态管理

```rust
use std::sync::atomic::{AtomicBool, Ordering};

pub fn is_scanning(&self) -> bool {
    self.inner.scanning.load(Ordering::SeqCst)
}

pub fn set_scanning(&self, state: bool) {
    self.inner.scanning.store(state, Ordering::SeqCst);
}
```

使用 `SeqCst` 顺序一致性确保多线程间的可见性。

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/state.rs
```

### 依赖关系

```
state.rs
├── 依赖：
│   ├── std::collections::HashMap - 存储
│   ├── std::sync::Arc - 共享所有权
│   ├── parking_lot::RwLock - 高性能读写锁
│   ├── tokio::sync::broadcast - 广播通道
│   ├── uuid::Uuid - UUID 处理
│   ├── crate::domain::{DisasterEvent, Alert, EventStore, InMemoryEventStore} - 领域类型
│   ├── crate::detection::{DetectionPipeline, DetectionConfig} - 检测管道
│   └── super::dto::WebSocketMessage - WebSocket 消息
├── 被依赖：
│   ├── handlers.rs - 所有处理函数使用 AppState
│   ├── websocket.rs - WebSocket 处理使用 AppState
│   └── mod.rs - 导出 AppState
```

### 数据流

```
HTTP Request
    ↓
Handler (handlers.rs)
    ↓
AppState Operation
    ├── 读操作: RwLock::read()
    ├── 写操作: RwLock::write()
    └── 广播: broadcast::Sender::send()
    ↓
Response / WebSocket Broadcast
```

### 状态克隆机制

```rust
#[derive(Clone)]
pub struct AppState {
    inner: Arc<AppStateInner>,
}
```

`AppState` 实现 `Clone`，但克隆的是 `Arc` 指针，不是内部数据，因此克隆成本很低。

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `parking_lot` | 高性能同步原语（RwLock） |
| `tokio` | 异步运行时（broadcast 通道） |
| `uuid` | UUID 类型 |

### 内部模块依赖

| 模块 | 用途 |
|------|------|
| `crate::domain` | 领域实体和事件存储 |
| `crate::detection` | 检测管道 |
| `super::dto` | WebSocket 消息类型 |

### 与 WebSocket 的集成

```rust
// WebSocket 处理函数中获取订阅
pub async fn handle_socket(socket: WebSocket, state: AppState) {
    let mut broadcast_rx = state.subscribe();
    // ... 接收广播消息并转发到 WebSocket
}

// 处理函数中广播更新
pub async fn acknowledge_alert(...) -> ApiResult<...> {
    // ... 更新警报
    state.broadcast(WebSocketMessage::AlertUpdated { event_id, alert });
}
```

## 风险、边界与改进建议

### 当前风险

1. **内存存储限制**：所有数据存储在内存中，重启后数据丢失
2. **无持久化**：没有实现事件快照或状态持久化
3. **容量清理策略简单**：仅清理最旧的已关闭事件，可能导致活跃事件堆积
4. **广播通道无背压**：慢速消费者会导致消息堆积，最终触发 `RecvError::Lagged`
5. **RwLock 竞争**：高并发场景下，写操作会阻塞所有读操作

### 边界情况

1. **容量达到上限**：新事件存储时，如果没有可清理的已关闭事件，新事件仍可插入（可能超出配置容量）
2. **广播通道满**：当订阅者处理慢时，新消息会覆盖旧消息（tokio::sync::broadcast 的行为）
3. **并发更新冲突**：`update_event` 使用乐观锁模式，多个并发更新可能导致后写入覆盖先写入
4. **克隆开销**：`get_event` 返回克隆的事件，大型事件对象可能影响性能

### 改进建议

1. **添加持久化支持**：
   ```rust
   pub trait EventRepository: Send + Sync {
       async fn save(&self, event: &DisasterEvent) -> Result<()>;
       async fn load(&self, id: Uuid) -> Option<DisasterEvent>;
       async fn list(&self) -> Vec<DisasterEvent>;
   }
   
   pub struct PersistentState {
       inner: Arc<AppStateInner>,
       repository: Arc<dyn EventRepository>,
   }
   ```

2. **实现分层存储**：
   ```rust
   pub struct TieredStorage {
       hot: RwLock<HashMap<Uuid, DisasterEvent>>,   // 活跃事件（内存）
       warm: RwLock<LruCache<Uuid, DisasterEvent>>, // 近期事件（内存+磁盘）
       cold: Arc<dyn EventRepository>,               // 历史事件（数据库）
   }
   ```

3. **优化容量管理**：
   ```rust
   pub fn store_event(&self, event: DisasterEvent) -> Result<Uuid, StorageError> {
       let mut events = self.inner.events.write();
       
       if events.len() >= self.inner.config.max_events {
           // 更智能的清理策略：考虑事件年龄、优先级等
           let to_remove = self.select_victim_event(&events);
           match to_remove {
               Some(id) => { events.remove(&id); }
               None => return Err(StorageError::CapacityExceeded),
           }
       }
       
       events.insert(id, event);
       Ok(id)
   }
   ```

4. **添加背压处理**：
   ```rust
   pub fn broadcast(&self, message: WebSocketMessage) -> BroadcastResult {
       match self.inner.broadcast_tx.send(message) {
           Ok(_) => BroadcastResult::Delivered,
           Err(broadcast::error::SendError(_)) => BroadcastResult::NoSubscribers,
       }
   }
   
   // 在 WebSocket 处理中处理 Lagged
   Err(broadcast::error::RecvError::Lagged(n)) => {
       tracing::warn!("Client lagged, dropped {} messages", n);
       // 发送同步请求或断开连接
   }
   ```

5. **使用 DashMap 替代 RwLock<HashMap>**：
   ```rust
   use dashmap::DashMap;
   
   struct AppStateInner {
       events: DashMap<Uuid, DisasterEvent>,  // 更细粒度的锁
       // ...
   }
   ```

6. **添加事件溯源快照**：
   ```rust
   pub async fn snapshot(&self) -> Result<Snapshot, Error> {
       let events = self.inner.events.read();
       let snapshot = Snapshot {
           timestamp: Utc::now(),
           events: events.values().cloned().collect(),
           alerts: self.inner.alerts.read().values().map(|a| a.alert.clone()).collect(),
       };
       // 持久化快照
       self.inner.event_store.save_snapshot(&snapshot).await?;
       Ok(snapshot)
   }
   ```

7. **添加指标监控**：
   ```rust
   pub struct StateMetrics {
       pub event_count: AtomicUsize,
       pub alert_count: AtomicUsize,
       pub broadcast_queue_depth: AtomicUsize,
       pub lock_contention: AtomicU64,
   }
   ```

8. **配置热更新**：
   ```rust
   pub fn update_config(&self, config: ApiConfig) {
       let mut inner = self.inner.config.write(); // 需要改为 RwLock
       *inner = config;
   }
   ```

### 测试覆盖

当前模块包含基础单元测试：
- `test_store_and_get_event`：验证事件存储和检索
- `test_update_event`：验证原子更新
- `test_broadcast_subscribe`：验证广播订阅

建议增加：
- 并发测试（多线程读写）
- 容量限制测试
- 广播 lag 处理测试
- 性能基准测试
- 持久化集成测试
