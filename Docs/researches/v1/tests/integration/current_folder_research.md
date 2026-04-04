# WiFi-DensePose v1/tests/integration 深度研究文档

**研究范围**: `v1/tests/integration/` 目录下的集成测试代码及其依赖上下文  
**研究执行器**: kimi (k2p5)  
**文档生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/integration/` 是 WiFi-DensePose 项目的**集成测试层**，位于单元测试 (`v1/tests/unit/`) 和端到端测试 (`v1/tests/e2e/`) 之间。其核心职责是验证多个组件协同工作时的正确性，包括：

- **API 端点集成**: REST API 与业务服务的交互
- **数据流管道**: CSI 数据采集 → 处理 → 姿态估计的完整链路
- **硬件抽象层**: 路由器接口、CSI 提取器的集成
- **实时流处理**: WebSocket 连接管理与数据广播
- **认证授权**: JWT 令牌验证与权限控制
- **限流保护**: 请求频率控制与配额管理

### 1.2 测试哲学

该目录采用 **London School TDD (Mockist TDD)** 风格：
- 大量使用 `unittest.mock.AsyncMock` 和 `MagicMock` 隔离外部依赖
- 测试用例命名遵循 `test_<scenario>_should_fail_initially` 模式，体现"先写测试、后实现"的驱动开发理念
- 通过 mock 对象定义组件间契约，而非依赖真实实现

### 1.3 运行环境要求

| 测试文件 | 特殊环境要求 |
|---------|-------------|
| `test_windows_live_sensing.py` | Windows + 已连接 WiFi |
| `live_sense_monitor.py` | Windows + 已连接 WiFi (交互式) |
| 其他测试文件 | 纯 Python 环境，无特殊要求 |

---

## 2. 功能点目的

### 2.1 测试覆盖矩阵

| 测试文件 | 核心功能域 | 测试类数量 | 测试方法数量 | 主要 Mock 对象 |
|---------|-----------|-----------|-------------|---------------|
| `test_api_endpoints.py` | REST API | 4 | 15+ | PoseService, StreamService, HardwareService |
| `test_authentication.py` | JWT 认证 | 5 | 20+ | MockJWTService, MockUserService |
| `test_csi_pipeline.py` | CSI 数据处理 | 1 | 12 | CSIProcessor, PhaseSanitizer, RouterInterface |
| `test_full_system_integration.py` | 全系统集成 | 2 | 15+ | ServiceOrchestrator, DatabaseManager |
| `test_hardware_integration.py` | 硬件接口 | 5 | 20+ | MockRouterInterface, CSICollector |
| `test_inference_pipeline.py` | 深度学习推理 | 1 | 12 | ModalityTranslationNetwork, DensePoseHead |
| `test_pose_pipeline.py` | 姿态估计管道 | 3 | 15+ | MockCSIProcessor, MockPoseEstimator |
| `test_rate_limiting.py` | 限流控制 | 4 | 15+ | MockRateLimiter, SlidingWindowLimiter |
| `test_streaming_pipeline.py` | 实时流处理 | 4 | 15+ | MockStreamBuffer, MockWebSocketManager |
| `test_websocket_streaming.py` | WebSocket 通信 | 3 | 10+ | MockWebSocket, ConnectionManager |
| `test_windows_live_sensing.py` | Windows 硬件测试 | 2 | 5 | 无 (真实硬件) |
| `live_sense_monitor.py` | 交互式监控工具 | - | - | 无 (真实硬件) |

### 2.2 关键功能点详解

#### 2.2.1 API 端点测试 (`test_api_endpoints.py`)

**目的**: 验证 REST API 路由、请求验证、依赖注入的正确性

**测试场景**:
- 健康检查端点 (`/health/health`, `/health/ready`, `/health/live`, `/health/version`)
- 姿态估计端点 (`/pose/current`, `/pose/analyze`, `/pose/zones/{zone_id}/occupancy`)
- 流控制端点 (`/stream/status`, `/stream/start`, `/stream/stop`)
- 错误处理场景 (服务故障、验证失败)
- 认证场景 (JWT 验证、权限检查)

**技术特点**:
```python
# 使用 FastAPI TestClient 进行同步测试
from fastapi.testclient import TestClient

# 依赖覆盖模式
app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
```

#### 2.2.2 CSI 管道测试 (`test_csi_pipeline.py`)

**目的**: 验证 CSI 数据从硬件采集到预处理的完整链路

**数据流**:
```
RouterInterface.connect() → CSIExtractor.extract_csi_data() → 
CSIProcessor.process_csi_batch() → PhaseSanitizer.sanitize_phase_batch()
```

**关键测试点**:
- 端到端数据处理正确性
- 硬件连接失败处理
- CSI 提取超时处理
- 无效数据格式处理
- 跨阶段数据一致性
- 实时性能要求 (< 100ms)
- 并发处理支持

#### 2.2.3 推理管道测试 (`test_inference_pipeline.py`)

**目的**: 验证深度学习模型从 CSI 到 DensePose 输出的推理链路

**模型链**:
```
Raw CSI (complex64) → CSIProcessor → PhaseSanitizer → 
ModalityTranslationNetwork → DensePoseHead → 
{segmentation, uv_coordinates}
```

**关键测试点**:
- 端到端推理输出有效性
- 不同 batch size 处理
- 训练模式梯度流检查
- 推理性能基准 (< 50ms for batch=4)
- 边界情况处理 (零输入、噪声输入)
- 内存效率 (分块处理)
- 输出确定性 (eval 模式)
- 置信度估计

#### 2.2.4 硬件集成测试 (`test_hardware_integration.py`)

**目的**: 验证 WiFi 路由器通信和 CSI 数据采集

**MockRouterInterface 能力**:
- SSH 连接模拟 (带重试逻辑)
- 认证模拟 (用户名/密码验证)
- CSI 流控制 (start/stop)
- 状态查询 (固件版本、信号强度、温度、CPU 使用率)
- 心跳机制

**测试场景**:
- 单路由器连接/认证/CSI 启动
- 多路由器并发管理
- CSI 数据收集统计
- 不可靠路由器错误处理 (30% 故障率模拟)
- 配置验证 (频率 2.4-6GHz、带宽 20/40/80/160MHz)

#### 2.2.5 限流测试 (`test_rate_limiting.py`)

**目的**: 验证 API 请求频率控制机制

**限流策略**:
- **固定窗口**: 每分钟/每小时固定配额
- **滑动窗口**: 10 秒窗口，最大 3 请求
- **令牌桶**: 容量 5， refill rate 0.5 tokens/sec

**测试场景**:
- 正常请求通过
- 配额超限拒绝
- 客户端封禁/解封
- 端点特定限流
- 并发请求处理
- 内存清理机制

#### 2.2.6 实时流测试 (`test_streaming_pipeline.py`)

**目的**: 验证实时数据流从采集到客户端投递的链路

**核心组件**:
- `MockStreamBuffer`: asyncio.Queue 实现，支持溢出丢弃
- `MockStreamProcessor`: 30 FPS 处理速率，可配置错误率
- `MockWebSocketManager`: 客户端管理、消息广播

**关键指标**:
- 端到端延迟 < 200ms
- 吞吐量 > 10 FPS
- 丢帧率 < 10%
- 内存使用稳定 (< 100MB 增长)

#### 2.2.7 WebSocket 测试 (`test_websocket_streaming.py`)

**目的**: 验证 WebSocket 连接管理和消息协议

**消息类型**:
- `connection_established`: 连接确认
- `ping`/`pong`: 心跳
- `update_config`: 配置更新
- `pose_update`: 姿态数据推送
- `error`: 错误通知

**测试场景**:
- 连接建立/断开
- 消息处理
- 事件流订阅
- 并发连接 (10+ 客户端)
- 消息吞吐量 (100 msg/sec)

#### 2.2.8 Windows 实时感知测试 (`test_windows_live_sensing.py`)

**目的**: 在真实 Windows WiFi 硬件上验证 ADR-013 商品感知管道

**依赖**:
- Windows 操作系统
- `netsh wlan show interfaces` 可用
- 已连接 WiFi 网络

**测试管道**:
```
WindowsWifiCollector → RssiFeatureExtractor → PresenceClassifier
```

**输出指标**:
- RSSI 范围 (-100 到 0 dBm)
- 链路质量 (0-1)
- 运动级别 (absent/present_still/active)
- 置信度 (0-1)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 数据格式

```python
# v1/src/hardware/csi_extractor.py
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray  # Shape: (num_antennas, num_subcarriers)
    phase: np.ndarray      # Shape: (num_antennas, num_subcarriers)
    frequency: float       # Hz
    bandwidth: float       # Hz
    num_subcarriers: int
    num_antennas: int
    snr: float
    metadata: Dict[str, Any]
```

#### 3.1.2 姿态估计结果

```python
# v1/tests/integration/test_pose_pipeline.py
@dataclass
class PoseResult:
    timestamp: datetime
    frame_id: str
    persons: List[Dict[str, Any]]  # 包含 confidence, bounding_box, keypoints
    zone_summary: Dict[str, int]   # 区域人数统计
    processing_time_ms: float
    confidence_scores: List[float]
    metadata: Dict[str, Any]
```

#### 3.1.3 流帧结构

```python
# v1/tests/integration/test_streaming_pipeline.py
@dataclass
class StreamFrame:
    frame_id: str
    timestamp: datetime
    router_id: str
    pose_data: Dict[str, Any]
    processing_time_ms: float
    quality_score: float
```

### 3.2 核心处理流程

#### 3.2.1 CSI 处理管道

```python
# v1/src/core/csi_processor.py 核心流程
class CSIProcessor:
    async def process_csi_data(self, csi_data: CSIData) -> HumanDetectionResult:
        # 1. 预处理 (去噪、加窗、归一化)
        preprocessed = self.preprocess_csi_data(csi_data)
        
        # 2. 特征提取 (幅度、相位、相关性、多普勒)
        features = self.extract_features(preprocessed)
        
        # 3. 人体检测
        detection = self.detect_human_presence(features)
        
        # 4. 历史记录更新
        self.add_to_history(csi_data)
        
        return detection
```

#### 3.2.2 推理管道

```python
# v1/tests/integration/test_inference_pipeline.py 验证的流程
def test_end_to_end_inference_pipeline_produces_valid_output(self):
    # 1. CSI 处理
    processed_csi = csi_processor.process_csi_batch(mock_raw_csi_input)
    
    # 2. 相位清洗
    sanitized_csi = phase_sanitizer.sanitize_phase_batch(processed_csi)
    
    # 3. 模态转换 (CSI → 视觉特征)
    visual_features = translation_network(sanitized_csi)
    
    # 4. DensePose 预测
    densepose_output = densepose_head(visual_features)
    
    # 输出: {segmentation: Tensor, uv_coordinates: Tensor}
```

#### 3.2.3 WebSocket 连接管理

```python
# v1/src/api/websocket/connection_manager.py
class ConnectionManager:
    async def connect(self, websocket, stream_type, zone_ids=None, **config) -> str:
        client_id = str(uuid.uuid4())
        connection = WebSocketConnection(...)
        self.connections[client_id] = connection
        self.connections_by_type[stream_type].add(client_id)
        # 索引更新...
        return client_id
    
    async def broadcast(self, data, stream_type=None, zone_ids=None) -> int:
        matching_clients = self._get_matching_clients(...)
        for client_id in matching_clients:
            await self.send_to_client(client_id, data)
```

### 3.3 协议与接口

#### 3.3.1 REST API 端点

| 端点 | 方法 | 依赖服务 | 认证要求 |
|-----|------|---------|---------|
| `/health/health` | GET | hardware, pose, stream | 可选 |
| `/health/ready` | GET | - | 无 |
| `/health/live` | GET | - | 无 |
| `/pose/current` | GET | pose_service | 可选 |
| `/pose/analyze` | POST | pose_service | 必需 |
| `/pose/zones/{id}/occupancy` | GET | pose_service | 可选 |
| `/stream/status` | GET | stream_service | 无 |
| `/stream/start` | POST | stream_service | 必需 |
| `/stream/stop` | POST | stream_service | 必需 |

#### 3.3.2 WebSocket 端点

| 端点 | 查询参数 | 功能 |
|-----|---------|------|
| `/ws/pose` | zone_ids, min_confidence, max_fps, token | 实时姿态流 |
| `/ws/events` | event_types, zone_ids, token | 事件流 |

#### 3.3.3 JWT 认证流程

```python
# v1/tests/integration/test_authentication.py 验证的流程
class MockJWTService:
    def create_token(self, user_data: Dict) -> str:
        payload = {**user_data, "exp": datetime.utcnow() + timedelta(hours=1)}
        return jwt.encode(payload, self.secret, algorithm="HS256")
    
    def verify_token(self, token: str) -> Dict:
        try:
            return jwt.decode(token, self.secret, algorithms=["HS256"])
        except jwt.ExpiredSignatureError:
            raise HTTPException(status_code=401, detail="Token has expired")
```

### 3.4 配置参数

#### 3.4.1 CSI 处理器配置

```python
mock_processor_config = {
    'window_size': 100,
    'overlap': 0.5,
    'filter_type': 'butterworth',
    'filter_order': 4,
    'cutoff_frequency': 50,
    'normalization': 'minmax',
    'outlier_threshold': 3.0
}
```

#### 3.4.2 相位清洗器配置

```python
mock_sanitizer_config = {
    'unwrap_method': 'numpy',  # 或 'scipy', 'custom'
    'smoothing_window': 5,
    'outlier_threshold': 2.0,
    'interpolation_method': 'linear',
    'phase_correction': True
}
```

#### 3.4.3 模态转换网络配置

```python
mock_translation_config = {
    'input_channels': 6,
    'output_channels': 256,
    'hidden_channels': [64, 128, 256],
    'kernel_sizes': [7, 5, 3],
    'strides': [2, 2, 1],
    'dropout_rate': 0.1,
    'use_attention': True,
    'attention_heads': 8
}
```

#### 3.4.4 DensePose 头配置

```python
mock_densepose_config = {
    'input_channels': 256,
    'num_body_parts': 24,
    'num_uv_coordinates': 2,
    'hidden_channels': [128, 64],
    'kernel_size': 3,
    'use_fpn': True,
    'fpn_levels': [2, 3, 4, 5]
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件 → 被测实现 映射

| 测试文件 | 被测实现文件 | 关键被测类/函数 |
|---------|-------------|----------------|
| `test_api_endpoints.py` | `v1/src/api/routers/health.py` | `health_check()`, `readiness_check()` |
| | `v1/src/api/routers/pose.py` | `get_current_pose_estimation()`, `analyze_pose_data()` |
| | `v1/src/api/routers/stream.py` | `get_stream_status()`, `start_streaming()` |
| | `v1/src/api/dependencies.py` | `get_pose_service()`, `get_current_user()` |
| `test_authentication.py` | `v1/src/api/dependencies.py` | `get_current_user()`, `require_permission()` |
| `test_csi_pipeline.py` | `v1/src/core/csi_processor.py` | `CSIProcessor.process_csi_batch()` |
| | `v1/src/core/phase_sanitizer.py` | `PhaseSanitizer.sanitize_phase_batch()` |
| | `v1/src/hardware/router_interface.py` | `RouterInterface.connect()` |
| | `v1/src/hardware/csi_extractor.py` | `CSIExtractor.extract_csi_data()` |
| `test_inference_pipeline.py` | `v1/src/models/modality_translation.py` | `ModalityTranslationNetwork.forward()` |
| | `v1/src/models/densepose_head.py` | `DensePoseHead.forward()`, `compute_total_loss()` |
| `test_hardware_integration.py` | `v1/src/hardware/router_interface.py` | `RouterInterface` (完整类) |
| | `v1/src/services/hardware_service.py` | `HardwareService` |
| `test_pose_pipeline.py` | `v1/src/services/pose_service.py` | `PoseService.estimate_poses()` |
| `test_rate_limiting.py` | `v1/src/api/middleware/rate_limit.py` | 限流中间件 |
| `test_streaming_pipeline.py` | `v1/src/services/stream_service.py` | `StreamService` |
| | `v1/src/api/websocket/connection_manager.py` | `ConnectionManager` |
| `test_websocket_streaming.py` | `v1/src/api/websocket/connection_manager.py` | `ConnectionManager` |
| | `v1/src/api/routers/stream.py` | `websocket_pose_stream()`, `handle_websocket_message()` |
| `test_windows_live_sensing.py` | `v1/src/sensing/rssi_collector.py` | `WindowsWifiCollector` |
| | `v1/src/sensing/feature_extractor.py` | `RssiFeatureExtractor` |
| | `v1/src/sensing/classifier.py` | `PresenceClassifier` |

### 4.2 核心实现文件详解

#### 4.2.1 CSI 处理器 (`v1/src/core/csi_processor.py`)

- **行数**: 467 行
- **核心类**: `CSIProcessor`
- **关键方法**:
  - `preprocess_csi_data()`: 去噪、加窗、归一化
  - `extract_features()`: 提取幅度、相位、相关性、多普勒特征
  - `detect_human_presence()`: 人体检测逻辑
  - `process_csi_data()`: 完整处理管道
- **性能优化**: 使用 `_phase_cache` 实现 O(1) 多普勒特征提取

#### 4.2.2 相位清洗器 (`v1/src/core/phase_sanitizer.py`)

- **行数**: 347 行
- **核心类**: `PhaseSanitizer`
- **关键方法**:
  - `unwrap_phase()`: 相位解缠绕 (numpy/scipy/custom)
  - `remove_outliers()`: Z-score 异常值检测与插值
  - `smooth_phase()`: 移动平均平滑
  - `filter_noise()`: Butterworth 低通滤波

#### 4.2.3 模态转换网络 (`v1/src/models/modality_translation.py`)

- **行数**: 301 行
- **核心类**: `ModalityTranslationNetwork`
- **架构**: Encoder-Decoder + 可选 MultiheadAttention
- **输入**: CSI 数据 (batch, channels, height, width)
- **输出**: 视觉特征 (batch, 256, H, W)

#### 4.2.4 DensePose 头 (`v1/src/models/densepose_head.py`)

- **行数**: 279 行
- **核心类**: `DensePoseHead`
- **输出**:
  - `segmentation`: (batch, 25, H, W) - 24 身体部位 + 背景
  - `uv_coordinates`: (batch, 2, H, W) - UV 坐标 [0,1]
- **损失函数**: CrossEntropy (分割) + L1 (UV)

#### 4.2.5 WebSocket 连接管理器 (`v1/src/api/websocket/connection_manager.py`)

- **行数**: 461 行
- **核心类**: `ConnectionManager`, `WebSocketConnection`
- **索引结构**:
  - `connections: Dict[str, WebSocketConnection]`
  - `connections_by_type: Dict[str, Set[str]]`
  - `connections_by_zone: Dict[str, Set[str]]`
- **后台任务**: 每分钟清理不活跃连接，每 2 分钟发送心跳

#### 4.2.6 RSSI 收集器 (`v1/src/sensing/rssi_collector.py`)

- **行数**: 843 行
- **核心类**: `LinuxWifiCollector`, `WindowsWifiCollector`, `MacosWifiCollector`, `SimulatedCollector`
- **数据格式**: `WifiSample` (timestamp, rssi_dbm, noise_dbm, link_quality, ...)
- **工厂函数**: `create_collector()` - 自动检测平台并返回合适的收集器

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 依赖包 | 用途 | 关键使用位置 |
|-------|------|-------------|
| `fastapi` | Web 框架 | API 路由、依赖注入、WebSocket |
| `pytest` | 测试框架 | 所有测试文件 |
| `pytest-asyncio` | 异步测试 | `test_*.py` 中的 async 测试 |
| `numpy` | 数值计算 | CSI 数据处理、特征提取 |
| `torch` | 深度学习 | 模型推理管道 |
| `scipy` | 信号处理 | 滤波、FFT、相位处理 |
| `pyjwt` | JWT 认证 | 认证测试 |
| `asyncssh` | SSH 连接 | 路由器接口 |
| `psutil` | 系统监控 | 健康检查、资源监控 |

### 5.2 内部模块依赖图

```
v1/tests/integration/
    ├── test_api_endpoints.py
    │   └── 依赖: src.api.routers.*, src.api.dependencies
    ├── test_csi_pipeline.py
    │   └── 依赖: src.core.*, src.hardware.*
    ├── test_inference_pipeline.py
    │   └── 依赖: src.core.*, src.models.*
    ├── test_hardware_integration.py
    │   └── 依赖: src.hardware.*
    ├── test_streaming_pipeline.py
    │   └── 依赖: src.services.stream_service
    ├── test_websocket_streaming.py
    │   └── 依赖: src.api.websocket.connection_manager
    └── test_windows_live_sensing.py
        └── 依赖: src.sensing.*
```

### 5.3 外部系统交互

| 外部系统 | 交互方式 | 用途 |
|---------|---------|------|
| WiFi 路由器 | SSH (asyncssh) | CSI 数据采集 |
| ESP32 设备 | UDP (端口 5005) | 二进制 CSI 帧接收 |
| Windows WiFi | netsh 命令 | RSSI 采集 |
| Linux WiFi | /proc/net/wireless, iw | RSSI 采集 |
| macOS WiFi | Swift CoreWLAN 工具 | RSSI 采集 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试层面风险

| 风险 | 严重程度 | 描述 |
|-----|---------|------|
| Mock 过度依赖 | 中 | 大量使用 mock 可能掩盖真实组件间的集成问题 |
| 硬件测试覆盖不足 | 高 | 仅 `test_windows_live_sensing.py` 涉及真实硬件，且仅限 Windows |
| 性能测试基准缺失 | 中 | 性能测试使用固定阈值 (如 50ms)，未考虑硬件差异 |
| 并发测试不充分 | 中 | 并发测试使用 threading，未充分测试 asyncio 并发 |

#### 6.1.2 实现层面风险

| 风险 | 严重程度 | 描述 |
|-----|---------|------|
| CSI 解析未实现 | 高 | `RouterInterface._parse_csi_response()` 始终抛出异常 |
| Atheros 格式不支持 | 高 | `RouterCSIParser._parse_atheros_format()` 未实现 |
| 模型权重加载缺失 | 中 | `PoseService._initialize_models()` 中权重加载被注释 |
| WebSocket 清理任务可能泄漏 | 低 | `ConnectionManager._cleanup_task` 在异常时可能未正确取消 |

### 6.2 边界条件

#### 6.2.1 数据规模边界

```python
# CSI 数据
max_history_size = 500  # CSIProcessor
buffer_size = 1024      # CSIExtractor

# WebSocket
max_size = 100          # StreamBuffer
stale_threshold = 5 min # ConnectionManager 清理阈值

# 限流
requests_per_minute = 60
requests_per_hour = 1000
```

#### 6.2.2 网络边界

- SSH 连接超时: 10 秒 (RouterInterface)
- 命令执行超时: 30 秒
- UDP 读取超时: configurable (CSIExtractor)
- WebSocket ping 间隔: configurable (StreamService)

#### 6.2.3 硬件边界

- 频率范围: 2.4GHz - 6GHz
- 带宽选项: 20/40/80/160 MHz
- 采样率: 100 - 10000 Hz
- 天线数: 1-4 (典型)
- 子载波数: 56 (20MHz) / 114 (40MHz) / 242 (80MHz)

### 6.3 改进建议

#### 6.3.1 测试改进

1. **增加真实硬件测试**
   - 添加 Linux WiFi 实时测试 (类似 Windows 测试)
   - 添加 ESP32 UDP 接收测试
   - 设置硬件测试标记 (pytest marker) 以便选择性运行

2. **增强并发测试**
   ```python
   # 建议添加
   async def test_concurrent_csi_processing():
       # 使用 asyncio.gather 测试真实并发
       tasks = [process_csi_batch(data) for _ in range(100)]
       results = await asyncio.gather(*tasks)
   ```

3. **添加模糊测试**
   ```python
   # 建议添加
   @given(st.lists(st.floats(), min_size=100, max_size=1000))
   def test_csi_processor_with_random_input(data):
       # 使用 Hypothesis 进行属性测试
   ```

#### 6.3.2 实现改进

1. **完成 CSI 解析实现**
   - 实现 Atheros CSI Tool 二进制格式解析
   - 实现 Intel 5300 CSI 格式解析
   - 添加 ESP32 CSI 文本格式解析

2. **增强错误恢复**
   ```python
   # 建议添加指数退避重试
   async def connect_with_backoff(self, max_retries=5):
       for attempt in range(max_retries):
           try:
               return await self.connect()
           except ConnectionError:
               wait = min(2 ** attempt, 60)
               await asyncio.sleep(wait)
   ```

3. **优化内存使用**
   - 使用生成器替代列表返回大量 CSI 样本
   - 实现 CSI 数据压缩/降采样
   - 添加内存使用监控和告警

#### 6.3.3 监控改进

1. **添加性能指标收集**
   ```python
   # 建议添加 Prometheus 指标
   PROCESSING_TIME = Histogram('csi_processing_seconds', 'CSI processing time')
   QUEUE_SIZE = Gauge('stream_buffer_size', 'Current stream buffer size')
   ```

2. **增强日志记录**
   - 添加结构化日志 (JSON 格式)
   - 添加请求追踪 ID
   - 添加性能剖析日志

#### 6.3.4 架构改进

1. **引入消息队列**
   - 使用 Redis/RabbitMQ 解耦 CSI 采集与处理
   - 实现背压机制防止内存溢出

2. **微服务拆分**
   - 将 CSI 采集、姿态估计、流服务拆分为独立服务
   - 使用 gRPC 进行服务间通信

---

## 7. 附录

### 7.1 测试运行命令

```bash
# 运行所有集成测试
cd v1 && python -m pytest tests/integration/ -v

# 运行特定测试文件
python -m pytest tests/integration/test_csi_pipeline.py -v

# 运行 Windows 实时测试 (需要 Windows + WiFi)
python -m pytest tests/integration/test_windows_live_sensing.py -v -s

# 运行实时感知监控 (交互式)
python tests/integration/live_sense_monitor.py

# 生成覆盖率报告
python -m pytest tests/integration/ --cov=src --cov-report=html
```

### 7.2 关键配置环境变量

```bash
# 认证
JWT_SECRET_KEY=<secret>
JWT_ALGORITHM=HS256

# 硬件
ROUTER_SSH_USERNAME=admin
ROUTER_SSH_PASSWORD=<password>
WIFI_INTERFACE=wlan0

# 功能开关
ENABLE_AUTHENTICATION=false
ENABLE_RATE_LIMITING=true
MOCK_POSE_DATA=false
MOCK_HARDWARE=false
```

### 7.3 相关 ADR 文档

| ADR | 描述 | 相关测试 |
|-----|------|---------|
| ADR-013 | Commodity WiFi Sensing Pipeline | `test_windows_live_sensing.py` |
| ADR-018 | ESP32 Binary CSI Frame Format | `test_csi_pipeline.py` |
| ADR-049 | WiFi Collector Factory | `test_windows_live_sensing.py` |

---

*文档结束*
