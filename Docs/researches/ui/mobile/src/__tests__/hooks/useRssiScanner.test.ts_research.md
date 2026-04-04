# useRssiScanner.test.ts 深度研究文档

## 场景与职责

`useRssiScanner.test.ts` 是 React Native 移动端应用中 `useRssiScanner` Hook 的单元测试文件。该 Hook 负责管理 WiFi RSSI（接收信号强度指示）扫描功能，用于获取周围 WiFi 网络的信息，为 WiFi-based 人体感知提供环境信号基准数据。

**核心职责：**
1. 验证 `useRssiScanner` Hook 的模块导出和接口形状
2. 确保与 RSSI 服务 (`rssiService`) 的订阅机制正常工作
3. 验证与设置 Store (`settingsStore`) 的集成（`rssiScanEnabled` 开关）
4. 测试跨平台服务抽象（Android/iOS/Web）

---

## 功能点目的

### 1. WiFi 信号扫描管理
`useRssiScanner` Hook 提供对设备 WiFi 扫描功能的 React 式封装，允许组件：
- 监听周围 WiFi 网络的变化
- 获取 SSID、BSSID、信号强度（level/dBm）等信息
- 控制扫描的启动/停止

### 2. 权限与设置集成
Hook 与设置 Store 集成，响应用户偏好：
- `rssiScanEnabled`: 控制是否启用 WiFi 扫描
- 当设置关闭时自动停止扫描，节省电量

### 3. 跨平台抽象
通过平台特定的服务实现，统一接口：
- Android: 使用 `@react-native-wifi-reborn` 原生模块
- iOS: 受限平台，返回模拟数据
- Web: 浏览器不支持 WiFi 扫描，返回模拟数据

---

## 具体技术实现

### 关键流程

#### 1. Hook 初始化与扫描控制流程
```typescript
// useRssiScanner.ts 核心逻辑
export function useRssiScanner(): { networks: WifiNetwork[]; isScanning: boolean } {
  const enabled = useSettingsStore((state) => state.rssiScanEnabled);
  const [networks, setNetworks] = useState<WifiNetwork[]>([]);
  const [isScanning, setIsScanning] = useState(false);

  useEffect(() => {
    if (!enabled) {
      rssiService.stopScanning();
      setIsScanning(false);
      return;
    }

    const unsubscribe = rssiService.subscribe((result) => {
      setNetworks(result);
    });
    rssiService.startScanning(2000);
    setIsScanning(true);

    return () => {
      unsubscribe();
      rssiService.stopScanning();
      setIsScanning(false);
    };
  }, [enabled]);

  return { networks, isScanning };
}
```

**流程说明：**
1. 从 `useSettingsStore` 读取 `rssiScanEnabled` 设置
2. 本地状态管理：`networks`（WiFi 列表）、`isScanning`（扫描状态）
3. `useEffect` 响应 `enabled` 变化：
   - `enabled = false`: 停止扫描，重置状态
   - `enabled = true`: 订阅服务，启动扫描（2000ms 间隔）
4. 清理函数：取消订阅 + 停止扫描

#### 2. 平台服务分发机制
```typescript
// rssi.service.ts (入口文件)
import { Platform } from 'react-native';

function getPlatformService(): RssiService {
  if (Platform.OS === 'android') {
    return require('./rssi.service.android').rssiService;
  } else if (Platform.OS === 'ios') {
    return require('./rssi.service.ios').rssiService;
  } else {
    return require('./rssi.service.web').rssiService;
  }
}

export const rssiService: RssiService = getPlatformService();
```

**平台分发策略：**
- 运行时动态 `require`，避免打包非目标平台代码
- Metro bundler 自动解析平台后缀（`.android.ts`, `.ios.ts`, `.web.ts`）

#### 3. Android 扫描实现
```typescript
// rssi.service.android.ts
class AndroidRssiService implements RssiService {
  startScanning(intervalMs: number): void {
    this.stopScanning();
    this.scanOnce();
    this.timer = setInterval(() => this.scanOnce(), intervalMs);
  }

  private async scanOnce(): Promise<void> {
    try {
      const results = (await WifiManager.loadWifiList()) as NativeWifiNetwork[];
      const mapped = results.map((item) => ({
        ssid: item.SSID || '',
        bssid: item.BSSID,
        level: typeof item.level === 'number' ? item.level : typeof item.levelDbm === 'number' ? item.levelDbm : -100,
      }));
      this.broadcast(mapped.filter((n) => n.ssid.length > 0));
    } catch {
      this.broadcast([]);
    }
  }
}
```

#### 4. iOS/Web 模拟实现
```typescript
// rssi.service.ios.ts
class IosRssiService implements RssiService {
  startScanning(intervalMs: number): void {
    console.warn('iOS RSSI scanning not available; returning synthetic network data.');
    this.timer = setInterval(() => {
      this.broadcast([{ ssid: 'WiFi-DensePose', bssid: undefined, level: -60 }]);
    }, intervalMs);
  }
}

// rssi.service.web.ts
class WebRssiService implements RssiService {
  startScanning(intervalMs: number): void {
    console.warn('Web RSSI scanning not available; returning synthetic network data.');
    this.timer = setInterval(() => {
      this.broadcast([
        { ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 },
        { ssid: 'WiFi-Guest', bssid: 'AA:BB:CC:DD:EE:02', level: -72 },
      ]);
    }, intervalMs);
  }
}
```

### 数据结构

#### WifiNetwork (WiFi 网络信息)
```typescript
export interface WifiNetwork {
  ssid: string;      // 网络名称 (Service Set Identifier)
  bssid?: string;    // 基站 MAC 地址 (Basic Service Set Identifier)
  level: number;     // 信号强度 (dBm，通常为负值，-30 到 -100)
}
```

**信号强度参考：**
| Level (dBm) | 信号质量 |
|------------|---------|
| -30 ~ -50  | 优秀 |
| -50 ~ -65  | 良好 |
| -65 ~ -75  | 一般 |
| -75 ~ -85  | 较差 |
| < -85      | 很差 |

#### RssiService 接口
```typescript
export interface RssiService {
  startScanning(intervalMs: number): void;                    // 启动定时扫描
  stopScanning(): void;                                       // 停止扫描
  subscribe(listener: (networks: WifiNetwork[]) => void): () => void;  // 订阅结果
}
```

#### NativeWifiNetwork (原生返回格式)
```typescript
type NativeWifiNetwork = {
  SSID?: string;      // Android 原生字段（大写）
  BSSID?: string;
  level?: number;     // 部分设备的信号强度
  levelDbm?: number;  // 部分设备的 dBm 值
};
```

### 协议与命令

**Android WiFi 扫描依赖：**
- 库：`@react-native-wifi-reborn`
- 方法：`WifiManager.loadWifiList()`
- 权限要求：
  - `ACCESS_FINE_LOCATION` 或 `ACCESS_COARSE_LOCATION`
  - `ACCESS_WIFI_STATE`
  - Android 10+ 需要 `ACCESS_BACKGROUND_LOCATION`（后台扫描）

**扫描间隔：**
- 默认：2000ms（Hook 中硬编码）
- 系统限制：Android 9+ 限制后台应用扫描频率（约 30 秒一次）

---

## 关键代码路径与文件引用

### 测试文件
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/__tests__/hooks/useRssiScanner.test.ts` | 本测试文件 |

### 被测 Hook
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/hooks/useRssiScanner.ts` | RSSI 扫描 Hook 实现 |

### 服务层
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/services/rssi.service.ts` | 服务入口，平台分发 |
| `ui/mobile/src/services/rssi.service.android.ts` | Android 实现（真实扫描） |
| `ui/mobile/src/services/rssi.service.ios.ts` | iOS 实现（模拟数据） |
| `ui/mobile/src/services/rssi.service.web.ts` | Web 实现（模拟数据） |

### 依赖 Store
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/stores/settingsStore.ts` | 设置状态（rssiScanEnabled） |

### 测试配置
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/jest.setup.ts` | Jest mock 配置 |
| `ui/mobile/jest.config.js` | Jest 配置文件 |

---

## 依赖与外部交互

### 测试依赖 (Mock)

```typescript
// useRssiScanner.test.ts
jest.mock('@/services/rssi.service', () => ({
  rssiService: {
    subscribe: jest.fn(() => jest.fn()),
    startScanning: jest.fn(),
    stopScanning: jest.fn(),
  },
}));
```

### Jest 全局 Mock

```typescript
// jest.setup.ts
jest.mock('react-native-wifi-reborn', () => ({
  loadWifiList: jest.fn(async () => []),
}));
```

### 运行时依赖

| 依赖 | 用途 | 版本 |
|-----|------|------|
| `react` | useState, useEffect | ^18.x |
| `react-native` | Platform API | ^0.72.x |
| `zustand` | 状态管理 | ^4.x |
| `@react-native-async-storage/async-storage` | 设置持久化 | ^1.x |
| `@react-native-wifi-reborn` | Android WiFi 扫描 | ^4.x |

### 原生模块依赖

| 平台 | 模块 | 功能 |
|-----|------|------|
| Android | `@react-native-wifi-reborn` | 调用 Android WifiManager |
| iOS | N/A | iOS 不提供公开 WiFi 扫描 API |
| Web | N/A | 浏览器安全策略禁止 WiFi 扫描 |

### 权限声明 (Android)

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. iOS 平台功能缺失
**问题：** iOS 不提供公开的 WiFi 扫描 API，当前实现仅返回固定模拟数据。

**代码位置：**
```typescript
// rssi.service.ios.ts
startScanning(intervalMs: number): void {
  console.warn('iOS RSSI scanning not available; returning synthetic network data.');
  this.timer = setInterval(() => {
    this.broadcast([{ ssid: 'WiFi-DensePose', bssid: undefined, level: -60 }]);
  }, intervalMs);
}
```

**影响：** iOS 用户无法获取真实 WiFi 环境数据，影响感知精度。

**建议：**
- 使用 iOS `NEHotspotHelper`（需要特殊权限和 Apple 审核）
- 或明确提示用户 iOS 限制，引导使用 Android 设备

#### 2. Android 权限处理缺失
**问题：** Hook 和服务层未处理权限申请逻辑，依赖调用方确保权限已授予。

**风险：** 未授权时 `loadWifiList()` 会抛出异常，导致静默返回空数组。

**建议：** 在服务层添加权限检查和请求：
```typescript
import { PermissionsAndroid } from 'react-native';

async checkAndRequestPermission(): Promise<boolean> {
  const granted = await PermissionsAndroid.request(
    PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION
  );
  return granted === PermissionsAndroid.RESULTS.GRANTED;
}
```

#### 3. 扫描频率与电量消耗
**问题：** 固定 2000ms 间隔可能过于频繁，影响设备续航。

**建议：**
- 使扫描间隔可配置
- 根据应用状态（前台/后台）动态调整频率
- 添加省电模式（降低扫描频率）

#### 4. 内存泄漏风险
**问题：** 测试 mock 未验证 `subscribe` 返回的取消订阅函数是否被正确调用。

**代码位置：**
```typescript
const unsubscribe = rssiService.subscribe((result) => {
  setNetworks(result);
});
// ...
return () => {
  unsubscribe();  // 需要验证此行执行
  rssiService.stopScanning();
};
```

### 边界情况

| 场景 | 当前行为 | 评估 |
|-----|---------|------|
| `rssiScanEnabled` 快速切换 | 可能遗留定时器 | ⚠️ 需验证清理逻辑 |
| `loadWifiList()` 抛出异常 | 广播空数组 | ✅ 容错处理 |
| SSID 为空字符串 | 过滤掉 | ✅ 合理 |
| level/levelDbm 都缺失 | 默认 -100 dBm | ⚠️ 魔法数字 |
| 扫描间隔 < 1000ms | 系统可能限制 | ⚠️ 未验证 |

### 改进建议

#### 1. 增强测试覆盖
当前测试仅验证模块形状，建议增加：
- 验证 `enabled` 变化时的启动/停止行为
- 测试订阅回调数据正确更新 state
- 验证组件卸载时的清理逻辑
- 模拟权限拒绝场景

#### 2. 信号强度标准化
当前 level 字段来源不一致（level vs levelDbm）：
```typescript
// 建议统一转换为 dBm
level: typeof item.levelDbm === 'number' 
  ? item.levelDbm 
  : typeof item.level === 'number' 
    ? item.level - 100  // 假设 level 是 0-100 的 RSSI 级别
    : -100
```

#### 3. 添加扫描质量指标
```typescript
interface ScanQuality {
  networkCount: number;
  averageLevel: number;
  lastScanTime: number;
  scanSuccess: boolean;
}
```

#### 4. 去重与缓存
Android 扫描可能返回重复网络，建议添加去重逻辑：
```typescript
private deduplicateNetworks(networks: WifiNetwork[]): WifiNetwork[] {
  const seen = new Set<string>();
  return networks.filter((n) => {
    const key = n.bssid || n.ssid;
    if (seen.has(key)) return false;
    seen.add(key);
    return true;
  });
}
```

#### 5. 扫描间隔配置化
```typescript
// settingsStore.ts
interface SettingsState {
  rssiScanIntervalMs: number;  // 新增
}

// useRssiScanner.ts
const scanInterval = useSettingsStore((state) => state.rssiScanIntervalMs);
useEffect(() => {
  // ...
  rssiService.startScanning(scanInterval);
}, [enabled, scanInterval]);
```

### 安全考虑

| 风险 | 说明 | 缓解措施 |
|-----|------|---------|
| 位置隐私泄露 | WiFi 扫描可用于定位追踪 | 明确用户授权，提供关闭选项 |
| BSSID 收集 | 可识别用户所在位置 | 数据本地处理，不上传原始 BSSID |
| 网络指纹 | SSID 列表可识别用户 | 敏感 SSID 过滤（如家庭网络） |

---

## 总结

`useRssiScanner` Hook 通过平台抽象提供了统一的 WiFi 扫描接口，在 Android 上使用原生能力获取真实数据，在 iOS/Web 上提供模拟数据保证功能可用性。测试文件验证了模块接口契约，但缺乏对运行时行为的深度验证。建议增强权限处理、扫描频率配置和测试覆盖，特别是在权限管理和跨平台一致性方面。
