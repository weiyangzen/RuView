# WiFi-DensePose v1 深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1`  
**研究对象**: WiFi-DensePose v1 版本完整系统  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 系统定位

WiFi-DensePose v1 是一个基于 WiFi 信道状态信息 (CSI) 的人体姿态估计与活动识别系统。该系统利用 WiFi 信号在环境中传播时的多径效应，通过分析 CSI 数据来推断人体位置、姿态和活动状态，无需依赖摄像头等视觉传感器。

### 1.2 核心职责

| 职责模块 | 功能描述 |
|---------|---------|
| **CSI 数据采集** | 从 WiFi 路由器/ESP32 设备采集原始 CSI 数据 |
| **信号处理** | 对 CSI 数据进行预处理、特征提取和降噪 |
| **模态转换** | 将 CSI 信号特征转换为视觉特征空间 |
| **姿态估计** | 基于 DensePose 模型进行人体姿态估计 |
| **活动识别** | 识别站立、坐下、行走、躺卧等活动状态 |
| **实时流式传输** | 通过 WebSocket 向客户端推送实时姿态数据 |
| **数据持久化** | 存储 CSI 数据、姿态检测结果和历史记录 |

### 1.3 部署场景

- **智能家居**: 无摄像头的人体存在检测和活动监控
- **医疗健康**: 老年人跌倒检测和日常活动监测
- **安防监控**: 隐私保护型入侵检测
- **办公空间**:  occupancy 检测和空间利用率分析

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 CSI 数据采集层 (`src/hardware/`)

**目的**: 从硬件设备获取原始 CSI 数据

- **ESP32 支持**: 通过 UDP 接收 ESP32 设备发送的二进制 CSI 帧
- **路由器支持**: 通过 SSH 连接支持 CSI 的路由器 (Atheros/Nexmon 固件)
- **数据解析**: 支持文本格式和二进制格式的 CSI 数据解析

#### 2.1.2 信号处理层 (`src/core/`)

**目的**: 清洗和提取 CSI 数据中的有效特征

- **CSIProcessor**: 
  - 噪声过滤 (基于幅度阈值)
  - 加窗处理 (Hamming 窗减少频谱泄漏)
  - 幅度归一化
  - 特征提取 (幅度均值/方差、相位差、相关矩阵、多普勒频移)
  - 人体存在检测

- **PhaseSanitizer**:
  - 相位解卷绕 (unwrap)
  - 异常值检测与插值
  - 平滑处理 (移动平均)
  - 低通滤波 (Butterworth 滤波器)

#### 2.1.3 深度学习模型层 (`src/models/`)

**目的**: 将 CSI 特征转换为人体姿态

- **ModalityTranslationNetwork**:
  - 编码器-解码器架构
  - 将 CSI 数据 (input_channels=64) 转换为视觉特征 (output_channels=256)
  - 支持注意力机制 (MultiheadAttention)
  - 可选 BatchNorm/InstanceNorm/LayerNorm

- **DensePoseHead**:
  - 人体部位分割 (num_body_parts + 1 背景类)
  - UV 坐标回归 (用于 DensePose 表面映射)
  - 共享卷积层 + 分割/回归双分支结构
  - 支持 FPN (Feature Pyramid Network)

#### 2.1.4 服务层 (`src/services/`)

**目的**: 提供高层次的业务逻辑封装

- **PoseService**: 姿态估计服务，协调 CSI 处理、模态转换和模型推理
- **HardwareService**: 硬件管理服务，管理路由器连接和数据采集
- **StreamService**: 流式数据服务
- **HealthCheckService**: 系统健康检查
- **MetricsService**: 指标收集与监控

#### 2.1.5 API 层 (`src/api/`)

**目的**: 对外提供 RESTful API 和 WebSocket 接口

- **REST API** (`routers/pose.py`):
  - `GET /api/v1/pose/current` - 获取当前姿态估计
  - `POST /api/v1/pose/analyze` - 触发姿态分析
  - `GET /api/v1/pose/zones/{zone_id}/occupancy` - 区域 occupancy
  - `POST /api/v1/pose/calibrate` - 系统校准

- **WebSocket** (`websocket/`):
  - 实时姿态数据流
  - 客户端订阅管理
  - 分区广播机制

#### 2.1.6 数据持久化层 (`src/database/`)

**目的**: 数据存储和管理

- **Device**: 设备信息 (路由器/传感器)
- **Session**: 数据采集会话
- **CSIData**: CSI 原始数据 (幅度/相位数组)
- **PoseDetection**: 姿态检测结果
- **SystemMetric**: 系统指标
- **AuditLog**: 审计日志

---

## 3. 具体技术实现

### 3.1 关键数据流

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Hardware  │────▶│   CSI       │────▶│   Modality  │────▶│   DensePose │
│   (Router/  │     │   Processor │     │   Translation│    │   Head      │
│   ESP32)    │     │             │     │   Network   │     │             │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                                  │
                                                                  ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   WebSocket │◀────│   Pose      │◀────│   Feature   │◀────│   Pose      │
│   Clients   │     │   Service   │     │   Extraction│     │   Output    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 CSIData (CSI 数据)

```python
@dataclass
class CSIData:
    timestamp: datetime          # 采集时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float             # 中心频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量 (典型值: 56/64/114/242)
    num_antennas: int            # 天线数量 (典型值: 3)
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 元数据
```

#### 3.2.2 CSIFeatures (CSI 特征)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray       # 幅度均值 (n_subcarriers,)
    amplitude_variance: np.ndarray   # 幅度方差 (n_subcarriers,)
    phase_difference: np.ndarray     # 相位差 (n_subcarriers-1,)
    correlation_matrix: np.ndarray   # 天线间相关矩阵 (n_antennas, n_antennas)
    doppler_shift: np.ndarray        # 多普勒频谱 (64 bins)
    power_spectral_density: np.ndarray  # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 ESP32 二进制帧格式 (ADR-018)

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

### 3.3 关键算法实现

#### 3.3.1 多普勒特征提取 (优化版)

```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    """使用缓存的相位值实现 O(1) 时间复杂度的多普勒特征提取"""
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # 使用预计算的相位缓存，避免重复计算
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 计算时序相位差
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 获取多普勒频谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        doppler_spectrum = doppler_spectrum / np.max(doppler_spectrum)  # 归一化
        
        return doppler_spectrum, psd
```

#### 3.3.2 相位解卷绕

```python
def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
    """支持多种解卷绕方法"""
    if self.unwrapping_method == 'numpy':
        return np.unwrap(phase_data, axis=1)
    elif self.unwrapping_method == 'scipy':
        return np.unwrap(phase_data, axis=1)
    elif self.unwrapping_method == 'custom':
        # 自定义解卷绕逻辑
        ...
```

#### 3.3.3 人体存在检测

```python
def detect_human_presence(self, features: CSIFeatures) -> HumanDetectionResult:
    """基于多特征融合的人体检测"""
    # 分析运动模式
    motion_score = self._analyze_motion_patterns(features)
    
    # 计算检测置信度
    raw_confidence = self._calculate_detection_confidence(features, motion_score)
    
    # 时序平滑 (指数移动平均)
    smoothed_confidence = self._apply_temporal_smoothing(raw_confidence)
    
    # 阈值判断
    human_detected = smoothed_confidence >= self.human_detection_threshold
    
    return HumanDetectionResult(...)
```

### 3.4 配置系统

#### 3.4.1 应用配置 (`src/config/settings.py`)

使用 Pydantic Settings 管理配置，支持环境变量和 `.env` 文件：

```python
class Settings(BaseSettings):
    # 核心配置项
    app_name: str = "WiFi-DensePose API"
    version: str = "1.0.0"
    environment: str = "development"  # development/staging/production
    
    # CSI 处理配置
    csi_sampling_rate: int = 1000
    csi_window_size: int = 512
    csi_overlap: float = 0.5
    csi_noise_threshold: float = 0.1
    csi_human_detection_threshold: float = 0.8
    
    # 姿态估计配置
    pose_confidence_threshold: float = 0.5
    pose_max_persons: int = 10
    
    # 数据库配置 (支持 PostgreSQL/SQLite fallback)
    database_url: Optional[str] = None
    enable_database_failsafe: bool = True
    sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
    
    # Redis 配置 (用于缓存和限流)
    redis_enabled: bool = True
    redis_host: str = "localhost"
    redis_port: int = 6379
```

#### 3.4.2 领域配置 (`src/config/domains.py`)

```python
@dataclass
class ZoneConfig:
    """检测区域配置"""
    zone_id: str
    name: str
    zone_type: ZoneType  # ROOM/HALLWAY/ENTRANCE/etc.
    x_min/max, y_min/max, z_min/max: float  # 物理边界 (米)
    confidence_threshold: float = 0.5
    max_persons: int = 5
    primary_router: Optional[str] = None
    secondary_routers: List[str] = field(default_factory=list)

@dataclass
class RouterConfig:
    """路由器配置"""
    router_id: str
    ip_address: str
    mac_address: str
    csi_enabled: bool = True
    csi_rate: int = 100  # Hz
    csi_subcarriers: int = 56
    antenna_count: int = 3
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口点

| 文件 | 职责 |
|-----|------|
| `src/main.py` | 应用主入口，初始化设置、日志、服务编排器，启动 Uvicorn 服务器 |
| `src/cli.py` | CLI 接口，提供 start/stop/status/db/tasks/config 等命令 |
| `src/app.py` | FastAPI 应用工厂，配置中间件、路由、异常处理 |

### 4.2 核心处理链

```
src/hardware/csi_extractor.py      # CSI 数据提取和解析
        │
        ▼
src/core/csi_processor.py          # CSI 预处理和特征提取
        │
        ▼
src/core/phase_sanitizer.py        # 相位数据清洗
        │
        ▼
src/models/modality_translation.py # CSI -> 视觉特征转换
        │
        ▼
src/models/densepose_head.py       # 姿态估计模型
        │
        ▼
src/services/pose_service.py       # 姿态服务封装
        │
        ▼
src/api/websocket/pose_stream.py   # WebSocket 流式输出
```

### 4.3 关键文件清单

#### 硬件接口
- `src/hardware/csi_extractor.py` - CSI 提取器，支持 ESP32 文本/二进制格式、路由器格式
- `src/hardware/router_interface.py` - SSH 路由器接口 (TDD 版本)
- `src/core/router_interface.py` - 核心路由器接口实现

#### 信号处理
- `src/core/csi_processor.py` - CSI 处理器 (467 行，完整特征提取)
- `src/core/phase_sanitizer.py` - 相位清洗器 (347 行，解卷绕/异常值/平滑)

#### 模型
- `src/models/modality_translation.py` - 模态转换网络 (301 行)
- `src/models/densepose_head.py` - DensePose 头部网络 (279 行)

#### 服务
- `src/services/orchestrator.py` - 服务编排器 (395 行)
- `src/services/pose_service.py` - 姿态服务 (856 行)
- `src/services/hardware_service.py` - 硬件服务 (482 行)

#### API
- `src/api/routers/pose.py` - 姿态 API 路由 (420 行)
- `src/api/routers/stream.py` - 流式 API 路由
- `src/api/websocket/connection_manager.py` - WebSocket 连接管理 (461 行)
- `src/api/websocket/pose_stream.py` - 姿态流处理器 (384 行)

#### 数据
- `src/database/models.py` - SQLAlchemy 模型 (498 行)
- `src/database/connection.py` - 数据库连接管理

#### 测试
- `src/testing/mock_csi_generator.py` - CSI 模拟数据生成器 (178 行)
- `src/testing/mock_pose_generator.py` - 姿态模拟数据生成器 (301 行)
- `tests/unit/test_csi_processor.py` - CSI 处理器单元测试
- `tests/unit/test_csi_extractor.py` - CSI 提取器单元测试

---

## 5. 依赖与外部交互

### 5.1 核心依赖

```toml
# 从 pyproject.toml 提取的关键依赖
[dependencies]
fastapi = "^0.104.0"          # Web 框架
uvicorn = "^0.24.0"          # ASGI 服务器
pydantic = "^2.5.0"          # 数据验证
pydantic-settings = "^2.1.0" # 配置管理
sqlalchemy = "^2.0.23"       # ORM
alembic = "^1.12.0"          # 数据库迁移
asyncpg = "^0.29.0"          # PostgreSQL 异步驱动
redis = "^5.0.0"             # Redis 客户端
asyncssh = "^2.14.0"         # SSH 异步客户端
torch = "^2.1.0"             # 深度学习框架
numpy = "^1.24.0"            # 数值计算
scipy = "^1.11.0"            # 科学计算
click = "^8.1.0"             # CLI 框架
```

### 5.2 外部系统交互

#### 5.2.1 硬件设备

| 设备类型 | 交互方式 | 协议/格式 |
|---------|---------|----------|
| ESP32 | UDP Socket | 自定义二进制帧 (ADR-018) |
| WiFi 路由器 | SSH | 命令行 + Atheros CSI Tool 格式 |

#### 5.2.2 数据库

- **PostgreSQL**: 主数据库，存储 Device/Session/CSIData/PoseDetection 等
- **SQLite**: Fallback 数据库，当 PostgreSQL 不可用时启用
- **Redis**: 缓存、限流、WebSocket 状态存储

#### 5.2.3 网络接口

| 接口类型 | 路径 | 用途 |
|---------|------|------|
| REST API | `/api/v1/*` | HTTP API 端点 |
| WebSocket | `/ws/pose` | 实时姿态数据流 |
| Health | `/health` | 健康检查 |
| Docs | `/docs`, `/redoc` | API 文档 (开发环境) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 硬件依赖风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| CSI 数据获取 | 真实 CSI 数据需要特定固件 (Atheros CSI Tool/Nexmon) | 高 |
| 路由器兼容性 | 仅支持特定型号的路由器 | 中 |
| ESP32 配置 | 需要正确配置 ESP32 固件输出格式 | 中 |

**缓解措施**:
- 提供完整的 `mock_csi_generator` 用于开发和测试
- 详细的硬件设置文档 (`docs/hardware-setup.md`)
- 清晰的错误消息指引用户配置硬件

#### 6.1.2 模型依赖风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 预训练模型 | 系统需要训练好的 DensePose 模型权重 | 高 |
| 模态转换 | CSI 到视觉特征的映射需要训练数据 | 高 |

**缓解措施**:
- `mock_pose_generator` 提供模拟姿态数据
- `mock_pose_data` 配置项控制模拟模式

#### 6.1.3 性能风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 实时处理 | 1000Hz CSI 数据流需要高效处理 | 中 |
| 内存使用 | CSI 历史缓冲区可能占用大量内存 | 中 |
| WebSocket 并发 | 大量客户端连接可能影响性能 | 低 |

**缓解措施**:
- CSI 处理器使用 O(1) 多普勒特征提取
- 可配置的缓冲区大小 (`csi_buffer_size`)
- 连接管理器的客户端过滤和广播优化

### 6.2 边界条件

#### 6.2.1 输入边界

```python
# CSI 数据约束
num_subcarriers: 典型值 56 (20MHz) / 114 (40MHz) / 242 (80MHz)
num_antennas: 2-4 (常见 3)
sampling_rate: 100-1000 Hz

# 配置约束
pose_confidence_threshold: 0.0 - 1.0
stream_fps: 1 - 60
rate_limit_requests: > 0
```

#### 6.2.2 运行时边界

- **数据库连接池**: 默认 10 连接，最大溢出 20
- **Redis 连接**: 默认最大 10 连接
- **WebSocket 超时**: 300 秒
- **CSI 缓冲区**: 默认 1000 样本

### 6.3 改进建议

#### 6.3.1 架构层面

1. **模型权重管理**
   - 当前: 模型权重路径通过配置指定，无自动下载
   - 建议: 集成模型仓库 (如 Hugging Face Hub)，支持自动下载和版本管理

2. **CSI 数据验证**
   - 当前: 基础验证 (空值、范围检查)
   - 建议: 增加统计异常检测，自动标记低质量数据

3. **多设备融合**
   - 当前: 单设备 CSI 处理
   - 建议: 多路由器/ESP32 数据融合，提高定位精度

#### 6.3.2 性能优化

1. **批处理优化**
   - 当前: 单帧处理模式
   - 建议: 实现批处理推理，提高 GPU 利用率

2. **内存管理**
   - 当前: 固定大小的 numpy 数组缓存
   - 建议: 使用环形缓冲区，减少内存分配开销

3. **WebSocket 压缩**
   - 当前: JSON 文本传输
   - 建议: 支持 MessagePack 或二进制协议，减少带宽

#### 6.3.3 可观测性

1. **指标增强**
   - 当前: 基础计数器和计时器
   - 建议: 集成 Prometheus 导出器，提供 CSI 质量、模型推理延迟等细粒度指标

2. **分布式追踪**
   - 当前: 日志记录
   - 建议: 集成 OpenTelemetry，追踪 CSI 数据从采集到输出的完整链路

#### 6.3.4 测试覆盖

1. **集成测试**
   - 当前: 单元测试覆盖核心模块
   - 建议: 增加端到端测试，验证完整数据流

2. **硬件在环测试**
   - 当前: 仅模拟数据测试
   - 建议: 建立 CI 流程，支持真实硬件测试 (如可用)

---

## 7. 附录

### 7.1 代码统计

| 类别 | 文件数 | 代码行数 (估算) |
|-----|-------|----------------|
| 核心源码 | 25+ | ~8000 |
| 测试代码 | 20+ | ~4000 |
| 配置文件 | 5 | ~500 |

### 7.2 关键配置示例

```python
# 最小可运行配置 (开发环境)
settings = Settings(
    environment="development",
    secret_key="dev-secret-key",
    mock_hardware=True,          # 使用模拟硬件
    mock_pose_data=True,         # 使用模拟姿态数据
    enable_authentication=False, # 关闭认证
    enable_rate_limiting=False,  # 关闭限流
    database_url="sqlite:///./data/dev.db",
)
```

### 7.3 启动命令

```bash
# 开发模式启动
python -m src.main

# 指定配置启动
python -m src.cli start --config ./config.yaml --reload

# 运行测试
pytest tests/unit/ -v

# 数据库初始化
python -m src.cli db init
```

---

*文档结束*
