# App.tsx 深度研究文档

## 场景与职责

`App.tsx` 是 RuView Desktop 应用程序的根组件，作为整个桌面应用的入口点和主布局控制器。它是 Tauri 前端架构的核心，负责：

1. **应用级状态管理**：维护全局导航状态、实时连接状态和设备发现状态
2. **侧边栏导航系统**：提供 9 个功能页面的导航入口
3. **实时状态轮询**：每 8 秒轮询后端获取节点发现状态和服务端运行状态
4. **页面路由渲染**：根据当前激活页面动态渲染对应的功能组件
5. **品牌展示**：显示 RuView 品牌标识和应用版本

该组件位于 `wifi-densepose-desktop` crate 的 UI 层，是 React + TypeScript + Tauri 技术栈的核心文件。

## 功能点目的

### 1. 页面导航系统
- **目的**：提供直观的侧边栏导航，让用户在 9 个功能模块间切换
- **页面列表**：
  - Dashboard: 系统概览和快速操作
  - Discovery: 网络发现
  - Nodes: 节点管理
  - Flash: 固件烧录
  - OTA: 空中升级
  - WASM: 边缘模块 (Edge Modules)
  - Sensing: 感知服务
  - Mesh: 网格视图
  - Settings: 设置

### 2. 实时状态监控
- **目的**：持续监控 ESP32 节点和服务端的健康状态
- **监控指标**：
  - 节点总数和在线数量
  - 服务端运行状态和端口号
- **轮询机制**：每 8000ms 通过 Tauri invoke 调用后端命令

### 3. 页面过渡动画
- **目的**：提供流畅的页面切换体验
- **实现**：通过 `pageKey` 状态触发 React key 变化，配合 CSS 动画实现淡入缩放效果

### 4. 状态栏展示
- **目的**：在底部状态栏显示关键系统信息
- **展示内容**：品牌标识、在线节点数、服务端状态、当前时间、服务端端口

## 具体技术实现

### 关键数据结构

```typescript
// 页面类型定义（联合类型）
type Page = "dashboard" | "discovery" | "nodes" | "flash" | "ota" | "wasm" | "sensing" | "mesh" | "settings";

// 导航项配置
interface NavItem {
  id: Page;
  label: string;
  icon: string;  // Unicode 字符作为图标
}

// 实时状态数据结构
interface LiveStatus {
  nodeCount: number;      // 发现的节点总数
  onlineCount: number;    // 在线节点数
  serverRunning: boolean; // 服务端是否运行
  serverPort: number | null; // HTTP 服务端口号
}
```

### 导航配置常量

```typescript
const NAV_ITEMS: NavItem[] = [
  { id: "dashboard", label: "Dashboard", icon: "\u25A6" },   // ▦
  { id: "discovery", label: "Discovery", icon: "\u25CE" }, // ◎
  { id: "nodes", label: "Nodes", icon: "\u25C9" },         // ◉
  { id: "flash", label: "Flash", icon: "\u26A1" },         // ⚡
  { id: "ota", label: "OTA", icon: "\u2B06" },             // ⬆
  { id: "wasm", label: "Edge Modules", icon: "\u2B21" },   // ⬡
  { id: "sensing", label: "Sensing", icon: "\u2248" },     // ≈
  { id: "mesh", label: "Mesh View", icon: "\u2B2F" },      // ⬯
  { id: "settings", label: "Settings", icon: "\u2699" },   // ⚙
];
```

### 关键流程

#### 1. 导航切换流程
```
用户点击导航项 → navigateTo(page) → setActivePage(page) → setPageKey(k => k + 1) → renderPage() 渲染新页面
```

#### 2. 实时状态轮询流程
```
useEffect 挂载 → poll() 执行 → Promise.all([
  invoke("discover_nodes", { timeoutMs: 2000 }),
  invoke("server_status")
]) → setLiveStatus() → setInterval(poll, 8000)
```

#### 3. 页面渲染流程
```typescript
const renderPage = () => {
  switch (activePage) {
    case "dashboard": return <Dashboard onNavigate={navigateTo} />;
    case "discovery": return <NetworkDiscovery onNavigate={navigateTo} />;
    case "nodes": return <Nodes />;
    case "flash": return <FlashFirmware />;
    case "ota": return <OtaUpdate />;
    case "wasm": return <EdgeModules />;
    case "sensing": return <Sensing />;
    case "mesh": return <MeshView />;
    case "settings": return <Settings />;
  }
};
```

### Tauri 命令调用

| 命令 | 参数 | 返回值 | 用途 |
|------|------|--------|------|
| `discover_nodes` | `{ timeoutMs: number }` | `Array<{ health: string }>` | 发现网络中的 ESP32 节点 |
| `server_status` | 无 | `{ running: boolean, http_port: number \| null }` | 获取感知服务端状态 |

### CSS 设计系统集成

组件使用 CSS 变量进行样式定义，与 `design-system.css` 紧密集成：

```css
/* 主要使用的 CSS 变量 */
--bg-base: #0d1117        /* 主背景 */
--bg-surface: #161b22     /* 侧边栏背景 */
--text-primary: #e6edf3   /* 主文字 */
--text-secondary: #8b949e /* 次要文字 */
--text-muted: #484f58     /* 弱化文字 */
--accent: #7c3aed         /* 主题色（紫色）*/
--border: #30363d         /* 边框色 */
--status-online: #3fb950  /* 在线状态绿 */
--status-error: #f85149   /* 错误状态红 */
```

## 关键代码路径与文件引用

### 直接依赖文件

| 文件路径 | 导入内容 | 用途 |
|----------|----------|------|
| `./version` | `APP_VERSION` | 显示应用版本号 |
| `./pages/Dashboard` | `Dashboard` 组件 | 仪表板页面 |
| `./pages/Nodes` | `Nodes` 组件 | 节点列表页面 |
| `./pages/NetworkDiscovery` | `NetworkDiscovery` 组件 | 网络发现页面 |
| `./pages/FlashFirmware` | `FlashFirmware` 组件 | 固件烧录页面 |
| `./pages/OtaUpdate` | `OtaUpdate` 组件 | OTA 升级页面 |
| `./pages/EdgeModules` | `EdgeModules` 组件 | WASM 模块页面 |
| `./pages/Sensing` | `Sensing` 组件 | 感知服务页面 |
| `./pages/MeshView` | `MeshView` 组件 | 网格视图页面 |
| `./pages/Settings` | `Settings` 组件 | 设置页面 |

### 样式依赖

| 文件路径 | 说明 |
|----------|------|
| `./design-system.css` | 全局设计系统样式，定义 CSS 变量和组件类 |

### Tauri API 依赖

| 包名 | 导入 | 用途 |
|------|------|------|
| `@tauri-apps/api/core` | `invoke` | 调用 Rust 后端命令 |

### 后端命令实现

| 命令 | 后端文件路径 |
|------|--------------|
| `discover_nodes` | `src/commands/discovery.rs` |
| `server_status` | `src/commands/server.rs` |

## 依赖与外部交互

### 前端依赖

```json
{
  "dependencies": {
    "@tauri-apps/api": "^2.0.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  }
}
```

### 后端交互

1. **节点发现**：通过 `discover_nodes` 命令调用 Rust 后端的 mDNS + UDP 发现机制
2. **服务状态**：通过 `server_status` 命令获取感知服务进程状态

### 浏览器兼容性处理

```typescript
try {
  const { invoke } = await import("@tauri-apps/api/core");
  // ... 调用后端
} catch {
  // Tauri not available (browser preview) — leave defaults
}
```

代码通过 try-catch 处理 Tauri API 不可用的情况，支持浏览器预览模式。

## 风险、边界与改进建议

### 当前风险

1. **轮询频率固定**：8 秒轮询间隔是硬编码的，无法根据网络状况动态调整
2. **错误处理静默**：Tauri 调用失败时仅静默处理，用户无感知
3. **内存泄漏风险**：`useEffect` 清理函数正确实现，但页面切换频繁时可能累积事件监听器
4. **类型安全**：`Page` 类型与 `NAV_ITEMS` 配置需手动同步，易出错

### 边界情况

1. **空节点列表**：当未发现节点时，状态栏显示 "No nodes"
2. **服务端未启动**：显示 "stopped" 状态和红色指示点
3. **浏览器环境**：Tauri API 不可用时，所有状态保持默认值
4. **快速导航**：`pageKey` 递增确保页面组件完全重新挂载

### 改进建议

1. **配置化轮询间隔**：
   ```typescript
   const POLL_INTERVAL = import.meta.env.VITE_POLL_INTERVAL ?? 8000;
   ```

2. **错误提示增强**：
   ```typescript
   const [connectionError, setConnectionError] = useState<string | null>(null);
   // 在 UI 中显示连接错误提示
   ```

3. **导航配置类型安全**：
   ```typescript
   const NAV_ITEMS = [...] as const;
   type Page = typeof NAV_ITEMS[number]['id'];
   ```

4. **使用 Tauri Event 替代轮询**：
   - 后端推送状态变化事件，前端监听而非轮询
   - 减少不必要的 IPC 调用

5. **添加加载状态指示**：
   - 在状态栏添加数据刷新动画
   - 显示最后一次成功更新的时间戳

6. **键盘导航支持**：
   - 添加 Alt+数字键快速切换页面
   - 支持键盘焦点管理
