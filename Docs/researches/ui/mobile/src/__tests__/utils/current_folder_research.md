# 研究文档：ui/mobile/src/__tests__/utils

## 1. 场景与职责

### 1.1 目录定位

`ui/mobile/src/__tests__/utils` 是 WiFi-DensePose 移动应用（React Native + Expo）的**工具函数单元测试目录**。该目录包含对 `src/utils/` 目录下核心工具模块的完整测试覆盖。

### 1.2 业务场景

该测试目录服务于以下业务场景：

| 场景 | 描述 |
|------|------|
| **CSI 信号可视化** | 通过 `colorMap` 将信号强度值映射为热力图颜色，用于 FloorPlan 网格渲染 |
| **RSSI 历史追踪** | 通过 `RingBuffer` 维护最近 60 帧的 RSSI 数据，支持实时统计最大/最小值 |
| **服务器配置验证** | 通过 `urlValidator` 验证用户输入的服务器地址，确保连接安全 |
| **数据格式化展示** | 通过 `formatters` 统一格式化 RSSI、BPM、置信度、运行时间等传感器数据 |

### 1.3 测试职责

- **回归防护**：确保工具函数在迭代中行为一致
- **边界覆盖**：验证异常输入（null、undefined、空字符串、越界值）的处理
- **契约验证**：确保函数输出符合调用方期望的数据格式

---

## 2. 功能点目的

### 2.1 被测模块总览

| 测试文件 | 被测模块 | 核心功能 | 测试用例数 |
|----------|----------|----------|------------|
| `ringBuffer.test.ts` | `RingBuffer<T>` | 固定容量循环缓冲区，支持 min/max 统计 | 17 |
| `colorMap.test.ts` | `valueToColor()` | [0,1] 值域到 RGB 颜色的分段线性插值 | 9 |
| `urlValidator.test.ts` | `validateServerUrl()` | URL 格式与协议白名单验证 | 12 |

### 2.2 各功能点详细目的

#### RingBuffer（循环缓冲区）

**设计目的**：
- 在内存受限的移动设备上维护固定大小的历史数据窗口
- 支持 O(1) 写入和 O(n) 的 min/max 查询（n 为容量，通常 ≤ 100）
- 用于 `poseStore` 中 RSSI 历史数据的滑动窗口统计

**关键行为**：
- 容量超限自动驱逐最旧元素（FIFO）
- 可选 comparator 支持自定义类型的 min/max 计算
- 提供 `toArray()` 返回副本，防止外部修改内部状态

#### valueToColor（值到颜色映射）

**设计目的**：
- 将 CSI 信号场强度（0-1 归一化值）映射为可视化热力图颜色
- 采用蓝→绿→红的渐变方案，符合人类对温度/强度的直觉感知
- 支持 ZonesScreen 的 FloorPlan 网格渲染和图例展示

**颜色映射规则**：
- 0.0 → 纯蓝 (0, 0, 1)
- 0.5 → 纯绿 (0, 1, 0)
- 1.0 → 纯红 (1, 0, 0)
- 中间值分段线性插值

#### validateServerUrl（URL 验证器）

**设计目的**：
- 防止用户配置恶意或无效的服务器地址
- 限制协议为 http/https/ws/wss，拒绝 file/ftp 等危险协议
- 在 SettingsScreen 中提供实时输入验证反馈

**安全考量**：
- 阻止 `file:///etc/passwd` 等本地文件访问
- 阻止 `ftp://` 等不常用协议减少攻击面

---

## 3. 具体技术实现

### 3.1 RingBuffer 实现细节

```typescript
// 文件：ui/mobile/src/utils/ringBuffer.ts
export class RingBuffer<T> {
  private readonly capacity: number;
  private readonly compare?: (a: T, b: T) => number;
  private readonly values: T[] = [];

  constructor(capacity: number, compare?: (a: T, b: T) => number) {
    if (!Number.isFinite(capacity) || capacity <= 0) {
      throw new Error('RingBuffer capacity must be greater than 0');
    }
    this.capacity = Math.floor(capacity);  // 浮点容量向下取整
    this.compare = compare;
  }

  push(v: T): void {
    this.values.push(v);
    if (this.values.length > this.capacity) {
      this.values.shift();  // O(n) 操作，n 为当前长度
    }
  }

  toArray(): T[] {
    return [...this.values];  // 返回浅拷贝
  }

  clear(): void {
    this.values.length = 0;  // 原地清空，保留数组对象
  }

  get max(): T | null {
    if (this.values.length === 0) return null;
    if (!this.compare) throw new Error('Comparator required for max()');
    return this.values.reduce((acc, value) => 
      (this.compare!(value, acc) > 0 ? value : acc), this.values[0]);
  }

  get min(): T | null { /* 类似 max，使用 < 比较 */ }
}
```

**算法复杂度分析**：

| 操作 | 时间复杂度 | 空间复杂度 | 备注 |
|------|-----------|-----------|------|
| `push` | 均摊 O(1)，最坏 O(n) | O(1) | `shift()` 导致元素搬迁 |
| `toArray` | O(n) | O(n) | 创建新数组 |
| `max/min` | O(n) | O(1) | 线性扫描 |
| `clear` | O(1) | O(1) | 仅重置 length |

**数据结构选择权衡**：
- 使用原生数组而非循环数组索引，简化实现但牺牲 `shift()` 性能
- 对于容量 ≤ 100 的场景，线性 `shift()` 开销可接受
- 若需大容量高性能，应改用头尾指针的循环数组实现

### 3.2 valueToColor 实现细节

```typescript
// 文件：ui/mobile/src/utils/colorMap.ts
export function valueToColor(v: number): [number, number, number] {
  const clamped = Math.max(0, Math.min(1, v));  // 硬边界限制

  let r: number;
  let g: number;
  let b: number;

  if (clamped < 0.5) {
    // 蓝到绿：蓝通道从 1→0，绿通道从 0→1
    const t = clamped * 2;  // 映射到 [0, 1]
    r = 0;
    g = t;
    b = 1 - t;
  } else {
    // 绿到红：绿通道从 1→0，红通道从 0→1
    const t = (clamped - 0.5) * 2;  // 映射到 [0, 1]
    r = t;
    g = 1 - t;
    b = 0;
  }

  return [r, g, b];  // 返回归一化 RGB [0-1]
}
```

**插值公式推导**：

```
区间 [0, 0.5)：蓝(0,0,1) → 绿(0,1,0)
  t = v * 2
  RGB = (0, t, 1-t)

区间 [0.5, 1]：绿(0,1,0) → 红(1,0,0)
  t = (v - 0.5) * 2
  RGB = (t, 1-t, 0)
```

**颜色空间特性**：
- 输出为线性 RGB，未应用 gamma 校正（假设下游渲染处理）
- 色盲友好性：蓝-绿-红渐变对红绿色盲用户可能区分困难

### 3.3 validateServerUrl 实现细节

```typescript
// 文件：ui/mobile/src/utils/urlValidator.ts
const ALLOWED_PROTOCOLS = new Set(['http:', 'https:', 'ws:', 'wss:']);

export interface UrlValidationResult {
  valid: boolean;
  error?: string;
}

export function validateServerUrl(url: string): UrlValidationResult {
  // 第一层：类型与空值检查
  if (typeof url !== 'string' || !url.trim()) {
    return { valid: false, error: 'URL must be a non-empty string.' };
  }

  try {
    const parsed = new URL(url);  // 使用浏览器/Node 原生 URL 解析
    
    // 第二层：协议白名单
    if (!ALLOWED_PROTOCOLS.has(parsed.protocol)) {
      return { valid: false, error: 'URL must use http, https, ws, or wss.' };
    }
    
    // 第三层：主机存在性检查
    if (!parsed.host) {
      return { valid: false, error: 'URL must include a host.' };
    }
    
    return { valid: true };
  } catch {
    return { valid: false, error: 'Invalid URL format.' };
  }
}
```

**验证层级架构**：

```
输入
  ↓
[类型检查] ──失败──→ error: "URL must be a non-empty string."
  ↓ 通过
[URL 解析] ──失败──→ error: "Invalid URL format."
  ↓ 成功
[协议白名单] ──失败──→ error: "URL must use http, https, ws, or wss."
  ↓ 通过
[主机检查] ──失败──→ error: "URL must include a host."
  ↓ 通过
返回 { valid: true }
```

**安全边界**：
- 拒绝 `javascript:` 协议（XSS 防护）
- 拒绝 `data:` 协议（数据注入防护）
- 拒绝 `file:` 协议（本地文件访问防护）

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件结构

```
ui/mobile/src/__tests__/utils/
├── ringBuffer.test.ts      # 147 行，17 个测试用例
├── colorMap.test.ts        # 71 行，9 个测试用例
└── urlValidator.test.ts    # 76 行，12 个测试用例
```

### 4.2 被测源文件

```
ui/mobile/src/utils/
├── ringBuffer.ts           # 48 行，RingBuffer 类
├── colorMap.ts             # 21 行，valueToColor 函数
├── urlValidator.ts         # 25 行，validateServerUrl 函数
└── formatters.ts           # 34 行，格式化函数（无直接测试，通过组件间接测试）
```

### 4.3 调用方（使用方）代码路径

| 工具函数 | 调用方文件 | 使用场景 |
|----------|-----------|----------|
| `RingBuffer` | `src/stores/poseStore.ts:21` | RSSI 历史数据滑动窗口 |
| `valueToColor` | `src/screens/ZonesScreen/ZoneLegend.tsx:21` | 图例颜色生成 |
| `valueToColor` | `src/screens/ZonesScreen/FloorPlanSvg.tsx:39` | 网格热力图渲染 |
| `validateServerUrl` | `src/screens/SettingsScreen/ServerUrlInput.tsx:18` | 服务器地址输入验证 |
| `formatRssi` | `src/screens/LiveScreen/LiveHUD.tsx:83` | RSSI 值显示格式化 |
| `formatConfidence` | `src/screens/LiveScreen/LiveHUD.tsx:94` | 置信度百分比显示 |

### 4.4 测试执行路径

```
# 测试配置
ui/mobile/jest.config.js          # Jest 配置，使用 jest-expo preset
ui/mobile/jest.setup.ts           # 测试前初始化，mock 原生模块
ui/mobile/jest.setup.pre.js       # 前置 setup 文件

# 测试工具
ui/mobile/src/__tests__/test-utils.tsx  # 提供 renderWithProviders 封装
```

**测试运行命令**：
```bash
cd ui/mobile && npm test        # 运行所有测试
cd ui/mobile && npm test -- --testPathPattern="utils"  # 仅运行 utils 测试
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
测试层
  ├── ringBuffer.test.ts
  │     └── imports: '@/utils/ringBuffer' → src/utils/ringBuffer.ts
  ├── colorMap.test.ts
  │     └── imports: '@/utils/colorMap' → src/utils/colorMap.ts
  └── urlValidator.test.ts
        └── imports: '@/utils/urlValidator' → src/utils/urlValidator.ts

被测层
  ├── ringBuffer.ts (无依赖)
  ├── colorMap.ts (无依赖)
  ├── urlValidator.ts (依赖原生 URL API)
  └── formatters.ts (无依赖)

调用层
  ├── poseStore.ts → RingBuffer
  ├── ZoneLegend.tsx → valueToColor
  ├── FloorPlanSvg.tsx → valueToColor
  ├── ServerUrlInput.tsx → validateServerUrl
  └── LiveHUD.tsx → formatters
```

### 5.2 外部依赖

| 依赖 | 用途 | 类型 |
|------|------|------|
| `URL` (Web API) | URL 解析与验证 | 浏览器/Node 原生 |
| Jest | 测试框架 | devDependency |
| jest-expo | Expo 项目的 Jest 预设 | devDependency |
| @testing-library/react-native | React Native 组件测试工具 | devDependency |

### 5.3 路径别名配置

```json
// ui/mobile/tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

路径别名 `@/utils/xxx` 映射到 `src/utils/xxx`。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### RingBuffer 性能风险

| 风险 | 描述 | 影响 |
|------|------|------|
| `shift()` 线性复杂度 | 每次 `push` 超出容量时触发数组元素搬迁 | 容量 100 时约 100 次操作，可接受；容量 10000 时性能急剧下降 |
| 无容量上限限制 | 构造函数仅检查 > 0，允许极大容量 | 内存溢出风险（尽管移动端场景容量通常很小） |

**建议**：
```typescript
// 添加容量上限警告或限制
const MAX_RECOMMENDED_CAPACITY = 10000;
if (capacity > MAX_RECOMMENDED_CAPACITY) {
  console.warn(`RingBuffer capacity ${capacity} exceeds recommended maximum`);
}
```

#### valueToColor 色盲友好性

| 风险 | 描述 | 影响 |
|------|------|------|
| 红绿渐变 | 约 8% 男性有红绿色盲 | 部分用户难以区分中低强度区域 |

**建议**：提供可选的颜色方案（如 viridis 连续色图）。

#### urlValidator 协议限制

| 风险 | 描述 | 影响 |
|------|------|------|
| 硬编码协议白名单 | 新增协议需修改源码 | 扩展性受限 |

**建议**：
```typescript
// 允许调用方传入自定义协议
export function validateServerUrl(
  url: string, 
  allowedProtocols?: string[]
): UrlValidationResult {
  const protocols = allowedProtocols ?? [...ALLOWED_PROTOCOLS];
  // ...
}
```

### 6.2 测试覆盖缺口

| 模块 | 未测试功能 | 优先级 |
|------|-----------|--------|
| `formatters.ts` | 全部四个格式化函数 | 中 |
| `RingBuffer` | 大规模数据性能测试 | 低 |
| `urlValidator` | 国际化域名 (IDN) 测试 | 低 |

### 6.3 改进建议

#### 1. RingBuffer 优化实现

考虑使用循环数组索引替代 `shift()`：

```typescript
class OptimizedRingBuffer<T> {
  private buffer: T[];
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
      result.push(this.buffer[(this.head + i) % this.capacity]);
    }
    return result;
  }
}
```

**收益**：`push` 操作从均摊 O(1)/最坏 O(n) 变为严格 O(1)。

#### 2. 添加 formatters 测试

```typescript
// 建议新增：src/__tests__/utils/formatters.test.ts
describe('formatRssi', () => {
  it('formats valid number with dBm unit', () => {
    expect(formatRssi(-65.7)).toBe('-66 dBm');
  });
  
  it('returns placeholder for null', () => {
    expect(formatRssi(null)).toBe('-- dBm');
  });
});
```

#### 3. 类型安全增强

```typescript
// 为颜色元组添加 branded type
type RGBColor = [number, number, number] & { __brand: 'RGBColor' };

export function valueToColor(v: number): RGBColor {
  // ...
  return [r, g, b] as RGBColor;
}
```

### 6.4 维护建议

1. **测试并行化**：当前测试无状态依赖，可安全并行执行
2. **快照测试**：对于颜色映射等确定性输出，可考虑添加快照测试
3. **性能基准**：为 RingBuffer 添加大容量操作的性能基准测试

---

## 附录：文件引用速查

| 文件路径 | 类型 | 说明 |
|----------|------|------|
| `ui/mobile/src/__tests__/utils/ringBuffer.test.ts` | 测试 | RingBuffer 单元测试 |
| `ui/mobile/src/__tests__/utils/colorMap.test.ts` | 测试 | valueToColor 单元测试 |
| `ui/mobile/src/__tests__/utils/urlValidator.test.ts` | 测试 | validateServerUrl 单元测试 |
| `ui/mobile/src/utils/ringBuffer.ts` | 源码 | 循环缓冲区实现 |
| `ui/mobile/src/utils/colorMap.ts` | 源码 | 颜色映射函数 |
| `ui/mobile/src/utils/urlValidator.ts` | 源码 | URL 验证函数 |
| `ui/mobile/src/utils/formatters.ts` | 源码 | 数据格式化函数 |
| `ui/mobile/src/stores/poseStore.ts` | 调用方 | 使用 RingBuffer |
| `ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx` | 调用方 | 使用 valueToColor |
| `ui/mobile/src/screens/SettingsScreen/ServerUrlInput.tsx` | 调用方 | 使用 validateServerUrl |
| `ui/mobile/jest.config.js` | 配置 | Jest 测试配置 |
| `ui/mobile/tsconfig.json` | 配置 | TypeScript 路径别名配置 |

---

*研究执行器：kimi*  
*模型：k2p5*  
*生成时间：2026-04-05*
