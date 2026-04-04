# Research: ui/mobile/src/types

## 1. 场景与职责

`ui/mobile/src/types` 目录是 RuView 移动应用（React Native/Expo）的核心类型定义模块，负责为整个 TypeScript 代码库提供静态类型支持。该模块定义了以下关键业务领域的类型契约：

- **CSI 感知数据流**：WiFi 信道状态信息（Channel State Information）的实时数据帧结构
- **灾难救援场景（MAT）**：大规模事故分类（Mass Casualty Triage）相关的灾害事件、扫描区域、幸存者、告警等类型
- **导航路由**：React Navigation 的类型安全参数列表
- **API 通信**：RESTful API 和 WebSocket 的数据契约
- **外部库类型扩展**：第三方库（如 react-native-wifi-reborn）的类型声明补充

该目录作为类型定义的单一数据源（Single Source of Truth），确保组件、服务、存储（stores）之间的数据一致性。

## 2. 功能点目的

### 2.1 感知数据类型 (`sensing.ts`)

定义 CSI 感知系统的核心数据结构：

| 类型 | 用途 |
|------|------|
| `ConnectionStatus` | WebSocket 连接状态：'disconnected' \| 'connecting' \| 'connected' \| 'simulated' |
| `SensingNode` | 感知节点（ESP32）的 RSSI、位置、子载波信息 |
| `FeatureSet` | CSI 特征提取结果：均值、方差、运动/呼吸频段功率、谱熵等 |
| `Classification` | 运动级别分类（absent/present_still/active）、存在检测、置信度 |
| `SignalField` | 3D 信号场网格数据，用于热力图可视化 |
| `VitalsData` | 生命体征数据：呼吸率、心率代理值及置信度 |
| `PoseKeypoint` | 人体姿态关键点（COCO 格式兼容） |
| `PersonDetection` | 人员检测结果，包含关键点数组 |
| `SensingFrame` | 完整的感知数据帧，聚合上述所有类型，是 WebSocket 传输的核心单元 |

**关键设计决策**：
- `VitalsData` 支持多字段别名（`breathing_bpm` / `breathing_rate_bpm`）以兼容不同后端实现（Python 原实现 vs Rust 新实现）
- `SensingFrame` 包含 `estimated_persons` 字段，用于单 ESP32 场景下的人员数量估计（1-3 人）

### 2.2 MAT 灾难救援类型 (`mat.ts`)

定义大规模事故分类系统的业务实体：

**枚举类型**：
- `DisasterType`：灾害类型（建筑倒塌、地震、山体滑坡、雪崩、洪水、矿井坍塌、工业事故、隧道坍塌、未知）
- `TriageStatus`：START 分类标准（立即/延迟/轻微/死亡/未知）
- `ZoneStatus`：扫描区域状态（活跃/暂停/完成/不可达）
- `AlertPriority`：告警优先级（危急/高/中/低）

**接口类型**：
- `DisasterEvent`：灾害事件元数据
- `RectangleZone` / `CircleZone`：矩形/圆形扫描区域（联合类型 `ScanZone`）
- `Survivor`：幸存者记录，包含位置、深度、分类状态、生命体征、置信度、恶化标记
- `Alert`：告警记录，关联幸存者，包含优先级、建议行动

### 2.3 API 类型 (`api.ts`)

定义前后端通信的数据契约：

- `PoseStatus`：后端服务状态，包含健康检查、流统计、活跃连接数
- `ZoneConfig`：区域配置，支持多种几何类型（矩形/圆形/多边形）
- `HistoricalFrames`：历史帧查询响应
- `ApiError`：统一的 API 错误结构

### 2.4 导航类型 (`navigation.ts`)

React Navigation 的类型安全参数列表：

```typescript
RootStackParamList: { MainTabs: undefined }
MainTabsParamList: { Live, Vitals, Zones, MAT, Settings }
```

### 2.5 外部库类型声明

- `react-native-wifi-reborn.d.ts`：为 `@react-native-wifi-reborn` 库补充 TypeScript 声明，定义 `NativeWifiNetwork` 接口和 `WifiManager.loadWifiList()` 方法
- `html.d.ts`：声明 `*.html` 模块，允许导入 HTML 文件作为字符串

## 3. 具体技术实现

### 3.1 关键数据结构详解

#### SensingFrame 数据流

```
WebSocket (ws.service.ts)
    ↓ JSON.parse(raw) as SensingFrame
SensingFrame {
    type: "sensing_update",
    timestamp: number,
    source: "esp32" | "simulated",
    tick: number,
    nodes: SensingNode[],           // ESP32 节点数据
    features: FeatureSet,           // CSI 特征提取
    classification: Classification, // 运动/存在分类
    signal_field: SignalField,      // 3D 热力图数据
    vital_signs?: VitalsData,       // 生命体征
    pose_keypoints?: [...],         // 姿态关键点
    persons?: PersonDetection[],    // 人员检测
    estimated_persons?: number      // 人员数量估计
}
    ↓ poseStore.handleFrame(frame)
Zustand Store (poseStore.ts)
    ↓ UI Components
LiveScreen, ZonesScreen, MATScreen
```

#### FeatureSet 特征工程

| 字段 | 计算来源 | 用途 |
|------|----------|------|
| `mean_rssi` | CSI 幅度均值 | 信号强度指示，用于 RSSI 历史追踪 |
| `variance` | CSI 幅度方差 | 运动检测指标，高方差表示运动 |
| `motion_band_power` | 0.5-3Hz 频段功率 | 大幅度运动检测 |
| `breathing_band_power` | 0.1-0.5Hz 频段功率 | 呼吸检测 |
| `spectral_entropy` | 子载波谱分布 | 信号质量评估 |

#### Classification 状态机

```
absent → present_still → active
  ↑___________↓___________↓
```

- `absent`：无人员存在（variance < threshold）
- `present_still`：人员静止（breathing_band_power > threshold, motion_band_power < threshold）
- `active`：人员活动（motion_band_power > threshold）

### 3.2 协议与通信

#### WebSocket 协议 (`ws.service.ts`)

**连接管理**：
- 自动重连机制：指数退避策略（1s, 2s, 4s, 8s, 16s），最多 10 次尝试
- 降级模拟：连接失败后自动切换到模拟数据模式
- 端点构建：`ws://${host}/ws/sensing`（与 HTTP 同端口）

**消息处理**：
```typescript
socket.onmessage = (evt) => {
  const raw = typeof evt.data === 'string' ? evt.data : JSON.stringify(evt.data);
  const frame = JSON.parse(raw) as SensingFrame;
  listeners.forEach(listener => listener(frame));
};
```

#### REST API 协议 (`api.service.ts`)

**端点映射**（来自 `constants/api.ts`）：
- `GET /api/v1/pose/status` → `PoseStatus`
- `GET /api/v1/pose/zones` → `ZoneConfig[]`
- `GET /api/v1/pose/frames?limit={n}` → `HistoricalFrames`

**错误处理**：
- Axios 错误规范化：提取 HTTP 状态码、错误消息、响应数据
- 自动重试：最多 2 次重试

### 3.3 模拟数据生成 (`simulation.service.ts`)

当 WebSocket 连接不可用时，使用数学模型生成模拟数据：

```typescript
// 高斯分布生成信号场
function gaussian(x, y, cx, cy, sigma): number

// 正弦波模拟呼吸/心跳
const breathingBpm = BREATHING_BPM_MIN + ((sin(t * 0.07) + 1) * 0.5) * (BREATHING_BPM_MAX - BREATHING_BPM_MIN);
const hrProxy = HEART_BPM_MIN + ((sin(t * 0.09) + 1) * 0.5) * (HEART_BPM_MAX - HEART_BPM_MIN);

// 运动状态判定
const isPresent = variance > SIGNAL_FIELD_PRESENCE_LEVEL;
const isActive = motionBand > 0.12;
```

### 3.4 MAT WebView 桥接协议 (`useMatBridge.ts`)

MAT 屏幕使用 WebView 加载 HTML 可视化组件，通过 postMessage 进行双向通信：

**Outgoing（Native → WebView）**：
- `CREATE_EVENT`：创建灾害事件
- `ADD_ZONE`：添加扫描区域
- `FRAME_UPDATE`：发送感知帧数据

**Incoming（WebView → Native）**：
- `READY`：WebView 就绪
- `SURVIVOR_DETECTED`：检测到幸存者
- `ALERT_GENERATED`：生成告警

## 4. 关键代码路径与文件引用

### 4.1 类型导入依赖图

```
sensing.ts ──┬──> ws.service.ts
             ├──> poseStore.ts
             ├──> simulation.service.ts
             ├──> LiveScreen/index.tsx
             ├──> LiveScreen/LiveHUD.tsx
             ├──> LiveScreen/GaussianSplatWebView.web.tsx
             ├──> LiveScreen/useGaussianBridge.ts
             ├──> ZonesScreen/index.tsx
             ├──> ZonesScreen/useOccupancyGrid.ts
             ├──> MATScreen/index.tsx
             └──> __tests__/stores/poseStore.test.ts

mat.ts ──────┬──> matStore.ts
             ├──> MATScreen/AlertCard.tsx
             ├──> MATScreen/AlertList.tsx
             ├──> MATScreen/SurvivorCounter.tsx
             ├──> MATScreen/useMatBridge.ts
             ├──> MATScreen/index.tsx
             └──> __tests__/stores/matStore.test.ts

api.ts ──────┬──> api.service.ts
             └──> (间接) 各使用 apiService 的组件

navigation.ts -> navigation/ 目录下的路由配置
```

### 4.2 核心文件路径

| 文件 | 职责 |
|------|------|
| `ui/mobile/src/types/sensing.ts` | CSI 感知数据类型定义 |
| `ui/mobile/src/types/mat.ts` | 灾难救援业务类型定义 |
| `ui/mobile/src/types/api.ts` | API 通信类型定义 |
| `ui/mobile/src/types/navigation.ts` | 路由导航类型定义 |
| `ui/mobile/src/types/react-native-wifi-reborn.d.ts` | WiFi 库类型声明 |
| `ui/mobile/src/types/html.d.ts` | HTML 模块声明 |
| `ui/mobile/src/services/ws.service.ts` | WebSocket 服务实现 |
| `ui/mobile/src/services/api.service.ts` | REST API 服务实现 |
| `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成 |
| `ui/mobile/src/stores/poseStore.ts` | 感知状态管理（Zustand） |
| `ui/mobile/src/stores/matStore.ts` | MAT 状态管理（Zustand） |
| `ui/mobile/src/hooks/usePoseStream.ts` | 感知流 Hook |

### 4.3 测试覆盖

- `__tests__/stores/poseStore.test.ts`：测试 `SensingFrame` 数据处理、RSSI 历史追踪、连接状态管理
- `__tests__/stores/matStore.test.ts`：测试 `DisasterEvent`、`ScanZone`、`Survivor`、`Alert` 的 CRUD 操作

## 5. 依赖与外部交互

### 5.1 内部依赖

**状态管理**：
- `zustand`：用于 `poseStore` 和 `matStore` 的状态管理
- `RingBuffer`（自定义工具类）：RSSI 历史数据的环形缓冲区

**服务层**：
- `ws.service.ts`：依赖 `SensingFrame`、`ConnectionStatus`
- `api.service.ts`：依赖 `PoseStatus`、`ZoneConfig`、`HistoricalFrames`、`ApiError`
- `simulation.service.ts`：依赖 `SensingFrame` 生成模拟数据

**UI 层**：
- `LiveScreen`：实时 3D 可视化，依赖 `SensingFrame`、`ConnectionStatus`
- `ZonesScreen`：占用热力图，依赖 `SignalField`、`Classification`
- `MATScreen`：救援指挥界面，依赖 `Survivor`、`Alert`、`ConnectionStatus`

### 5.2 外部依赖

**运行时依赖**：
- `react-native`：平台 API
- `react-native-webview`：MAT 和 Live 屏幕的 WebView 组件
- `react-native-wifi-reborn`：WiFi 扫描功能（类型声明补充）
- `three`：3D 渲染引擎（通过 `@types/three` 获得类型支持）
- `axios`：HTTP 客户端
- `zustand`：状态管理

**开发依赖**：
- `typescript`：类型系统
- `@types/react`、`@types/react-native`：React 类型

### 5.3 后端接口契约

**WebSocket 端点**：`ws://${host}/ws/sensing`
- 发送：JSON 格式的 `SensingFrame`
- 频率：约 10Hz（取决于 ESP32 采样率）

**REST 端点**：
- `GET /api/v1/pose/status`：服务健康状态
- `GET /api/v1/pose/zones`：区域配置列表
- `GET /api/v1/pose/frames?limit={n}`：历史帧查询

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 类型安全漏洞

1. **VitalsData 字段冗余**：
   ```typescript
   // sensing.ts 第 34-43 行
   interface VitalsData {
     breathing_bpm?: number;        // 旧字段
     hr_proxy_bpm?: number;         // 旧字段
     breathing_rate_bpm?: number;   // Rust 后端字段
     heart_rate_bpm?: number;       // Rust 后端字段
     // ...
   }
   ```
   **风险**：字段命名不一致可能导致数据丢失或混淆。
   **建议**：统一字段命名，或使用后缀明确的单一字段。

2. **SensingFrame 可选字段过多**：
   大量字段标记为可选（`?`），可能导致运行时访问未定义属性。
   **建议**：区分"核心帧"和"扩展帧"类型，使用类型守卫函数进行验证。

3. **PersonDetection.keypoints 类型不明确**：
   ```typescript
   keypoints: PoseKeypoint[];  // 但未定义关键点数量和顺序
   ```
   **建议**：明确使用 COCO 格式的 17 个关键点标准。

#### 运行时边界

1. **SignalField.values 数组长度**：
   假设 `grid_size[0] * grid_size[2]` 等于 `values.length`，但无运行时验证。
   **风险**：数组越界访问（`GaussianSplatWebView.web.tsx` 第 664 行）。

2. **estimated_persons 范围**：
   注释说明 1-3 人，但类型定义为 `number`，无范围限制。
   **建议**：使用 branded type 或运行时验证。

3. **WebSocket 重连风暴**：
   `MAX_RECONNECT_ATTEMPTS = 10`，但无指数退避上限保护。
   **风险**：网络抖动时可能产生大量重连请求。

### 6.2 性能边界

1. **RSSI 历史缓冲区**：
   `MAX_RSSI_HISTORY = 60`，约 6 秒数据（10Hz 采样）。
   **边界**：长趋势分析需要更大的缓冲区。

2. **SignalField 网格大小**：
   `SIMULATION_GRID_SIZE = 20`，实际渲染限制为 20x20。
   **边界**：高分辨率热力图需要更大的网格和更多内存。

3. **多人体渲染限制**：
   `MAX_PERSONS = 3`（`GaussianSplatWebView.web.tsx` 第 13 行）。
   **边界**：超过 3 人时无法完整显示。

### 6.3 改进建议

#### 短期改进

1. **添加类型守卫函数**：
   ```typescript
   // sensing.ts
   export function isValidSensingFrame(obj: unknown): obj is SensingFrame {
     return (
       typeof obj === 'object' &&
       obj !== null &&
       'nodes' in obj &&
       Array.isArray((obj as SensingFrame).nodes) &&
       'features' in obj &&
       'classification' in obj &&
       'signal_field' in obj
     );
   }
   ```

2. **统一 VitalsData 字段**：
   ```typescript
   interface VitalsData {
     breathing_rate_bpm?: number;
     breathing_confidence?: number;
     heart_rate_bpm?: number;
     heart_confidence?: number;
     confidence?: number;
   }
   // 移除 breathing_bpm, hr_proxy_bpm 等冗余字段
   ```

3. **添加 SignalField 验证**：
   ```typescript
   function validateSignalField(field: SignalField): boolean {
     const [x, y, z] = field.grid_size;
     return field.values.length === x * y * z;
   }
   ```

#### 中期改进

1. **引入 branded types**：
   ```typescript
   type PersonCount = number & { __brand: 'PersonCount' };
   function createPersonCount(n: number): PersonCount {
     if (n < 0 || n > 10) throw new Error('Invalid person count');
     return n as PersonCount;
   }
   ```

2. **分离模拟和真实数据类型**：
   ```typescript
   type SimulatedSensingFrame = SensingFrame & { source: 'simulated' };
   type RealSensingFrame = SensingFrame & { source: string; tick: number };
   ```

3. **添加字段文档注释**：
   使用 JSDoc 为复杂字段添加单位和范围说明。

#### 长期改进

1. **代码生成 API 类型**：
   使用 OpenAPI/Swagger 从后端自动生成 `api.ts` 类型，避免前后端契约不一致。

2. **引入 io-ts 或 zod**：
   运行时类型验证，替代简单的 `as SensingFrame` 类型断言。

3. **性能优化**：
   - 对 `SignalField.values` 使用 TypedArray（`Float32Array`）替代普通数组
   - 考虑使用 Web Worker 处理 CSI 特征提取

### 6.4 测试覆盖缺口

当前测试主要覆盖 stores 层，建议补充：

1. **类型守卫函数测试**：验证无效数据被正确拒绝
2. **WebSocket 协议测试**：模拟各种消息格式
3. **MAT 桥接协议测试**：验证 WebView 消息序列化/反序列化
4. **边界条件测试**：超大 `SignalField`、空 `nodes` 数组等
