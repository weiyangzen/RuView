# WiFi-DensePose 模块深度研究文档

**研究范围**: `/home/sansha/Github/RuView/wifi_densepose/`  
**版本**: 1.2.0  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`wifi_densepose` 是 WiFi-DensePose 系统的 **Python 高层入口模块**，提供简化的 facade 接口供外部调用。它是整个系统的门面层，封装了底层复杂的 v1 服务架构，使用户能够通过简单的 API 快速启动和使用系统。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **Facade 封装** | 提供 `WiFiDensePose` 类作为统一入口，隐藏底层 ServiceOrchestrator 复杂性 |
| **生命周期管理** | 封装系统启动、运行、停止的完整生命周期 |
| **API 简化** | 将底层异步 API 转换为同步阻塞接口，降低使用门槛 |
| **路径注入** | 自动处理 v1 源码路径注入，确保模块可独立运行 |

### 1.3 使用场景

```python
# 典型使用场景 - Quick Start 模式
from wifi_densepose import WiFiDensePose

# 场景1: 简单启动
system = WiFiDensePose()
system.start()
poses = system.get_latest_poses()
system.stop()

# 场景2: 上下文管理器
with WiFiDensePose() as system:
    poses = system.get_latest_poses()
```

---

## 2. 功能点目的

### 2.1 WiFiDensePose 类功能分解

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFiDensePose (Facade)                   │
├─────────────────────────────────────────────────────────────┤
│  __init__(host, port, **kwargs)                              │
│    ├── 配置存储 (self.host, self.port, self._config)         │
│    └── 状态初始化 (_orchestrator=None, _running=False)       │
├─────────────────────────────────────────────────────────────┤
│  start() → 同步阻塞启动                                       │
│    └── _async_start() → 异步初始化                           │
│        ├── get_settings() → 加载配置                         │
│        ├── ServiceOrchestrator(settings) → 创建编排器         │
│        ├── initialize() → 初始化所有服务                     │
│        └── start() → 启动后台任务                            │
├─────────────────────────────────────────────────────────────┤
│  stop() → 同步阻塞停止                                        │
│    └── _orchestrator.shutdown() → 优雅关闭                   │
├─────────────────────────────────────────────────────────────┤
│  get_latest_poses() → 获取最新姿态数据                        │
│    └── _fetch_poses() → 异步获取                             │
│        └── pose_service.get_latest() → 服务层调用            │
├─────────────────────────────────────────────────────────────┤
│  上下文管理器支持                                             │
│    ├── __enter__() → start()                                 │
│    └── __exit__() → stop()                                   │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 功能点详细说明

| 功能点 | 目的 | 关键实现 |
|--------|------|----------|
| `start()` | 启动完整系统 | 使用 `loop.run_until_complete()` 将异步启动转为同步 |
| `stop()` | 优雅关闭系统 | 调用 orchestrator.shutdown() 清理所有资源 |
| `get_latest_poses()` | 获取检测到的姿态 | 委托给 pose_service.get_latest() |
| `version()` | 返回版本信息 | 静态方法返回 `__version__` |
| 路径注入 | 确保 v1 源码可导入 | 动态修改 `sys.path` 插入 `../v1` |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 系统启动流程

```
用户调用 start()
    │
    ▼
_get_or_create_event_loop()  ──→ 获取/创建事件循环
    │
    ▼
loop.run_until_complete(_async_start())
    │
    ├── 从 v1.src.config.settings 导入 get_settings
    ├── 从 v1.src.services.orchestrator 导入 ServiceOrchestrator
    │
    ▼
settings = get_settings() ──→ 加载 Pydantic 配置（环境变量 + .env）
    │
    ▼
orchestrator = ServiceOrchestrator(settings)
    │
    ├── 初始化 Core Services (health_service, metrics_service)
    ├── 初始化 Application Services (hardware, pose, stream)
    └── 初始化 PoseStreamHandler
    │
    ▼
orchestrator.initialize() ──→ 初始化所有服务
    │
    ├── health_service.initialize()
    ├── metrics_service.initialize()
    ├── hardware_service.initialize() → RouterInterface 连接
    ├── pose_service.initialize() → CSIProcessor + DensePose 模型
    └── stream_service.initialize()
    │
    ▼
orchestrator.start() ──→ 启动后台任务
    │
    ├── health_check_loop() ──→ 定期健康检查
    ├── metrics_collection_loop() ──→ 指标收集
    └── pose_stream_handler.start_streaming() ──→ WebSocket 流
    │
    ▼
_running = True
```

#### 3.1.2 CSI 数据处理流程

```
Hardware Service (数据收集层)
    │
    ├── _data_collection_loop() ──→ 轮询硬件
    │       └── router_interface.get_csi_data()
    │               └── CSIExtractor.extract_csi()
    │                       └── ESP32BinaryParser.parse() / ESP32CSIParser.parse()
    │                               └── 解析二进制/文本 CSI 帧
    │
    ▼
CSI Data (CSIData dataclass)
    ├── timestamp: datetime
    ├── amplitude: np.ndarray (n_antennas, n_subcarriers)
    ├── phase: np.ndarray (n_antennas, n_subcarriers)
    ├── frequency: float (Hz)
    ├── bandwidth: float (Hz)
    └── snr: float
    │
    ▼
Pose Service (处理层)
    │
    ├── process_csi_data()
    │       └── _process_csi()
    │               ├── CSIData 对象创建
    │               ├── CSIProcessor.process_csi_data()
    │               │       ├── preprocess_csi_data() ──→ 噪声去除/窗口/归一化
    │               │       ├── extract_features() ──→ 特征提取
    │               │       │       ├── _extract_amplitude_features()
    │               │       │       ├── _extract_phase_features()
    │               │       │       ├── _extract_correlation_features()
    │               │       │       └── _extract_doppler_features() ──→ FFT 多普勒
    │               │       └── detect_human_presence() ──→ 人体检测
    │               └── PhaseSanitizer.sanitize() ──→ 相位解卷绕/平滑
    │
    ▼
Neural Network Inference (推理层)
    │
    ├── ModalityTranslationNetwork ──→ CSI → 视觉特征转换
    │       ├── Encoder (Conv2d + BatchNorm + ReLU)
    │       ├── Attention (MultiheadAttention, optional)
    │       └── Decoder (ConvTranspose2d 上采样)
    │
    └── DensePoseHead ──→ 姿态估计
            ├── Shared Conv Layers
            ├── Segmentation Head ──→ 身体部位分割
            └── UV Regression Head ──→ UV 坐标回归
    │
    ▼
Pose Output
    ├── person_id
    ├── confidence
    ├── keypoints (17 COCO 格式关键点)
    ├── bounding_box
    ├── activity (standing/sitting/walking/lying)
    └── timestamp
```

#### 3.1.3 WebSocket 实时流流程

```
PoseStreamHandler.start_streaming()
    │
    ▼
_stream_loop() @ 30 FPS
    │
    ├── pose_service.get_current_pose_data()
    │       └── estimate_poses() → 处理所有区域
    │
    ├── _process_and_broadcast_pose_data()
    │       ├── PoseStreamData 模型验证 (Pydantic)
    │       └── 按 zone_id 分组
    │
    └── _broadcast_pose_data()
            └── connection_manager.broadcast()
                    └── websocket.send_text(json.dumps(data))
```

### 3.2 数据结构

#### 3.2.1 CSIData (CSI 原始数据)

```python
@dataclass
class CSIData:
    timestamp: datetime          # UTC 时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float             # 载波频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量 (典型值: 56/114/242)
    num_antennas: int            # 天线数量 (典型值: 3)
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 附加元数据
```

#### 3.2.2 CSIFeatures (提取特征)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 幅度均值 (n_subcarriers,)
    amplitude_variance: np.ndarray       # 幅度方差 (n_subcarriers,)
    phase_difference: np.ndarray         # 相位差 (n_subcarriers-1,)
    correlation_matrix: np.ndarray       # 天线间相关性 (n_antennas, n_antennas)
    doppler_shift: np.ndarray            # 多普勒频移 (64 bins)
    power_spectral_density: np.ndarray   # 功率谱密度 (128 bins)
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 HumanDetectionResult (检测结果)

```python
@dataclass
class HumanDetectionResult:
    human_detected: bool         # 是否检测到人体
    confidence: float            # 置信度 (0-1)
    motion_score: float          # 运动分数
    timestamp: datetime
    features: CSIFeatures        # 关联特征
    metadata: Dict[str, Any]
```

### 3.3 协议与格式

#### 3.3.1 ESP32 二进制 CSI 帧格式 (ADR-018)

```
Offset  Size  Field                    Description
─────────────────────────────────────────────────────────
0       4     Magic                    0xC5110001 (LE)
4       1     Node ID                  节点标识
5       1     Num Antennas             天线数量
6       2     Num Subcarriers          子载波数量 (LE u16)
8       4     Frequency MHz            频率 (LE u32)
12      4     Sequence Number          序列号 (LE u32)
16      1     RSSI                     信号强度 (i8)
17      1     Noise Floor              噪声底 (i8)
18      2     Reserved                 保留
20      N*2   I/Q Pairs                I/Q 数据对 (signed i8)

其中 N = n_antennas * n_subcarriers
I/Q 数据格式: [I0, Q0, I1, Q1, ...]
```

#### 3.3.2 ESP32 文本 CSI 格式

```
CSI_DATA:<timestamp>,<antennas>,<subcarriers>,<freq_mhz>,<bw_mhz>,<snr>,[<amplitude_values>],[<phase_values>]

示例:
CSI_DATA:1234567890,3,56,2400,20,15.5,[1.0,2.0,...],[0.5,1.5,...]
```

#### 3.3.3 WebSocket 消息格式

```json
{
  "type": "pose_data",
  "timestamp": "2026-04-05T05:49:10.280070",
  "zone_id": "living_room",
  "data": {
    "pose": {
      "persons": [
        {
          "person_id": "0",
          "confidence": 0.85,
          "keypoints": [
            {"name": "nose", "x": 0.5, "y": 0.3, "confidence": 0.92}
          ],
          "bounding_box": {"x": 0.2, "y": 0.1, "width": 0.3, "height": 0.6},
          "activity": "standing"
        }
      ]
    },
    "confidence": 0.85,
    "activity": "standing"
  },
  "metadata": {
    "frame_id": "frame_1712287750",
    "processing_time_ms": 45.2
  }
}
```

### 3.4 命令与配置

#### 3.4.1 环境变量配置 (关键项)

```bash
# 核心功能开关
MOCK_POSE_DATA=false              # 是否使用模拟姿态数据
MOCK_HARDWARE=false               # 是否使用模拟硬件
ENABLE_REAL_TIME_PROCESSING=true  # 启用实时处理

# CSI 处理参数
CSI_SAMPLING_RATE=1000            # CSI 采样率 (Hz)
CSI_WINDOW_SIZE=512               # 处理窗口大小
CSI_OVERLAP=0.5                   # 窗口重叠率
CSI_NOISE_THRESHOLD=0.1           # 噪声阈值
CSI_HUMAN_DETECTION_THRESHOLD=0.8 # 人体检测阈值

# 姿态估计参数
POSE_CONFIDENCE_THRESHOLD=0.5     # 姿态置信度阈值
POSE_MAX_PERSONS=10               # 最大检测人数
POSE_PROCESSING_BATCH_SIZE=32     # 批处理大小

# 流式传输
STREAM_FPS=30                     # 流式帧率
WEBSOCKET_PING_INTERVAL=60        # WebSocket 心跳间隔 (秒)
```

#### 3.4.2 依赖注入配置

```python
# src/api/dependencies.py

@lru_cache()
def get_pose_service() -> PoseService:
    settings = get_settings()
    domain_config = get_domain_config()
    return PoseService(settings=settings, domain_config=domain_config)

@lru_cache()
def get_hardware_service() -> HardwareService:
    settings = get_settings()
    domain_config = get_domain_config()
    return HardwareService(settings=settings, domain_config=domain_config)

@lru_cache()
def get_stream_service() -> StreamService:
    settings = get_settings()
    domain_config = get_domain_config()
    return StreamService(settings=settings, domain_config=domain_config)
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块文件结构

```
wifi_densepose/
└── __init__.py              # 137 行 - Facade 主入口

v1/src/                      # 实际实现层
├── services/
│   ├── orchestrator.py      # 395 行 - 服务编排器
│   ├── pose_service.py      # 856 行 - 姿态估计服务
│   ├── hardware_service.py  # 482 行 - 硬件服务
│   └── stream_service.py    # 397 行 - 流式服务
├── core/
│   ├── csi_processor.py     # 467 行 - CSI 处理器
│   └── phase_sanitizer.py   # 347 行 - 相位净化器
├── hardware/
│   └── csi_extractor.py     # 516 行 - CSI 提取器
├── models/
│   ├── densepose_head.py    # 279 行 - DensePose 头部网络
│   └── modality_translation.py  # 301 行 - 模态转换网络
├── api/
│   ├── dependencies.py      # 467 行 - 依赖注入
│   ├── routers/
│   │   └── pose.py          # 420 行 - REST API 路由
│   └── websocket/
│       └── pose_stream.py   # 384 行 - WebSocket 流处理器
├── config/
│   ├── settings.py          # 437 行 - 应用配置
│   └── domains.py           # 481 行 - 域配置
└── testing/
    └── mock_pose_generator.py  # 301 行 - 模拟数据生成器
```

### 4.2 核心调用链

```
wifi_densepose/__init__.py
    └── WiFiDensePose.start()
        └── v1/src/services/orchestrator.py
            └── ServiceOrchestrator.initialize()
                ├── v1/src/services/pose_service.py
                │   └── PoseService.initialize()
                │       ├── v1/src/core/csi_processor.py
                │       │   └── CSIProcessor.__init__()
                │       ├── v1/src/core/phase_sanitizer.py
                │       │   └── PhaseSanitizer.__init__()
                │       ├── v1/src/models/densepose_head.py
                │       │   └── DensePoseHead.__init__()
                │       └── v1/src/models/modality_translation.py
                │           └── ModalityTranslationNetwork.__init__()
                ├── v1/src/services/hardware_service.py
                │   └── HardwareService.initialize()
                │       └── v1/src/core/router_interface.py
                │           └── RouterInterface.connect()
                └── v1/src/services/stream_service.py
                    └── StreamService.initialize()
```

### 4.3 关键代码片段

#### 4.3.1 路径注入机制

```python
# wifi_densepose/__init__.py:21-24
_v1_src = os.path.join(os.path.dirname(os.path.dirname(__file__)), "v1")
if os.path.isdir(_v1_src) and _v1_src not in sys.path:
    sys.path.insert(0, _v1_src)
```

**说明**: 这段代码确保从仓库根目录安装时，可以正确导入 v1 源码包。

#### 4.3.2 事件循环处理

```python
# wifi_densepose/__init__.py:126-134
def _get_or_create_event_loop():
    import asyncio
    try:
        return asyncio.get_event_loop()
    except RuntimeError:
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        return loop
```

**说明**: 兼容 Jupyter 等环境的异步处理模式。

#### 4.3.3 CSI 特征提取核心

```python
# v1/src/core/csi_processor.py:148-188
def extract_features(self, csi_data: CSIData) -> Optional[CSIFeatures]:
    # 提取幅度特征
    amplitude_mean, amplitude_variance = self._extract_amplitude_features(csi_data)
    # 提取相位特征
    phase_difference = self._extract_phase_features(csi_data)
    # 提取相关性特征
    correlation_matrix = self._extract_correlation_features(csi_data)
    # 提取多普勒特征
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
```

#### 4.3.4 模态转换网络前向传播

```python
# v1/src/models/modality_translation.py:166-185
def forward(self, x: torch.Tensor) -> torch.Tensor:
    # 验证输入形状
    if x.shape[1] != self.input_channels:
        raise ModalityTranslationError(f"Expected {self.input_channels} input channels")
    
    # 编码 CSI 数据
    encoded_features = self.encode(x)
    
    # 解码为视觉特征
    decoded = self.decode(encoded_features)
    
    return decoded
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|----------|------|------|
| ServiceOrchestrator | v1/src/services/orchestrator.py | 服务生命周期管理 |
| PoseService | v1/src/services/pose_service.py | 姿态估计业务逻辑 |
| HardwareService | v1/src/services/hardware_service.py | 硬件接口管理 |
| StreamService | v1/src/services/stream_service.py | WebSocket 流管理 |
| CSIProcessor | v1/src/core/csi_processor.py | CSI 数据处理 |
| Settings | v1/src/config/settings.py | 配置管理 |

### 5.2 外部依赖

| 依赖包 | 版本 | 用途 |
|--------|------|------|
| torch | >=2.1.0 | 神经网络推理 |
| numpy | >=1.24.0 | 数值计算 |
| scipy | >=1.11.0 | 信号处理 (FFT, 滤波器) |
| fastapi | >=0.104.0 | Web API 框架 |
| pydantic | >=2.5.0 | 数据验证 |
| asyncio | 内置 | 异步编程 |

### 5.3 硬件交互

```
┌─────────────────────────────────────────────────────────────┐
│                     Hardware Interface                       │
├─────────────────────────────────────────────────────────────┤
│  ESP32 CSI Node                                              │
│    ├── 二进制帧格式 (ADR-018)                                 │
│    ├── UDP 传输到 aggregator_host:aggregator_port            │
│    └── 支持 3 天线 x 56 子载波配置                            │
├─────────────────────────────────────────────────────────────┤
│  Router (Atheros/OpenWrt)                                    │
│    ├── SSH 连接获取 CSI                                      │
│    └── 支持多种路由器型号                                     │
├─────────────────────────────────────────────────────────────┤
│  CSIExtractor 配置参数                                       │
│    ├── hardware_type: 'esp32' / 'router'                     │
│    ├── parser_format: 'binary' / 'text'                      │
│    ├── aggregator_host: '0.0.0.0'                            │
│    └── aggregator_port: 5005                                 │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 数据流向

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   ESP32      │────▶│  CSIExtractor│────▶│CSIProcessor  │
│  CSI Node    │ UDP │  (Parser)    │     │ (Processing) │
└──────────────┘     └──────────────┘     └──────────────┘
                                                   │
                                                   ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   WebSocket  │◀────│ StreamService│◀────│ PoseService  │
│   Clients    │     │ (Streaming)  │     │ (Inference)  │
└──────────────┘     └──────────────┘     └──────────────┘
                                                   ▲
                                                   │
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  DensePose   │────▶│   Modality   │────▶│  CSI Features│
│     Head     │     │  Translation │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险等级 | 风险描述 | 影响 | 缓解措施 |
|----------|----------|------|----------|
| **高** | 生产环境禁用 mock 数据检查 | 可能意外使用模拟数据 | `mock_pose_data=False` 时强制检查 CSI 数据源 |
| **高** | 模型权重未加载 | DensePoseHead 仅初始化未加载权重 | 需要实现权重加载逻辑 |
| **中** | Atheros CSI 格式未实现 | 路由器 CSI 解析失败 | 使用 ESP32 或实现 Atheros 解析器 |
| **中** | JWT 认证未配置 | 开发模式拒绝认证请求 | 配置 JWT_SECRET 和 JWT_ALGORITHM |
| **低** | UDP 超时无重连机制 | 数据流中断 | 实现自动重连逻辑 |

### 6.2 边界条件

```python
# CSI 处理器边界
- sampling_rate: > 0
- window_size: > 0  
- overlap: [0, 1)
- max_history_size: 默认 500 帧

# 姿态估计边界
- confidence_threshold: [0.0, 1.0]
- max_persons: [1, 50]
- pose_processing_batch_size: 默认 32

# 流式传输边界
- stream_fps: [1, 60]
- websocket_ping_interval: 默认 60 秒
- stream_buffer_size: 默认 100
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **模型权重管理**
   - 当前 `DensePoseHead` 仅初始化网络结构，未加载预训练权重
   - 建议实现权重自动下载/加载机制
   - 参考代码位置: `v1/src/services/pose_service.py:107-136`

2. **错误处理增强**
   - 当前 `get_latest_poses()` 在异常时返回空列表
   - 建议区分"无检测结果"和"服务异常"两种情况
   - 添加重试机制和降级策略

3. **配置热更新**
   - 当前配置在启动时加载后不可更改
   - 建议实现配置热重载机制
   - 使用文件监听或配置中心

#### 6.3.2 性能优化

1. **CSI 处理优化**
   ```python
   # 当前: 每次处理都重新计算 FFT
   # 建议: 使用滑动窗口 FFT 缓存
   self._phase_cache = deque(maxlen=self.max_history_size)
   ```

2. **批处理优化**
   - 当前逐帧处理 CSI 数据
   - 建议实现小批量聚合推理
   - 可降低 GPU 启动开销

3. **内存管理**
   - CSI 历史缓冲区固定大小 500 帧
   - 建议根据可用内存动态调整
   - 添加内存压力监控

#### 6.3.3 可观测性

1. **指标暴露**
   - 当前仅基础统计信息
   - 建议添加 Prometheus 指标:
     - `csi_processing_latency_seconds`
     - `pose_inference_latency_seconds`
     - `human_detection_rate`

2. **链路追踪**
   - 添加 OpenTelemetry 支持
   - 追踪 CSI 数据从采集到输出的完整链路

#### 6.3.4 代码改进

```python
# 当前实现的问题示例

# 1. 硬编码配置
# v1/src/services/pose_service.py:66-77
# 建议: 提取到配置文件

# 2. 异常处理过于宽泛
# wifi_densepose/__init__.py:94-95
# 建议: 区分具体异常类型

# 3. 缺少超时控制
# v1/src/services/pose_service.py:97-104
# 建议: 添加推理超时机制
```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖范围 | 优先级 |
|----------|----------|--------|
| 单元测试 | CSIProcessor, PhaseSanitizer, 模型前向传播 | 高 |
| 集成测试 | 完整数据流: CSI → Features → Pose | 高 |
| 性能测试 | 端到端延迟 < 100ms | 中 |
| 压力测试 | 100+ 并发 WebSocket 连接 | 中 |
| 硬件测试 | ESP32 真实 CSI 数据流 | 低 |

---

## 7. 附录

### 7.1 相关 ADR

- ADR-018: ESP32 开发实现规范 (二进制帧格式)
- ADR-011: Python 概念验证 - Mock 消除
- ADR-052: Tauri 桌面前端

### 7.2 参考文档

- `v1/docs/api_reference.md` - API 参考
- `v1/docs/user_guide.md` - 用户指南
- `docs/hardware-setup.md` - 硬件设置

### 7.3 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 1.2.0 | 2026-04 | 当前版本，Facade 接口稳定 |
| 1.1.0 | - | 添加 WebSocket 流支持 |
| 1.0.0 | - | 初始版本 |

---

*文档结束*
