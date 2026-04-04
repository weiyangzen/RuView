# ui/utils 目录深度研究文档

> 研究范围：`/home/sansha/Github/RuView/ui/utils/`
> 研究对象：backend-detector.js, mock-server.js, pose-renderer.js
> 执行器：kimi | 模型：k2p5
> 研究日期：2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`ui/utils/` 是 WiFi-DensePose UI 项目的核心工具模块目录，位于前端架构的基础设施层。该目录包含三个关键工具模块，分别承担以下职责：

| 模块 | 职责定位 | 在架构中的角色 |
|------|----------|----------------|
| `backend-detector.js` | 后端可用性检测与自动降级 | 连接管理层 |
| `mock-server.js` | 本地 Mock 服务器实现 | 开发测试层 |
| `pose-renderer.js` | 姿态渲染引擎 | 可视化层 |

### 1.2 业务场景

**场景1：开发/测试环境无后端**
- 开发人员在本地开发 UI 时，可能没有运行完整的 DensePose 后端服务
- `backend-detector` 自动检测后端不可用，自动启用 `mock-server` 提供模拟数据
- 保证 UI 开发不受后端状态影响

**场景2：姿态数据可视化**
- 从 WebSocket 接收实时姿态数据（人体关键点坐标）
- `pose-renderer` 将数据渲染为骨架图、热力图或稠密姿态图
- 支持多种渲染模式（skeleton/keypoints/heatmap/dense）

**场景3：集成测试**
- 通过 `mock-server` 模拟各种 API 响应和 WebSocket 数据流
- 支持模拟错误、延迟等边界情况
- 测试页面：`ui/tests/integration-test.html`

---

## 2. 功能点目的

### 2.1 BackendDetector（backend-detector.js）

**核心功能**：
1. **后端健康检测**：通过 `/health/live` 端点检测真实后端是否可用
2. **自动降级决策**：根据检测结果决定是否使用 Mock 服务器
3. **缓存机制**：30秒缓存检测结果，避免频繁探测
4. **配置优先级**：显式配置 > 自动检测结果

**决策流程**：
```
API_CONFIG.MOCK_SERVER.ENABLED === true?
  └─ 是 → 强制使用 Mock
  └─ 否 → API_CONFIG.MOCK_SERVER.AUTO_DETECT === true?
              └─ 是 → 检查后端可用性
                       └─ 可用 → 使用真实后端
                       └─ 不可用 → 使用 Mock
              └─ 否 → 强制使用真实后端（可能失败）
```

### 2.2 MockServer（mock-server.js）

**核心功能**：
1. **Fetch 拦截**：拦截全局 `window.fetch`，返回模拟响应
2. **WebSocket 模拟**：替换 `window.WebSocket`，模拟实时数据流
3. **数据生成**：生成符合 COCO 格式的人体姿态数据（17个关键点）
4. **端点注册**：支持动态添加/修改 Mock 端点

**模拟的 API 端点**：
- Health: `/health/health`, `/health/ready`, `/health/live`, `/health/version`
- Info: `/`, `/api/v1/info`, `/api/v1/status`
- Pose: `/api/v1/pose/current`, `/api/v1/pose/zones/summary`, `/api/v1/pose/stats`
- Stream: `/api/v1/stream/status`, `/api/v1/stream/start`, `/api/v1/stream/stop`

**WebSocket 模拟**：
- 支持 `/stream/pose`：每秒发送模拟姿态数据
- 支持 `/stream/events`：每2秒发送随机系统事件
- 支持 ping/pong 心跳

### 2.3 PoseRenderer（pose-renderer.js）

**核心功能**：
1. **多模式渲染**：
   - `skeleton`：骨架连线模式（默认）
   - `keypoints`：关键点模式（大圆点+标签）
   - `heatmap`：热力图模式（高斯模糊）
   - `dense`：稠密姿态模式（身体区域填充）

2. **视觉元素**：
   - 骨架连线（基于 COCO 格式的16组连接）
   - 关键点（17个，支持置信度颜色映射）
   - 边界框
   - 置信度分数
   - 区域统计

3. **性能优化**：
   - 关键点平滑（lerp 插值，alpha=0.25）
   - FPS 限制（默认30fps）
   - 性能指标追踪

---

## 3. 具体技术实现

### 3.1 BackendDetector 实现细节

**类结构**：
```javascript
class BackendDetector {
  isBackendAvailable = null;  // 缓存状态
  lastCheck = 0;              // 上次检测时间戳
  checkInterval = 30000;      // 缓存有效期30秒
  sensingOnlyMode = false;    // 感知模式标志
}
```

**关键方法**：

1. `checkBackendAvailability()`
   - 使用 `AbortController` 实现3秒超时
   - 请求 `/health/live` 端点
   - 缓存结果30秒
   - 错误处理：超时、网络错误、非200状态码

2. `shouldUseMockServer()`
   - 优先级判断逻辑
   - 日志输出当前决策

3. `getBaseUrl()`
   - 根据 Mock 决策返回对应的基础 URL
   - Mock 模式返回 `window.location.origin`
   - 真实模式返回 `API_CONFIG.BASE_URL`

### 3.2 MockServer 实现细节

**类结构**：
```javascript
class MockServer {
  endpoints = new Map();      // 端点处理器映射: "METHOD PATH" -> handler
  websockets = new Set();     // WebSocket 连接集合
  isRunning = false;          // 运行状态
  originalFetch = null;       // 原始 fetch 引用
  originalWebSocket = null;   // 原始 WebSocket 引用
}
```

**Fetch 拦截机制**：
```javascript
interceptFetch() {
  this.originalFetch = window.fetch;
  window.fetch = async (url, options) => {
    const key = `${method.toUpperCase()} ${path}`;
    if (this.endpoints.has(key)) {
      // 模拟50-150ms网络延迟
      await new Promise(resolve => setTimeout(resolve, delay));
      return new Response(JSON.stringify(data), { status: 200 });
    }
    return this.originalFetch(url, options);  // 未匹配端点透传
  };
}
```

**WebSocket 模拟机制**：
```javascript
class MockWebSocket extends EventTarget {
  readyState = WebSocket.CONNECTING;
  
  constructor(url) {
    // 100ms后模拟连接成功
    setTimeout(() => {
      this.readyState = WebSocket.OPEN;
      this.dispatchEvent(new Event('open'));
      this.startMockData();
    }, 100);
  }
  
  startMockData() {
    // 姿态流：每秒发送 pose_data 消息
    // 事件流：每2秒发送 system_event 消息
  }
}
```

**COCO 关键点生成**：
- 17个关键点索引定义（0-16）
- 基于中心点偏移生成人体姿态形状
- 添加随机扰动模拟真实检测噪声

### 3.3 PoseRenderer 实现细节

**类结构**：
```javascript
class PoseRenderer {
  canvas = null;              // HTMLCanvasElement
  ctx = null;                 // CanvasRenderingContext2D
  config = { ... };           // 渲染配置
  skeletonConnections = [     // COCO 格式骨架连接
    [15, 13], [13, 11], ...   // 16组连接
  ];
  _smoothedKeypoints = new Map();  // 平滑缓存
  _lerpAlpha = 0.25;          // 插值系数
}
```

**平滑算法**：
```javascript
_getSmoothedKeypoints(personIdx, keypoints) {
  const prev = this._smoothedKeypoints.get(personIdx);
  const smoothed = keypoints.map((kp, i) => ({
    ...kp,
    x: this._lerp(prev[i].x, kp.x, alpha),
    y: this._lerp(prev[i].y, kp.y, alpha),
  }));
  this._smoothedKeypoints.set(personIdx, smoothed);
  return smoothed;
}
```

**坐标缩放**：
```javascript
scaleX(x) {
  // 输入 >1 视为像素坐标（基于800px参考宽度）
  // 输入 0-1 视为归一化坐标
  return x > 1 ? (x / 800) * this.canvas.width : x * this.canvas.width;
}
```

**渲染模式实现**：

1. **Skeleton Mode**
   - 遍历 `skeletonConnections`，绘制连线
   - 使用线性渐变实现颜色过渡
   - 高置信度连线添加发光效果

2. **Keypoints Mode**
   - 绘制大圆点（半径4-8px）
   - 增强模式下显示关键点索引标签
   - 按身体部位着色

3. **Heatmap Mode**
   - 为每个关键点创建径向渐变
   - 中心不透明，边缘透明
   - 叠加半透明骨架线

4. **Dense Mode**
   - 定义6个身体部位（head/torso/arms/legs）
   - 每个部位用不同颜色填充多边形
   - 关节处绘制圆点加宽区域

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
ui/utils/
├── backend-detector.js
│   └── 依赖: ui/config/api.config.js
├── mock-server.js
│   └── 无外部依赖（纯工具实现）
└── pose-renderer.js
    └── 无外部依赖（纯 Canvas 实现）
```

### 4.2 调用方引用

**backend-detector.js 被调用方**：
| 文件 | 导入方式 | 使用场景 |
|------|----------|----------|
| `ui/app.js` | `import { backendDetector }` | 初始化时检测后端，决定是否启动 Mock |
| `ui/services/api.service.js` | `import { backendDetector }` | 请求时动态选择 baseUrl |
| `ui/services/websocket.service.js` | `import { backendDetector }` | WebSocket 连接时选择服务器 |
| `ui/tests/integration-test.html` | `import { backendDetector }` | 测试后端状态检测功能 |

**mock-server.js 被调用方**：
| 文件 | 导入方式 | 使用场景 |
|------|----------|----------|
| `ui/app.js` | 动态导入 `await import('./utils/mock-server.js')` | 检测到后端不可用时启动 Mock |
| `ui/tests/integration-test.html` | `import { mockServer }` | 集成测试页面，手动控制 Mock |

**pose-renderer.js 被调用方**：
| 文件 | 导入方式 | 使用场景 |
|------|----------|----------|
| `ui/components/PoseDetectionCanvas.js` | `import { PoseRenderer }` | 姿态检测画布组件的渲染核心 |

### 4.3 关键代码路径

**路径1：应用初始化时的后端检测**
```
ui/app.js:21 init()
  → ui/app.js:47 initializeServices()
    → ui/app.js:58 backendDetector.shouldUseMockServer()
      → ui/utils/backend-detector.js:63 shouldUseMockServer()
        → ui/utils/backend-detector.js:14 checkBackendAvailability()
          → fetch(API_CONFIG.BASE_URL + '/health/live')
```

**路径2：Mock 服务器启动**
```
ui/app.js:63 import('./utils/mock-server.js')
  → ui/utils/mock-server.js:215 start()
    → ui/utils/mock-server.js:219 interceptFetch()
      → 替换 window.fetch
    → ui/utils/mock-server.js:220 interceptWebSocket()
      → 替换 window.WebSocket
```

**路径3：姿态数据渲染**
```
ui/components/PoseDetectionCanvas.js:461 handlePoseUpdate()
  → ui/components/PoseDetectionCanvas.js:515 renderPoseData()
    → ui/utils/pose-renderer.js:117 render()
      → ui/utils/pose-renderer.js:177 renderSkeletonMode()
        → ui/utils/pose-renderer.js:351 renderSkeleton()
        → ui/utils/pose-renderer.js:401 renderKeypoints()
```

**路径4：API 请求路由**
```
ui/services/api.service.js:68 request()
  → ui/services/api.service.js:76 backendDetector.getBaseUrl()
    → ui/utils/backend-detector.js:89 getBaseUrl()
      → 返回 mock 或真实 baseUrl
  → fetch(finalUrl, ...)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `ui/config/api.config.js` | 配置文件 | 提供 API_CONFIG、buildApiUrl、buildWsUrl |
| `window.fetch` | 浏览器 API | 被 MockServer 拦截替换 |
| `window.WebSocket` | 浏览器 API | 被 MockServer 拦截替换 |
| `window.location` | 浏览器 API | 获取当前 origin、protocol、host |
| `CanvasRenderingContext2D` | 浏览器 API | pose-renderer 的绘制核心 |

### 5.2 数据协议

**姿态数据格式（COCO 17关键点）**：
```javascript
{
  timestamp: "2026-04-05T05:10:10.000Z",
  frame_id: "frame_1234567890",
  persons: [{
    person_id: "person_0",
    confidence: 0.85,
    bbox: { x, y, width, height },
    keypoints: [
      { x: 100, y: 200, confidence: 0.9 },  // 0: nose
      { x: 95, y: 190, confidence: 0.85 },  // 1: left_eye
      // ... 共17个点
    ],
    zone_id: "zone_1"
  }],
  zone_summary: { "zone_1": 1 },
  processing_time_ms: 15
}
```

**关键点索引映射（COCO）**：
```
0: nose          1: left_eye       2: right_eye
3: left_ear      4: right_ear      5: left_shoulder
6: right_shoulder 7: left_elbow    8: right_elbow
9: left_wrist    10: right_wrist   11: left_hip
12: right_hip    13: left_knee     14: right_knee
15: left_ankle   16: right_ankle
```

**骨架连接定义**：
```javascript
[
  [15, 13], [13, 11], [16, 14], [14, 12], [11, 12],  // 腿部+髋部
  [5, 11], [6, 12], [5, 6],                           // 躯干
  [5, 7], [6, 8], [7, 9], [8, 10],                    // 手臂
  [11, 13], [12, 14], [13, 15], [14, 16]              // 腿部
]
```

### 5.3 配置参数

**API_CONFIG.MOCK_SERVER**：
```javascript
{
  ENABLED: false,      // 是否强制启用 Mock
  AUTO_DETECT: false   // 是否自动检测后端
}
```

**PoseRenderer 默认配置**：
```javascript
{
  mode: 'skeleton',
  showKeypoints: true,
  showSkeleton: true,
  showBoundingBox: false,
  showConfidence: true,
  confidenceThreshold: 0.3,
  keypointConfidenceThreshold: 0.1,
  enableSmoothing: true,
  maxFps: 30,
  skeletonColor: '#00ff00',
  keypointColor: '#ff0000'
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

**风险1：全局变量污染**
- `MockServer` 直接修改 `window.fetch` 和 `window.WebSocket`
- 可能导致与其他库冲突
- **缓解措施**：`start()`/`stop()` 成对调用，恢复原始引用

**风险2：内存泄漏**
- `PoseRenderer._smoothedKeypoints` 使用 Map 缓存平滑数据
- 人员频繁切换时，旧数据不会自动清理
- **代码位置**：`pose-renderer.js:61`

**风险3：坐标系假设**
- `scaleX/scaleY` 假设输入 >1 为像素坐标（基于800x600参考）
- 实际图像尺寸不同时会产生缩放错误
- **代码位置**：`pose-renderer.js:592-612`

**风险4：Mock 数据随机性**
- `generateMockPersons` 使用 `Math.random()` 生成数据
- 无法重现特定测试场景
- **代码位置**：`mock-server.js:149-166`

### 6.2 边界条件

| 边界条件 | 行为 | 代码位置 |
|----------|------|----------|
| 后端检测超时（>3s） | 视为不可用，使用 Mock | backend-detector.js:27 |
| 关键点置信度 < 0.1 | 不渲染该点 | pose-renderer.js:404 |
| 人员置信度 < 0.3 | 跳过该人员渲染 | pose-renderer.js:185 |
| Canvas 尺寸为0 | 渲染失败，抛出错误 | pose-renderer.js:166 |
| Mock 端点未匹配 | 透传到真实 fetch | mock-server.js:267-268 |
| WebSocket 关闭码 1000 | 视为正常关闭，不重连 | websocket.service.js:230 |

### 6.3 改进建议

**建议1：添加平滑数据清理机制**
```javascript
// 在 pose-renderer.js 中添加
_cleanupStaleKeypoints(activePersonIds) {
  for (const key of this._smoothedKeypoints.keys()) {
    if (!activePersonIds.includes(key)) {
      this._smoothedKeypoints.delete(key);
    }
  }
}
```

**建议2：支持动态参考尺寸**
```javascript
// 当前硬编码 800x600，建议改为配置项
this.referenceSize = options.referenceSize || { width: 800, height: 600 };
```

**建议3：Mock 数据种子化**
```javascript
// 添加种子参数，支持可重现的测试数据
setRandomSeed(seed) { this.randomSeed = seed; }
```

**建议4：BackendDetector 支持多后端**
```javascript
// 当前只检测单个后端，建议支持优先级列表
const backends = [
  { url: 'http://localhost:8000', priority: 1 },
  { url: 'http://localhost:3000', priority: 2 }
];
```

**建议5：添加渲染性能监控**
```javascript
// 当前有 FPS 计算，建议添加帧时间直方图
this.performanceMetrics.frameTimeHistogram = new Array(60).fill(0);
```

**建议6：WebSocket Mock 支持二进制帧**
```javascript
// 当前只支持文本帧，建议添加 ArrayBuffer 支持
send(data) {
  if (data instanceof ArrayBuffer) {
    // 处理二进制数据
  }
}
```

### 6.4 测试覆盖建议

当前测试文件 `ui/tests/test-runner.js` 未直接测试 utils 模块，建议添加：

1. **BackendDetector 测试**
   - 后端可用时的检测逻辑
   - 后端不可用时的降级逻辑
   - 缓存机制验证

2. **MockServer 测试**
   - 端点匹配准确性
   - WebSocket 模拟行为
   - 错误模拟功能

3. **PoseRenderer 测试**
   - 各渲染模式输出验证
   - 平滑算法正确性
   - 坐标缩放准确性

---

## 7. 附录

### 7.1 文件清单

| 文件 | 行数 | 导出 | 说明 |
|------|------|------|------|
| `backend-detector.js` | 102 | `BackendDetector` 类, `backendDetector` 单例 | 后端检测工具 |
| `mock-server.js` | 427 | `MockServer` 类, `mockServer` 单例 | Mock 服务器 |
| `pose-renderer.js` | 753 | `PoseRenderer` 类, `PoseRendererUtils` 工具 | 姿态渲染器 |

### 7.2 关键常量

```javascript
// COCO 关键点数量
const COCO_KEYPOINT_COUNT = 17;

// 骨架连接数
const SKELETON_CONNECTION_COUNT = 16;

// Mock 网络延迟范围
const MOCK_DELAY_MIN = 50;   // ms
const MOCK_DELAY_MAX = 150;  // ms

// 后端检测超时
const BACKEND_CHECK_TIMEOUT = 3000;  // ms
const BACKEND_CACHE_TTL = 30000;     // ms
```

### 7.3 浏览器兼容性

- **Fetch API**: Chrome 42+, Firefox 39+, Safari 10.1+
- **WebSocket**: Chrome 16+, Firefox 11+, Safari 7+
- **Canvas 2D**: 所有现代浏览器
- **ES6 Class**: Chrome 49+, Firefox 45+, Safari 10+
- **ES6 Module**: Chrome 61+, Firefox 60+, Safari 10.1+

---

*文档结束*
