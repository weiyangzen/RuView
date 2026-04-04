# RootNavigator.tsx 研究文档

## 1. 场景与职责

### 1.1 定位
`RootNavigator.tsx` 是 WiFi-DensePose Mobile 应用的**根导航组件**，位于 React Navigation 导航层次结构的最顶层。它作为应用的入口导航器，负责渲染整个应用的顶级导航结构。

### 1.2 核心职责
- **导航层次根节点**：作为 `NavigationContainer` 的直接子组件，承载整个应用的导航状态
- **主标签导航委托**：将实际导航逻辑委托给 `MainTabs` 组件，实现底部标签栏导航
- **架构简化**：当前实现采用扁平化导航结构，仅包含单层底部标签导航，无嵌套导航栈

### 1.3 应用场景
| 场景 | 说明 |
|------|------|
| 应用启动 | App.tsx 中作为 NavigationContainer 的子组件渲染 |
| 导航状态管理 | 通过 React Navigation 管理屏幕切换状态 |
| 主题集成 | 继承 NavigationContainer 的 DarkTheme 主题配置 |

---

## 2. 功能点目的

### 2.1 导航结构功能

```
┌─────────────────────────────────────────────────────────┐
│                    NavigationContainer                   │
│  (位于 App.tsx，配置 DarkTheme 主题)                      │
└─────────────────────────┬───────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────┐
│                   RootNavigator                          │
│         (本文件：根导航组件，纯委托模式)                   │
└─────────────────────────┬───────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────┐
│                     MainTabs                             │
│      (底部标签导航器，包含 5 个屏幕标签)                    │
├─────────┬─────────┬─────────┬─────────┬─────────────────┤
│  Live   │ Vitals  │  Zones  │   MAT   │    Settings     │
│  (实时)  │ (生命体征)│ (区域)  │(搜救追踪)│    (设置)        │
└─────────┴─────────┴─────────┴─────────┴─────────────────┘
```

### 2.2 各功能模块目的

| 模块 | 功能目的 |
|------|----------|
| **Live** | 实时 3D 高斯渲染视图，展示 WiFi CSI 信号实时可视化 |
| **Vitals** | 生命体征监测面板，显示呼吸率、心率、RSSI 历史等 |
| **Zones** | 区域热力图，展示人员位置检测和占用网格 |
| **MAT** | 搜救任务追踪系统 (Mutual Aid Triage)，管理幸存者、警报、扫描区域 |
| **Settings** | 应用配置：服务器地址、RSSI 扫描开关、主题设置 |

---

## 3. 具体技术实现

### 3.1 代码实现

```typescript
// ui/mobile/src/navigation/RootNavigator.tsx
import { MainTabs } from './MainTabs';

export const RootNavigator = () => {
  return <MainTabs />;
};
```

**实现特点**：
- **极简设计**：仅 5 行代码，纯委托模式
- **无状态组件**：函数式组件，无内部状态管理
- **单一职责**：仅负责渲染 MainTabs，不做任何业务逻辑处理

### 3.2 类型定义

```typescript
// ui/mobile/src/navigation/types.ts
export type RootStackParamList = {
  MainTabs: undefined;  // 根栈仅包含 MainTabs 一个路由
};

export type MainTabsParamList = {
  Live: undefined;      // 实时视图
  Vitals: undefined;    // 生命体征
  Zones: undefined;     // 区域监测
  MAT: undefined;       // 搜救追踪
  Settings: undefined;  // 设置
};
```

### 3.3 MainTabs 实现细节

```typescript
// 底部标签导航器创建
const Tab = createBottomTabNavigator<MainTabsParamList>();

// 懒加载包装器 - 实现代码分割
const wrapLazy = (loader: () => Promise<{ default: React.ComponentType }>, label: string) => {
  const fallback = createPlaceholder(label);
  return React.lazy(async () => {
    try {
      const module = await loader();
      if (module?.default) return module;
    } catch {
      // 加载失败时返回占位组件
    }
    return { default: fallback };
  });
};

// 5 个屏幕的懒加载定义
const LiveScreen = wrapLazy(() => import('../screens/LiveScreen'), 'Live');
const VitalsScreen = wrapLazy(() => import('../screens/VitalsScreen'), 'Vitals');
const ZonesScreen = wrapLazy(() => import('../screens/ZonesScreen'), 'Zones');
const MATScreen = wrapLazy(() => import('../screens/MATScreen'), 'MAT');
const SettingsScreen = wrapLazy(() => import('../screens/SettingsScreen'), 'Settings');
```

### 3.4 导航配置

```typescript
// 标签栏图标映射
const toIconName = (routeName: keyof MainTabsParamList) => {
  switch (routeName) {
    case 'Live':     return 'wifi';           // Ionicons: wifi
    case 'Vitals':   return 'heart';          // Ionicons: heart
    case 'Zones':    return 'grid';           // Ionicons: grid
    case 'MAT':      return 'shield-checkmark'; // Ionicons: shield-checkmark
    case 'Settings': return 'settings';       // Ionicons: settings
    default:         return 'ellipse';
  }
};

// 导航器配置
<Tab.Navigator
  screenOptions={{
    headerShown: false,                    // 隐藏头部导航栏
    tabBarActiveTintColor: colors.accent,   // 激活标签颜色: #32B8C6
    tabBarInactiveTintColor: colors.textSecondary,
    tabBarStyle: {
      backgroundColor: '#0D1117',          // 深色背景
      borderTopColor: colors.border,
      borderTopWidth: 1,
    },
    tabBarLabelStyle: {
      fontFamily: 'Courier New',
      textTransform: 'uppercase',
      fontSize: 10,
    },
  }}
>
```

### 3.5 MAT 警报徽章

```typescript
// MAT 标签显示未读警报数量
<Tab.Screen
  name="MAT"
  options={{
    tabBarBadge: matAlertCount > 0 ? matAlertCount : undefined,
  }}
/>
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
App.tsx
  └── NavigationContainer (theme={navigationTheme})
        └── RootNavigator
              └── MainTabs
                    ├── LiveScreen (懒加载)
                    │     └── LiveScreen/index.tsx
                    ├── VitalsScreen (懒加载)
                    │     └── VitalsScreen/index.tsx
                    ├── ZonesScreen (懒加载)
                    │     └── ZonesScreen/index.tsx
                    ├── MATScreen (懒加载)
                    │     └── MATScreen/index.tsx
                    └── SettingsScreen (懒加载)
                          └── SettingsScreen/index.tsx
```

### 4.2 关键文件引用

| 文件路径 | 用途 |
|----------|------|
| `ui/mobile/App.tsx` | 应用入口，包含 NavigationContainer 和 RootNavigator 引用 |
| `ui/mobile/src/navigation/MainTabs.tsx` | 实际导航实现，底部标签栏 |
| `ui/mobile/src/navigation/types.ts` | 导航类型定义 (RootStackParamList, MainTabsParamList) |
| `ui/mobile/src/types/navigation.ts` | 扩展导航类型定义 |

### 4.3 依赖模块

| 模块 | 路径 | 用途 |
|------|------|------|
| @react-navigation/bottom-tabs | package.json | 底部标签导航器 |
| @react-navigation/native | package.json | 导航核心库 |
| @expo/vector-icons | package.json | Ionicons 图标 |
| zustand | package.json | 状态管理 (matStore) |

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```typescript
// RootNavigator.tsx 依赖
import { MainTabs } from './MainTabs';  // 唯一依赖

// MainTabs.tsx 依赖
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { Ionicons } from '@expo/vector-icons';
import { ThemedText } from '../components/ThemedText';
import { ThemedView } from '../components/ThemedView';
import { colors } from '../theme/colors';
import { useMatStore } from '../stores/matStore';
import { MainTabsParamList } from './types';
```

### 5.2 状态管理交互

```typescript
// MAT 警报计数 - 来自 matStore
const matAlertCount = useMatStore((state) => state.alerts.length);

// matStore 结构 (zustand)
interface MatState {
  events: DisasterEvent[];
  zones: ScanZone[];
  survivors: Survivor[];
  alerts: Alert[];          // 用于标签徽章
  selectedEventId: string | null;
  // ... actions
}
```

### 5.3 主题系统集成

```typescript
// App.tsx 中配置导航主题
const navigationTheme = {
  ...DarkTheme,
  colors: {
    ...DarkTheme.colors,
    background: '#0A0E1A',    // 深色背景
    card: '#0D1117',          // 卡片背景
    text: '#E2E8F0',          // 主文本
    border: '#1E293B',        // 边框
    primary: '#32B8C6',       // 强调色 (青色)
  },
};
```

### 5.4 与后端服务交互

导航本身不直接与服务交互，但各屏幕通过以下服务通信：

| 服务 | 路径 | 功能 |
|------|------|------|
| ws.service.ts | `src/services/ws.service.ts` | WebSocket 连接，接收感知数据帧 |
| api.service.ts | `src/services/api.service.ts` | HTTP API 调用 |
| rssi.service.ts | `src/services/rssi.service.ts` | RSSI 扫描服务 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **导航结构单一** | 低 | 当前仅支持单层标签导航，无法处理深层链接或嵌套导航场景 |
| **懒加载异常处理** | 中 | wrapLazy 中的 catch 块静默失败，可能导致加载失败时无用户反馈 |
| **类型重复定义** | 低 | `types.ts` 和 `types/navigation.ts` 存在重复的类型定义 |
| **无导航状态持久化** | 低 | 应用重启后导航状态丢失，无法恢复上次浏览的屏幕 |

### 6.2 边界情况

| 边界情况 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| 屏幕加载失败 | 显示占位组件 "X screen not implemented yet" | 用户可能误以为功能未开发 |
| 快速切换标签 | Suspense fallback 显示加载指示器 | 频繁切换可能导致闪烁 |
| MAT 警报数 > 99 | 徽章显示完整数字 | 可能溢出标签栏空间 |
| 低内存环境 | 懒加载模块可能被卸载 | 重新加载时可能卡顿 |

### 6.3 改进建议

#### 6.3.1 短期改进

```typescript
// 建议 1: 添加错误边界和重试机制
const wrapLazyWithRetry = (loader: () => Promise<any>, label: string, retries = 3) => {
  return React.lazy(async () => {
    for (let i = 0; i < retries; i++) {
      try {
        const module = await loader();
        if (module?.default) return module;
      } catch (err) {
        if (i === retries - 1) {
          console.error(`Failed to load ${label} after ${retries} attempts`, err);
        }
        await new Promise(r => setTimeout(r, 1000 * (i + 1)));
      }
    }
    return { default: createPlaceholder(label) };
  });
};

// 建议 2: 徽章数字上限处理
const getBadgeCount = (count: number): number | undefined => {
  if (count <= 0) return undefined;
  return count > 99 ? 99 : count;  // 显示 "99+" 逻辑需在组件层处理
};
```

#### 6.3.2 中期改进

1. **导航状态持久化**
   - 集成 `@react-navigation/native` 的 `NavigationContainer` 的 `onStateChange` 和 `initialState`
   - 使用 AsyncStorage 保存/恢复导航状态

2. **深层链接支持**
   - 配置 Linking 配置，支持从外部 URL 打开特定屏幕
   - 例如：`wifi-densepose://mat/alerts/123`

3. **类型定义统一**
   - 合并 `navigation/types.ts` 和 `types/navigation.ts`
   - 建立单一类型源

#### 6.3.3 长期架构演进

```typescript
// 建议：支持嵌套导航栈
export type RootStackParamList = {
  MainTabs: undefined;
  // 未来扩展
  DetailStack: { screen: string; params?: object };
  ModalStack: { screen: string; params?: object };
};

// RootNavigator 演进为栈导航器
export const RootNavigator = () => {
  return (
    <Stack.Navigator screenOptions={{ headerShown: false }}>
      <Stack.Screen name="MainTabs" component={MainTabs} />
      <Stack.Screen 
        name="DetailStack" 
        component={DetailNavigator}
        options={{ presentation: 'modal' }}
      />
    </Stack.Navigator>
  );
};
```

### 6.4 测试覆盖建议

当前测试位于 `ui/mobile/src/__tests__/screens/`，建议增加：

| 测试类型 | 目标 | 优先级 |
|----------|------|--------|
| 导航集成测试 | 验证标签切换、懒加载、徽章更新 | 高 |
| 错误边界测试 | 模拟模块加载失败场景 | 中 |
| 性能测试 | 测量懒加载对首屏时间的影响 | 中 |
| 可访问性测试 | 验证标签导航的屏幕阅读器支持 | 低 |

---

## 7. 附录

### 7.1 技术栈版本

| 依赖 | 版本 | 用途 |
|------|------|------|
| react | 19.2.0 | 核心框架 |
| react-native | 0.83.2 | 移动端运行时 |
| expo | ~55.0.4 | 开发框架 |
| @react-navigation/native | ^7.1.31 | 导航核心 |
| @react-navigation/bottom-tabs | ^7.15.3 | 底部标签导航 |
| zustand | ^5.0.11 | 状态管理 |

### 7.2 文件哈希 (参考)

研究基于以下文件版本：
- `RootNavigator.tsx`: 5 行，极简实现
- `MainTabs.tsx`: 132 行，核心导航逻辑
- `types.ts`: 11 行，类型定义

---

*文档生成时间: 2026-04-05*
*研究范围: ui/mobile/src/navigation/ 及相关依赖代码*
