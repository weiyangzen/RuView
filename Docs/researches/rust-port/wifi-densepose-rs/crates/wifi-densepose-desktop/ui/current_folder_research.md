# RuView Desktop UI 研究文档

## 1. 场景与职责

### 1.1 项目定位
`wifi-densepose-desktop/ui` 是 RuView WiFi DensePose 系统的桌面端前端实现，基于 Tauri v2 框架构建。它是一个 React + TypeScript 单页应用（SPA），作为 Rust 后端的用户界面层，专门用于管理 ESP32 CSI（Channel State Information）节点网络。

### 1.2 核心职责
- **节点发现与管理**: 通过 mDNS 和 UDP 广播发现网络中的 ESP32 设备，展示节点状态、固件版本、硬件信息等
- **固件烧录**: 通过串口连接 ESP32 设备，执行固件二进制文件的烧录（Flash）操作
- **OTA 更新**: 支持单节点和批量节点的无线固件更新，提供多种更新策略（顺序、TDM安全、并行）
- **WASM 边缘模块管理**: 部署和管理运行在 ESP32 上的 WebAssembly 边缘计算模块
- **感知服务器控制**: 启动/停止感知服务器，通过 WebSocket 实时接收 CSI 数据流
- **Mesh 网络可视化**: 以力导向图形式展示 ESP32 Mesh 网络拓扑结构

### 1.3 应用场景
- **智能家居/建筑**: 部署 WiFi 感知网络进行人体存在检测、姿态识别
- **医疗健康监测**: 非接触式生命体征监测（呼吸、心率）
- **安防监控**: 入侵检测、周界防护、异常行为识别
- **工业物联网**: 设备状态监测、人员定位、安全预警

---

## 2. 功能点目的

### 2.1 Dashboard（仪表板）
**文件**: `src/pages/Dashboard.tsx` (355行)

- **系统概览**: 展示总节点数、在线节点数、离线节点数、服务器运行状态
- **快速操作**: 提供跳转到固件烧录、OTA更新、WASM模块管理的快捷入口
- **节点卡片**: 以卡片形式展示已发现节点的关键信息（IP、MAC、固件版本、健康状态）
- **实时扫描**: 支持手动触发网络扫描发现新节点

### 2.2 Nodes（节点列表）
**文件**: `src/pages/Nodes.tsx` (286行)

- **节点表格**: 以表格形式展示所有发现的节点，支持展开查看详细信息
- **健康状态**: 使用颜色编码展示节点在线/离线/降级/未知状态
- **自动轮询**: 每10秒自动刷新节点状态
- **详细信息**: 展开后显示主机名、Mesh角色、TDM时隙、边缘层级、运行时间、能力标识等

### 2.3 Network Discovery（网络发现）
**文件**: `src/pages/NetworkDiscovery.tsx` (1264行)

- **三标签页设计**:
  - **网络发现**: mDNS/UDP扫描发现WiFi节点，支持搜索过滤、在线筛选、扫描时长配置
  - **串口扫描**: 列出系统串口，检测ESP32兼容设备（CP2102/CH340/FTDI），支持WiFi配置和跳转到烧录
  - **手动添加**: 允许手动输入IP和MAC地址添加节点
- **WiFi配置弹窗**: 通过串口向ESP32发送WiFi凭证（SSID/Password）
- **节点详情弹窗**: 点击节点卡片展示完整信息

### 2.4 Flash Firmware（固件烧录）
**文件**: `src/pages/FlashFirmware.tsx` (415行)

- **三步向导**: 
  1. 选择串口（自动检测ESP32兼容端口）
  2. 选择固件文件（.bin）、芯片类型（ESP32/ESP32-S3/ESP32-C3）、波特率
  3. 执行烧录，显示实时进度
- **进度监听**: 通过 Tauri Event 监听 `flash-progress` 事件，展示烧录阶段（连接/擦除/写入/验证）和进度百分比
- **结果反馈**: 烧录成功/失败的状态提示

### 2.5 OTA Update（无线更新）
**文件**: `src/pages/OtaUpdate.tsx` (594行)

- **双模式支持**:
  - **单节点模式**: 选择单个目标节点进行更新
  - **批量模式**: 多选节点，支持全选/取消全选，显示选择计数
- **更新策略**: Sequential（顺序）、TDM-Safe（TDM安全）、Parallel（并行）
- **安全配置**: 支持预共享密钥（PSK）输入
- **进度追踪**: 批量更新时实时显示每个节点的状态（队列中/上传中/重启中/验证中/完成/失败）
- **结果汇总**: 显示成功/失败数量和耗时

### 2.6 Edge Modules（边缘模块）
**文件**: `src/pages/EdgeModules.tsx` (1000+行)

- **已部署模块**: 列出目标节点上运行的WASM模块，支持启动/停止/卸载/重启操作
- **模块库**: 内置67个预定义模块的分类浏览（核心、医疗、安防、建筑自动化、零售分析、工业、研究等）
- **模块详情**: 展示模块描述、内存需求、支持的芯片、导出函数、依赖关系、更新日志
- **统计信息**: WASM运行时内存使用、执行次数、错误计数
- **模块上传**: 支持从本地文件系统上传自定义 .wasm 模块

### 2.7 Sensing（感知监控）
**文件**: `src/pages/Sensing.tsx` (748行)

- **服务器控制**: 启动/停止感知服务器，选择数据源（模拟/ESP32真实数据/WiFi RSSI/自动检测）
- **日志查看器**: 实时显示CSI接收器、分类器、生命体征检测的日志流（最多200条），支持暂停/清除
- **活动 feed**: 展示最近的感知活动（节点ID、子载波数、RSSI、活动类型、置信度）
- **WebSocket连接**: 自动连接感知服务器的WebSocket端点，断线自动重连（3秒间隔）

### 2.8 Mesh View（Mesh拓扑）
**文件**: `src/pages/MeshView.tsx` (703行)

- **力导向图**: 使用Canvas渲染节点间的物理连接关系
- **物理模拟**: 库仑斥力 + 弹簧引力的力导向布局算法，支持阻尼和边界约束
- **交互**: 点击节点选中，显示详细信息卡片
- **视觉编码**: 节点大小表示角色（协调器更大），颜色表示健康状态，连线透明度表示连接强度
- **统计条**: 显示在线节点数、时钟漂移、TDM周期

### 2.9 Settings（设置）
**文件**: `src/pages/Settings.tsx` (276行)

- **感知服务器配置**: HTTP端口、WebSocket端口、UDP端口、绑定地址、静态文件路径
- **安全配置**: OTA预共享密钥（PSK）输入，支持显示/隐藏
- **发现配置**: 自动发现开关、扫描间隔（1-120秒）
- **持久化**: 设置保存到Rust后端，应用重启后恢复

---

## 3. 具体技术实现

### 3.1 技术栈

| 层级 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 框架 | Tauri | v2 | 桌面应用容器，提供Rust后端桥接 |
| 前端框架 | React | 18.3.1 | UI组件和状态管理 |
| 语言 | TypeScript | 5.5 | 类型安全开发 |
| 构建工具 | Vite | 6.0 | 开发服务器和打包 |
| UI样式 | CSS Variables | - | 设计系统令牌 |
| 图标 | Unicode/Inline SVG | - | 无需外部图标库 |

### 3.2 关键流程

#### 3.2.1 节点发现流程
```
UI (discover_nodes) 
  → Tauri Invoke 
    → Rust discovery::discover_nodes
      → mDNS browse (_ruview._udp.local.)
      → UDP broadcast (port 5006, beacon: "RUVIEW_DISCOVER")
      → Merge & deduplicate by MAC
      → Return Vec<DiscoveredNode>
  → UI update nodes state
```

**关键代码路径**:
- UI: `src/hooks/useNodes.ts:33-50` - `scan()` 函数调用 `invoke<Node[]>("discover_nodes")`
- Rust: `src/commands/discovery.rs:34-70` - 主发现逻辑
- Rust: `src/commands/discovery.rs:73-161` - mDNS发现
- Rust: `src/commands/discovery.rs:164-218` - UDP发现

#### 3.2.2 固件烧录流程
```
UI (FlashFirmware.tsx)
  → Select port → Select firmware (.bin) → Select chip/baud
  → invoke("flash_firmware", { port, firmwarePath, chip, baud })
    → Rust flash::flash_firmware
      → Spawn espflash process
      → Stream progress via Tauri Event
  → UI listen("flash-progress") 
    → Update progress state
    → Render progress bar
```

**关键代码路径**:
- UI: `src/pages/FlashFirmware.tsx:61-75` - `startFlash()` 函数
- UI: `src/pages/FlashFirmware.tsx:37-43` - WebSocket 进度监听
- Rust: `src/commands/flash.rs` - 固件烧录命令实现

#### 3.2.3 OTA更新流程
```
UI (OtaUpdate.tsx)
  → Mode selection (single/batch)
  → Discover nodes
  → Select target(s) + firmware + PSK
  → Single: invoke("ota_update", { nodeIp, firmwarePath, psk })
  → Batch: invoke("batch_ota_update", { nodeIps, firmwarePath, psk })
    → Rust ota::ota_update / batch_ota_update
      → HTTP POST firmware to ESP32 OTA endpoint
      → Track progress per node
  → UI update node states (queued → uploading → done/failed)
```

**关键代码路径**:
- UI: `src/pages/OtaUpdate.tsx:90-114` - 单节点OTA
- UI: `src/pages/OtaUpdate.tsx:116-155` - 批量OTA
- Rust: `src/commands/ota.rs` - OTA命令实现

#### 3.2.4 感知服务器控制流程
```
UI (Sensing.tsx / useServer.ts)
  → invoke("start_server", { config: { http_port, ws_port, source } })
    → Rust server::start_server
      → Find sensing-server binary
      → Spawn child process
      → Store PID in AppState
  → WebSocket connect to ws://127.0.0.1:{ws_port}/ws/sensing
    → Receive WsSensingUpdate messages
    → Parse and create LogEntry + Activity
  → invoke("stop_server")
    → Rust server::stop_server
      → SIGTERM → wait → SIGKILL if needed
```

**关键代码路径**:
- UI: `src/hooks/useServer.ts:48-64` - 启动服务器
- UI: `src/pages/Sensing.tsx:323-429` - WebSocket连接和消息处理
- Rust: `src/commands/server.rs:74-144` - 启动服务器
- Rust: `src/commands/server.rs:147-245` - 停止服务器

#### 3.2.5 WASM模块管理流程
```
UI (EdgeModules.tsx)
  → Select target node
  → Tab: deployed / library / stats
  → Deployed: invoke("wasm_list", { nodeIp })
    → Return Vec<WasmModule>
  → Upload: open dialog → invoke("wasm_upload", { nodeIp, wasmPath })
  → Control: invoke("wasm_control", { nodeIp, moduleId, action })
```

**关键代码路径**:
- UI: `src/pages/EdgeModules.tsx:634-648` - 获取模块列表
- UI: `src/pages/EdgeModules.tsx:680-710` - 上传模块
- UI: `src/pages/EdgeModules.tsx:713-734` - 控制模块（启动/停止/卸载）

### 3.3 数据结构

#### 3.3.1 核心类型定义 (`src/types.ts`)

```typescript
// 节点相关
interface Node {
  ip: string;
  mac: MacAddress | null;
  hostname: string | null;
  node_id: number;
  firmware_version: string | null;
  tdm_slot: number | null;
  tdm_total: number | null;
  edge_tier: number | null;
  uptime_secs: number | null;
  discovery_method: DiscoveryMethod; // "mdns" | "udp_probe" | "http_sweep" | "manual"
  last_seen: string; // ISO 8601
  health: HealthStatus; // "online" | "offline" | "degraded" | "unknown"
  chip: Chip; // "esp32" | "esp32s2" | "esp32s3" | "esp32c3" | "esp32c6"
  mesh_role: MeshRole; // "coordinator" | "node" | "aggregator"
  capabilities: NodeCapabilities | null; // { wasm, ota, csi }
  friendly_name: string | null;
  notes: string | null;
}

// 固件烧录
interface FlashProgress {
  phase: FlashPhase; // "connecting" | "erasing" | "writing" | "verifying" | "done" | "error"
  progress_pct: number;
  bytes_written: number;
  bytes_total: number;
  speed_bps: number;
}

// OTA更新
interface OtaResult {
  node_ip: string;
  success: boolean;
  previous_version: string | null;
  new_version: string | null;
  duration_ms: number;
  error: string | null;
}

// WASM模块
interface WasmModule {
  module_id: string;
  name: string;
  size_bytes: number;
  state: WasmModuleState; // "running" | "stopped" | "error" | "loading"
  node_ip: string;
  loaded_at: string | null;
  error: string | null;
  memory_used_kb: number | null;
  cpu_usage_pct: number | null;
  exec_count: number | null;
}

// 服务器配置
interface ServerConfig {
  http_port: number;
  ws_port: number;
  udp_port: number;
  static_dir: string | null;
  model_dir: string | null;
  log_level: string;
  source: DataSource; // "auto" | "wifi" | "esp32" | "simulate"
}

// 感知更新
interface SensingUpdate {
  timestamp: string;
  node_id: number;
  subcarrier_count: number;
  rssi: number;
  activity: string | null;
  confidence: number | null;
}
```

#### 3.3.2 WebSocket消息格式 (`src/pages/Sensing.tsx`)

```typescript
interface WsSensingUpdate {
  type: string;
  timestamp: number; // Unix timestamp
  source: string;
  tick: number;
  nodes: WsNodeInfo[];
  features: WsFeatures;
  classification: WsClassification;
  vital_signs?: WsVitalSigns;
  posture?: string;
  signal_quality_score?: number;
  quality_verdict?: string; // "Permit" | "PredictOnly" | "Recalibrate" | "Deny"
  bssid_count?: number;
  estimated_persons?: number;
}

interface WsNodeInfo {
  node_id: number;
  rssi_dbm: number;
  position: [number, number, number];
  amplitude: number[];
  subcarrier_count: number;
}

interface WsClassification {
  motion_level: string;
  presence: boolean;
  confidence: number;
}

interface WsFeatures {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  dominant_freq_hz: number;
  change_points: number;
  spectral_power: number;
}

interface WsVitalSigns {
  breathing_rate_hz?: number;
  heart_rate_bpm?: number;
  confidence?: number;
}
```

### 3.4 协议与命令

#### 3.4.1 Tauri Invoke 命令列表

| 命令 | 参数 | 返回值 | 用途 |
|------|------|--------|------|
| `discover_nodes` | `timeoutMs: number` | `Node[]` | 发现网络节点 |
| `list_serial_ports` | - | `SerialPortInfo[]` | 列出串口 |
| `configure_esp32_wifi` | `port, ssid, password` | `string` | 配置WiFi |
| `flash_firmware` | `port, firmwarePath, chip, baud` | - | 烧录固件 |
| `flash_progress` | - | `FlashProgress` | 获取烧录进度 |
| `ota_update` | `nodeIp, firmwarePath, psk` | `OtaResult` | 单节点OTA |
| `batch_ota_update` | `nodeIps, firmwarePath, psk` | `OtaResult[]` | 批量OTA |
| `wasm_list` | `nodeIp` | `WasmModule[]` | 列出WASM模块 |
| `wasm_upload` | `nodeIp, wasmPath` | `{ success, module_id, message }` | 上传模块 |
| `wasm_control` | `nodeIp, moduleId, action` | - | 控制模块 |
| `wasm_info` | `nodeIp, moduleId` | `ModuleDetail` | 模块详情 |
| `wasm_stats` | `nodeIp` | `WasmStats` | 运行时统计 |
| `check_wasm_support` | `nodeIp` | `WasmSupport` | 检查WASM支持 |
| `start_server` | `config: ServerConfig` | `ServerStartResult` | 启动服务器 |
| `stop_server` | - | - | 停止服务器 |
| `server_status` | - | `ServerStatusResponse` | 服务器状态 |
| `restart_server` | `config?` | `ServerStartResult` | 重启服务器 |
| `get_settings` | - | `AppSettings` | 获取设置 |
| `save_settings` | `settings: AppSettings` | - | 保存设置 |

#### 3.4.2 Tauri Event 监听

| 事件名 | 数据类型 | 用途 |
|--------|----------|------|
| `flash-progress` | `FlashProgress` | 固件烧录进度推送 |

#### 3.4.3 网络协议

**mDNS发现**:
- 服务类型: `_ruview._udp.local.`
- 属性解析: `chip`, `role`, `node_id`, `version`, `tdm_slot`, `tdm_total`, `edge_tier`, `uptime`, `wasm`, `ota`, `csi`, `name`

**UDP发现**:
- 端口: 5006
- 广播地址: `255.255.255.255:5006`
- 请求: `RUVIEW_DISCOVER`
- 响应格式: `RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>`

**WebSocket感知数据流**:
- URL: `ws://127.0.0.1:{ws_port}/ws/sensing`
- 消息格式: JSON (WsSensingUpdate)
- 重连策略: 断线后3秒自动重连

---

## 4. 关键代码路径与文件引用

### 4.1 入口与路由

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/main.tsx` | 10 | React应用入口，挂载到DOM |
| `src/App.tsx` | 359 | 主应用组件，侧边栏导航，页面路由，实时状态轮询 |
| `index.html` | 15 | HTML模板，加载Google Fonts |

### 4.2 页面组件

| 文件 | 行数 | 功能 |
|------|------|------|
| `src/pages/Dashboard.tsx` | 355 | 系统概览、统计卡片、快速操作、节点卡片网格 |
| `src/pages/Nodes.tsx` | 286 | 节点表格、展开详情、自动轮询 |
| `src/pages/NetworkDiscovery.tsx` | 1264 | 网络发现、串口扫描、WiFi配置、手动添加、节点详情弹窗 |
| `src/pages/FlashFirmware.tsx` | 415 | 三步烧录向导、进度条、结果反馈 |
| `src/pages/OtaUpdate.tsx` | 594 | 单/批量OTA、策略选择、进度追踪、结果汇总 |
| `src/pages/EdgeModules.tsx` | 1000+ | WASM模块管理、67个内置模块库、统计信息 |
| `src/pages/Sensing.tsx` | 748 | 服务器控制、日志查看器、活动feed、WebSocket连接 |
| `src/pages/MeshView.tsx` | 703 | Canvas力导向图、节点交互、详细信息卡片 |
| `src/pages/Settings.tsx` | 276 | 服务器配置、安全设置、发现配置 |

### 4.3 共享组件

| 文件 | 行数 | 功能 |
|------|------|------|
| `src/components/NodeCard.tsx` | 158 | 节点信息卡片组件 |
| `src/components/Sidebar.tsx` | 152 | 侧边栏导航（备用，实际使用App.tsx内联） |
| `src/components/StatusBadge.tsx` | 59 | 健康状态徽章（在线/离线/降级/未知） |

### 4.4 自定义Hooks

| 文件 | 行数 | 功能 |
|------|------|------|
| `src/hooks/useNodes.ts` | 91 | 节点数据获取、自动轮询、状态管理 |
| `src/hooks/useServer.ts` | 108 | 服务器状态管理、启动/停止控制 |

### 4.5 类型与样式

| 文件 | 行数 | 功能 |
|------|------|------|
| `src/types.ts` | 231 | TypeScript类型定义，与Rust领域模型对齐 |
| `src/design-system.css` | 532 | CSS设计系统（ADR-053），暗色主题、变量、动画 |
| `src/version.ts` | 2 | 应用版本号（0.4.4） |

### 4.6 配置文件

| 文件 | 用途 |
|------|------|
| `package.json` | npm依赖、脚本命令 |
| `vite.config.ts` | Vite构建配置，Tauri环境变量前缀 |
| `tsconfig.json` | TypeScript编译配置 |

---

## 5. 依赖与外部交互

### 5.1 npm依赖

**生产依赖**:
- `@tauri-apps/api` ^2.0.0 - Tauri前端API（invoke, event, dialog）
- `@tauri-apps/plugin-dialog` ^2.6.0 - 文件选择对话框
- `@tauri-apps/plugin-shell` ^2.3.5 - 系统shell操作
- `react` ^18.3.1 - UI框架
- `react-dom` ^18.3.1 - DOM渲染

**开发依赖**:
- `@vitejs/plugin-react` ^4.3.0 - Vite React插件
- `typescript` ^5.5.0 - 类型系统
- `vite` ^6.0.0 - 构建工具

### 5.2 Rust后端依赖

**Tauri相关**:
- `tauri` v2 - 桌面应用框架
- `tauri-build` v2 - 构建支持
- `tauri-plugin-shell` v2 - Shell命令
- `tauri-plugin-dialog` v2 - 对话框

**网络/发现**:
- `mdns-sd` 0.11 - mDNS服务发现
- `flume` 0.11 - 异步通道
- `tokio-serial` 5.4 - 串口通信
- `serialport` - 串口枚举和配置

**HTTP/OTA**:
- `reqwest` 0.12 - HTTP客户端
- `sha2` 0.10 - SHA256哈希
- `hmac` 0.12 - HMAC签名

**系统**:
- `sysinfo` 0.32 - 进程信息
- `libc` 0.2 - Unix信号（SIGTERM/SIGKILL）

### 5.3 外部系统交互

**ESP32设备**:
- 串口通信（USB CDC）: 固件烧录、WiFi配置
- HTTP REST API: OTA更新、WASM模块管理
- UDP广播: 设备发现

**感知服务器**:
- 子进程管理: 启动/停止/信号处理
- WebSocket: 实时数据流
- HTTP: 状态查询

**操作系统**:
- 串口枚举: `/dev/ttyUSB*`, `/dev/ttyACM*`, `/dev/cu.usb*`
- 进程信号: SIGTERM, SIGKILL (Unix)

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 类型安全边界
- **问题**: UI中多处使用 `as Chip` / `as MeshRole` 等类型断言（如 `NetworkDiscovery.tsx:124-126`），如果后端返回未预期的字符串会导致运行时错误
- **代码位置**: `src/pages/NetworkDiscovery.tsx:110-143` (addManualNode函数)
- **建议**: 使用Zod等运行时类型校验库，或从后端获取枚举值列表

#### 6.1.2 WebSocket重连风暴
- **问题**: `Sensing.tsx` 中WebSocket断线后固定3秒重连，如果服务器持续不可用会导致频繁重连
- **代码位置**: `src/pages/Sensing.tsx:398`
- **建议**: 实现指数退避重连策略（1s, 2s, 4s, 8s...），最大重试次数限制

#### 6.1.3 内存泄漏风险
- **问题**: `useNodes` 和 `useServer` hooks中的`useEffect`依赖项不完整（eslint-disable注释），可能导致定时器未正确清理
- **代码位置**: `src/hooks/useNodes.ts:57,73`, `src/hooks/useServer.ts:82,96`
- **建议**: 完善依赖项数组，或改用`useRef`存储回调函数

#### 6.1.4 日志条目无限制增长
- **问题**: `Sensing.tsx` 中日志条目限制为200条，但`nextLogId`持续递增可能导致整数溢出（虽然实际 unlikely）
- **代码位置**: `src/pages/Sensing.tsx:155,81`
- **建议**: 考虑循环使用ID或定期重置

### 6.2 功能边界

#### 6.2.1 浏览器预览限制
- **现象**: 代码中多处捕获Tauri API错误以支持浏览器预览（`App.tsx:83-85`, `Dashboard.tsx:44-47`）
- **影响**: 浏览器中运行时代理功能不可用，用户体验受限
- **建议**: 添加更明确的"桌面应用仅"提示，或实现浏览器降级模式

#### 6.2.2 Mesh图性能边界
- **现象**: `MeshView.tsx` 使用Canvas 2D渲染，节点数量增加时性能下降
- **代码位置**: `src/pages/MeshView.tsx:283-349` (draw函数)
- **影响**: 超过50个节点时动画帧率可能下降
- **建议**: 考虑使用WebGL（如Pixi.js）或虚拟化（只渲染视口内节点）

#### 6.2.3 模块库硬编码
- **现象**: `EdgeModules.tsx` 中67个模块信息硬编码在TS文件中
- **代码位置**: `src/pages/EdgeModules.tsx:44-545`
- **影响**: 模块更新需要重新编译前端
- **建议**: 从后端API获取模块元数据，或分离到JSON配置文件

### 6.3 改进建议

#### 6.3.1 状态管理优化
- **当前**: 各页面独立管理状态，跨页面数据同步困难
- **建议**: 引入Zustand或Jotai进行全局状态管理，共享节点列表、服务器状态等

#### 6.3.2 错误处理增强
- **当前**: 多处错误处理仅显示字符串，缺乏错误分类和恢复建议
- **建议**: 定义错误码体系，提供"重试"/"忽略"/"查看帮助"等操作

#### 6.3.3 国际化支持
- **当前**: 所有文本硬编码为英文
- **建议**: 使用i18n库（react-i18next）提取文本，支持多语言

#### 6.3.4 键盘快捷键
- **当前**: 无键盘快捷键支持
- **建议**: 添加常用操作快捷键（Ctrl+R刷新、Ctrl+S保存设置等）

#### 6.3.5 离线模式
- **当前**: 无网络时功能完全不可用
- **建议**: 缓存上次发现的节点信息，支持离线查看历史数据

#### 6.3.6 单元测试覆盖
- **当前**: 无测试文件
- **建议**: 添加Vitest + React Testing Library，测试hooks和工具函数

#### 6.3.7 设计系统文档化
- **当前**: CSS变量和组件样式分散
- **建议**: 使用Storybook文档化组件，提供交互式预览

### 6.4 安全考虑

#### 6.4.1 OTA PSK明文存储
- **问题**: `Settings.tsx` 中PSK以明文形式存储和传输
- **建议**: 使用Tauri的secure storage API加密存储敏感配置

#### 6.4.2 文件路径验证
- **问题**: 固件文件路径直接传递给后端，未验证路径合法性
- **建议**: 前端验证文件扩展名（.bin/.wasm），后端验证路径在允许范围内

---

## 7. 附录

### 7.1 目录结构

```
ui/
├── index.html              # HTML入口
├── package.json            # npm配置
├── tsconfig.json           # TypeScript配置
├── vite.config.ts          # Vite配置
├── src/
│   ├── main.tsx            # React入口
│   ├── App.tsx             # 主应用组件
│   ├── version.ts          # 版本号
│   ├── types.ts            # 类型定义
│   ├── design-system.css   # 设计系统样式
│   ├── components/         # 共享组件
│   │   ├── NodeCard.tsx
│   │   ├── Sidebar.tsx
│   │   └── StatusBadge.tsx
│   ├── hooks/              # 自定义Hooks
│   │   ├── useNodes.ts
│   │   └── useServer.ts
│   └── pages/              # 页面组件
│       ├── Dashboard.tsx
│       ├── Nodes.tsx
│       ├── NetworkDiscovery.tsx
│       ├── FlashFirmware.tsx
│       ├── OtaUpdate.tsx
│       ├── EdgeModules.tsx
│       ├── Sensing.tsx
│       ├── MeshView.tsx
│       └── Settings.tsx
└── .vite/                  # Vite缓存
    └── deps/
```

### 7.2 版本信息

- **应用版本**: 0.4.4 (`src/version.ts`)
- **Tauri版本**: v2
- **React版本**: 18.3.1
- **最后更新**: 2024年（基于代码中的changelog日期）

### 7.3 相关文档

- Tauri v2 文档: https://v2.tauri.app/
- React 文档: https://react.dev/
- ESP32 CSI 文档: 项目根目录 `docs/` 文件夹
