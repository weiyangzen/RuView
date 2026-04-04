# rssi.service.ios.ts 深度研究文档

## 场景与职责

`rssi.service.ios.ts` 是 WiFi DensePose 移动端应用在 iOS 平台的 RSSI 服务实现。由于 iOS 系统的限制，该实现不提供真实的 WiFi 扫描功能，而是返回固定的合成数据作为降级方案。

**核心职责：**
- 提供与 Android/Web 平台一致的 RssiService 接口
- 在 iOS 平台返回合成 WiFi 数据
- 保持应用跨平台行为一致性
- 向开发者发出平台限制警告

## 功能点目的

### 1. 接口兼容性
- 实现与 Android/Web 相同的 `RssiService` 接口
- 确保业务代码可以无缝跨平台运行

### 2. 合成数据生成
- 返回固定的单网络数据（WiFi-DensePose, -60 dBm）
- 保持数据结构与其他平台一致

### 3. 平台限制提示
- 在控制台输出警告信息，告知开发者 iOS 不支持真实扫描
- 便于调试和问题定位

### 4. 模拟扫描行为
- 支持周期性"扫描"（定时器触发相同数据）
- 支持订阅/取消订阅模式

## 具体技术实现

### 关键流程

#### 扫描启动流程
```
1. 调用 startScanning(intervalMs)
2. 输出警告日志："iOS RSSI scanning not available"
3. 先执行 stopScanning() 清理已有定时器
4. 立即广播一次合成数据
5. 设置 setInterval 周期性广播相同数据
```

#### 数据生成
```
固定返回单条网络数据：
{
  ssid: 'WiFi-DensePose',
  bssid: undefined,  // iOS 不提供 BSSID
  level: -60         // 固定信号强度
}
```

### 数据结构

```typescript
// 应用标准 WiFi 网络数据
interface WifiNetwork {
  ssid: string;        // 网络名称
  bssid?: string;      // MAC 地址（iOS 不提供）
  level: number;       // 信号强度 dBm
}

// iOS RSSI 服务实现
class IosRssiService implements RssiService {
  private timer: ReturnType<typeof setInterval> | null = null;
  private listeners = new Set<(networks: WifiNetwork[]) => void>();
  
  startScanning(intervalMs: number): void;
  stopScanning(): void;
  subscribe(listener: (networks: WifiNetwork[]) => void): () => void;
}
```

### 关键代码路径

**扫描启动与警告：**
```typescript
startScanning(intervalMs: number): void {
  console.warn('iOS RSSI scanning not available; returning synthetic network data.');
  this.stopScanning();
  this.timer = setInterval(() => {
    this.broadcast([{ ssid: 'WiFi-DensePose', bssid: undefined, level: -60 }]);
  }, intervalMs);
  this.broadcast([{ ssid: 'WiFi-DensePose', bssid: undefined, level: -60 }]);
}
```

**订阅/取消订阅：**
```typescript
subscribe(listener: (networks: WifiNetwork[]) => void): () => void {
  this.listeners.add(listener);
  return () => {
    this.listeners.delete(listener);
  };
}
```

**安全广播：**
```typescript
private broadcast(networks: WifiNetwork[]): void {
  this.listeners.forEach((listener) => {
    try {
      listener(networks);
    } catch {
      // listener safety
    }
  });
}
```

## 关键代码路径与文件引用

### 本文件
- `/home/sansha/Github/RuView/ui/mobile/src/services/rssi.service.ios.ts` (41 行)

### 依赖文件
| 路径 | 用途 |
|------|------|
| `./rssi.service` | 导入 RssiService 接口和 WifiNetwork 类型 |

### 被调用
| 路径 | 说明 |
|------|------|
| `rssi.service.ts` | 通过懒加载在 iOS 平台导入本文件 |

### 调用方
| 路径 | 用途 |
|------|------|
| `App.tsx` | 应用启动时根据设置启用扫描 |
| `src/hooks/useRssiScanner.ts` | React Hook 封装 |

## 依赖与外部交互

### 外部依赖
- 无外部原生模块依赖
- 仅依赖 TypeScript 类型定义

### iOS 平台限制说明

**为什么 iOS 不能扫描 WiFi？**

1. **NEHotspotConfiguration API 限制**
   - iOS 提供的 WiFi API 只能配置已知网络
   - 无法获取周围可用网络的列表

2. **隐私保护**
   - WiFi 扫描可能用于位置追踪
   - Apple 限制此功能保护用户隐私

3. **需要特殊权限**
   - 即使使用私有 API，也需要企业级证书
   - App Store 审核会拒绝使用私有 API 的应用

**替代方案：**
- 使用 CoreLocation 获取粗略位置（基于已知 WiFi）
- 引导用户手动输入 WiFi 信息
- 使用外部硬件设备扫描

## 风险、边界与改进建议

### 风险点

1. **功能不完整**
   - iOS 用户无法获得真实的 WiFi 扫描功能
   - 可能影响依赖 RSSI 数据的核心功能
   - **建议**: 在 UI 中明确告知 iOS 用户此限制

2. **固定数据误导**
   - 返回的合成数据可能被误认为真实数据
   - 可能导致调试困难
   - **建议**: 添加 `synthetic: true` 标记

3. **BSSID 缺失**
   - 合成数据中 BSSID 为 undefined
   - 如果业务逻辑依赖 BSSID 会出错

### 边界情况

1. **扫描间隔**
   - 任意 intervalMs 都接受，包括 0
   - 可能导致高频定时器
   - **建议**: 添加最小间隔限制

2. **内存管理**
   - 监听器 Set 可能累积
   - 但取消订阅机制正常工作

### 改进建议

1. **添加合成数据标记**
```typescript
interface WifiNetwork {
  ssid: string;
  bssid?: string;
  level: number;
  synthetic?: boolean;  // 标记是否为合成数据
}

startScanning(intervalMs: number): void {
  console.warn('iOS RSSI scanning not available; returning synthetic network data.');
  this.stopScanning();
  const syntheticNetworks = [{ 
    ssid: 'WiFi-DensePose', 
    bssid: undefined, 
    level: -60,
    synthetic: true  // 标记合成数据
  }];
  // ...
}
```

2. **支持配置合成数据**
```typescript
class IosRssiService implements RssiService {
  private syntheticNetworks: WifiNetwork[] = [
    { ssid: 'WiFi-DensePose', bssid: undefined, level: -60 }
  ];
  
  setSyntheticData(networks: WifiNetwork[]): void {
    this.syntheticNetworks = networks;
  }
}
```

3. **添加平台能力查询**
```typescript
interface RssiService {
  isRealScanningAvailable(): boolean;
}

class IosRssiService implements RssiService {
  isRealScanningAvailable(): boolean {
    return false;  // iOS 不支持真实扫描
  }
}
```

4. **UI 提示集成**
```typescript
// 在 useRssiScanner hook 中
export function useRssiScanner() {
  const isRealScanning = Platform.OS !== 'ios';
  
  useEffect(() => {
    if (Platform.OS === 'ios') {
      console.info('[RSSI] iOS platform uses synthetic WiFi data');
    }
  }, []);
  
  return { networks, isScanning, isRealScanning };
}
```

5. **使用 CoreLocation 作为替代**
```typescript
// 虽然无法扫描 WiFi，但可以通过 CLBeaconRegion 获取一些信息
import { NativeModules } from 'react-native';

// 未来可以考虑集成 iBeacon 或类似技术
```

6. **文档化平台差异**
```typescript
/**
 * iOS RSSI Service
 * 
 * @platform iOS
 * @limitations 
 *   - 无法执行真实 WiFi 扫描（iOS 系统限制）
 *   - 返回合成数据用于开发和测试
 *   - 生产环境建议使用 Android 设备或外部硬件
 */
class IosRssiService implements RssiService {
  // ...
}
```
