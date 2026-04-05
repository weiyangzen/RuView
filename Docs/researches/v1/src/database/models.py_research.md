# v1/src/database/models.py 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`models.py` 是 WiFi-DensePose API 的数据库模型定义层，使用 SQLAlchemy ORM 定义核心业务实体。该模块负责：
- **实体建模**：Device、Session、CSIData、PoseDetection 等核心业务对象
- **关系映射**：定义表间关系（一对多、外键关联）
- **数据验证**：字段级验证（如 MAC 地址格式）
- **序列化**：模型到字典的转换（用于 API 响应）

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| CSI 数据存储 | 存储从 WiFi 路由器采集的 Channel State Information |
| 设备管理 | 管理 WiFi 路由器和传感器设备 |
| 会话跟踪 | 跟踪数据采集会话的生命周期 |
| 姿态检测 | 存储 DensePose 模型输出的姿态检测结果 |
| 系统监控 | 记录系统指标和审计日志 |

### 1.3 架构位置
```
API Layer (FastAPI)
    ↓ Pydantic Schema
Service Layer
    ↓ SQLAlchemy Session
Models (models.py) ← 本文件
    ↓
Database (PostgreSQL/SQLite)
```

---

## 2. 功能点目的

### 2.1 实体模型概览

| 模型 | 用途 | 核心字段 |
|------|------|---------|
| `Device` | WiFi 设备（路由器/传感器） | mac_address, ip_address, status, capabilities |
| `Session` | 数据采集会话 | device_id, status, total_frames, processed_frames |
| `CSIData` | CSI 原始数据 | amplitude, phase, frequency, rssi, snr |
| `PoseDetection` | 姿态检测结果 | keypoints, bounding_boxes, confidence |
| `SystemMetric` | 系统监控指标 | metric_name, value, labels |
| `AuditLog` | 审计日志 | event_type, user_id, before_state, after_state |

### 2.2 Mixin 复用

```python
TimestampMixin  # 提供 created_at, updated_at
UUIDMixin       # 提供 UUID 主键 id
```

### 2.3 状态枚举

```python
DeviceStatus: ACTIVE, INACTIVE, MAINTENANCE, ERROR
SessionStatus: ACTIVE, COMPLETED, FAILED, CANCELLED
ProcessingStatus: PENDING, PROCESSING, COMPLETED, FAILED
```

---

## 3. 具体技术实现

### 3.1 模型继承结构

```
Base (SQLAlchemy declarative_base)
    ├── TimestampMixin
    │       └── created_at, updated_at
    ├── UUIDMixin
    │       └── id (UUID)
    ├── Device (Base + UUIDMixin + TimestampMixin)
    ├── Session (Base + UUIDMixin + TimestampMixin)
    ├── CSIData (Base + UUIDMixin + TimestampMixin)
    ├── PoseDetection (Base + UUIDMixin + TimestampMixin)
    ├── SystemMetric (Base + UUIDMixin + TimestampMixin)
    └── AuditLog (Base + UUIDMixin + TimestampMixin)
```

### 3.2 关键模型详解

#### 3.2.1 Device 模型（行 60-136）

```python
class Device(Base, UUIDMixin, TimestampMixin):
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
    
    # 动态配置
    config = Column(JSON)                    # 设备特定配置
    capabilities = Column(StringArray)       # 能力列表（来自 model_types）
    tags = Column(StringArray)               # 标签
    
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
```

#### 3.2.2 CSIData 模型（行 206-287）

```python
class CSIData(Base, UUIDMixin, TimestampMixin):
    __tablename__ = "csi_data"
    
    # 数据标识
    sequence_number = Column(Integer, nullable=False)
    timestamp_ns = Column(Integer, nullable=False)  # 纳秒级时间戳
    
    # 外键关系
    device_id = Column(UUID(as_uuid=True), ForeignKey("devices.id"), nullable=False)
    session_id = Column(UUID(as_uuid=True), ForeignKey("sessions.id"), nullable=True)
    
    # CSI 核心数据（使用自定义 FloatArray 类型）
    amplitude = Column(FloatArray, nullable=False)   # 振幅数组
    phase = Column(FloatArray, nullable=False)       # 相位数组
    frequency = Column(Float, nullable=False)        # MHz
    bandwidth = Column(Float, nullable=False)        # MHz
    
    # 信号特征
    rssi = Column(Float)          # dBm
    snr = Column(Float)           # dB
    noise_floor = Column(Float)   # dBm
    
    # 天线信息
    tx_antenna = Column(Integer)
    rx_antenna = Column(Integer)
    num_subcarriers = Column(Integer, nullable=False)
    
    # 处理状态
    processing_status = Column(String(20), default=ProcessingStatus.PENDING)
    processed_at = Column(DateTime(timezone=True))
    
    # 质量指标
    quality_score = Column(Float)
    is_valid = Column(Boolean, default=True)
    
    # 唯一约束：同一设备同一时刻的数据
    __table_args__ = (
        UniqueConstraint("device_id", "sequence_number", "timestamp_ns", 
                        name="uq_csi_device_seq_time"),
        Index("idx_csi_device_id", "device_id"),
        Index("idx_csi_session_id", "session_id"),
        Index("idx_csi_timestamp", "timestamp_ns"),
        CheckConstraint("frequency > 0"),
        CheckConstraint("bandwidth > 0"),
    )
```

#### 3.2.3 PoseDetection 模型（行 290-359）

```python
class PoseDetection(Base, UUIDMixin, TimestampMixin):
    __tablename__ = "pose_detections"
    
    # 检测标识
    frame_number = Column(Integer, nullable=False)
    timestamp_ns = Column(Integer, nullable=False)
    
    # 外键
    session_id = Column(UUID(as_uuid=True), ForeignKey("sessions.id"), nullable=False)
    
    # 检测结果（JSON 格式存储复杂结构）
    person_count = Column(Integer, default=0)
    keypoints = Column(JSON)          # [[x1,y1,v1], [x2,y2,v2], ...] COCO 格式
    bounding_boxes = Column(JSON)     # [[x, y, w, h], ...]
    
    # 置信度分数
    detection_confidence = Column(Float)   # 检测置信度 0-1
    pose_confidence = Column(Float)        # 姿态置信度 0-1
    overall_confidence = Column(Float)     # 综合置信度 0-1
    
    # 处理信息
    processing_time_ms = Column(Float)
    model_version = Column(String(50))
    algorithm = Column(String(100))
    
    # 约束
    __table_args__ = (
        CheckConstraint("detection_confidence >= 0 AND detection_confidence <= 1"),
        CheckConstraint("pose_confidence >= 0 AND pose_confidence <= 1"),
    )
```

### 3.3 关系映射

```
Device (1) ───────< (N) Session
    │                    │
    │                    │
    └──< (N) CSIData   (N) >── PoseDetection
```

```python
# Device 侧
sessions = relationship("Session", back_populates="device", 
                       cascade="all, delete-orphan")
csi_data = relationship("CSIData", back_populates="device",
                       cascade="all, delete-orphan")

# Session 侧
device = relationship("Device", back_populates="sessions")
csi_data = relationship("CSIData", back_populates="session",
                       cascade="all, delete-orphan")
pose_detections = relationship("PoseDetection", back_populates="session",
                              cascade="all, delete-orphan")
```

### 3.4 数据验证

#### 3.4.1 MAC 地址验证（行 102-110）
```python
@validates('mac_address')
def validate_mac_address(self, key, address):
    """Validate MAC address format (XX:XX:XX:XX:XX:XX)."""
    if address and len(address) == 17:
        parts = address.split(':')
        if len(parts) == 6 and all(len(part) == 2 for part in parts):
            return address.lower()
    raise ValueError("Invalid MAC address format")
```

### 3.5 序列化方法

所有模型都提供 `to_dict()` 方法用于 API 响应：

```python
def to_dict(self) -> Dict[str, Any]:
    return {
        "id": str(self.id),  # UUID 转字符串
        "name": self.name,
        "coordinates": {
            "x": self.coordinates_x,
            "y": self.coordinates_y,
            "z": self.coordinates_z,
        } if any([self.coordinates_x, self.coordinates_y, self.coordinates_z]) else None,
        "created_at": self.created_at.isoformat() if self.created_at else None,
        # ...
    }
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

```
models.py
├── sqlalchemy.*                      # ORM 基础
├── sqlalchemy.dialects.postgresql.UUID  # PostgreSQL UUID 类型
├── sqlalchemy.sql.func               # SQL 函数（now()）
├── src.database.model_types          # FloatArray, StringArray
│   └── StringArray, FloatArray
└── uuid, datetime, typing, enum      # Python 标准库
```

### 4.2 被调用方

| 调用方 | 用途 |
|--------|------|
| `src/database/migrations/env.py` | Alembic 迁移：`from src.database.models import Base` |
| `src/__init__.py` | 导出模型：`Device, Session, CSIData, ...` |
| `src/tasks/cleanup.py` | 清理任务：`CSIData, PoseDetection, Session, ...` |
| `src/tasks/monitoring.py` | 监控指标：`SystemMetric, Device, Session, ...` |
| `src/tasks/backup.py` | 数据备份：`Device, Session, CSIData, ...` |
| `tests/integration/test_full_system_integration.py` | 集成测试 |

### 4.3 模型注册表

```python
# 行 481-488：模型注册表，支持通过名称获取模型
MODEL_REGISTRY = {
    "Device": Device,
    "Session": Session,
    "CSIData": CSIData,
    "PoseDetection": PoseDetection,
    "SystemMetric": SystemMetric,
    "AuditLog": AuditLog,
}

def get_model_by_name(name: str):
    return MODEL_REGISTRY.get(name)
```

---

## 5. 依赖与外部交互

### 5.1 数据库特性使用

| 特性 | PostgreSQL | SQLite | 说明 |
|------|-----------|--------|------|
| UUID 主键 | ✅ 原生 UUID | ✅ 字符串存储 | `UUID(as_uuid=True)` |
| 数组类型 | ✅ `ARRAY` | ✅ JSON 模拟 | `StringArray`, `FloatArray` |
| JSON 类型 | ✅ 原生 JSONB | ✅ JSON | `JSON` |
| 时区支持 | ✅ `DateTime(timezone=True)` | ⚠️ 有限支持 | 存储 UTC 时间 |
| 外键约束 | ✅ | ✅（需 PRAGMA） | 级联删除 |
| 检查约束 | ✅ | ✅ 3.3.0+ | `CheckConstraint` |

### 5.2 索引策略

```python
# 常用查询索引
idx_device_mac_address    # MAC 地址查找
idx_device_status         # 按状态筛选设备
idx_session_device_id     # 设备会话查询
idx_csi_device_id         # 设备 CSI 数据查询
idx_csi_timestamp         # 时间范围查询
idx_pose_session_id       # 会话姿态查询

# 复合索引
idx_audit_resource        # (resource_type, resource_id)

# 唯一约束
uq_csi_device_seq_time    # (device_id, sequence_number, timestamp_ns)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **CSI 数据量大** | 高 | amplitude/phase 数组可能很大，影响性能 |
| **JSON 查询限制** | 中 | SQLite JSON 字段查询能力有限 |
| **时区处理** | 低 | 依赖应用层统一使用 UTC |
| **MAC 验证简单** | 低 | 仅验证格式，不验证有效性 |

### 6.2 边界条件

```python
# 1. CSI 数据数组长度
# num_subcarriers 决定 amplitude/phase 数组长度
# 典型值：56 (802.11n), 114 (802.11ac), 242 (802.11ax)

# 2. 坐标范围
# coordinates_x/y/z 无约束，依赖应用层验证

# 3. 时间戳精度
# timestamp_ns 为纳秒级，可表示 292 年范围

# 4. 字符串长度
# name: 255 字符
# description: Text (无限制)
```

### 6.3 代码缺陷与改进建议

#### 缺陷 1：缺少复合索引（CSI 数据查询）
```python
# 当前：仅单列索引
Index("idx_csi_device_id", "device_id"),
Index("idx_csi_timestamp", "timestamp_ns"),

# 建议：添加复合索引优化常见查询
Index("idx_csi_device_timestamp", "device_id", "timestamp_ns"),
# 用于：查询某设备某时间段内的 CSI 数据
```

#### 缺陷 2：PoseDetection.keypoints 缺乏结构验证
```python
# 当前：任意 JSON
keypoints = Column(JSON)

# 建议：使用 Pydantic 模型验证结构
from pydantic import BaseModel

class Keypoint(BaseModel):
    x: float
    y: float
    visibility: float  # COCO 格式

class PoseSchema(BaseModel):
    keypoints: List[Keypoint]  # 17 个关键点
    
# 在 SQLAlchemy 2.0+ 中可使用 mapped_column with JSON
```

#### 缺陷 3：缺少软删除支持
```python
# 当前：硬删除（cascade="all, delete-orphan"）

# 建议：添加软删除支持
class SoftDeleteMixin:
    deleted_at = Column(DateTime(timezone=True), nullable=True)
    is_deleted = Column(Boolean, default=False)
    
    def soft_delete(self):
        self.deleted_at = datetime.utcnow()
        self.is_deleted = True
```

#### 改进建议 1：添加分区支持（PostgreSQL）
```python
# 对 CSIData 按时间分区
class CSIData(Base, UUIDMixin, TimestampMixin):
    __tablename__ = "csi_data"
    
    __table_args__ = (
        # 按月分区（PostgreSQL 10+）
        {
            'postgresql_partition_by': 'RANGE (created_at)',
        },
    )
```

#### 改进建议 2：添加全文搜索支持
```python
# Device 名称和描述全文搜索
from sqlalchemy import text

class Device(Base, ...):
    # ... 原有字段 ...
    
    # PostgreSQL 全文搜索向量
    search_vector = Column(
        TSVectorType('name', 'description', 'location_name')
    )
    
    __table_args__ = (
        # GIN 索引加速全文搜索
        Index('idx_device_search', 'search_vector', postgresql_using='gin'),
    )
```

#### 改进建议 3：数据压缩（CSI 数据）
```python
# CSI 数据通常有大量重复，可启用 PostgreSQL 压缩
class CSIData(Base, ...):
    __table_args__ = (
        {
            'postgresql_storage_params': {
                'compression': 'zstd',  # PostgreSQL 14+
            }
        },
    )
```

### 6.4 性能优化建议

| 优化点 | 当前 | 建议 |
|--------|------|------|
| CSI 数据查询 | 全表扫描风险 | 按 device_id + timestamp 分区 |
| 大数组存储 | 行内存储 | 考虑 TOAST（PostgreSQL） |
| 统计查询 | 实时计算 | 物化视图或预聚合表 |
| 历史数据 | 单表存储 | 按时间分表/分区 |

### 6.5 数据保留策略

```python
# 当前：依赖 cleanup.py 定期清理
# 建议：数据库级自动清理（PostgreSQL）

# 表级 TTL 策略
class CSIData(Base, ...):
    __table_args__ = (
        # 自动删除 30 天前的数据
        {
            'postgresql_storage_params': {
                'ttl': '30 days',
            }
        },
    )
```

---

## 7. 附录

### 7.1 文件元数据

| 属性 | 值 |
|------|-----|
| 文件路径 | `v1/src/database/models.py` |
| 文件大小 | 19,104 bytes |
| 代码行数 | 498 行 |
| 模型数量 | 6 个 |
| Mixin 数量 | 2 个 |
| 枚举数量 | 3 个 |

### 7.2 ER 图

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     Device      │     │     Session     │     │  PoseDetection  │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ PK id (UUID)    │◄────┤ PK id (UUID)    │◄────┤ PK id (UUID)    │
│    name         │  1:N│ FK device_id    │  1:N│ FK session_id   │
│    mac_address  │     │    name         │     │    frame_number │
│    status       │     │    status       │     │    keypoints    │
│    capabilities │     │    total_frames │     │    confidence   │
│    coordinates  │     │    started_at   │     │    created_at   │
│    created_at   │     │    created_at   │     └─────────────────┘
└─────────────────┘     └─────────────────┘
         │
         │ 1:N
         ▼
┌─────────────────┐
│    CSIData      │
├─────────────────┤
│ PK id (UUID)    │
│ FK device_id    │
│ FK session_id   │
│    sequence_no  │
│    amplitude    │
│    phase        │
│    rssi         │
│    created_at   │
└─────────────────┘

┌─────────────────┐     ┌─────────────────┐
│  SystemMetric   │     │    AuditLog     │
├─────────────────┤     ├─────────────────┤
│ PK id (UUID)    │     │ PK id (UUID)    │
│    metric_name  │     │    event_type   │
│    value        │     │    user_id      │
│    labels       │     │    resource_id  │
│    source       │     │    before_state │
│    created_at   │     │    after_state  │
└─────────────────┘     └─────────────────┘
```

### 7.3 相关文档

- `v1/src/database/model_types.py` - 自定义数组类型
- `v1/src/database/connection.py` - 数据库连接管理
- `v1/src/database/migrations/` - Alembic 迁移脚本
- SQLAlchemy ORM 文档: https://docs.sqlalchemy.org/en/20/orm/
