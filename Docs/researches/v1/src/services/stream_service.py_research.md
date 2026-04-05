# StreamService 深度研究文档

> **研究目标**: `v1/src/services/stream_service.py`  
> **研究范围**: 代码、配置、测试、依赖关系、调用链路  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 核心定位

`StreamService` 是 WiFi-DensePose API 的**实时数据流服务**，负责管理 WebSocket 连接、广播姿态/CSI数据、维护流缓冲区，并提供流式传输的基础设施支持。

### 1.2 主要职责

| 职责领域 | 具体功能 |
|---------|---------|
| **WebSocket 连接管理** | 维护客户端连接集合，处理连接的生命周期（添加/移除/关闭） |
| **数据广播** | 向所有连接的客户端广播姿态数据、CSI数据、系统状态 |
| **数据缓冲** | 维护姿态和CSI数据的循环缓冲区，支持新连接时发送历史数据 |
| **心跳保活** | 后台任务定期发送心跳消息，检测连接活性 |
| **统计监控** | 收集并报告连接数、消息发送成功率、数据点数量等指标 |
| **服务状态** | 提供健康检查、就绪检查、服务状态查询接口 |

### 1.3 在架构中的位置

```
┌─────────────────────────────────────────────────────────────┐
│                        API Layer                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ stream.py   │  │pose_stream.py│  │connection_manager │  │
│  │ (HTTP/WS)   │  │ (WS Handler) │  │   (连接管理)        │  │
│  └──────┬──────┘  └──────┬──────┘  └─────────────────────┘  │
└─────────┼────────────────┼──────────────────────────────────┘
          │                │
          ▼                ▼
┌─────────────────────────────────────────────────────────────┐
│                      Service Layer                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              StreamService (本模块)                  │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │ 连接管理     │  │ 数据广播     │  │ 缓冲管理     │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │PoseService  │  │HardwareSvc  │  │  HealthCheckService │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能清单

| 功能点 | 方法 | 目的 |
|-------|------|------|
| 服务生命周期 | `initialize()`, `start()`, `stop()` | 控制服务的启动、初始化和关闭 |
| 连接管理 | `add_connection()`, `remove_connection()` | 管理 WebSocket 客户端连接 |
| 数据广播 | `broadcast_pose_data()`, `broadcast_csi_data()`, `broadcast_system_status()` | 向所有客户端广播不同类型的数据 |
| 单点发送 | `send_to_connection()` | 向特定连接发送消息 |
| 初始数据 | `_send_initial_data()` | 新连接时发送最近的历史数据 |
| 后台循环 | `_streaming_loop()` | 定期发送心跳保活消息 |
| 状态查询 | `get_status()`, `get_metrics()` | 提供服务运行状态和性能指标 |
| 连接信息 | `get_connection_info()` | 获取活跃连接的元数据 |
| 服务重置 | `reset()` | 清空缓冲区、重置统计信息 |
| 健康检查 | `health_check()`, `is_ready()` | 支持 k8s/负载均衡健康探测 |

### 2.2 关键设计决策

1. **双缓冲设计**: 分别维护 `pose_buffer` 和 `csi_buffer`，支持独立配置大小
2. **循环缓冲区**: 使用 `collections.deque` 的 `maxlen` 特性自动淘汰旧数据
3. **连接元数据**: 每个连接可携带自定义元数据（连接时间、User-Agent、IP等）
4. **失败隔离**: 广播时单个连接失败不影响其他连接，失败连接会被标记并清理
5. **异步设计**: 所有 I/O 操作均为异步，避免阻塞事件循环

---

## 3. 具体技术实现

### 3.1 核心数据结构

```python
# 文件: v1/src/services/stream_service.py (行号 21-54)

class StreamService:
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        # WebSocket 连接集合
        self.connections: Set[WebSocket] = set()
        self.connection_metadata: Dict[WebSocket, Dict[str, Any]] = {}
        
        # 循环缓冲区 - 自动淘汰旧数据
        self.pose_buffer = deque(maxlen=self.settings.stream_buffer_size)  # 默认100
        self.csi_buffer = deque(maxlen=self.settings.stream_buffer_size)
        
        # 服务状态
        self.is_running = False
        self.last_error = None
        
        # 统计信息
        self.stats = {
            "active_connections": 0,
            "total_connections": 0,
            "messages_sent": 0,
            "messages_failed": 0,
            "data_points_streamed": 0,
            "average_latency_ms": 0.0
        }
        
        # 后台任务引用
        self.streaming_task = None
```

### 3.2 关键流程

#### 3.2.1 服务启动流程

```python
# 文件: v1/src/services/stream_service.py (行号 59-69)

async def start(self):
    """Start the stream service."""
    if self.is_running:
        return
    
    self.is_running = True
    self.logger.info("Stream service started")
    
    # 启动后台流循环（如果启用实时处理）
    if self.settings.enable_real_time_processing:
        self.streaming_task = asyncio.create_task(self._streaming_loop())
```

**触发路径**:
1. `src/api/main.py:71` - `initialize_services()` 中调用 `stream_service.initialize()`
2. `src/api/main.py:126` - `cleanup_services()` 中调用 `stream_service.shutdown()`
3. `src/services/orchestrator.py:151` - `_start_application_services()` 中启动

#### 3.2.2 WebSocket 连接添加流程

```python
# 文件: v1/src/services/stream_service.py (行号 88-105)

async def add_connection(self, websocket: WebSocket, metadata: Dict[str, Any] = None):
    """Add a new WebSocket connection."""
    try:
        await websocket.accept()  # 接受 WebSocket 握手
        self.connections.add(websocket)
        self.connection_metadata[websocket] = metadata or {}
        
        self.stats["active_connections"] = len(self.connections)
        self.stats["total_connections"] += 1
        
        # 发送初始历史数据
        await self._send_initial_data(websocket)
        
    except Exception as e:
        self.logger.error(f"Error adding WebSocket connection: {e}")
        raise
```

**调用方**:
- `src/api/routers/stream.py:91` - `websocket_pose_stream()` 端点
- `src/api/routers/stream.py:166` - `websocket_events_stream()` 端点

#### 3.2.3 数据广播流程

```python
# 文件: v1/src/services/stream_service.py (行号 121-162)

async def broadcast_pose_data(self, pose_data: Dict[str, Any]):
    """Broadcast pose data to all connected clients."""
    if not self.is_running:
        return
    
    # 1. 添加到缓冲区
    self.pose_buffer.append({
        "type": "pose_data",
        "timestamp": datetime.now().isoformat(),
        "data": pose_data
    })
    
    # 2. 广播到所有连接
    await self._broadcast_message({
        "type": "pose_update",
        "timestamp": datetime.now().isoformat(),
        "data": pose_data
    })
```

```python
# 文件: v1/src/services/stream_service.py (行号 187-209)

async def _broadcast_message(self, message: Dict[str, Any]):
    """Broadcast message to all connected clients."""
    if not self.connections:
        return
    
    disconnected = set()
    
    # 遍历所有连接发送消息
    for websocket in self.connections.copy():
        try:
            await websocket.send_text(json.dumps(message))
            self.stats["messages_sent"] += 1
        except Exception as e:
            self.logger.warning(f"Failed to send message: {e}")
            self.stats["messages_failed"] += 1
            disconnected.add(websocket)
    
    # 清理断开的连接
    for websocket in disconnected:
        await self.remove_connection(websocket)
```

**广播调用方**:
- `src/api/websocket/pose_stream.py:164` - `PoseStreamHandler._broadcast_pose_data()`
- `src/api/websocket/connection_manager.py:249` - `ConnectionManager.broadcast()`

#### 3.2.4 心跳保活流程

```python
# 文件: v1/src/services/stream_service.py (行号 243-262)

async def _streaming_loop(self):
    """Background streaming loop for periodic updates."""
    try:
        while self.is_running:
            # 发送周期性心跳
            if self.connections:
                await self._broadcast_message({
                    "type": "heartbeat",
                    "timestamp": datetime.now().isoformat(),
                    "active_connections": len(self.connections)
                })
            
            # 等待下一次迭代
            await asyncio.sleep(self.settings.websocket_ping_interval)  # 默认60秒
            
    except asyncio.CancelledError:
        self.logger.info("Streaming loop cancelled")
```

#### 3.2.5 初始数据发送流程

```python
# 文件: v1/src/services/stream_service.py (行号 211-241)

async def _send_initial_data(self, websocket: WebSocket):
    """Send initial data to a new connection."""
    try:
        # 发送最近10个姿态数据
        if self.pose_buffer:
            recent_poses = list(self.pose_buffer)[-10:]
            await self.send_to_connection(websocket, {
                "type": "initial_poses",
                "timestamp": datetime.now().isoformat(),
                "data": recent_poses
            })
        
        # 发送最近5个CSI数据
        if self.csi_buffer:
            recent_csi = list(self.csi_buffer)[-5:]
            await self.send_to_connection(websocket, {
                "type": "initial_csi",
                "timestamp": datetime.now().isoformat(),
                "data": recent_csi
            })
        
        # 发送服务状态
        status = await self.get_status()
        await self.send_to_connection(websocket, {
            "type": "service_status",
            "timestamp": datetime.now().isoformat(),
            "data": status
        })
        
    except Exception as e:
        self.logger.error(f"Error sending initial data: {e}")
```

### 3.3 协议与消息格式

#### 3.3.1 消息类型定义

| 消息类型 | 发送方向 | 说明 |
|---------|---------|------|
| `pose_update` | Server → Client | 姿态数据更新 |
| `csi_update` | Server → Client | CSI数据更新 |
| `system_status` | Server → Client | 系统状态通知 |
| `heartbeat` | Server → Client | 心跳保活 |
| `initial_poses` | Server → Client | 新连接时发送的历史姿态数据 |
| `initial_csi` | Server → Client | 新连接时发送的历史CSI数据 |
| `connection_established` | Server → Client | 连接确认 |
| `ping` / `pong` | Client ↔ Server | 客户端心跳 |
| `error` | Server → Client | 错误通知 |

#### 3.3.2 消息格式示例

```json
// pose_update 消息
{
  "type": "pose_update",
  "timestamp": "2026-04-05T08:30:00.123456",
  "data": {
    "persons": [...],
    "zone_summary": {...}
  }
}

// heartbeat 消息
{
  "type": "heartbeat",
  "timestamp": "2026-04-05T08:30:00.123456",
  "active_connections": 5
}
```

### 3.4 配置参数

```python
# 文件: v1/src/config/settings.py (行号 98-102)

# Streaming settings
stream_fps: int = Field(default=30, description="Streaming frames per second")
stream_buffer_size: int = Field(default=100, description="Stream buffer size")
websocket_ping_interval: int = Field(default=60, description="WebSocket ping interval in seconds")
websocket_timeout: int = Field(default=300, description="WebSocket timeout in seconds")
```

| 配置项 | 默认值 | 说明 |
|-------|-------|------|
| `stream_fps` | 30 | 流式传输帧率（实际由 PoseStreamHandler 控制） |
| `stream_buffer_size` | 100 | 缓冲区大小（姿态和CSI各100条） |
| `websocket_ping_interval` | 60 | 心跳间隔（秒） |
| `websocket_timeout` | 300 | WebSocket 超时时间（秒） |
| `enable_real_time_processing` | True | 是否启用实时处理 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行号 | 说明 |
|---------|------|------|
| `v1/src/services/stream_service.py` | 1-397 | **本模块** - StreamService 实现 |
| `v1/src/config/settings.py` | 98-102 | 流式传输相关配置 |
| `v1/src/config/domains.py` | 186-224 | StreamingConfig 配置类 |

### 4.2 调用方文件

| 文件路径 | 行号 | 调用方式 | 说明 |
|---------|------|---------|------|
| `v1/src/api/routers/stream.py` | 68-153 | WebSocket 端点 | `/api/v1/stream/pose` |
| `v1/src/api/routers/stream.py` | 155-227 | WebSocket 端点 | `/api/v1/stream/events` |
| `v1/src/api/routers/stream.py` | 267-298 | HTTP GET | `/api/v1/stream/status` |
| `v1/src/api/routers/stream.py` | 301-328 | HTTP POST | `/api/v1/stream/start` |
| `v1/src/api/routers/stream.py` | 331-353 | HTTP POST | `/api/v1/stream/stop` |
| `v1/src/api/websocket/pose_stream.py` | 32-43 | 构造函数注入 | PoseStreamHandler 使用 |
| `v1/src/api/websocket/connection_manager.py` | 230-264 | 广播调用 | ConnectionManager.broadcast() |
| `v1/src/api/main.py` | 71, 126 | 生命周期管理 | 服务初始化和清理 |
| `v1/src/services/orchestrator.py` | 93-95, 151-152 | 服务编排 | ServiceOrchestrator 管理 |
| `v1/src/services/health_check.py` | 323-362 | 健康检查 | HealthCheckService 检查流服务 |
| `v1/src/api/routers/health.py` | 136-168 | 健康端点 | `/health/health` 端点 |

### 4.3 依赖注入

```python
# 文件: v1/src/api/dependencies.py (行号 37-46)

@lru_cache()
def get_stream_service() -> StreamService:
    """Get stream service instance."""
    settings = get_settings()
    domain_config = get_domain_config()
    
    return StreamService(
        settings=settings,
        domain_config=domain_config
    )
```

### 4.4 测试文件

| 文件路径 | 说明 |
|---------|------|
| `v1/tests/integration/test_websocket_streaming.py` | WebSocket 流式传输集成测试 |
| `v1/scripts/test_websocket_streaming.py` | WebSocket 测试脚本 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```python
# 文件: v1/src/services/stream_service.py (行号 1-17)

import logging
import asyncio
import json
from typing import Dict, List, Optional, Any, Set
from datetime import datetime
from collections import deque

import numpy as np
from fastapi import WebSocket

from src.config.settings import Settings
from src.config.domains import DomainConfig
```

| 依赖 | 用途 |
|-----|------|
| `asyncio` | 异步任务管理、后台循环 |
| `collections.deque` | 循环缓冲区实现 |
| `numpy` | CSI 数据数组处理（`broadcast_csi_data` 中转换） |
| `fastapi.WebSocket` | WebSocket 连接类型 |
| `Settings` | 配置访问 |
| `DomainConfig` | 域配置（预留，当前未直接使用） |

### 5.2 被依赖方

| 模块 | 依赖方式 | 用途 |
|-----|---------|------|
| `PoseStreamHandler` | 构造函数注入 | 姿态流处理器使用 StreamService 广播数据 |
| `ConnectionManager` | 独立使用 | 连接管理器独立管理连接，StreamService 提供备用广播 |
| `ServiceOrchestrator` | 生命周期管理 | 服务编排器管理 StreamService 的启动/停止 |
| `HealthCheckService` | 健康检查 | 检查 StreamService 的健康状态 |

### 5.3 交互关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                      StreamService                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  connections: Set[WebSocket]                            │   │
│  │  pose_buffer: deque(maxlen=100)                         │   │
│  │  csi_buffer: deque(maxlen=100)                          │   │
│  └─────────────────────────────────────────────────────────┘   │
└──────────────┬───────────────────────────────┬──────────────────┘
               │                               │
        依赖注入 ▼                               ▼ 被依赖
┌────────────────────────┐          ┌─────────────────────────┐
│   get_stream_service   │          │   PoseStreamHandler     │
│   (dependencies.py)    │          │   (pose_stream.py)      │
└────────────────────────┘          └─────────────────────────┘
               │                               │
               │                               │ 使用
               ▼                               ▼
┌────────────────────────┐          ┌─────────────────────────┐
│   ServiceOrchestrator  │          │   ConnectionManager     │
│   (orchestrator.py)    │          │   (connection_manager)  │
└────────────────────────┘          └─────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存泄漏风险

**风险描述**: 
- `connection_metadata` 字典使用 `WebSocket` 对象作为 key，如果 `remove_connection` 未被正确调用，可能导致内存泄漏

**代码位置**: `v1/src/services/stream_service.py:32`

```python
self.connection_metadata: Dict[WebSocket, Dict[str, Any]] = {}
```

**缓解措施**:
- 已在 `_broadcast_message` 中实现失败连接清理
- 建议在 `add_connection` 时设置超时清理机制

#### 6.1.2 并发安全问题

**风险描述**:
- `connections` 集合在迭代时可能被修改（虽然使用了 `.copy()`）
- `stats` 字典的更新不是原子操作

**代码位置**: `v1/src/services/stream_service.py:194`

```python
for websocket in self.connections.copy():  # 使用 copy 避免运行时修改
```

#### 6.1.3 异常吞没

**风险描述**:
- `_close_all_connections` 中异常被捕获但仅记录日志，调用方无法感知

**代码位置**: `v1/src/services/stream_service.py:264-278`

```python
async def _close_all_connections(self):
    for websocket in self.connections.copy():
        try:
            await websocket.close()
        except Exception as e:
            self.logger.warning(f"Error closing connection: {e}")  # 异常被吞没
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 缓冲区满 | 自动淘汰旧数据（deque maxlen） | 新连接可能收不到足够历史数据 |
| 连接数过多 | 无上限限制 | 可能导致内存和CPU资源耗尽 |
| 消息发送失败 | 标记断开并清理 | 短时间内大量失败可能导致频繁清理 |
| 服务未启动时广播 | 直接返回（静默忽略） | 调用方可能不知道广播失败 |
| CSI数据非numpy | 直接透传（无转换） | 可能导致 JSON 序列化失败 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **添加连接数上限控制**

```python
# 建议实现
async def add_connection(self, websocket: WebSocket, metadata: Dict[str, Any] = None):
    if len(self.connections) >= self.settings.max_websocket_connections:
        await websocket.close(code=1008, reason="Too many connections")
        return
    # ... 原有逻辑
```

2. **实现消息确认机制**

```python
# 建议实现
async def send_to_connection(self, websocket: WebSocket, message: Dict[str, Any]) -> bool:
    try:
        await websocket.send_text(json.dumps(message))
        self.stats["messages_sent"] += 1
        return True
    except Exception as e:
        self.stats["messages_failed"] += 1
        await self.remove_connection(websocket)
        return False
```

3. **添加缓冲区溢出监控**

```python
# 建议实现
async def broadcast_pose_data(self, pose_data: Dict[str, Any]):
    if not self.is_running:
        self.logger.warning("Attempted to broadcast while service not running")
        return
    
    # 监控缓冲区使用率
    if len(self.pose_buffer) >= self.settings.stream_buffer_size * 0.9:
        self.logger.warning(f"Pose buffer near capacity: {len(self.pose_buffer)}/{self.settings.stream_buffer_size}")
```

#### 6.3.2 中优先级

4. **支持消息压缩**

```python
# 建议实现
async def _broadcast_message(self, message: Dict[str, Any], compress: bool = True):
    message_text = json.dumps(message)
    if compress and len(message_text) > 1024:
        # 使用 gzip 或 deflate 压缩
        import gzip
        compressed = gzip.compress(message_text.encode())
        # 发送压缩数据...
```

5. **实现消息去重**

```python
# 建议实现 - 避免重复的姿态数据广播
self._last_pose_hash = None

async def broadcast_pose_data(self, pose_data: Dict[str, Any]):
    current_hash = hash(json.dumps(pose_data, sort_keys=True))
    if current_hash == self._last_pose_hash:
        return  # 数据未变化，跳过广播
    self._last_pose_hash = current_hash
    # ... 原有逻辑
```

6. **添加连接保活超时**

```python
# 建议实现
async def _streaming_loop(self):
    while self.is_running:
        # 检查连接最后活动时间
        now = datetime.now()
        stale_connections = []
        for ws, meta in self.connection_metadata.items():
            last_activity = meta.get("last_activity", now)
            if (now - last_activity).seconds > self.settings.websocket_timeout:
                stale_connections.append(ws)
        
        for ws in stale_connections:
            await self.remove_connection(ws)
```

#### 6.3.3 低优先级

7. **支持消息优先级**
8. **实现消息持久化（离线消息）**
9. **添加 WebSocket 子协议协商**
10. **支持二进制消息传输（减少 JSON 开销）**

### 6.4 测试覆盖建议

| 测试场景 | 优先级 | 说明 |
|---------|-------|------|
| 大量并发连接 | 高 | 测试连接数上限和性能 |
| 缓冲区溢出 | 高 | 验证数据淘汰行为 |
| 网络异常恢复 | 高 | 测试连接断开和重连 |
| 消息序列化失败 | 中 | 测试非 JSON 序列化数据 |
| 服务启动/停止竞态 | 中 | 测试并发启动停止 |
| 内存使用监控 | 中 | 长时间运行内存泄漏检测 |

---

## 7. 附录

### 7.1 代码统计

| 指标 | 数值 |
|-----|------|
| 总行数 | 397 行 |
| 方法数 | 19 个 |
| 属性数 | 11 个 |
| 依赖导入 | 10 个 |

### 7.2 相关 ADR/设计文档

- 本项目未找到与 StreamService 直接相关的 ADR 文档
- 相关设计可参考 `v1/src/config/domains.py` 中的 `StreamingConfig` 类

### 7.3 版本历史

| 版本 | 变更 | 日期 |
|-----|------|------|
| 1.0 | 初始实现 | - |

---

*文档结束*
