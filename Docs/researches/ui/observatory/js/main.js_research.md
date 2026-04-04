# main.js 研究文档

## 1. 场景与职责

`main.js` 是 RuView Observatory 3D 可视化系统的核心入口文件，负责整个应用的初始化、场景构建、渲染循环和系统协调。作为系统的"大脑"，它整合了所有子模块，实现了从 WiFi CSI 数据到 3D 人体姿态可视化的完整 pipeline。

**核心职责：**
- Three.js 场景初始化（渲染器、相机、灯光、控制器）
- 场景对象构建（房间、路由器、网格、地面）
- 可视化效果系统（星云背景、点阵迷雾、粒子轨迹、WiFi 信号波）
- 数据管理（演示数据生成、WebSocket 实时数据连接）
- 动画循环与渲染
- 用户交互处理（键盘控制、设置持久化）
- 性能自适应（质量级别动态调整）

## 2. 功能点目的

### 2.1 场景架构
构建完整的 3D 可视化环境：
- **房间环境**：带反射地面的 3D 空间，网格辅助线
- **路由器模型**：WiFi 信号源的可视化表示
- **灯光系统**：环境光、半球光、方向光、轮廓光、点光源的多层照明
- **背景效果**：程序化生成的星云背景

### 2.2 数据可视化
将抽象的 CSI 数据转换为直观的 3D 效果：
- **人体姿态**：基于 COCO 17 关键点格式的骨骼动画
- **点阵迷雾**：围绕人体的动态粒子云
- **粒子轨迹**：运动轨迹的拖尾效果
- **WiFi 信号波**：从路由器发出的扩散波纹
- **信号场**：地面上的信号强度热力图

### 2.3 数据管理
支持多种数据源：
- **演示模式**：内置 12 种场景的合成数据生成
- **实时模式**：WebSocket 连接后端感知服务
- **自动探测**：启动时自动检测可用数据源

### 2.4 用户交互
提供丰富的交互方式：
- **相机控制**：OrbitControls 支持旋转、缩放、平移
- **自动巡航**：自动环绕场景旋转
- **快捷键**：A(自动巡航)、D(切换场景)、F(FPS 显示)、S(设置)、Space(暂停)
- **设置持久化**：localStorage 保存用户偏好

## 3. 具体技术实现

### 3.1 场景初始化流程

```javascript
constructor() {
  // 1. 设置和配置加载
  this.settings = { ...DEFAULTS };
  this._loadSettings();
  
  // 2. 渲染器初始化
  this._renderer = new THREE.WebGLRenderer({...});
  this._renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  
  // 3. 场景和相机
  this._scene = new THREE.Scene();
  this._camera = new THREE.PerspectiveCamera(...);
  
  // 4. 控制器
  this._controls = new OrbitControls(this._camera, this._canvas);
  
  // 5. 构建场景对象
  this._setupLighting();
  this._nebula = new NebulaBackground(this._scene);
  this._buildRoom();
  this._buildRouter();
  
  // 6. 初始化可视化系统
  this._poseSystem = new PoseSystem();
  this._figurePool = new FigurePool(this._scene, this.settings, this._poseSystem);
  this._scenarioProps = new ScenarioProps(this._scene);
  this._buildDotMatrixMist();
  this._buildParticleTrail();
  this._buildWifiWaves();
  this._buildSignalField();
  
  // 7. 后期处理和 HUD
  this._postProcessing = new PostProcessing(...);
  this._hud = new HudController(this);
  
  // 8. 数据连接
  this._autoDetectLive();
  
  // 9. 启动动画循环
  this._animate();
}
```

### 3.2 点阵迷雾实现

**技术原理：**
使用 800 个粒子点组成人体轮廓的"迷雾"效果：

```javascript
_buildDotMatrixMist() {
  const COUNT = 800;
  const positions = new Float32Array(COUNT * 3);
  const alphas = new Float32Array(COUNT);
  
  // 初始化：圆柱形分布
  for (let i = 0; i < COUNT; i++) {
    const angle = Math.random() * Math.PI * 2;
    const r = Math.random() * 0.5;
    positions[i * 3] = Math.cos(angle) * r;
    positions[i * 3 + 1] = Math.random() * 1.8;
    positions[i * 3 + 2] = Math.sin(angle) * r;
    alphas[i] = 0;
  }
  
  // ShaderMaterial 实现
  const mat = new THREE.ShaderMaterial({
    vertexShader: `
      attribute float alpha;
      varying float vAlpha;
      void main() {
        vAlpha = alpha;
        vec4 mv = modelViewMatrix * vec4(position, 1.0);
        gl_PointSize = 3.0 * (200.0 / -mv.z);  // 透视缩放
        gl_Position = projectionMatrix * mv;
      }
    `,
    fragmentShader: `
      uniform vec3 uColor;
      varying float vAlpha;
      void main() {
        float d = length(gl_PointCoord - 0.5);
        if (d > 0.5) discard;  // 圆形裁剪
        float edge = smoothstep(0.5, 0.2, d);
        gl_FragColor = vec4(uColor, edge * vAlpha);
      }
    `,
    uniforms: { uColor: { value: new THREE.Color(this.settings.wireColor) } },
    transparent: true,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
  });
}
```

**更新逻辑：**
```javascript
_updateDotMatrixMist(data, elapsed) {
  const persons = data?.persons || [];
  const isPresent = data?.classification?.presence || false;
  
  if (!isPresent || persons.length === 0) {
    // 淡出效果
    for (let i = 0; i < this._mistCount; i++) {
      alpha.array[i] = Math.max(0, alpha.array[i] - 0.02);
    }
    return;
  }
  
  // 跟随主要人物，根据姿态调整形状
  const pp = persons[0].position || [0, 0, 0];
  const isLying = pose === 'lying' || pose === 'fallen';
  const bodyH = isLying ? 0.4 : 1.7;
  
  for (let i = 0; i < this._mistCount; i++) {
    // 计算目标位置（基于圆柱坐标）
    const angle = (i / this._mistCount) * Math.PI * 2 + elapsed * 0.1;
    const layerT = (i % 20) / 20;
    const layerY = bodyBaseY + layerT * bodyH;
    
    // 平滑插值到目标位置
    pos.array[i * 3] += (tx - pos.array[i * 3]) * 0.05;
    // ...
  }
}
```

### 3.3 粒子轨迹系统

**实现特点：**
- 200 个粒子循环使用（环形缓冲区）
- 年龄属性控制淡入淡出
- 从活跃人物位置发射

```javascript
_buildParticleTrail() {
  const COUNT = 200;
  const ages = new Float32Array(COUNT);
  for (let i = 0; i < COUNT; i++) ages[i] = 1;  // 初始全部"死亡"
  
  // 发射逻辑
  if (this._trailTimer >= emitRate) {
    this._trailTimer = 0;
    for (const p of persons) {
      const idx = this._trailHead;
      pos.array[idx * 3] = (pp[0] || 0) + (Math.random() - 0.5) * 0.15;
      pos.array[idx * 3 + 1] = Math.random() * 1.5 + 0.1;
      pos.array[idx * 3 + 2] = (pp[2] || 0) + (Math.random() - 0.5) * 0.15;
      ages.array[idx] = 0;  // 重置年龄
      this._trailHead = (this._trailHead + 1) % this._trailCount;
    }
  }
}
```

### 3.4 WiFi 信号波

**视觉效果：**
5 个同心球壳从路由器位置扩散：

```javascript
_buildWifiWaves() {
  this._wifiWaves = [];
  for (let i = 0; i < 5; i++) {
    const radius = 0.8 + i * 1.0;
    const geo = new THREE.SphereGeometry(radius, 24, 16, 0, Math.PI * 2, 0, Math.PI * 0.6);
    const mat = new THREE.MeshBasicMaterial({
      color: C.blueSignal,
      transparent: true, opacity: 0,
      wireframe: true,
      blending: THREE.AdditiveBlending,
      depthWrite: false,
    });
    // ...
    this._wifiWaves.push({ mesh: shell, mat, phase: i * 0.7 });
  }
}

_updateWifiWaves(elapsed) {
  for (const w of this._wifiWaves) {
    const t = (elapsed * 0.8 + w.phase) % 4.5;
    const life = t / 4.5;
    w.mat.opacity = Math.max(0, this.settings.waves * 0.25 * (1 - life));
    const scale = 1 + life * 0.6;
    w.mesh.scale.set(scale, scale, scale);
    w.mesh.rotation.y = elapsed * 0.05;
  }
}
```

### 3.5 WebSocket 自动探测

**探测策略：**
1. 首先尝试同源地址
2. 探测 `:8765`（默认 WS 端口）
3. 探测 `:3000`（默认 HTTP 端口）

```javascript
_autoDetectLive() {
  const host = window.location.hostname || 'localhost';
  const candidates = [
    window.location.origin,
    `http://${host}:8765`,
    `http://${host}:3000`,
  ];
  
  const tryNext = (i) => {
    if (i >= unique.length) {
      console.log('[Observatory] No sensing server detected, using demo mode');
      return;
    }
    fetch(`${base}/health`, { signal: AbortSignal.timeout(1500) })
      .then(r => r.ok ? r.json() : Promise.reject())
      .then(data => {
        if (data && data.status === 'ok') {
          const wsProto = base.startsWith('https') ? 'wss:' : 'ws:';
          const wsUrl = `${wsProto}//${urlObj.host}/ws/sensing`;
          this._connectWS(wsUrl);
        } else {
          tryNext(i + 1);
        }
      })
      .catch(() => tryNext(i + 1));
  };
  tryNext(0);
}
```

### 3.6 性能自适应

**质量级别：**
- Level 0 (低)：FPS < 25
- Level 1 (中)：FPS 25-55
- Level 2 (高)：FPS > 55

```javascript
_adaptQuality() {
  let nl = this._qualityLevel;
  if (this._fpsValue < 25 && nl > 0) nl--;
  else if (this._fpsValue > 55 && nl < 2) nl++;
  if (nl !== this._qualityLevel) {
    this._qualityLevel = nl;
    this._nebula.setQuality(nl);
    this._postProcessing.setQuality(nl);
  }
}
```

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
ui/observatory/js/main.js
```

### 4.2 导入依赖
```javascript
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

import { DemoDataGenerator } from './demo-data.js';
import { NebulaBackground } from './nebula-background.js';
import { PostProcessing } from './post-processing.js';
import { FigurePool, SKELETON_PAIRS } from './figure-pool.js';
import { PoseSystem } from './pose-system.js';
import { ScenarioProps } from './scenario-props.js';
import { HudController, DEFAULTS, SETTINGS_VERSION, PRESETS, SCENARIO_NAMES } from './hud-controller.js';
```

### 4.3 模块交互图

```
main.js (Observatory)
├── DemoDataGenerator ← demo-data.js
├── NebulaBackground ← nebula-background.js
├── PostProcessing ← post-processing.js
├── FigurePool ← figure-pool.js
│   └── PoseSystem ← pose-system.js
├── ScenarioProps ← scenario-props.js
└── HudController ← hud-controller.js
```

### 4.4 颜色常量
```javascript
const C = {
  greenGlow:  0x00d878,
  greenBright:0x3eff8a,
  greenDim:   0x0a6b3a,
  amber:      0xffb020,
  blueSignal: 0x2090ff,
  redAlert:   0xff3040,
  redHeart:   0xff4060,
  bgDeep:     0x080c14,
};
```

## 5. 依赖与外部交互

### 5.1 Three.js 依赖
- `THREE.WebGLRenderer` - WebGL 渲染器
- `THREE.Scene` - 场景容器
- `THREE.PerspectiveCamera` - 透视相机
- `THREE.OrbitControls` - 轨道控制器
- `THREE.AmbientLight` / `THREE.HemisphereLight` / `THREE.DirectionalLight` / `THREE.PointLight` - 灯光系统
- `THREE.GridHelper` / `THREE.LineSegments` / `THREE.BoxGeometry` / `THREE.PlaneGeometry` - 几何体
- `THREE.MeshStandardMaterial` / `THREE.MeshBasicMaterial` / `THREE.ShaderMaterial` - 材质
- `THREE.Points` / `THREE.BufferGeometry` / `THREE.BufferAttribute` - 粒子系统

### 5.2 DOM 依赖
- `observatory-canvas` - 渲染画布
- `fps-counter` - FPS 显示元素

### 5.3 localStorage 键
- `ruview-observatory-settings` - 用户设置
- `ruview-settings-version` - 设置版本

### 5.4 WebSocket 接口
**连接地址：** `ws://host:port/ws/sensing`

**消息格式：**
```javascript
{
  type: 'sensing_update',
  timestamp: number,
  source: 'live' | 'demo',
  scenario: string,
  nodes: [...],
  features: {...},
  classification: {...},
  signal_field: {...},
  vital_signs: {...},
  persons: [...],
  estimated_persons: number,
  edge_modules: {...}
}
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

1. **内存泄漏**
   - 问题：WebSocket 连接未正确关闭时可能累积
   - 建议：添加页面卸载时的清理逻辑
   ```javascript
   window.addEventListener('beforeunload', () => this._disconnectWS());
   ```

2. **性能瓶颈**
   - 问题：大量粒子更新（800 迷雾 + 200 轨迹）每帧进行
   - 建议：使用 GPU 粒子系统或 WebGL 实例化

3. **WebGL 上下文丢失**
   - 问题：长时间运行后可能丢失 WebGL 上下文
   - 建议：添加 `webglcontextlost` 事件处理

4. **移动设备兼容性**
   - 问题：复杂 Shader 在移动设备上性能差
   - 建议：检测设备类型，自动降低质量级别

### 6.2 边界条件

1. **数据边界**
   - 人员数量：FigurePool 最大支持 4 人
   - RSSI 范围：-100 到 0 dBm
   - 场景切换：2 秒淡入淡出过渡

2. **渲染边界**
   - 相机距离：min 2, max 25
   - 极角限制：max 0.88 * PI（防止穿透地面）
   - 像素比：最大限制为 2（Retina 屏幕优化）

3. **网络边界**
   - WebSocket 超时：1.5 秒健康检查
   - 重连策略：当前无自动重连

### 6.3 改进建议

1. **架构优化**
   ```javascript
   // 建议：使用 ECS (Entity-Component-System) 架构
   class Observatory {
     constructor() {
       this._world = new World();
       this._world.registerSystem(new RenderSystem());
       this._world.registerSystem(new AnimationSystem());
       this._world.registerSystem(new DataSystem());
     }
   }
   ```

2. **性能优化**
   - 使用 `OffscreenCanvas` 进行 Worker 线程渲染
   - 实现视锥剔除（Frustum Culling）
   - 使用 LOD（Level of Detail）系统

3. **功能增强**
   - 添加录制/回放功能
   - 支持多房间场景切换
   - 添加 AR/VR 模式支持
   - 实现多人协作查看

4. **可观测性**
   ```javascript
   // 建议添加性能监控
   class PerformanceMonitor {
     track() {
       return {
         fps: this._fpsValue,
         drawCalls: this._renderer.info.render.calls,
         triangles: this._renderer.info.render.triangles,
         memory: this._renderer.info.memory,
       };
     }
   }
   ```

5. **代码质量**
   - 迁移到 TypeScript
   - 添加 E2E 测试（使用 Playwright）
   - 实现热模块替换（HMR）

### 6.4 部署建议

**生产环境配置：**
```javascript
// 建议的环境变量支持
const config = {
  WS_URL: process.env.WS_URL || 'auto',
  QUALITY: process.env.QUALITY || 'auto',
  TELEMETRY: process.env.TELEMETRY === 'true',
};
```

**性能预算：**
- 首屏加载 < 3 秒
- 运行时内存 < 200MB
- 60 FPS 在主流设备上
