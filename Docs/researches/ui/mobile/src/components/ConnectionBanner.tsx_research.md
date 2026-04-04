# ConnectionBanner.tsx 深度研究

## 场景与职责

**ConnectionBanner** 是 WiFi-DensePose 移动应用中的一个核心状态指示组件，用于在屏幕顶部显示实时数据流的连接状态。该组件在以下场景中使用：

1. **ZonesScreen** (`ui/mobile/src/screens/ZonesScreen/index.tsx`): 显示信号场区域的连接状态
2. **VitalsScreen** (`ui/mobile/src/screens/VitalsScreen/index.tsx`): 显示生命体征监测的连接状态
3. **MATScreen** (`ui/mobile/src/screens/MATScreen/index.tsx`): 显示灾害救援场景下的连接状态

组件以绝对定位的横幅形式展示，覆盖在屏幕内容之上，提供即时的视觉反馈，让用户了解当前数据流是实时直播、模拟数据还是已断开连接。

## 功能点目的

### 1. 状态可视化
- **LIVE STREAM** (绿色): 表示与后端服务器的实时WebSocket连接正常，正在接收真实数据
- **SIMULATED DATA** (橙色): 表示当前显示的是模拟/测试数据，非真实传感器数据
- **DISCONNECTED** (红色): 表示连接已断开，无法接收数据

### 2. 色彩编码系统
组件使用一套精心设计的色彩系统来传达状态：
- 背景色和文字色根据状态动态变化
- 底部边框使用文字色增强视觉层次
- 色彩值采用高对比度设计，确保在各种光照条件下可读

### 3. 响应式布局
- 绝对定位在屏幕顶部 (`top: 0`)
- 全宽显示 (`left: 0, right: 0`)
- 高z-index (100) 确保覆盖其他内容

## 具体技术实现

### 关键数据结构与类型

```typescript
// 连接状态类型定义
type ConnectionState = 'connected' | 'simulated' | 'disconnected';

// 组件属性接口
type ConnectionBannerProps = {
  status: ConnectionState;
};

// 状态解析结果结构
interface ResolvedState {
  label: string;           // 显示文本
  backgroundColor: string; // 背景色
  textColor: string;       // 文字色
}
```

### 状态解析逻辑

```typescript
const resolveState = (status: ConnectionState): ResolvedState => {
  if (status === 'connected') {
    return {
      label: 'LIVE STREAM',
      backgroundColor: '#0F6B2A',  // 深绿色
      textColor: '#E2FFEA',        // 浅绿色
    };
  }

  if (status === 'disconnected') {
    return {
      label: 'DISCONNECTED',
      backgroundColor: '#8A1E2A',  // 深红色
      textColor: '#FFE3E7',        // 浅红色
    };
  }

  // 默认 simulated 状态
  return {
    label: 'SIMULATED DATA',
    backgroundColor: '#9A5F0C',  // 深橙色
    textColor: '#FFF3E1',        // 浅橙色
  };
};
```

### 样式系统

```typescript
const styles = StyleSheet.create({
  banner: {
    position: 'absolute',
    left: 0,
    right: 0,
    top: 0,
    zIndex: 100,
    paddingVertical: 6,
    borderBottomWidth: 2,
    alignItems: 'center',
    justifyContent: 'center',
  },
  text: {
    letterSpacing: 2,  // 大写字母间距增强可读性
    fontWeight: '700', // 粗体强调
  },
});
```

### 组件渲染流程

1. 接收 `status` 属性
2. 调用 `resolveState` 获取对应状态的样式配置
3. 使用 `ThemedText` 组件渲染标签文本（preset="labelMd"）
4. 应用动态背景色和边框色

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/ConnectionBanner.tsx`

### 依赖文件
- **ThemedText**: `ui/mobile/src/components/ThemedText.tsx` - 提供主题化的文本渲染

### 调用方文件
| 文件路径 | 使用场景 | 状态映射逻辑 |
|---------|---------|-------------|
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | 区域热力图页面 | `connecting` → `disconnected` |
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | 生命体征页面 | 直接映射三种状态 |
| `ui/mobile/src/screens/MATScreen/index.tsx` | 灾害救援页面 | `connecting` → `disconnected` |

### 测试文件
- **单元测试**: `ui/mobile/src/__tests__/components/ConnectionBanner.test.tsx`
  - 测试三种状态的文本渲染
  - 测试组件挂载/卸载稳定性

## 依赖与外部交互

### 内部依赖
```typescript
import { StyleSheet, View } from 'react-native';
import { ThemedText } from './ThemedText';
```

### 外部状态来源
组件本身不管理状态，完全依赖父组件传递的 `status` 属性。状态来源包括：

1. **poseStore** (`ui/mobile/src/stores/poseStore`): 全局连接状态管理
2. **usePoseStream** (`ui/mobile/src/hooks/usePoseStream`): WebSocket连接钩子

### 状态映射模式
在调用方中常见的状态映射模式：
```typescript
const resolveBannerState = (status: ConnectionStatus): 'connected' | 'simulated' | 'disconnected' => {
  if (status === 'connecting') {
    return 'disconnected';  // 连接中视为断开
  }
  return status;
};
```

## 风险、边界与改进建议

### 当前风险

1. **硬编码色彩值**
   - 色彩值直接硬编码在组件中，未使用主题系统
   - 风险：主题切换时无法自动适配
   - 建议：迁移到 `colors.ts` 主题配置

2. **状态类型不完全匹配**
   - 全局 `ConnectionStatus` 包含 `'connecting'` 状态
   - 组件只接受三种状态，需要调用方进行映射
   - 风险：类型转换可能引入错误

3. **绝对定位层级问题**
   - zIndex 固定为 100
   - 风险：在复杂页面层级中可能被其他高z-index元素覆盖

### 边界情况

1. **空状态处理**
   - 组件假设 `status` 始终有值
   - 如果传递 `undefined` 会回退到 `simulated` 状态（由于默认返回值）

2. **频繁状态切换**
   - 组件在每次渲染时重新计算样式
   - 高频状态切换可能导致不必要的重渲染

### 改进建议

1. **主题系统集成**
```typescript
// 建议：将色彩配置迁移到主题
const bannerColors: Record<ConnectionState, BannerColors> = {
  connected: {
    background: colors.connectedBg,
    text: colors.connectedText,
  },
  // ...
};
```

2. **动画过渡效果**
   - 添加背景色和文字的颜色过渡动画
   - 使用 `react-native-reanimated` 实现平滑状态切换

3. **无障碍支持**
   - 添加 `accessibilityRole="header"`
   - 添加 `accessibilityLabel` 描述当前连接状态
   - 支持屏幕阅读器播报状态变化

4. **性能优化**
   - 使用 `React.memo` 包裹组件，避免不必要的重渲染
   - 状态解析结果可缓存

5. **扩展性改进**
   - 支持自定义文本（国际化准备）
   - 支持添加点击回调（如点击横幅重连）
   - 支持自定义高度和padding
