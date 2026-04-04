# UI 目录研究文档

## 1. 场景与职责

### 1.1 模块定位

`ui/` 目录是 WiFi DensePose 项目的前端用户界面实现，负责：
- **实时人体姿态检测可视化**：通过 WebSocket 接收后端姿态数据并渲染
- **WiFi 信号感知可视化**：3D 高斯 splat 渲染 CSI (Channel State Information) 数据
- **硬件配置管理**：3×3 天线阵列状态模拟与 CSI 数据展示
- **模型训练管理**：CSI 数据录制、模型训练、LoRA 微调
- **系统健康监控**：API 状态、硬件状态、推理服务状态监控

### 1.2 运行环境
- **部署方式**：纯前端静态文件，通过 `python -m http.server 3000` 启动
- **浏览器支持**：现代浏览器（ES6+、WebSocket、Canvas、WebGL）
- **后端依赖**：
  - FastAPI 服务 (端口 8000)：姿态检测 API
  - Python sensing WebSocket (端口 8765)：CSI 数据流
- **移动端支持**：包含 React Native 移动应用 (`ui/mobile/`)

### 1.3 典型使用场景

| 场景 | 功能描述 |
|------|----------|
| 实时监控 | Dashboard 展示系统状态、人员计数、区域占用 |
| 姿态演示 | Live Demo 标签页展示实时人体骨骼检测 |
| 信号分析 | Sensing 标签页 3D 可视化 WiFi 信号场 |
| 硬件调试 | Hardware 标签页模拟天线阵列配置 |
| 模型训练 | Training 标签页管理 CSI 录制和模型训练 |

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 标签页管理 (TabManager)
**文件**: `components/TabManager.js`

| 功能 | 目的 |
|------|------|
| 标签切换 | 管理 8+ 个功能标签页的显示/隐藏 |
| 状态同步 | 标签切换时通知各组件进行状态更新 |
| 动态控制 | 支持启用/禁用、显示/隐藏、徽章提示 |

**关键方法**:
```javascript
switchTab(tabElement)      // 切换标签
onTabChange(callback)      // 注册切换回调
setTabEnabled(tabId, bool) // 启用/禁用标签
setTabBadge(tabId, badge)  // 设置徽章
```

#### 2.1.2 仪表板 (DashboardTab)
**文件**: `components/DashboardTab.js`

| 功能 | 目的 |
|------|------|
| 系统状态监控 | 显示 API、硬件、推理、流服务状态 |
| 资源监控 | CPU、内存、磁盘使用率进度条 |
| 实时统计 | 活跃人员数、平均置信度、检测总数 |
| 区域占用 | 各 zone 的人员分布统计 |
| 数据源指示 | 区分 ESP32 实时数据 vs 模拟数据 |

**数据源状态映射**:
```javascript
{
  'live':             { text: 'ESP32',     status: 'healthy' },
  'server-simulated': { text: 'SIMULATED', status: 'warning' },
  'reconnecting':     { text: 'RECONNECTING', status: 'degraded' },
  'simulated':        { text: 'OFFLINE',   status: 'unhealthy' }
}
```

#### 2.1.3 实时演示 (LiveDemoTab)
**文件**: `components/LiveDemoTab.js`

| 功能 | 目的 |
|------|------|
| 姿态检测画布 | 集成 PoseDetectionCanvas 组件 |
| 模型控制 | 加载/卸载 .rvf 模型、LoRA 配置 |
| A/B 对比 | Signal-Derived vs Model Inference 分屏对比 |
| 快速录制 | 60 秒 CSI 数据快速录制 |
| 数据源横幅 | 醒目显示当前数据来源 |

**姿态估计模式**:
- `signal_derived`: 基于 CSI 信号特征推导
- `model_inference`: 神经网络模型推理

#### 2.1.4 信号感知 (SensingTab)
**文件**: `components/SensingTab.js`

| 功能 | 目的 |
|------|------|
| 3D 信号场 | Three.js 高斯 splat 渲染 WiFi 信号场 |
| 实时指标 | RSSI、方差、运动频带、呼吸频带 |
| 分类结果 | 人员存在状态 (absent/present_still/active) |
| 节点状态 | 多 ESP32 节点 RSSI 和分类监控 |
| 历史曲线 | RSSI  sparkline 趋势图 |

**信号特征指标**:
- `mean_rssi`: 平均信号强度 (dBm)
- `variance`: 信号方差
- `motion_band_power`: 运动频带功率
- `breathing_band_power`: 呼吸频带功率
- `spectral_power`: 频谱功率

#### 2.1.5 硬件配置 (HardwareTab)
**文件**: `components/HardwareTab.js`

| 功能 | 目的 |
|------|------|
| 天线阵列 | 3×3 网格展示 3 TX + 6 RX 天线 |
| 点击切换 | 点击天线切换激活/停用状态 |
| CSI 模拟 | 根据活跃天线数生成模拟 CSI 数据 |
| 信号质量 | 基于 TX/RX 比例计算信号质量百分比 |

#### 2.1.6 训练面板 (TrainingPanel)
**文件**: `components/TrainingPanel.js`

| 功能 | 目的 |
|------|------|
| CSI 录制 | 启动/停止 CSI 数据录制会话 |
| 训练配置 | epochs、batch_size、learning_rate 配置 |
| 进度监控 | 实时 loss/PCK 曲线、epoch 进度条 |
| 训练模式 | Training / Pretrain / LoRA 三种模式 |
| 完成统计 | 最佳 PCK、最佳 epoch、总 epoch |

#### 2.1.7 模型面板 (ModelPanel)
**文件**: `components/ModelPanel.js`

| 功能 | 目的 |
|------|------|
| 模型列表 | 展示所有 .rvf 模型文件 |
| 模型加载 | 加载/卸载模型到推理服务 |
| LoRA 配置 | 激活 LoRA 微调配置 |
| 模型元数据 | 版本、PCK 分数、大小、推理延迟 |

---

## 3. 具体技术实现

### 3.1 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                      WiFiDensePoseApp                       │
│                         (app.js)                            │
├─────────────┬─────────────┬─────────────┬───────────────────┤
│  Dashboard  │   Hardware  │  LiveDemo   │     Sensing       │
│    Tab      │     Tab     │    Tab      │      Tab          │
├─────────────┴─────────────┴─────────────┴───────────────────┤
│                      TabManager                             │
├─────────────────────────────────────────────────────────────┤
│  api.service  │  ws.service  │  pose.service  │  sensing.svc │
├─────────────────────────────────────────────────────────────┤
│                     backend-detector                        │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 姿态数据格式 (Pose Data)
```typescript
interface PoseData {
  timestamp: string;
  frame_id: string;
  persons: Person[];
  zone_summary: Record<string, number>;
  processing_time_ms: number;
  pose_source?: 'signal_derived' | 'model_inference';
  metadata: {
    mock_data: boolean;
    source: string;
    zone_id?: string;
  };
}

interface Person {
  person_id: string;
  confidence: number;
  bbox?: { x, y, width, height };
  keypoints: Keypoint[];
  zone_id?: string;
}

interface Keypoint {
  x: number;        // 像素坐标或 0-1 归一化
  y: number;
  confidence: number;
  name?: string;    // COCO 关键点名称
}
```

#### 3.2.2 感知数据格式 (Sensing Data)
```typescript
interface SensingData {
  type: 'sensing_update';
  timestamp: number;
  source: 'live' | 'simulated' | 'esp32';
  _simulated?: boolean;  // 客户端模拟标记
  nodes: Node[];
  features: {
    mean_rssi: number;
    variance: number;
    motion_band_power: number;
    breathing_band_power: number;
    spectral_power: number;
    dominant_freq_hz: number;
    change_points: number;
  };
  classification: {
    motion_level: 'absent' | 'present_still' | 'active';
    presence: boolean;
    confidence: number;
  };
  signal_field: {
    grid_size: [number, number, number];
    values: number[];  // 20×20 = 400 个信号强度值
  };
}
```

#### 3.2.3 WebSocket 消息格式
```typescript
interface WsMessage {
  type: 'pose_data' | 'connection_established' | 'pong' | 'error';
  timestamp?: string;
  zone_id?: string;
  data?: PoseData;
  payload?: any;
}
```

### 3.3 关键流程

#### 3.3.1 应用初始化流程
```javascript
// app.js WiFiDensePoseApp.init()
1. setupErrorHandling()      // 全局错误捕获
2. initializeServices()      // 初始化服务
   - apiService 配置拦截器
   - backendDetector 检测后端可用性
   - 如后端不可用，启动 mockServer
   - healthService 检查后端健康
   - sensingService 启动 WebSocket
3. initializeComponents()    // 初始化 UI 组件
   - TabManager 初始化
   - DashboardTab 初始化
   - HardwareTab 初始化
   - LiveDemoTab 初始化
   - SensingTab 懒加载
   - TrainingPanel/ModelPanel 动态导入
4. setupEventListeners()     // 全局事件监听
```

#### 3.3.2 姿态流连接流程
```javascript
// pose.service.js startPoseStream()
1. 验证流选项 (zoneIds, minConfidence, maxFps)
2. 设置连接状态为 'connecting'
3. wsService.connect() 建立 WebSocket
   - 构建 ws://host/api/v1/stream/pose URL
   - 添加 zone_ids, min_confidence, token 参数
   - 设置 onOpen/onMessage/onError/onClose 回调
4. 设置连接状态监控
5. 返回 connectionId
```

#### 3.3.3 感知服务重连流程
```javascript
// sensing.service.js
1. _connect() 尝试连接 ws://host/ws/sensing
2. onopen: 
   - 重置重连计数
   - _detectServerSource() 获取 /api/v1/status
   - 根据 source 设置 dataSource ('live' | 'server-simulated')
3. onclose (非正常关闭):
   - _scheduleReconnect() 指数退避重连
   - 重连延迟: [1s, 2s, 4s, 8s, 16s]
   - 最大重连次数: 20 次
   - 5 次失败后启动客户端模拟
4. _fallbackToSimulation():
   - 生成模拟 CSI 数据
   - 500ms 间隔推送
```

#### 3.3.4 姿态渲染流程
```javascript
// pose-renderer.js render()
1. clearCanvas() 清空画布
2. 根据 mode 选择渲染方式:
   - 'skeleton': renderSkeletonMode()
   - 'keypoints': renderKeypointsMode()
   - 'heatmap': renderHeatmapMode()
   - 'dense': renderDenseMode()
3. renderSkeletonMode():
   - 遍历 persons
   - _getSmoothedKeypoints() 平滑关键点
   - renderSkeleton() 绘制骨骼连线
   - renderKeypoints() 绘制关键点
   - renderBoundingBox() 绘制边界框
   - renderConfidenceScore() 绘制置信度
4. updatePerformanceMetrics() 更新 FPS
```

### 3.4 渲染模式详解

#### 3.4.1 Skeleton 模式
- 绘制 17 个 COCO 关键点
- 16 条骨骼连接线
- 支持置信度阈值过滤
- 线宽随置信度变化

#### 3.4.2 Keypoints 模式
- 大彩色圆点表示关键点
- 按身体部位着色
- 无骨骼连线
- 适合精确位置观察

#### 3.4.3 Heatmap 模式
- 高斯径向渐变表示关键点
- 不同人员使用不同色相
- 透明度表示置信度
- 轻量骨骼连线叠加

#### 3.4.4 Dense 模式
- 身体部位填充多边形
- 6 个部位分组 (head, torso, left_arm, right_arm, left_leg, right_leg)
- 半透明填充 + 粗边框
- 关键点圆点叠加

### 3.5 3D 高斯 Splat 渲染

**文件**: `components/gaussian-splats.js`

```javascript
// 自定义 ShaderMaterial
const SPLAT_VERTEX = `
  attribute float splatSize;
  attribute vec3  splatColor;
  attribute float splatOpacity;
  varying vec3  vColor;
  varying float vOpacity;
  void main() {
    vColor = splatColor;
    vOpacity = splatOpacity;
    vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
    gl_PointSize = splatSize * (300.0 / -mvPosition.z);
    gl_Position = projectionMatrix * mvPosition;
  }
`;

const SPLAT_FRAGMENT = `
  varying vec3 vColor;
  varying float vOpacity;
  void main() {
    float dist = length(gl_PointCoord - vec2(0.5));
    if (dist > 0.5) discard;
    float alpha = smoothstep(0.5, 0.2, dist) * vOpacity;
    gl_FragColor = vec4(vColor, alpha);
  }
`;
```

**颜色映射**: 蓝色(安静) → 青色 → 绿色(有人) → 黄色 → 红色(活跃运动)

---

## 4. 关键代码路径与文件引用

### 4.1 入口与配置

| 文件 | 职责 |
|------|------|
| `index.html` | 主页面结构，8 个标签页容器 |
| `app.js` | 应用入口，WiFiDensePoseApp 类 |
| `config/api.config.js` | API 端点配置、URL 构建工具 |
| `style.css` | 全局样式、CSS 变量、组件样式 |
| `start-ui.sh` | 启动脚本 (端口 3000) |

### 4.2 服务层

| 文件 | 职责 | 关键类/函数 |
|------|------|-------------|
| `services/api.service.js` | HTTP API 封装 | ApiService, 拦截器 |
| `services/websocket.service.js` | WebSocket 管理 | WebSocketService, 心跳、重连 |
| `services/pose.service.js` | 姿态数据服务 | PoseService, 流管理 |
| `services/sensing.service.js` | 感知数据服务 | SensingService, 模拟回退 |
| `services/health.service.js` | 健康检查 | HealthService, 轮询监控 |
| `services/model.service.js` | 模型管理 | 加载/卸载/LoRA |
| `services/training.service.js` | 训练管理 | 录制/训练/进度 |

### 4.3 组件层

| 文件 | 职责 | 关键类 |
|------|------|--------|
| `components/TabManager.js` | 标签管理 | TabManager |
| `components/DashboardTab.js` | 仪表板 | DashboardTab |
| `components/LiveDemoTab.js` | 实时演示 | LiveDemoTab |
| `components/SensingTab.js` | 信号感知 | SensingTab |
| `components/HardwareTab.js` | 硬件配置 | HardwareTab |
| `components/PoseDetectionCanvas.js` | 姿态画布 | PoseDetectionCanvas |
| `components/SettingsPanel.js` | 设置面板 | SettingsPanel |
| `components/TrainingPanel.js` | 训练面板 | TrainingPanel |
| `components/ModelPanel.js` | 模型面板 | ModelPanel |
| `components/gaussian-splats.js` | 3D 渲染 | GaussianSplatRenderer |

### 4.4 工具层

| 文件 | 职责 |
|------|------|
| `utils/pose-renderer.js` | 2D 姿态渲染器 (4 种模式) |
| `utils/backend-detector.js` | 后端可用性检测 |
| `utils/mock-server.js` | 模拟后端 (测试用) |

### 4.5 测试

| 文件 | 职责 |
|------|------|
| `tests/test-runner.js` | 测试框架、单元测试 |
| `tests/test-runner.html` | 测试页面 |
| `tests/integration-test.html` | 集成测试页面 |

### 4.6 关键代码引用

**WebSocket URL 构建** (`config/api.config.js:115-135`):
```javascript
export function buildWsUrl(endpoint, params = {}) {
  const isSecure = window.location.protocol === 'https:';
  const protocol = isSecure ? API_CONFIG.WSS_PREFIX : API_CONFIG.WS_PREFIX;
  const host = window.location.host;
  let url = `${protocol}${host}${endpoint}`;
  // ...
}
```

**姿态数据验证** (`services/pose.service.js:400-433`):
```javascript
validatePoseData(poseData) {
  const errors = [];
  if (!poseData || typeof poseData !== 'object') {
    errors.push('Pose data must be an object');
  }
  if (poseData.pose && poseData.pose.persons) {
    const persons = poseData.pose.persons;
    if (!Array.isArray(persons)) {
      errors.push('Persons must be an array');
    }
    // ...
  }
}
```

**关键点平滑** (`utils/pose-renderer.js:74-98`):
```javascript
_getSmoothedKeypoints(personIdx, keypoints) {
  let prev = this._smoothedKeypoints.get(personIdx);
  if (!prev || prev.length !== keypoints.length) {
    prev = keypoints.map(kp => ({ ... }));
    this._smoothedKeypoints.set(personIdx, prev);
    return keypoints;
  }
  const alpha = this._lerpAlpha; // 0.25
  const smoothed = keypoints.map((kp, i) => ({
    ...kp,
    x: this._lerp(prev[i].x, kp.x, alpha),
    y: this._lerp(prev[i].y, kp.y, alpha),
  }));
  // ...
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 加载方式 |
|------|------|----------|
| Three.js (r128) | 3D 信号场渲染 | CDN 动态加载 |
| WebSocket API | 实时数据流 | 原生浏览器 API |
| ResizeObserver | 画布自适应 | 原生浏览器 API |
| localStorage | 设置持久化 | 原生浏览器 API |

### 5.2 后端 API 端点

| 端点 | 方法 | 用途 |
|------|------|------|
| `/health/live` | GET | 存活检查 |
| `/health/health` | GET | 系统健康 |
| `/api/v1/info` | GET | API 信息 |
| `/api/v1/status` | GET | 服务状态 |
| `/api/v1/pose/current` | GET | 当前姿态 |
| `/api/v1/pose/stats` | GET | 统计信息 |
| `/api/v1/pose/zones/summary` | GET | 区域汇总 |

### 5.3 WebSocket 端点

| 端点 | 用途 |
|------|------|
| `/api/v1/stream/pose` | 姿态数据流 |
| `/api/v1/stream/events` | 系统事件流 |
| `/ws/sensing` | CSI 感知数据流 |

### 5.4 服务间依赖

```
DashboardTab ──┬──> healthService
               └──> sensingService (数据源指示)

LiveDemoTab ───┬──> poseService
               ├──> sensingService (数据源)
               ├──> modelService (可选)
               └──> trainingService (可选)

SensingTab ────> sensingService

TrainingPanel ─> trainingService

ModelPanel ────> modelService

PoseDetectionCanvas ──> poseService
                      └──> PoseRenderer
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 连接稳定性
- **风险**: WebSocket 断开后重连期间数据丢失
- **影响**: 用户看到卡顿或跳变
- **缓解**: 指数退避重连 + 客户端模拟回退

#### 6.1.2 内存泄漏
- **风险**: ResizeObserver 和动画帧未正确清理
- **位置**: `PoseDetectionCanvas`, `GaussianSplatRenderer`
- **缓解**: dispose() 方法中清理，但需确保调用

#### 6.1.3 XSS 漏洞
- **风险**: innerHTML 使用不当
- **位置**: 早期代码使用 innerHTML 拼接 HTML
- **缓解**: 已部分修复为 textContent，但需全面审计

#### 6.1.4 模拟数据混淆
- **风险**: 客户端模拟数据可能被误认为真实数据
- **缓解**: `_simulated: true` 标记 + 数据源横幅

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 无后端 | 启动 mockServer，显示警告 |
| 无 WebSocket | 切换到模拟模式 |
| 高延迟 (>5s) | 显示重连中状态 |
| 大量人员 (>10) | 置信度阈值过滤 |
| 低置信度关键点 | 不渲染 |
| 移动端 | 独立 React Native 实现 |

### 6.3 改进建议

#### 6.3.1 架构层面
1. **状态管理**: 引入集中式状态管理 (如 Zustand/Redux)
   - 当前各组件独立管理状态，同步复杂
   - 建议统一 sensing/pose 数据源状态

2. **类型安全**: 添加 TypeScript
   - 当前纯 JavaScript，缺乏类型检查
   - 关键接口已在文档中定义，可迁移

3. **模块化**: 使用 ES 模块动态导入优化加载
   - 当前部分懒加载，可进一步拆分

#### 6.3.2 性能优化
1. **渲染优化**:
   - 使用 OffscreenCanvas 进行后台渲染
   - WebWorker 处理数据解析
   - 虚拟滚动处理大量人员

2. **网络优化**:
   - WebSocket 消息压缩
   - 增量更新而非全量
   - 自适应帧率 (根据网络状况)

3. **内存优化**:
   - 姿态轨迹使用环形缓冲区
   - 3D 场景对象池化

#### 6.3.3 功能增强
1. **录制回放**: 支持 CSI/姿态数据录制和回放
2. **多视角**: 支持同时显示多个 zone 的视角
3. **告警系统**: 人员异常行为检测和通知
4. **配置同步**: 后端存储用户配置

#### 6.3.4 测试覆盖
1. **单元测试**: 当前 test-runner.js 覆盖基础功能
2. **E2E 测试**: 添加 Playwright/Cypress 测试
3. **视觉回归**: 姿态渲染结果对比测试

### 6.4 代码质量建议

1. **统一错误处理**: 当前各服务错误处理不一致
2. **日志级别**: 添加可配置的日志级别控制
3. **性能监控**: 集成 Web Vitals 监控
4. **代码分割**: 按标签页懒加载代码

---

## 附录：文件清单

```
ui/
├── index.html                    # 主页面
├── app.js                        # 应用入口
├── style.css                     # 全局样式
├── start-ui.sh                   # 启动脚本
├── config/
│   └── api.config.js             # API 配置
├── components/
│   ├── TabManager.js             # 标签管理
│   ├── DashboardTab.js           # 仪表板
│   ├── HardwareTab.js            # 硬件配置
│   ├── LiveDemoTab.js            # 实时演示
│   ├── SensingTab.js             # 信号感知
│   ├── PoseDetectionCanvas.js    # 姿态画布
│   ├── SettingsPanel.js          # 设置面板
│   ├── TrainingPanel.js          # 训练面板
│   ├── ModelPanel.js             # 模型面板
│   └── gaussian-splats.js        # 3D 渲染
├── services/
│   ├── api.service.js            # HTTP 服务
│   ├── websocket.service.js      # WebSocket 服务
│   ├── pose.service.js           # 姿态服务
│   ├── sensing.service.js        # 感知服务
│   ├── health.service.js         # 健康服务
│   ├── model.service.js          # 模型服务
│   ├── training.service.js       # 训练服务
│   └── stream.service.js         # 流服务
├── utils/
│   ├── pose-renderer.js          # 2D 渲染器
│   ├── backend-detector.js       # 后端检测
│   └── mock-server.js            # 模拟服务器
└── tests/
    ├── test-runner.html          # 测试页面
    ├── test-runner.js            # 测试框架
    └── integration-test.html     # 集成测试
```

---

*文档生成时间: 2026-04-05*
*研究范围: ui/ 目录代码、脚本、配置、测试*
*排除范围: README、docs、Docs、markdown 文档*
