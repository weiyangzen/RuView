# subcarrier.rs 深度研究文档

## 1. 场景与职责

`subcarrier.rs` 提供 **CSI（信道状态信息）子载波插值和选择**功能，解决 WiFi-DensePose 系统中不同硬件配置和信号处理需求下的频率维度对齐问题。这是数据预处理管道的关键组件，确保模型输入的一致性。

### 1.1 核心应用场景

| 场景 | 描述 |
|------|------|
| **硬件差异适配** | 不同 WiFi 芯片（Intel 5300、Atheros、ESP32）输出不同数量的子载riers |
| **MM-Fi 数据集** | 原始数据 114 子载波，模型期望 56 子载波 |
| **频带切换** | 2.4GHz 和 5GHz 频带子载波数量不同 |
| **带宽变化** | 20MHz/40MHz/80MHz 模式下的子载波数差异 |
| **特征选择** | 选择信息量最大的子载波降低计算开销 |

### 1.2 技术定位

- **输入**：原始 CSI 数组 `[T, n_tx, n_rx, n_sc_raw]`
- **输出**：对齐后的 CSI 数组 `[T, n_tx, n_rx, n_sc_target]`
- **方法**：线性插值、稀疏正则化最小二乘、方差选择
- **约束**：保持物理意义，最小化信息损失

## 2. 功能点目的

### 2.1 核心功能

| 函数 | 目的 |
|------|------|
| `interpolate_subcarriers()` | 线性插值重采样子载波 |
| `interpolate_subcarriers_sparse()` | 稀疏正则化插值（物理驱动） |
| `compute_interp_weights()` | 预计算插值权重 |
| `select_subcarriers_by_variance()` | 基于方差选择信息量最大的子载波 |

### 2.2 插值方法对比

| 方法 | 适用场景 | 优点 | 缺点 |
|------|----------|------|------|
| **线性插值** | 通用场景 | 快速、简单、确定性强 | 可能丢失频域细节 |
| **稀疏插值** | 多径环境 | 物理意义明确、抗噪声 | 计算开销大 |
| **方差选择** | 特征降维 | 保留信息量最大的子载波 | 可能丢失互补信息 |

### 2.3 典型使用流程

```
原始 CSI [T, 3, 3, 114] (MM-Fi 数据集)
    │
    ▼
interpolate_subcarriers(target=56)
    │
    ▼
对齐 CSI [T, 3, 3, 56] (模型期望)
```

## 3. 具体技术实现

### 3.1 线性插值

**核心算法**（行42-77）：
```rust
pub fn interpolate_subcarriers(arr: &Array4<f32>, target_sc: usize) -> Array4<f32> {
    assert!(target_sc > 0, "target_sc must be > 0");
    
    let shape = arr.shape();
    let (n_t, n_tx, n_rx, n_sc) = (shape[0], shape[1], shape[2], shape[3]);
    
    if n_sc == target_sc { return arr.clone(); }  // 无需插值
    
    let mut out = Array4::<f32>::zeros((n_t, n_tx, n_rx, target_sc));
    let weights = compute_interp_weights(n_sc, target_sc);  // 预计算权重
    
    for t in 0..n_t {
        for tx in 0..n_tx {
            for rx in 0..n_rx {
                let src = arr.slice(s![t, tx, rx, ..]);
                let src_slice = src.as_slice().unwrap();
                
                for (k, &(i0, i1, w)) in weights.iter().enumerate() {
                    // 线性插值: v = src[i0] * (1-w) + src[i1] * w
                    let v = src_slice[i0] * (1.0 - w) + src_slice[i1] * w;
                    out[[t, tx, rx, k]] = v;
                }
            }
        }
    }
    out
}
```

**权重计算**（行97-121）：
```rust
pub fn compute_interp_weights(src_sc: usize, target_sc: usize) -> Vec<(usize, usize, f32)> {
    let mut weights = Vec::with_capacity(target_sc);
    
    for k in 0..target_sc {
        // 将目标索引映射到源数组的连续位置
        // 保持端点对齐: 0→0, (target-1)→(src-1)
        let pos = if target_sc == 1 {
            0.0f32
        } else {
            k as f32 * (src_sc - 1) as f32 / (target_sc - 1) as f32
        };
        
        let i0 = (pos.floor() as usize).min(src_sc - 1);
        let i1 = (pos.ceil() as usize).min(src_sc - 1);
        let frac = pos - pos.floor();
        
        weights.push((i0, i1, frac));
    }
    weights
}
```

**端点保持特性**：
- 输入索引 0 总是映射到输出索引 0
- 输入最后一个索引总是映射到输出最后一个索引
- 中间点均匀分布

### 3.2 稀疏正则化插值

**物理模型**（行146-250）：

基于多径传播模型，CSI 频谱可表示为稀疏高斯基函数的线性组合：
```
CSI[k] = Σᵢ αᵢ · exp(-||fₖ - τᵢ||² / σ²)
```

其中：
- `fₖ`：第 k 个子载波的归一化频率
- `τᵢ`：第 i 条路径的延迟
- `αᵢ`：路径幅度
- `σ`：高斯核宽度（默认 0.15）

**算法流程**：
1. 构建高斯基矩阵 A：`A[j, k] = exp(-(src_pos[j] - tgt_pos[k])² / σ²)`
2. 求解正则化最小二乘：`(AᵀA + λI)x = Aᵀb`
3. 使用 Neumann 级数求解器（O(√n) 迭代）
4. 失败时回退到线性插值

**关键代码**（行175-247）：
```rust
pub fn interpolate_subcarriers_sparse(arr: &Array4<f32>, target_sc: usize) -> Array4<f32> {
    // 构建 AᵀA + λI 系统
    let lambda = 0.1_f32;  // 正则化系数
    let mut ata_coo: Vec<(usize, usize, f32)> = Vec::new();
    
    // 计算 AᵀA
    for j in 0..n_sc {
        for k1 in 0..target_sc {
            let diff1 = src_pos[j] - tgt_pos[k1];
            let a_jk1 = (-diff1 * diff1 / sigma_sq).exp();
            if a_jk1 < threshold { continue; }
            for k2 in 0..target_sc {
                // AᵀA[k1, k2] = Σⱼ A[j, k1] · A[j, k2]
                ata[k1][k2] += a_jk1 * a_jk2;
            }
        }
    }
    
    // 使用 NeumannSolver 求解
    let normal_matrix = CsrMatrix::<f32>::from_coo(target_sc, target_sc, ata_coo);
    let solver = NeumannSolver::new(1e-5, 500);
    
    match solver.solve(&normal_matrix, &atb) {
        Ok(result) => { /* 使用解 */ }
        Err(_) => { /* 回退到线性插值 */ }
    }
}
```

### 3.3 方差选择

**算法原理**（行274-309）：

基于假设：信息量大的子载波在时间维度上变化更大（方差更高）。

```rust
pub fn select_subcarriers_by_variance(arr: &Array4<f32>, k: usize) -> Vec<usize> {
    let n_sc = arr.shape()[3];
    let total_elems = shape[0] * shape[1] * shape[2];
    
    // 1. 计算每个子载波的均值
    let mut means = vec![0.0f64; n_sc];
    for sc in 0..n_sc {
        let col = arr.slice(s![.., .., .., sc]);
        means[sc] = col.iter().map(|&v| v as f64).sum::<f64>() / total_elems as f64;
    }
    
    // 2. 计算每个子载波的方差
    let mut variances = vec![0.0f64; n_sc];
    for sc in 0..n_sc {
        let col = arr.slice(s![.., .., .., sc]);
        let mean = means[sc];
        variances[sc] = col.iter()
            .map(|&v| (v as f64 - mean).powi(2))
            .sum::<f64>() / total_elems as f64;
    }
    
    // 3. 按方差降序排序，取前 k 个
    let mut ranked: Vec<usize> = (0..n_sc).collect();
    ranked.sort_by(|&a, &b| variances[b].partial_cmp(&variances[a]).unwrap());
    
    // 4. 返回升序排列的索引（规范表示）
    let mut selected: Vec<usize> = ranked[..k].to_vec();
    selected.sort_unstable();
    selected
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
subcarrier.rs
├── interpolate_subcarriers()           // 行42-77
├── compute_interp_weights()            // 行97-121
├── interpolate_subcarriers_sparse()    // 行146-250
│   ├── 构建高斯基矩阵
│   ├── 构建 AᵀA + λI 系统
│   ├── NeumannSolver 求解
│   └── 线性插值回退
├── select_subcarriers_by_variance()    // 行274-309
└── 单元测试                            // 行315-414
```

### 4.2 关键代码位置

| 功能 | 行号范围 |
|------|----------|
| 线性插值函数 | 42-77 |
| 权重计算函数 | 97-121 |
| 稀疏插值函数 | 146-250 |
| 方差选择函数 | 274-309 |
| 单元测试 | 315-414 |

### 4.3 外部依赖

| crate | 用途 |
|-------|------|
| `ndarray` | 多维数组操作 |
| `ruvector_solver` | Neumann 级数求解器（稀疏系统） |
| `ruvector_solver::types::CsrMatrix` | 压缩稀疏行矩阵格式 |

## 5. 依赖与外部交互

### 5.1 与 dataset.rs 的集成

```rust
// dataset.rs 中的使用（行469-480）
let amplitude = if n_sc != self.target_subcarriers {
    interpolate_subcarriers(&amp_window, self.target_subcarriers)
} else {
    amp_window
};

let phase = if phase_window.dim().3 != self.target_subcarriers {
    interpolate_subcarriers(&phase_window, self.target_subcarriers)
} else {
    phase_window
};
```

**集成点**：
- `MmFiDataset::get()` 在加载样本时自动进行子载波插值
- 基于配置 `target_subcarriers` 决定是否需要插值
- 幅度和相位分别处理

### 5.2 与 config.rs 的关系

```rust
// config.rs（行241-245）
pub fn needs_subcarrier_interp(&self) -> bool {
    self.native_subcarriers != self.num_subcarriers
}
```

配置参数：
- `native_subcarriers`：原始数据子载波数（如 MM-Fi 的 114）
- `num_subcarriers`：模型期望子载波数（默认 56）

### 5.3 数据流

```
原始 CSI 数据 [T, tx, rx, 114]
    │
    ▼
┌─────────────────────────────────┐
│  interpolate_subcarriers(56)    │
│  - 计算插值权重                 │
│  - 对每个 (t, tx, rx) 应用插值  │
└─────────────────────────────────┘
    │
    ▼
对齐 CSI [T, tx, rx, 56]
    │
    ▼
输入到 WiFiDensePoseModel
```

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **信息损失** | 插值可能平滑掉重要的频域特征 | 模型性能下降 |
| **物理意义** | 线性插值不考虑无线信道物理特性 | 插值结果可能不符合物理规律 |
| **计算开销** | 稀疏插值计算量大 | 数据加载成为瓶颈 |
| **端点效应** | 边缘子载波插值精度较低 | 边界信息损失 |

### 6.2 边界条件

1. **极端子载波数**：
   - `target_sc = 1`：所有输出相同（均值）
   - `target_sc = src_sc`：直接克隆，无插值
   - `target_sc > src_sc`：上采样
   - `target_sc < src_sc`：下采样

2. **稀疏插值失败**：
   - 矩阵奇异时 Neumann 求解器可能失败
   - 已实现回退到线性插值

3. **方差选择边界**：
   - `k = 0`：panic（断言失败）
   - `k = n_sc`：返回所有索引
   - 所有方差相同：任意选择 k 个

### 6.3 改进建议

**高优先级**：
1. **频域感知插值**：使用 FFT -based 插值保持频域特性
2. **自适应核宽度**：根据信道条件动态调整高斯核 σ
3. **批量插值**：利用 SIMD/GPU 加速大批量插值
4. **缓存机制**：缓存常用配置的插值权重

**中优先级**：
5. **物理约束插值**：引入信道模型的物理约束
6. **不确定性量化**：输出插值置信度
7. **多尺度插值**：结合不同尺度的插值结果
8. **学习驱动插值**：训练神经网络进行数据驱动的插值

**低优先级**：
9. **压缩感知**：利用 CSI 稀疏性进行更高效的重建
10. **在线适应**：根据实时信道质量调整插值策略
11. **可视化工具**：展示插值前后的频谱对比

### 6.4 测试覆盖

当前测试（315-414行）覆盖：
- ✅ 恒等重采样（56→56）
- ✅ 上采样端点保持（4→8）
- ✅ 下采样端点保持（8→4）
- ✅ 权重计算恒等性
- ✅ 方差选择数量正确
- ✅ 选择结果升序排列
- ✅ 零方差情况处理
- ✅ 稀疏插值形状正确
- ✅ 稀疏插值恒等性

建议补充：
- 不同插值方法的数值精度对比
- 大规模数据性能基准测试
- 真实信道数据插值质量评估
