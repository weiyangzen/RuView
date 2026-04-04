# settingsStore.test.ts 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`settingsStore.test.ts` 是 RuView 项目移动端 UI 的 Zustand 状态管理库 `settingsStore` 的单元测试文件。该 store 负责管理 **应用用户设置** 的持久化存储。

### 1.2 业务场景
settingsStore 服务于以下核心场景：
- **服务器配置**: 管理后端服务连接地址
- **功能开关**: 控制 RSSI WiFi 扫描等功能的启用状态
- **主题偏好**: 管理应用外观主题（亮色/暗色/跟随系统）
- **通知设置**: 控制告警声音等通知偏好
- **跨会话持久化**: 确保用户设置在应用重启后保留

### 1.3 测试职责
本测试文件验证 `settingsStore` 的：
- 初始默认值配置
- 各设置项的更新逻辑
- 状态变更的正确性
- 边界值处理（如空字符串）

---

## 2. 功能点目的

### 2.1 测试覆盖的功能点

| 功能模块 | 测试用例 | 目的 |
|---------|---------|------|
| **默认值验证** | 4 个测试 | 验证 store 创建时的初始值 |
| **setServerUrl** | 2 个测试 | 验证服务器 URL 更新及空字符串处理 |
| **setRssiScanEnabled** | 2 个测试 | 验证 RSSI 扫描开关切换 |
| **setTheme** | 3 个测试 | 验证主题切换（dark/light/system） |
| **setAlertSoundEnabled** | 2 个测试 | 验证告警声音开关切换 |

### 2.2 默认配置值

```typescript
{
  serverUrl: 'http://localhost:3000',  // 开发环境默认
  rssiScanEnabled: false,               // 默认关闭（需权限）
  theme: 'system',                      // 跟随系统主题
  alertSoundEnabled: true,              // 默认开启告警音
}
```

---

## 3. 具体技术实现

### 3.1 持久化架构

settingsStore 使用 **Zustand Persist 中间件** 实现自动持久化：

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';
import { create } from 'zustand';
import { createJSONStorage, persist } from 'zustand/middleware';

export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      // ... 初始状态和 actions
    }),
    {
      name: 'wifi-densepose-settings',           // AsyncStorage 键名
      storage: createJSONStorage(() => AsyncStorage),  // 存储引擎
    },
  ),
);
```

### 3.2 数据流流程

```
┌─────────────────────────────────────────────────────────────┐
│                    Settings Data Flow                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  User Action (UI)                                           │
│       │                                                     │
│       ▼                                                     │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐│
│  │   Action     │────▶│  Zustand     │────▶│  AsyncStorage ││
│  │  (setTheme)  │     │   Store      │     │  (Persistent) ││
│  └──────────────┘     └──────┬───────┘     └──────────────┘│
│                              │                              │
│                              ▼                              │
│                       ┌──────────────┐                      │
│                       │  Subscribed  │                      │
│                       │  Components  │                      │
│                       │  (Re-render) │                      │
│                       └──────────────┘                      │
│                                                             │
│  App Restart:                                               │
│  AsyncStorage ──▶ Zustand (hydrate) ──▶ UI                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 核心类型定义

```typescript
// 主题类型
export type Theme = 'light' | 'dark' | 'system';

// State 接口
export interface SettingsState {
  // 状态字段
  serverUrl: string;
  rssiScanEnabled: boolean;
  theme: Theme;
  alertSoundEnabled: boolean;
  
  // Action 方法
  setServerUrl: (url: string) => void;
  setRssiScanEnabled: (value: boolean) => void;
  setTheme: (theme: Theme) => void;
  setAlertSoundEnabled: (value: boolean) => void;
}
```

### 3.4 关键测试场景详解

#### 3.4.1 默认值验证
```typescript
describe('default values', () => {
  it('has default serverUrl as http://localhost:3000', () => {
    expect(useSettingsStore.getState().serverUrl).toBe('http://localhost:3000');
  });
  
  it('has rssiScanEnabled false by default', () => {
    expect(useSettingsStore.getState().rssiScanEnabled).toBe(false);
  });
  // ...
});
```

#### 3.4.2 主题切换测试
```typescript
describe('setTheme', () => {
  it('sets theme to dark', () => {
    useSettingsStore.getState().setTheme('dark');
    expect(useSettingsStore.getState().theme).toBe('dark');
  });

  it('sets theme to light', () => {
    useSettingsStore.getState().setTheme('light');
    expect(useSettingsStore.getState().theme).toBe('light');
  });

  it('sets theme back to system', () => {
    useSettingsStore.getState().setTheme('dark');
    useSettingsStore.getState().setTheme('system');
    expect(useSettingsStore.getState().theme).toBe('system');
  });
});
```

#### 3.4.3 边界值测试
```typescript
it('handles empty string', () => {
  useSettingsStore.getState().setServerUrl('');
  expect(useSettingsStore.getState().serverUrl).toBe('');
});
```

### 3.5 测试生命周期

```typescript
beforeEach(() => {
  // 通过手动设置所有值重置到默认状态
  useSettingsStore.setState({
    serverUrl: 'http://localhost:3000',
    rssiScanEnabled: false,
    theme: 'system',
    alertSoundEnabled: true,
  });
});
```

**注意**: 与 `matStore`/`poseStore` 不同，`settingsStore` 使用了 persist 中间件，测试中的 `beforeEach` 仅重置内存状态，不影响已持久化的数据。

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
settingsStore.test.ts
├── @/stores/settingsStore (被测模块)
│   ├── zustand
│   ├── zustand/middleware (persist)
│   └── @react-native-async-storage/async-storage
└── @react-native-async-storage/async-storage/jest/async-storage-mock (测试 mock)
```

### 4.2 关键文件路径

| 文件 | 路径 | 职责 |
|-----|------|------|
| 测试文件 | `ui/mobile/src/__tests__/stores/settingsStore.test.ts` | 本文件 |
| Store 实现 | `ui/mobile/src/stores/settingsStore.ts` | Zustand store + persist |
| Jest Setup | `ui/mobile/jest.setup.ts` | AsyncStorage mock 配置 |
| Jest 配置 | `ui/mobile/jest.config.js` | 测试框架配置 |

### 4.3 Store 完整实现

```typescript
export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      // 初始状态
      serverUrl: 'http://localhost:3000',
      rssiScanEnabled: false,
      theme: 'system',
      alertSoundEnabled: true,

      // Actions
      setServerUrl: (url) => {
        set({ serverUrl: url });
      },

      setRssiScanEnabled: (value) => {
        set({ rssiScanEnabled: value });
      },

      setTheme: (theme) => {
        set({ theme });
      },

      setAlertSoundEnabled: (value) => {
        set({ alertSoundEnabled: value });
      },
    }),
    {
      name: 'wifi-densepose-settings',
      storage: createJSONStorage(() => AsyncStorage),
    },
  ),
);
```

### 4.4 Mock 配置

```typescript
// jest.setup.ts
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);
```

使用官方提供的 Jest mock，确保测试环境不依赖原生 AsyncStorage 实现。

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 版本 | 用途 |
|-----|------|------|
| zustand | ^5.0.11 | 状态管理 |
| @react-native-async-storage/async-storage | 2.2.0 | 持久化存储 |

### 5.2 内部使用方

| 模块 | 路径 | 使用场景 |
|-----|------|---------|
| usePoseStream | `hooks/usePoseStream.ts` | 读取 `serverUrl` 连接 WebSocket |
| useRssiScanner | `hooks/useRssiScanner.ts` | 读取 `rssiScanEnabled` 控制扫描 |
| useTheme | `hooks/useTheme.ts` | 读取 `theme` 应用主题 |

### 5.3 使用示例

#### 5.3.1 usePoseStream 中的使用
```typescript
export function usePoseStream(): UsePoseStreamResult {
  const serverUrl = useSettingsStore((state) => state.serverUrl);
  
  useEffect(() => {
    wsService.connect(serverUrl);  // 使用设置的服务器地址
    // ...
  }, [serverUrl]);
  
  // ...
}
```

#### 5.3.2 useRssiScanner 中的使用
```typescript
export function useRssiScanner() {
  const enabled = useSettingsStore((state) => state.rssiScanEnabled);
  
  useEffect(() => {
    if (!enabled) {
      rssiService.stopScanning();  // 根据设置控制扫描
      return;
    }
    rssiService.startScanning(2000);
    // ...
  }, [enabled]);
  
  // ...
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 URL 格式验证缺失
- **问题**: `setServerUrl` 接受任意字符串，包括无效 URL
- **测试**: 仅验证空字符串，未验证格式
- **风险**: 无效 URL 可能导致 WebSocket 连接失败
- **建议**: 添加 URL 格式验证或规范化

```typescript
// 建议改进
setServerUrl: (url) => {
  // 基础验证
  if (url && !url.match(/^https?:\/\//)) {
    console.warn('Invalid URL format');
    return;
  }
  set({ serverUrl: url });
},
```

#### 6.1.2 持久化失败处理缺失
- **问题**: persist 中间件静默处理存储错误
- **风险**: AsyncStorage 满或不可用时设置丢失
- **建议**: 添加持久化错误监听

```typescript
persist(
  (set) => ({ /* ... */ }),
  {
    name: 'wifi-densepose-settings',
    storage: createJSONStorage(() => AsyncStorage),
    onRehydrateStorage: () => (state, error) => {
      if (error) {
        console.error('Settings rehydration failed:', error);
      }
    },
  },
),
```

#### 6.1.3 测试隔离性风险
- **问题**: 测试中的 `beforeEach` 仅重置内存状态
- **风险**: 持久化数据可能影响后续测试
- **缓解**: 当前 mock 不持久化，风险较低

### 6.2 测试覆盖缺口

| 缺口 | 风险等级 | 说明 |
|-----|---------|------|
| 无持久化验证测试 | 中 | 未验证 AsyncStorage 实际写入 |
| 无 URL 格式验证测试 | 中 | 未测试无效 URL 处理 |
| 无并发更新测试 | 低 | 未测试快速连续更新 |
| 无 hydration 测试 | 低 | 未测试从存储恢复状态 |

### 6.3 改进建议

#### 6.3.1 短期改进

**1. 添加 URL 验证测试**:
```typescript
describe('setServerUrl validation', () => {
  it('rejects invalid URL format', () => {
    // 如果添加验证逻辑
    useSettingsStore.getState().setServerUrl('not-a-url');
    // 验证行为：拒绝或自动修正
  });
  
  it('normalizes URL trailing slash', () => {
    useSettingsStore.getState().setServerUrl('http://example.com/');
    // 验证是否去除尾部斜杠
  });
});
```

**2. 添加持久化集成测试**:
```typescript
it('persists changes to AsyncStorage', async () => {
  useSettingsStore.getState().setTheme('dark');
  // 验证 AsyncStorage mock 被调用
  const stored = await AsyncStorage.getItem('wifi-densepose-settings');
  expect(JSON.parse(stored!).state.theme).toBe('dark');
});
```

**3. 添加批量更新测试**:
```typescript
it('handles rapid sequential updates', () => {
  const { setTheme } = useSettingsStore.getState();
  setTheme('dark');
  setTheme('light');
  setTheme('system');
  expect(useSettingsStore.getState().theme).toBe('system');
});
```

#### 6.3.2 中期改进

**1. 设置验证层**:
```typescript
// 添加验证工具
const validateServerUrl = (url: string): boolean => {
  if (!url) return true;  // 允许空（模拟模式）
  try {
    new URL(url);
    return true;
  } catch {
    return false;
  }
};
```

**2. 设置变更历史**:
```typescript
interface SettingsState {
  // ...
  lastModified?: Record<string, number>;  // 各设置最后修改时间
}
```

**3. 设置导入/导出**:
```typescript
exportSettings: () => string;  // 导出为 JSON
importSettings: (json: string) => boolean;  // 从 JSON 导入
```

#### 6.3.3 长期改进

**1. 多环境配置支持**:
```typescript
interface ServerConfig {
  name: string;
  url: string;
}

interface SettingsState {
  servers: ServerConfig[];
  activeServerId: string;
}
```

**2. 云端同步**: 支持跨设备设置同步
**3. 设置版本控制**: 处理应用升级后的设置迁移

### 6.4 架构改进建议

当前 settingsStore 与其他 store 存在隐式耦合（通过 hooks），可考虑：

```
settingsStore (配置中心)
    │
    ├──▶ usePoseStream (读取 serverUrl)
    ├──▶ useRssiScanner (读取 rssiScanEnabled)
    └──▶ ThemeProvider (读取 theme)
```

保持当前设计，但添加更清晰的依赖文档。

---

## 7. 总结

`settingsStore.test.ts` 为应用设置模块提供了基础但有效的单元测试覆盖，验证了配置项的读写逻辑。

**主要优点**:
- 测试覆盖所有设置项
- 验证了边界值（空字符串）
- 正确配置 AsyncStorage mock

**主要不足**:
- 缺乏持久化集成验证
- 缺乏 URL 格式验证
- 未测试错误处理路径

**建议优先级**: P1 - 添加 URL 验证 | P2 - 添加持久化测试 | P3 - 错误处理测试

---

## 附录：相关常量

```typescript
// ui/mobile/src/constants/websocket.ts
export const WS_PATH = '/api/v1/stream/pose';

// 实际 WebSocket URL 构建 (ws.service.ts)
// `${proto}//${parsed.host}/ws/sensing`
// 注意：WS_PATH 常量似乎未在代码中使用
```
