# v1/src/database/model_types.py 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标

`model_types.py` 是 WiFi-DensePose API 的数据库类型兼容性层，专门解决 **PostgreSQL 与 SQLite 之间的数据类型差异**。核心目标是让同一个 SQLAlchemy 模型能够在两种数据库之间无缝切换，无需修改模型定义。

### 1.2 解决的问题

| 问题 | 说明 |
|------|------|
| 数组类型差异 | PostgreSQL 原生支持 `ARRAY` 类型，SQLite 不支持 |
| 数据序列化 | 需要在 SQLite 中将数组序列化为 JSON 存储 |
| 类型透明 | 应用层代码不应感知底层数据库差异 |

### 1.3 使用场景

```python
# 模型定义中使用统一的 ArrayType
from src.database.model_types import StringArray, FloatArray

class Device(Base):
    capabilities = Column(StringArray, nullable=True)  # PostgreSQL: ARRAY, SQLite: JSON
    tags = Column(StringArray, nullable=True)

class CSIData(Base):
    amplitude = Column(FloatArray, nullable=False)     # PostgreSQL: ARRAY, SQLite: JSON
    phase = Column(FloatArray, nullable=False)
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 实现方式 |
|------|------|----------|
| 数组类型抽象 | 统一 PostgreSQL ARRAY 和 SQLite JSON | `ArrayType` 类 |
| 数据绑定处理 | 写入前转换数据格式 | `process_bind_param()` |
| 结果值处理 | 读取后还原数据格式 | `process_result_value()` |
| 方言适配 | 根据数据库类型选择实现 | `load_dialect_impl()` |

### 2.2 类型映射关系

```
应用层数据 (Python list)
         │
         ▼
┌─────────────────┬─────────────────┐
│   PostgreSQL    │     SQLite      │
│                 │                 │
│  ARRAY(TEXT)    │     JSON        │
│  ARRAY(FLOAT)   │     JSON        │
│                 │                 │
└─────────────────┴─────────────────┘
         │
         ▼
数据库层存储
```

---

## 3. 具体技术实现

### 3.1 核心类实现

```python
class ArrayType(sqltypes.TypeDecorator):
    """
    数组类型装饰器 - 实现 PostgreSQL 与 SQLite 的数组兼容
    
    继承链: ArrayType -> TypeDecorator -> TypeEngine
    """
    
    impl = Text              # 基础实现类型（fallback）
    cache_ok = True          # 允许 SQLAlchemy 缓存此类型
    
    def __init__(self, item_type: Type = String):
        """
        初始化数组类型
        
        Args:
            item_type: 数组元素类型，默认为 String
                      可选: String, Float, Integer 等
        """
        super().__init__()
        self.item_type = item_type
```

### 3.2 方言实现加载

```python
def load_dialect_impl(self, dialect):
    """
    根据数据库方言加载对应的类型实现
    
    Args:
        dialect: SQLAlchemy 方言对象（postgresql, sqlite, mysql 等）
    
    Returns:
        对应方言的类型描述符
    """
    if dialect.name == 'postgresql':
        # PostgreSQL: 使用原生 ARRAY 类型
        return dialect.type_descriptor(PostgreSQL_ARRAY(self.item_type))
    else:
        # SQLite/其他: 使用 JSON 类型存储
        return dialect.type_descriptor(JSON)
```

### 3.3 数据绑定处理（写入）

```python
def process_bind_param(self, value, dialect):
    """
    处理写入数据库前的参数值
    
    Args:
        value: Python 值（通常是 list）
        dialect: 当前数据库方言
    
    Returns:
        转换后的值，适合目标数据库存储
    """
    if value is None:
        return value
    
    if dialect.name == 'postgresql':
        # PostgreSQL: 直接传递 Python list，驱动会自动转换
        return value
    else:
        # SQLite: 确保值为 list 类型，JSON 类型会自动序列化
        return value if isinstance(value, (list, type(None))) else list(value)
```

### 3.4 结果值处理（读取）

```python
def process_result_value(self, value, dialect):
    """
    处理从数据库读取后的值
    
    Args:
        value: 数据库原始值
        dialect: 当前数据库方言
    
    Returns:
        转换后的 Python 值（list）
    """
    if value is None:
        return value
    
    if dialect.name == 'postgresql':
        # PostgreSQL: 驱动已将 ARRAY 转换为 Python list
        return value
    else:
        # SQLite: JSON 类型已自动反序列化为 Python list
        # 防御性编程：确保返回 list 类型
        return value if isinstance(value, list) else []
```

### 3.5 便捷类型别名

```python
# 预定义的常用数组类型
StringArray = ArrayType(String)        # 字符串数组
FloatArray = ArrayType(sqltypes.Float) # 浮点数数组

# 使用示例
from src.database.model_types import StringArray, FloatArray

# 定义模型
class MyModel(Base):
    tags = Column(StringArray)      # 等效于 ArrayType(String)
    scores = Column(FloatArray)     # 等效于 ArrayType(Float)
```

### 3.6 工厂函数

```python
def get_array_type(item_type: Type = String) -> Type:
    """
    获取数组类型的工厂函数
    
    Args:
        item_type: 数组元素类型
    
    Returns:
        ArrayType 类
    
    使用场景：动态创建数组类型
    """
    return ArrayType(item_type)

# 动态创建示例
IntegerArray = get_array_type(Integer)
DateTimeArray = get_array_type(DateTime)
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件关系图

```
model_types.py
├── 依赖
│   ├── sqlalchemy.String, Text, JSON    [基础类型]
│   ├── sqlalchemy.dialects.postgresql.ARRAY  [PostgreSQL 数组]
│   └── sqlalchemy.ext.compiler.compiles    [编译器扩展]
│
└── 被依赖
    └── src.database.models               [模型定义]
        ├── Device.capabilities           [StringArray]
        ├── Device.tags                   [StringArray]
        ├── CSIData.amplitude             [FloatArray]
        ├── CSIData.phase                 [FloatArray]
        ├── SystemMetric.tags             [StringArray]
        └── AuditLog.tags                 [StringArray]
```

### 4.2 关键代码位置

| 路径 | 行号 | 说明 |
|------|------|------|
| `ArrayType` 类定义 | 12-50 | 核心类型装饰器 |
| `load_dialect_impl` | 22-28 | 方言实现加载 |
| `process_bind_param` | 30-39 | 写入数据转换 |
| `process_result_value` | 41-50 | 读取数据转换 |
| `get_array_type` | 53-55 | 工厂函数 |
| `StringArray` | 59 | 字符串数组别名 |
| `FloatArray` | 60 | 浮点数数组别名 |

### 4.3 在模型中的使用

```python
# v1/src/database/models.py
from src.database.model_types import StringArray, FloatArray

class Device(Base):
    __tablename__ = "devices"
    
    capabilities = Column(StringArray, nullable=True)  # 设备能力列表
    tags = Column(StringArray, nullable=True)          # 标签列表
    # ...

class CSIData(Base):
    __tablename__ = "csi_data"
    
    amplitude = Column(FloatArray, nullable=False)     # CSI 幅度数组
    phase = Column(FloatArray, nullable=False)         # CSI 相位数组
    # ...
```

---

## 5. 依赖与外部交互

### 5.1 依赖包

| 包 | 模块 | 用途 |
|----|------|------|
| `sqlalchemy` | `String, Text, JSON` | 基础列类型 |
| `sqlalchemy` | `sqltypes.TypeDecorator` | 类型装饰器基类 |
| `sqlalchemy.dialects.postgresql` | `ARRAY` | PostgreSQL 数组类型 |
| `sqlalchemy.ext.compiler` | `compiles` | 类型编译器扩展 |

### 5.2 类型兼容性矩阵

| 数据库 | ARRAY 支持 | 存储方式 | 性能 |
|--------|-----------|----------|------|
| PostgreSQL | 原生支持 | ARRAY 类型 | 高 |
| SQLite | 不支持 | JSON 文本 | 中 |
| MySQL | 部分支持 | JSON 类型 | 中 |
| Oracle | 支持 | VARRAY | 高 |

### 5.3 数据流示例

```python
# 写入流程
python_list = ["wifi", "csi", "sensor"]
    │
    ▼
process_bind_param(value, dialect)
    │
    ├── PostgreSQL ──► ["wifi", "csi", "sensor"] (直接传递)
    │
    └── SQLite ──────► ["wifi", "csi", "sensor"] (JSON 序列化)
                           │
                           ▼
                    数据库存储: '["wifi", "csi", "sensor"]'

# 读取流程
数据库值
    │
    ├── PostgreSQL ──► ["wifi", "csi", "sensor"] (驱动转换)
    │
    └── SQLite ──────► '["wifi", "csi", "sensor"]' (JSON 字符串)
                           │
                           ▼
                    process_result_value(value, dialect)
                           │
                           ▼
                    ["wifi", "csi", "sensor"] (Python list)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知限制

| 限制 | 说明 | 影响 |
|------|------|------|
| 嵌套数组 | 不支持多维数组（Array of Array） | 复杂数据结构需用 JSON |
| 数组操作 | SQLite 不支持数组元素级操作 | 查询受限，需应用层处理 |
| 类型检查 | 运行时才能发现类型不匹配 | 开发期无法捕获 |
| 索引支持 | SQLite JSON 字段索引性能差 | 大数据量查询慢 |

### 6.2 边界情况

1. **空数组 vs NULL**
```python
# 当前行为
None        → 数据库 NULL
[]          → PostgreSQL: [], SQLite: '[]'

# 潜在问题：查询时需区分处理
session.query(Model).filter(Model.tags.is_(None))     # 仅匹配 NULL
session.query(Model).filter(Model.tags == [])         # 行为不一致
```

2. **非列表值输入**
```python
# process_bind_param 会尝试转换
tuple_value = (1, 2, 3)
# PostgreSQL: 可能报错或自动转换
# SQLite: list((1, 2, 3)) → [1, 2, 3]
```

3. **JSON 序列化限制**
```python
# SQLite 使用 JSON 存储，以下类型可能出问题
[datetime.now()]      # 需要自定义 JSONEncoder
[np.array([1, 2])]    # NumPy 数组不可 JSON 序列化
[set([1, 2, 3])]      # Set 不可 JSON 序列化
```

### 6.3 改进建议

#### 高优先级

1. **添加类型验证**
```python
def process_bind_param(self, value, dialect):
    if value is not None and not isinstance(value, (list, tuple)):
        raise TypeError(f"ArrayType expects list or tuple, got {type(value)}")
    # ... 原有逻辑
```

2. **统一空值处理**
```python
# 建议：空数组统一存储为 NULL 或统一存储为 []
def process_bind_param(self, value, dialect):
    if value == []:
        value = None  # 或保持 []
    # ... 原有逻辑
```

#### 中优先级

3. **支持嵌套数组**
```python
class NestedArrayType(ArrayType):
    """支持嵌套数组的类型"""
    
    def process_bind_param(self, value, dialect):
        if dialect.name != 'postgresql':
            # SQLite: 递归序列化嵌套结构
            import json
            return json.dumps(value)
        return value
```

4. **添加数组操作辅助方法**
```python
# 为 SQLite 提供数组操作函数
@compiles(ArrayType, 'sqlite')
def compile_array_sqlite(element, compiler, **kw):
    """自定义 SQLite 数组编译"""
    # 实现 JSON 数组操作
    pass
```

#### 低优先级

5. **性能优化**：PostgreSQL 使用 GIN 索引优化数组查询
6. **类型推断**：支持从类型注解自动推断 item_type
7. **文档完善**：添加更多使用示例和边界情况说明

### 6.4 测试建议

| 测试场景 | 测试内容 |
|----------|----------|
| 跨数据库兼容 | 同一模型在 PostgreSQL 和 SQLite 的读写一致性 |
| 空值处理 | None、[]、空字符串的行为 |
| 数据类型 | String、Float、Integer 数组的序列化/反序列化 |
| 边界值 | 大数组、特殊字符、Unicode |
| 并发写入 | 多线程/协程同时操作数组字段 |
