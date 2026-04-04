# scan_zone.rs 深度研究文档

## 场景与职责

`scan_zone.rs` 是 WiFi-DensePose MAT 系统的**扫描区域管理核心模块**，负责定义和管理 WiFi CSI 信号扫描的地理区域。在灾难救援场景中，扫描区域代表了需要被监控的具体地理范围，系统在这些区域内使用 WiFi 信号探测幸存者的生命体征。

该模块在整体架构中的位置：
- **所属 crate**: `wifi-densepose-mat`
- **所属模块**: `domain` (领域层)
- **上下游关系**:
  - 上游：由 `DisasterEvent` 聚合根管理
  - 下游：被 `localization/` 模块用于定位计算
  - 关联：与 `events.rs` 的区域事件紧密相关

## 功能点目的

### 1. 扫描区域身份标识 (`ScanZoneId`)
- **目的**: 为每个扫描区域提供全局唯一标识符
- **实现**: 基于 UUID v4 的 newtype 模式封装
- **特性**: 支持 Display trait，支持 serde 序列化

### 2. 区域边界定义 (`ZoneBounds`)
- **目的**: 支持多种几何形状定义扫描区域
- **支持形状**:
  - `Rectangle`: 矩形区域（min_x, min_y, max_x, max_y）
  - `Circle`: 圆形区域（center_x, center_y, radius）
  - `Polygon`: 多边形区域（顶点列表）
- **几何运算**:
  - `area()`: 计算区域面积（使用鞋带公式计算多边形面积）
  - `contains(x, y)`: 判断点是否在区域内（使用射线投射算法）
  - `center()`: 计算区域中心点

### 3. 区域状态管理 (`ZoneStatus`)
- **目的**: 跟踪扫描区域的运行状态
- **状态定义**:
  - `Active`: 活跃扫描中
  - `Paused`: 暂停（临时）
  - `Complete`: 扫描完成
  - `Inaccessible`: 无法进入
  - `Deactivated`: 已停用

### 4. 扫描参数 (`ScanParameters`)
- **目的**: 配置扫描的灵敏度和精度
- **参数**:
  - `sensitivity`: 检测灵敏度（0.0-1.0，默认 0.8）
  - `max_depth`: 最大扫描深度（米，默认 5.0）
  - `resolution`: 扫描分辨率（Quick/Standard/High/Maximum）
  - `enhanced_breathing`: 启用增强呼吸检测
  - `heartbeat_detection`: 启用心跳检测（更敏感但更慢）
- **分辨率时间倍率**:
  - Quick: 0.5x
  - Standard: 1.0x
  - High: 2.0x
  - Maximum: 4.0x

### 5. 传感器位置 (`SensorPosition`)
- **目的**: 定义 WiFi 传感器（发射器/接收器）的位置和状态
- **字段**:
  - `id`: 传感器标识符
  - `x, y, z`: 3D 坐标（z 为离地高度）
  - `sensor_type`: 传感器类型（Transmitter/Receiver/Transceiver）
  - `is_operational`: 是否运行中

### 6. 扫描区域实体 (`ScanZone`)
- **目的**: 完整的扫描区域领域对象
- **核心职责**:
  - 管理传感器集合
  - 跟踪扫描统计（扫描次数、检测次数）
  - 状态转换（暂停、恢复、完成）
  - 验证定位能力（至少 3 个运行中传感器）

## 具体技术实现

### 关键数据结构

```rust
// 扫描区域ID
pub struct ScanZoneId(Uuid);

// 区域边界枚举
pub enum ZoneBounds {
    Rectangle { min_x, min_y, max_x, max_y },
    Circle { center_x, center_y, radius },
    Polygon { vertices: Vec<(f64, f64)> },
}

// 区域状态
pub enum ZoneStatus {
    Active, Paused, Complete, Inaccessible, Deactivated,
}

// 扫描参数
pub struct ScanParameters {
    pub sensitivity: f64,
    pub max_depth: f64,
    pub resolution: ScanResolution,
    pub enhanced_breathing: bool,
    pub heartbeat_detection: bool,
}

// 扫描分辨率
pub enum ScanResolution {
    Quick, Standard, High, Maximum,
}

// 传感器位置
pub struct SensorPosition {
    pub id: String,
    pub x, y, z: f64,
    pub sensor_type: SensorType,
    pub is_operational: bool,
}

// 传感器类型
pub enum SensorType {
    Transmitter, Receiver, Transceiver,
}

// 扫描区域实体
pub struct ScanZone {
    id: ScanZoneId,
    name: String,
    bounds: ZoneBounds,
    sensor_positions: Vec<SensorPosition>,
    parameters: ScanParameters,
    status: ZoneStatus,
    created_at: DateTime<Utc>,
    last_scan: Option<DateTime<Utc>>,
    scan_count: u32,
    detections_count: u32,
}
```

### 关键算法

#### 1. 多边形面积计算（鞋带公式）
```rust
pub fn area(&self) -> f64 {
    match self {
        ZoneBounds::Polygon { vertices } => {
            if vertices.len() < 3 {
                return 0.0;
            }
            let mut area = 0.0;
            let n = vertices.len();
            for i in 0..n {
                let j = (i + 1) % n;
                area += vertices[i].0 * vertices[j].1;
                area -= vertices[j].0 * vertices[i].1;
            }
            (area / 2.0).abs()
        }
        // ... 其他形状
    }
}
```

#### 2. 点在多边形内判断（射线投射算法）
```rust
pub fn contains(&self, x: f64, y: f64) -> bool {
    match self {
        ZoneBounds::Polygon { vertices } => {
            if vertices.len() < 3 {
                return false;
            }
            let mut inside = false;
            let n = vertices.len();
            let mut j = n - 1;
            for i in 0..n {
                let (xi, yi) = vertices[i];
                let (xj, yj) = vertices[j];
                if ((yi > y) != (yj > y))
                    && (x < (xj - xi) * (y - yi) / (yj - yi) + xi)
                {
                    inside = !inside;
                }
                j = i;
            }
            inside
        }
        // ... 其他形状
    }
}
```

#### 3. 定位能力验证
```rust
pub fn has_sufficient_sensors(&self) -> bool {
    // 2D 定位至少需要 3 个传感器
    self.sensor_positions.iter()
        .filter(|s| s.is_operational)
        .count() >= 3
}
```

#### 4. 扫描记录
```rust
pub fn record_scan(&mut self, found_detections: u32) {
    self.last_scan = Some(Utc::now());
    self.scan_count += 1;
    self.detections_count += found_detections;
}
```

## 关键代码路径与文件引用

### 当前文件内关键路径

| 行号 | 代码元素 | 说明 |
|------|----------|------|
| 6-33 | `ScanZoneId` | 区域唯一标识符 |
| 35-162 | `ZoneBounds` | 区域边界定义及几何运算 |
| 164-178 | `ZoneStatus` | 区域状态枚举 |
| 180-232 | `ScanParameters`/`ScanResolution` | 扫描参数配置 |
| 234-262 | `SensorPosition`/`SensorType` | 传感器定义 |
| 264-415 | `ScanZone` | 扫描区域实体 |
| 417-494 | Tests | 单元测试 |

### 外部依赖文件

| 文件路径 | 依赖内容 | 用途 |
|----------|----------|------|
| `domain/disaster_event.rs` | `ScanZone` | 聚合根管理 |
| `domain/events.rs` | `ZoneEvent` | 区域事件生成 |
| `localization/triangulation.rs` | `ZoneBounds` | 定位计算 |
| `lib.rs` | `DisasterResponse::scan_cycle()` | 扫描循环 |

### 调用链

```
DisasterResponse::scan_cycle() (lib.rs:451)
  → for zone in event.zones() (lib.rs:461)
    → zone.status() != &ZoneStatus::Active (lib.rs:462)
    → detection_pipeline.process_zone(zone) (lib.rs:467)
    → zone.record_scan() (通过事件更新)
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 时间戳处理 |
| `uuid` | UUID 生成 |
| `serde` (optional) | 序列化支持 |

### 特征实现

- `Debug`: 所有类型的调试输出
- `Clone`: 深拷贝支持
- `PartialEq`/`Eq`/`Hash`: 用于比较和集合
- `Display`: `ScanZoneId` 的用户友好表示
- `Default`: 合理的默认参数

## 风险、边界与改进建议

### 当前风险

1. **多边形有效性未验证**
   - `ZoneBounds::polygon()` 接受任意顶点列表
   - 风险：自相交多边形、重复顶点导致面积计算错误
   - 建议：添加多边形验证（简单多边形检查）

2. **传感器位置无验证**
   - 传感器可以放置在区域外
   - 风险：定位计算可能产生异常结果
   - 建议：添加传感器位置验证

3. **扫描次数溢出**
   - `scan_count` 和 `detections_count` 是 `u32`
   - 风险：极长时间运行可能溢出
   - 建议：使用 `u64` 或添加溢出保护

4. **分辨率时间倍率线性假设**
   - 实际扫描时间可能非线性增长
   - 风险：时间估计不准确
   - 建议：基于实际测量校准倍率

### 边界情况

1. **空多边形**
   - 顶点少于 3 个时，面积返回 0.0，contains 返回 false
   - 边界：已处理，但可能需要警告

2. **圆形边界点**
   - 点在圆边界上时，contains 返回 true（<= 半径）
   - 边界：符合预期

3. **传感器全部离线**
   - `has_sufficient_sensors()` 返回 false
   - 边界：需要调用方处理

4. **暂停后恢复**
   - `resume()` 仅在当前状态为 Paused 时生效
   - 边界：其他状态调用无效果

### 改进建议

1. **多边形验证**
   ```rust
   impl ZoneBounds {
       pub fn is_valid(&self) -> bool {
           match self {
               ZoneBounds::Polygon { vertices } => {
                   // 检查至少 3 个顶点
                   // 检查不自相交
                   // 检查无重复顶点
               }
               _ => true,
           }
       }
   }
   ```

2. **传感器位置验证**
   ```rust
   impl ScanZone {
       pub fn validate_sensors(&self) -> Vec<ValidationError> {
           self.sensor_positions.iter()
               .filter(|s| !self.bounds.contains(s.x, s.y))
               .map(|s| ValidationError::SensorOutsideZone(s.id.clone()))
               .collect()
       }
   }
   ```

3. **扫描统计持久化**
   ```rust
   impl ScanZone {
       pub fn export_stats(&self) -> ZoneStatistics {
           ZoneStatistics {
               scan_count: self.scan_count,
               detections_count: self.detections_count,
               average_detections_per_scan: self.detections_count as f64 / self.scan_count.max(1) as f64,
               last_scan: self.last_scan,
               total_scan_time: /* 计算总扫描时间 */,
           }
       }
   }
   ```

4. **动态参数调整**
   ```rust
   impl ScanZone {
       pub fn adjust_sensitivity(&mut self, detection_rate: f64) {
           // 根据检测率自动调整灵敏度
           if detection_rate < 0.1 {
               self.parameters.sensitivity = (self.parameters.sensitivity + 0.1).min(1.0);
           } else if detection_rate > 0.5 {
               self.parameters.sensitivity = (self.parameters.sensitivity - 0.1).max(0.0);
           }
       }
   }
   ```

5. **区域重叠检测**
   ```rust
   pub fn zones_overlap(a: &ZoneBounds, b: &ZoneBounds) -> bool {
       // 计算两个区域边界的交集
   }
   ```

6. **增强测试覆盖**
   - 当前：矩形、圆形、区域创建、传感器、状态转换
   - 缺失：多边形复杂场景、边界点、大规模传感器、并发修改
