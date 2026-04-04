# v1/tests 目录深度研究报告

**研究范围**: `v1/tests` 目录下的测试代码、fixture、mock及集成测试  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位
`v1/tests` 是 WiFi-DensePose 项目的核心测试目录，负责验证从 CSI (Channel State Information) 数据采集到姿态估计的完整 pipeline。该目录采用 **London School TDD** 方法论，强调测试先行、小步快跑的开发模式。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **单元测试** | 验证单个组件的正确性 (CSI提取器、处理器、相位消毒器等) |
| **集成测试** | 验证多组件协作 (CSI Pipeline、姿态估计 Pipeline、API端点) |
| **性能测试** | 验证系统性能指标 (API吞吐量、推理速度、并发处理) |
| **E2E测试** | 验证完整业务场景 (医疗跌倒检测场景) |
| **Fixture管理** | 提供测试数据生成、Mock硬件、API客户端等复用组件 |

### 1.3 测试层级架构

```
v1/tests/
├── unit/           # 单元测试 - 最小可测试单元
├── integration/    # 集成测试 - 组件间交互
├── performance/    # 性能测试 - 负载、吞吐量、延迟
├── e2e/            # 端到端测试 - 完整业务场景
├── fixtures/       # 测试夹具 - 数据生成、Mock客户端
└── mocks/          # 硬件Mock - 路由器、传感器模拟
```

---

## 2. 功能点目的

### 2.1 单元测试 (unit/)

#### 2.1.1 CSI Extractor 测试 (`test_csi_extractor*.py`)
- **目的**: 验证 CSI 数据提取器的配置管理、数据采集、格式转换
- **关键测试点**:
  - 初始化配置验证 (接口、信道、带宽、采样率)
  - 监控模式启用/禁用
  - CSI 数据提取超时处理
  - NumPy数组到 PyTorch Tensor 的转换
  - 缓冲区溢出管理

#### 2.1.2 CSI Processor 测试 (`test_csi_processor*.py`)
- **目的**: 验证 CSI 数据预处理、特征提取、人体检测
- **关键测试点**:
  - 数据预处理 (去噪、加窗、归一化)
  - 特征提取 (幅度均值/方差、相位差、相关矩阵、多普勒频移)
  - 人体存在检测置信度计算
  - 处理性能 (< 10ms/帧)

#### 2.1.3 Phase Sanitizer 测试 (`test_phase_sanitizer*.py`)
- **目的**: 验证相位数据解卷绕、异常值去除、平滑处理
- **关键测试点**:
  - 2π 相位跳变去除
  - Z-score 异常值检测与插值
  - 移动平均平滑
  - 处理性能 (< 5ms)

#### 2.1.4 Router Interface 测试 (`test_router_interface*.py`)
- **目的**: 验证路由器 SSH 连接、命令执行、监控模式配置
- **关键测试点**:
  - SSH 连接建立/断开
  - 命令执行与错误处理
  - 监控模式启用/禁用
  - 重试机制

#### 2.1.5 DensePose Head 测试 (`test_densepose_head.py`)
- **目的**: 验证 DensePose 头部网络的架构、前向传播、损失计算
- **关键测试点**:
  - 分割头输出形状 (num_body_parts + 1)
  - UV 坐标回归头输出
  - FPN (Feature Pyramid Network) 集成
  - 训练/评估模式行为差异

#### 2.1.6 Modality Translation 测试 (`test_modality_translation.py`)
- **目的**: 验证 CSI 到视觉特征的模态转换网络
- **关键测试点**:
  - 编码器-解码器架构
  - 注意力机制增强
  - 多尺度特征提取
  - 特征对齐损失

#### 2.1.7 Sensing 测试 (`test_sensing.py`)
- **目的**: 验证商品级 WiFi 感知模块 (ADR-013)
- **关键测试点**:
  - RingBuffer 环形缓冲区管理
  - SimulatedCollector 确定性数据生成
  - RSSI 特征提取 (时域/频域)
  - CUSUM 变点检测
  - 存在/运动分类器
  - Linux/Windows 平台适配

#### 2.1.8 ESP32 Binary Parser 测试 (`test_esp32_binary_parser.py`)
- **目的**: 验证 ADR-018 二进制帧格式解析
- **关键测试点**:
  - 20字节头部解析 (Magic: 0xC5110001)
  - I/Q 数据提取与幅度/相位计算
  - UDP 数据包接收超时处理

### 2.2 集成测试 (integration/)

#### 2.2.1 API Endpoints (`test_api_endpoints.py`)
- **目的**: 验证 REST API 端点的功能与错误处理
- **覆盖端点**:
  - `/health/*` - 健康检查、就绪检查、存活检查
  - `/pose/*` - 当前姿态、姿态分析、区域占用
  - `/stream/*` - 流状态、启动/停止流

#### 2.2.2 CSI Pipeline (`test_csi_pipeline.py`)
- **目的**: 验证 CSI 数据流的端到端处理
- **关键流程**:
  - 路由器连接 → CSI提取 → 处理 → 相位消毒
  - 硬件连接失败处理
  - 数据格式错误处理
  - 并发处理支持

#### 2.2.3 Pose Pipeline (`test_pose_pipeline.py`)
- **目的**: 验证姿态估计完整 Pipeline
- **关键流程**:
  - CSI 处理 → 特征提取 → 姿态估计 → 区域分配
  - 置信度阈值过滤
  - 多帧连续处理
  - 性能指标 (FPS、内存使用)

#### 2.2.4 Authentication (`test_authentication.py`)
- **目的**: 验证 JWT 认证与授权机制
- **关键功能**:
  - Token 创建/验证/刷新
  - 过期/无效 Token 拒绝
  - 用户权限检查
  - 区域/路由器访问控制

#### 2.2.5 WebSocket Streaming (`test_websocket_streaming.py`)
- **目的**: 验证 WebSocket 实时数据流
- **关键功能**:
  - 连接建立与配置
  - 消息处理 (ping/pong、配置更新)
  - 事件流订阅
  - 连接管理器 (多客户端广播)

### 2.3 性能测试 (performance/)

#### 2.3.1 API Throughput (`test_api_throughput.py`)
- **目的**: 验证 API 在高负载下的性能
- **测试场景**:
  - 单请求性能 (< 50ms)
  - 并发请求处理 (10+ 并发)
  - 持续负载 (50 RPS)
  - 速率限制行为
  - 内存使用稳定性

#### 2.3.2 Inference Speed (`test_inference_speed.py`)
- **目的**: 验证 ML 模型推理性能
- **测试场景**:
  - 单帧推理速度 (< 100ms)
  - 模型复杂度对比 (轻量/标准/高精度)
  - 批处理优化
  - 并发推理
  - 持续负载吞吐量 (> 5 FPS)

### 2.4 E2E 测试 (e2e/)

#### 2.4.1 Healthcare Scenario (`test_healthcare_scenario.py`)
- **目的**: 验证医疗跌倒检测完整场景
- **业务流程**:
  - 患者监控启动/停止
  - 跌倒检测与告警生成
  - 长时间静止检测
  - 运动不稳定检测
  - 多患者并发监控
  - 告警优先级与通知渠道

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据处理 Pipeline

```python
# 流程: 采集 → 解析 → 预处理 → 特征提取 → 检测
async def csi_pipeline():
    # 1. 硬件连接与 CSI 提取
    extractor = CSIExtractor(config)
    await extractor.connect()
    raw_data = await extractor.extract_csi()  # CSIData
    
    # 2. 预处理
    processor = CSIProcessor(config)
    preprocessed = processor.preprocess_csi_data(raw_data)
    #    - 噪声去除 (_remove_noise)
    #    - Hamming 窗 (_apply_windowing)
    #    - 幅度归一化 (_normalize_amplitude)
    
    # 3. 特征提取
    features = processor.extract_features(preprocessed)
    #    - 幅度统计 (mean, variance)
    #    - 相位差分
    #    - 天线间相关矩阵
    #    - 多普勒频谱 (使用相位缓存优化)
    
    # 4. 人体检测
    result = processor.detect_human_presence(features)
    #    - 运动模式分析
    #    - 置信度计算
    #    - 时序平滑
```

#### 3.1.2 相位消毒 Pipeline

```python
# 流程: 解卷绕 → 异常值去除 → 平滑 → 滤波
def phase_sanitization_pipeline(phase_data: np.ndarray):
    sanitizer = PhaseSanitizer(config)
    
    # 1. 相位解卷绕 (去除 2π 跳变)
    unwrapped = sanitizer.unwrap_phase(phase_data)
    #    - numpy.unwrap(axis=1)
    
    # 2. 异常值检测与插值
    cleaned = sanitizer.remove_outliers(unwrapped)
    #    - Z-score 检测 (threshold=3.0)
    #    - 线性插值填充
    
    # 3. 移动平均平滑
    smoothed = sanitizer.smooth_phase(cleaned)
    #    - 窗口大小可配置 (默认 5)
    
    # 4. 低通滤波 (可选)
    filtered = sanitizer.filter_noise(smoothed)
    #    - Butterworth 4阶低通
    
    return filtered
```

#### 3.1.3 ADR-018 二进制帧解析

```
帧结构 (20字节头部 + N*2字节 I/Q):
Offset  Size  Field
0       4     Magic: 0xC5110001 (Little Endian)
4       1     Node ID
5       1     Number of antennas
6       2     Number of subcarriers (LE u16)
8       4     Frequency MHz (LE u32)
12      4     Sequence number (LE u32)
16      1     RSSI (i8)
17      1     Noise floor (i8)
18      2     Reserved
20      N*2   I/Q pairs (signed i8)

解析代码路径: v1/src/hardware/csi_extractor.py:133-230
```

#### 3.1.4 RSSI 感知 Pipeline (ADR-013)

```python
# 流程: 采集 → 特征提取 → 分类
def commodity_sensing_pipeline():
    collector = create_collector(preferred="auto")
    #    - Linux: LinuxWifiCollector (/proc/net/wireless)
    #    - Windows: 尝试 netsh 回退到模拟
    #    - 其他: SimulatedCollector
    
    extractor = RssiFeatureExtractor(window_seconds=30.0)
    features = extractor.extract(samples)
    #    - 时域: mean, variance, skewness, range, IQR
    #    - 频域: FFT → 主导频率、呼吸带能量 (0.1-0.5Hz)、运动带能量 (0.5-3Hz)
    #    - CUSUM 变点检测
    
    classifier = PresenceClassifier()
    result = classifier.classify(features)
    #    - ABSENT: 低方差
    #    - PRESENT_STILL: 高方差 + 低运动能量
    #    - ACTIVE: 高方差 + 高运动能量
```

### 3.2 关键数据结构

#### 3.2.1 CSIData (CSI 数据)
```python
@dataclass
class CSIData:
    timestamp: datetime      # UTC 时间戳
    amplitude: np.ndarray    # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray        # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float         # 中心频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量
    num_antennas: int        # 天线数量
    snr: float               # 信噪比 (dB)
    metadata: Dict[str, Any] # 元数据 (source, node_id, sequence等)
```

#### 3.2.2 CSIFeatures (CSI 特征)
```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 子载波幅度均值
    amplitude_variance: np.ndarray       # 子载波幅度方差
    phase_difference: np.ndarray         # 子载波间相位差分
    correlation_matrix: np.ndarray       # 天线间相关矩阵
    doppler_shift: np.ndarray            # 多普勒频谱 (64 bins)
    power_spectral_density: np.ndarray   # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 RssiFeatures (RSSI 特征)
```python
@dataclass
class RssiFeatures:
    mean: float
    variance: float
    std: float
    skewness: float
    kurtosis: float
    range: float
    iqr: float
    dominant_freq_hz: float
    breathing_band_power: float   # 0.1-0.5 Hz
    motion_band_power: float      # 0.5-3.0 Hz
    total_spectral_power: float
    n_change_points: int
    n_samples: int
```

#### 3.2.4 HumanDetectionResult (检测结果)
```python
@dataclass
class HumanDetectionResult:
    human_detected: bool     # 是否检测到人体
    confidence: float        # 置信度 (0-1)
    motion_score: float      # 运动得分 (0-1)
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

### 3.3 协议与接口

#### 3.3.1 CSI Parser Protocol
```python
class CSIParser(Protocol):
    def parse(self, raw_data: bytes) -> CSIData:
        """Parse raw CSI data into structured format."""
        ...

# 实现类:
# - ESP32CSIParser: 文本格式 CSI_DATA:...
# - ESP32BinaryParser: ADR-018 二进制格式
# - RouterCSIParser: 路由器格式 (Atheros等)
```

#### 3.3.2 SensingBackend Protocol
```python
class SensingBackend(Protocol):
    def get_capabilities(self) -> Set[Capability]:
        ...
    def is_capable(self, capability: Capability) -> bool:
        ...
    def get_result(self) -> SensingResult:
        ...
    def get_features(self) -> RssiFeatures:
        ...

# 实现类: CommodityBackend (RSSI-based)
```

#### 3.3.3 WebSocket 消息协议
```python
# 客户端 → 服务器
{
    "type": "subscribe",
    "channel": "pose_stream",
    "session_id": "..."
}

# 服务器 → 客户端
{
    "type": "pose_data",
    "data": {
        "persons": [...],
        "timestamp": "..."
    },
    "request_id": "..."
}
```

### 3.4 命令与配置

#### 3.4.1 CSI Extractor 配置
```python
config = {
    'hardware_type': 'esp32',      # 或 'router'
    'parser_format': 'binary',     # 或 'text'
    'sampling_rate': 100,          # Hz
    'buffer_size': 2048,           # 样本数
    'timeout': 2.0,                # 秒
    'retry_attempts': 3,
    'aggregator_host': '127.0.0.1',
    'aggregator_port': 5005,
    'validation_enabled': True,
}
```

#### 3.4.2 CSI Processor 配置
```python
config = {
    'sampling_rate': 100,
    'window_size': 56,
    'overlap': 0.5,
    'noise_threshold': -60,        # dB
    'human_detection_threshold': 0.8,
    'smoothing_factor': 0.9,
    'max_history_size': 500,
    'doppler_window': 64,          # 多普勒计算窗口
    'enable_preprocessing': True,
    'enable_feature_extraction': True,
    'enable_human_detection': True,
}
```

#### 3.4.3 Phase Sanitizer 配置
```python
config = {
    'unwrapping_method': 'numpy',   # 'numpy' | 'scipy' | 'custom'
    'outlier_threshold': 3.0,       # Z-score 阈值
    'smoothing_window': 5,
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': True,
    'noise_threshold': 0.1,
    'phase_range': (-np.pi, np.pi),
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件映射

| 测试文件 | 被测模块 | 关键功能 |
|----------|----------|----------|
| `unit/test_csi_extractor.py` | `src/hardware/csi_extractor.py` | CSI 提取、UDP读取、格式解析 |
| `unit/test_csi_processor.py` | `src/core/csi_processor.py` | 预处理、特征提取、人体检测 |
| `unit/test_phase_sanitizer.py` | `src/core/phase_sanitizer.py` | 相位解卷绕、异常值去除 |
| `unit/test_router_interface.py` | `src/hardware/router_interface.py` | SSH连接、命令执行 |
| `unit/test_densepose_head.py` | `src/models/densepose_head.py` | 分割、UV回归、FPN |
| `unit/test_modality_translation.py` | `src/models/modality_translation.py` | 模态转换网络 |
| `unit/test_sensing.py` | `src/sensing/*.py` | RSSI采集、特征提取、分类 |
| `unit/test_esp32_binary_parser.py` | `src/hardware/csi_extractor.py` | ADR-018二进制解析 |
| `integration/test_api_endpoints.py` | `src/api/routers/*.py` | REST API端点 |
| `integration/test_csi_pipeline.py` | 多模块集成 | CSI端到端处理 |
| `integration/test_pose_pipeline.py` | 多模块集成 | 姿态估计Pipeline |
| `integration/test_authentication.py` | `src/api/middleware/auth.py` | JWT认证授权 |
| `integration/test_websocket_streaming.py` | `src/api/websocket/*.py` | WebSocket流 |
| `performance/test_api_throughput.py` | 系统级 | API性能基准 |
| `performance/test_inference_speed.py` | 系统级 | 推理性能基准 |
| `e2e/test_healthcare_scenario.py` | 业务级 | 跌倒检测场景 |

### 4.2 Fixture 文件

| Fixture 文件 | 提供功能 |
|--------------|----------|
| `fixtures/api_client.py` | MockAPIClient、MockWebSocketClient、APITestClient |
| `fixtures/csi_data.py` | CSIDataGenerator、测试数据生成函数 |
| `mocks/hardware_mocks.py` | MockWiFiRouter、MockRouterNetwork、MockSensorArray |

### 4.3 核心实现文件

| 实现文件 | 核心类/函数 |
|----------|-------------|
| `src/hardware/csi_extractor.py` | CSIExtractor、ESP32BinaryParser、CSIData |
| `src/core/csi_processor.py` | CSIProcessor、CSIFeatures、HumanDetectionResult |
| `src/core/phase_sanitizer.py` | PhaseSanitizer、PhaseSanitizationError |
| `src/sensing/rssi_collector.py` | RingBuffer、SimulatedCollector、LinuxWifiCollector |
| `src/sensing/feature_extractor.py` | RssiFeatureExtractor、cusum_detect |
| `src/sensing/classifier.py` | PresenceClassifier、MotionLevel |
| `src/sensing/backend.py` | CommodityBackend、Capability |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本约束 |
|------|------|----------|
| `pytest` | 测试框架 | 核心依赖 |
| `pytest-asyncio` | 异步测试支持 | integration/e2e 测试 |
| `numpy` | 数值计算 | CSI 数据处理 |
| `scipy` | 信号处理 | 滤波、FFT、相位处理 |
| `torch` | 深度学习 | DensePose、模态转换 |
| `aiohttp` | 异步 HTTP | API 测试客户端 |
| `websockets` | WebSocket 客户端 | 流测试 |
| `fastapi` | API 框架 | integration 测试 |
| `jwt` | Token 处理 | 认证测试 |
| `psutil` | 系统监控 | 性能测试内存监控 |

### 5.2 内部模块依赖

```
tests/
├── fixtures/
│   ├── api_client.py      → aiohttp, websockets, jwt
│   └── csi_data.py        → numpy
├── mocks/
│   └── hardware_mocks.py  → numpy, asyncio
├── unit/
│   ├── test_csi_extractor.py      → src/hardware/csi_extractor
│   ├── test_csi_processor.py      → src/core/csi_processor
│   ├── test_phase_sanitizer.py    → src/core/phase_sanitizer
│   ├── test_router_interface.py   → src/hardware/router_interface
│   ├── test_densepose_head.py     → src/models/densepose_head
│   ├── test_modality_translation.py → src/models/modality_translation
│   ├── test_sensing.py            → src/sensing/*
│   └── test_esp32_binary_parser.py → src/hardware/csi_extractor
├── integration/
│   ├── test_api_endpoints.py      → src/api/*, fastapi
│   ├── test_csi_pipeline.py       → src/hardware/*, src/core/*
│   ├── test_pose_pipeline.py      → 多模块集成
│   ├── test_authentication.py     → src/api/middleware/auth
│   └── test_websocket_streaming.py → src/api/websocket/*
├── performance/
│   ├── test_api_throughput.py     → aiohttp, asyncio
│   └── test_inference_speed.py    → numpy, asyncio, psutil
└── e2e/
    └── test_healthcare_scenario.py → 业务级集成
```

### 5.3 硬件交互

| 硬件类型 | 交互方式 | 测试模拟 |
|----------|----------|----------|
| ESP32 | UDP Socket (5005端口) | Mock UDP Server |
| 路由器 (Atheros) | SSH + 命令执行 | Mock SSHClient (paramiko) |
| Linux WiFi | /proc/net/wireless | mock_open |
| Windows WiFi | netsh 命令 | mock_subprocess |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖率风险
- **风险**: 部分测试文件使用 "should_fail_initially" 命名模式，表明是 TDD 占位测试
- **影响**: 实际功能可能未完全实现，测试可能误报通过
- **文件**: `test_api_endpoints.py`, `test_pose_pipeline.py` 等 integration 测试

#### 6.1.2 硬件依赖风险
- **风险**: CSI 提取测试依赖实际 UDP 端口绑定
- **影响**: 并行测试可能因端口冲突失败
- **缓解**: 测试中使用动态端口分配 (`sock.bind(('127.0.0.1', 0))`)

#### 6.1.3 时序敏感测试
- **风险**: 性能测试使用固定时间阈值 (如 < 10ms)
- **影响**: 在 CI/CD 环境或负载下可能不稳定
- **文件**: `test_csi_processor.py`, `test_phase_sanitizer.py`

#### 6.1.4 平台差异风险
- **风险**: `create_collector()` 根据平台选择不同实现
- **影响**: 测试行为在不同平台可能不一致
- **缓解**: 使用 mock 统一平台检测

### 6.2 边界条件

#### 6.2.1 数据维度边界
```python
# CSI 数据维度约束
n_antennas: 1-4 (典型值: 3)
n_subcarriers: 4-242 (典型值: 56 for 20MHz, 114 for 40MHz)

# 相位消毒约束
phase_range: [-π, π]
min_filter_length: 18 (Butterworth 4阶滤波)

# RSSI 特征提取
min_samples: 4 (用于有效统计计算)
window_seconds: 默认 30.0
```

#### 6.2.2 性能边界
```python
# 处理延迟约束
preprocess_csi_data: < 10ms
sanitize_phase: < 5ms
single_inference: < 100ms
api_response: < 50ms (health), < 200ms (pose)

# 吞吐量约束
api_rps: > 50 (目标)
inference_fps: > 5 (目标)
websocket_msg_rate: > 100 msg/s
```

#### 6.2.3 资源边界
```python
# 内存约束
csi_history: max 500 samples (可配置)
ring_buffer: max_size 可配置
memory_increase_under_load: < 100MB

# 连接约束
max_concurrent_websocket: 未明确限制
rate_limit: 默认 60 requests/minute
```

### 6.3 改进建议

#### 6.3.1 测试稳定性改进
1. **使用相对性能指标**: 将固定阈值改为相对于基线的百分比
   ```python
   # 当前
   assert processing_time < 0.010
   # 建议
   assert processing_time < baseline_time * 1.5
   ```

2. **增加重试机制**: 对 flaky 测试增加 `@pytest.mark.flaky(reruns=3)`

3. **隔离硬件测试**: 使用 `@pytest.mark.hardware` 标记需要硬件的测试

#### 6.3.2 覆盖率改进
1. **补充异常路径测试**:
   - CSI 数据损坏处理
   - 网络中断恢复
   - 内存不足处理

2. **增加模糊测试**:
   ```python
   @given(st.binary(min_size=20, max_size=1000))
   def test_esp32_parser_fuzz(data):
       # 验证解析器不会因随机输入崩溃
   ```

3. **契约测试**: 对 API 接口增加 Pact 契约测试

#### 6.3.3 性能测试改进
1. **基准测试集成**: 使用 `pytest-benchmark` 替代手动计时
   ```python
   def test_inference_speed(benchmark):
       result = benchmark(model.predict, features)
   ```

2. **持续性能监控**: 将性能测试结果输出到 Prometheus/Grafana

3. **负载模型优化**: 基于真实流量数据构建负载测试场景

#### 6.3.4 代码质量改进
1. **类型注解**: 补充测试函数的返回类型注解
2. **文档字符串**: 统一测试类的 docstring 格式
3. **参数化测试**: 使用 `@pytest.mark.parametrize` 减少重复代码
   ```python
   @pytest.mark.parametrize("hardware_type", ['esp32', 'router'])
   def test_csi_extractor(hardware_type):
       ...
   ```

#### 6.3.5 架构改进
1. **测试数据工厂**: 使用 `factory_boy` 替代手动 fixture 创建
2. **快照测试**: 对 API 响应使用 `snapshottest` 验证结构稳定性
3. **可视化测试**: 对 CSI 数据增加可视化回归测试

---

## 7. 附录

### 7.1 测试执行命令

```bash
# 运行所有测试
cd v1 && python -m pytest tests/

# 运行特定层级
python -m pytest tests/unit/
python -m pytest tests/integration/
python -m pytest tests/performance/ -m benchmark

# 运行特定模块
python -m pytest tests/unit/test_csi_processor.py
python -m pytest tests/unit/test_csi_processor.py::TestCSIProcessor::test_preprocess_performance

# 带覆盖率报告
python -m pytest tests/ --cov=src --cov-report=html

# 并行执行
python -m pytest tests/ -n auto
```

### 7.2 关键配置常量

| 常量 | 值 | 位置 |
|------|-----|------|
| ADR-018 Magic | 0xC5110001 | `csi_extractor.py:150` |
| ADR-018 Header Size | 20 bytes | `csi_extractor.py:151` |
| Default Sampling Rate | 1000 Hz | `test_csi_extractor.py:19` |
| Default Buffer Size | 1024 | `test_csi_extractor.py:20` |
| Breathing Band | 0.1-0.5 Hz | `feature_extractor.py` (implied) |
| Motion Band | 0.5-3.0 Hz | `feature_extractor.py` (implied) |

### 7.3 异常类型映射

| 异常类型 | 用途 | 抛出位置 |
|----------|------|----------|
| `CSIExtractionError` | CSI 提取失败 | `CSIExtractor.extract_csi()` |
| `CSIParseError` | 数据解析失败 | `ESP32BinaryParser.parse()` |
| `CSIValidationError` | 数据验证失败 | `CSIExtractor.validate_csi_data()` |
| `CSIProcessingError` | 处理失败 | `CSIProcessor.process_csi_data()` |
| `PhaseSanitizationError` | 相位消毒失败 | `PhaseSanitizer.sanitize_phase()` |
| `RouterConnectionError` | 路由器连接失败 | `RouterInterface.connect()` |

---

*文档结束*
