# useNodes.ts 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/hooks/useNodes.ts`
- **大小**: 2,323 bytes
- **类型**: React Custom Hook (TypeScript)
- **所属模块**: wifi-densepose-desktop UI 层

---

## 1. 场景与职责

### 1.1 功能定位
`useNodes` 是 RuView Desktop 应用中负责**节点发现与管理**的核心 React Hook。它封装了 ESP32 CSI 设备的网络发现逻辑，为 UI 组件提供声明式的节点数据获取能力。

### 1.2 使用场景
- **网络发现页面**: 扫描局域网内的 ESP32 设备
- **节点列表展示**: 实时显示已发现节点的状态
- **Dashboard 概览**: 提供节点统计信息（总数/在线/离线）
- **OTA 更新**: 获取可更新固件的节点列表
- **Mesh 网络可视化**: 为拓扑图提供节点数据

### 1.3 架构位置
```
UI Layer (React)
    ↓ invoke
useNodes Hook ←→ Tauri Backend
    ↓            ↓
  React State  discover_nodes command
    ↓            ↓
Components ←→ discovery.rs
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 说明 |
|------|------|
| `scan()` | 手动触发节点扫描，调用后端 `discover_nodes` 命令 |
| `nodes` | 当前发现的节点列表，类型为 `Node[]` |
| `isScanning` | 扫描状态标识，防止并发扫描 |
| `error` | 错误信息，扫描失败时填充 |
| `total/onlineCount/offlineCount` | 派生统计信息 |

### 2.2 自动轮询机制
- **默认轮询间隔**: 10 秒 (`pollInterval = 10_000`)
- **自动扫描**: 支持 `autoScan` 选项，mount 时自动触发
- **清理机制**: unmount 时自动清除 interval

### 2.3 与 useServer 的对比

| 特性 | useNodes | useServer |
|------|----------|-----------|
| 职责 | 节点发现 | 感知服务器管理 |
| 后端命令 | `discover_nodes` | `start/stop/status_server` |
| 轮询间隔 | 10s (默认) | 5s (默认) |
| 数据类型 | `Node[]` | `ServerStatus` |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 扫描流程 (scan 函数)
```typescript
const scan = useCallback(async () => {
  if (isScanning) return;           // 1. 防并发
  setIsScanning(true);
  setError(null);

  try {
    const discovered = await invoke<Node[]>("discover_nodes", {
      timeoutMs: 5000,              // 2. 调用 Tauri 命令
    });
    setNodes(discovered);           // 3. 更新状态
  } catch (err) {
    setError(message);              // 4. 错误处理
  } finally {
    setIsScanning(false);
  }
}, [isScanning]);
```

#### 自动轮询 Effect
```typescript
useEffect(() => {
  if (pollInterval <= 0) return;

  intervalRef.current = setInterval(() => {
    scan();                         // 定期执行扫描
  }, pollInterval);

  return () => {
    if (intervalRef.current) {
      clearInterval(intervalRef.current);  // 清理
      intervalRef.current = null;
    }
  };
}, [pollInterval]);  // eslint-disable-line react-hooks/exhaustive-deps
```

### 3.2 数据结构

#### UseNodesOptions (输入配置)
```typescript
interface UseNodesOptions {
  pollInterval?: number;   // 轮询间隔，默认 10000ms，0 禁用
  autoScan?: boolean;      // mount 时是否自动扫描，默认 false
}
```

#### UseNodesReturn (返回对象)
```typescript
interface UseNodesReturn {
  nodes: Node[];           // 节点列表
  isScanning: boolean;     // 扫描中状态
  error: string | null;    // 错误信息
  scan: () => Promise<void>;  // 手动扫描函数
  total: number;           // 总节点数 (派生)
  onlineCount: number;     // 在线节点数 (派生)
  offlineCount: number;    // 离线节点数 (派生)
}
```

#### Node 类型 (来自 types.ts)
```typescript
interface Node {
  ip: string;                    // IP 地址
  mac: MacAddress | null;        // MAC 地址
  hostname: string | null;       // 主机名
  node_id: number;               // 节点 ID
  firmware_version: string | null;
  tdm_slot: number | null;       // TDM 时隙
  tdm_total: number | null;
  edge_tier: number | null;      // 边缘层级
  uptime_secs: number | null;    // 运行时间
  discovery_method: DiscoveryMethod;  // 发现方式
  last_seen: string;             // ISO 8601 时间戳
  health: HealthStatus;          // online/offline/degraded/unknown
  chip: Chip;                    // esp32/esp32s2/esp32s3/esp32c3/esp32c6
  mesh_role: MeshRole;           // coordinator/node/aggregator
  capabilities: NodeCapabilities | null;  // wasm/ota/csi 能力
  friendly_name: string | null;
  notes: string | null;
}
```

### 3.3 Tauri 命令协议

#### discover_nodes 命令
- **命令名**: `discover_nodes`
- **参数**: `{ timeoutMs: number }`
- **返回**: `Node[]`
- **Rust 实现**: `src/commands/discovery.rs:34`

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
useNodes.ts:39
    ↓ invoke("discover_nodes")
Tauri IPC Layer
    ↓
discovery.rs:34 discover_nodes()
    ↓ tokio::join!
discovery.rs:73 discover_via_mdns() + discovery.rs:164 discover_via_udp()
    ↓
NodeRegistry (去重合并)
    ↓
AppState.discovery (更新全局状态)
```

### 4.2 相关文件

| 文件路径 | 职责 |
|---------|------|
| `ui/src/hooks/useNodes.ts` | 当前文件，React Hook 封装 |
| `ui/src/types.ts` | Node 类型定义 |
| `ui/src/pages/Nodes.tsx` | 主要使用方，节点列表页面 |
| `ui/src/pages/Dashboard.tsx:39` | Dashboard 中使用 discover_nodes |
| `ui/src/pages/MeshView.tsx:169` | Mesh 视图中使用 |
| `ui/src/pages/OtaUpdate.tsx:62` | OTA 更新页面使用 |
| `ui/src/pages/NetworkDiscovery.tsx:68` | 网络发现页面使用 |
| `ui/src/pages/EdgeModules.tsx:620` | 边缘模块页面使用 |
| `src/commands/discovery.rs` | 后端发现命令实现 |
| `src/domain/node.rs` | Node 领域模型 |
| `src/state.rs` | AppState 全局状态 |

### 4.3 发现策略 (后端实现)

后端 `discovery.rs` 采用**双通道并发发现**策略：

1. **mDNS 发现** (`_ruview._udp.local.`)
   - 使用 `mdns-sd` crate
   - 解析服务属性: chip, role, node_id, version, tdm_slot, etc.
   - 适用于已注册 mDNS 的节点

2. **UDP 广播发现** (port 5006)
   - 发送 `RUVIEW_DISCOVER` 广播
   - 接收 `RUVIEW_BEACON` 响应
   - 格式: `RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>`

3. **去重合并**
   - 使用 `NodeRegistry` 按 MAC 地址去重
   - mDNS 和 UDP 结果合并

---

## 5. 依赖与外部交互

### 5.1 前端依赖

```typescript
import { useState, useEffect, useCallback, useRef } from "react";
import { invoke } from "@tauri-apps/api/core";
import type { Node } from "../types";
```

| 依赖 | 用途 |
|------|------|
| React hooks | 状态管理和生命周期 |
| @tauri-apps/api/core | Tauri IPC 调用 |
| ../types | Node 类型定义 |

### 5.2 后端依赖

| 模块 | 用途 |
|------|------|
| mdns-sd | mDNS 服务发现 |
| tokio | 异步运行时 |
| flume | 通道通信 |
| chrono | 时间戳处理 |

### 5.3 交互时序

```
Component Mount
    ↓
useEffect: autoScan ? scan() : noop
    ↓
useEffect: setup interval (if pollInterval > 0)
    ↓
User clicks "Refresh" / Interval triggers
    ↓
scan() → invoke("discover_nodes", { timeoutMs: 5000 })
    ↓
Tauri Backend (Rust)
    ↓
Response: Node[]
    ↓
setNodes(discovered)
    ↓
Component Re-render
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 并发扫描竞争
```typescript
if (isScanning) return;  // 简单防并发，但非原子性
```
- **问题**: 快速连续点击可能导致竞态条件
- **缓解**: 依赖 React 的批处理机制，但非绝对安全

#### 风险 2: 内存泄漏隐患
```typescript
useEffect(() => {
  if (autoScan) { scan(); }  // autoScan 变化会重复触发
}, [autoScan]);  // eslint-disable-line react-hooks/exhaustive-deps
```
- **问题**: `autoScan` 从 false→true→false 会触发多次扫描
- **现状**: 通过 eslint-disable 有意忽略依赖警告

#### 风险 3: 轮询间隔与后端超时不匹配
- **前端**: 默认 10s 轮询
- **后端**: 5s 超时
- **问题**: 如果网络拥塞，可能堆积多个并发请求

#### 风险 4: 错误处理过于简单
```typescript
const message = err instanceof Error ? err.message : String(err);
setError(message);
```
- 缺乏错误分类和重试策略
- 用户无法区分网络错误、权限错误、后端错误

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| `pollInterval = 0` | 禁用自动轮询，仅支持手动扫描 |
| `timeoutMs = 0` | 后端使用默认值 3000ms |
| 后端返回空数组 | `nodes = []`, `total = 0` |
| 后端返回错误 | `error` 填充，保留上次 `nodes` |
| 组件 unmount | 自动清理 interval |

### 6.3 改进建议

#### 建议 1: 引入请求取消机制
```typescript
const abortControllerRef = useRef<AbortController | null>(null);

const scan = useCallback(async () => {
  if (isScanning) return;
  
  // 取消之前的请求
  abortControllerRef.current?.abort();
  abortControllerRef.current = new AbortController();
  
  // 使用 AbortController 传递取消信号到 Tauri
  // 需要后端支持 cancellation
}, []);
```

#### 建议 2: 指数退避重试
```typescript
const [retryCount, setRetryCount] = useState(0);

// 错误时自动重试，间隔指数增长
useEffect(() => {
  if (error && retryCount < MAX_RETRIES) {
    const delay = Math.min(1000 * Math.pow(2, retryCount), 30000);
    const timer = setTimeout(scan, delay);
    return () => clearTimeout(timer);
  }
}, [error, retryCount]);
```

#### 建议 3: 使用 SWR/React Query
```typescript
// 替换为 SWR
import useSWR from 'swr';

export function useNodes(options: UseNodesOptions = {}) {
  const { pollInterval = 10000, autoScan = false } = options;
  
  const { data, error, isValidating, mutate } = useSWR(
    'discover_nodes',
    () => invoke<Node[]>("discover_nodes", { timeoutMs: 5000 }),
    {
      refreshInterval: pollInterval,
      revalidateOnFocus: false,
      dedupingInterval: 2000,
    }
  );
  
  return {
    nodes: data ?? [],
    isScanning: isValidating,
    error: error?.message ?? null,
    scan: mutate,
    // ...
  };
}
```

#### 建议 4: 后端推送替代轮询
- 使用 WebSocket 或 Tauri Event 机制
- 节点状态变化时主动推送，减少无效轮询

#### 建议 5: 虚拟滚动优化
- 当节点数量 > 100 时，使用虚拟滚动
- 当前 `Nodes.tsx` 直接渲染整个列表

### 6.4 测试建议

```typescript
// 需要补充的测试场景
describe('useNodes', () => {
  it('should prevent concurrent scans', async () => {
    // 测试并发控制
  });
  
  it('should cleanup interval on unmount', () => {
    // 测试清理逻辑
  });
  
  it('should handle backend error gracefully', async () => {
    // 测试错误处理
  });
  
  it('should calculate counts correctly', () => {
    // 测试派生状态
  });
});
```

---

## 7. 总结

`useNodes` 是一个功能完整但相对基础的节点发现 Hook。它通过 Tauri IPC 与 Rust 后端通信，采用双通道发现策略（mDNS + UDP），为 UI 提供实时的 ESP32 节点数据。

**优点**:
- 接口简洁，易于使用
- 支持自动轮询和手动刷新
- 提供派生统计信息

**改进空间**:
- 缺乏请求取消和去重机制
- 错误处理可更精细化
- 可考虑使用 SWR/React Query 替换原生实现
