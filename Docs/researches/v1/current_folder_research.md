# v1 目录深度研究文档

> 研究对象：WiFi-DensePose v1 版本代码库
> 研究范围：代码、脚本、配置、测试及必要实现上下文
> 研究时间：2026-04-05

---

## 1. 场景与职责

### 1.1 系统定位

v1 是 WiFi-DensePose 项目的核心 Python 实现版本，是一个基于 WiFi 信道状态信息（CSI）的人体姿态估计与活动识别系统。该系统利用 WiFi 信号在空间中传播时的物理特性变化，通过分析 CSI 数据来推断人体姿态、位置和活动状态，无需摄像头或专用传感器。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **CSI 数据采集** | 从 ESP32 节点、WiFi 路由器（Atheros/Nexmon）或模拟数据中提取 CSI 原始数据 |
| **信号处理** | 对 CSI 数据进行预处理、去噪、相位解缠绕、特征提取 |
| **姿态估计** | 使用深度学习模型（DensePose）从 CSI 特征推断人体姿态 |
| **活动识别** | 识别人员活动状态（站立、行走、坐下、躺下等） |
| **实时流服务** | 通过 WebSocket 提供实时姿态数据流 |
| **API 服务** | 提供 RESTful API 进行姿态查询、历史数据分析、区域占用统计 |

### 1.3 应用场景

- **智能家居**：无摄像头的人员存在检测和活动监控
- **医疗健康**：老年人跌倒检测、呼吸监测
- **安防监控**：区域入侵检测、人员追踪
- **商业分析**：客流统计、热力图分析

---

## 2. 功能点目的

### 2.1 CSI 数据采集层（Hardware Layer）

**目的**：从物理硬件获取原始 CSI 数据

| 组件 | 目的 |
|------|------|
| `CSIExtractor` | 统一接口提取 CSI 数据，支持多种硬件类型 |
| `ESP32CSIParser` | 解析 ESP32 节点发送的文本格式 CSI 数据 |
| `ESP32BinaryParser` | 解析 ADR-018 二进制 CSI 帧格式（高效传输） |
| `RouterCSIParser` | 解析路由器 CSI 数据（Atheros 格式） |
| `RouterInterface` | 通过 SSH 连接路由器执行 CSI 采集命令 |

### 2.2 CSI 信号处理层（Core Processing）

**目的**：将原始 CSI 数据转换为可用于机器学习的高质量特征

| 组件 | 目的 |
|------|------|
| `CSIProcessor` | 主处理流水线：预处理 → 特征提取 → 人体检测 |
| `PhaseSanitizer` | 相位数据清洗：解缠绕、离群值移除、平滑、噪声过滤 |
| `CSIFeatures` | 结构化存储提取的特征（幅度、相位、多普勒、相关矩阵等） |

### 2.3 深度学习模型层（ML Models）

**目的**：实现 CSI 数据到人体姿态的端到端映射

| 组件 | 目的 |
|------|------|
| `ModalityTranslationNetwork` | 将 CSI 数据（射频模态）翻译为视觉特征空间 |
| `DensePoseHead` | 执行人体部位分割和 UV 坐标回归 |

### 2.4 感知后端层（Sensing Backend）

**目的**：为不同硬件能力提供分层的感知服务

| 组件 | 目的 |
|------|------|
| `CommodityBackend` | 基于 RSSI 的商品级 WiFi 感知（仅支持存在/运动检测） |
| `RssiCollector` | 多平台 RSSI 数据采集（Linux/Windows/macOS/模拟） |
| `RssiFeatureExtractor` | 从 RSSI 时间序列提取时域/频域特征 |
| `PresenceClassifier` | 基于规则的存在/运动分类器 |

### 2.5 服务编排层（Service Layer）

**目的**：协调各组件提供统一的业务服务

| 组件 | 目的 |
|------|------|
| `PoseService` | 姿态估计核心业务逻辑 |
| `HardwareService` | 硬件设备管理和 CSI 数据流控制 |
| `StreamService` | 管理实时数据流和缓冲 |
| `ServiceOrchestrator` | 全局服务生命周期管理 |

### 2.6 API 与流服务层（API Layer）

**目的**：对外提供标准化的数据访问接口

| 组件 | 目的 |
|------|------|
| `pose_router` | RESTful API：姿态估计、区域占用、历史数据查询 |
| `stream_router` | WebSocket 端点：实时姿态流、事件流 |
| `PoseStreamHandler` | 姿态数据流处理和广播逻辑 |
| `ConnectionManager` | WebSocket 连接管理和消息路由 |

---

## 3. 具体技术实现

### 3.1 CSI 数据格式与协议

#### 3.1.1 ESP32 文本格式
```
CSI_DATA:<timestamp>,<antennas>,<subcarriers>,<freq_mhz>,<bw_mhz>,<snr>,[amplitude...],[phase...]
```

#### 3.1.2 ADR-018 二进制帧格式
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

### 3.2 CSI 处理流水线

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Raw CSI Data  │ →  │  Preprocessing  │ →  │ Feature Extract │
│  (amplitude/    │    │  - Noise filter │    │  - Amplitude    │
│   phase I/Q)    │    │  - Hamming win  │    │  - Phase diff   │
└─────────────────┘    │  - Normalize    │    │  - Correlation  │
                       └─────────────────┘    │  - Doppler FFT  │
                                              └─────────────────┘
                                                        ↓
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Detection      │ ←  │  Human Detection│ ←  │  CSIFeatures    │
│  Result         │    │  - Motion score │    │  (structured)   │
│  (confidence/   │    │  - Confidence   │    │                 │
│   presence)     │    │  - Threshold    │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 3.3 关键数据结构

#### 3.3.1 CSIData（CSI 原始数据）
```python
@dataclass
class CSIData:
    timestamp: datetime          # 采样时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float             # 载波频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量
    num_antennas: int            # 天线数量
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 元数据
```

#### 3.3.2 CSIFeatures（提取特征）
```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray       # 幅度均值 (n_subcarriers,)
    amplitude_variance: np.ndarray   # 幅度方差 (n_subcarriers,)
    phase_difference: np.ndarray     # 相位差 (n_subcarriers-1,)
    correlation_matrix: np.ndarray   # 天线间相关矩阵 (n_antennas, n_antennas)
    doppler_shift: np.ndarray        # 多普勒频移谱 (64 bins)
    power_spectral_density: np.ndarray  # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.3.3 RssiFeatures（RSSI 特征）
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

### 3.4 神经网络架构

#### 3.4.1 ModalityTranslationNetwork
```
Input (batch, input_channels, H, W)
    ↓
[Encoder] Conv2d → BatchNorm → ReLU → Dropout (stride=1/2)
    ↓
[Encoder] Conv2d → BatchNorm → ReLU → Dropout (stride=2)
    ↓
[Encoder] Conv2d → BatchNorm → ReLU → Dropout (stride=2)
    ↓
[Attention] MultiheadAttention (optional)
    ↓
[Decoder] ConvTranspose2d → BatchNorm → ReLU → Dropout
    ↓
[Decoder] ConvTranspose2d → BatchNorm → ReLU → Dropout
    ↓
[Output] Conv2d → Tanh
    ↓
Output (batch, output_channels, H', W')
```

#### 3.4.2 DensePoseHead
```
Input Features
    ↓
[Shared Conv] Conv2d → BatchNorm → ReLU → Dropout
    ↓
                    ┌─────────────────────────────────────┐
                    ↓                                     ↓
        [Segmentation Head]                   [UV Regression Head]
        Conv2d → BatchNorm → ReLU            Conv2d → BatchNorm → ReLU
        ConvTranspose2d (×2 upsample)        ConvTranspose2d (×2 upsample)
        Conv2d (num_parts + 1)                 Conv2d (num_uv_coords)
                    ↓                                     ↓
        Segmentation Logits                      UV Coordinates
```

### 3.5 多平台 RSSI 采集实现

| 平台 | 数据源 | 实现方式 |
|------|--------|----------|
| Linux | `/proc/net/wireless` + `iw` | 读取内核无线统计 + station dump |
| Windows | `netsh wlan show interfaces` | 调用系统命令解析输出 |
| macOS | CoreWLAN (Swift) | 编译并运行 Swift 辅助程序 |
| 模拟 | 确定性 PRNG | 合成正弦+噪声信号 |

### 3.6 数据库模型

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Device    │◄────┤   Session   │◄────┤  CSIData    │
│  (设备)      │     │  (会话)      │     │ (CSI数据)   │
└─────────────┘     └─────────────┘     └─────────────┘
        │
        │           ┌─────────────┐
        └──────────►│PoseDetection│
                    │ (姿态检测)   │
                    └─────────────┘

┌─────────────┐     ┌─────────────┐
│SystemMetric │     │  AuditLog   │
│  (系统指标)  │     │  (审计日志)  │
└─────────────┘     └─────────────┘
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心处理流水线

| 阶段 | 文件路径 | 关键类/函数 |
|------|----------|-------------|
| CSI 提取 | `v1/src/hardware/csi_extractor.py` | `CSIExtractor`, `ESP32BinaryParser` |
| CSI 处理 | `v1/src/core/csi_processor.py` | `CSIProcessor.process_csi_data()` |
| 相位清洗 | `v1/src/core/phase_sanitizer.py` | `PhaseSanitizer.sanitize_phase()` |
| 模态翻译 | `v1/src/models/modality_translation.py` | `ModalityTranslationNetwork.forward()` |
| 姿态估计 | `v1/src/models/densepose_head.py` | `DensePoseHead.forward()` |
| 业务服务 | `v1/src/services/pose_service.py` | `PoseService._estimate_poses()` |

### 4.2 RSSI 感知路径

| 阶段 | 文件路径 | 关键类/函数 |
|------|----------|-------------|
| 数据采集 | `v1/src/sensing/rssi_collector.py` | `LinuxWifiCollector`, `WindowsWifiCollector` |
| 特征提取 | `v1/src/sensing/feature_extractor.py` | `RssiFeatureExtractor.extract()` |
| 分类器 | `v1/src/sensing/classifier.py` | `PresenceClassifier.classify()` |
| 后端整合 | `v1/src/sensing/backend.py` | `CommodityBackend.get_result()` |

### 4.3 API 与流服务

| 功能 | 文件路径 | 关键类/函数 |
|------|----------|-------------|
| 主应用 | `v1/src/api/main.py` | `create_app()`, `lifespan()` |
| 姿态 API | `v1/src/api/routers/pose.py` | `get_current_pose_estimation()` |
| 流 API | `v1/src/api/routers/stream.py` | `websocket_pose_stream()` |
| 流处理 | `v1/src/api/websocket/pose_stream.py` | `PoseStreamHandler._stream_loop()` |
| 连接管理 | `v1/src/api/websocket/connection_manager.py` | `ConnectionManager.broadcast()` |

### 4.4 服务编排

| 功能 | 文件路径 | 关键类/函数 |
|------|----------|-------------|
| 服务编排 | `v1/src/services/orchestrator.py` | `ServiceOrchestrator.initialize()` |
| 配置管理 | `v1/src/config/settings.py` | `Settings`, `get_settings()` |
| 依赖注入 | `v1/src/api/dependencies.py` | `get_pose_service()`, `get_hardware_service()` |

### 4.5 测试覆盖

| 测试类型 | 文件路径 | 覆盖范围 |
|----------|----------|----------|
| CSI 处理单元测试 | `v1/tests/unit/test_csi_processor.py` | 预处理、特征提取、性能 |
| CSI 提取单元测试 | `v1/tests/unit/test_csi_extractor.py` | 提取器初始化、数据解析 |
| 相位清洗测试 | `v1/tests/unit/test_phase_sanitizer.py` | 解缠绕、离群值、平滑 |
| 路由器接口测试 | `v1/tests/unit/test_router_interface.py` | 连接管理、CSI 采集 |
| 集成测试 | `v1/tests/integration/test_csi_pipeline.py` | 端到端流水线 |

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

```
# 核心框架
fastapi>=0.104.0          # Web 框架
uvicorn[standard]         # ASGI 服务器
pydantic>=2.0.0           # 数据验证
pydantic-settings         # 配置管理

# 数据处理
numpy>=1.24.0             # 数值计算
scipy>=1.10.0             # 信号处理

# 深度学习
torch>=2.0.0              # PyTorch 框架

# 数据库
sqlalchemy>=2.0.0         # ORM
asyncpg                   # PostgreSQL 驱动
aiosqlite                 # SQLite 异步驱动

# 缓存与消息
redis>=4.5.0              # Redis 客户端

# 工具
python-jose[cryptography] # JWT 认证
passlib[bcrypt]           # 密码哈希
python-multipart          # 表单解析
```

### 5.2 外部系统交互

| 外部系统 | 交互方式 | 用途 |
|----------|----------|------|
| ESP32 节点 | UDP 5005 端口 | 接收二进制 CSI 帧 |
| WiFi 路由器 | SSH 连接 | 执行 CSI 采集命令 |
| PostgreSQL | SQL/TCP | 持久化存储 |
| Redis | TCP | 缓存、速率限制 |
| WebSocket 客户端 | WS/WSS | 实时数据流 |

### 5.3 配置项清单

| 配置类别 | 关键配置项 | 默认值 | 说明 |
|----------|-----------|--------|------|
| 服务器 | `host`, `port` | 0.0.0.0:8000 | API 监听地址 |
| 数据库 | `database_url` | SQLite | 主数据库连接 |
| CSI 处理 | `csi_sampling_rate` | 1000 Hz | CSI 采样率 |
| CSI 处理 | `csi_window_size` | 512 | 处理窗口大小 |
| CSI 处理 | `csi_noise_threshold` | 0.1 | 噪声过滤阈值 |
| 姿态估计 | `pose_confidence_threshold` | 0.5 | 检测置信度阈值 |
| 姿态估计 | `pose_max_persons` | 10 | 最大检测人数 |
| 流服务 | `stream_fps` | 30 | 流输出帧率 |
| 开发 | `mock_pose_data` | False | 使用模拟姿态数据 |
| 开发 | `mock_hardware` | False | 使用模拟硬件 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 硬件依赖风险
- **风险**：真实 CSI 数据采集需要特定硬件（ESP32 刷固件、Atheros 路由器刷 Nexmon）
- **影响**：生产环境部署复杂，硬件兼容性难以保证
- **缓解**：提供完善的模拟数据模式用于开发和测试

#### 6.1.2 模型训练数据风险
- **风险**：代码中包含神经网络架构但未包含预训练权重
- **影响**：姿态估计功能需要用户自行训练模型
- **缓解**：`mock_pose_data` 模式提供模拟输出用于开发

#### 6.1.3 实时性能风险
- **风险**：CSI 处理流水线涉及大量矩阵运算，Python 实现可能成为瓶颈
- **影响**：高采样率下可能无法实时处理
- **缓解**：使用 numpy 向量化运算，考虑 Rust 重写关键路径（见 rust-port 目录）

#### 6.1.4 相位解缠绕算法局限
- **风险**：当前相位解缠绕使用简单算法，复杂多径环境可能失效
- **影响**：相位特征质量下降，影响姿态估计精度
- **缓解**：考虑实现更鲁棒的解缠绕算法（如基于图的方法）

### 6.2 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 最大子载波数 | 242 (80MHz) / 484 (160MHz) | 由 WiFi 标准定义 |
| 采样率上限 | 约 1000 Hz | 受限于 ESP32 固件能力 |
| 并发 WebSocket 连接 | 依赖服务器配置 | 默认无硬性限制 |
| 历史数据查询范围 | 最大 7 天 | API 层限制防止过载 |
| 数据库连接池 | 默认 10 | 可配置 |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **引入模型权重管理**
   - 实现模型版本控制和自动下载
   - 支持从 HuggingFace 或私有仓库加载预训练权重

2. **优化 CSI 处理性能**
   - 关键路径使用 Numba JIT 编译
   - 考虑使用 GPU 加速 FFT 和矩阵运算
   - 批量处理 CSI 帧减少 Python 开销

3. **增强硬件抽象**
   - 统一 CSI 采集接口，支持更多硬件类型
   - 实现硬件自动发现和配置

#### 6.3.2 功能层面

1. **改进相位处理**
   - 实现基于机器学习的相位解缠绕
   - 添加多径效应补偿

2. **增强姿态估计**
   - 集成多帧时序信息（LSTM/Transformer）
   - 实现多人姿态关联追踪

3. **完善感知后端**
   - 为 CommodityBackend 添加呼吸检测能力
   - 实现跨接收器融合算法

#### 6.3.3 工程层面

1. **测试覆盖**
   - 增加端到端集成测试
   - 添加性能基准测试和回归检测
   - 实现硬件在环测试框架

2. **可观测性**
   - 集成 Prometheus 指标导出
   - 添加分布式追踪支持
   - 完善结构化日志

3. **部署优化**
   - 提供 Helm Chart 用于 Kubernetes 部署
   - 实现配置热重载
   - 添加健康检查和自动故障恢复

---

## 7. 附录

### 7.1 文件树摘要

```
v1/
├── src/
│   ├── api/              # FastAPI 应用和路由
│   │   ├── main.py       # 应用入口
│   │   ├── routers/      # REST API 路由
│   │   ├── websocket/    # WebSocket 处理器
│   │   └── middleware/   # 认证、限流中间件
│   ├── core/             # 核心处理逻辑
│   │   ├── csi_processor.py
│   │   ├── phase_sanitizer.py
│   │   └── router_interface.py
│   ├── hardware/         # 硬件接口
│   │   └── csi_extractor.py
│   ├── models/           # 深度学习模型
│   │   ├── modality_translation.py
│   │   └── densepose_head.py
│   ├── sensing/          # RSSI 感知后端
│   │   ├── rssi_collector.py
│   │   ├── feature_extractor.py
│   │   ├── classifier.py
│   │   └── backend.py
│   ├── services/         # 业务服务
│   │   ├── orchestrator.py
│   │   ├── pose_service.py
│   │   └── stream_service.py
│   ├── database/         # 数据模型
│   │   └── models.py
│   └── config/           # 配置管理
│       └── settings.py
├── tests/                # 测试套件
│   ├── unit/             # 单元测试
│   ├── integration/      # 集成测试
│   └── fixtures/         # 测试夹具
└── scripts/              # 工具脚本
```

### 7.2 关键配置示例

```python
# CSI 处理器配置
CSI_CONFIG = {
    'sampling_rate': 1000,
    'window_size': 512,
    'overlap': 0.5,
    'noise_threshold': -60,
    'human_detection_threshold': 0.8,
    'smoothing_factor': 0.9,
    'max_history_size': 500,
    'enable_preprocessing': True,
    'enable_feature_extraction': True,
    'enable_human_detection': True,
}

# 相位清洗器配置
PHASE_CONFIG = {
    'unwrapping_method': 'numpy',  # 'numpy', 'scipy', 'custom'
    'outlier_threshold': 3.0,
    'smoothing_window': 5,
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': True,
}

# 模态翻译网络配置
TRANSLATION_CONFIG = {
    'input_channels': 64,
    'hidden_channels': [128, 256, 512],
    'output_channels': 256,
    'use_attention': True,
    'attention_heads': 8,
}
```

---

*文档结束*
