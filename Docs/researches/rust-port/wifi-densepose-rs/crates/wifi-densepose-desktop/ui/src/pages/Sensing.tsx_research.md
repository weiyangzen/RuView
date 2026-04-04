# Sensing.tsx 深度研究文档

> 文件路径：`rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/Sensing.tsx`  
> 研究日期：2026-04-05  
> 总大小：23,526 bytes

---

## 一、场景与职责

`Sensing.tsx` 是 RuView Desktop 应用中负责 **WiFi CSI（Channel State Information）感知服务器监控** 的核心页面组件。它是整个 RuView 系统的数据流入口——负责启动/停止后端感知服务器、通过 WebSocket 接收实时 CSI 数据流、展示日志和检测活动。

该页面位于 Tauri 桌面应用的导航栏 "Sensing" 入口（`App.tsx` 第 37 行），与 `NetworkDiscovery`（节点发现）、`OtaUpdate`（固件更新）等页面共同构成完整的 ESP32 设备管理闭环。

### 核心职责

1. **服务器生命周期管理**：启动/停止感知服务器子进程
2. **实时数据流接收**：通过 WebSocket 接收 CSI 原始数据和推理结果
3. **日志可视化**：展示带时间戳、级别、来源的滚动日志
4. **活动检测展示**：展示人体活动识别结果（动作类型 + 置信度）

---

## 二、功能点目的

### 2.1 服务器控制面板
- 显示服务器运行状态（Running/Stopped）
- 展示服务器进程信息（PID、HTTP端口、WebSocket端口）
- 提供数据源选择（Simulate/ESP32/WiFi/Auto Detect）
- 启动/停止服务器按钮

### 2.2 WebSocket 实时数据流
- 服务器启动后自动连接 WebSocket
- 接收 JSON 格式的感知更新数据
- 自动重连机制（3秒间隔）
- 连接状态指示（Live/Connecting）

### 2.3 日志查看器（ADR-053）
- 实时滚动显示服务器日志
- 支持 Pause/Resume 暂停刷新
- 支持 Clear 清空日志
- 最大保留 200 条日志条目
- 按级别着色（INFO/WARN/ERROR）

### 2.4 活动 Feed
- 展示最新 5 条人体活动检测结果
- 显示时间戳、节点ID、活动类型、置信度
- 置信度可视化进度条

---

## 三、具体技术实现

### 3.1 WebSocket 数据协议

#### 3.1.1 接收消息结构（WsSensingUpdate）

```typescript
interface WsSensingUpdate {
  type: string;           // 消息类型
  timestamp: number;      // Unix 时间戳（秒）
  source: string;         // 数据来源标识
  tick: number;           // 数据帧序号
  nodes: WsNodeInfo[];    // 节点 CSI 数据数组
  features: WsFeatures;   // 提取的特征
  classification: WsClassification;  // 分类结果
  vital_signs?: WsVitalSigns;        // 生命体征（可选）
  posture?: string;       // 姿态（可选）
  signal_quality_score?: number;     // 信号质量分数
  quality_verdict?: string;          // 质量判决
  bssid_count?: number;   // BSSID 数量
  estimated_persons?: number;        // 估计人数
}

interface WsNodeInfo {
  node_id: number;
  rssi_dbm: number;
  position: [number, number, number];  // 3D 坐标
  amplitude: number[];    // 幅度数据
  subcarrier_count: number;
}

interface WsClassification {
  motion_level: string;   // 动作级别（如 "stationary", "walking"）
  presence: boolean;      // 是否有人存在
  confidence: number;     // 置信度 0-1
}

interface WsFeatures {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  dominant_freq_hz: number;
  change_points: number;
  spectral_power: number;
}

interface WsVitalSigns {
  breathing_rate_hz?: number;
  heart_rate_bpm?: number;
  confidence?: number;
}
```

### 3.2 日志生成逻辑

#### 3.2.1 日志级别判定规则

```typescript
// 分类结果：置信度 < 0.5 降级为 WARN
const level: LogLevel = update.classification.confidence < 0.5 ? "WARN" : "INFO";

// 生命体征：置信度 < 0.5 降级为 WARN
const level: LogLevel = (vs.confidence ?? 0) < 0.5 ? "WARN" : "INFO";

// 质量判决：非 "Permit" 时根据 verdict 判定
if (update.quality_verdict !== "Permit") {
  const level = update.quality_verdict === "Deny" ? "ERROR" : "WARN";
}
```

#### 3.2.2 日志来源映射

| 数据来源 | 说明 |
|---------|------|
| `csi_receiver` | CSI 接收器，记录每个节点的 RSSI 和子载波数 |
| `classifier` | 分类器，记录动作级别和存在检测结果 |
| `vital_signs` | 生命体征检测，记录呼吸率和心率 |
| `quality_gate` | 质量门控，记录信号质量判决 |
| `desktop` | 桌面应用本身，记录 WebSocket 连接/断开事件 |

### 3.3 WebSocket 连接管理

```typescript
useEffect(() => {
  if (!isRunning || !status?.ws_port) {
    // 服务器未运行，断开连接
    if (wsRef.current) {
      wsRef.current.close();
      wsRef.current = null;
      setWsConnected(false);
    }
    return;
  }

  const connect = () => {
    const wsUrl = `ws://127.0.0.1:${status.ws_port}/ws/sensing`;
    const ws = new WebSocket(wsUrl);

    ws.onopen = () => { setWsConnected(true); /* 记录连接日志 */ };
    
    ws.onmessage = (event) => {
      if (pausedRef.current) return;  // 暂停时不处理
      try {
        const update = JSON.parse(event.data) as WsSensingUpdate;
        // 生成日志条目
        const entries = createLogFromWsUpdate(update);
        // 更新日志（限制 200 条）
        setLogEntries((prev) => {
          const next = [...prev, ...entries];
          return next.length > MAX_LOG_ENTRIES ? next.slice(next.length - MAX_LOG_ENTRIES) : next;
        });
        // 更新活动 Feed（保留最新 5 条）
        const activity = createActivityFromWsUpdate(update);
        if (activity) {
          setActivities((prev) => [activity, ...prev].slice(0, 5));
        }
      } catch (err) {
        console.error("Failed to parse WebSocket message:", err);
      }
    };

    ws.onclose = () => {
      setWsConnected(false);
      if (isRunning) {
        // 服务器仍在运行，尝试重连
        reconnectTimeoutRef.current = window.setTimeout(connect, WS_RECONNECT_DELAY_MS);
      }
    };

    ws.onerror = () => { /* 记录错误日志 */ };
    
    wsRef.current = ws;
  };

  connect();

  return () => {
    if (reconnectTimeoutRef.current) clearTimeout(reconnectTimeoutRef.current);
    if (wsRef.current) { wsRef.current.close(); wsRef.current = null; }
  };
}, [isRunning, status?.ws_port]);
```

### 3.4 服务器控制

```typescript
const handleStart = async () => {
  setStarting(true);
  try {
    await start({ source: dataSource });  // 调用 useServer hook 的 start
  } finally {
    setStarting(false);
  }
};

const handleStop = async () => {
  setStopping(true);
  try {
    await stop();  // 调用 useServer hook 的 stop
  } finally {
    setStopping(false);
  }
};
```

### 3.5 LogViewer 子组件

```typescript
function LogViewer({ entries, onClear, paused, onTogglePause }) {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // 自动滚动到底部（仅在未暂停时）
    if (!paused && containerRef.current) {
      containerRef.current.scrollTop = containerRef.current.scrollHeight;
    }
  }, [entries, paused]);

  return (
    <div style={{ display: "flex", flexDirection: "column", overflow: "hidden" }}>
      {/* Header：标题 + Pause/Resume + Clear 按钮 */}
      {/* Log entries：固定高度 320px，等宽字体 */}
    </div>
  );
}
```

### 3.6 活动 Feed 渲染

```typescript
// 置信度颜色映射
const conf = update.confidence ?? 0;
const barColor = conf >= 0.8 ? "var(--status-online)" 
               : conf >= 0.6 ? "var(--status-warning)" 
               : "var(--status-error)";

// 进度条宽度动画
<div style={{ width: `${Math.round(conf * 100)}%`, transition: "width 0.3s ease" }} />
```

---

## 四、关键代码路径与文件引用

### 4.1 前端调用链

```
Sensing.tsx
├── useServer({ pollInterval: 5000 })
│   └── ui/src/hooks/useServer.ts
│       ├── invoke("server_status")
│       │   └── src/commands/server.rs :: server_status()
│       ├── invoke("start_server", { config })
│       │   └── src/commands/server.rs :: start_server()
│       └── invoke("stop_server")
│           └── src/commands/server.rs :: stop_server()
└── WebSocket ws://127.0.0.1:{ws_port}/ws/sensing
    └── 感知服务器（sensing-server 二进制）
```

### 4.2 类型定义来源

| 类型 | 来源文件 | 说明 |
|------|---------|------|
| `SensingUpdate`, `DataSource` | `ui/src/types.ts` | 共享类型 |
| `LogEntry`, `LogLevel` | 本文件内定义 | 日志条目模型 |
| `WsSensingUpdate`, `WsNodeInfo`, `WsFeatures`, `WsClassification`, `WsVitalSigns` | 本文件内定义 | WebSocket 消息类型 |

### 4.3 相关页面调用方

- `App.tsx`（第 100 行）：导航路由 `case "sensing": return <Sensing />`

### 4.4 依赖 hook

**`ui/src/hooks/useServer.ts`**：
- 管理服务器状态轮询（默认 5 秒间隔）
- 提供 `start()`, `stop()`, `refresh()` 方法
- 默认配置：`http_port: 8080`, `ws_port: 8765`, `udp_port: 5005`, `source: "simulate"`

### 4.5 Rust 后端命令

**`src/commands/server.rs`**：
- `start_server()`：查找并启动 `sensing-server` 二进制子进程
- `stop_server()`：SIGTERM → 等待 → SIGKILL 的优雅停止流程
- `server_status()`：返回进程状态、PID、端口、内存/CPU 使用率

---

## 五、依赖与外部交互

### 5.1 前端依赖

| 依赖 | 用途 |
|------|------|
| `@tauri-apps/api/core` | `invoke()` 调用 Rust 后端命令 |
| `react` | `useState`, `useEffect`, `useRef`, `useCallback` 等 Hooks |

### 5.2 外部进程依赖

| 组件 | 说明 |
|------|------|
| `sensing-server` | 感知服务器二进制，由 `start_server` 命令启动 |
| WebSocket 服务 | 由 sensing-server 提供，路径 `/ws/sensing` |

### 5.3 网络协议

| 协议 | 端口/路径 | 说明 |
|------|----------|------|
| Tauri IPC | N/A | 前端与 Rust 后端的命令调用 |
| WebSocket | `ws://127.0.0.1:{ws_port}/ws/sensing` | 实时感知数据流 |
| HTTP | `:http_port` | 服务器 REST API（由 sensing-server 提供） |

### 5.4 数据源选项

| 选项 | 说明 |
|------|------|
| `simulate` | 模拟数据（默认，用于演示） |
| `esp32` | 真实 ESP32 CSI 数据 |
| `wifi` | WiFi RSSI 数据 |
| `auto` | 自动检测可用数据源 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

1. **WebSocket 硬编码地址**：
   ```typescript
   const wsUrl = `ws://127.0.0.1:${status.ws_port}/ws/sensing`;
   ```
   - 只支持本地回环地址，无法连接远程服务器
   - 如果 sensing-server 绑定到其他接口（如 `0.0.0.0`），WebSocket 仍能工作，但配置不灵活

2. **日志条目 ID 全局递增**：
   ```typescript
   let nextLogId = 1;  // 模块级全局变量
   ```
   - 页面卸载后重新进入会重置计数器，可能导致 ID 重复
   - 长时间运行可能溢出（虽然实际不太可能）

3. **活动 Feed 键值可能重复**：
   ```typescript
   key={`${update.timestamp}-${i}`}
   ```
   - 如果同一 tick 产生多个活动，索引 `i` 可保证唯一性
   - 但 `timestamp` 精度为秒，高频率数据可能产生冲突

4. **无数据持久化**：
   - 日志和活动数据仅在内存中，页面刷新后丢失
   - 没有导出或保存功能

5. **暂停状态使用 ref 模式**：
   ```typescript
   const pausedRef = useRef(paused);
   pausedRef.current = paused;
   ```
   - 在 `onmessage` 回调中读取 `pausedRef.current` 避免闭包问题
   - 这是正确的做法，但增加了代码复杂度

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 服务器未运行 | WebSocket 不连接，显示 "Stopped" 状态 |
| 服务器启动中 | 按钮禁用，显示 "Starting..." |
| WebSocket 断开 | 显示 "Connecting..."，3秒后自动重连 |
| 日志达到 200 条 | 丢弃最旧的条目，保留最新的 200 条 |
| 活动达到 5 条 | 丢弃最旧的活动，保留最新的 5 条 |
| 暂停日志 | 新消息不显示，但仍在后台接收 |
| 清空日志 | 立即清空所有条目 |

### 6.3 改进建议

1. **支持远程 WebSocket 连接**：
   - 从 Settings 读取服务器地址配置，支持非本地连接
   - 允许用户手动输入 WebSocket URL

2. **日志持久化与导出**：
   - 将日志保存到本地文件或 IndexedDB
   - 提供导出为 CSV/JSON 的功能
   - 支持日志级别过滤

3. **数据可视化增强**：
   - 添加 CSI 幅度/相位的实时图表
   - 添加特征值的趋势图
   - 添加热力图展示多节点数据

4. **性能优化**：
   - 使用虚拟滚动处理大量日志条目
   - 考虑 Web Worker 处理数据解析，避免阻塞主线程
   - 批量更新 React 状态，减少重渲染

5. **错误恢复增强**：
   - 指数退避重连策略（当前固定 3 秒）
   - 最大重连次数限制，避免无限重试
   - 连接失败时显示更详细的错误信息

6. **数据源状态显示**：
   - 显示当前数据源的连接状态
   - 显示数据接收速率（packets/sec）
   - 显示节点在线状态

7. **配置持久化**：
   - 记住用户选择的数据源
   - 记住日志查看器的暂停状态

---

## 七、附录：相关文件清单

| 文件 | 角色 |
|------|------|
| `ui/src/pages/Sensing.tsx` | **本文件**：感知监控页面 |
| `ui/src/hooks/useServer.ts` | 服务器状态管理 Hook |
| `ui/src/types.ts` | 共享 TypeScript 类型定义 |
| `ui/src/App.tsx` | 应用主框架，导航路由 |
| `src/commands/server.rs` | Rust 服务器命令实现 |
| `src/state.rs` | 应用状态管理（ServerState 等） |
