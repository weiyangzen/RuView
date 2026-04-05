# test_authentication.py 研究文档

## 场景与职责

`test_authentication.py` 是 WiFi-DensePose 系统的认证与授权集成测试套件。该测试文件全面验证 JWT 认证流程、用户权限管理和访问控制机制，确保系统的安全性符合设计要求。

### 核心职责
1. **JWT 认证测试**: 验证令牌创建、验证、刷新和过期处理
2. **用户认证测试**: 验证用户名/密码认证流程
3. **授权依赖测试**: 验证角色权限检查（普通用户/管理员）
4. **区域访问控制**: 验证基于区域的访问权限
5. **路由器访问控制**: 验证硬件设备访问权限

## 功能点目的

### 1. JWT Token 管理
- **目的**: 验证 JWT 令牌的完整生命周期
- **功能**: 创建、验证、刷新、过期检测
- **算法**: HS256

### 2. 用户认证
- **目的**: 验证用户登录流程
- **场景**: 正确凭证、错误凭证、管理员用户
- **安全**: 密码哈希验证

### 3. 权限控制
- **目的**: 基于角色的访问控制 (RBAC)
- **角色**: 普通用户、管理员
- **权限**: read、write、admin

### 4. 区域访问
- **目的**: 基于物理区域的访问控制
- **检查**: 区域存在性、启用状态、用户权限
- **错误**: 404（不存在）、403（禁用/无权限）

### 5. 路由器访问
- **目的**: 硬件设备访问控制
- **检查**: 路由器存在性、启用状态
- **管理**: 多路由器配置验证

## 具体技术实现

### 测试架构

```
┌─────────────────────────────────────────────────────────────┐
│                 TestJWTAuthentication                         │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - valid_user_payload: 有效用户 JWT payload               │
│    - admin_user_payload: 管理员用户 JWT payload             │
│    - expired_user_payload: 过期令牌 payload                 │
│    - mock_jwt_service: 模拟 JWT 服务                        │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_jwt_token_creation_should_fail_initially          │
│    - test_jwt_token_verification_should_fail_initially      │
│    - test_expired_token_rejection_should_fail_initially     │
│    - test_invalid_token_rejection_should_fail_initially     │
│    - test_token_refresh_should_fail_initially               │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                 TestUserAuthentication                        │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - mock_user_service: 模拟用户服务                        │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_user_authentication_success_should_fail_initially │
│    - test_user_authentication_failure_should_fail_initially │
│    - test_admin_user_authentication_should_fail_initially   │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              TestAuthorizationDependencies                    │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - mock_request: 模拟 FastAPI 请求                        │
│    - mock_credentials: 模拟 HTTP 认证凭证                   │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_get_current_user_with_valid_token_should_fail...  │
│    - test_get_current_user_without_credentials_should_fail..│
│    - test_require_active_user_should_fail_initially         │
│    - test_require_admin_user_should_fail_initially          │
│    - test_permission_checking_should_fail_initially         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                TestZoneAndRouterAccess                        │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - mock_domain_config: 模拟域配置                         │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_zone_access_validation_should_fail_initially      │
│    - test_router_access_validation_should_fail_initially    │
└─────────────────────────────────────────────────────────────┘
```

### JWT 实现细节

**MockJWTService 实现**:
```python
class MockJWTService:
    def __init__(self):
        self.secret = "test-secret-key"
        self.algorithm = "HS256"
    
    def create_token(self, user_data: Dict[str, Any]) -> str:
        """Create JWT token."""
        payload = {
            **user_data,
            "exp": datetime.utcnow() + timedelta(hours=1),
            "iat": datetime.utcnow()
        }
        return jwt.encode(payload, self.secret, algorithm=self.algorithm)
    
    def verify_token(self, token: str) -> Dict[str, Any]:
        """Verify JWT token."""
        try:
            payload = jwt.decode(token, self.secret, algorithms=[self.algorithm])
            return payload
        except jwt.ExpiredSignatureError:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Token has expired"
            )
        except jwt.InvalidTokenError:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid token"
            )
```

**Token Payload 结构**:
```python
{
    "sub": "user-001",                    # 用户ID
    "username": "testuser",               # 用户名
    "email": "test@example.com",          # 邮箱
    "is_admin": False,                    # 管理员标志
    "is_active": True,                    # 激活状态
    "permissions": ["read", "write"],     # 权限列表
    "exp": datetime.utcnow() + timedelta(hours=1),  # 过期时间
    "iat": datetime.utcnow()              # 签发时间
}
```

### 权限检查实现

**权限装饰器**:
```python
def require_permission(permission: str):
    """Dependency factory for permission checking."""
    
    async def check_permission(current_user):
        user_permissions = current_user.get("permissions", [])
        
        # Admin users have all permissions
        if current_user.get("is_admin", False):
            return current_user
        
        # Check specific permission
        if permission not in user_permissions:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Permission '{permission}' required"
            )
        
        return current_user
    
    return check_permission
```

**区域访问验证**:
```python
async def validate_zone_access(zone_id: str, current_user=None):
    zone = mock_domain_config.get_zone(zone_id)
    if not zone:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Zone '{zone_id}' not found"
        )
    
    if not zone["enabled"]:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail=f"Zone '{zone_id}' is disabled"
        )
    
    if current_user:
        if current_user.get("is_admin", False):
            return zone_id
        
        user_zones = current_user.get("zones", [])
        if user_zones and zone_id not in user_zones:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access denied to zone '{zone_id}'"
            )
    
    return zone_id
```

## 关键代码路径与文件引用

### 被测代码
| 文件路径 | 用途 |
|---------|------|
| `v1/src/api/dependencies.py` | 认证依赖实现 |
| `v1/src/api/middleware/auth.py` | 认证中间件 |
| `v1/src/config/settings.py` | JWT 配置 |
| `v1/src/config/domains.py` | 区域/路由器配置 |

### 依赖模块详细说明

**dependencies.py**:
- `get_current_user()`: 从请求中提取当前用户
- `get_current_active_user()`: 验证用户激活状态
- `get_admin_user()`: 验证管理员权限
- `require_permission()`: 权限检查工厂
- `validate_zone_access()`: 区域访问验证
- `validate_router_access()`: 路由器访问验证

**auth.py** (中间件):
- JWT 令牌解析
- 请求上下文注入
- 认证失败处理

**settings.py**:
- `secret_key`: JWT 密钥
- `jwt_algorithm`: 签名算法
- `jwt_expire_hours`: 令牌有效期

**domains.py**:
- `ZoneConfig`: 区域配置模型
- `RouterConfig`: 路由器配置模型
- `DomainConfig`: 域配置管理

## 依赖与外部交互

### 测试依赖
| 依赖项 | 用途 | 版本 |
|-------|------|------|
| pytest | 测试框架 | - |
| pytest-asyncio | 异步测试支持 | - |
| PyJWT | JWT 实现 | - |
| fastapi | HTTP 异常 | - |

### Python 导入
```python
import pytest
import jwt
from fastapi import HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials
from datetime import datetime, timedelta
from unittest.mock import AsyncMock, MagicMock, patch
```

### Mock 数据结构

**用户数据**:
```python
{
    "id": "user-001",
    "username": "testuser",
    "email": "test@example.com",
    "password_hash": "hashed_password",
    "is_admin": False,
    "is_active": True,
    "permissions": ["read", "write"],
    "zones": ["zone1", "zone2"],
    "created_at": datetime.utcnow()
}
```

**区域配置**:
```python
{
    "zone1": {"id": "zone1", "name": "Zone 1", "enabled": True},
    "zone2": {"id": "zone2", "name": "Zone 2", "enabled": True},
    "zone3": {"id": "zone3", "name": "Zone 3", "enabled": False}
}
```

## 风险、边界与改进建议

### 已知风险

**1. Mock 实现与实际差异**
- **风险**: MockJWTService 是简化实现，可能遗漏边界情况
- **影响**: 测试通过但生产环境出现认证漏洞
- **缓解**: 使用真实 JWT 库进行集成测试

**2. 时序问题**
- **风险**: 令牌过期测试依赖时间比较
- **影响**: 测试可能在慢速环境失败
- **缓解**: 使用 `freezegun` 库冻结时间

**3. 并发安全**
- **风险**: 测试未覆盖并发令牌验证场景
- **影响**: 高并发下可能出现竞态条件
- **缓解**: 添加并发测试用例

### 边界条件

| 边界条件 | 测试覆盖 | 预期行为 |
|---------|---------|---------|
| 过期令牌 | `test_expired_token_rejection_should_fail_initially` | HTTP 401 |
| 无效令牌格式 | `test_invalid_token_rejection_should_fail_initially` | HTTP 401 |
| 无认证凭证 | `test_get_current_user_without_credentials_should_fail_initially` | 返回 None |
| 非激活用户 | `test_require_active_user_should_fail_initially` | HTTP 403 |
| 非管理员访问管理功能 | `test_require_admin_user_should_fail_initially` | HTTP 403 |
| 缺少权限 | `test_permission_checking_should_fail_initially` | HTTP 403 |
| 不存在区域 | `test_zone_access_validation_should_fail_initially` | HTTP 404 |
| 禁用区域 | `test_zone_access_validation_should_fail_initially` | HTTP 403 |

### 改进建议

**1. 使用真实 JWT 库测试**
```python
import jwt
from src.services.auth import JWTService

@pytest.fixture
def real_jwt_service():
    """Use real JWT service for integration tests."""
    return JWTService(secret_key="test-secret", algorithm="HS256")
```

**2. 时间冻结测试**
```python
from freezegun import freeze_time

@freeze_time("2024-01-01 12:00:00")
def test_token_expiration(self, mock_jwt_service):
    """Test token expiration with frozen time."""
    token = mock_jwt_service.create_token({"sub": "user-001"})
    
    # Fast forward past expiration
    with freeze_time("2024-01-01 14:00:00"):
        with pytest.raises(HTTPException) as exc:
            mock_jwt_service.verify_token(token)
        assert exc.value.status_code == 401
```

**3. 并发测试**
```python
import asyncio

@pytest.mark.asyncio
async def test_concurrent_token_verification(self, mock_jwt_service):
    """Test token verification under concurrent load."""
    token = mock_jwt_service.create_token({"sub": "user-001"})
    
    async def verify():
        return mock_jwt_service.verify_token(token)
    
    # Run 100 concurrent verifications
    results = await asyncio.gather(*[verify() for _ in range(100)])
    assert all(r["sub"] == "user-001" for r in results)
```

**4. 安全测试**
```python
def test_token_tampering_detection(self, mock_jwt_service):
    """Test detection of tampered tokens."""
    token = mock_jwt_service.create_token({"sub": "user-001"})
    
    # Tamper with token
    parts = token.split('.')
    tampered = f"{parts[0]}.{parts[1]}.tampered"
    
    with pytest.raises(HTTPException) as exc:
        mock_jwt_service.verify_token(tampered)
    assert exc.value.status_code == 401
```

**5. 性能基准测试**
```python
import time

def test_token_verification_performance(self, mock_jwt_service):
    """Benchmark token verification performance."""
    token = mock_jwt_service.create_token({"sub": "user-001"})
    
    start = time.time()
    for _ in range(1000):
        mock_jwt_service.verify_token(token)
    elapsed = time.time() - start
    
    assert elapsed < 1.0  # Should complete within 1 second
```
