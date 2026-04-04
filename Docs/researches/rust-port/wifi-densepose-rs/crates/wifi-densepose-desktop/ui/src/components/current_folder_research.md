# 组件目录研究文档

## 目录信息

- **目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/components`
- **研究时间**: 2026-04-05
- **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 整体定位

该目录包含 RuView Desktop 应用的 React UI 组件库，是 Tauri v2 桌面应用的前端核心组件层。这些组件服务于 ESP32 WiFi DensePose 设备的发现、管理、固件刷写、OTA 更新和网格网络可视化等功能。

### 1.2 组件职责划分

| 组件 | 职责 |
|------|------|
| `NodeCard.tsx` | 节点信息卡片展示，用于网格网络中单个 ESP32 设备的详细信息呈现 |
| `Sidebar.tsx` | 侧边导航栏，提供应用主要功能页面的导航入口（独立变体） |
| `StatusBadge.tsx` | 状态徽章组件，统一展示节点健康状态（online/offline/degraded/unknown） |

### 1.3 架构层级

```
App.tsx (主应用容器)
├── Sidebar (内联实现于 App.tsx，非 components/Sidebar.tsx)
├── Main Content Area
│   ├── Dashboard.tsx
│   ├── Nodes.tsx
│   ├── FlashFirmware.tsx
│   ├── OtaUpdate.tsx
│   ├── MeshView.tsx
│   ├── Settings.tsx
│   └── ...其他页面
└── Status Bar

components/
├── NodeCard.tsx ───────→ 被 Dashboard.tsx, Nodes.tsx 引用
├── Sidebar.tsx ────────→ 独立变体（当前未被主 App.tsx 使用）
└── StatusBadge.tsx ────→ 被 NodeCard.tsx, Nodes.tsx, Dashboard.tsx 引用
```

---

## 2. 功能点目的

### 2.1 NodeCard - 节点信息卡片

**核心功能**: 展示单个 ESP32 节点的完整信息概览

**展示字段**:
- 基础信息: 友好名称/主机名/节点ID、IP 地址
- 硬件信息: MAC 地址、芯片类型(ESP32/ESP32-S3等)、固件版本
- 网络角色: Mesh 角色(coordinator/node/aggregator)、TDM 时隙分配、边缘层级
- 状态信息: 健康状态(通过 StatusBadge)、运行时间、最后在线时间

**交互特性**:
- 可点击展开（通过 `onClick` 回调）
- 悬停效果：边框高亮、背景变化
- 离线节点透明度降低（opacity: 0.6）

**格式化工具函数**:
- `formatUptime()`: 将秒数转换为 "Xd Xh Xm" 或 "Xs" 格式
- `formatLastSeen()`: 将 ISO 时间转换为相对时间（"just now", "5m ago" 等）

### 2.2 Sidebar - 侧边导航栏（独立变体）

**核心功能**: 提供应用页面导航（此变体为独立实现，与 App.tsx 内联的导航不同）

**导航项** (DEFAULT_NAV_ITEMS):
| ID | 标签 | 图标 |
|----|------|------|
| dashboard | Dashboard | 四格布局 SVG |
| nodes | Nodes | 三点连接 SVG |
| flash | Flash | 闪电 SVG |
| server | Server | 服务器 SVG |
| settings | Settings | 齿轮 SVG |

**视觉特性**:
- 固定宽度 200px
- 深色主题（#12121a 背景）
- 激活项：左侧紫色边框 + 淡紫背景
- 悬停效果：背景高亮
- 底部版本号显示（v0.3.0）

**注意**: 当前主应用 `App.tsx` 使用内联导航实现，此 Sidebar 组件为备用/独立变体。

### 2.3 StatusBadge - 状态徽章

**核心功能**: 统一展示和区分节点的健康状态

**状态映射**:
| 状态 | 颜色变量 | 标签 | 视觉效果 |
|------|----------|------|----------|
| online | --status-online (#3fb950) | Online | 发光效果（双阴影） |
| offline | --status-error (#f85149) | Offline | 无发光 |
| degraded | --status-warning (#d29922) | Degraded | 轻微发光 |
| unknown | --text-muted (#484f58) | Unknown | 无发光 |

**尺寸变体**:
- `sm`: 字体 11px, padding 2px 8px, 圆点 6px
- `md`: 字体 13px, padding 4px 12px, 圆点 8px
- `lg`: 字体 15px, padding 6px 16px, 圆点 10px

**设计特点**:
- 左侧彩色圆点指示器
- 圆角胶囊形状（border-radius: 9999px）
- 半透明背景（rgba(255,255,255,0.04)）

---

## 3. 具体技术实现

### 3.1 关键技术栈

- **框架**: React 18 + TypeScript
- **构建工具**: Vite（通过 Tauri 集成）
- **样式方案**: CSS 变量 + 内联样式（无 CSS-in-JS 库）
- **IPC 通信**: Tauri v2 `@tauri-apps/api/core` 的 `invoke()`
- **事件监听**: Tauri v2 `@tauri-apps/api/event` 的 `listen()`

### 3.2 类型系统

核心类型定义在 `../types.ts`，与 Rust 后端通过 serde 序列化对齐：

```typescript
// 健康状态枚举
export type HealthStatus = "online" | "offline" | "degraded" | "unknown";

// 节点实体
export interface Node {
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
  last_seen: string; // ISO 8601
  health: HealthStatus;
  chip: Chip;
  mesh_role: MeshRole;
  capabilities: NodeCapabilities | null;
  friendly_name: string | null;
  notes: string | null;
}
```

### 3.3 关键流程

#### 3.3.1 节点发现流程

```
UI (useNodes hook)
  └── invoke("discover_nodes", { timeoutMs: 5000 })
      └── Rust: discovery.rs::discover_nodes()
          ├── discover_via_mdns() ──→ mDNS 浏览 (_ruview._udp.local.)
          └── discover_via_udp() ───→ UDP 广播 (port 5006)
              └── 合并结果，按 MAC 去重
```

**mDNS 服务类型**: `_ruview._udp.local.`
**UDP 发现端口**: 5006
**信标魔数**: `RUVIEW_BEACON`

#### 3.3.2 固件刷写流程

```
FlashFirmware.tsx
  ├── Step 1: 选择串口 (invoke "list_serial_ports")
  ├── Step 2: 选择固件文件 (Tauri dialog plugin)
  └── Step 3: 执行刷写
      └── invoke("flash_firmware", { port, firmwarePath, chip, baud })
          └── Rust: flash.rs::flash_firmware()
              └── 调用 espflash CLI 工具
                  └── 实时进度通过 Tauri Event "flash-progress" 推送
```

**支持的芯片**: ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6
**默认波特率**: 921600
**进度事件**: `flash-progress` (FlashProgress 结构体)

#### 3.3.3 OTA 更新流程

```
OtaUpdate.tsx
  ├── 发现节点 (invoke "discover_nodes")
  ├── 选择固件文件
  ├── 单节点/批量模式选择
  └── 执行更新
      ├── 单节点: invoke("ota_update", { nodeIp, firmwarePath, psk })
      └── 批量: invoke("batch_ota_update", { nodeIps, firmwarePath, psk })
```

**策略类型**:
- `sequential`: 顺序更新
- `tdm_safe`: 考虑 TDM 时隙的安全更新
- `parallel`: 并行更新

### 3.4 数据结构

#### 3.4.1 节点注册表（Rust 后端）

```rust
// domain/node.rs
pub struct NodeRegistry {
    nodes: HashMap<MacAddress, DiscoveredNode>,
}

impl NodeRegistry {
    pub fn upsert(&mut self, mac: MacAddress, node: DiscoveredNode);
    pub fn get(&self, mac: &MacAddress) -> Option<&DiscoveredNode>;
    pub fn all(&self) -> Vec<&DiscoveredNode>;
}
```

#### 3.4.2 应用状态（Tauri State）

```rust
// state.rs
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,   // 节点发现状态
    pub server: Mutex<ServerState>,         // 感知服务器进程状态
    pub flash: Mutex<FlashState>,           // 刷写进度状态
    pub ota: Mutex<OtaState>,               // OTA 更新状态
    pub settings: Mutex<SettingsState>,     // 应用设置状态
}
```

### 3.5 设计系统（CSS 变量）

定义在 `design-system.css` 中，ADR-053 规范：

**背景层级**:
```css
--bg-base: #0d1117;      /* 最深背景 */
--bg-surface: #161b22;   /* 卡片/面板 */
--bg-elevated: #1c2333;  /* 提升层级 */
--bg-hover: #242d3d;     /* 悬停状态 */
--bg-active: #2d3748;    /* 激活状态 */
```

**状态颜色**:
```css
--status-online: #3fb950;   /* 绿色 */
--status-warning: #d29922;  /* 黄色 */
--status-error: #f85149;    /* 红色 */
--status-info: #58a6ff;     /* 蓝色 */
```

**强调色**:
```css
--accent: #7c3aed;        /* 紫色主色 */
--accent-hover: #6d28d9;  /* 悬停 */
--accent-glow: rgba(124, 58, 237, 0.15); /* 发光效果 */
```

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件

| 文件 | 行数 | 导出 | 引用方 |
|------|------|------|--------|
| `NodeCard.tsx` | 158 | `NodeCard` | `Dashboard.tsx`, `Nodes.tsx` |
| `Sidebar.tsx` | 152 | `Sidebar`, `NavItem`, `DEFAULT_NAV_ITEMS` | （独立变体） |
| `StatusBadge.tsx` | 59 | `StatusBadge` | `NodeCard.tsx`, `Nodes.tsx`, `Dashboard.tsx` |

### 4.2 核心依赖文件

| 文件路径 | 职责 |
|----------|------|
| `../types.ts` | TypeScript 类型定义，与 Rust 结构对齐 |
| `../hooks/useNodes.ts` | 节点发现逻辑封装（轮询、状态管理） |
| `../hooks/useServer.ts` | 感知服务器状态管理 |
| `../design-system.css` | 设计系统 CSS 变量和工具类 |
| `../App.tsx` | 主应用组件，页面路由和布局 |

### 4.3 Rust 后端命令映射

| UI 调用 | Rust 命令 | 文件 |
|---------|-----------|------|
| `invoke("discover_nodes")` | `discover_nodes` | `src/commands/discovery.rs:34` |
| `invoke("list_serial_ports")` | `list_serial_ports` | `src/commands/discovery.rs:278` |
| `invoke("flash_firmware")` | `flash_firmware` | `src/commands/flash.rs:21` |
| `invoke("ota_update")` | `ota_update` | `src/commands/ota.rs` |
| `invoke("batch_ota_update")` | `batch_ota_update` | `src/commands/ota.rs` |
| `invoke("start_server")` | `start_server` | `src/commands/server.rs:74` |
| `invoke("stop_server")` | `stop_server` | `src/commands/server.rs:150` |
| `invoke("server_status")` | `server_status` | `src/commands/server.rs:249` |

### 4.4 页面组件

| 文件 | 功能 |
|------|------|
| `pages/Dashboard.tsx` | 仪表盘：统计卡片、节点列表、快捷操作 |
| `pages/Nodes.tsx` | 节点管理：表格视图、展开详情 |
| `pages/FlashFirmware.tsx` | 固件刷写：三步向导、进度显示 |
| `pages/OtaUpdate.tsx` | OTA 更新：单节点/批量模式 |
| `pages/MeshView.tsx` | 网格可视化：Canvas 力导向图 |
| `pages/Settings.tsx` | 应用设置：服务器配置、安全设置 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

**Tauri 官方插件**:
```json
{
  "@tauri-apps/api": "^2.0",
  "@tauri-apps/plugin-dialog": "^2.0"
}
```

**Rust 依赖** (Cargo.toml):
```toml
tauri = { version = "2", ... }
tauri-plugin-shell = "2"
tauri-plugin-dialog = "2"
mdns-sd = "0.11"        # mDNS 发现
flume = "0.11"          # 通道通信
tokio-serial = "5.4"    # 串口通信
reqwest = "0.12"        # HTTP 客户端
sha2 = "0.10"           # 固件哈希
hmac = "0.12"           # OTA 认证
sysinfo = "0.32"        # 进程管理
```

### 5.2 外部工具依赖

| 工具 | 用途 | 检查命令 |
|------|------|----------|
| `espflash` | ESP32 固件刷写 | `invoke("check_espflash")` |
| `sensing-server` | 感知服务器二进制 | 自动查找（资源目录/PATH） |

### 5.3 网络协议

| 协议 | 端口 | 用途 |
|------|------|------|
| mDNS | 5353/UDP | 服务发现 (_ruview._udp.local.) |
| UDP Beacon | 5006/UDP | 节点发现广播 |
| HTTP | 8080 (可配置) | 感知服务器 REST API |
| WebSocket | 8765 (可配置) | 实时数据流 |
| UDP Data | 5005 (可配置) | CSI 数据接收 |

### 5.4 串口芯片支持

自动识别以下 USB-to-Serial 芯片：
- **CP210x** (Silicon Labs): VID 0x10C4, PID 0xEA60/0xEA70
- **CH340/CH341** (QinHeng): VID 0x1A86, PID 0x7523/0x5523
- **FTDI**: VID 0x0403, PID 0x6001/0x6010/0x6011/0x6014/0x6015
- **ESP32-S2/S3 Native USB**: VID 0x303A

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Sidebar 组件冗余

**问题**: `Sidebar.tsx` 与 `App.tsx` 内联的导航实现存在重复代码。

**影响**: 维护成本增加，样式可能不一致。

**建议**: 统一使用 `Sidebar.tsx` 组件，或将导航配置抽离为共享模块。

#### 6.1.2 样式内联化

**问题**: 组件大量使用内联 `style` 对象，缺乏 CSS 模块化。

**影响**:
- 样式复用困难
- 难以主题化
- 运行时性能开销

**建议**: 迁移到 CSS Modules 或 Tailwind CSS。

#### 6.1.3 错误处理不完整

**问题**: 部分异步调用缺少错误边界处理。

**代码示例** (App.tsx:83-85):
```typescript
try {
  // ...
} catch {
  // Tauri not available (browser preview) — leave defaults
}
```

**建议**: 添加用户可见的错误提示，而非静默失败。

### 6.2 边界限制

#### 6.2.1 浏览器预览限制

当 Tauri API 不可用时（浏览器预览模式）：
- 节点发现不可用
- 固件刷写不可用
- OTA 更新不可用
- 服务器控制不可用

**当前处理**: 静默捕获异常，显示默认状态。

#### 6.2.2 平台差异

| 功能 | Windows | macOS | Linux |
|------|---------|-------|-------|
| 串口发现 | 完整支持 | 完整支持 | 完整支持 |
| 串口回退 | 否 | 是 (/dev/cu.usb*) | 是 (/dev/ttyUSB*) |
| 进程信号 | 有限 | SIGTERM/SIGKILL | SIGTERM/SIGKILL |

#### 6.2.3 固件刷写依赖

- 必须安装 `espflash` 工具
- 需要物理串口连接
- 不支持无线刷写

### 6.3 改进建议

#### 6.3.1 组件层优化

1. **统一导航组件**
   - 将 `App.tsx` 内联导航迁移到 `Sidebar.tsx`
   - 添加 `activeId` 和 `onNavigate` 的强类型约束

2. **NodeCard 增强**
   - 添加操作按钮（重启、配置 WiFi、查看日志）
   - 支持拖拽排序
   - 添加信号强度指示（RSSI）

3. **StatusBadge 扩展**
   - 添加 `pulse` 动画选项
   - 支持自定义颜色映射

#### 6.3.2 性能优化

1. **虚拟列表**: 节点数量大时使用 `react-window`
2. **防抖搜索**: 节点过滤添加防抖
3. **Web Worker**: 大数据处理移至 Worker

#### 6.3.3 可访问性

1. 添加 ARIA 标签
2. 支持键盘导航
3. 高对比度主题支持

#### 6.3.4 测试覆盖

当前测试位于 Rust 后端，前端缺少：
- 组件单元测试（建议 Vitest + React Testing Library）
- E2E 测试（建议 Playwright）

### 6.4 技术债务

| 项目 | 优先级 | 描述 |
|------|--------|------|
| 版本号同步 | 中 | `Sidebar.tsx` 硬编码 v0.3.0，与 `version.ts` 的 v0.4.4 不同步 |
| 类型重复 | 低 | `DiscoveredNode` 在多处重复定义 |
| 魔法数字 | 低 | 轮询间隔、超时时间应配置化 |

---

## 附录：文件树

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/
├── components/
│   ├── NodeCard.tsx          # 节点信息卡片
│   ├── Sidebar.tsx           # 侧边导航栏（独立变体）
│   └── StatusBadge.tsx       # 状态徽章
├── hooks/
│   ├── useNodes.ts           # 节点发现 Hook
│   └── useServer.ts          # 服务器状态 Hook
├── pages/
│   ├── Dashboard.tsx         # 仪表盘
│   ├── EdgeModules.tsx       # WASM 边缘模块
│   ├── FlashFirmware.tsx     # 固件刷写
│   ├── MeshView.tsx          # 网格拓扑可视化
│   ├── NetworkDiscovery.tsx  # 网络发现
│   ├── Nodes.tsx             # 节点列表
│   ├── OtaUpdate.tsx         # OTA 更新
│   ├── Sensing.tsx           # 感知数据
│   └── Settings.tsx          # 应用设置
├── App.tsx                   # 主应用组件
├── design-system.css         # 设计系统
├── main.tsx                  # 应用入口
├── types.ts                  # TypeScript 类型
└── version.ts                # 版本常量
```
