# v1/src/hardware/router_interface.py 研究文档

## 场景与职责

`router_interface.py` 是 WiFi-DensePose 系统的路由器通信模块，负责通过 SSH 协议与 WiFi 路由器建立连接、执行命令、获取 CSI 数据和系统状态。该模块为系统提供了与商用/开源路由器（如运行 OpenWrt 或 Atheros CSI Tool 固件的路由器）交互的标准化接口。

### 在系统中的定位
- **所属模块**: `v1/src/hardware/` - 硬件抽象层
- **上层调用方**:
  - `v1/src/services/hardware_service.py` - 硬件服务层（但注意：该文件实际导入的是 `src.core.router_interface`，而非本文件）
  - `v1/tests/unit/test_router_interface_tdd.py` - TDD 单元测试
  - `v1/tests/unit/test_router_interface.py` - 传统单元测试
  - `v1/tests/integration/test_csi_pipeline.py` - 集成测试
  - `v1/tests/integration/test_hardware_integration.py` - 硬件集成测试
- **依赖关系**:
  - 导入 `csi_extractor.CSIData` 作为返回类型

## 功能点目的

### 1. 路由器连接管理
- **SSH 连接建立**: 使用 `asyncssh` 库建立异步 SSH 连接
- **连接状态跟踪**: 维护 `is_connected` 状态标志
- **优雅断开**: 确保资源正确释放

### 2. 命令执行
- **远程命令执行**: 在路由器上执行 shell 命令
- **重试机制**: 可配置的失败重试策略
- **错误处理**: 区分连接错误和命令执行错误

### 3. CSI 数据获取
- **数据检索**: 通过 `iwlist scan | grep CSI` 命令获取 CSI 信息
- **预留解析接口**: `_parse_csi_response` 方法（当前未实现完整解析）

### 4. 路由器状态监控
- **系统状态获取**: CPU、内存、WiFi 状态、运行时间
- **健康检查**: 简单的 ping/pong 测试
- **CSI 监控配置**: 配置 WiFi 信道等参数

## 具体技术实现

### 关键数据结构

#### 配置参数 (行 25-48)
```python
{
    'host': str,              # 路由器 IP 地址
    'port': int,              # SSH 端口（默认 22）
    'username': str,          # SSH 用户名
    'password': str,          # SSH 密码
    'command_timeout': int,   # 命令超时（默认 30 秒）
    'connection_timeout': int,# 连接超时（默认 10 秒）
    'max_retries': int,       # 最大重试次数（默认 3）
    'retry_delay': float      # 重试间隔（默认 1.0 秒）
}
```

### 关键流程

#### SSH 连接流程 (行 72-93)
```python
async def connect(self) -> bool:
    # 1. 使用 asyncssh.connect() 建立连接
    # 2. 设置连接超时参数
    # 3. 更新 is_connected 状态
    # 4. 异常时记录日志并返回 False
```

#### 命令执行流程 (行 103-135)
```python
async def execute_command(self, command: str) -> str:
    # 1. 验证已连接状态
    # 2. 循环重试（最多 max_retries 次）
    # 3. 使用 ssh_client.run() 执行命令
    # 4. 检查返回码，非零则抛出异常
    # 5. 返回 stdout 内容
```

#### CSI 数据获取流程 (行 137-150)
```python
async def get_csi_data(self) -> CSIData:
    # 1. 执行 "iwlist scan | grep CSI" 命令
    # 2. 调用 _parse_csi_response() 解析结果
    # 3. 返回 CSIData 对象
```

### 异常体系

| 异常类 | 用途 | 触发条件 |
|--------|------|----------|
| `RouterConnectionError` | 连接/命令错误 | SSH 连接失败、命令执行失败、未连接时执行命令 |

### 状态解析方法

#### CSI 响应解析 (行 201-222)
```python
def _parse_csi_response(self, response: str) -> CSIData:
    """当前实现抛出异常，提示需要实现具体解析逻辑"""
    raise RouterConnectionError(
        "Real CSI data parsing from router responses is not yet implemented. "
        "Collecting CSI data from a router requires: "
        "(1) a router with CSI-capable firmware (e.g., Atheros CSI Tool, Nexmon), "
        "(2) proper hardware setup and configuration, and "
        "(3) a parser for the specific binary/text format produced by the firmware. "
        "See docs/hardware-setup.md for instructions on configuring your router for CSI collection."
    )
```

#### 系统状态解析 (行 224-241)
```python
def _parse_status_response(self, response: str) -> Dict[str, Any]:
    """当前为 Mock 实现，返回固定值"""
    return {
        'cpu_usage': 25.5,
        'memory_usage': 60.2,
        'wifi_status': 'active',
        'uptime': '5 days, 3 hours',
        'raw_response': response
    }
```

### 安全配置

#### 信道配置验证 (行 167-186)
```python
async def configure_csi_monitoring(self, config: Dict[str, Any]) -> bool:
    channel = config.get('channel', 6)
    # 严格验证：必须是 1-196 范围内的整数
    if not isinstance(channel, int) or not (1 <= channel <= 196):
        raise ValueError(f"Invalid WiFi channel: {channel}")
    # 使用参数化命令，防止注入
    command = f"iwconfig wlan0 channel {channel} && echo 'CSI monitoring configured'"
```

## 关键代码路径与文件引用

### 类结构
```
RouterInterface
    ├── __init__(config, logger)
    ├── connect() -> bool
    ├── disconnect() -> None
    ├── execute_command(command) -> str
    ├── get_csi_data() -> CSIData
    ├── get_router_status() -> Dict
    ├── configure_csi_monitoring(config) -> bool
    ├── health_check() -> bool
    ├── _parse_csi_response(response) -> CSIData
    └── _parse_status_response(response) -> Dict
```

### 依赖导入图
```
router_interface.py
    ├── asyncssh          # SSH 客户端库
    ├── numpy             # 数组操作（为 CSIData 预留）
    ├── csi_extractor     # CSIData 类型
    │       └── CSIData
    └── typing/logging    # 标准库
```

### 测试覆盖
| 测试文件 | 覆盖范围 |
|----------|----------|
| `test_router_interface_tdd.py` | 完整的 TDD 测试套件（415 行） |
| `test_router_interface.py` | 传统单元测试（244 行） |
| `test_hardware_integration.py` | 集成测试中的 Mock 路由器 |

## 依赖与外部交互

### 外部依赖
| 包 | 用途 | 版本要求 |
|----|------|----------|
| `asyncssh` | 异步 SSH 连接 | >= 2.0 |
| `numpy` | 数值计算 | - |
| `asyncio` | 异步 I/O | 标准库 |
| `datetime` | 时间戳处理 | 标准库 |
| `typing` | 类型注解 | 标准库 |
| `logging` | 日志记录 | 标准库 |

### 内部依赖
| 模块 | 关系 |
|------|------|
| `csi_extractor.CSIData` | 类型导入，用于 CSI 数据返回 |

### 路由器端要求
- 支持 SSH 访问
- 安装 CSI 采集固件（如 Atheros CSI Tool、Nexmon）
- 支持 `iwlist`、`iwconfig`、`cat /proc/stat` 等命令

## 风险、边界与改进建议

### 已知限制

1. **CSI 解析未实现** (行 201-222)
   - `_parse_csi_response` 仅抛出异常
   - 需要针对具体路由器固件实现解析器
   - 当前无法从路由器获取实际 CSI 数据

2. **状态解析为 Mock** (行 224-241)
   ```python
   # 当前返回固定值，非真实解析
   return {
       'cpu_usage': 25.5,
       'memory_usage': 60.2,
       ...
   }
   ```

3. **单一路由器接口** (行 22)
   - 每个实例只连接一台路由器
   - 多路由器场景需要管理多个实例

4. **密码明文存储**
   ```python
   self.password = config['password']  # 行 44
   ```
   - 配置中密码以明文形式传递和存储

### 改进建议

1. **实现 CSI 解析器**
   ```python
   class AtherosCSIParser:
       """Atheros CSI Tool 格式解析器"""
       def parse(self, raw_bytes: bytes) -> CSIData:
           # 实现 Atheros 二进制格式解析
           pass
   
   class NexmonCSIParser:
       """Nexmon 固件格式解析器"""
       def parse(self, raw_bytes: bytes) -> CSIData:
           # 实现 Nexmon 格式解析
           pass
   ```

2. **实现真实状态解析**
   ```python
   def _parse_status_response(self, response: str) -> Dict[str, Any]:
       """解析 /proc/stat、free、iwconfig 输出"""
       cpu_match = re.search(r'cpu\s+(\d+)', response)
       mem_match = re.search(r'MemFree:\s+(\d+)', response)
       # ... 实际解析逻辑
   ```

3. **安全增强**
   ```python
   # 支持 SSH 密钥认证
   config = {
       'host': '192.168.1.1',
       'private_key': '/path/to/key',  # 替代密码
       'private_key_passphrase': '...'  # 可选
   }
   ```

4. **连接池管理**
   ```python
   class RouterConnectionPool:
       """多路由器连接管理"""
       def __init__(self):
           self._connections: Dict[str, RouterInterface] = {}
       
       async def get_connection(self, router_id: str) -> RouterInterface:
           # 实现连接复用和健康检查
   ```

5. **异步流式 CSI 采集**
   ```python
   async def stream_csi(self, callback: Callable[[CSIData], None]) -> None:
       """持续流式采集 CSI 数据"""
       # 使用路由器端的持续输出模式
       # 如: cat /proc/ath_csi_stream
   ```

### 安全考虑

1. **命令注入防护** ✅
   - 信道配置已做类型和范围验证
   - 建议对所有字符串参数进行白名单验证

2. **凭据安全** ⚠️
   - 当前使用密码认证
   - 建议支持 SSH 密钥和密钥托管服务

3. **网络隔离** ⚠️
   - 默认连接内网路由器
   - 生产环境应限制路由器管理接口访问

### 测试建议

1. **Mock SSH 服务器**: 使用 `pytest-asyncio` 和 `asynctest` 创建 Mock
2. **固件兼容性测试**: 针对常见路由器固件的测试矩阵
3. **长时间稳定性测试**: SSH 连接保活和重连机制
4. **并发测试**: 多路由器同时连接场景
