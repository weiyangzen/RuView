# lib.rs 深度研究文档

## 1. 场景与职责

`lib.rs` 是 **wifi-densepose-sensing-server crate 的库入口文件**，定义了该 crate 对外暴露的公共模块接口。作为库的根模块，它负责组织和导出感知服务器的核心功能组件。

### 核心职责

1. **模块组织**：声明并导出 crate 内的所有公共子模块
2. **API 边界定义**：明确区分库的内部实现与对外暴露的接口
3. **文档入口**：提供 crate 级别的高级文档和使用说明

### 架构定位

```
wifi-densepose-sensing-server crate
├── lib.rs (本文件) - 库入口，模块导出
├── main.rs - 二进制入口（sensing-server 可执行文件）
├── vital_signs.rs - 生命体征检测
├── rvf_container.rs - RVF 模型容器
├── rvf_pipeline.rs - RVF 管道
├── graph_transformer.rs - 图 Transformer 模型
├── trainer.rs - 训练器
├── dataset.rs - 数据集处理
├── sona.rs - SONA 在线适应
├── sparse_inference.rs - 稀疏推理
└── embedding.rs - 对比学习嵌入
```

## 2. 功能点目的

### 2.1 模块导出声明

**目的**：将内部模块暴露为 crate 的公共 API

**导出模块列表**：

| 模块名 | 功能描述 | 主要使用者 |
|-------|---------|-----------|
| `vital_signs` | 生命体征检测（呼吸率、心率） | main.rs |
| `rvf_container` | RuVector Format 模型容器 | main.rs, trainer.rs |
| `rvf_pipeline` | 模型加载管道 | main.rs |
| `graph_transformer` | CSI 到姿态的图 Transformer 模型 | main.rs, embedding.rs, trainer.rs |
| `trainer` | 模型训练管道 | main.rs, training_api.rs |
| `dataset` | 数据集加载和处理 | trainer.rs |
| `sona` | SONA 在线适应（LoRA + EWC++） | embedding.rs, trainer.rs |
| `sparse_inference` | 稀疏推理和量化 | embedding.rs |
| `embedding` | 对比学习嵌入和指纹索引 | main.rs, trainer.rs |

### 2.2 Crate 级别文档

**目的**：提供高级功能概述和使用指引

**文档内容**：
- 生命体征检测功能
- RVF（RuVector Format）二进制容器支持

## 3. 具体技术实现

### 3.1 模块声明语法

```rust
// 使用 pub mod 声明公共模块
pub mod vital_signs;
pub mod rvf_container;
pub mod rvf_pipeline;
pub mod graph_transformer;
pub mod trainer;
pub mod dataset;
pub mod sona;
pub mod sparse_inference;
pub mod embedding;
```

### 3.2 模块可见性规则

```rust
// 当前实际导出的模块（全部 public）
pub mod adaptive_classifier;  // 在 main.rs 中直接声明，不在 lib.rs 中
// ... 其他 main.rs 中声明的模块
```

**注意**：`lib.rs` 中导出的模块与 `main.rs` 中通过 `mod` 声明的模块是独立的。
- `lib.rs` 导出的模块用于库的使用者（其他 crate 或集成测试）
- `main.rs` 中的 `mod` 声明用于二进制可执行文件的私有模块

## 4. 关键代码路径与文件引用

### 4.1 模块文件映射

```
lib.rs 声明          实际文件路径
─────────────────────────────────────────────────
vital_signs     →    src/vital_signs.rs
rvf_container   →    src/rvf_container.rs
rvf_pipeline    →    src/rvf_pipeline.rs
graph_transformer →  src/graph_transformer.rs
trainer         →    src/trainer.rs
dataset         →    src/dataset.rs
sona            →    src/sona.rs
sparse_inference →   src/sparse_inference.rs
embedding       →    src/embedding.rs
```

### 4.2 调用方分析

**库的使用者**：
```
main.rs (sensing-server 二进制)
├── wifi_densepose_sensing_server::graph_transformer
├── wifi_densepose_sensing_server::trainer
├── wifi_densepose_sensing_server::dataset
└── wifi_densepose_sensing_server::embedding

training_api.rs
└── wifi_densepose_sensing_server::trainer

// 其他 crate（潜在）
external_crate
└── wifi_densepose_sensing_server::graph_transformer
```

### 4.3 Cargo.toml 配置

```toml
[lib]
name = "wifi_densepose_sensing_server"
path = "src/lib.rs"

[[bin]]
name = "sensing-server"
path = "src/main.rs"
```

## 5. 依赖与外部交互

### 5.1 模块间依赖关系

```
lib.rs (导出层)
    │
    ├── graph_transformer ←── 被 embedding, trainer 使用
    ├── sona ←────────────── 被 embedding 使用
    ├── sparse_inference ←── 被 embedding 使用
    ├── embedding ←───────── 被 trainer 使用
    ├── trainer ←─────────── 依赖 dataset, graph_transformer, embedding
    ├── dataset ←─────────── 独立
    ├── vital_signs ←─────── 独立
    ├── rvf_container ←───── 独立
    └── rvf_pipeline ←────── 依赖 rvf_container
```

### 5.2 外部 crate 依赖

通过 `Cargo.toml` 引入：
- `axum` - Web 框架
- `tokio` - 异步运行时
- `serde` - 序列化
- `tracing` - 日志
- `wifi-densepose-signal` - 信号处理
- `wifi-densepose-wifiscan` - WiFi 扫描

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| **模块导出不完整** | 某些模块只在 main.rs 中声明，库用户无法访问 | 评估是否应移至 lib.rs |
| **循环依赖** | 模块间依赖复杂，可能形成循环 | 当前无循环，但需谨慎维护 |
| **API 稳定性** | 频繁重构可能导致 API 变化 | 使用语义化版本控制 |

### 6.2 边界条件

1. **模块加载顺序**：Rust 模块系统按声明顺序处理，但无实际运行时依赖
2. **条件编译**：当前无 `#[cfg]` 条件模块，所有模块始终编译
3. **文档测试**：`cargo test --doc` 会测试文档中的代码示例

### 6.3 改进建议

#### 短期（高优先级）

1. **统一模块导出**：
   ```rust
   // 当前：main.rs 中声明的模块 lib.rs 中不可用
   // 建议：评估哪些模块应该同时导出到 lib
   
   // 例如，如果其他 crate 需要用到：
   pub mod adaptive_classifier;
   pub mod field_bridge;
   pub mod multistatic_bridge;
   pub mod tracker_bridge;
   ```

2. **预lude 模块**：
   ```rust
   // 添加 prelude 方便用户使用
   pub mod prelude {
       pub use crate::graph_transformer::{CsiToPoseTransformer, TransformerConfig};
       pub use crate::embedding::{EmbeddingExtractor, EmbeddingConfig};
       pub use crate::trainer::Trainer;
   }
   ```

3. **特性标志**：
   ```toml
   # Cargo.toml
   [features]
   default = ["training"]
   training = ["trainer", "dataset"]
   edge = ["sparse_inference"]  # 仅边缘部署所需
   ```
   
   ```rust
   // lib.rs
   #[cfg(feature = "training")]
   pub mod trainer;
   #[cfg(feature = "training")]
   pub mod dataset;
   ```

#### 中期（中优先级）

4. **模块文档完善**：
   ```rust
   /// # vital_signs 模块
   /// 
   /// 提供从 WiFi CSI 数据检测生命体征的功能。
   /// 
   /// ## 主要类型
   /// - [`VitalSignDetector`]: 生命体征检测器
   /// - [`VitalSigns`]: 检测结果（呼吸率、心率、置信度）
   /// 
   /// ## 使用示例
   /// ```
   /// use wifi_densepose_sensing_server::vital_signs::VitalSignDetector;
   /// 
   /// let detector = VitalSignDetector::new(config);
   /// let signs = detector.detect(&csi_data);
   /// ```
   pub mod vital_signs;
   ```

5. **重新导出常用类型**：
   ```rust
   // lib.rs 根级别重新导出
   pub use graph_transformer::{CsiToPoseTransformer, TransformerConfig, PoseOutput};
   pub use embedding::{EmbeddingExtractor, EmbeddingConfig, FingerprintIndex};
   ```

6. **版本兼容性声明**：
   ```rust
   //! # 版本兼容性
   //! 
   //! 本 crate 遵循语义化版本控制：
   //! - 主版本：不兼容的 API 变更
   //! - 次版本：向后兼容的功能添加
   //! - 补丁版本：向后兼容的问题修复
   ```

#### 长期（低优先级）

7. **子 crate 拆分**：
   - `wifi-densepose-core`: graph_transformer, embedding
   - `wifi-densepose-training`: trainer, dataset
   - `wifi-densepose-edge`: sparse_inference, sona
   - `wifi-densepose-server`: vital_signs, rvf_container, 二进制

8. **C FFI 接口**：
   ```rust
   #[no_mangle]
   pub extern "C" fn wifi_densepose_create_model(config: *const c_char) -> *mut Model {
       // 允许其他语言调用
   }
   ```

### 6.4 测试覆盖

当前 `lib.rs` 本身无测试代码（仅模块声明），但可通过以下方式验证：

```bash
# 编译检查
cargo check --lib

# 文档构建
cargo doc --lib --no-deps

# 文档测试
cargo test --doc

# 检查公共 API
cargo public-api  # 需安装 cargo-public-api
```

**建议补充**：
- 集成测试（`tests/` 目录）验证模块组合使用
- 文档示例测试确保代码片段可运行
- API 兼容性检查（CI 中）

### 6.5 文档质量

当前文档较简洁，建议扩展：

```rust
//! WiFi-DensePose Sensing Server 库
//!
//! 本库提供 WiFi 信号感知功能，包括：
//! - 从 CSI 数据估计人体姿态
//! - 生命体征检测（呼吸、心率）
//! - 对比学习嵌入提取
//! - 在线模型适应
//!
//! ## 快速开始
//!
//! ```no_run
//! use wifi_densepose_sensing_server::graph_transformer::{
//!     CsiToPoseTransformer, TransformerConfig
//! };
//!
//! let config = TransformerConfig::default();
//! let model = CsiToPoseTransformer::new(config);
//! ```
//!
//! ## 特性
//!
//! - `training`: 启用训练功能（默认开启）
//! - `edge`: 优化边缘部署
//!
//! ## 架构
//!
//! ```text
//! CSI 输入 → Graph Transformer → 姿态输出
//!     ↓
//! Embedding Extractor → 指纹索引
//!     ↓
//! SONA 适应 → 模型更新
//! ```
```
