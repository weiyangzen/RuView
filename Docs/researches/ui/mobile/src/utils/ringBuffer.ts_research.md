# ringBuffer.ts 研究文档

## 场景与职责

`ringBuffer.ts` 实现了泛型环形缓冲区（Ring Buffer）数据结构，是 WiFi-DensePose 移动端 UI 的核心数据管理工具。该模块用于高效管理固定大小的历史数据流，在内存受限的移动设备上提供 O(1) 插入和 O(n) 查询性能。

主要应用场景：
- **RSSI 历史记录**：在 `poseStore` 中维护最近 60 个 RSSI 值的历史记录，用于趋势分析和图表展示
- **FPS 计算**：在 3D 渲染器中维护帧率样本
- **通用数据流管理**：任何需要滑动窗口数据结构的场景

## 功能点目的

### `RingBuffer<T>` 类

泛型环形缓冲区实现，支持以下核心功能：

| 方法/属性 | 功能 | 时间复杂度 |
|-----------|------|------------|
| `push(v: T)` | 添加元素，超出容量时自动移除最旧元素 | O(1) 摊销 |
| `toArray(): T[]` | 返回缓冲区内容的浅拷贝 | O(n) |
| `clear(): void` | 清空缓冲区 | O(1) |
| `max: T \| null` | 获取最大值（需比较器） | O(n) |
| `min: T \| null` | 获取最小值（需比较器） | O(n) |

### 设计特点

1. **固定容量**：初始化后容量不可变，确保内存使用可预测
2. **FIFO 淘汰**：当缓冲区满时，新元素加入会淘汰最旧的元素
3. **可选比较器**：支持自定义比较逻辑，用于 `max`/`min` 计算
4. **类型安全**：TypeScript 泛型实现，编译时类型检查

## 具体技术实现

### 核心数据结构

```typescript
export class RingBuffer<T> {
  private readonly capacity: number;           // 固定容量
  private readonly compare?: (a: T, b: T) => number;  // 可选比较器
  private readonly values: T[] = [];           // 内部存储数组

  constructor(capacity: number, compare?: (a: T, b: T) => number) {
    if (!Number.isFinite(capacity) || capacity <= 0) {
      throw new Error('RingBuffer capacity must be greater than 0');
    }
    this.capacity = Math.floor(capacity);      // 向下取整
    this.compare = compare;
  }
}
```

### 关键算法

#### 元素添加（push）

```typescript
push(v: T): void {
  this.values.push(v);                         // 添加到末尾
  if (this.values.length > this.capacity) {
    this.values.shift();                       // 超出容量时移除首部
  }
}
```

使用数组的 `push`/`shift` 实现 FIFO，在 JavaScript 引擎中通常经过优化。

#### 极值计算（max/min）

```typescript
get max(): T | null {
  if (this.values.length === 0) {
    return null;
  }
  if (!this.compare) {
    throw new Error('Comparator required for max()');
  }
  return this.values.reduce(
    (acc, value) => (this.compare!(value, acc) > 0 ? value : acc),
    this.values[0]
  );
}
```

使用 `Array.reduce` 线性扫描，每次访问时重新计算，适用于读取频率低于写入频率的场景。

#### 数据导出

```typescript
toArray(): T[] {
  return [...this.values];                     // 展开运算符创建浅拷贝
}

clear(): void {
  this.values.length = 0;                      // 直接修改数组长度清空
}
```

### 内存管理

- 内部使用原生数组存储，无额外内存开销
- `toArray()` 返回浅拷贝，防止外部修改影响内部状态
- 清空操作直接设置 `length = 0`，高效释放引用

## 关键代码路径与文件引用

### 实现文件
- `/home/sansha/Github/RuView/ui/mobile/src/utils/ringBuffer.ts` - 核心实现（48 行）

### 调用方
- `/home/sansha/Github/RuView/ui/mobile/src/stores/poseStore.ts` - RSSI 历史记录管理
  ```typescript
  const MAX_RSSI_HISTORY = 60;
  const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);
  ```

### 测试文件
- `/home/sansha/Github/RuView/ui/mobile/src/__tests__/utils/ringBuffer.test.ts` - 单元测试（147 行）

测试覆盖：
- 构造函数参数验证（容量边界、非数值、无穷大）
- push 操作和 FIFO 淘汰
- toArray 浅拷贝验证
- clear 清空操作
- max/min 计算（空缓冲区、无比较器、正常计算）

### 类型定义
- `/home/sansha/Github/RuView/ui/mobile/src/types/sensing.ts` - 传感器数据类型
  - `FeatureSet` 接口包含 `mean_rssi` 字段

## 依赖与外部交互

### 无外部依赖

该模块为纯数据结构实现，不依赖任何外部库。

### 调用关系

```
ringBuffer.ts
└── poseStore.ts (import { RingBuffer } from '@/utils/ringBuffer')
    ├── new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b) - 第 21 行
    ├── rssiHistory.push(frame.features.mean_rssi) - 第 36 行
    ├── rssiHistory.toArray() - 第 46 行
    └── rssiHistory.clear() - 第 58 行
```

### 数据流

```
WebSocket Frame → poseStore.handleFrame() → RingBuffer.push() → React 组件订阅更新
                                                    ↓
                                           RingBuffer.toArray() → rssiHistory 状态
```

## 风险、边界与改进建议

### 当前风险

1. **极值计算性能**：`max`/`min` 每次访问都进行 O(n) 扫描，对于高频读取场景效率低
2. **无线程安全**：单线程 JavaScript 环境无此问题，但如果在 Web Worker 中使用需注意
3. **数组 shift 性能**：虽然现代 JS 引擎已优化，但大量元素时仍有开销
4. **无持久化**：页面刷新后数据丢失，无法恢复历史记录

### 边界情况

| 场景 | 行为 | 测试覆盖 |
|------|------|----------|
| 容量为 0 | 抛出错误 | ✅ |
| 容量为负数 | 抛出错误 | ✅ |
| 容量为 NaN | 抛出错误 | ✅ |
| 容量为 Infinity | 抛出错误 | ✅ |
| 容量为小数 | 向下取整 | ✅ |
| 空缓冲区 max | 返回 null | ✅ |
| 空缓冲区 min | 返回 null | ✅ |
| 无比较器调用 max | 抛出错误 | ✅ |
| 无比较器调用 min | 抛出错误 | ✅ |
| toArray 修改返回值 | 不影响内部状态 | ✅ |

### 改进建议

1. **优化极值计算**：
   - 维护运行极值，将 `max`/`min` 优化到 O(1)
   - 适用于 RSSI 历史等极值频繁读取的场景

```typescript
export class RingBuffer<T> {
  private _max: T | null = null;
  private _min: T | null = null;

  push(v: T): void {
    this.values.push(v);
    
    // 更新极值
    if (this.compare) {
      if (this._max === null || this.compare(v, this._max) > 0) {
        this._max = v;
      }
      if (this._min === null || this.compare(v, this._min) < 0) {
        this._min = v;
      }
    }
    
    if (this.values.length > this.capacity) {
      const removed = this.values.shift();
      // 如果被移除的是极值，需要重新计算
      if (this.compare && (removed === this._max || removed === this._min)) {
        this._recomputeExtremes();
      }
    }
  }

  get max(): T | null {
    if (!this.compare) throw new Error('Comparator required');
    return this._max;
  }

  private _recomputeExtremes(): void {
    this._max = this.values.reduce((acc, v) => this.compare!(v, acc) > 0 ? v : acc);
    this._min = this.values.reduce((acc, v) => this.compare!(v, acc) < 0 ? v : acc);
  }
}
```

2. **添加更多统计功能**：
```typescript
get average(): number | null {
  if (this.values.length === 0) return null;
  if (typeof this.values[0] !== 'number') {
    throw new Error('Average only supported for numeric types');
  }
  return this.values.reduce((a, b) => (a as number) + (b as number), 0) / this.values.length;
}

get last(): T | null {
  return this.values.length > 0 ? this.values[this.values.length - 1] : null;
}

get first(): T | null {
  return this.values.length > 0 ? this.values[0] : null;
}
```

3. **支持自定义淘汰策略**：
```typescript
type EvictionPolicy = 'fifo' | 'lifo' | 'custom';

export class RingBuffer<T> {
  constructor(
    capacity: number,
    options?: {
      compare?: (a: T, b: T) => number;
      onEvict?: (value: T) => void;  // 淘汰回调
    }
  )
}
```

4. **添加迭代器支持**：
```typescript
*[Symbol.iterator](): Iterator<T> {
  for (const value of this.values) {
    yield value;
  }
}
```

5. **考虑使用 TypedArray**：
   - 对于数值类型（如 RSSI），使用 `Float64Array` 可提高内存效率和性能
   - 需要实现循环索引逻辑替代 `push`/`shift`

```typescript
export class NumericRingBuffer {
  private buffer: Float64Array;
  private head = 0;
  private count = 0;

  push(v: number): void {
    this.buffer[(this.head + this.count) % this.capacity] = v;
    if (this.count < this.capacity) {
      this.count++;
    } else {
      this.head = (this.head + 1) % this.capacity;
    }
  }

  toArray(): number[] {
    const result = new Array(this.count);
    for (let i = 0; i < this.count; i++) {
      result[i] = this.buffer[(this.head + i) % this.capacity];
    }
    return result;
  }
}
```
