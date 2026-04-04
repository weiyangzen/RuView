# GaussianSplatWebView.tsx 研究文档

## 场景与职责

`GaussianSplatWebView.tsx` 是 WiFi-DensePose 移动端应用的 **原生平台 WebView 包装组件**，专门用于在 iOS/Android 原生环境中渲染基于 Three.js 的 3D 高斯 splat 可视化。该组件通过 `react-native-webview` 将 HTML/JS 渲染引擎嵌入到原生应用中，实现跨平台的 3D 人体姿态和信号场可视化。

### 核心职责
1. **原生 WebView 封装**: 提供 React Native 与 WebView 之间的桥梁
2. **HTML 内容加载**: 加载 `gaussian-splats.html` 作为 3D 渲染引擎
3. **双向通信支持**: 支持从 WebView 接收消息（如 FPS、就绪状态、错误）
4. **平台适配**: 与 `.web.tsx` 版本形成互补，覆盖移动端原生场景

---

## 功能点目的

### 1. WebView 渲染封装
- **目的**: 在原生移动平台（iOS/Android）中渲染复杂的 3D 场景
- **实现**: 使用 `react-native-webview` 组件加载本地 HTML 资源
- **背景色**: `#0A0E1A`（深蓝黑色），与整体应用主题保持一致

### 2. 安全与权限控制
- **originWhitelist**: `['*']` 允许所有来源（本地 HTML 需要）
- **allowFileAccess**: `false` 禁用文件访问，增强安全性
- **javaScriptEnabled**: 启用 JavaScript 执行（Three.js 必需）

### 3. 事件处理
- **onMessage**: 接收来自 WebView 的消息（READY、FPS_TICK、ERROR）
- **onError**: 处理 WebView 渲染失败
- **onLayout**: 支持布局变化监听（可选）

---

## 具体技术实现

### 关键数据结构

```typescript
// 组件 Props 接口
interface GaussianSplatWebViewProps {
  onMessage: (event: WebViewMessageEvent) => void;  // 消息回调
  onError: () => void;                               // 错误回调
  webViewRef: RefObject<WebView | null>;            // WebView 引用
  onLayout?: (event: LayoutChangeEvent) => void;    // 布局变化回调（可选）
}
```

### HTML 资源加载

```typescript
import GAUSSIAN_SPLATS_HTML from '@/assets/webview/gaussian-splats.html';

// 运行时类型检查，确保 HTML 内容有效
const html = typeof GAUSSIAN_SPLATS_HTML === 'string' ? GAUSSIAN_SPLATS_HTML : '';
```

### WebView 配置

| 属性 | 值 | 说明 |
|------|-----|------|
| `originWhitelist` | `['*']` | 允许所有来源，本地 HTML 必需 |
| `allowFileAccess` | `false` | 禁用文件系统访问 |
| `javaScriptEnabled` | `true` | 启用 JS（Three.js 依赖） |
| `source` | `{ html }` | 内联 HTML 内容 |

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.tsx`

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `@/assets/webview/gaussian-splats.html` | 3D 渲染引擎 HTML（585 行，包含 Three.js 场景） |
| `react-native-webview` | WebView 原生组件 |
| `react-native` (LayoutChangeEvent, StyleSheet) | RN 类型和样式 |

### 调用方

| 文件路径 | 调用方式 |
|----------|----------|
| `LiveScreen/index.tsx` | 动态 `require('./GaussianSplatWebView')` 条件加载 |

### 相关文件

| 文件路径 | 关系 |
|----------|------|
| `GaussianSplatWebView.web.tsx` | Web 平台实现（功能完整版） |
| `useGaussianBridge.ts` | WebView 通信 Hook（当前未直接使用） |

---

## 依赖与外部交互

### 运行时依赖

```
react-native-webview
  └── WebView 原生组件
      ├── iOS: WKWebView
      └── Android: WebView
```

### HTML 内容结构

`gaussian-splats.html` 包含：
- **Three.js CDN**: `r165` 版本
- **OrbitControls**: 相机控制
- **GaussianSplatRenderer 类**: 自定义 splat 渲染器
- **着色器**: 自定义顶点/片段着色器实现 soft-edge disc
- **消息协议**: 与 RN 层通信的 `postMessage` 接口

### 通信协议

WebView ↔ React Native 消息类型：
- `READY`: 渲染器初始化完成
- `FPS_TICK`: 每秒帧率报告 `{ fps: number }`
- `ERROR`: 错误报告 `{ message: string }`
- `FRAME_UPDATE`: RN → WebView 发送感知数据帧

---

## 风险、边界与改进建议

### 当前风险

1. **HTML 内容为空风险**
   - 代码中检查 `typeof GAUSSIAN_SPLATS_HTML === 'string'`，但降级为空字符串可能导致白屏
   - **建议**: 添加空内容警告日志

2. **WebView 内存泄漏**
   - 组件卸载时未显式清理 WebView
   - **建议**: 添加 `useEffect` 清理逻辑，调用 `webViewRef.current?.injectJavaScript('renderer?.dispose()')`

3. **错误处理过于简单**
   - `onError` 仅触发回调，无重试机制
   - **建议**: 集成指数退避重试

### 平台边界

| 平台 | 支持状态 | 说明 |
|------|----------|------|
| iOS | ✅ 支持 | WKWebView 自动使用 |
| Android | ✅ 支持 | 系统 WebView |
| Web | ❌ 不支持 | 使用 `.web.tsx` 版本 |

### 改进建议

1. **性能优化**
   ```typescript
   // 建议添加
   <WebView
     {...props}
     androidHardwareAccelerationDisabled={false}
     androidLayerType="hardware"
     mixedContentMode="always"
   />
   ```

2. **通信增强**
   - 当前仅接收消息，建议集成 `useGaussianBridge` 实现双向通信
   - 支持发送 `FRAME_UPDATE` 消息到 WebView

3. **TypeScript 严格性**
   ```typescript
   // 建议明确 HTML 模块类型
   declare module '*.html' {
     const content: string;
     export default content;
   }
   ```

4. **测试覆盖**
   - 当前测试仅验证模块导出
   - 建议添加 WebView 事件模拟测试

### 架构关系图

```
LiveScreen (index.tsx)
    ├── 平台判断: Platform.OS === 'web'
    │       ├── true → WebLiveViewer → GaussianSplatWebViewWeb
    │       └── false → NativeLiveViewer → GaussianSplatWebView
    │
    └── GaussianSplatWebView
            └── react-native-webview
                    └── gaussian-splats.html (Three.js 场景)
```
