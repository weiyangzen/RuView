# rssi.service.ts 深度研究文档

## 场景与职责

`rssi.service.ts` 是 WiFi DensePose 移动端应用的 RSSI（接收信号强度指示）服务抽象层，定义了跨平台的 WiFi 信号扫描接口。该文件作为平台无关的类型定义和工厂入口，实际实现由平台特定的文件提供（Android/iOS/Web）。

**核心职责：**
- 定义统一的 RSSI 服务接口（RssiService）
- 定义 WiFi 网络数据结构（WifiNetwork）
- 提供平台检测和动态服务加载
- 实现懒加载避免在非目标平台打包原生模块

## 功能点目的

### 1. 类型定义
- `WifiNetwork`: 定义 WiFi 网络数据结构（SSID, BSSID, 信号强度）
- `RssiService`: 定义服务接口（开始扫描、停止扫描、订阅）

### 2. 平台抽象
- 通过 `Platform.OS` 检测运行平台
- 使用动态 `require()` 懒加载平台特定实现
- 避免在 Web 平台打包 React Native 原生模块

### 3. 单例导出
- 导出平台特定的服务单例
- 全局共享同一扫描状态

## 具体技术实现

### 关键流程

#### 平台检测与加载流程
```
1. 导入 Platform 从 react-native
2. 调用 getPlatformService()
3. 根据 Platform.OS 返回对应实现：
   - 'android' → require('./rssi.service.android').rssiService
   - 'ios' → require('./rssi.service.ios').rssiService
   - 其他 → require('./rssi.service.web').rssiService
4. 导出 rssiService 单例
```

### 数据结构

```typescript
// WiFi 网络信息
interface WifiNetwork {
  ssid: string;       // 网络名称（必需）
  bssid?: string;     // MAC 地址（可选）
  level: number;      // 信号强度 dBm
}

// RSSI 服务接口
interface RssiService {
  startScanning(intervalMs: number): void;           // 开始周期性扫描
  stopScanning(): void;                              // 停止扫描
  subscribe(listener: (networks: WifiNetwork[]) => void): () => void;  // 订阅扫描结果
}
```

### 关键代码路径

**平台检测与懒加载：**
```typescript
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

**Metro 平台解析规则：**
```typescript
// Metro bundler 自动解析平台文件：
// - rssi.service.android.ts  (Android)
// - rssi.service.ios.ts      (iOS)
// - rssi.service.web.ts      (Web)
// 本文件仅导出共享类型和平台分发逻辑
```

## 关键代码路径与文件引用

### 本文件
- `/home/sansha/Github/RuView/ui/mobile/src/services/rssi.service.ts` (33 行)

### 平台实现文件
| 路径 | 平台 | 说明 |
|------|------|------|
| `rssi.service.android.ts` | Android | 使用 @react-native-wifi-reborn 扫描真实 WiFi |
| `rssi.service.ios.ts` | iOS | 返回合成数据（iOS 限制真实扫描） |
| `rssi.service.web.ts` | Web | 返回模拟数据用于测试 |

### 调用方
| 路径 | 用途 |
|------|------|
| `App.tsx` | 根据设置启用/禁用 RSSI 扫描 |
| `src/hooks/useRssiScanner.ts` | React Hook 封装，提供响应式网络列表 |

### 测试文件
| 路径 | 说明 |
|------|------|
| `src/__tests__/services/rssi.service.test.ts` | 单元测试（96行），测试 Web 实现 |
| `src/__tests__/hooks/useRssiScanner.test.ts` | Hook 测试 |

### 类型声明
| 路径 | 说明 |
|------|------|
| `src/types/react-native-wifi-reborn.d.ts` | @react-native-wifi-reborn 的类型声明 |

## 依赖与外部交互

### 外部依赖
- **react-native**: Platform API 用于平台检测

### 运行时交互
- **Android**: 通过 @react-native-wifi-reborn 调用原生 WiFi 扫描 API
- **iOS**: 受限平台，返回合成数据
- **Web**: 浏览器环境，返回模拟数据

### 懒加载策略
- 使用 `require()` 而非 `import` 实现条件加载
- 避免在 Web 构建时打包 Android/iOS 原生模块
- 减少不必要的依赖体积

## 风险、边界与改进建议

### 风险点

1. **平台检测可靠性**
   - 依赖 `Platform.OS` 的值，如果 React Native 环境异常可能出错
   - **建议**: 添加平台值校验和降级处理

2. **懒加载类型安全**
   - `require()` 返回 `any` 类型，缺乏编译时检查
   - **建议**: 添加类型断言或验证

3. **模块循环依赖风险**
   - 如果平台实现文件错误导入本文件会导致循环依赖
   - **缓解**: 平台文件仅导入类型，不导入单例

### 边界情况

1. **平台扩展性**
   - 当前仅支持 android/ios/web 三种平台
   - 新增平台（如 macOS、Windows）需要修改代码

2. **服务端渲染 (SSR)**
   - 在 SSR 环境中 `Platform.OS` 可能不存在
   - **建议**: 添加环境检测

### 改进建议

1. **添加平台验证**
```typescript
function getPlatformService(): RssiService {
  const platform = Platform.OS;
  if (platform === 'android') {
    return require('./rssi.service.android').rssiService;
  } else if (platform === 'ios') {
    return require('./rssi.service.ios').rssiService;
  } else if (platform === 'web') {
    return require('./rssi.service.web').rssiService;
  }
  console.warn(`[RssiService] Unsupported platform: ${platform}, falling back to web`);
  return require('./rssi.service.web').rssiService;
}
```

2. **添加服务健康检查接口**
```typescript
interface RssiService {
  startScanning(intervalMs: number): void;
  stopScanning(): void;
  subscribe(listener: (networks: WifiNetwork[]) => void): () => void;
  isAvailable(): boolean;  // 新增：检查平台是否支持扫描
}
```

3. **统一错误处理**
```typescript
interface RssiScanError {
  code: 'PERMISSION_DENIED' | 'SCAN_FAILED' | 'TIMEOUT';
  message: string;
}

interface RssiService {
  subscribe(listener: (networks: WifiNetwork[]) => void): () => void;
  onError?(handler: (error: RssiScanError) => void): () => void;
}
```

4. **支持扫描配置**
```typescript
interface ScanOptions {
  intervalMs: number;
  minSignalLevel?: number;  // 过滤弱信号
  ssidFilter?: string[];    // 只扫描指定 SSID
}

interface RssiService {
  startScanning(options: ScanOptions): void;
}
```

5. **添加扫描状态查询**
```typescript
interface RssiService {
  isScanning(): boolean;
  getLastScanTime(): number | null;
}
```
