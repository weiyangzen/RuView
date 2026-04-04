# v1/src/services 目录深度研究文档

**研究范围**: WiFi-DensePose v1 服务层实现  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  
**代码版本**: v1/src/services

---

## 1. 场景与职责

### 1.1 整体架构定位

`v1/src/services` 目录是 WiFi-DensePose 系统的**核心业务服务层**，位于 API 层与底层硬件/模型之间，承担以下关键职责：

```
┌─────────────────────────────────────────────────────────────┐
│                    API Layer (FastAPI)                      │
│         (routers/pose.py, routers/stream.py)                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Services Layer (本目录)                         │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │   PoseService │ │ StreamService│ │HardwareService│        │
│  └──────────────┘ └──────────────┘ └──────────────┘        │
│  ┌──────────────┐ ┌──────────────┐                         │
│  │HealthCheckSvc│ │ MetricsService│                         │
│  └──────────────┘ └──────────────┘                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Core Layer (src/core/)                          │
│    CSIProcessor, PhaseSanitizer, RouterInterface           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Hardware/Models (src/models/)                   │
│    DensePoseHead, ModalityTranslationNetwork               │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 各服务职责矩阵

| 服务 | 核心职责 | 生命周期 | 关键状态 |
|------|---------|---------|---------|
| **ServiceOrchestrator** | 统一管理服务启动/停止/监控 | 应用级 | `_initialized`, `_started` |
| **PoseService** | CSI→姿态估计全流程 | 会话级 | `is_initialized`, `is_running` |
| **StreamService** | WebSocket实时数据流 | 连接级 | `is_running`, `connections` |
| **HardwareService** | 路由器CSI数据采集 | 后台任务 | `is_running`, `router_interfaces` |
| **HealthCheckService** | 系统健康状态监控 | 持续运行 | `_running`, `_services` |
| **MetricsService** | 指标收集与统计 | 持续运行 | `_running`, `_metrics` |

---

## 2. 功能点目的

### 2.1 PoseService - 姿态估计服务

**核心功能**: 将 WiFi CSI (Channel State Information) 数据转换为人体姿态估计

**关键功能点**:

1. **CSI数据处理流程** (`process_csi_data`)
   - 输入: 原始CSI数据 (numpy数组)
   - 处理: CSIProcessor → PhaseSanitizer → 特征提取
   - 输出: 人体姿态 (17个关键点 + 边界框 + 活动分类)

2. **神经网络推理** (`_estimate_poses`)
   - 模态转换: CSI数据 → 视觉特征 (ModalityTranslationNetwork)
   - 姿态估计: DensePoseHead 推理
   - 后处理: 置信度过滤、NMS、人员数量限制

3. **API端点支持** (`estimate_poses`)
   - 支持区域(zone)过滤
   - 置信度阈值动态调整
   - 关键点/分割掩码可选返回

4. **校准系统** (`start_calibration`, `run_calibration`)
   - 5秒基线噪声采集
   - 进度追踪 (`_calibration_in_progress`)

### 2.2 StreamService - 实时流服务

**核心功能**: WebSocket 实时数据分发

**关键功能点**:

1. **连接管理** (`add_connection`, `remove_connection`)
   - 维护 `Set[WebSocket]` 连接池
   - 连接元数据追踪 (`connection_metadata`)

2. **数据广播** (`broadcast_pose_data`, `broadcast_csi_data`)
   - Pose数据广播 (JSON序列化)
   - CSI数据广播 (numpy→list转换)
   - 系统状态广播

3. **缓冲机制** (`pose_buffer`, `csi_buffer`)
   - 双缓冲设计 (deque with maxlen)
   - 新连接历史数据推送 (`_send_initial_data`)

4. **后台流循环** (`_streaming_loop`)
   - 心跳保活机制
   - 可配置帧率控制

### 2.3 HardwareService - 硬件服务

**核心功能**: WiFi路由器CSI数据采集

**关键功能点**:

1. **路由器连接管理** (`_initialize_routers`, `_disconnect_routers`)
   - SSH连接初始化 (asyncssh)
   - 多路由器并行管理 (`Dict[str, RouterInterface]`)

2. **数据采集循环** (`_data_collection_loop`)
   - 可配置轮询间隔 (`hardware_polling_interval`)
   - 采样率统计计算

3. **健康监控** (`_monitor_router_health`)
   - 30秒周期健康检查
   - 自动重连机制

4. **数据缓冲** (`recent_samples`)
   - 最近1000样本缓存
   - 按路由器ID过滤查询

### 2.4 HealthCheckService - 健康检查服务

**核心功能**: 全系统健康状态监控

**检查项**:
- API健康 (`_check_api_health`)
- 数据库连接 (`_check_database_health`)
- Redis连接 (`_check_redis_health`)
- 硬件服务 (`_check_hardware_health`)
- 姿态服务 (`_check_pose_health`)
- 流服务 (`_check_stream_health`)

**状态分级**:
```python
class HealthStatus(Enum):
    HEALTHY = "healthy"      # 正常运行
    DEGRADED = "degraded"    # 性能下降
    UNHEALTHY = "unhealthy"  # 故障
    UNKNOWN = "unknown"      # 未初始化
```

### 2.5 MetricsService - 指标服务

**核心功能**: 系统和应用指标收集

**指标类型**:

1. **系统指标** (psutil采集)
   - CPU使用率 (`system_cpu_usage`)
   - 内存使用率 (`system_memory_usage`)
   - 磁盘使用率 (`system_disk_usage`)
   - 网络IO (`system_network_bytes_*`)

2. **应用指标**
   - HTTP请求统计 (`app_requests_total`, `app_request_duration`)
   - WebSocket连接数 (`app_active_connections`)
   - 姿态检测统计 (`app_pose_detections`, `app_pose_processing_time`)
   - CSI数据点 (`app_csi_data_points`)

3. **指标数据结构**
   - Counter: 单调递增计数器
   - Gauge: 瞬时值
   - Histogram: 分布统计 (p50/p90/p95/p99)
   - MetricSeries: 时序数据点 (带标签)

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 姿态估计完整流程 (PoseService)

```python
# 文件: v1/src/services/pose_service.py

async def process_csi_data(csi_data, metadata):
    """主处理入口"""
    # 1. CSI预处理 (行183-232)
    processed_csi = await self._process_csi(csi_data, metadata)
    
    # 2. 姿态估计 (行234-275)
    poses = await self._estimate_poses(processed_csi, metadata)
    
    # 3. 统计更新
    self._update_stats(poses, processing_time)
    
    return {
        "timestamp": timestamp,
        "poses": poses,
        "processing_time_ms": processing_time
    }

async def _process_csi(self, csi_data, metadata):
    """CSI数据处理流水线"""
    # 创建CSIData对象
    csi_data_obj = CSIData(
        timestamp=metadata.get("timestamp"),
        amplitude=amplitude,
        phase=phase,
        frequency=5.0,      # 5 GHz默认
        bandwidth=20.0,     # 20 MHz默认
        num_subcarriers=56,
        num_antennas=3
    )
    
    # CSI处理器处理
    detection_result = await self.csi_processor.process_csi_data(csi_data_obj)
    
    # 相位消毒
    if hasattr(detection_result.features, 'phase_difference'):
        sanitized_phase = self.phase_sanitizer.sanitize(phase_data)
        return np.concatenate([amplitude_data, sanitized_phase])
    
    return amplitude_data

async def _estimate_poses(self, csi_data, metadata):
    """神经网络推理"""
    # CSI→视觉特征转换
    csi_tensor = torch.from_numpy(csi_data).float()
    visual_features = self.modality_translator(csi_tensor)
    
    # DensePose推理
    pose_outputs = self.densepose_model(visual_features)
    
    # 解析输出
    poses = self._parse_pose_outputs(pose_outputs)
    
    # 置信度过滤
    filtered_poses = [
        pose for pose in poses 
        if pose.get("confidence", 0.0) >= self.settings.pose_confidence_threshold
    ]
    
    return filtered_poses
```

#### 3.1.2 服务编排生命周期 (ServiceOrchestrator)

```python
# 文件: v1/src/services/orchestrator.py

async def initialize():
    """服务初始化流程 (行44-77)"""
    # 1. 初始化核心服务
    await self.health_service.initialize()
    await self.metrics_service.initialize()
    
    # 2. 初始化应用服务
    await self._initialize_application_services()
    
    # 3. 注册到服务字典
    self._services = {
        'health': self.health_service,
        'metrics': self.metrics_service,
        'hardware': self.hardware_service,
        'pose': self.pose_service,
        'stream': self.stream_service,
    }

async def start():
    """服务启动流程 (行109-137)"""
    # 1. 启动核心服务
    await self.health_service.start()
    await self.metrics_service.start()
    
    # 2. 启动应用服务
    await self._start_application_services()
    
    # 3. 启动后台任务
    await self._start_background_tasks()

async def _start_background_tasks():
    """后台任务启动 (行160-181)"""
    # 健康检查循环
    if self.settings.health_check_interval > 0:
        task = asyncio.create_task(self._health_check_loop())
        self._background_tasks.append(task)
    
    # 指标收集循环 (60秒周期)
    if self.settings.metrics_enabled:
        task = asyncio.create_task(self._metrics_collection_loop())
        self._background_tasks.append(task)
    
    # 姿态流推送
    if self.settings.enable_real_time_processing:
        await self.pose_stream_handler.start_streaming()
```

#### 3.1.3 WebSocket流推送流程 (StreamService + PoseStreamHandler)

```python
# 文件: v1/src/api/websocket/pose_stream.py

async def _stream_loop(self):
    """流推送主循环 (行80-110)"""
    while self.is_streaming:
        # 获取当前姿态数据
        pose_data = await self.pose_service.get_current_pose_data()
        
        if pose_data:
            await self._process_and_broadcast_pose_data(pose_data)
        
        # 帧率控制
        await asyncio.sleep(1.0 / self.stream_config["fps"])

async def _broadcast_pose_data(self, pose_data):
    """数据广播 (行140-173)"""
    broadcast_data = {
        "type": "pose_data",
        "timestamp": pose_data.timestamp.isoformat(),
        "zone_id": pose_data.zone_id,
        "data": {
            "pose": pose_data.pose_data,
            "confidence": pose_data.confidence,
            "activity": pose_data.activity
        }
    }
    
    # 通过ConnectionManager广播
    sent_count = await self.connection_manager.broadcast(
        data=broadcast_data,
        stream_type="pose",
        zone_ids=[pose_data.zone_id]
    )
```

### 3.2 关键数据结构

#### 3.2.1 服务配置数据类

```python
# 文件: v1/src/config/settings.py (关键配置项)

class Settings(BaseSettings):
    # CSI处理配置
    csi_buffer_size: int = 1000
    csi_sampling_rate: int = 1000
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
    websocket_ping_interval: int = 60
    
    # 硬件配置
    hardware_polling_interval: float = 0.1
    mock_hardware: bool = False
    mock_pose_data: bool = False

# 文件: v1/src/config/domains.py (领域配置)

@dataclass
class ZoneConfig:
    zone_id: str
    name: str
    zone_type: ZoneType
    x_min: float = 0.0
    x_max: float = 10.0
    y_min: float = 0.0
    y_max: float = 10.0
    confidence_threshold: float = 0.5
    max_persons: int = 5

@dataclass
class RouterConfig:
    router_id: str
    ip_address: str
    mac_address: str
    interface: str = "wlan0"
    csi_enabled: bool = True
    csi_rate: int = 100
    antenna_count: int = 3
```

#### 3.2.2 服务内部数据结构

```python
# 文件: v1/src/services/pose_service.py

class PoseService:
    def __init__(self, settings, domain_config):
        # 核心组件
        self.csi_processor: CSIProcessor = None
        self.phase_sanitizer: PhaseSanitizer = None
        self.densepose_model: DensePoseHead = None
        self.modality_translator: ModalityTranslationNetwork = None
        
        # 统计信息
        self.stats = {
            "total_processed": 0,
            "successful_detections": 0,
            "failed_detections": 0,
            "average_confidence": 0.0,
            "processing_time_ms": 0.0
        }

# 文件: v1/src/services/stream_service.py

class StreamService:
    def __init__(self, settings, domain_config):
        # 连接管理
        self.connections: Set[WebSocket] = set()
        self.connection_metadata: Dict[WebSocket, Dict] = {}
        
        # 双缓冲
        self.pose_buffer: deque = deque(maxlen=settings.stream_buffer_size)
        self.csi_buffer: deque = deque(maxlen=settings.stream_buffer_size)
        
        # 统计
        self.stats = {
            "active_connections": 0,
            "total_connections": 0,
            "messages_sent": 0,
            "messages_failed": 0
        }

# 文件: v1/src/services/hardware_service.py

class HardwareService:
    def __init__(self, settings, domain_config):
        # 路由器接口
        self.router_interfaces: Dict[str, RouterInterface] = {}
        
        # 后台任务
        self.collection_task: asyncio.Task = None
        self.monitoring_task: asyncio.Task = None
        
        # 数据缓冲
        self.recent_samples: List[Dict] = []
        self.max_recent_samples: int = 1000
        
        # 统计
        self.stats = {
            "total_samples": 0,
            "successful_samples": 0,
            "failed_samples": 0,
            "average_sample_rate": 0.0
        }
```

### 3.3 核心算法实现

#### 3.3.1 CSI特征提取算法

```python
# 文件: v1/src/core/csi_processor.py

class CSIProcessor:
    def extract_features(self, csi_data: CSIData) -> CSIFeatures:
        """特征提取 (行148-188)"""
        # 1. 幅度特征
        amplitude_mean, amplitude_variance = self._extract_amplitude_features(csi_data)
        
        # 2. 相位特征
        phase_difference = self._extract_phase_features(csi_data)
        
        # 3. 相关性特征
        correlation_matrix = self._extract_correlation_features(csi_data)
        
        # 4. 多普勒特征
        doppler_shift, power_spectral_density = self._extract_doppler_features(csi_data)
        
        return CSIFeatures(
            amplitude_mean=amplitude_mean,
            amplitude_variance=amplitude_variance,
            phase_difference=phase_difference,
            correlation_matrix=correlation_matrix,
            doppler_shift=doppler_shift,
            power_spectral_density=power_spectral_density,
            timestamp=datetime.now(timezone.utc),
            metadata={'processing_params': self.config}
        )
    
    def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
        """多普勒特征提取 (行397-437)"""
        n_doppler_bins = 64
        
        if len(self._phase_cache) >= 2:
            # 使用缓存的相位值
            window = min(len(self._phase_cache), self._doppler_window)
            phase_matrix = np.array(list(self._phase_cache)[-window:])
            
            # 时域相位差分
            phase_diffs = np.diff(phase_matrix, axis=0)
            mean_phase_diff = np.mean(phase_diffs, axis=1)
            
            # FFT获取多普勒谱
            doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
            
            # 归一化
            max_val = np.max(doppler_spectrum)
            if max_val > 0:
                doppler_spectrum = doppler_spectrum / max_val
            
            return doppler_spectrum, psd
```

#### 3.3.2 相位消毒算法

```python
# 文件: v1/src/core/phase_sanitizer.py

class PhaseSanitizer:
    def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
        """相位消毒流水线 (行266-297)"""
        # 1. 验证输入
        self.validate_phase_data(phase_data)
        
        # 2. 相位解缠绕
        sanitized_data = self.unwrap_phase(phase_data)
        
        # 3. 异常值移除
        sanitized_data = self.remove_outliers(sanitized_data)
        
        # 4. 平滑处理
        sanitized_data = self.smooth_phase(sanitized_data)
        
        # 5. 噪声过滤
        sanitized_data = self.filter_noise(sanitized_data)
        
        return sanitized_data
    
    def _detect_outliers(self, phase_data: np.ndarray) -> np.ndarray:
        """Z-score异常值检测 (行151-161)"""
        z_scores = np.abs((phase_data - np.mean(phase_data, axis=1, keepdims=True)) / 
                         (np.std(phase_data, axis=1, keepdims=True) + 1e-8))
        outlier_mask = z_scores > self.outlier_threshold
        return outlier_mask
```

#### 3.3.3 模态转换网络

```python
# 文件: v1/src/models/modality_translation.py

class ModalityTranslationNetwork(nn.Module):
    """CSI到视觉特征的模态转换"""
    
    def __init__(self, config):
        self.input_channels = config['input_channels']      # 64 (CSI通道)
        self.hidden_channels = config['hidden_channels']    # [128, 256, 512]
        self.output_channels = config['output_channels']    # 256 (视觉特征)
        
        # 编码器: CSI→特征空间
        self.encoder = self._build_encoder()
        
        # 解码器: 特征→视觉特征
        self.decoder = self._build_decoder()
        
        # 注意力机制
        if self.use_attention:
            self.attention = nn.MultiheadAttention(
                embed_dim=self.hidden_channels[-1],
                num_heads=self.attention_heads
            )
    
    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """前向传播 (行166-185)"""
        # 编码
        encoded_features = self.encode(x)
        
        # 解码
        decoded = self.decode(encoded_features)
        
        return decoded
```

---

## 4. 关键代码路径与文件引用

### 4.1 服务层文件清单

| 文件 | 行数 | 核心类 | 职责 |
|------|------|--------|------|
| `orchestrator.py` | 395 | ServiceOrchestrator | 服务生命周期管理 |
| `pose_service.py` | 856 | PoseService | 姿态估计服务 |
| `stream_service.py` | 397 | StreamService | WebSocket流服务 |
| `hardware_service.py` | 482 | HardwareService | 硬件数据采集 |
| `health_check.py` | 465 | HealthCheckService | 健康检查 |
| `metrics.py` | 431 | MetricsService | 指标收集 |
| `__init__.py` | 19 | - | 包导出 |

### 4.2 核心调用链

#### 4.2.1 姿态估计请求处理链

```
HTTP Request
    ↓
v1/src/api/routers/pose.py:116 get_current_pose_estimation()
    ↓
v1/src/services/pose_service.py:491 estimate_poses()
    ↓
v1/src/services/pose_service.py:151 process_csi_data()
    ├── v1/src/services/pose_service.py:183 _process_csi()
    │   ├── v1/src/core/csi_processor.py:233 process_csi_data()
    │   └── v1/src/core/phase_sanitizer.py:266 sanitize_phase()
    │
    └── v1/src/services/pose_service.py:234 _estimate_poses()
        ├── v1/src/models/modality_translation.py:166 forward()
        └── v1/src/models/densepose_head.py:151 forward()
            ↓
        v1/src/services/pose_service.py:277 _parse_pose_outputs()
```

#### 4.2.2 WebSocket流推送链

```
WebSocket Connect
    ↓
v1/src/api/routers/stream.py:68 websocket_pose_stream()
    ↓
v1/src/api/websocket/connection_manager.py (connect)
    ↓
v1/src/services/orchestrator.py:174 (pose_stream_handler.start_streaming)
    ↓
v1/src/api/websocket/pose_stream.py:54 start_streaming()
    ↓
v1/src/api/websocket/pose_stream.py:80 _stream_loop()
    ├── v1/src/services/pose_service.py:783 get_current_pose_data()
    └── v1/src/api/websocket/pose_stream.py:140 _broadcast_pose_data()
        ↓
    v1/src/api/websocket/connection_manager.py (broadcast)
```

#### 4.2.3 硬件数据采集链

```
Service Start
    ↓
v1/src/services/hardware_service.py:58 start()
    ↓
v1/src/services/hardware_service.py:108 _initialize_routers()
    ↓
v1/src/core/router_interface.py:71 connect()
    ↓
v1/src/services/hardware_service.py:72 _data_collection_loop()
    ↓
v1/src/services/hardware_service.py:198 _collect_data_from_routers()
    ├── v1/src/core/router_interface.py:114 get_csi_data()
    └── v1/src/services/hardware_service.py:221 _process_collected_data()
```

### 4.3 配置依赖路径

```
服务初始化
    ↓
v1/src/api/dependencies.py:26 get_pose_service()
    ├── v1/src/config/settings.py:383 get_settings()
    └── v1/src/config/domains.py:428 get_domain_config()
        ↓
    v1/src/services/pose_service.py:30 __init__()
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
services/
├── orchestrator.py
│   ├── health_check.py (HealthCheckService)
│   ├── metrics.py (MetricsService)
│   └── api/dependencies.py (get_*_service)
│
├── pose_service.py
│   ├── config/settings.py (Settings)
│   ├── config/domains.py (DomainConfig)
│   ├── core/csi_processor.py (CSIProcessor)
│   ├── core/phase_sanitizer.py (PhaseSanitizer)
│   ├── models/densepose_head.py (DensePoseHead)
│   └── models/modality_translation.py (ModalityTranslationNetwork)
│
├── stream_service.py
│   ├── config/settings.py (Settings)
│   ├── config/domains.py (DomainConfig)
│   └── fastapi.WebSocket
│
├── hardware_service.py
│   ├── config/settings.py (Settings)
│   ├── config/domains.py (DomainConfig)
│   └── core/router_interface.py (RouterInterface)
│
├── health_check.py
│   └── config/settings.py (Settings)
│
└── metrics.py
    ├── config/settings.py (Settings)
    └── psutil (系统指标)
```

### 5.2 外部依赖包

| 包名 | 用途 | 关键使用位置 |
|------|------|-------------|
| **fastapi** | Web框架 | stream_service.py (WebSocket) |
| **pydantic** | 配置验证 | settings.py, domains.py |
| **numpy** | 数值计算 | 所有服务 |
| **torch** | 神经网络 | pose_service.py, models/ |
| **scipy** | 信号处理 | csi_processor.py, phase_sanitizer.py |
| **psutil** | 系统指标 | metrics.py |
| **redis** | 缓存/消息队列 | health_check.py |

### 5.3 API层交互

```python
# v1/src/api/routers/pose.py - PoseService调用
from src.services.pose_service import PoseService
from src.api.dependencies import get_pose_service

@router.get("/current")
async def get_current_pose_estimation(
    pose_service: PoseService = Depends(get_pose_service)
):
    result = await pose_service.estimate_poses(...)

# v1/src/api/routers/stream.py - StreamService调用
from src.services.stream_service import StreamService
from src.api.dependencies import get_stream_service

@router.get("/status")
async def get_stream_status(
    stream_service: StreamService = Depends(get_stream_service)
):
    status = await stream_service.get_status()
```

### 5.4 WebSocket层交互

```python
# v1/src/api/websocket/pose_stream.py
from src.services.pose_service import PoseService
from src.services.stream_service import StreamService

class PoseStreamHandler:
    def __init__(self, connection_manager, pose_service, stream_service):
        self.pose_service = pose_service
        self.stream_service = stream_service
    
    async def _stream_loop(self):
        pose_data = await self.pose_service.get_current_pose_data()
        await self._broadcast_pose_data(pose_data)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|---------|
| **Mock数据混入生产** | pose_service.py:236 | 生产环境返回假数据 | `mock_pose_data`严格校验 |
| **CSI采集未实现** | router_interface.py:152 | 真实硬件无法工作 | 文档提示+明确异常 |
| **JWT认证未配置** | dependencies.py:82 | 安全隐患 | 开发模式强制拒绝 |
| **内存泄漏** | stream_service.py:35 | 连接过多OOM | deque maxlen限制 |

#### 6.1.2 代码级风险点

```python
# 风险1: 生产代码中mock数据检查
# v1/src/services/pose_service.py:236-237
if self.settings.mock_pose_data:
    return self._generate_mock_poses()  # 生产环境可能误开启

# 风险2: 真实CSI采集抛出RuntimeError
# v1/src/core/router_interface.py:161-169
async def _collect_real_csi_data(self):
    raise RuntimeError("Real CSI data collection... requires hardware setup")

# 风险3: 模型权重加载未实现
# v1/src/services/pose_service.py:113-115
# model_state = torch.load(self.settings.pose_model_path)
# self.densepose_model.load_state_dict(model_state)
```

### 6.2 边界条件

#### 6.2.1 配置边界

```python
# settings.py验证器约束
pose_confidence_threshold: 0.0 ~ 1.0
stream_fps: 1 ~ 60
port: 1 ~ 65535
workers: >= 1
```

#### 6.2.2 运行时边界

| 边界 | 限制 | 超限行为 |
|------|------|---------|
| CSI缓冲区 | 1000样本 | 自动丢弃旧数据 |
| 流缓冲区 | 100消息 | 自动丢弃旧数据 |
| WebSocket连接 | 无硬限制 | 依赖系统资源 |
| 姿态检测人数 | 10人 | 按置信度截断 |
| 历史数据查询 | 7天 | HTTP 400错误 |

#### 6.2.3 并发边界

```python
# 服务使用lru_cache单例模式
@lru_cache()
def get_pose_service() -> PoseService:
    return PoseService(settings, domain_config)

# 潜在问题: 单例状态共享在多worker部署时
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **服务发现机制**
   - 现状: 硬编码服务依赖
   - 建议: 引入服务注册表，支持动态服务发现

2. **配置热更新**
   - 现状: 配置启动时加载，修改需重启
   - 建议: 实现配置中心，支持运行时配置更新

3. **熔断降级**
   - 现状: 服务故障直接影响API
   - 建议: 添加熔断器(circuit breaker)模式

#### 6.3.2 代码层面

```python
# 建议1: 添加服务状态机
class ServiceState(Enum):
    INITIALIZING = "initializing"
    READY = "ready"
    RUNNING = "running"
    DEGRADED = "degraded"
    STOPPED = "stopped"

# 建议2: 统一错误处理
class ServiceError(Exception):
    def __init__(self, code, message, retryable=False):
        self.code = code
        self.retryable = retryable
        super().__init__(message)

# 建议3: 指标埋点增强
class MetricsMixin:
    async def record_latency(self, operation, duration):
        await metrics_service.record_histogram(
            f"{self.__class__.__name__}_{operation}_latency", 
            duration
        )
```

#### 6.3.3 性能优化

| 优化点 | 现状 | 建议方案 |
|--------|------|---------|
| CSI处理 | 同步处理阻塞 | 使用线程池异步化 |
| 模型推理 | CPU单线程 | 支持GPU加速+批处理 |
| WebSocket广播 | 串行发送 | 并行发送+连接池 |
| 数据序列化 | JSON | 考虑MessagePack |

#### 6.3.4 可观测性增强

```python
# 建议: 分布式追踪集成
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

class PoseService:
    async def process_csi_data(self, csi_data, metadata):
        with tracer.start_as_current_span("process_csi") as span:
            span.set_attribute("csi.shape", csi_data.shape)
            # ... 处理逻辑
```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖目标 | 优先级 |
|---------|---------|--------|
| 单元测试 | 各服务方法独立测试 | P0 |
| 集成测试 | 服务间交互 | P0 |
| 契约测试 | API/服务接口契约 | P1 |
| 混沌测试 | 故障注入恢复 | P2 |
| 性能测试 | 高并发场景 | P1 |

---

## 7. 附录

### 7.1 关键配置速查

```yaml
# 开发环境推荐配置
environment: development
mock_hardware: true
mock_pose_data: true
enable_authentication: false
enable_rate_limiting: false

# 生产环境推荐配置
environment: production
mock_hardware: false
mock_pose_data: false
enable_authentication: true
enable_database_failsafe: true
pose_confidence_threshold: 0.7
stream_fps: 30
```

### 7.2 调试技巧

```python
# 查看服务状态
async def debug_services():
    orchestrator = ServiceOrchestrator(settings)
    status = await orchestrator.get_service_status()
    print(json.dumps(status, indent=2))

# 手动触发CSI采集
hardware_service = get_hardware_service()
await hardware_service.trigger_manual_collection(router_id="main_router")
```

### 7.3 相关文档索引

- 配置文档: `v1/src/config/settings.py`, `v1/src/config/domains.py`
- API路由: `v1/src/api/routers/pose.py`, `v1/src/api/routers/stream.py`
- 依赖注入: `v1/src/api/dependencies.py`
- 核心算法: `v1/src/core/csi_processor.py`, `v1/src/core/phase_sanitizer.py`
- 神经网络: `v1/src/models/densepose_head.py`, `v1/src/models/modality_translation.py`

---

*文档结束*
