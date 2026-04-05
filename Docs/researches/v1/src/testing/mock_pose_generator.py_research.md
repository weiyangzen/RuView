# v1/src/testing/mock_pose_generator.py 研究文档

## 1. 场景与职责

### 1.1 文件定位

`v1/src/testing/mock_pose_generator.py` 是 WiFi-DensePose 项目的姿态估计测试基础设施，专门用于生成合成人体姿态数据。该模块使开发者能够在没有训练好的深度学习模型和真实 CSI 数据的情况下，开发和测试姿态估计算法、API 接口和前端展示功能。

### 1.2 核心职责

- **人体姿态生成**: 生成符合 COCO 格式的 17 个人体关键点
- **边界框生成**: 生成人体检测边界框（归一化坐标）
- **活动分类模拟**: 模拟人体活动状态（站立、行走、坐下、躺卧）
- **区域占用统计**: 生成区域人员占用数据
- **历史数据模拟**: 生成时间序列姿态统计数据
- **活动记录生成**: 模拟近期活动检测记录

### 1.3 使用场景

| 场景 | 详细说明 |
|------|----------|
| **模型开发** | 在没有训练好的 DensePose 模型时，开发姿态估计算法流程 |
| **API 开发** | 开发 REST API 和 WebSocket 接口，验证数据格式 |
| **前端开发** | 前端开发者无需后端模型即可开发 UI 组件 |
| **集成测试** | 验证端到端数据流：CSI → 姿态 → API → 前端 |
| **演示环境** | 向客户演示产品功能，无需配置硬件 |
| **负载测试** | 生成大量并发姿态数据，测试系统性能 |

---

## 2. 功能点目的

### 2.1 核心功能函数

| 函数 | 返回类型 | 功能描述 |
|------|----------|----------|
| `generate_mock_keypoints()` | `List[Dict[str, Any]]` | 生成 17 个 COCO 格式关键点 |
| `generate_mock_bounding_box()` | `Dict[str, float]` | 生成人体边界框 |
| `generate_mock_poses()` | `List[Dict[str, Any]]` | 生成完整姿态检测结果列表 |
| `generate_mock_zone_occupancy()` | `Dict[str, Any]` | 生成区域占用数据 |
| `generate_mock_zones_summary()` | `Dict[str, Any]` | 生成多区域汇总数据 |
| `generate_mock_historical_data()` | `Dict[str, Any]` | 生成历史统计数据 |
| `generate_mock_recent_activities()` | `List[Dict[str, Any]]` | 生成近期活动记录 |
| `generate_mock_statistics()` | `Dict[str, Any]` | 生成姿态估计统计信息 |

### 2.2 COCO 关键点定义

```python
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]
```

符合 [COCO 人体姿态估计数据集](https://cocodataset.org/#keypoints-eval) 标准。

---

## 3. 具体技术实现

### 3.1 数据结构定义

#### 3.1.1 关键点结构

```python
{
    "name": str,        # 关键点名称，如 "nose"
    "x": float,         # 归一化 x 坐标 [0.0, 1.0]
    "y": float,         # 归一化 y 坐标 [0.0, 1.0]
    "confidence": float # 置信度 [0.5, 0.95]
}
```

#### 3.1.2 边界框结构

```python
{
    "x": float,      # 左上角 x 坐标 [0.1, 0.6]
    "y": float,      # 左上角 y 坐标 [0.1, 0.6]
    "width": float,  # 宽度 [0.2, 0.4]
    "height": float  # 高度 [0.3, 0.5]
}
```

#### 3.1.3 姿态检测结果结构

```python
{
    "person_id": int,           # 人员标识符
    "confidence": float,        # 整体置信度 [0.3, 0.95]
    "keypoints": List[Dict],    # 17 个关键点
    "bounding_box": Dict,       # 边界框
    "activity": str,            # 活动类型
    "timestamp": str            # ISO 格式时间戳
}
```

### 3.2 核心算法实现

#### 3.2.1 关键点生成算法

```python
def generate_mock_keypoints() -> List[Dict[str, Any]]:
    keypoints = []
    for name in keypoint_names:  # 17 个关键点
        keypoints.append({
            "name": name,
            "x": random.uniform(0.1, 0.9),      # 避免边缘
            "y": random.uniform(0.1, 0.9),
            "confidence": random.uniform(0.5, 0.95),
        })
    return keypoints
```

**设计考量**:
- 坐标范围 `[0.1, 0.9]` 避免关键点出现在图像边缘
- 置信度范围 `[0.5, 0.95]` 模拟真实检测的不确定性
- 完全随机分布，不保证人体解剖学合理性

#### 3.2.2 边界框生成算法

```python
def generate_mock_bounding_box() -> Dict[str, float]:
    x = random.uniform(0.1, 0.6)      # 确保 x + width <= 1.0
    y = random.uniform(0.1, 0.6)      # 确保 y + height <= 1.0
    width = random.uniform(0.2, 0.4)
    height = random.uniform(0.3, 0.5)  # 人体通常 taller than wide
    return {"x": x, "y": y, "width": width, "height": height}
```

**边界约束**:
- `x + width <= 1.0` 通过限制 x 范围为 `[0.1, 0.6]` 和 width 为 `[0.2, 0.4]` 隐式保证
- `height` 范围大于 `width`，模拟人体直立姿态

#### 3.2.3 姿态列表生成算法

```python
def generate_mock_poses(max_persons: int = 3) -> List[Dict[str, Any]]:
    _show_banner()  # 显示警告
    
    num_persons = random.randint(1, min(3, max_persons))  # 1-3 人
    poses = []
    
    for i in range(num_persons):
        pose = {
            "person_id": i,
            "confidence": random.uniform(0.3, 0.95),
            "keypoints": generate_mock_keypoints(),
            "bounding_box": generate_mock_bounding_box(),
            "activity": random.choice(["standing", "sitting", "walking", "lying"]),
            "timestamp": datetime.now().isoformat(),
        }
        poses.append(pose)
    
    return poses
```

### 3.3 高级数据生成

#### 3.3.1 区域占用数据

```python
def generate_mock_zone_occupancy(zone_id: str) -> Dict[str, Any]:
    count = random.randint(0, 5)  # 0-5 人
    persons = []
    
    for i in range(count):
        persons.append({
            "person_id": f"person_{i}",
            "confidence": random.uniform(0.7, 0.95),
            "activity": random.choice(["standing", "sitting", "walking"]),
        })
    
    return {
        "count": count,
        "max_occupancy": 10,
        "persons": persons,
        "timestamp": datetime.now(),
    }
```

#### 3.3.2 历史数据生成

```python
def generate_mock_historical_data(
    start_time: datetime,
    end_time: datetime,
    zone_ids: Optional[List[str]] = None,
    aggregation_interval: int = 300,  # 5 分钟
    include_raw_data: bool = False,
) -> Dict[str, Any]:
    # 时间序列数据生成
    current_time = start_time
    aggregated_data = []
    
    while current_time < end_time:
        data_point = {
            "timestamp": current_time,
            "total_persons": random.randint(0, 8),
            "zones": {},
        }
        
        for zone_id in zones:
            data_point["zones"][zone_id] = {
                "occupancy": random.randint(0, 3),
                "avg_confidence": random.uniform(0.7, 0.95),
            }
        
        aggregated_data.append(data_point)
        current_time += timedelta(seconds=aggregation_interval)
    
    return {
        "aggregated_data": aggregated_data,
        "raw_data": raw_data if include_raw_data else None,
        "total_records": len(aggregated_data),
    }
```

### 3.4 警告机制

```python
# 全局状态
_banner_shown = False

def _show_banner() -> None:
    """显示 Mock 模式警告横幅（每会话一次）"""
    global _banner_shown
    if not _banner_shown:
        logger.warning(MOCK_POSE_BANNER)
        _banner_shown = True
```

警告横幅内容：
```
================================================================================
  WARNING: MOCK POSE MODE ACTIVE - Using synthetic pose data

  All pose detections are randomly generated and do NOT represent real humans.
  For real pose estimation, provide trained model weights and real CSI data.
  See docs/hardware-setup.md for configuration instructions.
================================================================================
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用方（上游依赖）

| 调用方文件 | 调用行号 | 调用函数 | 调用场景 |
|------------|----------|----------|----------|
| `v1/src/services/pose_service.py` | 403-404 | `generate_mock_poses` | `_generate_mock_poses()` 方法 |
| `v1/src/services/pose_service.py` | 528-531 | `generate_mock_poses` | `estimate_poses()` API 方法 |
| `v1/src/services/pose_service.py` | 596-597 | `generate_mock_zone_occupancy` | `get_zone_occupancy()` API |
| `v1/src/services/pose_service.py` | 620-621 | `generate_mock_zones_summary` | `get_zones_summary()` API |
| `v1/src/services/pose_service.py` | 653-660 | `generate_mock_historical_data` | `get_historical_data()` API |
| `v1/src/services/pose_service.py` | 682-683 | `generate_mock_recent_activities` | `get_recent_activities()` API |
| `v1/src/services/pose_service.py` | 745-746 | `generate_mock_statistics` | `get_statistics()` API |

### 4.2 调用流程图

```
PoseService (mock_pose_data=True)
│
├─> _generate_mock_poses()
│   └─> from src.testing.mock_pose_generator import generate_mock_poses
│   └─> generate_mock_poses(max_persons=settings.pose_max_persons)
│       ├─> _show_banner()
│       ├─> generate_mock_keypoints()  # 17 个关键点
│       └─> generate_mock_bounding_box()
│
├─> estimate_poses() [API 端点]
│   └─> generate_mock_poses()  # 直接生成，绕过模型推理
│
├─> get_zone_occupancy() [API 端点]
│   └─> generate_mock_zone_occupancy(zone_id)
│
├─> get_zones_summary() [API 端点]
│   └─> generate_mock_zones_summary()
│
├─> get_historical_data() [API 端点]
│   └─> generate_mock_historical_data(start_time, end_time, ...)
│
├─> get_recent_activities() [API 端点]
│   └─> generate_mock_recent_activities(zone_id, limit)
│
└─> get_statistics() [API 端点]
    └─> generate_mock_statistics(start_time, end_time)
```

### 4.3 API 端点映射

| API 端点 | Service 方法 | Mock 生成函数 |
|----------|--------------|---------------|
| `GET /api/v1/poses` | `estimate_poses()` | `generate_mock_poses()` |
| `GET /api/v1/zones/{id}/occupancy` | `get_zone_occupancy()` | `generate_mock_zone_occupancy()` |
| `GET /api/v1/zones/summary` | `get_zones_summary()` | `generate_mock_zones_summary()` |
| `GET /api/v1/poses/historical` | `get_historical_data()` | `generate_mock_historical_data()` |
| `GET /api/v1/activities/recent` | `get_recent_activities()` | `generate_mock_recent_activities()` |
| `GET /api/v1/poses/statistics` | `get_statistics()` | `generate_mock_statistics()` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖库 | 用途 | 类型 |
|--------|------|------|
| `random` | 随机数生成 | 标准库 |
| `logging` | 警告日志输出 | 标准库 |
| `datetime` | 时间戳生成 | 标准库 |
| `typing` | 类型注解 | 标准库 |

### 5.2 被依赖关系

```
mock_pose_generator
    │
    ├─> 被 PoseService 多处调用（条件导入）
    │   - _generate_mock_poses()
    │   - estimate_poses()
    │   - get_zone_occupancy()
    │   - get_zones_summary()
    │   - get_historical_data()
    │   - get_recent_activities()
    │   - get_statistics()
    │
    └─> 通过 src.testing.__init__ 暴露公共 API
```

### 5.3 与 PoseService 的集成

```python
# v1/src/services/pose_service.py

class PoseService:
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        self.settings = settings
        # ...
    
    def _generate_mock_poses(self) -> List[Dict[str, Any]]:
        """严格的 Mock 模式检查"""
        if not self.settings.mock_pose_data:
            raise NotImplementedError(
                "Mock pose generation is disabled. Real pose estimation requires "
                "CSI data from configured hardware and trained model weights."
            )
        from src.testing.mock_pose_generator import generate_mock_poses
        return generate_mock_poses(max_persons=self.settings.pose_max_persons)
```

---

## 6. 风险、边界与改进建议

### 6.1 风险评估

| 风险等级 | 风险描述 | 详细说明 |
|----------|----------|----------|
| **高** | Mock 数据进入生产环境 | `mock_pose_data=True` 配置错误会导致 API 返回虚假数据 |
| **高** | 关键点解剖学不合理 | 完全随机生成，不保证人体结构合理性 |
| **中** | 时间戳精度问题 | `datetime.now()` 在并发环境下可能产生相同时间戳 |
| **中** | 随机种子不可控 | 无法重现特定测试场景 |
| **低** | 性能问题 | 大量人员生成时效率较低 |

### 6.2 边界条件

#### 6.2.1 输入边界

| 参数 | 类型 | 边界检查 | 超出边界行为 |
|------|------|----------|--------------|
| `max_persons` | int | `min(3, max_persons)` | 强制限制为 3 人 |
| `zone_id` | str | 无 | 任意字符串均可 |
| `limit` | int | 无 | 无上限，可能导致大数据量 |
| `aggregation_interval` | int | 无 | 负值导致时间倒退 |

#### 6.2.2 输出边界

| 字段 | 范围 | 说明 |
|------|------|------|
| `keypoints.x/y` | [0.1, 0.9] | 归一化坐标 |
| `confidence` | [0.3, 0.95] | 整体置信度 |
| `keypoint.confidence` | [0.5, 0.95] | 关键点置信度 |
| `bounding_box.width` | [0.2, 0.4] | 相对宽度 |
| `bounding_box.height` | [0.3, 0.5] | 相对高度 |

### 6.3 改进建议

#### 6.3.1 解剖学合理性

```python
# 建议：添加人体结构约束
def generate_anatomically_valid_keypoints() -> List[Dict[str, Any]]:
    """生成符合人体解剖学的关键点"""
    # 1. 先生成根节点（髋关节中点）
    root_x = random.uniform(0.3, 0.7)
    root_y = random.uniform(0.5, 0.8)
    
    # 2. 基于人体比例生成其他关键点
    keypoints = []
    for name in keypoint_names:
        if name == "nose":
            # 鼻子在头部上方
            x = root_x + random.uniform(-0.05, 0.05)
            y = root_y - random.uniform(0.4, 0.5)
        elif "shoulder" in name:
            # 肩膀在躯干两侧
            offset = 0.15 if "left" in name else -0.15
            x = root_x + offset
            y = root_y - 0.25
        # ... 其他关键点
        
        keypoints.append({"name": name, "x": x, "y": y, "confidence": random.uniform(0.5, 0.95)})
    
    return keypoints
```

#### 6.3.2 随机种子控制

```python
# 建议：支持确定性生成
import random
from contextlib import contextmanager

@contextmanager
def seeded_random(seed: int):
    """临时设置随机种子的上下文管理器"""
    state = random.getstate()
    random.seed(seed)
    try:
        yield
    finally:
        random.setstate(state)

def generate_mock_poses(max_persons: int = 3, seed: Optional[int] = None) -> List[Dict[str, Any]]:
    with seeded_random(seed) if seed is not None else nullcontext():
        # ... 原有实现
```

#### 6.3.3 环境安全增强

```python
# 建议：添加多层环境检查
import os
import functools

def require_mock_mode(func):
    """装饰器：确保只在 Mock 模式下执行"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        env = os.getenv("ENVIRONMENT", "development")
        if env == "production":
            raise RuntimeError(
                f"{func.__name__} cannot be used in production environment. "
                "This is a testing utility that generates synthetic data."
            )
        
        # 额外检查：是否显式启用了 mock 模式
        mock_enabled = os.getenv("ENABLE_MOCK_DATA", "false").lower() == "true"
        if env != "development" and not mock_enabled:
            raise RuntimeError(
                f"Mock data generation requires ENABLE_MOCK_DATA=true in {env}"
            )
        
        return func(*args, **kwargs)
    return wrapper

@require_mock_mode
def generate_mock_poses(max_persons: int = 3) -> List[Dict[str, Any]]:
    # ... 原有实现
```

#### 6.3.4 时间戳精度改进

```python
# 建议：使用单调时钟或 UUID
def generate_mock_poses(max_persons: int = 3) -> List[Dict[str, Any]]:
    import uuid
    
    for i in range(num_persons):
        pose = {
            # ... 其他字段
            "timestamp": datetime.now().isoformat(),
            "frame_id": str(uuid.uuid4())[:8],  # 添加唯一帧标识
        }
```

#### 6.3.5 批量生成优化

```python
# 建议：添加批量生成功能
from typing import Iterator

def generate_mock_poses_stream(
    max_persons: int = 3,
    duration_seconds: int = 60,
    fps: int = 30
) -> Iterator[List[Dict[str, Any]]]:
    """生成姿态数据流，模拟实时采集"""
    import time
    
    interval = 1.0 / fps
    for _ in range(duration_seconds * fps):
        yield generate_mock_poses(max_persons)
        time.sleep(interval)
```

### 6.4 相关文档

- **ADR-011**: Python Proof-of-Reality Mock Elimination
- **COCO Keypoint Format**: https://cocodataset.org/#keypoints-eval
- **v1/docs/developer/testing-guide.md**: 测试开发指南

---

## 7. 总结

`mock_pose_generator.py` 是 WiFi-DensePose 项目中功能丰富的测试基础设施，为姿态估计系统提供了完整的合成数据生成能力。

### 7.1 设计优点

1. **功能全面**: 覆盖姿态、边界框、活动、统计等多种数据类型
2. **标准兼容**: 采用 COCO 关键点格式，与主流模型兼容
3. **易于集成**: 纯函数设计，易于在 Service 层调用
4. **安全隔离**: 警告横幅和延迟导入模式防止生产环境误用

### 7.2 局限性

1. **缺乏解剖学约束**: 关键点完全随机，不符合人体结构
2. **时间连续性差**: 连续帧之间无关联，无法测试时序算法
3. **安全性依赖配置**: 仅靠 `mock_pose_data` 标志控制，无环境强制检查
4. **不可重现**: 缺乏随机种子控制，测试调试困难

### 7.3 关键指标

| 指标 | 数值 |
|------|------|
| 代码行数 | 301 行 |
| 公共函数 | 8 个 |
| 关键点数量 | 17 个（COCO 格式）|
| 生产调用方 | 7 处（均在 PoseService）|
| 外部依赖 | 4 个（均为标准库）|
| 活动类型 | 4 种（standing, sitting, walking, lying）|

### 7.4 架构位置

```
前端 UI
    │
    ▼
API 层 (FastAPI)
    │
    ├─> PoseService (mock_pose_data=True)
    │   ├─> _estimate_poses() ──> generate_mock_poses()
    │   ├─> get_zone_occupancy() ──> generate_mock_zone_occupancy()
    │   ├─> get_historical_data() ──> generate_mock_historical_data()
    │   └─> ...
    │
    └─> (mock_pose_data=False)
        └─> DensePoseHead + ModalityTranslationNetwork
            └─> 真实模型推理
```
