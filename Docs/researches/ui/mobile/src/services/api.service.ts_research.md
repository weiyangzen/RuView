# api.service.ts 深度研究文档

## 场景与职责

`api.service.ts` 是 WiFi DensePose 移动端应用的 HTTP API 服务层，负责与后端服务器进行 RESTful 通信。该服务封装了所有 HTTP 请求逻辑，提供统一的错误处理、重试机制和 URL 构建功能。

**核心职责：**
- 提供与后端服务器的 HTTP 通信能力
- 管理基础 URL 配置和动态切换
- 实现请求重试机制（最多2次重试）
- 统一错误格式化和规范化
- 封装业务特定的 API 端点（状态查询、区域配置、历史帧数据）

## 功能点目的

### 1. HTTP 客户端封装
- 使用 axios 创建配置化的 HTTP 客户端实例
- 默认超时时间：5000ms
- 默认请求头：Accept 和 Content-Type 均为 application/json

### 2. 动态 URL 构建
- 支持基础 URL 动态设置（`setBaseUrl`）
- 自动处理 URL 尾部斜杠规范化
- 支持绝对 URL 路径（以 http:// 或 https:// 开头）

### 3. 重试机制
- 所有 GET/POST 请求默认重试2次
- 使用递归实现指数退避的简化版本
- 总请求次数 = 1次初始 + 2次重试 = 3次

### 4. 错误规范化
- 将 axios 错误转换为统一的 `ApiError` 格式
- 提取服务器返回的错误消息（如果存在）
- 保留 HTTP 状态码和错误代码

### 5. 业务 API 封装
- `getStatus()`: 获取系统状态（/api/v1/pose/status）
- `getZones()`: 获取检测区域配置（/api/v1/pose/zones）
- `getFrames(limit)`: 获取历史帧数据（/api/v1/pose/frames?limit={n}）

## 具体技术实现

### 关键流程

#### 请求流程
```
1. 调用 get/post 方法
2. 调用 requestWithRetry 进行请求
3. buildUrl 构建完整 URL
4. axios 发送请求
5. 成功：返回 response.data
6. 失败：检查重试次数，递归重试或抛出错误
```

#### 错误处理流程
```
1. 捕获异常
2. 判断是否为 axios 错误（axios.isAxiosError）
3. 提取 response.data.message 或 axiosError.message
4. 构建 ApiError 对象包含 message, status, code, details
5. 非 Error 对象返回 'Unknown error'
```

### 数据结构

```typescript
// 错误结构
interface ApiError {
  message: string;      // 错误消息
  status?: number;      // HTTP 状态码
  code?: string;        // 错误代码（如 ERR_BAD_REQUEST）
  details?: unknown;    // 原始响应数据
}

// 系统状态
interface PoseStatus {
  status?: string;
  healthy?: boolean;
  services?: Record<string, unknown>;
  streaming?: {
    active?: boolean;
    active_connections?: number;
    total_messages?: number;
    uptime?: number;
  };
  timestamp?: string;
}

// 区域配置
interface ZoneConfig {
  id: string;
  name: string;
  type: 'rectangle' | 'circle' | 'polygon';
  status?: string;
  scan_count?: number;
  detection_count?: number;
  bounds?: Record<string, unknown>;
}

// 历史帧数据
interface HistoricalFrames {
  frames: SensingFrame[];
  limit?: number;
  total?: number;
}
```

### 关键代码路径

**URL 构建逻辑（buildUrl）：**
```typescript
private buildUrl(path: string): string {
  if (!this.baseUrl) return path;
  if (path.startsWith('http://') || path.startsWith('https://')) return path;
  const normalized = this.baseUrl.replace(/\/$/, '');
  return `${normalized}${path.startsWith('/') ? path : `/${path}`}`;
}
```

**重试逻辑（requestWithRetry）：**
```typescript
private async requestWithRetry<T>(config: AxiosRequestConfig, retriesLeft: number): Promise<T> {
  try {
    const response = await this.client.request<T>({
      ...config,
      url: this.buildUrl(config.url || ''),
    });
    return response.data;
  } catch (error) {
    if (retriesLeft > 0) {
      return this.requestWithRetry<T>(config, retriesLeft - 1);
    }
    throw this.normalizeError(error);
  }
}
```

**错误规范化（normalizeError）：**
```typescript
private normalizeError(error: unknown): ApiError {
  if (axios.isAxiosError(error)) {
    const axiosError = error as AxiosError<{ message?: string }>;
    const message = axiosError.response?.data && typeof axiosError.response.data === 'object' && 'message' in axiosError.response.data
      ? String((axiosError.response.data as { message?: string }).message)
      : axiosError.message || 'Request failed';
    return { message, status: axiosError.response?.status, code: axiosError.code, details: axiosError.response?.data };
  }
  if (error instanceof Error) {
    return { message: error.message };
  }
  return { message: 'Unknown error' };
}
```

## 关键代码路径与文件引用

### 本文件
- `/home/sansha/Github/RuView/ui/mobile/src/services/api.service.ts` (92 行)

### 依赖文件
| 路径 | 用途 |
|------|------|
| `@/constants/api` | API 路径常量定义 |
| `@/types/api` | TypeScript 类型定义（PoseStatus, ZoneConfig, HistoricalFrames, ApiError） |
| `axios` | HTTP 客户端库 |

### 调用方
| 路径 | 用途 |
|------|------|
| `App.tsx` | 设置基础 URL，订阅帧数据 |
| `src/hooks/useServerReachability.ts` | 服务器可达性检测 |
| `src/screens/SettingsScreen/ServerUrlInput.tsx` | 测试服务器连接 |

### 测试文件
| 路径 | 说明 |
|------|------|
| `src/__tests__/services/api.service.test.ts` | 单元测试（185行），覆盖 URL构建、错误处理、重试逻辑 |

## 依赖与外部交互

### 外部依赖
- **axios**: HTTP 客户端，用于发送请求
- **@/constants/api**: 定义 API 端点路径常量
- **@/types/api**: 定义请求/响应数据类型

### 运行时交互
- **后端服务器**: 通过 HTTP 与 WiFi DensePose 后端通信
  - 默认端口：3000（可配置）
  - 协议：HTTP/HTTPS
  - 端点：/api/v1/pose/status, /api/v1/pose/zones, /api/v1/pose/frames

### 单例模式
- 导出单例 `apiService`，全局共享同一实例
- 基础 URL 通过 `setBaseUrl` 动态配置

## 风险、边界与改进建议

### 风险点

1. **无指数退避重试**
   - 当前重试是立即执行，没有延迟
   - 可能导致服务器在故障时遭受重试风暴
   - **建议**: 添加指数退避延迟（如 100ms, 200ms, 400ms）

2. **内存泄漏风险**
   - 组件卸载时如果请求正在进行，可能触发已卸载组件的状态更新
   - **建议**: 添加 AbortController 支持请求取消

3. **baseUrl 空值处理**
   - `setBaseUrl(url: string)` 接受空字符串，但注释未明确说明行为
   - 空 baseUrl 会导致请求发送到相对路径

4. **错误信息暴露**
   - 将服务器返回的原始错误详情直接暴露给调用方
   - 可能泄露敏感信息

### 边界情况

1. **URL 拼接边界**
   - 正确处理 baseUrl 尾部斜杠（自动移除）
   - 正确处理 path 前导斜杠（自动添加）
   - 支持绝对 URL 覆盖 baseUrl

2. **重试边界**
   - 重试次数固定为2次，不可配置
   - 所有错误类型都触发重试（包括 4xx 客户端错误）

3. **超时边界**
   - 固定 5000ms 超时，不可针对特定请求调整

### 改进建议

1. **添加请求取消支持**
```typescript
private abortControllers = new Map<string, AbortController>();

get<T>(path: string, signal?: AbortSignal): Promise<T> {
  return this.requestWithRetry<T>({ method: 'GET', url: path, signal }, 2);
}
```

2. **区分可重试错误**
```typescript
private isRetryableError(error: ApiError): boolean {
  if (!error.status) return true; // 网络错误
  return error.status >= 500 || error.status === 429; // 服务器错误或限流
}
```

3. **添加请求/响应拦截器日志**
```typescript
constructor() {
  this.client.interceptors.request.use((config) => {
    console.debug('[API Request]', config.method?.toUpperCase(), config.url);
    return config;
  });
}
```

4. **支持动态超时配置**
```typescript
get<T>(path: string, timeout?: number): Promise<T> {
  return this.requestWithRetry<T>({ method: 'GET', url: path, timeout }, 2);
}
```

5. **添加健康检查专用方法**
```typescript
async healthCheck(): Promise<{ healthy: boolean; latency: number }> {
  const start = Date.now();
  try {
    await this.get(API_HEALTH_PATH);
    return { healthy: true, latency: Date.now() - start };
  } catch {
    return { healthy: false, latency: -1 };
  }
}
```
