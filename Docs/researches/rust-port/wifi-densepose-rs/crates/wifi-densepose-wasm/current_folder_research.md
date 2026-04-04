# wifi-densepose-wasm 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-wasm` 是 WiFi-DensePose 项目的 **WebAssembly 浏览器绑定层**，专门负责将 WiFi-Mat（大规模伤亡评估工具）的核心功能暴露给 JavaScript/TypeScript 环境，使浏览器能够：

- 运行灾难响应仪表板（Disaster Response Dashboard）
- 实时显示扫描区域、幸存者位置、警报状态
- 接收并处理 CSI（Channel State Information）数据流
- 通过 WebSocket 与后端进行实时通信

### 1.2 核心职责

| 职责领域 | 具体功能 |
|---------|---------|
| **JS/TS 互操作** | 通过 `wasm-bindgen` 将 Rust 类型暴露为 JavaScript 可调用 API |
| **Canvas 渲染** | 提供浏览器 Canvas 2D 上下文直接渲染扫描区域和幸存者标记 |
| **CSI 信号处理** | 在 WASM 中执行轻量级呼吸率提取和置信度计算 |
| **状态管理** | 管理事件、扫描区域、幸存者、警报的内部状态 |
| **回调机制** | 支持 JavaScript 回调注册（幸存者检测、警报生成等） |
| **WebSocket 客户端** | 内置 WebSocket 连接管理，支持实时数据流 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    Browser Environment                       │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              JavaScript/TypeScript App                 │
│  │  - Dashboard UI  - Canvas Rendering  - WebSocket       │
│  └────────────────────┬──────────────────────────────────┘  │
│                       │ WASM-JS FFI                         │
│  ┌────────────────────▼──────────────────────────────────┐  │
│  │           wifi-densepose-wasm (This Crate)             │
│  │  - MatDashboard  - JsSurvivor/JsAlert  - Renderers     │
│  └────────────────────┬──────────────────────────────────┘  │
│                       │ Optional Feature                    │
│  ┌────────────────────▼──────────────────────────────────┐  │
│  │         wifi-densepose-mat (Native Rust)               │
│  │  - Domain Logic  - Detection Pipeline  - ML Models     │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 主要功能模块

#### 2.1.1 灾难事件管理 (`create_event`, `close_event`)

**目的**: 初始化和管理单次灾难响应会话的生命周期

**关键行为**:
- 解析灾难类型字符串（earthquake, building_collapse, flood 等）
- 生成 UUID 作为事件唯一标识
- 记录地理坐标（经纬度）和事件描述
- 创建时清空所有历史区域、幸存者、警报数据

#### 2.1.2 扫描区域管理 (`add_rectangle_zone`, `add_circle_zone`, `add_polygon_zone`)

**目的**: 定义二维平面上的监测区域，支持三种几何形状

**区域类型对比**:

| 类型 | 参数 | 适用场景 | 包含检测算法 |
|-----|------|---------|-------------|
| Rectangle | x, y, width, height | 建筑物平面、房间 | 边界框检查 |
| Circle | center_x, center_y, radius | 圆形搜索范围、雷达覆盖 | 欧几里得距离 |
| Polygon | vertices: Float64Array | 不规则地形、建筑轮廓 | 射线投射算法 |

**状态流转**: `Active` → `Paused` → `Complete`/`Inaccessible`

#### 2.1.3 幸存者检测与追踪 (`simulate_survivor_detection`)

**目的**: 模拟或接收幸存者检测事件，维护幸存者列表

**核心数据结构**:
```rust
// 内部状态
struct InternalSurvivor {
    id: Uuid,
    zone_id: Uuid,
    x: f64, y: f64,           // Canvas 像素坐标
    depth: f64,               // 深度（负值 = 被掩埋）
    triage_status: JsTriageStatus,  // 分诊状态
    confidence: f64,          // 检测置信度 0.0-1.0
    breathing_rate: Option<f64>,
    heart_rate: Option<f64>,
    is_deteriorating: bool,   // 生命体征是否恶化
    alert_sent: bool,         // 是否已发送警报
}
```

**分诊分类**（START 协议）:
- `Immediate` (0): 红色 - 立即救治
- `Delayed` (1): 黄色 - 延迟救治
- `Minor` (2): 绿色 - 轻伤
- `Deceased` (3): 黑色 - 死亡
- `Unknown` (4): 灰色 - 未知

#### 2.1.4 警报系统 (`generate_alert_internal`)

**目的**: 根据分诊状态自动生成优先级警报

**警报优先级映射**:
```
Immediate → Critical (红色 #ff0000)
Delayed   → High     (橙色 #ff6600)
Minor     → Medium   (黄色 #ffcc00)
其他      → Low      (蓝色 #0066ff)
```

**警报生命周期**: 生成 → 未确认 → 确认 → 处理中 → 已解决

#### 2.1.5 Canvas 渲染 (`render_zones`, `render_survivors`)

**目的**: 直接在浏览器 Canvas 上绘制可视化元素

**渲染特性**:
- 区域根据状态显示不同颜色（Active=蓝, Paused=黄, Complete=绿, Inaccessible=灰）
- 幸存者标记根据分诊状态着色
- 紧急幸存者（Immediate）显示红色外发光效果
- 恶化状态显示红色边框警告
- 掩埋深度显示文本标签

#### 2.1.6 CSI 数据摄入 (`push_csi_data`)

**目的**: 接收原始 CSI 幅度/相位数据，执行轻量级信号分析

**信号处理流程**:
```
输入: amplitudes[], phases[] (Float64Array)
  ↓
1. 长度校验（必须相等且非空）
  ↓
2. 计算幅度均值和方差
  ↓
3. 过零率分析（估计频率）
  ↓
4. 假设采样率 100Hz，转换为 BPM
  ↓
5. 基于方差和频率范围计算置信度
  ↓
输出: JSON { accepted, estimated_breathing_rate_bpm, confidence, ... }
```

**算法限制**: 
- 假设固定采样率 100Hz（实际应动态检测）
- 仅支持基础过零率分析，无 FFT 或高级滤波
- 置信度阈值硬编码为 0.3

#### 2.1.7 WebSocket 连接 (`connect_websocket`)

**目的**: 建立与后端的实时双向通信

**实现特点**:
- 返回 JavaScript Promise
- 使用 `wasm_bindgen_futures::future_to_promise` 桥接 Rust Future 和 JS Promise
- 支持消息类型: `survivor_detection`, `zone_update`
- 错误处理通过 `onerror` 回调

### 2.2 回调机制

JavaScript 可注册四类事件回调：

| 回调 | 触发时机 | 参数类型 |
|-----|---------|---------|
| `onSurvivorDetected` | 新幸存者被检测到时 | `JsSurvivor` |
| `onSurvivorUpdated` | 幸存者状态更新时（如恶化） | `JsSurvivor` |
| `onAlertGenerated` | 新警报生成时 | `JsAlert` |
| `onZoneUpdated` | 区域状态变更时 | `JsScanZone` |

**回调存储**: 使用 `Rc<RefCell<DashboardState>>` 存储 `Option<js_sys::Function>`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 DashboardState（内部状态容器）

```rust
struct DashboardState {
    event_id: Option<Uuid>,
    disaster_type: JsDisasterType,
    event_start: Option<DateTime<Utc>>,
    location: (f64, f64),
    description: String,
    zones: HashMap<Uuid, InternalZone>,
    survivors: HashMap<Uuid, InternalSurvivor>,
    alerts: HashMap<Uuid, InternalAlert>,
    // JavaScript 回调
    on_survivor_detected: Option<js_sys::Function>,
    on_survivor_updated: Option<js_sys::Function>,
    on_alert_generated: Option<js_sys::Function>,
    on_zone_updated: Option<js_sys::Function>,
}
```

**线程安全注意**: 使用 `Rc<RefCell<T>>` 实现内部可变性，这在单线程 WASM 环境中是安全的。

#### 3.1.2 ZoneBounds（区域边界枚举）

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]
enum ZoneBounds {
    Rectangle { x: f64, y: f64, width: f64, height: f64 },
    Circle { center_x: f64, center_y: f64, radius: f64 },
    Polygon { vertices: Vec<(f64, f64)> },
}
```

**包含检测算法**:
- Rectangle: 简单的边界框检查
- Circle: 欧几里得距离 `sqrt(dx² + dy²) <= radius`
- Polygon: 射线投射算法（Ray Casting），时间复杂度 O(n)

### 3.2 关键流程

#### 3.2.1 幸存者检测流程

```rust
pub fn simulate_survivor_detection(&self, x, y, depth, triage, confidence) -> String {
    // 1. 确定所属区域（通过 contains_point）
    let zone_id = state.zones.iter()
        .find(|(_, z)| z.contains_point(x, y))
        .map(|(id, _)| *id)
        .unwrap_or_else(Uuid::new_v4);
    
    // 2. 更新区域检测计数
    if let Some(zone) = state.zones.get_mut(&zone_id) {
        zone.detection_count += 1;
    }
    
    // 3. 创建 InternalSurvivor
    let survivor = InternalSurvivor { ... };
    
    // 4. 存储并触发回调
    state.survivors.insert(survivor_id, survivor);
    if let Some(callback) = &state.on_survivor_detected {
        let _ = callback.call1(&JsValue::NULL, &survivor_value);
    }
    
    // 5. 紧急情况下自动生成警报
    if triage_status == Immediate || triage_status == Delayed {
        self.generate_alert_internal(...);
    }
}
```

#### 3.2.2 Canvas 渲染流程

```rust
pub fn render_zones(&self, ctx: &CanvasRenderingContext2d) {
    for zone in state.zones.values() {
        // 1. 根据状态设置颜色
        let (color, border_color) = match zone.status { ... };
        
        // 2. 根据边界类型绘制
        match &zone.bounds {
            Rectangle => ctx.fill_rect(...) + ctx.stroke_rect(...),
            Circle => ctx.arc(...) + ctx.fill() + ctx.stroke(),
            Polygon => ctx.move_to/line_to/close_path,
        }
        
        // 3. 绘制区域名称标签
        ctx.fill_text(&zone.name, ...);
    }
}
```

#### 3.2.3 CSI 信号处理流程

```rust
pub fn push_csi_data(&self, amplitudes: &[f64], phases: &[f64]) -> String {
    // 输入校验
    if amplitudes.len() != phases.len() { return error_json; }
    
    // 1. 基础统计
    let mean = amplitudes.iter().sum::<f64>() / n;
    let variance = amplitudes.iter().map(|a| (a - mean).powi(2)).sum::<f64>() / n;
    
    // 2. 过零率计数
    let mut zero_crossings = 0;
    for i in 1..n {
        if (amplitudes[i-1] - mean).signum() != (amplitudes[i] - mean).signum() {
            zero_crossings += 1;
        }
    }
    
    // 3. 频率估计（假设 100Hz 采样率）
    let duration_secs = n as f64 / 100.0;
    let estimated_freq = zero_crossings as f64 / (2.0 * duration_secs);
    let breathing_rate_bpm = estimated_freq * 60.0;
    
    // 4. 置信度计算
    let confidence = if variance > 0.001 && breathing_rate_bpm > 4.0 && breathing_rate_bpm < 40.0 {
        let regularity = 1.0 - (variance.sqrt() / mean.abs().max(0.01)).min(1.0);
        (regularity * 0.8 + 0.2).min(1.0)
    } else { 0.0 };
    
    serde_json::json!({ ... }).to_string()
}
```

### 3.3 协议与接口

#### 3.3.1 wasm-bindgen 导出约定

所有 JavaScript 可调用的方法都使用 `#[wasm_bindgen]` 属性：

```rust
#[wasm_bindgen(js_name = createEvent)]
pub fn create_event(&self, disaster_type: &str, ...) -> String
```

**命名约定**:
- Rust 方法: `snake_case`
- JavaScript 方法: `camelCase`（通过 `js_name` 指定）

#### 3.3.2 JavaScript 类型映射

| Rust 类型 | JavaScript 类型 | 转换方式 |
|----------|----------------|---------|
| `String` | `string` | 直接转换 |
| `f64` | `number` | 直接转换 |
| `u8` | `number` | 直接转换 |
| `bool` | `boolean` | 直接转换 |
| `struct` | `Object` | `serde_wasm_bindgen::to_value` |
| `Vec<T>` | `Array` | `serde_wasm_bindgen::to_value` |
| `Option<T>` | `T \| undefined` | 手动处理 |

#### 3.3.3 WebSocket 消息协议

当前支持的消息类型（JSON 格式）:
```json
{
  "type": "survivor_detection",
  "data": { ... }
}
```

```json
{
  "type": "zone_update", 
  "data": { ... }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm/
├── Cargo.toml           # 包配置和依赖
├── src/
│   ├── lib.rs          # 模块入口，基础 WASM 函数
│   └── mat.rs          # MatDashboard 完整实现（1673 行）
└── README.md           # 文档（非研究目标）
```

### 4.2 核心代码位置

| 功能 | 文件 | 行号范围 |
|-----|------|---------|
| WASM 初始化 | `src/lib.rs` | 67-132 |
| 日志初始化 | `src/lib.rs` | 82-98 |
| MatDashboard 定义 | `src/mat.rs` | 478-481 |
| 事件管理 | `src/mat.rs` | 499-572 |
| 区域管理 | `src/mat.rs` | 574-783 |
| 幸存者管理 | `src/mat.rs` | 785-971 |
| 警报管理 | `src/mat.rs` | 973-1067 |
| 统计信息 | `src/mat.rs` | 1069-1123 |
| 回调注册 | `src/mat.rs` | 1125-1159 |
| Canvas 渲染 | `src/mat.rs` | 1161-1301 |
| CSI 数据处理 | `src/mat.rs` | 1303-1418 |
| WebSocket 连接 | `src/mat.rs` | 1420-1477 |
| TypeScript 定义 | `src/mat.rs` | 1489-1634 |
| 单元测试 | `src/mat.rs` | 1636-1673 |

### 4.3 关键类型定义

| 类型 | 定义位置 | 说明 |
|-----|---------|------|
| `JsDisasterType` | `mat.rs:52` | 灾难类型枚举 |
| `JsTriageStatus` | `mat.rs:72` | 分诊状态枚举 |
| `JsZoneStatus` | `mat.rs:112` | 区域状态枚举 |
| `JsAlertPriority` | `mat.rs:122` | 警报优先级枚举 |
| `JsSurvivor` | `mat.rs:137` | 幸存者数据结构 |
| `JsScanZone` | `mat.rs:190` | 扫描区域数据结构 |
| `JsAlert` | `mat.rs:209` | 警报数据结构 |
| `JsDashboardStats` | `mat.rs:237` | 仪表板统计数据 |
| `InternalSurvivor` | `mat.rs:267` | 内部幸存者状态 |
| `InternalZone` | `mat.rs:325` | 内部区域状态 |
| `InternalAlert` | `mat.rs:393` | 内部警报状态 |
| `DashboardState` | `mat.rs:434` | 仪表板状态容器 |
| `MatDashboard` | `mat.rs:479` | 主仪表板类 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
# WASM 绑定核心
wasm-bindgen = "0.2"
wasm-bindgen-futures = "0.4"
js-sys = "0.3"
web-sys = { version = "0.3", features = [
    "console", "Window", "Document", "Element",
    "HtmlCanvasElement", "CanvasRenderingContext2d",
    "WebSocket", "MessageEvent", "ErrorEvent", "CloseEvent",
    "BinaryType", "Performance",
] }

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

# 时间和 UUID
chrono = { version = "0.4", features = ["serde", "wasmbind"] }
uuid = { version = "1.6", features = ["v4", "serde", "js"] }
getrandom = { version = "0.2", features = ["js"] }

# 可选：MAT 集成
wifi-densepose-mat = { version = "0.3.0", path = "../wifi-densepose-mat", optional = true, features = ["serde"] }
```

### 5.2 依赖关系图

```
wifi-densepose-wasm
├── wasm-bindgen          # Rust-JS FFI 绑定
├── wasm-bindgen-futures  # Future/Promise 桥接
├── js-sys               # JavaScript 全局对象绑定
├── web-sys              # Web API 绑定（Canvas, WebSocket）
├── serde-wasm-bindgen   # Serde 与 wasm-bindgen 集成
├── chrono               # 时间处理（wasmbind 特性启用）
├── uuid                 # UUID 生成（js 特性启用）
├── getrandom            # 随机数（js 特性启用）
└── wifi-densepose-mat [optional]  # 可选原生 MAT 集成
```

### 5.3 上游调用方

当前 crate 是叶子节点，没有直接的 Rust 调用方。调用方是：

1. **JavaScript/TypeScript 应用**: 通过 WASM-JS FFI 调用
2. **wasm-pack**: 构建工具，生成 npm 包

### 5.4 下游依赖

| 依赖 | 用途 | 可选 |
|-----|------|-----|
| `wifi-densepose-mat` | 可选的 MAT 原生功能集成 | 是（`mat` feature） |

**注意**: 当前实现中 `wifi-densepose-mat` 依赖已声明但未在核心代码中使用。`mat.rs` 实现了独立的简化版功能。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存管理风险

**风险**: `Closure::forget()` 导致内存泄漏

**位置**: `mat.rs:1462, 1470` (WebSocket 回调)

```rust
ws.set_onmessage(Some(onmessage_callback.as_ref().unchecked_ref()));
onmessage_callback.forget();  // 永久泄漏 Closure 内存
```

**影响**: 每次 WebSocket 连接都会泄漏两个 Closure 对象

**缓解**: 当前实现中 WebSocket 连接通常生命周期较长，泄漏影响有限

#### 6.1.2 线程安全假设

**风险**: `Rc<RefCell<T>>` 不是线程安全的

**位置**: 整个 `DashboardState` 管理

**影响**: 如果在多线程 WASM 环境（如 Web Workers）中使用会导致未定义行为

**缓解**: 当前 WASM 是单线程的，但未来 WASI 或 SharedArrayBuffer 场景需要改为 `Arc<Mutex<T>>`

#### 6.1.3 采样率硬编码

**风险**: CSI 处理假设 100Hz 采样率

**位置**: `mat.rs:1353`

```rust
let assumed_sample_rate = 100.0_f64;
```

**影响**: 实际硬件采样率可能不同（如 ESP32 通常是 1000Hz），导致呼吸率计算错误

#### 6.1.4 回调错误静默

**风险**: JavaScript 回调错误被忽略

**位置**: `mat.rs:618, 658, 700, 750, 855, 965, 1032`

```rust
let _ = callback.call1(&this, &value);  // 错误被丢弃
```

**影响**: JS 回调异常不会传播到 Rust，可能导致调试困难

### 6.2 边界条件

| 边界 | 行为 | 测试覆盖 |
|-----|------|---------|
| 空 CSI 数据 | 返回错误 JSON | 无单元测试 |
| CSI 长度不匹配 | 返回错误 JSON | 无单元测试 |
| 无效 UUID 字符串 | 返回 false/undefined | 部分覆盖 |
| 空区域列表 | 正常渲染（无操作） | 未明确测试 |
| 大量幸存者（>1000） | 线性遍历，可能卡顿 | 无性能测试 |
| 多边形顶点 < 3 | contains_point 返回 false | 已覆盖 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **修复内存泄漏**
   ```rust
   // 建议：存储 Closure 引用，在 disconnect 时释放
   struct WebSocketHandle {
       ws: WebSocket,
       onmessage: Closure<dyn FnMut(MessageEvent)>,
       onerror: Closure<dyn FnMut(ErrorEvent)>,
   }
   ```

2. **动态采样率检测**
   ```rust
   pub fn push_csi_data_with_rate(&self, amplitudes: &[f64], phases: &[f64], sample_rate_hz: f64) -> String
   ```

3. **添加回调错误处理**
   ```rust
   if let Err(e) = callback.call1(&this, &value) {
       log::error!("JavaScript callback error: {:?}", e);
   }
   ```

#### 6.3.2 中优先级

4. **集成真实 MAT crate**
   - 当前 `wifi-densepose-mat` 依赖未实际使用
   - 建议通过 feature flag 选择使用原生 MAT 或简化实现

5. **WebSocket 重连机制**
   - 当前实现无自动重连
   - 建议添加指数退避重连策略

6. **性能优化**
   - 幸存者/区域数量大时使用空间索引（如 R-tree）加速包含检测
   - Canvas 渲染使用 requestAnimationFrame 节流

#### 6.3.3 低优先级

7. **TypeScript 定义生成**
   - 当前使用硬编码字符串 `get_typescript_definitions()`
   - 建议改用 `wasm-bindgen` 的 TypeScript 生成或 `ts-rs`

8. **单元测试扩展**
   - 当前仅 4 个基础测试
   - 建议添加 CSI 处理、Canvas 渲染、回调机制的测试

9. **国际化支持**
   - 警报消息和区域名称当前仅支持英文
   - 建议添加 i18n 框架集成点

### 6.4 与 wifi-densepose-mat 的关系

当前 `wifi-densepose-wasm` 实现了 `wifi-densepose-mat` 的简化版本，主要差异：

| 特性 | wifi-densepose-wasm | wifi-densepose-mat |
|-----|---------------------|-------------------|
| 领域模型 | 简化版（无历史记录、无元数据） | 完整 DDD 实现 |
| 信号处理 | 基础过零率分析 | FFT + 高级滤波 + ML |
| 定位 | 2D Canvas 坐标 | 3D 地理坐标 + 三角测量 |
| 分诊 | 简单枚举映射 | START 协议完整实现 |
| 事件溯源 | 无 | 完整 EventStore |
| 异步 | 无（同步 WASM） | 完整 async/await |

**建议**: 长期应统一使用 `wifi-densepose-mat` 的核心逻辑，`wifi-densepose-wasm` 仅作为 FFI 薄层。

---

## 7. 附录

### 7.1 构建命令

```bash
# 开发构建
wasm-pack build --target web --features mat --dev

# 生产构建（优化）
wasm-pack build --target web --features mat --release

# 仅使用 cargo
cargo build --target wasm32-unknown-unknown --features mat
```

### 7.2 测试命令

```bash
# WASM 测试（需要 wasm-pack）
wasm-pack test --headless --firefox

# 或使用 Node.js 环境
wasm-pack test --node
```

### 7.3 Feature 标志

| Feature | 默认 | 说明 |
|--------|-----|------|
| `default` | 是 | 包含 `console_error_panic_hook` |
| `console_error_panic_hook` | 是 | 更好的 panic 错误信息 |
| `mat` | 否 | 启用 `wifi-densepose-mat` 集成 |

---

*文档结束*
