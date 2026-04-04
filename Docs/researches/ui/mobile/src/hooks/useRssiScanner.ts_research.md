# useRssiScanner.ts 深度研究文档

## 场景与职责

`useRssiScanner` 是 WiFi-DensePose 移动端应用中用于 WiFi 信号强度扫描的 React Hook。它负责管理设备对周围 WiFi 网络的 RSSI（Received Signal Strength Indicator）扫描，为应用提供环境 WiFi 网络信息，可用于辅助定位或环境感知。

### 核心职责
1. **WiFi 扫描控制**：根据用户设置启用/禁用 RSSI 扫描
2. **网络列表管理**：维护当前扫描到的 WiFi 网络列表（SSID、BSSID、信号强度）
3. **扫描状态跟踪**：提供扫描中/停止状态给 UI 反馈
4. **平台抽象**：通过 `rssiService` 屏蔽 Android/iOS/Web 平台差异

## 功能点目的

### 1. 条件扫描触发
- **目的**：仅在用户启用 RSSI 扫描功能时执行扫描，保护电池寿命
- **实现**：监听 `settingsStore.rssiScanEnabled`，为 `false` 时立即停止扫描

### 2. 周期性扫描
- **目的**：持续更新周围 WiFi 网络状态，捕捉信号变化
- **实现**：使用 `setInterval` 每 2000ms 执行一次扫描

### 3. 平台兼容性
- **目的**：一套代码适配多平台（Android 原生/iOS 受限/Web 模拟）
- **实现**：通过 `rssi.service.ts` 的平台分发机制加载对应实现

### 4. 响应式数据流
- **目的**：扫描结果变化时自动更新 UI
- **实现**：使用 `useState` 存储网络列表，通过 `rssiService.subscribe` 接收更新

## 具体技术实现

### 关键流程

```
组件挂载
    │
    ▼
useEffect 执行
    │
    ├──► 检查 enabled 状态
    │       │
    │       ├──► false ──► 停止扫描 ──► 返回
    │       │
    │       └──► true
    │               │
    │               ▼
    │       rssiService.subscribe(callback)
    │               │
    │               ▼
    │       rssiService.startScanning(2000ms)
    │               │
    │               ▼
    │       平台特定扫描实现
    │               │
    │       ┌───────┼───────┐
    │       ▼       ▼       ▼
    │    Android    iOS      Web
    │       │       │       │
    │       ▼       ▼       ▼
    │   WifiManager  模拟    模拟
    │   loadWifiList() 数据   数据
    │       │       │       │
    │       └───────┴───────┘
    │               │
    │               ▼
    │       回调通知网络列表
    │               │
    │               ▼
    │       setNetworks(result)
    │               │
    ▼               ▼
清理函数    更新 UI 显示
    │
    └──► rssiService.stopScanning()
            unsubscribe()
```

### 数据结构

#### WifiNetwork 接口
```typescript
export interface WifiNetwork {
  ssid: string;      // 网络名称（如 "WiFi-DensePose"）
  bssid?: string;    // MAC 地址（如 "AA:BB:CC:DD:EE:01"）
  level: number;     // 信号强度（dBm，通常为 -100 到 -30）
}
```

#### 信号强度参考
| Level (dBm) | 信号质量 | 说明 |
|-------------|----------|------|
| -30 ~ -50   | 优秀     | 距离 AP 很近 |
| -50 ~ -65   | 良好     | 正常连接范围 |
| -65 ~ -75   | 一般     | 可能偶尔断连 |
| -75 ~ -100  | 差       | 连接不稳定 |

### 平台实现差异

#### Android (`rssi.service.android.ts`)
```typescript
// 使用 @react-native-wifi-reborn 库
const results = await WifiManager.loadWifiList();
// 返回字段：SSID, BSSID, level/levelDbm
```
- **权限要求**：需要 `ACCESS_FINE_LOCATION` 和 `ACCESS_WIFI_STATE`
- **实际扫描**：调用 Android 原生 WiFiManager API

#### iOS (`rssi.service.ios.ts`)
```typescript
// iOS 限制：应用无法直接扫描 WiFi
// 返回固定模拟数据
[{ ssid: 'WiFi-DensePose', bssid: undefined, level: -60 }]
```
- **限制原因**：iOS 不允许第三方应用获取周围 WiFi 列表（隐私保护）
- **降级策略**：返回占位数据，确保 API 一致性

#### Web (`rssi.service.web.ts`)
```typescript
// Web 平台无 WiFi API
// 返回模拟数据用于开发和测试
[
  { ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 },
  { ssid: 'WiFi-Guest', bssid: 'AA:BB:CC:DD:EE:02', level: -72 },
]
```
- **用途**：Web 端开发和演示
- **数据来源**：硬编码模拟网络

## 关键代码路径与文件引用

### 直接依赖
| 文件 | 作用 |
|------|------|
| `ui/mobile/src/services/rssi.service.ts` | 平台分发入口，定义接口 |
| `ui/mobile/src/services/rssi.service.android.ts` | Android 原生实现 |
| `ui/mobile/src/services/rssi.service.ios.ts` | iOS 模拟实现 |
| `ui/mobile/src/services/rssi.service.web.ts` | Web 模拟实现 |
| `ui/mobile/src/stores/settingsStore.ts` | 扫描开关状态 |

### 调用关系图
```
useRssiScanner.ts
    │
    ├──► rssi.service.ts (平台分发)
    │       │
    │       ├──► rssi.service.android.ts ──► @react-native-wifi-reborn
    │       │
    │       ├──► rssi.service.ios.ts (模拟)
    │       │
    │       └──► rssi.service.web.ts (模拟)
    │
    └──► settingsStore.ts ──► AsyncStorage
```

### 外部依赖
| 包名 | 用途 |
|------|------|
| `@react-native-wifi-reborn` | Android WiFi 扫描原生能力 |
| `react-native` | Platform API 检测运行平台 |

## 依赖与外部交互

### 配置依赖
```typescript
// 来自 settingsStore
rssiScanEnabled: boolean  // 默认 false

// 扫描间隔硬编码
const SCAN_INTERVAL_MS = 2000;
```

### 权限要求（Android）
```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

**注意**：Android 6.0+ 还需要运行时位置权限申请。

## 风险、边界与改进建议

### 已知风险

#### 1. Android 权限未处理
**风险**：Hook 本身不处理权限申请，如果用户未授予位置权限，`WifiManager.loadWifiList()` 会抛出异常。
**当前缓解**：`rssi.service.android.ts` 捕获异常并返回空数组，但无用户反馈。
**改进建议**：在 Hook 层暴露权限状态或错误信息。

#### 2. 电池消耗
**风险**：每 2 秒执行一次 WiFi 扫描会持续消耗电量。
**当前缓解**：通过 `rssiScanEnabled` 开关让用户控制，默认关闭。
**改进建议**：
- 提供扫描频率配置选项（如 5s/10s/30s）
- 实现智能扫描（仅在应用前台时高频扫描）

#### 3. iOS 功能缺失
**风险**：iOS 用户无法获得真实的 RSSI 数据，影响依赖此功能的场景。
**当前缓解**：返回模拟数据保持 API 一致性。
**改进建议**：
- 考虑使用 NEHotspotConfiguration API（仅适用于已配置网络）
- 或明确提示 iOS 用户该功能受限

### 边界情况

| 场景 | 行为 |
|------|------|
| `enabled` 初始为 false | 不启动扫描，`isScanning` 为 false |
| `enabled` 切换为 false | 立即停止扫描，清空监听器 |
| `enabled` 切换为 true | 立即启动扫描，首次扫描立即执行 |
| 扫描过程中组件卸载 | 清理函数停止扫描并取消订阅 |
| Android 权限被拒绝 | 返回空数组，`isScanning` 仍为 true（状态不一致） |

### 改进建议

#### 1. 权限状态暴露
```typescript
// 建议扩展返回类型
interface UseRssiScannerResult {
  networks: WifiNetwork[];
  isScanning: boolean;
  permissionStatus: 'granted' | 'denied' | 'unavailable'; // 新增
}
```

#### 2. 错误处理增强
```typescript
// 建议添加错误状态
const [error, setError] = useState<Error | null>(null);

// 在 subscribe 回调中处理
rssiService.subscribe((result, err) => {
  if (err) setError(err);
  else setNetworks(result);
});
```

#### 3. 扫描频率可配置
```typescript
// 建议从 settingsStore 读取
const scanInterval = useSettingsStore((state) => state.rssiScanInterval) ?? 2000;
useEffect(() => {
  if (enabled) {
    rssiService.startScanning(scanInterval);
  }
}, [enabled, scanInterval]);
```

#### 4. 后台扫描控制
```typescript
// 建议集成 AppState API
import { AppState } from 'react-native';

useEffect(() => {
  const subscription = AppState.addEventListener('change', (nextAppState) => {
    if (nextAppState === 'background') {
      rssiService.stopScanning();
    } else if (nextAppState === 'active' && enabled) {
      rssiService.startScanning(2000);
    }
  });
  return () => subscription.remove();
}, [enabled]);
```

#### 5. 信号强度可视化
```typescript
// 建议添加辅助函数
const getSignalQuality = (level: number): 'excellent' | 'good' | 'fair' | 'poor' => {
  if (level >= -50) return 'excellent';
  if (level >= -65) return 'good';
  if (level >= -75) return 'fair';
  return 'poor';
};
```
