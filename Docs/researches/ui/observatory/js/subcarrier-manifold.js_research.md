# subcarrier-manifold.js 深度研究文档

## 场景与职责

**SubcarrierManifold**（子载流形）是 RuView Observatory 3D 可视化系统的 CSI（Channel State Information）数据可视化模块。该模块实现了一个实时滚动的 3D 表面，用于展示 WiFi 信号 64 个子载波的幅度随时间变化的历史数据，形成类似瀑布图的可视化效果。

核心职责：
- 构建 64×60 的 3D 滚动表面（64 子载波 × 60 时间槽）
- 使用自定义 ShaderMaterial 实现高度-颜色映射
- 管理环形缓冲区存储历史 CSI 数据
- 以 15Hz 频率更新数据，实现平滑滚动效果

## 功能点目的

### 1. 3D 瀑布图可视化
将一维的 CSI 子载波幅度数据转换为直观的 3D 表面：
- X 轴：子载波索引（0-63）
- Z 轴：时间（最近 60 个采样点）
- Y 轴：信号幅度（高度）

### 2. 颜色编码系统
通过自定义 Fragment Shader 实现幅度-颜色映射：
- 低幅度（0.0-0.5）：深蓝 → 青色渐变
- 高幅度（0.5-1.0）：青色 → 琥珀色渐变
- 透明度：旧数据逐渐淡出（alpha = 0.3 + 0.7×(1-age)）

### 3. 双重视觉层次
- **实体表面**：带颜色映射的主表面
- **线框叠加**：半透明青色线框，增强结构感

## 具体技术实现

### 关键数据结构

```javascript
const SUBS = 64;           // 子载波数量
const TIME_SLOTS = 60;     // 时间槽数量（历史深度）

// 环形缓冲区
this._history = [];        // Float32Array[64] 数组，长度 60
this._head = 0;            // 当前写入位置

// 几何体属性
this._heights = new Float32Array(SUBS * TIME_SLOTS);  // 顶点高度
this._ages = new Float32Array(SUBS * TIME_SLOTS);     // 顶点年龄（0=最新）
```

### Shader 实现

**顶点着色器**（7-19 行）：
```glsl
attribute float aHeight;  // 幅度值（0-1）
attribute float aAge;     // 年龄（0=最新，1=最旧）
varying float vHeight;
varying float vAge;

void main() {
  vec3 pos = position;
  pos.y += aHeight * 2.0;  // 高度放大 2 倍
  vHeight = aHeight;
  vAge = aAge;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
}
```

**片段着色器**（21-40 行）：
```glsl
uniform float uTime;
varying float vHeight;
varying float vAge;

void main() {
  // 三段式颜色映射
  vec3 lo = vec3(0.02, 0.06, 0.2);    // 深蓝
  vec3 mid = vec3(0.0, 0.83, 1.0);    // 青色
  vec3 hi = vec3(1.0, 0.53, 0.0);     // 琥珀色

  float h = clamp(vHeight, 0.0, 1.0);
  vec3 col = h < 0.5
    ? mix(lo, mid, h * 2.0)
    : mix(mid, hi, (h - 0.5) * 2.0);

  // 旧数据淡出
  float alpha = 0.3 + 0.7 * (1.0 - vAge);
  gl_FragColor = vec4(col, alpha);
}
```

### 数据更新流程

```
update(dt, elapsed, data)
├── 更新 shader uniform (uTime)
├── 累积帧时间 (_frameAccum)
├── 达到 1/15 秒间隔？
│   ├── 提取 data.nodes[0].amplitude
│   ├── 填充新行数据（64 个子载波）
│   ├── 写入环形缓冲区 (_history[_head])
│   ├── 更新头指针 (_head = (_head + 1) % 60)
│   └── 重建高度数组 (_rebuildHeights)
└── 结束
```

### 环形缓冲区重建（137-155 行）

```javascript
_rebuildHeights() {
  for (let t = 0; t < TIME_SLOTS; t++) {
    // 从 head 开始，按时间顺序重建
    const histIdx = (this._head + t) % TIME_SLOTS;
    const row = this._history[histIdx];
    for (let s = 0; s < SUBS; s++) {
      const idx = t * SUBS + s;
      this._heights[idx] = row[s];
      this._ages[idx] = t / TIME_SLOTS;  // 0=最新，1=最旧
    }
  }
  // 标记属性需要更新
  geo.attributes.aHeight.needsUpdate = true;
  geo.attributes.aAge.needsUpdate = true;
}
```

## 关键代码路径与文件引用

### 内部调用关系

```
ui/observatory/js/subcarrier-manifold.js
├── import * as THREE from 'three'
├── MANIFOLD_VERTEX (GLSL 字符串)
├── MANIFOLD_FRAGMENT (GLSL 字符串)
└── class SubcarrierManifold
    ├── constructor(scene, panelGroup)
    │   ├── 初始化环形缓冲区
    │   ├── 创建 PlaneGeometry(8, 5, 63, 59)
    │   ├── 设置 ShaderMaterial
    │   └── 创建线框叠加层
    ├── update(dt, elapsed, data)
    │   ├── 更新 uniform
    │   └── 条件触发数据推送
    ├── _rebuildHeights()
    │   └── 重建顶点属性
    └── dispose()
        └── 清理 GPU 资源
```

### 外部调用方

该模块在 `holographic-panel.js` 中被引用使用，作为全息面板的一部分：

```javascript
// holographic-panel.js 中可能的用法
import { SubcarrierManifold } from './subcarrier-manifold.js';

// 在面板中创建子载流形可视化
const manifold = new SubcarrierManifold(scene, panelGroup);
```

### 依赖的外部数据格式

```javascript
// update 方法期望的数据结构
{
  nodes: [{
    node_id: 1,
    amplitude: Float32Array(64),  // 64 个子载波幅度值
    subcarrier_count: 64
  }]
}
```

## 依赖与外部交互

### 依赖模块

| 模块 | 用途 | 类型 |
|------|------|------|
| three | Three.js 核心库 | 外部 npm |

### 渲染参数

```javascript
// ShaderMaterial 配置
{
  vertexShader: MANIFOLD_VERTEX,
  fragmentShader: MANIFOLD_FRAGMENT,
  uniforms: { uTime: { value: 0 } },
  transparent: true,
  side: THREE.DoubleSide,
  depthWrite: false,           // 禁用深度写入，实现透明叠加
  blending: THREE.AdditiveBlending  // 加法混合，增强发光感
}
```

### 几何体配置

```javascript
// PlaneGeometry(width, height, widthSegments, heightSegments)
new THREE.PlaneGeometry(8, 5, SUBS - 1, TIME_SLOTS - 1)
// 结果：64×60 的顶点网格，共 3840 个顶点
```

## 风险、边界与改进建议

### 当前风险

1. **数据缺失处理不完善**
   - 当 `data.nodes[0].amplitude` 缺失时，创建全零行
   - 可能导致可视化突然"归零"
   - 建议：保持上一帧数据或显示"无信号"状态

2. **固定采样率假设**
   - 硬编码 15Hz 更新频率（`_pushInterval = 1/15`）
   - 实际 CSI 数据可能以不同频率到达
   - 建议：自适应采样率或时间戳插值

3. **单节点限制**
   - 仅使用 `data.nodes[0]`，忽略多节点场景
   - 搜索救援场景有 3 个节点时只显示第一个
   - 建议：支持多节点切换或并排显示

### 边界条件

1. **amplitude 长度不足**：使用 `i % amp.length` 循环填充，可能产生重复模式
2. **所有幅度为零**：表面完全平坦，仅显示基色
3. **快速场景切换**：环形缓冲区数据可能来自不同场景

### 改进建议

1. **自适应颜色映射**
```javascript
// 动态调整颜色范围以适应数据
_rebuildHeights() {
  const min = Math.min(...this._heights);
  const max = Math.max(...this._heights);
  // 将 min-max 映射到着色器的 0-1 范围
}
```

2. **多节点支持**
```javascript
// 支持显示多个节点的数据
setActiveNode(nodeIndex) {
  this._activeNode = nodeIndex;
}
// 或同时显示多个表面
```

3. **交互增强**
```javascript
// 添加鼠标悬停显示子载波详情
addInteractivity(camera, domElement) {
  const raycaster = new THREE.Raycaster();
  // 实现拾取逻辑
}
```

4. **性能优化**
   - 使用 `gl.POINTS` 模式替代表面（降低顶点数）
   - 实现 LOD：远距离降低时间槽数量
   - 使用 `InstancedMesh` 批量渲染（如需要多个表面）

5. **数据平滑**
```javascript
// 添加时间域平滑，减少突变
_pushNewRow(newRow) {
  const prevRow = this._history[(this._head - 1 + TIME_SLOTS) % TIME_SLOTS];
  const smoothed = new Float32Array(SUBS);
  for (let i = 0; i < SUBS; i++) {
    smoothed[i] = newRow[i] * 0.7 + prevRow[i] * 0.3;
  }
  this._history[this._head] = smoothed;
}
```

### 测试建议

1. 验证 64 个子载波数据正确映射到 X 轴
2. 测试环形缓冲区边界（head 从 59 回到 0）
3. 长时间运行验证内存稳定
4. 极端值测试（全 0、全 1、NaN）
5. 帧率测试：确保 15Hz 更新不丢帧
