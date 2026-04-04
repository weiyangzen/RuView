# SettingsScreen.test.tsx 研究文档

## 场景与职责

`SettingsScreen.test.tsx` 是 WiFi-DensePose Mobile 应用中 **SettingsScreen（设置屏幕）** 的单元测试文件。该屏幕是应用的配置中心，提供以下功能：

- **服务器配置**: 设置后端 WebSocket/API 服务器地址
- **感知设置**: RSSI 扫描开关、扫描间隔配置
- **外观设置**: 主题模式切换（Light/Dark/System）
- **应用信息**: 版本号、GitHub 链接、WebSocket 路径显示

SettingsScreen 是用户自定义应用行为和连接参数的核心界面，直接影响数据连接、感知功能和用户体验。

## 功能点目的

### 1. 模块导出验证
- 验证 `SettingsScreen` 命名导出和默认导出的正确性
- 确保组件符合模块接口规范

### 2. 渲染稳定性验证
- 验证组件在 ThemeProvider 上下文中正常渲染
- 确保所有配置区块正确显示

### 3. 配置区块验证
- **SERVER 区块**: 服务器 URL 输入和连接测试
- **SENSING 区块**: RSSI 扫描和扫描间隔设置
- **ABOUT 区块**: 版本信息和 WebSocket 路径

### 4. 状态初始化验证
- 验证 `useSettingsStore` 的初始状态设置
- 确保测试环境状态隔离

## 具体技术实现

### 测试框架与工具
- **测试框架**: Jest + React Native Testing Library
- **渲染 API**: `render()`, `screen.getByText()`
- **状态管理**: Zustand store 的 `setState` 方法

### Mock 策略详解

#### 1. WebSocket 服务 Mock
```typescript
jest.mock('@/services/ws.service', () => ({
  wsService: {
    connect: jest.fn(),
    disconnect: jest.fn(),
    subscribe: jest.fn(() => jest.fn()),
    getStatus: jest.fn(() => 'disconnected'),
  },
}));
```
- **目的**: 隔离网络连接，避免测试时建立真实 WebSocket
- **返回值**: 
  - `subscribe` 返回取消订阅函数（符合实际接口）
  - `getStatus` 返回 'disconnected' 模拟初始状态

#### 2. API 服务 Mock
```typescript
jest.mock('@/services/api.service', () => ({
  apiService: {
    setBaseUrl: jest.fn(),
    get: jest.fn(),
    post: jest.fn(),
    getStatus: jest.fn(),
  },
}));
```
- **目的**: 隔离 HTTP API 调用
- **方法**: 覆盖设置 URL 和状态检查所需的方法

### 测试状态初始化
```typescript
beforeEach(() => {
  useSettingsStore.setState({
    serverUrl: 'http://localhost:3000',
    rssiScanEnabled: false,
    theme: 'system',
    alertSoundEnabled: true,
  });
});
```
- 每个测试用例前重置 store 状态
- 确保测试隔离性
- 使用典型配置值作为初始状态

### 被测组件架构

#### SettingsScreen 组件 (`ui/mobile/src/screens/SettingsScreen/index.tsx`)
```typescript
export const SettingsScreen = () => {
  // 1. 从 Zustand store 读取状态
  const serverUrl = useSettingsStore((state) => state.serverUrl);
  const rssiScanEnabled = useSettingsStore((state) => state.rssiScanEnabled);
  const theme = useSettingsStore((state) => state.theme);
  
  // 2. 获取状态更新函数
  const setServerUrl = useSettingsStore((state) => state.setServerUrl);
  const setRssiScanEnabled = useSettingsStore((state) => state.setRssiScanEnabled);
  const setTheme = useSettingsStore((state) => state.setTheme);
  
  // 3. 本地状态管理
  const [draftUrl, setDraftUrl] = useState(serverUrl);
  const [scanInterval, setScanInterval] = useState(2);
  
  // 4. 保存 URL 处理
  const handleSaveUrl = () => {
    const newUrl = draftUrl.trim();
    setServerUrl(newUrl);
    wsService.disconnect();
    wsService.connect(newUrl);
    apiService.setBaseUrl(newUrl);
  };
  
  return (
    <ThemedView>
      <ScrollView>
        <GlowCard title="SERVER">
          <ServerUrlInput value={draftUrl} onChange={setDraftUrl} onSave={handleSaveUrl} />
        </GlowCard>
        
        <GlowCard title="SENSING">
          <RssiToggle enabled={rssiScanEnabled} onChange={setRssiScanEnabled} />
          <ScanIntervalPicker value={scanInterval} onChange={setScanInterval} />
        </GlowCard>
        
        <GlowCard title="APPEARANCE">
          <ThemePicker value={theme} onChange={setTheme} />
        </GlowCard>
        
        <GlowCard title="ABOUT">
          <ThemedText>WiFi-DensePose Mobile v1.0.0</ThemedText>
          <ThemedText onPress={handleOpenGitHub}>View on GitHub</ThemedText>
          <ThemedText>WebSocket: {WS_PATH}</ThemedText>
        </GlowCard>
      </ScrollView>
    </ThemedView>
  );
};
```

### 子组件结构

#### GlowCard 组件（内联）
```typescript
type GlowCardProps = { title: string; children: React.ReactNode };
const GlowCard = ({ title, children }: GlowCardProps) => (
  <View style={{
    backgroundColor: '#0F141E',
    borderRadius: 14,
    borderWidth: 1,
    borderColor: `${colors.accent}35`,  // 35 = 21% 透明度
    padding: spacing.md,
    marginBottom: spacing.md,
  }}>
    <ThemedText preset="labelMd">{title}</ThemedText>
    {children}
  </View>
);
```
- 统一的卡片容器样式
- 半透明边框色（hex + alpha）

#### ScanIntervalPicker 组件（内联）
```typescript
const ScanIntervalPicker = ({ value, onChange }: { value: number; onChange: (v: number) => void }) => {
  const options = [1, 2, 5]; // 秒
  return (
    <View style={{ flexDirection: 'row', gap: spacing.sm }}>
      {options.map((interval) => (
        <Pressable
          key={interval}
          onPress={() => onChange(interval)}
          style={{
            flex: 1,
            borderWidth: 1,
            borderColor: isActive ? colors.accent : colors.border,
            backgroundColor: isActive ? `${colors.accent}20` : colors.surface,
          }}
        >
          <ThemedText>{interval}s</ThemedText>
        </Pressable>
      ))}
    </View>
  );
};
```
- 1s / 2s / 5s 三档扫描间隔
- 视觉反馈：激活状态高亮

### 状态管理

#### SettingsStore (`ui/mobile/src/stores/settingsStore.ts`)
```typescript
export interface SettingsState {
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

- **持久化**: 使用 Zustand `persist` 中间件 + AsyncStorage
- **存储键**: `'wifi-densepose-settings'`

## 关键代码路径与文件引用

### 测试文件
- **路径**: `ui/mobile/src/__tests__/screens/SettingsScreen.test.tsx`
- **大小**: 85 行

### 被测组件
- **主组件**: `ui/mobile/src/screens/SettingsScreen/index.tsx` (170 行)
- **子组件**:
  - `ui/mobile/src/screens/SettingsScreen/ServerUrlInput.tsx` (102 行)
  - `ui/mobile/src/screens/SettingsScreen/RssiToggle.tsx` (36 行)
  - `ui/mobile/src/screens/SettingsScreen/ThemePicker.tsx` (47 行)

### 状态管理
- `ui/mobile/src/stores/settingsStore.ts` (47 行)

### 依赖服务
- `ui/mobile/src/services/ws.service.ts` - WebSocket 连接管理
- `ui/mobile/src/services/api.service.ts` - HTTP API 客户端

### 依赖工具
- `ui/mobile/src/utils/urlValidator.ts` - URL 格式验证

### 常量
- `ui/mobile/src/constants/websocket.ts` - `WS_PATH` 常量

## 依赖与外部交互

### 组件依赖树
```
SettingsScreen
├── useSettingsStore (Zustand + AsyncStorage)
├── ServerUrlInput Component
│   ├── validateServerUrl (util)
│   ├── apiService.getStatus (async)
│   └── TextInput (RN)
├── RssiToggle Component
│   └── Switch (RN)
├── ThemePicker Component
│   └── Pressable (RN)
├── wsService
│   ├── disconnect()
│   └── connect(url)
├── apiService
│   └── setBaseUrl(url)
└── Linking (RN)
    └── openURL()
```

### 配置保存流程
```
用户输入 URL
    ↓
点击 Save 按钮
    ↓
handleSaveUrl()
    ├── setServerUrl(newUrl)     → SettingsStore (持久化)
    ├── wsService.disconnect()   → 断开现有连接
    ├── wsService.connect(newUrl) → 建立新连接
    └── apiService.setBaseUrl(newUrl) → 更新 API 基地址
```

### 数据持久化
```
SettingsScreen
    ↓ useSettingsStore
Zustand Store
    ↓ persist middleware
AsyncStorage
    ↓ (key: 'wifi-densepose-settings')
本地存储
```

## 风险、边界与改进建议

### 当前风险

1. **交互测试缺失**
   - 未测试 URL 输入和保存流程
   - 未测试连接测试按钮（Test Connection）
   - 未测试 RSSI 开关切换
   - 未测试主题选择器
   - 未测试扫描间隔选择

2. **异步操作未验证**
   - `apiService.getStatus()` 调用未 mock 返回值
   - 连接测试的成功/失败场景未覆盖
   - `wsService.connect()` 的异步行为未验证

3. **验证逻辑未测试**
   - `validateServerUrl` 的各种边界情况
   - 无效 URL 的错误提示显示

### 边界情况

1. **URL 输入边界**
   - 空字符串处理
   - 无效 URL 格式（如 "not-a-url"）
   - 包含空格的 URL
   - 超长 URL

2. **网络边界**
   - 服务器不可达时的连接测试
   - 超时处理
   - 快速切换 URL 的竞态条件

3. **平台差异**
   - iOS RSSI 扫描限制提示
   - 不同平台的 Linking 行为

### 改进建议

1. **添加交互测试**
```typescript
// 建议添加
it('updates server URL when save is pressed', () => {
  const { getByPlaceholderText, getByText } = render(
    <ThemeProvider><SettingsScreen /></ThemeProvider>
  );
  
  const input = getByPlaceholderText('http://192.168.1.100:8080');
  fireEvent.changeText(input, 'http://192.168.1.50:8080');
  
  const saveButton = getByText('Save');
  fireEvent.press(saveButton);
  
  expect(useSettingsStore.getState().serverUrl).toBe('http://192.168.1.50:8080');
  expect(wsService.disconnect).toHaveBeenCalled();
  expect(wsService.connect).toHaveBeenCalledWith('http://192.168.1.50:8080');
});

it('tests connection and shows latency', async () => {
  (apiService.getStatus as jest.Mock).mockResolvedValue({ ok: true });
  
  const { getByText } = render(/* ... */);
  fireEvent.press(getByText('Test Connection'));
  
  await waitFor(() => {
    expect(getByText(/✓ \d+ms/)).toBeTruthy();
  });
});
```

2. **添加验证测试**
```typescript
// 建议添加
it('shows validation error for invalid URL', () => {
  const { getByPlaceholderText, getByText } = render(/* ... */);
  
  const input = getByPlaceholderText('http://192.168.1.100:8080');
  fireEvent.changeText(input, 'invalid-url');
  
  expect(getByText(/Invalid URL/)).toBeTruthy();
});
```

3. **添加状态切换测试**
```typescript
// 建议添加
it('toggles RSSI scan switch', () => {
  const { getByTestId } = render(/* ... */);
  
  const switch = getByTestId('rssi-toggle');
  fireEvent(switch, 'valueChange', true);
  
  expect(useSettingsStore.getState().rssiScanEnabled).toBe(true);
});

it('changes theme selection', () => {
  const { getByText } = render(/* ... */);
  
  fireEvent.press(getByText('DARK'));
  expect(useSettingsStore.getState().theme).toBe('dark');
});
```

4. **边界测试建议**
```typescript
// 建议添加
it('handles empty URL gracefully', () => {
  // 测试空 URL 的保存行为
});

it('handles rapid URL changes', () => {
  // 测试快速切换 URL 不会导致竞态问题
});
```

5. **可访问性测试**
```typescript
// 建议添加
it('has proper accessibility labels', () => {
  const { getByA11yLabel } = render(/* ... */);
  
  expect(getByA11yLabel('Server URL input')).toBeTruthy();
  expect(getByA11yLabel('RSSI scan toggle')).toBeTruthy();
});
```

6. **性能考虑**
   - `handleSaveUrl` 每次保存都断开/重连 WebSocket
   - 建议添加防抖（debounce）避免频繁切换
   - 考虑在 URL 真正变化时才执行重连
