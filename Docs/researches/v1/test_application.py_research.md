# v1/test_application.py 深度研究文档

## 场景与职责

`v1/test_application.py` 是 WiFi-DensePose API 的**端到端功能测试脚本**，用于验证 API 服务的各项功能是否正常工作。该脚本通过异步 HTTP 和 WebSocket 客户端与运行中的 API 服务交互，执行全面的功能验证。

### 测试范围
- **健康检查端点**: /health, /ready, /live
- **API 信息端点**: /, /api/v1/info, /api/v1/status
- **姿态估计端点**: /api/v1/pose/current, /api/v1/pose/zones/summary, /api/v1/pose/stats
- **流式端点**: /api/v1/stream/status, /api/v1/stream/metrics
- **WebSocket 连接**: /api/v1/stream/pose
- **校准端点**: /api/v1/pose/calibration/status

## 功能点目的

### 1. 健康检查测试 (`test_health_endpoints`)
- **目的**: 验证 API 服务的基本健康状态
- **测试端点**:
  - `GET /health/health` - 返回服务状态
  - `GET /health/ready` - 返回就绪状态
  - `GET /health/live` - 返回存活状态
- **成功标准**: HTTP 200 响应

### 2. API 端点测试 (`test_api_endpoints`)
- **目的**: 验证 API 基本信息和状态
- **测试端点**:
  - `GET /` - 根端点，返回 API 名称和版本
  - `GET /api/v1/info` - 返回服务配置信息
  - `GET /api/v1/status` - 返回详细状态
- **验证内容**: 响应状态码、JSON 数据结构

### 3. 姿态估计端点测试 (`test_pose_endpoints`)
- **目的**: 验证核心姿态估计功能
- **测试端点**:
  - `GET /api/v1/pose/current` - 当前姿态数据
  - `GET /api/v1/pose/zones/summary` - 区域汇总信息
  - `GET /api/v1/pose/stats` - 统计数据
- **验证内容**: 检测到的姿态数量、区域占用情况、总检测数

### 4. 流式端点测试 (`test_stream_endpoints`)
- **目的**: 验证流服务状态
- **测试端点**:
  - `GET /api/v1/stream/status` - 流状态（是否活跃、连接客户端数）
  - `GET /api/v1/stream/metrics` - 流性能指标

### 5. WebSocket 连接测试 (`test_websocket_connection`)
- **目的**: 验证实时数据流功能
- **测试流程**:
  1. 建立 WebSocket 连接
  2. 等待连接确认消息 (`connection_established`)
  3. 发送 ping 消息
  4. 验证 pong 响应
- **超时设置**: 5 秒

### 6. 校准端点测试 (`test_calibration_endpoints`)
- **目的**: 验证系统校准功能
- **测试端点**: `GET /api/v1/pose/calibration/status`

## 具体技术实现

### 技术栈
- **HTTP 客户端**: `aiohttp` - 异步 HTTP 客户端
- **WebSocket 客户端**: `websockets` - 异步 WebSocket 客户端
- **异步框架**: `asyncio` - Python 原生异步支持

### 核心配置
```python
BASE_URL = "http://localhost:8000"  # API 基础 URL
WS_URL = "ws://localhost:8000"      # WebSocket URL
```

### 测试函数详解

#### 健康检查测试
```python
async def test_health_endpoints():
    async with aiohttp.ClientSession() as session:
        # 基本健康检查
        async with session.get(f"{BASE_URL}/health/health") as response:
            if response.status == 200:
                data = await response.json()
                print(f"✅ Health check: {data['status']}")
            else:
                print(f"❌ Health check failed: {response.status}")
        
        # 就绪检查
        async with session.get(f"{BASE_URL}/health/ready") as response:
            if response.status == 200:
                data = await response.json()
                status = "ready" if data['ready'] else "not ready"
                print(f"✅ Readiness check: {status}")
        
        # 存活检查
        async with session.get(f"{BASE_URL}/health/live") as response:
            # ...
```

#### WebSocket 测试
```python
async def test_websocket_connection():
    try:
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
    
    except asyncio.TimeoutError:
        print("❌ WebSocket connection timeout")
    except Exception as e:
        print(f"❌ WebSocket connection failed: {e}")
```

### 主执行流程
```python
async def main():
    print("🚀 Starting WiFi-DensePose API Tests")
    print("=" * 50)
    
    try:
        await test_health_endpoints()
        await test_api_endpoints()
        await test_pose_endpoints()
        await test_stream_endpoints()
        await test_websocket_connection()
        await test_calibration_endpoints()
        
        print("\n" + "=" * 50)
        print("✅ All tests completed!")
        
    except Exception as e:
        print(f"\n❌ Test suite failed: {e}")
        sys.exit(1)

if __name__ == "__main__":
    asyncio.run(main())
```

## 关键代码路径与文件引用

### 测试目标端点实现

| 测试端点 | 实现文件 | 函数 |
|---------|---------|------|
| `/health/health` | `v1/src/api/routers/health.py` | `health_check()` |
| `/health/ready` | `v1/src/api/routers/health.py` | `readiness_check()` |
| `/health/live` | `v1/src/api/routers/health.py` | `liveness_check()` |
| `/` | `v1/src/api/main.py` | `root()` |
| `/api/v1/info` | `v1/src/api/main.py` | `api_info()` |
| `/api/v1/status` | `v1/src/api/main.py` | `api_status()` |
| `/api/v1/pose/current` | `v1/src/api/routers/pose.py` | `get_current_pose_estimation()` |
| `/api/v1/pose/zones/summary` | `v1/src/api/routers/pose.py` | `get_zones_summary()` |
| `/api/v1/pose/stats` | `v1/src/api/routers/pose.py` | `get_pose_statistics()` |
| `/api/v1/stream/status` | `v1/src/api/routers/stream.py` | `get_stream_status()` |
| `/api/v1/stream/metrics` | `v1/src/api/routers/stream.py` | `get_streaming_metrics()` |
| `/api/v1/stream/pose` | `v1/src/api/routers/stream.py` | `websocket_pose_stream()` |
| `/api/v1/pose/calibration/status` | `v1/src/api/routers/pose.py` | `get_calibration_status()` |

### 依赖关系图
```
test_application.py
├── aiohttp ──> HTTP 请求
├── websockets ──> WebSocket 连接
├── asyncio ──> 异步执行
└── 调用以下端点:
    ├── v1/src/api/main.py (根端点、info、status)
    ├── v1/src/api/routers/health.py (健康检查)
    ├── v1/src/api/routers/pose.py (姿态估计)
    └── v1/src/api/routers/stream.py (流服务)
```

## 依赖与外部交互

### 外部依赖
| 包名 | 版本 | 用途 |
|-----|------|------|
| aiohttp | 未指定 | 异步 HTTP 客户端 |
| websockets | 未指定 | WebSocket 客户端 |

### 运行时要求
- **API 服务必须运行**: 脚本假设服务在 `localhost:8000` 上运行
- **网络访问**: 需要能够访问本地 8000 端口
- **Python 3.7+**: 使用 `asyncio.run()` 需要 Python 3.7+

### 服务端依赖
测试脚本验证的服务功能依赖于：
- `v1/src/services/pose_service.py` - 姿态估计服务
- `v1/src/services/stream_service.py` - 流服务
- `v1/src/services/hardware_service.py` - 硬件服务
- `v1/src/api/websocket/connection_manager.py` - WebSocket 连接管理

## 风险、边界与改进建议

### 当前风险

#### 1. 硬编码配置
- **问题**: `BASE_URL` 和 `WS_URL` 硬编码为 `localhost:8000`
- **影响**: 无法测试远程部署或非标准端口
- **代码**:
  ```python
  BASE_URL = "http://localhost:8000"
  WS_URL = "ws://localhost:8000"
  ```

#### 2. 缺乏配置化
- **问题**: 没有命令行参数或环境变量支持
- **影响**: 每次需要修改代码才能更改测试目标

#### 3. 测试断言不完整
- **问题**: 主要使用打印输出，没有严格的断言
- **示例**: 
  ```python
  if response.status == 200:
      print(f"✅ Health check: {data['status']}")
  else:
      print(f"❌ Health check failed: {response.status}")
  ```
- **风险**: 测试通过/失败状态不明确

#### 4. 无测试覆盖率统计
- **问题**: 没有集成覆盖率工具
- **影响**: 无法量化测试覆盖程度

#### 5. WebSocket 测试有限
- **问题**: 仅测试连接和 ping/pong，不测试实际数据流
- **影响**: 无法验证实时姿态数据传输

### 边界情况

#### 1. 服务未启动
```python
except Exception as e:
    print(f"❌ Test suite failed: {e}")
    sys.exit(1)
```
- 会捕获所有异常并退出，但错误信息可能不够详细

#### 2. 超时处理
- WebSocket 测试有 5 秒超时
- HTTP 请求没有显式超时设置（依赖 aiohttp 默认）

#### 3. 并发限制
- 测试按顺序执行，没有并行化
- 大量测试时执行时间较长

### 改进建议

#### 1. 配置化支持
```python
import argparse
import os

# 命令行参数支持
parser = argparse.ArgumentParser()
parser.add_argument('--host', default=os.getenv('API_HOST', 'localhost'))
parser.add_argument('--port', type=int, default=int(os.getenv('API_PORT', 8000)))
args = parser.parse_args()

BASE_URL = f"http://{args.host}:{args.port}"
WS_URL = f"ws://{args.host}:{args.port}"
```

#### 2. 使用 pytest 框架
转换为正式的 pytest 测试：
```python
import pytest

@pytest.mark.asyncio
async def test_health_check():
    async with aiohttp.ClientSession() as session:
        async with session.get(f"{BASE_URL}/health/health") as resp:
            assert resp.status == 200
            data = await resp.json()
            assert data['status'] in ['healthy', 'degraded']
```

#### 3. 添加认证测试
```python
async def test_authenticated_endpoints():
    """测试需要认证的端点"""
    headers = {'Authorization': f'Bearer {TEST_TOKEN}'}
    async with aiohttp.ClientSession(headers=headers) as session:
        # 测试受保护端点
        async with session.post(f"{BASE_URL}/api/v1/pose/analyze", json={}) as resp:
            assert resp.status in [200, 422]  # 成功或验证错误
```

#### 4. 增强 WebSocket 测试
```python
async def test_websocket_data_stream():
    """测试实际数据流"""
    async with websockets.connect(uri) as ws:
        # 等待连接确认
        msg = await asyncio.wait_for(ws.recv(), timeout=5.0)
        data = json.loads(msg)
        assert data['type'] == 'connection_established'
        
        # 等待姿态数据（最多 10 秒）
        for _ in range(100):
            msg = await asyncio.wait_for(ws.recv(), timeout=0.1)
            data = json.loads(msg)
            if data.get('type') == 'pose_data':
                assert 'zone_id' in data
                assert 'data' in data
                break
```

#### 5. 添加性能测试
```python
async def test_api_performance():
    """测试 API 响应时间"""
    import time
    
    async with aiohttp.ClientSession() as session:
        start = time.time()
        async with session.get(f"{BASE_URL}/api/v1/pose/current") as resp:
            elapsed = time.time() - start
            assert resp.status == 200
            assert elapsed < 1.0  # 响应时间应小于 1 秒
```

#### 6. 测试报告生成
```python
import json
from datetime import datetime

async def main():
    results = []
    # ... 执行测试并收集结果 ...
    
    # 生成 JSON 报告
    report = {
        'timestamp': datetime.utcnow().isoformat(),
        'base_url': BASE_URL,
        'results': results,
        'summary': {
            'total': len(results),
            'passed': sum(1 for r in results if r['passed']),
            'failed': sum(1 for r in results if not r['passed'])
        }
    }
    
    with open(f'test_report_{datetime.now():%Y%m%d_%H%M%S}.json', 'w') as f:
        json.dump(report, f, indent=2)
```

### 维护优先级
- **高**: 这是验证 API 功能的主要测试脚本
- 建议优先改进配置化和断言完整性
