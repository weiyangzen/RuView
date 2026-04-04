# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `wifi-densepose-signal` crate 的**库入口模块**，承担以下核心职责：

1. **模块组织**：声明并导出信号处理相关的所有子模块
2. **公共接口聚合**：通过 `pub use` 将各模块的核心类型提升到库顶层
3. **错误统一**：定义跨模块的 `SignalError` 统一错误类型
4. **Prelude 模式**：提供便捷的预导入模块，简化用户代码

**架构定位**：作为信号处理层的门面（Facade），为上层应用提供统一的 CSI 信号处理 API。

## 功能点目的

### 1. 子模块声明与组织
- **目的**：将信号处理功能划分为内聚的模块单元
- **模块列表**：
  - `bvp`: 血容量脉搏（Blood Volume Pulse）处理
  - `csi_processor`: CSI 数据预处理与加工
  - `csi_ratio`: CSI 比值计算
  - `features`: 特征提取（幅度、相位、相关、多普勒、PSD）
  - `fresnel`: 菲涅尔区分析
  - `hampel`: Hampel 滤波器（异常值检测）
  - `hardware_norm`: 硬件归一化（ADR-027）
  - `motion`: 运动检测与人体存在检测
  - `phase_sanitizer`: 相位净化（解缠绕、平滑）
  - `ruvsense`: RuvSense 专有算法
  - `spectrogram`: 时频谱图生成
  - `subcarrier_selection`: 子载波选择

### 2. 公共类型重导出
- **目的**：减少用户导入路径深度，提升 API 可用性
- **策略**：将最常用的类型直接暴露在 `wifi_densepose_signal` 命名空间下

### 3. 统一错误处理
- **目的**：将各模块的特定错误类型统一到 `SignalError` 枚举
- **实现**：使用 `thiserror` 的 `#[from]` 派生实现自动转换

### 4. Prelude 模式
- **目的**：提供 `use wifi_densepose_signal::prelude::*` 一键导入常用类型
- **设计**：包含 CSI 处理、特征提取、运动检测的核心类型

## 具体技术实现

### 模块声明
```rust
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

### 类型重导出
```rust
// CSI 处理器类型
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

// 相位净化类型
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

// 类型别名简化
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

### 版本常量
```rust
pub const VERSION: &str = env!("CARGO_PKG_VERSION");
```

## 关键代码路径与文件引用

### 当前文件关键行号

| 功能 | 行号 | 说明 |
|------|------|------|
| 模块声明 | 34-45 | 12 个子模块的 `pub mod` 声明 |
| CSI 处理器导出 | 48-51 | `csi_processor` 类型重导出 |
| 特征提取导出 | 52-55 | `features` 类型重导出 |
| 运动检测导出 | 56-58 | `motion` 类型重导出 |
| 硬件归一化导出 | 59-61 | `hardware_norm` 类型重导出 |
| 相位净化导出 | 62-64 | `phase_sanitizer` 类型重导出 |
| 版本常量 | 67 | `CARGO_PKG_VERSION` 编译期注入 |
| `SignalError` 定义 | 73-98 | 统一错误枚举 |
| `Result` 类型别名 | 70 | 简化返回类型签名 |
| Prelude 模块 | 101-107 | 便捷导入集合 |

### 模块依赖图

```
lib.rs (门面)
├── csi_processor
│   └── 被 features, motion 依赖
├── features
│   └── 被 motion 依赖
├── motion
│   └── 依赖 features, csi_processor
├── phase_sanitizer
│   └── 独立模块
├── hardware_norm
│   └── 独立模块
├── spectrogram
│   └── 依赖 rustfft, ruvector-attn-mincut
├── subcarrier_selection
│   └── 依赖 ruvector-mincut
└── 其他模块 (bvp, csi_ratio, fresnel, hampel, ruvsense)
```

## 依赖与外部交互

### 内部模块依赖
- **csi_processor**: 提供基础 CSI 数据结构
- **features**: 依赖 `csi_processor::CsiData`
- **motion**: 依赖 `features::CsiFeatures`

### 外部 Crate 依赖（通过 workspace）
```toml
# 核心依赖（通过 Cargo.toml）
thiserror = "..."  # 错误处理
serde = "..."      # 序列化
chrono = "..."     # 时间戳
ndarray = "..."    # 数值数组
rustfft = "..."    # FFT 计算
num-complex = "..." # 复数运算
ruvector-mincut = "..."      # 图割算法
ruvector-attn-mincut = "..." # 注意力门控
```

### 被调用方（调用者）
- **wifi-densepose-core**: 核心 crate 可能依赖此信号处理 crate
- **上层应用**: 通过 `use wifi_densepose_signal::prelude::*` 使用

## 风险、边界与改进建议

### 已知风险

1. **错误类型不完全覆盖**
   - 风险：`FeatureExtraction` 和 `MotionDetection` 使用 `String` 而非结构化错误
   - 影响：错误处理不够类型安全，匹配困难

2. **Prelude 膨胀风险**
   - 风险：随着功能增加，prelude 可能变得过于庞大
   - 影响：命名空间污染，编译时间增加

3. **模块可见性一致性问题**
   - 风险：所有模块都是 `pub mod`，内部实现细节可能泄露
   - 建议：某些内部工具模块可考虑 `pub(crate)`

### 边界条件

| 边界条件 | 处理方式 | 说明 |
|----------|----------|------|
| 版本获取 | `env!("CARGO_PKG_VERSION")` | 编译期宏，不会失败 |
| 错误转换 | `#[from]` 派生 | 自动实现 `From` trait |
| 空 preludes | 当前无 | prelude 中所有类型都有效 |

### 改进建议

1. **结构化错误类型**
   ```rust
   // 建议将 String 错误改为结构化
   pub enum FeatureExtractionError {
       InvalidInput { reason: String },
       ComputationFailed { step: &'static str },
       // ...
   }
   ```

2. **分层 Prelude**
   ```rust
   // 建议按功能分层
   pub mod prelude {
       pub mod csi { /* CSI 相关 */ }
       pub mod features { /* 特征相关 */ }
       pub mod motion { /* 运动检测相关 */ }
   }
   ```

3. **模块可见性审查**
   - 审查 `bvp`, `csi_ratio`, `fresnel` 等模块是否必须 `pub`
   - 考虑将某些模块降级为 `pub(crate)`

4. **文档示例增强**
   - 当前文档示例是 `no_run`，建议添加可运行的完整示例
   - 添加更多使用模式的代码片段

5. **特性门控（Feature Gates）**
   - 考虑为重型依赖（如 `ndarray-linalg`）添加可选特性
   - 允许用户按需编译

### 版本兼容性

- **当前版本策略**：使用 `env!("CARGO_PKG_VERSION")` 暴露版本
- **建议**：遵循语义化版本控制（SemVer）
- **注意**：公共 API 变更需同步更新文档示例
