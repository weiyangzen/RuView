# UI/tests 目录深度研究报告

## 1. 场景与职责

### 1.1 目录定位
`ui/tests/` 目录是 WiFi DensePose 项目前端测试套件的核心载体，负责为整个 UI 层提供自动化测试能力。该目录位于 `ui/` 模块下，与 `components/`、`services/`、`config/`、`utils/` 等核心模块平行，是项目质量保障体系的重要组成部分。

### 1.2 核心职责

| 职责维度 | 具体描述 |
|---------|---------|
| **单元测试** | 对 API 配置、服务层、UI 组件进行独立单元测试 |
| **集成测试** | 验证多服务协同工作、模块间交互的正确性 |
| **Mock 测试** | 提供 Mock 服务器能力，支持无后端环境下的前端开发测试 |
| **回归测试** | 通过自动化测试套件防止代码回归 |
| **开发辅助** | 为开发者提供实时的组件功能验证界面 |

### 1.3 使用场景

1. **开发阶段**：开发者在实现新功能时，通过测试页面验证组件行为
2. **CI/CD 阶段**：作为自动化测试的一部分，在构建流程中执行
3. **调试阶段**：通过集成测试页面与 Mock 服务器诊断问题
4. **无后端开发**：当后端服务不可用时，使用 Mock 模式继续前端开发

---

## 2. 功能点目的

### 2.1 文件功能矩阵

| 文件 | 类型 | 核心功能 |
|-----|------|---------|
| `test-runner.js` | ES Module | 核心测试框架，提供测试注册、执行、断言、报告功能 |
| `test-runner.html` | HTML | 单元测试与集成测试的可视化运行界面 |
| `integration-test.html` | HTML | 全功能集成测试页面，包含 Mock 服务器控制面板 |

### 2.2 test-runner.js 功能详解

#### 2.2.1 TestRunner 类架构

```
TestRunner
├── 测试管理
│   ├── test(name, category, fn)     # 注册测试用例
│   ├── runAllTests()                # 执行全部测试
│   ├── runTestsByCategory(category) # 按类别执行
│   └── runSingleTest(test)          # 执行单个测试
├── 断言库
│   ├── assert(condition, message)
│   ├── assertEqual(actual, expected)
│   ├── assertNotEqual(actual, unexpected)
│   ├── assertThrows(fn)
│   └── assertRejects(promise)
├── 结果统计
│   ├── results: {total, passed, failed, pending}
│   ├── output: 日志数组
│   └── updateSummary()              # 更新 UI 统计
└── UI 渲染
    ├── updateTestDisplay(test)      # 更新单个测试显示
    └── log(message)                 # 输出日志到界面
```

#### 2.2.2 测试分类体系

| 分类标识 | 测试目标 | 用例数量 |
|---------|---------|---------|
| `apiConfig` | API 配置模块 | 4 个 |
| `apiService` | API 服务层 | 4 个 |
| `websocketService` | WebSocket 服务 | 3 个 |
| `poseService` | 姿态检测服务 | 3 个 |
| `healthService` | 健康检查服务 | 3 个 |
| `uiComponent` | UI 组件（TabManager） | 5 个 |
| `integration` | 集成测试 | 3 个 |

**总计：25 个测试用例**

### 2.3 integration-test.html 功能详解

#### 2.3.1 测试控制面板功能

| 功能按钮 | 对应函数 | 用途 |
|---------|---------|------|
| Toggle Mock Mode | `toggleMockMode()` | 启用/禁用 Mock 服务器 |
| Check Backend Status | `checkBackendStatus()` | 检测真实后端可用性 |
| Test Health API | `testHealthAPI()` | 测试健康检查端点 |
| Test Pose API | `testPoseAPI()` | 测试姿态检测端点 |
| Test WebSocket | `testWebSocketStream()` | 测试 WebSocket 流 |
| Full Integration Test | `testFullIntegration()` | 执行完整集成测试 |
| Simulate Errors | `simulateErrors()` | 模拟服务端错误 |

---

## 3. 具体技术实现

### 3.1 测试框架实现机制

#### 3.1.1 测试注册与执行流程

```javascript
// 1. 测试注册阶段
testRunner.test('API_CONFIG contains required endpoints', 'apiConfig', () => {
  testRunner.assert(API_CONFIG.ENDPOINTS, 'ENDPOINTS should exist');
  // ...
});

// 2. 测试执行阶段（异步串行执行）
async runAllTests() {
  for (const test of this.tests) {
    await this.runSingleTest(test);  // 串行执行，避免副作用干扰
  }
}

// 3. 单个测试执行
async runSingleTest(test) {
  const startTime = Date.now();
  try {
    await test.fn();  // 执行测试函数
    test.status = 'pass';
  } catch (error) {
    test.status = 'fail';
    test.error = error.message;
  }
}
```

#### 3.1.2 断言实现原理

```javascript
// 基础断言 - 条件判断
assert(condition, message) {
  if (!condition) {
    throw new Error(message || 'Assertion failed');
  }
}

// 相等断言 - 严格相等比较
assertEqual(actual, expected, message) {
  if (actual !== expected) {
    throw new Error(message || `Expected ${expected}, got ${actual}`);
  }
}

// 异常断言 - 验证函数抛出异常
assertThrows(fn, message) {
  try {
    fn();
    throw new Error(message || 'Expected function to throw');
  } catch (error) {
    // Expected - 捕获到异常表示测试通过
  }
}
```

### 3.2 Mock 服务器技术实现

#### 3.2.1 请求拦截机制

```javascript
// 保存原始 fetch
this.originalFetch = window.fetch;

// 替换为 Mock 实现
window.fetch = async (url, options = {}) => {
  const method = options.method || 'GET';
  const path = new URL(url, window.location.origin).pathname;
  const key = `${method.toUpperCase()} ${path}`;
  
  if (this.endpoints.has(key)) {
    const handler = this.endpoints.get(key);
    const delay = Math.random() * 100 + 50;  // 50-150ms 模拟延迟
    
    await new Promise(resolve => setTimeout(resolve, delay));
    const data = handler(options);
    
    return new Response(JSON.stringify(data), {
      status: 200,
      headers: { 'Content-Type': 'application/json' }
    });
  }
  
  // 未匹配到 Mock 端点，回退到真实请求
  return this.originalFetch(url, options);
};
```

#### 3.2.2 WebSocket Mock 实现

```javascript
// 继承 EventTarget 实现标准 WebSocket 接口
class MockWebSocket extends EventTarget {
  constructor(url, protocols) {
    super();
    this.url = url;
    this.readyState = WebSocket.CONNECTING;
    
    // 模拟异步连接建立
    setTimeout(() => {
      this.readyState = WebSocket.OPEN;
      this.dispatchEvent(new Event('open'));
      this.startMockData();  // 启动模拟数据流
    }, 100);
  }
  
  // 模拟周期性姿态数据推送
  startMockData() {
    if (this.url.includes('/stream/pose')) {
      this.poseInterval = setInterval(() => {
        this.dispatchEvent(new MessageEvent('message', {
          data: JSON.stringify({
            type: 'pose_data',
            timestamp: new Date().toISOString(),
            zone_id: 'zone_1',
            data: { pose: { persons: [...] } }
          })
        }));
      }, 1000);
    }
  }
}
```

### 3.3 关键数据结构

#### 3.3.1 测试结果数据结构

```javascript
{
  // 统计信息
  results: {
    total: 25,    // 总测试数
    passed: 23,   // 通过数
    failed: 2,    // 失败数
    pending: 0    // 待执行数
  },
  
  // 单个测试结构
  tests: [{
    name: 'API_CONFIG contains required endpoints',
    category: 'apiConfig',
    fn: Function,      // 测试函数
    status: 'pass',    // pending | pass | fail
    error: undefined   // 失败时的错误信息
  }],
  
  // 日志输出
  output: ['Starting test suite...', 'Running: ...', '  ✓ PASS (12ms)']
}
```

#### 3.3.2 Mock 端点注册表

```javascript
// 端点键值对存储
endpoints: Map {
  'GET /health/health' => Function,
  'GET /api/v1/pose/current' => Function,
  'POST /api/v1/stream/start' => Function,
  // ...
}
```

### 3.4 测试覆盖的 API 端点

| 端点 | 方法 | Mock 响应 |
|-----|------|----------|
| `/health/health` | GET | 系统健康状态（含组件状态、系统指标） |
| `/health/ready` | GET | 就绪检查（数据库、硬件、推理引擎） |
| `/health/live` | GET | 存活检查 |
| `/health/version` | GET | 版本信息 |
| `/api/v1/info` | GET | API 信息（功能特性、区域、路由器） |
| `/api/v1/status` | GET | 服务状态、流统计 |
| `/api/v1/pose/current` | GET | 当前姿态数据（含随机生成的人员） |
| `/api/v1/pose/zones/summary` | GET | 区域占用摘要 |
| `/api/v1/pose/stats` | GET | 检测统计 |
| `/api/v1/stream/status` | GET | 流状态 |
| `/api/v1/stream/start` | POST | 启动流 |
| `/api/v1/stream/stop` | POST | 停止流 |

---

## 4. 关键代码路径与文件引用

### 4.1 测试执行流程图

```
test-runner.html
    │
    ├── 加载 test-runner.js (type="module")
    │       │
    │       ├── 导入依赖模块
    │       │   ├── ../config/api.config.js
    │       │   ├── ../services/api.service.js
    │       │   ├── ../services/websocket.service.js
    │       │   ├── ../services/pose.service.js
    │       │   ├── ../services/health.service.js
    │       │   └── ../components/TabManager.js
    │       │
    │       ├── 实例化 TestRunner
    │       ├── 注册 25 个测试用例
    │       └── DOMContentLoaded 时绑定事件
    │
    └── 用户交互
            │
            ├── 点击 "Run All Tests"
            │   └── testRunner.runAllTests()
            │
            ├── 点击 "Run Unit Tests"
            │   └── 循环执行 apiConfig, apiService, websocketService,
            │       poseService, healthService, uiComponent 类别
            │
            ├── 点击 "Run Integration Tests"
            │   └── testRunner.runTestsByCategory('integration')
            │
            └── 点击 "Clear Results"
                └── testRunner.clearResults()
```

### 4.2 集成测试页面流程

```
integration-test.html
    │
    ├── 加载 ../style.css
    │
    ├── 内联模块脚本
    │   ├── 导入 ../utils/mock-server.js
    │   ├── 导入 ../app.js (WiFiDensePoseApp)
    │   ├── 导入 ../config/api.config.js
    │   └── 导入 ../utils/backend-detector.js
    │
    ├── DOMContentLoaded
    │   ├── 执行 checkBackendStatus() - 检测后端
    │   └── 初始化 WiFiDensePoseApp
    │
    └── 测试控制面板交互
            ├── toggleMockMode() - 切换 Mock 模式
            ├── testHealthAPI() - 测试 /health/health
            ├── testPoseAPI() - 测试 /api/v1/pose/current
            ├── testWebSocketStream() - 测试 ws://.../stream/pose
            ├── testFullIntegration() - 完整测试流程
            └── simulateErrors() - 模拟错误响应
```

### 4.3 核心代码引用关系

```
ui/tests/test-runner.js
├── 导入链
│   ├── ../config/api.config.js
│   │   └── 导出: API_CONFIG, buildApiUrl, buildWsUrl
│   │
│   ├── ../services/api.service.js
│   │   └── 导出: apiService (ApiService 单例)
│   │       └── 依赖: API_CONFIG, backendDetector
│   │
│   ├── ../services/websocket.service.js
│   │   └── 导出: wsService (WebSocketService 单例)
│   │       └── 依赖: API_CONFIG, backendDetector
│   │
│   ├── ../services/pose.service.js
│   │   └── 导出: poseService (PoseService 单例)
│   │       └── 依赖: API_CONFIG, apiService, wsService
│   │
│   ├── ../services/health.service.js
│   │   └── 导出: healthService (HealthService 单例)
│   │       └── 依赖: API_CONFIG, apiService
│   │
│   └── ../components/TabManager.js
│       └── 导出: TabManager 类
│
└── 测试执行时
    ├── 调用 apiService.setAuthToken()
    ├── 调用 apiService.getHeaders()
    ├── 调用 wsService.generateId()
    ├── 调用 poseService.subscribeToPoseUpdates()
    ├── 调用 healthService.subscribeToHealth()
    └── 调用 TabManager 实例方法
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

| 依赖路径 | 类型 | 用途 |
|---------|------|------|
| `../config/api.config.js` | 配置 | API 端点定义、URL 构建函数 |
| `../services/api.service.js` | 服务 | HTTP 请求封装、拦截器管理 |
| `../services/websocket.service.js` | 服务 | WebSocket 连接管理、心跳、重连 |
| `../services/pose.service.js` | 服务 | 姿态数据获取、流管理 |
| `../services/health.service.js` | 服务 | 健康检查、监控 |
| `../components/TabManager.js` | 组件 | 标签页管理组件 |
| `../utils/mock-server.js` | 工具 | Mock 服务器（仅 integration-test.html） |
| `../utils/backend-detector.js` | 工具 | 后端可用性检测 |
| `../app.js` | 应用 | WiFiDensePoseApp 主类 |

### 5.2 运行时依赖（浏览器 API）

| API | 用途 |
|-----|------|
| `fetch` | HTTP 请求（被 Mock 拦截） |
| `WebSocket` | WebSocket 连接（被 Mock 拦截） |
| `document` | DOM 操作、事件监听 |
| `window` | 全局状态、location 获取 |
| `localStorage` | 潜在的配置持久化 |
| `performance.now()` | 测试耗时测量 |

### 5.3 被调用方（谁在使用 tests）

```
调用方分析:
├── 开发者
│   ├── 手动打开 test-runner.html 执行测试
│   └── 手动打开 integration-test.html 进行集成测试
│
├── 开发服务器
│   └── 可能通过脚本启动测试页面
│
└── CI/CD 流程（潜在）
    └── 可通过 Puppeteer/Playwright 加载 test-runner.html 执行自动化测试
```

### 5.4 配置依赖

```javascript
// API_CONFIG 关键配置项
{
  BASE_URL: window.location.origin,  // 自动检测
  MOCK_SERVER: {
    ENABLED: false,      // 默认禁用 Mock
    AUTO_DETECT: false   // 自动检测关闭
  },
  ENDPOINTS: {
    HEALTH: { SYSTEM: '/health/health', ... },
    POSE: { CURRENT: '/api/v1/pose/current', ... },
    STREAM: { WS_POSE: '/api/v1/stream/pose', ... }
  },
  WS_CONFIG: {
    RECONNECT_DELAY: 5000,
    MAX_RECONNECT_ATTEMPTS: 5,
    PING_INTERVAL: 30000
  }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 6.1.1 高风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| **无自动化 CI 集成** | 测试仅能通过浏览器手动运行 | 无法阻止回归问题进入主分支 |
| **Mock 与真实后端差异** | Mock 数据格式可能与真实后端不一致 | 测试通过但生产环境出错 |
| **测试间状态污染** | 测试按类别执行时共享全局状态 | 测试顺序可能影响结果 |

#### 6.1.2 中风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| **缺少覆盖率报告** | 无法量化测试覆盖程度 | 难以评估测试充分性 |
| **异步测试无超时控制** | `runSingleTest` 无超时机制 | 测试可能无限挂起 |
| **DOM 依赖硬编码** | 测试 HTML 元素 ID 硬编码 | 重构 UI 时测试易损坏 |

### 6.2 边界条件

#### 6.2.1 已处理的边界

```javascript
// 1. WebSocket 连接状态边界
if (connection.status !== 'connected') {
  throw new Error(`Connection ${connectionId} is not connected`);
}

// 2. 后端不可用时的静默处理
this.getSystemHealth().catch(() => {
  this._backendUnavailable = true;  // 标记后端不可用，停止轮询
});

// 3. 重连次数限制
shouldReconnect(url) {
  const attempts = this.reconnectAttempts.get(url) || 0;
  return attempts < this.config.maxReconnectAttempts;
}
```

#### 6.2.2 未处理的边界

1. **网络异常恢复测试**：未测试网络断开后恢复的场景
2. **大数据量测试**：未测试大量人员检测时的性能
3. **浏览器兼容性**：测试框架依赖现代 ES Module，旧浏览器不支持
4. **并发测试执行**：当前测试串行执行，未验证并发场景

### 6.3 改进建议

#### 6.3.1 高优先级改进

| 建议 | 实施方案 | 预期收益 |
|-----|---------|---------|
| **接入 CI/CD** | 使用 Puppeteer 在 GitHub Actions 中运行测试 | 防止回归，保障代码质量 |
| **添加测试超时** | 为 `runSingleTest` 添加 5 秒超时 | 防止测试挂起 |
| **状态隔离** | 每个测试前重置服务状态 | 消除测试间干扰 |

#### 6.3.2 中优先级改进

```javascript
// 建议：添加测试超时机制
async runSingleTest(test) {
  const TIMEOUT = 5000;
  const timeoutPromise = new Promise((_, reject) => {
    setTimeout(() => reject(new Error('Test timeout')), TIMEOUT);
  });
  
  try {
    await Promise.race([test.fn(), timeoutPromise]);
    test.status = 'pass';
  } catch (error) {
    test.status = 'fail';
    test.error = error.message;
  }
}

// 建议：添加覆盖率报告
// 使用 Istanbul.js 或 c8 生成覆盖率报告
// 在 CI 中设置覆盖率阈值（如 80%）
```

#### 6.3.3 低优先级改进

| 建议 | 说明 |
|-----|------|
| **可视化测试报告** | 生成 HTML 测试报告，包含趋势图表 |
| **性能基准测试** | 添加 FPS、内存使用等性能指标测试 |
| **快照测试** | 对 UI 组件进行视觉回归测试 |
| **模糊测试** | 对 API 输入进行随机数据测试 |

### 6.4 技术债务

| 债务项 | 严重程度 | 说明 |
|-------|---------|------|
| 全局状态依赖 | 中 | `window.app`, `window.mockServer` 全局暴露 |
| 硬编码选择器 | 低 | `#testOutput`, `#totalTests` 等 ID 硬编码 |
| 缺乏类型定义 | 低 | 无 TypeScript 类型，IDE 提示有限 |
| 测试数据固定 | 低 | Mock 数据使用随机数，结果不可重现 |

---

## 7. 附录

### 7.1 测试用例清单

#### API Configuration Tests (4)
1. API_CONFIG contains required endpoints
2. buildApiUrl constructs correct URLs
3. buildApiUrl handles path parameters
4. buildWsUrl constructs WebSocket URLs

#### API Service Tests (4)
1. apiService has required methods
2. apiService can set auth token
3. apiService builds correct headers
4. apiService handles interceptors

#### WebSocket Service Tests (3)
1. wsService has required methods
2. wsService generates unique connection IDs
3. wsService manages connection state

#### Pose Service Tests (3)
1. poseService has required methods
2. poseService subscription management
3. poseService handles pose updates

#### Health Service Tests (3)
1. healthService has required methods
2. healthService subscription management
3. healthService status checking

#### UI Component Tests (5)
1. TabManager can be instantiated
2. TabManager initializes tabs
3. TabManager handles tab switching
4. TabManager can enable/disable tabs
5. TabManager can show/hide tabs

#### Integration Tests (3)
1. Services can be imported together
2. Services maintain separate state
3. Configuration is consistent across services

### 7.2 文件变更历史

| 文件 | 行数 | 最后修改 | 主要功能 |
|-----|------|---------|---------|
| test-runner.js | 476 | 2025-04-04 | 核心测试框架 |
| test-runner.html | 228 | 2025-04-04 | 测试运行界面 |
| integration-test.html | 578 | 2025-04-04 | 集成测试页面 |

---

*文档生成时间: 2026-04-05*
*研究范围: ui/tests/ 目录及其直接依赖*
*执行器: kimi (k2p5)*
