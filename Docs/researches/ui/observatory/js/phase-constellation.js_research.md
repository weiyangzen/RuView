# phase-constellation.js 研究文档

## 1. 场景与职责

`phase-constellation.js` 是 RuView Observatory 3D 可视化系统的信号分析可视化模块（Module D - "The Phase Constellation"），负责将 WiFi CSI（Channel State Information）的 I/Q（In-phase/Quadrature）数据可视化为 3D 星座图。该模块提供了子载波相位和幅度的直观展示，帮助理解信号质量和多径效应。

**核心职责：**
- 将 64 个子载波的 I/Q 数据映射为 3D 空间中的点
- 显示相邻子载波之间的相位关系（星座连线）
- 提供历史帧的"幽灵"层显示，展示信号变化轨迹
- 根据信号方差动态调整点的颜色
- 实现缓慢旋转的时间演进视图

## 2. 功能点目的

### 2.1 I/Q 星座可视化
将复杂的射频信号转换为直观的星图：
- **I 轴（水平）**：同相分量
- **Q 轴（垂直）**：正交分量
- **点大小**：反映信号幅度
- **点颜色**：反映子载波方差（蓝色=低方差，琥珀色=高方差）

### 2.2 历史轨迹显示
- **幽灵层**：显示前一帧的 I/Q 位置
- **透明度渐变**：当前帧清晰，历史帧半透明
- **运动感知**：帮助观察信号的稳定性和变化趋势

### 2.3 星座连线
- **相邻连接**：连接相邻子载波形成星座线
- **环绕连接**：首尾相连形成闭合环路
- **透明度控制**：连线使用低透明度避免视觉混乱

### 2.4 时间演进
- **Y 轴旋转**：整个星座图缓慢旋转
- **3D 深度感知**：增强空间理解
- **动态视角**：从不同角度观察信号特征

## 3. 具体技术实现

### 3.1 数据映射

**输入数据结构：**
```javascript
{
  _observatory: {
    subcarrier_iq: [
      { i: number, q: number },  // 64 个子载波
      ...
    ],
    per_subcarrier_variance: Float32Array(64)
  },
  nodes: [{
    amplitude: Float32Array(64)  // 子载波幅度
  }]
}
```

**坐标映射：**
```javascript
const iVal = (iq[s]?.i || 0) * 4;  // 缩放因子 4 增强可见性
const qVal = (iq[s]?.q || 0) * 4;

this._positions[i3] = iVal;      // X = I
this._positions[i3 + 1] = qVal;  // Y = Q
this._positions[i3 + 2] = 0;     // Z = 0（平面）
```

### 3.2 颜色编码

**方差到颜色的映射：**
```javascript
const v = variance ? Math.min(1, (variance[s] || 0) * 2) : 0;
this._colors[i3] = v * 1.0;              // R: 0 -> 1 (蓝 -> 红)
this._colors[i3 + 1] = 0.5 + v * 0.3;   // G: 0.5 -> 0.8
this._colors[i3 + 2] = 1.0 - v * 0.7;   // B: 1.0 -> 0.3
```

**颜色渐变：**
- 低方差 (v=0)：RGB(0, 0.5, 1.0) - 蓝色（稳定信号）
- 中方差 (v=0.5)：RGB(0.5, 0.65, 0.65) - 青色
- 高方差 (v=1)：RGB(1.0, 0.8, 0.3) - 琥珀色（不稳定信号）

### 3.3 大小计算

```javascript
const amp = amplitude ? (amplitude[s % amplitude.length] || 0.1) : 0.1;
this._sizes[s] = 0.06 + amp * 0.15;
```

- 基础大小：0.06
- 幅度增益：0.15
- 最小可见大小：0.06

### 3.4 星座连线算法

**相邻连接：**
```javascript
for (let s = 0; s < NUM_SUBCARRIERS - 1; s++) {
  const li = s * 6;           // 每个线段 2 个顶点 * 3 坐标
  const i3a = s * 3;          // 起点索引
  const i3b = (s + 1) * 3;    // 终点索引
  
  // 设置线段起点
  this._linePos[li] = this._positions[i3a];
  this._linePos[li + 1] = this._positions[i3a + 1];
  this._linePos[li + 2] = this._positions[i3a + 2];
  
  // 设置线段终点
  this._linePos[li + 3] = this._positions[i3b];
  this._linePos[li + 4] = this._positions[i3b + 1];
  this._linePos[li + 5] = this._positions[i3b + 2];
}
```

**环绕连接（首尾相连）：**
```javascript
const lastLi = (NUM_SUBCARRIERS - 1) * 6;
const lastI3 = (NUM_SUBCARRIERS - 1) * 3;
this._linePos[lastLi] = this._positions[lastI3];
this._linePos[lastLi + 1] = this._positions[lastI3 + 1];
this._linePos[lastLi + 2] = this._positions[lastI3 + 2];
this._linePos[lastLi + 3] = this._positions[0];  // 连接到第一个点
this._linePos[lastLi + 4] = this._positions[1];
this._linePos[lastLi + 5] = this._positions[2];
```

### 3.5 幽灵层实现

**历史帧保存：**
```javascript
update(dt, elapsed, data) {
  // ...
  if (!iq || iq.length < NUM_SUBCARRIERS) return;
  
  // 复制当前位置到幽灵层
  this._ghostPos.set(this._positions);
  this._ghosts.geometry.attributes.position.needsUpdate = true;
  
  // 更新当前位置...
}
```

**幽灵层材质：**
```javascript
const ghostMat = new THREE.PointsMaterial({
  color: 0x00d4ff,
  size: 0.06,
  transparent: true,
  opacity: 0.2,           // 低透明度
  blending: THREE.AdditiveBlending,
  depthWrite: false,
  sizeAttenuation: true,
});
```

### 3.6 旋转动画

```javascript
update(dt, elapsed, data) {
  // Slow Y rotation for temporal evolution
  this.group.rotation.y = elapsed * 0.05;  // 约 72 秒/圈
  // ...
}
```

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
ui/observatory/js/phase-constellation.js
```

### 4.2 导出接口
```javascript
const NUM_SUBCARRIERS = 64;

export class PhaseConstellation {
  constructor(scene, panelGroup)
  update(dt, elapsed, data)     // 更新星座图
  dispose()                     // 释放资源
}
```

### 4.3 调用方
当前代码库中未找到直接导入 `PhaseConstellation` 的调用方，但根据其设计意图，该模块预期被以下模块使用：
- 主场景类（预期集成到 `main.js` 或独立面板场景）
- 作为全息面板（`holographic-panel.js`）的内容

**预期调用方式：**
```javascript
import { PhaseConstellation } from './phase-constellation.js';
import { HolographicPanel } from './holographic-panel.js';

// 创建面板
const panel = new HolographicPanel({
  position: [3, 2, -2],
  width: 5,
  height: 5,
  title: 'PHASE CONSTELLATION',
  color: 0x00d4ff
});
scene.add(panel.group);

// 创建星座图
const constellation = new PhaseConstellation(scene, panel.group);

// 动画循环
const clock = new THREE.Clock();
function animate() {
  requestAnimationFrame(animate);
  const elapsed = clock.getElapsedTime();
  constellation.update(0.016, elapsed, sensingData);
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
- `THREE.Group` - 星座图容器
- `THREE.BufferGeometry` - 几何体
- `THREE.BufferAttribute` - 顶点属性
- `THREE.Points` - 点云渲染
- `THREE.PointsMaterial` - 点材质
- `THREE.LineSegments` - 连线渲染
- `THREE.LineBasicMaterial` - 线材质
- `THREE.Vector3` - 3D 向量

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
  _observatory: {
    subcarrier_iq: Array<{i: number, q: number}>,  // 长度 64
    per_subcarrier_variance: Float32Array(64)
  },
  nodes: [{
    amplitude: Float32Array(64)
  }]
}
```

**I/Q 值范围：**
- 典型值范围：-1.0 到 1.0
- 内部缩放：乘以 4 以增强可见性

## 6. 风险、边界与改进建议

### 6.1 潜在风险

1. **数据缺失处理**
   - 问题：如果 `subcarrier_iq` 长度不足 64，部分点不会更新
   - 当前处理：`if (!iq || iq.length < NUM_SUBCARRIERS) return;`
   - 建议：添加数据补全或降级显示

2. **内存使用**
   - 问题：3 个 BufferGeometry（当前点、幽灵点、连线）
   - 每个几何体：64 * 3 * 4 字节 ≈ 768 字节位置数据
   - 总内存占用较小，但大量实例时需注意

3. **性能问题**
   - 问题：每帧更新所有 64 个点的位置和颜色
   - 建议：如果数据未变化，跳过更新
   ```javascript
   update(dt, elapsed, data) {
     const iq = data?._observatory?.subcarrier_iq;
     if (!iq) return;
     
     // 检查数据是否变化
     const iqHash = this._hashIQ(iq);
     if (iqHash === this._lastHash) return;
     this._lastHash = iqHash;
     // ...
   }
   ```

4. **Z-fighting**
   - 问题：幽灵层和当前层在同一平面可能产生闪烁
   - 建议：添加微小的 Z 偏移

### 6.2 边界条件

1. **I/Q 值范围**
   - 极端值（>10 或 <-10）可能导致点远离中心
   - 建议：添加钳制或自适应缩放

2. **方差值范围**
   - `variance[s] * 2` 可能超过 1.0
   - 已处理：`Math.min(1, ...)`

3. **幅度值**
   - 幅度为 0 时，点大小为最小值 0.06
   - 幅度过大时，点可能重叠

4. **旋转累积**
   - `elapsed * 0.05` 长时间运行后可能产生浮点误差
   - 建议：使用 `elapsed % (Math.PI * 40)` 限制范围

### 6.3 改进建议

1. **功能增强**
   ```javascript
   // 建议：添加选中/高亮功能
   highlightSubcarrier(index) {
     this._sizes[index] *= 2;
     this._colors[index * 3] = 1;     // 红色高亮
     this._colors[index * 3 + 1] = 0;
     this._colors[index * 3 + 2] = 0;
   }
   
   // 建议：添加轨迹历史（多帧幽灵）
   this._ghostHistory = new Array(5);  // 保存最近 5 帧
   ```

2. **交互增强**
   ```javascript
   // 建议：添加鼠标悬停显示子载波信息
   raycast(mousePosition) {
     // 返回悬停的子载波索引
   }
   ```

3. **视觉效果优化**
   ```javascript
   // 建议：添加连接线渐变
   const lineMat = new THREE.LineBasicMaterial({
     vertexColors: true,  // 启用顶点颜色
   });
   // 根据信号质量设置线段颜色
   ```

4. **性能优化**
   - 使用 `InstancedMesh` 替代 `Points`（如果需要更多点）
   - 使用纹理存储历史轨迹而非多个几何体
   - 添加 LOD（Level of Detail）系统

5. **代码质量**
   - 添加 TypeScript 类型定义
   - 添加单元测试
   - 提取常量到配置对象
   ```javascript
   const CONFIG = {
     NUM_SUBCARRIERS: 64,
     SCALE_FACTOR: 4,
     ROTATION_SPEED: 0.05,
     GHOST_OPACITY: 0.2,
   };
   ```

### 6.4 集成建议

该模块设计为可嵌入全息面板使用，建议集成方式：

```javascript
// 在 main.js 或面板管理器中
import { PhaseConstellation } from './phase-constellation.js';
import { HolographicPanel } from './holographic-panel.js';

class Observatory {
  _buildPanels() {
    // 相位星座面板
    this._phasePanel = new HolographicPanel({
      position: [4, 2, 0],
      width: 4,
      height: 4,
      title: 'PHASE',
      color: 0x00d4ff
    });
    this._scene.add(this._phasePanel.group);
    
    this._phaseConstellation = new PhaseConstellation(
      this._scene, 
      this._phasePanel.group
    );
  }
  
  _animate() {
    // ...
    this._phaseConstellation.update(dt, elapsed, this._currentData);
    this._phasePanel.lookAt(this._camera.position);
    // ...
  }
}
```

### 6.5 数据流建议

确保后端数据包含 `_observatory` 字段：

```javascript
// 后端数据格式
{
  type: 'sensing_update',
  _observatory: {
    subcarrier_iq: csiData.map(c => ({ i: c.real, q: c.imag })),
    per_subcarrier_variance: calculateVariance(csiHistory),
  },
  nodes: [{
    amplitude: csiData.map(c => Math.sqrt(c.real**2 + c.imag**2))
  }]
}
```
