# WiFi-DensePose WASM Bindings - lib.rs 研究文档

## 场景与职责

`lib.rs` 是 WiFi-DensePose WebAssembly 绑定的入口模块，负责将 Rust 实现的 WiFi-DensePose 核心功能暴露给 JavaScript/浏览器环境。该模块是浏览器端灾难响应仪表盘的 WASM 接口层，使得前端 Web 应用能够直接调用 WiFi-Mat 相关的灾害检测和幸存者追踪功能。

**核心职责：**
1. 提供 WASM 模块初始化入口（`wasm_bindgen(start)`）
2. 导出 WiFi-Mat 仪表盘模块（`mat` 模块）
3. 提供基础工具函数（日志初始化、版本获取、性能计时）
4. 作为 JavaScript 与 Rust 核心库之间的桥梁

**使用场景：**
- 浏览器端实时灾害响应仪表盘
- Web 应用集成 WiFi-DensePose 信号处理功能
- 前端 Canvas 可视化渲染
- WebSocket 实时数据流处理

---

## 功能点目的

### 1. 模块初始化 (`init`)

```rust
#[wasm_bindgen(start)]
pub fn init() { ... }
```

**目的：** WASM 模块加载时自动执行，设置 panic hook 以在浏览器控制台输出友好的错误信息。

**关键特性：**
- 使用 `#[wasm_bindgen(start)]` 属性确保自动执行
- 条件编译 `console_error_panic_hook` 特性
- 调用 `console_error_panic_hook::set_once()` 避免重复设置

### 2. 日志初始化 (`init_logging`)

```rust
#[wasm_bindgen(js_name = initLogging)]
pub fn init_logging(level: &str) { ... }
```

**目的：** 允许 JavaScript 端配置 Rust 侧的日志级别，便于调试和监控。

**支持的日志级别：**
- `trace` / `debug` / `info` / `warn` / `error`
- 默认级别为 `info`

**实现细节：**
- 使用 `wasm_logger` crate 将 Rust 日志桥接到浏览器控制台
- 字符串匹配转换为 `log::Level` 枚举
- 初始化成功后记录日志确认

### 3. 版本信息 (`get_version`)

```rust
#[wasm_bindgen(js_name = getVersion)]
pub fn get_version() -> String { ... }
```

**目的：** 提供版本信息用于兼容性检查和调试。

**实现：** 编译时通过 `env!("CARGO_PKG_VERSION")` 获取 Cargo.toml 中的版本号。

### 4. 功能检测 (`is_mat_enabled`)

```rust
#[wasm_bindgen(js_name = isMatEnabled)]
pub fn is_mat_enabled() -> bool { true }
```

**目的：** 运行时检测 MAT 模块是否可用，返回硬编码的 `true` 表示当前构建包含 MAT 功能。

### 5. 性能计时 (`get_timestamp`)

```rust
#[wasm_bindgen(js_name = getTimestamp)]
pub fn get_timestamp() -> f64 { ... }
```

**目的：** 提供高精度时间戳用于性能测量。

**实现细节：**
- 通过 `web_sys::window()` 获取全局 window 对象
- 使用 `window.performance()` 获取 Performance API
- 返回 `performance.now()` 毫秒级时间戳

### 6. 类型重导出 (`types` 模块)

```rust
pub mod types {
    pub use super::mat::{
        JsAlert, JsAlertPriority, JsDashboardStats, JsDisasterType, 
        JsScanZone, JsSurvivor, JsTriageStatus, JsZoneStatus,
    };
}
```

**目的：** 将 `mat` 模块中的 JavaScript 兼容类型集中导出，方便外部统一引用。

---

## 具体技术实现

### WASM 绑定架构

```
┌─────────────────────────────────────────────────────────────┐
│                    JavaScript/浏览器                         │
│  import init, { MatDashboard, initLogging } from '...wasm.js' │
└─────────────────────────┬───────────────────────────────────┘
                          │ wasm_bindgen
┌─────────────────────────▼───────────────────────────────────┐
│                    lib.rs (WASM 绑定层)                       │
│  - init() - 初始化                                           │
│  - init_logging() - 日志配置                                  │
│  - get_version() - 版本信息                                   │
└─────────────────────────┬───────────────────────────────────┘
                          │ pub mod mat
┌─────────────────────────▼───────────────────────────────────┐
│                    mat.rs (MAT 模块实现)                      │
│  - MatDashboard - 主仪表盘类                                  │
│  - 幸存者/区域/警报管理                                       │
└─────────────────────────────────────────────────────────────┘
```

### 关键宏使用

| 宏 | 用途 |
|----|------|
| `#[wasm_bindgen]` | 标记函数/结构体为 WASM 导出 |
| `#[wasm_bindgen(start)]` | 标记模块初始化入口 |
| `#[wasm_bindgen(js_name = xxx)]` | 指定 JavaScript 侧函数名 |
| `env!(...)` | 编译时环境变量获取 |

### 依赖注入模式

```rust
// 条件编译特性检查
#[cfg(feature = "console_error_panic_hook")]
console_error_panic_hook::set_once();
```

这种设计允许构建时通过 Cargo features 控制功能开关，减小 WASM 包体积。

---

## 关键代码路径与文件引用

### 当前文件
- **路径：** `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm/src/lib.rs`
- **大小：** 3,932 bytes

### 依赖文件

| 文件 | 关系 | 说明 |
|------|------|------|
| `mat.rs` | 子模块 | WiFi-Mat 仪表盘核心实现 |
| `Cargo.toml` | 配置 | 依赖管理和特性开关 |

### 外部依赖

| Crate | 用途 |
|-------|------|
| `wasm_bindgen` | WASM/JS 绑定基础 |
| `wasm_logger` | 日志桥接 |
| `log` | Rust 日志接口 |
| `console_error_panic_hook` | Panic 信息输出到控制台（可选） |
| `web_sys` | Web API 访问 |

### 构建配置

**Cargo.toml 关键配置：**
```toml
[lib]
crate-type = ["cdylib", "rlib"]

[features]
default = ["console_error_panic_hook"]
mat = ["wifi-densepose-mat"]

[package.metadata.wasm-pack.profile.release]
wasm-opt = ["-O4", "--enable-mutable-globals"]
```

---

## 依赖与外部交互

### JavaScript 交互接口

```javascript
// 模块初始化
import init, { 
    MatDashboard, 
    initLogging, 
    getVersion, 
    isMatEnabled,
    getTimestamp 
} from './wifi_densepose_wasm.js';

async function main() {
    await init();  // 调用 Rust init()
    initLogging('info');  // 配置日志
    console.log(getVersion());  // 获取版本
    console.log(isMatEnabled());  // 检查功能
}
```

### Web API 使用

通过 `web_sys` 访问的浏览器 API：
- `window.performance()` - 高精度计时
- `console` - 日志输出

### 与 mat 模块的交互

```rust
// 导出 mat 模块的所有公共项
pub mod mat;
pub use mat::*;

// 类型重导出
pub mod types { ... }
```

---

## 风险、边界与改进建议

### 已知风险

1. **Panic Hook 重复设置**
   - 当前使用 `set_once()` 防止重复
   - 如果 JavaScript 多次加载模块，可能产生警告

2. **日志级别解析失败回退**
   - 未知日志级别默认回退到 `info`
   - 可能导致调试信息丢失

3. **硬编码功能开关**
   - `is_mat_enabled()` 始终返回 `true`
   - 未实际检查编译特性状态

### 边界条件

| 场景 | 行为 |
|------|------|
| 浏览器不支持 Performance API | expect("no performance object") 触发 panic |
| 非浏览器环境（Node.js） | web_sys::window() 返回 None，panic |
| 日志级别字符串大小写 | 自动转换为小写匹配 |

### 改进建议

1. **错误处理增强**
   - 使用 Result 而非 expect
   - 返回 JsValue 错误信息给 JavaScript

2. **动态功能检测**
   - is_mat_enabled() 应使用 cfg!(feature = "mat")

3. **日志级别验证**
   - 返回 Result 指示无效日志级别

4. **TypeScript 类型定义**
   - 当前通过 mat.rs 中的 get_typescript_definitions() 提供
   - 建议添加独立的 .d.ts 文件生成

### 测试覆盖

当前测试位于 `mat.rs` 模块，本文件无独立测试。建议添加：
- 初始化流程测试
- 日志配置测试
- 版本格式验证测试
