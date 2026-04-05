# 研究报告：test_healthcare_scenario.py

> **研究对象**: `v1/tests/e2e/test_healthcare_scenario.py`  
> **项目**: WiFi-DensePose - WiFi信号人体姿态估计系统  
> **研究执行器**: kimi (k2p5)  
> **研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`test_healthcare_scenario.py` 是 WiFi-DensePose 项目的端到端（E2E）测试文件，专注于**医疗健康场景下的跌倒检测**功能验证。该测试文件位于 `v1/tests/e2e/` 目录，属于系统最高层级的测试，验证从 CSI 数据采集到跌倒警报生成的完整工作流程。

### 1.2 核心职责

| 职责维度 | 说明 |
|---------|------|
| **场景覆盖** | 模拟医疗环境中患者跌倒检测、长时间不活动监测、运动不稳定检测 |
| **端到端验证** | 验证从姿态数据输入到警报通知的完整数据流 |
| **多患者并发** | 测试同时监控多个患者的能力 |
| **系统集成** | 验证患者监控系统与通知系统的集成 |
| **压力测试** | 验证系统在快速连续姿态更新下的稳定性 |

### 1.3 测试目标

该测试文件旨在验证以下业务场景：
1. **跌倒检测**: 当患者发生跌倒时，系统应生成 CRITICAL 级别警报
2. **正常活动监测**: 正常活动不应触发误报
3. **长时间不活动检测**: 患者长时间无活动应生成 MEDIUM 级别警报
4. **运动不稳定检测**: 检测到患者运动不稳定时生成 HIGH 级别警报
5. **多患者并发监控**: 支持同时监控多名患者
6. **警报优先级**: 不同严重程度的警报应通过不同渠道通知

---

## 2. 功能点目的

### 2.1 测试类结构

```
TestHealthcareFallDetection          # 单患者跌倒检测测试
├── test_fall_detection_workflow_should_fail_initially
├── test_normal_activity_monitoring_should_fail_initially
├── test_prolonged_inactivity_detection_should_fail_initially
└── test_movement_instability_detection_should_fail_initially

TestHealthcareMultiPatientMonitoring # 多患者监控测试
├── test_concurrent_patient_monitoring_should_fail_initially
└── test_alert_prioritization_should_fail_initially

TestHealthcareSystemIntegration      # 系统集成测试
├── test_end_to_end_healthcare_workflow_should_fail_initially
└── test_healthcare_system_resilience_should_fail_initially
```

### 2.2 各测试方法目的详解

#### 2.2.1 跌倒检测工作流测试

**测试方法**: `test_fall_detection_workflow_should_fail_initially`

**目的**: 验证当患者发生跌倒时，系统能够：
- 正确启动监控
- 从姿态数据中识别跌倒状态（通过 bounding box 宽高比判断：width > height * 1.5）
- 生成 CRITICAL 级别的跌倒警报
- 通过通知系统将警报发送到合适的渠道

**关键断言**:
```python
assert alert.alert_type == "fall_detected"
assert alert.severity == AlertSeverity.CRITICAL
assert alert.patient_id == "patient_001"
```

#### 2.2.2 正常活动监测测试

**测试方法**: `test_normal_activity_monitoring_should_fail_initially`

**目的**: 验证系统在正常活动场景下不会产生误报：
- 处理多个正常姿态数据样本
- 确认没有生成任何警报
- 验证活动历史记录被正确维护

#### 2.2.3 长时间不活动检测测试

**测试方法**: `test_prolonged_inactivity_detection_should_fail_initially`

**目的**: 验证系统能够检测到患者长时间不活动：
- 模拟无人员检测的场景（persons 为空列表）
- 在连续 15 个样本后触发不活动警报
- 生成 MEDIUM 级别的警报

**检测逻辑**（位于 `MockPatientMonitor._detect_anomalies`）:
```python
if len(self.activity_history) >= 10:
    recent_activity = [m["activity_level"] for m in self.activity_history[-10:]]
    avg_activity = np.mean(recent_activity)
    if avg_activity < 0.1:  # 极低活动水平
        return await self._generate_inactivity_alert(...)
```

#### 2.2.4 运动不稳定检测测试

**测试方法**: `test_movement_instability_detection_should_fail_initially`

**目的**: 验证系统能够检测到患者运动不稳定：
- 使用低置信度（0.65）和低关键点置信度（0.5）模拟不稳定运动
- 当 stability_score < 0.4 时触发不稳定警报
- 生成 HIGH 级别的警报

#### 2.2.5 并发患者监控测试

**测试方法**: `test_concurrent_patient_monitoring_should_fail_initially`

**目的**: 验证系统能够同时监控多名患者：
- 为 3 名患者启动监控
- 并发处理不同患者的姿态数据
- 使用 `asyncio.gather` 实现并发处理

#### 2.2.6 警报优先级测试

**测试方法**: `test_alert_prioritization_should_fail_initially`

**目的**: 验证不同严重程度的警报通过不同渠道通知：

| 警报级别 | 通知渠道 |
|---------|---------|
| CRITICAL | nurse_station, mobile_app, sms |
| HIGH | nurse_station, mobile_app |
| MEDIUM | nurse_station |
| LOW | mobile_app |

#### 2.2.7 端到端工作流测试

**测试方法**: `test_end_to_end_healthcare_workflow_should_fail_initially`

**目的**: 验证完整的医疗监控工作流：
- 创建 `HealthcareMonitoringSystem` 实例
- 添加多名患者到系统
- 模拟不同房间的姿态数据更新
- 验证系统状态统计

#### 2.2.8 系统弹性测试

**测试方法**: `test_healthcare_system_resilience_should_fail_initially`

**目的**: 验证系统在高频姿态更新下的稳定性：
- 模拟 50 次快速连续的姿态更新
- 每 10 次更新中包含一次跌倒场景
- 验证系统不会生成过多警报（警报率不超过 20%）

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 警报严重级别枚举

```python
class AlertSeverity(Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"
```

#### 3.1.2 医疗警报数据类

```python
@dataclass
class HealthcareAlert:
    alert_id: str           # 格式: "{type}_{patient_id}_{timestamp}"
    timestamp: datetime
    alert_type: str         # "fall_detected" | "prolonged_inactivity" | "movement_instability"
    severity: AlertSeverity
    patient_id: str
    location: str           # 房间号
    confidence: float
    description: str
    metadata: Dict[str, Any]
```

#### 3.1.3 姿态数据结构

姿态数据遵循项目中 PoseService 生成的格式：

```python
{
    "persons": [
        {
            "person_id": str,
            "confidence": float,           # 0.0 - 1.0
            "bounding_box": {
                "x": int, "y": int,
                "width": int, "height": int
            },
            "activity": str,               # "standing" | "walking" | "sitting" | "fallen"
            "keypoints": List[List[float]] # 17 个关键点，每个点 [x, y, confidence]
        }
    ],
    "zone_summary": Dict[str, int],
    "timestamp": str  # ISO 格式
}
```

### 3.2 关键处理流程

#### 3.2.1 跌倒检测算法

```python
def _extract_activity_metrics(self, pose_data: Dict[str, Any]) -> Dict[str, Any]:
    # 1. 提取姿态信息
    posture = person.get("activity", "standing")
    
    # 2. 通过 bounding box 分析检测跌倒
    if posture == "standing" and "bounding_box" in person:
        bbox = person["bounding_box"]
        width = bbox.get("width", 80)
        height = bbox.get("height", 180)
        
        # 3. 跌倒判定：宽度大于高度的 1.5 倍
        if width > height * 1.5:
            posture = "fallen"
    
    # 4. 根据姿态计算活动指标
    if posture == "fallen":
        activity_level = 0.1
        stability_score = 0.2
    # ... 其他姿态处理
```

#### 3.2.2 异常检测流程

```python
async def _detect_anomalies(self, current_metrics: Dict[str, Any], 
                           pose_data: Dict[str, Any]) -> Optional[HealthcareAlert]:
    # 1. 跌倒检测（最高优先级）
    if current_metrics["posture"] == "fallen":
        return await self._generate_fall_alert(current_metrics, pose_data)
    
    # 2. 长时间不活动检测（需要 10 个历史样本）
    if len(self.activity_history) >= 10:
        recent_activity = [m["activity_level"] for m in self.activity_history[-10:]]
        avg_activity = np.mean(recent_activity)
        if avg_activity < 0.1:
            return await self._generate_inactivity_alert(current_metrics, pose_data)
    
    # 3. 运动不稳定检测
    if current_metrics["stability_score"] < 0.4:
        return await self._generate_instability_alert(current_metrics, pose_data)
    
    return None
```

#### 3.2.3 通知系统升级规则

```python
self.escalation_rules = {
    AlertSeverity.CRITICAL: ["nurse_station", "mobile_app", "sms"],
    AlertSeverity.HIGH: ["nurse_station", "mobile_app"],
    AlertSeverity.MEDIUM: ["nurse_station"],
    AlertSeverity.LOW: ["mobile_app"]
}
```

### 3.3 与项目核心组件的关联

#### 3.3.1 姿态数据来源

测试中的姿态数据模拟了 `PoseService`（`v1/src/services/pose_service.py`）的输出格式：

- **数据来源**: CSI 数据经过 `CSIProcessor` 处理后，通过 `DensePoseHead` 模型生成姿态
- **关键字段**: `persons`, `bounding_box`, `activity`, `keypoints`
- **活动类型**: `standing`, `walking`, `sitting`, `fallen`, `lying`

#### 3.3.2 CSI 数据处理链

```
Raw CSI Data (ESP32/Router)
    ↓
CSIExtractor (v1/src/hardware/csi_extractor.py)
    ↓
CSIProcessor (v1/src/core/csi_processor.py)
    - preprocess_csi_data()
    - extract_features()
    - detect_human_presence()
    ↓
ModalityTranslationNetwork (v1/src/models/modality_translation.py)
    ↓
DensePoseHead (v1/src/models/densepose_head.py)
    ↓
Pose Data (persons, bounding_box, activity, keypoints)
    ↓
HealthcareAlert System (test_healthcare_scenario.py)
```

#### 3.3.3 配置依赖

测试依赖以下 Settings 配置（`v1/src/config/settings.py`）：

```python
# 姿态估计相关
pose_confidence_threshold: float = 0.5
pose_max_persons: int = 10
pose_processing_batch_size: int = 32
mock_pose_data: bool = False  # 测试中使用模拟数据

# CSI 处理相关
csi_sampling_rate: int = 1000
csi_window_size: int = 512
csi_human_detection_threshold: float = 0.8
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖文件

| 文件路径 | 用途 |
|---------|------|
| `v1/tests/e2e/test_healthcare_scenario.py` | **本研究目标文件** - 医疗场景 E2E 测试 |
| `v1/src/services/pose_service.py` | 姿态估计服务，提供姿态数据格式定义 |
| `v1/src/testing/mock_pose_generator.py` | 模拟姿态数据生成器 |

### 4.2 间接依赖文件

| 文件路径 | 用途 |
|---------|------|
| `v1/src/core/csi_processor.py` | CSI 数据处理器，提取特征用于姿态估计 |
| `v1/src/hardware/csi_extractor.py` | CSI 数据提取器，定义 CSIData 结构 |
| `v1/src/models/densepose_head.py` | DensePose 模型，生成姿态估计 |
| `v1/src/models/modality_translation.py` | 模态转换网络，CSI 到视觉特征 |
| `v1/src/config/settings.py` | 应用配置，包含姿态估计参数 |
| `v1/tests/fixtures/csi_data.py` | CSI 测试数据生成工具 |
| `v1/tests/integration/test_pose_pipeline.py` | 姿态管道集成测试 |
| `v1/tests/integration/test_full_system_integration.py` | 完整系统集成测试 |

### 4.3 代码调用链

```
test_healthcare_scenario.py
├── MockPatientMonitor
│   ├── process_pose_data()  ← 接收 pose_data
│   ├── _extract_activity_metrics()  ← 分析姿态
│   ├── _detect_anomalies()  ← 检测异常
│   │   ├── _generate_fall_alert()
│   │   ├── _generate_inactivity_alert()
│   │   └── _generate_instability_alert()
│   └── get_monitoring_stats()
│
├── MockHealthcareNotificationSystem
│   ├── send_alert_notification()  ← 根据 severity 选择渠道
│   └── _send_to_channel()
│
└── HealthcareMonitoringSystem (内部类)
    ├── add_patient()
    ├── process_pose_update()
    └── get_system_status()
```

### 4.4 关键代码片段

#### 4.4.1 跌倒检测核心逻辑

```python
# v1/tests/e2e/test_healthcare_scenario.py:110-117
if posture == "standing" and "bounding_box" in person:
    bbox = person["bounding_box"]
    width = bbox.get("width", 80)
    height = bbox.get("height", 180)
    
    # Fall detection: if width > height, likely fallen
    if width > height * 1.5:
        posture = "fallen"
```

#### 4.4.2 警报生成逻辑

```python
# v1/tests/e2e/test_healthcare_scenario.py:166-182
async def _generate_fall_alert(self, metrics: Dict[str, Any], 
                               pose_data: Dict[str, Any]) -> HealthcareAlert:
    return HealthcareAlert(
        alert_id=f"fall_{self.patient_id}_{int(datetime.utcnow().timestamp())}",
        timestamp=datetime.utcnow(),
        alert_type="fall_detected",
        severity=AlertSeverity.CRITICAL,
        patient_id=self.patient_id,
        location=self.room_id,
        confidence=metrics["confidence"],
        description=f"Fall detected for patient {self.patient_id} in {self.room_id}",
        metadata={
            "posture": metrics["posture"],
            "stability_score": metrics["stability_score"],
            "pose_data": pose_data
        }
    )
```

#### 4.4.3 通知渠道选择逻辑

```python
# v1/tests/e2e/test_healthcare_scenario.py:254-271
async def send_alert_notification(self, alert: HealthcareAlert) -> Dict[str, bool]:
    channels_to_notify = self.escalation_rules.get(alert.severity, ["nurse_station"])
    results = {}
    
    for channel in channels_to_notify:
        if self.notification_channels.get(channel, False):
            success = await self._send_to_channel(channel, alert)
            results[channel] = success
            
            if success:
                self.notifications_sent.append({
                    "alert_id": alert.alert_id,
                    "channel": channel,
                    "timestamp": datetime.utcnow(),
                    "severity": alert.severity.value
                })
    
    return results
```

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖

```python
import pytest          # 测试框架
import asyncio         # 异步处理
import numpy as np     # 数值计算（活动历史平均值计算）
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional
from unittest.mock import AsyncMock, MagicMock, patch
import json
from dataclasses import dataclass
from enum import Enum
```

### 5.2 项目内部依赖

该测试文件为**自包含测试**，不直接导入项目内部模块，但通过姿态数据格式与以下模块隐式关联：

| 模块 | 关联方式 |
|------|---------|
| `pose_service.py` | 姿态数据格式定义 |
| `mock_pose_generator.py` | 模拟姿态数据生成 |

### 5.3 外部系统交互（模拟）

测试中使用 Mock 对象模拟以下外部交互：

| 外部系统 | 模拟方式 | 用途 |
|---------|---------|------|
| 护士站系统 | `MockHealthcareNotificationSystem._send_to_channel()` | 模拟通知发送 |
| 移动应用推送 | `notification_channels["mobile_app"]` | 模拟推送通知 |
| SMS 网关 | `notification_channels["sms"]` | 模拟短信发送 |

### 5.4 测试固件（Fixtures）

```python
@pytest.fixture
def patient_monitor():  # 创建单患者监控器
    return MockPatientMonitor("patient_001", "room_101")

@pytest.fixture
def notification_system():  # 创建通知系统
    return MockHealthcareNotificationSystem()

@pytest.fixture
def fall_pose_data():  # 跌倒姿态数据
    return {
        "persons": [{
            "bounding_box": {"x": 200, "y": 400, "width": 150, "height": 80},  # 水平位置
            "activity": "fallen",
            # ...
        }]
    }

@pytest.fixture
def normal_pose_data():  # 正常姿态数据
    return {
        "persons": [{
            "bounding_box": {"x": 200, "y": 150, "width": 80, "height": 180},
            "activity": "standing",
            # ...
        }]
    }
```

---

## 6. 风险、边界与改进建议

### 6.1 当前实现的风险

#### 6.1.1 测试命名误导风险

**问题**: 所有测试方法名包含 `_should_fail_initially` 后缀，表明这是 TDD（测试驱动开发）的初始失败测试。

```python
# 示例
test_fall_detection_workflow_should_fail_initially
test_normal_activity_monitoring_should_fail_initially
```

**风险**: 这些测试可能在实现完成后仍然保持 "fail initially" 命名，造成维护困惑。

**建议**: 实现完成后应重命名测试方法，移除 `_should_fail_initially` 后缀。

#### 6.1.2 硬编码阈值风险

**问题**: 跌倒检测阈值硬编码在代码中：

```python
if width > height * 1.5:  # 硬编码阈值
    posture = "fallen"
```

**风险**: 不同场景（不同身高患者、不同摄像头角度）可能需要不同阈值。

**建议**: 将阈值提取为可配置参数：

```python
FALL_DETECTION_RATIO_THRESHOLD = 1.5  # 可配置
```

#### 6.1.3 模拟数据随机性风险

**问题**: 通知系统模拟 5% 的失败率：

```python
if np.random.random() < 0.05:  # 5% 失败率
    return False
```

**风险**: 随机失败可能导致测试不稳定（flaky tests）。

**建议**: 使用固定种子或确定性模拟：

```python
np.random.seed(42)  # 固定种子
```

#### 6.1.4 活动历史内存限制

**问题**: 活动历史限制为 100 个样本：

```python
if len(self.activity_history) > 100:
    self.activity_history = self.activity_history[-100:]
```

**风险**: 对于高频采样（1000Hz），100 个样本仅覆盖 0.1 秒，可能不足以检测长时间不活动。

**建议**: 根据采样率动态计算历史窗口大小。

### 6.2 边界条件

#### 6.2.1 已处理的边界

| 边界条件 | 处理方式 |
|---------|---------|
| 空姿态数据（persons = []） | 返回默认活动指标，activity_level = 0.0 |
| 监控未启动 | `process_pose_data()` 返回 None |
| 重复启动监控 | `start_monitoring()` 返回 False |
| 通知渠道不可用 | 记录失败，继续尝试其他渠道 |

#### 6.2.2 未处理的边界

| 边界条件 | 潜在问题 |
|---------|---------|
| 极高频姿态更新（>1000 FPS） | 可能导致活动历史快速溢出 |
| 患者 ID 冲突 | 未验证患者 ID 唯一性 |
| 房间 ID 不存在 | 未验证房间 ID 有效性 |
| 姿态数据格式错误 | 未验证输入数据完整性 |

### 6.3 改进建议

#### 6.3.1 代码结构改进

1. **提取配置常量**

```python
# 建议新增 healthcare_config.py
class HealthcareConfig:
    FALL_DETECTION_RATIO_THRESHOLD = 1.5
    INACTIVITY_SAMPLE_THRESHOLD = 10
    INACTIVITY_LEVEL_THRESHOLD = 0.1
    INSTABILITY_SCORE_THRESHOLD = 0.4
    ACTIVITY_HISTORY_MAX_SIZE = 100
    NOTIFICATION_FAILURE_RATE = 0.05
```

2. **增加输入验证**

```python
async def process_pose_data(self, pose_data: Dict[str, Any]) -> Optional[HealthcareAlert]:
    # 增加输入验证
    if not isinstance(pose_data, dict):
        raise ValueError("pose_data must be a dictionary")
    if "persons" not in pose_data:
        raise ValueError("pose_data must contain 'persons' key")
    # ...
```

3. **添加日志记录**

```python
import logging

logger = logging.getLogger(__name__)

async def _generate_fall_alert(self, ...):
    logger.critical(f"Fall detected for patient {self.patient_id} in {self.room_id}")
    # ...
```

#### 6.3.2 测试改进

1. **添加边界测试**

```python
@pytest.mark.asyncio
async def test_empty_pose_data(self, patient_monitor):
    """Test handling of empty pose data."""
    await patient_monitor.start_monitoring()
    empty_pose_data = {"persons": [], "zone_summary": {}}
    alert = await patient_monitor.process_pose_data(empty_pose_data)
    # 验证正确处理空数据

@pytest.mark.asyncio
async def test_invalid_pose_data_format(self, patient_monitor):
    """Test handling of invalid pose data format."""
    await patient_monitor.start_monitoring()
    invalid_data = {"invalid_key": "value"}
    with pytest.raises(ValueError):
        await patient_monitor.process_pose_data(invalid_data)
```

2. **添加性能测试**

```python
@pytest.mark.asyncio
async def test_high_frequency_processing(self, patient_monitor):
    """Test processing at high frequency."""
    await patient_monitor.start_monitoring()
    start_time = datetime.utcnow()
    
    # 处理 1000 个样本
    for i in range(1000):
        await patient_monitor.process_pose_data(normal_pose_data)
    
    elapsed = (datetime.utcnow() - start_time).total_seconds()
    assert elapsed < 5.0  # 应在 5 秒内完成
```

#### 6.3.3 架构改进

1. **与真实 PoseService 集成**

当前测试使用完全模拟的姿态数据。建议添加与真实 `PoseService` 的集成测试：

```python
@pytest.mark.integration
@pytest.mark.asyncio
async def test_real_pose_service_integration(self):
    """Test integration with real PoseService."""
    from src.services.pose_service import PoseService
    from src.config.settings import get_test_settings
    
    settings = get_test_settings()
    settings.mock_pose_data = True
    
    pose_service = PoseService(settings, domain_config)
    await pose_service.initialize()
    
    # 使用真实姿态服务生成姿态数据
    result = await pose_service.estimate_poses()
    # 将结果传递给 HealthcareAlert 系统
```

2. **持久化警报历史**

当前 `HealthcareMonitoringSystem` 仅维护内存中的警报历史。建议添加持久化支持：

```python
class HealthcareMonitoringSystem:
    def __init__(self, alert_repository=None):
        self.alert_repository = alert_repository
    
    async def process_pose_update(self, room_id: str, pose_data: Dict[str, Any]):
        # ...
        if alert:
            if self.alert_repository:
                await self.alert_repository.save(alert)
```

### 6.4 与项目其他组件的集成建议

1. **与 CSI 数据生成器集成**

使用 `v1/tests/fixtures/csi_data.py` 生成更真实的测试数据：

```python
from tests.fixtures.csi_data import generate_fall_detection_sequence

@pytest.fixture
def fall_csi_sequence():
    """Generate CSI sequence for fall detection."""
    return generate_fall_detection_sequence()
```

2. **与数据库集成**

添加警报持久化到数据库的测试：

```python
@pytest.mark.asyncio
async def test_alert_persistence(self, db_session, patient_monitor):
    """Test that alerts are persisted to database."""
    await patient_monitor.start_monitoring()
    alert = await patient_monitor.process_pose_data(fall_pose_data)
    
    # 验证警报已保存到数据库
    saved_alert = await db_session.get(AlertModel, alert.alert_id)
    assert saved_alert is not None
```

---

## 7. 总结

`test_healthcare_scenario.py` 是 WiFi-DensePose 项目中针对医疗健康场景的重要端到端测试文件。它验证了系统从姿态数据到医疗警报的完整工作流，包括：

1. **跌倒检测**: 通过 bounding box 宽高比识别跌倒状态
2. **异常检测**: 检测长时间不活动和运动不稳定
3. **多患者支持**: 并发监控多名患者
4. **通知升级**: 根据严重程度选择通知渠道
5. **系统弹性**: 在高频更新下保持稳定

该测试文件采用 TDD 方式编写，当前所有测试命名表明它们应该初始失败。在实际功能实现完成后，需要：
- 重命名测试方法移除 `_should_fail_initially` 后缀
- 考虑将 Mock 类替换为与真实服务的集成
- 添加更多边界条件和性能测试

---

*文档结束*
