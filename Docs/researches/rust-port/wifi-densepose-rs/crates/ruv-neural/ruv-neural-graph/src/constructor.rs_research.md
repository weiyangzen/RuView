# constructor.rs 研究文档

## 场景与职责

`constructor.rs` 是 `ruv-neural-graph` crate 的核心模块，负责从多通道神经时间序列数据构建脑连接图（Brain Connectivity Graph）。该模块实现了从原始信号到图结构的完整转换流程，支持基于滑动窗口的动态图序列生成。

**核心职责：**
1. 从预计算的连接矩阵构建脑图
2. 从原始时间序列通过滑动窗口构建图序列
3. 计算通道间的 Pearson 相关系数作为连接强度
4. 应用阈值过滤弱连接
5. 实现 `GraphConstructor` trait 供管道使用

## 功能点目的

### 1. BrainGraphConstructor 结构
配置并执行图构建的核心结构，包含：
- `parcellation`: 脑区划分数据（来自 atlas）
- `metric`: 连接度量类型（PLV、AEC、WPLI 等）
- `band`: 目标频带（Delta、Theta、Alpha 等）
- `threshold`: 边权重阈值（过滤弱连接）
- `window_duration_s`: 滑动窗口持续时间（秒）
- `window_step_s`: 滑动窗口步长（秒）

### 2. construct_from_matrix
从预计算的连接矩阵构建单张脑图：
- 输入：n×n 连接矩阵、时间戳
- 处理：遍历上三角矩阵，应用阈值过滤
- 输出：`BrainGraph` 实例

### 3. construct_sequence
从多通道时间序列构建图序列：
- 使用滑动窗口提取时间片段
- 对每个窗口计算 Pearson 相关矩阵
- 转换为脑图并收集为序列

### 4. compute_correlation_matrix
计算通道间的 Pearson 相关系数矩阵：
- 预处理：计算每通道的均值和标准差
- 计算：协方差 / (std_i × std_j)
- 处理边界：零标准差时返回 0

### 5. GraphConstructor Trait 实现
实现 `ruv_neural_core::traits::GraphConstructor`：
- 验证通道数与图谱区域数匹配
- 计算全时间范围的连接矩阵
- 返回单张脑图

## 具体技术实现

### 数据结构

```rust
pub struct BrainGraphConstructor {
    parcellation: Parcellation,
    metric: ConnectivityMetric,
    band: FrequencyBand,
    threshold: f64,
    window_duration_s: f64,
    window_step_s: f64,
}

// 构建器模式配置方法
impl BrainGraphConstructor {
    pub fn new(atlas: AtlasType, metric: ConnectivityMetric, band: FrequencyBand) -> Self
    pub fn with_threshold(mut self, threshold: f64) -> Self
    pub fn with_window_duration(mut self, duration_s: f64) -> Self
    pub fn with_window_step(mut self, step_s: f64) -> Self
}
```

### 关键流程

**矩阵到图转换流程：**
```
连接矩阵 (n×n)
    ↓
遍历上三角 (i < j)
    ↓
检查 |weight| > threshold
    ↓
创建 BrainEdge {source, target, weight, metric, band}
    ↓
封装为 BrainGraph
```

**滑动窗口流程：**
```
MultiChannelTimeSeries
    ↓
计算窗口样本数: window_samples = duration_s × sample_rate
    ↓
计算步长样本数: step_samples = step_s × sample_rate
    ↓
while offset + window_samples <= n_samples:
    提取窗口数据: data[channel][offset:offset+window_samples]
    计算相关矩阵
    构建 BrainGraph
    offset += step_samples
    ↓
返回 BrainGraphSequence
```

**Pearson 相关计算：**
```
对于每对通道 (i, j):
    mean_i = sum(ch_i) / len
    mean_j = sum(ch_j) / len
    std_i = sqrt(sum((x - mean_i)²) / len)
    std_j = sqrt(sum((x - mean_j)²) / len)
    
    if std_i == 0 or std_j == 0:
        r = 0
    else:
        cov = sum((x_i - mean_i) × (x_j - mean_j)) / len
        r = cov / (std_i × std_j)
```

### 边界处理

1. **维度不匹配**: `construct` 方法验证通道数，不匹配返回 `DimensionMismatch` 错误
2. **零标准差**: 相关计算中处理常数信号，避免除零
3. **窗口溢出**: `construct_sequence` 检查样本数是否足够，不足返回空序列
4. **矩阵边界**: `construct_from_matrix` 使用 `min()` 防止索引越界

## 关键代码路径与文件引用

### 内部依赖
- `atlas.rs`: `AtlasType`, `load_atlas()`

### 外部依赖
- `ruv_neural_core::brain::Parcellation`: 脑区划分数据
- `ruv_neural_core::error::{Result, RuvNeuralError}`: 错误处理
- `ruv_neural_core::graph::{BrainEdge, BrainGraph, BrainGraphSequence, ConnectivityMetric}`: 图类型
- `ruv_neural_core::signal::{FrequencyBand, MultiChannelTimeSeries}`: 信号类型
- `ruv_neural_core::traits::GraphConstructor`: trait 接口

### 关键代码位置
- 行 17-27: `BrainGraphConstructor` 结构定义
- 行 29-58: 构建器模式配置方法
- 行 64-94: `construct_from_matrix` 实现
- 行 101-144: `construct_sequence` 实现
- 行 147-162: `GraphConstructor` trait 实现
- 行 165-210: `compute_correlation_matrix` 实现
- 行 212-300: 单元测试

## 依赖与外部交互

### 上游调用方
- 管道系统通过 `GraphConstructor` trait 调用
- 直接调用 `construct_sequence` 进行动态分析

### 下游依赖
- `atlas.rs`: 提供图谱数据
- `ruv-neural-core/src/graph.rs`: `BrainGraph`, `BrainEdge`, `BrainGraphSequence`
- `ruv-neural-core/src/signal.rs`: `MultiChannelTimeSeries`, `FrequencyBand`
- `ruv-neural-core/src/traits.rs`: `GraphConstructor` trait

### 测试覆盖
- `identity_matrix_fully_disconnected`: 单位矩阵应产生无边图
- `ones_matrix_fully_connected`: 全1矩阵应产生完全图
- `threshold_filters_weak_edges`: 阈值过滤测试
- `construct_sequence_produces_graphs`: 滑动窗口序列生成测试

## 风险、边界与改进建议

### 当前限制

1. **单一连接度量**: 仅实现 Pearson 相关，其他度量（PLV、WPLI 等）预留但未实现
2. **无频带过滤**: 输入数据假设已滤波到目标频带，模块内不做频域处理
3. **内存效率**: 滑动窗口实现为全量矩阵计算，大数据集可能内存压力大
4. **硬编码默认值**: 窗口参数（1.0s/0.5s）为经验值，可能不适用于所有场景

### 边界条件

1. **样本不足**: 当 `n_samples < window_samples` 时返回空序列
2. **零步长**: 未显式检查，可能导致无限循环（实际使用 `while` 条件保护）
3. **非对称矩阵**: 仅读取上三角，假设输入对称
4. **浮点精度**: 阈值比较使用 `abs() > threshold`，边界值处理需小心

### 改进建议

1. **多连接度量实现**
   ```rust
   pub fn compute_plv_matrix(channels: &[&[f64]]) -> Vec<Vec<f64>>
   pub fn compute_wpli_matrix(channels: &[&[f64]]) -> Vec<Vec<f64>>
   pub fn compute_aec_matrix(channels: &[&[f64]], band: FrequencyBand) -> Vec<Vec<f64>>
   ```

2. **频带过滤集成**
   - 集成 `ruv-neural-signal` 的滤波功能
   - 在 `construct_sequence` 中自动应用带通滤波

3. **内存优化**
   - 使用流式/迭代器模式处理大时间序列
   - 支持分块处理，减少内存占用

4. **并行计算**
   - 使用 `rayon` 并行化相关矩阵计算
   - 窗口间并行处理（独立计算）

5. **配置验证**
   ```rust
   fn validate_config(&self) -> Result<()> {
       if self.window_duration_s <= 0.0 {
           return Err(RuvNeuralError::Config("window_duration must be positive".into()));
       }
       if self.window_step_s <= 0.0 {
           return Err(RuvNeuralError::Config("window_step must be positive".into()));
       }
       if self.window_step_s > self.window_duration_s {
           warn!("window_step > window_duration, gaps will exist between windows");
       }
       Ok(())
   }
   ```

6. **增量图构建**
   - 支持在线/实时图构建
   - 维护滑动窗口状态，避免重复计算

7. **连接矩阵稀疏化**
   - 支持稀疏矩阵表示（CSR/CSC）
   - 对大规模图减少内存占用
