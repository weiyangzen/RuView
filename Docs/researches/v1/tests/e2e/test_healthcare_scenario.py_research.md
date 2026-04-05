# 研究文档：test_healthcare_scenario.py

> **研究目标**: `v1/tests/e2e/test_healthcare_scenario.py`
> **研究范围**: 代码、依赖、测试上下文、实现机制
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 文件定位

`test_healthcare_scenario.py` 是 WiFi-DensePose 系统的端到端 (E2E) 测试文件，专注于**医疗健康场景下的跌倒检测 (Fall Detection)** 工作流验证。

### 1.2 核心职责

| 职责维度 | 描述 |
|---------|------|
| **业务场景** | 模拟医疗监护环境中的患者跌倒检测与告警系统 |
| **测试层级** | E2E 测试 - 覆盖从姿态数据输入到告警生成的完整流程 |
| **验证目标** | 确保患者监控、异常检测、告警通知三大子系统协同工作 |
| **数据流** | Pose Data → Activity Metrics → Anomaly Detection → Alert Generation → Notification Dispatch |

### 1.3 测试场景覆盖

1. **单人跌倒检测** - 检测患者跌倒并生成紧急告警
2. **正常活动监控** - 正常姿态下不产生误报
3. **长时间静止检测** - 检测患者长时间无活动
4. **运动不稳定检测** - 检测异常运动模式
5. **多患者并发监控** - 同时监控多个病房患者
6. **告警优先级** - 不同严重程度告警的分级处理
7. **端到端系统工作流** - 完整系统集成测试
8. **系统弹性测试** - 高频率数据更新下的稳定性

---

## 2. 功能点目的

### 2.1 功能架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    Healthcare Monitoring System                  │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐ │
│  │ Patient Monitor │───→│ Anomaly Detector│───→│ Alert System│ │
│  │   (患者监控)     │    │   (异常检测)     │    │  (告警系统)  │ │
│  └─────────────────┘    └─────────────────┘    └─────────────┘ │
│           │                                            │        │
│           ↓                                            ↓        │
│  ┌─────────────────┐                         ┌─────────────────┐│
│  │ Activity History│                         │ Notification    ││
│  │   (活动历史)     │                         │ System (通知系统)││
│  └─────────────────┘                         └─────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 核心功能模块

#### 2.2.1 AlertSeverity (告警严重级别)

```python
class AlertSeverity(Enum):
    LOW = "low"           # 低优先级 - 一般通知
    MEDIUM = "medium"     # 中优先级 - 需要关注
    HIGH = "high"         # 高优先级 - 需要响应
    CRITICAL = "critical" # 紧急 - 立即响应（跌倒）
```

#### 2.2.2 HealthcareAlert (告警数据结构)

| 字段 | 类型 | 用途 |
|-----|------|------|
| `alert_id` | str | 唯一标识符，格式：`{type}_{patient_id}_{timestamp}` |
| `timestamp` | datetime | UTC 时间戳 |
| `alert_type` | str | 类型：`fall_detected`/`prolonged_inactivity`/`movement_instability` |
| `severity` | AlertSeverity | 严重级别 |
| `patient_id` | str | 患者标识 |
| `location` | str | 病房/位置 |
| `confidence` | float | 检测置信度 |
| `description` | str | 人类可读描述 |
| `metadata` | Dict | 扩展数据（姿态、稳定性分数等） |

#### 2.2.3 MockPatientMonitor (患者监控器)

**核心能力：**
- 启动/停止监控会话
- 处理姿态数据流
- 提取活动指标（活动水平、姿态、移动速度、稳定性）
- 异常检测与告警生成
- 维护活动历史（最近100个样本）

**检测算法：**

| 检测类型 | 触发条件 | 严重级别 |
|---------|---------|---------|
| 跌倒检测 | `posture == "fallen"` | CRITICAL |
| 长时间静止 | 最近10个样本平均活动水平 < 0.1 | MEDIUM |
| 运动不稳定 | `stability_score < 0.4` | HIGH |

#### 2.2.4 MockHealthcareNotificationSystem (通知系统)

**通知渠道配置：**

| 渠道 | 启用状态 | 用途 |
|-----|---------|------|
| `nurse_station` | True | 护士站终端 |
| `mobile_app` | True | 移动应用推送 |
| `email` | True | 邮件通知 |
| `sms` | False | 短信通知（仅紧急） |

**升级规则 (Escalation Rules)：**

```python
{
    AlertSeverity.CRITICAL: ["nurse_station", "mobile_app", "sms"],
    AlertSeverity.HIGH:     ["nurse_station", "mobile_app"],
    AlertSeverity.MEDIUM:   ["nurse_station"],
    AlertSeverity.LOW:      ["mobile_app"]
}
```

---

## 3. 具体技术实现

### 3.1 跌倒检测算法

#### 3.1.1 姿态提取逻辑

```python
def _extract_activity_metrics(self, pose_data: Dict[str, Any]) -> Dict[str, Any]:
    # 1. 从 pose_data 提取人员信息
    persons = pose_data.get("persons", [])
    person = persons[0]  # 主要患者
    
    # 2. 提取或推断姿态
    posture = person.get("activity", "standing")
    
    # 3. 边界框分析跌倒检测
    if posture == "standing" and "bounding_box" in person:
        bbox = person["bounding_box"]
        width = bbox.get("width", 80)
        height = bbox.get("height", 180)
        
        # 跌倒判定：宽度 > 高度 * 1.5（水平姿态）
        if width > height * 1.5:
            posture = "fallen"
```

#### 3.1.2 活动指标映射

| 姿态 | 活动水平 | 移动速度 | 稳定性分数 |
|-----|---------|---------|-----------|
| `fallen` | 0.1 | 0.0 | 0.2 |
| `walking` | 0.8 | 1.5 | 0.7 |
| `sitting` | 0.3 | 0.1 | 0.9 |
| `standing` | 0.5 | 0.2 | 0.8 |

### 3.2 异常检测流程

```python
async def _detect_anomalies(self, current_metrics: Dict[str, Any], pose_data: Dict[str, Any]) -> Optional[HealthcareAlert]:
    # 1. 跌倒检测 - 最高优先级
    if current_metrics["posture"] == "fallen":
        return await self._generate_fall_alert(current_metrics, pose_data)
    
    # 2. 长时间静止检测（需要10个历史样本）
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

### 3.3 通知发送机制

```python
async def send_alert_notification(self, alert: HealthcareAlert) -> Dict[str, bool]:
    # 1. 根据严重级别确定通知渠道
    channels_to_notify = self.escalation_rules.get(alert.severity, ["nurse_station"])
    
    # 2. 遍历渠道发送通知
    for channel in channels_to_notify:
        if self.notification_channels.get(channel, False):
            success = await self._send_to_channel(channel, alert)
            # 3. 记录通知历史
            if success:
                self.notifications_sent.append({
                    "alert_id": alert.alert_id,
                    "channel": channel,
                    "timestamp": datetime.utcnow(),
                    "severity": alert.severity.value
                })
```

### 3.4 关键数据结构

#### 3.4.1 Pose Data 输入格式

```python
{
    "persons": [
        {
            "person_id": str,           # 患者ID
            "confidence": float,        # 检测置信度 (0-1)
            "bounding_box": {           # 边界框
                "x": float,
                "y": float,
                "width": float,         # 关键：width > height 表示跌倒
                "height": float
            },
            "activity": str,            # "standing"/"walking"/"sitting"/"fallen"
            "keypoints": List[List[float]]  # 17个关键点 [x, y, confidence]
        }
    ],
    "zone_summary": Dict[str, int],     # 区域人员统计
    "timestamp": str                    # ISO格式时间戳
}
```

#### 3.4.2 测试 Fixtures

| Fixture | 用途 | 关键特征 |
|---------|------|---------|
| `fall_pose_data` | 模拟跌倒姿态 | `width=150, height=80` (水平), `activity="fallen"` |
| `normal_pose_data` | 模拟正常站立 | `width=80, height=180` (垂直), `activity="standing"` |
| `inactive_pose_data` | 模拟无人状态 | `persons=[]` (空列表) |
| `unstable_pose_data` | 模拟不稳定运动 | `confidence=0.65` (低置信度), `keypoints` 低置信度 |

### 3.5 并发处理机制

```python
# 多患者并发监控
async def test_concurrent_patient_monitoring():
    tasks = []
    for (patient_id, monitor), pose_data in zip(patients.items(), pose_data_samples):
        task = asyncio.create_task(monitor.process_pose_data(pose_data))
        tasks.append(task)
    
    # 并发执行所有监控任务
    alerts = await asyncio.gather(*tasks)
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
test_healthcare_scenario.py
├── AlertSeverity (Enum) - 行 18-24
├── HealthcareAlert (dataclass) - 行 26-37
├── MockPatientMonitor (class) - 行 40-233
│   ├── start_monitoring() - 行 53-59
│   ├── stop_monitoring() - 行 61-67
│   ├── process_pose_data() - 行 69-88
│   ├── _extract_activity_metrics() - 行 90-144
│   ├── _detect_anomalies() - 行 146-163
│   ├── _generate_fall_alert() - 行 166-182
│   ├── _generate_inactivity_alert() - 行 184-200
│   ├── _generate_instability_alert() - 行 202-218
│   └── get_monitoring_stats() - 行 220-233
├── MockHealthcareNotificationSystem (class) - 行 236-297
│   ├── send_alert_notification() - 行 254-271
│   ├── _send_to_channel() - 行 274-283
│   └── get_notification_stats() - 行 285-297
├── TestHealthcareFallDetection (测试类) - 行 300-461
├── TestHealthcareMultiPatientMonitoring (测试类) - 行 463-590
└── TestHealthcareSystemIntegration (测试类) - 行 593-736
    └── HealthcareMonitoringSystem (内部类) - 行 600-645
```

### 4.2 外部依赖文件

| 文件路径 | 用途 | 关键依赖点 |
|---------|------|-----------|
| `v1/src/services/pose_service.py` | 姿态估计服务 | `estimate_poses()` 生成 pose_data 格式 |
| `v1/src/api/routers/pose.py` | Pose API 端点 | `PersonPose`/`PoseEstimationResponse` 模型 |
| `v1/src/testing/mock_pose_generator.py` | Mock 姿态生成 | `generate_mock_poses()` 生成测试数据 |
| `v1/src/core/csi_processor.py` | CSI 数据处理 | `CSIData`/`CSIFeatures` 数据结构 |
| `v1/tests/fixtures/csi_data.py` | CSI 测试数据 | `CSIDataGenerator` 生成模拟 CSI |
| `v1/src/hardware/csi_extractor.py` | CSI 提取器 | `CSIData` dataclass 定义 |
| `v1/src/sensing/classifier.py` | 存在/运动分类 | `MotionLevel`/`SensingResult` 概念相似 |
| `v1/src/api/websocket/pose_stream.py` | 姿态流 | `PoseStreamData` 数据结构 |

### 4.3 测试执行路径

```
pytest test_healthcare_scenario.py
├── TestHealthcareFallDetection
│   ├── test_fall_detection_workflow_should_fail_initially
│   ├── test_normal_activity_monitoring_should_fail_initially
│   ├── test_prolonged_inactivity_detection_should_fail_initially
│   └── test_movement_instability_detection_should_fail_initially
├── TestHealthcareMultiPatientMonitoring
│   ├── test_concurrent_patient_monitoring_should_fail_initially
│   └── test_alert_prioritization_should_fail_initially
└── TestHealthcareSystemIntegration
    ├── test_end_to_end_healthcare_workflow_should_fail_initially
    └── test_healthcare_system_resilience_should_fail_initially
```

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖

| 模块 | 用途 |
|-----|------|
| `datetime` | 时间戳生成与管理 |
| `dataclasses` | `HealthcareAlert` 数据类定义 |
| `enum.Enum` | `AlertSeverity` 枚举定义 |
| `typing` | 类型注解 (Dict, Any, List, Optional) |
| `unittest.mock` | AsyncMock, MagicMock, patch (预留) |
| `json` | JSON 序列化 (预留) |
| `asyncio` | 异步测试支持 |

### 5.2 第三方依赖

| 包 | 用途 | 版本约束 |
|---|------|---------|
| `pytest` | 测试框架 | >=7.0 |
| `pytest-asyncio` | 异步测试支持 | >=0.21.0 |
| `numpy` | 数值计算 (均值、随机数) | >=1.24.0 |

### 5.3 与系统其他部分的交互

```
┌────────────────────────────────────────────────────────────────┐
│                     WiFi-DensePose System                       │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐   │
│  │   CSI Data   │────→│ Pose Service │────→│  Pose Data   │   │
│  │  (Hardware)  │     │ (v1/src/...) │     │  (JSON API)  │   │
│  └──────────────┘     └──────────────┘     └──────┬───────┘   │
│                                                    │           │
│                                                    ↓           │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │           test_healthcare_scenario.py (E2E Test)         │  │
│  │  ┌─────────────────┐    ┌─────────────────────────────┐ │  │
│  │  │ Patient Monitor │───→│  Anomaly Detection Engine   │ │  │
│  │  │                 │    │  - Fall Detection           │ │  │
│  │  │ - Activity      │    │  - Inactivity Detection     │ │  │
│  │  │   History (100) │    │  - Instability Detection    │ │  │
│  │  │ - Metrics       │    └─────────────┬───────────────┘ │  │
│  │  │   Extraction    │                  │                 │  │
│  │  └─────────────────┘                  ↓                 │  │
│  │  ┌─────────────────┐    ┌─────────────────────────────┐ │  │
│  │  │ Notification    │←───│      Alert Generator        │ │  │
│  │  │ System          │    │  - Severity Assignment      │ │  │
│  │  │                 │    │  - Metadata Enrichment      │ │  │
│  │  │ - Multi-channel │    │  - Alert ID Generation      │ │  │
│  │  │ - Escalation    │    └─────────────────────────────┘ │  │
│  │  │   Rules         │                                    │  │
│  │  └─────────────────┘                                    │  │
│  └─────────────────────────────────────────────────────────┘  │
│                              │                                 │
│                              ↓                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              External Notification Channels              │  │
│  │     (Nurse Station / Mobile App / SMS / Email)          │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 5.4 数据流契约

**输入契约 (Pose Data)：**
- 必须包含 `persons` 列表
- 每个 person 可选包含 `activity` 和 `bounding_box`
- `bounding_box` 需要 `width` 和 `height` 用于跌倒检测

**输出契约 (HealthcareAlert)：**
- `alert_id` 格式：`{type}_{patient_id}_{timestamp}`
- `severity` 必须是 `AlertSeverity` 枚举值
- `metadata` 包含触发条件和原始 pose_data

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 检测算法风险

| 风险点 | 严重程度 | 描述 |
|-------|---------|------|
| **简单边界框判定** | 中 | 仅通过 `width > height * 1.5` 判定跌倒，可能产生误报 |
| **固定阈值** | 中 | 活动水平阈值 (0.1)、稳定性阈值 (0.4) 为硬编码 |
| **历史窗口固定** | 低 | 活动历史固定为100个样本，无自适应机制 |
| **单患者假设** | 中 | `_extract_activity_metrics` 仅分析 `persons[0]` |

#### 6.1.2 测试代码风险

| 风险点 | 严重程度 | 描述 |
|-------|---------|------|
| **Mock 实现** | 高 | 所有监控和通知系统均为 Mock，非真实实现 |
| **随机失败模拟** | 低 | `_send_to_channel` 使用 `np.random.random() < 0.05` 模拟5%失败率 |
| **无持久化** | 中 | 告警历史仅保存在内存中，重启丢失 |
| **无真实时间** | 低 | 使用 `datetime.utcnow()` 而非单调时钟 |

#### 6.1.3 并发风险

| 风险点 | 严重程度 | 描述 |
|-------|---------|------|
| **无锁保护** | 中 | `activity_history` 和 `alerts_generated` 列表无并发控制 |
| **异步安全** | 低 | 虽然使用 async/await，但共享状态无锁 |

### 6.2 边界条件

#### 6.2.1 已处理边界

- **空人员列表**: `persons=[]` 时返回零值指标，触发长时间静止检测
- **重复启动/停止**: `start_monitoring()` 和 `stop_monitoring()` 有状态检查
- **历史窗口溢出**: 超过100个样本时自动截断 (`activity_history[-100:]`)

#### 6.2.2 未处理边界

- **极大人员列表**: 未限制 `persons` 列表长度
- **异常时间戳**: 未验证 `pose_data["timestamp"]` 格式
- **缺失关键字段**: `bounding_box` 字段缺失时仅使用默认值
- **并发修改**: 未处理 `activity_history` 遍历时被修改的情况

### 6.3 改进建议

#### 6.3.1 算法改进

```python
# 建议：使用多特征融合的跌倒检测
async def _detect_fall_advanced(self, metrics_history: List[Dict], current: Dict) -> bool:
    """
    改进的跌倒检测算法：
    1. 姿态变化速率（从站立到水平的过渡时间）
    2. 垂直速度突变检测
    3. 跌倒后静止确认（防止弯腰误报）
    4. 多帧确认机制（避免单帧误报）
    """
    # 实现多特征融合逻辑
    pass
```

#### 6.3.2 架构改进

| 改进项 | 优先级 | 实施方案 |
|-------|-------|---------|
| **持久化存储** | 高 | 集成 `v1/src/database/models.py` 存储告警历史 |
| **配置化阈值** | 高 | 从 `v1/src/config/settings.py` 读取检测参数 |
| **真实通知集成** | 中 | 接入 WebSocket/HTTP 通知服务 |
| **监控指标导出** | 中 | 集成 Prometheus 指标 |
| **患者身份验证** | 低 | 添加患者 ID 校验机制 |

#### 6.3.3 测试改进

```python
# 建议：添加性能基准测试
@pytest.mark.benchmark
async def test_fall_detection_latency():
    """确保跌倒检测延迟 < 100ms"""
    start = time.monotonic()
    alert = await monitor.process_pose_data(fall_pose_data)
    latency = (time.monotonic() - start) * 1000
    assert latency < 100, f"Detection latency {latency}ms exceeds threshold"
```

#### 6.3.4 代码质量改进

| 改进项 | 当前状态 | 建议 |
|-------|---------|------|
| 类型注解 | 部分 | 为所有方法添加完整类型注解 |
| 文档字符串 | 基础 | 添加 Args/Returns/Raises 详细说明 |
| 日志记录 | 无 | 添加结构化日志 (structlog) |
| 异常处理 | 简单 | 添加自定义异常层次结构 |
| 配置管理 | 硬编码 | 使用 Pydantic Settings |

### 6.4 与生产代码的集成路径

```
当前状态 (Mock)                          目标状态 (Production)
┌─────────────────────┐                 ┌─────────────────────┐
│ MockPatientMonitor  │ ──────────────→ │ RealPatientMonitor  │
│ - 内存存储          │   集成数据库     │ - 数据库存储         │
│ - 简单算法          │   持久化        │ - ML模型检测         │
│ - 无认证           │                 │ - 患者身份验证       │
└─────────────────────┘                 └─────────────────────┘
         │                                       │
         ↓                                       ↓
┌─────────────────────┐                 ┌─────────────────────┐
│ MockNotification    │ ──────────────→ │ RealNotification    │
│ - 模拟发送          │   集成消息队列   │ - WebSocket推送      │
│ - 5%随机失败        │   /真实服务     │ - 短信/邮件API      │
│ - 无重试           │                 │ - 指数退避重试       │
└─────────────────────┘                 └─────────────────────┘
```

---

## 7. 附录

### 7.1 测试执行命令

```bash
# 运行所有 healthcare 测试
cd /home/sansha/Github/RuView/v1
pytest tests/e2e/test_healthcare_scenario.py -v

# 运行特定测试类
pytest tests/e2e/test_healthcare_scenario.py::TestHealthcareFallDetection -v

# 运行特定测试方法
pytest tests/e2e/test_healthcare_scenario.py::TestHealthcareFallDetection::test_fall_detection_workflow_should_fail_initially -v

# 带覆盖率报告
pytest tests/e2e/test_healthcare_scenario.py --cov=src --cov-report=html
```

### 7.2 相关文档索引

| 文档 | 路径 | 关联性 |
|-----|------|-------|
| Pose Service | `v1/src/services/pose_service.py` | 姿态数据处理 |
| CSI Processor | `v1/src/core/csi_processor.py` | CSI 特征提取 |
| Pose Pipeline Tests | `v1/tests/integration/test_pose_pipeline.py` | 类似测试模式 |
| CSI Fixtures | `v1/tests/fixtures/csi_data.py` | 测试数据生成 |
| Settings | `v1/src/config/settings.py` | 配置管理 |

### 7.3 变更历史

| 日期 | 变更 | 作者 |
|-----|------|------|
| 2026-04-05 | 初始研究文档创建 | kimi (k2p5) |

---

*文档结束*
