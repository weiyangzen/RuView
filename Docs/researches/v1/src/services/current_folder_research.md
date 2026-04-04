# v1/src/services 目录深度研究报告

**研究范围**: `v1/src/services` 目录下的所有服务模块  
**研究执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05  
**代码版本**: WiFi-DensePose v1  

---

## 1. 场景与职责

### 1.1 整体定位

`v1/src/services` 目录是 WiFi-DensePose 系统的**核心服务层**，负责封装业务逻辑、协调硬件交互、管理数据流和提供系统监控能力。该层位于 API 层 (`v1/src/api`) 和核心处理层 (`v1/src/core`) 之间，是系统的"业务逻辑中枢"。

### 1.2 服务职责划分

| 服务 | 文件 | 核心职责 |
|------|------|----------|
| **ServiceOrchestrator** | `orchestrator.py` | 服务生命周期管理、统一初始化/启动/关闭、服务间协调 |
| **HealthCheckService** | `health_check.py` | 系统健康状态监控、多服务健康检查聚合 |
| **MetricsService** | `metrics.py` | 指标收集与统计、系统性能监控 |
| **PoseService** | `pose_service.py` | 姿态估计核心业务逻辑、CSI数据处理、模型推理协调 |
| **StreamService** | `stream_service.py` | WebSocket 实时数据流管理、客户端连接管理 |
| **HardwareService** | `hardware_service.py` | WiFi 路由器硬件接口管理、CSI 数据采集 |

### 1.3 运行场景

1. **系统启动场景**: Orchestrator 按依赖顺序初始化所有服务
2. **实时处理场景**: HardwareService 采集 CSI → PoseService 处理 → StreamService 广播
3. **监控告警场景**: HealthCheckService 定期检查 → MetricsService 收集指标 → 异常上报
4. **WebSocket 流场景**: StreamService 管理连接 → PoseStreamHandler 推送姿态数据

---

## 2. 功能点目的

### 2.1 ServiceOrchestrator (服务编排器)

**目的**: 提供统一的服务生命周期管理，解决服务间依赖初始化顺序问题。

**核心功能**:
- **初始化管理** (`initialize`): 按依赖顺序初始化核心服务 → 应用服务 → WebSocket 处理器
- **启动管理** (`start`): 启动后台任务（健康检查循环、指标收集循环、实时流）
- **优雅关闭** (`shutdown`): 逆序关闭服务，确保资源释放
- **服务重启** (`restart_service`): 支持单个服务热重启
- **状态聚合** (`get_service_status`): 统一查询所有服务状态

### 2.2 HealthCheckService (健康检查服务)

**目的**: 提供系统可观测性，及时发现服务异常。

**核心功能**:
- **多维度健康检查**: API、Database、Redis、Hardware、Pose、Stream 六大组件
- **健康状态分级**: HEALTHY / DEGRADED / UNHEALTHY / UNKNOWN
- **并发检查执行**: 使用 `asyncio.gather` 并行执行多个检查
- **历史记录维护**: 保留最近 10 次检查结果用于趋势分析
- **整体状态聚合**: 根据各服务状态计算系统整体健康度

### 2.3 MetricsService (指标服务)

**目的**: 收集系统和应用级指标，支持性能分析和容量规划。

**核心功能**:
- **系统指标采集**: CPU、内存、磁盘、网络 I/O (基于 `psutil`)
- **应用指标追踪**: HTTP 请求数、WebSocket 连接数、姿态检测次数
- **指标类型支持**: Counter、Gauge、Histogram 三种类型
- **时间序列存储**: 使用 `deque(maxlen=1000)` 实现滚动窗口存储
- **装饰器计时**: `@time_function` 支持自动函数执行时间统计

### 2.4 PoseService (姿态估计服务)

**目的**: 核心业务服务，将 CSI 数据转换为人体姿态估计结果。

**核心功能**:
- **CSI 数据处理**: 调用 CSIProcessor 进行预处理、特征提取
- **相位数据清洗**: 通过 PhaseSanitizer 进行相位解缠绕、去噪
- **模态转换**: 使用 ModalityTranslationNetwork 将 CSI 特征转为视觉特征
- **姿态估计**: 通过 DensePoseHead 模型推理人体姿态
- **结果后处理**: 置信度过滤、人数限制、活动分类
- **Mock 数据支持**: 开发模式下支持模拟姿态数据生成

### 2.5 StreamService (流服务)

**目的**: 管理 WebSocket 实时数据流，支持多客户端并发订阅。

**核心功能**:
- **连接管理**: 客户端连接建立/断开、元数据维护
- **数据广播**: 姿态数据、CSI 数据、系统状态广播
- **缓冲区管理**: 使用 `deque` 实现姿态/CSI 数据滑动窗口
- **心跳维护**: 后台循环发送心跳保持连接
- **初始数据推送**: 新连接自动推送最近历史数据

### 2.6 HardwareService (硬件服务)

**目的**: 抽象 WiFi 路由器硬件接口，提供统一的 CSI 数据采集能力。

**核心功能**:
- **路由器连接管理**: SSH 连接建立、断线重连
- **CSI 数据采集**: 从多个路由器并发收集 CSI 数据
- **数据缓冲**: 最近 1000 条样本的环形缓冲区
- **采样率统计**: 基于时间戳计算实际采样率
- **Mock 模式**: 支持无硬件环境下的开发测试

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 服务启动流程

```
ServiceOrchestrator.start()
├── 1. 初始化核心服务
│   ├── HealthCheckService.initialize()
│   └── MetricsService.initialize()
├── 2. 初始化应用服务
│   ├── HardwareService.initialize()
│   │   └── _initialize_routers()  # 建立路由器连接
│   ├── PoseService.initialize()
│   │   ├── CSIProcessor 初始化
│   │   ├── PhaseSanitizer 初始化
│   │   └── DensePose 模型加载 (非 mock 模式)
│   └── StreamService.initialize()
├── 3. 初始化 PoseStreamHandler
│   └── 绑定 connection_manager + pose_service + stream_service
├── 4. 启动后台任务
│   ├── _health_check_loop()  # 定期健康检查
│   ├── _metrics_collection_loop()  # 定期指标收集
│   └── pose_stream_handler.start_streaming()  # 实时流推送
└── 5. 注册服务到 _services 字典
```

**代码路径**: `v1/src/services/orchestrator.py:109-131`

#### 3.1.2 CSI 数据处理流程

```
PoseService.process_csi_data(csi_data, metadata)
├── 1. CSI 数据预处理 (_process_csi)
│   ├── 构建 CSIData 对象 (amplitude, phase, metadata)
│   ├── csi_processor.process_csi_data()  # 降噪、加窗、归一化
│   ├── csi_processor.add_to_history()  # 加入历史缓存
│   └── phase_sanitizer.sanitize()  # 相位清洗
├── 2. 姿态估计 (_estimate_poses)
│   ├── Mock 模式: 调用 mock_pose_generator
│   └── 生产模式:
│       ├── modality_translator(csi_tensor)  # CSI → 视觉特征
│       ├── densepose_model(visual_features)  # 模型推理
│       └── _parse_pose_outputs()  # 解析输出
├── 3. 后处理
│   ├── 置信度过滤 (pose_confidence_threshold)
│   ├── 人数限制 (pose_max_persons)
│   └── 活动分类 (_classify_activity)
└── 4. 统计更新 (_update_stats)
```

**代码路径**: `v1/src/services/pose_service.py:151-181`

#### 3.1.3 WebSocket 数据流流程

```
PoseStreamHandler._stream_loop()
├── 1. 获取当前姿态数据
│   └── pose_service.get_current_pose_data()
│       └── estimate_poses()  # 触发姿态估计
├── 2. 数据处理与广播
│   └── _process_and_broadcast_pose_data()
│       ├── 按 zone_id 分组
│       ├── 构建 PoseStreamData 对象
│       ├── 置信度过滤
│       └── _broadcast_pose_data()
│           └── connection_manager.broadcast()  # 多播到订阅客户端
├── 3. 流控
│   └── asyncio.sleep(1.0 / fps)  # 按配置 FPS 控制速率
└── 4. 异常处理
    └── 错误时暂停 1 秒继续
```

**代码路径**: `v1/src/services/stream_service.py:243-262`, `v1/src/api/websocket/pose_stream.py:80-109`

#### 3.1.4 健康检查流程

```
HealthCheckService.perform_health_checks()
├── 1. 并发执行检查
│   └── asyncio.gather(
│       _check_api_health(),      # API 运行状态
│       _check_database_health(), # 数据库连接池
│       _check_redis_health(),    # Redis 连通性
│       _check_hardware_health(), # HardwareService 状态
│       _check_pose_health(),     # PoseService 状态
│       _check_stream_health()    # StreamService 状态
│   )
├── 2. 结果处理
│   ├── 异常转换为 UNHEALTHY 状态
│   └── _update_service_health()  # 更新服务健康记录
└── 3. 状态维护
    └── 保留最近 10 次检查历史
```

**代码路径**: `v1/src/services/health_check.py:92-130`

### 3.2 数据结构

#### 3.2.1 服务状态数据结构

```python
# HealthCheckService - 健康检查结果
@dataclass
class HealthCheck:
    name: str                    # 检查项名称
    status: HealthStatus         # 状态枚举
    message: str                 # 状态描述
    timestamp: datetime          # 检查时间
    duration_ms: float           # 检查耗时
    details: Dict[str, Any]      # 扩展信息

@dataclass
class ServiceHealth:
    name: str
    status: HealthStatus
    last_check: Optional[datetime]
    checks: List[HealthCheck]    # 历史检查记录
    uptime: float
    error_count: int
    last_error: Optional[str]
```

#### 3.2.2 指标数据结构

```python
# MetricsService - 指标点
@dataclass
class MetricPoint:
    timestamp: datetime
    value: float
    labels: Dict[str, str]       # 标签用于维度筛选

@dataclass
class MetricSeries:
    name: str
    description: str
    unit: str
    points: deque(maxlen=1000)   # 滚动窗口存储
```

#### 3.2.3 CSI 样本数据结构

```python
# HardwareService - CSI 样本
sample = {
    "router_id": str,
    "timestamp": str (ISO format),
    "data": np.ndarray,          # CSI 原始数据
    "metadata": {
        "router_id": str,
        "timestamp": str,
        "sample_rate": float,
        "data_shape": tuple
    }
}
```

#### 3.2.4 姿态估计结果结构

```python
# PoseService - 姿态检测结果
pose = {
    "person_id": int,
    "confidence": float,         # 0.0 - 1.0
    "keypoints": [               # 17 个关键点 (COCO 格式)
        {"name": str, "x": float, "y": float, "confidence": float}
    ],
    "bounding_box": {"x": float, "y": float, "width": float, "height": float},
    "activity": str,             # walking/standing/sitting/lying/unknown
    "timestamp": str (ISO format)
}
```

### 3.3 协议与接口

#### 3.3.1 服务间依赖协议

| 调用方 | 被调用方 | 依赖方式 | 说明 |
|--------|----------|----------|------|
| Orchestrator | HealthCheckService | 直接实例化 | 核心服务，必须存在 |
| Orchestrator | MetricsService | 直接实例化 | 核心服务，必须存在 |
| Orchestrator | HardwareService | 依赖注入 (get_hardware_service) | 通过 dependencies.py 获取单例 |
| Orchestrator | PoseService | 依赖注入 (get_pose_service) | 通过 dependencies.py 获取单例 |
| Orchestrator | StreamService | 依赖注入 (get_stream_service) | 通过 dependencies.py 获取单例 |
| HealthCheckService | 各服务 | 运行时查找 | 通过 src.api.dependencies 获取服务实例 |
| PoseStreamHandler | PoseService/StreamService | 构造函数注入 | 初始化时传入 |

#### 3.3.2 WebSocket 消息协议

```python
# 客户端 → 服务器
{
    "type": "ping" | "update_config" | "get_status",
    "config": {...}  # update_config 时提供
}

# 服务器 → 客户端
{
    "type": "pose_data" | "csi_update" | "system_status" | "heartbeat" | "pong",
    "timestamp": "2026-04-05T05:23:18.322978",
    "zone_id": "zone_1",
    "data": {...}
}
```

#### 3.3.3 配置协议

各服务统一通过 `Settings` 和 `DomainConfig` 获取配置：

```python
# Settings (Pydantic BaseSettings) - 应用级配置
settings.mock_hardware           # 是否模拟硬件
settings.mock_pose_data          # 是否模拟姿态数据
settings.csi_buffer_size         # CSI 缓冲区大小
settings.hardware_polling_interval  # 硬件轮询间隔
settings.pose_confidence_threshold  # 姿态置信度阈值
settings.stream_fps              # 流帧率
settings.health_check_interval   # 健康检查间隔

# DomainConfig - 领域配置
domain_config.get_all_routers()  # 获取所有路由器配置
domain_config.get_zones_for_router(router_id)  # 路由器关联的区域
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心服务文件

| 文件 | 行数 | 核心类 | 关键方法 |
|------|------|--------|----------|
| `orchestrator.py` | 395 | `ServiceOrchestrator` | `initialize()`, `start()`, `shutdown()`, `_health_check_loop()`, `_metrics_collection_loop()` |
| `health_check.py` | 465 | `HealthCheckService` | `perform_health_checks()`, `_check_*_health()`, `get_overall_health()` |
| `metrics.py` | 431 | `MetricsService` | `collect_metrics()`, `increment_counter()`, `set_gauge()`, `time_function()` |
| `pose_service.py` | 856 | `PoseService` | `process_csi_data()`, `_estimate_poses()`, `estimate_poses()`, `get_current_pose_data()` |
| `stream_service.py` | 397 | `StreamService` | `broadcast_pose_data()`, `broadcast_csi_data()`, `_streaming_loop()` |
| `hardware_service.py` | 482 | `HardwareService` | `_data_collection_loop()`, `_collect_data_from_routers()`, `get_recent_data()` |
| `__init__.py` | 19 | - | 统一导出服务类 |

### 4.2 依赖文件

| 文件 | 作用 |
|------|------|
| `v1/src/config/settings.py` | Settings 配置类定义，包含所有服务配置项 |
| `v1/src/config/domains.py` | DomainConfig 领域配置，管理 Zone/Router/Model 配置 |
| `v1/src/api/dependencies.py` | 服务单例工厂函数 (`get_*_service`) |
| `v1/src/core/router_interface.py` | RouterInterface 硬件接口抽象 |
| `v1/src/core/csi_processor.py` | CSIProcessor CSI 数据处理核心 |
| `v1/src/core/phase_sanitizer.py` | PhaseSanitizer 相位数据清洗 |
| `v1/src/api/websocket/connection_manager.py` | ConnectionManager WebSocket 连接管理 |
| `v1/src/api/websocket/pose_stream.py` | PoseStreamHandler 姿态流处理器 |

### 4.3 调用方文件

| 文件 | 调用服务 | 调用方式 |
|------|----------|----------|
| `v1/src/app.py` | ServiceOrchestrator | 构造函数注入，存储于 app.state |
| `v1/src/api/routers/pose.py` | PoseService, HardwareService | FastAPI Depends 依赖注入 |
| `v1/src/api/routers/stream.py` | StreamService, PoseService | FastAPI Depends 依赖注入 |
| `v1/src/api/routers/health.py` | HealthCheckService | FastAPI Depends 依赖注入 |
| `v1/src/api/websocket/pose_stream.py` | PoseService, StreamService | 构造函数注入 |

### 4.4 测试文件

| 文件 | 测试范围 |
|------|----------|
| `v1/tests/integration/test_full_system_integration.py` | 完整系统启动/关闭流程 |
| `v1/tests/integration/test_pose_pipeline.py` | 姿态估计管道测试 |
| `v1/tests/integration/test_streaming_pipeline.py` | 流服务管道测试 |
| `v1/tests/integration/test_hardware_integration.py` | 硬件服务集成测试 |
| `v1/tests/unit/test_csi_processor.py` | CSI 处理单元测试 |
| `v1/tests/unit/test_phase_sanitizer.py` | 相位清洗单元测试 |
| `v1/tests/unit/test_router_interface.py` | 路由器接口单元测试 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 用途 | 使用服务 |
|------|------|----------|
| `numpy` | CSI 数据数组操作 | HardwareService, PoseService |
| `torch` | 神经网络推理 | PoseService |
| `scipy` | 信号处理 (滤波、FFT) | CSIProcessor (core), PhaseSanitizer (core) |
| `psutil` | 系统指标采集 | MetricsService |
| `fastapi` | WebSocket 类、HTTP 异常 | StreamService, 所有服务 |
| `pydantic` | 配置验证、数据模型 | 所有服务 |
| `redis.asyncio` | Redis 健康检查 | HealthCheckService |

### 5.2 内部模块依赖图

```
services/
├── orchestrator
│   ├── depends: health_check, metrics, hardware_service, pose_service, stream_service
│   ├── depends: src.api.dependencies (get_*_service)
│   └── depends: src.api.websocket.connection_manager
│   └── depends: src.api.websocket.pose_stream.PoseStreamHandler
├── health_check
│   ├── depends: src.config.settings
│   └── depends: src.api.dependencies (get_hardware_service, get_pose_service, get_stream_service)
│   └── depends: src.database.connection (lazy import)
├── metrics
│   ├── depends: src.config.settings
│   └── depends: psutil
│   └── depends: src.api.websocket.connection_manager (lazy import)
├── pose_service
│   ├── depends: src.config.settings, src.config.domains
│   ├── depends: src.core.csi_processor.CSIProcessor
│   ├── depends: src.core.phase_sanitizer.PhaseSanitizer
│   ├── depends: src.models.densepose_head.DensePoseHead
│   ├── depends: src.models.modality_translation.ModalityTranslationNetwork
│   └── depends: src.testing.mock_pose_generator (mock 模式)
├── stream_service
│   ├── depends: src.config.settings, src.config.domains
│   └── depends: fastapi.WebSocket
│   └── depends: numpy (CSI 数据转换)
└── hardware_service
    ├── depends: src.config.settings, src.config.domains
    ├── depends: src.core.router_interface.RouterInterface
    └── depends: numpy (CSI 数据处理)
```

### 5.3 配置依赖

```yaml
# 关键配置项及其影响
mock_hardware:              # HardwareService 行为 (true=模拟数据)
mock_pose_data:             # PoseService 行为 (true=模拟姿态)
csi_buffer_size:            # HardwareService 缓冲区大小
hardware_polling_interval:  # HardwareService 采集频率
pose_confidence_threshold:  # PoseService 过滤阈值
pose_max_persons:           # PoseService 最大检测人数
stream_fps:                 # StreamService/PoseStreamHandler 推送频率
stream_buffer_size:         # StreamService 缓冲区大小
websocket_ping_interval:    # StreamService 心跳间隔
health_check_interval:      # Orchestrator 健康检查频率
metrics_enabled:            # Orchestrator 是否启动指标收集
enable_real_time_processing: # Orchestrator 是否启动实时流
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 循环依赖风险

**风险描述**: HealthCheckService 通过 `src.api.dependencies` 获取其他服务实例，如果依赖注入机制本身出现问题，可能导致循环导入。

**代码位置**: `v1/src/services/health_check.py:247-249`
```python
from src.api.dependencies import get_hardware_service
hardware_service = get_hardware_service()
```

**缓解措施**: 使用延迟导入 (lazy import) 避免模块加载时循环依赖。

#### 6.1.2 内存泄漏风险

**风险描述**: MetricsService 使用 `deque(maxlen=1000)` 存储指标点，但如果指标名称动态生成且数量巨大，可能导致内存无限增长。

**代码位置**: `v1/src/services/metrics.py:80-83`
```python
self._metrics: Dict[str, MetricSeries] = {}
self._counters: Dict[str, float] = defaultdict(float)
self._gauges: Dict[str, float] = {}
self._histograms: Dict[str, List[float]] = defaultdict(list)
```

**缓解措施**: 限制动态指标名称生成，定期清理不活跃的指标系列。

#### 6.1.3 WebSocket 连接数无上限风险

**风险描述**: StreamService 未对同时连接的 WebSocket 客户端数量设置硬性上限，可能导致资源耗尽。

**代码位置**: `v1/src/services/stream_service.py:31-32`
```python
self.connections: Set[WebSocket] = set()
self.connection_metadata: Dict[WebSocket, Dict[str, Any]] = {}
```

**缓解措施**: 添加 `max_connections` 配置项，在 `add_connection` 时进行限制。

#### 6.1.4 硬件采集异常未隔离风险

**风险描述**: HardwareService 的数据采集循环中，单个路由器异常可能影响整体采集流程。

**代码位置**: `v1/src/services/hardware_service.py:198-219`
```python
async def _collect_data_from_routers(self):
    for router_id, interface in self.router_interfaces.items():
        try:
            csi_data = await interface.get_csi_data()
            # ...
        except Exception as e:
            self.logger.error(f"Error collecting data from router {router_id}: {e}")
            # 异常被捕获但继续执行，可能导致频繁错误日志
```

**缓解措施**: 添加指数退避重试机制，对连续失败的路由器临时跳过。

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| CSI 数据为空 | 返回空列表 | 调用方需处理空结果 |
| WebSocket 客户端突然断开 | 异常被捕获，连接移除 | 短暂时间内可能尝试向已关闭连接发送数据 |
| 模型推理超时 | 未设置超时机制 | 可能导致请求堆积 |
| 健康检查全部失败 | 返回 UNHEALTHY 状态 | 无自动恢复机制 |
| 缓冲区满 (deque maxlen) | 自动丢弃最旧数据 | 历史数据丢失 |
| 路由器全部离线 | HardwareService 状态 unhealthy | PoseService 无法获取实时数据 |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **引入服务注册与发现机制**
   - 当前 Orchestrator 手动管理服务实例，建议引入依赖注入容器（如 `dependency-injector` 库）
   - 支持服务动态注册/注销，便于扩展

2. **添加熔断器模式**
   - 对 HardwareService 的路由器调用添加熔断器，防止故障扩散
   - 对 PoseService 的模型推理添加熔断器，避免推理服务拖垮整体

3. **引入消息队列解耦**
   - CSI 数据流: HardwareService → MessageQueue → PoseService
   - 姿态数据流: PoseService → MessageQueue → StreamService
   - 提高系统吞吐量和容错能力

#### 6.3.2 性能层面

1. **CSI 数据批量处理**
   - 当前 HardwareService 逐条采集 CSI 数据，建议支持批量采集和批量处理
   - 减少 Python GIL 切换开销

2. **模型推理优化**
   - PoseService 当前未使用 GPU 批处理，建议添加推理队列和批处理机制
   - 使用 `torch.jit.script` 或 ONNX 加速推理

3. **WebSocket 连接池优化**
   - 当前使用 Python Set 存储连接，高并发场景下建议优化为分区存储
   - 添加连接分片机制，支持水平扩展

#### 6.3.3 可观测性层面

1. **添加分布式追踪**
   - 引入 OpenTelemetry，追踪 CSI 数据从采集到推送的全链路
   - 便于定位性能瓶颈

2. **完善指标维度**
   - 当前 MetricsService 仅支持基础标签，建议支持多维度标签（zone_id, router_id 等）
   - 导出 Prometheus 格式指标

3. **健康检查增强**
   - 添加依赖健康传播机制（如 Redis 故障导致 Cache 服务降级）
   - 支持健康检查缓存，避免频繁检查造成负载

#### 6.3.4 代码层面

1. **统一异常处理**
   - 当前各服务异常处理方式不一致，建议定义服务层异常基类
   - 添加异常转换层，将内部异常转换为 API 友好错误

2. **配置热更新**
   - 当前配置仅在启动时加载，建议支持运行时配置刷新
   - 使用 `watchdog` 监听配置文件变化

3. **类型注解完善**
   - 部分方法缺少返回类型注解（如 `PoseService._generate_mock_poses`）
   - 添加 `mypy` 静态类型检查到 CI 流程

---

## 7. 附录

### 7.1 关键配置示例

```python
# 生产环境推荐配置
Settings(
    mock_hardware=False,
    mock_pose_data=False,
    csi_buffer_size=5000,
    hardware_polling_interval=0.05,  # 20Hz
    pose_confidence_threshold=0.7,
    pose_max_persons=5,
    stream_fps=30,
    stream_buffer_size=200,
    health_check_interval=30,
    metrics_enabled=True,
    enable_real_time_processing=True,
)
```

### 7.2 服务启动顺序

```
1. HealthCheckService (核心)
2. MetricsService (核心)
3. HardwareService (应用 - 依赖配置)
4. PoseService (应用 - 依赖 HardwareService)
5. StreamService (应用)
6. PoseStreamHandler (WebSocket - 依赖 PoseService + StreamService)
7. ConnectionManager (全局)
```

### 7.3 文件变更历史追踪

| 文件 | 最后修改 | 修改内容 |
|------|----------|----------|
| `pose_service.py` | 近期 | 添加 Mock 数据隔离，禁止生产环境随机数据 |
| `hardware_service.py` | 近期 | 添加 Mock 模式支持 |
| `orchestrator.py` | 近期 | 添加 PoseStreamHandler 初始化 |

---

*报告结束*
