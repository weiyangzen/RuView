# WebSocket API 模块研究报告

## 1. 场景与职责

### 1.1 模块定位

`v1/src/api/websocket` 是 WiFi-DensePose 系统的实时数据流 WebSocket 处理模块，负责：
- 管理客户端 WebSocket 连接生命周期
- 实时广播姿态估计数据到多个订阅客户端
- 支持基于 Zone（区域）的数据过滤和订阅
- 提供系统事件通知机制

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| 实时监控 | 前端 UI 实时接收人体姿态检测结果 |
| 多区域监控 | 客户端订阅特定 Zone 的数据流 |
| 事件通知 | 系统事件（如配置变更）实时推送 |
| 历史数据回放 | 按需请求历史姿态数据 |

### 1.3 系统架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                        客户端 (Browser/App)                  │
└───────────────────────────┬─────────────────────────────────┘
                            │ WebSocket (ws://localhost:8000)
┌───────────────────────────▼─────────────────────────────────┐
│  v1/src/api/websocket/                                       │
│  ├─ connection_manager.py  (连接生命周期管理)                │
│  └─ pose_stream.py         (姿态数据流处理)                  │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│  v1/src/api/routers/stream.py  (HTTP + WebSocket 路由)       │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│  v1/src/services/                                            │
│  ├─ pose_service.py        (姿态估计服务)                    │
│  └─ stream_service.py      (流服务管理)                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 ConnectionManager 功能

| 功能 | 目的 | 关键方法 |
|------|------|----------|
| 连接管理 | 维护所有活跃 WebSocket 连接 | `connect()`, `disconnect()` |
| 索引优化 | 按 stream_type 和 zone_id 索引，加速广播 | `connections_by_type`, `connections_by_zone` |
| 广播分发 | 向匹配的客户端发送数据 | `broadcast()` |
| 心跳检测 | 定期清理僵尸连接 | `ping_clients()`, `cleanup_inactive_connections()` |
| 统计监控 | 提供连接统计和性能指标 | `get_metrics()`, `get_connection_stats()` |

### 2.2 PoseStreamHandler 功能

| 功能 | 目的 | 关键方法 |
|------|------|----------|
| 数据流控制 | 启动/停止姿态数据流 | `start_streaming()`, `stop_streaming()` |
| 数据处理 | 从 PoseService 获取并处理数据 | `_stream_loop()` |
| 区域过滤 | 按 Zone 分发数据 | `_broadcast_pose_data()` |
| 订阅管理 | 管理客户端订阅配置 | `handle_client_subscription()` |
| 历史数据 | 支持历史数据查询 | `send_historical_data()` |
| 系统事件 | 广播系统级事件 | `broadcast_system_event()` |

### 2.3 Stream Router 功能

| 端点 | 类型 | 功能 |
|------|------|------|
| `/api/v1/stream/pose` | WebSocket | 姿态数据实时流 |
| `/api/v1/stream/events` | WebSocket | 系统事件流 |
| `/api/v1/stream/status` | HTTP GET | 获取流状态 |
| `/api/v1/stream/start` | HTTP POST | 启动流服务 |
| `/api/v1/stream/stop` | HTTP POST | 停止流服务 |
| `/api/v1/stream/clients` | HTTP GET | 获取连接客户端列表 |
| `/api/v1/stream/broadcast` | HTTP POST | 向客户端广播消息 |
| `/api/v1/stream/metrics` | HTTP GET | 获取流指标 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### WebSocketConnection (connection_manager.py:18-106)
```python
class WebSocketConnection:
    """单个 WebSocket 连接的元数据封装"""
    
    websocket: WebSocket          # FastAPI WebSocket 对象
    client_id: str                # UUID 生成的唯一标识
    stream_type: str              # "pose" | "events"
    zone_ids: List[str]           # 订阅的区域列表
    config: Dict[str, Any]        # 客户端配置 (fps, confidence 等)
    connected_at: datetime        # 连接建立时间
    last_ping: datetime           # 最后心跳时间
    message_count: int            # 发送消息计数
    is_active: bool               # 连接活跃状态
```

#### ConnectionManager 索引结构 (connection_manager.py:108-124)
```python
class ConnectionManager:
    """连接管理器 - 使用多重索引优化广播性能"""
    
    connections: Dict[str, WebSocketConnection]           # client_id -> connection
    connections_by_type: Dict[str, Set[str]]              # stream_type -> client_ids
    connections_by_zone: Dict[str, Set[str]]              # zone_id -> client_ids
    metrics: Dict[str, Any]                               # 性能指标统计
```

#### PoseStreamData (pose_stream.py:21-30)
```python
class PoseStreamData(BaseModel):
    """姿态流数据模型 - Pydantic 验证"""
    
    timestamp: datetime           # 数据时间戳
    zone_id: str                  # 区域标识
    pose_data: Dict[str, Any]     # 姿态估计数据
    confidence: float             # 置信度 (0.0-1.0)
    activity: Optional[str]       # 检测到的活动
    metadata: Optional[Dict]      # 附加元数据
```

### 3.2 关键流程

#### 3.2.1 WebSocket 连接建立流程

```
客户端请求 WebSocket 连接
       │
       ▼
┌─────────────────────────────────────┐
│ stream.py:websocket_pose_stream()   │
│ 1. 调用 websocket.accept()          │
│ 2. 检查认证 (如果启用)              │
│ 3. 解析 zone_ids 参数               │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ connection_manager.connect()        │
│ 1. 生成 UUID client_id              │
│ 2. 创建 WebSocketConnection         │
│ 3. 添加到 connections 字典          │
│ 4. 更新 connections_by_type 索引    │
│ 5. 更新 connections_by_zone 索引    │
│ 6. 更新 metrics                     │
└──────────────┬──────────────────────┘
               │
               ▼
        发送 connection_established 消息
```

**代码路径**: `v1/src/api/routers/stream.py:68-153`

#### 3.2.2 数据广播流程

```
PoseStreamHandler._stream_loop()
       │
       ▼
┌─────────────────────────────────────┐
│ 1. 调用 pose_service.get_current_pose_data() │
│ 2. 按 zone_id 分组数据              │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ _process_and_broadcast_pose_data()  │
│ 1. 创建 PoseStreamData 对象         │
│ 2. 过滤低置信度数据                 │
│ 3. 调用 _broadcast_pose_data()      │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ connection_manager.broadcast()      │
│ 1. 调用 _get_matching_clients()     │
│    - 按 stream_type 过滤            │
│    - 按 zone_ids 过滤               │
│ 2. 遍历匹配客户端发送数据           │
│ 3. 清理失败连接                     │
└─────────────────────────────────────┘
```

**代码路径**: `v1/src/api/websocket/pose_stream.py:80-173`

#### 3.2.3 客户端匹配算法

```python
def _get_matching_clients(
    self,
    stream_type: Optional[str] = None,
    zone_ids: Optional[List[str]] = None,
    **filters
) -> List[str]:
    """高效的多维度客户端匹配"""
    
    candidates = set(self.connections.keys())
    
    # 1. 按 stream_type 过滤 (使用预建索引)
    if stream_type:
        type_clients = self.connections_by_type.get(stream_type, set())
        candidates &= type_clients
    
    # 2. 按 zone_ids 过滤 (使用预建索引)
    if zone_ids:
        zone_clients = set()
        for zone_id in zone_ids:
            zone_clients.update(self.connections_by_zone.get(zone_id, set()))
        
        # 包含监听所有 zone 的客户端 (zone_ids 为空)
        all_zone_clients = {
            client_id for client_id, conn in self.connections.items()
            if not conn.zone_ids
        }
        zone_clients.update(all_zone_clients)
        candidates &= zone_clients
    
    # 3. 按附加 filters 过滤
    return [cid for cid in candidates if self.connections[cid].is_active]
```

**代码路径**: `v1/src/api/websocket/connection_manager.py:332-368`

### 3.3 通信协议

#### 3.3.1 客户端 -> 服务器 消息类型

| 消息类型 | 格式 | 处理函数 | 功能 |
|----------|------|----------|------|
| ping | `{"type": "ping"}` | handle_websocket_message() | 心跳检测 |
| update_config | `{"type": "update_config", "config": {...}}` | handle_websocket_message() | 更新订阅配置 |
| get_status | `{"type": "get_status"}` | handle_websocket_message() | 获取连接状态 |

#### 3.3.2 服务器 -> 客户端 消息类型

| 消息类型 | 触发条件 | 格式示例 |
|----------|----------|----------|
| connection_established | 连接成功 | `{"type": "connection_established", "client_id": "...", "config": {...}}` |
| pose_data | 新姿态数据 | `{"type": "pose_data", "timestamp": "...", "zone_id": "...", "data": {...}}` |
| pong | 响应 ping | `{"type": "pong", "timestamp": "..."}` |
| config_updated | 配置更新 | `{"type": "config_updated", "config": {...}}` |
| system_event | 系统事件 | `{"type": "system_event", "event_type": "...", "data": {...}}` |
| error | 错误发生 | `{"type": "error", "message": "..."}` |

### 3.4 配置参数

#### WebSocket 相关配置 (settings.py)

```python
# 流配置
stream_fps: int = 30                    # 流帧率
stream_buffer_size: int = 100           # 流缓冲区大小
websocket_ping_interval: int = 60       # 心跳间隔 (秒)
websocket_timeout: int = 300            # 连接超时 (秒)

# 功能开关
enable_websockets: bool = True          # 启用 WebSocket
enable_real_time_processing: bool = True # 启用实时处理
```

#### PoseStreamHandler 默认配置 (pose_stream.py:47-52)

```python
stream_config = {
    "fps": 30,                          # 默认帧率
    "min_confidence": 0.5,              # 最小置信度阈值
    "include_metadata": True,           # 包含元数据
    "buffer_size": 100                  # 缓冲区大小
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `v1/src/api/websocket/__init__.py` | 8 | 模块导出 |
| `v1/src/api/websocket/connection_manager.py` | 461 | 连接生命周期管理 |
| `v1/src/api/websocket/pose_stream.py` | 384 | 姿态数据流处理 |
| `v1/src/api/routers/stream.py` | 465 | WebSocket/HTTP 路由 |
| `v1/src/api/main.py` | 430 | FastAPI 应用生命周期 |

### 4.2 关键代码行引用

#### ConnectionManager

| 功能 | 代码位置 |
|------|----------|
| 连接注册 | `connection_manager.py:125-164` |
| 连接断开 | `connection_manager.py:166-199` |
| 广播发送 | `connection_manager.py:230-264` |
| 客户端匹配 | `connection_manager.py:332-368` |
| 心跳检测 | `connection_manager.py:370-389` |
| 清理任务 | `connection_manager.py:391-414` |
| 全局实例 | `connection_manager.py:461` |

#### PoseStreamHandler

| 功能 | 代码位置 |
|------|----------|
| 流控制 | `pose_stream.py:54-78` |
| 主循环 | `pose_stream.py:80-110` |
| 数据处理 | `pose_stream.py:112-138` |
| 广播 | `pose_stream.py:140-173` |
| 订阅管理 | `pose_stream.py:175-211` |
| 历史数据 | `pose_stream.py:213-270` |

#### Stream Router

| 功能 | 代码位置 |
|------|----------|
| Pose WebSocket | `stream.py:68-153` |
| Events WebSocket | `stream.py:155-227` |
| 消息处理 | `stream.py:230-264` |
| 状态端点 | `stream.py:268-298` |
| 启动/停止 | `stream.py:301-353` |

### 4.3 服务初始化流程

```python
# v1/src/api/main.py:59-91
async def initialize_services(app: FastAPI):
    """服务初始化顺序"""
    
    # 1. 硬件服务
    hardware_service = get_hardware_service()
    await hardware_service.initialize()
    
    # 2. 姿态服务
    pose_service = get_pose_service()
    await pose_service.initialize()
    
    # 3. 流服务
    stream_service = get_stream_service()
    await stream_service.initialize()
    
    # 4. PoseStreamHandler (依赖上述服务)
    pose_stream_handler = PoseStreamHandler(
        connection_manager=connection_manager,
        pose_service=pose_service,
        stream_service=stream_service
    )
    
    # 存储到 app.state
    app.state.pose_stream_handler = pose_stream_handler
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
v1/src/api/websocket/
    ├── connection_manager.py
    │   └── fastapi.WebSocket, WebSocketDisconnect
    │   └── datetime, collections.defaultdict
    │
    └── pose_stream.py
        ├── fastapi.WebSocket
        ├── pydantic.BaseModel
        ├── src.api.websocket.connection_manager.ConnectionManager
        ├── src.services.pose_service.PoseService
        └── src.services.stream_service.StreamService
```

### 5.2 外部服务依赖

| 服务 | 文件 | 用途 |
|------|------|------|
| PoseService | `v1/src/services/pose_service.py` | 获取姿态估计数据 |
| StreamService | `v1/src/services/stream_service.py` | 流服务状态管理 |
| HardwareService | `v1/src/services/hardware_service.py` | 硬件状态 |

### 5.3 配置依赖

| 配置 | 文件 | 用途 |
|------|------|------|
| Settings | `v1/src/config/settings.py` | WebSocket 超时、功能开关 |
| DomainConfig | `v1/src/config/domains.py` | 最大连接数限制 |

### 5.4 认证集成

```
WebSocket 认证流程:

1. 客户端连接: ws://localhost:8000/api/v1/stream/pose?token=<JWT>

2. stream.py:websocket_pose_stream() 提取 token 参数

3. 检查 settings.enable_authentication
   └── 如果启用且没有 token → 返回 1008 关闭码

4. 认证通过 → 继续连接流程

注: 当前实现使用查询参数传递 token，AuthMiddleware 也支持
    从 Authorization Header 和 Cookie 提取 token
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 位置 |
|------|----------|------|------|
| 内存泄漏 | 中 | `ConnectionManager._cleanup_task` 可能在异常时未正确取消 | `connection_manager.py:439` |
| 并发安全 | 中 | `connections` 字典在多协程访问时无显式锁保护 | `connection_manager.py:112` |
| 无连接限制 | 高 | 没有最大连接数限制，可能导致资源耗尽 | `connection_manager.py:125` |
| 消息丢失 | 低 | 广播时失败客户端直接断开，无重试机制 | `connection_manager.py:260-262` |
| 认证绕过 | 中 | WebSocket 认证仅检查 token 存在性，无 JWT 验证 | `stream.py:87-93` |

### 6.2 边界条件

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 单 Zone 大量客户端 (>1000) | 线性遍历广播 | 性能下降 |
| 客户端快速重连 | 生成新 client_id，旧连接残留 | 内存累积 |
| 网络分区 | 依赖 5 分钟超时清理 | 延迟较长 |
| 消息序列化失败 | 异常抛出，连接标记为 inactive | 数据丢失 |
| Zone ID 不存在 | 静默过滤，无错误通知 | 客户端无感知 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **添加连接数限制**
```python
# 建议实现
async def connect(self, ...):
    if len(self.connections) >= self.max_connections:
        raise ConnectionLimitExceeded()
```

2. **实现真正的 JWT 验证**
```python
# 当前 stream.py:87-93 仅检查 token 存在
# 应调用 dependencies.py:get_websocket_user() 完整验证
```

3. **添加并发控制**
```python
# 使用 asyncio.Lock 保护共享状态
self._lock = asyncio.Lock()

async def connect(self, ...):
    async with self._lock:
        # 修改 connections
```

#### 6.3.2 中优先级

4. **优化广播性能**
   - 使用 `asyncio.gather` 并行发送
   - 批量处理消息，减少事件循环切换

5. **增强监控**
   - 添加 Prometheus 指标导出
   - 记录广播延迟直方图

6. **消息确认机制**
   - 实现 at-least-once 语义
   - 客户端确认后从缓冲区移除

#### 6.3.3 低优先级

7. **支持二进制协议**
   - MessagePack 替代 JSON 减少带宽
   - 可选的压缩 (gzip/zstd)

8. **水平扩展支持**
   - Redis Pub/Sub 支持多实例广播
   - 客户端会话粘性

### 6.4 测试覆盖

| 测试文件 | 覆盖范围 | 状态 |
|----------|----------|------|
| `v1/tests/integration/test_websocket_streaming.py` | 连接、消息处理、断开 | 基础覆盖 |
| `v1/tests/integration/test_streaming_pipeline.py` | 端到端流、性能、恢复 | 基础覆盖 |
| `v1/scripts/test_websocket_streaming.py` | 手动测试脚本 | 手动 |
| `v1/tests/fixtures/api_client.py` | Mock WebSocket 客户端 | 工具类 |

**建议补充测试**:
- 并发连接压力测试 (10k+ 连接)
- 长时间运行稳定性测试 (24h+)
- 网络故障恢复测试

---

## 7. 附录

### 7.1 相关 ADR 参考

- ADR-018: ESP32 CSI 二进制帧格式
- ADR-049: RSSI 采集器工厂模式

### 7.2 外部依赖版本

```
fastapi>=0.100.0
websockets>=11.0
pydantic>=2.0.0
python-jose[cryptography]>=3.3.0
```

### 7.3 性能基准

| 指标 | 目标值 | 备注 |
|------|--------|------|
| 单连接延迟 | < 50ms | 端到端 |
| 广播吞吐量 | > 1000 msg/s | 单 Zone |
| 最大并发连接 | 10,000 | 受限于内存 |
| 内存/连接 | < 10KB | 连接元数据 |

---

*文档生成时间: 2026-04-05*
*研究范围: v1/src/api/websocket/*
*代码版本: 基于当前工作目录*
