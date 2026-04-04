# gaussian-splats.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
gaussian-splats.js 是 WiFi-DensePose UI 的**3D 高斯溅射可视化渲染器**，用于在 SensingTab 中实时渲染 WiFi 信号场的 3D 分布。它使用 Three.js 的自定义 ShaderMaterial 实现高效的高斯点云渲染。

### 1.2 核心职责
- **信号场可视化**: 将 WiFi 信号强度映射为 3D 空间中的高斯点云
- **人体干扰渲染**: 显示人体存在对信号场的干扰效果
- **节点位置显示**: 显示 ESP32 节点和路由器的位置
- **实时数据更新**: 根据 sensingService 的数据实时更新可视化
- **交互控制**: 支持鼠标旋转和缩放查看

### 1.3 在系统架构中的位置
```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose UI                        │
├─────────────────────────────────────────────────────────────┤
│  app.js                                                     │
│       └── SensingTab (SensingTab.js)                        │
│               └── GaussianSplatRenderer (本模块)            │
│                       ├── Three.js Scene                    │
│                       ├── Signal Field Splats               │
│                       ├── Body Blob (人体干扰)              │
│                       └── Node Markers                      │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 调用方
- **SensingTab.js**: 创建渲染器实例并传入数据
- **LiveScreen/GaussianSplatWebView.tsx**: React Native 移动端使用

---

## 2. 功能点目的

### 2.1 可视化元素
| 元素 | 用途 | 视觉表现 |
|------|------|----------|
| 信号场点云 | 显示 WiFi 信号强度分布 | 20x20 网格上的彩色圆点 |
| 人体干扰团 | 显示人体存在的影响 | 64 个点的动态云团 |
| 路由器标记 | 显示 AP 位置 | 绿色球体 |
| 节点标记 | 显示 ESP32 位置 | 彩色球体 |
| 网格地面 | 空间参考 | GridHelper |
| 房间边界 | 空间范围 | Box 线框 |

### 2.2 颜色编码（信号场）
| 值 | 颜色 | 含义 |
|----|------|------|
| 0.0 | 蓝色 | 信号安静 |
| 0.25 | 青色 | 轻微变化 |
| 0.5 | 绿色 | 检测到存在 |
| 0.75 | 黄色 | 活跃运动 |
| 1.0 | 红色 | 强烈干扰 |

### 2.3 人体干扰团状态
| 状态 | 颜色 | 动画 |
|------|------|------|
| 无人 | 透明 | 无 |
| 静止 | 绿色 | 呼吸脉动 |
| 活跃运动 | 红色 | 随机抖动 |

---

## 3. 具体技术实现

### 3.1 类结构
```javascript
export class GaussianSplatRenderer {
  constructor(container, opts)   // 初始化场景、相机、渲染器
  
  // 场景构建
  _createRoom(THREE)            // 创建网格和房间边界
  _createFieldSplats(THREE)     // 创建信号场点云
  _createNodeMarkers(THREE)     // 创建路由器和节点标记
  _createBodyBlob(THREE)        // 创建人体干扰团
  
  // 交互
  _setupMouseControls()         // 设置鼠标旋转和缩放
  
  // 数据更新
  update(data)                  // 根据 sensing 数据更新可视化
  
  // 渲染循环
  _animate()                    // 动画循环
  
  // 生命周期
  resize(width, height)         // 调整尺寸
  dispose()                     // 清理资源
}
```

### 3.2 自定义着色器

#### 3.2.1 顶点着色器
```glsl
attribute float splatSize;      // 点的大小
attribute vec3  splatColor;     // 点的颜色
attribute float splatOpacity;   // 点的不透明度

varying vec3  vColor;
varying float vOpacity;

void main() {
  vColor   = splatColor;
  vOpacity = splatOpacity;
  
  // 透视投影下的点大小计算
  vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
  gl_PointSize = splatSize * (300.0 / -mvPosition.z);
  gl_Position  = projectionMatrix * mvPosition;
}
```

#### 3.2.2 片段着色器
```glsl
varying vec3  vColor;
varying float vOpacity;

void main() {
  // 计算到点中心的距离
  float dist = length(gl_PointCoord - vec2(0.5));
  
  // 丢弃圆形外的像素
  if (dist > 0.5) discard;
  
  // 软边缘：使用 smoothstep 创建平滑过渡
  float alpha = smoothstep(0.5, 0.2, dist) * vOpacity;
  
  gl_FragColor = vec4(vColor, alpha);
}
```

### 3.3 关键算法

#### 3.3.1 颜色映射函数
```javascript
function valueToColor(v) {
  const clamped = Math.max(0, Math.min(1, v));
  
  // 蓝色(0) -> 青色(0.25) -> 绿色(0.5) -> 黄色(0.75) -> 红色(1)
  let r, g, b;
  if (clamped < 0.5) {
    // 蓝色到绿色
    const t = clamped * 2;
    r = 0;
    g = t;
    b = 1 - t;
  } else {
    // 绿色到红色
    const t = (clamped - 0.5) * 2;
    r = t;
    g = 1 - t;
    b = 0;
  }
  return [r, g, b];
}
```

#### 3.3.2 信号场点云初始化
```javascript
_createFieldSplats(THREE) {
  const count = this.gridSize * this.gridSize;  // 400 个点
  
  const positions = new Float32Array(count * 3);
  const sizes     = new Float32Array(count);
  const colors    = new Float32Array(count * 3);
  const opacities = new Float32Array(count);
  
  for (let iz = 0; iz < this.gridSize; iz++) {
    for (let ix = 0; ix < this.gridSize; ix++) {
      const idx = iz * this.gridSize + ix;
      
      // 在地板平面上分布 (y = 0.05)
      positions[idx * 3 + 0] = (ix - this.gridSize / 2) + 0.5;  // x: -9.5 ~ +9.5
      positions[idx * 3 + 1] = 0.05;                             // y
      positions[idx * 3 + 2] = (iz - this.gridSize / 2) + 0.5;  // z: -9.5 ~ +9.5
      
      sizes[idx] = 1.5;
      colors[idx * 3]     = 0.1;  // 默认蓝色
      colors[idx * 3 + 1] = 0.2;
      colors[idx * 3 + 2] = 0.6;
      opacities[idx] = 0.15;
    }
  }
  
  // 创建 BufferGeometry 和 ShaderMaterial
  const geo = new THREE.BufferGeometry();
  geo.setAttribute('position', new THREE.BufferAttribute(positions, 3));
  geo.setAttribute('splatSize', new THREE.BufferAttribute(sizes, 1));
  geo.setAttribute('splatColor', new THREE.BufferAttribute(colors, 3));
  geo.setAttribute('splatOpacity', new THREE.BufferAttribute(opacities, 1));
  
  const mat = new THREE.ShaderMaterial({
    vertexShader: SPLAT_VERTEX,
    fragmentShader: SPLAT_FRAGMENT,
    transparent: true,
    depthWrite: false,
    blending: THREE.AdditiveBlending,  // 加法混合增强效果
  });
  
  this.fieldPoints = new THREE.Points(geo, mat);
  this.scene.add(this.fieldPoints);
}
```

#### 3.3.3 人体干扰团生成
```javascript
_createBodyBlob(THREE) {
  const count = 64;  // 64 个点组成云团
  const positions = new Float32Array(count * 3);
  const sizes     = new Float32Array(count);
  const colors    = new Float32Array(count * 3);
  const opacities = new Float32Array(count);
  
  for (let i = 0; i < count; i++) {
    // 球面上随机分布
    const theta = Math.random() * Math.PI * 2;      // 方位角
    const phi   = Math.acos(2 * Math.random() - 1); // 极角
    const r     = Math.random() * 1.5;              // 半径
    
    positions[i * 3]     = r * Math.sin(phi) * Math.cos(theta);
    positions[i * 3 + 1] = r * Math.cos(phi) + 2;   // 高度 +2m
    positions[i * 3 + 2] = r * Math.sin(phi) * Math.sin(theta);
    
    sizes[i] = 2 + Math.random() * 3;
    colors[i * 3]     = 0.2;  // 默认绿色
    colors[i * 3 + 1] = 0.8;
    colors[i * 3 + 2] = 0.3;
    opacities[i] = 0.0;  // 默认隐藏
  }
  
  // 创建 Points 对象
  // ...
}
```

#### 3.3.4 数据更新处理
```javascript
update(data) {
  this._lastData = data;
  if (!data) return;
  
  const { features, classification, signal_field, nodes } = data;
  
  // 1. 更新信号场
  if (signal_field.values && this.fieldPoints) {
    const geo = this.fieldPoints.geometry;
    const colors = geo.attributes.splatColor.array;
    const sizes  = geo.attributes.splatSize.array;
    const opac   = geo.attributes.splatOpacity.array;
    
    for (let i = 0; i < count; i++) {
      const v = signal_field.values[i];
      const [r, g, b] = valueToColor(v);
      
      colors[i * 3]     = r;
      colors[i * 3 + 1] = g;
      colors[i * 3 + 2] = b;
      sizes[i] = 1.0 + v * 4.0;      // 值越大点越大
      opac[i]  = 0.1 + v * 0.6;      // 值越大越不透明
    }
    
    // 标记属性需要更新
    geo.attributes.splatColor.needsUpdate = true;
    geo.attributes.splatSize.needsUpdate = true;
    geo.attributes.splatOpacity.needsUpdate = true;
  }
  
  // 2. 更新人体干扰团
  if (this.bodyBlob) {
    const presence = classification.presence || false;
    const motionLvl = classification.motion_level || 'absent';
    const confidence = classification.confidence || 0;
    const breathing = features.breathing_band_power || 0;
    
    // 呼吸脉动效果
    const breathPulse = 1.0 + Math.sin(Date.now() * 0.004) * Math.min(breathing * 3, 0.4);
    
    for (let i = 0; i < count; i++) {
      if (presence) {
        bOpac[i] = confidence * 0.4;
        
        // 根据运动级别设置颜色
        if (motionLvl === 'active') {
          bClr[i * 3] = 1.0; bClr[i * 3 + 1] = 0.2; bClr[i * 3 + 2] = 0.1;  // 红色
        } else {
          bClr[i * 3] = 0.1; bClr[i * 3 + 1] = 0.8; bClr[i * 3 + 2] = 0.4;  // 绿色
        }
        
        bSize[i] = (2 + Math.random() * 2) * breathPulse;
      } else {
        bOpac[i] = 0.0;  // 无人时隐藏
      }
    }
    
    // 标记更新
    // ...
  }
  
  // 3. 更新节点标记位置
  if (nodes && nodes.length > 0) {
    // 动态创建/更新节点标记
    for (const node of nodes) {
      if (!this.nodeMarkers.has(node.node_id)) {
        // 创建新标记
        const marker = new THREE.Mesh(geometry, material);
        this.scene.add(marker);
        this.nodeMarkers.set(node.node_id, marker);
      }
      // 更新位置
      const marker = this.nodeMarkers.get(node.node_id);
      marker.position.set(node.position[0], 0.5, node.position[2]);
    }
    
    // 清理不存在的标记
    for (const [id, marker] of this.nodeMarkers) {
      if (!activeIds.has(id)) {
        this.scene.remove(marker);
        this.nodeMarkers.delete(id);
      }
    }
  }
}
```

#### 3.3.5 鼠标交互控制
```javascript
_setupMouseControls() {
  let isDragging = false;
  let prevX = 0, prevY = 0;
  let azimuth = 0, elevation = 55;  // 球坐标角度
  const radius = 20;                // 相机距离
  
  const updateCamera = () => {
    const phi   = (elevation * Math.PI) / 180;
    const theta = (azimuth * Math.PI) / 180;
    
    this.camera.position.set(
      radius * Math.sin(phi) * Math.sin(theta),
      radius * Math.cos(phi),
      radius * Math.sin(phi) * Math.cos(theta)
    );
    this.camera.lookAt(0, 0, 0);
  };
  
  // 鼠标事件监听
  canvas.addEventListener('mousedown', (e) => { isDragging = true; /* ... */ });
  canvas.addEventListener('mousemove', (e) => {
    if (!isDragging) return;
    azimuth   += (e.clientX - prevX) * 0.4;
    elevation -= (e.clientY - prevY) * 0.4;
    elevation  = Math.max(15, Math.min(85, elevation));  // 限制仰角
    updateCamera();
  });
  
  // 滚轮缩放
  canvas.addEventListener('wheel', (e) => {
    const delta = e.deltaY > 0 ? 1.05 : 0.95;
    this.camera.position.multiplyScalar(delta);
    this.camera.position.clampLength(8, 40);  // 限制距离范围
  });
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图
```
gaussian-splats.js
├── THREE (全局对象，来自 CDN)
│   ├── Scene
│   ├── PerspectiveCamera
│   ├── WebGLRenderer
│   ├── BufferGeometry
│   ├── BufferAttribute
│   ├── Points
│   ├── ShaderMaterial
│   ├── GridHelper
│   ├── BoxGeometry
│   ├── EdgesGeometry
│   ├── LineSegments
│   ├── SphereGeometry
│   ├── Mesh
│   ├── MeshBasicMaterial
│   ├── Color
│   └── AdditiveBlending
├── SensingTab.js (调用方)
└── LiveScreen/GaussianSplatWebView.tsx (移动端调用方)
```

### 4.2 关键代码位置

| 功能 | 行号 | 代码片段 |
|------|------|----------|
| 顶点着色器 | 17-33 | `SPLAT_VERTEX` |
| 片段着色器 | 35-46 | `SPLAT_FRAGMENT` |
| 颜色映射 | 51-67 | `valueToColor(v)` |
| 构造函数 | 75-131 | `constructor(container, opts)` |
| 房间创建 | 135-149 | `_createRoom()` |
| 信号场创建 | 151-191 | `_createFieldSplats()` |
| 节点标记 | 193-207 | `_createNodeMarkers()` |
| 人体干扰团 | 209-249 | `_createBodyBlob()` |
| 鼠标控制 | 253-297 | `_setupMouseControls()` |
| 数据更新 | 301-417 | `update(data)` |
| 动画循环 | 421-431 | `_animate()` |

### 4.3 调用链
```
SensingTab.js
    │
    ├── import { GaussianSplatRenderer } from './gaussian-splats.js'
    │
    └── init()
            │
            ├── this.splatRenderer = new GaussianSplatRenderer(viewport, opts)
            │
            └── _connectService()
                    │
                    └── sensingService.onData((data) => {
                            this.splatRenderer.update(data);
                        })
```

### 4.4 数据映射

| 数据字段 | 来源 | 用途 |
|----------|------|------|
| signal_field.values | sensingService | 更新信号场颜色和大小 |
| classification.presence | sensingService | 控制人体干扰团显示 |
| classification.motion_level | sensingService | 决定干扰团颜色 |
| classification.confidence | sensingService | 控制干扰团透明度 |
| features.breathing_band_power | sensingService | 呼吸脉动动画 |
| nodes | sensingService | 更新节点标记位置 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 用途 |
|------|------|------|
| Three.js | CDN | 3D 渲染引擎 |
| window.THREE | 全局对象 | 访问 Three.js API |

### 5.2 输入数据格式
```javascript
// sensingService 传来的数据格式
{
  features: {
    mean_rssi: -65.5,
    variance: 2.3,
    motion_band_power: 0.15,
    breathing_band_power: 0.08,
    spectral_power: 1.2,
    dominant_freq_hz: 0.25,
    change_points: 3
  },
  classification: {
    presence: true,
    motion_level: 'active',  // 'absent' | 'static' | 'active'
    confidence: 0.85
  },
  signal_field: {
    values: Float32Array[400]  // 20x20 网格的信号值 [0,1]
  },
  nodes: [
    {
      node_id: 0,
      position: [2.5, 0, 1.8],  // [x, y, z]
      rssi_dbm: -62,
      // ...
    }
  ],
  source: 'live'  // 'live' | 'simulated'
}
```

### 5.3 数据流
```
┌─────────────────────────────────────────────────────────────┐
│                    Sensing Service                          │
│              (sensing.service.js)                           │
│  - WebSocket 连接 sensing-server                            │
│  - 解析 CSI 数据                                            │
└─────────────────────────┬───────────────────────────────────┘
                          │ sensing_update JSON
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    SensingTab.js                            │
│  _onSensingData(data)                                       │
│       ├── splatRenderer.update(data)                        │
│       └── _updateHUD(data)                                  │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│              GaussianSplatRenderer                          │
│              (gaussian-splats.js)                           │
│                                                             │
│  update(data)                                               │
│       ├── 更新 fieldPoints (信号场)                         │
│       ├── 更新 bodyBlob (人体干扰)                          │
│       └── 更新 nodeMarkers (节点位置)                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 WebGL 上下文丢失
```javascript
// 风险：长时间运行后 WebGL 上下文可能丢失
// 建议：添加恢复处理
this.renderer.domElement.addEventListener('webglcontextlost', (e) => {
  e.preventDefault();
  console.warn('WebGL context lost, attempting recovery...');
});

this.renderer.domElement.addEventListener('webglcontextrestored', () => {
  console.log('WebGL context restored');
  this._rebuildMaterials();
});
```

#### 6.1.2 内存泄漏
```javascript
// dispose() 实现
dispose() {
  if (this._animFrame) {
    cancelAnimationFrame(this._animFrame);
  }
  this.renderer.dispose();
  if (this.renderer.domElement.parentNode) {
    this.renderer.domElement.parentNode.removeChild(this.renderer.domElement);
  }
}

// 风险：BufferGeometry 和材质可能未完全释放
// 建议：
if (this.fieldPoints) {
  this.fieldPoints.geometry.dispose();
  this.fieldPoints.material.dispose();
}
```

#### 6.1.3 性能问题
- **问题**: 每帧更新 400+ 个点的属性
- **影响**: 移动端性能可能下降
- **建议**: 使用纹理传递数据，在着色器中采样

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| signal_field.values 缺失 | 跳过更新 | 信号场保持旧状态 |
| nodes 为空数组 | 清理所有标记 | 正常 |
| WebGL 不支持 | 抛出错误 | 无降级方案 |
| 容器尺寸为 0 | 渲染异常 | 可能显示错误 |
| 高频数据更新 (>60Hz) | 每帧处理 | CPU 占用高 |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **数据纹理**: 使用纹理传递信号场数据
   ```javascript
   // 创建 20x20 数据纹理
   const dataTexture = new THREE.DataTexture(
     new Uint8Array(20 * 20 * 4),
     20, 20,
     THREE.RGBAFormat
   );
   
   // 在着色器中采样
   vec4 signalValue = texture2D(dataTexture, uv);
   ```

2. **后处理效果**: 添加辉光 (bloom) 效果
   ```javascript
   // 使用 EffectComposer
   const composer = new THREE.EffectComposer(renderer);
   composer.addPass(new THREE.UnrealBloomPass(...));
   ```

3. **轨迹显示**: 显示节点移动轨迹
   ```javascript
   // 添加 Line 对象显示历史位置
   this.trajectories = new Map();
   ```

4. **多房间支持**: 支持切换不同房间布局
   ```javascript
   loadRoomConfig(roomId) {
     // 加载不同的网格和设备位置
   }
   ```

#### 6.3.2 性能优化
1. **LOD 系统**: 远距离减少点数量
   ```javascript
   if (cameraDistance > 15) {
     this.fieldPoints.geometry.setDrawRange(0, 100);  // 只画 100 个点
   }
   ```

2. **节流更新**: 限制 update() 调用频率
   ```javascript
   this.throttledUpdate = throttle(this.update.bind(this), 50);  // 20fps
   ```

3. **Worker 线程**: 数据处理移至 Worker
   ```javascript
   // gaussian-splat-worker.js
   self.onmessage = (e) => {
     const processed = processData(e.data);
     self.postMessage(processed, [processed.buffer]);
   };
   ```

#### 6.3.3 代码质量
1. **TypeScript 迁移**
   ```typescript
   interface SensingData {
     features: {
       mean_rssi: number;
       variance: number;
       // ...
     };
     classification: {
       presence: boolean;
       motion_level: 'absent' | 'static' | 'active';
       confidence: number;
     };
   }
   ```

2. **配置化**: 提取硬编码参数
   ```javascript
   const CONFIG = {
     GRID_SIZE: 20,
     BLOB_COUNT: 64,
     COLORS: {
       quiet: [0, 0, 1],
       active: [1, 0, 0]
     }
   };
   ```

3. **单元测试**
   ```javascript
   test('valueToColor maps 0 to blue', () => {
     expect(valueToColor(0)).toEqual([0, 0, 1]);
   });
   ```

### 6.4 相关文档
- **docs/adr/ADR-019**: Sensing-only UI Mode
- **docs/adr/ADR-047**: Psychohistory Observatory Visualization
- **docs/ddd/sensing-server-domain-model.md**: 感知服务领域模型

---

## 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | 452 行 |
| JavaScript | ~400 行 |
| GLSL 着色器 | ~30 行 |
| 方法数 | 10 个 |
| Three.js 对象类型 | 15+ 种 |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
