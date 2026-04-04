# SettingsScreen 研究文档

> 研究范围：`ui/mobile/src/screens/SettingsScreen` 目录及其依赖上下文
> 研究日期：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 功能定位

SettingsScreen 是 WiFi-DensePose Mobile 应用的**设置中心界面**，作为底部导航栏的第五个标签页（Settings），承担以下核心职责：

1. **服务器配置管理**：允许用户配置后端服务器 URL，测试连接并保存
2. **感知设置控制**：管理 RSSI 扫描开关和扫描间隔配置
3. **主题外观设置**：支持 Light/Dark/System 三种主题模式切换
4. **应用信息展示**：显示版本信息、WebSocket 路径、分类优先级映射等元数据

### 1.2 在应用架构中的位置

```
App.tsx
├── RootNavigator.tsx
│   └── MainTabs.tsx (Bottom Tab Navigator)
│       ├── LiveScreen (WiFi图标)
│       ├── VitalsScreen (心形图标)
│       ├── ZonesScreen (网格图标)
│       ├── MATScreen (盾牌图标)
│       └── SettingsScreen (设置图标) ← 当前研究对象
```

SettingsScreen 通过懒加载（React.lazy + Suspense）方式被 MainTabs 加载，作为应用的配置入口点。

### 1.3 用户交互场景

| 场景 | 用户操作 | 系统响应 |
|------|----------|----------|
| 首次启动 | 需要配置服务器地址 | 输入URL → 测试连接 → 保存 |
| 网络切换 | 更换WiFi/网络环境 | 修改服务器URL → 重连WebSocket |
| 调试感知 | 开启RSSI扫描 | 切换开关 → 启动/停止扫描服务 |
| 主题偏好 | 切换外观模式 | 即时生效，持久化到AsyncStorage |
| 故障排查 | 查看连接状态 | 显示WebSocket路径、版本信息 |

---

## 2. 功能点目的

### 2.1 服务器配置 (ServerUrlInput)

**目的**：建立与后端感知服务器的连接通道

- **输入验证**：使用 `validateServerUrl` 校验 URL 格式，支持 http/https/ws/wss 协议
- **连接测试**：调用 `apiService.getStatus()` 测试服务器可达性，显示延迟
- **保存生效**：保存后触发 `wsService.disconnect()` + `connect()` + `apiService.setBaseUrl()` 三重更新

### 2.2 RSSI扫描控制 (RssiToggle + ScanIntervalPicker)

**目的**：控制设备Wi-Fi信号扫描功能

- **RSSI扫描**：启用后通过 `rssiService` 扫描附近Wi-Fi网络信号强度
- **扫描间隔**：可选 1s/2s/5s 三档，控制扫描频率
- **平台适配**：iOS平台显示限制提示（使用stub数据）

### 2.3 主题切换 (ThemePicker)

**目的**：提供用户界面外观自定义

- **Light/Dark/System** 三种模式
- 通过 `useSettingsStore` 持久化到 AsyncStorage
- `ThemeContext` 自动响应并应用主题变化

### 2.4 关于信息 (About Section)

**目的**：提供应用元数据和外部链接

- 版本号：WiFi-DensePose Mobile v1.0.0
- GitHub链接：可点击跳转
- WebSocket路径：显示 `WS_PATH` 常量值
- 分类优先级映射：显示灾难救援中的分类标准（Immediate/Delayed/Minor/Deceased/Unknown）

---

## 3. 具体技术实现

### 3.1 文件结构

```
ui/mobile/src/screens/SettingsScreen/
├── index.tsx           # 主组件，组合所有功能模块
├── ServerUrlInput.tsx  # 服务器URL输入组件
├── RssiToggle.tsx      # RSSI扫描开关组件
└── ThemePicker.tsx     # 主题选择器组件
```

### 3.2 关键流程

#### 3.2.1 服务器URL保存流程

```typescript
// SettingsScreen/index.tsx:100-106
const handleSaveUrl = () => {
  const newUrl = draftUrl.trim();
  setServerUrl(newUrl);           // 1. 更新Zustand状态
  wsService.disconnect();         // 2. 断开现有WebSocket
  wsService.connect(newUrl);      // 3. 使用新URL重连
  apiService.setBaseUrl(newUrl);  // 4. 更新API基础URL
};
```

**时序**：用户点击Save → 验证通过 → 状态更新 → 服务重连

#### 3.2.2 WebSocket连接状态机

```
                    connect(url)
    ┌─────────────────────────────────────────┐
    │                                         ▼
disconnected ──────► connecting ──────► connected
    │                    │                      │
    │                    │ onerror/onclose      │
    │                    ▼                      │
    │               scheduleReconnect           │
    │                    │                      │
    │                    ▼                      │
    │            reconnectAttempt++             │
    │            delay = RECONNECT_DELAYS[i]    │
    │            if maxAttempts: simulated      │
    │                    │                      │
    └────────────────────┴──────────────────────┘
                    disconnect()
```

**重连策略**：指数退避 `[1000, 2000, 4000, 8000, 16000]` ms，最大10次尝试后进入模拟模式

#### 3.2.3 主题切换流程

```typescript
// ThemeContext.tsx:52-73
const [themeMode, setThemeMode] = useState<ThemeMode>('system');
const systemScheme = useColorScheme() ?? 'light';

const isDark = themeMode === 'dark' || (themeMode === 'system' && systemScheme === 'dark');
```

- `system` 模式跟随系统深色/浅色设置
- `light`/`dark` 强制指定

### 3.3 数据结构

#### 3.3.1 SettingsState (Zustand Store)

```typescript
// stores/settingsStore.ts
interface SettingsState {
  serverUrl: string;           // 默认: 'http://localhost:3000'
  rssiScanEnabled: boolean;    // 默认: false
  theme: Theme;                // 默认: 'system'
  alertSoundEnabled: boolean;  // 默认: true
  
  setServerUrl: (url: string) => void;
  setRssiScanEnabled: (value: boolean) => void;
  setTheme: (theme: Theme) => void;
  setAlertSoundEnabled: (value: boolean) => void;
}
```

**持久化**：使用 `zustand/middleware` 的 `persist` + `AsyncStorage`

#### 3.3.2 URL验证结果

```typescript
// utils/urlValidator.ts
interface UrlValidationResult {
  valid: boolean;
  error?: string;
}

// 允许的协议
const ALLOWED_PROTOCOLS = new Set(['http:', 'https:', 'ws:', 'wss:']);
```

#### 3.3.3 连接状态类型

```typescript
// types/sensing.ts
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

### 3.4 协议与API

#### 3.4.1 REST API端点

```typescript
// constants/api.ts
const API_POSE_STATUS_PATH = '/api/v1/pose/status';   // GET - 健康检查
const API_POSE_FRAMES_PATH = '/api/v1/pose/frames';   // GET - 历史帧
const API_POSE_ZONES_PATH = '/api/v1/pose/zones';     // GET - 区域配置
const API_HEALTH_PATH = '/health';                    // GET - 服务健康
```

#### 3.4.2 WebSocket协议

```typescript
// constants/websocket.ts
const WS_PATH = '/api/v1/stream/pose';  // 注意：实际连接使用 /ws/sensing

// 实际构建URL (ws.service.ts:100-105)
const buildWsUrl = (rawUrl: string): string => {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
  return `${proto}//${parsed.host}/ws/sensing`;
};
```

**帧格式** (SensingFrame):
```typescript
{
  type: 'sensing_update',
  timestamp: number,
  source: 'websocket' | 'simulated',
  nodes: SensingNode[],
  features: FeatureSet,
  classification: Classification,
  signal_field: SignalField,
  vital_signs?: VitalsData,
  pose_keypoints?: [number, number, number, number][],
  persons?: PersonDetection[]
}
```

### 3.5 关键常量

```typescript
// constants/simulation.ts
SIMULATION_TICK_INTERVAL_MS = 500;  // 模拟数据生成间隔
SIMULATION_GRID_SIZE = 20;          // 信号场网格大小

// constants/websocket.ts
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];  // 重连延迟
MAX_RECONNECT_ATTEMPTS = 10;                          // 最大重连次数
```

---

## 4. 关键代码路径与文件引用

### 4.1 组件层级

```
SettingsScreen (index.tsx)
├── GlowCard (内部组件，卡片容器)
│   ├── ServerUrlInput
│   │   ├── TextInput (RN原生)
│   │   ├── validateServerUrl (utils)
│   │   └── apiService.getStatus (services)
│   ├── RssiToggle
│   │   └── Switch (RN原生)
│   ├── ScanIntervalPicker (内部组件)
│   ├── ThemePicker
│   │   └── Pressable (RN原生)
│   └── About Section
│       └── Linking.openURL (RN原生)
```

### 4.2 核心依赖链

| 组件/功能 | 依赖文件 | 依赖类型 |
|-----------|----------|----------|
| SettingsScreen | `stores/settingsStore.ts` | 状态管理 |
| SettingsScreen | `services/ws.service.ts` | WebSocket服务 |
| SettingsScreen | `services/api.service.ts` | HTTP API服务 |
| SettingsScreen | `constants/websocket.ts` | 常量定义 |
| ServerUrlInput | `utils/urlValidator.ts` | URL验证 |
| ThemePicker | `theme/ThemeContext.tsx` | 主题类型 |
| 全局样式 | `theme/colors.ts` | 颜色常量 |
| 全局样式 | `theme/spacing.ts` | 间距常量 |

### 4.3 测试覆盖

```
__tests__/screens/SettingsScreen.test.tsx
├── 模块导出验证
├── 渲染测试（ThemeProvider包裹）
├── SERVER区域渲染验证
├── SENSING区域渲染验证
└── ABOUT区域版本信息验证
```

**Mock依赖**：
- `ws.service`: connect/disconnect/subscribe/getStatus
- `api.service`: setBaseUrl/get/post/getStatus

---

## 5. 依赖与外部交互

### 5.1 状态管理依赖

#### Zustand Stores

```typescript
// settingsStore.ts - 本屏幕主要依赖
const {
  serverUrl,
  rssiScanEnabled,
  theme,
  setServerUrl,
  setRssiScanEnabled,
  setTheme
} = useSettingsStore();

// poseStore.ts - WebSocket服务写入
const { setConnectionStatus, handleFrame } = usePoseStore();

// matStore.ts - MAT屏幕使用（SettingsScreen不直接使用）
const { alerts } = useMatStore();
```

### 5.2 服务层依赖

#### ApiService (api.service.ts)

```typescript
class ApiService {
  private baseUrl = '';
  private client: AxiosInstance;
  
  setBaseUrl(url: string): void;
  getStatus(): Promise<PoseStatus>;  // 用于连接测试
  get<T>(path: string): Promise<T>;
  post<T>(path: string, body: unknown): Promise<T>;
}
```

**Axios配置**：
- Timeout: 5000ms
- Retry: 最多2次重试
- Headers: Accept/Content-Type = application/json

#### WsService (ws.service.ts)

```typescript
class WsService {
  connect(url: string): void;      // 建立WebSocket连接
  disconnect(): void;              // 断开连接
  subscribe(listener): () => void; // 订阅帧数据
  getStatus(): ConnectionStatus;
}
```

**特性**：
- 自动重连机制
- 空URL时自动进入模拟模式
- 使用原生 WebSocket API

#### RssiService (rssi.service.ts)

平台特定实现：
- `rssi.service.android.ts` - 使用 `react-native-wifi-reborn`
- `rssi.service.ios.ts` - 使用 stub 数据（iOS限制）
- `rssi.service.web.ts` - 使用模拟数据

### 5.3 主题系统依赖

```typescript
// ThemeContext.tsx
const ThemeContext = React.createContext<ThemeContextValue>({
  colors,      // 来自 theme/colors.ts
  typography,  // 来自 theme/typography.ts
  spacing,     // 来自 theme/spacing.ts
  isDark: true,
});
```

**颜色系统** (`theme/colors.ts`):
```typescript
{
  bg: '#0A0E1A',
  surface: '#111827',
  accent: '#32B8C6',      // 主色调（青色）
  danger: '#FF4757',
  success: '#2ED573',
  textPrimary: '#E2E8F0',
  textSecondary: '#94A3B8',
  border: '#1E293B',
  // ...
}
```

### 5.4 原生模块依赖

| 模块 | 用途 | 平台 |
|------|------|------|
| `react-native` | Switch, TextInput, Linking, Alert | 全平台 |
| `@react-native-async-storage/async-storage` | 设置持久化 | 全平台 |
| `react-native-wifi-reborn` | WiFi扫描（Android） | Android |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 URL保存的原子性问题

```typescript
// 当前实现 (index.tsx:100-106)
const handleSaveUrl = () => {
  setServerUrl(newUrl);
  wsService.disconnect();
  wsService.connect(newUrl);
  apiService.setBaseUrl(newUrl);
};
```

**风险**：如果 `wsService.connect()` 失败，状态已更新但连接未建立，可能导致不一致。

**建议**：使用事务性更新，确保状态和服务同步

```typescript
const handleSaveUrl = async () => {
  const newUrl = draftUrl.trim();
  try {
    // 先测试连接
    apiService.setBaseUrl(newUrl);
    await apiService.getStatus();
    // 成功后更新状态和连接
    setServerUrl(newUrl);
    wsService.disconnect();
    wsService.connect(newUrl);
  } catch (err) {
    Alert.alert('Connection Failed', 'Unable to connect to server');
    apiService.setBaseUrl(serverUrl); // 回滚
  }
};
```

#### 6.1.2 iOS RSSI扫描限制

**当前**：iOS平台仅显示stub数据提示，无实际功能

**代码位置**：`RssiToggle.tsx:29-33`, `SettingsScreen/index.tsx:138-142`

**建议**：
- 在iOS上禁用RSSI开关或显示更明确的"不支持"提示
- 考虑使用 CoreLocation 的 WiFi 扫描 API（需要特殊权限）

#### 6.1.3 扫描间隔未持久化

```typescript
// SettingsScreen/index.tsx:92
const [scanInterval, setScanInterval] = useState(2);  // 仅内存状态
```

**风险**：应用重启后扫描间隔重置为2秒

**建议**：添加到 `settingsStore` 持久化存储

### 6.2 边界情况

#### 6.2.1 URL验证边界

| 输入 | 验证结果 | 说明 |
|------|----------|------|
| `http://localhost:3000` | ✓ Valid | 标准开发地址 |
| `http://192.168.1.100:8080` | ✓ Valid | 局域网地址 |
| `https://server.com/path` | ✓ Valid | 带路径URL |
| `ws://server.com` | ✓ Valid | WebSocket协议 |
| `ftp://server.com` | ✗ Invalid | 不支持的协议 |
| `http://` | ✗ Invalid | 缺少host |
| 空字符串 | ✗ Invalid | 非空检查 |

#### 6.2.2 连接状态边界

- **空URL**：进入 `simulated` 模式，使用模拟数据
- **无效URL**：连接失败后自动重试，最终进入 `simulated` 模式
- **网络切换**：需要手动保存新URL，不会自动检测

### 6.3 改进建议

#### 6.3.1 功能增强

1. **服务器发现功能**
   - 添加 mDNS/Bonjour 自动发现局域网服务器
   - 显示最近使用的服务器列表

2. **扫描间隔持久化**
   ```typescript
   // 添加到 settingsStore
   scanInterval: number;  // 默认: 2
   setScanInterval: (value: number) => void;
   ```

3. **连接状态可视化**
   - 在设置页面显示当前WebSocket连接状态
   - 添加连接质量指标（延迟、丢包率）

4. **导出/导入配置**
   - 支持二维码分享服务器配置
   - 配置文件导入导出

#### 6.3.2 代码质量改进

1. **提取魔法数字**
   ```typescript
   // 当前
   const options = [1, 2, 5];  // ScanIntervalPicker
   
   // 建议
   const SCAN_INTERVAL_OPTIONS = [1, 2, 5] as const;
   const DEFAULT_SCAN_INTERVAL = 2;
   ```

2. **统一错误处理**
   - `ServerUrlInput` 中的 `handleTest` 使用字符串状态显示结果
   - 建议使用更结构化的错误类型

3. **组件Props文档**
   - 添加 JSDoc 注释说明各组件Props用途

#### 6.3.3 测试覆盖增强

当前测试仅验证渲染，建议添加：

```typescript
// 建议添加的测试用例
describe('SettingsScreen', () => {
  it('saves URL and triggers service reconnection', () => {
    // 验证 handleSaveUrl 调用 wsService.disconnect/connect
  });
  
  it('validates URL before saving', () => {
    // 验证无效URL无法保存
  });
  
  it('toggles RSSI scan and persists to store', () => {
    // 验证开关状态同步到 settingsStore
  });
  
  it('changes theme and updates ThemeContext', () => {
    // 验证主题切换传播
  });
});
```

#### 6.3.4 可访问性改进

1. 为 `GlowCard` 添加 `accessibilityRole="region"` 和 `accessibilityLabel`
2. 为 `Switch` 组件添加 `accessibilityState` 指示开关状态
3. 确保颜色对比度符合 WCAG 标准

### 6.4 架构债务

1. **WS_PATH 常量不一致**
   - `constants/websocket.ts` 定义 `WS_PATH = '/api/v1/stream/pose'`
   - 实际使用 `/ws/sensing`（硬编码在 ws.service.ts）
   - **建议**：统一使用常量或从配置动态获取

2. **ThemePicker 硬编码颜色**
   ```typescript
   backgroundColor: isActive ? `${colors.accent}22` : '#0D1117',
   // '#0D1117' 应该是 colors.surface 或类似常量
   ```

3. **GlowCard 硬编码颜色**
   ```typescript
   backgroundColor: '#0F141E',  // 未使用 theme/colors.ts 中的值
   borderColor: `${colors.accent}35`,  // 透明度硬编码
   ```

---

## 附录：完整依赖图

```
SettingsScreen/
├── index.tsx
│   ├── react: useEffect, useMemo, useState
│   ├── react-native: Linking, ScrollView, View, Alert, Pressable, Platform
│   ├── @/components/ThemedText
│   ├── @/components/ThemedView
│   ├── @/theme/colors
│   ├── @/theme/spacing
│   ├── @/constants/websocket: WS_PATH
│   ├── @/services/api.service: apiService
│   ├── @/services/ws.service: wsService
│   └── @/stores/settingsStore: useSettingsStore
│
├── ServerUrlInput.tsx
│   ├── react: useState
│   ├── react-native: Pressable, TextInput, View
│   ├── @/utils/urlValidator: validateServerUrl
│   ├── @/services/api.service: apiService
│   ├── @/components/ThemedText
│   ├── @/theme/colors
│   └── @/theme/spacing
│
├── RssiToggle.tsx
│   ├── react-native: Platform, Switch, View
│   ├── @/components/ThemedText
│   ├── @/theme/colors
│   └── @/theme/spacing
│
└── ThemePicker.tsx
    ├── react-native: Pressable, View
    ├── @/theme/ThemeContext: ThemeMode
    ├── @/components/ThemedText
    ├── @/theme/colors
    └── @/theme/spacing
```

---

*文档结束*
