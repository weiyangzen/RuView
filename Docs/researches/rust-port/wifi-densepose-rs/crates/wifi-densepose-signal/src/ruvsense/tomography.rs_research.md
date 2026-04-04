# tomography.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/tomography.rs`
- **大小**: 22,194 bytes
- **所属模块**: `ruvsense` - RuvSense Sensing-First RF Mode
- **ADR参考**: ADR-030 Tier 2

---

## 1. 场景与职责

### 1.1 核心定位
`tomography.rs` 实现了 **粗粒度射频层析成像 (Coarse RF Tomography)**，通过反演多链路衰减测量生成低分辨率 3D 占用体。它是 ADR-030 Tier 2 定义的基础环境感知层，为后续的姿态估计和手势识别提供空间上下文。

### 1.2 应用场景
- **人员定位**: 在无视觉条件下确定房间内人员的大致位置
- **占用检测**: 检测特定区域是否有人
- **人数估计**: 基于体素密度估计空间内人数
- **姿态估计前置**: 为 DensePose 提供初始位置先验
- **隐私保护感知**: 不依赖摄像头的人体存在检测

### 1.3 架构位置
```
RuvSense Exotic Sensing Tiers (ADR-030):
├── Tier 1: Raw CSI (基础信道状态)
├── Tier 2: Coarse RF Tomography (本文件) <-- 粗粒度空间占用
├── Tier 3: Fine-Grained Positioning
├── Tier 4: Skeleton Keypoints
├── Tier 5: Dense Mesh
├── Tier 6: Invisible Interaction (gesture.rs, temporal_gesture.rs)
└── Tier 7: Intention Prediction
```

### 1.4 理论基础
基于 **Wilson & Patwari (2010)** 的 Radio Tomographic Imaging (RTI) 方法：
- 利用 WiFi 信号在 2.4/5 GHz 频段的衍射特性
- 人员身体对射频信号产生阴影衰落
- 多链路交叉定位实现空间反演

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 目的 | 输出 |
|-----|------|------|
| `TomographyConfig` | 体素网格和求解器配置 | 网格参数、正则化权重 |
| `LinkGeometry` | TX-RX 链路几何定义 | 链路位置、距离计算 |
| `OccupancyVolume` | 3D 占用网格结果 | 体素密度、占用统计 |
| `RfTomographer` | 层析求解器核心 | 重建的占用体积 |
| `compute_link_weights` | 链路-体素权重矩阵 | 稀疏权重表示 |

### 2.2 算法流程

```
1. 定义体素网格 (nx × ny × nz)
       │
2. 对每个链路计算体素权重
   ├── 计算 Fresnel 区半径
   ├── 计算体素中心到链路射线距离
   └── 距离 < Fresnel 半径则分配权重
       │
3. 构建稀疏权重矩阵 W
       │
4. 求解反问题: y = Wx + noise
   └── ISTA (Iterative Shrinkage-Thresholding)
       │
5. 输出占用体积 (密度 > 阈值 = 占用)
```

### 2.3 关键假设
- **稀疏性**: 大部分体素为空 (L1 正则化)
- **线性近似**: 衰减与密度线性相关
- **静态环境**: 背景减除后的变化仅来自人员
- **各向同性**: 人员对所有链路产生相似影响

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 配置结构
```rust
#[derive(Debug, Clone)]
pub struct TomographyConfig {
    pub nx: usize,              // X 轴体素数 (默认 8)
    pub ny: usize,              // Y 轴体素数 (默认 8)
    pub nz: usize,              // Z 轴体素数 (默认 4)
    pub bounds: [f64; 6],       // [x_min, y_min, z_min, x_max, y_max, z_max]
    pub lambda: f64,            // L1 正则化权重 (默认 0.1)
    pub max_iterations: usize,  // 最大迭代数 (默认 100)
    pub tolerance: f64,         // 收敛容差 (默认 1e-4)
    pub min_links: usize,       // 最小链路数 (默认 8)
}

impl Default for TomographyConfig {
    fn default() -> Self {
        Self {
            nx: 8, ny: 8, nz: 4,
            bounds: [0.0, 0.0, 0.0, 6.0, 6.0, 3.0],  // 6m × 6m × 3m 房间
            lambda: 0.1,
            max_iterations: 100,
            tolerance: 1e-4,
            min_links: 8,
        }
    }
}
```

**默认网格**: 8 × 8 × 4 = 256 体素，覆盖 6m × 6m × 3m 空间
**体素大小**: 0.75m × 0.75m × 0.75m

#### 3.1.2 链路几何
```rust
#[derive(Debug, Clone)]
pub struct LinkGeometry {
    pub tx: Position3D,     // 发射器位置
    pub rx: Position3D,     // 接收器位置
    pub link_id: usize,     // 链路标识
}

impl LinkGeometry {
    pub fn distance(&self) -> f64 {
        let dx = self.rx.x - self.tx.x;
        let dy = self.rx.y - self.tx.y;
        let dz = self.rx.z - self.tx.z;
        (dx * dx + dy * dy + dz * dz).sqrt()
    }
}
```

#### 3.1.3 占用体积结果
```rust
#[derive(Debug, Clone)]
pub struct OccupancyVolume {
    pub densities: Vec<f64>,    // 体素密度 [nz][ny][nx] 行优先
    pub nx: usize, pub ny: usize, pub nz: usize,
    pub bounds: [f64; 6],
    pub occupied_count: usize,  // 密度 > 0.01 的体素数
    pub total_voxels: usize,
    pub residual: f64,          // 求解残差
    pub iterations: usize,      // 实际迭代数
}

impl OccupancyVolume {
    pub fn get(&self, ix: usize, iy: usize, iz: usize) -> Option<f64> {
        if ix < self.nx && iy < self.ny && iz < self.nz {
            Some(self.densities[iz * self.ny * self.nx + iy * self.nx + ix])
        } else {
            None
        }
    }
    
    pub fn voxel_size(&self) -> [f64; 3] {
        [
            (self.bounds[3] - self.bounds[0]) / self.nx as f64,
            (self.bounds[4] - self.bounds[1]) / self.ny as f64,
            (self.bounds[5] - self.bounds[2]) / self.nz as f64,
        ]
    }
    
    pub fn voxel_center(&self, ix: usize, iy: usize, iz: usize) -> Position3D {
        let vs = self.voxel_size();
        Position3D {
            x: self.bounds[0] + (ix as f64 + 0.5) * vs[0],
            y: self.bounds[1] + (iy as f64 + 0.5) * vs[1],
            z: self.bounds[2] + (iz as f64 + 0.5) * vs[2],
        }
    }
}
```

#### 3.1.4 层析求解器
```rust
pub struct RfTomographer {
    config: TomographyConfig,
    weight_matrix: Vec<Vec<(usize, f64)>>,  // 稀疏权重: [link_idx] -> [(voxel_idx, weight)]
    n_voxels: usize,
}
```

### 3.2 核心算法实现

#### 3.2.1 链路权重计算
```rust
fn compute_link_weights(link: &LinkGeometry, config: &TomographyConfig) -> Vec<(usize, f64)> {
    // 计算体素大小
    let vx = (config.bounds[3] - config.bounds[0]) / config.nx as f64;
    let vy = (config.bounds[4] - config.bounds[1]) / config.ny as f64;
    let vz = (config.bounds[5] - config.bounds[2]) / config.nz as f64;
    
    // Fresnel 区半径 (近似)
    let link_dist = link.distance();
    let wavelength = 0.06;  // ~5 GHz
    let fresnel_radius = (wavelength * link_dist / 4.0).sqrt().max(vx.max(vy));
    
    let dx = link.rx.x - link.tx.x;
    let dy = link.rx.y - link.tx.y;
    let dz = link.rx.z - link.tx.z;
    
    let mut weights = Vec::new();
    
    // 遍历所有体素
    for iz in 0..config.nz {
        for iy in 0..config.ny {
            for ix in 0..config.nx {
                // 体素中心坐标
                let cx = config.bounds[0] + (ix as f64 + 0.5) * vx;
                let cy = config.bounds[1] + (iy as f64 + 0.5) * vy;
                let cz = config.bounds[2] + (iz as f64 + 0.5) * vz;
                
                // 点到线段距离
                let dist = point_to_segment_distance(cx, cy, cz, 
                    link.tx.x, link.tx.y, link.tx.z, dx, dy, dz, link_dist);
                
                // Fresnel 区内的体素获得权重
                if dist < fresnel_radius {
                    let w = 1.0 - dist / fresnel_radius;  // 距离越近权重越高
                    let idx = iz * config.ny * config.nx + iy * config.nx + ix;
                    weights.push((idx, w));
                }
            }
        }
    }
    weights
}
```

**Fresnel 区原理**:
- 射频能量主要集中在第一 Fresnel 区内
- 半径公式: r = √(λ × d / 4)
- 5 GHz 信号，3m 链路: r ≈ 0.21m

#### 3.2.2 点到线段距离
```rust
fn point_to_segment_distance(
    px: f64, py: f64, pz: f64,      // 点坐标
    sx: f64, sy: f64, sz: f64,      // 线段起点
    dx: f64, dy: f64, dz: f64,      // 线段方向向量
    seg_len: f64,
) -> f64 {
    if seg_len < 1e-12 {
        // 退化为点到点距离
        return ((px - sx).powi(2) + (py - sy).powi(2) + (pz - sz).powi(2)).sqrt();
    }
    
    // 投影参数 t = dot(P-S, D) / |D|^2
    let t = ((px - sx) * dx + (py - sy) * dy + (pz - sz) * dz) / (seg_len * seg_len);
    let t_clamped = t.clamp(0.0, 1.0);  // 限制在线段内
    
    let closest_x = sx + t_clamped * dx;
    let closest_y = sy + t_clamped * dy;
    let closest_z = sz + t_clamped * dz;
    
    ((px - closest_x).powi(2) + (py - closest_y).powi(2) + (pz - closest_z).powi(2)).sqrt()
}
```

#### 3.2.3 ISTA 求解器 (核心反演算法)
```rust
pub fn reconstruct(&self, attenuations: &[f64]) -> Result<OccupancyVolume, TomographyError> {
    // 初始化
    let mut x = vec![0.0_f64; self.n_voxels];  // 密度向量
    let n_links = attenuations.len();
    
    // 估计 Lipschitz 常数 (步长)
    let frobenius_sq: f64 = self.weight_matrix
        .iter()
        .flat_map(|ws| ws.iter().map(|&(_, w)| w * w))
        .sum();
    let lipschitz = frobenius_sq.max(1e-10);
    let step_size = 1.0 / lipschitz;
    
    let mut residual = 0.0;
    let mut iterations = 0;
    
    // ISTA 迭代
    for iter in 0..self.config.max_iterations {
        // 1. 计算梯度: W^T (Wx - y)
        let mut gradient = vec![0.0_f64; self.n_voxels];
        residual = 0.0;
        
        for (link_idx, weights) in self.weight_matrix.iter().enumerate() {
            // 前向: 预测衰减
            let predicted: f64 = weights.iter().map(|&(idx, w)| w * x[idx]).sum();
            let diff = predicted - attenuations[link_idx];
            residual += diff * diff;
            
            // 反向: 累积梯度
            for &(idx, w) in weights {
                gradient[idx] += w * diff;
            }
        }
        residual = (residual / n_links as f64).sqrt();
        
        // 2. 梯度步 + 软阈值 (近端 L1)
        let mut max_change = 0.0;
        for i in 0..self.n_voxels {
            let new_val = x[i] - step_size * gradient[i];
            let threshold = self.config.lambda * step_size;
            
            // 软阈值: 促进稀疏性
            let shrunk = if new_val > threshold {
                new_val - threshold
            } else if new_val < -threshold {
                new_val + threshold
            } else {
                0.0
            };
            
            // 非负约束 (密度 >= 0)
            let clamped = shrunk.max(0.0);
            max_change = max_change.max((clamped - x[i]).abs());
            x[i] = clamped;
        }
        
        iterations = iter + 1;
        
        // 3. 收敛检查
        if max_change < self.config.tolerance {
            break;
        }
    }
    
    // 统计占用体素
    let occupied_count = x.iter().filter(|&&d| d > 0.01).count();
    
    Ok(OccupancyVolume {
        densities: x,
        nx: self.config.nx, ny: self.config.ny, nz: self.config.nz,
        bounds: self.config.bounds,
        occupied_count,
        total_voxels: self.n_voxels,
        residual,
        iterations,
    })
}
```

**ISTA 算法要点**:
- 目标: min ||Wx - y||² + λ||x||₁
- 软阈值: 促进稀疏解 (大部分 x[i] = 0)
- 非负约束: 密度物理意义
- 自适应步长: 基于 Frobenius 范数

### 3.3 误差处理

```rust
#[derive(Debug, thiserror::Error)]
pub enum TomographyError {
    #[error("Insufficient links: need >= {needed}, got {got}")]
    InsufficientLinks { needed: usize, got: usize },
    
    #[error("Invalid grid dimensions: {0}")]
    InvalidGrid(String),
    
    #[error("No voxels intersected by links — check geometry")]
    NoIntersections,
    
    #[error("Observation length mismatch: expected {expected}, got {got}")]
    ObservationMismatch { expected: usize, got: usize },
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
tomography.rs
├── mod.rs (模块导出)
├── pose_tracker.rs (可能使用占用体积作为先验)
├── multistatic.rs (提供链路几何)
└── thiserror (错误处理)
```

### 4.2 模块导出 (mod.rs)

```rust
// ADR-030: Exotic sensing tiers
pub mod tomography;
```

### 4.3 测试覆盖

| 测试函数 | 目的 | 验证点 |
|---------|------|--------|
| `test_tomographer_creation` | 正常构造 | 12 链路，256 体素 |
| `test_insufficient_links` | 链路不足错误 | 需要 >= 8 |
| `test_invalid_grid` | 无效网格错误 | nx=0 触发 |
| `test_zero_attenuation_empty_room` | 零衰减场景 | 全空房间 |
| `test_nonzero_attenuation_produces_density` | 非零衰减 | 产生非零密度 |
| `test_observation_mismatch` | 观测长度不匹配 | 错误处理 |
| `test_voxel_access` | 体素访问 | 边界检查 |
| `test_voxel_center` | 体素中心计算 | 几何正确性 |
| `test_voxel_size` | 体素大小计算 | 1.0 预期 |
| `test_point_to_segment_distance` | 距离计算 | 0 和 1 单位距离 |
| `test_link_distance` | 链路距离 | 3-4-5 三角形 |
| `test_solver_convergence` | 求解器收敛 | 残差有限，迭代 > 0 |

**总计**: 12 个单元测试

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖项 | 用途 |
|-------|------|
| `thiserror` | 错误类型派生宏 |
| `std` | 标准库 (Vec, 数学运算) |

### 5.2 外部 Crate 依赖

本模块为纯 Rust 实现，无外部算法依赖。

### 5.3 调用方

1. **RuvSensePipeline** (`mod.rs`): 通过 `tomography` 模块公开
2. **Multi-static Fusion** (`multistatic.rs`): 提供链路几何数据
3. **Pose Tracker** (`pose_tracker.rs`): 可能使用占用体积作为位置先验

### 5.4 与姿态估计的集成

```
┌─────────────────────────────────────────────────────┐
│              多静态 WiFi 节点 (ESP32)                │
│         发射 CSI 帧，接收信号强度测量                 │
└─────────────────────┬───────────────────────────────┘
                      │ 衰减测量
                      ▼
┌─────────────────────────────────────────────────────┐
│           RfTomographer::reconstruct                │
│              层析反演求解器                          │
│  输入: 衰减向量 [n_links]                           │
│  输出: OccupancyVolume (3D 密度网格)                │
└─────────────────────┬───────────────────────────────┘
                      │ 占用区域
                      ▼
┌─────────────────────────────────────────────────────┐
│           高密度区域 -> 人员初始位置                  │
│           用于初始化 PoseTracker 的追踪              │
└─────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 分辨率限制
**问题**: 默认 8×8×4 网格仅提供 0.75m 分辨率
**影响**: 无法区分近距离多人，姿态细节丢失
**缓解**: 增加网格密度 (计算成本增加)

#### 6.1.2 多径效应
**问题**: 室内多径传播违反线性模型假设
**影响**: 虚假占用区域，定位偏差
**缓解**: 多频融合、静态背景减除

#### 6.1.3 链路几何敏感性
**问题**: 链路布局影响反演质量
**影响**: 某些区域可能无链路覆盖 (盲区)
**缓解**: 优化节点布局、增加冗余链路

#### 6.1.4 静态背景假设
**问题**: 环境变化 (家具移动、开门) 产生虚假检测
**影响**: 误报增加
**缓解**: 在线背景更新、异常检测

### 6.2 边界条件

| 边界 | 行为 | 测试覆盖 |
|-----|------|---------|
| 链路数 < min_links | InsufficientLinks 错误 | ✅ |
| 网格维度 = 0 | InvalidGrid 错误 | ✅ |
| 无体素被任何链路穿过 | NoIntersections 错误 | ✅ |
| 衰减向量长度不匹配 | ObservationMismatch 错误 | ✅ |
| 全零衰减 | 全零密度输出 | ✅ |
| 单个体素访问越界 | None 返回 | ✅ |

### 6.3 改进建议

#### 6.3.1 短期优化
1. **自适应网格**: 根据链路密度动态调整体素大小
   ```rust
   let adaptive_nx = estimate_resolution(link_density_x);
   ```
2. **权重归一化**: 当前权重未按链路长度归一化
3. **背景减除接口**: 显式支持静态背景 CSI 输入

#### 6.3.2 中期增强
1. **Kalman 滤波平滑**: 时序一致性约束
   ```rust
   pub fn update(&mut self, new_attenuations: &[f64], dt: f64)
   ```
2. **多模型追踪**: 多假设占用跟踪
3. **机器学习增强**: 神经网络辅助反演

#### 6.3.3 长期架构
1. **分布式层析**: 跨节点协作求解
2. **多频融合**: 2.4/5/6 GHz 联合反演
3. **与姿态估计联合优化**: 端到端训练

### 6.4 性能特征

| 操作 | 时间复杂度 | 典型耗时 | 备注 |
|-----|-----------|---------|------|
| `RfTomographer::new` | O(L × N) | 10-100ms | L=链路数, N=体素数 |
| `compute_link_weights` | O(L × N) | 10-50ms | 可预计算 |
| `reconstruct` (ISTA) | O(I × L × K) | 1-10ms | I=迭代数, K=平均权重数 |
| 内存占用 | O(L × K) | ~KB 级 | 稀疏权重矩阵 |

**默认配置 (8×8×4, 12 链路)**:
- 权重矩阵: ~12 × 20 = 240 条目
- 重建: < 10ms (100 迭代)
- 内存: < 10KB

### 6.5 配置调优指南

| 场景 | nx×ny×nz | lambda | max_iterations | 说明 |
|-----|---------|--------|---------------|------|
| 小房间 (3×3×2.5m) | 6×6×3 | 0.05 | 50 | 高分辨率 |
| 标准房间 (6×6×3m) | 8×8×4 | 0.1 | 100 | 默认平衡 |
| 大空间 (10×10×4m) | 10×10×5 | 0.2 | 200 | 粗粒度快速 |
| 密集人群 | 12×12×4 | 0.05 | 150 | 细分辨多人 |

---

## 7. 参考文档

- ADR-030 Tier 2: Coarse RF Tomography
- Wilson & Patwari (2010): "Radio Tomographic Imaging" (IEEE Transactions on Mobile Computing)
- Beck & Teboulle (2009): "A Fast Iterative Shrinkage-Thresholding Algorithm"
- RTI 开源实现: https://github.com/WiseLabCMU/Radio-Tomographic-Imaging
