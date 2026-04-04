# MeshView.tsx 研究文档

## 场景与职责

`MeshView.tsx` 是 RuView Desktop 应用的 Mesh 网络拓扑可视化页面组件，负责以力导向图的形式展示 ESP32 CSI 节点组成的 Mesh 网络结构。该组件通过 Canvas 2D API 实现自定义渲染，提供交互式的网络拓扑查看功能。

### 核心职责
1. **节点发现**: 调用后端命令扫描网络中的 ESP32 节点
2. **力导向布局**: 使用物理模拟算法（斥力+弹力）计算节点位置
3. **Canvas 渲染**: 实时绘制节点、连线和状态信息
4. **交互处理**: 支持点击选择节点，显示详细信息
5. **状态展示**: 显示节点健康状态、TDM 时隙等 Mesh 网络参数

---

## 功能点目的

### 1. 力导向图可视化
- **节点表示**: 每个 ESP32 设备显示为圆形，Coordinator 节点更大且有外圈
- **连线表示**: 节点间连接显示为半透明线条，强度随机
- **物理模拟**: 库仑斥力 + 胡克弹力使布局自然分布

### 2. 节点状态可视化
- **健康状态颜色**: 
  - online: `#3fb950` (绿色)
  - offline: `#f85149` (红色)
  - degraded: `#d29922` (黄色)
  - unknown: `#8b949e` (灰色)
- **透明度**: 离线节点显示 45% 透明度
- **选中高亮**: 选中节点有白色描边

### 3. 网络拓扑结构
- **星型+环形混合**: Coordinator 连接所有节点，节点间形成环
- **TDM 时隙显示**: 显示节点在 TDM 调度中的位置

---

## 具体技术实现

### 关键数据结构

```typescript
// 后端返回的原始节点数据
interface DiscoveredNode {
  ip: string;
  mac: string | null;
  hostname: string | null;
  node_id: number;
  firmware_version: string | null;
  health: HealthStatus;
  last_seen: string;
}

// 物理模拟使用的节点类型
interface SimNode {
  id: number;
  label: string;
  ip: string;
  mac: string | null;
  firmware: string | null;
  health: HealthStatus;
  isCoordinator: boolean;
  x: number;        // 位置
  y: number;
  vx: number;       // 速度
  vy: number;
  radius: number;   // 半径 (Coordinator: 30, Node: 20)
  tdmSlot: number;  // TDM 时隙
}

// 连线边
interface SimEdge {
  source: number;   // 源节点索引
  target: number;   // 目标节点索引
  strength: number; // 连线强度 (0.3-1.0)
}
```

### 物理模拟参数

```typescript
const CANVAS_HEIGHT = 500;        // 画布高度
const REPULSION = 8000;           // 库仑斥力常数
const SPRING_K = 0.005;           // 弹簧劲度系数
const SPRING_REST = 120;          // 弹簧自然长度
const DAMPING = 0.92;             // 阻尼系数
const VELOCITY_THRESHOLD = 0.15;  // 稳定阈值
const DT = 1;                     // 时间步长
```

### 关键流程

#### 1. 节点发现流程
```typescript
const fetchNodes = useCallback(async () => {
  setScanning(true);
  try {
    const { invoke } = await import("@tauri-apps/api/core");
    const found = await invoke<DiscoveredNode[]>("discover_nodes", {
      timeoutMs: 3000,
    });
    setNodes(found);
  } catch (err) {
    console.error("Discovery failed:", err);
    setError(String(err));
  } finally {
    setScanning(false);
  }
}, []);
```

**后端对应命令**: `discovery::discover_nodes` (discovery.rs:34)

#### 2. 图构建算法
```typescript
function buildGraph(rawNodes: DiscoveredNode[], canvasWidth: number) {
  const cx = canvasWidth / 2;
  const cy = CANVAS_HEIGHT / 2;

  // 初始化节点位置（圆形分布 + 随机偏移）
  const nodes: SimNode[] = rawNodes.map((n, i) => {
    const isCoord = n.node_id === 0 || i === 0;
    const angle = (2 * Math.PI * i) / Math.max(rawNodes.length, 1);
    const spread = Math.min(canvasWidth, CANVAS_HEIGHT) * 0.3;
    return {
      // ... 初始位置基于圆形分布
      x: cx + Math.cos(angle) * spread + (Math.random() - 0.5) * 20,
      y: cy + Math.sin(angle) * spread + (Math.random() - 0.5) * 20,
      // ...
    };
  });

  // 构建边：星型 + 环形
  const edges: SimEdge[] = [];
  const coordIdx = 0;
  for (let i = 1; i < nodes.length; i++) {
    edges.push({ source: coordIdx, target: i, strength: 0.3 + Math.random() * 0.7 });
    if (i < nodes.length - 1) {
      edges.push({ source: i, target: i + 1, strength: 0.3 + Math.random() * 0.7 });
    }
  }
  // 闭合环形
  if (nodes.length > 3) {
    edges.push({ source: nodes.length - 1, target: 1, strength: 0.3 + Math.random() * 0.7 });
  }

  return { nodes, edges };
}
```

#### 3. 物理模拟循环
```typescript
const step = () => {
  // 1. 库仑斥力（节点间相互排斥）
  for (let i = 0; i < sn.length; i++) {
    for (let j = i + 1; j < sn.length; j++) {
      let dx = sn[j].x - sn[i].x;
      let dy = sn[j].y - sn[i].y;
      let dist = Math.sqrt(dx * dx + dy * dy);
      if (dist < 1) dist = 1;
      const force = REPULSION / (dist * dist);  // F = k/r²
      const fx = (dx / dist) * force;
      const fy = (dy / dist) * force;
      sn[i].vx -= fx;
      sn[i].vy -= fy;
      sn[j].vx += fx;
      sn[j].vy += fy;
    }
  }

  // 2. 弹簧引力（沿边吸引）
  for (const e of se) {
    const a = sn[e.source];
    const b = sn[e.target];
    const dx = b.x - a.x;
    const dy = b.y - a.y;
    let dist = Math.sqrt(dx * dx + dy * dy);
    if (dist < 1) dist = 1;
    const displacement = dist - SPRING_REST;  // 偏离自然长度的距离
    const force = SPRING_K * displacement;     // F = kx
    const fx = (dx / dist) * force;
    const fy = (dy / dist) * force;
    a.vx += fx; a.vy += fy;
    b.vx -= fx; b.vy -= fy;
  }

  // 3. 积分 + 阻尼 + 边界约束
  let maxV = 0;
  for (const n of sn) {
    n.vx *= DAMPING;  // 速度衰减
    n.vy *= DAMPING;
    n.x += n.vx * DT; // 位置更新
    n.y += n.vy * DT;
    
    // 边界约束（保持在画布内）
    const pad = n.radius + 10;
    if (n.x < pad) { n.x = pad; n.vx = 0; }
    if (n.x > canvasWidth - pad) { n.x = canvasWidth - pad; n.vx = 0; }
    if (n.y < pad) { n.y = pad; n.vy = 0; }
    if (n.y > CANVAS_HEIGHT - pad) { n.y = CANVAS_HEIGHT - pad; n.vy = 0; }

    const v = Math.sqrt(n.vx * n.vx + n.vy * n.vy);
    if (v > maxV) maxV = v;
  }

  if (maxV < VELOCITY_THRESHOLD) settled = true; // 稳定检测
};
```

#### 4. Canvas 渲染流程
```typescript
const draw = () => {
  ctx.clearRect(0, 0, canvasWidth, CANVAS_HEIGHT);

  // 绘制边
  for (const e of se) {
    const a = sn[e.source];
    const b = sn[e.target];
    ctx.beginPath();
    ctx.moveTo(a.x, a.y);
    ctx.lineTo(b.x, b.y);
    ctx.strokeStyle = `rgba(139, 148, 158, ${e.strength * 0.6})`;
    ctx.lineWidth = 1.5;
    ctx.stroke();
  }

  // 绘制节点
  for (const n of sn) {
    const color = HEALTH_COLORS[n.health] || HEALTH_COLORS.unknown;

    // Coordinator 外圈
    if (n.isCoordinator) {
      ctx.beginPath();
      ctx.arc(n.x, n.y, n.radius + 5, 0, Math.PI * 2);
      ctx.strokeStyle = color;
      ctx.lineWidth = 2;
      ctx.stroke();
    }

    // 节点圆
    ctx.beginPath();
    ctx.arc(n.x, n.y, n.radius, 0, Math.PI * 2);
    ctx.fillStyle = color;
    ctx.globalAlpha = n.health === "offline" ? 0.45 : 0.85;
    ctx.fill();
    ctx.globalAlpha = 1;

    // 选中高亮
    if (selectedNode && selectedNode.id === n.id) {
      ctx.beginPath();
      ctx.arc(n.x, n.y, n.radius + 3, 0, Math.PI * 2);
      ctx.strokeStyle = "#ffffff";
      ctx.lineWidth = 2;
      ctx.stroke();
    }

    // 节点 ID 文字
    ctx.fillStyle = "#ffffff";
    ctx.font = "bold 11px sans-serif";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText(String(n.id), n.x, n.y);

    // 标签
    ctx.fillStyle = "#8b949e";
    ctx.font = "11px sans-serif";
    ctx.textBaseline = "top";
    ctx.fillText(n.label, n.x, n.y + n.radius + 6);
  }
};
```

#### 5. 点击检测
```typescript
function hitTest(mx: number, my: number, nodes: SimNode[]): SimNode | null {
  // 逆序遍历，确保上层节点优先
  for (let i = nodes.length - 1; i >= 0; i--) {
    const n = nodes[i];
    const dx = mx - n.x;
    const dy = my - n.y;
    if (dx * dx + dy * dy <= n.radius * n.radius) {  // 点在圆内
      return n;
    }
  }
  return null;
}
```

---

## 关键代码路径与文件引用

### 前端文件
- **当前文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/MeshView.tsx`
- **类型定义**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/types.ts` (HealthStatus)

### 后端文件
- **节点发现**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/discovery.rs`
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
| `@tauri-apps/api/core` | `invoke` API |
| `react` | UI 组件框架 |

### Tauri 命令
| 命令名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `discover_nodes` | timeoutMs | `DiscoveredNode[]` | 发现网络节点 |

### Canvas API
- **2D Context**: 用于所有图形渲染
- **requestAnimationFrame**: 动画循环
- **ResizeObserver**: 监听容器尺寸变化

---

## 风险、边界与改进建议

### 已知风险

1. **性能问题**
   - 节点数量增加时，O(n²) 的斥力计算会成为瓶颈
   - 当前实现使用单线程 JavaScript，大量节点时可能卡顿

2. **Canvas 分辨率**
   - 在高 DPI 屏幕上可能出现模糊
   - 需要处理 `devicePixelRatio`

3. **内存泄漏**
   - `requestAnimationFrame` 需要在组件卸载时取消
   - `ResizeObserver` 需要正确断开连接
   - 当前实现已正确处理：
     ```typescript
     return () => cancelAnimationFrame(animRef.current);
     return () => ro.disconnect();
     ```

4. **模拟收敛问题**
   - 某些初始条件可能导致节点震荡不收敛
   - 当前使用固定阈值判断稳定，可能过早停止

### 边界情况

1. **无节点**: 显示 "No nodes found" 提示
2. **单节点**: 无连线，显示在中心
3. **大量节点**: 布局可能过于拥挤
4. **窗口缩放**: 使用 ResizeObserver 自动适应

### 改进建议

1. **性能优化**
   - 使用空间分割（如四叉树）优化斥力计算，从 O(n²) 降到 O(n log n)
   - 考虑使用 Web Workers 将物理计算移出主线程
   - 节点数量超过阈值时切换到简化的渲染模式

2. **可视化增强**
   - 添加缩放和平移功能（鼠标滚轮、拖拽）
   - 显示连线权重/信号强度
   - 添加动画效果（数据流动、心跳）
   - 支持多层级 Mesh 结构展示

3. **交互改进**
   - 拖拽节点调整位置
   - 右键菜单（查看详情、重启节点等）
   - 双击放大到节点
   - 键盘导航支持

4. **数据更新**
   - 自动轮询节点状态（当前只在挂载时获取）
   - WebSocket 实时更新
   - 显示节点上线/离线动画过渡

5. **代码重构**
   - 将物理引擎抽离为独立 Hook (`useForceSimulation`)
   - 将渲染逻辑抽离为独立组件
   - 添加单元测试（物理模拟、点击检测）

6. **可访问性**
   - 添加 ARIA 标签
   - 键盘操作支持
   - 高对比度模式
