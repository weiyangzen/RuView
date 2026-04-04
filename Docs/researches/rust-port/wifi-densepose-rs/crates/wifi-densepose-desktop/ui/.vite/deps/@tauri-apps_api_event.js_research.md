# @tauri-apps/api/event.js 研究文档

## 场景与职责

本文件是 Vite 预构建缓存文件，对应 `@tauri-apps/api/event` 模块。提供 Tauri 应用的事件系统功能，支持前端与后端之间的事件发布/订阅通信。

**核心职责**：
- 实现 Tauri 事件总线机制
- 支持前端监听后端发出的事件
- 支持前端向后端或其他窗口发送事件
- 管理窗口生命周期事件（resize、move、focus 等）

## 功能点目的

### 1. TauriEvent 枚举（预定义事件）

定义了 Tauri 框架级事件常量，用于监听窗口和 WebView 状态变化：

| 事件常量 | 值 | 触发场景 |
|----------|-----|----------|
| `WINDOW_RESIZED` | `tauri://resize` | 窗口大小改变 |
| `WINDOW_MOVED` | `tauri://move` | 窗口位置移动 |
| `WINDOW_CLOSE_REQUESTED` | `tauri://close-requested` | 请求关闭窗口 |
| `WINDOW_DESTROYED` | `tauri://destroyed` | 窗口已销毁 |
| `WINDOW_FOCUS` | `tauri://focus` | 窗口获得焦点 |
| `WINDOW_BLUR` | `tauri://blur` | 窗口失去焦点 |
| `WINDOW_SCALE_FACTOR_CHANGED` | `tauri://scale-change` | DPI 缩放变化 |
| `WINDOW_THEME_CHANGED` | `tauri://theme-changed` | 系统主题切换 |
| `WINDOW_CREATED` | `tauri://window-created` | 新窗口创建 |
| `WEBVIEW_CREATED` | `tauri://webview-created` | 新 WebView 创建 |
| `DRAG_ENTER` | `tauri://drag-enter` | 拖放进入窗口 |
| `DRAG_OVER` | `tauri://drag-over` | 拖放悬停 |
| `DRAG_DROP` | `tauri://drag-drop` | 拖放释放 |
| `DRAG_LEAVE` | `tauri://drag-leave` | 拖放离开 |

### 2. 核心函数

| 函数 | 签名 | 用途 |
|------|------|------|
| `listen` | `(event, handler, options?) => Promise<unlisten>` | 注册事件监听器 |
| `once` | `(event, handler, options?) => Promise<unlisten>` | 只监听一次 |
| `emit` | `(event, payload?) => Promise<void>` | 向后端发送事件 |
| `emitTo` | `(target, event, payload?) => Promise<void>` | 向指定目标发送事件 |

## 具体技术实现

### 事件监听机制

```javascript
async function listen(event, handler, options) {
  // 目标解析：支持字符串标签或对象配置
  const target = typeof options?.target === "string" 
    ? { kind: "AnyLabel", label: options.target } 
    : options?.target ?? { kind: "Any" };
  
  // 调用 Rust 端注册监听，返回 eventId
  return invoke("plugin:event|listen", {
    event,
    target,
    handler: transformCallback(handler)  // 转换回调为 IPC 可用格式
  }).then((eventId) => {
    // 返回取消监听函数
    return async () => _unlisten(event, eventId);
  });
}
```

### 取消监听流程

```javascript
async function _unlisten(event, eventId) {
  // 先在前端注销
  window.__TAURI_EVENT_PLUGIN_INTERNALS__.unregisterListener(event, eventId);
  // 再通知后端
  await invoke("plugin:event|unlisten", { event, eventId });
}
```

### 事件发送流程

```javascript
// 全局广播
async function emit(event, payload) {
  await invoke("plugin:event|emit", { event, payload });
}

// 定向发送（指定窗口/标签）
async function emitTo(target, event, payload) {
  const eventTarget = typeof target === "string" 
    ? { kind: "AnyLabel", label: target } 
    : target;
  await invoke("plugin:event|emit_to", { target: eventTarget, event, payload });
}
```

### 目标配置结构

```typescript
type EventTarget = 
  | { kind: "Any" }                    // 任何目标
  | { kind: "AnyLabel"; label: string } // 指定标签
  | { kind: "Window"; label: string }   // 指定窗口
  | { kind: "Webview"; label: string }; // 指定 WebView
```

## 关键代码路径与文件引用

### 调用方（被谁使用）

```
ui/src/pages/FlashFirmware.tsx
├── import { listen } from "@tauri-apps/api/event";
├── Line 39: listen<FlashProgress>("flash-progress", (event) => {
│              setProgress(event.payload);
│            })
└── 用途：监听固件刷写进度事件
```

### 被调用方（依赖谁）

```
chunk-YQTFE5VL.js
├── invoke() - 用于调用 event 插件命令
└── transformCallback() - 将 JS 回调转换为 IPC 回调标识

chunk-BUSYA2B4.js
└── CommonJS 辅助函数（间接依赖）

全局对象
├── window.__TAURI_EVENT_PLUGIN_INTERNALS__
│   └── unregisterListener() - 前端注销监听
└── window.__TAURI_INTERNALS__
    └── invoke() - IPC 调用入口
```

### Rust 后端对应

```rust
// Tauri event 插件命令
plugin:event|listen      -> 注册事件监听
plugin:event|unlisten    -> 注销事件监听
plugin:event|emit        -> 发送事件
plugin:event|emit_to     -> 定向发送
```

## 依赖与外部交互

### 模块依赖

```
@tauri-apps_api_event.js
├── chunk-YQTFE5VL.js
│   ├── invoke() - IPC 调用
│   └── transformCallback() - 回调转换
└── chunk-BUSYA2B4.js (间接)
```

### 运行时全局对象

| 对象 | 方法/属性 | 用途 |
|------|-----------|------|
| `window.__TAURI_INTERNALS__` | `invoke(cmd, args)` | 执行 IPC 调用 |
| `window.__TAURI_INTERNALS__` | `transformCallback(cb, once?)` | 包装回调函数 |
| `window.__TAURI_EVENT_PLUGIN_INTERNALS__` | `unregisterListener(event, id)` | 前端注销监听 |

### 构建信息

- 原始源文件：`../../node_modules/@tauri-apps/api/event.js`
- 文件哈希：`5c1fbd95`
- 无需 CommonJS 互操作

## 风险、边界与改进建议

### 风险点

1. **内存泄漏风险**
   - 监听器未正确取消会导致内存泄漏
   - 组件卸载时必须调用返回的 `unlisten()` 函数
   - 当前代码已正确处理（FlashFirmware.tsx:37-43）

2. **事件命名冲突**
   - 自定义事件应避免使用 `tauri://` 前缀
   - 建议使用应用特定的命名空间（如 `ruview://flash-progress`）

3. **类型安全**
   - 事件 payload 类型在运行时无法保证
   - 建议使用 TypeScript 泛型明确类型（已在使用）

### 边界条件

| 场景 | 行为 |
|------|------|
| 重复监听同一事件 | 多个独立监听器，各自触发 |
| 窗口关闭后监听 | 自动清理，但建议显式 unlisten |
| 后端未启动 | invoke 调用失败，Promise 拒绝 |
| payload 过大 | 受 Tauri IPC 限制（默认 16MB） |

### 改进建议

1. **Hook 封装**
   ```typescript
   // 建议封装为 React Hook
   function useTauriEvent<T>(event: string, handler: (payload: T) => void) {
     useEffect(() => {
       let unlisten: (() => void) | undefined;
       listen<T>(event, (e) => handler(e.payload)).then(fn => unlisten = fn);
       return () => unlisten?.();
     }, [event, handler]);
   }
   ```

2. **错误处理增强**
   ```typescript
   // 当前实现缺少错误处理
   listen(event, handler).catch(err => {
     console.error(`Failed to listen to ${event}:`, err);
   });
   ```

3. **事件命名规范**
   - 建议统一使用 `app-name://event-name` 格式
   - 建立事件类型定义文件

4. **性能优化**
   - 高频事件考虑节流/防抖
   - 大数据 payload 考虑使用 Channel 替代

### 实际使用案例

```typescript
// FlashFirmware.tsx 中的正确使用
useEffect(() => {
  let unlisten: (() => void) | undefined;
  listen<FlashProgress>("flash-progress", (event) => {
    setProgress(event.payload);
  }).then((fn) => { unlisten = fn; });
  
  return () => { unlisten?.(); };  // 正确清理
}, []);
```

### 相关文件

- `chunk-YQTFE5VL.js` - 提供 `invoke` 和 `transformCallback`
- `ui/src/pages/FlashFirmware.tsx` - 实际使用示例
- `_metadata.json` - Vite 构建元数据
