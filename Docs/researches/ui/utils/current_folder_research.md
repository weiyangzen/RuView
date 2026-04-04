# ui/utils 目录深度研究报告

> 研究范围：`/home/sansha/Github/RuView/ui/utils`
> 研究对象：backend-detector.js, mock-server.js, pose-renderer.js
> 执行器：kimi (k2p5)
> 生成时间：2026-04-05

---

## 1. 场景与职责

### 1.1 整体定位

`ui/utils` 目录是 WiFi DensePose UI 的**核心工具层**，提供三类关键能力：

| 模块 | 职责 | 使用场景 |
|------|------|----------|
| `backend-detector.js` | 后端可用性检测与自动降级 | 应用启动时检测后端状态，决定使用真实后端还是 Mock 数据 |
| `mock-server.js` | 前端 Mock 服务器 | 开发/测试阶段无后端时提供模拟 API 和 WebSocket 数据 |
| `pose-renderer.js` | 姿态渲染引擎 | 将姿态数据（关键点、骨骼、热力图等）渲染到 Canvas |

### 1.2 架构位置

```
ui/
├── app.js (入口，调用 backendDetector)
├── components/
│   └── PoseDetectionCanvas.js (调用 PoseRenderer)
├── services/
│   ├── api.service.js (调用 backendDetector)
│   ├── websocket.service.js (调用 backendDetector)
│   └── pose.service.js (姿态数据处理)
├── utils/
│   ├── backend-detector.js  ← 本研究对象
│   ├── mock-server.js       ← 本研究对象
│   └── pose-renderer.js     ← 本研究对象
└── tests/
    └── integration-test.html (调用 mockServer, backendDetector)
```

---

## 2. 功能点目的

### 2.1 BackendDetector - 后端检测器

**核心目的**：实现"零配置"的后端自动发现与降级机制

**功能列表**：
1. **健康检查** (`checkBackendAvailability`): 轮询 `/health/live` 端点，带 3s 超时
2. **Mock 决策** (`shouldUseMockServer`): 根据配置和检测结果决定是否使用 Mock
3. **URL 路由** (`getBaseUrl`): 返回实际使用的 base URL（真实后端或当前 origin）
4. **缓存机制**: 30 秒缓存避免频繁检查
5. **强制刷新** (`forceCheck`): 清除缓存立即重新检测

**配置控制** (来自 `ui/config/api.config.js`):
```javascript
MOCK_SERVER: {
  ENABLED: false,      // 显式启用 Mock
  AUTO_DETECT: false,  // 自动检测（当前禁用）
}
```

### 2.2 MockServer - Mock 服务器

**核心目的**：在无后端环境下提供完整的 API 和 WebSocket 模拟

**功能列表**：
1. **HTTP 拦截**: 拦截 `window.fetch`，返回模拟响应
2. **WebSocket 拦截**: 替换 `window.WebSocket` 为 Mock 实现
3. **动态数据生成**: 
   - 模拟人体姿态数据（COCO 格式 17 个关键点）
   - 随机生成系统指标（CPU、内存、磁盘）
   - 模拟区域统计、流状态等
4. **延迟模拟**: 50-150ms 随机延迟模拟网络
5. **错误模拟**: 支持模拟服务器错误和慢响应

**端点覆盖** (代码行 12-146):
- Health: `/health/health`, `/health/ready`, `/health/live`, `/health/version`
- Info: `/`, `/api/v1/info`, `/api/v1/status`
- Pose: `/api/v1/pose/current`, `/api/v1/pose/zones/summary`, `/api/v1/pose/stats`
- Stream: `/api/v1/stream/status`, `/api/v1/stream/start`, `/api/v1/stream/stop`

### 2.3 PoseRenderer - 姿态渲染器

**核心目的**：高性能 Canvas 2D 姿态可视化

**功能列表**：
1. **多模式渲染**:
   - `skeleton`: 骨骼连线 + 关键点（默认）
   - `keypoints`: 仅关键点（大点+标签）
   - `heatmap`: 高斯热力图
   - `dense`: 身体区域填充（多边形）
2. **视觉效果**:
   - 关键点发光效果（confidence > 0.8）
   - 骨骼渐变色彩
   - 置信度阈值过滤
   - 区域统计显示
3. **性能优化**:
   - 关键点平滑（lerp，alpha=0.25）
   - FPS 限制（30fps）
   - 渲染时间统计
4. **调试工具**:
   - 调试信息 overlay（帧率、处理时间等）
   - 测试图形渲染
   - 帧导出（PNG/JPEG）

---

## 3. 具体技术实现

### 3.1 BackendDetector 实现细节

**缓存策略**:
```javascript
// 行 8-9
this.checkInterval = 30000; // 30 秒缓存
this.lastCheck = 0;         // 上次检查时间戳
```

**AbortController 超时控制**:
```javascript
// 行 26-27
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 3000);
```

**决策逻辑** (行 63-86):
```
if (MOCK_SERVER.ENABLED === true) → 使用 Mock
if (MOCK_SERVER.AUTO_DETECT === false) → 使用真实后端
否则 → 检测后端可用性 → 决定使用哪个
```

### 3.2 MockServer 实现细节

**Fetch 拦截机制** (行 235-269):
```javascript
interceptFetch() {
  this.originalFetch = window.fetch;
  window.fetch = async (url, options) => {
    // 1. 解析 method 和 path
    // 2. 查找匹配的 mock endpoint
    // 3. 模拟延迟 (50-150ms)
    // 4. 返回 Response 对象
    // 5. 无匹配时回退到 originalFetch
  };
}
```

**WebSocket Mock 实现** (行 280-396):
- 继承 `EventTarget` 实现标准 WebSocket API
- 模拟连接建立（100ms 延迟）
- 定时发送姿态数据（pose stream: 1s 间隔）
- 支持 ping/pong 心跳

**COCO 关键点生成** (行 168-206):
```javascript
// 17 个关键点，基于中心点 + 偏移量 + 随机抖动
const offsets = [
  [0, -80],     // nose
  [-10, -90],   // left_eye
  // ... 共 17 个
];
```

### 3.3 PoseRenderer 实现细节

**COCO 骨骼连接定义** (行 52-57):
```javascript
this.skeletonConnections = [
  [15, 13], [13, 11], [16, 14], [14, 12], [11, 12], // 头部/躯干
  [5, 11], [6, 12], [5, 6],                         // 躯干
  [5, 7], [6, 8], [7, 9], [8, 10],                 // 手臂
  [11, 13], [12, 14], [13, 15], [14, 16]           // 腿部
];
```

**关键点平滑算法** (行 59-98):
```javascript
// 使用 lerp (线性插值) 减少抖动
_lerp(current, target, alpha) {
  return current + (target - current) * alpha;
}
// alpha = 0.25，平衡响应速度和稳定性
```

**坐标缩放逻辑** (行 592-612):
```javascript
scaleX(x) {
  if (x > 1) {
    // 像素坐标（假设原始 800px）→ 缩放到 canvas 宽度
    return (x / 800) * this.canvas.width;
  } else {
    // 归一化坐标 (0-1) → 直接乘以 canvas 宽度
    return x * this.canvas.width;
  }
}
```

**热力图渲染** (行 246-285):
- 使用 `createRadialGradient` 创建径向渐变
- HSLA 色彩空间，按 person 索引分配不同色相
- 透明度基于关键点置信度

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
app.js
├── import { backendDetector } from './utils/backend-detector.js'
├── await backendDetector.shouldUseMockServer()
├── if (useMock) await import('./utils/mock-server.js'); mockServer.start()
│
services/api.service.js
├── import { backendDetector } from '../utils/backend-detector.js'
├── await backendDetector.getBaseUrl() → 替换请求 URL
│
services/websocket.service.js
├── import { backendDetector } from '../utils/backend-detector.js'
├── await backendDetector.shouldUseMockServer() → 决定 WS URL
│
components/PoseDetectionCanvas.js
├── import { PoseRenderer } from '../utils/pose-renderer.js'
├── this.renderer = new PoseRenderer(canvas, options)
├── this.renderer.render(poseData, metadata)
│
ui/tests/integration-test.html
├── import { mockServer } from '../utils/mock-server.js'
├── import { backendDetector } from '../utils/backend-detector.js'
├── window.toggleMockMode() → mockServer.start()/stop()
```

### 4.2 关键文件引用表

| 源文件 | 引用目标 | 引用方式 | 用途 |
|--------|----------|----------|------|
| `app.js:12` | `backend-detector.js` | ES6 import | 初始化检测 |
| `app.js:63` | `mock-server.js` | 动态 import | 按需启动 Mock |
| `services/api.service.js:4` | `backend-detector.js` | ES6 import | API 请求路由 |
| `services/websocket.service.js:4` | `backend-detector.js` | ES6 import | WS 连接路由 |
| `components/PoseDetectionCanvas.js:3` | `pose-renderer.js` | ES6 import | 姿态渲染 |
| `tests/integration-test.html:377` | `mock-server.js` | ES6 import | 测试 Mock 切换 |
| `tests/integration-test.html:380` | `backend-detector.js` | ES6 import | 后端状态检查 |

### 4.3 配置依赖

**api.config.js** (被 backend-detector.js 导入):
- `API_CONFIG.BASE_URL`: 后端基础 URL
- `API_CONFIG.MOCK_SERVER.ENABLED`: 显式启用 Mock
- `API_CONFIG.MOCK_SERVER.AUTO_DETECT`: 自动检测开关

---

## 5. 依赖与外部交互

### 5.1 模块依赖

```
backend-detector.js
└── import { API_CONFIG } from '../config/api.config.js'

mock-server.js
└── 无外部依赖（纯浏览器 API）

pose-renderer.js
└── 无外部依赖（纯浏览器 Canvas API）
```

### 5.2 浏览器 API 使用

| 模块 | 使用的浏览器 API |
|------|------------------|
| `backend-detector.js` | `fetch`, `AbortController`, `Date.now`, `console` |
| `mock-server.js` | `window.fetch`, `window.WebSocket`, `EventTarget`, `MessageEvent`, `CloseEvent`, `Response`, `URL`, `setTimeout`, `setInterval`, `Math.random` |
| `pose-renderer.js` | `HTMLCanvasElement.getContext('2d')`, `CanvasRenderingContext2D`, `performance.now`, `requestAnimationFrame`（通过 PoseDetectionCanvas 间接） |

### 5.3 数据格式契约

**姿态数据格式** (pose-renderer.js 期望的输入):
```typescript
interface PoseData {
  timestamp: string;
  frame_id: string;
  persons: Person[];
  zone_summary?: Record<string, number>;
  processing_time_ms?: number;
  metadata?: object;
}

interface Person {
  person_id: string;
  confidence: number;
  bbox?: { x, y, width, height };
  keypoints: Keypoint[];
  zone_id?: string;
}

interface Keypoint {
  x: number;        // 像素坐标或归一化 (0-1)
  y: number;
  confidence: number;
  name?: string;
}
```

**WebSocket 消息格式** (mock-server.js 生成):
```typescript
interface PoseStreamMessage {
  type: 'pose_data';
  timestamp: string;
  zone_id: string;
  data: {
    pose: { persons: Person[] };
    confidence: number;
    activity: string;
  };
  metadata: {
    frame_id: string;
    processing_time_ms: number;
  };
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### backend-detector.js
| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 硬编码超时 | 中 | 3s 超时和 30s 缓存间隔不可配置 |
| 无重试机制 | 低 | 后端暂时不可用时立即判定为不可用 |
| 竞态条件 | 低 | 并发调用 `checkBackendAvailability` 可能导致重复请求 |

#### mock-server.js
| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 全局状态污染 | 中 | 直接修改 `window.fetch` 和 `window.WebSocket`，忘记调用 `stop()` 会导致后续请求被拦截 |
| 内存泄漏 | 中 | WebSocket 定时器（`poseInterval`, `eventInterval`）在连接关闭时可能未清理（行 342, 372） |
| 循环引用 | 低 | `startMockData` 中引用外部 `mockServer` 变量（行 345） |

#### pose-renderer.js
| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 内存泄漏 | 中 | `_smoothedKeypoints` Map 只增不减，人员频繁切换时内存持续增长 |
| 无边界检查 | 低 | `scaleX/scaleY` 假设输入在合理范围内，异常值可能导致绘制到可视区域外 |
| 高 DPI 不支持 | 中 | 未处理 `devicePixelRatio`，在 Retina 屏幕上显示模糊 |

### 6.2 边界条件

**backend-detector.js**:
- 浏览器环境：依赖 `window.location.origin`，Node.js 环境会失败
- CORS 限制：健康检查请求受同源策略限制
- 网络切换：WiFi/4G 切换时不会自动重新检测

**mock-server.js**:
- 并发连接：未限制同时打开的 Mock WebSocket 数量
- 大数据包：未测试超大 JSON 消息的序列化性能
- 浏览器兼容性：使用现代 Web API（AbortController、Response），IE 不支持

**pose-renderer.js**:
- Canvas 尺寸：未设置最大尺寸限制，超大 Canvas 可能导致 GPU 内存溢出
- 人员数量：未限制同时渲染人数，100+ 人员时性能急剧下降
- 帧率：依赖调用方控制，自身无帧率限制逻辑

### 6.3 改进建议

#### 短期（立即实施）

1. **修复 mock-server.js 内存泄漏**
```javascript
// 在 close() 方法中添加清理
close(code = 1000, reason = '') {
  // ... 现有代码 ...
  if (this.poseInterval) clearInterval(this.poseInterval);
  if (this.eventInterval) clearInterval(this.eventInterval);
}
```

2. **添加 pose-renderer.js 内存清理**
```javascript
// 添加 cleanup 方法
 cleanupPerson(personIdx) {
  this._smoothedKeypoints.delete(personIdx);
}
```

3. **backend-detector.js 配置化**
```javascript
constructor(options = {}) {
  this.checkInterval = options.checkInterval || 30000;
  this.timeout = options.timeout || 3000;
}
```

#### 中期（后续迭代）

1. **高 DPI 支持**
```javascript
// 初始化时检测 devicePixelRatio
const dpr = window.devicePixelRatio || 1;
this.canvas.width = width * dpr;
this.canvas.height = height * dpr;
this.ctx.scale(dpr, dpr);
```

2. **Web Worker 渲染**
- 将 pose-renderer.js 改造为 OffscreenCanvas + Web Worker 模式
- 避免主线程阻塞，提升 FPS

3. **Mock Server 持久化**
- 支持录制真实后端响应并回放
- 支持场景脚本（按时间线触发特定事件）

#### 长期（架构层面）

1. **统一渲染引擎**
- 评估 WebGL/Three.js 替代 Canvas 2D
- 支持 3D 姿态可视化

2. **后端检测增强**
- 实现服务端推送（SSE/WebSocket）通知后端状态变化
- 支持多后端负载均衡

---

## 附录：代码统计

| 文件 | 行数 | 导出 | 类/函数 |
|------|------|------|---------|
| `backend-detector.js` | 102 | `BackendDetector` (类), `backendDetector` (单例) | 6 个方法 |
| `mock-server.js` | 427 | `MockServer` (类), `mockServer` (单例) | 15+ 个方法 |
| `pose-renderer.js` | 753 | `PoseRenderer` (类), `PoseRendererUtils` (工具对象) | 30+ 个方法 |

---

*文档结束*
