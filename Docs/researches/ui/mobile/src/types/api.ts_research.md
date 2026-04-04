# api.ts 研究文档

## 场景与职责

`api.ts` 是 RuView 移动端应用的 HTTP API 类型定义文件，位于 `ui/mobile/src/types/api.ts`。它定义了与后端 Pose 服务通信所需的核心数据结构，包括服务状态、区域配置、历史帧数据和错误处理类型。这些类型主要用于与 RESTful API 交互，支持 WiFi-DensePose 系统的实时姿态检测和区域管理功能。

## 功能点目的

### 1. PoseStatus 接口
- **目的**: 描述 Pose 服务的整体健康状态和运行指标
- **用途**: 用于健康检查端点 `/api/v1/pose/status`，提供服务的实时状态监控
- **关键字段**:
  - `healthy`: 服务健康状态布尔值
  - `streaming`: 包含活跃连接数、总消息数、运行时间等流式指标
  - `services`: 扩展的服务状态记录

### 2. ZoneConfig 接口
- **目的**: 定义检测区域的配置信息
- **用途**: 用于区域管理端点 `/api/v1/pose/zones`，支持矩形、圆形、多边形三种区域类型
- **关键字段**:
  - `type`: 区域几何类型（'rectangle' | 'circle' | 'polygon'）
  - `bounds`: 区域边界坐标（JSON 对象格式）
  - `scan_count`/`detection_count`: 扫描和检测统计

### 3. HistoricalFrames 接口
- **目的**: 封装历史感知帧数据的响应结构
- **用途**: 用于历史数据查询端点 `/api/v1/pose/frames`
- **关键字段**:
  - `frames`: 感知帧数组（引用 `SensingFrame` 类型）
  - `limit`/`total`: 分页信息

### 4. ApiError 接口
- **目的**: 统一 API 错误响应格式
- **用途**: 被 `api.service.ts` 用于标准化错误处理
- **关键字段**:
  - `message`: 人类可读的错误描述
  - `status`: HTTP 状态码
  - `code`: 错误代码（如 Axios 错误码）
  - `details`: 额外的错误详情

## 具体技术实现

### 数据结构关系

```
PoseStatus
├── healthy: boolean
├── services: Record<string, unknown>
├── streaming: {
│   ├── active: boolean
│   ├── active_connections: number
│   ├── total_messages: number
│   └── uptime: number
│}
└── timestamp: string

ZoneConfig
├── id: string
├── name: string
├── type: 'rectangle' | 'circle' | 'polygon'
├── status: string
├── scan_count: number
├── detection_count: number
└── bounds: Record<string, unknown>

HistoricalFrames
├── frames: SensingFrame[]  (来自 sensing.ts)
├── limit: number
└── total: number

ApiError
├── message: string
├── status: number
├── code: string
└── details: unknown
```

### 关键流程

1. **服务健康检查流程**:
   ```
   api.service.ts#getStatus() 
   → GET /api/v1/pose/status
   → 返回 PoseStatus
   → 用于连接状态指示器 UI 更新
   ```

2. **区域配置获取流程**:
   ```
   api.service.ts#getZones()
   → GET /api/v1/pose/zones
   → 返回 ZoneConfig[]
   → 用于区域可视化界面
   ```

3. **历史数据查询流程**:
   ```
   api.service.ts#getFrames(limit)
   → GET /api/v1/pose/frames?limit={n}
   → 返回 HistoricalFrames
   → 用于回放和分析功能
   ```

4. **错误处理流程**:
   ```
   API 调用失败
   → api.service.ts#normalizeError()
   → 转换为 ApiError 对象
   → 统一错误提示 UI
   ```

## 关键代码路径与文件引用

### 被引用位置

| 引用文件 | 引用类型 | 用途 |
|---------|---------|------|
| `ui/mobile/src/services/api.service.ts` | 类型导入 | HTTP 客户端服务实现 |

### 引用详情

**api.service.ts** (第3行):
```typescript
import type { ApiError, HistoricalFrames, PoseStatus, ZoneConfig } from '@/types/api';
```

该服务使用这些类型：
- `getStatus()` → `Promise<PoseStatus>` (第79-80行)
- `getZones()` → `Promise<ZoneConfig[]>` (第83-84行)
- `getFrames()` → `Promise<HistoricalFrames>` (第87-88行)
- `normalizeError()` → `ApiError` (第34-54行)

### 依赖关系

```
api.ts
└── sensing.ts (导入 SensingFrame)
    └── 被 HistoricalFrames 引用
```

## 依赖与外部交互

### 内部依赖

| 依赖文件 | 依赖内容 | 关系 |
|---------|---------|------|
| `sensing.ts` | `SensingFrame` 类型 | 被 `HistoricalFrames` 引用 |

### 外部 API 端点映射

| 类型 | 对应端点 | HTTP 方法 |
|-----|---------|----------|
| `PoseStatus` | `/api/v1/pose/status` | GET |
| `ZoneConfig[]` | `/api/v1/pose/zones` | GET |
| `HistoricalFrames` | `/api/v1/pose/frames?limit={n}` | GET |

### 常量定义

相关 API 路径定义在 `ui/mobile/src/constants/api.ts`:
```typescript
export const API_POSE_STATUS_PATH = '/api/v1/pose/status';
export const API_POSE_FRAMES_PATH = '/api/v1/pose/frames';
export const API_POSE_ZONES_PATH = '/api/v1/pose/zones';
```

## 风险、边界与改进建议

### 潜在风险

1. **类型宽松性风险**:
   - 大量使用 `Record<string, unknown>` 和 `[key: string]: unknown` 索引签名
   - 可能导致运行时类型不匹配，失去 TypeScript 的类型安全优势
   - 建议：收紧类型定义，使用具体的接口替代 unknown

2. **ZoneConfig.bounds 类型不明确**:
   - `bounds` 字段为 `Record<string, unknown>`，不同几何类型的边界结构不同
   - 客户端需要额外的运行时验证
   - 建议：为 rectangle/circle/polygon 分别定义具体的 Bounds 接口

3. **时间戳格式不一致**:
   - `PoseStatus.timestamp` 使用 string 类型，但未明确格式（ISO 8601？Unix 时间戳？）
   - 建议：添加 JSDoc 注释明确格式要求

### 边界情况

1. **HistoricalFrames.frames 为空数组**:
   - 代码已处理：UI 应显示"无历史数据"状态

2. **ApiError.details 可能为任意类型**:
   - 服务端的错误详情结构可能变化
   - 建议：添加类型守卫函数进行运行时检查

3. **streaming 字段可选**:
   - `PoseStatus.streaming` 为可选字段
   - 服务启动初期可能无流式指标数据

### 改进建议

1. **类型细化**:
   ```typescript
   // 建议：为不同区域类型定义具体接口
   interface RectangleBounds { x: number; y: number; width: number; height: number; }
   interface CircleBounds { center_x: number; center_y: number; radius: number; }
   interface PolygonBounds { points: Array<{x: number; y: number}>; }
   
   type ZoneBounds = RectangleBounds | CircleBounds | PolygonBounds;
   ```

2. **添加 Zod 验证**:
   - 引入 Zod 或类似库进行运行时类型验证
   - 确保 API 响应符合预期结构

3. **标准化时间戳**:
   ```typescript
   // 建议使用 branded type
   type ISOTimestamp = string & { __brand: 'ISO8601' };
   ```

4. **ApiError 扩展**:
   - 添加 `retryable` 字段标识错误是否可重试
   - 添加 `requestId` 字段便于日志追踪
