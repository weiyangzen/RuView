# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `wifi-densepose-vitals` crate 的库入口文件，承担以下核心职责：

1. **模块组织**：声明并导出 crate 的所有子模块
2. **公共 API 定义**：定义外部使用者可见的类型和接口
3. **架构文档**：通过文档注释描述四阶段处理管道架构
4. **使用示例**：提供完整的代码示例展示典型用法

该 crate 实现了 ESP32 CSI（Channel State Information）级别的生命体征提取，是 WiFi-DensePose 项目 Rust 移植版本（ADR-021）的核心组件。

## 功能点目的

### 1. 架构文档
通过 crate 级文档注释详细描述四阶段处理管道：
- **预处理阶段**：`CsiVitalPreprocessor` - EMA 静态分量抑制
- **呼吸提取阶段**：`BreathingExtractor` - 0.1-0.5 Hz 带通滤波 + 过零率
- **心率提取阶段**：`HeartRateExtractor` - 0.8-2.0 Hz 带通滤波 + 自相关
- **异常检测阶段**：`VitalAnomalyDetector` - Z-score + Welford 统计

### 2. 模块声明
声明 6 个功能模块：
```rust
pub mod anomaly;
pub mod breathing;
pub mod heartrate;
pub mod preprocessor;
pub mod store;
pub mod types;
```

### 3. 公共 API 重导出
集中导出核心类型，简化外部使用：
```rust
pub use anomaly::{AnomalyAlert, VitalAnomalyDetector};
pub use breathing::BreathingExtractor;
pub use heartrate::HeartRateExtractor;
pub use preprocessor::CsiVitalPreprocessor;
pub use store::{VitalSignStore, VitalStats};
pub use types::{CsiFrame, VitalEstimate, VitalReading, VitalStatus};
```

### 4. 使用示例
提供完整的可运行示例，展示：
- 各组件的初始化
- CSI 帧处理流程
- 生命体征读数组装
- 异常检测和数据存储

## 具体技术实现

### 模块架构

```
wifi-densepose-vitals/
├── src/
│   ├── lib.rs           # 库入口（本文件）
│   ├── types.rs         # 核心类型定义
│   ├── preprocessor.rs  # CSI 预处理
│   ├── breathing.rs     # 呼吸率提取
│   ├── heartrate.rs     # 心率提取
│   ├── anomaly.rs       # 异常检测
│   └── store.rs         # 数据存储
```

### 处理管道数据流

```
CsiFrame (原始 CSI 数据)
    ↓
CsiVitalPreprocessor::process()
    ↓
Vec<f64> (残差)
    ↓
BreathingExtractor::extract() + HeartRateExtractor::extract()
    ↓
VitalEstimate (RR) + VitalEstimate (HR)
    ↓
VitalReading (组合读数)
    ↓
VitalAnomalyDetector::check() + VitalSignStore::push()
    ↓
Vec<AnomalyAlert> + 存储
```

### 公共 API 清单

| 导出项 | 来源模块 | 用途 |
|-------|---------|------|
| `AnomalyAlert` | anomaly | 异常警报结构 |
| `VitalAnomalyDetector` | anomaly | 异常检测器 |
| `BreathingExtractor` | breathing | 呼吸率提取器 |
| `HeartRateExtractor` | heartrate | 心率提取器 |
| `CsiVitalPreprocessor` | preprocessor | CSI 预处理器 |
| `VitalSignStore` | store | 生命体征存储 |
| `VitalStats` | store | 统计摘要 |
| `CsiFrame` | types | CSI 帧输入 |
| `VitalEstimate` | types | 单一生理参数估计 |
| `VitalReading` | types | 完整生命体征读数 |
| `VitalStatus` | types | 测量状态枚举 |

### 使用示例解析

```rust
// 1. 初始化各组件
let mut preprocessor = CsiVitalPreprocessor::new(56, 0.05);
let mut breathing = BreathingExtractor::new(56, 100.0, 30.0);
let mut heartrate = HeartRateExtractor::new(56, 100.0, 15.0);
let mut anomaly = VitalAnomalyDetector::default_config();
let mut store = VitalSignStore::new(3600);

// 2. 构造 CSI 帧
let frame = CsiFrame {
    amplitudes: vec![1.0; 56],
    phases: vec![0.0; 56],
    n_subcarriers: 56,
    sample_index: 0,
    sample_rate_hz: 100.0,
};

// 3. 处理管道
if let Some(residuals) = preprocessor.process(&frame) {
    let weights = vec![1.0 / 56.0; 56];
    let rr = breathing.extract(&residuals, &weights);
    let hr = heartrate.extract(&residuals, &frame.phases);

    // 4. 组装读数
    let reading = VitalReading {
        respiratory_rate: rr.unwrap_or_else(VitalEstimate::unavailable),
        heart_rate: hr.unwrap_or_else(VitalEstimate::unavailable),
        subcarrier_count: frame.n_subcarriers,
        signal_quality: 0.9,
        timestamp_secs: 0.0,
    };

    // 5. 异常检测和存储
    let alerts = anomaly.check(&reading);
    store.push(reading);
}
```

## 关键代码路径与文件引用

### 内部模块依赖图

```
lib.rs
├── types (基础类型，被所有模块依赖)
├── preprocessor → types
├── breathing → types
├── heartrate → types
├── anomaly → types
└── store → types
```

### 文件引用

| 文件路径 | 描述 |
|---------|------|
| `src/types.rs` | `VitalStatus`, `VitalEstimate`, `VitalReading`, `CsiFrame` |
| `src/preprocessor.rs` | `CsiVitalPreprocessor` |
| `src/breathing.rs` | `BreathingExtractor` |
| `src/heartrate.rs` | `HeartRateExtractor` |
| `src/anomaly.rs` | `VitalAnomalyDetector`, `AnomalyAlert` |
| `src/store.rs` | `VitalSignStore`, `VitalStats` |

### Cargo.toml 配置

```toml
[package]
name = "wifi-densepose-vitals"
description = "ESP32 CSI-grade vital sign extraction (ADR-021)"

[dependencies]
tracing.workspace = true
serde = { workspace = true, optional = true }

[features]
default = ["serde"]
serde = ["dep:serde"]

[lints.rust]
unsafe_code = "forbid"
```

## 依赖与外部交互

### 外部依赖

| 依赖 | 用途 | 可选 |
|-----|------|------|
| `tracing` | 日志/追踪 | 否 |
| `serde` | 序列化支持 | 是（默认启用）|

### 被调用方

该 crate 作为库被以下场景使用：
- ESP32 固件中的实时生命体征监测
- 医疗监测设备的数据处理后端
- 搜救系统的幸存者生命体征检测

### 相关 Crate

根据 README.md，相关 crate 包括：
- `wifi-densepose-hardware` - 提供 ESP32 原始 CSI 帧
- `wifi-densepose-mat` - 使用生命体征进行幸存者分诊
- `wifi-densepose-signal` - 高级信号处理算法
- `wifi-densepose-wifiscan` - Windows WiFi 扫描（参考实现）

## 风险、边界与改进建议

### 已知风险

1. **API 稳定性**
   - 当前为 ADR-021 实现，架构可能随版本演进
   - 模块组织方式可能变化

2. **文档示例维护**
   - 文档中的代码示例需要与实际 API 保持同步
   - 示例未经过编译验证（非 doc-test）

3. **模块可见性**
   - 所有模块均为 `pub`，内部实现细节完全暴露
   - 可能限制未来重构的灵活性

### 边界条件

| 边界场景 | 当前处理 |
|---------|---------|
| 模块编译 | 各模块独立编译，通过 lib.rs 聚合 |
| 特性标志 | `serde` 特性控制序列化支持 |
| 安全约束 | `#![forbid(unsafe_code)]` 禁止不安全代码 |

### 改进建议

1. **API 设计**
   - 考虑添加高层封装 API，简化典型使用场景
   ```rust
   // 建议添加
   pub struct VitalSignPipeline {
       preprocessor: CsiVitalPreprocessor,
       breathing: BreathingExtractor,
       heartrate: HeartRateExtractor,
       anomaly: VitalAnomalyDetector,
       store: VitalSignStore,
   }
   
   impl VitalSignPipeline {
       pub fn process_frame(&mut self, frame: &CsiFrame) -> (VitalReading, Vec<AnomalyAlert>) {
           // 封装完整处理流程
       }
   }
   ```

2. **文档改进**
   - 为每个导出类型添加更详细的文档示例
   - 添加架构图（Mermaid 或 ASCII art）
   - 补充性能指标和精度说明

3. **模块组织**
   - 考虑将内部实现模块设为 `pub(crate)`，仅暴露必要接口
   - 添加 `prelude` 模块简化导入

4. **测试**
   - 添加集成测试验证完整管道
   - 添加文档测试确保示例可编译

5. **版本管理**
   - 明确公共 API 的稳定性保证
   - 考虑使用 `semver` 进行版本管理
