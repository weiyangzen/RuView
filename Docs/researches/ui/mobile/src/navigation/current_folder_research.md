# ui/mobile/src/navigation 深度研究文档

> 研究范围：ui/mobile/src/navigation 目录及其上下文依赖
> 研究执行器：kimi (k2p5)
> 研究日期：2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ui/mobile/src/navigation` 是 WiFi-DensePose Mobile 应用的**核心导航模块**，负责管理整个应用的屏幕路由结构和页面切换逻辑。该模块基于 React Navigation v7 构建，采用 Bottom Tab Navigator 作为主导航模式。

### 1.2 应用场景

该导航模块服务于以下业务场景：

| 场景 | 描述 |
|------|------|
| **实时监控** | Live 标签页展示 3D Gaussian Splat 渲染的实时人体姿态 |
| **生命体征** | Vitals 标签页显示呼吸频率、心率等生理指标 |
| **区域热力图** | Zones 标签页展示空间占用热力图和人员定位 |
| **灾难救援** | MAT (Mass Accident Triage) 标签页用于灾难现场幸存者检测和分类 |
| **系统设置** | Settings 标签页配置服务器地址、RSSI 扫描等参数 |

### 1.3 核心职责

1. **路由管理**：定义应用的路由结构（RootStack → MainTabs → Screens）
2. **懒加载优化**：通过 `React.lazy()` 实现屏幕级代码分割
3. **错误降级**：为未实现或加载失败的屏幕提供占位符 UI
4. **状态集成**：与 Zustand store 集成（MAT 标签页显示未读告警数量）
5. **主题适配**：支持深色主题和自定义配色方案

---

## 2. 功能点目的

### 2.1 导航结构

```
RootNavigator (RootStackParamList)
└── MainTabs (MainTabsParamList) - BottomTabNavigator
    ├── Live (实时监控)
    ├── Vitals (生命体征)
    ├── Zones (区域热力图)
    ├── MAT (灾难救援)
    └── Settings (设置)
```

### 2.2 各功能点详细说明

#### 2.2.1 RootNavigator

- **文件**：`RootNavigator.tsx`
- **目的**：作为应用的根导航器，目前直接渲染 MainTabs
- **设计考量**：为未来可能的全屏模态框（如登录、引导页）预留扩展点

#### 2.2.2 MainTabs

- **文件**：`MainTabs.tsx`
- **目的**：实现底部标签栏导航，包含 5 个核心功能页
- **关键功能**：
  - 图标映射：使用 Ionicons 根据路由名称映射图标
  - 徽章提示：MAT 标签显示未读告警数量（`matAlertCount`）
  - 样式定制：深色主题、自定义字体（Courier New）、发光边框效果

#### 2.2.3 懒加载机制

- **实现方式**：`wrapLazy()` 高阶函数包装 `React.lazy()`
- **目的**：
  - 减少初始包体积
  - 实现屏幕级代码分割
  - 提供加载状态和错误降级

#### 2.2.4 类型定义

- **文件**：`types.ts`
- **目的**：定义导航参数列表类型，确保类型安全
- **内容**：
  - `RootStackParamList`：根栈参数
  - `MainTabsParamList`：底部标签栏参数（各屏幕均无参数）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 应用启动流程

```
index.ts → registerRootComponent(App)
    ↓
App.tsx
    ├── 初始化 API/WS/RSSI 服务
    ├── ThemeProvider 包裹
    ├── NavigationContainer 包裹
    └── RootNavigator → MainTabs
```

#### 3.1.2 屏幕懒加载流程

```
MainTabs 渲染
    ↓
Tab.Screen 匹配路由
    ↓
Suspended 组件包裹
    ↓
React.lazy 动态导入
    ├── 成功 → 渲染实际屏幕组件
    └── 失败 → 渲染占位符 Placeholder
```

#### 3.1.3 MAT 告警徽章更新流程

```
WebSocket 接收 FRAME_UPDATE
    ↓
matStore.upsertSurvivor / addAlert
    ↓
useMatStore 订阅触发
    ↓
MainTabs 重新渲染
    ↓
Tab.Screen options.tabBarBadge 更新
```

### 3.2 数据结构

#### 3.2.1 导航参数类型

```typescript
// types.ts
export type RootStackParamList = {
  MainTabs: undefined;  // 无参数
};

export type MainTabsParamList = {
  Live: undefined;
  Vitals: undefined;
  Zones: undefined;
  MAT: undefined;
  Settings: undefined;
};
```

#### 3.2.2 图标映射表

```typescript
const toIconName = (routeName: keyof MainTabsParamList) => {
  switch (routeName) {
    case 'Live': return 'wifi';
    case 'Vitals': return 'heart';
    case 'Zones': return 'grid';
    case 'MAT': return 'shield-checkmark';
    case 'Settings': return 'settings';
    default: return 'ellipse';
  }
};
```

#### 3.2.3 屏幕配置数组

```typescript
const screens: ReadonlyArray<{
  name: keyof MainTabsParamList;
  component: React.ComponentType;
}> = [
  { name: 'Live', component: LiveScreen },
  { name: 'Vitals', component: VitalsScreen },
  { name: 'Zones', component: ZonesScreen },
  { name: 'MAT', component: MATScreen },
  { name: 'Settings', component: SettingsScreen },
];
```

### 3.3 协议与接口

#### 3.3.1 React Navigation 集成

```typescript
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';

const Tab = createBottomTabNavigator<MainTabsParamList>();
```

#### 3.3.2 屏幕选项配置

```typescript
screenOptions={({ route }) => ({
  headerShown: false,                    // 隐藏头部
  tabBarActiveTintColor: colors.accent,  // 激活色
  tabBarInactiveTintColor: colors.textSecondary,
  tabBarStyle: {
    backgroundColor: '#0D1117',          // 深色背景
    borderTopColor: colors.border,
    borderTopWidth: 1,
  },
  tabBarIcon: ({ color, size }) => <Ionicons name={toIconName(route.name)} size={size} color={color} />,
  tabBarLabelStyle: {
    fontFamily: 'Courier New',
    textTransform: 'uppercase',
    fontSize: 10,
  },
})}
```

### 3.4 懒加载实现细节

#### 3.4.1 占位符工厂函数

```typescript
const createPlaceholder = (label: string) => {
  const Placeholder = () => (
    <ThemedView style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <ThemedText preset="bodyLg">{label} screen not implemented yet</ThemedText>
      <ThemedText preset="bodySm" color="textSecondary">Placeholder shell</ThemedText>
    </ThemedView>
  );
  
  const LazyPlaceholder = React.lazy(async () => ({ default: Placeholder }));
  
  const Wrapped = () => (
    <Suspense fallback={/* Loading UI */}>
      <LazyPlaceholder />
    </Suspense>
  );
  
  return Wrapped;
};
```

#### 3.4.2 懒加载包装器

```typescript
const wrapLazy = (
  loader: () => Promise<{ default: React.ComponentType }>,
  label: string,
) => {
  const fallback = createPlaceholder(label);
  return React.lazy(async () => {
    try {
      const module = await loader();
      if (module?.default) return module;
    } catch {
      // 加载失败时使用占位符
    }
    return { default: fallback } as { default: React.ComponentType };
  });
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 导航模块核心文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `navigation/RootNavigator.tsx` | 5 | 根导航器，直接渲染 MainTabs |
| `navigation/MainTabs.tsx` | 132 | 底部标签栏导航实现 |
| `navigation/types.ts` | 11 | 导航参数类型定义 |

### 4.2 依赖的屏幕组件

| 文件 | 行数 | 职责 |
|------|------|------|
| `screens/LiveScreen/index.tsx` | 142 | 实时 3D 渲染（Gaussian Splat） |
| `screens/VitalsScreen/index.tsx` | 206 | 生命体征仪表盘 |
| `screens/ZonesScreen/index.tsx` | 82 | 区域热力图展示 |
| `screens/MATScreen/index.tsx` | 136 | 灾难救援幸存者检测 |
| `screens/SettingsScreen/index.tsx` | 170 | 应用设置 |

### 4.3 依赖的 Store

| 文件 | 行数 | 职责 |
|------|------|------|
| `stores/matStore.ts` | 74 | MAT 状态管理（告警、幸存者） |
| `stores/poseStore.ts` | 71 | 姿态数据状态管理 |
| `stores/settingsStore.ts` | 47 | 应用设置持久化 |

### 4.4 依赖的 Hooks

| 文件 | 行数 | 职责 |
|------|------|------|
| `hooks/usePoseStream.ts` | 32 | WebSocket 数据流订阅 |
| `hooks/useTheme.ts` | 4 | 主题上下文访问 |

### 4.5 依赖的组件

| 文件 | 行数 | 职责 |
|------|------|------|
| `components/ThemedText.tsx` | 28 | 主题化文本组件 |
| `components/ThemedView.tsx` | 24 | 主题化视图组件 |
| `components/ConnectionBanner.tsx` | 70 | 连接状态横幅 |

### 4.6 入口文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `App.tsx` | 74 | 应用根组件，初始化服务 |
| `index.ts` | 4 | 应用入口，注册根组件 |

### 4.7 测试文件

| 文件 | 行数 | 覆盖范围 |
|------|------|----------|
| `__tests__/screens/LiveScreen.test.tsx` | 60 | Live 屏幕基础渲染测试 |
| `__tests__/screens/MATScreen.test.tsx` | 79 | MAT 屏幕渲染和连接状态测试 |
| `__tests__/screens/SettingsScreen.test.tsx` | 85 | 设置屏幕功能测试 |
| `__tests__/screens/VitalsScreen.test.tsx` | 75 | 生命体征屏幕测试 |
| `__tests__/screens/ZonesScreen.test.tsx` | 98 | 区域屏幕测试 |

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

```json
{
  "@react-navigation/native": "^7.1.31",
  "@react-navigation/bottom-tabs": "^7.15.3",
  "@expo/vector-icons": "^15.0.2",
  "react-native-screens": "~4.23.0",
  "react-native-safe-area-context": "~5.6.2",
  "react-native-gesture-handler": "~2.30.0",
  "zustand": "^5.0.11"
}
```

### 5.2 依赖关系图

```
navigation/
├── MainTabs.tsx
│   ├── @react-navigation/bottom-tabs (createBottomTabNavigator)
│   ├── @expo/vector-icons (Ionicons)
│   ├── ../components/ThemedText
│   ├── ../components/ThemedView
│   ├── ../theme/colors
│   ├── ../stores/matStore (告警徽章)
│   └── ./types (MainTabsParamList)
│
├── RootNavigator.tsx
│   └── ./MainTabs
│
└── types.ts
    └── 类型定义（无运行时依赖）
```

### 5.3 与 Store 的交互

#### 5.3.1 matStore 订阅

```typescript
// MainTabs.tsx
export const MainTabs = () => {
  const matAlertCount = useMatStore((state) => state.alerts.length);
  
  return (
    <Tab.Navigator>
      {screens.map(({ name, component }) => (
        <Tab.Screen
          key={name}
          name={name}
          options={{
            tabBarBadge: name === 'MAT' ? (matAlertCount > 0 ? matAlertCount : undefined) : undefined,
          }}
        />
      ))}
    </Tab.Navigator>
  );
};
```

### 5.4 与 WebSocket 服务的交互

导航模块本身不直接与 WebSocket 交互，但屏幕组件通过 `usePoseStream` hook 间接使用：

```typescript
// hooks/usePoseStream.ts
import { wsService } from '@/services/ws.service';

export function usePoseStream(): UsePoseStreamResult {
  useEffect(() => {
    const unsubscribe = wsService.subscribe((frame) => {
      usePoseStore.getState().handleFrame(frame);
    });
    wsService.connect(serverUrl);
    return () => { unsubscribe(); };
  }, [serverUrl]);
  
  return { connectionStatus, lastFrame, isSimulated };
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 类型安全边界

- **风险**：`Tab.Screen component` 属性使用内联函数组件
  ```typescript
  component={() => <Suspended component={component} />}
  ```
- **影响**：React Navigation 官方不推荐此模式，可能导致导航状态重置
- **建议**：使用 `children` 渲染或提取为独立组件

#### 6.1.2 懒加载错误处理

- **风险**：`wrapLazy` 的 catch 块为空，仅返回占位符
- **影响**：生产环境加载失败时无日志记录，难以排查
- **建议**：添加错误日志上报

#### 6.1.3 内存泄漏风险

- **风险**：`useMatStore` 订阅在组件卸载时自动清理，但 `isReadyRef` 等 ref 在 MAT 屏幕可能残留
- **建议**：验证所有 ref 在 unmount 时的清理

### 6.2 性能边界

#### 6.2.1 渲染优化

- **现状**：MainTabs 每次 `matAlertCount` 变化时重新渲染整个标签栏
- **建议**：使用 `React.memo` 优化 Tab.Screen 渲染

#### 6.2.2 懒加载策略

- **现状**：所有屏幕统一懒加载，包括轻量的 Settings 屏幕
- **建议**：对轻量屏幕考虑同步加载，减少 Suspense 开销

### 6.3 扩展性边界

#### 6.3.1 路由扩展

- **现状**：RootNavigator 仅支持 MainTabs，无嵌套路由
- **限制**：未来添加全屏模态（如图片预览、详情页）需要重构
- **建议**：预定义 Modal 路由结构

#### 6.3.2 深度链接

- **现状**：未配置深度链接（Deep Linking）
- **建议**：添加 `linking` 配置到 NavigationContainer

### 6.4 改进建议

| 优先级 | 建议 | 预期收益 |
|--------|------|----------|
| P0 | 修复 `Tab.Screen component` 内联函数问题 | 避免导航状态重置 |
| P1 | 添加懒加载错误日志 | 提升可观测性 |
| P1 | 实现深度链接支持 | 支持外部跳转 |
| P2 | 添加导航状态持久化 | 恢复用户浏览位置 |
| P2 | 优化 MAT 徽章更新频率 | 减少不必要渲染 |
| P3 | 添加页面切换动画定制 | 提升用户体验 |
| P3 | 实现嵌套路由（如 Settings 子页面） | 支持更复杂导航 |

### 6.5 测试覆盖建议

- **缺失**：导航模块本身无直接测试
- **建议**：添加 `MainTabs.test.tsx` 和 `RootNavigator.test.tsx`
- **测试场景**：
  - 标签切换行为
  - 徽章显示/隐藏
  - 懒加载加载状态
  - 主题切换响应

---

## 附录：文件引用索引

### 核心导航文件
- `ui/mobile/src/navigation/RootNavigator.tsx`
- `ui/mobile/src/navigation/MainTabs.tsx`
- `ui/mobile/src/navigation/types.ts`

### 相关类型定义
- `ui/mobile/src/types/navigation.ts`
- `ui/mobile/src/types/sensing.ts`
- `ui/mobile/src/types/mat.ts`

### 入口与配置
- `ui/mobile/App.tsx`
- `ui/mobile/index.ts`
- `ui/mobile/package.json`
- `ui/mobile/tsconfig.json`

### 测试文件
- `ui/mobile/src/__tests__/screens/LiveScreen.test.tsx`
- `ui/mobile/src/__tests__/screens/MATScreen.test.tsx`
- `ui/mobile/src/__tests__/screens/SettingsScreen.test.tsx`
- `ui/mobile/src/__tests__/screens/VitalsScreen.test.tsx`
- `ui/mobile/src/__tests__/screens/ZonesScreen.test.tsx`
