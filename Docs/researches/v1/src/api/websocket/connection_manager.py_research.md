# WebSocket Connection Manager (`connection_manager.py`) 研究文档

## 场景与职责

`v1/src/api/websocket/connection_manager.py` 是 WiFi-DensePose API 的 **WebSocket 连接管理核心模块**，负责管理所有客户端 WebSocket 连接的生命周期。该模块在实时姿态数据流架构中扮演**中央协调器**角色：

- **连接管理**：接受、注册、断开客户端 WebSocket 连接
- **消息路由**：根据流类型（stream_type）和区域（zone_ids）过滤并广播消息
- **状态监控**：追踪连接健康状态、统计指标和活跃度
- **资源清理**：自动清理失效连接，防止资源泄漏

### 典型使用场景
1. 前端可视化界面订阅特定区域的实时姿态数据
2. 监控系统接收系统事件通知（如跌倒检测告警）
3. 管理后台查询当前连接状态和统计信息

## 功能点目的

### 1. WebSocketConnection 类（行 18-105）
**目的**：封装单个 WebSocket 连接的元数据和操作

| 功能 | 说明 |
|------|------|
| 连接元数据 | client_id, stream_type, zone_ids, connected_at, last_ping |
| 消息发送 | `send_json()`, `send_text()` 带异常处理和状态标记 |
| 配置更新 | `update_config()` 支持动态修改 zone_ids 等参数 |
| 过滤匹配 | `matches_filter()` 用于广播时的客户端筛选 |
| 状态查询 | `get_info()` 返回完整的连接信息字典 |

### 2. ConnectionManager 类（行 108-457）
**目的**：集中管理所有 WebSocket 连接

#### 核心功能矩阵

| 功能类别 | 方法 | 说明 |
|----------|------|------|
| 连接生命周期 | `connect()` | 注册新连接，生成 UUID，建立索引 |
| | `disconnect()` | 断开指定连接，清理索引 |
| | `disconnect_all()` | 断开所有连接（用于服务关闭） |
| 消息发送 | `send_to_client()` | 单播到指定客户端 |
| | `broadcast()` | 按 stream_type/zone_ids 过滤广播 |
| 配置管理 | `update_client_config()` | 更新客户端配置，同步 zone 索引 |
| 状态查询 | `get_client_status()` | 获取单个客户端状态 |
| | `get_connected_clients()` | 获取所有客户端列表 |
| | `get_connection_stats()` | 获取连接统计（按类型/区域分组） |
| | `get_metrics()` | 获取详细指标（含消息速率、错误率） |
| 健康维护 | `ping_clients()` | 向所有客户端发送心跳 ping |
| | `cleanup_inactive_connections()` | 清理 5 分钟无响应的连接 |
| 生命周期 | `start()` / `shutdown()` | 启动/关闭管理器，启停后台任务 |

### 3. 后台清理任务（行 423-442）
**目的**：自动化连接健康维护

```python
async def cleanup_loop():
    while True:
        await asyncio.sleep(60)  # 每分钟执行
        await self.cleanup_inactive_connections()
        if datetime.utcnow().minute % 2 == 0:
            await self.ping_clients()  # 每 2 分钟发送心跳
```

## 具体技术实现

### 关键数据结构

#### 1. 连接存储索引（行 111-114）
```python
self.connections: Dict[str, WebSocketConnection] = {}  # client_id -> 连接对象
self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)  # stream_type -> client_ids
self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)  # zone_id -> client_ids
```

**设计意图**：
- 主索引 `connections` 提供 O(1) 的客户端查找
- 辅助索引 `connections_by_type` 和 `connections_by_zone` 加速广播时的过滤
- 使用 `Set` 确保 O(1) 的成员检查和高效的交集/并集操作

#### 2. 指标统计（行 115-121）
```python
self.metrics = {
    "total_connections": 0,      # 累计连接数
    "active_connections": 0,     # 当前活跃连接数
    "messages_sent": 0,          # 累计发送消息数
    "errors": 0,                 # 累计错误数
    "start_time": datetime.utcnow()  # 启动时间
}
```

### 关键流程

#### 1. 连接注册流程（`connect()` 方法，行 125-164）
```
1. 生成 UUID 作为 client_id
2. 创建 WebSocketConnection 对象
3. 存入 connections 字典
4. 更新 connections_by_type 索引
5. 更新 connections_by_zone 索引（如有指定 zone_ids）
6. 更新 metrics
7. 返回 client_id
```

#### 2. 广播过滤流程（`_get_matching_clients()` 方法，行 332-368）
```
1. 从所有连接开始（candidates = all connections）
2. 如有 stream_type 过滤，与 connections_by_type[stream_type] 取交集
3. 如有 zone_ids 过滤：
   a. 收集所有指定 zone 的连接
   b. 添加监听所有 zone 的连接（zone_ids 为空列表）
   c. 与 candidates 取交集
4. 遍历 candidates，检查 connection.is_active 和 matches_filter()
5. 返回匹配的 client_id 列表
```

#### 3. 连接断开流程（`disconnect()` 方法，行 166-199）
```
1. 检查 client_id 是否存在
2. 从 connections_by_type 移除
3. 从 connections_by_zone 移除（遍历所有关联 zone）
4. 关闭 WebSocket 连接（如仍活跃）
5. 从 connections 字典删除
6. 更新 metrics
```

### 协议与消息格式

#### 心跳消息（`ping_clients()`）
```json
{
    "type": "ping",
    "timestamp": "2026-04-05T08:13:15.083855"
}
```

#### 连接信息（`get_info()`）
```json
{
    "client_id": "uuid-string",
    "stream_type": "pose",
    "zone_ids": ["zone_1", "zone_2"],
    "config": {...},
    "connected_at": "2026-04-05T08:00:00",
    "last_ping": "2026-04-05T08:10:00",
    "message_count": 150,
    "is_active": true,
    "uptime_seconds": 795
}
```

## 关键代码路径与文件引用

### 内部调用关系

```
connection_manager.py
├── WebSocketConnection
│   ├── send_json() → FastAPI WebSocket.send_json()
│   ├── send_text() → FastAPI WebSocket.send_text()
│   ├── update_config() → 更新 zone_ids 触发索引重建
│   └── matches_filter() → 用于广播过滤
└── ConnectionManager
    ├── connect() ← 被 stream.py websocket endpoints 调用
    ├── disconnect() ← 被 stream.py 和 shutdown 调用
    ├── broadcast() ← 被 pose_stream.py 调用
    └── start/shutdown ← 被 main.py lifespan 调用
```

### 外部调用方

| 调用方文件 | 调用方法 | 用途 |
|------------|----------|------|
| `v1/src/api/routers/stream.py:101` | `connect()` | WebSocket 连接建立 |
| `v1/src/api/routers/stream.py:152` | `disconnect()` | WebSocket 断开 |
| `v1/src/api/routers/stream.py:243` | `update_client_config()` | 更新配置 |
| `v1/src/api/routers/stream.py:253` | `get_client_status()` | 查询状态 |
| `v1/src/api/routers/stream.py:275` | `get_connection_stats()` | 连接统计 |
| `v1/src/api/routers/stream.py:341` | `disconnect_all()` | 停止流服务 |
| `v1/src/api/routers/stream.py:429` | `broadcast()` | 广播消息 |
| `v1/src/api/routers/stream.py:453` | `get_metrics()` | 性能指标 |
| `v1/src/api/websocket/pose_stream.py:164` | `broadcast()` | 推送姿态数据 |
| `v1/src/api/websocket/pose_stream.py:202` | `send_to_client()` | 发送订阅确认 |
| `v1/src/api/main.py:122` | `shutdown()` | 应用关闭 |
| `v1/src/api/main.py:343` | `get_connection_stats()` | API 状态查询 |
| `v1/src/api/main.py:368` | `get_metrics()` | 指标查询 |
| `v1/src/app.py:37` | `start()` | 应用启动 |
| `v1/src/app.py:54` | `shutdown()` | 应用关闭 |
| `v1/src/services/orchestrator.py:68` | 全局实例引用 | 服务注册 |
| `v1/src/services/orchestrator.py:232` | `shutdown()` | 服务关闭 |
| `v1/src/services/orchestrator.py:312` | `reset()` | 服务重置 |
| `v1/src/services/metrics.py:211` | `get_connection_stats()` | 指标收集 |

### 全局实例（行 460-461）
```python
# Global connection manager instance
connection_manager = ConnectionManager()
```

**使用模式**：单例模式，整个应用共享同一个 ConnectionManager 实例

## 依赖与外部交互

### 上游依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `asyncio` | Python 标准库 | 异步任务管理 |
| `json` | Python 标准库 | 消息序列化（间接） |
| `logging` | Python 标准库 | 日志记录 |
| `uuid` | Python 标准库 | 生成 client_id |
| `datetime` | Python 标准库 | 时间戳管理 |
| `collections.defaultdict` | Python 标准库 | 索引数据结构 |
| `fastapi.WebSocket` / `WebSocketDisconnect` | FastAPI | WebSocket 基础功能 |

### 下游依赖

- `pose_stream.py`：依赖 ConnectionManager 广播姿态数据
- `stream.py`：WebSocket 端点直接操作 ConnectionManager
- `main.py` / `app.py`：应用生命周期管理
- `orchestrator.py`：服务编排
- `metrics.py`：指标收集

## 风险、边界与改进建议

### 当前风险

#### 1. **并发安全问题**
```python
# 潜在问题：broadcast() 方法中
for client_id in matching_clients:
    success = await self.send_to_client(client_id, data)
```
- 虽然 Python asyncio 是单线程的，但在高并发场景下，连接可能在遍历过程中被断开
- `send_to_client()` 内部的异常处理会标记连接为 inactive，但不会立即从字典移除

#### 2. **内存泄漏风险**
- `connections_by_zone` 索引使用 `defaultdict(set)`，当 zone 的所有客户端都断开时，空 set 不会自动清理
- 长期运行可能导致 `connections_by_zone` 累积大量空 set

#### 3. **硬编码阈值**
```python
stale_threshold = timedelta(minutes=5)  # 5 minutes without ping
```
- 清理阈值硬编码，无法根据部署环境调整
- 对于高频交易场景可能太长，对于低频场景可能太短

#### 4. **缺乏连接数限制**
- `connect()` 方法没有最大连接数限制
- 可能被恶意客户端耗尽资源

### 边界情况

#### 1. **Zone 过滤逻辑边界**
```python
if zone_ids:
    if not self.zone_ids:  # Connection listens to all zones
        return True
```
- 当连接未指定 zone_ids（空列表）时，视为监听所有 zone
- 这与 `None` 的处理方式不同，可能导致混淆

#### 2. **异常处理边界**
```python
try:
    await connection.websocket.close()
except Exception:
    pass  # Connection might already be closed
```
- 静默吞掉所有异常，可能隐藏真正的错误

#### 3. **后台任务启动边界**
```python
try:
    self._cleanup_task = asyncio.create_task(cleanup_loop())
except RuntimeError:
    # No event loop running, will start later
    logger.debug("No event loop running, cleanup task will start later")
```
- 如果启动时无事件循环，清理任务永远不会自动启动
- 依赖 `start()` 方法被调用时已有事件循环

### 改进建议

#### 1. **添加连接数限制**
```python
async def connect(self, ...):
    if len(self.connections) >= self.max_connections:
        raise ConnectionLimitExceeded(f"Max connections ({self.max_connections}) reached")
    # ...
```

#### 2. **可配置的清理阈值**
```python
class ConnectionManager:
    def __init__(self, stale_threshold_minutes: int = 5):
        self.stale_threshold = timedelta(minutes=stale_threshold_minutes)
```

#### 3. **定期清理空 zone 索引**
```python
async def cleanup_inactive_connections(self):
    # ... 现有清理逻辑 ...
    
    # 清理空的 zone 索引
    empty_zones = [zone_id for zone_id, clients in self.connections_by_zone.items() if not clients]
    for zone_id in empty_zones:
        del self.connections_by_zone[zone_id]
```

#### 4. **增强异常日志**
```python
except Exception as e:
    logger.warning(f"Failed to close WebSocket for client {client_id}: {e}")
```

#### 5. **连接速率限制**
```python
from datetime import datetime, timedelta

class ConnectionManager:
    def __init__(self):
        self._connection_attempts: Dict[str, List[datetime]] = {}  # IP -> 尝试时间列表
    
    async def connect(self, websocket, ...):
        client_ip = websocket.client.host
        if self._is_rate_limited(client_ip):
            raise RateLimitExceeded("Too many connection attempts")
        # ...
```

### 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 功能完整性 | ⭐⭐⭐⭐⭐ | 覆盖连接管理全生命周期 |
| 代码可读性 | ⭐⭐⭐⭐⭐ | 结构清晰，命名规范 |
| 异常处理 | ⭐⭐⭐ | 部分异常静默处理，不够细致 |
| 可配置性 | ⭐⭐ | 多个阈值硬编码 |
| 安全性 | ⭐⭐⭐ | 缺乏连接数限制和速率限制 |
| 性能 | ⭐⭐⭐⭐ | 使用索引加速过滤，但广播仍是 O(n) |

### 测试覆盖

相关测试文件：`v1/tests/integration/test_websocket_streaming.py`

测试内容：
- WebSocket 连接建立和断开
- 消息处理（ping、config update）
- 并发连接测试
- 消息吞吐量测试

**注意**：测试文件使用了 Mock 对象，未测试真实的 ConnectionManager 实现

---

**研究完成时间**: 2026-04-05  
**文件大小**: 15,951 bytes  
**代码行数**: 461 行
