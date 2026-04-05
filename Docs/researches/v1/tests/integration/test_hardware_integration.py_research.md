# test_hardware_integration.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`v1/tests/integration/test_hardware_integration.py` 是WiFi-DensePose系统的**硬件集成测试套件**，专注于WiFi路由器通信、CSI数据采集和硬件管理。该测试文件采用London School TDD方法论，验证硬件抽象层与实际设备（或Mock设备）的集成。

### 1.2 核心职责
- **路由器连接测试**：SSH连接、认证、CSI流控制
- **多路由器管理**：多设备并发连接和状态聚合
- **CSI数据采集**：数据帧收集、统计、质量控制
- **硬件错误处理**：连接重试、超时处理、网络错误
- **硬件配置管理**：频率、带宽、采样率配置验证

### 1.3 测试范围
| 测试类 | 测试场景 | 关键验证点 |
|--------|----------|------------|
| `TestRouterConnection` | 单路由器连接 | 连接、认证、CSI流、心跳 |
| `TestMultiRouterManagement` | 多路由器管理 | 并发连接、状态聚合 |
| `TestCSIDataCollection` | CSI数据采集 | 数据收集、统计、帧质量 |
| `TestHardwareErrorHandling` | 硬件错误处理 | 重试、超时、网络错误 |
| `TestHardwareConfiguration` | 硬件配置管理 | 配置验证、路由器特定配置 |

---

## 2. 功能点目的

### 2.1 硬件架构
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Hardware Integration Architecture                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      RouterManager (多路由器管理)                     │   │
│  │  - add_router()      - connect_router()      - get_all_status()     │   │
│  │  - authenticate_router()              - start_all_csi_streaming()   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                         │
│                    ┌───────────────┼───────────────┐                         │
│                    ▼               ▼               ▼                         │
│  ┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐ │
│  │   MockRouterInterface│ │   MockRouterInterface│ │   MockRouterInterface│ │
│  │   (router_001)       │ │   (router_002)       │ │   (router_003)       │ │
│  │                      │ │                      │ │                      │ │
│  │  - connect()         │ │  - connect()         │ │  - connect()         │ │
│  │  - authenticate()    │ │  - authenticate()    │ │  - authenticate()    │ │
│  │  - start_csi_streaming()                    - stop_csi_streaming()   │ │
│  │  - get_status()      │ │  - get_status()      │ │  - get_status()      │ │
│  │  - send_heartbeat()  │ │  - send_heartbeat()  │ │  - send_heartbeat()  │ │
│  └──────────────────────┘ └──────────────────────┘ └──────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      CSICollector (CSI数据收集器)                     │   │
│  │  - start_collection()    - collect_frame()    - get_collection_stats()│  │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 路由器状态机
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Router State Machine                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────┐    connect()     ┌─────────┐    authenticate()    ┌─────────┐ │
│  │  IDLE   │ ───────────────> │ CONNECTED│ ──────────────────> │AUTHENTICATED│
│  │         │                  │         │                      │         │ │
│  └─────────┘                  └─────────┘                      └─────────┘ │
│       │                            │                                 │       │
│       │ disconnect()               │ disconnect()                    │       │
│       ▼                            ▼                                 ▼       │
│  ┌─────────┐                  ┌─────────┐    start_csi_streaming()  ┌─────────┐
│  │  ERROR  │ <─────────────── │  ...    │ ────────────────────────> │STREAMING│
│  └─────────┘                  └─────────┘                      └─────────┘ │
│                                                                              │
│  State Transitions:                                                          │
│  - First connect() may fail (testing retry logic)                           │
│  - Authentication requires correct credentials                               │
│  - CSI streaming requires authentication                                     │
│  - Heartbeat requires connection                                             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.3 CSI数据格式
```python
# CSI数据帧结构
csi_frame = {
    "timestamp": "2024-01-01T00:00:00Z",  # ISO格式时间戳
    "router_id": "router_001",
    "amplitude": [[...], [...]],           # 幅度矩阵 (subcarriers x antennas)
    "phase": [[...], [...]],               # 相位矩阵 (subcarriers x antennas)
    "frequency": 5.8e9,                    # 中心频率 (Hz)
    "bandwidth": 80e6,                     # 带宽 (Hz)
    "antenna_count": 4,
    "subcarrier_count": 64,
    "signal_quality": 0.85                 # 信号质量 (0-1)
}

# 采集统计
collection_stats = {
    "total_frames": 1000,
    "collection_rate": 1000.0,             # Hz
    "is_collecting": True,
    "last_collection": "2024-01-01T00:00:00Z"
}
```

---

## 3. 具体技术实现

### 3.1 Mock路由器接口
```python
class MockRouterInterface:
    """Mock WiFi路由器接口用于测试"""
    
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
        """连接到路由器"""
        self.connection_attempts += 1
        
        # 模拟第一次连接失败（测试重试逻辑）
        if self.connection_attempts == 1:
            return False
        
        await asyncio.sleep(0.1)  # 模拟连接时间
        self.is_connected = True
        return True
    
    async def authenticate(self, username: str, password: str) -> bool:
        """认证"""
        if not self.is_connected:
            return False
        
        if username == "admin" and password == "correct_password":
            self.is_authenticated = True
            return True
        return False
    
    async def start_csi_streaming(self, config: Dict[str, Any]) -> bool:
        """启动CSI流"""
        if not self.is_authenticated:
            return False
        return False  # 初始测试设计为失败
    
    async def get_status(self) -> Dict[str, Any]:
        """获取路由器状态"""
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
    
    async def send_heartbeat(self) -> bool:
        """发送心跳"""
        if not self.is_connected:
            return False
        self.last_heartbeat = datetime.utcnow()
        return True
```

### 3.2 路由器管理器
```python
class RouterManager:
    """路由器管理器"""
    
    def __init__(self):
        self.routers = {}
        self.active_connections = 0
    
    async def add_router(self, router_id: str, ip_address: str) -> bool:
        """添加路由器到管理"""
        if router_id in self.routers:
            return False
        
        router = MockRouterInterface(router_id, ip_address)
        self.routers[router_id] = router
        return True
    
    async def connect_router(self, router_id: str) -> bool:
        """连接到特定路由器"""
        if router_id not in self.routers:
            return False
        
        router = self.routers[router_id]
        
        # 尝试连接两次（Mock第一次失败）
        success = await router.connect()
        if not success:
            success = await router.connect()
        
        if success:
            self.active_connections += 1
        
        return success
    
    async def authenticate_router(self, router_id: str, username: str, password: str) -> bool:
        """认证路由器"""
        if router_id not in self.routers:
            return False
        
        router = self.routers[router_id]
        return await router.authenticate(username, password)
    
    async def get_all_status(self) -> Dict[str, Dict[str, Any]]:
        """获取所有路由器状态"""
        status = {}
        for router_id, router in self.routers.items():
            status[router_id] = await router.get_status()
        return status
    
    async def start_all_csi_streaming(self, config: Dict[str, Any]) -> Dict[str, bool]:
        """在所有认证路由器上启动CSI流"""
        results = {}
        for router_id, router in self.routers.items():
            if router.is_authenticated:
                results[router_id] = await router.start_csi_streaming(config)
            else:
                results[router_id] = False
        return results
```

### 3.3 CSI收集器
```python
class CSICollector:
    """CSI数据收集器"""
    
    def __init__(self):
        self.collected_data = []
        self.is_collecting = False
        self.collection_rate = 0
    
    async def start_collection(self, router_interfaces: List[MockRouterInterface]) -> bool:
        """启动CSI数据收集"""
        # 初始设计为返回False（测试驱动）
        return False
    
    async def stop_collection(self) -> bool:
        """停止CSI数据收集"""
        if self.is_collecting:
            self.is_collecting = False
            return True
        return False
    
    async def collect_frame(self, router_interface: MockRouterInterface) -> Optional[Dict[str, Any]]:
        """收集单帧CSI数据"""
        if not router_interface.csi_streaming:
            return None
        
        # 模拟CSI数据
        return {
            "timestamp": datetime.utcnow().isoformat(),
            "router_id": router_interface.router_id,
            "amplitude": np.random.rand(64, 32).tolist(),
            "phase": np.random.rand(64, 32).tolist(),
            "frequency": 5.8e9,
            "bandwidth": 80e6,
            "antenna_count": 4,
            "subcarrier_count": 64,
            "signal_quality": np.random.uniform(0.7, 0.95)
        }
    
    def get_collection_stats(self) -> Dict[str, Any]:
        """获取收集统计"""
        return {
            "total_frames": len(self.collected_data),
            "collection_rate": self.collection_rate,
            "is_collecting": self.is_collecting,
            "last_collection": self.collected_data[-1]["timestamp"] if self.collected_data else None
        }
```

### 3.4 配置管理器
```python
class ConfigManager:
    """配置管理器"""
    
    def __init__(self):
        self.default_config = {
            "frequency": 5.8e9,
            "bandwidth": 80e6,
            "sample_rate": 1000,
            "antenna_config": "4x4_mimo",
            "power_level": 20,
            "channel": 36
        }
        self.router_configs = {}
    
    def get_router_config(self, router_id: str) -> Dict[str, Any]:
        """获取特定路由器配置"""
        return self.router_configs.get(router_id, self.default_config.copy())
    
    def set_router_config(self, router_id: str, config: Dict[str, Any]) -> bool:
        """设置特定路由器配置"""
        # 验证配置
        required_fields = ["frequency", "bandwidth", "sample_rate"]
        if not all(field in config for field in required_fields):
            return False
        
        self.router_configs[router_id] = config
        return True
    
    def validate_config(self, config: Dict[str, Any]) -> Dict[str, Any]:
        """验证路由器配置"""
        errors = []
        
        # 频率验证 (2.4GHz - 6GHz)
        if "frequency" in config:
            freq = config["frequency"]
            if not (2.4e9 <= freq <= 6e9):
                errors.append("Frequency must be between 2.4GHz and 6GHz")
        
        # 带宽验证 (20/40/80/160 MHz)
        if "bandwidth" in config:
            bw = config["bandwidth"]
            if bw not in [20e6, 40e6, 80e6, 160e6]:
                errors.append("Bandwidth must be 20, 40, 80, or 160 MHz")
        
        # 采样率验证 (100 - 10000 Hz)
        if "sample_rate" in config:
            sr = config["sample_rate"]
            if not (100 <= sr <= 10000):
                errors.append("Sample rate must be between 100 and 10000 Hz")
        
        return {
            "valid": len(errors) == 0,
            "errors": errors
        }
```

### 3.5 不可靠路由器（错误测试）
```python
class UnreliableRouter(MockRouterInterface):
    """不可靠路由器用于错误测试"""
    
    def __init__(self, router_id: str, ip_address: str = "192.168.1.1"):
        super().__init__(router_id, ip_address)
        self.failure_rate = 0.3  # 30%失败率
        self.connection_drops = 0
    
    async def connect(self) -> bool:
        """不可靠连接"""
        if np.random.random() < self.failure_rate:
            return False
        return await super().connect()
    
    async def send_heartbeat(self) -> bool:
        """不可靠心跳"""
        if np.random.random() < self.failure_rate:
            self.is_connected = False
            self.connection_drops += 1
            return False
        return await super().send_heartbeat()
    
    async def start_csi_streaming(self, config: Dict[str, Any]) -> bool:
        """不可靠CSI流"""
        if np.random.random() < self.failure_rate:
            return False
        return False  # 初始测试设计为失败
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图
```
test_hardware_integration.py
├── 硬件接口（被测试/Mock）
│   ├── MockRouterInterface
│   ├── RouterManager
│   ├── CSICollector
│   ├── ConfigManager
│   └── UnreliableRouter
├── 实际硬件接口（生产代码）
│   └── src.hardware.router_interface.RouterInterface
├── 科学计算
│   └── numpy (随机数据生成)
└── 异步测试
    └── pytest-asyncio
```

### 4.2 关键文件路径
| 文件 | 路径 | 用途 |
|------|------|------|
| 测试文件 | `v1/tests/integration/test_hardware_integration.py` | 硬件集成测试 |
| 路由器接口 | `v1/src/hardware/router_interface.py` | 真实路由器接口 |
| CSI提取器 | `v1/src/hardware/csi_extractor.py` | CSI数据提取 |

### 4.3 实际路由器接口 (`v1/src/hardware/router_interface.py`)
```python
class RouterInterface:
    """通过SSH与WiFi路由器通信的接口"""
    
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        self.config = config
        self.logger = logger or logging.getLogger(__name__)
        
        # 连接参数
        self.host = config['host']
        self.port = config['port']
        self.username = config['username']
        self.password = config['password']
        self.command_timeout = config.get('command_timeout', 30)
        self.connection_timeout = config.get('connection_timeout', 10)
        self.max_retries = config.get('max_retries', 3)
        
        # 连接状态
        self.is_connected = False
        self.ssh_client = None
    
    async def connect(self) -> bool:
        """建立SSH连接"""
        try:
            self.ssh_client = await asyncssh.connect(
                self.host,
                port=self.port,
                username=self.username,
                password=self.password,
                connect_timeout=self.connection_timeout
            )
            self.is_connected = True
            return True
        except Exception as e:
            self.logger.error(f"Failed to connect: {e}")
            return False
    
    async def execute_command(self, command: str) -> str:
        """通过SSH执行命令"""
        if not self.is_connected:
            raise RouterConnectionError("Not connected")
        
        for attempt in range(self.max_retries):
            try:
                result = await self.ssh_client.run(command, timeout=self.command_timeout)
                if result.returncode != 0:
                    raise RouterConnectionError(f"Command failed: {result.stderr}")
                return result.stdout
            except ConnectionError:
                if attempt < self.max_retries - 1:
                    await asyncio.sleep(self.retry_delay)
                else:
                    raise
```

---

## 5. 依赖与外部交互

### 5.1 Python依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| numpy | 随机数据生成 | ^1.24 |
| pytest-asyncio | 异步测试 | ^0.21 |
| asyncssh | SSH通信（生产） | ^2.14 |

### 5.2 硬件交互协议
| 协议 | 用途 | 命令示例 |
|------|------|----------|
| SSH | 路由器管理 | `iwconfig wlan0 channel 6` |
| UDP | CSI数据接收 | 端口5005 |
| ICMP | 心跳检测 | `ping 192.168.1.1` |

### 5.3 配置验证规则
```python
# 频率范围
FREQ_MIN = 2.4e9  # 2.4 GHz
FREQ_MAX = 6e9    # 6 GHz

# 带宽选项
BANDWIDTH_OPTIONS = [20e6, 40e6, 80e6, 160e6]  # MHz

# 采样率范围
SAMPLE_RATE_MIN = 100   # Hz
SAMPLE_RATE_MAX = 10000 # Hz

# 信道范围
CHANNEL_MIN = 1
CHANNEL_MAX = 196
```

---

## 6. 风险、边界与改进建议

### 6.1 当前实现限制

#### 6.1.1 Mock限制
| 限制 | 说明 | 影响 |
|------|------|------|
| 无真实硬件 | 全部使用Mock | 无法发现真实硬件问题 |
| 简化状态机 | 真实路由器更复杂 | 状态转换可能不完整 |
| 固定延迟 | 使用sleep模拟 | 无法反映网络波动 |

#### 6.1.2 测试覆盖限制
| 限制 | 说明 | 影响 |
|------|------|------|
| 无固件交互 | 未测试固件命令 | 固件兼容性问题未暴露 |
| 无CSI解析 | 使用随机数据 | 真实CSI解析未测试 |
| 单线程 | 无并发压力测试 | 并发问题未暴露 |

### 6.2 边界条件

#### 6.2.1 连接边界
```python
# 连接重试边界
max_retries = 5
retry_delay = 0.1  # 秒

# 超时边界
connection_timeout = 1.0  # 秒
command_timeout = 30.0    # 秒

# 并发连接边界
max_concurrent_connections = 10
```

#### 6.2.2 配置边界
```python
# 频率边界
assert 2.4e9 <= frequency <= 6e9

# 带宽边界
assert bandwidth in [20e6, 40e6, 80e6, 160e6]

# 采样率边界
assert 100 <= sample_rate <= 10000
```

### 6.3 改进建议

#### 6.3.1 硬件在环测试
```python
# 建议：添加硬件在环测试
import pytest

# 使用pytest标记区分硬件测试
pytestmark = [
    pytest.mark.hardware,  # 需要真实硬件
    pytest.mark.slow       # 运行较慢
]

class TestHardwareInLoop:
    """硬件在环测试"""
    
    @pytest.fixture
    async def real_router(self):
        """提供真实路由器连接"""
        config = {
            'host': os.getenv('TEST_ROUTER_IP', '192.168.1.1'),
            'port': 22,
            'username': os.getenv('TEST_ROUTER_USER', 'admin'),
            'password': os.getenv('TEST_ROUTER_PASS', 'password'),
        }
        router = RouterInterface(config)
        connected = await router.connect()
        if not connected:
            pytest.skip("Router not available")
        yield router
        await router.disconnect()
    
    async def test_real_csi_collection(self, real_router):
        """测试真实CSI采集"""
        # 配置CSI监控
        await real_router.configure_csi_monitoring({'channel': 6})
        
        # 采集数据
        csi_data = await real_router.get_csi_data()
        
        # 验证数据
        assert csi_data.amplitude is not None
        assert csi_data.phase is not None
        assert csi_data.num_antennas > 0
        assert csi_data.num_subcarriers > 0
```

#### 6.3.2 故障注入测试
```python
# 建议：添加故障注入测试
class TestFaultInjection:
    """故障注入测试"""
    
    async def test_network_partition(self):
        """测试网络分区故障"""
        # 使用tc命令模拟网络分区
        # 验证系统恢复行为
    
    async def test_high_packet_loss(self):
        """测试高丢包率"""
        # 使用tc模拟丢包
        # 验证数据完整性
    
    async def test_router_reboot(self):
        """测试路由器重启"""
        # 模拟路由器重启
        # 验证自动重连
```

#### 6.3.3 性能基准测试
```python
# 建议：添加性能基准测试
class TestHardwarePerformance:
    """硬件性能测试"""
    
    async def test_csi_throughput(self):
        """测试CSI吞吐量"""
        # 持续采集60秒
        # 计算实际采样率
        # 验证丢包率
    
    async def test_connection_stability(self):
        """测试连接稳定性"""
        # 保持连接24小时
        # 监控连接断开次数
        # 监控心跳成功率
```

#### 6.3.4 配置管理增强
```python
# 建议：配置版本控制
class VersionedConfigManager(ConfigManager):
    """带版本控制的配置管理器"""
    
    def __init__(self):
        super().__init__()
        self.config_history = {}
    
    def set_router_config(self, router_id: str, config: Dict[str, Any], 
                          user: str = None) -> bool:
        """设置配置并记录版本"""
        # 验证配置
        validation = self.validate_config(config)
        if not validation["valid"]:
            return False
        
        # 保存配置
        self.router_configs[router_id] = config
        
        # 记录版本
        version = {
            "timestamp": datetime.utcnow().isoformat(),
            "config": config.copy(),
            "user": user,
            "version_id": str(uuid.uuid4())
        }
        
        if router_id not in self.config_history:
            self.config_history[router_id] = []
        self.config_history[router_id].append(version)
        
        return True
    
    def rollback_config(self, router_id: str, version_id: str) -> bool:
        """回滚到指定版本"""
        # 查找版本
        # 恢复配置
        # 记录回滚操作
```

### 6.4 生产环境建议
```python
# 硬件服务生产配置
class HardwareProductionConfig:
    """硬件服务生产配置"""
    
    # 连接配置
    CONNECTION_TIMEOUT = 10.0
    COMMAND_TIMEOUT = 30.0
    MAX_RETRIES = 3
    RETRY_DELAY = 1.0
    
    # 心跳配置
    HEARTBEAT_INTERVAL = 30.0  # 秒
    HEARTBEAT_TIMEOUT = 5.0    # 秒
    
    # CSI采集配置
    CSI_BUFFER_SIZE = 1000
    CSI_SAMPLE_RATE = 1000     # Hz
    CSI_BATCH_SIZE = 100
    
    # 监控配置
    HEALTH_CHECK_INTERVAL = 60  # 秒
    METRICS_ENABLED = True
```
