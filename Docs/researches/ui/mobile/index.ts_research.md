# index.ts 研究文档

## 场景与职责

`index.ts` 是 React Native/Expo 应用的入口文件，负责注册根组件并启动应用。它是应用生命周期的起点，由 Metro bundler 和 React Native 运行时加载。

## 功能点目的

1. **根组件注册**：将 `App` 组件注册为应用入口
2. **Expo 集成**：使用 Expo 的注册机制确保与 Expo SDK 兼容
3. **启动引导**：初始化 React Native 运行时环境

## 具体技术实现

### 核心代码
```typescript
import { registerRootComponent } from 'expo';
import App from './App';

registerRootComponent(App);
```

### 详细流程

1. **导入 Expo 注册函数**
   ```typescript
   import { registerRootComponent } from 'expo';
   ```
   - 替代 React Native 的 `AppRegistry.registerComponent`
   - 添加 Expo 特定的初始化逻辑
   - 处理 Expo SDK 的引导流程

2. **导入根组件**
   ```typescript
   import App from './App';
   ```
   - 导入 `./App.tsx` 的默认导出
   - 根组件包含整个应用组件树

3. **注册根组件**
   ```typescript
   registerRootComponent(App);
   ```
   - 向 React Native 注册应用
   - 触发组件渲染流程
   - 在原生层创建根视图

### Expo registerRootComponent 内部行为
```javascript
// 伪代码展示内部逻辑
function registerRootComponent(Component) {
  // 1. 初始化 Expo 模块
  initializeExpoModules();
  
  // 2. 设置错误处理
  setupErrorHandling();
  
  // 3. 注册到 AppRegistry
  AppRegistry.registerComponent('main', () => Component);
  
  // 4. Web 平台特殊处理
  if (Platform.OS === 'web') {
    AppRegistry.runApplication('main', { rootTag: document.getElementById('root') });
  }
}
```

## 关键代码路径与文件引用

### 直接依赖
| 路径 | 用途 |
|------|------|
| `expo` | 提供 `registerRootComponent` |
| `./App` | 根组件定义 (`App.tsx`) |

### 被引用方
| 平台 | 引用方式 |
|------|----------|
| iOS | `AppDelegate.mm` 加载 `index.ts` |
| Android | `MainApplication.kt` 加载 `index.ts` |
| Web | `webpack`/`metro` 入口配置 |

### 构建流程
```
index.ts
├── 被 Metro bundler 打包
├── 生成 bundle 文件
├── 嵌入原生应用
└── 启动时执行
```

## 依赖与外部交互

### Expo 生态系统
| 组件 | 交互 |
|------|------|
| Expo SDK | 初始化原生模块 |
| Expo Modules Core | 注册原生视图管理器 |
| Metro bundler | 解析和打包入口 |

### React Native 运行时
| 组件 | 交互 |
|------|------|
| AppRegistry | 最终注册目标 |
| React Native Bridge | 通信层初始化 |
| Hermes/JSC | JS 引擎执行代码 |

## 风险、边界与改进建议

### 风险
1. **循环依赖**：如果 `App.tsx` 或其依赖意外导入 `index.ts` 会导致循环
2. **过早初始化**：任何顶层代码会在应用启动时立即执行
3. **平台差异**：不同平台的注册行为可能有细微差异

### 边界
1. **单入口**：每个应用只能有一个入口文件
2. **同步执行**：必须是同步代码，不支持异步初始化
3. **无热重载**：此文件修改需要完全重启应用

### 改进建议

1. **添加错误边界包装**：
```typescript
import { registerRootComponent } from 'expo';
import App from './App';
import { ErrorBoundary } from './src/components/ErrorBoundary';

const Root = () => (
  <ErrorBoundary>
    <App />
  </ErrorBoundary>
);

registerRootComponent(Root);
```

2. **添加启动性能监控**：
```typescript
import { registerRootComponent } from 'expo';
import App from './App';

// 记录启动时间
const bootstrapStart = Date.now();

const Bootstrap = () => {
  useEffect(() => {
    const bootstrapTime = Date.now() - bootstrapStart;
    console.log(`App bootstrap time: ${bootstrapTime}ms`);
    // 可发送到分析服务
  }, []);
  
  return <App />;
};

registerRootComponent(Bootstrap);
```

3. **添加初始化检查**：
```typescript
import { registerRootComponent } from 'expo';
import App from './App';

// 检查必需的环境变量
if (!process.env.EXPO_PUBLIC_API_URL) {
  console.warn('EXPO_PUBLIC_API_URL is not set');
}

registerRootComponent(App);
```

4. **支持 Storybook（开发模式）**：
```typescript
import { registerRootComponent } from 'expo';
import App from './App';

let RootComponent = App;

if (__DEV__ && process.env.STORYBOOK_ENABLED === 'true') {
  RootComponent = require('./.storybook/Storybook').default;
}

registerRootComponent(RootComponent);
```

5. **添加严格模式（开发）**：
```typescript
import { registerRootComponent } from 'expo';
import { StrictMode } from 'react';
import App from './App';

const StrictApp = () => (
  <StrictMode>
    <App />
  </StrictMode>
);

registerRootComponent(__DEV__ ? StrictApp : App);
```

6. **代码简洁性保持**：
   - 当前实现已是最简形式
   - 避免在此文件添加业务逻辑
   - 复杂的初始化应移至 `App.tsx` 或专用引导模块
