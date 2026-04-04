# v1/tests/e2e 目录研究文档

## 执行摘要

本研究文档深入分析了 `/home/sansha/Github/RuView/v1/tests/e2e` 目录，该目录包含 WiFi-DensePose 系统的端到端（E2E）测试代码。E2E 测试专注于医疗健康场景中的跌倒检测工作流，通过模拟完整的系统行为来验证从 CSI 数据采集到警报生成的完整链路。

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/e2e/` 是 WiFi-DensePose 项目 v1 版本的端到端测试目录，与以下测试层级形成完整测试金字塔：

```
v1/tests/
├── e2e/              # 端到端测试（本目录）
│   └── test_healthcare_scenario.py
├── integration/      # 集成测试
├── unit/             # 单元测试
├── performance/      # 性能测试
├── fixtures/         # 测试夹具
└── mocks/            # 硬件模拟
```

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **完整工作流验证** | 测试从 CSI 数据采集 → 姿态估计 → 异常检测 → 警报通知的完整链路 |
| **医疗场景模拟** | 专注于跌倒检测、长时间不活动监测、运动不稳定检测等医疗场景 |
| **多患者并发测试** | 验证多患者同时监控的场景 |
| **系统弹性测试** | 测试高负载下的系统稳定性和性能 |

### 1.3 目标用户场景

- **医院病房监控**：实时监测患者跌倒风险
- **养老院护理**：检测老年人长时间不活动或异常运动模式
- **康复中心**：跟踪患者康复过程中的运动稳定性

---

## 2. 功能点目的

### 2.1 测试类结构

```
TestHealthcareFallDetection (基础跌倒检测)
├── test_fall_detection_workflow_should_fail_initially
├── test_normal_activity_monitoring_should_fail_initially
├── test_prolonged_inactivity_detection_should_fail_initially
└── test_movement_instability_detection_should_fail_initially

TestHealthcareMultiPatientMonitoring (多患者监控)
├── test_concurrent_patient_monitoring_should_fail_initially
└── test_alert_prioritization_should_fail_initially

TestHealthcareSystemIntegration (系统集成)
├── test_end_to_end_healthcare_workflow_should_fail_initially
└── test_healthcare_system_resilience_should_fail_initially
```

### 2.2 核心功能点

#### 2.2.1 跌倒检测工作流

**目的**：验证系统能够正确检测患者跌倒事件并触发相应警报。

**检测逻辑**：
- 通过 `bounding_box` 宽高比判断跌倒状态（width > height * 1.5）
- 通过 `activity` 字段直接识别 "fallen" 状态
- 生成 `CRITICAL` 级别警报

**警报数据结构**：
```python
HealthcareAlert(
    alert_id=f"fall_{patient_id}_{timestamp}",
    alert_type="fall_detected",
    severity=AlertSeverity.CRITICAL,
    patient_id=str,
    location=str,
    confidence=float,
    description=str,
    metadata=dict
)
```

#### 2.2.2 长时间不活动检测

**目的**：检测患者长时间无活动（可能表示昏迷或严重不适）。

**检测逻辑**：
- 维护最近 100 条活动历史记录
- 当最近 10 条记录的平均活动水平 < 0.1 时触发警报
- 生成 `MEDIUM` 级别警报

#### 2.2.3 运动不稳定检测

**目的**：检测患者运动模式异常（可能表示眩晕、中风前兆等）。

**检测逻辑**：
- 基于 `stability_score`（稳定性评分）
- 当 stability_score < 0.4 时触发警报
- 生成 `HIGH` 级别警报

#### 2.2.4 通知系统

**目的**：根据警报严重程度分级通知不同渠道。

**通知渠道映射**：
```python
escalation_rules = {
    AlertSeverity.CRITICAL: ["nurse_station", "mobile_app", "sms"],
    AlertSeverity.HIGH: ["nurse_station", "mobile_app"],
    AlertSeverity.MEDIUM: ["nurse_station"],
    AlertSeverity.LOW: ["mobile_app"]
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据处理流程

```
原始 CSI 数据
    ↓
CSIData 数据结构
    ↓
CSIProcessor.preprocess_csi_data()
    ├── _remove_noise()          # 噪声过滤
    ├── _apply_windowing()       # 加窗处理
    └── _normalize_amplitude()   # 幅度归一化
    ↓
CSIProcessor.extract_features()
    ├── _extract_amplitude_features()   # 幅度特征
    ├── _extract_phase_features()       # 相位特征
    ├── _extract_correlation_features() # 相关性特征
    └── _extract_doppler_features()     # 多普勒特征
    ↓
CSIProcessor.detect_human_presence()
    ├── _analyze_motion_patterns()      # 运动模式分析
    ├── _calculate_detection_confidence() # 置信度计算
    └── _apply_temporal_smoothing()     # 时序平滑
    ↓
HumanDetectionResult
```

#### 3.1.2 姿态估计流程

```
CSI 特征数据
    ↓
ModalityTranslationNetwork  # CSI → 视觉特征转换
    ↓
DensePoseHead
    ├── 分割头 (segmentation_head)  # 身体部位分割
    └── UV 回归头 (uv_regression_head)  # UV 坐标回归
    ↓
姿态检测结果 (17 个 COCO 关键点 + 边界框 + 活动分类)
```

#### 3.1.3 医疗警报检测流程

```
姿态数据输入
    ↓
MockPatientMonitor.process_pose_data()
    ├── _extract_activity_metrics()
    │   ├── 提取姿势 (standing/walking/sitting/fallen)
    │   ├── 计算活动水平
    │   └── 计算稳定性评分
    ↓
    _detect_anomalies()
    ├── 跌倒检测 (posture == "fallen")
    ├── 长时间不活动检测 (avg_activity < 0.1)
    └── 运动不稳定检测 (stability_score < 0.4)
    ↓
HealthcareAlert 生成
    ↓
MockHealthcareNotificationSystem.send_alert_notification()
    └── 根据 severity 路由到不同通知渠道
```

### 3.2 数据结构

#### 3.2.1 CSI 数据结构 (CSIData)

```python
@dataclass
class CSIData:
    timestamp: datetime      # 采样时间戳
    amplitude: np.ndarray    # 幅度矩阵 (num_antennas, num_subcarriers)
    phase: np.ndarray        # 相位矩阵 (num_antennas, num_subcarriers)
    frequency: float         # 中心频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量
    num_antennas: int        # 天线数量
    snr: float              # 信噪比 (dB)
    metadata: Dict[str, Any] # 元数据
```

#### 3.2.2 CSI 特征结构 (CSIFeatures)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray       # 平均幅度
    amplitude_variance: np.ndarray   # 幅度方差
    phase_difference: np.ndarray     # 相位差
    correlation_matrix: np.ndarray   # 天线间相关性
    doppler_shift: np.ndarray        # 多普勒频移
    power_spectral_density: np.ndarray  # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 姿态数据结构

```python
{
    "person_id": int,
    "confidence": float,           # 检测置信度 [0, 1]
    "keypoints": [                 # 17 个 COCO 格式关键点
        {"name": str, "x": float, "y": float, "confidence": float}
    ],
    "bounding_box": {              # 归一化边界框
        "x": float, "y": float,
        "width": float, "height": float
    },
    "activity": str,               # standing/walking/sitting/lying
    "timestamp": str
}
```

#### 3.2.4 医疗警报结构 (HealthcareAlert)

```python
@dataclass
class HealthcareAlert:
    alert_id: str              # 唯一标识
    timestamp: datetime        # 警报时间
    alert_type: str            # fall_detected/prolonged_inactivity/movement_instability
    severity: AlertSeverity    # LOW/MEDIUM/HIGH/CRITICAL
    patient_id: str            # 患者标识
    location: str              # 房间/位置
    confidence: float          # 检测置信度
    description: str           # 描述文本
    metadata: Dict[str, Any]   # 附加数据
```

### 3.3 协议与接口

#### 3.3.1 ESP32 CSI 数据格式

**文本格式**：
```
CSI_DATA:<timestamp_ms>,<num_antennas>,<num_subcarriers>,<freq_mhz>,<bw_mhz>,<snr>,[amplitude...],[phase...]
```

**二进制格式 (ADR-018)**：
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
20      N*2   I/Q pairs
```

#### 3.3.2 测试夹具 API 协议

**MockAPIClient 支持的端点**：
```
GET  /health          → 健康检查
POST /auth/login      → JWT 认证
POST /auth/refresh    → Token 刷新
POST /pose/detect     → 姿态检测
GET  /config          → 配置获取
```

**MockWebSocketClient 消息类型**：
```python
{
    "type": "subscribe",           # 订阅通道
    "channel": "pose_stream",
    "session_id": str
}
{
    "type": "pose_request",        # 请求姿态数据
    "request_id": str
}
{
    "type": "ping"                 # 心跳
}
```

### 3.4 命令与配置

#### 3.4.1 测试执行命令

```bash
# 运行所有 E2E 测试
cd /home/sansha/Github/RuView/v1
pytest tests/e2e/ -v

# 运行特定测试类
pytest tests/e2e/test_healthcare_scenario.py::TestHealthcareFallDetection -v

# 运行特定测试方法
pytest tests/e2e/test_healthcare_scenario.py::TestHealthcareFallDetection::test_fall_detection_workflow_should_fail_initially -v

# 异步测试支持
pytest tests/e2e/ -v --asyncio-mode=auto
```

#### 3.4.2 CSI 处理器配置

```python
config = {
    'sampling_rate': 1000,           # Hz
    'window_size': 512,              # 采样窗口
    'overlap': 0.5,                  # 窗口重叠率
    'noise_threshold': 0.1,          # 噪声阈值
    'human_detection_threshold': 0.8, # 人体检测阈值
    'smoothing_factor': 0.9,         # 平滑因子
    'max_history_size': 500,         # 历史记录上限
    'enable_preprocessing': True,
    'enable_feature_extraction': True,
    'enable_human_detection': True
}
```

#### 3.4.3 DensePoseHead 配置

```python
config = {
    'input_channels': 64,
    'num_body_parts': 24,
    'num_uv_coordinates': 2,
    'hidden_channels': [128, 64],
    'kernel_size': 3,
    'padding': 1,
    'dropout_rate': 0.1,
    'use_fpn': False,
    'output_stride': 4
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 E2E 测试核心文件

| 文件路径 | 行数 | 核心功能 |
|---------|------|---------|
| `v1/tests/e2e/test_healthcare_scenario.py` | 736 | E2E 测试主文件，包含 MockPatientMonitor、MockHealthcareNotificationSystem 和测试类 |

### 4.2 测试支撑文件

| 文件路径 | 行数 | 核心功能 |
|---------|------|---------|
| `v1/tests/fixtures/api_client.py` | 661 | Mock API 客户端、Mock WebSocket 客户端、APITestClient |
| `v1/tests/fixtures/csi_data.py` | 487 | CSIDataGenerator 测试数据生成器 |
| `v1/tests/mocks/hardware_mocks.py` | 712 | MockWiFiRouter、MockRouterNetwork、MockSensorArray |

### 4.3 生产代码依赖

| 文件路径 | 行数 | 核心功能 |
|---------|------|---------|
| `v1/src/services/pose_service.py` | 856 | PoseService 姿态估计服务 |
| `v1/src/core/csi_processor.py` | 467 | CSIProcessor CSI 数据处理 |
| `v1/src/hardware/csi_extractor.py` | 516 | CSIExtractor、CSIData、ESP32CSIParser、ESP32BinaryParser |
| `v1/src/models/densepose_head.py` | 279 | DensePoseHead 神经网络模型 |
| `v1/src/testing/mock_pose_generator.py` | 301 | 模拟姿态数据生成器 |
| `v1/src/config/settings.py` | 437 | Settings 配置管理 |
| `v1/src/sensing/backend.py` | 165 | CommodityBackend 感知后端 |

### 4.4 关键代码引用链

```
test_healthcare_scenario.py
    ├── MockPatientMonitor
    │   ├── process_pose_data() → HealthcareAlert
    │   ├── _extract_activity_metrics()
    │   └── _detect_anomalies()
    │
    └── MockHealthcareNotificationSystem
        └── send_alert_notification()

fixtures/csi_data.py
    └── CSIDataGenerator
        ├── generate_empty_room_sample()
        ├── generate_single_person_sample()
        ├── generate_multi_person_sample()
        └── generate_time_series()

mocks/hardware_mocks.py
    ├── MockWiFiRouter
    │   ├── connect()
    │   ├── start_csi_streaming()
    │   └── _generate_csi_sample()
    └── MockRouterNetwork

src/services/pose_service.py
    ├── process_csi_data()
    ├── _process_csi() → CSIProcessor
    └── _estimate_poses() → DensePoseHead

src/core/csi_processor.py
    ├── preprocess_csi_data()
    ├── extract_features()
    └── detect_human_presence()

src/hardware/csi_extractor.py
    ├── CSIData (dataclass)
    ├── ESP32CSIParser
    └── ESP32BinaryParser
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

#### 5.1.1 核心依赖

```
numpy          # 数值计算、CSI 数据处理
pytest         # 测试框架
pytest-asyncio # 异步测试支持
asyncio        # 异步编程
```

#### 5.1.2 生产代码依赖

```
torch          # PyTorch 深度学习框架
scipy          # 信号处理 (scipy.signal, scipy.fft)
pydantic       # 配置验证
aiohttp        # 异步 HTTP 客户端
websockets     # WebSocket 支持
jwt            # JWT 认证
```

### 5.2 内部模块依赖

```
v1/tests/e2e/test_healthcare_scenario.py
    └── (无直接 src 导入，完全自包含的 Mock 实现)

v1/tests/fixtures/api_client.py
    ├── aiohttp
    ├── websockets
    └── jwt

v1/tests/fixtures/csi_data.py
    └── numpy

v1/tests/mocks/hardware_mocks.py
    └── numpy

v1/src/services/pose_service.py
    ├── src.config.settings
    ├── src.config.domains
    ├── src.core.csi_processor
    ├── src.core.phase_sanitizer
    ├── src.models.densepose_head
    ├── src.models.modality_translation
    └── src.testing.mock_pose_generator

v1/src/core/csi_processor.py
    └── src.hardware.csi_extractor (CSIData)

v1/src/hardware/csi_extractor.py
    └── (基础 Python 库)
```

### 5.3 外部系统交互

#### 5.3.1 硬件交互（模拟）

```
MockWiFiRouter
    ├── UDP 数据接收 (实际生产环境)
    │   └── 端口 5005 (默认)
    ├── ESP32 CSI 数据流
    └── 路由器状态管理
```

#### 5.3.2 通知渠道（模拟）

```
MockHealthcareNotificationSystem
    ├── nurse_station  → 护士站通知
    ├── mobile_app     → 移动应用推送
    ├── email          → 邮件通知
    └── sms            → 短信通知 (仅 CRITICAL)
```

### 5.4 数据流图

```
┌─────────────────────────────────────────────────────────────────┐
│                        E2E 测试数据流                             │
└─────────────────────────────────────────────────────────────────┘

┌────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  MockWiFiRouter │────▶│  CSI Data        │────▶│  CSIProcessor   │
│  (硬件模拟)      │     │  (CSIData)       │     │  (特征提取)      │
└────────────────┘     └──────────────────┘     └────────┬────────┘
                                                         │
                                                         ▼
┌────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Alert Notify  │◀────│  HealthcareAlert │◀────│  MockPatient    │
│  (通知系统)     │     │  (警报数据)       │     │  Monitor        │
└────────────────┘     └──────────────────┘     │  (异常检测)      │
                                                └────────┬────────┘
                                                         ▲
┌────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  DensePoseHead │────▶│  Pose Data       │────▶│  PoseService    │
│  (姿态估计)     │     │  (关键点/边界框)  │     │  (姿态服务)      │
└────────────────┘     └──────────────────┘     └─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试代码风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **Mock 实现过度简化** | 中 | E2E 测试使用完全自包含的 Mock，未真实调用生产代码，可能遗漏集成问题 |
| **随机性导致 flaky tests** | 中 | `np.random.random() < 0.05` 的故障模拟可能导致偶发测试失败 |
| **缺少真实 CSI 数据** | 高 | 测试使用合成数据，无法验证真实硬件数据处理能力 |
| **测试命名误导** | 低 | 测试方法名包含 `should_fail_initially`，暗示测试预期失败，可能造成困惑 |

#### 6.1.2 生产代码风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **Atheros 解析器未实现** | 高 | `RouterCSIParser._parse_atheros_format()` 直接抛出 `CSIExtractionError` |
| **模型权重加载缺失** | 中 | `PoseService._initialize_models()` 中模型权重加载代码被注释 |
| **UDP 读取竞态条件** | 中 | `CSIExtractor._read_udp_data()` 中 `_udp_future` 重置逻辑存在竞态 |
| **PhaseSanitizer 配置硬编码** | 低 | 相位清理配置在 `PoseService.initialize()` 中硬编码 |

### 6.2 边界条件

#### 6.2.1 CSI 数据处理边界

```python
# 振幅范围: [0, 1]
amplitude = np.clip(amplitude, 0, 1)

# 相位范围: [-π, π]
phase = np.mod(phase + np.pi, 2 * np.pi) - np.pi

# SNR 有效范围: [-50, 50] dB
if csi_data.snr < -50 or csi_data.snr > 50:
    raise CSIValidationError("Invalid SNR value")

# 历史记录上限: 500 条
self.csi_history = deque(maxlen=self.max_history_size)
```

#### 6.2.2 姿态检测边界

```python
# 最大检测人数: 10 (默认)
pose_max_persons: int = Field(default=10)

# 置信度阈值: [0, 1]
pose_confidence_threshold: float = Field(default=0.5)

# 关键点数量: 17 (COCO 格式)
keypoint_names = ["nose", "left_eye", ... , "right_ankle"]  # 17 个
```

#### 6.2.3 医疗警报边界

```python
# 活动历史记录上限: 100 条
if len(self.activity_history) > 100:
    self.activity_history = self.activity_history[-100:]

# 长时间不活动阈值: 10 条记录平均活动水平 < 0.1
if len(self.activity_history) >= 10:
    avg_activity = np.mean([m["activity_level"] for m in self.activity_history[-10:]])
    if avg_activity < 0.1:
        # 触发警报

# 跌倒检测宽高比阈值: width > height * 1.5
if width > height * 1.5:
    posture = "fallen"
```

### 6.3 改进建议

#### 6.3.1 测试架构改进

1. **引入契约测试**
   ```python
   # 建议：定义 Mock 与生产代码的契约接口
   class PatientMonitorInterface(Protocol):
       async def start_monitoring(self) -> bool: ...
       async def process_pose_data(self, data: Dict) -> Optional[HealthcareAlert]: ...
   ```

2. **增加真实集成测试层**
   ```python
   # 建议：在 E2E 和 Integration 之间增加 "近生产" 测试
   @pytest.mark.production_like
   async def test_with_real_csi_processor(self):
       # 使用真实 CSIProcessor 而非 Mock
   ```

3. **确定性测试数据**
   ```python
   # 建议：使用固定种子而非随机
   np.random.seed(42)
   # 或使用工厂模式生成确定性数据
   ```

#### 6.3.2 代码质量改进

1. **完成 Atheros 解析器**
   ```python
   # v1/src/hardware/csi_extractor.py:268-274
   # 当前：直接抛出异常
   # 建议：实现 Atheros CSI Tool 二进制格式解析
   ```

2. **修复 UDP 竞态条件**
   ```python
   # v1/src/hardware/csi_extractor.py:506-510
   # 当前：future 重置存在竞态
   # 建议：使用锁保护或重新设计协议状态机
   ```

3. **增加超时配置**
   ```python
   # 建议：将硬编码超时提取到配置
   await asyncio.wait_for(self._udp_future, timeout=self.timeout)
   ```

#### 6.3.3 监控与可观测性改进

1. **增加测试覆盖率报告**
   ```bash
   pytest tests/e2e/ --cov=v1/src --cov-report=html
   ```

2. **增加性能基准测试**
   ```python
   # 建议：记录关键路径耗时
   @pytest.mark.benchmark
   async def test_fall_detection_latency(self):
       # 验证端到端延迟 < 100ms
   ```

3. **增加健康检查端点测试**
   ```python
   # 建议：测试 /health 端点返回的依赖项状态
   async def test_health_check_includes_all_deps(self):
   ```

### 6.4 技术债务跟踪

| 债务项 | 位置 | 优先级 | 估计工作量 |
|--------|------|--------|-----------|
| Atheros CSI 解析器实现 | `csi_extractor.py:268` | 高 | 2-3 天 |
| UDP 竞态条件修复 | `csi_extractor.py:506` | 中 | 1 天 |
| 模型权重加载实现 | `pose_service.py:114-115` | 中 | 0.5 天 |
| E2E 测试与生产代码集成 | `test_healthcare_scenario.py` | 中 | 2-3 天 |
| 测试命名规范化 | 多个测试文件 | 低 | 0.5 天 |

---

## 7. 附录

### 7.1 文件清单

```
v1/tests/e2e/
└── test_healthcare_scenario.py          # 736 行，E2E 测试主文件

v1/tests/fixtures/
├── api_client.py                        # 661 行，API 测试夹具
└── csi_data.py                          # 487 行，CSI 数据生成器

v1/tests/mocks/
└── hardware_mocks.py                    # 712 行，硬件模拟
```

### 7.2 类清单

| 类名 | 文件 | 职责 |
|------|------|------|
| `AlertSeverity` | `test_healthcare_scenario.py` | 警报严重级别枚举 |
| `HealthcareAlert` | `test_healthcare_scenario.py` | 医疗警报数据结构 |
| `MockPatientMonitor` | `test_healthcare_scenario.py` | 患者监控模拟 |
| `MockHealthcareNotificationSystem` | `test_healthcare_scenario.py` | 通知系统模拟 |
| `TestHealthcareFallDetection` | `test_healthcare_scenario.py` | 跌倒检测测试类 |
| `TestHealthcareMultiPatientMonitoring` | `test_healthcare_scenario.py` | 多患者测试类 |
| `TestHealthcareSystemIntegration` | `test_healthcare_scenario.py` | 系统集成测试类 |
| `MockAPIClient` | `api_client.py` | HTTP API 模拟客户端 |
| `MockWebSocketClient` | `api_client.py` | WebSocket 模拟客户端 |
| `APITestClient` | `api_client.py` | 综合测试客户端 |
| `CSIDataGenerator` | `csi_data.py` | CSI 测试数据生成器 |
| `MockWiFiRouter` | `hardware_mocks.py` | WiFi 路由器模拟 |
| `MockRouterNetwork` | `hardware_mocks.py` | 路由器网络模拟 |
| `MockSensorArray` | `hardware_mocks.py` | 传感器阵列模拟 |

### 7.3 配置参数汇总

| 参数 | 默认值 | 范围 | 说明 |
|------|--------|------|------|
| `csi_sampling_rate` | 1000 | >0 | CSI 采样率 (Hz) |
| `csi_window_size` | 512 | >0 | 处理窗口大小 |
| `csi_overlap` | 0.5 | [0, 1) | 窗口重叠率 |
| `csi_noise_threshold` | 0.1 | ≥0 | 噪声过滤阈值 |
| `pose_confidence_threshold` | 0.5 | [0, 1] | 姿态检测置信度阈值 |
| `pose_max_persons` | 10 | ≥1 | 最大检测人数 |
| `human_detection_threshold` | 0.8 | [0, 1] | 人体检测阈值 |
| `smoothing_factor` | 0.9 | [0, 1] | 时序平滑因子 |
| `max_history_size` | 500 | ≥1 | CSI 历史记录上限 |

---

*文档生成时间: 2026-04-05*
*研究范围: v1/tests/e2e 及其直接依赖*
*执行器: kimi (k2p5)*
