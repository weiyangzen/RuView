# api.service.js 深度研究文档

## 场景与职责

`ApiService` 是 WiFi-DensePose UI 的核心 HTTP 通信层，负责所有与后端 API 的 RESTful 通信。作为前端服务层的基础组件，它提供了统一的请求封装、拦截器机制、认证管理和错误处理。

**核心职责：**
1. **统一 HTTP 请求封装** - 提供标准化的 GET/POST/PUT/DELETE 方法
2. **后端自动检测** - 通过 `backendDetector` 智能切换真实后端与 Mock 服务器
3. **认证管理** - JWT Token 的注入与 Bearer 认证头管理
4. **拦截器机制** - 支持请求/响应拦截，用于日志、转换、缓存等
5. **错误处理** - 统一的错误解析与异常抛出

---

## 功能点目的

### 1. 后端适配与自动切换
- **目的**：支持开发环境（Mock）与生产环境（真实后端）无缝切换
- **实现**：通过 `backendDetector.shouldUseMockServer()` 动态决定使用哪个 Base URL
- **价值**：开发者无需修改代码即可在不同环境间切换

### 2. 请求拦截器链
- **目的**：在请求发送前进行统一处理（如添加签名、日志记录）
- **实现**：支持多个拦截器顺序执行，每个拦截器可修改 URL 和 Options
- **价值**：解耦横切关注点，如认证、日志、重试逻辑

### 3. 响应拦截器链
- **目的**：在响应到达业务代码前进行统一处理（如数据转换、错误统一处理）
- **实现**：支持多个拦截器顺序处理 Response 对象
- **价值**：统一的数据格式转换、错误码映射

### 4. 智能错误处理
- **目的**：提供有意义的错误信息，同时避免过度日志污染
- **实现**：
  - 尝试解析 JSON 错误响应
  - 对连接拒绝错误（"Failed to fetch"）静默处理
  - 提取 `error.message` 或 `error.detail` 字段
- **价值**：减少控制台噪音，保留关键错误信息

---

## 具体技术实现

### 关键流程

#### 1. 请求处理流程
```
request(url, options)
  ↓
processRequest(url, options) - 执行请求拦截器链
  ↓
backendDetector.getBaseUrl() - 动态选择后端地址
  ↓
fetch(finalUrl, options) - 执行实际请求
  ↓
processResponse(response) - 执行响应拦截器链
  ↓
JSON 解析 / 错误处理
  ↓
返回数据
```

#### 2. 拦截器执行机制
```javascript
async processRequest(url, options) {
  let processedUrl = url;
  let processedOptions = options;

  for (const interceptor of this.requestInterceptors) {
    const result = await interceptor(processedUrl, processedOptions);
    processedUrl = result.url || processedUrl;
    processedOptions = result.options || processedOptions;
  }

  return { url: processedUrl, options: processedOptions };
}
```

#### 3. 后端 URL 替换逻辑
```javascript
if (processed.url.startsWith(API_CONFIG.BASE_URL)) {
  const baseUrl = await backendDetector.getBaseUrl();
  finalUrl = processed.url.replace(API_CONFIG.BASE_URL, baseUrl);
}
```

### 数据结构

#### ApiService 实例状态
```javascript
{
  authToken: string | null,           // 当前 JWT Token
  requestInterceptors: Function[],    // 请求拦截器数组
  responseInterceptors: Function[]    // 响应拦截器数组
}
```

#### 请求头构建
```javascript
{
  'Content-Type': 'application/json',
  'Accept': 'application/json',
  'Authorization': 'Bearer <token>'  // 当 authToken 存在时
}
```

### 协议与接口

#### 支持的 HTTP 方法
| 方法 | 函数签名 | 用途 |
|------|----------|------|
| GET | `get(endpoint, params, options)` | 获取资源 |
| POST | `post(endpoint, data, options)` | 创建资源 |
| PUT | `put(endpoint, data, options)` | 更新资源 |
| DELETE | `delete(endpoint, options)` | 删除资源 |

#### 拦截器接口
```typescript
interface RequestInterceptor {
  (url: string, options: RequestInit): Promise<{url?: string, options?: RequestInit}>
}

interface ResponseInterceptor {
  (response: Response, url: string): Promise<Response>
}
```

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/api.service.js`
- **类**: `ApiService`
- **单例导出**: `apiService`

### 依赖文件
| 文件路径 | 用途 |
|----------|------|
| `../config/api.config.js` | API 配置常量、URL 构建函数 |
| `../utils/backend-detector.js` | 后端可用性检测与自动切换 |

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 6-11 | 初始化状态 |
| `setAuthToken()` | 14-16 | 设置认证令牌 |
| `addRequestInterceptor()` | 18-21 | 添加请求拦截器 |
| `addResponseInterceptor()` | 23-26 | 添加响应拦截器 |
| `getHeaders()` | 28-40 | 构建请求头 |
| `processRequest()` | 42-54 | 执行请求拦截器链 |
| `processResponse()` | 56-65 | 执行响应拦截器链 |
| `request()` | 67-108 | 核心请求方法 |
| `get/post/put/delete()` | 110-146 | HTTP 方法封装 |

### 调用方
- `health.service.js` - 健康检查 API 调用
- `model.service.js` - 模型管理 API 调用
- `pose.service.js` - 姿态估计 API 调用
- `stream.service.js` - 流控制 API 调用
- `training.service.js` - 训练管理 API 调用
- `sensing.service.js` - 感知数据获取（通过 fetch）

---

## 依赖与外部交互

### 外部依赖

#### 1. API_CONFIG (api.config.js)
```javascript
{
  BASE_URL: string,           // 基础 URL
  DEFAULT_HEADERS: object,    // 默认请求头
  ENDPOINTS: { ... }          // 各模块端点配置
}
```

#### 2. backendDetector (backend-detector.js)
```javascript
{
  getBaseUrl(): Promise<string>  // 返回应使用的 Base URL
}
```

### 浏览器 API
- `fetch()` - 标准 Fetch API 用于 HTTP 请求
- `JSON.parse/stringify` - 数据序列化

### 后端交互
- **协议**: HTTP/HTTPS REST API
- **数据格式**: JSON
- **认证方式**: Bearer Token (JWT)

---

## 风险、边界与改进建议

### 已知风险

#### 1. 拦截器异常未完全隔离
**风险**: 拦截器抛出的异常可能导致请求链中断
```javascript
// 当前代码：拦截器错误会中断整个请求
for (const interceptor of this.requestInterceptors) {
  const result = await interceptor(processedUrl, processedOptions);
  // 如果 interceptor 抛出异常，整个请求失败
}
```
**建议**: 添加 try-catch 包裹拦截器执行，提供降级机制

#### 2. 后端检测竞态条件
**风险**: 并发请求可能导致多次后端可用性检测
```javascript
// backendDetector.getBaseUrl() 内部有缓存，但首次并发仍可能触发多次检测
```
**建议**: 添加请求级锁或更细粒度的缓存控制

#### 3. 大响应体处理
**风险**: `response.json()` 可能阻塞主线程处理大响应
```javascript
const data = await processedResponse.json().catch(() => null);
```
**建议**: 考虑流式处理或设置响应大小限制

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 网络完全断开 | 抛出 "Failed to fetch"，静默处理 | ✅ 合理 |
| 后端返回非 JSON | 返回 `null` | ⚠️ 可能丢失错误信息 |
| Token 过期 | 依赖后端返回 401 | ⚠️ 前端无自动刷新机制 |
| 拦截器返回无效结果 | 使用原始值 | ⚠️ 可能掩盖配置错误 |
| URL 参数包含特殊字符 | 未编码直接拼接 | ❌ 潜在安全问题 |

### 改进建议

#### 1. 添加请求超时控制
```javascript
async request(url, options = {}) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), 30000);
  
  try {
    const response = await fetch(finalUrl, {
      ...processed.options,
      headers: this.getHeaders(processed.options.headers),
      signal: controller.signal
    });
    clearTimeout(timeoutId);
    // ...
  } catch (error) {
    clearTimeout(timeoutId);
    // ...
  }
}
```

#### 2. 增强 URL 参数编码
```javascript
// 当前代码可能存在的安全问题
const url = buildApiUrl(endpoint, params);
// 如果 params 包含恶意字符，可能导致注入

// 建议：确保 buildApiUrl 使用 URLSearchParams 正确编码
```

#### 3. 添加请求重试机制
```javascript
async request(url, options = {}, retryCount = 3) {
  try {
    return await this._doRequest(url, options);
  } catch (error) {
    if (retryCount > 0 && this.isRetryableError(error)) {
      await this.delay(1000 * (4 - retryCount)); // 指数退避
      return this.request(url, options, retryCount - 1);
    }
    throw error;
  }
}
```

#### 4. 响应缓存支持
```javascript
// 添加可选的缓存层
addCacheInterceptor(ttl = 60000) {
  const cache = new Map();
  
  this.addRequestInterceptor((url, options) => {
    if (options.method === 'GET' && cache.has(url)) {
      const { data, expiry } = cache.get(url);
      if (expiry > Date.now()) {
        return { cached: true, data };
      }
    }
    return { url, options };
  });
}
```

#### 5. 更完善的日志系统
```javascript
// 当前使用 console，建议改为可配置的日志系统
this.logger = {
  debug: (...args) => this.config.debug && console.debug(...args),
  info: (...args) => this.config.debug && console.info(...args),
  // ...
}
```

### 测试覆盖
- **单元测试**: `ui/tests/test-runner.js` 包含基础 API 服务测试
- **测试范围**: 方法存在性、Token 设置、Header 构建、拦截器注册
- **缺失测试**: 实际请求流程、错误处理、后端切换逻辑

### 性能考虑
- **拦截器链**: 线性遍历，数量过多会影响性能
- **后端检测**: 30 秒缓存，平衡实时性与性能
- **JSON 解析**: 同步解析大响应可能阻塞 UI
