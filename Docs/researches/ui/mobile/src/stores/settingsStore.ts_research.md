# settingsStore.ts 深度研究文档

## 文件信息
- **路径**: `ui/mobile/src/stores/settingsStore.ts`
- **大小**: 1,177 bytes
- **所属模块**: Mobile UI - State Management

---

## 1. 场景与职责

### 1.1 业务场景
settingsStore 是 WiFi-DensePose 移动应用的 **全局配置状态管理器**，负责管理用户偏好设置和连接配置：

- **服务器连接配置**: 管理 sensing server 的 URL 配置
- **功能开关**: 控制 RSSI 扫描等功能的启用/禁用
- **主题管理**: 支持亮色/暗色/系统主题切换
- **告警配置**: 控制告警声音提示
- **持久化存储**: 使用 AsyncStorage 保存用户偏好

### 1.2 核心职责
1. **用户偏好持久化**: 设置项自动保存到设备存储
2. **跨会话同步**: 应用重启后恢复用户设置
3. **主题系统集成**: 与 React Native 主题系统深度集成
4. **配置驱动行为**: 其他模块通过订阅 settingsStore 响应配置变化

---

## 2. 功能点目的

### 2.1 状态属性

| 属性 | 类型 | 默认值 | 目的 |
|------|------|--------|------|
| `serverUrl` | `string` | `'http://localhost:3000'` | Sensing server 地址 |
| `rssiScanEnabled` | `boolean` | `false` | 是否启用 WiFi RSSI 扫描 |
| `theme` | `Theme` | `'system'` | 应用主题模式 |
| `alertSoundEnabled` | `boolean` | `true` | 是否播放告警声音 |

### 2.2 操作方法

| 方法 | 功能 | 使用场景 |
|------|------|----------|
| `setServerUrl` | 更新服务器地址 | 用户修改服务器配置 |
| `setRssiScanEnabled` | 开关 RSSI 扫描 | 用户启用/禁用扫描功能 |
| `setTheme` | 切换主题 | 用户更改外观主题 |
| `setAlertSoundEnabled` | 开关告警声音 | 用户控制声音提示 |

---

## 3. 具体技术实现

### 3.1 技术栈
- **状态管理**: Zustand 5.0.11
- **持久化**: Zustand persist 中间件
- **存储后端**: `@react-native-async-storage/async-storage`
- **语言**: TypeScript

### 3.2 关键实现

#### 3.2.1 持久化配置
```typescript
export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({ /* state */ }),
    {
      name: 'wifi-densepose-settings',           // AsyncStorage 键名
      storage: createJSONStorage(() => AsyncStorage),  // 存储适配器
    },
  ),
);
```

**持久化机制**:
- 使用 Zustand 官方 `persist` 中间件
- 数据以 JSON 格式存储在 AsyncStorage
- 存储键名: `wifi-densepose-settings`
- 自动序列化/反序列化

#### 3.2.2 主题类型定义
```typescript
export type Theme = 'light' | 'dark' | 'system';
```

- **'light'**: 强制使用亮色主题
- **'dark'**: 强制使用暗色主题
- **'system'**: 跟随系统主题设置

#### 3.2.3 默认值策略
```typescript
{
  serverUrl: 'http://localhost:3000',  // 本地开发默认
  rssiScanEnabled: false,              // 默认关闭，需要用户授权
  theme: 'system',                     // 尊重系统偏好
  alertSoundEnabled: true,             // 安全场景默认开启
}
```

### 3.3 数据结构

```typescript
export interface SettingsState {
  // 配置项
  serverUrl: string;
  rssiScanEnabled: boolean;
  theme: Theme;
  alertSoundEnabled: boolean;
  
  // 操作方法
  setServerUrl: (url: string) => void;
  setRssiScanEnabled: (value: boolean) => void;
  setTheme: (theme: Theme) => void;
  setAlertSoundEnabled: (value: boolean) => void;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
```
settingsStore.ts
├── imports
│   ├── @react-native-async-storage/async-storage
│   ├── zustand (create)
│   └── zustand/middleware (persist, createJSONStorage)
└── exports
    ├── Theme (类型)
    ├── SettingsState (接口)
    └── useSettingsStore (Hook)
```

### 4.2 调用方（消费者）

#### 4.2.1 直接订阅组件
| 文件路径 | 订阅状态 | 用途 |
|----------|----------|------|
| `App.tsx` | `serverUrl`, `rssiScanEnabled` | 初始化 WS 连接和 RSSI 扫描 |
| `screens/SettingsScreen/index.tsx` | 全部状态 + 操作方法 | 设置界面展示和修改 |
| `hooks/usePoseStream.ts` | `serverUrl` | 连接 sensing server |
| `hooks/useRssiScanner.ts` | `rssiScanEnabled` | 控制 RSSI 扫描 |
| `navigation/MainTabs.tsx` | （通过 ThemeContext） | 主题相关（间接） |

#### 4.2.2 间接使用
| 文件路径 | 使用方式 | 用途 |
|----------|----------|------|
| `theme/ThemeContext.tsx` | 动态导入 `useSettingsStore` | 读取主题设置 |

### 4.3 配置变更传播流
```
用户操作 (SettingsScreen)
    ↓
setServerUrl / setRssiScanEnabled / setTheme
    ↓
useSettingsStore (Zustand)
    ↓
├─→ persist 中间件 → AsyncStorage (持久化)
└─→ 通知所有订阅者
    ↓
    ├─→ App.tsx: 重新连接 WS / 启停 RSSI 扫描
    ├─→ usePoseStream: 使用新 serverUrl
    ├─→ useRssiScanner: 响应 rssiScanEnabled 变化
    └─→ ThemeContext: 响应 theme 变化
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `zustand` | ^5.0.11 | 状态管理 |
| `zustand/middleware` | 内置 | persist 持久化中间件 |
| `@react-native-async-storage/async-storage` | 2.2.0 | 持久化存储后端 |

### 5.2 与 App.tsx 的交互
```typescript
// App.tsx
export default function App() {
  const serverUrl = useSettingsStore((state) => state.serverUrl);
  const rssiScanEnabled = useSettingsStore((state) => state.rssiScanEnabled);

  useEffect(() => {
    apiService.setBaseUrl(serverUrl);
    wsService.subscribe(usePoseStore.getState().handleFrame);
    wsService.connect(serverUrl);  // serverUrl 变化时重连
  }, [serverUrl]);

  useEffect(() => {
    if (!rssiScanEnabled) {
      rssiService.stopScanning();  // 禁用扫描
      return;
    }
    // 启用扫描...
  }, [rssiScanEnabled]);
}
```

### 5.3 与 ThemeContext 的交互
```typescript
// theme/ThemeContext.tsx
const readThemeFromSettings = async (): Promise<ThemeMode> => {
  try {
    const settingsStore = await import('../stores/settingsStore');
    const state = settingsStore.useSettingsStore.getState();
    if (isValidThemeMode(state.theme)) {
      return state.theme;
    }
  } catch {
    // 引导阶段 store 可能不可用
  }
  return 'system';
};
```

**注意**: ThemeContext 使用动态导入避免循环依赖。

### 5.4 与 SettingsScreen 的交互
```typescript
// screens/SettingsScreen/index.tsx
export const SettingsScreen = () => {
  const serverUrl = useSettingsStore((state) => state.serverUrl);
  const setServerUrl = useSettingsStore((state) => state.setServerUrl);

  const handleSaveUrl = () => {
    const newUrl = draftUrl.trim();
    setServerUrl(newUrl);
    wsService.disconnect();
    wsService.connect(newUrl);  // 立即应用新配置
    apiService.setBaseUrl(newUrl);
  };
};
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **无配置验证** | 中 | serverUrl 可以是任意字符串，无 URL 格式验证 |
| **持久化失败静默** | 低 | AsyncStorage 写入失败无错误处理 |
| **版本兼容性** | 低 | 存储结构变更时无迁移机制 |
| **测试状态污染** | 中 | 测试间可能相互影响（共享 AsyncStorage） |

### 6.2 边界情况

1. **空字符串 URL**: 允许设置空字符串，ws.service 会进入模拟模式
2. **非法主题值**: 持久化数据被篡改时，ThemeContext 会回退到 'system'
3. **存储空间不足**: AsyncStorage 满时写入失败，但应用继续运行

### 6.3 改进建议

#### 6.3.1 短期改进
```typescript
// 1. 添加 URL 验证
setServerUrl: (url) => {
  if (url && !isValidUrl(url)) {
    console.warn('Invalid server URL:', url);
    return;
  }
  set({ serverUrl: url });
}

// 2. 添加持久化错误处理
persist({
  // ...
  onRehydrateStorage: () => (state, error) => {
    if (error) {
      console.error('Failed to rehydrate settings:', error);
    }
  },
})
```

#### 6.3.2 中期改进
1. **配置版本控制**: 添加存储版本号，支持配置迁移
2. **导入/导出**: 支持配置的备份和恢复
3. **多环境配置**: 支持保存多个 server URL 快速切换

```typescript
// 多环境配置示例
interface ServerProfile {
  name: string;
  url: string;
}

interface SettingsState {
  serverProfiles: ServerProfile[];
  activeProfileId: string;
  // ...
}
```

#### 6.3.3 长期改进
1. **云端同步**: 用户登录后同步设置到云端
2. **A/B 测试支持**: 支持远程配置实验
3. **配置审计**: 记录配置变更历史

### 6.4 测试覆盖
- **单元测试**: `__tests__/stores/settingsStore.test.ts` (87 行)
- 覆盖场景:
  - 默认值验证
  - 各设置项的更新
  - 状态切换（true/false, 不同主题）
- **测试注意事项**:
  - 使用 `beforeEach` 重置状态避免测试间干扰
  - 实际测试中使用内存存储而非 AsyncStorage

---

## 7. 总结

settingsStore 是应用的配置中心，采用 Zustand + persist 中间件实现简洁高效的持久化方案。其设计遵循了关注点分离原则，将配置管理与业务逻辑解耦。

### 关键设计决策
1. **持久化优先**: 所有设置自动持久化，无需手动调用保存
2. **系统主题尊重**: 默认 'system' 主题尊重用户系统偏好
3. **即时生效**: 配置变更立即触发相关服务重新初始化
4. **类型安全**: TypeScript 类型确保配置项访问安全

### 与其他 Store 的关系
```
┌─────────────────┐
│  settingsStore  │ ← 配置中心（持久化）
│  - serverUrl    │
│  - theme        │
└────────┬────────┘
         │
    ┌────┴────┐
    ↓         ↓
┌─────────┐ ┌─────────┐
│poseStore│ │matStore │ ← 业务 Store（内存）
└─────────┘ └─────────┘
```

settingsStore 作为"配置源"，驱动 poseStore 和 matStore 的行为，但保持独立的数据生命周期。
