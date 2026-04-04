# urlValidator.test.ts 研究文档

## 场景与职责

`urlValidator.test.ts` 是 `ui/mobile` 项目中针对服务器 URL 验证工具函数 `validateServerUrl` 的单元测试文件。该测试文件属于 WiFi DensePose 移动应用的网络配置测试套件，负责验证用户输入的服务器地址格式正确性。

**业务场景**：
- 移动应用连接 WiFi DensePose 后端服务器
- 用户在设置界面输入服务器 URL
- 支持 HTTP/HTTPS REST API 和 WebSocket 实时通信
- 防止用户输入无效或恶意 URL 导致应用崩溃

**测试职责**：
- 验证支持的协议类型（http/https/ws/wss）
- 确保输入类型安全检查（非字符串、空值处理）
- 验证 URL 格式解析正确性
- 确保主机名存在性验证
- 提供清晰的错误信息用于 UI 展示

## 功能点目的

### 1. 核心功能验证

#### 有效 URL 测试（正向测试）
| 测试用例 | 输入 | 期望结果 | 业务含义 |
|---------|------|---------|---------|
| accepts valid http URL | `http://localhost:3000` | valid: true | 本地开发服务器 |
| accepts valid https URL | `https://example.com` | valid: true | 生产 HTTPS 服务器 |
| accepts valid ws URL | `ws://192.168.1.1:8080` | valid: true | WebSocket 非加密 |
| accepts valid wss URL | `wss://example.com/ws` | valid: true | WebSocket 加密 |

#### 无效输入测试（防御性测试）
| 测试用例 | 输入 | 期望错误 | 防护目的 |
|---------|------|---------|---------|
| rejects empty string | `''` | URL must be a non-empty string | 防止空连接 |
| rejects whitespace-only | `'   '` | URL must be a non-empty string | 防止空白输入 |
| rejects null input | `null` | URL must be a non-empty string | 类型安全 |
| rejects undefined | `undefined` | URL must be a non-empty string | 类型安全 |
| rejects numeric input | `123` | URL must be a non-empty string | 类型安全 |

#### 协议安全测试
| 测试用例 | 输入 | 期望错误 | 安全意义 |
|---------|------|---------|---------|
| rejects ftp protocol | `ftp://files.example.com` | URL must use http, https, ws, or wss | 防止文件协议攻击 |
| rejects file protocol | `file:///etc/passwd` | Invalid URL format | 防止本地文件访问 |
| rejects malformed URL | `'not-a-url'` | Invalid URL format | 防止解析错误 |
| rejects URL with no host | `'http://'` | URL must include a host | 确保可连接性 |

### 2. 错误信息设计

测试验证了错误信息的用户友好性：

```typescript
// 输入类型错误
{ valid: false, error: 'URL must be a non-empty string.' }

// 协议错误
{ valid: false, error: 'URL must use http, https, ws, or wss.' }

// 格式错误
{ valid: false, error: 'Invalid URL format.' }

// 主机缺失
{ valid: false, error: 'URL must include a host.' }
```

**设计原则**：
- 句号结尾，符合英文标点规范
- 首字母大写，正式语气
- 明确说明问题原因和期望格式

## 具体技术实现

### 被测函数实现（urlValidator.ts）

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
    // 2. 使用浏览器/Node.js 原生 URL API 解析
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

### 验证流程图

```
输入 url
    |
    v
+---+-------------------+
| typeof !== 'string'   |--YES--> 返回: 非空字符串错误
| 或 !url.trim()        |
+---+-------------------+
    | NO
    v
+---+-------------------+
| new URL(url)          |
| 抛出异常?             |--YES--> 返回: 格式错误
+---+-------------------+
    | NO
    v
+---+-------------------+
| ALLOWED_PROTOCOLS     |
| .has(protocol)?       |--NO---> 返回: 协议错误
+---+-------------------+
    | YES
    v
+---+-------------------+
| !parsed.host?         |--YES--> 返回: 主机缺失错误
+---+-------------------+
    | NO
    v
  返回: valid: true
```

### 技术细节

**URL API 使用**：
- 使用标准 `URL` 构造函数进行解析
- 自动处理协议、主机、端口、路径、查询参数等
- 在 React Native 环境中由 JavaScriptCore/Hermes 提供

**Set 数据结构**：
```typescript
const ALLOWED_PROTOCOLS = new Set(['http:', 'https:', 'ws:', 'wss:']);
// O(1) 查找复杂度
// 自动去重
// 语义清晰：白名单集合
```

**类型安全**：
```typescript
// 测试中使用类型断言处理非法输入
type validateServerUrl(null as unknown as string)
```
- 生产代码假设输入为 string（TypeScript 编译期保证）
- 运行时检查作为防御性编程
- 测试验证运行时行为

## 关键代码路径与文件引用

### 测试文件
```
ui/mobile/src/__tests__/utils/urlValidator.test.ts
```

### 被测实现
```
ui/mobile/src/utils/urlValidator.ts
```

### 调用方（生产代码）

**ServerUrlInput.tsx** - 服务器设置输入组件
```typescript
import { useState } from 'react';
import { validateServerUrl } from '@/utils/urlValidator';
import { apiService } from '@/services/api.service';

export const ServerUrlInput = ({ value, onChange, onSave }: ServerUrlInputProps) => {
  const [testResult, setTestResult] = useState('');
  
  // 实时验证
  const validation = validateServerUrl(value);

  const handleTest = async () => {
    if (!validation.valid) {
      setTestResult('✗ Invalid URL');
      return;
    }
    // 尝试连接服务器
    const start = Date.now();
    try {
      await apiService.getStatus();
      setTestResult(`✓ ${Date.now() - start}ms`);
    } catch {
      setTestResult('✗ Failed');
    }
  };

  return (
    <View>
      <TextInput
        value={value}
        onChangeText={onChange}
        // 根据验证结果改变边框颜色
        style={{
          borderColor: validation.valid ? colors.border : colors.danger,
        }}
      />
      {/* 显示验证错误 */}
      {!validation.valid && (
        <ThemedText style={{ color: colors.danger }}>
          {validation.error}
        </ThemedText>
      )}
      {/* 测试/保存按钮根据验证状态禁用 */}
      <Pressable onPress={handleTest} disabled={!validation.valid}>
        <ThemedText>Test Connection</ThemedText>
      </Pressable>
      <Pressable onPress={onSave} disabled={!validation.valid}>
        <ThemedText>Save</ThemedText>
      </Pressable>
    </View>
  );
};
```

**使用场景**：
- 设置页面用户输入服务器地址
- 实时验证提供即时反馈（边框变红）
- 错误信息直接展示给用户
- 无效 URL 禁用测试和保存按钮
- 有效 URL 才允许连接测试

## 依赖与外部交互

### 测试依赖
```typescript
import { validateServerUrl } from '@/utils/urlValidator';
```

### 生产依赖
```typescript
// ServerUrlInput.tsx
import { validateServerUrl } from '@/utils/urlValidator';
import { apiService } from '@/services/api.service';
```

### API 服务
```typescript
// services/api.service.ts
class ApiService {
  private baseUrl = '';
  
  setBaseUrl(url: string): void {
    this.baseUrl = url ?? '';
  }
  
  getStatus(): Promise<PoseStatus> {
    return this.get<PoseStatus>(API_POSE_STATUS_PATH);
  }
}

export const apiService = new ApiService();
```

### 原生依赖
- **URL API**：JavaScript 标准内置对象
- **无第三方依赖**：不依赖 validator.js 等库
- **React Native 兼容**：URL 在 JSC/Hermes 中均可用

## 风险、边界与改进建议

### 当前风险

1. **协议检查过于严格**
   ```typescript
   const ALLOWED_PROTOCOLS = new Set(['http:', 'https:', 'ws:', 'wss:']);
   ```
   - 不支持 `http+unix://` 等 Unix socket 协议
   - 不支持自定义协议（如 `myapp://`）
   - 未来扩展 WebTransport 等新协议需要修改源码

2. **URL 构造函数的副作用**
   - `new URL(url)` 在无效输入时抛出异常
   - 异常处理使用裸 `catch`，可能吞掉其他错误
   - 某些环境（如特定 RN 版本）URL 实现可能有差异

3. **主机验证不足**
   ```typescript
   if (!parsed.host) {
   ```
   - 仅检查存在性，不验证格式
   - `http://..` 会被解析为 host: `..`（通过存在性检查）
   - 不验证 IP 地址格式（IPv4/IPv6）
   - 不验证域名有效性

4. **缺少端口验证**
   - 允许任何端口（包括 0、65535 以上）
   - `http://host:99999` 会通过验证但连接会失败
   - 特权端口（<1024）在移动设备上可能需要特殊权限

5. **路径和查询参数未验证**
   - `http://host/../../../etc/passwd` 会通过验证
   - 虽然连接时会规范化，但可能用于 SSRF 探测

### 边界情况

| 输入 | 当前结果 | 潜在问题 |
|------|---------|---------|
| `http://user:pass@host` | 通过 | 明文密码在 URL 中 |
| `http://host?query` | 通过 | 缺少路径斜杠 |
| `http://host#fragment` | 通过 | 片段标识符无意义 |
| `http://host:0` | 通过 | 端口 0 为保留端口 |
| `http://256.1.1.1` | 通过 | 无效 IPv4 地址 |
| `http://[::1]` | 通过 | IPv6 未明确处理 |
| `http://host/\x00` | 抛出异常 | 含空字符 |

### 改进建议

1. **增强主机验证**
   ```typescript
   function isValidHost(host: string): boolean {
     // 排除无效主机名
     if (!host || host === '.' || host === '..') return false;
     
     // IPv4 验证
     const ipv4Regex = /^(\d{1,3}\.){3}\d{1,3}$/;
     if (ipv4Regex.test(host)) {
       const parts = host.split('.').map(Number);
       return parts.every(p => p >= 0 && p <= 255);
     }
     
     // 域名基本验证
     return /^[a-zA-Z0-9][-a-zA-Z0-9.]*[a-zA-Z0-9]$/.test(host);
   }
   ```

2. **端口范围验证**
   ```typescript
   if (parsed.port) {
     const port = parseInt(parsed.port, 10);
     if (port < 1 || port > 65535) {
       return { valid: false, error: 'Port must be between 1 and 65535.' };
     }
   }
   ```

3. **安全增强：禁止认证信息**
   ```typescript
   if (parsed.username || parsed.password) {
     return { valid: false, error: 'URL must not contain credentials.' };
   }
   ```

4. **支持更多协议（可选配置）**
   ```typescript
   interface ValidateOptions {
     allowedProtocols?: string[];
     allowCredentials?: boolean;
   }
   
   export function validateServerUrl(
     url: string, 
     options: ValidateOptions = {}
   ): UrlValidationResult {
     const protocols = new Set(
       options.allowedProtocols || ['http:', 'https:', 'ws:', 'wss:']
     );
     // ...
   }
   ```

5. **测试增强**
   ```typescript
   // 添加边界测试
   it('rejects URLs with invalid IPv4', () => {
     expect(validateServerUrl('http://256.1.1.1').valid).toBe(false);
     expect(validateServerUrl('http://1.2.3').valid).toBe(false);
   });
   
   it('rejects URLs with credentials', () => {
     const result = validateServerUrl('http://user:pass@host');
     expect(result.valid).toBe(false);
   });
   
   it('rejects URLs with invalid port', () => {
     expect(validateServerUrl('http://host:0').valid).toBe(false);
     expect(validateServerUrl('http://host:70000').valid).toBe(false);
   });
   
   // 模糊测试
   it('handles random string inputs gracefully', () => {
     const randomInputs = Array.from({ length: 100 }, () => 
       Math.random().toString(36).substring(7)
     );
     randomInputs.forEach(input => {
       const result = validateServerUrl(input);
       expect(typeof result.valid).toBe('boolean');
       if (!result.valid) {
         expect(typeof result.error).toBe('string');
       }
     });
   });
   ```

6. **国际化支持**
   ```typescript
   // 支持国际化域名（IDN）
   // 需要 punycode 转换
   try {
     const normalized = url.toLowerCase();
     // 或使用库: punycode.toASCII(hostname)
   } catch {
     // ...
   }
   ```

7. **异步验证（高级）**
   ```typescript
   // 可选：DNS 解析验证
   export async function validateServerUrlAsync(
     url: string
   ): Promise<UrlValidationResult> {
     const syncResult = validateServerUrl(url);
     if (!syncResult.valid) return syncResult;
     
     try {
       const parsed = new URL(url);
       // 使用 React Native 的 fetch 进行 HEAD 请求
       await fetch(`${parsed.protocol}//${parsed.host}`, { method: 'HEAD' });
       return { valid: true };
     } catch {
       return { valid: false, error: 'Host is unreachable.' };
     }
   }
   ```
