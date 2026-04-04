# WiFi DensePose UI Tests 深度研究文档

**研究范围**: `/home/sansha/Github/RuView/ui/tests/`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 一、场景与职责

### 1.1 目录定位
`ui/tests/` 是 WiFi DensePose 前端 UI 的测试基础设施目录，为整个 UI 模块提供客户端测试能力。该目录包含两类测试工具：

1. **单元测试框架** (`test-runner.js` + `test-runner.html`): 提供模块级单元测试能力
2. **集成测试环境** (`integration-test.html`): 提供端到端集成测试能力

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 模块验证 | 验证 API 配置、服务类、UI 组件的功能正确性 |
| 依赖隔离 | 通过 Mock Server 隔离后端依赖，支持离线测试 |
| 回归测试 | 确保代码变更不破坏现有功能 |
| 开发辅助 | 为开发者提供快速验证代码改动的工具 |

### 1.3 运行环境
- **浏览器环境**: 纯前端测试，依赖浏览器 DOM 和 ES6 Module 系统
- **无 Node.js 依赖**: 不使用 Jest/Mocha 等 Node 测试框架
- **实时交互**: 通过 HTML 界面展示测试结果，支持手动触发

---

## 二、功能点目的

### 2.1 单元测试框架 (test-runner.js)

#### 2.1.1 测试分类体系
测试用例按功能域划分为 7 个类别：

| 类别 | 测试数量 | 覆盖模块 | 测试重点 |
|------|----------|----------|----------|
| `apiConfig` | 4 | `api.config.js` | URL 构建、参数处理、协议切换 |
| `apiService` | 4 | `api.service.js` | HTTP 方法、认证、拦截器 |
| `websocketService` | 3 | `websocket.service.js` | 连接管理、ID 生成、状态追踪 |
| `poseService` | 3 | `pose.service.js` | 数据获取、订阅机制、更新通知 |
| `healthService` | 3 | `health.service.js` | 健康检查、订阅、状态判断 |
| `uiComponent` | 5 | `TabManager.js` | 标签切换、启用/禁用、显示控制 |
| `integration` | 3 | 多模块 | 服务间协作、配置一致性 |

#### 2.1.2 断言库实现
内置轻量级断言系统，支持 5 种断言类型：

```javascript
// 基础断言
assert(condition, message)

// 相等/不等断言
assertEqual(actual, expected, message)
assertNotEqual(actual, unexpected, message)

// 异常断言
assertThrows(fn, message)           // 同步函数
assertRejects(promise, message)     // 异步 Promise
```

#### 2.1.3 测试执行模式
- **Run All Tests**: 执行全部 25 个测试用例
- **Run Unit Tests**: 仅执行 6 个单元测试类别（排除 integration）
- **Run Integration Tests**: 仅执行 3 个集成测试用例
- **Clear Results**: 重置测试状态和 UI 显示

### 2.2 集成测试环境 (integration-test.html)

#### 2.2.1 测试控制能力
提供 7 个全局测试函数：

| 函数 | 功能 | 依赖模块 |
|------|------|----------|
| `toggleMockMode()` | 切换 Mock/真实后端 | `mock-server.js`, `backend-detector.js` |
| `checkBackendStatus()` | 检测后端可用性 | `backend-detector.js` |
| `testHealthAPI()` | 测试健康检查 API | Mock Server 或真实后端 |
| `testPoseAPI()` | 测试姿态检测 API | Mock Server 或真实后端 |
| `testWebSocketStream()` | 测试 WebSocket 流 | Mock Server 或真实后端 |
| `testFullIntegration()` | 执行完整集成测试 | 全部服务 |
| `simulateErrors()` | 模拟服务端错误 | `mockServer.simulateError()` |

#### 2.2.2 Mock 数据生成
Mock Server 生成符合 COCO 格式的 17 点人体关键点数据：

```javascript
// 关键点顺序（COCO 标准）
['nose', 'left_eye', 'right_eye', 'left_ear', 'right_ear',
 'left_shoulder', 'right_shoulder', 'left_elbow', 'right_elbow',
 'left_wrist', 'right_wrist', 'left_hip', 'right_hip',
 'left_knee', 'right_knee', 'left_ankle', 'right_ankle']
```

---

## 三、具体技术实现

### 3.1 测试框架架构

```
┌─────────────────────────────────────────────────────────────┐
│                    TestRunner (test-runner.js)               │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   TestCase   │  │   TestCase   │  │   TestCase   │  ...  │
│  │  {name, fn}  │  │  {name, fn}  │  │  {name, fn}  │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
├─────────────────────────────────────────────────────────────┤
│  Assertion API: assert, assertEqual, assertThrows, ...      │
├─────────────────────────────────────────────────────────────┤
│  Results Tracking: total, passed, failed, pending           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              TestRunner UI (test-runner.html)                │
├─────────────────────────────────────────────────────────────┤
│  - Category-based test display                               │
│  - Real-time status updates (pass/fail/pending)             │
│  - Summary statistics dashboard                              │
│  - Execution log output                                      │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 测试用例结构
```javascript
{
  name: "API_CONFIG contains required endpoints",  // 测试名称
  category: "apiConfig",                            // 所属类别
  fn: () => { ... },                                // 测试函数
  status: "pending",                                // 执行状态
  error: undefined                                  // 错误信息（失败时）
}
```

#### 3.2.2 测试结果统计
```javascript
{
  total: 25,    // 已执行总数
  passed: 23,   // 通过数
  failed: 2,    // 失败数
  pending: 0    // 待执行数
}
```

#### 3.2.3 Mock 服务器状态
```javascript
{
  endpoints: Map<string, Function>,     // 端点处理器映射
  websockets: Set<WebSocket>,           // 活跃 WebSocket 连接
  isRunning: boolean,                   // 运行状态
  originalFetch: Function,              // 原始 fetch 备份
  originalWebSocket: Function           // 原始 WebSocket 备份
}
```

### 3.3 核心流程实现

#### 3.3.1 测试执行流程
```javascript
async runSingleTest(test) {
  const startTime = Date.now();
  try {
    await test.fn();                          // 执行测试函数
    test.status = 'pass';
    this.results.passed++;
  } catch (error) {
    test.status = 'fail';
    test.error = error.message;
    this.results.failed++;
  } finally {
    this.results.total++;
    this.updateTestDisplay(test);            // 更新 UI
  }
}
```

#### 3.3.2 Mock 请求拦截流程
```javascript
interceptFetch() {
  this.originalFetch = window.fetch;
  window.fetch = async (url, options) => {
    const key = `${method} ${path}`;
    if (this.endpoints.has(key)) {
      const handler = this.endpoints.get(key);
      await simulateNetworkDelay();          // 50-150ms 延迟
      const data = handler(options);
      return new Response(JSON.stringify(data), { status: 200 });
    }
    return this.originalFetch(url, options); // 透传到真实后端
  };
}
```

#### 3.3.3 WebSocket Mock 实现
```javascript
class MockWebSocket extends EventTarget {
  constructor(url) {
    super();
    this.url = url;
    this.readyState = WebSocket.CONNECTING;
    
    // 模拟连接建立
    setTimeout(() => {
      this.readyState = WebSocket.OPEN;
      this.dispatchEvent(new Event('open'));
      this.startMockData();                  // 启动数据流
    }, 100);
  }
  
  startMockData() {
    if (this.url.includes('/stream/pose')) {
      this.poseInterval = setInterval(() => {
        // 每 1000ms 发送模拟姿态数据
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

### 3.4 协议与接口

#### 3.4.1 测试框架暴露的公共 API
```javascript
// test-runner.js 导出
export { testRunner };  // TestRunner 单例实例

// 全局测试函数（integration-test.html）
window.toggleMockMode()
window.checkBackendStatus()
window.testHealthAPI()
window.testPoseAPI()
window.testWebSocketStream()
window.testFullIntegration()
window.simulateErrors()
```

#### 3.4.2 Mock Server API
```javascript
// 端点管理
addEndpoint(method, path, handler)
simulateError(method, path, status, message)
addSlowEndpoint(method, path, handler, delay)
addCustomResponse(method, path, response)

// 生命周期
start()      // 启动拦截
stop()       // 恢复原始 fetch/WebSocket

// 数据生成
generateMockPersons(count)
generateMockKeypoints()
```

---

## 四、关键代码路径与文件引用

### 4.1 测试文件结构

```
ui/tests/
├── test-runner.js          # 核心测试框架 (476 lines)
├── test-runner.html        # 单元测试 UI (228 lines)
└── integration-test.html   # 集成测试环境 (578 lines)
```

### 4.2 依赖关系图

```
test-runner.js
├── ../config/api.config.js       # API 配置
├── ../services/api.service.js    # HTTP 服务
├── ../services/websocket.service.js  # WebSocket 服务
├── ../services/pose.service.js   # 姿态检测服务
├── ../services/health.service.js # 健康检查服务
└── ../components/TabManager.js   # UI 组件

integration-test.html
├── ../utils/mock-server.js       # Mock 服务器
├── ../utils/backend-detector.js  # 后端检测
├── ../app.js                     # 主应用
└── ../style.css                  # 样式
```

### 4.3 关键代码位置

#### 4.3.1 测试注册与执行
- **文件**: `test-runner.js`
- **测试注册**: Lines 207-443（各类别测试用例定义）
- **执行引擎**: Lines 33-83（`runAllTests`, `runSingleTest`）
- **断言实现**: Lines 86-120

#### 4.3.2 Mock 服务器核心
- **文件**: `ui/utils/mock-server.js`
- **端点定义**: Lines 12-146（`setupDefaultEndpoints`）
- **Fetch 拦截**: Lines 235-269（`interceptFetch`）
- **WebSocket 拦截**: Lines 280-396（`interceptWebSocket`）
- **数据生成**: Lines 149-206（`generateMockPersons`, `generateMockKeypoints`）

#### 4.3.3 后端检测逻辑
- **文件**: `ui/utils/backend-detector.js`
- **可用性检测**: Lines 14-59（`checkBackendAvailability`）
- **Mock 决策**: Lines 63-86（`shouldUseMockServer`）

#### 4.3.4 集成测试控制
- **文件**: `integration-test.html`
- **测试函数**: Lines 382-564（`toggleMockMode`, `testHealthAPI` 等）
- **UI 状态更新**: Lines 541-564（`updateMockIndicator`, `showTestStatus`）

---

## 五、依赖与外部交互

### 5.1 直接依赖模块

| 依赖模块 | 路径 | 用途 | 测试中的角色 |
|----------|------|------|--------------|
| API_CONFIG | `config/api.config.js` | 端点配置、URL 构建 | 验证配置正确性 |
| apiService | `services/api.service.js` | HTTP 请求封装 | 验证方法存在、拦截器工作 |
| wsService | `services/websocket.service.js` | WebSocket 管理 | 验证连接管理、ID 生成 |
| poseService | `services/pose.service.js` | 姿态数据服务 | 验证订阅机制、数据更新 |
| healthService | `services/health.service.js` | 健康检查 | 验证状态监控、订阅通知 |
| TabManager | `components/TabManager.js` | 标签页组件 | 验证 DOM 操作、事件处理 |
| mockServer | `utils/mock-server.js` | Mock 后端 | 提供隔离测试环境 |
| backendDetector | `utils/backend-detector.js` | 后端检测 | 自动选择测试模式 |

### 5.2 浏览器 API 依赖

```javascript
// DOM API
document.getElementById()
document.createElement()
document.querySelectorAll()
document.addEventListener()

// Fetch API
window.fetch

// WebSocket API
window.WebSocket

// URL API
new URL()
URLSearchParams

// Event API
EventTarget
Event
MessageEvent
CloseEvent
```

### 5.3 与主应用的交互

```
┌──────────────────────────────────────────────────────────────┐
│                     Integration Test Page                     │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐      ┌──────────────┐      ┌────────────┐ │
│  │ Test Controls │─────▶│  Mock Server │◀────▶│  App Code  │ │
│  │  (buttons)   │      │ (interceptor)│      │ (services) │ │
│  └──────────────┘      └──────────────┘      └────────────┘ │
│         │                                              │     │
│         │                                              │     │
│         ▼                                              ▼     │
│  ┌──────────────┐                              ┌────────────┐│
│  │  Test Status │                              │  Backend   ││
│  │   Display    │                              │ (optional) ││
│  └──────────────┘                              └────────────┘│
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖率风险
| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 无异步测试 | 中 | 所有测试用例均为同步执行，未验证真实异步流程 |
| 无错误边界测试 | 高 | 未测试服务失败、网络超时等异常情况 |
| 无视觉回归测试 | 中 | Canvas 渲染、CSS 样式未纳入测试范围 |
| 硬编码依赖 | 低 | 测试直接导入服务单例，无法注入 mock |

#### 6.1.2 技术债务
```javascript
// 问题：测试直接修改服务内部状态
apiService.setAuthToken('test-token');
testRunner.assertEqual(apiService.authToken, 'test-token');

// 问题：测试间状态污染风险
// poseService.poseSubscribers 在测试中被修改，可能影响后续测试
```

#### 6.1.3 Mock 服务器限制
- **不支持**: 请求体解析（POST/PUT 数据）
- **不支持**: 复杂查询参数匹配
- **不支持**: 中间件链式处理
- **不支持**: 并发请求模拟

### 6.2 边界条件

#### 6.2.1 已处理的边界
- WebSocket 重连指数退避（`reconnectDelays: [1000, 2000, 4000, ...]`）
- 后端检测 3 秒超时（`AbortController` + `setTimeout`）
- 验证错误上限（`maxValidationErrors: 10`）

#### 6.2.2 未处理的边界
- 浏览器存储配额耗尽（IndexedDB/LocalStorage）
- 大量并发 WebSocket 连接（>100）
- 极端网络延迟（>30s）
- 浏览器标签页休眠后的状态恢复

### 6.3 改进建议

#### 6.3.1 短期改进（1-2 周）

1. **添加测试隔离**
```javascript
// 建议：每个测试前重置服务状态
beforeEach(() => {
  apiService.authToken = null;
  apiService.requestInterceptors = [];
  poseService.poseSubscribers = [];
});
```

2. **异步测试支持**
```javascript
// 建议：添加异步测试辅助方法
async assertResolves(promise, message) {
  try {
    await promise;
  } catch (error) {
    throw new Error(message || `Expected promise to resolve, but rejected: ${error.message}`);
  }
}
```

3. **Mock Server 增强**
```javascript
// 建议：添加请求体验证
addEndpoint('POST', '/api/v1/pose/analyze', (options) => {
  const body = JSON.parse(options.body);
  assert(body.zone_id, 'Request body must contain zone_id');
  return { result: 'success' };
});
```

#### 6.3.2 中期改进（1 个月）

1. **引入可视化测试报告**
   - 生成 HTML 测试报告，包含覆盖率热力图
   - 添加测试历史趋势图表

2. **自动化测试集成**
   - 添加 Playwright/Puppeteer 端到端测试
   - CI/CD 流水线集成（GitHub Actions）

3. **性能基准测试**
```javascript
// 建议：添加性能测试类别
testRunner.test('Pose stream handles 30 FPS', 'performance', async () => {
  const frames = [];
  const unsubscribe = poseService.subscribeToPoseUpdates((update) => {
    frames.push(performance.now());
  });
  
  await delay(1000);
  unsubscribe();
  
  testRunner.assert(frames.length >= 25, 'Should receive at least 25 frames in 1 second');
});
```

#### 6.3.3 长期改进（3 个月）

1. **测试框架升级**
   - 迁移到 Vitest + Playwright 组合
   - 支持组件级单元测试（Vue/React 组件）

2. **Mock 服务器独立化**
   - 将 Mock Server 提取为独立 npm 包
   - 支持 Service Worker 拦截（MSW 模式）

3. **契约测试**
   - 引入 Pact 或类似工具进行消费者驱动契约测试
   - 确保前后端 API 兼容性

### 6.4 关键监控指标

建议添加以下测试健康度指标：

```javascript
// 测试执行时间趋势
const testExecutionTime = {
  apiConfig: 15,      // ms
  apiService: 23,
  websocketService: 8,
  // ...
};

// 测试稳定性评分（最近 10 次执行通过率）
const testStability = {
  'API_CONFIG contains required endpoints': 1.0,
  'apiService can set auth token': 0.9,  // 偶尔失败
  // ...
};
```

---

## 附录：文件引用速查

| 文件名 | 行数 | 核心功能 | 关键行号 |
|--------|------|----------|----------|
| `test-runner.js` | 476 | 测试框架 | 10-188 (类定义), 207-443 (测试用例) |
| `test-runner.html` | 228 | 测试 UI | 154-165 (控制按钮), 189-222 (测试类别) |
| `integration-test.html` | 578 | 集成测试 | 96-106 (控制面板), 376-564 (测试逻辑) |
| `mock-server.js` | 427 | Mock 服务 | 12-146 (端点), 235-396 (拦截器) |
| `backend-detector.js` | 102 | 后端检测 | 14-59 (可用性检测) |
| `api.config.js` | 135 | API 配置 | 9-91 (配置对象), 94-135 (URL 构建) |
| `api.service.js` | 150 | HTTP 服务 | 6-147 (ApiService 类) |
| `websocket.service.js` | 610 | WebSocket | 6-610 (WebSocketService 类) |
| `pose.service.js` | 750 | 姿态服务 | 7-750 (PoseService 类) |
| `health.service.js` | 139 | 健康服务 | 6-139 (HealthService 类) |
| `TabManager.js` | 138 | 标签组件 | 3-138 (TabManager 类) |
| `app.js` | 351 | 主应用 | 14-351 (WiFiDensePoseApp 类) |

---

*文档结束*
