# ui/config 目录深度研究文档

**研究范围**: `ui/config/` 及其上下游依赖  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 目录定位

`ui/config/` 是 WiFi-DensePose 项目前端 UI 层的**核心配置中枢**，负责管理所有与后端 API 通信相关的配置。该目录虽然只包含单个文件 `api.config.js`，但它是整个 UI 层服务架构的**基石配置源**。

### 1.2 核心职责

| 职责领域 | 具体说明 |
|---------|---------|
| **API 端点管理** | 集中定义所有 REST API 和 WebSocket 端点路径 |
| **环境自适应** | 根据页面 origin 自动检测后端地址（支持 Docker、本地开发、生产环境） |
| **协议协商** | 智能切换 HTTP/HTTPS 和 WS/WSS 协议 |
| **Mock 服务控制** | 提供测试模式下的 Mock 服务器配置 |
| **URL 构建工具** | 提供 `buildApiUrl()` 和 `buildWsUrl()` 辅助函数 |

### 1.3 使用场景

1. **开发环境**: 开发者运行 `localhost:8080` 或 `localhost:3000` 时自动适配
2. **Docker 部署**: 容器化部署时通过 `window.location.origin` 自动检测服务端点
3. **LAN 部署**: 局域网 HTTP 部署时正确处理非安全上下文（修复了 issue #272）
4. **测试模式**: 启用 Mock 服务器进行离线开发和单元测试

---

## 2. 功能点目的

### 2.1 API_CONFIG 配置对象

```javascript
export const API_CONFIG = {
  BASE_URL: _origin,                    // 动态检测的基础 URL
  API_VERSION: '/api/v1',               // API 版本前缀
  WS_PREFIX: 'ws://',                   // WebSocket 非安全协议
  WSS_PREFIX: 'wss://',                 // WebSocket 安全协议
  
  MOCK_SERVER: {
    ENABLED: false,                     // Mock 服务器开关
    AUTO_DETECT: false,                 // 自动检测后端可用性
  },
  
  ENDPOINTS: { /* 分类端点定义 */ },
  DEFAULT_HEADERS: { /* 默认请求头 */ },
  RATE_LIMITS: { /* 限流配置 */ },
  WS_CONFIG: { /* WebSocket 重连配置 */ }
};
```

### 2.2 端点分类体系

| 分类 | 端点数量 | 用途 |
|-----|---------|-----|
| **Root & Info** | 4 | 系统根路径、信息、状态、指标 |
| **Health** | 5 | 健康检查（system/ready/live/metrics/version）|
| **Pose** | 9 | 姿态估计核心 API（当前姿态、分析、区域占用、历史数据等）|
| **Stream** | 8 | 流控制（状态、启动/停止、客户端管理、WebSocket 端点）|
| **Dev** | 2 | 开发模式专用（配置查看、重置）|

### 2.3 URL 构建函数

#### `buildApiUrl(endpoint, params)`
- 支持路径参数替换：`{zone_id}` → 实际值
- 自动追加查询参数
- 返回完整 HTTP/HTTPS URL

#### `buildWsUrl(endpoint, params)`
- **关键修复**: 根据页面协议智能选择 WS/WSS（修复 issue #272）
- 从页面 origin 派生 host，支持任意端口
- 处理 HTTPS → WSS、HTTP → WS 的协议升级

---

## 3. 具体技术实现

### 3.1 环境自适应机制

```javascript
// 代码片段：ui/config/api.config.js (lines 5-7)
const _origin = (typeof window !== 'undefined' && window.location && window.location.origin)
  ? window.location.origin
  : 'http://localhost:3000';
```

**技术要点**:
- 使用 `typeof window` 检查确保 SSR/Node 环境兼容性
- 降级到 `localhost:3000` 作为默认开发地址
- 支持浏览器、Jest 测试、Metro bundler 等多种运行时

### 3.2 协议协商逻辑

```javascript
// 代码片段：ui/config/api.config.js (lines 119-126)
const isSecure = window.location.protocol === 'https:';
const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
const host = window.location.host;
let url = `${protocol}${host}${endpoint}`;
```

**设计决策**:
- 严格匹配页面协议，避免混合内容警告
- 修复了早期版本强制使用 WSS 导致 LAN HTTP 部署失败的问题

### 3.3 WebSocket 配置参数

```javascript
WS_CONFIG: {
  RECONNECT_DELAY: 5000,           // 基础重连延迟 5s
  MAX_RECONNECT_ATTEMPTS: 5,       // 最大重连次数
  PING_INTERVAL: 30000,            // 心跳间隔 30s
  MESSAGE_TIMEOUT: 10000           // 消息超时 10s
}
```

### 3.4 限流配置

```javascript
RATE_LIMITS: {
  REQUESTS_PER_MINUTE: 60,         // 每分钟 60 请求
  BURST_LIMIT: 10                  // 突发限制 10 请求
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖方（调用 api.config.js 的模块）

| 文件路径 | 导入内容 | 用途 |
|---------|---------|-----|
| `ui/services/api.service.js` | `API_CONFIG`, `buildApiUrl` | HTTP API 请求封装 |
| `ui/services/websocket.service.js` | `API_CONFIG`, `buildWsUrl` | WebSocket 连接管理 |
| `ui/services/health.service.js` | `API_CONFIG` | 健康检查端点调用 |
| `ui/services/stream.service.js` | `API_CONFIG` | 流控制 API 调用 |
| `ui/services/pose.service.js` | `API_CONFIG` | 姿态估计 API 调用 |
| `ui/services/training.service.js` | `buildWsUrl` | 训练进度 WebSocket |
| `ui/utils/backend-detector.js` | `API_CONFIG` | 后端可用性检测 |
| `ui/tests/test-runner.js` | `API_CONFIG`, `buildApiUrl`, `buildWsUrl` | 单元测试验证 |

### 4.2 移动端（React Native）对应实现

| 文件路径 | 说明 |
|---------|-----|
| `ui/mobile/src/constants/api.ts` | TypeScript 端点常量定义 |
| `ui/mobile/src/services/api.service.ts` | Axios 封装的 API 服务 |
| `ui/mobile/src/services/ws.service.ts` | React Native WebSocket 服务 |
| `ui/mobile/src/constants/websocket.ts` | WebSocket 配置常量 |

**注意**: 移动端没有直接依赖 `ui/config/api.config.js`，而是使用 TypeScript 重写的独立实现。

### 4.3 核心调用链

```
ui/config/api.config.js
    ├──► ui/services/api.service.js
    │       ├──► ui/app.js (应用初始化)
    │       ├──► ui/services/health.service.js
    │       ├──► ui/services/pose.service.js
    │       └──► ui/services/stream.service.js
    │
    ├──► ui/services/websocket.service.js
    │       ├──► ui/services/pose.service.js
    │       └──► ui/app.js
    │
    ├──► ui/utils/backend-detector.js
    │       └──► ui/app.js
    │
    └──► ui/services/training.service.js
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
ui/config/api.config.js
    └── [无内部依赖，纯配置模块]

依赖本模块的上游：
    ├── ui/services/api.service.js
    ├── ui/services/websocket.service.js
    ├── ui/services/health.service.js
    ├── ui/services/stream.service.js
    ├── ui/services/pose.service.js
    ├── ui/services/training.service.js
    ├── ui/utils/backend-detector.js
    └── ui/tests/test-runner.js
```

### 5.2 外部运行时依赖

| 运行时 | 依赖说明 |
|-------|---------|
| **浏览器** | `window`, `window.location`, `WebSocket` |
| **Node.js** | 无（纯配置对象，但 `buildWsUrl` 需要 `window`）|
| **Jest** | 需要 mock `window` 对象 |

### 5.3 与后端 API 的契约

配置中定义的所有端点都对应后端 Rust/Python 服务的实际路由：

```
/api/v1/info              → 系统信息
/api/v1/status            → 系统状态
/health/live              → 存活探针（K8s/Docker 使用）
/health/ready             → 就绪探针
/api/v1/pose/current      → 当前姿态
/api/v1/stream/pose       → WebSocket 姿态流
/ws/sensing               → CSI 感知数据流
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 严重程度 | 说明 |
|-------|---------|-----|
| **全局 window 依赖** | 中 | `buildWsUrl` 和 `_origin` 依赖浏览器 `window` 对象，在 SSR/Node 环境会降级到默认值 |
| **硬编码默认端口** | 低 | 降级地址使用 `localhost:3000`，如果后端实际运行在其他端口会连接失败 |
| **Mock 配置静态** | 低 | `MOCK_SERVER.ENABLED` 是静态布尔值，无法通过环境变量动态切换 |
| **协议检测局限** | 低 | `window.location.protocol` 在 file:// 协议下可能行为异常 |

### 6.2 边界条件

1. **空参数处理**: `buildApiUrl('/path', {})` 能正确处理空参数对象
2. **路径参数替换**: 仅替换 `{}` 包裹的占位符，多余的参数转为 query string
3. **重复调用**: 同一端点多次调用 `buildApiUrl` 会产生新的 URL 对象，无缓存机制
4. **特殊字符**: 依赖 `URLSearchParams` 处理编码，不支持自定义编码规则

### 6.3 改进建议

#### 6.3.1 高优先级

1. **环境变量支持**
   ```javascript
   // 建议添加
   const MOCK_ENABLED = process.env.REACT_APP_MOCK_ENABLED === 'true' || API_CONFIG.MOCK_SERVER.ENABLED;
   ```

2. **运行时配置注入**
   ```javascript
   // 建议添加配置注入接口
   export function setBaseUrl(url) { API_CONFIG.BASE_URL = url; }
   ```

#### 6.3.2 中优先级

3. **TypeScript 迁移**
   - 当前纯 JS 实现，建议添加 `.d.ts` 类型定义文件
   - 与移动端 `ui/mobile/src/constants/api.ts` 保持同步

4. **端点校验**
   ```javascript
   // 建议添加端点存在性检查
   export function validateEndpoint(name) {
     return name in API_CONFIG.ENDPOINTS;
   }
   ```

#### 6.3.3 低优先级

5. **缓存机制**
   - 对 `buildApiUrl` 的结果进行 LRU 缓存，减少字符串拼接开销

6. **配置合并**
   - 支持从 `/api/v1/dev/config` 动态拉取配置并合并

### 6.4 测试覆盖建议

当前测试位于 `ui/tests/test-runner.js`，建议补充：

| 测试场景 | 预期行为 |
|---------|---------|
| `window` 不存在时 | `_origin` 降级到 `http://localhost:3000` |
| file:// 协议 | `buildWsUrl` 应使用 ws:// 而非 wss:// |
| 路径参数缺失 | 保留占位符原样，不抛出错误 |
| 特殊字符参数 | 正确编码 Unicode 和保留字符 |

---

## 7. 附录：关键代码引用

### 7.1 文件哈希与位置

| 文件 | 行数 | 关键导出 |
|-----|-----|---------|
| `ui/config/api.config.js` | 135 | `API_CONFIG`, `buildApiUrl`, `buildWsUrl` |

### 7.2 相关 Issue 引用

- **Issue #272**: 修复 LAN/Docker HTTP 部署时强制使用 WSS 的问题
  - 修复代码: `buildWsUrl` 函数 (lines 115-135)
  - 修复策略: 根据 `window.location.protocol` 智能选择 WS/WSS

### 7.3 移动端差异对照

| 特性 | Web (ui/config/) | Mobile (ui/mobile/src/) |
|-----|-----------------|------------------------|
| HTTP 客户端 | fetch | axios |
| 配置格式 | JS 对象 | TypeScript 常量 |
| WebSocket 服务 | 自定义类 | `ws.service.ts` |
| 模拟数据 | sensing.service.js | `simulation.service.ts` |
| 状态管理 | 无 | Zustand (settingsStore) |

---

*文档结束*
