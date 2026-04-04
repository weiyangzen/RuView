# v1/src 目录深度研究文档

## 1. 场景与职责

### 1.1 项目定位
`v1/src` 是 WiFi-DensePose API 的核心源代码目录，实现基于 WiFi CSI (Channel State Information) 信号的人体姿态估计与活动识别系统。该系统通过分析 WiFi 信号的信道状态信息，无需摄像头即可检测人体位置、姿态和活动状态。

### 1.2 核心职责

| 模块 | 职责描述 |
|------|----------|
| **应用入口** (`main.py`, `cli.py`, `app.py`) | 系统启动、CLI 命令接口、FastAPI 应用工厂 |
| **配置管理** (`config/`) | 环境配置、领域配置、设置验证 |
| **核心算法** (`core/`) | CSI 数据处理、相位净化、路由器接口 |
| **感知层** (`sensing/`) | RSSI 数据采集、特征提取、分类器、WebSocket 服务 |
| **服务层** (`services/`) | 服务编排、姿态估计、流服务、硬件服务、健康检查、指标收集 |
| **API 层** (`api/`) | RESTful API、WebSocket 连接管理、路由、中间件 |
| **数据层** (`database/`) | SQLAlchemy 模型、数据库连接管理 |
| **模型层** (`models/`) | PyTorch 神经网络模型 (DensePose、模态转换) |
| **硬件层** (`hardware/`) | CSI 数据提取器、路由器接口 |
| **任务层** (`tasks/`) | 定时清理、监控、备份任务 |
| **命令层** (`commands/`) | 启动、停止、状态命令 |

### 1.3 运行模式
- **Server 模式**: 通过 uvicorn 运行 FastAPI 应用，提供 HTTP/WebSocket API
- **CLI 模式**: 通过命令行接口管理服务器、数据库、任务
- **感知模式**: 独立的 WebSocket 感知服务器 (`sensing/ws_server.py`)

---

## 2. 功能点目的

### 2.1 CSI 数据处理流程

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   硬件采集       │ -> │   CSI 解析       │ -> │   预处理        │
│  (ESP32/Router) │    │ (ESP32CSIParser)│    │ (CSIProcessor)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                        │
                        ┌─────────────────┐    ┌───────▼─────────┐
                        │   姿态估计       │ <- │   特征提取       │
                        │ (DensePoseHead) │    │ (extract_features)
                        └─────────────────┘    └─────────────────┘
```

### 2.2 姿态估计服务
- **目的**: 从 CSI 数据估计人体姿态
- **输入**: 预处理后的 CSI 振幅/相位数据
- **处理**: 模态转换网络将 CSI 转为视觉特征，DensePose 头输出人体部位分割和 UV 坐标
- **输出**: 人体关键点、边界框、活动分类、置信度分数

### 2.3 感知后端 (Sensing Backend)
- **目的**: 基于 RSSI 的轻量级存在/运动检测
- **能力**: PRESENCE (存在检测)、MOTION (运动检测)
- **不支持**: RESPIRATION、LOCATION、POSE (需要 CSI 硬件)
- **数据流**: RSSI 采集 -> 特征提取 (时域/频域) -> 分类器 -> WebSocket 广播

### 2.4 服务编排
- **目的**: 统一管理所有服务的生命周期
- **服务**: HardwareService、PoseService、StreamService、HealthCheckService、MetricsService
- **功能**: 初始化、启动、停止、健康检查、指标收集

### 2.5 实时流服务
- **目的**: 通过 WebSocket 向客户端推送实时数据
- **数据类型**: 姿态数据、CSI 数据、系统状态、事件
- **功能**: 客户端连接管理、订阅过滤、心跳检测

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 数据 (`hardware/csi_extractor.py`)
```python
@dataclass
class CSIData:
    timestamp: datetime       # 采集时间戳
    amplitude: np.ndarray     # 振幅矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray         # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float          # 载波频率 (Hz)
    bandwidth: float          # 带宽 (Hz)
    num_subcarriers: int      # 子载波数量
    num_antennas: int         # 天线数量
    snr: float                # 信噪比 (dB)
    metadata: Dict[str, Any]  # 元数据
```

#### 3.1.2 RSSI 样本 (`sensing/rssi_collector.py`)
```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float          # UNIX 时间戳
    rssi_dbm: float           # 信号强度 (dBm)
    noise_dbm: float          # 噪声底 (dBm)
    link_quality: float       # 链路质量 (0-1)
    tx_bytes: int             # 发送字节数
    rx_bytes: int             # 接收字节数
    retry_count: int          # 重试计数
    interface: str            # 接口名称
```

#### 3.1.3 RSSI 特征 (`sensing/feature_extractor.py`)
```python
@dataclass
class RssiFeatures:
    # 时域特征
    mean: float = 0.0
    variance: float = 0.0
    std: float = 0.0
    skewness: float = 0.0
    kurtosis: float = 0.0
    range: float = 0.0
    iqr: float = 0.0
    
    # 频域特征
    dominant_freq_hz: float = 0.0
    breathing_band_power: float = 0.0   # 0.1-0.5 Hz (呼吸频段)
    motion_band_power: float = 0.0      # 0.5-3.0 Hz (运动频段)
    total_spectral_power: float = 0.0
    
    # 变点检测
    change_points: List[int] = field(default_factory=list)
    n_change_points: int = 0
```

#### 3.1.4 数据库模型 (`database/models.py`)
- **Device**: WiFi 设备信息 (路由器、传感器)
- **Session**: 数据采集会话
- **CSIData**: CSI 原始数据 (振幅、相位数组)
- **PoseDetection**: 姿态检测结果
- **SystemMetric**: 系统指标
- **AuditLog**: 审计日志

### 3.2 关键流程

#### 3.2.1 CSI 处理流水线 (`core/csi_processor.py`)
```python
async def process_csi_data(csi_data: CSIData) -> HumanDetectionResult:
    # 1. 预处理: 去噪、加窗、归一化
    preprocessed = preprocess_csi_data(csi_data)
    
    # 2. 特征提取: 振幅统计、相位差、相关矩阵、多普勒特征
    features = extract_features(preprocessed)
    
    # 3. 人体检测: 运动分析、置信度计算、时序平滑
    detection = detect_human_presence(features)
    
    return detection
```

#### 3.2.2 相位净化流程 (`core/phase_sanitizer.py`)
```python
def sanitize_phase(phase_data: np.ndarray) -> np.ndarray:
    # 1. 相位解缠绕 (unwrap): 消除 2π 跳变
    unwrapped = unwrap_phase(phase_data)
    
    # 2. 异常值移除: Z-score 检测 + 线性插值
    cleaned = remove_outliers(unwrapped)
    
    # 3. 平滑处理: 移动平均
    smoothed = smooth_phase(cleaned)
    
    # 4. 噪声滤波: 低通滤波 (Butterworth)
    filtered = filter_noise(smoothed)
    
    return filtered
```

#### 3.2.3 RSSI 采集流程 (`sensing/rssi_collector.py`)
```python
# 平台适配采集器
LinuxWifiCollector    -> /proc/net/wireless + iw dev station dump
WindowsWifiCollector  -> netsh wlan show interfaces
MacosWifiCollector    -> Swift CoreWLAN 工具
SimulatedCollector    -> 确定性合成信号
Esp32UdpCollector     -> UDP 5005 端口 ADR-018 二进制帧
```

#### 3.2.4 WebSocket 连接管理 (`api/websocket/connection_manager.py`)
```python
class ConnectionManager:
    # 连接索引结构
    connections: Dict[str, WebSocketConnection]           # client_id -> connection
    connections_by_type: Dict[str, Set[str]]              # stream_type -> client_ids
    connections_by_zone: Dict[str, Set[str]]              # zone_id -> client_ids
    
    # 核心操作
    async def connect(websocket, stream_type, zone_ids) -> str
    async def disconnect(client_id) -> bool
    async def broadcast(data, stream_type=None, zone_ids=None) -> int
    async def send_to_client(client_id, data) -> bool
```

### 3.3 协议与格式

#### 3.3.1 ADR-018 二进制帧格式 (ESP32 CSI)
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
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes, signed i8)
```

#### 3.3.2 WebSocket 消息格式
```json
{
  "type": "sensing_update",
  "timestamp": 1234567890.123,
  "source": "esp32",
  "nodes": [...],
  "features": {
    "mean_rssi": -50.5,
    "variance": 2.3,
    "motion_band_power": 0.15,
    "breathing_band_power": 0.08
  },
  "classification": {
    "motion_level": "active",
    "presence": true,
    "confidence": 0.85
  },
  "signal_field": {
    "grid_size": [20, 1, 20],
    "values": [...]
  }
}
```

### 3.4 神经网络架构

#### 3.4.1 DensePose Head (`models/densepose_head.py`)
```python
DensePoseHead(
    input_channels=256,
    num_body_parts=24,      # 人体部位数量
    num_uv_coordinates=2,   # UV 坐标维度
    hidden_channels=[128, 64],
    use_fpn=True,           # 特征金字塔网络
    output_stride=4
)

# 输出
{
    'segmentation': (batch, num_parts+1, H, W),  # 部位分割 logits
    'uv_coordinates': (batch, 2, H, W)           # UV 坐标 (0-1)
}
```

#### 3.4.2 模态转换网络 (`models/modality_translation.py`)
```python
ModalityTranslationNetwork(
    input_channels=64,       # CSI 数据通道
    hidden_channels=[128, 256, 512],
    output_channels=256,     # 视觉特征通道
    use_attention=True,      # 多头注意力
    attention_heads=8
)

# 架构: Encoder (Conv2d + BatchNorm + ReLU) -> Attention -> Decoder (ConvTranspose2d)
```

---

## 4. 关键代码路径与文件引用

### 4.1 启动流程
```
main.py:run() -> main.py:main()
  -> config/settings.py:get_settings()
  -> logger.py:setup_logging()
  -> services/orchestrator.py:ServiceOrchestrator.initialize()
    -> services/health_check.py:HealthCheckService.initialize()
    -> services/metrics.py:MetricsService.initialize()
    -> services/hardware_service.py:HardwareService.initialize()
    -> services/pose_service.py:PoseService.initialize()
    -> services/stream_service.py:StreamService.initialize()
  -> app.py:create_app()
    -> app.py:setup_middleware()
    -> app.py:setup_routers()
  -> uvicorn.Server.serve()
```

### 4.2 API 请求处理
```
api/routers/pose.py:get_current_pose_estimation()
  -> api/dependencies.py:get_pose_service()
  -> services/pose_service.py:estimate_poses()
    -> services/pose_service.py:_process_csi()
      -> core/csi_processor.py:process_csi_data()
    -> services/pose_service.py:_estimate_poses()
      -> models/modality_translation.py:forward()
      -> models/densepose_head.py:forward()
```

### 4.3 WebSocket 流处理
```
api/routers/stream.py:websocket_pose_stream()
  -> api/websocket/connection_manager.py:connect()
  -> api/websocket/pose_stream.py:PoseStreamHandler.start_streaming()
    -> api/websocket/pose_stream.py:_stream_loop()
      -> services/pose_service.py:get_current_pose_data()
      -> api/websocket/connection_manager.py:broadcast()
```

### 4.4 感知流水线
```
sensing/ws_server.py:SensingWebSocketServer.run()
  -> sensing/ws_server.py:_create_collector()
    -> sensing/rssi_collector.py:create_collector()  # 平台检测
  -> sensing/rssi_collector.py:LinuxWifiCollector.start()
    -> _sample_loop() -> _read_sample()
  -> sensing/feature_extractor.py:extract()
    -> _compute_time_domain() -> _compute_frequency_domain()
  -> sensing/classifier.py:classify()
  -> sensing/ws_server.py:_broadcast()
```

### 4.5 数据库操作
```
database/connection.py:DatabaseManager.initialize()
  -> _initialize_postgresql() / _initialize_sqlite_fallback()
  -> _initialize_redis()
  
database/models.py  # SQLAlchemy 模型定义
  -> Base = declarative_base()
  -> Device, Session, CSIData, PoseDetection, SystemMetric, AuditLog
```

### 4.6 定时任务
```
tasks/cleanup.py:CleanupManager.run_all_tasks()
  -> OldCSIDataCleanup.execute()
  -> OldPoseDetectionCleanup.execute()
  -> OldMetricsCleanup.execute()
  -> OldAuditLogCleanup.execute()
  -> OrphanedSessionCleanup.execute()
  -> InvalidDataCleanup.execute()

tasks/monitoring.py:MonitoringManager.run_all_tasks()
  -> SystemResourceMonitoring.collect_metrics()  # psutil
  -> DatabaseMonitoring.collect_metrics()
  -> ApplicationMonitoring.collect_metrics()
  -> PerformanceMonitoring.collect_metrics()

tasks/backup.py:BackupManager.run_all_tasks()
  -> DatabaseBackup.execute_backup()      # pg_dump
  -> ConfigurationBackup.execute_backup() # tar
  -> DataExportBackup.execute_backup()    # JSON gzip
  -> LogsBackup.execute_backup()          # tar
```

---

## 5. 依赖与外部交互

### 5.1 核心依赖

| 依赖 | 用途 | 版本约束 |
|------|------|----------|
| **fastapi** | Web 框架、API 路由 | >=0.100.0 |
| **uvicorn** | ASGI 服务器 | >=0.23.0 |
| **sqlalchemy[asyncio]** | ORM、数据库操作 | >=2.0.0 |
| **asyncpg** | PostgreSQL 异步驱动 | >=0.28.0 |
| **redis** | 缓存、消息队列 | >=4.6.0 |
| **pydantic** | 数据验证、设置管理 | >=2.0.0 |
| **pydantic-settings** | 环境变量配置 | >=2.0.0 |
| **torch** | 深度学习推理 | >=2.0.0 |
| **numpy** | 数值计算 | >=1.24.0 |
| **scipy** | 信号处理 (FFT、滤波) | >=1.11.0 |
| **psutil** | 系统监控 | >=5.9.0 |
| **websockets** | WebSocket 服务 | >=11.0 |
| **click** | CLI 框架 | >=8.1.0 |

### 5.2 外部系统交互

#### 5.2.1 数据库
- **PostgreSQL**: 主数据库，存储 CSI 数据、姿态检测结果、系统指标
- **SQLite**: 降级方案，当 PostgreSQL 不可用时使用
- **Redis**: 缓存、速率限制、会话存储

#### 5.2.2 硬件接口
- **ESP32**: UDP 5005 端口接收 ADR-018 二进制 CSI 帧
- **Linux WiFi**: `/proc/net/wireless` + `iw dev station dump`
- **Windows WiFi**: `netsh wlan show interfaces`
- **macOS WiFi**: Swift CoreWLAN 工具 (`mac_wifi.swift`)

#### 5.2.3 外部命令
- `pg_dump`: 数据库备份
- `tar`: 配置和日志归档
- `swiftc`: 编译 macOS WiFi 工具

### 5.3 配置依赖
```
环境变量 -> config/settings.py:Settings (Pydantic)
  -> .env 文件 (可选)
  -> 环境特定覆盖
  
domains.py:DomainConfig  # 领域配置
  -> ZoneConfig: 检测区域配置
  -> RouterConfig: 路由器配置
  -> PoseModelConfig: 姿态模型配置
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 硬件依赖风险
| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| ESP32 CSI 数据不可用 | 无法获取真实 CSI 数据 | SimulatedCollector 降级 |
| 路由器 SSH 连接失败 | 无法从路由器采集 CSI | mock_mode 支持 |
| 平台不支持 (Windows/macOS) | RSSI 采集受限 | 平台特定采集器实现 |
| Swift 编译器未安装 | macOS WiFi 采集失败 | 自动检测并回退到模拟 |

#### 6.1.2 性能风险
| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| CSI 数据量过大 | 内存/存储压力 | 批量清理任务、数据保留策略 |
| 高并发 WebSocket 连接 | 服务器负载过高 | 连接数限制、心跳检测 |
| PyTorch 推理延迟 | 实时性下降 | GPU 加速、模型量化 |
| 数据库连接池耗尽 | 请求失败 | 连接池配置、降级到 SQLite |

#### 6.1.3 安全风险
| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| JWT 认证未配置 | 未授权访问 | 强制认证配置检查 |
| 敏感配置泄露 | 安全漏洞 | 配置脱敏 (dev/config 端点) |
| WebSocket 无认证 | 数据泄露 | token 验证机制 |

### 6.2 边界条件

#### 6.2.1 数据边界
- **CSI 数据**: 最大历史 500 帧 (`csi_max_history_size`)
- **RSSI 缓冲区**: 120 秒 (`buffer_seconds`)
- **WebSocket 缓冲区**: 100 帧 (`stream_buffer_size`)
- **清理批次**: 1000 条记录 (`cleanup_batch_size`)

#### 6.2.2 配置边界
- **Stream FPS**: 1-60 fps
- **置信度阈值**: 0.0-1.0
- **检测人数上限**: 50 人
- **查询时间范围**: 最大 7 天

#### 6.2.3 网络边界
- **WebSocket 超时**: 300 秒
- **Ping 间隔**: 60 秒
- **速率限制**: 100 请求/小时 (匿名), 1000 请求/小时 (认证)

### 6.3 改进建议

#### 6.3.1 架构改进
1. **微服务拆分**: 将感知层、姿态估计、数据存储拆分为独立服务
2. **消息队列**: 引入 Redis Streams / Kafka 解耦数据采集与处理
3. **边缘计算**: 在 ESP32/路由器端进行初步特征提取，减少传输带宽
4. **模型优化**: 量化 (INT8)、剪枝、知识蒸馏降低推理延迟

#### 6.3.2 功能增强
1. **多房间支持**: 完善 Zone/Router 关联，支持跨房间定位
2. **活动识别**: 扩展分类器支持更多活动类型 (跌倒检测、手势识别)
3. **历史回放**: 支持 CSI 数据回放用于调试和模型训练
4. **可视化界面**: 开发 Web UI 替代命令行管理

#### 6.3.3 可靠性提升
1. **断点续传**: CSI 数据流支持断点续传
2. **数据校验**: 增加 CRC/校验和确保 CSI 数据完整性
3. **自动恢复**: 硬件连接断开后自动重连
4. **健康检查**: 更细粒度的服务健康检查指标

#### 6.3.4 安全加固
1. **TLS/SSL**: WebSocket 和 API 支持 TLS 加密
2. **API 密钥**: 支持 API Key 认证方式
3. **审计日志**: 完善审计日志记录所有敏感操作
4. **数据加密**: 敏感配置和数据库字段加密存储

#### 6.3.5 测试覆盖
1. **单元测试**: 为核心算法 (CSI 处理、特征提取) 增加单元测试
2. **集成测试**: API 端到端测试、WebSocket 压力测试
3. **硬件测试**: ESP32 数据注入测试框架
4. **性能测试**: 基准测试、负载测试、内存泄漏检测

---

## 7. 附录

### 7.1 文件清单

```
v1/src/
├── __init__.py
├── main.py                    # 应用入口
├── cli.py                     # 命令行接口
├── app.py                     # FastAPI 应用工厂
├── config.py                  # 配置管理器
├── logger.py                  # 日志配置
│
├── api/
│   ├── main.py               # API 主模块
│   ├── dependencies.py       # 依赖注入
│   ├── middleware/           # 中间件
│   ├── routers/              # API 路由
│   │   ├── health.py
│   │   ├── pose.py
│   │   └── stream.py
│   └── websocket/            # WebSocket
│       ├── connection_manager.py
│       └── pose_stream.py
│
├── commands/                 # CLI 命令
│   ├── start.py
│   ├── stop.py
│   └── status.py
│
├── config/                   # 配置模块
│   ├── settings.py          # Pydantic 设置
│   └── domains.py           # 领域配置
│
├── core/                     # 核心算法
│   ├── csi_processor.py     # CSI 处理
│   ├── phase_sanitizer.py   # 相位净化
│   └── router_interface.py  # 路由器接口
│
├── database/                 # 数据层
│   ├── connection.py        # 连接管理
│   ├── models.py            # SQLAlchemy 模型
│   └── migrations/          # 数据库迁移
│
├── hardware/                 # 硬件接口
│   └── csi_extractor.py     # CSI 提取器
│
├── middleware/               # 中间件
│   ├── auth.py
│   ├── cors.py
│   ├── error_handler.py
│   └── rate_limit.py
│
├── models/                   # 神经网络
│   ├── densepose_head.py    # DensePose 头
│   └── modality_translation.py  # 模态转换
│
├── sensing/                  # 感知层
│   ├── backend.py           # 感知后端
│   ├── classifier.py        # 分类器
│   ├── feature_extractor.py # 特征提取
│   ├── rssi_collector.py    # RSSI 采集
│   └── ws_server.py         # WebSocket 服务
│
├── services/                 # 服务层
│   ├── orchestrator.py      # 服务编排
│   ├── pose_service.py      # 姿态服务
│   ├── stream_service.py    # 流服务
│   ├── hardware_service.py  # 硬件服务
│   ├── health_check.py      # 健康检查
│   └── metrics.py           # 指标收集
│
├── tasks/                    # 定时任务
│   ├── cleanup.py           # 清理任务
│   ├── monitoring.py        # 监控任务
│   └── backup.py            # 备份任务
│
└── testing/                  # 测试工具
    ├── mock_csi_generator.py
    └── mock_pose_generator.py
```

### 7.2 关键配置项

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `wifi_interface` | wlan0 | WiFi 接口名 |
| `csi_buffer_size` | 1000 | CSI 缓冲区大小 |
| `csi_sampling_rate` | 1000 | CSI 采样率 (Hz) |
| `pose_confidence_threshold` | 0.5 | 姿态检测置信度阈值 |
| `stream_fps` | 30 | 流输出帧率 |
| `enable_database_failsafe` | True | 数据库降级开关 |
| `enable_redis_failsafe` | True | Redis 降级开关 |
| `mock_hardware` | False | 模拟硬件模式 |
| `mock_pose_data` | False | 模拟姿态数据模式 |

---

*文档生成时间: 2026-04-05*
*研究范围: v1/src 目录下的所有 Python 源代码*
*研究深度: 代码级分析，包含数据结构、算法流程、依赖关系*
