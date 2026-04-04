# urlValidator.ts 研究文档

## 场景与职责

`urlValidator.ts` 是 WiFi-DensePose 移动端 UI 的 URL 验证工具模块，负责验证用户输入的服务器地址是否合法。该模块在应用设置界面中发挥关键作用，确保用户配置的 WebSocket/HTTP 服务器地址格式正确、协议安全，防止因无效 URL 导致的连接失败或安全风险。

主要应用场景：
- **ServerUrlInput 组件**：实时验证用户输入的服务器 URL，提供即时反馈
- **连接测试**：在测试连接前验证 URL 格式，避免无效请求
- **安全控制**：限制允许的协议类型，防止危险协议（如 file://, ftp://）

## 功能点目的

### `validateServerUrl(url: string): UrlValidationResult`

验证服务器 URL 的合法性，返回验证结果对象。

**验证规则**：
1. **非空检查**：URL 必须是非空字符串
2. **协议白名单**：只允许 `http:`, `https:`, `ws:`, `wss:` 协议
3. **主机存在**：URL 必须包含主机名
4. **格式正确**：必须符合 URL 规范（通过 `URL` 构造函数解析）

**返回类型**：
```typescript
export interface UrlValidationResult {
  valid: boolean;      // 验证是否通过
  error?: string;      // 错误信息（验证失败时）
}
```

**错误信息**：
- `"URL must be a non-empty string."` - 输入为空
- `"URL must use http, https, ws, or wss."` - 协议不在白名单
- `"URL must include a host."` - 缺少主机名
- `"Invalid URL format."` - URL 格式错误

## 具体技术实现

### 核心算法

```typescript
const ALLOWED_PROTOCOLS = new Set(['http:', 'https:', 'ws:', 'wss:']);

export interface UrlValidationResult {
  valid: boolean;
  error?: string;
}

export function validateServerUrl(url: string): UrlValidationResult {
  // 1. 类型和空值检查
  if (typeof url !== 'string' || !url.trim()) {
    return { valid: false, error: 'URL must be a non-empty string.' };
  }

  try {
    // 2. 使用原生 URL API 解析
    const parsed = new URL(url);
    
    // 3. 协议白名单检查
    if (!ALLOWED_PROTOCOLS.has(parsed.protocol)) {
      return { valid: false, error: 'URL must use http, https, ws, or wss.' };
    }
    
    // 4. 主机存在性检查
    if (!parsed.host) {
      return { valid: false, error: 'URL must include a host.' };
    }
    
    return { valid: true };
  } catch {
    // 5. URL 解析失败
    return { valid: false, error: 'Invalid URL format.' };
  }
}
```

### 实现特点

1. **使用原生 URL API**：利用浏览器/Node.js 内置的 `URL` 构造函数进行解析，无需额外依赖
2. **Set 结构白名单**：使用 `Set` 存储允许的协议，O(1) 查找效率
3. **防御式编程**：处理 `null`, `undefined`, 非字符串类型等边界情况
4. **清晰错误信息**：为每种验证失败情况提供具体的错误信息
5. **无副作用**：纯函数，不修改输入，不依赖外部状态

### 协议白名单设计

| 协议 | 用途 | 安全级别 |
|------|------|----------|
| `http:` | 明文 HTTP 通信 | ⚠️ 不安全（开发环境可用） |
| `https:` | 加密 HTTPS 通信 | ✅ 安全 |
| `ws:` | 明文 WebSocket | ⚠️ 不安全（开发环境可用） |
| `wss:` | 加密 WebSocket | ✅ 安全 |

**被禁止的协议**：
- `file:` - 本地文件访问，安全风险
- `ftp:` - 文件传输协议，不相关
- `javascript:` - XSS 攻击向量
- `data:` - 数据 URI，潜在风险

## 关键代码路径与文件引用

### 实现文件
- `/home/sansha/Github/RuView/ui/mobile/src/utils/urlValidator.ts` - 核心实现（25 行）

### 调用方
- `/home/sansha/Github/RuView/ui/mobile/src/screens/SettingsScreen/ServerUrlInput.tsx` - 服务器地址输入组件
  ```typescript
  const validation = validateServerUrl(value);
  // 用于：
  // 1. 输入框边框颜色（valid ? colors.border : colors.danger）
  // 2. 错误信息显示
  // 3. 按钮禁用状态
  // 4. 连接测试前的验证
  ```

### 测试文件
- `/home/sansha/Github/RuView/ui/mobile/src/__tests__/utils/urlValidator.test.ts` - 单元测试（76 行）

测试覆盖：
- 有效 URL（http, https, ws, wss）
- 空字符串和空白字符串
- `null`, `undefined`, 数字类型输入
- 禁止的协议（ftp, file）
- 格式错误的 URL
- 缺少主机的 URL

### 相关服务
- `/home/sansha/Github/RuView/ui/mobile/src/services/api.service.ts` - API 服务
  - 使用验证后的 URL 进行 HTTP 请求
  - 支持重试机制

## 依赖与外部交互

### 无外部依赖

该模块仅使用 JavaScript 原生 API（`URL` 构造函数、`Set`），不依赖任何第三方库。

### 调用关系

```
urlValidator.ts
└── ServerUrlInput.tsx (import { validateServerUrl } from '@/utils/urlValidator')
    ├── validateServerUrl(value) - 第 18 行（实时验证）
    ├── validation.valid（控制 UI 状态）- 第 50, 58, 71, 76, 86, 91 行
    └── validation.error（显示错误信息）- 第 60 行
```

### UI 集成

```typescript
// ServerUrlInput.tsx 中的集成
<TextInput
  style={{
    borderColor: validation.valid ? colors.border : colors.danger,  // 边框颜色反馈
  }}
/>
{!validation.valid && (
  <ThemedText style={{ color: colors.danger }}>
    {validation.error}  {/* 错误信息展示 */}
  </ThemedText>
)}
<Pressable
  onPress={handleTest}
  disabled={!validation.valid}  // 无效时禁用测试按钮
/>
<Pressable
  onPress={onSave}
  disabled={!validation.valid}  // 无效时禁用保存按钮
/>
```

## 风险、边界与改进建议

### 当前风险

1. **无 IP 范围限制**：允许任何 IP 地址，包括内网地址（如 192.168.x.x）和广播地址
2. **无端口限制**：允许任何端口，包括特权端口（<1024）和已知危险端口
3. **无 CORS 预检**：仅验证格式，不验证实际可连接性
4. **localhost/127.0.0.1 允许**：在移动设备上通常无法访问开发机 localhost
5. **无 URL 长度限制**：极端长 URL 可能导致性能问题

### 边界情况

| 输入 | 结果 | 说明 |
|------|------|------|
| `""` | ❌ 非空错误 | 空字符串 |
| `"   "` | ❌ 非空错误 | 空白字符 |
| `null` | ❌ 非空错误 | 类型检查 |
| `undefined` | ❌ 非空错误 | 类型检查 |
| `123` | ❌ 非空错误 | 数字类型 |
| `"http://localhost:3000"` | ✅ 有效 | 标准本地地址 |
| `"https://example.com"` | ✅ 有效 | 标准 HTTPS |
| `"ws://192.168.1.1:8080"` | ✅ 有效 | WebSocket |
| `"wss://example.com/ws"` | ✅ 有效 | 安全 WebSocket |
| `"ftp://files.example.com"` | ❌ 协议错误 | 禁止的协议 |
| `"file:///etc/passwd"` | ❌ 协议错误 | 安全风险 |
| `"not-a-url"` | ❌ 格式错误 | 无效格式 |
| `"http://"` | ❌ 主机错误 | 缺少主机 |
| `"http://user:pass@host"` | ✅ 有效 | 允许认证信息 |

### 改进建议

1. **添加 IP 范围验证**：
```typescript
const PRIVATE_IP_PATTERNS = [
  /^127\./,           // 本地回环
  /^10\./,            // 私有 A 类
  /^172\.(1[6-9]|2[0-9]|3[0-1])\./,  // 私有 B 类
  /^192\.168\./,      // 私有 C 类
];

function isPrivateIP(host: string): boolean {
  return PRIVATE_IP_PATTERNS.some(pattern => pattern.test(host));
}

// 在移动应用中警告用户私有地址可能无法访问
```

2. **添加端口范围验证**：
```typescript
const DANGEROUS_PORTS = new Set([0, 7, 9, 13, 19, 21, 23, 25, 53, 69, 79, 87, 95, 110, 111, 119, 123, 135, 137, 138, 139, 143, 161, 162, 389, 443, 445, 512, 513, 514, 515, 520, 521, 523, 524, 530, 531, 532, 540, 542, 543, 544, 548, 554, 556, 563, 587, 631, 636, 993, 995, 1080, 1433, 1434, 3306, 3389, 5432, 5900, 5901, 6379, 8080, 8443, 9200, 9300]);

if (parsed.port && DANGEROUS_PORTS.has(Number(parsed.port))) {
  return { valid: false, error: 'Port is not allowed for security reasons.' };
}
```

3. **添加 URL 规范化**：
```typescript
export function normalizeServerUrl(url: string): string {
  const parsed = new URL(url);
  // 移除尾部斜杠
  parsed.pathname = parsed.pathname.replace(/\/$/, '');
  // 确保小写协议
  return parsed.toString();
}
```

4. **支持 URL 模板**：
```typescript
export function validateServerUrlWithTemplate(url: string): UrlValidationResult {
  // 支持 {host}, {port} 等占位符
  const templateRegex = /\{(\w+)\}/g;
  const normalized = url.replace(templateRegex, 'placeholder');
  return validateServerUrl(normalized);
}
```

5. **添加异步验证（实际连接测试）**：
```typescript
export async function validateServerUrlAsync(url: string): Promise<UrlValidationResult> {
  const basic = validateServerUrl(url);
  if (!basic.valid) return basic;
  
  try {
    const controller = new AbortController();
    const timeout = setTimeout(() => controller.abort(), 5000);
    
    const response = await fetch(url, { 
      method: 'HEAD',
      signal: controller.signal 
    });
    clearTimeout(timeout);
    
    return { valid: true };
  } catch {
    return { valid: false, error: 'Cannot connect to server.' };
  }
}
```

6. **增强错误信息本地化**：
```typescript
const ERROR_MESSAGES = {
  en: {
    empty: 'URL must be a non-empty string.',
    protocol: 'URL must use http, https, ws, or wss.',
    host: 'URL must include a host.',
    format: 'Invalid URL format.',
  },
  zh: {
    empty: 'URL 不能为空',
    protocol: 'URL 必须使用 http、https、ws 或 wss 协议',
    host: 'URL 必须包含主机名',
    format: 'URL 格式无效',
  },
};
```

7. **添加 URL 安全评分**：
```typescript
export interface UrlSecurityReport {
  valid: boolean;
  score: number;  // 0-100
  warnings: string[];
  error?: string;
}

// 返回更详细的安全评估，而非仅通过/失败
```
