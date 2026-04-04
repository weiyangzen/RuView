# useWebViewBridge.ts 深度研究文档

## 场景与职责

`useWebViewBridge.ts` 是一个空的占位文件，目前未实现任何功能。根据文件名和项目上下文，该 Hook 的设计意图是提供 React Native WebView 与原生应用之间的双向通信桥接能力。

### 预期职责（基于命名推断）
1. **消息通道管理**：建立 WebView 与 React Native 之间的消息通道
2. **双向通信**：支持从 RN 向 WebView 发送消息，以及从 WebView 接收消息
3. **类型安全**：提供类型化的消息接口，确保通信数据的正确性
4. **生命周期管理**：处理 WebView 加载、错误、导航等事件

## 功能点目的（设计规划）

### 1. 注入 JavaScript
- **目的**：向 WebView 注入全局对象或函数，使网页能够调用原生能力
- **预期实现**：使用 `injectedJavaScript` 属性或 `injectJavaScript` 方法

### 2. 消息监听
- **目的**：监听来自 WebView 的 `window.ReactNativeWebView.postMessage` 调用
- **预期实现**：通过 `onMessage` 回调处理消息

### 3. 命令发送
- **目的**：从 React Native 向 WebView 发送命令或数据
- **预期实现**：使用 `injectJavaScript` 执行 JavaScript 代码

### 4. 加载状态管理
- **目的**：跟踪 WebView 的加载状态，提供加载指示器
- **预期实现**：监听 `onLoadStart`、`onLoadEnd`、`onError` 事件

## 具体技术实现（参考实现建议）

### 预期的数据结构

```typescript
// 建议的消息接口设计
interface WebViewMessage {
  type: string;
  payload?: unknown;
  id?: string;  // 用于请求-响应匹配
}

// 建议的 Hook 返回类型
interface UseWebViewBridgeResult {
  // 发送消息到 WebView
  postMessage: (message: WebViewMessage) => void;
  
  // 注册消息处理器
  on: (type: string, handler: (payload: unknown) => void) => () => void;
  
  // WebView 加载状态
  loading: boolean;
  error: Error | null;
  
  // WebView ref
  webViewRef: React.RefObject<WebView>;
  
  // 需要绑定到 WebView 的 props
  webViewProps: {
    ref: React.RefObject<WebView>;
    onMessage: (event: WebViewMessageEvent) => void;
    onLoadStart: () => void;
    onLoadEnd: () => void;
    onError: (event: WebViewErrorEvent) => void;
    injectedJavaScript: string;
  };
}
```

### 预期的实现模式

```typescript
// 参考实现结构
export function useWebViewBridge(): UseWebViewBridgeResult {
  const webViewRef = useRef<WebView>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);
  const handlers = useRef(new Map<string, Function[]>()).current;

  // 发送消息到 WebView
  const postMessage = useCallback((message: WebViewMessage) => {
    const script = `window.dispatchEvent(new MessageEvent('message', {
      data: ${JSON.stringify(message)}
    }));`;
    webViewRef.current?.injectJavaScript(script);
  }, []);

  // 注册处理器
  const on = useCallback((type: string, handler: Function) => {
    if (!handlers.has(type)) {
      handlers.set(type, []);
    }
    handlers.get(type)!.push(handler);
    
    // 返回取消注册函数
    return () => {
      const list = handlers.get(type);
      if (list) {
        const index = list.indexOf(handler);
        if (index > -1) list.splice(index, 1);
      }
    };
  }, []);

  // 处理来自 WebView 的消息
  const handleMessage = useCallback((event: WebViewMessageEvent) => {
    try {
      const message: WebViewMessage = JSON.parse(event.nativeEvent.data);
      const typeHandlers = handlers.get(message.type);
      typeHandlers?.forEach(h => h(message.payload));
    } catch (e) {
      console.error('Failed to parse WebView message:', e);
    }
  }, []);

  // 注入的 JavaScript
  const injectedJavaScript = `
    window.ReactNative = {
      postMessage: function(data) {
        window.ReactNativeWebView.postMessage(JSON.stringify(data));
      }
    };
    true;
  `;

  return {
    postMessage,
    on,
    loading,
    error,
    webViewRef,
    webViewProps: {
      ref: webViewRef,
      onMessage: handleMessage,
      onLoadStart: () => setLoading(true),
      onLoadEnd: () => setLoading(false),
      onError: (e) => setError(new Error(e.nativeEvent.description)),
      injectedJavaScript,
    },
  };
}
```

## 关键代码路径与文件引用

### 相关依赖（预期）
| 包名 | 用途 |
|------|------|
| `react-native-webview` | WebView 组件 |

### 可能的使用场景
| 场景 | 说明 |
|------|------|
| 嵌入可视化图表 | 使用 D3/Three.js 等库渲染复杂可视化 |
| 加载远程文档 | 显示帮助文档、用户手册等 |
| 混合开发 | 部分功能使用 Web 技术实现 |

## 依赖与外部交互

### 预期外部依赖

#### react-native-webview
```bash
npm install react-native-webview
```

#### 关键 API
- `WebView` 组件
- `injectJavaScript` 方法
- `onMessage` 回调
- `injectedJavaScript` 属性

## 风险、边界与改进建议

### 当前状态
- **文件为空**：该 Hook 尚未实现，任何依赖它的代码都会失败
- **无类型定义**：缺乏 TypeScript 接口定义

### 实现建议

#### 1. 基础实现优先级
```typescript
// 第一阶段：基础通信
- [ ] 实现 postMessage 发送
- [ ] 实现 onMessage 接收
- [ ] 添加类型定义

// 第二阶段：增强功能
- [ ] 添加请求-响应模式（支持 async/await）
- [ ] 添加消息队列（WebView 未加载时缓存消息）
- [ ] 添加超时处理

// 第三阶段：安全增强
- [ ] 添加消息签名验证
- [ ] 添加来源白名单
- [ ] 添加敏感操作确认
```

#### 2. 安全考虑
```typescript
// 建议：消息来源验证
const handleMessage = useCallback((event: WebViewMessageEvent) => {
  // 验证来源
  if (!event.nativeEvent.url.startsWith(TRUSTED_ORIGIN)) {
    console.warn('Untrusted message origin:', event.nativeEvent.url);
    return;
  }
  
  // 解析和处理消息
  // ...
}, []);
```

#### 3. 错误处理
```typescript
// 建议：完善的错误边界
interface WebViewBridgeError {
  type: 'PARSE_ERROR' | 'HANDLER_ERROR' | 'TIMEOUT';
  message: string;
  originalData?: string;
}

const [lastError, setLastError] = useState<WebViewBridgeError | null>(null);
```

#### 4. 性能优化
```typescript
// 建议：消息批处理
const messageQueue = useRef<WebViewMessage[]>([]);

const flushMessages = useCallback(() => {
  if (messageQueue.current.length === 0) return;
  
  const batch = messageQueue.current.splice(0, messageQueue.current.length);
  const script = `window.batchProcessMessages(${JSON.stringify(batch)});`;
  webViewRef.current?.injectJavaScript(script);
}, []);

// 使用 requestAnimationFrame 或 setTimeout 批量发送
useEffect(() => {
  const id = setInterval(flushMessages, 16); // ~60fps
  return () => clearInterval(id);
}, []);
```

### 总结

`useWebViewBridge.ts` 目前是一个空文件，需要实现以支持 React Native WebView 的双向通信。建议按照上述参考实现进行开发，并注意安全验证、错误处理和性能优化等方面。
