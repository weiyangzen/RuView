# DIR v1 深度研究文档

> **研究对象**: `/home/sansha/Github/RuView/v1` - WiFi-DensePose API v1 版本目录
> **研究时间**: 2026-04-05
> **研究执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

DIR v1 是 **WiFi-DensePose** 项目的第一个主要版本实现，是一个基于 WiFi 信道状态信息 (CSI) 的人体姿态估计系统。该系统通过分析 WiFi 信号在环境中的传播特性，实现无需视觉传感器的人体姿态检测和动作识别。

### 1.2 核心场景

| 场景 | 描述 |
|------|------|
| **智能家居监控** | 通过 WiFi 信号检测室内人员位置和活动状态 |
| **健康监护** | 监测老年人跌倒、异常活动等行为 |
| **安防监控** | 无摄像头环境下的入侵检测和人员追踪 |
| **人体姿态分析** | 通过 CSI 数据推断人体关键点位置 |

### 1.3 系统职责

1. **CSI 数据采集**: 从 ESP32、路由器等硬件设备采集 WiFi CSI 数据
2. **信号处理**: 对原始 CSI 数据进行预处理、降噪、相位校正
3. **特征提取**: 提取幅度、相位、多普勒频移等特征
4. **姿态估计**: 使用 DensePose 神经网络从 CSI 特征推断人体姿态
5. **实时流服务**: 通过 WebSocket 提供实时姿态数据流
6. **数据持久化**: 存储 CSI 数据、姿态检测结果到数据库

---

## 2. 功能点目的

### 2.1 核心功能模块

```
v1/
├── src/
│   ├── api/              # RESTful API 和 WebSocket 接口
│   ├── commands/         # CLI 命令实现 (start/stop/status)
│   ├── config/           # 配置管理 (Settings + DomainConfig)
│   ├── core/             # 核心处理模块 (CSIProcessor, PhaseSanitizer)
│   ├── database/         # 数据库模型和连接管理
│   ├── hardware/         # 硬件接口 (CSIExtractor)
│   ├── middleware/       # 中间件 (Auth, RateLimit, CORS)
│   ├── models/           # 神经网络模型 (DensePoseHead)
│   ├── sensing/          # 感知层 (RSSI 收集、特征提取)
│   ├── services/         # 业务服务 (PoseService, HardwareService)
│   └── tasks/            # 后台任务 (Backup, Cleanup, Monitoring)
```

### 2.2 功能详细说明

| 功能模块 | 目的 | 关键类/文件 |
|---------|------|------------|
| **CSI 提取** | 从硬件获取原始 CSI 数据 | `hardware/csi_extractor.py` - `CSIExtractor` |
| **CSI 处理** | 预处理、特征提取、人体检测 | `core/csi_processor.py` - `CSIProcessor` |
| **相位消毒** | 解缠绕、去噪、平滑相位数据 | `core/phase_sanitizer.py` - `PhaseSanitizer` |
| **姿态估计** | 从 CSI 特征推断人体姿态 | `services/pose_service.py` - `PoseService` |
| **服务编排** | 管理所有服务的生命周期 | `services/orchestrator.py` - `ServiceOrchestrator` |
| **数据存储** | 管理 PostgreSQL/SQLite/Redis 连接 | `database/connection.py` - `DatabaseManager` |
| **配置管理** | 环境配置和领域配置管理 | `config/settings.py`, `config/domains.py` |

---

## 3. 具体技术实现

### 3.1 CSI 数据流程

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Hardware      │───▶│  CSIExtractor    │───▶│  CSIProcessor   │
│ (ESP32/Router)  │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
                              ┌──────────────────────────┼──────────┐
                              ▼                          ▼          ▼
                       ┌──────────────┐          ┌─────────────┐  ┌─────────────┐
                       │PhaseSanitizer│          │Feature Extraction│ │Human Detection│
                       └──────────────┘          └─────────────┘  └─────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 CSIData (CSI 数据)

```python
@dataclass
class CSIData:
    timestamp: datetime          # 采集时间戳
    amplitude: np.ndarray        # 幅度数据 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位数据 (n_antennas, n_subcarriers)
    frequency: float             # 载波频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量
    num_antennas: int            # 天线数量
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 元数据
```

#### 3.2.2 CSIFeatures (CSI 特征)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray       # 幅度均值
    amplitude_variance: np.ndarray   # 幅度方差
    phase_difference: np.ndarray     # 相位差
    correlation_matrix: np.ndarray   # 天线间相关性矩阵
    doppler_shift: np.ndarray        # 多普勒频移
    power_spectral_density: np.ndarray  # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 HumanDetectionResult (人体检测结果)

```python
@dataclass
class HumanDetectionResult:
    human_detected: bool         # 是否检测到人体
    confidence: float            # 置信度 (0-1)
    motion_score: float          # 运动分数
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

### 3.3 协议与格式

#### 3.3.1 ESP32 CSI 文本格式

```
CSI_DATA:<timestamp_ms>,<num_antennas>,<num_subcarriers>,<freq_mhz>,<bw_mhz>,<snr>,[amplitude...],[phase...]
```

示例:
```
CSI_DATA:1234567890,3,56,2400,20,15.5,[1.0,2.0,...],[0.5,1.5,...]
```

#### 3.3.2 ESP32 二进制格式 (ADR-018)

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | Magic: 0xC5110001 (LE) |
| 4 | 1 | Node ID |
| 5 | 1 | Number of antennas |
| 6 | 2 | Number of subcarriers (LE u16) |
| 8 | 4 | Frequency MHz (LE u32) |
| 12 | 4 | Sequence number (LE u32) |
| 16 | 1 | RSSI (i8) |
| 17 | 1 | Noise floor (i8) |
| 18 | 2 | Reserved |
| 20 | N*2 | I/Q pairs (n_antennas * n_subcarriers * 2 bytes) |

### 3.4 关键算法实现

#### 3.4.1 多普勒特征提取 (优化版)

```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    """使用缓存的相位数据进行 O(1) 多普勒特征提取"""
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # 使用预计算的相位缓存
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 计算时域相位差
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 获取多普勒谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        doppler_shift = doppler_spectrum / np.max(doppler_spectrum)
    else:
        doppler_shift = np.zeros(n_doppler_bins)
    
    # 功率谱密度
    psd = np.abs(scipy.fft.fft(csi_data.amplitude.flatten(), n=128)) ** 2
    
    return doppler_shift, psd
```

#### 3.4.2 相位消毒流程

```python
def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
    """完整的相位消毒流水线"""
    # 1. 验证输入数据
    self.validate_phase_data(phase_data)
    
    # 2. 相位解缠绕 (unwrap)
    sanitized_data = self.unwrap_phase(phase_data)
    
    # 3. 异常值检测和插值
    sanitized_data = self.remove_outliers(sanitized_data)
    
    # 4. 平滑处理
    sanitized_data = self.smooth_phase(sanitized_data)
    
    # 5. 低通滤波去噪
    sanitized_data = self.filter_noise(sanitized_data)
    
    return sanitized_data
```

### 3.5 CLI 命令

| 命令 | 功能 | 实现文件 |
|------|------|---------|
| `wifi-densepose start` | 启动 API 服务 | `src/commands/start.py` |
| `wifi-densepose stop` | 停止 API 服务 | `src/commands/stop.py` |
| `wifi-densepose status` | 查看服务状态 | `src/commands/status.py` |
| `wifi-densepose db init` | 初始化数据库 | `src/cli.py` |
| `wifi-densepose db migrate` | 执行数据库迁移 | `src/cli.py` |
| `wifi-densepose tasks run` | 运行后台任务 | `src/cli.py` |
| `wifi-densepose config validate` | 验证配置 | `src/cli.py` |

---

## 4. 关键代码路径与文件引用

### 4.1 核心处理链

```
入口点:
├── src/app.py                      # FastAPI 应用工厂
│   └── create_app()               # 创建应用实例
│
├── src/services/orchestrator.py    # 服务编排器
│   ├── initialize()               # 初始化所有服务
│   ├── start()                    # 启动服务
│   └── shutdown()                 # 关闭服务
│
├── src/services/pose_service.py    # 姿态估计服务
│   ├── process_csi_data()         # 处理 CSI 数据
│   ├── _process_csi()             # 内部 CSI 处理
│   └── _estimate_poses()          # 姿态估计
│
├── src/core/csi_processor.py       # CSI 处理器
│   ├── process_csi_data()         # 主处理流程
│   ├── preprocess_csi_data()      # 预处理
│   ├── extract_features()         # 特征提取
│   └── detect_human_presence()    # 人体检测
│
└── src/core/phase_sanitizer.py     # 相位消毒器
    ├── sanitize_phase()           # 消毒主流程
    ├── unwrap_phase()             # 相位解缠绕
    ├── remove_outliers()          # 异常值去除
    └── smooth_phase()             # 平滑处理
```

### 4.2 数据流路径

```
硬件层:
  src/hardware/csi_extractor.py
  ├── CSIExtractor                 # CSI 提取器主类
  ├── ESP32CSIParser              # ESP32 文本格式解析
  ├── ESP32BinaryParser           # ESP32 二进制格式解析
  └── RouterCSIParser             # 路由器 CSI 解析

数据层:
  src/database/
  ├── connection.py                # 数据库连接管理
  │   └── DatabaseManager         # 连接池管理
  ├── models.py                    # SQLAlchemy 模型
  │   ├── Device                  # 设备模型
  │   ├── Session                 # 会话模型
  │   ├── CSIData                 # CSI 数据模型
  │   ├── PoseDetection           # 姿态检测结果
  │   ├── SystemMetric            # 系统指标
  │   └── AuditLog                # 审计日志
  └── model_types.py               # 自定义字段类型
```

### 4.3 配置管理

```
配置层:
  src/config/
  ├── settings.py                  # 应用配置
  │   ├── Settings                # Pydantic 配置类
  │   ├── get_settings()          # 获取配置实例
  │   └── create_directories()    # 创建必要目录
  └── domains.py                   # 领域配置
      ├── DomainConfig            # 领域配置容器
      ├── ZoneConfig              # 区域配置
      ├── RouterConfig            # 路由器配置
      └── PoseModelConfig         # 姿态模型配置
```

### 4.4 关键文件引用表

| 文件路径 | 行数 | 核心类/函数 | 职责 |
|---------|------|------------|------|
| `src/hardware/csi_extractor.py` | 516 | `CSIExtractor`, `ESP32BinaryParser` | CSI 数据采集和解析 |
| `src/core/csi_processor.py` | 467 | `CSIProcessor` | CSI 信号处理 |
| `src/core/phase_sanitizer.py` | 347 | `PhaseSanitizer` | 相位数据消毒 |
| `src/services/pose_service.py` | 856 | `PoseService` | 姿态估计服务 |
| `src/services/orchestrator.py` | 395 | `ServiceOrchestrator` | 服务生命周期管理 |
| `src/database/connection.py` | 640 | `DatabaseManager` | 数据库连接管理 |
| `src/database/models.py` | 498 | `Device`, `CSIData`, `PoseDetection` | 数据模型定义 |
| `src/config/settings.py` | 437 | `Settings` | 应用配置管理 |
| `src/config/domains.py` | 481 | `DomainConfig` | 领域配置管理 |
| `src/app.py` | 337 | `create_app()` | FastAPI 应用工厂 |
| `src/cli.py` | 620 | `cli` | 命令行接口 |

---

## 5. 依赖与外部交互

### 5.1 核心依赖

```toml
# 主要依赖 (from setup.py/requirements.txt)
fastapi>=0.104.0          # Web 框架
uvicorn[standard]>=0.24.0 # ASGI 服务器
pydantic>=2.5.0           # 数据验证
pydantic-settings>=2.1.0  # 配置管理
sqlalchemy[asyncio]>=2.0.0 # ORM
asyncpg>=0.29.0           # PostgreSQL 异步驱动
aiosqlite>=0.19.0         # SQLite 异步驱动
redis>=5.0.0              # Redis 客户端
numpy>=1.24.0             # 数值计算
scipy>=1.11.0             # 科学计算
torch>=2.1.0              # 深度学习框架
opencv-python>=4.8.0      # 图像处理
click>=8.1.0              # CLI 框架
```

### 5.2 外部系统交互

```
┌─────────────────────────────────────────────────────────────┐
│                        WiFi-DensePose v1                     │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌──────────────┐    ┌─────────────────┐    ┌──────────────┐
│   Hardware   │    │   Database      │    │   External   │
│              │    │                 │    │   Services   │
├──────────────┤    ├─────────────────┤    ├──────────────┤
│ ESP32        │    │ PostgreSQL      │    │ Redis        │
│ (UDP:5005)   │◄──►│ (Primary)       │◄──►│ (Cache/Rate  │
│              │    │                 │    │  Limiting)   │
│ Router       │    │ SQLite          │    │              │
│ (SSH/Serial) │    │ (Fallback)      │    │              │
└──────────────┘    └─────────────────┘    └──────────────┘
```

### 5.3 数据库模型关系

```
Device (1) ───────< (N) Session
   │                     │
   │                     │
   └──< (N) CSIData      └──< (N) PoseDetection
```

### 5.4 API 端点

| 端点 | 方法 | 功能 |
|------|------|------|
| `/` | GET | API 信息 |
| `/health` | GET | 健康检查 |
| `/api/v1/info` | GET | 详细 API 信息 |
| `/api/v1/status` | GET | 服务状态 |
| `/api/v1/metrics` | GET | 指标数据 |
| `/api/v1/pose/estimate` | POST | 姿态估计 |
| `/api/v1/pose/zones` | GET | 区域占用情况 |
| `/api/v1/stream/start` | POST | 启动流 |
| `/ws/pose` | WebSocket | 实时姿态流 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 描述 | 影响 | 缓解措施 |
|---------|------|------|---------|
| **硬件依赖** | Atheros CSI 格式解析未实现 | 无法使用部分路由器 | 使用 ESP32 替代 |
| **模型依赖** | DensePose 模型权重未提供 | 姿态估计精度受限 | 需自行训练或下载预训练模型 |
| **性能瓶颈** | 相位消毒使用 Python 循环 | 高采样率时性能下降 | 考虑 Numba/Cython 优化 |
| **数据质量** | CSI 数据受多径效应影响 | 复杂环境下精度下降 | 增加校准流程 |
| **数据库** | SQLite 不适合高并发 | 生产环境性能受限 | 使用 PostgreSQL |

### 6.2 边界条件

1. **CSI 数据限制**:
   - 子载波数量: 56 (20MHz), 114 (40MHz), 242 (80MHz), 484 (160MHz)
   - 天线数量: 通常 2-4 根
   - 采样率: 最高 1000 Hz (受硬件限制)

2. **姿态估计限制**:
   - 最大检测人数: 10 人 (可配置)
   - 置信度阈值: 0.5 (默认)
   - 处理延迟: ~50-100ms (取决于硬件)

3. **系统限制**:
   - 内存使用: 随历史数据缓存增长
   - 磁盘使用: 日志和备份需要定期清理
   - 并发连接: 受数据库连接池限制

### 6.3 改进建议

#### 6.3.1 性能优化

```python
# 建议: 使用 Numba 加速相位消毒
from numba import jit

@jit(nopython=True)
def fast_unwrap_phase(phase_data):
    """使用 Numba 加速相位解缠绕"""
    result = np.zeros_like(phase_data)
    for i in range(phase_data.shape[0]):
        result[i] = np.unwrap(phase_data[i])
    return result
```

#### 6.3.2 架构改进

1. **引入消息队列**: 使用 Redis Streams 或 RabbitMQ 处理高吞吐 CSI 数据
2. **模型服务化**: 将 DensePose 模型部署为独立服务，支持 GPU 推理
3. **边缘计算**: 在 ESP32 端进行初步数据过滤，减少传输量
4. **数据压缩**: 对 CSI 历史数据进行压缩存储

#### 6.3.3 可靠性增强

1. **断线重连**: CSIExtractor 增加自动重连机制
2. **数据校验**: 增加 CRC 校验确保 CSI 数据完整性
3. **降级策略**: 当姿态估计失败时，提供基于规则的备用检测
4. **监控告警**: 增加关键指标告警 (检测率、延迟、错误率)

#### 6.3.4 代码质量

1. **类型注解**: 完善所有函数的类型注解
2. **单元测试**: 增加 CSI 处理链的单元测试覆盖率
3. **文档完善**: 补充 API 文档和架构设计文档
4. **配置验证**: 增加启动时的配置完整性检查

### 6.4 技术债务

| 位置 | 问题 | 建议 |
|------|------|------|
| `csi_extractor.py:268` | Atheros 格式解析抛出 NotImplementedError | 实现二进制格式解析器 |
| `pose_service.py:236-237` | Mock 数据生成在业务代码中 | 完全分离到测试模块 |
| `phase_sanitizer.py:203-219` | 平滑算法使用 Python 循环 | 使用 NumPy 向量化操作 |
| `csi_processor.py:86-87` | 多普勒缓存大小固定 | 根据内存动态调整 |

---

## 7. 附录

### 7.1 目录结构总览

```
v1/
├── src/                          # 源代码
│   ├── __init__.py              # 包初始化，版本信息
│   ├── app.py                   # FastAPI 应用工厂
│   ├── cli.py                   # 命令行接口
│   ├── main.py                  # 入口点
│   ├── logger.py                # 日志配置
│   ├── config.py                # 旧版配置 (兼容)
│   ├── api/                     # API 层
│   │   ├── main.py
│   │   ├── dependencies.py
│   │   ├── middleware/
│   │   ├── routers/
│   │   └── websocket/
│   ├── commands/                # CLI 命令
│   │   ├── start.py
│   │   ├── stop.py
│   │   └── status.py
│   ├── config/                  # 配置管理
│   │   ├── __init__.py
│   │   ├── settings.py          # Pydantic 配置
│   │   └── domains.py           # 领域配置
│   ├── core/                    # 核心处理
│   │   ├── __init__.py
│   │   ├── csi_processor.py     # CSI 处理
│   │   ├── phase_sanitizer.py   # 相位消毒
│   │   └── router_interface.py  # 路由器接口
│   ├── database/                # 数据层
│   │   ├── connection.py        # 连接管理
│   │   ├── models.py            # 数据模型
│   │   ├── model_types.py       # 自定义类型
│   │   └── migrations/          # 数据库迁移
│   ├── hardware/                # 硬件层
│   │   ├── __init__.py
│   │   ├── csi_extractor.py     # CSI 提取
│   │   └── router_interface.py  # 路由器接口
│   ├── middleware/              # 中间件
│   │   ├── auth.py
│   │   ├── cors.py
│   │   ├── error_handler.py
│   │   └── rate_limit.py
│   ├── models/                  # 神经网络模型
│   │   ├── densepose_head.py    # DensePose 头部
│   │   └── modality_translation.py  # 模态转换
│   ├── sensing/                 # 感知层
│   │   ├── backend.py
│   │   ├── classifier.py
│   │   ├── feature_extractor.py
│   │   ├── mac_wifi.swift       # macOS WiFi 工具
│   │   ├── rssi_collector.py    # RSSI 收集
│   │   └── ws_server.py         # WebSocket 服务器
│   ├── services/                # 业务服务
│   │   ├── __init__.py
│   │   ├── hardware_service.py
│   │   ├── health_check.py
│   │   ├── metrics.py
│   │   ├── orchestrator.py      # 服务编排
│   │   ├── pose_service.py      # 姿态服务
│   │   └── stream_service.py    # 流服务
│   ├── tasks/                   # 后台任务
│   │   ├── backup.py            # 备份任务
│   │   ├── cleanup.py           # 清理任务
│   │   └── monitoring.py        # 监控任务
│   └── testing/                 # 测试工具
│       ├── __init__.py
│       ├── mock_csi_generator.py
│       └── mock_pose_generator.py
├── tests/                        # 测试代码
├── data/                         # 数据目录
├── docs/                         # 文档
└── scripts/                      # 脚本
```

### 7.2 版本信息

- **版本**: 1.1.0
- **Python**: 3.8+
- **FastAPI**: 0.104.0+
- **SQLAlchemy**: 2.0+
- **PyTorch**: 2.1+

---

*文档结束*
