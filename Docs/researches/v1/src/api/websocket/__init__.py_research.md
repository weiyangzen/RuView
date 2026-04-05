# WebSocket Handlers Package - 研究文档

## 场景与职责

`v1/src/api/websocket/__init__.py` 是 WiFi-DensePose API 的 WebSocket 处理模块的入口文件。该模块负责管理实时数据流的 WebSocket 连接，包括姿态数据流和系统事件流。

**核心职责：**
- 作为 WebSocket 子包的入口点，暴露主要的连接管理类和流处理类
- 提供统一的接口供其他模块导入 WebSocket 相关功能
- 封装连接管理和姿态流处理的实现细节

## 功能点目的

该文件仅包含包的初始化逻辑，主要目的是：

1. **模块暴露**：将 `ConnectionManager` 和 `PoseStreamHandler` 两个核心类暴露给外部使用
2. **命名空间管理**：通过 `__all__` 定义公共 API，控制模块的公开接口
3. **简化导入**：允许其他模块通过 `from src.api.websocket import ConnectionManager, PoseStreamHandler` 一次性导入所需类

## 具体技术实现

### 导出结构

```python
__all__ = ["ConnectionManager", "PoseStreamHandler"]
```

| 类名 | 来源模块 | 功能描述 |
|------|----------|----------|
| `ConnectionManager` | `.connection_manager` | WebSocket 连接管理器，处理连接的建立、断开、广播和状态监控 |
| `PoseStreamHandler` | `.pose_stream` | 姿态数据流处理器，负责实时姿态数据的获取、处理和广播 |

### 导入机制

使用相对导入（relative imports）：
- `from .connection_manager import ConnectionManager`
- `from .pose_stream import PoseStreamHandler`

这种设计允许模块在包内部移动时保持导入路径的稳定性。

## 关键代码路径与文件引用

### 当前文件
- **路径**: `v1/src/api/websocket/__init__.py`
- **大小**: 182 bytes
- **行数**: 8 行

### 依赖文件

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `v1/src/api/websocket/connection_manager.py` | 被导入 | 连接管理器实现（461 行） |
| `v1/src/api/websocket/pose_stream.py` | 被导入 | 姿态流处理器实现（384 行） |

### 调用方文件

| 文件路径 | 导入方式 | 用途 |
|----------|----------|------|
| `v1/src/api/main.py` | `from src.api.websocket.connection_manager import connection_manager`<br>`from src.api.websocket.pose_stream import PoseStreamHandler` | FastAPI 应用初始化和生命周期管理 |
| `v1/src/api/routers/stream.py` | `from src.api.websocket.connection_manager import connection_manager` | WebSocket 端点路由处理 |
| `v1/src/services/orchestrator.py` | `from src.api.websocket.connection_manager import connection_manager`<br>`from src.api.websocket.pose_stream import PoseStreamHandler` | 服务编排器初始化 |

## 依赖与外部交互

### 外部依赖

该文件本身无直接外部依赖，仅依赖 Python 标准库的模块导入机制。

### 运行时依赖（通过导入的类）

```
ConnectionManager
├── fastapi.WebSocket
├── fastapi.WebSocketDisconnect
└── Python 标准库 (asyncio, json, logging, uuid, datetime, collections)

PoseStreamHandler
├── fastapi.WebSocket
├── pydantic.BaseModel
├── pydantic.Field
├── ConnectionManager (内部)
├── PoseService (src.services.pose_service)
└── StreamService (src.services.stream_service)
```

## 风险、边界与改进建议

### 当前风险

1. **循环导入风险**：`PoseStreamHandler` 依赖 `PoseService` 和 `StreamService`，而这些服务可能反向依赖 WebSocket 模块
2. **全局实例风险**：`connection_manager` 是全局单例，在测试环境中可能导致状态污染
3. **模块耦合**：`__init__.py` 直接导入具体实现类，增加了模块启动时的加载时间

### 边界情况

1. **空包导入**：即使不直接使用 WebSocket 功能，导入该包也会加载 `connection_manager` 和 `PoseStreamHandler`
2. **延迟加载缺失**：大型依赖（如 Pydantic 模型）在包导入时即被加载

### 改进建议

1. **延迟导入优化**：
   ```python
   # 建议改为延迟导入
   def get_connection_manager():
       from .connection_manager import ConnectionManager
       return ConnectionManager()
   ```

2. **接口抽象**：
   - 定义 `IConnectionManager` 和 `IPoseStreamHandler` 接口
   - 便于测试时进行 Mock 替换

3. **配置化导出**：
   - 根据配置动态决定是否导出某些类
   - 例如在非实时处理模式下可不导出 `PoseStreamHandler`

4. **类型提示增强**：
   ```python
   from typing import TYPE_CHECKING
   if TYPE_CHECKING:
       from .connection_manager import ConnectionManager
       from .pose_stream import PoseStreamHandler
   ```

### 测试建议

- 验证 `__all__` 中定义的类都能正确导入
- 检查循环导入问题：`python -c "from src.api.websocket import *"`
- 测试延迟加载性能：`python -X importtime -c "from src.api import websocket"`
