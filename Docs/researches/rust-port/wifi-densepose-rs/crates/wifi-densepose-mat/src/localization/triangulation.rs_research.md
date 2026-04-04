# triangulation.rs 三角定位模块研究文档

## 场景与职责

`triangulation.rs` 是 WiFi-DensePose MAT 的**三角定位模块**，负责通过多个传感器的测量数据估计幸存者的 2D/3D 位置。这是实现幸存者定位的核心算法模块，在灾难救援场景中具有以下职责：

1. **RSSI 到距离转换**：利用对数距离路径损耗模型将信号强度转换为距离估计
2. **多传感器三角定位**：通过最小二乘法求解超定方程组，实现多传感器融合定位
3. **TOA 定位支持**：支持到达时间（Time of Arrival）测量值的定位
4. **精度评估**：计算 GDOP（几何精度因子）评估定位几何质量
5. **TDoA 高级定位**（可选）：通过 `ruvector` 特征启用基于 Neumann 级数的高性能 TDoA 求解器

该模块是定位子系统的**算法核心**，为 `LocalizationService` 提供底层的 2D 位置估计能力。

## 功能点目的

### 1. RSSI 三角定位 (`estimate_position`)
通过多个传感器的 RSSI 测量值估计目标位置：
- 将 RSSI 转换为距离（对数距离路径损耗模型）
- 筛选可用传感器（检查 `is_operational`）
- 执行最小二乘三边测量

### 2. TOA 定位 (`estimate_from_toa`)
利用信号到达时间进行定位：
- 将时间差转换为距离（光速换算）
- 支持纳秒级精度的时间测量
- 适用于同步良好的传感器网络

### 3. 最小二乘三边测量 (`trilaterate`)
核心定位算法：
- 线性化距离方程
- 构建正规方程组
- 使用 Cramer 法则求解 2×2 系统

### 4. 精度评估 (`calculate_uncertainty`, `estimate_gdop`)
量化定位结果的可靠性：
- 计算残差均方根误差（RMSE）
- 估计几何精度因子（GDOP）
- 综合评估水平/垂直误差

### 5. TDoA 三角定位 (`solve_tdoa_triangulation`)
高级到达时间差定位（需 `ruvector` 特征）：
- 线性化双曲线方程
- 使用 Neumann 级数求解器
- O(1) 复杂度（与传感器数量无关）

## 具体技术实现

### 关键数据结构

#### TriangulationConfig - 三角定位配置
```rust
pub struct TriangulationConfig {
    pub min_sensors: usize,       // 最小传感器数量，默认 3
    pub max_uncertainty: f64,     // 最大可接受不确定性（米），默认 5.0
    pub path_loss_exponent: f64,  // 路径损耗指数，默认 3.0（室内多障碍）
    pub reference_distance: f64,  // 参考距离（米），默认 1.0
    pub reference_rssi: f64,      // 参考距离处的 RSSI（dBm），默认 -30.0
    pub weighted: bool,           // 使用加权最小二乘，默认 true
}
```

**路径损耗指数选择依据**：
| 环境 | 典型 n 值 | 说明 |
|-----|----------|------|
| 自由空间 | 2.0 | 理想条件 |
| 城市室外 | 2.7-3.5 | 部分遮挡 |
| 室内视距 | 1.6-1.8 | 办公室环境 |
| 室内多障碍 | 3.0-4.0 | **本模块默认值，适合废墟环境** |
| 密集废墟 | 4.0-6.0 | 严重多径和遮挡 |

#### DistanceEstimate - 距离估计结果
```rust
pub struct DistanceEstimate {
    pub sensor_id: String,
    pub distance: f64,
    pub confidence: f64,
}
```

#### Triangulator - 三角定位器
```rust
pub struct Triangulator {
    config: TriangulationConfig,
}
```

### 核心算法流程

#### 1. RSSI 到距离转换 (`rssi_to_distance`)

**对数距离路径损耗模型**：
```
RSSI(d) = RSSI(d₀) - 10 × n × log₁₀(d / d₀)
```

求解距离 d：
```rust
fn rssi_to_distance(&self, rssi: f64) -> f64 {
    let exponent = (self.config.reference_rssi - rssi)
        / (10.0 * self.config.path_loss_exponent);
    
    self.config.reference_distance * 10.0_f64.powf(exponent)
}
```

**示例计算**：
- 参考 RSSI (-30dBm) @ 1m
- 测量 RSSI (-60dBm)
- n = 3.0
- 计算：$d = 1 \times 10^{(-30 - (-60)) / (10 \times 3)} = 10^{1} = 10$ 米

#### 2. 最小二乘三边测量 (`trilaterate`)

**问题建模**：
给定 N 个传感器位置 $(x_i, y_i)$ 和距离测量 $r_i$，求解目标位置 $(x, y)$ 满足：
```
(x - xᵢ)² + (y - yᵢ)² = rᵢ²  对于 i = 1..N
```

**线性化过程**：
1. 选择参考传感器（第 1 个）
2. 用第 i 个方程减去参考方程：
   ```
   (x - xᵢ)² - (x - x₁)² + (y - yᵢ)² - (y - y₁)² = rᵢ² - r₁²
   ```
3. 展开并简化：
   ```
   2(x₁ - xᵢ)x + 2(y₁ - yᵢ)y = r₁² - rᵢ² - x₁² + xᵢ² - y₁² + yᵢ²
   ```

**矩阵形式**：
```
A × [x, y]ᵀ = b

其中:
A[i] = [2(xᵢ - x₁), 2(yᵢ - y₁)]
b[i] = r₁² - rᵢ² - x₁² + xᵢ² - y₁² + yᵢ²
```

**Rust 实现**：
```rust
fn trilaterate(&self, distances: &[(SensorPosition, f64)]) -> Option<Coordinates3D> {
    // 使用第一个传感器作为参考
    let (ref_sensor, ref_dist) = &distances[0];
    let x1 = ref_sensor.x;
    let y1 = ref_sensor.y;
    let r1 = *ref_dist;
    
    // 构建线性系统
    let n = distances.len() - 1;
    let mut a_matrix = vec![vec![0.0; 2]; n];
    let mut b_vector = vec![0.0; n];
    
    for (i, (sensor, dist)) in distances.iter().skip(1).enumerate() {
        let xi = sensor.x;
        let yi = sensor.y;
        let ri = *dist;
        
        a_matrix[i][0] = 2.0 * (xi - x1);
        a_matrix[i][1] = 2.0 * (yi - y1);
        b_vector[i] = r1 * r1 - ri * ri - x1 * x1 + xi * xi - y1 * y1 + yi * yi;
    }
    
    // 求解最小二乘问题
    self.solve_least_squares(&a_matrix, &b_vector)
}
```

#### 3. 最小二乘求解 (`solve_least_squares`)

**正规方程法**：
```
AᵀA × [x, y]ᵀ = Aᵀb
```

对于 2×2 系统，使用 Cramer 法则直接求解：
```rust
fn solve_least_squares(&self, a: &[Vec<f64>], b: &[f64]) -> Option<Vec<f64>> {
    // 计算 Aᵀ × A
    let mut ata = vec![vec![0.0; 2]; 2];
    for i in 0..2 {
        for j in 0..2 {
            for k in 0..n {
                ata[i][j] += a[k][i] * a[k][j];
            }
        }
    }
    
    // 计算 Aᵀ × b
    let mut atb = vec![0.0; 2];
    for i in 0..2 {
        for k in 0..n {
            atb[i] += a[k][i] * b[k];
        }
    }
    
    // Cramer 法则求解 2×2 系统
    let det = ata[0][0] * ata[1][1] - ata[0][1] * ata[1][0];
    if det.abs() < 1e-10 {
        return None;  // 矩阵奇异
    }
    
    let x = (atb[0] * ata[1][1] - atb[1] * ata[0][1]) / det;
    let y = (ata[0][0] * atb[1] - ata[1][0] * atb[0]) / det;
    
    Some(vec![x, y])
}
```

**复杂度分析**：
- 构建 AᵀA: O(N) - N 是传感器数量
- 求解 2×2 系统: O(1)
- 总复杂度: O(N)，与传感器数量成线性关系

#### 4. 不确定性计算 (`calculate_uncertainty`)

**RMSE（均方根误差）**：
```rust
fn calculate_uncertainty(&self, position: &[f64], distances: &[(SensorPosition, f64)]) 
    -> LocationUncertainty 
{
    let mut sum_sq_error = 0.0;
    
    for (sensor, measured_dist) in distances {
        let dx = position[0] - sensor.x;
        let dy = position[1] - sensor.y;
        let estimated_dist = (dx * dx + dy * dy).sqrt();
        let error = measured_dist - estimated_dist;
        sum_sq_error += error * error;
    }
    
    let rmse = (sum_sq_error / distances.len() as f64).sqrt();
    let gdop = self.estimate_gdop(position, distances);
    
    LocationUncertainty {
        horizontal_error: rmse * gdop,
        vertical_error: rmse * gdop * 1.5,  // 垂直通常精度较低
        confidence: 0.95,
    }
}
```

#### 5. GDOP 估计 (`estimate_gdop`)

**几何精度因子**反映传感器几何分布对定位精度的影响：

```rust
fn estimate_gdop(&self, position: &[f64], distances: &[(SensorPosition, f64)]) -> f64 {
    // 计算传感器对之间的平均夹角
    let mut sum_angle = 0.0;
    let n = distances.len();
    
    for i in 0..n {
        for j in (i + 1)..n {
            // 向量从目标指向传感器
            let dx1 = distances[i].0.x - position[0];
            let dy1 = distances[i].0.y - position[1];
            let dx2 = distances[j].0.x - position[0];
            let dy2 = distances[j].0.y - position[1];
            
            // 计算夹角
            let dot = dx1 * dx2 + dy1 * dy2;
            let mag1 = (dx1 * dx1 + dy1 * dy1).sqrt();
            let mag2 = (dx2 * dx2 + dy2 * dy2).sqrt();
            
            if mag1 > 0.0 && mag2 > 0.0 {
                let cos_angle = (dot / (mag1 * mag2)).clamp(-1.0, 1.0);
                let angle = cos_angle.acos();
                sum_angle += angle;
            }
        }
    }
    
    // 平均角度
    let num_pairs = (n * (n - 1)) as f64 / 2.0;
    let avg_angle = if num_pairs > 0.0 {
        sum_angle / num_pairs
    } else {
        std::f64::consts::PI / 4.0
    };
    
    // GDOP 因子：90° 分布最优，共线最差
    let optimal_angle = std::f64::consts::PI / 2.0;
    let angle_factor = (avg_angle / optimal_angle - 1.0).abs() + 1.0;
    
    angle_factor.max(1.0)
}
```

**GDOP 解释**：
| 传感器分布 | 平均角度 | GDOP 因子 | 定位质量 |
|-----------|---------|----------|---------|
| 正交分布 | 90° | 1.0 | 最优 |
| 均匀分布 | 60° | 1.15 | 良好 |
| 集中分布 | 30° | 1.67 | 较差 |
| 近似共线 | 10° | 4.73 | 很差 |

#### 6. TOA 定位 (`estimate_from_toa`)

```rust
pub fn estimate_from_toa(
    &self,
    sensors: &[SensorPosition],
    toa_values: &[(String, f64)],  // (sensor_id, time_of_arrival_ns)
) -> Option<Coordinates3D> {
    const SPEED_OF_LIGHT: f64 = 299_792_458.0;  // m/s
    
    let distances: Vec<(SensorPosition, f64)> = toa_values
        .iter()
        .filter_map(|(id, toa)| {
            let sensor = sensors.iter().find(|s| &s.id == id)?;
            if !sensor.is_operational {
                return None;
            }
            // 纳秒转距离（往返距离除以2）
            let distance = (*toa * 1e-9) * SPEED_OF_LIGHT / 2.0;
            Some((sensor.clone(), distance))
        })
        .collect();
    
    if distances.len() < self.config.min_sensors {
        return None;
    }
    
    self.trilaterate(&distances)
}
```

**时间精度要求**：
- 1 纳秒误差 ≈ 0.15 米距离误差
- 需要纳秒级同步精度才能实用

#### 7. TDoA 三角定位 (`solve_tdoa_triangulation`)

**条件编译**：
```rust
#[cfg(feature = "ruvector")]
pub fn solve_tdoa_triangulation(
    tdoa_measurements: &[(usize, usize, f32)],  // (ap_i, ap_j, tdoa_seconds)
    ap_positions: &[(f32, f32)],
) -> Option<(f32, f32)>
```

**算法概述**：
1. 线性化双曲线方程（TDoA → 距离差）
2. 构建 2×2 正规方程组
3. 使用 Neumann 级数求解器（迭代）
4. 失败时回退到 Cramer 法则

**复杂度优势**：
- 传统方法：O(N³) 矩阵求逆
- 本方法：O(N) 构建 + O(1) 求解（固定 2×2 系统）

```rust
// 构建 AᵀA 和 Aᵀb
let mut ata = [[0.0_f32; 2]; 2];
let mut atb = [0.0_f32; 2];

for &(i, j, tdoa) in tdoa_measurements {
    let (xi, yi) = ap_positions[i];
    let (xj, yj) = ap_positions[j];
    
    let ai0 = xi - xj;
    let ai1 = yi - yj;
    
    let bi = C * tdoa / 2.0
        + ((xi * xi - xj * xj) + (yi * yi - yj * yj)) / 2.0
        - x_ref * ai0 - y_ref * ai1;
    
    // 累加 AᵀA 和 Aᵀb
    ata[0][0] += ai0 * ai0;
    ata[0][1] += ai0 * ai1;
    // ...
}

// Tikhonov 正则化
let lambda = 0.01_f32;
ata[0][0] += lambda;
ata[1][1] += lambda;

// Neumann 级数求解
if let Ok(r) = NeumannSolver::new(1e-5, 500).solve(&csr, &atb) {
    return Some((r.solution[0] + x_ref, r.solution[1] + y_ref));
}

// 回退到 Cramer 法则
// ...
```

## 关键代码路径与文件引用

### 内部调用关系

```
triangulation.rs
├── Triangulator
│   ├── estimate_position() [RSSI 定位入口]
│   │   ├── rssi_to_distance() [RSSI→距离转换]
│   │   └── trilaterate() [三边测量]
│   │       ├── solve_least_squares() [最小二乘]
│   │       └── calculate_uncertainty() [不确定性]
│   │           └── estimate_gdop() [GDOP 计算]
│   ├── estimate_from_toa() [TOA 定位入口]
│   │   └── trilaterate()
│   ├── with_defaults() [默认构造]
│   └── new() [自定义配置构造]
│
└── solve_tdoa_triangulation() [TDoA 定位，cfg]
```

### 外部依赖

| 类型 | 路径 | 用途 |
|-----|------|------|
| Domain 类型 | `crate::domain::{Coordinates3D, LocationUncertainty, SensorPosition}` | 核心数据结构 |
| 可选依赖 | `ruvector_solver::neumann::NeumannSolver` | TDoA 求解（cfg） |
| 可选依赖 | `ruvector_solver::types::CsrMatrix` | 稀疏矩阵（cfg） |

### 被调用方

| 文件 | 调用点 | 用途 |
|-----|-------|------|
| `localization/fusion.rs` | `LocalizationService::estimate_position()` | 2D 位置估计 |
| `localization/mod.rs` | 公开导出 | 模块 API |

## 依赖与外部交互

### 编译时依赖

```toml
[features]
ruvector = ["dep:ruvector-solver", "dep:ruvector-temporal-tensor"]

[dependencies]
ruvector-solver = { workspace = true, optional = true }
ruvector-temporal-tensor = { workspace = true, optional = true }
```

### 运行时数据流

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Hardware/      │────→│   Triangulator  │────→│  Coordinates3D  │
│  Simulation     │     │                 │     │  (x, y, z=0)    │
│  (RSSI/TOA)     │     │  • RSSI→距离    │     │  + uncertainty  │
└─────────────────┘     │  • 最小二乘     │     └─────────────────┘
                        │  • GDOP 评估    │              │
                        └─────────────────┘              │
                                                         ▼
                                               ┌─────────────────┐
                                               │ PositionFuser   │
                                               │ (融合深度信息)   │
                                               └─────────────────┘
```

## 风险、边界与改进建议

### 已知限制

#### 1. 路径损耗模型简化
**问题**：使用单一 n 值，未考虑环境变化

**影响**：
- 废墟环境复杂，不同区域 n 值可能不同
- 多径效应导致 RSSI 波动

**建议**：
```rust
pub struct AdaptivePathLossModel {
    base_exponent: f64,
    variance_threshold: f64,
    current_exponent: RwLock<f64>,
}

impl AdaptivePathLossModel {
    pub fn update(&self, rssi_measurements: &[f64], distances: &[f64]) {
        // 使用实测数据在线估计 n 值
        let n_estimated = estimate_exponent_from_data(rssi_measurements, distances);
        *self.current_exponent.write() = n_estimated;
    }
}
```

#### 2. 最小二乘的数值稳定性
**问题**：Cramer 法则在矩阵接近奇异时不稳定

**当前保护**：
```rust
if det.abs() < 1e-10 {
    return None;  // 拒绝病态问题
}
```

**改进建议**：
```rust
// 使用 SVD 或 QR 分解提高稳定性
fn solve_least_squares_stable(a: &DMatrix<f64>, b: &DVector<f64>) -> Option<DVector<f64>> {
    // nalgebra 的 QR 分解
    let qr = a.qr();
    qr.solve(b)
}
```

#### 3. GDOP 计算简化
**问题**：仅使用角度近似，非标准 GDOP 定义

**标准 GDOP 计算**：
```rust
// 构建几何矩阵 G
let mut g = DMatrix::zeros(n, 4);
for (i, sensor) in sensors.iter().enumerate() {
    let dx = (sensor.x - x) / distance;
    let dy = (sensor.y - y) / distance;
    let dz = (sensor.z - z) / distance;
    g.row_mut(i).copy_from_slice(&[dx, dy, dz, 1.0]);
}

// GDOP = sqrt(trace((GᵀG)⁻¹))
let gtg = g.transpose() * g;
let gdop = gtg.try_inverse()?.trace().sqrt();
```

#### 4. 垂直位置固定
**问题**：`trilaterate()` 始终返回 z=0

```rust
Some(Coordinates3D::new(
    solution[0],
    solution[1],
    0.0,  // Z 单独估计
    uncertainty,
))
```

**影响**：需要配合 `DepthEstimator` 才能获得完整 3D 位置

### 测试覆盖分析

当前测试：
- ✅ RSSI 到距离转换
- ✅ 三边测量精度
- ✅ 传感器不足时返回 None
- ✅ TDoA 基础测试（cfg）

**缺失测试**：
- TOA 定位（`estimate_from_toa`）
- GDOP 计算验证
- 不确定性计算
- 病态几何条件（共线传感器）
- 大规模传感器网络（>10 个）

### 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 备注 |
|-----|-----------|-----------|------|
| RSSI→距离 | O(N) | O(N) | N = 传感器数量 |
| 三边测量 | O(N) | O(N) | 构建矩阵 |
| 最小二乘 | O(1) | O(1) | 固定 2×2 系统 |
| GDOP 估计 | O(N²) | O(1) | 传感器对组合 |
| TDoA 求解 | O(N) | O(1) | 构建 + 迭代 |

### 改进方向

1. **加权最小二乘实现**：
   ```rust
   // 根据 RSSI 质量加权
   let weight = 1.0 / rssi_variance;
   ata[0][0] += weight * a[i][0] * a[i][0];
   ```

2. **RANSAC 异常值剔除**：
   ```rust
   pub fn trilaterate_ransac(&self, distances: &[(SensorPosition, f64)]) 
       -> Option<Coordinates3D> 
   {
       // 迭代随机子集，选择共识集最大的解
   }
   ```

3. **3D 定位支持**：
   ```rust
   pub fn trilaterate_3d(&self, distances: &[(SensorPosition, f64)])
       -> Option<Coordinates3D>
   {
       // 扩展为 3×3 系统，求解 x, y, z
   }
   ```

4. **协方差估计**：
   ```rust
   // 返回完整的协方差矩阵
   pub fn estimate_covariance(&self, ...) -> Option<Matrix2<f64>> {
       let ata_inv = ata.try_inverse()?;
       Some(ata_inv * measurement_variance)
   }
   ```
