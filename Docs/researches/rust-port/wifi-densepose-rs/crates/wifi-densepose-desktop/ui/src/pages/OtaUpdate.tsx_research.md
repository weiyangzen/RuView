# OtaUpdate.tsx 深度研究文档

> 文件路径：`rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/OtaUpdate.tsx`  
> 研究日期：2026-04-05  
> 总大小：21,569 bytes

---

## 一、场景与职责

`OtaUpdate.tsx` 是 RuView Desktop 应用中负责 **OTA（Over-The-Air）固件更新** 的核心页面组件。它提供两种工作模式：

1. **Single Node 模式**：向单个 ESP32 节点推送固件更新
2. **Batch OTA 模式**：批量向多个节点推送固件更新

该页面位于 Tauri 桌面应用的导航栏 "OTA" 入口（`App.tsx` 第 35 行），是 ESP32 设备管理闭环中的关键环节——在 `NetworkDiscovery` 发现节点、`FlashFirmware` 完成串口烧录后，`OtaUpdate` 负责对已部署设备的远程固件升级。

---

## 二、功能点目的

### 2.1 节点发现与选择
- 调用 `discover_nodes` Tauri command 扫描网络中的 ESP32 设备
- 单模式下通过 `<select>` 下拉选择目标节点
- 批量模式下通过复选框批量选择节点，支持全选/取消全选

### 2.2 固件文件选择
- 使用 `@tauri-apps/plugin-dialog` 的 `open()` API 打开系统文件选择器
- 过滤 `.bin` 二进制固件文件
- 显示选中的固件路径

### 2.3 安全配置
- 支持输入可选的 **Pre-Shared Key (PSK)** 用于 OTA 认证
- 批量模式下可选择 **更新策略**：`sequential`（顺序）、`tdm_safe`（TDM安全）、`parallel`（并行）

### 2.4 OTA 执行与状态追踪
- 单模式：调用 `ota_update` command，返回 `OtaResult` 显示成功/失败详情
- 批量模式：调用 `batch_ota_update` command，实时追踪每个节点的状态（queued → uploading → done/failed）

### 2.5 结果展示
- 单模式：显示更新成功/失败的横幅，包含版本变更和耗时
- 批量模式：表格展示每个节点的状态、版本变更、耗时，底部汇总成功/失败数量

---

## 三、具体技术实现

### 3.1 类型定义（文件内）

```typescript
type Mode = "single" | "batch";

interface DiscoveredNode {
  ip: string;
  mac: string | null;
  hostname: string | null;
  node_id: number;
  firmware_version: string | null;
  health: string;
  last_seen: string;
}

const STRATEGY_LABELS: Record<OtaStrategy, string> = {
  sequential: "Sequential",
  tdm_safe: "TDM-Safe",
  parallel: "Parallel",
};

const STATE_CONFIG: Record<BatchNodeState, { label: string; color: string }> = {
  queued:     { label: "Queued",     color: "var(--text-muted)" },
  uploading:  { label: "Uploading",  color: "var(--status-info)" },
  rebooting:  { label: "Rebooting",  color: "var(--status-warning)" },
  verifying:  { label: "Verifying",  color: "var(--status-info)" },
  done:       { label: "Done",       color: "var(--status-online)" },
  failed:     { label: "Failed",     color: "var(--status-error)" },
  skipped:    { label: "Skipped",    color: "var(--text-muted)" },
};
```

### 3.2 状态管理

| 状态变量 | 类型 | 用途 |
|---------|------|------|
| `mode` | `Mode` | 当前工作模式（single/batch） |
| `nodes` | `DiscoveredNode[]` | 发现的节点列表 |
| `isDiscovering` | `boolean` | 是否正在扫描节点 |
| `firmwarePath` | `string` | 选中的固件文件路径 |
| `psk` | `string` | OTA 预共享密钥 |
| `selectedNodeIp` | `string` | 单模式下选中的节点 IP |
| `selectedBatchIps` | `Set<string>` | 批量模式下选中的节点 IP 集合 |
| `strategy` | `OtaStrategy` | 批量更新策略 |
| `batchNodeStates` | `Map<string, BatchNodeState>` | 每个节点的实时状态 |
| `batchResults` | `OtaResult[]` | 批量更新结果 |

### 3.3 核心流程

#### 3.3.1 节点发现流程
```typescript
const discoverNodes = useCallback(async () => {
  setIsDiscovering(true);
  setError(null);
  try {
    const result = await invoke<DiscoveredNode[]>("discover_nodes", { timeoutMs: 5000 });
    setNodes(result);
    if (result.length === 0) {
      setError("No nodes discovered. Ensure ESP32 nodes are online and reachable.");
    }
  } catch (err) {
    setError(err instanceof Error ? err.message : String(err));
  } finally {
    setIsDiscovering(false);
  }
}, []);
```

#### 3.3.2 单节点 OTA 流程
```typescript
const startSingleOta = async () => {
  if (!selectedNodeIp || !firmwarePath) return;
  setIsSingleUpdating(true);
  try {
    const result = await invoke<OtaResult>("ota_update", {
      nodeIp: selectedNodeIp,
      firmwarePath,
      psk: psk || null,
    });
    setSingleResult(result);
  } catch (err) {
    setSingleResult({ /* 构造错误结果 */ });
  } finally {
    setIsSingleUpdating(false);
  }
};
```

#### 3.3.3 批量 OTA 流程
```typescript
const startBatchOta = async () => {
  const ips = Array.from(selectedBatchIps);
  if (ips.length === 0 || !firmwarePath) return;
  setIsBatchUpdating(true);
  
  // 初始化所有节点为 queued → uploading
  const initialStates = new Map<string, BatchNodeState>();
  ips.forEach((ip) => initialStates.set(ip, "queued"));
  ips.forEach((ip) => initialStates.set(ip, "uploading"));
  setBatchNodeStates(new Map(initialStates));

  try {
    const results = await invoke<OtaResult[]>("batch_ota_update", {
      nodeIps: ips,
      firmwarePath,
      psk: psk || null,
    });
    setBatchResults(results);
    
    // 根据结果更新最终状态
    const finalStates = new Map<string, BatchNodeState>();
    results.forEach((r) => {
      finalStates.set(r.node_ip, r.success ? "done" : "failed");
    });
    setBatchNodeStates(finalStates);
  } catch (err) {
    // 全部标记为失败
    const failStates = new Map<string, BatchNodeState>();
    ips.forEach((ip) => failStates.set(ip, "failed"));
    setBatchNodeStates(failStates);
  } finally {
    setIsBatchUpdating(false);
  }
};
```

### 3.4 批量节点选择交互

```typescript
const toggleBatchNode = (ip: string) => {
  setSelectedBatchIps((prev) => {
    const next = new Set(prev);
    if (next.has(ip)) next.delete(ip);
    else next.add(ip);
    return next;
  });
};

const toggleAll = () => {
  if (selectedBatchIps.size === nodes.length) {
    setSelectedBatchIps(new Set());
  } else {
    setSelectedBatchIps(new Set(nodes.map((n) => n.ip)));
  }
};
```

### 3.5 子组件

| 组件 | 用途 |
|------|------|
| `TabButton` | 单节点/批量模式切换标签按钮 |
| `StatusDot` | 根据 health 状态显示彩色圆点指示器 |
| `NodeStateBadge` | 批量模式下显示节点状态徽章（带动画脉冲效果） |

### 3.6 样式系统

使用 CSS 变量（`var(--space-*)`, `var(--status-*)`, `var(--accent)` 等）与内联样式结合，包含：
- `bannerStyle`：彩色状态横幅
- `cardStyle`：卡片容器
- `primaryBtn`/`secondaryBtn`/`disabledBtn`：按钮变体
- `tableHeaderRow`/`tableRow`/`tableCell`：表格样式

---

## 四、关键代码路径与文件引用

### 4.1 前端调用链

```
OtaUpdate.tsx
├── invoke("discover_nodes", { timeoutMs: 5000 })
│   └── src/commands/discovery.rs :: discover_nodes()
├── invoke("ota_update", { nodeIp, firmwarePath, psk })
│   └── src/commands/ota.rs :: ota_update()
└── invoke("batch_ota_update", { nodeIps, firmwarePath, psk })
    └── src/commands/ota.rs :: batch_ota_update()
```

### 4.2 类型定义来源

| 类型 | 来源文件 | 说明 |
|------|---------|------|
| `Node`, `OtaStrategy`, `BatchNodeState`, `OtaResult` | `ui/src/types.ts` | 共享类型定义 |
| `DiscoveredNode` | 本文件内定义 | 简化版节点类型（与 `Node` 部分字段重叠） |

### 4.3 相关页面调用方

- `App.tsx`（第 98 行）：导航路由 `case "ota": return <OtaUpdate />`
- `Dashboard.tsx`（第 149 行）：快捷操作 "Push OTA Update" 导航到 OTA 页面

### 4.4 被调用方（Rust 后端）

**`src/commands/ota.rs`**：
- `ota_update()`：单节点 OTA，使用 HTTP multipart POST 到 `http://{node_ip}:8032/ota/upload`
- `batch_ota_update()`：批量 OTA，支持 sequential/parallel 策略，使用 tokio Semaphore 控制并发
- 包含 HMAC-SHA256 签名验证、SHA-256 固件校验、重启等待逻辑

**`src/commands/discovery.rs`**：
- `discover_nodes()`：mDNS + UDP 广播双通道发现，返回 `DiscoveredNode` 列表

---

## 五、依赖与外部交互

### 5.1 前端依赖

| 依赖 | 用途 |
|------|------|
| `@tauri-apps/api/core` | `invoke()` 调用 Rust 后端命令 |
| `@tauri-apps/plugin-dialog` | `open()` 系统文件选择器 |
| `react` | `useState`, `useCallback` 等 Hooks |

### 5.2 Rust 后端依赖

| 依赖 | 用途 |
|------|------|
| `reqwest` | HTTP 客户端，用于向 ESP32 发送 OTA 请求 |
| `hmac` + `sha2` | HMAC-SHA256 签名计算 |
| `tokio` | 异步运行时、Semaphore 并发控制 |
| `mdns_sd` | mDNS 服务发现 |

### 5.3 网络协议

| 协议 | 端口/路径 | 说明 |
|------|----------|------|
| HTTP POST | `:8032/ota/upload` | 固件上传端点 |
| HTTP GET | `:8032/ota/status` | 检查 OTA 状态和重启确认 |
| mDNS | `_ruview._udp.local.` | 节点发现 |
| UDP | `:5006` | 发现广播信标 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

1. **策略选择 UI 与后端策略不匹配**：
   - 前端 `strategy` 状态被用户选择（sequential/tdm_safe/parallel），但在调用 `batch_ota_update` 时**并未传递 `strategy` 参数**
   - 查看 `ota.rs` 第 180 行，`batch_ota_update` 接受 `strategy: Option<String>` 参数，但 `OtaUpdate.tsx` 第 133 行的调用未包含该参数
   - **影响**：用户选择的 `tdm_safe` 和 `parallel` 策略实际上不会生效，后端始终使用默认的 `sequential`

2. **批量状态追踪粒度不足**：
   - 前端将所有节点初始标记为 `uploading`，但后端实际执行时可能有更细粒度的状态变化
   - 没有监听后端的 `ota-progress` 或 `batch-ota-progress` Tauri 事件来实时更新状态

3. **错误处理不完善**：
   - 批量模式下如果 `batch_ota_update` 整体抛出异常，所有节点被标记为 `failed`，但无法区分是网络问题还是单个节点问题
   - 单模式下错误结果构造的 `duration_ms` 固定为 0，丢失了实际耗时信息

4. **PSK 安全性**：
   - PSK 以明文形式存储在组件状态中，没有加密或掩码处理（虽然 UI 使用 `<input type="password">`）
   - PSK 通过 Tauri command 参数传递到 Rust 后端，在进程间通信中也是明文

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 无节点发现 | 显示错误提示 "No nodes discovered..." |
| 未选择固件 | 开始按钮禁用（`canStartSingle`/`canStartBatch` 检查） |
| 批量未选节点 | 开始按钮禁用 |
| OTA 进行中 | 按钮禁用，显示加载状态 |
| 空 PSK | 传递 `null` 到后端，不启用签名验证 |

### 6.3 改进建议

1. **修复策略传递**：在 `startBatchOta` 调用中添加 `strategy` 参数：
   ```typescript
   const results = await invoke<OtaResult[]>("batch_ota_update", {
     nodeIps: ips,
     firmwarePath,
     psk: psk || null,
     strategy,  // ← 添加此行
   });
   ```

2. **实时状态同步**：监听 `ota-progress` 和 `batch-ota-progress` Tauri 事件，实现更细粒度的进度更新：
   ```typescript
   useEffect(() => {
     const unlisten = listen<OtaProgress>("ota-progress", (e) => {
       // 更新对应节点的进度状态
     });
     return () => { unlisten.then(f => f()); };
   }, []);
   ```

3. **TDM-Safe 策略完整实现**：后端 `ota.rs` 第 206-256 行只有 `parallel` 和默认 `sequential` 分支，`tdm_safe` 策略尚未实现

4. **结果持久化**：考虑将 OTA 历史记录保存到本地存储，便于审计和回溯

5. **固件版本校验**：上传前读取固件文件的版本信息，与节点当前版本对比，避免重复升级

6. **批量操作中断**：提供取消正在进行的批量 OTA 操作的功能

---

## 七、附录：相关文件清单

| 文件 | 角色 |
|------|------|
| `ui/src/pages/OtaUpdate.tsx` | **本文件**：OTA 更新页面 |
| `ui/src/types.ts` | 共享 TypeScript 类型定义 |
| `ui/src/App.tsx` | 应用主框架，导航路由 |
| `ui/src/pages/Dashboard.tsx` | 仪表板，快捷入口 |
| `src/commands/ota.rs` | Rust OTA 命令实现 |
| `src/commands/discovery.rs` | Rust 节点发现实现 |
| `src/lib.rs` | Tauri 命令注册入口 |
