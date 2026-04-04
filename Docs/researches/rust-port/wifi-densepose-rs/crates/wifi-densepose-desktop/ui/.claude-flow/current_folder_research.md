# RuView Desktop UI - .claude-flow 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/.claude-flow`  
**研究范围**: 该目录及其直接上下文（调用方、被调用方、配置、脚本）  
**执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位
`.claude-flow` 目录位于 RuView Desktop UI 项目根目录下，是 **claude-flow 智能开发工作流系统** 的状态持久化与运行时数据存储目录。

### 1.2 核心职责
该目录承担以下关键职责：

| 职责 | 说明 |
|------|------|
| **守护进程状态持久化** | 存储后台工作线程（workers）的运行状态、统计信息和调度配置 |
| **会话管理** | 记录当前开发会话的元数据（ID、启动时间、工作目录、操作指标） |
| **洞察数据收集** | 以 JSONL 格式记录代码编辑事件，用于后续分析和模式识别 |
| **配置管理** | 维护 worker 调度间隔、资源阈值、并发限制等运行时配置 |

### 1.3 业务场景
- **AI 辅助开发**: 为 claude-flow 系统提供上下文感知能力，跟踪代码变更历史
- **后台任务调度**: 支持 7 种工作线程（map/audit/optimize/consolidate/testgaps/predict/document）的周期性执行
- **跨会话状态恢复**: 通过 `daemon-state.json` 实现守护进程重启后的状态恢复

---

## 2. 功能点目的

### 2.1 文件级功能分析

#### `daemon-state.json`
**目的**: 守护进程的核心状态文件，实现工作线程生命周期管理。

**关键功能点**:
- 记录 7 种 worker 的运行统计（执行次数、成功率、平均耗时）
- 配置 worker 调度策略（间隔、偏移、优先级、启用状态）
- 定义资源阈值（CPU 负载上限、内存下限）
- 支持自动启动配置和并发控制

#### `sessions/current.json`
**目的**: 当前开发会话的实时快照。

**关键功能点**:
- 会话唯一标识（session-1773103750755）
- 工作目录追踪（cwd）
- 操作指标统计（edits/commands/tasks/errors）

#### `data/pending-insights.jsonl`
**目的**: 代码编辑事件的追加日志，用于构建开发行为数据集。

**关键功能点**:
- 记录每次编辑的时间戳和类型
- 支持离线分析开发者工作模式
- 为 AI 提供上下文历史

### 2.2 Worker 类型说明

| Worker | 间隔 | 优先级 | 功能描述 |
|--------|------|--------|----------|
| `map` | 15min | normal | 代码库映射，维护文件索引 |
| `audit` | 10min | critical | 安全分析，检测潜在漏洞 |
| `optimize` | 15min | high | 性能优化建议 |
| `consolidate` | 30min | low | 内存/数据整合 |
| `testgaps` | 20min | normal | 测试覆盖率分析 |
| `predict` | 10min | low | 预测性预加载（禁用） |
| `document` | 60min | low | 自动文档生成（禁用） |

---

## 3. 具体技术实现

### 3.1 数据结构定义

#### DaemonState Schema
```typescript
interface DaemonState {
  running: boolean;           // 守护进程运行状态
  startedAt: string;          // ISO 8601 启动时间
  workers: {
    [key: string]: {
      runCount: number;
      successCount: number;
      failureCount: number;
      averageDurationMs: number;
      isRunning: boolean;
      nextRun: string;        // 下次调度时间
    }
  };
  config: {
    autoStart: boolean;
    logDir: string;
    stateFile: string;
    maxConcurrent: number;    // 最大并发 worker 数
    workerTimeoutMs: number;  // 超时时间（5分钟）
    resourceThresholds: {
      maxCpuLoad: number;
      minFreeMemoryPercent: number;
    };
    workers: WorkerConfig[];
  };
  savedAt: string;
}
```

#### Session Schema
```typescript
interface Session {
  id: string;                 // session-{timestamp}
  startedAt: string;
  cwd: string;               // 工作目录
  context: Record<string, unknown>;  // 扩展上下文
  metrics: {
    edits: number;
    commands: number;
    tasks: number;
    errors: number;
  };
}
```

#### Insight Entry Schema
```typescript
interface InsightEntry {
  type: "edit" | "command" | "task";
  file: string;              // 文件路径（可能为 "unknown"）
  timestamp: number;         // 毫秒级时间戳
  sessionId: string | null;
}
```

### 3.2 关键流程

#### 3.2.1 Worker 调度流程
```
1. 守护进程启动时加载 daemon-state.json
2. 根据 config.workers 配置初始化调度器
3. 对每个启用的 worker：
   - 计算下次运行时间（now + offsetMs + n*intervalMs）
   - 检查资源阈值（CPU < maxCpuLoad, 内存 > minFreeMemoryPercent）
   - 检查并发限制（当前运行数 < maxConcurrent）
4. 执行 worker，更新统计信息
5. 持久化状态到 daemon-state.json
```

#### 3.2.2 会话追踪流程
```
1. 新会话启动时生成 session ID
2. 记录 cwd 和启动时间
3. 监听编辑器事件（edit/command/task）
4. 实时更新 metrics
5. 会话结束时持久化到 sessions/current.json
```

#### 3.2.3 洞察收集流程
```
1. 拦截编辑器操作事件
2. 构造 InsightEntry
3. 追加写入 pending-insights.jsonl
4. 定期批量处理或上传
```

### 3.3 协议与命令

#### Tauri 命令调用（UI → Rust 后端）
通过 `@tauri-apps/api/core` 的 `invoke` 函数调用：

| 命令 | 参数 | 返回值 | 用途 |
|------|------|--------|------|
| `discover_nodes` | `{ timeoutMs: number }` | `Node[]` | 网络发现 |
| `server_status` | - | `ServerStatus` | 获取服务器状态 |
| `start_server` | `{ config: ServerConfig }` | - | 启动感知服务器 |
| `stop_server` | - | - | 停止服务器 |
| `list_serial_ports` | - | `SerialPort[]` | 枚举串口 |
| `flash_firmware` | `{ port, firmwarePath, chip, baud }` | - | 固件烧录 |
| `ota_update` | `{ nodeIp, firmwarePath, psk }` | `OtaResult` | OTA 更新 |
| `batch_ota_update` | `{ nodeIps, firmwarePath, psk }` | `OtaResult[]` | 批量 OTA |
| `wasm_list` | `{ nodeIp }` | `WasmModule[]` | 列出 WASM 模块 |
| `wasm_upload` | `{ nodeIp, wasmPath }` | `{ success, module_id }` | 上传模块 |
| `wasm_control` | `{ nodeIp, moduleId, action }` | - | 控制模块 |
| `get_settings` | - | `AppSettings` | 读取配置 |
| `save_settings` | `{ settings }` | - | 保存配置 |

#### WebSocket 协议（实时数据流）
```
Endpoint: ws://127.0.0.1:{ws_port}/ws/sensing

Message Types:
- WsNodeInfo: CSI 节点信息（RSSI、子载波数、幅度）
- WsClassification: 运动分类结果（motion_level、presence、confidence）
- WsFeatures: 特征提取（方差、呼吸/运动频带功率）
- WsVitalSigns: 生命体征（呼吸率、心率）
```

---

## 4. 关键代码路径与文件引用

### 4.1 目录结构
```
ui/.claude-flow/
├── daemon-state.json          # 守护进程状态（130 行）
├── sessions/
│   └── current.json           # 当前会话（12 行）
└── data/
    └── pending-insights.jsonl # 编辑事件日志（28 条）
```

### 4.2 UI 源代码引用

#### 核心入口
- `src/main.tsx` - React 应用入口，挂载到 `#root`
- `src/App.tsx` - 主布局组件，包含侧边栏导航和状态栏

#### 自定义 Hooks
- `src/hooks/useServer.ts` - 服务器状态管理（轮询、启动/停止）
- `src/hooks/useNodes.ts` - 节点发现和状态追踪

#### 页面组件
- `src/pages/Dashboard.tsx` - 仪表板（节点统计、服务器状态）
- `src/pages/Nodes.tsx` - 节点列表（表格视图、展开详情）
- `src/pages/NetworkDiscovery.tsx` - 网络发现（网络/串口/手动三标签）
- `src/pages/FlashFirmware.tsx` - 固件烧录（三步向导）
- `src/pages/OtaUpdate.tsx` - OTA 更新（单节点/批量模式）
- `src/pages/EdgeModules.tsx` - WASM 边缘模块管理（67+ 内置模块库）
- `src/pages/Sensing.tsx` - 感知服务器控制台（WebSocket 日志流）
- `src/pages/MeshView.tsx` - Mesh 网络拓扑可视化（Canvas 力导向图）
- `src/pages/Settings.tsx` - 应用设置

#### 共享组件
- `src/components/Sidebar.tsx` - 侧边栏导航（含 SVG 图标）
- `src/components/NodeCard.tsx` - 节点卡片组件
- `src/components/StatusBadge.tsx` - 状态徽章（online/offline/degraded）

#### 类型定义
- `src/types.ts` - TypeScript 类型（Node、FlashProgress、OtaResult 等）

#### 样式系统
- `src/design-system.css` - ADR-053 设计系统（532 行 CSS 变量和工具类）

### 4.3 配置引用

#### Vite 配置
- `vite.config.ts` - 端口 5173，Tauri 环境变量前缀

#### TypeScript 配置
- `tsconfig.json` - ES2020 目标，React JSX 转换

#### 包依赖
- `@tauri-apps/api` ^2.0.0 - 核心 API
- `@tauri-apps/plugin-dialog` ^2.6.0 - 文件对话框
- `@tauri-apps/plugin-shell` ^2.3.5 - 系统 shell
- `react` ^18.3.1 - UI 框架

---

## 5. 依赖与外部交互

### 5.1 上游依赖（调用方）

#### claude-flow 守护进程
- 读取/写入 `daemon-state.json` 进行状态同步
- 追加编辑事件到 `pending-insights.jsonl`
- 创建/更新 `sessions/current.json`

#### Tauri 运行时
- 通过 `@tauri-apps/api/core` 调用 Rust 后端命令
- 通过 `@tauri-apps/plugin-dialog` 打开文件选择器
- 通过 `@tauri-apps/api/event` 监听固件烧录进度

### 5.2 下游依赖（被调用方）

#### Rust 后端（Tauri 命令处理器）
位于 `wifi-densepose-desktop/src-tauri/src/`：
- 节点发现命令处理器
- 服务器管理命令处理器
- 固件烧录命令处理器
- OTA 更新命令处理器
- WASM 模块管理命令处理器

#### ESP32 设备
- 通过串口（USB）进行固件烧录
- 通过 HTTP/OTA 接口进行无线更新
- 通过 UDP/WebSocket 上报 CSI 数据

#### 感知服务器
- HTTP API（端口 8080）- 配置和查询
- WebSocket（端口 8765）- 实时 CSI 数据流
- UDP（端口 5005）- 原始数据接收

### 5.3 外部系统交互

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  claude-flow    │────▶│  .claude-flow/   │◀────│  RuView Desktop │
│  守护进程       │     │  状态文件        │     │  UI (React)     │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                         │
                              ┌─────────────────────────┘
                              │  Tauri invoke/commands
                              ▼
                    ┌─────────────────────┐
                    │  Rust Backend       │
                    │  (Tauri commands)   │
                    └──────────┬──────────┘
                               │
           ┌───────────────────┼───────────────────┐
           │                   │                   │
           ▼                   ▼                   ▼
    ┌────────────┐     ┌────────────┐     ┌────────────┐
    │  ESP32     │     │  Sensing   │     │  Serial    │
    │  Devices   │     │  Server    │     │  Ports     │
    └────────────┘     └────────────┘     └────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 路径硬编码风险
**问题**: `daemon-state.json` 中硬编码了 macOS 路径：
```json
"logDir": "/Users/cohen/GitHub/ruvnet/RuView/..."
```
**影响**: 跨平台部署时日志目录失效。
**建议**: 使用 Tauri 的 `appDataDir` 或 `appConfigDir` API 获取平台无关路径。

#### 6.1.2 文件描述符泄漏
**问题**: `pending-insights.jsonl` 持续追加，无截断机制。
**影响**: 长期运行可能导致磁盘空间耗尽。
**建议**: 
- 实现日志轮转（按大小或时间）
- 定期归档/压缩历史数据
- 设置最大保留条目数

#### 6.1.3 并发写入冲突
**问题**: 多个进程可能同时写入 `daemon-state.json`。
**影响**: 数据损坏或丢失。
**建议**: 
- 使用文件锁（flock）
- 写入临时文件后原子重命名
- 实现基于 SQLite 的状态存储

#### 6.1.4 敏感信息暴露
**问题**: 会话文件包含完整工作目录路径。
**影响**: 可能泄露用户隐私信息。
**建议**: 路径脱敏或加密存储。

### 6.2 边界条件

| 边界 | 当前行为 | 潜在问题 |
|------|----------|----------|
| Worker 超时 | 300 秒后标记失败 | 长时间任务被中断 |
| 最大并发 | 2 个 worker | 高负载时调度延迟 |
| 日志条目 | 无上限 | 内存/磁盘耗尽 |
| 会话 ID | 时间戳生成 | 时钟回拨导致冲突 |

### 6.3 改进建议

#### 6.3.1 架构改进
1. **状态存储迁移**: 从 JSON 文件迁移到 SQLite 或 LevelDB，支持事务和索引
2. **配置分离**: 将 worker 配置提取到独立配置文件，支持热重载
3. **事件总线**: 引入事件总线解耦 worker 与状态管理

#### 6.3.2 性能优化
1. **增量更新**: 仅写入变更的 worker 状态，而非整个文件
2. **批量写入**: 聚合多个编辑事件后批量写入
3. **压缩存储**: 对历史 insights 进行压缩归档

#### 6.3.3 可观测性
1. **指标导出**: 添加 Prometheus 格式指标端点
2. **健康检查**: 实现 `/health` 端点供外部监控
3. **审计日志**: 记录 worker 执行历史

#### 6.3.4 安全加固
1. **路径验证**: 验证所有文件路径在允许范围内
2. **输入消毒**: 对写入 JSON 的字符串进行转义
3. **权限控制**: 设置状态文件为 0600 权限

### 6.4 测试建议

1. **单元测试**: 模拟文件系统，测试状态读写一致性
2. **集成测试**: 验证 worker 调度与资源阈值逻辑
3. **压力测试**: 模拟高频编辑事件，测试日志轮转
4. **跨平台测试**: 在 Windows/macOS/Linux 上验证路径处理

---

## 附录：关键代码片段

### A.1 状态文件示例

**daemon-state.json** (节选):
```json
{
  "running": true,
  "startedAt": "2026-03-10T00:49:11.921Z",
  "workers": {
    "audit": {
      "runCount": 0,
      "successCount": 0,
      "failureCount": 0,
      "averageDurationMs": 0,
      "isRunning": false,
      "nextRun": "2026-03-10T00:51:11.921Z"
    }
  },
  "config": {
    "maxConcurrent": 2,
    "workerTimeoutMs": 300000,
    "resourceThresholds": {
      "maxCpuLoad": 2,
      "minFreeMemoryPercent": 20
    }
  }
}
```

**pending-insights.jsonl** (节选):
```jsonl
{"type":"edit","file":"unknown","timestamp":1772835768740,"sessionId":null}
{"type":"edit","file":"unknown","timestamp":1772835786050,"sessionId":null}
```

### A.2 相关类型定义

**src/types.ts** (核心类型):
```typescript
export interface Node {
  ip: string;
  mac: MacAddress | null;
  hostname: string | null;
  node_id: number;
  firmware_version: string | null;
  health: HealthStatus;
  chip: Chip;
  mesh_role: MeshRole;
  capabilities: NodeCapabilities | null;
}

export interface ServerConfig {
  http_port: number;
  ws_port: number;
  udp_port: number;
  source: DataSource;  // "auto" | "wifi" | "esp32" | "simulate"
}
```

---

*文档结束*
