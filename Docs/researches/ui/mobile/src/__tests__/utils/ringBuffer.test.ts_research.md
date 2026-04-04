# ringBuffer.test.ts 研究文档

## 场景与职责

`ringBuffer.test.ts` 是 `ui/mobile` 项目中针对环形缓冲区数据结构 `RingBuffer<T>` 的单元测试文件。该测试文件属于 WiFi DensePose 移动应用的数据存储测试套件，负责验证固定容量循环缓冲区的正确性。

**业务场景**：
- WiFi CSI 信号历史数据存储（RSSI 历史记录）
- 实时数据流的时间窗口管理
- 传感器数据滑动窗口统计
- 内存受限环境下的数据持久化

**测试职责**：
- 验证环形缓冲区的容量限制行为
- 确保 FIFO（先进先出）淘汰机制正确
- 验证统计功能（max/min）在提供比较器时的行为
- 确保边界条件（空缓冲、单元素）处理正确
- 验证防御式编程（非法容量值抛出错误）

## 功能点目的

### 1. 核心功能验证

#### 构造器测试（constructor）
| 测试用例 | 目的 | 验证点 |
|---------|------|--------|
| creates a buffer with the given capacity | 基本构造 | 创建后为空数组 |
| floors fractional capacity | 容量取整 | 3.9 按 3 处理，超出后淘汰最旧 |
| throws on zero capacity | 零值防护 | 抛出 'capacity must be greater than 0' |
| throws on negative capacity | 负值防护 | 同上 |
| throws on NaN capacity | NaN 防护 | 同上 |
| throws on Infinity capacity | 无穷防护 | 同上 |

#### 数据操作测试（push / toArray / clear）
| 测试用例 | 目的 | 验证点 |
|---------|------|--------|
| adds values in order | 顺序添加 | 按插入顺序返回 |
| evicts oldest when capacity exceeded | 溢出淘汰 | 超容量时移除最早元素 |
| evicts multiple oldest over time | 持续淘汰 | 多次 push 后保留最近的 N 个 |
| toArray returns a copy | 隔离性 | 修改返回数组不影响内部状态 |
| toArray returns empty when buffer empty | 空状态 | 空缓冲区返回 [] |
| clear empties the buffer | 清空功能 | 清空后 toArray 为 [] |

#### 统计功能测试（max / min）
| 测试用例 | 目的 | 验证点 |
|---------|------|--------|
| max returns null on empty | 空缓冲返回 null | 无元素时安全返回 |
| max throws without comparator | 比较器必需 | 未提供比较器时抛出错误 |
| max returns the maximum value | 最大值计算 | 正确找出最大值 |
| min returns null on empty | 空缓冲返回 null | 同 max |
| min throws without comparator | 比较器必需 | 同 max |
| min returns the minimum value | 最小值计算 | 正确找出最小值 |

### 2. 设计意图

**泛型设计**：`RingBuffer<T>` 支持任意类型，通过可选的比较器函数实现类型无关的存储和类型相关的统计。

**延迟计算策略**：max/min 在访问时实时计算（O(n)），而非维护堆结构（O(log n) 插入，O(1) 查询）。适用于：
- 查询频率远低于插入频率的场景
- 数据量小（如 60 个 RSSI 值）的场景
- 简化实现，减少 bug 风险

## 具体技术实现

### 被测类实现（ringBuffer.ts）

```typescript
export class RingBuffer<T> {
  private readonly capacity: number;
  private readonly compare?: (a: T, b: T) => number;
  private readonly values: T[] = [];

  constructor(capacity: number, compare?: (a: T, b: T) => number) {
    if (!Number.isFinite(capacity) || capacity <= 0) {
      throw new Error('RingBuffer capacity must be greater than 0');
    }
    this.capacity = Math.floor(capacity);  // 向下取整
    this.compare = compare;
  }

  push(v: T): void {
    this.values.push(v);
    if (this.values.length > this.capacity) {
      this.values.shift();  // O(n) 操作，移除首个元素
    }
  }

  toArray(): T[] {
    return [...this.values];  // 浅拷贝，隔离内部状态
  }

  clear(): void {
    this.values.length = 0;  // 高效清空数组
  }

  get max(): T | null {
    if (this.values.length === 0) return null;
    if (!this.compare) throw new Error('Comparator required for max()');
    return this.values.reduce((acc, value) => 
      this.compare!(value, acc) > 0 ? value : acc, this.values[0]
    );
  }

  get min(): T | null {
    if (this.values.length === 0) return null;
    if (!this.compare) throw new Error('Comparator required for min()');
    return this.values.reduce((acc, value) => 
      this.compare!(value, acc) < 0 ? value : acc, this.values[0]
    );
  }
}
```

### 关键数据结构

```
+--------------------------------------------------+
|                   RingBuffer<T>                   |
+--------------------------------------------------+
| - capacity: number      // 最大容量（取整后）      |
| - compare?: (a,b)=>number  // 可选比较器          |
| - values: T[]           // 内部存储数组            |
+--------------------------------------------------+
| + constructor(capacity, compare?)                |
| + push(v: T): void                               |
| + toArray(): T[]                                 |
| + clear(): void                                  |
| + get max(): T | null                            |
| + get min(): T | null                            |
+--------------------------------------------------+
```

### 算法复杂度分析

| 操作 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| constructor | O(1) | O(1) | 仅初始化参数 |
| push | O(n) 最坏情况 | O(n) | shift() 导致数组重排 |
| toArray | O(n) | O(n) | 创建新数组 |
| clear | O(1) | O(1) | 仅重置 length |
| max/min | O(n) | O(1) | 遍历计算 |

**注意**：当前 `push` 使用 `shift()` 实现 FIFO，在 JavaScript 数组中这是 O(n) 操作。对于大容量缓冲区，建议使用环形索引替代：

```typescript
// 优化方案：使用头尾指针
private head = 0;
private tail = 0;
private count = 0;

push(v: T): void {
  this.values[this.tail] = v;
  this.tail = (this.tail + 1) % this.capacity;
  if (this.count < this.capacity) {
    this.count++;
  } else {
    this.head = (this.head + 1) % this.capacity;
  }
}
```

## 关键代码路径与文件引用

### 测试文件
```
ui/mobile/src/__tests__/utils/ringBuffer.test.ts
```

### 被测实现
```
ui/mobile/src/utils/ringBuffer.ts
```

### 调用方（生产代码）

**poseStore.ts** - Zustand 状态管理
```typescript
import { create } from 'zustand';
import { RingBuffer } from '@/utils/ringBuffer';

const MAX_RSSI_HISTORY = 60;  // 60 帧 RSSI 历史
const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);

export const usePoseStore = create<PoseState>((set) => ({
  // ...
  handleFrame: (frame: SensingFrame) => {
    if (typeof frame.features?.mean_rssi === 'number') {
      rssiHistory.push(frame.features.mean_rssi);  // 添加新值
    }
    set((state) => ({
      // ...
      rssiHistory: rssiHistory.toArray(),  // 同步到 React 状态
    }));
  },
  
  reset: () => {
    rssiHistory.clear();  // 清空历史
    // ...
  },
}));
```

**使用场景**：
- 存储最近 60 帧的 WiFi RSSI 信号强度值
- 用于绘制 RSSI 趋势图表
- 通过 `toArray()` 将数据暴露给 React 组件
- 切换连接或重置时调用 `clear()`

## 依赖与外部交互

### 测试依赖
```typescript
import { RingBuffer } from '@/utils/ringBuffer';
```

### 生产依赖
```typescript
// poseStore.ts
import { RingBuffer } from '@/utils/ringBuffer';
import type { SensingFrame } from '@/types/sensing';
```

### 类型定义
```typescript
// types/sensing.ts
export interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  spectral_entropy: number;
  // ...
}

export interface SensingFrame {
  timestamp?: number;
  features: FeatureSet;
  classification: Classification;
  signal_field: SignalField;
  // ...
}
```

### 无外部运行时依赖
- **纯 TypeScript 类**：不依赖 React Native API
- **无网络 I/O**：纯内存操作
- **无持久化**：数据仅存在于内存，应用重启丢失

## 风险、边界与改进建议

### 当前风险

1. **性能瓶颈：shift() 操作**
   ```typescript
   // 当前实现
   if (this.values.length > this.capacity) {
     this.values.shift();  // O(n) - 数组重排
   }
   ```
   - 当容量为 60，每秒 30 帧时，每秒执行 30 次 O(60) 操作
   - 可接受，但容量增大时性能线性下降
   - 1000 容量时，每次 push 需移动 999 个元素

2. **单例模式风险**
   ```typescript
   // poseStore.ts 中模块级单例
   const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);
   ```
   - 全局状态，测试间可能互相影响
   - 需要 `clear()` 在每个测试后清理

3. **浅拷贝陷阱**
   ```typescript
   toArray(): T[] {
     return [...this.values];  // 浅拷贝
   }
   ```
   - 对于对象类型，外部修改会影响内部数据
   - 示例：
     ```typescript
     const buf = new RingBuffer<{x: number}>(5);
     buf.push({x: 1});
     const arr = buf.toArray();
     arr[0].x = 999;  // 也修改了缓冲区内部数据！
     ```

4. **比较器类型安全**
   - 运行时检查比较器存在性，但无法在编译期强制
   - 对复杂对象忘记传比较器会导致运行时错误

### 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|---------|---------|
| 并发 push | 非线程安全 | React Native 单线程，无并发问题 |
| 在迭代时修改 | 未定义行为 | 无内置保护 |
| 存储大对象 | 内存持续增长 | 旧对象引用直到被 shift 移除 |
| 比较器返回 NaN | reduce 结果不确定 | 未验证比较器返回值 |

### 改进建议

1. **性能优化：环形索引实现**
   ```typescript
   export class RingBuffer<T> {
     private readonly values: T[];
     private head = 0;
     private count = 0;
     
     push(v: T): void {
       const idx = (this.head + this.count) % this.capacity;
       this.values[idx] = v;
       if (this.count < this.capacity) {
         this.count++;
       } else {
         this.head = (this.head + 1) % this.capacity;
       }
     }
     
     toArray(): T[] {
       const result: T[] = [];
       for (let i = 0; i < this.count; i++) {
         result.push(this.values[(this.head + i) % this.capacity]);
       }
       return result;
     }
   }
   ```
   - push: O(1)
   - toArray: O(n)（不可避免）

2. **深拷贝选项**
   ```typescript
   toArray(deep = false): T[] {
     const arr = [...this.values];
     return deep ? JSON.parse(JSON.stringify(arr)) : arr;
   }
   ```

3. **迭代器支持**
   ```typescript
   *[Symbol.iterator](): Iterator<T> {
     for (let i = 0; i < this.count; i++) {
       yield this.values[(this.head + i) % this.capacity];
     }
   }
   ```

4. **增强统计功能**
   ```typescript
   get average(): number {
     if (this.count === 0) return 0;
     if (typeof this.values[0] !== 'number') {
       throw new Error('average() requires numeric buffer');
     }
     return this.values.reduce((a, b) => a + (b as number), 0) / this.count;
   }
   ```

5. **测试增强**
   ```typescript
   // 添加模糊测试
   it('maintains size invariant under random operations', () => {
     const buf = new RingBuffer<number>(5);
     for (let i = 0; i < 1000; i++) {
       buf.push(Math.random());
       expect(buf.toArray().length).toBeLessThanOrEqual(5);
     }
   });
   
   // 测试对象类型
   it('handles object types correctly', () => {
     interface Item { id: number; score: number }
     const buf = new RingBuffer<Item>(3, (a, b) => a.score - b.score);
     buf.push({ id: 1, score: 10 });
     buf.push({ id: 2, score: 30 });
     buf.push({ id: 3, score: 20 });
     expect(buf.max).toEqual({ id: 2, score: 30 });
     expect(buf.min).toEqual({ id: 1, score: 10 });
   });
   ```

6. **TypeScript 严格类型**
   ```typescript
   // 分离有/无比较器的类型
   type RingBufferWithCompare<T> = RingBuffer<T> & { max: T; min: T };
   
   export function createRingBuffer<T>(
     capacity: number
   ): RingBuffer<T>;
   export function createRingBuffer<T>(
     capacity: number,
     compare: (a: T, b: T) => number
   ): RingBufferWithCompare<T>;
   ```
