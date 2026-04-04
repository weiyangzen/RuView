# WiFi-DensePose v1/src 代码研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/src`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

`v1/src` 是 WiFi-DensePose 系统的核心 Python 实现，提供基于 WiFi CSI (Channel State Information) 信号的人体姿态估计 API 服务。系统通过分析 WiFi 信号中的信道状态信息，利用深度学习模型推断人体姿态，无需摄像头即可实现非接触式人体检测与姿态估计。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **CSI 数据采集** | 从 WiFi 路由器/AP 设备采集信道状态信息 |
| **信号处理** | 对原始 CSI 数据进行预处理、相位校正、噪声过滤 |
| **姿态估计** | 通过 DensePose 神经网络模型推断人体姿态 |
| **实时流服务** | 通过 WebSocket 提供实时姿态数据流 |
| **API 服务** | 提供 RESTful API 供外部系统调用 |
| **数据持久化** | 存储 CSI 数据、姿态检测结果、系统指标 |
| **运维管理** | 健康检查、监控、定时清理、备份 |

### 1.3 部署场景

- **开发环境**: 使用 Mock 数据模拟 CSI 和姿态数据
- **测试环境**: 连接 ESP32/路由器采集真实 CSI 数据
- **生产环境**: 多路由器部署，实时姿态估计与监控

---

## 2. 功能点目的

### 2.1 核心功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                        WiFi-DensePose API                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   CSI 采集    │  │  信号处理     │  │    姿态估计          │  │
│  │  (Hardware)  │→ │ (Processor)  │→ │   (DensePose)        │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│         ↓                 ↓                    ↓                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    数据流服务 (Stream)                    │  │
│  │              WebSocket / REST API / 数据库                 │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 功能点详细说明

| 功能点 | 目的 | 关键实现 |
|--------|------|----------|
| **CSI 采集** | 从 WiFi 设备获取信道状态信息 | `hardware/csi_extractor.py`, `core/router_interface.py` |
| **相位校正** | 消除 CSI 相位中的噪声和跳变 | `core/phase_sanitizer.py` |
| **特征提取** | 从 CSI 中提取人体运动特征 | `core/csi_processor.py` |
| **模态转换** | 将 CSI 特征转换为视觉特征空间 | `models/modality_translation.py` |
| **姿态估计** | 生成人体关键点和姿态 | `models/densepose_head.py`, `services/pose_service.py` |
| **实时流** | 向客户端推送实时姿态数据 | `api/websocket/pose_stream.py` |
| **健康检查** | 监控系统各组件状态 | `services/health_check.py`, `api/routers/health.py` |
| **数据清理** | 定期清理过期数据 | `tasks/cleanup.py` |
| **数据备份** | 数据库和配置备份 | `tasks/backup.py` |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据处理流程

```python
# 1. 原始 CSI 数据采集 (csi_extractor.py)
raw_data = await router_interface.get_csi_data()

# 2. 数据解析 (ESP32/Atheros 格式)
csi_data = parser.parse(raw_data)  # CSIData 对象
#    - amplitude: np.ndarray (num_antennas, num_subcarriers)
#    - phase: np.ndarray (num_antennas, num_subcarriers)
#    - frequency, bandwidth, snr, timestamp

# 3. 相位校正 (phase_sanitizer.py)
phase_unwrapped = sanitizer.unwrap_phase(csi_data.phase)
phase_clean = sanitizer.remove_outliers(phase_unwrapped)
phase_smooth = sanitizer.smooth_phase(phase_clean)

# 4. 特征提取 (csi_processor.py)
features = processor.extract_features(csi_data)
#    - amplitude_mean/variance
#    - phase_difference
#    - correlation_matrix
#    - doppler_shift
#    - power_spectral_density

# 5. 人体检测
detection = processor.detect_human_presence(features)
#    - human_detected: bool
#    - confidence: float
#    - motion_score: float
```

#### 3.1.2 姿态估计流程

```python
# 1. CSI 数据预处理
csi_tensor = torch.from_numpy(csi_data).float()

# 2. 模态转换 (CSI → 视觉特征)
visual_features = modality_translator(csi_tensor)
#    Encoder: CSI → latent space
#    Attention: Multi-head self-attention
#    Decoder: latent → visual-like features

# 3. DensePose 推断
pose_outputs = densepose_model(visual_features)
#    - segmentation: 人体部位分割
#    - uv_coordinates: UV 坐标映射

# 4. 后处理
poses = parse_pose_outputs(pose_outputs)
#    - keypoints: 17 个 COCO 格式关键点
#    - bounding_box: 人体边界框
#    - confidence: 检测置信度
#    - activity: 活动分类
```

#### 3.1.3 WebSocket 实时流流程

```python
# 1. 客户端连接
client_id = await connection_manager.connect(
    websocket, stream_type="pose", zone_ids=["zone_1"]
)

# 2. 启动流循环
async def stream_loop():
    while is_streaming:
        pose_data = await pose_service.get_current_pose_data()
        await broadcast_pose_data(pose_data)
        await asyncio.sleep(1.0 / fps)

# 3. 数据广播
await connection_manager.broadcast(
    data={"type": "pose_data", "zone_id": zone_id, "persons": persons},
    stream_type="pose",
    zone_ids=[zone_id]
)
```

### 3.2 数据结构

#### 3.2.1 CSIData (CSI 数据)

```python
@dataclass
class CSIData:
    timestamp: datetime          # 采集时间戳
    amplitude: np.ndarray        # 幅度矩阵 (antennas, subcarriers)
    phase: np.ndarray            # 相位矩阵 (antennas, subcarriers)
    frequency: float             # 载波频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量
    num_antennas: int            # 天线数量
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 元数据
```

#### 3.2.2 CSIFeatures (提取特征)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray       # 平均幅度
    amplitude_variance: np.ndarray   # 幅度方差
    phase_difference: np.ndarray     # 相位差
    correlation_matrix: np.ndarray   # 天线间相关性
    doppler_shift: np.ndarray        # 多普勒频移
    power_spectral_density: np.ndarray  # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 数据库模型 (SQLAlchemy)

| 模型 | 表名 | 核心字段 |
|------|------|----------|
| Device | devices | mac_address, ip_address, status, location |
| Session | sessions | device_id, status, started_at, ended_at |
| CSIData | csi_data | device_id, amplitude[], phase[], frequency, snr |
| PoseDetection | pose_detections | session_id, keypoints, bounding_boxes, confidence |
| SystemMetric | system_metrics | metric_name, value, unit, labels |
| AuditLog | audit_logs | event_type, user_id, resource_type, changes |

### 3.3 协议与接口

#### 3.3.1 CSI 数据格式协议

**ESP32 CSV 格式**:
```
CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amplitude...],[phase...]
CSI_DATA:1234567890,3,56,2400,20,15.5,1.0,2.0,3.0,...,0.5,1.5,2.5,...
```

**ESP32 二进制格式 (ADR-018)**:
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
20      N*2   I/Q pairs (signed i8)
```

#### 3.3.2 REST API 端点

| 端点 | 方法 | 功能 |
|------|------|------|
| `/api/v1/pose/current` | GET | 获取当前姿态估计 |
| `/api/v1/pose/analyze` | POST | 触发姿态分析 |
| `/api/v1/pose/zones/{id}/occupancy` | GET | 获取区域 occupancy |
| `/api/v1/pose/zones/summary` | GET | 获取所有区域摘要 |
| `/api/v1/pose/historical` | POST | 获取历史数据 |
| `/api/v1/pose/calibrate` | POST | 启动校准 |
| `/api/v1/stream/status` | GET | 获取流状态 |
| `/api/v1/stream/start` | POST | 启动流服务 |
| `/api/v1/stream/stop` | POST | 停止流服务 |
| `/health/health` | GET | 健康检查 |
| `/health/ready` | GET | 就绪检查 |
| `/health/metrics` | GET | 系统指标 |

#### 3.3.3 WebSocket 协议

**连接**:
```
ws://host:8000/api/v1/stream/pose?zone_ids=zone1,zone2&min_confidence=0.5
```

**消息类型**:
```json
// 客户端 → 服务器
{"type": "ping"}
{"type": "update_config", "config": {"zone_ids": ["zone_1"]}}

// 服务器 → 客户端
{"type": "connection_established", "client_id": "...", "config": {...}}
{"type": "pose_data", "timestamp": "...", "zone_id": "...", "data": {...}}
{"type": "heartbeat", "timestamp": "...", "active_connections": N}
```

### 3.4 CLI 命令

| 命令 | 功能 |
|------|------|
| `wifi-densepose start` | 启动 API 服务器 |
| `wifi-densepose stop` | 停止服务器 |
| `wifi-densepose status` | 查看状态 |
| `wifi-densepose db init` | 初始化数据库 |
| `wifi-densepose db migrate` | 运行迁移 |
| `wifi-densepose tasks run` | 运行后台任务 |
| `wifi-densepose config show` | 显示配置 |
| `wifi-densepose config validate` | 验证配置 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心模块文件树

```
v1/src/
├── __init__.py              # 包初始化，导出核心组件
├── main.py                  # 应用入口点
├── app.py                   # FastAPI 应用工厂
├── cli.py                   # 命令行接口
├── config.py                # 配置管理器
├── logger.py                # 日志配置
│
├── api/                     # API 层
│   ├── dependencies.py      # 依赖注入
│   ├── routers/
│   │   ├── pose.py          # 姿态估计端点
│   │   ├── stream.py        # 流服务端点
│   │   └── health.py        # 健康检查端点
│   └── websocket/
│       ├── connection_manager.py  # WebSocket 连接管理
│       └── pose_stream.py         # 姿态流处理器
│
├── commands/                # CLI 命令实现
│   ├── start.py             # 启动命令
│   ├── stop.py              # 停止命令
│   └── status.py            # 状态命令
│
├── config/                  # 配置模块
│   ├── settings.py          # Pydantic 设置
│   └── domains.py           # 领域配置
│
├── core/                    # 核心业务逻辑
│   ├── csi_processor.py     # CSI 处理器
│   ├── phase_sanitizer.py   # 相位校正
│   └── router_interface.py  # 路由器接口
│
├── database/                # 数据库层
│   ├── connection.py        # 连接管理
│   ├── models.py            # SQLAlchemy 模型
│   └── model_types.py       # 自定义类型
│
├── hardware/                # 硬件接口
│   └── csi_extractor.py     # CSI 提取器
│
├── middleware/              # 中间件
│   ├── auth.py              # 认证
│   ├── cors.py              # CORS
│   ├── error_handler.py     # 错误处理
│   └── rate_limit.py        # 限流
│
├── models/                  # 神经网络模型
│   ├── densepose_head.py    # DensePose 头部
│   └── modality_translation.py  # 模态转换网络
│
├── services/                # 服务层
│   ├── orchestrator.py      # 服务编排器
│   ├── pose_service.py      # 姿态服务
│   ├── hardware_service.py  # 硬件服务
│   ├── stream_service.py    # 流服务
│   ├── health_check.py      # 健康检查服务
│   └── metrics.py           # 指标服务
│
├── tasks/                   # 后台任务
│   ├── cleanup.py           # 数据清理
│   ├── monitoring.py        # 监控
│   └── backup.py            # 备份
│
└── testing/                 # 测试工具
    ├── mock_csi_generator.py    # Mock CSI 生成器
    └── mock_pose_generator.py   # Mock 姿态生成器
```

### 4.2 关键代码路径

| 功能 | 文件路径 | 关键类/函数 |
|------|----------|-------------|
| CSI 采集 | `hardware/csi_extractor.py` | `CSIExtractor`, `ESP32CSIParser`, `ESP32BinaryParser` |
| 相位校正 | `core/phase_sanitizer.py` | `PhaseSanitizer.unwrap_phase()`, `remove_outliers()`, `smooth_phase()` |
| CSI 处理 | `core/csi_processor.py` | `CSIProcessor.extract_features()`, `detect_human_presence()` |
| 模态转换 | `models/modality_translation.py` | `ModalityTranslationNetwork.encode()`, `decode()` |
| 姿态估计 | `models/densepose_head.py` | `DensePoseHead.forward()`, `post_process_predictions()` |
| 服务编排 | `services/orchestrator.py` | `ServiceOrchestrator.initialize()`, `start()`, `shutdown()` |
| 姿态服务 | `services/pose_service.py` | `PoseService.process_csi_data()`, `estimate_poses()` |
| WebSocket | `api/websocket/connection_manager.py` | `ConnectionManager.connect()`, `broadcast()` |
| 流处理 | `api/websocket/pose_stream.py` | `PoseStreamHandler._stream_loop()` |
| 健康检查 | `services/health_check.py` | `HealthCheckService.perform_health_checks()` |
| 数据清理 | `tasks/cleanup.py` | `CleanupManager.run_all_tasks()` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 类别 | 依赖包 | 用途 |
|------|--------|------|
| Web 框架 | `fastapi`, `uvicorn` | REST API 和 WebSocket 服务 |
| 配置 | `pydantic`, `pydantic-settings` | 配置验证和管理 |
| 数据库 | `sqlalchemy[asyncio]`, `asyncpg`, `aiosqlite` | 异步 ORM 和数据库驱动 |
| 缓存 | `redis` | Redis 客户端 |
| 深度学习 | `torch`, `torchvision` | PyTorch 神经网络 |
| 科学计算 | `numpy`, `scipy` | 数值计算和信号处理 |
| 监控 | `psutil` | 系统资源监控 |
| CLI | `click` | 命令行接口 |
| 日志 | `logging` (标准库) | 结构化日志 |

### 5.2 外部系统交互

| 系统 | 交互方式 | 用途 |
|------|----------|------|
| **WiFi 路由器/AP** | SSH/UDP | 采集 CSI 数据 |
| **PostgreSQL** | SQLAlchemy/asyncpg | 主数据库存储 |
| **SQLite** | aiosqlite | 降级/测试数据库 |
| **Redis** | redis-py | 缓存、会话、限流 |
| **ESP32 设备** | UDP (端口 5005) | 二进制 CSI 数据流 |

### 5.3 配置依赖

```python
# 关键环境变量
DATABASE_URL              # PostgreSQL 连接字符串
REDIS_URL                 # Redis 连接字符串
SECRET_KEY                # JWT 密钥
ROUTER_SSH_PASSWORD       # 路由器 SSH 密码

# 配置文件
.env                      # 环境变量
pyproject.toml           # 项目配置
alembic.ini              # 数据库迁移配置
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **硬件依赖** | 高 | 真实 CSI 数据需要特定硬件 (ESP32/Atheros)，Mock 模式仅用于开发 |
| **模型训练** | 高 | DensePose 模型需要预训练权重，当前实现使用空模型 |
| **数据库降级** | 中 | PostgreSQL 不可用时自动降级到 SQLite，性能受限 |
| **WebSocket 连接泄漏** | 中 | 异常断开时可能遗留僵尸连接 |
| **内存泄漏** | 中 | CSI 历史缓冲区无上限增长风险 |
| **认证缺失** | 高 | JWT 认证框架存在但未实现验证逻辑 |

### 6.2 边界条件

| 边界 | 限制 | 处理策略 |
|------|------|----------|
| CSI 数据速率 | 1000 Hz (ESP32) | 采样率配置 + 缓冲区溢出处理 |
| 并发连接 | 100 (默认) | 连接池限制 + 优雅拒绝 |
| 姿态检测人数 | 10 (默认) | 配置参数 `pose_max_persons` |
| 历史数据保留 | 30 天 (默认) | 定时清理任务 |
| 数据库连接池 | 10 (默认) | SQLAlchemy 连接池管理 |
| WebSocket 消息大小 | 1MB (默认) | 分块传输大消息 |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **微服务拆分**
   - 将 CSI 采集、姿态估计、API 服务拆分为独立服务
   - 使用消息队列 (Redis Streams/Kafka) 解耦

2. **模型服务化**
   - 将 PyTorch 模型部署为独立推理服务 (TorchServe/Triton)
   - 支持 GPU 加速和批量推理

3. **边缘计算**
   - 在 ESP32/路由器端进行初步特征提取
   - 减少网络传输和服务器负载

#### 6.3.2 性能优化

1. **CSI 处理优化**
   - 使用 Numba/Cython 加速信号处理
   - 实现 CSI 数据压缩存储

2. **数据库优化**
   - 对 CSI 数据表进行分区 (按时间)
   - 使用 TimescaleDB 替代 PostgreSQL

3. **缓存策略**
   - 缓存热点区域的姿态结果
   - 使用 Redis 缓存配置和元数据

#### 6.3.3 可靠性增强

1. **容错机制**
   - 实现 CSI 采集断线重连
   - 添加姿态估计降级策略 (降低帧率/精度)

2. **监控告警**
   - 集成 Prometheus/Grafana
   - 添加关键指标告警 (延迟、错误率)

3. **数据完整性**
   - 添加 CSI 数据校验和
   - 实现数据血缘追踪

#### 6.3.4 安全加固

1. **认证授权**
   - 完整实现 JWT 验证
   - 添加 API 密钥支持

2. **数据安全**
   - CSI 数据加密存储
   - WebSocket TLS (wss://)

3. **网络安全**
   - 路由器 SSH 密钥认证
   - 网络隔离和防火墙规则

#### 6.3.5 代码质量

1. **测试覆盖**
   - 添加单元测试 (pytest)
   - 集成测试 (TestContainers)

2. **类型安全**
   - 完善类型注解
   - 启用 mypy 严格模式

3. **文档完善**
   - API 文档 (OpenAPI/Swagger)
   - 架构决策记录 (ADR)

---

## 7. 附录

### 7.1 配置示例

```python
# 最小可用配置
Settings(
    environment="development",
    secret_key="change-me-in-production",
    database_url="sqlite:///./data/wifi_densepose.db",
    mock_hardware=True,      # 开发模式使用 Mock
    mock_pose_data=True,
    enable_authentication=False,
)
```

### 7.2 启动命令

```bash
# 开发模式
python -m src.main

# 生产模式
wifi-densepose start --host 0.0.0.0 --port 8000 --workers 4

# 后台模式
wifi-densepose start --daemon
```

### 7.3 调试技巧

```python
# 启用详细日志
export LOG_LEVEL=DEBUG

# 检查服务状态
wifi-densepose status --detailed

# 验证配置
wifi-densepose config validate

# 手动触发清理
wifi-densepose tasks run --task cleanup
```

---

*文档结束*
