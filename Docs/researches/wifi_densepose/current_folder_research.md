# WiFi-DensePose 模块深度研究文档

**研究范围**: `/home/sansha/Github/RuView/wifi_densepose/` 及其上下文依赖  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`wifi_densepose` 是项目仓库根目录下的一个**Python facade 封装模块**，作为 WiFi-DensePose 系统的**高级入口点**。它提供了一个简化的公共 API，隐藏了底层 v1 实现的复杂性。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **Facade 封装** | 提供 `WiFiDensePose` 类作为系统的主要入口点 |
| **v1 包桥接** | 通过修改 `sys.path` 允许从仓库根目录导入 v1 源代码 |
| **简化 API** | 暴露 `start()` / `stop()` / `get_latest_poses()` 三个核心方法 |
| **上下文管理** | 支持 `with` 语句进行资源管理 |

### 1.3 使用场景

```python
# 典型使用方式 (来自 README Quick Start)
from wifi_densepose import WiFiDensePose

system = WiFiDensePose()
system.start()
poses = system.get_latest_poses()
system.stop()

# 或使用上下文管理器
with WiFiDensePose() as system:
    poses = system.get_latest_poses()
```

---

## 2. 功能点目的

### 2.1 功能架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi_densepose (Facade)                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  WiFiDensePose Class                                    │   │
│  │  - start() / stop() / get_latest_poses()                │   │
│  │  - 上下文管理器支持 (__enter__ / __exit__)               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  sys.path 修改 (v1/src 注入)                             │   │
│  │  _v1_src = os.path.join(os.path.dirname(...), "v1")     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
└──────────────────────────────┼──────────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                         v1/src (实际实现)                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │  services/  │  │    core/    │  │       models/           │ │
│  │ orchestrator│  │ csi_processor│  │  modality_translation   │ │
│  │ pose_service│  │phase_sanitizer│  │    densepose_head      │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点详细说明

#### 2.2.1 WiFiDensePose Facade 类

**文件**: `wifi_densepose/__init__.py` (lines 27-137)

| 方法 | 功能 | 内部实现 |
|------|------|----------|
| `__init__(host, port, **kwargs)` | 初始化配置参数 | 存储 host/port/config，初始化 orchestrator 为 None |
| `start()` | 启动感知系统 | 调用 `_async_start()` 初始化并启动 ServiceOrchestrator |
| `stop()` | 停止感知系统 | 调用 orchestrator.shutdown() 清理资源 |
| `get_latest_poses()` | 获取最新姿态数据 | 调用 pose_service.get_latest() 获取姿态列表 |
| `version()` | 返回版本号 | 静态方法，返回 `__version__` |

#### 2.2.2 v1 包桥接机制

**代码位置**: `wifi_densepose/__init__.py` (lines 21-24)

```python
_v1_src = os.path.join(os.path.dirname(os.path.dirname(__file__)), "v1")
if os.path.isdir(_v1_src) and _v1_src not in sys.path:
    sys.path.insert(0, _v1_src)
```

**目的**: 允许用户从仓库根目录直接导入 `wifi_densepose`，而无需安装 v1 包。

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 系统启动流程

```
WiFiDensePose.start()
    └── _async_start()
            ├── 从 v1/src/config/settings 导入 get_settings
            ├── 从 v1/src/services/orchestrator 导入 ServiceOrchestrator
            ├── settings = get_settings()
            ├── orchestrator = ServiceOrchestrator(settings)
            ├── await orchestrator.initialize()
            │       ├── 初始化 health_service / metrics_service
            │       └── _initialize_application_services()
            │               ├── hardware_service.initialize()
            │               ├── pose_service.initialize()
            │               └── stream_service.initialize()
            └── await orchestrator.start()
                    ├── 启动核心服务
                    └── _start_background_tasks()
```

#### 3.1.2 姿态获取流程

```
get_latest_poses()
    └── _fetch_poses()
            ├── 获取 pose_service = orchestrator.pose_service
            └── await pose_service.get_latest()
                    └── 返回姿态数据列表
```

### 3.2 关键数据结构

#### 3.2.1 CSIData (CSI 数据载体)

**文件**: `v1/src/hardware/csi_extractor.py` (lines 31-43)

```python
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray      # 幅度数据 (n_antennas, n_subcarriers)
    phase: np.ndarray          # 相位数据 (n_antennas, n_subcarriers)
    frequency: float           # 频率 (Hz)
    bandwidth: float           # 带宽 (Hz)
    num_subcarriers: int       # 子载波数量
    num_antennas: int          # 天线数量
    snr: float                 # 信噪比
    metadata: Dict[str, Any]   # 元数据
```

#### 3.2.2 CSIFeatures (CSI 特征)

**文件**: `v1/src/core/csi_processor.py` (lines 25-36)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray
    amplitude_variance: np.ndarray
    phase_difference: np.ndarray
    correlation_matrix: np.ndarray
    doppler_shift: np.ndarray
    power_spectral_density: np.ndarray
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 HumanDetectionResult (人体检测结果)

**文件**: `v1/src/core/csi_processor.py` (lines 38-47)

```python
@dataclass
class HumanDetectionResult:
    human_detected: bool
    confidence: float
    motion_score: float
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

### 3.3 协议与命令

#### 3.3.1 ESP32 二进制帧格式 (ADR-018)

**文件**: `v1/src/hardware/csi_extractor.py` (lines 133-230)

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

**解析器**: `ESP32BinaryParser` 类

#### 3.3.2 ESP32 文本格式

```
CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amp],[phase]
```

**解析器**: `ESP32CSIParser` 类

#### 3.3.3 UDP 数据采集

**配置参数**:
- `aggregator_host`: 默认 `0.0.0.0`
- `aggregator_port`: 默认 `5005`
- `parser_format`: `"binary"` 时启用 UDP 读取

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 类型 | 功能描述 |
|----------|------|----------|
| `wifi_densepose/__init__.py` | Facade | 公共 API 入口 |
| `v1/src/services/orchestrator.py` | Service | 服务编排器，管理所有服务生命周期 |
| `v1/src/services/pose_service.py` | Service | 姿态估计服务 |
| `v1/src/services/hardware_service.py` | Service | 硬件接口服务 |
| `v1/src/services/stream_service.py` | Service | 实时流服务 |
| `v1/src/core/csi_processor.py` | Core | CSI 数据处理 |
| `v1/src/core/phase_sanitizer.py` | Core | 相位数据清洗 |
| `v1/src/hardware/csi_extractor.py` | Hardware | CSI 数据提取器 |
| `v1/src/models/modality_translation.py` | Model | 模态转换网络 (CSI → 视觉) |
| `v1/src/models/densepose_head.py` | Model | DensePose 预测头 |
| `v1/src/config/settings.py` | Config | Pydantic 配置管理 |
| `v1/src/config/domains.py` | Config | 域配置 (Zone/Router) |
| `v1/src/api/dependencies.py` | API | FastAPI 依赖注入 |
| `v1/src/api/routers/pose.py` | API | 姿态估计 REST API |
| `v1/src/api/websocket/pose_stream.py` | API | WebSocket 流处理 |

### 4.2 调用关系图

```
wifi_densepose/__init__.py
    │
    ├── imports ──► v1/src/services/orchestrator.py
    │                   │
    │                   ├── initializes ──► v1/src/services/pose_service.py
    │                   │                       │
    │                   │                       ├── uses ──► v1/src/core/csi_processor.py
    │                   │                       │               │
    │                   │                       │               └── uses ──► v1/src/hardware/csi_extractor.py
    │                   │                       │
    │                   │                       ├── uses ──► v1/src/core/phase_sanitizer.py
    │                   │                       │
    │                   │                       └── uses ──► v1/src/models/modality_translation.py
    │                   │                                       └── uses ──► v1/src/models/densepose_head.py
    │                   │
    │                   ├── initializes ──► v1/src/services/hardware_service.py
    │                   │                       │
    │                   │                       └── uses ──► v1/src/core/router_interface.py
    │                   │
    │                   └── initializes ──► v1/src/services/stream_service.py
    │
    └── imports ──► v1/src/config/settings.py
```

### 4.3 神经网络架构

#### 4.3.1 ModalityTranslationNetwork

**文件**: `v1/src/models/modality_translation.py`

```
输入: CSI 数据 (batch, input_channels, H, W)
    │
    ├── Encoder (Conv2d + BatchNorm + ReLU + Dropout)
    │       └── 多尺度特征提取
    │
    ├── Attention (可选, MultiheadAttention)
    │       └── 自注意力机制
    │
    └── Decoder (ConvTranspose2d + BatchNorm + ReLU)
            └── 上采样到视觉特征空间

输出: 视觉特征 (batch, output_channels, H', W')
```

#### 4.3.2 DensePoseHead

**文件**: `v1/src/models/densepose_head.py`

```
输入: 视觉特征 (batch, input_channels, H, W)
    │
    ├── Shared Conv (共享卷积层)
    │
    ├── Segmentation Head
    │       └── 身体部位分类 (num_body_parts + 1 类)
    │
    └── UV Regression Head
            └── UV 坐标回归

输出:
    - segmentation: (batch, num_parts+1, H, W)
    - uv_coordinates: (batch, 2, H, W)
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

**核心依赖** (来自 `v1/setup.py` 和 `pyproject.toml`):

| 包名 | 用途 |
|------|------|
| `torch` / `torchvision` | 神经网络推理 |
| `numpy` | 数值计算 |
| `scipy` | 信号处理 (滤波、FFT) |
| `fastapi` | Web API 框架 |
| `pydantic` / `pydantic-settings` | 配置验证 |
| `asyncio` | 异步编程 |
| `aiosqlite` / `asyncpg` | 数据库访问 |
| `redis` | 缓存和速率限制 |

### 5.2 外部硬件交互

#### 5.2.1 ESP32 CSI 数据源

- **协议**: UDP 二进制帧 (ADR-018)
- **默认端口**: 5005
- **数据格式**: I/Q 采样值 (signed i8)

#### 5.2.2 路由器 CSI 数据源

- **连接方式**: SSH
- **配置项**:
  - `router_ssh_username`: 默认 `"admin"`
  - `router_ssh_password`: 从环境变量 `ROUTER_SSH_PASSWORD` 获取
  - `wifi_interface`: 默认 `"wlan0"`

### 5.3 数据库依赖

| 类型 | 用途 | 回退机制 |
|------|------|----------|
| PostgreSQL | 主数据库 | 自动切换到 SQLite |
| SQLite | 开发/回退 | - |
| Redis | 缓存、速率限制 | 禁用缓存功能 |

### 5.4 配置依赖

**环境变量** (来自 `v1/src/config/settings.py`):

```python
# 关键配置项
SECRET_KEY              # JWT 密钥
DATABASE_URL            # 数据库连接字符串
REDIS_URL               # Redis 连接字符串
ROUTER_SSH_PASSWORD     # 路由器 SSH 密码
MOCK_HARDWARE           # 模拟硬件模式
MOCK_POSE_DATA          # 模拟姿态数据模式
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高风险

| 风险 | 描述 | 影响 | 缓解措施 |
|------|------|------|----------|
| **sys.path 修改** | Facade 修改全局 `sys.path` | 可能导致模块导入冲突 | 使用虚拟环境隔离；考虑使用 pip install -e 安装 |
| **模型权重缺失** | 生产环境需要预训练模型 | 姿态估计功能不可用 | 提供模型下载脚本；文档说明模型获取方式 |
| **硬件依赖** | 真实 CSI 数据需要 ESP32/路由器 | 无法在没有硬件的环境中运行 | 提供 mock 模式用于开发 |

#### 6.1.2 中风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **JWT 认证未配置** | 开发环境默认拒绝认证请求 | API 访问受限 |
| **Atheros 格式未实现** | RouterCSIParser 抛出 NotImplementedError | 部分路由器不支持 |
| **UDP 超时** | 无 CSI 数据时读取超时 | 服务启动延迟 |

### 6.2 边界条件

#### 6.2.1 数据边界

```python
# CSI 数据规格 (来自 references/wifi_densepose_results.csv)
- 发射天线数: 3
- 接收天线数: 3
- 子载波数: 30 (2.4GHz ± 20MHz)
- 采样率: 100 Hz
- 输入张量形状: 150×3×3 (幅度和相位)
- 输出特征形状: 3×720×1280
```

#### 6.2.2 配置边界

```python
# settings.py 中的验证器
- port: 1-65535
- stream_fps: 1-60
- pose_confidence_threshold: 0.0-1.0
- workers: >= 1
- db_pool_size: >= 1
```

### 6.3 改进建议

#### 6.3.1 架构改进

1. **移除 sys.path 修改**
   - 当前: 运行时修改 `sys.path` 导入 v1
   - 建议: 将 v1 打包为独立 wheel，通过 pip 安装依赖

2. **模型管理**
   - 当前: 模型路径通过配置指定，无自动下载
   - 建议: 实现模型仓库客户端，支持自动下载和版本管理

3. **硬件抽象层**
   - 当前: ESP32 和路由器解析器耦合在 CSIExtractor 中
   - 建议: 实现插件化硬件驱动架构

#### 6.3.2 性能优化

1. **Doppler 特征提取优化**
   - 当前实现已使用相位缓存 (O(1) 访问)
   - 建议: 考虑使用环形缓冲区避免内存分配

2. **批处理推理**
   - 当前: 单帧处理
   - 建议: 实现动态批处理以提高 GPU 利用率

#### 6.3.3 可靠性改进

1. **健康检查增强**
   - 当前: 基础服务状态检查
   - 建议: 添加 CSI 数据流健康检查、模型推理延迟监控

2. **配置验证**
   - 当前: Pydantic 字段验证
   - 建议: 启动时进行端到端配置验证 (数据库连接、硬件可达性)

#### 6.3.4 测试覆盖

1. **单元测试**
   - 已覆盖: CSI 提取器、处理器、相位清洗器
   - 缺失: 模型推理测试 (需要 mock torch)

2. **集成测试**
   - 已覆盖: API 端点、WebSocket 流、全系统集成
   - 建议: 添加硬件在环 (HIL) 测试

---

## 7. 附录

### 7.1 测试文件清单

| 测试文件 | 类型 | 覆盖范围 |
|----------|------|----------|
| `v1/tests/unit/test_csi_processor.py` | 单元测试 | CSI 处理器功能 |
| `v1/tests/unit/test_csi_extractor.py` | 单元测试 | CSI 提取器 |
| `v1/tests/unit/test_phase_sanitizer.py` | 单元测试 | 相位清洗 |
| `v1/tests/unit/test_modality_translation.py` | 单元测试 | 模态转换网络 |
| `v1/tests/unit/test_densepose_head.py` | 单元测试 | DensePose 头 |
| `v1/tests/integration/test_full_system_integration.py` | 集成测试 | 全系统流程 |
| `v1/tests/integration/test_api_endpoints.py` | 集成测试 | API 端点 |
| `v1/tests/integration/test_websocket_streaming.py` | 集成测试 | WebSocket 流 |

### 7.2 参考数据

**性能基准** (来自 `references/wifi_densepose_results.csv`):

```
WiFi_Same_Layout_AP: 43.5
WiFi_Same_Layout_AP@50: 87.2
WiFi_Different_Layout_AP: 27.3
Image_Same_Layout_AP: 84.7
```

### 7.3 相关 ADR

- **ADR-018**: ESP32 开发实现 (二进制 CSI 帧格式)
- **ADR-052**: Tauri 桌面前端
- **ADR-058**: RuVector WASM 浏览器姿态示例

---

*文档结束*
