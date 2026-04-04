# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `ruv-neural-embed` crate 的**入口模块和架构声明中心**，承担以下核心职责：

1. **模块组织**：声明并公开 crate 的所有子模块
2. **类型重导出**：从 `ruv-neural-core` 重导出核心类型，提供统一访问路径
3. **公共 API 定义**：定义 crate 级别的公共接口和辅助函数
4. **文档入口**：作为 crate 文档的根节点，提供整体架构说明

### 架构定位
```
ruv-neural-embed (本 crate)
├── 嵌入方法实现
│   ├── spectral_embed.rs    (谱嵌入)
│   ├── topology_embed.rs    (拓扑嵌入)
│   ├── node2vec.rs          (随机游走嵌入)
│   ├── combined.rs          (组合嵌入)
│   └── temporal.rs          (时序嵌入)
├── 工具模块
│   ├── distance.rs          (距离度量)
│   └── rvf_export.rs        (RVF 格式导出)
└── lib.rs                   (本文件 - 入口)
```

---

## 功能点目的

### 1. 模块声明与公开
```rust
pub mod combined;
pub mod distance;
pub mod node2vec;
pub mod rvf_export;
pub mod spectral_embed;
pub mod temporal;
pub mod topology_embed;
```
- **目的**：使所有嵌入方法和工具模块对外可见
- **设计决策**：统一使用 `pub mod` 公开，无内部模块隐藏

### 2. 核心类型重导出
```rust
pub use ruv_neural_core::embedding::{EmbeddingMetadata, EmbeddingTrajectory, NeuralEmbedding};
pub use ruv_neural_core::graph::{BrainGraph, BrainGraphSequence};
pub use ruv_neural_core::traits::EmbeddingGenerator;
```
- **目的**：用户只需导入 `ruv_neural_embed` 即可使用核心类型
- **价值**：减少用户依赖认知负担，提供统一入口

### 3. 元数据辅助函数
```rust
pub fn default_metadata(
    method: &str,
    atlas: ruv_neural_core::brain::Atlas,
) -> EmbeddingMetadata {
    EmbeddingMetadata {
        subject_id: None,
        session_id: None,
        cognitive_state: None,
        source_atlas: atlas,
        embedding_method: method.to_string(),
    }
}
```
- **目的**：简化各嵌入模块的元数据创建
- **设计**：使用 `&str` 接收方法名，自动转换为 `String`

---

## 具体技术实现

### 模块架构分析

#### 嵌入方法模块（5个）
| 模块 | 核心类型 | 输出维度 | 算法类别 |
|------|----------|----------|----------|
| `spectral_embed` | `SpectralEmbedder` | dimension * 4 | 谱图论 |
| `topology_embed` | `TopologyEmbedder` | 动态 (8-12) | 图拓扑特征 |
| `node2vec` | `Node2VecEmbedder` | embedding_dim * 2 | 随机游走 |
| `combined` | `CombinedEmbedder` | 动态（累加） | 集成方法 |
| `temporal` | `TemporalEmbedder` | base_dim * 2 | 时序建模 |

#### 工具模块（2个）
| 模块 | 功能 | 依赖 |
|------|------|------|
| `distance` | 距离度量与相似性 | 无（纯函数） |
| `rvf_export` | RVF 格式序列化 | `serde`, `serde_json` |

### 统一接口设计

所有嵌入器实现 `EmbeddingGenerator` trait：
```rust
pub trait EmbeddingGenerator {
    fn embed(&self, graph: &BrainGraph) -> Result<NeuralEmbedding>;
    fn embedding_dim(&self) -> usize;
}
```

**设计优势**：
1. **可互换性**：`CombinedEmbedder` 可包含任何嵌入器
2. **类型擦除**：`Box<dyn EmbeddingGenerator>` 支持异构集合
3. **静态分发**：泛型代码可实现零开销抽象

### 文档组织

模块级文档（`//!`）提供：
- 嵌入方法概览
- RVF 导出功能说明
- 使用示例指引

---

## 关键代码路径与文件引用

### 依赖关系图
```
lib.rs
├── 依赖 ruv-neural-core
│   ├── embedding::{NeuralEmbedding, EmbeddingMetadata, EmbeddingTrajectory}
│   ├── graph::{BrainGraph, BrainGraphSequence}
│   ├── traits::EmbeddingGenerator
│   └── brain::Atlas
├── 子模块
│   ├── combined.rs ─────┐
│   ├── distance.rs      │
│   ├── node2vec.rs      ├── 均依赖 lib.rs 的 default_metadata
│   ├── rvf_export.rs    │
│   ├── spectral_embed.rs│
│   ├── temporal.rs      │
│   └── topology_embed.rs┘
```

### 类型流向
```
BrainGraph ──► EmbeddingGenerator::embed() ──► NeuralEmbedding
                                                    │
                                                    ▼
                                          RVF Export / Distance / Temporal
```

---

## 依赖与外部交互

### 外部 crate 依赖
| Crate | 版本管理 | 用途 |
|-------|----------|------|
| `ruv-neural-core` | workspace | 核心类型定义 |
| `ndarray` | workspace | 数值计算（子模块使用） |
| `serde` | workspace | 序列化（rvf_export 使用） |
| `serde_json` | workspace | JSON 处理（rvf_export 使用） |
| `rand` | workspace | 随机数（node2vec 使用） |

### Cargo.toml 配置
```toml
[features]
default = ["std"]
std = []
wasm = []
rvf = []
```
- **std**：标准库支持（默认）
- **wasm**：WebAssembly 目标支持
- **rvf**：RVF 格式支持（预留）

### 跨 crate 边界
```rust
// 下游 crate 典型使用方式
use ruv_neural_embed::{
    spectral_embed::SpectralEmbedder,
    topology_embed::TopologyEmbedder,
    combined::CombinedEmbedder,
    distance::euclidean_distance,
    NeuralEmbedding, BrainGraph, EmbeddingGenerator,
};
```

---

## 风险、边界与改进建议

### 当前架构风险

#### 1. 模块耦合
- **问题**：所有子模块通过 `default_metadata` 与 `lib.rs` 耦合
- **风险**：修改辅助函数可能影响所有子模块
- **评估**：当前风险可控，函数足够简单稳定

#### 2. 重导出膨胀
- **问题**：从 core 重导出所有核心类型
- **风险**：core 新增/修改类型会直接影响本 crate 的公开 API
- **缓解**：使用显式重导出（非 `pub use ruv_neural_core::*`）

#### 3. 测试组织
- **问题**：lib.rs 包含单元测试，与模块测试分散
- **风险**：测试覆盖率难以统一追踪
- **现状**：测试内容简单，主要验证重导出类型功能

### 改进建议

#### 1. 预lude 模块（中优先级）
```rust
// src/prelude.rs
pub use crate::{
    combined::CombinedEmbedder,
    distance::{cosine_similarity, euclidean_distance},
    spectral_embed::SpectralEmbedder,
    topology_embed::TopologyEmbedder,
    node2vec::Node2VecEmbedder,
    temporal::TemporalEmbedder,
    NeuralEmbedding, BrainGraph, EmbeddingGenerator,
};

// 用户只需：use ruv_neural_embed::prelude::*;
```

#### 2. 嵌入器注册宏（低优先级）
```rust
// 简化嵌入器声明
#[embedding_method(name = "spectral")]
pub struct SpectralEmbedder { ... }

// 自动生成 default_metadata 调用
```

#### 3. 功能门控细化
```toml
[features]
default = ["all-embedders", "distance", "rvf"]
all-embedders = ["spectral", "topology", "node2vec", "combined", "temporal"]
spectral = []
topology = []
node2vec = ["dep:rand"]
combined = ["spectral", "topology"]  # 依赖其他嵌入器
temporal = []
distance = []
rvf = ["dep:serde", "dep:serde_json"]
```

#### 4. 嵌入器工厂模式
```rust
pub enum EmbedderConfig {
    Spectral { dimension: usize },
    Topology { include_mincut: bool, ... },
    Node2Vec { dimension: usize, walk_length: usize },
    Combined(Vec<(EmbedderConfig, f64)>),
}

impl EmbedderConfig {
    pub fn build(&self) -> Box<dyn EmbeddingGenerator> {
        match self { ... }
    }
}
```

### API 演进建议

#### 版本兼容性
- 当前为 0.x 版本，API 可自由演进
- 建议稳定后遵循语义化版本控制

#### 文档完善
- 添加更多使用示例
- 提供性能基准数据
- 补充算法选择指南

---

## 总结

`lib.rs` 作为 `ruv-neural-embed` crate 的入口，设计简洁清晰：

**优点**：
- 模块组织清晰，职责分明
- 统一接口设计（EmbeddingGenerator trait）
- 类型重导出减少用户依赖复杂度

**待改进**：
- 可添加 prelude 模块简化导入
- 功能门控可更细粒度
- 文档可补充更多实际用例

整体架构适合当前规模，为后续扩展预留了充足空间。
