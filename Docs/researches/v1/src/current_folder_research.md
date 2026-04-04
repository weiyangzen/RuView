# v1/src 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/src`  
**研究时间**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

`v1/src` 是 WiFi-DensePose 系统的核心源代码目录，实现了基于 WiFi 信道状态信息 (CSI) 的人体姿态估计与活动识别系统。该系统通过分析 WiFi 信号在环境中的传播特性（多径效应、相位变化等），无需视觉传感器即可推断人体姿态。

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **CSI 数据采集** | 从 ESP32 设备或 WiFi 路由器收集原始 CSI 数据 |
| **信号处理** | 对 CSI 数据进行预处理、相位解缠绕、噪声过滤 |
| **模态转换** | 将 CSI 信号特征转换为类视觉特征表示 |
| **姿态估计** | 使用 DensePose 模型进行人体姿态推断 |
| **实时流式传输** | 通过 WebSocket 向客户端推送实时检测结果 |
| **系统管理** | 服务编排、健康检查、监控指标收集 |

### 1.3 运行模式

- **开发模式**: 使用模拟数据 (`mock_pose_data=True`) 进行功能验证
- **生产模式**: 连接真实硬件设备 (ESP32/路由器) 进行实时姿态估计
- **降级模式**: 当 PostgreSQL/Redis 不可用时自动切换至 SQLite

---

## 2. 功能点目的

### 2.1 功能模块概览

```
v1/src/
├── api/           # REST API 与 WebSocket 接口
├── commands/      # CLI 命令实现 (start/stop/status)
├── config/        # 配置管理 (Settings + DomainConfig)
├── core/          # 核心算法 (CSI处理、相位净化)
├── database/      # 数据库模型与连接管理
├── hardware/      # 硬件接口 (路由器 CSI 提取)
├── middleware/    # FastAPI 中间件 (认证、限流、CORS)
├── models/        # PyTorch 神经网络模型
├── sensing/       # RSSI 感知后端 (跨平台 WiFi 采集)
├── services/      # 业务服务层 (编排器、健康检查)
├── tasks/         # 后台任务 (清理、监控、备份)
└── testing/       # 模拟数据生成器
```

### 2.2 关键功能详解

#### 2.2.1 CSI 数据处理流程

**目的**: 将原始 WiFi CSI 数据转换为可用于姿态估计的特征表示

**处理阶段**:
1. **数据采集** (`hardware/csi_extractor.py`): 支持 ESP32 文本/二进制格式、路由器 Atheros 格式
2. **预处理** (`core/csi_processor.py`): 噪声过滤、加窗、归一化
3. **相位净化** (`core/phase_sanitizer.py`): 相位解缠绕、异常值移除、平滑滤波
4. **特征提取**: 幅度/相位统计特征、多普勒频移、功率谱密度
5. **人体检测**: 基于运动模式分析检测环境中是否有人

#### 2.2.2 模态转换网络

**目的**: 将 CSI 域特征映射到视觉域特征，使 DensePose 模型可处理

**实现** (`models/modality_translation.py`):
- Encoder-Decoder 架构，输入通道数可配置
- 支持注意力机制 (MultiheadAttention)
- 输出通过 Tanh 归一化到 [-1, 1]

#### 2.2.3 DensePose 姿态估计

**目的**: 从转换后的特征中估计人体姿态

**实现** (`models/densepose_head.py`):
- 双分支输出: 人体部位分割 (segmentation) + UV 坐标回归
- 支持 FPN (Feature Pyramid Network) 多尺度处理
- 可选可变形卷积 (deformable conv)

#### 2.2.4 跨平台 WiFi 感知

**目的**: 在 Linux/Windows/macOS 上收集 RSSI 数据作为 CSI 的补充/替代

**实现** (`sensing/`):
- `LinuxWifiCollector`: 读取 `/proc/net/wireless` + `iw` 命令
- `WindowsWifiCollector`: 调用 `netsh wlan show interfaces`
- `MacosWifiCollector`: 通过 Swift 工具调用 CoreWLAN 框架
- `SimulatedCollector`: 确定性合成信号生成（测试用）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 应用启动流程

```
main.py
  └── create_app()
        ├── ServiceOrchestrator.initialize()
        │     ├── HealthCheckService.initialize()
        │     ├── MetricsService.initialize()
        │     ├── HardwareService.initialize() → RouterInterface.connect()
        │     ├── PoseService.initialize() → CSIProcessor + PhaseSanitizer
        │     └── StreamService.initialize()
        ├── setup_middleware() → AuthMiddleware + RateLimitMiddleware + CORS
        ├── setup_routers() → health + pose + stream
        └── lifespan() → 启动后台任务 + WebSocket 连接管理器
```

#### 3.1.2 CSI 数据处理流水线

```
CSIExtractor.extract_csi()
  └── parser.parse(raw_data)  # ESP32CSIParser / ESP32BinaryParser
        └── CSIData(amplitude, phase, frequency, ...)
              └── CSIProcessor.process_csi_data()
                    ├── preprocess_csi_data() → 噪声过滤、加窗、归一化
                    ├── extract_features() → CSIFeatures
                    │     ├── _extract_amplitude_features()
                    │     ├── _extract_phase_features()
                    │     ├── _extract_correlation_features()
                    │     └── _extract_doppler_features()  # 使用 FFT
                    └── detect_human_presence() → HumanDetectionResult
```

#### 3.1.3 WebSocket 实时流传输

```
ConnectionManager.connect(websocket)
  └── WebSocketConnection(client_id, stream_type, zone_ids)
        └── PoseStreamHandler.start_streaming()
              └── _stream_loop() [async]
                    ├── pose_service.get_current_pose_data()
                    ├── _process_and_broadcast_pose_data()
                    └── connection_manager.broadcast() → 所有订阅客户端
```

### 3.2 关键数据结构

#### 3.2.1 CSIData (CSI 原始数据)

```python
@dataclass
class CSIData:
    timestamp: datetime      # 采集时间戳
    amplitude: np.ndarray    # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray        # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float         # 中心频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量
    num_antennas: int        # 天线数量
    snr: float               # 信噪比 (dB)
    metadata: Dict[str, Any] # 附加元数据
```

#### 3.2.2 CSIFeatures (提取特征)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray        # 幅度均值
    amplitude_variance: np.ndarray    # 幅度方差
    phase_difference: np.ndarray      # 相位差分
    correlation_matrix: np.ndarray    # 天线间相关性
    doppler_shift: np.ndarray         # 多普勒频移
    power_spectral_density: np.ndarray # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 RssiFeatures (RSSI 特征)

```python
@dataclass
class RssiFeatures:
    # 时域特征
    mean: float
    variance: float
    std: float
    skewness: float
    kurtosis: float
    range: float
    iqr: float
    
    # 频域特征
    dominant_freq_hz: float
    breathing_band_power: float   # 0.1-0.5 Hz (呼吸频段)
    motion_band_power: float      # 0.5-3.0 Hz (运动频段)
    total_spectral_power: float
    
    # 变点检测
    change_points: List[int]
    n_change_points: int
```

#### 3.2.4 数据库模型关系

```
Device (1) ───< (N) Session (1) ───< (N) CSIData
  │                    │
  │                    └──< (N) PoseDetection
  │
  └──< (N) CSIData

SystemMetric (独立时间序列数据)
AuditLog (审计日志)
```

### 3.3 通信协议

#### 3.3.1 ESP32 二进制帧格式 (ADR-018)

```
Offset  Size  Field
0       4     Magic: 0xC5110001 (LE)
4       1     Node ID
5       1     Number of antennas
6       2     Number of subcarriers (LE u16)
8       4     Frequency MHz (LE u32)
12      4     Sequence number (LE u32)
16      1     RSSI (i8)
17      1     Noise floor (i8)
18      2     Reserved
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)
```

#### 3.3.2 WebSocket 消息格式

```json
{
  "type": "pose_data",
  "timestamp": "2026-04-05T05:15:49.492860",
  "zone_id": "living_room",
  "data": {
    "pose": {"persons": [...], "count": 2},
    "confidence": 0.85,
    "activity": "walking"
  },
  "metadata": {...}
}
```

### 3.4 命令与配置

#### 3.4.1 CLI 命令

| 命令 | 功能 | 实现文件 |
|-----|------|---------|
| `start` | 启动服务器 | `commands/start.py` |
| `stop` | 停止服务器 | `commands/stop.py` |
| `status` | 查看状态 | `commands/status.py` |
| `db init` | 初始化数据库 | `cli.py` |
| `db migrate` | 运行迁移 | `cli.py` |
| `tasks run` | 运行后台任务 | `cli.py` |
| `config validate` | 验证配置 | `cli.py` |

#### 3.4.2 配置层级

```
Settings (Pydantic BaseSettings)
├── 环境变量 (.env 文件)
├── 默认值 (代码中定义)
└── 运行时覆盖

DomainConfig (领域配置)
├── ZoneConfig (检测区域)
├── RouterConfig (路由器设备)
├── PoseModelConfig (姿态模型)
├── StreamingConfig (流式传输)
└── AlertConfig (告警规则)
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口点

| 入口 | 文件路径 | 说明 |
|-----|---------|------|
| 主程序 | `main.py` | 生产环境入口，初始化并启动 uvicorn |
| CLI | `cli.py` | 命令行接口，使用 Click 框架 |
| App Factory | `app.py` | FastAPI 应用工厂，配置中间件和路由 |
| API Main | `api/main.py` | 替代入口，包含完整 lifespan 管理 |

### 4.2 核心算法

| 功能 | 文件路径 | 关键类/函数 |
|-----|---------|------------|
| CSI 处理 | `core/csi_processor.py` | `CSIProcessor.process_csi_data()` |
| 相位净化 | `core/phase_sanitizer.py` | `PhaseSanitizer.sanitize_phase()` |
| 模态转换 | `models/modality_translation.py` | `ModalityTranslationNetwork` |
| DensePose | `models/densepose_head.py` | `DensePoseHead.forward()` |
| 路由器接口 | `core/router_interface.py` | `RouterInterface.get_csi_data()` |

### 4.3 服务层

| 服务 | 文件路径 | 职责 |
|-----|---------|------|
| 编排器 | `services/orchestrator.py` | `ServiceOrchestrator` - 统一管理所有服务生命周期 |
| 姿态服务 | `services/pose_service.py` | `PoseService` - 姿态估计业务逻辑 |
| 流服务 | `services/stream_service.py` | `StreamService` - WebSocket 流管理 |
| 硬件服务 | `services/hardware_service.py` | `HardwareService` - 路由器连接管理 |
| 健康检查 | `services/health_check.py` | `HealthCheckService` - 多维度健康检查 |
| 指标收集 | `services/metrics.py` | `MetricsService` - 系统/应用指标 |

### 4.4 数据层

| 功能 | 文件路径 | 关键组件 |
|-----|---------|---------|
| 数据库连接 | `database/connection.py` | `DatabaseManager` - 支持 PostgreSQL + SQLite 降级 |
| 数据模型 | `database/models.py` | `Device`, `Session`, `CSIData`, `PoseDetection` |
| CSI 提取器 | `hardware/csi_extractor.py` | `CSIExtractor`, `ESP32CSIParser`, `ESP32BinaryParser` |

### 4.5 感知层

| 功能 | 文件路径 | 关键类 |
|-----|---------|-------|
| RSSI 采集 | `sensing/rssi_collector.py` | `LinuxWifiCollector`, `WindowsWifiCollector`, `MacosWifiCollector`, `SimulatedCollector` |
| 特征提取 | `sensing/feature_extractor.py` | `RssiFeatureExtractor` - 时域/频域/CUSUM |
| 分类器 | `sensing/classifier.py` | `PresenceClassifier` - 存在/静止/活动三态 |
| 后端接口 | `sensing/backend.py` | `CommodityBackend` - 统一感知接口 |
| WS 服务器 | `sensing/ws_server.py` | `SensingWebSocketServer` - 独立感知服务 |

### 4.6 API 层

| 功能 | 文件路径 | 说明 |
|-----|---------|------|
| 依赖注入 | `api/dependencies.py` | `get_pose_service()`, `get_current_user()` |
| 姿态路由 | `api/routers/pose.py` | `/api/v1/pose/*` 端点 |
| 流路由 | `api/routers/stream.py` | `/api/v1/stream/*` + WebSocket |
| 健康路由 | `api/routers/health.py` | `/health/*` 端点 |
| 连接管理 | `api/websocket/connection_manager.py` | `ConnectionManager` - WebSocket 连接池 |
| 姿态流 | `api/websocket/pose_stream.py` | `PoseStreamHandler` - 实时流处理 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 核心框架

| 包名 | 用途 | 关键使用位置 |
|-----|------|-------------|
| `fastapi` | Web 框架 | `app.py`, `api/main.py` |
| `uvicorn` | ASGI 服务器 | `main.py`, `commands/start.py` |
| `pydantic` | 数据验证 | `config/settings.py`, `config/domains.py` |
| `sqlalchemy` | ORM | `database/models.py`, `database/connection.py` |
| `asyncpg` | PostgreSQL 驱动 | `database/connection.py` |
| `redis` | 缓存/消息队列 | `database/connection.py` |

#### 5.1.2 科学计算与 ML

| 包名 | 用途 | 关键使用位置 |
|-----|------|-------------|
| `numpy` | 数值计算 | `core/csi_processor.py`, `sensing/feature_extractor.py` |
| `scipy` | 信号处理 | `core/phase_sanitizer.py`, `sensing/feature_extractor.py` |
| `torch` | 深度学习 | `models/densepose_head.py`, `models/modality_translation.py` |
| `psutil` | 系统监控 | `services/metrics.py`, `api/routers/health.py` |

#### 5.1.3 其他工具

| 包名 | 用途 | 关键使用位置 |
|-----|------|-------------|
| `click` | CLI 框架 | `cli.py` |
| `asyncssh` | SSH 连接路由器 | `hardware/router_interface.py` |
| `websockets` | WebSocket 服务器 | `sensing/ws_server.py` |
| `alembic` | 数据库迁移 | `cli.py` |

### 5.2 外部系统交互

#### 5.2.1 硬件设备

```
┌─────────────────┐     SSH/命令      ┌─────────────────┐
│  WiFi Router    │ ◄──────────────► │ RouterInterface │
│  (Atheros/Nexmon)│                  │ (core/)         │
└─────────────────┘                  └─────────────────┘

┌─────────────────┐     UDP:5005      ┌─────────────────┐
│  ESP32 Node     │ ◄──────────────► │ Esp32UdpCollector│
│  (ADR-018)      │   二进制帧格式    │ (sensing/)      │
└─────────────────┘                  └─────────────────┘
```

#### 5.2.2 数据存储

```
┌─────────────────┐     SQLAlchemy    ┌─────────────────┐
│  PostgreSQL     │ ◄──────────────► │ DatabaseManager │
│  (主数据库)      │                  │ (database/)     │
└─────────────────┘                  └─────────────────┘

┌─────────────────┐     SQLAlchemy    ┌─────────────────┐
│  SQLite         │ ◄──────────────► │ DatabaseManager │
│  (降级备用)      │                  │ (fallback)      │
└─────────────────┘                  └─────────────────┘

┌─────────────────┐     Redis-py      ┌─────────────────┐
│  Redis          │ ◄──────────────► │ DatabaseManager │
│  (缓存/限流)     │                  │ (可选)          │
└─────────────────┘                  └─────────────────┘
```

#### 5.2.3 客户端通信

```
┌─────────────────┐     HTTP/REST     ┌─────────────────┐
│  Web Client     │ ◄──────────────► │ FastAPI Routers │
│                 │                  │ (api/routers/)  │
└─────────────────┘                  └─────────────────┘

┌─────────────────┐     WebSocket     ┌─────────────────┐
│  Web Client     │ ◄──────────────► │ ConnectionManager│
│                 │   实时姿态流      │ (api/websocket/)│
└─────────────────┘                  └─────────────────┘
```

### 5.3 内部模块依赖图

```
                    ┌─────────────┐
                    │   cli.py    │
                    └──────┬──────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
    │  main.py    │ │ commands/*  │ │   app.py    │
    └──────┬──────┘ └─────────────┘ └──────┬──────┘
           │                               │
           ▼                               ▼
    ┌─────────────┐              ┌─────────────────────┐
    │orchestrator │              │   FastAPI App       │
    │  (services) │              │  - middleware       │
    └──────┬──────┘              │  - routers          │
           │                     │  - websocket        │
    ┌──────┴──────┐              └─────────────────────┘
    │             │
    ▼             ▼
┌────────┐  ┌────────┐
│hardware│  │  pose  │
│service │  │service │
└───┬────┘  └───┬────┘
    │           │
    ▼           ▼
┌────────┐  ┌────────┐  ┌────────┐
│hardware│  │  core  │  │ models │
│  /csi  │  │(csi/  │  │(dense- │
│extractor│  │phase) │  │ pose)  │
└────────┘  └────────┘  └────────┘
    │
    ▼
┌────────┐
│ sensing│  ← 跨平台 RSSI 感知
│backend │
└────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 生产就绪性风险

| 风险 | 严重程度 | 说明 |
|-----|---------|------|
| **Mock 数据混入生产** | 高 | `mock_pose_data` 和 `mock_hardware` 标志若在生产环境误开启，会导致系统输出随机生成的虚假姿态数据 |
| **模型权重缺失** | 高 | `pose_model_path` 若未配置，系统会加载未训练的 DensePose 模型，输出无意义结果 |
| **CSI 解析器不完整** | 中 | Atheros 路由器 CSI 格式解析器抛出 `CSIExtractionError`，仅 ESP32 格式完整实现 |
| **SSH 密码硬编码风险** | 中 | `router_ssh_password` 从环境变量读取，但配置验证不够严格 |

#### 6.1.2 性能与稳定性风险

| 风险 | 严重程度 | 说明 |
|-----|---------|------|
| **内存泄漏** | 中 | `RingBuffer` 使用固定大小，但 `pose_buffer` 和 `csi_buffer` 在 StreamService 中可能无限增长 |
| **WebSocket 连接未清理** | 中 | `ConnectionManager` 依赖客户端发送 `ping`，恶意客户端可能占用连接 |
| **数据库连接池耗尽** | 中 | 高并发时 `max_overflow` 设置可能不足 |
| **FFT 计算阻塞** | 低 | `scipy.fft` 调用在主线程，大数据量时可能阻塞事件循环 |

#### 6.1.3 安全风险

| 风险 | 严重程度 | 说明 |
|-----|---------|------|
| **JWT 认证未实现** | 高 | `get_current_user()` 在开发环境拒绝所有请求，生产环境需完整实现 JWT 验证 |
| **WebSocket 无认证** | 中 | `websocket_pose_stream` 仅检查 token 存在性，不验证有效性 |
| **CORS 配置宽松** | 中 | 开发环境 `allow_origins=["*"]` 可能意外带入生产 |
| **SQL 注入风险** | 低 | 使用 SQLAlchemy ORM，但部分原生查询需检查参数转义 |

### 6.2 边界条件

#### 6.2.1 数据量边界

```python
# CSI 数据缓冲区大小
CSI_BUFFER_SIZE = 1000  # 帧数
MAX_HISTORY_SIZE = 500  # CSIProcessor 历史

# WebSocket 缓冲区
STREAM_BUFFER_SIZE = 100  # 帧数
MAX_CONNECTIONS = 100     # 连接数

# 数据库清理批次
CLEANUP_BATCH_SIZE = 1000  # 每批删除记录数
```

#### 6.2.2 时间边界

```python
# 健康检查间隔
HEALTH_CHECK_INTERVAL = 30  # 秒

# WebSocket Ping 间隔
WEBSOCKET_PING_INTERVAL = 60  # 秒

# 数据保留期
CSI_DATA_RETENTION_DAYS = 30
POSE_DETECTION_RETENTION_DAYS = 30
METRICS_RETENTION_DAYS = 7
```

#### 6.2.3 硬件边界

```python
# ESP32 二进制帧限制
MAX_SUBCARRIERS = 242  # 对应 80MHz 带宽
MAX_ANTENNAS = 4

# RSSI 采样率
SAMPLE_RATE_HZ = 10  # Linux/Mac
SAMPLE_RATE_HZ = 2   # Windows (netsh 限制)
```

### 6.3 改进建议

#### 6.3.1 架构改进

1. **引入消息队列**
   - 当前 CSI 数据直接通过服务调用传递，建议引入 Redis Streams 或 RabbitMQ 解耦
   - 文件: `services/orchestrator.py`, `hardware/csi_extractor.py`

2. **模型服务化**
   - 将 DensePose 推理拆分为独立服务，支持 GPU 池化和模型热更新
   - 文件: `models/densepose_head.py`, `services/pose_service.py`

3. **配置中心**
   - 当前配置分散在 Settings 和 DomainConfig，建议统一配置中心支持动态更新
   - 文件: `config/settings.py`, `config/domains.py`

#### 6.3.2 性能优化

1. **CSI 处理并行化**
   - `CSIProcessor` 使用 `ProcessPoolExecutor` 将 FFT 计算 offload 到子进程
   - 文件: `core/csi_processor.py`

2. **WebSocket 连接优化**
   - 使用 `uvloop` 替代默认 asyncio 事件循环
   - 实现 WebSocket 连接心跳超时自动清理
   - 文件: `api/websocket/connection_manager.py`

3. **数据库查询优化**
   - 为 `CSIData.created_at` 和 `PoseDetection.timestamp_ns` 添加分区表
   - 文件: `database/models.py`

#### 6.3.3 安全加固

1. **认证实现**
   ```python
   # 在 api/dependencies.py 中完成 JWT 验证
   async def get_current_user():
       # TODO: 实现 JWT 解码和验证
       pass
   ```

2. **输入验证**
   - 为所有 API 端点添加 Pydantic 模型验证
   - 文件: `api/routers/*.py`

3. **审计日志**
   - 当前 `AuditLog` 模型未在业务逻辑中使用，建议接入 `logging` 处理器
   - 文件: `database/models.py`, `logger.py`

#### 6.3.4 可观测性

1. **分布式追踪**
   - 集成 OpenTelemetry，追踪 CSI 数据从采集到姿态估计的全链路
   - 文件: `main.py`, `services/orchestrator.py`

2. **业务指标**
   - 添加姿态估计准确率、延迟分布等业务指标
   - 文件: `services/metrics.py`

3. **健康检查细化**
   - 当前健康检查仅检查服务状态，建议添加 CSI 数据新鲜度检查
   - 文件: `services/health_check.py`

---

## 7. 附录

### 7.1 文件清单

**核心文件 (81 个)**:

```
v1/src/
├── __init__.py
├── app.py                    # FastAPI 应用工厂
├── cli.py                    # 命令行接口
├── config.py                 # 配置管理器
├── logger.py                 # 日志配置
├── main.py                   # 主入口
├── api/
│   ├── __init__.py
│   ├── dependencies.py       # 依赖注入
│   ├── main.py               # API 主入口
│   ├── middleware/
│   │   ├── __init__.py
│   │   ├── auth.py           # 认证中间件
│   │   └── rate_limit.py     # 限流中间件
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── health.py         # 健康检查路由
│   │   ├── pose.py           # 姿态估计路由
│   │   └── stream.py         # 流式传输路由
│   └── websocket/
│       ├── __init__.py
│       ├── connection_manager.py  # WebSocket 连接管理
│       └── pose_stream.py         # 姿态流处理器
├── commands/
│   ├── start.py              # 启动命令
│   ├── status.py             # 状态命令
│   └── stop.py               # 停止命令
├── config/
│   ├── __init__.py
│   ├── domains.py            # 领域配置
│   └── settings.py           # 应用设置
├── core/
│   ├── __init__.py
│   ├── csi_processor.py      # CSI 处理器
│   ├── phase_sanitizer.py    # 相位净化器
│   └── router_interface.py   # 路由器接口
├── database/
│   ├── connection.py         # 数据库连接
│   ├── model_types.py        # 自定义字段类型
│   ├── models.py             # 数据模型
│   └── migrations/           # 迁移脚本
├── hardware/
│   ├── __init__.py
│   ├── csi_extractor.py      # CSI 提取器
│   └── router_interface.py   # 路由器接口 (TDD)
├── middleware/
│   ├── auth.py               # 认证中间件
│   ├── cors.py               # CORS 中间件
│   ├── error_handler.py      # 错误处理
│   └── rate_limit.py         # 限流中间件
├── models/
│   ├── __init__.py
│   ├── densepose_head.py     # DensePose 模型
│   └── modality_translation.py  # 模态转换网络
├── sensing/
│   ├── __init__.py
│   ├── backend.py            # 感知后端
│   ├── classifier.py         # 分类器
│   ├── feature_extractor.py  # 特征提取器
│   ├── mac_wifi.swift        # macOS WiFi 工具
│   ├── rssi_collector.py     # RSSI 采集器
│   └── ws_server.py          # WebSocket 感知服务器
├── services/
│   ├── __init__.py
│   ├── hardware_service.py   # 硬件服务
│   ├── health_check.py       # 健康检查服务
│   ├── metrics.py            # 指标服务
│   ├── orchestrator.py       # 服务编排器
│   ├── pose_service.py       # 姿态服务
│   └── stream_service.py     # 流服务
├── tasks/
│   ├── backup.py             # 备份任务
│   ├── cleanup.py            # 清理任务
│   └── monitoring.py         # 监控任务
└── testing/
    ├── __init__.py
    ├── mock_csi_generator.py # CSI 模拟生成器
    └── mock_pose_generator.py # 姿态模拟生成器
```

### 7.2 关键配置项

| 配置项 | 默认值 | 说明 |
|-------|-------|------|
| `APP_NAME` | "WiFi-DensePose API" | 应用名称 |
| `ENVIRONMENT` | "development" | 运行环境 |
| `DATABASE_URL` | None | PostgreSQL 连接 URL |
| `REDIS_URL` | None | Redis 连接 URL |
| `MOCK_HARDWARE` | False | 使用模拟硬件数据 |
| `MOCK_POSE_DATA` | False | 使用模拟姿态数据 |
| `CSI_BUFFER_SIZE` | 1000 | CSI 数据缓冲区大小 |
| `POSE_CONFIDENCE_THRESHOLD` | 0.5 | 姿态检测置信度阈值 |
| `STREAM_FPS` | 30 | 流式传输帧率 |
| `ENABLE_AUTHENTICATION` | True | 启用认证 |
| `ENABLE_RATE_LIMITING` | True | 启用限流 |

---

*文档结束*
