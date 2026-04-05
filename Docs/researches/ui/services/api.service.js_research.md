# api.service.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`api.service.js` 是 WiFi-DensePose UI 的核心 HTTP 通信层，负责所有 RESTful API 请求的统一管理。它封装了 fetch API，提供拦截器机制、认证管理和错误处理。

### 1.2 核心职责
- **统一 HTTP 请求管理**: 封装 GET/POST/PUT/DELETE 四种 HTTP 方法
- **认证令牌管理**: 支持 Bearer Token 认证机制
- **请求/响应拦截**: 支持链式拦截器，用于日志、转换、错误处理等
- **后端自动适配**: 通过 `backendDetector` 自动切换真实后端与 Mock 服务器
- **错误统一处理**: 标准化错误解析和日志记录

### 1.3 使用场景
- 所有需要与后端 API 通信的模块（pose、health、model、training 等服务）
- 需要统一认证管理的场景
- 需要请求/响应转换的场景（如添加统一请求头、响应数据转换）

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `setAuthToken()` | 设置 JWT Bearer Token，用于认证请求 |
| `addRequestInterceptor()` | 注册请求拦截器，可在请求发送前修改 URL 或 options |
| `addResponseInterceptor()` | 注册响应拦截器，可在响应到达后修改响应对象 |
| `getHeaders()` | 构建请求头，合并默认头、自定义头和认证头 |
| `processRequest()` | 顺序执行所有请求拦截器 |
| `processResponse()` | 顺序执行所有响应拦截器 |
| `request()` | 核心请求方法，处理拦截、URL 替换、错误处理 |
| `get/post/put/delete()` | 便捷方法，封装对应 HTTP 方法 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 请求流程
```
1. 调用 get/post/put/delete() 方法
2. 使用 buildApiUrl() 构建完整 URL
3. 调用 request() 核心方法
4. processRequest() 执行所有请求拦截器
5. 检查 URL 是否以 BASE_URL 开头，若是则替换为 backendDetector 检测到的 baseUrl
6. 使用 fetch() 发送请求
7. processResponse() 执行所有响应拦截器
8. 检查 response.ok，失败则抛出错误
9. 解析 JSON 响应并返回
```

#### 拦截器执行机制
```javascript
// 请求拦截器：顺序执行，每个拦截器可修改 url 和 options
for (const interceptor of this.requestInterceptors) {
  const result = await interceptor(processedUrl, processedOptions);
  processedUrl = result.url || processedUrl;
  processedOptions = result.options || processedOptions;
}

// 响应拦截器：顺序执行，每个拦截器可修改 response
for (const interceptor of this.responseInterceptors) {
  processedResponse = await interceptor(processedResponse, url);
}
```

### 3.2 数据结构

#### ApiService 类结构
```javascript
{
  authToken: string | null,           // 当前认证令牌
  requestInterceptors: Function[],    // 请求拦截器数组
  responseInterceptors: Function[]    // 响应拦截器数组
}
```

#### 拦截器接口
```javascript
// 请求拦截器
(requestUrl: string, options: object) => { url?: string, options?: object }

// 响应拦截器
(response: Response, url: string) => Response
```

### 3.3 协议与命令

#### HTTP 方法封装
- **GET**: `get(endpoint, params, options)` - 查询参数自动附加到 URL
- **POST**: `post(endpoint, data, options)` - 请求体自动 JSON 序列化
- **PUT**: `put(endpoint, data, options)` - 同 POST
- **DELETE**: `delete(endpoint, options)` - 无请求体

#### 认证头格式
```
Authorization: Bearer <token>
```

#### 默认请求头
```javascript
{
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/api.service.js`
- **配置依赖**: `/home/sansha/Github/RuView/ui/config/api.config.js`
- **工具依赖**: `/home/sansha/Github/RuView/ui/utils/backend-detector.js`

### 4.2 依赖关系
```
api.service.js
├── api.config.js (API_CONFIG, buildApiUrl)
└── backend-detector.js (backendDetector)
```

### 4.3 被调用方
```
health.service.js  → apiService.get/post()
model.service.js   → apiService.get/post/delete()
pose.service.js    → apiService.get/post()
stream.service.js  → apiService.get/post/delete()
training.service.js → apiService.get/post/delete()
test-runner.js     → apiService (测试用例)
```

### 4.4 关键代码片段

#### URL 动态替换逻辑（行 74-78）
```javascript
let finalUrl = processed.url;
if (processed.url.startsWith(API_CONFIG.BASE_URL)) {
  const baseUrl = await backendDetector.getBaseUrl();
  finalUrl = processed.url.replace(API_CONFIG.BASE_URL, baseUrl);
}
```

#### 错误处理（行 89-107）
```javascript
if (!processedResponse.ok) {
  const error = await processedResponse.json().catch(() => ({
    message: `HTTP ${processedResponse.status}: ${processedResponse.statusText}`
  }));
  throw new Error(error.message || error.detail || 'Request failed');
}
```

#### 静默处理连接拒绝（行 101-106）
```javascript
try {
  // ... 请求逻辑
} catch (error) {
  // Only log if not a connection refusal (expected when DensePose API is down)
  if (error.message && !error.message.includes('Failed to fetch')) {
    console.error('API Request Error:', error);
  }
  throw error;
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 路径 |
|------|------|------|
| `API_CONFIG` | API 配置常量（端点、默认头、基础 URL） | `../config/api.config.js` |
| `buildApiUrl` | URL 构建工具函数 | `../config/api.config.js` |
| `backendDetector` | 后端可用性检测，决定使用真实后端还是 Mock | `../utils/backend-detector.js` |

### 5.2 浏览器 API
- `fetch()`: 标准 HTTP 请求 API
- `JSON.stringify()`: 请求体序列化
- `Response.json()`: 响应解析

### 5.3 后端交互
- **DensePose API**: 主要后端服务（端口 8000）
- **Mock Server**: 测试用 Mock 服务器（端口 3000）
- **健康检查端点**: `/health/live`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 连接拒绝日志抑制
- **问题**: 行 103 的 `Failed to fetch` 检查可能过于宽松，导致其他网络错误也被静默处理
- **影响**: 调试困难，难以区分真实错误和预期错误
- **建议**: 细化错误类型判断，区分 `TypeError`（网络错误）和业务错误

#### 风险 2: 拦截器异常未捕获
- **问题**: `processRequest()` 和 `processResponse()` 中的拦截器调用没有 try-catch
- **影响**: 单个拦截器异常会导致整个请求失败
- **建议**: 添加拦截器异常捕获和隔离机制

#### 风险 3: 响应解析失败
- **问题**: 行 98 的 `.catch(() => null)` 会静默忽略 JSON 解析错误
- **影响**: 空响应和解析错误无法区分
- **建议**: 区分空响应（204）和解析错误

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| 无网络连接 | 抛出 `Failed to fetch` 错误 | ✅ 合理，但日志被抑制 |
| 后端返回非 JSON | 返回 `null` | ⚠️ 难以调试，应记录警告 |
| 拦截器返回无效结果 | 使用原值 | ✅ 防御性编程 |
| 并发请求 | 无限制 | ⚠️ 考虑添加请求队列或限流 |
| Token 过期 | 返回 401 | ⚠️ 需要全局 401 处理机制 |

### 6.3 改进建议

#### 建议 1: 添加请求/响应日志开关
```javascript
// 添加 debug 模式
this.debug = false;
setDebug(enabled) { this.debug = enabled; }
```

#### 建议 2: 添加请求取消支持
```javascript
// 使用 AbortController 支持请求取消
async request(url, options = {}, signal) {
  // ... 支持传入 AbortSignal
}
```

#### 建议 3: 添加请求重试机制
```javascript
// 在配置中添加重试选项
this.config = {
  retryCount: 3,
  retryDelay: 1000
};
```

#### 建议 4: 统一错误类型
```javascript
// 定义 ApiError 类
class ApiError extends Error {
  constructor(message, status, code, data) {
    super(message);
    this.status = status;
    this.code = code;
    this.data = data;
  }
}
```

#### 建议 5: 添加请求超时控制
```javascript
// 当前依赖 fetch 默认超时，建议显式控制
const controller = new AbortController();
const timeout = setTimeout(() => controller.abort(), options.timeout || 30000);
```

### 6.4 测试覆盖
- **单元测试**: `ui/tests/test-runner.js` 包含基础测试
- **测试缺口**: 缺少拦截器测试、错误场景测试、并发测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加 `backendDetector` 集成 | - |
| 2024 | 添加连接拒绝日志抑制 | - |

---

## 8. 相关文档

- [api.config.js 研究](./api.config.js_research.md)
- [backend-detector.js 研究](../utils/backend-detector.js_research.md)
- [health.service.js 研究](./health.service.js_research.md)
- [model.service.js 研究](./model.service.js_research.md)
