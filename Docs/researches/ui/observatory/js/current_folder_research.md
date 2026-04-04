# RuView Observatory — JavaScript 模块深度研究文档

**研究范围**: `ui/observatory/js/` 目录下所有 JavaScript 模块  
**研究执行器**: kimi (k2p5)  
**文档生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 整体定位

`ui/observatory/js/` 是 RuView 项目的 **WiFi 感知可视化核心模块**，基于 Three.js 构建了一个实时的 3D 观测站（Observatory），用于可视化展示 WiFi CSI（Channel State Information）人体姿态感知系统的输出数据。

### 1.2 核心职责

| 职责维度 | 具体描述 |
|---------|---------|
| **数据可视化** | 将 WiFi 感知数据（RSSI、CSI 幅度/相位、人体姿态、生命体征）渲染为 3D 图形 |
| **场景模拟** | 通过 DemoDataGenerator 生成 12 种真实场景的合成数据，支持演示和开发测试 |
| **交互控制** | 提供 Settings 面板、场景切换、相机控制、实时/演示模式切换 |
| **多人在线框渲染** | 支持最多 4 个人体线框模型的实时渲染，包含 7 种姿态类型 |
| **实时数据接入** | 通过 WebSocket 接入真实感知服务器数据，支持自动检测和回退 |

### 1.3 系统架构角色

```
┌─────────────────────────────────────────────────────────────┐
│                    RuView Observatory                        │
├─────────────────────────────────────────────────────────────┤
│  数据层  │  DemoDataGenerator  │  WebSocket Live Data       │
├─────────────────────────────────────────────────────────────┤
│  逻辑层  │  PoseSystem  │  FigurePool  │  ScenarioProps      │
├─────────────────────────────────────────────────────────────┤
│  渲染层  │  Three.js Scene  │  PostProcessing  │  HUD       │
├─────────────────────────────────────────────────────────────┤
│  特效层  │  NebulaBackground  │  DotMatrixMist  │  WifiWaves │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 模块功能矩阵

| 模块文件 | 功能目的 | 关键特性 |
|---------|---------|---------|
| `main.js` | 场景 orchestrator，主入口 | 初始化 Three.js、管理渲染循环、协调各子系统 |
| `hud-controller.js` | DOM-based HUD 管理 | 生命体征显示、设置面板、场景描述、数据源自指示 |
| `demo-data.js` | 合成数据生成器 | 12 种场景、时序相关噪声、生理准确的生命体征模拟 |
| `pose-system.js` | 人体姿态关键点生成 | COCO 17 关键点格式、7 种姿态类型、呼吸同步微动 |
| `figure-pool.js` | 人体线框渲染池 | 4 人池化、骨骼锥形、关节光晕、姿态自适应光环 |
| `scenario-props.js` | 场景道具管理 | 床/椅子/门/瓦砾墙/屏幕/办公桌/摄像头等 7 类道具 |
| `nebula-background.js` | 背景氛围渲染 | FBM 噪声、动态星云、自适应质量 |
| `post-processing.js` | 后处理效果 | Bloom、暗角、色差、胶片颗粒、暖色调 |
| `convergence-engine.js` | 统计聚合引擎 | RSSI 波形、人员光球、分类文本、跌倒警报环 |
| `vitals-oracle.js` | 生命体征可视化 | 呼吸/心率双环、节拍闪烁、轨迹粒子 |
| `presence-cartography.js` | 存在热力图 | 20×4×20 体素网格、InstancedMesh、人员光源 |
| `phase-constellation.js` | I/Q 星座图 | 64 子载波、星座连线、时序残影 |
| `subcarrier-manifold.js` | 子载波流形 | 64×60 时间片、ShaderMaterial、滚动表面 |
| `holographic-panel.js` | 全息面板组件 | 边框着色器、扫描线、标题精灵 |

### 2.2 场景类型详细说明

DemoDataGenerator 实现了 12 种感知场景：

1. **empty_room** - 空房间基线校准（环境噪声、干扰尖峰）
2. **single_breathing** - 单人生理监测（HRV、呼吸性窦性心律不齐）
3. **two_walking** - 双人行走（碰撞避免、手机暂停、交叉时置信度下降）
4. **fall_event** - 跌倒事件（跌倒前踉跄、冲击尖峰、微动、休克心率）
5. **sleep_monitoring** - 睡眠监测（睡眠阶段、REM、体位变化、呼吸暂停累积）
6. **intrusion_detect** - 入侵检测（门压、谨慎移动、抽屉搜索）
7. **gesture_control** - 手势控制（4 种手势、DTW 识别反馈）
8. **crowd_occupancy** - 人群 occupancy（聚类、静止人员、 rushing、进出）
9. **search_rescue** - 搜救（扫描、虚警、三角测量、渐进锁定）
10. **elderly_care** - 老年护理（步态不对称、渐进过渡、休息恢复）
11. **fitness_tracking** - 健身追踪（热身、强度爬坡、休息间隔、心率滞后）
12. **security_patrol** - 安保巡逻（检查点暂停、速度变化、异常累积）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SensingUpdate 数据契约

```javascript
// 核心数据帧结构（demo-data.js 中 _baseFrame 返回）
{
  type: 'sensing_update',
  timestamp: number,
  source: 'demo' | 'ws',
  scenario: string,
  nodes: [{ node_id, rssi_dbm, position, amplitude: Float32Array(64), subcarrier_count }],
  features: { mean_rssi, variance, std, motion_band_power, breathing_band_power, dominant_freq_hz, spectral_power },
  classification: { motion_level, presence, confidence, fall_detected?, ... },
  signal_field: { grid_size: [20,1,20], values: number[400] },
  vital_signs: { breathing_rate_bpm, heart_rate_bpm, breathing_confidence, heart_rate_confidence, ... },
  persons: [{ id, position: [x,y,z], motion_score, pose, facing, ... }],
  estimated_persons: number,
  edge_modules: { ... },
  _observatory: { subcarrier_iq: [{i,q}], per_subcarrier_variance: Float32Array(64) }
}
```

#### 3.1.2 COCO 17 关键点索引

```javascript
// pose-system.js 中使用的人体关键点索引
0: nose          1: left_eye       2: right_eye
3: left_ear      4: right_ear      5: left_shoulder
6: right_shoulder 7: left_elbow    8: right_elbow
9: left_wrist   10: right_wrist   11: left_hip
12: right_hip   13: left_knee     14: right_knee
15: left_ankle  16: right_ankle
```

#### 3.1.3 骨骼连接对

```javascript
// figure-pool.js 中 SKELETON_PAIRS 定义
[[0,1], [0,2], [1,3], [2,4],        // 头部
 [5,6], [5,7], [7,9], [6,8], [8,10], // 上肢
 [5,11], [6,12], [11,12],            // 躯干
 [11,13], [13,15], [12,14], [14,16]] // 下肢
```

### 3.2 关键流程

#### 3.2.1 主渲染循环（main.js）

```javascript
_animate() {
  requestAnimationFrame(() => this._animate());
  const dt = Math.min(this._clock.getDelta(), 0.1);
  const elapsed = this._clock.getElapsedTime();
  
  // 1. 数据源选择（WebSocket 优先，否则 Demo）
  this._currentData = (settings.dataSource === 'ws' && this._liveData) 
    ? this._liveData 
    : this._demoData.update(dt);
  
  // 2. 各子系统更新
  this._nebula.update(dt, elapsed);
  this._figurePool.update(data, elapsed);      // 人体线框
  this._scenarioProps.update(data, scenario);  // 场景道具
  this._updateDotMatrixMist(data, elapsed);    // 点阵雾气
  this._updateParticleTrail(data, dt, elapsed);// 粒子轨迹
  this._updateWifiWaves(elapsed);              // WiFi 波纹
  this._updateSignalField(data);               // 信号场
  this._hud.updateHUD(data, this._demoData);   // HUD 更新
  this._hud.updateSparkline(data);             // RSSI 折线
  
  // 3. 后处理渲染
  this._postProcessing.update(elapsed);
  this._postProcessing.render();
}
```

#### 3.2.2 姿态生成流程（pose-system.js）

```javascript
generateKeypoints(person, elapsed, breathPulse) {
  const pose = person.pose || 'standing';
  // 根据姿态类型分发到具体生成函数
  switch (pose) {
    case 'lying':       return this.poseLying(px, surfaceY, pz, elapsed, bp);
    case 'sitting':     return this.poseSitting(px, pz, elapsed, bp);
    case 'fallen':      return this.poseFallen(px, pz, elapsed);
    case 'falling':     return this.poseFalling(px, pz, elapsed, fallProgress);
    case 'exercising':  return this.poseExercising(px, pz, elapsed, exerciseType, exerciseTime);
    case 'gesturing':   return this.poseGesturing(px, pz, elapsed, gestureType, intensity);
    case 'crouching':   return this.poseCrouching(px, pz, elapsed, bp);
    case 'walking':     return this.poseWalking(px, pz, elapsed, ms, bp);
    case 'standing':    return this.poseStanding(px, pz, elapsed, ms, bp);
  }
  // 应用朝向旋转
  if (Math.abs(facing) > 0.01) this.rotateKps(kps, px, pz, facing);
  return kps;
}
```

#### 3.2.3 平滑插值与次级运动（figure-pool.js）

```javascript
applyKeypoints(fig, kps, breathPulse, pos, elapsed, pose) {
  const lerpFactor = fig._initialized ? 0.18 : 1.0;
  
  for (let i = 0; i < 17; i++) {
    _vecTarget.set(kps[i][0], kps[i][1], kps[i][2]);
    
    if (fig._initialized) {
      // 1. 每关节延迟的平滑插值
      const delay = SECONDARY_DELAY[i];  // 0.08-0.20
      const jointLerp = lerpFactor + delay;
      j.position.lerp(_vecTarget, Math.min(jointLerp, 0.95));
      
      // 2. 基于速度的过冲效果（次级运动）
      const overshoot = OVERSHOOT[i];  // 0.01-0.08
      vel.subVectors(j.position, prev).multiplyScalar(overshoot);
      j.position.add(vel);
    } else {
      j.position.copy(_vecTarget);  // 首帧直接设置
    }
    
    // 3. 呼吸同步的关节脉动
    const pulseFactor = 1.0 + Math.abs(breathPulse) * 8.0;
    j.material.emissiveIntensity = 0.35 * pulseFactor;
  }
}
```

### 3.3 核心算法

#### 3.3.1 时序相关噪声生成（demo-data.js）

```javascript
// 一阶 IIR 低通滤波白噪声，产生平滑、非瞬移的值
function _makeCorrelatedNoise(seed, smoothing = 0.95, amplitude = 1) {
  const rng = _mulberry32(seed);
  let state = 0, lastT = -1;
  return function (t) {
    const steps = Math.max(1, Math.round((t - lastT) * 60));  // ~60Hz 内部
    for (let i = 0; i < Math.min(steps, 120); i++) {
      state = smoothing * state + (1 - smoothing) * (rng() * 2 - 1);
    }
    lastT = t;
    return state * amplitude;
  };
}
```

#### 3.3.2 场景交叉淡入淡出

```javascript
// 场景切换时的余弦交叉淡入淡出
if (this._autoMode && t < CROSSFADE_DURATION) {
  const prevIdx = (this._scenarioIndex - 1 + SCENARIOS.length) % SCENARIOS.length;
  const prevFrame = this._generate(prevIdx, this._cycleDuration - CROSSFADE_DURATION + t);
  const alpha = 0.5 + 0.5 * Math.cos(Math.PI * (1 - t / CROSSFADE_DURATION));
  this._currFrame = this._blend(prevFrame, frame, alpha);
}
```

#### 3.3.3 姿态自适应光环计算

```javascript
_computeAuraShape(fig, pose, breathPulse) {
  // 测量关键点水平展开
  const shoulderWidth = Math.sqrt((rShoulder.x - lShoulder.x) ** 2 + (rShoulder.z - lShoulder.z) ** 2);
  const ankleWidth = Math.sqrt((rAnkle.x - lAnkle.x) ** 2 + (rAnkle.z - lAnkle.z) ** 2);
  const maxWidth = Math.max(shoulderWidth, ankleWidth);
  
  // 垂直范围
  const height = headY - footY;
  
  // 归一化到基础光环尺寸
  const widthRatio = Math.max(0.6, Math.min(2.0, maxWidth / baseWidth));
  const heightRatio = Math.max(0.4, Math.min(1.3, height / baseHeight));
  
  // 呼吸调制
  const breathMod = 1 + breathPulse * 2;
  
  return { scaleX: widthRatio * breathMod, scaleY: heightRatio * breathMod, scaleZ: widthRatio * breathMod };
}
```

### 3.4 Shader 实现

#### 3.4.1 子载波流形顶点/片元着色器（subcarrier-manifold.js）

```glsl
// 顶点着色器 - 根据幅度调整高度
attribute float aHeight;
attribute float aAge;  // 0=最新, 1=最旧
varying float vHeight;
varying float vAge;
void main() {
  vec3 pos = position;
  pos.y += aHeight * 2.0;  // 幅度映射到高度
  vHeight = aHeight;
  vAge = aAge;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
}

// 片元着色器 - 颜色映射：深蓝->青色->琥珀色
void main() {
  vec3 lo = vec3(0.02, 0.06, 0.2);
  vec3 mid = vec3(0.0, 0.83, 1.0);
  vec3 hi = vec3(1.0, 0.53, 0.0);
  
  float h = clamp(vHeight, 0.0, 1.0);
  vec3 col = h < 0.5 ? mix(lo, mid, h * 2.0) : mix(mid, hi, (h - 0.5) * 2.0);
  
  // 旧行淡出
  float alpha = 0.3 + 0.7 * (1.0 - vAge);
  gl_FragColor = vec4(col, alpha);
}
```

#### 3.4.2 星云背景片元着色器（nebula-background.js）

```glsl
// FBM (Fractal Brownian Motion) 噪声
float fbm(vec3 p, float octaves) {
  float v = 0.0, a = 0.5;
  for (float i = 0.0; i < 5.0; i++) {
    if (i >= octaves) break;
    v += a * noise3d(p);
    p *= 2.0;
    a *= 0.5;
  }
  return v;
}

void main() {
  // 暖暗氛围
  float n1 = fbm(dir * 2.5 + uTime * 0.008, uOctaves);
  float n2 = fbm(dir * 4.0 - uTime * 0.005, max(1.0, uOctaves - 1.0));
  
  vec3 deepBlack = vec3(0.03, 0.04, 0.06);
  vec3 warmNavy = vec3(0.04, 0.05, 0.10);
  vec3 greenTint = vec3(0.01, 0.06, 0.04);
  
  vec3 bg = mix(deepBlack, warmNavy, n1 * 0.5);
  bg = mix(bg, greenTint, n2 * 0.15);
  
  // 微弱星光
  float star = step(0.998, h.x) * h.y * 0.15;
  bg += vec3(0.6, 0.7, 0.8) * star;
  
  gl_FragColor = vec4(bg, 1.0);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
main.js (入口)
├── demo-data.js ──────────────┐
├── nebula-background.js       │
├── post-processing.js         │
├── figure-pool.js ◄───────────┼── pose-system.js
├── pose-system.js ◄───────────┘
├── scenario-props.js
├── hud-controller.js
├── convergence-engine.js (未在 main.js 中使用，独立模块)
├── vitals-oracle.js (未在 main.js 中使用，独立模块)
├── presence-cartography.js (未在 main.js 中使用，独立模块)
├── phase-constellation.js (未在 main.js 中使用，独立模块)
├── subcarrier-manifold.js (未在 main.js 中使用，独立模块)
└── holographic-panel.js (未在 main.js 中使用，独立模块)
```

### 4.2 实际使用 vs 独立模块

**main.js 中实际初始化的模块**:
- `DemoDataGenerator` - 合成数据
- `NebulaBackground` - 背景
- `PostProcessing` - 后处理
- `FigurePool` - 人体线框池（依赖 PoseSystem）
- `PoseSystem` - 姿态生成
- `ScenarioProps` - 场景道具
- `HudController` - HUD 控制

**独立模块（未在 main.js 中使用）**:
- `ConvergenceEngine` - 统计聚合引擎
- `VitalsOracle` - 生命体征可视化
- `PresenceCartography` - 存在热力图
- `PhaseConstellation` - I/Q 星座图
- `SubcarrierManifold` - 子载波流形
- `HolographicPanel` - 全息面板

这些独立模块设计用于更复杂的可视化面板系统，但当前 main.js 使用的是简化版 HUD。

### 4.3 关键配置常量

```javascript
// hud-controller.js
const DEFAULTS = {
  bloom: 0.08, bloomRadius: 0.2, bloomThresh: 0.6,
  exposure: 1.3, vignette: 0.25, grain: 0.01, chromatic: 0.0005,
  boneThick: 0.018, jointSize: 0.035, glow: 0.3, trail: 0.35,
  wireColor: '#00d878', jointColor: '#ff4060', aura: 0.02,
  field: 0.45, waves: 0.4, ambient: 0.7, reflect: 0.2,
  fov: 50, orbitSpeed: 0.15, grid: true, room: true,
  scenario: 'auto', cycle: 30, dataSource: 'demo', wsUrl: '',
};

const SETTINGS_VERSION = '6';
const PRESETS = { foundation, cinematic, minimal, neon, tactical, medical };

// demo-data.js
const SCENARIOS = [
  'empty_room', 'single_breathing', 'two_walking', 'fall_event',
  'sleep_monitoring', 'intrusion_detect', 'gesture_control', 'crowd_occupancy',
  'search_rescue', 'elderly_care', 'fitness_tracking', 'security_patrol'
];
const CROSSFADE_DURATION = 2; // 秒

// figure-pool.js
const MAX_FIGURES = 4;
const SKELETON_PAIRS = [...];  // 16 对骨骼连接
const BODY_SEGMENT_DEFS = [...]; // 13 段身体体积

// presence-cartography.js
const GRID_X = 20, GRID_Y = 4, GRID_Z = 20;
const VOXEL_SIZE = 0.22;
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 来源 | 用途 |
|-----|------|------|
| Three.js r160 | CDN (unpkg) | 3D 渲染核心 |
| EffectComposer | three/addons/postprocessing | 后处理管线 |
| UnrealBloomPass | three/addons/postprocessing | Bloom 效果 |
| OrbitControls | three/addons/controls | 相机轨道控制 |
| Inter / JetBrains Mono 字体 | Google Fonts | UI 字体 |

### 5.2 运行时数据交互

#### 5.2.1 WebSocket 实时数据（main.js）

```javascript
// 自动检测感知服务器
_autoDetectLive() {
  const candidates = [
    window.location.origin,      // 同源
    `http://${host}:8765`,       // 默认 WS 端口
    `http://${host}:3000`,       // 默认 HTTP 端口
  ];
  // 探测 /health 端点，成功后建立 WebSocket 连接
}

_connectWS(url) {
  this._ws = new WebSocket(url);
  this._ws.onmessage = (evt) => { 
    try { this._liveData = JSON.parse(evt.data); } catch {} 
  };
}
```

#### 5.2.2 localStorage 设置持久化

```javascript
// hud-controller.js
saveSettings() {
  localStorage.setItem('ruview-observatory-settings', JSON.stringify(this._obs.settings));
  localStorage.setItem('ruview-settings-version', SETTINGS_VERSION);
}
```

### 5.3 HTML/CSS 集成

- **入口文件**: `ui/observatory.html`
- **样式文件**: `ui/observatory/css/observatory.css`
- **模块加载**: 使用 ES Module + Import Map 加载 Three.js

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体描述 | 影响等级 |
|---------|---------|---------|
| **内存泄漏** | 部分 dispose() 方法未在 main.js 中调用（如独立模块） | 低 |
| **WebSocket 重连** | 当前实现无自动重连机制，断开后需手动切换数据源 | 中 |
| **性能瓶颈** | figure-pool.js 每帧遍历 17 个关节 × 4 人 = 68 次 lerp 计算 | 低 |
| **浏览器兼容** | 使用 ES Module、Import Map、WebGL 2.0 特性 | 低 |
| **数据契约变更** | SensingUpdate 结构变更需同步修改 demo-data.js 和所有消费者 | 中 |

### 6.2 边界条件

1. **最大人数**: FigurePool 硬编码为 4 人，超出时仅显示前 4 人
2. **场景切换**: 自动模式下 30 秒（可配置）切换，交叉淡入淡出 2 秒
3. **WebSocket 超时**: 健康检查使用 1500ms 超时
4. **质量自适应**: FPS < 25 降级，> 55 升级，3 级质量（0/1/2）
5. **RSSI 范围**: 可视化归一化假设 -80 到 -20 dBm 范围

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一模块系统**: 当前独立模块（ConvergenceEngine 等）与 main.js 中内建功能重复，建议：
   - 方案 A: 移除独立模块，简化代码库
   - 方案 B: 重构 main.js 使用独立模块，实现真正的面板系统

2. **状态管理**: 当前设置分散在 Observatory 实例和 HudController 中，建议引入集中式状态管理（如 Zustand 或简单 Store 模式）

3. **类型安全**: 添加 JSDoc 类型注解或迁移到 TypeScript，特别是 SensingUpdate 数据契约

#### 6.3.2 性能优化

1. **实例化渲染**: FigurePool 中每人的骨骼使用独立 Mesh，可优化为 InstancedMesh
2. **LOD 系统**: 远距离时简化人体线框（减少关节数或使用 Billboard）
3. **Worker 卸载**: demo-data.js 的噪声计算可移至 Web Worker

#### 6.3.3 功能增强

1. **录制/回放**: 添加数据录制功能，支持场景回放用于调试
2. **多房间支持**: 当前单房间硬编码，可扩展为房间切换
3. **手势识别可视化**: gesture_control 场景可添加手势轨迹渲染
4. **热力图叠加**: 集成 PresenceCartography 模块显示空间热力图

#### 6.3.4 可维护性

1. **单元测试**: 为核心算法（姿态生成、噪声函数、数据混合）添加测试
2. **文档生成**: 使用 JSDoc 生成 API 文档
3. **配置校验**: 添加设置 Schema 校验，防止非法值导致渲染错误

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|-----|------|------|
| 可读性 | ★★★★☆ | 清晰的命名、模块化结构、详细注释 |
| 可维护性 | ★★★☆☆ | 独立模块未使用、部分代码重复 |
| 性能 | ★★★★☆ | 合理的优化（对象池、BufferAttribute 复用） |
| 扩展性 | ★★★★☆ | 场景系统、姿态系统易于扩展新类型 |
| 健壮性 | ★★★☆☆ | 缺少错误边界、输入校验 |

---

## 7. 附录：关键代码引用

### 7.1 文件路径汇总

```
ui/observatory.html                          # HTML 入口
ui/observatory/css/observatory.css           # 样式表
ui/observatory/js/
├── main.js                                  # 主入口（715 行）
├── hud-controller.js                        # HUD 控制（567 行）
├── demo-data.js                             # 合成数据（1794 行）
├── pose-system.js                           # 姿态生成（567 行）
├── figure-pool.js                           # 人体线框池（513 行）
├── scenario-props.js                        # 场景道具（739 行）
├── nebula-background.js                     # 星云背景（115 行）
├── post-processing.js                       # 后处理（125 行）
├── convergence-engine.js                    # 统计引擎（221 行，未使用）
├── vitals-oracle.js                         # 生命体征可视化（187 行，未使用）
├── presence-cartography.js                  # 存在热力图（178 行，未使用）
├── phase-constellation.js                   # I/Q 星座图（170 行，未使用）
├── subcarrier-manifold.js                   # 子载波流形（163 行，未使用）
└── holographic-panel.js                     # 全息面板（121 行，未使用）
```

### 7.2 核心算法复杂度

| 算法 | 时间复杂度 | 空间复杂度 |
|-----|-----------|-----------|
| 姿态生成 (17 关键点) | O(1) | O(1) |
| 人体线框更新 (4 人) | O(1) - 固定 68 关节 | O(1) |
| 信号场更新 (20×20) | O(400) | O(400) |
| Demo 噪声生成 | O(1) 每帧 | O(1) 状态 |
| 场景交叉淡入淡出 | O(n) n=特征数 | O(2×数据帧) |

---

*文档结束*
