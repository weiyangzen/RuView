# api.config.js 深度研究文档

> **文件路径**: `ui/config/api.config.js`  
> **研究执行器**: kimi (k2p5)  
> **研究日期**: 2026-04-05  
> **项目**: WiFi-DensePose UI

---

## 1. 场景与职责

### 1.1 核心定位

`api.config.js` 是 WiFi-DensePose 前端 UI 的**中央 API 配置枢纽**，负责：

1. **基础 URL 管理**: 自动检测并配置后端 API 的基础地址
2. **端点定义**: 集中管理所有 REST API 和 WebSocket 端点路径
3. **协议适配**: 处理 HTTP/HTTPS 与 WS/WSS 协议匹配
4. **环境适配**: 支持 Docker、本地开发、生产环境自动切换
5. **Mock 服务器配置**: 为测试环境提供模拟数据支持

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| Docker 部署 | 自动检测 `:3000` 端口，适配容器化环境 |
| 本地开发 | 支持 `:8080` 等开发服务器端口 |
| 生产环境 | 从页面 `window.location.origin` 自动推导 |
| 离线测试 | 启用 Mock 服务器，无需真实后端 |
| 混合部署 | LAN/Docker 环境下正确处理 HTTP + WebSocket |

### 1.3 架构位置

```
ui/
├── config/
│   └── api.config.js          ← 本文件（配置中心）
├── services/
│   ├── api.service.js         ← 使用 API_CONFIG 和 buildApiUrl
│   ├── websocket.service.js   ← 使用 API_CONFIG 和 buildWsUrl
│   ├── pose.service.js        ← 使用 API_CONFIG.ENDPOINTS
│   ├── stream.service.js      ← 使用 API_CONFIG.ENDPOINTS
│   ├── health.service.js      ← 使用 API_CONFIG.ENDPOINTS
│   └── training.service.js    ← 使用 buildWsUrl
├── utils/
│   ├── backend-detector.js    ← 依赖 API_CONFIG.BASE_URL
│   └── mock-server.js         ← 依赖 API_CONFIG.MOCK_SERVER
└── tests/
    └── test-runner.js         ← 测试 buildApiUrl/buildWsUrl
```

---

## 2. 功能点目的

### 2.1 功能清单

| 功能点 | 目的 | 关键代码 |
|--------|------|----------|
| 自动 URL 检测 | 根据页面来源动态确定后端地址 | `_origin` 变量 + `window.location.origin` |
| API 版本管理 | 统一 API 版本前缀控制 | `API_VERSION: '/api/v1'` |
| 端点集中定义 | 避免硬编码 URL，便于维护 | `ENDPOINTS` 对象分层结构 |
| 路径参数替换 | 支持 RESTful 路径参数 | `buildApiUrl()` 中的 `{key}` 替换逻辑 |
| 查询参数构建 | 自动序列化对象为查询字符串 | `URLSearchParams` 封装 |
| WebSocket 协议匹配 | 根据页面协议自动选择 ws/wss | `buildWsUrl()` 中的 `isSecure` 判断 |
| Mock 服务器开关 | 测试环境数据模拟控制 | `MOCK_SERVER.ENABLED/AUTO_DETECT` |
| 速率限制配置 | 前端请求频率控制参考 | `RATE_LIMITS` 配置项 |
| WebSocket 重连策略 | 断线重连参数配置 | `WS_CONFIG` 配置对象 |

### 2.2 端点分类设计

```javascript
ENDPOINTS: {
  // 根与信息端点
  ROOT: '/',                    // API 根路径
  INFO: '/api/v1/info',         // 服务信息
  STATUS: '/api/v1/status',     // 服务状态
  METRICS: '/api/v1/metrics',   // 指标数据

  // 健康检查端点 (Kubernetes 风格)
  HEALTH: {
    SYSTEM: '/health/health',   // 完整健康状态
    READY: '/health/ready',     // 就绪探针
    LIVE: '/health/live',       // 存活探针
    METRICS: '/health/metrics', // 健康指标
    VERSION: '/health/version'  // 版本信息
  },

  // 姿态估计端点
  POSE: {
    CURRENT: '/api/v1/pose/current',              // 当前姿态
    ANALYZE: '/api/v1/pose/analyze',              // 分析姿态
    ZONE_OCCUPANCY: '/api/v1/pose/zones/{zone_id}/occupancy',  // 区域占用
    ZONES_SUMMARY: '/api/v1/pose/zones/summary',  // 区域汇总
    HISTORICAL: '/api/v1/pose/historical',        // 历史数据
    ACTIVITIES: '/api/v1/pose/activities',        // 活动记录
    CALIBRATE: '/api/v1/pose/calibrate',          // 校准
    CALIBRATION_STATUS: '/api/v1/pose/calibration/status',
    STATS: '/api/v1/pose/stats'                   // 统计信息
  },

  // 流式服务端点
  STREAM: {
    STATUS: '/api/v1/stream/status',              // 流状态
    START: '/api/v1/stream/start',                // 启动流
    STOP: '/api/v1/stream/stop',                  // 停止流
    CLIENTS: '/api/v1/stream/clients',            // 客户端列表
    DISCONNECT_CLIENT: '/api/v1/stream/clients/{client_id}',
    BROADCAST: '/api/v1/stream/broadcast',        // 广播消息
    METRICS: '/api/v1/stream/metrics',            // 流指标
    WS_POSE: '/api/v1/stream/pose',               // WebSocket 姿态流
    WS_EVENTS: '/api/v1/stream/events'            // WebSocket 事件流
  },

  // 开发调试用端点
  DEV: {
    CONFIG: '/api/v1/dev/config',   // 配置查看
    RESET: '/api/v1/dev/reset'      // 重置状态
  }
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 API_CONFIG 对象结构

```javascript
API_CONFIG = {
  // 基础配置
  BASE_URL: string,           // 自动检测或默认的 API 基础 URL
  API_VERSION: '/api/v1',     // API 版本前缀
  WS_PREFIX: 'ws://',         // WebSocket 协议前缀
  WSS_PREFIX: 'wss://',       // WebSocket Secure 协议前缀

  // 功能开关
  MOCK_SERVER: {
    ENABLED: boolean,         // 是否启用 Mock 服务器
    AUTO_DETECT: boolean      // 是否自动检测后端可用性
  },

  // 端点定义 (见 2.2 节)
  ENDPOINTS: { ... },

  // 请求默认配置
  DEFAULT_HEADERS: {
    'Content-Type': 'application/json',
    'Accept': 'application/json'
  },

  // 速率限制参考值
  RATE_LIMITS: {
    REQUESTS_PER_MINUTE: 60,
    BURST_LIMIT: 10
  },

  // WebSocket 连接配置
  WS_CONFIG: {
    RECONNECT_DELAY: 5000,           // 重连延迟 (ms)
    MAX_RECONNECT_ATTEMPTS: 5,       // 最大重连次数
    PING_INTERVAL: 30000,            // 心跳间隔 (ms)
    MESSAGE_TIMEOUT: 10000           // 消息超时 (ms)
  }
}
```

#### 3.1.2 URL 构建流程

```
buildApiUrl(endpoint, params)
├── 基础 URL 拼接: `${API_CONFIG.BASE_URL}${endpoint}`
├── 路径参数替换: 替换 `{key}` → `params[key]`
└── 查询参数追加: 剩余参数 → `URLSearchParams` → `?key=value`

buildWsUrl(endpoint, params)
├── 协议检测: window.location.protocol === 'https:' ?
├── 协议选择: 'wss://' : 'ws://'
├── 主机提取: window.location.host
├── URL 拼接: `${protocol}${host}${endpoint}`
└── 查询参数追加: 同 buildApiUrl
```

### 3.2 关键流程详解

#### 3.2.1 自动 URL 检测流程

```javascript
// 代码位置: api.config.js 第 5-7 行
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
```

**流程说明**:
1. 检查是否在浏览器环境 (`typeof window !== 'undefined'`)
2. 检查 `window.location` 和 `window.location.origin` 是否存在
3. 存在则使用页面来源作为 API 基础 URL
4. 不存在（如 SSR/Node 环境）则使用默认 `http://localhost:3000`

**应用场景**:
- Docker Compose: UI 在 `:3000`，API 在同端口 → 自动匹配
- 本地开发: UI 在 `:8080`，API 代理到同端口 → 自动匹配
- 生产部署: UI 和 API 同域名 → 自动匹配

#### 3.2.2 WebSocket 协议匹配流程

```javascript
// 代码位置: api.config.js 第 115-126 行
export function buildWsUrl(endpoint, params = {}) {
  // Match WebSocket protocol to page protocol: https → wss, http → ws.
  // Previous logic forced wss:// on non-localhost HTTP, breaking LAN/Docker
  // deployments served over plain HTTP. See issue #272.
  const isSecure = window.location.protocol === 'https:';
  const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
  const host = window.location.host;
  let url = `${protocol}${host}${endpoint}`;
  // ... query params
}
```

**关键设计决策** (Issue #272 修复):
- **旧逻辑**: 非 localhost HTTP 强制使用 wss://
- **新逻辑**: 严格根据页面协议匹配 (https → wss, http → ws)
- **原因**: LAN/Docker 部署可能使用纯 HTTP，强制 wss 会导致连接失败

#### 3.2.3 路径参数替换流程

```javascript
// 代码位置: api.config.js 第 94-112 行
export function buildApiUrl(endpoint, params = {}) {
  let url = `${API_CONFIG.BASE_URL}${endpoint}`;
  
  // Replace path parameters
  Object.keys(params).forEach(key => {
    if (url.includes(`{${key}}`)) {
      url = url.replace(`{${key}}`, params[key]);
      delete params[key];  // 已使用的参数不再作为查询参数
    }
  });
  
  // Add query parameters (remaining params)
  const queryParams = new URLSearchParams(params);
  if (queryParams.toString()) {
    url += `?${queryParams.toString()}`;
  }
  
  return url;
}
```

**示例**:
```javascript
buildApiUrl('/api/v1/pose/zones/{zone_id}/occupancy', { 
  zone_id: 'zone1', 
  start_time: '2024-01-01' 
})
// 结果: "http://localhost:3000/api/v1/pose/zones/zone1/occupancy?start_time=2024-01-01"
```

### 3.3 协议与命令

#### 3.3.1 HTTP 协议支持

| 方法 | 使用位置 | 说明 |
|------|----------|------|
| GET | `apiService.get()` | 获取数据，支持查询参数 |
| POST | `apiService.post()` | 提交数据，JSON body |
| PUT | `apiService.put()` | 更新数据，JSON body |
| DELETE | `apiService.delete()` | 删除资源 |

#### 3.3.2 WebSocket 协议支持

```javascript
// WebSocket 端点定义
WS_POSE: '/api/v1/stream/pose'      // 姿态数据流
WS_EVENTS: '/api/v1/stream/events'  // 系统事件流

// 使用示例 (websocket.service.js)
wsService.connect(API_CONFIG.ENDPOINTS.STREAM.WS_POSE, params, handlers)
```

**消息类型** (由 pose.service.js 处理):
- `connection_established`: 连接建立确认
- `pose_data`: 姿态数据帧
- `historical_data`: 历史数据
- `zone_statistics`: 区域统计
- `system_event`: 系统事件
- `pong`: 心跳响应

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖本文件的模块

| 文件路径 | 导入内容 | 使用方式 |
|----------|----------|----------|
| `ui/services/api.service.js` | `API_CONFIG`, `buildApiUrl` | HTTP 请求构建、Header 配置 |
| `ui/services/websocket.service.js` | `API_CONFIG`, `buildWsUrl` | WebSocket URL 构建、协议选择 |
| `ui/services/pose.service.js` | `API_CONFIG` | 姿态端点调用、流配置 |
| `ui/services/stream.service.js` | `API_CONFIG` | 流管理端点调用 |
| `ui/services/health.service.js` | `API_CONFIG` | 健康检查端点调用 |
| `ui/services/training.service.js` | `buildWsUrl` | 训练进度 WebSocket |
| `ui/utils/backend-detector.js` | `API_CONFIG` | 后端可用性检测 |
| `ui/tests/test-runner.js` | `API_CONFIG`, `buildApiUrl`, `buildWsUrl` | 配置测试验证 |
| `ui/tests/integration-test.html` | `API_CONFIG` | 集成测试配置切换 |

### 4.2 调用链分析

#### 4.2.1 HTTP API 调用链

```
DashboardTab.loadInitialData()
  ↓
healthService.getApiInfo() / poseService.getStats()
  ↓
apiService.get(endpoint, params)
  ↓
buildApiUrl(endpoint, params)  [api.config.js]
  ↓
fetch(finalUrl, options)
```

#### 4.2.2 WebSocket 调用链

```
LiveDemoTab.startDemo()
  ↓
poseService.startPoseStream(options)
  ↓
wsService.connect(API_CONFIG.ENDPOINTS.STREAM.WS_POSE, params, handlers)
  ↓
buildWsUrl(endpoint, params)  [api.config.js]
  ↓
new WebSocket(url)
```

#### 4.2.3 Mock 服务器切换链

```
app.js initializeServices()
  ↓
backendDetector.shouldUseMockServer()
  ↓
检查 API_CONFIG.MOCK_SERVER.ENABLED
  ↓
是 → mockServer.start() → 拦截 fetch/WebSocket
否 → 直接连接真实后端
```

### 4.3 配置传播路径

```
api.config.js
├── API_CONFIG.BASE_URL ───────┬──→ api.service.js (请求基础 URL)
│                              ├──→ backend-detector.js (健康检查 URL)
│                              └──→ mock-server.js (Mock 开关判断)
│
├── API_CONFIG.ENDPOINTS ──────┬──→ pose.service.js (姿态端点)
│                              ├──→ stream.service.js (流端点)
│                              ├──→ health.service.js (健康端点)
│                              └──→ api.service.js (通用端点)
│
├── API_CONFIG.WS_CONFIG ──────→ websocket.service.js (重连配置)
│
├── API_CONFIG.MOCK_SERVER ────┬──→ backend-detector.js (Mock 判断)
│                              └──→ integration-test.html (测试切换)
│
├── buildApiUrl() ─────────────→ api.service.js (URL 构建)
│
└── buildWsUrl() ──────────────┬──→ websocket.service.js (WS URL)
                               └──→ training.service.js (训练 WS)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 依赖项 | 说明 |
|----------|--------|------|
| 浏览器 API | `window.location` | URL 检测、协议判断 |
| 浏览器 API | `window.location.origin` | 基础 URL 获取 |
| 浏览器 API | `window.location.protocol` | 协议类型判断 |
| 浏览器 API | `window.location.host` | 主机地址获取 |
| 浏览器 API | `URLSearchParams` | 查询参数序列化 |
| 浏览器 API | `WebSocket` | WebSocket 连接 (通过 buildWsUrl 配置) |

### 5.2 与后端 API 的契约

#### 5.2.1 REST API 契约

```yaml
# 健康检查端点
GET /health/live:
  response: { status: "alive", timestamp: ISO8601 }

GET /health/health:
  response: {
    status: "healthy" | "degraded" | "unhealthy",
    timestamp: ISO8601,
    components: {
      pose: { status: string, message: string },
      hardware: { status: string, message: string },
      stream: { status: string, message: string }
    },
    system_metrics: {
      cpu: { percent: number },
      memory: { percent: number },
      disk: { percent: number }
    }
  }

# 姿态端点
GET /api/v1/pose/current:
  query: { zone_ids?, confidence_threshold?, max_persons?, include_keypoints?, include_segmentation? }
  response: { timestamp: ISO8601, persons: Person[], processing_time: number, zone_id: string }

GET /api/v1/pose/zones/{zone_id}/occupancy:
  response: { zone_id: string, person_count: number, persons: Person[] }

# 流端点
POST /api/v1/stream/start:
  response: { message: string, status: "active" }

POST /api/v1/stream/stop:
  response: { message: string, status: "inactive" }
```

#### 5.2.2 WebSocket 消息契约

```yaml
# 客户端 → 服务器
{
  type: "ping",
  timestamp: number,
  connectionId: string
}

# 服务器 → 客户端
{
  type: "pong" | "connection_established" | "pose_data" | "error",
  payload?: any,
  timestamp?: ISO8601,
  zone_id?: string,
  data?: { pose: { persons: Person[] }, confidence: number, activity: string },
  metadata?: { frame_id: string, processing_time_ms: number }
}
```

### 5.3 与移动端代码的关系

项目同时包含移动端 React Native 实现 (`ui/mobile/`)，其 API 配置独立：

```typescript
// ui/mobile/src/constants/api.ts
export const API_ROOT = '/api/v1';
export const API_POSE_STATUS_PATH = '/api/v1/pose/status';
// ... 其他端点

// ui/mobile/src/services/api.service.ts
// 使用 axios 而非原生 fetch，配置方式不同
class ApiService {
  private baseUrl = '';
  setBaseUrl(url: string): void { ... }
}
```

**注意**: 移动端配置与主 UI 配置是**独立维护**的，修改 `api.config.js` 时需同步检查移动端配置。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 协议匹配风险 (已修复)

| 风险项 | 详情 | 状态 |
|--------|------|------|
| Issue #272 | LAN/Docker HTTP 部署时强制 wss 导致连接失败 | ✅ 已修复 |
| 修复方案 | 根据页面协议严格匹配 ws/wss | 代码第 119-122 行 |

#### 6.1.2 环境检测风险

```javascript
// 潜在问题: SSR/Node 环境检测
const _origin = (typeof window !== 'undefined' && ...)
  ? window.location.origin
  : 'http://localhost:3000';
```

- **风险**: 在 SSR 或测试环境中可能误判
- **影响**: 可能导致服务端渲染时 API 地址错误
- **缓解**: 当前项目为纯客户端 SPA，无 SSR

#### 6.1.3 Mock 服务器配置风险

```javascript
MOCK_SERVER: {
  ENABLED: false,      // 需要手动开启
  AUTO_DETECT: false   // 已禁用，避免误判
}
```

- **风险**: 生产环境误开启 Mock 会导致数据异常
- **缓解**: 默认关闭，且 `AUTO_DETECT` 已禁用

### 6.2 边界条件

| 边界条件 | 行为 | 测试覆盖 |
|----------|------|----------|
| `window` 不存在 | 使用默认 `http://localhost:3000` | test-runner.js |
| 路径参数缺失 | URL 保留 `{key}` 占位符 | test-runner.js |
| 空参数对象 | 仅返回基础 URL | test-runner.js |
| 特殊字符参数 | `URLSearchParams` 自动编码 | 未明确测试 |
| 超长参数值 | 依赖浏览器 URL 长度限制 | 未测试 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **TypeScript 迁移**
   ```typescript
   // 建议添加类型定义
   interface ApiConfig {
     BASE_URL: string;
     API_VERSION: '/api/v1';
     ENDPOINTS: {
       POSE: { CURRENT: string; ANALYZE: string; ... }
       // ...
     }
   }
   ```

2. **环境变量支持**
   ```javascript
   // 支持构建时注入配置
   const _origin = import.meta.env.VITE_API_URL || window.location.origin;
   ```

3. **路径参数验证**
   ```javascript
   // 添加必填参数检查
   export function buildApiUrl(endpoint, params = {}, requiredParams = []) {
     requiredParams.forEach(key => {
       if (!params[key]) throw new Error(`Missing required param: ${key}`);
     });
     // ...
   }
   ```

#### 6.3.2 中优先级

4. **API 版本动态协商**
   ```javascript
   // 启动时检测服务器支持的 API 版本
   async function negotiateApiVersion() {
     const versions = await fetch('/api/versions');
     // 选择兼容版本
   }
   ```

5. **配置热更新**
   ```javascript
   // 支持运行时切换 API 地址（用于多环境调试）
   export function setBaseUrl(newUrl) {
     API_CONFIG.BASE_URL = newUrl;
   }
   ```

6. **移动端配置统一**
   - 考虑将 `api.config.js` 作为单一数据源
   - 移动端通过适配层使用相同配置

#### 6.3.3 低优先级

7. **文档自动生成**
   - 从 `ENDPOINTS` 定义生成 API 文档
   - 与后端 OpenAPI/Swagger 定义同步

8. **请求缓存配置**
   ```javascript
   // 添加端点级缓存配置
   ENDPOINTS: {
     POSE: {
       CURRENT: { path: '/api/v1/pose/current', cache: 5000 }
     }
   }
   ```

### 6.4 测试覆盖分析

| 测试文件 | 覆盖内容 | 缺失覆盖 |
|----------|----------|----------|
| `test-runner.js` | `buildApiUrl` 基础功能、路径参数、查询参数 | 边界值、错误处理 |
| `test-runner.js` | `buildWsUrl` 协议选择 | wss 场景、异常协议 |
| `integration-test.html` | Mock 模式切换、端到端流程 | 网络异常、超时处理 |

**建议补充测试**:
```javascript
// 协议匹配测试
testRunner.test('buildWsUrl uses wss for https pages', 'apiConfig', () => {
  // 模拟 https 环境
  Object.defineProperty(window, 'location', {
    value: { protocol: 'https:', host: 'example.com' }
  });
  const url = buildWsUrl('/ws');
  testRunner.assert(url.startsWith('wss://'), 'Should use wss:// for https');
});

// 错误处理测试
testRunner.test('buildApiUrl handles missing path params', 'apiConfig', () => {
  const url = buildApiUrl('/api/{id}', {});
  testRunner.assert(url.includes('{id}'), 'Should preserve missing param placeholder');
});
```

---

## 7. 总结

`api.config.js` 是 WiFi-DensePose UI 的**核心配置基础设施**，其设计特点：

1. **环境自适应**: 自动检测部署环境，支持 Docker/本地/生产
2. **协议安全**: 修复了 Issue #272，确保 WebSocket 协议正确匹配
3. **分层端点**: 清晰的端点组织结构，便于维护和扩展
4. **测试友好**: Mock 服务器配置支持离线开发和测试

**关键代码行数**: 135 行（含注释和空行）  
**导出内容**: `API_CONFIG`, `buildApiUrl`, `buildWsUrl`  
**依赖方**: 9 个文件直接导入，覆盖所有 API 通信场景

---

*文档结束*
