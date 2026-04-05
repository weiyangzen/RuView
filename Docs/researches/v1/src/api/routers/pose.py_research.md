# v1/src/api/routers/pose.py 研究文档

## 场景与职责

该文件实现 WiFi-DensePose API 的姿态估计相关端点，提供基于 WiFi CSI（Channel State Information）数据的人体姿态检测、区域 occupancy 监控、历史数据查询和系统校准功能。

**核心职责：**
- 实时姿态估计（/current, /analyze）
- 区域 occupancy 监控（/zones/{zone_id}/occupancy, /zones/summary）
- 历史数据查询（/historical）
- 活动检测（/activities）
- 系统校准（/calibrate, /calibration/status）
- 统计分析（/stats）

## 功能点目的

| 端点 | 方法 | 认证 | 目的 |
|------|------|------|------|
| `/current` | GET | 可选 | 获取当前姿态估计结果 |
| `/analyze` | POST | 必需 | 触发自定义参数的姿态分析 |
| `/zones/{zone_id}/occupancy` | GET | 可选 | 获取指定区域 occupancy |
| `/zones/summary` | GET | 可选 | 获取所有区域 occupancy 汇总 |
| `/historical` | POST | 必需 | 查询历史姿态数据（最多7天） |
| `/activities` | GET | 可选 | 获取最近检测到的活动 |
| `/calibrate` | POST | 必需 | 启动系统校准流程 |
| `/calibration/status` | GET | 必需 | 获取校准状态 |
| `/stats` | GET | 可选 | 获取姿态估计统计信息 |

## 具体技术实现

### 关键流程

#### 1. 姿态估计流程 (/current)

```python
@router.get("/current", response_model=PoseEstimationResponse)
async def get_current_pose_estimation(
    request: PoseEstimationRequest = Depends(),
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Optional[Dict] = Depends(get_current_user)
):
    # 1. 解析请求参数（zone_ids, confidence_threshold, max_persons 等）
    # 2. 调用 pose_service.estimate_poses()
    # 3. 返回 PoseEstimationResponse
```

**PoseEstimationRequest 参数：**
- `zone_ids`: 指定分析区域（可选，默认所有区域）
- `confidence_threshold`: 置信度阈值 0.0-1.0（可选）
- `max_persons`: 最大检测人数 1-50（可选）
- `include_keypoints`: 是否包含关键点数据（默认 True）
- `include_segmentation`: 是否包含 DensePose 分割掩码（默认 False）

#### 2. 自定义分析流程 (/analyze)

```python
@router.post("/analyze", response_model=PoseEstimationResponse)
async def analyze_pose_data(
    request: PoseEstimationRequest,
    background_tasks: BackgroundTasks,
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Dict = Depends(require_auth)
):
    # 1. 验证用户认证
    # 2. 调用 pose_service.analyze_with_params()
    # 3. 如需要分割，添加后台任务处理
    if request.include_segmentation:
        background_tasks.add_task(
            pose_service.process_segmentation_data,
            result["frame_id"]
        )
```

#### 3. 历史数据查询流程 (/historical)

```python
@router.post("/historical")
async def get_historical_data(
    request: HistoricalDataRequest,
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Dict = Depends(require_auth)
):
    # 1. 验证时间范围
    if request.end_time <= request.start_time:
        raise HTTPException(400, "End time must be after start time")
    
    # 2. 限制查询范围（最多7天）
    max_range = timedelta(days=7)
    if request.end_time - request.start_time > max_range:
        raise HTTPException(400, "Query range cannot exceed 7 days")
    
    # 3. 调用 pose_service.get_historical_data()
```

**HistoricalDataRequest 参数：**
- `start_time`: 查询开始时间（必需）
- `end_time`: 查询结束时间（必需）
- `zone_ids`: 区域过滤（可选）
- `aggregation_interval`: 聚合间隔秒数 60-3600（默认 300）
- `include_raw_data`: 是否包含原始数据（默认 False）

#### 4. 校准流程 (/calibrate)

```python
@router.post("/calibrate")
async def calibrate_pose_system(
    background_tasks: BackgroundTasks,
    pose_service: PoseService = Depends(get_pose_service),
    hardware_service: HardwareService = Depends(get_hardware_service),
    current_user: Dict = Depends(require_auth)
):
    # 1. 检查是否已在校准中
    if await pose_service.is_calibrating():
        raise HTTPException(409, "Calibration already in progress")
    
    # 2. 启动校准
    calibration_id = await pose_service.start_calibration()
    
    # 3. 后台执行校准任务
    background_tasks.add_task(
        pose_service.run_calibration,
        calibration_id
    )
```

### 数据结构

#### PoseEstimationRequest (Pydantic Model)
```python
class PoseEstimationRequest(BaseModel):
    zone_ids: Optional[List[str]] = None
    confidence_threshold: Optional[float] = Field(None, ge=0.0, le=1.0)
    max_persons: Optional[int] = Field(None, ge=1, le=50)
    include_keypoints: bool = True
    include_segmentation: bool = False
```

#### PersonPose (Pydantic Model)
```python
class PersonPose(BaseModel):
    person_id: str
    confidence: float
    bounding_box: Dict[str, float]  # {x, y, width, height}
    keypoints: Optional[List[Dict[str, Any]]]  # [{name, x, y, confidence}]
    segmentation: Optional[Dict[str, Any]]
    zone_id: Optional[str]
    activity: Optional[str]  # walking, standing, sitting, lying, unknown
    timestamp: datetime
```

#### PoseEstimationResponse (Pydantic Model)
```python
class PoseEstimationResponse(BaseModel):
    timestamp: datetime
    frame_id: str
    persons: List[PersonPose]
    zone_summary: Dict[str, int]  # {zone_id: person_count}
    processing_time_ms: float
    metadata: Dict[str, Any]
```

#### HistoricalDataRequest (Pydantic Model)
```python
class HistoricalDataRequest(BaseModel):
    start_time: datetime
    end_time: datetime
    zone_ids: Optional[List[str]] = None
    aggregation_interval: Optional[int] = Field(300, ge=60, le=3600)
    include_raw_data: bool = False
```

### 关键人体关键点定义

```python
keypoint_names = [
    "nose", "left_eye", "right_eye", "left_ear", "right_ear",
    "left_shoulder", "right_shoulder", "left_elbow", "right_elbow",
    "left_wrist", "right_wrist", "left_hip", "right_hip",
    "left_knee", "right_knee", "left_ankle", "right_ankle",
]  # 共 17 个关键点（COCO 格式）
```

## 关键代码路径与文件引用

### 依赖注入

```python
from src.api.dependencies import (
    get_pose_service,
    get_hardware_service,
    get_current_user,
    require_auth
)
from src.services.pose_service import PoseService
from src.services.hardware_service import HardwareService
from src.config.settings import get_settings
```

### 服务调用关系

```
pose.py
├── /current
│   └── pose_service.estimate_poses()
├── /analyze
│   ├── pose_service.analyze_with_params()
│   └── pose_service.process_segmentation_data() [后台任务]
├── /zones/{zone_id}/occupancy
│   └── pose_service.get_zone_occupancy()
├── /zones/summary
│   └── pose_service.get_zones_summary()
├── /historical
│   └── pose_service.get_historical_data()
├── /activities
│   └── pose_service.get_recent_activities()
├── /calibrate
│   ├── pose_service.is_calibrating()
│   ├── pose_service.start_calibration()
│   └── pose_service.run_calibration() [后台任务]
├── /calibration/status
│   └── pose_service.get_calibration_status()
└── /stats
    └── pose_service.get_statistics()
```

### 测试引用

- `v1/tests/integration/test_api_endpoints.py`: API 端点集成测试
- `v1/tests/integration/test_pose_pipeline.py`: 姿态估计管道测试

## 依赖与外部交互

### 外部库依赖

| 库 | 用途 |
|----|------|
| `fastapi` | APIRouter、HTTPException、Depends、BackgroundTasks、Query |
| `pydantic` | BaseModel、Field 用于请求/响应验证 |

### 项目内部依赖

| 模块 | 用途 |
|------|------|
| `src.api.dependencies` | 依赖注入（服务获取、认证） |
| `src.services.pose_service` | PoseService 类型提示 |
| `src.services.hardware_service` | HardwareService 类型提示 |
| `src.config.settings` | 配置获取 |

### 服务依赖（运行时）

- `PoseService`: 处理姿态估计核心业务逻辑
- `HardwareService`: 校准流程中可能用到硬件接口

## 风险、边界与改进建议

### 当前风险

1. **无 CSI 数据输入验证**: /current 端点未验证 CSI 数据是否存在
   ```python
   # 当前实现依赖服务层处理，路由层无验证
   result = await pose_service.estimate_poses(...)
   ```

2. **后台任务无状态追踪**: 分割处理和校准任务启动后无进度追踪机制

3. **硬编码活动类型**: 活动分类（walking, standing 等）硬编码在模型中

4. **历史数据查询限制**: 7天限制为硬编码，无法配置
   ```python
   max_range = timedelta(days=7)  # 硬编码
   ```

5. **无速率限制**: 姿态估计端点可能被频繁调用导致资源耗尽

6. **zone_id 注入风险**: URL 参数 zone_id 直接传递，需确保服务层有验证

### 边界情况

1. **空区域**: zone_ids 为空时默认处理所有区域
2. **时间范围无效**: end_time <= start_time 返回 400 错误
3. **校准冲突**: 重复请求校准返回 409 Conflict
4. **区域不存在**: get_zone_occupancy 返回 404

### 改进建议

1. **输入验证增强**:
   ```python
   # 添加 CSI 数据存在性检查
   async def get_current_pose_estimation(
       csi_data: Optional[bytes] = None,  # 从请求体接收
       ...
   ):
       if not csi_data and not settings.mock_pose_data:
           raise HTTPException(400, "CSI data required")
   ```

2. **后台任务状态追踪**:
   ```python
   # 使用任务队列（如 Celery）替代 BackgroundTasks
   task_id = await task_queue.submit(
       pose_service.run_calibration,
       calibration_id
   )
   return {"calibration_id": calibration_id, "task_id": task_id}
   ```

3. **可配置查询限制**:
   ```python
   # 添加到 Settings
   max_historical_query_days: int = 7
   max_historical_points: int = 10000
   ```

4. **速率限制**:
   ```python
   from fastapi_limiter import RateLimiter
   
   @router.get("/current", dependencies=[RateLimiter(times=10, seconds=1)])
   async def get_current_pose_estimation(...):
       ...
   ```

5. **批量查询优化**:
   ```python
   # 支持批量区域查询
   @router.post("/zones/batch")
   async def get_zones_batch_occupancy(
       zone_ids: List[str],
       ...
   ):
       # 并行查询多个区域
   ```

6. **缓存机制**:
   ```python
   # 对频繁查询的当前状态添加缓存
   @cache(expire=1)  # 1秒缓存
   async def get_current_pose_estimation(...):
       ...
   ```

7. **WebSocket 实时推送**:
   ```python
   # 与 stream.py 集成，支持姿态数据实时推送
   # 避免客户端频繁轮询 /current 端点
   ```

8. **数据导出功能**:
   ```python
   # 支持历史数据导出为 CSV/JSON
   @router.post("/historical/export")
   async def export_historical_data(
       request: HistoricalDataRequest,
       format: Literal["json", "csv"] = "json"
   ):
       ...
   ```
