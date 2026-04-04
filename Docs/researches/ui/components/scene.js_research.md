# scene.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
Scene 是 WiFi DensePose 3D 可视化系统的基础场景管理类，负责：
- Three.js 场景初始化和管理
- 相机配置和 OrbitControls 集成
- 渲染器设置和性能优化
- 光照系统配置
- 动画循环管理
- 窗口大小变化处理

### 1.2 在系统中的位置
- **调用方**: `ui/viz.html` - 3D 可视化主页面
- **依赖**: Three.js, Three.js OrbitControls
- **相关组件**: `body-model.js`, `environment.js`, `dashboard-hud.js`

### 1.3 核心职责
| 职责 | 说明 |
|------|------|
| 场景管理 | Three.js Scene 对象创建和配置 |
| 相机控制 | 透视相机 + OrbitControls 轨道控制 |
| 渲染优化 | 抗锯齿、阴影、色调映射、像素比限制 |
| 光照系统 | 环境光、半球光、方向光、点光源 |
| 动画循环 | requestAnimationFrame 统一管理 |
| 生命周期 | 启动、停止、清理资源 |

---

## 2. 功能点目的

### 2.1 场景配置
- **背景色**: 深蓝黑色 (0x0a0a1a)
- **雾效**: 指数雾，增强深度感
- **坐标系**: Y-up 标准坐标系

### 2.2 相机设置
- **类型**: 透视相机 (PerspectiveCamera)
- **FOV**: 55 度
- **视锥**: near 0.1, far 500
- **默认位置**: (8, 7, 10)，看向 (0, 1.5, 0)
- **控制**: OrbitControls 支持旋转、缩放、平移

### 2.3 渲染器优化
| 特性 | 设置 | 目的 |
|------|------|------|
| 抗锯齿 | antialias: true | 平滑边缘 |
| 像素比 | max 2 | 平衡清晰度和性能 |
| 阴影 | PCFSoftShadowMap | 柔和阴影 |
| 色调映射 | ACESFilmicToneMapping | 电影级色调 |

### 2.4 光照系统
四光源配置：
1. **环境光**: 蓝色调，基础照明
2. **半球光**: 天空/地面渐变
3. **主光源**: 暖色方向光，产生阴影
4. **补光**: 冷色方向光，填充阴影
5. **底光**: 蓝色点光源，营造氛围

---

## 3. 具体技术实现

### 3.1 类架构
```
Scene
├── Three.js Scene (场景)
├── PerspectiveCamera (相机)
├── WebGLRenderer (渲染器)
├── OrbitControls (控制器)
├── Clock (时钟)
├── ResizeObserver (尺寸观察)
└── UpdateCallbacks (更新回调数组)
```

### 3.2 初始化流程
```javascript
_init() {
  // 1. 获取容器尺寸
  const width = this.container.clientWidth || 960;
  const height = this.container.clientHeight || 640;
  
  // 2. 创建场景
  this.scene = new THREE.Scene();
  this.scene.background = new THREE.Color(0x0a0a1a);
  this.scene.fog = new THREE.FogExp2(0x0a0a1a, 0.008);
  
  // 3. 创建相机
  this.camera = new THREE.PerspectiveCamera(55, width / height, 0.1, 500);
  this.camera.position.set(8, 7, 10);
  this.camera.lookAt(0, 1.5, 0);
  
  // 4. 创建渲染器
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
  
  // 5. 创建控制器
  this.controls = new THREE.OrbitControls(this.camera, this.renderer.domElement);
  this.controls.enableDamping = true;
  this.controls.dampingFactor = 0.08;
  this.controls.minDistance = 3;
  this.controls.maxDistance = 30;
  this.controls.maxPolarAngle = Math.PI * 0.85;
  this.controls.target.set(0, 1.2, 0);
  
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

### 3.3 光照系统配置
```javascript
_setupLights() {
  // 环境光 - 蓝色调科技感
  const ambient = new THREE.AmbientLight(0x223355, 0.4);
  this.scene.add(ambient);
  
  // 半球光 - 天空/地面渐变
  const hemi = new THREE.HemisphereLight(0x4488cc, 0x112233, 0.5);
  hemi.position.set(0, 20, 0);
  this.scene.add(hemi);
  
  // 主光源 - 暖色方向光
  const keyLight = new THREE.DirectionalLight(0xffeedd, 0.8);
  keyLight.position.set(5, 10, 5);
  keyLight.castShadow = true;
  keyLight.shadow.mapSize.width = 1024;
  keyLight.shadow.mapSize.height = 1024;
  keyLight.shadow.camera.near = 0.5;
  keyLight.shadow.camera.far = 30;
  keyLight.shadow.camera.left = -10;
  keyLight.shadow.camera.right = 10;
  keyLight.shadow.camera.top = 10;
  keyLight.shadow.camera.bottom = -10;
  this.scene.add(keyLight);
  
  // 补光 - 冷色方向光
  const fillLight = new THREE.DirectionalLight(0x88aaff, 0.3);
  fillLight.position.set(-5, 6, -3);
  this.scene.add(fillLight);
  
  // 底光 - 蓝色点光源
  const uplight = new THREE.PointLight(0x0066ff, 0.4, 8);
  uplight.position.set(0, 0.1, 0);
  this.scene.add(uplight);
}
```

### 3.4 动画循环
```javascript
start() {
  if (this.isRunning) return;
  this.isRunning = true;
  this.clock.start();
  this._animate();
}

_animate() {
  if (!this.isRunning) return;
  this.animationId = requestAnimationFrame(() => this._animate());
  
  const delta = this.clock.getDelta();
  const elapsed = this.clock.getElapsedTime();
  
  // 执行注册的更新回调
  for (const cb of this.updateCallbacks) {
    cb(delta, elapsed);
  }
  
  this.controls.update();
  this.renderer.render(this.scene, this.camera);
}
```

### 3.5 更新回调机制
```javascript
onUpdate(callback) {
  this.updateCallbacks.push(callback);
  // 返回取消订阅函数
  return () => {
    const idx = this.updateCallbacks.indexOf(callback);
    if (idx !== -1) this.updateCallbacks.splice(idx, 1);
  };
}
```

### 3.6 尺寸变化处理
```javascript
_onResize() {
  const width = this.container.clientWidth;
  const height = this.container.clientHeight;
  if (width === 0 || height === 0) return;
  
  this.camera.aspect = width / height;
  this.camera.updateProjectionMatrix();
  this.renderer.setSize(width, height);
}
```

### 3.7 资源清理
```javascript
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
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
/home/sansha/Github/RuView/ui/components/scene.js
```

### 4.2 关键类和方法

| 方法 | 行号 | 用途 |
|------|------|------|
| `constructor` | 5-24 | 初始化场景 |
| `_init` | 26-74 | 核心初始化逻辑 |
| `_setupLights` | 76-109 | 配置光照系统 |
| `onUpdate` | 111-118 | 注册更新回调 |
| `start` | 120-125 | 启动动画循环 |
| `stop` | 127-133 | 停止动画循环 |
| `_animate` | 135-149 | 动画循环主体 |
| `_onResize` | 151-159 | 处理尺寸变化 |
| `add` | 161-164 | 添加对象到场景 |
| `remove` | 166-169 | 从场景移除对象 |
| `getScene` | 171-175 | 获取场景对象 |
| `resetCamera` | 177-181 | 重置相机位置 |
| `dispose` | 183-195 | 清理资源 |

### 4.3 导出接口
```javascript
export class Scene { ... }
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 说明 |
|------|------|------|
| Three.js | 库 | 3D 渲染引擎 |
| OrbitControls | Three.js 插件 | 相机轨道控制 |
| Browser APIs | 原生 | ResizeObserver, requestAnimationFrame |

### 5.2 Three.js 使用
| 类/对象 | 用途 |
|---------|------|
| `THREE.Scene` | 场景容器 |
| `THREE.PerspectiveCamera` | 透视相机 |
| `THREE.WebGLRenderer` | WebGL 渲染器 |
| `THREE.OrbitControls` | 相机控制 |
| `THREE.Clock` | 时间计算 |
| `THREE.Color` | 颜色定义 |
| `THREE.FogExp2` | 指数雾 |
| `THREE.AmbientLight` | 环境光 |
| `THREE.HemisphereLight` | 半球光 |
| `THREE.DirectionalLight` | 方向光 |
| `THREE.PointLight` | 点光源 |
| `THREE.PCFSoftShadowMap` | 柔和阴影 |
| `THREE.ACESFilmicToneMapping` | 色调映射 |

### 5.3 配置参数

#### 相机配置
```javascript
{
  fov: 55,
  near: 0.1,
  far: 500,
  defaultPosition: [8, 7, 10],
  lookAt: [0, 1.5, 0]
}
```

#### 控制器配置
```javascript
{
  enableDamping: true,
  dampingFactor: 0.08,
  minDistance: 3,
  maxDistance: 30,
  maxPolarAngle: Math.PI * 0.85  // 防止进入地下
}
```

#### 渲染器配置
```javascript
{
  antialias: true,
  alpha: false,
  powerPreference: 'high-performance',
  maxPixelRatio: 2,
  shadowMapEnabled: true,
  shadowMapType: THREE.PCFSoftShadowMap,
  toneMapping: THREE.ACESFilmicToneMapping,
  toneMappingExposure: 1.0
}
```

### 5.4 使用示例
```javascript
import { Scene } from './components/scene.js';

const scene = new Scene(container);

// 添加对象
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);

// 注册更新回调
const unsubscribe = scene.onUpdate((delta, elapsed) => {
  mesh.rotation.y += delta;
});

// 启动渲染
scene.start();

// 重置相机
scene.resetCamera();

// 清理
unsubscribe();
scene.dispose();
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| WebGL 不支持 | 初始化失败 | 检测并显示降级提示 |
| 容器尺寸为 0 | 渲染异常 | 尺寸检查跳过 |
| 高频回调 | 性能下降 | 建议回调内部节流 |
| 内存泄漏 | 资源未释放 | dispose() 方法 |
| 多实例冲突 | 全局事件冲突 | 使用 ResizeObserver |

### 6.2 边界条件

1. **容器隐藏**: 尺寸为 0 时跳过 resize
2. **快速切换**: 启动/停止状态检查
3. **回调异常**: 单个回调异常不影响其他
4. **资源释放**: 重复 dispose 安全
5. **相机限制**: 防止穿透地面

### 6.3 改进建议

#### 6.3.1 性能优化
- **渲染策略**: 实现按需渲染，非活动时暂停
- **LOD 系统**: 添加细节层次支持
- **遮挡剔除**: 集成遮挡剔除
- **后处理**: 添加可选的后处理管线

#### 6.3.2 功能增强
- **多相机**: 支持多视角切换
- **相机预设**: 添加常用视角预设
- **截图**: 添加高清截图功能
- **录制**: 添加视频录制功能

#### 6.3.3 可访问性
- **键盘控制**: 添加键盘快捷键
- **高对比度**: 支持高对比度模式
- **减少动画**: 支持 prefers-reduced-motion

#### 6.3.4 代码改进
- **TypeScript**: 添加类型定义
- **配置化**: 提取所有参数为配置
- **插件系统**: 支持扩展插件
- **单元测试**: 添加场景测试

### 6.4 技术债务
1. 光照参数硬编码，无法动态调整
2. 缺乏性能监控和统计
3. 没有加载状态指示
4. 相机重置使用硬编码位置
5. 缺乏 WebGL 上下文丢失处理

### 6.5 兼容性考虑
- WebGL 2.0 / 1.0 检测
- 移动端性能适配
- 触摸设备手势支持
- 降级到 CSS 3D 或 Canvas 2D
