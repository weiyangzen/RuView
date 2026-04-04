# lib.rs 深度研究文档

## 1. 场景与职责

`lib.rs` 是 `wifi-densepose-sensing-server` crate 的库入口文件，定义了该 crate 的公共 API 结构和模块组织。作为 Rust 库的标准入口点，它承担着以下核心职责：

### 核心职责

1. **模块声明与导出**：声明 crate 内部的所有子模块，控制哪些模块对外可见
2. **API 边界定义**：作为库与外部调用者之间的契约，明确公开接口
3. **文档入口**：提供 crate 级别的高层次文档和用途说明
4. **功能聚合**：将分散的功能模块（vital signs、embedding、training 等）组织为统一的整体

### 在系统架构中的位置

```
wifi-densepose-sensing-server crate
├── lib.rs          (本文件 - 库入口)
├── main.rs         (二进制入口 - 服务器主程序)
├── vital_signs.rs  (生命体征检测)
├── rvf_container.rs (RVF 模型容器)
├── rvf_pipeline.rs  (RVF 加载流水线)
├── graph_transformer.rs (图 Transformer 模型)
├── trainer.rs      (训练逻辑)
├── dataset.rs      (数据集处理)
├── sona.rs         (SONA 在线适应)
├── sparse_inference.rs (稀疏推理)
└── embedding.rs    (对比学习嵌入)
```

## 2. 功能点目的

### 2.1 模块导出声明

**目的**：明确哪些模块对外公开，哪些仅供内部使用

```rust
pub mod vital_signs;      // 公开：生命体征检测 API
pub mod rvf_container;    // 公开：RVF 模型容器格式
pub mod rvf_pipeline;     // 公开：模型加载流水线
pub mod graph_transformer;// 公开：图 Transformer 模型
pub mod trainer;          // 公开：训练接口
pub mod dataset;          // 公开：数据集处理
pub mod sona;             // 公开：SONA 在线适应
pub mod sparse_inference; // 公开：稀疏推理引擎
pub mod embedding;        // 公开：对比学习嵌入
```

### 2.2 Crate 级别文档

**目的**：向库使用者说明 crate 的功能和使用场景

```rust
//! WiFi-DensePose Sensing Server library.
//!
//! This crate provides:
//! - Vital sign detection from WiFi CSI amplitude data
//! - RVF (RuVector Format) binary container for model weights
```

**当前功能范围**：
- 从 WiFi CSI 幅度数据进行生命体征检测
- RVF（RuVector Format）二进制容器用于模型权重存储

## 3. 具体技术实现

### 3.1 代码结构分析

```rust
//! WiFi-DensePose Sensing Server library.
//!
//! This crate provides:
//! - Vital sign detection from WiFi CSI amplitude data
//! - RVF (RuVector Format) binary container for model weights

pub mod vital_signs;      // 生命体征检测模块
pub mod rvf_container;    // RVF 容器格式模块
pub mod rvf_pipeline;     // RVF 加载流水线模块
pub mod graph_transformer;// 图 Transformer 神经网络
pub mod trainer;          // 模型训练模块
pub mod dataset;          // 数据集处理模块
pub mod sona;             // SONA 在线适应模块
pub mod sparse_inference; // 稀疏推理与量化模块
pub mod embedding;        // 对比学习嵌入模块
```

### 3.2 模块可见性分析

| 模块 | 可见性 | 用途 |
|------|--------|------|
| vital_signs | pub | 外部可访问，用于生命体征检测 |
| rvf_container | pub | 外部可访问，用于模型序列化 |
| rvf_pipeline | pub | 外部可访问，用于渐进式模型加载 |
| graph_transformer | pub | 外部可访问，用于姿态估计推理 |
| trainer | pub | 外部可访问，用于模型训练 |
| dataset | pub | 外部可访问，用于数据集处理 |
| sona | pub | 外部可访问，用于在线适应 |
| sparse_inference | pub | 外部可访问，用于边缘部署优化 |
| embedding | pub | 外部可访问，用于对比学习 |

**注意**：所有模块均为 `pub`，意味着这是一个完全开放的库，所有功能都对外可用。

### 3.3 模块间依赖关系

```
lib.rs (导出)
    ├── vital_signs          (独立模块)
    ├── rvf_container        (独立模块)
    ├── rvf_pipeline         (依赖 rvf_container)
    ├── graph_transformer    (独立模块，被 embedding 依赖)
    ├── trainer              (依赖 graph_transformer, dataset, embedding)
    ├── dataset              (独立模块)
    ├── sona                 (独立模块，被 embedding 依赖)
    ├── sparse_inference     (独立模块，被 embedding 依赖)
    └── embedding            (依赖 graph_transformer, sona, sparse_inference)
```

## 4. 关键代码路径与文件引用

### 4.1 外部调用入口

```rust
// 其他 crate 或 main.rs 中使用方式

use wifi_densepose_sensing_server::vital_signs::{VitalSignDetector, VitalSigns};
use wifi_densepose_sensing_server::graph_transformer::{CsiToPoseTransformer, TransformerConfig};
use wifi_densepose_sensing_server::embedding::{EmbeddingExtractor, EmbeddingConfig};
use wifi_densepose_sensing_server::trainer::{Trainer, TrainingConfig};
use wifi_densepose_sensing_server::dataset::{Dataset, DatasetConfig};
use wifi_densepose_sensing_server::sona::{SonaAdapter, SonaConfig};
use wifi_densepose_sensing_server::sparse_inference::{SparseModel, SparseConfig};
use wifi_densepose_sensing_server::rvf_container::{RvfReader, RvfBuilder};
use wifi_densepose_sensing_server::rvf_pipeline::ProgressiveLoader;
```

### 4.2 main.rs 中的使用

```rust
// main.rs 中的导入（来自 lib.rs 的导出）
use wifi_densepose_sensing_server::{graph_transformer, trainer, dataset, embedding};

// 具体使用场景
use graph_transformer::{CsiToPoseTransformer, TransformerConfig};
use trainer::{Trainer, TrainingConfig};
use dataset::{Dataset, DatasetConfig};
use embedding::{EmbeddingExtractor, EmbeddingConfig, CsiAugmenter};
```

### 4.3 模块文件映射

| 模块声明 | 对应文件路径 |
|----------|-------------|
| `pub mod vital_signs` | `src/vital_signs.rs` |
| `pub mod rvf_container` | `src/rvf_container.rs` |
| `pub mod rvf_pipeline` | `src/rvf_pipeline.rs` |
| `pub mod graph_transformer` | `src/graph_transformer.rs` |
| `pub mod trainer` | `src/trainer.rs` |
| `pub mod dataset` | `src/dataset.rs` |
| `pub mod sona` | `src/sona.rs` |
| `pub mod sparse_inference` | `src/sparse_inference.rs` |
| `pub mod embedding` | `src/embedding.rs` |

## 5. 依赖与外部交互

### 5.1 内部模块交互

```rust
// embedding.rs 中的依赖（通过 lib.rs 导出）
use crate::graph_transformer::{CsiToPoseTransformer, TransformerConfig, Linear};
use crate::sona::{LoraAdapter, EnvironmentDetector, DriftInfo};
use crate::sparse_inference::Quantizer;

// trainer.rs 中的依赖
use crate::graph_transformer::CsiToPoseTransformer;
use crate::dataset::Dataset;
use crate::embedding::ProjectionHead;

// rvf_pipeline.rs 中的依赖
use crate::rvf_container::{RvfReader, RvfContainerInfo};
```

### 5.2 外部 Crate 依赖

`lib.rs` 本身不直接声明外部依赖，但各子模块的依赖通过 `Cargo.toml` 统一管理：

```toml
[dependencies]
# 序列化
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# 异步运行时
tokio = { version = "1", features = ["full"] }

# Web 框架（main.rs 使用）
axum = "0.7"
tower-http = "0.5"

# 命令行解析
clap = { version = "4", features = ["derive"] }

# 日志
tracing = "0.1"

# 时间处理
chrono = { version = "0.4", features = ["serde"] }

# 信号处理（外部 crate）
wifi-densepose-signal = { path = "../wifi-densepose-signal" }
wifi-densepose-wifiscan = { path = "../wifi-densepose-wifiscan" }
ruvector-mincut = { path = "../ruvector-mincut" }
```

### 5.3 跨 Crate 依赖

```
wifi-densepose-sensing-server
├── wifi-densepose-signal      (信号处理算法)
│   ├── ruvsense::field_model  (场模型)
│   ├── ruvsense::multistatic  (多静态融合)
│   └── ruvsense::pose_tracker (姿态追踪)
├── wifi-densepose-wifiscan    (WiFi 扫描)
│   ├── BssidRegistry          (BSSID 注册表)
│   └── WindowsWifiPipeline    (Windows WiFi 流水线)
└── ruvector-mincut            (图割算法)
    └── DynamicMinCut          (动态最小割)
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 模块膨胀 | 中 | 所有模块均为 pub，可能导致 API 面过大 |
| 文档不完整 | 中 | 模块级别文档较简略，缺少使用示例 |
| 循环依赖风险 | 低 | 当前无循环依赖，但未来扩展需注意 |
| 版本兼容性 | 低 | pub 模块的变更可能影响外部使用者 |

### 6.2 边界条件

```rust
// 1. 模块加载边界
// 如果某个模块文件缺失，编译错误：
// error: cannot determine resolution for the module

// 2. 可见性边界
// lib.rs 中声明为 pub 的模块，crate 外部完全可见
// 内部模块（如 main.rs 中的子模块）无法通过 lib.rs 访问

// 3. 重导出边界
// 当前没有使用 pub use 重导出子模块的特定项
// 使用者需要深入模块路径访问具体类型
```

### 6.3 改进建议

#### 短期（高优先级）

1. **精细化可见性控制**：
   ```rust
   // 当前：全部公开
   pub mod vital_signs;
   pub mod rvf_container;
   // ...
   
   // 改进：区分公共 API 和内部实现
   pub mod vital_signs;       // 稳定公共 API
   pub mod graph_transformer; // 稳定公共 API
   pub mod embedding;         // 稳定公共 API
   
   // 内部模块（如果不需要外部访问）
   pub(crate) mod rvf_pipeline;  // 仅 crate 内可见
   ```

2. **重导出常用类型**：
   ```rust
   // 在 lib.rs 中重导出常用类型，简化使用
   pub use vital_signs::{VitalSignDetector, VitalSigns};
   pub use graph_transformer::{CsiToPoseTransformer, TransformerConfig, PoseOutput};
   pub use embedding::{EmbeddingExtractor, EmbeddingConfig, ProjectionHead};
   
   // 使用者可以这样写：
   // use wifi_densepose_sensing_server::{VitalSignDetector, CsiToPoseTransformer};
   ```

3. **完善文档**：
   ```rust
   //! WiFi-DensePose Sensing Server library.
   //!
   //! This crate provides real-time human pose estimation and vital sign detection
   //! using WiFi Channel State Information (CSI).
   //!
   //! # Quick Start
   //!
   //! ```rust
   //! use wifi_densepose_sensing_server::{CsiToPoseTransformer, TransformerConfig};
   //! 
   //! let config = TransformerConfig::default();
   //! let model = CsiToPoseTransformer::new(config);
   //! let pose = model.forward(&csi_data);
   //! ```
   //!
   //! # Modules
   //!
   //! - [`vital_signs`]: Breathing and heart rate detection
   //! - [`graph_transformer`]: Neural network for pose estimation
   //! - [`embedding`]: Contrastive learning for environment adaptation
   //! - ...
   ```

#### 中期（中优先级）

4. **特性门控（Feature Gates）**：
   ```toml
   # Cargo.toml
   [features]
   default = ["vital-signs", "pose-estimation"]
   vital-signs = []
   pose-estimation = ["graph-transformer"]
   training = ["trainer", "dataset"]
   edge-deployment = ["sparse_inference"]
   ```
   
   ```rust
   // lib.rs
   #[cfg(feature = "vital-signs")]
   pub mod vital_signs;
   
   #[cfg(feature = "pose-estimation")]
   pub mod graph_transformer;
   
   #[cfg(feature = "training")]
   pub mod trainer;
   pub mod dataset;
   ```

5. **预lude 模块**：
   ```rust
   // prelude.rs
   pub use crate::vital_signs::{VitalSignDetector, VitalSigns};
   pub use crate::graph_transformer::{CsiToPoseTransformer, TransformerConfig};
   pub use crate::embedding::{EmbeddingExtractor, EmbeddingConfig};
   
   // lib.rs
   pub mod prelude;
   
   // 使用者
   use wifi_densepose_sensing_server::prelude::*;
   ```

6. **版本兼容性标记**：
   ```rust
   // 标记 API 稳定性
   #[stable(feature = "vital_signs", since = "1.0.0")]
   pub mod vital_signs;
   
   #[unstable(feature = "experimental_embedding", issue = "123")]
   pub mod embedding;
   ```

#### 长期（低优先级）

7. **工作区重构**：
   - 如果模块继续增长，考虑拆分为子 crate：
     - `wifi-densepose-core`：核心类型和 trait
     - `wifi-densepose-inference`：推理引擎
     - `wifi-densepose-training`：训练框架

8. **C FFI 接口**：
   ```rust
   // 为其他语言提供 C 接口
   #[no_mangle]
   pub extern "C" fn wdp_create_transformer(config: *const c_char) -> *mut c_void;
   ```

9. **WASM 支持**：
   ```rust
   // 条件编译 WASM 模块
   #[cfg(target_arch = "wasm32")]
   pub mod wasm_bindings;
   ```

### 6.4 测试覆盖分析

`lib.rs` 作为入口文件，本身不包含可测试代码，但应确保：

```rust
// 建议添加的集成测试结构

// tests/integration_test.rs
use wifi_densepose_sensing_server::*;

#[test]
fn test_all_modules_loadable() {
    // 验证所有模块可以正常加载
    let _ = vital_signs::VitalSignDetector::new(20.0);
    let _ = graph_transformer::CsiToPoseTransformer::new(
        graph_transformer::TransformerConfig::default()
    );
}

#[test]
fn test_public_api_compiles() {
    // 验证公共 API 的编译时兼容性
    fn check_vital_signs() {
        use vital_signs::*;
        let _: VitalSigns = VitalSigns::default();
    }
    
    fn check_transformer() {
        use graph_transformer::*;
        let _: TransformerConfig = TransformerConfig::default();
    }
}
```

### 6.5 代码统计

```
文件: lib.rs
行数: 15
代码行: 10
注释行: 5
空行: 0

复杂度: 极低（纯模块声明）
```

虽然代码量极小，但作为 crate 的"门面"，其设计质量直接影响：
- 外部使用者的第一印象
- API 的可发现性
- 未来版本升级的兼容性

### 6.6 最佳实践对比

| 实践 | 当前状态 | 推荐改进 |
|------|----------|----------|
| 文档完整性 | 基本描述 | 添加使用示例和模块说明 |
| 可见性控制 | 全部公开 | 区分 pub/pub(crate) |
| 重导出 | 无 | 添加 prelude 或常用类型重导出 |
| 特性门控 | 无 | 添加条件编译特性 |
| 版本标记 | 无 | 添加 API 稳定性标记 |

参考优秀的 Rust 库设计（如 `tokio`、`serde`），`lib.rs` 应该：
1. 提供清晰的 crate 级别文档
2. 通过 prelude 或重导出简化常用类型的访问
3. 使用特性门控控制编译时依赖
4. 明确标记 API 的稳定性保证
