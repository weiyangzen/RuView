# WiFi-DensePose 模块研究报告

> 研究范围：`wifi_densepose/` 目录及其核心依赖 `v1/` 目录
> 研究日期：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`wifi_densepose` 是项目的 **Python Facade 入口模块**，提供高层 API 封装，使外部用户能够以极简接口使用 WiFi-DensePose 系统。实际核心实现位于 `v1/` 目录。

### 1.2 核心职责

| 层级 | 职责描述 |
|------|----------|
| **Facade 层** (`wifi_densepose/__init__.py`) | 提供 `WiFiDensePose` 类作为统一入口，封装底层复杂性 |
| **服务编排层** (`v1/src/services/`) | 管理硬件服务、姿态服务、流服务的生命周期与协调 |
| **核心处理层** (`v1/src/core/`) | CSI 数据处理、相位清洗、路由器接口管理 |
| **模型层** (`v1/src/models/`) | DensePose 头部网络、模态转换网络（PyTorch 实现） |
| **硬件抽象层** (`v1/src/hardware/`) | CSI 数据提取器，支持 ESP32 和路由器硬件 |
| **API 层** (`v1/src/api/`) | FastAPI 实现的 RESTful API 和 WebSocket 流服务 |

### 1.3 典型使用场景

```python
# 场景1：快速启动系统
from wifi_densepose import WiFiDensePose
system = WiFiDensePose()
system.start()
poses = system.get_latest_poses()
system.stop()

# 场景2：上下文管理器
with WiFiDensePose() as system:
    poses = system.get_latest_poses()

# 场景3：直接访问底层服务（通过 v1/src）
from src.api.main import app  # FastAPI 应用实例
```

---

## 2. 功能点目的

### 2.1 功能架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                     WiFiDensePose (Facade)                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                  ServiceOrchestrator                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │HardwareService│  │ PoseService  │  │ StreamService│          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
└─────────┼─────────────────┼─────────────────┼──────────────────┘
          │                 │                 │
    ┌─────▼─────┐    ┌─────▼─────┐    ┌─────▼─────┐
    │CSIExtractor│    │CSIProcessor│    │WebSocket  │
    │(Hardware)  │    │(Core)      │    │Connection │
    └───────────┘    └─────┬─────┘    │Manager    │
                           │          └───────────┘
                    ┌──────▼──────┐
                    │ DensePoseHead│
                    │ModalityTrans │
                    └─────────────┘
```

### 2.2 核心功能点

| 功能模块 | 目的 | 关键能力 |
|----------|------|----------|
| **CSI 数据采集** | 从 WiFi 硬件获取信道状态信息 | 支持 ESP32（文本/二进制格式）、Atheros 路由器 |
| **CSI 数据处理** | 清洗、特征提取、人体检测 | 噪声过滤、相位解卷绕、多普勒特征提取 |
| **模态转换** | 将 CSI 数据映射到视觉特征空间 | 编码器-解码器架构，支持注意力机制 |
| **姿态估计** | 生成人体关键点和 DensePose UV 坐标 | 17 个 COCO 格式关键点，身体部位分割 |
| **实时流服务** | WebSocket 推送姿态数据 | 30fps 配置，支持区域过滤 |
| **系统监控** | 健康检查、指标收集 | 后台任务轮询，可配置告警 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据处理流水线

```python
# 文件：v1/src/core/csi_processor.py
# 类：CSIProcessor

# 处理流程：
1. preprocess_csi_data()
   ├── _remove_noise()          # 基于阈值的噪声过滤
   ├── _apply_windowing()       # Hamming 窗减少频谱泄漏
   └── _normalize_amplitude()   # 单位方差归一化

2. extract_features()
   ├── _extract_amplitude_features()   # 幅度均值/方差
   ├── _extract_phase_features()       # 子载波间相位差
   ├── _extract_correlation_features() # 天线间相关性矩阵
   └── _extract_doppler_features()     # 时序相位 FFT

3. detect_human_presence()
   ├── _analyze_motion_patterns()      # 运动分数计算
   ├── _calculate_detection_confidence() # 多指标融合
   └── _apply_temporal_smoothing()     # 指数移动平均
```

#### 3.1.2 姿态估计流水线

```python
# 文件：v1/src/services/pose_service.py
# 类：PoseService

async def _estimate_poses(csi_data, metadata):
    # 1. CSI -> Tensor
    csi_tensor = torch.from_numpy(csi_data).float()
    
    # 2. 模态转换 (CSI -> 视觉特征)
    visual_features = self.modality_translator(csi_tensor)
    #    网络结构：v1/src/models/modality_translation.py
    #    - 编码器：Conv2d + BatchNorm + ReLU + Dropout
    #    - 注意力：MultiheadAttention (可选)
    #    - 解码器：ConvTranspose2d 上采样
    
    # 3. DensePose 估计
    pose_outputs = self.densepose_model(visual_features)
    #    网络结构：v1/src/models/densepose_head.py
    #    - 共享卷积层
    #    - 分割头：身体部位分类
    #    - UV 回归头：表面坐标回归
    
    # 4. 输出解析
    return _parse_pose_outputs(pose_outputs)
```

#### 3.1.3 服务生命周期管理

```python
# 文件：v1/src/services/orchestrator.py
# 类：ServiceOrchestrator

async def initialize():
    # 1. 核心服务初始化
    - HealthCheckService.initialize()
    - MetricsService.initialize()
    
    # 2. 应用服务初始化
    - HardwareService.initialize()  # 连接路由器/ESP32
    - PoseService.initialize()      # 加载神经网络模型
    - StreamService.initialize()    # 准备 WebSocket
    
    # 3. PoseStreamHandler 初始化
    - 绑定 connection_manager + pose_service + stream_service

async def start():
    # 1. 启动所有服务
    # 2. 启动后台任务
    - _health_check_loop()          # 定期健康检查
    - _metrics_collection_loop()    # 指标收集
    - pose_stream_handler.start_streaming()  # 实时流

async def shutdown():
    # 1. 取消后台任务
    # 2. 停止流处理
    # 3. 关闭连接管理器
    # 4. 反向关闭所有服务
```

### 3.2 关键数据结构

#### 3.2.1 CSI 数据格式

```python
# 文件：v1/src/hardware/csi_extractor.py
@dataclass
class CSIData:
    timestamp: datetime          # 采样时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float             # 载波频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量 (典型值: 56/64/114/242)
    num_antennas: int            # 天线数量 (典型值: 3/4)
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 扩展元数据

# ESP32 二进制帧格式 (ADR-018)
# Offset  Size  Field
# 0       4     Magic: 0xC5110001 (LE)
# 4       1     Node ID
# 5       1     Number of antennas
# 6       2     Number of subcarriers (LE u16)
# 8       4     Frequency MHz (LE u32)
# 12      4     Sequence number (LE u32)
# 16      1     RSSI (i8)
# 17      1     Noise floor (i8)
# 18      2     Reserved
# 20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)
```

#### 3.2.2 姿态检测结果格式

```python
# 文件：v1/src/services/pose_service.py
# 输出格式：
{
    "person_id": str,           # 人员唯一标识
    "confidence": float,        # 检测置信度 [0, 1]
    "keypoints": [              # 17 个 COCO 格式关键点
        {"name": str, "x": float, "y": float, "confidence": float}
    ],
    "bounding_box": {           # 归一化边界框
        "x": float, "y": float, 
        "width": float, "height": float
    },
    "activity": str,            # 活动类型 (standing/sitting/walking/lying)
    "timestamp": datetime
}
```

#### 3.2.3 配置数据结构

```python
# 文件：v1/src/config/settings.py
class Settings(BaseSettings):
    # 服务器配置
    host: str = "0.0.0.0"
    port: int = 8000
    
    # CSI 处理配置
    csi_sampling_rate: int = 1000      # Hz
    csi_window_size: int = 512
    csi_overlap: float = 0.5
    csi_noise_threshold: float = 0.1
    csi_human_detection_threshold: float = 0.8
    
    # 姿态估计配置
    pose_confidence_threshold: float = 0.5
    pose_processing_batch_size: int = 32
    pose_max_persons: int = 10
    
    # 流配置
    stream_fps: int = 30
    stream_buffer_size: int = 100
    
    # 功能开关
    mock_hardware: bool = False
    mock_pose_data: bool = False
    enable_real_time_processing: bool = True
```

### 3.3 协议与命令

#### 3.3.1 REST API 端点

```
文件：v1/src/api/routers/pose.py

GET  /api/v1/pose/current          # 获取当前姿态估计
POST /api/v1/pose/analyze          # 触发姿态分析
GET  /api/v1/pose/zones/{id}/occupancy  # 区域 occupancy
GET  /api/v1/pose/zones/summary    # 所有区域汇总
POST /api/v1/pose/historical       # 历史数据查询
GET  /api/v1/pose/activities       # 最近活动
POST /api/v1/pose/calibrate        # 系统校准
GET  /api/v1/pose/calibration/status
GET  /api/v1/pose/stats            # 统计信息
```

#### 3.3.2 WebSocket 协议

```python
# 文件：v1/src/api/websocket/connection_manager.py
# 文件：v1/src/api/websocket/pose_stream.py

# 连接建立
ws = new WebSocket("ws://host:port/ws/stream")

# 客户端订阅消息
{
    "type": "subscribe",
    "stream_types": ["pose_data"],
    "zone_ids": ["zone_1", "zone_2"],
    "min_confidence": 0.5,
    "max_fps": 30
}

# 服务器推送消息
{
    "type": "pose_data",
    "timestamp": "2026-04-05T05:38:00Z",
    "zone_id": "zone_1",
    "data": {
        "pose": {"persons": [...], "count": 2},
        "confidence": 0.85,
        "activity": "walking"
    }
}

# 心跳消息
{"type": "heartbeat", "active_connections": 5}
```

#### 3.3.3 配置加载协议

```python
# 文件：v1/src/config/domains.py

# 区域配置
@dataclass
class ZoneConfig:
    zone_id: str
    name: str
    zone_type: ZoneType  # ROOM/HALLWAY/ENTRANCE/...
    x_min/max, y_min/max, z_min/max  # 物理边界（米）
    primary_router: str
    secondary_routers: List[str]
    confidence_threshold: float
    max_persons: int

# 路由器配置
@dataclass
class RouterConfig:
    router_id: str
    ip_address: str
    mac_address: str
    interface: str = "wlan0"
    csi_enabled: bool
    csi_rate: int  # Hz
    csi_subcarriers: int
    antenna_count: int
    x/y/z_position: float  # 空间位置
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口与 Facade

| 文件 | 职责 |
|------|------|
| `wifi_densepose/__init__.py` | 高层 Facade，提供 `WiFiDensePose` 类 |

### 4.2 服务层

| 文件 | 类 | 职责 |
|------|-----|------|
| `v1/src/services/orchestrator.py` | `ServiceOrchestrator` | 服务生命周期管理、编排 |
| `v1/src/services/pose_service.py` | `PoseService` | 姿态估计服务、API 端点实现 |
| `v1/src/services/hardware_service.py` | `HardwareService` | 硬件接口管理、数据采集 |
| `v1/src/services/stream_service.py` | `StreamService` | WebSocket 流服务 |
| `v1/src/services/health_check.py` | `HealthCheckService` | 健康检查 |
| `v1/src/services/metrics.py` | `MetricsService` | 指标收集 |

### 4.3 核心处理层

| 文件 | 类 | 职责 |
|------|-----|------|
| `v1/src/core/csi_processor.py` | `CSIProcessor` | CSI 数据处理流水线 |
| `v1/src/core/phase_sanitizer.py` | `PhaseSanitizer` | 相位数据清洗 |
| `v1/src/core/router_interface.py` | `RouterInterface` | 路由器连接管理 |

### 4.4 模型层

| 文件 | 类 | 职责 |
|------|-----|------|
| `v1/src/models/densepose_head.py` | `DensePoseHead` | DensePose 头部网络 |
| `v1/src/models/modality_translation.py` | `ModalityTranslationNetwork` | CSI->视觉模态转换 |

### 4.5 硬件抽象层

| 文件 | 类 | 职责 |
|------|-----|------|
| `v1/src/hardware/csi_extractor.py` | `CSIExtractor` | CSI 数据提取器 |
| `v1/src/hardware/csi_extractor.py` | `ESP32CSIParser` | ESP32 文本格式解析 |
| `v1/src/hardware/csi_extractor.py` | `ESP32BinaryParser` | ESP32 二进制格式解析 |
| `v1/src/hardware/csi_extractor.py` | `RouterCSIParser` | 路由器 CSI 解析 |

### 4.6 API 层

| 文件 | 职责 |
|------|------|
| `v1/src/api/main.py` | FastAPI 应用实例、生命周期管理 |
| `v1/src/api/dependencies.py` | 依赖注入、认证、权限检查 |
| `v1/src/api/routers/pose.py` | 姿态估计 REST API |
| `v1/src/api/routers/stream.py` | 流服务 REST API |
| `v1/src/api/routers/health.py` | 健康检查 API |
| `v1/src/api/websocket/connection_manager.py` | WebSocket 连接管理 |
| `v1/src/api/websocket/pose_stream.py` | 姿态流处理器 |

### 4.7 配置层

| 文件 | 职责 |
|------|------|
| `v1/src/config/settings.py` | Pydantic Settings，环境变量配置 |
| `v1/src/config/domains.py` | 区域、路由器、模型配置 |

### 4.8 测试与模拟

| 文件 | 职责 |
|------|------|
| `v1/src/testing/mock_pose_generator.py` | 模拟姿态数据生成 |
| `v1/src/testing/mock_csi_generator.py` | 模拟 CSI 数据生成 |
| `v1/tests/unit/test_*.py` | 单元测试套件 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```toml
# 文件：pyproject.toml

[dependencies]
# Web 框架
fastapi>=0.104.0          # REST API 框架
uvicorn[standard]>=0.24.0 # ASGI 服务器

# 配置管理
pydantic>=2.5.0           # 数据验证
pydantic-settings>=2.1.0  # 环境变量配置

# 数据库
sqlalchemy>=2.0.0         # ORM
alembic>=1.13.0           # 数据库迁移
asyncpg>=0.29.0           # PostgreSQL 异步驱动

# 缓存
redis>=5.0.0              # Redis 客户端

# 深度学习
torch>=2.1.0              # PyTorch
torchvision>=0.16.0       # 视觉模型

# 科学计算
numpy>=1.24.0             # 数值计算
scipy>=1.11.0             # 信号处理
scikit-learn>=1.3.0       # 机器学习工具

# 图像处理
opencv-python>=4.8.0      # OpenCV
pillow>=10.0.0            # 图像处理

# 网络与硬件
scapy>=2.5.0              # 网络包处理
paramiko>=3.3.0           # SSH 连接路由器
pyserial>=3.5             # 串口通信

# 任务队列
celery>=5.3.0             # 后台任务

# 监控
prometheus-client>=0.19.0 # 指标导出
```

### 5.2 内部模块依赖图

```
wifi_densepose/__init__.py
    └── imports: v1/src/services/orchestrator.py
        └── imports: v1/src/config/settings.py
        └── imports: v1/src/services/hardware_service.py
            └── imports: v1/src/core/router_interface.py
            └── imports: v1/src/config/domains.py
        └── imports: v1/src/services/pose_service.py
            └── imports: v1/src/core/csi_processor.py
            └── imports: v1/src/core/phase_sanitizer.py
            └── imports: v1/src/models/densepose_head.py
            └── imports: v1/src/models/modality_translation.py
        └── imports: v1/src/services/stream_service.py
        └── imports: v1/src/api/websocket/connection_manager.py
        └── imports: v1/src/api/websocket/pose_stream.py
```

### 5.3 硬件交互

| 硬件类型 | 交互方式 | 协议/格式 |
|----------|----------|-----------|
| ESP32 | UDP Socket | 文本格式：`CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amp],[phase]` |
| ESP32 | UDP Socket | 二进制格式：ADR-018 规范（Magic: 0xC5110001） |
| Atheros 路由器 | SSH | 通过 paramiko 执行 CSI 提取命令（待实现） |

### 5.4 数据库交互

```python
# 文件：v1/src/database/models.py
# SQLAlchemy 模型定义（待完整实现）

# 主要实体：
- PoseDetection      # 姿态检测结果
- CSISample          # CSI 样本数据
- Zone               # 监控区域
- Router             # 路由器配置
- User               # 用户（认证）
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体风险 | 影响 | 缓解措施 |
|----------|----------|------|----------|
| **硬件依赖** | 真实 CSI 数据采集未完全实现 | 生产环境无法获取真实数据 | 使用 mock 模式开发，需完成 ESP32/路由器固件集成 |
| **模型依赖** | DensePose 模型权重未提供 | 姿态估计无法产生有意义结果 | 需训练或导入预训练权重 |
| **性能风险** | 多普勒特征计算使用缓存机制，可能丢失精度 | 人体运动检测准确性下降 | 调整 `doppler_window` 参数，权衡精度与性能 |
| **并发风险** | WebSocket 连接管理使用全局单例 | 多进程部署时状态不一致 | 使用 Redis 等外部存储共享状态 |
| **安全风险** | JWT 认证未完整实现 | 生产环境存在未授权访问风险 | 完成 JWT 验证逻辑或集成外部 IdP |

### 6.2 边界条件

```python
# 1. CSI 数据维度边界
- 子载波数量：56 (20MHz) / 114 (40MHz) / 242 (80MHz) / 484 (160MHz)
- 天线数量：1-4（典型值 3）
- 采样率：最高 1000Hz

# 2. 姿态估计边界
- 最大检测人数：pose_max_persons（默认 10）
- 置信度阈值：pose_confidence_threshold（默认 0.5）
- 关键点数量：17（COCO 格式）

# 3. 流服务边界
- WebSocket 最大连接数：streaming.max_connections（默认 100）
- 流缓冲区大小：stream_buffer_size（默认 100）
- 流帧率：stream_fps（默认 30，范围 1-60）

# 4. 数据处理边界
- CSI 历史缓冲区：csi_max_history_size（默认 500）
- 多普勒窗口：doppler_window（默认 64）
- 相位滤波最小长度：min_filter_length = 18
```

### 6.3 改进建议

#### 6.3.1 架构改进

| 优先级 | 建议 | 理由 |
|--------|------|------|
| 高 | 实现真实 CSI 数据采集 | 当前仅支持 mock 模式，需完成 ESP32 UDP 接收和路由器 SSH 采集 |
| 高 | 提供预训练模型权重 | 当前 DensePoseHead 和 ModalityTranslationNetwork 为随机初始化 |
| 中 | 引入消息队列（Kafka/RabbitMQ） | 解耦 CSI 采集与处理，提高系统可扩展性 |
| 中 | 实现分布式状态存储 | 使用 Redis 存储 WebSocket 连接状态，支持多实例部署 |
| 低 | 引入模型服务化（TorchServe） | 将姿态估计模型独立部署，支持 GPU 加速和模型版本管理 |

#### 6.3.2 性能优化

```python
# 1. CSI 处理优化
# 当前：_apply_moving_average 使用 Python 循环
# 建议：使用 scipy.ndimage.uniform_filter 或 numba 加速

# 2. 多普勒特征提取优化
# 当前：每次从缓存重建 phase_matrix
# 建议：使用滑动窗口 FFT 算法，避免重复计算

# 3. 模型推理优化
# 当前：单帧推理
# 建议：引入批处理推理，提高 GPU 利用率

# 4. WebSocket 优化
# 当前：JSON 序列化
# 建议：使用 MessagePack 或 protobuf 减少传输开销
```

#### 6.3.3 可观测性改进

```python
# 1. 添加 OpenTelemetry 链路追踪
# 2. 实现 Prometheus 自定义指标
# 3. 添加结构化日志（JSON 格式）
# 4. 实现分布式追踪上下文传递
```

#### 6.3.4 安全加固

```python
# 1. 完成 JWT 验证实现
# 2. 添加 API 速率限制（基于 Redis）
# 3. 实现请求签名验证
# 4. 添加敏感数据脱敏（日志中）
# 5. 实现 WebSocket 连接认证
```

---

## 7. 附录

### 7.1 关键配置示例

```python
# 开发环境配置
settings = Settings(
    environment="development",
    mock_hardware=True,
    mock_pose_data=True,
    enable_authentication=False,
    enable_rate_limiting=False,
    log_level="DEBUG"
)

# 生产环境配置
settings = Settings(
    environment="production",
    mock_hardware=False,
    mock_pose_data=False,
    enable_authentication=True,
    enable_rate_limiting=True,
    secret_key="your-secret-key",
    database_url="postgresql://user:pass@host/db",
    redis_url="redis://host:6379/0"
)
```

### 7.2 测试执行命令

```bash
# 单元测试
cd v1 && python -m pytest tests/unit/ -v

# 集成测试
python -m pytest tests/integration/ -v

# 特定模块测试
python -m pytest tests/unit/test_csi_processor.py -v
python -m pytest tests/unit/test_phase_sanitizer.py -v
```

### 7.3 调试技巧

```python
# 启用详细日志
import logging
logging.basicConfig(level=logging.DEBUG)

# 检查 CSI 数据格式
from src.hardware.csi_extractor import ESP32BinaryParser
parser = ESP32BinaryParser()
csi_data = parser.parse(raw_bytes)
print(f"Amplitude shape: {csi_data.amplitude.shape}")
print(f"Phase shape: {csi_data.phase.shape}")

# 验证模型输出
from src.models.densepose_head import DensePoseHead
model = DensePoseHead(config)
output = model(test_input)
print(f"Segmentation shape: {output['segmentation'].shape}")
print(f"UV coordinates shape: {output['uv_coordinates'].shape}")
```

---

*文档生成时间：2026-04-05*
*研究范围：wifi_densepose/ + v1/src/ 核心代码*
