# Research: ui/mobile/src/constants

## 1. 场景与职责

`ui/mobile/src/constants` 目录是 WiFi-DensePose Mobile 应用的核心常量定义模块，负责集中管理整个移动应用使用的基础配置参数。该模块采用单一职责原则，将不同类型的常量按功能域分离到独立的文件中。

### 1.1 业务场景

该目录服务于以下核心业务场景：

- **WiFi CSI 感知数据可视化**：通过 WebSocket 实时接收 ESP32 或其他 WiFi 设备上传的 CSI (Channel State Information) 数据，展示人体姿态、生命体征等信息
- **离线模拟模式**：当无法连接到真实的 sensing server 时，提供基于数学模型的数据模拟功能
- **移动设备适配**：针对 iOS/Android 平台的 RSSI 扫描、服务器连接管理等功能

### 1.2 模块职责

| 文件 | 职责 |
|------|------|
| `api.ts` | 定义 REST API 端点路径常量，统一后端接口地址管理 |
| `websocket.ts` | 定义 WebSocket 连接参数，包括路径、重连策略 |
| `simulation.ts` | 定义数据模拟引擎的物理参数和算法阈值 |

---

## 2. 功能点目的

### 2.1 API 路径常量 (`api.ts`)

**设计目的**：
- 集中管理所有后端 API 端点，避免硬编码分散在业务代码中
- 提供统一的 API 版本控制（当前为 v1）
- 支持快速切换环境（开发/测试/生产）

**功能点**：

| 常量 | 路径 | 用途 |
|------|------|------|
| `API_ROOT` | `/api/v1` | API 根路径前缀 |
| `API_POSE_STATUS_PATH` | `/api/v1/pose/status` | 获取姿态检测服务状态 |
| `API_POSE_FRAMES_PATH` | `/api/v1/pose/frames` | 获取历史感知帧数据 |
| `API_POSE_ZONES_PATH` | `/api/v1/pose/zones` | 获取检测区域配置 |
| `API_POSE_CURRENT_PATH` | `/api/v1/pose/current` | 获取当前姿态数据 |
| `API_STREAM_STATUS_PATH` | `/api/v1/stream/status` | 获取流服务状态 |
| `API_STREAM_POSE_PATH` | `/api/v1/stream/pose` | WebSocket 流端点（HTTP 升级前） |
| `API_MAT_EVENTS_PATH` | `/api/v1/mat/events` | MAT (Mass Casualty Triage) 事件 |
| `API_HEALTH_PATH` | `/health` | 基础健康检查 |
| `API_HEALTH_SYSTEM_PATH` | `/health/health` | 系统健康详情 |
| `API_HEALTH_READY_PATH` | `/health/ready` | 就绪探针（K8s 风格） |
| `API_HEALTH_LIVE_PATH` | `/health/live` | 存活探针（K8s 风格） |

### 2.2 WebSocket 常量 (`websocket.ts`)

**设计目的**：
- 管理 WebSocket 连接的生命周期和重连策略
- 提供指数退避重连机制，避免服务器过载
- 设置最大重连尝试次数，防止无限重连

**功能点**：

| 常量 | 值 | 用途 |
|------|-----|------|
| `WS_PATH` | `/api/v1/stream/pose` | WebSocket 端点路径 |
| `RECONNECT_DELAYS` | `[1000, 2000, 4000, 8000, 16000]` | 重连延迟数组（毫秒），指数退避策略 |
| `MAX_RECONNECT_ATTEMPTS` | `10` | 最大重连尝试次数 |

### 2.3 模拟数据常量 (`simulation.ts`)

**设计目的**：
- 为离线模式提供逼真的 CSI 数据模拟
- 基于物理模型生成 RSSI、方差、运动频带等特征
- 模拟呼吸和心率的生命体征数据

**功能点分类**：

#### 2.3.1 时间参数
| 常量 | 值 | 用途 |
|------|-----|------|
| `SIMULATION_TICK_INTERVAL_MS` | `500` | 模拟数据生成间隔（毫秒），即 2 FPS |
| `SIMULATION_GRID_SIZE` | `20` | 信号场网格大小（20x20） |

#### 2.3.2 RSSI 模拟参数
| 常量 | 值 | 用途 |
|------|-----|------|
| `RSSI_BASE_DBM` | `-45` | RSSI 基准值（dBm） |
| `RSSI_AMPLITUDE_DBM` | `3` | RSSI 波动幅度（dBm） |

#### 2.3.3 方差模拟参数
| 常量 | 值 | 用途 |
|------|-----|------|
| `VARIANCE_BASE` | `1.5` | 方差基准值 |
| `VARIANCE_AMPLITUDE` | `1.0` | 方差波动幅度 |

#### 2.3.4 频带功率参数
| 常量 | 值 | 用途 |
|------|-----|------|
| `MOTION_BAND_MIN` | `0.05` | 运动频带最小功率 |
| `MOTION_BAND_AMPLITUDE` | `0.15` | 运动频带波动幅度 |
| `BREATHING_BAND_MIN` | `0.03` | 呼吸频带最小功率 |
| `BREATHING_BAND_AMPLITUDE` | `0.08` | 呼吸频带波动幅度 |

#### 2.3.5 信号检测阈值
| 常量 | 值 | 用途 |
|------|-----|------|
| `SIGNAL_FIELD_PRESENCE_LEVEL` | `0.8` | 存在检测阈值，方差超过此值判定为有人 |

#### 2.3.6 生命体征范围
| 常量 | 值 | 用途 |
|------|-----|------|
| `BREATHING_BPM_MIN` | `12` | 呼吸频率下限（次/分钟） |
| `BREATHING_BPM_MAX` | `24` | 呼吸频率上限（次/分钟） |
| `HEART_BPM_MIN` | `58` | 心率下限（次/分钟） |
| `HEART_BPM_MAX` | `96` | 心率上限（次/分钟） |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 WebSocket 连接与重连流程

```
用户输入服务器 URL
       ↓
wsService.connect(url) 被调用
       ↓
  URL 为空? 
   ↓ 是              ↓ 否
启动模拟模式    尝试 WebSocket 连接
   ↓                  ↓
生成模拟数据    连接成功?
   ↓             ↓ 是    ↓ 否 (onclose)
通知监听器    停止模拟   检查重连次数
                  ↓      ↓
             正常接收   超过 MAX_RECONNECT_ATTEMPTS?
              数据        ↓ 是      ↓ 否
                       启动模拟   按 RECONNECT_DELAYS
                        模式      延迟后重连
```

**关键代码路径**：
- `ws.service.ts:19-76` - `connect()` 方法
- `ws.service.ts:115-134` - `scheduleReconnect()` 方法
- `ws.service.ts:137-148` - `startSimulation()` 方法

#### 3.1.2 模拟数据生成流程

```
时间戳 t = Date.now() / 1000
       ↓
计算基础 RSSI: RSSI_BASE_DBM + sin(t * 0.5) * RSSI_AMPLITUDE_DBM
       ↓
计算方差: VARIANCE_BASE + sin(t * 0.1) * VARIANCE_AMPLITUDE
       ↓
计算运动频带: MOTION_BAND_MIN + |sin(t * 0.3)| * MOTION_BAND_AMPLITUDE
       ↓
计算呼吸频带: BREATHING_BAND_MIN + |sin(t * 0.05)| * BREATHING_BAND_AMPLITUDE
       ↓
判定存在性: variance > SIGNAL_FIELD_PRESENCE_LEVEL
       ↓
生成 20x20 信号场网格（使用高斯分布模拟人体位置）
       ↓
计算生命体征: 呼吸频率、心率（在 MIN-MAX 范围内正弦波动）
       ↓
组装 SensingFrame 对象返回
```

**关键代码路径**：
- `simulation.service.ts:30-108` - `generateSimulatedData()` 函数
- `simulation.service.ts:20-24` - 高斯分布计算

### 3.2 数据结构

#### 3.2.1 SensingFrame 接口

```typescript
interface SensingFrame {
  type: string;              // 'sensing_update'
  timestamp: number;         // 毫秒时间戳
  source: string;            // 'simulated' | 'esp32' | ...
  tick: number;              // 帧序号
  nodes: SensingNode[];      // 感知节点数据
  features: FeatureSet;      // 特征集合
  classification: Classification;  // 分类结果
  signal_field: SignalField; // 信号场数据
  vital_signs?: VitalsData;  // 生命体征
  estimated_persons?: number; // 估计人数
}
```

#### 3.2.2 ConnectionStatus 类型

```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

### 3.3 协议与通信

#### 3.3.1 WebSocket 协议

- **协议版本**: 标准 WebSocket (RFC 6455)
- **消息格式**: JSON 文本帧
- **连接端点**: `ws://{host}/ws/sensing` 或 `wss://{host}/ws/sensing`
- **心跳机制**: 无显式心跳，依赖 TCP keepalive

#### 3.3.2 REST API 协议

- **传输协议**: HTTP/1.1 或 HTTP/2
- **数据格式**: JSON
- **内容类型**: `application/json`
- **超时设置**: 5000ms（见 `api.service.ts:11`）

### 3.4 重连策略算法

```typescript
// 指数退避 + 上限截断
const delay = RECONNECT_DELAYS[Math.min(reconnectAttempt, RECONNECT_DELAYS.length - 1)];
// reconnectAttempt: 0 → 1000ms, 1 → 2000ms, 2 → 4000ms, 3 → 8000ms, 4+ → 16000ms
```

---

## 4. 关键代码路径与文件引用

### 4.1 常量定义文件

| 文件 | 行数 | 导出常量数 |
|------|------|-----------|
| `/home/sansha/Github/RuView/ui/mobile/src/constants/api.ts` | 14 | 12 |
| `/home/sansha/Github/RuView/ui/mobile/src/constants/websocket.ts` | 3 | 3 |
| `/home/sansha/Github/RuView/ui/mobile/src/constants/simulation.ts` | 20 | 16 |

### 4.2 调用方文件

#### 4.2.1 服务层调用

| 调用方 | 导入的常量 | 用途 |
|--------|-----------|------|
| `services/ws.service.ts:1` | `SIMULATION_TICK_INTERVAL_MS` | 控制模拟数据生成频率 |
| `services/ws.service.ts:2` | `MAX_RECONNECT_ATTEMPTS`, `RECONNECT_DELAYS`, `WS_PATH` | WebSocket 重连策略 |
| `services/simulation.service.ts:1-17` | 全部 simulation 常量 | 生成模拟数据 |
| `services/api.service.ts:2` | `API_POSE_FRAMES_PATH`, `API_POSE_STATUS_PATH`, `API_POSE_ZONES_PATH` | REST API 调用 |

#### 4.2.2 UI 层调用

| 调用方 | 导入的常量 | 用途 |
|--------|-----------|------|
| `screens/SettingsScreen/index.tsx:7` | `WS_PATH` | 显示当前 WebSocket 路径 |

### 4.3 测试覆盖

| 测试文件 | 测试内容 | 覆盖常量 |
|----------|----------|----------|
| `__tests__/services/ws.service.test.ts` | WebSocket 连接、重连、模拟模式 | `RECONNECT_DELAYS`, `MAX_RECONNECT_ATTEMPTS` |
| `__tests__/services/simulation.service.test.ts` | 模拟数据生成验证 | `SIMULATION_GRID_SIZE`, `SIMULATION_TICK_INTERVAL_MS` |
| `__tests__/services/api.service.test.ts` | API 请求、重试、错误处理 | `API_POSE_*_PATH`（间接） |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
constants/
    ├── api.ts ───────┐
    │                 ├──→ services/api.service.ts
    │                 └──→ screens/SettingsScreen/index.tsx (间接)
    │
    ├── websocket.ts ─┐
    │                 ├──→ services/ws.service.ts
    │                 └──→ screens/SettingsScreen/index.tsx
    │
    └── simulation.ts ───→ services/simulation.service.ts
                              └──→ services/ws.service.ts
```

### 5.2 外部依赖

#### 5.2.1 后端服务 (Rust Sensing Server)

| 常量 | 对应后端端点 | 后端文件 |
|------|-------------|----------|
| `API_POSE_STATUS_PATH` | `GET /api/v1/pose/status` | `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs` |
| `API_POSE_CURRENT_PATH` | `GET /api/v1/pose/current` | 同上 (line 4753) |
| `API_STREAM_POSE_PATH` | `GET /api/v1/stream/pose` | 同上 (line 4758) |
| `WS_PATH` | `/ws/sensing` | 同上 (line 4760) |

#### 5.2.2 类型定义

| 常量文件 | 关联类型文件 |
|----------|-------------|
| `api.ts` | `types/api.ts` - `PoseStatus`, `ZoneConfig`, `HistoricalFrames`, `ApiError` |
| `websocket.ts` | `types/sensing.ts` - `ConnectionStatus`, `SensingFrame` |
| `simulation.ts` | `types/sensing.ts` - `SensingFrame`, `FeatureSet`, `Classification` |

### 5.3 构建配置

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

路径别名 `@/constants/*` 映射到 `./src/constants/*`。

---

## 6. 风险、边界与改进建议

### 6.1 风险点

#### 6.1.1 API 路径不一致风险

**问题**：`websocket.ts` 中定义的 `WS_PATH = '/api/v1/stream/pose'` 与实际 WebSocket 连接使用的路径 `/ws/sensing` 不一致。

**证据**：
```typescript
// websocket.ts
export const WS_PATH = '/api/v1/stream/pose';  // 仅用于显示

// ws.service.ts:104
return `${proto}//${parsed.host}/ws/sensing`;  // 实际连接路径
```

**影响**：用户在 SettingsScreen 看到的 WebSocket 路径与实际连接路径不符，造成困惑。

#### 6.1.2 重连延迟上限风险

**问题**：`RECONNECT_DELAYS` 数组只有 5 个元素，最大延迟为 16 秒。在弱网环境下，固定 16 秒间隔可能导致重连风暴。

#### 6.1.3 模拟参数硬编码风险

**问题**：所有模拟参数均为硬编码常量，无法根据设备性能或用户偏好动态调整。

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| 重连次数达到 `MAX_RECONNECT_ATTEMPTS` (10次) | 切换到模拟模式 | 用户无法感知已切换到模拟模式 |
| `SIMULATION_TICK_INTERVAL_MS` (500ms) | 固定 2 FPS | 高刷新率设备上动画不流畅 |
| `SIGNAL_FIELD_PRESENCE_LEVEL` (0.8) | 固定阈值 | 不同环境下检测灵敏度不可调 |
| 网格大小 `SIMULATION_GRID_SIZE` (20) | 固定 20x20 | 内存受限设备上可能占用过多资源 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **统一 WebSocket 路径**
   ```typescript
   // 建议修改 websocket.ts
   export const WS_PATH = '/ws/sensing';  // 与实际路径一致
   ```

2. **添加环境变量支持**
   ```typescript
   // api.ts
   export const API_ROOT = process.env.API_ROOT || '/api/v1';
   ```

3. **增加重连延迟抖动**
   ```typescript
   // 添加随机抖动避免重连风暴
   const jitter = Math.random() * 1000;
   const delay = RECONNECT_DELAYS[...] + jitter;
   ```

#### 6.3.2 中期改进

1. **配置外部化**
   - 将模拟参数移至 JSON 配置文件
   - 支持运行时热更新

2. **自适应模拟频率**
   ```typescript
   // 根据设备性能动态调整
   const SIMULATION_TICK_INTERVAL_MS = isLowEndDevice ? 500 : 100;
   ```

3. **API 路径版本协商**
   ```typescript
   // 支持多版本 API
   export const API_VERSION = 'v1';
   export const API_ROOT = `/api/${API_VERSION}`;
   ```

#### 6.3.3 长期改进

1. **类型安全增强**
   ```typescript
   // 使用模板字面量类型确保路径格式
   type ApiPath = `/api/v1/${string}`;
   export const API_POSE_STATUS_PATH: ApiPath = '/api/v1/pose/status';
   ```

2. **常量文档自动生成**
   - 使用 TypeScript 编译器 API 提取常量定义
   - 自动生成 API 文档

3. **运行时验证**
   ```typescript
   // 添加 Zod 验证
   import { z } from 'zod';
   const SimulationConfigSchema = z.object({
     SIMULATION_TICK_INTERVAL_MS: z.number().min(100).max(5000),
     // ...
   });
   ```

### 6.4 测试建议

1. **增加边界测试**
   - 测试 `MAX_RECONNECT_ATTEMPTS` 边界
   - 测试 `RECONNECT_DELAYS` 数组越界情况

2. **增加集成测试**
   - 验证常量与后端 API 的兼容性
   - 测试模拟数据物理合理性

3. **增加性能测试**
   - 测试不同 `SIMULATION_GRID_SIZE` 下的渲染性能
   - 测试高频重连场景下的内存泄漏

---

## 附录：文件引用索引

### A.1 源代码文件

- `/home/sansha/Github/RuView/ui/mobile/src/constants/api.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/constants/websocket.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/constants/simulation.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/services/ws.service.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/services/api.service.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/services/simulation.service.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/screens/SettingsScreen/index.tsx`
- `/home/sansha/Github/RuView/ui/mobile/src/stores/poseStore.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/hooks/usePoseStream.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/types/sensing.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/types/api.ts`

### A.2 测试文件

- `/home/sansha/Github/RuView/ui/mobile/src/__tests__/services/ws.service.test.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/__tests__/services/api.service.test.ts`
- `/home/sansha/Github/RuView/ui/mobile/src/__tests__/services/simulation.service.test.ts`

### A.3 后端关联文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs`
