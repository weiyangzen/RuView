# v1/src/config/domains.py 研究文档

## 场景与职责

`v1/src/config/domains.py` 是 WiFi-DensePose 项目的**领域配置管理模块**，负责定义和管理与业务领域相关的配置实体。该模块采用分层配置架构，将硬件设备（Router）、空间区域（Zone）、AI 模型（PoseModel）等业务实体抽象为可配置的数据结构。

**核心定位：**
- 领域驱动设计（DDD）中的配置层实现
- 硬件设备、空间区域、AI 模型的配置实体定义
- 领域配置的验证、序列化和持久化支持
- 与业务服务层（HardwareService、PoseService）的配置契约

**适用场景：**
- 多区域（Zone）的 WiFi 覆盖配置
- 多路由器（Router）的 CSI 数据采集配置
- 姿态估计模型（PoseModel）的推理参数配置
- 实时流（Streaming）和告警（Alert）的业务规则配置

## 功能点目的

### 1. 枚举类型定义

| 枚举类 | 用途 | 成员 |
|-------|------|------|
| `ZoneType` | 空间区域类型分类 | ROOM, HALLWAY, ENTRANCE, OUTDOOR, OFFICE, MEETING_ROOM, KITCHEN, BATHROOM, BEDROOM, LIVING_ROOM |
| `ActivityType` | 人体活动类型分类 | STANDING, SITTING, WALKING, LYING, RUNNING, JUMPING, FALLING, UNKNOWN |
| `HardwareType` | WiFi 硬件设备类型 | ROUTER, ACCESS_POINT, REPEATER, MESH_NODE, CUSTOM |

### 2. 配置数据类

| 数据类 | 基类 | 用途 |
|-------|------|------|
| `ZoneConfig` | `@dataclass` | 空间区域配置（边界、检测参数、硬件关联） |
| `RouterConfig` | `@dataclass` | WiFi 设备配置（网络、CSI、位置、校准） |
| `PoseModelConfig` | `BaseModel` (Pydantic) | AI 模型配置（输入尺寸、推理参数、性能设置） |
| `StreamingConfig` | `BaseModel` (Pydantic) | 实时流配置（FPS、缓冲、压缩、WebSocket） |
| `AlertConfig` | `BaseModel` (Pydantic) | 告警通知配置（阈值、通知渠道、速率限制） |

### 3. 领域配置容器

`DomainConfig` 类作为领域配置的聚合根（Aggregate Root），提供：
- 配置实体的增删改查（CRUD）操作
- 配置验证（路由器引用完整性、模型文件存在性检查）
- 配置序列化（to_dict）和反序列化（from_file）
- 默认配置加载（_load_defaults）

### 4. 配置工厂函数

| 函数 | 装饰器 | 用途 |
|------|-------|------|
| `get_domain_config()` | `@lru_cache()` | 获取缓存的领域配置单例 |
| `load_domain_config_from_file()` | - | 从 JSON 文件加载配置 |
| `save_domain_config_to_file()` | - | 保存配置到 JSON 文件 |

## 具体技术实现

### 关键流程

#### 1. DomainConfig 初始化流程

```
DomainConfig.__init__()
    │
    ├──▶ 初始化空字典: zones, routers, pose_models
    ├──▶ 初始化默认配置: streaming=StreamingConfig(), alerts=AlertConfig()
    └──▶ _load_defaults()
            │
            ├──▶ 加载默认姿态模型: densepose_rcnn_R_50_FPN_s1x
            ├──▶ 加载示例区域: living_room (ZoneConfig)
            └──▶ 加载示例路由器: main_router (RouterConfig)
```

#### 2. 配置验证流程

```
DomainConfig.validate_configuration()
    │
    ├──▶ 验证 Zone 配置
    │       ├──▶ 检查 primary_router 是否存在
    │       └──▶ 检查 secondary_routers 是否存在
    │
    ├──▶ 验证 Router 配置
    │       ├──▶ 检查 IP 地址是否配置
    │       └──▶ 检查 MAC 地址是否配置
    │
    └──▶ 验证 PoseModel 配置
            └──▶ 检查模型文件路径是否存在
```

#### 3. 配置序列化流程

```
DomainConfig.to_dict()
    │
    ├──▶ zones: {zone_id: {...}} (ZoneConfig 转 dict)
    ├──▶ routers: {router_id: RouterConfig.to_dict()}
    ├──▶ pose_models: {model_name: PoseModelConfig.dict()} (Pydantic)
    ├──▶ streaming: StreamingConfig.dict() (Pydantic)
    └──▶ alerts: AlertConfig.dict() (Pydantic)
```

### 数据结构详解

#### ZoneConfig (Dataclass)

```python
@dataclass
class ZoneConfig:
    zone_id: str                    # 区域唯一标识
    name: str                       # 区域显示名称
    zone_type: ZoneType             # 区域类型枚举
    description: Optional[str]      # 区域描述
    
    # 物理边界（米）
    x_min: float = 0.0; x_max: float = 10.0
    y_min: float = 0.0; y_max: float = 10.0
    z_min: float = 0.0; z_max: float = 3.0
    
    # 检测设置
    enabled: bool = True
    confidence_threshold: float = 0.5
    max_persons: int = 5
    activity_detection: bool = True
    
    # 硬件关联
    primary_router: Optional[str] = None
    secondary_routers: List[str] = field(default_factory=list)
    
    # 处理设置
    processing_interval: float = 0.1  # 秒
    data_retention_hours: int = 24
    
    # 告警设置
    enable_alerts: bool = False
    alert_threshold: float = 0.8
    alert_activities: List[ActivityType] = field(default_factory=list)
```

#### RouterConfig (Dataclass)

```python
@dataclass
class RouterConfig:
    router_id: str                  # 设备唯一标识
    name: str                       # 设备显示名称
    hardware_type: HardwareType     # 硬件类型枚举
    
    # 网络设置
    ip_address: str
    mac_address: str
    interface: str = "wlan0"
    channel: int = 6
    frequency: float = 2.4  # GHz
    
    # CSI 设置
    csi_enabled: bool = True
    csi_rate: int = 100  # Hz
    csi_subcarriers: int = 56
    antenna_count: int = 3
    
    # 位置（米）
    x_position: float = 0.0
    y_position: float = 0.0
    z_position: float = 2.5  # 典型天花板安装高度
    
    # 校准
    calibrated: bool = False
    calibration_data: Optional[Dict[str, Any]] = None
    
    # 状态
    enabled: bool = True
    last_seen: Optional[str] = None
    
    # 性能设置
    max_connections: int = 50
    power_level: int = 20  # dBm
```

#### PoseModelConfig (Pydantic BaseModel)

```python
class PoseModelConfig(BaseModel):
    model_name: str                 # 模型名称
    model_path: str                 # 模型文件路径
    model_type: str = "densepose"   # 模型类型
    
    # 输入设置
    input_width: int = 256
    input_height: int = 256
    input_channels: int = 3
    
    # 处理设置
    batch_size: int = 1
    confidence_threshold: float = 0.5
    nms_threshold: float = 0.4
    
    # 输出设置
    max_detections: int = 10
    keypoint_count: int = 17
    
    # 性能设置
    use_gpu: bool = True
    gpu_memory_fraction: float = 0.5
    num_threads: int = 4
    
    # 验证器
    @validator("confidence_threshold", "nms_threshold", "gpu_memory_fraction")
    def validate_thresholds(cls, v):
        if not 0.0 <= v <= 1.0:
            raise ValueError("Threshold must be between 0.0 and 1.0")
        return v
```

## 关键代码路径与文件引用

### 调用方（谁使用 DomainConfig）

| 文件路径 | 使用方式 | 用途 |
|---------|---------|------|
| `v1/src/api/dependencies.py:13` | `from src.config.domains import get_domain_config` | FastAPI 依赖注入获取领域配置 |
| `v1/src/api/main.py:19` | `from src.config.domains import get_domain_config` | API 信息端点获取配置统计 |
| `v1/src/services/hardware_service.py:14` | `from src.config.domains import DomainConfig` | 硬件服务获取路由器配置 |
| `v1/src/services/pose_service.py:18` | `from src.config.domains import DomainConfig` | 姿态服务获取模型配置 |
| `v1/src/services/stream_service.py:16` | `from src.config.domains import DomainConfig` | 流服务获取流配置 |
| `v1/src/config/__init__.py:6` | `from .domains import DomainConfig, get_domain_config` | 包入口重新导出 |
| `v1/src/config.py:12` | `from src.config.domains import DomainConfig, get_domain_config` | 配置管理器聚合 |
| `v1/tests/integration/test_authentication.py` | Mock DomainConfig | 认证测试中的领域配置模拟 |

### 配置使用场景

```python
# 硬件服务中获取路由器配置 (hardware_service.py:112)
routers = self.domain_config.get_all_routers()

# 依赖注入中获取区域配置 (dependencies.py:178)
domain_config = get_domain_config()
zone = domain_config.get_zone(zone_id)

# API 信息端点获取配置统计 (api/main.py:290-302)
domain_config = get_domain_config()
return {
    "configuration": {
        "zones": len(domain_config.zones),
        "routers": len(domain_config.routers),
        "pose_models": len(domain_config.pose_models)
    }
}
```

## 依赖与外部交互

### 内部依赖

```
v1/src/config/domains.py
    ├── typing: Dict, List, Optional, Any
    ├── dataclasses: dataclass, field
    ├── enum: Enum
    ├── functools: lru_cache
    └── pydantic: BaseModel, Field, validator
```

### 外部依赖（第三方库）

| 库 | 用途 | 版本要求 |
|---|------|---------|
| `pydantic` | 配置验证和序列化 | >=2.5.0 |
| `pydantic-settings` | 设置管理（间接） | >=2.1.0 |

### 运行时依赖

- 文件系统访问：验证模型文件路径存在性（`os.path.exists`）
- JSON 序列化：配置持久化（`json.load`, `json.dump`）

## 风险、边界与改进建议

### 当前风险

| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| 混合使用 Dataclass 和 Pydantic | 中 | 两种模型体系的序列化方式不一致（`to_dict()` vs `dict()`），易混淆 |
| 默认配置硬编码 | 低 | `_load_defaults()` 中的示例配置可能在生产环境被误用 |
| 文件路径验证 | 中 | `validate_configuration()` 在模型文件不存在时仅返回警告，不阻止启动 |
| 无配置热重载 | 中 | `@lru_cache()` 缓存导致运行时配置变更需要重启应用 |
| 缺乏配置版本控制 | 低 | 配置结构变更时无迁移机制 |

### 边界情况

1. **Zone-Router 引用完整性**
   - Zone 配置中的 `primary_router` 和 `secondary_routers` 引用可能指向不存在的 Router
   - `validate_configuration()` 会检测此类问题，但不自动修复

2. **模型文件路径验证**
   - 验证时检查文件存在性，但不验证文件格式或内容有效性
   - 相对路径解析依赖于当前工作目录

3. **配置加载异常处理**
   - `load_domain_config_from_file()` 捕获所有异常并包装为 `ValueError`
   - 部分加载失败时不会回滚已加载的配置

### 改进建议

1. **统一配置模型体系**
   ```python
   # 建议全部使用 Pydantic v2
   from pydantic import BaseModel, Field
   
   class ZoneConfig(BaseModel):  # 替代 @dataclass
       ...
   ```

2. **添加配置版本和迁移机制**
   ```python
   class DomainConfig:
       CONFIG_VERSION = "1.0"
       
       def __init__(self):
           self._config_version = self.CONFIG_VERSION
           ...
   ```

3. **实现配置热重载**
   ```python
   def reload_domain_config():
       get_domain_config.cache_clear()
       return get_domain_config()
   ```

4. **增强验证器**
   - 添加 IP 地址格式验证（使用 `pydantic.networks.IPvAnyAddress`）
   - 添加 MAC 地址格式验证
   - 添加区域边界合理性验证（x_min < x_max）

5. **配置加密支持**
   - 敏感字段（如路由器密码）支持加密存储
   - 集成密钥管理服务

6. **异步配置加载**
   ```python
   async def load_domain_config_from_file_async(file_path: str) -> DomainConfig:
       import aiofiles
       async with aiofiles.open(file_path, 'r') as f:
           data = json.loads(await f.read())
       ...
   ```

### 测试建议

- 验证所有枚举类型的成员完整性
- 测试配置验证器（阈值范围、FPS 范围等）
- 测试配置序列化/反序列化的往返一致性
- 测试文件加载/保存的异常处理
- 测试 Zone-Router 引用完整性验证
