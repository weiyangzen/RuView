# useMatBridge.ts 深度研究文档

## 场景与职责

`useMatBridge.ts` 是 MAT 屏幕的核心自定义 Hook，负责管理 React Native 与 WebView 之间的双向通信桥接。该 Hook 抽象了消息队列、状态管理和通信协议，为 MATScreen 提供简洁的 WebView 交互接口。

### 核心职责
1. **消息队列管理**：在 WebView 未就绪时缓存待发送消息
2. **就绪状态跟踪**：监听 WebView 的 READY 消息，管理通信状态
3. **双向消息路由**：处理来自 WebView 的入站消息和发往 WebView 的出站消息
4. **类型安全通信**：提供类型化的消息发送和接收接口

---

## 功能点目的

### 1. 消息队列 (`queuedMessages`)
- **目的**：解决 WebView 初始化与消息发送的时序问题
- **机制**：WebView 未就绪时，消息存入队列；就绪后自动 flush

### 2. 就绪状态管理 (`ready`, `isReadyRef`)
- **目的**：跟踪 WebView 是否已完成初始化
- **双状态设计**：
  - `ready` (State)：触发 React 重渲染
  - `isReadyRef` (Ref)：在回调中同步读取最新值

### 3. 消息发送器 (`sendMessage`)
- **目的**：提供统一的消息发送接口
- **逻辑**：就绪直接发送，否则入队

### 4. 专用发送函数
- **`sendFrameUpdate`**：封装 FRAME_UPDATE 消息
- **`postEvent`**：高阶函数，创建特定类型的事件发送器

### 5. 消息处理器 (`onMessage`)
- **目的**：解析和处理来自 WebView 的消息
- **支持类型**：READY, SURVIVOR_DETECTED, ALERT_GENERATED

---

## 具体技术实现

### 关键数据结构

```typescript
// 出站消息类型
type MatBridgeMessageType = 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE';

// 入站消息类型
type MatIncomingType = 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED';

// 入站消息结构
interface MatIncomingMessage {
  type: MatIncomingType;
  payload?: unknown;
}

// 出站消息结构
interface MatOutgoingMessage {
  type: MatBridgeMessageType;
  payload?: unknown;
}

// Hook 配置选项
interface UseMatBridgeOptions {
  onSurvivorDetected?: (survivor: Survivor) => void;
  onAlertGenerated?: (alert: Alert) => void;
}

// Hook 返回值
interface UseMatBridgeResult {
  webViewRef: RefObject<WebView | null>;
  ready: boolean;
  onMessage: (event: WebViewMessageEvent) => void;
  sendMessage: (message: MatOutgoingMessage) => void;
  sendFrameUpdate: (frame: SensingFrame) => void;
  postEvent: (type: 'CREATE_EVENT' | 'ADD_ZONE') => (payload: unknown) => void;
}
```

### 核心算法

#### 消息队列 Flush
```typescript
const flush = useCallback(() => {
  if (!webViewRef.current || !isReadyRef.current) return;

  while (queuedMessages.current.length > 0) {
    const payload = queuedMessages.current.shift();
    if (payload) {
      webViewRef.current.postMessage(payload);
    }
  }
}, []);
```

#### 消息发送
```typescript
const sendMessage = useCallback((message: MatOutgoingMessage) => {
  const payload = JSON.stringify(message);
  if (isReadyRef.current && webViewRef.current) {
    webViewRef.current.postMessage(payload);
    return;
  }
  queuedMessages.current.push(payload);
}, []);
```

#### 消息接收处理
```typescript
const onMessage = useCallback((event: WebViewMessageEvent) => {
  const payload = safeParseJson(event.nativeEvent.data);
  if (!payload || typeof payload !== 'object') return;

  const message = payload as MatIncomingMessage;
  
  switch (message.type) {
    case 'READY':
      isReadyRef.current = true;
      setReady(true);
      flush();
      break;
    case 'SURVIVOR_DETECTED':
      onSurvivorDetected?.(message.payload as Survivor);
      break;
    case 'ALERT_GENERATED':
      onAlertGenerated?.(message.payload as Alert);
      break;
  }
}, [flush, onAlertGenerated, onSurvivorDetected]);
```

#### 安全 JSON 解析
```typescript
const safeParseJson = (value: string): unknown | null => {
  try {
    return JSON.parse(value);
  } catch {
    return null;
  }
};
```

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/MATScreen/useMatBridge.ts`

### 依赖文件
| 路径 | 用途 |
|------|------|
| `react` | useCallback, useRef, useState |
| `react-native-webview` | WebView, WebViewMessageEvent 类型 |
| `@/types/mat` | Alert, Survivor 类型 |
| `@/types/sensing` | SensingFrame 类型 |

### 调用方
- `MATScreen/index.tsx` - 主屏幕组件

### 通信协议详情

#### 入站消息（WebView → Native）
| 类型 |  payload | 说明 |
|------|----------|------|
| READY | - | WebView 初始化完成 |
| SURVIVOR_DETECTED | Survivor 对象 | 检测到新幸存者 |
| ALERT_GENERATED | Alert 对象 | 生成新警报 |

#### 出站消息（Native → WebView）
| 类型 | payload | 说明 |
|------|---------|------|
| CREATE_EVENT | `{ type, latitude, longitude, name }` | 创建灾难事件 |
| ADD_ZONE | `{ name, zone_type, ... }` | 添加扫描区域 |
| FRAME_UPDATE | SensingFrame 对象 | 发送感知数据帧 |

---

## 依赖与外部交互

### 运行时依赖
- **React**: Hooks API
- **react-native-webview**: WebView 类型和消息事件

### 与 WebView 的通信机制

```
React Native (useMatBridge)
  ↓ postMessage (JSON string)
WebView (mat-dashboard.html)
  ↓ window.addEventListener('message')
JavaScript (MatDashboard class)
  ↓ window.ReactNativeWebView.postMessage
React Native (onMessage callback)
```

### WebView 端消息处理

```javascript
// mat-dashboard.html 中的消息监听
window.addEventListener('message', (evt) => {
  let incoming = evt.data;
  try {
    if (typeof incoming === 'string') {
      incoming = JSON.parse(incoming);
    }
  } catch {
    incoming = null;
  }

  if (!incoming || typeof incoming !== 'object') return;

  switch (incoming.type) {
    case 'CREATE_EVENT':
      dashboard.createEvent(...);
      break;
    case 'ADD_ZONE':
      dashboard.addZoneFromPayload(...);
      break;
    case 'FRAME_UPDATE':
      dashboard.processFrame(...);
      break;
  }
});
```

---

## 风险、边界与改进建议

### 当前风险

1. **类型断言风险**
   - 问题：`message.payload as Survivor` 使用类型断言
   - 影响：运行时数据可能不符合类型定义
   - 建议：添加运行时验证（zod/io-ts）

2. **消息队列无上限**
   - 问题：`queuedMessages` 数组无大小限制
   - 影响：WebView 长期未就绪可能导致内存溢出
   - 建议：添加队列大小限制和淘汰策略

3. **无消息确认机制**
   - 问题：发送消息无 ACK 确认
   - 影响：消息丢失无法检测
   - 建议：添加消息 ID 和确认机制

4. **错误处理不足**
   - 问题：`safeParseJson` 静默失败
   - 影响：无效消息被忽略，无日志记录
   - 建议：添加日志和错误上报

5. **Ref 依赖陷阱**
   - 问题：`flush` 依赖 `webViewRef` 和 `isReadyRef`
   - 影响：Ref 变化不触发重渲染，可能使用过期值
   - 建议：审查依赖数组正确性

### 边界情况

1. **WebView 重新加载**：READY 消息会再次发送，需防重入
2. **快速切换页面**：未发送的消息可能丢失
3. **大数据消息**：SensingFrame 可能很大，序列化开销
4. **并发消息**：队列 flush 期间新消息入队

### 改进建议

1. **运行时类型验证**
   ```typescript
   import { z } from 'zod';
   
   const SurvivorSchema = z.object({
     id: z.string(),
     zone_id: z.string(),
     x: z.number(),
     y: z.number(),
     // ...
   });
   
   const result = SurvivorSchema.safeParse(payload);
   if (result.success) {
     onSurvivorDetected?.(result.data);
   }
   ```

2. **队列管理优化**
   ```typescript
   const MAX_QUEUE_SIZE = 100;
   
   const sendMessage = useCallback((message: MatOutgoingMessage) => {
     const payload = JSON.stringify(message);
     if (isReadyRef.current && webViewRef.current) {
       webViewRef.current.postMessage(payload);
       return;
     }
     if (queuedMessages.current.length >= MAX_QUEUE_SIZE) {
       queuedMessages.current.shift();  // 淘汰最旧消息
     }
     queuedMessages.current.push(payload);
   }, []);
   ```

3. **消息确认机制**
   ```typescript
   const pendingMessages = useRef<Map<string, () => void>>(new Map());
   
   const sendMessageWithAck = useCallback((message: MatOutgoingMessage & { id: string }, timeout = 5000) => {
     return new Promise((resolve, reject) => {
       pendingMessages.current.set(message.id, resolve);
       sendMessage(message);
       setTimeout(() => {
         pendingMessages.current.delete(message.id);
         reject(new Error('Message timeout'));
       }, timeout);
     });
   }, [sendMessage]);
   ```

4. **日志和监控**
   ```typescript
   const onMessage = useCallback((event: WebViewMessageEvent) => {
     console.log('[MatBridge] Received:', event.nativeEvent.data);
     // ...
   }, []);
   ```

5. **性能优化**
   - 帧数据节流：避免每帧都发送
   - 消息压缩：大数据量时使用
   - 批量发送：合并多个小消息

6. **API 改进**
   ```typescript
   // 更直观的 API
   const { createEvent, addZone, sendFrame } = useMatBridge({
     onSurvivorDetected,
     onAlertGenerated,
   });
   
   // 替代 postEvent('CREATE_EVENT')()
   createEvent({ type: 'earthquake', ... });
   ```

### 测试建议
- 单元测试：消息队列逻辑
- 集成测试：与 WebView 的完整通信流程
- 边界测试：队列满、WebView 未就绪、消息格式错误
- 性能测试：高频消息发送

### 相关文件
- `/home/sansha/Github/RuView/ui/mobile/src/assets/webview/mat-dashboard.html` - WebView 端实现
- `/home/sansha/Github/RuView/ui/mobile/src/screens/MATScreen/MatWebView.tsx` - WebView 容器
