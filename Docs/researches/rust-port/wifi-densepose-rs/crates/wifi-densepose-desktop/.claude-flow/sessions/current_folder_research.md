# wifi-densepose-desktop Sessions 目录研究文档

## 1. 场景与职责

### 1.1 目录定位

`sessions` 目录位于 `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/.claude-flow/sessions`，是 RuView WiFi DensePose 桌面应用程序的 Claude Flow 会话持久化存储目录。

### 1.2 核心职责

该目录用于存储 Claude Code CLI 与该项目交互时的会话状态信息，具体包括：

1. **当前会话追踪** (`current.json`): 记录当前活跃的 Claude 会话元数据
2. **历史会话存档** (`session-*.json`): 记录已结束的会话历史
3. **编辑事件追踪** (`../data/pending-insights.jsonl`): 记录文件编辑事件流

### 1.3 项目上下文

`wifi-densepose-desktop` 是一个基于 **Tauri v2** 的桌面应用程序，为 RuView WiFi DensePose 系统提供图形化管理界面。该应用使用 Rust 作为后端，React + TypeScript 作为前端。

主要功能域：
- ESP32 CSI 节点发现与管理 (mDNS + UDP)
- 固件烧录 (通过 espflash CLI)
- OTA (Over-The-Air) 固件更新
- WASM 边缘模块管理
- 传感服务器进程管理
- 设备配置与预配置 (NVS)

---

## 2. 功能点目的

### 2.1 会话文件格式

#### 2.1.1 current.json - 当前会话状态

```json
{
  "id": "session-1773150558480",
  "startedAt": "2026-03-10T13:49:18.480Z",
  "cwd": "/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop",
  "context": {},
  "metrics": {
    "edits": 9,
    "commands": 0,
    "tasks": 0,
    "errors": 0
  }
}
```

**字段说明：**
| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 会话唯一标识符，格式为 `session-{timestamp}` |
| `startedAt` | ISO 8601 | 会话开始时间戳 |
| `cwd` | string | 会话工作目录 |
| `context` | object | 会话上下文数据（当前为空）|
| `metrics.edits` | number | 文件编辑次数统计 |
| `metrics.commands` | number | 执行的 shell 命令数 |
| `metrics.tasks` | number | 创建的任务数 |
| `metrics.errors` | number | 错误计数 |

#### 2.1.2 历史会话文件 (session-{timestamp}.json)

历史会话包含额外的结束元数据：

```json
{
  "id": "session-1773100562538",
  "startedAt": "2026-03-09T23:56:02.538Z",
  "cwd": "...",
  "context": {},
  "metrics": { "edits": 13, ... },
  "endedAt": "2026-03-10T00:07:15.557Z",
  "duration": 673020
}
```

**额外字段：**
| 字段 | 类型 | 说明 |
|------|------|------|
| `endedAt` | ISO 8601 | 会话结束时间 |
| `duration` | number | 会话持续时间（毫秒）|

### 2.2 编辑事件追踪 (pending-insights.jsonl)

位于 `../data/pending-insights.jsonl`，以 JSON Lines 格式记录编辑事件：

```jsonl
{"type":"edit","file":"unknown","timestamp":1773100520674,"sessionId":null}
```

**注意：** 当前所有记录的 `file` 字段均为 `"unknown"`，`sessionId` 为 `null`，表明这是一个基础实现，尚未完全集成文件级追踪。

---

## 3. 具体技术实现

### 3.1 数据结构定义

#### 3.1.1 会话状态 Schema

```typescript
interface Session {
  id: string;                    // session-{timestamp}
  startedAt: string;             // ISO 8601 datetime
  cwd: string;                   // 工作目录绝对路径
  context: Record<string, any>;  // 可扩展的上下文数据
  metrics: {
    edits: number;               // 文件编辑计数
    commands: number;            // shell 命令计数
    tasks: number;               // 任务计数
    errors: number;              // 错误计数
  };
  endedAt?: string;              // 可选：结束时间
  duration?: number;             // 可选：持续时间(ms)
}
```

#### 3.1.2 编辑事件 Schema

```typescript
interface EditEvent {
  type: "edit";                  // 事件类型
  file: string;                  // 被编辑文件路径
  timestamp: number;             // 毫秒时间戳
  sessionId: string | null;      // 关联会话ID
}
```

### 3.2 关键流程

#### 3.2.1 会话生命周期

```
开始会话
    ↓
生成 session ID (timestamp-based)
    ↓
创建 current.json
    ↓
[会话执行期间 - 更新 metrics]
    ↓
结束会话
    ↓
复制 current.json → session-{id}.json
    ↓
添加 endedAt + duration
    ↓
更新 current.json (新会话) 或删除
```

#### 3.2.2 编辑事件流

```
文件编辑操作
    ↓
生成 EditEvent
    ↓
追加到 pending-insights.jsonl
    ↓
[后台处理] → 聚合/分析 → 迁移到持久存储
```

### 3.3 与 Daemon 状态的关系

`../daemon-state.json` 维护 Claude Flow Daemon 的运行时状态：

```json
{
  "running": true,
  "startedAt": "2026-03-09T23:56:03.574Z",
  "workers": {
    "map": { "runCount": 0, "successCount": 0, ... },
    "audit": { ... },
    "optimize": { ... },
    "consolidate": { ... },
    "testgaps": { ... },
    "predict": { ... },
    "document": { ... }
  },
  "config": { ... }
}
```

**Worker 类型：**
| Worker | 间隔 | 优先级 | 描述 |
|--------|------|--------|------|
| map | 15min | normal | 代码库映射 |
| audit | 10min | critical | 安全分析 |
| optimize | 15min | high | 性能优化 |
| consolidate | 30min | low | 内存整合 |
| testgaps | 20min | normal | 测试覆盖率分析 |
| predict | 10min | low | 预测性预加载 (禁用) |
| document | 60min | low | 自动文档化 (禁用) |

---

## 4. 关键代码路径与文件引用

### 4.1 目录结构

```
.claude-flow/
├── daemon-state.json          # Daemon 运行时状态
├── data/
│   └── pending-insights.jsonl # 待处理的编辑事件
└── sessions/
    ├── current.json           # 当前活跃会话
    ├── session-1773100562538.json  # 历史会话 1
    └── session-1773101285009.json  # 历史会话 2
```

### 4.2 相关源码文件

#### 4.2.1 核心 Rust 源码

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/main.rs` | 8 | 应用程序入口 |
| `src/lib.rs` | 52 | Tauri 构建器配置、命令注册 |
| `src/state.rs` | 207 | 应用状态管理 (Discovery, Server, Flash, OTA, Settings) |
| `src/commands/mod.rs` | 7 | 命令模块导出 |
| `src/commands/discovery.rs` | 540 | 节点发现、串口列表、WiFi 配置 |
| `src/commands/flash.rs` | 357 | 固件烧录、进度追踪 |
| `src/commands/ota.rs` | 448 | OTA 更新、批量更新 |
| `src/commands/wasm.rs` | 377 | WASM 模块管理 |
| `src/commands/provision.rs` | 507 | NVS 配置、设备预配置 |
| `src/commands/server.rs` | 403 | 传感服务器进程管理 |
| `src/commands/settings.rs` | 101 | 应用设置持久化 |
| `src/domain/node.rs` | 133 | 节点领域模型 |
| `src/domain/config.rs` | 89 | 配置领域模型 |
| `src/domain/firmware.rs` | 77 | 固件领域模型 |
| `src/domain/mod.rs` | 3 | 领域模块导出 |

#### 4.2.2 测试文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `tests/api_integration.rs` | 420 | API 集成测试 |

#### 4.2.3 配置与构建

| 文件 | 职责 |
|------|------|
| `Cargo.toml` | Rust 依赖配置 |
| `tauri.conf.json` | Tauri 应用配置 |
| `build.rs` | 构建脚本 |
| `capabilities/default.json` | Tauri 权限配置 |

#### 4.2.4 UI 源码 (React/TypeScript)

| 文件 | 行数 | 职责 |
|------|------|------|
| `ui/src/types.ts` | 231 | TypeScript 类型定义 |
| `ui/src/App.tsx` | 12103 | 主应用组件 |
| `ui/package.json` | 25 | UI 依赖配置 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 Tauri 生态
- `tauri` v2 - 核心框架
- `tauri-plugin-shell` v2 - 系统 shell 执行
- `tauri-plugin-dialog` v2 - 文件对话框

#### 5.1.2 网络与发现
- `mdns-sd` 0.11 - mDNS 服务发现
- `flume` 0.11 - 异步通道
- `reqwest` 0.12 - HTTP 客户端

#### 5.1.3 串口通信
- `tokio-serial` 5.4 - 异步串口
- `serialport` - 串口枚举

#### 5.1.4 加密与安全
- `sha2` 0.10 - SHA-256 哈希
- `hmac` 0.12 - HMAC 签名

#### 5.1.5 系统交互
- `sysinfo` 0.32 - 进程监控
- `libc` 0.2 - Unix 信号 (SIGTERM/SIGKILL)

### 5.2 外部 CLI 工具

| 工具 | 用途 | 检查命令 |
|------|------|----------|
| `espflash` | ESP32 固件烧录 | `espflash --version` |
| `sensing-server` | 传感服务器二进制 | 文件系统搜索 + PATH |

### 5.3 网络协议

#### 5.3.1 发现协议
- **mDNS**: `_ruview._udp.local.` 服务类型
- **UDP Beacon**: 端口 5006, 魔术字节 `RUVIEW_BEACON`

#### 5.3.2 OTA 协议
- 端口: 8032
- 端点: `/ota/upload`, `/ota/status`
- 认证: 可选 HMAC-SHA256 (X-OTA-Signature 头)

#### 5.3.3 WASM 管理协议
- 端口: 8033
- 端点: `/wasm/list`, `/wasm/upload`, `/wasm/{id}/{action}`

### 5.4 串口协议

#### 5.4.1 WiFi 配置
- 波特率: 115200
- 命令格式: `wifi_config <ssid> <password>\r\n`
- 备选: `wifi <ssid> <password>\r\n`, `set ssid/password`

#### 5.4.2 NVS 预配置
- 魔术字节: `RUVIEW_NVS`
- 协议版本: 1
- 数据块大小: 256 字节
- 确认码: `ACK\n`

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 会话追踪不完整
- **问题**: `pending-insights.jsonl` 中所有 `file` 字段为 `"unknown"`
- **影响**: 无法准确追踪哪些文件被修改
- **建议**: 集成文件系统监控或编辑器钩子

#### 6.1.2 硬编码路径
- **问题**: `daemon-state.json` 包含开发者本地路径
  ```json
  "logDir": "/Users/cohen/GitHub/ruvnet/RuView/..."
  ```
- **影响**: 跨平台/跨用户部署时路径失效
- **建议**: 使用相对路径或运行时检测

#### 6.1.3 会话 ID 为空
- **问题**: 编辑事件的 `sessionId` 为 `null`
- **影响**: 无法关联编辑事件与会话
- **建议**: 在事件生成时注入当前会话 ID

### 6.2 边界条件

#### 6.2.1 会话文件大小
- 当前会话历史: 3 个文件 (~1KB 总计)
- 风险: 长期运行后可能积累大量历史文件
- 建议: 实现自动归档或保留策略

#### 6.2.2 并发访问
- 风险: 多个 Claude 实例同时写入 `current.json`
- 当前: 无文件锁机制
- 建议: 添加文件锁或 PID 检查

### 6.3 改进建议

#### 6.3.1 短期改进

1. **修复路径可移植性**
   ```rust
   // 使用环境变量或配置替换硬编码路径
   let log_dir = std::env::var("RUVIEW_LOG_DIR")
       .unwrap_or_else(|| default_log_dir());
   ```

2. **完善编辑追踪**
   ```typescript
   // 在编辑事件中包含文件路径
   interface EditEvent {
     type: "edit";
     file: string;           // 实际文件路径
     sessionId: string;      // 当前会话ID
     timestamp: number;
     diff?: string;          // 可选：变更内容
   }
   ```

3. **添加会话清理**
   ```bash
   # 保留最近 30 天的会话
   find .claude-flow/sessions -name "session-*.json" -mtime +30 -delete
   ```

#### 6.3.2 中期改进

1. **结构化日志**
   - 将 `pending-insights.jsonl` 迁移到结构化日志系统
   - 支持查询和分析

2. **会话恢复**
   - 支持从 `current.json` 恢复中断的会话
   - 保存和恢复应用状态

3. **指标聚合**
   - 跨会话聚合编辑/命令/错误指标
   - 生成开发者生产力报告

#### 6.3.3 长期改进

1. **与 Daemon 集成**
   - 将编辑事件流集成到 Daemon worker 流程
   - 实现基于编辑历史的智能代码映射

2. **多用户支持**
   - 支持团队环境下的会话隔离
   - 实现会话权限控制

---

## 7. 附录

### 7.1 会话文件示例

**current.json:**
```json
{
  "id": "session-1773150558480",
  "startedAt": "2026-03-10T13:49:18.480Z",
  "cwd": "/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop",
  "context": {},
  "metrics": {
    "edits": 9,
    "commands": 0,
    "tasks": 0,
    "errors": 0
  }
}
```

**历史会话 (已结束):**
```json
{
  "id": "session-1773101285009",
  "startedAt": "2026-03-10T00:08:05.009Z",
  "cwd": "/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop",
  "context": {},
  "metrics": {
    "edits": 19,
    "commands": 0,
    "tasks": 0,
    "errors": 0
  },
  "endedAt": "2026-03-10T13:48:30.150Z",
  "duration": 49225141
}
```

### 7.2 相关命令速查

```bash
# 查看当前会话
cat .claude-flow/sessions/current.json | jq

# 查看所有历史会话
ls -la .claude-flow/sessions/session-*.json

# 查看编辑事件流
tail -f .claude-flow/data/pending-insights.jsonl | jq

# 查看 Daemon 状态
cat .claude-flow/daemon-state.json | jq
```

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/.claude-flow/sessions*
*执行器: kimi (k2p5)*
