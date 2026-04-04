# Research Document: wifi-densepose-desktop/ui/src/pages

## Executive Summary

This document provides a comprehensive technical analysis of the `pages` directory within the RuView Desktop application's UI layer. The pages module implements a React-based Single Page Application (SPA) that serves as the primary user interface for managing ESP32-based WiFi CSI (Channel State Information) sensing nodes. The application follows a Tauri architecture pattern where the React frontend communicates with a Rust backend via Tauri's invoke API.

---

## 1. 场景与职责 (Scenarios & Responsibilities)

### 1.1 核心场景

The pages directory serves as the view layer of a desktop application for managing a distributed ESP32 mesh network that performs WiFi-based sensing. The primary usage scenarios include:

1. **IoT Device Management**: Discovery, provisioning, and monitoring of ESP32 CSI nodes in a mesh network
2. **Firmware Lifecycle Management**: Serial flashing for initial provisioning and OTA updates for field deployments
3. **Edge Computing Orchestration**: WASM module deployment and management on ESP32 edge devices
4. **Real-time Sensing Visualization**: Live CSI data streaming, classification results, and vital signs monitoring
5. **Network Topology Visualization**: Force-directed graph visualization of mesh network topology

### 1.2 职责边界

| 职责域 | 具体职责 | 边界说明 |
|--------|----------|----------|
| **视图渲染** | 页面布局、组件组合、样式应用 | 不包含业务逻辑计算，仅展示 |
| **状态管理** | 本地组件状态、表单状态、UI状态 | 全局状态通过hooks(useNodes, useServer)管理 |
| **后端通信** | 通过Tauri invoke调用Rust命令 | 不直接操作硬件或网络 |
| **用户交互** | 事件处理、导航、表单提交 | 复杂逻辑委托给hooks或后端 |

### 1.3 架构定位

```
┌─────────────────────────────────────────────────────────────┐
│                    RuView Desktop App                        │
├─────────────────────────────────────────────────────────────┤
│  Frontend (React + TypeScript)                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   pages/    │  │  hooks/     │  │    components/      │ │
│  │  (本目录)    │  │ useNodes.ts │  │  StatusBadge.tsx    │ │
│  │ Dashboard   │  │ useServer.ts│  │  NodeCard.tsx       │ │
│  │ Nodes.tsx   │  │             │  │  Sidebar.tsx        │ │
│  │ ...         │  │             │  │                     │ │
│  └──────┬──────┘  └─────────────┘  └─────────────────────┘ │
│         │                                                   │
│         ▼ invoke("command_name", args)                      │
├─────────────────────────────────────────────────────────────┤
│  Backend (Rust + Tauri)                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  commands/  │  │   domain/   │  │      state.rs       │ │
│  │discovery.rs │  │  node.rs    │  │    AppState         │ │
│  │  flash.rs   │  │             │  │                     │ │
│  │  ota.rs     │  │             │  │                     │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的 (Feature Purposes)

### 2.1 页面功能矩阵

| 页面文件 | 核心功能 | 目标用户 | 使用频率 |
|----------|----------|----------|----------|
| `Dashboard.tsx` | 系统概览、快速操作、节点统计 | 运维人员 | 高 |
| `NetworkDiscovery.tsx` | 网络发现、串口扫描、WiFi配置、手动添加 | 部署工程师 | 高 |
| `Nodes.tsx` | 节点列表、详细属性查看、健康监控 | 运维人员 | 高 |
| `FlashFirmware.tsx` | 串口固件烧录、进度可视化 | 部署工程师 | 中 |
| `OtaUpdate.tsx` | 单节点/批量OTA更新、策略选择 | 运维人员 | 中 |
| `EdgeModules.tsx` | WASM模块库、部署管理、运行时统计 | 开发者 | 中 |
| `Sensing.tsx` | 感知服务器控制、实时日志、活动流 | 研究人员 | 高 |
| `MeshView.tsx` | 力导向网络拓扑可视化 | 网络工程师 | 低 |
| `Settings.tsx` | 应用配置、端口设置、安全密钥 | 管理员 | 低 |

### 2.2 功能详细说明

#### Dashboard (Dashboard.tsx)
- **统计卡片**: 总节点数、在线数、离线数、服务器状态
- **快速操作**: 一键导航到Flash/OTA/WASM页面
- **节点卡片**: 缩略信息展示，支持健康状态可视化
- **动画效果**: 数字递增动画(useCountUp)、交错入场动画

#### Network Discovery (NetworkDiscovery.tsx)
- **三标签页设计**: Network/Serial/Manual
- **网络扫描**: 可配置扫描时长(1s/3s/5s/10s)
- **串口检测**: 自动识别ESP32兼容设备(CP210x/CH340/FTDI)
- **WiFi配置**: 通过串口发送WiFi凭证到ESP32
- **智能提示**: 检测到USB设备时提示切换标签页

#### Nodes (Nodes.tsx)
- **可展开表格**: 点击行展开详细属性
- **自动轮询**: 10秒间隔自动刷新(useNodes hook)
- **属性展示**: MAC、IP、固件版本、芯片类型、Mesh角色、TDM时隙等

#### Flash Firmware (FlashFirmware.tsx)
- **三步向导**: Select Port → Select Firmware → Flash
- **芯片选择**: ESP32/ESP32-S3/ESP32-C3
- **波特率配置**: 115200-921600
- **进度监听**: 通过Tauri事件监听flash-progress

#### OTA Update (OtaUpdate.tsx)
- **双模式**: 单节点更新 vs 批量更新
- **批量策略**: Sequential/TDM-Safe/Parallel
- **节点选择**: 带复选框的节点列表，支持全选
- **PSK认证**: 可选的预共享密钥用于OTA签名验证
- **状态追踪**: queued/uploading/rebooting/verifying/done/failed

#### Edge Modules (EdgeModules.tsx)
- **模块库**: 内置67个WASM模块的元数据(硬编码)
- **分类浏览**: Core/Medical/Security/Building/Retail/Industrial/Exotic/Signal/Learning等
- **运行时统计**: 内存使用、执行次数、错误计数
- **模块操作**: start/stop/unload/restart

#### Sensing (Sensing.tsx)
- **服务器控制**: Start/Stop感知服务器进程
- **数据源选择**: Simulate/ESP32/WiFi/Auto
- **实时日志**: WebSocket连接，最大200条，支持暂停/清除
- **活动流**: 最近5条分类结果，带置信度进度条
- **自动重连**: WebSocket断线3秒后自动重连

#### Mesh View (MeshView.tsx)
- **力导向图**: Canvas-based物理模拟
- **物理参数**: 库仑斥力(8000)、弹簧系数(0.005)、阻尼(0.92)
- **交互**: 点击节点选择，显示详细信息卡片
- **角色可视化**: Coordinator显示外圈光环

#### Settings (Settings.tsx)
- **服务器端口**: HTTP/WebSocket/UDP端口配置
- **安全设置**: OTA预共享密钥(PSK)
- **发现配置**: 自动发现开关、扫描间隔
- **持久化**: 通过Rust后端保存到本地存储

---

## 3. 具体技术实现 (Technical Implementation)

### 3.1 关键技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| React | 18.x | UI框架 |
| TypeScript | 5.x | 类型安全 |
| Tauri API | 2.x | 后端通信 |
| CSS Variables | - | 主题系统 |

### 3.2 核心数据结构

#### 节点类型 (types.ts)
```typescript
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
  discovery_method: DiscoveryMethod;
  last_seen: string;
  health: HealthStatus;
  chip: Chip;
  mesh_role: MeshRole;
  capabilities: NodeCapabilities | null;
  friendly_name: string | null;
  notes: string | null;
}
```

#### WebSocket消息类型 (Sensing.tsx)
```typescript
interface WsSensingUpdate {
  type: string;
  timestamp: number;
  source: string;
  tick: number;
  nodes: WsNodeInfo[];
  features: WsFeatures;
  classification: WsClassification;
  vital_signs?: WsVitalSigns;
  posture?: string;
  signal_quality_score?: number;
  quality_verdict?: string;
  bssid_count?: number;
  estimated_persons?: number;
}
```

### 3.3 关键流程

#### 3.3.1 节点发现流程
```
User clicks "Scan Network"
    ↓
Dashboard.tsx: handleScan()
    ↓
invoke("discover_nodes", { timeoutMs: 3000 })
    ↓
Rust: discovery.rs::discover_nodes()
    ↓
Parallel execution:
    ├─ discover_via_mdns() → mDNS browse _ruview._udp.local.
    └─ discover_via_udp() → UDP broadcast port 5006
    ↓
Merge results, deduplicate by MAC
    ↓
Update AppState.discovery.nodes
    ↓
Return Vec<DiscoveredNode> to frontend
    ↓
React: setNodes(found)
```

#### 3.3.2 固件烧录流程
```
FlashFirmware.tsx: startFlash()
    ↓
invoke("flash_firmware", { port, firmwarePath, chip, baud })
    ↓
Rust: flash.rs::flash_firmware()
    ↓
Spawn espflash CLI process
    ↓
Parse stderr output with regex: r"(\d+)%"
    ↓
Emit Tauri events: app.emit("flash-progress", progress)
    ↓
Frontend: listen("flash-progress", setProgress)
    ↓
Update ProgressBar component
```

#### 3.3.3 OTA更新流程
```
OtaUpdate.tsx: startSingleOta()
    ↓
invoke("ota_update", { nodeIp, firmwarePath, psk })
    ↓
Rust: ota.rs::ota_update()
    ↓
Calculate SHA-256 hash of firmware
    ↓
If PSK provided: Calculate HMAC-SHA256 signature
    ↓
POST multipart/form-data to http://{node_ip}:8032/ota/upload
    ↓
Headers: X-OTA-Signature, X-OTA-SHA256
    ↓
Wait for node reboot (wait_for_reboot)
    ↓
Poll http://{node_ip}:8032/ota/status
    ↓
Return OtaResult to frontend
```

#### 3.3.4 WebSocket实时数据流
```
Sensing.tsx: useEffect for WebSocket
    ↓
Server running? Connect to ws://127.0.0.1:{ws_port}/ws/sensing
    ↓
onmessage: Parse JSON as WsSensingUpdate
    ↓
Create log entries: CSI receiver, classifier, vital signs, quality gate
    ↓
Update logEntries state (max 200 entries, FIFO)
    ↓
Create activity update for classification
    ↓
Update activities state (max 5 entries)
    ↓
onclose: Schedule reconnect after 3000ms
```

### 3.4 自定义Hooks

#### useNodes (hooks/useNodes.ts)
```typescript
interface UseNodesReturn {
  nodes: Node[];
  isScanning: boolean;
  error: string | null;
  scan: () => Promise<void>;
  total: number;
  onlineCount: number;
  offlineCount: number;
}
```
- 自动轮询机制(pollInterval)
- 防抖处理(isScanning flag)
- 统计计算(online/offline counts)

#### useServer (hooks/useServer.ts)
```typescript
interface UseServerReturn {
  status: ServerStatus | null;
  isRunning: boolean;
  error: string | null;
  start: (config?: Partial<ServerConfig>) => Promise<void>;
  stop: () => Promise<void>;
  refresh: () => Promise<void>;
}
```
- 服务器进程生命周期管理
- 状态轮询(pollInterval: 5000ms)
- 配置合并(DEFAULT_CONFIG + overrides)

### 3.5 力导向图物理模拟 (MeshView.tsx)

```typescript
// 物理常量
const REPULSION = 8000;        // 库仑斥力系数
const SPRING_K = 0.005;        // 弹簧系数
const SPRING_REST = 120;       // 弹簧自然长度
const DAMPING = 0.92;          // 速度阻尼
const VELOCITY_THRESHOLD = 0.15; // 停止阈值

// 每帧计算
for each node pair:
    计算库仑斥力: F = REPULSION / distance²
    
for each edge:
    计算弹簧力: F = SPRING_K × (distance - SPRING_REST)
    
for each node:
    速度更新: v = v × DAMPING + F × dt
    位置更新: x = x + v × dt
    边界检测: clamp to canvas bounds
```

### 3.6 样式系统

使用CSS Variables实现主题系统(design-system.css):
```css
:root {
  --bg-base: #0d1117;
  --bg-surface: #161b22;
  --bg-elevated: #1c2128;
  --text-primary: #e6edf3;
  --text-secondary: #8b949e;
  --text-muted: #6e7681;
  --accent: #7c3aed;
  --status-online: #3fb950;
  --status-error: #f85149;
  --status-warning: #d29922;
  --status-info: #58a6ff;
  --border: #30363d;
  --font-mono: "JetBrains Mono", "Fira Code", monospace;
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}
```

---

## 4. 关键代码路径与文件引用 (Key Code Paths)

### 4.1 前端代码路径

| 功能 | 入口文件 | 关键函数 | 依赖文件 |
|------|----------|----------|----------|
| 节点发现 | `Dashboard.tsx:34` | `handleScan()` | `hooks/useNodes.ts` |
| 服务器状态 | `Dashboard.tsx:52` | `fetchServerStatus()` | `hooks/useServer.ts` |
| 固件烧录 | `FlashFirmware.tsx:61` | `startFlash()` | Rust: `flash.rs:21` |
| OTA单节点 | `OtaUpdate.tsx:90` | `startSingleOta()` | Rust: `ota.rs:31` |
| OTA批量 | `OtaUpdate.tsx:116` | `startBatchOta()` | Rust: `ota.rs:180` |
| WASM列表 | `EdgeModules.tsx:634` | `fetchModules()` | Rust: `wasm.rs:16` |
| WASM上传 | `EdgeModules.tsx:680` | `handleUpload()` | Rust: `wasm.rs:46` |
| 服务器启动 | `Sensing.tsx:434` | `handleStart()` | Rust: `server.rs:74` |
| 设置保存 | `Settings.tsx:42` | `save()` | Rust: `settings.rs` |

### 4.2 后端代码路径

| 命令 | 文件 | 函数 | 关键依赖 |
|------|------|------|----------|
| discover_nodes | `discovery.rs:34` | `discover_nodes()` | mdns_sd, tokio_serial |
| list_serial_ports | `discovery.rs:278` | `list_serial_ports()` | tokio_serial |
| flash_firmware | `flash.rs:21` | `flash_firmware()` | espflash CLI |
| ota_update | `ota.rs:31` | `ota_update()` | reqwest, hmac, sha2 |
| batch_ota_update | `ota.rs:180` | `batch_ota_update()` | tokio::sync::Semaphore |
| wasm_list | `wasm.rs:16` | `wasm_list()` | reqwest |
| wasm_upload | `wasm.rs:46` | `wasm_upload()` | reqwest, sha2 |
| start_server | `server.rs:74` | `start_server()` | std::process::Command |
| stop_server | `server.rs:150` | `stop_server()` | libc::kill |

### 4.3 类型定义路径

| 类型 | 文件 | 行号 |
|------|------|------|
| Node | `types.ts:30` | 30-48 |
| HealthStatus | `types.ts:11` | 11 |
| FlashProgress | `types.ts:62` | 62-68 |
| OtaResult | `types.ts:135` | 135-142 |
| WasmModule | `types.ts:156` | 156-167 |
| ServerStatus | `types.ts:185` | 185-193 |
| AppSettings | `types.ts:221` | 221-231 |

---

## 5. 依赖与外部交互 (Dependencies & External Interactions)

### 5.1 前端依赖

```json
// package.json dependencies
{
  "@tauri-apps/api": "^2.0.0",      // Tauri核心API
  "@tauri-apps/plugin-dialog": "^2.0.0",  // 文件选择对话框
  "react": "^18.2.0",
  "react-dom": "^18.2.0"
}
```

### 5.2 后端依赖 (Cargo.toml)

```toml
[dependencies]
tauri = { version = "2.0", features = [] }
tauri-plugin-shell = "2.0"
tauri-plugin-dialog = "2.0"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
reqwest = { version = "0.11", features = ["json", "multipart"] }
mdns-sd = "0.10"              # mDNS服务发现
tokio-serial = "5.4"          # 串口通信
serialport = "4.2"            # 串口配置
sha2 = "0.10"                 # SHA-256哈希
hmac = "0.12"                 # HMAC签名
sysinfo = "0.30"              # 进程监控
chrono = "0.4"                # 时间处理
regex = "1.10"                # 正则解析
```

### 5.3 外部系统交互

| 外部系统 | 协议/接口 | 用途 | 端口 |
|----------|-----------|------|------|
| ESP32节点(OTA) | HTTP POST multipart | 固件上传 | 8032 |
| ESP32节点(WASM) | HTTP REST API | 模块管理 | 8033 |
| ESP32节点(串口) | USB Serial | 固件烧录、WiFi配置 | - |
| mDNS服务 | UDP | 节点发现 | 5353 |
| 发现信标 | UDP Broadcast | 节点发现 | 5006 |
| 感知服务器 | WebSocket | 实时数据流 | 8765 |
| 感知服务器 | HTTP | REST API | 8080 |
| espflash CLI | 子进程调用 | 固件烧录 | - |

### 5.4 网络协议详情

#### UDP发现协议
```
Beacon Request:  "RUVIEW_DISCOVER" → 255.255.255.255:5006
Beacon Response: "RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>"
```

#### mDNS服务类型
```
Service Type: _ruview._udp.local.
Properties:
  - chip: esp32|esp32s2|esp32s3|esp32c3|esp32c6
  - role: coordinator|node|aggregator
  - node_id: <number>
  - version: <semver>
  - tdm_slot: <number>
  - tdm_total: <number>
  - wasm: 0|1
  - ota: 0|1
  - csi: 0|1
```

#### OTA上传协议
```
POST http://{node_ip}:8032/ota/upload
Content-Type: multipart/form-data
Headers:
  X-OTA-SHA256: <firmware_hash>
  X-OTA-Signature: <hmac_signature> (optional)
Form Fields:
  firmware: <binary_data>
  sha256: <hash>
  size: <bytes>
```

---

## 6. 风险、边界与改进建议 (Risks, Boundaries & Improvements)

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **WebSocket重连风暴** | 中 | 服务器频繁重启可能导致客户端重连过多 | 已实现指数退避(3000ms固定间隔) |
| **内存泄漏** | 中 | Log entries无限制增长(MAX_LOG_ENTRIES=200) | 已限制最大条目数，但可配置化更好 |
| **OTA并发安全** | 高 | 批量OTA时网络拥塞可能导致节点变砖 | 已实现Sequential/TDM-Safe策略 |
| **串口权限** | 中 | Linux/macOS需要root或dialout组权限 | 文档说明，但无自动权限修复 |
| **WASM魔法字节校验** | 低 | 仅检查前4字节，不验证完整WASM结构 | 后端有完整验证 |

### 6.2 边界限制

| 边界 | 当前限制 | 说明 |
|------|----------|------|
| 最大节点数 | 无硬性限制 | 受限于mDNS/UDP响应处理性能 |
| 日志条目 | 200条 | 硬编码于Sensing.tsx:155 |
| 活动流条目 | 5条 | 硬编码于Sensing.tsx:372 |
| 批量OTA并发 | 默认1个 | 可通过max_concurrent参数调整 |
| 文件选择 | 单文件 | 不支持多文件批量选择 |
| 主题 | 仅Dark | CSS变量已定义但无切换机制 |

### 6.3 代码质量问题

| 问题 | 位置 | 建议 |
|------|------|------|
| 硬编码模块库 | `EdgeModules.tsx:44-545` | 67个模块元数据硬编码，应从后端API获取 |
| 重复代码 | 各页面样式定义 | 可提取为共享样式hooks或CSS类 |
| 类型重复 | `Dashboard.tsx:5-21` | DiscoveredNode与types.ts中Node重复 |
| 魔法数字 | `MeshView.tsx:44-50` | 物理常量应提取为配置对象 |
| 内联样式 | 所有页面 | 大量内联样式影响性能，建议改用CSS Modules |

### 6.4 改进建议

#### 短期(1-2周)
1. **配置化日志限制**: 将MAX_LOG_ENTRIES和activities limit改为Settings配置
2. **错误边界**: 添加React Error Boundary防止单个页面崩溃影响整个应用
3. **加载状态统一**: 提取统一的Loading/Error/Empty状态组件

#### 中期(1-2月)
1. **虚拟列表**: 节点数量大时使用react-window优化Nodes页面性能
2. **状态管理**: 考虑引入Zustand或Jotai替代prop drilling
3. **主题系统**: 实现完整的Light/Dark主题切换
4. **国际化**: 提取所有字符串到i18n资源文件

#### 长期(3-6月)
1. **模块市场**: 将EdgeModules的硬编码库改为从远程API获取
2. **离线支持**: 使用Service Worker缓存静态资源
3. **端到端测试**: 使用Playwright测试关键用户流程
4. **性能监控**: 集成Sentry或类似工具监控前端错误

### 6.5 安全考虑

| 方面 | 现状 | 建议 |
|------|------|------|
| OTA签名 | 支持HMAC-SHA256 | 考虑支持非对称加密(RSA/ECDSA) |
| PSK存储 | 明文存储于settings | 使用系统密钥链存储敏感凭证 |
| 输入验证 | 前端基础验证 | 增加更严格的输入校验和XSS防护 |
| 日志脱敏 | 未处理 | WiFi密码等敏感信息不应出现在日志 |

---

## 7. 附录

### 7.1 文件清单

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/
├── Dashboard.tsx          # 355 lines - 系统仪表盘
├── NetworkDiscovery.tsx   # 1000+ lines - 网络发现(含NodeDetailModal)
├── Nodes.tsx              # 286 lines - 节点列表
├── FlashFirmware.tsx      # 415 lines - 固件烧录向导
├── OtaUpdate.tsx          # 594 lines - OTA更新
├── EdgeModules.tsx        # 1000+ lines - WASM模块管理
├── Sensing.tsx            # 748 lines - 感知服务器与实时数据
├── MeshView.tsx           # 703 lines - 网络拓扑可视化
└── Settings.tsx           # 276 lines - 应用设置

Related files:
├── ../App.tsx             # 359 lines - 应用主组件
├── ../types.ts            # 231 lines - TypeScript类型定义
├── ../hooks/useNodes.ts   # 91 lines - 节点数据hook
├── ../hooks/useServer.ts  # 108 lines - 服务器状态hook
├── ../components/StatusBadge.tsx  # 59 lines
├── ../components/NodeCard.tsx     # 158 lines
└── ../components/Sidebar.tsx      # 152 lines
```

### 7.2 测试覆盖

| 测试文件 | 覆盖范围 |
|----------|----------|
| `tests/api_integration.rs` | Discovery, Settings, Server, Flash, OTA, WASM, State, Domain Model |

### 7.3 版本信息

- 应用版本: 0.4.4 (`version.ts`)
- Tauri版本: 2.x
- React版本: 18.x

---

*Document generated for research purposes. Last updated: 2026-04-05*
