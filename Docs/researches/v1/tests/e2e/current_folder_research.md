# E2E Tests Research: v1/tests/e2e

## 1. 场景与职责

### 1.1 目录定位
`v1/tests/e2e/` 是 WiFi-DensePose 项目的端到端（End-to-End）测试目录，专注于验证完整业务场景的工作流程，而非单一模块的单元测试。

### 1.2 核心职责
- **业务场景验证**：测试从 CSI 数据采集到姿态估计再到业务告警的完整流程
- **医疗场景模拟**：专门针对医疗跌倒检测场景进行端到端验证
- **系统集成测试**：验证多个子系统协同工作的正确性
- **真实世界模拟**：通过 Mock 对象模拟硬件、网络和外部依赖

### 1.3 测试范围
| 范围类型 | 说明 |
|---------|------|
| 包含 | 完整业务流程、多系统集成、医疗场景 |
| 不包含 | 单一模块单元测试、纯算法测试、性能基准测试 |

---

## 2. 功能点目的

### 2.1 主要测试功能

#### 2.1.1 医疗跌倒检测工作流 (`TestHealthcareFallDetection`)
- **目的**：验证从姿态数据到跌倒告警的完整检测流程
- **核心功能点**：
  - 跌倒检测工作流（`test_fall_detection_workflow_should_fail_initially`）
  - 正常活动监测（`test_normal_activity_monitoring_should_fail_initially`）
  - 长时间静止检测（`test_prolonged_inactivity_detection_should_fail_initially`）
  - 运动不稳定检测（`test_movement_instability_detection_should_fail_initially`）

#### 2.1.2 多患者监测 (`TestHealthcareMultiPatientMonitoring`)
- **目的**：验证系统同时监测多个患者的能力
- **核心功能点**：
  - 并发患者监测（`test_concurrent_patient_monitoring_should_fail_initially`）
  - 告警优先级排序（`test_alert_prioritization_should_fail_initially`）

#### 2.1.3 系统集成测试 (`TestHealthcareSystemIntegration`)
- **目的**：验证完整医疗监控系统的集成
- **核心功能点**：
  - 端到端医疗工作流（`test_end_to_end_healthcare_workflow_should_fail_initially`）
  - 系统弹性测试（`test_healthcare_system_resilience_should_fail_initially`）

### 2.2 测试命名约定
所有测试方法遵循 TDD（测试驱动开发）约定，后缀 `_should_fail_initially` 表明这些测试在实现完成前预期会失败，用于指导开发。

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 告警严重程度枚举
```python
class AlertSeverity(Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"
```

#### 3.1.2 医疗告警数据类
```python
@dataclass
class HealthcareAlert:
    alert_id: str
    timestamp: datetime
    alert_type: str          # "fall_detected", "prolonged_inactivity", "movement_instability"
    severity: AlertSeverity
    patient_id: str
    location: str
    confidence: float
    description: str
    metadata: Dict[str, Any]
```

#### 3.1.3 姿态数据结构（来自 fixtures）
```python
# Pose data structure used in tests
{
    "persons": [
        {
            "person_id": str,
            "confidence": float,
            "bounding_box": {"x": int, "y": int, "width": int, "height": int},
            "activity": str,  # "standing", "walking", "sitting", "fallen"
            "keypoints": List[List[float]]  # 17 keypoints with confidence
        }
    ],
    "zone_summary": Dict[str, int],
    "timestamp": str
}
```

### 3.2 关键 Mock 类实现

#### 3.2.1 MockPatientMonitor
**职责**：模拟患者监测系统的核心逻辑

**关键方法**：
| 方法 | 功能 |
|-----|------|
| `start_monitoring()` | 启动监测，设置状态标志 |
| `stop_monitoring()` | 停止监测 |
| `process_pose_data(pose_data)` | 处理姿态数据，检测异常 |
| `_extract_activity_metrics(pose_data)` | 从姿态提取活动指标 |
| `_detect_anomalies(metrics, pose_data)` | 异常检测算法 |

**跌倒检测算法**：
```python
# 基于边界框几何特征的跌倒检测
if posture == "standing" and "bounding_box" in person:
    bbox = person["bounding_box"]
    width = bbox.get("width", 80)
    height = bbox.get("height", 180)
    
    # Fall detection: if width > height, likely fallen
    if width > height * 1.5:
        posture = "fallen"
```

**活动指标计算**：
```python
# 基于姿态的活动级别映射
posture_activity_map = {
    "fallen": {"activity_level": 0.1, "stability_score": 0.2},
    "walking": {"activity_level": 0.8, "stability_score": 0.7},
    "sitting": {"activity_level": 0.3, "stability_score": 0.9},
    "standing": {"activity_level": 0.5, "stability_score": 0.8}
}
```

#### 3.2.2 MockHealthcareNotificationSystem
**职责**：模拟医疗告警通知系统

**告警升级规则**：
```python
escalation_rules = {
    AlertSeverity.CRITICAL: ["nurse_station", "mobile_app", "sms"],
    AlertSeverity.HIGH: ["nurse_station", "mobile_app"],
    AlertSeverity.MEDIUM: ["nurse_station"],
    AlertSeverity.LOW: ["mobile_app"]
}
```

**模拟网络延迟与故障**：
```python
async def _send_to_channel(self, channel: str, alert: HealthcareAlert) -> bool:
    await asyncio.sleep(0.01)  # 10ms 网络延迟模拟
    
    # 5% 故障率模拟
    if np.random.random() < 0.05:
        return False
    return True
```

### 3.3 测试流程协议

#### 3.3.1 跌倒检测测试流程
```
1. 创建 MockPatientMonitor (patient_001, room_101)
2. 创建 MockHealthcareNotificationSystem
3. 生成跌倒姿态数据 (bounding_box: width=150, height=80)
4. 启动监测 -> start_monitoring()
5. 处理姿态数据 -> process_pose_data()
6. 验证告警生成 -> alert.alert_type == "fall_detected"
7. 验证告警级别 -> alert.severity == AlertSeverity.CRITICAL
8. 发送通知 -> send_alert_notification()
9. 验证统计信息 -> total_alerts == 1
```

#### 3.3.2 并发监测测试流程
```
1. 创建多个 MockPatientMonitor (3个患者)
2. 并发启动所有监测器
3. 生成每个患者的姿态数据
4. 并发处理所有姿态数据 (asyncio.gather)
5. 验证所有监测器状态
6. 验证统计信息完整性
```

### 3.4 依赖模块交互

```
┌─────────────────────────────────────────────────────────────┐
│                    E2E Test Layer                           │
│  ┌─────────────────┐  ┌─────────────────────────────────┐  │
│  │ TestHealthcare  │  │ TestHealthcareMultiPatient      │  │
│  │ FallDetection   │  │ Monitoring                      │  │
│  └────────┬────────┘  └────────┬────────────────────────┘  │
└───────────┼────────────────────┼───────────────────────────┘
            │                    │
            ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│                    Mock Components                          │
│  ┌─────────────────┐  ┌─────────────────────────────────┐  │
│  │ MockPatient     │  │ MockHealthcareNotification      │  │
│  │ Monitor         │  │ System                          │  │
│  └────────┬────────┘  └─────────────────────────────────┘  │
└───────────┼───────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Integration Test Layer                   │
│  (test_pose_pipeline.py, test_full_system_integration.py)  │
└─────────────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Core Implementation                      │
│  ┌─────────┐ ┌──────────┐ ┌─────────────┐ ┌──────────────┐ │
│  │ sensing │ │ models   │ │ core        │ │ api          │ │
│  │ module  │ │ (Dense   │ │ (CSI        │ │ (FastAPI)    │ │
│  │         │ │  Pose)   │ │  Processor) │ │              │ │
│  └─────────┘ └──────────┘ └─────────────┘ └──────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. 关键代码路径与文件引用

### 4.1 E2E 测试文件
| 文件路径 | 行数 | 描述 |
|---------|------|------|
| `v1/tests/e2e/test_healthcare_scenario.py` | 736 | 医疗场景端到端测试 |

### 4.2 相关测试文件
| 文件路径 | 行数 | 描述 |
|---------|------|------|
| `v1/tests/integration/test_pose_pipeline.py` | 577 | 姿态估计管道集成测试 |
| `v1/tests/integration/test_full_system_integration.py` | 447 | 完整系统集成测试 |
| `v1/tests/integration/test_websocket_streaming.py` | 419 | WebSocket 流集成测试 |
| `v1/tests/integration/test_csi_pipeline.py` | 353 | CSI 处理管道集成测试 |
| `v1/tests/integration/test_inference_pipeline.py` | 459 | 推理管道集成测试 |
| `v1/tests/fixtures/csi_data.py` | 487 | CSI 测试数据生成器 |
| `v1/tests/fixtures/api_client.py` | 661 | API 测试客户端 |
| `v1/tests/mocks/hardware_mocks.py` | 712 | 硬件模拟 Mock |
| `v1/tests/unit/test_sensing.py` | 807 | 感知模块单元测试 |

### 4.3 被测实现文件
| 文件路径 | 行数 | 描述 |
|---------|------|------|
| `v1/src/sensing/rssi_collector.py` | 843 | RSSI 数据收集器 |
| `v1/src/sensing/feature_extractor.py` | 331 | 信号特征提取器 |
| `v1/src/sensing/classifier.py` | 201 | 存在/运动分类器 |
| `v1/src/sensing/backend.py` | 165 | 感知后端接口 |

### 4.4 关键代码引用

#### 4.4.1 跌倒检测核心逻辑
```python
# File: v1/tests/e2e/test_healthcare_scenario.py
# Lines: 90-144

def _extract_activity_metrics(self, pose_data: Dict[str, Any]) -> Dict[str, Any]:
    """Extract activity metrics from pose data."""
    persons = pose_data.get("persons", [])
    
    if not persons:
        return {
            "person_count": 0,
            "activity_level": 0.0,
            "posture": "unknown",
            "movement_speed": 0.0,
            "stability_score": 1.0
        }
    
    # Analyze first person (primary patient)
    person = persons[0]
    posture = person.get("activity", "standing")
    
    # Fall detection: if width > height, likely fallen
    if posture == "standing" and "bounding_box" in person:
        bbox = person["bounding_box"]
        width = bbox.get("width", 80)
        height = bbox.get("height", 180)
        
        if width > height * 1.5:
            posture = "fallen"
```

#### 4.4.2 异常检测逻辑
```python
# File: v1/tests/e2e/test_healthcare_scenario.py
# Lines: 146-164

async def _detect_anomalies(self, current_metrics: Dict[str, Any], pose_data: Dict[str, Any]) -> Optional[HealthcareAlert]:
    """Detect health-related anomalies."""
    # Fall detection
    if current_metrics["posture"] == "fallen":
        return await self._generate_fall_alert(current_metrics, pose_data)
    
    # Prolonged inactivity detection
    if len(self.activity_history) >= 10:
        recent_activity = [m["activity_level"] for m in self.activity_history[-10:]]
        avg_activity = np.mean(recent_activity)
        
        if avg_activity < 0.1:  # Very low activity
            return await self._generate_inactivity_alert(current_metrics, pose_data)
    
    # Unusual movement patterns
    if current_metrics["stability_score"] < 0.4:
        return await self._generate_instability_alert(current_metrics, pose_data)
    
    return None
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

#### 5.1.1 Python 标准库
```python
import asyncio
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional
from unittest.mock import AsyncMock, MagicMock, patch
from dataclasses import dataclass
from enum import Enum
import json
```

#### 5.1.2 第三方库
```python
import pytest
import numpy as np
```

### 5.2 项目内部依赖

#### 5.2.1 测试基础设施
| 依赖 | 用途 |
|-----|------|
| `pytest` | 测试框架 |
| `pytest-asyncio` | 异步测试支持 (`@pytest.mark.asyncio`) |

#### 5.2.2 数据生成依赖
E2E 测试使用 `v1/tests/fixtures/` 中的数据生成器：
- `csi_data.CSIDataGenerator` - 生成 CSI 测试数据
- `api_client.MockAPIClient` - 模拟 API 客户端

### 5.3 依赖关系图

```
test_healthcare_scenario.py
    ├── pytest (测试框架)
    ├── numpy (数值计算)
    ├── asyncio (异步测试)
    └── unittest.mock (Mock 对象)
    
    内部依赖:
    ├── v1/tests/fixtures/csi_data.py (数据生成)
    ├── v1/tests/fixtures/api_client.py (API Mock)
    └── v1/tests/mocks/hardware_mocks.py (硬件 Mock)
    
    被测系统:
    ├── v1/src/sensing/* (感知模块)
    ├── v1/src/core/* (核心处理)
    └── v1/src/api/* (API 层)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试实现风险
| 风险 | 严重程度 | 说明 |
|-----|---------|------|
| Mock 与真实实现不一致 | 高 | Mock 类可能无法完全反映真实系统的行为 |
| 测试命名误导 | 中 | `_should_fail_initially` 后缀表明测试可能未完成 |
| 硬编码阈值 | 中 | 跌倒检测阈值 (1.5x) 和告警阈值硬编码 |

#### 6.1.2 代码质量风险
```python
# 硬编码阈值示例 (Line 116-117)
if width > height * 1.5:  # 魔法数字
    posture = "fallen"

# 硬编码历史长度 (Line 153)
if len(self.activity_history) >= 10:  # 魔法数字
```

### 6.2 边界情况

#### 6.2.1 已处理边界
- **空姿态数据**：`persons = []` 时返回默认指标
- **未启动监测**：`is_monitoring = False` 时返回 None
- **并发访问**：使用 asyncio 处理并发监测

#### 6.2.2 未处理边界
- **姿态数据格式错误**：未验证 keypoints 长度
- **时间戳异常**：未处理乱序或未来时间戳
- **极端边界框值**：未验证 width/height 为负数或零的情况

### 6.3 改进建议

#### 6.3.1 代码改进
```python
# 建议：提取配置常量
class MonitoringConfig:
    FALL_DETECTION_RATIO = 1.5
    INACTIVITY_SAMPLE_THRESHOLD = 10
    INACTIVITY_LEVEL_THRESHOLD = 0.1
    INSTABILITY_SCORE_THRESHOLD = 0.4
    ACTIVITY_HISTORY_MAX_SIZE = 100
    NOTIFICATION_FAILURE_RATE = 0.05
```

#### 6.3.2 测试改进
1. **参数化测试**：使用 `@pytest.mark.parametrize` 测试不同阈值
2. **边界测试**：添加极端值测试用例
3. **性能测试**：添加响应时间基准测试
4. **模糊测试**：使用随机姿态数据进行鲁棒性测试

#### 6.3.3 架构改进
```python
# 建议：引入配置注入
class MockPatientMonitor:
    def __init__(self, patient_id: str, room_id: str, config: Optional[MonitoringConfig] = None):
        self.config = config or MonitoringConfig()
        # ...
```

### 6.4 与真实系统的差距

| 方面 | Mock 实现 | 真实系统需求 |
|-----|----------|-------------|
| 姿态检测 | 基于边界框几何 | 需要 DensePose 模型推理 |
| CSI 处理 | 模拟数据 | 需要真实 CSI 提取和处理 |
| 网络延迟 | 固定 10ms | 真实网络延迟分布 |
| 告警通知 | 5% 故障率 | 真实通知服务集成 |

### 6.5 测试覆盖率建议

建议添加以下测试场景：
1. **故障恢复测试**：模拟系统崩溃后恢复
2. **网络分区测试**：模拟网络中断场景
3. **数据丢失测试**：模拟部分数据丢失
4. **高负载测试**：模拟 100+ 患者同时监测
5. **时序测试**：验证时间戳处理正确性

---

## 7. 总结

`v1/tests/e2e/test_healthcare_scenario.py` 是 WiFi-DensePose 项目的核心端到端测试文件，专注于医疗跌倒检测场景。它通过 Mock 对象模拟完整的医疗监测系统，包括患者监测、异常检测和告警通知。

**关键特点**：
- 采用 TDD 开发模式，测试方法命名包含 `_should_fail_initially`
- 使用 asyncio 支持并发测试
- 实现了基于几何特征的简单跌倒检测算法
- 包含多患者并发监测测试

**主要限制**：
- Mock 实现与真实系统存在差距
- 硬编码阈值缺乏配置性
- 边界情况处理不够完善

**建议优先级**：
1. 高：提取配置常量，提高可测试性
2. 中：添加边界情况测试
3. 低：优化 Mock 实现，更接近真实系统
