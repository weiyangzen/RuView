# mod.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位与上下文

`mod.rs` 是 `wifi-densepose-ruvector` crate 中 `signal` 模块的入口文件，定义了CSI（信道状态信息）信号处理模块的公共接口。该模块实现了 **ADR-017** 架构中信号处理相关的4个集成点，是RuVector v2.0.4与WiFi-DensePose系统集成的核心枢纽。

**在系统架构中的位置：**
```
wifi-densepose-ruvector
├── signal/          <-- 本模块 (CSI信号处理)
│   ├── mod.rs       <-- 模块入口（当前文件）
│   ├── subcarrier.rs
│   ├── spectrogram.rs
│   ├── bvp.rs
│   └── fresnel.rs
├── mat/             <-- 灾难检测模块
└── viewpoint/       <-- 视角处理模块
```

### 1.2 核心职责

1. **模块组织**：声明并组织4个信号处理子模块
2. **接口统一**：统一导出所有公共API，提供一致的使用界面
3. **文档集成**：提供模块级文档，说明ADR-017集成映射
4. **版本声明**：明确依赖的RuVector版本（v2.0.4）

### 1.3 解决的问题

- **API分散**：将4个不同算法的API集中到一个入口
- **依赖抽象**：调用方只需依赖`signal`模块，无需直接依赖底层ruvector crate
- **文档发现**：通过模块文档帮助开发者找到正确的集成点

---

## 2. 功能点目的

### 2.1 模块结构

| 子模块 | ruvector依赖 | 功能描述 | ADR-017集成点 |
|--------|-------------|----------|---------------|
| `subcarrier` | ruvector-mincut | 图最小割子载波分区 | #1 |
| `spectrogram` | ruvector-attn-mincut | 注意力门控频谱图 | #2 |
| `bvp` | ruvector-attention | 注意力加权BVP聚合 | #3 |
| `fresnel` | ruvector-solver | Fresnel几何估计 | #4 |

### 2.2 导出符号

```rust
// 从子模块重新导出
pub use bvp::attention_weighted_bvp;
pub use fresnel::solve_fresnel_geometry;
pub use spectrogram::gate_spectrogram;
pub use subcarrier::mincut_subcarrier_partition;
pub use subcarrier::subcarrier_importance_weights;
```

**导出策略：**
- 每个子模块导出1-2个核心函数
- 函数命名遵循`动词_名词`或`动词_名词_名词`模式
- 保持与ADR-017文档中的命名一致

---

## 3. 具体技术实现

### 3.1 模块声明

```rust
pub mod bvp;
pub mod fresnel;
pub mod spectrogram;
pub mod subcarrier;
```

**设计决策：**
- 所有子模块均为`pub`，允许调用者直接访问子模块
- 同时提供扁平化的重新导出，方便使用

### 3.2 文档注释

模块文档包含以下关键信息：

1. **版本信息**：RuVector v2.0.4
2. **集成点映射**：4个集成点的功能概述
3. **算法说明**：每个集成点的核心技术

```rust
//! CSI signal processing using RuVector v2.0.4.
//!
//! This module provides four integration points that augment the WiFi-DensePose
//! signal pipeline with ruvector algorithms:
//!
//! - [`subcarrier`]: Graph min-cut partitioning of subcarriers into sensitive /
//!   insensitive groups.
//! - [`spectrogram`]: Attention-guided min-cut gating that suppresses noise
//!   frames and amplifies body-motion periods.
//! - [`bvp`]: Scaled dot-product attention over subcarrier STFT rows for
//!   weighted BVP aggregation.
//! - [`fresnel`]: Sparse regularized least-squares Fresnel geometry estimation
//!   from multi-subcarrier observations.
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前文件

**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/mod.rs`

**关键行号：**
- 行 1-13: 模块文档注释
- 行 15-18: 子模块声明
- 行 20-24: 公共符号重新导出

### 4.2 子模块文件

| 子模块 | 文件路径 | 行数 | 核心类型 |
|--------|----------|------|----------|
| bvp | `src/signal/bvp.rs` | 95 | `attention_weighted_bvp` |
| fresnel | `src/signal/fresnel.rs` | 92 | `solve_fresnel_geometry` |
| spectrogram | `src/signal/spectrogram.rs` | 64 | `gate_spectrogram` |
| subcarrier | `src/signal/subcarrier.rs` | 235 | `mincut_subcarrier_partition`, `subcarrier_importance_weights` |

### 4.3 调用方文件

**通过signal模块调用的文件：**

| 文件 | 用途 |
|------|------|
| `wifi-densepose-ruvector/src/lib.rs` | 重新导出signal模块 |
| `wifi-densepose-signal/src/*.rs` | 可能使用ruvector集成 |

**使用示例**（来自README）：
```rust
use wifi_densepose_ruvector::signal::{
    mincut_subcarrier_partition,
    gate_spectrogram,
    attention_weighted_bvp,
    solve_fresnel_geometry,
};
```

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
signal/mod.rs
├── bvp.rs
│   └── ruvector-attention
├── fresnel.rs
│   └── ruvector-solver
├── spectrogram.rs
│   └── ruvector-attn-mincut
└── subcarrier.rs
    └── ruvector-mincut
```

### 5.2 与mat模块的关系

```
wifi-densepose-ruvector
├── signal/          <-- 本模块（信号处理）
└── mat/             <-- 灾难检测
    ├── breathing.rs
    ├── heartbeat.rs
    └── triangulation.rs
```

`signal`和`mat`是平行关系，分别实现ADR-017的不同集成点：
- `signal`: 集成点 #1-4（信号处理）
- `mat`: 集成点 #5-7（灾难检测）

### 5.3 与viewpoint模块的关系

`viewpoint`模块也使用ruvector crate，但专注于视角估计而非信号处理。

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| API膨胀 | 低 | 未来可能添加更多集成点 | 保持子模块结构清晰 |
| 版本不一致 | 中 | 子模块可能依赖不同ruvector版本 | 统一使用workspace依赖 |
| 文档过时 | 中 | ADR-017变更时文档未更新 | 代码审查时检查 |

### 6.2 边界条件

本文件作为模块入口，本身没有运行时边界条件。边界处理由各个子模块负责。

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加特性门控**
```rust
// 考虑为不同集成点添加feature flags
#[cfg(feature = "signal-bvp")]
pub mod bvp;
```

2. **增加使用示例**
```rust
//! # Example
//! ```
//! use wifi_densepose_ruvector::signal::mincut_subcarrier_partition;
//! 
//! let sensitivity = vec![0.9, 0.1, 0.8, 0.2];
//! let (sensitive, insensitive) = mincut_subcarrier_partition(&sensitivity);
//! ```
```

#### 6.3.2 中期改进

1. **统一错误类型**
   - 当前各子模块使用不同的错误处理方式
   - 考虑定义统一的`SignalError`枚举

2. **添加配置结构体**
   - 提供统一的`SignalConfig`结构体
   - 包含各算法的默认参数

#### 6.3.3 长期改进

1. **管道宏**
   - 提供声明式宏，简化多阶段信号处理流程
```rust
signal_pipeline! {
    csi_data ->
    subcarrier_partition ->
    spectrogram_gate ->
    bvp_aggregate
}
```

2. **异步支持**
   - 考虑添加异步API以支持流式处理

---

## 7. 相关ADR与文档

### 7.1 ADR-017集成映射

完整ADR-017集成映射表（来自`src/lib.rs`）：

| 文件 | ruvector crate | Purpose | 集成点 |
|------|----------------|---------|--------|
| `signal/subcarrier` | ruvector-mincut | Graph min-cut subcarrier partitioning | #1 |
| `signal/spectrogram` | ruvector-attn-mincut | Attention-gated spectrogram denoising | #2 |
| `signal/bvp` | ruvector-attention | Attention-weighted BVP aggregation | #3 |
| `signal/fresnel` | ruvector-solver | Fresnel geometry estimation | #4 |
| `mat/triangulation` | ruvector-solver | TDoA survivor localisation | #5 |
| `mat/breathing` | ruvector-temporal-tensor | Tiered compressed breathing buffer | #6 |
| `mat/heartbeat` | ruvector-temporal-tensor | Tiered compressed heartbeat spectrogram | #7 |

### 7.2 相关文件

- `src/lib.rs`: crate入口，ADR-017完整映射
- `Cargo.toml`: 依赖声明
- `README.md`: 使用说明

---

## 8. 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.3.0 | 当前 | 初始实现，4个信号处理集成点 |
