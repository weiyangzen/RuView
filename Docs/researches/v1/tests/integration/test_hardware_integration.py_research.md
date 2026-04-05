# test_hardware_integration.py 研究文档

## 场景与职责

`test_hardware_integration.py` 是 WiFi-DensePose 系统的硬件集成测试套件。该测试文件验证 WiFi 路由器通信、CSI 数据采集和硬件管理的完整功能，包括单路由器连接、多路由器管理、CSI 数据收集、硬件错误处理和硬件配置管理。

### 核心职责
1. **路由器连接**: 验证 SSH 连接、认证、CSI 流控制
2. **多路由器管理**: 验证多设备并发管理和状态聚合
3. **CSI 数据收集**: 验证 CSI 帧采集和统计
4. **错误处理**: 验证连接重试、超时、网络错误处理
5. **配置管理**: 验证硬件配置验证和应用

## 功能点目的

### 1. 路由器连接管理
- **目的**: 验证与 WiFi 路由器的基本通信
- **功能**: 连接、认证、心跳、状态查询
- **协议**: SSH、异步命令执行

### 2. 多路由器管理
- **目的**: 支持多设备部署场景
- **功能**: 设备添加、并发连接、状态聚合
- **扩展**: 水平扩展支持

### 3. CSI 数据收集
- **目的**: 从路由器获取 CSI 数据
- **功能**: 流控制、帧采集、统计
- **数据**: 幅度、相位、频率、带宽

### 4. 硬件错误处理
- **目的**: 确保系统对硬件故障的鲁棒性
- **场景**: 连接失败、超时、网络错误
- **恢复**: 重试机制、故障检测

### 5. 硬件配置
- **目的**: 管理硬件设备配置
- **功能**: 配置验证、应用、默认值
- **参数**: 频率、带宽、采样率、天线配置

## 具体技术实现

### 测试架构

```
┌─────────────────────────────────────────────────────────────┐
│                 TestRouterConnection                          │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - router_interface: MockRouterInterface 实例             │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_router_connection_should_fail_initially           │
│    - test_router_authentication_should_fail_initially       │
│    - test_csi_streaming_start_should_fail_initially         │
│    - test_router_status_retrieval_should_fail_initially     │
│    - test_heartbeat_mechanism_should_fail_initially         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              TestMultiRouterManagement                        │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - router_manager: RouterManager 实例                     │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_multiple_router_addition_should_fail_initially    │
│    - test_concurrent_router_connections_should_fail_initially│
│    - test_router_status_aggregation_should_fail_initially   │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                TestCSIDataCollection                          │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - csi_collector: CSICollector 实例                       │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_csi_collection_start_should_fail_initially        │
│    - test_single_frame_collection_should_fail_initially     │
│    - test_collection_statistics_should_fail_initially       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              TestHardwareErrorHandling                        │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - unreliable_router: UnreliableRouter 实例               │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_connection_retry_mechanism_should_fail_initially  │
│    - test_connection_drop_detection_should_fail_initially   │
│    - test_hardware_timeout_handling_should_fail_initially   │
│    - test_network_error_simulation_should_fail_initially    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              TestHardwareConfiguration                        │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - config_manager: ConfigManager 实例                     │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_default_configuration_should_fail_initially       │
│    - test_configuration_validation_should_fail_initially    │
│    - test_router_specific_configuration_should_fail_initially│
└─────────────────────────────────────────────────────────────┘
```

### MockRouterInterface 实现

```python
class MockRouterInterface:
    """Mock WiFi router interface for testing."""
    
    def __init__(self, router_id: str, ip_address: str = "192.168.1.1"):
        self.router_id = router_id
        self.ip_address = ip_address
        self.is_connected = False
        self.is_authenticated = False
        self.csi_streaming = False
        self.connection_attempts = 0
        self.last_heartbeat = None
        self.firmware_version = "1.2.3"
        self.capabilities = ["csi", "beamforming", "mimo"]
    
    async def connect(self) -> bool:
        """Connect to the router."""
        self.connection_attempts += 1
        # Simulate connection failure for testing
        if self.connection_attempts == 1:
            return False
        await asyncio.sleep(0.1)
        self.is_connected = True
        return True
    
    async def authenticate(self, username: str, password: str) -> bool:
        """Authenticate with the router."""
        if not self.is_connected:
            return False
        if username == "admin" and password == "correct_password":
            self.is_authenticated = True
            return True
        return False
    
    async def start_csi_streaming(self, config: Dict[str, Any]) -> bool:
        """Start CSI data streaming."""
        if not self.is_authenticated:
            return False
        return False  # Designed to fail initially
    
    async def get_status(self) -> Dict[str, Any]:
        """Get router status."""
        return {
            "router_id": self.router_id,
            "ip_address": self.ip_address,
            "is_connected": self.is_connected,
            "is_authenticated": self.is_authenticated,
            "csi_streaming": self.csi_streaming,
            "firmware_version": self.firmware_version,
            "uptime_seconds": 3600,
            "signal_strength": -45.2,
            "temperature": 42.5,
            "cpu_usage": 15.3
        }
```

### RouterManager 实现

```python
class RouterManager:
    """Manage multiple router connections."""
    
    def __init__(self):
        self.routers = {}
        self.active_connections = 0
    
    async def add_router(self, router_id: str, ip_address: str) -> bool:
        """Add a router to management."""
        if router_id in self.routers:
            return False
        router = MockRouterInterface(router_id, ip_address)
        self.routers[router_id] = router
        return True
    
    async def connect_router(self, router_id: str) -> bool:
        """Connect to a specific router."""
        if router_id not in self.routers:
            return False
        router = self.routers[router_id]
        # Try connecting twice (mock fails first time)
        success = await router.connect()
        if not success:
            success = await router.connect()
        if success:
            self.active_connections += 1
        return success
    
    async def get_all_status(self) -> Dict[str, Dict[str, Any]]:
        """Get status of all routers."""
        status = {}
        for router_id, router in self.routers.items():
            status[router_id] = await router.get_status()
        return status
```

### CSI 数据结构

```python
{
    "timestamp": datetime.utcnow().isoformat(),
    "router_id": router_interface.router_id,
    "amplitude": np.random.rand(64, 32).tolist(),  # 子载波 × 天线
    "phase": np.random.rand(64, 32).tolist(),
    "frequency": 5.8e9,  # Hz
    "bandwidth": 80e6,   # Hz
    "antenna_count": 4,
    "subcarrier_count": 64,
    "signal_quality": np.random.uniform(0.7, 0.95)
}
```

### 配置验证

```python
def validate_config(self, config: Dict[str, Any]) -> Dict[str, Any]:
    """Validate router configuration."""
    errors = []
    
    # Frequency validation
    if "frequency" in config:
        freq = config["frequency"]
        if not (2.4e9 <= freq <= 6e9):
            errors.append("Frequency must be between 2.4GHz and 6GHz")
    
    # Bandwidth validation
    if "bandwidth" in config:
        bw = config["bandwidth"]
        if bw not in [20e6, 40e6, 80e6, 160e6]:
            errors.append("Bandwidth must be 20, 40, 80, or 160 MHz")
    
    # Sample rate validation
    if "sample_rate" in config:
        sr = config["sample_rate"]
        if not (100 <= sr <= 10000):
            errors.append("Sample rate must be between 100 and 10000 Hz")
    
    return {
        "valid": len(errors) == 0,
        "errors": errors
    }
```

## 关键代码路径与文件引用

### 被测代码
| 文件路径 | 用途 |
|---------|------|
| `v1/src/hardware/router_interface.py` | 路由器 SSH 接口 |
| `v1/src/hardware/csi_extractor.py` | CSI 数据提取 |
| `v1/src/config/domains.py` | 域配置（Zone/Router） |
| `v1/src/core/csi_processor.py` | CSI 数据处理 |

### 依赖模块详细说明

**router_interface.py**:
- `RouterInterface` 类：SSH 连接管理
- `connect()`: 建立 SSH 连接
- `authenticate()`: 用户认证
- `execute_command()`: 远程命令执行
- `get_csi_data()`: CSI 数据获取
- `configure_csi_monitoring()`: CSI 监控配置

**csi_extractor.py**:
- `CSIExtractor` 类：CSI 数据提取
- `ESP32CSIParser`: ESP32 文本格式
- `ESP32BinaryParser`: ESP32 二进制格式（ADR-018）
- `RouterCSIParser`: 路由器 CSI 格式

**domains.py**:
- `RouterConfig`: 路由器配置模型
- `ZoneConfig`: 区域配置模型
- `HardwareType`: 硬件类型枚举

## 依赖与外部交互

### 测试依赖
| 依赖项 | 用途 | 版本 |
|-------|------|------|
| pytest | 测试框架 | - |
| pytest-asyncio | 异步测试 | - |
| numpy | 数值计算 | - |
| asyncssh | SSH 连接 | - |

### Python 导入
```python
import pytest
import asyncio
import numpy as np
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional
from unittest.mock import AsyncMock, MagicMock, patch
import json
import socket
```

### 外部依赖

**SSH 连接**:
```python
import asyncssh

asyncssh.connect(
    host,
    port=self.port,
    username=self.username,
    password=self.password,
    connect_timeout=self.connection_timeout
)
```

**系统命令**:
```bash
# CSI 数据获取
iwlist scan | grep CSI

# 路由器状态
cat /proc/stat && free && iwconfig

# CSI 监控配置
iwconfig wlan0 channel {channel}
```

### 配置参数

**默认配置**:
```python
{
    "frequency": 5.8e9,        # 5.8 GHz
    "bandwidth": 80e6,         # 80 MHz
    "sample_rate": 1000,       # 1000 Hz
    "antenna_config": "4x4_mimo",
    "power_level": 20,         # dBm
    "channel": 36
}
```

**有效范围**:
| 参数 | 最小值 | 最大值 | 有效值 |
|-----|-------|-------|-------|
| frequency | 2.4 GHz | 6 GHz | 连续 |
| bandwidth | 20 MHz | 160 MHz | 20/40/80/160 |
| sample_rate | 100 Hz | 10000 Hz | 连续 |
| channel | 1 | 196 | 整数 |

## 风险、边界与改进建议

### 已知风险

**1. 硬件可用性**
- **风险**: 测试使用 Mock，真实硬件行为可能不同
- **影响**: 实际部署时可能出现未测试的问题
- **缓解**: 添加硬件在环测试（HIL）

**2. 网络不稳定性**
- **风险**: WiFi 网络可能不稳定
- **影响**: CSI 数据丢失、连接中断
- **缓解**: 实现重连机制、数据缓冲

**3. 并发安全**
- **风险**: 多线程访问共享资源
- **影响**: 数据竞争、状态不一致
- **缓解**: 使用锁机制、原子操作

### 边界条件

| 边界条件 | 测试覆盖 | 预期行为 |
|---------|---------|---------|
| 首次连接失败 | `test_router_connection_should_fail_initially` | 重试后成功 |
| 错误密码 | `test_router_authentication_should_fail_initially` | 认证失败 |
| CSI 流启动 | `test_csi_collection_start_should_fail_initially` | 初始失败 |
| 重复添加路由器 | `test_multiple_router_addition_should_fail_initially` | 返回 False |
| 并发连接 | `test_concurrent_router_connections_should_fail_initially` | 全部成功 |
| 不可靠连接 | `test_connection_retry_mechanism_should_fail_initially` | 重试机制 |
| 连接断开 | `test_connection_drop_detection_should_fail_initially` | 检测断开 |
| 超时处理 | `test_hardware_timeout_handling_should_fail_initially` | 抛出 TimeoutError |
| 网络错误 | `test_network_error_simulation_should_fail_initially` | 抛出 ConnectionError |
| 无效频率 | `test_configuration_validation_should_fail_initially` | 验证失败 |
| 无效带宽 | `test_configuration_validation_should_fail_initially` | 验证失败 |
| 缺失字段 | `test_router_specific_configuration_should_fail_initially` | 返回 False |

### 改进建议

**1. 真实硬件测试**
```python
@pytest.mark.hardware
@pytest.mark.skipif(not ROUTER_AVAILABLE, reason="Router not available")
async def test_real_router_connection(self):
    """Test with real WiFi router."""
    from src.hardware.router_interface import RouterInterface
    
    config = {
        'host': '192.168.1.1',
        'port': 22,
        'username': 'admin',
        'password': os.getenv('ROUTER_PASSWORD'),
        'command_timeout': 30,
        'connection_timeout': 10
    }
    
    router = RouterInterface(config)
    assert await router.connect()
    assert await router.authenticate(config['username'], config['password'])
    
    status = await router.get_router_status()
    assert 'cpu_usage' in status
```

**2. 连接池管理**
```python
class RouterConnectionPool:
    """Manage pool of router connections."""
    
    def __init__(self, max_connections: int = 10):
        self.max_connections = max_connections
        self.connections = {}
        self.lock = asyncio.Lock()
    
    async def acquire(self, router_id: str) -> RouterInterface:
        """Acquire connection from pool."""
        async with self.lock:
            if router_id not in self.connections:
                if len(self.connections) >= self.max_connections:
                    raise ConnectionPoolExhausted()
                self.connections[router_id] = await self._create_connection(router_id)
            return self.connections[router_id]
```

**3. CSI 数据质量监控**
```python
class CSIDataQualityMonitor:
    """Monitor CSI data quality."""
    
    def __init__(self):
        self.stats = {
            'total_frames': 0,
            'valid_frames': 0,
            'invalid_frames': 0,
            'average_snr': 0.0
        }
    
    def assess_quality(self, csi_frame: Dict) -> Dict:
        """Assess quality of CSI frame."""
        quality = {
            'valid': True,
            'snr': csi_frame.get('signal_quality', 0),
            'issues': []
        }
        
        if quality['snr'] < 0.5:
            quality['valid'] = False
            quality['issues'].append('Low SNR')
        
        if np.any(np.isnan(csi_frame['amplitude'])):
            quality['valid'] = False
            quality['issues'].append('NaN values')
        
        return quality
```

**4. 自动故障恢复**
```python
class RouterConnectionManager:
    """Manage router connections with auto-recovery."""
    
    async def maintain_connection(self, router_id: str):
        """Maintain persistent connection with auto-recovery."""
        router = self.routers[router_id]
        
        while self.running:
            try:
                if not router.is_connected:
                    await self._reconnect(router)
                
                # Send heartbeat
                if not await router.send_heartbeat():
                    router.is_connected = False
                    continue
                
                await asyncio.sleep(self.heartbeat_interval)
                
            except Exception as e:
                logger.error(f"Connection maintenance error: {e}")
                router.is_connected = False
                await asyncio.sleep(self.reconnect_delay)
```

**5. 配置热更新**
```python
async def apply_configuration(self, router_id: str, config: Dict):
    """Apply configuration with rollback on failure."""
    router = self.routers[router_id]
    old_config = await router.get_current_config()
    
    try:
        # Validate new configuration
        validation = self.validate_config(config)
        if not validation['valid']:
            raise ConfigurationError(validation['errors'])
        
        # Apply new configuration
        await router.apply_config(config)
        
        # Verify configuration applied successfully
        if not await router.verify_config():
            raise ConfigurationError("Verification failed")
            
    except Exception as e:
        # Rollback to old configuration
        await router.apply_config(old_config)
        raise ConfigurationError(f"Failed to apply config: {e}")
```
