# SettingsScreen/index.tsx 研究文档

## 场景与职责

`SettingsScreen/index.tsx` 是 WiFi-DensePose Mobile 应用的设置页面主组件，负责整合所有配置功能，提供服务器连接、感知设置、外观主题和关于信息的管理界面。

该文件是 `SettingsScreen` 目录的入口文件，采用复合组件模式组织，包含内部子组件 `GlowCard` 和 `ScanIntervalPicker`，并引入同目录下的三个子组件：`ThemePicker`、`RssiToggle`、`ServerUrlInput`。

### 业务背景
- 应用需要配置后端服务器地址以接收姿态识别数据流
- 支持 RSSI 扫描和扫描间隔配置
- 提供主题切换功能适配用户偏好
- 显示应用版本和项目信息

---

## 功能点目的

### 核心功能模块

| 模块 | 功能 | 组件 |
|------|------|------|
| SERVER | 服务器地址配置、连接测试、保存 | `ServerUrlInput` |
| SENSING | RSSI 扫描开关、扫描间隔选择 | `RssiToggle`, `ScanIntervalPicker` |
| APPEARANCE | 主题模式切换 | `ThemePicker` |
| ABOUT | 版本信息、GitHub 链接、WebSocket 路径 | 内置渲染 |

### 用户交互流程

1. **服务器配置**
   - 输入服务器 URL → 实时验证 → 测试连接 → 保存配置
   - 保存后自动重连 WebSocket 并更新 API 基础地址

2. **感知设置**
   - 切换 RSSI 扫描开关
   - 选择扫描间隔（1s/2s/5s）

3. **外观设置**
   - 切换主题模式（Light/Dark/System）

4. **关于信息**
   - 查看版本号
   - 点击跳转 GitHub
   - 查看 WebSocket 路径和分诊优先级映射说明

---

## 具体技术实现

### 组件架构

```
SettingsScreen (主组件)
├── GlowCard (卡片容器 - 内部组件)
├── ScanIntervalPicker (扫描间隔选择器 - 内部组件)
├── ServerUrlInput (服务器输入 - 外部导入)
├── RssiToggle (RSSI 开关 - 外部导入)
└── ThemePicker (主题选择器 - 外部导入)
```

### 状态管理

```typescript
// 从 Zustand store 获取的状态
const serverUrl = useSettingsStore((state) => state.serverUrl);
const rssiScanEnabled = useSettingsStore((state) => state.rssiScanEnabled);
const theme = useSettingsStore((state) => state.theme);

// 从 Zustand store 获取的 action
const setServerUrl = useSettingsStore((state) => state.setServerUrl);
const setRssiScanEnabled = useSettingsStore((state) => state.setRssiScanEnabled);
const setTheme = useSettingsStore((state) => state.setTheme);

// 本地状态
const [draftUrl, setDraftUrl] = useState(serverUrl);      // URL 输入草稿
const [scanInterval, setScanInterval] = useState(2);      // 扫描间隔（默认 2s）

// 派生状态
const intervalSummary = useMemo(() => `${scanInterval}s`, [scanInterval]);
```

### 关键处理函数

#### 服务器地址保存

```typescript
const handleSaveUrl = () => {
  const newUrl = draftUrl.trim();
  
  // 1. 更新持久化状态
  setServerUrl(newUrl);
  
  // 2. 断开现有 WebSocket
  wsService.disconnect();
  
  // 3. 使用新地址重连
  wsService.connect(newUrl);
  
  // 4. 更新 API 服务基础 URL
  apiService.setBaseUrl(newUrl);
};
```

#### GitHub 链接打开

```typescript
const handleOpenGitHub = async () => {
  const handled = await Linking.canOpenURL('https://github.com');
  if (!handled) {
    Alert.alert('Unable to open link', 'Please open https://github.com manually in your browser.');
    return;
  }
  await Linking.openURL('https://github.com');
};
```

### 子组件实现

#### GlowCard（卡片容器）

```typescript
type GlowCardProps = {
  title: string;
  children: React.ReactNode;
};

const GlowCard = ({ title, children }: GlowCardProps) => (
  <View
    style={{
      backgroundColor: '#0F141E',           // 深色卡片背景
      borderRadius: 14,
      borderWidth: 1,
      borderColor: `${colors.accent}35`,    // 35 = ~21% 透明度
      padding: spacing.md,
      marginBottom: spacing.md,
    }}
  >
    <ThemedText preset="labelMd" style={{ marginBottom: spacing.sm }}>
      {title}
    </ThemedText>
    {children}
  </View>
);
```

#### ScanIntervalPicker（扫描间隔选择器）

```typescript
const ScanIntervalPicker = ({ value, onChange }: { value: number; onChange: (v: number) => void }) => {
  const options = [1, 2, 5];  // 1秒、2秒、5秒

  return (
    <View style={{ flexDirection: 'row', gap: spacing.sm, marginTop: spacing.sm }}>
      {options.map((interval) => {
        const isActive = interval === value;
        return (
          <Pressable
            key={interval}
            onPress={() => onChange(interval)}
            style={{
              flex: 1,
              borderWidth: 1,
              borderColor: isActive ? colors.accent : colors.border,
              borderRadius: 8,
              backgroundColor: isActive ? `${colors.accent}20` : colors.surface,
              alignItems: 'center',
            }}
          >
            <ThemedText preset="bodySm" style={{ color: isActive ? colors.accent : colors.textSecondary }}>
              {interval}s
            </ThemedText>
          </Pressable>
        );
      })}
    </View>
  );
};
```

### 主渲染结构

```jsx
<ThemedView style={{ flex: 1, backgroundColor: colors.bg, padding: spacing.md }}>
  <ScrollView contentContainerStyle={{ paddingBottom: spacing.xl }}>
    
    {/* SERVER 卡片 */}
    <GlowCard title="SERVER">
      <ServerUrlInput value={draftUrl} onChange={setDraftUrl} onSave={handleSaveUrl} />
    </GlowCard>

    {/* SENSING 卡片 */}
    <GlowCard title="SENSING">
      <RssiToggle enabled={rssiScanEnabled} onChange={setRssiScanEnabled} />
      <ThemedText preset="bodyMd">Scan interval</ThemedText>
      <ScanIntervalPicker value={scanInterval} onChange={setScanInterval} />
      <ThemedText preset="bodySm">Active interval: {intervalSummary}</ThemedText>
      {Platform.OS === 'ios' && <ThemedText preset="bodySm">iOS: RSSI scanning uses stubbed telemetry...</ThemedText>}
    </GlowCard>

    {/* APPEARANCE 卡片 */}
    <GlowCard title="APPEARANCE">
      <ThemePicker value={theme} onChange={setTheme} />
    </GlowCard>

    {/* ABOUT 卡片 */}
    <GlowCard title="ABOUT">
      <ThemedText preset="bodyMd">WiFi-DensePose Mobile v1.0.0</ThemedText>
      <ThemedText preset="bodySm" onPress={handleOpenGitHub}>View on GitHub</ThemedText>
      <ThemedText preset="bodySm">WebSocket: {WS_PATH}</ThemedText>
      <ThemedText preset="bodySm">Triage priority mapping: Immediate/Delayed/Minor/Deceased/Unknown</ThemedText>
    </GlowCard>
    
  </ScrollView>
</ThemedView>
```

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `ui/mobile/src/screens/SettingsScreen/index.tsx`
- **大小**: 5,553 bytes
- **导出**: 具名导出 `SettingsScreen` + 默认导出 `SettingsScreen`

### 导入依赖

| 导入路径 | 类型 | 用途 |
|---------|------|------|
| `react` (useEffect, useMemo, useState) | React Hooks | 状态管理、副作用、派生值 |
| `react-native` (Linking, ScrollView, View, Alert, Pressable, Platform) | RN 核心 | 链接打开、滚动容器、布局、弹窗、平台检测 |
| `@/components/ThemedText` | 业务组件 | 主题化文本 |
| `@/components/ThemedView` | 业务组件 | 主题化容器 |
| `@/theme/colors` | 常量 | 颜色系统 |
| `@/theme/spacing` | 常量 | 间距系统 |
| `@/constants/websocket` | 常量 | WebSocket 路径 |
| `@/services/api.service` | 服务 | API 服务实例 |
| `@/services/ws.service` | 服务 | WebSocket 服务实例 |
| `@/stores/settingsStore` | 状态管理 | 设置状态存储 |
| `./ThemePicker` | 子组件 | 主题选择器 |
| `./RssiToggle` | 子组件 | RSSI 开关 |
| `./ServerUrlInput` | 子组件 | 服务器输入 |

### 依赖详细分析

#### 服务层

**api.service.ts**
```typescript
class ApiService {
  setBaseUrl(url: string): void;   // 更新 API 基础 URL
  getStatus(): Promise<PoseStatus>; // 健康检查
}
export const apiService = new ApiService();  // 单例
```

**ws.service.ts**
```typescript
class WsService {
  connect(url: string): void;      // 建立 WebSocket 连接
  disconnect(): void;              // 断开连接
}
export const wsService = new WsService();  // 单例
```

#### 状态管理

**settingsStore.ts**
```typescript
export interface SettingsState {
  serverUrl: string;              // 默认: 'http://localhost:3000'
  rssiScanEnabled: boolean;       // 默认: false
  theme: Theme;                   // 默认: 'system'
  alertSoundEnabled: boolean;     // 默认: true
  
  setServerUrl: (url: string) => void;
  setRssiScanEnabled: (value: boolean) => void;
  setTheme: (theme: Theme) => void;
  setAlertSoundEnabled: (value: boolean) => void;
}

// 持久化配置
{
  name: 'wifi-densepose-settings',
  storage: createJSONStorage(() => AsyncStorage),
}
```

#### 常量定义

**websocket.ts**
```typescript
export const WS_PATH = '/api/v1/stream/pose';
export const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
export const MAX_RECONNECT_ATTEMPTS = 10;
```

### 调用关系

```
SettingsScreen
├── 导入并渲染 → ThemePicker
├── 导入并渲染 → RssiToggle
├── 导入并渲染 → ServerUrlInput
├── 调用 → apiService.setBaseUrl()
├── 调用 → wsService.connect() / disconnect()
├── 调用 → useSettingsStore.getState() / actions
└── 使用 → Linking.openURL()
```

---

## 依赖与外部交互

### 数据流架构

```
┌─────────────────────────────────────────────────────────────┐
│                      SettingsScreen                          │
├─────────────────────────────────────────────────────────────┤
│  Local State: draftUrl, scanInterval                        │
│  Store State: serverUrl, rssiScanEnabled, theme             │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ ServerUrlInput│  │ RssiToggle   │  │ ThemePicker  │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │              │
│         ▼                 ▼                 ▼              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              useSettingsStore (Zustand)              │   │
│  │  ┌───────────────────────────────────────────────┐  │   │
│  │  │           AsyncStorage (Persistent)            │  │   │
│  │  └───────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                            │                                │
│                            ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  apiService.setBaseUrl() / wsService.connect()      │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 服务交互时序

```
用户点击 Save
    │
    ▼
handleSaveUrl()
    │
    ├──► setServerUrl(newUrl) ──► AsyncStorage 持久化
    │
    ├──► wsService.disconnect() ──► 关闭现有连接
    │
    ├──► wsService.connect(newUrl) ──► 建立新连接
    │       ├──► 连接成功: status = 'connected'
    │       └──► 连接失败: 进入重试/模拟模式
    │
    └──► apiService.setBaseUrl(newUrl) ──► 更新 HTTP API 基础 URL
```

### React Native API 使用

| API | 用途 | 调用场景 |
|-----|------|---------|
| `Linking.canOpenURL()` | 检查 URL 是否可打开 | 点击 GitHub 链接前 |
| `Linking.openURL()` | 打开外部链接 | 用户确认后跳转 |
| `Alert.alert()` | 显示错误提示 | 无法打开链接时 |
| `Platform.OS` | 平台检测 | 条件渲染 iOS 提示 |
| `ScrollView` | 可滚动容器 | 内容超出屏幕时 |

---

## 风险、边界与改进建议

### 已知限制

1. **扫描间隔未持久化**
   - `scanInterval` 是本地状态，应用重启后恢复默认值 2s
   - 建议：添加到 `useSettingsStore` 持久化存储

2. **URL 保存无确认反馈**
   - 保存成功/失败无视觉反馈
   - 建议：添加 Toast 或 Alert 提示保存结果

3. **连接切换无事务保证**
   - WebSocket 断开和重连非原子操作
   - 中间状态可能导致数据丢失
   - 建议：实现连接状态过渡动画/提示

4. **硬编码版本号**
   - `v1.0.0` 硬编码在组件中
   - 建议：从 `package.json` 动态读取

5. **GitHub 链接硬编码**
   - 链接指向 `https://github.com` 而非具体项目页
   - 建议：更新为实际项目仓库地址

### 潜在风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| 无输入防抖 | 中 | URL 输入频繁触发验证 |
| 无取消机制 | 中 | 组件卸载时未清理进行中的操作 |
| 连接测试与保存分离 | 低 | 可保存未测试的地址 |
| 无错误边界 | 中 | 子组件异常可能导致整个设置页崩溃 |
| 平台提示重复 | 低 | iOS 提示在 RssiToggle 和 SettingsScreen 中重复显示 |

### 改进建议

1. **持久化扫描间隔**
```typescript
// settingsStore.ts
export interface SettingsState {
  scanInterval: number;  // 新增
  setScanInterval: (value: number) => void;  // 新增
}

// SettingsScreen/index.tsx
const scanInterval = useSettingsStore((state) => state.scanInterval);
const setScanInterval = useSettingsStore((state) => state.setScanInterval);
// 移除本地 useState
```

2. **添加保存反馈**
```typescript
const handleSaveUrl = () => {
  try {
    // ... 现有逻辑
    Alert.alert('Success', 'Server URL saved and connection updated');
  } catch (error) {
    Alert.alert('Error', 'Failed to save server URL');
  }
};
```

3. **动态版本号**
```typescript
import { version } from '../../../package.json';
// 或使用 expo-constants
import Constants from 'expo-constants';
const version = Constants.manifest?.version ?? '1.0.0';
```

4. **提取 iOS 提示组件**
   - 当前 iOS 平台提示在多处重复
   - 建议提取为 `PlatformNotice` 组件统一处理

5. **添加错误边界**
```typescript
import { ErrorBoundary } from 'react-error-boundary';

<ErrorBoundary fallback={<SettingsErrorFallback />}>
  <SettingsScreen />
</ErrorBoundary>
```

### 测试覆盖

相关测试文件：`ui/mobile/src/__tests__/screens/SettingsScreen.test.tsx`

当前测试覆盖：
- 模块导出验证
- 组件渲染测试
- SERVER/SENSING/ABOUT 区域存在性检查

建议补充：
- 服务器保存流程测试
- WebSocket 重连测试
- 主题切换测试
- 扫描间隔选择测试
- GitHub 链接打开测试
- 平台特定渲染测试

### 性能优化

1. **Selector 优化**
   - 当前使用多个独立 selector，可合并为单个 selector 减少重渲染

2. **Callback 记忆化**
   - `handleSaveUrl`、`handleOpenGitHub` 等可使用 `useCallback` 包装

3. **子组件拆分**
   - `GlowCard` 和 `ScanIntervalPicker` 可提取为独立文件便于复用
