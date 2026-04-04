# v1/tests/e2e 深度研究文档

## 研究概述

**研究目标**: `v1/tests/e2e` 目录下的端到端测试代码  
**研究范围**: 代码、脚本、配置、测试及必要实现上下文  
**执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/e2e/` 是 WiFi-DensePose 项目的端到端（End-to-End）测试目录，专注于**医疗健康场景**的完整工作流验证。该目录与以下测试层级形成完整的测试金字塔：

```
v1/tests/
├── e2e/                    # 端到端测试（本研究目标）
│   └── test_healthcare_scenario.py
├── integration/            # 集成测试
│   ├── test_full_system_integration.py
│   ├── test_pose_pipeline.py
│   ├── test_csi_pipeline.py
│   └── ...
├── unit/                   # 单元测试
│   ├── test_csi_extractor.py
│   ├── test_pose_service.py
│   └── ...
├── fixtures/               # 测试夹具
│   ├── api_client.py
│   └── csi_data.py
├── mocks/                  # 模拟对象
│   └── hardware_mocks.py
└── performance/            # 性能测试
    └── test_api_throughput.py
```

### 1.2 核心职责

| 职责维度 | 描述 |
|---------|------|
| **场景覆盖** | 医疗跌倒检测场景的完整工作流验证 |
| **数据流验证** | CSI数据 → 姿态估计 → 异常检测 → 告警通知 全链路 |
| **并发测试** | 多患者并发监控、告警优先级处理 |
| **系统韧性** | 高负载下的系统稳定性验证 |
| **集成边界** | 与通知系统、监控系统的交互验证 |

### 1.3 测试哲学

该目录采用 **"should_fail_initially"** 的测试命名约定，表明这些测试是**TDD（测试驱动开发）** 的占位符，预期在初始阶段失败，随着功能实现逐步通过。

---

## 2. 功能点目的

### 2.1 医疗跌倒检测场景

```python
# 核心测试类: TestHealthcareFallDetection
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 300-461)
```

| 功能点 | 目的 | 关键测试方法 |
|-------|------|-------------|
| **跌倒检测工作流** | 验证从CSI数据到跌倒告警的完整流程 | `test_fall_detection_workflow_should_fail_initially` |
| **正常活动监控** | 确保正常活动不产生误报 | `test_normal_activity_monitoring_should_fail_initially` |
| **长时间静止检测** | 检测患者长时间无活动（可能昏迷） | `test_prolonged_inactivity_detection_should_fail_initially` |
| **运动不稳定检测** | 检测行走不稳等异常运动模式 | `test_movement_instability_detection_should_fail_initially` |

### 2.2 多患者监控场景

```python
# 核心测试类: TestHealthcareMultiPatientMonitoring
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 463-591)
```

| 功能点 | 目的 |
|-------|------|
| **并发患者监控** | 验证多患者同时监控的并发处理能力 |
| **告警优先级** | 确保CRITICAL级别告警优先通知多渠道 |

### 2.3 系统集成场景

```python
# 核心测试类: TestHealthcareSystemIntegration
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 593-736)
```

| 功能点 | 目的 |
|-------|------|
| **端到端医疗工作流** | 验证完整的患者-房间-告警-通知链路 |
| **系统韧性** | 高频率数据更新下的系统稳定性（50次/秒） |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 告警严重级别枚举

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 18-24)

class AlertSeverity(Enum):
    """Alert severity levels."""
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"
```

#### 3.1.2 医疗告警数据类

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 26-38)

@dataclass
class HealthcareAlert:
    """Healthcare alert data structure."""
    alert_id: str                    # 格式: {type}_{patient_id}_{timestamp}
    timestamp: datetime
    alert_type: str                  # fall_detected | prolonged_inactivity | movement_instability
    severity: AlertSeverity
    patient_id: str
    location: str                    # 房间ID
    confidence: float
    description: str
    metadata: Dict[str, Any]         # 包含姿态数据、稳定性评分等
```

#### 3.1.3 活动指标结构

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 90-144)

# _extract_activity_metrics 返回结构:
{
    "person_count": int,           # 检测到的人数
    "activity_level": float,       # 0.0-1.0 活动强度
    "posture": str,                # standing | walking | sitting | fallen | unknown
    "movement_speed": float,       # 移动速度估算
    "stability_score": float,      # 0.0-1.0 稳定性评分
    "confidence": float            # 检测置信度
}
```

### 3.2 关键流程实现

#### 3.2.1 姿态数据到活动指标转换

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 90-144)

def _extract_activity_metrics(self, pose_data: Dict[str, Any]) -> Dict[str, Any]:
    """Extract activity metrics from pose data."""
    # 1. 提取人员列表
    persons = pose_data.get("persons", [])
    
    # 2. 分析主患者（第一人）
    person = persons[0]
    posture = person.get("activity", "standing")
    
    # 3. 基于边界框的跌倒检测算法
    if posture == "standing" and "bounding_box" in person:
        bbox = person["bounding_box"]
        width = bbox.get("width", 80)
        height = bbox.get("height", 180)
        
        # 关键算法: 宽度 > 高度*1.5 判定为跌倒
        if width > height * 1.5:
            posture = "fallen"
    
    # 4. 根据姿态映射活动指标
    if posture == "fallen":
        activity_level = 0.1
        stability_score = 0.2
    elif posture == "walking":
        activity_level = 0.8
        stability_score = 0.7
    # ... 其他姿态映射
```

#### 3.2.2 异常检测流程

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 146-164)

async def _detect_anomalies(self, current_metrics: Dict[str, Any], pose_data: Dict[str, Any]) -> Optional[HealthcareAlert]:
    """Detect health-related anomalies."""
    # 1. 跌倒检测（最高优先级）
    if current_metrics["posture"] == "fallen":
        return await self._generate_fall_alert(current_metrics, pose_data)
    
    # 2. 长时间静止检测（需10个样本历史）
    if len(self.activity_history) >= 10:
        recent_activity = [m["activity_level"] for m in self.activity_history[-10:]]
        avg_activity = np.mean(recent_activity)
        
        if avg_activity < 0.1:  # 平均活动强度 < 0.1
            return await self._generate_inactivity_alert(current_metrics, pose_data)
    
    # 3. 运动不稳定检测
    if current_metrics["stability_score"] < 0.4:
        return await self._generate_instability_alert(current_metrics, pose_data)
    
    return None
```

#### 3.2.3 通知升级规则

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 247-252)

self.escalation_rules = {
    AlertSeverity.CRITICAL: ["nurse_station", "mobile_app", "sms"],
    AlertSeverity.HIGH: ["nurse_station", "mobile_app"],
    AlertSeverity.MEDIUM: ["nurse_station"],
    AlertSeverity.LOW: ["mobile_app"]
}

# 通知渠道配置
self.notification_channels = {
    "nurse_station": True,
    "mobile_app": True,
    "email": True,
    "sms": False  # SMS默认关闭
}
```

### 3.3 模拟系统实现

#### 3.3.1 MockPatientMonitor 架构

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 40-234)

class MockPatientMonitor:
    """Mock patient monitoring system."""
    
    # 状态属性
    - patient_id: str              # 患者标识
    - room_id: str                 # 房间标识
    - is_monitoring: bool          # 监控状态
    - activity_history: List       # 活动历史（最大100条）
    - alerts_generated: List       # 生成的告警列表
    - fall_detection_enabled: bool # 跌倒检测开关
    - sensitivity_level: str       # 灵敏度级别
    
    # 核心方法
    - start_monitoring() -> bool
    - stop_monitoring() -> bool
    - process_pose_data(pose_data) -> Optional[HealthcareAlert]
    - _extract_activity_metrics(pose_data) -> Dict
    - _detect_anomalies(metrics, pose_data) -> Optional[HealthcareAlert]
    - get_monitoring_stats() -> Dict
```

#### 3.3.2 MockHealthcareNotificationSystem 架构

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 236-298)

class MockHealthcareNotificationSystem:
    """Mock healthcare notification system."""
    
    # 核心方法
    - send_alert_notification(alert) -> Dict[str, bool]
    - _send_to_channel(channel, alert) -> bool  # 模拟5%失败率
    - get_notification_stats() -> Dict
```

### 3.4 测试数据协议

#### 3.4.1 跌倒姿态数据格式

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 314-328)

fall_pose_data = {
    "persons": [
        {
            "person_id": "patient_001",
            "confidence": 0.92,
            "bounding_box": {
                "x": 200, 
                "y": 400, 
                "width": 150,   # 宽度 > 高度
                "height": 80    # 水平姿态
            },
            "activity": "fallen",
            "keypoints": [[x, y, 0.8] for x, y in zip(range(17), range(17))]
        }
    ],
    "zone_summary": {"room_101": 1},
    "timestamp": datetime.utcnow().isoformat()
}
```

#### 3.4.2 正常姿态数据格式

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 330-346)

normal_pose_data = {
    "persons": [
        {
            "person_id": "patient_001",
            "confidence": 0.88,
            "bounding_box": {
                "x": 200, 
                "y": 150, 
                "width": 80,    # 宽度 < 高度
                "height": 180   # 垂直姿态
            },
            "activity": "standing",
            "keypoints": [[x, y, 0.9] for x, y in zip(range(17), range(17))]
        }
    ],
    "zone_summary": {"room_101": 1},
    "timestamp": datetime.utcnow().isoformat()
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 被测系统（SUT）代码路径

| 测试目标 | 实现文件 | 关键类/函数 |
|---------|---------|------------|
| 姿态服务 | `v1/src/services/pose_service.py` | `PoseService.estimate_poses()` |
| CSI处理 | `v1/src/core/csi_processor.py` | `CSIProcessor.process_csi_data()` |
| 姿态生成器 | `v1/src/testing/mock_pose_generator.py` | `generate_mock_poses()` |
| CSI生成器 | `v1/src/testing/mock_csi_generator.py` | `MockCSIGenerator.generate()` |
| API路由 | `v1/src/api/routers/pose.py` | `/current`, `/analyze` 端点 |

### 4.2 测试基础设施

| 组件 | 文件路径 | 用途 |
|-----|---------|------|
| API测试客户端 | `v1/tests/fixtures/api_client.py` | HTTP/WebSocket模拟客户端 |
| CSI数据生成 | `v1/tests/fixtures/csi_data.py` | 真实感CSI数据生成 |
| 硬件模拟 | `v1/tests/mocks/hardware_mocks.py` | 路由器/传感器模拟 |

### 4.3 代码引用关系图

```
v1/tests/e2e/test_healthcare_scenario.py
    ├── MockPatientMonitor (lines 40-234)
    │   └── 模拟患者监控系统
    ├── MockHealthcareNotificationSystem (lines 236-298)
    │   └── 模拟医疗通知系统
    ├── TestHealthcareFallDetection (lines 300-461)
    │   └── 跌倒检测测试用例
    ├── TestHealthcareMultiPatientMonitoring (lines 463-591)
    │   └── 多患者监控测试用例
    └── TestHealthcareSystemIntegration (lines 593-736)
        └── 系统集成测试用例

依赖的上游代码:
    ├── v1/src/services/pose_service.py
    │   └── PoseService (生产代码)
    ├── v1/src/testing/mock_pose_generator.py
    │   └── generate_mock_poses() (测试辅助)
    └── v1/tests/fixtures/csi_data.py
        └── CSIDataGenerator (测试数据)
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```python
# 文件: v1/tests/e2e/test_healthcare_scenario.py (lines 1-16)

import pytest           # 测试框架
import asyncio          # 异步测试
import numpy as np      # 数值计算（活动历史均值计算）
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional
from unittest.mock import AsyncMock, MagicMock, patch
import json
from dataclasses import dataclass
from enum import Enum
```

### 5.2 上游系统依赖

| 依赖系统 | 交互方式 | 模拟策略 |
|---------|---------|---------|
| **姿态估计服务** | `pose_service.estimate_poses()` | 使用MockPatientMonitor模拟 |
| **CSI数据流** | CSI数据格式字典 | 使用fixtures/csi_data.py生成 |
| **通知系统** | 告警发送接口 | 使用MockHealthcareNotificationSystem模拟 |
| **数据库** | 历史数据查询 | 使用内存列表(activity_history)模拟 |

### 5.3 测试夹具依赖

```python
# 测试夹具定义 (lines 303-346)

@pytest.fixture
def patient_monitor():
    """Create patient monitor."""
    return MockPatientMonitor("patient_001", "room_101")

@pytest.fixture
def fall_pose_data():
    """Create pose data indicating a fall."""
    return {...}

@pytest.fixture
def normal_pose_data():
    """Create normal pose data."""
    return {...}
```

### 5.4 与集成测试的关系

```
集成测试 (test_pose_pipeline.py)
    ├── MockCSIProcessor
    ├── MockPoseEstimator
    └── MockZoneManager
            ↓ 调用
E2E测试 (test_healthcare_scenario.py)
    ├── MockPatientMonitor (更高层抽象)
    └── MockHealthcareNotificationSystem (新增通知层)
```

E2E测试在集成测试基础上增加了**业务逻辑层**（医疗场景）和**通知层**的验证。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试实现风险

| 风险点 | 严重程度 | 描述 |
|-------|---------|------|
| **随机性依赖** | 中 | 使用`np.random.random()`模拟通知失败(5%)，可能导致测试不稳定 |
| **硬编码阈值** | 中 | 跌倒检测阈值`width > height * 1.5`、静止检测`avg_activity < 0.1`等硬编码 |
| **历史记录溢出** | 低 | activity_history最大100条，但无持久化机制验证 |
| **时区处理** | 低 | 混用`datetime.utcnow()`和`datetime.now()` |

#### 6.1.2 代码结构风险

```python
# 风险代码示例 (line 116-117)
# 硬编码的跌倒检测算法，无配置化
if width > height * 1.5:
    posture = "fallen"

# 风险代码示例 (line 280-281)
# 随机失败可能导致测试不稳定
if np.random.random() < 0.05:  # 5% failure rate
    return False
```

### 6.2 边界情况

| 边界场景 | 当前处理 | 潜在问题 |
|---------|---------|---------|
| **空人员列表** | 返回零活动指标 | 未区分"空房间"和"检测失败" |
| **高并发告警** | 简单列表追加 | 无告警去重机制 |
| **通知全部失败** | 返回失败结果 | 无重试机制验证 |
| **监控状态竞态** | 简单布尔检查 | 非原子操作 |

### 6.3 改进建议

#### 6.3.1 测试稳定性改进

```python
# 建议: 使用固定种子或确定性模拟
class MockHealthcareNotificationSystem:
    def __init__(self, seed: Optional[int] = None):
        self._rng = np.random.RandomState(seed)  # 可重现的随机
        
    async def _send_to_channel(self, channel: str, alert: HealthcareAlert) -> bool:
        # 确定性失败模拟
        failure_probability = self._get_failure_probability(alert.severity)
        return self._rng.random() >= failure_probability
```

#### 6.3.2 配置化阈值

```python
# 建议: 提取配置参数
@dataclass
class PatientMonitorConfig:
    fall_detection_ratio: float = 1.5
    inactivity_sample_count: int = 10
    inactivity_threshold: float = 0.1
    instability_threshold: float = 0.4
    max_history_size: int = 100
    notification_failure_rate: float = 0.05
```

#### 6.3.3 增加边界测试

```python
# 建议增加的测试用例

async def test_empty_room_monitoring(self, patient_monitor):
    """Test monitoring when no person is detected."""
    await patient_monitor.start_monitoring()
    
    empty_pose_data = {"persons": [], "zone_summary": {}}
    alert = await patient_monitor.process_pose_data(empty_pose_data)
    
    # 应记录零活动，但不立即告警
    assert patient_monitor.activity_history[-1]["person_count"] == 0

async def test_alert_deduplication(self, patient_monitor):
    """Test that duplicate alerts are suppressed."""
    # 连续相同姿态不应产生重复告警
```

#### 6.3.4 与生产代码对齐

```python
# 当前测试使用的姿态数据结构
# 与生产代码 v1/src/services/pose_service.py 对比

# 测试代码 (test_healthcare_scenario.py)
person = {
    "person_id": "patient_001",
    "confidence": 0.92,
    "bounding_box": {"x": 200, "y": 400, "width": 150, "height": 80},
    "activity": "fallen",
    "keypoints": [...]
}

# 生产代码 (pose_service.py lines 544-562)
person = {
    "person_id": str(pose["person_id"]),
    "confidence": pose["confidence"],
    "bounding_box": pose["bounding_box"],
    "zone_id": zone_ids[0] if zone_ids else "zone_1",
    "activity": pose["activity"],
    "timestamp": ...,
    "keypoints": pose["keypoints"]  # 可选
}
```

**建议**: 统一使用Pydantic模型定义数据结构，确保测试与生产代码一致。

### 6.4 测试覆盖率缺口

| 缺口 | 建议补充 |
|-----|---------|
| 无真实CSI数据流测试 | 增加与`v1/tests/fixtures/csi_data.py`的集成 |
| 无WebSocket通知测试 | 增加与`v1/tests/fixtures/api_client.py:MockWebSocketClient`的集成 |
| 无时序数据测试 | 增加连续时间序列的姿态变化检测 |
| 无配置热更新测试 | 验证监控参数动态调整 |

---

## 7. 附录

### 7.1 测试执行命令

```bash
# 执行E2E测试
cd /home/sansha/Github/RuView/v1
pytest tests/e2e/test_healthcare_scenario.py -v

# 执行特定测试类
pytest tests/e2e/test_healthcare_scenario.py::TestHealthcareFallDetection -v

# 执行带标记的测试
pytest tests/e2e/ -m "e2e" -v
```

### 7.2 相关文档索引

| 文档 | 路径 |
|-----|------|
| 测试夹具 - API客户端 | `v1/tests/fixtures/api_client.py` |
| 测试夹具 - CSI数据 | `v1/tests/fixtures/csi_data.py` |
| 硬件模拟 | `v1/tests/mocks/hardware_mocks.py` |
| 姿态服务 | `v1/src/services/pose_service.py` |
| 姿态生成器 | `v1/src/testing/mock_pose_generator.py` |
| API路由 | `v1/src/api/routers/pose.py` |

### 7.3 代码统计

| 指标 | 数值 |
|-----|------|
| 测试文件行数 | 736 行 |
| 核心Mock类 | 2 个 (MockPatientMonitor, MockHealthcareNotificationSystem) |
| 测试类 | 3 个 |
| 测试方法 | 9 个 |
| 辅助数据结构 | 2 个 (AlertSeverity, HealthcareAlert) |

---

*文档生成时间: 2026-04-05*  
*研究执行器: kimi (k2p5)*
