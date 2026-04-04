# v1/tests/e2e 目录深度研究文档

> **研究范围**: WiFi-DensePose 项目 v1/tests/e2e 端到端测试目录
> **研究日期**: 2026-04-05
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/e2e/` 是 WiFi-DensePose 项目的**端到端（End-to-End）测试目录**，负责验证从 CSI（Channel State Information）数据采集到姿态估计输出的完整业务流程。该目录位于测试架构的最高层，模拟真实用户场景和业务流程。

### 1.2 核心职责

| 职责维度 | 具体描述 |
|---------|---------|
| **业务场景验证** | 模拟真实应用场景（如医疗跌倒检测），验证完整业务流程 |
| **系统集成测试** | 验证多个子系统（CSI采集→处理→姿态估计→告警）的协同工作 |
| **数据流验证** | 确保数据在各组件间正确流转和转换 |
| **异常场景覆盖** | 测试异常检测、告警触发、通知分发等边界情况 |
| **性能基准** | 建立端到端性能基准（响应时间、吞吐量） |

### 1.3 测试分层架构中的位置

```
v1/tests/
├── e2e/                    ← 端到端测试（本目录）- 业务场景级
│   └── test_healthcare_scenario.py
├── integration/            ← 集成测试 - 组件交互级
│   ├── test_full_system_integration.py
│   ├── test_pose_pipeline.py
│   └── ...
├── unit/                   ← 单元测试 - 函数/类级
│   ├── test_csi_processor.py
│   ├── test_densepose_head.py
│   └── ...
├── fixtures/               ← 测试夹具/工具
│   ├── api_client.py
│   └── csi_data.py
├── mocks/                  ← 模拟对象
│   └── hardware_mocks.py
└── performance/            ← 性能测试
    └── test_api_throughput.py
```

---

## 2. 功能点目的

### 2.1 主要测试文件功能

#### `test_healthcare_scenario.py` - 医疗跌倒检测场景测试

该文件是 e2e 目录的唯一核心测试文件，专注于**医疗监护场景**的端到端验证：

| 测试类 | 功能目的 |
|-------|---------|
| `TestHealthcareFallDetection` | 验证单人跌倒检测完整流程 |
| `TestHealthcareMultiPatientMonitoring` | 验证多患者并发监控场景 |
| `TestHealthcareSystemIntegration` | 验证完整医疗系统集成 |

**核心测试场景**：
1. **跌倒检测工作流** - 从姿态数据输入到告警生成的完整链路
2. **正常活动监控** - 确保正常活动不误触发告警
3. **长时间无活动检测** - 检测患者长时间静止状态
4. **运动不稳定检测** - 检测异常运动模式
5. **多患者并发监控** - 同时监控多个房间/患者
6. **告警优先级** - 不同严重程度告警的分级处理
7. **系统弹性** - 高频率数据更新下的系统稳定性

### 2.2 模拟组件功能

#### `MockPatientMonitor` - 患者监控模拟器

```python
# 核心功能
- start_monitoring() / stop_monitoring()  # 启停监控
- process_pose_data(pose_data)            # 处理姿态数据
- _extract_activity_metrics()             # 提取活动指标
- _detect_anomalies()                     # 异常检测（跌倒/无活动/不稳定）
- _generate_*_alert()                     # 生成各类告警
```

**异常检测逻辑**：
- **跌倒检测**: 通过 `width > height * 1.5` 或 `activity == "fallen"` 判断
- **无活动检测**: 连续10帧 `activity_level < 0.1` 触发
- **不稳定检测**: `stability_score < 0.4` 触发

#### `MockHealthcareNotificationSystem` - 医疗通知系统模拟器

```python
# 核心功能
- send_alert_notification(alert)          # 发送告警通知
- escalation_rules                        # 分级通知规则
#   CRITICAL → nurse_station + mobile_app + sms
#   HIGH     → nurse_station + mobile_app
#   MEDIUM   → nurse_station
#   LOW      → mobile_app
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 告警数据结构 (`HealthcareAlert`)

```python
@dataclass
class HealthcareAlert:
    alert_id: str           # 格式: "{type}_{patient_id}_{timestamp}"
    timestamp: datetime     # UTC时间戳
    alert_type: str         # "fall_detected" | "prolonged_inactivity" | "movement_instability"
    severity: AlertSeverity # LOW | MEDIUM | HIGH | CRITICAL
    patient_id: str         # 患者标识
    location: str           # 房间号
    confidence: float       # 置信度 (0.0-1.0)
    description: str        # 告警描述
    metadata: Dict[str, Any] # 附加数据（姿态数据、稳定性分数等）
```

#### 姿态数据输入格式

```python
{
    "persons": [
        {
            "person_id": str,
            "confidence": float,           # 检测置信度
            "bounding_box": {              # 边界框
                "x": float, "y": float,
                "width": float, "height": float
            },
            "activity": str,               # "standing" | "walking" | "sitting" | "fallen"
            "keypoints": [[x, y, conf], ...]  # 17个关键点(COCO格式)
        }
    ],
    "zone_summary": Dict[str, int],        # 各区域人数统计
    "timestamp": str                       # ISO格式时间戳
}
```

### 3.2 关键处理流程

#### 跌倒检测算法流程

```
1. 输入: pose_data (包含persons列表)
2. 提取活动指标 (_extract_activity_metrics):
   - 分析第一个人（主患者）的姿态
   - 如果 activity == "fallen" 或 width > height * 1.5 → posture = "fallen"
   - 根据 posture 计算 activity_level, movement_speed, stability_score
3. 异常检测 (_detect_anomalies):
   - 如果 posture == "fallen" → 生成 CRITICAL 级跌倒告警
   - 如果连续10帧 activity_level < 0.1 → 生成 MEDIUM 级无活动告警
   - 如果 stability_score < 0.4 → 生成 HIGH 级不稳定告警
4. 告警生成与通知分发
```

#### 活动指标计算规则

| 姿态 | activity_level | movement_speed | stability_score |
|-----|---------------|----------------|-----------------|
| fallen | 0.1 | 0.0 | 0.2 |
| walking | 0.8 | 1.5 | 0.7 |
| sitting | 0.3 | 0.1 | 0.9 |
| standing | 0.5 | 0.2 | 0.8 |

### 3.3 测试夹具依赖

#### 来自 `v1/tests/fixtures/` 的依赖

| 夹具文件 | 提供的功能 | 在e2e中的使用 |
|---------|-----------|--------------|
| `api_client.py` | `MockAPIClient`, `MockWebSocketClient`, `APITestClient` | HTTP/WebSocket通信模拟 |
| `csi_data.py` | `CSIDataGenerator` | CSI测试数据生成 |

#### 来自 `v1/tests/mocks/` 的依赖

| 模拟文件 | 提供的功能 | 在e2e中的使用 |
|---------|-----------|--------------|
| `hardware_mocks.py` | `MockWiFiRouter`, `MockRouterNetwork`, `MockSensorArray` | 硬件设备模拟 |

---

## 4. 关键代码路径与文件引用

### 4.1 被测系统代码路径

```
v1/src/
├── core/
│   ├── csi_processor.py          # CSI数据处理核心
│   └── phase_sanitizer.py        # 相位数据清洗
├── models/
│   ├── densepose_head.py         # DensePose姿态估计模型
│   └── modality_translation.py   # CSI到视觉特征转换
├── services/
│   └── pose_service.py           # 姿态估计服务
├── hardware/
│   └── csi_extractor.py          # CSI数据采集
└── testing/
    └── mock_pose_generator.py    # 模拟姿态数据生成
```

### 4.2 测试文件内部结构

```
v1/tests/e2e/test_healthcare_scenario.py (736 lines)
├── 类定义
│   ├── AlertSeverity (Enum)              # 告警级别枚举
│   ├── HealthcareAlert (dataclass)       # 告警数据结构
│   ├── MockPatientMonitor                # 患者监控模拟器 (194 lines)
│   ├── MockHealthcareNotificationSystem  # 通知系统模拟器 (62 lines)
│   ├── TestHealthcareFallDetection       # 跌倒检测测试类 (114 lines)
│   ├── TestHealthcareMultiPatientMonitoring  # 多患者测试类 (128 lines)
│   └── TestHealthcareSystemIntegration   # 系统集成测试类 (140 lines)
└── 测试方法 (共11个测试用例)
    ├── test_fall_detection_workflow_should_fail_initially
    ├── test_normal_activity_monitoring_should_fail_initially
    ├── test_prolonged_inactivity_detection_should_fail_initially
    ├── test_movement_instability_detection_should_fail_initially
    ├── test_concurrent_patient_monitoring_should_fail_initially
    ├── test_alert_prioritization_should_fail_initially
    ├── test_end_to_end_healthcare_workflow_should_fail_initially
    └── test_healthcare_system_resilience_should_fail_initially
```

### 4.3 测试命名约定分析

所有测试方法均以 `_should_fail_initially` 结尾，这表明：
- 这些测试采用 **TDD（测试驱动开发）** 模式编写
- 测试最初设计为失败，随着功能实现逐步通过
- 当前状态：需要验证测试是否已通过或仍处于失败状态

---

## 5. 依赖与外部交互

### 5.1 直接依赖的Python包

```python
# 标准库
import asyncio
import numpy as np
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional
from unittest.mock import AsyncMock, MagicMock, patch
import json
from dataclasses import dataclass
from enum import Enum

# 第三方库 (通过fixtures间接使用)
import aiohttp          # api_client.py
import websockets       # api_client.py
import jwt              # api_client.py
import pytest           # 测试框架
```

### 5.2 与上游组件的交互

```
┌─────────────────────────────────────────────────────────────────┐
│                      E2E Test Layer                              │
│              (test_healthcare_scenario.py)                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Integration Test Layer                        │
│  test_full_system_integration.py  test_pose_pipeline.py         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Service Layer                               │
│  pose_service.py  orchestrator.py  stream_service.py            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Core Processing Layer                       │
│  csi_processor.py  phase_sanitizer.py  router_interface.py      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Hardware/Model Layer                        │
│  csi_extractor.py  densepose_head.py  modality_translation.py   │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 配置依赖

通过 `v1/src/config/settings.py` 获取配置：

| 配置项 | 用途 | 默认值 |
|-------|------|-------|
| `mock_pose_data` | 是否使用模拟姿态数据 | False |
| `pose_confidence_threshold` | 姿态检测置信度阈值 | 0.5 |
| `pose_max_persons` | 最大检测人数 | 10 |
| `csi_sampling_rate` | CSI采样率 | 1000 Hz |
| `csi_window_size` | 处理窗口大小 | 512 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 风险1: 测试命名与实际状态不一致

**问题**: 所有测试方法以 `_should_fail_initially` 结尾，但无法确定当前实际状态。

**影响**: 可能导致误判测试覆盖率或功能完成度。

**建议**: 
```python
# 移除 "_should_fail_initially" 后缀，改用描述性命名
test_fall_detection_workflow → test_fall_detection_workflow_completes_successfully
# 或添加明确的测试状态标记
@pytest.mark.expected_failure  # 如果确实应该失败
```

#### 风险2: 模拟数据与真实数据差距

**问题**: `MockPatientMonitor` 使用简化的跌倒检测逻辑（`width > height * 1.5`），与真实DensePose模型输出可能有差异。

**影响**: 测试通过不代表真实场景工作正常。

**建议**: 
- 添加与真实 `pose_service.py` 的集成测试
- 使用 `mock_pose_generator.py` 生成更真实的模拟数据

#### 风险3: 缺少真实CSI数据流测试

**问题**: e2e测试完全基于模拟数据，未验证真实CSI数据流。

**影响**: 无法发现硬件接口、数据解析等实际问题。

**建议**: 
- 添加与 `csi_extractor.py` 的集成测试
- 使用 `CSIDataGenerator` (fixtures/csi_data.py) 生成更真实的CSI模式

#### 风险4: 单文件承载过多测试类

**问题**: 736行的单文件包含3个测试类，维护成本较高。

**建议**: 
```
v1/tests/e2e/
├── test_healthcare_fall_detection.py      # TestHealthcareFallDetection
├── test_healthcare_multi_patient.py       # TestHealthcareMultiPatientMonitoring
├── test_healthcare_system_integration.py  # TestHealthcareSystemIntegration
└── conftest.py                            # 共享fixture
```

### 6.2 边界情况分析

| 边界场景 | 当前处理 | 潜在问题 |
|---------|---------|---------|
| 空persons列表 | 返回零活动指标 | 可能误判为无活动告警 |
| 极高频率更新(50Hz) | 简单循环处理 | 无流量控制或背压机制 |
| 通知渠道全部失败 | 静默忽略 | 告警丢失风险 |
| 并发患者监控 | asyncio.gather | 无资源限制，可能OOM |

### 6.3 改进建议

#### 建议1: 增强测试数据真实性

```python
# 当前: 简单的随机数据
# 改进: 使用 fixtures/csi_data.py 中的 CSIDataGenerator
from tests.fixtures.csi_data import CSIDataGenerator, generate_fall_detection_sequence

@pytest.fixture
def realistic_fall_sequence():
    """生成真实的跌倒检测CSI序列"""
    return generate_fall_detection_sequence()
```

#### 建议2: 添加性能基准测试

```python
@pytest.mark.performance
async def test_fall_detection_latency(self, patient_monitor):
    """测试跌倒检测端到端延迟"""
    import time
    start = time.perf_counter()
    await patient_monitor.process_pose_data(fall_pose_data)
    latency = time.perf_counter() - start
    assert latency < 0.1  # 100ms SLA
```

#### 建议3: 添加混沌测试

```python
@pytest.mark.chaos
async def test_notification_system_partial_failure(self):
    """测试部分通知渠道失败时的容错"""
    notification_system.notification_channels["nurse_station"] = False
    # 验证其他渠道仍能工作
```

#### 建议4: 与真实服务集成

```python
# 添加标记区分模拟/真实测试
@pytest.mark.mock
class TestHealthcareWithMocks:
    """使用模拟数据的测试"""
    pass

@pytest.mark.integration
@pytest.mark.skipif(not os.getenv("REAL_HARDWARE"), reason="需要真实硬件")
class TestHealthcareWithRealHardware:
    """使用真实硬件的测试"""
    pass
```

### 6.4 测试覆盖建议

当前e2e测试缺少以下场景的覆盖：

1. **长时间运行稳定性** - 24小时连续运行测试
2. **数据持久化验证** - 告警历史记录存储/查询
3. **配置热更新** - 运行时调整检测灵敏度
4. **多房间联动** - 跨房间患者追踪
5. **告警抑制** - 重复告警去重机制

---

## 7. 附录

### 7.1 相关文件索引

| 路径 | 类型 | 描述 |
|-----|------|------|
| `v1/tests/e2e/test_healthcare_scenario.py` | 测试文件 | 本目录唯一核心测试文件 |
| `v1/tests/fixtures/api_client.py` | 夹具 | HTTP/WebSocket测试客户端 |
| `v1/tests/fixtures/csi_data.py` | 夹具 | CSI数据生成器 |
| `v1/tests/mocks/hardware_mocks.py` | 模拟 | 硬件设备模拟 |
| `v1/src/services/pose_service.py` | 被测代码 | 姿态估计服务 |
| `v1/src/core/csi_processor.py` | 被测代码 | CSI处理器 |
| `v1/src/models/densepose_head.py` | 被测代码 | DensePose模型 |
| `v1/src/testing/mock_pose_generator.py` | 工具 | 模拟姿态数据生成 |

### 7.2 测试执行命令参考

```bash
# 执行所有e2e测试
cd v1 && python -m pytest tests/e2e/ -v

# 执行特定测试类
python -m pytest tests/e2e/test_healthcare_scenario.py::TestHealthcareFallDetection -v

# 执行带标记的测试
python -m pytest tests/e2e/ -m "not expected_failure" -v

# 生成覆盖率报告
python -m pytest tests/e2e/ --cov=src --cov-report=html
```

---

*文档生成完成 - 共分析 1 个核心测试文件、3 个支撑夹具/模拟文件、6 个被测系统文件*
