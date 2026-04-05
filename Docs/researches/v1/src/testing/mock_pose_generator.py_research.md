# v1/src/testing/mock_pose_generator.py 深度研究文档

## 场景与职责

`mock_pose_generator.py` 是 WiFi-DensePose 项目中用于生成合成人姿态估计数据的核心测试工具模块。该模块提供了一系列函数，用于在没有真实模型推理能力的情况下生成模拟的姿态检测数据。

### 核心职责

1. **姿态数据生成**：生成包含关键点、边界框、活动类别的完整姿态检测结果
2. **区域占用模拟**：模拟多区域的人员分布和占用情况
3. **历史数据生成**：生成时间序列的历史姿态统计数据
4. **活动记录模拟**：生成近期活动检测记录
5. **统计信息生成**：生成姿态估计的汇总统计信息

### 使用场景

| 场景 | 说明 | 典型调用方 |
|------|------|------------|
| 无模型开发 | 没有训练好的 DensePose 模型时开发姿态相关功能 | `PoseService` |
| API 响应测试 | 测试姿态估计 API 的响应格式和字段完整性 | 集成测试 |
| 前端 UI 开发 | 为前端提供模拟数据以开发姿态可视化组件 | 前端开发 |
| 数据分析测试 | 测试历史数据查询、统计分析等功能 | 数据服务测试 |
| 演示环境 | 产品演示时展示姿态估计功能效果 | 演示系统 |

---

## 功能点目的

### 1. 关键点生成 (`generate_mock_keypoints`)

**目的**：生成符合 COCO 格式的 17 个人体关键点。

**COCO 关键点定义**（按顺序）：
```
["nose", "left_eye", "right_eye", "left_ear", "right_ear",
 "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
 "left_wrist", "right_wrist", "left_hip", "right_hip",
 "left_knee", "right_knee", "left_ankle", "right_ankle"]
```

**输出格式**：
```python
{
    "name": str,        # 关键点名称
    "x": float,         # 归一化 x 坐标 (0.1-0.9)
    "y": float,         # 归一化 y 坐标 (0.1-0.9)
    "confidence": float # 置信度 (0.5-0.95)
}
```

### 2. 边界框生成 (`generate_mock_bounding_box`)

**目的**：生成人员边界框，用于目标检测和定位。

**输出格式**：
```python
{
    "x": float,      # 左上角 x (0.1-0.6)
    "y": float,      # 左上角 y (0.1-0.6)
    "width": float,  # 宽度 (0.2-0.4)
    "height": float  # 高度 (0.3-0.5)
}
```

**坐标说明**：所有坐标均为归一化值（0-1 范围），相对于图像/区域尺寸。

### 3. 姿态检测生成 (`generate_mock_poses`)

**目的**：生成完整的姿态检测结果列表，整合关键点、边界框和活动类别。

**参数**：
- `max_persons`: 最大生成人数（实际生成 1-3 人）

**输出结构**：
```python
{
    "person_id": int,           # 人员唯一标识
    "confidence": float,        # 整体检测置信度 (0.3-0.95)
    "keypoints": List[Dict],    # 17 个关键点
    "bounding_box": Dict,       # 边界框
    "activity": str,            # 活动类别
    "timestamp": str            # ISO 格式时间戳
}
```

**活动类别**：`["standing", "sitting", "walking", "lying"]`

### 4. 区域占用生成 (`generate_mock_zone_occupancy`)

**目的**：模拟特定区域的人员占用情况，用于空间 occupancy 分析。

**输出结构**：
```python
{
    "count": int,               # 当前人数 (0-5)
    "max_occupancy": int,       # 最大容量 (固定 10)
    "persons": List[Dict],      # 人员列表（含 ID、置信度、活动）
    "timestamp": datetime       # 时间戳
}
```

### 5. 区域汇总生成 (`generate_mock_zones_summary`)

**目的**：生成多区域的 occupancy 汇总统计。

**默认区域**：`["zone_1", "zone_2", "zone_3", "zone_4"]`

**输出结构**：
```python
{
    "total_persons": int,       # 总人数
    "zones": Dict[str, Dict],   # 各区域详情
    "active_zones": int         # 活跃区域数
}
```

### 6. 历史数据生成 (`generate_mock_historical_data`)

**目的**：生成时间序列的历史 occupancy 数据，用于趋势分析。

**参数**：
- `start_time`: 开始时间
- `end_time`: 结束时间
- `zone_ids`: 区域列表
- `aggregation_interval`: 聚合间隔（秒，默认 300）
- `include_raw_data`: 是否包含原始检测记录

**输出结构**：
```python
{
    "aggregated_data": List[Dict],  # 聚合数据点
    "raw_data": List[Dict],         # 原始记录（可选）
    "total_records": int            # 记录总数
}
```

### 7. 近期活动生成 (`generate_mock_recent_activities`)

**目的**：生成最近检测到的活动记录列表。

**输出结构**：
```python
{
    "activity_id": str,         # 活动唯一标识
    "person_id": str,           # 关联人员
    "zone_id": str,             # 所在区域
    "activity": str,            # 活动类型
    "confidence": float,        # 置信度
    "timestamp": datetime,      # 发生时间
    "duration_seconds": int     # 持续时间
}
```

### 8. 统计信息生成 (`generate_mock_statistics`)

**目的**：生成姿态估计系统的汇总统计信息。

**输出结构**：
```python
{
    "total_detections": int,
    "successful_detections": int,
    "failed_detections": int,
    "success_rate": float,
    "average_confidence": float,
    "average_processing_time_ms": float,
    "unique_persons": int,
    "most_active_zone": str,
    "activity_distribution": Dict[str, float]
}
```

---

## 具体技术实现

### 关键流程

#### 姿态生成流程

```
generate_mock_poses(max_persons=3)
    │
    ├──▶ 显示警告横幅（首次调用）
    │
    ├──▶ 随机确定人数
    │       num_persons = random.randint(1, min(3, max_persons))
    │
    ├──▶ 循环生成每人姿态
    │       for i in range(num_persons):
    │           ├──▶ generate_mock_keypoints()  # 17 个关键点
    │           ├──▶ generate_mock_bounding_box()  # 边界框
    │           └──▶ 组装姿态字典
    │
    └──▶ 返回姿态列表
```

#### 历史数据生成流程

```
generate_mock_historical_data(start, end, zones, interval, include_raw)
    │
    ├──▶ 显示警告横幅
    │
    ├──▶ 初始化时间循环
    │       current = start
    │
    ├──▶ while current < end:
    │       ├──▶ 生成聚合数据点
    │       │       - 随机总人数
    │       │       - 各区域 occupancy
    │       │       - 平均置信度
    │       │
    │       ├──▶ 可选：生成原始记录
    │       │       for _ in range(random.randint(0, 5)):
    │       │           生成单条检测记录
    │       │
    │       └──▶ current += timedelta(seconds=interval)
    │
    └──▶ 返回聚合数据和原始数据
```

### 数据结构

#### 关键点名称列表

```python
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]
```

#### 随机值生成范围

| 数据项 | 范围 | 分布 |
|--------|------|------|
| 关键点 x, y | 0.1 - 0.9 | 均匀分布 |
| 关键点置信度 | 0.5 - 0.95 | 均匀分布 |
| 边界框 x, y | 0.1 - 0.6 | 均匀分布 |
| 边界框 width | 0.2 - 0.4 | 均匀分布 |
| 边界框 height | 0.3 - 0.5 | 均匀分布 |
| 姿态置信度 | 0.3 - 0.95 | 均匀分布 |
| 人数 | 1 - 3 | 均匀分布 |
| 区域 occupancy | 0 - 5 | 均匀分布 |

### 全局状态

```python
_banner_shown: bool = False  # 模块级状态，确保横幅只显示一次
```

---

## 关键代码路径与文件引用

### 内部代码路径

| 函数 | 行号范围 | 功能 |
|------|----------|------|
| `_show_banner` | 33-38 | 显示 Mock 模式警告（模块级）|
| `generate_mock_keypoints` | 41-63 | 生成 17 个 COCO 关键点 |
| `generate_mock_bounding_box` | 66-77 | 生成边界框 |
| `generate_mock_poses` | 80-108 | 生成完整姿态数据 |
| `generate_mock_zone_occupancy` | 111-137 | 生成区域占用数据 |
| `generate_mock_zones_summary` | 140-173 | 生成多区域汇总 |
| `generate_mock_historical_data` | 176-233 | 生成历史时间序列数据 |
| `generate_mock_recent_activities` | 236-265 | 生成近期活动记录 |
| `generate_mock_statistics` | 268-301 | 生成统计汇总 |

### 外部调用方

#### 主要调用方：`src/services/pose_service.py`

**姿态生成调用**（行 403-404）：
```python
def _generate_mock_poses(self) -> List[Dict[str, Any]]:
    if not self.settings.mock_pose_data:
        raise NotImplementedError("Mock pose generation is disabled...")
    from src.testing.mock_pose_generator import generate_mock_poses
    return generate_mock_poses(max_persons=self.settings.pose_max_persons)
```

**API 直接调用**（行 528-531）：
```python
from src.testing.mock_pose_generator import generate_mock_poses
mock_poses = generate_mock_poses(
    max_persons=max_persons or self.settings.pose_max_persons
)
```

**区域占用调用**（行 596-597）：
```python
if self.settings.mock_pose_data:
    from src.testing.mock_pose_generator import generate_mock_zone_occupancy
    return generate_mock_zone_occupancy(zone_id)
```

**区域汇总调用**（行 620-621）：
```python
if self.settings.mock_pose_data:
    from src.testing.mock_pose_generator import generate_mock_zones_summary
    return generate_mock_zones_summary()
```

**历史数据调用**（行 653-660）：
```python
if self.settings.mock_pose_data:
    from src.testing.mock_pose_generator import generate_mock_historical_data
    return generate_mock_historical_data(...)
```

**近期活动调用**（行 682-683）：
```python
if self.settings.mock_pose_data:
    from src.testing.mock_pose_generator import generate_mock_recent_activities
    return generate_mock_recent_activities(zone_id=zone_id, limit=limit)
```

**统计信息调用**（行 745-746）：
```python
if self.settings.mock_pose_data:
    from src.testing.mock_pose_generator import generate_mock_statistics
    return generate_mock_statistics(start_time=start_time, end_time=end_time)
```

### 调用时序图

```
PoseService.estimate_poses()
    │
    ├──▶ 检查 mock_pose_data 设置
    │       │
    │       ├──▶ True: 调用 generate_mock_poses()
    │       │           ├──▶ _show_banner() (首次)
    │       │           ├──▶ generate_mock_keypoints()
    │       │           ├──▶ generate_mock_bounding_box()
    │       │           └──▶ 返回姿态列表
    │       │
    │       └──▶ False: 执行真实模型推理
    │
    ▼
返回格式化后的 API 响应
```

---

## 依赖与外部交互

### 依赖库

| 库 | 用途 | 类型 |
|----|------|------|
| `random` | 随机数生成（坐标、置信度、人数等）| 标准库 |
| `logging` | 警告横幅日志输出 | 标准库 |
| `typing` | 类型提示（Dict, List, Any, Optional）| 标准库 |
| `datetime` | 时间戳生成（datetime, timedelta）| 标准库 |

### 配置关联

通过 `PoseService` 间接关联配置：

| 配置项 | 来源 | 影响 |
|--------|------|------|
| `mock_pose_data` | `settings.py:147` | 控制是否使用 Mock 姿态生成 |
| `pose_max_persons` | `settings.py:96` | 限制生成姿态的最大人数 |

### 外部交互

```
mock_pose_generator
    │
    ├──▶ random (随机数生成)
    │       ├── random.uniform() - 连续值随机
    │       ├── random.randint() - 整数随机
    │       └── random.choice() - 类别选择
    │
    ├──▶ datetime (时间处理)
    │       ├── datetime.now() - 当前时间
    │       └── timedelta() - 时间偏移
    │
    └──▶ logging (日志记录)
            └── logger.warning() - 显示 Mock 横幅
```

---

## 风险、边界与改进建议

### 当前风险

1. **关键点物理不合理**
   - 问题：关键点坐标完全随机，不符合人体解剖结构
   - 影响：生成的姿态可能出现关节角度不可能、左右混淆等问题
   - 示例：左肩可能在右肩右侧，膝盖角度超过人体极限

2. **时间戳不一致**
   - 问题：`datetime.now()` 在多次调用时返回不同时间
   - 影响：同一批生成的姿态时间戳不一致
   - 建议：允许传入基准时间参数

3. **无种子控制**
   - 问题：`random` 模块使用全局状态，无法复现特定序列
   - 影响：回归测试结果不可重复
   - 建议：添加可选的 `random_seed` 参数

4. **边界框与关键点不匹配**
   - 问题：边界框和关键点独立生成，可能出现关键点在框外的情况
   - 影响：数据一致性差
   - 建议：根据关键点坐标计算边界框

### 边界条件

| 边界 | 当前行为 | 潜在问题 |
|------|----------|----------|
| `max_persons=0` | 返回空列表 | 合理 |
| `max_persons < 0` | `random.randint(1, negative)` 抛出 ValueError | 应添加参数验证 |
| `zone_ids=[]` | 历史数据生成空结果 | 合理 |
| `start_time > end_time` | 循环不执行，返回空数据 | 应添加时间范围验证 |
| `aggregation_interval=0` | 无限循环 | 严重 Bug，需修复 |

### 改进建议

1. **添加参数验证**
   ```python
   def generate_mock_poses(max_persons: int = 3) -> List[Dict[str, Any]]:
       if max_persons < 0:
           raise ValueError("max_persons must be non-negative")
       # ...
   
   def generate_mock_historical_data(..., aggregation_interval: int = 300):
       if aggregation_interval <= 0:
           raise ValueError("aggregation_interval must be positive")
       # ...
   ```

2. **添加随机种子支持**
   ```python
   import random
   
   def generate_mock_poses(max_persons: int = 3, random_seed: Optional[int] = None):
       if random_seed is not None:
           random.seed(random_seed)
       # ...
   ```

3. **基于关键点的边界框**
   ```python
   def generate_mock_bounding_box_from_keypoints(keypoints: List[Dict]) -> Dict[str, float]:
       """根据关键点计算合理的边界框。"""
       xs = [kp["x"] for kp in keypoints]
       ys = [kp["y"] for kp in keypoints]
       return {
           "x": min(xs) - 0.05,
           "y": min(ys) - 0.05,
           "width": max(xs) - min(xs) + 0.1,
           "height": max(ys) - min(ys) + 0.1,
       }
   ```

4. **人体结构约束**
   ```python
   def generate_mock_keypoints_constrained() -> List[Dict[str, Any]]:
       """生成符合人体解剖结构约束的关键点。"""
       # 先生成躯干关键点（肩、髋）
       left_shoulder = {"x": random.uniform(0.3, 0.45), "y": random.uniform(0.3, 0.5)}
       right_shoulder = {"x": random.uniform(0.55, 0.7), "y": left_shoulder["y"]}
       
       # 根据躯干位置推导四肢位置
       left_elbow = {
           "x": left_shoulder["x"] - random.uniform(0.05, 0.15),
           "y": left_shoulder["y"] + random.uniform(0.1, 0.25)
       }
       # ... 类似推导其他关键点
   ```

5. **统一时间基准**
   ```python
   def generate_mock_poses(
       max_persons: int = 3,
       base_timestamp: Optional[datetime] = None
   ) -> List[Dict[str, Any]]:
       timestamp = base_timestamp or datetime.now()
       # 所有生成的姿态使用同一时间戳
       for i in range(num_persons):
           pose = {
               # ...
               "timestamp": timestamp.isoformat(),
           }
   ```

6. **活动-姿态一致性**
   ```python
   ACTIVITY_KEYPOINT_CONSTRAINTS = {
       "sitting": {"hip_y_range": (0.5, 0.7), "knee_angle_range": (80, 120)},
       "standing": {"hip_y_range": (0.4, 0.6), "knee_angle_range": (160, 180)},
       "lying": {"hip_y_range": (0.6, 0.8), "shoulder_hip_aligned": True},
   }
   
   def generate_mock_poses_with_activity(activity: str) -> Dict[str, Any]:
       """根据活动类型生成合理的姿态。"""
       constraints = ACTIVITY_KEYPOINT_CONSTRAINTS.get(activity, {})
       # 根据约束生成关键点
   ```

---

## 附录：代码示例

### 基础使用示例

```python
from src.testing import generate_mock_poses, generate_mock_keypoints

# 生成姿态数据
poses = generate_mock_poses(max_persons=2)
for pose in poses:
    print(f"Person {pose['person_id']}: {pose['activity']}")
    print(f"  Confidence: {pose['confidence']:.2f}")
    print(f"  Keypoints: {len(pose['keypoints'])}")
    print(f"  BBox: {pose['bounding_box']}")

# 单独生成关键点
keypoints = generate_mock_keypoints()
for kp in keypoints[:3]:  # 只显示前 3 个
    print(f"{kp['name']}: ({kp['x']:.2f}, {kp['y']:.2f})")
```

### 历史数据生成示例

```python
from src.testing.mock_pose_generator import generate_mock_historical_data
from datetime import datetime, timedelta

# 生成过去 24 小时的历史数据
end_time = datetime.now()
start_time = end_time - timedelta(hours=24)

history = generate_mock_historical_data(
    start_time=start_time,
    end_time=end_time,
    zone_ids=["zone_1", "zone_2"],
    aggregation_interval=3600,  # 每小时一个数据点
    include_raw_data=True
)

print(f"Total records: {history['total_records']}")
for record in history['aggregated_data'][:3]:
    print(f"{record['timestamp']}: {record['total_persons']} persons")
```

### 区域占用示例

```python
from src.testing.mock_pose_generator import (
    generate_mock_zone_occupancy,
    generate_mock_zones_summary
)

# 单区域占用
occupancy = generate_mock_zone_occupancy("zone_1")
print(f"Zone 1: {occupancy['count']}/{occupancy['max_occupancy']} persons")

# 多区域汇总
summary = generate_mock_zones_summary()
print(f"Total: {summary['total_persons']} persons in {summary['active_zones']} zones")
for zone_id, data in summary['zones'].items():
    print(f"  {zone_id}: {data['occupancy']} ({data['status']})")
```
