# API Endpoint Testing Script 研究文档

## 文件信息
- **文件路径**: `v1/scripts/test_api_endpoints.py`
- **文件大小**: 15,341 bytes
- **语言**: Python 3
- **执行方式**: `python test_api_endpoints.py`

---

## 场景与职责

### 使用场景
此脚本是一个全面的 API 端点自动化测试工具，用于 WiFi-DensePose 系统的后端 API 测试。主要使用场景包括：

1. **开发阶段验证** - 开发者在本地快速验证 API 实现
2. **CI/CD 集成** - 作为持续集成流水线的测试步骤
3. **部署前检查** - 部署到生产环境前的功能验证
4. **回归测试** - 代码变更后验证现有功能未被破坏
5. **调试辅助** - 提供详细的请求/响应信息用于问题诊断

### 核心职责
- 自动化测试 26+ 个 API 端点
- 支持 HTTP 和 WebSocket 协议测试
- 生成详细的 JSON 格式测试报告
- 提供彩色终端输出便于人工查看
- 计算并展示测试通过率统计

---

## 功能点目的

### 1. APITester 类架构

```python
class APITester:
    """Comprehensive API endpoint tester."""
    
    def __init__(self, base_url: str = "http://localhost:8000")
    async def test_endpoint(...) -> Dict[str, Any]      # HTTP 端点测试
    async def test_websocket_endpoint(...) -> Dict      # WebSocket 测试
    async def run_all_tests()                           # 执行所有测试
    def print_summary()                                 # 输出测试摘要
```

### 2. 测试分类与覆盖

| 测试类别 | 测试数量 | 端点示例 |
|----------|----------|----------|
| Health | 2 | /health/health, /health/ready |
| Pose Estimation | 6 | /api/v1/pose/current, /api/v1/pose/analyze |
| Historical Data | 2 | /api/v1/pose/historical, /api/v1/pose/activities |
| Calibration | 2 | /api/v1/pose/calibrate, /api/v1/pose/calibration/status |
| Statistics | 2 | /api/v1/pose/stats |
| Stream | 3 | /api/v1/stream/status, /api/v1/stream/start |
| WebSocket | 2 | /api/v1/stream/pose, /api/v1/stream/events |
| Documentation | 2 | /docs, /openapi.json |
| API Info | 3 | /, /api/v1/info, /api/v1/status |
| Error Cases | 2 | /nonexistent, unauthorized requests |

### 3. 测试结果数据结构

```python
self.results = {
    "total_tests": 0,      # 总测试数
    "passed": 0,           # 通过数
    "failed": 0,           # 失败数
    "errors": [],          # 错误消息列表
    "test_details": []     # 详细测试记录
}
```

### 4. 单个测试记录结构

```python
{
    "test_name": "GET /health/health",
    "description": "System health check",
    "url": "http://localhost:8000/health/health",
    "method": "GET",
    "expected_status": 200,
    "actual_status": 200,
    "response_time_ms": 1006.53,
    "response_data": {...},  # JSON 响应或原始文本
    "success": True,
    "timestamp": "2025-06-09T16:29:28.469277"
}
```

---

## 具体技术实现

### 关键流程

#### 1. 异步上下文管理
```python
async def __aenter__(self):
    """Async context manager entry."""
    self.session = aiohttp.ClientSession()
    return self

async def __aexit__(self, exc_type, exc_val, exc_tb):
    """Async context manager exit."""
    if self.session:
        await self.session.close()
```
- 使用 `aiohttp.ClientSession` 管理 HTTP 连接池
- 确保资源正确释放，避免连接泄漏

#### 2. HTTP 端点测试流程
```python
async def test_endpoint(self, method, endpoint, expected_status=200, 
                       data=None, params=None, headers=None, description=""):
    # 1. 构建完整 URL
    url = f"{self.base_url}{endpoint}"
    
    # 2. 准备请求参数
    kwargs = {}
    if data: kwargs["json"] = data
    if params: kwargs["params"] = params
    if headers: kwargs["headers"] = headers
    
    # 3. 计时并执行请求
    start_time = time.time()
    async with self.session.request(method, url, **kwargs) as response:
        response_time = (time.time() - start_time) * 1000
        
        # 4. 解析响应
        response_text = await response.text()
        try:
            response_data = json.loads(response_text)
        except json.JSONDecodeError:
            response_data = {"raw_response": response_text}
        
        # 5. 验证状态码并记录结果
        status_ok = response.status == expected_status
```

#### 3. WebSocket 测试流程
```python
async def test_websocket_endpoint(self, endpoint, description=""):
    ws_url = f"ws://localhost:8000{endpoint}"
    
    start_time = time.time()
    async with websockets.connect(ws_url) as websocket:
        # 发送订阅消息
        test_message = {"type": "subscribe", "zone_ids": ["zone_1"]}
        await websocket.send(json.dumps(test_message))
        
        # 等待响应（3秒超时）
        response = await asyncio.wait_for(websocket.recv(), timeout=3)
        response_time = (time.time() - start_time) * 1000
```

#### 4. 历史数据查询参数构建
```python
end_time = datetime.now()
start_time = end_time - timedelta(hours=1)
historical_data = {
    "start_time": start_time.isoformat(),
    "end_time": end_time.isoformat(),
    "zone_ids": ["zone_1"],
    "aggregation_interval": 300  # 5分钟聚合
}
```

### 数据结构

#### 日志输出颜色定义 (colorama)
```python
Fore.GREEN   # ✓ 成功消息
Fore.RED     # ✗ 错误消息
Fore.BLUE    # ℹ 信息消息
Fore.YELLOW  # ⚠ 警告消息
Fore.CYAN    # = 标题分隔符
Fore.MAGENTA # 测试类别标题
```

#### 测试结果文件命名
```python
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
results_file = f"scripts/api_test_results_{timestamp}.json"
```

---

## 关键代码路径与文件引用

### 脚本内部结构

| 行号范围 | 内容 | 说明 |
|----------|------|------|
| 1-20 | 导入和初始化 | 依赖库和 colorama 初始化 |
| 22-34 | APITester 类定义 | 主测试类 |
| 36-44 | 上下文管理器 | 异步资源管理 |
| 46-60 | 日志方法 | 彩色输出辅助方法 |
| 62-153 | test_endpoint | HTTP 测试核心方法 |
| 155-217 | test_websocket_endpoint | WebSocket 测试方法 |
| 219-308 | run_all_tests | 测试执行编排 |
| 310-344 | print_summary | 结果汇总和文件保存 |
| 346-376 | main | 入口函数 |

### 被测试的 API 端点实现

#### Health Router
- **文件**: `v1/src/api/routers/health.py`
- **端点映射**:
  - `GET /health/health` → `health_check()` (第 56 行)
  - `GET /health/ready` → `readiness_check()` (第 191 行)
  - `GET /health/live` → `liveness_check()` (第 250 行)

#### Pose Router
- **文件**: `v1/src/api/routers/pose.py`
- **端点映射**:
  - `GET /api/v1/pose/current` → `get_current_pose_estimation()` (第 115 行)
  - `POST /api/v1/pose/analyze` → `analyze_pose_data()` (第 144 行)
  - `GET /api/v1/pose/zones/{zone_id}/occupancy` → `get_zone_occupancy()` (第 181 行)

#### Stream Router
- **文件**: `v1/src/api/routers/stream.py`
- **端点映射**:
  - `WebSocket /api/v1/stream/pose` → `websocket_pose_stream()` (第 68 行)
  - `GET /api/v1/stream/status` → `get_stream_status()` (第 268 行)

### 依赖注入

```python
# FastAPI 依赖
from src.api.dependencies import (
    get_pose_service,
    get_hardware_service,
    get_current_user,
    require_auth
)
```

---

## 依赖与外部交互

### Python 依赖包

| 包名 | 版本要求 | 用途 |
|------|----------|------|
| aiohttp | >=3.8.0 | 异步 HTTP 客户端 |
| websockets | >=10.0 | WebSocket 客户端 |
| colorama | >=0.4.4 | 终端彩色输出 |

### 安装命令
```bash
pip install aiohttp websockets colorama
```

### 运行时依赖

#### 1. 服务端要求
- FastAPI 应用运行在 `http://localhost:8000`
- WebSocket 服务运行在 `ws://localhost:8000`
- 所有路由和中间件已正确配置

#### 2. 网络要求
- 本地网络访问权限
- 端口 8000 未被占用
- 无代理或防火墙阻止

#### 3. 服务端状态依赖
```python
# 应用状态检查
request.app.state.hardware_service  # 硬件服务
request.app.state.pose_service      # 姿态服务
request.app.state.stream_service    # 流服务
```

### 数据交互流程

```
┌─────────────────┐     HTTP/WebSocket      ┌──────────────────┐
│  test_api_      │ ───────────────────────→│  FastAPI App     │
│  endpoints.py   │                         │  (localhost:8000)│
│                 │ ←───────────────────────│                  │
└─────────────────┘    JSON Response        └──────────────────┘
         │                                           │
         ↓                                           ↓
┌─────────────────┐                         ┌──────────────────┐
│  JSON Results   │                         │  Service Layer   │
│  File           │                         │  (pose/stream/   │
│                 │                         │   hardware)      │
└─────────────────┘                         └──────────────────┘
```

---

## 风险、边界与改进建议

### 当前限制与风险

#### 1. 认证测试不完整
```python
# 当前实现 - 未提供有效认证令牌
await self.test_endpoint("POST", "/api/v1/pose/analyze", 
                        description="Pose analysis (requires auth)")
# 结果: 401 Unauthorized (预期行为但未测试成功场景)
```
- **风险**: 无法验证受保护端点的正常功能
- **影响**: 8 个测试失败中有 5 个是 401 错误

#### 2. 硬编码配置
```python
self.base_url = "http://localhost:8000"  # 第 26 行
ws_url = f"ws://localhost:8000{endpoint}"  # 第 161 行
```
- **风险**: 不支持自定义服务器地址
- **建议**: 通过环境变量或命令行参数配置

#### 3. 超时设置
```python
response = await asyncio.wait_for(websocket.recv(), timeout=3)  # 第 170 行
```
- **风险**: 3 秒超时可能不适用于慢速环境
- **建议**: 可配置的超时参数

#### 4. 错误处理
```python
except Exception as e:
    self.results["failed"] += 1
    error_msg = f"{test_name} - Exception: {str(e)}"
    # 缺少重试机制
```
- **风险**: 瞬态网络错误导致测试失败
- **建议**: 添加指数退避重试

### 边界情况

#### 1. WebSocket 消息处理
当前仅测试连接建立，未测试：
- 消息广播
- 客户端配置更新
- 心跳机制
- 错误恢复

#### 2. 大数据量测试
- 历史数据查询未测试大时间范围
- 未测试分页机制
- 未测试流式响应

#### 3. 并发测试
- 未测试多客户端同时连接
- 未测试高频率请求

### 改进建议

#### 1. 命令行参数支持
```python
import argparse

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--url", default="http://localhost:8000")
    parser.add_argument("--token", help="Auth token for protected endpoints")
    parser.add_argument("--timeout", type=int, default=3)
    parser.add_argument("--output", help="Custom output file path")
    args = parser.parse_args()
```

#### 2. 认证令牌支持
```python
async def run_all_tests(self):
    # 添加认证头
    headers = {}
    if self.auth_token:
        headers["Authorization"] = f"Bearer {self.auth_token}"
    
    # 测试受保护端点时传递 headers
    await self.test_endpoint("POST", "/api/v1/pose/analyze",
                            headers=headers, ...)
```

#### 3. 重试机制
```python
async def test_endpoint_with_retry(self, max_retries=3, **kwargs):
    for attempt in range(max_retries):
        try:
            return await self.test_endpoint(**kwargs)
        except aiohttp.ClientError as e:
            if attempt == max_retries - 1:
                raise
            await asyncio.sleep(2 ** attempt)  # 指数退避
```

#### 4. 性能基准测试
```python
async def test_performance(self):
    """测试 API 性能基准"""
    # 并发请求测试
    tasks = [self.test_endpoint("GET", "/health/ready") 
             for _ in range(100)]
    results = await asyncio.gather(*tasks)
    
    # 计算 P50, P95, P99 响应时间
    response_times = [r["response_time_ms"] for r in results]
    response_times.sort()
    
    p50 = response_times[len(response_times) // 2]
    p95 = response_times[int(len(response_times) * 0.95)]
    p99 = response_times[int(len(response_times) * 0.99)]
```

#### 5. 测试报告增强
```python
def generate_html_report(self):
    """生成 HTML 格式测试报告"""
    # 使用 Jinja2 模板生成可视化报告
    # 包含图表: 通过率、响应时间分布、错误分类
```

### 优先级建议

| 优先级 | 改进项 | 预期收益 |
|--------|--------|----------|
| P0 | 添加命令行参数支持 | 提高灵活性 |
| P1 | 实现认证令牌传递 | 完整测试覆盖 |
| P1 | 添加重试机制 | 减少误报 |
| P2 | 性能基准测试 | 性能监控 |
| P2 | HTML 报告生成 | 可视化展示 |
| P3 | WebSocket 深度测试 | 完整协议覆盖 |
