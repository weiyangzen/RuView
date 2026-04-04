# v1/tests/integration 深度研究文档

**研究范围**: WiFi-DensePose v1 集成测试目录  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/integration` 是 WiFi-DensePose 系统的**集成测试层**，位于单元测试 (`v1/tests/unit`) 和端到端测试 (`v1/tests/e2e`) 之间。其核心职责是验证多个组件协同工作的正确性，而非单个函数的独立性。

### 1.2 测试场景矩阵

| 测试文件 | 核心场景 | 被测子系统 | TDD阶段 |
|---------|---------|-----------|---------|
| `test_api_endpoints.py` | REST API 端点健康检查、认证、验证 | API Layer | London School TDD |
| `test_authentication.py` | JWT 认证流程、权限控制、Zone/Router 访问 | Auth Middleware | London School TDD |
| `test_csi_pipeline.py` | CSI 数据流: 硬件→提取→处理→相位清洗 | Core Pipeline | London School TDD |
| `test_full_system_integration.py` | 全系统启动/关闭、数据库、后台任务 | System Bootstrap | Integration |
| `test_hardware_integration.py` | 路由器连接、CSI 采集、多设备管理 | Hardware Layer | London School TDD |
| `test_inference_pipeline.py` | 深度学习推理: CSI→视觉特征→DensePose | ML Pipeline | London School TDD |
| `test_pose_pipeline.py` | 姿态估计端到端: CSI→特征→姿态→区域分配 | Pose Estimation | London School TDD |
| `test_rate_limiting.py` | 限流策略: 固定窗口/滑动窗口/令牌桶 | Rate Limit Middleware | London School TDD |
| `test_streaming_pipeline.py` | 实时流处理: 缓冲→处理→WebSocket广播 | Streaming Layer | London School TDD |
| `test_websocket_streaming.py` | WebSocket 连接管理、消息协议 | WebSocket Layer | London School TDD |
| `test_windows_live_sensing.py` | Windows WiFi 实时感知测试 (ADR-013) | Commodity Sensing | Live Hardware |
| `live_sense_monitor.py` | 实时感知监控脚本 (可执行) | Commodity Sensing | Live Hardware |

### 1.3 设计哲学

所有测试遵循 **London School TDD** 原则：
- 测试用例先写，预期初始失败 ("should_fail_initially")
- 使用 Mock/Stub 隔离外部依赖
- 行为验证优先于状态验证
- 驱动接口设计而非验证实现

---

## 2. 功能点目的

### 2.1 API 集成测试 (`test_api_endpoints.py`)

**目的**: 验证 REST API 端点的契约合规性

**关键功能点**:
- 健康检查端点 (`/health/health`, `/health/ready`, `/health/live`, `/health/version`)
- 姿态估计端点 (`/pose/current`, `/pose/analyze`, `/pose/zones/{id}/occupancy`)
- 流控制端点 (`/stream/status`, `/stream/start`, `/stream/stop`)
- 错误处理: 服务故障时的降级响应
- 请求验证: 置信度阈值、最大人数等参数校验

**测试模式**:
```python
# 使用 FastAPI TestClient + 依赖注入覆盖
app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
```

### 2.2 认证集成测试 (`test_authentication.py`)

**目的**: 验证 JWT 认证流程和 RBAC 权限控制

**关键功能点**:
- JWT Token 创建、验证、刷新、过期处理
- 用户认证成功/失败场景
- 权限依赖注入 (`get_current_user`, `require_permission`)
- Zone/Router 级别的访问控制验证

**MockJWTService 结构**:
```python
class MockJWTService:
    secret = "test-secret-key"
    algorithm = "HS256"
    def create_token(self, user_data: Dict) -> str: ...
    def verify_token(self, token: str) -> Dict: ...
    def refresh_token(self, token: str) -> str: ...
```

### 2.3 CSI 管道测试 (`test_csi_pipeline.py`)

**目的**: 验证 CSI 数据从硬件到清洗的完整流程

**关键功能点**:
- 端到端数据流: Router → CSIExtractor → CSIProcessor → PhaseSanitizer
- 硬件连接失败处理
- CSI 提取超时处理
- 数据一致性验证 (跨阶段维度保持)
- 实时性能要求 (<100ms 处理延迟)
- 并发处理能力

**数据流**:
```
Raw CSI (batch, antennas, subcarriers, time) 
  → CSIExtractor.extract_csi_data()
  → CSIProcessor.process_csi_batch() [torch.Tensor]
  → PhaseSanitizer.sanitize_phase_batch() [torch.Tensor]
```

### 2.4 全系统集成测试 (`test_full_system_integration.py`)

**目的**: 验证系统级启动/关闭序列和资源管理

**关键功能点**:
- 应用启动/关闭生命周期
- 数据库连接池初始化与迁移
- 服务编排器 (Service Orchestrator) 健康检查
- 后台任务集成 (cleanup, monitoring, backup)
- 错误处理集成 (422/404/401 响应)
- 限流集成验证
- 并发操作稳定性

**依赖服务**:
- `get_database_manager()` - 异步数据库连接
- `get_service_orchestrator()` - 服务生命周期管理
- `get_cleanup_manager()` / `get_monitoring_manager()` / `get_backup_manager()`

### 2.5 硬件集成测试 (`test_hardware_integration.py`)

**目的**: 验证 WiFi 路由器通信和 CSI 数据采集

**关键功能点**:
- 路由器连接重试机制 (首次失败设计)
- SSH 认证流程
- CSI 流启动/停止
- 多路由器管理 (RouterManager)
- CSI 数据采集器 (CSICollector)
- 不可靠网络模拟 (UnreliableRouter)
- 硬件配置管理 (频率/带宽/采样率验证)

**MockRouterInterface 状态机**:
```
DISCONNECTED → connect() [fails first attempt] → DISCONNECTED
  → connect() [retry] → CONNECTED → authenticate() → AUTHENTICATED
  → start_csi_streaming() → STREAMING
```

### 2.6 推理管道测试 (`test_inference_pipeline.py`)

**目的**: 验证深度学习模型推理链

**关键功能点**:
- 端到端推理: CSI → ModalityTranslationNetwork → DensePoseHead
- 多批次大小处理 (batch_size=1,4,8,16)
- 训练模式梯度流验证
- 实时推理性能 (<50ms for batch=4)
- 边缘情况处理 (零输入、噪声输入)
- 内存优化 (分块处理)
- 输出确定性验证 (eval 模式)
- 置信度估计

**模型链**:
```
Input: (batch, 3, 56, 100) complex CSI
  → CSIProcessor.process_csi_batch() → (batch, 6, H, W) torch.Tensor
  → PhaseSanitizer.sanitize_phase_batch() → (batch, 6, H, W)
  → ModalityTranslationNetwork → (batch, 256, H', W')
  → DensePoseHead → {
      segmentation: (batch, 25, H'', W''),  # 24 parts + background
      uv_coordinates: (batch, 2, H'', W'')
    }
```

### 2.7 姿态估计管道测试 (`test_pose_pipeline.py`)

**目的**: 验证从 CSI 到姿态估计结果的完整业务流

**关键功能点**:
- 管道初始化序列 (CSIProcessor → PoseEstimator → ZoneManager)
- 端到端帧处理 (CSI → Features → Poses → Zone Assignment)
- 多帧连续处理
- 错误处理 (未初始化、处理禁用)
- 置信度阈值过滤
- 吞吐量性能 (>5 FPS)
- 并发帧处理
- 内存稳定性 (<200MB 增长)

**PoseResult 结构**:
```python
@dataclass
class PoseResult:
    timestamp: datetime
    frame_id: str
    persons: List[Dict]  # 包含 bbox, keypoints, confidence, activity
    zone_summary: Dict[str, int]  # zone_id -> person_count
    processing_time_ms: float
    confidence_scores: List[float]
    metadata: Dict  # csi_quality, signal_strength, model_version, router_id
```

### 2.8 限流测试 (`test_rate_limiting.py`)

**目的**: 验证多种限流策略的正确性

**关键功能点**:
- 固定窗口限流 (per-minute, per-hour)
- 客户端封禁/解封
- 端点特定限流
- 滑动窗口限流 (SlidingWindowLimiter)
- 令牌桶限流 (TokenBucketLimiter) 含 refill 机制
- 并发限流检查
- 内存清理 (过期请求记录)

**限流算法**:
```python
# 滑动窗口
cutoff_time = now - window_size
recent_requests = [req for req in history if req > cutoff_time]
allowed = len(recent_requests) < max_requests

# 令牌桶
tokens_to_add = time_elapsed * refill_rate
bucket.tokens = min(capacity, bucket.tokens + tokens_to_add)
allowed = bucket.tokens >= 1
if allowed: bucket.tokens -= 1
```

### 2.9 流处理管道测试 (`test_streaming_pipeline.py`)

**目的**: 验证实时数据流从采集到客户端交付

**关键功能点**:
- 流缓冲区管理 (MockStreamBuffer, max_size, drop 统计)
- 流处理器 (MockStreamProcessor, 30 FPS, 错误率模拟)
- WebSocket 连接管理 (MockWebSocketManager)
- 端到端流管道 (输入缓冲 → 处理 → 输出缓冲 → 广播)
- 性能测试 (吞吐量 >10 FPS, drop_rate <10%)
- 错误恢复 (50% 错误率下持续运行)
- 延迟测试 (<100ms 平均)
- 并发流处理
- 客户端断开处理
- 内存压力处理

**StreamFrame 结构**:
```python
@dataclass
class StreamFrame:
    frame_id: str
    timestamp: datetime
    router_id: str
    pose_data: Dict[str, Any]  # persons, zone_summary
    processing_time_ms: float
    quality_score: float
```

### 2.10 WebSocket 流测试 (`test_websocket_streaming.py`)

**目的**: 验证 WebSocket 连接和消息协议

**关键功能点**:
- 连接建立 (accept, 配置确认)
- 消息处理 (ping/pong, update_config)
- 事件流 (fall_detection, intrusion)
- 断开处理 (graceful disconnect)
- 连接管理器 (ConnectionManager)
- 广播机制 (按 stream_type, zone_ids 过滤)
- 并发连接 (10+ 客户端)
- 消息吞吐量 (>100 msg/sec)

**消息协议**:
```json
{"type": "connection_established", "client_id": "...", "config": {...}}
{"type": "ping"} → {"type": "pong", "timestamp": "..."}
{"type": "update_config", "config": {...}} → {"type": "config_updated", ...}
```

### 2.11 Windows 实时感知测试 (`test_windows_live_sensing.py`)

**目的**: 在真实 Windows WiFi 硬件上验证 ADR-013 商品感知管道

**关键功能点**:
- WindowsWifiCollector 实时 RSSI 采集 (netsh wlan)
- 特征提取 (RssiFeatureExtractor)
- 存在/运动分类 (PresenceClassifier)
- CommodityBackend 集成
- 平台检测与跳过 (非 Windows 环境自动跳过)

**管道**:
```
WindowsWifiCollector (2 Hz) → RingBuffer → RssiFeatureExtractor → PresenceClassifier → SensingResult
```

### 2.12 实时感知监控脚本 (`live_sense_monitor.py`)

**目的**: 可执行的实时监控工具，用于演示和调试

**功能**:
- 持续采集 RSSI (2 Hz)
- 每 3 秒输出分类结果
- 可视化运动能量条
- 信号统计摘要
- Ctrl+C 优雅退出

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 API 请求处理流程

```
Client Request
  → FastAPI Router (src/api/routers/*.py)
    → Dependency Injection (src/api/dependencies.py)
      → get_current_user() / require_auth()
      → get_pose_service() / get_stream_service() / get_hardware_service()
    → Service Layer (src/services/*.py)
      → Business Logic
    → Response Model (Pydantic)
```

#### 3.1.2 CSI 数据处理流程

```
Hardware (Router/ESP32)
  → CSIExtractor (src/hardware/csi_extractor.py)
    → ESP32CSIParser / ESP32BinaryParser / RouterCSIParser
    → CSIData dataclass
  → CSIProcessor (src/core/csi_processor.py)
    → preprocess_csi_data() → noise removal → windowing → normalization
    → extract_features() → amplitude/phase/correlation/doppler
    → detect_human_presence() → motion analysis → confidence smoothing
  → PhaseSanitizer (src/core/phase_sanitizer.py)
    → unwrap_phase() [numpy/scipy/custom]
    → remove_outliers() [Z-score → interpolation]
    → smooth_phase() [moving average]
    → filter_noise() [Butterworth low-pass]
```

#### 3.1.3 深度学习推理流程

```
CSI Tensor (batch, 6, H, W)
  → ModalityTranslationNetwork (src/models/modality_translation.py)
    → Encoder: Conv2d → BatchNorm → ReLU → Dropout (progressive downsampling)
    → Attention: MultiheadAttention (optional)
    → Decoder: ConvTranspose2d → BatchNorm → ReLU (progressive upsampling)
    → Output: (batch, 256, H', W')
  → DensePoseHead (src/models/densepose_head.py)
    → Shared Conv layers
    → Segmentation Head: Conv → Upsample → Conv (25 classes)
    → UV Regression Head: Conv → Upsample → Conv → Sigmoid (2 channels)
    → Output: {segmentation: (B,25,H,W), uv_coordinates: (B,2,H,W)}
```

#### 3.1.4 WebSocket 流流程

```
Client WebSocket Connect
  → websocket_pose_stream() (src/api/routers/stream.py)
    → connection_manager.connect() (src/api/websocket/connection_manager.py)
      → WebSocketConnection created
      → Indexed by type and zone
    → Send connection_established message
    → Message loop: receive_text() → handle_websocket_message()
  → Background Broadcast
    → stream_service generates frames
    → connection_manager.broadcast()
      → Filter by stream_type, zone_ids
      → send_json() to each matching client
```

#### 3.1.5 商品感知流程 (ADR-013)

```
Platform Detection (Linux/Windows/macOS)
  → create_collector() → LinuxWifiCollector / WindowsWifiCollector / MacosWifiCollector / SimulatedCollector
    → RingBuffer (thread-safe deque)
    → _sample_loop() (background thread)
      → _read_sample() → platform-specific command
        → Linux: /proc/net/wireless + iw
        → Windows: netsh wlan show interfaces
        → macOS: Swift CoreWLAN binary
  → RssiFeatureExtractor (src/sensing/feature_extractor.py)
    → _compute_time_domain(): mean, variance, std, skewness, kurtosis, range, iqr
    → _compute_frequency_domain(): FFT → PSD → band powers (breathing 0.1-0.5Hz, motion 0.5-3Hz)
    → _compute_change_points(): CUSUM algorithm
  → PresenceClassifier (src/sensing/classifier.py)
    → classify(): variance threshold → presence
    → motion_energy threshold → ACTIVE / PRESENT_STILL / ABSENT
    → _compute_confidence(): base (60%) + spectral (20%) + agreement (20%)
```

### 3.2 关键数据结构

#### 3.2.1 CSIData (src/hardware/csi_extractor.py)

```python
@dataclass
class CSIData:
    timestamp: datetime      # UTC timestamp
    amplitude: np.ndarray    # Shape: (num_antennas, num_subcarriers)
    phase: np.ndarray        # Shape: (num_antennas, num_subcarriers)
    frequency: float         # Hz (e.g., 2.4e9, 5.8e9)
    bandwidth: float         # Hz (e.g., 20e6, 80e6)
    num_subcarriers: int     # e.g., 56, 64, 114, 242
    num_antennas: int        # e.g., 2, 3, 4
    snr: float               # dB
    metadata: Dict[str, Any] # source, node_id, sequence, rssi_dbm, etc.
```

#### 3.2.2 WifiSample (src/sensing/rssi_collector.py)

```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float      # UNIX epoch seconds
    rssi_dbm: float       # Received signal strength
    noise_dbm: float      # Noise floor
    link_quality: float   # 0-1 normalized
    tx_bytes: int         # Cumulative
    rx_bytes: int         # Cumulative
    retry_count: int      # Cumulative
    interface: str        # Interface name
```

#### 3.2.3 RssiFeatures (src/sensing/feature_extractor.py)

```python
@dataclass
class RssiFeatures:
    # Time-domain
    mean: float; variance: float; std: float
    skewness: float; kurtosis: float; range: float; iqr: float
    # Frequency-domain
    dominant_freq_hz: float
    breathing_band_power: float  # 0.1-0.5 Hz
    motion_band_power: float     # 0.5-3.0 Hz
    total_spectral_power: float
    # Change-point
    change_points: List[int]; n_change_points: int
    # Metadata
    n_samples: int; duration_seconds: float; sample_rate_hz: float
```

#### 3.2.4 SensingResult (src/sensing/classifier.py)

```python
@dataclass
class SensingResult:
    motion_level: MotionLevel  # ABSENT / PRESENT_STILL / ACTIVE
    confidence: float          # 0.0-1.0
    presence_detected: bool
    rssi_variance: float
    motion_band_energy: float
    breathing_band_energy: float
    n_change_points: int
    details: str               # Human-readable classification rationale
```

#### 3.2.5 WebSocketConnection (src/api/websocket/connection_manager.py)

```python
class WebSocketConnection:
    websocket: WebSocket
    client_id: str           # UUID
    stream_type: str         # "pose", "events"
    zone_ids: List[str]
    config: Dict[str, Any]   # min_confidence, max_fps, etc.
    connected_at: datetime
    last_ping: datetime
    message_count: int
    is_active: bool
```

### 3.3 协议与配置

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
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes, signed i8)
```

Parser: `src/hardware/csi_extractor.py:ESP32BinaryParser`

#### 3.3.2 CSIProcessor 配置

```python
config = {
    'sampling_rate': 1000,        # Hz
    'window_size': 100,           # samples
    'overlap': 0.5,               # 0-1
    'noise_threshold': -90,       # dBm
    'human_detection_threshold': 0.8,
    'smoothing_factor': 0.9,
    'max_history_size': 500,
    'enable_preprocessing': True,
    'enable_feature_extraction': True,
    'enable_human_detection': True,
    'doppler_window': 64,
}
```

#### 3.3.3 PhaseSanitizer 配置

```python
config = {
    'unwrapping_method': 'numpy',  # 'numpy', 'scipy', 'custom'
    'outlier_threshold': 2.0,      # Z-score threshold
    'smoothing_window': 5,         # Moving average window
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': False,
    'noise_threshold': 0.05,
    'phase_range': (-np.pi, np.pi),
}
```

#### 3.3.4 ModalityTranslationNetwork 配置

```python
config = {
    'input_channels': 6,           # Amplitude(3) + Phase(3) for 3 antennas
    'output_channels': 256,
    'hidden_channels': [64, 128, 256],
    'kernel_size': 3,
    'stride': 1,
    'padding': 1,
    'dropout_rate': 0.1,
    'activation': 'relu',          # 'relu', 'leaky_relu', 'gelu'
    'normalization': 'batch',      # 'batch', 'instance', 'layer'
    'use_attention': True,
    'attention_heads': 8,
}
```

#### 3.3.5 DensePoseHead 配置

```python
config = {
    'input_channels': 256,
    'num_body_parts': 24,          # DensePose body parts
    'num_uv_coordinates': 2,       # U, V
    'hidden_channels': [128, 64],
    'kernel_size': 3,
    'padding': 1,
    'dropout_rate': 0.1,
    'use_deformable_conv': False,
    'use_fpn': True,               # Feature Pyramid Network
    'fpn_levels': [2, 3, 4, 5],
    'output_stride': 4,
}
```

### 3.4 命令与工具

#### 3.4.1 运行集成测试

```bash
# 运行所有集成测试
cd v1 && python -m pytest tests/integration/ -v

# 运行特定测试文件
python -m pytest tests/integration/test_csi_pipeline.py -v

# 运行 Windows 实时测试 (需要 Windows + WiFi)
python -m pytest tests/integration/test_windows_live_sensing.py -v -s

# 运行实时感知监控
python tests/integration/live_sense_monitor.py
```

#### 3.4.2 平台检测命令

```python
# Linux
/proc/net/wireless  # 读取 RSSI
iw dev {iface} station dump  # TX/RX bytes, retries

# Windows
netsh wlan show interfaces  # RSSI, Signal%, Channel

# macOS
# Swift CoreWLAN binary: src/sensing/mac_wifi.swift
```

---

## 4. 关键代码路径与文件引用

### 4.1 被测实现代码

| 组件 | 实现文件 | 行数 | 关键类/函数 |
|------|---------|------|------------|
| API 依赖注入 | `src/api/dependencies.py` | 467 | `get_pose_service()`, `get_current_user()`, `validate_zone_access()` |
| 健康检查端点 | `src/api/routers/health.py` | 421 | `health_check()`, `readiness_check()`, `liveness_check()` |
| 姿态端点 | `src/api/routers/pose.py` | 420 | `get_current_pose_estimation()`, `analyze_pose_data()` |
| 流端点 | `src/api/routers/stream.py` | 465 | `websocket_pose_stream()`, `websocket_events_stream()` |
| CSI 处理器 | `src/core/csi_processor.py` | 467 | `CSIProcessor.process_csi_data()`, `extract_features()` |
| 相位清洗器 | `src/core/phase_sanitizer.py` | 347 | `PhaseSanitizer.sanitize_phase()`, `unwrap_phase()` |
| 路由器接口 | `src/hardware/router_interface.py` | 241 | `RouterInterface.connect()`, `get_csi_data()` |
| CSI 提取器 | `src/hardware/csi_extractor.py` | 516 | `CSIExtractor.extract_csi()`, `ESP32BinaryParser.parse()` |
| 模态转换网络 | `src/models/modality_translation.py` | 301 | `ModalityTranslationNetwork.forward()`, `encode()`, `decode()` |
| DensePose 头 | `src/models/densepose_head.py` | 279 | `DensePoseHead.forward()`, `compute_total_loss()` |
| WebSocket 连接管理 | `src/api/websocket/connection_manager.py` | 461 | `ConnectionManager.connect()`, `broadcast()` |
| RSSI 采集器 | `src/sensing/rssi_collector.py` | 843 | `LinuxWifiCollector`, `WindowsWifiCollector`, `create_collector()` |
| 特征提取器 | `src/sensing/feature_extractor.py` | 331 | `RssiFeatureExtractor.extract()`, `cusum_detect()` |
| 分类器 | `src/sensing/classifier.py` | 201 | `PresenceClassifier.classify()` |
| 感知后端 | `src/sensing/backend.py` | 165 | `CommodityBackend.get_result()` |

### 4.2 测试代码结构

```
v1/tests/integration/
├── test_api_endpoints.py          # 338 lines, 6 test classes
│   ├── TestAPIEndpoints           # 12 endpoint tests
│   ├── TestAPIErrorHandling       # 1 error scenario test
│   ├── TestAPIAuthentication      # 1 auth test
│   └── TestAPIValidation          # 2 validation tests
├── test_authentication.py         # 571 lines, 5 test classes
│   ├── TestJWTAuthentication      # 5 JWT tests
│   ├── TestUserAuthentication     # 3 user auth tests
│   ├── TestAuthorizationDependencies  # 5 dependency tests
│   └── TestZoneAndRouterAccess    # 2 access control tests
├── test_csi_pipeline.py           # 353 lines, 1 test class
│   └── TestCSIPipeline            # 11 pipeline tests
├── test_full_system_integration.py # 447 lines, 2 test classes
│   ├── TestFullSystemIntegration  # 12 integration tests
│   └── TestSystemPerformance      # 3 performance tests
├── test_hardware_integration.py   # 663 lines, 6 test classes
│   ├── TestRouterConnection       # 5 connection tests
│   ├── TestMultiRouterManagement  # 3 multi-router tests
│   ├── TestCSIDataCollection      # 3 collection tests
│   ├── TestHardwareErrorHandling  # 4 error handling tests
│   └── TestHardwareConfiguration  # 3 config tests
├── test_inference_pipeline.py     # 459 lines, 1 test class
│   └── TestInferencePipeline      # 11 inference tests
├── test_pose_pipeline.py          # 577 lines, 3 test classes
│   ├── TestPosePipelineIntegration # 5 pipeline tests
│   ├── TestPipelinePerformance    # 3 performance tests
│   └── TestPipelineDataFlow       # 2 data flow tests
├── test_rate_limiting.py          # 565 lines, 5 test classes
│   ├── TestRateLimitingBasic      # 4 basic tests
│   ├── TestRateLimitMiddleware    # 3 middleware tests
│   ├── TestRateLimitingStrategies # 3 strategy tests
│   └── TestRateLimitingPerformance # 2 performance tests
├── test_streaming_pipeline.py     # 729 lines, 4 test classes
│   ├── TestStreamingPipelineBasic # 5 basic tests
│   ├── TestStreamingPipelineIntegration # 3 integration tests
│   ├── TestStreamingLatency       # 2 latency tests
│   └── TestStreamingResilience    # 2 resilience tests
├── test_websocket_streaming.py    # 419 lines, 4 test classes
│   ├── TestWebSocketStreaming     # 4 streaming tests
│   ├── TestWebSocketConnectionManager # 3 manager tests
│   └── TestWebSocketPerformance   # 2 performance tests
├── test_windows_live_sensing.py   # 156 lines, 2 test classes
│   ├── TestWindowsWifiCollectorLive # 3 live tests
│   └── TestFullPipelineLive       # 2 pipeline tests
└── live_sense_monitor.py          # 113 lines, executable script
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本约束 |
|------|------|---------|
| pytest | 测试框架 | core |
| pytest-asyncio | 异步测试 | async tests |
| fastapi | API 框架 | TestClient |
| httpx | HTTP 客户端 | async client |
| websockets | WebSocket 客户端 | WebSocket tests |
| torch | 深度学习 | ML pipeline |
| numpy | 数值计算 | CSI/data processing |
| scipy | 信号处理 | FFT, filtering |
| asyncssh | SSH 连接 | Router interface |
| psutil | 系统指标 | Health checks |
| jwt | JWT 认证 | Auth tests |

### 5.2 内部依赖

```
tests/integration/
  → src/api/dependencies.py
  → src/api/routers/*.py
  → src/api/websocket/connection_manager.py
  → src/core/csi_processor.py
  → src/core/phase_sanitizer.py
  → src/hardware/csi_extractor.py
  → src/hardware/router_interface.py
  → src/models/modality_translation.py
  → src/models/densepose_head.py
  → src/sensing/rssi_collector.py
  → src/sensing/feature_extractor.py
  → src/sensing/classifier.py
  → src/sensing/backend.py
  → src/services/*.py (mocked)
  → src/config/settings.py
```

### 5.3 硬件依赖

| 硬件 | 接口 | 测试覆盖 |
|------|------|---------|
| ESP32 CSI 节点 | UDP 5005 | ESP32BinaryParser |
| Atheros 路由器 | SSH + iw | RouterInterface (mocked) |
| Linux WiFi | /proc/net/wireless | LinuxWifiCollector (live) |
| Windows WiFi | netsh | WindowsWifiCollector (live) |
| macOS WiFi | CoreWLAN | MacosWifiCollector (live) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 测试设计风险

| 风险 | 描述 | 影响 | 缓解措施 |
|------|------|------|---------|
| Mock 过度使用 | 大量 Mock 可能掩盖真实集成问题 | 高 | 增加契约测试和 E2E 测试覆盖 |
| "should_fail_initially" 模式 | 测试注释表明预期初始失败，但实现可能已过时 | 中 | 定期运行测试验证，移除过时注释 |
| 平台特定测试 | Windows/macOS 测试在非目标平台跳过 | 中 | CI 矩阵覆盖多平台 |
| 硬件依赖 | CSI 硬件测试依赖实际设备 | 高 | 提供硬件模拟器，文档化设置步骤 |

#### 6.1.2 实现风险

| 风险 | 描述 | 位置 |
|------|------|------|
| CSI 解析未实现 | Atheros CSI 格式解析抛出 CSIExtractionError | `csi_extractor.py:268-274` |
| 路由器 CSI 解析未实现 | Real CSI parsing 需要硬件特定知识 | `router_interface.py:215-222` |
| UDP 超时 | ESP32 二进制模式可能超时 | `csi_extractor.py:512-516` |
| 内存泄漏 | RingBuffer 无上限可能导致 OOM | `rssi_collector.py:52-80` |

### 6.2 边界条件

#### 6.2.1 数据边界

| 边界 | 限制 | 处理 |
|------|------|------|
| CSI 批次大小 | 受 GPU 内存限制 | 分块处理 (chunk_size=4/10) |
| RSSI 采样率 | Windows netsh ~2 Hz max | 平台检测自动降级 |
| WebSocket 连接数 | 内存/文件描述符限制 | ConnectionManager 索引优化 |
| 限流内存 | 历史记录无自动清理 | _cleanup_old_requests() 手动调用 |

#### 6.2.2 时间边界

| 边界 | 要求 | 验证 |
|------|------|------|
| CSI 处理延迟 | <100ms | `test_pipeline_performance_meets_real_time_requirements` |
| 推理延迟 | <50ms (batch=4) | `test_inference_pipeline_performance_benchmarking` |
| 姿态估计 FPS | >5 FPS | `test_pipeline_throughput_should_fail_initially` |
| 流吞吐量 | >10 FPS | `test_pipeline_performance_should_fail_initially` |

### 6.3 改进建议

#### 6.3.1 测试改进

1. **契约测试**: 当前测试使用 Mock，建议增加 Pact 或类似契约测试验证服务间契约
   ```python
   # 建议: 使用 pact-python 验证 API 契约
   @pytest.mark.pact
   async def test_pose_service_contract():
       pact.given("pose service is healthy").upon_receiving("estimate poses").with_request(...)
   ```

2. **混沌测试**: 增加故障注入测试网络分区、服务崩溃
   ```python
   # 建议: 使用 chaos-monkey 模式
   async def test_with_network_partition():
       with NetworkPartition("router-001"):
           await pipeline.process_frame(data)  # 应优雅降级
   ```

3. **性能基准**: 当前性能测试阈值较宽松，建议建立基准数据库
   ```python
   # 建议: 使用 pytest-benchmark
   def test_inference_performance(benchmark):
       result = benchmark(inference_pipeline, data)
       assert result.stats.mean < 0.05  # 50ms
   ```

4. **覆盖率**: 增加分支覆盖和变异测试
   ```bash
   # 建议命令
   pytest --cov=src --cov-branch --cov-report=html
   mutmut run --paths-to-mutate=src/
   ```

#### 6.3.2 实现改进

1. **CSI 解析器**: 实现 Atheros CSI Tool 二进制格式解析
   ```python
   # 建议: 参考 Atheros CSI Tool MATLAB 解析器移植
   class AtherosCSIParser:
       def parse(self, raw_data: bytes) -> CSIData:
           # 实现二进制格式解析
   ```

2. **限流持久化**: 当前限流内存存储，建议增加 Redis 后端
   ```python
   # 建议: 支持分布式限流
   class RedisRateLimiter:
       def check_rate_limit(self, client_id: str) -> Dict:
           # 使用 Redis INCR + EXPIRE
   ```

3. **流背压**: 当前缓冲区满时丢弃帧，建议实现背压机制
   ```python
   # 建议: asyncio.Queue 满时阻塞或降级
   class BackPressureBuffer:
       async def put_frame(self, frame) -> bool:
           if self.buffer.qsize() > self.high_watermark:
               await self.apply_backpressure()
   ```

4. **可观测性**: 增加 OpenTelemetry 追踪
   ```python
   # 建议: 跨组件追踪
   with tracer.start_as_current_span("csi_pipeline") as span:
       span.set_attribute("batch_size", batch_size)
       result = await pipeline.process(data)
   ```

#### 6.3.3 架构改进

1. **事件溯源**: 将 CSI 处理管道改为事件驱动架构
   ```
   CSIReceived → CSIProcessed → FeaturesExtracted → PoseEstimated
   ```

2. **流处理框架**: 评估 Kafka Streams/Flink 替代当前自定义流处理

3. **模型服务**: 将 DensePose 推理拆分为独立服务，支持独立扩展

---

## 7. 附录

### 7.1 测试统计

| 指标 | 数值 |
|------|------|
| 测试文件数 | 12 |
| 测试类数 | 37 |
| 测试方法数 | ~150 |
| 代码行数 (测试) | ~5,800 |
| 被测代码行数 | ~4,500 |
| 测试:代码比例 | ~1.3:1 |

### 7.2 文件哈希 (用于变更检测)

```
# 生成命令: find v1/tests/integration -name "*.py" -exec sha256sum {} \;
# (实际哈希值在运行时生成)
```

### 7.3 相关文档

- `v1/src/api/dependencies.py` - 依赖注入实现
- `v1/src/api/routers/*.py` - API 端点实现
- `v1/src/core/*.py` - 核心处理逻辑
- `v1/src/hardware/*.py` - 硬件接口
- `v1/src/models/*.py` - 深度学习模型
- `v1/src/sensing/*.py` - 商品感知管道
- `v1/tests/unit/*.py` - 单元测试
- `v1/tests/e2e/*.py` - 端到端测试

---

*文档结束*
