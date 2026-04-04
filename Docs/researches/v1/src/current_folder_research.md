# WiFi-DensePose v1/src 代码库深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/src`  
**研究时间**: 2026-04-05  
**执行器**: kimi (k2p5)  

---

## 1. 场景与职责

### 1.1 项目定位

WiFi-DensePose 是一个基于 WiFi 信道状态信息 (CSI) 的人体姿态估计系统。该系统通过分析 WiFi 信号的多径传播特性，利用深度学习模型推断人体姿态，无需视觉传感器即可实现人体检测和姿态估计。

### 1.2 核心职责

| 职责域 | 描述 |
|--------|------|
| **CSI 数据采集** | 从 WiFi 路由器/AP 采集原始 CSI 数据 |
| **信号处理** | 对 CSI 数据进行预处理、相位校正、特征提取 |
| **姿态估计** | 使用 DensePose 神经网络模型进行人体姿态推断 |
| **实时流处理** | WebSocket 实时数据流传输 |
| **API 服务** | RESTful API 提供数据访问和控制接口 |
| **系统监控** | 健康检查、性能指标、日志记录 |

### 1.3 运行模式

- **开发模式**: 使用模拟数据 (`mock_pose_data=True`) 进行功能测试
- **生产模式**: 连接真实 WiFi 硬件采集 CSI 数据
- **混合模式**: 部分服务使用真实数据，部分使用模拟数据

---

## 2. 功能点目的

### 2.1 核心功能模块

```
v1/src/
├── api/                    # REST API 和 WebSocket 接口
├── commands/               # CLI 命令实现 (start/stop/status)
├── config/                 # 配置管理 (Settings/DomainConfig)
├── core/                   # 核心算法 (CSI处理/相位校正)
├── database/               # 数据库连接和模型
├── hardware/               # 硬件接口 (路由器/CSI提取)
├── middleware/             # FastAPI 中间件 (认证/限流/错误处理)
├── models/                 # PyTorch 神经网络模型
├── services/               # 业务服务层 (编排/硬件/姿态/流)
├── tasks/                  # 后台任务 (清理/监控/备份)
└── testing/                # 测试数据生成器
```

### 2.2 功能点详细说明

#### 2.2.1 CSI 数据处理 (`core/csi_processor.py`)

**目的**: 将原始 CSI 数据转换为可用于姿态估计的特征

**处理流程**:
1. **预处理**: 噪声过滤、加窗、归一化
2. **特征提取**: 幅度特征、相位特征、相关性特征、多普勒特征
3. **人体检测**: 基于运动模式分析检测人体存在

**关键配置**:
```python
{
    'sampling_rate': 1000,      # 采样率 Hz
    'window_size': 512,         # 窗口大小
    'overlap': 0.5,             # 窗口重叠率
    'noise_threshold': 0.1,     # 噪声阈值
    'human_detection_threshold': 0.8  # 人体检测阈值
}
```

#### 2.2.2 相位校正 (`core/phase_sanitizer.py`)

**目的**: 消除 CSI 相位数据中的不连续性和噪声

**处理步骤**:
1. **相位解卷绕**: 使用 numpy/scipy 解决 2π 跳变问题
2. **异常值移除**: Z-score 方法检测并插值异常值
3. **平滑处理**: 移动平均滤波
4. **低通滤波**: Butterworth 滤波器去除高频噪声

#### 2.2.3 姿态估计服务 (`services/pose_service.py`)

**目的**: 从 CSI 数据推断人体姿态

**技术实现**:
- **模态转换网络**: 将 CSI 数据转换为视觉特征空间
- **DensePose 头**: 输出人体部位分割和 UV 坐标
- **活动分类**: 基于特征范数进行简单活动识别

**关键数据结构**:
```python
# 17 个 COCO 格式关键点
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]
```

#### 2.2.4 WebSocket 流服务 (`api/websocket/`)

**目的**: 实时推送姿态数据到客户端

**组件**:
- `connection_manager.py`: 管理 WebSocket 连接生命周期
- `pose_stream.py`: 姿态数据流处理和广播

**消息类型**:
- `pose_data`: 实时姿态数据
- `csi_update`: CSI 数据更新
- `system_status`: 系统状态
- `heartbeat`: 心跳检测

#### 2.2.5 硬件接口 (`hardware/csi_extractor.py`, `core/router_interface.py`)

**目的**: 从 WiFi 设备采集 CSI 数据

**支持硬件**:
- ESP32 (文本和二进制格式)
- Atheros 路由器 (待实现)

**数据格式**:
- ESP32 文本: `CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amp],[phase]`
- ESP32 二进制: ADR-018 规范 (20字节头部 + I/Q数据)

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 应用启动流程

```
main.py
  └── main()
      ├── get_settings()              # 加载配置
      ├── setup_logging()             # 配置日志
      ├── ServiceOrchestrator.initialize()
      │   ├── HealthCheckService      # 健康检查服务
      │   ├── MetricsService          # 指标服务
      │   ├── HardwareService         # 硬件服务
      │   ├── PoseService             # 姿态服务
      │   └── StreamService           # 流服务
      ├── create_app()                # 创建 FastAPI 应用
      └── uvicorn.Server.serve()      # 启动服务器
```

#### 3.1.2 CSI 数据处理流程

```
HardwareService._data_collection_loop()
  └── RouterInterface.get_csi_data()
      ├── Mock: MockCSIGenerator.generate()
      └── Real: CSIExtractor.extract_csi()
          └── ESP32BinaryParser.parse()
              └── 解析二进制帧格式

PoseService.process_csi_data()
  ├── CSIProcessor.process_csi_data()
  │   ├── preprocess_csi_data()     # 预处理
  │   ├── extract_features()        # 特征提取
  │   └── detect_human_presence()   # 人体检测
  ├── PhaseSanitizer.sanitize()     # 相位校正
  └── _estimate_poses()
      ├── ModalityTranslationNetwork  # 模态转换
      └── DensePoseHead              # 姿态估计
```

#### 3.1.3 WebSocket 数据流流程

```
PoseStreamHandler._stream_loop()
  ├── pose_service.get_current_pose_data()
  ├── _process_and_broadcast_pose_data()
  │   └── PoseStreamData 模型验证
  └── connection_manager.broadcast()
      └── WebSocketConnection.send_json()
```

### 3.2 关键数据结构

#### 3.2.1 CSI 数据模型 (`hardware/csi_extractor.py`)

```python
@dataclass
class CSIData:
    timestamp: datetime          # 时间戳
    amplitude: np.ndarray        # 幅度 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位 (n_antennas, n_subcarriers)
    frequency: float             # 中心频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量
    num_antennas: int            # 天线数量
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 元数据
```

#### 3.2.2 特征数据结构 (`core/csi_processor.py`)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 平均幅度
    amplitude_variance: np.ndarray       # 幅度方差
    phase_difference: np.ndarray         # 相位差
    correlation_matrix: np.ndarray       # 天线间相关性
    doppler_shift: np.ndarray            # 多普勒频移
    power_spectral_density: np.ndarray   # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]

@dataclass
class HumanDetectionResult:
    human_detected: bool
    confidence: float
    motion_score: float
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

#### 3.2.3 配置模型 (`config/settings.py`, `config/domains.py`)

**Settings (Pydantic BaseSettings)**:
```python
class Settings(BaseSettings):
    # 应用配置
    app_name: str = "WiFi-DensePose API"
    version: str = "1.0.0"
    environment: str = "development"
    
    # 数据库配置
    database_url: Optional[str]
    db_pool_size: int = 10
    
    # Redis 配置
    redis_enabled: bool = True
    redis_host: str = "localhost"
    
    # CSI 处理配置
    csi_sampling_rate: int = 1000
    csi_window_size: int = 512
    
    # 姿态估计配置
    pose_confidence_threshold: float = 0.5
    pose_max_persons: int = 10
```

**DomainConfig (领域配置)**:
```python
class DomainConfig:
    zones: Dict[str, ZoneConfig]           # 检测区域
    routers: Dict[str, RouterConfig]       # 路由器配置
    pose_models: Dict[str, PoseModelConfig]  # 模型配置
    streaming: StreamingConfig             # 流配置
    alerts: AlertConfig                    # 告警配置
```

### 3.3 协议与接口

#### 3.3.1 REST API 端点

| 端点 | 方法 | 描述 |
|------|------|------|
| `/` | GET | API 信息 |
| `/api/v1/info` | GET | 详细配置信息 |
| `/api/v1/status` | GET | 系统状态 |
| `/api/v1/pose/current` | GET | 当前姿态估计 |
| `/api/v1/pose/analyze` | POST | 触发姿态分析 |
| `/api/v1/pose/zones/{id}/occupancy` | GET | 区域 occupancy |
| `/api/v1/pose/zones/summary` | GET | 区域汇总 |
| `/api/v1/pose/historical` | POST | 历史数据查询 |
| `/api/v1/pose/calibrate` | POST | 系统校准 |
| `/api/v1/stream/status` | GET | 流状态 |
| `/api/v1/stream/start` | POST | 启动流 |
| `/api/v1/stream/stop` | POST | 停止流 |
| `/health` | GET | 健康检查 |

#### 3.3.2 WebSocket 端点

| 端点 | 描述 |
|------|------|
| `/api/v1/stream/pose` | 实时姿态数据流 |
| `/api/v1/stream/events` | 实时事件流 |

#### 3.3.3 CLI 命令

```bash
# 服务管理
wifi-densepose start [--host] [--port] [--workers] [--daemon]
wifi-densepose stop [--force] [--timeout]
wifi-densepose status [--format] [--detailed]

# 数据库管理
wifi-densepose db init [--url]
wifi-densepose db migrate [--revision]
wifi-densepose db rollback [--steps]

# 任务管理
wifi-densepose tasks run [--task]
wifi-densepose tasks status

# 配置管理
wifi-densepose config show
wifi-densepose config validate
wifi-densepose config failsafe
```

### 3.4 神经网络架构

#### 3.4.1 DensePose Head (`models/densepose_head.py`)

```
输入: 视觉特征 (batch, channels, H, W)
    │
    ├── FPN (可选) ─────────────────┐
    │                                │
    └── Shared Conv Layers           │
           │                         │
           ├── Segmentation Head ────┤
           │    - Conv + BN + ReLU   │
           │    - ConvTranspose      │
           │    - Output: (B, num_parts+1, H, W)
           │
           └── UV Regression Head ───┘
                - Conv + BN + ReLU
                - ConvTranspose
                - Output: (B, 2, H, W)
```

#### 3.4.2 Modality Translation Network (`models/modality_translation.py`)

```
CSI 输入 (B, input_channels, H, W)
    │
    ├── Encoder ─────────────────────┐
    │    - Conv2d (stride=1)         │
    │    - Conv2d (stride=2) x N     │
    │    - Output: 多层特征          │
    │                                │
    ├── Attention (可选) ────────────┤
    │    - MultiheadAttention        │
    │                                │
    └── Decoder ─────────────────────┘
         - ConvTranspose2d x N
         - Conv2d + Tanh
         - Output: (B, output_channels, H, W)
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口点

| 入口 | 文件 | 说明 |
|------|------|------|
| CLI | `src/cli.py` | Click 命令行接口 |
| 主程序 | `src/main.py` | 异步主入口 |
| FastAPI | `src/app.py` | 应用工厂 |
| 包入口 | `src/__init__.py` | 包初始化 |

### 4.2 核心算法文件

| 文件 | 功能 | 关键类/函数 |
|------|------|-------------|
| `core/csi_processor.py` | CSI 处理 | `CSIProcessor`, `CSIFeatures`, `HumanDetectionResult` |
| `core/phase_sanitizer.py` | 相位校正 | `PhaseSanitizer` |
| `core/router_interface.py` | 路由器接口 | `RouterInterface` |
| `hardware/csi_extractor.py` | CSI 提取 | `CSIExtractor`, `ESP32BinaryParser` |

### 4.3 服务层文件

| 文件 | 功能 | 关键类 |
|------|------|--------|
| `services/orchestrator.py` | 服务编排 | `ServiceOrchestrator` |
| `services/pose_service.py` | 姿态服务 | `PoseService` |
| `services/stream_service.py` | 流服务 | `StreamService` |
| `services/hardware_service.py` | 硬件服务 | `HardwareService` |
| `services/health_check.py` | 健康检查 | `HealthCheckService` |
| `services/metrics.py` | 指标收集 | `MetricsService` |

### 4.4 API 层文件

| 文件 | 功能 | 关键类/函数 |
|------|------|-------------|
| `api/main.py` | FastAPI 应用 | `app`, `lifespan` |
| `api/dependencies.py` | 依赖注入 | `get_pose_service`, `get_current_user` |
| `api/routers/pose.py` | 姿态 API | `router` |
| `api/routers/stream.py` | 流 API | `router` |
| `api/routers/health.py` | 健康 API | `router` |
| `api/websocket/connection_manager.py` | 连接管理 | `ConnectionManager` |
| `api/websocket/pose_stream.py` | 姿态流 | `PoseStreamHandler` |

### 4.5 中间件文件

| 文件 | 功能 | 关键类 |
|------|------|--------|
| `middleware/auth.py` | 认证中间件 | `AuthenticationMiddleware`, `TokenManager` |
| `middleware/rate_limit.py` | 限流中间件 | `RateLimitMiddleware`, `RateLimiter` |
| `middleware/error_handler.py` | 错误处理 | `ErrorHandlingMiddleware`, `ErrorHandler` |

### 4.6 配置文件

| 文件 | 功能 | 关键类 |
|------|------|--------|
| `config/settings.py` | 应用配置 | `Settings` |
| `config/domains.py` | 领域配置 | `DomainConfig`, `ZoneConfig`, `RouterConfig` |
| `config.py` | 配置管理器 | `ConfigManager` |

### 4.7 模型文件

| 文件 | 功能 | 关键类 |
|------|------|--------|
| `models/densepose_head.py` | DensePose 头 | `DensePoseHead` |
| `models/modality_translation.py` | 模态转换 | `ModalityTranslationNetwork` |

### 4.8 数据库文件

| 文件 | 功能 | 关键类 |
|------|------|--------|
| `database/connection.py` | 连接管理 | `DatabaseManager` |
| `database/models.py` | ORM 模型 | `CSIData`, `PoseDetection`, `SystemMetric` |

### 4.9 后台任务文件

| 文件 | 功能 | 关键类 |
|------|------|--------|
| `tasks/cleanup.py` | 清理任务 | `CleanupManager`, `OldCSIDataCleanup` |
| `tasks/monitoring.py` | 监控任务 | `MonitoringManager`, `SystemResourceMonitoring` |
| `tasks/backup.py` | 备份任务 | `BackupManager` |

### 4.10 测试文件

| 文件 | 功能 | 关键类/函数 |
|------|------|-------------|
| `testing/mock_pose_generator.py` | 姿态模拟 | `generate_mock_poses`, `generate_mock_zone_occupancy` |
| `testing/mock_csi_generator.py` | CSI 模拟 | `MockCSIGenerator` |

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

**核心框架**:
- `fastapi` - Web 框架
- `uvicorn` - ASGI 服务器
- `pydantic` - 数据验证
- `pydantic-settings` - 配置管理

**数据库**:
- `sqlalchemy` - ORM
- `asyncpg` - PostgreSQL 异步驱动
- `aiosqlite` - SQLite 异步驱动
- `redis` - Redis 客户端

**机器学习**:
- `torch` - PyTorch 深度学习框架
- `numpy` - 数值计算
- `scipy` - 科学计算 (信号处理)

**工具**:
- `click` - CLI 框架
- `python-jose` - JWT 处理
- `passlib` - 密码哈希
- `psutil` - 系统监控

### 5.2 外部服务交互

| 服务 | 用途 | 连接方式 |
|------|------|----------|
| PostgreSQL | 主数据库 | SQLAlchemy + asyncpg |
| SQLite | 降级数据库 | SQLAlchemy + aiosqlite |
| Redis | 缓存/限流 | redis-py |
| WiFi 路由器 | CSI 数据采集 | SSH/UDP (ESP32) |

### 5.3 硬件交互

**ESP32**:
- 协议: UDP 二进制帧 (ADR-018)
- 端口: 5005 (可配置)
- 格式: 20字节头部 + I/Q数据

**路由器 (Atheros)**:
- 协议: SSH + 自定义命令
- 状态: 待实现

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高风险

| 风险 | 描述 | 影响 | 缓解措施 |
|------|------|------|----------|
| **生产数据缺失** | `_collect_real_csi_data()` 抛出 RuntimeError，真实 CSI 采集未实现 | 无法在生产环境使用真实硬件 | 需要实现特定固件的 CSI 采集驱动 |
| **模型权重缺失** | DensePose 模型初始化但未加载预训练权重 | 姿态估计结果无意义 | 提供模型权重加载机制 |
| **JWT 密钥安全** | `secret_key` 必须手动配置，默认可能不安全 | 认证绕过风险 | 强制生产环境配置强密钥 |

#### 6.1.2 中风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **数据库降级** | PostgreSQL 失败时自动降级到 SQLite | 数据持久性和并发性能下降 |
| **Redis 依赖** | 限流等功能依赖 Redis | Redis 不可用时功能降级 |
| **Mock 数据泄露** | 开发模式可能意外部署到生产 | 产生虚假姿态数据 |

### 6.2 边界条件

#### 6.2.1 性能边界

```python
# 流处理帧率限制
stream_fps: int = Field(default=30, ge=1, le=60)

# 最大检测人数
pose_max_persons: int = Field(default=10)

# CSI 缓冲区大小
csi_buffer_size: int = Field(default=1000)

# WebSocket 连接数限制
max_connections: int = Field(default=100)
```

#### 6.2.2 数据边界

```python
# 置信度阈值范围
confidence_threshold: float = Field(ge=0.0, le=1.0)

# 历史数据查询限制
max_range = timedelta(days=7)  # 最多 7 天

# CSI 数据保留
csi_data_retention_days: int = Field(default=30)
```

### 6.3 改进建议

#### 6.3.1 架构改进

1. **微服务拆分**
   - 将 CSI 采集、姿态估计、API 服务拆分为独立服务
   - 使用消息队列 (Redis Streams/RabbitMQ) 进行异步通信

2. **模型服务化**
   - 将 PyTorch 模型部署为独立推理服务 (TorchServe/Triton)
   - 支持 GPU 加速和批量推理

3. **边缘计算**
   - 在 ESP32/路由器端进行初步数据过滤
   - 减少网络传输和服务器负载

#### 6.3.2 代码改进

1. **真实 CSI 采集实现**
   ```python
   # 优先级: 高
   # 文件: hardware/csi_extractor.py, core/router_interface.py
   # 需要: 实现 Atheros/Nexmon CSI 工具的数据解析
   ```

2. **模型权重管理**
   ```python
   # 优先级: 高
   # 文件: services/pose_service.py
   # 需要: 实现模型权重加载和版本管理
   ```

3. **测试覆盖**
   ```python
   # 优先级: 中
   # 当前测试主要在 testing/ 目录
   # 需要: 单元测试、集成测试、E2E 测试
   ```

4. **配置验证增强**
   ```python
   # 优先级: 中
   # 文件: config/settings.py
   # 需要: 生产环境强制检查关键配置
   ```

#### 6.3.3 运维改进

1. **监控告警**
   - 增加 Prometheus 指标导出
   - 配置 Grafana 仪表板
   - 关键指标告警 (检测率、延迟、错误率)

2. **日志聚合**
   - 结构化日志输出 (JSON)
   - 集成 ELK/Loki 日志系统
   - 分布式链路追踪

3. **配置管理**
   - 支持配置中心 (Consul/etcd)
   - 配置热更新
   - 环境隔离配置

### 6.4 技术债务

| 债务项 | 严重程度 | 描述 |
|--------|----------|------|
| 硬编码参数 | 中 | 部分算法参数分散在代码中 |
| 异常处理不一致 | 中 | 部分模块使用自定义异常，部分使用通用 Exception |
| 文档缺失 | 中 | API 文档需要完善 |
| 类型注解不完整 | 低 | 部分函数缺少返回类型注解 |

---

## 7. 附录

### 7.1 文件统计

```
总文件数: ~50 个 Python 文件
代码行数: ~15,000 行 (估算)
核心模块: 14 个目录
测试模块: 1 个目录
```

### 7.2 关键配置项

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `APP_NAME` | WiFi-DensePose API | 应用名称 |
| `ENVIRONMENT` | development | 运行环境 |
| `DATABASE_URL` | None | 数据库连接串 |
| `REDIS_ENABLED` | True | 是否启用 Redis |
| `MOCK_HARDWARE` | False | 使用模拟硬件 |
| `MOCK_POSE_DATA` | False | 使用模拟姿态数据 |
| `ENABLE_AUTHENTICATION` | True | 启用认证 |
| `ENABLE_RATE_LIMITING` | True | 启用限流 |
| `CSI_SAMPLING_RATE` | 1000 | CSI 采样率 |
| `POSE_CONFIDENCE_THRESHOLD` | 0.5 | 姿态置信度阈值 |

### 7.3 参考资料

- DensePose 论文: https://densepose.org/
- ESP32 CSI 工具: https://github.com/StevenMHernandez/ESP32-CSI-Tool
- Atheros CSI 工具: https://wands.sg/research/wifi/AtherosCSI/
- FastAPI 文档: https://fastapi.tiangolo.com/
