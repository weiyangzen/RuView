# ui/config 目录深度研究报告

## 1. 场景与职责

### 1.1 目录定位
`ui/config` 是 WiFi-DensePose 前端 UI 项目的核心配置目录，负责集中管理所有与后端 API 通信相关的配置，包括 REST API 端点、WebSocket 端点、请求头、限流策略和连接参数等。

### 1.2 使用场景
- **开发环境**: 本地开发时自动检测后端服务可用性，支持 mock 服务器回退
- **Docker 部署**: 通过 `window.location.origin` 自动适配容器端口（:3000）
- **生产环境**: 支持 HTTPS/WSS 协议自动匹配，确保 LAN/Docker 部署下的 HTTP 兼容性
- **移动应用**: React Native 移动端通过独立的常量文件复用相同的 API 端点定义

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────────┐
│                        WiFi-DensePose UI                        │
├─────────────────────────────────────────────────────────────────┤
│  ui/config/api.config.js  ←──  单一配置源（本研究对象）          │
├─────────────────────────────────────────────────────────────────┤
│  调用方:                                                         │
│  • services/api.service.js      - HTTP 请求封装                  │
│  • services/websocket.service.js - WebSocket 连接管理            │
│  • services/sensing.service.js   - 感知数据流服务                │
│  • services/training.service.js  - 训练进度 WebSocket            │
│  • utils/backend-detector.js     - 后端可用性检测                │
│  • tests/test-runner.js          - 测试用例                      │
├─────────────────────────────────────────────────────────────────┤
│  移动端复用:                                                     │
│  • ui/mobile/src/constants/api.ts - React Native API 常量        │
│  • ui/mobile/src/constants/websocket.ts - WebSocket 配置         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键配置项 |
|---------|------|-----------|
| **BASE_URL 自动检测** | 支持多环境部署（Docker :3000, dev :8080） | `_origin` 从 `window.location.origin` 派生 |
| **API 端点集中定义** | 统一管理所有 REST API 路径 | `ENDPOINTS` 对象包含 POSE/STREAM/HEALTH/DEV 四大类 |
| **WebSocket URL 构建** | 自动匹配 ws/wss 协议，解决 LAN 部署问题 | `buildWsUrl()` 根据 `window.location.protocol` 选择协议 |
| **Mock 服务器控制** | 支持无后端环境下的 UI 开发测试 | `MOCK_SERVER.ENABLED` 和 `AUTO_DETECT` |
| **请求头模板** | 统一 JSON 请求格式 | `DEFAULT_HEADERS` |
| **限流配置** | 客户端侧速率限制提示 | `RATE_LIMITS` 定义每分钟 60 请求、突发 10 请求 |
| **WebSocket 重连策略** | 保证连接稳定性 | `WS_CONFIG` 包含指数退避重连参数 |

### 2.2 功能点详细说明

#### 2.2.1 多环境 BASE_URL 自适应
```javascript
// 关键代码路径: ui/config/api.config.js:5-7
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
```
- **设计意图**: 解决 Docker 容器（端口 3000）与本地开发（端口 8080）的 URL 不一致问题
- **SSR 兼容**: 通过 `typeof window` 检查确保服务端渲染安全

#### 2.2.2 WebSocket 协议智能选择
```javascript
// 关键代码路径: ui/config/api.config.js:115-126
const isSecure = window.location.protocol === 'https:';
const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
```
- **Issue #272 修复**: 解决非 localhost HTTP 部署时强制使用 wss:// 导致的连接失败
- **LAN/Docker 兼容**: 确保内网 HTTP 部署使用 ws://

#### 2.2.3 路径参数与查询参数处理
```javascript
// 关键代码路径: ui/config/api.config.js:94-112
export function buildApiUrl(endpoint, params = {}) {
  // 替换路径参数: {zone_id} → actual_value
  // 追加查询参数: ?key=value
}
```
- **RESTful 支持**: 处理 `/api/v1/pose/zones/{zone_id}/occupancy` 这类带路径参数的端点
- **URL 编码**: 自动使用 `URLSearchParams` 处理特殊字符

---

## 3. 具体技术实现

### 3.1 关键数据结构

```typescript
// API_CONFIG 对象结构（ui/config/api.config.js:9-91）
interface ApiConfig {
  BASE_URL: string;           // 动态派生的基础 URL
  API_VERSION: '/api/v1';     // API 版本前缀
  WS_PREFIX: 'ws://';         // 非安全 WebSocket 协议
  WSS_PREFIX: 'wss://';       // 安全 WebSocket 协议
  
  MOCK_SERVER: {
    ENABLED: boolean;         // 显式启用 mock
    AUTO_DETECT: boolean;     // 自动检测后端可用性
  };
  
  ENDPOINTS: {
    ROOT: '/';
    INFO: '/api/v1/info';
    STATUS: '/api/v1/status';
    METRICS: '/api/v1/metrics';
    
    HEALTH: {
      SYSTEM: '/health/health';
      READY: '/health/ready';
      LIVE: '/health/live';
      METRICS: '/health/metrics';
      VERSION: '/health/version';
    };
    
    POSE: {
      CURRENT: '/api/v1/pose/current';
      ANALYZE: '/api/v1/pose/analyze';           // 需认证
      ZONE_OCCUPANCY: '/api/v1/pose/zones/{zone_id}/occupancy';
      ZONES_SUMMARY: '/api/v1/pose/zones/summary';
      HISTORICAL: '/api/v1/pose/historical';     // 需认证
      ACTIVITIES: '/api/v1/pose/activities';
      CALIBRATE: '/api/v1/pose/calibrate';       // 需认证
      CALIBRATION_STATUS: '/api/v1/pose/calibration/status';
      STATS: '/api/v1/pose/stats';
    };
    
    STREAM: {
      STATUS: '/api/v1/stream/status';
      START: '/api/v1/stream/start';             // 需认证
      STOP: '/api/v1/stream/stop';               // 需认证
      CLIENTS: '/api/v1/stream/clients';         // 需认证
      DISCONNECT_CLIENT: '/api/v1/stream/clients/{client_id}';
      BROADCAST: '/api/v1/stream/broadcast';     // 需认证
      METRICS: '/api/v1/stream/metrics';
      WS_POSE: '/api/v1/stream/pose';            // WebSocket
      WS_EVENTS: '/api/v1/stream/events';        // WebSocket
    };
    
    DEV: {
      CONFIG: '/api/v1/dev/config';
      RESET: '/api/v1/dev/reset';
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
    RECONNECT_DELAY: 5000;           // 初始重连延迟 5s
    MAX_RECONNECT_ATTEMPTS: 5;       // 最大重连次数
    PING_INTERVAL: 30000;            // 心跳间隔 30s
    MESSAGE_TIMEOUT: 10000;          // 消息超时 10s
  };
}
```

### 3.2 关键流程

#### 3.2.1 API URL 构建流程
```
buildApiUrl(endpoint, params)
    │
    ├─→ 步骤1: 拼接 BASE_URL + endpoint
    │
    ├─→ 步骤2: 替换路径参数
    │   └─→ 扫描 {key} 模式，用 params[key] 替换
    │   └─→ 从 params 中删除已使用的路径参数
    │
    └─→ 步骤3: 追加查询参数
        └─→ 剩余 params 转换为 URLSearchParams
        └─→ 追加到 URL: ?key1=value1&key2=value2
```

#### 3.2.2 WebSocket URL 构建流程
```
buildWsUrl(endpoint, params)
    │
    ├─→ 步骤1: 协议选择
    │   └─→ window.location.protocol === 'https:' ? 'wss://' : 'ws://'
    │
    ├─→ 步骤2: 主机提取
    │   └─→ 使用 window.location.host（自动包含端口）
    │
    ├─→ 步骤3: 路径拼接
    │   └─→ protocol + host + endpoint
    │
    └─→ 步骤4: 查询参数追加
        └─→ 同 buildApiUrl
```

#### 3.2.3 后端检测与 Mock 切换流程
```
backendDetector.shouldUseMockServer()
    │
    ├─→ 检查1: MOCK_SERVER.ENABLED === true ?
    │   └─→ 是 → 返回 true（显式启用 mock）
    │
    ├─→ 检查2: MOCK_SERVER.AUTO_DETECT === false ?
    │   └─→ 是 → 返回 false（强制使用真实后端）
    │
    └─→ 检查3: 检测后端可用性
        ├─→ 发送 GET /health/live 请求（3秒超时）
        ├─→ 成功 → 返回 false（使用真实后端）
        └─→ 失败 → 返回 true（回退到 mock）
```

### 3.3 协议与接口

#### 3.3.1 导出的公共 API
```javascript
// ui/config/api.config.js
export const API_CONFIG = { /* ... */ };
export function buildApiUrl(endpoint, params) { /* ... */ }
export function buildWsUrl(endpoint, params) { /* ... */ }
```

#### 3.3.2 与后端 API 的对应关系

| 前端端点常量 | 后端路由（v1/src/api/middleware/auth.py） | 认证要求 |
|-------------|----------------------------------------|---------|
| `ENDPOINTS.POSE.CURRENT` | `/api/v1/pose/current` | 公开 |
| `ENDPOINTS.POSE.ANALYZE` | `/api/v1/pose/analyze` | 需 JWT |
| `ENDPOINTS.POSE.CALIBRATE` | `/api/v1/pose/calibrate` | 需 JWT |
| `ENDPOINTS.POSE.HISTORICAL` | `/api/v1/pose/historical` | 需 JWT |
| `ENDPOINTS.STREAM.START` | `/api/v1/stream/start` | 需 JWT |
| `ENDPOINTS.STREAM.STOP` | `/api/v1/stream/stop` | 需 JWT |
| `ENDPOINTS.STREAM.CLIENTS` | `/api/v1/stream/clients` | 需 JWT |
| `ENDPOINTS.STREAM.BROADCAST` | `/api/v1/stream/broadcast` | 需 JWT |

#### 3.3.3 限流配置对应
前端 `RATE_LIMITS` 与后端 `v1/src/api/middleware/rate_limit.py` 的对应：

| 端点 | 前端配置 | 后端限流（path_limits） |
|-----|---------|------------------------|
| `/api/v1/pose/current` | 60 req/min | 60 req/min |
| `/api/v1/pose/analyze` | 60 req/min | 10 req/min |
| `/api/v1/pose/calibrate` | 60 req/min | 1 req/5min |
| `/api/v1/stream/start` | 60 req/min | 5 req/min |
| `/api/v1/stream/stop` | 60 req/min | 5 req/min |

---

## 4. 关键代码路径与文件引用

### 4.1 配置定义文件
```
ui/config/api.config.js          # 核心配置文件（135 行）
```

### 4.2 直接调用方

| 文件路径 | 导入内容 | 使用场景 |
|---------|---------|---------|
| `ui/services/api.service.js:3` | `API_CONFIG, buildApiUrl` | HTTP 请求 URL 构建、请求头设置 |
| `ui/services/websocket.service.js:3` | `API_CONFIG, buildWsUrl` | WebSocket 连接 URL 构建 |
| `ui/services/health.service.js:3` | `API_CONFIG` | 健康检查端点调用 |
| `ui/services/pose.service.js:3` | `API_CONFIG` | 姿态检测 API 调用 |
| `ui/services/stream.service.js:3` | `API_CONFIG` | 流控制 API 调用 |
| `ui/utils/backend-detector.js:3` | `API_CONFIG` | 后端可用性检测（/health/live） |
| `ui/tests/test-runner.js:3` | `API_CONFIG, buildApiUrl, buildWsUrl` | 测试用例验证 |

### 4.3 移动端复用

| 文件路径 | 与 api.config.js 的关系 |
|---------|------------------------|
| `ui/mobile/src/constants/api.ts` | 独立定义相同端点，用于 React Native |
| `ui/mobile/src/constants/websocket.ts` | 独立定义 WS_PATH 和重连配置 |
| `ui/mobile/src/services/api.service.ts` | 使用 api.ts 中的常量，axios 封装 |

### 4.4 后端对应实现

| 文件路径 | 功能 |
|---------|------|
| `v1/src/api/middleware/auth.py:40-48` | 受保护路径定义，与 ENDPOINTS 对应 |
| `v1/src/api/middleware/rate_limit.py:51-57` | 路径特定限流配置 |
| `v1/src/config/settings.py` | `api_prefix: str = Field(default="/api/v1")` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
ui/config/api.config.js
    │
    ├─→ 被导入:
    │   ├─→ ui/services/api.service.js
    │   ├─→ ui/services/websocket.service.js
    │   ├─→ ui/services/health.service.js
    │   ├─→ ui/services/pose.service.js
    │   ├─→ ui/services/stream.service.js
    │   ├─→ ui/services/sensing.service.js
    │   ├─→ ui/services/training.service.js
    │   ├─→ ui/utils/backend-detector.js
    │   └─→ ui/tests/test-runner.js
    │
    └─→ 运行时依赖:
        ├─→ window.location (浏览器环境)
        ├─→ window.WebSocket (浏览器环境)
        └─→ URLSearchParams (浏览器内置)
```

### 5.2 外部交互

#### 5.2.1 与后端服务的交互
```
┌─────────────────┐         HTTP/WebSocket          ┌─────────────────┐
│   UI (Browser)  │  ◄────────────────────────────►  │  DensePose API  │
│                 │    端口: 3000 (Docker) 或 8000   │   (Python/v1)   │
│ api.config.js   │                                 │  auth.py        │
│ 定义的端点       │                                 │  rate_limit.py  │
└─────────────────┘                                 └─────────────────┘
         │
         │ WebSocket
         ▼
┌─────────────────┐
│  Sensing Server │  端口: 8765 (独立 WebSocket 服务)
│  (ws://host/ws/sensing)
└─────────────────┘
```

#### 5.2.2 与 Mock 服务器的交互
```
ui/config/api.config.js
    │
    ├─→ MOCK_SERVER.ENABLED = true
    │   └─→ 强制使用 ui/utils/mock-server.js
    │
    └─→ MOCK_SERVER.AUTO_DETECT = true
        └─→ backendDetector 检测失败时加载 mock-server.js
```

### 5.3 环境变量依赖

配置文件中**不直接读取**环境变量，但通过 `window.location` 实现环境自适应：

| 环境 | window.location.origin | 实际后端地址 |
|-----|----------------------|-------------|
| 本地开发 | `http://localhost:8080` | `http://localhost:8080` |
| Docker | `http://localhost:3000` | `http://localhost:3000` |
| HTTPS 生产 | `https://api.example.com` | `https://api.example.com` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| 无环境变量隔离 | 中 | 配置硬编码在 JS 中，敏感信息（如 API 密钥）不应存放于此 |
| 公开端点暴露 | 低 | `ENDPOINTS` 对象包含所有端点，攻击者可分析代码了解 API 结构 |
| WebSocket 无 Token 验证 | 中 | `buildWsUrl` 支持 token 参数，但非强制 |

#### 6.1.2 运行时风险
| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| SSR 不兼容 | 中 | 依赖 `window` 对象，服务端渲染会失败（有 typeof 检查但功能受限） |
| 协议检测缺陷 | 低 | `buildWsUrl` 仅检测 `https:`，不处理 `file:` 等协议 |
| 缓存穿透 | 低 | `backendDetector` 30 秒缓存，快速切换后端时可能延迟感知 |

#### 6.1.3 维护风险
| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| 前后端端点不一致 | 高 | 移动端（api.ts）与 web（api.config.js）分别维护，易遗漏同步 |
| 版本硬编码 | 低 | `API_VERSION` 硬编码为 `/api/v1`，升级时需全局替换 |
| Mock 配置分散 | 中 | `MOCK_SERVER` 配置与 `mock-server.js` 实现分离 |

### 6.2 边界条件

#### 6.2.1 已处理的边界
```javascript
// 1. 空参数处理（buildApiUrl:98-102）
Object.keys(params).forEach(key => {
  if (url.includes(`{${key}}`)) {
    url = url.replace(`{${key}}`, params[key]);
    delete params[key];  // 删除已使用的路径参数
  }
});

// 2. SSR 安全（_origin:5-7）
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';

// 3. 协议自动降级（buildWsUrl:119-122）
const isSecure = window.location.protocol === 'https:';
const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
```

#### 6.2.2 未处理的边界
- **空字符串参数**: `buildApiUrl('/path', { zone_id: '' })` 会产生 `/path/` 而非报错
- **特殊字符**: 路径参数未进行 URL 编码，含 `/` 的参数会破坏 URL 结构
- **超长 URL**: 未限制查询参数长度，可能超出浏览器限制

### 6.3 改进建议

#### 6.3.1 短期改进（低风险）

1. **统一移动端配置**
   ```javascript
   // 建议: 从 api.config.js 生成 api.ts
   // 避免 ui/config/api.config.js 与 ui/mobile/src/constants/api.ts 重复定义
   ```

2. **增强类型安全**
   ```typescript
   // 建议添加 JSDoc 类型注解
   /**
    * @param {string} endpoint - API endpoint path
    * @param {Record<string, string|number>} params - URL parameters
    * @returns {string} Complete URL
    */
   export function buildApiUrl(endpoint, params = {}) { ... }
   ```

3. **路径参数编码**
   ```javascript
   // 当前: url = url.replace(`{${key}}`, params[key]);
   // 建议: url = url.replace(`{${key}}`, encodeURIComponent(params[key]));
   ```

#### 6.3.2 中期改进（中风险）

1. **环境变量支持**
   ```javascript
   // 建议: 支持从 import.meta.env 或 process.env 读取配置
   const BASE_URL = import.meta.env.VITE_API_BASE_URL || window.location.origin;
   ```

2. **配置验证**
   ```javascript
   // 建议: 添加运行时配置验证
   function validateConfig(config) {
     if (!config.ENDPOINTS?.POSE?.CURRENT) {
       throw new Error('Missing required endpoint: POSE.CURRENT');
     }
   }
   ```

3. **限流策略同步**
   ```javascript
   // 建议: 从后端获取限流配置，而非硬编码
   // 或至少添加注释说明与 v1/src/api/middleware/rate_limit.py 的对应关系
   ```

#### 6.3.3 长期改进（高风险）

1. **配置即代码（Configuration as Code）**
   ```yaml
   # 建议: 使用 YAML/JSON 定义配置，代码生成器生成各端常量
   api:
     version: "/api/v1"
     endpoints:
       pose:
         current: { path: "/pose/current", auth: false }
         analyze: { path: "/pose/analyze", auth: true }
   ```

2. **OpenAPI 集成**
   ```javascript
   // 建议: 从后端 OpenAPI/Swagger 文档自动生成端点定义
   // 消除前后端 API 契约的手动同步
   ```

3. **动态配置热更新**
   ```javascript
   // 建议: 支持运行时从 /api/v1/dev/config 获取最新配置
   // 无需重新部署前端即可调整限流、重连策略
   ```

### 6.4 测试覆盖建议

当前测试（`ui/tests/test-runner.js:208-233`）已覆盖：
- ✅ API_CONFIG 结构验证
- ✅ buildApiUrl 基础功能
- ✅ buildApiUrl 路径参数替换
- ✅ buildWsUrl WebSocket URL 构建

建议补充：
- ⬜ 空参数边界测试
- ⬜ 特殊字符编码测试
- ⬜ SSR 环境模拟测试
- ⬜ 协议检测（http/https/file）测试
- ⬜ 与后端实际端点的契约测试

---

## 7. 附录：代码引用索引

### 7.1 关键行号速查

| 功能 | 文件 | 行号 |
|-----|------|-----|
| BASE_URL 动态派生 | `ui/config/api.config.js` | 5-7 |
| API_CONFIG 定义 | `ui/config/api.config.js` | 9-91 |
| ENDPOINTS 定义 | `ui/config/api.config.js` | 22-70 |
| buildApiUrl 实现 | `ui/config/api.config.js` | 94-112 |
| buildWsUrl 实现 | `ui/config/api.config.js` | 115-135 |
| 后端检测使用 | `ui/utils/backend-detector.js` | 29 |
| API 服务封装 | `ui/services/api.service.js` | 3, 75-78 |
| WebSocket 服务封装 | `ui/services/websocket.service.js` | 3, 51 |
| 测试用例 | `ui/tests/test-runner.js` | 3, 208-233 |

### 7.2 后端对应实现索引

| 功能 | 文件 | 行号 |
|-----|------|-----|
| 受保护路径 | `v1/src/api/middleware/auth.py` | 40-48, 127-133 |
| 限流配置 | `v1/src/api/middleware/rate_limit.py` | 51-57 |
| API 前缀 | `v1/src/config/settings.py` | api_prefix 字段 |

---

*文档生成时间: 2026-04-05*  
*研究范围: ui/config 目录及其所有调用方、被调用方、测试、配置*  
*排除范围: README、docs、Docs 等文档文件*
