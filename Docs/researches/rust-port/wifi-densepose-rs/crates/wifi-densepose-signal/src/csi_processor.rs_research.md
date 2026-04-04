# CSI Processor 模块研究文档

## 场景与职责

CSI (Channel State Information) Processor 是 WiFi-DensePose 信号处理库的核心入口模块，负责 WiFi 信道状态信息的预处理、清洗和标准化。该模块为后续的特征提取和人体姿态估计提供干净、可靠的输入数据。

### 核心职责
1. **数据结构化**：将原始 CSI 数据组织为统一的 `CsiData` 结构
2. **预处理流水线**：噪声过滤、窗函数应用、幅度归一化
3. **历史管理**：维护 CSI 数据的时间序列缓冲区
4. **统计跟踪**：记录处理统计信息（错误率、检测率等）
5. **配置管理**：提供灵活的配置构建器模式

### 应用场景
- WiFi 人体检测与跟踪
- 基于 CSI 的动作识别
- 呼吸监测
- 室内定位
- 手势识别

---

## 功能点目的

### 1. `CsiData` - CSI 数据结构
**目的**：统一表示 WiFi CSI 测量数据

**字段说明**：
| 字段 | 类型 | 说明 |
|------|------|------|
| `timestamp` | `DateTime<Utc>` | 测量时间戳 |
| `amplitude` | `Array2<f64>` | 幅度值 (天线数 × 子载波数) |
| `phase` | `Array2<f64>` | 相位值 (弧度) |
| `frequency` | `f64` | 中心频率 (Hz) |
| `bandwidth` | `f64` | 带宽 (Hz) |
| `num_subcarriers` | `usize` | 子载波数量 |
| `num_antennas` | `usize` | 天线数量 |
| `snr` | `f64` | 信噪比 (dB) |
| `metadata` | `CsiMetadata` | 处理状态元数据 |

### 2. `CsiPreprocessor` - 预处理器
**目的**：提供三种核心预处理功能

**功能列表**：
- `remove_noise()`: 基于幅度阈值（dB）的噪声过滤
- `apply_windowing()`: 应用 Hamming 窗减少频谱泄漏
- `normalize_amplitude()`: 单位方差归一化

### 3. `CsiProcessor` - 主处理器
**目的**：整合预处理流水线、历史管理和统计跟踪

**核心方法**：
- `preprocess()`: 执行完整预处理流水线
- `add_to_history()`: 添加数据到历史缓冲区
- `apply_temporal_smoothing()`: 指数移动平均平滑
- `get_statistics()`: 获取处理统计

---

## 具体技术实现

### 关键流程：预处理流水线

```rust
pub fn preprocess(&self, csi_data: &CsiData) -> Result<CsiData, CsiProcessorError> {
    // 1. 噪声过滤
    let cleaned = self.preprocessor.remove_noise(csi_data)?;
    
    // 2. 窗函数应用
    let windowed = self.preprocessor.apply_windowing(&cleaned)?;
    
    // 3. 幅度归一化
    let normalized = self.preprocessor.normalize_amplitude(&windowed)?;
    
    Ok(normalized)
}
```

### 技术细节

#### 1. 噪声过滤算法
```rust
pub fn remove_noise(&self, csi_data: &CsiData) -> Result<CsiData, CsiProcessorError> {
    // 转换为 dB 尺度
    let amplitude_db = csi_data.amplitude.mapv(|a| 20.0 * (a + 1e-12).log10());
    
    // 创建噪声掩码
    let noise_mask = amplitude_db.mapv(|db| db > self.noise_threshold);
    
    // 应用掩码（低于阈值的置零）
    for ((i, j), &mask) in noise_mask.indexed_iter() {
        if !mask {
            filtered_amplitude[[i, j]] = 0.0;
        }
    }
}
```

**关键参数**：
- `noise_threshold`: 默认 -30.0 dB
- 使用 `1e-12` 避免 `log10(0)` 错误

#### 2. Hamming 窗函数
```rust
fn hamming_window(n: usize) -> Vec<f64> {
    (0..n)
        .map(|i| 0.54 - 0.46 * (2.0 * PI * i as f64 / (n - 1) as f64).cos())
        .collect()
}
```

**特性**：
- 第一旁瓣衰减约 -43 dB
- 适合 CSI 信号的频谱分析

#### 3. 幅度归一化
```rust
pub fn normalize_amplitude(&self, csi_data: &CsiData) -> Result<CsiData, CsiProcessorError> {
    let std_dev = self.calculate_std(&csi_data.amplitude);
    let normalized_amplitude = csi_data.amplitude.mapv(|a| a / (std_dev + 1e-12));
    // ...
}
```

**目的**：消除不同设备、不同时间采集数据的幅度差异

#### 4. 时间平滑
```rust
pub fn apply_temporal_smoothing(&mut self, raw_confidence: f64) -> f64 {
    let smoothed = self.config.smoothing_factor * self.previous_detection_confidence
        + (1.0 - self.config.smoothing_factor) * raw_confidence;
    self.previous_detection_confidence = smoothed;
    smoothed
}
```

**默认参数**：`smoothing_factor = 0.9`（90% 历史权重）

### 配置结构

```rust
pub struct CsiProcessorConfig {
    pub sampling_rate: f64,              // 采样率 (Hz)，默认 1000.0
    pub window_size: usize,              // 窗口大小，默认 256
    pub overlap: f64,                    // 重叠比例 (0.0-1.0)，默认 0.5
    pub noise_threshold: f64,            // 噪声阈值 (dB)，默认 -30.0
    pub human_detection_threshold: f64,  // 人体检测阈值，默认 0.8
    pub smoothing_factor: f64,           // 平滑因子，默认 0.9
    pub max_history_size: usize,         // 最大历史大小，默认 500
    pub enable_preprocessing: bool,      // 启用预处理，默认 true
    pub enable_feature_extraction: bool, // 启用特征提取，默认 true
    pub enable_human_detection: bool,    // 启用人体检测，默认 true
}
```

---

## 关键代码路径与文件引用

### 本文件关键组件

| 组件 | 行号 | 功能 |
|------|------|------|
| `CsiProcessorError` | 15-36 | 错误类型定义 |
| `CsiData` | 39-68 | 核心数据结构 |
| `CsiDataBuilder` | 88-176 | 构建器模式实现 |
| `CsiProcessorConfig` | 224-272 | 配置结构 |
| `CsiPreprocessor` | 385-491 | 预处理器 |
| `CsiProcessor` | 530-645 | 主处理器 |

### 模块导出 (lib.rs)
```rust
pub use csi_processor::{
    CsiData, CsiDataBuilder, CsiPreprocessor, CsiProcessor, CsiProcessorConfig,
    CsiProcessorConfigBuilder, CsiProcessorError,
};
```

### 被依赖关系
```
csi_processor.rs
  ├── 被 lib.rs 导出为公共 API
  ├── 被 features.rs 使用 (CsiData 输入)
  ├── 被 motion.rs 使用 (CsiData 输入)
  └── 被 phase_sanitizer.rs 使用 (相位数据)
```

### 测试覆盖
- 配置验证测试
- 处理器创建测试
- 预处理流水线测试
- 历史管理测试
- 时间平滑测试
- 复数转换测试
- Hamming 窗测试

---

## 依赖与外部交互

### 直接依赖
| 依赖 | 用途 |
|------|------|
| `chrono` | 时间戳处理 |
| `ndarray` | 多维数组操作 |
| `num_complex` | 复数运算 |
| `serde` | 序列化/反序列化 |
| `thiserror` | 错误处理宏 |

### 内部模块交互
```
┌─────────────────┐
│   csi_processor │ ← 核心入口
│   (本模块)      │
└────────┬────────┘
         │
    ┌────┴────┬─────────────┐
    ▼         ▼             ▼
┌────────┐ ┌────────┐  ┌──────────┐
│features│ │ motion │  │phase_sanitizer│
└────────┘ └────────┘  └──────────┘
```

### 外部系统交互
- **WiFi 驱动/固件**：原始 CSI 数据来源
- **数据库/存储**：`CsiData` 可序列化保存
- **ML 推理管道**：预处理后的数据输入到模型

---

## 风险、边界与改进建议

### 已知风险

#### 1. 噪声阈值硬编码风险
**风险**：默认 -30 dB 噪声阈值可能不适用于所有环境
**影响**：过于激进会丢失有效信号，过于保守会保留噪声
**建议**：添加自适应阈值算法或环境校准流程

#### 2. 历史缓冲区内存占用
**风险**：`max_history_size = 500` 在大规模部署时可能占用大量内存
**计算**：500 × (4×64×8×2 bytes) ≈ 2 MB per 处理器实例
**建议**：添加内存限制检查或 LRU 缓存策略

#### 3. 相位数据未预处理
**风险**：`preprocess()` 仅处理幅度，相位数据原样传递
**影响**：相位跳变（wrap-around）可能影响后续处理
**建议**：集成相位解卷绕到预处理流水线

### 边界条件处理

| 边界条件 | 当前处理 | 评估 |
|----------|----------|------|
| 幅度/相位形状不匹配 | 构建时返回错误 | ✅ 良好 |
| 空幅度数据 | 构建时返回错误 | ✅ 良好 |
| 采样率 <= 0 | 配置验证错误 | ✅ 良好 |
| 窗口大小 = 0 | 配置验证错误 | ✅ 良好 |
| 重叠比例不在 [0,1] | 配置验证错误 | ✅ 良好 |
| 历史缓冲区满 | 弹出最旧数据 | ✅ 良好 |

### 改进建议

#### 1. 功能增强
- **自适应预处理**：根据 SNR 动态调整预处理强度
- **多天线校准**：添加天线间相位校准
- **数据质量评分**：为每个 `CsiData` 添加质量指标
- **批处理支持**：优化大批量 CSI 帧的处理性能

#### 2. 性能优化
```rust
// 当前：逐个处理子载波
for sc in 0..n_sc { ... }

// 建议：使用 ndarray 的并行迭代
use rayon::prelude::*;
amplitude.axis_iter(Axis(1)).into_par_iter().for_each(...)
```

#### 3. 错误处理改进
- 添加更详细的错误上下文（如哪一步预处理失败）
- 实现部分失败恢复（如噪声过滤失败仍继续其他步骤）

#### 4. 配置管理
- 支持从配置文件加载（JSON/YAML）
- 添加配置热更新能力
- 实现配置版本兼容性检查

#### 5. 监控与可观测性
- 添加处理延迟指标
- 记录预处理前后的 SNR 变化
- 实现数据质量直方图

### 代码质量建议

#### 当前优点
- ✅ 完整的 Builder 模式实现
- ✅ 全面的单元测试覆盖
- ✅ 清晰的错误类型层次
- ✅ 合理的默认值

#### 待改进点
- ⚠️ 部分函数过长（`remove_noise` 可拆分）
- ⚠️ 缺少文档示例
- ⚠️ `CsiMetadata` 扩展性有限

### 测试建议
当前测试：
- ✅ 配置验证
- ✅ 处理器创建
- ✅ 预处理流水线
- ✅ 历史管理
- ✅ 时间平滑
- ✅ 复数转换
- ✅ Hamming 窗

建议添加：
- 大规模数据压力测试
- 多线程安全测试
- 内存使用测试
- 不同 WiFi 标准数据测试（802.11n/ac/ax）
