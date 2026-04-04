# RuView Desktop UI - 代码研究报告

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src`  
> **研究执行器**: kimi (k2p5)  
> **日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 项目定位

RuView Desktop UI 是 **RuView WiFi DensePose** 系统的桌面管理端，基于 **Tauri v2 + React + TypeScript** 技术栈构建。它是 ESP32 CSI (Channel State Information) 感知网络的控制中枢，提供对分布式边缘节点的全生命周期管理能力。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **节点发现与管理** | 通过 mDNS/UDP 发现 ESP32 节点，维护节点注册表 |
| **固件生命周期** | 串口烧录 (Flash)、OTA 批量更新、版本管理 |
| **边缘计算编排** | WASM 模块部署、启动/停止/卸载、运行时统计 |
| **感知服务控制** | 启停 sensing-server，WebSocket 实时数据流 |
| **网络拓扑可视化** | Canvas 力导向图展示 Mesh 网络结构 |
| **系统配置** | 端口、PSK、自动发现等应用级设置 |

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────┐
│                    RuView Desktop UI                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   React UI   │  │  Tauri Bridge│  │  Rust Backend│      │
│  │   (本目录)   │◄─┤  (IPC/Events)│◄─┤   (Commands) │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
         │                              │
         ▼                              ▼
   WebSocket (ws://)              Serial/USB
   HTTP REST                      Network (mDNS/UDP)
```

---

## 2. 功能点目的

### 2.1 页面功能矩阵

| 页面 | 文件 | 核心功能 |
|------|------|----------|
| **Dashboard** | `pages/Dashboard.tsx` | 系统概览、节点统计、快速操作入口、实时状态卡片 |
| **Network Discovery** | `pages/NetworkDiscovery.tsx` | 三标签页：网络发现(mDNS/UDP)、串口扫描、手动添加节点；WiFi 配置模态框 |
| **Nodes** | `pages/Nodes.tsx` | 节点列表表格、展开详情、健康状态、自动轮询 (10s) |
| **Flash Firmware** | `pages/FlashFirmware.tsx` | 三步向导：选串口 → 选固件 → 烧录；实时进度监听 |
| **OTA Update** | `pages/OtaUpdate.tsx` | 单节点/批量模式、策略选择(sequential/tdm_safe/parallel)、结果追踪 |
| **Edge Modules** | `pages/EdgeModules.tsx` | 67+ WASM 模块库浏览、部署、运行时控制、统计面板 |
| **Sensing** | `pages/Sensing.tsx` | 感知服务器启停、WebSocket 日志流、Activity Feed、数据源选择 |
| **Mesh View** | `pages/MeshView.tsx` | Canvas 力导向图、节点选中详情、物理仿真动画 |
| **Settings** | `pages/Settings.tsx` | 服务器端口、PSK、自动发现间隔、持久化设置 |

### 2.2 设计系统 (ADR-053)

`design-system.css` 定义了完整的视觉规范：

- **色彩体系**: Dark professional 主题，GitHub-inspired 配色
  - `--bg-base: #0d1117`, `--bg-surface: #161b22`
  - `--accent: #7c3aed` (紫色渐变强调)
  - 状态色: online `#3fb950`, error `#f85149`, warning `#d29922`
- **字体**: Inter (sans), JetBrains Mono (mono)
- **动画**: fade-in, gradient-shift, pulse-accent, skeleton-pulse
- **组件类**: `.card`, `.card-glow`, `.btn-primary`, `.btn-secondary`, `.badge`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 节点模型 (`types.ts`)

```typescript
interface Node {
  ip: string;
  mac: MacAddress | null;
  hostname: string | null;
  node_id: number;
  firmware_version: string | null;
  tdm_slot: number | null;      // TDM 时隙分配
  tdm_total: number | null;
  edge_tier: number | null;     // 边缘层级
  uptime_secs: number | null;
  discovery_method: "mdns" | "udp_probe" | "http_sweep" | "manual";
  last_seen: string;            // ISO 8601
  health: "online" | "offline" | "degraded" | "unknown";
  chip: "esp32" | "esp32s2" | "esp32s3" | "esp32c3" | "esp32c6";
  mesh_role: "coordinator" | "node" | "aggregator";
  capabilities: { wasm: boolean; ota: boolean; csi: boolean } | null;
  friendly_name: string | null;
  notes: string | null;
}
```

#### 3.1.2 固件烧录状态 (`types.ts`)

```typescript
type FlashPhase = "connecting" | "erasing" | "writing" | "verifying" | "done" | "error";

interface FlashProgress {
  phase: FlashPhase;
  progress_pct: number;    // 0.0 - 100.0
  bytes_written: number;
  bytes_total: number;
  speed_bps: number;
}
```

#### 3.1.3 OTA 批量更新 (`types.ts`)

```typescript
type OtaStrategy = "sequential" | "tdm_safe" | "parallel";
type BatchNodeState = "queued" | "uploading" | "rebooting" | "verifying" | "done" | "failed" | "skipped";

interface BatchOtaSession {
  strategy: OtaStrategy;
  max_concurrent: number;
  batch_delay_secs: number;
  fail_fast: boolean;
  nodes: OtaSession[];
}
```

#### 3.1.4 WASM 模块 (`types.ts`)

```typescript
type WasmModuleState = "running" | "stopped" | "error" | "loading";

interface WasmModule {
  module_id: string;
  name: string;
  size_bytes: number;
  state: WasmModuleState;
  node_ip: string;
  loaded_at: string | null;
  error: string | null;
  memory_used_kb: number | null;
  cpu_usage_pct: number | null;
  exec_count: number | null;
}
```

### 3.2 关键流程

#### 3.2.1 节点发现流程

```
UI (discover_nodes) 
  → Tauri invoke("discover_nodes", { timeoutMs })
    → Rust: discovery.rs
      ├─→ mDNS 浏览 (_ruview._udp.local.)
      └─→ UDP 广播 (port 5006, beacon: "RUVIEW_DISCOVER")
    ← 合并去重 (MAC 地址)
  ← Vec<DiscoveredNode>
```

**Beacon 协议格式**:
```
RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>
```

#### 3.2.2 固件烧录流程

```
FlashFirmware.tsx
  ├─ Step 1: list_serial_ports() → 扫描 USB VID/PID (CP2102, CH340, FTDI, ESP32-S3)
  ├─ Step 2: @tauri-apps/plugin-dialog → 选择 .bin 文件
  └─ Step 3: invoke("flash_firmware", { port, firmwarePath, chip, baud })
       → Rust: flash.rs
         → 调用 espflash CLI
         → 实时解析 stderr 输出
         → emit("flash-progress", FlashProgress)
       ← UI 监听事件更新进度条
```

**进度阶段映射**:
- `Connecting...` → connecting (5%)
- `Erasing...` → erasing (20%)
- `Writing/Flashing` → writing (20-90%, 解析百分比)
- `Hard resetting/Done` → verifying (95%)
- Success → done (100%)

#### 3.2.3 OTA 更新流程

```
OtaUpdate.tsx
  ├─ discover_nodes() → 获取目标节点列表
  ├─ 模式选择:
  │   ├─ Single: invoke("ota_update", { nodeIp, firmwarePath, psk })
  │   └─ Batch: invoke("batch_ota_update", { nodeIps, firmwarePath, psk, strategy })
  │        → 策略: sequential (串行) / tdm_safe (时隙感知) / parallel (并行)
  └─ 状态追踪: Map<ip, BatchNodeState>
```

#### 3.2.4 感知服务器控制流程

```
Sensing.tsx + useServer.ts
  ├─ invoke("server_status") → 查询运行状态
  ├─ invoke("start_server", { config })
  │   → Rust: server.rs
  │     → find_server_binary() (资源目录 → PATH)
  │     → Command::spawn("sensing-server")
  │     → 存储 Child 进程句柄
  ├─ WebSocket 连接: ws://127.0.0.1:{ws_port}/ws/sensing
  │   → 实时接收 CSI 数据、分类结果、生命体征
  └─ invoke("stop_server")
      → SIGTERM → 500ms 等待 → SIGKILL
```

#### 3.2.5 WASM 模块管理流程

```
EdgeModules.tsx
  ├─ invoke("discover_nodes") → 选择目标节点
  ├─ invoke("check_wasm_support", { nodeIp }) → 检测支持性
  ├─ Tab: deployed
  │   ├─ invoke("wasm_list", { nodeIp })
  │   ├─ invoke("wasm_control", { moduleId, action: "start"|"stop"|"unload"|"restart" })
  │   └─ invoke("wasm_info", { moduleId }) → 详情模态框
  ├─ Tab: library (67 内置模块)
  │   └─ MODULE_LIBRARY: 分类筛选、搜索、安装
  └─ Tab: stats
      └─ invoke("wasm_stats", { nodeIp }) → 内存、执行次数、错误统计
```

### 3.3 自定义 Hooks

#### 3.3.1 `useNodes.ts` - 节点管理 Hook

```typescript
function useNodes(options?: { pollInterval?: number; autoScan?: boolean }): {
  nodes: Node[];
  isScanning: boolean;
  error: string | null;
  scan: () => Promise<void>;
  total: number;
  onlineCount: number;
  offlineCount: number;
}
```

- 默认轮询间隔: 10s
- 自动清理: useEffect 返回清除 interval

#### 3.3.2 `useServer.ts` - 服务器状态 Hook

```typescript
function useServer(options?: { pollInterval?: number }): {
  status: ServerStatus | null;
  isRunning: boolean;
  error: string | null;
  start: (config?: Partial<ServerConfig>) => Promise<void>;
  stop: () => Promise<void>;
  refresh: () => Promise<void>;
}
```

- 默认轮询间隔: 5s
- 启动延迟: 500ms (等待进程初始化)

### 3.4 WebSocket 数据协议

`Sensing.tsx` 接收的 WebSocket 消息结构:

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

interface WsVitalSigns {
  breathing_rate_hz?: number;
  heart_rate_bpm?: number;
  confidence?: number;
}
```

### 3.5 Mesh 可视化物理引擎

`MeshView.tsx` 使用 Canvas 2D 实现力导向图:

```typescript
// 物理参数
const REPULSION = 8000;           // 库仑斥力
const SPRING_K = 0.005;           // 弹簧系数
const SPRING_REST = 120;          // 弹簧原长
const DAMPING = 0.92;             // 速度阻尼
const VELOCITY_THRESHOLD = 0.15;  // 稳定阈值

// 布局算法
// 1. 库仑斥力: F = k / r² (节点间排斥)
// 2. 弹簧引力: F = k * (r - rest) (边连接吸引)
// 3. 速度积分: v = v * damping + F * dt
// 4. 位置更新: x = x + v * dt
// 5. 边界约束: 限制在 Canvas 内
```

---

## 4. 关键代码路径与文件引用

### 4.1 前端源码结构

```
ui/src/
├── App.tsx              # 主布局、侧边栏导航、全局状态轮询
├── main.tsx             # React 根挂载
├── types.ts             # TypeScript 类型定义 (231 行)
├── version.ts           # 版本常量 (0.4.4)
├── design-system.css    # ADR-053 设计系统 (532 行)
├── components/
│   ├── NodeCard.tsx     # 节点卡片组件
│   ├── Sidebar.tsx      # 侧边栏 (备用)
│   └── StatusBadge.tsx  # 健康状态徽章
├── hooks/
│   ├── useNodes.ts      # 节点发现 Hook
│   └── useServer.ts     # 服务器状态 Hook
└── pages/
    ├── Dashboard.tsx        # 仪表盘 (355 行)
    ├── NetworkDiscovery.tsx # 网络发现 (1000+ 行)
    ├── Nodes.tsx            # 节点列表 (286 行)
    ├── FlashFirmware.tsx    # 固件烧录 (415 行)
    ├── OtaUpdate.tsx        # OTA 更新 (594 行)
    ├── EdgeModules.tsx      # WASM 模块 (1000+ 行，67 模块)
    ├── Sensing.tsx          # 感知服务 (748 行)
    ├── MeshView.tsx         # Mesh 拓扑 (703 行)
    └── Settings.tsx         # 设置 (276 行)
```

### 4.2 后端命令对应

| UI 调用 | Rust 命令 | 文件 |
|---------|-----------|------|
| `invoke("discover_nodes")` | `discover_nodes` | `src/commands/discovery.rs` |
| `invoke("list_serial_ports")` | `list_serial_ports` | `src/commands/discovery.rs` |
| `invoke("configure_esp32_wifi")` | `configure_esp32_wifi` | `src/commands/discovery.rs` |
| `invoke("flash_firmware")` | `flash_firmware` | `src/commands/flash.rs` |
| `invoke("ota_update")` | `ota_update` | `src/commands/ota.rs` |
| `invoke("batch_ota_update")` | `batch_ota_update` | `src/commands/ota.rs` |
| `invoke("start_server")` | `start_server` | `src/commands/server.rs` |
| `invoke("stop_server")` | `stop_server` | `src/commands/server.rs` |
| `invoke("server_status")` | `server_status` | `src/commands/server.rs` |
| `invoke("wasm_list")` | `wasm_list` | `src/commands/wasm.rs` |
| `invoke("wasm_upload")` | `wasm_upload` | `src/commands/wasm.rs` |
| `invoke("wasm_control")` | `wasm_control` | `src/commands/wasm.rs` |
| `invoke("get_settings")` | `get_settings` | `src/commands/settings.rs` |
| `invoke("save_settings")` | `save_settings` | `src/commands/settings.rs` |

### 4.3 关键配置

**Tauri 配置** (`tauri.conf.json`):
```json
{
  "productName": "RuView Desktop",
  "version": "0.4.4",
  "identifier": "net.ruv.ruview",
  "build": {
    "frontendDist": "ui/dist",
    "devUrl": "http://localhost:5173"
  },
  "app": {
    "windows": [{ "width": 1200, "height": 800 }]
  }
}
```

**Vite 配置** (`vite.config.ts`):
```typescript
export default defineConfig({
  plugins: [react()],
  server: { port: 5173, strictPort: true },
  envPrefix: ["VITE_", "TAURI_"],
  build: {
    target: "esnext",
    minify: !process.env.TAURI_DEBUG ? "esbuild" : false,
    outDir: "dist",
  },
});
```

---

## 5. 依赖与外部交互

### 5.1 前端依赖

```json
{
  "dependencies": {
    "@tauri-apps/api": "^2.0.0",      // Tauri IPC 核心
    "@tauri-apps/plugin-dialog": "^2.6.0",  // 文件选择对话框
    "@tauri-apps/plugin-shell": "^2.3.5",   // 系统 shell 调用
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.0",
    "typescript": "^5.5.0",
    "vite": "^6.0.0"
  }
}
```

### 5.2 后端依赖 (Cargo.toml)

| 依赖 | 用途 |
|------|------|
| `tauri = "2"` | 桌面应用框架 |
| `mdns-sd = "0.11"` | mDNS 服务发现 |
| `tokio-serial = "5.4"` | 串口通信 |
| `reqwest = "0.12"` | HTTP 客户端 (OTA/WASM) |
| `sha2 + hmac` | OTA PSK 认证 |
| `sysinfo = "0.32"` | 进程管理 |
| `serialport` | WiFi 配置串口通信 |

### 5.3 外部工具依赖

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| `espflash` | ESP32 固件烧录 | `cargo install espflash` |
| `sensing-server` | 感知数据处理服务 | 随应用打包 |

### 5.4 网络端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 5173 | HTTP | Vite 开发服务器 |
| 8080 | HTTP | sensing-server API |
| 8765 | WebSocket | 实时 CSI 数据流 |
| 5005 | UDP | 节点数据接收 |
| 5006 | UDP | 发现信标广播 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 串口发现可靠性

**问题**: `tokio-serial` 在某些 macOS 系统上可能无法枚举端口，依赖 fallback 机制扫描 `/dev/cu.usb*`。

**代码位置**: `src/commands/discovery.rs:275-391`

**缓解**: 已实现 fallback 机制，但可能遗漏非标准命名端口。

#### 6.1.2 固件烧录依赖外部 CLI

**问题**: `flash_firmware` 依赖系统安装的 `espflash`，未安装时命令失败。

**代码位置**: `src/commands/flash.rs:50`

**缓解**: `check_espflash` 命令可用于预检查，但 UI 未强制调用。

#### 6.1.3 WebSocket 重连风暴

**问题**: `Sensing.tsx` 在断开时固定 3s 后重连，服务器频繁重启可能导致重连风暴。

**代码位置**: `pages/Sensing.tsx:398`

**缓解**: 当前实现简单，建议增加指数退避。

#### 6.1.4 进程残留风险

**问题**: `stop_server` 使用 `libc::kill` 发送信号，极端情况下可能无法终止子进程的子进程。

**代码位置**: `src/commands/server.rs:169-207`

### 6.2 边界限制

| 边界 | 限制 | 说明 |
|------|------|------|
| 最大日志条目 | 200 | `Sensing.tsx` MAX_LOG_ENTRIES |
| 最大 WASM 模块 | 依赖节点内存 | ESP32-S3 典型 64KB |
| 批量 OTA 并发 | 由策略控制 | parallel 模式网络负载高 |
| 节点发现超时 | 默认 3s | 可配置 1s-10s |
| Mesh 图节点 | 无硬限制 | Canvas 性能约束 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **错误边界处理**: 添加 React Error Boundary，防止单个页面崩溃导致整个应用白屏。

2. **WebSocket 指数退避**: 
   ```typescript
   // 建议实现
   const WS_RECONNECT_DELAY_MS = Math.min(3000 * Math.pow(2, retryCount), 30000);
   ```

3. **固件烧录内置**: 考虑将 `espflash` 作为可选依赖打包，减少外部工具依赖。

#### 6.3.2 中优先级

4. **虚拟列表优化**: `Nodes.tsx` 和 `EdgeModules.tsx` 在节点/模块数量大时可能卡顿，建议使用 `react-window`。

5. **离线模式**: 当前 UI 在 Tauri 不可用时完全失效，建议增加浏览器预览降级模式。

6. **国际化 (i18n)**: 当前硬编码英文，建议引入 `react-i18next`。

#### 6.3.3 低优先级

7. **Mesh 图交互增强**: 支持拖拽节点、缩放、导出 PNG。

8. **主题切换**: `Settings.tsx` 已预留 `theme` 字段，但 UI 未实现切换逻辑。

9. **键盘快捷键**: 添加导航快捷键 (如 `Ctrl+1` Dashboard, `Ctrl+2` Discovery)。

### 6.4 测试覆盖建议

| 组件 | 测试类型 | 关注点 |
|------|----------|--------|
| `useNodes.ts` | 单元测试 | 轮询逻辑、错误处理 |
| `FlashFirmware.tsx` | E2E | 三步向导流程、进度监听 |
| `Sensing.tsx` | 集成 | WebSocket 连接、重连逻辑 |
| `MeshView.tsx` | 视觉回归 | Canvas 渲染一致性 |
| `EdgeModules.tsx` | 单元测试 | 模块库筛选、搜索 |

---

## 7. 附录

### 7.1 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.4.4 | 2026-04 | 当前版本，67 WASM 模块库 |

### 7.2 相关文档

- `CLAUDE.md` - 项目级架构文档
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/README.md` - 桌面端构建说明

### 7.3 调试技巧

```bash
# 开发模式启动
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui
npm run dev

# Tauri 开发模式 (需要 Rust 环境)
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop
cargo tauri dev

# 检查 Tauri 命令
RUST_LOG=debug cargo tauri dev
```

---

*文档结束*
