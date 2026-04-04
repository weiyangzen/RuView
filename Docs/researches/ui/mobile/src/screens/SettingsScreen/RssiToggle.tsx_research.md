# RssiToggle.tsx 研究文档

## 场景与职责

`RssiToggle.tsx` 是 WiFi-DensePose Mobile 应用设置界面中的一个子组件，专门用于控制 RSSI（Received Signal Strength Indicator，接收信号强度指示）扫描功能的开关状态。

该组件位于 `ui/mobile/src/screens/SettingsScreen/` 目录下，作为 `SettingsScreen/index.tsx` 的组成部分，属于 SENSING（感知）配置卡片内的功能控件。

### 业务背景
- RSSI 扫描用于从 Android 设备扫描附近的 Wi-Fi 信号
- 该功能在 iOS 平台存在限制，当前版本使用 stub 数据
- 用户可通过此开关启用/禁用 RSSI 扫描功能

---

## 功能点目的

### 核心功能
1. **状态展示**：显示当前 RSSI 扫描功能的启用/禁用状态
2. **状态切换**：提供开关控件让用户切换 RSSI 扫描状态
3. **平台提示**：在 iOS 平台上显示功能限制提示

### 用户交互流程
1. 用户查看当前 RSSI 扫描状态（开关位置）
2. 用户点击 Switch 组件切换状态
3. 组件通过 `onChange` 回调通知父组件状态变更
4. iOS 用户会看到额外的平台限制提示文本

---

## 具体技术实现

### 组件接口定义

```typescript
type RssiToggleProps = {
  enabled: boolean;           // 当前开关状态
  onChange: (value: boolean) => void;  // 状态变更回调
};
```

### 关键渲染结构

```jsx
<View>
  {/* 主行：标题 + 开关 */}
  <View style={{ flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center' }}>
    <View style={{ flex: 1 }}>
      <ThemedText preset="bodyMd">RSSI Scan</ThemedText>
      <ThemedText preset="bodySm" style={{ color: colors.textSecondary }}>
        Scan for nearby Wi-Fi signals from Android devices
      </ThemedText>
    </View>
    <Switch
      value={enabled}
      onValueChange={onChange}
      trackColor={{ true: colors.accent, false: colors.surfaceAlt }}
      thumbColor={colors.textPrimary}
    />
  </View>

  {/* iOS 平台限制提示 */}
  {Platform.OS === 'ios' && (
    <ThemedText preset="bodySm" style={{ color: colors.textSecondary, marginTop: spacing.xs }}>
      iOS: RSSI scan is currently limited — using stub data.
    </ThemedText>
  )}
</View>
```

### 样式系统

| 样式属性 | 值 | 说明 |
|---------|-----|------|
| 标题字体 | `bodyMd` (14px, 400 weight) | 主标题 |
| 描述字体 | `bodySm` (12px, 400 weight) | 副标题描述 |
| 描述颜色 | `colors.textSecondary` (#94A3B8) | 次要文本色 |
| 开关开启轨道 | `colors.accent` (#32B8C6) | 主题强调色 |
| 开关关闭轨道 | `colors.surfaceAlt` (#1A2233) | 深色表面色 |
| 开关滑块 | `colors.textPrimary` (#E2E8F0) | 主文本色 |

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `ui/mobile/src/screens/SettingsScreen/RssiToggle.tsx`
- **大小**: 1,224 bytes
- **导出**: 具名导出 `RssiToggle`

### 导入依赖

| 导入路径 | 类型 | 用途 |
|---------|------|------|
| `react-native` (Platform, Switch, View) | RN 核心组件 | 平台判断、开关控件、布局容器 |
| `@/components/ThemedText` | 业务组件 | 主题化文本渲染 |
| `@/theme/colors` | 常量 | 颜色系统 |
| `@/theme/spacing` | 常量 | 间距系统 |

### 调用方

| 调用文件 | 调用方式 | 上下文 |
|---------|---------|--------|
| `SettingsScreen/index.tsx` | `<RssiToggle enabled={rssiScanEnabled} onChange={setRssiScanEnabled} />` | SENSING 卡片内 |

### 状态管理链

```
RssiToggle (UI 组件)
    ↓ onChange 回调
SettingsScreen/index.tsx
    ↓ setRssiScanEnabled
useSettingsStore (Zustand store)
    ↓ persist middleware
AsyncStorage (本地持久化)
```

---

## 依赖与外部交互

### 主题系统
- 使用 `@/theme/colors` 获取配色方案
- 使用 `@/theme/spacing` 获取间距常量
- 通过 `ThemedText` 组件确保文本样式一致性

### React Native 平台 API
- `Platform.OS`: 检测当前运行平台（ios/android）
- `Switch`: 跨平台开关组件
  - `trackColor`: 轨道颜色（true/false 状态）
  - `thumbColor`: 滑块颜色
  - `value`: 当前状态
  - `onValueChange`: 变更回调

### 父组件契约
- 父组件通过 props 传递状态和控制回调
- 采用受控组件模式，状态由父组件管理
- 无内部状态，纯展示组件

---

## 风险、边界与改进建议

### 已知限制

1. **iOS 平台功能受限**
   - 当前实现仅显示提示文本，无实际功能降级处理
   - 建议：考虑在 iOS 上禁用开关或添加更明显的视觉提示

2. **无障碍支持缺失**
   - Switch 组件未配置 `accessibilityLabel` 和 `accessibilityHint`
   - 建议：添加无障碍属性提升屏幕阅读器体验

3. **无加载/处理状态**
   - 切换后无视觉反馈表示操作生效
   - 建议：如 RSSI 扫描启动需要耗时，可添加 loading 状态

### 潜在风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| 平台检测硬编码 | 低 | 仅检测 `ios`，其他平台（如 web、macos）行为未定义 |
| 颜色硬编码 | 低 | 背景色 `#0D1117` 在 ThemePicker 中硬编码，此处未使用但需关注一致性 |
| 无错误处理 | 中 | onChange 回调异常未被捕获 |

### 改进建议

1. **增强无障碍支持**
```tsx
<Switch
  value={enabled}
  onValueChange={onChange}
  trackColor={{ true: colors.accent, false: colors.surfaceAlt }}
  thumbColor={colors.textPrimary}
  accessibilityLabel="RSSI Scan Toggle"
  accessibilityHint="Double tap to toggle Wi-Fi signal scanning"
  accessibilityState={{ checked: enabled }}
/>
```

2. **统一平台提示样式**
   - 当前 iOS 提示与 Android 描述样式不一致
   - 建议提取为统一的 `PlatformNotice` 组件

3. **添加切换确认（可选）**
   - 如 RSSI 扫描涉及敏感权限，可添加确认对话框

### 测试覆盖

相关测试文件：`ui/mobile/src/__tests__/screens/SettingsScreen.test.tsx`

当前测试主要验证组件渲染，建议补充：
- 开关切换回调测试
- iOS 平台提示显示测试
- 无障碍属性测试
