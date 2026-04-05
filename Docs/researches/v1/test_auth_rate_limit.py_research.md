# v1/test_auth_rate_limit.py 深度研究文档

## 场景与职责

`v1/test_auth_rate_limit.py` 是 WiFi-DensePose API 的**安全功能综合测试脚本**，专注于验证两个核心安全机制：

1. **认证 (Authentication)**: JWT Token 验证、受保护端点访问控制
2. **速率限制 (Rate Limiting)**: 请求频率控制、防滥用保护

该脚本还额外测试了 CORS 头和安全头，是一个**安全合规性测试工具**。

## 功能点目的

### 1. 公共端点测试
- **目的**: 验证无需认证即可访问的端点
- **测试端点**: `/`, `/health`, `/api/v1/info`, `/api/v1/status`, `/api/v1/pose/current`
- **成功标准**: HTTP 200 或 204 响应

### 2. 受保护端点测试
- **目的**: 验证未认证时无法访问敏感端点
- **测试端点**: `POST /api/v1/pose/analyze`, `/calibrate`, `/stream/start`, `/stream/stop`
- **成功标准**: HTTP 401 Unauthorized

### 3. 认证头测试
- **测试场景**: 无头、无效格式、错误 scheme、无效 Token、过期 Token、有效 Token
- **验证逻辑**: 有效 Token 期望 200/422，其他期望 401

### 4. 速率限制测试
- **配置**:
  - `/api/v1/pose/current`: 70 请求（限制 60/分钟）
  - `/api/v1/pose/analyze`: 15 请求（限制 10/分钟）
- **成功标准**: 部分请求返回 429

### 5. 速率限制头测试
- **检查头**: X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Window, Retry-After

### 6. CORS 头测试
- **测试来源**: localhost:3000, example.com, malicious.site
- **测试类型**: 普通请求 + 预检请求

### 7. 安全头测试
- **检查头**: X-Content-Type-Options, X-Frame-Options, X-XSS-Protection, Referrer-Policy, CSP
- **成功标准**: 至少 3 个安全头存在

### 8. 认证状态测试
- **数据来源**: GET /api/v1/info 的 features 字段
- **检查项**: authentication, rate_limiting 是否启用

## 具体技术实现

### 技术栈
- **HTTP 客户端**: httpx（同步/异步）
- **JWT 处理**: PyJWT
- **异步框架**: asyncio

### 核心配置
```python
BASE_URL = "http://localhost:8000"
API_PREFIX = "/api/v1"
SECRET_KEY = "your-secret-key-here"
JWT_ALGORITHM = "HS256"
```

### Token 生成
```python
def generate_test_token(self, username: str, expired: bool = False) -> str:
    payload = {
        "sub": username,
        "username": username,
        "email": f"{username}@example.com",
        "roles": ["admin"] if username == "admin" else ["user"],
        "iat": datetime.utcnow(),
        "exp": datetime.utcnow() + (
            timedelta(hours=-1) if expired else timedelta(hours=24)
        )
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=JWT_ALGORITHM)
```

### 速率限制测试
```python
async def test_rate_limiting(self):
    for i in range(config["requests"]):
        response = await self.async_client.get(...)
        responses.append({
            "request": i + 1,
            "status": response.status_code,
            "headers": dict(response.headers)
        })
        await asyncio.sleep(0.1)
    
    rate_limited = sum(1 for r in responses if r.get("status") == 429)
```

## 关键代码路径与文件引用

### 被测试的服务端实现

| 测试功能 | 服务端实现文件 | 关键类/函数 |
|---------|--------------|------------|
| JWT 认证 | v1/src/api/middleware/auth.py | AuthMiddleware |
| 速率限制 | v1/src/api/middleware/rate_limit.py | RateLimitMiddleware |
| CORS | v1/src/api/main.py | CORSMiddleware |
| 安全头 | v1/src/api/middleware/auth.py | SecurityHeaders |
| 端点实现 | v1/src/api/routers/*.py | 各路由处理函数 |

### 依赖关系
```
test_auth_rate_limit.py
├── httpx ──> HTTP 请求（同步/异步）
├── jwt ──> Token 生成
├── asyncio ──> 并发请求
└── 调用服务端:
    ├── AuthMiddleware (认证验证)
    ├── RateLimitMiddleware (速率限制)
    └── 各 API 端点
```

## 依赖与外部交互

### 外部依赖
| 包名 | 用途 |
|-----|------|
| httpx | 同步和异步 HTTP 客户端 |
| PyJWT | JWT Token 生成 |

### 运行时要求
- **API 服务运行**: 需要在 localhost:8000
- **JWT 密钥匹配**: SECRET_KEY 需与服务器配置一致

### 服务端依赖
- v1/src/api/middleware/auth.py - 认证中间件
- v1/src/api/middleware/rate_limit.py - 速率限制中间件
- v1/src/config/settings.py - 配置设置

## 风险、边界与改进建议

### 当前风险

#### 1. 硬编码密钥
```python
SECRET_KEY = "your-secret-key-here"
```
- **风险**: 测试密钥可能与生产环境相同
- **建议**: 使用环境变量或测试专用密钥

#### 2. 硬编码 URL
```python
BASE_URL = "http://localhost:8000"
```
- **风险**: 无法测试远程部署
- **建议**: 支持命令行参数或环境变量

#### 3. 同步/异步客户端混用
- **问题**: 同时维护两个客户端实例
- **风险**: 资源管理复杂
- **建议**: 统一使用异步客户端

### 边界情况

#### 1. Token 过期边界
- 过期 Token 设置为当前时间前 1 小时
- 有效 Token 设置为 24 小时后过期

#### 2. 速率限制触发
- 测试发送 70 个请求（限制 60/分钟）
- 预期至少部分请求返回 429

#### 3. CORS 测试
- 测试了 3 个不同来源
- 每个来源测试普通请求和预检请求

### 改进建议

#### 1. 配置化支持
```python
import argparse
import os

parser = argparse.ArgumentParser()
parser.add_argument('--host', default=os.getenv('API_HOST', 'localhost'))
parser.add_argument('--port', type=int, default=int(os.getenv('API_PORT', 8000)))
parser.add_argument('--secret', default=os.getenv('JWT_SECRET', 'test-secret'))
args = parser.parse_args()
```

#### 2. 统一异步客户端
```python
# 移除同步客户端，全部使用异步
async def test_public_endpoints(self):
    async with httpx.AsyncClient() as client:
        response = await client.get(...)
```

#### 3. 更严格的断言
```python
# 当前
expected = response.status_code in [200, 422]

# 改进
assert response.status_code == 200, f"Expected 200, got {response.status_code}"
```

#### 4. 集成 pytest
```python
import pytest

@pytest.mark.asyncio
async def test_rate_limiting():
    tester = AuthRateLimitTester()
    await tester.test_rate_limiting()
    assert all(r["success"] for r in tester.results)
```

#### 5. 添加更多安全测试
```python
def test_sql_injection(self):
    """测试 SQL 注入防护"""
    malicious_input = "' OR '1'='1"
    response = self.client.post(..., json={"query": malicious_input})
    assert response.status_code != 500

def test_xss_protection(self):
    """测试 XSS 防护"""
    xss_payload = "<script>alert('xss')</script>"
    response = self.client.post(..., json={"data": xss_payload})
    # 验证响应中是否包含转义的内容
```

### 维护优先级
- **高**: 这是验证安全功能的主要测试脚本
- 建议优先改进配置化和断言严格性
