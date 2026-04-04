# ServerUrlInput.tsx 研究文档

## 场景与职责

`ServerUrlInput.tsx` 是 WiFi-DensePose Mobile 应用设置界面中的核心配置组件，负责服务器地址的输入、验证、测试和保存功能。

该组件位于 `ui/mobile/src/screens/SettingsScreen/` 目录下，作为 `SettingsScreen/index.tsx` 的组成部分，属于 SERVER（服务器）配置卡片内的主要交互控件。

### 业务背景
- 应用需要连接后端服务器获取姿态识别数据
- 服务器地址需要支持动态配置以适应不同部署环境
- 提供连接测试功能确保地址可用性
- 支持 HTTP/HTTPS/WebSocket 等多种协议

---

## 功能点目的

### 核心功能
1. **地址输入**：提供文本输入框供用户输入服务器 URL
2. **实时验证**：输入时实时验证 URL 格式合法性
3. **连接测试**：测试与目标服务器的连接延迟
4. **配置保存**：保存验证通过的服务器地址

### 用户交互流程
1. 用户在输入框中输入服务器 URL
2. 组件实时验证 URL 格式，无效时显示错误信息
3. 验证通过后，"Test Connection" 和 "Save" 按钮变为可用
4. 用户点击 "Test Connection" 测试连接，显示延迟或失败信息
5. 用户点击 "Save" 保存配置

---

## 具体技术实现

### 组件接口定义

```typescript
type ServerUrlInputProps = {
  value: string;              // 当前输入值（受控）
  onChange: (value: string) => void;  // 输入变更回调
  onSave: () => void;         // 保存回调
};
```

### 内部状态

```typescript
const [testResult, setTestResult] = useState('');  // 测试结果文本
```

### URL 验证流程

```typescript
const validation = validateServerUrl(value);

// validateServerUrl 实现（位于 @/utils/urlValidator）
function validateServerUrl(url: string): UrlValidationResult {
  // 1. 非空检查
  if (!url || !url.trim()) return { valid: false, error: 'URL must be a non-empty string.' };
  
  // 2. URL 解析
  const parsed = new URL(url);
  
  // 3. 协议白名单检查
  const ALLOWED_PROTOCOLS = new Set(['http:', 'https:', 'ws:', 'wss:']);
  if (!ALLOWED_PROTOCOLS.has(parsed.protocol)) {
    return { valid: false, error: 'URL must use http, https, ws, or wss.' };
  }
  
  // 4. 主机检查
  if (!parsed.host) return { valid: false, error: 'URL must include a host.' };
  
  return { valid: true };
}
```

### 连接测试流程

```typescript
const handleTest = async () => {
  // 1. 前置验证检查
  if (!validation.valid) {
    setTestResult('✗ Invalid URL');
    return;
  }

  // 2. 记录开始时间
  const start = Date.now();
  
  try {
    // 3. 调用 API 服务测试连接
    await apiService.getStatus();
    
    // 4. 计算并显示延迟
    setTestResult(`✓ ${Date.now() - start}ms`);
  } catch {
    // 5. 失败处理
    setTestResult('✗ Failed');
  }
};
```

### 渲染结构

```jsx
<View>
  {/* 标签 */}
  <ThemedText preset="labelMd">Server URL</ThemedText>
  
  {/* 输入框 */}
  <TextInput
    value={value}
    onChangeText={onChange}
    autoCapitalize="none"
    autoCorrect={false}
    placeholder="http://192.168.1.100:8080"
    keyboardType="url"
    style={{ borderColor: validation.valid ? colors.border : colors.danger }}
  />
  
  {/* 验证错误提示 */}
  {!validation.valid && <ThemedText>{validation.error}</ThemedText>}
  
  {/* 测试结果/状态 */}
  <ThemedText>{testResult || 'Ready to test connection'}</ThemedText>
  
  {/* 操作按钮组 */}
  <View style={{ flexDirection: 'row', gap: spacing.sm }}>
    <Pressable onPress={handleTest} disabled={!validation.valid}>
      <ThemedText>Test Connection</ThemedText>
    </Pressable>
    <Pressable onPress={onSave} disabled={!validation.valid}>
      <ThemedText>Save</ThemedText>
    </Pressable>
  </View>
</View>
```

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `ui/mobile/src/screens/SettingsScreen/ServerUrlInput.tsx`
- **大小**: 3,064 bytes
- **导出**: 具名导出 `ServerUrlInput`

### 导入依赖

| 导入路径 | 类型 | 用途 |
|---------|------|------|
| `react` (useState) | React Hook | 测试结果状态管理 |
| `react-native` (Pressable, TextInput, View) | RN 核心组件 | 输入框、按钮、布局 |
| `@/utils/urlValidator` | 工具函数 | URL 格式验证 |
| `@/services/api.service` | 服务 | API 连接测试 |
| `@/components/ThemedText` | 业务组件 | 主题化文本 |
| `@/theme/colors` | 常量 | 颜色系统 |
| `@/theme/spacing` | 常量 | 间距系统 |

### 依赖详细分析

#### urlValidator.ts
```typescript
// 支持的协议白名单
const ALLOWED_PROTOCOLS = new Set(['http:', 'https:', 'ws:', 'wss:']);

export interface UrlValidationResult {
  valid: boolean;
  error?: string;
}
```

#### api.service.ts
```typescript
class ApiService {
  getStatus(): Promise<PoseStatus> {
    return this.get<PoseStatus>(API_POSE_STATUS_PATH);  // GET /api/v1/pose/status
  }
}
```

### 调用方

| 调用文件 | 调用方式 | 上下文 |
|---------|---------|--------|
| `SettingsScreen/index.tsx` | `<ServerUrlInput value={draftUrl} onChange={setDraftUrl} onSave={handleSaveUrl} />` | SERVER 卡片内 |

### 父组件保存处理

```typescript
const handleSaveUrl = () => {
  const newUrl = draftUrl.trim();
  
  // 1. 更新状态存储
  setServerUrl(newUrl);
  
  // 2. 断开现有 WebSocket 连接
  wsService.disconnect();
  
  // 3. 使用新地址重新连接
  wsService.connect(newUrl);
  
  // 4. 更新 API 服务基础 URL
  apiService.setBaseUrl(newUrl);
};
```

---

## 依赖与外部交互

### 验证服务
- **模块**: `@/utils/urlValidator`
- **接口**: `validateServerUrl(url: string): UrlValidationResult`
- **验证规则**:
  1. 非空字符串检查
  2. 标准 URL 格式解析
  3. 协议白名单（http/https/ws/wss）
  4. 主机存在性检查

### API 服务
- **模块**: `@/services/api.service`
- **单例**: `apiService`
- **调用方法**: `getStatus()`
- **超时设置**: 5000ms（axios 配置）
- **重试策略**: 失败自动重试 2 次

### 主题系统
- 输入框边框颜色根据验证状态动态变化
- 错误状态使用 `colors.danger` (#FF4757)
- 正常状态使用 `colors.border` (#1E293B)
- 按钮背景色根据可用状态变化

### React Native API
- `TextInput` 配置：
  - `autoCapitalize="none"`: 禁用自动大写
  - `autoCorrect={false}`: 禁用自动纠正
  - `keyboardType="url"`: URL 专用键盘
  - `placeholderTextColor`: 占位符颜色

---

## 风险、边界与改进建议

### 已知限制

1. **测试结果无超时提示**
   - 测试连接时无明确的 loading 状态
   - 用户可能重复点击测试按钮
   - 建议：添加 `isTesting` 状态，测试期间禁用按钮并显示 spinner

2. **测试与保存分离**
   - 用户可以保存未测试的 URL
   - 建议：可选地在保存前强制要求测试通过

3. **错误信息不够详细**
   - 连接失败仅显示 "✗ Failed"
   - 无法区分网络错误、超时、服务器错误
   - 建议：细化错误分类（timeout/refused/unknown）

### 潜在风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| 无防抖处理 | 中 | 快速输入时频繁触发验证，可能影响性能 |
| 测试无取消机制 | 中 | 组件卸载时未取消进行中的请求 |
| 硬编码超时 | 低 | 5秒超时可能不适用于所有网络环境 |
| 无历史记录 | 低 | 用户无法快速选择之前使用过的地址 |

### 改进建议

1. **添加请求取消机制**
```typescript
const handleTest = async () => {
  const abortController = new AbortController();
  // 保存 controller 用于取消
  // 组件卸载时调用 abortController.abort()
};
```

2. **添加加载状态**
```typescript
const [isTesting, setIsTesting] = useState(false);

const handleTest = async () => {
  setIsTesting(true);
  try {
    await apiService.getStatus();
  } finally {
    setIsTesting(false);
  }
};
```

3. **输入防抖**
```typescript
import { useDebouncedCallback } from 'use-debounce';

const debouncedValidate = useDebouncedCallback((value) => {
  setValidation(validateServerUrl(value));
}, 300);
```

4. **增强错误处理**
```typescript
try {
  await apiService.getStatus();
} catch (error) {
  if (error.code === 'ECONNABORTED') {
    setTestResult('✗ Timeout');
  } else if (error.code === 'ECONNREFUSED') {
    setTestResult('✗ Connection refused');
  } else {
    setTestResult('✗ Failed');
  }
}
```

### 测试覆盖

相关测试文件：
- `ui/mobile/src/__tests__/screens/SettingsScreen.test.tsx`
- `ui/mobile/src/__tests__/utils/urlValidator.test.ts`
- `ui/mobile/src/__tests__/services/api.service.test.ts`

当前测试覆盖：
- URL 验证的各种边界情况（空值、无效协议、格式错误等）
- API 服务的请求/重试逻辑

建议补充：
- 组件交互测试（输入、测试按钮、保存按钮）
- 加载状态测试
- 错误边界测试
