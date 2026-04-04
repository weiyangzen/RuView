# Nodes.tsx 研究文档

## 场景与职责

`Nodes.tsx` 是 RuView Desktop 应用的节点列表页面组件，提供已注册 ESP32 CSI 节点的表格视图和详细信息展示。与 NetworkDiscovery 页面不同，Nodes 页面专注于已管理节点的状态监控和详细信息查看，使用 `useNodes` Hook 进行数据获取和轮询。

### 核心职责
1. **节点列表展示**: 以表格形式展示所有注册节点
2. **状态监控**: 显示节点健康状态、固件版本、芯片类型等
3. **自动轮询**: 使用 `useNodes` Hook 定期刷新节点状态
4. **展开详情**: 点击行展开显示节点的完整详细信息
5. **手动刷新**: 提供手动触发扫描的按钮

---

## 功能点目的

### 1. 表格视图
- **紧凑展示**: 一行显示节点关键信息
- **状态徽章**: 使用 StatusBadge 组件显示健康状态
- **等宽字体**: MAC、IP、固件版本使用等宽字体显示

### 2. 展开详情
- **点击展开**: 点击行展开详细信息面板
- **网格布局**: 使用 CSS Grid 展示额外字段
- **智能格式化**: 运行时间、TDM 时隙等字段格式化显示

### 3. 自动轮询
- **默认间隔**: 10 秒自动刷新
- **可配置**: 通过 `useNodes` 选项自定义
- **状态同步**: 与 NetworkDiscovery 共享后端数据

---

## 具体技术实现

### 关键数据结构

```typescript
// Node 类型（来自 types.ts）
interface Node {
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
  last_seen: string;  // ISO 8601 datetime
  health: HealthStatus;
  chip: Chip;
  mesh_role: MeshRole;
  capabilities: NodeCapabilities | null;
  friendly_name: string | null;
  notes: string | null;
}

// useNodes 返回类型
interface UseNodesReturn {
  nodes: Node[];
  isScanning: boolean;
  error: string | null;
  scan: () => Promise<void>;
  total: number;
  onlineCount: number;
  offlineCount: number;
}
```

### 关键流程

#### 1. useNodes Hook 使用
```typescript
const { nodes, isScanning, scan, error } = useNodes({
  pollInterval: 10_000,  // 10 秒轮询
  autoScan: true,        // 挂载时自动扫描
});
```

**Hook 实现** (`hooks/useNodes.ts`):
```typescript
export function useNodes(options: UseNodesOptions = {}): UseNodesReturn {
  const { pollInterval = 10_000, autoScan = false } = options;

  const [nodes, setNodes] = useState<Node[]>([]);
  const [isScanning, setIsScanning] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const intervalRef = useRef<ReturnType<typeof setInterval> | null>(null);

  const scan = useCallback(async () => {
    if (isScanning) return;
    setIsScanning(true);
    try {
      const discovered = await invoke<Node[]>("discover_nodes", {
        timeoutMs: 5000,
      });
      setNodes(discovered);
    } catch (err) {
      setError(err instanceof Error ? err.message : String(err));
    } finally {
      setIsScanning(false);
    }
  }, [isScanning]);

  // 自动扫描
  useEffect(() => {
    if (autoScan) scan();
  }, [autoScan]);

  // 轮询
  useEffect(() => {
    if (pollInterval <= 0) return;
    intervalRef.current = setInterval(() => scan(), pollInterval);
    return () => {
      if (intervalRef.current) clearInterval(intervalRef.current);
    };
  }, [pollInterval]);

  // 统计计算
  const onlineCount = nodes.filter((n) => n.health === "online").length;
  const offlineCount = nodes.filter((n) => n.health === "offline").length;

  return { nodes, isScanning, error, scan, total: nodes.length, onlineCount, offlineCount };
}
```

#### 2. 表格渲染
```typescript
<table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
  <thead>
    <tr style={{ borderBottom: "1px solid var(--border)", textAlign: "left" }}>
      <Th>Status</Th>
      <Th>MAC</Th>
      <Th>IP</Th>
      <Th>Firmware</Th>
      <Th>Chip</Th>
      <Th>Last Seen</Th>
    </tr>
  </thead>
  <tbody>
    {nodes.map((node) => {
      const key = node.mac ?? node.ip;
      return (
        <NodeRow
          key={key}
          node={node}
          isExpanded={expandedMac === key}
          onToggle={() => toggleExpand(node)}
        />
      );
    })}
  </tbody>
</table>
```

#### 3. 行展开逻辑
```typescript
const [expandedMac, setExpandedMac] = useState<string | null>(null);

const toggleExpand = (node: Node) => {
  const key = node.mac ?? node.ip;  // 使用 MAC 或 IP 作为唯一键
  setExpandedMac((prev) => (prev === key ? null : key));
};

function NodeRow({ node, isExpanded, onToggle }) {
  return (
    <>
      <tr onClick={onToggle} style={{ cursor: "pointer" }}>
        <Td><StatusBadge status={node.health} /></Td>
        <Td mono>{node.mac ?? "--"}</Td>
        <Td mono>{node.ip}</Td>
        <Td mono>{node.firmware_version ?? "--"}</Td>
        <Td>{node.chip?.toUpperCase() ?? "--"}</Td>
        <Td>{formatLastSeen(node.last_seen)}</Td>
      </tr>
      {isExpanded && (
        <tr>
          <td colSpan={6}>
            <ExpandedDetails node={node} />
          </td>
        </tr>
      )}
    </>
  );
}
```

#### 4. 时间格式化
```typescript
function formatLastSeen(iso: string): string {
  try {
    const d = new Date(iso);
    const diff = Date.now() - d.getTime();
    if (diff < 60_000) return "just now";
    if (diff < 3_600_000) return `${Math.floor(diff / 60_000)}m ago`;
    if (diff < 86_400_000) return `${Math.floor(diff / 3_600_000)}h ago`;
    return d.toLocaleDateString();
  } catch {
    return "--";
  }
}
```

#### 5. 展开详情面板
```typescript
function ExpandedDetails({ node }: { node: Node }) {
  return (
    <div
      style={{
        background: "var(--bg-elevated)",
        borderRadius: 6,
        padding: "var(--space-4)",
        display: "grid",
        gridTemplateColumns: "repeat(auto-fill, minmax(160px, 1fr))",
        gap: "var(--space-3) var(--space-5)",
        fontSize: 12,
      }}
    >
      <DetailField label="Hostname" value={node.hostname ?? "--"} />
      <DetailField label="Node ID" value={String(node.node_id)} mono />
      <DetailField label="Mesh Role" value={node.mesh_role} />
      <DetailField
        label="TDM Slot"
        value={
          node.tdm_slot != null && node.tdm_total != null
            ? `${node.tdm_slot} / ${node.tdm_total}`
            : "--"
        }
        mono
      />
      <DetailField
        label="Edge Tier"
        value={node.edge_tier != null ? String(node.edge_tier) : "--"}
        mono
      />
      <DetailField
        label="Uptime"
        value={
          node.uptime_secs != null
            ? `${Math.floor(node.uptime_secs / 3600)}h ${Math.floor((node.uptime_secs % 3600) / 60)}m`
            : "--"
        }
        mono
      />
      <DetailField label="Discovery" value={node.discovery_method} />
      <DetailField
        label="Capabilities"
        value={
          node.capabilities
            ? Object.entries(node.capabilities)
                .filter(([, v]) => v)
                .map(([k]) => k)
                .join(", ") || "none"
            : "--"
        }
      />
      {node.friendly_name && <DetailField label="Name" value={node.friendly_name} />}
      {node.notes && <DetailField label="Notes" value={node.notes} />}
    </div>
  );
}
```

---

## 关键代码路径与文件引用

### 前端文件
- **当前文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/Nodes.tsx`
- **数据 Hook**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/hooks/useNodes.ts`
- **类型定义**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/types.ts`
- **状态徽章**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/components/StatusBadge.tsx`

### 后端文件
- **发现命令**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/discovery.rs`
- **节点领域模型**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/node.rs`

### Tauri 命令注册
在 `lib.rs` 中注册：
```rust
.invoke_handler(tauri::generate_handler![
    discovery::discover_nodes,
    // ...
])
```

---

## 依赖与外部交互

### NPM 依赖
| 包名 | 用途 |
|------|------|
| `@tauri-apps/api/core` | `invoke` API（通过 useNodes） |
| `react` | UI 组件框架 |

### Tauri 命令
| 命令名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `discover_nodes` | timeoutMs | `Node[]` | 获取节点列表 |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `useNodes` Hook | 数据获取和轮询逻辑 |
| `StatusBadge` | 健康状态可视化 |

---

## 风险、边界与改进建议

### 已知风险

1. **轮询开销**
   - 固定 10 秒轮询可能在高延迟网络下造成堆积
   - 没有请求去重，快速点击刷新可能触发并发请求

2. **表格性能**
   - 大量节点时表格渲染可能变慢
   - 没有虚拟滚动，所有节点同时渲染

3. **状态一致性**
   - 展开状态使用 MAC/IP 作为键，如果节点信息更新可能导致错位
   - 没有检测节点列表变化自动折叠展开项

4. **时间显示**
   - `formatLastSeen` 使用本地时区，可能与后端时区不一致
   - 没有处理未来时间（时钟不同步情况）

### 边界情况

1. **无节点**: 显示空状态提示 "No nodes found"
2. **无 MAC 地址**: 使用 IP 作为唯一键
3. **长文本**: MAC、固件版本可能很长，使用 `whiteSpace: "nowrap"` 和溢出隐藏
4. **快速切换**: 展开/折叠快速切换时动画可能不流畅

### 改进建议

1. **性能优化**
   - 添加虚拟滚动（如 `react-window`）处理大量节点
   - 使用 `React.memo` 优化行组件重渲染
   - 轮询间隔根据网络状况动态调整

2. **功能增强**
   - 添加列排序（点击表头排序）
   - 添加列过滤（按芯片类型、健康状态过滤）
   - 添加列显示/隐藏配置
   - 导出表格数据为 CSV/JSON

3. **交互改进**
   - 右键菜单（查看详情、重启、删除等操作）
   - 多选批量操作
   - 行内编辑（友好名称、备注）
   - 键盘导航支持（上下箭头、Enter 展开）

4. **实时更新**
   - WebSocket 推送替代轮询
   - 节点状态变化时视觉提示（闪烁、颜色过渡）
   - 新节点加入时自动滚动到对应行

5. **详情面板**
   - 添加更多字段（信号强度、数据速率、温度等）
   - 显示节点历史状态图表
   - 集成日志查看器

6. **代码重构**
   - 将表格列配置抽离为配置对象
   - 将展开详情抽离为独立组件
   - 添加单元测试（格式化函数、组件渲染）

7. **可访问性**
   - 添加 ARIA 标签
   - 支持屏幕阅读器
   - 高对比度模式支持
