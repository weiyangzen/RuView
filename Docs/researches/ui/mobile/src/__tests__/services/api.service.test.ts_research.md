# api.service.test.ts 深度研究文档

## 文件基本信息
- **文件路径**: `ui/mobile/src/__tests__/services/api.service.test.ts`
- **文件大小**: 6,002 bytes
- **测试目标**: `ui/mobile/src/services/api.service.ts`
- **测试框架**: Jest

---

## 场景与职责

### 测试场景
本测试文件针对移动端应用的 **HTTP API 通信服务** 进行单元测试。该服务是应用与后端服务器进行 RESTful 通信的核心基础设施，负责姿态估计系统（DensePose）的数据获取和状态管理。

### 核心职责
1. **HTTP 客户端封装**: 基于 Axios 的 REST API 客户端
2. **基础 URL 管理**: 支持动态设置服务器地址（适用于设备发现场景）
3. **错误处理与规范化**: 统一处理 Axios 错误、网络错误和未知错误
4. **自动重试机制**: 实现指数退避式的请求重试策略
5. **类型安全**: 提供 TypeScript 泛型支持，确保 API 响应类型安全

---

## 功能点目的

### 1. setBaseUrl - 动态基础 URL 配置
**目的**: 允许在运行时动态切换服务器地址，支持多设备发现和局域网内服务器切换。

**测试覆盖**:
- 正常 URL 存储和拼接
- null 值回退到空字符串
- 空 baseUrl 时直接使用路径

### 2. buildUrl - URL 构建逻辑
**目的**: 智能处理 baseUrl 和 path 的拼接，支持多种 URL 格式。

**测试覆盖**:
- 标准路径拼接: `baseUrl + path`
- 去除 baseUrl 尾部斜杠
- 空 baseUrl 时直接使用 path
- 完整 URL 路径（以 http/https 开头）优先

### 3. HTTP 方法封装 (get/post)
**目的**: 提供简洁的 HTTP 请求接口，隐藏底层 Axios 配置细节。

**测试覆盖**:
- GET 请求正确设置 method
- POST 请求正确传递 body 数据
- 响应数据提取（直接返回 response.data）

### 4. 错误规范化 (normalizeError)
**目的**: 将不同类型的错误统一为 `ApiError` 格式，便于 UI 层统一处理。

**测试覆盖**:
- Axios 错误（带 response.data.message）
- 普通 Error 对象
- 非标准错误（字符串、数字等）

### 5. 重试逻辑 (requestWithRetry)
**目的**: 提高网络不稳定场景下的请求成功率。

**测试覆盖**:
- 失败时最多重试 2 次（共 3 次调用）
- 第二次成功时停止重试

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                        ApiService 架构                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   setBaseUrl │───▶│   buildUrl   │───▶│    request   │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│                                                   │             │
│                           ┌───────────────────────┘             │
│                           ▼                                     │
│                  ┌─────────────────┐                            │
│                  │ requestWithRetry│◄── 最大重试 2 次           │
│                  └────────┬────────┘                            │
│                           │                                     │
│              ┌────────────┴────────────┐                       │
│              ▼                         ▼                       │
│    ┌─────────────────┐      ┌─────────────────┐                │
│    │     成功        │      │     失败        │                │
│    │  返回 response  │      │  normalizeError │                │
│    │     .data       │      │  抛出规范错误    │                │
│    └─────────────────┘      └─────────────────┘                │
└─────────────────────────────────────────────────────────────────┘
```

### 数据结构

#### ApiError 接口
```typescript
interface ApiError {
  message: string;      // 错误描述
  status?: number;      // HTTP 状态码
  code?: string;        // Axios 错误代码
  details?: unknown;    // 原始响应数据
}
```

#### Axios 实例配置
```typescript
{
  timeout: 5000,        // 5秒超时
  headers: {
    Accept: 'application/json',
    'Content-Type': 'application/json',
  }
}
```

### 重试策略
- **最大重试次数**: 2 次（初始请求 + 2 次重试 = 3 次总尝试）
- **重试条件**: 所有错误类型都触发重试
- **退避策略**: 无延迟（立即重试）

---

## 关键代码路径与文件引用

### 被测文件
```
ui/mobile/src/services/api.service.ts
```

### 依赖文件
| 路径 | 用途 |
|------|------|
| `ui/mobile/src/constants/api.ts` | API 路径常量定义 |
| `ui/mobile/src/types/api.ts` | TypeScript 类型定义 |
| `axios` | HTTP 客户端库 |

### API 端点常量
```typescript
API_POSE_STATUS_PATH = '/api/v1/pose/status'    // 获取系统状态
API_POSE_ZONES_PATH  = '/api/v1/pose/zones'     // 获取监控区域配置
API_POSE_FRAMES_PATH = '/api/v1/pose/frames'    // 获取历史帧数据
```

### 测试中的 Mock 策略
```typescript
// Axios 完全模拟
jest.mock('axios', () => {
  const mockAxiosInstance = { request: jest.fn() };
  return {
    create: jest.fn(() => mockAxiosInstance),
    isAxiosError: jest.fn(),
    __mockInstance: mockAxiosInstance,
  };
});
```

---

## 依赖与外部交互

### 运行时依赖
| 依赖 | 版本 | 用途 |
|------|------|------|
| axios | ^1.x | HTTP 请求库 |
| react-native | * | 移动端运行时（间接） |

### 调用方
- **姿态状态监控组件**: 调用 `getStatus()` 获取系统健康状态
- **区域配置组件**: 调用 `getZones()` 获取监控区域
- **历史数据组件**: 调用 `getFrames(limit)` 获取历史帧

### 被调用方（后端服务）
- **Rust/Python 感知服务器**: 提供 REST API 端点
- **端点**: `/api/v1/pose/*`, `/health`

---

## 风险、边界与改进建议

### 已知风险

#### 1. 重试策略过于激进
**风险**: 无延迟重试可能导致服务器雪崩效应
```typescript
// 当前实现：立即重试
if (retriesLeft > 0) {
  return this.requestWithRetry<T>(config, retriesLeft - 1);
}
```
**建议**: 添加指数退避延迟

#### 2. 错误信息可能泄露敏感信息
**风险**: `details` 字段包含完整响应数据，可能包含敏感信息
**建议**: 生产环境应过滤敏感字段

#### 3. 无请求取消机制
**风险**: 组件卸载后请求继续，可能导致内存泄漏或状态更新错误
**建议**: 集成 AbortController 支持请求取消

### 边界情况

| 场景 | 当前行为 | 测试覆盖 |
|------|----------|----------|
| baseUrl 为 null | 回退到空字符串 | ✅ 已覆盖 |
| path 以 http 开头 | 直接使用 path | ✅ 已覆盖 |
| 网络超时 | 触发重试，最终抛出错误 | ✅ 已覆盖 |
| 404 错误 | 触发重试（不合理） | ⚠️ 需改进 |
| 500 错误 | 触发重试 | ⚠️ 需评估 |

### 改进建议

#### 1. 智能重试策略
```typescript
// 仅对特定错误码重试
const RETRYABLE_STATUS_CODES = [408, 429, 500, 502, 503, 504];
const shouldRetry = (error: AxiosError) => {
  if (!error.response) return true; // 网络错误
  return RETRYABLE_STATUS_CODES.includes(error.response.status);
};
```

#### 2. 添加请求拦截器
```typescript
constructor() {
  this.client.interceptors.request.use(
    (config) => {
      // 添加认证头、请求日志等
      return config;
    }
  );
}
```

#### 3. 支持请求取消
```typescript
get<T>(path: string, signal?: AbortSignal): Promise<T> {
  return this.requestWithRetry<T>(
    { method: 'GET', url: path, signal },
    2
  );
}
```

#### 4. 添加请求/响应日志
开发环境添加详细日志，便于调试网络问题。

### 测试改进建议
1. **添加并发请求测试**: 验证重试机制在多请求场景下的行为
2. **添加超时测试**: 验证 timeout 配置生效
3. **添加拦截器测试**: 验证请求/响应拦截器链
4. **添加取消测试**: 验证 AbortSignal 支持

---

## 总结

`api.service.test.ts` 提供了对核心 HTTP 服务的全面测试覆盖，验证了 URL 构建、错误处理和重试机制。该服务设计简洁，但重试策略和错误处理仍有优化空间。建议在生产环境中添加更智能的重试逻辑和请求取消支持。
