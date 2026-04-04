# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `ruv-neural-memory` crate 的入口模块，负责统一暴露 crate 的公共 API。该 crate 是 rUv Neural 管道中的记忆存储层，提供神经状态嵌入的持久化存储、向量搜索和纵向跟踪能力。

**核心定位：**
- 作为神经记忆系统的统一接口层
- 整合多种存储后端（内存、HNSW索引、会话管理）
- 支持纵向时间序列分析和漂移检测
- 提供跨格式的数据持久化（Bincode/RVF）

**架构角色：**
```
ruv-neural-core (核心类型/错误/Traits)
        ↓
ruv-neural-memory (本crate - 存储实现)
        ↓
下游应用/管道编排层
```

## 功能点目的

### 模块组织

| 模块 | 职责 | 主要类型 |
|------|------|----------|
| `hnsw` | 近似最近邻搜索 | `HnswIndex` |
| `longitudinal` | 纵向漂移检测 | `LongitudinalTracker`, `TrendDirection` |
| `persistence` | 数据持久化 | `save_store`, `load_store`, `save_rvf`, `load_rvf` |
| `session` | 会话管理 | `SessionMemory`, `SessionMetadata` |
| `store` | 内存存储 | `NeuralMemoryStore` |

### 公共 API 导出

```rust
// 核心类型重导出
pub use hnsw::HnswIndex;
pub use longitudinal::{LongitudinalTracker, TrendDirection};
pub use persistence::{load_rvf, load_store, save_rvf, save_store};
pub use session::{SessionMemory, SessionMetadata};
pub use store::NeuralMemoryStore;
```

这种设计允许下游用户通过单一入口访问所有功能：

```rust
use ruv_neural_memory::{HnswIndex, NeuralMemoryStore, SessionMemory};
```

## 具体技术实现

### Crate 特性配置

`Cargo.toml` 定义的特性：

```toml
[features]
default = ["std"]
std = []
wasm = []
```

- `std` 特性：标准库支持（默认）
- `wasm` 特性：WebAssembly 目标支持（待实现）

### 文档注释规范

采用 Rust 标准文档格式，包含：
- 模块级描述（//!）
- 功能概述
- 与生态系统的集成说明

```rust
//! rUv Neural Memory — Persistent neural state memory with vector search
//! and longitudinal tracking.
//!
//! This crate provides in-memory and persistent storage for neural embeddings,
//! supporting brute-force and HNSW-based nearest neighbor search, session-based
//! memory management, and longitudinal drift detection.
```

## 关键代码路径与文件引用

### 模块层次结构

```
lib.rs
├── hnsw.rs      (HNSW 近似最近邻索引)
├── longitudinal.rs (纵向轨迹跟踪)
├── persistence.rs (文件持久化)
├── session.rs   (会话管理)
└── store.rs     (内存存储)
```

### 类型依赖关系

```
NeuralMemoryStore (基础存储)
    ↑
SessionMemory (会话层包装)
    ↑
LongitudinalTracker (时间序列分析)

HnswIndex (独立索引，可组合使用)

persistence (工具函数，操作上述类型)
```

### 与 core crate 的关系

```rust
// 所有子模块依赖的核心类型
ruv_neural_core::embedding::NeuralEmbedding
ruv_neural_core::error::{Result, RuvNeuralError}
ruv_neural_core::topology::CognitiveState
ruv_neural_core::traits::NeuralMemory
ruv_neural_core::rvf::RvfFile
```

## 依赖与外部交互

### 依赖图

```
ruv-neural-memory
├── ruv-neural-core (workspace)
│   ├── NeuralEmbedding
│   ├── NeuralMemory trait
│   ├── RvfFile
│   └── CognitiveState
├── serde (workspace)
├── serde_json (workspace)
├── bincode (workspace)
└── tracing (workspace)
```

### Trait 实现关系

`NeuralMemoryStore` 实现 `ruv_neural_core::traits::NeuralMemory`：

```rust
impl NeuralMemory for NeuralMemoryStore {
    fn store(&mut self, embedding: &NeuralEmbedding) -> Result<()>;
    fn query_nearest(&self, embedding: &NeuralEmbedding, k: usize) 
        -> Result<Vec<NeuralEmbedding>>;
    fn query_by_state(&self, state: CognitiveState) -> Result<Vec<NeuralEmbedding>>;
}
```

## 风险、边界与改进建议

### 当前限制

1. **WASM 支持**: `wasm` 特性已定义但未完整实现
2. **模块可见性**: 所有子模块都是 `pub`，内部实现细节暴露较多
3. **API 一致性**: 部分模块使用函数式 API（persistence），部分使用面向对象（store/session）

### 改进建议

1. **API 统一**: 
   - 考虑为 persistence 模块提供结构体封装，与 store/session 风格一致
   - 或提供统一的 `MemoryBackend` trait 抽象

2. **WASM 完整支持**:
   - 添加 `js-sys` 和 `wasm-bindgen` 依赖
   - 实现基于 IndexedDB 的持久化后端
   - 条件编译排除文件系统相关代码

3. **模块可见性**:
   ```rust
   // 当前
   pub mod hnsw;
   
   // 建议：如果内部实现细节不应暴露
   mod hnsw;
   pub use hnsw::HnswIndex;
   ```

4. **特性优化**:
   ```toml
   [features]
   default = ["std", "hnsw"]
   std = []
   wasm = ["serde/wasm", "ruv-neural-core/wasm"]
   hnsw = []  # 使 HNSW 成为可选特性
   persistence = ["bincode"]  # 持久化可选
   ```

5. **文档增强**:
   - 添加使用示例代码
   - 提供模块间协作的架构图
   - 补充性能基准数据

### 版本兼容性

当前版本跟随 workspace 统一版本管理：
```toml
version.workspace = true
```

确保与 `ruv-neural-core` 的版本同步更新。
