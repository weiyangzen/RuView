# websocket.rs 深度研究文档

## 场景与职责

`websocket.rs` 是 WiFi-DensePose MAT REST API 的实时通信模块，提供 WebSocket 端点用于实时推送幸存者检测、状态变更和警报事件。该文件的核心职责是：

1. **WebSocket 连接管理**：处理客户端连接升级和生命周期管理
2. **实时消息推送**：通过广播频道将服务器事件实时推送到客户端
3. **订阅管理**：支持客户端按事件 ID 订阅，实现消息过滤
4. **心跳机制**：维护连接活性，检测断开的客户端
5. **消息协议**：定义客户端-服务器之间的 WebSocket 消息格式

该模块是 API 层的实时通信基础设施，为前端提供实时数据更新能力。

## 功能点目的

### 1. WebSocket 端点

| 端点 | 功能 | 协议 |
|------|------|------|
| `/ws/mat/stream` | 实时事件流 | WebSocket |

### 2. 服务器 → 客户端消息类型

| 消息类型 | 触发场景 | 数据 |
|----------|----------|------|
| `SurvivorDetected` | 检测到新幸存者 | event_id, survivor |
| `SurvivorUpdated` | 幸存者状态更新 | event_id, survivor |
| `SurvivorLost` | 幸存者信号丢失 | event_id, survivor_id |
| `AlertCreated` | 新警报生成 | event_id, alert |
| `AlertUpdated` | 警报状态变更 | event_id, alert |
| `ZoneScanComplete` | 区域扫描完成 | event_id, zone_id, detections |
| `EventStatusChanged` | 事件状态变更 | event_id, old_status, new_status |
| `Heartbeat` | 保活心跳（30秒间隔） | timestamp |
| `Error` | 错误通知（如消息丢失） | code, message |

### 3. 客户端 → 服务器消息类型

| 动作 | 功能 | 参数 |
|------|------|------|
| `Subscribe` | 订阅特定事件 | event_id |
| `Unsubscribe` | 取消订阅 | event_id |
| `SubscribeAll` | 订阅所有事件 | - |
| `GetState` | 请求当前状态 | event_id |

### 4. 订阅状态管理

```rust
struct SubscriptionState {
    event_ids: HashSet<Uuid>,  // 订阅的事件 ID 集合
    all_events: bool,          // 是否订阅所有事件
}
```

**默认行为**：`all_events = true`，客户端默认接收所有事件的消息。

**过滤逻辑**：
- 如果 `all_events = true`，接收所有消息
- 如果 `all_events = false`，只接收 `event_ids` 中包含的事件消息
- `Heartbeat` 和 `Error` 消息始终接收

## 具体技术实现

### 连接处理流程

```rust
pub async fn ws_handler(
    State(state): State<AppState>,
    ws: WebSocketUpgrade,
) -> Response {
    ws.on_upgrade(move |socket| handle_socket(socket, state))
}

async fn handle_socket(socket: WebSocket, state: AppState) {
    let (mut sender, mut receiver) = socket.split();
    let subscriptions = Arc::new(Mutex::new(SubscriptionState::new()));
    let mut broadcast_rx = state.subscribe();

    // 启动转发任务：广播 → WebSocket
    let forward_task = tokio::spawn(async move {
        loop {
            tokio::select! {
                // 从广播频道接收
                result = broadcast_rx.recv() => { ... }
                // 定时心跳
                _ = tokio::time::sleep(Duration::from_secs(30)) => { ... }
            }
        }
    });

    // 处理客户端消息
    while let Some(Ok(msg)) = receiver.next().await {
        match msg {
            Message::Text(text) => handle_client_message(&text, ...).await,
            Message::Ping(data) => { /* 自动处理 */ },
            Message::Close(_) => break,
            _ => {}
        }
    }

    // 清理
    forward_task.abort();
}
```

### 消息转发逻辑

```rust
loop {
    tokio::select! {
        result = broadcast_rx.recv() => {
            match result {
                Ok(msg) => {
                    // 检查订阅过滤
                    if subs_clone.lock().should_receive(&msg) {
                        if let Ok(json) = serde_json::to_string(&msg) {
                            if sender.send(Message::Text(json)).await.is_err() {
                                break;  // 发送失败，连接断开
                            }
                        }
                    }
                }
                Err(broadcast::error::RecvError::Lagged(n)) => {
                    // 客户端处理慢，消息被丢弃
                    let error = WebSocketMessage::Error {
                        code: "MESSAGES_DROPPED".to_string(),
                        message: format!("{} messages were dropped", n),
                    };
                    // 发送错误通知
                }
                Err(broadcast::error::RecvError::Closed) => break,
            }
        }
        // 心跳...
    }
}
```

### 订阅过滤实现

```rust
fn should_receive(&self, msg: &WebSocketMessage) -> bool {
    if self.all_events {
        return true;
    }

    let event_id = match msg {
        WebSocketMessage::SurvivorDetected { event_id, .. } => Some(*event_id),
        WebSocketMessage::SurvivorUpdated { event_id, .. } => Some(*event_id),
        // ... 其他事件相关消息
        WebSocketMessage::Heartbeat { .. } => None,  // 始终接收
        WebSocketMessage::Error { .. } => None,      // 始终接收
    };

    match event_id {
        Some(id) => self.event_ids.contains(&id),
        None => true,
    }
}
```

### 客户端消息处理

```rust
async fn handle_client_message(
    text: &str,
    subscriptions: &Arc<Mutex<SubscriptionState>>,
    state: &AppState,
) -> Result<(), Box<dyn std::error::Error>> {
    let request: WebSocketRequest = serde_json::from_str(text)?;

    match request {
        WebSocketRequest::Subscribe { event_id } => {
            if state.get_event(event_id).is_some() {
                subscriptions.lock().subscribe(event_id);
            }
        }
        WebSocketRequest::Unsubscribe { event_id } => {
            subscriptions.lock().unsubscribe(&event_id);
        }
        WebSocketRequest::SubscribeAll => {
            subscriptions.lock().subscribe_all();
        }
        WebSocketRequest::GetState { event_id } => {
            // 预留：发送当前状态
        }
    }

    Ok(())
}
```

### 心跳机制

```rust
_ = tokio::time::sleep(Duration::from_secs(30)) => {
    let heartbeat = WebSocketMessage::Heartbeat {
        timestamp: chrono::Utc::now(),
    };
    if let Ok(json) = serde_json::to_string(&heartbeat) {
        // 使用 Ping 帧发送心跳
        if sender.send(Message::Ping(json.into_bytes())).await.is_err() {
            break;
        }
    }
}
```

注意：使用 `Message::Ping` 而不是 `Message::Text`，因为 Axum 会自动处理 Pong 响应。

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/websocket.rs
```

### 依赖关系

```
websocket.rs
├── 依赖：
│   ├── axum::extract::ws - WebSocket 类型
│   ├── futures_util::{SinkExt, StreamExt} - 异步流处理
│   ├── parking_lot::Mutex - 同步原语
│   ├── tokio::sync::broadcast - 广播频道
│   ├── uuid::Uuid - UUID 处理
│   ├── super::dto::{WebSocketMessage, WebSocketRequest} - 消息类型
│   └── super::state::AppState - 应用状态
├── 被依赖：
│   └── mod.rs - 注册 ws_handler 路由
```

### 路由注册

```rust
// mod.rs
pub fn create_router(state: AppState) -> Router {
    Router::new()
        // ... 其他路由
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

### 消息流

```
领域事件（DisasterEvent, Alert 等）
    ↓
handlers.rs 调用 state.broadcast(message)
    ↓
broadcast::Sender 分发到所有订阅者
    ↓
WebSocket 任务的 broadcast_rx 接收
    ↓
SubscriptionState.should_receive() 过滤
    ↓
serde_json::to_string() 序列化
    ↓
WebSocket 发送给客户端
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `axum` | WebSocket 升级和类型 |
| `futures-util` | `SinkExt` 和 `StreamExt` trait |
| `parking_lot` | `Mutex`（比标准库更快） |
| `tokio` | 广播通道和时间延迟 |
| `uuid` | UUID 类型 |

### 内部模块依赖

| 模块 | 用途 |
|------|------|
| `super::dto` | WebSocket 消息和请求类型 |
| `super::state` | 应用状态和广播订阅 |

### 与 HTTP API 的集成

```rust
// handlers.rs 中广播事件
pub async fn create_event(...) -> ApiResult<...> {
    // ... 创建事件
    state.broadcast(WebSocketMessage::EventStatusChanged {
        event_id,
        old_status: EventStatusDto::Initializing,
        new_status: response.status,
    });
}

pub async fn acknowledge_alert(...) -> ApiResult<...> {
    // ... 确认警报
    state.broadcast(WebSocketMessage::AlertUpdated {
        event_id,
        alert: response.clone(),
    });
}
```

## 风险、边界与改进建议

### 当前风险

1. **无连接认证**：任何客户端都可以连接 WebSocket，没有身份验证
2. **GetState 未实现**：`GetState` 请求只是记录日志，没有实际功能
3. **消息大小无限制**：没有限制接收/发送的消息大小，可能被攻击
4. **并发连接无限制**：没有最大连接数限制，可能导致资源耗尽
5. **二进制消息忽略**：收到二进制消息只是记录 debug 日志，可能被滥用
6. **订阅验证不完整**：`GetState` 没有验证事件是否存在

### 边界情况

1. **客户端处理慢**：使用 `tokio::sync::broadcast` 的有界通道，慢客户端会触发 `Lagged` 错误
2. **连接突然断开**：`forward_task` 会在发送失败时退出，但可能有短暂延迟
3. **订阅空集合**：当 `event_ids` 为空且 `all_events = false` 时，客户端收不到任何事件消息
4. **心跳超时**：如果客户端在 30 秒内没有响应，连接可能被中间件（如 Nginx）断开
5. **序列化失败**：如果 `WebSocketMessage` 序列化失败，消息会静默丢失

### 改进建议

1. **添加连接认证**：
   ```rust
   pub async fn ws_handler(
       State(state): State<AppState>,
       TypedHeader(auth): TypedHeader<Authorization<Bearer>>,
       ws: WebSocketUpgrade,
   ) -> Result<Response, ApiError> {
       // 验证 token
       validate_token(auth.token())?;
       Ok(ws.on_upgrade(move |socket| handle_socket(socket, state)))
   }
   ```

2. **实现 GetState 功能**：
   ```rust
   WebSocketRequest::GetState { event_id } => {
       if let Some(event) = state.get_event(event_id) {
           let response = WebSocketMessage::EventState {
               event_id,
               event: event_to_response(event),
               survivors: event.survivors().iter().map(survivor_to_response).collect(),
               alerts: state.list_alerts_for_event(event_id).iter().map(alert_to_response).collect(),
           };
           // 发送响应...
       }
   }
   ```

3. **添加消息大小限制**：
   ```rust
   const MAX_MESSAGE_SIZE: usize = 1024 * 1024; // 1MB

   while let Some(Ok(msg)) = receiver.next().await {
       match msg {
           Message::Text(text) => {
               if text.len() > MAX_MESSAGE_SIZE {
                   tracing::warn!("Message too large, dropping");
                   continue;
               }
               // ...
           }
           // ...
       }
   }
   ```

4. **限制并发连接数**：
   ```rust
   use std::sync::atomic::{AtomicUsize, Ordering};

   static CONNECTION_COUNT: AtomicUsize = AtomicUsize::new(0);
   const MAX_CONNECTIONS: usize = 1000;

   pub async fn ws_handler(...) -> Result<Response, ApiError> {
       if CONNECTION_COUNT.load(Ordering::SeqCst) >= MAX_CONNECTIONS {
           return Err(ApiError::ServiceUnavailable {
               message: "Too many connections".to_string(),
           });
       }
       // ...
   }
   ```

5. **改进心跳机制**：
   ```rust
   // 使用 WebSocket Ping/Pong 帧
   _ = tokio::time::sleep(Duration::from_secs(30)) => {
       if sender.send(Message::Ping(vec![])).await.is_err() {
           break;
       }
   }

   // 在客户端消息处理中
   Message::Pong(_) => {
       last_pong = Instant::now();
   }
   ```

6. **添加连接元数据**：
   ```rust
   struct ConnectionInfo {
       connected_at: Instant,
       client_ip: Option<SocketAddr>,
       user_agent: Option<String>,
       messages_sent: AtomicUsize,
       messages_received: AtomicUsize,
   }
   ```

7. **实现消息确认机制**：
   ```rust
   // 添加消息 ID
   #[derive(Serialize)]
   pub struct WebSocketMessage {
       pub id: Uuid,  // 消息唯一 ID
       // ... 其他字段
   }

   // 客户端确认
   pub enum WebSocketRequest {
       Ack { message_id: Uuid },
       // ...
   }
   ```

8. **添加压缩支持**：
   ```rust
   use axum::extract::ws::WebSocketUpgrade;

   pub async fn ws_handler(ws: WebSocketUpgrade) -> Response {
       ws.on_upgrade_with_config(
           handle_socket,
           WebSocketConfig::default().compression(true),
       )
   }
   ```

9. **改进错误处理**：
   ```rust
   // 序列化错误不应静默处理
   if let Ok(json) = serde_json::to_string(&msg) {
       // 发送
   } else {
       tracing::error!("Failed to serialize WebSocket message");
       // 发送错误消息给客户端
   }
   ```

10. **添加连接统计**：
    ```rust
    impl AppState {
        pub fn connection_metrics(&self) -> ConnectionMetrics {
            ConnectionMetrics {
                active_connections: CONNECTION_COUNT.load(Ordering::SeqCst),
                subscriber_count: self.subscriber_count(),
            }
        }
    }
    ```

### 测试覆盖

当前模块包含基础单元测试：
- `test_subscription_state`：验证订阅状态管理
- `test_should_receive`：验证消息过滤逻辑

建议增加：
- WebSocket 连接集成测试
- 心跳超时测试
- 消息序列化/反序列化测试
- 并发连接测试
- 慢客户端 Lagged 处理测试
- 认证流程测试
