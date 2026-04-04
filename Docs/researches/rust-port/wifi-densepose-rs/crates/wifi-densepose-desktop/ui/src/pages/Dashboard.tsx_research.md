# Dashboard.tsx 深度研究文档

> **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/Dashboard.tsx`  
> **项目**: RuView WiFi DensePose - Tauri v2 Desktop Application  
> **研究日期**: 2026-04-05  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位

`Dashboard.tsx` 是 RuView Desktop 应用的**主仪表盘页面组件**，作为用户进入应用后的默认首页。它提供：

- **系统概览**: 展示已发现的 ESP32 CSI 节点总数、在线/离线状态统计
- **服务器状态监控**: 显示感知服务器（Sensing Server）的运行状态和端口信息
- **快速操作入口**: 提供固件刷写、OTA 更新、WASM 模块部署的一键导航
- **节点发现**: 支持手动触发网络扫描发现新的 ESP32 设备

### 1.2 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                        App.tsx                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                   Dashboard.tsx                      │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │ StatusBadge │  │  useNodes   │  │  useServer  │  │   │
│  │  │  (组件)      │  │   (Hook)    │  │   (Hook)    │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
    ┌─────────────────┐ ┌──────────┐ ┌─────────────────┐
    │  discovery.rs   │ │ node.rs  │ │   server.rs     │
    │ (Tauri Command) │ │ (Domain) │ │ (Tauri Command) │
    └─────────────────┘ └──────────┘ └─────────────────┘
```

### 1.3 用户场景

| 场景 | 功能 |
|------|------|
| 首次启动 | 自动扫描网络，展示发现的 ESP32 设备 |
| 日常监控 | 实时查看节点在线状态、服务器运行状况 |
| 快速操作 | 通过 Quick Actions 跳转到刷写/OTA/WASM 页面 |
| 故障排查 | 查看服务器 PID、端口占用、节点最后在线时间 |

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能模块 | 目的 | 关键实现 |
|----------|------|----------|
| **统计卡片** | 可视化展示节点和服务器状态 | `StatCard` 组件 + `useCountUp` 动画 |
| **节点发现** | 发现局域网内的 ESP32 CSI 节点 | `handleScan()` → `discover_nodes` Tauri 命令 |
| **服务器监控** | 监控感知服务器进程状态 | `fetchServerStatus()` → `server_status` 命令 |
| **快速操作** | 一键导航到常用功能页面 | `QuickAction` 组件 + `onNavigate` 回调 |
| **节点卡片** | 展示单个节点的详细信息 | `NodeDashCard` 组件 |

### 2.2 核心状态管理

```typescript
// Dashboard.tsx 内部状态
const [nodes, setNodes] = useState<DiscoveredNode[]>([]);           // 发现的节点列表
const [serverStatus, setServerStatus] = useState<ServerStatus | null>(null);  // 服务器状态
const [scanning, setScanning] = useState(false);                    // 扫描中状态
const [scanError, setScanError] = useState<string | null>(null);    // 扫描错误信息
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 节点发现流程

```
用户点击 "Scan Network"
        │
        ▼
┌───────────────────┐
│   handleScan()    │  设置 scanning=true, 清空错误
└─────────┬─────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│  import("@tauri-apps/api/core").invoke  │  动态导入 Tauri API
│  command: "discover_nodes"              │  
│  args: { timeoutMs: 3000 }              │  默认 3 秒超时
└─────────┬───────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│    rust: discovery.rs::discover_nodes   │  并发执行 mDNS + UDP
│    - discover_via_mdns()                │  扫描 _ruview._udp.local.
│    - discover_via_udp()                 │  广播端口 5006
└─────────┬───────────────────────────────┘
          │
          ▼
┌───────────────────┐
│   setNodes(found) │  更新 React 状态
│   setScanning(false)
└───────────────────┘
```

#### 3.1.2 服务器状态检查流程

```
组件挂载 / 用户触发
        │
        ▼
┌───────────────────┐
│ fetchServerStatus()│
└─────────┬─────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│  invoke("server_status")                │
└─────────┬───────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│    rust: server.rs::server_status       │
│    - 检查 AppState.server.running       │
│    - sysinfo 查询进程资源占用            │
│    - 返回 PID, 端口, 内存, CPU           │
└─────────┬───────────────────────────────┘
          │
          ▼
┌───────────────────┐
│ setServerStatus() │  更新服务器状态卡片
└───────────────────┘
```

### 3.2 数据结构

#### 3.2.1 TypeScript 类型定义

```typescript
// Dashboard.tsx 内部类型
interface DiscoveredNode {
  ip: string;                    // 节点 IP 地址
  mac: string | null;            // MAC 地址（可能为空）
  hostname: string | null;       // 主机名
  node_id: number;               // 节点 ID
  firmware_version: string | null;  // 固件版本
  health: HealthStatus;          // 健康状态: "online" | "offline" | "degraded" | "unknown"
  last_seen: string;             // ISO 8601 格式最后在线时间
}

interface ServerStatus {
  running: boolean;              // 服务器是否运行中
  pid: number | null;            // 进程 ID
  http_port: number | null;      // HTTP 端口
  ws_port: number | null;        // WebSocket 端口
}

// 页面导航类型
type Page = "dashboard" | "discovery" | "nodes" | "flash" | "ota" | "wasm" | "sensing" | "mesh" | "settings";

interface DashboardProps {
  onNavigate?: (page: Page) => void;  // 导航回调，由 App.tsx 传入
}
```

#### 3.2.2 Rust 对应数据结构

```rust
// domain/node.rs
pub struct DiscoveredNode {
    pub ip: String,
    pub mac: Option<String>,
    pub hostname: Option<String>,
    pub node_id: u8,
    pub firmware_version: Option<String>,
    pub health: HealthStatus,  // Online, Offline, Degraded
    pub last_seen: String,
    pub chip: Chip,            // Esp32, Esp32s2, Esp32s3, Esp32c3, Esp32c6
    pub mesh_role: MeshRole,   // Coordinator, Node, Aggregator
    pub discovery_method: DiscoveryMethod,  // Mdns, UdpProbe, HttpSweep, Manual
    pub tdm_slot: Option<u8>,
    pub tdm_total: Option<u8>,
    pub edge_tier: Option<u8>,
    pub uptime_secs: Option<u64>,
    pub capabilities: Option<NodeCapabilities>,  // wasm, ota, csi
    pub friendly_name: Option<String>,
    pub notes: Option<String>,
}

// commands/server.rs
pub struct ServerStatusResponse {
    pub running: bool,
    pub pid: Option<u32>,
    pub http_port: Option<u16>,
    pub ws_port: Option<u16>,
    pub udp_port: Option<u16>,
    pub memory_mb: Option<f64>,
    pub cpu_percent: Option<f32>,
    pub uptime_secs: Option<u64>,
}
```

### 3.3 协议与命令

#### 3.3.1 Tauri Invoke 命令

| 命令名 | 参数 | 返回值 | 用途 |
|--------|------|--------|------|
| `discover_nodes` | `{ timeoutMs: number }` | `DiscoveredNode[]` | 发现网络节点 |
| `server_status` | 无 | `ServerStatusResponse` | 获取服务器状态 |

#### 3.3.2 底层发现协议

**mDNS 发现**:
- 服务类型: `_ruview._udp.local.`
- 解析 TXT 记录获取节点元数据: chip, role, tdm_slot, version 等

**UDP 发现**:
- 广播地址: `255.255.255.255:5006`
- 信标魔数: `RUVIEW_BEACON`
- 响应格式: `RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>`

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
Dashboard.tsx
├── 导入依赖
│   ├── "react" (useEffect, useState, useRef)
│   ├── "../components/StatusBadge" → StatusBadge.tsx
│   └── "../types" → types.ts (HealthStatus)
│
├── 子组件定义
│   ├── useCountUp()        # 数字动画 Hook
│   ├── StatCard()          # 统计卡片组件
│   ├── PortTag()           # 端口标签组件
│   ├── QuickAction()       # 快速操作按钮
│   ├── NodeDashCard()      # 节点卡片组件
│   └── KV()                # 键值对展示组件
│
├── Tauri 命令调用
│   ├── handleScan() 
│   │   └── invoke("discover_nodes") 
│   │       └── rust: commands/discovery.rs::discover_nodes()
│   │           ├── discover_via_mdns() → mdns-sd crate
│   │           └── discover_via_udp() → UdpSocket
│   │
│   └── fetchServerStatus()
│       └── invoke("server_status")
│           └── rust: commands/server.rs::server_status()
│               └── sysinfo crate 查询进程
│
└── 父组件传入
    └── onNavigate() ← App.tsx::navigateTo()
        └── 切换页面: flash, ota, wasm, etc.
```

### 4.2 文件引用清单

| 文件路径 | 用途 |
|----------|------|
| `ui/src/pages/Dashboard.tsx` | **本文件** - 主仪表盘组件 |
| `ui/src/components/StatusBadge.tsx` | 状态徽章组件，显示 online/offline/degraded |
| `ui/src/types.ts` | TypeScript 类型定义，HealthStatus 等 |
| `ui/src/App.tsx` | 父组件，传入 onNavigate 回调 |
| `src/commands/discovery.rs` | Rust 后端 - 节点发现命令实现 |
| `src/commands/server.rs` | Rust 后端 - 服务器管理命令实现 |
| `src/domain/node.rs` | Rust 领域模型 - DiscoveredNode 等 |
| `src/state.rs` | Rust 全局状态 - AppState, DiscoveryState, ServerState |
| `src/lib.rs` | Tauri 命令注册入口 |

### 4.3 关键代码片段

#### 4.3.1 节点发现调用

```typescript
// Dashboard.tsx:34-50
const handleScan = async () => {
  setScanning(true);
  setScanError(null);
  try {
    const { invoke } = await import("@tauri-apps/api/core");
    const found = await invoke<DiscoveredNode[]>("discover_nodes", { timeoutMs: 3000 });
    setNodes(found);
    if (found.length === 0) {
      setScanError("No nodes found. Ensure ESP32 devices are powered on and connected to the network.");
    }
  } catch (err) {
    console.error("Discovery failed:", err);
    setScanError(`Scan failed: ${err instanceof Error ? err.message : String(err)}`);
  } finally {
    setScanning(false);
  }
};
```

#### 4.3.2 服务器状态调用

```typescript
// Dashboard.tsx:52-60
const fetchServerStatus = async () => {
  try {
    const { invoke } = await import("@tauri-apps/api/core");
    const status = await invoke<ServerStatus>("server_status");
    setServerStatus(status);
  } catch (err) {
    console.error("Server status check failed:", err);
  }
};
```

#### 4.3.3 数字动画 Hook

```typescript
// Dashboard.tsx:203-221
function useCountUp(target: number, duration = 600): number {
  const [current, setCurrent] = useState(0);
  const prevTarget = useRef(0);
  useEffect(() => {
    const start = prevTarget.current;
    prevTarget.current = target;
    if (target === start) return;
    const startTime = performance.now();
    const tick = (now: number) => {
      const elapsed = now - startTime;
      const progress = Math.min(elapsed / duration, 1);
      const eased = 1 - Math.pow(1 - progress, 3); // ease-out cubic
      setCurrent(Math.round(start + (target - start) * eased));
      if (progress < 1) requestAnimationFrame(tick);
    };
    requestAnimationFrame(tick);
  }, [target, duration]);
  return current;
}
```

---

## 5. 依赖与外部交互

### 5.1 前端依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| react | ^18.3.1 | UI 框架 |
| @tauri-apps/api | ^2.0.0 | Tauri 核心 API (invoke) |

### 5.2 Rust 后端依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| tauri | 2 | 桌面应用框架 |
| mdns-sd | 0.11 | mDNS 服务发现 |
| tokio | workspace | 异步运行时 |
| sysinfo | 0.32 | 进程监控 |
| chrono | 0.4 | 时间处理 |

### 5.3 外部系统交互

```
┌─────────────────┐
│  Dashboard.tsx  │
└────────┬────────┘
         │ Tauri invoke
         ▼
┌─────────────────────────────────────────────────────────────┐
│                     Rust Backend                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   mDNS      │  │    UDP      │  │   Sensing Server    │ │
│  │  (mdns-sd)  │  │  (port 5006)│  │   (Child Process)   │ │
│  └──────┬──────┘  └──────┬──────┘  └─────────────────────┘ │
└─────────┼────────────────┼──────────────────────────────────┘
          │                │
          ▼                ▼
   ESP32 mDNS广播      UDP Beacon
   _ruview._udp       RUVIEW_BEACON
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| **扫描超时硬编码** | `timeoutMs: 3000` 固定为 3 秒 | 大型网络可能无法完成发现 |
| **无自动刷新** | 组件挂载后只扫描一次 | 节点状态可能过时 |
| **错误处理简单** | 仅显示字符串错误信息 | 用户无法区分网络/权限问题 |
| **MAC 去重依赖** | 节点按 MAC 去重，MAC 为空时可能重复 | 显示重复节点 |
| **服务器状态不同步** | 手动 kill 服务器进程后状态不一致 | 显示错误状态 |

### 6.2 边界情况

1. **空节点列表**: 显示 Empty State，提示用户点击扫描
2. **服务器未运行**: ServerStatus 显示 "Stopped"，颜色为 error 红色
3. **浏览器环境**: Tauri API 动态导入失败时静默处理（App.tsx 有保护）
4. **快速多次点击**: `scanning` 状态防止重复触发

### 6.3 改进建议

#### 6.3.1 功能增强

```typescript
// 建议: 添加自动轮询
useEffect(() => {
  handleScan();
  fetchServerStatus();
  
  // 自动刷新
  const interval = setInterval(() => {
    fetchServerStatus();
    // 可选: handleScan() 用于节点发现
  }, 30000); // 30 秒刷新一次
  
  return () => clearInterval(interval);
}, []);
```

#### 6.3.2 可配置扫描超时

```typescript
// 建议: 允许用户选择扫描时长
const SCAN_DURATIONS = [
  { label: "Quick (3s)", value: 3000 },
  { label: "Normal (5s)", value: 5000 },
  { label: "Thorough (10s)", value: 10000 },
];
```

#### 6.3.3 错误分类处理

```typescript
// 建议: 区分错误类型
interface ScanError {
  type: "network" | "permission" | "timeout" | "unknown";
  message: string;
  suggestion: string;
}
```

#### 6.3.4 使用共享 Hooks

当前 Dashboard.tsx 自行管理节点和服务器状态，而项目已有 `useNodes.ts` 和 `useServer.ts` Hooks：

```typescript
// 当前实现 (Dashboard.tsx 内部管理)
const [nodes, setNodes] = useState<DiscoveredNode[]>([]);

// 建议: 复用现有 Hooks
const { nodes, isScanning, error, scan, onlineCount } = useNodes({
  pollInterval: 30_000,
  autoScan: true,
});
const { status: serverStatus, isRunning } = useServer({
  pollInterval: 5_000,
});
```

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★☆ | 清晰的组件拆分，内联样式使用 CSS 变量 |
| 可维护性 | ★★★☆☆ | 状态管理分散，建议复用 useNodes/useServer |
| 性能 | ★★★★☆ | useCountUp 使用 requestAnimationFrame，无内存泄漏 |
| 类型安全 | ★★★★★ | 完整的 TypeScript 类型定义 |
| 测试覆盖 | ★★☆☆☆ | 无单元测试，依赖 Rust 后端测试 |

---

## 7. 附录

### 7.1 相关测试

Rust 后端测试位于:
- `src/commands/discovery.rs:509-540` - 信标解析测试、ESP32 兼容性检测测试
- `src/commands/server.rs:384-403` - 服务器配置测试
- `src/state.rs:141-207` - 应用状态管理测试

### 7.2 配置项

| 配置 | 默认值 | 位置 |
|------|--------|------|
| 发现超时 | 3000ms | Dashboard.tsx 硬编码 |
| mDNS 服务类型 | `_ruview._udp.local.` | discovery.rs |
| UDP 发现端口 | 5006 | discovery.rs |
| 服务器 HTTP 端口 | 8080 | useServer.ts |
| 服务器 WS 端口 | 8765 | useServer.ts |

### 7.3 版本信息

- **UI 版本**: 0.4.4 (package.json)
- **Tauri 版本**: 2.x
- **React 版本**: 18.3.1
