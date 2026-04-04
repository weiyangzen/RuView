# test_subcarrier.rs 研究文档

## 场景与职责

`test_subcarrier.rs` 是 `wifi-densepose-train` crate 的子载波处理模块集成测试文件，负责验证 CSI (Channel State Information) 子载波的插值和选择功能。该模块处理 WiFi 信号从原始子载波数（如 MM-Fi 的 114）到模型目标子载波数（如 56）的转换，是 WiFi-DensePose 数据预处理的核心组件。

子载波处理对于 WiFi 人体姿态估计至关重要，因为：
1. 不同硬件/数据集可能产生不同数量的子载波
2. 子载波选择可以减少噪声并保留最信息丰富的频率分量
3. 插值质量直接影响模型输入信号的质量

## 功能点目的

### 1. 输出形状测试
- **目的**: 验证插值后输出数组形状正确
- **测试项**:
  - `resample_114_to_56_output_shape`: 114 → 56 下采样形状为 `[T, n_tx, n_rx, 56]`
  - `resample_56_to_114_output_shape`: 56 → 114 上采样形状为 `[8, 2, 2, 114]`

### 2. 恒等变换测试
- **目的**: 验证相同子载波数时返回原数组
- **测试项**:
  - `identity_resample_56_to_56_preserves_values`: 56 → 56 保持值不变（epsilon < 1e-5）

### 3. 线性插值正确性测试
- **目的**: 验证线性插值数学正确性
- **测试项**:
  - `monotone_input_interpolates_linearly`: 单调输入线性插值正确
  - `monotone_downsample_interpolates_linearly`: 下采样线性插值正确

### 4. 边界值保持测试
- **目的**: 验证插值保持端点值
- **测试项**:
  - `boundary_first_subcarrier_preserved_on_downsample`: 下采样保持首子载波
  - `boundary_last_subcarrier_preserved_on_downsample`: 下采样保持末子载波
  - `boundary_endpoints_preserved_on_upsample`: 上采样保持两端点

### 5. 确定性验证
- **目的**: 确保插值完全确定（无随机性）
- **测试项**:
  - `resample_is_deterministic`: 相同输入产生位相同输出
  - `compute_interp_weights_is_deterministic`: 权重计算确定性

### 6. 权重计算属性测试
- **目的**: 验证插值权重计算正确
- **测试项**:
  - `compute_interp_weights_identity_case`: 恒等情况下 i0=i1=k, frac=0
  - `compute_interp_weights_correct_length`: 权重向量长度等于目标子载波数
  - `compute_interp_weights_frac_in_unit_interval`: 分数权重在 [0, 1] 范围内
  - `compute_interp_weights_indices_in_bounds`: 索引在源数组范围内

### 7. 方差-based 子载波选择测试
- **目的**: 验证基于方差的子载波选择
- **测试项**:
  - `select_subcarriers_returns_k_indices`: 返回恰好 k 个索引
  - `select_subcarriers_indices_are_sorted_ascending`: 索引升序排列
  - `select_subcarriers_indices_are_valid`: 所有索引在有效范围内
  - `select_subcarriers_prefers_high_variance`: 优先选择高方差子载波

## 具体技术实现

### 关键流程

```rust
// 子载波插值
let out = interpolate_subcarriers(&arr, target_sc);
// 输入: [T, n_tx, n_rx, src_sc]
// 输出: [T, n_tx, n_rx, target_sc]

// 权重计算
let weights = compute_interp_weights(src_sc, target_sc);
// 返回: Vec<(usize, usize, f32)> = (i0, i1, frac)
// 输出[k] = src[i0] * (1 - frac) + src[i1] * frac

// 方差-based 选择
let selected = select_subcarriers_by_variance(&arr, k);
// 返回: Vec<usize>，包含方差最高的 k 个子载波索引
```

### 数据结构

**输入数组**:
```rust
// 4D CSI 数组: [Time, TX_antennas, RX_antennas, Subcarriers]
let arr: Array4<f32> = Array4::from_shape_fn((t, n_tx, n_rx, src_sc), |...| ...);
```

**插值权重**:
```rust
// (源索引0, 源索引1, 插值分数)
pub fn compute_interp_weights(src_sc: usize, target_sc: usize) 
    -> Vec<(usize, usize, f32)>
```

### 插值算法

**线性插值**:
```rust
pub fn interpolate_subcarriers(arr: &Array4<f32>, target_sc: usize) -> Array4<f32> {
    if n_sc == target_sc {
        return arr.clone();  // 恒等变换
    }
    
    let weights = compute_interp_weights(n_sc, target_sc);
    
    for t in 0..n_t {
        for tx in 0..n_tx {
            for rx in 0..n_rx {
                let src = arr.slice(s![t, tx, rx, ..]);
                for (k, &(i0, i1, w)) in weights.iter().enumerate() {
                    out[[t, tx, rx, k]] = src[i0] * (1.0 - w) + src[i1] * w;
                }
            }
        }
    }
}
```

**权重计算**:
```rust
pub fn compute_interp_weights(src_sc: usize, target_sc: usize) 
    -> Vec<(usize, usize, f32)> 
{
    for k in 0..target_sc {
        // 将目标索引映射到源数组的连续位置
        // 端点保持: 0 -> 0, (target_sc-1) -> (src_sc-1)
        let pos = k as f32 * (src_sc - 1) as f32 / (target_sc - 1) as f32;
        
        let i0 = pos.floor() as usize;
        let i1 = pos.ceil() as usize;
        let frac = pos - pos.floor();
        
        weights.push((i0, i1, frac));
    }
}
```

**方差-based 选择**:
```rust
pub fn select_subcarriers_by_variance(arr: &Array4<f32>, k: usize) -> Vec<usize> {
    let n_sc = arr.shape()[3];
    let total_elems = shape[0] * shape[1] * shape[2];
    
    // 计算每个子载波的均值
    let mut means = vec![0.0f64; n_sc];
    for sc in 0..n_sc {
        let col = arr.slice(s![.., .., .., sc]);
        means[sc] = col.iter().map(|&v| v as f64).sum::<f64>() / total_elems as f64;
    }
    
    // 计算每个子载波的方差
    let mut variances = vec![0.0f64; n_sc];
    for sc in 0..n_sc {
        let col = arr.slice(s![.., .., .., sc]);
        variances[sc] = col.iter()
            .map(|&v| (v as f64 - means[sc]).powi(2))
            .sum::<f64>() / total_elems as f64;
    }
    
    // 按方差降序排序，取前 k 个
    let mut ranked: Vec<usize> = (0..n_sc).collect();
    ranked.sort_by(|&a, &b| variances[b].partial_cmp(&variances[a]).unwrap());
    
    let mut selected: Vec<usize> = ranked[..k].to_vec();
    selected.sort_unstable();  // 升序排列输出
    selected
}
```

### 稀疏插值（备用）

```rust
pub fn interpolate_subcarriers_sparse(arr: &Array4<f32>, target_sc: usize) -> Array4<f32> {
    // 使用 ruvector_solver 的 NeumannSolver
    // 基于高斯基函数的稀疏正则化最小二乘
    // 物理动机: 多径传播导致稀疏延迟分量
    
    // 求解: (A^T A + λI) x = A^T b
    // A: 高斯基矩阵 [src_sc, target_sc]
    // b: 源子载波值
    // x: 目标子载波值
    
    // 求解失败时回退到线性插值
}
```

## 关键代码路径与文件引用

### 被测试代码
- **`src/subcarrier.rs`**: 子载波处理模块实现
  - `interpolate_subcarriers` - 线性插值
  - `interpolate_subcarriers_sparse` - 稀疏插值
  - `compute_interp_weights` - 权重计算
  - `select_subcarriers_by_variance` - 方差-based 选择

### 测试依赖
- **`ndarray::Array4`**: 4D 数组操作
- **确定性数据生成**: 使用算术公式而非随机数

### 相关文件
```
wifi-densepose-train/
├── src/
│   ├── subcarrier.rs    # 子载波处理实现
│   ├── dataset.rs       # MmFiDataset 使用子载波插值
│   ├── lib.rs           # 模块导出
│   └── error.rs         # SubcarrierError 定义
└── tests/
    ├── test_subcarrier.rs  # 本文件
    └── ...
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `ndarray` | N 维数组操作 |
| `ruvector_solver` (可选) | 稀疏插值的 Neumann 求解器 |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `wifi_densepose_train::subcarrier::*` | 被测试的函数 |

### 被调用方
| 模块 | 用途 |
|------|------|
| `dataset::MmFiDataset` | 自动应用子载波插值 |
| `dataset::SyntheticCsiDataset` | 生成目标子载波数的合成数据 |

## 风险、边界与改进建议

### 潜在风险

1. **浮点数位级比较**
   - 风险: `to_bits()` 比较可能在不同架构上失败
   - 缓解: 使用 epsilon 比较作为后备验证

2. **稀疏插值依赖**
   - 风险: `ruvector_solver` 可能不可用或求解失败
   - 缓解: 有回退到线性插值的机制

3. **大内存分配**
   - 风险: 大数组插值可能分配大量内存
   - 缓解: 当前测试使用小数组

4. **方差计算精度**
   - 风险: 大数组方差计算可能有数值误差
   - 缓解: 使用 f64 累加

### 边界情况

1. **单个子载波**
   - 处理: `target_sc = 1` 时 `pos = 0.0`

2. **零方差**
   - 已测试: `select_subcarriers_by_variance` 在零方差时仍返回有效索引

3. **k = n_sc**
   - 未明确测试: 选择所有子载波的情况

4. **非连续数组**
   - 风险: `as_slice()` 可能 panic
   - 缓解: 使用 `unwrap_or_else` 处理

### 改进建议

1. **增加性能基准**
   ```rust
   #[bench]
   fn bench_interpolate_114_to_56(b: &mut Bencher) {
       let arr = Array4::from_shape_fn((100, 3, 3, 114), ...);
       b.iter(|| interpolate_subcarriers(&arr, 56));
   }
   ```

2. **增加数值稳定性测试**
   ```rust
   #[test]
   fn interpolate_preserves_signal_energy() {
       // 验证插值前后信号能量守恒
   }
   ```

3. **增加频域验证**
   ```rust
   #[test]
   fn interpolate_preserves_frequency_content() {
       // 使用 FFT 验证频域特性保持
   }
   ```

4. **增加稀疏插值详细测试**
   ```rust
   #[test]
   fn sparse_interpolation_vs_linear_quality() {
       // 比较稀疏插值和线性插值的质量
   }
   ```

5. **增加并发测试**
   ```rust
   #[test]
   fn interpolate_is_thread_safe() {
       // 验证多线程并发插值安全
   }
   ```

6. **增加实际数据测试**
   ```rust
   #[test]
   fn interpolate_real_mmfi_data() {
       // 使用真实 MM-Fi 数据验证插值质量
   }
   ```

### 测试覆盖率分析

| 功能 | 覆盖率 | 备注 |
|------|--------|------|
| interpolate_subcarriers | 90% | 主要场景已覆盖 |
| interpolate_subcarriers_sparse | 40% | 仅形状和恒等测试 |
| compute_interp_weights | 95% | 属性测试全面 |
| select_subcarriers_by_variance | 90% | 主要场景已覆盖 |

### 相关文档
- `src/subcarrier.rs` - 子载波处理实现
- `src/dataset.rs` - 数据集使用子载波插值
- WiFi CSI 信号处理相关文献
