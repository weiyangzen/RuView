# formatters.ts 研究文档

## 场景与职责

`formatters.ts` 是 WiFi-DensePose 移动端 UI 的数据格式化工具模块，负责将原始传感器数据转换为人类可读的字符串表示。该模块在实时数据显示、HUD（抬头显示）组件中发挥核心作用，确保数据展示的格式一致性和可读性。

主要应用场景：
- **LiveHUD 组件**：实时显示 RSSI 信号强度、置信度百分比、运行时间等关键指标
- **调试面板**：格式化显示传感器原始数据
- **数据导出**：为日志和报告提供统一格式

## 功能点目的

### `formatRssi(v: number | null | undefined): string`

将 RSSI（接收信号强度指示）值格式化为带单位的字符串。

- **有效值**：四舍五入为整数，附加 " dBm" 单位
- **无效值**：返回 "-- dBm" 占位符

### `formatBpm(v: number | null | undefined): string`

将心率/呼吸率（BPM，每分钟节拍数）格式化为带单位的字符串。

- **有效值**：四舍五入为整数，附加 " BPM" 单位
- **无效值**：返回 "--" 占位符

### `formatConfidence(v: number | null | undefined): string`

将置信度值格式化为百分比字符串，支持多种输入格式。

- **>1 的值**：假设为 0-100 范围，除以 100 归一化
- **≤1 的值**：假设为 0-1 范围，直接使用
- **有效值**：钳制到 [0, 1] 后转换为百分比
- **无效值**：返回 "--" 占位符

### `formatUptime(ms: number | null | undefined): string`

将运行时间（毫秒）格式化为 `HH:MM:SS` 时间字符串。

- **有效值**：转换为小时:分钟:秒格式，零填充
- **无效值/负数**：返回 "--:--:--" 占位符

## 具体技术实现

### 核心算法

```typescript
// RSSI 格式化
export function formatRssi(v: number | null | undefined): string {
  if (typeof v !== 'number' || !Number.isFinite(v)) {
    return '-- dBm';
  }
  return `${Math.round(v)} dBm`;
}

// BPM 格式化
export function formatBpm(v: number | null | undefined): string {
  if (typeof v !== 'number' || !Number.isFinite(v)) {
    return '--';
  }
  return `${Math.round(v)} BPM`;
}

// 置信度格式化（支持 0-1 和 0-100 两种输入）
export function formatConfidence(v: number | null | undefined): string {
  if (typeof v !== 'number' || !Number.isFinite(v)) {
    return '--';
  }
  const normalized = v > 1 ? v / 100 : v;  // 自动检测输入范围
  return `${Math.round(Math.max(0, Math.min(1, normalized)) * 100)}%`;
}

// 运行时间格式化
export function formatUptime(ms: number | null | undefined): string {
  if (typeof ms !== 'number' || !Number.isFinite(ms) || ms < 0) {
    return '--:--:--';
  }

  const totalSeconds = Math.floor(ms / 1000);
  const hours = Math.floor(totalSeconds / 3600);
  const minutes = Math.floor((totalSeconds % 3600) / 60);
  const seconds = totalSeconds % 60;

  return `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
}
```

### 实现特点

1. **防御式编程**：所有函数都检查 `typeof v !== 'number' || !Number.isFinite(v)`，处理 null/undefined/NaN/Infinity
2. **智能归一化**：`formatConfidence` 自动检测输入范围（0-1 或 0-100），提高兼容性
3. **边界钳制**：置信度使用 `Math.max(0, Math.min(1, normalized))` 确保输出在有效范围
4. **零填充**：`formatUptime` 使用 `String.padStart(2, '0')` 确保时间格式统一

## 关键代码路径与文件引用

### 实现文件
- `/home/sansha/Github/RuView/ui/mobile/src/utils/formatters.ts` - 核心实现（34 行）

### 调用方
- `/home/sansha/Github/RuView/ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` - 实时 HUD 显示
  - `formatRssi(rssi)` - 显示信号强度
  - `formatConfidence(confidence)` - 显示检测置信度

### 类型定义
- `/home/sansha/Github/RuView/ui/mobile/src/types/sensing.ts` - 传感器数据类型定义
  - `FeatureSet` 接口包含 `mean_rssi` 字段
  - `Classification` 接口包含 `confidence` 字段

### 测试覆盖

当前项目未为 `formatters.ts` 提供独立测试文件，测试通过调用方组件（如 LiveHUD）的集成测试间接覆盖。

## 依赖与外部交互

### 无外部依赖

该模块为纯工具函数，不依赖任何外部库或模块。

### 调用关系

```
formatters.ts
├── LiveHUD.tsx (import { formatConfidence, formatRssi } from '@/utils/formatters')
│   ├── formatRssi(rssi) - 第 83 行
│   └── formatConfidence(confidence) - 第 94 行
└── (formatBpm 和 formatUptime 当前未被使用)
```

### 数据流

```
sensing.ts:FeatureSet.mean_rssi → poseStore.ts → LiveHUD.tsx → formatRssi() → "-45 dBm"
sensing.ts:Classification.confidence → poseStore.ts → LiveHUD.tsx → formatConfidence() → "87%"
```

## 风险、边界与改进建议

### 当前风险

1. **formatBpm 和 formatUptime 未使用**：代码存在但未在项目中引用，可能是遗留代码或预留功能
2. **置信度自动检测的歧义**：值为 0.5 时无法区分是 50% 还是 0.5%，虽然结果相同但语义模糊
3. **负数 RSSI 显示**：RSSI 通常为负数（如 -45 dBm），但格式化后直接显示，可能让用户困惑
4. **无本地化支持**：单位字符串（dBm, BPM）硬编码为英文

### 边界情况

| 函数 | 输入 | 输出 | 预期行为 |
|------|------|------|----------|
| formatRssi | `null` | "-- dBm" | ✅ 优雅降级 |
| formatRssi | `undefined` | "-- dBm" | ✅ 优雅降级 |
| formatRssi | `NaN` | "-- dBm" | ✅ 优雅降级 |
| formatRssi | `-45.7` | "-46 dBm" | ✅ 四舍五入 |
| formatConfidence | `0.85` | "85%" | ✅ 0-1 范围 |
| formatConfidence | `85` | "85%" | ✅ 0-100 范围 |
| formatConfidence | `1.5` | "100%" | ✅ 钳制上限 |
| formatConfidence | `-0.5` | "0%" | ✅ 钳制下限 |
| formatUptime | `3661000` | "01:01:01" | ✅ 正确转换 |
| formatUptime | `86399999` | "23:59:59" | ⚠️ 超过 24 小时不显示天数 |
| formatUptime | `-1000` | "--:--:--" | ✅ 拒绝负数 |

### 改进建议

1. **添加 formatBpm 和 formatUptime 的使用或移除**：
   - 检查是否有计划使用生命体征数据（VitalsData）
   - 如无计划，考虑移除未使用代码以减少维护负担

2. **增强 formatUptime**：
```typescript
export function formatUptime(ms: number | null | undefined): string {
  if (typeof ms !== 'number' || !Number.isFinite(ms) || ms < 0) {
    return '--:--:--';
  }

  const totalSeconds = Math.floor(ms / 1000);
  const days = Math.floor(totalSeconds / 86400);
  const hours = Math.floor((totalSeconds % 86400) / 3600);
  const minutes = Math.floor((totalSeconds % 3600) / 60);
  const seconds = totalSeconds % 60;

  if (days > 0) {
    return `${days}d ${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
  }
  return `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
}
```

3. **添加单元测试**：
```typescript
// __tests__/utils/formatters.test.ts
import { formatRssi, formatBpm, formatConfidence, formatUptime } from '@/utils/formatters';

describe('formatRssi', () => {
  it('formats valid RSSI', () => {
    expect(formatRssi(-45.7)).toBe('-46 dBm');
  });
  it('returns placeholder for null', () => {
    expect(formatRssi(null)).toBe('-- dBm');
  });
});
// ... 其他测试
```

4. **考虑添加本地化支持**：
```typescript
// 使用 i18n 框架
export function formatRssi(v: number | null | undefined, t = defaultTranslator): string {
  if (typeof v !== 'number' || !Number.isFinite(v)) {
    return t('rssi.placeholder');
  }
  return `${Math.round(v)} ${t('rssi.unit')}`;
}
```

5. **添加更多格式化函数**：
   - `formatMotionLevel` - 格式化运动级别（absent/present_still/active）
   - `formatPersonCount` - 格式化人数（单复数处理）
   - `formatBytes` - 格式化数据大小（如有需要）
