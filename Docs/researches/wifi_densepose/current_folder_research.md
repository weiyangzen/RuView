# WiFi-DensePose 模块深度研究报告

> **研究范围**: `wifi_densepose/` 目录及其相关实现代码、固件、配置、测试
> **研究时间**: 2026-04-05
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`wifi_densepose` 是 RuView 项目的顶层 Python 包入口，作为 **WiFi 感知系统的 facade 层**，提供简化的 API 接口供外部调用。该模块实现了从 WiFi 信道状态信息（CSI）到人体姿态估计（Pose Estimation）的完整pipeline。

### 1.2 核心职责

| 职责层级 | 功能描述 |
|---------|---------|
| **Facade 接口** | 提供 `WiFiDensePose` 类作为统一入口，封装底层复杂性 |
| **服务编排** | 协调 CSI 采集、特征提取、姿态估计、流式传输等服务 |
| **硬件抽象** | 支持 ESP32-S3 CSI 节点、路由器 CSI、RSSI 采集等多种硬件 |
| **模型推理** | 集成 DensePose 头部网络进行人体姿态估计 |
| **实时流式** | WebSocket 实时推送姿态数据 |

### 1.3 应用场景

- **存在检测**: 通过 CSI 变化检测房间内是否有人
- **姿态估计**: 17个 COCO 关键点的人体姿态估计
- **活动识别**: 检测行走、站立、坐下、躺卧等活动
- **生命体征**: 呼吸频率（0.1-0.5 Hz）和心率（0.8-2.0 Hz）监测
- **穿墙感知**: 利用 WiFi 信号穿透墙壁的能力进行非视距感知

---

## 2. 功能点目的

### 2.1 主要功能模块

```
wifi_densepose/
└── __init__.py              # Facade 入口，WiFiDensePose 类

v1/                          # 核心实现
├── src/
│   ├── core/                # 核心处理模块
│   │   ├── csi_processor.py      # CSI 数据处理器
│   │   └── phase_sanitizer.py    # 相位数据清洗
│   ├── hardware/            # 硬件接口
│   │   └── csi_extractor.py      # CSI 数据提取器
│   ├── models/              # 神经网络模型
│   │   ├── densepose_head.py     # DensePose 头部网络
│   │   └── modality_translation.py # 模态转换网络
│   ├── sensing/             # 感知后端
│   │   ├── backend.py            # 感知后端接口
│   │   ├── classifier.py         # 存在/运动分类器
│   │   ├── feature_extractor.py  # 特征提取器
│   │   └── rssi_collector.py     # RSSI 数据采集器
│   ├── services/            # 服务层
│   │   ├── orchestrator.py       # 服务编排器
│   │   ├── pose_service.py       # 姿态估计服务
│   │   └── hardware_service.py   # 硬件服务
│   └── api/                 # API 层
│       ├── main.py               # FastAPI 应用
│       ├── routers/              # REST API 路由
│       └── websocket/            # WebSocket 处理器

firmware/                    # ESP32 固件
└── esp32-csi-node/          # ESP32-S3 CSI 采集节点固件
```

### 2.2 功能点详细说明

#### 2.2.1 CSI 数据采集与处理

**目的**: 从 WiFi 硬件获取原始 CSI 数据并进行预处理

**关键功能**:
- 支持 ESP32-S3 二进制帧格式（ADR-018）
- 支持多通道跳频扫描（ADR-029）
- 相位解缠绕和异常值去除
- 多普勒频移特征提取

#### 2.2.2 姿态估计

**目的**: 从 CSI 特征推断人体姿态

**关键功能**:
- 17个 COCO 关键点检测（鼻子、眼睛、耳朵、肩膀、手肘、手腕、髋、膝、踝）
- 模态转换：CSI 域 → 视觉特征域
- DensePose 身体部位分割和 UV 坐标回归

#### 2.2.3 存在与运动检测

**目的**: 检测人员存在性和活动状态

**关键功能**:
- RSSI 方差阈值检测存在性
- 运动频带能量（0.5-3.0 Hz）检测活动
- 呼吸频带能量（0.1-0.5 Hz）检测生命体征

---

## 3. 具体技术实现

### 3.1 关键数据流

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  ESP32-S3 节点   │────▶│  UDP 5005 端口   │────▶│  CSI 提取器      │
│  (CSI 采集)      │     │  (数据汇聚)      │     │  (csi_extractor)│
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                              ┌──────────────────────────┼──────────────────────────┐
                              │                          │                          │
                              ▼                          ▼                          ▼
                    ┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
                    │  CSI 处理器      │        │  相位清洗器      │        │  特征提取器      │
                    │ (csi_processor) │        │(phase_sanitizer)│        │(feature_extract)│
                    └────────┬────────┘        └─────────────────┘        └─────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  模态转换网络    │
                    │(modality_trans) │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ DensePose 头部  │
                    │(densepose_head) │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  姿态估计结果    │
                    │  (17 关键点)     │
                    └─────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 CSIData (CSI 数据对象)

```python
@dataclass
class CSIData:
    timestamp: datetime       # 时间戳
    amplitude: np.ndarray     # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray         # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float          # 载波频率 (Hz)
    bandwidth: float          # 带宽 (Hz)
    num_subcarriers: int      # 子载波数量
    num_antennas: int         # 天线数量
    snr: float                # 信噪比
    metadata: Dict[str, Any]  # 元数据
```

#### 3.2.2 ESP32 二进制帧格式 (ADR-018)

```c
// 帧头结构 (20 bytes)
struct CSIFrameHeader {
    uint32_t magic;           // 0xC5110001 (LE)
    uint8_t  node_id;         // 节点 ID
    uint8_t  n_antennas;      // 天线数量
    uint16_t n_subcarriers;   // 子载波数量 (LE)
    uint32_t freq_mhz;        // 频率 MHz (LE)
    uint32_t sequence;        // 序列号 (LE)
    int8_t   rssi;            // RSSI (dBm)
    int8_t   noise_floor;     // 噪声底 (dBm)
    uint8_t  reserved[2];     // 保留
};
// I/Q 数据: n_antennas * n_subcarriers * 2 bytes (signed i8)
```

#### 3.2.3 RssiFeatures (RSSI 特征)

```python
@dataclass
class RssiFeatures:
    # 时域特征
    mean: float               # 均值
    variance: float           # 方差
    std: float                # 标准差
    skewness: float           # 偏度
    kurtosis: float           # 峰度
    range: float              # 范围
    iqr: float                # 四分位距
    
    # 频域特征
    dominant_freq_hz: float   # 主导频率
    breathing_band_power: float  # 呼吸频带能量 (0.1-0.5 Hz)
    motion_band_power: float     # 运动频带能量 (0.5-3.0 Hz)
    total_spectral_power: float  # 总频谱能量
    
    # 变点检测
    change_points: List[int]  # CUSUM 变点索引
    n_change_points: int      # 变点数量
```

### 3.3 关键算法实现

#### 3.3.1 相位清洗流程 (PhaseSanitizer)

```python
def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
    # 1. 相位解缠绕 (unwrap)
    unwrapped = self.unwrap_phase(phase_data)
    
    # 2. 异常值检测与插值 (Z-score > threshold)
    cleaned = self.remove_outliers(unwrapped)
    
    # 3. 移动平均平滑
    smoothed = self.smooth_phase(cleaned)
    
    # 4. 低通滤波 (Butterworth)
    filtered = self.filter_noise(smoothed)
    
    return filtered
```

#### 3.3.2 多普勒特征提取

```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    # 使用缓存的相位历史 (O(1) 访问)
    phase_matrix = np.array(self._phase_cache[-window:])
    
    # 时间相位差分
    phase_diffs = np.diff(phase_matrix, axis=0)
    mean_phase_diff = np.mean(phase_diffs, axis=1)
    
    # FFT 获取多普勒频谱
    doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=64)) ** 2
    
    return doppler_spectrum, psd
```

#### 3.3.3 存在/运动分类规则

```python
def classify(self, features: RssiFeatures) -> SensingResult:
    variance = features.variance
    motion_energy = features.motion_band_power
    
    # 存在性判断
    presence = variance >= presence_variance_threshold  # 默认 0.5
    
    # 运动级别判断
    if not presence:
        level = MotionLevel.ABSENT
    elif motion_energy >= motion_energy_threshold:  # 默认 0.1
        level = MotionLevel.ACTIVE
    else:
        level = MotionLevel.PRESENT_STILL
    
    # 置信度计算 (加权组合)
    confidence = 0.6 * base + 0.2 * spectral + 0.2 * agreement
```

### 3.4 通信协议

#### 3.4.1 ESP32 → 服务器 UDP 协议

- **端口**: 5005 (默认)
- **格式**: ADR-018 二进制帧
- **速率限制**: 最小发送间隔 20ms (50Hz 最大)
- **通道跳频**: 支持 1/6/11/36/40/44 等多通道扫描

#### 3.4.2 WebSocket 流式协议

```json
{
  "type": "pose_data",
  "timestamp": "2026-04-05T05:43:55.945368",
  "zone_id": "zone_1",
  "data": {
    "pose": {
      "persons": [...],
      "count": 1
    },
    "confidence": 0.85,
    "activity": "standing"
  },
  "metadata": {
    "frame_id": "frame_1234567890",
    "processing_time_ms": 12.5
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口与 Facade

| 文件 | 职责 |
|------|------|
| `wifi_densepose/__init__.py` | 顶层 Facade，`WiFiDensePose` 类定义 |

### 4.2 核心处理

| 文件 | 职责 | 关键类/函数 |
|------|------|------------|
| `v1/src/core/csi_processor.py` | CSI 数据处理 | `CSIProcessor.process_csi_data()` |
| `v1/src/core/phase_sanitizer.py` | 相位数据清洗 | `PhaseSanitizer.sanitize_phase()` |
| `v1/src/hardware/csi_extractor.py` | CSI 数据提取 | `CSIExtractor.extract_csi()`, `ESP32BinaryParser` |

### 4.3 神经网络模型

| 文件 | 职责 | 关键类 |
|------|------|--------|
| `v1/src/models/densepose_head.py` | DensePose 头部网络 | `DensePoseHead` |
| `v1/src/models/modality_translation.py` | CSI → 视觉模态转换 | `ModalityTranslationNetwork` |

### 4.4 感知后端

| 文件 | 职责 | 关键类 |
|------|------|--------|
| `v1/src/sensing/backend.py` | 感知后端接口 | `CommodityBackend`, `Capability` |
| `v1/src/sensing/classifier.py` | 存在/运动分类 | `PresenceClassifier`, `MotionLevel` |
| `v1/src/sensing/feature_extractor.py` | 特征提取 | `RssiFeatureExtractor` |
| `v1/src/sensing/rssi_collector.py` | RSSI 采集 | `LinuxWifiCollector`, `WindowsWifiCollector`, `SimulatedCollector` |

### 4.5 服务层

| 文件 | 职责 | 关键类 |
|------|------|--------|
| `v1/src/services/orchestrator.py` | 服务编排 | `ServiceOrchestrator` |
| `v1/src/services/pose_service.py` | 姿态估计服务 | `PoseService` |
| `v1/src/services/hardware_service.py` | 硬件服务 | `HardwareService` |

### 4.6 API 层

| 文件 | 职责 | 关键类/函数 |
|------|------|------------|
| `v1/src/api/main.py` | FastAPI 应用 | `app`, `lifespan` |
| `v1/src/api/dependencies.py` | 依赖注入 | `get_pose_service()`, `get_hardware_service()` |
| `v1/src/api/routers/pose.py` | 姿态 API 路由 | `get_current_pose_estimation()`, `analyze_pose_data()` |
| `v1/src/api/websocket/pose_stream.py` | WebSocket 流 | `PoseStreamHandler` |

### 4.7 固件

| 文件 | 职责 | 关键函数 |
|------|------|---------|
| `firmware/esp32-csi-node/main/csi_collector.c` | CSI 采集 | `csi_collector_init()`, `wifi_csi_callback()` |
| `firmware/esp32-csi-node/main/stream_sender.c` | UDP 发送 | `stream_sender_send()` |
| `firmware/esp32-csi-node/main/csi_collector.h` | 帧格式定义 | `CSI_MAGIC`, `CSI_HEADER_SIZE` |

### 4.8 配置

| 文件 | 职责 | 关键类 |
|------|------|--------|
| `v1/src/config/settings.py` | 应用配置 | `Settings` (Pydantic) |
| `v1/src/config/domains.py` | 域配置 | `DomainConfig` |

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

```python
# 核心依赖 (requirements.txt)
numpy>=1.24.0          # 数值计算
scipy>=1.10.0          # 信号处理 (FFT, 滤波器)
torch>=2.0.0           # 深度学习框架
fastapi>=0.100.0       # Web API 框架
pydantic>=2.0.0        # 数据验证
pydantic-settings      # 配置管理
```

### 5.2 硬件依赖

| 硬件类型 | 支持情况 | 说明 |
|---------|---------|------|
| ESP32-S3 | ✅ 完整支持 | CSI 采集节点，$9/个 |
| ESP32-C3 | ❌ 不支持 | 单核，CSI DSP 能力不足 |
| 原始 ESP32 | ❌ 不支持 | 单核，CSI DSP 能力不足 |
| Intel 5300 | ⚠️ 部分支持 | 需要实现 Atheros CSI 解析 |
| Atheros AR9580 | ⚠️ 部分支持 | 需要实现 Atheros CSI 解析 |
| 通用 WiFi | ✅ RSSI 模式 | 仅支持存在/运动检测 |

### 5.3 外部服务交互

```
┌─────────────────────────────────────────────────────────────────┐
│                        WiFi-DensePose 系统                       │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   ESP32-S3   │  │   ESP32-S3   │  │   ESP32-S3   │  ...     │
│  │   (Node 1)   │  │   (Node 2)   │  │   (Node N)   │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                  │                  │                 │
│         └──────────────────┼──────────────────┘                 │
│                            │ UDP 5005                           │
│                            ▼                                    │
│                   ┌─────────────────┐                          │
│                   │  CSI 提取器      │                          │
│                   └────────┬────────┘                          │
└────────────────────────────┼────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  PostgreSQL   │   │    Redis      │   │   WebSocket   │
│  (数据持久化)  │   │  (缓存/限流)   │   │  (实时推送)   │
└───────────────┘   └───────────────┘   └───────────────┘
```

### 5.4 配置依赖

| 配置项 | 环境变量 | 默认值 | 说明 |
|-------|---------|-------|------|
| CSI 目标 IP | `CSI_TARGET_IP` | - | ESP32 发送目标地址 |
| CSI 目标端口 | `CSI_TARGET_PORT` | 5005 | UDP 接收端口 |
| WiFi 接口 | `WIFI_INTERFACE` | wlan0 | Linux WiFi 接口 |
| 数据库 URL | `DATABASE_URL` | SQLite | 数据持久化 |
| Redis URL | `REDIS_URL` | - | 缓存和限流 |
| 密钥 | `SECRET_KEY` | - | JWT 签名密钥 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 硬件兼容性风险

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| ESP32-C3/原始 ESP32 不支持 | 用户可能误用不兼容硬件 | 固件编译时检查 `CONFIG_ESP_WIFI_CSI_ENABLED`，运行时检测芯片型号 |
| Atheros CSI 格式未实现 | 无法使用研究级网卡 | 文档明确说明，提供 ESP32 推荐方案 |
| CSI 数据不完整 | 解析失败 | `ESP32CSIParser` 中检查数据长度，抛出 `CSIExtractionError` |

#### 6.1.2 运行时风险

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| lwIP ENOMEM 崩溃 | UDP 发送过快导致内存耗尽 | `stream_sender.c` 实现 100ms 退避机制 |
| 相位跳变异常 | 相位解缠绕失败 | `PhaseSanitizer` 多方法解缠绕 + 异常值检测 |
| 模型推理失败 | 姿态估计服务不可用 | `PoseService` 降级到 mock 模式（需显式启用） |

#### 6.1.3 安全风险

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| JWT 未配置 | 开发环境认证绕过 | 开发模式强制拒绝未配置 JWT 的请求 |
| CORS 过于宽松 | 跨域攻击 | 生产环境限制 `allowed_hosts` 和 `cors_origins` |
| 敏感信息泄露 | 配置泄露 | `/dev/config` 端点敏感字段脱敏 |

### 6.2 边界条件

#### 6.2.1 数据边界

```python
# CSI 数据验证约束 (csi_extractor.py)
if csi_data.snr < -50 or csi_data.snr > 50:
    raise CSIValidationError("Invalid SNR value")

# 采样率约束
if config['sampling_rate'] <= 0:
    raise ValueError("sampling_rate must be positive")

# 窗口大小约束
if config['window_size'] <= 0:
    raise ValueError("window_size must be positive")
```

#### 6.2.2 性能边界

| 指标 | 边界值 | 说明 |
|------|-------|------|
| 最大 CSI 帧率 | 50 Hz | UDP 发送速率限制 (20ms 间隔) |
| 最大子载波数 | 242 (80MHz) / 484 (160MHz) | 由 WiFi 带宽决定 |
| 推理延迟 | 0.008 ms/embedding | Apple M4 Pro 基准 |
| 并发 WebSocket | 配置决定 | `domain_config.streaming.max_connections` |
| 历史数据查询 | 7 天 | API 限制最大查询范围 |

#### 6.2.3 功能边界

- **mock_pose_data=False 时**: 必须提供真实 CSI 数据，否则抛出 `NotImplementedError`
- **mock_hardware=False 时**: 必须配置真实硬件，否则服务启动失败
- **通道跳频**: 仅支持 ESP32-S3，需显式配置跳频表

### 6.3 改进建议

#### 6.3.1 架构改进

1. **CSI 数据持久化**
   - 当前: 仅内存缓冲 (`max_recent_samples=1000`)
   - 建议: 实现时序数据库 (InfluxDB/TimescaleDB) 持久化

2. **模型服务化**
   - 当前: 模型加载在 `PoseService` 中，耦合度高
   - 建议: 独立模型推理服务，支持 gRPC/HTTP 调用

3. **多节点融合**
   - 当前: 单节点 CSI 处理
   - 建议: 多 ESP32 节点数据融合，提升定位精度

#### 6.3.2 性能优化

1. **CSI 处理流水线**
   - 当前: 同步处理
   - 建议: 使用 `asyncio.Queue` 实现生产者-消费者异步流水线

2. **特征缓存**
   - 当前: 相位缓存 (`_phase_cache`)
   - 建议: LRU 缓存高频特征，减少重复计算

3. **批处理推理**
   - 当前: 单帧处理
   - 建议: 累积多帧 CSI 数据批量推理

#### 6.3.3 可靠性增强

1. **断线重连**
   - 当前: 基础重试机制 (`retry_attempts=3`)
   - 建议: 指数退避 + 无限重连 + 健康检查

2. **数据校验**
   - 当前: 基础 SNR/幅度校验
   - 建议: 异常检测模型，自动标记低质量 CSI 数据

3. **降级策略**
   - 当前: 失败时返回空结果
   - 建议: 分级降级 (CSI → RSSI → 最后已知状态)

#### 6.3.4 可观测性

1. **指标采集**
   - 当前: 基础统计 (`total_processed`, `processing_errors`)
   - 建议: Prometheus 指标导出，Grafana 仪表盘

2. **分布式追踪**
   - 当前: 基础日志
   - 建议: OpenTelemetry 集成，追踪 CSI 数据全链路

3. **性能分析**
   - 当前: 平均处理时间统计
   - 建议: P50/P95/P99 延迟分位数，热力图可视化

---

## 7. 附录

### 7.1 术语表

| 术语 | 说明 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| RSSI | Received Signal Strength Indicator，接收信号强度指示 |
| DensePose | 密集人体姿态估计，输出身体部位分割和 UV 坐标 |
| COCO | Common Objects in Context，17 关键点人体姿态格式 |
| ADR | Architecture Decision Record，架构决策记录 |
| Facade | 外观模式，提供简化接口隐藏复杂子系统 |

### 7.2 相关 ADR

| ADR | 描述 |
|-----|------|
| ADR-018 | ESP32 二进制 CSI 帧格式 |
| ADR-029 | 多频带通道跳频扫描 |
| ADR-039 | 边缘处理环缓冲区 |
| ADR-049 | WiFi 采集器工厂模式 |
| ADR-057 | CSI 启用编译时检查 |
| ADR-060 | NVS 配置 MAC 过滤 |

### 7.3 测试覆盖

| 测试类型 | 路径 | 说明 |
|---------|------|------|
| 单元测试 | `v1/tests/unit/` | CSI 提取器、处理器、模型测试 |
| 集成测试 | `v1/tests/integration/` | API 端点、硬件集成测试 |
| 性能测试 | `v1/tests/performance/` | 推理速度、API 吞吐量测试 |
| E2E 测试 | `v1/tests/e2e/` | 完整场景测试 |

---

*文档生成时间: 2026-04-05*
*版本: v1.0*
