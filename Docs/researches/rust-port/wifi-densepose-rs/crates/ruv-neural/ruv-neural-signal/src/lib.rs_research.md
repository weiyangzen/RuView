# lib.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/lib.rs`
- **大小**: 1,553 bytes
- **所属 crate**: `ruv-neural-signal`
- **模块角色**: Crate 根模块，公共 API 暴露

---

## 1. 场景与职责

### 1.1 核心职责
`lib.rs` 作为 `ruv-neural-signal` crate 的根模块，承担以下职责：
- **模块组织**: 声明并导出所有子模块
- **公共 API 暴露**: 统一导出 crate 的公共接口
- **文档入口**: 提供 crate 级别的文档和使用指南
- **功能聚合**: 将分散的功能模块整合为统一接口

### 1.2 Crate 定位
`ruv-neural-signal` 是 rUv Neural 生态系统的信号处理层，专注于：
- 多通道神经时间序列数据处理（MEG, OPM, EEG）
- 数字滤波（IIR Butterworth）
- 频谱分析（Welch PSD, STFT）
- 伪影检测与消除
- 跨通道连接性度量

### 1.3 在系统架构中的位置
```
ruv-neural-signal crate
├── lib.rs (当前文件) - 根模块/API 入口
├── filter.rs          - 数字滤波器
├── spectral.rs        - 频谱分析
├── hilbert.rs         - Hilbert 变换
├── artifact.rs        - 伪影检测
├── connectivity.rs    - 连接性度量
└── preprocessing.rs   - 预处理管道
```

---

## 2. 功能点目的

### 2.1 模块声明
**目的**: 组织 crate 内部模块结构

```rust
pub mod artifact;
pub mod connectivity;
pub mod filter;
pub mod hilbert;
pub mod preprocessing;
pub mod spectral;
```

**设计决策**:
- 所有模块均为 `pub`，允许外部直接访问子模块
- 模块划分遵循功能边界（滤波、频谱、连接性等）

### 2.2 公共 API 重导出
**目的**: 提供扁平化的便捷导入路径

```rust
pub use artifact::{...};
pub use connectivity::{...};
pub use filter::{...};
pub use hilbert::{...};
pub use preprocessing::{...};
pub use spectral::{...};
```

**优势**:
- 用户可通过 `ruv_neural_signal::BandpassFilter` 直接访问
- 无需记忆具体子模块路径

---

## 3. 具体技术实现

### 3.1 模块结构

```
ruv-neural-signal
├── filter          - Butterworth IIR 滤波器（带通、陷波、高通、低通）
├── spectral        - 功率谱密度（Welch）、STFT、频带功率、谱熵
├── hilbert         - FFT-based Hilbert 变换，瞬时相位/幅度
├── artifact        - 眼动、肌电、心电伪影检测与消除
├── connectivity    - PLV、相干、虚部相干、幅度包络相关
└── preprocessing   - 可配置的多阶段预处理管道
```

### 3.2 公共 API 清单

#### 滤波器模块 (`filter`)
| 导出项 | 类型 | 说明 |
|--------|------|------|
| `BandpassFilter` | Struct | 带通滤波器 |
| `NotchFilter` | Struct | 陷波滤波器 |
| `HighpassFilter` | Struct | 高通滤波器 |
| `LowpassFilter` | Struct | 低通滤波器 |
| `SignalProcessor` | Trait | 统一信号处理器接口 |

#### 频谱分析模块 (`spectral`)
| 导出项 | 类型 | 说明 |
|--------|------|------|
| `compute_psd` | Function | Welch 功率谱密度 |
| `compute_stft` | Function | 短时傅里叶变换 |
| `band_power` | Function | 频带功率提取 |
| `spectral_entropy` | Function | 谱熵计算 |
| `peak_frequency` | Function | 峰值频率检测 |

#### Hilbert 变换模块 (`hilbert`)
| 导出项 | 类型 | 说明 |
|--------|------|------|
| `hilbert_transform` | Function | Hilbert 变换 |
| `instantaneous_amplitude` | Function | 瞬时幅度（包络）|
| `instantaneous_phase` | Function | 瞬时相位 |

#### 伪影模块 (`artifact`)
| 导出项 | 类型 | 说明 |
|--------|------|------|
| `detect_eye_blinks` | Function | 眼动伪影检测 |
| `detect_muscle_artifact` | Function | 肌电伪影检测 |
| `detect_cardiac` | Function | 心电伪影检测 |
| `reject_artifacts` | Function | 伪影消除（插值）|

#### 连接性模块 (`connectivity`)
| 导出项 | 类型 | 说明 |
|--------|------|------|
| `phase_locking_value` | Function | 相位锁定值 |
| `coherence` | Function | 幅度平方相干 |
| `imaginary_coherence` | Function | 虚部相干 |
| `amplitude_envelope_correlation` | Function | 幅度包络相关 |
| `compute_all_pairs` | Function | 全连接矩阵计算 |
| `ConnectivityMetric` | Enum | 连接性度量类型 |

#### 预处理模块 (`preprocessing`)
| 导出项 | 类型 | 说明 |
|--------|------|------|
| `PreprocessingPipeline` | Struct | 预处理管道 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构
```
src/
├── lib.rs           (391 bytes)   - 根模块
├── artifact.rs      (12,341 bytes) - 伪影检测
├── connectivity.rs  (15,609 bytes) - 连接性度量
├── filter.rs        (15,452 bytes) - 数字滤波器
├── hilbert.rs       (4,475 bytes)  - Hilbert 变换
├── preprocessing.rs (8,225 bytes)  - 预处理管道
└── spectral.rs      (8,896 bytes)  - 频谱分析
```

### 4.2 依赖关系
```
lib.rs
    ├── artifact.rs
    │       └── 依赖: filter, ruv_neural_core::signal
    ├── connectivity.rs
    │       └── 依赖: filter, hilbert, rustfft, num-complex
    ├── filter.rs
    │       └── 依赖: serde
    ├── hilbert.rs
    │       └── 依赖: rustfft, num-complex
    ├── preprocessing.rs
    │       └── 依赖: artifact, filter, ruv_neural_core
    └── spectral.rs
            └── 依赖: rustfft, num-complex, ruv_neural_core
```

### 4.3 外部 crate 依赖
| crate | 用途 |
|-------|------|
| `ruv-neural-core` | 核心数据类型（`MultiChannelTimeSeries`, `FrequencyBand` 等）|
| `rustfft` | FFT 计算 |
| `num-complex` | 复数运算 |
| `num-traits` | 数值 trait |
| `serde` | 序列化/反序列化 |
| `tracing` | 日志追踪 |
| `ndarray` | 多维数组（预留）|

---

## 5. 依赖与外部交互

### 5.1 被依赖关系
| crate/模块 | 路径 | 用途 |
|------------|------|------|
| `ruv-neural-cli` | `ruv-neural-cli/src/commands/pipeline.rs` | 管道命令实现 |
| `integration tests` | `tests/integration.rs` | 集成测试 |
| benchmarks | `benches/benchmarks.rs` | 性能基准测试 |

### 5.2 Cargo.toml 配置
```toml
[package]
name = "ruv-neural-signal"
description = "rUv Neural — Signal processing: filtering, spectral analysis, artifact rejection for neural data"

[features]
default = ["std"]
std = []
simd = []  # SIMD-accelerated processing (预留)

[dependencies]
ruv-neural-core = { workspace = true }
ndarray = { workspace = true }
rustfft = { workspace = true }
num-complex = { workspace = true }
num-traits = { workspace = true }
serde = { workspace = true }
tracing = { workspace = true }
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 影响 |
|------|------|------|
| API 稳定性 | 公共 API 直接暴露子模块，重构时可能影响兼容性 | 破坏性变更风险 |
| 模块耦合 | 部分模块间存在循环依赖风险（如 preprocessing → artifact → filter）| 编译顺序限制 |
| SIMD 预留未实现 | `simd` feature 声明但未实现 | 功能不完整 |

### 6.2 改进建议

#### 高优先级
1. **API 版本控制**: 考虑使用 `#[deprecated]` 标记旧 API
   ```rust
   #[deprecated(since = "0.2.0", note = "Use filter::BandpassFilter instead")]
   pub use filter::BandpassFilter;
   ```

2. **feature 门控完善**: 实现 `simd` feature 或暂时移除
   ```toml
   [features]
   default = ["std"]
   std = []
   # simd = []  # 待实现
   ```

#### 中优先级
3. **模块重新导出策略**: 考虑使用 `pub use self::module::*;` 模式简化
4. **prelude 模块**: 提供 `prelude` 模块便于批量导入
   ```rust
   pub mod prelude {
       pub use crate::{BandpassFilter, compute_psd, hilbert_transform};
   }
   ```

#### 低优先级
5. **文档示例**: 添加更多 docstring 示例代码
6. **模块可见性调整**: 评估是否所有模块都需要 `pub`

### 6.3 扩展建议

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 实时处理模块 | 高 | 支持流式信号处理 |
| GPU 加速 | 中 | CUDA/OpenCL 支持 |
| 机器学习集成 | 中 | 伪影检测模型 |
| 多格式 IO | 低 | EDF, BDF, FIFF 等格式支持 |

---

## 7. 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 文档清晰，模块组织合理 |
| 可维护性 | ★★★★☆ | 结构清晰，但 API 变更需谨慎 |
| 文档质量 | ★★★★★ | 详细的 crate 级别文档 |
| API 设计 | ★★★★☆ | 扁平化导出便于使用 |
| 扩展性 | ★★★★☆ | 模块划分支持功能扩展 |

---

## 8. 使用示例

### 8.1 基本使用
```rust
use ruv_neural_signal::{
    BandpassFilter, 
    SignalProcessor, 
    hilbert_transform,
    compute_psd,
    PreprocessingPipeline
};

// 滤波
let filter = BandpassFilter::new(4, 1.0, 100.0, 1000.0);
let filtered = filter.process(&signal);

// Hilbert 变换
let analytic = hilbert_transform(&filtered);

// 功率谱密度
let (freqs, psd) = compute_psd(&filtered, 1000.0, 256);

// 预处理管道
let pipeline = PreprocessingPipeline::default_pipeline(1000.0);
let clean = pipeline.process(&raw_data)?;
```

### 8.2 子模块直接访问
```rust
use ruv_neural_signal::filter::BandpassFilter;
use ruv_neural_signal::connectivity::phase_locking_value;
use ruv_neural_signal::artifact::detect_eye_blinks;
```

---

*文档生成时间: 2026-04-05*
*分析器: executor=kimi; model=k2p5*
