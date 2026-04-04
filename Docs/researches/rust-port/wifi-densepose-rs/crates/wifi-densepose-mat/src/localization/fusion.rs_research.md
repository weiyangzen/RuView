# fusion.rs 位置融合模块研究文档

## 场景与职责

`fusion.rs` 是 WiFi-DensePose MAT 的**位置融合模块**，负责整合多种定位技术的结果，提供鲁棒的 3D 幸存者位置估计。该模块是定位子系统的核心协调者，在灾难救援场景中承担以下关键职责：

1. **多技术融合**：整合 RSSI 三角定位、深度估计、到达时间 (TOA)、信道状态信息 (CSI) 指纹等多种定位源
2. **时序平滑**：通过位置历史进行时间滤波，减少瞬时噪声影响
3. **不确定性管理**：量化并组合不同定位源的不确定性，提供更可靠的置信度估计
4. **服务编排**：作为高层 API 封装底层定位算法，为 DisasterResponse 主循环提供统一接口

该模块实现了**传感器融合（Sensor Fusion）**和**卡尔曼滤波风格**的位置估计，是连接底层信号处理与上层救援决策的关键桥梁。

## 功能点目的

### 1. LocalizationService - 定位服务编排
作为定位子系统的门面（Facade），协调多个定位组件：
- 管理 `Triangulator`（2D 三角定位）
- 管理 `DepthEstimator`（深度估计）
- 管理 `PositionFuser`（位置融合）
- 提供统一的 `estimate_position()` API

### 2. PositionFuser - 位置融合器
实现多源位置估计的融合算法：
- **加权平均融合**：根据数据源可靠性和不确定性加权
- **时序平滑**：指数加权移动平均（EWMA）减少抖动
- **历史管理**：维护最近 20 个位置估计的历史记录

### 3. 不确定性组合
将水平位置不确定性与深度不确定性组合为统一的 3D 不确定性：
- 水平误差来自三角定位
- 垂直误差来自深度估计
- 综合置信度为两者置信度的几何平均

## 具体技术实现

### 关键数据结构

#### LocalizationService - 定位服务
```rust
pub struct LocalizationService {
    triangulator: Triangulator,           // 2D 三角定位
    depth_estimator: DepthEstimator,      // 深度估计
    position_fuser: PositionFuser,        // 位置融合
}
```

**设计模式**：外观模式（Facade Pattern）
- 隐藏内部组件复杂性
- 提供简化的统一接口
- 支持依赖注入便于测试

#### PositionFuser - 位置融合器
```rust
pub struct PositionFuser {
    history: parking_lot::RwLock<Vec<PositionEstimate>>,  // 位置历史
    max_history: usize,                                    // 最大历史长度：20
}

pub struct PositionEstimate {
    pub position: Coordinates3D,
    pub timestamp: chrono::DateTime<chrono::Utc>,
    pub source: EstimateSource,    // 估计来源
    pub weight: f64,               // 用户自定义权重
}

pub enum EstimateSource {
    RssiTriangulation,   // RSSI 三角定位 (权重 0.7)
    TimeOfArrival,       // 到达时间 (权重 1.0)
    CsiFingerprint,      // CSI 指纹 (权重 0.8)
    AngleOfArrival,      // 到达角 (权重 0.9)
    DepthEstimation,     // 深度估计 (权重 0.6)
    Fused,               // 已融合结果 (权重 1.0)
}
```

**并发设计**：
- 使用 `parking_lot::RwLock` 保护历史记录
- 读多写少场景优化
- 避免 `std::sync::RwLock` 的毒锁问题

### 核心算法流程

#### 1. 位置估计主流程 (`LocalizationService::estimate_position`)

```
输入: vitals (生命体征读数), zone (扫描区域)
输出: Option<Coordinates3D>

流程:
1. 获取传感器位置
   sensors = zone.sensor_positions()
   
2. 检查传感器数量
   if sensors.len() < 3: return None

3. 模拟/获取 RSSI 测量值
   rssi_values = simulate_rssi_measurements(sensors, vitals)
   // 注意：当前实现返回空向量（无硬件连接）

4. 2D 三角定位
   position_2d = triangulator.estimate_position(sensors, &rssi_values)?

5. 深度估计
   debris_profile = estimate_debris_profile(zone)  // 默认剖面
   signal_attenuation = calculate_signal_attenuation(&rssi_values)
   depth_estimate = depth_estimator.estimate_depth(
       signal_attenuation, 0.0, &debris_profile
   )?

6. 组合为 3D 位置
   position_3d = Coordinates3D::new(
       position_2d.x,
       position_2d.y,
       -depth_estimate.depth,  // 负值表示地下
       combine_uncertainties(&position_2d.uncertainty, &depth_estimate)
   )
```

**关键问题**：
当前 `simulate_rssi_measurements()` 返回空向量，导致实际定位功能**无法工作**：
```rust
fn simulate_rssi_measurements(&self, ...) -> Vec<(String, f64)> {
    tracing::warn!("No sensor hardware connected...");
    vec![]  // 返回空，导致后续计算失败
}
```

#### 2. 加权融合算法 (`PositionFuser::fuse`)

```
输入: estimates (位置估计数组)
输出: Option<Coordinates3D>

算法:
1. 若 estimates 为空: return None
2. 若只有一个估计: return 该估计

3. 加权平均计算:
   total_weight = 0
   sum_x = sum_y = sum_z = 0
   
   for estimate in estimates:
       weight = calculate_weight(estimate)
       total_weight += weight
       sum_x += estimate.position.x * weight
       sum_y += estimate.position.y * weight
       sum_z += estimate.position.z * weight
   
   fused_x = sum_x / total_weight
   fused_y = sum_y / total_weight
   fused_z = sum_z / total_weight

4. 计算融合后不确定性:
   fused_uncertainty = calculate_fused_uncertainty(estimates)
```

**权重计算公式**：
```rust
fn calculate_weight(&self, estimate: &PositionEstimate) -> f64 {
    // 数据源基础可靠性
    let source_weight = match estimate.source {
        EstimateSource::TimeOfArrival => 1.0,      // 最可靠
        EstimateSource::AngleOfArrival => 0.9,
        EstimateSource::CsiFingerprint => 0.8,
        EstimateSource::RssiTriangulation => 0.7,
        EstimateSource::DepthEstimation => 0.6,    // 相对不可靠
        EstimateSource::Fused => 1.0,
    };
    
    // 不确定性调整（误差越小，权重越高）
    let uncertainty_factor = 1.0 / (1.0 + estimate.position.uncertainty.horizontal_error);
    
    // 用户自定义权重
    let user_weight = estimate.weight;
    
    source_weight * uncertainty_factor * user_weight
}
```

**权重设计依据**：
| 数据源 | 权重 | 理由 |
|-------|------|------|
| TimeOfArrival | 1.0 | 纳秒级精度，理论误差 <1m |
| AngleOfArrival | 0.9 | 需要天线阵列，精度较高 |
| CsiFingerprint | 0.8 | 依赖训练数据，环境变化敏感 |
| RssiTriangulation | 0.7 | 易受多径和遮挡影响 |
| DepthEstimation | 0.6 | 材料不确定性大，误差较高 |

#### 3. 时序平滑算法 (`PositionFuser::fuse_with_history`)

使用**指数加权移动平均（EWMA）**：

```rust
pub fn fuse_with_history(&self, current: &PositionEstimate) -> Option<Coordinates3D> {
    // 添加到历史
    self.add_estimate(current.clone());
    
    let history = self.history.read();
    let alpha: f64 = 0.3;  // 平滑因子
    
    let mut smoothed = current.position.clone();
    
    // 从近到远遍历历史（跳过当前）
    for (i, estimate) in history.iter().rev().enumerate().skip(1) {
        // 指数衰减权重
        let weight = alpha * (1.0 - alpha).powi(i as i32);
        
        smoothed.x = smoothed.x * (1.0 - weight) + estimate.position.x * weight;
        smoothed.y = smoothed.y * (1.0 - weight) + estimate.position.y * weight;
        smoothed.z = smoothed.z * (1.0 - weight) + estimate.position.z * weight;
    }
    
    Some(smoothed)
}
```

**平滑因子 α = 0.3 的含义**：
- 当前值权重：30%
- 历史值权重：70%（指数衰减）
- 平衡响应速度与噪声抑制

#### 4. 不确定性组合

**水平与深度不确定性组合**：
```rust
fn combine_uncertainties(
    &self,
    horizontal: &LocationUncertainty,
    depth: &DepthEstimate,
) -> LocationUncertainty {
    LocationUncertainty {
        horizontal_error: horizontal.horizontal_error,
        vertical_error: depth.uncertainty,
        // 几何平均综合置信度
        confidence: (horizontal.confidence * depth.confidence).sqrt(),
    }
}
```

**多估计融合后的不确定性**：
```rust
fn calculate_fused_uncertainty(&self, estimates: &[PositionEstimate]) -> LocationUncertainty {
    let n = estimates.len() as f64;
    
    // 平均误差
    let avg_h_error = estimates.iter()
        .map(|e| e.position.uncertainty.horizontal_error)
        .sum::<f64>() / n;
    
    let avg_v_error = estimates.iter()
        .map(|e| e.position.uncertainty.vertical_error)
        .sum::<f64>() / n;
    
    // 不确定性降低因子（估计越多，不确定性越低）
    // 1/sqrt(n) 是独立测量的理论改善
    let reduction = (1.0 / n.sqrt()).max(0.5);  // 最多降低 50%
    
    LocationUncertainty {
        horizontal_error: avg_h_error * reduction,
        vertical_error: avg_v_error * reduction,
        // 置信度随估计数量增加
        confidence: (0.95 * (1.0 + (n - 1.0) * 0.02)).min(0.99),
    }
}
```

### RSSI 模拟与衰减计算

#### 信号衰减计算
```rust
fn calculate_signal_attenuation(&self, rssi_values: &[(String, f64)]) -> f64 {
    if rssi_values.is_empty() {
        return 0.0;
    }
    
    const REFERENCE_RSSI: f64 = -30.0;  // 表面参考值
    
    let avg_rssi: f64 = rssi_values.iter()
        .map(|(_, r)| r)
        .sum::<f64>() / rssi_values.len() as f64;
    
    // 衰减 = 参考值 - 平均 RSSI
    (REFERENCE_RSSI - avg_rssi).max(0.0)
}
```

**参考值 -30dBm 的选取**：
- 典型开放环境下 1 米距离的 RSSI
- 实际衰减 = 测量值 - 参考值

## 关键代码路径与文件引用

### 内部模块依赖

```
fusion.rs
├── LocalizationService
│   ├── estimate_position() [主入口]
│   │   ├── simulate_rssi_measurements() [当前返回空]
│   │   ├── triangulator.estimate_position() [triangulation.rs]
│   │   ├── depth_estimator.estimate_depth() [depth.rs]
│   │   └── combine_uncertainties() [私有]
│   └── with_config() [自定义配置构造]
│
└── PositionFuser
    ├── fuse() [多源融合]
    │   └── calculate_weight()
    │   └── calculate_fused_uncertainty()
    ├── fuse_with_history() [时序平滑]
    │   └── add_estimate()
    └── clear_history()
```

### 外部依赖

| 类型 | 路径 | 用途 |
|-----|------|------|
| Domain 类型 | `crate::domain::{Coordinates3D, LocationUncertainty, ScanZone, VitalSignsReading, DepthEstimate, DebrisProfile}` | 核心数据结构 |
| 三角定位 | `super::{Triangulator, TriangulationConfig}` | 2D 位置估计 |
| 深度估计 | `super::{DepthEstimator, DepthEstimatorConfig}` | 深度计算 |

### 被调用方

| 文件 | 调用点 | 用途 |
|-----|-------|------|
| `lib.rs` | `DisasterResponse::scan_cycle()` | 扫描循环中的位置估计 |
| `lib.rs` | `DisasterResponse::new()` | 初始化定位服务 |

### 公开 API

```rust
// 在 lib.rs 中重导出
pub use localization::{
    Triangulator, TriangulationConfig,
    DepthEstimator, DepthEstimatorConfig,
    PositionFuser, LocalizationService,
};
```

## 依赖与外部交互

### 编译时依赖

```toml
[dependencies]
# 并发原语
parking_lot = "0.12"

# 时间处理
chrono = { version = "0.4", features = ["serde"] }

# 日志
tracing = "0.1"
```

### 运行时数据流

```
┌─────────────────────────────────────────────────────────────────┐
│                     DisasterResponse                            │
│                         (主协调器)                               │
└─────────────────────┬───────────────────────────────────────────┘
                      │ scan_cycle()
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                   LocalizationService                           │
│                      (外观/门面模式)                              │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Triangulator  │ DepthEstimator  │      PositionFuser          │
│   (2D 定位)      │  (深度估计)      │      (位置融合)              │
│                 │                 │                             │
│  • RSSI→距离    │  • 衰减→深度    │  • 多源加权融合              │
│  • 最小二乘     │  • 材料推断     │  • 时序平滑                  │
│  • GDOP 计算    │  • 多径辅助     │  • 不确定性管理              │
└─────────────────┴─────────────────┴─────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│              Coordinates3D (x, y, z, uncertainty)               │
└─────────────────────────────────────────────────────────────────┘
```

### 与硬件层的交互限制

**当前状态**：
`simulate_rssi_measurements()` 明确返回空向量，并记录警告：
```rust
tracing::warn!(
    "No sensor hardware connected. \
     Real RSSI readings require ESP32 mesh (ADR-012) \
     or Linux WiFi interface (ADR-013)."
);
```

**依赖的 ADR**：
- ADR-012: ESP32 Mesh 网络规范
- ADR-013: Linux WiFi 接口规范

## 风险、边界与改进建议

### 关键风险

#### 1. 硬件未连接导致定位失效
**问题**：`simulate_rssi_measurements()` 返回空向量，导致 `estimate_position()` 返回 `None`

**影响**：当前实现**无法执行实际定位**，仅提供框架

**缓解措施**：
```rust
// 建议：添加模拟数据模式用于测试
pub enum RssiSource {
    Hardware,      // 真实硬件
    Simulation,    // 模拟数据（用于测试）
    FileReplay,    // 文件回放
}

impl LocalizationService {
    pub fn with_rssi_source(mut self, source: RssiSource) -> Self {
        self.rssi_source = source;
        self
    }
}
```

#### 2. 权重硬编码缺乏自适应
**问题**：数据源权重是固定的经验值，未考虑实际环境

**示例场景**：
- 在金属丰富的环境中，RSSI 可能完全不可靠
- 在视距 (LOS) 环境下，TOA 权重应更高

**建议**：
```rust
pub struct AdaptiveWeightConfig {
    pub enable_adaptive: bool,
    pub environment_type: EnvironmentType,  // Indoor, Outdoor, Rubble
    pub learning_rate: f64,                  // 在线学习率
}

// 根据环境动态调整权重
fn adjust_weights_for_environment(&mut self, env: EnvironmentType) {
    match env {
        EnvironmentType::MetalRich => {
            self.weights.rssi = 0.3;  // 降低 RSSI 权重
            self.weights.toa = 1.0;   // 保持 TOA
        }
        EnvironmentType::LineOfSight => {
            self.weights.aoa = 1.0;   // 提高 AOA
        }
        // ...
    }
}
```

#### 3. 时序平滑参数固定
**问题**：EWMA 的 α=0.3 对所有场景固定

**影响**：
- 快速移动场景：响应滞后
- 静止场景：噪声抑制不足

**建议**：
```rust
// 自适应平滑因子
fn adaptive_alpha(velocity_estimate: f64) -> f64 {
    // 高速移动时增加 α（更快响应）
    // 静止时减小 α（更强平滑）
    (0.1 + 0.4 * (1.0 - (-velocity_estimate).exp())).min(0.5)
}
```

#### 4. 历史记录内存使用
**问题**：固定 20 条历史记录，在嵌入式设备上可能过多

**建议**：
```rust
pub struct PositionFuserConfig {
    pub max_history: usize,
    pub memory_limit_bytes: Option<usize>,
}

impl PositionFuser {
    pub fn with_config(config: PositionFuserConfig) -> Self {
        Self {
            max_history: config.max_history,
            history: RwLock::new(Vec::with_capacity(config.max_history)),
        }
    }
}
```

### 测试覆盖分析

当前测试：
- ✅ 单估计融合（恒等测试）
- ✅ 多估计融合（加权平均验证）
- ✅ 融合后不确定性降低验证
- ✅ LocalizationService 构造测试

**缺失测试**：
- `fuse_with_history()` 时序平滑
- `clear_history()` 历史清理
- 不同 `EstimateSource` 的权重验证
- 边界条件（空历史、单传感器等）
- 并发安全测试（多线程 add/fuse）

### 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 备注 |
|-----|-----------|-----------|------|
| `fuse()` | O(n) | O(1) | n = 估计数量 |
| `fuse_with_history()` | O(h) | O(h) | h = 历史长度（最大20） |
| `add_estimate()` | O(1) amortized | O(h) | 可能触发内存分配 |
| `estimate_position()` | O(s) | O(1) | s = 传感器数量 |

### 改进方向

1. **实现真正的 RSSI 获取**：
   - 集成 ESP32 串口通信
   - 实现 Intel 5300 CSI 工具接口
   - 添加 UDP 接收器

2. **引入卡尔曼滤波**：
   ```rust
   pub struct KalmanPositionFuser {
       state: Vector4<f64>,  // [x, y, z, v]
       covariance: Matrix4<f64>,
       process_noise: Matrix4<f64>,
       measurement_noise: Matrix3<f64>,
   }
   ```

3. **支持异步定位**：
   ```rust
   impl LocalizationService {
       pub async fn estimate_position_async(&self, ...) -> Option<Coordinates3D> {
           // 并行执行三角定位和深度估计
           let (pos_2d, depth) = tokio::join!(
               self.triangulator.estimate_position_async(...),
               self.depth_estimator.estimate_depth_async(...)
           );
           // ...
       }
   }
   ```

4. **添加定位质量评估**：
   ```rust
   pub struct LocalizationQuality {
       pub gdop: f64,              // 几何精度因子
       pub consistency_score: f64,  // 多源一致性
       pub coverage_score: f64,     // 传感器覆盖度
   }
   ```
