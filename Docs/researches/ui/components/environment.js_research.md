# environment.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
Environment 是 WiFi-DensePose 3D 可视化系统的**场景环境构建模块**，负责创建虚拟的室内空间环境，包括地面网格、WiFi 设备标记、检测区域和信号热力图等可视化元素。

### 1.2 核心职责
- **房间环境构建**: 创建地板、网格、墙壁等基础环境
- **WiFi 设备可视化**: 显示 AP (发射器) 和 RX (接收器) 的位置和状态
- **检测区域标记**: 可视化划分不同的检测区域
- **置信度热力图**: 实时显示空间中的检测置信度分布
- **环境动画**: AP/RX 标记的脉冲动画效果

### 1.3 在系统架构中的位置
```
┌─────────────────────────────────────────────────────────────┐
│                WiFi DensePose 3D Visualization              │
├─────────────────────────────────────────────────────────────┤
│  viz.html                                                   │
│       └── Scene (scene.js)                                  │
│               ├── Environment (本模块)                      │
│               │       ├── Floor (地板)                      │
│               │       ├── Grid (网格)                       │
│               │       ├── Walls (墙壁)                      │
│               │       ├── AP/RX Markers (设备标记)          │
│               │       ├── Signal Paths (信号路径)           │
│               │       ├── Detection Zones (检测区域)        │
│               │       └── Confidence Heatmap (热力图)       │
│               ├── BodyModelManager (人体模型)               │
│               └── SignalVisualization (信号可视化)          │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 调用方
- **viz.html**: 主可视化页面，创建 Environment 实例
- **mainUpdate()**: 每帧调用 `update()` 更新动画

---

## 2. 功能点目的

### 2.1 房间环境组件
| 组件 | 几何体 | 材质 | 用途 |
|------|--------|------|------|
| 地板 | PlaneGeometry | MeshPhongMaterial (反光) | 提供空间参考面 |
| 网格 | BufferGeometry (Lines) | LineBasicMaterial | 空间坐标参考 |
| 墙壁 | PlaneGeometry | MeshBasicMaterial (透明) | 定义房间边界 |
| 墙边线 | BufferGeometry (Lines) | LineBasicMaterial | 边界强调 |

### 2.2 WiFi 设备布局
```
房间俯视图 (8m x 6m):

    [-3.5, 2.5]  [0, 2.5]  [3.5, 2.5]   ← TX1, TX2, TX3 (发射器，后墙)
         ▲          ▲          ▲
         │          │          │
    ┌────┴──────────┴──────────┴────┐
    │                                │
    │      Zone 1   Zone 2   Zone 3  │
    │      [-2,0]   [0,0]    [2,0]   │
    │         ○        ○        ○     │  ← 检测区域中心
    │                                │
    └────┬──────────┬──────────┬────┘
         │          │          │
         ▼          ▼          ▼
    [-3.5, 2.5]  [0, 2.5]  [3.5, 2.5]   ← RX1, RX2, RX3 (接收器，前墙)
```

### 2.3 检测区域
| 区域 | 中心位置 | 半径 | 颜色 | 用途 |
|------|----------|------|------|------|
| Zone 1 | [-2, 0, 0] | 2m | 蓝色 | 左区域检测 |
| Zone 2 | [0, 0, 0] | 2m | 绿色 | 中央区域检测 |
| Zone 3 | [2, 0, 0] | 2m | 橙色 | 右区域检测 |

### 2.4 热力图系统
- **网格尺寸**: 20 x 15 单元格
- **覆盖范围**: 8m x 6m 房间
- **单元格大小**: 0.4m x 0.4m
- **颜色映射**: 蓝色(低置信度) → 绿色(中) → 红色(高)

---

## 3. 具体技术实现

### 3.1 类结构
```javascript
export class Environment {
  constructor(scene)              // 初始化，构建所有环境元素
  
  // 构建方法
  _buildFloor()                   // 创建反光地板
  _buildGrid()                    // 创建地面网格
  _buildWalls()                   // 创建透明墙壁
  _buildAPMarkers()               // 创建 AP/RX 标记
  _buildSignalPaths()             // 创建信号路径虚线
  _buildDetectionZones()          // 创建检测区域
  _buildConfidenceHeatmap()       // 创建热力图网格
  _createLabel(text, color)       // 创建文字标签
  
  // 更新方法
  updateZoneOccupancy(occupancy)  // 更新区域占用状态
  updateConfidenceHeatmap(data)   // 更新热力图数据
  update(delta, elapsed)          // 更新动画
  
  dispose()                       // 清理资源
}
```

### 3.2 房间参数
```javascript
// 房间尺寸（米）
this.roomWidth = 8;     // X 轴范围: -4 ~ +4
this.roomDepth = 6;     // Z 轴范围: -3 ~ +3
this.roomHeight = 3;    // Y 轴范围: 0 ~ 3

// AP (发射器) 位置 - 后墙
this.accessPoints = [
  { id: 'TX1', pos: [-3.5, 2.5, -2.8], type: 'transmitter' },
  { id: 'TX2', pos: [0, 2.5, -2.8], type: 'transmitter' },
  { id: 'TX3', pos: [3.5, 2.5, -2.8], type: 'transmitter' }
];

// RX (接收器) 位置 - 前墙
this.receivers = [
  { id: 'RX1', pos: [-3.5, 2.5, 2.8], type: 'receiver' },
  { id: 'RX2', pos: [0, 2.5, 2.8], type: 'receiver' },
  { id: 'RX3', pos: [3.5, 2.5, 2.8], type: 'receiver' }
];

// 检测区域
this.zones = [
  { id: 'zone_1', center: [-2, 0, 0], radius: 2, color: 0x0066ff, label: 'Zone 1' },
  { id: 'zone_2', center: [0, 0, 0], radius: 2, color: 0x00cc66, label: 'Zone 2' },
  { id: 'zone_3', center: [2, 0, 0], radius: 2, color: 0xff6600, label: 'Zone 3' }
];
```

### 3.3 关键算法

#### 3.3.1 网格生成
```javascript
_buildGrid() {
  const halfW = this.roomWidth / 2;   // 4
  const halfD = this.roomDepth / 2;   // 3
  const step = 0.5;                    // 网格间距
  
  // X 方向线（沿 Z 轴）
  for (let z = -halfD; z <= halfD; z += step) {
    const positions = new Float32Array([
      -halfW, 0.005, z,   // 起点
      halfW, 0.005, z     // 终点
    ]);
    // 创建 Line 并添加到场景
  }
  
  // Z 方向线（沿 X 轴）
  for (let x = -halfW; x <= halfW; x += step) {
    const positions = new Float32Array([
      x, 0.005, -halfD,   // 起点
      x, 0.005, halfD     // 终点
    ]);
    // 创建 Line 并添加到场景
  }
}
```

#### 3.3.2 信号路径虚线
```javascript
_buildSignalPaths() {
  const lineMat = new THREE.LineDashedMaterial({
    color: 0x1133aa,      // 深蓝色
    transparent: true,
    opacity: 0.15,
    dashSize: 0.15,       // 虚线段长度
    gapSize: 0.1,         // 间隙长度
    linewidth: 1
  });
  
  // 为每对 TX-RX 创建连线（3x3 = 9 条）
  for (const tx of this.accessPoints) {
    for (const rx of this.receivers) {
      const positions = new Float32Array([...tx.pos, ...rx.pos]);
      const geom = new THREE.BufferGeometry();
      geom.setAttribute('position', new THREE.BufferAttribute(positions, 3));
      
      const line = new THREE.Line(geom, lineMat.clone());
      line.computeLineDistances();  // 必须调用以显示虚线
      this.group.add(line);
    }
  }
}
```

#### 3.3.3 热力图生成（静态方法）
```javascript
static generateDemoHeatmap(personPositions, cols, rows, roomWidth, roomDepth) {
  const map = new Float32Array(cols * rows);
  const cellW = roomWidth / cols;
  const cellD = roomDepth / rows;
  
  for (const pos of personPositions) {
    for (let r = 0; r < rows; r++) {
      for (let c = 0; c < cols; c++) {
        // 计算单元格中心世界坐标
        const cx = (c + 0.5) * cellW - roomWidth / 2;
        const cz = (r + 0.5) * cellD - roomDepth / 2;
        
        // 计算与人物的距离
        const dx = cx - (pos.x || 0);
        const dz = cz - (pos.z || 0);
        const dist = Math.sqrt(dx * dx + dz * dz);
        
        // 高斯衰减：距离越近置信度越高
        const conf = Math.exp(-dist * dist * 0.5) * (pos.confidence || 0.8);
        
        // 取最大值（多个人物时）
        map[r * cols + c] = Math.max(map[r * cols + c], conf);
      }
    }
  }
  return map;
}
```

#### 3.3.4 热力图颜色映射
```javascript
updateConfidenceHeatmap(confidenceMap) {
  const rows = this._heatmapCells.length;
  const cols = this._heatmapCells[0]?.length || 0;
  
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      const idx = r * cols + c;
      const val = confidenceMap[idx] || 0;
      const cell = this._heatmapCells[r][c];
      
      if (val > 0.01) {
        // HSL 颜色映射：
        // 蓝色(低): hue = 0.6 (216°)
        // 绿色(中): hue = 0.3 (108°)
        // 红色(高): hue = 0.0 (0°)
        cell.material.color.setHSL(0.6 - val * 0.6, 1.0, 0.3 + val * 0.3);
        cell.material.opacity = val * 0.3;
      } else {
        cell.material.opacity = 0;  // 完全透明
      }
    }
  }
}
```

#### 3.3.5 动画更新
```javascript
update(delta, elapsed) {
  // AP 标记脉冲动画
  for (const mesh of this._apMeshes) {
    const pulse = 0.9 + Math.sin(elapsed * 2) * 0.1;  // 0.8 ~ 1.0
    mesh.scale.setScalar(pulse);
    mesh.material.emissiveIntensity = 0.3 + Math.sin(elapsed * 3) * 0.15;
  }
  
  // RX 标记脉冲动画（相位差 π）
  for (const mesh of this._rxMeshes) {
    const pulse = 0.9 + Math.sin(elapsed * 2 + Math.PI) * 0.1;
    mesh.scale.setScalar(pulse);
    mesh.material.emissiveIntensity = 0.3 + Math.sin(elapsed * 3 + Math.PI) * 0.15;
  }
  
  // 信号路径透明度动画
  for (const line of this._signalLines) {
    line.material.opacity = 0.08 + Math.sin(elapsed * 1.5) * 0.05;
  }
}
```

### 3.4 文字标签生成
```javascript
_createLabel(text, color) {
  // 创建离屏 Canvas
  const canvas = document.createElement('canvas');
  canvas.width = 128;
  canvas.height = 32;
  
  const ctx = canvas.getContext('2d');
  ctx.font = 'bold 14px monospace';
  ctx.fillStyle = '#' + new THREE.Color(color).getHexString();
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText(text, 64, 16);
  
  // 创建纹理和精灵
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

### 4.1 文件依赖图
```
environment.js
├── THREE (全局对象)
│   ├── Group
│   ├── Mesh
│   ├── PlaneGeometry
│   ├── RingGeometry
│   ├── CircleGeometry
│   ├── ConeGeometry
│   ├── BufferGeometry
│   ├── Line
│   ├── LineSegments
│   ├── Sprite
│   ├── MeshPhongMaterial
│   ├── MeshBasicMaterial
│   ├── LineBasicMaterial
│   ├── LineDashedMaterial
│   ├── SpriteMaterial
│   ├── CanvasTexture
│   ├── PointLight
│   └── Color
└── viz.html (调用方)
```

### 4.2 关键代码位置

| 功能 | 行号 | 代码片段 |
|------|------|----------|
| 构造函数 | 5-48 | `constructor(scene)` |
| 地板创建 | 50-67 | `_buildFloor()` |
| 网格创建 | 69-115 | `_buildGrid()` |
| 墙壁创建 | 117-182 | `_buildWalls()` |
| 设备标记 | 184-246 | `_buildAPMarkers()` |
| 信号路径 | 248-271 | `_buildSignalPaths()` |
| 检测区域 | 273-317 | `_buildDetectionZones()` |
| 热力图 | 319-354 | `_buildConfidenceHeatmap()` |
| 标签创建 | 356-375 | `_createLabel()` |
| 区域更新 | 377-390 | `updateZoneOccupancy()` |
| 热力图更新 | 392-416 | `updateConfidenceHeatmap()` |
| 动画更新 | 418-460 | `update(delta, elapsed)` |
| 静态热力图 | 419-438 | `generateDemoHeatmap()` |

### 4.3 调用链
```
viz.html
    │
    ├── import { Environment } from './components/environment.js'
    │
    └── init()
            │
            ├── state.environment = new Environment(state.scene.getScene())
            │
            └── mainUpdate(delta, elapsed)
                    │
                    ├── state.environment.updateZoneOccupancy(vizData.zoneOccupancy)
                    │
                    ├── const heatmap = state.dataProcessor.generateConfidenceHeatmap(...)
                    │   state.environment.updateConfidenceHeatmap(heatmap)
                    │
                    └── state.environment.update(delta, elapsed)  // 动画
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 用途 |
|------|------|------|
| Three.js | CDN | 3D 渲染 |
| Canvas 2D API | 浏览器原生 | 生成文字纹理 |

### 5.2 输入数据格式

#### 区域占用数据
```javascript
{
  zone_1: 2,   // Zone 1 有 2 人
  zone_2: 1,   // Zone 2 有 1 人
  zone_3: 0    // Zone 3 无人
}
```

#### 热力图数据
```javascript
// 方式 1: 一维数组 (行优先)
Float32Array[20 * 15]  // 300 个值，范围 [0, 1]

// 方式 2: 二维数组
Array[15][20]  // 15 行 x 20 列
```

### 5.3 数据流
```
┌─────────────────────────────────────────────────────────────┐
│                    Data Sources                             │
│  ┌────────────────┐  ┌────────────────┐                     │
│  │ DataProcessor  │  │   Demo Data    │                     │
│  │                │  │   Generator    │                     │
│  │ - zoneOccupancy│  │                │                     │
│  │ - generateConfidenceHeatmap()      │                     │
│  └───────┬────────┘  └───────┬────────┘                     │
└──────────┼──────────────────┼───────────────────────────────┘
           │                  │
           ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│                    mainUpdate()                             │
│              (viz.html, 每帧调用)                           │
└─────────────────────────┬───────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │ updateZone │  │ updateConf │  │   update   │
   │ Occupancy  │  │  Heatmap   │  │  (animate) │
   └────────────┘  └────────────┘  └────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存管理
```javascript
// dispose() 实现
dispose() {
  this.group.traverse((child) => {
    if (child.geometry) child.geometry.dispose();
    if (child.material) {
      if (child.material.map) child.material.map.dispose();  // 纹理
      child.material.dispose();
    }
  });
  this.scene.remove(this.group);
}

// 风险：BufferGeometry 的 attributes 可能未完全释放
// 建议：显式清理
if (child.geometry.attributes) {
  Object.values(child.geometry.attributes).forEach(attr => {
    if (attr.array) attr.array = null;
  });
}
```

#### 6.1.2 热力图性能
- **问题**: 300 个单元格每帧更新材质
- **影响**: 高频更新时可能影响性能
- **建议**: 使用 InstancedMesh 或 ShaderMaterial 批量渲染

#### 6.1.3 Canvas 纹理泄漏
- **问题**: `_createLabel` 创建的 Canvas 未清理
- **建议**: 
```javascript
_createLabel(text, color) {
  // ... 创建 canvas 和纹理
  const texture = new THREE.CanvasTexture(canvas);
  
  // 标记 canvas 可被垃圾回收
  canvas.width = 0;
  canvas.height = 0;
  
  return sprite;
}
```

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 热力图数据长度不匹配 | 静默处理 | 可能显示不完整 |
| 区域 ID 不存在 | 无效果 | 无错误提示 |
| 负置信度值 | 颜色异常 | 显示错误颜色 |
| 大量区域 (>10) | 硬编码限制 | 只显示前 3 个 |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **动态设备配置**: 从后端获取 AP/RX 位置
   ```javascript
   async loadDeviceConfig() {
     const config = await api.get('/api/v1/devices');
     this.accessPoints = config.transmitters;
     this.receivers = config.receivers;
     this.rebuild();
   }
   ```

2. **3D 热力图**: 添加高度维度的热力图
   ```javascript
   // 创建立方体网格替代平面
   this._heatmapCubes = createVoxelGrid(20, 10, 15);
   ```

3. **区域编辑器**: 可视化编辑检测区域
   ```javascript
   // 允许拖拽调整区域位置和大小
   enableZoneEditing() {
     // 使用 TransformControls
   }
   ```

4. **信号强度可视化**: 实时显示 CSI 信号强度
   ```javascript
   updateSignalStrength(txId, rxId, strength) {
     // 更新对应连线的颜色和粗细
   }
   ```

#### 6.3.2 性能优化
1. **LOD 系统**: 远距离简化网格
   ```javascript
   // 根据相机距离切换网格密度
   if (distance > 10) useLowResGrid();
   ```

2. **材质合并**: 相同材质的网格合并
   ```javascript
   // 使用 THREE.InstancedMesh
   this.gridLines = new THREE.InstancedMesh(geometry, material, count);
   ```

3. **纹理图集**: 合并所有标签纹理
   ```javascript
   // 使用 TextureAtlas 减少 draw call
   ```

#### 6.3.3 代码质量
1. **配置化**: 提取硬编码参数
   ```javascript
   const CONFIG = {
     ROOM: { width: 8, depth: 6, height: 3 },
     GRID: { step: 0.5, color: 0x1a1a3a },
     HEATMAP: { cols: 20, rows: 15 },
     // ...
   };
   ```

2. **TypeScript 迁移**
   ```typescript
   interface Zone {
     id: string;
     center: [number, number, number];
     radius: number;
     color: number;
     label: string;
   }
   ```

3. **单元测试**
   ```javascript
   test('generateDemoHeatmap creates correct size array', () => {
     const map = Environment.generateDemoHeatmap([], 20, 15, 8, 6);
     expect(map.length).toBe(300);
   });
   ```

### 6.4 相关文档
- **ui/README.md**: UI 组件概述
- **ui/viz.html**: 主可视化页面

---

## 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | 476 行 |
| 方法数 | 12 个 |
| Three.js 对象类型 | 15+ 种 |
| 硬编码配置 | 房间尺寸、设备位置、区域定义 |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
