# environment.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
Environment 是 WiFi DensePose 3D 可视化系统的环境场景组件，负责构建和渲染：
- 房间/实验室 3D 环境
- WiFi 接入点 (AP) 和接收器 (RX) 标记
- 信号路径可视化
- 检测区域 (Zone) 标识
- 置信度热力图

### 1.2 在系统中的位置
- **调用方**: `ui/viz.html` - 3D 可视化主页面
- **依赖**: Three.js
- **相关组件**: `scene.js`, `body-model.js`, `dashboard-hud.js`

### 1.3 核心职责
| 职责 | 说明 |
|------|------|
| 房间构建 | 创建地板、网格、墙壁 |
| 设备标记 | 渲染 TX (发射器) 和 RX (接收器) 位置 |
| 信号路径 | 显示 TX-RX 之间的虚线信号路径 |
| 检测区域 | 可视化检测区域边界和占用状态 |
| 热力图 | 显示检测置信度的空间分布 |

---

## 2. 功能点目的

### 2.1 房间环境
创建一个 8m × 6m × 3m 的虚拟房间：
- **地板**: 深色反光材质，接收阴影
- **网格**: 0.5m 间隔的辅助网格线
- **墙壁**: 半透明边界墙，营造空间感

### 2.2 WiFi 设备布局
模拟典型的 WiFi 感知部署：
```javascript
// 发射器 (天花板)
TX1: [-3.5, 2.5, -2.8]
TX2: [0, 2.5, -2.8]
TX3: [3.5, 2.5, -2.8]

// 接收器 (对面墙壁)
RX1: [-3.5, 2.5, 2.8]
RX2: [0, 2.5, 2.8]
RX3: [3.5, 2.5, 2.8]
```

### 2.3 检测区域
三个圆形检测区域：
| 区域 | 位置 | 颜色 |
|------|------|------|
| Zone 1 | [-2, 0, 0] | 蓝色 (0x0066ff) |
| Zone 2 | [0, 0, 0] | 绿色 (0x00cc66) |
| Zone 3 | [2, 0, 0] | 橙色 (0xff6600) |

### 2.4 置信度热力图
20×15 网格覆盖整个房间地面：
- **颜色编码**: 蓝色(低) → 绿色(中) → 红色(高)
- **透明度**: 与置信度成正比
- **更新频率**: 每帧根据检测数据更新

---

## 3. 具体技术实现

### 3.1 类架构
```
Environment
├── Group (场景根节点)
├── Floor (地板)
├── Grid (网格线)
├── Walls (墙壁)
├── AP Markers (发射器标记)
├── RX Markers (接收器标记)
├── Signal Paths (信号路径线)
├── Detection Zones (检测区域)
└── Confidence Heatmap (置信度热力图)
```

### 3.2 房间尺寸
```javascript
this.roomWidth = 8;    // X 轴: -4 ~ 4 米
this.roomDepth = 6;    // Z 轴: -3 ~ 3 米
this.roomHeight = 3;   // Y 轴: 0 ~ 3 米
```

### 3.3 地板实现
```javascript
_buildFloor() {
  const floorGeom = new THREE.PlaneGeometry(this.roomWidth, this.roomDepth);
  const floorMat = new THREE.MeshPhongMaterial({
    color: 0x0a0a15,        // 深蓝黑色
    emissive: 0x050510,     // 微弱自发光
    shininess: 60,          // 光泽度
    specular: 0x111122,     // 高光色
    transparent: true,
    opacity: 0.95,
    side: THREE.DoubleSide
  });
  const floor = new THREE.Mesh(floorGeom, floorMat);
  floor.rotation.x = -Math.PI / 2;  // 水平放置
  floor.position.y = 0;
  floor.receiveShadow = true;
}
```

### 3.4 网格线实现
```javascript
_buildGrid() {
  const step = 0.5;  // 0.5 米间隔
  const gridMat = new THREE.LineBasicMaterial({
    color: 0x1a1a3a,
    transparent: true,
    opacity: 0.4
  });
  
  // X 方向线
  for (let z = -halfD; z <= halfD; z += step) {
    const positions = new Float32Array([-halfW, 0.005, z, halfW, 0.005, z]);
    // 创建 Line...
  }
  
  // Z 方向线
  for (let x = -halfW; x <= halfW; x += step) {
    const positions = new Float32Array([x, 0.005, -halfD, x, 0.005, halfD]);
    // 创建 Line...
  }
  
  // 中心线高亮
  const centerMat = new THREE.LineBasicMaterial({
    color: 0x2233aa,
    opacity: 0.25
  });
}
```

### 3.5 设备标记
发射器 (TX) 使用蓝色倒锥体，接收器 (RX) 使用绿色正锥体：
```javascript
// 发射器
const txGeom = new THREE.ConeGeometry(0.12, 0.25, 4);  // 4 边形锥体
const txMat = new THREE.MeshPhongMaterial({
  color: 0x0088ff,
  emissive: 0x003366,
  emissiveIntensity: 0.5
});
mesh.rotation.z = Math.PI;  // 倒置指向下方

// 点光源
const light = new THREE.PointLight(0x0066ff, 0.3, 4);
```

### 3.6 信号路径
使用虚线材质连接每对 TX-RX：
```javascript
const lineMat = new THREE.LineDashedMaterial({
  color: 0x1133aa,
  transparent: true,
  opacity: 0.15,
  dashSize: 0.15,
  gapSize: 0.1
});

// 3x3 = 9 条信号路径
for (const tx of this.accessPoints) {
  for (const rx of this.receivers) {
    const positions = new Float32Array([...tx.pos, ...rx.pos]);
    // 创建虚线...
  }
}
```

### 3.7 检测区域
每个区域包含：
- **外环**: RingGeometry，半透明边框
- **填充**: CircleGeometry，更透明的填充
- **标签**: CanvasTexture 创建的精灵标签

```javascript
_buildDetectionZones() {
  for (const zone of this.zones) {
    // 外环
    const circleGeom = new THREE.RingGeometry(zone.radius * 0.95, zone.radius, 48);
    const circleMat = new THREE.MeshBasicMaterial({
      color: zone.color,
      transparent: true,
      opacity: 0.12,
      side: THREE.DoubleSide,
      depthWrite: false
    });
    
    // 填充区域
    const fillGeom = new THREE.CircleGeometry(zone.radius * 0.95, 48);
    const fillMat = new THREE.MeshBasicMaterial({
      color: zone.color,
      transparent: true,
      opacity: 0.04
    });
  }
}
```

### 3.8 置信度热力图
```javascript
_buildConfidenceHeatmap() {
  const cols = 20, rows = 15;
  const cellW = this.roomWidth / cols;   // 0.4m
  const cellD = this.roomDepth / rows;   // 0.4m
  
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      const mat = new THREE.MeshBasicMaterial({
        color: 0x000000,
        transparent: true,
        opacity: 0,
        side: THREE.DoubleSide,
        depthWrite: false
      });
      const cell = new THREE.Mesh(cellGeom, mat);
      // 定位到网格位置...
    }
  }
}
```

热力图更新算法：
```javascript
updateConfidenceHeatmap(confidenceMap) {
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      const val = confidenceMap[r * cols + c];
      const cell = this._heatmapCells[r][c];
      
      if (val > 0.01) {
        // HSL: 蓝色(0.6) -> 红色(0)
        cell.material.color.setHSL(0.6 - val * 0.6, 1.0, 0.3 + val * 0.3);
        cell.material.opacity = val * 0.3;
      } else {
        cell.material.opacity = 0;
      }
    }
  }
}
```

### 3.9 动画效果
```javascript
update(delta, elapsed) {
  // AP 标记脉冲
  for (const mesh of this._apMeshes) {
    const pulse = 0.9 + Math.sin(elapsed * 2) * 0.1;
    mesh.scale.setScalar(pulse);
    mesh.material.emissiveIntensity = 0.3 + Math.sin(elapsed * 3) * 0.15;
  }
  
  // RX 标记脉冲（相位相反）
  for (const mesh of this._rxMeshes) {
    const pulse = 0.9 + Math.sin(elapsed * 2 + Math.PI) * 0.1;
    mesh.scale.setScalar(pulse);
  }
  
  // 信号路径透明度波动
  for (const line of this._signalLines) {
    line.material.opacity = 0.08 + Math.sin(elapsed * 1.5) * 0.05;
  }
}
```

### 3.10 标签创建
使用 Canvas 2D API 动态生成纹理：
```javascript
_createLabel(text, color) {
  const canvas = document.createElement('canvas');
  const ctx = canvas.getContext('2d');
  canvas.width = 128;
  canvas.height = 32;
  
  ctx.font = 'bold 14px monospace';
  ctx.fillStyle = '#' + new THREE.Color(color).getHexString();
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText(text, canvas.width / 2, canvas.height / 2);
  
  const texture = new THREE.CanvasTexture(canvas);
  const mat = new THREE.SpriteMaterial({
    map: texture,
    transparent: true,
    depthWrite: false
  });
  return new THREE.Sprite(mat);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
/home/sansha/Github/RuView/ui/components/environment.js
```

### 4.2 关键类和方法

| 方法 | 行号 | 用途 |
|------|------|------|
| `constructor` | 5-48 | 初始化场景和构建设施 |
| `_buildFloor` | 50-67 | 创建地板 |
| `_buildGrid` | 69-115 | 创建网格线 |
| `_buildWalls` | 117-182 | 创建墙壁和边界线 |
| `_buildAPMarkers` | 184-246 | 创建发射器标记 |
| `_buildSignalPaths` | 248-271 | 创建信号路径虚线 |
| `_buildDetectionZones` | 273-317 | 创建检测区域 |
| `_buildConfidenceHeatmap` | 319-354 | 创建热力图网格 |
| `_createLabel` | 356-375 | 创建文字标签 |
| `updateZoneOccupancy` | 377-390 | 更新区域占用状态 |
| `updateConfidenceHeatmap` | 392-416 | 更新热力图数据 |
| `generateDemoHeatmap` | 418-438 | 生成演示热力图 |
| `update` | 440-460 | 动画更新 |
| `dispose` | 466-475 | 清理资源 |

### 4.3 导出接口
```javascript
export class Environment { ... }
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 说明 |
|------|------|------|
| Three.js | 库 | 3D 渲染 |
| Browser APIs | 原生 | Canvas 2D |

### 5.2 Three.js 使用
| 类/对象 | 用途 |
|---------|------|
| `THREE.Group` | 环境根容器 |
| `THREE.Mesh` | 地板、墙壁、设备标记 |
| `THREE.PlaneGeometry` | 地板、墙壁、热力图单元 |
| `THREE.ConeGeometry` | 设备标记形状 |
| `THREE.RingGeometry` | 检测区域外环 |
| `THREE.CircleGeometry` | 检测区域填充 |
| `THREE.BufferGeometry` | 网格线和信号路径 |
| `THREE.Line` | 网格线 |
| `THREE.LineDashedMaterial` | 信号路径材质 |
| `THREE.MeshPhongMaterial` | 地板材质 |
| `THREE.MeshBasicMaterial` | 墙壁、标记材质 |
| `THREE.Sprite` | 文字标签 |
| `THREE.CanvasTexture` | 标签纹理 |
| `THREE.PointLight` | 设备发光效果 |
| `THREE.Color` | 颜色处理 |

### 5.3 输入数据格式

#### 区域占用数据
```javascript
{
  zone_1: 2,  // 区域内人数
  zone_2: 0,
  zone_3: 1
}
```

#### 热力图数据
```javascript
// 20x15 = 300 个值的数组或二维数组
[
  [0.1, 0.2, 0.3, ...],  // 第 0 行
  [0.2, 0.5, 0.4, ...],  // 第 1 行
  ...
]
// 或
[0.1, 0.2, 0.3, ..., 0.1]  // 300 个值的扁平数组
```

#### 人员位置（用于生成演示热力图）
```javascript
[
  { x: -1.5, z: 0.5, confidence: 0.8 },
  { x: 2.0, z: -1.0, confidence: 0.9 }
]
```

### 5.4 使用示例
```javascript
import { Environment } from './components/environment.js';

const env = new Environment(scene);

// 更新区域占用
env.updateZoneOccupancy({ zone_1: 2, zone_2: 0, zone_3: 1 });

// 更新热力图
env.updateConfidenceHeatmap(heatmapData);

// 每帧动画更新
env.update(delta, elapsedTime);

// 清理
env.dispose();
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 热力图网格过多 | 300 个 Mesh 影响性能 | 使用 InstancedMesh 或纹理热力图 |
| 材质泄漏 | 动态创建材质未清理 | dispose() 方法遍历清理 |
| 标签分辨率 | Canvas 纹理在低分辨率下模糊 | 提高 Canvas 尺寸或使用 SDF 字体 |
| 动画同步 | 多个正弦波动画可能不同步 | 使用统一的时间基准 |

### 6.2 边界条件

1. **无占用数据**: 区域显示默认透明度
2. **热力图为空**: 所有单元透明度为 0
3. **置信度为 0**: 热力图单元完全透明
4. **大量人员**: 热力图取最大置信度值

### 6.3 改进建议

#### 6.3.1 性能优化
- **InstancedMesh**: 热力图使用实例化渲染
- **纹理热力图**: 使用 Shader 在 GPU 上生成热力图
- **LOD 系统**: 远距离简化墙壁和网格
- **遮挡剔除**: 不渲染被遮挡的标记

#### 6.3.2 视觉效果
- **体积光**: 添加光束效果表示信号传播
- **粒子效果**: 添加数据包流动画
- **反射**: 添加地板反射效果
- **雾效**: 添加深度雾增强空间感

#### 6.3.3 功能增强
- **动态布局**: 支持从配置加载设备位置
- **交互标记**: 点击标记显示设备信息
- **路径高亮**: 鼠标悬停高亮相关信号路径
- **区域编辑**: 可视化编辑检测区域

#### 6.3.4 代码改进
- **配置化**: 房间尺寸、设备位置提取为配置
- **TypeScript**: 添加类型定义
- **单元测试**: 添加几何计算测试
- **主题系统**: 支持不同的配色方案

### 6.4 技术债务
1. 设备位置硬编码，无法动态配置
2. 热力图使用大量独立 Mesh，性能不佳
3. 标签使用 Canvas 生成，分辨率固定
4. 缺乏错误处理，Three.js 初始化失败无降级方案
5. 墙壁材质简单，缺乏真实感

### 6.5 设计改进
- 考虑使用 ECS (Entity Component System) 架构
- 添加后处理效果 (Bloom, SSAO)
- 支持 HDR 渲染
- 添加环境贴图增强反射
