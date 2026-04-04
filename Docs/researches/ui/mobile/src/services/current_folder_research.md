# ui/mobile/src/services 深度研究文档

**研究范围**: `ui/mobile/src/services/` 目录及其上下文依赖  
**研究执行器**: kimi (k2p5)  
**文档生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 模块定位

`services/` 目录是 WiFi-DensePose Mobile 应用的核心服务层，负责处理所有与外部系统的数据交互。该层位于 React Native 应用的数据流底层，向上通过 React Hooks 和 Zustand Store 为 UI 组件提供数据，向下对接：

- **HTTP REST API**: 后端姿态检测服务（Rust/Python 后端）
- **WebSocket 实时流**: 感知数据实时推送
- **原生 WiFi 扫描**: Android/iOS 设备的 RSSI（信号强度）扫描
- **模拟数据生成**: 离线/开发环境下的仿真数据

### 1.2 架构角色

```
┌─────────────────────────────────────────────────────────────┐
│                    UI Layer (Screens)                        │
│  LiveScreen / VitalsScreen / ZonesScreen / MATScreen        │
└───────────────────────────┬─────────────────────────────────┘
                            │ uses
┌───────────────────────────▼─────────────────────────────────┐
│                  Hooks Layer                                 │
│  usePoseStream / useRssiScanner / useServerReachability     │
└───────────────────────────┬─────────────────────────────────┘
                            │ uses
┌───────────────────────────▼─────────────────────────────────┐
│                  Services Layer (本目录)                      │
│  ws.service.ts / api.service.ts / rssi.service.*.ts         │
│  simulation.service.ts                                       │
└───────────────────────────┬─────────────────────────────────┘
                            │ communicates with
┌───────────────────────────▼─────────────────────────────────┐
│              External Systems                                │
│  WebSocket Server / HTTP API / WiFi Hardware                │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

| 服务 | 职责 |
|------|------|
| `api.service.ts` | HTTP 通信、REST API 调用、错误归一化、重试机制 |
| `ws.service.ts` | WebSocket 连接管理、自动重连、模拟模式降级、状态同步 |
| `rssi.service.*.ts` | 跨平台 WiFi RSSI 扫描（Android 原生/iOS 存根/Web 模拟） |
| `simulation.service.ts` | 基于数学模型的感知数据仿真生成 |

---

## 2. 功能点目的

### 2.1 api.service.ts - HTTP 通信服务

**目的**: 提供统一的 HTTP 客户端封装，处理与后端 REST API 的所有通信。

**关键功能**:
- **动态 Base URL**: 支持运行时切换服务器地址（通过 `setBaseUrl`）
- **自动重试**: 失败请求自动重试 2 次（共 3 次尝试）
- **错误归一化**: 将 Axios 错误、原生 Error、未知错误统一为 `ApiError` 格式
- **API 端点封装**: 提供 `getStatus()`, `getZones()`, `getFrames()` 等类型安全方法

### 2.2 ws.service.ts - WebSocket 实时流服务

**目的**: 管理 WebSocket 连接生命周期，确保实时感知数据的可靠传输。

**关键功能**:
- **智能连接管理**: 自动处理连接、断开、重连状态机
- **指数退避重连**: `[1000, 2000, 4000, 8000, 16000]`ms 渐进式重连间隔
- **模拟降级**: 连接失败 10 次后自动切换到模拟数据模式
- **空 URL 处理**: 空字符串 URL 直接启用模拟模式（离线开发）
- **状态同步**: 连接状态实时同步到 `poseStore`

### 2.3 rssi.service.*.ts - 跨平台 WiFi 扫描

**目的**: 提供统一的 WiFi RSSI 扫描接口，屏蔽平台差异。

**平台实现差异**:

| 平台 | 实现文件 | 技术方案 | 数据来源 |
|------|----------|----------|----------|
| Android | `rssi.service.android.ts` | `@react-native-wifi-reborn` 原生模块 | 真实 WiFi 扫描 |
| iOS | `rssi.service.ios.ts` | 存根实现 | 合成固定数据 `[-60 dBm]` |
| Web | `rssi.service.web.ts` | 模拟实现 | 合成多网络数据 |

**统一接口** (`RssiService`):
```typescript
interface RssiService {
  startScanning(intervalMs: number): void;  // 启动定时扫描
  stopScanning(): void;                      // 停止扫描
  subscribe(listener): () => void;           // 订阅扫描结果，返回取消订阅函数
}
```

### 2.4 simulation.service.ts - 感知数据仿真

**目的**: 在离线或连接失败时生成逼真的感知数据，支持 UI 开发和演示。

**数学模型**:
- **高斯分布**: 用于模拟人体位置和呼吸运动的信号场
- **正弦波动**: RSSI、方差、运动/呼吸频带的时变特性
- **空间网格**: 20x20 信号场网格，模拟人体存在的热力图

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 WebSocket 连接与重连流程

```
connect(url)
    │
    ▼
[url为空?] ──Yes──► startSimulation() ──► status='simulated'
    │ No
    ▼
[已连接?] ──Yes──► return (避免重复连接)
    │ No
    ▼
status='connecting'
    │
    ▼
new WebSocket(endpoint)  // buildWsUrl: http://host:port → ws://host:port/ws/sensing
    │
    ├──► onopen ──► reconnectAttempt=0 ──► stopSimulation() ──► status='connected'
    │
    ├──► onmessage ──► JSON.parse ──► 广播给所有 listeners
    │
    └──► onclose ──► [code===1000?] ──Yes──► status='disconnected'
                         │ No
                         ▼
                    scheduleReconnect()
                         │
                         ▼
                    [reconnectAttempt >= 10?] ──Yes──► startSimulation() ──► status='simulated'
                         │ No
                         ▼
                    setTimeout(delay[attempt]) ──► connect(url) 递归重试
```

**关键代码路径** (`ws.service.ts`):
```typescript
// 行 100-105: WebSocket URL 构建
private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
  return `${proto}//${parsed.host}/ws/sensing`;  // 关键：使用与 HTTP 相同端口
}

// 行 115-135: 重连调度
private scheduleReconnect(): void {
  if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
    this.handleStatusChange('simulated');
    this.startSimulation();
    return;
  }
  const delay = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
  this.reconnectAttempt += 1;
  // ...
}
```

#### 3.1.2 RSSI 扫描流程 (Android)

```
startScanning(intervalMs)
    │
    ▼
stopScanning()  // 清理现有定时器
    │
    ▼
scanOnce()  // 立即执行一次
    │
    ▼
setInterval(scanOnce, intervalMs)
    │
    ▼
scanOnce():
    WifiManager.loadWifiList()  // @react-native-wifi-reborn
        │
        ▼
    Map NativeWifiNetwork → WifiNetwork
        { SSID, BSSID, level/levelDbm } → { ssid, bssid, level }
        │
        ▼
    broadcast(filteredNetworks)  // 过滤空 ssid
        │
        ▼
    遍历 listeners Set，异步通知所有订阅者
```

**关键代码路径** (`rssi.service.android.ts`):
```typescript
// 行 37-48: 扫描与数据映射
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
```

#### 3.1.3 API 请求重试流程

```
get(path) / post(path, body)
    │
    ▼
requestWithRetry(config, retriesLeft=2)
    │
    ▼
client.request(config)
    │
    ├──► Success ──► return response.data
    │
    └──► Error ──► [retriesLeft > 0?] ──Yes──► requestWithRetry(config, retriesLeft-1)
                         │ No
                         ▼
                    throw normalizeError(error)
```

### 3.2 数据结构

#### 3.2.1 SensingFrame (感知数据帧)

```typescript
// types/sensing.ts
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'simulated' | string;
  tick: number;
  nodes: SensingNode[];           // WiFi 节点数据
  features: FeatureSet;           // 特征集合
  classification: Classification; // 运动/存在分类
  signal_field: SignalField;      // 2D/3D 信号场
  vital_signs?: VitalsData;       // 生命体征
  estimated_persons?: number;     // 估计人数
}

interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;      // 运动频带能量
  breathing_band_power: number;   // 呼吸频带能量
  spectral_entropy: number;
  dominant_freq_hz?: number;
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}
```

#### 3.2.2 ConnectionStatus (连接状态)

```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

状态流转:
- `disconnected` → `connecting` → `connected` (正常连接)
- `disconnected` → `connecting` → `simulated` (连接失败降级)
- `connected` → `disconnected` (主动断开或连接中断)

#### 3.2.3 ApiError (统一错误格式)

```typescript
interface ApiError {
  message: string;    // 用户可读错误信息
  status?: number;    // HTTP 状态码
  code?: string;      // 错误代码 (如 'ECONNREFUSED')
  details?: unknown;  // 原始错误详情
}
```

### 3.3 协议与通信规范

#### 3.3.1 WebSocket 协议

**连接端点**: `ws://<host>:<port>/ws/sensing`  
**消息格式**: JSON 文本帧  
**心跳机制**: 无显式心跳，依赖 TCP keepalive  
**重连策略**: 指数退避，最大 10 次尝试后降级到模拟模式

#### 3.3.2 HTTP API 端点

| 端点 | 方法 | 用途 | 对应常量 |
|------|------|------|----------|
| `/api/v1/pose/status` | GET | 服务健康状态 | `API_POSE_STATUS_PATH` |
| `/api/v1/pose/frames?limit=N` | GET | 历史帧数据 | `API_POSE_FRAMES_PATH` |
| `/api/v1/pose/zones` | GET | 区域配置 | `API_POSE_ZONES_PATH` |

#### 3.3.3 WiFi 扫描原生接口

**依赖库**: `@react-native-wifi-reborn`  
**权限要求**: Android 需要 `ACCESS_FINE_LOCATION` 和 `ACCESS_WIFI_STATE`  
**扫描限制**: Android 10+ 限制扫描频率（30 秒内最多 4 次）

### 3.4 关键配置常量

```typescript
// constants/websocket.ts
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];  // 指数退避间隔
const MAX_RECONNECT_ATTEMPTS = 10;

// constants/simulation.ts
const SIMULATION_TICK_INTERVAL_MS = 500;  // 模拟数据生成频率 (2Hz)
const SIMULATION_GRID_SIZE = 20;          // 信号场网格大小
const RSSI_BASE_DBM = -45;                // 模拟 RSSI 基准值
const BREATHING_BPM_MIN = 12;             // 模拟呼吸频率范围
const BREATHING_BPM_MAX = 24;

// constants/api.ts
const API_ROOT = '/api/v1';
```

---

## 4. 关键代码路径与文件引用

### 4.1 服务层文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `ws.service.ts` | 165 | WebSocket 连接管理、重连逻辑、模拟模式 |
| `api.service.ts` | 92 | HTTP 客户端、API 封装、错误处理 |
| `rssi.service.ts` | 33 | 平台抽象接口、运行时平台检测 |
| `rssi.service.android.ts` | 62 | Android 原生 WiFi 扫描实现 |
| `rssi.service.ios.ts` | 41 | iOS 存根实现 |
| `rssi.service.web.ts` | 46 | Web 模拟实现 |
| `simulation.service.ts` | 108 | 数学模型仿真数据生成 |

### 4.2 调用方文件

| 文件 | 引用服务 | 用途 |
|------|----------|------|
| `hooks/usePoseStream.ts` | `wsService` | 连接 WebSocket，接收实时帧数据 |
| `hooks/useRssiScanner.ts` | `rssiService` | 控制 RSSI 扫描，获取 WiFi 列表 |
| `hooks/useServerReachability.ts` | `apiService` | 检测服务器可达性 |
| `screens/SettingsScreen/index.tsx` | `wsService`, `apiService` | 保存设置时重连、更新 baseUrl |
| `screens/SettingsScreen/ServerUrlInput.tsx` | `apiService` | 测试服务器连接 |
| `stores/poseStore.ts` | 被 `wsService` 调用 | 存储连接状态和处理帧数据 |

### 4.3 测试文件

| 文件 | 覆盖率目标 | 关键测试场景 |
|------|-----------|-------------|
| `__tests__/services/ws.service.test.ts` | 169 行 | URL 构建、连接状态、订阅/取消、模拟模式 |
| `__tests__/services/api.service.test.ts` | 185 行 | URL 拼接、重试逻辑、错误归一化 |
| `__tests__/services/rssi.service.test.ts` | 96 行 | 订阅/取消、扫描启停、数据格式 |
| `__tests__/services/simulation.service.test.ts` | 88 行 | 帧结构验证、数值范围、时间变化 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

```
services/
    │
    ├──► axios (HTTP 客户端)
    ├──► react-native (Platform API)
    ├──► @react-native-wifi-reborn (Android WiFi)
    ├──► zustand (状态管理，通过 hooks/stores 间接使用)
    └──► @/constants/*, @/types/* (项目内部)
```

### 5.2 平台特定依赖

| 平台 | 依赖 | 用途 |
|------|------|------|
| Android | `@react-native-wifi-reborn` | 调用原生 WiFiManager.getScanResults() |
| iOS | 无（存根） | 返回固定测试数据 |
| Web | 无 | 返回模拟数据 |

### 5.3 Metro 打包配置

```javascript
// metro.config.js
config.resolver.unstable_enablePackageExports = false;
// 原因: 禁用 Package Exports 以支持 Hermes 引擎（不支持 import.meta）
```

### 5.4 类型声明扩展

```typescript
// types/react-native-wifi-reborn.d.ts
declare module '@react-native-wifi-reborn' {
  interface NativeWifiNetwork {
    SSID?: string;
    BSSID?: string;
    level?: number;
    levelDbm?: number;
  }
  const WifiManager: { loadWifiList: () => Promise<NativeWifiNetwork[]> };
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 WebSocket URL 构建风险

**风险**: `buildWsUrl` 使用 `new URL()` 解析输入，如果输入格式不正确会抛出异常。

**代码位置**: `ws.service.ts:100-105`

**缓解**: 调用方（如 SettingsScreen）通常先通过 `validateServerUrl` 验证 URL 格式。

#### 6.1.2 RSSI 扫描权限风险

**风险**: Android 6+ 需要运行时位置权限，拒绝权限会导致 `loadWifiList()` 抛出异常。

**代码位置**: `rssi.service.android.ts:37-48`

**当前处理**: 捕获异常并广播空数组，但无权限状态反馈机制。

#### 6.1.3 内存泄漏风险

**风险**: 组件卸载时如果未正确调用 `unsubscribe()`，可能导致监听器残留。

**代码位置**: 所有 `subscribe()` 方法

**缓解**: Hooks 中通过 `useEffect` 返回清理函数确保取消订阅。

#### 6.1.4 重连风暴风险

**风险**: 网络抖动时，指数退避重连可能导致用户体验延迟（最大退避 16s）。

**代码位置**: `ws.service.ts:115-135`

### 6.2 边界条件

| 边界场景 | 行为 | 代码位置 |
|----------|------|----------|
| URL 为空字符串 | 直接进入模拟模式 | `ws.service.ts:24-27` |
| WebSocket 已连接时再次 connect | 直接返回，避免重复连接 | `ws.service.ts:30-32` |
| 重连达到最大次数 | 降级到模拟模式 | `ws.service.ts:121-125` |
| RSSI 扫描时 stopScanning | 清理定时器，广播停止 | `rssi.service.*.ts:23-28` |
| API baseUrl 为 null | 回退到空字符串 | `api.service.ts:19-21` |
| 模拟数据时间戳相同 | 生成相同数据（基于时间计算） | `simulation.service.ts:30` |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **添加连接健康检查心跳**
   - 当前 WebSocket 无应用层心跳，无法及时检测半开连接
   - 建议: 每 30s 发送 `ping` 帧，超时未响应触发重连

2. **iOS RSSI 扫描实现**
   - 当前 iOS 返回固定存根数据
   - 建议: 集成 `NEHotspotHelper` 或 `CoreWLAN`（Mac Catalyst）获取真实 RSSI

3. **权限状态暴露**
   - 当前 RSSI 扫描失败静默处理
   - 建议: 在 `RssiService` 接口中添加 `getPermissionStatus()` 方法

#### 6.3.2 中优先级

4. **API 请求取消支持**
   - 当前 Axios 请求无法取消，组件卸载后响应仍可能触发状态更新
   - 建议: 使用 `AbortController` 支持请求取消

5. **模拟数据可配置**
   - 当前模拟参数硬编码在 `simulation.service.ts`
   - 建议: 通过 Settings UI 允许调整模拟参数（人数、运动模式等）

6. **连接状态持久化**
   - 当前连接状态仅内存存储，应用重启后丢失
   - 建议: 将最后成功连接的服务器地址和连接偏好持久化到 AsyncStorage

#### 6.3.3 低优先级

7. **RSSI 扫描批处理**
   - 当前每次扫描独立广播，高频扫描可能导致 UI 频繁刷新
   - 建议: 添加批处理/防抖机制，合并短时间内的多次扫描结果

8. **网络类型检测**
   - 当前不区分 WiFi/蜂窝网络，蜂窝网络下 RSSI 扫描无意义
   - 建议: 集成 `@react-native-community/netinfo` 检测网络类型

---

## 7. 附录

### 7.1 文件引用索引

```
ui/mobile/src/
├── services/
│   ├── api.service.ts              # HTTP 服务
│   ├── rssi.service.ts             # RSSI 接口定义 + 平台分发
│   ├── rssi.service.android.ts     # Android 实现
│   ├── rssi.service.ios.ts         # iOS 存根
│   ├── rssi.service.web.ts         # Web 模拟
│   ├── simulation.service.ts       # 仿真数据生成
│   └── ws.service.ts               # WebSocket 服务
├── hooks/
│   ├── usePoseStream.ts            # WebSocket 数据流 Hook
│   ├── useRssiScanner.ts           # RSSI 扫描 Hook
│   └── useServerReachability.ts    # 服务器可达性 Hook
├── stores/
│   ├── poseStore.ts                # 姿态/连接状态 Store
│   └── settingsStore.ts            # 设置 Store
├── constants/
│   ├── api.ts                      # API 端点常量
│   ├── websocket.ts                # WebSocket 常量
│   └── simulation.ts               # 仿真参数常量
├── types/
│   ├── api.ts                      # API 类型定义
│   ├── sensing.ts                  # 感知数据类型
│   └── react-native-wifi-reborn.d.ts # 第三方库类型
└── __tests__/services/
    ├── api.service.test.ts
    ├── rssi.service.test.ts
    ├── simulation.service.test.ts
    └── ws.service.test.ts
```

### 7.2 关键常量汇总

| 常量 | 值 | 用途 |
|------|-----|------|
| `SIMULATION_TICK_INTERVAL_MS` | 500 | 模拟数据生成间隔 |
| `MAX_RECONNECT_ATTEMPTS` | 10 | WebSocket 最大重连次数 |
| `RECONNECT_DELAYS` | [1,2,4,8,16]s | 重连退避间隔 |
| `API_POSE_STATUS_PATH` | `/api/v1/pose/status` | 状态端点 |
| `SIMULATION_GRID_SIZE` | 20 | 信号场网格尺寸 |
| `MAX_RSSI_HISTORY` | 60 | RSSI 历史记录长度 |

---

*文档结束*
