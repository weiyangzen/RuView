# Research Document: ui/tests/test-runner.js

**Target File**: `/home/sansha/Github/RuView/ui/tests/test-runner.js`  
**Project**: WiFi DensePose UI  
**Research Date**: 2026-04-05  
**Executor**: kimi | Model: k2p5

---

## 1. 场景与职责

### 1.1 定位与目标

`test-runner.js` 是 WiFi DensePose UI 项目的**前端单元测试与集成测试框架**，作为浏览器端测试基础设施运行。它提供了一个轻量级的测试运行器（Test Runner），用于验证 UI 层的以下核心模块：

- **API 配置层** (`api.config.js`) - URL 构建、端点配置
- **服务层** (`api.service.js`, `websocket.service.js`, `pose.service.js`, `health.service.js`) - HTTP/WebSocket 通信、业务逻辑
- **UI 组件层** (`TabManager.js`) - 组件交互与状态管理
- **集成层** - 跨模块协作与状态隔离

### 1.2 运行环境

| 属性 | 值 |
|------|-----|
| 运行环境 | 浏览器 (Browser) |
| 模块系统 | ES Modules (`type="module"`) |
| 入口 HTML | `ui/tests/test-runner.html` |
| 依赖加载 | 原生 ES6 `import` |
| 测试执行 | 客户端实时执行，无需构建工具 |

### 1.3 核心职责

1. **测试注册与管理**：提供 `test()` 方法注册测试用例，支持分类（category）组织
2. **测试执行引擎**：支持全量执行、分类执行、单测试执行三种模式
3. **断言库**：内置基础断言方法（`assert`, `assertEqual`, `assertNotEqual`, `assertThrows`, `assertRejects`）
4. **结果展示**：实时更新 DOM 展示测试状态（pending/pass/fail）
5. **性能计时**：记录每个测试的执行耗时

---

## 2. 功能点目的

### 2.1 测试分类体系

测试用例按功能域划分为 7 个类别：

| 分类标识 | 测试目标 | 用例数量 | 覆盖模块 |
|----------|----------|----------|----------|
| `apiConfig` | API 配置与 URL 构建 | 4 | `api.config.js` |
| `apiService` | HTTP 服务方法 | 4 | `api.service.js` |
| `websocketService` | WebSocket 连接管理 | 3 | `websocket.service.js` |
| `poseService` | 姿态数据流服务 | 3 | `pose.service.js` |
| `healthService` | 健康检查服务 | 3 | `health.service.js` |
| `uiComponent` | TabManager UI 组件 | 5 | `TabManager.js` |
| `integration` | 跨模块集成验证 | 3 | 多服务组合 |

### 2.2 各功能点详细目的

#### API Configuration Tests (`apiConfig`)

验证 API 配置对象的完整性和 URL 构建工具函数的正确性：

- **ENDPOINTS 结构验证**：确保 `POSE`, `HEALTH`, `STREAM` 三大端点命名空间存在
- **buildApiUrl 功能验证**：
  - 基础 URL 拼接
  - Query 参数序列化（`zone_id`, `limit` 等）
  - 路径参数替换（`/zones/{zone_id}/occupancy` → `/zones/zone1/occupancy`）
- **buildWsUrl 功能验证**：WebSocket 协议自动选择（`ws://`/`wss://`）

#### API Service Tests (`apiService`)

验证 HTTP 客户端服务的核心能力：

- **方法存在性**：`get`, `post`, `put`, `delete` 方法可用
- **认证令牌管理**：`setAuthToken()` 设置后可通过 `authToken` 属性读取
- **请求头构建**：`getHeaders()` 返回包含 `Content-Type` 和 `Authorization: Bearer <token>` 的头对象
- **拦截器机制**：`addRequestInterceptor`/`addResponseInterceptor` 可注册回调

#### WebSocket Service Tests (`websocketService`)

验证 WebSocket 连接管理能力：

- **核心方法存在性**：`connect`, `disconnect`, `send`, `onMessage`
- **连接 ID 生成**：`generateId()` 生成唯一 ID（格式：`ws_<timestamp>_<random>`）
- **连接状态查询**：`getActiveConnections()` 返回数组

#### Pose Service Tests (`poseService`)

验证姿态检测数据流服务：

- **核心方法存在性**：`getCurrentPose`, `getZoneOccupancy`, `startPoseStream`, `subscribeToPoseUpdates`
- **订阅管理机制**：
  - `subscribeToPoseUpdates()` 返回取消订阅函数
  - 取消订阅后订阅者数组长度归零
- **消息通知机制**：`notifyPoseSubscribers()` 可将数据分发给所有订阅者

#### Health Service Tests (`healthService`)

验证系统健康监控服务：

- **核心方法存在性**：`getSystemHealth`, `checkReadiness`, `startHealthMonitoring`, `subscribeToHealth`
- **订阅管理机制**：与 Pose Service 类似的订阅/取消订阅模式
- **健康状态判断**：`isSystemHealthy()` 根据 `lastHealthStatus.status` 返回布尔值或 null

#### UI Component Tests (`uiComponent`)

验证 TabManager 组件的交互能力：

- **实例化**：可通过构造函数创建实例
- **初始化**：`init()` 方法可发现 DOM 中的 tabs 和 tab-contents
- **标签切换**：`switchTab()` 更新 active 状态并触发回调
- **启用/禁用**：`setTabEnabled()` 控制 tab 的 `disabled` 属性和 CSS class
- **显示/隐藏**：`setTabVisible()` 控制 tab 的 `display` 样式

#### Integration Tests (`integration`)

验证模块间协作：

- **服务可共同导入**：所有服务单例可正常获取
- **状态隔离**：各服务维护独立的内部状态（token、subscribers 等）
- **配置一致性**：所有服务引用同一 `API_CONFIG` 配置对象

---

## 3. 具体技术实现

### 3.1 核心类架构

```javascript
class TestRunner {
  // 测试用例存储
  tests: Array<{
    name: string,      // 测试名称
    category: string,  // 分类标识
    fn: Function,      // 测试函数
    status: 'pending'|'pass'|'fail',
    error?: string     // 失败时的错误信息
  }>
  
  // 统计结果
  results: {
    total: number,
    passed: number,
    failed: number,
    pending: number
  }
  
  // 日志输出
  output: string[]
}
```

### 3.2 测试执行流程

```
runAllTests()
  ├── clearResults()          # 重置统计和状态
  ├── 遍历 tests 数组
  │     └── runSingleTest(test)
  │           ├── 记录 startTime
  │           ├── await test.fn()    # 执行测试函数
  │           ├── 计算 duration
  │           ├── 更新 status = 'pass'
  │           └── 捕获异常 → status = 'fail', 记录 error
  ├── updateSummary()         # 更新 DOM 统计
  └── 输出总结果
```

### 3.3 断言实现机制

| 断言方法 | 实现逻辑 | 异常消息 |
|----------|----------|----------|
| `assert(condition, message)` | `if (!condition) throw Error(message)` | 自定义或默认 |
| `assertEqual(actual, expected)` | `if (actual !== expected) throw Error` | `Expected ${expected}, got ${actual}` |
| `assertNotEqual(actual, unexpected)` | `if (actual === unexpected) throw Error` | `Expected not to equal ${unexpected}` |
| `assertThrows(fn)` | `try { fn(); throw Error } catch { /* pass */ }` | `Expected function to throw` |
| `assertRejects(promise)` | `try { await promise; throw Error } catch { /* pass */ }` | `Expected promise to reject` |

### 3.4 DOM 集成机制

测试运行器与 HTML 页面通过约定 ID 进行绑定：

```javascript
// 分类测试容器映射（约定命名）
const categoryContainers = {
  'apiConfig': 'apiConfigTests',
  'apiService': 'apiServiceTests',
  'websocketService': 'websocketServiceTests',
  'poseService': 'poseServiceTests',
  'healthService': 'healthServiceTests',
  'uiComponent': 'uiComponentTests',
  'integration': 'integrationTests'
}

// 统计展示元素
const summaryElements = {
  total: 'totalTests',
  passed: 'passedTests',
  failed: 'failedTests',
  pending: 'pendingTests'
}

// 日志输出元素
const outputElement = document.getElementById('testOutput')
```

### 3.5 Mock DOM 辅助函数

为 UI 组件测试提供隔离的 DOM 环境：

```javascript
function createMockContainer() {
  const container = document.createElement('div');
  container.innerHTML = `
    <nav class="nav-tabs">
      <button class="nav-tab active" data-tab="dashboard">Dashboard</button>
      <button class="nav-tab" data-tab="hardware">Hardware</button>
    </nav>
    <div id="dashboard" class="tab-content active"></div>
    <div id="hardware" class="tab-content"></div>
  `;
  return container;
}
```

### 3.6 事件绑定（页面加载后）

```javascript
document.addEventListener('DOMContentLoaded', () => {
  // 按钮事件绑定
  document.getElementById('runAllTests').addEventListener('click', ...)
  document.getElementById('runUnitTests').addEventListener('click', ...)
  document.getElementById('runIntegrationTests').addEventListener('click', ...)
  document.getElementById('clearResults').addEventListener('click', ...)
  
  // 初始化测试展示
  testRunner.tests.forEach(test => testRunner.updateTestDisplay(test));
  testRunner.updateSummary();
});
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖导入链

```
test-runner.js
├── ../config/api.config.js
│   └── (无进一步导入)
├── ../services/api.service.js
│   ├── ../config/api.config.js
│   └── ../utils/backend-detector.js
│       └── ../config/api.config.js
├── ../services/websocket.service.js
│   ├── ../config/api.config.js
│   └── ../utils/backend-detector.js
├── ../services/pose.service.js
│   ├── ../config/api.config.js
│   ├── ./api.service.js
│   └── ./websocket.service.js
├── ../services/health.service.js
│   ├── ../config/api.config.js
│   └── ./api.service.js
└── ../components/TabManager.js
    └── (无进一步导入)
```

### 4.2 关键文件路径

| 文件 | 路径 | 角色 |
|------|------|------|
| 测试运行器入口 | `ui/tests/test-runner.html` | 测试页面，包含 UI 结构和样式 |
| 测试运行器核心 | `ui/tests/test-runner.js` | 本研究目标文件 |
| 集成测试页面 | `ui/tests/integration-test.html` | 更复杂的集成测试场景 |
| API 配置 | `ui/config/api.config.js` | 端点定义、URL 构建工具 |
| API 服务 | `ui/services/api.service.js` | HTTP 客户端、拦截器 |
| WebSocket 服务 | `ui/services/websocket.service.js` | WS 连接管理、心跳、重连 |
| 姿态服务 | `ui/services/pose.service.js` | 姿态数据流、订阅管理 |
| 健康服务 | `ui/services/health.service.js` | 健康检查、监控 |
| TabManager | `ui/components/TabManager.js` | UI 组件测试目标 |
| Mock 服务器 | `ui/utils/mock-server.js` | 测试用模拟后端 |
| 后端检测器 | `ui/utils/backend-detector.js` | 自动检测后端可用性 |

### 4.3 代码行号索引

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 类定义与构造函数 | 10-20 | `TestRunner` 类初始化 |
| 测试注册 | 22-30 | `test()` 方法 |
| 批量执行 | 32-58 | `runAllTests()`, `runTestsByCategory()` |
| 单测试执行 | 60-83 | `runSingleTest()` 含计时和异常处理 |
| 断言方法 | 85-120 | 5 种断言实现 |
| 日志系统 | 122-131 | `log()` 方法，输出到 DOM |
| 结果清理 | 133-153 | `clearResults()` 重置状态 |
| DOM 更新 | 155-187 | `updateTestDisplay()`, `updateSummary()` |
| Mock 容器 | 194-205 | `createMockContainer()` 辅助函数 |
| API 配置测试 | 207-233 | 4 个测试用例 |
| API 服务测试 | 235-273 | 4 个测试用例 |
| WebSocket 测试 | 275-293 | 3 个测试用例 |
| 姿态服务测试 | 295-327 | 3 个测试用例 |
| 健康服务测试 | 329-360 | 3 个测试用例 |
| UI 组件测试 | 362-416 | 5 个测试用例 |
| 集成测试 | 418-443 | 3 个测试用例 |
| 事件绑定 | 445-474 | DOMContentLoaded 回调 |
| 导出 | 476 | `testRunner` 单例导出 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

| 模块 | 导入路径 | 使用场景 |
|------|----------|----------|
| `API_CONFIG` | `../config/api.config.js` | 验证端点配置结构 |
| `buildApiUrl` | `../config/api.config.js` | 测试 URL 构建逻辑 |
| `buildWsUrl` | `../config/api.config.js` | 测试 WebSocket URL 构建 |
| `apiService` | `../services/api.service.js` | 验证 HTTP 方法、认证、拦截器 |
| `wsService` | `../services/websocket.service.js` | 验证 WS 方法、ID 生成、连接状态 |
| `poseService` | `../services/pose.service.js` | 验证姿态服务方法和订阅机制 |
| `healthService` | `../services/health.service.js` | 验证健康服务方法和状态判断 |
| `TabManager` | `../components/TabManager.js` | 验证 UI 组件交互 |

### 5.2 运行时依赖（浏览器 API）

| API | 用途 |
|-----|------|
| `document.getElementById()` | 获取测试展示容器和输出元素 |
| `document.createElement()` | 创建 Mock DOM 结构和测试元素 |
| `document.querySelector()` | TabManager 测试中查询元素 |
| `document.addEventListener()` | 绑定按钮点击事件 |
| `Date.now()` | 测试计时和 ID 生成 |
| `window` | 后端检测器中使用 `window.location` |

### 5.3 与 Mock 服务器的协作

测试运行器本身不直接依赖 `mock-server.js`，但在 `integration-test.html` 中，Mock 服务器通过拦截 `window.fetch` 和 `window.WebSocket` 为测试提供模拟数据：

```javascript
// mock-server.js 核心机制
class MockServer {
  interceptFetch() {
    this.originalFetch = window.fetch;
    window.fetch = async (url, options) => {
      // 拦截并返回模拟数据
    };
  }
  
  interceptWebSocket() {
    this.originalWebSocket = window.WebSocket;
    window.WebSocket = class MockWebSocket extends EventTarget {
      // 模拟 WebSocket 行为
    };
  }
}
```

### 5.4 与主应用的关联

测试运行器验证的模块被主应用 (`ui/app.js`) 直接使用：

```javascript
// app.js 导入链
import { TabManager } from './components/TabManager.js';
import { apiService } from './services/api.service.js';
import { wsService } from './services/websocket.service.js';
import { healthService } from './services/health.service.js';
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 风险 1：无真实异步测试

**问题**：所有测试用例均为同步执行，未测试真实的异步 HTTP/WebSocket 交互。

```javascript
// 当前测试仅验证方法存在性
testRunner.test('apiService has required methods', 'apiService', () => {
  testRunner.assert(typeof apiService.get === 'function', 'get method should exist');
  // ... 未实际调用 API
});
```

**影响**：无法发现实际网络请求中的问题（CORS、超时、错误处理等）。

#### 风险 2：测试间状态污染

**问题**：服务单例在测试间共享状态，可能导致测试依赖执行顺序。

```javascript
// apiService 是单例
export const apiService = new ApiService();

// 测试 A 设置 token
apiService.setAuthToken('api-token');

// 测试 B 可能受残留状态影响
```

**影响**：测试隔离性不足，可能出现 flaky tests。

#### 风险 3：DOM 依赖硬编码

**问题**：测试运行器依赖特定 ID 的 DOM 元素，若 HTML 结构变更会导致测试展示失败。

```javascript
// 硬编码 ID
const outputElement = document.getElementById('testOutput');
const container = document.getElementById(`${test.category}Tests`);
```

**影响**：HTML 与测试逻辑耦合，维护成本高。

#### 风险 4：无测试覆盖率统计

**问题**：缺乏代码覆盖率报告，无法量化测试完整性。

**影响**：难以识别未测试的代码路径。

#### 风险 5：浏览器兼容性

**问题**：使用原生 ES Modules，在旧版浏览器（IE11、旧 Safari）中无法运行。

**影响**：测试环境受限，无法覆盖所有目标用户环境。

### 6.2 边界情况

| 边界场景 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| 测试函数抛出非 Error 对象 | 使用 `error.message` 可能为 undefined | 错误展示为 `undefined` |
| DOM 元素不存在 | 静默跳过（`if (!container) return`） | 测试"通过"但无视觉反馈 |
| 大量测试并发执行 | 串行执行（`for...of` + `await`） | 执行时间长，无并行优化 |
| 测试名称重复 | 后注册的覆盖前者的 DOM 元素 | 多个测试共享同一 DOM 节点 |
| 页面未完全加载时执行 | 依赖 `DOMContentLoaded` 事件绑定 | 若外部提前调用会失败 |

### 6.3 改进建议

#### 建议 1：增加异步测试支持

```javascript
// 扩展现有框架支持 async 测试
testRunner.test('apiService fetches data correctly', 'apiService', async () => {
  const mockServer = new MockServer();
  mockServer.start();
  
  try {
    const data = await apiService.get('/api/v1/pose/current');
    testRunner.assert(data.timestamp, 'Response should have timestamp');
    testRunner.assert(Array.isArray(data.persons), 'Persons should be an array');
  } finally {
    mockServer.stop();
  }
});
```

#### 建议 2：实现测试隔离机制

```javascript
// 添加 setup/teardown 钩子
testRunner.test('name', 'category', {
  setup: () => {
    // 每个测试前重置服务状态
    apiService.setAuthToken(null);
    poseService.poseSubscribers = [];
  },
  test: () => { /* ... */ },
  teardown: () => {
    // 清理副作用
  }
});
```

#### 建议 3：引入覆盖率收集

```javascript
// 使用原生 Coverage API（Chrome DevTools Protocol）
// 或集成 istanbul.js 进行代码插桩
class CoverageReporter {
  async start() {
    this.coverage = await window.__coverage__ || {};
  }
  
  generateReport() {
    // 输出 LCOV 或 HTML 报告
  }
}
```

#### 建议 4：增强错误处理

```javascript
// 改进错误信息提取
runSingleTest(test) {
  try {
    await test.fn();
  } catch (error) {
    const message = error?.message 
      || error?.toString() 
      || 'Unknown error';
    test.error = message;
    // ...
  }
}
```

#### 建议 5：模块化 DOM 绑定

```javascript
// 将 DOM 操作抽象为可配置层
class TestRenderer {
  constructor(config = {}) {
    this.selectors = {
      output: config.outputSelector || 'testOutput',
      container: (category) => config.containerSelector?.(category) || `${category}Tests`,
      ...config.selectors
    };
  }
  
  render(test) { /* ... */ }
}
```

#### 建议 6：集成 CI/CD

```javascript
// 添加命令行执行能力（使用 Puppeteer 或 Playwright）
// 示例：puppeteer-test-runner.js
const puppeteer = require('puppeteer');

(async () => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  
  await page.goto('file:///path/to/test-runner.html');
  
  // 等待测试完成
  await page.waitForFunction(() => {
    return window.testRunner.results.total === window.testRunner.tests.length;
  });
  
  const results = await page.evaluate(() => window.testRunner.results);
  
  if (results.failed > 0) {
    process.exit(1);
  }
  
  await browser.close();
})();
```

---

## 7. 附录：测试用例清单

| # | 名称 | 分类 | 验证目标 |
|---|------|------|----------|
| 1 | API_CONFIG contains required endpoints | apiConfig | ENDPOINTS 结构完整性 |
| 2 | buildApiUrl constructs correct URLs | apiConfig | Query 参数构建 |
| 3 | buildApiUrl handles path parameters | apiConfig | 路径参数替换 |
| 4 | buildWsUrl constructs WebSocket URLs | apiConfig | WS 协议选择 |
| 5 | apiService has required methods | apiService | HTTP 方法存在性 |
| 6 | apiService can set auth token | apiService | 认证令牌设置 |
| 7 | apiService builds correct headers | apiService | 请求头构建 |
| 8 | apiService handles interceptors | apiService | 拦截器注册 |
| 9 | wsService has required methods | websocketService | WS 方法存在性 |
| 10 | wsService generates unique connection IDs | websocketService | ID 唯一性 |
| 11 | wsService manages connection state | websocketService | 连接状态查询 |
| 12 | poseService has required methods | poseService | 姿态方法存在性 |
| 13 | poseService subscription management | poseService | 订阅/取消订阅 |
| 14 | poseService handles pose updates | poseService | 消息通知机制 |
| 15 | healthService has required methods | healthService | 健康方法存在性 |
| 16 | healthService subscription management | healthService | 订阅/取消订阅 |
| 17 | healthService status checking | healthService | 健康状态判断 |
| 18 | TabManager can be instantiated | uiComponent | 构造函数 |
| 19 | TabManager initializes tabs | uiComponent | 初始化方法 |
| 20 | TabManager handles tab switching | uiComponent | 标签切换 |
| 21 | TabManager can enable/disable tabs | uiComponent | 启用/禁用控制 |
| 22 | TabManager can show/hide tabs | uiComponent | 显示/隐藏控制 |
| 23 | Services can be imported together | integration | 模块导入 |
| 24 | Services maintain separate state | integration | 状态隔离 |
| 25 | Configuration is consistent across services | integration | 配置一致性 |

---

## 8. 总结

`ui/tests/test-runner.js` 是一个**轻量级、浏览器原生**的测试框架，为 WiFi DensePose UI 项目提供了基础的单元测试和集成测试能力。其设计哲学是**简单、零依赖、即开即用**，适合快速验证模块接口和基础功能。

**核心优势**：
- 无需构建工具，浏览器直接运行
- 与被测代码共享同一运行时环境
- 实时可视化测试结果

**主要局限**：
- 缺乏异步测试能力
- 测试隔离性不足
- 无覆盖率统计
- 与 DOM 结构强耦合

**适用场景**：
- 开发阶段快速验证接口变更
- 演示环境功能冒烟测试
- 教学/文档示例展示

**不适用场景**：
- 复杂异步逻辑的深度测试
- CI/CD 自动化质量门禁
- 大规模回归测试
