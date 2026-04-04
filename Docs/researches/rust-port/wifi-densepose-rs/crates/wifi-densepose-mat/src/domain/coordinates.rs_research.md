# coordinates.rs 深度研究文档

## 场景与职责

`coordinates.rs` 是 WiFi-DensePose MAT 系统的**空间定位核心模块**，负责定义和管理灾难救援场景中的 3D 坐标系统、位置不确定性估计以及废墟穿透信号衰减模型。在 WiFi CSI 信号穿透废墟探测幸存者的场景中，准确的 3D 定位和信号衰减估计是成功救援的关键。

该模块在整体架构中的位置：
- **所属 crate**: `wifi-densepose-mat`
- **所属模块**: `domain` (领域层)
- **上下游关系**:
  - 上游：由 `localization/` 模块调用进行位置计算
  - 下游：被 `survivor.rs` (幸存者位置)、`alert.rs` (警报位置)、`disaster_event.rs` (检测位置) 依赖
  - 关联：`ml/debris_model.rs` 共享废墟穿透模型概念

## 功能点目的

### 1. 3D 坐标系统 (`Coordinates3D`)
- **目的**: 定义幸存者相对于参考点的精确 3D 位置
- **坐标系设计**:
  - X: 东西方向偏移（米）
  - Y: 南北方向偏移（米）
  - Z: 垂直偏移（负值表示地表以下，用于表示被埋深度）
- **不确定性集成**: 每个坐标点都包含位置不确定性估计
- **关键计算**:
  - 3D 欧几里得距离
  - 水平 2D 距离（忽略深度）
  - 深度计算（正值表示被埋深度）

### 2. 位置不确定性 (`LocationUncertainty`)
- **目的**: 量化位置估计的可信度，为救援决策提供依据
- **统计参数**:
  - `horizontal_error`: 95% 置信水平的水平误差半径（米）
  - `vertical_error`: 95% 置信水平的垂直误差（米）
  - `confidence`: 置信水平（0.0-1.0，默认 0.95）
- **传感器融合**: `combine()` 方法支持多传感器数据融合，降低不确定性
- **可操作性判断**: `is_actionable()` 判断位置精度是否足以支持救援行动

### 3. 深度估计 (`DepthEstimate`)
- **目的**: 估计幸存者被埋深度及废墟特性，评估救援难度
- **深度分类**:
  - `is_shallow()`: < 1.5m（较易救援）
  - `is_moderate()`: 1.5m - 3.0m（中等难度）
  - `is_deep()`: ≥ 3.0m（困难救援）
- **不确定性范围**: 提供最小/最大可能深度

### 4. 废墟剖面 (`DebrisProfile`)
- **目的**: 描述传感器与幸存者之间的废墟材料特性，用于信号衰减预测
- **组成要素**:
  - `primary_material`: 主要材料类型
  - `void_fraction`: 空隙率（0.0-1.0，越高表示更多空气间隙）
  - `moisture_content`: 湿度水平（影响信号传播）
  - `metal_content`: 金属含量（阻挡信号）
- **信号衰减计算**: `attenuation_factor()` 综合计算信号衰减系数
- **穿透性判断**: `is_penetrable()` 判断废墟是否允许良好信号穿透

### 5. 废墟材料类型 (`DebrisMaterial`)
- **目的**: 分类常见灾难废墟材料，提供各自的 RF 衰减系数
- **材料类型及衰减系数 (dB/m)**:
  | 材料 | 衰减系数 | 典型场景 |
  |------|----------|----------|
  | Snow | 0.5 | 雪崩 |
  | Wood | 1.5 | 木结构倒塌 |
  | LightConcrete | 3.0 | 轻质混凝土 |
  | Soil | 4.0 | 山体滑坡 |
  | Mixed | 4.5 | 典型建筑倒塌 |
  | HeavyConcrete | 6.0 | 钢筋混凝土 |
  | Metal | 20.0 | 工业事故 |

### 6. 湿度水平 (`MoistureLevel`)
- **目的**: 量化废墟湿度对信号衰减的影响
- **衰减倍数**:
  - Dry: 1.0x
  - Damp: 1.3x
  - Wet: 1.8x
  - Saturated: 2.5x

### 7. 金属含量 (`MetalContent`)
- **目的**: 评估金属对 WiFi 信号的阻挡程度
- **级别**: None, Low, Moderate, High, Blocking

## 具体技术实现

### 关键数据结构

```rust
// 3D 坐标点
pub struct Coordinates3D {
    pub x: f64,  // 东-西偏移（米）
    pub y: f64,  // 北-南偏移（米）
    pub z: f64,  // 垂直偏移（负值 = 地下）
    pub uncertainty: LocationUncertainty,
}

// 位置不确定性
pub struct LocationUncertainty {
    pub horizontal_error: f64,  // 95% 置信水平水平误差（米）
    pub vertical_error: f64,    // 95% 置信水平垂直误差（米）
    pub confidence: f64,        // 0.0-1.0
}

// 深度估计
pub struct DepthEstimate {
    pub depth: f64,
    pub uncertainty: f64,
    pub debris_profile: DebrisProfile,
    pub confidence: f64,
}

// 废墟剖面
pub struct DebrisProfile {
    pub primary_material: DebrisMaterial,
    pub void_fraction: f64,
    pub moisture_content: MoistureLevel,
    pub metal_content: MetalContent,
}
```

### 关键算法

#### 1. 3D 距离计算
```rust
pub fn distance_to(&self, other: &Coordinates3D) -> f64 {
    let dx = self.x - other.x;
    let dy = self.y - other.y;
    let dz = self.z - other.z;
    (dx * dx + dy * dy + dz * dz).sqrt()
}
```

#### 2. 不确定性融合（传感器融合）
```rust
pub fn combine(&self, other: &LocationUncertainty) -> LocationUncertainty {
    // 基于置信度的加权
    let total_conf = self.confidence + other.confidence;
    let w1 = self.confidence / total_conf;
    let w2 = other.confidence / total_conf;

    // 方差倒数加权组合（多估计值 agreeing 时降低不确定性）
    let h_var1 = self.horizontal_error * self.horizontal_error;
    let h_var2 = other.horizontal_error * other.horizontal_error;
    let combined_h_var = 1.0 / (1.0/h_var1 + 1.0/h_var2);

    let v_var1 = self.vertical_error * self.vertical_error;
    let v_var2 = other.vertical_error * other.vertical_error;
    let combined_v_var = 1.0 / (1.0/v_var1 + 1.0/v_var2);

    LocationUncertainty {
        horizontal_error: combined_h_var.sqrt(),
        vertical_error: combined_v_var.sqrt(),
        confidence: (w1 * self.confidence + w2 * other.confidence).min(0.99),
    }
}
```

#### 3. 信号衰减计算
```rust
pub fn attenuation_factor(&self) -> f64 {
    let base = self.primary_material.attenuation_coefficient();
    let moisture_factor = self.moisture_content.attenuation_multiplier();
    let void_factor = 1.0 - (self.void_fraction * 0.3);  // 空隙减少衰减

    base * moisture_factor * void_factor
}
```

#### 4. 深度计算
```rust
pub fn depth(&self) -> f64 {
    -self.z.min(0.0)  // 仅当 z < 0 时返回正值深度
}

pub fn is_buried(&self) -> bool {
    self.z < 0.0
}
```

### 可操作性判断

```rust
pub fn is_actionable(&self) -> bool {
    // 水平误差 ≤ 3 米且置信度 ≥ 0.8 视为可行动
    self.horizontal_error <= 3.0 && self.confidence >= 0.8
}
```

## 关键代码路径与文件引用

### 当前文件内关键路径

| 行号 | 代码元素 | 说明 |
|------|----------|------|
| 4-62 | `Coordinates3D` | 3D 坐标结构及方法 |
| 64-133 | `LocationUncertainty` | 不确定性估计及融合 |
| 135-189 | `DepthEstimate` | 深度估计及分类 |
| 191-231 | `DebrisProfile` | 废墟剖面及衰减计算 |
| 233-265 | `DebrisMaterial` | 材料类型及衰减系数 |
| 267-292 | `MoistureLevel` | 湿度水平 |
| 294-308 | `MetalContent` | 金属含量 |
| 310-371 | Tests | 单元测试 |

### 外部依赖文件

| 文件路径 | 依赖内容 | 用途 |
|----------|----------|------|
| `domain/survivor.rs` | `Coordinates3D` | 存储幸存者位置 |
| `domain/alert.rs` | `Coordinates3D` | 警报位置信息 |
| `domain/disaster_event.rs` | `Coordinates3D` | 检测位置记录 |
| `localization/triangulation.rs` | `Coordinates3D` | 三角定位计算 |
| `ml/debris_model.rs` | `DebrisProfile` 概念 | 机器学习废墟模型 |

### 调用链示例

```
DisasterResponse::scan_cycle() (lib.rs:451)
  → LocalizationService::estimate_position() (localization/mod.rs)
    → Coordinates3D::new() (coordinates.rs:19)
    → LocationUncertainty::combine() (coordinates.rs:112)
  → Survivor::update_location() (survivor.rs:293)
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `serde` (optional) | 序列化支持 |

### 特征实现

- `Debug`: 所有类型的调试输出
- `Clone`: 深拷贝支持
- `Default`: 合理默认值（不确定性默认 2m 水平/1m 垂直/95% 置信度）
- `PartialEq`/`Eq`: 枚举类型比较

### 常量定义

```rust
// 默认不确定性值
horizontal_error: 2.0  // 2 米默认水平不确定性
vertical_error: 1.0    // 1 米默认垂直不确定性
confidence: 0.95       // 95% 默认置信度

// 可操作性阈值
horizontal_error <= 3.0 && confidence >= 0.8

// 深度分类阈值
shallow: < 1.5m
moderate: 1.5m - 3.0m
deep: >= 3.0m
```

## 风险、边界与改进建议

### 当前风险

1. **不确定性融合算法假设**
   - 当前使用方差倒数加权，假设误差服从正态分布
   - 风险：实际 CSI 定位误差可能非正态分布
   - 建议：基于实际数据校准融合算法

2. **信号衰减模型简化**
   - 使用线性衰减系数，实际可能非线性
   - 风险：深度估计误差
   - 建议：与 `ml/debris_model.rs` 集成，使用 ML 预测

3. **浮点精度累积**
   - 多次距离计算和不确定性融合可能导致精度损失
   - 建议：考虑使用 f32 替代 f64 以平衡精度和性能

### 边界情况

1. **Z 坐标正值**
   - `depth()` 方法使用 `z.min(0.0)`，正值 Z 返回 0 深度
   - 边界：空中目标（如多层建筑）深度为 0

2. **不确定性融合上限**
   - `combine()` 方法将置信度上限限制为 0.99
   - 边界：无法达到 100% 置信度

3. **多边形面积计算**
   - 使用鞋带公式，要求至少 3 个顶点
   - 边界：少于 3 个顶点返回 0 面积

4. **空隙率影响**
   - `void_factor = 1.0 - (void_fraction * 0.3)`
   - 边界：空隙率 100% 时仍有 70% 衰减（简化模型局限）

### 改进建议

1. **坐标系转换支持**
   ```rust
   // 建议添加
   impl Coordinates3D {
       pub fn to_wgs84(&self, reference: &Wgs84Point) -> Wgs84Point;
       pub fn from_wgs84(point: &Wgs84Point, reference: &Wgs84Point) -> Self;
   }
   ```

2. **不确定性可视化**
   ```rust
   // 建议添加
   impl LocationUncertainty {
       pub fn confidence_ellipse(&self) -> Ellipse;  // 用于地图显示
       pub fn contains_point(&self, point: &Coordinates3D, target: &Coordinates3D) -> bool;
   }
   ```

3. **动态衰减模型**
   ```rust
   // 建议添加
   pub struct DynamicDebrisModel {
       profile: DebrisProfile,
       frequency_ghz: f64,  // WiFi 频段影响
       temperature: f64,    // 温度影响湿度传导
   }
   ```

4. **批量坐标操作**
   ```rust
   // 建议添加
   pub fn cluster_coordinates(points: &[Coordinates3D], threshold: f64) -> Vec<Vec<Coordinates3D>>;
   pub fn centroid(points: &[Coordinates3D]) -> Coordinates3D;
   ```

5. **增强测试覆盖**
   - 当前：基本距离、深度、不确定性融合
   - 缺失：极端坐标值、大规模点集性能、边界条件测试

6. **与 ML 模型集成**
   ```rust
   // 建议：在 debris_model.rs 中
   impl DebrisProfile {
       pub fn from_ml_prediction(prediction: &MlDebrisPrediction) -> Self;
   }
   ```
