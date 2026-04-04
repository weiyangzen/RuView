# UI Tests 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/ui/tests/`  
**研究时间**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 目录定位

`ui/tests/` 是 WiFi DensePose 项目前端测试基础设施的核心目录，负责为模块化 UI 架构提供完整的测试覆盖。该目录位于 UI 层的最底层支持设施，与 `ui/config/`、`ui/services/`、`ui/components/`、`ui/utils/` 形成完整的测试-实现闭环。

### 1.2 核心职责

| 职责维度 | 描述 |
|---------|------|
| **单元测试** | 对 API 配置、服务层、UI 组件进行隔离测试 |
| **集成测试** | 验证服务间协作、端到端数据流 |
| **Mock 支持** | 提供无后端依赖的测试能力 |
| **回归防护** | 防止代码变更破坏现有功能 |
| **开发辅助** | 为开发者提供实时测试反馈界面 |

### 1.3 使用场景

1. **开发阶段**: 开发者在 `test-runner.html` 中运行测试验证代码变更
2. **CI/CD 阶段**: 自动化测试套件验证构建质量
3. **调试阶段**: `integration-test.html` 提供交互式后端连通性测试
4. **无后端开发**: Mock Server 支持纯前端开发流程

---

## 2. 功能点目的

### 2.1 测试框架 (test-runner.js)

#### 2.1.1 TestRunner 类

**目的**: 提供轻量级、零依赖的浏览器端测试运行器

**核心能力**:
- 测试注册与分类管理
- 异步测试执行
- 断言库实现
- 实时结果展示
- 分类批量执行

**设计决策**:
```javascript
// 采用单例模式，避免测试状态冲突
const testRunner = new TestRunner();

// 测试用例结构
{
  name: "测试名称",
  category: "apiConfig",  // 支持分类执行
  fn: testFn,             // 异步测试函数
  status: 'pending'       // pending/pass/fail
}
```

#### 2.1.2 断言方法

| 方法 | 用途 |
|-----|------|
| `assert(condition, message)` | 基础布尔断言 |
| `assertEqual(actual, expected)` | 严格相等比较 |
| `assertNotEqual(actual, unexpected)` | 不等断言 |
| `assertThrows(fn)` | 异常抛出断言 |
| `assertRejects(promise)` | Promise 拒绝断言 |

### 2.2 测试分类体系

```
apiConfig         - API 配置测试 (URL 构建、端点定义)
apiService        - API 服务测试 (HTTP 方法、拦截器、认证)
websocketService  - WebSocket 服务测试 (连接管理、ID 生成)
poseService       - 姿态服务测试 (订阅模式、数据更新)
healthService     - 健康服务测试 (状态检查、订阅)
uiComponent       - UI 组件测试 (TabManager 行为)
integration       - 跨服务集成测试
```

### 2.3 集成测试界面 (integration-test.html)

**目的**: 提供交互式后端连通性验证工具

**测试功能**:
- Mock 模式切换 (`toggleMockMode`)
- 后端状态检查 (`checkBackendStatus`)
- Health API 测试 (`testHealthAPI`)
- Pose API 测试 (`testPoseAPI`)
- WebSocket 流测试 (`testWebSocketStream`)
- 全量集成测试 (`testFullIntegration`)
- 错误模拟 (`simulateErrors`)

### 2.4 Mock 服务器支持

**依赖**: `ui/utils/mock-server.js`

**Mock 能力**:
- 拦截 `window.fetch` 请求
- 拦截 `window.WebSocket` 连接
- 生成模拟姿态数据 (COCO 格式关键点)
- 模拟网络延迟 (50-150ms)
- 错误场景注入

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 测试执行流程

```
runAllTests()
  ├── clearResults()              # 重置状态
  ├── for each test:
  │     ├── runSingleTest(test)
  │     │     ├── log start
  │     │     ├── await test.fn() # 执行测试
  │     │     ├── update status   # pass/fail
  │     │     └── updateTestDisplay()
  │     └── results.total++
  ├── updateSummary()             # 更新统计
  └── log completion
```

#### 3.1.2 Mock Server 拦截流程

```
MockServer.start()
  ├── interceptFetch()
  │     └── window.fetch = async (url, options)
  │           ├── 提取 method + pathname
  │           ├── 匹配 endpoints Map
  │           ├── 模拟网络延迟
  │           └── 返回 Response
  └── interceptWebSocket()
        └── window.WebSocket = class MockWebSocket
              ├── 模拟连接建立
              ├── startMockData()
              │     └── setInterval 发送 pose_data
              └── 处理 ping/pong
```

#### 3.1.3 后端检测流程

```
BackendDetector.checkBackendAvailability()
  ├── 检查缓存 (30s 有效期)
  ├── fetch('/health/live', {signal: AbortSignal.timeout(3000)})
  ├── 更新 isBackendAvailable
  └── 返回 boolean
```

### 3.2 数据结构

#### 3.2.1 测试结果结构

```javascript
// TestRunner.results
{
  total: 0,    // 总执行数
  passed: 0,   // 通过数
  failed: 0,   // 失败数
  pending: 0   // 等待中
}

// 单个测试结构
{
  name: "API_CONFIG contains required endpoints",
  category: "apiConfig",
  fn: Function,
  status: "pass",  // pending/pass/fail
  error: undefined // 失败时的错误信息
}
```

#### 3.2.2 Mock 数据结构

```javascript
// Mock Pose Data (COCO format)
{
  person_id: "person_0",
  confidence: 0.85,
  bbox: { x, y, width, height },
  keypoints: [
    { x, y, confidence },  // 17 个关键点
    ...
  ],
  zone_id: "zone1"
}

// WebSocket Message Format
{
  type: "pose_data",
  timestamp: "2026-04-05T05:00:00Z",
  zone_id: "zone_1",
  data: {
    pose: { persons: [...] },
    confidence: 0.85,
    activity: "standing"
  },
  metadata: {
    frame_id: "frame_123",
    processing_time_ms: 15
  }
}
```

### 3.3 协议与接口

#### 3.3.1 测试与服务的依赖接口

```javascript
// API_CONFIG (来自 config/api.config.js)
API_CONFIG.ENDPOINTS.POSE.CURRENT      // /api/v1/pose/current
API_CONFIG.ENDPOINTS.HEALTH.SYSTEM     // /health/health
API_CONFIG.ENDPOINTS.STREAM.WS_POSE    // /api/v1/stream/pose

// apiService (来自 services/api.service.js)
apiService.setAuthToken(token)
apiService.getHeaders()
apiService.requestInterceptors[]
apiService.responseInterceptors[]

// wsService (来自 services/websocket.service.js)
wsService.connect(endpoint, params, handlers)
wsService.generateId()
wsService.getActiveConnections()

// poseService (来自 services/pose.service.js)
poseService.subscribeToPoseUpdates(callback)
poseService.poseSubscribers[]
poseService.notifyPoseSubscribers(data)

// healthService (来自 services/health.service.js)
healthService.subscribeToHealth(callback)
healthService.healthSubscribers[]
healthService.lastHealthStatus

// TabManager (来自 components/TabManager.js)
new TabManager(container)
tabManager.init()
tabManager.switchTab(tabElement)
tabManager.onTabChange(callback)
```

#### 3.3.2 Mock Server 接口

```javascript
// MockServer 公共 API
mockServer.start()
mockServer.stop()
mockServer.addEndpoint(method, path, handler)
mockServer.simulateError(method, path, status, message)
mockServer.addSlowEndpoint(method, path, handler, delay)
mockServer.generateMockPersons(count)
mockServer.generateMockKeypoints()
```

### 3.4 命令与操作

#### 3.4.1 测试执行命令

```javascript
// 运行所有测试
testRunner.runAllTests()

// 按分类运行
testRunner.runTestsByCategory('apiConfig')

// 单个测试
testRunner.runSingleTest(test)

// 清除结果
testRunner.clearResults()
```

#### 3.4.2 集成测试操作

```javascript
// 切换 Mock 模式
window.toggleMockMode()

// 检查后端状态
window.checkBackendStatus()

// API 测试
window.testHealthAPI()      // GET /health/health
window.testPoseAPI()        // GET /api/v1/pose/current
window.testWebSocketStream() // WebSocket /api/v1/stream/pose

// 全量测试
window.testFullIntegration()

// 错误模拟
window.simulateErrors()
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件组织结构

```
ui/tests/
├── test-runner.html       # 测试运行器界面 (228 行)
├── test-runner.js         # 核心测试框架 (476 行)
└── integration-test.html  # 集成测试界面 (578 行)
```

### 4.2 依赖关系图

```
test-runner.js
  ├── ../config/api.config.js
  │     └── API_CONFIG, buildApiUrl, buildWsUrl
  ├── ../services/api.service.js
  │     └── apiService (ApiService 单例)
  ├── ../services/websocket.service.js
  │     └── wsService (WebSocketService 单例)
  ├── ../services/pose.service.js
  │     └── poseService (PoseService 单例)
  ├── ../services/health.service.js
  │     └── healthService (HealthService 单例)
  └── ../components/TabManager.js
        └── TabManager 类

integration-test.html
  ├── ../style.css
  ├── ../utils/mock-server.js
  │     └── mockServer (MockServer 单例)
  ├── ../app.js
  │     └── WiFiDensePoseApp
  ├── ../config/api.config.js
  └── ../utils/backend-detector.js
        └── backendDetector (BackendDetector 单例)
```

### 4.3 关键代码路径

#### 4.3.1 测试注册路径

```
test-runner.js:207-443
  └── testRunner.test(name, category, fn)
       └── this.tests.push({ name, category, fn, status: 'pending' })
```

#### 4.3.2 测试执行路径

```
test-runner.js:61-83
  └── runSingleTest(test)
       ├── Date.now() 计时
       ├── await test.fn() 执行
       ├── status = 'pass' / 'fail'
       └── updateTestDisplay(test) UI 更新
```

#### 4.3.3 Mock 拦截路径

```
ui/utils/mock-server.js:235-269
  └── interceptFetch()
       └── window.fetch = async (url, options)
            ├── new URL(url).pathname 提取路径
            ├── this.endpoints.get(`${method} ${path}`) 查找处理器
            ├── await delay 模拟延迟
            └── return new Response(JSON.stringify(data))
```

#### 4.3.4 WebSocket Mock 路径

```
ui/utils/mock-server.js:280-396
  └── interceptWebSocket()
       └── class MockWebSocket extends EventTarget
            ├── setTimeout 模拟连接
            ├── startMockData() 启动数据流
            │     └── setInterval 1000ms 发送 pose_data
            └── send(data) 处理 ping/pong
```

### 4.4 测试覆盖矩阵

| 测试 ID | 名称 | 分类 | 测试目标 | 行号 |
|--------|------|------|---------|------|
| T001 | API_CONFIG contains required endpoints | apiConfig | ENDPOINTS 结构 | 208-213 |
| T002 | buildApiUrl constructs correct URLs | apiConfig | URL 构建 | 215-220 |
| T003 | buildApiUrl handles path parameters | apiConfig | 路径参数替换 | 222-226 |
| T004 | buildWsUrl constructs WebSocket URLs | apiConfig | WS URL 构建 | 228-233 |
| T005 | apiService has required methods | apiService | HTTP 方法存在 | 236-241 |
| T006 | apiService can set auth token | apiService | 认证设置 | 243-247 |
| T007 | apiService builds correct headers | apiService | 请求头构建 | 249-255 |
| T008 | apiService handles interceptors | apiService | 拦截器机制 | 257-273 |
| T009 | wsService has required methods | websocketService | WS 方法存在 | 276-281 |
| T010 | wsService generates unique connection IDs | websocketService | ID 生成 | 283-288 |
| T011 | wsService manages connection state | websocketService | 连接状态 | 290-293 |
| T012 | poseService has required methods | poseService | 方法存在 | 296-301 |
| T013 | poseService subscription management | poseService | 订阅管理 | 303-314 |
| T014 | poseService handles pose updates | poseService | 数据通知 | 316-327 |
| T015 | healthService has required methods | healthService | 方法存在 | 330-335 |
| T016 | healthService subscription management | healthService | 订阅管理 | 337-348 |
| T017 | healthService status checking | healthService | 状态检查 | 350-360 |
| T018 | TabManager can be instantiated | uiComponent | 实例化 | 363-367 |
| T019 | TabManager initializes tabs | uiComponent | 初始化 | 369-376 |
| T020 | TabManager handles tab switching | uiComponent | 标签切换 | 378-395 |
| T021 | TabManager can enable/disable tabs | uiComponent | 启用/禁用 | 397-406 |
| T022 | TabManager can show/hide tabs | uiComponent | 显示/隐藏 | 408-416 |
| T023 | Services can be imported together | integration | 模块导入 | 419-424 |
| T024 | Services maintain separate state | integration | 状态隔离 | 426-436 |
| T025 | Configuration is consistent | integration | 配置一致性 | 438-443 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖文件 | 路径 | 用途 |
|---------|------|------|
| api.config.js | ../config/api.config.js | API 配置常量 |
| api.service.js | ../services/api.service.js | HTTP 请求服务 |
| websocket.service.js | ../services/websocket.service.js | WebSocket 管理 |
| pose.service.js | ../services/pose.service.js | 姿态数据服务 |
| health.service.js | ../services/health.service.js | 健康检查服务 |
| TabManager.js | ../components/TabManager.js | 标签页组件 |
| mock-server.js | ../utils/mock-server.js | Mock 服务器 |
| backend-detector.js | ../utils/backend-detector.js | 后端检测 |
| app.js | ../app.js | 主应用类 |

### 5.2 运行时依赖

#### 5.2.1 浏览器 API

```javascript
// DOM API
document.getElementById()
document.createElement()
document.querySelectorAll()
document.addEventListener('DOMContentLoaded')

// Fetch API
window.fetch()

// WebSocket API
window.WebSocket

// URL API
window.location.origin
window.location.protocol
window.location.host
new URL()
URLSearchParams

// Console API
console.log()
console.error()
console.warn()
console.info()
console.debug()

// Performance API
performance.now()

// Event API
Event
MessageEvent
CloseEvent
EventTarget
```

### 5.3 配置依赖

```javascript
// API_CONFIG 关键配置
API_CONFIG.BASE_URL              // 动态检测 window.location.origin
API_CONFIG.MOCK_SERVER.ENABLED   // Mock 开关
API_CONFIG.MOCK_SERVER.AUTO_DETECT // 自动检测开关
API_CONFIG.WS_CONFIG.RECONNECT_DELAY // 5000ms
API_CONFIG.WS_CONFIG.MAX_RECONNECT_ATTEMPTS // 5
```

### 5.4 外部服务依赖

| 服务端点 | 方法 | 用途 | 测试中的 Mock |
|---------|------|------|--------------|
| /health/live | GET | 后端存活检测 | ✅ |
| /health/health | GET | 系统健康状态 | ✅ |
| /health/ready | GET | 就绪检查 | ✅ |
| /health/version | GET | 版本信息 | ✅ |
| /api/v1/info | GET | API 信息 | ✅ |
| /api/v1/status | GET | 服务状态 | ✅ |
| /api/v1/pose/current | GET | 当前姿态 | ✅ |
| /api/v1/pose/zones/summary | GET | 区域摘要 | ✅ |
| /api/v1/pose/stats | GET | 统计数据 | ✅ |
| /api/v1/stream/pose | WS | 姿态流 | ✅ |
| /api/v1/stream/events | WS | 事件流 | ✅ |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖率风险

| 风险项 | 严重程度 | 描述 |
|-------|---------|------|
| 无视觉回归测试 | 中 | 缺少 UI 截图对比测试 |
| 无性能基准测试 | 中 | 缺少 FPS、内存占用测试 |
| 无跨浏览器测试 | 中 | 仅在 Chrome 验证 |
| 无 E2E 测试 | 高 | 缺少真实用户流程测试 |
| 测试数据硬编码 | 低 | Mock 数据使用随机数 |

#### 6.1.2 代码质量风险

```javascript
// 风险: 测试间状态污染 (test-runner.js:243-247)
apiService.setAuthToken('test-token-123');
// 后续测试可能受此 token 影响

// 风险: 全局状态修改 (test-runner.js:303-314)
poseService.subscribeToPoseUpdates(() => {});
// 订阅未在测试后清理

// 风险: Mock 状态残留 (mock-server.js)
// mockServer 是单例，测试间可能相互影响
```

#### 6.1.3 依赖风险

| 风险 | 影响 |
|-----|------|
| 服务层重构 | 测试用例需要同步更新 |
| API 端点变更 | Mock 端点需要同步 |
| 配置结构变更 | 配置测试会失败 |

### 6.2 边界情况

#### 6.2.1 已处理的边界

```javascript
// 1. 网络超时 (backend-detector.js:27)
const timeoutId = setTimeout(() => controller.abort(), 3000);

// 2. 连接重试 (websocket.service.js:18)
reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000]

// 3. 消息验证 (pose.service.js:279-285)
if (this.config.enableValidation) {
  const validationResult = this.validatePoseMessage(data);
}

// 4. 订阅清理 (pose.service.js:259-264)
return () => {
  const index = this.poseSubscribers.indexOf(callback);
  if (index > -1) this.poseSubscribers.splice(index, 1);
};
```

#### 6.2.2 未处理的边界

```javascript
// 1. 测试超时机制缺失
// 当前没有测试级别的超时控制

// 2. 并发测试执行未验证
// 多个测试同时修改 poseService 状态可能冲突

// 3. 内存泄漏检测缺失
// 大量测试运行后 DOM 引用可能累积

// 4. 跨域场景未测试
// CORS 错误处理路径未覆盖
```

### 6.3 改进建议

#### 6.3.1 短期改进 (1-2 周)

```javascript
// 1. 添加测试隔离机制
class TestRunner {
  async runSingleTest(test) {
    // 保存原始状态
    const originalToken = apiService.authToken;
    const originalSubscribers = [...poseService.poseSubscribers];
    
    try {
      await test.fn();
    } finally {
      // 恢复原始状态
      apiService.setAuthToken(originalToken);
      poseService.poseSubscribers = originalSubscribers;
    }
  }
}

// 2. 添加测试超时
async runSingleTest(test) {
  const timeoutMs = 5000;
  const timeoutPromise = new Promise((_, reject) => 
    setTimeout(() => reject(new Error('Test timeout')), timeoutMs)
  );
  
  await Promise.race([test.fn(), timeoutPromise]);
}

// 3. 添加覆盖率报告
// 使用 Istanbul.js 生成覆盖率数据
```

#### 6.3.2 中期改进 (1 个月)

1. **引入 Playwright/Cypress E2E 测试**
   - 覆盖完整的用户操作流程
   - 跨浏览器测试能力
   - 可视化回归测试

2. **性能测试套件**
   ```javascript
   testRunner.test('Pose stream maintains 30 FPS', 'performance', async () => {
     const fps = await measureFpsDuringStream();
     testRunner.assert(fps >= 30, `FPS ${fps} below threshold`);
   });
   ```

3. **契约测试**
   - 验证前后端 API 契约一致性
   - 使用 OpenAPI 规范进行验证

#### 6.3.3 长期改进 (3 个月)

1. **测试数据工厂**
   ```javascript
   // 使用 faker.js 生成更真实的测试数据
   const mockPerson = PersonFactory.create({
     confidence: 0.85,
     keypointCount: 17
   });
   ```

2. **可视化测试报告**
   - 集成 Allure 报告
   - 测试历史趋势分析
   - 失败测试截图

3. **自动化测试流水线**
   ```yaml
   # .github/workflows/ui-test.yml
   - name: Run UI Tests
     run: |
       npm run test:unit
       npm run test:integration
       npm run test:e2e
   ```

### 6.4 技术债务追踪

| 债务项 | 优先级 | 预估工作量 |
|-------|-------|-----------|
| 测试状态隔离 | 高 | 4h |
| 超时机制 | 高 | 2h |
| Mock 数据工厂化 | 中 | 8h |
| E2E 测试框架 | 中 | 16h |
| 性能基准测试 | 低 | 8h |
| 覆盖率报告 | 低 | 4h |

---

## 7. 附录

### 7.1 代码统计

| 文件 | 行数 | 功能 |
|-----|------|------|
| test-runner.js | 476 | 测试框架核心 |
| test-runner.html | 228 | 测试界面 |
| integration-test.html | 578 | 集成测试界面 |
| **总计** | **1282** | |

### 7.2 测试用例统计

| 分类 | 用例数 | 占比 |
|-----|-------|------|
| apiConfig | 4 | 16% |
| apiService | 4 | 16% |
| websocketService | 3 | 12% |
| poseService | 3 | 12% |
| healthService | 3 | 12% |
| uiComponent | 5 | 20% |
| integration | 3 | 12% |
| **总计** | **25** | **100%** |

### 7.3 相关文档

- `/home/sansha/Github/RuView/ui/README.md` - UI 模块说明
- `/home/sansha/Github/RuView/ui/TEST_REPORT.md` - 测试报告
- `/home/sansha/Github/RuView/CLAUDE.md` - 项目架构文档
