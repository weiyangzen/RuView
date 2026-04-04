# StatusDot.tsx 深度研究

## 场景与职责

**StatusDot** 是 WiFi-DensePose 移动应用中的状态指示点组件，以彩色圆点形式展示连接状态。该组件在以下场景中使用：

1. **LiveHUD** (`ui/mobile/src/screens/LiveScreen/LiveHUD.tsx`): 显示实时连接状态
2. **SettingsScreen** (`ui/mobile/src/screens/SettingsScreen/index.tsx`): 可能用于服务器连接状态
3. **通用状态指示**: 任何需要简洁状态标识的场景

组件采用圆形设计，支持四种状态（已连接、模拟、断开、连接中），其中"连接中"状态带有脉冲动画效果。

## 功能点目的

### 1. 状态颜色编码
- **connected** (绿色): 连接正常
- **simulated** (橙色): 模拟数据模式
- **disconnected** (红色): 连接断开
- **connecting** (黄色): 正在连接（带脉冲动画）

### 2. 脉冲动画效果
- "连接中"状态显示缩放和透明度脉冲动画
- 800ms 一个周期，无限循环
- 使用 `withSequence` 创建连贯的动画序列

### 3. 可定制尺寸
- 支持自定义圆点大小（默认10px）
- 自动计算圆角半径
- 支持额外样式覆盖

### 4. 平滑状态切换
- 状态变化时自动取消/启动动画
- 非连接状态恢复为静态圆点
- 使用 `cancelAnimation` 清理动画

## 具体技术实现

### 关键数据结构与类型

```typescript
// 状态类型
type StatusType = 'connected' | 'simulated' | 'disconnected' | 'connecting';

// 组件属性接口
type StatusDotProps = {
  status: StatusType;
  size?: number;       // 尺寸（默认10）
  style?: ViewStyle;   // 额外样式
};

// 颜色解析函数
const resolveColor = (status: StatusType): string => {
  if (status === 'connecting') return colors.warn;  // 黄色
  return colors[status];  // 从主题获取对应颜色
};
```

### 动画实现

```typescript
export const StatusDot = ({ status, size = 10, style }: StatusDotProps) => {
  const scale = useSharedValue(1);
  const opacity = useSharedValue(1);
  const isConnecting = status === 'connecting';

  useEffect(() => {
    if (isConnecting) {
      // 缩放动画：1 → 1.35 → 1
      scale.value = withRepeat(
        withSequence(
          withTiming(1.35, { duration: 800, easing: Easing.out(Easing.cubic) }),
          withTiming(1, { duration: 800, easing: Easing.in(Easing.cubic) }),
        ),
        -1,  // 无限循环
      );
      
      // 透明度动画：1 → 0.4 → 1
      opacity.value = withRepeat(
        withSequence(
          withTiming(0.4, { duration: 800, easing: Easing.out(Easing.quad) }),
          withTiming(1, { duration: 800, easing: Easing.in(Easing.quad) }),
        ),
        -1,
      );
      return;
    }

    // 非连接状态：取消动画并恢复默认值
    cancelAnimation(scale);
    cancelAnimation(opacity);
    scale.value = 1;
    opacity.value = 1;
  }, [isConnecting, opacity, scale]);

  // 绑定动画样式
  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
    opacity: opacity.value,
  }));

  // ...
};
```

### 渲染逻辑

```typescript
return (
  <Animated.View
    style={[
      styles.dot,
      {
        width: size,
        height: size,
        backgroundColor: resolveColor(status),
        borderRadius: size / 2,  // 圆形
      },
      animatedStyle,
      style,
    ]}
  />
);
```

### 样式系统

```typescript
const styles = StyleSheet.create({
  dot: {
    borderRadius: 999,  // 备用圆角值
  },
});
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/StatusDot.tsx`

### 依赖文件
```typescript
import { useEffect } from 'react';
import { StyleSheet, ViewStyle } from 'react-native';
import Animated, {
  cancelAnimation,
  Easing,
  useAnimatedStyle,
  useSharedValue,
  withRepeat,
  withSequence,
  withTiming,
} from 'react-native-reanimated';
import { colors } from '../theme/colors';
```

### 调用方文件
| 文件路径 | 使用场景 | 状态映射 |
|---------|---------|---------|
| `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` | HUD 状态显示 | 直接映射四种状态 |

### 状态映射
```typescript
// LiveHUD.tsx
const statusDotStatusMap: Record<ConnectionStatus, StatusType> = {
  connected: 'connected',
  simulated: 'simulated',
  connecting: 'connecting',
  disconnected: 'disconnected',
};

// 使用
<StatusDot status={statusDotStatusMap[connectionStatus]} size={10} />
```

### 测试文件
- **单元测试**: `ui/mobile/src/__tests__/components/StatusDot.test.tsx`
  - 测试四种状态渲染
  - 测试自定义尺寸
  - 测试所有状态无错误

## 依赖与外部交互

### 核心依赖
- **react-native-reanimated**: 提供脉冲动画
  - `useSharedValue`: 创建动画值
  - `withRepeat`: 无限循环
  - `withSequence`: 序列动画
  - `withTiming`: 定时动画
  - `Easing`: 缓动函数
  - `cancelAnimation`: 取消动画
  - `useAnimatedStyle`: 绑定动画到样式

- **主题系统**
  - `colors.connected`: #2ED573 (绿色)
  - `colors.simulated`: #FFA502 (橙色)
  - `colors.disconnected`: #FF4757 (红色)
  - `colors.warn`: #FFA502 (黄色)

### 动画参数
| 参数 | 值 | 说明 |
|-----|---|-----|
| 缩放范围 | 1.0 → 1.35 | 放大35% |
| 透明度范围 | 1.0 → 0.4 | 降至40% |
| 周期 | 800ms × 2 | 1.6秒一个完整周期 |
| 缓动(缩放) | cubic | 自然加速减速 |
| 缓动(透明度) | quad | 平滑过渡 |

## 风险、边界与改进建议

### 当前风险

1. **动画资源占用**
   - 连接中状态持续运行动画
   - 长时间连接中可能消耗电池
   - 多个 StatusDot 同时动画可能累积

2. **可访问性缺失**
   - 没有无障碍属性
   - 屏幕阅读器无法识别状态
   - 颜色依赖可能不利于色盲用户

3. **颜色一致性问题**
   - `colors.warn` 和 `colors.simulated` 都是橙色 (#FFA502)
   - 模拟状态和连接中状态颜色相同，可能造成混淆

4. **动画清理**
   - 组件卸载时动画可能未完全清理
   - 可能导致内存泄漏

### 边界情况

1. **极小尺寸**
   - size < 4 时圆点几乎不可见
   - 建议添加最小尺寸限制

2. **频繁状态切换**
   - 快速在连接中/其他状态间切换
   - 可能导致动画取消/启动频繁

3. **零尺寸**
   - size=0 时渲染异常
   - 建议添加默认值保护

### 改进建议

1. **无障碍支持**
```typescript
<Animated.View
  style={[...]}
  accessibilityRole="status"
  accessibilityLabel={getStatusLabel(status)}
  accessibilityHint={getStatusHint(status)}
/>

const getStatusLabel = (status: StatusType): string => ({
  connected: '已连接',
  simulated: '模拟模式',
  disconnected: '已断开',
  connecting: '连接中',
}[status]);
```

2. **减少动画选项**
```typescript
import { AccessibilityInfo } from 'react-native';

const [reduceMotion, setReduceMotion] = useState(false);

useEffect(() => {
  AccessibilityInfo.isReduceMotionEnabled().then(setReduceMotion);
}, []);

// 连接中状态使用静态效果或简化动画
if (isConnecting && !reduceMotion) {
  // 运行动画
} else if (isConnecting) {
  // 使用静态半透明效果
  opacity.value = 0.5;
}
```

3. **动画优化**
```typescript
// 组件卸载时清理动画
useEffect(() => {
  return () => {
    cancelAnimation(scale);
    cancelAnimation(opacity);
  };
}, []);

// 使用 useRef 避免重复创建
const animationConfig = useRef({
  scale: { duration: 800, easing: Easing.out(Easing.cubic) },
  opacity: { duration: 800, easing: Easing.out(Easing.quad) },
}).current;
```

4. **颜色区分**
```typescript
// 为连接中状态使用不同颜色
const resolveColor = (status: StatusType): string => {
  switch (status) {
    case 'connecting': return colors.info;  // 使用蓝色区分
    case 'connected': return colors.connected;
    case 'simulated': return colors.simulated;
    case 'disconnected': return colors.disconnected;
    default: return colors.muted;
  }
};
```

5. **尺寸验证**
```typescript
type StatusDotProps = {
  status: StatusType;
  size?: number;
  style?: ViewStyle;
};

const MIN_SIZE = 6;
const DEFAULT_SIZE = 10;

export const StatusDot = ({ status, size = DEFAULT_SIZE, style }: StatusDotProps) => {
  const actualSize = Math.max(MIN_SIZE, size);
  // ...
};
```

6. **React.memo 优化**
```typescript
export const StatusDot = memo(({ status, size, style }: StatusDotProps) => {
  // ...
}, (prev, next) => {
  return prev.status === next.status && prev.size === next.size;
});
```

7. **添加边框选项**
```typescript
type StatusDotProps = {
  // ...
  bordered?: boolean;  // 是否添加边框增强可见性
  borderColor?: string;
};

// 在深色背景上添加白色边框增强可见性
bordered && {
  borderWidth: 1,
  borderColor: borderColor || colors.textPrimary,
}
```

8. **文档和示例**
```typescript
/**
 * 状态指示点组件
 * @example
 * <StatusDot status="connected" size={12} />  // 绿色静态点
 * <StatusDot status="connecting" size={12} /> // 黄色脉冲动画
 */
export const StatusDot = ({ status, size, style }: StatusDotProps) => {
  // ...
};
```
