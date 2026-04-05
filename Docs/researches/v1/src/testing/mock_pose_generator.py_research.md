# v1/src/testing/mock_pose_generator.py 深度研究文档

## 场景与职责

`mock_pose_generator.py` 是 WiFi-DensePose 项目中用于生成合成人姿态估计数据的测试工具模块。该模块提供了一系列函数来模拟真实的人体姿态检测结果，包括关键点、边界框、活动分类和区域占用统计，**仅用于开发和测试环境**。

### 核心职责
1. **单人体姿态生成**: 生成包含 17 个 COCO 格式关键点的单人姿态数据
2. **多人体姿态生成**: 支持生成多个人体的姿态检测数据
3. **区域占用模拟**: 模拟不同区域的 occupancy 统计信息
4. **历史数据生成**: 生成时间序列的历史姿态数据用于测试分析接口
5. **活动统计模拟**: 生成检测成功率和活动分布等统计信息

---

## 功能点目的

### 1. 关键点生成 (`generate_mock_keypoints()`)

生成 17 个 COCO 格式的关键点，覆盖人体主要关节：
- 面部: nose, left_eye, right_eye, left_ear, right_ear
- 上肢: left_shoulder, right_shoulder, left_elbow, right_elbow, left_wrist, right_wrist
- 下肢: left_hip, right_hip, left_knee, right_knee, left_ankle, right_ankle

每个关键点包含: name, x (归一化坐标), y (归一化坐标), confidence (置信度)

### 2. 边界框生成 (`generate_mock_bounding_box()`)

生成归一化的边界框坐标 (x, y, width, height)，模拟人体检测框。

### 3. 姿态检测生成 (`generate_mock_poses()`)

生成完整的姿态检测数据，包含：
- person_id: 人员标识
- confidence: 整体检测置信度
- keypoints: 17 个关键点列表
- bounding_box: 边界框
- activity: 活动类别 (standing/sitting/walking/lying)
- timestamp: ISO 格式时间戳

### 4. 区域占用数据 (`generate_mock_zone_occupancy()`)

模拟特定区域的人员占用情况，用于测试 occupancy 监控功能。

### 5. 区域汇总 (`generate_mock_zones_summary()`)

生成多个区域的 occupancy 汇总统计。

### 6. 历史数据生成 (`generate_mock_historical_data()`)

生成时间序列的历史数据，支持：
- 指定时间范围
- 可配置聚合间隔
- 可选原始数据包含

### 7. 近期活动 (`generate_mock_recent_activities()`)

生成近期检测到的活动列表，带时间戳和持续时间。

### 8. 统计信息 (`generate_mock_statistics()`)

生成姿态估计的汇总统计，包括：
- 检测总数/成功数/失败数
- 成功率
- 平均置信度
- 处理时间
- 活动分布

---

## 具体技术实现

### 关键点名称定义 (COCO 格式)

```python
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]
```

### 随机值生成策略

| 数据类型 | 生成方式 | 范围 |
|---------|---------|------|
| 关键点坐标 | `random.uniform(0.1, 0.9)` | 避免边缘区域 |
| 关键点置信度 | `random.uniform(0.5, 0.95)` | 模拟中等偏高置信度 |
| 边界框位置 | `random.uniform(0.1, 0.6)` | 确保框在图像内 |
| 边界框尺寸 | `random.uniform(0.2, 0.4)` (w), `random.uniform(0.3, 0.5)` (h) | 合理人体比例 |
| 活动类别 | `random.choice([...])` | standing/sitting/walking/lying |
| 人员数量 | `random.randint(1, min(3, max_persons))` | 1-3 人 |

### 数据结构示例

#### 姿态检测数据格式
```python
{
    "person_id": 0,
    "confidence": 0.75,
    "keypoints": [
        {"name": "nose", "x": 0.5, "y": 0.3, "confidence": 0.9},
        # ... 16 more keypoints
    ],
    "bounding_box": {"x": 0.3, "y": 0.2, "width": 0.25, "height": 0.5},
    "activity": "standing",
    "timestamp": "2026-04-05T08:31:43.027018"
}
```

#### 历史数据聚合格式
```python
{
    "timestamp": datetime_obj,
    "total_persons": 5,
    "zones": {
        "zone_1": {"occupancy": 2, "avg_confidence": 0.85},
        "zone_2": {"occupancy": 1, "avg_confidence": 0.78},
    }
}
```

### 时间处理

```python
from datetime import datetime, timedelta

# 当前时间
datetime.now().isoformat()

# 历史时间偏移
datetime.now() - timedelta(minutes=random.randint(0, 60))

# 时间序列生成
current_time += timedelta(seconds=aggregation_interval)
```

### 全局状态管理

```python
_banner_shown = False  # 模块级状态，确保警告只显示一次

def _show_banner() -> None:
    global _banner_shown
    if not _banner_shown:
        logger.warning(MOCK_POSE_BANNER)
        _banner_shown = True
```

---

## 关键代码路径与文件引用

### 函数定义位置

| 函数 | 行号 | 说明 |
|-----|------|------|
| `generate_mock_keypoints()` | 41-63 | 生成 17 个 COCO 关键点 |
| `generate_mock_bounding_box()` | 66-77 | 生成边界框 |
| `generate_mock_poses()` | 80-108 | 生成完整姿态数据 |
| `generate_mock_zone_occupancy()` | 111-137 | 区域占用数据 |
| `generate_mock_zones_summary()` | 140-173 | 多区域汇总 |
| `generate_mock_historical_data()` | 176-233 | 历史时间序列数据 |
| `generate_mock_recent_activities()` | 236-265 | 近期活动列表 |
| `generate_mock_statistics()` | 268-301 | 统计汇总 |

### 调用方依赖

| 调用模块 | 调用函数 | 使用场景 |
|---------|---------|---------|
| `src/testing/__init__.py` | `generate_mock_poses`, `generate_mock_keypoints`, `generate_mock_bounding_box` | 模块导出 |
| `src/services/pose_service.py:403-404` | `generate_mock_poses` | `_generate_mock_poses()` 方法 |
| `src/services/pose_service.py:528-531` | `generate_mock_poses` | `estimate_poses()` API 方法 |
| `src/services/pose_service.py:596-597` | `generate_mock_zone_occupancy` | `get_zone_occupancy()` API |
| `src/services/pose_service.py:620-621` | `generate_mock_zones_summary` | `get_zones_summary()` API |
| `src/services/pose_service.py:653-660` | `generate_mock_historical_data` | `get_historical_data()` API |
| `src/services/pose_service.py:682-683` | `generate_mock_recent_activities` | `get_recent_activities()` API |
| `src/services/pose_service.py:745-746` | `generate_mock_statistics` | `get_statistics()` API |

### 调用流程

```
src/services/pose_service.py
├── _estimate_poses() [第 387-404 行]
│   └── if self.settings.mock_pose_data:
│       └── from src.testing.mock_pose_generator import generate_mock_poses
│       └── generate_mock_poses(max_persons=self.settings.pose_max_persons)
│
├── estimate_poses() [第 491-580 行]
│   └── if csi_data is None and self.settings.mock_pose_data:
│       └── from src.testing.mock_pose_generator import generate_mock_poses
│       └── generate_mock_poses(max_persons=...)
│
├── get_zone_occupancy() [第 588-610 行]
│   └── if self.settings.mock_pose_data:
│       └── from src.testing.mock_pose_generator import generate_mock_zone_occupancy
│       └── generate_mock_zone_occupancy(zone_id)
│
├── get_zones_summary() [第 612-642 行]
│   └── if self.settings.mock_pose_data:
│       └── from src.testing.mock_pose_generator import generate_mock_zones_summary
│       └── generate_mock_zones_summary()
│
├── get_historical_data() [第 644-672 行]
│   └── if self.settings.mock_pose_data:
│       └── from src.testing.mock_pose_generator import generate_mock_historical_data
│       └── generate_mock_historical_data(...)
│
├── get_recent_activities() [第 674-690 行]
│   └── if self.settings.mock_pose_data:
│       └── from src.testing.mock_pose_generator import generate_mock_recent_activities
│       └── generate_mock_recent_activities(...)
│
└── get_statistics() [第 737-773 行]
    └── if self.settings.mock_pose_data:
        └── from src.testing.mock_pose_generator import generate_mock_statistics
        └── generate_mock_statistics(start_time, end_time)
```

---

## 依赖与外部交互

### 外部依赖

| 依赖包 | 用途 |
|-------|------|
| `random` | 随机数生成 |
| `logging` | 警告日志输出 |
| `typing` | 类型注解 (Dict, List, Any, Optional) |
| `datetime` | 时间戳生成 (datetime, timedelta) |

### 内部依赖

无直接内部依赖，为纯工具函数模块。

### 配置关联

通过调用方 `pose_service.py` 读取以下配置：

| 配置项 | 类型 | 说明 |
|-------|------|------|
| `settings.mock_pose_data` | bool | 是否启用 mock 姿态数据 |
| `settings.pose_max_persons` | int | 最大检测人数限制 |

---

## 风险、边界与改进建议

### 风险识别

1. **随机数可重复性问题**
   - 风险等级: 中
   - 描述: 使用全局 `random` 模块，无法设置种子，测试结果不可复现
   - 代码位置: 多处使用 `random.uniform()`, `random.randint()`, `random.choice()`
   - 影响: 单元测试无法获得确定性输出，调试困难

2. **关键点物理不合理性**
   - 风险等级: 中
   - 描述: 关键点坐标完全随机生成，不符合人体解剖结构约束
   - 示例: 可能出现肘部位置远离躯干的不合理姿态
   - 影响: 基于 mock 数据的测试无法验证姿态合理性检查逻辑

3. **时间戳一致性问题**
   - 风险等级: 低
   - 描述: 多次调用 `datetime.now()` 可能产生微秒级差异
   - 代码位置: 第 103 行、第 136 行等

4. **全局状态污染**
   - 风险等级: 低
   - 描述: `_banner_shown` 全局变量在模块级别维护
   - 影响: 无法在不同测试用例间重置警告状态

### 边界条件

| 边界 | 说明 | 当前处理 |
|-----|------|---------|
| max_persons=0 | 生成 0 人 | 未处理，实际生成 1-3 人 |
| 负时间范围 | end_time < start_time | 未验证，while 循环可能无限执行 |
| 零聚合间隔 | aggregation_interval=0 | 未验证，可能导致除零或无限循环 |
| 大量人员 | max_persons > 100 | 未限制，可能生成过多数据 |

### 改进建议

1. **可重复随机数生成**
   ```python
   import random
   from typing import Optional

   _rng: Optional[random.Random] = None

   def set_seed(seed: int):
       global _rng
       _rng = random.Random(seed)

   def _get_rng() -> random.Random:
       return _rng if _rng is not None else random

   def generate_mock_keypoints():
       rng = _get_rng()
       keypoints.append({
           "x": rng.uniform(0.1, 0.9),
           "y": rng.uniform(0.1, 0.9),
           "confidence": rng.uniform(0.5, 0.95),
       })
   ```

2. **人体结构约束**
   ```python
   # 定义关键点间的相对位置约束
   KEYPOINT_CONSTRAINTS = {
       "left_elbow": {"parent": "left_shoulder", "max_dist": 0.3},
       "left_wrist": {"parent": "left_elbow", "max_dist": 0.25},
       # ...
   }

   def generate_mock_keypoints_constrained():
       # 先生成躯干关键点
       # 再根据约束生成四肢关键点
       pass
   ```

3. **参数验证**
   ```python
   def generate_mock_poses(max_persons: int = 3):
       if max_persons < 1:
           raise ValueError("max_persons must be >= 1")
       num_persons = random.randint(1, min(3, max_persons))
       # ...

   def generate_mock_historical_data(..., aggregation_interval: int = 300):
       if aggregation_interval <= 0:
           raise ValueError("aggregation_interval must be positive")
       if end_time <= start_time:
           raise ValueError("end_time must be after start_time")
       # ...
   ```

4. **批量时间戳**
   ```python
   def generate_mock_poses(max_persons: int = 3) -> List[Dict[str, Any]]:
       timestamp = datetime.now().isoformat()  # 统一时间戳
       for i in range(num_persons):
           pose = {
               # ...
               "timestamp": timestamp,  # 所有人体使用同一时间戳
           }
   ```

5. **状态重置机制**
   ```python
   def reset_mock_state():
       """Reset module state for testing."""
       global _banner_shown
       _banner_shown = False
       global _rng
       _rng = None
   ```

6. **更丰富的活动模拟**
   - 添加活动持续时间模型
   - 支持活动转换概率 (如 standing → walking)
   - 根据活动类型调整姿态分布 (sitting 时 hip 关键点位置较低)

---

## 文件元信息

- **文件路径**: `/home/sansha/Github/RuView/v1/src/testing/mock_pose_generator.py`
- **文件大小**: 9,156 bytes
- **行数**: 301 行
- **导出函数**: 8 个
- **关键点数量**: 17 (COCO 格式)
- **活动类型**: 4 种 (standing, sitting, walking, lying)
- **研究文档版本**: 1.0
