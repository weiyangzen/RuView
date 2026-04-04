# NodeCard.tsx 组件研究文档

## 场景与职责

`NodeCard.tsx` 是 RuView Desktop 应用中的核心 UI 组件，用于在仪表板（Dashboard）页面中展示单个 ESP32 设备节点的详细信息卡片。该组件采用卡片式布局设计，提供节点的关键状态信息、硬件信息和网络信息的可视化展示。

**主要使用场景：**
- Dashboard 页面的节点网格展示（`Dashboard.tsx` 中通过 `NodeDashCard` 内联实现类似功能）
- 节点列表的详细视图展示
- 设备状态监控和快速概览

**核心职责：**
- 展示节点的身份标识（友好名称/主机名/节点ID）
- 显示节点的健康状态（通过 StatusBadge 组件）
- 呈现硬件信息（MAC地址、固件版本、芯片型号）
- 展示网络配置信息（TDM时隙、边缘层级、Mesh角色）
- 显示运行时间（Uptime）和最后在线时间
- 提供交互式悬停效果和点击回调

## 功能点目的

### 1. 节点身份信息展示
- **目的**：帮助用户快速识别设备
- **优先级**：friendly_name > hostname > node_id
- **实现**：`node.friendly_name || node.hostname || \`Node ${node.node_id}\``

### 2. 健康状态可视化
- **目的**：直观显示设备在线/离线/降级状态
- **实现**：集成 `StatusBadge` 组件，根据 `node.health` 渲染对应状态
- **视觉反馈**：离线节点降低透明度（opacity: 0.6）

### 3. 硬件信息网络展示
- **目的**：提供设备的技术细节，便于故障排查和管理
- **包含字段**：
  - MAC地址（网络标识）
  - 固件版本（软件版本追踪）
  - 芯片型号（ESP32/ESP32-S2/S3/C3/C6）
  - Mesh角色（coordinator/node/aggregator）
  - TDM时隙配置（时分多路复用）
  - 边缘层级（Edge Tier）

### 4. 时间信息格式化
- **Uptime格式化**：将秒数转换为人类可读的 d/h/m/s 格式
- **LastSeen格式化**：将ISO时间转换为相对时间（just now/Xm ago/Xh ago）

### 5. 交互体验
- **悬停效果**：边框高亮、背景色变化
- **点击交互**：支持传入 `onClick` 回调处理节点选择
- **视觉层次**：通过CSS变量实现一致的主题风格

## 具体技术实现

### 关键数据结构

```typescript
// 来自 types.ts 的 Node 接口
interface Node {
  ip: string;                          // 设备IP地址
  mac: MacAddress | null;              // MAC地址 "AA:BB:CC:DD:EE:FF"
  hostname: string | null;             // 主机名
  node_id: number;                     // 节点唯一标识
  firmware_version: string | null;     // 固件版本
  tdm_slot: number | null;             // TDM时隙号
  tdm_total: number | null;            // TDM总时隙数
  edge_tier: number | null;            // 边缘计算层级
  uptime_secs: number | null;          // 运行时间（秒）
  discovery_method: DiscoveryMethod;   // 发现方式
  last_seen: string;                   // ISO 8601 时间戳
  health: HealthStatus;                // 健康状态
  chip: Chip;                          // 芯片型号
  mesh_role: MeshRole;                 // Mesh网络角色
  capabilities: NodeCapabilities | null;
  friendly_name: string | null;        // 用户自定义名称
  notes: string | null;                // 备注
}

type HealthStatus = "online" | "offline" | "degraded" | "unknown";
type Chip = "esp32" | "esp32s2" | "esp32s3" | "esp32c3" | "esp32c6";
type MeshRole = "coordinator" | "node" | "aggregator";
```

### 组件 Props 接口

```typescript
interface NodeCardProps {
  node: Node;                          // 节点数据对象
  onClick?: (node: Node) => void;      // 可选的点击回调
}
```

### 关键工具函数

#### formatUptime - 运行时间格式化
```typescript
function formatUptime(secs: number | null): string {
  if (secs == null) return "--";
  if (secs < 60) return `${secs}s`;                                    // < 1分钟
  if (secs < 3600) return `${Math.floor(secs / 60)}m`;                 // < 1小时
  if (secs < 86400) return `${Math.floor(secs / 3600)}h ${Math.floor((secs % 3600) / 60)}m`;  // < 1天
  return `${Math.floor(secs / 86400)}d ${Math.floor((secs % 86400) / 3600)}h`;  // >= 1天
}
```

#### formatLastSeen - 最后在线时间格式化
```typescript
function formatLastSeen(iso: string): string {
  try {
    const d = new Date(iso);
    const diffMs = Date.now() - d.getTime();
    if (diffMs < 60_000) return "just now";           // < 1分钟
    if (diffMs < 3_600_000) return `${Math.floor(diffMs / 60_000)}m ago`;   // < 1小时
    if (diffMs < 86_400_000) return `${Math.floor(diffMs / 3_600_000)}h ago`;  // < 1天
    return d.toLocaleDateString();                    // >= 1天
  } catch {
    return "--";
  }
}
```

### 样式系统

组件使用 CSS-in-JS（inline styles）配合 CSS 变量实现主题一致性：

```typescript
// 核心CSS变量（来自 design-system.css）
--bg-elevated:    #1c2333;      // 卡片背景
--bg-hover:       #242d3d;      // 悬停背景
--border:         #30363d;      // 边框颜色
--accent:         #7c3aed;      // 主题强调色
--text-primary:   #e6edf3;      // 主要文字
--text-secondary: #8b949e;      // 次要文字
--text-muted:     #484f58;      // 弱化文字
--font-sans: 'Inter', -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
```

### 布局结构

```
┌─────────────────────────────────────┐
│ [友好名称/主机名]          [状态徽章] │  ← Header
│ IP地址                               │
├─────────────────────────────────────┤
│ MAC        │ Firmware               │  ← Details Grid
│ Chip       │ Role                   │  (2列布局)
│ TDM        │ Edge Tier              │
│ Uptime     │ Seen                   │
└─────────────────────────────────────┘
```

### DetailRow 子组件

用于统一渲染标签-值对的辅助组件：

```typescript
function DetailRow({
  label,      // 标签文本（大写、小字号、弱化色）
  value,      // 值文本
  mono = false,  // 是否使用等宽字体（技术数据）
}: {
  label: string;
  value: string;
  mono?: boolean;
})
```

## 关键代码路径与文件引用

### 组件定义文件
- **当前文件**：`rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/components/NodeCard.tsx`

### 依赖文件
| 路径 | 用途 |
|------|------|
| `../types` | 导入 Node、HealthStatus 等类型定义 |
| `./StatusBadge` | 健康状态可视化组件 |
| `../design-system.css` | CSS 变量主题定义 |

### 调用方文件
| 路径 | 使用方式 |
|------|----------|
| `../pages/Dashboard.tsx` | 内联实现类似功能的 `NodeDashCard`（非直接引用） |
| `../pages/Nodes.tsx` | 使用 `StatusBadge` 但采用表格布局而非卡片 |

### 类型定义文件
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/types.ts`（第30-48行 Node 接口）

## 依赖与外部交互

### 内部依赖

1. **StatusBadge 组件**
   - 路径：`./StatusBadge.tsx`
   - 用途：渲染节点的健康状态徽章
   - 传入参数：`status={node.health}`

2. **类型系统**
   - 路径：`../types.ts`
   - 导入：`Node` 类型

3. **设计系统**
   - 路径：`../design-system.css`
   - 依赖CSS变量：
     - `--bg-elevated`, `--bg-hover`（背景）
     - `--border`, `--accent`（边框）
     - `--text-primary`, `--text-secondary`, `--text-muted`（文字）
     - `--font-sans`, `--font-mono`（字体）
     - `--space-*`（间距）

### 外部交互

该组件为纯展示组件，无直接外部API调用。数据流通过 Props 传入：

```
父组件 (Dashboard/Nodes)
    ↓ 通过 Props 传递
NodeCard
    ↓ 渲染
UI 展示
```

### Tauri 后端关联

Node 数据来源于 Tauri 后端命令：
- `discover_nodes`：发现网络中的 ESP32 设备
- 数据通过 `invoke` 调用获取，经 `useNodes` Hook 处理后传入组件

## 风险、边界与改进建议

### 已知风险

1. **时间格式化边界问题**
   - `formatLastSeen` 使用 `Date.now()` 与节点报告的 `last_seen` 比较
   - **风险**：如果客户端与服务器时间不同步，显示结果可能不准确
   - **建议**：考虑使用服务器时间或添加时间同步提示

2. **null 值处理**
   - 多个字段可能为 null（mac, hostname, firmware_version 等）
   - 当前使用 `"--"` 作为占位符，但缺乏数据缺失的视觉提示
   - **建议**：对关键缺失数据（如 MAC 地址）添加警告样式

3. **长文本截断**
   - DetailRow 使用 `textOverflow: "ellipsis"` 截断长文本
   - **风险**：固件版本等长字符串可能被截断，用户无法查看完整信息
   - **建议**：添加 tooltip 或展开功能显示完整内容

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| node.friendly_name 为空字符串 | 显示 hostname 或 node_id | ✅ 合理 |
| node.ip 为空 | 显示空字符串 | ⚠️ 应添加校验 |
| node.uptime_secs = 0 | 显示 "0s" | ✅ 合理 |
| node.last_seen 为无效日期 | 捕获异常显示 "--" | ✅ 健壮 |
| 同时传入 onClick 和悬停 | 两者都生效 | ✅ 合理 |

### 改进建议

1. **性能优化**
   ```typescript
   // 建议：使用 React.memo 避免不必要的重渲染
   export const NodeCard = React.memo(function NodeCard({ node, onClick }: NodeCardProps) {
     // ...
   });
   ```

2. **可访问性增强**
   - 添加 `role="button"` 和 `tabIndex` 当 onClick 存在时
   - 添加键盘事件处理（Enter/Space 触发点击）
   - 为状态徽章添加 `aria-label`

3. **交互增强**
   - 添加右键菜单支持（查看详情、复制IP等）
   - 支持拖拽排序（如果用于列表场景）

4. **代码复用**
   - `Dashboard.tsx` 中的 `NodeDashCard` 与 `NodeCard` 功能高度重叠
   - **建议**：统一使用 `NodeCard` 组件，通过 Props 控制显示字段

5. **主题适配**
   - 当前使用固定 CSS 变量
   - **建议**：支持亮色/暗色主题切换（通过 CSS 变量或 ThemeProvider）

6. **数据验证**
   - 添加 PropTypes 或运行时类型检查（如 zod）
   - 对关键字段（ip, node_id）进行非空校验

### 测试建议

```typescript
// 建议的测试用例
describe('NodeCard', () => {
  it('renders with minimal node data');
  it('displays friendly name when available');
  it('falls back to hostname then node_id');
  it('formats uptime correctly for various durations');
  it('formats last seen as relative time');
  it('calls onClick when clicked');
  it('applies reduced opacity for offline nodes');
  it('handles null values gracefully');
});
```
