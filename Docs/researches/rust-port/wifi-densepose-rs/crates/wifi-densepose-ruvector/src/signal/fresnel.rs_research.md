# fresnel.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位与上下文

`fresnel.rs` 是 `wifi-densepose-ruvector` crate 中 `signal` 模块的关键组件，实现了 **ADR-017** 架构中的第4个集成点（Fresnel几何估计）。该文件负责从多子载波Fresnel振幅观测中估计发射器-人体-接收器的几何距离关系。

**在系统架构中的位置：**
```
多子载波振幅观测 → [fresnel.rs:solve_fresnel_geometry] → (d1, d2)距离估计 → 呼吸检测/定位
```

### 1.2 核心职责

1. **几何距离估计**：从多子载波观测中解算TX-body距离(d1)和body-RX距离(d2)
2. **正则化最小二乘求解**：使用Neumann级数稀疏求解器处理病态方程组
3. **约束满足**：确保估计结果满足 d1 + d2 ≈ d_total（已知总距离）

### 1.3 解决的问题

- **几何不确定性**：WiFi感知需要知道人体相对于AP的位置
- **多子载波融合**：利用不同波长子载波的不同Fresnel区域穿越特性
- **病态系统求解**：观测方程通常是欠定的，需要正则化

---

## 2. 功能点目的

### 2.1 主要功能

| 功能 | 目的 | 输入 | 输出 |
|------|------|------|------|
| `solve_fresnel_geometry` | 从多子载波观测估计几何距离 | (波长, 振幅变化)观测列表、总距离 | (d1, d2)或None |

### 2.2 物理原理

**Fresnel区域模型：**

当人体胸部在Fresnel区域边界移动时，WiFi信号的幅度会发生可预测的变化。对于给定的波长λ：

```
振幅变化 ∝ 1/λ * f(d1, d2)
```

其中d1是TX到人体的距离，d2是人体到RX的距离。

**多子载波观测：**
- 不同子载波有不同的波长（如5GHz WiFi的子载波间隔312.5kHz）
- 同一胸部位移在不同波长下产生不同的振幅变化
- 多个观测构成超定方程组，可以解算d1和d2

### 2.3 数学建模

**线性化系统：**

```
A * [d1; d2] ≈ b

其中：
A[i] = [1/λ_i, -1/λ_i]  (第i个子载波的系数)
b[i] = amplitude_variation_i / λ_i
```

**正则化正规方程：**

```
(A^T A + λI) * x = A^T b

其中λ是Tikhonov正则化参数（代码中使用0.05）
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 输入
observations: &[(f32, f32)]  // (wavelength_m, observed_amplitude_variation)
d_total: f32                // 已知的TX-RX直线距离（米）

// 中间结构
CsrMatrix<f32>              // 稀疏矩阵存储 (A^T A + λI)

// 输出
Option<(f32, f32)>          // Some((d1, d2)) 或 None（失败时）
```

### 3.2 核心算法流程

```rust
pub fn solve_fresnel_geometry(
    observations: &[(f32, f32)], 
    d_total: f32
) -> Option<(f32, f32)> {
    // 1. 观测数量检查（至少需要3个观测）
    if observations.len() < 3 {
        return None;
    }

    // 2. 计算正则化参数和中间量
    let lambda_reg = 0.05_f32;
    let sum_inv_w2: f32 = observations.iter()
        .map(|(w, _)| 1.0 / (w * w))
        .sum();

    // 3. 构建正则化2×2正规方程矩阵
    let ata = CsrMatrix::<f32>::from_coo(
        2, 2,
        vec![
            (0, 0, lambda_reg + sum_inv_w2),
            (1, 1, lambda_reg + sum_inv_w2),
        ],
    );

    // 4. 构建右端向量
    let atb = vec![
        observations.iter().map(|(w, a)| a / w).sum::<f32>(),
        -observations.iter().map(|(w, a)| a / w).sum::<f32>(),
    ];

    // 5. 使用NeumannSolver求解
    NeumannSolver::new(1e-5, 300)
        .solve(&ata, &atb)
        .ok()
        .map(|r| {
            // 6. 约束满足：限制在有效范围内
            let d1 = r.solution[0].abs().clamp(0.1, d_total - 0.1);
            let d2 = (d_total - d1).clamp(0.1, d_total - 0.1);
            (d1, d2)
        })
}
```

### 3.3 外部依赖详解

**ruvector-solver crate (v2.0.4):**

```rust
use ruvector_solver::neumann::NeumannSolver;
use ruvector_solver::types::CsrMatrix;
```

| 组件 | 用途 | 特性 |
|------|------|------|
| `NeumannSolver` | Neumann级数迭代求解器 | 适合稀疏、正定系统 |
| `CsrMatrix` | 压缩稀疏行矩阵存储 | 内存高效，适合小矩阵 |

**NeumannSolver参数：**
- `tolerance: 1e-5` — 收敛容差
- `max_iterations: 300` — 最大迭代次数

**CsrMatrix构造：**
- 使用COO（坐标列表）格式输入
- 自动转换为CSR格式存储

### 3.4 关键代码路径

```
调用链：
  外部调用者
    ↓
  solve_fresnel_geometry()
    ├── 观测数量检查 (≥3)
    ├── 计算 1/w² 的和
    ├── 构建CsrMatrix (2×2)
    ├── 构建右端向量atb
    ├── NeumannSolver::new(1e-5, 300).solve()
    └── 后处理：abs() + clamp()
          ↓
    Option<(d1, d2)>
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前文件

**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/fresnel.rs`

**关键行号：**
- 行 23-55: `solve_fresnel_geometry` 主函数
- 行 24-26: 观测数量检查（至少3个）
- 行 28: 正则化参数 λ = 0.05
- 行 29: 计算 `sum_inv_w2`
- 行 33-40: 构建CsrMatrix
- 行 42-45: 构建右端向量
- 行 47-54: 求解与后处理
- 行 51-52: 约束满足（clamp到有效范围）

### 4.2 调用方文件

| 文件 | 用途 | 调用方式 |
|------|------|----------|
| `wifi-densepose-signal/src/fresnel.rs` | 完整Fresnel模型 | 直接调用 `solve_fresnel_geometry` |
| `wifi-densepose-mat/src/localization/triangulation.rs` | 灾难定位 | 可能通过模块导入 |

**调用示例**（来自`wifi-densepose-signal/src/fresnel.rs` 行248-288）：
```rust
pub fn solve_fresnel_geometry(
    observations: &[(f32, f32)],
    d_total: f32,
) -> Option<(f32, f32)> {
    if observations.len() < 3 {
        return None;
    }
    // 使用相对正则化 λ = 0.5 * sum_inv_w2
    let lambda = 0.5 * inv_w_sq_sum;
    // ... 类似实现
}
```

### 4.3 模块导出

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/mod.rs`

```rust
pub use fresnel::solve_fresnel_geometry;
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```toml
# Cargo.toml
[dependencies]
ruvector-solver = { workspace = true }  # v2.0.4
```

### 5.2 依赖关系图

```
fresnel.rs
├── ruvector-solver (workspace)
│   ├── NeumannSolver
│   └── CsrMatrix
└── std
    └── f32 (EPSILON未直接使用)
```

### 5.3 与上游模块的交互

**输入来源：**
1. **振幅观测**：来自CSI信号处理模块的振幅变化计算
2. **波长信息**：来自硬件配置或子载波频率映射
3. **总距离d_total**：来自AP部署配置或TDoA估计

**数据流：**
```
CSI振幅数据 → 振幅变化计算 → fresnel.rs（几何求解） → (d1, d2)
                                    ↑
AP配置/TDoA ─── d_total ────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| 求解器不收敛 | 中 | NeumannSolver可能不收敛 | 返回None，调用方需处理 |
| 矩阵构建错误 | 高 | CsrMatrix::from_coo可能panic | 输入维度固定为2×2，风险低 |
| 约束违反 | 低 | d1+d2可能不等于d_total | 使用clamp强制满足 |
| 数值不稳定 | 中 | 小波长导致大系数 | 正则化参数缓解 |
| 观测质量差 | 高 | 噪声观测导致错误估计 | 依赖调用方预处理 |

### 6.2 边界条件

**已处理的边界：**
- 观测数量<3 → 返回None（行24-26）
- 求解失败 → 返回None（行49的`.ok()`）
- d1/d2越界 → 使用clamp限制（行51-52）

**未显式处理的边界：**
- 波长w=0 → 导致1/w除零
- 振幅变化为NaN/Inf → 可能传播
- d_total ≤ 0.2 → clamp后d1=d2=0.1，但约束可能不满足
- 观测列表为空 → 已处理（len<3）

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增加输入验证**
```rust
// 建议添加
if observations.iter().any(|(w, _)| *w <= 0.0) {
    return None;
}
if d_total <= 0.2 {
    return None;
}
if observations.iter().any(|(_, a)| !a.is_finite()) {
    return None;
}
```

2. **改进错误处理**
   - 当前使用`.ok()`丢弃错误信息，建议记录失败原因

#### 6.3.2 中期改进

1. **自适应正则化**
   - 当前固定λ=0.05，可考虑基于观测数量的自适应调整
   - 参考`wifi-densepose-signal/src/fresnel.rs`使用相对正则化`λ=0.5*sum_inv_w2`

2. **多解处理**
   - Fresnel模型可能有多个数学解，增加后验验证
   - 结合运动连续性约束选择最合理的解

3. **不确定性量化**
   - 返回估计的置信区间，而不仅是点估计
   - 利用求解器的残差信息

#### 6.3.3 长期改进

1. **非线性优化**
   - 当前使用线性化模型，可考虑完整的非线性最小二乘
   - 使用Levenberg-Marquardt等算法

2. **时序滤波**
   - 距离估计应随时间平滑变化
   - 集成卡尔曼滤波或粒子滤波

3. **多AP融合**
   - 单个AP对只能解算一维距离
   - 多AP配置下可解算完整2D/3D位置

### 6.4 测试覆盖分析

**现有测试**（行57-92）：
- `fresnel_d1_plus_d2_equals_d_total`: 验证d1+d2≈d_total
- `fresnel_too_few_observations_returns_none`: 验证<3观测返回None

**建议补充测试：**
1. 零波长输入的处理
2. NaN/Inf输入的处理
3. d_total边界值测试
4. 大规模观测的性能测试
5. 与解析解的对比测试（已知几何配置）

### 6.5 与参考实现的差异

与`wifi-densepose-signal/src/fresnel.rs`的差异：

| 方面 | ruvector版本 | signal版本 |
|------|-------------|-----------|
| 正则化 | 固定λ=0.05 | 相对λ=0.5*sum_inv_w2 |
| 矩阵构建 | 对角矩阵 | 完整2×2矩阵 |
| 约束 | 简单clamp | 更复杂的后处理 |

**建议：** 考虑统一两个实现，或明确各自的适用场景。

---

## 7. 相关ADR与文档

- **ADR-017**: RuVector v2.0.4 Integration — 定义了7个集成点，本文件实现第4点
- **参考文献**: FarSense (MobiCom 2019), Wi-Sleep (UbiComp 2021)

---

## 8. 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.3.0 | 当前 | 初始实现，基于ruvector-solver v2.0.4 |
