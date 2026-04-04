# WiFi-DensePose WASM 模块研究文档

## 研究范围

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm/src`

**文件清单**:
- `lib.rs` - 132行，WASM模块入口和基础功能
- `mat.rs` - 1673行，MAT（Mass Casualty Assessment Tool）仪表板核心实现
- `Cargo.toml` - 包配置和依赖定义

---

## 1. 场景与职责

### 1.1 定位与用途

`wifi-densepose-wasm` 是 WiFi-DensePose 项目的 **浏览器端 WebAssembly 绑定层**，主要职责包括：

1. **浏览器灾难响应仪表板**: 提供 JavaScript 可调用的 WASM 接口，用于在浏览器中构建 WiFi-MAT（Mass Casualty Assessment Tool）灾难响应仪表板
2. **CSI 信号数据接收**: 从 WebSocket 或 fetch 端点接收 CSI（Channel State Information）振幅/相位数据
3. **实时 survivor 检测可视化**: 在 HTML5 Canvas 上渲染扫描区域、幸存者位置和警报信息
4. **轻量级信号处理**: 在 WASM 环境中执行零交叉分析等轻量级呼吸率提取算法

### 1.2 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                      浏览器前端 (JavaScript)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  仪表板UI    │  │  Canvas渲染  │  │    WebSocket客户端       │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
│         └─────────────────┼─────────────────────┘                │
│                           │                                     │
│              ┌────────────▼────────────┐                        │
│              │  wifi-densepose-wasm    │  ◄── 当前研究目标       │
│              │    (WASM bindings)      │                        │
│              └────────────┬────────────┘                        │
└───────────────────────────┼─────────────────────────────────────┘
                            │
              ┌─────────────▼─────────────┐
              │   wifi-densepose-mat      │  ◄── 核心MAT库（可选依赖）
              │   (DisasterResponse)      │
              └───────────────────────────┘
```

### 1.3 与相关 crate 的关系

| Crate | 关系 | 说明 |
|-------|------|------|
| `wifi-densepose-mat` | 可选依赖 (`mat` feature) | 原生 Rust MAT 实现，WASM 模块可与其集成 |
| `wifi-densepose-wasm-edge` | 同级/不同目标 | 面向 ESP32-S3 边缘设备的 WASM 模块（ADR-040） |
| `wifi-densepose-signal` | 间接依赖 | 信号处理原语，通过 `wifi-densepose-mat` 引入 |

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 事件管理 (`lib.rs` + `mat.rs`)

**目的**: 创建和管理灾难事件上下文

**关键功能**:
- `create_event()` - 创建新灾难事件（地震、建筑倒塌等9种类型）
- `get_event_id()` / `get_disaster_type()` - 查询事件信息
- `close_event()` - 关闭事件并清理数据

**灾难类型枚举** (`JsDisasterType`):
```rust
BuildingCollapse = 0, Earthquake = 1, Landslide = 2,
Avalanche = 3, Flood = 4, MineCollapse = 5,
Industrial = 6, TunnelCollapse = 7, Unknown = 8
```

#### 2.1.2 扫描区域管理 (`mat.rs`)

**目的**: 定义和管理 2D 扫描区域，支持 Canvas 坐标系

**支持区域类型**:
| 类型 | 数据结构 | 用途 |
|------|----------|------|
| Rectangle | `ZoneBounds::Rectangle { x, y, width, height }` | 建筑物楼层、房间 |
| Circle | `ZoneBounds::Circle { center_x, center_y, radius }` | 圆形搜索区域 |
| Polygon | `ZoneBounds::Polygon { vertices: Vec<(f64, f64)> }` | 不规则区域 |

**区域状态** (`JsZoneStatus`): Active(0), Paused(1), Complete(2), Inaccessible(3)

#### 2.1.3 幸存者检测与管理 (`mat.rs`)

**目的**: 模拟和跟踪检测到的幸存者

**关键数据结构** (`JsSurvivor`):
```rust
pub struct JsSurvivor {
    pub id: String,              // UUID
    pub zone_id: String,         // 所属区域ID
    pub x: f64, pub y: f64,      // Canvas坐标（像素）
    pub depth: f64,              // 深度（米，负值=被埋）
    pub triage_status: u8,       // 分诊状态 (0-4)
    pub triage_color: String,    // CSS颜色代码
    pub confidence: f64,         // 检测置信度 (0.0-1.0)
    pub breathing_rate: f64,     // 呼吸频率 (BPM, -1=未检测)
    pub heart_rate: f64,         // 心率 (BPM, -1=未检测)
    pub first_detected: String,  // ISO 8601时间戳
    pub last_updated: String,
    pub is_deteriorating: bool,  // 是否恶化
}
```

**分诊状态** (`JsTriageStatus`) - 遵循 START 协议:
| 值 | 状态 | 颜色 | 优先级 | 说明 |
|----|------|------|--------|------|
| 0 | Immediate | #ff0000 (红) | 1 | 危及生命，需立即处理 |
| 1 | Delayed | #ffcc00 (黄) | 2 | 严重但稳定 |
| 2 | Minor | #00cc00 (绿) | 3 | 轻伤 |
| 3 | Deceased | #333333 (黑) | 4 | 死亡 |
| 4 | Unknown | #999999 (灰) | 5 | 未知 |

#### 2.1.4 警报系统 (`mat.rs`)

**目的**: 基于分诊优先级自动生成和分发警报

**警报优先级** (`JsAlertPriority`):
- Critical(0) - 立即派遣救援队
- High(1) - 安排派遣
- Medium(2) / Low(3) - 监控评估

**自动警报触发条件**:
- `Immediate` 分诊状态 → Critical 警报
- `Delayed` 分诊状态 → High 警报

#### 2.1.5 Canvas 渲染 (`mat.rs`)

**目的**: 直接在浏览器 Canvas 上绘制区域和幸存者

**渲染功能**:
- `render_zones()` - 绘制扫描区域（填充+边框，根据状态着色）
- `render_survivors()` - 绘制幸存者标记（圆形，根据分诊着色）
  - 紧急状态：红色外发光效果
  - 恶化状态：红色边框指示器
  - 被埋深度：显示深度文本

#### 2.1.6 CSI 数据摄入与轻量分析 (`mat.rs`)

**目的**: 接收原始 CSI 数据并执行浏览器端轻量级信号分析

**函数**: `push_csi_data(amplitudes: &[f64], phases: &[f64]) -> String`

**分析流程**:
1. 验证输入（等长检查、非空检查）
2. 计算振幅均值和方差
3. 零交叉计数（过均值点）
4. 频率估计（假设 100Hz 采样率）
5. 转换为 BPM（每分钟呼吸次数）
6. 置信度计算（基于方差和频率合理性）

**返回 JSON 结构**:
```json
{
  "accepted": true,
  "samples": 1000,
  "analysis": {
    "estimated_breathing_rate_bpm": 15.5,
    "confidence": 0.82,
    "signal_variance": 0.003,
    "duration_secs": 10.0,
    "zero_crossings": 52
  }
}
```

#### 2.1.7 WebSocket 集成 (`mat.rs`)

**目的**: 连接到实时数据流

**函数**: `connect_websocket(url: &str) -> js_sys::Promise`

**消息处理**:
- `survivor_detection` - 处理幸存者检测消息
- `zone_update` - 处理区域更新消息

#### 2.1.8 回调注册系统 (`mat.rs`)

**目的**: 支持 JavaScript 事件订阅

**支持回调类型**:
- `on_survivor_detected` - 新幸存者检测
- `on_survivor_updated` - 幸存者状态更新
- `on_alert_generated` - 新警报生成
- `on_zone_updated` - 区域状态更新

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 内部状态管理 (`DashboardState`)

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

#### 3.1.2 内部与外部类型转换

模块采用 **内部/外部类型分离模式**:

| 内部类型 | 外部类型 (wasm_bindgen) | 用途 |
|----------|------------------------|------|
| `InternalSurvivor` | `JsSurvivor` | 幸存者数据 |
| `InternalZone` | `JsScanZone` | 扫描区域 |
| `InternalAlert` | `JsAlert` | 警报信息 |

**转换方法**: `to_js()` 方法负责从内部类型转换为 JavaScript 可访问类型

### 3.2 关键流程

#### 3.2.1 幸存者检测流程

```
simulate_survivor_detection(x, y, depth, triage, confidence)
    │
    ├─► 查找包含该点的区域 (contains_point)
    │
    ├─► 更新区域检测计数
    │
    ├─► 创建 InternalSurvivor
    │   ├─ UUID 生成
    │   ├─ 时间戳记录
    │   └─ 生命体征模拟 (breathing_rate, heart_rate)
    │
    ├─► 插入 survivors HashMap
    │
    ├─► 触发 on_survivor_detected 回调
    │
    └─► 如果是 Immediate/Delayed，生成警报
        └─► 触发 on_alert_generated 回调
```

#### 3.2.2 警报生成流程

```
generate_alert_internal(state, survivor_id, triage_status, x, y)
    │
    ├─► 根据分诊状态确定优先级
    │   ├─ Immediate → Critical
    │   ├─ Delayed → High
    │   ├─ Minor → Medium
    │   └─ 其他 → Low
    │
    ├─► 生成警报标题和推荐行动
    │
    ├─► 创建 InternalAlert
    │
    ├─► 标记 survivor.alert_sent = true
    │
    └─► 触发 on_alert_generated 回调
```

#### 3.2.3 区域点包含检测 (`contains_point`)

```rust
fn contains_point(&self, x: f64, y: f64) -> bool {
    match &self.bounds {
        ZoneBounds::Rectangle { x: rx, y: ry, width, height } => {
            // 简单边界框检查
            x >= *rx && x <= rx + width && y >= *ry && y <= ry + height
        }
        ZoneBounds::Circle { center_x, center_y, radius } => {
            // 欧几里得距离
            let dx = x - center_x;
            let dy = y - center_y;
            (dx * dx + dy * dy).sqrt() <= *radius
        }
        ZoneBounds::Polygon { vertices } => {
            // 射线投射算法 (Ray Casting)
            // 计算从点发出的射线与多边形边的交点数
            // 奇数=内部，偶数=外部
        }
    }
}
```

### 3.3 协议与接口

#### 3.3.1 WASM-JavaScript 绑定

使用 `wasm-bindgen` 宏生成 JavaScript 绑定:

```rust
#[wasm_bindgen]
pub struct MatDashboard {
    state: Rc<RefCell<DashboardState>>,
}

#[wasm_bindgen]
impl MatDashboard {
    #[wasm_bindgen(constructor)]
    pub fn new() -> MatDashboard { ... }
    
    #[wasm_bindgen(js_name = createEvent)]
    pub fn create_event(...) -> String { ... }
}
```

#### 3.3.2 序列化协议

使用 `serde-wasm-bindgen` 进行 Rust-JavaScript 数据转换:

```rust
// Rust → JavaScript
let js_value = serde_wasm_bindgen::to_value(&js_survivor)?;
callback.call1(&JsValue::NULL, &js_value)?;

// JavaScript → Rust (通过函数参数)
pub fn add_polygon_zone(&self, name: &str, vertices: &[f64]) -> String
```

#### 3.3.3 WebSocket 消息协议

```rust
// 接收消息解析
if let Ok(data) = serde_json::from_str::<serde_json::Value>(&msg) {
    if let Some(msg_type) = data.get("type").and_then(|t| t.as_str()) {
        match msg_type {
            "survivor_detection" => { /* 处理幸存者检测 */ }
            "zone_update" => { /* 处理区域更新 */ }
            _ => {}
        }
    }
}
```

### 3.4 关键代码路径

#### 3.4.1 初始化路径

```
lib.rs:init() [wasm_bindgen(start)]
    └─► console_error_panic_hook::set_once() (可选feature)

mat.rs:MatDashboard::new() [wasm_bindgen(constructor)]
    └─► 创建 Rc<RefCell<DashboardState>>
```

#### 3.4.2 数据流路径

```
JavaScript WebSocket → mat.rs:connect_websocket()
    └─► onmessage_callback
        └─► JSON解析 → 幸存者/区域更新

JavaScript CSI数据 → mat.rs:push_csi_data()
    └─► 零交叉分析 → JSON结果返回
```

#### 3.4.3 渲染路径

```
JavaScript requestAnimationFrame
    └─► mat.rs:render_zones(ctx)
        └─► 遍历 zones HashMap
            └─► Canvas 2D API 调用
    
    └─► mat.rs:render_survivors(ctx)
        └─► 遍历 survivors HashMap
            └─► Canvas 2D API 调用
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm/
├── Cargo.toml          # 包配置
├── README.md           # 文档
└── src/
    ├── lib.rs          # 模块入口 (132行)
    └── mat.rs          # MAT仪表板实现 (1673行)
```

### 4.2 关键代码位置

| 功能 | 文件 | 行号范围 |
|------|------|----------|
| WASM初始化 | `lib.rs` | 67-80 |
| 日志初始化 | `lib.rs` | 82-98 |
| MatDashboard 构造 | `mat.rs` | 478-497 |
| 事件创建 | `mat.rs` | 503-547 |
| 矩形区域添加 | `mat.rs` | 578-624 |
| 圆形区域添加 | `mat.rs` | 626-663 |
| 多边形区域添加 | `mat.rs` | 665-705 |
| 幸存者检测模拟 | `mat.rs` | 789-872 |
| 警报生成内部 | `mat.rs` | 977-1034 |
| Canvas区域渲染 | `mat.rs` | 1165-1246 |
| Canvas幸存者渲染 | `mat.rs` | 1248-1301 |
| CSI数据分析 | `mat.rs` | 1303-1403 |
| WebSocket连接 | `mat.rs` | 1420-1476 |
| 回调注册 | `mat.rs` | 1129-1159 |
| TypeScript定义 | `mat.rs` | 1491-1634 |
| 单元测试 | `mat.rs` | 1636-1673 |

### 4.3 核心算法实现

#### 4.3.1 多边形点包含检测（射线投射）

**位置**: `mat.rs:370-387`

```rust
ZoneBounds::Polygon { vertices } => {
    if vertices.len() < 3 { return false; }
    let mut inside = false;
    let n = vertices.len();
    let mut j = n - 1;
    for i in 0..n {
        let (xi, yi) = vertices[i];
        let (xj, yj) = vertices[j];
        // 检查边是否与射线相交
        if ((yi > y) != (yj > y)) && (x < (xj - xi) * (y - yi) / (yj - yi) + xi) {
            inside = !inside;  // 切换内外状态
        }
        j = i;
    }
    inside
}
```

#### 4.3.2 零交叉呼吸率估计

**位置**: `mat.rs:1331-1370`

```rust
// 计算均值
let mean: f64 = amplitudes.iter().sum::<f64>() / n as f64;

// 统计零交叉（过均值点）
let mut zero_crossings = 0usize;
for i in 1..n {
    let prev = amplitudes[i - 1] - mean;
    let curr = amplitudes[i] - mean;
    if prev.signum() != curr.signum() {
        zero_crossings += 1;
    }
}

// 频率估计（假设100Hz采样率）
let assumed_sample_rate = 100.0_f64;
let duration_secs = n as f64 / assumed_sample_rate;
let estimated_freq = zero_crossings as f64 / (2.0 * duration_secs);
let breathing_rate_bpm = estimated_freq * 60.0;
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
# WASM绑定核心
wasm-bindgen = "0.2"
wasm-bindgen-futures = "0.4"
js-sys = "0.3"
web-sys = { version = "0.3", features = [...] }

# 错误处理和日志
console_error_panic_hook = { version = "0.1", optional = true }
wasm-logger = "0.2"
log = "0.4"

# 序列化
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
serde-wasm-bindgen = "0.6"

# 异步
futures = "0.3"

# 时间处理
chrono = { version = "0.4", features = ["serde", "wasmbind"] }

# UUID（支持JavaScript随机数源）
uuid = { version = "1.6", features = ["v4", "serde", "js"] }
getrandom = { version = "0.2", features = ["js"] }

# 可选：MAT核心库集成
wifi-densepose-mat = { version = "0.3.0", path = "../wifi-densepose-mat", optional = true, features = ["serde"] }
```

### 5.2 web-sys Features

```toml
features = [
    "console",
    "Window",
    "Document",
    "Element",
    "HtmlCanvasElement",
    "CanvasRenderingContext2d",
    "WebSocket",
    "MessageEvent",
    "ErrorEvent",
    "CloseEvent",
    "BinaryType",
    "Performance",
]
```

### 5.3 外部交互接口

#### 5.3.1 JavaScript 宿主环境

**导入函数** (通过 `wasm-bindgen`):
- `web_sys::window()` - 获取全局 window 对象
- `performance.now()` - 高精度时间戳
- `WebSocket` API - 实时数据连接
- `CanvasRenderingContext2d` - 2D渲染

**导出到 JavaScript**:
- `MatDashboard` 类及其方法
- `init()` - WASM 初始化
- `init_logging()` - 日志级别设置
- `get_version()` - 版本信息

#### 5.3.2 与 wifi-densepose-mat 的集成

当启用 `mat` feature 时，可访问原生 MAT 库功能：

```rust
// wifi-densepose-mat 提供
pub struct DisasterResponse { ... }
pub struct DetectionPipeline { ... }
pub struct Survivor { ... }
```

当前实现是 **独立实现**，不强制依赖 `wifi-densepose-mat`，但提供了未来集成的接口。

### 5.4 与 wifi-densepose-wasm-edge 的区别

| 特性 | wifi-densepose-wasm (本模块) | wifi-densepose-wasm-edge |
|------|------------------------------|--------------------------|
| 目标平台 | 浏览器 (wasm32-unknown-unknown) | ESP32-S3 (WASM3解释器) |
| 架构 | 完整WASM + JS绑定 | `no_std` + 主机API FFI |
| 主机API | web-sys (浏览器API) | `csi_*` 导入函数 (ADR-040) |
| 用途 | 浏览器仪表板 | 边缘设备传感算法 |
| 模块数量 | 单一MAT仪表板 | 50+ 热加载算法模块 |
| 渲染 | HTML5 Canvas | 无（纯信号处理） |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存安全

**风险**: 使用 `Rc<RefCell<DashboardState>>` 在 WASM 单线程环境中是安全的，但 `RefCell` 运行时借用检查可能 panic。

**代码位置**: `mat.rs:480, 490, 495`

```rust
pub struct MatDashboard {
    state: Rc<RefCell<DashboardState>>,  // 运行时借用检查
}
```

**缓解**: 所有借用都是短期的，且在单线程 WASM 环境中运行。

#### 6.1.2 回调内存泄漏

**风险**: WebSocket 回调使用 `Closure::forget()`，导致内存泄漏。

**代码位置**: `mat.rs:1462, 1470`

```rust
ws.set_onmessage(Some(onmessage_callback.as_ref().unchecked_ref()));
onmessage_callback.forget();  // 内存泄漏！
```

**影响**: 每次连接 WebSocket 都会泄漏闭包内存。

#### 6.1.3 硬编码采样率

**风险**: CSI 分析假设 100Hz 采样率，可能与实际硬件不符。

**代码位置**: `mat.rs:1353`

```rust
let assumed_sample_rate = 100.0_f64;  // 硬编码
```

#### 6.1.4 缺少输入验证

**风险**: 多边形区域顶点数组长度为奇数时可能导致未定义行为。

**代码位置**: `mat.rs:671-679`

```rust
let vertex_pairs: Vec<(f64, f64)> = vertices
    .chunks(2)
    .filter(|chunk| chunk.len() == 2)  // 过滤不完整对
    .map(|chunk| (chunk[0], chunk[1]))
    .collect();
// 如果顶点数<3，后续 contains_point 会返回 false
```

### 6.2 边界条件

#### 6.2.1 数据规模限制

| 项目 | 限制 | 说明 |
|------|------|------|
| 区域数量 | 内存限制 | HashMap 存储，无硬性上限 |
| 幸存者数量 | 内存限制 | 同上 |
| CSI样本数 | 无限制 | 但大数组处理会阻塞主线程 |
| 多边形顶点 | 最小3个 | 少于3个时 contains_point 返回 false |

#### 6.2.2 坐标系约定

- Canvas 坐标系：原点在左上角，X 向右，Y 向下
- 深度：负值表示被埋（米）
- 经纬度：WGS84 坐标系

#### 6.2.3 时间精度

- 使用 `chrono::Utc::now()` 生成 ISO 8601 时间戳
- 性能测量使用 `performance.now()`（毫秒精度）

### 6.3 改进建议

#### 6.3.1 高优先级

1. **修复回调内存泄漏**
   ```rust
   // 当前
   onmessage_callback.forget();
   
   // 建议：存储 Closure 并在 disconnect 时清理
   struct DashboardState {
       ws_callbacks: Vec<Closure<dyn FnMut(_)>>,
   }
   ```

2. **可配置采样率**
   ```rust
   pub fn push_csi_data_with_config(&self, amplitudes: &[f64], phases: &[f64], sample_rate: f64) -> String
   ```

3. **Web Workers 支持**
   - CSI 分析在大型数据集上可能阻塞主线程
   - 建议支持 OffscreenCanvas 和 Web Workers

#### 6.3.2 中优先级

4. **与 wifi-densepose-mat 深度集成**
   - 当前 `mat` feature 启用但未实际使用
   - 建议实现 `DisasterResponse` 到 `MatDashboard` 的桥接

5. **持久化支持**
   - 使用 IndexedDB 保存/恢复事件状态
   - 支持离线模式

6. **性能优化**
   - 使用 `wasm-bindgen` 的 `skip-jsdoc` 减少代码体积
   - 启用 `wee_alloc` 替代默认分配器

#### 6.3.3 低优先级

7. **TypeScript 生成**
   - 当前使用硬编码 TypeScript 定义字符串
   - 建议使用 `ts-rs` 或 `wasm-bindgen-typescript` 自动生成

8. **单元测试扩展**
   - 当前只有4个基本测试
   - 建议添加 Canvas 渲染测试、CSI 分析精度测试

### 6.4 测试覆盖

**当前测试** (`mat.rs:1636-1673`):
- `test_create_dashboard` - 仪表板创建
- `test_create_event` - 事件创建
- `test_add_zone` - 区域添加
- `test_simulate_survivor` - 幸存者模拟

**建议添加**:
- 多边形点包含测试
- CSI 分析精度测试
- 警报生成逻辑测试
- 回调触发测试

---

## 7. 总结

`wifi-densepose-wasm` 是一个功能完整的浏览器端 WASM 模块，为 WiFi-MAT 灾难响应系统提供 JavaScript 绑定。其核心设计亮点包括：

1. **清晰的类型分离** - 内部/外部类型分离模式确保 WASM 互操作性
2. **完整的生命周期管理** - 事件、区域、幸存者、警报的完整 CRUD
3. **实时可视化** - 原生 Canvas 2D 渲染，支持复杂区域形状
4. **轻量级信号处理** - 浏览器端 CSI 分析，无需服务器往返

主要技术债务包括 WebSocket 回调内存泄漏和硬编码参数，建议在后续迭代中修复。

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
