# ErrorBoundary.tsx 深度研究

## 场景与职责

**ErrorBoundary** 是 WiFi-DensePose 移动应用中的错误边界组件，实现 React 的错误边界模式（Error Boundary Pattern）。该组件在以下关键场景中使用：

1. **LiveScreen** (`ui/mobile/src/screens/LiveScreen/index.tsx`): 包裹实时可视化渲染器，捕获WebView或3D渲染错误
2. **应用根级别**: 可作为全局错误边界防止整个应用崩溃

错误边界是 React 16+ 引入的关键特性，用于捕获子组件树中的 JavaScript 错误，防止错误传播导致整个应用崩溃，同时提供优雅的错误恢复界面。

## 功能点目的

### 1. 错误捕获与隔离
- 捕获子组件渲染过程中的任何 JavaScript 错误
- 阻止错误向上传播，保护应用其他部分正常运行
- 记录错误信息到控制台供调试使用

### 2. 优雅降级UI
当错误发生时，显示用户友好的错误界面：
- 清晰的错误标题："Something went wrong"
- 显示具体的错误消息（如果可用）
- 提供"Retry"按钮允许用户尝试恢复

### 3. 状态恢复机制
- 用户点击 Retry 按钮后，重置错误状态
- 重新渲染子组件，尝试恢复正常功能
- 如果错误是瞬态的，恢复通常能成功

## 具体技术实现

### 关键数据结构与类型

```typescript
// 组件属性接口
type ErrorBoundaryProps = {
  children: ReactNode;  // 被保护的子组件树
};

// 组件状态接口
type ErrorBoundaryState = {
  hasError: boolean;    // 是否发生错误
  error?: Error;        // 错误对象（可选）
};
```

### 类组件实现

ErrorBoundary 必须使用类组件实现，因为以下关键生命周期方法仅在类组件中可用：

```typescript
export class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = { hasError: false };
  }

  // 静态方法：从错误派生状态
  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  // 生命周期：捕获错误信息
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('ErrorBoundary caught an error', error, errorInfo);
    // 这里可以集成错误上报服务（如Sentry）
  }

  // 错误恢复处理
  handleRetry = () => {
    this.setState({ hasError: false, error: undefined };
  };

  render() {
    if (this.state.hasError) {
      return (
        <ThemedView style={styles.container}>
          <ThemedText preset="displayMd">Something went wrong</ThemedText>
          <ThemedText preset="bodySm" style={styles.message}>
            {this.state.error?.message ?? 'An unexpected error occurred.'}
          </ThemedText>
          <View style={styles.buttonWrap}>
            <Button title="Retry" onPress={this.handleRetry} />
          </View>
        </ThemedView>
      );
    }

    return this.props.children;
  }
}
```

### 关键生命周期方法

| 方法 | 触发时机 | 用途 |
|-----|---------|-----|
| `getDerivedStateFromError` | 后代组件抛出错误后 | 更新状态以触发降级UI渲染 |
| `componentDidCatch` | 后代组件抛出错误后 | 记录错误详情，可集成错误上报 |

### 样式系统

```typescript
const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
    gap: 12,
  },
  message: {
    textAlign: 'center',
  },
  buttonWrap: {
    marginTop: 8,
  },
});
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/ErrorBoundary.tsx`

### 依赖文件
```typescript
import { Component, ErrorInfo, ReactNode } from 'react';
import { Button, StyleSheet, View } from 'react-native';
import { ThemedText } from './ThemedText';
import { ThemedView } from './ThemedView';
```

### 调用方文件
| 文件路径 | 保护范围 | 使用原因 |
|---------|---------|---------|
| `ui/mobile/src/screens/LiveScreen/index.tsx` | GaussianSplatWebView 渲染器 | WebView加载失败、3D渲染错误 |

### 使用示例
```typescript
<ErrorBoundary>
  <View style={styles.container}>
    {isWeb ? (
      <WebLiveViewer ... />
    ) : (
      <NativeLiveViewer ... />
    )}
    <LiveHUD ... />
    {!ready && <LoadingSpinner />}
  </View>
</ErrorBoundary>
```

## 依赖与外部交互

### React 核心依赖
- `Component`: 类组件基类
- `ErrorInfo`: 错误信息类型，包含 componentStack
- `ReactNode`: 子元素类型

### React Native 依赖
- `Button`: 原生按钮组件
- `StyleSheet`: 样式创建
- `View`: 布局容器

### 内部组件依赖
- **ThemedText**: 主题化文本显示
- **ThemedView**: 主题化容器

### 错误信息来源
错误边界捕获的错误可能来自：
1. **WebView 渲染错误**: 3D Gaussian Splat 渲染失败
2. **网络错误**: WebSocket 连接异常未处理
3. **数据处理错误**: 帧数据解析异常
4. **React 渲染错误**: 组件生命周期中的异常

## 风险、边界与改进建议

### 当前风险

1. **错误边界范围有限**
   - 只能捕获子组件渲染错误
   - 无法捕获：
     - 事件处理程序中的错误
     - 异步代码（setTimeout, Promise）中的错误
     - 服务端渲染错误
     - 错误边界自身抛出的错误

2. **恢复机制简单**
   - 仅重置状态重新渲染
   - 如果错误是持久性的（如配置错误），会陷入"错误-重试-错误"循环
   - 没有最大重试次数限制

3. **错误上报缺失**
   - 目前仅打印到控制台
   - 生产环境错误难以追踪
   - 没有集成错误监控服务

4. **UI 体验待改进**
   - 错误界面过于简单
   - 没有错误详情展开功能
   - 没有联系支持或上报错误的入口

### 边界情况

1. **嵌套错误边界**
   - 如果子树中也有错误边界，最近的错误边界会捕获错误
   - 当前实现未考虑嵌套场景

2. **错误边界自身错误**
   - 如果 `getDerivedStateFromError` 或 `componentDidCatch` 中抛出错误
   - 错误会传播到上层，可能导致应用崩溃

3. **内存泄漏风险**
   - 错误状态持有 Error 对象引用
   - 如果 Error 对象包含大量数据，可能占用内存

### 改进建议

1. **增强恢复机制**
```typescript
interface ErrorBoundaryState {
  hasError: boolean;
  error?: Error;
  retryCount: number;  // 添加重试计数
}

const MAX_RETRY_COUNT = 3;

handleRetry = () => {
  if (this.state.retryCount >= MAX_RETRY_COUNT) {
    // 显示"请联系支持"界面
    return;
  }
  this.setState(prev => ({
    hasError: false,
    error: undefined,
    retryCount: prev.retryCount + 1
  }));
};
```

2. **集成错误上报**
```typescript
componentDidCatch(error: Error, errorInfo: ErrorInfo) {
  // 控制台记录
  console.error('ErrorBoundary caught an error', error, errorInfo);
  
  // 建议：集成错误监控服务
  // Sentry.captureException(error, { extra: errorInfo });
  // FirebaseCrashlytics.recordError(error);
}
```

3. **改进错误UI**
```typescript
// 添加错误详情展开功能
// 添加"复制错误信息"按钮
// 添加"联系支持"链接
// 添加更友好的插图和说明
```

4. **支持异步错误捕获**
```typescript
// 提供高阶组件包装异步函数
export const withAsyncErrorHandler = (WrappedComponent) => {
  return class extends Component {
    // 包装异步操作，捕获Promise错误
  };
};
```

5. **添加错误分类**
```typescript
type ErrorCategory = 'render' | 'network' | 'webgl' | 'unknown';

const categorizeError = (error: Error): ErrorCategory => {
  if (error.message.includes('WebGL')) return 'webgl';
  if (error.message.includes('network')) return 'network';
  return 'unknown';
};
```

6. **无障碍支持**
```typescript
// 添加无障碍属性
<ThemedView 
  style={styles.container}
  accessibilityRole="alert"
  accessibilityLabel="应用发生错误"
>
```
