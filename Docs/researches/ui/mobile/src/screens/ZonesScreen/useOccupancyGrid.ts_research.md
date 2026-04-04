# useOccupancyGrid.ts 研究文档

## 场景与职责

`useOccupancyGrid.ts` 是 RuView 移动端应用中 ZonesScreen 的核心数据转换 hook，负责将原始的 WiFi CSI 信号场数据（SignalField）和分类数据（Classification）转换为热力图可视化所需的格式。它是连接底层数据层（poseStore）与展示层（FloorPlanSvg）的关键桥梁。

### 核心职责
1. **信号场数据规范化**：将原始信号值转换为 0-1 范围的 400 元素数组
2. **人员位置提取**：从分类数据中解析人员坐标
3. **数据安全防护**：处理缺失、异常、越界数据
4. **性能优化**：使用 useMemo 避免不必要的重计算

## 功能点目的

### 1. 网格数据规范化
- **目的**：将后端传来的信号场数据标准化为 20x20 网格
- **输入**：`SignalField.values`（number 数组，长度可能不为 400）
- **输出**：400 个 0-1 范围的 number 数组
- **处理**：
  - 截断或填充至 400 元素
  - NaN/非数字值转为 0
  - 数值限制在 [0, 1] 范围

### 2. 人员位置解析
- **目的**：从分类数据中提取人员坐标用于热力图标记
- **兼容性设计**：支持多种字段名（persons, personPositions, positions）
- **安全防护**：
  - 类型检查（number 验证）
  - 坐标越界限制（0-19）
  - 数量限制（最多 16 人）

### 3. 数据容错
- **目的**：确保即使后端数据异常，UI 仍能正常渲染
- **策略**：
  - 空数据 → 返回零数组/空数组
  - 类型错误 → 静默过滤
  - 越界坐标 → clamp 到有效范围

## 具体技术实现

### 关键数据结构

```typescript
// 网格配置（与 FloorPlanSvg 保持一致）
const GRID_SIZE = 20;
const CELL_COUNT = 400;  // 20 * 20

// 坐标点
type Point = { x: number; y: number };

// Hook 返回类型
interface OccupancyGridResult {
  gridValues: number[];      // 400 个规范化的信号值
  personPositions: Point[];  // 人员位置数组（最多 16 个）
}

// 输入类型（来自 sensing types）
interface SignalField {
  grid_size: [number, number, number];  // [20, 20, 1] 或类似
  values: number[];                     // 原始信号值
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
  // 扩展字段（可能包含人员位置）
  persons?: unknown;
  personPositions?: unknown;
  positions?: unknown;
}
```

### 关键流程

#### 1. 网格值处理流程
```
输入: signalField?.values
  ↓
检查是否存在且有值
  ↓ 否
返回 400 个 0
  ↓ 是
创建 400 元素数组，初始填充 0
  ↓
遍历输入值（最多 400 个）
  ↓
parseNumber: 验证是否为有限数字
  ↓
clamp01: 限制到 [0, 1] 范围
  ↓
存储到对应索引
  ↓
返回规范化数组
```

#### 2. 人员位置解析流程
```
输入: classification (来自 poseStore)
  ↓
readClassificationPositions
  ↓
按优先级尝试字段: persons → personPositions → positions
  ↓
collectPositions: 验证数组并过滤有效点
  ↓
parsePoint: 验证 x, y 为有限数字
  ↓
坐标越界处理: clamp 到 [0, GRID_SIZE-1]
  ↓
数量限制: slice(0, 16)
  ↓
返回人员位置数组
```

### 核心算法

#### 数值解析与防护
```typescript
const clamp01 = (value: number): number => {
  if (Number.isNaN(value)) return 0;
  return Math.max(0, Math.min(1, value));
};

const parseNumber = (value: unknown): number | null => {
  return typeof value === 'number' && Number.isFinite(value) ? value : null;
};

const parsePoint = (value: unknown): Point | null => {
  if (!value || typeof value !== 'object') return null;
  
  const record = value as Record<string, unknown>;
  const x = parseNumber(record.x);
  const y = parseNumber(record.y);
  
  if (x === null || y === null) return null;
  return { x, y };
};
```

#### 多字段兼容解析
```typescript
const readClassificationPositions = (classification: Classification | undefined): Point[] => {
  const source = classification as unknown as Record<string, unknown>;
  
  // 按优先级尝试不同字段名
  return (
    collectPositions(source?.persons) ??
    collectPositions(source?.personPositions) ??
    collectPositions(source?.positions) ??
    []
  );
};
```

#### 坐标边界处理
```typescript
const personPositions = useMemo(() => {
  const positions = readClassificationPositions(classification);
  
  if (positions.length > 0) {
    return positions
      .map(({ x, y }) => ({
        x: Math.max(0, Math.min(GRID_SIZE - 1, x)),  // clamp x
        y: Math.max(0, Math.min(GRID_SIZE - 1, y)),  // clamp y
      }))
      .slice(0, 16);  // 限制数量
  }
  
  return [];
}, [classification]);
```

## 关键代码路径与文件引用

### 内部依赖
| 路径 | 用途 |
|------|------|
| `@/types/sensing` | SignalField, Classification 类型定义 |
| `@/stores/poseStore` | 获取 classification 状态 |

### 调用关系
```
ZonesScreen/index.tsx
  ↓ 调用
useOccupancyGrid(signalField)
  ↓ 内部使用
├── usePoseStore (获取 classification)
├── parseNumber (内部函数)
├── parsePoint (内部函数)
├── collectPositions (内部函数)
└── readClassificationPositions (内部函数)
```

### 被调用方
- `ZonesScreen/index.tsx`：唯一调用方
- 返回值用于渲染 FloorPlanSvg

## 依赖与外部交互

### Zustand Store 集成

```typescript
const classification = usePoseStore((state) => state.classification) as Classification | undefined;
```

**注意**：classification 来自 `SensingFrame.classification`，但可能包含扩展字段（persons, personPositions, positions），这些字段未在基础类型定义中声明，通过类型断言处理。

### 数据转换矩阵

| 输入 | 转换 | 输出 |
|------|------|------|
| signalField.values | 规范化 + clamp | gridValues[400] |
| classification.persons | 解析 + 过滤 + clamp | personPositions[] |
| classification.personPositions | 同上 | personPositions[] |
| classification.positions | 同上 | personPositions[] |

### 与 FloorPlanSvg 的契约

```typescript
// useOccupancyGrid 输出
{ gridValues: number[400], personPositions: Point[] }

// FloorPlanSvg 期望输入
{ gridValues: number[], personPositions: Point[] }
```

**关键约定**：
- gridValues 长度必须为 400（但 FloorPlanSvg 会再次规范化）
- personPositions 坐标应在 [0, 19] 范围内
- 坐标原点 (0, 0) 为左上角

## 风险、边界与改进建议

### 已知风险

1. **类型安全漏洞**
   - `classification` 使用 `as Classification | undefined` 断言
   - 扩展字段（persons 等）使用 `as unknown as Record<string, unknown>`
   - 风险：后端数据结构变化时编译器无法检测

2. **硬编码网格尺寸**
   - GRID_SIZE = 20 硬编码
   - 风险：后端改为其他网格尺寸时产生不匹配
   - 当前处理：FloorPlanSvg 也使用相同硬编码值

3. **人员数量限制无提示**
   - 超过 16 人时静默截断
   - 风险：用户不知道有更多人被检测到

4. **坐标系统假设**
   - 假设后端坐标与前端网格坐标系统一致
   - 风险：坐标系不一致时标记位置错误

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| signalField = null | gridValues = 400 个 0 | 正常 |
| values = [] | gridValues = 400 个 0 | 正常 |
| values 长度 > 400 | 截断前 400 个 | 数据丢失 |
| values 包含 NaN | 转为 0 | 合理 |
| values 包含 Infinity | 转为 0 (parseNumber 过滤) | 合理 |
| classification = null | personPositions = [] | 正常 |
| persons 不是数组 | 返回 [] | 安全 |
| x/y 不是数字 | 该点被过滤 | 安全 |
| x/y < 0 | clamp 到 0 | 安全但可能误导 |
| x/y > 19 | clamp 到 19 | 安全但可能误导 |
| 17 个人员 | 只返回前 16 个 | 静默截断 |

### 改进建议

1. **类型定义完善**
   ```typescript
   // 建议：在 sensing types 中声明扩展字段
   interface Classification {
     // ... 基础字段
     persons?: Array<{ x: number; y: number }>;
     personPositions?: Array<{ x: number; y: number }>;
     positions?: Array<{ x: number; y: number }>;
   }
   ```

2. **动态网格尺寸**
   ```typescript
   // 建议：从 signalField.grid_size 读取
   const GRID_SIZE = signalField?.grid_size?.[0] ?? 20;
   ```

3. **警告机制**
   ```typescript
   // 建议：开发环境数据异常警告
   if (__DEV__) {
     if (positions.length > 16) {
       console.warn(`useOccupancyGrid: ${positions.length} persons detected, showing first 16`);
     }
     if (values.length !== CELL_COUNT) {
       console.warn(`useOccupancyGrid: expected ${CELL_COUNT} values, got ${values.length}`);
     }
   }
   ```

4. **坐标变换配置**
   ```typescript
   // 建议：支持坐标系转换
   interface CoordinateTransform {
     scaleX: number;
     scaleY: number;
     offsetX: number;
     offsetY: number;
   }
   ```

5. **错误边界**
   ```typescript
   // 建议：添加 try-catch 防止 hook 崩溃
   try {
     // 数据处理逻辑
   } catch (error) {
     console.error('useOccupancyGrid error:', error);
     return { gridValues: new Array(CELL_COUNT).fill(0), personPositions: [] };
   }
   ```

6. **性能优化**
   ```typescript
   // 建议：深度比较避免不必要的重计算
   import { isEqual } from 'lodash';
   
   const gridValues = useMemo(() => {
     // ...
   }, [JSON.stringify(signalField?.values)]);  // 或使用 deep compare hook
   ```

### 相关测试

**测试覆盖**：无直接测试文件

**建议测试用例**：
```typescript
describe('useOccupancyGrid', () => {
  it('returns zeros when signalField is null', () => {});
  it('normalizes values to 0-1 range', () => {});
  it('handles NaN and Infinity values', () => {});
  it('parses persons from classification', () => {});
  it('clamps coordinates to grid bounds', () => {});
  it('limits to 16 persons', () => {});
  it('handles multiple position fields', () => {});
});
```

### 代码质量评估
- **类型安全**：中等，多处类型断言
- **可维护性**：良好，函数职责单一
- **性能**：良好，useMemo 使用恰当
- **可测试性**：良好，纯函数易于测试
- **健壮性**：良好，多层数据防护

### 文件统计
- 源码：109 行
- 导出函数：1 个（useOccupancyGrid）
- 内部函数：5 个（clamp01, parseNumber, parsePoint, collectPositions, readClassificationPositions）
- 复杂度：中等（数据处理逻辑）
