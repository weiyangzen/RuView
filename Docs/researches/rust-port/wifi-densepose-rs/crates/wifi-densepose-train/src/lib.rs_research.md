# lib.rs 研究文档

## 场景与职责

`lib.rs` 是 `wifi-densepose-train` crate 的库入口文件，承担以下核心职责：

1. **模块组织与条件编译**：定义 crate 的模块层次结构，根据 `tch-backend` feature 条件编译 GPU 加速模块
2. **公共 API 导出**：为下游使用者提供统一、简洁的接口
3. **架构文档**：通过模块级文档注释描述训练管道的整体架构
4. **版本管理**：暴露 crate 版本信息

该 crate 是 WiFi-DensePose 项目的训练基础设施，支持从 CSI（Channel State Information）数据训练人体姿态估计模型。

## 功能点目的

### 1. 条件编译架构

```rust
// 基础模块（始终可用）
pub mod config;
pub mod dataset;
pub mod domain;
pub mod error;
pub mod eval;
pub mod geometry;
pub mod rapid_adapt;
pub mod ruview_metrics;
pub mod subcarrier;
pub mod virtual_aug;

// tch-backend 模块（需要 PyTorch 支持）
#[cfg(feature = "tch-backend")]
pub mod losses;
#[cfg(feature = "tch-backend")]
pub mod metrics;
#[cfg(feature = "tch-backend")]
pub mod model;
#[cfg(feature = "tch-backend")]
pub mod proof;
#[cfg(feature = "tch-backend")]
pub mod trainer;
```

**设计意图**：
- 允许在没有 PyTorch 的环境中进行数据预处理和配置管理
- 核心推理逻辑可以用纯 Rust 实现（如 `geometry` 模块）
- 训练功能仅在启用 `tch-backend` 时可用

### 2. 模块分类

| 类别 | 模块 | 说明 |
|------|------|------|
| **数据流** | `dataset`, `subcarrier` | 数据加载与子载波插值 |
| **模型** | `model` (tch) | WiFi-DensePose 网络架构 |
| **训练** | `trainer`, `losses`, `metrics` (tch) | 训练循环、损失函数、评估指标 |
| **领域适应** | `domain`, `virtual_aug`, `rapid_adapt`, `eval` | 跨域泛化与快速适应 |
| **几何** | `geometry` | MERIDIAN Phase 3 几何编码（纯 Rust） |
| **基础设施** | `config`, `error`, `ruview_metrics`, `proof` | 配置、错误处理、指标、证明 |

### 3. 公共 API 设计

```rust
// 核心类型重导出
pub use config::TrainingConfig;
pub use dataset::{CsiDataset, CsiSample, DataLoader, MmFiDataset, SyntheticCsiDataset, SyntheticConfig};
pub use error::{ConfigError, DatasetError, SubcarrierError, TrainError};
pub use error::TrainResult as TrainResultAlias;
pub use subcarrier::{compute_interp_weights, interpolate_subcarriers, select_subcarriers_by_variance};

// MERIDIAN (ADR-027) 重导出
pub use domain::{AdversarialSchedule, DomainClassifier, DomainFactorizer, GradientReversalLayer};
pub use eval::CrossDomainEvaluator;
pub use geometry::{FilmLayer, FourierPositionalEncoding, GeometryEncoder, MeridianGeometryConfig};
pub use rapid_adapt::{AdaptError, AdaptationLoss, AdaptationResult, RapidAdaptation};
pub use virtual_aug::VirtualDomainAugmentor;
```

## 具体技术实现

### 条件编译机制

```rust
// Note: #![forbid(unsafe_code)] 被故意省略
// 因为 tch 依赖（PyTorch Rust 绑定）内部通过 FFI 使用 unsafe 代码
// 本 crate 的所有代码都不包含 unsafe 块
#![warn(missing_docs)]
```

**关键决策**：
- 不强制 `forbid(unsafe_code)`，因为底层 PyTorch 绑定需要 unsafe
- 但保证本 crate 的所有业务代码都是 safe Rust

### Feature 标志

| Feature | 依赖 | 功能 |
|---------|------|------|
| `default` | 无 | 仅包含纯 Rust 模块 |
| `tch-backend` | `tch` | 启用 PyTorch 绑定的训练模块 |
| `cuda` | `tch-backend` | CUDA GPU 支持 |

### 架构图（文档注释中的文本图）

```text
TrainingConfig ──► Trainer ──► Model
      │               │
      │           DataLoader
      │               │
      │         CsiDataset (MmFiDataset | SyntheticCsiDataset)
      │               │
      │         subcarrier::interpolate_subcarriers
      │
      └──► losses / metrics
```

## 关键代码路径与文件引用

### 模块文件映射

| 模块 | 文件路径 | 行数（约） |
|------|----------|-----------|
| `config` | `src/config.rs` | 507 |
| `dataset` | `src/dataset.rs` | - |
| `domain` | `src/domain.rs` | - |
| `error` | `src/error.rs` | - |
| `eval` | `src/eval.rs` | - |
| `geometry` | `src/geometry.rs` | 365 |
| `rapid_adapt` | `src/rapid_adapt.rs` | - |
| `ruview_metrics` | `src/ruview_metrics.rs` | - |
| `subcarrier` | `src/subcarrier.rs` | - |
| `virtual_aug` | `src/virtual_aug.rs` | - |
| `losses` | `src/losses.rs` | 1056 |
| `metrics` | `src/metrics.rs` | - |
| `model` | `src/model.rs` | 1000+ |
| `proof` | `src/proof.rs` | - |
| `trainer` | `src/trainer.rs` | 776 |

### 二进制可执行文件

```toml
[[bin]]
name = "train"
path = "src/bin/train.rs"

[[bin]]
name = "verify-training"
path = "src/bin/verify_training.rs"
required-features = ["tch-backend"]
```

## 依赖与外部交互

### Cargo.toml 依赖分析

#### 内部依赖
| Crate | 路径 | 用途 |
|-------|------|------|
| `wifi-densepose-signal` | `../wifi-densepose-signal` | CSI 信号处理 |
| `wifi-densepose-nn` | `../wifi-densepose-nn` | 神经网络基础 |

#### 核心依赖
| Crate | 用途 |
|-------|------|
| `serde` / `serde_json` | 配置序列化 |
| `ndarray` / `ndarray-npy` | 数值计算与 NumPy 互操作 |
| `tch` (optional) | PyTorch Rust 绑定 |
| `petgraph` | 图算法（min-cut） |
| `tokio` | 异步运行时 |
| `tracing` | 结构化日志 |
| `sha2` | 证明哈希 |
| `clap` | CLI 解析 |

#### ruvector 生态
| Crate | 用途 |
|-------|------|
| `ruvector-mincut` | 子多项式 min-cut 算法 |
| `ruvector-attn-mincut` | 注意力门控 min-cut |
| `ruvector-temporal-tensor` | 时序张量压缩 |
| `ruvector-solver` | 稀疏求解器 |
| `ruvector-attention` | 注意力机制 |

### 使用示例（文档中的 Quick Start）

```rust
use wifi_densepose_train::config::TrainingConfig;
use wifi_densepose_train::dataset::{SyntheticCsiDataset, SyntheticConfig, CsiDataset};

// 构建配置
let config = TrainingConfig::default();
config.validate().expect("config is valid");

// 创建合成数据集（确定性，固定种子）
let syn_cfg = SyntheticConfig::default();
let dataset = SyntheticCsiDataset::new(200, syn_cfg);

// 加载样本
let sample = dataset.get(0).unwrap();
println!("amplitude shape: {:?}", sample.amplitude.shape());
```

## 风险、边界与改进建议

### 已知风险

1. **Feature 标志复杂性**
   - `tch-backend` feature 控制多个模块的编译
   - 风险：如果下游 crate 忘记启用 feature，会缺少关键训练功能
   - 缓解：文档中明确标注，编译时提供清晰的错误信息

2. **模块可见性**
   - 所有模块都是 `pub`，没有内部模块封装
   - 风险：API 表面过大，未来重构可能破坏兼容性
   - 建议：考虑使用 `#[doc(hidden)]` 标记内部实现细节

3. **类型别名歧义**
   ```rust
   pub use error::TrainResult as TrainResultAlias;
   ```
   - 存在两个 `TrainResult`：一个是类型别名，一个是 `trainer` 模块中的结构体
   - 可能导致混淆

### 边界条件

| 场景 | 行为 |
|------|------|
| 无 `tch-backend` 时访问训练模块 | 编译错误（模块不存在） |
| 纯 Rust 环境 | 可用：配置、数据集、子载波、几何编码 |
| GPU 可用但未启用 `cuda` | 回退到 CPU（通过 `tch` 自动处理） |

### 改进建议

1. **API 版本管理**
   - 当前仅暴露 `VERSION` 常量
   - 建议：实现语义版本检查，确保配置与代码版本兼容

2. **Feature 粒度细化**
   - 当前 `tch-backend` 控制所有训练模块
   - 建议：拆分为更细粒度的 feature（如 `training`, `inference`, `metrics`）

3. **文档完善**
   - 部分模块缺少文档注释（如 `ruview_metrics` 用途不明确）
   - 建议：为所有公共类型添加示例代码

4. **错误处理一致性**
   - `error` 模块定义了统一的错误类型
   - 建议：确保所有模块都使用这些错误类型，避免 `anyhow` 的过度使用

5. **测试组织**
   - 当前测试分散在各模块中
   - 建议：添加集成测试目录 `tests/`，验证端到端训练流程

### 与项目架构的关联

```
wifi-densepose-rs/
├── crates/
│   ├── wifi-densepose-signal/    # CSI 信号处理（底层）
│   ├── wifi-densepose-nn/        # 神经网络基础
│   └── wifi-densepose-train/     # 训练管道（本 crate，高层）
│       ├── lib.rs                # 模块组织与 API 导出
│       ├── config.rs             # 训练配置
│       ├── model.rs              # 模型架构
│       ├── losses.rs             # 损失函数
│       ├── trainer.rs            # 训练循环
│       └── geometry.rs           # 几何编码（MERIDIAN）
```

本 crate 作为训练基础设施的顶层，协调底层信号处理和神经网络模块，提供完整的训练能力。
