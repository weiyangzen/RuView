# mod.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`mod.rs` 是 WiFi-DensePose MAT 系统中 **detection 模块的入口文件**，位于 `wifi-densepose-mat` crate 的 `src/detection/` 目录下。作为 Rust 模块系统的标准组织方式，该文件负责声明子模块并统一导出公共接口。

### 1.2 核心职责
- **模块组织**：声明 detection 模块下的所有子模块
- **接口统一**：选择性导出子模块的公共类型，提供统一的模块访问接口
- **功能聚合**：将呼吸检测、心跳检测、运动分类、集成分类和检测流水线等功能聚合为一个逻辑单元
- **条件编译**：通过 feature flag 控制可选功能（ruvector 压缩）的导出

### 1.3 业务场景
在灾难救援系统中，detection 模块是**生命体征检测的核心计算层**，负责：
1. 从原始 CSI 数据中提取可解释的生理信号
2. 融合多源信号提高检测可靠性
3. 提供实时、低延迟的检测结果

该模块被上层 `DisasterResponse` 协调器调用，是数据流从硬件到决策的关键转换层。

---

## 2. 功能点目的

### 2.1 子模块声明

```rust
mod breathing;   // 呼吸模式检测
mod ensemble;    // 多信号集成分类
mod heartbeat;   // 心跳信号检测
mod movement;    // 运动类型分类
mod pipeline;    // 检测流水线编排
```

**设计意图**：
- 每个子模块负责单一职责，符合单一职责原则 (SRP)
- 模块间通过公共接口交互，内部实现隔离
- 便于独立测试和并行开发

### 2.2 公共接口导出

```rust
// 基础检测器
pub use breathing::{BreathingDetector, BreathingDetectorConfig};
pub use heartbeat::{HeartbeatDetector, HeartbeatDetectorConfig};
pub use movement::{MovementClassifier, MovementClassifierConfig};

// 集成分类
pub use ensemble::{EnsembleClassifier, EnsembleConfig, EnsembleResult, SignalConfidences};

// 流水线
pub use pipeline::{DetectionPipeline, DetectionConfig, VitalSignsDetector, CsiDataBuffer};

// 条件导出（ruvector feature）
#[cfg(feature = "ruvector")]
pub use breathing::CompressedBreathingBuffer;
#[cfg(feature = "ruvector")]
pub use heartbeat::CompressedHeartbeatSpectrogram;
```

**设计意图**：
- 隐藏内部实现细节（如具体的滤波算法、频谱计算等）
- 提供一致的命名规范（*Detector/*Classifier/*Config）
- 通过条件编译控制高级功能的可见性

---

## 3. 具体技术实现

### 3.1 模块结构

```
detection/
├── mod.rs          # 本文件：模块入口和接口导出
├── breathing.rs    # 呼吸检测实现
├── heartbeat.rs    # 心跳检测实现
├── movement.rs     # 运动分类实现
├── ensemble.rs     # 集成分类实现
└── pipeline.rs     # 流水线编排实现
```

### 3.2 条件编译机制

```rust
#[cfg(feature = "ruvector")]
pub use breathing::CompressedBreathingBuffer;
#[cfg(feature = "ruvector")]
pub use heartbeat::CompressedHeartbeatSpectrogram;
```

**技术细节**：
- `ruvector` feature 控制内存优化功能的编译
- 当启用该 feature 时，导出压缩缓冲区类型
- 当禁用时，这些类型不可见，减少编译依赖和代码体积

**使用方式**：
```toml
# Cargo.toml
[features]
default = []
ruvector = ["ruvector_temporal_tensor"]
```

### 3.3 类型导出矩阵

| 导出类型 | 来源模块 | 用途 | 条件 |
|---------|---------|------|------|
| BreathingDetector | breathing | 呼吸检测器 | 无条件 |
| BreathingDetectorConfig | breathing | 呼吸检测配置 | 无条件 |
| CompressedBreathingBuffer | breathing | 压缩呼吸缓冲区 | ruvector feature |
| HeartbeatDetector | heartbeat | 心跳检测器 | 无条件 |
| HeartbeatDetectorConfig | heartbeat | 心跳检测配置 | 无条件 |
| CompressedHeartbeatSpectrogram | heartbeat | 压缩心跳频谱 | ruvector feature |
| MovementClassifier | movement | 运动分类器 | 无条件 |
| MovementClassifierConfig | movement | 运动分类配置 | 无条件 |
| EnsembleClassifier | ensemble | 集成分类器 | 无条件 |
| EnsembleConfig | ensemble | 集成配置 | 无条件 |
| EnsembleResult | ensemble | 集成结果 | 无条件 |
| SignalConfidences | ensemble | 信号置信度 | 无条件 |
| DetectionPipeline | pipeline | 检测流水线 | 无条件 |
| DetectionConfig | pipeline | 流水线配置 | 无条件 |
| VitalSignsDetector | pipeline | 检测器 trait | 无条件 |
| CsiDataBuffer | pipeline | CSI 数据缓冲区 | 无条件 |

---

## 4. 关键代码路径与文件引用

### 4.1 导入链

```
使用者代码
    │
    ▼
detection::BreathingDetector 等
    │
    ▼
mod.rs (本文件) - 重新导出
    │
    ├── breathing.rs - BreathingDetector, BreathingDetectorConfig
    ├── heartbeat.rs - HeartbeatDetector, HeartbeatDetectorConfig
    ├── movement.rs - MovementClassifier, MovementClassifierConfig
    ├── ensemble.rs - EnsembleClassifier, EnsembleConfig, EnsembleResult
    └── pipeline.rs - DetectionPipeline, DetectionConfig, VitalSignsDetector
```

### 4.2 主要调用方

| 调用方 | 路径 | 使用方式 |
|-------|------|---------|
| lib.rs | lib.rs:104 | `pub use detection::{...}` 再次导出 |
| DisasterResponse | lib.rs:295 | `detection_pipeline: DetectionPipeline` |

### 4.3 模块文档

```rust
//! Detection module for vital signs detection from CSI data.
//!
//! This module provides detectors for:
//! - Breathing patterns
//! - Heartbeat signatures
//! - Movement classification
//! - Ensemble classification combining all signals
```

**文档规范**：
- 使用 `//!` 模块级文档注释
- 清晰列出模块提供的核心功能
- 便于生成 rustdoc 文档

---

## 5. 依赖与外部交互

### 5.1 内部依赖

本模块作为聚合层，不直接依赖其他模块，但所有子模块都依赖：

| 依赖模块 | 路径 | 用途 |
|---------|------|------|
| domain | domain/mod.rs | 核心领域类型（VitalSignsReading, BreathingPattern 等）|

### 5.2 子模块间依赖

```
pipeline.rs
    ├── breathing.rs (BreathingDetector)
    ├── heartbeat.rs (HeartbeatDetector)
    └── movement.rs (MovementClassifier)

ensemble.rs
    └── domain (VitalSignsReading)

breathing.rs
    └── domain (BreathingPattern, BreathingType)

heartbeat.rs
    └── domain (HeartbeatSignature, SignalStrength)

movement.rs
    └── domain (MovementProfile, MovementType)
```

### 5.3 外部 crate 依赖

本文件无直接外部依赖，但子模块依赖：
- `rustfft`: FFT 计算（breathing, heartbeat）
- `ruvector_temporal_tensor`: 时序压缩（条件编译）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：模块导出与实现不同步
**问题**：当子模块添加新公共类型时，如果忘记在 mod.rs 中导出，使用者无法访问。

**当前状态**：
- 目前导出的类型完整覆盖了主要使用场景
- 但缺乏自动化检查机制

**建议改进**：
```rust
// 在 lib.rs 或测试中添加导出完整性检查
#[cfg(test)]
mod export_tests {
    // 确保所有公共类型都能通过 detection:: 路径访问
    use crate::detection::BreathingDetector;
    use crate::detection::HeartbeatDetector;
    // ... 所有导出类型
}
```

#### 风险 2：条件编译导致 API 不一致
**问题**：`ruvector` feature 控制下的类型在不同编译配置下可用性不同，可能导致使用者代码编译失败。

**当前缓解**：
- 文档中说明 feature 要求
- 使用者需要显式启用 feature

**建议改进**：
```rust
// 提供更清晰的 feature 文档
#[cfg(feature = "ruvector")]
#[doc = "Requires `ruvector` feature to be enabled."]
pub use breathing::CompressedBreathingBuffer;
```

### 6.2 边界条件

本文件作为模块入口，本身无运行时边界条件，但需注意：

| 场景 | 影响 |
|------|------|
| 未启用 ruvector 但使用 CompressedBreathingBuffer | 编译错误 |
| 子模块重构导致类型名称变化 | 需要同步更新 mod.rs 导出 |
| 循环模块依赖 | Rust 编译器会阻止，但设计时应避免 |

### 6.3 改进建议

#### 建议 1：添加模块级预导入 (prelude)
```rust
pub mod prelude {
    pub use super::{
        BreathingDetector, BreathingDetectorConfig,
        HeartbeatDetector, HeartbeatDetectorConfig,
        MovementClassifier, MovementClassifierConfig,
        EnsembleClassifier, EnsembleConfig,
        DetectionPipeline, DetectionConfig,
    };
    #[cfg(feature = "ruvector")]
    pub use super::{
        CompressedBreathingBuffer,
        CompressedHeartbeatSpectrogram,
    };
}
```

**好处**：
- 使用者可以通过 `use detection::prelude::*;` 一次性导入常用类型
- 符合 Rust 生态惯例

#### 建议 2：添加模块功能概述文档
```rust
//! ## Architecture
//!
//! ```text
//! CSI Data
//!     │
//!     ├──► BreathingDetector ──┐
//!     │                         │
//!     ├──► HeartbeatDetector ──┼──► EnsembleClassifier ──► TriageStatus
//!     │                         │
//!     └──► MovementClassifier ─┘
//! ```
```

#### 建议 3：版本兼容性标记
```rust
// 标记 API 稳定性
#[stable(feature = "detection_api", since = "1.0.0")]
pub use breathing::BreathingDetector;

#[unstable(feature = "compression", issue = "123")]
#[cfg(feature = "ruvector")]
pub use breathing::CompressedBreathingBuffer;
```

### 6.4 测试策略

由于本文件主要是接口导出，测试应关注：

```rust
#[cfg(test)]
mod tests {
    // 测试所有导出类型可访问
    #[test]
    fn test_all_exports_accessible() {
        let _: Option<BreathingDetector> = None;
        let _: Option<HeartbeatDetector> = None;
        let _: Option<MovementClassifier> = None;
        let _: Option<EnsembleClassifier> = None;
        let _: Option<DetectionPipeline> = None;
    }

    // 测试 feature gate 正确性
    #[cfg(feature = "ruvector")]
    #[test]
    fn test_ruvector_exports() {
        // CompressedBreathingBuffer 和 CompressedHeartbeatSpectrogram 可访问
    }
}
```

---

## 7. 总结

`detection/mod.rs` 是一个典型的 Rust 模块组织文件，虽然代码量小（仅23行），但在系统架构中扮演重要角色：

1. **接口契约**：定义了 detection 模块对外提供的全部功能
2. **模块边界**：明确了子模块的组织结构和依赖关系
3. **功能开关**：通过条件编译控制高级功能的可用性

该文件的设计简洁清晰，符合 Rust 社区的最佳实践。主要改进空间在于添加自动化导出完整性检查和 prelude 模块，以提升开发者体验。
