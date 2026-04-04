# ui/mobile/src/utils 深度研究文档

**研究范围**: `ui/mobile/src/utils/` 目录下的所有工具函数模块  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ui/mobile/src/utils/` 是 WiFi-DensePose 移动应用的核心工具函数库，提供跨平台（iOS/Android/Web）共享的通用功能。该模块遵循**纯函数设计原则**，所有导出函数均为无副作用的工具函数，便于测试和复用。

### 1.2 业务场景

| 场景 | 描述 | 涉及模块 |
|------|------|----------|
| **信号可视化** | 将 CSI (Channel State Information) 信号强度映射为可视化颜色 | `colorMap.ts` |
| **数据格式化** | 将原始传感器数据格式化为用户友好的显示文本 | `formatters.ts` |
| **历史数据管理** | 维护 RSSI 历史记录的循环缓冲区 | `ringBuffer.ts` |
| **配置验证** | 验证用户输入的服务器 URL 合法性 | `urlValidator.ts` |

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ LiveHUD.tsx │  │FloorPlanSvg │  │ ServerUrlInput.tsx  │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         │                │                    │            │
│         ▼                ▼                    ▼            │
│  ┌────────────────────────────────────────────────────────┐│
│  │                    Utils Layer                         ││
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  ││
│  │  │colorMap  │ │formatters│ │ringBuffer│ │urlValida-│  ││
│  │  │          │ │          │ │          │ │   tor    │  ││
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘  ││
│  └────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      State Layer                            │
│                    (poseStore.ts)                           │
│              RingBuffer 实例化管理 RSSI 历史                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 colorMap.ts - 信号强度颜色映射

**核心功能**: 将 0-1 范围的数值映射到蓝-绿-红渐变色谱

**颜色映射规则**:
```
值 0.0  → 蓝色   [0, 0, 1]
值 0.25 → 青色   [0, 0.5, 0.5]
值 0.5  → 绿色   [0, 1, 0]
值 0.75 → 黄色   [0.5, 0.5, 0]
值 1.0  → 红色   [1, 0, 0]
```

**业务意义**: 
- 蓝色表示信号安静/无活动
- 绿色表示低强度活动
- 红色表示高强度活动
- 用于热力图渲染和图例显示

### 2.2 formatters.ts - 数据格式化

| 函数 | 输入 | 输出示例 | 用途 |
|------|------|----------|------|
| `formatRssi` | `number \| null \| undefined` | `"-45 dBm"` / `"-- dBm"` | 显示 WiFi 信号强度 |
| `formatBpm` | `number \| null \| undefined` | `"72 BPM"` / `"--"` | 显示心率/呼吸率 |
| `formatConfidence` | `number \| null \| undefined` | `"85%"` / `"--"` | 显示检测置信度 |
| `formatUptime` | `number (ms)` | `"02:15:30"` | 显示系统运行时间 |

**防御性编程特点**:
- 所有函数对 `null`/`undefined`/`NaN`/`Infinity` 进行统一处理
- 置信度支持 0-1 和 0-100 两种输入范围自动归一化

### 2.3 ringBuffer.ts - 环形缓冲区

**核心功能**: 固定容量的 FIFO 数据结构，支持极值查询

**设计特点**:
- 泛型实现 `RingBuffer<T>`，支持任意类型
- 可选比较器 `(a: T, b: T) => number` 用于 `min`/`max` 计算
- 容量超限自动驱逐最旧数据

**在业务中的使用**:
- 存储最近 60 个 RSSI 样本 (`MAX_RSSI_HISTORY = 60`)
- 为 Sparkline 图表提供历史数据
- 支持计算 RSSI 历史极值

### 2.4 urlValidator.ts - URL 验证器

**核心功能**: 验证服务器地址的合法性和安全性

**验证规则**:
1. 输入必须为字符串且非空
2. 协议必须是 `http:`, `https:`, `ws:`, `wss:` 之一
3. 必须包含有效 host
4. 拒绝 `ftp:`, `file:` 等危险协议

**安全考量**:
- 防止 SSRF 攻击（通过协议白名单）
- 防止本地文件访问（拒绝 `file://`）

---

## 3. 具体技术实现

### 3.1 colorMap.ts 实现分析

```typescript
// 文件: ui/mobile/src/utils/colorMap.ts (21 lines)
export function valueToColor(v: number): [number, number, number] {
  const clamped = Math.max(0, Math.min(1, v));  // 边界钳制

  let r: number;
  let g: number;
  let b: number;

  if (clamped < 0.5) {
    // 蓝色 → 绿色 插值
    const t = clamped * 2;      // t ∈ [0, 1]
    r = 0;
    g = t;                      // 绿通道从 0 增至 1
    b = 1 - t;                  // 蓝通道从 1 减至 0
  } else {
    // 绿色 → 红色 插值
    const t = (clamped - 0.5) * 2;  // t ∈ [0, 1]
    r = t;                      // 红通道从 0 增至 1
    g = 1 - t;                  // 绿通道从 1 减至 0
    b = 0;
  }

  return [r, g, b];  // RGB 分量范围 [0, 1]
}
```

**算法复杂度**:
- 时间复杂度: O(1)
- 空间复杂度: O(1)

**关键流程**:
1. 输入值钳制到 [0, 1] 范围
2. 根据中点 (0.5) 分段选择插值区间
3. 线性插值计算 RGB 分量
4. 返回归一化 RGB 三元组

### 3.2 formatters.ts 实现分析

```typescript
// 统一的空值检查模式
const isInvalid = (v: number | null | undefined): boolean => 
  typeof v !== 'number' || !Number.isFinite(v);

// RSSI 格式化: 保留整数，带单位
template: `${Math.round(v)} dBm`

// BPM 格式化: 保留整数，带单位
template: `${Math.round(v)} BPM`

// 置信度格式化: 支持百分比输入自动归一化
const normalized = v > 1 ? v / 100 : v;  // 处理 0-100 和 0-1 两种输入
return `${Math.round(Math.max(0, Math.min(1, normalized)) * 100)}%`;

// 运行时间格式化: HH:MM:SS
template: `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
```

### 3.3 ringBuffer.ts 实现分析

```typescript
// 文件: ui/mobile/src/utils/ringBuffer.ts (48 lines)
export class RingBuffer<T> {
  private readonly capacity: number;
  private readonly compare?: (a: T, b: T) => number;
  private readonly values: T[] = [];  // 内部存储使用原生数组

  constructor(capacity: number, compare?: (a: T, b: T) => number) {
    if (!Number.isFinite(capacity) || capacity <= 0) {
      throw new Error('RingBuffer capacity must be greater than 0');
    }
    this.capacity = Math.floor(capacity);  // 容量取整
    this.compare = compare;
  }

  push(v: T): void {
    this.values.push(v);
    if (this.values.length > this.capacity) {
      this.values.shift();  // 驱逐最旧数据 (O(n) 操作)
    }
  }

  toArray(): T[] {
    return [...this.values];  // 返回副本，保证封装性
  }

  clear(): void {
    this.values.length = 0;  // 高效清空数组
  }

  // 极值计算使用 reduce，需要比较器
  get max(): T | null {
    if (this.values.length === 0) return null;
    if (!this.compare) throw new Error('Comparator required for max()');
    return this.values.reduce((acc, value) => 
      (this.compare!(value, acc) > 0 ? value : acc), this.values[0]);
  }
}
```

**性能特征**:

| 操作 | 时间复杂度 | 说明 |
|------|-----------|------|
| `push` | 均摊 O(1)，最坏 O(n) | `shift()` 导致数组元素移动 |
| `toArray` | O(n) | 创建副本 |
| `clear` | O(1) | 直接修改 length |
| `max`/`min` | O(n) | 线性扫描 |

**优化建议**: 对于高频写入场景，可考虑使用循环索引替代 `shift()` 实现真正的 O(1) push。

### 3.4 urlValidator.ts 实现分析

```typescript
// 文件: ui/mobile/src/utils/urlValidator.ts (25 lines)
const ALLOWED_PROTOCOLS = new Set(['http:', 'https:', 'ws:', 'wss:']);

export interface UrlValidationResult {
  valid: boolean;
  error?: string;
}

export function validateServerUrl(url: string): UrlValidationResult {
  // 第一层: 类型检查
  if (typeof url !== 'string' || !url.trim()) {
    return { valid: false, error: 'URL must be a non-empty string.' };
  }

  try {
    const parsed = new URL(url);  // 使用原生 URL API 解析
    
    // 第二层: 协议白名单检查
    if (!ALLOWED_PROTOCOLS.has(parsed.protocol)) {
      return { valid: false, error: 'URL must use http, https, ws, or wss.' };
    }
    
    // 第三层: host 存在性检查
    if (!parsed.host) {
      return { valid: false, error: 'URL must include a host.' };
    }
    
    return { valid: true };
  } catch {
    // URL 构造失败
    return { valid: false, error: 'Invalid URL format.' };
  }
}
```

**验证层级**:
1. **语法层**: `typeof` + `trim()` 检查
2. **解析层**: 原生 `URL` 构造函数
3. **语义层**: 协议白名单 + host 存在性

---

## 4. 关键代码路径与文件引用

### 4.1 模块导出关系

```
ui/mobile/src/utils/
├── colorMap.ts      ──────┬──► FloorPlanSvg.tsx (热力图渲染)
│    └── valueToColor()    ├──► ZoneLegend.tsx (图例颜色)
│                          └──► gaussian-splats.html (WebView 3D 渲染)
│
├── formatters.ts    ──────┬──► LiveHUD.tsx (RSSI/置信度显示)
│    ├── formatRssi()      │
│    ├── formatBpm()       │ (暂未使用，为 VitalsScreen 预留)
│    ├── formatConfidence()│
│    └── formatUptime()    │ (暂未使用)
│
├── ringBuffer.ts    ──────► poseStore.ts (RSSI 历史管理)
│    └── RingBuffer<T>     
│
└── urlValidator.ts  ──────► ServerUrlInput.tsx (设置页 URL 验证)
     └── validateServerUrl()
```

### 4.2 核心调用链

**路径 1: RSSI 历史数据流**
```
WebSocket Frame (ws.service.ts)
    │
    ▼
poseStore.handleFrame() ──► rssiHistory.push(mean_rssi)
    │                           │
    │                           ▼
    │                       RingBuffer (capacity=60)
    │                           │
    ▼                           ▼
VitalsScreen ◄── rssiHistory ◄── toArray()
    │
    ▼
SparklineChart (可视化)
```

**路径 2: 热力图颜色渲染**
```
FloorPlanSvg (gridValues: number[])
    │
    ├──► normalizeGrid() ──► clamp01()
    │
    ▼
Cell (react-native-reanimated)
    │
    ├──► useAnimatedProps()
    │       │
    │       ▼
    │   colorToRgba() ──► valueToColor() ──► [r,g,b]
    │       │
    │       ▼
    │   `rgba(${r*255}, ${g*255}, ${b*255}, 1)`
    │
    ▼
AnimatedRect (热力图单元格)
```

**路径 3: 服务器配置验证**
```
ServerUrlInput (用户输入)
    │
    ├──► onChangeText ──► validateServerUrl(value)
    │                         │
    │                         ▼
    │                     { valid: boolean, error?: string }
    │                         │
    ├──► 边框颜色: valid ? colors.border : colors.danger
    │
    ├──► 错误提示: !valid && <Text>{error}</Text>
    │
    └──► 按钮禁用: disabled={!valid}
```

### 4.3 文件引用清单

| 被调用方 | 调用方文件 | 引用方式 |
|---------|-----------|---------|
| `valueToColor` | `screens/ZonesScreen/FloorPlanSvg.tsx` | `import { valueToColor } from '@/utils/colorMap'` |
| `valueToColor` | `screens/ZonesScreen/ZoneLegend.tsx` | `import { valueToColor } from '@/utils/colorMap'` |
| `valueToColor` | `assets/webview/gaussian-splats.html` | 内联复制实现 (L99-117) |
| `formatRssi` | `screens/LiveScreen/LiveHUD.tsx` | `import { formatConfidence, formatRssi } from '@/utils/formatters'` |
| `formatConfidence` | `screens/LiveScreen/LiveHUD.tsx` | 同上 |
| `RingBuffer` | `stores/poseStore.ts` | `import { RingBuffer } from '@/utils/ringBuffer'` |
| `validateServerUrl` | `screens/SettingsScreen/ServerUrlInput.tsx` | `import { validateServerUrl } from '@/utils/urlValidator'` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 工具模块 | 依赖类型 | 说明 |
|---------|---------|------|
| `colorMap.ts` | 无 | 纯数学计算，零依赖 |
| `formatters.ts` | 无 | 纯字符串处理，零依赖 |
| `ringBuffer.ts` | 无 | 纯 TypeScript 实现，零依赖 |
| `urlValidator.ts` | 原生 API | 依赖浏览器/Node.js 原生 `URL` 类 |

### 5.2 外部调用方依赖

| 调用方 | 依赖模块 | 依赖类型 |
|--------|---------|---------|
| `FloorPlanSvg.tsx` | `react-native-svg`, `react-native-reanimated` | UI 渲染 |
| `ZoneLegend.tsx` | `react-native` | UI 组件 |
| `LiveHUD.tsx` | `react-native`, `react-native-reanimated` | UI 渲染 |
| `poseStore.ts` | `zustand` | 状态管理 |
| `ServerUrlInput.tsx` | `react-native`, `@/services/api.service` | UI + API |

### 5.3 类型系统交互

```typescript
// utils 模块本身不依赖业务类型，但调用方使用业务类型

// poseStore.ts 中 RingBuffer 的实例化
const MAX_RSSI_HISTORY = 60;
const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);

// 比较器函数符合标准排序签名
(a: number, b: number) => number  // 返回值: 负数(a<b), 0(a==b), 正数(a>b)
```

### 5.4 测试覆盖

| 模块 | 测试文件 | 测试用例数 | 覆盖率 |
|------|---------|-----------|--------|
| `colorMap.ts` | `__tests__/utils/colorMap.test.ts` | 8 | 边界值、插值、钳制 |
| `ringBuffer.ts` | `__tests__/utils/ringBuffer.test.ts` | 19 | 构造、push、极值、清空 |
| `urlValidator.ts` | `__tests__/utils/urlValidator.test.ts` | 13 | 有效/无效 URL、协议、空值 |
| `formatters.ts` | 无 | 0 | **缺失测试** |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: RingBuffer `shift()` 性能问题

**问题**: `push()` 操作在缓冲区满时触发 `shift()`，导致 O(n) 时间复杂度。

**影响**: 在高频数据流场景（如 60fps 传感器数据）下，每次 push 都可能触发全数组移动。

**缓解**: 当前 `MAX_RSSI_HISTORY = 60`，数据量小，实际影响有限。

**建议修复**:
```typescript
// 使用循环索引实现真正的 O(1) push
class RingBuffer<T> {
  private buffer: (T | undefined)[];
  private head = 0;
  private tail = 0;
  private size = 0;
  
  push(v: T): void {
    this.buffer[this.tail] = v;
    this.tail = (this.tail + 1) % this.capacity;
    if (this.size < this.capacity) {
      this.size++;
    } else {
      this.head = (this.head + 1) % this.capacity;
    }
  }
  
  toArray(): T[] {
    const result: T[] = [];
    for (let i = 0; i < this.size; i++) {
      result.push(this.buffer[(this.head + i) % this.capacity]!);
    }
    return result;
  }
}
```

#### 风险 2: formatters.ts 缺乏测试覆盖

**问题**: `formatRssi`, `formatBpm`, `formatConfidence`, `formatUptime` 均无单元测试。

**影响**: 边界条件（如 `NaN`, `Infinity`, 极大/极小值）行为未验证。

**建议**: 补充测试用例，覆盖:
- `null`/`undefined` 输入
- `NaN`/`Infinity` 输入
- 置信度 0-1 和 0-100 两种范围
- 负值运行时间

#### 风险 3: URL 验证器未检查 IP 范围

**问题**: `validateServerUrl` 允许内网 IP（如 `http://192.168.1.1`）和 localhost。

**影响**: 在特定安全场景下可能存在 SSRF 风险。

**建议**: 如需增强安全性，可添加私有 IP 检查:
```typescript
const isPrivateIP = (host: string): boolean => {
  // 检查 10.x.x.x, 172.16-31.x.x, 192.168.x.x, 127.x.x.x 等
};
```

#### 风险 4: colorMap 代码重复

**问题**: `valueToColor` 函数在 `colorMap.ts` 和 `gaussian-splats.html` 中各有一份实现。

**影响**: 维护困难，修改需同步两处。

**建议**: 考虑通过构建工具注入或共享模块方式消除重复。

### 6.2 边界条件

| 模块 | 边界条件 | 当前行为 |
|------|---------|---------|
| `valueToColor` | 输入 < 0 或 > 1 | 钳制到 [0, 1] |
| `valueToColor` | 输入 = NaN | 钳制后输出蓝色 [0, 0, 1] |
| `RingBuffer` | capacity = 0 | 抛出 Error |
| `RingBuffer` | capacity = Infinity | 抛出 Error |
| `RingBuffer` | capacity = 小数 | 向下取整 |
| `RingBuffer` | 空缓冲区调用 max/min | 返回 null |
| `RingBuffer` | 无比较器调用 max/min | 抛出 Error |
| `formatRssi` | 输入 = null | 返回 `"-- dBm"` |
| `formatConfidence` | 输入 = 150 (>100) | 归一化为 `"100%"` |
| `validateServerUrl` | 输入 = `""` | 返回 `valid: false` |
| `validateServerUrl` | URL = `http://` | 返回 `valid: false` (无 host) |

### 6.3 改进建议

#### 建议 1: 添加 TypeScript 类型守卫

```typescript
// formatters.ts 可添加类型守卫增强类型安全
export function isValidNumber(v: unknown): v is number {
  return typeof v === 'number' && Number.isFinite(v);
}
```

#### 建议 2: RingBuffer 添加迭代器支持

```typescript
class RingBuffer<T> implements Iterable<T> {
  *[Symbol.iterator](): Iterator<T> {
    for (const value of this.values) {
      yield value;
    }
  }
}
```

#### 建议 3: URL 验证支持端口范围检查

```typescript
// 可选增强：限制端口范围防止非预期服务访问
if (parsed.port) {
  const port = parseInt(parsed.port, 10);
  if (port < 1 || port > 65535) {
    return { valid: false, error: 'Invalid port number.' };
  }
}
```

#### 建议 4: 添加性能监控钩子

```typescript
// ringBuffer.ts 可添加可选的统计功能
interface RingBufferMetrics {
  pushCount: number;
  evictionCount: number;
}
```

### 6.4 技术债务跟踪

| 优先级 | 项目 | 影响 | 建议处理方案 |
|--------|------|------|-------------|
| P1 | formatters.ts 测试缺失 | 回归风险 | 补充单元测试 |
| P2 | RingBuffer O(n) shift | 性能 | 重构为循环索引实现 |
| P3 | colorMap 代码重复 | 维护性 | 构建时注入或共享 |
| P4 | URL 验证安全增强 | 安全 | 添加私有 IP 检查（可选） |

---

## 附录 A: 文件清单

### 源文件
- `ui/mobile/src/utils/colorMap.ts` (21 lines)
- `ui/mobile/src/utils/formatters.ts` (34 lines)
- `ui/mobile/src/utils/ringBuffer.ts` (48 lines)
- `ui/mobile/src/utils/urlValidator.ts` (25 lines)

### 测试文件
- `ui/mobile/src/__tests__/utils/colorMap.test.ts` (71 lines, 8 cases)
- `ui/mobile/src/__tests__/utils/ringBuffer.test.ts` (147 lines, 19 cases)
- `ui/mobile/src/__tests__/utils/urlValidator.test.ts` (76 lines, 13 cases)

### 调用方文件
- `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx`
- `ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx`
- `ui/mobile/src/screens/ZonesScreen/ZoneLegend.tsx`
- `ui/mobile/src/screens/SettingsScreen/ServerUrlInput.tsx`
- `ui/mobile/src/stores/poseStore.ts`
- `ui/mobile/src/assets/webview/gaussian-splats.html`

---

*文档结束*
