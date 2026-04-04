# useServerReachability.test.ts 深度研究文档

## 场景与职责

`useServerReachability.test.ts` 是 React Native 移动端应用中 `useServerReachability` Hook 的单元测试文件。该 Hook 负责监控应用后端服务器的可达性状态，为 UI 提供网络连接健康指示，是 WiFi DensePose 感知系统的连接质量监控组件。

**核心职责：**
1. 验证 `useServerReachability` Hook 的模块导出和接口形状
2. 确保与 API 服务 (`apiService`) 的集成正常工作
3. 测试服务器可达性检测的成功/失败场景
4. 验证延迟计算（latency measurement）功能

---

## 功能点目的

### 1. 服务器健康监控
`useServerReachability` Hook 提供定期检测后端服务器可用性的能力：
- 定时发送健康检查请求
- 计算网络延迟（RTT）
- 向 UI 报告可达性状态

### 2. 连接质量指示
为 UI 组件提供以下状态：
- `reachable`: 服务器是否可访问
- `latencyMs`: 最后一次成功请求的往返延迟（毫秒）

### 3. 用户体验优化
- 服务器不可达时显示离线指示
- 延迟过高时提示网络质量不佳
- 支持重连后的状态恢复

---

## 具体技术实现

### 关键流程

#### 1. Hook 初始化与轮询流程
```typescript
// useServerReachability.ts 核心逻辑
const POLL_MS = 10000;  // 10 秒轮询间隔

export function useServerReachability(): ServerReachability {
  const [state, setState] = useState<ServerReachability>({
    reachable: false,
    latencyMs: null,
  });

  useEffect(() => {
    let active = true;

    const check = async () => {
      const started = Date.now();
      try {
        await apiService.getStatus();
        if (!active) return;
        setState({
          reachable: true,
          latencyMs: Date.now() - started,
        });
      } catch {
        if (!active) return;
        setState({
          reachable: false,
          latencyMs: null,
        });
      }
    };

    void check();  // 立即执行首次检查
    const timer = setInterval(check, POLL_MS);

    return () => {
      active = false;
      clearInterval(timer);
    };
  }, []);

  return state;
}
```

**流程说明：**
1. 初始化状态：`reachable: false`, `latencyMs: null`
2. `useEffect` 在组件挂载时执行：
   - 设置 `active` 标志防止已卸载组件的状态更新
   - 定义 `check` 异步函数：
     - 记录开始时间 `started`
     - 调用 `apiService.getStatus()`
     - 成功：计算延迟，更新为可达状态
     - 失败：更新为不可达状态，延迟置空
   - 立即执行首次检查 (`void check()`)
   - 设置 10 秒间隔定时器
3. 清理函数：
   - 设置 `active = false` 阻止后续状态更新
   - 清除定时器

#### 2. API 服务健康检查实现
```typescript
// api.service.ts
class ApiService {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      timeout: 5000,  // 5 秒超时
      headers: {
        Accept: 'application/json',
        'Content-Type': 'application/json',
      },
    });
  }

  getStatus(): Promise<PoseStatus> {
    return this.get<PoseStatus>(API_POSE_STATUS_PATH);
  }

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

  get<T>(path: string): Promise<T> {
    return this.requestWithRetry<T>({ method: 'GET', url: path }, 2);
  }
}
```

**请求特性：**
- 超时设置：5 秒
- 重试机制：最多 3 次尝试（初始 + 2 次重试）
- 错误标准化：统一转换为 `ApiError` 格式

#### 3. 错误处理与标准化
```typescript
private normalizeError(error: unknown): ApiError {
  if (axios.isAxiosError(error)) {
    const axiosError = error as AxiosError<{ message?: string }>;
    const message =
      axiosError.response?.data && typeof axiosError.response.data === 'object' && 'message' in axiosError.response.data
        ? String((axiosError.response.data as { message?: string }).message)
        : axiosError.message || 'Request failed';
    return {
      message,
      status: axiosError.response?.status,
      code: axiosError.code,  // ECONNABORTED, ENETUNREACH, etc.
      details: axiosError.response?.data,
    };
  }

  if (error instanceof Error) {
    return { message: error.message };
  }

  return { message: 'Unknown error' };
}
```

### 数据结构

#### ServerReachability (Hook 返回类型)
```typescript
interface ServerReachability {
  reachable: boolean;      // 服务器是否可访问
  latencyMs: number | null; // 延迟毫秒数，不可达时为 null
}
```

#### PoseStatus (API 响应类型)
```typescript
interface PoseStatus {
  status?: string;         // 'ok' | 'degraded' | 'error'
  healthy?: boolean;       // 健康状态标志
  services?: Record<string, unknown>;  // 子服务状态
  streaming?: {
    active?: boolean;
    active_connections?: number;
    total_messages?: number;
    uptime?: number;
  };
  timestamp?: string;
}
```

#### ApiError (错误类型)
```typescript
interface ApiError {
  message: string;         // 错误描述
  status?: number;         // HTTP 状态码
  code?: string;           // 错误代码 (Axios error code)
  details?: unknown;       // 额外错误信息
}
```

### API 端点

**健康检查端点：**
```typescript
// constants/api.ts
export const API_POSE_STATUS_PATH = '/api/v1/pose/status';
```

**完整 URL 构建：**
```typescript
private buildUrl(path: string): string {
  if (!this.baseUrl) return path;
  if (path.startsWith('http://') || path.startsWith('https://')) return path;
  const normalized = this.baseUrl.replace(/\/$/, '');
  return `${normalized}${path.startsWith('/') ? path : `/${path}`}`;
}
```

**示例请求：**
```
GET http://localhost:3000/api/v1/pose/status
Accept: application/json

Response:
{
  "status": "ok",
  "healthy": true,
  "streaming": {
    "active": true,
    "active_connections": 2,
    "total_messages": 15420,
    "uptime": 3600
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

## 关键代码路径与文件引用

### 测试文件
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/__tests__/hooks/useServerReachability.test.ts` | 本测试文件 |

### 被测 Hook
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/hooks/useServerReachability.ts` | 服务器可达性 Hook 实现 |

### 依赖服务
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/services/api.service.ts` | API 服务，HTTP 客户端封装 |

### 常量配置
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/constants/api.ts` | API 端点路径定义 |

### 类型定义
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/types/api.ts` | PoseStatus、ApiError 等类型 |

---

## 依赖与外部交互

### 测试依赖 (Mock)

```typescript
// useServerReachability.test.ts
jest.mock('@/services/api.service', () => ({
  apiService: {
    getStatus: jest.fn(),
    setBaseUrl: jest.fn(),
    get: jest.fn(),
    post: jest.fn(),
  },
}));
```

### 测试用例

| 测试用例 | 目的 |
|---------|------|
| `module exports useServerReachability function` | 验证模块导出 |
| `apiService.getStatus is the underlying method used` | 验证依赖方法存在 |
| `hook return type includes reachable and latencyMs` | 验证返回类型形状 |
| `apiService.getStatus can resolve (reachable case)` | 测试成功场景 |
| `apiService.getStatus can reject (unreachable case)` | 测试失败场景 |

### 运行时依赖

| 依赖 | 用途 | 版本 |
|-----|------|------|
| `react` | useState, useEffect | ^18.x |
| `axios` | HTTP 客户端 | ^1.x |

### 外部服务交互

| 服务 | 交互方式 | 端点 |
|-----|---------|------|
| WiFi DensePose 后端 | HTTP GET | `/api/v1/pose/status` |

**后端实现参考：** `v1/src/server/api.rs` (Rust) 或 `v1/src/server/index.ts` (Node)

---

## 风险、边界与改进建议

### 已知风险

#### 1. 固定轮询间隔的电量消耗
**问题：** 10 秒固定轮询在移动设备上可能消耗过多电量，特别是在服务器不可达时仍持续请求。

**代码位置：**
```typescript
const POLL_MS = 10000;
const timer = setInterval(check, POLL_MS);
```

**影响：**
- 后台运行时持续网络活动
- 服务器宕机时无效请求增加负载

**建议：** 实现指数退避策略：
```typescript
const BACKOFF_DELAYS = [5000, 10000, 20000, 30000];  // 失败时退避
let consecutiveFailures = 0;

const check = async () => {
  try {
    await apiService.getStatus();
    consecutiveFailures = 0;
    // ...
  } catch {
    consecutiveFailures++;
    // ...
  }
};

const getPollInterval = () => {
  if (consecutiveFailures === 0) return 10000;
  return BACKOFF_DELAYS[Math.min(consecutiveFailures - 1, BACKOFF_DELAYS.length - 1)];
};
```

#### 2. 应用后台行为未定义
**问题：** Hook 在应用进入后台时仍继续轮询，浪费资源。

**建议：** 集成 React Native AppState：
```typescript
import { AppState } from 'react-native';

useEffect(() => {
  let active = true;
  let timer: NodeJS.Timeout;
  
  const check = async () => { /* ... */ };
  
  const handleAppStateChange = (nextAppState: string) => {
    if (nextAppState === 'active') {
      void check();
      timer = setInterval(check, POLL_MS);
    } else {
      clearInterval(timer);
    }
  };
  
  const subscription = AppState.addEventListener('change', handleAppStateChange);
  return () => {
    active = false;
    clearInterval(timer);
    subscription.remove();
  };
}, []);
```

#### 3. 延迟计算精度问题
**问题：** 使用 `Date.now()` 计算延迟受系统时间调整影响（如 NTP 同步、用户手动调整时间）。

**建议：** 使用 `performance.now()` 或请求头中的服务器时间：
```typescript
const started = performance.now();
// ...
const latencyMs = Math.round(performance.now() - started);
```

#### 4. 缺乏网络类型感知
**问题：** Hook 不区分 WiFi/蜂窝网络，在蜂窝网络上可能产生意外流量。

**建议：** 添加网络类型检查：
```typescript
import NetInfo from '@react-native-community/netinfo';

const check = async () => {
  const netInfo = await NetInfo.fetch();
  if (netInfo.type === 'cellular' && !allowCellular) {
    setState({ reachable: false, latencyMs: null });
    return;
  }
  // ...
};
```

### 边界情况

| 场景 | 当前行为 | 评估 |
|-----|---------|------|
| 请求耗时 > 5s (超时) | Axios 抛出 ECONNABORTED | ✅ 正确处理 |
| 服务器返回 5xx | 视为不可达 | ⚠️ 应区分服务器错误 vs 网络错误 |
| 服务器返回 200 但 body 为空 | JSON 解析失败 | ⚠️ 可能崩溃 |
| 组件快速挂载/卸载 | `active` 标志阻止更新 | ✅ 正确处理 |
| 服务器时间不同步 | 延迟计算可能为负 | ⚠️ 边界情况 |

### 改进建议

#### 1. 增强测试覆盖
当前测试仅验证基本形状，建议增加：
- 验证轮询间隔行为（使用 Jest fake timers）
- 测试组件卸载时的清理逻辑
- 验证延迟计算准确性
- 测试连续成功/失败的状态转换

```typescript
// 建议添加的测试
it('polls at 10 second intervals', () => {
  jest.useFakeTimers();
  renderHook(() => useServerReachability());
  
  expect(apiService.getStatus).toHaveBeenCalledTimes(1);
  jest.advanceTimersByTime(10000);
  expect(apiService.getStatus).toHaveBeenCalledTimes(2);
});

it('cleans up on unmount', () => {
  jest.useFakeTimers();
  const { unmount } = renderHook(() => useServerReachability());
  unmount();
  
  jest.advanceTimersByTime(100000);
  // 验证 apiService.getStatus 不再被调用
});
```

#### 2. 添加连接质量分级
```typescript
type ConnectionQuality = 'excellent' | 'good' | 'poor' | 'offline';

const getConnectionQuality = (reachable: boolean, latencyMs: number | null): ConnectionQuality => {
  if (!reachable || latencyMs === null) return 'offline';
  if (latencyMs < 100) return 'excellent';
  if (latencyMs < 300) return 'good';
  return 'poor';
};
```

#### 3. 支持手动刷新
```typescript
interface ServerReachability {
  reachable: boolean;
  latencyMs: number | null;
  checkNow: () => Promise<void>;  // 手动触发检查
  isChecking: boolean;            // 检查中状态
}

export function useServerReachability(): ServerReachability {
  // ...
  const [isChecking, setIsChecking] = useState(false);
  
  const checkNow = useCallback(async () => {
    setIsChecking(true);
    await check();
    setIsChecking(false);
  }, []);
  
  return { reachable, latencyMs, checkNow, isChecking };
}
```

#### 4. 持久化历史记录
```typescript
// 使用 AsyncStorage 保存最近 N 次检查结果
const MAX_HISTORY = 100;

const saveCheckResult = async (result: CheckResult) => {
  const history = await AsyncStorage.getItem('reachability_history');
  const parsed = history ? JSON.parse(history) : [];
  parsed.push({ ...result, timestamp: Date.now() });
  await AsyncStorage.setItem('reachability_history', 
    JSON.stringify(parsed.slice(-MAX_HISTORY))
  );
};
```

#### 5. 配置化参数
```typescript
interface UseServerReachabilityOptions {
  pollIntervalMs?: number;      // 默认 10000
  timeoutMs?: number;           // 默认 5000
  maxRetries?: number;          // 默认 2
  backoffStrategy?: 'fixed' | 'exponential';
}

export function useServerReachability(options: UseServerReachabilityOptions = {}): ServerReachability {
  const { pollIntervalMs = 10000, timeoutMs = 5000 } = options;
  // ...
}
```

### 性能考虑

| 指标 | 当前值 | 建议 |
|-----|-------|------|
| 轮询间隔 | 10s | 可配置，后台时延长 |
| 请求超时 | 5s | 合理 |
| 重试次数 | 2 | 可考虑减少或禁用 |
| 状态更新频率 | 每次轮询 | 值无变化时跳过更新 |

### 安全考虑

| 风险 | 说明 | 缓解措施 |
|-----|------|---------|
| 信息泄露 | 状态端点可能暴露内部信息 | 确保 PoseStatus 不包含敏感数据 |
| DoS 放大 | 频繁轮询可被利用 | 服务端实现速率限制 |
| 中间人攻击 | HTTP 传输可被截获 | 生产环境使用 HTTPS |

---

## 总结

`useServerReachability` Hook 通过简单的轮询机制提供了基本的服务器健康监控能力。当前实现简洁有效，但在移动场景下存在电量优化空间。建议实现指数退避、应用状态感知和手动刷新功能，以提升用户体验和系统效率。测试覆盖应扩展到轮询行为和生命周期管理。
