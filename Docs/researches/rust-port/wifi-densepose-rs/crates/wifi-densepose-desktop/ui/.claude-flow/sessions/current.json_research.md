# current.json 研究文档

## 文件基本信息

| 属性 | 值 |
|------|-----|
| **文件路径** | `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/.claude-flow/sessions/current.json` |
| **文件类型** | JSON (Claude Flow 会话状态文件) |
| **所属项目** | RuView Desktop (WiFi DensePose Rust Port) |
| **版本** | v0.4.4 |

---

## 1. 场景与职责

### 1.1 上下文定位

`current.json` 是 **Claude Flow** 智能开发助手在 RuView Desktop 项目中的**会话状态持久化文件**。它位于 Tauri + React 技术栈的桌面应用 UI 层，记录了 Claude Flow 与当前工作目录交互的会话元数据。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **会话标识** | 唯一标识当前 Claude Flow 工作会话 (`session-1773103750755`) |
| **工作目录追踪** | 记录会话启动时的工作目录 (`cwd`) |
| **编辑统计** | 追踪会话期间的代码编辑次数、命令执行次数、任务数 |
| **错误监控** | 记录会话期间发生的错误数量 |
| **时间戳记录** | ISO 8601 格式的会话启动时间 |

### 1.3 业务场景

```
┌─────────────────────────────────────────────────────────────┐
│                    RuView Desktop 应用                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Tauri (Rust Backend)                    │   │
│  │  • Node Discovery    • Firmware Flashing            │   │
│  │  • OTA Updates       • WASM Module Management       │   │
│  │  • Sensing Server    • Mesh Network                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                         ↑↓ IPC                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │           React + TypeScript Frontend                │   │
│  │  • Dashboard         • Network Discovery            │   │
│  │  • Nodes View        • Flash Firmware               │   │
│  │  • OTA Update        • Edge Modules                 │   │
│  │  • Sensing           • Mesh View                    │   │
│  └─────────────────────────────────────────────────────┘   │
│                         ↓                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              .claude-flow/ 目录                      │   │
│  │  • daemon-state.json  ← 守护进程状态                │   │
│  │  • sessions/current.json ← 本会话文件               │   │
│  │  • data/pending-insights.jsonl ← 待处理洞察         │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 会话管理

`current.json` 作为 Claude Flow 会话的**轻量级状态容器**，服务于以下功能：

1. **会话恢复**: 当 Claude Flow 重新连接到工作目录时，可识别是否延续现有会话
2. **指标追踪**: 记录开发活动的量化指标（编辑、命令、任务、错误）
3. **审计追踪**: 为后续分析提供时间戳和上下文信息

### 2.2 数据结构

```typescript
interface ClaudeFlowSession {
  // 唯一会话标识符
  id: string;              // 格式: session-{timestamp}
  
  // 会话启动时间 (ISO 8601 UTC)
  startedAt: string;       // e.g., "2026-03-10T00:49:10.755Z"
  
  // 工作目录 (绝对路径)
  cwd: string;             // e.g., "/Users/cohen/GitHub/ruvnet/RuView/..."
  
  // 扩展上下文 (预留)
  context: Record<string, unknown>;
  
  // 会话指标统计
  metrics: {
    edits: number;         // 文件编辑次数
    commands: number;      // 执行的 shell 命令数
    tasks: number;         // 完成的任务数
    errors: number;        // 发生的错误数
  };
}
```

### 2.3 关联文件

| 文件 | 路径 | 作用 |
|------|------|------|
| `current.json` | `.claude-flow/sessions/current.json` | 当前活跃会话状态 |
| `daemon-state.json` | `.claude-flow/daemon-state.json` | 守护进程运行时状态 |
| `pending-insights.jsonl` | `.claude-flow/data/pending-insights.jsonl` | 待处理的代码洞察 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 会话生命周期

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  会话启动   │────▶│  活动追踪   │────▶│  会话结束   │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │
       ▼                   ▼                   ▼
  生成 session-id    更新 metrics      归档或清理
  记录 startedAt     (edits++,         数据
  捕获 cwd           commands++,       
                     tasks++,          
                     errors++)         
```

#### 指标更新流程

```javascript
// 伪代码：metrics 更新逻辑
function onFileEdit(filePath) {
  const session = readJson('current.json');
  session.metrics.edits++;
  writeJson('current.json', session);
  
  // 同时记录到 pending-insights.jsonl
  appendLine('pending-insights.jsonl', {
    type: 'edit',
    file: filePath,
    timestamp: Date.now(),
    sessionId: session.id
  });
}
```

### 3.2 数据结构详解

#### 当前会话数据示例

```json
{
  "id": "session-1773103750755",
  "startedAt": "2026-03-10T00:49:10.755Z",
  "cwd": "/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui",
  "context": {},
  "metrics": {
    "edits": 14,
    "commands": 0,
    "tasks": 0,
    "errors": 0
  }
}
```

#### 字段解析

| 字段 | 类型 | 示例值 | 说明 |
|------|------|--------|------|
| `id` | string | `session-1773103750755` | Unix 时间戳(毫秒)作为后缀确保唯一性 |
| `startedAt` | ISO 8601 | `2026-03-10T00:49:10.755Z` | UTC 时间，对应 id 中的时间戳 |
| `cwd` | string | 绝对路径 | 会话启动时的工作目录 |
| `context` | object | `{}` | 扩展字段，当前未使用 |
| `metrics.edits` | number | `14` | 已记录 14 次文件编辑操作 |
| `metrics.commands` | number | `0` | 尚未执行 shell 命令 |
| `metrics.tasks` | number | `0` | 尚未完成任务 |
| `metrics.errors` | number | `0` | 尚未发生错误 |

### 3.3 协议与命令

#### 文件 I/O 协议

| 操作 | 方式 | 说明 |
|------|------|------|
| 读取 | `fs.readFileSync` | 会话启动时加载 |
| 写入 | `fs.writeFileSync` | 指标更新时原子写入 |
| 格式 | JSON (UTF-8) | 人类可读，便于调试 |

#### 与 pending-insights.jsonl 的关系

`current.json` 提供**聚合指标**，而 `pending-insights.jsonl` 提供**详细事件流**：

```jsonl
// pending-insights.jsonl 示例
{"type":"edit","file":"unknown","timestamp":1772835768740,"sessionId":null}
{"type":"edit","file":"unknown","timestamp":1772835786050,"sessionId":null}
...
```

注意：当前 `pending-insights.jsonl` 中的 `sessionId` 为 `null`，说明这些事件可能是在会话外记录的，或会话 ID 关联尚未实现。

---

## 4. 关键代码路径与文件引用

### 4.1 项目结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/
├── .claude-flow/
│   ├── daemon-state.json          # 守护进程状态
│   ├── data/
│   │   └── pending-insights.jsonl # 待处理洞察
│   └── sessions/
│       └── current.json           # 【目标文件】
├── .vite/                         # Vite 缓存
├── src/
│   ├── App.tsx                    # 主应用组件
│   ├── main.tsx                   # 入口点
│   ├── version.ts                 # 版本常量
│   ├── types.ts                   # TypeScript 类型定义
│   ├── design-system.css          # 设计系统样式
│   ├── components/                # 可复用组件
│   │   ├── NodeCard.tsx
│   │   ├── Sidebar.tsx
│   │   └── StatusBadge.tsx
│   ├── hooks/                     # 自定义 Hooks
│   │   ├── useNodes.ts
│   │   └── useServer.ts
│   └── pages/                     # 页面组件
│       ├── Dashboard.tsx
│       ├── NetworkDiscovery.tsx
│       ├── Nodes.tsx
│       ├── FlashFirmware.tsx
│       ├── OtaUpdate.tsx
│       ├── EdgeModules.tsx
│       ├── Sensing.tsx
│       ├── MeshView.tsx
│       └── Settings.tsx
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

### 4.2 核心文件引用

#### 类型定义 (`src/types.ts`)

```typescript
// 与 current.json 上下文相关的核心类型
export interface Node {
  ip: string;
  mac: MacAddress | null;
  hostname: string | null;
  node_id: number;
  firmware_version: string | null;
  health: HealthStatus;
  // ... 共 15+ 字段
}

export interface ServerStatus {
  running: boolean;
  pid: number | null;
  http_port: number | null;
  ws_port: number | null;
  // ...
}
```

#### 应用入口 (`src/main.tsx`)

```typescript
import React from "react";
import ReactDOM from "react-dom/client";
import "./design-system.css";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

#### 版本常量 (`src/version.ts`)

```typescript
export const APP_VERSION = "0.4.4";
```

### 4.3 Tauri 命令调用

前端通过 `@tauri-apps/api/core` 调用 Rust 后端：

| 命令 | 用途 | 调用位置 |
|------|------|----------|
| `discover_nodes` | 发现 ESP32 节点 | `useNodes.ts`, `Dashboard.tsx`, `NetworkDiscovery.tsx` |
| `server_status` | 获取服务器状态 | `useServer.ts`, `App.tsx` |
| `start_server` | 启动感知服务器 | `useServer.ts` |
| `stop_server` | 停止感知服务器 | `useServer.ts` |
| `flash_firmware` | 刷写固件 | `FlashFirmware.tsx` |
| `ota_update` | OTA 更新 | `OtaUpdate.tsx` |
| `batch_ota_update` | 批量 OTA | `OtaUpdate.tsx` |
| `list_serial_ports` | 列出串口 | `FlashFirmware.tsx`, `NetworkDiscovery.tsx` |
| `wasm_list` | 列出 WASM 模块 | `EdgeModules.tsx` |
| `wasm_upload` | 上传 WASM 模块 | `EdgeModules.tsx` |
| `wasm_control` | 控制 WASM 模块 | `EdgeModules.tsx` |
| `get_settings` | 获取设置 | `Settings.tsx` |
| `save_settings` | 保存设置 | `Settings.tsx` |

---

## 5. 依赖与外部交互

### 5.1 技术栈依赖

```json
// package.json 关键依赖
{
  "dependencies": {
    "@tauri-apps/api": "^2.0.0",      // Tauri 前端 API
    "@tauri-apps/plugin-dialog": "^2.6.0",  // 文件对话框
    "@tauri-apps/plugin-shell": "^2.3.5",   // Shell 命令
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

### 5.2 外部系统交互

```
┌────────────────────────────────────────────────────────────────┐
│                      RuView Desktop UI                         │
│                     (React + TypeScript)                       │
└────────────────────────────────────────────────────────────────┘
                              │
                              │ @tauri-apps/api/core invoke
                              ▼
┌────────────────────────────────────────────────────────────────┐
│                    Tauri Runtime (Rust)                        │
│  • Node discovery via mDNS/UDP                                 │
│  • Serial port communication (espflash)                        │
│  • HTTP/WebSocket server for sensing                           │
│  • WASM module management                                      │
└────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
    ┌──────────┐       ┌──────────┐       ┌──────────┐
    │ ESP32    │       │ Sensing  │       │ File     │
    │ Nodes    │◀─────▶│ Server   │       │ System   │
    │ (WiFi)   │       │ (WebSocket)      │          │
    └──────────┘       └──────────┘       └──────────┘
```

### 5.3 Claude Flow 集成

| 组件 | 文件 | 与 current.json 的关系 |
|------|------|------------------------|
| Daemon State | `daemon-state.json` | 守护进程运行时状态，与会话独立 |
| Pending Insights | `pending-insights.jsonl` | 详细事件流，应关联 session.id |
| Session | `current.json` | 当前活跃会话的聚合状态 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: Session ID 不一致

**问题**: `pending-insights.jsonl` 中的事件 `sessionId` 为 `null`，与 `current.json` 中的 `id` 未关联。

**影响**: 无法追溯具体事件属于哪个会话。

**建议**: 
```typescript
// 记录事件时关联当前会话
appendLine('pending-insights.jsonl', {
  type: 'edit',
  file: filePath,
  timestamp: Date.now(),
  sessionId: getCurrentSession().id  // 关联会话 ID
});
```

#### 风险 2: 单文件并发写入

**问题**: `current.json` 是单文件，多进程/线程并发写入可能导致数据损坏。

**建议**: 使用文件锁或原子写入模式：
```typescript
// 原子写入示例
const tmpFile = `current.json.tmp.${process.pid}`;
writeFileSync(tmpFile, JSON.stringify(session));
renameSync(tmpFile, 'current.json');
```

#### 风险 3: 路径硬编码

**问题**: `cwd` 字段包含绝对路径 `/Users/cohen/GitHub/...`，在不同机器上不一致。

**影响**: 会话迁移或团队协作时路径失效。

**建议**: 存储相对路径或添加路径映射配置。

### 6.2 边界情况

| 场景 | 行为 | 建议 |
|------|------|------|
| 文件不存在 | 应创建新会话 | 实现会话初始化逻辑 |
| JSON 损坏 | 可能崩溃 | 添加 try-catch 和备份恢复 |
| 磁盘满 | 写入失败 | 添加错误处理和告警 |
| 会话长时间运行 | metrics 数值过大 | 考虑定期归档或重置 |

### 6.3 改进建议

#### 建议 1: 会话历史归档

当前仅保留 `current.json`，建议实现会话历史：

```
.claude-flow/sessions/
├── current.json              # 当前会话
├── archive/
│   ├── session-1773103750755.json
│   ├── session-1773000000000.json
│   └── ...
└── index.jsonl               # 会话索引
```

#### 建议 2: 增强上下文

当前 `context` 为空对象，建议存储：

```json
{
  "context": {
    "activeFile": "src/App.tsx",
    "activeLine": 42,
    "gitBranch": "feature/mesh-view",
    "gitCommit": "abc123",
    "nodeCount": 5,
    "serverRunning": true
  }
}
```

#### 建议 3: 指标细分

当前 `edits` 仅计数，建议细分：

```json
{
  "metrics": {
    "edits": {
      "total": 14,
      "byType": {
        "typescript": 10,
        "css": 3,
        "json": 1
      },
      "byComponent": {
        "App.tsx": 3,
        "MeshView.tsx": 5,
        "EdgeModules.tsx": 6
      }
    }
  }
}
```

#### 建议 4: 与 daemon-state.json 同步

`daemon-state.json` 包含 worker 状态，建议与会话关联：

```json
// daemon-state.json
{
  "running": true,
  "sessionId": "session-1773103750755",  // 关联会话
  "workers": { ... }
}
```

### 6.4 监控与告警

建议添加以下监控点：

| 指标 | 阈值 | 告警方式 |
|------|------|----------|
| `metrics.errors` | > 10 | 桌面通知 |
| 会话时长 | > 8h | 提示休息 |
| 未处理 insights | > 100 | 提示清理 |
| 文件大小 | > 1MB | 提示归档 |

---

## 附录：相关文件内容摘要

### A.1 daemon-state.json

守护进程状态文件，包含：
- `running`: 守护进程是否运行中
- `startedAt`: 启动时间
- `workers`: 7 类 worker 的状态 (map, audit, optimize, consolidate, testgaps, predict, document)
- `config`: 守护进程配置 (autoStart, logDir, maxConcurrent, workerTimeoutMs 等)

### A.2 pending-insights.jsonl

待处理的代码洞察，每行一个 JSON 对象：
- `type`: 事件类型 (目前只有 "edit")
- `file`: 被编辑的文件 (当前多为 "unknown")
- `timestamp`: Unix 时间戳 (毫秒)
- `sessionId`: 关联的会话 ID (当前为 null)

### A.3 项目版本

- **APP_VERSION**: `0.4.4` (来自 `src/version.ts`)
- **package.json version**: `0.4.4`
- **Node 依赖**: React 18.3.1, Tauri API 2.0.0

---

*文档生成时间: 2026-04-05*
*研究范围: 代码、配置、脚本、类型定义*
*排除范围: README、docs、Docs 目录下的 Markdown 文档*
