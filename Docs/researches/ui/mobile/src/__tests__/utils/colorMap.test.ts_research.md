# colorMap.test.ts 研究文档

## 场景与职责

`colorMap.test.ts` 是 `ui/mobile` 项目中针对颜色映射工具函数 `valueToColor` 的单元测试文件。该测试文件属于 WiFi DensePose 移动应用的数据可视化测试套件，负责验证数值到 RGB 颜色渐变的正确性。

**业务场景**：
- WiFi CSI（Channel State Information）信号强度热力图可视化
- 区域活跃度（Zones）的颜色编码展示
- 3D Gaussian Splat 渲染中的信号场颜色映射
- 人体存在检测的可视化反馈

**测试职责**：
- 验证数值到颜色的映射算法正确性
- 确保边界值处理（clamping）行为符合预期
- 保证颜色插值在渐变过程中的平滑性
- 确认返回值格式为标准化的 RGB 三元组

## 功能点目的

### 1. 核心功能验证
测试覆盖 `valueToColor` 函数的核心能力：

| 测试用例 | 目的 | 验证点 |
|---------|------|--------|
| returns blue at 0 | 验证起始颜色 | 输入 0 输出纯蓝色 [0, 0, 1] |
| returns green at 0.5 | 验证中间颜色 | 输入 0.5 输出纯绿色 [0, 1, 0] |
| returns red at 1 | 验证结束颜色 | 输入 1 输出纯红色 [1, 0, 0] |
| clamps values below 0 | 验证下界截断 | 负值按 0 处理 |
| clamps values above 1 | 验证上界截断 | 大于 1 按 1 处理 |
| interpolates between blue and green for 0.25 | 验证第一段插值 | 0.25 处为蓝绿中间色 |
| interpolates between green and red for 0.75 | 验证第二段插值 | 0.75 处为绿红中间色 |
| returns a 3-element tuple | 验证返回格式 | 始终返回 [r, g, b] 三元组 |
| all channels in [0, 1] range | 验证值域安全 | 所有通道值在 0-1 范围内 |

### 2. 渐变语义
- **蓝色（0）**：表示低信号/安静状态
- **青色（0.25）**：低-中过渡
- **绿色（0.5）**：中等信号/正常状态
- **黄色（0.75）**：中-高过渡
- **红色（1）**：高信号/活跃状态

## 具体技术实现

### 被测函数实现（colorMap.ts）

```typescript
export function valueToColor(v: number): [number, number, number] {
  const clamped = Math.max(0, Math.min(1, v));  // 边界截断

  let r: number;
  let g: number;
  let b: number;

  if (clamped < 0.5) {
    // 第一段：蓝色 -> 绿色（0 ~ 0.5）
    const t = clamped * 2;  // 映射到 0-1
    r = 0;
    g = t;                  // 绿色从 0 增加到 1
    b = 1 - t;              // 蓝色从 1 减少到 0
  } else {
    // 第二段：绿色 -> 红色（0.5 ~ 1）
    const t = (clamped - 0.5) * 2;  // 映射到 0-1
    r = t;                  // 红色从 0 增加到 1
    g = 1 - t;              // 绿色从 1 减少到 0
    b = 0;
  }

  return [r, g, b];
}
```

### 关键算法流程

```
输入值 v
    |
    v
[边界截断] --> clamped ∈ [0, 1]
    |
    +-- clamped < 0.5 --+-- clamped >= 0.5 --+
    |                   |                    |
    v                   v                    v
  t = v * 2        t = (v-0.5)*2
  r = 0            r = t
  g = t            g = 1-t
  b = 1-t          b = 0
    |                   |                    |
    +-------------------+--------------------+
                        |
                        v
              返回 [r, g, b]
```

### 测试技术细节

**使用 Jest 测试框架**：
- `toBe()`：精确相等比较（用于 0 和 1 的整数验证）
- `toBeCloseTo()`：近似相等比较（用于浮点数插值验证，默认 2 位小数精度）
- `toHaveLength()`：数组长度验证
- `toBeGreaterThanOrEqual()` / `toBeLessThanOrEqual()`：范围验证

**边界值测试策略**：
- 典型值：0, 0.25, 0.5, 0.75, 1
- 边界外值：-0.5, -1, 1.5, 2
- 步进值：0.1, 0.9

## 关键代码路径与文件引用

### 测试文件
```
ui/mobile/src/__tests__/utils/colorMap.test.ts
```

### 被测实现
```
ui/mobile/src/utils/colorMap.ts
```

### 调用方（生产代码）

1. **ZoneLegend.tsx** - 区域图例组件
   ```typescript
   import { valueToColor } from '@/utils/colorMap';
   
   function colorToRgba(value: number): string {
     const [r, g, b] = valueToColor(value);
     return `rgba(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)}, 1)`;
   }
   ```
   - 用途：将 0-1 数值转换为 CSS rgba 颜色字符串
   - 映射：0-255 整数 RGB 值

2. **FloorPlanSvg.tsx** - 楼层平面图 SVG 渲染
   ```typescript
   const colorToRgba = (value: number): string => {
     const [r, g, b] = valueToColor(clamp01(value));
     return `rgba(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)}, 1)`;
   };
   ```
   - 用途：20x20 网格热力图单元格着色
   - 配合 React Native Reanimated 实现动画效果

3. **gaussian-splats.html** - 3D WebView 渲染
   ```javascript
   function valueToColor(v) {
     const clamped = Math.max(0, Math.min(1, v));
     // ... 相同算法实现
     return [r, g, b];
   }
   ```
   - 用途：Three.js 点云颜色属性更新
   - 直接操作 Float32Array 颜色缓冲区

## 依赖与外部交互

### 测试依赖
```typescript
import { valueToColor } from '@/utils/colorMap';
```

### Jest 配置
```javascript
// jest.config.js
module.exports = {
  preset: 'jest-expo',
  setupFiles: ['<rootDir>/jest.setup.pre.js'],
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  transformIgnorePatterns: [
    'node_modules/(?!(expo|expo-.+|react-native|...)/)',
  ],
};
```

### TypeScript 路径映射
```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

### 运行时依赖
- **无外部运行时依赖**：纯数学计算函数
- **无副作用**：纯函数，输入确定则输出确定
- **无 I/O 操作**：不依赖 DOM、网络或存储

## 风险、边界与改进建议

### 当前风险

1. **重复实现风险**
   - `valueToColor` 在 TypeScript 和 HTML 内联 JavaScript 中各有一份实现
   - 位置：`ui/mobile/src/utils/colorMap.ts` 和 `ui/mobile/src/assets/webview/gaussian-splats.html`
   - 风险：算法修改时需要同步更新两处，容易遗漏

2. **精度损失风险**
   - 测试使用 `toBeCloseTo()` 默认 2 位小数精度
   - 实际返回值是 JavaScript 浮点数，可能存在微小精度误差
   - 在颜色敏感场景下（如医疗可视化）可能产生可见差异

3. **颜色空间局限**
   - 当前使用简单的线性 RGB 插值
   - 未考虑人眼感知的非线性（sRGB gamma 校正）
   - 在中间色调（青色、黄色）的感知亮度不均匀

### 边界情况

| 输入 | 当前行为 | 潜在问题 |
|------|---------|---------|
| `NaN` | 经 `Math.min/max` 后变为 0 | 可能掩盖数据错误 |
| `Infinity` | 经 `Math.min` 后变为 1 | 可能掩盖数据错误 |
| `-Infinity` | 经 `Math.max` 后变为 0 | 可能掩盖数据错误 |
| 非数值类型 | TypeScript 编译期报错 | 运行时无保护 |

### 改进建议

1. **统一实现**
   ```typescript
   // 建议：通过 WebView 消息传递共享颜色数据
   // 或构建时注入共享代码
   ```

2. **增强类型安全**
   ```typescript
   export function valueToColor(v: number): [number, number, number] {
     if (!Number.isFinite(v)) {
       throw new TypeError('valueToColor: input must be a finite number');
     }
     // ...
   }
   ```

3. **添加颜色空间支持**
   ```typescript
   // 可选：支持 HSL/HSV 等感知均匀的颜色空间
   export function valueToColorHSL(v: number): [number, number, number] {
     // 实现 HSL 插值，再转换为 RGB
   }
   ```

4. **测试增强**
   ```typescript
   // 添加模糊测试
   it('handles random values in [0, 1]', () => {
     for (let i = 0; i < 100; i++) {
       const v = Math.random();
       const [r, g, b] = valueToColor(v);
       expect(r + g + b).toBeGreaterThanOrEqual(0);
       expect(r + g + b).toBeLessThanOrEqual(2); // 最大和为 2（绿色）
     }
   });
   ```

5. **性能优化**
   - 对于高频调用场景（如 60fps 动画），可预计算查找表（LUT）
   - 256 级 LUT 可将计算开销降至 O(1) 查表操作
