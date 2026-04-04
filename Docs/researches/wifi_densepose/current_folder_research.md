# WiFi-DensePose 模块深度研究文档

**研究范围**: `/home/sansha/Github/RuView/wifi_densepose/` 及其上下文依赖  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  

---

## 1. 场景与职责

### 1.1 模块定位

`wifi_densepose` 是 WiFi-DensePose 系统的 **Python 包入口模块**，作为高层 Facade 封装底层复杂的 ServiceOrchestrator，为外部用户提供简洁的 `start / get_latest_poses / stop` API。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **包入口封装** | 提供 `WiFiDensePose` 类作为统一入口，屏蔽内部服务编排复杂度 |
| **v1 源码桥接** | 通过动态修改 `sys.path` 允许从仓库根目录导入 `v1/src` 包 |
| **异步生命周期管理** | 封装异步初始化、启动、关闭流程，提供同步阻塞式 API |
| **上下文管理器支持** | 实现 `__enter__` / `__exit__` 支持 `with` 语句 |

### 1.3 使用场景

```python
# 快速启动场景
from wifi_densepose import WiFiDensePose

system = WiFiDensePose()
system.start()
poses = system.get_latest_poses()
system.stop()

# 上下文管理器场景
with WiFiDensePose() as system:
    poses = system.get_latest_poses()
```

---

## 2. 功能点目的

### 2.1 WiFiDensePose 类功能分解

| 方法 | 目的 | 关键实现 |
|------|------|----------|
| `__init__(host, port, **kwargs)` | 初始化配置参数 | 存储 host/port，接收额外配置 |
| `start()` | 同步阻塞启动系统 | 调用 `_async_start()` 在事件循环中执行 |
| `stop()` | 同步阻塞停止系统 | 调用 orchestrator 的 shutdown |
| `get_latest_poses()` | 获取最新姿态数据 | 异步获取 pose_service.get_latest() |
| `version()` | 返回版本号 | 静态方法返回 `__version__` |

### 2.2 内部服务编排流程

```
WiFiDensePose.start()
    └── _async_start()
        ├── get_settings()              # 加载 Pydantic 配置
        ├── ServiceOrchestrator(settings)
        │   ├── initialize()
        │   │   ├── HealthCheckService.initialize()
        │   │   ├── MetricsService.initialize()
        │   │   └── _initialize_application_services()
        │   │       ├── HardwareService.initialize()  → CSI 硬件连接
        │   │       ├── PoseService.initialize()      → 加载神经网络模型
        │   │       └── StreamService.initialize()    → WebSocket 准备
        │   └── start()
        │       ├── 启动后台任务（健康检查、指标收集）
        │       └── PoseStreamHandler.start_streaming()  # 实时流
        └── 标记 _running = True
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 数据模型 (`CSIData`)

```python
@dataclass
class CSIData:
    timestamp: datetime      # UTC 时间戳
    amplitude: np.ndarray    # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray        # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float         # 载波频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量 (通常 56/64)
    num_antennas: int        # 天线数量 (通常 3-4)
    snr: float               # 信噪比 (dB)
    metadata: Dict[str, Any] # 附加元数据
```

#### 3.1.2 CSI 特征结构 (`CSIFeatures`)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 幅度均值
    amplitude_variance: np.ndarray       # 幅度方差
    phase_difference: np.ndarray         # 相位差
    correlation_matrix: np.ndarray       # 天线间相关性
    doppler_shift: np.ndarray            # 多普勒频移
    power_spectral_density: np.ndarray   # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.1.3 人体检测结果 (`HumanDetectionResult`)

```python
@dataclass
class HumanDetectionResult:
    human_detected: bool      # 是否检测到人体
    confidence: float         # 置信度 (0-1)
    motion_score: float       # 运动评分
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

### 3.2 核心处理流程

#### 3.2.1 CSI 数据处理流水线

```
原始 CSI 数据 (CSIData)
    ↓
preprocess_csi_data()
    ├── _remove_noise()          # 基于阈值降噪
    ├── _apply_windowing()       # Hamming 窗减少频谱泄漏
    └── _normalize_amplitude()   # 单位方差归一化
    ↓
extract_features()
    ├── _extract_amplitude_features()   # 幅度统计特征
    ├── _extract_phase_features()       # 相位差特征
    ├── _extract_correlation_features() # 天线相关性
    └── _extract_doppler_features()     # 多普勒频移 (缓存优化 O(1))
    ↓
detect_human_presence()
    ├── _analyze_motion_patterns()      # 运动模式分析
    ├── _calculate_detection_confidence() # 置信度计算
    └── _apply_temporal_smoothing()     # 时序平滑
    ↓
HumanDetectionResult
```

#### 3.2.2 姿态估计流程

```
CSI 数据 → PoseService.process_csi_data()
    ├── CSIProcessor.process_csi_data()  # 特征提取
    ├── PhaseSanitizer.sanitize()        # 相位净化
    │   ├── unwrap_phase()               # 相位解缠绕
    │   ├── remove_outliers()            # 异常值剔除 (Z-score)
    │   ├── smooth_phase()               # 移动平均平滑
    │   └── filter_noise()               # Butterworth 低通滤波
    │
    └── ModalityTranslationNetwork       # 模态转换 (CSI → 视觉特征)
        ├── Encoder: Conv2d + BatchNorm + ReLU
        ├── Attention: MultiheadAttention (可选)
        └── Decoder: ConvTranspose2d 上采样
    
    → DensePoseHead                      # DensePose 头部网络
        ├── Shared Conv 层
        ├── Segmentation Head: 身体部位分割
        └── UV Regression Head: UV 坐标回归
    
    → Pose 输出 (keypoints, bounding_box, activity)
```

### 3.3 神经网络架构

#### 3.3.1 ModalityTranslationNetwork

```python
# 编码器 (Encoder)
Input: (batch, input_channels, H, W)
    ↓ Conv2d(stride=1/2) + BatchNorm + ReLU + Dropout
Hidden: [128, 256, 512] channels

# 注意力机制 (可选)
MultiheadAttention(embed_dim=512, num_heads=8)

# 解码器 (Decoder)
ConvTranspose2d(stride=2) 上采样
Output: (batch, output_channels, H', W')
```

#### 3.3.2 DensePoseHead

```python
# 共享特征处理
Shared Conv: input_channels → hidden_channels[128, 64]

# 分割头 (Segmentation Head)
Conv2d → BatchNorm → ReLU → Dropout
ConvTranspose2d (上采样 2x)
Conv2d (输出: num_body_parts + 1)

# UV 回归头 (UV Regression Head)
Conv2d → BatchNorm → ReLU → Dropout
ConvTranspose2d (上采样 2x)
Conv2d (输出: num_uv_coordinates)
Sigmoid 归一化到 [0, 1]
```

### 3.4 数据解析协议

#### 3.4.1 ESP32 CSI 文本格式

```
CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amplitude...],[phase...]

示例:
CSI_DATA:1234567890,3,56,2400,20,15.5,[1.0,2.0,...],[0.5,1.5,...]
```

#### 3.4.2 ESP32 二进制格式 (ADR-018)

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
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
wifi_densepose/
└── __init__.py                    # 包入口，WiFiDensePose Facade

v1/src/                            # 实际业务实现
├── __init__.py                    # v1 包初始化
├── app.py                         # FastAPI 应用实例
├── cli.py                         # 命令行接口 (Click)
├── main.py                        # 应用入口
│
├── api/                           # API 层
│   ├── dependencies.py            # FastAPI 依赖注入
│   ├── main.py                    # API 路由聚合
│   ├── middleware/                # 中间件 (auth, cors, rate_limit)
│   ├── routers/                   # HTTP 路由
│   │   ├── health.py              # 健康检查端点
│   │   ├── pose.py                # 姿态估计 API (420 lines)
│   │   └── stream.py              # 流管理 API (465 lines)
│   └── websocket/                 # WebSocket 处理
│       ├── connection_manager.py  # 连接管理 (461 lines)
│       └── pose_stream.py         # 姿态流处理器 (384 lines)
│
├── config/                        # 配置层
│   ├── domains.py                 # 域配置 (Zone, Router, Model)
│   └── settings.py                # Pydantic 设置 (437 lines)
│
├── core/                          # 核心处理
│   ├── csi_processor.py           # CSI 处理器 (467 lines)
│   ├── phase_sanitizer.py         # 相位净化 (347 lines)
│   └── router_interface.py        # 路由器接口 (294 lines)
│
├── hardware/                      # 硬件交互
│   ├── csi_extractor.py           # CSI 提取器 (516 lines)
│   └── router_interface.py        # 路由器接口实现
│
├── models/                        # 神经网络模型
│   ├── densepose_head.py          # DensePose 头部 (279 lines)
│   └── modality_translation.py    # 模态转换网络 (301 lines)
│
├── services/                      # 服务层
│   ├── hardware_service.py        # 硬件服务 (482 lines)
│   ├── health_check.py            # 健康检查服务
│   ├── metrics.py                 # 指标收集服务
│   ├── orchestrator.py            # 服务编排器 (395 lines)
│   ├── pose_service.py            # 姿态服务 (856 lines)
│   └── stream_service.py          # 流服务 (397 lines)
│
├── tasks/                         # 后台任务
│   ├── backup.py                  # 数据备份
│   ├── cleanup.py                 # 数据清理
│   └── monitoring.py              # 监控任务
│
└── testing/                       # 测试工具
    ├── mock_csi_generator.py      # CSI 模拟生成器 (178 lines)
    └── mock_pose_generator.py     # 姿态模拟生成器 (301 lines)
```

### 4.2 关键调用链

#### 4.2.1 启动调用链

```
wifi_densepose/__init__.py:WiFiDensePose.start()
    → _async_start()
        → v1/src/config/settings.py:get_settings()
        → v1/src/services/orchestrator.py:ServiceOrchestrator.__init__()
        → v1/src/services/orchestrator.py:initialize()
            → HealthCheckService.initialize()
            → MetricsService.initialize()
            → _initialize_application_services()
                → v1/src/api/dependencies.py:get_hardware_service()
                → v1/src/api/dependencies.py:get_pose_service()
                → v1/src/api/dependencies.py:get_stream_service()
        → v1/src/services/orchestrator.py:start()
            → _start_background_tasks()
                → PoseStreamHandler.start_streaming()
```

#### 4.2.2 CSI 数据处理调用链

```
v1/src/services/pose_service.py:process_csi_data()
    → _process_csi()
        → v1/src/core/csi_processor.py:process_csi_data()
            → preprocess_csi_data()
            → extract_features()
            → detect_human_presence()
        → v1/src/core/phase_sanitizer.py:sanitize()
    → _estimate_poses()
        → v1/src/models/modality_translation.py:forward()
        → v1/src/models/densepose_head.py:forward()
        → _parse_pose_outputs()
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖 (pyproject.toml)

| 类别 | 关键依赖 | 用途 |
|------|----------|------|
| **Web 框架** | fastapi>=0.104.0, uvicorn | REST API 和 WebSocket 服务 |
| **配置** | pydantic>=2.5.0, pydantic-settings | 类型安全的配置管理 |
| **数据库** | sqlalchemy>=2.0.0, asyncpg, psycopg2-binary | 异步 PostgreSQL 访问 |
| **缓存** | redis>=5.0.0, aioredis | 分布式缓存和速率限制 |
| **神经网络** | torch>=2.1.0, torchvision | DensePose 模型推理 |
| **信号处理** | scipy>=1.11.0, numpy | CSI 数据处理、滤波 |
| **硬件交互** | scapy>=2.5.0, pyserial, paramiko | CSI 提取、SSH 连接路由器 |
| **任务队列** | celery>=5.3.0 | 后台任务处理 |
| **监控** | prometheus-client, structlog | 指标收集和日志 |

### 5.2 外部系统交互

```
WiFi-DensePose System
    │
    ├──→ WiFi Routers / ESP32          # CSI 数据采集
    │      ├── SSH (paramiko)           # 路由器命令执行
    │      ├── UDP Socket               # 二进制 CSI 帧接收
    │      └── Serial                   # ESP32 串口通信
    │
    ├──→ PostgreSQL                     # 数据持久化
    │      └── SQLAlchemy async session
    │
    ├──→ Redis                          # 缓存 / 速率限制
    │      └── aioredis connection pool
    │
    ├──→ Prometheus                     # 指标上报
    │      └── /metrics endpoint
    │
    └──→ WebSocket Clients              # 实时姿态流
           └── FastAPI WebSocket
```

### 5.3 硬件支持

| 硬件类型 | 支持状态 | 协议/接口 |
|----------|----------|-----------|
| ESP32 | ✅ 完整支持 | 串口文本 / UDP 二进制 |
| Atheros 路由器 | ⚠️ 部分支持 | SSH + CSI Tool (未实现) |
| Nexmon (Broadcom) | ⚠️ 计划中 | SSH + Nexmon 工具 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高优先级风险

| 风险 | 影响 | 位置 | 缓解措施 |
|------|------|------|----------|
| **Mock 数据混入生产** | 虚假姿态检测结果 | `pose_service.py:236-237` | 强制检查 `mock_pose_data` 设置，生产环境拒绝启动 |
| **真实 CSI 采集未实现** | 无法获取真实数据 | `router_interface.py:152-169` | 需要实现具体硬件的 CSI 提取命令 |
| **JWT 认证未配置** | 安全漏洞 | `dependencies.py:82-108` | 生产环境必须配置 JWT_SECRET |
| **模型权重加载缺失** | 姿态估计失效 | `pose_service.py:111-119` | 需要预训练模型文件 |

#### 6.1.2 技术债务

```python
# 1. 硬编码配置分散
# v1/src/services/pose_service.py:66-76
# CSI 配置硬编码在初始化中，应从配置文件读取

# 2. 异常处理过于宽泛
# v1/src/services/pose_service.py:273-275
try:
    ...
except Exception as e:  # 过于宽泛
    return []

# 3. 同步阻塞调用在异步上下文
# wifi_densepose/__init__.py:52-53
loop.run_until_complete(self._async_start())  # 可能阻塞事件循环
```

### 6.2 边界限制

| 边界 | 当前限制 | 说明 |
|------|----------|------|
| **最大子载波数** | 242 (80MHz) | 由 ESP32 固件限制 |
| **采样率** | 1000 Hz | CSI 数据收集频率 |
| **姿态检测人数** | 10 人/帧 | `pose_max_persons` 配置 |
| **WebSocket 连接数** | 100 | `max_connections` 默认配置 |
| **历史数据保留** | 30 天 | `csi_data_retention_days` |
| **流缓冲区大小** | 100 | `stream_buffer_size` |

### 6.3 改进建议

#### 6.3.1 架构改进

```python
# 建议 1: 引入 CSI 数据验证层
class CSIDataValidator:
    """在数据进入处理流水线前验证数据质量"""
    def validate(self, csi_data: CSIData) -> ValidationResult:
        # 检查 SNR、幅度范围、相位连续性
        pass

# 建议 2: 模型权重热加载
class ModelManager:
    """支持模型权重的动态加载和切换"""
    async def reload_model(self, model_path: str):
        pass

# 建议 3: CSI 数据持久化策略
class CSIDataArchiver:
    """分级存储: 热数据(Redis) → 温数据(PostgreSQL) → 冷数据(S3)"""
    pass
```

#### 6.3.2 性能优化

| 优化点 | 当前实现 | 建议方案 | 预期收益 |
|--------|----------|----------|----------|
| **CSI 处理批量化** | 单帧处理 | 实现 `process_batch()` | 3-5x 吞吐提升 |
| **Doppler 计算** | 每次重新计算 | 缓存相位差 (已实现部分) | O(n) → O(1) |
| **模型推理** | CPU (默认) | GPU 加速 + TensorRT | 10-20x 延迟降低 |
| **WebSocket 广播** | 逐个发送 | 使用 Redis Pub/Sub 集群 | 支持万级连接 |

#### 6.3.3 测试覆盖

```python
# 当前测试缺口:
# 1. 缺少硬件集成测试 (需要模拟 CSI 硬件)
# 2. 缺少模型推理精度测试
# 3. 缺少长时间运行稳定性测试

# 建议新增测试:
- test_csi_pipeline_end_to_end.py    # CSI 端到端流水线
- test_model_inference_accuracy.py   # 模型推理精度
- test_long_running_stability.py     # 72小时稳定性
- test_failover_recovery.py          # 故障转移
```

#### 6.3.4 监控增强

```python
# 建议新增指标:
- csi_processing_latency_histogram   # CSI 处理延迟分布
- pose_estimation_confidence_gauge   # 姿态估计置信度
- model_inference_duration_seconds   # 模型推理耗时
- hardware_connection_health         # 硬件连接健康度
- websocket_message_drop_rate        # WebSocket 丢包率
```

### 6.4 部署建议

```yaml
# 生产环境检查清单:
production:
  security:
    - JWT_SECRET 必须设置且长度 >= 32
    - enable_authentication: true
    - CORS origins 必须显式配置，禁止 "*"
    
  hardware:
    - mock_hardware: false
    - mock_pose_data: false
    - 路由器 SSH 凭据已配置
    - CSI 固件已刷入
    
  performance:
    - workers >= CPU 核心数
    - PostgreSQL 连接池配置
    - Redis 集群已部署
    - GPU 驱动和 CUDA 已安装
    
  reliability:
    - 健康检查端点配置
    - 日志聚合 (ELK/Loki)
    - 告警规则 (Prometheus AlertManager)
    - 备份策略已配置
```

---

## 7. 总结

`wifi_densepose` 模块作为系统的 Python 包入口，成功封装了复杂的底层服务编排，提供了简洁的 API。其核心依赖的 v1 实现具备完整的 CSI 数据处理流水线、神经网络姿态估计、实时 WebSocket 流等功能。

**关键发现**:
1. **生产就绪度**: 架构设计合理，但真实 CSI 采集和模型权重加载需要额外实现
2. **安全风险**: JWT 认证和 Mock 数据模式需要严格的环境隔离
3. **性能瓶颈**: 当前为单帧处理，批量化是主要优化方向
4. **测试覆盖**: 单元测试完善，但集成测试和 E2E 测试需要加强

**下一步行动建议**:
1. 完成 ESP32 UDP 二进制数据接收的端到端测试
2. 实现真实路由器 CSI 采集命令
3. 集成预训练 DensePose 模型权重
4. 部署生产环境监控和告警体系
