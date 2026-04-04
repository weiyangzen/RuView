# geometry.rs 深度研究文档

## 场景与职责

`geometry.rs` 实现了**阵列几何质量评估**功能，提供两个关键计算指标：

1. **几何多样性指数（Geometric Diversity Index, GDI）**：评估视角在空间中的分布质量
2. **克拉美-罗界（Cramer-Rao Bound, CRB）**：估计定位精度的理论下界

这是 ADR-031 架构中的**几何分析层**，为阵列部署优化和融合质量预测提供量化依据。

### 核心职责

1. **GDI 计算**：衡量视角围绕感知区域的分布均匀性
2. **有效视角估计**：考虑角度相关性后的独立视角数量
3. **CRB 估计**：预测给定阵列几何下的定位精度极限
4. **几何质量评估**：判断当前阵列是否适合可靠的多视角融合

### 应用场景

- **阵列部署规划**：优化 AP/传感器位置以获得最佳覆盖
- **融合质量预测**：低 GDI 预示融合效果可能不佳
- **故障检测**：识别过于密集的冗余视角
- **定位精度预估**：CRB 用于评估定位算法的理论极限

### 在系统中的位置

- **所属 crate**: `wifi-densepose-ruvector`
- **所属模块**: `viewpoint`
- **调用方**: `fusion.rs` 中的 `MultistaticArray::compute_gdi`
- **外部依赖**: `ruvector_solver`（用于 CRB 正则化求解）

---

## 功能点目的

### 1. 几何多样性指数（GDI）

**定义**：
```text
GDI = (1/N) * sum_i min_{j != i} |theta_i - theta_j|
```

**物理意义**：
- 计算每个视角到其最近邻的最小角距离
- 取平均得到整体分布度量
- 理想均匀分布：GDI ≈ 2π/N

**有效视角数（n_effective）**：
```text
N_eff = trace(R)^2 / trace(R^2)
```
其中 R 是角度相关矩阵：R[i,j] = exp(-angular_dist(i,j)² / (2σ²))

**目的**：
- 考虑视角间的角度相关性
- 密集部署的多个视角可能只相当于一个"有效"视角

### 2. 克拉美-罗界（CRB）

**数学基础**：
- 费雪信息矩阵（Fisher Information Matrix, FIM）
- CRB = FIM⁻¹ 的对角线元素

**2D 情况下的 FIM**：
```text
FIM = sum_i (1/σ_i²) * [cos²(φ_i),      cos(φ_i)sin(φ_i);
                        cos(φ_i)sin(φ_i), sin²(φ_i)]
```

其中：
- φ_i：从视角 i 到目标的方位角
- σ_i：视角 i 的测量噪声标准差

**输出指标**：
- `crb_x`, `crb_y`：x/y 坐标估计的方差下界
- `rmse_lower_bound`：位置估计的 RMSE 下界
- `gdop`：几何精度因子

---

## 具体技术实现

### 关键数据结构

```rust
/// 几何多样性指数
pub struct GeometricDiversityIndex {
    pub value: f32,           // GDI 值（弧度）
    pub n_effective: f32,     // 有效独立视角数
    pub worst_pair: (NodeId, NodeId),  // 最冗余视角对
    pub n_physical: usize,    // 物理视角数
}

/// 克拉美-罗界
pub struct CramerRaoBound {
    pub crb_x: f32,           // x 坐标方差下界（米²）
    pub crb_y: f32,           // y 坐标方差下界（米²）
    pub rmse_lower_bound: f32,  // RMSE 下界（米）
    pub gdop: f32,            // 几何精度因子
}

/// 视角位置（用于 CRB 计算）
pub struct ViewpointPosition {
    pub x: f32,               // X 坐标（米）
    pub y: f32,               // Y 坐标（米）
    pub noise_std: f32,       // 测量噪声标准差（米）
}

/// 节点标识符
pub type NodeId = u32;
```

### 关键流程

#### 1. GDI 计算 (`GeometricDiversityIndex::compute`)

```rust
pub fn compute(azimuths: &[f32], node_ids: &[NodeId]) -> Option<Self>
```

**算法步骤**：

1. **输入验证**：至少 2 个视角，数组长度匹配

2. **最小角距离计算**（O(N²)）：
   ```rust
   for i in 0..n {
       let mut min_sep = f32::MAX;
       for j in 0..n {
           if i == j { continue; }
           let sep = angular_distance(azimuths[i], azimuths[j]);
           if sep < min_sep { min_sep = sep; }
       }
       min_seps.push(min_sep);
   }
   ```

3. **GDI 计算**：
   ```rust
   let gdi = min_seps.iter().sum::<f32>() / n as f32;
   ```

4. **有效视角数计算**：
   ```rust
   let n_effective = compute_effective_viewpoints(azimuths, sigma);
   ```

5. **最冗余对识别**：跟踪最小分离角对应的节点对

#### 2. 有效视角数计算 (`compute_effective_viewpoints`)

```rust
fn compute_effective_viewpoints(azimuths: &[f32], sigma: f32) -> f32
```

**算法**：
1. 构建相关矩阵 R（高斯核）：R[i,j] = exp(-d² / (2σ²))
2. 计算 trace(R) = N（对角线为 1）
3. 计算 trace(R²) = sum_{i,j} R[i,j]²
4. N_eff = trace(R)² / trace(R²)

**复杂度**：O(N²) 时间，O(N²) 空间

#### 3. 角距离计算 (`angular_distance`)

```rust
fn angular_distance(a: f32, b: f32) -> f32
```

**特点**：
- 处理 0/2π 边界环绕
- 返回值范围 [0, π]

#### 4. CRB 估计 (`CramerRaoBound::estimate`)

```rust
pub fn estimate(target: (f32, f32), viewpoints: &[ViewpointPosition]) -> Option<Self>
```

**算法步骤**：

1. **输入验证**：至少 3 个视角（2D 定位需要）

2. **FIM 构建**：
   ```rust
   for vp in viewpoints {
       let dx = target.0 - vp.x;
       let dy = target.1 - vp.y;
       let r = (dx * dx + dy * dy).sqrt().max(1e-6);
       let cos_phi = dx / r;
       let sin_phi = dy / r;
       let inv_var = 1.0 / (vp.noise_std * vp.noise_std).max(1e-10);
       
       fim_00 += inv_var * cos_phi * cos_phi;
       fim_01 += inv_var * cos_phi * sin_phi;
       fim_11 += inv_var * sin_phi * sin_phi;
   }
   ```

3. **解析求逆**（2×2 矩阵）：
   ```rust
   let det = fim_00 * fim_11 - fim_01 * fim_01;
   if det.abs() < 1e-12 { return None; }  // 病态几何
   
   let crb_x = fim_11 / det;
   let crb_y = fim_00 / det;
   ```

#### 5. 正则化 CRB 估计 (`estimate_regularised`)

**用途**：处理病态几何（视角共线或近似共线）

**方法**：
- Tikhonov 正则化：FIM += λI
- 使用 `ruvector_solver::NeumannSolver` 求解

---

## 关键代码路径与文件引用

### 核心实现位置

| 结构/方法 | 代码位置 |
|-----------|----------|
| `NodeId` | 行 23 |
| `GeometricDiversityIndex` | 行 42-134 |
| `GeometricDiversityIndex::compute` | 行 66-113 |
| `angular_distance` | 行 139-146 |
| `compute_effective_viewpoints` | 行 155-188 |
| `CramerRaoBound` | 行 199-352 |
| `CramerRaoBound::estimate` | 行 234-278 |
| `CramerRaoBound::estimate_regularised` | 行 293-352 |

### 测试覆盖

**测试模块位置**：行 359-499

**关键测试用例**：
- `gdi_uniform_spacing_is_optimal`：验证均匀分布的 GDI
- `gdi_clustered_viewpoints_have_low_value`：验证聚集分布的低 GDI
- `gdi_worst_pair_is_closest`：验证最冗余对识别
- `effective_viewpoints_all_identical_equals_one`：验证有效视角计算
- `crb_decreases_with_more_viewpoints`：验证 CRB 随视角增加而降低
- `crb_too_few_viewpoints_returns_none`：验证最少视角要求

### 调用链

```
MultistaticArray::compute_gdi (fusion.rs)
  └── GeometricDiversityIndex::compute (geometry.rs)
        ├── angular_distance
        └── compute_effective_viewpoints

MultistaticArray::fuse (fusion.rs)
  └── GeometricDiversityIndex::compute (用于报告 GDI)
```

---

## 依赖与外部交互

### 外部 crate 依赖

```rust
use ruvector_solver::neumann::NeumannSolver;
use ruvector_solver::types::CsrMatrix;
```

**用途**：
- `estimate_regularised` 方法使用 Neumann 级数求解器
- 用于处理病态 Fisher 信息矩阵

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `fusion.rs` | 调用方 | `MultistaticArray` 调用 GDI 计算 |
| `mod.rs` | 模块导出 | 公开 `GeometricDiversityIndex`, `CramerRaoBound` |

---

## 风险、边界与改进建议

### 已知风险

1. **GDI 计算复杂度 O(N²)**
   - 大阵列（N > 100）时性能下降
   - 每次融合都重新计算 GDI 可能过于频繁

2. **高斯相关模型固定参数**
   ```rust
   let sigma = std::f32::consts::PI / 6.0;  // 30度
   ```
   - σ = 30° 是硬编码的
   - 不同应用场景可能需要不同值

3. **CRB 的 2D 限制**
   - 当前仅支持 2D 定位
   - 3D 场景（含高度信息）需要扩展

4. **数值稳定性**
   - FIM 行列式接近零时（病态几何）返回 None
   - 即使使用正则化方法，极端情况下仍可能失败

### 边界条件

| 边界情况 | 处理方式 |
|----------|----------|
| 视角数 < 2 | `GeometricDiversityIndex::compute` 返回 None |
| 视角数 < 3 | `CramerRaoBound::estimate` 返回 None |
| FIM 行列式 ≈ 0 | 返回 None（解析方法）或使用正则化 |
| 全同方位角 | `n_effective` ≈ 1.0 |

### 改进建议

1. **GDI 增量计算**
   ```rust
   // 建议：当视角变化不频繁时，缓存 GDI 结果
   pub struct IncrementalGDI {
       last_azimuths: Vec<f32>,
       cached_gdi: GeometricDiversityIndex,
   }
   ```

2. **可配置相关模型**
   ```rust
   // 建议：将 sigma 作为参数或配置项
   pub struct GDIConfig {
       pub correlation_sigma: f32,  // 默认 PI/6
       pub correlation_model: CorrelationModel,  // Gaussian / Exponential / etc.
   }
   ```

3. **3D 支持**
   ```rust
   // 建议：扩展支持 3D 几何
   pub struct ViewpointGeometry3D {
       pub azimuth: f32,
       pub elevation: f32,
       pub position: (f32, f32, f32),
   }
   ```

4. **CRB 可视化支持**
   ```rust
   // 建议：添加 CRB 椭圆计算
   pub fn error_ellipse(&self, confidence: f32) -> (f32, f32, f32) {
       // 返回 (半长轴, 半短轴, 旋转角)
   }
   ```

5. **批量 CRB 计算**
   ```rust
   // 建议：支持网格化 CRB 计算
   pub fn estimate_grid(
       x_range: Range<f32>,
       y_range: Range<f32>,
       resolution: f32,
       viewpoints: &[ViewpointPosition],
   ) -> Vec<Vec<Option<CramerRaoBound>>> {
       // 计算区域内各点的 CRB
   }
   ```

6. **几何优化建议**
   ```rust
   // 建议：基于 GDI 提供部署优化建议
   pub fn suggest_position(
       existing: &[ViewpointGeometry],
       candidates: &[(f32, f32)],
   ) -> Option<(f32, f32)> {
       // 选择能最大化 GDI 的位置
   }
   ```

### 与现有系统的集成建议

1. **配置系统集成**
   - 将 GDI 阈值纳入 `FusionConfig`
   - 支持运行时调整 GDI 计算参数

2. **监控集成**
   - 导出 GDI 和 CRB 指标到监控系统
   - 低 GDI 时触发告警

3. **部署工具集成**
   - 开发基于 GDI/CRB 的阵列规划工具
   - 可视化视角覆盖和盲区分析
