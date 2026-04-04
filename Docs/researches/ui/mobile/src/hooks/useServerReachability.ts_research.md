# useServerReachability.ts 深度研究文档

## 场景与职责

`useServerReachability` 是 WiFi-DensePose 移动端应用中用于监测服务器可达性和网络延迟的 React Hook。它通过定期向服务器发送健康检查请求，为应用提供服务器在线状态和网络质量指标，帮助用户诊断连接问题。

### 核心职责
1. **服务器健康监测**：定期检测感知服务器是否可达
2. **延迟测量**：计算并记录每次请求的往返延迟（RTT）
3. **状态管理**：维护 `reachable` 和 `latencyMs` 两个核心状态
4. **生命周期管理**：组件卸载时清理定时器，防止内存泄漏

## 功能点目的

### 1. 周期性健康检查
- **目的**：持续监控服务器状态，及时感知服务中断
- **实现**：每 10 秒执行一次 `apiService.getStatus()` 调用
- **权衡**：10 秒间隔平衡了实时性和电池/网络消耗

### 2. 延迟测量
- **目的**：量化网络质量，为用户和系统提供参考
- **实现**：使用 `Date.now()` 计算请求前后的时间差
- **精度**：毫秒级精度，适用于粗略的网络质量评估

### 3. 优雅降级
- **目的**：请求失败时不阻塞 UI，提供明确的离线状态
- **实现**：try-catch 捕获异常，设置 `reachable: false, latencyMs: null`

### 4. 竞态保护
- **目的**：防止组件卸载后状态更新导致的内存泄漏警告
- **实现**：使用 `active` 标志位过滤已卸载组件的回调

## 具体技术实现

### 关键流程

```
组件挂载
    │
    ▼
useEffect 执行
    │
    ├──► 初始化状态: { reachable: false, latencyMs: null }
    │
    ├──► 设置 active = true
    │
    ├──► 定义 check() 函数
    │       │
    │       ├──► 记录 started = Date.now()
    │       │
    │       ├──► await apiService.getStatus()
    │       │       │
    │       │       ├──► 成功 ──► 计算 latency = Date.now() - started
    │       │       │               │
    │       │       │               ▼
    │       │       │       检查 active 标志
    │       │       │               │
    │       │       │               ├──► true ──► setState({ reachable: true, latencyMs })
    │       │       │               │
    │       │       │               └──► false ──► 忽略（组件已卸载）
    │       │       │
    │       │       └──► 失败 ──► 检查 active 标志
    │       │                       │
    │       │                       ├──► true ──► setState({ reachable: false, latencyMs: null })
    │       │                       │
    │       │                       └──► false ──► 忽略
    │       │
    │       └──► 返回
    │
    ├──► 立即执行 check()（首次检查）
    │
    ├──► 设置定时器: setInterval(check, 10000ms)
    │
    └──► 返回清理函数
            │
            ├──► active = false
            │
            └──► clearInterval(timer)
```

### 数据结构

#### ServerReachability 接口
```typescript
interface ServerReachability {
  reachable: boolean;      // 服务器是否可达
  latencyMs: number | null; // 上次请求延迟（毫秒），不可达时为 null
}
```

#### 状态转换矩阵
| 当前状态 | 请求成功 | 请求失败 | 说明 |
|----------|----------|----------|------|
| `reachable: false` | 转为 `true` | 保持 `false` | 从离线到在线 |
| `reachable: true` | 保持 `true` | 转为 `false` | 从在线到离线 |
| `latencyMs: null` | 设为具体值 | 保持 `null` | 延迟数据可用性 |

### 协议与通信

#### API 端点
- **路径**：`/api/v1/pose/status`（由 `API_POSE_STATUS_PATH` 定义）
- **方法**：GET
- **超时**：5000ms（由 `api.service.ts` 配置）
- **重试**：失败时自动重试 2 次

#### PoseStatus 响应结构
```typescript
interface PoseStatus {
  status?: string;           // 服务状态描述
  healthy?: boolean;         // 健康标志
  services?: Record<string, unknown>; // 子服务状态
  streaming?: {
    active?: boolean;        // 流是否活跃
    active_connections?: number; // 当前连接数
    total_messages?: number; // 总消息数
    uptime?: number;         // 服务运行时间
  };
  timestamp?: string;        // 服务器时间戳
}
```

## 关键代码路径与文件引用

### 直接依赖
| 文件 | 作用 |
|------|------|
| `ui/mobile/src/services/api.service.ts` | HTTP 客户端，封装 axios 请求和重试逻辑 |
| `ui/mobile/src/constants/api.ts` | API 路径常量定义 |
| `ui/mobile/src/types/api.ts` | PoseStatus 类型定义 |

### 间接依赖
| 文件 | 作用 |
|------|------|
| `ui/mobile/src/stores/settingsStore.ts` | 间接通过 apiService 影响 baseUrl |

### 调用关系图
```
useServerReachability.ts
    │
    ├──► api.service.ts ──► axios
    │       │
    │       ├──► constants/api.ts (API_POSE_STATUS_PATH)
    │       │
    │       └──► types/api.ts (PoseStatus)
    │
    └──► 定时器管理 (setInterval/clearInterval)
```

## 依赖与外部交互

### 外部依赖

#### axios
- 通过 `api.service.ts` 间接使用
- 配置：5 秒超时，自动重试 2 次

#### React Native
- 标准 `setInterval`/`clearInterval` API
- `Date.now()` 用于时间戳

### 配置常量
```typescript
// 硬编码在 Hook 中
const POLL_MS = 10000;  // 10 秒轮询间隔

// 来自 api.service.ts
axios.create({ timeout: 5000 })  // 5 秒请求超时
requestWithRetry(..., retriesLeft: 2)  // 失败重试 2 次
```

## 风险、边界与改进建议

### 已知风险

#### 1. 硬编码轮询间隔
**风险**：10 秒间隔可能不适合所有场景（网络不稳定时需要更频繁，省电模式下需要更稀疏）。
**当前状态**：`POLL_MS` 为常量，无法动态调整。

#### 2. 延迟测量精度
**风险**：`Date.now()` 精度有限（通常 1ms），且受系统时钟影响，不适合高精度测量。
**当前状态**：对于粗略的网络质量评估足够。

#### 3. 无指数退避
**风险**：服务器宕机时，每 10 秒仍会持续发送请求，增加服务器恢复时的负载。
**当前状态**：固定间隔轮询，无退避策略。

#### 4. 单点检测
**风险**：仅检测 `/pose/status` 端点，如果该端点正常但其他功能异常，会误判整体可用性。
**当前状态**：单一端点健康检查。

### 边界情况

| 场景 | 行为 |
|------|------|
| 组件快速挂载/卸载 | `active` 标志确保不会更新已卸载组件的状态 |
| 请求超时（5s） | 捕获异常，标记为不可达 |
| 服务器返回 500 | 捕获异常，标记为不可达（不区分错误类型） |
| 网络切换（WiFi/4G） | 下次轮询时反映新网络状态 |
| 应用进入后台 | 继续轮询（可能增加电池消耗） |

### 改进建议

#### 1. 可配置轮询间隔
```typescript
// 建议从 settingsStore 或参数读取
interface UseServerReachabilityOptions {
  pollIntervalMs?: number;
  enabled?: boolean;
}

export function useServerReachability(
  options: UseServerReachabilityOptions = {}
): ServerReachability {
  const { pollIntervalMs = 10000, enabled = true } = options;
  // ... 使用配置值
}
```

#### 2. 指数退避策略
```typescript
// 建议实现退避逻辑
const [backoffMs, setBackoffMs] = useState(POLL_MS);

const check = async () => {
  try {
    await apiService.getStatus();
    setBackoffMs(POLL_MS); // 重置退避
    // ... 更新状态
  } catch {
    setBackoffMs(prev => Math.min(prev * 2, 60000)); // 最大 60s
    // ... 更新状态
  }
};

useEffect(() => {
  const timer = setInterval(check, backoffMs);
  return () => clearInterval(timer);
}, [backoffMs]);
```

#### 3. 连接质量分级
```typescript
// 建议添加质量评估
interface ServerReachability {
  reachable: boolean;
  latencyMs: number | null;
  quality: 'excellent' | 'good' | 'poor' | 'unknown'; // 新增
}

const calculateQuality = (latency: number | null): Quality => {
  if (latency === null) return 'unknown';
  if (latency < 100) return 'excellent';
  if (latency < 300) return 'good';
  return 'poor';
};
```

#### 4. 后台轮询控制
```typescript
// 建议集成 AppState 暂停后台轮询
import { AppState } from 'react-native';

useEffect(() => {
  let timer: NodeJS.Timeout;
  
  const startPolling = () => {
    timer = setInterval(check, POLL_MS);
  };
  
  const stopPolling = () => {
    clearInterval(timer);
  };
  
  const subscription = AppState.addEventListener('change', (state) => {
    if (state === 'active') {
      check(); // 立即检查
      startPolling();
    } else {
      stopPolling();
    }
  });
  
  startPolling();
  
  return () => {
    subscription.remove();
    stopPolling();
  };
}, []);
```

#### 5. 多端点健康检查
```typescript
// 建议检查多个关键端点
const check = async () => {
  const endpoints = [
    API_POSE_STATUS_PATH,
    API_HEALTH_PATH,
    API_STREAM_STATUS_PATH,
  ];
  
  const results = await Promise.allSettled(
    endpoints.map(ep => apiService.get(ep))
  );
  
  const healthy = results.every(r => r.status === 'fulfilled');
  // ... 更新状态
};
```

#### 6. 使用 Performance API 提高精度
```typescript
// 建议（Web 平台）使用 Performance API
const check = async () => {
  const start = performance.now(); // 更高精度
  try {
    await apiService.getStatus();
    const latency = Math.round(performance.now() - start);
    // ...
  } catch {
    // ...
  }
};
```
