# subcarrier_selection.rs 研究文档

## 场景与职责

本模块实现子载波敏感度选择和分区功能，是 WiFi 感知系统中提升 SNR（信噪比）的关键技术。通过选择对人体运动最敏感的子载波，可以显著改善后续特征提取和检测的性能。

**核心场景：**
- WiFi 手势识别中的敏感子载波选择
- 人体存在检测的 SNR 优化
- 多子载波数据降维（从 56/64 个减少到 top-K）
- 敏感/不敏感子载波的图割分区

**技术背景：**
不同子载波对人体运动的敏感度不同，这取决于子载波频率与人体反射路径的关系。通过方差比（运动期方差 / 静止期方差）可以量化子载波敏感度。参考 WiDance (MobiCom 2017) 和 WiGest (SenSys 2015) 等经典工作。

## 功能点目的

### 1. 敏感度排序选择 (Variance Ratio Selection)
基于方差比（运动期方差 / 静止期方差）对子载波排序，选择 top-K 最敏感的子载波。

### 2. 仅方差排序选择 (Variance-Only Selection)
在线场景下，仅基于绝对方差选择子载波（无需单独的静止期数据）。

### 3. 子载波数据提取 (Data Extraction)
根据选择结果从完整 CSI 矩阵中提取选中子载波的列。

### 4. 图割分区 (MinCut Partition)
使用 `ruvector-mincut` 库将子载波分为敏感/不敏感两组，基于敏感度相似性构建图并进行最小割。

## 具体技术实现

### 核心数据结构

```rust
/// 子载波选择配置
#[derive(Debug, Clone)]
pub struct SubcarrierSelectionConfig {
    pub top_k: usize,              // 选择的子载波数量（默认 20）
    pub min_sensitivity: f64,      // 最小敏感度阈值（默认 1.5）
}

/// 子载波选择结果
#[derive(Debug, Clone)]
pub struct SubcarrierSelection {
    pub selected_indices: Vec<usize>,      // 选中的子载波索引（按敏感度降序）
    pub sensitivity_scores: Vec<f64>,      // 所有子载波的敏感度分数
    pub selected_data: Option<Array2<f64>>, // 可选的筛选后数据
}
```

### 敏感度计算与选择

#### 方差比敏感度
```rust
pub fn select_sensitive_subcarriers(
    motion_data: &Array2<f64>,   // 运动期 CSI 幅度 (samples x subcarriers)
    static_data: &Array2<f64>,   // 静止期 CSI 幅度 (samples x subcarriers)
    config: &SubcarrierSelectionConfig,
) -> Result<SubcarrierSelection, SelectionError> {
    // 验证子载波数量一致
    if n_sc_motion != n_sc_static { ... }
    
    for k in 0..n_sc {
        let motion_var = column_variance(motion_data, k);
        let static_var = column_variance(static_data, k);
        let sensitivity = motion_var / (static_var + 1e-12);  // 方差比
        scores.push(sensitivity);
    }
    
    // 按敏感度降序排序
    ranked.sort_by(|a, b| b.1.partial_cmp(&a.1).unwrap_or(Equal));
    
    // 选择 top-K 且超过阈值的子载波
    let selected: Vec<usize> = ranked
        .iter()
        .filter(|(_, score)| *score >= config.min_sensitivity)
        .take(config.top_k)
        .map(|(idx, _)| *idx)
        .collect();
}
```

#### 列方差计算
```rust
fn column_variance(data: &Array2<f64>, col: usize) -> f64 {
    let n = data.nrows() as f64;
    if n < 2.0 { return 0.0; }
    
    let col_data = data.column(col);
    let mean: f64 = col_data.sum() / n;
    col_data.iter().map(|x| (x - mean).powi(2)).sum::<f64>() / (n - 1.0)
}
```

### 数据提取

```rust
pub fn extract_selected(
    data: &Array2<f64>,
    selection: &SubcarrierSelection,
) -> Result<Array2<f64>, SelectionError> {
    // 验证索引有效性
    for &idx in &selection.selected_indices {
        if idx >= n_sc { return Err(IndexOutOfBounds { ... }); }
    }
    
    // 提取选中列
    let mut result = Array2::zeros((n_samples, n_selected));
    for (col, &sc_idx) in selection.selected_indices.iter().enumerate() {
        for row in 0..n_samples {
            result[[row, col]] = data[[row, sc_idx]];
        }
    }
    Ok(result)
}
```

### 图割分区

```rust
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>) {
    let n = sensitivity.len();
    if n < 4 {
        // 子载波太少，全部归为敏感组
        return ((0..n).collect(), Vec::new());
    }
    
    // 构建相似性图
    // 边权重 = 1 / |sensitivity_i - sensitivity_j|
    let min_weight = 0.5_f64;
    let mut edges: Vec<(u64, u64, f64)> = Vec::new();
    
    for i in 0..n {
        for j in (i + 1)..n {
            let diff = (sensitivity[i] - sensitivity[j]).abs() as f64;
            let weight = if diff > 1e-9 { 1.0 / diff } else { 1e6_f64 };
            if weight > min_weight {
                edges.push((i as u64, j as u64, weight));
            }
        }
    }
    
    // 执行最小割
    let mc = MinCutBuilder::new()
        .exact()
        .with_edges(edges)
        .build()
        .expect("MinCutBuilder::build failed");
    let (side_a, side_b) = mc.partition();
    
    // 平均敏感度高的组为敏感组
    let mean_a = side_a.iter().map(|&i| sensitivity[i as usize]).sum::<f32>() / side_a.len() as f32;
    let mean_b = side_b.iter().map(|&i| sensitivity[i as usize]).sum::<f32>() / side_b.len() as f32;
    
    if mean_a >= mean_b {
        (side_a.into_iter().map(|x| x as usize).collect(),
         side_b.into_iter().map(|x| x as usize).collect())
    } else {
        (side_b.into_iter().map(|x| x as usize).collect(),
         side_a.into_iter().map(|x| x as usize).collect())
    }
}
```

**图割算法说明：**
- 顶点：子载波
- 边权重：敏感度相似度的倒数（差异越小，权重越大）
- 最小割将图分为两组，使得组间连接最弱
- 敏感度均值高的组标记为敏感组

## 关键代码路径与文件引用

### 核心函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `select_sensitive_subcarriers` | 49 | 基于方差比选择子载波 |
| `extract_selected` | 102 | 提取选中子载波数据 |
| `select_by_variance` | 134 | 仅基于方差选择（在线模式） |
| `column_variance` | 162 | 计算列方差 |
| `mincut_subcarrier_partition` | 183 | 图割分区 |

### 错误类型

| 错误 | 行号 | 触发条件 |
|------|------|----------|
| `SubcarrierCountMismatch` | 246 | 运动/静止数据子载波数不一致 |
| `NoSubcarriers` | 249 | 输入无子载波 |
| `NoSubcarriersSelected` | 252 | 无子载波满足选择条件 |
| `IndexOutOfBounds` | 255 | 选择索引超出范围 |

### 测试覆盖

| 测试函数 | 行号 | 测试内容 |
|----------|------|----------|
| `test_sensitive_subcarriers_ranked` | 263 | 敏感度排序验证 |
| `test_top_k_limits_output` | 288 | top-K 限制 |
| `test_min_sensitivity_filter` | 303 | 敏感度阈值过滤 |
| `test_extract_selected_columns` | 317 | 数据提取 |
| `test_variance_based_selection` | 337 | 仅方差选择 |
| `test_mismatch_error` | 354 | 错误处理 |
| `mincut_partition_separates_high_low` | 370 | 图割分区效果 |
| `mincut_partition_small_input` | 383 | 小输入处理 |

## 依赖与外部交互

### 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `ndarray::Array2` | 2D 数组存储 CSI 数据 |
| `ruvector_mincut::MinCutBuilder` | 最小割算法 |
| `thiserror` | 错误类型定义 |

### 调用方关系

```
上层应用 / CSI 处理流程
    ↓
subcarrier_selection.rs
    ├── select_sensitive_subcarriers (离线校准)
    ├── select_by_variance (在线处理)
    ├── extract_selected (数据提取)
    └── mincut_subcarrier_partition (图割分区)
        ↓
    ruvector-mincut (外部 crate)
```

### 与上游模块集成

- 输入数据通常来自 `csi_processor` 处理后的幅度数据
- 选择结果传递给 `features` 模块进行特征提取
- 或传递给 `spectrogram` 模块进行时频分析

## 风险、边界与改进建议

### 已知风险

1. **静止期数据依赖**
   - 方差比方法需要单独的静止期数据
   - 某些场景下难以获取纯净的静止期
   - **缓解**: 提供 `select_by_variance` 作为替代方案

2. **阈值选择敏感**
   - `min_sensitivity` 和 `top_k` 需要根据环境调整
   - 过小：包含不敏感子载波，引入噪声
   - 过大：丢失有用信息
   - **建议**: 提供自适应阈值算法

3. **图割计算开销**
   - 构建完全图需要 O(n^2) 条边
   - 64 子载波时约 2000 条边，计算量可接受
   - 更多子载波时可能成为瓶颈
   - **建议**: 添加边剪枝策略（仅保留 k-近邻）

4. **方差计算数值稳定性**
   - 使用 `1e-12` 作为 epsilon 避免除零
   - 极端情况下可能仍有问题
   - **建议**: 添加更鲁棒的数值处理

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 子载波数 < 2 | 方差计算返回 0.0 |
| 子载波数 < 4 | 图割全部归为敏感组 |
| 运动/静止子载波数不匹配 | 返回 `SubcarrierCountMismatch` |
| 无子载波满足阈值 | 返回空选择结果 |
| 边权重 < min_weight | 不添加该边（剪枝）|

### 改进建议

1. **自适应阈值**
   ```rust
   pub fn auto_min_sensitivity(sensitivity_scores: &[f64]) -> f64 {
       // 基于统计分布自动选择阈值
       // 例如：均值 + 0.5 标准差
   }
   ```

2. **增量更新**
   ```rust
   pub struct IncrementalSubcarrierSelector {
       variance_estimator: StreamingVariance,
   }
   
   impl IncrementalSubcarrierSelector {
       pub fn update(&mut self, sample: &[f64]);
       pub fn get_selection(&self) -> SubcarrierSelection;
   }
   ```

3. **多尺度选择**
   ```rust
   pub fn select_multiscale(
       data: &Array2<f64>,
       scales: &[usize],  // 不同时间窗口尺度
   ) -> Vec<SubcarrierSelection> {
       // 在多个时间尺度上选择，综合结果
   }
   ```

4. **与硬件归一化整合**
   - 在 `hardware_norm` 后应用子载波选择
   - 针对不同硬件类型使用不同的默认 top_k

5. **可视化支持**
   ```rust
   pub fn plot_sensitivity_distribution(&self) -> Plot;
   pub fn export_selection_mask(&self, path: &Path) -> Result<()>;
   ```

6. **在线学习**
   - 根据检测反馈动态调整子载波选择
   - 强化学习选择最优子载波组合
