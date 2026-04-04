# phase_sanitizer.rs 研究文档

## 场景与职责

本模块提供 CSI (Channel State Information) 相位数据的清洗和预处理功能，是 WiFi 感知信号处理流程中的关键步骤。由于 WiFi 相位数据存在 2π 跳变（缠绕）、异常值和噪声等问题，必须进行清洗才能用于后续的特征提取和姿态估计。

**核心场景：**
- CSI 相位解缠绕（消除 2π 跳变）
- 异常值检测和插值修复
- 相位平滑处理
- 噪声滤波

**技术背景：**
WiFi CSI 相位测量受限于 `[-π, π]` 范围，当真实相位超出此范围时会发生缠绕（wrapping），表现为突然的 2π 跳变。此外，多径效应、硬件噪声和环境干扰会引入异常值和噪声。

## 功能点目的

### 1. 相位解缠绕 (Phase Unwrapping)
消除相位测量中的 2π 不连续性，恢复真实的连续相位变化。

支持四种解缠绕方法：
- **Standard**: 类 numpy 的标准行内解缠绕
- **Custom**: 带容差控制的自定义行内解缠绕
- **Itoh**: 2D Itoh 方法（先行后列）
- **QualityGuided**: 基于质量图的引导解缠绕

### 2. 异常值移除 (Outlier Removal)
使用 Z-Score 方法检测并移除相位异常值，通过线性插值修复。

### 3. 相位平滑 (Phase Smoothing)
使用移动平均窗口对相位数据进行平滑，减少高频噪声。

### 4. 噪声滤波 (Noise Filtering)
使用双向指数平滑（零相位滤波）去除低频噪声。

### 5. 完整清洗流水线
整合上述所有步骤，提供一键式相位清洗功能。

## 具体技术实现

### 核心数据结构

```rust
/// 解缠绕方法枚举
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum UnwrappingMethod {
    Standard,      // 标准行内解缠绕
    Custom,        // 自定义容差解缠绕
    Itoh,          // 2D Itoh 方法
    QualityGuided, // 质量引导解缠绕
}

/// 清洗器配置
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PhaseSanitizerConfig {
    pub unwrapping_method: UnwrappingMethod,
    pub outlier_threshold: f64,        // Z-Score 阈值（默认 3.0）
    pub smoothing_window: usize,       // 平滑窗口（默认 5）
    pub enable_outlier_removal: bool,  // 默认 true
    pub enable_smoothing: bool,        // 默认 true
    pub enable_noise_filtering: bool,  // 默认 false
    pub noise_threshold: f64,          // 滤波阈值（默认 0.05）
    pub phase_range: (f64, f64),       // 有效相位范围（默认 [-π, π]）
}

/// 清洗统计
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct SanitizationStatistics {
    pub total_processed: usize,
    pub outliers_removed: usize,
    pub sanitization_errors: usize,
}

/// 相位清洗器
pub struct PhaseSanitizer {
    config: PhaseSanitizerConfig,
    statistics: SanitizationStatistics,
}
```

### 相位解缠绕算法

#### 1. 标准 1D 解缠绕 (unwrap_1d)
```rust
fn unwrap_1d(data: &mut [f64]) {
    let mut correction = 0.0;
    let mut prev_wrapped = data[0];
    
    for i in 1..data.len() {
        let diff = data[i] - prev_wrapped;
        
        if diff > PI {
            correction -= 2.0 * PI;
        } else if diff < -PI {
            correction += 2.0 * PI;
        }
        
        data[i] += correction;
        prev_wrapped = data[i] - correction;  // 保持原始 wrapped 值用于下次比较
    }
}
```

**算法逻辑：**
- 遍历相位序列，计算相邻点差值
- 当差值 > π 时，说明发生正向缠绕，减 2π
- 当差值 < -π 时，说明发生负向缠绕，加 2π
- 累积修正量应用到后续所有点

#### 2. 自定义解缠绕 (unwrap_1d_custom)
```rust
fn unwrap_1d_custom(&self, data: &mut [f64]) {
    let tolerance = 0.9 * PI;  // 略小于 π 提高鲁棒性
    let mut correction = 0.0;
    
    for i in 1..data.len() {
        let diff = data[i] - data[i - 1] + correction;
        
        if diff > tolerance {
            correction -= 2.0 * PI;
        } else if diff < -tolerance {
            correction += 2.0 * PI;
        }
        
        data[i] += correction;
    }
}
```

#### 3. Itoh 2D 解缠绕
```rust
fn unwrap_itoh(&self, phase_data: &Array2<f64>) -> Result<Array2<f64>, ...> {
    // 第一步：行内解缠绕
    for i in 0..nrows {
        let mut row_data: Vec<f64> = ...;
        Self::unwrap_1d(&mut row_data);
        // 写回...
    }
    
    // 第二步：列内解缠绕
    for j in 0..ncols {
        let mut col: Vec<f64> = unwrapped.column(j).to_vec();
        Self::unwrap_1d(&mut col);
        // 写回...
    }
    
    Ok(unwrapped)
}
```

#### 4. 质量图计算
```rust
fn calculate_quality_map(&self, phase_data: &Array2<f64>) -> Array2<f64> {
    for each pixel (i, j) {
        // 计算局部相位梯度
        grad_sum = sum of |phase[i,j] - phase[neighbor]|
        count = number of valid neighbors
        
        // 质量 = 1 / (1 + 平均梯度)
        // 梯度越小（越平滑），质量越高
        quality[i,j] = 1.0 / (1.0 + grad_sum / count)
    }
}
```

### 异常值检测与修复

#### Z-Score 检测
```rust
fn detect_outliers(&mut self, phase_data: &Array2<f64>) -> Result<Array2<bool>, ...> {
    for each row i {
        let mean = row.mean();
        let std = calculate_std(&row);
        
        for each col j {
            let z_score = (phase_data[[i, j]] - mean).abs() / (std + 1e-8);
            if z_score > config.outlier_threshold {
                outlier_mask[[i, j]] = true;
                statistics.outliers_removed += 1;
            }
        }
    }
}
```

#### 线性插值修复
```rust
fn linear_interpolate(&self, x: usize, xs: &[usize], ys: &[f64]) -> f64 {
    // 找到 x 的上下界索引
    let lower_idx = ...;
    let upper_idx = ...;
    
    if lower_idx == upper_idx {
        return ys[lower_idx];
    }
    
    // 线性插值公式
    y0 + (y1 - y0) * (x as f64 - x0) / (x1 - x0)
}
```

### 平滑与滤波

#### 移动平均平滑
```rust
fn smooth_phase(&self, phase_data: &Array2<f64>) -> Result<...> {
    let window_size = if config.smoothing_window % 2 == 0 {
        config.smoothing_window + 1  // 确保奇数
    } else {
        config.smoothing_window
    };
    
    let half_window = window_size / 2;
    
    for i in 0..nrows {
        for j in half_window..ncols.saturating_sub(half_window) {
            let sum = phase_data[i, j-half_window..j+half_window].sum();
            smoothed[[i, j]] = sum / window_size as f64;
        }
    }
}
```

#### 双向指数滤波（零相位）
```rust
fn filter_noise(&self, phase_data: &Array2<f64>) -> Result<...> {
    let alpha = config.noise_threshold;  // 平滑因子
    
    for i in 0..nrows {
        // 前向传递
        for j in 1..ncols {
            filtered[[i, j]] = alpha * filtered[[i, j]] 
                             + (1.0 - alpha) * filtered[[i, j-1]];
        }
        
        // 后向传递（消除相位延迟）
        for j in (0..ncols-1).rev() {
            filtered[[i, j]] = alpha * filtered[[i, j]] 
                             + (1.0 - alpha) * filtered[[i, j+1]];
        }
    }
}
```

### 完整清洗流水线

```
输入: phase_data (Array2<f64>)
  ↓
验证: 检查空数据和范围
  ↓
解缠绕: unwrap_phase → 消除 2π 跳变
  ↓
异常值移除: remove_outliers → Z-Score 检测 + 插值
  ↓
平滑: smooth_phase → 移动平均
  ↓
噪声滤波: filter_noise → 双向指数平滑
  ↓
输出: 清洗后的 phase_data
```

## 关键代码路径与文件引用

### 核心方法

| 方法 | 行号 | 职责 |
|------|------|------|
| `PhaseSanitizer::new` | 248 | 创建清洗器（带配置验证） |
| `PhaseSanitizer::sanitize_phase` | 634 | 完整清洗流水线 |
| `unwrap_phase` | 285 | 分发到不同解缠绕方法 |
| `unwrap_standard` | 301 | 标准行内解缠绕 |
| `unwrap_itoh` | 333 | Itoh 2D 解缠绕 |
| `unwrap_quality_guided` | 359 | 质量引导解缠绕 |
| `unwrap_1d` | 420 | 核心 1D 解缠绕算法 |
| `remove_outliers` | 465 | 异常值检测与修复 |
| `smooth_phase` | 571 | 移动平均平滑 |
| `filter_noise` | 601 | 双向指数滤波 |

### 配置验证

| 验证项 | 行号 | 检查内容 |
|--------|------|----------|
| `validate` | 115 | 配置参数有效性检查 |
| outlier_threshold > 0 | 116 | Z-Score 阈值必须为正 |
| smoothing_window > 0 | 122 | 窗口大小必须为正 |
| noise_threshold ∈ (0,1) | 128 | 滤波阈值范围检查 |

### 测试覆盖

| 测试函数 | 行号 | 测试内容 |
|----------|------|----------|
| `test_config_validation` | 723 | 配置验证 |
| `test_phase_unwrapping` | 757 | 解缠绕功能 |
| `test_outlier_removal` | 779 | 异常值移除 |
| `test_phase_smoothing` | 804 | 平滑功能 |
| `test_noise_filtering` | 820 | 噪声滤波 |
| `test_complete_pipeline` | 833 | 完整流水线 |
| `test_different_unwrapping_methods` | 853 | 多种解缠绕方法 |
| `test_empty_data_handling` | 875 | 空数据处理 |
| `test_statistics` | 885 | 统计信息 |

## 依赖与外部交互

### 上游依赖
- `lib.rs`: 本模块被重新导出
- `hardware_norm.rs`: 使用了类似的 `unwrap_1d` 逻辑（存在代码重复）

### 外部 Crate
- `ndarray::Array2`: 2D 数组存储和操作
- `serde`: 配置和结果序列化
- `thiserror`: 错误类型定义

### 调用方
- CSI 处理流程中在特征提取前调用
- 可被上层应用直接调用进行相位预处理

## 风险、边界与改进建议

### 已知风险

1. **代码重复**
   - `hardware_norm.rs` 中的 `sanitize_phase` 函数与本模块功能重复
   - **建议**: 统一使用本模块的实现，`hardware_norm` 调用本模块

2. **Itoh 方法限制**
   - 当前实现是简化版，仅做行列依次解缠绕
   - 完整 Itoh 方法需要处理残差和积分
   - **建议**: 实现完整的 Itoh 算法或重命名避免混淆

3. **QualityGuided 不完整**
   - 当前仅计算质量图但未实际用于引导解缠绕顺序
   - **建议**: 实现基于优先队列的质量引导路径跟踪

4. **边界处理**
   - 平滑操作在边界处（窗口半宽范围内）不处理
   - **建议**: 添加边界镜像或填充策略

### 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 空输入 | 返回 `InvalidData` 错误 |
| 单行数据 | 解缠绕直接返回 |
| 所有值相同 | Z-Score 检测 std=0，避免除零 |
| 窗口大小为偶数 | 自动加 1 转为奇数 |
| 数据长度 < 滤波最小长度 | 直接返回原数据 |

### 改进建议

1. **算法增强**
   ```rust
   // 添加更多解缠绕方法
   pub enum UnwrappingMethod {
       // ... 现有方法
       Goldstein,      // Goldstein 分支切割法
       Flynn,          // Flynn 最小不连续法
       QualityGuidedV2, // 完整质量引导实现
   }
   ```

2. **自适应参数**
   - 根据数据特性自动选择平滑窗口大小
   - 基于噪声水平自适应调整滤波阈值

3. **性能优化**
   - 使用 SIMD 加速大规模相位数据处理
   - 并行化行列解缠绕（Itoh 方法）

4. **质量评估**
   ```rust
   // 添加清洗质量评估
   pub struct SanitizationQuality {
       pub unwrap_quality: f64,      // 解缠绕质量分数
       pub residual_discontinuities: usize,  // 残留不连续点数
       pub outlier_ratio: f64,       // 异常值比例
   }
   ```

5. **错误恢复**
   - 当前遇到错误直接返回
   - 建议添加降级模式，返回最佳 effort 结果
