# rssi.service.android.ts 深度研究文档

## 场景与职责

`rssi.service.android.ts` 是 WiFi DensePose 移动端应用在 Android 平台的 RSSI 服务实现。该服务利用 `@react-native-wifi-reborn` 库调用 Android 原生 WiFi 扫描 API，获取周围 WiFi 网络的信号强度信息。

**核心职责：**
- 在 Android 平台执行真实 WiFi 扫描
- 周期性获取周围 WiFi 网络的 RSSI 数据
- 将原生数据格式转换为应用标准格式
- 管理扫描生命周期（开始/停止）
- 提供发布-订阅模式的数据分发

## 功能点目的

### 1. 真实 WiFi 扫描
- 使用 `@react-native-wifi-reborn` 库的 `loadWifiList()` 方法
- 获取 SSID、BSSID、信号强度（level/levelDbm）

### 2. 周期性扫描
- 通过 `setInterval` 实现定时扫描
- 首次启动立即执行一次扫描
- 支持自定义扫描间隔（毫秒）

### 3. 数据格式转换
- 将原生 `NativeWifiNetwork` 转换为应用 `WifiNetwork`
- 处理信号强度字段的兼容性（level 或 levelDbm）
- 过滤无效数据（空 SSID）

### 4. 订阅模式
- 支持多监听器同时接收扫描结果
- 提供取消订阅机制
- 异常监听器隔离（单个监听器异常不影响其他）

## 具体技术实现

### 关键流程

#### 扫描启动流程
```
1. 调用 startScanning(intervalMs)
2. 先执行 stopScanning() 清理已有定时器
3. 立即执行 scanOnce() 获取首次数据
4. 设置 setInterval 周期性执行 scanOnce()
```

#### 单次扫描流程（scanOnce）
```
1. 调用 WifiManager.loadWifiList()
2. 等待 Promise 解析获取 NativeWifiNetwork[]
3. 映射转换数据格式：
   - SSID → ssid（空字符串兜底）
   - BSSID → bssid（可选）
   - level/levelDbm → level（数值，默认 -100）
4. 过滤 ssid 为空的网络
5. 调用 broadcast() 分发结果
6. 异常时广播空数组（优雅降级）
```

#### 数据分发流程（broadcast）
```
1. 遍历所有监听器
2. try-catch 包裹每个监听器调用
3. 异常时静默处理（防止单个监听器影响其他）
```

### 数据结构

```typescript
// 原生 WiFi 网络数据（来自 @react-native-wifi-reborn）
type NativeWifiNetwork = {
  SSID?: string;       // 网络名称
  BSSID?: string;      // MAC 地址
  level?: number;      // 信号强度（某些设备）
  levelDbm?: number;   // 信号强度 dBm（某些设备）
};

// 应用标准 WiFi 网络数据
interface WifiNetwork {
  ssid: string;        // 网络名称（必需）
  bssid?: string;      // MAC 地址（可选）
  level: number;       // 信号强度 dBm
}

// RSSI 服务接口实现
class AndroidRssiService implements RssiService {
  private timer: ReturnType<typeof setInterval> | null = null;
  private listeners = new Set<(networks: WifiNetwork[]) => void>();
  
  startScanning(intervalMs: number): void;
  stopScanning(): void;
  subscribe(listener: (networks: WifiNetwork[]) => void): () => void;
}
```

### 关键代码路径

**信号强度兼容性处理：**
```typescript
private async scanOnce(): Promise<void> {
  try {
    const results = (await WifiManager.loadWifiList()) as NativeWifiNetwork[];
    const mapped = results.map((item) => ({
      ssid: item.SSID || '',
      bssid: item.BSSID,
      level: typeof item.level === 'number' 
        ? item.level 
        : typeof item.levelDbm === 'number' 
          ? item.levelDbm 
          : -100,  // 默认弱信号
    }));
    this.broadcast(mapped.filter((n) => n.ssid.length > 0));
  } catch {
    this.broadcast([]);  // 异常时返回空数组
  }
}
```

**监听器安全广播：**
```typescript
private broadcast(networks: WifiNetwork[]): void {
  this.listeners.forEach((listener) => {
    try {
      listener(networks);
    } catch {
      // listener safety - 静默处理异常
    }
  });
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

## 关键代码路径与文件引用

### 本文件
- `/home/sansha/Github/RuView/ui/mobile/src/services/rssi.service.android.ts` (62 行)

### 依赖文件
| 路径 | 用途 |
|------|------|
| `./rssi.service` | 导入 RssiService 接口和 WifiNetwork 类型 |
| `@react-native-wifi-reborn` | Android WiFi 扫描原生模块 |
| `src/types/react-native-wifi-reborn.d.ts` | 类型声明文件 |

### 被调用
| 路径 | 说明 |
|------|------|
| `rssi.service.ts` | 通过懒加载在 Android 平台导入本文件 |

### 调用方
| 路径 | 用途 |
|------|------|
| `App.tsx` | 应用启动时根据设置启用扫描 |
| `src/hooks/useRssiScanner.ts` | React Hook 封装 |

### 测试文件
| 路径 | 说明 |
|------|------|
| `src/__tests__/services/rssi.service.test.ts` | 在 Jest 环境（web 平台）中测试 |

## 依赖与外部交互

### 外部依赖
- **@react-native-wifi-reborn**: React Native WiFi 管理库
  - `WifiManager.loadWifiList()`: 获取扫描结果
  - 需要 Android 权限：ACCESS_FINE_LOCATION, ACCESS_WIFI_STATE

### 运行时交互
- **Android WiFi 系统服务**: 通过原生模块调用 Android WiFiManager
- **权限系统**: 需要位置权限才能执行 WiFi 扫描（Android 6.0+）

### 权限要求
```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
```

## 风险、边界与改进建议

### 风险点

1. **权限依赖**
   - WiFi 扫描需要位置权限，用户拒绝授权会导致扫描失败
   - 当前实现静默捕获异常，调用方无法感知权限问题
   - **建议**: 添加权限状态检查和错误上报

2. **信号强度字段兼容性**
   - 不同 Android 设备返回 level 或 levelDbm 字段不一致
   - 当前使用降级策略，但可能丢失精度
   - **建议**: 记录设备兼容性数据

3. **定时器泄漏风险**
   - 如果 `startScanning` 被重复调用而未停止，会创建多个定时器
   - 当前实现先调用 `stopScanning()` 缓解，但依赖调用顺序

4. **空 SSID 过滤**
   - 隐藏网络的 SSID 可能为空字符串，被错误过滤
   - **建议**: 添加配置选项控制是否过滤隐藏网络

5. **电池消耗**
   - 高频 WiFi 扫描会显著增加电量消耗
   - 当前无扫描频率限制（最小间隔完全由调用方控制）

### 边界情况

1. **WiFi 关闭**
   - 如果设备 WiFi 关闭，`loadWifiList()` 可能返回空数组或抛出异常
   - 当前处理：返回空数组

2. **无可用网络**
   - 扫描范围内无 WiFi 网络时返回空数组

3. **扫描间隔边界**
   - intervalMs = 0 或负数会导致高频扫描
   - **建议**: 添加最小间隔校验（如 1000ms）

4. **BSSID 缺失**
   - 某些设备可能不返回 BSSID
   - 当前处理：作为可选字段

### 改进建议

1. **添加权限检查**
```typescript
import { PermissionsAndroid } from 'react-native';

async function checkWifiPermission(): Promise<boolean> {
  const granted = await PermissionsAndroid.check(
    PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION
  );
  return granted;
}
```

2. **添加扫描状态回调**
```typescript
interface RssiService {
  startScanning(intervalMs: number, callbacks?: {
    onError?: (error: Error) => void;
    onPermissionDenied?: () => void;
  }): void;
}
```

3. **智能扫描间隔**
```typescript
const MIN_SCAN_INTERVAL = 1000;
const DEFAULT_SCAN_INTERVAL = 5000;

startScanning(intervalMs: number): void {
  const safeInterval = Math.max(intervalMs, MIN_SCAN_INTERVAL);
  // ...
}
```

4. **扫描结果缓存**
```typescript
private lastScanResult: WifiNetwork[] = [];
private lastScanTime = 0;

getCachedResult(): { networks: WifiNetwork[]; age: number } {
  return {
    networks: this.lastScanResult,
    age: Date.now() - this.lastScanTime,
  };
}
```

5. **信号强度标准化**
```typescript
// 将不同设备的信号强度标准化到 -100 到 0 dBm
private normalizeLevel(level: number, source: 'level' | 'levelDbm'): number {
  if (source === 'level') {
    // Android level 是 0-100 的 RSSI level，需要转换
    return Math.min(0, Math.max(-100, (level / 100) * -100));
  }
  return level;  // levelDbm 已经是 dBm
}
```

6. **添加扫描统计**
```typescript
interface ScanStats {
  totalScans: number;
  successfulScans: number;
  averageNetworksPerScan: number;
  lastError?: string;
}
```
