# rssi.service.test.ts 深度研究文档

## 文件基本信息
- **文件路径**: `ui/mobile/src/__tests__/services/rssi.service.test.ts`
- **文件大小**: 3,057 bytes
- **测试目标**: `ui/mobile/src/services/rssi.service.ts` (及平台特定实现)
- **测试框架**: Jest (jsdom 环境)

---

## 场景与职责

### 测试场景
本测试文件针对移动端应用的 **WiFi RSSI（信号强度）扫描服务** 进行单元测试。RSSI 数据是 WiFi 感知（WiFi Sensing）系统的核心输入，用于人体姿态估计和存在检测。

### 核心职责
1. **跨平台 WiFi 扫描**: 支持 Android（真实扫描）、iOS（受限）、Web（模拟数据）
2. **发布-订阅模式**: 提供事件订阅机制，支持多组件监听扫描结果
3. **扫描生命周期管理**: 控制扫描的开始、停止和间隔配置
4. **数据规范化**: 统一不同平台的 WiFi 网络数据格式

### 平台差异处理
| 平台 | 实现文件 | 行为 |
|------|----------|------|
| Android | `rssi.service.android.ts` | 使用 `@react-native-wifi-reborn` 进行真实扫描 |
| iOS | `rssi.service.ios.ts` | 返回模拟数据（iOS 限制 WiFi 扫描 API） |
| Web | `rssi.service.web.ts` | 返回合成数据用于开发和测试 |

---

## 功能点目的

### 1. subscribe / unsubscribe - 订阅机制
**目的**: 实现观察者模式，允许多个组件同时接收 WiFi 扫描结果。

**测试覆盖**:
- 订阅返回取消订阅函数
- 未启动扫描时监听器不被调用
- 取消订阅后不再接收数据

### 2. startScanning / stopScanning - 扫描控制
**目的**: 管理 WiFi 扫描的生命周期，控制扫描频率。

**测试覆盖**:
- 启动扫描后立即发送一次数据（Web 实现）
- 扫描结果包含 ssid、level 等必要字段
- 停止扫描后不再发送新数据

### 3. 数据格式验证
**目的**: 确保扫描结果符合 `WifiNetwork` 接口规范。

**测试覆盖**:
- 返回数组格式
- 数组非空
- 每个网络对象包含 ssid 和 level 属性

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                     RssiService 架构                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              平台检测 (rssi.service.ts)                  │  │
│   │   Platform.OS === 'android' ? require('.android')        │  │
│   │   Platform.OS === 'ios'     ? require('.ios')            │  │
│   │   : require('.web')                                      │  │
│   └────────────────────┬────────────────────────────────────┘  │
│                        │                                         │
│           ┌────────────┼────────────┐                           │
│           ▼            ▼            ▼                           │
│   ┌──────────────┐ ┌────────┐ ┌────────────┐                   │
│   │   Android    │ │  iOS   │ │    Web     │                   │
│   │ 真实 WiFi扫描 │ │ 模拟数据 │ │  合成数据   │                   │
│   └──────┬───────┘ └───┬────┘ └─────┬──────┘                   │
│          │             │            │                           │
│          └─────────────┴────────────┘                           │
│                        │                                         │
│                        ▼                                         │
│              ┌─────────────────┐                                │
│              │  broadcast()    │                                │
│              │  通知所有监听器  │                                │
│              └─────────────────┘                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 数据结构

#### WifiNetwork 接口
```typescript
interface WifiNetwork {
  ssid: string;      // WiFi 网络名称
  bssid?: string;    // MAC 地址（可选）
  level: number;     // 信号强度（dBm，负值）
}
```

#### RssiService 接口
```typescript
interface RssiService {
  startScanning(intervalMs: number): void;           // 启动定时扫描
  stopScanning(): void;                              // 停止扫描
  subscribe(listener: (networks: WifiNetwork[]) => void): () => void;  // 订阅
}
```

### Web 实现细节

```typescript
class WebRssiService implements RssiService {
  startScanning(intervalMs: number): void {
    console.warn('Web RSSI scanning not available; returning synthetic network data.');
    // 立即广播一次
    this.broadcast([{ ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 }]);
    // 设置定时器
    this.timer = setInterval(() => {
      this.broadcast([...]);
    }, intervalMs);
  }
}
```

---

## 关键代码路径与文件引用

### 被测文件
```
ui/mobile/src/services/rssi.service.ts          # 入口文件（平台分发）
ui/mobile/src/services/rssi.service.web.ts      # Web 实现
ui/mobile/src/services/rssi.service.android.ts  # Android 实现
ui/mobile/src/services/rssi.service.ios.ts      # iOS 实现
```

### 平台特定实现对比

| 特性 | Android | iOS | Web |
|------|---------|-----|-----|
| 真实扫描 | ✅ | ❌ | ❌ |
| 依赖库 | `@react-native-wifi-reborn` | 无 | 无 |
| 权限要求 | `ACCESS_FINE_LOCATION` | 无 | 无 |
| 数据格式 | 原生映射 | 硬编码 | 硬编码 |
| BSSID 支持 | ✅ | ❌ | ✅ |

### Android 原生数据映射
```typescript
private async scanOnce(): Promise<void> {
  const results = await WifiManager.loadWifiList();
  const mapped = results.map((item) => ({
    ssid: item.SSID || '',
    bssid: item.BSSID,
    level: typeof item.level === 'number' 
      ? item.level 
      : typeof item.levelDbm === 'number' 
        ? item.levelDbm 
        : -100,  // 默认值
  }));
}
```

---

## 依赖与外部交互

### 运行时依赖
| 依赖 | 平台 | 用途 |
|------|------|------|
| react-native | All | Platform.OS 检测 |
| @react-native-wifi-reborn | Android | WiFi 扫描原生模块 |

### 调用方
- **设备发现组件**: 扫描附近 WiFi 寻找 DensePose 设备
- **信号质量监控**: 实时监控 RSSI 变化
- **校准向导**: 帮助用户优化设备位置

### 权限要求（Android）
```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. iOS 功能受限
**风险**: iOS 不提供公共 WiFi 扫描 API，只能使用 NEHotspotConfiguration（需特殊权限）或返回模拟数据。
**当前处理**: 返回固定模拟数据
**建议**: 考虑使用 CoreLocation 的 CLBeaconRegion 作为替代方案

#### 2. Android 权限模型变化
**风险**: Android 10+ 需要 `ACCESS_FINE_LOCATION`，Android 12+ 需要 `NEARBY_WIFI_DEVICES`
**当前处理**: 未在代码中处理权限请求
**建议**: 添加权限检查和请求流程

#### 3. 内存泄漏风险
**风险**: 组件卸载时未自动停止扫描
```typescript
// 风险代码
useEffect(() => {
  rssiService.startScanning(1000);
  // 缺少 cleanup
}, []);
```
**建议**: 提供 React Hook 封装，自动处理生命周期

### 边界情况

| 场景 | 当前行为 | 风险等级 |
|------|----------|----------|
| 多次调用 startScanning | 先 stop 再 start（Android） | 低 |
| 空监听器数组 | 正常执行，无通知 | 低 |
| 监听器抛出异常 | 被 try-catch 捕获，其他监听器继续 | 低 |
| 扫描间隔为 0 | 可能导致高频扫描 | 中 |
| Android 权限被拒绝 | 抛出异常，广播空数组 | 中 |

### 改进建议

#### 1. 添加权限管理
```typescript
async function checkAndRequestPermission(): Promise<boolean> {
  if (Platform.OS !== 'android') return true;
  const granted = await PermissionsAndroid.request(
    PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION
  );
  return granted === PermissionsAndroid.RESULTS.GRANTED;
}
```

#### 2. 提供 React Hook 封装
```typescript
export function useRssiScanning(intervalMs: number) {
  const [networks, setNetworks] = useState<WifiNetwork[]>([]);
  
  useEffect(() => {
    const unsub = rssiService.subscribe(setNetworks);
    rssiService.startScanning(intervalMs);
    return () => {
      unsub();
      rssiService.stopScanning();
    };
  }, [intervalMs]);
  
  return networks;
}
```

#### 3. 添加扫描质量指标
```typescript
interface ScanQuality {
  networkCount: number;
  averageLevel: number;
  scanTimestamp: number;
  isStale: boolean;
}
```

#### 4. 支持扫描配置
```typescript
interface ScanOptions {
  intervalMs: number;
  minSignalLevel?: number;  // 过滤弱信号
  ssidFilter?: string[];     // 只扫描特定 SSID
}
```

### 测试改进建议
1. **添加 Android 模拟测试**: 使用 jest.mock 模拟 `@react-native-wifi-reborn`
2. **添加权限测试**: 验证权限拒绝时的行为
3. **添加性能测试**: 验证高频扫描不会导致内存泄漏
4. **添加边界测试**: intervalMs = 0, 负数, 极大值

---

## 总结

`rssi.service.test.ts` 主要测试了 Web 平台的 RSSI 服务实现，验证了订阅机制和扫描生命周期。该服务采用平台适配器模式，但 iOS 和 Web 实现为模拟数据，只有 Android 支持真实扫描。建议添加权限管理和 React Hook 封装，提升开发体验和健壮性。
