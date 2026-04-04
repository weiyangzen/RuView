# ZonesScreen/index.tsx 研究文档

## 场景与职责

`ZonesScreen/index.tsx` 是 RuView 移动端应用的三大核心功能页面之一（与 LiveScreen、VitalsScreen 并列），专注于室内区域占用可视化。该屏幕整合 WiFi CSI 信号场数据，通过热力图形式展示空间占用情况，是用户了解室内人员分布和活动强度的主要界面。

### 核心职责
1. **数据整合**：从 poseStore 获取信号场数据和连接状态
2. **可视化呈现**：渲染 FloorPlanSvg 热力图和 ZoneLegend 图例
3. **状态展示**：显示连接状态横幅、人员计数、最后更新时间
4. **布局适配**：响应式布局，适配不同屏幕尺寸

## 功能点目的

### 1. 热力图可视化区域
- **目的**：直观展示 20x20 网格的信号强度分布
- **组件**：FloorPlanSvg
- **数据**：通过 useOccupancyGrid hook 处理后的 gridValues 和 personPositions

### 2. 连接状态指示
- **目的**：实时显示与传感服务器的连接状态
- **组件**：ConnectionBanner
- **状态映射**：
  | 原始状态 | 横幅状态 | 显示文本 |
  |----------|----------|----------|
  | connected | connected | LIVE STREAM |
  | simulated | simulated | SIMULATED DATA |
  | connecting | disconnected | DISCONNECTED |
  | disconnected | disconnected | DISCONNECTED |

### 3. 元信息展示
- **人员计数**：显示当前检测到的人员数量
- **最后更新**：显示距离上次数据接收的时间（秒）

### 4. 响应式布局
- **目的**：在不同尺寸设备上提供最佳可视化效果
- **实现**：使用 useWindowDimensions 动态计算热力图尺寸
- **约束**：最小 240px，最大 520px，随屏幕宽度自适应

## 具体技术实现

### 关键数据结构

```typescript
// 从 poseStore 获取的状态
interface ZonesScreenState {
  connectionStatus: ConnectionStatus;  // 'disconnected' | 'connecting' | 'connected' | 'simulated'
  lastFrame: SensingFrame | null;      // 最后接收的数据帧
  signalField: SignalField | null;     // 信号场数据
}

// useOccupancyGrid 返回的数据
interface OccupancyGridData {
  gridValues: number[];        // 400 个规范化的信号值
  personPositions: Point[];    // 人员位置数组
}

// 热力图尺寸计算
const mapSize = Math.max(240, Math.min(width - spacing.md * 2, 520));
```

### 关键流程

#### 1. 数据流流程
```
Sensing Server (WebSocket)
  ↓
poseStore.handleFrame(frame)
  ↓ 存储到 Zustand store
{ connectionStatus, lastFrame, signalField, classification }
  ↓
ZonesScreen 通过 usePoseStore 订阅
  ↓
useOccupancyGrid(signalField) 处理数据
  ↓
{ gridValues, personPositions }
  ↓
渲染 FloorPlanSvg 和元信息
```

#### 2. 连接状态解析流程
```typescript
const resolveBannerState = (status: ConnectionStatus): 'connected' | 'simulated' | 'disconnected' => {
  if (status === 'connecting') {
    return 'disconnected';  // 连接中视为断开
  }
  return status;  // 其他状态直接映射
};
```

#### 3. 时间格式化流程
```typescript
const getLastUpdateSeconds = (timestamp?: number): string => {
  if (!timestamp) return 'N/A';
  
  const ageMs = Date.now() - timestamp;
  const secs = Math.max(0, ageMs / 1000);
  return `${secs.toFixed(1)}s`;  // 保留 1 位小数
};
```

### 组件结构

```
ThemedView (flex: 1, backgroundColor: colors.bg)
  └── ScrollView (padding: spacing.md)
        ├── ConnectionBanner (absolute top)
        ├── View (标题区域)
        │     └── ThemedText "Floor Plan — Occupancy Heatmap"
        ├── FloorPlanSvg (热力图)
        ├── ZoneLegend (图例)
        └── View (元信息行)
              ├── ThemedText "Occupancy: X persons detected"
              └── ThemedText "Last update: X.Xs"
```

## 关键代码路径与文件引用

### 内部依赖
| 路径 | 用途 |
|------|------|
| `@/components/ConnectionBanner` | 连接状态横幅 |
| `@/components/ThemedText` | 主题化文本 |
| `@/components/ThemedView` | 主题化容器 |
| `@/theme/colors` | 主题颜色 |
| `@/theme/spacing` | 间距常量 |
| `@/stores/poseStore` | 全局状态管理 |
| `@/types/sensing` | TypeScript 类型定义 |
| `./useOccupancyGrid` | 数据处理 hook |
| `./FloorPlanSvg` | 热力图组件 |
| `./ZoneLegend` | 图例组件 |

### 调用关系
```
App Navigation
  ↓ 路由
ZonesScreen (index.tsx)
  ↓ 导入/使用
├── ConnectionBanner (@/components/ConnectionBanner)
├── ThemedText (@/components/ThemedText)
├── ThemedView (@/components/ThemedView)
├── useOccupancyGrid (./useOccupancyGrid)
├── FloorPlanSvg (./FloorPlanSvg)
├── ZoneLegend (./ZoneLegend)
└── usePoseStore (@/stores/poseStore)
```

### 被调用方
- 导航配置（通常在 `App.tsx` 或导航配置文件中）
- 测试文件：`ui/mobile/src/__tests__/screens/ZonesScreen.test.tsx`

## 依赖与外部交互

### Zustand Store 集成

```typescript
// 状态选择器
const connectionStatus = usePoseStore((state) => state.connectionStatus);
const lastFrame = usePoseStore((state) => state.lastFrame);
const signalField = usePoseStore((state) => state.signalField);
```

**Store 结构**（来自 `ui/mobile/src/stores/poseStore.ts`）：
```typescript
interface PoseState {
  connectionStatus: ConnectionStatus;
  isSimulated: boolean;
  lastFrame: SensingFrame | null;
  rssiHistory: number[];
  features: FeatureSet | null;
  classification: Classification | null;
  signalField: SignalField | null;
  messageCount: number;
  uptimeStart: number | null;
  handleFrame: (frame: SensingFrame) => void;
  setConnectionStatus: (status: ConnectionStatus) => void;
  reset: () => void;
}
```

### 响应式布局实现

```typescript
const { width } = useWindowDimensions();
const mapSize = useMemo(() => 
  Math.max(240, Math.min(width - spacing.md * 2, 520)), 
  [width]
);
```

**计算逻辑**：
- 最小尺寸：240px（保证可视性）
- 最大尺寸：520px（避免在大屏上过度拉伸）
- 边距：spacing.md * 2 = 24px（左右各 12px）

### 子组件 Props

| 组件 | Props | 说明 |
|------|-------|------|
| ConnectionBanner | status: 'connected' \| 'simulated' \| 'disconnected' | 连接状态 |
| FloorPlanSvg | gridValues, personPositions, size, style | 热力图数据 |
| ZoneLegend | 无 | 纯展示组件 |

## 风险、边界与改进建议

### 已知风险

1. **数据延迟显示**
   - `getLastUpdateSeconds` 基于本地时间计算
   - 风险：设备时间不准确时显示错误
   - 缓解：使用服务器时间戳替代

2. **ScrollView 与手势冲突**
   - FloorPlanSvg 内部有 Pan 手势
   - 外层是 ScrollView
   - 风险：垂直滚动与平移手势可能冲突
   - 当前处理：无特殊处理

3. **状态映射不一致**
   - `connecting` 状态映射为 `disconnected`
   - 风险：用户可能困惑为何显示断开但实际在连接

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| signalField 为 null | gridValues 全为 0 | 正常 |
| lastFrame 为 null | 显示 "N/A" | 正常 |
| 屏幕宽度 < 240px | mapSize = 240 | 可能溢出 |
| 人员数量 > 16 | 被截断（在 useOccupancyGrid 中） | 需提示 |
| 连接状态快速切换 | Banner 立即响应 | 可能闪烁 |

### 改进建议

1. **加载状态**
   ```typescript
   // 建议：添加初始加载指示器
   const isLoading = !lastFrame && connectionStatus === 'connecting';
   {isLoading && <ActivityIndicator />}
   ```

2. **错误处理**
   ```typescript
   // 建议：数据异常时显示提示
   const hasValidData = gridValues.some(v => v > 0);
   {!hasValidData && <ThemedText>No activity detected</ThemedText>}
   ```

3. **手势优化**
   ```typescript
   // 建议：处理手势冲突
   <ScrollView scrollEnabled={!isPanning}>
   // 或在 FloorPlanSvg 中激活手势时禁用 ScrollView
   ```

4. **实时时间更新**
   ```typescript
   // 建议：使用定时器更新 "Last update" 显示
   const [now, setNow] = useState(Date.now());
   useEffect(() => {
     const timer = setInterval(() => setNow(Date.now()), 1000);
     return () => clearInterval(timer);
   }, []);
   ```

5. **连接状态细化**
   ```typescript
   // 建议：区分 connecting 和 disconnected
   const resolveBannerState = (status: ConnectionStatus) => {
     // 添加 'connecting' 作为独立状态
     if (status === 'connecting') return 'connecting';
     // ...
   };
   ```

6. **性能优化**
   ```typescript
   // 建议：使用 React.memo 避免不必要的重渲染
   export default React.memo(ZonesScreen);
   ```

### 相关测试

**测试文件**：`ui/mobile/src/__tests__/screens/ZonesScreen.test.tsx`

**测试覆盖**：
| 测试用例 | 描述 |
|----------|------|
| module exports ZonesScreen | 验证模块导出 |
| default export is available | 验证默认导出 |
| renders without crashing | 基础渲染测试 |
| renders the floor plan heading | 验证标题显示 |
| renders occupancy count | 验证人员计数 |
| renders last update text | 验证更新时间 |

**Mock 策略**：
- `react-native-svg`：mock 为 View 组件
- `FloorPlanSvg`：mock 为简单 View
- `ZoneLegend`：mock 为简单 View
- `useOccupancyGrid`：mock 返回固定数据

### 代码质量评估
- **类型安全**：良好，使用 TypeScript 严格类型
- **可维护性**：良好，职责分离清晰
- **性能**：中等，可添加 memo 优化
- **可测试性**：良好，依赖通过 mock 处理

### 文件统计
- 源码：82 行
- 复杂度：中等（数据流整合）
- 依赖组件：6 个
