# react-native-wifi-reborn.d.ts 研究文档

## 场景与职责

`react-native-wifi-reborn.d.ts` 是 RuView 移动端应用的第三方库类型声明文件，位于 `ui/mobile/src/types/react-native-wifi-reborn.d.ts`。它为 `@react-native-wifi-reborn` 库提供 TypeScript 类型支持，该库用于在 Android 平台上扫描和获取 WiFi 网络列表及信号强度（RSSI）数据。这是实现 WiFi-DensePose 核心功能的关键依赖。

## 功能点目的

### 1. NativeWifiNetwork 接口
- **目的**: 描述原生层返回的 WiFi 网络信息结构
- **用途**: 映射 Android WiFi 扫描结果
- **字段说明**:
  - `SSID?: string` - 网络名称（服务集标识符）
  - `BSSID?: string` - 接入点 MAC 地址
  - `level?: number` - 信号强度（dBm，通常为负数）
  - `levelDbm?: number` - 备选信号强度字段

### 2. WifiManager 对象
- **目的**: 提供 WiFi 管理功能的类型定义
- **用途**: 扫描周围 WiFi 网络
- **方法**:
  - `loadWifiList(): Promise<NativeWifiNetwork[]>` - 异步获取 WiFi 列表

### 3. 默认导出
- **目的**: 符合 ES Module 规范
- **导出**: `WifiManager` 作为默认导出

## 具体技术实现

### 类型定义结构

```
react-native-wifi-reborn.d.ts
├── NativeWifiNetwork 接口
│   ├── SSID?: string
│   ├── BSSID?: string
│   ├── level?: number
│   └── levelDbm?: number
│
├── WifiManager 常量对象
│   └── loadWifiList(): Promise<NativeWifiNetwork[]>
│
└── 默认导出
    └── export default WifiManager
```

### 实际使用模式

**rssi.service.android.ts** 中的实现:
```typescript
import type { RssiService, WifiNetwork } from './rssi.service';
import WifiManager from '@react-native-wifi-reborn';

type NativeWifiNetwork = {
  SSID?: string;
  BSSID?: string;
  level?: number;
  levelDbm?: number;
};

class AndroidRssiService implements RssiService {
  private async scanOnce(): Promise<void> {
    const results = (await WifiManager.loadWifiList()) as NativeWifiNetwork[];
    const mapped = results.map((item) => ({
      ssid: item.SSID || '',
      bssid: item.BSSID,
      level: typeof item.level === 'number' 
        ? item.level 
        : typeof item.levelDbm === 'number' 
          ? item.levelDbm 
          : -100,
    }));
    this.broadcast(mapped.filter((n) => n.ssid.length > 0));
  }
}
```

### 数据转换流程

```
Android WiFi 扫描
    ↓
NativeWifiNetwork[] (原生层)
    ↓
loadWifiList() 返回
    ↓
类型转换 (as NativeWifiNetwork[])
    ↓
映射为 WifiNetwork[] (应用层)
    ↓
广播给订阅者
```

### 字段映射关系

| 原生字段 | 应用层字段 | 转换逻辑 |
|---------|-----------|---------|
| `SSID` | `ssid` | 默认值 `''` |
| `BSSID` | `bssid` | 保持可选 |
| `level` / `levelDbm` | `level` | 优先级: level > levelDbm > -100 |

## 关键代码路径与文件引用

### 被引用文件

| 文件路径 | 引用方式 | 用途 |
|---------|---------|------|
| `services/rssi.service.android.ts` | `import WifiManager from '@react-native-wifi-reborn'` | Android RSSI 扫描服务 |

### 引用详情

**rssi.service.android.ts** (第2行):
```typescript
import WifiManager from '@react-native-wifi-reborn';
```

**使用位置** (第39行):
```typescript
const results = (await WifiManager.loadWifiList()) as NativeWifiNetwork[];
```

### 相关文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `services/rssi.service.ts` | 接口定义 | 定义 `RssiService` 和 `WifiNetwork` 接口 |
| `services/rssi.service.ios.ts` | iOS 实现 | iOS 平台使用 CoreLocation 替代 |
| `jest.setup.ts` | Mock 配置 | 测试时模拟该库 |

### 项目配置

**package.json** 依赖:
```json
{
  "dependencies": {
    "@react-native-wifi-reborn": "^4.x"
  }
}
```

**jest.setup.ts** Mock:
```typescript
jest.mock('@react-native-wifi-reborn', () => ({
  loadWifiList: jest.fn(),
}));
```

## 依赖与外部交互

### 原生依赖

| 平台 | 原生模块 | 权限要求 |
|-----|---------|---------|
| Android | WifiManager (Android SDK) | `ACCESS_FINE_LOCATION`, `ACCESS_WIFI_STATE` |
| iOS | 不适用 | N/A (使用 CoreLocation) |

### Android 权限配置

**AndroidManifest.xml**:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
```

### 运行时权限

在 Android 6.0+ 上需要运行时权限请求:
```typescript
import { PermissionsAndroid } from 'react-native';

const granted = await PermissionsAndroid.request(
  PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION
);
```

### 平台差异处理

```typescript
// 平台特定的服务导入
const rssiService = Platform.OS === 'android' 
  ? require('./rssi.service.android').rssiService
  : require('./rssi.service.ios').rssiService;
```

## 风险、边界与改进建议

### 潜在风险

1. **类型声明不完整**:
   - 当前声明仅包含 `loadWifiList` 方法
   - 实际库可能提供更多功能（连接 WiFi、获取当前连接等）
   - **风险**: 使用未声明的方法会导致 TypeScript 错误
   - **建议**: 补充完整库的 API 声明

2. **字段可选性过于宽松**:
   - 所有字段都是可选的（`?`）
   - 实际运行时某些字段可能始终存在
   - **建议**: 根据实际行为收紧可选性

3. **level/levelDbm 混淆**:
   - 两个字段表示相同含义，但命名不一致
   - 可能导致代码中使用错误的字段
   - **建议**: 在转换层统一处理，隐藏差异

4. **iOS 不支持**:
   - `@react-native-wifi-reborn` 在 iOS 上功能受限
   - 需要单独实现 `rssi.service.ios.ts`
   - **风险**: 跨平台行为不一致

### 边界情况

1. **WiFi 关闭**:
   - `loadWifiList()` 可能返回空数组或抛出错误
   - 需要错误处理

2. **权限被拒绝**:
   - 无定位权限时调用会失败
   - 需要权限检查和用户引导

3. **信号强度范围**:
   - `level` 通常为 -100 到 0 dBm
   - 但某些设备可能返回正值（如 RSSI）
   - 需要标准化处理

4. **SSID 隐藏**:
   - 隐藏网络的 SSID 可能为空字符串或 `""`
   - 当前实现过滤空 SSID

### 改进建议

1. **补充完整 API 声明**:
   ```typescript
   declare module '@react-native-wifi-reborn' {
     interface NativeWifiNetwork {
       SSID?: string;
       BSSID?: string;
       level?: number;
       levelDbm?: number;
       frequency?: number;      // 信道频率 (MHz)
       timestamp?: number;       // 扫描时间戳
     }

     interface WifiManager {
       loadWifiList(): Promise<NativeWifiNetwork[]>;
       isEnabled(): Promise<boolean>;
       setEnabled(enabled: boolean): Promise<void>;
       connectToProtectedSSID(
         ssid: string,
         password: string,
         isWEP: boolean
       ): Promise<void>;
       disconnect(): Promise<void>;
       getCurrentSignalStrength(): Promise<number>;
     }

     const WifiManager: WifiManager;
     export default WifiManager;
   }
   ```

2. **添加类型守卫**:
   ```typescript
   // 在 rssi.service.android.ts 中
   const isValidNativeWifiNetwork = (item: unknown): item is NativeWifiNetwork => {
     if (!item || typeof item !== 'object') return false;
     const n = item as NativeWifiNetwork;
     return (
       (n.SSID === undefined || typeof n.SSID === 'string') &&
       (n.BSSID === undefined || typeof n.BSSID === 'string') &&
       (n.level === undefined || typeof n.level === 'number') &&
       (n.levelDbm === undefined || typeof n.levelDbm === 'number')
     );
   };
   ```

3. **标准化信号强度**:
   ```typescript
   const normalizeSignalLevel = (item: NativeWifiNetwork): number => {
     const level = item.level ?? item.levelDbm ?? -100;
     // 确保为 dBm 格式（负值）
     return level > 0 ? -level : level;
   };
   ```

4. **添加错误类型**:
   ```typescript
   // 扩展声明以包含错误类型
   export class WifiError extends Error {
     constructor(
       message: string,
       public code: 'PERMISSION_DENIED' | 'WIFI_DISABLED' | 'TIMEOUT'
     ) {
       super(message);
     }
   }
   ```

5. **考虑迁移到社区类型**:
   - 检查 `@types/react-native-wifi-reborn` 是否存在
   - 如果社区类型更完整，考虑使用官方类型包

6. **添加文档注释**:
   ```typescript
   declare module '@react-native-wifi-reborn' {
     /**
      * Represents a WiFi network detected during scan.
      * Note: level and levelDbm represent the same value in dBm.
      * levelDbm is provided for compatibility with some Android devices.
      */
     interface NativeWifiNetwork {
       /** Network name (may be empty for hidden networks) */
       SSID?: string;
       /** Access point MAC address (format: XX:XX:XX:XX:XX:XX) */
       BSSID?: string;
       /** Signal strength in dBm (typically -100 to 0) */
       level?: number;
       /** Alternative signal strength field */
       levelDbm?: number;
     }
     // ...
   }
   ```
