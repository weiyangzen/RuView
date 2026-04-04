# WiFi-DensePose 代码库研究文档

**研究范围**: `wifi_densepose/` 目录及其依赖的 `v1/` 核心实现  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

WiFi-DensePose 是一个基于 WiFi 信道状态信息 (CSI, Channel State Information) 的人体姿态估计系统。它利用 WiFi 信号的多径传播特性，通过分析 CSI 数据中的幅值和相位变化来推断人体姿态，无需摄像头或其他视觉传感器。

### 1.2 核心职责

| 模块 | 职责 |
|------|------|
| `wifi_densepose/__init__.py` | 提供高层 Facade 接口 `WiFiDensePose`，封装底层复杂度，暴露 `start/stop/get_latest_poses` 简单 API |
| `v1/src/services/orchestrator.py` | 服务编排器，管理所有应用服务的生命周期（初始化、启动、关闭） |
| `v1/src/core/csi_processor.py` | CSI 数据处理器，执行噪声过滤、特征提取、人体检测 |
| `v1/src/hardware/csi_extractor.py` | CSI 数据提取器，支持 ESP32 和路由器硬件，解析二进制/文本格式 |
| `v1/src/services/pose_service.py` | 姿态估计服务，协调 CSI 处理、模态转换、DensePose 推理 |
| `v1/src/models/` | 神经网络模型（DensePose 头部、模态转换网络） |
| `v1/src/api/` | FastAPI REST API 和 WebSocket 流式接口 |

### 1.3 应用场景

- **智能家居**: 无摄像头的人体存在检测和活动识别
- **健康监护**: 跌倒检测、异常行为监测
- **安防监控**: 区域入侵检测、人员计数
- **健身分析**: 动作姿态评估（无需佩戴设备）

---

## 2. 功能点目的

### 2.1 CSI 数据采集与解析

**目的**: 从 WiFi 硬件获取原始 CSI 数据并解析为结构化格式。

**支持的硬件类型**:
- **ESP32**: 通过串口或 UDP 接收 CSI 数据，支持文本格式 (`CSI_DATA:` 前缀) 和二进制格式 (ADR-018 规范)
- **路由器**: 通过 SSH 连接支持 CSI 的路由器（如 Atheros 芯片路由器），执行 CSI 采集命令

**数据格式**:
```
# 文本格式 (ESP32)
CSI_DATA:<timestamp>,<antennas>,<subcarriers>,<freq_mhz>,<bw_mhz>,<snr>,[amplitude...],[phase...]

# 二进制格式 (ADR-018)
Magic(4B) | NodeID(1B) | nAnt(1B) | nSC(2B) | FreqMHz(4B) | Seq(4B) | RSSI(1B) | Noise(1B) | Reserved(2B) | I/Q pairs...
```

### 2.2 CSI 数据处理与特征提取

**目的**: 从原始 CSI 数据中提取可用于姿态估计的特征。

**处理流程**:
1. **预处理**: 噪声过滤（基于阈值）、加窗（Hamming 窗）、幅值归一化
2. **特征提取**:
   - 幅值统计特征：均值、方差
   - 相位特征：相邻子载波相位差
   - 相关性特征：天线间相关性矩阵
   - 多普勒特征：基于时序相位变化的频谱分析
   - 功率谱密度 (PSD)
3. **人体检测**: 基于运动模式分析判断环境中是否有人

### 2.3 模态转换与姿态估计

**目的**: 将 CSI 数据转换为视觉特征空间，使用 DensePose 模型进行姿态估计。

**核心组件**:
- **ModalityTranslationNetwork**: 编码器-解码器架构的 CNN，将 CSI 数据转换为类视觉特征
- **DensePoseHead**: 基于 DensePose 的头部网络，输出身体部位分割和 UV 坐标

**输出格式**:
```python
{
    "person_id": int,
    "confidence": float,  # 0-1
    "keypoints": [{"name": str, "x": float, "y": float, "confidence": float}],
    "bounding_box": {"x": float, "y": float, "width": float, "height": float},
    "activity": str  # standing/sitting/walking/lying/unknown
}
```

### 2.4 实时流式服务

**目的**: 通过 WebSocket 向客户端实时推送姿态估计结果。

**功能**:
- 可配置的帧率 (1-60 FPS)
- 按区域 (zone) 订阅
- 置信度过滤
- 历史数据查询和分块传输

### 2.5 系统管理与监控

**目的**: 提供系统健康检查、指标收集和配置管理。

**功能**:
- 服务健康检查（每 30 秒）
- 性能指标收集（处理时间、成功率等）
- 自动故障转移（SQLite 作为 PostgreSQL 的降级方案）
- 校准流程（5 秒基线噪声采集）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### CSIData (CSI 数据)
```python
@dataclass
class CSIData:
    timestamp: datetime      # 采样时间戳
    amplitude: np.ndarray    # 幅值矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray        # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float         # 中心频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量
    num_antennas: int        # 天线数量
    snr: float               # 信噪比 (dB)
    metadata: Dict[str, Any] # 元数据
```

#### CSIFeatures (CSI 特征)
```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 幅值均值 (n_subcarriers,)
    amplitude_variance: np.ndarray       # 幅值方差 (n_subcarriers,)
    phase_difference: np.ndarray         # 相位差 (n_subcarriers-1,)
    correlation_matrix: np.ndarray       # 天线间相关性 (n_antennas, n_antennas)
    doppler_shift: np.ndarray            # 多普勒频移 (64 bins)
    power_spectral_density: np.ndarray   # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

### 3.2 关键流程

#### 3.2.1 CSI 数据处理流程

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────────┐
│ Raw CSI     │ -> │ Preprocess   │ -> │ Extract     │ -> │ Human        │
│ Data        │    │ (noise,      │    │ Features    │    │ Detection    │
│             │    │ windowing)   │    │             │    │              │
└─────────────┘    └──────────────┘    └─────────────┘    └──────────────┘
```

**代码路径**: `v1/src/core/csi_processor.py`

**关键算法**:
- **噪声过滤**: 基于 dB 阈值 `20 * np.log10(np.abs(amplitude) + 1e-12) > noise_threshold`
- **加窗**: Hamming 窗减少频谱泄漏 `scipy.signal.windows.hamming(n_subcarriers)`
- **归一化**: 单位方差归一化 `amplitude / (np.std(amplitude) + 1e-12)`
- **多普勒提取**: 基于缓存相位历史的 FFT 分析，使用 `scipy.fft.fft`

#### 3.2.2 姿态估计流程

```
┌─────────────┐    ┌──────────────┐    ┌──────────────┐    ┌─────────────┐
│ CSI         │ -> │ Modality     │ -> │ DensePose    │ -> │ Parse       │
│ Features    │    │ Translation  │    │ Head         │    │ Outputs     │
│             │    │ Network      │    │              │    │             │
└─────────────┘    └──────────────┘    └──────────────┘    └─────────────┘
```

**代码路径**: `v1/src/services/pose_service.py:_estimate_poses()`

**模型架构**:
- **ModalityTranslationNetwork**: 
  - 编码器: 3 层 Conv2d + BatchNorm + ReLU + Dropout，stride=2 下采样
  - 注意力: MultiheadAttention (可选)
  - 解码器: 3 层 ConvTranspose2d 上采样 + Tanh 输出

- **DensePoseHead**:
  - 共享卷积层: 提取通用特征
  - 分割头: 身体部位分类 (num_parts + 1 背景类)
  - UV 回归头: 表面坐标回归

#### 3.2.3 相位数据清洗流程

```
Raw Phase -> Unwrap -> Remove Outliers -> Smooth -> Filter Noise
```

**代码路径**: `v1/src/core/phase_sanitizer.py`

**关键算法**:
- **解卷绕**: `np.unwrap(phase, axis=1)` 消除 2π 跳变
- **异常值检测**: Z-score 方法 `|z| > outlier_threshold`
- **异常值插值**: 线性插值填充异常值
- **平滑**: 移动平均滤波
- **噪声过滤**: Butterworth 低通滤波 `scipy.signal.butter(4, cutoff)`

### 3.3 协议与通信

#### 3.3.1 ESP32 二进制协议 (ADR-018)

```c
struct CSIFrame {
    uint32_t magic;        // 0xC5110001 (LE)
    uint8_t  node_id;      // 节点标识
    uint8_t  n_antennas;   // 天线数量
    uint16_t n_subcarriers;// 子载波数量
    uint32_t freq_mhz;     // 中心频率
    uint32_t sequence;     // 序列号
    int8_t   rssi;         // 接收信号强度
    int8_t   noise_floor;  // 噪声基底
    uint8_t  reserved[2];  // 保留
    int8_t   iq_data[];    // I/Q 样本 (n_antennas * n_subcarriers * 2)
};
```

**解析代码**: `v1/src/hardware/csi_extractor.py:ESP32BinaryParser`

#### 3.3.2 WebSocket 流协议

**消息格式**:
```json
{
    "type": "pose_data",
    "timestamp": "2026-04-05T05:41:28.712836",
    "zone_id": "zone_1",
    "data": {
        "pose": {"persons": [...], "count": 1},
        "confidence": 0.85,
        "activity": "standing"
    },
    "metadata": {...}
}
```

**订阅配置**:
```json
{
    "zone_ids": ["zone_1", "zone_2"],
    "min_confidence": 0.5,
    "max_fps": 30,
    "include_metadata": true,
    "stream_types": ["pose_data"]
}
```

### 3.4 配置系统

**配置层级**:
1. **Settings** (`v1/src/config/settings.py`): 应用级配置，基于 Pydantic Settings
2. **DomainConfig** (`v1/src/config/domains.py`): 领域配置（区域、路由器、模型）

**关键配置项**:
```python
# CSI 处理配置
csi_sampling_rate: int = 1000        # Hz
csi_window_size: int = 512
csi_overlap: float = 0.5
csi_noise_threshold: float = 0.1
csi_human_detection_threshold: float = 0.8

# 姿态估计配置
pose_confidence_threshold: float = 0.5
pose_processing_batch_size: int = 32
pose_max_persons: int = 10

# 硬件配置
wifi_interface: str = "wlan0"
csi_buffer_size: int = 1000
hardware_polling_interval: float = 0.1  # seconds
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口点

| 文件 | 功能 |
|------|------|
| `wifi_densepose/__init__.py` | 高层 Facade 接口，用户主要交互点 |
| `v1/src/main.py` | FastAPI 应用入口 |
| `v1/src/cli.py` | 命令行接口 |

### 4.2 核心服务

| 文件 | 功能 |
|------|------|
| `v1/src/services/orchestrator.py` | 服务编排器，395 行，管理 7 个核心服务的生命周期 |
| `v1/src/services/pose_service.py` | 姿态估计服务，856 行，协调 CSI 处理和模型推理 |
| `v1/src/services/hardware_service.py` | 硬件服务，482 行，管理路由器连接和数据采集 |
| `v1/src/services/stream_service.py` | 流服务，处理实时数据流 |

### 4.3 核心算法

| 文件 | 功能 |
|------|------|
| `v1/src/core/csi_processor.py` | CSI 处理器，467 行，特征提取和人体检测 |
| `v1/src/core/phase_sanitizer.py` | 相位清洗器，347 行，相位解卷绕和噪声过滤 |
| `v1/src/core/router_interface.py` | 路由器接口，294 行，SSH 连接和 CSI 采集 |

### 4.4 硬件接口

| 文件 | 功能 |
|------|------|
| `v1/src/hardware/csi_extractor.py` | CSI 提取器，516 行，支持 ESP32 和路由器格式 |
| `v1/src/hardware/router_interface.py` | 路由器 SSH 接口，241 行 |

### 4.5 神经网络模型

| 文件 | 功能 |
|------|------|
| `v1/src/models/densepose_head.py` | DensePose 头部，279 行，身体分割和 UV 回归 |
| `v1/src/models/modality_translation.py` | 模态转换网络，301 行，CSI 到视觉特征转换 |

### 4.6 API 层

| 文件 | 功能 |
|------|------|
| `v1/src/api/main.py` | FastAPI 主应用 |
| `v1/src/api/routers/pose.py` | 姿态估计 API 路由，420 行 |
| `v1/src/api/routers/stream.py` | 流 API 路由 |
| `v1/src/api/websocket/pose_stream.py` | WebSocket 流处理器，384 行 |
| `v1/src/api/websocket/connection_manager.py` | WebSocket 连接管理 |
| `v1/src/api/dependencies.py` | 依赖注入，467 行 |

### 4.7 测试支持

| 文件 | 功能 |
|------|------|
| `v1/src/testing/mock_csi_generator.py` | Mock CSI 生成器，178 行 |
| `v1/src/testing/mock_pose_generator.py` | Mock 姿态生成器 |
| `v1/tests/fixtures/csi_data.py` | CSI 测试数据生成器，487 行 |

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

**核心框架**:
- `fastapi>=0.104.0` - Web 框架
- `uvicorn[standard]>=0.24.0` - ASGI 服务器
- `pydantic>=2.5.0`, `pydantic-settings>=2.1.0` - 数据验证和配置

**机器学习**:
- `torch>=2.1.0`, `torchvision>=0.16.0` - PyTorch 深度学习框架
- `numpy>=1.24.0`, `scipy>=1.11.0` - 数值计算
- `scikit-learn>=1.3.0` - 机器学习工具

**数据处理**:
- `opencv-python>=4.8.0` - 图像处理
- `pillow>=10.0.0` - 图像处理
- `pandas>=2.1.0` - 数据分析

**数据库与缓存**:
- `sqlalchemy>=2.0.0`, `alembic>=1.13.0` - ORM 和迁移
- `asyncpg>=0.29.0`, `psycopg2-binary>=2.9.0` - PostgreSQL 驱动
- `redis>=5.0.0`, `aioredis>=2.0.0` - Redis 缓存

**网络与硬件**:
- `scapy>=2.5.0` - 网络包处理
- `pyserial>=3.5` - 串口通信
- `paramiko>=3.3.0` - SSH 客户端
- `asyncssh` - 异步 SSH

**安全**:
- `python-jose[cryptography]>=3.3.0` - JWT 处理
- `passlib[bcrypt]>=1.7.4` - 密码哈希

### 5.2 外部服务

| 服务 | 用途 | 配置 |
|------|------|------|
| PostgreSQL | 主数据库 | `DATABASE_URL` 或 `DB_HOST/PORT/NAME/USER/PASSWORD` |
| SQLite | 降级数据库 | `SQLITE_FALLBACK_PATH` |
| Redis | 缓存、限流 | `REDIS_URL` 或 `REDIS_HOST/PORT` |
| ESP32 | CSI 数据源 | UDP 端口 5005 (默认) |
| WiFi 路由器 | CSI 数据源 | SSH 连接配置 |

### 5.3 硬件依赖

**支持的硬件**:
- **ESP32**: 刷写支持 CSI 的固件，通过串口或 UDP 发送 CSI 数据
- **Atheros 路由器**: 刷写 Atheros CSI Tool 固件
- **Broadcom 路由器**: 刷写 Nexmon 固件（计划中）

**硬件要求**:
- 至少 2x2 MIMO（推荐 3x3 或更高）
- 支持 802.11n/ac/ax
- CSI 采样率 >= 100Hz

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 实现风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| 真实 CSI 采集未实现 | **高** | `RouterInterface._collect_real_csi_data()` 始终抛出 RuntimeError，需要硬件固件支持 |
| Atheros CSI 解析未实现 | **高** | `RouterCSIParser._parse_atheros_format()` 抛出 CSIExtractionError |
| 模型权重加载未实现 | **中** | `PoseService._initialize_models()` 中模型权重加载被注释掉 |
| 活动分类过于简单 | **中** | 基于特征范数的阈值判断，非训练分类器 |

#### 6.1.2 性能风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| 相位缓存无上限 | **中** | `CSIProcessor._phase_cache` 使用 deque(maxlen)，但多普勒窗口可能超出 |
| WebSocket 广播阻塞 | **中** | 同步广播可能阻塞事件循环 |
| 数据库连接池耗尽 | **低** | 高并发场景下可能耗尽连接池 |

#### 6.1.3 安全风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| JWT 验证未实现 | **高** | `get_current_user()` 在开发环境拒绝所有请求，生产环境抛出未配置错误 |
| SSH 密码明文存储 | **中** | 路由器密码以明文形式存储在配置中 |
| 命令注入风险 | **低** | `configure_csi_monitoring()` 已验证 channel 为整数，但其他命令可能有风险 |

### 6.2 边界条件

#### 6.2.1 输入边界

| 参数 | 最小值 | 最大值 | 说明 |
|------|--------|--------|------|
| `csi_sampling_rate` | 1 Hz | 无上限 | 受硬件限制 |
| `csi_window_size` | 1 | 无上限 | 内存限制 |
| `pose_max_persons` | 1 | 50 | API 限制 |
| `stream_fps` | 1 | 60 | 硬编码限制 |
| `confidence_threshold` | 0.0 | 1.0 | 概率范围 |

#### 6.2.2 性能边界

- **CSI 预处理**: < 10ms/帧（单元测试要求）
- **姿态估计延迟**: 取决于模型大小和硬件（GPU/CPU）
- **WebSocket 并发**: 默认最大 100 连接
- **数据库查询范围**: 历史数据查询限制 7 天

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现真实 CSI 采集**
   - 完成 Atheros CSI Tool 二进制格式解析器
   - 实现 Nexmon 固件支持
   - 添加 CSI 数据校验和完整性检查

2. **完善模型加载机制**
   - 实现模型权重自动下载/加载
   - 添加模型版本管理
   - 支持 ONNX 格式推理加速

3. **实现 JWT 认证**
   - 完成 JWT token 验证逻辑
   - 集成外部身份提供商（Auth0、Keycloak 等）
   - 实现基于角色的访问控制 (RBAC)

#### 6.3.2 中优先级

4. **优化性能**
   - 使用 `asyncio.Queue` 替代列表作为 CSI 缓冲区
   - 实现批量 CSI 处理以提高吞吐量
   - 添加 GPU 推理支持（CUDA/TensorRT）
   - 实现 CSI 数据压缩存储

5. **增强鲁棒性**
   - 添加 CSI 数据质量评估
   - 实现自适应阈值调整
   - 添加多传感器融合（多路由器数据融合）
   - 实现异常检测和自动恢复

6. **改进活动识别**
   - 训练专门的活动分类模型
   - 添加时序模型（LSTM/Transformer）捕捉动作时序特征
   - 支持自定义活动定义

#### 6.3.3 低优先级

7. **扩展硬件支持**
   - 支持更多 ESP32 变体
   - 添加 WiFi 6E (6GHz) 支持
   - 支持商用 WiFi 芯片（Intel、Qualcomm）

8. **增强可观测性**
   - 添加分布式追踪（OpenTelemetry）
   - 实现 CSI 数据可视化
   - 添加性能剖析工具

9. **开发者体验**
   - 完善 API 文档（OpenAPI/Swagger）
   - 添加交互式调试工具
   - 实现配置热重载

---

## 7. 附录

### 7.1 代码统计

```
wifi_densepose/__init__.py          137 行
v1/src/core/csi_processor.py        467 行
v1/src/core/phase_sanitizer.py      347 行
v1/src/core/router_interface.py     294 行
v1/src/hardware/csi_extractor.py    516 行
v1/src/services/orchestrator.py     395 行
v1/src/services/pose_service.py     856 行
v1/src/services/hardware_service.py 482 行
v1/src/models/densepose_head.py     279 行
v1/src/models/modality_translation.py 301 行
v1/src/api/dependencies.py          467 行
v1/src/api/routers/pose.py          420 行
v1/src/api/websocket/pose_stream.py 384 行
```

### 7.2 测试覆盖

- **单元测试**: `v1/tests/unit/` - CSI 处理器、相位清洗器、模型头部测试
- **集成测试**: `v1/tests/integration/` - API 端点、WebSocket、硬件集成测试
- **性能测试**: `v1/tests/performance/` - 推理速度、API 吞吐量测试
- **E2E 测试**: `v1/tests/e2e/` - 完整场景测试（如医疗场景）

### 7.3 相关文档

- `v1/docs/` - 项目文档目录
- `v1/README.md` - v1 版本说明
- `example.env` - 环境变量示例
