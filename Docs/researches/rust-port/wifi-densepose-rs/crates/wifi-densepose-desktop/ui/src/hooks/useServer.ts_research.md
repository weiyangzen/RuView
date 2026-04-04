# useServer.ts 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/hooks/useServer.ts`
- **大小**: 2,734 bytes
- **类型**: React Custom Hook (TypeScript)
- **所属模块**: wifi-densepose-desktop UI 层

---

## 1. 场景与职责

### 1.1 功能定位
`useServer` 是 RuView Desktop 应用中负责**感知服务器生命周期管理**的核心 React Hook。它封装了 sensing-server 子进程的启动、停止和状态监控逻辑，为 UI 提供声明式的服务器控制能力。

### 1.2 使用场景
- **Sensing 页面**: 启动/停止感知服务器，查看实时 CSI 数据
- **Dashboard 概览**: 显示服务器运行状态和端口信息
- **设置页面**: 配置服务器参数（端口、数据源等）
- **调试场景**: 监控服务器资源使用（内存、CPU）

### 1.3 架构位置
```
UI Layer (React)
    ↓ invoke
useServer Hook ←→ Tauri Backend
    ↓            ↓
  React State  server commands
    ↓            ↓
Components ←→ server.rs
    ↓            ↓
WebSocket    Child Process
    ↓            ↓
Real-time    sensing-server
Data Stream  (Rust binary)
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 说明 |
|------|------|
| `start(config?)` | 启动感知服务器，支持配置覆盖 |
| `stop()` | 停止感知服务器 |
| `refresh()` | 刷新服务器状态 |
| `status` | 当前服务器状态对象 |
| `isRunning` | 运行状态布尔值 |
| `error` | 错误信息 |

### 2.2 默认配置

```typescript
const DEFAULT_CONFIG: ServerConfig = {
  http_port: 8080,      // HTTP API 端口
  ws_port: 8765,        // WebSocket 端口
  udp_port: 5005,       // UDP CSI 数据端口
  static_dir: null,     // 静态文件目录
  model_dir: null,      // 模型文件目录
  log_level: "info",    // 日志级别
  source: "simulate",   // 数据源: auto/wifi/esp32/simulate
};
```

### 2.3 与 useNodes 的对比

| 特性 | useServer | useNodes |
|------|-----------|----------|
| 职责 | 服务器进程管理 | 节点发现 |
| 后端命令 | `start/stop/status_server` | `discover_nodes` |
| 轮询间隔 | 5s (默认) | 10s (默认) |
| 数据类型 | `ServerStatus` | `Node[]` |
| 副作用 | 启动子进程 | 网络扫描 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 启动流程 (start 函数)
```typescript
const start = useCallback(async (overrides: Partial<ServerConfig> = {}) => {
  setError(null);
  const config: ServerConfig = { ...DEFAULT_CONFIG, ...overrides };  // 1. 合并配置
  try {
    await invoke("start_server", { config });                        // 2. 调用启动命令
    await new Promise((r) => setTimeout(r, 500));                   // 3. 等待启动
    await refresh();                                                 // 4. 刷新状态
  } catch (err) {
    setError(message);                                               // 5. 错误处理
  }
}, [refresh]);
```

#### 停止流程 (stop 函数)
```typescript
const stop = useCallback(async () => {
  setError(null);
  try {
    await invoke("stop_server");                    // 1. 调用停止命令
    await new Promise((r) => setTimeout(r, 300));  // 2. 等待停止
    await refresh();                                 // 3. 刷新状态
  } catch (err) {
    setError(message);
  }
}, [refresh]);
```

#### 状态刷新 (refresh 函数)
```typescript
const refresh = useCallback(async () => {
  try {
    const s = await invoke<ServerStatus>("server_status");  // 查询状态
    setStatus(s);
    setError(null);
  } catch (err) {
    setError(message);
  }
}, []);
```

### 3.2 数据结构

#### UseServerOptions (输入配置)
```typescript
interface UseServerOptions {
  pollInterval?: number;   // 状态轮询间隔，默认 5000ms，0 禁用
}
```

#### UseServerReturn (返回对象)
```typescript
interface UseServerReturn {
  status: ServerStatus | null;                    // 服务器状态
  isRunning: boolean;                             // 是否运行中
  error: string | null;                           // 错误信息
  start: (config?: Partial<ServerConfig>) => Promise<void>;  // 启动
  stop: () => Promise<void>;                      // 停止
  refresh: () => Promise<void>;                   // 刷新状态
}
```

#### ServerConfig 类型 (来自 types.ts)
```typescript
interface ServerConfig {
  http_port: number;        // HTTP API 端口
  ws_port: number;          // WebSocket 端口
  udp_port: number;         // UDP 数据端口
  static_dir: string | null;
  model_dir: string | null;
  log_level: string;        // trace/debug/info/warn/error
  source: DataSource;       // auto/wifi/esp32/simulate
}
```

#### ServerStatus 类型 (来自 types.ts)
```typescript
interface ServerStatus {
  running: boolean;         // 运行状态
  pid: number | null;       // 进程 ID
  http_port: number | null;
  ws_port: number | null;
  udp_port: number | null;
  uptime_secs: number | null;
  error: string | null;
}
```

**注意**: 前端 `ServerStatus` 与后端 `ServerStatusResponse` 略有不同，后端还包含 `memory_mb` 和 `cpu_percent` 字段，但前端类型未定义。

### 3.3 Tauri 命令协议

| 命令 | 参数 | 返回 | Rust 实现 |
|------|------|------|-----------|
| `start_server` | `{ config: ServerConfig }` | `ServerStartResult` | `server.rs:74` |
| `stop_server` | - | `()` | `server.rs:150` |
| `server_status` | - | `ServerStatusResponse` | `server.rs:249` |
| `restart_server` | `config?: ServerConfig` | `ServerStartResult` | `server.rs:297` |

### 3.4 数据源类型

```typescript
type DataSource = "auto" | "wifi" | "esp32" | "simulate";
```

| 数据源 | 说明 |
|--------|------|
| `auto` | 自动检测可用数据源 |
| `wifi` | 使用 WiFi RSSI 数据 |
| `esp32` | 使用真实 ESP32 CSI 数据 |
| `simulate` | 使用模拟数据（默认，用于演示） |

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
useServer.ts:53
    ↓ invoke("start_server", { config })
Tauri IPC Layer
    ↓
server.rs:74 start_server()
    ↓
find_server_binary()  // 查找二进制文件
    ↓
Command::spawn()      // 启动子进程
    ↓
ServerState 更新      // 保存 PID 和端口
```

```
useServer.ts:69
    ↓ invoke("stop_server")
Tauri IPC Layer
    ↓
server.rs:150 stop_server()
    ↓
libc::kill(SIGTERM)   // 优雅终止
    ↓
tokio::time::sleep(500ms)
    ↓
System::refresh_processes()  // 检查是否仍在运行
    ↓
libc::kill(SIGKILL)   // 强制终止（如需要）
    ↓
child.wait()          // 等待进程退出
    ↓
ServerState 清理
```

### 4.2 相关文件

| 文件路径 | 职责 |
|---------|------|
| `ui/src/hooks/useServer.ts` | 当前文件，React Hook 封装 |
| `ui/src/types.ts` | ServerConfig/ServerStatus 类型定义 |
| `ui/src/pages/Sensing.tsx` | 主要使用方，Sensing 页面 |
| `ui/src/pages/Dashboard.tsx:55` | Dashboard 中使用 server_status |
| `src/commands/server.rs` | 后端服务器命令实现 |
| `src/state.rs` | ServerState 全局状态 |

### 4.3 服务器二进制查找策略

后端 `server.rs:19` 按以下优先级查找 sensing-server 二进制：

1. **自定义路径**: `config.server_path`
2. **应用资源目录**: `Contents/Resources/bin/sensing-server` (macOS)
3. **可执行文件同级目录**: 与 desktop 应用同一目录
4. **系统 PATH**: 使用 `which sensing-server` 查找

### 4.4 进程管理策略

后端 `server.rs:150` 采用**优雅 + 强制**的两阶段终止策略：

```rust
// 阶段 1: SIGTERM 优雅终止
libc::kill(-(pid as i32), libc::SIGTERM);  // 进程组
libc::kill(pid as i32, libc::SIGTERM);     // 主进程

tokio::time::sleep(Duration::from_millis(500)).await;

// 阶段 2: 检查是否仍在运行
if still_running {
    libc::kill(-(pid as i32), libc::SIGKILL);  // 强制终止
    libc::kill(pid as i32, libc::SIGKILL);
    child.kill();  // 备用方案
}
```

---

## 5. 依赖与外部交互

### 5.1 前端依赖

```typescript
import { useState, useEffect, useCallback, useRef } from "react";
import { invoke } from "@tauri-apps/api/core";
import type { ServerConfig, ServerStatus } from "../types";
```

| 依赖 | 用途 |
|------|------|
| React hooks | 状态管理和生命周期 |
| @tauri-apps/api/core | Tauri IPC 调用 |
| ../types | ServerConfig/ServerStatus 类型 |

### 5.2 后端依赖

| 模块 | 用途 |
|------|------|
| std::process::Command | 子进程管理 |
| sysinfo | 进程状态查询 (内存、CPU) |
| libc | Unix 信号发送 (SIGTERM/SIGKILL) |
| tokio | 异步运行时 |

### 5.3 交互时序

```
Component Mount
    ↓
useEffect: refresh()  // 初始状态检查
    ↓
useEffect: setup interval (if pollInterval > 0)
    ↓
User clicks "Start Server"
    ↓
start({ source: "simulate" })
    ↓
invoke("start_server", { config })
    ↓
Tauri Backend spawn child process
    ↓
await sleep(500ms)  // 等待启动
    ↓
refresh()  // 获取 PID 和端口
    ↓
WebSocket 连接 (Sensing.tsx)
    ↓
ws://127.0.0.1:{ws_port}/ws/sensing
    ↓
Real-time data streaming
```

### 5.4 WebSocket 集成

`Sensing.tsx` 在服务器启动后自动建立 WebSocket 连接：

```typescript
useEffect(() => {
  if (!isRunning || !status?.ws_port) return;
  
  const wsUrl = `ws://127.0.0.1:${status.ws_port}/ws/sensing`;
  const ws = new WebSocket(wsUrl);
  
  ws.onmessage = (event) => {
    const update = JSON.parse(event.data);
    // 处理 CSI 数据、分类结果、生命体征等
  };
  
  // 断线重连逻辑...
}, [isRunning, status?.ws_port]);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 硬编码延迟
```typescript
await new Promise((r) => setTimeout(r, 500));  // start 等待
await new Promise((r) => setTimeout(r, 300));  // stop 等待
```
- **问题**: 固定延迟可能不足或过度
- **场景**: 慢速系统上 500ms 可能不够服务器启动
- **改进**: 使用轮询检查端口是否就绪，而非固定延迟

#### 风险 2: 状态不一致
```typescript
const isRunning = status?.running ?? false;
```
- **问题**: `isRunning` 依赖 `status`，但 `status` 可能为 null
- **场景**: 初始加载时 `isRunning` 为 false，即使服务器实际在运行
- **改进**: 添加加载状态指示器

#### 风险 3: 竞态条件
```typescript
const handleStart = async () => {
  setStarting(true);
  try {
    await start({ source: dataSource });
  } finally {
    setStarting(false);
  }
};
```
- **问题**: 用户可能快速点击 Start/Stop 导致状态混乱
- **现状**: Sensing.tsx 使用 `starting/stopping` 状态防护，但 hook 本身无防护

#### 风险 4: 错误信息丢失
```typescript
const message = err instanceof Error ? err.message : String(err);
setError(message);
```
- **问题**: 错误类型丢失，无法区分启动失败原因
- **场景**: 二进制未找到 vs 端口被占用 vs 权限不足

#### 风险 5: 前端类型与后端不匹配
- **前端**: `ServerStatus` 无 `memory_mb`/`cpu_percent`
- **后端**: `ServerStatusResponse` 包含这些字段
- **问题**: 无法在前端显示资源使用情况

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| `pollInterval = 0` | 禁用自动轮询，仅支持手动刷新 |
| 服务器崩溃 | 下次轮询时 `status.running = false` |
| 端口被占用 | `start()` 抛出错误，error 状态填充 |
| 二进制未找到 | `start()` 抛出错误，提示构建指令 |
| 重复启动 | 后端返回 "Server is already running" 错误 |
| 停止未运行的服务器 | 后端返回 "Server is not running" 错误 |

### 6.3 改进建议

#### 建议 1: 端口就绪检测替代固定延迟
```typescript
const start = useCallback(async (overrides: Partial<ServerConfig> = {}) => {
  const config = { ...DEFAULT_CONFIG, ...overrides };
  await invoke("start_server", { config });
  
  // 轮询等待端口就绪，而非固定延迟
  const maxAttempts = 20;
  for (let i = 0; i < maxAttempts; i++) {
    await new Promise(r => setTimeout(r, 100));
    try {
      const response = await fetch(`http://127.0.0.1:${config.http_port}/health`);
      if (response.ok) break;
    } catch {}
  }
  
  await refresh();
}, [refresh]);
```

#### 建议 2: 添加操作状态防护
```typescript
export function useServer(options: UseServerOptions = {}): UseServerReturn {
  const [isStarting, setIsStarting] = useState(false);
  const [isStopping, setIsStopping] = useState(false);
  
  const start = useCallback(async (overrides?: Partial<ServerConfig>) => {
    if (isStarting || isStopping || isRunning) return;
    setIsStarting(true);
    // ...
  }, [isStarting, isStopping, isRunning]);
  
  return {
    // ...
    isStarting,
    isStopping,
    isBusy: isStarting || isStopping,
  };
}
```

#### 建议 3: 统一前后端类型
```typescript
// types.ts - 更新 ServerStatus
interface ServerStatus {
  running: boolean;
  pid: number | null;
  http_port: number | null;
  ws_port: number | null;
  udp_port: number | null;
  uptime_secs: number | null;
  error: string | null;
  // 新增字段
  memory_mb?: number | null;
  cpu_percent?: number | null;
}
```

#### 建议 4: 错误分类处理
```typescript
type ServerError = 
  | { type: 'BINARY_NOT_FOUND'; message: string }
  | { type: 'PORT_IN_USE'; port: number; message: string }
  | { type: 'PERMISSION_DENIED'; message: string }
  | { type: 'ALREADY_RUNNING'; message: string }
  | { type: 'UNKNOWN'; message: string };

// 后端返回结构化错误，前端根据类型显示不同提示
```

#### 建议 5: 日志流订阅
```typescript
// 添加日志订阅功能
const { logs, clearLogs } = useServer({ 
  pollInterval: 5000,
  enableLogStream: true  // 订阅 server_logs 命令
});

// 后端 server.rs:330 server_logs 命令已实现但前端未使用
```

#### 建议 6: 使用 SWR/React Query
```typescript
import useSWR from 'swr';

export function useServer(options: UseServerOptions = {}) {
  const { pollInterval = 5000 } = options;
  
  const { data: status, mutate: refresh } = useSWR(
    'server_status',
    () => invoke<ServerStatus>("server_status"),
    { refreshInterval: pollInterval }
  );
  
  const start = useCallback(async (config?: Partial<ServerConfig>) => {
    await invoke("start_server", { config: { ...DEFAULT_CONFIG, ...config } });
    await refresh();
  }, [refresh]);
  
  // ...
}
```

### 6.4 测试建议

```typescript
describe('useServer', () => {
  it('should not allow concurrent start operations', async () => {
    // 测试并发控制
  });
  
  it('should handle server crash gracefully', async () => {
    // 模拟进程崩溃，验证状态更新
  });
  
  it('should cleanup interval on unmount', () => {
    // 测试清理逻辑
  });
  
  it('should merge config overrides correctly', () => {
    // 测试配置合并
  });
  
  it('should handle binary not found error', async () => {
    // 测试特定错误类型
  });
});
```

---

## 7. 总结

`useServer` 是一个功能完整的感知服务器管理 Hook，封装了子进程的生命周期管理。它通过 Tauri IPC 与 Rust 后端通信，实现了服务器的启动、停止和状态监控。

**优点**:
- 接口简洁，易于集成
- 支持配置覆盖和自动轮询
- 与 WebSocket 数据流无缝集成

**改进空间**:
- 固定延迟可替换为端口就绪检测
- 前后端类型定义不一致
- 错误处理可更精细化
- 可使用 SWR/React Query 优化数据获取

**关键依赖**:
- 后端 `sensing-server` 二进制必须存在
- 端口 8080/8765/5005 默认可用（或被配置覆盖）
