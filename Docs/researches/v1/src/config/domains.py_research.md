# v1/src/config/domains.py 研究文档

## 场景与职责

`v1/src/config/domains.py` 是 WiFi-DensePose 项目的领域配置模块，负责管理 WiFi 姿态估计系统的领域特定配置。该模块定义了检测区域（Zone）、WiFi 设备（Router）、姿态模型（Pose Model）以及流媒体和告警配置的数据结构和业务规则。

### 核心职责

1. **领域模型定义**：定义 Zone、Router、PoseModel 等核心领域实体的配置结构
2. **配置验证**：使用 Pydantic 和 dataclass 进行配置数据验证
3. **配置持久化**：支持从 JSON 文件加载和保存配置
4. **配置关系管理**：管理 Zone 与 Router 之间的多对多关系
5. **默认配置提供**：提供开箱即用的默认配置示例

---

## 功能点目的

### 1. 枚举类型定义

| 枚举类型 | 值 | 用途 |
|---------|-----|------|
| `ZoneType` | room, hallway, entrance, outdoor, office, meeting_room, kitchen, bathroom, bedroom, living_room | 定义检测区域的空间类型 |
| `ActivityType` | standing, sitting, walking, lying, running, jumping, falling, unknown | 定义人体活动分类 |
| `HardwareType` | router, access_point, repeater, mesh_node, custom | 定义 WiFi 设备类型 |

### 2. 配置数据类

#### ZoneConfig (dataclass)
- **职责**：定义姿态检测区域的物理边界和检测参数
- **关键字段**：
  - 物理边界：`x_min/max`, `y_min/max`, `z_min/max`（单位：米）
  - 检测设置：`confidence_threshold`, `max_persons`, `activity_detection`
  - 硬件分配：`primary_router`, `secondary_routers`
  - 处理设置：`processing_interval`, `data_retention_hours`
  - 告警设置：`enable_alerts`, `alert_threshold`, `alert_activities`

#### RouterConfig (dataclass)
- **职责**：定义 WiFi 路由器/设备的连接和 CSI 采集参数
- **关键字段**：
  - 网络设置：`ip_address`, `mac_address`, `interface`, `channel`, `frequency`
  - CSI 设置：`csi_enabled`, `csi_rate`, `csi_subcarriers`, `antenna_count`
  - 空间位置：`x_position`, `y_position`, `z_position`（用于三角定位）
  - 校准状态：`calibrated`, `calibration_data`
- **方法**：`to_dict()` - 序列化为字典格式

#### PoseModelConfig (Pydantic BaseModel)
- **职责**：定义姿态估计模型的推理参数
- **关键字段**：
  - 模型设置：`model_name`, `model_path`, `model_type`
  - 输入设置：`input_width`, `input_height`, `input_channels`
  - 处理设置：`batch_size`, `confidence_threshold`, `nms_threshold`
  - 性能设置：`use_gpu`, `gpu_memory_fraction`, `num_threads`
- **验证器**：`validate_thresholds` - 确保阈值在 [0.0, 1.0] 范围内

#### StreamingConfig (Pydantic BaseModel)
- **职责**：定义实时数据流的传输参数
- **关键字段**：
  - 流设置：`fps`, `resolution`, `quality`
  - 缓冲设置：`buffer_size`, `max_latency_ms`
  - 压缩设置：`compression_enabled`, `compression_level`
  - WebSocket 设置：`ping_interval`, `timeout`, `max_connections`
  - 数据过滤：`min_confidence`, `include_metadata`
- **验证器**：`validate_fps` (1-60), `validate_compression_level` (1-9)

#### AlertConfig (Pydantic BaseModel)
- **职责**：定义告警和通知规则
- **关键字段**：
  - 告警类型：`enable_pose_alerts`, `enable_activity_alerts`, `enable_zone_alerts`, `enable_system_alerts`
  - 阈值设置：`confidence_threshold`, `duration_threshold`
  - 触发活动：`alert_activities`（默认包含 FALLING）
  - 通知渠道：`email_enabled`, `webhook_enabled`, `sms_enabled`
  - 速率限制：`max_alerts_per_hour`, `cooldown_minutes`

### 3. DomainConfig 主容器类

**职责**：统一管理所有领域配置，提供 CRUD 操作和验证

**核心方法**：

| 方法 | 功能 |
|------|------|
| `add_zone(zone)` | 添加区域配置 |
| `add_router(router)` | 添加路由器配置 |
| `add_pose_model(model)` | 添加姿态模型配置 |
| `get_zone(zone_id)` | 获取指定区域 |
| `get_router(router_id)` | 获取指定路由器 |
| `get_pose_model(model_name)` | 获取指定模型 |
| `get_zones_for_router(router_id)` | 获取使用指定路由器的所有区域 |
| `get_routers_for_zone(zone_id)` | 获取指定区域绑定的所有路由器 |
| `validate_configuration()` | 验证配置完整性，返回问题列表 |
| `to_dict()` | 序列化整个配置为字典 |

**默认配置加载** (`_load_defaults`)：
- 默认姿态模型：`densepose_rcnn_R_50_FPN_s1x`
- 示例区域：`living_room` (5m x 4m x 3m)
- 示例路由器：`main_router` (192.168.1.1)

### 4. 配置持久化函数

| 函数 | 功能 |
|------|------|
| `get_domain_config()` | 获取缓存的 DomainConfig 单例（LRU 缓存） |
| `load_domain_config_from_file(file_path)` | 从 JSON 文件加载配置 |
| `save_domain_config_to_file(config, file_path)` | 保存配置到 JSON 文件 |

---

## 具体技术实现

### 关键流程

#### 1. 配置验证流程
```python
def validate_configuration(self) -> List[str]:
    issues = []
    
    # 1. 验证区域配置
    for zone_id, zone in self.zones.items():
        # 检查主路由器是否存在
        if zone.primary_router and zone.primary_router not in self.routers:
            issues.append(f"Zone {zone_id} references unknown primary router")
        
        # 检查辅助路由器是否存在
        for router_id in zone.secondary_routers:
            if router_id not in self.routers:
                issues.append(f"Zone {zone_id} references unknown secondary router")
    
    # 2. 验证路由器配置
    for router_id, router in self.routers.items():
        if not router.ip_address:
            issues.append(f"Router {router_id} missing IP address")
        if not router.mac_address:
            issues.append(f"Router {router_id} missing MAC address")
    
    # 3. 验证姿态模型
    for model_name, model in self.pose_models.items():
        if not os.path.exists(model.model_path):
            issues.append(f"Pose model {model_name} file not found")
    
    return issues
```

#### 2. 配置加载流程
```python
def load_domain_config_from_file(file_path: str) -> DomainConfig:
    config = DomainConfig()
    
    with open(file_path, 'r') as f:
        data = json.load(f)
    
    # 加载区域（使用 dataclass 的 **kwargs 构造）
    for zone_data in data.get("zones", []):
        zone = ZoneConfig(**zone_data)
        config.add_zone(zone)
    
    # 加载路由器
    for router_data in data.get("routers", []):
        router = RouterConfig(**router_data)
        config.add_router(router)
    
    # 加载姿态模型（使用 Pydantic 的 **kwargs 构造）
    for model_data in data.get("pose_models", []):
        model = PoseModelConfig(**model_data)
        config.add_pose_model(model)
    
    # 加载流媒体和告警配置
    if "streaming" in data:
        config.streaming = StreamingConfig(**data["streaming"])
    if "alerts" in data:
        config.alerts = AlertConfig(**data["alerts"])
    
    return config
```

### 数据结构关系

```
DomainConfig (容器)
├── zones: Dict[str, ZoneConfig]
│   └── ZoneConfig
│       ├── zone_id, name, zone_type
│       ├── boundaries (x/y/z min/max)
│       ├── primary_router: str (引用 routers)
│       └── secondary_routers: List[str] (引用 routers)
├── routers: Dict[str, RouterConfig]
│   └── RouterConfig
│       ├── router_id, name, hardware_type
│       ├── network (ip_address, mac_address)
│       ├── csi_settings (rate, subcarriers, antennas)
│       └── position (x, y, z)
├── pose_models: Dict[str, PoseModelConfig]
│   └── PoseModelConfig (Pydantic)
│       ├── model_name, model_path, model_type
│       ├── input_dims (width, height, channels)
│       └── performance (gpu, threads, batch_size)
├── streaming: StreamingConfig (Pydantic)
│   ├── fps, resolution, quality
│   ├── buffer_size, max_latency_ms
│   └── websocket settings
└── alerts: AlertConfig (Pydantic)
    ├── alert_type toggles
    ├── thresholds
    └── notification channels
```

---

## 关键代码路径与文件引用

### 调用方分析

| 文件路径 | 使用方式 | 用途 |
|---------|---------|------|
| `v1/src/config/__init__.py` | `DomainConfig`, `get_domain_config` | 包导出 |
| `v1/src/api/dependencies.py` | `get_domain_config` | 依赖注入，验证 zone/router 访问权限 |
| `v1/src/api/main.py` | `get_domain_config` | API 信息端点，返回配置统计 |
| `v1/src/services/pose_service.py` | `DomainConfig` | 姿态估计服务，获取模型配置 |
| `v1/src/services/hardware_service.py` | `DomainConfig` | 硬件服务，获取路由器配置 |
| `v1/src/services/stream_service.py` | `DomainConfig` | 流服务，获取流媒体配置 |
| `v1/tests/integration/test_authentication.py` | `MockDomainConfig` | 测试中的领域配置模拟 |

### 被调用方分析

| 被调用模块/库 | 用途 |
|--------------|------|
| `pydantic.BaseModel` | Pydantic 配置类的基类 |
| `pydantic.Field` | 字段定义和元数据 |
| `pydantic.validator` | 自定义验证逻辑 |
| `dataclasses.dataclass` | 简单数据类的装饰器 |
| `dataclasses.field` | 默认值工厂（如 `default_factory=list`） |
| `enum.Enum` | 枚举类型定义 |
| `functools.lru_cache` | `get_domain_config()` 缓存 |

---

## 依赖与外部交互

### 第三方依赖

| 依赖包 | 用途 |
|-------|------|
| `pydantic` | 配置验证和序列化（StreamingConfig, AlertConfig, PoseModelConfig） |

### 内部依赖

无直接内部依赖，但被 `src.config.__init__.py` 导入并重新导出。

### 配置持久化格式

```json
{
  "zones": {
    "zone_id": {
      "zone_id": "...",
      "name": "...",
      "zone_type": "living_room",
      "boundaries": {"x_min": 0, "x_max": 5, ...},
      "settings": {"enabled": true, ...},
      "hardware": {"primary_router": "...", "secondary_routers": []}
    }
  },
  "routers": {...},
  "pose_models": {...},
  "streaming": {...},
  "alerts": {...}
}
```

---

## 风险、边界与改进建议

### 潜在风险

1. **配置验证不完整**
   - 当前 `validate_configuration()` 仅检查引用关系和文件存在性
   - 未验证数值范围（如坐标是否合理、IP 地址格式等）
   - **建议**：添加更多验证规则，如 IP 格式验证、坐标范围验证

2. **默认配置的安全风险**
   - `_load_defaults()` 包含示例路由器的默认 IP 和 MAC 地址
   - 生产环境可能误用默认配置
   - **建议**：生产环境强制要求配置文件，禁用默认配置

3. **Pydantic v1/v2 兼容性**
   - 代码使用 `validator` 装饰器（Pydantic v1 风格）
   - Pydantic v2 推荐使用 `field_validator`
   - **建议**：迁移到 Pydantic v2 的 `field_validator` 语法

4. **线程安全问题**
   - `DomainConfig` 类没有同步机制
   - 多线程环境下修改配置可能导致竞态条件
   - **建议**：添加线程锁或改用不可变配置模式

### 边界情况

1. **空配置场景**
   - `DomainConfig()` 构造后会自动加载默认配置
   - 如需真正空配置，需要清除 `_load_defaults()` 添加的数据

2. **循环引用检测**
   - 当前未检测 zone 与 router 之间的循环引用
   - 理论上不会出现，但复杂配置可能有问题

3. **文件加载错误处理**
   - `load_domain_config_from_file()` 捕获所有异常并包装为 `ValueError`
   - 丢失了原始异常信息，不利于调试

### 改进建议

1. **增强验证器**
   ```python
   @validator("ip_address")
   def validate_ip(cls, v):
       import ipaddress
       try:
           ipaddress.ip_address(v)
       except ValueError:
           raise ValueError(f"Invalid IP address: {v}")
       return v
   
   @validator("mac_address")
   def validate_mac(cls, v):
       import re
       if not re.match(r"^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$", v):
           raise ValueError(f"Invalid MAC address format: {v}")
       return v
   ```

2. **配置版本控制**
   ```python
   class DomainConfig:
       CONFIG_VERSION = "1.0.0"
       
       def __init__(self):
           self.config_version = self.CONFIG_VERSION
           # ...
       
       def validate_configuration(self) -> List[str]:
           issues = []
           if getattr(self, 'config_version', None) != self.CONFIG_VERSION:
               issues.append(f"Config version mismatch")
           # ...
   ```

3. **不可变配置模式**
   ```python
   @dataclass(frozen=True)
   class ZoneConfig:
       """Immutable zone configuration"""
       # ...
   
   class DomainConfig:
       def __init__(self):
           self._zones: Dict[str, ZoneConfig] = {}
           self._lock = threading.RLock()
       
       def add_zone(self, zone: ZoneConfig):
           with self._lock:
               self._zones[zone.zone_id] = zone
   ```

4. **更好的错误信息**
   ```python
   def load_domain_config_from_file(file_path: str) -> DomainConfig:
       try:
           with open(file_path, 'r') as f:
               data = json.load(f)
       except FileNotFoundError:
           raise ValueError(f"Configuration file not found: {file_path}")
       except json.JSONDecodeError as e:
           raise ValueError(f"Invalid JSON in configuration file: {e}")
       # ...
   ```

5. **环境感知默认配置**
   ```python
   def _load_defaults(self):
       # 仅在开发环境加载默认配置
       import os
       if os.getenv("ENVIRONMENT") == "production":
           return
       # ... 加载默认配置
   ```

---

## 附录：配置类详细字段

### ZoneConfig 完整字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| zone_id | str | 必填 | 区域唯一标识 |
| name | str | 必填 | 区域显示名称 |
| zone_type | ZoneType | 必填 | 区域类型枚举 |
| description | Optional[str] | None | 区域描述 |
| x_min/max | float | 0.0/10.0 | X轴边界（米） |
| y_min/max | float | 0.0/10.0 | Y轴边界（米） |
| z_min/max | float | 0.0/3.0 | Z轴边界（米） |
| enabled | bool | True | 是否启用 |
| confidence_threshold | float | 0.5 | 检测置信度阈值 |
| max_persons | int | 5 | 最大检测人数 |
| activity_detection | bool | True | 是否检测活动 |
| primary_router | Optional[str] | None | 主路由器ID |
| secondary_routers | List[str] | [] | 辅助路由器ID列表 |
| processing_interval | float | 0.1 | 处理间隔（秒） |
| data_retention_hours | int | 24 | 数据保留时间 |
| enable_alerts | bool | False | 是否启用告警 |
| alert_threshold | float | 0.8 | 告警阈值 |
| alert_activities | List[ActivityType] | [] | 触发告警的活动 |

### RouterConfig 完整字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| router_id | str | 必填 | 路由器唯一标识 |
| name | str | 必填 | 路由器显示名称 |
| hardware_type | HardwareType | 必填 | 硬件类型枚举 |
| ip_address | str | 必填 | IP地址 |
| mac_address | str | 必填 | MAC地址 |
| interface | str | "wlan0" | 无线接口 |
| channel | int | 6 | WiFi信道 |
| frequency | float | 2.4 | 频率（GHz） |
| csi_enabled | bool | True | 是否启用CSI |
| csi_rate | int | 100 | CSI采样率（Hz） |
| csi_subcarriers | int | 56 | 子载波数量 |
| antenna_count | int | 3 | 天线数量 |
| x/y/z_position | float | 0.0/0.0/2.5 | 空间位置（米） |
| calibrated | bool | False | 是否已校准 |
| calibration_data | Optional[Dict] | None | 校准数据 |
| enabled | bool | True | 是否启用 |
| last_seen | Optional[str] | None | 最后在线时间 |
| max_connections | int | 50 | 最大连接数 |
| power_level | int | 20 | 发射功率（dBm） |

---

*文档生成时间：2026-04-05*
*研究范围：v1/src/config/domains.py 及其调用方/被调用方*
