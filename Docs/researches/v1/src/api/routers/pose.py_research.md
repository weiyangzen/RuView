# v1/src/api/routers/pose.py 研究文档

## 场景与职责

`pose.py` 是 WiFi-DensePose API 的姿态估计核心路由模块，提供基于 WiFi CSI (Channel State Information) 数据的人体姿态估计、区域占用分析、历史数据查询和系统校准功能。该模块是系统的核心业务接口，连接前端应用与底层姿态估计服务。

**核心职责：**
- 实时姿态估计（当前帧分析）
- 自定义参数姿态分析
- 区域占用监控（单区域/全区域）
- 历史数据查询与聚合
- 活动检测查询
- 系统校准管理
- 统计分析

## 功能点目的

| 端点 | 方法 | 认证 | 功能目的 |
|------|------|------|----------|
| `/current` | GET | 可选 | 获取当前姿态估计结果 |
| `/analyze` | POST | 必需 | 使用自定义参数触发姿态分析 |
| `/zones/{zone_id}/occupancy` | GET | 可选 | 获取指定区域的占用情况 |
| `/zones/summary` | GET | 可选 | 获取所有区域的占用摘要 |
| `/historical` | POST | 必需 | 查询历史姿态数据（支持聚合） |
| `/activities` | GET | 可选 | 获取最近检测到的活动 |
| `/calibrate` | POST | 必需 | 启动系统校准流程 |
| `/calibration/status` | GET | 必需 | 获取校准状态 |
| `/stats` | GET | 可选 | 获取姿态估计统计数据 |

## 具体技术实现

### 关键数据结构

#### 请求模型

```python
class PoseEstimationRequest(BaseModel):
    """姿态估计请求模型"""
    zone_ids: Optional[List[str]] = None          # 指定分析区域
    confidence_threshold: Optional[float] = None  # 置信度阈值 (0.0-1.0)
    max_persons: Optional[int] = None             # 最大检测人数 (1-50)
    include_keypoints: bool = True                # 是否包含关键点
    include_segmentation: bool = False            # 是否包含分割掩码

class HistoricalDataRequest(BaseModel):
    """历史数据查询请求"""
    start_time: datetime                          # 查询开始时间
    end_time: datetime                            # 查询结束时间
    zone_ids: Optional[List[str]] = None          # 区域过滤
    aggregation_interval: int = 300               # 聚合间隔秒数 (60-3600)
    include_raw_data: bool = False                # 是否包含原始数据
```

#### 响应模型

```python
class PersonPose(BaseModel):
    """单个人体姿态数据"""
    person_id: str                                # 人员唯一标识
    confidence: float                             # 检测置信度
    bounding_box: Dict[str, float]                # 边界框 (x, y, width, height)
    keypoints: Optional[List[Dict[str, Any]]]     # 关键点列表
    segmentation: Optional[Dict[str, Any]]        # 分割数据
    zone_id: Optional[str]                        # 所在区域
    activity: Optional[str]                       # 检测到的活动
    timestamp: datetime                           # 检测时间戳

class PoseEstimationResponse(BaseModel):
    """姿态估计响应"""
    timestamp: datetime                           # 分析时间戳
    frame_id: str                                 # 帧唯一标识
    persons: List[PersonPose]                     # 检测到的人员列表
    zone_summary: Dict[str, int]                  # 各区域人数统计
    processing_time_ms: float                     # 处理耗时(毫秒)
    metadata: Dict[str, Any]                      # 附加元数据
```

### 核心流程

#### 1. 实时姿态估计流程

```
GET /current
    │
    ├── 依赖注入
    │   ├── PoseEstimationRequest (查询参数)
    │   ├── PoseService (服务实例)
    │   └── current_user (可选认证)
    │
    ├── 调用 pose_service.estimate_poses()
    │   ├── zone_ids: 指定区域过滤
    │   ├── confidence_threshold: 置信度阈值
    │   ├── max_persons: 最大人数限制
    │   ├── include_keypoints: 是否包含关键点
    │   └── include_segmentation: 是否包含分割
    │
    └── 返回 PoseEstimationResponse
```

#### 2. 自定义分析流程（支持后台任务）

```
POST /analyze
    │
    ├── 依赖注入
    │   ├── PoseEstimationRequest (请求体)
    │   ├── BackgroundTasks (后台任务)
    │   ├── PoseService
    │   └── require_auth (强制认证)
    │
    ├── 调用 pose_service.analyze_with_params()
    │
    ├── 条件触发后台处理
    │   └── if include_segmentation:
    │       └── background_tasks.add_task(
    │           pose_service.process_segmentation_data, frame_id)
    │
    └── 返回 PoseEstimationResponse
```

#### 3. 历史数据查询流程

```
POST /historical
    │
    ├── 输入验证
    │   ├── end_time > start_time (400 错误)
    │   └── 时间范围 <= 7 天 (400 错误)
    │
    ├── 调用 pose_service.get_historical_data()
    │   ├── 时间范围过滤
    │   ├── 区域过滤
    │   ├── 按 interval 聚合
    │   └── 可选原始数据
    │
    └── 返回结构化历史数据
```

#### 4. 校准流程

```
POST /calibrate
    │
    ├── 检查校准状态
    │   └── if is_calibrating(): 返回 409 Conflict
    │
    ├── 启动校准
    │   ├── calibration_id = await pose_service.start_calibration()
    │   └── background_tasks.add_task(pose_service.run_calibration, calibration_id)
    │
    └── 返回 calibration_id 和预计耗时
```

### 依赖注入机制

```python
# 服务依赖（带缓存）
from src.api.dependencies import get_pose_service, get_hardware_service

# 认证依赖
from src.api.dependencies import get_current_user, require_auth

# 端点示例
@router.get("/current", response_model=PoseEstimationResponse)
async def get_current_pose_estimation(
    request: PoseEstimationRequest = Depends(),           # 自动解析查询参数
    pose_service: PoseService = Depends(get_pose_service), # 单例服务
    current_user: Optional[Dict] = Depends(get_current_user)  # 可选认证
):
    ...
```

## 关键代码路径与文件引用

### 内部依赖

```
pose.py
    ├── src.api.dependencies
    │   ├── get_pose_service         # 获取姿态服务实例
    │   ├── get_hardware_service     # 获取硬件服务实例
    │   ├── get_current_user         # 可选认证
    │   └── require_auth             # 强制认证
    ├── src.services.pose_service
    │   └── PoseService              # 姿态估计服务类
    ├── src.services.hardware_service
    │   └── HardwareService          # 硬件服务类
    └── src.config.settings
        └── get_settings             # 配置获取
```

### 服务层交互

```
pose.py (Router Layer)
    │
    ├──▶ PoseService (Service Layer)
    │       ├── estimate_poses()           # 实时估计
    │       ├── analyze_with_params()      # 自定义分析
    │       ├── get_zone_occupancy()       # 区域占用
    │       ├── get_zones_summary()        # 区域摘要
    │       ├── get_historical_data()      # 历史数据
    │       ├── get_recent_activities()    # 活动检测
    │       ├── start_calibration()        # 启动校准
    │       ├── get_calibration_status()   # 校准状态
    │       └── get_statistics()           # 统计分析
    │
    └──▶ HardwareService (Service Layer)
            └── 校准时的硬件交互
```

### 被引用路径

```
v1/src/api/main.py
    └── from src.api.routers import pose
        └── app.include_router(
            pose.router,
            prefix=f"{settings.api_prefix}/pose",
            tags=["Pose Estimation"]
        )
```

## 依赖与外部交互

### 第三方依赖

| 依赖 | 用途 |
|------|------|
| fastapi | APIRouter, Depends, HTTPException, Query, BackgroundTasks |
| pydantic | BaseModel, Field 数据验证 |
| typing | 类型注解支持 |
| datetime | 时间处理 |

### 数据流

```
┌─────────────────────────────────────────────────────────────────┐
│                         pose.py                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  HTTP Request                                                    │
│      │                                                           │
│      ▼                                                           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │   Request   │───▶│   Pydantic  │───▶│   PoseEstimation    │  │
│  │   Parsing   │    │  Validation │    │      Request        │  │
│  └─────────────┘    └─────────────┘    └─────────────────────┘  │
│                                                   │               │
│  ┌─────────────┐    ┌─────────────┐              ▼               │
│  │   Response  │◀───│   Format    │◀──┌─────────────────────┐  │
│  │  (JSON)     │    │   Output    │   │   PoseService       │  │
│  └─────────────┘    └─────────────┘   │   estimate_poses()  │  │
│                                       └─────────────────────┘  │
│                                                   │               │
│                                                   ▼               │
│                                       ┌─────────────────────┐    │
│                                       │   CSI Processor     │    │
│                                       │   DensePose Model   │    │
│                                       │   Modality Trans.   │    │
│                                       └─────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **后台任务无状态跟踪**
   - 问题：`/analyze` 的分割处理后台任务提交后无法查询状态
   - 位置：第 165-169 行
   - 建议：返回任务 ID，支持任务状态查询

2. **校准并发控制**
   - 问题：虽然检查了 `is_calibrating()`，但非原子操作，存在竞态条件
   - 位置：第 332-336 行
   - 建议：使用分布式锁或原子操作

3. **历史数据查询范围限制**
   - 问题：7 天限制为硬编码
   - 位置：第 255-260 行
   - 建议：移至配置文件

4. **区域 ID 处理不一致**
   - 问题：部分端点使用路径参数，部分使用查询参数
   - 建议：统一参数传递方式

### 边界条件

| 场景 | 处理行为 |
|------|----------|
| 区域不存在 | 返回 404 Not Found |
| 时间范围无效 | 返回 400 Bad Request |
| 校准进行中 | 返回 409 Conflict |
| 服务未就绪 | 抛出 500 Internal Server Error |
| 无权限访问 | 401/403 由依赖层处理 |

### 改进建议

1. **任务状态跟踪**

```python
# 添加后台任务管理
from typing import Dict
_task_status: Dict[str, Dict] = {}

@router.post("/analyze")
async def analyze_pose_data(...):
    task_id = str(uuid.uuid4())
    _task_status[task_id] = {"status": "pending", "frame_id": result["frame_id"]}
    
    background_tasks.add_task(
        _process_with_tracking,
        task_id,
        pose_service,
        result["frame_id"]
    )
    
    return {"task_id": task_id, **result}

@router.get("/tasks/{task_id}")
async def get_task_status(task_id: str):
    return _task_status.get(task_id, {"status": "not_found"})
```

2. **批量区域查询优化**

```python
# 当前逐个查询改为批量查询
@router.post("/zones/batch")
async def get_zones_batch(
    zone_ids: List[str],
    pose_service: PoseService = Depends(get_pose_service)
):
    """批量获取多个区域数据"""
    results = await asyncio.gather(
        *[pose_service.get_zone_occupancy(zid) for zid in zone_ids],
        return_exceptions=True
    )
    return {"zones": {zid: result for zid, result in zip(zone_ids, results)}}
```

3. **响应缓存**

```python
from fastapi_cache.decorator import cache

@router.get("/current")
@cache(expire=1)  # 缓存 1 秒，避免高频请求压垮服务
async def get_current_pose_estimation(...):
    ...
```

4. **WebSocket 实时推送**

```python
# 添加 WebSocket 端点用于实时姿态推送
@router.websocket("/ws/realtime")
async def websocket_pose_stream(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            result = await pose_service.estimate_poses()
            await websocket.send_json(result)
            await asyncio.sleep(0.033)  # 30 FPS
    except WebSocketDisconnect:
        pass
```

5. **请求限流细化**

```python
from fastapi_limiter.depends import RateLimiter

@router.post("/historical")
async def get_historical_data(
    ...,
    rate_limit: bool = Depends(RateLimiter(times=10, seconds=60))
):
    """历史数据查询限流：每分钟 10 次"""
    ...
```

6. **OpenAPI 增强**

```python
@router.get(
    "/current",
    response_model=PoseEstimationResponse,
    summary="获取当前姿态估计",
    description="基于 WiFi CSI 数据获取当前检测到的人体姿态",
    responses={
        200: {"description": "成功返回姿态数据"},
        500: {"description": "姿态估计服务异常"}
    }
)
```
