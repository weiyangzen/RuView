# types.ts 深度研究文档

## 场景与职责

`types.ts` 是 RuView Desktop 应用的核心类型定义文件，作为前端 TypeScript 代码与 Rust 后端之间的类型契约。它定义了完整的领域模型，确保前后端数据结构的类型安全一致性：

1. **领域模型定义**：定义 ESP32 节点、固件、OTA、WASM 模块等核心实体
2. **前后端类型契约**：与 Rust 结构体保持同步，确保 IPC 通信类型安全
3. **状态枚举定义**：定义健康状态、发现方法、芯片类型等枚举值
4. **接口复用基础**：为 React 组件、Hooks 和工具函数提供类型基础

该文件是项目中最重要的类型定义文件，被几乎所有 UI 模块依赖。

## 功能点目的

### 1. 节点发现与注册类型
- **目的**：定义 ESP32 节点的完整数据模型
- **核心类型**：`Node`, `HealthStatus`, `DiscoveryMethod`, `MeshRole`, `Chip`
- **用途**：节点发现、状态监控、网格管理

### 2. 固件烧录类型
- **目的**：定义固件烧录过程的进度和状态跟踪
- **核心类型**：`FlashPhase`, `FlashProgress`, `FlashSession`, `FlashResult`
- **用途**：串口固件烧录 UI 状态管理

### 3. OTA 升级类型
- **目的**：定义空中升级的配置和状态
- **核心类型**：`OtaStrategy`, `BatchNodeState`, `BatchOtaSession`, `OtaResult`
- **用途**：批量 OTA 升级管理和进度跟踪

### 4. WASM 模块类型
- **目的**：定义边缘计算模块的运行时状态
- **核心类型**：`WasmModule`, `WasmModuleState`
- **用途**：WebAssembly 边缘模块管理

### 5. 感知服务类型
- **目的**：定义感知服务器的配置和状态
- **核心类型**：`ServerConfig`, `ServerStatus`, `SensingUpdate`
- **用途**：CSI 数据收集服务管理

### 6. 串口与设置类型
- **目的**：定义串口设备和应用设置
- **核心类型**：`SerialPort`, `AppSettings`
- **用途**：设备连接和应用配置

## 具体技术实现

### 核心类型别名

```typescript
// MAC 地址类型别名，增强代码可读性
export type MacAddress = string; // "AA:BB:CC:DD:EE:FF"

// 健康状态联合类型
export type HealthStatus = "online" | "offline" | "degraded" | "unknown";

// 发现方法
export type DiscoveryMethod = "mdns" | "udp_probe" | "http_sweep" | "manual";

// 网格角色
export type MeshRole = "coordinator" | "node" | "aggregator";

// 芯片类型
export type Chip = "esp32" | "esp32s2" | "esp32s3" | "esp32c6";
```

### 节点数据结构

```typescript
export interface Node {
  ip: string;                    // IP 地址
  mac: MacAddress | null;        // MAC 地址（唯一标识）
  hostname: string | null;       // 主机名
  node_id: number;               // 节点 ID
  firmware_version: string | null; // 固件版本
  tdm_slot: number | null;       // TDM 时隙
  tdm_total: number | null;      // TDM 总时隙数
  edge_tier: number | null;      // 边缘层级
  uptime_secs: number | null;    // 运行时间（秒）
  discovery_method: DiscoveryMethod; // 发现方式
  last_seen: string;             // ISO 8601 最后在线时间
  health: HealthStatus;          // 健康状态
  chip: Chip;                    // 芯片类型
  mesh_role: MeshRole;           // 网格角色
  capabilities: NodeCapabilities | null; // 能力标志
  friendly_name: string | null;  // 友好名称
  notes: string | null;          // 备注
}

export interface NodeCapabilities {
  wasm: boolean;  // 支持 WASM 模块
  ota: boolean;   // 支持 OTA 升级
  csi: boolean;   // 支持 CSI 数据采集
}
```

### 固件烧录类型

```typescript
export type FlashPhase =
  | "connecting"   // 连接设备
  | "erasing"      // 擦除闪存
  | "writing"      // 写入固件
  | "verifying"    // 验证数据
  | "done"         // 完成
  | "error";       // 错误

export interface FlashProgress {
  phase: FlashPhase;
  progress_pct: number;   // 0.0 - 100.0
  bytes_written: number;
  bytes_total: number;
  speed_bps: number;      // 写入速度（字节/秒）
}

export interface FlashSession {
  port: string;           // 串口（如 "/dev/ttyUSB0"）
  firmware: FirmwareBinary;
  chip: Chip;
  baud: number;           // 波特率
  progress: FlashProgress | null;
  started_at: string | null;
  finished_at: string | null;
  error: string | null;
}
```

### OTA 升级类型

```typescript
export type OtaStrategy = "sequential" | "tdm_safe" | "parallel";
// sequential: 顺序升级
// tdm_safe: 考虑 TDM 时隙的安全升级
// parallel: 并行升级

export type BatchNodeState =
  | "queued"      // 队列中
  | "uploading"   // 上传中
  | "rebooting"   // 重启中
  | "verifying"   // 验证中
  | "done"        // 完成
  | "failed"      // 失败
  | "skipped";    // 跳过

export interface BatchOtaSession {
  strategy: OtaStrategy;
  max_concurrent: number;      // 最大并发数
  batch_delay_secs: number;    // 批次间隔
  fail_fast: boolean;          // 快速失败
  nodes: OtaSession[];
  started_at: string | null;
  finished_at: string | null;
}
```

### WASM 模块类型

```typescript
export type WasmModuleState = "running" | "stopped" | "error" | "loading";

export interface WasmModule {
  module_id: string;
  name: string;
  size_bytes: number;
  state: WasmModuleState;
  node_ip: string;           // 运行的节点
  loaded_at: string | null;
  error: string | null;
  memory_used_kb: number | null;
  cpu_usage_pct: number | null;
  exec_count: number | null; // 执行次数
}
```

### 感知服务类型

```typescript
export type DataSource = "auto" | "wifi" | "esp32" | "simulate";

export interface ServerConfig {
  http_port: number;
  ws_port: number;      // WebSocket 端口
  udp_port: number;     // UDP 数据端口
  static_dir: string | null;
  model_dir: string | null;
  log_level: string;
  source: DataSource;
}

export interface SensingUpdate {
  timestamp: string;
  node_id: number;
  subcarrier_count: number;  // WiFi 子载波数量
  rssi: number;              // 信号强度
  activity: string | null;   // 检测到的活动
  confidence: number | null; // 置信度
}
```

### 串口设备类型

```typescript
export interface SerialPort {
  name: string;          // 如 "COM3" 或 "/dev/ttyUSB0"
  description: string;   // 如 "Silicon Labs CP210x"
  chip: Chip | null;     // 检测到的芯片类型
  manufacturer: string | null;
  vid: number | null;    // USB Vendor ID
  pid: number | null;    // USB Product ID
}
```

### 应用设置类型

```typescript
export interface AppSettings {
  server_http_port: number;
  server_ws_port: number;
  server_udp_port: number;
  bind_address: string;
  ui_path: string;
  ota_psk: string;              // OTA 预共享密钥
  auto_discover: boolean;       // 自动发现
  discover_interval_ms: number; // 发现间隔
  theme: "dark" | "light";
}
```

## 关键代码路径与文件引用

### 使用该类型的文件

| 文件路径 | 使用的类型 |
|----------|-----------|
| `App.tsx` | `Node`（通过 `discover_nodes` 返回） |
| `pages/Dashboard.tsx` | `HealthStatus`, `DiscoveredNode` |
| `pages/Nodes.tsx` | `Node` |
| `hooks/useNodes.ts` | `Node` |
| `components/StatusBadge.tsx` | `HealthStatus` |
| `pages/FlashFirmware.tsx` | `FlashPhase`, `FlashProgress`, `Chip` |
| `pages/OtaUpdate.tsx` | `OtaStrategy`, `BatchNodeState` |
| `pages/EdgeModules.tsx` | `WasmModule`, `WasmModuleState` |
| `pages/Sensing.tsx` | `ServerConfig`, `ServerStatus` |
| `pages/Settings.tsx` | `AppSettings` |

### 后端对应结构

| TypeScript 类型 | Rust 对应结构 | 后端文件 |
|-----------------|---------------|----------|
| `Node` | `DiscoveredNode` | `src/domain/node.rs` |
| `HealthStatus` | `HealthStatus` | `src/domain/node.rs` |
| `FlashProgress` | `FlashProgress` | `src/commands/flash.rs` |
| `ServerConfig` | `ServerConfig` | `src/commands/server.rs` |
| `SerialPort` | `SerialPortInfo` | `src/commands/discovery.rs` |

## 依赖与外部交互

### 类型系统依赖

- **TypeScript 5.5+**：使用现代类型特性
- **严格模式**：在 `tsconfig.json` 中启用 `strict: true`

### 序列化约定

| TypeScript | JSON/Rust | 说明 |
|------------|-----------|------|
| `snake_case` | `snake_case` | 字段命名保持一致 |
| `ISO 8601` | `RFC 3339` | 时间戳格式 |
| `null` | `Option<T>` | 可选字段映射 |
| 联合类型 | 枚举 | 状态值映射 |

### 与 Rust 的类型映射

```rust
// Rust 端示例（src/domain/node.rs）
#[derive(Debug, Clone, Serialize)]
pub struct DiscoveredNode {
    pub ip: String,
    pub mac: Option<String>,
    pub health: HealthStatus,
    // ...
}

#[derive(Debug, Clone, Serialize)]
pub enum HealthStatus {
    Online,
    Offline,
    Degraded,
    Unknown,
}
```

通过 `serde` 的序列化，Rust 枚举自动映射为 TypeScript 联合类型字符串。

## 风险、边界与改进建议

### 当前风险

1. **类型漂移风险**：前端类型与 Rust 结构体可能不同步
2. **无运行时验证**：TypeScript 类型只在编译时检查
3. **字符串枚举**：状态值使用字符串而非常量，易出错
4. **时间戳精度**：ISO 8601 字符串 vs Unix 时间戳的选择

### 边界情况

1. **MAC 地址格式**：期望 "AA:BB:CC:DD:EE:FF"，但后端可能返回不同格式
2. **空值处理**：大量字段标记为 `| null`，需要空值检查
3. **枚举扩展**：新增枚举值会导致前端类型不匹配
4. **大数字**：`node_id` 使用 number，但 Rust 可能是 u64

### 改进建议

1. **生成类型定义**：
   ```bash
   # 使用 ts-rs 从 Rust 生成 TypeScript 类型
   cargo install ts-rs
   # 在 Rust 结构体上添加 #[derive(TS)]
   ```

2. **添加运行时验证**：
   ```typescript
   import { z } from "zod";
   
   const NodeSchema = z.object({
     ip: z.string().ip(),
     mac: z.string().regex(/^([0-9A-F]{2}:){5}[0-9A-F]{2}$/i).nullable(),
     health: z.enum(["online", "offline", "degraded", "unknown"]),
     // ...
   });
   
   export type Node = z.infer<typeof NodeSchema>;
   ```

3. **常量定义**：
   ```typescript
   export const HEALTH_STATUS = {
     ONLINE: "online",
     OFFLINE: "offline",
     DEGRADED: "degraded",
     UNKNOWN: "unknown",
   } as const;
   
   export type HealthStatus = typeof HEALTH_STATUS[keyof typeof HEALTH_STATUS];
   ```

4. **品牌类型增强**：
   ```typescript
   type Brand<K, T> = K & { __brand: T };
   export type MacAddress = Brand<string, "MacAddress">;
   
   // 使用时需要验证
   export function createMacAddress(input: string): MacAddress {
     if (!isValidMac(input)) throw new Error("Invalid MAC");
     return input as MacAddress;
   }
   ```

5. **文档注释**：
   ```typescript
   /**
    * ESP32 节点完整信息
    * @see src/domain/node.rs 后端定义
    */
   export interface Node {
     // ...
   }
   ```

6. **分模块组织**：
   ```
   types/
   ├── index.ts      # 统一导出
   ├── node.ts       # 节点相关
   ├── flash.ts      # 固件烧录
   ├── ota.ts        # OTA 升级
   ├── wasm.ts       # WASM 模块
   ├── server.ts     # 感知服务
   └── settings.ts   # 应用设置
   ```
