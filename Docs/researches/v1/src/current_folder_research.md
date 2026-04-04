# v1/src 目录深度研究文档

**研究范围**: v1/src 目录及其子目录下的所有 Python 源代码文件  
**研究目标**: WiFi-DensePose API 核心实现  
**文档生成时间**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

v1/src 是 WiFi-DensePose 系统的核心服务端实现，一个基于 WiFi 信道状态信息 (CSI) 的人体姿态估计与活动识别 API 服务。该系统通过分析 WiFi 信号的变化来推断环境中人员的位置、姿态和活动状态，无需摄像头或其他视觉传感器。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **CSI 数据采集** | 从 ESP32 设备或路由器采集 WiFi CSI 数据 |
| **信号处理** | 对原始 CSI 数据进行预处理、相位校正、特征提取 |
| **姿态估计** | 使用深度学习模型从 CSI 特征推断人体姿态 |
| **实时流处理** | 通过 WebSocket 提供实时姿态数据流 |
| **设备管理** | 管理路由器/传感器设备配置和状态 |
| **数据持久化** | 存储 CSI 数据、姿态检测结果和历史记录 |
| **系统监控** | 健康检查、性能指标、日志审计 |

### 1.3 部署场景

- **智能家居**: 无摄像头的人员监测和活动识别
- **医疗健康**: 老年人跌倒检测、睡眠质量监测
- **安防监控**: 入侵检测、区域 occupancy 监测
- **科研实验**: WiFi 感知算法研究和数据集构建

---

## 2. 功能点目的

### 2.1 功能模块总览

```
v1/src/
├── main.py              # 应用入口点
├── app.py               # FastAPI 应用工厂
├── cli.py               # 命令行接口
├── config.py            # 配置管理器
├── logger.py            # 日志系统
├── config/              # 配置模块
│   ├── settings.py      # Pydantic 设置
│   └── domains.py       # 领域配置
├── api/                 # API 层
│   ├── routers/         # REST API 路由
│   ├── websocket/       # WebSocket 处理
│   └── dependencies.py  # 依赖注入
├── core/                # 核心业务逻辑
│   ├── csi_processor.py     # CSI 处理器
│   ├── phase_sanitizer.py   # 相位校正
│   └── router_interface.py  # 路由器接口
├── hardware/            # 硬件接口
│   ├── csi_extractor.py     # CSI 提取器
│   └── router_interface.py  # 路由器 SSH 接口
├── models/              # 神经网络模型
│   ├── densepose_head.py        # DensePose 头部
│   └── modality_translation.py  # 模态转换网络
├── sensing/             # 感知层
│   ├── rssi_collector.py    # RSSI 采集器
│   ├── feature_extractor.py # 特征提取
│   ├── classifier.py        # 分类器
│   ├── backend.py           # 感知后端
│   └── ws_server.py         # WebSocket 服务器
├── services/            # 服务层
│   ├── orchestrator.py      # 服务编排器
│   ├── pose_service.py      # 姿态服务
│   ├── hardware_service.py  # 硬件服务
│   ├── stream_service.py    # 流服务
│   ├── health_check.py      # 健康检查
│   └── metrics.py           # 指标收集
├── database/            # 数据库层
│   ├── connection.py    # 连接管理
│   └── models.py        # SQLAlchemy 模型
├── commands/            # CLI 命令
│   ├── start.py         # 启动命令
│   ├── stop.py          # 停止命令
│   └── status.py        # 状态命令
└── tasks/               # 后台任务
    ├── cleanup.py       # 数据清理
    ├── monitoring.py    # 监控任务
    └── backup.py        # 备份任务
```

### 2.2 核心功能详解

#### 2.2.1 CSI 数据处理流程

```
[ESP32/Router] --UDP/SSH--> [CSI Extractor] --> [Phase Sanitizer] --> [CSI Processor]
                                                                   |
                                                                   v
[DensePose Head] <--[Modality Translation]-- [Feature Extraction] <--
      |
      v
[Pose Estimation Result]
```

**关键处理步骤**:
1. **数据采集**: 通过 UDP 接收 ESP32 二进制 CSI 帧或 SSH 连接路由器
2. **数据解析**: 解析 ESP32 二进制格式 (ADR-018) 或文本格式
3. **相位校正**: 解卷绕、异常值移除、平滑、噪声过滤
4. **特征提取**: 幅度统计、相位差分、相关矩阵、多普勒频移
5. **人体检测**: 基于运动模式和置信度阈值检测人员存在
6. **模态转换**: 将 CSI 特征映射到视觉特征空间
7. **姿态估计**: DensePose 头部网络输出身体部位分割和 UV 坐标

#### 2.2.2 实时流处理

**WebSocket 流架构**:
- **ConnectionManager**: 管理客户端连接、订阅过滤、消息广播
- **PoseStreamHandler**: 30 FPS 姿态数据流循环
- **StreamService**: 数据缓冲、心跳维护、连接管理

**数据流**:
```
[CSI Hardware] --> [PoseService] --> [PoseStreamHandler] --> [ConnectionManager] --> [WebSocket Clients]
```

#### 2.2.3 多平台 RSSI 采集

| 平台 | 实现类 | 数据来源 |
|------|--------|----------|
| Linux | `LinuxWifiCollector` | `/proc/net/wireless`, `iw` |
| Windows | `WindowsWifiCollector` | `netsh wlan show interfaces` |
| macOS | `MacosWifiCollector` | Swift CoreWLAN 工具 |
| 模拟 | `SimulatedCollector` | 确定性合成信号 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 数据 (CSIData)

```python
@dataclass
class CSIData:
    timestamp: datetime      # 纳秒级时间戳
    amplitude: np.ndarray    # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray        # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float         # 载波频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量 (典型值: 56/114/242)
    num_antennas: int        # 天线数量 (典型值: 3)
    snr: float              # 信噪比 (dB)
    metadata: Dict[str, Any] # 元数据
```

#### 3.1.2 提取特征 (CSIFeatures)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray       # 幅度均值
    amplitude_variance: np.ndarray   # 幅度方差
    phase_difference: np.ndarray     # 相位差分
    correlation_matrix: np.ndarray   # 天线间相关矩阵
    doppler_shift: np.ndarray        # 多普勒频移谱
    power_spectral_density: np.ndarray  # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.1.3 人体检测结果

```python
@dataclass
class HumanDetectionResult:
    human_detected: bool     # 是否检测到人体
    confidence: float        # 置信度 (0-1)
    motion_score: float      # 运动得分
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

#### 3.1.4 RSSI 样本 (WifiSample)

```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float      # UNIX 时间戳
    rssi_dbm: float       # 接收信号强度 (dBm)
    noise_dbm: float      # 噪声 floor (dBm)
    link_quality: float   # 链路质量 (0-1)
    tx_bytes: int         # 累计发送字节
    rx_bytes: int         # 累计接收字节
    retry_count: int      # 重试计数
    interface: str        # 接口名称
```

### 3.2 关键流程实现

#### 3.2.1 ESP32 二进制帧解析 (ADR-018)

```python
# ESP32BinaryParser 解析格式
HEADER_FMT = '<IBBHIIBB2x'  # magic, node_id, n_ant, n_sc, freq, seq, rssi, noise
MAGIC = 0xC5110001

# 帧结构:
# Offset  Size  Field
# 0       4     Magic: 0xC5110001 (LE)
# 4       1     Node ID
# 5       1     Number of antennas
# 6       2     Number of subcarriers (LE u16)
# 8       4     Frequency MHz (LE u32)
# 12      4     Sequence number (LE u32)
# 16      1     RSSI (i8)
# 17      1     Noise floor (i8)
# 18      2     Reserved
# 20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes, signed i8)
```

#### 3.2.2 相位校正流程

```python
class PhaseSanitizer:
    def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
        # 1. 解卷绕相位 (unwrap)
        unwrapped = self.unwrap_phase(phase_data)
        
        # 2. 移除异常值 (Z-score 方法)
        cleaned = self.remove_outliers(unwrapped)
        
        # 3. 平滑处理 (移动平均)
        smoothed = self.smooth_phase(cleaned)
        
        # 4. 噪声过滤 (Butterworth 低通滤波)
        filtered = self.filter_noise(smoothed)
        
        return filtered
```

#### 3.2.3 多普勒特征提取 (优化实现)

```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    n_doppler_bins = 64
    
    # 使用缓存的相位值实现 O(1) 访问
    if len(self._phase_cache) >= 2:
        # 仅使用最近 doppler_window 帧 (默认 64)
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 计算时间相位差分
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 计算多普勒谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        doppler_shift = doppler_spectrum / np.max(doppler_spectrum)
    else:
        doppler_shift = np.zeros(n_doppler_bins)
    
    return doppler_shift, psd
```

#### 3.2.4 模态转换网络

```python
class ModalityTranslationNetwork(nn.Module):
    """将 CSI 数据转换到视觉特征空间"""
    
    def __init__(self, config):
        # Encoder: CSI -> Feature space
        self.encoder = self._build_encoder()
        
        # Decoder: Feature space -> Visual-like features
        self.decoder = self._build_decoder()
        
        # Optional: Multi-head attention
        if self.use_attention:
            self.attention = nn.MultiheadAttention(...)
    
    def forward(self, x):
        encoded = self.encode(x)
        decoded = self.decode(encoded)
        return decoded
```

### 3.3 协议与接口

#### 3.3.1 REST API 端点

| 端点 | 方法 | 功能 |
|------|------|------|
| `/api/v1/pose/current` | GET | 获取当前姿态估计 |
| `/api/v1/pose/analyze` | POST | 触发姿态分析 |
| `/api/v1/pose/zones/{id}/occupancy` | GET | 区域 occupancy |
| `/api/v1/pose/zones/summary` | GET | 所有区域汇总 |
| `/api/v1/pose/historical` | POST | 历史数据查询 |
| `/api/v1/pose/calibrate` | POST | 系统校准 |
| `/api/v1/stream/status` | GET | 流状态 |
| `/api/v1/stream/start` | POST | 启动流 |
| `/api/v1/stream/stop` | POST | 停止流 |
| `/health/health` | GET | 健康检查 |
| `/health/ready` | GET | 就绪检查 |
| `/health/live` | GET | 存活检查 |

#### 3.3.2 WebSocket 协议

**连接建立**:
```
ws://host:port/api/v1/stream/pose?zone_ids=zone1,zone2&min_confidence=0.5&max_fps=30
```

**消息格式**:
```json
// 客户端 -> 服务器
{
  "type": "ping" | "update_config" | "get_status",
  "config": { ... }
}

// 服务器 -> 客户端
{
  "type": "pose_data" | "pong" | "error",
  "timestamp": "2024-01-01T00:00:00Z",
  "zone_id": "zone1",
  "data": {
    "pose": { "persons": [...], "count": 1 },
    "confidence": 0.85,
    "activity": "standing"
  }
}
```

#### 3.3.3 UDP CSI 数据接收

```python
async def _read_udp_data(self) -> bytes:
    """从聚合器接收 UDP 数据包"""
    host = self.config.get('aggregator_host', '0.0.0.0')
    port = self.config.get('aggregator_port', 5005)
    
    # 创建 UDP 端点
    transport, protocol = await loop.create_datagram_endpoint(
        lambda: _UdpProtocol(self._udp_future),
        local_addr=(host, port),
    )
    
    # 等待数据包
    data = await asyncio.wait_for(self._udp_future, timeout=self.timeout)
    return data
```

---

## 4. 关键代码路径与文件引用

### 4.1 数据流关键路径

```
[硬件数据采集]
  v1/src/hardware/csi_extractor.py:CSIExtractor.extract_csi()
  v1/src/hardware/csi_extractor.py:ESP32BinaryParser.parse()
  
[信号预处理]
  v1/src/core/phase_sanitizer.py:PhaseSanitizer.sanitize_phase()
  v1/src/core/csi_processor.py:CSIProcessor.preprocess_csi_data()
  
[特征提取]
  v1/src/core/csi_processor.py:CSIProcessor.extract_features()
  v1/src/core/csi_processor.py:CSIProcessor._extract_doppler_features()
  
[姿态估计]
  v1/src/services/pose_service.py:PoseService._estimate_poses()
  v1/src/models/modality_translation.py:ModalityTranslationNetwork.forward()
  v1/src/models/densepose_head.py:DensePoseHead.forward()
  
[实时流]
  v1/src/api/websocket/pose_stream.py:PoseStreamHandler._stream_loop()
  v1/src/api/websocket/connection_manager.py:ConnectionManager.broadcast()
```

### 4.2 服务生命周期关键路径

```
[应用启动]
  v1/src/main.py:main()
  v1/src/services/orchestrator.py:ServiceOrchestrator.initialize()
  v1/src/services/orchestrator.py:ServiceOrchestrator.start()
  
[服务编排]
  v1/src/services/orchestrator.py:ServiceOrchestrator._initialize_application_services()
  v1/src/services/orchestrator.py:ServiceOrchestrator._start_background_tasks()
  
[后台任务]
  v1/src/tasks/cleanup.py:run_periodic_cleanup()
  v1/src/tasks/monitoring.py:run_periodic_monitoring()
  v1/src/tasks/backup.py:run_periodic_backup()
```

### 4.3 数据库操作关键路径

```
[连接管理]
  v1/src/database/connection.py:DatabaseManager.initialize()
  v1/src/database/connection.py:DatabaseManager._initialize_postgresql()
  v1/src/database/connection.py:DatabaseManager._initialize_sqlite_fallback()
  
[模型定义]
  v1/src/database/models.py:Device
  v1/src/database/models.py:Session
  v1/src/database/models.py:CSIData
  v1/src/database/models.py:PoseDetection
  v1/src/database/models.py:SystemMetric
  v1/src/database/models.py:AuditLog
```

### 4.4 配置管理关键路径

```
[设置加载]
  v1/src/config/settings.py:get_settings()
  v1/src/config/settings.py:Settings.get_database_url()
  v1/src/config/settings.py:Settings.get_redis_url()
  
[领域配置]
  v1/src/config/domains.py:get_domain_config()
  v1/src/config/domains.py:DomainConfig._load_defaults()
  
[配置管理器]
  v1/src/config.py:ConfigManager
  v1/src/config.py:get_config_manager()
```

---

## 5. 依赖与外部交互

### 5.1 核心依赖

| 依赖 | 版本要求 | 用途 |
|------|----------|------|
| fastapi | ^0.100+ | Web 框架 |
| uvicorn | ^0.23+ | ASGI 服务器 |
| sqlalchemy | ^2.0+ | ORM |
| asyncpg | ^0.28+ | PostgreSQL 异步驱动 |
| aiosqlite | ^0.19+ | SQLite 异步驱动 |
| redis | ^5.0+ | Redis 客户端 |
| pydantic | ^2.0+ | 数据验证 |
| pydantic-settings | ^2.0+ | 配置管理 |
| torch | ^2.0+ | 深度学习框架 |
| numpy | ^1.24+ | 数值计算 |
| scipy | ^1.11+ | 信号处理 |
| psutil | ^5.9+ | 系统监控 |
| asyncssh | ^2.14+ | SSH 连接 |
| click | ^8.1+ | CLI 框架 |

### 5.2 外部系统交互

```
+-------------------+        +-------------------+
|   WiFi-DensePose  |        |   ESP32 Nodes     |
|   API Server      |<------>|   (UDP Port 5005) |
+-------------------+        +-------------------+
         |
         | SSH
         v
+-------------------+
|   WiFi Routers    |
|   (Atheros/Nexmon)|
+-------------------+
         |
         | SQL/TCP
         v
+-------------------+        +-------------------+
|   PostgreSQL      |        |   Redis           |
|   (Primary DB)    |        |   (Cache/Rate)    |
+-------------------+        +-------------------+
         |
         | (Fallback)
         v
+-------------------+
|   SQLite          |
|   (Local File)    |
+-------------------+
```

### 5.3 硬件兼容性

| 硬件类型 | 支持状态 | 实现文件 |
|----------|----------|----------|
| ESP32 (二进制) | ✅ 完整支持 | v1/src/hardware/csi_extractor.py:ESP32BinaryParser |
| ESP32 (文本) | ✅ 支持 | v1/src/hardware/csi_extractor.py:ESP32CSIParser |
| Atheros 路由器 | ⚠️ 部分支持 | v1/src/hardware/csi_extractor.py:RouterCSIParser |
| Nexmon (Raspberry Pi) | ❌ 未实现 | - |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 硬件依赖风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| Atheros CSI 解析未实现 | 无法从路由器获取 CSI | 使用 ESP32 设备作为数据源 |
| 需要特定固件 | 普通路由器不输出 CSI | 提供 ESP32 固件和刷写指南 |
| 信号干扰 | 多径效应影响精度 | 多天线融合、环境校准 |

#### 6.1.2 性能风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 实时处理延迟 | 30 FPS 目标可能无法达成 | 异步处理、批处理、GPU 加速 |
| 数据库写入瓶颈 | 高频 CSI 数据写入压力大 | 批量写入、数据分区、保留策略 |
| 内存泄漏 | 长期运行可能导致 OOM | 定期清理、内存监控、资源限制 |

#### 6.1.3 安全风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| JWT 认证未配置 | API 处于开放状态 | 强制配置 JWT_SECRET |
| SSH 密码明文存储 | 路由器凭据泄露风险 | 使用密钥认证、环境变量注入 |
| 数据库注入 | SQL 注入风险 | 使用 ORM、参数化查询 |

### 6.2 边界条件

#### 6.2.1 数据边界

```python
# CSI 数据限制
MAX_SUBCARRIERS = 242          # 80 MHz 带宽
MAX_ANTENNAS = 4               # 4x4 MIMO
MAX_HISTORY_SIZE = 500         # 历史缓存

# 姿态估计限制
MAX_PERSONS = 10               # 单帧最大检测人数
POSE_CONFIDENCE_THRESHOLD = 0.5  # 最小置信度

# 流处理限制
MAX_FPS = 60                   # 最大帧率
MAX_WEBSOCKET_CONNECTIONS = 100  # 最大并发连接
STREAM_BUFFER_SIZE = 100       # 流缓冲区大小
```

#### 6.2.2 环境边界

- **操作系统**: Linux (推荐)、Windows (部分功能)、macOS (部分功能)
- **Python 版本**: 3.9+
- **数据库**: PostgreSQL 13+ (推荐)、SQLite 3.35+ (降级)
- **Redis**: 6.0+ (可选)
- **GPU**: CUDA 11.8+ (推荐用于推理加速)

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现 Atheros CSI 解析器**
   - 文件: v1/src/hardware/csi_extractor.py
   - 参考: Atheros CSI Tool 二进制格式规范
   - 优先级: P0

2. **完善 JWT 认证实现**
   - 文件: v1/src/api/dependencies.py:get_current_user()
   - 当前仅返回错误，需要完整 JWT 验证逻辑
   - 优先级: P0

3. **添加模型权重加载**
   - 文件: v1/src/services/pose_service.py:_initialize_models()
   - 当前 DensePose 模型未加载预训练权重
   - 优先级: P1

#### 6.3.2 中优先级

4. **优化数据库写入性能**
   - 实现 CSI 数据批量写入
   - 添加数据分区策略
   - 优先级: P1

5. **增强错误恢复机制**
   - 硬件断线重连
   - 数据库连接池自动恢复
   - 优先级: P2

6. **添加单元测试覆盖**
   - 当前测试文件存在但覆盖率不足
   - 优先测试核心处理流程
   - 优先级: P2

#### 6.3.3 低优先级

7. **支持更多硬件平台**
   - Nexmon (Raspberry Pi)
   - Intel 5300 NIC
   - 优先级: P3

8. **模型量化优化**
   - INT8 量化减少推理延迟
   - ONNX Runtime 支持
   - 优先级: P3

9. **Web UI 管理界面**
   - 设备配置可视化
   - 实时数据可视化
   - 优先级: P3

### 6.4 技术债务

| 位置 | 问题 | 建议修复 |
|------|------|----------|
| v1/src/services/pose_service.py:277 | `_parse_pose_outputs` 假设输出格式 | 添加格式验证和文档 |
| v1/src/core/router_interface.py:201 | `_parse_csi_response` 始终抛出异常 | 实现真实解析逻辑或移除 |
| v1/src/hardware/router_interface.py | 大量未实现方法 | 添加 NotImplementedError 或实现 |
| v1/src/config/settings.py | 部分设置缺少验证器 | 添加 field_validator |

---

## 7. 附录

### 7.1 文件统计

| 类别 | 文件数 | 代码行数 (估算) |
|------|--------|-----------------|
| API 层 | 8 | ~2,500 |
| 核心业务 | 6 | ~2,200 |
| 硬件接口 | 4 | ~1,400 |
| 神经网络 | 2 | ~600 |
| 感知层 | 5 | ~1,900 |
| 服务层 | 6 | ~2,800 |
| 数据库 | 4 | ~1,800 |
| 命令/任务 | 6 | ~2,400 |
| **总计** | **41** | **~15,600** |

### 7.2 关键配置项

```python
# 必须配置
SECRET_KEY = "your-secret-key"  # JWT 密钥
DATABASE_URL = "postgresql://..."  # 数据库连接

# 推荐配置
REDIS_URL = "redis://localhost:6379/0"
POSE_MODEL_PATH = "./models/densepose.pkl"

# 硬件配置
WIFI_INTERFACE = "wlan0"
CSI_BUFFER_SIZE = 1000
HARDWARE_POLLING_INTERVAL = 0.1

# 性能配置
POSE_PROCESSING_BATCH_SIZE = 32
STREAM_FPS = 30
WEBSOCKET_PING_INTERVAL = 60
```

### 7.3 调试建议

1. **启用详细日志**:
   ```python
   LOG_LEVEL = "DEBUG"
   DB_ECHO = True
   ```

2. **使用模拟数据**:
   ```python
   MOCK_HARDWARE = True
   MOCK_POSE_DATA = True
   ```

3. **数据库降级模式**:
   ```python
   ENABLE_DATABASE_FAILSAFE = True
   SQLITE_FALLBACK_PATH = "./data/fallback.db"
   ```

---

*文档结束*
