# offline_fallback.yaml 研究文档

## 文件基本信息

- **文件路径**: `ui/mobile/e2e/offline_fallback.yaml`
- **文件类型**: Maestro E2E 测试配置（占位符）
- **关联范围**: 应用级离线回退机制，涉及所有屏幕

---

## 场景与职责

`offline_fallback.yaml` 是 Maestro 移动 E2E 测试框架的测试用例占位文件，用于定义 **离线回退机制** 的端到端测试流程。

### 离线回退机制职责

离线回退是 WiFi-DensePose 移动应用的核心弹性机制，确保应用在网络不稳定或完全离线时仍能提供可用体验：

1. **连接状态检测**：实时监控 WebSocket 连接健康度
2. **自动重连策略**：指数退避重试机制
3. **模拟数据降级**：连接失败后自动切换到模拟数据模式
4. **状态持久化**：用户设置和关键状态本地存储
5. **离线指示**：清晰的 UI 反馈当前数据模式

---

## 功能点目的

### 1. 连接状态机

**目的**：管理复杂的连接生命周期

```
状态转换图:
┌─────────────┐    connect()    ┌─────────────┐
│ disconnected│ ──────────────> │  connecting │
└─────────────┘                 └─────────────┘
       ▲                              │
       │ onclose (code=1000)          │ onopen
       │                              ▼
       │                       ┌─────────────┐
       │                       │  connected  │
       │                       └─────────────┘
       │                              │
       │ onerror/onclose              │ 重试耗尽
       │ (evt.code !== 1000)          ▼
       │                       ┌─────────────┐
       └────────────────────── │  simulated  │
                               └─────────────┘
```

### 2. 指数退避重连

**目的**：避免重连风暴，减少服务器压力

| 重试次数 | 延迟时间 | 累计最大等待 |
|----------|----------|--------------|
| 1 | 1000ms | 1s |
| 2 | 2000ms | 3s |
| 3 | 4000ms | 7s |
| 4 | 8000ms | 15s |
| 5+ | 16000ms | 31s+ |

### 3. 模拟数据模式

**目的**：在无网络时提供功能完整的演示体验

**触发条件**：
- 用户未配置服务器地址
- WebSocket 连接失败超过最大重试次数（10次）
- 用户手动启用模拟模式（未来功能）

### 4. 本地状态持久化

**目的**：确保应用重启后用户设置不丢失

**持久化内容**：
- 服务器 URL
- RSSI 扫描开关状态
- 主题设置
- 警报声音开关

---

## 具体技术实现

### WebSocket 服务核心逻辑

**ws.service.ts**:
```typescript
class WsService {
  private ws: WebSocket | null = null;
  private reconnectAttempt = 0;
  private reconnectTimer: ReturnType<typeof setTimeout> | null = null;
  private simulationTimer: ReturnType<typeof setInterval> | null = null;
  private active = false;
  private status: ConnectionStatus = 'disconnected';
  
  // 重连延迟配置（指数退避）
  private readonly RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
  private readonly MAX_RECONNECT_ATTEMPTS = 10;
  
  connect(url: string): void {
    this.targetUrl = url;
    this.active = true;
    this.reconnectAttempt = 0;
    
    // 场景1: 无服务器地址 -> 直接进入模拟模式
    if (!url) {
      this.handleStatusChange('simulated');
      this.startSimulation();
      return;
    }
    
    // 场景2: 已有连接 -> 跳过
    if (this.ws?.readyState === WebSocket.OPEN || 
        this.ws?.readyState === WebSocket.CONNECTING) {
      return;
    }
    
    this.handleStatusChange('connecting');
    this.establishConnection(url);
  }
  
  private establishConnection(url: string): void {
    try {
      const endpoint = this.buildWsUrl(url);
      const socket = new WebSocket(endpoint);
      this.ws = socket;
      
      socket.onopen = () => {
        this.reconnectAttempt = 0;
        this.stopSimulation();
        this.handleStatusChange('connected');
      };
      
      socket.onmessage = (evt) => {
        try {
          const frame = JSON.parse(evt.data) as SensingFrame;
          this.listeners.forEach(listener => listener(frame));
        } catch {
          // 忽略格式错误的数据帧
        }
      };
      
      socket.onclose = (evt) => {
        this.ws = null;
        if (!this.active) {
          this.handleStatusChange('disconnected');
          return;
        }
        // 正常关闭 (code=1000) 不重连
        if (evt.code === 1000) {
          this.handleStatusChange('disconnected');
          return;
        }
        // 异常关闭 -> 调度重连
        this.scheduleReconnect();
      };
    } catch {
      this.scheduleReconnect();
    }
  }
  
  private scheduleReconnect(): void {
    if (!this.active) {
      this.handleStatusChange('disconnected');
      return;
    }
    
    // 超过最大重试次数 -> 进入模拟模式
    if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
      this.handleStatusChange('simulated');
      this.startSimulation();
      return;
    }
    
    // 计算退避延迟
    const delay = RECONNECT_DELAYS[
      Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)
    ];
    this.reconnectAttempt += 1;
    
    this.clearReconnectTimer();
    this.reconnectTimer = setTimeout(() => {
      this.reconnectTimer = null;
      this.connect(this.targetUrl);
    }, delay);
    
    // 重试期间启动模拟数据
    this.startSimulation();
  }
  
  private startSimulation(): void {
    if (this.simulationTimer) return;
    
    this.simulationTimer = setInterval(() => {
      this.handleStatusChange('simulated');
      const frame = generateSimulatedData();
      this.listeners.forEach(listener => listener(frame));
    }, SIMULATION_TICK_INTERVAL_MS);  // 500ms
  }
  
  private stopSimulation(): void {
    if (this.simulationTimer) {
      clearInterval(this.simulationTimer);
      this.simulationTimer = null;
    }
  }
}
```

### 模拟数据生成器

**simulation.service.ts**:
```typescript
export function generateSimulatedData(timeMs = Date.now()): SensingFrame {
  const t = timeMs / 1000;
  
  // 使用正弦波生成周期性变化的数据
  const baseRssi = RSSI_BASE_DBM + Math.sin(t * 0.5) * RSSI_AMPLITUDE_DBM;
  const variance = VARIANCE_BASE + Math.sin(t * 0.1) * VARIANCE_AMPLITUDE;
  const motionBand = MOTION_BAND_MIN + Math.abs(Math.sin(t * 0.3)) * MOTION_BAND_AMPLITUDE;
  const breathingBand = BREATHING_BAND_MIN + Math.abs(Math.sin(t * 0.05)) * BREATHING_BAND_AMPLITUDE;
  
  // 基于方差判断存在性
  const isPresent = variance > SIGNAL_FIELD_PRESENCE_LEVEL;
  const isActive = motionBand > 0.12;
  
  // 生成 20x20 信号场网格
  const grid = SIMULATION_GRID_SIZE;
  const values: number[] = [];
  for (let z = 0; z < grid; z++) {
    for (let x = 0; x < grid; x++) {
      let value = Math.max(0, 1 - Math.sqrt((x - cx) ** 2 + (z - cy) ** 2) / (grid * 0.7)) * 0.3;
      value += gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
      value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);
      if (!isPresent) value *= 0.7;
      values.push(clamp(value, 0, 1));
    }
  }
  
  return {
    type: 'sensing_update',
    timestamp: timeMs,
    source: 'simulated',  // 标记为模拟数据
    tick: Math.floor(t / (SIMULATION_TICK_INTERVAL_MS / 1000)),
    nodes: [{ node_id: 1, rssi_dbm: baseRssi, position: [2, 0, 1.5] }],
    features: {
      mean_rssi: baseRssi,
      variance,
      motion_band_power: motionBand,
      breathing_band_power: breathingBand,
      spectral_entropy: 1 - clamp(Math.abs(dominantFreqHz - 0.3), 0, 1),
    },
    classification: {
      motion_level: isActive ? 'active' : isPresent ? 'present_still' : 'absent',
      presence: isPresent,
      confidence: isPresent ? 0.75 + Math.abs(Math.sin(t * 0.03)) * 0.2 : 0.5,
    },
    signal_field: { grid_size: [grid, 1, grid], values },
    vital_signs: {
      breathing_bpm: BREATHING_BPM_MIN + ((Math.sin(t * 0.07) + 1) * 0.5) * (BREATHING_BPM_MAX - BREATHING_BPM_MIN),
      hr_proxy_bpm: HEART_BPM_MIN + ((Math.sin(t * 0.09) + 1) * 0.5) * (HEART_BPM_MAX - HEART_BPM_MIN),
      confidence: 0.6 + Math.abs(Math.sin(t * 0.03)) * 0.4,
    },
    estimated_persons: isPresent ? 1 : 0,
  };
}
```

### 状态持久化实现

**settingsStore.ts**:
```typescript
export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      serverUrl: 'http://localhost:3000',
      rssiScanEnabled: false,
      theme: 'system',
      alertSoundEnabled: true,
      // ...actions
    }),
    {
      name: 'wifi-densepose-settings',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

### 连接状态 Banner

**ConnectionBanner.tsx**:
```typescript
type ConnectionState = 'connected' | 'simulated' | 'disconnected';

const resolveState = (status: ConnectionState) => {
  switch (status) {
    case 'connected':
      return {
        label: 'LIVE STREAM',
        backgroundColor: '#0F6B2A',    // 绿色
        textColor: '#E2FFEA',
      };
    case 'disconnected':
      return {
        label: 'DISCONNECTED',
        backgroundColor: '#8A1E2A',    // 红色
        textColor: '#FFE3E7',
      };
    case 'simulated':
      return {
        label: 'SIMULATED DATA',
        backgroundColor: '#9A5F0C',    // 橙色
        textColor: '#FFF3E1',
      };
  }
};
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `ui/mobile/src/services/ws.service.ts` | WebSocket 服务，重连与模拟逻辑 |
| `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成器 |
| `ui/mobile/src/stores/poseStore.ts` | Pose 状态管理 |
| `ui/mobile/src/stores/settingsStore.ts` | 设置持久化 |
| `ui/mobile/src/components/ConnectionBanner.tsx` | 连接状态指示器 |
| `ui/mobile/src/hooks/usePoseStream.ts` | 数据流 Hook |

### 常量配置

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/constants/websocket.ts` | WS_PATH、RECONNECT_DELAYS、MAX_RECONNECT_ATTEMPTS |
| `ui/mobile/src/constants/simulation.ts` | 模拟参数（RSSI_BASE_DBM、SIMULATION_TICK_INTERVAL_MS 等） |

### 类型定义

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/types/sensing.ts` | ConnectionStatus 类型定义 |

---

## 依赖与外部交互

### 外部依赖

```json
{
  "@react-native-async-storage/async-storage": "本地存储",
  "zustand": "状态管理",
  "zustand/middleware": "持久化中间件"
}
```

### 数据流向

```
┌─────────────────────────────────────────────────────────────┐
│                        离线回退数据流                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────────┐      失败      ┌──────────────┐         │
│   │   用户设置    │ ─────────────> │  模拟数据模式  │         │
│   │ (AsyncStorage)│               │              │         │
│   └──────────────┘               └──────┬───────┘         │
│          │                              │                  │
│          │ 恢复                          │ generateSimulatedData()
│          ▼                              ▼                  │
│   ┌──────────────┐               ┌──────────────┐         │
│   │  WebSocket   │ <── 重连成功 ──┤  重连调度器   │         │
│   │   连接       │               │              │         │
│   └──────┬───────┘               └──────────────┘         │
│          │                                                  │
│          │ 实时数据                                          │
│          ▼                                                  │
│   ┌──────────────┐                                          │
│   │  poseStore   │                                          │
│   └──────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│   ┌──────────────┐                                          │
│   │    UI 组件    │                                          │
│   │(Live/Vitals/ │                                          │
│   │ Zones/MAT)   │                                          │
│   └──────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

1. **重连风暴**
   - 风险：大量客户端同时重连可能导致服务器过载
   - 缓解：指数退避 + 最大重试次数限制
   - 改进：添加随机抖动（jitter）到重连延迟

2. **模拟数据与真实数据混淆**
   - 风险：用户可能无法区分模拟数据和实时数据
   - 缓解：ConnectionBanner 使用明显的颜色区分（橙色 vs 绿色）
   - 改进：在 HUD 中添加更明显的模拟模式指示器

3. **状态不一致**
   - 风险：重连成功后可能收到旧的数据帧
   - 缓解：使用 `tick` 字段进行版本控制
   - 改进：添加时间戳校验和丢弃过期数据

### 边界条件

| 场景 | 当前行为 | 建议改进 |
|------|----------|----------|
| serverUrl = '' | 直接进入模拟模式 | 添加提示引导用户配置 |
| 网络间歇性断开 | 频繁切换 connected/simulated | 添加连接稳定性检测 |
| 后台恢复 | 可能显示过期数据 | 添加刷新机制 |
| 模拟模式长时间运行 | 数据循环重复 | 添加更多随机变化 |

### 改进建议

1. **E2E 测试完善**
   - 当前 `offline_fallback.yaml` 为空占位符
   - 建议添加测试场景：
     ```yaml
     # 离线模式测试
     appId: com.wifidensepose.mobile
     ---
     - launchApp
     # 测试1: 无服务器地址时进入模拟模式
     - tapOn: "Settings"
     - clearText: "Server URL"
     - tapOn: "Save"
     - tapOn: "Live"
     - assertVisible: "SIMULATED DATA"
     
     # 测试2: 断开连接后自动重连
     - toggleAirplaneMode  # 模拟网络断开
     - assertVisible: "DISCONNECTED"
     - toggleAirplaneMode  # 恢复网络
     - assertVisible: "LIVE STREAM"
     ```

2. **添加随机抖动**
   ```typescript
   // 改进的重连调度
   private scheduleReconnect(): void {
     const baseDelay = RECONNECT_DELAYS[...];
     const jitter = Math.random() * 1000;  // 0-1000ms 随机抖动
     const delay = baseDelay + jitter;
     // ...
   }
   ```

3. **连接质量指标**
   - 添加连接稳定性评分
   - 基于重连频率和延迟计算
   - 在 UI 中显示连接质量指示器

4. **智能降级**
   - 当前：完全断开才进入模拟模式
   - 改进：高延迟时降低数据刷新率，而非完全切换

5. **离线缓存**
   - 缓存最近的有效数据帧
   - 离线时显示"最后已知状态"
   - 添加时间戳指示数据新鲜度
