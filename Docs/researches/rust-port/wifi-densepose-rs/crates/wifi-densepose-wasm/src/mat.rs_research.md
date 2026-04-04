# WiFi-DensePose WASM Bindings - mat.rs 研究文档

## 场景与职责

`mat.rs` 是 WiFi-Mat（WiFi Material Analysis Technology）灾难响应仪表盘的 WebAssembly 绑定实现。该模块将 Rust 实现的灾害检测、幸存者追踪和区域管理功能暴露给浏览器 JavaScript 环境，支持实时灾害响应场景下的 Web 应用开发。

**核心职责：**
1. **灾害事件管理** - 创建、跟踪和关闭灾害事件（地震、建筑倒塌、山体滑坡等）
2. **扫描区域管理** - 支持矩形、圆形、多边形区域的定义和状态管理
3. **幸存者检测与追踪** - 模拟和记录幸存者位置、生命体征、分诊状态
4. **警报系统** - 基于分诊优先级自动生成和分发救援警报
5. **Canvas 渲染** - 提供浏览器 Canvas 2D 渲染辅助函数
6. **CSI 信号处理** - 接收和处理 WiFi CSI（Channel State Information）数据
7. **WebSocket 集成** - 支持实时数据流传输

**使用场景：**
- 灾害现场指挥中心的 Web 仪表盘
- 救援人员手持设备的实时位置追踪
- 基于 WiFi 信号的幸存者生命体征监测
- 多区域协同搜索救援任务管理

---

## 功能点目的

### 1. 枚举类型定义

#### JsDisasterType - 灾害类型
```rust
#[wasm_bindgen]
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum JsDisasterType {
    BuildingCollapse = 0,
    Earthquake = 1,
    Landslide = 2,
    Avalanche = 3,
    Flood = 4,
    MineCollapse = 5,
    Industrial = 6,
    TunnelCollapse = 7,
    Unknown = 8,
}
```

**目的：** 标准化灾害分类，支持 8 种常见灾害类型加未知类型。

#### JsTriageStatus - 分诊状态
```rust
#[wasm_bindgen]
pub enum JsTriageStatus {
    Immediate = 0,  // 红色 - 危及生命
    Delayed = 1,    // 黄色 - 严重但稳定
    Minor = 2,      // 绿色 - 可行走伤员
    Deceased = 3,   // 黑色 - 死亡
    Unknown = 4,    // 灰色 - 未知
}
```

**辅助方法：**
- `color()` - 返回 CSS 颜色代码（#ff0000, #ffcc00, #00cc00, #333333, #999999）
- `priority()` - 返回优先级数值（1-5，1 为最高）

#### JsZoneStatus - 区域状态
```rust
pub enum JsZoneStatus {
    Active = 0,       // 活跃扫描中
    Paused = 1,       // 暂停
    Complete = 2,     // 完成
    Inaccessible = 3, // 无法进入
}
```

#### JsAlertPriority - 警报优先级
```rust
pub enum JsAlertPriority {
    Critical = 0,  // 紧急
    High = 1,      // 高
    Medium = 2,    // 中
    Low = 3,       // 低
}
```

### 2. JavaScript 兼容数据结构

#### JsSurvivor - 幸存者数据
```rust
#[wasm_bindgen(getter_with_clone)]
pub struct JsSurvivor {
    pub id: String,
    pub zone_id: String,
    pub x: f64,                    // Canvas X 坐标（像素）
    pub y: f64,                    // Canvas Y 坐标（像素）
    pub depth: f64,                // 深度（米，负值表示被埋）
    pub triage_status: u8,         // 分诊状态编码
    pub triage_color: String,      // 分诊颜色
    pub confidence: f64,           // 检测置信度（0.0-1.0）
    pub breathing_rate: f64,       // 呼吸频率（次/分钟）
    pub heart_rate: f64,           // 心率（次/分钟）
    pub first_detected: String,    // ISO 8601 时间戳
    pub last_updated: String,
    pub is_deteriorating: bool,    // 是否恶化
}
```

**方法：**
- `triage()` - 获取分诊状态枚举
- `is_urgent()` - 检查是否需要紧急关注（Immediate 或 Delayed）

#### JsScanZone - 扫描区域
```rust
pub struct JsScanZone {
    pub id: String,
    pub name: String,
    pub zone_type: String,      // "rectangle", "circle", "polygon"
    pub status: u8,
    pub scan_count: u32,
    pub detection_count: u32,
    pub bounds_json: String,    // JSON 格式的边界定义
}
```

#### JsAlert - 警报
```rust
pub struct JsAlert {
    pub id: String,
    pub survivor_id: String,
    pub priority: u8,
    pub title: String,
    pub message: String,
    pub recommended_action: String,
    pub triage_status: u8,
    pub location_x: f64,
    pub location_y: f64,
    pub created_at: String,
    pub priority_color: String,
}
```

#### JsDashboardStats - 仪表盘统计
```rust
pub struct JsDashboardStats {
    pub total_survivors: u32,
    pub immediate_count: u32,
    pub delayed_count: u32,
    pub minor_count: u32,
    pub deceased_count: u32,
    pub unknown_count: u32,
    pub active_zones: u32,
    pub total_scans: u32,
    pub active_alerts: u32,
    pub elapsed_seconds: f64,
}
```

### 3. 内部状态管理

#### InternalSurvivor - 内部幸存者状态
```rust
struct InternalSurvivor {
    id: Uuid,
    zone_id: Uuid,
    x: f64,
    y: f64,
    depth: f64,
    triage_status: JsTriageStatus,
    confidence: f64,
    breathing_rate: Option<f64>,
    heart_rate: Option<f64>,
    first_detected: chrono::DateTime<chrono::Utc>,
    last_updated: chrono::DateTime<chrono::Utc>,
    is_deteriorating: bool,
    alert_sent: bool,
}
```

**转换方法：** `to_js()` - 转换为 JavaScript 兼容的 JsSurvivor

#### ZoneBounds - 区域边界变体
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]
enum ZoneBounds {
    Rectangle { x: f64, y: f64, width: f64, height: f64 },
    Circle { center_x: f64, center_y: f64, radius: f64 },
    Polygon { vertices: Vec<(f64, f64)> },
}
```

**几何运算：**
- `contains_point(x, y)` - 使用射线投射算法判断点是否在区域内

#### InternalZone - 内部区域状态
```rust
struct InternalZone {
    id: Uuid,
    name: String,
    bounds: ZoneBounds,
    status: JsZoneStatus,
    scan_count: u32,
    detection_count: u32,
}
```

#### InternalAlert - 内部警报状态
```rust
struct InternalAlert {
    id: Uuid,
    survivor_id: Uuid,
    priority: JsAlertPriority,
    title: String,
    message: String,
    recommended_action: String,
    triage_status: JsTriageStatus,
    location_x: f64,
    location_y: f64,
    created_at: chrono::DateTime<chrono::Utc>,
    acknowledged: bool,
}
```

#### DashboardState - 仪表盘状态容器
```rust
struct DashboardState {
    event_id: Option<Uuid>,
    disaster_type: JsDisasterType,
    event_start: Option<chrono::DateTime<chrono::Utc>>,
    location: (f64, f64),
    description: String,
    zones: HashMap<Uuid, InternalZone>,
    survivors: HashMap<Uuid, InternalSurvivor>,
    alerts: HashMap<Uuid, InternalAlert>,
    // JavaScript 回调函数
    on_survivor_detected: Option<js_sys::Function>,
    on_survivor_updated: Option<js_sys::Function>,
    on_alert_generated: Option<js_sys::Function>,
    on_zone_updated: Option<js_sys::Function>,
}
```

### 4. MatDashboard 主类

#### 构造与初始化
```rust
#[wasm_bindgen]
pub struct MatDashboard {
    state: Rc<RefCell<DashboardState>>,
}

#[wasm_bindgen(constructor)]
pub fn new() -> MatDashboard { ... }
```

使用 `Rc<RefCell<T>>` 模式实现内部可变性，支持在 WASM 环境中共享状态。

#### 事件管理 API

| 方法 | 功能 |
|------|------|
| `create_event(disaster_type, lat, lon, description)` | 创建灾害事件 |
| `get_event_id()` | 获取当前事件 ID |
| `get_disaster_type()` | 获取灾害类型 |
| `close_event()` | 关闭当前事件 |

#### 区域管理 API

| 方法 | 功能 |
|------|------|
| `add_rectangle_zone(name, x, y, width, height)` | 添加矩形区域 |
| `add_circle_zone(name, center_x, center_y, radius)` | 添加圆形区域 |
| `add_polygon_zone(name, vertices)` | 添加多边形区域 |
| `remove_zone(zone_id)` | 移除区域 |
| `set_zone_status(zone_id, status)` | 更新区域状态 |
| `get_zones()` | 获取所有区域 |
| `get_zone(zone_id)` | 获取特定区域 |

#### 幸存者管理 API

| 方法 | 功能 |
|------|------|
| `simulate_survivor_detection(x, y, depth, triage, confidence)` | 模拟幸存者检测 |
| `get_survivors()` | 获取所有幸存者 |
| `get_survivors_by_triage(triage)` | 按分诊状态筛选 |
| `get_survivor(survivor_id)` | 获取特定幸存者 |
| `mark_survivor_rescued(survivor_id)` | 标记为已救援 |
| `set_survivor_deteriorating(survivor_id, is_deteriorating)` | 设置恶化状态 |

#### 警报管理 API

| 方法 | 功能 |
|------|------|
| `get_alerts()` | 获取所有活动警报 |
| `acknowledge_alert(alert_id)` | 确认警报 |

#### 统计与回调 API

| 方法 | 功能 |
|------|------|
| `get_stats()` | 获取仪表盘统计 |
| `on_survivor_detected(callback)` | 注册幸存者检测回调 |
| `on_survivor_updated(callback)` | 注册幸存者更新回调 |
| `on_alert_generated(callback)` | 注册警报生成回调 |
| `on_zone_updated(callback)` | 注册区域更新回调 |

#### Canvas 渲染 API

| 方法 | 功能 |
|------|------|
| `render_zones(ctx)` | 渲染所有区域 |
| `render_survivors(ctx)` | 渲染所有幸存者 |

**渲染特性：**
- 区域根据状态显示不同颜色（活跃/暂停/完成/无法进入）
- 幸存者根据分诊状态显示不同颜色
- 紧急幸存者显示红色外发光效果
- 恶化状态显示红色边框
- 被埋深度显示文本标签

### 5. CSI 数据处理（ADR-009 信号管道暴露）

```rust
#[wasm_bindgen(js_name = pushCsiData)]
pub fn push_csi_data(&self, amplitudes: &[f64], phases: &[f64]) -> String { ... }
```

**功能：** 接收原始 CSI 幅度/相位数据，执行轻量级信号分析。

**算法流程：**
1. 验证输入数据长度一致性
2. 计算幅度均值和方差
3. 过零率分析估计频率
4. 转换为呼吸频率（BPM）
5. 基于方差和频率范围计算置信度
6. 计算相位相干性
7. 返回 JSON 格式的分析结果

**假设采样率：** 100 Hz（典型 WiFi CSI 采样率）

```rust
#[wasm_bindgen(js_name = getPipelineConfig)]
pub fn get_pipeline_config(&self) -> String { ... }
```

返回管道配置参数：采样率、频率范围、最小置信度等。

### 6. WebSocket 集成

```rust
#[wasm_bindgen(js_name = connectWebSocket)]
pub fn connect_websocket(&self, url: &str) -> js_sys::Promise { ... }
```

**功能：** 建立 WebSocket 连接接收实时数据。

**实现细节：**
- 使用 `wasm_bindgen_futures::future_to_promise` 将 Rust Future 转换为 JavaScript Promise
- 设置消息处理器解析 JSON 数据
- 支持消息类型：`survivor_detection`, `zone_update`
- 错误处理器记录 WebSocket 错误

### 7. TypeScript 类型定义

```rust
#[wasm_bindgen]
pub fn get_typescript_definitions() -> String { ... }
```

返回完整的 TypeScript 类型定义字符串，包含：
- 所有枚举类型定义
- 所有接口定义（Survivor, ScanZone, Alert, DashboardStats）
- MatDashboard 类完整方法签名

---

## 具体技术实现

### 内存管理策略

```rust
// 使用 Rc<RefCell<T>> 实现内部可变性
state: Rc<RefCell<DashboardState>>
```

**原因：**
- WASM 绑定要求 `Send` trait，但 JavaScript 是单线程的
- `Rc`（引用计数）允许共享所有权
- `RefCell` 提供运行时借用检查

### JavaScript 回调机制

```rust
// 存储 JavaScript 函数
on_survivor_detected: Option<js_sys::Function>,

// 调用回调
if let Some(callback) = &state.on_survivor_detected {
    let this = JsValue::NULL;
    let survivor_value = serde_wasm_bindgen::to_value(&js_survivor)?;
    let _ = callback.call1(&this, &survivor_value);
}
```

**注意：** 使用 `let _ =` 忽略调用结果，避免 JavaScript 异常导致 Rust panic。

### 序列化处理

```rust
// Rust 结构体 -> JavaScript 对象
serde_wasm_bindgen::to_value(&js_survivor).unwrap_or(JsValue::NULL)

// JavaScript 对象 -> Rust 结构体
serde_wasm_bindgen::from_value(js_value)
```

### 射线投射算法（点在多边形内）

```rust
fn contains_point(&self, x: f64, y: f64) -> bool {
    // Ray casting algorithm
    let mut inside = false;
    let n = vertices.len();
    let mut j = n - 1;
    for i in 0..n {
        let (xi, yi) = vertices[i];
        let (xj, yj) = vertices[j];
        if ((yi > y) != (yj > y)) && (x < (xj - xi) * (y - yi) / (yj - yi) + xi) {
            inside = !inside;
        }
        j = i;
    }
    inside
}
```

### CSI 信号处理算法

```rust
// 过零率计算
let mut zero_crossings = 0usize;
for i in 1..n {
    let prev = amplitudes[i - 1] - mean;
    let curr = amplitudes[i] - mean;
    if prev.signum() != curr.signum() {
        zero_crossings += 1;
    }
}

// 频率估计
let estimated_freq = zero_crossings as f64 / (2.0 * duration_secs);
let breathing_rate_bpm = estimated_freq * 60.0;

// 置信度计算
let confidence = if variance > 0.001 && breathing_rate_bpm > 4.0 && breathing_rate_bpm < 40.0 {
    let regularity = 1.0 - (variance.sqrt() / mean.abs().max(0.01)).min(1.0);
    (regularity * 0.8 + 0.2).min(1.0)
} else {
    0.0
};
```

---

## 关键代码路径与文件引用

### 当前文件
- **路径：** `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm/src/mat.rs`
- **大小：** 56,190 bytes
- **行数：** ~1673 行

### 依赖文件

| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 父模块 | 导出 mat 模块 |
| `Cargo.toml` | 配置 | 依赖声明和特性开关 |

### 外部依赖

| Crate | 用途 |
|-------|------|
| `wasm_bindgen` | WASM/JS 绑定 |
| `wasm_bindgen_futures` | 异步支持 |
| `js_sys` | JavaScript 内置对象访问 |
| `web_sys` | Web API 访问（Canvas, WebSocket） |
| `serde` | 序列化/反序列化 |
| `serde_json` | JSON 处理 |
| `serde_wasm_bindgen` | WASM 绑定序列化 |
| `uuid` | UUID 生成 |
| `chrono` | 时间处理 |
| `console_error_panic_hook` | Panic 处理 |

### 核心类型依赖

```rust
use serde::{Deserialize, Serialize};
use std::cell::RefCell;
use std::collections::HashMap;
use std::rc::Rc;
use uuid::Uuid;
use wasm_bindgen::prelude::*;
use wasm_bindgen::JsCast;
```

---

## 依赖与外部交互

### JavaScript 交互接口

```javascript
import init, { MatDashboard } from './wifi_densepose_wasm.js';

async function main() {
    await init();
    
    const dashboard = new MatDashboard();
    
    // 创建事件
    const eventId = dashboard.createEvent('earthquake', 37.7749, -122.4194, 'Bay Area Earthquake');
    
    // 添加区域
    dashboard.addRectangleZone('Building A', 50, 50, 200, 150);
    dashboard.addCircleZone('Search Area B', 400, 200, 80);
    
    // 注册回调
    dashboard.onSurvivorDetected((survivor) => {
        console.log('Survivor detected:', survivor);
    });
    
    // Canvas 渲染
    const canvas = document.getElementById('map');
    const ctx = canvas.getContext('2d');
    dashboard.renderZones(ctx);
    dashboard.renderSurvivors(ctx);
}
```

### Web API 使用

通过 `web_sys` 访问的 API：
- `CanvasRenderingContext2d` - 2D 渲染
- `WebSocket` - 实时通信
- `MessageEvent`, `ErrorEvent` - 事件处理
- `BinaryType` - WebSocket 二进制类型设置

### 与核心库的交互

可选依赖 `wifi-densepose-mat` crate（通过 `mat` 特性）：
```toml
wifi-densepose-mat = { version = "0.3.0", path = "../wifi-densepose-mat", optional = true }
```

当前实现是独立的 WASM 绑定层，不直接依赖核心库的类型。

---

## 风险、边界与改进建议

### 已知风险

1. **内存泄漏风险**
   - JavaScript 回调使用 `Closure::wrap` 后调用 `forget()`
   - 回调函数不会被垃圾回收，可能导致内存泄漏
   ```rust
   onmessage_callback.forget();  // 内存泄漏风险
   ```

2. **线程安全问题**
   - 使用 `Rc<RefCell<T>>` 而非 `Arc<Mutex<T>>`
   - WASM 是单线程的，但未来可能支持多线程

3. **错误处理不完整**
   - 多处使用 `unwrap_or(JsValue::NULL)` 忽略错误
   - JavaScript 无法获知序列化失败

4. **硬编码采样率**
   - CSI 处理假设 100 Hz 采样率
   - 实际采样率可能因硬件而异

5. **UUID 解析失败静默处理**
   ```rust
   if let Ok(uuid) = Uuid::parse_str(zone_id) { ... }
   // 解析失败时返回 false/undefined，无错误信息
   ```

### 边界条件

| 场景 | 当前行为 |
|------|----------|
| 空 CSI 数据 | 返回 JSON 错误字符串 |
| 幅度/相位长度不匹配 | 返回 JSON 错误字符串 |
| 无效 UUID 字符串 | 静默失败，返回 false/undefined |
| Canvas 上下文无效 | 可能 panic（未验证） |
| WebSocket 连接失败 | Promise reject |
| 多边形顶点少于 3 个 | contains_point 返回 false |

### 改进建议

1. **内存管理优化**
   ```rust
   // 建议：实现回调清理机制
   pub fn cleanup_callbacks(&self) {
       let mut state = self.state.borrow_mut();
       state.on_survivor_detected = None;
       // ... 清理其他回调
   }
   ```

2. **错误处理增强**
   ```rust
   // 建议：返回 Result 类型
   pub fn get_zone(&self, zone_id: &str) -> Result<JsValue, JsValue> {
       let uuid = Uuid::parse_str(zone_id)
           .map_err(|e| JsValue::from_str(&format!("Invalid UUID: {}", e)))?;
       // ...
   }
   ```

3. **采样率可配置**
   ```rust
   pub fn push_csi_data_with_rate(&self, amplitudes: &[f64], phases: &[f64], sample_rate: f64) -> String {
       // 使用传入的采样率而非硬编码
   }
   ```

4. **批量操作支持**
   ```rust
   // 建议：添加批量幸存者导入
   pub fn batch_import_survivors(&self, survivors: JsValue) -> Result<u32, JsValue> {
       // 解析 JSON 数组，批量导入
   }
   ```

5. **性能优化**
   - 使用 `wasm-bindgen` 的 `skip_jsdoc` 减少生成代码大小
   - 考虑使用 `wee_alloc` 替代默认分配器

6. **测试覆盖增强**
   当前测试仅覆盖基础功能：
   ```rust
   #[wasm_bindgen_test]
   fn test_create_dashboard() { ... }
   ```
   
   建议添加：
   - 区域几何运算测试
   - CSI 信号处理测试
   - 回调触发测试
   - Canvas 渲染测试（模拟）

7. **TypeScript 定义生成**
   当前使用硬编码字符串，建议：
   - 使用 `ts-rs` crate 自动生成
   - 或添加构建脚本验证类型一致性

### 安全考虑

1. **XSS 防护**
   - 区域名称、事件描述直接渲染到 Canvas
   - 建议对字符串输入进行长度限制和过滤

2. **DoS 防护**
   - 无区域/幸存者数量上限
   - 建议添加配置限制

3. **WebSocket 安全**
   - 当前无 URL 验证
   - 建议验证 URL 协议（wss:// 优先）
