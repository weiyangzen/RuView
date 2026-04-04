# ui/config 目录深度研究文档

**研究对象**: `ui/config/api.config.js` 及相关依赖系统  
**研究范围**: WiFi-DensePose UI 项目的 API 配置模块  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ui/config/api.config.js` 是 WiFi-DensePose UI 项目的**核心 API 配置中心**，负责：

1. **统一端点管理**: 集中定义所有后端 API 端点路径，包括 REST API 和 WebSocket 端点
2. **环境自适应**: 自动检测运行环境（Docker、本地开发、生产环境）并动态配置 base URL
3. **协议适配**: 智能切换 HTTP/HTTPS 和 WS/WSS 协议，解决 LAN/Docker 部署中的协议不匹配问题
4. **服务发现**: 与 `backend-detector.js` 协作，实现真实后端与 Mock 服务器的自动切换

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| **Docker 部署** | 容器内运行时自动使用 `window.location.origin` 作为 base URL |
| **本地开发** | 开发服务器 (:8080) 与后端 (:3000) 分离时的跨域处理 |
| **LAN 部署** | 纯 HTTP 环境下的 LAN 访问，避免强制 WSS 导致的连接失败 |
| **Mock 测试** | 后端不可用时自动降级到 Mock 服务器进行 UI 测试 |
| **移动端 React Native** | 通过 `ui/mobile/src/constants/api.ts` 提供独立的常量定义 |

### 1.3 架构位置

```
ui/
├── config/
│   └── api.config.js          # 核心配置（本研究对象）
├── services/
│   ├── api.service.js         # HTTP 服务封装，依赖 api.config.js
│   ├── websocket.service.js   # WebSocket 服务，依赖 api.config.js
│   ├── health.service.js      # 健康检查服务
│   ├── pose.service.js        # 姿态检测服务
│   ├── stream.service.js      # 流管理服务
│   └── training.service.js    # 训练服务
├── utils/
│   └── backend-detector.js    # 后端可用性检测
└── mobile/src/constants/
    └── api.ts                 # 移动端独立常量
```

---

## 2. 功能点目的

### 2.1 API_CONFIG 配置对象

```javascript
export const API_CONFIG = {
  BASE_URL: _origin,                    // 动态检测的基地址
  API_VERSION: '/api/v1',               // API 版本前缀
  WS_PREFIX: 'ws://',                   // WebSocket 协议前缀
  WSS_PREFIX: 'wss://',                 // WebSocket Secure 协议前缀
  
  MOCK_SERVER: {
    ENABLED: false,                     // Mock 服务器开关
    AUTO_DETECT: false,                 // 自动检测开关（当前禁用）
  },
  
  ENDPOINTS: {                          // 端点定义分组
    ROOT: '/',
    INFO: '/api/v1/info',
    STATUS: '/api/v1/status',
    METRICS: '/api/v1/metrics',
    HEALTH: { /* 健康检查端点 */ },
    POSE: { /* 姿态检测端点 */ },
    STREAM: { /* 流管理端点 */ },
    DEV: { /* 开发模式端点 */ }
  },
  
  DEFAULT_HEADERS: {                    // 默认请求头
    'Content-Type': 'application/json',
    'Accept': 'application/json'
  },
  
  RATE_LIMITS: {                        // 速率限制配置
    REQUESTS_PER_MINUTE: 60,
    BURST_LIMIT: 10
  },
  
  WS_CONFIG: {                          // WebSocket 连接配置
    RECONNECT_DELAY: 5000,
    MAX_RECONNECT_ATTEMPTS: 5,
    PING_INTERVAL: 30000,
    MESSAGE_TIMEOUT: 10000
  }
};
```

### 2.2 核心功能函数

#### `buildApiUrl(endpoint, params)` - REST API URL 构建

**目的**: 构建完整的 REST API URL，支持路径参数替换和查询参数附加

**功能特性**:
- 路径参数替换: `/api/v1/pose/zones/{zone_id}/occupancy` → `/api/v1/pose/zones/zone1/occupancy`
- 查询参数编码: 自动使用 `URLSearchParams` 进行 URL 编码
- 基地址拼接: 自动拼接 `API_CONFIG.BASE_URL`

**代码路径**: `ui/config/api.config.js:94-112`

#### `buildWsUrl(endpoint, params)` - WebSocket URL 构建

**目的**: 构建 WebSocket URL，智能处理协议切换

**关键修复** (Issue #272):
```javascript
// 修复前的问题: 非 localhost HTTP 环境下强制使用 wss://，导致 LAN/Docker 部署失败
// 修复后的逻辑: 根据页面协议智能选择 ws/wss
const isSecure = window.location.protocol === 'https:';
const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
```

**代码路径**: `ui/config/api.config.js:115-135`

### 2.3 移动端独立配置

`ui/mobile/src/constants/api.ts` 提供了 React Native 移动端的独立常量定义：

```typescript
export const API_ROOT = '/api/v1';
export const API_POSE_STATUS_PATH = '/api/v1/pose/status';
export const API_POSE_FRAMES_PATH = '/api/v1/pose/frames';
export const API_STREAM_POSE_PATH = '/api/v1/stream/pose';
// ... 其他路径常量
```

**设计差异**:
- Web 端使用动态配置对象 (`API_CONFIG`)，支持运行时修改
- 移动端使用静态常量，编译时确定，类型安全

---

## 3. 具体技术实现

### 3.1 环境自适应机制

```javascript
// 自动检测后端 URL
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';

export const API_CONFIG = {
  BASE_URL: _origin,  // 使用页面 origin 作为默认值
  // ...
};
```

**技术细节**:
- 使用 `typeof window` 检查确保 SSR/Node 环境兼容性
- 回退到 `http://localhost:3000` 作为开发默认值
- 在 Docker 容器中自动适应 `:3000` 端口

### 3.2 路径参数替换算法

```javascript
export function buildApiUrl(endpoint, params = {}) {
  let url = `${API_CONFIG.BASE_URL}${endpoint}`;
  
  // 阶段 1: 替换路径参数 {key}
  Object.keys(params).forEach(key => {
    if (url.includes(`{${key}}`)) {
      url = url.replace(`{${key}}`, params[key]);
      delete params[key];  // 删除已使用的参数
    }
  });
  
  // 阶段 2: 附加剩余参数作为查询字符串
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
  zone_id: 'living_room', 
  include_metadata: true 
});
// 结果: "http://localhost:3000/api/v1/pose/zones/living_room/occupancy?include_metadata=true"
```

### 3.3 WebSocket 协议选择逻辑

```javascript
export function buildWsUrl(endpoint, params = {}) {
  // 根据页面协议智能选择 WebSocket 协议
  const isSecure = window.location.protocol === 'https:';
  const protocol = isSecure
    ? API_CONFIG.WSS_PREFIX    // https: → wss://
    : API_CONFIG.WS_PREFIX;    // http: → ws://

  const host = window.location.host;
  let url = `${protocol}${host}${endpoint}`;
  
  // 附加查询参数
  const queryParams = new URLSearchParams(params);
  if (queryParams.toString()) {
    url += `?${queryParams.toString()}`;
  }
  
  return url;
}
```

**解决的问题**:
- LAN 环境下的纯 HTTP 部署不再被强制升级到 WSS
- Docker 本地开发环境协议一致性

### 3.4 端点定义结构

| 分组 | 端点 | 路径 | 用途 |
|------|------|------|------|
| Root | ROOT | `/` | 服务根路径 |
| | INFO | `/api/v1/info` | API 信息 |
| | STATUS | `/api/v1/status` | 服务状态 |
| Health | SYSTEM | `/health/health` | 系统健康检查 |
| | READY | `/health/ready` | 就绪探针 |
| | LIVE | `/health/live` | 存活探针 |
| | METRICS | `/health/metrics` | 系统指标 |
| | VERSION | `/health/version` | 版本信息 |
| Pose | CURRENT | `/api/v1/pose/current` | 当前姿态数据 |
| | ANALYZE | `/api/v1/pose/analyze` | 姿态分析 |
| | ZONE_OCCUPANCY | `/api/v1/pose/zones/{zone_id}/occupancy` | 区域占用率 |
| | ZONES_SUMMARY | `/api/v1/pose/zones/summary` | 区域摘要 |
| | HISTORICAL | `/api/v1/pose/historical` | 历史数据 |
| | ACTIVITIES | `/api/v1/pose/activities` | 活动记录 |
| | CALIBRATE | `/api/v1/pose/calibrate` | 系统校准 |
| | CALIBRATION_STATUS | `/api/v1/pose/calibration/status` | 校准状态 |
| | STATS | `/api/v1/pose/stats` | 统计数据 |
| Stream | STATUS | `/api/v1/stream/status` | 流状态 |
| | START | `/api/v1/stream/start` | 启动流 |
| | STOP | `/api/v1/stream/stop` | 停止流 |
| | CLIENTS | `/api/v1/stream/clients` | 客户端列表 |
| | DISCONNECT_CLIENT | `/api/v1/stream/clients/{client_id}` | 断开客户端 |
| | BROADCAST | `/api/v1/stream/broadcast` | 广播消息 |
| | METRICS | `/api/v1/stream/metrics` | 流指标 |
| | WS_POSE | `/api/v1/stream/pose` | WebSocket 姿态流 |
| | WS_EVENTS | `/api/v1/stream/events` | WebSocket 事件流 |
| Dev | CONFIG | `/api/v1/dev/config` | 开发配置 |
| | RESET | `/api/v1/dev/reset` | 重置系统 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心配置文件

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `ui/config/api.config.js` | 135 | API 配置中心（本研究对象） |
| `ui/mobile/src/constants/api.ts` | 14 | 移动端 API 常量 |
| `ui/mobile/src/constants/websocket.ts` | 3 | 移动端 WebSocket 常量 |

### 4.2 直接依赖文件

| 文件路径 | 引用方式 | 使用场景 |
|----------|----------|----------|
| `ui/services/api.service.js` | `import { API_CONFIG, buildApiUrl }` | HTTP 请求基类 |
| `ui/services/websocket.service.js` | `import { API_CONFIG, buildWsUrl }` | WebSocket 连接管理 |
| `ui/services/health.service.js` | `import { API_CONFIG }` | 健康检查服务 |
| `ui/services/pose.service.js` | `import { API_CONFIG }` | 姿态检测服务 |
| `ui/services/stream.service.js` | `import { API_CONFIG }` | 流管理服务 |
| `ui/services/training.service.js` | `import { buildWsUrl }` | 训练进度 WebSocket |
| `ui/utils/backend-detector.js` | `import { API_CONFIG }` | 后端可用性检测 |
| `ui/tests/test-runner.js` | `import { API_CONFIG, buildApiUrl, buildWsUrl }` | 单元测试 |

### 4.3 移动端依赖

| 文件路径 | 引用方式 | 使用场景 |
|----------|----------|----------|
| `ui/mobile/src/services/api.service.ts` | `import { API_POSE_STATUS_PATH, ... }` | 移动端 HTTP 服务 |
| `ui/mobile/src/services/ws.service.ts` | `import { WS_PATH }` | 移动端 WebSocket 服务 |

### 4.4 关键调用链

#### HTTP 请求调用链
```
DashboardTab.updateStatus() 
  → healthService.getSystemHealth()
    → apiService.get(API_CONFIG.ENDPOINTS.HEALTH.SYSTEM)
      → buildApiUrl(endpoint, params)
        → fetch(finalUrl, options)
```

#### WebSocket 连接调用链
```
PoseService.startPoseStream()
  → wsService.connect(API_CONFIG.ENDPOINTS.STREAM.WS_POSE, ...)
    → buildWsUrl(endpoint, params)
      → new WebSocket(url)
```

#### 后端检测调用链
```
WiFiDensePoseApp.initializeServices()
  → backendDetector.shouldUseMockServer()
    → backendDetector.checkBackendAvailability()
      → fetch(`${API_CONFIG.BASE_URL}/health/live`)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 名称 | 用途 |
|----------|------|------|
| 浏览器 API | `window.location` | 获取 origin、protocol、host |
| 浏览器 API | `window.fetch` | HTTP 请求（通过 api.service.js） |
| 浏览器 API | `WebSocket` | WebSocket 连接（通过 websocket.service.js） |
| 标准库 | `URLSearchParams` | 查询参数编码 |

### 5.2 内部模块交互

```
┌─────────────────────────────────────────────────────────────────┐
│                        api.config.js                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ API_CONFIG   │  │ buildApiUrl  │  │ buildWsUrl           │  │
│  │  - BASE_URL  │  │  - REST URL  │  │  - WebSocket URL     │  │
│  │  - ENDPOINTS │  │    builder   │  │    builder           │  │
│  │  - WS_CONFIG │  │              │  │  - Protocol switch   │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
└─────────┼─────────────────┼─────────────────────┼──────────────┘
          │                 │                     │
          ▼                 ▼                     ▼
┌─────────────────┐ ┌──────────────┐ ┌──────────────────────────┐
│ api.service.js  │ │ health/      │ │ websocket.service.js     │
│  - HTTP client  │ │ pose/        │ │  - WS connection mgr     │
│  - Interceptors │ │ stream       │ │  - Reconnect logic       │
└─────────────────┘ │ services     │ └──────────────────────────┘
                    └──────────────┘
```

### 5.3 配置继承关系

```
Web 端配置 (api.config.js)
├── BASE_URL: window.location.origin
├── API_VERSION: '/api/v1'
├── ENDPOINTS: { ... }
└── WS_CONFIG: { ... }

移动端配置 (mobile/src/constants/)
├── api.ts: 静态路径常量
├── websocket.ts: WS_PATH, RECONNECT_DELAYS, MAX_RECONNECT_ATTEMPTS
└── simulation.ts: SIMULATION_TICK_INTERVAL_MS
```

### 5.4 运行时配置修改

```javascript
// Mock 模式切换示例（来自 integration-test.html）
window.toggleMockMode = async () => {
  API_CONFIG.MOCK_SERVER.ENABLED = !API_CONFIG.MOCK_SERVER.ENABLED;
  backendDetector.forceCheck();  // 强制重新检测
  
  if (API_CONFIG.MOCK_SERVER.ENABLED) {
    mockServer.start();
  } else {
    mockServer.stop();
  }
};
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: SSR 兼容性
**问题**: 直接使用 `window` 对象在服务端渲染 (SSR) 环境下会报错

**当前处理**:
```javascript
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
```

**评估**: 已处理，但回退值硬编码可能不适合所有部署场景

#### 风险 2: 协议检测局限性
**问题**: `buildWsUrl` 仅根据页面协议选择 ws/wss，不考虑后端实际支持的协议

**场景**: 如果页面通过 HTTPS 加载，但后端 WebSocket 仅支持 WS，连接将失败

**代码位置**: `ui/config/api.config.js:119-122`

#### 风险 3: Mock 服务器配置耦合
**问题**: `MOCK_SERVER.ENABLED` 是全局状态，多实例场景下可能产生竞态条件

**代码位置**: `ui/config/api.config.js:16-19`

### 6.2 边界条件

| 边界条件 | 行为 | 测试覆盖 |
|----------|------|----------|
| `window` 未定义 | 使用默认 `http://localhost:3000` | 需验证 |
| `window.location.origin` 为空 | 依赖浏览器实现，通常不会为空 | 未覆盖 |
| 路径参数未提供 | 保留 `{key}` 占位符 | 需验证 |
| 查询参数值为 `undefined` | `URLSearchParams` 会编码为 `"undefined"` | 需验证 |
| 端点路径以 `/` 开头 | 正常处理 | 已覆盖 |
| 端点路径不以 `/` 开头 | 正常处理 | 已覆盖 |

### 6.3 改进建议

#### 建议 1: 配置验证机制
```javascript
// 添加配置验证函数
export function validateApiConfig() {
  const required = ['BASE_URL', 'API_VERSION', 'ENDPOINTS'];
  for (const key of required) {
    if (!API_CONFIG[key]) {
      throw new Error(`API_CONFIG.${key} is required`);
    }
  }
  
  // 验证端点路径格式
  Object.values(API_CONFIG.ENDPOINTS).forEach(endpoint => {
    if (typeof endpoint === 'string' && !endpoint.startsWith('/')) {
      console.warn(`Endpoint ${endpoint} should start with /`);
    }
  });
}
```

#### 建议 2: 环境配置分离
```javascript
// 建议按环境分离配置
const configs = {
  development: { BASE_URL: 'http://localhost:3000', ... },
  docker: { BASE_URL: window.location.origin, ... },
  production: { BASE_URL: process.env.API_BASE_URL, ... }
};

export const API_CONFIG = configs[process.env.NODE_ENV] || configs.development;
```

#### 建议 3: WebSocket 协议协商
```javascript
// 建议添加协议协商机制
export async function buildWsUrlWithNegotiation(endpoint, params = {}) {
  const preferSecure = window.location.protocol === 'https:';
  
  // 尝试首选协议
  let url = buildWsUrlInternal(endpoint, params, preferSecure);
  if (await testWebSocketConnection(url)) {
    return url;
  }
  
  // 回退到备选协议
  url = buildWsUrlInternal(endpoint, params, !preferSecure);
  return url;
}
```

#### 建议 4: 类型安全（移动端已部分实现）
```typescript
// 建议为 Web 端添加 TypeScript 定义
interface ApiConfig {
  BASE_URL: string;
  API_VERSION: string;
  ENDPOINTS: {
    HEALTH: { SYSTEM: string; READY: string; ... };
    POSE: { CURRENT: string; ANALYZE: string; ... };
    // ...
  };
}
```

#### 建议 5: 统一移动端和 Web 端配置
当前移动端 (`ui/mobile/src/constants/api.ts`) 和 Web 端 (`ui/config/api.config.js`) 配置分离，可能导致端点不一致。建议：

1. 将配置提取到共享的 JSON/YAML 文件
2. 通过构建工具生成各平台代码
3. 或创建共享的 TypeScript 定义文件

### 6.4 测试覆盖分析

根据 `ui/tests/test-runner.js`，当前测试覆盖：

| 测试类别 | 测试项 | 覆盖状态 |
|----------|--------|----------|
| API_CONFIG | 必需端点存在 | ✅ 已覆盖 |
| buildApiUrl | URL 构建 | ✅ 已覆盖 |
| buildApiUrl | 路径参数替换 | ✅ 已覆盖 |
| buildWsUrl | WebSocket URL 构建 | ✅ 已覆盖 |

**缺失测试**:
- 环境自适应逻辑（`window.location.origin` 检测）
- 协议切换逻辑（HTTP/HTTPS → WS/WSS）
- 边界条件（空参数、特殊字符编码）
- Mock 服务器切换场景

---

## 7. 附录

### 7.1 相关 Issue 引用

- **Issue #272**: WebSocket 协议强制升级问题修复记录
  - 问题: 非 localhost HTTP 环境下强制使用 wss://
  - 修复: 根据页面协议智能选择 ws/wss
  - 代码位置: `ui/config/api.config.js:119-122`

### 7.2 文件哈希（参考）

```
ui/config/api.config.js: 135 lines
ui/services/api.service.js: 150 lines
ui/services/websocket.service.js: 610 lines
ui/utils/backend-detector.js: 102 lines
ui/mobile/src/constants/api.ts: 14 lines
ui/mobile/src/constants/websocket.ts: 3 lines
```

### 7.3 版本历史

| 版本 | 变更 | 日期 |
|------|------|------|
| v1 | 初始实现 | - |
| v2 | 添加 Issue #272 修复 | - |
| v3 | 添加移动端独立配置 | - |

---

**文档结束**
