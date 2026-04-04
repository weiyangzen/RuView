# types.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/types.rs`
- **大小**: 11,032 bytes
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV 协议核心数据类型定义

---

## 场景与职责

### 业务场景

`types.rs` 定义了 CRV (Coordinate Remote Viewing) 协议在 ruvector 向量数据库中的完整数据模型。CRV 是一种结构化的远程观察方法论，需要精确的数据结构来表示：

1. **会话标识**: 多观察者、多目标的跟踪
2. **阶段数据**: I-VI 阶段的不同数据类型
3. **感知分类**: Gestalt 类型、感官模态、几何类型等
4. **元数据**: AOL 检测、交叉引用、收敛结果

### 核心职责

`types.rs` 是系统的数据契约层：

1. **类型别名**: 定义领域特定的标识符类型
2. **枚举定义**: 分类体系（Gestalt、感官模态、几何类型、空间关系）
3. **结构体定义**: 各阶段数据容器
4. **配置结构**: 系统参数集中管理
5. **序列化支持**: 所有类型支持 serde 序列化
6. **默认值**: 提供合理的默认配置

---

## 功能点目的

### 1. 标识符类型

```rust
pub type SessionId = String;        // 会话标识
pub type TargetCoordinate = String; // 目标坐标
pub type EntryId = String;          // 条目标识
```

**设计决策**:
- 使用类型别名而非新类型，简化使用
- 字符串类型支持灵活的标识格式
- 未来可迁移到 UUID 或结构化 ID

### 2. Gestalt 类型枚举

```rust
pub enum GestaltType {
    Manmade,   // 0 - 人造结构
    Natural,   // 1 - 自然形态
    Movement,  // 2 - 动态/运动
    Energy,    // 3 - 能量/力场
    Water,     // 4 - 水/液体
    Land,      // 5 - 陆地/地形
}
```

**方法**:
```rust
impl GestaltType {
    pub fn all() -> &'static [GestaltType];  // 返回所有变体
    pub fn index(&self) -> usize;            // 返回索引 0-5
}
```

**用途**: Stage I ideogram 分类，对应 Poincaré Ball 中的原型位置

### 3. 感官模态枚举

```rust
pub enum SensoryModality {
    Texture,      // 0 - 质地
    Color,        // 1 - 颜色
    Temperature,  // 2 - 温度
    Sound,        // 3 - 声音
    Smell,        // 4 - 气味
    Taste,        // 5 - 味道
    Dimension,    // 6 - 尺寸
    Luminosity,   // 7 - 亮度
}
```

**用途**: Stage II 感官印象分类，对应多头注意力的 8 个头

### 4. 几何类型枚举

```rust
pub enum GeometricKind {
    Point,      // 0
    Line,       // 1
    Curve,      // 2
    Rectangle,  // 3
    Circle,     // 4
    Triangle,   // 5
    Polygon,    // 6
    Freeform,   // 7
}
```

**用途**: Stage III 空间草图的几何元素分类

### 5. 空间关系枚举

```rust
pub enum SpatialRelationType {
    Adjacent,    // 相邻
    Contains,    // 包含
    Above,       // 上方
    Below,       // 下方
    Inside,      // 内部
    Surrounding, // 环绕
    Connected,   // 连接
    Separated,   // 分离
}
```

**用途**: Stage III 元素间的拓扑关系，映射到 GNN 边权重

### 6. 阶段数据结构

#### Stage I: Ideogram 数据
```rust
pub struct StageIData {
    pub stroke: Vec<(f32, f32)>,           // 笔画轨迹
    pub spontaneous_descriptor: String,    // 自发描述词
    pub classification: GestaltType,       // Gestalt 分类
    pub confidence: f32,                   // 置信度 0-1
}
```

#### Stage II: 感官数据
```rust
pub struct StageIIData {
    pub impressions: Vec<(SensoryModality, String)>, // 感官印象列表
    pub feature_vector: Option<Vec<f32>>,            // 预计算特征
}
```

#### Stage III: 空间数据
```rust
pub struct StageIIIData {
    pub sketch_elements: Vec<SketchElement>,      // 草图元素
    pub relationships: Vec<SpatialRelationship>,  // 空间关系
}

pub struct SketchElement {
    pub label: String,           // 唯一标签
    pub kind: GeometricKind,     // 几何类型
    pub position: (f32, f32),    // 2D 位置
    pub scale: Option<f32>,      // 可选缩放
}

pub struct SpatialRelationship {
    pub from: String,                    // 源标签
    pub to: String,                      // 目标标签
    pub relation: SpatialRelationType,   // 关系类型
    pub strength: f32,                   // 强度 0-1
}
```

#### Stage IV: 情感/AOL 数据
```rust
pub struct StageIVData {
    pub emotional_impact: Vec<(String, f32)>,  // (情感, 强度)
    pub tangibles: Vec<String>,                // 有形描述
    pub intangibles: Vec<String>,              // 无形描述
    pub aol_detections: Vec<AOLDetection>,     // AOL 检测
}

pub struct AOLDetection {
    pub content: String,       // AOL 内容
    pub timestamp_ms: u64,     // 时间戳
    pub flagged: bool,         // 是否标记
    pub anomaly_score: f32,    // 异常分数 0-1
}
```

#### Stage V: 探查数据
```rust
pub struct StageVData {
    pub probes: Vec<SignalLineProbe>,
    pub cross_references: Vec<CrossReference>,
}

pub struct SignalLineProbe {
    pub query: String,              // 探查问题
    pub target_stage: u8,           // 目标阶段
    pub attention_weights: Vec<f32>, // 注意力权重
    pub top_candidates: Vec<usize>, // top-k 候选
}

pub struct CrossReference {
    pub from_stage: u8,     // 源阶段
    pub from_entry: usize,  // 源条目
    pub to_stage: u8,       // 目标阶段
    pub to_entry: usize,    // 目标条目
    pub score: f32,         // 相似度
}
```

#### Stage VI: 综合数据
```rust
pub struct StageVIData {
    pub partitions: Vec<TargetPartition>,      // 分区列表
    pub composite_description: String,         // 综合描述
    pub partition_confidence: Vec<f32>,        // 各分区置信度
}

pub struct TargetPartition {
    pub label: String,                    // 分区标签
    pub member_entries: Vec<(u8, usize)>, // 成员条目 (阶段, 索引)
    pub centroid: Vec<f32>,               // 质心嵌入
    pub separation_strength: f32,         // 分离强度
}
```

### 7. 会话条目

```rust
pub struct CrvSessionEntry {
    pub session_id: SessionId,
    pub coordinate: TargetCoordinate,
    pub stage: u8,                    // 1-6
    pub embedding: Vec<f32>,          // 嵌入向量
    pub metadata: HashMap<String, serde_json::Value>,
    pub timestamp_ms: u64,
}
```

**用途**: 数据库存储格式，包含完整的上下文信息

### 8. 配置结构

```rust
pub struct CrvConfig {
    pub dimensions: usize,              // 嵌入维度 (默认 384)
    pub curvature: f32,                 // Poincaré 曲率 (默认 1.0)
    pub aol_threshold: f32,             // AOL 阈值 (默认 0.7)
    pub refractory_period_ms: f64,      // SNN 不应期 (默认 50.0)
    pub snn_dt: f64,                    // SNN 时间步 (默认 1.0)
    pub search_temperature: f32,        // 搜索温度 (默认 1.0)
    pub convergence_threshold: f32,     // 收敛阈值 (默认 0.75)
}
```

**默认值设计**:
- 384 维: 平衡表达能力和计算效率
- 曲率 1.0: 标准 Poincaré Ball
- 阈值 0.7: 经验值，平衡敏感性和特异性

### 9. 收敛结果

```rust
pub struct ConvergenceResult {
    pub session_pairs: Vec<(SessionId, SessionId)>, // 收敛的会话对
    pub scores: Vec<f32>,                           // 相似度分数
    pub convergent_stages: Vec<u8>,                 // 收敛的阶段
    pub consensus_embedding: Option<Vec<f32>>,      // 共识嵌入
}
```

**用途**: 多观察者一致性分析结果

---

## 具体技术实现

### 序列化支持

所有数据结构都派生 `Serialize` 和 `Deserialize`：
```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct StageIData { /* ... */ }
```

**用途**: JSON 存储、网络传输、配置持久化

### 默认值实现

```rust
impl Default for CrvConfig {
    fn default() -> Self {
        Self {
            dimensions: 384,
            curvature: 1.0,
            aol_threshold: 0.7,
            refractory_period_ms: 50.0,
            snn_dt: 1.0,
            search_temperature: 1.0,
            convergence_threshold: 0.75,
        }
    }
}
```

### 枚举索引方法

```rust
impl GestaltType {
    pub fn index(&self) -> usize {
        match self {
            GestaltType::Manmade => 0,
            GestaltType::Natural => 1,
            // ...
        }
    }
}
```

**用途**: 数组索引、原型查找、编码映射

---

## 关键代码路径与文件引用

### 类型使用分布

| 类型 | 定义位置 | 主要使用者 |
|------|----------|------------|
| `GestaltType` | types.rs:19 | stage_i.rs |
| `SensoryModality` | types.rs:75 | stage_ii.rs |
| `GeometricKind` | types.rs:127 | stage_iii.rs |
| `SpatialRelationType` | types.rs:153 | stage_iii.rs |
| `Stage*Data` | types.rs:62-242 | 对应 stage_*.rs |
| `CrvConfig` | types.rs:275 | 所有 encoder |
| `CrvSessionEntry` | types.rs:258 | session.rs |

### 导入链

```
lib.rs
├── pub mod types
└── pub use types::{...}

session.rs
└── use crate::types::*;

stage_*.rs
└── use crate::types::{CrvConfig, Stage*Data, ...};
```

---

## 依赖与外部交互

### 外部 Crate 依赖

```rust
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
```

| Crate | 用途 |
|-------|------|
| serde | 序列化/反序列化 |
| std::collections::HashMap | 元数据存储 |

### 序列化示例

```rust
// CrvSessionEntry 序列化示例
{
  "session_id": "sess-001",
  "coordinate": "1234-5678",
  "stage": 1,
  "embedding": [0.1, 0.2, 0.3, ...],
  "metadata": {},
  "timestamp_ms": 1000
}
```

---

## 风险、边界与改进建议

### 当前风险

1. **类型别名过于宽松**: `SessionId = String` 无格式验证
2. **f32 精度**: 嵌入向量使用 f32，大规模计算可能累积误差
3. **无版本控制**: 数据结构变更可能导致序列化不兼容
4. **时间戳精度**: `timestamp_ms` 为 u64，但当前未使用

### 边界情况

| 场景 | 行为 | 评估 |
|------|------|------|
| confidence > 1.0 | 无验证，直接使用 | ⚠️ 应限制在 [0,1] |
| strength > 1.0 | 无验证 | ⚠️ 应限制在 [0,1] |
| stage 不在 1-6 | 运行时错误 | ⚠️ 应在类型层面限制 |
| 空 embedding | 允许 | ✅ 某些场景合理 |
| 负值坐标 | 允许 | ✅ Stage III 可能使用相对坐标 |

### 改进建议

1. **新类型模式**:
   ```rust
   #[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
   pub struct SessionId(String);
   
   impl SessionId {
       pub fn new(id: impl Into<String>) -> Result<Self, ValidationError> {
           let s = id.into();
           if s.is_empty() {
               return Err(ValidationError::EmptySessionId);
           }
           Ok(Self(s))
       }
   }
   ```

2. **范围验证**:
   ```rust
   pub struct Confidence(f32);
   
   impl Confidence {
       pub fn new(value: f32) -> Result<Self, String> {
           if (0.0..=1.0).contains(&value) {
               Ok(Self(value))
           } else {
               Err(format!("Confidence must be in [0,1], got {}", value))
           }
       }
   }
   ```

3. **阶段类型安全**:
   ```rust
   #[derive(Debug, Clone, Copy, PartialEq, Eq)]
   #[repr(u8)]
   pub enum Stage {
       I = 1, II = 2, III = 3, IV = 4, V = 5, VI = 6,
   }
   
   impl TryFrom<u8> for Stage {
       type Error = String;
       fn try_from(value: u8) -> Result<Self, Self::Error> {
           match value {
               1 => Ok(Stage::I),
               // ...
               _ => Err(format!("Invalid stage: {}", value)),
           }
       }
   }
   ```

4. **版本控制**:
   ```rust
   #[derive(Serialize, Deserialize)]
   pub struct CrvSessionEntry {
       #[serde(default = "default_version")]
       pub version: u32,
       // ...
   }
   
   fn default_version() -> u32 { 1 }
   ```

5. **构建器模式**:
   ```rust
   impl StageIData {
       pub fn builder() -> StageIDataBuilder {
           StageIDataBuilder::default()
       }
   }
   
   pub struct StageIDataBuilder {
       stroke: Vec<(f32, f32)>,
       // ...
   }
   ```

6. **验证 trait**:
   ```rust
   pub trait Validate {
       fn validate(&self) -> Result<(), Vec<String>>;
   }
   
   impl Validate for StageIVData {
       fn validate(&self) -> Result<(), Vec<String>> {
           let mut errors = Vec::new();
           for (_, intensity) in &self.emotional_impact {
               if *intensity < 0.0 || *intensity > 1.0 {
                   errors.push(format!("Invalid intensity: {}", intensity));
               }
           }
           if errors.is_empty() { Ok(()) } else { Err(errors) }
       }
   }
   ```

7. **文档化变体**:
   ```rust
   pub enum GestaltType {
       /// Human-made structures, artifacts (buildings, vehicles, etc.)
       Manmade,
       /// Organic, natural formations (trees, mountains, etc.)
       Natural,
       // ...
   }
   ```

8. **配置验证**:
   ```rust
   impl CrvConfig {
       pub fn validate(&self) -> Result<(), Vec<String>> {
           let mut errors = Vec::new();
           if self.dimensions == 0 {
               errors.push("dimensions must be > 0".to_string());
           }
           if self.curvature <= 0.0 {
               errors.push("curvature must be > 0".to_string());
           }
           // ...
           if errors.is_empty() { Ok(()) } else { Err(errors) }
       }
   }
   ```

9. **类型转换辅助**:
   ```rust
   impl From<GestaltType> for usize {
       fn from(g: GestaltType) -> Self {
           g.index()
       }
   }
   ```

10. **测试辅助**:
    ```rust
    #[cfg(test)]
    impl StageIData {
        pub fn test_fixture() -> Self {
            Self {
                stroke: vec![(0.0, 0.0), (1.0, 1.0)],
                spontaneous_descriptor: "test".to_string(),
                classification: GestaltType::Manmade,
                confidence: 0.9,
            }
        }
    }
    ```
