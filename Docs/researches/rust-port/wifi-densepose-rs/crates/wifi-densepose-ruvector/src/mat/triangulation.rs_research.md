# triangulation.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/mat/triangulation.rs`
- **大小**: 4907 bytes
- **所属 crate**: `wifi-densepose-ruvector`
- **依赖 crate**: `ruvector-solver`

---

## 1. 场景与职责

### 1.1 业务场景
该模块实现**灾难救援场景**中的多 AP (Access Point) 幸存者定位功能，属于 WiFi-DensePose 项目 MAT (Mass Casualty Assessment Tool) 多AP分诊模块。在灾难现场，通过部署多个 WiFi 接入点，利用 TDoA (Time Difference of Arrival) 测量值计算幸存者的 2D 位置。

### 1.2 核心职责
- **TDoA 定位**: 基于到达时间差测量值估计幸存者位置
- **线性化求解**: 将双曲线方程线性化，转化为最小二乘问题
- **Neumann 级数求解**: 使用稀疏矩阵迭代求解器高效计算位置

### 1.3 架构定位
```
MAT Pipeline:
  Multiple APs → TDoA Measurements → triangulation.rs → Survivor Position
```

---

## 2. 功能点目的

### 2.1 solve_triangulation 函数
| 参数 | 类型 | 说明 |
|------|------|------|
| `tdoa_measurements` | `&[(usize, usize, f32)]` | (AP_i索引, AP_j索引, TDoA秒数) |
| `ap_positions` | `&[(f32, f32)]` | 每个AP的(x, y)坐标(米) |

| 返回值 | 说明 |
|--------|------|
| `Some((f32, f32))` | 估计的幸存者(x, y)位置 |
| `None` | 测量不足或求解失败 |

### 2.2 算法特点
- **复杂度 O(1)**: 无论多少AP，始终求解 2×2 系统
- **Tikhonov 正则化**: λ = 0.01，提高数值稳定性
- **参考点线性化**: 以 AP index 0 为参考点简化方程

---

## 3. 具体技术实现

### 3.1 TDoA 数学原理

#### 双曲线方程
对于 AP_i 和 AP_j，TDoA 测量满足：
```
||x - x_i|| - ||x - x_j|| = c * tdoa_ij
```

#### 线性化过程
1. 以 AP_0 为参考点
2. 平方差展开得到线性方程组
3. 构建正规方程: `(A^T A + λI) x = A^T b`

### 3.2 关键流程

#### 求解流程
```rust
pub fn solve_triangulation(
    tdoa_measurements: &[(usize, usize, f32)],
    ap_positions: &[(f32, f32)],
) -> Option<(f32, f32)> {
    // 1. 检查最少测量数
    if tdoa_measurements.len() < 3 {
        return None;
    }

    // 2. 构建 A^T A 和 A^T b
    let (x_ref, y_ref) = ap_positions[0];
    for &(i, j, tdoa) in tdoa_measurements {
        let (xi, yi) = ap_positions[i];
        let (xj, yj) = ap_positions[j];
        
        // A 的行: [xi - xj, yi - yj]
        col0.push(xi - xj);
        col1.push(yi - yj);
        
        // b 的元素: C*tdoa/2 + (xi²-xj²+yi²-yj²)/2 - x_ref*(xi-xj) - y_ref*(yi-yj)
        b.push(C * tdoa / 2.0 + ((xi*xi - xj*xj) + (yi*yi - yj*yj)) / 2.0
               - x_ref * (xi - xj) - y_ref * (yi - yj));
    }

    // 3. 计算 A^T A (2×2 矩阵)
    let a00 = lambda + col0.iter().map(|v| v * v).sum::<f32>();
    let a01 = col0.iter().zip(&col1).map(|(a, b)| a * b).sum();
    let a11 = lambda + col1.iter().map(|v| v * v).sum::<f32>();

    // 4. Neumann 级数求解
    NeumannSolver::new(1e-5, 500)
        .solve(&ata, &atb)
        .ok()
        .map(|r| (r.solution[0], r.solution[1]))
}
```

### 3.3 数据结构

#### 输入
- **TDoA 测量**: 微秒级精度的时间差
- **AP 位置**: 米级精度的 2D 坐标

#### 内部矩阵
- **ATA**: 2×2 正规矩阵 (CSR 格式)
- **ATb**: 2 维右侧向量

### 3.4 NeumannSolver 接口
```rust
// 来自 ruvector-solver crate
pub struct NeumannSolver {
    tolerance: f32,  // 1e-5
    max_iterations: usize,  // 500
}

impl NeumannSolver {
    pub fn solve(&self, matrix: &CsrMatrix<f32>, rhs: &[f32]) 
        -> Result<Solution, SolverError>;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本文件内关键路径
| 行号 | 代码 | 说明 |
|------|------|------|
| 28-76 | `solve_triangulation` | 主求解函数 |
| 32-34 | 测量数检查 | 最少 3 个 TDoA 测量 |
| 36 | 光速常量 | C = 3e8 m/s |
| 43-54 | 矩阵构建循环 | 构建 col0, col1, b |
| 56-70 | 正规方程计算 | A^T A 和 A^T b |
| 72-75 | Neumann 求解 | 迭代求解 2×2 系统 |

### 4.2 调用方 (上游)
| 文件 | 用途 |
|------|------|
| `wifi-densepose-mat/src/localization/triangulation.rs` | MAT crate 的 `solve_tdoa_triangulation` 包装 |
| `wifi-densepose-mat/src/tracking/mod.rs` | 幸存者跟踪使用定位结果 |
| `wifi-densepose-mat/src/lib.rs` | `DisasterResponse` 调用定位服务 |

### 4.3 被调用方 (下游)
| Crate | 模块 | 用途 |
|-------|------|------|
| ruvector-solver | `neumann::NeumannSolver` | 稀疏矩阵迭代求解 |
| ruvector-solver | `types::CsrMatrix` | CSR 稀疏矩阵格式 |

### 4.4 模块导出
```rust
// mat/mod.rs 行 25
pub use triangulation::solve_triangulation;
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖
```toml
[dependencies]
ruvector-solver = { workspace = true }
```

### 5.2 跨 crate 调用关系
```
wifi-densepose-mat
    └── localization/triangulation.rs
            └── solve_tdoa_triangulation() [包装函数]
                    └── wifi-densepose-ruvector
                            └── mat/triangulation.rs (本文件)
                                    └── ruvector-solver
                                            └── NeumannSolver
```

### 5.3 MAT crate 对比实现
MAT crate 提供了增强版本：
- Cramer's rule 降级方案
- 更完整的错误处理
- 结果坐标偏移修正 (`+ x_ref`, `+ y_ref`)

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 描述 | 严重程度 |
|--------|------|----------|
| 矩阵规模敏感 | NeumannSolver 要求矩阵对角线接近 1，大规模 AP 部署可能不收敛 | 高 |
| 参考点假设 | 假设 AP index 0 存在，空 ap_positions 会 panic | 高 |
| 无降级方案 | 相比 MAT crate 版本，缺少 Cramer's rule 降级 | 中 |
| 坐标偏移 | 结果未加回 x_ref/y_ref，与线性化假设不一致 | 中 |

### 6.2 边界条件

#### 最小配置
- **最少 AP 数**: 3 个（2D 定位几何要求）
- **最少 TDoA 测量**: 3 个（函数显式检查）

#### 收敛条件
- **矩阵条件数**: 接近 1 时 Neumann 级数收敛
- **AP 几何**: 避免共线部署，建议三角形/多边形布局

#### 精度限制
- **TDoA 精度**: 纳秒级误差导致分米级定位误差
- **采样率**: 建议 CSI 采样率 ≥ 1000 Hz 以保证时间分辨率

### 6.3 改进建议

1. **添加 Cramer's rule 降级**
   ```rust
   // 参考 MAT crate 实现
   if let Ok(r) = NeumannSolver::new(1e-5, 500).solve(&csr, &atb) {
       return Some((r.solution[0] + x_ref, r.solution[1] + y_ref));
   }
   
   // Cramer's rule fallback
   let det = a00 * a11 - a01 * a01;
   if det.abs() < 1e-10 { return None; }
   let x = (atb[0] * a11 - atb[1] * a01) / det;
   let y = (a00 * atb[1] - a01 * atb[0]) / det;
   Some((x + x_ref, y + y_ref))
   ```

2. **输入验证**
   ```rust
   if ap_positions.is_empty() { return None; }
   if ap_positions.len() < 2 { return None; }  // 至少参考点+1个AP
   ```

3. **几何精度因子 (GDOP)**
   ```rust
   // 添加 GDOP 计算，评估定位精度
   pub fn calculate_gdop(ap_positions: &[(f32, f32)], 
                        estimate: (f32, f32)) -> f32 {
       // 基于几何布局计算精度稀释
   }
   ```

4. **3D 定位扩展**
   ```rust
   // 支持高度估计
   pub fn solve_triangulation_3d(
       tdoa_measurements: &[(usize, usize, f32)],
       ap_positions: &[(f32, f32, f32)],  // 包含 z 坐标
   ) -> Option<(f32, f32, f32)>
   ```

5. **权重支持**
   ```rust
   // 支持加权最小二乘
   pub fn solve_triangulation_weighted(
       tdoa_measurements: &[(usize, usize, f32, f32)],  // 增加权重
       ap_positions: &[(f32, f32)],
   ) -> Option<(f32, f32)>
   ```

### 6.4 测试覆盖
- `triangulation_small_scale_layout`: 小规模 1m 网格测试，验证 5m 误差内
- `triangulation_too_few_measurements_returns_none`: 验证少于 3 个测量返回 None

### 6.5 测试注意事项
- 测试使用 1m 网格保持矩阵元素接近 1（Neumann 级数收敛条件）
- 实际部署可能需要更大尺度，需验证收敛性

### 6.6 ADR-017 合规性
本模块实现 ADR-017 架构决策记录中的 Integration 5 (TDoA Triangulation)，使用 ruvector-solver 的 NeumannSolver 实现高效稀疏矩阵求解。

### 6.7 性能特征
- **时间复杂度**: O(N) 用于构建矩阵，O(1) 用于求解（固定 2×2 系统）
- **空间复杂度**: O(N) 用于存储中间向量
- **迭代求解**: NeumannSolver 最多 500 次迭代，容差 1e-5
