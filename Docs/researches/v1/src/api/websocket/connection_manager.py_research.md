# WebSocket Connection Manager - 研究文档

## 场景与职责

`v1/src/api/websocket/connection_manager.py` 是 WiFi-DensePose API 的核心 WebSocket 连接管理模块。该模块负责管理所有 WebSocket 客户端连接的生命周期，包括连接的建立、维护、消息广播和清理。

**核心职责：**
1. **连接生命周期管理**：处理客户端连接的建立、断开和清理
2. **消息路由与广播**：支持按流类型、区域 ID 等条件进行定向广播
3. **连接状态监控**：跟踪连接活跃度、发送心跳检测、清理僵尸连接
4. **性能指标收集**：收集连接统计信息、消息吞吐量、错误率等指标

**应用场景：**
- 实时姿态数据流推送给多个客户端
- 系统事件（如跌倒检测、入侵警报）的实时通知
- 多区域监控场景下的定向消息推送
- 大规模并发连接的管理（支持数百个并发 WebSocket 连接）

## 功能点目的

### 1. WebSocketConnection 类

封装单个 WebSocket 连接的状态和行为：
- **连接元数据管理**：客户端 ID、流类型、订阅区域、连接时间等
- **消息发送封装**：提供 `send_json()` 和 `send_text()` 方法
- **配置动态更新**：支持运行时更新订阅区域和配置参数
- **过滤匹配**：根据流类型、区域 ID 等条件判断是否接收消息

### 2. ConnectionManager 类

管理所有 WebSocket 连接：
- **连接注册与注销**：`connect()` / `disconnect()` / `disconnect_all()`
- **定向消息发送**：`send_to_client()` 单播，`broadcast()` 组播
- **动态配置更新**：`update_client_config()` 支持运行时修改订阅
- **连接状态查询**：`get_client_status()` / `get_connected_clients()` / `get_connection_stats()`
- **性能指标**：`get_metrics()` 提供详细的连接和消息统计
- **健康维护**：`ping_clients()` / `cleanup_inactive_connections()` 保持连接健康

## 具体技术实现

### 关键数据结构

```python
# 连接存储结构
self.connections: Dict[str, WebSocketConnection] = {}
# 键：client_id (UUID 字符串)
# 值：WebSocketConnection 实例

# 按流类型索引
self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)
# 键：stream_type ("pose", "events" 等)
# 值：该类型下的 client_id 集合

# 按区域索引
self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)
# 键：zone_id (区域标识符)
# 值：订阅该区域的 client_id 集合

# 性能指标
self.metrics = {
    "total_connections": 0,      # 历史总连接数
    "active_connections": 0,     # 当前活跃连接数
    "messages_sent": 0,          # 发送消息总数
    "errors": 0,                 # 错误计数
    "start_time": datetime       # 启动时间
}
```

### 核心流程

#### 1. 连接建立流程
```
connect(websocket, stream_type, zone_ids, **config)
    ├── 生成 UUID 作为 client_id
    ├── 创建 WebSocketConnection 实例
    ├── 存储到 connections 字典
    ├── 按 stream_type 索引到 connections_by_type
    ├── 按 zone_id 索引到 connections_by_zone
    └── 更新 metrics
```

#### 2. 广播流程
```
broadcast(data, stream_type=None, zone_ids=None, **filters)
    ├── _get_matching_clients() 获取匹配客户端
    │   ├── 按 stream_type 过滤 (使用 connections_by_type)
    │   ├── 按 zone_ids 过滤 (使用 connections_by_zone)
    │   └── 应用额外 filters
    ├── 遍历匹配客户端发送消息
    ├── 记录失败客户端
    └── 清理失败连接
```

#### 3. 后台清理任务
```
_start_cleanup_task()
    └── cleanup_loop() (每 60 秒执行)
        ├── cleanup_inactive_connections()
        │   └── 断开 5 分钟无响应的连接
        └── ping_clients() (每 2 分钟)
            └── 发送心跳检测
```

### 关键算法

#### 区域匹配逻辑
```python
def matches_filter(self, stream_type=None, zone_ids=None, **filters) -> bool:
    # 1. 检查流类型匹配
    if stream_type and self.stream_type != stream_type:
        return False
    
    # 2. 检查区域匹配
    if zone_ids:
        if not self.zone_ids:  # 连接监听所有区域
            return True
        if not any(zone in self.zone_ids for zone in zone_ids):
            return False
    
    # 3. 检查额外过滤器
    for key, value in filters.items():
        if key in self.config and self.config[key] != value:
            return False
    
    return True
```

#### 僵尸连接检测
```python
async def cleanup_inactive_connections(self):
    stale_threshold = timedelta(minutes=5)
    
    for client_id, connection in self.connections.items():
        # 检查连接是否标记为不活跃
        if not connection.is_active:
            stale_clients.append(client_id)
            continue
        
        # 检查是否超过 5 分钟无 ping 响应
        if now - connection.last_ping > stale_threshold:
            stale_clients.append(client_id)
```

## 关键代码路径与文件引用

### 当前文件
- **路径**: `v1/src/api/websocket/connection_manager.py`
- **大小**: 15,951 bytes
- **行数**: 461 行
- **类**: `WebSocketConnection` (行 18-105), `ConnectionManager` (行 108-458)

### 依赖文件

| 文件/模块 | 类型 | 说明 |
|-----------|------|------|
| `fastapi.WebSocket` | 外部库 | FastAPI WebSocket 类 |
| `fastapi.WebSocketDisconnect` | 外部库 | WebSocket 断开异常 |
| `asyncio` | 标准库 | 异步任务管理 |
| `uuid` | 标准库 | 生成 client_id |
| `datetime` | 标准库 | 时间戳管理 |
| `collections.defaultdict` | 标准库 | 索引数据结构 |

### 调用方文件

| 文件路径 | 使用方式 | 具体用途 |
|----------|----------|----------|
| `v1/src/api/main.py` | `from src.api.websocket.connection_manager import connection_manager` | 应用生命周期管理，启动/关闭时初始化和清理 |
| `v1/src/api/routers/stream.py` | 同上 | WebSocket 端点处理，客户端连接/断开管理 |
| `v1/src/services/orchestrator.py` | 同上 | 服务编排器，系统启动时注册连接管理器 |
| `v1/src/api/websocket/pose_stream.py` | 通过构造函数注入 | PoseStreamHandler 使用其广播姿态数据 |

### 测试文件

| 文件路径 | 测试内容 |
|----------|----------|
| `v1/tests/integration/test_websocket_streaming.py` | WebSocket 连接、广播、断开流程的集成测试 |

## 依赖与外部交互

### 外部库依赖

```python
from fastapi import WebSocket, WebSocketDisconnect
```

- **FastAPI**: 提供 WebSocket 抽象和异常类型
- **Pydantic**: 通过 FastAPI 间接依赖，用于数据验证

### 运行时交互

```
ConnectionManager
├── WebSocket 客户端 (浏览器/移动端)
│   ├── 接收: JSON 数据流
│   └── 发送: ping, config_update, status_request
├── PoseStreamHandler
│   └── 调用: broadcast() 推送姿态数据
├── Stream Router (stream.py)
│   ├── 调用: connect() 注册新连接
│   └── 调用: disconnect() 清理断开连接
└── ServiceOrchestrator
    ├── 调用: start() 启动后台任务
    └── 调用: shutdown() 关闭所有连接
```

### 配置依赖

通过 `src.config.settings` 获取以下配置：
- `enable_websockets`: 是否启用 WebSocket 支持
- `websocket_ping_interval`: 心跳间隔（默认 60 秒）
- `websocket_timeout`: 连接超时时间（默认 300 秒）

## 风险、边界与改进建议

### 当前风险

#### 1. 内存泄漏风险
- **问题**: `connections_by_zone` 索引在客户端断开时可能未完全清理
- **代码位置**: 行 177-178，仅清理连接显式声明的 zone_ids
- **影响**: 长期运行后可能积累僵尸索引条目

#### 2. 并发安全问题
- **问题**: `metrics` 字典的更新非原子操作
- **代码位置**: 行 155-156, 219, 224
- **场景**: 高并发广播时可能出现计数不一致

#### 3. 异常处理不完善
- **问题**: `send_json()` 异常时直接设置 `is_active = False`，但依赖调用方处理
- **代码位置**: 行 44-46
- **风险**: 异常被重新抛出后可能导致重复清理

#### 4. 全局单例问题
- **问题**: 行 461 的全局 `connection_manager` 实例在测试中难以隔离
- **影响**: 测试用例之间可能产生状态污染

### 边界情况

#### 1. 大规模并发
- **场景**: 1000+ 并发连接
- **瓶颈**: `_get_matching_clients()` 遍历所有连接（行 339-368）
- **复杂度**: O(N*M)，N=连接数，M=过滤条件数

#### 2. 快速连接/断开
- **场景**: 客户端频繁重连
- **风险**: `uuid.uuid4()` 可能生成重复 ID（理论概率极低但非零）
- **metrics 计数**: `total_connections` 可能溢出（Python int 无上限，但语义上不合理）

#### 3. 区域订阅动态变更
- **场景**: 客户端运行时切换监控区域
- **处理**: `update_client_config()` 行 266-288
- **边界**: 新旧区域集合的差集计算正确，但无事务保证

### 改进建议

#### 1. 并发安全优化
```python
# 建议添加 asyncio.Lock 保护关键操作
self._lock = asyncio.Lock()

async def broadcast(self, ...):
    async with self._lock:
        # 受保护的计数更新
        self.metrics["messages_sent"] += 1
```

#### 2. 索引清理验证
```python
async def disconnect(self, client_id: str) -> bool:
    # 添加验证：确保所有索引都被清理
    for zone_id in list(self.connections_by_zone.keys()):
        if client_id in self.connections_by_zone[zone_id]:
            self.connections_by_zone[zone_id].discard(client_id)
```

#### 3. 性能优化
```python
# 使用更高效的数据结构
from sortedcontainers import SortedSet  # 或类似实现

# 对热点区域使用缓存
@functools.lru_cache(maxsize=128)
def _get_cached_matching_clients(stream_type, zone_ids_tuple):
    ...
```

#### 4. 可观测性增强
```python
# 添加结构化日志和追踪
import structlog

logger = structlog.get_logger()

async def broadcast(self, data, ...):
    with tracer.start_as_current_span("websocket.broadcast"):
        logger.info(
            "broadcasting_message",
            stream_type=stream_type,
            zone_ids=zone_ids,
            recipient_count=len(matching_clients)
        )
```

#### 5. 配置化阈值
```python
# 将硬编码阈值改为配置
stale_threshold = timedelta(
    seconds=getattr(settings, 'websocket_stale_timeout', 300)
)
```

### 测试覆盖建议

1. **并发测试**: 模拟 100+ 并发连接同时广播
2. **压力测试**: 持续运行 24 小时，监控内存使用
3. **故障注入**: 模拟客户端异常断开、网络分区
4. **边界测试**: 空 zone_ids、特殊字符 zone_id、超大配置参数
