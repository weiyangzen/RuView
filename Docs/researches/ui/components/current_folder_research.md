# UI Components 深度研究文档

**研究范围**: `/home/sansha/Github/RuView/ui/components`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`ui/components` 是 WiFi-DensePose 项目的前端 UI 组件层，负责：

1. **姿态检测可视化** - 实时渲染人体姿态骨架、关键点、热力图
2. **WiFi 信号感知** - 展示 CSI (Channel State Information) 数据的高斯分布场
3. **3D 场景渲染** - 基于 Three.js 的房间环境、人体模型、信号路径可视化
4. **模型管理** - 训练好的 .rvf 模型加载/卸载、LoRA 配置
5. **训练管理** - CSI 数据录制、训练进度监控
6. **系统监控** - 仪表盘展示系统健康状态、性能指标

### 1.2 应用场景

| 场景 | 核心组件 | 功能描述 |
|------|----------|----------|
| 实时姿态检测 | `LiveDemoTab`, `PoseDetectionCanvas` | WebSocket 流式接收姿态数据，Canvas 渲染 |
| WiFi 信号可视化 | `SensingTab`, `GaussianSplatRenderer` | 3D 高斯分布展示信号场强度 |
| 3D 环境展示 | `Scene`, `Environment`, `BodyModel` | 房间、AP/RX 标记、人体模型 |
| 模型管理 | `ModelPanel` | 模型列表、加载、LoRA 切换 |
| 训练管理 | `TrainingPanel` | 录制 CSI、训练配置、进度图表 |
| 系统监控 | `DashboardTab`, `DashboardHUD` | 健康检查、性能指标、区域统计 |

---

## 2. 功能点目的

### 2.1 核心功能矩阵

```
┌─────────────────────────────────────────────────────────────────┐
│                     UI Components 架构                          │
├─────────────────────────────────────────────────────────────────┤
│  Tab 层 (Dashboard/LiveDemo/Sensing/Hardware)                   │
│  ├── DashboardTab: 系统概览、健康状态、区域统计                  │
│  ├── LiveDemoTab: 实时姿态检测主界面                             │
│  ├── SensingTab: WiFi 信号 3D 可视化                            │
│  └── HardwareTab: 天线阵列 CSI 模拟                              │
├─────────────────────────────────────────────────────────────────┤
│  面板层 (ModelPanel/TrainingPanel/SettingsPanel)                │
│  ├── ModelPanel: 模型生命周期管理                                │
│  ├── TrainingPanel: 训练工作流控制                               │
│  └── SettingsPanel: 配置持久化                                   │
├─────────────────────────────────────────────────────────────────┤
│  渲染层 (Canvas/3D Scene)                                       │
│  ├── PoseDetectionCanvas: 2D 姿态渲染                           │
│  ├── GaussianSplatRenderer: 3D 信号场渲染                       │
│  ├── Scene: Three.js 场景管理                                   │
│  ├── Environment: 房间环境构建                                   │
│  ├── BodyModel: 3D 人体模型                                      │
│  └── SignalVisualization: CSI 信号图表                          │
├─────────────────────────────────────────────────────────────────┤
│  基础设施层                                                     │
│  ├── TabManager: Tab 切换管理                                    │
│  └── DashboardHUD: HUD 覆盖层                                    │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各组件详细职责

#### 2.2.1 DashboardTab.js
- **目的**: 系统概览仪表盘
- **关键功能**:
  - API 信息展示 (版本、环境、特性开关)
  - 健康状态订阅 (`healthService.subscribeToHealth`)
  - 系统资源监控 (CPU/内存/磁盘使用率)
  - 数据源指示器 (ESP32 Live / Simulated / Offline)
  - 区域人员统计

#### 2.2.2 LiveDemoTab.js (1,887 行)
- **目的**: 实时姿态检测主界面
- **关键功能**:
  - 自动启动逻辑 (检测数据源后自动开始)
  - 模型控制面板 (加载/卸载、LoRA 切换)
  - A/B 分屏对比 (Signal-Derived vs Model Inference)
  - 训练快捷入口 (60秒快速录制)
  - 数据源横幅 (live/server-simulated/reconnecting/simulated)
  - 性能指标监控 (FPS、帧数、错误计数)

#### 2.2.3 SensingTab.js
- **目的**: WiFi 信号 3D 可视化
- **关键功能**:
  - Three.js 动态加载 (`_loadThree`)
  - GaussianSplatRenderer 集成
  - RSSI 历史折线 (Sparkline)
  - 信号特征仪表板 (方差、运动频段、呼吸频段、频谱功率)
  - 分类结果展示 (Absent/Present/Active)
  - 多节点状态面板

#### 2.2.4 PoseDetectionCanvas.js (1,553 行)
- **目的**: 姿态检测 Canvas 渲染核心
- **关键功能**:
  - PoseRenderer 集成 (骨架/关键点/热力图/密集模式)
  - 姿态轨迹 (Pose Trail) 渲染
  - Demo 模式 (3人动画：行走、挥手、跳舞)
  - 设置模态框 (SettingsPanel 嵌入)
  - 自动缩放 (ResizeObserver)
  - 连接状态管理 (connected/connecting/error/disconnected)

#### 2.2.5 ModelPanel.js
- **目的**: 模型库管理
- **关键功能**:
  - 模型列表获取 (`modelService.listModels`)
  - 模型加载/卸载 (`modelService.loadModel/unloadModel`)
  - LoRA 配置切换 (`modelService.activateLoraProfile`)
  - PCK (Percentage of Correct Keypoints) 展示
  - 推理性能统计 (avg_inference_ms, frames_processed)

#### 2.2.6 TrainingPanel.js
- **目的**: 训练工作流管理
- **关键功能**:
  - CSI 录制控制 (开始/停止/删除)
  - 训练配置 (Epochs/Batch Size/Learning Rate/Early Stop)
  - 训练启动 (普通训练/预训练/LoRA 训练)
  - 实时进度图表 (Loss/PCK 曲线)
  - 训练指标网格 (Loss/PCK/OKS/LR/Best PCK/Patience/ETA)

#### 2.2.7 SettingsPanel.js
- **目的**: 配置中心
- **关键功能**:
  - 连接设置 (Zone、自动重连、超时)
  - 检测设置 (置信度阈值、最大人数、FPS)
  - 渲染设置 (模式、显示选项、颜色)
  - 性能设置 (验证、性能追踪、调试日志)
  - 模型设置 (路径、设备、线程数)
  - 训练设置 (Epochs、Batch Size、学习率)
  - 配置导入/导出 (JSON)
  - localStorage 持久化

#### 2.2.8 3D 渲染组件

**scene.js**: Three.js 场景基础设施
- 相机、渲染器、OrbitControls 配置
- 灯光系统 (Ambient/Hemisphere/Key/Fill/Uplight)
- 动画循环管理

**environment.js**: 房间环境构建
- 地板网格、透明墙壁
- AP (发射器) / RX (接收器) 标记
- 信号路径虚线
- 检测区域圆圈
- 置信度热力图 (20x15 网格)

**body-model.js**: 3D 人体模型
- DensePose 24 部位映射
- COCO 17 关键点 → 3D 关节位置
- 骨骼连接 (15 根骨骼)
- 部位发光效果 (置信度驱动颜色)
- 平滑插值动画 (lerp)
- BodyModelManager 多人体管理 (最多6人)

**gaussian-splats.js**: 3D 高斯信号场
- 自定义 ShaderMaterial (SPLAT_VERTEX/SPLAT_FRAGMENT)
- 20x20 信号场网格
- 人体干扰 Blob (64 点粒子)
- 节点标记 (ESP32/Router)
- 鼠标轨道控制

**signal-viz.js**: CSI 信号图表
- 幅度热力图 (30x40 子载波×时隙)
- 相位曲线
- 多普勒频谱 (16 条柱)
- 运动能量指示器

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 Pose Data Format (WebSocket)
```javascript
{
  type: 'pose_data',
  timestamp: '2026-04-05T04:49:46.952Z',
  zone_id: 'zone_1',
  pose_source: 'model_inference' | 'signal_derived',
  data: {
    pose: {
      persons: [{
        id: 'person_0',
        confidence: 0.87,
        keypoints: [
          { x: 0.5, y: 0.3, confidence: 0.95, name: 'nose' },
          // COCO 17 keypoints
        ],
        bbox: { x: 100, y: 100, width: 200, height: 400 }
      }]
    },
    metadata: {
      frame_id: 'frame_123',
      processing_time_ms: 12.5
    }
  }
}
```

#### 3.1.2 Sensing Data Format
```javascript
{
  type: 'sensing_update',
  timestamp: 1712284186.952,
  source: 'esp32' | 'simulated',
  nodes: [{
    node_id: 1,
    rssi_dbm: -45.2,
    position: [2.0, 0, 1.5]
  }],
  features: {
    mean_rssi: -45.2,
    variance: 1.5,
    motion_band_power: 0.15,
    breathing_band_power: 0.08,
    spectral_power: 0.25,
    dominant_freq_hz: 0.35
  },
  classification: {
    motion_level: 'active' | 'present_still' | 'absent',
    presence: true,
    confidence: 0.85
  },
  signal_field: {
    grid_size: [20, 1, 20],
    values: [/* 400 floats */]
  }
}
```

#### 3.1.3 Training Progress Format
```javascript
{
  epoch: 45,
  total_epochs: 100,
  train_loss: 0.0234,
  val_pck: 0.8765,
  val_oks: 0.8234,
  lr: 0.0003,
  best_pck: 0.8912,
  best_epoch: 42,
  patience_remaining: 12,
  eta_secs: 360,
  phase: 'training'
}
```

### 3.2 关键流程

#### 3.2.1 姿态检测数据流
```
┌─────────────┐    WebSocket     ┌──────────────┐    Callback     ┌─────────────────┐
│  ws_server  │ ───────────────→ │ poseService  │ ──────────────→ │ PoseDetectionCanvas │
│  (Python)   │   /ws/pose       │  (singleton) │  pose_update    │                 │
└─────────────┘                  └──────────────┘                 └─────────────────┘
                                                                        │
                                                                        ▼
                                                               ┌─────────────────┐
                                                               │  PoseRenderer   │
                                                               │  (2D Canvas)    │
                                                               └─────────────────┘
```

**关键代码路径**:
1. `poseService.startPoseStream()` → `wsService.connect()` (pose.service.js:119-198)
2. `handlePoseMessage()` 数据转换 (pose.service.js:268-379)
3. `convertZoneDataToRestFormat()` 格式统一 (pose.service.js:491-544)
4. `notifyPoseSubscribers()` 分发 (pose.service.js:547-555)
5. `PoseDetectionCanvas.handlePoseUpdate()` 接收 (PoseDetectionCanvas.js:471-513)
6. `renderer.render()` 渲染 (pose-renderer.js:117-164)

#### 3.2.2 WiFi 感知数据流
```
┌─────────────┐    WebSocket     ┌─────────────────┐
│  ws_server  │ ───────────────→ │  sensingService │
│  (Python)   │   /ws/sensing    │   (singleton)   │
└─────────────┘                  └─────────────────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    ▼                     ▼                     ▼
           ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
           │ GaussianSplat │      │   SensingTab  │      │ DashboardTab │
           │  Renderer    │      │   (HUD 更新)  │      │(数据源指示器)│
           └──────────────┘      └──────────────┘      └──────────────┘
```

**关键代码路径**:
1. `sensingService.start()` → `_connect()` (sensing.service.js:52-65)
2. WebSocket 消息处理 `_handleData()` (sensing.service.js:315-356)
3. `_applyServerSource()` 数据源检测 (sensing.service.js:296-306)
4. 监听器分发到 `SensingTab._onSensingData()` (SensingTab.js:194-205)
5. `GaussianSplatRenderer.update()` 3D 渲染 (gaussian-splats.js:305-416)

#### 3.2.3 模型加载流程
```
LiveDemoTab/ModelPanel
    │
    ▼
modelService.loadModel(modelId)  ──→  POST /api/v1/models/load
    │
    ▼
emit('model-loaded')  ──→  更新 UI 状态
    │
    ▼
poseService.setModelMode(true)  ──→  降低置信度阈值
    │
    ▼
更新 pose_source 为 'model_inference'
```

### 3.3 核心算法

#### 3.3.1 关键点平滑 (Lerp)
```javascript
// pose-renderer.js:69-98
_lerp(current, target, alpha) {
  return current + (target - current) * alpha;
}

_getSmoothedKeypoints(personIdx, keypoints) {
  const alpha = 0.25; // 平滑系数
  const smoothed = keypoints.map((kp, i) => ({
    ...kp,
    x: this._lerp(prev[i].x, kp.x, alpha),
    y: this._lerp(prev[i].y, kp.y, alpha),
  }));
  this._smoothedKeypoints.set(personIdx, smoothed);
  return smoothed;
}
```

#### 3.3.2 2D → 3D 坐标映射 (BodyModel)
```javascript
// body-model.js:307-339
const mapX = (val) => (val - 0.5) * 4;  // [0,1] → [-2,2] 米
const mapY = (val) => (groundRef - val) * scale * 1.75;  // 像素 → 米

// 从 COCO 关键点推导 3D 关节位置
updateFromKeypoints(keypoints, personConfidence) {
  // 计算人体中心 (mid-hip)
  const midHipX = this._avgCoord(kp, [11, 12], 'x');
  // 缩放因子 (shoulder-to-ankle ≈ 0.85m)
  const scale = 0.85 / pixelHeight;
}
```

#### 3.3.3 信号场颜色映射
```javascript
// gaussian-splats.js:51-67
function valueToColor(v) {
  const clamped = Math.max(0, Math.min(1, v));
  // blue(0) → cyan(0.25) → green(0.5) → yellow(0.75) → red(1)
  if (clamped < 0.5) {
    const t = clamped * 2;
    return [0, t, 1 - t];  // RGB
  } else {
    const t = (clamped - 0.5) * 2;
    return [t, 1 - t, 0];
  }
}
```

### 3.4 通信协议

#### 3.4.1 WebSocket 端点
| 端点 | 用途 | 组件 |
|------|------|------|
| `/ws/pose` | 姿态数据流 | poseService |
| `/ws/sensing` | WiFi 感知数据 | sensingService |
| `/ws/train/progress` | 训练进度 | trainingService |
| `/ws/events` | 系统事件 | poseService |

#### 3.4.2 REST API 端点 (Model/Training)
| 端点 | 方法 | 用途 |
|------|------|------|
| `/api/v1/models` | GET | 模型列表 |
| `/api/v1/models/load` | POST | 加载模型 |
| `/api/v1/models/unload` | POST | 卸载模型 |
| `/api/v1/models/lora/activate` | POST | 激活 LoRA |
| `/api/v1/train/start` | POST | 开始训练 |
| `/api/v1/recording/start` | POST | 开始录制 |

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件清单

| 文件 | 行数 | 职责 | 导出类 |
|------|------|------|--------|
| `DashboardTab.js` | 437 | 仪表盘 | `DashboardTab` |
| `LiveDemoTab.js` | 1,887 | 实时检测主界面 | `LiveDemoTab` |
| `SensingTab.js` | 402 | WiFi 感知可视化 | `SensingTab` |
| `HardwareTab.js` | 174 | 硬件 CSI 模拟 | `HardwareTab` |
| `PoseDetectionCanvas.js` | 1,553 | 姿态 Canvas 渲染 | `PoseDetectionCanvas` |
| `ModelPanel.js` | 230 | 模型管理面板 | `ModelPanel` |
| `TrainingPanel.js` | 419 | 训练管理面板 | `TrainingPanel` |
| `SettingsPanel.js` | 972 | 设置面板 | `SettingsPanel` |
| `TabManager.js` | 138 | Tab 切换管理 | `TabManager` |
| `scene.js` | 196 | Three.js 场景 | `Scene` |
| `environment.js` | 476 | 3D 房间环境 | `Environment` |
| `body-model.js` | 645 | 3D 人体模型 | `BodyModel`, `BodyModelManager` |
| `gaussian-splats.js` | 452 | 3D 高斯信号场 | `GaussianSplatRenderer` |
| `signal-viz.js` | 467 | CSI 信号图表 | `SignalVisualization` |
| `dashboard-hud.js` | 429 | HUD 覆盖层 | `DashboardHUD` |

### 4.2 服务层依赖

| 服务 | 文件 | 职责 | 被组件使用 |
|------|------|------|-----------|
| `poseService` | `services/pose.service.js` | 姿态数据管理 | LiveDemoTab, PoseDetectionCanvas, DashboardTab |
| `sensingService` | `services/sensing.service.js` | WiFi 感知数据 | SensingTab, LiveDemoTab, DashboardTab |
| `modelService` | `services/model.service.js` | 模型生命周期 | ModelPanel, LiveDemoTab |
| `trainingService` | `services/training.service.js` | 训练工作流 | TrainingPanel, LiveDemoTab |
| `healthService` | `services/health.service.js` | 健康检查 | DashboardTab |
| `wsService` | `services/websocket.service.js` | WebSocket 管理 | poseService |
| `apiService` | `services/api.service.js` | REST API | 所有服务层 |

### 4.3 工具类依赖

| 工具 | 文件 | 职责 | 被组件使用 |
|------|------|------|-----------|
| `PoseRenderer` | `utils/pose-renderer.js` | 2D 姿态渲染 | PoseDetectionCanvas |

---

## 5. 依赖与外部交互

### 5.1 外部库依赖

| 库 | 用途 | 加载方式 |
|----|------|----------|
| **Three.js** (r128) | 3D 渲染 | CDN 动态加载 (`_loadThree`) |
| **OrbitControls** | 相机控制 | Three.js 内置 |

### 5.2 浏览器 API 使用

| API | 用途 | 使用位置 |
|-----|------|----------|
| `WebSocket` | 实时数据流 | sensing.service.js, pose.service.js |
| `ResizeObserver` | 响应式 Canvas 尺寸 | PoseDetectionCanvas.js, SensingTab.js |
| `localStorage` | 配置持久化 | SettingsPanel.js |
| `requestAnimationFrame` | 动画循环 | scene.js, gaussian-splats.js |
| `CanvasRenderingContext2D` | 2D 渲染 | pose-renderer.js, TrainingPanel.js |
| `WebGLRenderer` (Three.js) | 3D 渲染 | scene.js, gaussian-splats.js |

### 5.3 数据源状态机

```
                    ┌─────────────┐
         ┌─────────│ disconnected │
         │         └─────────────┘
         │                  │
         │                  ▼ start()
         │         ┌─────────────┐
         │         │  connecting │◄────────────────┐
         │         └─────────────┘                 │
         │                  │                      │
         │                  ▼ onopen               │
         │         ┌─────────────┐    source      │
         └────────►│  connected  │◄───────────────┤
                   └─────────────┘   != esp32     │
                          │                       │
            ┌─────────────┼─────────────┐        │
            ▼             ▼             ▼        │
      ┌─────────┐  ┌────────────┐  ┌──────────┐  │
      │  live   │  │server-sim  │  │reconnect │──┘
      │(ESP32)  │  │(no hw)     │  │(retrying)│
      └─────────┘  └────────────┘  └──────────┘
                                          │
                                          ▼ (max retries)
                                    ┌──────────┐
                                    │ simulated│
                                    │(client)  │
                                    └──────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存泄漏风险
| 位置 | 风险描述 | 严重程度 |
|------|----------|----------|
| `GaussianSplatRenderer` | WebGL 纹理/几何体未完全释放 | 中 |
| `BodyModelManager` | 多人跟踪时模型未正确清理 | 中 |
| `PoseDetectionCanvas` | ResizeObserver 未 disconnect | 低 |
| `LiveDemoTab` | 多个 setInterval 未清理 | 中 |

**缓解措施**:
- 所有组件提供 `dispose()` 方法
- Three.js 对象遍历释放 (`dispose()` 遍历 geometry/material)
- 服务层单例模式避免重复实例化

#### 6.1.2 性能瓶颈
| 位置 | 瓶颈描述 | 影响 |
|------|----------|------|
| `gaussian-splats.js:305-416` | 每帧更新 400 点属性数组 | CPU 密集型 |
| `pose-renderer.js:316-330` | 热力图模式遍历所有像素 | 高分辨率下卡顿 |
| `signal-viz.js:316-330` | 相位方差计算每帧遍历 | 可优化为增量计算 |

#### 6.1.3 兼容性边界
- **Three.js CDN 加载失败**: SensingTab 回退到 "3D rendering unavailable"
- **WebSocket 不可用**: 自动降级到模拟数据模式
- **localStorage 禁用**: SettingsPanel 静默失败 (try-catch)

### 6.2 代码质量问题

#### 6.2.1 重复代码
| 重复内容 | 位置 | 建议 |
|----------|------|------|
| Logger 创建 | 所有组件 | 提取为共享工具函数 |
| 状态徽章样式 | LiveDemoTab, SensingTab, DashboardTab | 提取为 StatusBadge 组件 |
| 按钮样式 | ModelPanel, TrainingPanel | 提取为共享 CSS 变量 |

#### 6.2.2 魔法数字
```javascript
// 建议提取为常量
const MAX_TRAIL_LENGTH = 10;  // PoseDetectionCanvas.js:52
const MAX_MODELS = 6;         // body-model.js:569
const INACTIVE_TIMEOUT = 3000; // body-model.js:570
const SIMULATION_INTERVAL = 500; // sensing.service.js:22
```

### 6.3 改进建议

#### 6.3.1 架构层面
1. **状态管理**: 引入轻量级状态管理 (如 Zustand) 替代服务层事件监听
2. **组件通信**: 使用 EventBus 替代直接服务依赖
3. **代码分割**: 3D 组件懒加载，减少初始包体积

#### 6.3.2 性能优化
1. **Web Worker**: 将 CSI 数据处理移至 Worker 线程
2. **虚拟滚动**: 训练记录列表大数据量优化
3. **GPU 加速**: 信号场使用 Compute Shader 替代 CPU 更新

#### 6.3.3 可维护性
1. **TypeScript 迁移**: 增加类型安全
2. **单元测试**: 为核心服务层添加测试
3. **Storybook**: 组件文档化

#### 6.3.4 功能增强
1. **离线模式**: PWA 支持，Service Worker 缓存
2. **多语言**: i18n 国际化支持
3. **主题系统**: 深色/浅色模式切换 (当前仅深色)

### 6.4 关键配置参数

| 参数 | 默认值 | 位置 | 说明 |
|------|--------|------|------|
| `confidenceThreshold` | 0.3 | pose.service.js:33 | 姿态检测置信度阈值 |
| `confidenceThresholdModelInference` | 0.15 | pose.service.js:34 | 模型推理时阈值 |
| `maxPersons` | 10 | pose.service.js:35 | 最大检测人数 |
| `SIM_FALLBACK_AFTER_ATTEMPTS` | 5 | sensing.service.js:21 | 模拟降级前重试次数 |
| `MAX_RECONNECT_ATTEMPTS` | 20 | sensing.service.js:18 | 最大重连次数 |
| `inactiveTimeout` | 3000ms | body-model.js:570 | 人体模型移除超时 |

---

## 7. 附录

### 7.1 文件引用速查

```
ui/components/
├── Tab 组件
│   ├── DashboardTab.js      → services/health.service.js, sensing.service.js
│   ├── LiveDemoTab.js       → services/pose.service.js, sensing.service.js, model.service.js, training.service.js
│   ├── SensingTab.js        → services/sensing.service.js, gaussian-splats.js
│   └── HardwareTab.js       → (独立，无服务依赖)
├── 面板组件
│   ├── ModelPanel.js        → services/model.service.js
│   ├── TrainingPanel.js     → services/training.service.js
│   └── SettingsPanel.js     → services/pose.service.js, websocket.service.js
├── Canvas 组件
│   └── PoseDetectionCanvas.js → utils/pose-renderer.js, SettingsPanel.js
├── 3D 渲染组件
│   ├── scene.js             → (Three.js 基础设施)
│   ├── environment.js       → (Three.js 场景对象)
│   ├── body-model.js        → (Three.js 人体模型)
│   ├── gaussian-splats.js   → (Three.js ShaderMaterial)
│   └── signal-viz.js        → (Three.js 图表)
└── 基础设施
    ├── TabManager.js        → (纯 DOM 操作)
    └── dashboard-hud.js     → (HUD 覆盖层)
```

### 7.2 调试技巧

1. **启用 Debug 模式**: LiveDemoTab 点击 "Debug Mode" 按钮
2. **查看服务日志**: 所有服务使用 `[SERVICE-LEVEL]` 前缀的 console 日志
3. **性能监控**: `poseService.getPerformanceMetrics()`
4. **WebSocket 状态**: `wsService.getAllConnectionStats()`

---

*文档结束*
