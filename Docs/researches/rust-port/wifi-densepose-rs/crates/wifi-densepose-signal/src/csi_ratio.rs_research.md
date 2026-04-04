# CSI Ratio (共轭乘法) 模块研究文档

## 场景与职责

CSI Ratio 模块实现了 WiFi 感知中的核心信号处理技术——共轭乘法（Conjugate Multiplication），用于消除硬件引入的相位误差。该技术是 SpotFi、IndoTrack 等经典 WiFi 定位/跟踪系统的基础组件。

### 核心职责
1. **硬件误差消除**：通过共轭乘法消除载波频率偏移 (CFO)、采样频率偏移 (SFO) 和包检测延迟 (PDD)
2. **相位净化**：提取仅由环境变化（人体运动）引起的相位信息
3. **多天线处理**：支持多天线 CSI 数据的配对处理
4. **幅度/相位分离**：将复数比值分解为幅度和相位分量

### 应用场景
- 室内定位与跟踪
- 人体动作识别
- 呼吸/心跳监测
- 跨设备 CSI 数据标准化
- 多径环境信号分析

### 技术原理
当信号经过不同天线接收时，硬件引入的相位误差（CFO、SFO、PDD）对所有天线是共通的。通过计算：

```
ratio[k] = H_ref[k] * conj(H_target[k])
```

公共相位误差被抵消，仅保留路径差相位：

```
∠ratio = φ_ref - φ_target = 2π * d * sin(θ) / λ
```

其中 `d` 是天线间距，`θ` 是到达角， `λ` 是波长。

---

## 功能点目的

### 1. `conjugate_multiply` - 共轭乘法
**目的**：计算两个天线流之间的 CSI 比值

**数学表达**：
```
对于每个子载波 k:
ratio[k] = H_ref[k] * conj(H_target[k])

其中:
- H_ref: 参考天线 CSI (复数)
- H_target: 目标天线 CSI (复数)
- conj(): 复共轭
```

**输入**：
- `h_ref`: 参考天线 CSI 向量
- `h_target`: 目标天线 CSI 向量

**输出**：`Vec<Complex64>` - 比值向量

**错误处理**：
- `LengthMismatch`: 输入长度不匹配
- `EmptyInput`: 空输入

### 2. `compute_ratio_matrix` - 比值矩阵计算
**目的**：为多天线 CSI 数据计算所有天线对的比值矩阵

**算法**：
```
对于 n 个天线，生成 C(n,2) = n*(n-1)/2 个配对
配对顺序: (0,1), (0,2), ..., (0,n-1), (1,2), (1,3), ..., (n-2,n-1)
```

**输入**：`csi_complex` - (n_antennas × n_subcarriers) 复数矩阵

**输出**：`Array2<Complex64>` - (n_pairs × n_subcarriers) 比值矩阵

**约束**：至少需要 2 个天线

### 3. `ratio_to_amplitude_phase` - 幅度相位分离
**目的**：将复数比值矩阵分解为幅度和相位两个实数矩阵

**计算**：
```
amplitude[i,j] = |ratio[i,j]|
phase[i,j] = arg(ratio[i,j])  // 弧度，范围 [-π, π]
```

---

## 具体技术实现

### 关键流程：比值矩阵计算

```rust
pub fn compute_ratio_matrix(csi_complex: &Array2<Complex64>) 
    -> Result<Array2<Complex64>, CsiRatioError> 
{
    let (n_ant, n_sc) = csi_complex.dim();
    
    // 1. 验证天线数量
    if n_ant < 2 {
        return Err(CsiRatioError::InsufficientAntennas { count: n_ant });
    }
    
    // 2. 计算配对数量
    let n_pairs = n_ant * (n_ant - 1) / 2;
    let mut ratio_matrix = Array2::zeros((n_pairs, n_sc));
    let mut pair_idx = 0;
    
    // 3. 遍历所有天线对
    for i in 0..n_ant {
        for j in (i + 1)..n_ant {
            let ref_row = csi_complex.row(i).to_vec();
            let target_row = csi_complex.row(j).to_vec();
            
            // 4. 计算共轭乘法
            let ratio = conjugate_multiply(&ref_row, &target_row)?;
            
            // 5. 存储结果
            for (k, &val) in ratio.iter().enumerate() {
                ratio_matrix[[pair_idx, k]] = val;
            }
            pair_idx += 1;
        }
    }
    
    Ok(ratio_matrix)
}
```

### 技术细节

#### 1. 误差消除原理
```
假设:
H_1[k] = A1 * exp(j*(φ1 + θ_cfo + θ_sfo + θ_pdd))
H_2[k] = A2 * exp(j*(φ2 + θ_cfo + θ_sfo + θ_pdd))

共轭乘法后:
ratio = H_1 * conj(H_2) 
      = A1*A2 * exp(j*(φ1 - φ2))
      
公共误差 (θ_cfo, θ_sfo, θ_pdd) 被完全抵消
```

#### 2. 路径差相位
```
对于两个天线间距 d，信号到达角 θ:

路径差 Δd = d * sin(θ)
相位差 Δφ = 2π * Δd / λ = 2π * d * sin(θ) / λ

因此可以从相位差估计到达角:
θ = arcsin(Δφ * λ / (2π * d))
```

#### 3. 天线配对策略
```rust
// 当前实现：上三角矩阵遍历
for i in 0..n_ant {
    for j in (i + 1)..n_ant {
        // 处理配对 (i, j)
    }
}

// 生成的配对顺序 (4 天线示例):
// pair 0: (0, 1)
// pair 1: (0, 2)
// pair 2: (0, 3)
// pair 3: (1, 2)
// pair 4: (1, 3)
// pair 5: (2, 3)
```

### 数据结构

```rust
/// CSI 比值计算错误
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

---

## 关键代码路径与文件引用

### 本文件关键函数

| 函数 | 行号 | 功能 | 复杂度 |
|------|------|------|--------|
| `conjugate_multiply` | 22-41 | 两流共轭乘法 | O(n) |
| `compute_ratio_matrix` | 48-71 | 多天线比值矩阵 | O(n² × m) |
| `ratio_to_amplitude_phase` | 76-87 | 幅度相位分离 | O(n × m) |

其中 n = 子载波数, m = 配对数

### 模块导出 (lib.rs)
```rust
pub mod csi_ratio;
// 注意：当前 lib.rs 中没有 re-export csi_ratio 的公共类型
```

### 调用关系
```
csi_ratio.rs
  ├── 被 lib.rs 导出为子模块
  ├── 可能被 phase_sanitizer.rs 调用（相位处理）
  ├── 可能被 features.rs 调用（特征提取）
  └── 可能被上层定位/跟踪算法调用
```

### 测试覆盖

| 测试用例 | 行号 | 验证内容 |
|----------|------|----------|
| `test_conjugate_multiply_cancels_common_phase` | 108-128 | CFO 消除验证 |
| `test_ratio_matrix_pair_count` | 131-145 | 配对数量计算 |
| `test_ratio_preserves_path_difference` | 148-176 | 路径差相位保留 |
| `test_single_antenna_error` | 179-187 | 单天线错误处理 |
| `test_length_mismatch` | 190-197 | 长度不匹配错误 |

---

## 依赖与外部交互

### 直接依赖
| 依赖 | 用途 |
|------|------|
| `ndarray::Array2` | 二维数组存储和操作 |
| `num_complex::Complex64` | 复数类型和运算 |
| `thiserror` | 错误类型定义宏 |

### 无内部模块依赖
本模块是底层工具模块，不依赖库内其他模块，可被任何上层模块使用。

### 与外部算法的关系
```
┌─────────────────────────────────────────┐
│         上层应用 (定位/跟踪/识别)         │
├─────────────────────────────────────────┤
│  csi_ratio (本模块) - 硬件误差消除        │
├─────────────────────────────────────────┤
│  csi_processor - 数据预处理和结构化       │
├─────────────────────────────────────────┤
│  WiFi 驱动/固件 - 原始 CSI 采集           │
└─────────────────────────────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 天线顺序依赖
**风险**：`compute_ratio_matrix` 的输出顺序依赖于输入天线的顺序
**影响**：如果天线物理布局与预期不同，到达角估计会出错
**建议**：添加天线校准配置或自动检测

#### 2. 相位跳变 (Wrap-around)
**风险**：`ratio_to_amplitude_phase` 返回的相位在 [-π, π] 范围内，可能存在跳变
**影响**：直接使用相位进行差分会引入 2π 跳变
**建议**：调用方需要自行进行相位解卷绕（unwrap）

#### 3. 数值稳定性
**风险**：当两个天线信号幅度差异很大时，比值可能数值不稳定
**当前处理**：无特殊处理
**建议**：添加幅度平衡检查或加权机制

### 边界条件处理

| 边界条件 | 当前处理 | 评估 |
|----------|----------|------|
| 输入长度不匹配 | 返回 `LengthMismatch` 错误 | ✅ 良好 |
| 空输入 | 返回 `EmptyInput` 错误 | ✅ 良好 |
| 单天线输入 | 返回 `InsufficientAntennas` 错误 | ✅ 良好 |
| 两天线输入 | 生成 1 个配对 | ✅ 良好 |
| 大规模天线阵列 | 配对数 O(n²) 增长 | ⚠️ 需注意性能 |

### 改进建议

#### 1. 功能增强
- **加权共轭乘法**：根据 SNR 或信号质量对不同子载波加权
- **自适应天线选择**：自动选择最佳参考天线
- **多频带支持**：处理不同频段的 CSI 数据

#### 2. 性能优化
```rust
// 当前：逐个配对顺序处理
// 建议：使用 rayon 并行处理
use rayon::prelude::*;

let pairs: Vec<_> = (0..n_ant)
    .flat_map(|i| (i+1..n_ant).map(move |j| (i, j)))
    .collect();

pairs.par_iter().enumerate().for_each(|(idx, (i, j))| {
    // 并行计算每个配对
});
```

#### 3. API 改进
- 添加 `CsiRatio` 结构体封装比值结果
- 提供迭代器接口避免一次性分配大矩阵
- 支持原地计算（in-place）减少内存分配

#### 4. 校准支持
```rust
pub struct AntennaCalibration {
    pub antenna_positions: Vec<(f64, f64, f64)>, // 3D 坐标
    pub reference_antenna: usize,
    pub phase_offsets: Vec<f64>, // 固定相位偏移校准
}

impl CsiRatioConfig {
    pub fn with_calibration(cal: AntennaCalibration) -> Self { ... }
}
```

#### 5. 文档和示例
- 添加到达角估计的完整示例
- 提供多径环境下的使用建议
- 添加与 Python/NumPy 的互操作示例

### 参考论文
- **SpotFi**: "Decimeter Level Localization Using WiFi" (SIGCOMM 2015)
- **IndoTrack**: "Device-Free Indoor Human Tracking" (MobiCom 2017)
- **Widar**: 系列论文中的相位处理技术

### 测试建议

当前测试已覆盖：
- ✅ CFO 消除验证
- ✅ 配对数量计算
- ✅ 路径差相位保留
- ✅ 错误处理

建议添加：
- 大规模天线阵列性能测试
- 数值稳定性边界测试
- 与已知到达角数据的对比测试
- 多径环境下的鲁棒性测试
