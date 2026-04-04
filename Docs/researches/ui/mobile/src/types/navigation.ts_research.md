# navigation.ts 研究文档

## 场景与职责

`navigation.ts` 是 RuView 移动端应用的 React Navigation 类型定义文件，位于 `ui/mobile/src/types/navigation.ts`。它定义了应用的导航参数列表类型，为 TypeScript 提供完整的类型安全导航支持。该文件与 `navigation/types.ts` 共同构成应用的导航类型系统。

## 功能点目的

### 1. RootStackParamList (根导航参数列表)
- **目的**: 定义根导航器的路由参数结构
- **用途**: 目前仅包含主标签页导航，为未来扩展（如登录、引导页）预留结构
- **当前定义**:
  ```typescript
  type RootStackParamList = {
    MainTabs: undefined;  // 无参数
  };
  ```

### 2. MainTabsParamList (主标签页参数列表)
- **目的**: 定义底部标签栏导航器的五个主屏幕
- **用途**: 为 `MainTabs.tsx` 中的 `createBottomTabNavigator` 提供类型支持
- **屏幕列表**:
  - `Live`: 实时姿态可视化
  - `Vitals`: 生命体征监测
  - `Zones`: 区域热力图
  - `MAT`: 大规模伤亡事件管理
  - `Settings`: 应用设置

### 3. 屏幕参数类型别名
- **目的**: 为未来扩展预留，当前所有屏幕无参数
- **定义**:
  ```typescript
  export type LiveScreenParams = undefined;
  export type VitalsScreenParams = undefined;
  export type ZonesScreenParams = undefined;
  export type MATScreenParams = undefined;
  export type SettingsScreenParams = undefined;
  ```

## 具体技术实现

### 类型定义结构

```
navigation.ts
├── RootStackParamList
│   └── MainTabs: undefined
│
├── MainTabsParamList
│   ├── Live: undefined
│   ├── Vitals: undefined
│   ├── Zones: undefined
│   ├── MAT: undefined
│   └── Settings: undefined
│
└── 屏幕参数类型别名 (5个)
    ├── LiveScreenParams
    ├── VitalsScreenParams
    ├── ZonesScreenParams
    ├── MATScreenParams
    └── SettingsScreenParams
```

### 与 React Navigation 的集成

**类型使用模式**:
```typescript
// 在 MainTabs.tsx 中
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { MainTabsParamList } from './types';

const Tab = createBottomTabNavigator<MainTabsParamList>();

// 屏幕组件类型安全
<Tab.Screen name="Live" component={LiveScreen} />
// TypeScript 会验证 name 必须是 MainTabsParamList 的键
```

**导航钩子使用**:
```typescript
import { useNavigation } from '@react-navigation/native';
import type { MainTabsParamList } from '@/types/navigation';

const navigation = useNavigation<BottomTabNavigationProp<MainTabsParamList>>();
navigation.navigate('MAT');  // 类型安全的导航
```

### 文件关系

```
navigation/
├── types.ts          (实际使用此文件)
├── MainTabs.tsx      (导入 types.ts)
└── RootNavigator.tsx (导入 MainTabs)

types/
└── navigation.ts     (本研究文件 - 备用/冗余)
```

## 关键代码路径与文件引用

### 引用分析

通过全局搜索，**未发现任何文件直接导入 `types/navigation.ts`**。这表明：

1. **冗余状态**: 该文件可能为早期版本或备用定义
2. **实际使用**: `navigation/types.ts` 是活跃的类型定义文件
3. **内容对比**: 两个文件内容几乎完全一致

### 实际使用的导航类型

**navigation/types.ts**:
```typescript
export type RootStackParamList = {
  MainTabs: undefined;
};

export type MainTabsParamList = {
  Live: undefined;
  Vitals: undefined;
  Zones: undefined;
  MAT: undefined;
  Settings: undefined;
};
```

**MainTabs.tsx** (第9行):
```typescript
import { MainTabsParamList } from './types';
```

### 导航结构

```
RootNavigator
└── MainTabs (BottomTabNavigator)
    ├── Live (LiveScreen)
    ├── Vitals (VitalsScreen)
    ├── Zones (ZonesScreen)
    ├── MAT (MATScreen)
    └── Settings (SettingsScreen)
```

## 依赖与外部交互

### 依赖包

| 包名 | 版本 | 用途 |
|-----|------|------|
| `@react-navigation/native` | ^6.x | 核心导航功能 |
| `@react-navigation/bottom-tabs` | ^6.x | 底部标签栏导航 |
| `@react-navigation/native-stack` | ^6.x | 原生堆栈导航 |

### 相关配置

**tsconfig.json** 路径别名:
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

### 图标映射

在 `MainTabs.tsx` 中，标签栏图标与路由名称映射:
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

## 风险、边界与改进建议

### 潜在风险

1. **文件冗余**:
   - `types/navigation.ts` 和 `navigation/types.ts` 内容重复
   - 维护时可能产生不一致
   - **风险等级**: 中
   - **建议**: 删除冗余文件，统一使用 `navigation/types.ts`

2. **无参数屏幕限制**:
   - 所有屏幕参数为 `undefined`，无法传递初始数据
   - 例如：无法直接导航到特定幸存者详情
   - **建议**: 为未来扩展预留参数结构

3. **深层链接未定义**:
   - 未配置深层链接路径映射
   - 无法通过 URL 直接打开特定屏幕
   - **建议**: 添加路径配置支持

### 边界情况

1. **类型不匹配**:
   - 如果添加新屏幕但忘记更新类型定义，TypeScript 会报错
   - 这是预期行为，有助于捕获错误

2. **导航状态持久化**:
   - 当前未定义导航状态的序列化/反序列化
   - 应用重启后导航状态丢失

### 改进建议

1. **消除冗余文件**:
   ```bash
   # 建议操作
   rm ui/mobile/src/types/navigation.ts
   # 统一使用 navigation/types.ts
   ```

2. **为未来扩展预留参数**:
   ```typescript
   export type MainTabsParamList = {
     Live: { initialMode?: 'LIVE' | 'SIM' } | undefined;
     Vitals: { survivorId?: string } | undefined;
     Zones: { zoneId?: string; highlight?: boolean } | undefined;
     MAT: { eventId?: string; alertId?: string } | undefined;
     Settings: { section?: 'connection' | 'display' | 'about' } | undefined;
   };
   ```

3. **添加导航工具类型**:
   ```typescript
   import type { BottomTabScreenProps } from '@react-navigation/bottom-tabs';
   import type { NativeStackScreenProps } from '@react-navigation/native-stack';
   
   // 屏幕组件 Props 类型
   export type LiveScreenProps = BottomTabScreenProps<MainTabsParamList, 'Live'>;
   export type MATScreenProps = BottomTabScreenProps<MainTabsParamList, 'MAT'>;
   
   // 导航 Props 类型
   export type RootStackNavigationProp = NativeStackNavigationProp<RootStackParamList>;
   export type MainTabsNavigationProp = BottomTabNavigationProp<MainTabsParamList>;
   ```

4. **添加深层链接配置**:
   ```typescript
   // navigation/linking.ts
   export const linking = {
     prefixes: ['ruview://', 'https://ruview.app'],
     config: {
       screens: {
         MainTabs: {
           screens: {
             Live: 'live',
             Vitals: 'vitals/:survivorId?',
             Zones: 'zones/:zoneId?',
             MAT: 'mat/:eventId?',
             Settings: 'settings/:section?',
           },
         },
       },
     },
   };
   ```

5. **添加类型守卫**:
   ```typescript
   // 验证路由名称的有效性
   export const isMainTabRoute = (name: string): name is keyof MainTabsParamList => {
     return ['Live', 'Vitals', 'Zones', 'MAT', 'Settings'].includes(name);
   };
   ```

6. **集成 MAT 警报徽章**:
   ```typescript
   // MainTabs.tsx 已实现的徽章逻辑
   options={{
     tabBarBadge: name === 'MAT' ? (matAlertCount > 0 ? matAlertCount : undefined) : undefined,
   }}
   ```
   建议将徽章逻辑提取到类型安全的钩子中。
