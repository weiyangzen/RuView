# useGaussianBridge.ts 研究文档

## 场景与职责

`useGaussianBridge.ts` 是 WiFi-DensePose 移动端应用的 **WebView 双向通信桥接 Hook**，专门用于在 React Native 原生层与 WebView 中的 3D 渲染器之间建立类型安全的消息通道。该 Hook 封装了消息序列化、注入 JavaScript、消息解析和状态管理，简化了 WebView 与 RN 之间的复杂通信。

### 核心职责
1. **消息序列化**: 将 JavaScript 对象序列化为可在 WebView 中执行的代码
2. **双向通信**: 支持 RN → WebView（`sendFrame`）和 WebView → RN（`onMessage`）
3. **状态管理**: 跟踪 WebView 就绪状态、FPS 和错误信息
4. **类型安全**: 提供完整的 TypeScript 类型定义

---

## 功能点目的

### 1. JavaScript 注入
- **目的**: 将数据从 RN 发送到 WebView 中的 HTML/JS
- **实现**: 使用 `webView.injectJavaScript()` 执行代码
- **序列化**: 将消息对象序列化为 JSON，通过 `MessageEvent` 分发

### 2. 消息协议实现
- **READY**: WebView 通知 RN 渲染器已就绪
- **FPS_TICK**: WebView 每秒报告渲染帧率
- **ERROR**: WebView 报告错误信息
- **FRAME_UPDATE**: RN 向 WebView 发送感知数据帧

### 3. 状态跟踪
- **isReady**: WebView 是否已完成初始化
- **fps**: 当前渲染帧率
- **error**: 通信或渲染错误信息

### 4. 重置机制
- **reset()**: 清除所有状态，用于重连或重试场景

---

## 具体技术实现

### 关键数据结构

```typescript
// 桥接消息类型
export type GaussianBridgeMessageType = 'READY' | 'FPS_TICK' | 'ERROR';

// 消息格式
interface BridgeMessage {
  type: GaussianBridgeMessageType;
  payload?: {
    fps?: number;
    message?: string;
  };
}

// Hook 返回接口
interface UseGaussianBridgeReturn {
  sendFrame: (frame: SensingFrame) => void;     // 发送数据帧
  onMessage: (event: WebViewMessageEvent) => void; // 处理接收消息
  isReady: boolean;                              // 就绪状态
  fps: number;                                   // 当前 FPS
  error: string | null;                          // 错误信息
  reset: () => void;                             // 重置状态
}
```

### JavaScript 注入实现

```typescript
// 将消息序列化为在 WebView 中执行的 JavaScript
const toJsonScript = (message: unknown): string => {
  const serialized = JSON.stringify(message);
  // 创建 MessageEvent 并分发到 window
  return `window.dispatchEvent(new MessageEvent('message', { 
    data: ${JSON.stringify(serialized)} 
  })); true;`;
};

// 使用示例
webView.injectJavaScript(`
  window.dispatchEvent(new MessageEvent('message', { 
    data: "{\\"type\\":\\"FRAME_UPDATE\\",\\"payload\\":{...}}" 
  })); true;
`);
```

### 消息发送流程

```typescript
const send = useCallback((message: unknown) => {
  const webView = webViewRef.current;
  if (!webView) return;  // 静默失败，WebView 未就绪
  
  webView.injectJavaScript(toJsonScript(message));
}, [webViewRef]);

const sendFrame = useCallback((frame: SensingFrame) => {
  send({
    type: 'FRAME_UPDATE',
    payload: frame,
  });
}, [send]);
```

### 消息接收处理

```typescript
const onMessage = useCallback((event: WebViewMessageEvent) => {
  let parsed: BridgeMessage | null = null;
  const raw = event.nativeEvent.data;

  // 支持字符串和对象两种格式
  if (typeof raw === 'string') {
    try {
      parsed = JSON.parse(raw) as BridgeMessage;
    } catch {
      setError('Invalid bridge message format');
      return;
    }
  } else if (typeof raw === 'object' && raw !== null) {
    parsed = raw as BridgeMessage;
  }

  if (!parsed) return;

  // 处理不同类型的消息
  switch (parsed.type) {
    case 'READY':
      setIsReady(true);
      setError(null);
      break;
    case 'FPS_TICK':
      const fpsValue = parsed.payload?.fps;
      if (typeof fpsValue === 'number' && Number.isFinite(fpsValue)) {
        setFps(Math.max(0, Math.floor(fpsValue)));
      }
      break;
    case 'ERROR':
      setError(parsed.payload?.message ?? 'Unknown bridge error');
      setIsReady(false);
      break;
  }
}, []);
```

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/LiveScreen/useGaussianBridge.ts` (97 行)

### 依赖类型

| 文件路径 | 用途 |
|----------|------|
| `react-native-webview` | `WebView`, `WebViewMessageEvent` 类型 |
| `@/types/sensing` | `SensingFrame` 类型 |

### 调用方

| 文件路径 | 状态 |
|----------|------|
| `LiveScreen/index.tsx` | **未直接使用** |
| `GaussianSplatWebView.tsx` | **未直接使用** |

**注意**: 当前 Hook 在代码库中未被直接调用，可能用于未来扩展或作为备用方案。

### 相关 HTML

| 文件路径 | 关系 |
|----------|------|
| `@/assets/webview/gaussian-splats.html` | 消息接收方/发送方 |

### HTML 端消息处理

```javascript
// gaussian-splats.html 中的消息路由
const routeMessage = (event) => {
  let message = event.data;
  if (typeof raw === 'string') {
    message = JSON.parse(raw);
  }

  switch (message.type) {
    case 'FRAME_UPDATE':
      renderer.update(message.payload);
      break;
    case 'RESIZE':
      renderer.resize(message.payload.width, message.payload.height);
      break;
    case 'DISPOSE':
      renderer.dispose();
      break;
  }
};

window.addEventListener('message', routeMessage);
```

---

## 依赖与外部交互

### React Native WebView API

```typescript
interface WebView {
  injectJavaScript(script: string): void;
}

interface WebViewMessageEvent {
  nativeEvent: {
    data: string | object;  // WebView 发送的消息
  };
}
```

### 消息协议详解

#### RN → WebView

| 类型 | 数据 | 说明 |
|------|------|------|
| `FRAME_UPDATE` | `SensingFrame` | 发送感知数据帧 |
| `RESIZE` | `{ width, height }` | 通知尺寸变化 |
| `DISPOSE` | - | 通知释放资源 |

#### WebView → RN

| 类型 | 数据 | 说明 |
|------|------|------|
| `READY` | - | 渲染器就绪 |
| `FPS_TICK` | `{ fps: number }` | 帧率报告 |
| `ERROR` | `{ message: string }` | 错误报告 |

### 与 gaussian-splats.html 的协作

```
useGaussianBridge
    ├── sendFrame()
    │       └── webView.injectJavaScript()
    │               └── gaussian-splats.html
    │                       └── window.addEventListener('message')
    │                               └── renderer.update()
    │
    └── onMessage()
            └── WebView onMessage prop
                    └── gaussian-splats.html
                            └── postMessageToRN()
                                    └── window.ReactNativeWebView.postMessage()
```

---

## 风险、边界与改进建议

### 当前风险

1. **未被使用的代码**
   - 当前 `LiveScreen/index.tsx` 直接在 `NativeLiveViewer` 中处理消息
   - 未使用此 Hook，存在代码冗余
   - **建议**: 统一使用此 Hook 或移除

2. **错误处理静默失败**
   ```typescript
   if (!webView) {
     return;  // 静默失败，调用方不知道发送失败
   }
   ```
   **建议**: 返回发送状态或抛出错误

3. **消息解析类型不安全**
   - 使用 `as BridgeMessage` 强制类型转换
   - **建议**: 使用 Zod 进行运行时类型验证

4. **内存泄漏风险**
   - `webViewRef` 可能持有已卸载 WebView 的引用
   - **建议**: 在 `reset()` 中清理引用

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| webViewRef = null | 静默返回 | send 操作无效果 |
| raw = null | 忽略 | onMessage 返回 |
| JSON 解析失败 | setError | 报告格式错误 |
| fps = NaN | 忽略 | 检查 Number.isFinite |

### 改进建议

1. **统一使用此 Hook**
   ```typescript
   // LiveScreen/index.tsx 重构建议
   const NativeLiveViewer = ({ frame, onReady, onFps, onError }) => {
     const webViewRef = useRef<WebView>(null);
     const { sendFrame, onMessage, isReady, fps, error } = useGaussianBridge(webViewRef);
     
     useEffect(() => {
       if (frame) sendFrame(frame);
     }, [frame, sendFrame]);
     
     // ...
   };
   ```

2. **添加运行时类型验证**
   ```typescript
   import { z } from 'zod';
   
   const BridgeMessageSchema = z.discriminatedUnion('type', [
     z.object({ type: z.literal('READY') }),
     z.object({ type: z.literal('FPS_TICK'), payload: z.object({ fps: z.number() }) }),
     z.object({ type: z.literal('ERROR'), payload: z.object({ message: z.string() }) }),
   ]);
   
   const parsed = BridgeMessageSchema.safeParse(raw);
   if (!parsed.success) {
     setError('Invalid message format');
     return;
   }
   ```

3. **添加发送队列**
   ```typescript
   const messageQueue = useRef<unknown[]>([]);
   
   const send = useCallback((message: unknown) => {
     if (!webViewRef.current) {
       messageQueue.current.push(message);  // 队列缓存
       return;
     }
     // 发送并清空队列
     webViewRef.current.injectJavaScript(toJsonScript(message));
     messageQueue.current.forEach(m => {
       webViewRef.current?.injectJavaScript(toJsonScript(m));
     });
     messageQueue.current = [];
   }, []);
   ```

4. **添加重连支持**
   ```typescript
   const { sendFrame, onMessage, isReady, reconnect } = useGaussianBridge(webViewRef, {
     onDisconnect: () => {
       // 自动重连逻辑
       setTimeout(reconnect, 1000);
     }
   });
   ```

5. **测试覆盖**
   ```typescript
   // 建议添加的测试
   describe('useGaussianBridge', () => {
     it('sends frame to webview', () => {
       const { result } = renderHook(() => useGaussianBridge(mockRef));
       act(() => result.current.sendFrame(mockFrame));
       expect(mockRef.current.injectJavaScript).toHaveBeenCalled();
     });
     
     it('handles READY message', () => {
       const { result } = renderHook(() => useGaussianBridge(mockRef));
       act(() => result.current.onMessage({ nativeEvent: { data: '{"type":"READY"}' } }));
       expect(result.current.isReady).toBe(true);
     });
   });
   ```

### 架构关系图

```
useGaussianBridge Hook
    ├── State
    │       ├── isReady: boolean
    │       ├── fps: number
    │       └── error: string | null
    ├── Functions
    │       ├── send(message)
    │       │       └── webViewRef.current.injectJavaScript()
    │       ├── sendFrame(frame)
    │       │       └── send({ type: 'FRAME_UPDATE', payload: frame })
    │       ├── onMessage(event)
    │       │       ├── parse JSON
    │       │       └── dispatch to state handlers
    │       └── reset()
    │               └── clear all state
    └── Dependencies
            ├── webViewRef: RefObject<WebView>
            ├── toJsonScript(): string
            └── SensingFrame type
```

### 与当前实现的对比

| 特性 | useGaussianBridge | NativeLiveViewer 当前实现 |
|------|-------------------|---------------------------|
| 类型安全 | ✅ 完整类型 | ⚠️ 内联解析 |
| 状态管理 | ✅ Hook 封装 | ⚠️ 父组件传递回调 |
| 代码复用 | ✅ 可复用 | ❌ 内联实现 |
| FPS 跟踪 | ✅ 内部状态 | ⚠️ 通过回调传递 |
| 错误处理 | ✅ 统一处理 | ⚠️ 分散处理 |
| 实际使用 | ❌ 未使用 | ✅ 正在使用 |

**结论**: 建议重构 `NativeLiveViewer` 使用此 Hook，以获得更好的代码组织和可测试性。
