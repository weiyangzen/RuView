# rssi.service.web.ts 深度研究文档

## 场景与职责

`rssi.service.web.ts` 是 WiFi DensePose 移动端应用在 Web 平台的 RSSI 服务实现。由于浏览器环境无法访问底层 WiFi 硬件，该实现返回模拟的 WiFi 网络数据，主要用于开发调试、自动化测试和 Web 端功能演示。

**核心职责：**
- 提供与 Android/iOS 平台一致的 RssiService 接口
- 在 Web 浏览器环境返回模拟 WiFi 数据
- 支持开发调试和自动化测试
- 提供比 iOS 更丰富的模拟场景（多网络、不同信号强度）

## 功能点目的

### 1. 接口兼容性
- 实现与 Android/iOS 相同的 `RssiService` 接口
- 确保业务代码可以无缝跨平台运行

### 2. 丰富模拟数据
- 返回多条模拟网络数据（WiFi-DensePose, WiFi-Guest）
- 不同信号强度（-55 dBm, -72 dBm）
- 包含 BSSID 信息（iOS 不提供）

### 3. 开发调试支持
- 在控制台输出警告信息，告知开发者使用模拟数据
- 便于区分真实和模拟环境

### 4. 测试支持
- 为 Jest 测试提供可预测的模拟数据
- 支持测试扫描、订阅、取消订阅等功能

## 具体技术实现

### 关键流程

#### 扫描启动流程
```
1. 调用 startScanning(intervalMs)
2. 输出警告日志："Web RSSI scanning not available"
3. 先执行 stopScanning() 清理已有定时器
4. 立即广播一次模拟数据（单网络）
5. 设置 setInterval 周期性广播完整模拟数据（多网络）
```

#### 数据生成
```
首次广播（立即）：
[
  { ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 }
]

周期性广播：
[
  { ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 },
  { ssid: 'WiFi-Guest', bssid: 'AA:BB:CC:DD:EE:02', level: -72 }
]
```

### 数据结构

```typescript
// 应用标准 WiFi 网络数据
interface WifiNetwork {
  ssid: string;        // 网络名称
  bssid?: string;      // MAC 地址
  level: number;       // 信号强度 dBm
}

// Web RSSI 服务实现
class WebRssiService implements RssiService {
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
  console.warn('Web RSSI scanning not available; returning synthetic network data.');
  this.stopScanning();
  this.timer = setInterval(() => {
    this.broadcast([
      { ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 },
      { ssid: 'WiFi-Guest', bssid: 'AA:BB:CC:DD:EE:02', level: -72 },
    ]);
  }, intervalMs);
  // 首次广播单网络
  this.broadcast([
    { ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 },
  ]);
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
- `/home/sansha/Github/RuView/ui/mobile/src/services/rssi.service.web.ts` (46 行)

### 依赖文件
| 路径 | 用途 |
|------|------|
| `./rssi.service` | 导入 RssiService 接口和 WifiNetwork 类型 |

### 被调用
| 路径 | 说明 |
|------|------|
| `rssi.service.ts` | 通过懒加载在 Web 平台导入本文件 |

### 调用方
| 路径 | 用途 |
|------|------|
| `App.tsx` | 应用启动时根据设置启用扫描 |
| `src/hooks/useRssiScanner.ts` | React Hook 封装 |

### 测试文件
| 路径 | 说明 |
|------|------|
| `src/__tests__/services/rssi.service.test.ts` | 单元测试（96行），测试 Web 实现 |
| `src/__tests__/hooks/useRssiScanner.test.ts` | Hook 测试 |

## 依赖与外部交互

### 外部依赖
- 无外部原生模块依赖
- 仅依赖 TypeScript 类型定义
- 依赖浏览器环境的 `setInterval`/`clearInterval`

### Web 平台限制说明

**为什么浏览器不能扫描 WiFi？**

1. **安全沙箱**
   - 浏览器运行在严格的安全沙箱中
   - 无法访问底层网络硬件信息

2. **隐私保护**
   - WiFi 扫描可用于位置追踪
   - Web 标准有意限制此功能

3. **无相关 Web API**
   - 不存在获取周围 WiFi 网络的标准 Web API
   - 即使是 Chrome OS 的专用 API 也已被废弃

**未来可能的标准：**
- WICG 曾讨论过 Network Information API
- 但获取 WiFi 列表的功能不在考虑范围内

## 风险、边界与改进建议

### 风险点

1. **与真实数据差异**
   - 模拟数据是静态的，不反映真实环境变化
   - 可能导致开发环境与生产环境行为不一致
   - **建议**: 添加随机波动模拟真实信号变化

2. **首次与后续数据不一致**
   - 首次广播单网络，后续广播多网络
   - 可能导致 UI 闪烁或逻辑错误
   - **建议**: 统一首次和后续的数据格式

3. **硬编码数据**
   - SSID、BSSID、信号强度都是硬编码
   - 无法测试不同场景（弱信号、无网络等）

### 边界情况

1. **扫描间隔**
   - 任意 intervalMs 都接受，包括 0
   - **建议**: 添加最小间隔限制（如 100ms）

2. **浏览器兼容性**
   - `console.warn` 在某些浏览器可能被禁用
   - `setInterval` 在后台标签页可能被节流

3. **内存泄漏**
   - 如果组件反复挂载/卸载，可能累积监听器
   - 但取消订阅机制正常工作

### 改进建议

1. **统一数据格式**
```typescript
startScanning(intervalMs: number): void {
  console.warn('Web RSSI scanning not available; returning synthetic network data.');
  this.stopScanning();
  
  const networks = [
    { ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 },
    { ssid: 'WiFi-Guest', bssid: 'AA:BB:CC:DD:EE:02', level: -72 },
  ];
  
  // 统一首次和后续数据
  this.broadcast(networks);
  this.timer = setInterval(() => {
    this.broadcast(networks);
  }, intervalMs);
}
```

2. **添加信号波动模拟**
```typescript
private generateSyntheticNetworks(): WifiNetwork[] {
  const baseNetworks = [
    { ssid: 'WiFi-DensePose', bssid: 'AA:BB:CC:DD:EE:01', level: -55 },
    { ssid: 'WiFi-Guest', bssid: 'AA:BB:CC:DD:EE:02', level: -72 },
  ];
  
  // 添加随机波动（±5 dBm）
  return baseNetworks.map(n => ({
    ...n,
    level: n.level + (Math.random() * 10 - 5),
  }));
}
```

3. **支持场景配置**
```typescript
interface SimulationScenario {
  name: string;
  networks: WifiNetwork[];
}

class WebRssiService implements RssiService {
  private scenarios: SimulationScenario[] = [
    { name: 'default', networks: [...] },
    { name: 'weak-signal', networks: [...] },
    { name: 'no-network', networks: [] },
  ];
  private currentScenario = 'default';
  
  setScenario(name: string): void {
    this.currentScenario = name;
  }
}
```

4. **添加合成数据标记**
```typescript
interface WifiNetwork {
  ssid: string;
  bssid?: string;
  level: number;
  synthetic: true;  // Web 平台始终为 true
}
```

5. **支持动态配置**
```typescript
// 通过 localStorage 配置模拟数据
private loadConfigFromStorage(): WifiNetwork[] {
  const config = localStorage.getItem('wifi_simulation_config');
  if (config) {
    return JSON.parse(config);
  }
  return this.defaultNetworks;
}
```

6. **改进测试支持**
```typescript
// 导出配置接口供测试使用
export interface WebRssiServiceConfig {
  networks: WifiNetwork[];
  intervalMs?: number;
}

export function createWebRssiService(config: WebRssiServiceConfig): WebRssiService {
  const service = new WebRssiService();
  service.configure(config);
  return service;
}
```

7. **添加调试面板支持**
```typescript
// 暴露到 window 供浏览器控制台调试
if (typeof window !== 'undefined') {
  (window as any).__rssiService = {
    getNetworks: () => this.lastBroadcastNetworks,
    setCustomNetworks: (networks: WifiNetwork[]) => { /* ... */ },
  };
}
```
