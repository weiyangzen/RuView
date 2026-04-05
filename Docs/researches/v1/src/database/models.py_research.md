# v1/src/database/models.py 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标

`models.py` 是 WiFi-DensePose API 的核心数据模型定义文件，使用 SQLAlchemy ORM 定义了所有数据库表结构。它负责：
- **实体建模**：定义设备、会话、CSI数据、姿态检测等核心实体
- **关系映射**：建立实体间的关联（一对多、外键约束）
- **数据验证**：通过 SQLAlchemy 验证器确保数据完整性
- **序列化支持**：提供 `to_dict()` 方法便于 API 响应

### 1.2 业务实体

```
┌─────────────────────────────────────────────────────────────────┐
│                        Entity Relationship                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐         ┌──────────────┐                      │
│  │    Device    │◄────────┤   Session    │                      │
│  │  (设备)       │  1:N    │   (会话)      │                      │
│  └──────┬───────┘         └──────┬───────┘                      │
│         │                        │                               │
│         │ 1:N                    │ 1:N                           │
│         ▼                        ▼                               │
│  ┌──────────────┐         ┌──────────────┐                      │
│  │   CSIData    │         │PoseDetection │                      │
│  │  (CSI数据)   │         │  (姿态检测)   │                      │
│  └──────────────┘         └──────────────┘                      │
│                                                                  │
│  ┌──────────────┐         ┌──────────────┐                      │
│  │ SystemMetric │         │   AuditLog   │                      │
│  │  (系统指标)   │         │   (审计日志)  │                      │
│  └──────────────┘         └──────────────┘                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 使用场景

| 场景 | 说明 |
|------|------|
| API 响应 | 模型实例通过 `to_dict()` 转为 JSON |
| 数据存储 | ORM 自动处理数据库插入/更新 |
| 数据查询 | 通过关系属性进行关联查询 |
| 数据验证 | 模型创建时自动验证字段值 |

---

## 2. 功能点目的

### 2.1 模型清单

| 模型 | 表名 | 用途 | 核心字段 |
|------|------|------|----------|
| `Device` | devices | WiFi 设备和传感器 | mac_address, status, location |
| `Session` | sessions | 数据采集会话 | device_id, status, duration |
| `CSIData` | csi_data | CSI 原始数据 | amplitude, phase, rssi, snr |
| `PoseDetection` | pose_detections | 姿态检测结果 | keypoints, confidence |
| `SystemMetric` | system_metrics | 系统监控指标 | metric_name, value, labels |
| `AuditLog` | audit_logs | 审计日志 | event_type, user_id, changes |

### 2.2 Mixin 复用

```python
# 时间戳 Mixin - 自动管理创建/更新时间
class TimestampMixin:
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now())

# UUID Mixin - 统一主键生成
class UUIDMixin:
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
```

### 2.3 枚举定义

```python
class DeviceStatus(str, Enum):
    ACTIVE = "active"           # 设备在线工作
    INACTIVE = "inactive"       # 设备离线
    MAINTENANCE = "maintenance" # 维护模式
    ERROR = "error"             # 设备故障

class SessionStatus(str, Enum):
    ACTIVE = "active"           # 会话进行中
    COMPLETED = "completed"     # 正常完成
    FAILED = "failed"           # 执行失败
    CANCELLED = "cancelled"     # 手动取消

class ProcessingStatus(str, Enum):
    PENDING = "pending"         # 等待处理
    PROCESSING = "processing"   # 处理中
    COMPLETED = "completed"     # 处理完成
    FAILED = "failed"           # 处理失败
```

---

## 3. 具体技术实现

### 3.1 Device 模型（设备）

```python
class Device(Base, UUIDMixin, TimestampMixin):
    """WiFi 路由器和传感器设备模型"""
    __tablename__ = "devices"
    
    # 基本信息
    name = Column(String(255), nullable=False)
    device_type = Column(String(50), nullable=False)  # router, sensor
    mac_address = Column(String(17), unique=True, nullable=False)
    ip_address = Column(String(45), nullable=True)    # IPv4/IPv6
    
    # 状态与配置
    status = Column(String(20), default=DeviceStatus.INACTIVE)
    firmware_version = Column(String(50))
    hardware_version = Column(String(50))
    
    # 位置信息（3D 坐标支持）
    location_name = Column(String(255))
    room_id = Column(String(100))
    coordinates_x = Column(Float)
    coordinates_y = Column(Float)
    coordinates_z = Column(Float)
    
    # 扩展配置
    config = Column(JSON)                    # 设备特定配置
    capabilities = Column(StringArray)       # 能力列表（使用兼容类型）
    description = Column(Text)
    tags = Column(StringArray)
    
    # 关系定义
    sessions = relationship("Session", back_populates="device", cascade="all, delete-orphan")
    csi_data = relationship("CSIData", back_populates="device", cascade="all, delete-orphan")
    
    # 约束与索引
    __table_args__ = (
        Index("idx_device_mac_address", "mac_address"),
        Index("idx_device_status", "status"),
        Index("idx_device_type", "device_type"),
        CheckConstraint("status IN ('active', 'inactive', 'maintenance', 'error')"),
    )
    
    @validates('mac_address')
    def validate_mac_address(self, key, address):
        """MAC 地址格式验证：XX:XX:XX:XX:XX:XX"""
        if address and len(address) == 17:
            parts = address.split(':')
            if len(parts) == 6 and all(len(part) == 2 for part in parts):
                return address.lower()
        raise ValueError("Invalid MAC address format")
```

### 3.2 Session 模型（会话）

```python
class Session(Base, UUIDMixin, TimestampMixin):
    """数据采集会话模型"""
    __tablename__ = "sessions"
    
    name = Column(String(255), nullable=False)
    description = Column(Text)
    
    # 时间跟踪
    started_at = Column(DateTime(timezone=True))
    ended_at = Column(DateTime(timezone=True))
    duration_seconds = Column(Integer)
    
    status = Column(String(20), default=SessionStatus.ACTIVE)
    config = Column(JSON)                    # 会话配置
    
    # 外键关系
    device_id = Column(UUID(as_uuid=True), ForeignKey("devices.id"), nullable=False)
    device = relationship("Device", back_populates="sessions")
    
    # 级联关系
    csi_data = relationship("CSIData", back_populates="session", cascade="all, delete-orphan")
    pose_detections = relationship("PoseDetection", back_populates="session", cascade="all, delete-orphan")
    
    # 统计信息
    total_frames = Column(Integer, default=0)
    processed_frames = Column(Integer, default=0)
    error_count = Column(Integer, default=0)
    
    __table_args__ = (
        Index("idx_session_device_id", "device_id"),
        Index("idx_session_status", "status"),
        Index("idx_session_started_at", "started_at"),
        CheckConstraint("status IN ('active', 'completed', 'failed', 'cancelled')"),
        CheckConstraint("total_frames >= 0"),
        CheckConstraint("processed_frames >= 0"),
        CheckConstraint("error_count >= 0"),
    )
```

### 3.3 CSIData 模型（CSI 数据）

```python
class CSIData(Base, UUIDMixin, TimestampMixin):
    """信道状态信息数据模型 - 核心数据实体"""
    __tablename__ = "csi_data"
    
    # 序列标识
    sequence_number = Column(Integer, nullable=False)
    timestamp_ns = Column(Integer, nullable=False)  # 纳秒级时间戳
    
    # 外键关系
    device_id = Column(UUID(as_uuid=True), ForeignKey("devices.id"), nullable=False)
    session_id = Column(UUID(as_uuid=True), ForeignKey("sessions.id"), nullable=True)
    
    device = relationship("Device", back_populates="csi_data")
    session = relationship("Session", back_populates="csi_data")
    
    # CSI 核心数据（使用兼容数组类型）
    amplitude = Column(FloatArray, nullable=False)   # 幅度数组
    phase = Column(FloatArray, nullable=False)       # 相位数组
    frequency = Column(Float, nullable=False)        # 频率 (MHz)
    bandwidth = Column(Float, nullable=False)        # 带宽 (MHz)
    
    # 信号特性
    rssi = Column(Float)                             # 信号强度 (dBm)
    snr = Column(Float)                              # 信噪比 (dB)
    noise_floor = Column(Float)                      # 噪声底 (dBm)
    
    # 天线信息
    tx_antenna = Column(Integer)                     # 发射天线编号
    rx_antenna = Column(Integer)                     # 接收天线编号
    num_subcarriers = Column(Integer, nullable=False) # 子载波数量
    
    # 处理状态
    processing_status = Column(String(20), default=ProcessingStatus.PENDING)
    processed_at = Column(DateTime(timezone=True))
    
    # 质量指标
    quality_score = Column(Float)
    is_valid = Column(Boolean, default=True)
    
    meta_data = Column(JSON)
    
    __table_args__ = (
        # 查询优化索引
        Index("idx_csi_device_id", "device_id"),
        Index("idx_csi_session_id", "session_id"),
        Index("idx_csi_timestamp", "timestamp_ns"),
        Index("idx_csi_sequence", "sequence_number"),
        Index("idx_csi_processing_status", "processing_status"),
        
        # 唯一约束：同一设备同一时间戳的序列号唯一
        UniqueConstraint("device_id", "sequence_number", "timestamp_ns"),
        
        # 数据完整性约束
        CheckConstraint("frequency > 0"),
        CheckConstraint("bandwidth > 0"),
        CheckConstraint("num_subcarriers > 0"),
    )
```

### 3.4 PoseDetection 模型（姿态检测）

```python
class PoseDetection(Base, UUIDMixin, TimestampMixin):
    """姿态检测结果模型"""
    __tablename__ = "pose_detections"
    
    frame_number = Column(Integer, nullable=False)
    timestamp_ns = Column(Integer, nullable=False)
    
    session_id = Column(UUID(as_uuid=True), ForeignKey("sessions.id"), nullable=False)
    session = relationship("Session", back_populates="pose_detections")
    
    # 检测结果
    person_count = Column(Integer, default=0)
    keypoints = Column(JSON)                 # 关键点数组 [[x,y,z,confidence], ...]
    bounding_boxes = Column(JSON)            # 边界框 [[x1,y1,x2,y2], ...]
    
    # 置信度分数
    detection_confidence = Column(Float)     # 检测置信度 0-1
    pose_confidence = Column(Float)          # 姿态置信度 0-1
    overall_confidence = Column(Float)       # 综合置信度 0-1
    
    # 处理信息
    processing_time_ms = Column(Float)       # 处理耗时
    model_version = Column(String(50))       # 模型版本
    algorithm = Column(String(100))          # 算法标识
    
    # 质量指标
    image_quality = Column(Float)
    pose_quality = Column(Float)
    is_valid = Column(Boolean, default=True)
    
    meta_data = Column(JSON)
    
    __table_args__ = (
        Index("idx_pose_session_id", "session_id"),
        Index("idx_pose_timestamp", "timestamp_ns"),
        Index("idx_pose_frame", "frame_number"),
        Index("idx_pose_person_count", "person_count"),
        CheckConstraint("person_count >= 0"),
        CheckConstraint("detection_confidence >= 0 AND detection_confidence <= 1"),
        CheckConstraint("pose_confidence >= 0 AND pose_confidence <= 1"),
        CheckConstraint("overall_confidence >= 0 AND overall_confidence <= 1"),
    )
```

### 3.5 SystemMetric 模型（系统指标）

```python
class SystemMetric(Base, UUIDMixin, TimestampMixin):
    """系统监控指标模型"""
    __tablename__ = "system_metrics"
    
    metric_name = Column(String(255), nullable=False)   # 指标名称
    metric_type = Column(String(50), nullable=False)    # counter, gauge, histogram
    
    value = Column(Float, nullable=False)
    unit = Column(String(50))
    
    labels = Column(JSON)                    # 标签字典 {"env": "prod"}
    tags = Column(StringArray)               # 标签列表
    
    source = Column(String(255))             # 数据来源
    component = Column(String(100))          # 组件名称
    
    description = Column(Text)
    meta_data = Column(JSON)
    
    __table_args__ = (
        Index("idx_metric_name", "metric_name"),
        Index("idx_metric_type", "metric_type"),
        Index("idx_metric_created_at", "created_at"),
        Index("idx_metric_source", "source"),
        Index("idx_metric_component", "component"),
    )
```

### 3.6 AuditLog 模型（审计日志）

```python
class AuditLog(Base, UUIDMixin, TimestampMixin):
    """审计日志模型 - 追踪系统事件"""
    __tablename__ = "audit_logs"
    
    event_type = Column(String(100), nullable=False)    # create, update, delete
    event_name = Column(String(255), nullable=False)    # 事件标识
    description = Column(Text)
    
    # 用户会话信息
    user_id = Column(String(255))
    session_id = Column(String(255))
    ip_address = Column(String(45))          # IPv4/IPv6
    user_agent = Column(Text)
    
    # 资源信息
    resource_type = Column(String(100))      # Device, Session 等
    resource_id = Column(String(255))
    
    # 变更追踪
    before_state = Column(JSON)              # 变更前状态
    after_state = Column(JSON)               # 变更后状态
    changes = Column(JSON)                   # 变更差异
    
    # 结果
    success = Column(Boolean, nullable=False)
    error_message = Column(Text)
    
    meta_data = Column(JSON)
    tags = Column(StringArray)
    
    __table_args__ = (
        Index("idx_audit_event_type", "event_type"),
        Index("idx_audit_user_id", "user_id"),
        Index("idx_audit_resource", "resource_type", "resource_id"),
        Index("idx_audit_created_at", "created_at"),
        Index("idx_audit_success", "success"),
    )
```

### 3.7 模型注册表

```python
# 模型注册表 - 便于动态访问
MODEL_REGISTRY = {
    "Device": Device,
    "Session": Session,
    "CSIData": CSIData,
    "PoseDetection": PoseDetection,
    "SystemMetric": SystemMetric,
    "AuditLog": AuditLog,
}

def get_model_by_name(name: str):
    """通过名称获取模型类"""
    return MODEL_REGISTRY.get(name)

def get_all_models() -> List:
    """获取所有模型类"""
    return list(MODEL_REGISTRY.values())
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系

```
models.py
├── 依赖导入
│   ├── sqlalchemy.*                      [ORM 核心]
│   ├── sqlalchemy.dialects.postgresql.UUID [PostgreSQL UUID]
│   └── src.database.model_types          [数组兼容类型]
│       ├── StringArray
│       └── FloatArray
│
└── 被依赖
    ├── src.database.migrations.env       [Alembic 迁移]
    │   └── target_metadata = Base.metadata
    ├── src.__init__                      [包导出]
    ├── src.tasks.backup                  [备份任务]
    ├── src.tasks.monitoring              [监控任务]
    ├── src.tasks.cleanup                 [清理任务]
    ├── src.commands.status               [状态查询]
    └── tests.*                           [测试用例]
```

### 4.2 关键代码位置

| 组件 | 行号 | 说明 |
|------|------|------|
| `TimestampMixin` | 25-28 | 时间戳复用 Mixin |
| `UUIDMixin` | 31-33 | UUID 主键复用 Mixin |
| `DeviceStatus` | 36-42 | 设备状态枚举 |
| `SessionStatus` | 44-50 | 会话状态枚举 |
| `ProcessingStatus` | 52-58 | 处理状态枚举 |
| `Device` | 60-136 | 设备模型 |
| `Session` | 139-203 | 会话模型 |
| `CSIData` | 206-287 | CSI 数据模型 |
| `PoseDetection` | 290-359 | 姿态检测模型 |
| `SystemMetric` | 362-411 | 系统指标模型 |
| `AuditLog` | 414-477 | 审计日志模型 |
| `MODEL_REGISTRY` | 481-488 | 模型注册表 |

---

## 5. 依赖与外部交互

### 5.1 数据库依赖

| 依赖 | 用途 |
|------|------|
| `sqlalchemy` | ORM 核心 |
| `sqlalchemy.dialects.postgresql.UUID` | PostgreSQL UUID 类型 |
| `psycopg2` / `asyncpg` | PostgreSQL 驱动 |
| `aiosqlite` | SQLite 异步驱动 |

### 5.2 索引策略

| 表 | 索引字段 | 用途 |
|----|----------|------|
| devices | mac_address | 设备唯一标识查询 |
| devices | status | 按状态筛选设备 |
| sessions | device_id | 查询设备的会话 |
| sessions | started_at | 时间范围查询 |
| csi_data | device_id, sequence_number, timestamp_ns | 复合唯一约束 |
| csi_data | processing_status | 待处理数据查询 |
| pose_detections | session_id | 会话的姿态检测 |
| system_metrics | metric_name, created_at | 指标历史查询 |
| audit_logs | user_id, created_at | 用户操作审计 |

### 5.3 级联删除策略

```python
# Device 删除时级联删除关联数据
sessions = relationship("Session", cascade="all, delete-orphan")
csi_data = relationship("CSIData", cascade="all, delete-orphan")

# Session 删除时级联删除
csi_data = relationship("CSIData", cascade="all, delete-orphan")
pose_detections = relationship("PoseDetection", cascade="all, delete-orphan")
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| JSON 字段查询 | 中 | SQLite 中 JSON 字段查询性能差 | 避免复杂 JSON 查询，应用层处理 |
| 大数组存储 | 中 | CSI 幅度/相位数组可能很大 | 考虑数据压缩或分表存储 |
| 时间精度 | 低 | timestamp_ns 与 DateTime 混用 | 统一使用纳秒或毫秒时间戳 |
| 软删除缺失 | 中 | 无 deleted_at 字段 | 需要时添加软删除支持 |

### 6.2 边界情况

1. **MAC 地址验证**
```python
# 当前仅验证格式，不验证有效性
"AA:BB:CC:DD:EE:FF"  # 通过
"GG:HH:II:JJ:KK:LL"  # 也会通过（非十六进制）

# 建议增强验证
import re
MAC_PATTERN = re.compile(r'^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$')
```

2. **坐标系统**
```python
# 当前使用简单 Float 存储坐标
# 建议：使用 PostGIS 或标准化坐标系
from sqlalchemy import Column
# 考虑: from geoalchemy2 import Geometry
```

3. **JSON 字段类型安全**
```python
# 当前 JSON 字段无类型约束
# 建议：使用 Pydantic 模型验证
from pydantic import BaseModel

class DeviceConfig(BaseModel):
    sampling_rate: int
    antenna_config: List[int]
```

### 6.3 改进建议

#### 高优先级

1. **添加软删除支持**
```python
class SoftDeleteMixin:
    """软删除 Mixin"""
    deleted_at = Column(DateTime(timezone=True))
    is_deleted = Column(Boolean, default=False)
    
    def soft_delete(self):
        self.deleted_at = datetime.utcnow()
        self.is_deleted = True
```

2. **增强 CSI 数据压缩**
```python
# 大数组存储优化
class CSIData(Base, ...):
    # 原始数据存储为压缩格式
    amplitude_compressed = Column(LargeBinary)
    phase_compressed = Column(LargeBinary)
    
    @property
    def amplitude(self):
        return decompress(self.amplitude_compressed)
```

#### 中优先级

3. **添加版本控制（审计增强）**
```python
class VersionMixin:
    """版本控制 Mixin"""
    version = Column(Integer, default=1)
    
    @validates('version')
    def increment_version(self, key, value):
        return self.version + 1
```

4. **数据库分区支持**
```python
# CSI 数据按时间分区
__table_args__ = (
    # PostgreSQL 分区
    {'postgresql_partition_by': 'RANGE (created_at)'}
)
```

5. **全文搜索支持**
```python
# 设备名称和描述全文搜索
from sqlalchemy import func

__table_args__ = (
    Index('idx_device_search', 
          func.to_tsvector('english', name + ' ' + description),
          postgresql_using='gin'),
)
```

#### 低优先级

6. **模型事件钩子**
7. **自动审计日志生成**
8. **数据验证增强（Pydantic 集成）**

### 6.4 测试建议

| 测试类型 | 覆盖点 |
|----------|--------|
| 模型验证 | MAC 地址、状态枚举、约束条件 |
| 关系测试 | 级联删除、外键约束 |
| 序列化 | to_dict() 输出格式 |
| 数据库兼容 | PostgreSQL 和 SQLite 行为一致性 |
| 性能测试 | 大数据量插入、索引有效性 |
