# api.ts 深度研究文档

## 文件信息
- **路径**: `ui/mobile/src/constants/api.ts`
- **大小**: 656 bytes
- **类型**: TypeScript 常量定义文件
- **所属模块**: WiFi-DensePose Mobile UI - API 层

---

## 场景与职责

### 业务场景
`api.ts` 是 WiFi-DensePose 移动应用的前端 API 路由常量定义中心。该应用是一个基于 WiFi CSI (Channel State Information) 的无线感知系统，用于人体姿态估计和生命体征监测。移动应用通过 RESTful API 与后端服务通信，获取姿态数据、流状态和区域配置等信息。

### 核心职责
1. **API 端点集中管理**: 定义所有后端 REST API 的路径常量，避免硬编码分散在业务代码中
2. **版本控制**: 通过 `API_ROOT` 统一管理 API 版本（当前为 v1）
3. **语义化分组**: 按功能模块（pose、stream、mat、health）组织端点路径
4. **类型安全**: 提供编译时常量，配合 TypeScript 实现类型安全的路径引用

---

## 功能点目的

### 1. API 根路径 (`API_ROOT`)
```typescript
export const API_ROOT = '/api/v1';
```
- **目的**: 定义 API 版本根路径
- **设计意图**: 便于未来版本迁移（如 v2 时只需修改一处）

### 2. 姿态数据端点 (Pose Endpoints)
```typescript
export const API_POSE_STATUS_PATH = '/api/v1/pose/status';
export const API_POSE_FRAMES_PATH = '/api/v1/pose/frames';
export const API_POSE_ZONES_PATH = '/api/v1/pose/zones';
export const API_POSE_CURRENT_PATH = '/api/v1/pose/current';
```
| 端点 | 用途 | HTTP 方法 |
|------|------|-----------|
| `/pose/status` | 获取姿态检测服务状态 | GET |
| `/pose/frames` | 获取历史姿态帧数据（支持 limit 参数） | GET |
| `/pose/zones` | 获取检测区域配置 | GET |
| `/pose/current` | 获取当前姿态数据 | GET |

### 3. 流状态端点 (Stream Endpoints)
```typescript
export const API_STREAM_STATUS_PATH = '/api/v1/stream/status';
export const API_STREAM_POSE_PATH = '/api/v1/stream/pose';
```
- **用途**: 管理实时数据流的状态查询
- **注意**: `API_STREAM_POSE_PATH` 与 WebSocket 路径 `WS_PATH` 不同，前者是 REST 端点，后者是 WebSocket 端点

### 4. 垫子事件端点 (MAT Events)
```typescript
export const API_MAT_EVENTS_PATH = '/api/v1/mat/events';
```
- **用途**: 获取压力感应垫（MAT = Mattress/Pressure Mat）事件数据
- **应用场景**: 医疗/护理场景中的离床检测、压力分布监测

### 5. 健康检查端点 (Health Endpoints)
```typescript
export const API_HEALTH_PATH = '/health';
export const API_HEALTH_SYSTEM_PATH = '/health/health';
export const API_HEALTH_READY_PATH = '/health/ready';
export const API_HEALTH_LIVE_PATH = '/health/live';
```
- **用途**: Kubernetes/Docker 健康探针和系统监控
- **语义**:
  - `/health`: 基础健康状态
  - `/health/health`: 详细系统健康信息
  - `/health/ready`: 就绪探针（服务是否可接收流量）
  - `/health/live`: 存活探针（服务是否运行中）

---

## 具体技术实现

### 数据结构
该文件仅导出字符串常量，无复杂数据结构。

### 关键常量定义表

| 常量名 | 值 | 使用场景 |
|--------|-----|----------|
| `API_ROOT` | `/api/v1` | 基础路径前缀 |
| `API_POSE_STATUS_PATH` | `/api/v1/pose/status` | 服务健康检查 |
| `API_POSE_FRAMES_PATH` | `/api/v1/pose/frames` | 历史数据查询 |
| `API_POSE_ZONES_PATH` | `/api/v1/pose/zones` | 区域配置管理 |
| `API_POSE_CURRENT_PATH` | `/api/v1/pose/current` | 实时姿态获取 |
| `API_STREAM_STATUS_PATH` | `/api/v1/stream/status` | 流状态查询 |
| `API_STREAM_POSE_PATH` | `/api/v1/stream/pose` | 姿态流 REST 端点 |
| `API_MAT_EVENTS_PATH` | `/api/v1/mat/events` | 垫子事件查询 |
| `API_HEALTH_PATH` | `/health` | 基础健康检查 |
| `API_HEALTH_SYSTEM_PATH` | `/health/health` | 系统健康详情 |
| `API_HEALTH_READY_PATH` | `/health/ready` | K8s 就绪探针 |
| `API_HEALTH_LIVE_PATH` | `/health/live` | K8s 存活探针 |

---

## 关键代码路径与文件引用

### 被引用关系（调用方）

```
api.ts
├── api.service.ts (主要消费者)
│   ├── API_POSE_STATUS_PATH → getStatus()
│   ├── API_POSE_ZONES_PATH → getZones()
│   └── API_POSE_FRAMES_PATH → getFrames()
└── [其他潜在消费者]
    ├── 测试文件
    └── 配置脚本
```

### 核心调用链路

**文件**: `ui/mobile/src/services/api.service.ts`

```typescript
import { API_POSE_FRAMES_PATH, API_POSE_STATUS_PATH, API_POSE_ZONES_PATH } from '@/constants/api';

class ApiService {
  getStatus(): Promise<PoseStatus> {
    return this.get<PoseStatus>(API_POSE_STATUS_PATH);
  }

  getZones(): Promise<ZoneConfig[]> {
    return this.get<ZoneConfig[]>(API_POSE_ZONES_PATH);
  }

  getFrames(limit: number): Promise<HistoricalFrames> {
    return this.get<HistoricalFrames>(`${API_POSE_FRAMES_PATH}?limit=${encodeURIComponent(String(limit))}`);
  }
}
```

### 类型定义关联

**文件**: `ui/mobile/src/types/api.ts`

```typescript
export interface PoseStatus {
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

export interface ZoneConfig {
  id: string;
  name: string;
  type: 'rectangle' | 'circle' | 'polygon';
  status?: string;
  scan_count?: number;
  detection_count?: number;
  bounds?: Record<string, unknown>;
}

export interface HistoricalFrames {
  frames: SensingFrame[];
  limit?: number;
  total?: number;
}
```

---

## 依赖与外部交互

### 内部依赖
| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `api.service.ts` | 服务层 | 主要消费者，封装 HTTP 请求逻辑 |
| `types/api.ts` | 类型定义 | 定义 API 响应数据结构 |

### 外部依赖（后端服务）
| 端点 | 后端服务 | 协议 |
|------|----------|------|
| `/api/v1/*` | WiFi-DensePose 后端 API | HTTP/REST |
| `/health/*` | 健康检查服务 | HTTP/REST |

### 网络协议
- **协议**: HTTP/HTTPS
- **客户端**: Axios（在 `api.service.ts` 中配置）
- **超时**: 5000ms
- **重试**: 2 次自动重试

---

## 风险、边界与改进建议

### 当前风险

#### 1. 硬编码版本号
```typescript
export const API_ROOT = '/api/v1';
// 各端点也重复包含 /api/v1
export const API_POSE_STATUS_PATH = '/api/v1/pose/status';
```
**风险**: 版本号分散，升级时需要修改多处。
**建议**: 使用模板字符串组合路径：
```typescript
export const API_POSE_STATUS_PATH = `${API_ROOT}/pose/status`;
```

#### 2. 未使用的端点
以下端点在代码库中**未被实际引用**：
- `API_POSE_CURRENT_PATH` - 未在 `api.service.ts` 中使用
- `API_STREAM_STATUS_PATH` - 未使用
- `API_STREAM_POSE_PATH` - 未使用（WebSocket 使用 `WS_PATH`）
- `API_MAT_EVENTS_PATH` - 未使用
- 所有 `API_HEALTH_*_PATH` - 未使用

**风险**: 代码冗余，维护负担。
**建议**: 清理未使用的常量，或实现对应功能。

#### 3. 路径与 WebSocket 混淆
`API_STREAM_POSE_PATH` 和 `WS_PATH`（websocket.ts 中定义）都指向 `/api/v1/stream/pose`，但一个是 REST 端点，一个是 WebSocket 端点。

**风险**: 开发者可能混淆两者用途。
**建议**: 添加注释说明区别，或重命名以区分协议类型。

### 边界情况

#### 1. 基础 URL 配置
`api.service.ts` 支持动态设置 `baseUrl`，路径常量需要与之正确拼接：
```typescript
private buildUrl(path: string): string {
  const normalized = this.baseUrl.replace(/\/$/, '');
  return `${normalized}${path.startsWith('/') ? path : `/${path}`}`;
}
```

#### 2. 空 URL 处理
当 `baseUrl` 为空时，路径直接使用相对路径（适用于代理场景）。

### 改进建议

#### 1. 路径组合优化
```typescript
// 当前
export const API_POSE_STATUS_PATH = '/api/v1/pose/status';

// 建议
export const API_ROOT = '/api/v1';
export const API_POSE_PREFIX = `${API_ROOT}/pose`;
export const API_POSE_STATUS_PATH = `${API_POSE_PREFIX}/status`;
```

#### 2. 按模块分组导出
```typescript
export const API_PATHS = {
  POSE: {
    STATUS: '/api/v1/pose/status',
    FRAMES: '/api/v1/pose/frames',
    ZONES: '/api/v1/pose/zones',
    CURRENT: '/api/v1/pose/current',
  },
  STREAM: {
    STATUS: '/api/v1/stream/status',
    POSE: '/api/v1/stream/pose',
  },
  // ...
} as const;
```

#### 3. 添加 JSDoc 注释
```typescript
/** 获取姿态检测服务状态，返回服务健康度和活跃连接数 */
export const API_POSE_STATUS_PATH = '/api/v1/pose/status';
```

#### 4. 与后端 API 文档同步
建议建立自动化机制，确保前端常量与后端 OpenAPI/Swagger 定义同步。

---

## 附录：完整源码

```typescript
export const API_ROOT = '/api/v1';

export const API_POSE_STATUS_PATH = '/api/v1/pose/status';
export const API_POSE_FRAMES_PATH = '/api/v1/pose/frames';
export const API_POSE_ZONES_PATH = '/api/v1/pose/zones';
export const API_POSE_CURRENT_PATH = '/api/v1/pose/current';
export const API_STREAM_STATUS_PATH = '/api/v1/stream/status';
export const API_STREAM_POSE_PATH = '/api/v1/stream/pose';
export const API_MAT_EVENTS_PATH = '/api/v1/mat/events';

export const API_HEALTH_PATH = '/health';
export const API_HEALTH_SYSTEM_PATH = '/health/health';
export const API_HEALTH_READY_PATH = '/health/ready';
export const API_HEALTH_LIVE_PATH = '/health/live';
```
