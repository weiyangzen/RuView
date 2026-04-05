# v1/src/hardware/router_interface.py 研究文档

## 场景与职责

路由器接口模块是 WiFi-DensePose 系统中负责与 WiFi 路由器进行 SSH 通信的组件，主要用于配置 CSI (Channel State Information) 监控模式和采集 CSI 数据。该模块作为硬件层的一部分，封装了与路由器的底层通信细节。

### 核心职责

1. **SSH 连接管理**：建立和维护与路由器的 SSH 连接
2. **命令执行**：在路由器上执行 CSI 相关命令
3. **CSI 配置**：配置 WiFi 信道、监控模式等参数
4. **状态监控**：获取路由器系统状态和 CSI 数据
5. **健康检查**：验证路由器连接状态

### 设计原则

- **TDD 导向**：采用测试驱动开发方法设计接口
- **异步操作**：使用 `asyncssh` 进行异步 SSH 通信
- **错误透明**：不返回占位数据，明确告知功能未实现状态
- **配置验证**：严格的配置参数校验

## 功能点目的

### 1. 异常体系 (`RouterConnectionError`)

**目的**：统一路由器连接和通信错误的异常类型

**使用场景**：
- SSH 连接失败
- 命令执行失败
- 未连接状态下尝试操作

### 2. 路由器接口类 (`RouterInterface`)

**目的**：提供统一的路由器操作接口

#### 配置参数

| 参数 | 类型 | 必填 | 说明 |
|-----|------|------|------|
| `host` | str | 是 | 路由器 IP 地址 |
| `port` | int | 是 | SSH 端口（通常 22） |
| `username` | str | 是 | SSH 用户名 |
| `password` | str | 是 | SSH 密码 |
| `command_timeout` | int | 否 | 命令执行超时（默认 30 秒） |
| `connection_timeout` | int | 否 | 连接超时（默认 10 秒） |
| `max_retries` | int | 否 | 最大重试次数（默认 3） |
| `retry_delay` | float | 否 | 重试间隔（默认 1.0 秒） |

#### 核心方法

| 方法 | 功能 | 返回值 |
|-----|------|-------|
| `connect()` | 建立 SSH 连接 | `bool` |
| `disconnect()` | 断开 SSH 连接 | `None` |
| `execute_command(cmd)` | 执行远程命令 | `str`（命令输出） |
| `get_csi_data()` | 获取 CSI 数据 | `CSIData` |
| `get_router_status()` | 获取路由器状态 | `Dict[str, Any]` |
| `configure_csi_monitoring(config)` | 配置 CSI 监控 | `bool` |
| `health_check()` | 健康检查 | `bool` |

#### 关键流程

**SSH 连接流程** (`connect`)：
```python
self.ssh_client = await asyncssh.connect(
    self.host,
    port=self.port,
    username=self.username,
    password=self.password,
    connect_timeout=self.connection_timeout
)
```

**命令执行流程** (`execute_command`)：
1. 检查连接状态
2. 重试循环（最多 `max_retries` 次）
3. 执行命令并获取结果
4. 检查返回码，非零时抛出异常

**CSI 配置流程** (`configure_csi_monitoring`)：
1. 验证信道参数（整数，范围 1-196）
2. 构建 `iwconfig` 命令
3. 执行配置命令

### 3. CSI 数据获取 (`get_csi_data`)

**当前状态**：**未实现**

**实现说明**：
```python
async def get_csi_data(self) -> CSIData:
    response = await self.execute_command("iwlist scan | grep CSI")
    return self._parse_csi_response(response)
```

`_parse_csi_response` 方法始终抛出 `RouterConnectionError`，说明：
> "Real CSI data parsing from router responses is not yet implemented. Collecting CSI data from a router requires: (1) a router with CSI-capable firmware (e.g., Atheros CSI Tool, Nexmon), (2) proper hardware setup and configuration, and (3) a parser for the specific binary/text format produced by the firmware."

### 4. 状态解析 (`_parse_status_response`)

**当前状态**：**Mock 实现**

返回固定格式的状态字典：
```python
return {
    'cpu_usage': 25.5,
    'memory_usage': 60.2,
    'wifi_status': 'active',
    'uptime': '5 days, 3 hours',
    'raw_response': response
}
```

**说明**：实际实现需要解析 `cat /proc/stat && free && iwconfig` 的输出

## 具体技术实现

### 构造阶段的配置落盘

`RouterInterface.__init__()` 先调用 `_validate_config(config)`，之后把配置字段拆到实例属性：

- `host` / `port`
- `username` / `password`
- `command_timeout`
- `connection_timeout`
- `max_retries`
- `retry_delay`

这种“拆平”设计避免后续方法频繁从 `self.config` 取值，也让测试可以直接断言实例字段。

### SSH 连接与状态位

`connect()` 的行为是一次性建立 `asyncssh.connect(...)`，成功后同时设置：

- `self.ssh_client`
- `self.is_connected = True`

失败则统一清空连接状态并返回 `False`。这意味着该类把“是否可操作”绑定到一个布尔位，而不是每次调用再探测连接活性。优点是快，缺点是如果远端在建连后半途中断，`is_connected` 可能短暂滞后于真实网络状态。

### 命令执行重试模型

`execute_command()` 的关键流程是：

1. 先检查 `is_connected`
2. 进入 `for attempt in range(self.max_retries)`
3. 调用 `self.ssh_client.run(command, timeout=self.command_timeout)`
4. 非零返回码立即转成 `RouterConnectionError`
5. 仅对 `ConnectionError` 做 sleep+retry
6. 其他异常直接包装成 `RouterConnectionError`

这里的设计很明确：它认为“网络瞬断”值得重试，“命令语义错误”不值得重试。这个分层是合理的，但也意味着 `asyncssh` 抛出的异常类型如果不落在 `ConnectionError` 上，就会直接走失败路径。

### 三类业务调用的实现差异

1. `get_csi_data()`
   - 真正执行命令：`iwlist scan | grep CSI`
   - 然后调用 `_parse_csi_response()`
   - 当前解析函数固定抛错，所以这个接口在产品语义上是“显式未完成”

2. `get_router_status()`
   - 真正执行命令：`cat /proc/stat && free && iwconfig`
   - 但 `_parse_status_response()` 仍返回 mock 字典
   - 因此它是“命令真实、解析假的”半实现状态

3. `configure_csi_monitoring()`
   - 唯一具备真实防注入校验的路径
   - 只允许整数 `channel` 且范围 `1-196`
   - 再拼接 `iwconfig wlan0 channel {channel}`

从成熟度看，这三个接口并不对齐，配置路径最像真实实现，采集路径最像占位实现。

## 关键代码路径与文件引用

### 类关系图

```
RouterInterface
├── connect() / disconnect()
├── execute_command()
├── get_csi_data()
│   └── _parse_csi_response() [未实现]
├── get_router_status()
│   └── _parse_status_response() [Mock]
├── configure_csi_monitoring()
└── health_check()
```

### 被调用方（上游依赖）

| 文件路径 | 引用内容 | 用途 |
|---------|---------|------|
| `v1/tests/unit/test_router_interface.py` | `RouterInterface`, `RouterConnectionError` | 单元测试 |
| `v1/tests/unit/test_router_interface_tdd.py` | `RouterInterface` | TDD 测试 |
| `v1/tests/integration/test_csi_pipeline.py` | `RouterInterface` | 集成测试 |
| `v1/tests/integration/test_hardware_integration.py` | `RouterInterface` | 硬件集成测试 |
| `v1/src/services/hardware_service.py` | `RouterInterface` | 硬件服务层 |

### 调用方（下游依赖）

| 依赖 | 用途 |
|-----|------|
| `asyncssh` | 异步 SSH 客户端 |
| `asyncio` | 异步 I/O |
| `numpy` | 数值计算（CSI 数据处理） |
| `src.hardware.csi_extractor.CSIData` | CSI 数据结构 |

### 与核心层的关系

**注意**：系统中存在两个 `RouterInterface` 实现：

1. **`v1/src/hardware/router_interface.py`**（当前文件）
   - 使用 `asyncssh` 进行 SSH 通信
   - 配置参数使用 `host`, `port`, `username`, `password`
   - CSI 数据获取未实现

2. **`v1/src/core/router_interface.py`**
   - 不同的实现，使用 mock 数据生成器
   - 配置参数使用 `router_id`, `host`, `mock_mode` 等
   - 被 `hardware_service.py` 实际使用

**问题**：存在实现分裂，两个类同名但接口不同，可能导致混淆。

## 依赖与外部交互

### 外部系统交互

1. **WiFi 路由器**：通过 SSH 协议连接
   - 需要路由器开启 SSH 服务
   - 需要 CSI 能力固件（Atheros CSI Tool / Nexmon）

2. **CSI 采集命令**：
   - `iwlist scan | grep CSI` - 尝试获取 CSI 数据
   - `iwconfig wlan0 channel {channel}` - 配置信道
   - `cat /proc/stat && free && iwconfig` - 获取系统状态

### 配置依赖

路由器配置通常来自：
- `v1/src/config/settings.py` - SSH 凭据、超时设置
- `v1/src/config/domains.py` - 路由器列表和配置

### 测试依赖

| 测试文件 | 测试重点 |
|---------|---------|
| `test_router_interface.py` | SSH 连接、命令执行、配置验证 |
| `test_router_interface_tdd.py` | TDD 原则下的功能测试 |
| `test_csi_pipeline.py` | 与 CSI 提取器的集成 |
| `test_hardware_integration.py` | 多路由器管理、错误处理 |

## 风险、边界与改进建议

### 当前风险

1. **功能未实现**：CSI 数据获取功能完全未实现，仅返回错误
2. **实现分裂**：与 `src/core/router_interface.py` 存在同名类但不同接口
3. **测试依赖**：单元测试使用 `paramiko` mock，但实际代码使用 `asyncssh`
4. **安全隐患**：密码以明文形式存储在配置中

### 边界限制

| 限制项 | 说明 |
|-------|------|
| 固件依赖 | 需要 Atheros CSI Tool 或 Nexmon 固件 |
| 硬件兼容 | 仅支持特定型号的路由器（如 TP-Link WDR4300） |
| 信道范围 | 1-196（覆盖 2.4GHz 和 5GHz 频段） |
| 并发连接 | 未实现连接池，每个实例独立连接 |

### 改进建议

1. **统一 RouterInterface 实现**：
   - 合并 `hardware/router_interface.py` 和 `core/router_interface.py`
   - 或者明确区分职责并重命名

2. **实现 CSI 数据解析**：
   ```python
   # 需要实现的 Atheros CSI 格式解析
   def _parse_atheros_csi(self, raw_data: bytes) -> CSIData:
       # Atheros CSI Tool 二进制格式解析
       # 参考：http://pdcc.ntu.edu.sg/wands/Atheros/
   ```

3. **安全增强**：
   - 支持 SSH 密钥认证
   - 使用密钥管理服务存储凭据
   - 添加连接加密验证

4. **功能完善**：
   - 实现 `_parse_status_response` 的真实解析逻辑
   - 添加 CSI 数据速率控制
   - 实现连接保活机制

5. **测试改进**：
   - 统一 mock 库（`asyncssh` 而非 `paramiko`）
   - 添加集成测试用例
   - 测试错误恢复逻辑

6. **监控增强**：
   - 添加连接质量指标
   - 记录命令执行延迟
   - 实现连接状态事件通知

---

*文档生成时间：2026-04-05*
*研究范围：代码、配置、测试、SSH 协议*
