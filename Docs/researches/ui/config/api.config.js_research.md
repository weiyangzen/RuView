# api.config.js 深度研究文档

> **研究对象**: `ui/config/api.config.js`  
> **项目**: WiFi-DensePose UI  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`api.config.js` 是 WiFi-DensePose UI 项目的**核心 API 配置文件**，负责：

1. **统一 API 端点管理**: 集中定义所有后端 REST API 和 WebSocket 端点路径
2. **运行时环境适配**: 自动检测并适配不同部署环境（Docker、本地开发、生产环境）
3. **URL 构建工具**: 提供 `buildApiUrl` 和 `buildWsUrl` 工具函数，处理路径参数替换和查询字符串构建
4. **协议协商**: 根据页面协议自动选择 WebSocket 协议（http→ws, https→wss）

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| Docker 部署 | 自动检测 `:3000` 端口，适配容器内服务发现 |
| 本地开发 | 支持 `:8080` 等开发服务器端口 |
| LAN/Docker HTTP 部署 | 修复 issue #272，避免强制 wss 导致连接失败 |
| Mock 测试 | 通过 `MOCK_SERVER` 配置切换至模拟服务端 |
| 多环境部署 | 通过 `window.location.origin` 动态确定后端地址 |

### 1.3 架构位置

```
ui/
├── config/
│   └── api.config.js          ← 本文件（配置中心）
├── services/
│   ├── api.service.js         ← 依赖：使用 API_CONFIG 和 buildApiUrl
│   ├── websocket.service.js   ← 依赖：使用 API_CONFIG 和 buildWsUrl
│   ├── pose.service.js        ← 依赖：使用 API_CONFIG.ENDPOINTS
│   ├── stream.service.js      ← 依赖：使用 API_CONFIG.ENDPOINTS
│   ├── health.service.js      ← 依赖：使用 API_CONFIG.ENDPOINTS
│   ├── training.service.js    ← 依赖：使用 buildWsUrl
│   └── sensing.service.js     ← 独立实现，不直接依赖本配置
├── utils/
│   ├── backend-detector.js    ← 依赖：使用 API_CONFIG 进行健康检查
│   └── mock-server.js         ← 独立实现
└── tests/
    └── test-runner.js         ← 依赖：测试 API_CONFIG 和工具函数
```

---

## 2. 功能点目的

### 2.1 核心配置对象 `API_CONFIG`

#### 2.1.1 基础 URL 配置

```javascript
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
```

**设计意图**:
- **SSR 安全**: 检查 `typeof window` 避免服务端渲染时访问 `window` 报错
- **零配置部署**: 无需修改代码即可在不同端口/域名部署
- **降级保护**: 无 `window` 环境时回退到 `localhost:3000`

#### 2.1.2 端点分组设计

| 分组 | 端点数量 | 用途 |
|------|----------|------|
| `ROOT/INFO/STATUS/METRICS` | 4 | 服务发现与元数据 |
| `HEALTH` | 5 | Kubernetes 风格健康检查（/health/health, /ready, /live, /metrics, /version） |
| `POSE` | 9 | 姿态估计核心功能（当前姿态、区域占用、历史数据、校准等） |
| `STREAM` | 9 | 流服务管理（状态、启停、客户端管理、WebSocket 端点） |
| `DEV` | 2 | 开发调试用（配置查看、服务重置） |

#### 2.1.3 Mock 服务器配置

```javascript
MOCK_SERVER: {
  ENABLED: false,      // 显式启用才使用 Mock
  AUTO_DETECT: false,  // 禁用自动检测（Sensing Tab 使用独立 WebSocket :8765）
}
```

**关键决策**: `AUTO_DETECT: false` 是因为 Sensing Tab 使用独立的 Python WebSocket 服务器（端口 8765），与主 API 后端分离。

#### 2.1.4 WebSocket 配置

```javascript
WS_CONFIG: {
  RECONNECT_DELAY: 5000,           // 重连间隔 5 秒
  MAX_RECONNECT_ATTEMPTS: 5,       // 最大重连 5 次
  PING_INTERVAL: 30000,            // 心跳 30 秒
  MESSAGE_TIMEOUT: 10000           // 消息超时 10 秒
}
```

**注意**: 这些配置值在 `websocket.service.js` 中被**覆盖**为更详细的配置：
```javascript
// websocket.service.js 中的实际配置
this.config = {
  heartbeatInterval: 30000,
  connectionTimeout: 10000,
  maxReconnectAttempts: 10,  // 覆盖为 10 次
  reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000]  // 指数退避
};
```

### 2.2 工具函数

#### 2.2.1 `buildApiUrl(endpoint, params)`

**功能**: 构建完整 REST API URL

**处理流程**:
1. 拼接 `BASE_URL + endpoint`
2. 替换路径参数（如 `{zone_id}` → 实际值）
3. 剩余参数转为查询字符串

**示例**:
```javascript
buildApiUrl('/api/v1/pose/zones/{zone_id}/occupancy', { zone_id: 'zone1', detail: 'full' })
// → "http://localhost:3000/api/v1/pose/zones/zone1/occupancy?detail=full"
```

#### 2.2.2 `buildWsUrl(endpoint, params)`

**功能**: 构建 WebSocket URL

**关键修复** (issue #272):
```javascript
// 修复前：强制 wss 在非 localhost HTTP 上，导致 LAN/Docker HTTP 部署失败
// 修复后：协议匹配页面协议
const isSecure = window.location.protocol === 'https:';
const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
```

**设计原则**: WebSocket 协议必须与页面协议一致，避免混合内容安全策略阻止连接。

---

## 3. 具体技术实现

### 3.1 数据结构详解

#### 3.1.1 API_CONFIG 完整结构

```typescript
interface ApiConfig {
  BASE_URL: string;                    // 运行时检测的 origin
  API_VERSION: '/api/v1';              // API 版本前缀
  WS_PREFIX: 'ws://';                  // 非安全 WebSocket 协议
  WSS_PREFIX: 'wss://';                // 安全 WebSocket 协议
  
  MOCK_SERVER: {
    ENABLED: boolean;
    AUTO_DETECT: boolean;
  };
  
  ENDPOINTS: {
    // 根与信息
    ROOT: '/';
    INFO: '/api/v1/info';
    STATUS: '/api/v1/status';
    METRICS: '/api/v1/metrics';
    
    // 健康检查 (K8s 风格)
    HEALTH: {
      SYSTEM: '/health/health';        // 综合健康状态
      READY: '/health/ready';          // 就绪探针
      LIVE: '/health/live';            // 存活探针
      METRICS: '/health/metrics';      // 健康指标
      VERSION: '/health/version';      // 版本信息
    };
    
    // 姿态估计
    POSE: {
      CURRENT: '/api/v1/pose/current';
      ANALYZE: '/api/v1/pose/analyze';
      ZONE_OCCUPANCY: '/api/v1/pose/zones/{zone_id}/occupancy';  // 路径参数
      ZONES_SUMMARY: '/api/v1/pose/zones/summary';
      HISTORICAL: '/api/v1/pose/historical';
      ACTIVITIES: '/api/v1/pose/activities';
      CALIBRATE: '/api/v1/pose/calibrate';
      CALIBRATION_STATUS: '/api/v1/pose/calibration/status';
      STATS: '/api/v1/pose/stats';
    };
    
    // 流服务
    STREAM: {
      STATUS: '/api/v1/stream/status';
      START: '/api/v1/stream/start';
      STOP: '/api/v1/stream/stop';
      CLIENTS: '/api/v1/stream/clients';
      DISCONNECT_CLIENT: '/api/v1/stream/clients/{client_id}';  // 路径参数
      BROADCAST: '/api/v1/stream/broadcast';
      METRICS: '/api/v1/stream/metrics';
      WS_POSE: '/api/v1/stream/pose';     // WebSocket 端点
      WS_EVENTS: '/api/v1/stream/events'; // WebSocket 端点
    };
    
    // 开发调试用
    DEV: {
      CONFIG: '/api/v1/dev/config';      // 开发环境配置查看
      RESET: '/api/v1/dev/reset';        // 服务重置
    };
  };
  
  DEFAULT_HEADERS: {
    'Content-Type': 'application/json';
    'Accept': 'application/json';
  };
  
  RATE_LIMITS: {
    REQUESTS_PER_MINUTE: 60;
    BURST_LIMIT: 10;
  };
  
  WS_CONFIG: {
    RECONNECT_DELAY: 5000;
    MAX_RECONNECT_ATTEMPTS: 5;
    PING_INTERVAL: 30000;
    MESSAGE_TIMEOUT: 10000;
  };
}
```

### 3.2 关键流程

#### 3.2.1 URL 构建流程

```
buildApiUrl('/api/v1/pose/zones/{zone_id}/occupancy', { zone_id: 'zone1', limit: 10 })
    │
    ▼
1. 基础拼接: `${API_CONFIG.BASE_URL}${endpoint}`
    │         → "http://localhost:3000/api/v1/pose/zones/{zone_id}/occupancy"
    ▼
2. 路径参数替换: url.replace(`{${key}}`, params[key])
    │              → "http://localhost:3000/api/v1/pose/zones/zone1/occupancy"
    │              删除已使用的 key (zone_id)
    ▼
3. 查询参数构建: new URLSearchParams(剩余 params)
    │             → "limit=10"
    ▼
4. 最终拼接: url + "?" + queryParams
    ↓
   "http://localhost:3000/api/v1/pose/zones/zone1/occupancy?limit=10"
```

#### 3.2.2 WebSocket 协议选择流程

```
buildWsUrl('/api/v1/stream/pose')
    │
    ▼
1. 检测页面协议: window.location.protocol
    │
    ├── 'https:' ──► protocol = 'wss://'
    └── 'http:'  ──► protocol = 'ws://'
    │
    ▼
2. 提取主机: window.location.host
    │         → "localhost:3000" (或 Docker 容器地址)
    ▼
3. 拼接: `${protocol}${host}${endpoint}`
    ↓
   "ws://localhost:3000/api/v1/stream/pose"
```

### 3.3 协议与约定

#### 3.3.1 REST API 协议

- **基础路径**: `{BASE_URL}/api/v1`
- **认证方式**: Bearer Token（通过 `apiService.setAuthToken()` 设置）
- **内容类型**: `application/json`
- **路径参数**: 使用 `{paramName}` 占位符

#### 3.3.2 WebSocket 协议

- **消息格式**: JSON
- **心跳机制**: Client → Server: `{"type": "ping"}`, Server → Client: `{"type": "pong"}`
- **连接确认**: Server → Client: `{"type": "connection_established", "client_id": "..."}`
- **数据消息**: `{"type": "pose_data", "data": {...}, "timestamp": "..."}`

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖本文件的模块

| 文件 | 导入内容 | 使用场景 |
|------|----------|----------|
| `ui/services/api.service.js` | `API_CONFIG`, `buildApiUrl` | HTTP 请求构建、请求头配置 |
| `ui/services/websocket.service.js` | `API_CONFIG`, `buildWsUrl` | WebSocket 连接 URL 构建 |
| `ui/services/pose.service.js` | `API_CONFIG` | 姿态估计端点调用 |
| `ui/services/stream.service.js` | `API_CONFIG` | 流服务端点调用 |
| `ui/services/health.service.js` | `API_CONFIG` | 健康检查端点调用 |
| `ui/services/training.service.js` | `buildWsUrl` | 训练进度 WebSocket |
| `ui/utils/backend-detector.js` | `API_CONFIG` | 后端可用性检测 |
| `ui/tests/test-runner.js` | `API_CONFIG`, `buildApiUrl`, `buildWsUrl` | 配置测试验证 |

### 4.2 后端 API 对应实现

| 前端端点 | 后端实现文件 | 后端路由 |
|----------|--------------|----------|
| `ENDPOINTS.HEALTH.*` | `v1/src/api/routers/health.py` | `@router.get("/health")` 等 |
| `ENDPOINTS.POSE.*` | `v1/src/api/routers/pose.py` | `@router.get("/current")` 等 |
| `ENDPOINTS.STREAM.*` | `v1/src/api/routers/stream.py` | `@router.get("/status")` 等 |
| `ENDPOINTS.INFO` | `v1/src/api/main.py` | `@app.get(f"{settings.api_prefix}/info")` |
| `ENDPOINTS.STATUS` | `v1/src/api/main.py` | `@app.get(f"{settings.api_prefix}/status")` |

### 4.3 调用链路示例

#### 4.3.1 获取当前姿态数据

```
DashboardTab.js
    │
    ▼
poseService.getCurrentPose()
    │ (ui/services/pose.service.js:50-65)
    ▼
apiService.get(API_CONFIG.ENDPOINTS.POSE.CURRENT, params)
    │ (ui/services/api.service.js:111-117)
    ▼
buildApiUrl(endpoint, params)
    │ (ui/config/api.config.js:94-112)
    ▼
fetch(finalUrl, { headers: apiService.getHeaders() })
    │
    ▼
Backend: v1/src/api/routers/pose.py::get_current_pose_estimation()
```

#### 4.3.2 WebSocket 姿态流

```
LiveDemoTab.js
    │
    ▼
poseService.startPoseStream(options)
    │ (ui/services/pose.service.js:119-198)
    ▼
wsService.connect(API_CONFIG.ENDPOINTS.STREAM.WS_POSE, params, handlers)
    │ (ui/services/websocket.service.js:38-115)
    ▼
buildWsUrl(endpoint, params)
    │ (ui/config/api.config.js:115-135)
    ▼
new WebSocket(url)
    │
    ▼
Backend: v1/src/api/routers/stream.py::websocket_pose_stream()
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 依赖项 | 说明 |
|----------|--------|------|
| 浏览器 API | `window.location` | 获取 origin、protocol、host |
| 浏览器 API | `window.fetch` | api.service.js 使用 |
| 浏览器 API | `WebSocket` | websocket.service.js 使用 |
| 浏览器 API | `URLSearchParams` | 查询参数编码 |

### 5.2 配置与后端设置的对应关系

```javascript
// 前端: api.config.js
API_VERSION: '/api/v1'

// 后端: v1/src/config/settings.py
class Settings:
    api_prefix: str = "/api/v1"  // 需保持一致
```

### 5.3 环境变量影响

本文件**不直接读取**环境变量，但通过 `window.location` 实现运行时环境适配：

| 部署环境 | window.location.origin | 效果 |
|----------|------------------------|------|
| Docker Compose | `http://localhost:3000` | 自动指向容器暴露端口 |
| 本地开发 | `http://localhost:8080` | 适配 Vite 开发服务器 |
| 生产 HTTPS | `https://api.example.com` | 自动使用 wss 协议 |
| 生产 HTTP | `http://192.168.1.100` | 使用 ws 协议（修复 #272） |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 配置覆盖问题

**风险**: `API_CONFIG.WS_CONFIG` 中的配置值在 `websocket.service.js` 中被完全覆盖：

```javascript
// api.config.js
WS_CONFIG: {
  MAX_RECONNECT_ATTEMPTS: 5,  // 被覆盖
  RECONNECT_DELAY: 5000       // 被覆盖
}

// websocket.service.js
this.config = {
  maxReconnectAttempts: 10,   // 实际使用值
  reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000]  // 指数退避
};
```

**影响**: 修改 `api.config.js` 中的 `WS_CONFIG` 不会生效，造成配置困惑。

#### 6.1.2 硬编码路径参数格式

**风险**: 路径参数使用 `{paramName}` 格式，无验证机制：

```javascript
// 如果开发者错误地写成 :paramName 或 <paramName>，替换会失败
ZONE_OCCUPANCY: '/api/v1/pose/zones/:zone_id/occupancy'  // 错误格式
// buildApiUrl 无法替换 :zone_id，导致请求 404
```

#### 6.1.3 SSR 兼容性

**风险**: 虽然检查了 `typeof window`，但在 Node.js 测试环境中仍可能出错：

```javascript
// 测试环境模拟不充分时
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
// 如果 window.location 为 null，会回退到 localhost:3000，可能不是预期行为
```

### 6.2 边界情况

#### 6.2.1 URL 构建边界

| 场景 | 输入 | 输出 | 说明 |
|------|------|------|------|
| 空参数 | `buildApiUrl('/api/v1/info', {})` | `"http://localhost:3000/api/v1/info"` | 无查询字符串 |
| 特殊字符 | `buildApiUrl('/api/v1/search', { q: 'hello world' })` | `"...?q=hello+world"` | 自动 URL 编码 |
| 数组参数 | `buildApiUrl('/api/v1/pose', { zones: ['a', 'b'] })` | `"...?zones=a%2Cb"` | 逗号分隔编码 |
| 未替换的路径参数 | `buildApiUrl('/zones/{id}', {})` | `"/zones/{id}"` | 参数未替换，请求会 404 |

#### 6.2.2 WebSocket 协议边界

| 页面协议 | WebSocket 协议 | 场景 |
|----------|----------------|------|
| `http:` | `ws://` | 本地开发、LAN HTTP 部署 |
| `https:` | `wss://` | 生产环境 |
| `file:` | `ws://` | 本地文件打开（可能失败） |

### 6.3 改进建议

#### 6.3.1 配置统一

**建议**: 将 WebSocket 配置统一到 `api.config.js`，或移除未使用的配置项：

```javascript
// 方案 A: 移除未使用的配置（推荐）
// 删除 WS_CONFIG，因为 websocket.service.js 使用自己的配置

// 方案 B: 统一配置源
// websocket.service.js 改为读取 API_CONFIG.WS_CONFIG
```

#### 6.3.2 路径参数验证

**建议**: 添加路径参数格式验证和警告：

```javascript
export function buildApiUrl(endpoint, params = {}) {
  // 添加验证
  if (endpoint.includes('{') && !endpoint.includes('}')) {
    console.warn('[api.config] 路径参数格式错误:', endpoint);
  }
  
  // 检查未替换的参数
  const unreplaced = endpoint.match(/\{([^}]+)\}/g);
  if (unreplaced) {
    const missing = unreplaced.map(m => m.slice(1, -1));
    console.warn('[api.config] 路径参数未替换:', missing);
  }
  
  // ... 原有逻辑
}
```

#### 6.3.3 类型安全

**建议**: 添加 TypeScript 类型定义（项目已有部分 TS 文件）：

```typescript
// api.config.d.ts
export interface ApiConfig {
  BASE_URL: string;
  API_VERSION: string;
  // ...
}

export function buildApiUrl(endpoint: string, params?: Record<string, any>): string;
export function buildWsUrl(endpoint: string, params?: Record<string, any>): string;
```

#### 6.3.4 环境配置扩展

**建议**: 支持通过 `import.meta.env` 或全局变量覆盖配置：

```javascript
// 支持 Vite 环境变量
const _origin = import.meta.env?.VITE_API_URL 
  || (typeof window !== 'undefined' && window.location?.origin)
  || 'http://localhost:3000';
```

#### 6.3.5 端点文档生成

**建议**: 利用 `ENDPOINTS` 结构自动生成 API 文档：

```javascript
// 可以添加脚本从本文件生成 Markdown API 文档
// 或导出给 Swagger/OpenAPI 使用
```

### 6.4 测试覆盖建议

当前 `test-runner.js` 已覆盖基础测试，建议补充：

```javascript
// 建议添加的测试用例
testRunner.test('buildApiUrl handles special characters', 'apiConfig', () => {
  const url = buildApiUrl('/api/v1/search', { q: 'hello&world=test' });
  testRunner.assert(url.includes('hello%26world%3Dtest'), '特殊字符应被编码');
});

testRunner.test('buildWsUrl respects page protocol', 'apiConfig', () => {
  // 模拟不同协议
  const originalProtocol = window.location.protocol;
  Object.defineProperty(window.location, 'protocol', { value: 'https:' });
  const wssUrl = buildWsUrl('/ws');
  testRunner.assert(wssUrl.startsWith('wss://'), 'HTTPS 页面应使用 wss');
});

testRunner.test('API_CONFIG has no undefined endpoints', 'apiConfig', () => {
  Object.values(API_CONFIG.ENDPOINTS).forEach(group => {
    if (typeof group === 'object') {
      Object.values(group).forEach(endpoint => {
        testRunner.assert(endpoint !== undefined, '端点不应为 undefined');
      });
    }
  });
});
```

---

## 7. 附录

### 7.1 版本历史

| 修改 | 说明 |
|------|------|
| issue #272 修复 | 修复 `buildWsUrl` 强制 wss 在非 localhost HTTP 上的问题 |
| Sensing Tab 分离 | `MOCK_SERVER.AUTO_DETECT` 设为 `false`，因为 Sensing 使用独立 WebSocket |

### 7.2 相关文档

- 后端 API 文档: `v1/src/api/main.py` (FastAPI 自动生成的 OpenAPI)
- 健康检查实现: `v1/src/api/routers/health.py`
- 姿态估计实现: `v1/src/api/routers/pose.py`
- 流服务实现: `v1/src/api/routers/stream.py`

### 7.3 文件哈希（参考）

```
研究文件: ui/config/api.config.js
行数: 135
关键导出: API_CONFIG, buildApiUrl, buildWsUrl
```

---

*文档结束*
