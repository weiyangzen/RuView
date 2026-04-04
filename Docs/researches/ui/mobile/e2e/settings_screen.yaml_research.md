# settings_screen.yaml 研究文档

## 文件基本信息

- **文件路径**: `ui/mobile/e2e/settings_screen.yaml`
- **文件类型**: Maestro E2E 测试配置（占位符）
- **关联目录**: `ui/mobile/src/screens/SettingsScreen/`

---

## 场景与职责

`settings_screen.yaml` 是 Maestro 移动 E2E 测试框架的测试用例占位文件，用于定义 **SettingsScreen（设置屏幕）** 的端到端测试流程。

### SettingsScreen 屏幕职责

SettingsScreen 是 WiFi-DensePose 移动应用的配置中心，负责：

1. **服务器配置**：WebSocket 服务器地址的设置与切换
2. **感知设置**：RSSI 扫描开关和扫描间隔配置
3. **外观设置**：主题模式（浅色/深色/系统）切换
4. **应用信息**：版本信息、GitHub 链接、WebSocket 路径显示
5. **连接管理**：保存设置时自动重连 WebSocket

---

## 功能点目的

### 1. 服务器配置

**目的**：允许用户自定义后端服务器地址

**功能**：
- 服务器 URL 输入框（带保存按钮）
- 保存时自动断开并重新连接 WebSocket
- 默认地址：`http://localhost:3000`

**连接流程**：
```
用户输入新 URL -> 点击 Save
    │
    ▼
settingsStore.setServerUrl(newUrl)
    │
    ▼
wsService.disconnect()
wsService.connect(newUrl)
apiService.setBaseUrl(newUrl)
```

### 2. RSSI 扫描设置

**目的**：控制设备 WiFi RSSI 扫描功能

**功能**：
- RSSI 扫描开关（Toggle）
- 扫描间隔选择（1s / 2s / 5s）
- iOS 平台特殊提示（使用 stubbed telemetry）

**平台差异**：
| 平台 | RSSI 扫描实现 | 状态 |
|------|--------------|------|
| Android | `react-native-wifi-reborn` | 完整支持 |
| iOS | stubbed telemetry | 当前版本受限 |
| Web | 浏览器 API 或模拟 | 受限 |

### 3. 主题设置

**目的**：支持用户个性化界面外观

**选项**：
- `light` - 浅色模式
- `dark` - 深色模式
- `system` - 跟随系统设置（默认）

### 4. 应用信息展示

**目的**：提供应用元数据和外部链接

**显示内容**：
- 应用名称和版本：`WiFi-DensePose Mobile v1.0.0`
- GitHub 链接（可点击跳转）
- WebSocket 路径：`/api/v1/stream/pose`
- 分诊优先级映射说明

---

## 具体技术实现

### 组件架构

```
SettingsScreen
├── GlowCard (SERVER)
│   └── ServerUrlInput
│       ├── TextInput (URL 输入)
│       └── Save 按钮
├── GlowCard (SENSING)
│   ├── RssiToggle (开关)
│   ├── ScanIntervalPicker (1s/2s/5s)
│   └── iOS 提示文本
├── GlowCard (APPEARANCE)
│   └── ThemePicker (light/dark/system)
└── GlowCard (ABOUT)
    ├── 版本信息
    ├── GitHub 链接
    ├── WebSocket 路径
    └── 分诊映射说明
```

### 状态管理

**settingsStore.ts**:
```typescript
export interface SettingsState {
  serverUrl: string;              // 服务器地址
  rssiScanEnabled: boolean;       // RSSI 扫描开关
  theme: Theme;                   // 主题设置
  alertSoundEnabled: boolean;     // 警报声音开关
  
  setServerUrl: (url: string) => void;
  setRssiScanEnabled: (value: boolean) => void;
  setTheme: (theme: Theme) => void;
  setAlertSoundEnabled: (value: boolean) => void;
}

export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      serverUrl: 'http://localhost:3000',
      rssiScanEnabled: false,
      theme: 'system',
      alertSoundEnabled: true,
      setServerUrl: (url) => set({ serverUrl: url }),
      setRssiScanEnabled: (value) => set({ rssiScanEnabled: value }),
      setTheme: (theme) => set({ theme }),
      setAlertSoundEnabled: (value) => set({ alertSoundEnabled: value }),
    }),
    {
      name: 'wifi-densepose-settings',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

### 服务器 URL 保存逻辑

**SettingsScreen/index.tsx**:
```typescript
export const SettingsScreen = () => {
  const serverUrl = useSettingsStore((state) => state.serverUrl);
  const setServerUrl = useSettingsStore((state) => state.setServerUrl);
  
  const [draftUrl, setDraftUrl] = useState(serverUrl);
  
  // 同步 draftUrl 与 store 中的值
  useEffect(() => {
    setDraftUrl(serverUrl);
  }, [serverUrl]);
  
  const handleSaveUrl = () => {
    const newUrl = draftUrl.trim();
    setServerUrl(newUrl);
    
    // 断开现有连接
    wsService.disconnect();
    
    // 使用新地址重新连接
    wsService.connect(newUrl);
    
    // 更新 API 服务基础地址
    apiService.setBaseUrl(newUrl);
  };
  
  // ...
};
```

### 扫描间隔选择器

**ScanIntervalPicker 组件**:
```typescript
const ScanIntervalPicker = ({ value, onChange }) => {
  const options = [1, 2, 5];  // 秒
  
  return (
    <View style={{ flexDirection: 'row', gap: spacing.sm }}>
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
            }}
          >
            <ThemedText>{interval}s</ThemedText>
          </Pressable>
        );
      })}
    </View>
  );
};
```

### 主题选择器

**ThemePicker.tsx**:
```typescript
export const ThemePicker = ({ value, onChange }) => {
  const options: { label: string; value: Theme }[] = [
    { label: 'Light', value: 'light' },
    { label: 'Dark', value: 'dark' },
    { label: 'System', value: 'system' },
  ];
  
  return (
    <View style={{ flexDirection: 'row', gap: spacing.sm }}>
      {options.map((option) => (
        <Pressable
          key={option.value}
          onPress={() => onChange(option.value)}
          style={{
            flex: 1,
            borderWidth: 1,
            borderColor: value === option.value ? colors.accent : colors.border,
            backgroundColor: value === option.value ? `${colors.accent}20` : colors.surface,
          }}
        >
          <ThemedText>{option.label}</ThemedText>
        </Pressable>
      ))}
    </View>
  );
};
```

### RSSI 切换组件

**RssiToggle.tsx**:
```typescript
export const RssiToggle = ({ enabled, onChange }) => {
  return (
    <View style={{ flexDirection: 'row', alignItems: 'center', justifyContent: 'space-between' }}>
      <ThemedText>Enable RSSI Scan</ThemedText>
      <Switch
        value={enabled}
        onValueChange={onChange}
        trackColor={{ false: colors.surfaceAlt, true: colors.accent }}
      />
    </View>
  );
};
```

### GlowCard 容器组件

**GlowCard（内联定义）**:
```typescript
const GlowCard = ({ title, children }) => {
  return (
    <View
      style={{
        backgroundColor: '#0F141E',
        borderRadius: 14,
        borderWidth: 1,
        borderColor: `${colors.accent}35`,  // 35 = 21% 透明度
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
};
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `ui/mobile/src/screens/SettingsScreen/index.tsx` | SettingsScreen 主组件 |
| `ui/mobile/src/screens/SettingsScreen/ServerUrlInput.tsx` | 服务器 URL 输入组件 |
| `ui/mobile/src/screens/SettingsScreen/RssiToggle.tsx` | RSSI 开关组件 |
| `ui/mobile/src/screens/SettingsScreen/ThemePicker.tsx` | 主题选择组件 |
| `ui/mobile/src/stores/settingsStore.ts` | 设置状态管理（持久化） |
| `ui/mobile/src/services/ws.service.ts` | WebSocket 服务 |
| `ui/mobile/src/services/api.service.ts` | API 服务 |

### 类型定义

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/stores/settingsStore.ts` | Theme 类型定义 |

### 常量

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/constants/websocket.ts` | WS_PATH = '/api/v1/stream/pose' |

---

## 依赖与外部交互

### 外部依赖

```json
{
  "@react-native-async-storage/async-storage": "本地持久化存储",
  "zustand": "状态管理",
  "react-native": "Switch、Linking 等组件"
}
```

### 服务交互

**保存服务器 URL 时的交互**：
```
SettingsScreen
    │
    ├──> settingsStore.setServerUrl(url)
    │       └─> AsyncStorage 持久化
    │
    ├──> wsService.disconnect()
    │       └─> 关闭现有 WebSocket
    │
    ├──> wsService.connect(newUrl)
    │       └─> 建立新 WebSocket 连接
    │
    └──> apiService.setBaseUrl(newUrl)
            └─> 更新 REST API 基础地址
```

### 跨平台 RSSI 服务

**服务实现文件**：
| 平台 | 文件路径 | 实现方式 |
|------|----------|----------|
| Android | `ui/mobile/src/services/rssi.service.android.ts` | `react-native-wifi-reborn` |
| iOS | `ui/mobile/src/services/rssi.service.ios.ts` | Stubbed / CoreWLAN |
| Web | `ui/mobile/src/services/rssi.service.web.ts` | 浏览器 API / 模拟 |
| 默认 | `ui/mobile/src/services/rssi.service.ts` | 类型定义与工厂 |

---

## 风险、边界与改进建议

### 已知风险

1. **无效 URL 处理**
   - 风险：用户可能输入格式错误的 URL
   - 当前行为：直接尝试连接，失败进入模拟模式
   - 改进：添加 URL 格式验证

2. **连接中断期间保存**
   - 风险：保存时断开连接可能导致短暂的数据丢失
   - 缓解：Zustand 状态保持，重连后恢复

3. **扫描间隔与实际行为不一致**
   - 风险：UI 显示 2s 间隔，但实际扫描可能不同
   - 原因：RSSI 服务实现可能未完全遵循设置
   - 改进：确保设置与实现同步

### 边界条件

| 场景 | 当前行为 | 建议改进 |
|------|----------|----------|
| URL 为空字符串 | 进入模拟模式 | 添加确认提示 |
| URL 格式错误 | 连接失败，进入模拟 | 添加格式验证和错误提示 |
| 保存相同 URL | 仍执行断开/重连 | 添加比较逻辑，避免不必要重连 |
| 快速连续保存 | 可能产生竞态条件 | 添加防抖或加载状态 |

### 改进建议

1. **E2E 测试完善**
   - 当前 `settings_screen.yaml` 为空占位符
   - 建议添加测试流程：
     ```yaml
     appId: com.wifidensepose.mobile
     ---
     - launchApp
     - tapOn: "Settings"
     
     # 测试1: 修改服务器地址
     - tapOn: "Server URL"
     - inputText: "http://192.168.1.100:3000"
     - tapOn: "Save"
     - assertVisible: "Connecting..."
     
     # 测试2: 切换 RSSI 扫描
     - tapOn: "Enable RSSI Scan"
     - assertVisible: "Scan interval"
     
     # 测试3: 切换主题
     - tapOn: "Dark"
     - assertVisible: "Dark mode active"
     
     # 测试4: 验证持久化
     - terminateApp
     - launchApp
     - tapOn: "Settings"
     - assertVisible: "http://192.168.1.100:3000"
     ```

2. **URL 验证**
   ```typescript
   const handleSaveUrl = () => {
     const newUrl = draftUrl.trim();
     
     // 添加 URL 验证
     try {
       new URL(newUrl);
     } catch {
       Alert.alert('Invalid URL', 'Please enter a valid server URL');
       return;
     }
     
     // 避免不必要的重连
     if (newUrl === serverUrl) return;
     
     setServerUrl(newUrl);
     wsService.disconnect();
     wsService.connect(newUrl);
     apiService.setBaseUrl(newUrl);
   };
   ```

3. **加载状态指示**
   - 保存 URL 时显示加载指示器
   - 连接成功/失败时显示 Toast 提示

4. **测试连接按钮**
   - 添加"Test Connection"按钮
   - 在不保存的情况下验证服务器可达性

5. **扫描间隔持久化**
   - 当前 `scanInterval` 是本地 state，未持久化
   - 建议添加到 settingsStore
   ```typescript
   interface SettingsState {
     // ...
     scanInterval: number;  // 新增
     setScanInterval: (value: number) => void;
   }
   ```

6. **RSSI 权限处理**
   - 开启 RSSI 扫描时检查权限
   - 未授权时引导用户开启

7. **主题实时切换**
   - 当前主题切换可能需要重启生效
   - 改进：使用 ThemeContext 实现实时切换
