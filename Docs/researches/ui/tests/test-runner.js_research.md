# Test Runner 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`test-runner.js` 是 WiFi-DensePose UI 项目的**浏览器端单元测试与集成测试框架**，采用原生 JavaScript ES Module 实现，无需依赖外部测试库（如 Jest/Mocha）。

### 1.2 使用场景
| 场景 | 说明 |
|------|------|
| 开发阶段验证 | 开发者在浏览器中直接运行测试，验证服务层和组件层的功能正确性 |
| CI/CD 前置检查 | 作为自动化测试入口，确保代码变更不破坏现有功能 |
| 集成测试 | 与 `integration-test.html` 配合，验证前后端联调 |
| Mock 模式测试 | 通过 `mock-server.js` 模拟后端，实现无依赖测试 |

### 1.3 测试覆盖范围
- **API 配置层** (`api.config.js`): URL 构建、端点配置验证
- **服务层** (`api.service.js`, `websocket.service.js`, `pose.service.js`, `health.service.js`): HTTP/WebSocket 通信、数据流管理
- **UI 组件层** (`TabManager.js`): DOM 操作、事件处理、状态管理
- **集成层**: 服务间协作、配置一致性

---

## 2. 功能点目的

### 2.1 TestRunner 类核心功能

| 功能模块 | 目的 | 关键方法 |
|---------|------|---------|
| 测试注册 | 支持按类别组织测试用例 | `test(name, category, testFn)` |
| 批量执行 | 支持全量/分类/单条测试执行 | `runAllTests()`, `runTestsByCategory()` |
| 断言库 | 提供基础断言能力 | `assert()`, `assertEqual()`, `assertThrows()`, `assertRejects()` |
| 结果统计 | 实时追踪测试通过率 | `results` 对象 + `updateSummary()` |
| UI 渲染 | 动态更新测试状态到 DOM | `updateTestDisplay()`, `log()` |

### 2.2 测试分类体系

```
apiConfig        - API 配置验证（端点定义、URL 构建）
apiService      - HTTP 服务测试（CRUD、拦截器、认证）
websocketService - WebSocket 连接管理测试
poseService      - 姿态数据流测试（订阅、更新、验证）
healthService    - 健康检查服务测试
uiComponent      - TabManager 组件测试
integration      - 跨服务集成测试
```

### 2.3 具体测试用例目的

#### API 配置测试 (4 项)
- 验证 `API_CONFIG.ENDPOINTS` 包含 POSE/HEALTH/STREAM 必需端点
- 验证 `buildApiUrl()` 正确处理查询参数和路径参数替换
- 验证 `buildWsUrl()` 根据页面协议自动选择 ws/wss

#### API 服务测试 (4 项)
- 验证 `apiService` 实例包含 get/post/put/delete 方法
- 验证 `setAuthToken()` 正确设置认证令牌
- 验证 `getHeaders()` 返回包含 Authorization 的请求头
- 验证拦截器注册机制（request/response interceptors 数组）

#### WebSocket 服务测试 (3 项)
- 验证 `wsService` 包含 connect/disconnect/send/onMessage 方法
- 验证 `generateId()` 生成唯一连接 ID（前缀 `ws_`）
- 验证 `getActiveConnections()` 返回数组格式的连接列表

#### Pose 服务测试 (3 项)
- 验证 `poseService` 包含姿态数据相关方法
- 验证订阅/取消订阅机制（返回 unsubscribe 函数）
- 验证 `notifyPoseSubscribers()` 正确广播更新

#### Health 服务测试 (3 项)
- 验证 `healthService` 包含健康检查方法
- 验证订阅管理机制
- 验证 `isSystemHealthy()` 根据 lastHealthStatus 返回正确状态

#### UI 组件测试 (5 项)
- 验证 `TabManager` 可实例化并初始化
- 验证 `switchTab()` 触发 tabChange 事件回调
- 验证 `setTabEnabled()` 设置 disabled 状态和样式
- 验证 `setTabVisible()` 控制 display 属性

#### 集成测试 (3 项)
- 验证所有服务可正常导入
- 验证服务间状态隔离（token/subscribers 不互相影响）
- 验证配置一致性（BASE_URL/ENDPOINTS/WS_CONFIG）

---

## 3. 具体技术实现

### 3.1 核心数据结构

```javascript
// 测试用例结构
{
  name: string,       // 测试名称
  category: string,   // 分类标识
  fn: Function,       // 测试函数（async/sync）
  status: 'pending'|'pass'|'fail',
  error?: string      // 失败时的错误信息
}

// 测试结果统计
{
  total: number,    // 已执行总数
  passed: number,   // 通过数
  failed: number,   // 失败数
  pending: number   // 待执行数
}
```

### 3.2 关键执行流程

#### 测试执行流程
```
runAllTests()
  ├── clearResults()           // 重置状态
  ├── for each test:
  │     ├── runSingleTest()
  │     │     ├── 记录 startTime
  │     │     ├── await test.fn()
  │     │     ├── 更新 status = 'pass'
  │     │     └── updateTestDisplay()  // DOM 更新
  │     └── catch error:
  │           ├── 更新 status = 'fail'
  │           └── 记录 error.message
  └── updateSummary()          // 更新统计面板
```

#### 断言失败处理
```javascript
assert(condition, message) {
  if (!condition) {
    throw new Error(message || 'Assertion failed');
  }
}
// 异常被 runSingleTest catch，转换为 fail 状态
```

### 3.3 DOM 渲染协议

测试状态通过特定 DOM 结构渲染：

```html
<!-- 容器元素 ID 与 category 映射 -->
<div id="apiConfigTests"></div>
<div id="apiServiceTests"></div>
<!-- ... 等 7 个分类容器 -->

<!-- 动态生成的测试项结构 -->
<div class="test-case" data-test="测试名称">
  <div class="test-name">测试名称</div>
  <div class="test-status pending|pass|fail">状态文本</div>
</div>
```

CSS 类状态映射：
- `.pending` → 黄色背景 (#fff3cd)
- `.pass` → 绿色背景 (#d4edda)
- `.fail` → 红色背景 (#f8d7da)

### 3.4 事件绑定协议

```javascript
document.addEventListener('DOMContentLoaded', () => {
  // 按钮事件映射
  'runAllTests'      → runAllTests()
  'runUnitTests'     → 遍历 6 个单元测试分类
  'runIntegrationTests' → runTestsByCategory('integration')
  'clearResults'     → clearResults()
});
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口与执行链

```
ui/tests/test-runner.html
    └── <script type="module" src="test-runner.js">
        └── import { API_CONFIG, buildApiUrl, buildWsUrl } from '../config/api.config.js'
        └── import { apiService } from '../services/api.service.js'
        └── import { wsService } from '../services/websocket.service.js'
        └── import { poseService } from '../services/pose.service.js'
        └── import { healthService } from '../services/health.service.js'
        └── import { TabManager } from '../components/TabManager.js'
```

### 4.2 依赖文件详细路径

| 依赖文件 | 路径 | 被测试内容 |
|---------|------|-----------|
| api.config.js | `ui/config/api.config.js` | API_CONFIG 常量、buildApiUrl、buildWsUrl |
| api.service.js | `ui/services/api.service.js` | ApiService 类（单例 apiService） |
| websocket.service.js | `ui/services/websocket.service.js` | WebSocketService 类（单例 wsService） |
| pose.service.js | `ui/services/pose.service.js` | PoseService 类（单例 poseService） |
| health.service.js | `ui/services/health.service.js` | HealthService 类（单例 healthService） |
| TabManager.js | `ui/components/TabManager.js` | TabManager 组件类 |

### 4.3 测试代码行号映射

| 测试类别 | 行号范围 | 测试数量 |
|---------|---------|---------|
| apiConfig | 208-233 | 4 |
| apiService | 236-273 | 4 |
| websocketService | 276-293 | 3 |
| poseService | 296-327 | 3 |
| healthService | 330-360 | 3 |
| uiComponent | 363-416 | 5 |
| integration | 419-443 | 3 |

### 4.4 Mock 支持文件

```
ui/tests/integration-test.html  // 集成测试页面（包含 mock-server 调用）
ui/utils/mock-server.js         // Mock 服务器实现（拦截 fetch/WebSocket）
ui/utils/backend-detector.js    // 后端可用性检测
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖类型 | 具体依赖 | 说明 |
|---------|---------|------|
| 浏览器 API | `document`, `window`, `fetch`, `WebSocket` | 原生浏览器能力 |
| ES Modules | `import`/`export` | 模块系统 |
| DOM API | `document.createElement`, `querySelector`, `addEventListener` | 测试 UI 渲染 |

### 5.2 被测试服务的关键接口

#### api.config.js 导出
```javascript
export const API_CONFIG = { BASE_URL, API_VERSION, ENDPOINTS, WS_CONFIG, ... }
export function buildApiUrl(endpoint, params)
export function buildWsUrl(endpoint, params)
```

#### api.service.js 导出
```javascript
export class ApiService {
  authToken: string | null
  requestInterceptors: Array<Function>
  responseInterceptors: Array<Function>
  setAuthToken(token)
  getHeaders(customHeaders)
  addRequestInterceptor(fn)
  addResponseInterceptor(fn)
  get/post/put/delete(endpoint, ...)
}
export const apiService: ApiService  // 单例
```

#### websocket.service.js 导出
```javascript
export class WebSocketService {
  connections: Map<string, ConnectionData>
  connect(endpoint, params, handlers): Promise<string>  // 返回 connectionId
  disconnect(connectionId)
  send(connectionId, message)
  onMessage(connectionId, handler): Function  // 返回 unsubscribe
  generateId(): string  // ws_${timestamp}_${random}
  getActiveConnections(): Array<ConnectionInfo>
}
export const wsService: WebSocketService  // 单例
```

#### pose.service.js 导出
```javascript
export class PoseService {
  poseSubscribers: Array<Function>
  subscribeToPoseUpdates(callback): Function  // 返回 unsubscribe
  notifyPoseSubscribers(update)
  startPoseStream(options): Promise<string>
  stopPoseStream()
}
export const poseService: PoseService  // 单例
```

#### health.service.js 导出
```javascript
export class HealthService {
  healthSubscribers: Array<Function>
  lastHealthStatus: object | null
  subscribeToHealth(callback): Function
  isSystemHealthy(): boolean | null
  startHealthMonitoring(intervalMs)
  stopHealthMonitoring()
}
export const healthService: HealthService  // 单例
```

#### TabManager.js 导出
```javascript
export class TabManager {
  constructor(containerElement)
  init()
  switchTab(tabElement)
  onTabChange(callback): Function
  getActiveTab(): string
  setTabEnabled(tabId, enabled)
  setTabVisible(tabId, visible)
}
```

### 5.3 全局状态交互

测试运行器通过以下方式与页面全局状态交互：

```javascript
// 读取 DOM 元素（来自 test-runner.html）
document.getElementById('testOutput')       // 日志输出区域
document.getElementById('totalTests')       // 统计面板
document.getElementById('passedTests')
document.getElementById('failedTests')
document.getElementById('pendingTests')
document.getElementById(`${category}Tests`) // 分类容器（如 apiConfigTests）

// 事件绑定（DOMContentLoaded 后）
document.getElementById('runAllTests').addEventListener('click', ...)
document.getElementById('runUnitTests').addEventListener('click', ...)
document.getElementById('runIntegrationTests').addEventListener('click', ...)
document.getElementById('clearResults').addEventListener('click', ...)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 风险 1: DOM 强耦合
**问题**: 测试运行器直接操作 DOM，依赖特定 ID 的 HTML 元素存在。
```javascript
// 第 125-130 行
const outputElement = document.getElementById('testOutput');
if (outputElement) {
  outputElement.style.display = 'block';
  outputElement.textContent = this.output.join('\n');
}
```
**影响**: 如果 `test-runner.html` 结构变更，测试 UI 可能失效。

#### 风险 2: 异步测试无超时控制
**问题**: `runSingleTest()` 使用 `await test.fn()` 但没有超时机制。
```javascript
// 第 66 行
await test.fn();  // 如果测试函数死锁，将永远挂起
```
**影响**: 单个卡死的测试会阻塞整个测试套件。

#### 风险 3: 测试间状态污染
**问题**: 多个测试共享全局单例状态（如 `apiService.authToken`）。
```javascript
// 第 244-245 行
apiService.setAuthToken('test-token-123');
testRunner.assertEqual(apiService.authToken, token, ...);
// 后续测试仍受此 token 影响
```
**影响**: 测试执行顺序可能影响结果，非幂等。

#### 风险 4: 缺乏测试隔离
**问题**: 没有 beforeEach/afterEach 钩子，无法在每个测试前后清理状态。

#### 风险 5: 错误信息有限
**问题**: 断言失败只显示简单消息，没有堆栈跟踪。
```javascript
// 第 87-89 行
if (!condition) {
  throw new Error(message || 'Assertion failed');  // 无堆栈
}
```

### 6.2 边界情况

| 边界场景 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 测试函数抛出非 Error 对象 | 尝试读取 `error.message` 可能失败 | 显示 `undefined` 而非有用信息 |
| DOM 元素不存在 | 通过 `if (element)` 静默跳过 | 测试运行但无视觉反馈 |
| 同一测试重复注册 | 允许重复，多次执行 | 统计可能不准确 |
| 并发执行测试 | 无锁机制，状态竞争 | `results` 计数可能错乱 |
| 浏览器不支持 ES Module | 直接失败 | 无降级方案 |

### 6.3 改进建议

#### 建议 1: 添加超时机制
```javascript
async runSingleTest(test) {
  const TIMEOUT = 5000;
  const timeoutPromise = new Promise((_, reject) => 
    setTimeout(() => reject(new Error('Test timeout')), TIMEOUT)
  );
  
  try {
    await Promise.race([test.fn(), timeoutPromise]);
    // ...
  }
}
```

#### 建议 2: 实现测试隔离钩子
```javascript
class TestRunner {
  beforeEach(fn) { this.beforeHooks.push(fn); }
  afterEach(fn) { this.afterHooks.push(fn); }
  
  async runSingleTest(test) {
    for (const hook of this.beforeHooks) await hook();
    // ... 执行测试
    for (const hook of this.afterHooks) await hook();
  }
}
```

#### 建议 3: 增强断言错误信息
```javascript
assertEqual(actual, expected, message) {
  if (actual !== expected) {
    const stack = new Error().stack;
    throw new Error(
      `${message || 'Assertion failed'}\n` +
      `Expected: ${JSON.stringify(expected)}\n` +
      `Actual: ${JSON.stringify(actual)}\n` +
      `Stack: ${stack}`
    );
  }
}
```

#### 建议 4: 支持测试跳过/仅运行
```javascript
test.skip = (name, category, fn) => {
  this.tests.push({ name, category, fn, status: 'skipped' });
};
test.only = (name, category, fn) => {
  this.tests.push({ name, category, fn, only: true });
};
```

#### 建议 5: 异步测试完成检测
```javascript
// 当前代码第 455-460 行
(async () => {
  for (const category of unitCategories) {
    await testRunner.runTestsByCategory(category);
  }
  testRunner.updateSummary();
})();
// 问题：没有等待机制，可能竞争

// 改进：返回 Promise
async runTestsByCategory(category) {
  // ... 执行后
  return this.results;
}
```

#### 建议 6: 快照测试支持
对于 UI 组件测试，可添加简单的 DOM 快照对比：
```javascript
assertMatchesSnapshot(element, snapshotName) {
  const current = element.outerHTML;
  const expected = this.snapshots[snapshotName];
  if (current !== expected) {
    throw new Error(`Snapshot mismatch for ${snapshotName}`);
  }
}
```

### 6.4 架构级改进方向

1. **分离测试引擎与 UI 渲染**: 将 `TestRunner` 拆分为纯逻辑引擎 + UI 适配器
2. **支持并行测试执行**: 利用 Web Workers 并行运行独立测试
3. **测试结果持久化**: 导出 JSON/JUnit XML 格式供 CI 消费
4. **覆盖率集成**: 与 Istanbul/nyc 集成显示代码覆盖率
5. **可视化时间线**: 显示每个测试的执行耗时分布

---

## 7. 附录：文件引用速查

```
/home/sansha/Github/RuView/
├── ui/tests/
│   ├── test-runner.js          # 本研究目标文件
│   ├── test-runner.html        # 测试页面（DOM 容器）
│   └── integration-test.html   # 集成测试页面
├── ui/config/
│   └── api.config.js           # API 配置
├── ui/services/
│   ├── api.service.js          # HTTP 服务
│   ├── websocket.service.js    # WebSocket 服务
│   ├── pose.service.js         # 姿态数据服务
│   └── health.service.js       # 健康检查服务
├── ui/components/
│   └── TabManager.js           # 标签页组件
└── ui/utils/
    ├── mock-server.js          # Mock 服务器
    └── backend-detector.js     # 后端检测
```

---

*研究执行器: kimi*  
*模型: k2p5*  
*研究日期: 2026-04-05*
