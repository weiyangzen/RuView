# mock-server.js 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`mock-server.js` 是 WiFi-DensePose UI 的**前端 Mock 服务器实现**，通过拦截浏览器的 `fetch` 和 `WebSocket` API，在纯前端环境中模拟完整的后端服务行为，支持无后端依赖的开发和测试。

### 1.2 使用场景
- **前端独立开发**：后端 API 未完成时，前端可独立开发和调试
- **UI 测试**：自动化测试时提供可预测的数据响应
- **演示环境**：无后端部署的演示场景
- **故障模拟**：模拟网络错误、慢响应等边界情况

### 1.3 架构位置
```
浏览器环境
    ↓
MockServer (mock-server.js) ← 拦截 fetch/WebSocket
    ↓ 模拟响应
UI 组件 (无感知地获取模拟数据)
    ↓
真实后端 (可选，Mock 关闭时)
```

## 2. 功能点目的

### 2.1 HTTP API Mock (`interceptFetch`)
**目的**：拦截所有 `fetch` 请求，根据预定义的端点配置返回模拟数据

**支持的 HTTP 方法**：GET, POST, PUT, DELETE

**默认端点覆盖**：
- Health 端点：`/health/health`, `/health/ready`, `/health/live`, `/health/version`
- API 信息：`/`, `/api/v1/info`, `/api/v1/status`
- Pose 数据：`/api/v1/pose/current`, `/api/v1/pose/zones/summary`, `/api/v1/pose/stats`
- Stream 控制：`/api/v1/stream/status`, `/api/v1/stream/start`, `/api/v1/stream/stop`

### 2.2 WebSocket Mock (`interceptWebSocket`)
**目的**：拦截 `WebSocket` 构造函数，模拟实时数据流

**支持的流类型**：
- Pose 流 (`/stream/pose`)：每秒发送模拟人体姿态数据
- Event 流 (`/stream/events`)：每 2 秒发送随机系统事件

**模拟行为**：
- 连接建立延迟（100ms）
- 周期性数据推送
- Ping/Pong 心跳响应
- 连接关闭模拟

### 2.3 模拟数据生成
**目的**：生成符合 COCO 格式的人体姿态数据

**数据组成**：
- 17 个关键点（鼻子、眼睛、耳朵、肩膀、手肘、手腕、臀部、膝盖、脚踝）
- 边界框（bbox）
- 置信度分数
- 人员 ID 和区域 ID

### 2.4 测试辅助功能
**目的**：支持各种测试场景

**功能**：
- `addEndpoint()`: 动态添加自定义端点
- `addCustomResponse()`: 添加固定响应
- `simulateError()`: 模拟服务器错误
- `addSlowEndpoint()`: 模拟慢响应

## 3. 具体技术实现

### 3.1 类结构设计
```javascript
export class MockServer {
  constructor() {
    this.endpoints = new Map();      // 端点处理器映射
    this.websockets = new Set();     // WebSocket 连接集合
    this.isRunning = false;          // 运行状态
    this.originalFetch = null;       // 原始 fetch 引用
    this.originalWebSocket = null;   // 原始 WebSocket 引用
  }
}
```

### 3.2 端点注册机制
```javascript
addEndpoint(method, path, handler) {
  const key = `${method.toUpperCase()} ${path}`;
  this.endpoints.set(key, handler);
}
```

**存储格式**：`"GET /api/v1/pose/current" → handlerFunction`

### 3.3 Fetch 拦截实现
```javascript
interceptFetch() {
  this.originalFetch = window.fetch;
  
  window.fetch = async (url, options = {}) => {
    if (!this.isRunning) return this.originalFetch(url, options);
    
    const method = options.method || 'GET';
    const path = new URL(url, window.location.origin).pathname;
    const key = `${method.toUpperCase()} ${path}`;
    
    if (this.endpoints.has(key)) {
      // 模拟网络延迟 50-150ms
      await new Promise(resolve => setTimeout(resolve, Math.random() * 100 + 50));
      
      const handler = this.endpoints.get(key);
      const data = handler(options);
      
      return new Response(JSON.stringify(data), {
        status: 200,
        headers: { 'Content-Type': 'application/json' }
      });
    }
    
    // 未匹配的请求透传给原始 fetch
    return this.originalFetch(url, options);
  };
}
```

### 3.4 WebSocket 拦截实现
```javascript
interceptWebSocket() {
  this.originalWebSocket = window.WebSocket;
  
  window.WebSocket = class MockWebSocket extends EventTarget {
    constructor(url, protocols) {
      super();
      this.url = url;
      this.readyState = WebSocket.CONNECTING;
      
      // 模拟连接建立
      setTimeout(() => {
        this.readyState = WebSocket.OPEN;
        this.dispatchEvent(new Event('open'));
        this.startMockData();
      }, 100);
    }
    
    // 实现 send, close 方法
    // 实现 startMockData 周期性推送
  };
  
  // 复制静态属性
  window.WebSocket.CONNECTING = 0;
  window.WebSocket.OPEN = 1;
  window.WebSocket.CLOSING = 2;
  window.WebSocket.CLOSED = 3;
}
```

### 3.5 模拟人体姿态数据生成

**关键点偏移表**（COCO 格式，0-16 索引）：
```javascript
const offsets = [
  [0, -80],     // 0: nose
  [-10, -90],   // 1: left_eye
  [10, -90],    // 2: right_eye
  [-20, -85],   // 3: left_ear
  [20, -85],    // 4: right_ear
  [-40, -40],   // 5: left_shoulder
  [40, -40],    // 6: right_shoulder
  [-60, 10],    // 7: left_elbow
  [60, 10],     // 8: right_elbow
  [-65, 60],    // 9: left_wrist
  [65, 60],     // 10: right_wrist
  [-20, 60],    // 11: left_hip
  [20, 60],     // 12: right_hip
  [-25, 120],   // 13: left_knee
  [25, 120],    // 14: right_knee
  [-25, 180],   // 15: left_ankle
  [25, 180]     // 16: right_ankle
];
```

**数据生成流程**：
1. 随机生成中心点坐标 (centerX, centerY)
2. 根据偏移表计算各关键点位置
3. 添加随机抖动 (±5px)
4. 生成置信度分数 (0.7-1.0)

### 3.6 Pose 流数据格式
```javascript
{
  type: 'pose_data',
  timestamp: '2025-01-07T10:30:00.000Z',
  zone_id: 'zone_1',
  data: {
    pose: {
      persons: [/* 生成的模拟人员数据 */]
    },
    confidence: 0.85,
    activity: 'standing' | 'walking'
  },
  metadata: {
    frame_id: 'frame_1234567890',
    processing_time_ms: 15.5
  }
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部方法调用关系
```
constructor()
    ↓
setupDefaultEndpoints()
    ├── addEndpoint('GET', '/health/health', handler)
    ├── addEndpoint('GET', '/api/v1/pose/current', handler)
    └── ... 更多端点

start()
    ↓
interceptFetch()      interceptWebSocket()
    ↓                      ↓
保存 originalFetch    保存 originalWebSocket
重写 window.fetch     重写 window.WebSocket

stop()
    ↓
restoreFetch()        restoreWebSocket()
    ↓                      ↓
恢复 originalFetch    恢复 originalWebSocket
```

### 4.2 被调用方（消费者）
| 文件路径 | 使用方式 | 使用场景 |
|---------|---------|---------|
| `ui/app.js` | `mockServer.start()` | 应用初始化时根据配置启动 |
| `ui/tests/integration-test.html` | `mockServer.start/stop/simulateError` | 集成测试 |

### 4.3 调用时序
```
应用启动 (app.js)
    ↓
backendDetector.shouldUseMockServer() === true
    ↓
动态导入 mock-server.js
    ↓
mockServer.start()
    ↓
interceptFetch() + interceptWebSocket()
    ↓
后续所有 fetch/WebSocket 被拦截
```

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖项 | 类型 | 说明 |
|-------|------|------|
| `window.fetch` | 浏览器原生 | 被拦截的目标 API |
| `window.WebSocket` | 浏览器原生 | 被拦截的目标 API |
| `EventTarget` | 浏览器原生 | MockWebSocket 继承基类 |
| `URL` | 浏览器原生 | 解析请求路径 |
| `Response` | 浏览器原生 | 构造模拟响应 |

### 5.2 浏览器兼容性
- 所有现代浏览器均支持
- 依赖 ES6 Class 语法
- 依赖原生 EventTarget

### 5.3 无外部库依赖
本模块为纯原生 JavaScript 实现，不依赖任何第三方库。

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 全局状态污染
**问题**：直接修改 `window.fetch` 和 `window.WebSocket`
**影响**：可能影响其他库或脚本的正常功能
**缓解**：
- 提供 `stop()` 方法恢复原始实现
- 仅在 `isRunning = true` 时拦截

#### 风险 2: 并发启动/停止
**问题**：无锁机制，快速调用 start/stop 可能导致状态混乱
**影响**：原始引用可能丢失
**建议**：添加状态锁
```javascript
start() {
  if (this.isRunning || this.isTransitioning) return;
  this.isTransitioning = true;
  // ... 执行启动
  this.isTransitioning = false;
}
```

#### 风险 3: 内存泄漏
**问题**：WebSocket 定时器可能未正确清理
**影响**：长时间运行后内存占用增加
**位置**：`poseInterval` 和 `eventInterval` 在连接关闭时可能未清除

### 6.2 边界情况

| 场景 | 当前行为 | 评估 |
|-----|---------|------|
| 未匹配的请求 | 透传给原始 fetch | ✅ 正确 |
| 多次调用 start() | 直接返回（if 检查） | ✅ 正确 |
| 多次调用 stop() | 直接返回（if 检查） | ✅ 正确 |
| 请求处理异常 | 返回 500 错误响应 | ✅ 正确 |
| WebSocket 发送非 JSON | 静默忽略 | ⚠️ 可优化 |

### 6.3 改进建议

#### 建议 1: 请求日志记录
```javascript
interceptFetch() {
  window.fetch = async (url, options) => {
    console.log(`[Mock] ${options.method || 'GET'} ${url}`);
    // ... 原有逻辑
  };
}
```

#### 建议 2: 响应延迟可配置
```javascript
constructor(options = {}) {
  this.minDelay = options.minDelay || 50;
  this.maxDelay = options.maxDelay || 150;
}
```

#### 建议 3: 支持路由参数
```javascript
// 当前：精确匹配路径
// 建议：支持 /api/v1/pose/zones/{zone_id}/occupancy
addEndpoint('GET', '/api/v1/pose/zones/:zoneId/occupancy', (options, params) => {
  // params.zoneId 可用
});
```

#### 建议 4: WebSocket 内存管理
```javascript
// 当前问题：interval 可能在 close 后仍在运行
close(code = 1000, reason = '') {
  // 添加清理逻辑
  if (this.poseInterval) clearInterval(this.poseInterval);
  if (this.eventInterval) clearInterval(this.eventInterval);
  // ... 原有逻辑
}
```

#### 建议 5: 支持异步 Handler
```javascript
// 当前：handler 必须是同步函数
// 建议：支持 async handler
const data = await handler(options);
```

#### 建议 6: Mock 数据可定制
```javascript
// 建议添加配置
mockServer.configure({
  personCount: { min: 0, max: 5 },
  confidenceRange: [0.5, 1.0],
  zones: ['zone1', 'zone2', 'zone3']
});
```

### 6.4 测试建议
- 单元测试：验证各端点返回格式正确性
- 集成测试：验证与 UI 组件的集成
- 性能测试：高频率请求下的响应时间
- 边界测试：异常输入的处理
