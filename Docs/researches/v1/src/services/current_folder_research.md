# WiFi-DensePose v1/src/services 深度研究文档

> 研究范围：`v1/src/services/` 目录下的所有服务模块
> 研究执行器：kimi (k2p5)
> 生成时间：2026-04-05

---

## 1. 场景与职责

### 1.1 整体架构定位

`v1/src/services/` 是 WiFi-DensePose 系统的**核心业务服务层**，位于 API 层 (`v1/src/api/`) 和数据处理层 (`v1/src/core/`) 之间。该层负责协调硬件数据采集、姿态估计处理、实时流推送和系统健康监控等核心业务逻辑。

```
┌─────────────────────────────────────────────────────────────┐
│                     API Layer (FastAPI)                     │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Services   │  │ Dependencies │  │ WebSocket Handlers│  │
│  │   (本目录)    │  │              │  │                  │  │
│  └──────┬───────┘  └──────────────┘  └──────────────────┘  │
├─────────┼───────────────────────────────────────────────────┤
│         ▼                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Core Processing Layer                   │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────────────┐    │   │
│  │  │CSI Proc. │ │Phase San.│ │ Router Interface │    │   │
│  │  └──────────┘ └──────────┘ └──────────────────┘    │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│                    Hardware Layer                           │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 各服务职责

| 服务 | 文件 | 核心职责 | 生命周期 |
|------|------|----------|----------|
| **ServiceOrchestrator** | `orchestrator.py` | 全局服务编排、生命周期管理、依赖协调 | 应用启动到关闭 |
| **HardwareService** | `hardware_service.py` | WiFi 路由器 CSI 数据采集、硬件健康监控 | 异步后台任务 |
| **PoseService** | `pose_service.py` | CSI 数据处理、姿态估计、模型推理 | 请求级/流式 |
| **StreamService** | `stream_service.py` | WebSocket 实时流推送、连接管理 | 长连接维持 |
| **HealthCheckService** | `health_check.py` | 全系统健康检查、状态聚合 | 定时轮询 |
| **MetricsService** | `metrics.py` | 指标收集、性能统计、时序数据 | 定时采样 |

---

## 2. 功能点目的

### 2.1 ServiceOrchestrator - 服务编排器

**目的**：提供统一的服务生命周期管理入口，解决多服务初始化顺序、依赖注入、优雅启停等问题。

**关键功能**：
- **初始化顺序控制**：Core Services → Application Services → Background Tasks
- **服务注册表**：维护 `Dict[str, Any]` 形式的服务实例映射
- **优雅关闭**：按依赖反向顺序关闭服务，取消后台任务
- **服务重启**：支持单个服务的热重启
- **上下文管理器**：提供 `asynccontextmanager` 用于测试和脚本

### 2.2 HardwareService - 硬件服务

**目的**：抽象底层 WiFi 路由器硬件，提供统一的 CSI (Channel State Information) 数据采集接口。

**关键功能**：
- **多路由器管理**：支持同时连接多个路由器 (`Dict[str, RouterInterface]`)
- **数据采集循环**：后台异步任务，按 `hardware_polling_interval` 轮询
- **健康监控**：每 30 秒检查路由器连接状态，自动重连
- **数据缓冲**：维护最近 1000 个样本的循环缓冲区
- **Mock 模式**：开发环境下使用模拟数据，无需真实硬件

### 2.3 PoseService - 姿态估计服务

**目的**：将 CSI 数据转换为人体姿态估计结果，是系统的核心 AI 推理层。

**关键功能**：
- **CSI 预处理**：调用 `CSIProcessor` 进行噪声去除、特征提取
- **相位处理**：通过 `PhaseSanitizer` 解卷、去噪、平滑相位数据
- **模态转换**：使用 `ModalityTranslationNetwork` 将 CSI 特征映射到视觉特征空间
- **姿态估计**：通过 `DensePoseHead` 进行人体部位分割和关键点检测
- **Mock 数据隔离**：所有模拟数据生成委托给 `src.testing` 模块，生产代码永不生成随机数据

### 2.4 StreamService - 流服务

**目的**：为客户端提供实时数据流推送能力，支持 WebSocket 长连接。

**关键功能**：
- **连接管理**：维护活跃 WebSocket 连接集合
- **数据广播**：支持 Pose 数据、CSI 数据、系统状态的多播
- **缓冲区管理**：Pose/CSI 双缓冲区，支持新连接历史数据回放
- **心跳机制**：定期发送心跳检测连接活性
- **自动清理**：检测断连客户端并清理资源

### 2.5 HealthCheckService - 健康检查服务

**目的**：提供全系统健康状态监控，支持服务发现、负载均衡、故障告警。

**关键功能**：
- **多维度检查**：API、Database、Redis、Hardware、Pose、Stream 六大组件
- **状态分级**：HEALTHY / DEGRADED / UNHEALTHY / UNKNOWN 四级状态
- **并发执行**：使用 `asyncio.gather` 并行执行所有检查
- **历史追踪**：保留最近 10 次检查结果
- **整体状态聚合**：根据各组件状态计算系统整体健康度

### 2.6 MetricsService - 指标服务

**目的**：收集系统和应用级性能指标，支持监控和告警。

**关键功能**：
- **系统指标**：CPU、内存、磁盘、网络 IO (通过 `psutil`)
- **应用指标**：请求数、处理时间、活跃连接数、姿态检测数
- **指标类型**：Counter、Gauge、Histogram 三类指标支持
- **时序存储**：使用 `deque(maxlen=1000)` 限制内存占用
- **百分位统计**：自动计算 P50/P90/P95/P99 延迟百分位

---

## 3. 具体技术实现

### 3.1 关键数据结构与协议

#### 3.1.1 服务状态枚举

```python
# health_check.py
class HealthStatus(Enum):
    HEALTHY = "healthy"      # 完全健康
    DEGRADED = "degraded"    # 降级运行（部分功能受限）
    UNHEALTHY = "unhealthy"  # 不健康（服务不可用）
    UNKNOWN = "unknown"      # 状态未知（未初始化或检查失败）
```

#### 3.1.2 健康检查结果

```python
# health_check.py
@dataclass
class HealthCheck:
    name: str                # 检查项名称
    status: HealthStatus     # 健康状态
    message: str             # 状态描述
    timestamp: datetime      # 检查时间
    duration_ms: float       # 检查耗时
    details: Dict[str, Any]  # 详细数据
```

#### 3.1.3 指标数据点

```python
# metrics.py
@dataclass
class MetricPoint:
    timestamp: datetime
    value: float
    labels: Dict[str, str]   # 支持标签维度（如 zone_id=zone_1）

@dataclass
class MetricSeries:
    name: str
    description: str
    unit: str
    points: deque            # 循环缓冲区， maxlen=1000
```

#### 3.1.4 CSI 数据样本

```python
# hardware_service.py (内部使用)
Sample = {
    "router_id": str,
    "timestamp": str,        # ISO 格式
    "data": np.ndarray,      # CSI 原始数据
    "metadata": Dict         # 采样率、数据形状等
}
```

### 3.2 关键流程

#### 3.2.1 服务启动流程

```
ServiceOrchestrator.start()
├── initialize() [若未初始化]
│   ├── health_service.initialize()
│   ├── metrics_service.initialize()
│   └── _initialize_application_services()
│       ├── hardware_service.initialize()
│       │   └── _initialize_routers() [SSH 连接路由器]
│       ├── pose_service.initialize()
│       │   ├── CSIProcessor 初始化
│       │   ├── PhaseSanitizer 初始化
│       │   └── _initialize_models() [PyTorch 模型加载]
│       └── stream_service.initialize()
├── start()
│   ├── health_service.start()
│   ├── metrics_service.start()
│   ├── _start_application_services()
│   └── _start_background_tasks()
│       ├── _health_check_loop() [每 30s]
│       ├── _metrics_collection_loop() [每 60s]
│       └── pose_stream_handler.start_streaming() [若启用]
```

#### 3.2.2 CSI 数据采集流程

```
HardwareService._data_collection_loop()
├── 按 hardware_polling_interval 周期触发
├── _collect_data_from_routers()
│   └── 遍历所有 RouterInterface
│       ├── interface.get_csi_data()
│       │   ├── Mock 模式: MockCSIGenerator.generate()
│       │   └── 真实模式: _collect_real_csi_data() [抛出 RuntimeError]
│       └── _process_collected_data()
│           ├── 创建样本元数据
│           ├── 添加到 recent_samples 缓冲区
│           └── 触发数据可用事件（预留）
└── 计算并更新 average_sample_rate
```

#### 3.2.3 姿态估计处理流程

```
PoseService.process_csi_data(csi_data, metadata)
├── _process_csi(csi_data, metadata)
│   ├── 创建 CSIData 对象
│   ├── csi_processor.process_csi_data()
│   │   ├── preprocess_csi_data() [噪声去除、加窗、归一化]
│   │   ├── extract_features() [幅度/相位/相关/多普勒特征]
│   │   └── detect_human_presence() [人体检测]
│   ├── csi_processor.add_to_history()
│   └── phase_sanitizer.sanitize() [相位解卷/去噪/平滑]
├── _estimate_poses(processed_csi, metadata)
│   ├── Mock 模式: generate_mock_poses()
│   └── 真实模式:
│       ├── modality_translator(csi_tensor) [CSI → 视觉特征]
│       ├── densepose_model(visual_features) [姿态估计]
│       └── _parse_pose_outputs() [解析关键点/边界框/活动]
└── _update_stats() [更新处理统计]
```

#### 3.2.4 WebSocket 流推送流程

```
PoseStreamHandler._stream_loop()
├── 按 stream_config["fps"] 周期触发 (默认 30 FPS)
├── pose_service.get_current_pose_data()
│   └── estimate_poses() [获取当前姿态数据]
├── _process_and_broadcast_pose_data()
│   ├── 按 zone_id 分组数据
│   ├── 过滤低置信度数据
│   └── _broadcast_pose_data()
│       └── connection_manager.broadcast()
│           ├── _get_matching_clients() [按 stream_type/zone 过滤]
│           └── 遍历发送 send_to_client()
└── 异常处理：错误后 1s 延迟继续
```

#### 3.2.5 健康检查执行流程

```
HealthCheckService.perform_health_checks()
├── 并发执行 6 项检查 (asyncio.gather)
│   ├── _check_api_health() [API 运行状态]
│   ├── _check_database_health() [DB 连接池状态]
│   ├── _check_redis_health() [Redis 连通性]
│   ├── _check_hardware_health() [HardwareService 状态]
│   ├── _check_pose_health() [PoseService 状态]
│   └── _check_stream_health() [StreamService 状态]
├── _update_service_health() [更新各服务状态]
└── 返回 Dict[str, HealthCheck]
```

### 3.3 关键配置参数

#### 3.3.1 HardwareService 配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `mock_hardware` | False | 是否使用模拟硬件 |
| `hardware_polling_interval` | 0.1s | CSI 数据采集间隔 |
| `csi_buffer_size` | 1000 | 样本缓冲区大小 |
| `wifi_interface` | "wlan0" | WiFi 接口名 |

#### 3.3.2 PoseService 配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `mock_pose_data` | False | 是否使用模拟姿态数据 |
| `pose_confidence_threshold` | 0.5 | 最小置信度阈值 |
| `pose_max_persons` | 10 | 每帧最大检测人数 |
| `pose_processing_batch_size` | 32 | 批处理大小 |
| `csi_buffer_size` | 1000 | CSI 缓冲区大小 |
| `csi_sampling_rate` | 1000 Hz | CSI 采样率 |
| `csi_window_size` | 512 | 处理窗口大小 |
| `csi_overlap` | 0.5 | 窗口重叠率 |

#### 3.3.3 StreamService 配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `stream_fps` | 30 | 流推送帧率 |
| `stream_buffer_size` | 100 | 流缓冲区大小 |
| `websocket_ping_interval` | 60s | WebSocket 心跳间隔 |
| `websocket_timeout` | 300s | WebSocket 超时时间 |
| `enable_real_time_processing` | True | 是否启用实时处理 |

#### 3.3.4 健康检查与监控配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `health_check_interval` | 30s | 健康检查间隔 |
| `metrics_enabled` | True | 是否启用指标收集 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心服务文件

```
v1/src/services/
├── __init__.py              # 服务导出
├── orchestrator.py          # 服务编排器 (395 行)
├── hardware_service.py      # 硬件服务 (482 行)
├── pose_service.py          # 姿态估计服务 (856 行)
├── stream_service.py        # 流服务 (397 行)
├── health_check.py          # 健康检查服务 (465 行)
└── metrics.py               # 指标服务 (431 行)
```

### 4.2 依赖的核心模块

```
v1/src/core/
├── router_interface.py      # 路由器接口 (294 行)
│   └── RouterInterface      # SSH 连接、CSI 采集
├── csi_processor.py         # CSI 处理器 (467 行)
│   ├── CSIProcessor         # 主处理器
│   ├── CSIFeatures          # 特征数据结构
│   └── HumanDetectionResult # 检测结果结构
└── phase_sanitizer.py       # 相位处理器 (347 行)
    └── PhaseSanitizer       # 相位解卷/去噪/平滑

v1/src/models/
├── densepose_head.py        # DensePose 模型 (279 行)
│   └── DensePoseHead        # 人体部位分割 + UV 坐标回归
└── modality_translation.py  # 模态转换网络 (301 行)
    └── ModalityTranslationNetwork  # CSI → 视觉特征

v1/src/api/websocket/
├── connection_manager.py    # WebSocket 连接管理 (461 行)
│   ├── WebSocketConnection  # 单个连接封装
│   └── ConnectionManager    # 全局连接管理
└── pose_stream.py           # 姿态流处理器 (384 行)
    └── PoseStreamHandler    # 流式姿态数据推送

v1/src/config/
├── settings.py              # 应用配置 (437 行)
│   └── Settings             # Pydantic 配置类
└── domains.py               # 领域配置 (481 行)
    ├── ZoneConfig           # 检测区域配置
    ├── RouterConfig         # 路由器配置
    └── DomainConfig         # 全局领域配置

v1/src/api/
└── dependencies.py          # 依赖注入 (467 行)
    ├── get_pose_service()   # 获取 PoseService 单例
    ├── get_stream_service() # 获取 StreamService 单例
    └── get_hardware_service() # 获取 HardwareService 单例
```

### 4.3 关键调用链

#### 4.3.1 API 请求处理链

```
API Endpoint (v1/src/api/)
    ↓
dependencies.get_pose_service() [LRU 缓存单例]
    ↓
PoseService.estimate_poses()
    ↓
process_csi_data() → _process_csi() → _estimate_poses()
    ↓
返回 API Response
```

#### 4.3.2 实时流推送链

```
orchestrator._start_background_tasks()
    ↓
pose_stream_handler.start_streaming()
    ↓
PoseStreamHandler._stream_loop()
    ↓
pose_service.get_current_pose_data()
    ↓
connection_manager.broadcast() → WebSocket clients
```

#### 4.3.3 硬件数据采集链

```
hardware_service.start()
    ↓
_data_collection_loop() [后台任务]
    ↓
_collect_data_from_routers()
    ↓
router_interface.get_csi_data() [每个路由器]
    ↓
_process_collected_data() → recent_samples 缓冲区
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 用途 | 最小版本 |
|------|------|----------|
| `fastapi` | WebSocket、HTTP 服务 | 0.100+ |
| `pydantic` / `pydantic-settings` | 配置验证、数据模型 | 2.0+ |
| `numpy` | 数值计算、CSI 数据处理 | 1.24+ |
| `torch` | PyTorch 模型推理 | 2.0+ |
| `scipy` | 信号处理、FFT、滤波器 | 1.10+ |
| `psutil` | 系统指标采集 | 5.9+ |
| `redis.asyncio` | Redis 连接（健康检查） | - |
| `asyncio` | 异步编程（标准库） | - |

### 5.2 内部模块依赖图

```
                    ┌─────────────────┐
                    │  orchestrator   │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ hardware_svc  │   │  pose_svc     │   │  stream_svc   │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│router_interface│  │csi_processor  │   │connection_mgr │
└───────────────┘   ├───────────────┤   └───────────────┘
                    │phase_sanitizer│
                    ├───────────────┤
                    │densepose_head │
                    │modality_trans │
                    └───────────────┘
```

### 5.3 数据流交互

```
┌──────────────┐    CSI Data    ┌──────────────┐
│   Hardware   │ ─────────────→ │     Pose     │
│   Service    │                │   Service    │
└──────────────┘                └──────┬───────┘
       │                               │
       │                               │ Pose Data
       │                               ▼
       │                        ┌──────────────┐
       │                        │    Stream    │
       │                        │   Service    │
       │                        └──────┬───────┘
       │                               │
       │                               │ WebSocket
       │                               ▼
       │                        ┌──────────────┐
       └──────────────────────→ │   Clients    │
            Status/Metrics       └──────────────┘
```

### 5.4 配置依赖

所有服务都依赖 `Settings` 和 `DomainConfig`：

```python
# 统一配置注入模式
class SomeService:
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        self.settings = settings
        self.domain_config = domain_config
```

配置来源：
- **环境变量**：`SECRET_KEY`, `DATABASE_URL`, `REDIS_URL` 等
- **.env 文件**：通过 `SettingsConfigDict(env_file=".env")` 加载
- **领域配置**：`DomainConfig` 包含 Zone、Router、Model 配置

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 生产环境未实现功能

| 风险点 | 位置 | 影响 | 缓解措施 |
|--------|------|------|----------|
| 真实 CSI 采集未实现 | `router_interface.py:161` | 生产环境无法获取真实数据 | 必须启用 `mock_hardware=True` |
| SSH 连接未实现 | `router_interface.py:81` | 无法连接真实路由器 | 当前仅模拟连接延迟 |
| JWT 认证未配置 | `dependencies.py:83` | 无法验证用户身份 | 开发环境禁用认证 |
| 历史数据持久化 | `pose_service.py:644` | 无法存储/查询历史数据 | Mock 模式返回模拟数据 |

#### 6.1.2 性能与资源风险

| 风险点 | 位置 | 说明 |
|--------|------|------|
| 内存泄漏风险 | `metrics.py:33` | `deque(maxlen=1000)` 限制，但 Histogram 无上限 |
| 缓冲区溢出 | `hardware_service.py:52` | `max_recent_samples=1000` 固定大小 |
| 连接数无限制 | `stream_service.py:31` | `Set[WebSocket]` 无最大连接数限制 |
| 模型内存占用 | `pose_service.py:111` | PyTorch 模型常驻内存，无动态卸载 |

#### 6.1.3 并发与线程安全

| 风险点 | 位置 | 说明 |
|--------|------|------|
| 统计非原子更新 | `hardware_service.py:209` | `stats["successful_samples"] += 1` 非原子操作 |
| 缓冲区并发访问 | `hardware_service.py:240` | `recent_samples.append()` 无锁保护 |
| 连接集合修改 | `stream_service.py:92` | `connections.add()` 在并发场景可能异常 |

### 6.2 边界条件

#### 6.2.1 配置边界

```python
# settings.py 中的验证器
pose_confidence_threshold: 0.0 ~ 1.0
stream_fps: 1 ~ 60
port: 1 ~ 65535
workers: >= 1
```

#### 6.2.2 数据处理边界

```python
# phase_sanitizer.py
min_filter_length = 18  # Butterworth 滤波器最小长度

# csi_processor.py
doppler_window = min(config.get('doppler_window', 64), max_history_size)
```

#### 6.2.3 网络边界

```python
# connection_manager.py
stale_threshold = timedelta(minutes=5)  # 连接超时判定

# stream_service.py
websocket_ping_interval = 60s  # 心跳间隔
websocket_timeout = 300s       # 连接超时
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现真实 CSI 采集**
   - 完成 `RouterInterface._collect_real_csi_data()` 方法
   - 支持 Atheros CSI Tool、Nexmon CSI 等固件
   - 添加 SSH 命令执行和结果解析

2. **添加并发控制**
   ```python
   # 建议：使用 asyncio.Lock 保护共享状态
   self._stats_lock = asyncio.Lock()
   self._buffer_lock = asyncio.Lock()
   ```

3. **实现 JWT 认证**
   - 配置 `JWT_SECRET_KEY` 和 `JWT_ALGORITHM`
   - 实现 `get_current_user()` 中的 token 验证逻辑

#### 6.3.2 中优先级

4. **添加连接数限制**
   ```python
   # stream_service.py
   max_connections: int = Field(default=100)
   ```

5. **实现历史数据持久化**
   - 集成 TimescaleDB 或 InfluxDB 存储时序数据
   - 实现 `pose_service.get_historical_data()` 真实查询

6. **添加资源监控告警**
   - 内存使用超过阈值告警
   - 连接数超过阈值告警
   - 错误率超过阈值告警

#### 6.3.3 低优先级

7. **优化模型加载**
   - 支持模型动态加载/卸载
   - 支持多模型版本管理

8. **添加分布式支持**
   - 服务状态共享（Redis）
   - 多实例负载均衡

9. **完善测试覆盖**
   - 当前测试文件：`v1/tests/` 目录下 33 个测试文件
   - 建议添加服务集成测试、性能测试

---

## 7. 附录

### 7.1 代码统计

| 文件 | 行数 | 类 | 方法 |
|------|------|-----|------|
| orchestrator.py | 395 | 1 | 20 |
| hardware_service.py | 482 | 1 | 22 |
| pose_service.py | 856 | 1 | 35 |
| stream_service.py | 397 | 1 | 21 |
| health_check.py | 465 | 4 | 18 |
| metrics.py | 431 | 3 | 25 |
| **总计** | **3026** | **11** | **141** |

### 7.2 测试覆盖

测试文件位置：`v1/tests/`

- 单元测试：`test_csi_processor.py`, `test_phase_sanitizer.py`, `test_router_interface.py`
- 集成测试：`test_pose_pipeline.py`, `test_streaming_pipeline.py`, `test_websocket_streaming.py`
- 性能测试：`test_inference_speed.py`, `test_api_throughput.py`

### 7.3 相关文档

- `CLAUDE.md` - 项目架构文档
- `example.env` - 环境变量示例
- `v1/src/config/settings.py` - 配置详细说明

---

*文档结束*
