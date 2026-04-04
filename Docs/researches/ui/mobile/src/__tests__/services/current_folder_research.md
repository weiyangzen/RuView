# ui/mobile/src/__tests__/services 研究文档

## 1. 场景与职责

### 1.1 目录定位
`ui/mobile/src/__tests__/services/` 是 RuView 项目移动端 UI 的服务层单元测试目录，对应被测代码位于 `ui/mobile/src/services/`。该目录包含 4 个测试文件，覆盖移动应用核心服务层的 HTTP 通信、WebSocket 实时数据、WiFi RSSI 扫描和模拟数据生成四大功能模块。

### 1.2 业务场景
该服务层支撑的是一个基于 WiFi CSI (Channel State Information) 的无线感知应用，主要功能包括：
- **人体姿态检测**：通过 WiFi 信号变化检测人体存在、动作和姿态
- **生命体征监测**：监测呼吸频率和心率等生理指标
- **实时数据流**：通过 WebSocket 接收后端 sensing server 的实时数据
- **WiFi 扫描**：扫描周围 WiFi 网络 RSSI 信号强度
- **离线模拟**：在无后端连接时提供模拟数据用于 UI 开发和演示

### 1.3 测试职责
测试文件负责验证以下核心行为：
| 测试文件 | 被测服务 | 核心职责 |
|---------|---------|---------|
| `api.service.test.ts` | `api.service.ts` | HTTP API 调用、URL 构建、错误处理、重试机制 |
| `ws.service.test.ts` | `ws.service.ts` | WebSocket 连接管理、状态转换、模拟模式、重连逻辑 |
| `rssi.service.test.ts` | `rssi.service.ts` | WiFi RSSI 扫描订阅/发布、平台适配（web 环境） |
| `simulation.service.test.ts` | `simulation.service.ts` | 模拟数据生成算法、数据格式验证 |

---

## 2. 功能点目的

### 2.1 API Service (`api.service.ts`)
**目的**：封装所有 HTTP 通信，提供统一的 REST API 访问接口。

**关键功能**：
- **动态 Base URL**：支持运行时切换服务器地址
- **自动重试**：失败时最多重试 2 次
- **错误标准化**：将 axios 错误、原生 Error、未知错误统一为 `ApiError` 格式
- **便捷方法**：提供 `getStatus()`、`getZones()`、`getFrames()` 等业务方法

**测试覆盖点**：
- URL 拼接逻辑（处理尾部斜杠、绝对 URL、空 baseUrl）
- GET/POST 请求方法
- 错误规范化（axios 错误、普通 Error、字符串错误）
- 重试机制（失败 3 次后抛出、第 2 次成功恢复）

### 2.2 WebSocket Service (`ws.service.ts`)
**目的**：管理 WebSocket 连接，提供实时数据流订阅机制，支持连接失败后的降级模拟模式。

**关键功能**：
- **协议自适应**：HTTP → WS, HTTPS → WSS 自动转换
- **智能重连**：指数退避重连策略（1s, 2s, 4s, 8s, 16s... 最大 10 次）
- **模拟降级**：连接失败或空 URL 时自动切换到模拟数据模式
- **状态管理**：通过 `poseStore` 同步连接状态（disconnected/connecting/connected/simulated）

**测试覆盖点**：
- `buildWsUrl` 私有方法的行为（端口保持、协议升级、WSS 输入）
- 空 URL 时进入模拟模式
- 订阅/取消订阅机制
- 断开连接后状态重置

### 2.3 RSSI Service (`rssi.service.ts` + 平台实现)
**目的**：跨平台 WiFi RSSI 扫描，支持 Android、iOS、Web 三端。

**架构设计**：
- 主文件 `rssi.service.ts`：定义接口 `RssiService` 和 `WifiNetwork`，运行时根据 `Platform.OS` 懒加载对应实现
- `rssi.service.android.ts`：使用 `@react-native-wifi-reborn` 调用原生 WiFi 扫描
- `rssi.service.ios.ts`：iOS 暂不支持真实扫描，返回固定模拟数据
- `rssi.service.web.ts`：Web 环境返回固定模拟数据

**测试覆盖点**：
- 订阅返回取消订阅函数
- 开始扫描后数据推送给订阅者
- 停止扫描后不再推送数据
- 取消订阅后不再接收数据

### 2.4 Simulation Service (`simulation.service.ts`)
**目的**：生成逼真的模拟感知数据，用于离线开发、演示和测试。

**数据模型**：
- 基于时间戳的周期性正弦波生成 RSSI、方差、运动频带、呼吸频带
- 20x20 信号场网格，使用高斯分布模拟人体存在的热力图
- 动态生命体征（呼吸 12-24 BPM，心率 58-96 BPM）
- 分类结果（absent/present_still/active）

**测试覆盖点**：
- 返回数据符合 `SensingFrame` 类型结构
- 信号场数值范围 [0, 1]
- 不同时间戳生成不同数据
- 自定义时间戳参数支持

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 API 请求流程 (`api.service.ts`)
```
get/post(path) 
  → requestWithRetry(config, retries=2)
    → client.request({...config, url: buildUrl(path)})
      ← 成功: 返回 response.data
      ← 失败: retries > 0 ? 递归重试 : throw normalizeError(error)
```

**URL 构建规则**：
```typescript
private buildUrl(path: string): string {
  if (!this.baseUrl) return path;
  if (path.startsWith('http://') || path.startsWith('https://')) return path;
  const normalized = this.baseUrl.replace(/\/$/, '');
  return `${normalized}${path.startsWith('/') ? path : `/${path}`}`;
}
```

**错误标准化**：
| 错误类型 | 处理逻辑 |
|---------|---------|
| AxiosError | 提取 response.data.message → ApiError.message |
| Error | 使用 error.message |
| unknown | 返回 'Unknown error' |

#### 3.1.2 WebSocket 连接流程 (`ws.service.ts`)
```
connect(url)
  → url 为空 ? 进入模拟模式
  → 已有连接 ? 直接返回
  → buildWsUrl(url) 生成 WS URL
  → new WebSocket(endpoint)
    → onopen: 状态改为 connected, 停止模拟
    → onmessage: 解析 JSON → 广播给所有 listeners
    → onclose: 清理 ws, active ? scheduleReconnect() : 状态改为 disconnected
    → onerror: 忽略（由 onclose 处理）
```

**重连策略**：
```typescript
private scheduleReconnect(): void {
  if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
    this.handleStatusChange('simulated');
    this.startSimulation();
    return;
  }
  const delay = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
  // 1s, 2s, 4s, 8s, 16s, 16s, ... (最大 10 次)
  this.reconnectTimer = setTimeout(() => this.connect(this.targetUrl), delay);
}
```

**URL 协议转换**：
```typescript
private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
  return `${proto}//${parsed.host}/ws/sensing`;
}
```

#### 3.1.3 RSSI 扫描流程
**Android 实现**：
```
startScanning(intervalMs)
  → stopScanning() 清理旧定时器
  → scanOnce() 立即执行一次
  → setInterval(scanOnce, intervalMs)

scanOnce()
  → WifiManager.loadWifiList() 
  → 映射 NativeWifiNetwork → WifiNetwork
  → broadcast(mapped.filter(n => n.ssid.length > 0))
```

**Web/iOS 实现**：
- Web：返回固定模拟数据 `[{ssid: 'WiFi-DensePose', level: -55}, ...]`
- iOS：返回固定模拟数据 `[{ssid: 'WiFi-DensePose', level: -60}]`

#### 3.1.4 模拟数据生成流程
```
generateSimulatedData(timeMs)
  → t = timeMs / 1000
  → 计算基础 RSSI: -45 + sin(t * 0.5) * 3
  → 计算方差、运动频带、呼吸频带（正弦波组合）
  → 判断存在性/活动性
  → 生成 20x20 信号场（高斯分布叠加）
  → 计算生命体征（呼吸、心率 BPM）
  → 组装 SensingFrame 返回
```

**信号场生成算法**：
```typescript
for (z = 0..19, x = 0..19) {
  let value = 基础背景场;  // 基于距离中心的衰减
  value += 高斯(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);  // 身体位置
  value += 高斯(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);  // 呼吸波动
  if (!isPresent) value *= 0.7;  // 无人时衰减
  values.push(clamp(value, 0, 1));
}
```

### 3.2 数据结构

#### 3.2.1 SensingFrame（核心数据帧）
```typescript
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'simulated' | string;
  tick: number;
  nodes: SensingNode[];           // WiFi 节点数据
  features: FeatureSet;           // CSI 特征
  classification: Classification; // 分类结果
  signal_field: SignalField;      // 2D/3D 信号场
  vital_signs?: VitalsData;       // 生命体征
  estimated_persons?: number;     // 估计人数
}
```

#### 3.2.2 FeatureSet（CSI 特征集）
```typescript
interface FeatureSet {
  mean_rssi: number;           // 平均 RSSI (dBm)
  variance: number;            // 信号方差
  motion_band_power: number;   // 运动频带能量
  breathing_band_power: number;// 呼吸频带能量
  spectral_entropy: number;    // 频谱熵
  std?: number;                // 标准差
  dominant_freq_hz?: number;   // 主导频率
  change_points?: number;      // 变化点数量
  spectral_power?: number;     // 总频谱能量
}
```

#### 3.2.3 ConnectionStatus（连接状态）
```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

### 3.3 协议与通信

#### 3.3.1 HTTP API 协议
| 端点 | 方法 | 用途 |
|-----|------|------|
| `/api/v1/pose/status` | GET | 获取系统状态 |
| `/api/v1/pose/zones` | GET | 获取检测区域配置 |
| `/api/v1/pose/frames?limit=N` | GET | 获取历史帧数据 |

#### 3.3.2 WebSocket 协议
- **路径**: `/ws/sensing`
- **消息格式**: JSON，`SensingFrame` 结构
- **心跳**: 无显式心跳，依赖 TCP 层

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件结构
```
ui/mobile/src/__tests__/services/
├── api.service.test.ts      # 185 行，10 个测试用例
├── ws.service.test.ts       # 169 行，7 个测试用例
├── rssi.service.test.ts     # 96 行，6 个测试用例
└── simulation.service.test.ts # 88 行，10 个测试用例
```

### 4.2 被测服务文件
```
ui/mobile/src/services/
├── api.service.ts           # HTTP 服务封装
├── ws.service.ts            # WebSocket 服务
├── simulation.service.ts    # 模拟数据生成
├── rssi.service.ts          # RSSI 服务入口（平台分发）
├── rssi.service.android.ts  # Android 原生实现
├── rssi.service.ios.ts      # iOS 模拟实现
└── rssi.service.web.ts      # Web 模拟实现
```

### 4.3 依赖类型定义
```
ui/mobile/src/types/
├── api.ts                   # PoseStatus, ZoneConfig, HistoricalFrames, ApiError
└── sensing.ts               # SensingFrame, FeatureSet, Classification, ConnectionStatus
```

### 4.4 依赖常量
```
ui/mobile/src/constants/
├── api.ts                   # API 路径常量
├── websocket.ts             # WS_PATH, RECONNECT_DELAYS, MAX_RECONNECT_ATTEMPTS
└── simulation.ts            # 模拟参数常量
```

### 4.5 依赖 Store
```
ui/mobile/src/stores/
├── poseStore.ts             # WebSocket 状态同步目标
└── settingsStore.ts         # serverUrl, rssiScanEnabled 等配置
```

### 4.6 依赖 Hooks（调用方）
```
ui/mobile/src/hooks/
├── usePoseStream.ts         # 使用 wsService
├── useRssiScanner.ts        # 使用 rssiService
└── useServerReachability.ts # 使用 apiService
```

### 4.7 测试基础设施
```
ui/mobile/
├── jest.config.js           # Jest 配置
├── jest.setup.ts            # 测试后设置（mock 定义）
├── jest.setup.pre.js        # 测试前设置（全局变量保护）
└── src/__tests__/__mocks__/ # 手动 mock
    ├── getBundleUrl.js
    └── importMetaRegistry.js
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 用途 | 被测服务 |
|-----|------|---------|
| `axios` | HTTP 客户端 | `api.service.ts` |
| `zustand` | 状态管理 | `ws.service.ts` (poseStore) |
| `@react-native-wifi-reborn` | Android WiFi 扫描 | `rssi.service.android.ts` |
| `react-native` | Platform.OS 平台判断 | `rssi.service.ts` |

### 5.2 测试 Mock 策略

#### 5.2.1 axios Mock (`api.service.test.ts`)
```typescript
jest.mock('axios', () => {
  const mockAxiosInstance = { request: jest.fn() };
  const mockAxios = {
    create: jest.fn(() => mockAxiosInstance),
    isAxiosError: jest.fn(),
    __mockInstance: mockAxiosInstance,
  };
  return { __esModule: true, default: mockAxios, ...mockAxios };
});
```

#### 5.2.2 WebSocket Mock (`ws.service.test.ts`)
```typescript
class MockWebSocket {
  static OPEN = 1;
  static CONNECTING = 0;
  readyState = 0;
  onopen: (() => void) | null = null;
  onclose: (() => void) | null = null;
  // ...
}
globalThis.WebSocket = MockWebSocket as any;
```

#### 5.2.3 Store Mock (`ws.service.test.ts`)
```typescript
jest.mock('@/stores/poseStore', () => ({
  usePoseStore: {
    getState: jest.fn(() => ({
      setConnectionStatus: jest.fn(),
    })),
  },
}));
```

#### 5.2.4 Platform Mock (`rssi.service.test.ts`)
```typescript
jest.mock('react-native', () => {
  const RN = jest.requireActual('react-native');
  return {
    ...RN,
    Platform: { ...RN.Platform, OS: 'web' },
  };
});
```

#### 5.2.5 全局 Mock (`jest.setup.ts`)
```typescript
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);
jest.mock('react-native-wifi-reborn', () => ({
  loadWifiList: jest.fn(async () => []),
}));
jest.mock('react-native-reanimated', () =>
  require('react-native-reanimated/mock')
);
```

### 5.3 模块隔离策略

`ws.service.test.ts` 和 `rssi.service.test.ts` 使用 `jest.isolateModules()` 确保每个测试用例获得全新的服务实例，避免状态污染：

```typescript
function createWsService() {
  let service: any;
  jest.isolateModules(() => {
    service = require('@/services/ws.service').wsService;
  });
  return service;
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 WebSocket 端口硬编码历史问题
**风险描述**：测试文件 `ws.service.test.ts` 中明确提到一个关键 bug-fix 验证，说明历史上存在端口 3001 硬编码问题。

**测试防护**：
```typescript
// 验证端口不是硬编码的 3001
for (const url of capturedUrls) {
  expect(url).not.toContain(':3001');
}
```

**当前实现**：`buildWsUrl` 正确地从输入 URL 提取 host（包含端口），不再硬编码。

#### 6.1.2 iOS RSSI 扫描未实现
**风险描述**：`rssi.service.ios.ts` 仅返回固定模拟数据，无法提供真实的 WiFi 扫描功能。

**影响范围**：iOS 设备上 RSSI 功能不可用，仅用于演示。

#### 6.1.3 WebSocket 消息解析容错
**风险描述**：`ws.service.ts` 中消息解析失败时静默忽略：
```typescript
try {
  const frame = JSON.parse(raw) as SensingFrame;
  this.listeners.forEach((listener) => listener(frame));
} catch {
  // ignore malformed frames
}
```

**潜在问题**：恶意或异常数据可能导致数据丢失且无日志记录。

### 6.2 边界条件

#### 6.2.1 API Service 边界
| 边界条件 | 当前行为 |
|---------|---------|
| baseUrl 为 null | 通过 `url ?? ''` 回退到空字符串 |
| baseUrl 尾部斜杠 | 正则替换 `/\/$/` 去除 |
| path 以 http 开头 | 直接返回 path，忽略 baseUrl |
| 重试次数耗尽 | 抛出标准化错误 |

#### 6.2.2 WebSocket Service 边界
| 边界条件 | 当前行为 |
|---------|---------|
| url 为空字符串 | 进入模拟模式 |
| 重复 connect 调用 | 检查 readyState，避免重复连接 |
| 正常关闭 (code 1000) | 状态改为 disconnected，不重连 |
| 异常关闭 | 触发指数退避重连 |
| 重连次数耗尽 | 降级到模拟模式 |

#### 6.2.3 RSSI Service 边界
| 边界条件 | 当前行为 |
|---------|---------|
| Android 扫描失败 | broadcast([]) 空数组 |
| SSID 为空字符串 | filter(n => n.ssid.length > 0) 过滤 |
| level/levelDbm 不存在 | 默认 -100 |

### 6.3 改进建议

#### 6.3.1 测试覆盖增强
1. **API Service**：
   - 添加超时场景测试
   - 测试 `getStatus()`、`getZones()`、`getFrames()` 等具体业务方法
   - 测试并发请求场景

2. **WebSocket Service**：
   - 添加重连次数耗尽后的模拟模式测试
   - 测试消息解析失败时的错误处理
   - 测试网络恢复后从模拟模式切换回真实连接

3. **RSSI Service**：
   - 当前仅测试 web 实现，建议添加 Android 实现的单元测试（需更复杂的 native mock）
   - 测试扫描频率边界（intervalMs 极小或极大）

4. **Simulation Service**：
   - 测试信号场数值分布的统计特性
   - 测试长时间运行的数值稳定性（避免浮点溢出）

#### 6.3.2 代码质量改进
1. **错误日志**：WebSocket 消息解析失败时应记录 warn 日志，便于调试
2. **类型安全**：`rssi.service.ts` 使用 `require()` 动态加载，建议添加类型断言
3. **资源清理**：`ws.service.ts` 中 `disconnect()` 后 listeners 集合未清空，可能导致内存泄漏
4. **测试隔离**：`api.service.test.ts` 使用全局单例，建议改用 `isolateModules` 模式

#### 6.3.3 架构优化
1. **配置外置**：重试次数、重连延迟等参数可从常量文件移到可配置项
2. **事件总线**：考虑使用事件总线替代直接调用 `poseStore.getState()`，降低耦合
3. **健康检查**：API Service 可添加健康检查端点轮询，与 WebSocket 状态联动

### 6.4 测试执行

```bash
cd /home/sansha/Github/RuView/ui/mobile
npm test -- --testPathPattern="services"
```

预期输出：所有 33 个测试用例通过（api: 10, ws: 7, rssi: 6, simulation: 10）。
