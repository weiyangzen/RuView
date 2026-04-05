# v1/src/database/model_types.py 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`model_types.py` 是 WiFi-DensePose API 的数据库类型兼容性层，解决 **PostgreSQL 与 SQLite 之间的数组类型差异**。由于 SQLite 原生不支持数组类型，该模块提供了跨数据库兼容的数组类型实现。

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 开发环境 | SQLite 数据库，数组以 JSON 格式存储 |
| 生产环境 | PostgreSQL 数据库，使用原生 ARRAY 类型 |
| 数据迁移 | 从 SQLite 迁移到 PostgreSQL 时保持数据兼容 |
| 模型定义 | Device.capabilities, Device.tags 等数组字段 |

### 1.3 架构位置
```
Database Models (models.py)
    ↓ 使用
ArrayType (model_types.py)
    ↓ 根据方言选择
PostgreSQL_ARRAY (PostgreSQL) / JSON (SQLite)
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 实现方式 |
|------|------|---------|
| 跨数据库数组支持 | 统一数组类型接口 | `ArrayType` 类继承 `TypeDecorator` |
| 自动方言检测 | 根据数据库类型选择存储格式 | `load_dialect_impl()` 方法 |
| 数据序列化 | 写入前转换数据格式 | `process_bind_param()` 方法 |
| 数据反序列化 | 读取后还原数据格式 | `process_result_value()` 方法 |

### 2.2 提供的类型别名

```python
StringArray = ArrayType(String)    # 字符串数组
FloatArray = ArrayType(Float)      # 浮点数数组
```

---

## 3. 具体技术实现

### 3.1 ArrayType 类设计

```python
class ArrayType(sqltypes.TypeDecorator):
    """Array type that works with both PostgreSQL and SQLite."""
    
    impl = Text           # 基础实现类型
    cache_ok = True       # 允许缓存类型实例
    
    def __init__(self, item_type: Type = String):
        self.item_type = item_type
```

### 3.2 方言适配流程

```
SQLAlchemy 操作
    ↓
load_dialect_impl(dialect)
    ↓
if dialect.name == 'postgresql':
    → PostgreSQL_ARRAY(self.item_type)
else:
    → JSON
```

### 3.3 关键代码路径

#### 3.3.1 方言实现选择（行 22-28）
```python
def load_dialect_impl(self, dialect):
    """Load dialect-specific implementation."""
    if dialect.name == 'postgresql':
        return dialect.type_descriptor(PostgreSQL_ARRAY(self.item_type))
    else:
        # For SQLite and others, use JSON
        return dialect.type_descriptor(JSON)
```

#### 3.3.2 数据绑定处理（行 30-39）
```python
def process_bind_param(self, value, dialect):
    """Process value before saving to database."""
    if value is None:
        return value
    
    if dialect.name == 'postgresql':
        return value  # PostgreSQL 直接存储原生数组
    else:
        # SQLite 转换为列表（JSON 会自动序列化）
        return value if isinstance(value, (list, type(None))) else list(value)
```

#### 3.3.3 结果值处理（行 41-50）
```python
def process_result_value(self, value, dialect):
    """Process value after loading from database."""
    if value is None:
        return value
    
    if dialect.name == 'postgresql':
        return value  # PostgreSQL 直接返回数组
    else:
        # SQLite 返回的是 JSON 解析后的列表
        return value if isinstance(value, list) else []
```

### 3.4 数据结构

#### 3.4.1 类型映射关系

| 数据库 | 存储类型 | 存储格式示例 |
|--------|---------|-------------|
| PostgreSQL | `ARRAY(String)` | `{'capabilities': ['wifi', 'csi']}` |
| SQLite | `JSON` | `'["wifi", "csi"]'`（内部 JSON 序列化） |

#### 3.4.2 类型继承关系

```
sqltypes.TypeDecorator (SQLAlchemy)
    ↑
ArrayType (自定义)
    ├── impl = Text
    ├── item_type = String/Float/...
    ├── load_dialect_impl()
    ├── process_bind_param()
    └── process_result_value()
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

```
model_types.py
├── sqlalchemy.String, Text, JSON
├── sqlalchemy.dialects.postgresql.ARRAY
├── sqlalchemy.ext.compiler.compiles
└── sqlalchemy.sql.sqltypes
```

### 4.2 被调用方

| 调用方 | 用途 | 代码位置 |
|--------|------|---------|
| `models.py` | Device.capabilities | 行 84: `capabilities = Column(StringArray, nullable=True)` |
| `models.py` | Device.tags | 行 88: `tags = Column(StringArray, nullable=True)` |
| `models.py` | Session.tags | 行 165: `tags = Column(StringArray, nullable=True)` |
| `models.py` | SystemMetric.tags | 行 376: `tags = Column(StringArray, nullable=True)` |
| `models.py` | AuditLog.tags | 行 444: `tags = Column(StringArray, nullable=True)` |
| `models.py` | CSIData.amplitude | 行 222: `amplitude = Column(FloatArray, nullable=False)` |
| `models.py` | CSIData.phase | 行 223: `phase = Column(FloatArray, nullable=False)` |

### 4.3 使用示例

```python
# models.py 中的使用
from src.database.model_types import StringArray, FloatArray

class Device(Base):
    capabilities = Column(StringArray, nullable=True)  # ['wifi', 'csi', 'pose']
    tags = Column(StringArray, nullable=True)          # ['room-1', 'test']

class CSIData(Base):
    amplitude = Column(FloatArray, nullable=False)     # [1.0, 2.5, 3.0, ...]
    phase = Column(FloatArray, nullable=False)         # [0.1, 0.2, 0.3, ...]
```

---

## 5. 依赖与外部交互

### 5.1 第三方库依赖

| 库 | 用途 |
|----|------|
| SQLAlchemy | TypeDecorator 基类、类型系统 |
| sqlalchemy.dialects.postgresql | PostgreSQL ARRAY 类型 |

### 5.2 数据库方言支持

```python
# 支持的方言
postgresql  → 使用 PostgreSQL 原生 ARRAY
sqlite      → 使用 JSON 类型
mysql       → 使用 JSON 类型（默认分支）
other       → 使用 JSON 类型（默认分支）
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **类型嵌套** | 中 | 不支持多维数组（Array of Array） |
| **JSON 限制** | 低 | SQLite JSON 类型有最大长度限制 |
| **查询能力** | 中 | SQLite JSON 数组查询性能不如 PostgreSQL ARRAY |
| **类型检查** | 低 | 不会验证数组元素类型 |

### 6.2 边界条件

```python
# 1. None 值处理
value = None → 直接返回 None

# 2. 空列表处理
value = [] → PostgreSQL: [] / SQLite: "[]"

# 3. 非列表输入
value = "string" → 尝试 list(value) → ['s', 't', 'r', 'i', 'n', 'g']

# 4. 嵌套数组（不推荐）
value = [[1, 2], [3, 4]]  # 行为未定义
```

### 6.3 代码缺陷与改进建议

#### 缺陷 1：非列表输入处理不当（行 39）
```python
# 当前实现：
return value if isinstance(value, (list, type(None))) else list(value)

# 问题：字符串会被拆分为字符列表
ArrayType(String).process_bind_param("wifi", sqlite_dialect)
# 结果: ['w', 'i', 'f', 'i'] 而非 ["wifi"]

# 建议改进：
def process_bind_param(self, value, dialect):
    if value is None:
        return value
    
    if dialect.name == 'postgresql':
        return value
    else:
        # 更严格的类型检查
        if isinstance(value, list):
            return value
        elif isinstance(value, (tuple, set)):
            return list(value)
        else:
            # 单值包装为列表
            return [value]
```

#### 缺陷 2：缺少元素类型验证
```python
# 当前：不验证元素类型
# 建议：添加元素类型验证

def process_bind_param(self, value, dialect):
    if value is None:
        return value
    
    # 验证元素类型
    if isinstance(value, list):
        for item in value:
            if not isinstance(item, self.item_type):
                raise TypeError(
                    f"Array item {item!r} is not of type {self.item_type}"
                )
    
    # ... 原有逻辑
```

#### 改进建议 1：支持数组操作符
```python
# 为 PostgreSQL 添加数组操作符支持
from sqlalchemy import func

class ArrayType(sqltypes.TypeDecorator):
    # ... 原有代码 ...
    
    class comparator_factory(TypeDecorator.Comparator):
        """数组比较器，支持数组操作"""
        
        def contains(self, item):
            """检查数组是否包含元素: column.contains(item)"""
            return func.array_contains(self.expr, item)
        
        def overlap(self, other):
            """检查数组是否有交集: column.overlap(['a', 'b'])"""
            return func.array_overlap(self.expr, other)
```

#### 改进建议 2：支持多维数组
```python
# 支持嵌套数组类型
class NestedArrayType(ArrayType):
    """支持多维数组"""
    
    def __init__(self, item_type, dimensions=1):
        super().__init__(item_type)
        self.dimensions = dimensions
    
    def load_dialect_impl(self, dialect):
        if dialect.name == 'postgresql':
            # PostgreSQL 支持多维数组
            return dialect.type_descriptor(
                PostgreSQL_ARRAY(self.item_type, dimensions=self.dimensions)
            )
        else:
            # SQLite 使用嵌套 JSON
            return dialect.type_descriptor(JSON)
```

#### 改进建议 3：添加数据库迁移支持
```python
# 为 Alembic 迁移提供类型转换支持
from alembic import op
from sqlalchemy import cast

def upgrade_array_to_postgresql():
    """将 SQLite JSON 数组迁移到 PostgreSQL ARRAY"""
    op.execute("""
        ALTER TABLE devices 
        ALTER COLUMN capabilities 
        TYPE VARCHAR[] 
        USING array[capabilities]::varchar[]
    """)
```

### 6.4 性能考虑

| 方面 | PostgreSQL | SQLite |
|------|-----------|--------|
| 存储效率 | 高（二进制数组） | 中（JSON 文本） |
| 查询性能 | 高（数组索引） | 中（JSON 函数） |
| 索引支持 | 支持 GIN 索引 | 支持 JSON 索引 |
| 更新性能 | 高 | 中（需重写 JSON） |

### 6.5 测试建议

```python
# 需要补充的测试场景：
1. 跨数据库数据一致性测试
2. 大数组（10k+ 元素）性能测试
3. 特殊字符（Unicode、JSON 特殊字符）处理测试
4. 并发写入测试
5. 迁移兼容性测试
```

---

## 7. 附录

### 7.1 文件元数据

| 属性 | 值 |
|------|-----|
| 文件路径 | `v1/src/database/model_types.py` |
| 文件大小 | 1,866 bytes |
| 代码行数 | 60 行 |
| 类数量 | 1 个（ArrayType） |
| 函数数量 | 4 个 |

### 7.2 相关文档

- `v1/src/database/models.py` - 使用 ArrayType 的模型定义
- SQLAlchemy TypeDecorator 文档: https://docs.sqlalchemy.org/en/20/core/custom_types.html
- PostgreSQL Array 类型: https://www.postgresql.org/docs/current/arrays.html
