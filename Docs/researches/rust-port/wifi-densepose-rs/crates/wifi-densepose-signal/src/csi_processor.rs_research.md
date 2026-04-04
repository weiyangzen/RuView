# CSI Processor 模块研究文档

## 1. 场景与职责

### 1.1 使用场景
CSI (Channel State Information) Processor 是 WiFi-DensePose 信号处理系统的核心数据预处理模块，负责：

- **原始 CSI 数据解析**：从 WiFi 网卡接收原始 CSI 采样数据
- **数据清洗与预处理**：噪声过滤、窗函数应用、归一化
- **时序数据管理**：维护 CSI 数据历史缓冲区
- **人体存在检测预处理**：为下游运动检测模块准备特征数据

### 1.2 核心职责
1. **数据结构化**：将原始幅度/相位数据封装为 `CsiData` 结构
2. **预处理流水线**：噪声移除 → 窗函数 → 归一化
3. **历史管理**：维护固定大小的 CSI 数据缓冲区
4. **统计跟踪**：处理计数、错误率、检测率等

## 2. 功能点目的

### 2.1 `CsiData` - CSI 数据结构
**目的**：封装单次 CSI 测量的完整信息

**字段**：
```rust
pub struct CsiData {
    pub timestamp: DateTime<Utc>,        // 测量时间戳
    pub amplitude: Array2<f64>,          // 幅度 (天线 × 子载波)
    pub phase: Array2<f64>,              // 相位 (天线 × 子载波)
    pub frequency: f64,                  // 中心频率 (Hz)
    pub bandwidth: f64,                  // 带宽 (Hz)
    pub num_subcarriers: usize,          // 子载波数量
    pub num_antennas: usize,             // 天线数量
    pub snr: f64,                        // 信噪比 (dB)
    pub metadata: CsiMetadata,           // 处理元数据
}
```

### 2.2 `CsiDataBuilder` - 构建器模式
**目的**：提供类型安全的 `CsiData` 构造方式

**方法链**：
```rust
CsiData::builder()
    .amplitude(amp_array)
    .phase(phase_array)
    .frequency(5.0e9)
    .bandwidth(20.0e6)
    .snr(25.0)
    .build()
```

### 2.3 `CsiPreprocessor` - 预处理器
**目的**：执行三阶段预处理流水线

| 阶段 | 方法 | 功能 |
|------|------|------|
| 1 | `remove_noise` | 基于幅度阈值 dB 的噪声过滤 |
| 2 | `apply_windowing` | Hamming 窗减少频谱泄漏 |
| 3 | `normalize_amplitude` | 单位方差归一化 |

### 2.4 `CsiProcessor` - 主处理器
**目的**：协调预处理、历史管理和统计跟踪

**核心功能**：
- `preprocess()`: 执行完整预处理流水线
- `add_to_history()`: 添加数据到循环缓冲区
- `apply_temporal_smoothing()`: 指数移动平均平滑
- `get_statistics()`: 获取处理统计

### 2.5 配置结构

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| sampling_rate | 1000.0 Hz | 采样率 |
| window_size | 256 | 处理窗口大小 |
| overlap | 0.5 | 重叠比例 (0-1) |
| noise_threshold | -30.0 dB | 噪声阈值 |
| human_detection_threshold | 0.8 | 人体检测阈值 |
| smoothing_factor | 0.9 | 平滑因子 |
| max_history_size | 500 | 最大历史记录数 |

## 3. 具体技术实现

### 3.1 预处理流水线

```rust
pub fn preprocess(&self, csi_data: &CsiData) -> Result<CsiData, CsiProcessorError> {
    if !self.config.enable_preprocessing {
        return Ok(csi_data.clone());
    }

    // 阶段 1: 噪声移除
    let cleaned = self.preprocessor.remove_noise(csi_data)?;
    
    // 阶段 2: 窗函数应用
    let windowed = self.preprocessor.apply_windowing(&cleaned)?;
    
    // 阶段 3: 归一化
    let normalized = self.preprocessor.normalize_amplitude(&windowed)?;
    
    Ok(normalized)
}
```

### 3.2 噪声过滤算法

```rust
pub fn remove_noise(&self, csi_data: &CsiData) -> Result<CsiData, CsiProcessorError> {
    // 1. 转换为 dB: dB = 20 * log10(amplitude + 1e-12)
    let amplitude_db = csi_data.amplitude.mapv(|a| 20.0 * (a + 1e-12).log10());
    
    // 2. 创建噪声掩码: db > threshold
    let noise_mask = amplitude_db.mapv(|db| db > self.noise_threshold);
    
    // 3. 应用掩码（低于阈值的置零）
    let mut filtered_amplitude = csi_data.amplitude.clone();
    for ((i, j), &mask) in noise_mask.indexed_iter() {
        if !mask {
            filtered_amplitude[[i, j]] = 0.0;
        }
    }
    
    // 4. 更新元数据
    metadata.noise_filtered = true;
    
    Ok(CsiData { ... })
}
```

### 3.3 Hamming 窗函数

```rust
fn hamming_window(n: usize) -> Vec<f64> {
    (0..n)
        .map(|i| 0.54 - 0.46 * (2.0 * PI * i as f64 / (n - 1) as f64).cos())
        .collect()
}
```

**特性**：
- 第一旁瓣衰减约 -43 dB
- 主瓣宽度较窄，适合频谱分析

### 3.4 时间平滑算法

```rust
pub fn apply_temporal_smoothing(&mut self, raw_confidence: f64) -> f64 {
    // 指数移动平均: y[t] = α * y[t-1] + (1-α) * x[t]
    let smoothed = self.config.smoothing_factor * self.previous_detection_confidence
        + (1.0 - self.config.smoothing_factor) * raw_confidence;
    self.previous_detection_confidence = smoothed;
    smoothed
}
```

### 3.5 复数转换

```rust
impl CsiData {
    /// 幅度+相位 → 复数
    pub fn to_complex(&self) -> Array2<Complex64> {
        let mut complex = Array2::zeros(self.amplitude.dim());
        for ((i, j), amp) in self.amplitude.indexed_iter() {
            let phase = self.phase[[i, j]];
            complex[[i, j]] = Complex64::from_polar(*amp, phase);
        }
        complex
    }
    
    /// 复数 → 幅度+相位
    pub fn from_complex(
        complex: &Array2<Complex64>,
        frequency: f64,
        bandwidth: f64,
    ) -> Result<Self, CsiProcessorError> {
        // norm() → 幅度, arg() → 相位
    }
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块位置
- **主文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/csi_processor.rs`
- **模块导出**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/lib.rs` (第 35, 48-51 行)

### 4.2 核心类型导出

```rust
// lib.rs 第 48-51 行
pub use csi_processor::{
    CsiData, CsiDataBuilder, CsiPreprocessor, CsiProcessor, CsiProcessorConfig,
    CsiProcessorConfigBuilder, CsiProcessorError,
};
```

### 4.3 函数调用链

```
CsiProcessor::new(config)
    └── config.validate()
        ├── sampling_rate > 0
        ├── window_size > 0
        └── overlap in (0.0, 1.0)

CsiProcessor::preprocess(csi_data)
    ├── CsiPreprocessor::remove_noise()
    │   ├── amplitude → dB conversion
    │   ├── noise_mask generation
    │   └── mask application
    ├── CsiPreprocessor::apply_windowing()
    │   └── hamming_window()
    └── CsiPreprocessor::normalize_amplitude()
        └── calculate_std()

CsiProcessor::add_to_history(csi_data)
    └── VecDeque::push_back() / pop_front()
```

### 4.4 测试覆盖

| 测试函数 | 行号 | 测试目的 |
|---------|------|---------|
| `test_config_validation` | 670-679 | 验证有效配置 |
| `test_invalid_config` | 681-688 | 无效配置错误处理 |
| `test_csi_processor_creation` | 690-695 | 处理器创建 |
| `test_preprocessing` | 697-710 | 完整预处理流水线 |
| `test_history_management` | 712-725 | 历史缓冲区管理 |
| `test_temporal_smoothing` | 727-739 | 时间平滑算法 |
| `test_csi_data_builder` | 741-758 | 构建器模式 |
| `test_complex_conversion` | 760-774 | 复数转换 |
| `test_hamming_window` | 776-788 | Hamming 窗对称性 |

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 crate | 用途 | 版本来源 |
|-----------|------|---------|
| `ndarray` | 2D 数组操作 | workspace |
| `num_complex::Complex64` | 复数运算 | workspace |
| `chrono` | 时间戳处理 | 0.4 |
| `serde` | 序列化/反序列化 | workspace |
| `thiserror` | 错误处理 | workspace |

### 5.2 内部依赖

```
csi_processor.rs
└── wifi-densepose-core (版本 0.3.0)
    └── 基础类型定义
```

### 5.3 被调用方

```rust
// lib.rs 中作为核心类型导出
pub use csi_processor::{CsiData, ...};

// 被以下模块使用：
// - features.rs: 特征提取的输入
// - motion.rs: 运动检测的数据源
// - phase_sanitizer.rs: 相位数据处理
// - bvp.rs: BVP 提取的输入
```

### 5.4 模块交互图

```
csi_processor.rs
    ├── CsiData (核心数据结构)
    │   ├── 被 features.rs 使用
    │   ├── 被 motion.rs 使用
    │   └── 被 phase_sanitizer.rs 使用
    ├── CsiProcessor
    │   └── 被上层应用使用
    └── CsiPreprocessor
        └── 被 CsiProcessor 内部使用
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|---------|------|---------|
| 历史缓冲区溢出 | 低 | 未限制 max_history_size 上限 | 配置验证 |
| 除零风险 | 低 | normalize 中 std_dev 可能为零 | +1e-12 保护 |
| 相位范围未验证 | 中 | CsiData::from_complex 不验证相位 | 添加验证 |
| 内存拷贝开销 | 中 | 预处理流水线多次克隆 Array2 | 考虑原地修改 |

### 6.2 边界条件

1. **最小数据维度**: 至少 1 天线 × 1 子载波
2. **幅度范围**: 未明确限制，但噪声过滤使用 dB 转换
3. **相位范围**: 默认 (-π, π)，可通过配置调整
4. **历史缓冲区**: 固定大小，FIFO 淘汰

### 6.3 性能特征

- **预处理时间复杂度**: O(n_antennas × n_subcarriers)
- **历史缓冲区**: O(max_history_size × n_antennas × n_subcarriers)
- **主要开销**: Array2 克隆操作

### 6.4 改进建议

1. **内存优化**
   ```rust
   // 当前：每次预处理都克隆
   let cleaned = self.preprocessor.remove_noise(csi_data)?;
   let windowed = self.preprocessor.apply_windowing(&cleaned)?;
   
   // 建议：使用原地修改模式
   let mut data = csi_data.clone();
   self.preprocessor.remove_noise_in_place(&mut data)?;
   ```

2. **配置增强**
   - 添加 `max_history_size` 上限验证（如 10000）
   - 支持动态调整预处理参数
   - 添加预处理阶段开关的独立控制

3. **错误处理细化**
   ```rust
   // 当前：统一 InvalidData 错误
   // 建议：细分错误类型
   pub enum CsiProcessorError {
       AmplitudePhaseShapeMismatch { amp: Shape, phase: Shape },
       InvalidAmplitudeValue { index: (usize, usize), value: f64 },
       // ...
   }
   ```

4. **统计增强**
   - 添加预处理耗时统计
   - 跟踪每阶段的修改比例
   - 记录信噪比分布直方图

5. **并发安全**
   ```rust
   // 当前：&mut self 用于时间平滑
   // 考虑：使用 interior mutability 模式
   pub struct CsiProcessor {
       previous_confidence: AtomicF64,  // 替代 f64
   }
   ```

6. **元数据扩展**
   ```rust
   pub struct CsiMetadata {
       // 现有字段...
       pub preprocessing_timestamp: Option<DateTime<Utc>>,
       pub processing_latency_ms: Option<f64>,
       pub quality_score: Option<f64>,
   }
   ```

### 6.5 与 Python 版本的差异

该 Rust 实现相比原始 Python 版本的优势：
- 类型安全：编译时捕获维度错误
- 零成本抽象：Builder 模式无运行时开销
- 内存效率：Array2 连续内存布局
- 错误处理：显式 Result 类型而非异常
