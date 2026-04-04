# CSI Ratio (共轭乘法) 模块研究文档

## 1. 场景与职责

### 1.1 使用场景
CSI Ratio 模块实现了 WiFi 感知中的核心技术——**共轭乘法 (Conjugate Multiplication)**，主要用于：

- **硬件相位偏移消除**：消除载波频率偏移 (CFO)、采样频率偏移 (SFO) 和包检测延迟 (PDD)
- **环境变化提取**：保留仅由环境变化（人体运动）引起的相位差异
- **多天线系统**：在多天线配置中提取天线间的相对相位信息

### 1.2 核心职责
1. **共轭乘法计算**：`H_ref[k] * conj(H_target[k])`
2. **天线对矩阵构建**：为多天线系统生成所有天线对的比值矩阵
3. **幅度/相位分离**：从复数比值中提取幅度和相位信息

## 2. 功能点目的

### 2.1 `conjugate_multiply` - 共轭乘法
**目的**：计算两个天线流的 CSI 比值，消除共同相位偏移

**数学原理**：
```
H_1[k] = A1 * exp(j*(φ1 + θ))  // 天线1，含共同偏移θ
H_2[k] = A2 * exp(j*(φ2 + θ))  // 天线2，含共同偏移θ

ratio = H_1 * conj(H_2)
      = A1*A2 * exp(j*(φ1 - φ2))  // θ被消除！
```

**输入**：
- `h_ref`: 参考天线 CSI 向量 `[Complex64]`
- `h_target`: 目标天线 CSI 向量 `[Complex64]`

**输出**：`Vec<Complex64>` - 每个子载波的复数比值

### 2.2 `compute_ratio_matrix` - 比值矩阵计算
**目的**：为多天线系统计算所有天线对的比值矩阵

**算法**：
```
对于 n 个天线，生成 C(n,2) = n*(n-1)/2 个天线对
矩阵形状: (n_pairs × n_subcarriers)
```

**示例**：
- 3 天线 → 3 对 (0,1), (0,2), (1,2)
- 4 天线 → 6 对

### 2.3 `ratio_to_amplitude_phase` - 幅度相位分离
**目的**：从复数比值矩阵中提取幅度和相位

**输出**：
- `amplitude`: 每个元素的 `norm()` (模)
- `phase`: 每个元素的 `arg()` (相位角)

## 3. 具体技术实现

### 3.1 共轭乘法算法

```rust
pub fn conjugate_multiply(
    h_ref: &[Complex64],
    h_target: &[Complex64],
) -> Result<Vec<Complex64>, CsiRatioError> {
    // 1. 长度验证
    if h_ref.len() != h_target.len() {
        return Err(CsiRatioError::LengthMismatch { ... });
    }
    if h_ref.is_empty() {
        return Err(CsiRatioError::EmptyInput);
    }

    // 2. 逐元素共轭乘法
    Ok(h_ref
        .iter()
        .zip(h_target.iter())
        .map(|(r, t)| r * t.conj())  // 关键操作
        .collect())
}
```

### 3.2 比值矩阵构建

```rust
pub fn compute_ratio_matrix(csi_complex: &Array2<Complex64>) 
    -> Result<Array2<Complex64>, CsiRatioError> 
{
    let (n_ant, n_sc) = csi_complex.dim();
    
    // 至少需要 2 个天线
    if n_ant < 2 {
        return Err(CsiRatioError::InsufficientAntennas { count: n_ant });
    }

    // 计算天线对数量: C(n,2)
    let n_pairs = n_ant * (n_ant - 1) / 2;
    let mut ratio_matrix = Array2::zeros((n_pairs, n_sc));
    let mut pair_idx = 0;

    // 遍历所有天线对 (i, j) 其中 j > i
    for i in 0..n_ant {
        for j in (i + 1)..n_ant {
            let ref_row = csi_complex.row(i).to_vec();
            let target_row = csi_complex.row(j).to_vec();
            let ratio = conjugate_multiply(&ref_row, &target_row)?;
            
            // 填充矩阵行
            for (k, &val) in ratio.iter().enumerate() {
                ratio_matrix[[pair_idx, k]] = val;
            }
            pair_idx += 1;
        }
    }

    Ok(ratio_matrix)
}
```

### 3.3 幅度相位分离

```rust
pub fn ratio_to_amplitude_phase(
    ratio: &Array2<Complex64>
) -> (Array2<f64>, Array2<f64>) 
{
    let (nrows, ncols) = ratio.dim();
    let mut amplitude = Array2::zeros((nrows, ncols));
    let mut phase = Array2::zeros((nrows, ncols));

    for ((i, j), val) in ratio.indexed_iter() {
        amplitude[[i, j]] = val.norm();  // |z| = sqrt(re² + im²)
        phase[[i, j]] = val.arg();       // θ = atan2(im, re)
    }

    (amplitude, phase)
}
```

### 3.4 关键数据结构

```rust
/// CSI Ratio 错误类型
#[derive(Debug, thiserror::Error)]
pub enum CsiRatioError {
    #[error("Antenna stream length mismatch: ref={ref_len}, target={target_len}")]
    LengthMismatch { ref_len: usize, target_len: usize },

    #[error("Empty input")]
    EmptyInput,

    #[error("Need at least 2 antennas, got {count}")]
    InsufficientAntennas { count: usize },
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块位置
- **主文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/csi_ratio.rs`
- **模块导出**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/lib.rs` (第 36 行)

### 4.2 函数调用链

```
lib.rs::pub mod csi_ratio
    └── csi_ratio.rs
        ├── conjugate_multiply() (行 22-41)
        │   ├── 长度验证 (行 26-34)
        │   └── 共轭乘法 (行 36-40)
        ├── compute_ratio_matrix() (行 48-71)
        │   ├── 天线数验证 (行 50-52)
        │   ├── 矩阵分配 (行 54-55)
        │   └── 天线对循环 (行 58-68)
        └── ratio_to_amplitude_phase() (行 76-87)
            └── 逐元素 norm/arg (行 81-84)
```

### 4.3 测试覆盖

| 测试函数 | 行号 | 测试目的 |
|---------|------|---------|
| `test_conjugate_multiply_cancels_common_phase` | 108-128 | 验证 CFO 消除 |
| `test_ratio_matrix_pair_count` | 131-145 | 验证天线对数量 |
| `test_ratio_preserves_path_difference` | 148-176 | 验证路径差保留 |
| `test_single_antenna_error` | 178-187 | 单天线错误处理 |
| `test_length_mismatch` | 189-197 | 长度不匹配错误 |

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 crate | 用途 | 版本来源 |
|-----------|------|---------|
| `ndarray` | 2D 数组操作 | workspace |
| `num_complex::Complex64` | 复数运算 | workspace |
| `thiserror` | 错误处理 | workspace |

### 5.2 内部依赖

- 无直接内部 crate 依赖（纯算法模块）

### 5.3 被调用方

```rust
// lib.rs 中公开导出
pub mod csi_ratio;

// 被以下模块潜在使用：
// - phase_sanitizer.rs: 相位数据处理
// - features.rs: 特征提取
// - 上层应用代码
```

### 5.4 依赖关系图

```
csi_ratio.rs
├── ndarray (Array2)
├── num_complex (Complex64)
└── thiserror (Error derive)
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 单天线系统 | 低 | 至少需要 2 个天线才能计算比值 |
| 长度不匹配 | 低 | 输入向量长度必须一致 |
| 空输入 | 低 | 空向量会导致错误 |
| 数值精度 | 中 | Complex64 的相位计算精度限制 |

### 6.2 边界条件

1. **最小天线数**: 2
2. **天线对数量**: C(n,2) = n*(n-1)/2
3. **子载波数**: 任意正整数
4. **输出矩阵形状**: (n_pairs × n_subcarriers)

### 6.3 性能特征

- **时间复杂度**: 
  - `conjugate_multiply`: O(n_subcarriers)
  - `compute_ratio_matrix`: O(n_ant² × n_subcarriers)
- **空间复杂度**: O(n_pairs × n_subcarriers)

### 6.4 改进建议

1. **并行化优化**
   ```rust
   // 当前：顺序处理天线对
   for i in 0..n_ant {
       for j in (i + 1)..n_ant { ... }
   }
   
   // 建议：使用 rayon 并行处理
   use rayon::prelude::*;
   let pairs: Vec<_> = (0..n_ant)
       .flat_map(|i| (i+1..n_ant).map(move |j| (i, j)))
       .collect();
   pairs.par_iter().for_each(|(i, j)| { ... });
   ```

2. **内存优化**
   - 考虑使用视图而非 `to_vec()` 避免拷贝
   - 预分配 `ratio_matrix` 并直接写入

3. **功能扩展**
   ```rust
   // 添加加权共轭乘法
   pub fn weighted_conjugate_multiply(
       h_ref: &[Complex64],
       h_target: &[Complex64],
       weights: &[f64],
   ) -> Result<Vec<Complex64>, CsiRatioError>;
   
   // 添加信噪比估计
   pub fn estimate_snr_from_ratio(
       ratio: &[Complex64]
   ) -> f64;
   ```

4. **数值稳定性**
   - 添加对极小幅度值的检测和处理
   - 考虑使用 `Complex32` 选项减少内存占用

5. **API 增强**
   ```rust
   // 添加迭代器风格 API
   pub struct CsiRatioIter<'a> {
       csi: &'a Array2<Complex64>,
       current_pair: (usize, usize),
   }
   
   impl<'a> Iterator for CsiRatioIter<'a> {
       type Item = (usize, usize, Vec<Complex64>);
       // ...
   }
   ```

### 6.5 参考论文

- **SpotFi**: "Decimeter Level Localization Using WiFi" (SIGCOMM 2015)
  - 首次提出使用 CSI 比值进行精确定位
  
- **IndoTrack**: "Device-Free Indoor Human Tracking" (MobiCom 2017)
  - 应用 CSI 比值进行无设备人体跟踪

### 6.6 与原始论文的对应

| 论文概念 | 本模块实现 | 位置 |
|---------|-----------|------|
| Equation (3) in SpotFi | `conjugate_multiply` | 行 22-41 |
| Antenna Pair Processing | `compute_ratio_matrix` | 行 48-71 |
| Phase Sanitization | `ratio_to_amplitude_phase` | 行 76-87 |
