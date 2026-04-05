# backend-detector.js 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`backend-detector.js` 是 WiFi-DensePose UI 的**后端可用性检测与路由决策模块**，负责在运行时动态检测真实后端服务的可用性，并决定应该使用真实后端还是降级到 Mock 服务器。

### 1.2 使用场景
- **开发调试**：当后端服务未启动时，自动切换到 Mock 模式进行前端开发
- **生产降级**：后端服务故障时，提供友好的降级体验
- **混合部署**：Docker 环境、本地开发、生产环境的不同网络配置自适应
- **健康监控**：定期检查后端健康状态，为 UI 提供连接状态反馈

### 1.3 架构位置
```
UI 组件 (PoseDetectionCanvas, DashboardTab)
    ↓ 调用
Services (api.service.js, websocket.service.js)
    ↓ 导入使用
BackendDetector (backend-detector.js) ← 本文件
    ↓ 检测
真实后端 (:8000/health/live) 或 Mock 服务器
```

## 2. 功能点目的

### 2.1 后端可用性检测 (`checkBackendAvailability`)
**目的**：通过 HTTP 健康检查端点判断真实后端是否可达

**检测逻辑**：
- 请求端点：`${API_CONFIG.BASE_URL}/health/live`
- 超时设置：3 秒（使用 AbortController）
- 缓存机制：30 秒内不重复检查（避免频繁请求）
- 返回布尔值：true = 后端可用，false = 后端不可用

**关键特性**：
- 区分超时错误（`AbortError`）和其他网络错误
- 控制台日志输出检测状态和结果
- 缓存结果避免重复检测

### 2.2 Mock 服务器决策 (`shouldUseMockServer`)
**目的**：根据配置和检测结果决定使用真实后端还是 Mock 服务器

**决策优先级**：
1. **显式启用 Mock** (`API_CONFIG.MOCK_SERVER.ENABLED = true`) → 强制使用 Mock
2. **禁用自动检测** (`API_CONFIG.MOCK_SERVER.AUTO_DETECT = false`) → 强制使用真实后端
3. **自动检测模式** → 根据 `checkBackendAvailability()` 结果决定

### 2.3 基础 URL 获取 (`getBaseUrl`)
**目的**：为 API 请求提供正确的基础 URL

**返回值**：
- 使用 Mock 时：`window.location.origin`（当前页面同源）
- 使用真实后端：`API_CONFIG.BASE_URL`（配置的后端地址）

### 2.4 强制刷新检测 (`forceCheck`)
**目的**：清除缓存，强制重新检测后端状态

**使用场景**：
- 用户手动切换 Mock 模式
- 网络环境发生变化
- 后端服务可能已恢复

## 3. 具体技术实现

### 3.1 类结构设计
```javascript
export class BackendDetector {
  constructor() {
    this.isBackendAvailable = null;  // 缓存的检测结果
    this.lastCheck = 0;               // 上次检测时间戳
    this.checkInterval = 30000;       // 缓存有效期 30 秒
    this.sensingOnlyMode = false;     // 仅感知模式标志
  }
}
```

### 3.2 健康检查流程
```
1. 检查缓存有效性 (now - lastCheck < 30s)
   ↓ 缓存有效
   返回缓存结果
   ↓ 缓存过期/无缓存
2. 创建 AbortController，设置 3 秒超时
3. 发起 fetch 请求到 /health/live
4. 清除超时定时器
5. 根据 response.ok 更新缓存状态
6. 返回检测结果
```

### 3.3 关键代码路径

**缓存检查逻辑**（第 17-20 行）：
```javascript
if (this.isBackendAvailable !== null && (now - this.lastCheck) < this.checkInterval) {
  return this.isBackendAvailable;
}
```

**超时控制**（第 26-27 行）：
```javascript
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 3000);
```

**决策逻辑**（第 63-86 行）：
```javascript
async shouldUseMockServer() {
  // 优先级 1: 显式启用
  if (API_CONFIG.MOCK_SERVER.ENABLED) return true;
  // 优先级 2: 禁用自动检测
  if (!API_CONFIG.MOCK_SERVER.AUTO_DETECT) return false;
  // 优先级 3: 自动检测
  const backendAvailable = await this.checkBackendAvailability();
  return !backendAvailable;
}
```

### 3.4 数据结构

**API_CONFIG 依赖结构**（来自 `api.config.js`）：
```javascript
{
  BASE_URL: string,           // 后端基础 URL
  MOCK_SERVER: {
    ENABLED: boolean,         // 强制启用 Mock
    AUTO_DETECT: boolean      // 是否自动检测
  }
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 文件路径 | 导入内容 | 用途 |
|---------|---------|------|
| `../config/api.config.js` | `API_CONFIG` | 获取后端 URL 和 Mock 配置 |

### 4.2 被调用方（消费者）
| 文件路径 | 使用方式 | 使用场景 |
|---------|---------|---------|
| `ui/services/api.service.js` | `backendDetector.getBaseUrl()` | API 请求前替换基础 URL |
| `ui/services/websocket.service.js` | `backendDetector.shouldUseMockServer()` | WebSocket 连接决策 |
| `ui/app.js` | `backendDetector.shouldUseMockServer()` | 应用初始化时决定启动 Mock |
| `ui/tests/integration-test.html` | `backendDetector.checkBackendAvailability()` | 集成测试中的后端状态检查 |

### 4.3 调用时序图
```
app.js 初始化
    ↓
backendDetector.shouldUseMockServer()
    ↓
checkBackendAvailability() ──→ /health/live (fetch)
    ↓
根据结果决定:
    - true → 导入并启动 mock-server.js
    - false → 连接真实后端
```

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖项 | 类型 | 说明 |
|-------|------|------|
| `fetch API` | 浏览器原生 | 用于 HTTP 健康检查 |
| `AbortController` | 浏览器原生 | 请求超时控制 |
| `API_CONFIG` | 项目配置 | 后端地址和 Mock 配置 |

### 5.2 浏览器兼容性
- `fetch`: Chrome 40+, Firefox 39+, Safari 10.1+
- `AbortController`: Chrome 66+, Firefox 57+, Safari 11.1+
- 如需支持旧浏览器，需要 polyfill

### 5.3 网络交互
```
GET ${API_CONFIG.BASE_URL}/health/live
Headers:
  Accept: application/json
Timeout: 3000ms
```

**期望响应**：
```json
{
  "status": "alive",
  "timestamp": "2025-01-07T10:30:00Z"
}
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 缓存过期导致状态滞后
**问题**：30 秒缓存期内后端状态变化无法及时感知
**影响**：用户可能在后端恢复后仍使用 Mock 模式
**缓解**：`forceCheck()` 方法允许手动刷新

#### 风险 2: 超时时间固定
**问题**：3 秒超时在高延迟网络下可能误判
**影响**：慢网络环境下错误切换到 Mock 模式
**建议**：使超时时间可配置

#### 风险 3: 无重试机制
**问题**：单次检测失败即判定后端不可用
**影响**：瞬时网络抖动导致不必要的降级
**建议**：增加指数退避重试

### 6.2 边界情况

| 场景 | 当前行为 | 评估 |
|-----|---------|------|
| 后端返回 503 | 判定为不可用 | ✅ 正确 |
| 后端返回 200 但响应慢 | 可能超时 | ⚠️ 可优化 |
| 浏览器离线 | fetch 失败，判定不可用 | ✅ 正确 |
| CORS 错误 | fetch 失败，判定不可用 | ✅ 正确 |
| 同时多个检测请求 | 缓存机制防止重复 | ✅ 正确 |

### 6.3 改进建议

#### 建议 1: 可配置化
```javascript
// 建议添加配置选项
constructor(options = {}) {
  this.checkInterval = options.checkInterval || 30000;
  this.timeout = options.timeout || 3000;
  this.retryCount = options.retryCount || 0;
}
```

#### 建议 2: 事件通知机制
```javascript
// 建议添加状态变更事件
onStateChange(callback) {
  this.stateChangeCallbacks.push(callback);
}
```

#### 建议 3: 健康度评分
```javascript
// 建议添加健康度指标
getHealthScore() {
  return {
    available: this.isBackendAvailable,
    lastCheck: this.lastCheck,
    responseTime: this.lastResponseTime,
    successRate: this.calculateSuccessRate()
  };
}
```

#### 建议 4: 并发检测优化
```javascript
// 当前：简单缓存
// 建议：Promise 共享避免并发重复请求
async checkBackendAvailability() {
  if (this.pendingCheck) return this.pendingCheck;
  this.pendingCheck = this.performCheck();
  const result = await this.pendingCheck;
  this.pendingCheck = null;
  return result;
}
```

### 6.4 测试建议
- 单元测试：模拟 fetch 的各种响应场景
- 集成测试：与真实后端/Mock 服务器的交互验证
- 性能测试：高频率调用时的缓存行为
