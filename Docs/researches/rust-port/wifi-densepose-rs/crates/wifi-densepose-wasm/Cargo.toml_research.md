# wifi-densepose-wasm/Cargo.toml 深度研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm/Cargo.toml`  
**研究范围**: 包含源码、依赖关系、构建配置、测试及交互上下文  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标场景

`wifi-densepose-wasm` 是 WiFi-DensePose 项目的 **WebAssembly 浏览器绑定层**，专门负责将 Rust 实现的灾难救援检测算法（MAT - Mass Casualty Assessment Tool）暴露给 JavaScript/TypeScript 环境，使浏览器能够：

1. **实时渲染灾难救援仪表盘**（Canvas 2D 可视化）
2. **接收和处理 CSI (Channel State Information) 数据** 进行生命体征检测
3. **管理扫描区域、幸存者追踪和警报分发**
4. **通过 WebSocket 接收实时更新**

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **WASM 编译目标** | 配置 `cdylib` + `rlib` crate-type，支持 wasm-pack 构建 |
| **JS/TS 互操作** | 通过 wasm-bindgen 生成 JavaScript 绑定 |
| **浏览器 API 接入** | 通过 web-sys 访问 Canvas、WebSocket、Performance API |
| **MAT 功能桥接** | 将 `wifi-densepose-mat` crate 的核心功能暴露到浏览器 |
| **CSI 信号处理** | 在 WASM 内执行轻量级呼吸率提取算法 |

### 1.3 在项目架构中的位置

```
┌─────────────────────────────────────────────────────────────┐
│                      浏览器前端 (JavaScript)                  │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐ │
│  │  Dashboard  │  │ CSI Data     │  │ WebSocket Client    │ │
│  │  UI         │  │ Ingestion    │  │                     │ │
│  └──────┬──────┘  └──────┬───────┘  └──────────┬──────────┘ │
└─────────┼────────────────┼─────────────────────┼────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────┐
│              wifi-densepose-wasm (本 crate)                  │
│  ┌─────────────────────────────────────────────────────────┐│
│  │  MatDashboard (src/mat.rs)                              ││
│  │  - Zone management (Rectangle/Circle/Polygon)           ││
│  │  - Survivor tracking with triage status                 ││
│  │  - Alert generation and dispatch                        ││
│  │  - Canvas rendering helpers                             ││
│  │  - CSI signal analysis (zero-crossing algorithm)        ││
│  │  - WebSocket integration                                ││
│  └─────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────┐│
│  │  Core WASM bindings (src/lib.rs)                        ││
│  │  - Initialization & logging                             ││
│  │  - Version info                                         ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
          │
          ▼ (可选依赖，通过 feature flag)
┌─────────────────────────────────────────────────────────────┐
│              wifi-densepose-mat (灾难救援核心库)              │
│  - Domain-driven detection pipeline                         │
│  - Breathing/heartbeat/movement detection                   │
│  - Localization & triangulation                             │
│  - ML-based debris penetration                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 Cargo.toml 配置项解析

```toml
[package]
name = "wifi-densepose-wasm"
version.workspace = true      # 继承 workspace 版本 (0.3.0)
edition.workspace = true      # 继承 workspace edition (2021)
description = "WebAssembly bindings for WiFi-DensePose"
license = "MIT OR Apache-2.0"
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository = "https://github.com/ruvnet/wifi-densepose"
documentation = "https://docs.rs/wifi-densepose-wasm"
keywords = ["wifi", "wasm", "webassembly", "densepose", "browser"]
categories = ["wasm", "web-programming"]
readme = "README.md"
```

**关键设计决策**:
- 使用 `workspace = true` 继承根配置，确保多 crate 版本一致性
- 明确的 `categories = ["wasm", "web-programming"]` 标记，便于 crates.io 分类检索

### 2.2 Crate Type 配置

```toml
[lib]
crate-type = ["cdylib", "rlib"]
```

| 类型 | 用途 |
|------|------|
| `cdylib` | 生成动态库（`.wasm` 文件），供 JavaScript 通过 wasm-bindgen 加载 |
| `rlib` | 生成 Rust 静态库，支持被其他 Rust crate 依赖（如测试、bench） |

### 2.3 Feature Flags

```toml
[features]
default = ["console_error_panic_hook"]
mat = ["wifi-densepose-mat"]
```

| Feature | 默认 | 说明 |
|---------|------|------|
| `console_error_panic_hook` | ✅ | 将 Rust panic 输出到浏览器 console，便于调试 |
| `mat` | ❌ | 启用 `wifi-densepose-mat` 集成，增加完整 MAT 功能 |

**设计意图**: 
- 默认配置保持轻量，仅包含核心 WASM 绑定
- `mat` feature 允许按需引入完整的灾难救援检测 pipeline（会增加 WASM 体积）

### 2.4 wasm-pack 优化配置

```toml
[package.metadata.wasm-pack.profile.release]
wasm-opt = ["-O4", "--enable-mutable-globals"]
```

- `-O4`: 最高级别优化（尺寸+速度）
- `--enable-mutable-globals`: 允许可变全局变量，某些高级 WASM 特性需要

---

## 3. 具体技术实现

### 3.1 关键依赖分析

#### 3.1.1 WASM 绑定核心

```toml
wasm-bindgen = "0.2"          # Rust <-> JS 绑定生成
wasm-bindgen-futures = "0.4"  # 异步 Future 支持
js-sys = "0.3"                # JavaScript 全局对象绑定
```

**技术细节**:
- `wasm-bindgen` 在编译时生成 `.js` 胶水代码，处理内存管理、类型转换
- `wasm-bindgen-futures` 允许 Rust `async/await` 与 JavaScript Promise 互操作

#### 3.1.2 浏览器 API (web-sys)

```toml
web-sys = { version = "0.3", features = [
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
] }
```

**功能映射**:

| web-sys Feature | 用途 |
|-----------------|------|
| `console` | `log::debug!()` 等宏输出到浏览器 console |
| `CanvasRenderingContext2d` | 扫描区域和幸存者的 2D 渲染 |
| `WebSocket` | 实时接收 CSI 数据和幸存者检测事件 |
| `Performance` | `get_timestamp()` 高精度计时 |

#### 3.1.3 序列化层

```toml
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
serde-wasm-bindgen = "0.6"
```

**关键模式**: `serde-wasm-bindgen` 将 Rust 结构体直接转换为 JavaScript 对象，避免手动 JSON 序列化：

```rust
// src/mat.rs: 示例 - 将 JsSurvivor 转换为 JS 对象
let survivor_value = serde_wasm_bindgen::to_value(&js_survivor).unwrap_or(JsValue::NULL);
let _ = callback.call1(&this, &survivor_value);
```

#### 3.1.4 时间处理

```toml
chrono = { version = "0.4", features = ["serde", "wasmbind"] }
```

- `wasmbind` feature: 启用 wasm-bindgen 支持，使 `DateTime<Utc>` 可在 JS 中使用

#### 3.1.5 随机数生成

```toml
uuid = { version = "1.6", features = ["v4", "serde", "js"] }
getrandom = { version = "0.2", features = ["js"] }
```

- `js` feature: 使用 JavaScript `crypto.getRandomValues()` 作为熵源（WASM 无系统随机源）

### 3.2 核心数据结构

#### 3.2.1 内部状态管理 (src/mat.rs)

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

**设计模式**: 
- 使用 `Rc<RefCell<DashboardState>>` 实现单线程内部可变性
- 分离 `Internal*`（Rust 内部使用）和 `Js*`（暴露给 JS）类型，确保类型安全

#### 3.2.2 扫描区域几何类型

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]
enum ZoneBounds {
    Rectangle { x: f64, y: f64, width: f64, height: f64 },
    Circle { center_x: f64, center_y: f64, radius: f64 },
    Polygon { vertices: Vec<(f64, f64)> },
}
```

**算法实现**: `contains_point()` 方法使用射线投射算法（ray casting）处理多边形包含检测。

### 3.3 关键流程

#### 3.3.1 CSI 数据处理流程 (src/mat.rs:1318-1403)

```rust
pub fn push_csi_data(&self, amplitudes: &[f64], phases: &[f64]) -> String {
    // 1. 参数校验
    if amplitudes.len() != phases.len() { ... }
    
    // 2. 计算信号统计特征
    let mean: f64 = amplitudes.iter().sum::<f64>() / n as f64;
    let variance: f64 = amplitudes.iter()
        .map(|a| (a - mean).powi(2))
        .sum::<f64>() / n as f64;
    
    // 3. 过零检测算法估计频率
    let mut zero_crossings = 0usize;
    for i in 1..n {
        let prev = amplitudes[i - 1] - mean;
        let curr = amplitudes[i] - mean;
        if prev.signum() != curr.signum() {
            zero_crossings += 1;
        }
    }
    
    // 4. 转换为呼吸率 (BPM)
    let assumed_sample_rate = 100.0_f64;  // WiFi CSI 典型采样率
    let duration_secs = n as f64 / assumed_sample_rate;
    let estimated_freq = zero_crossings as f64 / (2.0 * duration_secs);
    let breathing_rate_bpm = estimated_freq * 60.0;
    
    // 5. 置信度计算
    let confidence = if variance > 0.001 && breathing_rate_bpm > 4.0 && breathing_rate_bpm < 40.0 {
        let regularity = 1.0 - (variance.sqrt() / mean.abs().max(0.01)).min(1.0);
        (regularity * 0.8 + 0.2).min(1.0)
    } else {
        0.0
    };
    
    // 6. 返回 JSON 结果
    serde_json::json!({ ... }).to_string()
}
```

**算法特点**:
- 轻量级实现，不依赖 `wifi-densepose-signal` crate（避免 WASM 体积膨胀）
- 假设 100Hz 采样率（典型 WiFi CSI 配置）
- 有效呼吸频率范围: 4-40 BPM

#### 3.3.2 WebSocket 连接流程 (src/mat.rs:1428-1476)

```rust
pub fn connect_websocket(&self, url: &str) -> js_sys::Promise {
    wasm_bindgen_futures::future_to_promise(async move {
        // 1. 创建 WebSocket
        let ws = web_sys::WebSocket::new(&url)?;
        ws.set_binary_type(web_sys::BinaryType::Arraybuffer);
        
        // 2. 设置消息处理器 (Closure::wrap 将 Rust 闭包转为 JS 函数)
        let onmessage_callback = Closure::wrap(Box::new(move |e: web_sys::MessageEvent| {
            if let Ok(txt) = e.data().dyn_into::<js_sys::JsString>() {
                let msg: String = txt.into();
                if let Ok(data) = serde_json::from_str::<serde_json::Value>(&msg) {
                    match data.get("type").and_then(|t| t.as_str()) {
                        "survivor_detection" => { ... }
                        "zone_update" => { ... }
                        _ => {}
                    }
                }
            }
        }) as Box<dyn FnMut(_)>);
        
        ws.set_onmessage(Some(onmessage_callback.as_ref().unchecked_ref()));
        onmessage_callback.forget();  // 泄漏闭包，避免被 Drop
        
        // 3. 错误处理器
        let onerror_callback = Closure::wrap(Box::new(move |e: web_sys::ErrorEvent| {
            log::error!("WebSocket error: {:?}", e.message());
        }) as Box<dyn FnMut(_)>);
        
        ws.set_onerror(Some(onerror_callback.as_ref().unchecked_ref()));
        onerror_callback.forget();
        
        Ok(JsValue::UNDEFINED)
    })
}
```

**内存管理注意**: `Closure::forget()` 故意泄漏内存，因为 JS 需要长期持有回调函数。这是 WASM-JS 互操作的常见模式。

### 3.4 Canvas 渲染协议

#### 3.4.1 扫描区域渲染 (src/mat.rs:1169-1246)

```rust
pub fn render_zones(&self, ctx: &web_sys::CanvasRenderingContext2d) {
    for zone in state.zones.values() {
        // 根据状态选择颜色
        let color = match zone.status {
            JsZoneStatus::Active => "rgba(0, 150, 255, 0.3)",
            JsZoneStatus::Paused => "rgba(255, 200, 0, 0.3)",
            JsZoneStatus::Complete => "rgba(0, 200, 0, 0.3)",
            JsZoneStatus::Inaccessible => "rgba(150, 150, 150, 0.3)",
        };
        
        ctx.set_fill_style_str(color);
        ctx.set_stroke_style_str(border_color);
        ctx.set_line_width(2.0);
        
        match &zone.bounds {
            ZoneBounds::Rectangle { x, y, width, height } => {
                ctx.fill_rect(*x, *y, *width, *height);
                ctx.stroke_rect(*x, *y, *width, *height);
            }
            ZoneBounds::Circle { center_x, center_y, radius } => {
                ctx.begin_path();
                let _ = ctx.arc(*center_x, *center_y, *radius, 0.0, std::f64::consts::TAU);
                ctx.fill();
                ctx.stroke();
            }
            ZoneBounds::Polygon { vertices } => { ... }
        }
    }
}
```

#### 3.4.2 幸存者渲染 (src/mat.rs:1252-1301)

```rust
pub fn render_survivors(&self, ctx: &web_sys::CanvasRenderingContext2d) {
    for survivor in state.survivors.values() {
        let color = survivor.triage_status.color();  // 根据分诊状态着色
        let radius = if survivor.is_deteriorating { 12.0 } else { 10.0 };
        
        // 紧急幸存者外发光效果
        if survivor.triage_status == JsTriageStatus::Immediate {
            ctx.set_fill_style_str("rgba(255, 0, 0, 0.3)");
            ctx.begin_path();
            let _ = ctx.arc(survivor.x, survivor.y, radius + 8.0, 0.0, std::f64::consts::TAU);
            ctx.fill();
        }
        
        // 绘制标记
        ctx.set_fill_style_str(color);
        ctx.begin_path();
        let _ = ctx.arc(survivor.x, survivor.y, radius, 0.0, std::f64::consts::TAU);
        ctx.fill();
        
        // 恶化状态指示器（红色圆环）
        if survivor.is_deteriorating { ... }
        
        // 深度指示器（如果被埋）
        if survivor.depth < 0.0 { ... }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
wifi-densepose-wasm/
├── Cargo.toml          # 本研究对象
├── README.md           # 使用文档
└── src/
    ├── lib.rs          # WASM 模块入口，基础绑定
    └── mat.rs          # MAT Dashboard 完整实现 (~1670 行)
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号范围 |
|------|------|----------|
| WASM 模块初始化 | `src/lib.rs` | 67-80 |
| 日志初始化 | `src/lib.rs` | 82-98 |
| MatDashboard 结构定义 | `src/mat.rs` | 478-481 |
| 灾难事件管理 | `src/mat.rs` | 499-572 |
| 扫描区域管理 | `src/mat.rs` | 574-783 |
| 幸存者检测模拟 | `src/mat.rs` | 785-872 |
| 警报生成 | `src/mat.rs` | 974-1034 |
| Canvas 区域渲染 | `src/mat.rs` | 1165-1246 |
| Canvas 幸存者渲染 | `src/mat.rs` | 1248-1301 |
| CSI 数据分析 | `src/mat.rs` | 1303-1403 |
| WebSocket 连接 | `src/mat.rs` | 1419-1476 |
| TypeScript 定义生成 | `src/mat.rs` | 1489-1634 |
| WASM 测试 | `src/mat.rs` | 1636-1673 |

### 4.3 与 wifi-densepose-mat 的关系

当前实现（默认配置）**不直接依赖** `wifi-densepose-mat` crate。`mat.rs` 实现了独立的简化版功能：

| 组件 | wifi-densepose-wasm (独立) | wifi-densepose-mat (完整) |
|------|---------------------------|--------------------------|
| 数据结构 | `JsSurvivor`, `InternalSurvivor` | `Survivor`, `SurvivorMetadata` |
| 检测算法 | 简单过零检测 | FFT + ML ensemble |
| 定位 | 2D Canvas 坐标 | 3D 三角测量 + 深度估计 |
| 分诊 | 基础 START 协议 | ML-based 生命体征分类 |

**可选集成路径**:
```toml
[dependencies]
wifi-densepose-mat = { version = "0.3.0", path = "../wifi-densepose-mat", optional = true, features = ["serde"] }
```

启用 `mat` feature 后，可调用完整 MAT pipeline，但会显著增加 WASM 二进制体积。

---

## 5. 依赖与外部交互

### 5.1 依赖图谱

```
wifi-densepose-wasm
├── wasm-bindgen 0.2          # 核心 WASM 绑定
├── wasm-bindgen-futures 0.4  # 异步支持
├── js-sys 0.3                # JS 全局对象
├── web-sys 0.3               # 浏览器 API
│   └── features: console, Window, Document, Element,
│       HtmlCanvasElement, CanvasRenderingContext2d,
│       WebSocket, MessageEvent, ErrorEvent, CloseEvent,
│       BinaryType, Performance
├── console_error_panic_hook 0.1  # Panic 处理
├── wasm-logger 0.2           # 日志桥接
├── log 0.4                   # 日志 facade
├── serde 1.0                 # 序列化
├── serde_json 1.0            # JSON 处理
├── serde-wasm-bindgen 0.6    # JS 对象序列化
├── futures 0.3               # 异步原语
├── chrono 0.4                # 时间处理
├── uuid 1.6                  # UUID 生成
├── getrandom 0.2             # 随机数源
└── wifi-densepose-mat 0.3.0  # (可选) 完整 MAT 功能
```

### 5.2 外部交互接口

#### 5.2.1 JavaScript 调用接口

```javascript
// 初始化
import init, { MatDashboard, initLogging } from './wifi_densepose_wasm.js';
await init();
initLogging('info');

// 创建仪表盘
const dashboard = new MatDashboard();

// 灾难事件管理
const eventId = dashboard.createEvent('earthquake', 37.7749, -122.4194, 'Bay Area Earthquake');
dashboard.closeEvent();

// 扫描区域管理
const zoneId = dashboard.addRectangleZone('Building A', 50, 50, 200, 150);
dashboard.addCircleZone('Search Area B', 400, 200, 80);
dashboard.addPolygonZone('Custom Zone', new Float64Array([0, 0, 100, 0, 100, 100, 0, 100]));
dashboard.removeZone(zoneId);
dashboard.setZoneStatus(zoneId, 0);  // 0=Active, 1=Paused, 2=Complete, 3=Inaccessible

// 幸存者管理（模拟）
const survivorId = dashboard.simulateSurvivorDetection(50, 40, -2.0, 0, 0.85);
dashboard.markSurvivorRescued(survivorId);
dashboard.setSurvivorDeteriorating(survivorId, true);

// 数据查询
const zones = dashboard.getZones();
const survivors = dashboard.getSurvivors();
const stats = dashboard.getStats();

// Canvas 渲染
const canvas = document.getElementById('map');
const ctx = canvas.getContext('2d');
dashboard.renderZones(ctx);
dashboard.renderSurvivors(ctx);

// CSI 数据处理
const result = dashboard.pushCsiData(amplitudes, phases);  // 返回 JSON 字符串

// WebSocket 连接
await dashboard.connectWebSocket('wss://api.example.com/ws');

// 事件回调
dashboard.onSurvivorDetected((survivor) => console.log(survivor));
dashboard.onAlertGenerated((alert) => showNotification(alert));
```

#### 5.2.2 WebSocket 消息协议

```typescript
// 客户端接收的消息格式
interface WebSocketMessage {
    type: "survivor_detection" | "zone_update" | "alert";
    payload: unknown;
}

// survivor_detection payload
interface SurvivorDetectionMessage {
    survivor_id: string;
    zone_id: string;
    x: number;
    y: number;
    triage_status: number;  // 0-4
    confidence: number;
}
```

### 5.3 与 Workspace 的关系

```toml
# 继承 workspace 配置
version.workspace = true    # 0.3.0
edition.workspace = true    # 2021

# 独立指定版本（与 workspace 可能不同步）
wasm-bindgen = "0.2"        # workspace 也是 0.2
chrono = "0.4"              # workspace 也是 0.4
```

**注意**: `wifi-densepose-wasm` 未在 workspace dependencies 中显式列出，但 workspace 提供了 WASM 相关依赖的统一版本管理。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存泄漏风险

**问题**: `mat.rs` 中多处使用 `Closure::forget()` 泄漏 JavaScript 闭包：

```rust
// src/mat.rs:1462, 1470
onmessage_callback.forget();
onerror_callback.forget();
```

**影响**: 长期运行的应用（如 24/7 监控仪表盘）可能出现内存泄漏。

**缓解**: 
- 当前实现中 WebSocket 连接通常生命周期较长
- 如需频繁重连，应实现闭包清理机制

#### 6.1.2 单线程限制

**问题**: 使用 `Rc<RefCell<T>>` 实现内部可变性，限制为单线程：

```rust
pub struct MatDashboard {
    state: Rc<RefCell<DashboardState>>,
}
```

**影响**: 无法利用 Web Workers 进行并行处理。

#### 6.1.3 CSI 算法简化

**问题**: `push_csi_data()` 使用简化过零检测，而非完整的 FFT/ML pipeline：

```rust
// 假设固定 100Hz 采样率
let assumed_sample_rate = 100.0_f64;
```

**影响**: 
- 不同硬件（ESP32 vs Intel 5300）采样率可能不同
- 精度低于完整 MAT pipeline

### 6.2 边界条件

| 边界 | 限制 | 代码位置 |
|------|------|----------|
| 最大呼吸率 | 4-40 BPM | `src/mat.rs:1365` |
| 最小信号方差 | 0.001 | `src/mat.rs:1365` |
| 多边形顶点数 | 无显式限制 | `ZoneBounds::Polygon` |
| 并发 WebSocket 连接 | 1 个/实例 | `connect_websocket()` |
| Canvas 坐标范围 | f64 全范围 | 无边界检查 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **采样率配置化**
   ```rust
   pub fn push_csi_data_with_config(&self, amplitudes: &[f64], phases: &[f64], sample_rate: f64) -> String
   ```

2. **WebSocket 重连机制**
   ```rust
   pub fn connect_websocket_with_retry(&self, url: &str, max_retries: u32) -> js_sys::Promise
   ```

3. **内存使用监控**
   ```rust
   #[wasm_bindgen(js_name = getMemoryStats)]
   pub fn get_memory_stats(&self) -> JsValue { ... }
   ```

#### 6.3.2 中期改进

1. **Web Workers 支持**
   - 将 CSI 处理移至 Worker 线程
   - 使用 `wasm_bindgen::rayon` 或自定义消息传递

2. **完整 MAT 集成**
   - 启用 `mat` feature 时，使用 `wifi-densepose-mat` 的完整检测 pipeline
   - 条件编译隔离轻量/完整实现

3. **TypeScript 类型生成**
   - 当前为硬编码字符串 (`get_typescript_definitions()`)
   - 建议使用 `ts-rs` 或 `wasm-bindgen` 的 TypeScript 生成功能

#### 6.3.3 长期改进

1. **WebGPU 加速**
   - CSI 信号处理使用 WebGPU Compute Shader
   - 显著加速 FFT 和矩阵运算

2. **增量更新协议**
   - 当前 `getSurvivors()` 返回完整数组
   - 实现基于 diff 的增量更新，减少内存分配

3. **离线支持**
   - 集成 IndexedDB 缓存
   - Service Worker 离线检测能力

### 6.4 测试覆盖

当前测试仅覆盖基础功能 (`src/mat.rs:1636-1673`)：

```rust
#[cfg(test)]
mod tests {
    #[wasm_bindgen_test]
    fn test_create_dashboard() { ... }
    
    #[wasm_bindgen_test]
    fn test_create_event() { ... }
    
    #[wasm_bindgen_test]
    fn test_add_zone() { ... }
    
    #[wasm_bindgen_test]
    fn test_simulate_survivor() { ... }
}
```

**建议增加**:
- CSI 数据处理边界测试
- Canvas 渲染测试（使用 headless 浏览器）
- WebSocket 连接/断开测试
- 内存泄漏检测测试

---

## 7. 构建与部署

### 7.1 构建命令

```bash
# 标准 WASM 构建
wasm-pack build --target web

# 启用 MAT 功能（完整功能，体积更大）
wasm-pack build --target web --features mat

# 生产优化构建
wasm-pack build --target web --release

# Cargo 直接构建
cargo build --target wasm32-unknown-unknown --features mat
```

### 7.2 输出文件

```
pkg/
├── wifi_densepose_wasm.js       # JS 胶水代码
├── wifi_densepose_wasm_bg.wasm  # WASM 二进制
├── wifi_densepose_wasm.d.ts     # TypeScript 定义
└── package.json                 # NPM 包配置
```

### 7.3 运行时依赖

- 现代浏览器（支持 WebAssembly MVP）
- ES6 模块支持
- 可选: WebSocket 服务器（用于实时更新）

---

## 8. 总结

`wifi-densepose-wasm/Cargo.toml` 定义了一个精心设计的 WebAssembly 绑定 crate，专注于将 WiFi-DensePose 的灾难救援功能暴露给浏览器环境。其关键特点：

1. **模块化设计**: 通过 feature flags 支持轻量/完整两种模式
2. **性能优化**: wasm-opt -O4 优化，支持可变全局变量
3. **类型安全**: 分离内部/外部类型，使用 serde-wasm-bindgen 自动转换
4. **浏览器原生集成**: 直接操作 Canvas 2D 和 WebSocket API
5. **独立运行**: 默认配置不依赖复杂 Rust 依赖，保持 WASM 体积小

该 crate 是 WiFi-DensePose 项目浏览器端部署的关键桥梁，使救援团队能够通过 Web 界面实时监控灾难现场的幸存者检测情况。
