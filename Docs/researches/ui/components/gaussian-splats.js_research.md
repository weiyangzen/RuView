# gaussian-splats.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
GaussianSplatRenderer 是 WiFi 感知数据的可视化渲染器，使用 Three.js Points 和自定义 ShaderMaterial 实现 3D 高斯 splat 效果。它将 WiFi 信号特征映射为视觉元素：
- **大小**: 信号方差/扰动幅度
- **颜色**: 蓝色(安静) → 绿色(存在) → 红色(活跃运动)
- **透明度**: 分类置信度

### 1.2 在系统中的位置
- **调用方**: `ui/components/SensingTab.js` - 感知标签页
- **依赖**: Three.js (通过全局 window.THREE)
- **相关组件**: `SensingTab.js`

### 1.3 核心职责
| 职责 | 说明 |
|------|------|
| 信号场渲染 | 20×20 网格的信号强度可视化 |
| 身体扰动云 | 64 个粒子组成的人体存在指示器 |
| 节点标记 | ESP32/路由器位置标记 |
| 呼吸动画 | 根据呼吸频率脉动 |
| 交互控制 | 鼠标旋转和缩放 |

---

## 2. 功能点目的

### 2.1 信号场可视化
在地板平面上渲染 20×20 = 400 个点，每个点表示该位置的 WiFi 信号特征：
- **位置**: 网格布局，覆盖房间地面
- **颜色**: 根据 signal_field.values 映射
- **大小**: 与信号强度相关
- **透明度**: 与信号活跃度相关

### 2.2 身体扰动云 (Body Blob)
64 个粒子组成的球形云团，表示人体存在：
- **位置**: 随机分布在球体内
- **颜色**: 绿色(静止) / 红色(运动)
- **透明度**: 基于 presence 检测置信度
- **动画**: 呼吸频率脉动

### 2.3 节点标记
- **路由器**: 绿色球体，位于中心
- **ESP32 节点**: 青色球体，位置从数据更新
- **多节点**: 支持动态添加/删除节点标记

### 2.4 颜色编码
```javascript
// 蓝色(0) -> 青色(0.25) -> 绿色(0.5) -> 黄色(0.75) -> 红色(1)
function valueToColor(v) {
  if (v < 0.5) {
    // 蓝色到绿色
    r = 0;
    g = v * 2;
    b = 1 - v * 2;
  } else {
    // 绿色到红色
    r = (v - 0.5) * 2;
    g = 1 - (v - 0.5) * 2;
    b = 0;
  }
}
```

---

## 3. 具体技术实现

### 3.1 类架构
```
GaussianSplatRenderer
├── Scene (Three.js 场景)
├── Camera (透视相机)
├── Renderer (WebGL 渲染器)
├── Room (网格和边界)
├── Field Points (400 个信号场点)
├── Body Blob (64 个身体扰动粒子)
├── Node Markers (动态节点标记)
└── Mouse Controls (鼠标交互)
```

### 3.2 自定义 Shader

#### 顶点着色器
```glsl
attribute float splatSize;
attribute vec3  splatColor;
attribute float splatOpacity;

varying vec3  vColor;
varying float vOpacity;

void main() {
  vColor   = splatColor;
  vOpacity = splatOpacity;
  
  vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
  // 点大小随距离衰减
  gl_PointSize = splatSize * (300.0 / -mvPosition.z);
  gl_Position  = projectionMatrix * mvPosition;
}
```

#### 片段着色器
```glsl
varying vec3  vColor;
varying float vOpacity;

void main() {
  // 圆形软边
  float dist = length(gl_PointCoord - vec2(0.5));
  if (dist > 0.5) discard;
  
  float alpha = smoothstep(0.5, 0.2, dist) * vOpacity;
  gl_FragColor = vec4(vColor, alpha);
}
```

### 3.3 信号场创建
```javascript
_createFieldSplats(THREE) {
  const count = this.gridSize * this.gridSize;  // 400
  
  const positions = new Float32Array(count * 3);
  const sizes     = new Float32Array(count);
  const colors    = new Float32Array(count * 3);
  const opacities = new Float32Array(count);
  
  for (let iz = 0; iz < this.gridSize; iz++) {
    for (let ix = 0; ix < this.gridSize; ix++) {
      const idx = iz * this.gridSize + ix;
      // 网格布局，y=0.05 略高于地面
      positions[idx * 3 + 0] = (ix - this.gridSize / 2) + 0.5;
      positions[idx * 3 + 1] = 0.05;
      positions[idx * 3 + 2] = (iz - this.gridSize / 2) + 0.5;
      
      sizes[idx] = 1.5;
      colors[idx * 3]     = 0.1;  // 默认蓝色
      colors[idx * 3 + 1] = 0.2;
      colors[idx * 3 + 2] = 0.6;
      opacities[idx] = 0.15;
    }
  }
  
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
    blending: THREE.AdditiveBlending  // 加法混合
  });
  
  this.fieldPoints = new THREE.Points(geo, mat);
}
```

### 3.4 身体扰动云创建
```javascript
_createBodyBlob(THREE) {
  const count = 64;
  const positions = new Float32Array(count * 3);
  
  for (let i = 0; i < count; i++) {
    // 球坐标随机分布
    const theta = Math.random() * Math.PI * 2;
    const phi   = Math.acos(2 * Math.random() - 1);
    const r     = Math.random() * 1.5;
    
    positions[i * 3]     = r * Math.sin(phi) * Math.cos(theta);
    positions[i * 3 + 1] = r * Math.cos(phi) + 2;  // 高度 +2
    positions[i * 3 + 2] = r * Math.sin(phi) * Math.sin(theta);
  }
  
  // 创建 Points 对象...
}
```

### 3.5 数据更新流程
```javascript
update(data) {
  this._lastData = data;
  if (!data) return;
  
  const { features, classification, signal_field, nodes } = data;
  
  // 1. 更新信号场
  if (signalField.values && this.fieldPoints) {
    const { splatColor, splatSize, splatOpacity } = this.fieldPoints.geometry.attributes;
    
    for (let i = 0; i < count; i++) {
      const v = vals[i];
      const [r, g, b] = valueToColor(v);
      splatColor.array[i * 3]     = r;
      splatColor.array[i * 3 + 1] = g;
      splatColor.array[i * 3 + 2] = b;
      splatSize.array[i] = 1.0 + v * 4.0;
      splatOpacity.array[i] = 0.1 + v * 0.6;
    }
    
    splatColor.needsUpdate = true;
    splatSize.needsUpdate = true;
    splatOpacity.needsUpdate = true;
  }
  
  // 2. 更新身体扰动云
  if (this.bodyBlob) {
    const { presence, motion_level, confidence } = classification;
    const breathing = features.breathing_band_power || 0;
    const breathPulse = 1.0 + Math.sin(Date.now() * 0.004) * Math.min(breathing * 3, 0.4);
    
    for (let i = 0; i < count; i++) {
      if (presence) {
        bOpac[i] = confidence * 0.4;
        // 根据运动级别设置颜色...
        bSize[i] = (2 + Math.random() * 2) * breathPulse;
      } else {
        bOpac[i] = 0.0;
      }
    }
  }
  
  // 3. 更新节点标记
  // 动态创建/更新/删除节点 Mesh...
}
```

### 3.6 鼠标交互控制
```javascript
_setupMouseControls() {
  let isDragging = false;
  let azimuth = 0, elevation = 55;
  const radius = 20;
  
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
  
  // mousedown/mousemove/mouseup 事件...
  
  // 滚轮缩放
  canvas.addEventListener('wheel', (e) => {
    e.preventDefault();
    const delta = e.deltaY > 0 ? 1.05 : 0.95;
    this.camera.position.multiplyScalar(delta);
    this.camera.position.clampLength(8, 40);  // 限制距离
  });
}
```

### 3.7 动画循环
```javascript
_animate() {
  this._animFrame = requestAnimationFrame(() => this._animate());
  
  // 路由器发光脉冲
  if (this.routerMarker) {
    const pulse = 0.6 + 0.3 * Math.sin(Date.now() * 0.003);
    this.routerMarker.material.opacity = pulse;
  }
  
  this.renderer.render(this.scene, this.camera);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
/home/sansha/Github/RuView/ui/components/gaussian-splats.js
```

### 4.2 关键类和方法

| 方法/常量 | 行号 | 用途 |
|-----------|------|------|
| `SPLAT_VERTEX` | 17-33 | 顶点着色器 |
| `SPLAT_FRAGMENT` | 35-46 | 片段着色器 |
| `valueToColor` | 51-67 | 值到颜色映射 |
| `NODE_MARKER_COLORS` | 71 | 节点颜色调色板 |
| `constructor` | 75-131 | 初始化渲染器 |
| `_createRoom` | 135-149 | 创建房间网格和边界 |
| `_createFieldSplats` | 151-191 | 创建信号场点 |
| `_createNodeMarkers` | 193-207 | 创建节点标记 |
| `_createBodyBlob` | 209-249 | 创建身体扰动云 |
| `_setupMouseControls` | 253-297 | 设置鼠标交互 |
| `update` | 301-417 | 更新可视化数据 |
| `_animate` | 421-431 | 动画循环 |
| `resize` | 435-441 | 响应尺寸变化 |
| `dispose` | 443-451 | 清理资源 |

### 4.3 导出接口
```javascript
export class GaussianSplatRenderer { ... }
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 说明 |
|------|------|------|
| Three.js | 库 | 3D 渲染引擎 |
| Browser APIs | 原生 | Canvas, requestAnimationFrame |

### 5.2 Three.js 使用
| 类/对象 | 用途 |
|---------|------|
| `THREE.Scene` | 场景容器 |
| `THREE.PerspectiveCamera` | 透视相机 |
| `THREE.WebGLRenderer` | WebGL 渲染器 |
| `THREE.Points` | 粒子系统 |
| `THREE.BufferGeometry` | 几何体数据 |
| `THREE.BufferAttribute` | 顶点属性 |
| `THREE.ShaderMaterial` | 自定义着色器材质 |
| `THREE.Mesh` | 节点标记 |
| `THREE.SphereGeometry` | 球体几何 |
| `THREE.GridHelper` | 网格辅助线 |
| `THREE.BoxGeometry` | 房间边界 |
| `THREE.EdgesGeometry` | 边界线 |
| `THREE.LineSegments` | 线框 |
| `THREE.AdditiveBlending` | 加法混合模式 |

### 5.3 输入数据格式

#### 感知更新数据
```javascript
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
    motion_level: 'active',  // 'absent'|'still'|'active'
    confidence: 0.85
  },
  signal_field: {
    values: [0.1, 0.3, 0.5, ...]  // 400 个值 (20x20)
  },
  nodes: [
    {
      node_id: 0,
      position: [2.0, 0.5, 1.5]
    }
  ],
  source: 'live'  // 'live'|'simulated'
}
```

### 5.4 使用示例
```javascript
import { GaussianSplatRenderer } from './gaussian-splats.js';

const renderer = new GaussianSplatRenderer(container, {
  width: 800,
  height: 500
});

// 更新数据
renderer.update(sensingData);

// 响应尺寸变化
renderer.resize(newWidth, newHeight);

// 清理
renderer.dispose();
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| Three.js 未加载 | 初始化失败 | 检查 window.THREE |
| 大量数据点 | 400 点可能影响低端设备 | 可配置网格密度 |
| 内存泄漏 | 动态节点标记未清理 | dispose() 方法清理 |
| 着色器兼容性 | 旧设备不支持 | 提供降级方案 |
| 高频更新 | 数据更新频率过高 | 节流处理 |

### 6.2 边界条件

1. **无数据**: 显示默认蓝色信号场
2. **无 presence**: 身体扰动云完全透明
3. **单节点**: 支持单 ESP32 部署
4. **多节点**: 最多 8 种颜色区分节点
5. **信号场缺失**: 保持上一次状态

### 6.3 改进建议

#### 6.3.1 性能优化
- **LOD 系统**: 远距离降低网格密度
- **实例化渲染**: 节点标记使用 InstancedMesh
- **纹理信号场**: 使用 Shader 在 GPU 生成
- **节流更新**: 限制 update() 调用频率

#### 6.3.2 视觉效果
- **体积光**: 添加光束效果
- **粒子轨迹**: 显示运动轨迹
- **热力图融合**: 信号场与身体云融合
- **后处理**: 添加 Bloom 效果

#### 6.3.3 功能增强
- **历史回放**: 记录和回放感知数据
- **多视角**: 支持多个预设相机角度
- **截图导出**: 保存当前视图
- **VR 支持**: 添加 WebXR 支持

#### 6.3.4 代码改进
- **TypeScript**: 添加类型定义
- **配置化**: 提取颜色、大小等参数
- **模块化**: 分离着色器代码
- **单元测试**: 添加数据转换测试

### 6.4 技术债务
1. 着色器代码内联，难以维护
2. 颜色映射硬编码，不支持自定义
3. 鼠标控制简单，缺乏惯性效果
4. 缺乏错误处理，数据格式错误可能崩溃
5. 呼吸动画使用 Date.now()，不受游戏时间控制

### 6.5 兼容性考虑
- WebGL 2.0 支持检测
- 移动端性能优化
- 触摸设备手势支持
- 降级到 Canvas 2D 或 CSS 3D
