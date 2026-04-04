# Hampel Filter (汉佩尔滤波器) 模块研究文档

## 1. 场景与职责

### 1.1 使用场景
Hampel Filter 模块实现了鲁棒的异常值检测和去除算法，主要用于：

- **CSI 数据清洗**：去除 WiFi 信号采集过程中的突发噪声和异常值
- **相位数据预处理**：在相位解缠绕前去除异常相位跳变
- **传感器数据滤波**：处理其他类型的传感器时间序列数据
- **运动检测前处理**：提高人体检测的准确性

### 1.2 核心优势
相比传统的 Z-score 方法，Hampel Filter 的优势：
- **抗污染性强**：可抵抗高达 50% 的数据污染
- **鲁棒统计量**：使用中位数和 MAD 而非均值和标准差
- **自适应阈值**：基于局部统计特性动态调整

### 1.3 核心职责
1. **局部异常值检测**：基于滑动窗口的中位数和 MAD
2. **异常值替换**：用局部中位数替换检测到的异常值
3. **2D 数据支持**：支持多天线 CSI 数据的逐行处理

## 2. 功能点目的

### 2.1 `hampel_filter` - 一维 Hampel 滤波
**目的**：对一维信号应用 Hampel 滤波器

**算法**：
```
对于每个样本 i:
    1. 提取窗口: [i-half_window, i+half_window]
    2. 计算窗口中位数: med
    3. 计算 MAD: median(|x - med|)
    4. 估计 σ: σ_est = MAD_SCALE × MAD (1.4826)
    5. 判断异常: |x[i] - med| > threshold × σ_est
    6. 如果是异常: 替换为 med
```

**输入**：
- `signal`: 一维信号切片
- `config`: HampelConfig { half_window, threshold }

**输出**：`HampelResult` 包含：
- `filtered`: 滤波后的信号
- `outlier_indices`: 异常值索引列表
- `medians`: 每个位置的局部中位数
- `sigma_estimates`: 每个位置的局部 σ 估计

### 2.2 `hampel_filter_2d` - 二维 Hampel 滤波
**目的**：对 2D 数组的每一行应用 Hampel 滤波

**应用场景**：
- 多天线 CSI 数据：每行代表一个天线的子载波数据
- 时频数据：每行代表一个频率 bin 的时间序列

### 2.3 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| half_window | 3 | 半窗口大小，总窗口 = 2×half_window + 1 |
| threshold | 3.0 | 异常判断阈值（单位：σ_est）|

**MAD_SCALE 常数**：
```rust
const MAD_SCALE: f64 = 1.4826;
// 对于正态分布: MAD ≈ 0.6745 × σ
// 因此: σ ≈ MAD / 0.6745 ≈ 1.4826 × MAD
```

## 3. 具体技术实现

### 3.1 核心滤波算法

```rust
pub fn hampel_filter(
    signal: &[f64], 
    config: &HampelConfig
) -> Result<HampelResult, HampelError> {
    // 1. 输入验证
    if signal.is_empty() {
        return Err(HampelError::EmptySignal);
    }
    if config.half_window == 0 {
        return Err(HampelError::InvalidWindow);
    }

    let n = signal.len();
    let mut filtered = signal.to_vec();
    let mut outlier_indices = Vec::new();
    let mut medians = Vec::with_capacity(n);
    let mut sigma_estimates = Vec::with_capacity(n);

    // 2. 对每个样本应用局部滤波
    for i in 0..n {
        // 提取局部窗口
        let start = i.saturating_sub(config.half_window);
        let end = (i + config.half_window + 1).min(n);
        let window: Vec<f64> = signal[start..end].to_vec();

        // 计算局部统计量
        let med = median(&window);
        let mad = median_absolute_deviation(&window, med);
        let sigma = MAD_SCALE * mad;

        medians.push(med);
        sigma_estimates.push(sigma);

        // 异常值判断
        let deviation = (signal[i] - med).abs();
        let is_outlier = if sigma > 1e-15 {
            deviation > config.threshold * sigma
        } else {
            // 零 MAD 情况：任何非零偏离都是异常
            deviation > 1e-15
        };

        if is_outlier {
            filtered[i] = med;  // 替换为中位数
            outlier_indices.push(i);
        }
    }

    Ok(HampelResult {
        filtered,
        outlier_indices,
        medians,
        sigma_estimates,
    })
}
```

### 3.2 中位数计算

```rust
fn median(data: &[f64]) -> f64 {
    if data.is_empty() {
        return 0.0;
    }
    
    let mut sorted = data.to_vec();
    sorted.sort_by(|a, b| a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal));
    
    let mid = sorted.len() / 2;
    if sorted.len() % 2 == 0 {
        (sorted[mid - 1] + sorted[mid]) / 2.0  // 偶数：中间两数平均
    } else {
        sorted[mid]  // 奇数：中间数
    }
}
```

### 3.3 MAD 计算

```rust
fn median_absolute_deviation(data: &[f64], med: f64) -> f64 {
    let deviations: Vec<f64> = data.iter()
        .map(|x| (x - med).abs())
        .collect();
    median(&deviations)
}
```

### 3.4 2D 滤波实现

```rust
pub fn hampel_filter_2d(
    data: &[Vec<f64>],
    config: &HampelConfig,
) -> Result<Vec<HampelResult>, HampelError> {
    // 对每一行应用一维 Hampel 滤波
    data.iter()
        .map(|row| hampel_filter(row, config))
        .collect()
}
```

### 3.5 关键数据结构

```rust
/// Hampel 滤波配置
#[derive(Debug, Clone)]
pub struct HampelConfig {
    pub half_window: usize,  // 半窗口大小
    pub threshold: f64,      // 阈值（单位：σ_est）
}

impl Default for HampelConfig {
    fn default() -> Self {
        Self {
            half_window: 3,   // 总窗口 = 7
            threshold: 3.0,   // 3-sigma 规则
        }
    }
}

/// Hampel 滤波结果
#[derive(Debug, Clone)]
pub struct HampelResult {
    pub filtered: Vec<f64>,         // 滤波后信号
    pub outlier_indices: Vec<usize>, // 异常值索引
    pub medians: Vec<f64>,          // 局部中位数
    pub sigma_estimates: Vec<f64>,  // 局部 σ 估计
}

/// Hampel 错误类型
#[derive(Debug, thiserror::Error)]
pub enum HampelError {
    #[error("Signal is empty")]
    EmptySignal,
    #[error("Half-window must be > 0")]
    InvalidWindow,
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块位置
- **主文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/hampel.rs`
- **模块导出**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/lib.rs` (第 39 行)

### 4.2 函数调用链

```
lib.rs::pub mod hampel
    └── hampel.rs
        ├── hampel_filter() (行 51-99)
        │   ├── 输入验证 (行 52-57)
        │   ├── 窗口提取 (行 66-68)
        │   ├── median() (行 70, 110-122)
        │   ├── median_absolute_deviation() (行 71, 125-128)
        │   └── 异常值判断与替换 (行 77-91)
        ├── hampel_filter_2d() (行 102-107)
        │   └── 对每行调用 hampel_filter()
        ├── median() (行 110-122)
        └── median_absolute_deviation() (行 125-128)
```

### 4.3 测试覆盖

| 测试函数 | 行号 | 测试目的 |
|---------|------|---------|
| `test_clean_signal_unchanged` | 144-160 | 干净信号不被修改 |
| `test_single_spike_detected` | 163-170 | 单点异常检测 |
| `test_multiple_spikes` | 173-192 | 多点异常检测 |
| `test_z_score_masking_resistance` | 195-211 | 抗 30% 污染能力 |
| `test_2d_filtering` | 214-224 | 2D 数据处理 |
| `test_median_computation` | 227-231 | 中位数计算正确性 |
| `test_empty_signal_error` | 234-239 | 空输入错误处理 |

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 crate | 用途 | 版本来源 |
|-----------|------|---------|
| `thiserror` | 错误处理 derive | workspace |

### 5.2 内部依赖

- 无直接内部 crate 依赖（纯算法模块）

### 5.3 被调用方

```rust
// lib.rs 中公开导出
pub mod hampel;

// 被以下模块潜在使用：
// - phase_sanitizer.rs: 相位异常值去除
// - csi_processor.rs: CSI 数据预处理
// - 上层应用代码
```

### 5.4 依赖关系图

```
hampel.rs
└── thiserror (HampelError derive)
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 边界效应 | 中 | 窗口边缘样本的统计量基于较小窗口 |
| 排序开销 | 中 | 每次迭代都进行 O(w log w) 排序 |
| 零 MAD 处理 | 低 | 窗口内所有值相同时的特殊处理 |
| 内存分配 | 中 | 每次调用分配多个 Vec |

### 6.2 边界条件

1. **最小窗口大小**: half_window > 0（总窗口 ≥ 3）
2. **最小信号长度**: ≥ 1（但短信号效果差）
3. **阈值范围**: 理论上任意正数，典型值 3-5
4. **MAD 为零**: 窗口内所有值相同时，任何偏离都是异常

### 6.3 性能特征

- **时间复杂度**: O(n × w log w)
  - n: 信号长度
  - w: 窗口大小 (2×half_window + 1)
- **空间复杂度**: O(n + w)
  - 输出数组 + 排序缓冲区

### 6.4 改进建议

1. **快速中位数算法**
   ```rust
   // 当前：完全排序 O(w log w)
   sorted.sort_by(...);
   
   // 建议：使用快速选择 O(w)
   // 或使用双堆结构维护滑动窗口中位数 O(log w)
   use std::collections::BinaryHeap;
   
   pub struct SlidingMedian {
       max_heap: BinaryHeap<f64>,  // 下半部分
       min_heap: BinaryHeap<Reverse<f64>>,  // 上半部分
   }
   ```

2. **增量 MAD 计算**
   ```rust
   // 维护滑动窗口的统计量
   pub struct IncrementalHampel {
       window: VecDeque<f64>,
       sorted_window: BTreeMap<f64, usize>,
       running_mad: f64,
   }
   ```

3. **并行化处理**
   ```rust
   // 2D 滤波并行化
   pub fn hampel_filter_2d_par(
       data: &[Vec<f64>],
       config: &HampelConfig,
   ) -> Result<Vec<HampelResult>, HampelError> {
       use rayon::prelude::*;
       data.par_iter()
           .map(|row| hampel_filter(row, config))
           .collect()
   }
   ```

4. **流式处理支持**
   ```rust
   pub struct StreamingHampel {
       config: HampelConfig,
       buffer: VecDeque<f64>,
       // 预计算的状态...
   }
   
   impl StreamingHampel {
       pub fn process(&mut self, sample: f64) -> Option<f64> {
           // 返回滤波后的样本（窗口填满后）
       }
   }
   ```

5. **自适应阈值**
   ```rust
   // 根据全局统计动态调整阈值
   pub fn adaptive_hampel_filter(
       signal: &[f64],
       base_config: &HampelConfig,
   ) -> Result<HampelResult, HampelError> {
       let global_mad = calculate_global_mad(signal);
       let adaptive_threshold = base_config.threshold * 
           (global_mad / expected_mad_for_normal());
       // ...
   }
   ```

6. **多尺度滤波**
   ```rust
   // 使用多个窗口大小进行分层检测
   pub fn multiscale_hampel_filter(
       signal: &[f64],
       scales: &[usize],  // [3, 5, 7, 11]
   ) -> Result<HampelResult, HampelError> {
       // 综合多个尺度的检测结果
   }
   ```

7. **数值优化**
   ```rust
   // 使用小数组优化避免堆分配
   pub fn hampel_filter_small<const W: usize>(
       signal: &[f64],
       threshold: f64,
   ) -> HampelResult {
       let mut window = [0.0; W];
       // 栈上分配，无堆分配开销
   }
   ```

### 6.5 参考论文

- **Hampel (1974)**: "The Influence Curve and its Role in Robust Estimation"
  - Hampel 滤波器的理论基础
  - 提出了基于 M-估计的鲁棒统计方法

- **WiGest** (SenSys 2015): "WiGest: A Ubiquitous WiFi-based Gesture Recognition System"
  - 将 Hampel 滤波器应用于 WiFi 手势识别

- **WiDance** (MobiCom 2017): "WiDance: A Ubiquitous WiFi-based Dance Recognition System"
  - 使用 Hampel 滤波器处理舞蹈动作数据

### 6.6 与 Z-score 方法对比

| 特性 | Hampel Filter | Z-score |
|------|--------------|---------|
| 统计量 | 中位数 + MAD | 均值 + 标准差 |
| 抗污染性 | 高达 50% | < 10% |
| 计算复杂度 | O(w log w) | O(w) |
| 边界处理 | 局部统计 | 全局统计 |
| 适用场景 | 有异常值的数据 | 近似正态分布数据 |

### 6.7 配置选择指南

| 场景 | half_window | threshold | 说明 |
|------|-------------|-----------|------|
| 轻度去噪 | 2-3 | 3.0 | 保留大部分细节 |
| 中度去噪 | 5-7 | 3.0 | 平衡去噪和保真 |
| 重度去噪 | 10+ | 2.5-3.5 | 强噪声环境 |
| 突发异常检测 | 3-5 | 5.0+ | 仅检测极端异常 |
