# RuView Observatory 深度研究文档

**研究范围**: `ui/observatory/` 目录  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

RuView Observatory 是一个基于 **Three.js** 的沉浸式 3D WiFi 感知可视化系统，用于展示 WiFi DensePose 人体姿态估计和生命体征监测的实时数据。它是 RuView 项目的核心可视化组件，提供电影级的 3D 场景渲染和交互式数据展示。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **3D 场景渲染** | 构建房间环境、人体线框模型、WiFi 信号场等 3D 元素 |
| **姿态可视化** | 基于 COCO 17 关键点格式渲染人体姿态（站立、行走、躺卧、跌倒等 7+ 种姿势） |
| **生命体征展示** | 实时显示心率、呼吸率、置信度等生理指标 |
| **场景模拟** | 提供 12 种预设场景的演示数据生成器 |
| **交互控制** | 支持相机轨道控制、设置面板、场景切换等用户交互 |
| **实时数据接入** | 支持 WebSocket 接入真实感知数据 |

### 1.3 使用场景

- **开发调试**: 可视化验证 DensePose 算法输出
- **产品演示**: 向客户展示 WiFi 感知技术能力
- **监控中心**: 作为实时感知系统的可视化大屏
- **算法验证**: 通过 Demo 数据验证场景识别算法

---

## 2. 功能点目的

### 2.1 功能模块划分

```
ui/observatory/
├── observatory.html          # 入口页面，包含 HUD DOM 结构
├── css/observatory.css       # 样式系统（Foundation 配色方案）
└── js/
    ├── main.js               # 场景编排器（核心入口）
    ├── hud-controller.js     # HUD 控制与设置面板
    ├── demo-data.js          # 演示数据生成器（12 场景）
    ├── pose-system.js        # 姿态关键点生成器
    ├── figure-pool.js        # 人体线框渲染池
    ├── scenario-props.js     # 场景道具管理
    ├── nebula-background.js  # 星云背景着色器
    ├── post-processing.js    # 后期处理（Bloom/暗角/颗粒）
    └── vitals-oracle.js      # 生命体征 3D 可视化（未在 main.js 中使用）
```

### 2.2 各功能点详细说明

#### 2.2.1 场景编排器 (main.js)

**目的**: 统筹整个 3D 场景的生命周期管理

**核心功能**:
- Three.js 场景初始化（Renderer/Scene/Camera/Controls）
- 光照系统设置（环境光+半球光+方向光+边缘光+顶光）
- 房间构建（网格地板+线框边界+反射地面）
- 路由器模型构建（带动画 LED 和天线）
- 动画主循环（requestAnimationFrame）
- 数据融合（Demo 数据 vs WebSocket 实时数据）
- 自适应质量调节（基于 FPS 动态调整特效等级）

**关键配置常量**:
```javascript
const C = {
  greenGlow:  0x00d878,   // 主色调：电光绿
  greenBright:0x3eff8a,
  greenDim:   0x0a6b3a,
  amber:      0xffb020,   // 数据色：琥珀
  blueSignal: 0x2090ff,   // 信号色：蓝
  redAlert:   0xff3040,   // 警报色：红
  redHeart:   0xff4060,   // 心率的红色
  bgDeep:     0x080c14,   // 背景：深蓝黑
};
```

#### 2.2.2 演示数据生成器 (demo-data.js)

**目的**: 生成逼真的合成 CSI 数据用于演示

**12 种预设场景**:

| 场景 ID | 名称 | 描述 |
|---------|------|------|
| `empty_room` | 空房间 | 基线校准，环境噪声模拟 |
| `single_breathing` | 生命体征 | 单人呼吸/心率检测，含 HRV 和 RSA 模拟 |
| `two_walking` | 多人追踪 | 两人行走，含碰撞避免和跟踪混淆模拟 |
| `fall_event` | 跌倒检测 | 跌倒事件完整时间线（失衡→撞击→微动→静止）|
| `sleep_monitoring` | 睡眠监测 | 睡眠分期（浅睡/深睡/REM）+ 呼吸暂停事件 |
| `intrusion_detect` | 入侵检测 | 门压变化→谨慎进入→角落检查→搜索抽屉 |
| `gesture_control` | 手势控制 | 4 种手势（挥手/左滑/画圈/指向）+ DTW 识别反馈 |
| `crowd_occupancy` | 人群计数 | 5 人场景，含聚集、穿行、进出事件 |
| `search_rescue` | 搜救模式 | 扫描→虚警→锁定→生命体征提取的完整流程 |
| `elderly_care` | 老年护理 | 步态分析（不对称检测）+ 坐下休息过渡 |
| `fitness_tracking` | 健身追踪 | 热身→开合跳→休息→深蹲→峰值→冷却 |
| `security_patrol` | 安保巡逻 | 矩形巡逻路线+检查点停留+异常区域响应 |

**技术特点**:
- 使用 `_mulberry32` 种子化 PRNG 保证可复现性
- `_makeCorrelatedNoise` 生成时间相关噪声（IIR 低通滤波）
- `_harmonicNoise` 基于正弦谐波的 Perlin-like 噪声
- 场景间 2 秒余弦交叉淡入淡出过渡
- 生理参数符合真实医学范围（HR 60-185 BPM，BR 8-40 RPM）

#### 2.2.3 姿态系统 (pose-system.js)

**目的**: 基于 COCO 17 关键点格式生成人体姿态

**支持的姿态类型**:

| 姿态 | 特征 |
|------|------|
| `standing` | 站立，含重心转移、头部转动、呼吸胸部起伏 |
| `walking` | 行走，含腿部摆动、手臂摆动、躯干扭转、头部上下颠簸 |
| `lying` | 躺卧，仰卧/侧卧自动切换，含微动和手指抽动 |
| `sitting` | 坐姿，含偶尔小动作、重心转移 |
| `fallen` | 跌倒后，含不规则抽搐、尝试移动、不对称呼吸 |
| `falling` | 跌落中，站立→跌倒插值，含手臂挥舞、头部后仰 |
| `exercising` | 锻炼，支持深蹲/开合跳两种子类型 |
| `gesturing` | 手势，支持挥手/左滑/画圈/指向 |
| `crouching` | 蹲伏，含重心转移、潜行微动 |

**COCO 17 关键点索引**:
```
0:nose  1:left_eye  2:right_eye  3:left_ear  4:right_ear
5:left_shoulder  6:right_shoulder  7:left_elbow  8:right_elbow
9:left_wrist  10:right_wrist  11:left_hip  12:right_hip
13:left_knee  14:right_knee  15:left_ankle  16:right_ankle
```

#### 2.2.4 人体渲染池 (figure-pool.js)

**目的**: 管理最多 4 个人体线框模型的渲染

**渲染层次**:
1. **关节 (Joints)**: 17 个球体，鼻子较小，关键关节带光晕
2. **骨骼 (Bones)**: 16 段圆柱体，锥形厚度（躯干粗、四肢细）
3. **身体段 (Body Segments)**: 12 段体积圆柱+头部球体，增加实体感
4. **光环 (Aura)**: 圆柱形光晕，姿态自适应形状
5. **点光源**: 每人一个点光源，增强氛围

**动画特性**:
- 平滑插值（lerp）避免位置跳变
- 次级运动延迟（ extremities lag more）
- 过冲效果（overshoot）增加有机感
- 呼吸同步脉动（joint scale + emissive intensity）

#### 2.2.5 场景道具 (scenario-props.js)

**目的**: 根据场景动态显示/隐藏房间家具

**道具类型**:

| 道具 | 场景 | 组成元素 |
|------|------|----------|
| `bed` | 睡眠监测 | 床架、床头板、床垫、褶皱床单、枕头、台灯 |
| `chair` | 老年护理 | 座椅、靠背、扶手、坐垫、边桌 |
| `exerciseMat` | 健身追踪 | 瑜伽垫、边界线、水瓶、毛巾 |
| `door` | 入侵检测 | 门框、半开门板、把手、合页、门缝光、窗户 |
| `rubbleWall` | 搜救模式 | 破碎墙体、裂缝、钢筋、碎石、灰尘粒子 |
| `screen` | 手势控制 | 电视框架、发光屏幕、支架、媒体柜 |
| `desk/desk2` | 人群计数 | 办公桌、显示器、键盘、办公椅、植物 |
| `camera1/camera2` | 安保巡逻 | 摄像头主体、镜头、支架、FOV 锥体、LED |

**动画效果**:
- 摄像头旋转扫描（正弦摆动）
- LED 状态灯闪烁
- 屏幕发光颜色渐变
- 灰尘粒子飘动
- 警报灯（跌倒/入侵时红色闪烁）

#### 2.2.6 HUD 控制器 (hud-controller.js)

**目的**: 管理所有 DOM 界面的交互和数据显示

**功能模块**:

| 模块 | 功能 |
|------|------|
| 生命体征面板 | 心率/呼吸率/置信度的数值+进度条显示，颜色编码（正常绿/警告黄/危险红）|
| 信号面板 | RSSI、方差、运动指数的数值显示，RSSI 历史 sparkline 图表 |
| 存在状态 | ABSENT/PRESENT/ACTIVE 三种状态指示器 |
| 跌倒警报 | 检测到跌倒时的红色闪烁警告 |
| 人数指示 | 点阵形式显示检测到的人数（最多 8 点）|
| 场景描述 | 当前场景的文字说明 |
| 边缘模块徽章 | 显示激活的算法模块（VITALS/GAIT/FALL 等）|
| 设置面板 | 4 标签页（渲染/线框/场景/数据），20+ 可调参数 |
| 快速选择 | 顶部场景下拉菜单 |

**数据平滑**: 使用 lerp（4%/帧）平滑生命体征数值变化，避免跳变

**预设配置**:
- `foundation`: 默认配置
- `cinematic`: 电影感（强 Bloom、暗角、低曝光）
- `minimal`: 极简（低特效、高透明度）
- `neon`: 霓虹（强发光、高对比）
- `tactical`: 战术风格（绿色线框、橙色关节）
- `medical`: 医疗监测（青色线框、红色关节）

#### 2.2.7 后期处理 (post-processing.js)

**目的**: 添加电影级视觉效果

**处理链**:
1. **RenderPass**: 基础场景渲染
2. **UnrealBloomPass**: 辉光效果（针对绿色线框优化）
3. **VignetteShader**: 自定义暗角着色器，包含：
   - 边缘暗角（vignette）
   - 色差（chromatic aberration）
   - 胶片颗粒（film grain）
   - 暖色调（warmth）

**质量等级**:
- Level 0: 关闭 Bloom 和特效（高性能）
- Level 1: 中等特效
- Level 2: 完整特效（默认）

#### 2.2.8 星云背景 (nebula-background.js)

**目的**: 程序化生成深邃的太空背景

**技术实现**:
- 基于 fBM（分形布朗运动）的 3D 噪声
- 多层噪声叠加（4 倍频）
- 缓慢旋转动画
- 稀疏星星粒子
- 质量自适应（2/3/4 倍频根据性能调整）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 初始化流程

```
new Observatory()
├── 加载本地存储设置
├── 创建 WebGLRenderer（ACESFilmicToneMapping）
├── 创建 Scene（雾效背景）
├── 创建 Camera（透视 50°）
├── 创建 OrbitControls（阻尼 0.08）
├── 设置光照系统（5 种光源）
├── 构建房间（网格+线框+反射地板）
├── 构建路由器模型
├── 初始化子系统
│   ├── NebulaBackground
│   ├── PostProcessing
│   ├── FigurePool（4 人池）
│   ├── PoseSystem
│   └── ScenarioProps
├── 构建特效
│   ├── DotMatrixMist（800 粒子点阵）
│   ├── ParticleTrail（200 粒子轨迹）
│   ├── WifiWaves（5 层球壳波动）
│   └── SignalField（20x20 信号场）
├── 初始化 HUD
├── 尝试 WebSocket 自动检测
└── 启动动画循环
```

#### 3.1.2 动画主循环

```
_animate()
├── requestAnimationFrame
├── 获取时间增量 dt
├── 数据源选择
│   ├── WebSocket 模式：使用 _liveData
│   └── Demo 模式：调用 demoData.update(dt)
├── 更新各子系统
│   ├── nebula.update(dt, elapsed)
│   ├── figurePool.update(data, elapsed)
│   ├── scenarioProps.update(data, scenario)
│   ├── _updateDotMatrixMist(data, elapsed)
│   ├── _updateParticleTrail(data, dt, elapsed)
│   ├── _updateWifiWaves(elapsed)
│   ├── _updateSignalField(data)
│   ├── hud.updateHUD(data, demoData)
│   └── hud.updateSparkline(data)
├── 路由器 LED 闪烁动画
├── 自动轨道相机（如启用）
├── 后期处理渲染
└── FPS 计算与质量自适应
```

#### 3.1.3 数据融合流程

```
数据输入
├── DemoDataGenerator.update(dt)
│   ├── 检查暂停状态
│   ├── 累加时间
│   ├── 自动场景切换（如启用）
│   ├── 调用对应场景的 _generate 方法
│   └── 场景间交叉淡入淡出
└── WebSocket 实时数据
    ├── _autoDetectLive() 自动探测
    ├── _connectWS(url) 建立连接
    ├── onmessage 解析 JSON
    └── 存储到 _liveData
```

### 3.2 数据结构

#### 3.2.1 SensingUpdate 数据协议

```typescript
interface SensingUpdate {
  type: 'sensing_update';
  timestamp: number;
  source: 'demo' | 'live';
  scenario: string;
  
  nodes: Array<{
    node_id: number;
    rssi_dbm: number;
    position: [number, number, number];
    amplitude: Float32Array;  // 64 个子载波幅度
    subcarrier_count: number;
  }>;
  
  features: {
    mean_rssi: number;
    variance: number;
    std: number;
    motion_band_power: number;
    breathing_band_power: number;
    dominant_freq_hz: number;
    spectral_power: number;
  };
  
  classification: {
    motion_level: 'absent' | 'present_still' | 'active';
    presence: boolean;
    confidence: number;
    fall_detected?: boolean;
    gesture?: string;
  };
  
  signal_field: {
    grid_size: [number, number, number];
    values: number[];  // 400 个值（20x20）
  };
  
  vital_signs: {
    breathing_rate_bpm: number;
    heart_rate_bpm: number;
    breathing_confidence: number;
    heart_rate_confidence: number;
    hrv_ms?: number;
  };
  
  persons: Array<{
    id: string;
    position: [number, number, number];
    motion_score: number;  // 0-255
    pose: string;
    facing: number;  // 弧度
    exerciseType?: string;
    gestureType?: string;
    gestureIntensity?: number;
    fallProgress?: number;
  }>;
  
  estimated_persons: number;
  edge_modules: Record<string, any>;
}
```

#### 3.2.2 设置存储结构

```javascript
const DEFAULTS = {
  // 后期处理
  bloom: 0.08, bloomRadius: 0.2, bloomThresh: 0.6,
  exposure: 1.3, vignette: 0.25, grain: 0.01, chromatic: 0.0005,
  
  // 线框外观
  boneThick: 0.018, jointSize: 0.035, glow: 0.3, trail: 0.35,
  wireColor: '#00d878', jointColor: '#ff4060', aura: 0.02,
  
  // 场景元素
  field: 0.45, waves: 0.4, ambient: 0.7, reflect: 0.2,
  fov: 50, orbitSpeed: 0.15, grid: true, room: true,
  
  // 数据
  scenario: 'auto', cycle: 30, dataSource: 'demo', wsUrl: '',
};
```

### 3.3 关键算法

#### 3.3.1 点阵雾气 (Dot Matrix Mist)

800 个粒子围绕主要人物形成"雾气"效果：
- 粒子分布在圆柱形体积内
- 根据姿态调整形状（站立=高瘦圆柱，躺卧=扁平椭圆）
- 跟随人物位置平滑插值
- 透明度随呼吸脉动

#### 3.3.2 粒子轨迹 (Particle Trail)

200 个粒子记录人物移动轨迹：
- 环形缓冲区存储位置历史
- 粒子年龄控制透明度（越老越淡）
- 从所有活跃人物位置发射
- 发射频率与运动分数相关（运动越快，发射越频繁）

#### 3.3.3 WiFi 波动 (Wifi Waves)

5 层半透明球壳从路由器位置扩散：
- 每层不同相位偏移
- 透明度随生命周期衰减
- 整体缓慢旋转
- 模拟 WiFi 信号传播

#### 3.3.4 信号场 (Signal Field)

20x20 地面网格显示信号强度分布：
- 颜色编码：低=绿，中=黄，高=红
- 基于高斯函数从人物位置扩散
- 支持多人物叠加
- 实时更新颜色属性

---

## 4. 关键代码路径与文件引用

### 4.1 入口与主控

| 文件 | 行数 | 职责 |
|------|------|------|
| `observatory.html` | 340 | HTML 结构，包含 HUD DOM 和设置面板 |
| `js/main.js` | 715 | Observatory 类，场景主控 |

### 4.2 核心模块

| 文件 | 行数 | 关键类/函数 |
|------|------|-------------|
| `js/demo-data.js` | 1794 | `DemoDataGenerator`，12 场景生成器 |
| `js/pose-system.js` | 567 | `PoseSystem`，9 种姿态生成 |
| `js/figure-pool.js` | 513 | `FigurePool`，4 人体渲染池 |
| `js/scenario-props.js` | 739 | `ScenarioProps`，8 种场景道具 |
| `js/hud-controller.js` | 567 | `HudController`，UI 控制 |

### 4.3 视觉效果

| 文件 | 行数 | 关键功能 |
|------|------|----------|
| `js/nebula-background.js` | 115 | 程序化星云背景（GLSL 着色器） |
| `js/post-processing.js` | 125 | Bloom + 暗角后期处理 |
| `css/observatory.css` | 698 | Foundation 配色方案 |

### 4.4 未使用/预留模块

以下文件存在但未被 `main.js` 引用：

| 文件 | 说明 |
|------|------|
| `js/vitals-oracle.js` | 生命体征 3D 可视化（环形轨道），预留模块 |
| `js/convergence-engine.js` | 文件存在但内容为空 |
| `js/holographic-panel.js` | 文件存在但内容为空 |
| `js/phase-constellation.js` | 文件存在但内容为空 |
| `js/presence-cartography.js` | 文件存在但内容为空 |
| `js/subcarrier-manifold.js` | 文件存在但内容为空 |

### 4.5 关键代码片段

#### 4.5.1 姿态生成入口 (pose-system.js:17-44)

```javascript
generateKeypoints(person, elapsed, breathPulse) {
  const pose = person.pose || 'standing';
  switch (pose) {
    case 'lying':       return this.poseLying(px, py, pz, elapsed, bp);
    case 'sitting':     return this.poseSitting(px, pz, elapsed, bp);
    case 'fallen':      return this.poseFallen(px, pz, elapsed);
    case 'falling':     return this.poseFalling(px, pz, elapsed, person.fallProgress);
    case 'exercising':  return this.poseExercising(px, pz, elapsed, person.exerciseType, person.exerciseTime);
    case 'gesturing':   return this.poseGesturing(px, pz, elapsed, person.gestureType, person.gestureIntensity);
    case 'crouching':   return this.poseCrouching(px, pz, elapsed, bp);
    case 'walking':     return this.poseWalking(px, pz, elapsed, ms, bp);
    default:            return this.poseStanding(px, pz, elapsed, ms, bp);
  }
}
```

#### 4.5.2 场景生成器路由 (demo-data.js:191-208)

```javascript
_generate(scenarioIdx, t) {
  const name = SCENARIOS[scenarioIdx];
  switch (name) {
    case 'empty_room':       return this._emptyRoom(t);
    case 'single_breathing': return this._singleBreathing(t);
    case 'two_walking':      return this._twoWalking(t);
    case 'fall_event':       return this._fallEvent(t);
    case 'sleep_monitoring': return this._sleepMonitoring(t);
    case 'intrusion_detect': return this._intrusionDetect(t);
    case 'gesture_control':  return this._gestureControl(t);
    case 'crowd_occupancy':  return this._crowdOccupancy(t);
    case 'search_rescue':    return this._searchRescue(t);
    case 'elderly_care':     return this._elderlyCare(t);
    case 'fitness_tracking': return this._fitnessTracking(t);
    case 'security_patrol':  return this._securityPatrol(t);
  }
}
```

#### 4.5.3 WebSocket 自动检测 (main.js:438-473)

```javascript
_autoDetectLive() {
  const candidates = [
    window.location.origin,
    `http://${host}:8765`,
    `http://${host}:3000`,
  ];
  
  const tryNext = (i) => {
    if (i >= unique.length) return;
    fetch(`${base}/health`, { signal: AbortSignal.timeout(1500) })
      .then(r => r.ok ? r.json() : Promise.reject())
      .then(data => {
        if (data?.status === 'ok') {
          const wsUrl = `${wsProto}//${urlObj.host}/ws/sensing`;
          this._connectWS(wsUrl);
        }
      })
      .catch(() => tryNext(i + 1));
  };
  tryNext(0);
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| Three.js | r160 | 3D 渲染核心 |
| Three.js addons | r160 | EffectComposer、OrbitControls、Bloom |

**CDN 引入** (observatory.html:329-336):
```html
<script type="importmap">
{
  "imports": {
    "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
    "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
  }
}
</script>
```

### 5.2 与后端交互

#### 5.2.1 WebSocket 协议

**连接端点**: `ws://host:port/ws/sensing`

**健康检查**: `http://host:port/health` → `{ status: 'ok' }`

**消息格式**: JSON 格式的 `SensingUpdate` 对象

#### 5.2.2 调用方

- `ui/index.html` 中的导航链接到 `observatory.html`
- 可作为独立页面直接访问

### 5.3 内部模块依赖图

```
main.js
├── demo-data.js (数据输入)
├── nebula-background.js (背景)
├── post-processing.js (后期处理)
├── figure-pool.js (人体渲染)
│   └── pose-system.js (姿态生成)
├── scenario-props.js (场景道具)
└── hud-controller.js (UI 控制)

observatory.html (DOM 结构)
└── css/observatory.css (样式)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 粒子数量过多 | 800+200+400=1400 粒子在低端设备可能卡顿 | 已实现自适应质量降级 |
| 后期处理开销 | Bloom + 自定义着色器在移动设备较重 | 质量等级 0 可关闭特效 |
| 内存泄漏 | Three.js 几何体/材质需手动 dispose | 已实现 dispose 方法 |

#### 6.1.2 兼容性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| WebGL 不支持 | 旧浏览器/设备无法运行 | 需添加降级提示 |
| 高 DPI 显示 | Retina 屏幕渲染开销大 | 已限制 pixelRatio <= 2 |
| localStorage 禁用 | 隐私模式设置无法保存 | try-catch 包裹 |

#### 6.1.3 数据协议风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| WebSocket 断连 | 网络波动导致连接中断 | 自动回退到 Demo 模式 |
| 数据格式不匹配 | 后端协议变更导致解析失败 | try-catch 包裹 JSON 解析 |

### 6.2 边界限制

#### 6.2.1 功能边界

- **最大人数**: 4 人（FigurePool 硬编码限制）
- **子载波数**: 64（WiFi CSI 标准）
- **信号场网格**: 20x20（400 个单元格）
- **场景数量**: 12 种预设场景
- **姿态类型**: 9 种基本姿态

#### 6.2.2 性能边界

- **目标 FPS**: 60fps（自适应降级到 30fps）
- **质量等级**: 3 级（0=低/1=中/2=高）
- **粒子上限**: 1400 个

### 6.3 改进建议

#### 6.3.1 高优先级

1. **接入 VitalsOracle**
   - 当前 `vitals-oracle.js` 已实现但未使用
   - 建议作为独立面板或 3D 场景中的生命体征可视化元素

2. **完成预留模块**
   - `convergence-engine.js`: 多源数据融合引擎
   - `holographic-panel.js`: 悬浮信息面板
   - `phase-constellation.js`: 相位星座图
   - `presence-cartography.js`: 存在热力图
   - `subcarrier-manifold.js`: 子载波流形可视化

3. **WebSocket 重连机制**
   - 当前断开后仅回退到 Demo 模式
   - 建议添加指数退避重连逻辑

#### 6.3.2 中优先级

4. **性能优化**
   - 使用 InstancedMesh 批量渲染粒子
   - LOD（细节层次）系统：远距离简化模型
   - Web Worker 卸载数据生成计算

5. **交互增强**
   - 人物选择高亮
   - 点击人物显示详细信息面板
   - 时间轴回放功能

6. **可访问性**
   - 键盘导航支持
   - 屏幕阅读器支持
   - 高对比度模式

#### 6.3.3 低优先级

7. **代码组织**
   - 将 `main.js` 拆分为更小的模块（>700 行）
   - 添加 TypeScript 类型定义
   - 单元测试覆盖

8. **视觉效果**
   - 体积光效果
   - 屏幕空间反射（SSR）
   - 环境光遮蔽（SSAO）

### 6.4 技术债务

| 问题 | 位置 | 建议 |
|------|------|------|
| 魔法数字 | 多处 | 提取为命名常量 |
| 硬编码路径 | main.js:441 | 配置化 CDN 路径 |
| 重复代码 | demo-data.js | 提取场景基类 |
| 缺少错误边界 | WebSocket | 添加全局错误处理 |

---

## 7. 附录

### 7.1 文件清单

```
ui/observatory/
├── observatory.html              [340 lines] 入口 HTML
├── css/
│   └── observatory.css           [698 lines] 样式系统
└── js/
    ├── main.js                   [715 lines] 主场景编排器
    ├── hud-controller.js         [567 lines] HUD 控制器
    ├── demo-data.js              [1794 lines] 演示数据生成器
    ├── pose-system.js            [567 lines] 姿态生成器
    ├── figure-pool.js            [513 lines] 人体渲染池
    ├── scenario-props.js         [739 lines] 场景道具
    ├── nebula-background.js      [115 lines] 星云背景
    ├── post-processing.js        [125 lines] 后期处理
    ├── vitals-oracle.js          [187 lines] 生命体征 3D 可视化（未使用）
    ├── convergence-engine.js     [0 lines] 预留
    ├── holographic-panel.js      [0 lines] 预留
    ├── phase-constellation.js    [0 lines] 预留
    ├── presence-cartography.js   [0 lines] 预留
    └── subcarrier-manifold.js    [0 lines] 预留
```

### 7.2 相关文档

- `docs/adr/ADR-047-psychohistory-observatory-visualization.md`: 架构决策记录
- `docs/user-guide.md`: 用户指南（含 Observatory 使用说明）
- `docs/adr/ADR-053-ui-design-system.md`: UI 设计系统

---

*文档结束*
