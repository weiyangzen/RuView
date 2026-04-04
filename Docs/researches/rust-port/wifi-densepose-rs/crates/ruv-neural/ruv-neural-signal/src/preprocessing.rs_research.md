# preprocessing.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/preprocessing.rs`
- **大小**: 8,225 bytes
- **所属 crate**: `ruv-neural-signal`
- **模块角色**: 可配置多阶段预处理管道

---

## 1. 场景与职责

### 1.1 核心职责
`preprocessing.rs` 实现神经信号预处理管道，提供：
- **可配置管道**: 支持自定义处理阶段序列
- **默认管道**: 提供开箱即用的标准预处理流程
- **多阶段处理**: 支持滤波、伪影消除等阶段组合
- **批量处理**: 统一处理多通道时间序列数据

### 1.2 默认处理流程
1. **陷波滤波**: 50 Hz 工频噪声消除（带宽 2 Hz）
2. **带通滤波**: 1-200 Hz 神经信号频段提取（4 阶 Butterworth）
3. **伪影消除**: 眼动和肌电伪影检测与插值消除

### 1.3 应用场景
- EEG/MEG/OPM 数据预处理
- 实时神经信号处理管道
- 批量离线数据分析
- 研究实验数据标准化

### 1.4 在系统架构中的位置
```
原始传感器数据 → [preprocessing.rs] → 清洗数据 → connectivity.rs / spectral.rs
                        ↑
              整合 filter.rs + artifact.rs
```

---

## 2. 功能点目的

### 2.1 管道阶段枚举 (`PipelineStage`)
**目的**: 定义可组合的处理阶段类型

```rust
enum PipelineStage {
    Notch(NotchFilter),       // 陷波滤波阶段
    Bandpass(BandpassFilter), // 带通滤波阶段
    ArtifactRejection,        // 伪影消除阶段
}
```

**设计决策**:
- 使用 enum 实现类型安全的阶段区分
- 滤波器实例内嵌（而非参数），避免重复构建

### 2.2 预处理管道结构 (`PreprocessingPipeline`)
**目的**: 管理处理阶段序列和执行流程

```rust
pub struct PreprocessingPipeline {
    stages: Vec<PipelineStage>,  // 阶段序列
    sample_rate: f64,            // 采样率（用于伪影检测）
}
```

### 2.3 默认管道构建
**目的**: 提供开箱即用的标准配置

```rust
pub fn default_pipeline(sample_rate: f64) -> Self {
    let mut pipeline = Self::new(sample_rate);
    pipeline.add_notch(50.0, 2.0);        // 50 Hz 陷波
    pipeline.add_bandpass(1.0, 200.0, 4); // 1-200 Hz 带通
    pipeline.add_artifact_rejection();     // 伪影消除
    pipeline
}
```

### 2.4 多通道处理
**目的**: 统一处理多通道数据，支持跨通道伪影检测

**处理流程**:
1. 滤波阶段: 逐通道独立处理
2. 伪影阶段: 收集所有通道的伪影区间，统一消除

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 管道阶段枚举（私有）
enum PipelineStage {
    Notch(NotchFilter),
    Bandpass(BandpassFilter),
    ArtifactRejection,
}

/// 预处理管道（公共）
pub struct PreprocessingPipeline {
    stages: Vec<PipelineStage>,
    sample_rate: f64,
}
```

### 3.2 管道构建 API

```rust
impl PreprocessingPipeline {
    /// 创建空管道
    pub fn new(sample_rate: f64) -> Self {
        Self {
            stages: Vec::new(),
            sample_rate,
        }
    }
    
    /// 默认管道（陷波 + 带通 + 伪影消除）
    pub fn default_pipeline(sample_rate: f64) -> Self { ... }
    
    /// 添加陷波阶段
    pub fn add_notch(&mut self, center_hz: f64, bandwidth_hz: f64) {
        let filter = NotchFilter::new(center_hz, bandwidth_hz, self.sample_rate);
        self.stages.push(PipelineStage::Notch(filter));
    }
    
    /// 添加带通阶段
    pub fn add_bandpass(&mut self, low_hz: f64, high_hz: f64, order: usize) {
        let filter = BandpassFilter::new(order, low_hz, high_hz, self.sample_rate);
        self.stages.push(PipelineStage::Bandpass(filter));
    }
    
    /// 添加伪影消除阶段
    pub fn add_artifact_rejection(&mut self) {
        self.stages.push(PipelineStage::ArtifactRejection);
    }
}
```

### 3.3 处理执行流程

```rust
pub fn process(&self, data: &MultiChannelTimeSeries) -> Result<MultiChannelTimeSeries> {
    // 输入验证
    if data.num_channels == 0 || data.num_samples == 0 {
        return Err(RuvNeuralError::Signal("Cannot process empty data".into()));
    }
    
    let mut current = data.clone();
    
    for stage in &self.stages {
        current = match stage {
            PipelineStage::Notch(filter) => {
                // 逐通道应用陷波滤波
                let new_data: Vec<Vec<f64>> = current
                    .data
                    .iter()
                    .map(|ch| filter.process(ch))
                    .collect();
                MultiChannelTimeSeries { data: new_data, ..current }
            }
            PipelineStage::Bandpass(filter) => {
                // 逐通道应用带通滤波
                let new_data: Vec<Vec<f64>> = current
                    .data
                    .iter()
                    .map(|ch| filter.process(ch))
                    .collect();
                MultiChannelTimeSeries { data: new_data, ..current }
            }
            PipelineStage::ArtifactRejection => {
                // 收集所有通道的伪影区间
                let mut all_ranges = Vec::new();
                for ch in &current.data {
                    let blinks = detect_eye_blinks(ch, current.sample_rate_hz);
                    let muscle = detect_muscle_artifact(ch, current.sample_rate_hz);
                    all_ranges.extend(blinks);
                    all_ranges.extend(muscle);
                }
                
                // 排序并合并重叠区间
                all_ranges.sort_by_key(|&(s, _)| s);
                let merged = merge_ranges(&all_ranges);
                
                // 应用伪影消除
                reject_artifacts(&current, &merged)
            }
        };
    }
    
    Ok(current)
}
```

### 3.4 区间合并算法

```rust
fn merge_ranges(ranges: &[(usize, usize)]) -> Vec<(usize, usize)> {
    if ranges.is_empty() {
        return Vec::new();
    }
    
    let mut merged = Vec::new();
    let (mut cur_start, mut cur_end) = ranges[0];
    
    for &(s, e) in &ranges[1..] {
        if s <= cur_end {
            // 重叠或相邻，扩展当前区间
            cur_end = cur_end.max(e);
        } else {
            // 不重叠，保存当前区间并开始新区间
            merged.push((cur_start, cur_end));
            cur_start = s;
            cur_end = e;
        }
    }
    merged.push((cur_start, cur_end));
    
    merged
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `NotchFilter` | `crate::filter` | 陷波滤波 |
| `BandpassFilter` | `crate::filter` | 带通滤波 |
| `SignalProcessor` | `crate::filter` | 统一处理接口 |
| `detect_eye_blinks` | `crate::artifact` | 眼动检测 |
| `detect_muscle_artifact` | `crate::artifact` | 肌电检测 |
| `reject_artifacts` | `crate::artifact` | 伪影消除 |

### 4.2 外部依赖
| 依赖项 | crate | 用途 |
|--------|-------|------|
| `MultiChannelTimeSeries` | `ruv-neural-core` | 数据类型 |
| `RuvNeuralError` | `ruv-neural-core` | 错误处理 |
| `Result` | `ruv-neural-core` | 结果类型 |

### 4.3 调用方
| 调用方 | 路径 | 用途 |
|--------|------|------|
| `integration tests` | `tests/integration.rs` | 测试预处理功能 |
| `CLI pipeline` | 潜在使用 | 命令行预处理 |

### 4.4 关键代码行

**输入验证** (行 94-98):
```rust
if data.num_channels == 0 || data.num_samples == 0 {
    return Err(RuvNeuralError::Signal(
        "Cannot process empty data".into(),
    ));
}
```

**伪影区间收集** (行 127-134):
```rust
for ch in &current.data {
    let blinks = detect_eye_blinks(ch, current.sample_rate_hz);
    let muscle = detect_muscle_artifact(ch, current.sample_rate_hz);
    all_ranges.extend(blinks);
    all_ranges.extend(muscle);
}
```

**区间合并排序** (行 137-138):
```rust
all_ranges.sort_by_key(|&(s, _)| s);
let merged = merge_ranges(&all_ranges);
```

---

## 5. 依赖与外部交互

### 5.1 公共 API
```rust
impl PreprocessingPipeline {
    pub fn new(sample_rate: f64) -> Self;
    pub fn default_pipeline(sample_rate: f64) -> Self;
    pub fn add_notch(&mut self, center_hz: f64, bandwidth_hz: f64);
    pub fn add_bandpass(&mut self, low_hz: f64, high_hz: f64, order: usize);
    pub fn add_artifact_rejection(&mut self);
    pub fn process(&self, data: &MultiChannelTimeSeries) -> Result<MultiChannelTimeSeries>;
}
```

### 5.2 使用示例
```rust
use ruv_neural_signal::PreprocessingPipeline;
use ruv_neural_core::signal::MultiChannelTimeSeries;

// 创建默认管道
let pipeline = PreprocessingPipeline::default_pipeline(1000.0);

// 处理数据
let clean_data = pipeline.process(&raw_data)?;

// 或自定义管道
let mut pipeline = PreprocessingPipeline::new(1000.0);
pipeline.add_notch(60.0, 2.0);  // 60 Hz（美国标准）
pipeline.add_bandpass(0.5, 100.0, 4);
// 不添加伪影消除
let filtered = pipeline.process(&raw_data)?;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 阶段顺序固定 | 阶段按添加顺序执行，无法动态调整 | 灵活性受限 |
| 伪影检测参数固定 | 使用 artifact.rs 中的默认检测参数 | 无法针对不同数据优化 |
| 无阶段跳过机制 | 无法在处理时跳过特定阶段 | 调试/测试不便 |
| 单线程处理 | 多通道顺序处理，无并行化 | 大数据集处理慢 |

### 6.2 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 空数据 | 返回 `Err(RuvNeuralError::Signal(...))` |
| 零通道 | 同上 |
| 无阶段管道 | 返回输入数据的克隆 |
| 伪影区间重叠 | 通过 `merge_ranges` 自动合并 |

### 6.3 改进建议

#### 高优先级
1. **阶段参数化**: 允许为伪影检测配置自定义参数
   ```rust
   pub struct ArtifactConfig {
       pub blink_threshold_sigma: f64,
       pub muscle_threshold_sigma: f64,
       pub padding_ms: f64,
   }
   
   pub fn add_artifact_rejection_with_config(&mut self, config: ArtifactConfig);
   ```

2. **阶段条件执行**: 支持条件跳过
   ```rust
   pub fn process_with_options(&self, data: &MultiChannelTimeSeries, skip_artifact: bool) -> Result<...>;
   ```

3. **并行处理**: 多通道并行滤波
   ```rust
   // 使用 rayon
   let new_data: Vec<Vec<f64>> = current
       .data
       .par_iter()
       .map(|ch| filter.process(ch))
       .collect();
   ```

#### 中优先级
4. **管道序列化**: 支持管道配置保存/加载
   ```rust
   impl Serialize for PreprocessingPipeline { ... }
   ```

5. **处理进度回调**: 长数据处理时提供进度反馈
   ```rust
   pub fn process_with_callback(&self, data: ..., callback: impl Fn(f32)) -> Result<...>;
   ```

6. **阶段日志**: 记录各阶段处理统计信息
   ```rust
   pub struct ProcessingStats {
       pub stages: Vec<StageStats>,
   }
   ```

#### 低优先级
7. **动态管道**: 运行时增删阶段
8. **分支管道**: 支持条件分支（如根据信号质量选择不同路径）
9. **管道可视化**: 生成处理流程图

### 6.4 扩展建议

| 功能 | 优先级 | 说明 |
|------|--------|------|
| 参考通道校正 | 高 | 使用参考通道消除共同噪声 |
| ICA 伪影消除 | 中 | 独立成分分析伪影分离 |
| 自适应滤波 | 中 | 根据信号特性自适应调整 |
| 重采样 | 低 | 采样率转换 |

### 6.5 测试覆盖

当前测试 (行 172-252):
- `preprocessing_pipeline_processes_without_error`: 基本功能测试
- `empty_data_returns_error`: 空数据处理
- `custom_pipeline_builds_and_runs`: 自定义管道测试

**测试缺口**:
- 多阶段顺序验证
- 伪影消除效果验证
- 大内存数据处理
- 并发安全性测试

---

## 7. 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | Builder 模式清晰，流程明确 |
| 可维护性 | ★★★★☆ | 结构良好，但阶段扩展需修改 enum |
| 性能 | ★★★☆☆ | 无并行化，大数据集处理慢 |
| 健壮性 | ★★★★☆ | 输入验证完善，但参数灵活性不足 |
| 测试覆盖 | ★★★☆☆ | 基本功能覆盖，边界测试不足 |

---

## 8. 设计模式

### 8.1 Builder Pattern
```rust
let mut pipeline = PreprocessingPipeline::new(sr);
pipeline.add_notch(50.0, 2.0);
pipeline.add_bandpass(1.0, 200.0, 4);
pipeline.add_artifact_rejection();
```

### 8.2 Strategy Pattern (通过 enum)
```rust
enum PipelineStage {
    Notch(NotchFilter),       // 不同处理策略
    Bandpass(BandpassFilter),
    ArtifactRejection,
}
```

### 8.3 Pipeline Pattern
```rust
let mut current = data.clone();
for stage in &self.stages {
    current = match stage { ... };  // 顺序处理
}
```

---

*文档生成时间: 2026-04-05*
*分析器: executor=kimi; model=k2p5*
