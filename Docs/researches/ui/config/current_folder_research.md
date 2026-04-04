# ui/config 目录深度研究文档

**研究范围**: `ui/config/*`  
**核心文件**: `api.config.js`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位

`ui/config/api.config.js` 是 WiFi-DensePose UI 的**核心 API 配置中心**，负责：

1. **后端服务发现**: 自动检测并适配不同部署环境（Docker :3000、本地开发 :8080、生产环境）
2. **API 端点管理**: 集中定义所有 REST API 和 WebSocket 端点路径
3. **协议适配**: 处理 HTTP/HTTPS 与 WebSocket 协议转换（ws:// 与 wss://）
4. **构建工具函数**: 提供 URL 构建辅助函数，支持路径参数和查询参数

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| Docker 部署 | 自动从 `window.location.origin` 检测后端地址 |
| 本地开发 | 支持 localhost:3000/8080 等多端口环境 |
| LAN 内网部署 | 修复 issue #272，支持 HTTP 内网环境下的 WebSocket |
| Mock 测试 | 与 `backend-detector.js` 配合，自动降级到 mock 服务器 |
| 多版本 API | 统一 API_VERSION 前缀管理 |

---

## 2. 功能点目的

### 2.1 核心配置对象 `API_CONFIG`

```javascript
API_CONFIG = {
  BASE_URL: string,           // 自动检测的后端基础 URL
  API_VERSION: '/api/v1',     // API 版本前缀
  WS_PREFIX: 'ws://',         // 非安全 WebSocket 协议
  WSS_PREFIX: 'wss://',       // 安全 WebSocket 协议
  MOCK_SERVER: {              // Mock 服务器配置
    ENABLED: boolean,         // 是否强制启用 mock
    AUTO_DETECT: boolean      // 是否自动检测后端可用性
  },
  ENDPOINTS: { ... },         // 所有 API 端点定义
  DEFAULT_HEADERS: { ... },   // 默认请求头
  RATE_LIMITS: { ... },       // 速率限制配置
  WS_CONFIG: { ... }          // WebSocket 重连/心跳配置
}
```

### 2.2 端点分类定义

| 分类 | 端点 | 用途 |
|------|------|------|
| **Root & Info** | `/`, `/api/v1/info`, `/api/v1/status`, `/api/v1/metrics` | 服务元信息 |
| **Health** | `/health/health`, `/health/ready`, `/health/live`, `/health/version` | 健康检查（K8s 风格） |
| **Pose** | `/api/v1/pose/current`, `/api/v1/pose/analyze`, `/api/v1/pose/zones/{zone_id}/occupancy`, `/api/v1/pose/calibrate` | 姿态检测核心 API |
| **Stream** | `/api/v1/stream/status`, `/api/v1/stream/start`, `/api/v1/stream/pose` (WS), `/api/v1/stream/events` (WS) | 实时流管理 |
| **Dev** | `/api/v1/dev/config`, `/api/v1/dev/reset` | 开发调试端点 |

### 2.3 辅助函数

| 函数 | 签名 | 功能 |
|------|------|------|
| `buildApiUrl` | `(endpoint, params) => string` | 构建 REST API URL，支持路径参数替换 `{key}` 和查询参数 |
| `buildWsUrl` | `(endpoint, params) => string` | 构建 WebSocket URL，自动匹配页面协议（https→wss） |

---

## 3. 具体技术实现

### 3.1 环境自适应机制

```javascript
// 自动检测后端 URL（行 5-7）
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
```

**设计意图**:
- SSR 安全: 检查 `typeof window` 避免服务端渲染报错
- 零配置: 无需手动修改配置即可在不同端口运行
- 回退机制: 无 window 对象时默认 localhost:3000

### 3.2 WebSocket 协议匹配（issue #272 修复）

```javascript
// 行 115-126: 修复 LAN/Docker HTTP 部署下的 WebSocket 问题
const isSecure = window.location.protocol === 'https:';
const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
const host = window.location.host;
let url = `${protocol}${host}${endpoint}`;
```

**历史问题**: 
- 旧代码在非 localhost HTTP 环境下强制使用 wss://，导致 LAN 内网部署失败
- 修复后: 根据页面协议自动选择 ws:// 或 wss://

### 3.3 URL 构建算法

**路径参数替换**（行 94-112）:
```javascript
export function buildApiUrl(endpoint, params = {}) {
  let url = `${API_CONFIG.BASE_URL}${endpoint}`;
  
  // 1. 替换路径参数: /zones/{zone_id}/occupancy → /zones/zone1/occupancy
  Object.keys(params).forEach(key => {
    if (url.includes(`{${key}}`)) {
      url = url.replace(`{${key}}`, params[key]);
      delete params[key];  // 已使用的参数不再作为查询参数
    }
  });
  
  // 2. 添加剩余参数为查询字符串
  const queryParams = new URLSearchParams(params);
  if (queryParams.toString()) {
    url += `?${queryParams.toString()}`;
  }
  
  return url;
}
```

### 3.4 Mock 服务器集成

配置与 `backend-detector.js` 协同工作:

```javascript
// api.config.js (行 15-19)
MOCK_SERVER: {
  ENABLED: false,      // 手动开关
  AUTO_DETECT: false,  // 自动检测（当前禁用，感知标签使用独立 WebSocket）
}

// backend-detector.js 使用 BASE_URL 检测后端
const response = await fetch(`${API_CONFIG.BASE_URL}/health/live`, {...});
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图

```
ui/config/api.config.js
    │
    ├── 被导入于 (Import Consumers):
    │   ├── services/api.service.js          ← buildApiUrl, API_CONFIG
    │   ├── services/websocket.service.js    ← buildWsUrl, API_CONFIG
    │   ├── services/pose.service.js         ← API_CONFIG
    │   ├── services/stream.service.js       ← API_CONFIG
    │   ├── services/health.service.js       ← API_CONFIG
    │   ├── services/training.service.js     ← buildWsUrl
    │   ├── utils/backend-detector.js        ← API_CONFIG
    │   ├── tests/test-runner.js             ← API_CONFIG, buildApiUrl, buildWsUrl
    │   └── tests/integration-test.html      ← API_CONFIG (内联脚本)
    │
    └── 运行时依赖 (Runtime Dependencies):
        └── window.location.*                ← 浏览器环境
```

### 4.2 核心调用链

**REST API 请求流程**:
```
调用方 (DashboardTab/LiveDemoTab)
    ↓
apiService.get(endpoint, params)
    ↓
buildApiUrl(endpoint, params)  [api.config.js:94]
    ↓
backendDetector.getBaseUrl()   [api.service.js:76]
    ↓
fetch(finalUrl, options)
```

**WebSocket 连接流程**:
```
调用方 (poseService.startPoseStream)
    ↓
wsService.connect(endpoint, params, handlers)
    ↓
buildWsUrl(endpoint, params)   [api.config.js:115]
    ↓
new WebSocket(url)
```

### 4.3 关键文件位置

| 文件 | 行号范围 | 与 api.config.js 的关系 |
|------|----------|------------------------|
| `ui/services/api.service.js` | 3, 31-32, 75-77 | 导入配置和构建函数，处理请求拦截 |
| `ui/services/websocket.service.js` | 3, 44-52 | 使用 buildWsUrl 创建 WebSocket URL |
| `ui/services/pose.service.js` | 3, 64, 74, 80, 105, 156 | 使用 POSE 和 STREAM 端点 |
| `ui/utils/backend-detector.js` | 3, 29 | 使用 BASE_URL 检测后端可用性 |
| `ui/app.js` | 58, 389 | 初始化时检测 mock 模式 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 名称 | 说明 |
|----------|------|------|
| 浏览器 API | `window.location.origin` | 自动检测部署 URL |
| 浏览器 API | `window.location.protocol` | WebSocket 协议选择 |
| 浏览器 API | `window.location.host` | WebSocket 主机地址 |
| 浏览器 API | `URLSearchParams` | 查询参数编码 |

### 5.2 被依赖方

| 模块 | 使用方式 | 耦合程度 |
|------|----------|----------|
| `api.service.js` | 导入 `API_CONFIG` 和 `buildApiUrl` | 高耦合 |
| `websocket.service.js` | 导入 `API_CONFIG` 和 `buildWsUrl` | 高耦合 |
| `backend-detector.js` | 导入 `API_CONFIG.BASE_URL` | 中耦合 |
| `test-runner.js` | 导入全部导出进行测试 | 测试依赖 |

### 5.3 配置与运行时交互

```javascript
// 配置层级（从 api.config.js 向外传播）
API_CONFIG
  ├── BASE_URL ───────────────→ backend-detector.js (健康检查)
  ├── ENDPOINTS.* ────────────→ *Service.js (业务服务)
  ├── WS_CONFIG ──────────────→ websocket.service.js (重连策略)
  └── DEFAULT_HEADERS ────────→ api.service.js (请求头)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **硬编码端口依赖** | 中 | 配置假设后端与前端同端口，独立部署时需手动修改 |
| **MOCK_SERVER.AUTO_DETECT 禁用** | 低 | 行 18 注释说明感知标签使用独立 WebSocket，配置项实际未使用 |
| **缺乏配置验证** | 低 | 无运行时配置合法性检查，错误配置可能导致静默失败 |
| **全局 window 依赖** | 中 | SSR 或 Node 环境会触发回退逻辑，可能不符合预期 |

### 6.2 边界情况

1. **协议不匹配边界**:
   - 页面通过 HTTPS 加载但后端仅支持 HTTP → WebSocket 连接失败（浏览器安全策略）
   - 已部分缓解: `buildWsUrl` 正确选择 wss://，但后端需支持 TLS

2. **路径参数边界**:
   - `buildApiUrl('/zones/{id}', {id: 'a/b'})` → URL 包含未编码斜杠
   - 当前实现未对路径参数进行 URI 编码

3. **空参数边界**:
   - `buildApiUrl('/api', {foo: undefined})` → 空查询参数被过滤
   - 符合预期，但 `null` 会被转为字符串 "null"

### 6.3 改进建议

#### 建议 1: 添加配置验证层
```javascript
// 建议添加运行时验证
export function validateConfig() {
  const required = ['BASE_URL', 'API_VERSION', 'ENDPOINTS'];
  for (const key of required) {
    if (!API_CONFIG[key]) throw new Error(`Missing config: ${key}`);
  }
  // 验证 URL 格式
  try { new URL(API_CONFIG.BASE_URL); } catch { 
    throw new Error(`Invalid BASE_URL: ${API_CONFIG.BASE_URL}`);
  }
}
```

#### 建议 2: 路径参数自动编码
```javascript
// 当前代码（行 100）
url = url.replace(`{${key}}`, params[key]);

// 建议修改
url = url.replace(`{${key}}`, encodeURIComponent(params[key]));
```

#### 建议 3: 环境配置分离
```javascript
// 建议结构
config/
  ├── api.config.js          # 基础配置（不变）
  ├── api.config.local.js    # 本地开发覆盖
  ├── api.config.docker.js   # Docker 环境覆盖
  └── index.js               # 根据 env 加载对应配置
```

#### 建议 4: TypeScript 类型定义
```typescript
// 建议添加类型声明
export interface ApiConfig {
  BASE_URL: string;
  API_VERSION: `/api/v${number}`;
  ENDPOINTS: {
    POSE: {
      CURRENT: '/api/v1/pose/current';
      // ... 其他端点
    };
  };
  // ...
}
```

#### 建议 5: 端点路径集中校验
当前端点路径分散在行 24-69，建议：
```javascript
// 使用常量定义避免拼写错误
const ENDPOINT_PATHS = Object.freeze({
  POSE: Object.freeze({
    CURRENT: '/api/v1/pose/current',
    ANALYZE: '/api/v1/pose/analyze',
    // ...
  })
});
```

### 6.4 测试覆盖

`test-runner.js` 已覆盖：
- ✅ `API_CONFIG` 结构完整性
- ✅ `buildApiUrl` 查询参数构建
- ✅ `buildApiUrl` 路径参数替换
- ✅ `buildWsUrl` WebSocket 协议

**缺失测试**:
- ❌ 协议自动选择逻辑（http→ws, https→wss）
- ❌ 特殊字符编码边界
- ❌ SSR 环境回退行为

---

## 附录: 代码统计

| 指标 | 数值 |
|------|------|
| 文件大小 | 3,786 bytes |
| 代码行数 | 135 行 |
| 导出项 | 3 个 (`API_CONFIG`, `buildApiUrl`, `buildWsUrl`) |
| 依赖导入 | 0 个（纯配置模块） |
| 被导入次数 | 9 个文件 |

---

*文档生成时间: 2026-04-05*  
*基于 commit: 当前工作目录*
