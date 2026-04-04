# Hooks 目录深度研究文档

## 研究范围

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/hooks`

**研究文件**:
- `useNodes.ts` - 节点发现与管理 Hook
- `useServer.ts` - 感知服务器控制 Hook

**上下文依赖**:
- 前端调用方: `App.tsx`, `pages/Nodes.tsx`, `pages/Sensing.tsx`, `pages/NetworkDiscovery.tsx`, `pages/Dashboard.tsx`
- 后端命令: `src/commands/discovery.rs`, `src/commands/server.rs`
- 类型定义: `src/types.ts`, `src/domain/node.rs`
- 状态管理: `src/state.rs`

---

## 1. 场景与职责

### 1.1 整体定位

该 hooks 目录是 RuView Desktop 前端的核心状态管理层，负责封装与 Tauri 后端的 IPC 通信逻辑，为 React 组件提供声明式的硬件设备管理能力。

### 1.2 useNodes Hook 职责

**业务场景**: ESP32 CSI 节点网络发现与管理

**核心职责**:
1. **节点发现**: 通过 Tauri IPC 调用 Rust 后端的 `discover_nodes` 命令
2. **自动轮询**: 支持可配置的定时扫描（默认 10 秒间隔）
3. **状态统计**: 实时计算在线/离线节点数量
4. **手动触发**: 提供 `scan()` 方法供 UI 手动刷新

**使用场景**:
- `Nodes.tsx`: 节点列表页面，展示所有发现的设备
- `NetworkDiscovery.tsx`: 网络发现页面，支持搜索和筛选
- `Dashboard.tsx`: 仪表盘概览，显示节点统计
- `App.tsx`: 底部状态栏，实时显示在线节点数

### 1.3 useServer Hook 职责

**业务场景**: 感知服务器（Sensing Server）生命周期管理

**核心职责**:
1. **服务器控制**: 启动/停止感知服务器进程
2. **状态监控**: 轮询服务器运行状态（默认 5 秒间隔）
3. **配置管理**: 支持动态配置 HTTP/WebSocket/UDP 端口和数据源
4. **资源追踪**: 监控 PID、内存、CPU 使用率

**使用场景**:
- `Sensing.tsx`: 感知数据页面，控制服务器启停并接收 WebSocket 数据
- `Dashboard.tsx`: 仪表盘显示服务器状态
- `App.tsx`: 全局状态栏显示服务器运行状态

---

## 2. 功能点目的

### 2.1 useNodes 功能矩阵

| 功能 | 目的 | 用户价值 |
|------|------|----------|
| `discover_nodes` IPC 调用 | 发现局域网内的 ESP32 设备 | 自动发现硬件，无需手动配置 |
| 自动轮询 (10s) | 保持节点列表实时更新 | 及时发现设备上线/离线 |
| 健康状态统计 | 计算 online/offline 数量 | 一目了然网络健康状况 |
| 扫描状态管理 | 防止重复扫描，提供反馈 | 良好的 UX，避免重复操作 |
| 错误处理 | 捕获并展示 discovery 错误 | 清晰的错误提示 |

### 2.2 useServer 功能矩阵

| 功能 | 目的 | 用户价值 |
|------|------|----------|
| `start_server` IPC 调用 | 启动感知服务器子进程 | 一键启动数据收集服务 |
| `stop_server` IPC 调用 | 优雅停止服务器 | 安全释放资源 |
| `server_status` 轮询 | 监控服务器健康 | 实时了解服务状态 |
| 配置合并 | 支持默认+自定义配置 | 灵活适配不同环境 |
| 启动延迟处理 | 500ms 延迟后刷新状态 | 确保状态同步准确 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 节点发现流程 (useNodes.scan)

```
UI 调用 scan()
    ↓
检查 isScanning 状态（防止并发）
    ↓
设置 isScanning=true, error=null
    ↓
调用 Tauri invoke("discover_nodes", { timeoutMs: 5000 })
    ↓
Rust 后端执行：
    - mDNS 浏览 (_ruview._udp.local.)
    - UDP 广播探测 (port 5006)
    - 合并结果，按 MAC 去重
    ↓
返回 Node[] 数组
    ↓
更新 React state: setNodes(discovered)
    ↓
设置 isScanning=false
```

#### 3.1.2 服务器启动流程 (useServer.start)

```
UI 调用 start(config)
    ↓
合并配置: { ...DEFAULT_CONFIG, ...overrides }
    ↓
调用 Tauri invoke("start_server", { config })
    ↓
Rust 后端执行：
    - 检查 server 是否已在运行
    - 查找 sensing-server 二进制文件
      (自定义路径 → bundled → 同级目录 → PATH)
    - 构建命令行参数 (--http-port, --ws-port, --source 等)
    - spawn 子进程
    - 存储 Child 进程句柄到 state
    ↓
等待 500ms（进程启动时间）
    ↓
调用 refresh() 获取最新状态
    ↓
更新 React state: setStatus(s)
```

#### 3.1.3 自动轮询机制

**useNodes 轮询**:
```typescript
useEffect(() => {
  if (pollInterval <= 0) return;
  intervalRef.current = setInterval(() => {
    scan();
  }, pollInterval);
  return () => clearInterval(intervalRef.current);
}, [pollInterval]);
```

**useServer 轮询**:
```typescript
useEffect(() => {
  if (pollInterval <= 0) return;
  intervalRef.current = setInterval(refresh, pollInterval);
  return () => clearInterval(intervalRef.current);
}, [pollInterval, refresh]);
```

### 3.2 数据结构

#### 3.2.1 TypeScript 类型定义

```typescript
// useNodes 返回类型
interface UseNodesReturn {
  nodes: Node[];              // 发现的节点列表
  isScanning: boolean;        // 扫描中状态
  error: string | null;       // 错误信息
  scan: () => Promise<void>;  // 手动扫描方法
  total: number;              // 节点总数
  onlineCount: number;        // 在线节点数
  offlineCount: number;       // 离线节点数
}

// useServer 返回类型
interface UseServerReturn {
  status: ServerStatus | null;   // 服务器状态
  isRunning: boolean;            // 运行中状态
  error: string | null;          // 错误信息
  start: (config?: Partial<ServerConfig>) => Promise<void>;  // 启动
  stop: () => Promise<void>;     // 停止
  refresh: () => Promise<void>;  // 刷新状态
}
```

#### 3.2.2 Rust 后端类型

```rust
// Node 领域模型 (domain/node.rs)
pub struct DiscoveredNode {
    pub ip: String,
    pub mac: Option<String>,
    pub hostname: Option<String>,
    pub node_id: u8,
    pub firmware_version: Option<String>,
    pub health: HealthStatus,  // Online | Offline | Degraded
    pub last_seen: String,     // ISO 8601
    pub chip: Chip,            // Esp32 | Esp32s2 | Esp32s3 | Esp32c3 | Esp32c6
    pub mesh_role: MeshRole,   // Coordinator | Node | Aggregator
    pub discovery_method: DiscoveryMethod,  // Mdns | UdpProbe | HttpSweep | Manual
    pub tdm_slot: Option<u8>,
    pub tdm_total: Option<u8>,
    pub edge_tier: Option<u8>,
    pub uptime_secs: Option<u64>,
    pub capabilities: Option<NodeCapabilities>,  // { wasm, ota, csi }
    pub friendly_name: Option<String>,
    pub notes: Option<String>,
}

// Server 状态 (state.rs)
pub struct ServerState {
    pub running: bool,
    pub pid: Option<u32>,
    pub http_port: Option<u16>,
    pub ws_port: Option<u16>,
    pub udp_port: Option<u16>,
    pub child: Option<Child>,  // 进程句柄
    pub start_time: Option<Instant>,
}
```

### 3.3 IPC 协议/命令

#### 3.3.1 Tauri Command 映射

| Hook 方法 | Tauri Command | 参数 | 返回值 |
|-----------|---------------|------|--------|
| `scan()` | `discover_nodes` | `{ timeoutMs: number }` | `Node[]` |
| `start(config)` | `start_server` | `{ config: ServerConfig }` | `ServerStartResult` |
| `stop()` | `stop_server` | - | `()` |
| `refresh()` | `server_status` | - | `ServerStatusResponse` |

#### 3.3.2 Discovery 协议细节

**mDNS 发现**:
- Service Type: `_ruview._udp.local.`
- 解析 TXT 记录获取元数据: chip, role, node_id, version, tdm_slot, capabilities

**UDP 发现**:
- 广播端口: 5006
- 发送 beacon: `RUVIEW_DISCOVER`
- 响应格式: `RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>`

#### 3.3.3 Server 配置协议

```typescript
const DEFAULT_CONFIG: ServerConfig = {
  http_port: 8080,      // HTTP API 端口
  ws_port: 8765,        // WebSocket 实时数据端口
  udp_port: 5005,       // UDP CSI 数据端口
  static_dir: null,     // 静态文件目录
  model_dir: null,      // ML 模型目录
  log_level: "info",    // 日志级别
  source: "simulate",   // 数据源: auto | wifi | esp32 | simulate
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 前端代码路径

```
ui/src/hooks/
├── useNodes.ts          # 节点发现 Hook (91 行)
└── useServer.ts         # 服务器控制 Hook (108 行)

ui/src/
├── types.ts             # TypeScript 类型定义 (231 行)
├── App.tsx              # 主应用组件，全局状态轮询 (359 行)
└── pages/
    ├── Dashboard.tsx    # 仪表盘，使用 hooks (355 行)
    ├── Nodes.tsx        # 节点列表，使用 useNodes (286 行)
    ├── NetworkDiscovery.tsx  # 网络发现，使用 discover_nodes (1000+ 行)
    └── Sensing.tsx      # 感知页面，使用 useServer + WebSocket (748 行)
```

### 4.2 后端代码路径

```
src/
├── lib.rs               # Tauri 命令注册入口 (52 行)
├── state.rs             # 应用状态管理 (207 行)
├── commands/
│   ├── discovery.rs     # 节点发现实现 (540 行)
│   ├── server.rs        # 服务器控制实现 (403 行)
│   └── mod.rs           # 命令模块导出
└── domain/
    └── node.rs          # 节点领域模型 (133 行)
```

### 4.3 关键代码片段

#### 4.3.1 useNodes 核心实现

```typescript
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/hooks/useNodes.ts:33-50
const scan = useCallback(async () => {
  if (isScanning) return;
  setIsScanning(true);
  setError(null);

  try {
    const discovered = await invoke<Node[]>("discover_nodes", {
      timeoutMs: 5000,
    });
    setNodes(discovered);
  } catch (err) {
    const message = err instanceof Error ? err.message : String(err);
    setError(message);
  } finally {
    setIsScanning(false);
  }
}, [isScanning]);
```

#### 4.3.2 useServer 核心实现

```typescript
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/hooks/useServer.ts:48-77
const start = useCallback(
  async (overrides: Partial<ServerConfig> = {}) => {
    setError(null);
    const config: ServerConfig = { ...DEFAULT_CONFIG, ...overrides };
    try {
      await invoke("start_server", { config });
      await new Promise((r) => setTimeout(r, 500));  // 启动延迟
      await refresh();
    } catch (err) {
      const message = err instanceof Error ? err.message : String(err);
      setError(message);
    }
  },
  [refresh]
);

const stop = useCallback(async () => {
  setError(null);
  try {
    await invoke("stop_server");
    await new Promise((r) => setTimeout(r, 300));  // 停止延迟
    await refresh();
  } catch (err) {
    const message = err instanceof Error ? err.message : String(err);
    setError(message);
  }
}, [refresh]);
```

#### 4.3.3 Rust 发现实现

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/discovery.rs:33-70
#[tauri::command]
pub async fn discover_nodes(
    timeout_ms: Option<u64>,
    state: State<'_, AppState>,
) -> Result<Vec<DiscoveredNode>, String> {
    let timeout_duration = Duration::from_millis(timeout_ms.unwrap_or(3000));

    // mDNS 和 UDP 并发发现
    let (mdns_nodes, udp_nodes) = tokio::join!(
        discover_via_mdns(timeout_duration),
        discover_via_udp(timeout_duration),
    );

    // 合并结果，按 MAC 去重
    let mut registry = NodeRegistry::new();
    for node in mdns_nodes.unwrap_or_default() {
        if let Some(ref mac) = node.mac {
            registry.upsert(MacAddress::new(mac), node);
        }
    }
    for node in udp_nodes.unwrap_or_default() {
        if let Some(ref mac) = node.mac {
            registry.upsert(MacAddress::new(mac), node);
        }
    }

    let nodes: Vec<DiscoveredNode> = registry.all().into_iter().cloned().collect();
    
    // 更新全局状态
    {
        let mut discovery = state.discovery.lock().map_err(|e| e.to_string())?;
        discovery.nodes = nodes.clone();
    }

    Ok(nodes)
}
```

#### 4.3.4 Rust 服务器启动实现

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/server.rs:73-144
#[tauri::command]
pub async fn start_server(
    app: AppHandle,
    config: ServerConfig,
    state: State<'_, AppState>,
) -> Result<ServerStartResult, String> {
    // 检查是否已运行
    {
        let srv = state.server.lock().map_err(|e| e.to_string())?;
        if srv.running {
            return Err("Server is already running".into());
        }
    }

    // 查找二进制文件
    let server_path = find_server_binary(&app, config.server_path.as_deref())?;

    // 构建命令
    let mut cmd = Command::new(&server_path);
    if let Some(port) = config.http_port {
        cmd.args(["--http-port", &port.to_string()]);
    }
    // ... 更多参数

    // 启动进程
    let child = cmd.spawn()
        .map_err(|e| format!("Failed to start server: {}", e))?;
    let pid = child.id();

    // 存储状态
    {
        let mut srv = state.server.lock().map_err(|e| e.to_string())?;
        srv.running = true;
        srv.pid = Some(pid);
        srv.child = Some(child);
    }

    Ok(ServerStartResult { pid, ... })
}
```

---

## 5. 依赖与外部交互

### 5.1 前端依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `@tauri-apps/api` | ^2.0.0 | Tauri IPC 调用核心 |
| `react` | ^18.3.1 | Hook 运行时依赖 |

### 5.2 后端依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `tauri` | 2 | 应用框架，提供 IPC 机制 |
| `mdns-sd` | 0.11 | mDNS 服务发现 |
| `tokio` | workspace | 异步运行时 |
| `tokio-serial` | 5.4 | 串口通信 |
| `sysinfo` | 0.32 | 进程资源监控 |
| `libc` | 0.2 | Unix 信号处理 (SIGTERM/SIGKILL) |

### 5.3 外部进程交互

**感知服务器 (sensing-server)**:
- 二进制名称: `sensing-server`
- 搜索路径: 自定义配置 → bundled resources → 同级目录 → PATH
- 启动参数: `--http-port`, `--ws-port`, `--udp-port`, `--bind`, `--log-level`, `--source`
- 进程管理: 通过 `std::process::Child` 句柄控制

### 5.4 网络协议交互

| 协议 | 端口 | 用途 |
|------|------|------|
| mDNS | 5353/UDP | 服务发现 (_ruview._udp.local.) |
| UDP Beacon | 5006/UDP | 节点发现广播 |
| HTTP | 8080 (可配置) | REST API |
| WebSocket | 8765 (可配置) | 实时感知数据流 |
| UDP CSI | 5005 (可配置) | CSI 原始数据接收 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发扫描风险

**问题**: `useNodes.scan()` 依赖 `isScanning` state 防止并发，但存在竞态条件窗口。

```typescript
// 潜在问题：多次快速点击可能导致多次调用
if (isScanning) return;  // 检查时的值可能已经过时
setIsScanning(true);     // 异步更新，非原子操作
```

**建议**: 使用 `useRef` 存储同步的扫描状态标志。

#### 6.1.2 内存泄漏风险

**问题**: `useServer` 的 `refresh` 回调在 `useEffect` 依赖数组中，每次渲染都会重新创建 interval。

```typescript
// 当前实现：每次 pollInterval 变化都会重新设置 interval
useEffect(() => {
  intervalRef.current = setInterval(refresh, pollInterval);
  return () => clearInterval(intervalRef.current);
}, [pollInterval, refresh]);  // refresh 是新的函数引用
```

**建议**: 使用 `useCallback` 稳定 `refresh` 引用，或改用 `setTimeout` 链式调用。

#### 6.1.3 进程僵尸风险

**问题**: Rust 后端 `stop_server` 使用 SIGTERM/SIGKILL，但异常情况下可能残留孤儿进程。

```rust
// server.rs:170-208
// SIGTERM 后检查进程是否存活，但存在竞态条件
```

**建议**: 
1. 使用进程组 (process group) 确保子进程一起终止
2. 添加 `waitpid` 等待进程完全退出
3. 启动时检查并清理已存在的同名进程

#### 6.1.4 WebSocket 重连风暴

**问题**: `Sensing.tsx` 中 WebSocket 断线后固定 3 秒重连，在网络不稳定时可能产生重连风暴。

```typescript
// Sensing.tsx:398
reconnectTimeoutRef.current = window.setTimeout(connect, WS_RECONNECT_DELAY_MS);  // 固定 3s
```

**建议**: 实现指数退避算法 (exponential backoff)。

### 6.2 边界情况

| 场景 | 当前行为 | 期望行为 |
|------|----------|----------|
| Tauri API 不可用 (浏览器预览) | 静默失败，显示默认值 | 显示"桌面应用模式不可用"提示 |
| 发现超时 (网络隔离) | 返回空数组 | 显示具体超时原因 |
| 服务器二进制不存在 | 返回错误消息 | 引导用户下载/构建 |
| 端口被占用 | 启动失败，返回错误 | 自动尝试下一个可用端口 |
| 节点 MAC 冲突 | 后发现的覆盖先发现的 | 保留最新时间戳的节点 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **虚拟滚动**: `Nodes.tsx` 在节点数量大时（>100）可能卡顿，建议实现虚拟滚动。

2. **增量更新**: 当前每次扫描都替换整个 `nodes` 数组，建议实现增量更新保留 UI 状态。

3. **防抖处理**: `NetworkDiscovery.tsx` 的搜索框应添加防抖，避免频繁过滤计算。

#### 6.3.2 可靠性增强

1. **连接池**: 为 HTTP API 调用添加连接池，减少 TCP 握手开销。

2. **健康检查**: 对发现的节点进行 HTTP 健康检查，而非仅依赖发现时间戳。

3. **持久化**: 将发现的节点列表持久化到本地存储，提升启动体验。

#### 6.3.3 可观测性

1. **指标收集**: 添加扫描耗时、成功率、服务器资源使用等指标。

2. **日志关联**: 前端操作日志与后端日志关联，便于问题排查。

3. **性能监控**: 监控 Hook 渲染次数，检测不必要的重渲染。

#### 6.3.4 代码重构

1. **提取通用逻辑**: `useNodes` 和 `useServer` 的轮询逻辑高度相似，可提取为 `usePolling` Hook。

```typescript
// 建议实现
function usePolling<T>(
  fetcher: () => Promise<T>,
  options: { pollInterval?: number; autoStart?: boolean }
): { data: T | null; isLoading: boolean; error: string | null; refresh: () => Promise<void> }
```

2. **类型安全**: 使用 `@tanstack/react-query` 替代原生 `useState` + `useEffect`，获得更好的缓存和错误处理。

3. **测试覆盖**: 当前 hooks 缺乏单元测试，建议使用 `@testing-library/react` 添加测试。

### 6.4 安全考虑

1. **命令注入**: `configure_esp32_wifi` 命令直接拼接用户输入到串口命令，存在注入风险。

2. **路径遍历**: `find_server_binary` 使用用户提供的 `server_path`，需验证路径合法性。

3. **CORS**: WebSocket 连接使用 `ws://127.0.0.1`，在生产环境应考虑 wss。

---

## 7. 附录

### 7.1 文件清单

| 文件路径 | 行数 | 描述 |
|----------|------|------|
| `ui/src/hooks/useNodes.ts` | 91 | 节点发现 Hook |
| `ui/src/hooks/useServer.ts` | 108 | 服务器控制 Hook |
| `ui/src/types.ts` | 231 | 前端类型定义 |
| `ui/src/App.tsx` | 359 | 主应用组件 |
| `ui/src/pages/Nodes.tsx` | 286 | 节点列表页面 |
| `ui/src/pages/Sensing.tsx` | 748 | 感知控制页面 |
| `ui/src/pages/NetworkDiscovery.tsx` | 1000+ | 网络发现页面 |
| `ui/src/pages/Dashboard.tsx` | 355 | 仪表盘页面 |
| `src/commands/discovery.rs` | 540 | 发现命令实现 |
| `src/commands/server.rs` | 403 | 服务器命令实现 |
| `src/state.rs` | 207 | 应用状态管理 |
| `src/domain/node.rs` | 133 | 节点领域模型 |
| `tests/api_integration.rs` | 420 | API 集成测试 |

### 7.2 测试覆盖

当前 hooks 目录无直接测试，依赖下游页面组件的集成测试。建议添加：

1. Hook 单元测试（使用 `renderHook`）
2. Mock Tauri IPC 调用
3. 测试轮询逻辑和清理行为

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
