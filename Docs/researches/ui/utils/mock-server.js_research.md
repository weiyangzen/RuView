# mock-server.js 深度研究文档

## 场景与职责

`mock-server.js` 是 WiFi-DensePose UI 的 Mock 服务器实现，用于在开发、测试或演示环境中模拟后端 API 和 WebSocket 服务。该模块通过拦截浏览器的 `fetch` 和 `WebSocket` 原生 API，提供与真实后端一致的接口响应，使前端开发可以独立于后端进行。

### 核心职责

1. **API Mock**：拦截 HTTP 请求，返回预定义的模拟数据
2. **WebSocket Mock**：模拟实时数据流（姿态检测、事件推送）
3. **测试支持**：提供错误模拟、延迟模拟等测试辅助功能
4. **开发体验**：支持热切换，无需重启即可启用/禁用 Mock

### 使用场景

- **本地开发**：后端服务未启动时，使用 Mock 数据继续 UI 开发
- **集成测试**：`integration-test.html` 中使用 Mock 进行自动化测试
- **演示环境**：在没有真实硬件的情况下展示系统功能
- **故障模拟**：模拟网络错误、服务不可用等边界情况

## 功能点目的

### 1. 默认端点配置 (`setupDefaultEndpoints`)

模拟完整的 WiFi-DensePose API 端点集：

| 端点类别 | 端点路径 | 功能 |
|---------|---------|------|
| 健康检查 | `/health/health` | 返回系统健康状态和模拟指标 |
| | `/health/ready` | 返回服务就绪状态 |
| | `/health/live` | 返回存活状态（backend-detector 使用） |
| | `/health/version` | 返回 API 版本信息 |
| API 信息 | `/` | 返回 API 根信息和功能列表 |
| | `/api/v1/info` | 返回区域、路由器配置 |
| | `/api/v1/status` | 返回服务运行状态 |
| 姿态检测 | `/api/v1/pose/current` | 返回当前检测到的姿态数据 |
| | `/api/v1/pose/zones/summary` | 返回各区域人员统计 |
| | `/api/v1/pose/stats` | 返回检测统计信息 |
| 流服务 | `/api/v1/stream/status` | 返回流服务状态 |
| | `/api/v1/stream/start` | 启动流服务 |
| | `/api/v1/stream/stop` | 停止流服务 |

### 2. Mock 数据生成

#### 姿态数据生成 (`generateMockPersons`)
- 随机生成 0-2 个人物
- 每个人物包含：ID、置信度、边界框、关键点
- 关键点使用 COCO 格式（17 个关键点）

#### 关键点生成 (`generateMockKeypoints`)
- 基于人体结构定义相对偏移量
- 添加随机抖动模拟真实检测的不确定性
- 17 个关键点：鼻子、双眼、双耳、双肩、双肘、双腕、双髋、双膝、双踝

### 3. 请求拦截 (`interceptFetch`)

- 保存原始 `window.fetch` 引用
- 替换为自定义处理函数
- 匹配端点 → 延迟模拟 → 执行处理器 → 返回 Response 对象
- 未匹配端点 → 回退到原始 fetch

### 4. WebSocket 模拟 (`interceptWebSocket`)

- 创建 `MockWebSocket` 类继承 `EventTarget`
- 模拟连接生命周期：CONNECTING → OPEN → CLOSING → CLOSED
- 支持两种数据流：
  - `/stream/pose`：每秒发送姿态数据
  - `/stream/events`：每 2 秒随机发送系统事件
- 支持 ping/pong 心跳机制

### 5. 测试辅助功能

- `addCustomResponse`：添加自定义响应
- `simulateError`：模拟服务器错误（500）
- `addSlowEndpoint`：模拟慢响应（延迟可配置）

## 具体技术实现

### 关键数据结构

```javascript
class MockServer {
  constructor() {
    this.endpoints = new Map();      // 存储端点处理器: "METHOD /path" -> handler
    this.websockets = new Set();     // 跟踪活跃的 WebSocket 连接
    this.isRunning = false;          // 运行状态标志
    this.originalFetch = null;       // 原始 fetch 引用
    this.originalWebSocket = null;   // 原始 WebSocket 引用
  }
}
```

### 端点注册与匹配

```javascript
// 注册端点（行 209-212）
addEndpoint(method, path, handler) {
  const key = `${method.toUpperCase()} ${path}`;
  this.endpoints.set(key, handler);
}

// 请求处理（行 238-269）
window.fetch = async (url, options = {}) => {
  const method = options.method || 'GET';
  const path = new URL(url, window.location.origin).pathname;
  const key = `${method.toUpperCase()} ${path}`;
  
  if (this.endpoints.has(key)) {
    const handler = this.endpoints.get(key);
    const delay = Math.random() * 100 + 50; // 50-150ms 延迟
    await new Promise(resolve => setTimeout(resolve, delay));
    
    const data = handler(options);
    return new Response(JSON.stringify(data), {
      status: 200,
      headers: { 'Content-Type': 'application/json' }
    });
  }
  
  // 未匹配，回退到原始 fetch
  return this.originalFetch(url, options);
};
```

### WebSocket 模拟实现

```javascript
// MockWebSocket 类（行 283-396）
class MockWebSocket extends EventTarget {
  constructor(url, protocols) {
    super();
    this.url = url;
    this.readyState = WebSocket.CONNECTING;
    
    // 模拟异步连接
    setTimeout(() => {
      this.readyState = WebSocket.OPEN;
      this.dispatchEvent(new Event('open'));
      this.startMockData(); // 启动数据推送
    }, 100);
  }
  
  send(data) {
    // 处理 ping 消息
    if (message.type === 'ping') {
      this.dispatchEvent(new MessageEvent('message', {
        data: JSON.stringify({ type: 'pong' })
      }));
    }
  }
  
  startMockData() {
    // 姿态数据流
    if (this.url.includes('/stream/pose')) {
      this.poseInterval = setInterval(() => {
        // 每 1000ms 发送 pose_data 消息
      }, 1000);
    }
    
    // 事件流
    if (this.url.includes('/stream/events')) {
      this.eventInterval = setInterval(() => {
        // 每 2000ms 随机发送 system_event
      }, 2000);
    }
  }
}
```

### 姿态数据结构

```javascript
// generateMockPersons 返回的数据结构
{
  person_id: `person_${i}`,
  confidence: 0.7-1.0,  // 随机置信度
  bbox: {
    x: number,      // 随机位置
    y: number,
    width: 50-150,  // 随机尺寸
    height: 100-250
  },
  keypoints: [      // 17 个 COCO 格式关键点
    { x, y, confidence },
    // ...
  ],
  zone_id: `zone${1-3}`
}

// WebSocket pose_data 消息格式
{
  type: 'pose_data',
  timestamp: '2025-01-07T...',
  zone_id: 'zone_1',
  data: {
    pose: { persons: [...] },
    confidence: 0.7-1.0,
    activity: 'standing' | 'walking'
  },
  metadata: {
    frame_id: `frame_${timestamp}`,
    processing_time_ms: 5-25
  }
}
```

## 关键代码路径与文件引用

### 核心文件

**文件位置**：`/home/sansha/Github/RuView/ui/utils/mock-server.js`

| 行号范围 | 功能 |
|---------|------|
| 12-146 | `setupDefaultEndpoints()` - 配置所有默认 Mock 端点 |
| 148-206 | 数据生成方法 - `generateMockPersons`, `generateMockKeypoints` |
| 208-277 | HTTP 拦截 - `addEndpoint`, `interceptFetch`, `restoreFetch` |
| 279-403 | WebSocket 拦截 - `interceptWebSocket`, `restoreWebSocket`, `MockWebSocket` 类 |
| 405-423 | 测试辅助 - `addCustomResponse`, `simulateError`, `addSlowEndpoint` |

### 关键点偏移量定义（行 178-196）

```javascript
// COCO 关键点相对中心点的偏移
const offsets = [
  [0, -80],     // nose (鼻子)
  [-10, -90],   // left_eye (左眼)
  [10, -90],    // right_eye (右眼)
  [-20, -85],   // left_ear (左耳)
  [20, -85],    // right_ear (右耳)
  [-40, -40],   // left_shoulder (左肩)
  [40, -40],    // right_shoulder (右肩)
  [-60, 10],    // left_elbow (左肘)
  [60, 10],     // right_elbow (右肘)
  [-65, 60],    // left_wrist (左腕)
  [65, 60],     // right_wrist (右腕)
  [-20, 60],    // left_hip (左髋)
  [20, 60],     // right_hip (右髋)
  [-25, 120],   // left_knee (左膝)
  [25, 120],    // right_knee (右膝)
  [-25, 180],   // left_ankle (左踝)
  [25, 180]     // right_ankle (右踝)
];
```

## 依赖与外部交互

### 导出接口

```javascript
// 单例导出（行 426-427）
export const mockServer = new MockServer();
```

### 被调用方

| 调用方 | 路径 | 调用方式 | 用途 |
|--------|------|---------|------|
| WiFiDensePoseApp | `../app.js` | 动态导入 `import('./utils/mock-server.js')` | 初始化时启动 Mock 服务器 |
| integration-test.html | `../tests/integration-test.html` | 静态导入 | 测试页面启用 Mock 模式 |

### 调用示例

```javascript
// app.js 中的使用（行 62-64）
const { mockServer } = await import('./utils/mock-server.js');
mockServer.start();

// integration-test.html 中的使用（行 377, 395-399）
import { mockServer } from '../utils/mock-server.js';
// ...
if (API_CONFIG.MOCK_SERVER.ENABLED) {
    mockServer.start();
} else {
    mockServer.stop();
}
```

## 风险、边界与改进建议

### 当前风险

1. **全局状态污染**：
   - 直接修改 `window.fetch` 和 `window.WebSocket`
   - 如果 Mock 服务器异常停止，可能无法正确恢复原始 API
   - 与其他使用相同技术的库可能产生冲突

2. **数据真实性问题**：
   - 生成的姿态数据是随机的，不符合人体运动学规律
   - 关键点之间没有物理约束（如肢体长度固定）
   - 时间序列数据缺乏连续性

3. **性能问题**：
   - WebSocket 数据推送使用 `setInterval`，在标签页不可见时仍运行
   - 大量姿态数据生成可能导致内存泄漏（`poseInterval` 未清理）

4. **并发问题**：
   - `start()` 和 `stop()` 没有并发保护
   - 快速连续调用可能导致状态不一致

### 边界情况

1. **URL 匹配**：
   - 当前使用简单字符串匹配，不支持通配符或正则
   - 查询参数会影响匹配结果（`?key=value` 不会被正确处理）

2. **WebSocket 状态**：
   - `bufferedAmount` 始终为 0，与真实行为不符
   - 没有模拟网络拥塞或背压

3. **错误处理**：
   - `simulateError` 抛出异常会导致 500 响应，但无法模拟其他 HTTP 状态码
   - 没有模拟网络断开、超时等传输层错误

### 改进建议

1. **增强数据真实性**：
```javascript
// 添加基于物理约束的姿态生成
class PoseGenerator {
  // 定义肢体长度约束
  limbConstraints = {
    upperArm: { min: 40, max: 60 },
    lowerArm: { min: 35, max: 55 },
    // ...
  };
  
  generateConstrainedKeypoints() {
    // 使用逆向运动学（IK）生成符合人体结构的姿态
    // 或基于预定义动作库插值
  }
}
```

2. **URL 匹配增强**：
```javascript
// 支持路径参数和通配符
addEndpoint('GET', '/api/v1/pose/zones/{zone_id}/occupancy', handler);
addEndpoint('GET', '/api/v1/**', fallbackHandler);
```

3. **性能优化**：
```javascript
// 使用 requestAnimationFrame 替代 setInterval
// 在标签页不可见时暂停数据生成
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    this.pauseDataGeneration();
  } else {
    this.resumeDataGeneration();
  }
});
```

4. **状态管理增强**：
```javascript
// 添加状态锁防止并发问题
async start() {
  if (this._starting || this.isRunning) return;
  this._starting = true;
  try {
    // ... 启动逻辑
  } finally {
    this._starting = false;
  }
}
```

5. **错误模拟增强**：
```javascript
// 支持更多错误类型
simulateNetworkError(method, path, type = 'timeout'); // 'timeout' | 'disconnect' | 'reset'
simulateHttpError(method, path, status = 500, message = 'Error');
simulateRateLimit(method, path, retryAfter = 60);
```

6. **数据持久化**：
```javascript
// 支持录制和回放真实后端响应
startRecording();
stopRecording().then(data => saveToFile(data));
loadRecording(file).then(() => replay());
```

### 测试建议

1. **单元测试**：
   - 测试端点注册和匹配逻辑
   - 验证 WebSocket 生命周期事件
   - 测试 `start()`/`stop()` 的幂等性

2. **集成测试**：
   - 验证与 backend-detector 的集成
   - 测试与 pose-renderer 的数据格式兼容性
   - 长时间运行测试（检查内存泄漏）

3. **兼容性测试**：
   - 测试与其他 fetch 拦截库的共存
   - 验证在不同浏览器中的行为一致性
