# wifi-densepose-desktop/.claude-flow 深度研究文档

> 研究对象：`rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/.claude-flow`
> 
> 研究范围：代码、脚本、配置、测试及必要实现上下文
> 
> 执行器：kimi (k2p5)
> 
> 生成时间：2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`.claude-flow` 目录位于 `wifi-densepose-desktop` crate 内部，是 **Claude Flow 智能开发助手** 的实例级状态存储目录。该目录与项目根目录的 `.claude-flow` 形成层级关系：

```
RuView/
├── .claude-flow/                    # 全局/根级 Claude Flow 状态
│   ├── daemon-state.json            # 全局守护进程状态
│   ├── config.yaml                  # 全局配置
│   └── ...
└── rust-port/wifi-densepose-rs/
    └── crates/wifi-densepose-desktop/
        └── .claude-flow/            # 本研究对象：桌面端专用实例
            ├── daemon-state.json    # 实例守护进程状态
            ├── sessions/            # 会话历史
            └── data/                # 待处理洞察数据
```

### 1.2 核心职责

该目录服务于 **RuView Desktop** —— 一个基于 Tauri v2 的桌面应用程序，用于管理 ESP32 CSI (Channel State Information) 节点网络。Claude Flow 在此目录中：

1. **追踪开发会话**：记录每次 Claude Code 会话的编辑、命令、任务和错误统计
2. **管理后台工作流**：通过守护进程调度 7 类自动化工作流（代码映射、安全审计、性能优化等）
3. **持久化洞察数据**：收集代码编辑事件用于后续分析和模式识别
4. **隔离实例状态**：确保桌面端 crate 的开发活动与全局/其他 crate 隔离

### 1.3 与宿主 crate 的关系

`wifi-densepose-desktop` 是 WiFi DensePose 系统的 **桌面管理前端**，提供：
- ESP32 节点发现（mDNS + UDP 广播）
- 固件烧录（通过 espflash）
- OTA 无线更新
- WASM 模块管理
- 感知服务器生命周期管理
- NVS 配置下发

`.claude-flow` 目录本身不直接参与运行时功能，而是作为 **开发时智能辅助基础设施** 存在。

---

## 2. 功能点目的

### 2.1 文件功能矩阵

| 文件路径 | 类型 | 功能目的 |
|---------|------|---------|
| `daemon-state.json` | 运行时状态 | 守护进程核心状态：运行标志、工作流统计、调度配置、资源阈值 |
| `sessions/current.json` | 会话状态 | 当前活跃会话的元数据（ID、启动时间、工作目录、实时指标） |
| `sessions/session-*.json` | 历史会话 | 已结束会话的归档（包含持续时间、编辑计数等） |
| `data/pending-insights.jsonl` | 事件流 | 代码编辑事件的追加日志（JSON Lines 格式） |

### 2.2 守护进程工作流类型

根据 `daemon-state.json` 配置，启用 5 类工作流：

| 工作流类型 | 间隔 | 优先级 | 描述 |
|-----------|------|--------|------|
| `map` | 15分钟 | normal | 代码库映射 |
| `audit` | 10分钟 | critical | 安全分析 |
| `optimize` | 15分钟 | high | 性能优化 |
| `consolidate` | 30分钟 | low | 内存整合 |
| `testgaps` | 20分钟 | normal | 测试覆盖率分析 |

禁用工作流：`predict`（预测预加载）、`document`（自动文档）

### 2.3 会话指标追踪

每个会话记录以下指标：
- `edits`: 文件编辑次数
- `commands`: 执行的 shell 命令数
- `tasks`: 创建的任务数
- `errors`: 错误发生次数

---

## 3. 具体技术实现

### 3.1 数据结构详解

#### 3.1.1 守护进程状态 (daemon-state.json)

```json
{
  "running": boolean,              // 守护进程是否运行中
  "startedAt": ISO8601,            // 启动时间戳
  "workers": {                     // 工作流状态映射
    "<worker_type>": {
      "runCount": integer,         // 总执行次数
      "successCount": integer,     // 成功次数
      "failureCount": integer,     // 失败次数
      "averageDurationMs": float,  // 平均执行时长
      "isRunning": boolean,        // 当前是否执行中
      "nextRun": ISO8601           // 下次调度时间
    }
  },
  "config": {                      // 调度配置
    "autoStart": boolean,
    "logDir": string,              // 日志目录（绝对路径）
    "stateFile": string,           // 状态文件路径
    "maxConcurrent": integer,      // 最大并发工作流数
    "workerTimeoutMs": integer,    // 工作流超时时间
    "resourceThresholds": {        // 资源阈值
      "maxCpuLoad": float,
      "minFreeMemoryPercent": integer
    },
    "workers": [                   // 工作流配置数组
      {
        "type": string,            // 工作流类型标识
        "intervalMs": integer,     // 执行间隔
        "offsetMs": integer,       // 首次偏移延迟
        "priority": string,        // 优先级 (low/normal/high/critical)
        "description": string,     // 人类可读描述
        "enabled": boolean         // 是否启用
      }
    ]
  },
  "savedAt": ISO8601               // 状态最后保存时间
}
```

#### 3.1.2 会话状态 (sessions/*.json)

```json
{
  "id": "session-<timestamp>",     // 会话唯一ID（基于毫秒时间戳）
  "startedAt": ISO8601,            // 会话启动时间
  "cwd": string,                   // 工作目录（绝对路径）
  "context": object,               // 会话上下文（当前为空对象）
  "metrics": {
    "edits": integer,
    "commands": integer,
    "tasks": integer,
    "errors": integer
  },
  "endedAt": ISO8601,              // 仅历史会话有
  "duration": integer              // 持续时间（毫秒）
}
```

#### 3.1.3 洞察事件 (data/pending-insights.jsonl)

JSON Lines 格式，每行一个事件：

```json
{"type":"edit","file":"unknown","timestamp":<epoch_ms>,"sessionId":<string|null>}
```

**注意**：当前所有事件的 `file` 字段均为 `"unknown"`，`sessionId` 为 `null`，表明事件追踪尚未完全集成到文件级粒度。

### 3.2 关键流程

#### 3.2.1 会话生命周期

1. **启动**：创建 `sessions/current.json`，生成基于时间戳的会话ID
2. **运行**：实时更新 `current.json` 中的 `metrics`
3. **结束**：将 `current.json` 重命名为 `session-<timestamp>.json`，添加 `endedAt` 和 `duration`
4. **新建**：创建新的 `current.json`

#### 3.2.2 工作流调度

```
调度算法：
- 每个工作流独立计算下次运行时间：now + offsetMs（首次）或 now + intervalMs（后续）
- 检查资源阈值：CPU 负载 < maxCpuLoad，空闲内存 > minFreeMemoryPercent
- 优先级排序：critical > high > normal > low
- 并发控制：同时运行工作流数 <= maxConcurrent
```

### 3.3 协议与接口

该目录本身不提供网络接口，但通过以下方式与 Claude Code 集成：

1. **文件系统监控**：Claude Code 守护进程监控此目录的状态文件变化
2. **JSON 序列化**：所有状态使用标准 JSON，便于跨语言/工具解析
3. **追加写入**：`pending-insights.jsonl` 使用追加模式，支持高效事件流写入

---

## 4. 关键代码路径与文件引用

### 4.1 宿主 crate 关键文件

| 文件 | 职责 | 与 .claude-flow 关系 |
|-----|------|---------------------|
| `src/main.rs` | 程序入口，调用 `run()` | 无直接交互 |
| `src/lib.rs` | Tauri Builder 配置，命令注册 | 无直接交互 |
| `src/state.rs` | AppState 定义（Mutex 保护的子状态） | 开发时可能通过 Claude Flow 分析 |
| `src/commands/*.rs` | 7个命令模块，48个 Tauri 命令 | 主要开发目标 |
| `src/domain/*.rs` | 领域模型（Node、Config、Firmware） | 数据结构参考 |
| `tests/api_integration.rs` | 集成测试（420行，15个测试） | 测试覆盖分析目标 |
| `Cargo.toml` | 依赖定义 | 依赖分析目标 |
| `tauri.conf.json` | Tauri 应用配置 | 配置分析目标 |

### 4.2 命令模块详情

```
src/commands/
├── mod.rs          # 模块导出
├── discovery.rs    # 节点发现（540行）- mDNS + UDP 双协议
├── flash.rs        # 固件烧录（357行）- espflash 封装
├── ota.rs          # OTA 更新（448行）- HTTP multipart + HMAC 签名
├── wasm.rs         # WASM 管理（377行）- 模块生命周期
├── server.rs       # 感知服务器（403行）- 子进程管理
├── provision.rs    # NVS 配置（507行）- 二进制协议
└── settings.rs     # 应用设置（101行）- JSON 持久化
```

### 4.3 状态子系统

```rust
// src/state.rs
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,   // 节点发现状态
    pub server: Mutex<ServerState>,         // 服务器进程状态
    pub flash: Mutex<FlashState>,           // 烧录进度状态
    pub ota: Mutex<OtaState>,               // OTA 更新状态
    pub settings: Mutex<SettingsState>,     // 设置缓存状态
}
```

---

## 5. 依赖与外部交互

### 5.1 宿主 crate 依赖分析

**Tauri 生态**：
- `tauri = "2"` - 核心框架
- `tauri-plugin-shell = "2"` - 系统 shell 执行
- `tauri-plugin-dialog = "2"` - 文件对话框
- `tauri-build = "2"` - 构建时生成

**异步运行时**：
- `tokio = { workspace = true }` - 异步运行时
- `futures = "0.3"` - 异步工具

**网络发现**：
- `mdns-sd = "0.11"` - mDNS 服务发现
- `flume = "0.11"` - 异步通道

**硬件交互**：
- `tokio-serial = "5.4"` - 串口通信
- `serialport.workspace = true` - 串口枚举

**HTTP/OTA**：
- `reqwest = "0.12"` - HTTP 客户端
- `sha2 = "0.10"` + `hmac = "0.12"` - 固件签名验证

**系统信息**：
- `sysinfo = "0.32"` - 进程监控
- `libc = "0.2"` (unix) - 信号处理

### 5.2 外部工具依赖

| 工具 | 用途 | 检查命令 |
|-----|------|---------|
| `espflash` | ESP32 固件烧录 | `flash::check_espflash()` |
| `sensing-server` | 感知服务器二进制 | `server::find_server_binary()` |

### 5.3 与 ESP32 固件的协议交互

**发现协议**：
- mDNS: `_ruview._udp.local.` 服务类型
- UDP: 广播端口 5006，Magic: `RUVIEW_BEACON`
- Beacon 格式: `RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>`

**OTA 协议**：
- 端口: 8032
- 路径: `/ota/upload`
- 签名头: `X-OTA-Signature` (HMAC-SHA256)
- 哈希头: `X-OTA-SHA256`

**WASM 协议**：
- 端口: 8033
- 端点: `/wasm/list`, `/wasm/upload`, `/wasm/{id}/{action}`

**NVS 配置协议**：
- 串口波特率: 115200
- Magic: `RUVIEW_NVS`
- 二进制格式: 键值对 + 长度前缀

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 洞察数据质量问题

**问题**：`pending-insights.jsonl` 中所有事件的 `file` 为 `"unknown"`，`sessionId` 为 `null`

**影响**：
- 无法追踪具体文件变更模式
- 无法关联事件与会话
- 代码映射工作流效果受限

**建议**：
```rust
// 在 Claude Code 集成层增强事件追踪
pub struct EditEvent {
    pub type: String,           // "edit"
    pub file: String,           // 实际文件路径（而非 "unknown"）
    pub timestamp: u64,         // epoch millis
    pub session_id: String,     // 当前会话 ID
    pub change_type: String,    // "create" | "modify" | "delete"
    pub lines_changed: Option<(usize, usize)>, // 行范围
}
```

#### 6.1.2 路径硬编码问题

**问题**：`daemon-state.json` 中的 `logDir` 和 `stateFile` 使用绝对路径：
```json
"logDir": "/Users/cohen/GitHub/ruvnet/RuView/..."
```

**影响**：
- 跨机器/用户不可移植
- 可能导致日志写入失败

**建议**：
```json
"logDir": "${PROJECT_ROOT}/.claude-flow/logs",
"stateFile": "${PROJECT_ROOT}/.claude-flow/daemon-state.json"
```

#### 6.1.3 会话并发风险

**问题**：`current.json` 无锁机制，多 Claude Code 实例同时运行可能损坏文件

**建议**：
- 使用文件锁（flock）或
- 将会话数据合并到 `daemon-state.json` 统一管理

### 6.2 边界条件

#### 6.2.1 资源阈值边界

当前配置：
- `maxCpuLoad: 2` - 在 2 核系统上意味着 100% 使用率
- `minFreeMemoryPercent: 20` - 在 8GB 系统上为 1.6GB

**边界场景**：
- 编译 Rust 项目时 CPU 负载可能超过 2
- 建议根据系统核心数动态调整

#### 6.2.2 工作流超时

- `workerTimeoutMs: 300000` (5分钟)
- 对于大型代码库的 `map` 或 `audit` 可能不足

### 6.3 改进建议

#### 6.3.1 增强状态一致性

```rust
// 建议添加版本控制
{
  "version": "1.0.0",
  "running": true,
  // ...
}
```

#### 6.3.2 添加健康检查端点

```json
{
  "health": {
    "lastHeartbeat": "2026-04-05T04:19:43Z",
    "diskUsagePercent": 45,
    "pendingInsightsCount": 42,
    "oldestInsightAgeMinutes": 120
  }
}
```

#### 6.3.3 会话数据增强

```json
{
  "id": "session-...",
  "startedAt": "...",
  "context": {
    "branch": "feature/wifi-config",
    "filesModified": ["src/commands/discovery.rs"],
    "testResults": {
      "passed": 15,
      "failed": 0
    }
  }
}
```

#### 6.3.4 与宿主 crate 深度集成

建议 Claude Flow 守护进程监听：
1. `cargo check` / `cargo test` 结果
2. 编译错误和警告
3. 测试覆盖率报告
4. 性能基准测试结果

### 6.4 安全考虑

1. **敏感数据**：`ota_psk` 等敏感配置不应出现在洞察日志中
2. **路径遍历**：确保所有文件路径经过规范化处理
3. **JSON 解析**：对 `pending-insights.jsonl` 的解析应处理损坏行

---

## 7. 附录

### 7.1 文件清单

```
.claude-flow/
├── daemon-state.json              [3282 bytes] 守护进程核心状态
├── sessions/
│   ├── current.json               [12 lines] 当前会话
│   ├── session-1773100562538.json [14 lines] 历史会话 1
│   └── session-1773101285009.json [14 lines] 历史会话 2
└── data/
    └── pending-insights.jsonl     [42 lines] 编辑事件流
```

### 7.2 历史会话统计

| 会话ID | 启动时间 | 持续时间 | 编辑数 | 错误数 |
|-------|---------|---------|--------|--------|
| 1773100562538 | 2026-03-09 23:56:02 | 11分13秒 | 13 | 0 |
| 1773101285009 | 2026-03-10 00:08:05 | 13小时40分25秒 | 19 | 0 |
| 1773150558480 | 2026-03-10 13:49:18 | 活跃中 | 9 | 0 |

### 7.3 相关外部文档

- 项目根目录 `CLAUDE.md` - 项目级 Claude Code 指南
- `.claude/skills/` - Claude Code 技能定义
- `rust-port/wifi-densepose-rs/.claude-flow/` - 工作空间级 Claude Flow 状态

---

*文档结束*
