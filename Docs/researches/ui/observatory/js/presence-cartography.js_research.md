# presence-cartography.js 研究文档

## 1. 场景与职责

`presence-cartography.js` 是 RuView Observatory 3D 可视化系统的存在感热力图模块（Module C - "Presence Cartography"），负责将 WiFi 信号场数据可视化为 3D 体素（voxel）热力图。该模块使用 InstancedMesh 技术高效渲染大量立方体，展示空间中的信号强度分布和人员位置。

**核心职责：**
- 将 20x20 信号场数据映射为 3D 体素网格
- 使用 InstancedMesh 高效渲染 1600 个立方体（20x4x20）
- 根据信号强度动态调整体素大小和颜色
- 显示人员位置的光源指示
- 提供垂直分层的热力图效果

## 2. 功能点目的

### 2.1 信号场可视化
- **目的**：将抽象的 WiFi 信号强度转换为直观的空间热力图
- **实现**：地面 20x20 网格，每个单元格信号强度映射为垂直柱体
- **效果**：高信号区域显示为高耸的"山峰"

### 2.2 多层热力图
- **目的**：展示信号在垂直方向的分布
- **实现**：4 层垂直分层，每层信号强度递减
- **效果**：创建立体热力图，增强空间感知

### 2.3 人员位置指示
- **目的**：标记检测到的人员在空间中的位置
- **实现**：橙色点光源跟随人员位置
- **效果**：热力图上的"热点"指示人员存在

### 2.4 性能优化
- **目的**：支持实时更新大量几何体
- **实现**：InstancedMesh + DynamicDrawUsage
- **效果**：高效更新 1600 个实例的矩阵和颜色

## 3. 具体技术实现

### 3.1 网格配置

```javascript
const GRID_X = 20;      // X 方向网格数
const GRID_Y = 4;       // Y 方向层数（垂直）
const GRID_Z = 20;      // Z 方向网格数
const TOTAL_VOXELS = GRID_X * GRID_Y * GRID_Z;  // 1600
const VOXEL_SIZE = 0.22;  // 体素基础大小
```

### 3.2 InstancedMesh 初始化

```javascript
constructor(scene, panelGroup) {
  // 立方体几何体
  const cubeGeo = new THREE.BoxGeometry(VOXEL_SIZE, VOXEL_SIZE, VOXEL_SIZE);
  
  // 基础材质（白色，通过 instanceColor 着色）
  const cubeMat = new THREE.MeshBasicMaterial({
    color: 0xffffff,
    transparent: true,
    opacity: 1,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
  });
  
  // 创建 InstancedMesh
  this._mesh = new THREE.InstancedMesh(cubeGeo, cubeMat, TOTAL_VOXELS);
  this._mesh.instanceMatrix.setUsage(THREE.DynamicDrawUsage);
  
  // 颜色属性
  this._colors = new Float32Array(TOTAL_VOXELS * 3);
  this._mesh.instanceColor = new THREE.InstancedBufferAttribute(this._colors, 3);
  
  // 初始化位置
  const dummy = new THREE.Object3D();
  const halfX = (GRID_X * VOXEL_SIZE * 1.1) / 2;
  const halfZ = (GRID_Z * VOXEL_SIZE * 1.1) / 2;
  
  for (let y = 0; y < GRID_Y; y++) {
    for (let z = 0; z < GRID_Z; z++) {
      for (let x = 0; x < GRID_X; x++) {
        const idx = y * GRID_Z * GRID_X + z * GRID_X + x;
        dummy.position.set(
          x * VOXEL_SIZE * 1.1 - halfX,
          y * VOXEL_SIZE * 1.1,
          z * VOXEL_SIZE * 1.1 - halfZ
        );
        dummy.scale.set(0.01, 0.01, 0.01);  // 初始不可见
        dummy.updateMatrix();
        this._mesh.setMatrixAt(idx, dummy.matrix);
        
        // 初始颜色
        this._colors[idx * 3] = 0;
        this._colors[idx * 3 + 1] = 0.2;
        this._colors[idx * 3 + 2] = 0.4;
      }
    }
  }
}
```

### 3.3 热力图更新

```javascript
update(dt, elapsed, data) {
  const field = data?.signal_field?.values;  // 20x20 = 400 个值
  const persons = data?.persons || [];
  
  if (field && field.length >= GRID_X * GRID_Z) {
    for (let y = 0; y < GRID_Y; y++) {
      for (let z = 0; z < GRID_Z; z++) {
        for (let x = 0; x < GRID_X; x++) {
          const idx = y * GRID_Z * GRID_X + z * GRID_X + x;
          const fieldIdx = z * GRID_X + x;
          const val = field[fieldIdx] || 0;
          
          // 垂直衰减：底层完整，上层递减
          const layerFactor = Math.max(0, 1 - y / GRID_Y);
          const v = val * layerFactor;
          
          // 缩放：信号值越大，体素越大
          const s = v > 0.05 ? 0.3 + v * 0.7 : 0.01;
          dummy.position.set(...);
          dummy.scale.set(s, s, s);
          dummy.updateMatrix();
          this._mesh.setMatrixAt(idx, dummy.matrix);
          
          // 颜色映射
          this._setVoxelColor(idx, v);
        }
      }
    }
    this._mesh.instanceMatrix.needsUpdate = true;
    this._mesh.instanceColor.needsUpdate = true;
  }
}
```

### 3.4 颜色映射算法

```javascript
_setVoxelColor(idx, v) {
  let r, g, b;
  if (v < 0.3) {
    // 低信号：深蓝
    const t = v / 0.3;
    r = 0.02;
    g = 0.06 + t * 0.6;
    b = 0.2 + t * 0.6;
  } else if (v < 0.6) {
    // 中信号：青色过渡
    const t = (v - 0.3) / 0.3;
    r = t * 0.8;
    g = 0.66 + t * 0.2;
    b = 0.8 - t * 0.5;
  } else {
    // 高信号：琥珀色
    const t = (v - 0.6) / 0.4;
    r = 0.8 + t * 0.2;
    g = 0.86 - t * 0.5;
    b = 0.3 - t * 0.3;
  }
  this._colors[idx * 3] = r;
  this._colors[idx * 3 + 1] = g;
  this._colors[idx * 3 + 2] = b;
}
```

**颜色渐变：**
- v=0: RGB(0.02, 0.06, 0.2) - 深蓝
- v=0.3: RGB(0.02, 0.66, 0.8) - 青色
- v=0.6: RGB(0.8, 0.86, 0.3) - 琥珀色
- v=1: RGB(1.0, 0.36, 0.0) - 橙红

### 3.5 人员光源

```javascript
// 初始化：最多 4 个光源
this._personLights = [];
for (let i = 0; i < 4; i++) {
  const light = new THREE.PointLight(0xff8800, 0, 3);
  this.group.add(light);
  this._personLights.push(light);
}

// 更新
for (let i = 0; i < this._personLights.length; i++) {
  const light = this._personLights[i];
  if (i < persons.length) {
    const p = persons[i].position || [0, 0, 0];
    light.position.set(p[0] * 2, 1.5, p[2] * 2);
    light.intensity = 1.5 + Math.sin(elapsed * 3 + i) * 0.5;  // 呼吸效果
    light.color.setHex(0xff8800);
  } else {
    light.intensity = 0;
  }
}
```

### 3.6 房间线框

```javascript
const roomW = GRID_X * VOXEL_SIZE * 1.1;
const roomH = GRID_Y * VOXEL_SIZE * 1.1;
const roomD = GRID_Z * VOXEL_SIZE * 1.1;
const boxGeo = new THREE.BoxGeometry(roomW, roomH, roomD);
const edges = new THREE.EdgesGeometry(boxGeo);
const lineMat = new THREE.LineBasicMaterial({
  color: 0x00d4ff,
  transparent: true,
  opacity: 0.15,
});
const wireframe = new THREE.LineSegments(edges, lineMat);
wireframe.position.y = roomH / 2;
this.group.add(wireframe);
```

### 3.7 质量级别

```javascript
setQuality(level) {
  // level 0 = 仅显示底层
  // level 1 = 显示两层
  // level 2 = 显示全部四层
  this._mesh.count = level === 0
    ? GRID_X * GRID_Z
    : level === 1
      ? GRID_X * GRID_Z * 2
      : TOTAL_VOXELS;
}
```

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
ui/observatory/js/presence-cartography.js
```

### 4.2 导出接口
```javascript
const GRID_X = 20;
const GRID_Y = 4;
const GRID_Z = 20;
const TOTAL_VOXELS = GRID_X * GRID_Y * GRID_Z;
const VOXEL_SIZE = 0.22;

export class PresenceCartography {
  constructor(scene, panelGroup)
  update(dt, elapsed, data)     // 更新热力图
  setQuality(level)             // 设置质量级别 (0-2)
  dispose()                     // 释放资源
}
```

### 4.3 调用方
当前代码库中未找到直接导入 `PresenceCartography` 的调用方，但根据其设计意图，该模块预期被以下模块使用：
- 主场景类（预期集成到 `main.js` 或独立面板场景）
- 作为全息面板（`holographic-panel.js`）的内容

**预期调用方式：**
```javascript
import { PresenceCartography } from './presence-cartography.js';
import { HolographicPanel } from './holographic-panel.js';

// 创建面板
const panel = new HolographicPanel({
  position: [-3, 2, 0],
  width: 5,
  height: 5,
  title: 'PRESENCE CARTOGRAPHY',
  color: 0x00d4ff
});
scene.add(panel.group);

// 创建热力图
const cartography = new PresenceCartography(scene, panel.group);

// 动画循环
const clock = new THREE.Clock();
function animate() {
  requestAnimationFrame(animate);
  const elapsed = clock.getElapsedTime();
  cartography.update(0.016, elapsed, sensingData);
  panel.lookAt(camera.position);
}
```

### 4.4 依赖关系
**导入依赖：**
- `three` - Three.js 核心库

**被依赖：**
- 无直接调用方（预期被主场景或面板系统使用）

## 5. 依赖与外部交互

### 5.1 Three.js 依赖
- `THREE.Group` - 容器组
- `THREE.BoxGeometry` - 体素几何体
- `THREE.MeshBasicMaterial` - 体素材质
- `THREE.InstancedMesh` - 实例化网格
- `THREE.InstancedBufferAttribute` - 实例颜色属性
- `THREE.DynamicDrawUsage` - 动态更新标记
- `THREE.Object3D` - 变换辅助对象
- `THREE.LineSegments` / `THREE.EdgesGeometry` - 线框
- `THREE.LineBasicMaterial` - 线框材质
- `THREE.PointLight` - 人员位置光源

### 5.2 构造函数参数
```javascript
/**
 * @param {THREE.Scene} scene - Three.js 场景
 * @param {THREE.Group} [panelGroup] - 可选的面板容器组
 */
constructor(scene, panelGroup) {
  this.group = new THREE.Group();
  if (panelGroup) panelGroup.add(this.group);
  else scene.add(this.group);
  // ...
}
```

### 5.3 数据格式

**update 方法期望的数据结构：**
```javascript
{
  signal_field: {
    grid_size: [20, 1, 20],
    values: Float32Array(400)  // 20x20 信号强度值，范围 0-1
  },
  persons: [
    { position: [x, y, z], ... },
    // 最多 4 人
  ]
}
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

1. **性能瓶颈**
   - 问题：每帧更新 1600 个实例的矩阵和颜色
   - 影响：在低端设备上可能成为瓶颈
   - 建议：
     - 降低更新频率（每 2-3 帧更新一次）
     - 只更新变化的体素
     - 使用 Compute Shader 进行 GPU 端计算

2. **内存使用**
   - 问题：1600 * 3 * 4 字节颜色数据 + 实例化开销
   - 建议：如果信号场变化缓慢，使用纹理存储颜色

3. **数据缺失处理**
   - 问题：`field.values` 长度不足 400 时行为未定义
   - 当前处理：`if (field && field.length >= GRID_X * GRID_Z)`
   - 建议：添加数据补全或降级显示

4. **Z-fighting**
   - 问题：相邻体素边缘可能产生闪烁
   - 建议：添加微小间隙或使用深度偏移

### 6.2 边界条件

1. **信号值范围**
   - 输入：0-1（超出范围会被截断）
   - 输出：体素大小 0.01-1.0

2. **人员数量**
   - 最大支持：4 人
   - 超出部分：光源不显示

3. **网格索引**
   - 索引计算：`y * GRID_Z * GRID_X + z * GRID_X + x`
   - 确保 x, y, z 在有效范围内

4. **颜色精度**
   - 使用 Float32Array 存储颜色
   - 范围：0-1（线性颜色空间）

### 6.3 改进建议

1. **性能优化**
   ```javascript
   // 建议：使用纹理存储信号场
   update(dt, elapsed, data) {
     if (this._lastField === data.signal_field.values) return;
     this._signalTexture.needsUpdate = true;
   }
   
   // Shader 中读取纹理
   uniform sampler2D uSignalField;
   ```

2. **视觉效果增强**
   ```javascript
   // 建议：添加体素发光效果
   const cubeMat = new THREE.MeshStandardMaterial({
     emissive: 0xffffff,
     emissiveIntensity: 0.5,
   });
   
   // 根据信号强度设置发光颜色
   this._colors[idx * 3 + 0] = r * (1 + v);
   ```

3. **交互增强**
   ```javascript
   // 建议：添加鼠标悬停显示信号值
   raycast(mousePosition) {
     // 返回悬停的体素索引和信号值
   }
   ```

4. **更多可视化模式**
   - 等高线模式：显示等信号强度线
   - 峰值标记：标记局部最大值
   - 历史轨迹：显示信号变化轨迹

5. **代码质量**
   - 添加 TypeScript 类型定义
   - 添加单元测试
   - 提取常量到配置对象
   ```javascript
   const CONFIG = {
     GRID: { X: 20, Y: 4, Z: 20 },
     VOXEL_SIZE: 0.22,
     COLOR_SCALE: {
       low: new THREE.Color(0x020a33),
       mid: new THREE.Color(0xccddcc),
       high: new THREE.Color(0xff5c00),
     },
   };
   ```

### 6.4 集成建议

该模块设计为可嵌入全息面板使用，建议集成方式：

```javascript
// 在 main.js 或面板管理器中
import { PresenceCartography } from './presence-cartography.js';
import { HolographicPanel } from './holographic-panel.js';

class Observatory {
  _buildPanels() {
    // 存在感热力图面板
    this._presencePanel = new HolographicPanel({
      position: [-4, 2, 0],
      width: 5,
      height: 5,
      title: 'PRESENCE',
      color: 0x00d4ff
    });
    this._scene.add(this._presencePanel.group);
    
    this._presenceCartography = new PresenceCartography(
      this._scene, 
      this._presencePanel.group
    );
  }
  
  _animate() {
    // ...
    this._presenceCartography.update(dt, elapsed, this._currentData);
    this._presencePanel.lookAt(this._camera.position);
    // ...
  }
}
```

### 6.5 数据流建议

确保后端数据包含 `signal_field` 字段：

```javascript
// 后端数据格式
{
  type: 'sensing_update',
  signal_field: {
    grid_size: [20, 1, 20],
    values: new Float32Array(400).map((_, i) => {
      // 示例：生成高斯分布信号场
      const x = i % 20;
      const z = Math.floor(i / 20);
      const dx = x - 10;
      const dz = z - 10;
      return Math.exp(-(dx*dx + dz*dz) / 20);
    }),
  },
  persons: [
    { position: [2, 0, 1], ... }
  ]
}
```
