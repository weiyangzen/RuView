# lib.rs 研究文档

## 场景与职责

本文件是 `wifi-densepose-signal` crate 的库入口点，定义了整个信号处理库的公共 API 和模块结构。该 crate 是 WiFi-DensePose Rust 移植项目的核心组件，负责 WiFi CSI (Channel State Information) 信号的预处理、特征提取和运动检测。

**核心职责：**
- 模块组织和公共接口暴露
- 统一错误类型定义 (`SignalError`)
- 便捷导入的 Prelude 模块
- 库版本管理

## 功能点目的

### 1. 模块组织 (Module Organization)
将信号处理功能划分为 12 个独立模块，每个模块负责特定的信号处理任务：
- `bvp`: 血容量脉搏信号处理
- `csi_processor`: CSI 数据预处理和主处理流程
- `csi_ratio`: CSI 比率计算
- `features`: 特征提取（幅度、相位、相关、多普勒、PSD）
- `fresnel`: 菲涅尔区分析
- `hampel`: Hampel 滤波器（异常值检测）
- `hardware_norm`: 跨硬件归一化
- `motion`: 运动检测和人体存在检测
- `phase_sanitizer`: 相位清洗（解缠绕、平滑、滤波）
- `ruvsense`: RuVSense 特定处理
- `spectrogram`: 时频谱图生成
- `subcarrier_selection`: 子载波选择

### 2. 公共类型重导出 (Public Re-exports)
为常用类型提供便捷的导入路径，避免用户需要深入了解模块结构。

### 3. 统一错误处理 (Unified Error Handling)
定义 `SignalError` 枚举，统一封装各模块的错误类型，便于上层应用处理。

### 4. Prelude 模块
提供 `prelude` 子模块，包含最常用的类型导入，简化用户代码。

## 具体技术实现

### 模块声明与结构

```rust
// 模块声明（公开）
pub mod bvp;
pub mod csi_processor;
pub mod csi_ratio;
pub mod features;
pub mod fresnel;
pub mod hampel;
pub mod hardware_norm;
pub mod motion;
pub mod phase_sanitizer;
pub mod ruvsense;
pub mod spectrogram;
pub mod subcarrier_selection;
```

### 核心类型重导出

```rust
// CSI 处理类型
pub use csi_processor::{
    CsiData, CsiDataBuilder, CsiPreprocessor, CsiProcessor, CsiProcessorConfig,
    CsiProcessorConfigBuilder, CsiProcessorError,
};

// 特征提取类型
pub use features::{
    AmplitudeFeatures, CsiFeatures, CorrelationFeatures, DopplerFeatures, FeatureExtractor,
    FeatureExtractorConfig, PhaseFeatures, PowerSpectralDensity,
};

// 运动检测类型
pub use motion::{
    HumanDetectionResult, MotionAnalysis, MotionDetector, MotionDetectorConfig, MotionScore,
};

// 硬件归一化类型
pub use hardware_norm::{
    AmplitudeStats, CanonicalCsiFrame, HardwareNormError, HardwareNormalizer, HardwareType,
};

// 相位清洗类型
pub use phase_sanitizer::{
    PhaseSanitizationError, PhaseSanitizer, PhaseSanitizerConfig, UnwrappingMethod,
};
```

### 统一错误类型

```rust
#[derive(Debug, thiserror::Error)]
pub enum SignalError {
    #[error("CSI processing error: {0}")]
    CsiProcessing(#[from] CsiProcessorError),

    #[error("Phase sanitization error: {0}")]
    PhaseSanitization(#[from] PhaseSanitizationError),

    #[error("Feature extraction error: {0}")]
    FeatureExtraction(String),

    #[error("Motion detection error: {0}")]
    MotionDetection(String),

    #[error("Invalid configuration: {0}")]
    InvalidConfig(String),

    #[error("Data validation error: {0}")]
    DataValidation(String),
}

// 便捷类型别名
pub type Result<T> = std::result::Result<T, SignalError>;
```

### Prelude 模块

```rust
pub mod prelude {
    pub use crate::csi_processor::{CsiData, CsiProcessor, CsiProcessorConfig};
    pub use crate::features::{CsiFeatures, FeatureExtractor};
    pub use crate::motion::{HumanDetectionResult, MotionDetector};
    pub use crate::phase_sanitizer::{PhaseSanitizer, PhaseSanitizerConfig};
    pub use crate::{Result, SignalError};
}
```

## 关键代码路径与文件引用

### 文件结构

| 模块 | 文件路径 | 功能描述 |
|------|----------|----------|
| bvp | `src/bvp.rs` | 血容量脉搏信号处理 |
| csi_processor | `src/csi_processor.rs` | CSI 数据预处理 |
| csi_ratio | `src/csi_ratio.rs` | CSI 比率计算 |
| features | `src/features.rs` | 特征提取 |
| fresnel | `src/fresnel.rs` | 菲涅尔区分析 |
| hampel | `src/hampel.rs` | Hampel 滤波器 |
| hardware_norm | `src/hardware_norm.rs` | 硬件归一化 |
| motion | `src/motion.rs` | 运动检测 |
| phase_sanitizer | `src/phase_sanitizer.rs` | 相位清洗 |
| ruvsense | `src/ruvsense.rs` | RuVSense 处理 |
| spectrogram | `src/spectrogram.rs` | 时频谱图 |
| subcarrier_selection | `src/subcarrier_selection.rs` | 子载波选择 |

### 依赖关系

```
lib.rs (入口)
  ├── csi_processor ──→ features
  │       │                │
  │       └────────────────┘
  │
  ├── phase_sanitizer ←── hardware_norm
  │
  ├── motion ←────────── features
  │
  ├── spectrogram
  │
  └── subcarrier_selection ←── ruvector-mincut
```

## 依赖与外部交互

### 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `thiserror` | 错误派生宏 |
| `serde` | 序列化/反序列化 |
| `serde_json` | JSON 处理 |
| `chrono` | 时间戳处理 |
| `ndarray` | N 维数组操作 |
| `ndarray-linalg` | 线性代数运算（可选） |
| `rustfft` | FFT 计算 |
| `num-complex` | 复数运算 |
| `num-traits` | 数值 trait |
| `ruvector-mincut` | 最小割算法 |
| `ruvector-attn-mincut` | 注意力门控 |
| `ruvector-attention` | 注意力机制 |
| `ruvector-solver` | 求解器 |
| `midstreamer-temporal-compare` | 时序比较 |
| `midstreamer-attractor` | 吸引子分析 |
| `wifi-densepose-core` | 核心类型 |

### Feature Flags

```toml
[features]
default = ["eigenvalue"]
eigenvalue = ["ndarray-linalg"]  # 启用基于特征值的人数统计
```

- 启用 `eigenvalue`: 使用 BLAS 加速的特征值分解
- 禁用 `eigenvalue`: 使用对角线回退算法（无 BLAS 依赖）

## 风险、边界与改进建议

### 当前限制

1. **错误类型不完全覆盖**
   - `FeatureExtraction` 和 `MotionDetection` 使用简单的 `String` 错误
   - 建议定义专门的错误类型以获得更好的类型安全

2. **Prelude 模块范围**
   - 当前 prelude 只包含最基础的类型
   - 对于高级用户可能需要导入更多类型

3. **模块间依赖复杂**
   - `motion` 依赖 `features`
   - `features` 依赖 `csi_processor`
   - 形成依赖链，可能影响编译并行性

### 改进建议

1. **错误类型完善**
   ```rust
   // 建议添加
   #[derive(Debug, thiserror::Error)]
   pub enum FeatureExtractionError { ... }
   
   #[derive(Debug, thiserror::Error)]
   pub enum MotionDetectionError { ... }
   ```

2. **扩展 Prelude**
   ```rust
   pub mod prelude {
       // 添加更多常用类型
       pub use crate::hardware_norm::{HardwareNormalizer, HardwareType};
       pub use crate::spectrogram::{compute_spectrogram, SpectrogramConfig};
       pub use crate::subcarrier_selection::{select_sensitive_subcarriers, SubcarrierSelectionConfig};
   }
   ```

3. **版本兼容性**
   - 当前使用 `env!("CARGO_PKG_VERSION")` 获取版本
   - 建议添加 API 版本兼容性检查机制

4. **文档示例完善**
   - 当前文档示例较为简单
   - 建议添加完整的端到端使用示例

5. **性能基准测试**
   - 已配置 `criterion` 基准测试框架
   - 建议添加各模块的性能基准测试
