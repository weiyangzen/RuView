# types.ts 深度研究文档

## 场景与职责

`types.ts` 是 WiFi-DensePose 移动应用的导航类型定义文件，负责声明 React Navigation 使用的类型参数列表（ParamList）。这些类型定义是整个应用导航系统的类型安全基础，确保导航操作在编译期进行类型检查。

### 核心职责
1. **类型声明**：定义根栈和标签导航的参数类型
2. **类型导出**：为其他模块提供导航类型引用
3. **类型安全**：配合 TypeScript 实现导航的类型检查

## 功能点目的

### 1. 根栈参数类型（RootStackParamList）
- **目的**：定义根导航栈的参数结构
- **当前设计**：仅包含 MainTabs 一个入口，参数为 undefined（无参数）
- **未来扩展**：可添加登录、引导页等独立页面

### 2. 标签导航参数类型（MainTabsParamList）
- **目的**：定义底部标签导航五个页面的参数结构
- **页面列表**：
  - `Live`：实时可视化页面
  - `Vitals`：生命体征监测页面
  - `Zones`：区域监控页面
  - `MAT`：大规模事故分类页面
  - `Settings`：设置页面

### 3. 页面参数类型别名
- **目的**：为每个页面提供独立的参数类型导出
- **当前实现**：所有页面参数均为 `undefined`
- **用途**：便于在页面组件中引用自身参数类型

## 具体技术实现

### 类型定义代码

```typescript
// 根栈参数列表
export type RootStackParamList = {
  MainTabs: undefined;  // 无参数
};

// 主标签导航参数列表
export type MainTabsParamList = {
  Live: undefined;
  Vitals: undefined;
  Zones: undefined;
  MAT: undefined;
  Settings: undefined;
};

// 各页面参数类型别名
export type LiveScreenParams = undefined;
export type VitalsScreenParams = undefined;
export type ZonesScreenParams = undefined;
export type MATScreenParams = undefined;
export type SettingsScreenParams = undefined;
```

### 类型使用方式

```typescript
// 在导航器创建时使用
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import type { MainTabsParamList } from './types';

const Tab = createBottomTabNavigator<MainTabsParamList>();

// 在页面组件中使用导航类型
import type { NativeStackScreenProps } from '@react-navigation/native-stack';
import type { MainTabsParamList } from '../navigation/types';

type Props = NativeStackScreenProps<MainTabsParamList, 'Live'>;
```

## 关键代码路径与文件引用

### 本文件路径
- `/home/sansha/Github/RuView/ui/mobile/src/navigation/types.ts`

### 被引用文件

| 路径 | 用途 |
|------|------|
| `MainTabs.tsx` | 创建 BottomTabNavigator 时传入泛型参数 |
| `types/navigation.ts` | 扩展或重导出导航类型 |

### 依赖关系图

```
types.ts
├── 被 MainTabs.tsx 引用（创建导航器）
├── 被 types/navigation.ts 引用（类型聚合）
└── 被各 Screen 组件引用（导航 props 类型）
```

## 依赖与外部交互

### 外部库依赖

当前文件无运行时依赖，仅为纯类型定义文件。

### 类型系统交互

与 React Navigation 的类型系统配合：

```typescript
// @react-navigation/native 的类型推导
import type { NavigationProp } from '@react-navigation/native';

// 使用本文件定义的类型
function useMyNavigation() {
  return useNavigation<NavigationProp<MainTabsParamList>>();
}
```

## 风险、边界与改进建议

### 已知风险

1. **类型重复定义**
   - `types.ts` 和 `types/navigation.ts` 存在重复定义
   - 可能导致类型不一致和维护困难

2. **参数扩展性**
   - 所有页面参数当前均为 `undefined`
   - 未来添加参数时需同步更新多处类型定义

3. **缺乏路由参数验证**
   - 纯类型定义，无运行时参数校验
   - 深层链接传递参数时可能类型不匹配

### 边界条件

1. **空参数传递**
   - 所有页面均不接受参数
   - 页面间数据传递需通过全局状态（Zustand）

2. **类型兼容性**
   - `undefined` 参数类型与 React Navigation 的默认类型兼容
   - 无需额外类型转换

### 改进建议

1. **合并类型定义**
   ```typescript
   // 建议统一在 types/navigation.ts 中定义
   // 本文件仅保留重导出或删除
   export type {
     RootStackParamList,
     MainTabsParamList,
   } from '@/types/navigation';
   ```

2. **添加页面参数注释**
   ```typescript
   export type MainTabsParamList = {
     /** 实时可视化页面 - 无需参数 */
     Live: undefined;
     /** 生命体征页面 - 无需参数 */
     Vitals: undefined;
     // ...
   };
   ```

3. **为未来参数预留结构**
   ```typescript
   // 建议定义参数基类型
   export type ScreenParamsBase = {
     /** 可选的返回回调 */
     onReturn?: () => void;
   };
   
   export type MainTabsParamList = {
     Live: ScreenParamsBase | undefined;
     // ...
   };
   ```

4. **添加类型守卫函数**
   ```typescript
   // 为运行时参数校验提供类型守卫
   export const isValidLiveParams = (params: unknown): params is undefined => {
     return params === undefined;
   };
   ```

5. **集成深层链接类型**
   ```typescript
   // 为深层链接配置类型支持
   export type DeepLinkConfig = {
     screens: {
       Live: 'live';
       Vitals: 'vitals';
       // ...
     };
   };
   ```
