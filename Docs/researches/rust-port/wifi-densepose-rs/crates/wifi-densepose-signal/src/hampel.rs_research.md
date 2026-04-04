# Hampel Filter (汉佩尔滤波器) 模块研究文档

## 场景与职责

Hampel Filter 模块实现了基于中位数绝对偏差 (MAD, Median Absolute Deviation) 的鲁棒异常值检测和去除算法。与基于均值/标准差的 Z-score 方法不同，Hampel 滤波器对异常值具有天然抗性，即使在数据被高达 50% 污染的情况下仍能正常工作。

### 核心职责
1. **鲁棒异常值检测**：使用 MAD 代替标准差，不受异常值影响
2. **局部异常值处理**：基于滑动窗口的局部统计，适应非平稳信号
3. **异常值替换**：将检测到的异常值替换为局部中位数
4. **多维信号支持**：支持 2D 数组（如多天线 CSI 数据）的逐行处理

### 应用场景
- CSI 数据中的脉冲噪声去除
- 传感器数据清洗
- 生理信号处理（ECG、呼吸信号）
- 任何存在突发异常值的时序数据

### 算法优势

| 特性 | Hampel 滤波器 | Z-score 方法 |
|------|--------------|-------------|
| 异常值抗性 | 高达 50% 污染 | 敏感（异常值影响均值） |
| 计算复杂度 | O(n log w) | O(n) |
| 分布假设 | 无 | 近似正态 |
| 局部适应 | 是（滑动窗口） | 否（全局统计） |

其中 w 为窗口大小，n 为数据长度。

---

## 功能点目的

### 1. `hampel_filter` - 一维 Hampel 滤波
**目的**：对一维信号进行异常值检测和替换

**算法流程**：
```
对于每个样本 i:
  1. 提取窗口: [i-half_window, i+half_window]
  2. 计算窗口中位数 med
  3. 计算 MAD = median(|x - med|)
  4. 估计标准差: σ = MAD_SCALE * MAD (MAD_SCALE = 1.4826)
  5. 判断异常: |x[i] - med| > threshold * σ
  6. 如果是异常: 替换为 med
```

**参数**：
| 参数 | 默认值 | 说明 |
|------|--------|------|
| `half_window` | 3 | 半窗口大小，总窗口 = 2×half_window+1 |
| `threshold` | 3.0 | 阈值（单位：估计 σ）|

**输出**：`HampelResult` 包含：
- `filtered`: 滤波后信号
- `outlier_indices`: 异常值索引
- `medians`: 每个位置的局部中位数
- `sigma_estimates`: 每个位置的局部 σ 估计

### 2. `hampel_filter_2d` - 二维 Hampel 滤波
**目的**：对 2D 数组的每一行独立应用 Hampel 滤波

**典型应用**：多天线 CSI 数据，每行代表一个天线的时序

### 3. MAD 到 σ 的转换
**目的**：将 MAD 转换为等效的标准差估计

**公式**：
```
σ = MAD_SCALE × MAD

其中 MAD_SCALE = 1.4826 = 1 / 0.6745

对于正态分布: MAD ≈ 0.6745 × σ
```

---

## 具体技术实现

### 关键流程：Hampel 滤波算法

```rust
pub fn hampel_filter(signal: &[f64], config: &HampelConfig) -> Result<HampelResult, HampelError> {
    // 1. 参数验证
    if signal.is_empty() { return Err(HampelError::EmptySignal); }
    if config.half_window == 0 { return Err(HampelError::InvalidWindow); }
    
    let n = signal.len();
    let mut filtered = signal.to_vec();
    let mut outlier_indices = Vec::new();
    let mut medians = Vec::with_capacity(n);
    let mut sigma_estimates = Vec::with_capacity(n);
    
    // 2. 滑动窗口处理
    for i in 0..n {
        // 2.1 提取窗口
        let start = i.saturating_sub(config.half_window);
        let end = (i + config.half_window + 1).min(n);
        let window: Vec<f64> = signal[start..end].to_vec();
        
        // 2.2 计算局部统计
        let med = median(&window);
        let mad = median_absolute_deviation(&window, med);
        let sigma = MAD_SCALE * mad;
        
        medians.push(med);
        sigma_estimates.push(sigma);
        
        // 2.3 异常值检测
        let deviation = (signal[i] - med).abs();
        let is_outlier = if sigma > 1e-15 {
            deviation > config.threshold * sigma
        } else {
            // 零 MAD 情况：任何非零偏差都是异常
            deviation > 1e-15
        };
        
        // 2.4 替换异常值
        if is_outlier {
            filtered[i] = med;
            outlier_indices.push(i);
        }
    }
    
    Ok(HampelResult { filtered, outlier_indices, medians, sigma_estimates })
}
```

### 技术细节

#### 1. 中位数计算
```rust
fn median(data: &[f64]) -> f64 {
    let mut sorted = data.to_vec();
    sorted.sort_by(|a, b| a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal));
    let mid = sorted.len() / 2;
    
    if sorted.len() % 2 == 0 {
        (sorted[mid - 1] + sorted[mid]) / 2.0
    } else {
        sorted[mid]
    }
}
```

**复杂度**：O(w log w)，其中 w 为窗口大小

#### 2. MAD 计算
```rust
fn median_absolute_deviation(data: &[f64], med: f64) -> f64 {
    let deviations: Vec<f64> = data.iter().map(|x| (x - med).abs()).collect();
    median(&deviations)
}
```

#### 3. 零 MAD 处理
```rust
let is_outlier = if sigma > 1e-15 {
    deviation > config.threshold * sigma
} else {
    // 窗口内所有值相同（除当前点外）
    deviation > 1e-15
};
```

**场景**：窗口内所有值相同，当前点不同
**处理**：任何非零偏差都被视为异常

### 数据结构

```rust
/// Hampel 滤波配置
pub struct HampelConfig {
    pub half_window: usize,  // 半窗口大小，默认 3
    pub threshold: f64,      // 阈值（单位 σ），默认 3.0
}

/// Hampel 滤波结果
pub struct HampelResult {
    pub filtered: Vec<f64>,           // 滤波后信号
    pub outlier_indices: Vec<usize>,  // 异常值索引
    pub medians: Vec<f64>,            // 局部中位数
    pub sigma_estimates: Vec<f64>,    // 局部 σ 估计
}

/// Hampel 滤波错误
pub enum HampelError {
    #[error("Signal is empty")]
    EmptySignal,
    #[error("Half-window must be > 0")]
    InvalidWindow,
}
```

---

## 关键代码路径与文件引用

### 本文件关键函数

| 函数 | 行号 | 功能 | 复杂度 |
|------|------|------|--------|
| `hampel_filter` | 51-99 | 一维 Hampel 滤波 | O(n × w log w) |
| `hampel_filter_2d` | 102-107 | 二维 Hampel 滤波 | O(m × n × w log w) |
| `median` | 110-122 | 中位数计算 | O(w log w) |
| `median_absolute_deviation` | 125-128 | MAD 计算 | O(w log w) |

其中 n = 信号长度, w = 窗口大小, m = 行数

### 模块导出 (lib.rs)
```rust
pub mod hampel;
// 注意：当前 lib.rs 中没有 re-export hampel 的具体类型
```

### 调用关系
```
hampel.rs
  ├── 被 lib.rs 导出为子模块
  ├── 可能被 phase_sanitizer.rs 调用（相位异常值处理）
  ├── 可能被 csi_processor.rs 调用（CSI 数据清洗）
  └── 可能被上层应用直接调用
```

---

## 依赖与外部交互

### 直接依赖
| 依赖 | 用途 |
|------|------|
| `thiserror` | 错误类型定义宏 |
| `std` 标准库 | 基础数据结构和算法 |

### 无外部算法依赖
本模块仅使用标准库，是库中最独立的模块之一。

### 使用场景示例
```rust
use wifi_densepose_signal::hampel::{hampel_filter, HampelConfig};

// CSI 时序数据（单天线单个子载波）
let csi_amplitude: Vec<f64> = vec![...];

// 配置 Hampel 滤波器
let config = HampelConfig {
    half_window: 5,   // 窗口大小 11
    threshold: 3.0,   // 3σ 阈值
};

// 应用滤波
let result = hampel_filter(&csi_amplitude, &config)?;

// 检查结果
println!("Detected {} outliers", result.outlier_indices.len());
let cleaned_signal = result.filtered;
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 计算复杂度高
**风险**：每次中位数计算需要 O(w log w) 排序
**影响**：长窗口或大信号时性能差
**当前复杂度**：O(n × w log w)
**建议**：使用快速选择算法 (QuickSelect) 降至 O(n × w)

#### 2. 内存分配频繁
**风险**：每个窗口都分配新 Vec 进行排序
**代码位置**：第 68 行 `window: Vec<f64> = signal[start..end].to_vec()`
**建议**：使用循环缓冲区或原地排序

#### 3. 窗口边界效应
**风险**：信号边界处窗口不对称，可能导致边界异常值漏检
**当前处理**：使用 `saturating_sub` 和 `min` 处理边界
**建议**：添加边界填充选项（如镜像、常数填充）

#### 4. 阈值选择敏感
**风险**：默认 threshold=3.0 可能不适合所有场景
- 过高：漏检异常值
- 过低：误检正常波动
**建议**：添加自适应阈值或基于统计的阈值选择

### 边界条件处理

| 边界条件 | 当前处理 | 评估 |
|----------|----------|------|
| 空信号 | 返回 `EmptySignal` 错误 | ✅ 良好 |
| half_window = 0 | 返回 `InvalidWindow` 错误 | ✅ 良好 |
| 单元素信号 | 窗口大小为 1，中位数即该元素 | ⚠️ 需验证 |
| 全相同值 | MAD = 0，任何偏差都是异常 | ✅ 合理 |
| NaN/Inf | 未特殊处理 | ❌ 需改进 |

### 改进建议

#### 1. 性能优化
```rust
// 当前：每次排序
fn median(data: &[f64]) -> f64 {
    let mut sorted = data.to_vec();
    sorted.sort_by(...);
    ...
}

// 建议：使用快速选择
fn median_quickselect(data: &[f64]) -> f64 {
    use std::collections::BinaryHeap;
    // 或使用 select_nth_unstable (Rust 1.49+)
    let mut data = data.to_vec();
    let mid = data.len() / 2;
    data.select_nth_unstable_by(mid, |a, b| a.partial_cmp(b).unwrap());
    data[mid]
}
```

#### 2. 增量更新
```rust
// 建议：使用双堆结构维护滑动窗口中位数
pub struct SlidingMedian {
    lower: BinaryHeap<f64>,  // 最大堆
    upper: BinaryHeap<Reverse<f64>>, // 最小堆
}

impl SlidingMedian {
    pub fn push(&mut self, val: f64) { ... }
    pub fn pop(&mut self) { ... }
    pub fn median(&self) -> f64 { ... }
}
```

#### 3. 数值稳定性
```rust
// 添加 NaN/Inf 检查
pub fn hampel_filter(signal: &[f64], config: &HampelConfig) -> Result<...> {
    if signal.iter().any(|x| x.is_nan() || x.is_infinite()) {
        return Err(HampelError::InvalidValue);
    }
    ...
}
```

#### 4. 功能增强
```rust
pub struct HampelConfig {
    pub half_window: usize,
    pub threshold: f64,
    
    // 新增
    pub boundary_mode: BoundaryMode,  // 边界处理模式
    pub replacement: ReplacementMode, // 替换策略
    pub min_window_size: usize,       // 最小窗口大小
}

pub enum BoundaryMode {
    Truncate,    // 当前行为
    Mirror,      // 镜像填充
    Constant(f64), // 常数填充
    Reflect,     // 反射填充
}

pub enum ReplacementMode {
    Median,      // 当前行为：替换为中位数
    Interpolate, // 插值替换
    Clip,        // 裁剪到阈值边界
}
```

#### 5. 并行化支持
```rust
pub fn hampel_filter_2d_parallel(
    data: &[Vec<f64>],
    config: &HampelConfig,
) -> Result<Vec<HampelResult>, HampelError> {
    use rayon::prelude::*;
    data.par_iter()
        .map(|row| hampel_filter(row, config))
        .collect()
}
```

### 测试覆盖分析

当前测试：
- ✅ 干净信号不变性
- ✅ 单尖峰检测
- ✅ 多尖峰检测
- ✅ Z-score 掩蔽抗性（50% 污染）
- ✅ 2D 滤波
- ✅ 中位数计算正确性
- ✅ 空信号错误处理

建议添加：
- NaN/Inf 处理测试
- 边界效应测试
- 大规模数据性能测试
- 与其他滤波器对比测试（Z-score, IQR）
- 实时流式处理测试

### 参考论文
- **Hampel (1974)**: "The Influence Curve and its Role in Robust Estimation"
- **WiGest (SenSys 2015)**: 使用 Hampel 滤波进行手势识别
- **WiDance (MobiCom 2017)**: 使用 Hampel 滤波进行舞蹈动作识别

### 替代算法对比

| 算法 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| Hampel | 鲁棒性强，局部适应 | 计算复杂度高 | CSI 数据，高污染 |
| Z-score | 计算简单 | 受异常值影响 | 低污染数据 |
| IQR | 鲁棒性较好 | 全局统计 | 分布未知数据 |
| Grubbs | 统计严格 | 假设正态分布 | 科学实验数据 |
| LOF | 考虑局部密度 | 计算复杂 | 多维异常检测 |
