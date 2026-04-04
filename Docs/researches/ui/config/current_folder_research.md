# ui/config 目录深度研究报告

## 1. 场景与职责

### 1.1 目录定位
`ui/config/` 是 WiFi-DensePose Web UI 的**核心配置目录**，负责集中管理前端与后端服务通信的所有 API 相关配置。该目录作为 UI 层的"单一配置源"(Single Source of Truth)，确保所有服务模块使用一致的端点定义和连接参数。

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| **开发环境** | 本地开发时动态检测后端服务 (:8080/:3000)，支持自动切换 Mock 模式 |
| **Docker 部署** | 容器环境通过 `window.location.origin` 自动适配端口 |
| **LAN 部署** | 支持局域网内 HTTP 部署，WebSocket 协议自动匹配页面协议 |
| **测试环境** | 通过 `MOCK_SERVER.ENABLED` 切换真实后端与 Mock 服务器 |
| **移动端适配** | 为 React Native 移动端提供并行但独立的 API 配置 |

### 1.3 核心职责

1. **端点集中定义**：统一管理 REST API 和 WebSocket 端点路径
2. **环境自适应**：根据页面 origin 自动推导 BASE_URL
3. **协议智能切换**：HTTP/HTTPS 环境自动匹配 ws/wss 协议
4. **Mock 模式控制**：支持无后端环境下的前端独立开发
5. **URL 构建工具**：提供带路径参数和查询参数的 URL 构建函数

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能点 | 目的 | 关键配置 |
|--------|------|----------|
| **BASE_URL 动态派生** | 支持多环境部署（Docker/dev/LAN） | `window.location.origin` 回退机制 |
| **ENDPOINTS 分层组织** | 按业务域（HEALTH/POSE/STREAM/DEV）组织端点 | 嵌套对象结构 |
| **MOCK_SERVER 配置** | 支持无后端测试 | `ENABLED`, `AUTO_DETECT` 双开关 |
| **WS_CONFIG** | WebSocket 连接可靠性配置 | 重连策略、心跳间隔、超时 |
| **buildApiUrl()** | 构建带参数的标准 REST URL | 路径参数替换 + 查询参数拼接 |
| **buildWsUrl()** | 构建协议自适应的 WebSocket URL | 协议匹配 + host 派生 |

### 2.2 设计意图

```javascript
// 关键设计：环境自适应的 BASE_URL
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
```

此设计解决了以下部署场景的 URL 配置问题：
- **Docker Compose**: 前端 (:3000) → 后端 (:3000 代理)
- **本地开发**: 前端 (:8080) → 后端 (:8000)
- **生产环境**: 前端/后端共用域名

### 2.3 Mock 模式设计

```javascript
MOCK_SERVER: {
  ENABLED: false,     // 主开关：强制使用 Mock
  AUTO_DETECT: false, // 自动检测：后端不可用时回退到 Mock
}
```

**注意**：`AUTO_DETECT` 当前被禁用（ADR-019），sensing tab 使用独立的 WebSocket (:8765)。

---

## 3. 具体技术实现

### 3.1 数据结构定义

```javascript
// API_CONFIG 对象结构（ui/config/api.config.js:9-91）
API_CONFIG = {
  BASE_URL: string,           // 动态派生的基础 URL
  API_VERSION: '/api/v1',     // API 版本前缀
  WS_PREFIX: 'ws://',         // 非安全 WebSocket 协议
  WSS_PREFIX: 'wss://',       // 安全 WebSocket 协议
  
  MOCK_SERVER: {
    ENABLED: boolean,
    AUTO_DETECT: boolean
  },
  
  ENDPOINTS: {
    ROOT: '/',
    INFO: '/api/v1/info',
    STATUS: '/api/v1/status',
    METRICS: '/api/v1/metrics',
    
    HEALTH: {
      SYSTEM: '/health/health',
      READY: '/health/ready',
      LIVE: '/health/live',
      METRICS: '/health/metrics',
      VERSION: '/health/version'
    },
    
    POSE: {
      CURRENT: '/api/v1/pose/current',
      ANALYZE: '/api/v1/pose/analyze',
      ZONE_OCCUPANCY: '/api/v1/pose/zones/{zone_id}/occupancy',  // 路径参数
      ZONES_SUMMARY: '/api/v1/pose/zones/summary',
      HISTORICAL: '/api/v1/pose/historical',
      ACTIVITIES: '/api/v1/pose/activities',
      CALIBRATE: '/api/v1/pose/calibrate',
      CALIBRATION_STATUS: '/api/v1/pose/calibration/status',
      STATS: '/api/v1/pose/stats'
    },
    
    STREAM: {
      STATUS: '/api/v1/stream/status',
      START: '/api/v1/stream/start',
      STOP: '/api/v1/stream/stop',
      CLIENTS: '/api/v1/stream/clients',
      DISCONNECT_CLIENT: '/api/v1/stream/clients/{client_id}',
      BROADCAST: '/api/v1/stream/broadcast',
      METRICS: '/api/v1/stream/metrics',
      WS_POSE: '/api/v1/stream/pose',      // WebSocket 端点
      WS_EVENTS: '/api/v1/stream/events'   // WebSocket 端点
    },
    
    DEV: {
      CONFIG: '/api/v1/dev/config',
      RESET: '/api/v1/dev/reset'
    }
  },
  
  DEFAULT_HEADERS: {
    'Content-Type': 'application/json',
    'Accept': 'application/json'
  },
  
  RATE_LIMITS: {
    REQUESTS_PER_MINUTE: 60,
    BURST_LIMIT: 10
  },
  
  WS_CONFIG: {
    RECONNECT_DELAY: 5000,         // 重连延迟（毫秒）
    MAX_RECONNECT_ATTEMPTS: 5,     // 最大重连次数
    PING_INTERVAL: 30000,          // 心跳间隔（毫秒）
    MESSAGE_TIMEOUT: 10000         // 消息超时（毫秒）
  }
}
```

### 3.2 关键流程

#### 3.2.1 URL 构建流程

```javascript
// buildApiUrl 实现（ui/config/api.config.js:94-112）
export function buildApiUrl(endpoint, params = {}) {
  let url = `${API_CONFIG.BASE_URL}${endpoint}`;
  
  // 步骤1: 替换路径参数 {zone_id} → actual_value
  Object.keys(params).forEach(key => {
    if (url.includes(`{${key}}`)) {
      url = url.replace(`{${key}}`, params[key]);
      delete params[key];  // 已使用的参数从查询参数中移除
    }
  });
  
  // 步骤2: 剩余参数转为查询字符串
  const queryParams = new URLSearchParams(params);
  if (queryParams.toString()) {
    url += `?${queryParams.toString()}`;
  }
  
  return url;
}

// 使用示例
buildApiUrl('/api/v1/pose/zones/{zone_id}/occupancy', { 
  zone_id: 'zone1', 
  include_stats: true 
});
// → "http://localhost:3000/api/v1/pose/zones/zone1/occupancy?include_stats=true"
```

#### 3.2.2 WebSocket URL 构建流程

```javascript
// buildWsUrl 实现（ui/config/api.config.js:115-135）
export function buildWsUrl(endpoint, params = {}) {
  // 关键修复：协议匹配页面协议（解决 issue #272）
  // https → wss, http → ws
  const isSecure = window.location.protocol === 'https:';
  const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
  
  // 从页面 origin 派生 host，支持任意端口
  const host = window.location.host;
  let url = `${protocol}${host}${endpoint}`;
  
  // 添加查询参数
  const queryParams = new URLSearchParams(params);
  if (queryParams.toString()) {
    url += `?${queryParams.toString()}`;
  }
  
  return url;
}
```

**历史问题**：早期实现强制在非 localhost HTTP 环境使用 `wss://`，导致 LAN/Docker HTTP 部署失败。当前实现通过检测 `window.location.protocol` 修复此问题。

### 3.3 协议与约定

#### 3.3.1 端点命名约定

| 类型 | 格式 | 示例 |
|------|------|------|
| REST 集合 | `/api/v1/{resource}s` | `/api/v1/pose/zones` |
| REST 单资源 | `/api/v1/{resource}/{id}` | `/api/v1/pose/zones/{zone_id}` |
| REST 操作 | `/api/v1/{resource}/{action}` | `/api/v1/pose/calibrate` |
| WebSocket | `/api/v1/stream/{type}` | `/api/v1/stream/pose` |
| Health | `/health/{check}` | `/health/health`, `/health/live` |

#### 3.3.2 路径参数标记

使用 `{param_name}` 标记路径参数，由 `buildApiUrl` 自动替换：

```javascript
ZONE_OCCUPANCY: '/api/v1/pose/zones/{zone_id}/occupancy',
DISCONNECT_CLIENT: '/api/v1/stream/clients/{client_id}'
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

```
ui/config/
└── api.config.js          # 核心配置文件（135 行）
```

### 4.2 消费方引用图谱

```
┌─────────────────────────────────────────────────────────────┐
│                    api.config.js                            │
│  (单一配置源)                                                │
└──────────────┬──────────────────────────────────────────────┘
               │
    ┌──────────┼──────────┬──────────┬──────────┐
    ▼          ▼          ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│ api    │ │ ws     │ │ pose   │ │ stream │ │ health │
│service │ │service │ │service │ │service │ │service │
└────────┘ └────────┘ └────────┘ └────────┘ └────────┘
    │          │          │          │          │
    ▼          ▼          ▼          ▼          ▼
┌──────────────────────────────────────────────────────┐
│              UI Components / App                      │
└──────────────────────────────────────────────────────┘
```

### 4.3 详细引用表

| 文件路径 | 导入内容 | 用途 |
|----------|----------|------|
| `ui/services/api.service.js:3` | `API_CONFIG`, `buildApiUrl` | REST API 请求基础 |
| `ui/services/websocket.service.js:3` | `API_CONFIG`, `buildWsUrl` | WebSocket 连接管理 |
| `ui/services/pose.service.js:3` | `API_CONFIG` | 姿态检测 API 调用 |
| `ui/services/stream.service.js:3` | `API_CONFIG` | 流控制 API 调用 |
| `ui/services/health.service.js:3` | `API_CONFIG` | 健康检查 API 调用 |
| `ui/services/training.service.js:4` | `buildWsUrl` | 训练进度 WebSocket |
| `ui/utils/backend-detector.js:3` | `API_CONFIG` | 后端可用性检测 |
| `ui/tests/test-runner.js:3` | `API_CONFIG`, `buildApiUrl`, `buildWsUrl` | 单元测试验证 |
| `ui/tests/integration-test.html:379` | `API_CONFIG` | 集成测试控制 |

### 4.4 关键代码行引用

| 功能 | 文件路径 | 行号 |
|------|----------|------|
| BASE_URL 动态派生 | `ui/config/api.config.js` | 5-7 |
| API_CONFIG 定义 | `ui/config/api.config.js` | 9-91 |
| ENDPOINTS 定义 | `ui/config/api.config.js` | 22-70 |
| buildApiUrl 实现 | `ui/config/api.config.js` | 94-112 |
| buildWsUrl 实现 | `ui/config/api.config.js` | 115-135 |
| URL 构建使用示例 | `ui/services/api.service.js` | 111-117 |
| WebSocket URL 构建 | `ui/services/websocket.service.js` | 51-52 |
| 后端检测使用 | `ui/utils/backend-detector.js` | 29, 65-71 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖类型 | 说明 |
|----------|------|
| **浏览器环境** | 依赖 `window.location.origin`, `window.location.protocol`, `window.location.host` |
| **URL API** | 使用 `URLSearchParams` 构建查询字符串 |
| **WebSocket API** | 消费方使用原生 `WebSocket` 对象 |
| **fetch API** | `api.service.js` 使用 fetch 发送 HTTP 请求 |

### 5.2 后端 API 契约

#### 5.2.1 REST 端点（Rust sensing-server）

```rust
// 路由定义（rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs:4727-4750）
.route("/health", get(health))
.route("/health/health", get(health_system))
.route("/health/live", get(health_live))
.route("/health/ready", get(health_ready))
.route("/health/version", get(health_version))
.route("/health/metrics", get(health_metrics))

.route("/api/v1/info", get(api_info))
.route("/api/v1/status", get(health_ready))
.route("/api/v1/metrics", get(health_metrics))

// POSE 端点
.route("/api/v1/pose/current", get(pose_current))
.route("/api/v1/pose/analyze", post(pose_analyze))
.route("/api/v1/pose/zones/:zone_id/occupancy", get(zone_occupancy))
.route("/api/v1/pose/zones/summary", get(zones_summary))

// STREAM 端点
.route("/api/v1/stream/status", get(stream_status))
.route("/api/v1/stream/start", post(stream_start))
.route("/api/v1/stream/stop", post(stream_stop))
.route("/api/v1/stream/clients", get(stream_clients))
.route("/api/v1/stream/clients/:client_id", delete(disconnect_client))
.route("/api/v1/stream/broadcast", post(stream_broadcast))
.route("/api/v1/stream/metrics", get(stream_metrics))
```

#### 5.2.2 WebSocket 端点

```rust
// WebSocket 升级路由
.route("/api/v1/stream/pose", get(ws_pose_stream))
.route("/api/v1/stream/events", get(ws_events_stream))
.route("/ws/sensing", get(ws_sensing_handler))  // ADR-019: sensing 专用
.route("/ws/train/progress", get(ws_train_progress))  // 训练进度
```

### 5.3 移动端并行配置

移动端（React Native）使用独立的配置定义：

```typescript
// ui/mobile/src/constants/api.ts
export const API_ROOT = '/api/v1';
export const API_POSE_CURRENT_PATH = '/api/v1/pose/current';
export const API_STREAM_POSE_PATH = '/api/v1/stream/pose';
export const API_HEALTH_LIVE_PATH = '/health/live';
// ...

// ui/mobile/src/constants/websocket.ts
export const WS_PATH = '/api/v1/stream/pose';
export const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
export const MAX_RECONNECT_ATTEMPTS = 10;
```

**注意**：移动端配置与 web 配置**独立维护**，存在同步风险（见第6章）。

### 5.4 依赖关系图

```
┌─────────────────────────────────────────────────────────────┐
│  ui/config/api.config.js                                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 运行时依赖:                                          │   │
│  │ • window.location (origin/protocol/host)            │   │
│  │ • URLSearchParams                                   │   │
│  └─────────────────────────────────────────────────────┘   │
└──────────────────────┬──────────────────────────────────────┘
                       │
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
┌────────────────┐ ┌────────┐ ┌────────────────┐
│ sensing-server │ │ v1 API │ │ mobile (parallel)│
│ (Rust/Axum)    │ │ (Python)│ │ (React Native) │
└────────────────┘ └────────┘ └────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **前后端端点不一致** | 高 | 移动端（`api.ts`）与 web（`api.config.js`）分别维护，易遗漏同步 |
| **MOCK_SERVER 配置侵入性** | 中 | 直接修改 `API_CONFIG.MOCK_SERVER.ENABLED` 是运行时全局状态变更 |
| **WS_CONFIG 与实现不一致** | 中 | `WS_CONFIG.RECONNECT_DELAY: 5000` 与 `websocket.service.js` 使用的指数退避不一致 |
| **路径参数硬编码** | 低 | `{zone_id}` 替换逻辑简单，不支持复杂 URL 模式 |
| **TypeScript 类型缺失** | 低 | 纯 JS 文件，无类型定义，IDE 提示有限 |

### 6.2 边界情况

#### 6.2.1 SSR/Node 环境

```javascript
// 当前实现：SSR 安全回退
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
```

在 Node.js 环境（如 SSR、测试）下自动回退到 `localhost:3000`，可能不符合实际测试需求。

#### 6.2.2 协议检测边界

```javascript
// 仅检测 https: 协议
const isSecure = window.location.protocol === 'https:';
```

在 `file://` 协议（Cordova/Electron）环境下，会错误地使用 `ws://`。

#### 6.2.3 路径参数替换

```javascript
// 简单字符串替换，不支持 URL 编码
url = url.replace(`{${key}}`, params[key]);
```

如果 `zone_id` 包含特殊字符（如 `/` 或 `?`），会导致 URL 解析错误。

### 6.3 改进建议

#### 6.3.1 短期改进（低风险）

1. **添加 TypeScript 类型定义**
   ```typescript
   // 建议：创建 api.config.d.ts
   export interface ApiConfig {
     BASE_URL: string;
     ENDPOINTS: {
       HEALTH: { SYSTEM: string; READY: string; /* ... */ };
       POSE: { CURRENT: string; /* ... */ };
       // ...
     };
     WS_CONFIG: {
       RECONNECT_DELAY: number;
       MAX_RECONNECT_ATTEMPTS: number;
       // ...
     };
   }
   ```

2. **统一移动端配置**
   ```javascript
   // 建议：从 api.config.js 生成 api.ts
   // 避免 ui/config/api.config.js 与 ui/mobile/src/constants/api.ts 重复定义
   ```

3. **路径参数 URL 编码**
   ```javascript
   // 修复：
   url = url.replace(`{${key}}`, encodeURIComponent(params[key]));
   ```

#### 6.3.2 中期改进（架构优化）

1. **配置分层**
   ```
   ui/config/
   ├── base.config.js      # 环境无关的常量
   ├── endpoints.config.js # 端点定义
   ├── env.config.js       # 环境检测逻辑
   └── index.js            # 聚合导出
   ```

2. **运行时配置注入**
   ```javascript
   // 通过 window.__APP_CONFIG__ 支持服务器端配置注入
   const BASE_URL = window.__APP_CONFIG__?.apiBaseUrl || window.location.origin;
   ```

3. **WebSocket 配置与实现对齐**
   ```javascript
   // 当前不一致：
   // api.config.js: WS_CONFIG.RECONNECT_DELAY = 5000 (固定)
   // websocket.service.js: reconnectDelays = [1000, 2000, 4000, ...] (指数退避)
   ```

#### 6.3.3 长期改进（架构演进）

1. **OpenAPI 生成**
   - 从后端 OpenAPI 规范自动生成 `api.config.js`
   - 确保前后端契约一致性

2. **配置验证**
   ```javascript
   // 运行时配置验证
   import { z } from 'zod';
   const ApiConfigSchema = z.object({
     BASE_URL: z.string().url(),
     ENDPOINTS: z.object({ /* ... */ })
   });
   ApiConfigSchema.parse(API_CONFIG);
   ```

### 6.4 测试覆盖

当前测试覆盖（`ui/tests/test-runner.js:207-233`）：

```javascript
// API 配置测试
testRunner.test('API_CONFIG contains required endpoints', 'apiConfig', () => {
  testRunner.assert(API_CONFIG.ENDPOINTS, 'ENDPOINTS should exist');
  testRunner.assert(API_CONFIG.ENDPOINTS.POSE, 'POSE endpoints should exist');
  testRunner.assert(API_CONFIG.ENDPOINTS.HEALTH, 'HEALTH endpoints should exist');
  testRunner.assert(API_CONFIG.ENDPOINTS.STREAM, 'STREAM endpoints should exist');
});

testRunner.test('buildApiUrl constructs correct URLs', 'apiConfig', () => {
  const url = buildApiUrl('/api/v1/pose/current', { zone_id: 'zone1', limit: 10 });
  testRunner.assert(url.includes('/api/v1/pose/current'), 'URL should contain endpoint');
  testRunner.assert(url.includes('zone_id=zone1'), 'URL should contain zone_id parameter');
});
```

**建议增加**：
- `buildWsUrl` 协议匹配测试
- 路径参数替换边界测试（特殊字符）
- SSR 环境回退测试

---

## 7. 附录

### 7.1 相关 ADR

| ADR | 标题 | 关联内容 |
|-----|------|----------|
| ADR-019 | Sensing-only UI Mode | `MOCK_SERVER.AUTO_DETECT: false` |
| ADR-043 | Sensing Server UI API Completion | `/api/v1/stream/*` 端点设计 |

### 7.2 版本历史

| 日期 | 变更 | 文件 |
|------|------|------|
| 2024-XX | 修复 issue #272：WebSocket 协议匹配 | `api.config.js:115-126` |
| 2024-XX | 禁用 AUTO_DETECT（ADR-019） | `api.config.js:18` |

### 7.3 参考链接

- 后端路由定义：`rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs:4727-4750`
- 移动端配置：`ui/mobile/src/constants/api.ts`
- 测试文件：`ui/tests/test-runner.js`
