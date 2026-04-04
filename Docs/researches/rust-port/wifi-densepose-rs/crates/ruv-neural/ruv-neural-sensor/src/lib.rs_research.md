# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `ruv-neural-sensor` crate 的库入口模块，承担以下核心职责：

1. **模块组织与条件编译**：通过 Cargo features 管理多模态传感器支持（模拟器、NV Diamond、OPM、EEG）
2. **公共接口统一**：重新导出核心类型（`MultiChannelTimeSeries`、`SensorSource` 等），提供统一的使用接口
3. **功能验证**：包含全面的单元测试套件，验证各传感器实现和通用工具模块的正确性
4. **文档入口**：作为 crate 的文档根节点，提供模块架构概览

该 crate 是 rUv Neural 管道的第一阶段，负责将物理传感器信号转换为标准化的多通道时间序列数据，供下游的图构建、拓扑分析和嵌入生成使用。

## 功能点目的

### 1. 条件编译模块系统

```rust
#[cfg(feature = "simulator")]
pub mod simulator;

#[cfg(feature = "nv_diamond")]
pub mod nv_diamond;

#[cfg(feature = "opm")]
pub mod opm;

#[cfg(feature = "eeg")]
pub mod eeg;

pub mod calibration;
pub mod quality;
```

**设计目的**：
- **模块化部署**：用户可按需启用传感器类型，减少编译产物体积
- **硬件抽象**：统一的 `SensorSource` trait 屏蔽底层传感器差异
- **测试友好**：`simulator` 作为默认 feature，支持无硬件开发

### 2. 核心类型重导出

```rust
pub use ruv_neural_core::signal::MultiChannelTimeSeries;
pub use ruv_neural_core::traits::SensorSource;
pub use ruv_neural_core::{SensorArray, SensorChannel, SensorType};
```

**设计目的**：
- **使用便利性**：下游 crate 无需直接依赖 `ruv-neural-core`
- **接口稳定性**：通过重导出控制对外暴露的 API 边界
- **版本隔离**：core crate 的变更可通过重导出层进行适配

### 3. 测试矩阵

| 测试函数 | 验证内容 | 依赖 Feature |
|----------|----------|--------------|
| `simulator_produces_correct_shape` | 模拟器输出维度正确性 | simulator |
| `simulator_sensor_type` | 传感器类型标识 | simulator |
| `simulator_alpha_rhythm_frequency` | α 节律频谱峰值（~10 Hz） | simulator |
| `simulator_noise_floor` | 噪声水平统计验证 | simulator |
| `simulator_inject_event` | 事件注入功能 | simulator |
| `calibration_apply_gain_offset` | 校准算法正确性 | - |
| `calibration_noise_floor_estimate` | 噪声估计准确性 | - |
| `calibration_cross_calibrate` | 交叉校准线性回归 | - |
| `quality_detects_low_snr` | SNR 检测能力 | - |
| `quality_saturation_detection` | 饱和检测功能 | - |
| `quality_alert_thresholds` | 质量阈值判断 | - |
| `sensor_source_trait_works` | Trait 对象动态分发 | simulator |
| `nv_diamond_sensor_source` | NV Diamond 接口验证 | nv_diamond |
| `opm_sensor_source` | OPM 接口验证 | opm |
| `eeg_sensor_source` | EEG 接口验证 | eeg |

## 具体技术实现

### 关键流程

#### 编译时模块选择流程
```
Cargo.toml features
       │
       ├── "simulator" (default)
       │      └── lib.rs: #[cfg(feature = "simulator")] pub mod simulator;
       │
       ├── "nv_diamond"
       │      └── lib.rs: #[cfg(feature = "nv_diamond")] pub mod nv_diamond;
       │
       ├── "opm"
       │      └── lib.rs: #[cfg(feature = "opm")] pub mod opm;
       │
       └── "eeg"
              └── lib.rs: #[cfg(feature = "eeg")] pub mod eeg;
```

#### 测试执行流程
```
cargo test
  │
  ├── 无条件编译测试
  │     ├── calibration_apply_gain_offset
  │     ├── calibration_noise_floor_estimate
  │     ├── calibration_cross_calibrate
  │     ├── quality_detects_low_snr
  │     ├── quality_saturation_detection
  │     └── quality_alert_thresholds
  │
  └── 条件编译测试 (需启用对应 feature)
        ├── simulator_* (simulator feature)
        ├── nv_diamond_sensor_source (nv_diamond feature)
        ├── opm_sensor_source (opm feature)
        └── eeg_sensor_source (eeg feature)
```

### 数据结构

本模块无独立数据结构，主要作为类型聚合和模块组织层。

### 算法验证细节

#### α 节律频谱测试
```rust
fn simulator_alpha_rhythm_frequency() {
    // 生成 2 秒 1000 Hz 数据
    let mut sim = SimulatedSensorArray::new(1, 1000.0);
    sim.inject_alpha(100.0);  // 注入 100 fT 幅值 α 信号
    let data = sim.read_chunk(2000).unwrap();
    
    // 计算 10 Hz 频点的 DFT 功率
    let alpha_power = power_at(bin_10hz);
    let noise_power = power_at(bin_37hz);  // 远离 α 频带
    
    // 验证 α 功率 >> 噪声功率
    assert!(alpha_power > noise_power * 3.0);
}
```

**技术要点**：
- 使用离散傅里叶变换（DFT）验证频谱特性
- 选择 37 Hz 作为噪声参考（非谐波频率）
- 3 倍功率比作为通过阈值

#### 噪声统计测试
```rust
fn simulator_noise_floor() {
    let noise_density = 15.0;  // fT/sqrt(Hz)
    let sample_rate = 1000.0;
    let mut sim = SimulatedSensorArray::new(1, sample_rate)
        .with_noise(noise_density);
    let data = sim.read_chunk(10000).unwrap();
    
    // 计算实际 RMS
    let rms = sqrt(sum(x²) / N);
    
    // 理论值: noise_density * sqrt(sample_rate / 2)
    let expected_rms = noise_density * (sample_rate / 2.0).sqrt();
    
    // 允许 ±60% 容差（随机性）
    assert!(rms > expected_rms * 0.4 && rms < expected_rms * 1.6);
}
```

**技术要点**：
- 白噪声 RMS 与采样率平方根成正比
- 因子 1/2 来自奈奎斯特带宽
- 大容差反映随机过程的统计波动

## 关键代码路径与文件引用

### 当前文件内引用

```
lib.rs
├── 模块声明 (lines 16-29)
│   ├── #[cfg(feature = "simulator")] pub mod simulator;
│   ├── #[cfg(feature = "nv_diamond")] pub mod nv_diamond;
│   ├── #[cfg(feature = "opm")] pub mod opm;
│   ├── #[cfg(feature = "eeg")] pub mod eeg;
│   ├── pub mod calibration;
│   └── pub mod quality;
│
├── 公共重导出 (lines 31-34)
│   ├── MultiChannelTimeSeries
│   ├── SensorSource
│   └── SensorArray/SensorChannel/SensorType
│
└── 测试模块 (lines 36-261)
    └── mod tests
```

### 子模块引用关系

```
lib.rs
    ├── simulator.rs (条件编译)
    │   └── SimulatedSensorArray
    │       └── impl SensorSource
    │
    ├── nv_diamond.rs (条件编译)
    │   └── NvDiamondArray
    │       └── impl SensorSource
    │
    ├── opm.rs (条件编译)
    │   └── OpmArray
    │       └── impl SensorSource
    │
    ├── eeg.rs (条件编译)
    │   └── EegArray
    │       └── impl SensorSource
    │
    ├── calibration.rs (始终包含)
    │   ├── CalibrationData
    │   ├── calibrate_channel
    │   ├── estimate_noise_floor
    │   └── cross_calibrate
    │
    └── quality.rs (始终包含)
        ├── QualityMonitor
        ├── SignalQuality
        └── check_quality
```

### 外部依赖

| 依赖项 | 来源 | 用途 |
|--------|------|------|
| `SensorSource` | `ruv_neural_core::traits` | 传感器接口 trait |
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 数据输出类型 |
| `SensorArray/Channel/Type` | `ruv_neural_core::sensor` | 传感器元数据 |

## 依赖与外部交互

### 编译依赖

```toml
# Cargo.toml
[features]
default = ["simulator"]
simulator = []
nv_diamond = []
opm = []
eeg = []

[dependencies]
ruv_neural_core = { workspace = true }
serde = { workspace = true }
rand = { workspace = true }
```

### 运行时架构

```
┌─────────────────────────────────────────────────────────────┐
│                    下游应用/测试                              │
└─────────────────────────┬───────────────────────────────────┘
                          │ use ruv_neural_sensor::*
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  ruv-neural-sensor                           │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                    lib.rs (本文件)                      │  │
│  │  - 模块组织/条件编译                                     │  │
│  │  - 公共类型重导出                                        │  │
│  │  - 集成测试                                             │  │
│  └───────────────────────────────────────────────────────┘  │
│                          │                                  │
│      ┌───────────────────┼───────────────────┐              │
│      ▼                   ▼                   ▼              │
│  ┌─────────┐       ┌──────────┐       ┌──────────┐         │
│  │传感器实现 │       │ 校准模块  │       │ 质量模块  │         │
│  │(条件编译) │       │(calibration)│      │(quality) │         │
│  └────┬────┘       └────┬─────┘       └────┬─────┘         │
│       │                 │                  │               │
│       └─────────────────┴──────────────────┘               │
│                         │                                  │
│                         ▼                                  │
│              ┌─────────────────────┐                       │
│              │   ruv-neural-core    │                       │
│              │  (SensorSource trait)│                       │
│              └─────────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

### 与 workspace 的集成

```
workspace
├── ruv-neural-core (核心类型定义)
│   ├── traits.rs: SensorSource
│   ├── signal.rs: MultiChannelTimeSeries
│   └── sensor.rs: SensorArray/Channel/Type
│
└── ruv-neural-sensor (本 crate)
    └── lib.rs
        ├── 重导出 core 类型
        ├── 实现 SensorSource 的各种传感器
        └── 提供校准和质量工具
```

## 风险、边界与改进建议

### 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| Feature 冲突未处理 | 低 | 多传感器 feature 同时启用时无冲突检测 |
| 测试覆盖不完整 | 中 | 部分边界条件（空输入、极大值）未测试 |
| 文档测试缺失 | 低 | 无 `doctest` 验证文档示例 |
| 默认 feature 假设 | 低 | 默认 `simulator` 可能不适合生产部署 |

### 边界条件

1. **Feature 全禁用**：若禁用所有 feature（包括 default），仅剩 `calibration` 和 `quality` 模块
2. **测试隔离**：条件编译测试在 feature 未启用时被跳过，可能导致回归未被发现
3. **Trait 一致性**：各传感器实现的 `SensorSource` trait 行为一致性依赖人工审查

### 改进建议

#### 短期改进

1. **添加 feature 组合测试**:
```rust
#[cfg(all(feature = "nv_diamond", feature = "opm"))]
#[test]
fn cross_sensor_consistency() {
    // 验证不同传感器在相同配置下产生一致维度的输出
    let nv = nv_diamond::NvDiamondArray::default();
    let opm = opm::OpmArray::default();
    assert_eq!(nv.sample_rate_hz(), opm.sample_rate_hz());
}
```

2. **添加编译时 feature 检查**:
```rust
#[cfg(not(any(feature = "simulator", feature = "nv_diamond", 
              feature = "opm", feature = "eeg")))]
compile_error!("At least one sensor feature must be enabled");
```

3. **增强测试覆盖**:
```rust
#[test]
fn calibration_empty_input() {
    let nf = calibration::estimate_noise_floor(&[]);
    assert_eq!(nf, 0.0);
}

#[test]
#[should_panic(expected = "dimension mismatch")]
fn quality_dimension_mismatch() {
    let mut monitor = quality::QualityMonitor::new(2);
    let signals: &[&[f64]] = &[&[1.0, 2.0]]; // 仅 1 通道
    monitor.check_quality(signals); // 期望 2 通道
}
```

#### 中期改进

4. **模块初始化宏**：
```rust
#[macro_export]
macro_rules! sensor_array {
    (simulator, $n:expr, $fs:expr) => { ... };
    (nv_diamond, $config:expr) => { ... };
    (opm, $config:expr) => { ... };
    (eeg, $config:expr) => { ... };
}
```

5. **异步支持**：
   - 为 `SensorSource` 添加异步变体 `AsyncSensorSource`
   - 支持流式数据获取和背压控制

6. **配置验证**：
   - 添加 `SensorConfig` trait 统一配置验证
   - 实现序列化/反序列化的完整性检查

#### 长期改进

7. **插件架构**：
   - 支持动态加载传感器实现（`dlopen`）
   - 允许第三方传感器驱动接入

8. **遥测集成**：
   - 集成 `tracing` 进行结构化日志
   - 添加性能指标采集（吞吐量、延迟）

9. **硬件抽象层**：
   - 分离模拟器和真实硬件接口
   - 支持硬件在环测试模式

### 测试策略建议

1. **分层测试**：
   - 单元测试（当前）：验证单个函数正确性
   - 集成测试：验证传感器 pipeline 端到端
   - 基准测试：测量 `read_chunk` 吞吐量

2. **属性测试**：
   ```rust
   use proptest::prelude::*;
   
   proptest! {
       #[test]
       fn calibration_invertible(gain in 0.1f64..10.0, offset in -100.0f64..100.0) {
           let cal = CalibrationData {
               gains: vec![gain],
               offsets: vec![offset],
               noise_floors: vec![1.0],
           };
           let raw = 50.0;
           let corrected = calibrate_channel(raw, 0, &cal);
           // 反向校准应恢复原始值
           let recovered = corrected / gain + offset;
           assert!((recovered - raw).abs() < 1e-10);
       }
   }
   ```

3. **持续集成矩阵**：
   - 测试所有 feature 组合（2^4 = 16 种）
   - 确保每种组合都能编译和通过相关测试
