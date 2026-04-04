# WiFi-DensePose v1/src/services 深度研究文档

**研究范围**: `v1/src/services/` 目录下的所有服务模块  
**研究执行器**: kimi (k2p5)  
**文档生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 整体架构定位

`v1/src/services/` 是 WiFi-DensePose 系统的**核心业务服务层**，位于 API 层 (`v1/src/api/`) 和核心处理层 (`v1/src/core/`) 之间，承担以下关键职责：

```
┌─────────────────────────────────────────────────────────────┐
│                    API Layer (FastAPI)                       │
│  routers/  ├──  dependencies.py  └──  middleware/           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  Services Layer (本文档)                     │
│  orchestrator.py  ├──  pose_service.py  └──  ...            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Core Processing Layer                     │
│  csi_processor.py  ├──  phase_sanitizer.py  └──  ...        │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 各服务职责矩阵

| 服务模块 | 核心职责 | 生命周期管理 | 状态管理 |
|---------|---------|-------------|---------|
| `orchestrator.py` | 全局服务编排、启动/关闭协调 | 是（全局） | 全局服务注册表 |
| `health_check.py` | 系统健康状态监控 | 否 | 各服务健康状态缓存 |
| `metrics.py` | 指标收集与统计 | 否 | 时间序列数据缓冲 |
| `pose_service.py` | 姿态估计业务逻辑 | 是 | 处理统计、校准状态 |
| `stream_service.py` | WebSocket 流服务 | 是 | 连接池、数据缓冲 |
| `hardware_service.py` | 硬件接口管理 | 是 | 路由器连接状态 |

---

## 2. 功能点目的

### 2.1 ServiceOrchestrator (服务编排器)

**文件**: `v1/src/services/orchestrator.py` (395行)

**核心功能**:
- **服务生命周期管理**: 统一管理所有服务的初始化、启动、关闭流程
- **依赖注入协调**: 通过 `src/api/dependencies.py` 获取服务实例
- **后台任务调度**: 健康检查循环、指标收集循环、姿态流循环
- **服务状态聚合**: 提供全局服务状态查询接口

**关键方法**:
```python
async def initialize()      # 初始化所有服务
async def start()           # 启动服务和后台任务
async def shutdown()        # 优雅关闭所有服务
async def restart_service() # 重启指定服务
async def get_service_status()  # 获取所有服务状态
```

### 2.2 HealthCheckService (健康检查服务)

**文件**: `v1/src/services/health_check.py` (465行)

**核心功能**:
- **多维度健康检查**: API、数据库、Redis、硬件、姿态、流服务
- **健康状态分级**: `HEALTHY` / `DEGRADED` / `UNHEALTHY` / `UNKNOWN`
- **检查历史追踪**: 保留最近10次检查结果
- **并发检查执行**: 使用 `asyncio.gather` 并行执行所有检查

**检查项详情**:
| 检查项 | 检查内容 | 失败影响 |
|-------|---------|---------|
| API | 基础运行状态、uptime | 系统不可用 |
| Database | 连接状态、连接池状态 | 数据持久化失败 |
| Redis | 连接可用性、响应时间 | 缓存/限流失效 |
| Hardware | 路由器连接状态 | CSI数据采集失败 |
| Pose | 姿态服务运行状态 | 姿态估计失败 |
| Stream | 流服务运行状态 | 实时推送失败 |

### 2.3 MetricsService (指标服务)

**文件**: `v1/src/services/metrics.py` (431行)

**核心功能**:
- **系统指标收集**: CPU、内存、磁盘、网络 (通过 `psutil`)
- **应用指标收集**: 请求数、连接数、姿态检测数、CSI数据点数
- **多类型指标支持**: Counter、Gauge、Histogram
- **时间序列存储**: 使用 `deque(maxlen=1000)` 限制内存使用
- **装饰器计时**: `@time_function` 自动记录函数执行时间

**指标分类**:
```python
# 系统指标
system_cpu_usage, system_memory_usage, system_disk_usage
system_network_bytes_sent, system_network_bytes_recv

# 应用指标
app_requests_total, app_request_duration, app_active_connections
app_pose_detections, app_pose_processing_time, app_csi_data_points

# 错误指标
app_errors_total, app_http_errors
```

### 2.4 PoseService (姿态估计服务)

**文件**: `v1/src/services/pose_service.py` (856行)

**核心功能**:
- **CSI数据处理**: 调用 `CSIProcessor` 预处理原始CSI数据
- **姿态估计**: 通过 `DensePoseHead` 和 `ModalityTranslationNetwork` 进行推理
- **多区域支持**: 支持按zone_id进行分区检测
- **校准管理**: 5秒基线噪声采集校准流程
- **Mock模式**: 开发测试时使用模拟数据 (`mock_pose_data`)

**关键数据结构**:
```python
# 17个关键点定义
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]

# 姿态输出格式
pose = {
    "person_id": int,
    "confidence": float,
    "keypoints": List[{"name": str, "x": float, "y": float, "confidence": float}],
    "bounding_box": {"x": float, "y": float, "width": float, "height": float},
    "activity": str,  # walking/standing/sitting/lying/unknown
}
```

### 2.5 StreamService (流服务)

**文件**: `v1/src/services/stream_service.py` (397行)

**核心功能**:
- **WebSocket连接管理**: 维护活跃连接集合
- **数据广播**: 姿态数据、CSI数据、系统状态的实时推送
- **缓冲区管理**: `deque(maxlen=stream_buffer_size)` 存储最近数据
- **心跳机制**: 定期发送心跳保持连接
- **初始数据推送**: 新连接建立时推送历史缓冲数据

**消息类型**:
```python
"pose_update"      # 姿态数据更新
"csi_update"       # CSI数据更新
"system_status"    # 系统状态更新
"heartbeat"        # 心跳消息
"initial_poses"    # 初始姿态数据（新连接）
"initial_csi"      # 初始CSI数据（新连接）
```

### 2.6 HardwareService (硬件服务)

**文件**: `v1/src/services/hardware_service.py` (482行)

**核心功能**:
- **路由器连接管理**: SSH连接路由器采集CSI数据
- **数据采集循环**: 按 `hardware_polling_interval` 定期采集
- **健康监控循环**: 30秒间隔检查路由器健康状态
- **数据缓冲**: 最近1000个样本的循环缓冲区
- **Mock模式支持**: 无硬件时模拟数据生成

**核心统计**:
```python
stats = {
    "total_samples": 0,          # 总采样数
    "successful_samples": 0,     # 成功采样数
    "failed_samples": 0,         # 失败采样数
    "average_sample_rate": 0.0,  # 平均采样率
    "last_sample_time": None,    # 最后采样时间
    "connected_routers": 0       # 连接路由器数
}
```

---

## 3. 具体技术实现

### 3.1 服务初始化流程

```python
# orchestrator.py 初始化顺序
async def initialize():
    # 1. 核心服务
    await self.health_service.initialize()
    await self.metrics_service.initialize()
    
    # 2. 应用服务（通过依赖注入获取）
    self.hardware_service = get_hardware_service()
    await self.hardware_service.initialize()
    
    self.pose_service = get_pose_service()
    await self.pose_service.initialize()
    
    self.stream_service = get_stream_service()
    await self.stream_service.initialize()
    
    # 3. 流处理器
    self.pose_stream_handler = PoseStreamHandler(...)
```

### 3.2 后台任务调度机制

```python
# orchestrator.py 后台任务启动
async def _start_background_tasks():
    # 健康检查循环
    if self.settings.health_check_interval > 0:
        task = asyncio.create_task(self._health_check_loop())
        self._background_tasks.append(task)
    
    # 指标收集循环（每60秒）
    if self.settings.metrics_enabled:
        task = asyncio.create_task(self._metrics_collection_loop())
        self._background_tasks.append(task)
    
    # 姿态流循环
    if self.settings.enable_real_time_processing:
        await self.pose_stream_handler.start_streaming()
```

### 3.3 CSI数据处理流水线

```python
# pose_service.py 处理流程
async def process_csi_data(csi_data, metadata):
    # 1. CSI数据预处理
    processed_csi = await self._process_csi(csi_data, metadata)
    
    # 2. 姿态估计
    poses = await self._estimate_poses(processed_csi, metadata)
    
    # 3. 更新统计
    self._update_stats(poses, processing_time)
    
    return {"poses": poses, "processing_time_ms": processing_time}

async def _process_csi(self, csi_data, metadata):
    # 创建CSIData对象
    csi_data_obj = CSIData(...)
    
    # 通过CSIProcessor处理
    detection_result = await self.csi_processor.process_csi_data(csi_data_obj)
    
    # 相位净化
    if phase_data is not None:
        sanitized_phase = self.phase_sanitizer.sanitize(phase_data)
    
    return processed_data

async def _estimate_poses(self, csi_data, metadata):
    # 模态转换：CSI -> 视觉特征
    visual_features = self.modality_translator(csi_tensor)
    
    # DensePose推理
    pose_outputs = self.densepose_model(visual_features)
    
    # 解析输出
    poses = self._parse_pose_outputs(pose_outputs)
    
    # 置信度过滤
    filtered_poses = [p for p in poses if p["confidence"] >= threshold]
    
    return filtered_poses
```

### 3.4 WebSocket数据广播机制

```python
# stream_service.py 广播流程
async def _broadcast_message(self, message: Dict[str, Any]):
    disconnected = set()
    
    for websocket in self.connections.copy():
        try:
            await websocket.send_text(json.dumps(message))
            self.stats["messages_sent"] += 1
        except Exception as e:
            self.stats["messages_failed"] += 1
            disconnected.add(websocket)
    
    # 清理断开连接
    for websocket in disconnected:
        await self.remove_connection(websocket)
```

### 3.5 健康检查并发执行

```python
# health_check.py 并发检查
async def perform_health_checks(self) -> Dict[str, HealthCheck]:
    checks = [
        self._check_api_health(),
        self._check_database_health(),
        self._check_redis_health(),
        self._check_hardware_health(),
        self._check_pose_health(),
        self._check_stream_health(),
    ]
    
    # 并发执行所有检查
    check_results = await asyncio.gather(*checks, return_exceptions=True)
    
    # 处理结果
    for i, result in enumerate(check_results):
        check_name = ["api", "database", "redis", "hardware", "pose", "stream"][i]
        # ... 处理逻辑
```

### 3.6 依赖注入实现

```python
# dependencies.py 服务工厂函数
@lru_cache()
def get_pose_service() -> PoseService:
    settings = get_settings()
    domain_config = get_domain_config()
    return PoseService(settings=settings, domain_config=domain_config)

@lru_cache()
def get_hardware_service() -> HardwareService:
    settings = get_settings()
    domain_config = get_domain_config()
    return HardwareService(settings=settings, domain_config=domain_config)
```

---

## 4. 关键代码路径与文件引用

### 4.1 服务层内部依赖

```
v1/src/services/
├── __init__.py              # 服务导出
├── orchestrator.py          # 依赖: health_check.py, metrics.py, dependencies.py
├── health_check.py          # 依赖: settings.py, dependencies.py (延迟导入)
├── metrics.py               # 依赖: settings.py, connection_manager.py
├── pose_service.py          # 依赖: settings.py, domains.py, csi_processor.py, 
│                            #       phase_sanitizer.py, densepose_head.py, 
│                            #       modality_translation.py
├── stream_service.py        # 依赖: settings.py, domains.py, WebSocket
└── hardware_service.py      # 依赖: settings.py, domains.py, router_interface.py
```

### 4.2 跨层依赖关系

| 服务 | 依赖的上层/同层 | 依赖的下层 |
|-----|---------------|-----------|
| orchestrator | `api.dependencies` | `api.websocket.connection_manager` |
| health_check | - | `database.connection`, `api.dependencies` |
| metrics | - | `api.websocket.connection_manager` |
| pose_service | - | `core.csi_processor`, `core.phase_sanitizer`, `models.*` |
| stream_service | - | - |
| hardware_service | - | `core.router_interface` |

### 4.3 关键配置项

**Settings 相关配置** (`v1/src/config/settings.py`):
```python
# 硬件相关
mock_hardware: bool = False
hardware_polling_interval: float = 0.1
wifi_interface: str = "wlan0"
csi_buffer_size: int = 1000

# 姿态估计相关
mock_pose_data: bool = False
pose_confidence_threshold: float = 0.5
pose_max_persons: int = 10
pose_processing_batch_size: int = 32

# 流服务相关
stream_fps: int = 30
stream_buffer_size: int = 100
websocket_ping_interval: int = 60
enable_real_time_processing: bool = True

# 监控相关
metrics_enabled: bool = True
health_check_interval: int = 30
```

### 4.4 关键调用链

**姿态估计请求处理链**:
```
1. api/routers/pose.py::get_current_pose_estimation()
   └── 2. services/pose_service.py::estimate_poses()
       └── 3. services/pose_service.py::process_csi_data()
           ├── 4. core/csi_processor.py::process_csi_data()
           │   ├── preprocess_csi_data()
           │   ├── extract_features()
           │   └── detect_human_presence()
           ├── 5. core/phase_sanitizer.py::sanitize()
           └── 6. models/modality_translation.py + densepose_head.py
```

**WebSocket数据流链**:
```
1. api/websocket/pose_stream.py::_stream_loop()
   └── 2. services/pose_service.py::get_current_pose_data()
       └── 3. services/pose_service.py::estimate_poses()
   └── 4. api/websocket/connection_manager.py::broadcast()
```

---

## 5. 依赖与外部交互

### 5.1 外部库依赖

| 库 | 用途 | 相关服务 |
|---|------|---------|
| `fastapi` | WebSocket、HTTP API | stream_service, orchestrator |
| `torch` | 神经网络推理 | pose_service |
| `numpy` | 数值计算 | 所有服务 |
| `psutil` | 系统指标采集 | metrics |
| `redis.asyncio` | Redis健康检查 | health_check |
| `scipy` | 信号处理 | csi_processor (下层) |

### 5.2 数据库交互

**HealthCheckService**:
```python
# 检查数据库连接
from src.database.connection import get_database_manager
db_manager = get_database_manager()
await db_manager.test_connection()
```

### 5.3 硬件交互

**HardwareService** 通过 `RouterInterface` 与路由器交互:
```python
# router_interface.py 提供的方法
await router_interface.connect()      # SSH连接
await router_interface.get_csi_data() # 获取CSI数据
await router_interface.check_health() # 健康检查
await router_interface.reconnect()    # 重连
```

### 5.4 WebSocket交互

**StreamService** 与 **ConnectionManager** 协作:
```python
# connection_manager.py 提供全局实例
connection_manager = ConnectionManager()

# 主要方法
await connection_manager.connect(websocket, stream_type, zone_ids)
await connection_manager.disconnect(client_id)
await connection_manager.broadcast(data, stream_type, zone_ids)
await connection_manager.send_to_client(client_id, data)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存泄漏风险

**问题**: `MetricsService` 使用无界 `deque(maxlen=1000)`，但在高并发场景下仍可能累积大量数据。

**代码位置**:
```python
# metrics.py:33
points: deque = field(default_factory=lambda: deque(maxlen=1000))
```

**建议**: 
- 考虑根据可用内存动态调整缓冲区大小
- 添加内存使用监控告警

#### 6.1.2 并发安全问题

**问题**: `StreamService` 的 `connections` 集合在遍历时可能被修改。

**代码位置**:
```python
# stream_service.py:194
for websocket in self.connections.copy():  # 已使用copy()但仍需注意
```

**建议**:
- 使用 `asyncio.Lock` 保护连接集合的修改操作
- 考虑使用 `WeakSet` 自动清理失效连接

#### 6.1.3 循环导入风险

**问题**: `HealthCheckService` 使用延迟导入避免循环导入，但增加了运行时复杂性。

**代码位置**:
```python
# health_check.py:167
from src.database.connection import get_database_manager  # 延迟导入
```

**建议**:
- 考虑使用接口抽象层解耦
- 或者使用依赖注入框架管理依赖

### 6.2 边界条件

#### 6.2.1 硬件服务边界

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 无路由器配置 | 记录警告，继续运行 | 服务标记为运行但无实际功能 |
| 路由器连接断开 | 尝试重连 | 重连期间数据丢失 |
| Mock模式 | 生成模拟数据 | 生产环境误启用风险 |

#### 6.2.2 姿态服务边界

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 无CSI数据输入 | 返回空结果或Mock数据 | 无法区分"无人"和"无数据" |
| 模型未加载 | 使用Mock数据 | 静默降级，用户无感知 |
| 高并发请求 | 同步处理 | 可能阻塞事件循环 |

#### 6.2.3 流服务边界

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 大量并发连接 | 无连接数限制 | 资源耗尽风险 |
| 客户端接收慢 | 消息丢失 | 无背压机制 |
| 网络分区 | 连接保持 | 僵尸连接累积 |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **引入服务注册发现机制**
   - 当前: 硬编码服务名称和依赖关系
   - 建议: 使用服务注册表动态管理服务

2. **添加熔断器模式**
   - 当前: 服务故障时直接返回错误
   - 建议: 实现熔断器防止级联故障

3. **统一配置管理**
   - 当前: 各服务独立读取配置
   - 建议: 配置中心集中管理，支持动态刷新

#### 6.3.2 性能优化

1. **CSI处理流水线并行化**
   ```python
   # 当前: 顺序处理
   preprocessed = await self._process_csi(data)
   poses = await self._estimate_poses(preprocessed)
   
   # 建议: 使用队列实现流水线并行
   ```

2. **WebSocket连接池优化**
   - 当前: 每个连接独立任务
   - 建议: 使用 `asyncio.gather` 批量发送

3. **指标采样优化**
   - 当前: 每分钟全量收集
   - 建议: 高频指标使用采样，低频指标全量

#### 6.3.3 可观测性

1. **添加分布式追踪**
   - 建议: 集成 OpenTelemetry 追踪请求链路

2. **结构化日志**
   - 当前: 使用标准logging
   - 建议: 统一JSON格式，包含trace_id

3. **健康检查扩展**
   - 建议: 添加依赖项健康状态传播

#### 6.3.4 安全性

1. **服务间认证**
   - 当前: 服务间调用无认证
   - 建议: 添加内部API认证机制

2. **资源限制**
   - 建议: 为各服务设置CPU/内存限制

3. **输入验证**
   - 建议: 统一服务层输入验证逻辑

### 6.4 测试覆盖建议

当前测试文件分布:
```
v1/tests/
├── integration/
│   └── test_full_system_integration.py  # 包含服务集成测试
├── unit/
│   ├── test_csi_processor.py
│   ├── test_phase_sanitizer.py
│   └── test_router_interface.py
└── ...
```

**缺失覆盖**:
- `health_check.py`: 无独立单元测试
- `metrics.py`: 无独立单元测试
- `stream_service.py`: 依赖WebSocket，测试复杂
- `orchestrator.py`: 集成测试覆盖，但缺少单元测试

**建议**:
1. 为每个服务创建独立单元测试文件
2. 使用 `pytest-asyncio` 测试异步方法
3. 使用 `unittest.mock` 模拟依赖服务
4. 添加服务契约测试验证接口兼容性

---

## 7. 附录

### 7.1 服务启动顺序

```
1. ServiceOrchestrator.initialize()
   ├── HealthCheckService.initialize()
   ├── MetricsService.initialize()
   ├── HardwareService.initialize()
   │   └── RouterInterface.connect() (对每个路由器)
   ├── PoseService.initialize()
   │   ├── CSIProcessor.__init__()
   │   ├── PhaseSanitizer.__init__()
   │   └── DensePoseHead/ModalityTranslationNetwork (如非Mock)
   └── StreamService.initialize()

2. ServiceOrchestrator.start()
   ├── HealthCheckService.start()
   ├── MetricsService.start()
   ├── HardwareService.start()
   │   └── _data_collection_loop() (后台任务)
   ├── PoseService.start()
   ├── StreamService.start()
   │   └── _streaming_loop() (后台任务)
   └── _start_background_tasks()
       ├── _health_check_loop()
       └── _metrics_collection_loop()
```

### 7.2 配置项映射表

| 配置项 | Settings字段 | 影响服务 | 默认值 |
|-------|-------------|---------|-------|
| Mock硬件 | `mock_hardware` | HardwareService | False |
| Mock姿态数据 | `mock_pose_data` | PoseService | False |
| CSI缓冲区大小 | `csi_buffer_size` | HardwareService, PoseService | 1000 |
| 硬件轮询间隔 | `hardware_polling_interval` | HardwareService | 0.1s |
| 姿态置信度阈值 | `pose_confidence_threshold` | PoseService | 0.5 |
| 最大检测人数 | `pose_max_persons` | PoseService | 10 |
| 流FPS | `stream_fps` | StreamService | 30 |
| 流缓冲区大小 | `stream_buffer_size` | StreamService | 100 |
| WebSocket心跳间隔 | `websocket_ping_interval` | StreamService | 60s |
| 健康检查间隔 | `health_check_interval` | Orchestrator | 30s |
| 指标收集启用 | `metrics_enabled` | Orchestrator | True |

### 7.3 错误码定义

服务层未定义统一错误码，使用异常传播。建议定义:

```python
class ServiceErrorCode(Enum):
    SERVICE_NOT_INITIALIZED = "S001"
    SERVICE_ALREADY_RUNNING = "S002"
    DEPENDENCY_UNAVAILABLE = "S003"
    CONFIGURATION_INVALID = "S004"
    HARDWARE_CONNECTION_FAILED = "H001"
    CSI_PROCESSING_FAILED = "C001"
    POSE_ESTIMATION_FAILED = "P001"
    STREAM_BROADCAST_FAILED = "T001"
```

---

*文档结束*
