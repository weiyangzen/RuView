# Localization Module Research Document

**Project**: wifi-densepose-mat (Mass Casualty Assessment Tool)  
**Module**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/localization`  
**Research Date**: 2026-04-05  
**Executor**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 业务场景

Localization模块是WiFi-DensePose MAT系统的核心组件，负责在灾难救援场景中对幸存者进行三维定位。该模块解决的关键问题包括：

- **废墟穿透定位**：通过WiFi信号分析，定位被埋在废墟、瓦砾或雪崩下的幸存者
- **多传感器融合**：整合多个WiFi接入点(AP)的RSSI/ToA/TDoA测量数据
- **深度估计**：估计幸存者被埋的深度，指导救援优先级
- **位置不确定性量化**：提供置信区间，辅助救援决策

### 1.2 模块职责

| 职责 | 说明 |
|------|------|
| 2D/3D定位 | 基于多传感器三角测量计算幸存者水平位置 |
| 深度估计 | 通过信号衰减模型估计垂直深度 |
| 位置融合 | 融合多源定位结果，提供平滑轨迹 |
| 不确定性计算 | 计算GDOP、RMSE等精度指标 |
| TDoA高级定位 | 使用ruvector-solver进行多AP时差定位(可选特性) |

---

## 2. 功能点目的

### 2.1 核心功能模块

```
┌─────────────────────────────────────────────────────────────┐
│                    Localization Module                       │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │Triangulation │  │DepthEstimator│  │  PositionFuser   │  │
│  │   (2D定位)    │  │  (深度估计)   │  │   (位置融合)      │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                  │                    │           │
│         └──────────────────┼────────────────────┘           │
│                            ▼                                │
│              ┌─────────────────────────┐                    │
│              │   LocalizationService   │                    │
│              │      (服务门面)          │                    │
│              └─────────────────────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 功能点详细说明

#### 2.2.1 Triangulation (三角测量)

**目的**：基于多个传感器的距离测量计算2D位置

**支持的测量类型**：
- **RSSI-based**：基于接收信号强度的对数距离路径损耗模型
- **ToA-based**：基于信号到达时间的距离计算
- **TDoA-based**：基于到达时间差的双曲线定位（需`ruvector`特性）

**算法核心**：
- 线性化最小二乘法求解超定方程组
- Cramer法则求解2×2正规方程
- GDOP（几何精度因子）估计

#### 2.2.2 Depth Estimation (深度估计)

**目的**：估计幸存者被埋深度，区分浅层/中层/深层掩埋

**技术方法**：
- 信号衰减差分法：总衰减 - 自由空间路径损耗 = 废墟衰减
- 多径反射分析：利用反射路径延迟估计深度
- 废墟剖面推断：从信号特征推断材料类型

#### 2.2.3 Position Fusion (位置融合)

**目的**：整合多源定位结果，提供时序平滑

**融合策略**：
- 加权平均：基于源可靠性和不确定性权重
- 指数加权移动平均(EWMA)：时序平滑
- 源优先级：ToA > AoA > CSI指纹 > RSSI > 深度估计

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 TriangulationConfig

```rust
// File: localization/triangulation.rs:6-33
pub struct TriangulationConfig {
    pub min_sensors: usize,           // 最小传感器数量 (默认: 3)
    pub max_uncertainty: f64,         // 最大可接受不确定性 (默认: 5.0m)
    pub path_loss_exponent: f64,      // 路径损耗指数 (默认: 3.0，室内环境)
    pub reference_distance: f64,      // 参考距离 (默认: 1.0m)
    pub reference_rssi: f64,          // 参考距离RSSI (默认: -30dBm)
    pub weighted: bool,               // 使用加权最小二乘
}
```

#### 3.1.2 DistanceEstimate

```rust
// File: localization/triangulation.rs:36-44
pub struct DistanceEstimate {
    pub sensor_id: String,
    pub distance: f64,                // 估计距离(米)
    pub confidence: f64,              // 置信度(0.0-1.0)
}
```

#### 3.1.3 DepthEstimatorConfig

```rust
// File: localization/depth.rs:6-27
pub struct DepthEstimatorConfig {
    pub max_depth: f64,               // 最大估计深度 (默认: 10.0m)
    pub min_attenuation: f64,         // 最小衰减阈值 (默认: 3.0dB)
    pub frequency_ghz: f64,           // WiFi频率 (默认: 5.8GHz)
    pub free_space_loss_1m: f64,      // 1米自由空间损耗 (默认: 47.0dB)
}
```

#### 3.1.4 PositionEstimate

```rust
// File: localization/fusion.rs:143-153
pub struct PositionEstimate {
    pub position: Coordinates3D,
    pub timestamp: chrono::DateTime<chrono::Utc>,
    pub source: EstimateSource,       // 定位来源
    pub weight: f64,                  // 用户自定义权重
}

pub enum EstimateSource {
    RssiTriangulation,
    TimeOfArrival,
    CsiFingerprint,
    AngleOfArrival,
    DepthEstimation,
    Fused,
}
```

### 3.2 关键算法流程

#### 3.2.1 RSSI到距离的转换

**对数距离路径损耗模型**：

```
RSSI = RSSI₀ - 10 × n × log₁₀(d / d₀)

求解d:
d = d₀ × 10^((RSSI₀ - RSSI) / (10 × n))
```

**代码实现** (`triangulation.rs:118-128`):
```rust
fn rssi_to_distance(&self, rssi: f64) -> f64 {
    let exponent = (self.config.reference_rssi - rssi)
        / (10.0 * self.config.path_loss_exponent);
    self.config.reference_distance * 10.0_f64.powf(exponent)
}
```

#### 3.2.2 三边测量(Trilateration)算法

**数学原理**：

给定n个传感器，位置为$(x_i, y_i)$，测量距离为$r_i$，求解目标位置$(x, y)$。

以第一个传感器为参考，线性化方程：

```
2(x_i - x₁)x + 2(y_i - y₁)y = r₁² - r_i² - x₁² + x_i² - y₁² + y_i²
```

矩阵形式 $A \cdot [x, y]^T = b$，使用最小二乘求解：

```
[AᵀA]⁻¹ · Aᵀ · b
```

**代码实现** (`triangulation.rs:131-177`):
```rust
fn trilaterate(&self, distances: &[(SensorPosition, f64)]) -> Option<Coordinates3D> {
    // 使用第一个传感器作为参考
    let (ref_sensor, ref_dist) = &distances[0];
    
    // 构建A矩阵和b向量
    for (i, (sensor, dist)) in distances.iter().skip(1).enumerate() {
        a_matrix[i][0] = 2.0 * (xi - x1);
        a_matrix[i][1] = 2.0 * (yi - y1);
        b_vector[i] = r1*r1 - ri*ri - x1*x1 + xi*xi - y1*y1 + yi*yi;
    }
    
    // 求解最小二乘
    let solution = self.solve_least_squares(&a_matrix, &b_vector)?;
    
    // 计算GDOP和不确定性
    let uncertainty = self.calculate_uncertainty(&solution, distances);
}
```

#### 3.2.3 TDoA多AP定位（ruvector集成）

**算法复杂度**：O(1) - 无论AP数量多少，始终求解2×2系统

**代码实现** (`triangulation.rs:402-470`):
```rust
#[cfg(feature = "ruvector")]
pub fn solve_tdoa_triangulation(
    tdoa_measurements: &[(usize, usize, f32)],  // (ap_i, ap_j, tdoa_seconds)
    ap_positions: &[(f32, f32)],
) -> Option<(f32, f32)> {
    // 累积正规方程: AᵀA 和 Aᵀb
    let mut ata = [[0.0_f32; 2]; 2];
    let mut atb = [0.0_f32; 2];
    
    for &(i, j, tdoa) in tdoa_measurements {
        // 线性化TDoA方程
        let ai0 = xi - xj;
        let ai1 = yi - yj;
        let bi = C * tdoa / 2.0 + (xi² - xj² + yi² - yj²) / 2.0 - x_ref*ai0 - y_ref*ai1;
        
        // 累积到正规方程
        ata[0][0] += ai0 * ai0;
        ata[0][1] += ai0 * ai1;
        atb[0] += ai0 * bi;
        // ...
    }
    
    // Tikhonov正则化
    let lambda = 0.01_f32;
    ata[0][0] += lambda;
    ata[1][1] += lambda;
    
    // 使用NeumannSolver或Cramer法则求解
}
```

#### 3.2.4 深度估计算法

**信号衰减模型**：

```
废墟衰减 = 总衰减 - 自由空间路径损耗
深度 = 废墟衰减 / 材料衰减系数
```

**代码实现** (`depth.rs:46-98`):
```rust
pub fn estimate_depth(
    &self,
    signal_attenuation: f64,      // 总衰减(dB)
    distance_2d: f64,             // 水平距离
    debris_profile: &DebrisProfile,
) -> Option<DepthEstimate> {
    // 计算自由空间路径损耗
    let fspl = self.free_space_path_loss(distance_2d);
    
    // 废墟导致的额外衰减
    let debris_attenuation = (signal_attenuation - fspl).max(0.0);
    
    // 获取材料衰减系数
    let attenuation_per_meter = debris_profile.attenuation_factor();
    
    // 估计深度
    let depth = debris_attenuation / attenuation_per_meter;
    
    // 不确定性随深度增加
    let uncertainty = 0.3 + depth * 0.15 + material_uncertainty;
    let confidence = (1.0 - depth / self.config.max_depth).max(0.3);
}
```

#### 3.2.5 位置融合算法

**加权融合** (`fusion.rs:193-233`):
```rust
pub fn fuse(&self, estimates: &[PositionEstimate]) -> Option<Coordinates3D> {
    let mut total_weight = 0.0;
    let mut sum_x = 0.0;
    let mut sum_y = 0.0;
    let mut sum_z = 0.0;
    
    for estimate in estimates {
        let weight = self.calculate_weight(estimate);
        total_weight += weight;
        sum_x += estimate.position.x * weight;
        // ...
    }
    
    let fused_x = sum_x / total_weight;
    // ...
    
    // 融合不确定性降低
    let fused_uncertainty = self.calculate_fused_uncertainty(estimates);
}
```

**源可靠性权重** (`fusion.rs:257-275`):
```rust
fn calculate_weight(&self, estimate: &PositionEstimate) -> f64 {
    let source_weight = match estimate.source {
        EstimateSource::TimeOfArrival => 1.0,
        EstimateSource::AngleOfArrival => 0.9,
        EstimateSource::CsiFingerprint => 0.8,
        EstimateSource::RssiTriangulation => 0.7,
        EstimateSource::DepthEstimation => 0.6,
        EstimateSource::Fused => 1.0,
    };
    
    let uncertainty_factor = 1.0 / (1.0 + estimate.position.uncertainty.horizontal_error);
    source_weight * uncertainty_factor * estimate.weight
}
```

**时序平滑(EWMA)** (`fusion.rs:236-254`):
```rust
pub fn fuse_with_history(&self, current: &PositionEstimate) -> Option<Coordinates3D> {
    let alpha: f64 = 0.3;  // 平滑因子
    let mut smoothed = current.position.clone();
    
    for (i, estimate) in history.iter().rev().enumerate().skip(1) {
        let weight = alpha * (1.0_f64 - alpha).powi(i as i32);
        smoothed.x = smoothed.x * (1.0 - weight) + estimate.position.x * weight;
        // ...
    }
}
```

### 3.3 关键协议与常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `SPEED_OF_LIGHT` | 299,792,458 m/s | 光速，用于ToA/TDoA计算 |
| `C` (TDoA) | 3×10⁸ m/s | TDoA计算中的光速近似 |
| `REFERENCE_RSSI` | -30.0 dBm | 1米参考距离RSSI |
| `path_loss_exponent` | 3.0 | 室内有障碍环境 |
| `Tikhonov lambda` | 0.01 | 正则化参数 |

### 3.4 材料衰减系数表

```rust
// domain/coordinates.rs:254-265
impl DebrisMaterial {
    pub fn attenuation_coefficient(&self) -> f64 {
        match self {
            DebrisMaterial::Snow => 0.5,          // 雪: 0.5 dB/m
            DebrisMaterial::Wood => 1.5,          // 木材: 1.5 dB/m
            DebrisMaterial::LightConcrete => 3.0, // 轻质混凝土: 3.0 dB/m
            DebrisMaterial::Soil => 4.0,          // 土壤: 4.0 dB/m
            DebrisMaterial::Mixed => 4.5,         // 混合废墟: 4.5 dB/m
            DebrisMaterial::HeavyConcrete => 6.0, // 重混凝土: 6.0 dB/m
            DebrisMaterial::Metal => 20.0,        // 金属: 20.0 dB/m
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
localization/
├── mod.rs           # 模块入口，公开API
├── triangulation.rs # 三角测量算法 (498 lines)
├── depth.rs         # 深度估计算法 (297 lines)
└── fusion.rs        # 位置融合与服务 (385 lines)
```

### 4.2 关键代码路径

#### 4.2.1 主入口：LocalizationService

**文件**: `fusion.rs:10-126`

```rust
pub struct LocalizationService {
    triangulator: Triangulator,
    depth_estimator: DepthEstimator,
    position_fuser: PositionFuser,
}

impl LocalizationService {
    pub fn estimate_position(
        &self,
        vitals: &VitalSignsReading,
        zone: &ScanZone,
    ) -> Option<Coordinates3D> {
        // 1. 获取传感器位置
        // 2. 执行2D三角测量
        // 3. 估计深度
        // 4. 组合为3D位置
    }
}
```

**当前限制** (`fusion.rs:81-91`):
```rust
fn simulate_rssi_measurements(
    &self,
    _sensors: &[SensorPosition],
    _vitals: &VitalSignsReading,
) -> Vec<(String, f64)> {
    // 无真实传感器硬件连接时返回空
    // 真实RSSI需要ESP32 mesh (ADR-012) 或 Linux WiFi接口 (ADR-013)
    tracing::warn!("No sensor hardware connected...");
    vec![]
}
```

#### 4.2.2 三角测量核心

**文件**: `triangulation.rs:46-285`

| 方法 | 行号 | 功能 |
|------|------|------|
| `estimate_position` | 63-87 | RSSI-based定位入口 |
| `estimate_from_toa` | 90-115 | ToA-based定位入口 |
| `rssi_to_distance` | 118-128 | RSSI转距离 |
| `trilaterate` | 131-177 | 三边测量核心 |
| `solve_least_squares` | 180-214 | 最小二乘求解 |
| `calculate_uncertainty` | 217-243 | RMSE和不确定性计算 |
| `estimate_gdop` | 246-284 | 几何精度因子估计 |

#### 4.2.3 TDoA高级定位

**文件**: `triangulation.rs:379-498`

**条件编译**: 仅在启用`ruvector`特性时可用

```rust
#[cfg(feature = "ruvector")]
pub fn solve_tdoa_triangulation(...) -> Option<(f32, f32)>
```

**依赖**:
- `ruvector_solver::neumann::NeumannSolver`
- `ruvector_solver::types::CsrMatrix`

#### 4.2.4 深度估计核心

**文件**: `depth.rs:30-220`

| 方法 | 行号 | 功能 |
|------|------|------|
| `estimate_depth` | 46-98 | 主深度估计入口 |
| `estimate_debris_profile` | 101-139 | 从信号特征推断废墟剖面 |
| `free_space_path_loss` | 142-151 | 自由空间路径损耗计算 |
| `material_uncertainty` | 154-175 | 材料不确定性计算 |
| `estimate_from_multipath` | 178-219 | 多径深度估计 |

#### 4.2.5 位置融合核心

**文件**: `fusion.rs:135-314`

| 方法 | 行号 | 功能 |
|------|------|------|
| `add_estimate` | 182-190 | 添加历史估计 |
| `fuse` | 193-233 | 多源加权融合 |
| `fuse_with_history` | 236-254 | 时序平滑融合 |
| `calculate_weight` | 257-275 | 计算源权重 |
| `calculate_fused_uncertainty` | 278-302 | 融合不确定性计算 |

### 4.3 调用关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                        DisasterResponse                          │
│                    (lib.rs:291-557)                              │
│                         scan_cycle()                             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    LocalizationService                           │
│                    (fusion.rs:10-126)                            │
│                    estimate_position()                           │
└───────┬───────────────────┬───────────────────┬─────────────────┘
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ Triangulator  │   │DepthEstimator │   │ PositionFuser │
│triangulation  │   │   depth.rs    │   │  fusion.rs    │
│   .rs         │   │               │   │               │
└───────────────┘   └───────────────┘   └───────────────┘
        │
        ├──► rssi_to_distance()      [路径损耗模型]
        ├──► trilaterate()           [最小二乘]
        ├──► solve_least_squares()   [Cramer法则]
        └──► estimate_gdop()          [几何精度因子]
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `domain::coordinates` | Coordinates3D, LocationUncertainty, DepthEstimate |
| `domain::scan_zone` | ScanZone, SensorPosition, SensorType |
| `domain::vital_signs` | VitalSignsReading |
| `domain::survivor` | Survivor (间接通过DisasterEvent) |

### 5.2 外部依赖

| Crate | 用途 |
|-------|------|
| `ruvector-solver` | TDoA定位的NeumannSolver (可选) |
| `ruvector-temporal-tensor` | 时序张量运算 (可选) |
| `chrono` | 时间戳处理 |
| `parking_lot` | RwLock用于历史位置缓存 |
| `tracing` | 日志记录 |

### 5.3 Cargo.toml特性配置

```toml
[features]
default = ["std", "api", "ruvector"]
ruvector = ["dep:ruvector-solver", "dep:ruvector-temporal-tensor"]
```

### 5.4 调用方模块

| 调用方 | 用途 |
|--------|------|
| `lib.rs` (DisasterResponse) | 主扫描循环调用定位服务 |
| `detection/pipeline.rs` | 检测流水线触发定位 |
| `benches/detection_bench.rs` | 性能基准测试 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 硬件依赖风险

**问题** (`fusion.rs:81-91`):
```rust
// 当前实现返回空RSSI值，因为没有真实硬件连接
fn simulate_rssi_measurements(...) -> Vec<(String, f64)> {
    vec![]  // 始终返回空
}
```

**影响**: 在没有硬件的情况下，`estimate_position`会返回`None`

**缓解**: 需要实现ESP32 mesh (ADR-012) 或 Linux WiFi接口 (ADR-013)

#### 6.1.2 数值稳定性风险

**问题** (`triangulation.rs:205-207`):
```rust
let det = ata[0][0] * ata[1][1] - ata[0][1] * ata[1][0];
if det.abs() < 1e-10 {
    return None;  // 矩阵奇异
}
```

**影响**: 传感器几何配置不良时（共线），行列式接近零，定位失败

#### 6.1.3 TDoA求解器回退风险

**问题** (`triangulation.rs:458-469`):
```rust
// NeumannSolver可能不收敛，需要回退到Cramer法则
if let Ok(r) = NeumannSolver::new(1e-5, 500).solve(&csr, &atb) {
    return Some((r.solution[0] + x_ref, r.solution[1] + y_ref));
}
// 回退...
```

**影响**: 迭代求解器参数不当可能导致不必要的回退

### 6.2 边界条件

| 边界条件 | 处理 | 代码位置 |
|----------|------|----------|
| 传感器不足(<3) | 返回None | triangulation.rs:81-83 |
| RSSI值过低 | 距离估计过大 | rssi_to_distance() |
| 深度超出max_depth | 返回None | depth.rs:79-81 |
| 历史位置过多 | 限制max_history=20 | fusion.rs:177 |
| 矩阵奇异 | 返回None | triangulation.rs:206-207 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现真实RSSI采集**
   - 集成ESP32 mesh网络 (ADR-012)
   - 实现Linux WiFi接口 (ADR-013)
   - 当前模拟函数需要替换为真实硬件接口

2. **增强数值稳定性**
   ```rust
   // 建议：添加正则化选项
   pub struct TriangulationConfig {
       pub regularization: f64,  // Tikhonov正则化参数
   }
   ```

3. **添加传感器几何验证**
   ```rust
   // 在定位前验证GDOP
   pub fn check_geometry(&self, sensors: &[SensorPosition]) -> Result<f64, GeometryError> {
       let gdop = self.precompute_gdop(sensors);
       if gdop > 10.0 { return Err(GeometryError::PoorConfiguration); }
       Ok(gdop)
   }
   ```

#### 6.3.2 中优先级

4. **扩展定位源支持**
   - 实现AoA (Angle of Arrival) 支持
   - 添加CSI指纹定位
   - 集成UWB测距

5. **优化深度估计**
   ```rust
   // 建议：添加机器学习增强
   pub struct MlEnhancedDepthEstimator {
       base_estimator: DepthEstimator,
       ml_model: Option<OnnxModel>,
   }
   ```

6. **添加自适应权重**
   ```rust
   // 根据实时信号质量调整权重
   fn adaptive_weight(&self, estimate: &PositionEstimate, snr: f64) -> f64 {
       self.calculate_weight(estimate) * sigmoid(snr)
   }
   ```

#### 6.3.3 低优先级

7. **性能优化**
   - 使用SIMD加速矩阵运算
   - 缓存传感器几何计算结果
   - 并行化多目标定位

8. **测试增强**
   - 添加模糊测试 (proptest)
   - 模拟各种灾难场景
   - 添加硬件在环测试

### 6.4 测试覆盖

当前测试 (`triangulation.rs:287-377`, `depth.rs:222-297`, `fusion.rs:317-385`):

| 测试类型 | 覆盖 |
|----------|------|
| 单元测试 | RSSI转换、三边测量、深度估计、位置融合 |
| 边界测试 | 传感器不足、低衰减、深度限制 |
| TDoA测试 | 条件编译，仅ruvector特性 |

**建议添加**:
- 几何病态条件测试
- 大规模传感器网络测试(>20个)
- 实时性能测试
- 噪声鲁棒性测试

---

## 7. 附录

### 7.1 参考文档

- [Trilateration - Wikipedia](https://en.wikipedia.org/wiki/Trilateration)
- [GDOP - Geometric Dilution of Precision](https://en.wikipedia.org/wiki/Dilution_of_precision)
- [Log-distance path loss model](https://en.wikipedia.org/wiki/Log-distance_path_loss_model)

### 7.2 相关ADR

- ADR-001: WiFi-MAT灾难响应管道
- ADR-012: ESP32 Mesh网络集成 (待实现)
- ADR-013: Linux WiFi接口集成 (待实现)

### 7.3 代码统计

| 文件 | 行数 | 核心功能 |
|------|------|----------|
| mod.rs | 16 | 模块导出 |
| triangulation.rs | 498 | 三角测量 + TDoA |
| depth.rs | 297 | 深度估计 |
| fusion.rs | 385 | 位置融合 + 服务 |
| **总计** | **~1,196** | **定位模块** |

---

*文档结束*
