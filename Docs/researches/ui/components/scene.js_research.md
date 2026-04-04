# scene.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
scene.js 是 WiFi-DensePose 3D 可视化系统的**核心场景管理模块**，负责初始化和管理 Three.js 的 Scene、Camera、Renderer 和 OrbitControls，提供统一的 3D 渲染基础设施。

### 1.2 核心职责
- **场景初始化**: 创建 Three.js Scene、PerspectiveCamera、WebGLRenderer
- **光照设置**: 配置环境光、半球光、方向光、点光源
- **相机控制**: 集成 OrbitControls 实现交互式相机控制
- **渲染循环**: 管理 requestAnimationFrame 渲染循环
- **生命周期管理**: 处理窗口大小变化、资源清理
- **回调系统**: 提供 `onUpdate` 机制供外部组件注册动画更新

### 1.3 在系统架构中的位置
```
┌─────────────────────────────────────────────────────────────┐
│                WiFi DensePose 3D Visualization              │
├─────────────────────────────────────────────────────────────┤
│  viz.html                                                   │
│       └── Scene (本模块)                                    │
│               ├── Three.js Core                             │
│               │       ├── Scene                             │
│               │       ├── PerspectiveCamera                 │
│               │       └── WebGLRenderer                     │
│               ├── Lights (光照系统)                         │
│               ├── OrbitControls (相机控制)                  │
│               └── updateCallbacks (外部更新回调)            │
│                       ├── Environment.update()              │
│                       ├── BodyModelManager.update()         │
│                       └── SignalVisualization.update()      │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 调用方
- **viz.html**: 主可视化页面，创建 Scene 实例作为 3D 渲染基础
- **Environment.js**: 通过 `getScene()` 获取 Scene 对象添加环境元素
- **BodyModelManager**: 通过 `getScene()` 获取 Scene 对象添加人体模型

---

## 2. 功能点目的

### 2.1 渲染系统组件
| 组件 | 类型 | 用途 |
|------|------|------|
| Scene | THREE.Scene | 3D 场景图根节点 |
| Camera | THREE.PerspectiveCamera | 透视相机 |
| Renderer | THREE.WebGLRenderer | WebGL 渲染器 |
| Controls | THREE.OrbitControls | 轨道相机控制 |
| Clock | THREE.Clock | 动画时间计算 |

### 2.2 光照系统配置
| 光源 | 类型 | 颜色 | 强度 | 位置 | 用途 |
|------|------|------|------|------|------|
| Ambient | AmbientLight | 0x223355 | 0.4 | 全局 | 基础环境照明 |
| Hemisphere | HemisphereLight | 天空: 0x4488cc<br>地面: 0x112233 | 0.5 | (0, 20, 0) | 天空/地面渐变 |
| Key | DirectionalLight | 0xffeedd | 0.8 | (5, 10, 5) | 主光源（带阴影） |
| Fill | DirectionalLight | 0x88aaff | 0.3 | (-5, 6, -3) | 补光 |
| Uplight | PointLight | 0x0066ff | 0.4 | (0, 0.1, 0) | 底部氛围光 |

### 2.3 相机参数
| 参数 | 值 | 说明 |
|------|----|----|
| FOV | 55° | 视野角度 |
| Near | 0.1 | 近裁剪面 |
| Far | 500 | 远裁剪面 |
| 初始位置 | (8, 7, 10) | 3/4 视角 |
| 目标点 | (0, 1.2, 0) | 看向房间中心 |
| 最小距离 | 3 | 最近缩放距离 |
| 最大距离 | 30 | 最远缩放距离 |
| 最大极角 | 85% π | 防止相机到地板下方 |

### 2.4 渲染器特性
| 特性 | 配置 | 用途 |
|------|------|------|
| Antialias | true | 抗锯齿 |
| Alpha | false | 不透明背景 |
| Power Preference | high-performance | 优先使用独显 |
| Pixel Ratio | min(devicePixelRatio, 2) | 限制高 DPR 设备性能消耗 |
| Shadow Map | PCFSoftShadowMap | 软阴影 |
| Tone Mapping | ACESFilmic | 电影级色调映射 |
| Exposure | 1.0 | 曝光值 |

---

## 3. 具体技术实现

### 3.1 类结构
```javascript
export class Scene {
  constructor(container)      // 初始化所有 Three.js 组件
  _init()                     // 内部初始化方法
  _setupLights()              // 配置光照系统
  
  // 回调管理
  onUpdate(callback)          // 注册帧更新回调
  
  // 渲染控制
  start()                     // 启动渲染循环
  stop()                      // 停止渲染循环
  _animate()                  // 动画循环
  
  // 场景操作
  add(object)                 // 添加对象到场景
  remove(object)              // 从场景移除对象
  
  // 访问器
  getScene()                  // 获取 THREE.Scene
  getCamera()                 // 获取 THREE.Camera
  getRenderer()               // 获取 THREE.WebGLRenderer
  
  // 相机控制
  resetCamera()               // 重置相机到默认位置
  _onResize()                 // 处理窗口大小变化
  
  dispose()                   // 清理所有资源
}
```

### 3.2 初始化流程
```javascript
_init() {
  // 1. 获取容器尺寸
  const width = this.container.clientWidth || 960;
  const height = this.container.clientHeight || 640;
  
  // 2. 创建场景
  this.scene = new THREE.Scene();
  this.scene.background = new THREE.Color(0x0a0a1a);  // 深蓝黑色背景
  this.scene.fog = new THREE.FogExp2(0x0a0a1a, 0.008); // 雾效增强深度感
  
  // 3. 创建透视相机
  this.camera = new THREE.PerspectiveCamera(55, width / height, 0.1, 500);
  this.camera.position.set(8, 7, 10);
  this.camera.lookAt(0, 1.5, 0);
  
  // 4. 创建 WebGL 渲染器
  this.renderer = new THREE.WebGLRenderer({
    antialias: true,
    alpha: false,
    powerPreference: 'high-performance'
  });
  this.renderer.setSize(width, height);
  this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  this.renderer.shadowMap.enabled = true;
  this.renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  this.renderer.toneMapping = THREE.ACESFilmicToneMapping;
  this.renderer.toneMappingExposure = 1.0;
  this.container.appendChild(this.renderer.domElement);
  
  // 5. 创建 OrbitControls
  this.controls = new THREE.OrbitControls(this.camera, this.renderer.domElement);
  this.controls.enableDamping = true;        // 启用阻尼平滑
  this.controls.dampingFactor = 0.08;        // 阻尼系数
  this.controls.minDistance = 3;             // 最小缩放距离
  this.controls.maxDistance = 30;            // 最大缩放距离
  this.controls.maxPolarAngle = Math.PI * 0.85; // 最大极角
  this.controls.target.set(0, 1.2, 0);       // 控制目标点
  this.controls.update();
  
  // 6. 设置光照
  this._setupLights();
  
  // 7. 创建时钟
  this.clock = new THREE.Clock();
  
  // 8. 监听尺寸变化
  this._resizeObserver = new ResizeObserver(() => this._onResize());
  this._resizeObserver.observe(this.container);
  window.addEventListener('resize', () => this._onResize());
}
```

### 3.3 光照系统详解
```javascript
_setupLights() {
  // 1. 环境光 - 提供基础照明
  const ambient = new THREE.AmbientLight(0x223355, 0.4);
  this.scene.add(ambient);
  
  // 2. 半球光 - 模拟天空/地面反射
  const hemi = new THREE.HemisphereLight(0x4488cc, 0x112233, 0.5);
  hemi.position.set(0, 20, 0);
  this.scene.add(hemi);
  
  // 3. 主光源 - 产生阴影的关键光
  const keyLight = new THREE.DirectionalLight(0xffeedd, 0.8);
  keyLight.position.set(5, 10, 5);
  keyLight.castShadow = true;
  // 阴影相机配置
  keyLight.shadow.mapSize.width = 1024;
  keyLight.shadow.mapSize.height = 1024;
  keyLight.shadow.camera.near = 0.5;
  keyLight.shadow.camera.far = 30;
  keyLight.shadow.camera.left = -10;
  keyLight.shadow.camera.right = 10;
  keyLight.shadow.camera.top = 10;
  keyLight.shadow.camera.bottom = -10;
  this.scene.add(keyLight);
  
  // 4. 补光 - 填充阴影区域
  const fillLight = new THREE.DirectionalLight(0x88aaff, 0.3);
  fillLight.position.set(-5, 6, -3);
  this.scene.add(fillLight);
  
  // 5. 底部点光源 - 氛围光
  const uplight = new THREE.PointLight(0x0066ff, 0.4, 8);
  uplight.position.set(0, 0.1, 0);
  this.scene.add(uplight);
}
```

### 3.4 渲染循环
```javascript
start() {
  if (this.isRunning) return;
  this.isRunning = true;
  this.clock.start();
  this._animate();
}

stop() {
  this.isRunning = false;
  if (this.animationId !== null) {
    cancelAnimationFrame(this.animationId);
    this.animationId = null;
  }
}

_animate() {
  if (!this.isRunning) return;
  this.animationId = requestAnimationFrame(() => this._animate());
  
  // 获取时间增量
  const delta = this.clock.getDelta();
  const elapsed = this.clock.getElapsedTime();
  
  // 执行所有注册的更新回调
  for (const cb of this.updateCallbacks) {
    cb(delta, elapsed);
  }
  
  // 更新控制器
  this.controls.update();
  
  // 渲染场景
  this.renderer.render(this.scene, this.camera);
}
```

### 3.5 回调注册系统
```javascript
onUpdate(callback) {
  this.updateCallbacks.push(callback);
  
  // 返回取消订阅函数
  return () => {
    const idx = this.updateCallbacks.indexOf(callback);
    if (idx !== -1) this.updateCallbacks.splice(idx, 1);
  };
}

// 使用示例（viz.html 中）
state.scene.onUpdate((delta, elapsed) => {
  mainUpdate(delta, elapsed);
});
```

### 3.6 尺寸自适应
```javascript
_onResize() {
  const width = this.container.clientWidth;
  const height = this.container.clientHeight;
  if (width === 0 || height === 0) return;
  
  // 更新相机宽高比
  this.camera.aspect = width / height;
  this.camera.updateProjectionMatrix();
  
  // 更新渲染器尺寸
  this.renderer.setSize(width, height);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图
```
scene.js
├── THREE (全局对象，来自 CDN)
│   ├── Scene
│   ├── PerspectiveCamera
│   ├── WebGLRenderer
│   ├── Clock
│   ├── Color
│   ├── FogExp2
│   ├── AmbientLight
│   ├── HemisphereLight
│   ├── DirectionalLight
│   ├── PointLight
│   └── OrbitControls (examples/jsm/controls/OrbitControls)
└── viz.html (调用方)
    ├── Environment (environment.js)
    ├── BodyModelManager (body-model.js)
    └── SignalVisualization (signal-viz.js)
```

### 4.2 关键代码位置

| 功能 | 行号 | 代码片段 |
|------|------|----------|
| 构造函数 | 5-24 | `constructor(container)` |
| 初始化 | 26-74 | `_init()` |
| 光照设置 | 76-109 | `_setupLights()` |
| 回调注册 | 111-118 | `onUpdate(callback)` |
| 启动渲染 | 120-125 | `start()` |
| 停止渲染 | 127-133 | `stop()` |
| 动画循环 | 135-149 | `_animate()` |
| 尺寸处理 | 151-159 | `_onResize()` |
| 场景操作 | 161-169 | `add()`, `remove()` |
| 访问器 | 171-175 | `getScene()`, `getCamera()`, `getRenderer()` |
| 相机重置 | 177-181 | `resetCamera()` |
| 资源清理 | 183-195 | `dispose()` |

### 4.3 调用链
```
viz.html
    │
    ├── import { Scene } from './components/scene.js'
    │
    └── init()
            │
            ├── state.scene = new Scene(container)
            │
            ├── state.environment = new Environment(state.scene.getScene())
            │
            ├── state.bodyModelManager = new BodyModelManager(state.scene.getScene())
            │
            ├── state.scene.onUpdate((delta, elapsed) => {
            │       mainUpdate(delta, elapsed);
            │   })
            │
            └── state.scene.start()

mainUpdate(delta, elapsed)
    │
    ├── state.bodyModelManager.update(vizData.persons, delta)
    ├── state.environment.update(delta, elapsed)
    ├── state.signalViz.update(delta, elapsed)
    └── state.hud.tickFPS()
```

### 4.4 回调执行顺序
```
每一帧渲染时：

_animate()
    │
    ├── const delta = this.clock.getDelta();
    ├── const elapsed = this.clock.getElapsedTime();
    │
    ├── for (const cb of this.updateCallbacks) {
    │       cb(delta, elapsed);
    │   }
    │   │
    │   ├── Environment.update(delta, elapsed)
    │   │       └── AP/RX 脉冲动画
    │   │
    │   ├── BodyModelManager.update(persons, delta)
    │   │       └── 人体模型平滑插值
    │   │
    │   └── SignalVisualization.update(delta, elapsed)
    │           └── 信号可视化动画
    │
    ├── this.controls.update();
    │
    └── this.renderer.render(this.scene, this.camera);
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 来源 | 用途 |
|------|------|------|
| Three.js Core | CDN | Scene, Camera, Renderer |
| OrbitControls | CDN (examples) | 相机交互控制 |
| ResizeObserver | 浏览器原生 | 监听容器尺寸变化 |

### 5.2 CDN 引入方式（viz.html）
```html
<!-- Three.js 核心 -->
<script src="https://unpkg.com/three@0.160.0/build/three.min.js"></script>

<!-- OrbitControls -->
<script src="https://unpkg.com/three@0.160.0/examples/js/controls/OrbitControls.js"></script>
```

### 5.3 数据流
```
┌─────────────────────────────────────────────────────────────┐
│                    Scene (scene.js)                         │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Three.js Core Objects                  │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────────────────┐  │   │
│  │  │  Scene  │  │ Camera  │  │      Renderer       │  │   │
│  │  └────┬────┘  └────┬────┘  └──────────┬──────────┘  │   │
│  └───────┼────────────┼──────────────────┼─────────────┘   │
│          │            │                  │                  │
│          ▼            ▼                  ▼                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              External Components                    │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │ Environment │  │ BodyModel   │  │ SignalViz   │  │   │
│  │  │             │  │ Manager     │  │             │  │   │
│  │  │ - Floor     │  │             │  │             │  │   │
│  │  │ - Grid      │  │ - BodyModel │  │ - Signals   │  │   │
│  │  │ - Walls     │  │   (x6 max)  │  │             │  │   │
│  │  │ - AP/RX     │  │             │  │             │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│                          │                                  │
│                          ▼                                  │
│                   Renderer.render()                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 WebGL 上下文丢失
```javascript
// 风险：长时间运行或设备休眠后 WebGL 上下文可能丢失
// 建议：添加恢复处理
this.renderer.domElement.addEventListener('webglcontextlost', (e) => {
  e.preventDefault();
  console.warn('WebGL context lost');
  this.stop();
});

this.renderer.domElement.addEventListener('webglcontextrestored', () => {
  console.log('WebGL context restored');
  this._rebuildMaterials();
  this.start();
});
```

#### 6.1.2 内存泄漏
```javascript
// dispose() 当前实现
dispose() {
  this.stop();
  if (this._resizeObserver) {
    this._resizeObserver.disconnect();
  }
  window.removeEventListener('resize', this._onResize);
  this.controls.dispose();
  this.renderer.dispose();
  if (this.renderer.domElement.parentNode) {
    this.renderer.domElement.parentNode.removeChild(this.renderer.domElement);
  }
  this.updateCallbacks = [];
}

// 风险：Scene 中的对象可能未完全清理
// 建议：
this.scene.traverse((obj) => {
  if (obj.geometry) obj.geometry.dispose();
  if (obj.material) {
    if (Array.isArray(obj.material)) {
      obj.material.forEach(m => m.dispose());
    } else {
      obj.material.dispose();
    }
  }
});
```

#### 6.1.3 高 DPR 设备性能
```javascript
// 当前：限制最大 pixelRatio 为 2
this.renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

// 风险：某些移动设备 DPR > 2 时仍可能性能不足
// 建议：根据 FPS 动态调整
if (fps < 30) {
  this.renderer.setPixelRatio(1);
}
```

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 容器尺寸为 0 | 跳过渲染 | 可能导致首次渲染延迟 |
| 快速尺寸变化 | 每变化都更新 | 性能下降 |
| 大量回调注册 (>100) | 线性遍历 | 主线程阻塞 |
| 标签页后台 | 继续渲染 | 资源浪费 |
| 多显示器 DPR 不同 | 使用主显示器 DPR | 副显示器显示模糊 |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **性能监控**: 集成 Stats.js 显示 FPS、内存、绘制调用
   ```javascript
   import Stats from 'stats.js';
   this.stats = new Stats();
   this.stats.showPanel(0); // FPS
   ```

2. **截图功能**: 添加场景截图导出
   ```javascript
   takeScreenshot() {
     this.renderer.render(this.scene, this.camera);
     return this.renderer.domElement.toDataURL('image/png');
   }
   ```

3. **相机预设**: 添加常用视角预设
   ```javascript
   const PRESETS = {
     default: { pos: [8, 7, 10], target: [0, 1.2, 0] },
     top: { pos: [0, 20, 0], target: [0, 0, 0] },
     front: { pos: [0, 2, 15], target: [0, 1, 0] }
   };
   ```

4. **VR 支持**: 添加 WebXR 支持
   ```javascript
   async enterVR() {
     const session = await navigator.xr.requestSession('immersive-vr');
     this.renderer.xr.enabled = true;
     this.renderer.xr.setSession(session);
   }
   ```

#### 6.3.2 性能优化
1. **节流更新**: 限制 _onResize 调用频率
   ```javascript
   _onResize = debounce(() => {
     // 实际更新逻辑
   }, 100);
   ```

2. **可见性控制**: 标签页后台时暂停渲染
   ```javascript
   document.addEventListener('visibilitychange', () => {
     if (document.hidden) {
       this.stop();
     } else {
       this.start();
     }
   });
   ```

3. **回调优先级**: 支持优先级排序
   ```javascript
   onUpdate(callback, priority = 0) {
     this.updateCallbacks.push({ callback, priority });
     this.updateCallbacks.sort((a, b) => b.priority - a.priority);
   }
   ```

#### 6.3.3 代码质量
1. **TypeScript 迁移**
   ```typescript
   interface UpdateCallback {
     (delta: number, elapsed: number): void;
   }
   
   class Scene {
     private updateCallbacks: UpdateCallback[] = [];
     onUpdate(callback: UpdateCallback): () => void {
       // ...
     }
   }
   ```

2. **配置化**: 提取所有硬编码参数
   ```javascript
   const DEFAULT_CONFIG = {
     CAMERA: { fov: 55, near: 0.1, far: 500 },
     RENDERER: { antialias: true, alpha: false },
     CONTROLS: { dampingFactor: 0.08, minDistance: 3 },
     COLORS: { background: 0x0a0a1a, fog: 0x0a0a1a }
   };
   ```

3. **单元测试**
   ```javascript
   test('onUpdate returns unsubscribe function', () => {
     const scene = new Scene(container);
     const callback = jest.fn();
     const unsubscribe = scene.onUpdate(callback);
     
     unsubscribe();
     expect(scene.updateCallbacks).not.toContain(callback);
   });
   ```

### 6.4 相关文档
- **ui/README.md**: UI 组件概述
- **ui/viz.html**: 主可视化页面

---

## 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | 196 行 |
| JavaScript | ~180 行 |
| 方法数 | 12 个 |
| Three.js 对象类型 | 10+ 种 |
| 光源数量 | 5 个 |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
