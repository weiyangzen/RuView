# v1/test_application.py 深度研究文档

## 场景与职责

`v1/test_application.py` 是 WiFi-DensePose API 的**端到端功能测试脚本**，用于验证 API 服务的各项功能是否正常工作。该脚本通过 HTTP 和 WebSocket 协议与运行中的 API 服务进行交互，模拟真实客户端行为。

**核心职责：**
1. **健康检查验证**：测试服务健康、就绪、存活状态端点
2. **API 功能验证**：测试核心 API 端点的响应和数据格式
3. **姿态估计验证**：测试姿态检测、区域统计、检测统计等功能
4. **流服务验证**：测试流状态、流指标等实时功能
5. **WebSocket 验证**：测试实时数据流的 WebSocket 连接
6. **校准验证**：测试校准状态端点

## 功能点目的

### 1. 健康端点测试 (`test_health_endpoints`)

```python
async def test_health_endpoints():
    """Test health check endpoints."""
    async with aiohttp.ClientSession() as session:
        # 基础健康检查
        async with session.get(f"{BASE_URL}/health/health") as response:
            data = await response.json()
            print(f"✅ Health check: {data['status']}")
        
        # 就绪检查
        async with session.get(f"{BASE_URL}/health/ready") as response:
            data = await response.json()
            status = "ready" if data['ready'] else "not ready"
        
        # 存活检查
        async with session.get(f"{BASE_URL}/health/live") as response:
            data = await response.json()
```

**测试端点**：
- `GET /health/health` - 基础健康状态
- `GET /health/ready` - 服务就绪状态（依赖项检查）
- `GET /health/live` - 服务存活状态

**目的**：验证 Kubernetes/容器编排环境下的健康探针

### 2. API 端点测试 (`test_api_endpoints`)

```python
async def test_api_endpoints():
    """Test main API endpoints."""
    async with aiohttp.ClientSession() as session:
        # 根端点
        async with session.get(f"{BASE_URL}/") as response:
            data = await response.json()
            print(f"✅ Root endpoint: {data['name']} v{data['version']}")
        
        # API 信息
        async with session.get(f"{BASE_URL}/api/v1/info") as response:
            data = await response.json()
            print(f"✅ API info: {len(data['services'])} services configured")
        
        # API 状态
        async with session.get(f"{BASE_URL}/api/v1/status") as response:
            data = await response.json()
            print(f"✅ API status: {data['api']['status']}")
```

**测试端点**：
- `GET /` - 根端点，返回 API 基本信息和功能开关
- `GET /api/v1/info` - 详细 API 信息，包括服务配置
- `GET /api/v1/status` - 实时状态，包括服务健康度

### 3. 姿态端点测试 (`test_pose_endpoints`)

```python
async def test_pose_endpoints():
    """Test pose estimation endpoints."""
    async with aiohttp.ClientSession() as session:
        # 当前姿态数据
        async with session.get(f"{BASE_URL}/api/v1/pose/current") as response:
            data = await response.json()
            print(f"✅ Current pose data: {len(data.get('poses', []))} poses detected")
        
        # 区域摘要
        async with session.get(f"{BASE_URL}/api/v1/pose/zones/summary") as response:
            data = await response.json()
            zones = data.get('zones', {})
            for zone_id, zone_data in list(zones.items())[:3]:
                print(f"   - {zone_id}: {zone_data.get('occupancy', 0)} people")
        
        # 姿态统计
        async with session.get(f"{BASE_URL}/api/v1/pose/stats") as response:
            data = await response.json()
            print(f"✅ Pose stats: {data.get('total_detections', 0)} total detections")
```

**测试端点**：
- `GET /api/v1/pose/current` - 获取当前检测到的姿态列表
- `GET /api/v1/pose/zones/summary` - 获取各监控区域的 occupancy 统计
- `GET /api/v1/pose/stats` - 获取检测统计信息

### 4. 流端点测试 (`test_stream_endpoints`)

```python
async def test_stream_endpoints():
    """Test streaming endpoints."""
    async with aiohttp.ClientSession() as session:
        # 流状态
        async with session.get(f"{BASE_URL}/api/v1/stream/status") as response:
            data = await response.json()
            print(f"✅ Stream status: {'Active' if data['is_active'] else 'Inactive'}")
            print(f"   - Connected clients: {data['connected_clients']}")
        
        # 流指标
        async with session.get(f"{BASE_URL}/api/v1/stream/metrics") as response:
            data = await response.json()
            print(f"✅ Stream metrics available")
```

**测试端点**：
- `GET /api/v1/stream/status` - 流服务状态（是否活跃、连接数）
- `GET /api/v1/stream/metrics` - 流性能指标

### 5. WebSocket 连接测试 (`test_websocket_connection`)

```python
async def test_websocket_connection():
    """Test WebSocket connection."""
    uri = f"{WS_URL}/api/v1/stream/pose"
    async with websockets.connect(uri) as websocket:
        print("✅ WebSocket connected successfully")
        
        # 等待连接确认
        message = await asyncio.wait_for(websocket.recv(), timeout=5.0)
        data = json.loads(message)
        
        if data.get("type") == "connection_established":
            print(f"✅ Connection established with client ID: {data.get('client_id')}")
            
            # 发送 ping
            await websocket.send(json.dumps({"type": "ping"}))
            
            # 等待 pong
            pong_message = await asyncio.wait_for(websocket.recv(), timeout=5.0)
            pong_data = json.loads(pong_message)
            
            if pong_data.get("type") == "pong":
                print("✅ WebSocket ping/pong successful")
```

**测试协议**：
- WebSocket 连接建立
- 连接确认消息 (`type: connection_established`)
- 心跳机制 (ping/pong)
- 超时处理 (5 秒)

### 6. 校准端点测试 (`test_calibration_endpoints`)

```python
async def test_calibration_endpoints():
    """Test calibration endpoints."""
    async with aiohttp.ClientSession() as session:
        async with session.get(f"{BASE_URL}/api/v1/pose/calibration/status") as response:
            data = await response.json()
            print(f"✅ Calibration status: {data.get('status', 'unknown')}")
```

**测试端点**：
- `GET /api/v1/pose/calibration/status` - 校准状态查询

## 具体技术实现

### 配置常量

```python
BASE_URL = "http://localhost:8000"    # API 基础 URL
WS_URL = "ws://localhost:8000"        # WebSocket 基础 URL
```

### 异步架构

```python
import asyncio
import aiohttp
import websockets

async def main():
    await test_health_endpoints()
    await test_api_endpoints()
    await test_pose_endpoints()
    await test_stream_endpoints()
    await test_websocket_connection()
    await test_calibration_endpoints()

if __name__ == "__main__":
    asyncio.run(main())
```

**技术选择**：
- `aiohttp`：异步 HTTP 客户端，支持连接池和并发
- `websockets`：异步 WebSocket 客户端
- `asyncio`：Python 标准异步库

### 错误处理模式

```python
async with session.get(url) as response:
    if response.status == 200:
        data = await response.json()
        print(f"✅ Success: {data}")
    else:
        print(f"❌ Failed: {response.status}")
```

**特点**：
- 使用状态码检查而非异常捕获
- 视觉反馈：✅ 成功 / ❌ 失败
- 部分失败不会中断整个测试流程

### WebSocket 超时处理

```python
try:
    message = await asyncio.wait_for(websocket.recv(), timeout=5.0)
except asyncio.TimeoutError:
    print("❌ WebSocket connection timeout")
except Exception as e:
    print(f"❌ WebSocket connection failed: {e}")
```

## 关键代码路径与文件引用

### 被测试的服务端点

| 测试函数 | 端点 | 方法 | 服务端实现 |
|---------|------|------|-----------|
| `test_health_endpoints` | `/health/health` | GET | `v1/src/api/routers/health.py` |
| `test_health_endpoints` | `/health/ready` | GET | `v1/src/api/routers/health.py` |
| `test_health_endpoints` | `/health/live` | GET | `v1/src/api/routers/health.py` |
| `test_api_endpoints` | `/` | GET | `v1/src/app.py:202-217` |
| `test_api_endpoints` | `/api/v1/info` | GET | `v1/src/app.py:219-243` |
| `test_api_endpoints` | `/api/v1/status` | GET | `v1/src/app.py:245-270` |
| `test_pose_endpoints` | `/api/v1/pose/current` | GET | `v1/src/api/routers/pose.py` |
| `test_pose_endpoints` | `/api/v1/pose/zones/summary` | GET | `v1/src/api/routers/pose.py` |
| `test_pose_endpoints` | `/api/v1/pose/stats` | GET | `v1/src/api/routers/pose.py` |
| `test_stream_endpoints` | `/api/v1/stream/status` | GET | `v1/src/api/routers/stream.py` |
| `test_stream_endpoints` | `/api/v1/stream/metrics` | GET | `v1/src/api/routers/stream.py` |
| `test_websocket_connection` | `/api/v1/stream/pose` | WS | `v1/src/api/websocket/pose_stream.py` |
| `test_calibration_endpoints` | `/api/v1/pose/calibration/status` | GET | `v1/src/api/routers/pose.py` |

### 依赖的服务端文件

```
v1/src/
├── app.py                    # FastAPI 应用工厂，根端点实现
├── api/
│   ├── main.py              # 替代应用入口
│   ├── routers/
│   │   ├── health.py        # 健康检查端点
│   │   ├── pose.py          # 姿态估计端点
│   │   └── stream.py        # 流服务端点
│   └── websocket/
│       ├── connection_manager.py  # WebSocket 连接管理
│       └── pose_stream.py         # 姿态流 WebSocket 处理器
└── ...
```

## 依赖与外部交互

### 运行时依赖

```python
import asyncio      # Python 标准库 - 异步支持
import aiohttp      # 第三方 - 异步 HTTP 客户端
import json         # Python 标准库 - JSON 处理
import websockets   # 第三方 - WebSocket 客户端
import sys          # Python 标准库 - 系统退出
from typing import Dict, Any  # Python 标准库 - 类型提示
```

### 外部服务依赖

| 服务 | 地址 | 用途 | 必需 |
|------|------|------|------|
| WiFi-DensePose API | `http://localhost:8000` | REST API | 是 |
| WebSocket 服务 | `ws://localhost:8000` | 实时数据流 | 是 |

### 安装依赖

```bash
pip install aiohttp websockets
```

## 风险、边界与改进建议

### 当前风险

1. **硬编码地址**：
   ```python
   BASE_URL = "http://localhost:8000"
   ```
   - 无法测试远程部署
   - 无法自定义端口

2. **缺乏认证支持**：
   - 未处理需要认证的端点
   - 如果 `enable_authentication=true`，测试会失败

3. **无并发测试**：
   - 顺序执行所有测试
   - 未测试高并发场景

4. **WebSocket 测试有限**：
   - 仅测试连接和 ping/pong
   - 未测试实际姿态数据流

5. **无数据验证**：
   - 仅检查响应状态码
   - 未验证返回数据的结构和内容

6. **硬超时**：
   ```python
   await asyncio.wait_for(websocket.recv(), timeout=5.0)
   ```
   - 5 秒超时可能在慢速环境不足

### 边界情况

1. **服务未启动**：
   - 连接拒绝错误
   - 当前处理：打印错误，继续执行

2. **空数据返回**：
   ```python
   data.get('poses', [])  # 使用默认值处理缺失键
   ```

3. **WebSocket 连接中断**：
   - 异常捕获但测试标记为失败

### 改进建议

1. **配置化地址**：
   ```python
   import os
   BASE_URL = os.getenv("TEST_API_URL", "http://localhost:8000")
   ```

2. **添加认证支持**：
   ```python
   async def get_auth_token():
       async with session.post(f"{BASE_URL}/auth/login", json={
           "username": "test",
           "password": "test"
       }) as resp:
           return (await resp.json())["access_token"]
   ```

3. **数据验证**：
   ```python
   from pydantic import BaseModel
   
   class PoseData(BaseModel):
       poses: list
       timestamp: str
   
   # 验证响应
   PoseData(**data)
   ```

4. **并发测试**：
   ```python
   async def test_concurrent_requests():
       async with aiohttp.ClientSession() as session:
           tasks = [session.get(url) for _ in range(100)]
           responses = await asyncio.gather(*tasks)
   ```

5. **测试报告生成**：
   ```python
   import json
   
   results = []
   # 收集所有测试结果
   with open("test_report.json", "w") as f:
       json.dump(results, f, indent=2)
   ```

6. **集成 pytest**：
   ```python
   import pytest
   
   @pytest.mark.asyncio
   async def test_health_check():
       ...
   ```

### 维护优先级

| 优先级 | 任务 | 影响 |
|--------|------|------|
| 高 | 环境变量配置 | 支持不同部署环境 |
| 高 | 认证支持 | 测试受保护端点 |
| 中 | 数据验证 | 提高测试可靠性 |
| 中 | 并发测试 | 验证性能 |
| 低 | pytest 集成 | 更好的测试框架 |
