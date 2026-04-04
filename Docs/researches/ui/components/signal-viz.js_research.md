# signal-viz.js 深度研究文档

> **研究对象**: `ui/components/signal-viz.js`  
> **项目**: WiFi DensePose - 基于WiFi信号的人体姿态检测与可视化系统  
> **研究执行器**: kimi (k2p5)  
> **研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 功能定位

`signal-viz.js` 是 WiFi DensePose 3D可视化系统的**核心信号可视化组件**，负责将CSI（Channel State Information）信号数据实时渲染为四种可视化形式：

1. **CSI幅度热力图** (Amplitude Heatmap) - 30个子载波 × 40个时间槽的历史幅度变化
2. **相位图** (Phase Plot) - 30个子载波的相位分布曲线
3. **多普勒频谱** (Doppler Spectrum) - 16个频带的运动速度频谱
4. **运动能量指示器** (Motion Indicator) - 脉冲式动画显示人体运动强度

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| **viz.html 独立可视化页面** | 主要使用场景，通过 `viz.html` 加载，与 `BodyModelManager`、`Environment` 协同工作 |
| **Demo模式** | 当后端不可用时，使用 `generateDemoData()` 生成合成信号数据 |
| **实时数据模式** | 接收 `DataProcessor` 处理的WebSocket CSI数据 |
| **调试与监控** | 开发者用于观察WiFi信号特征与人体运动的关联性 |

### 1.3 架构位置

```
ui/viz.html (入口页面)
    ├── Scene (Three.js场景管理)
    ├── BodyModelManager (人体模型)
    ├── Environment (房间环境)
    ├── SignalVisualization ← 本组件
    ├── DashboardHUD (HUD覆盖层)
    └── DataProcessor (数据处理)
```

---

## 2. 功能点目的

### 2.1 四大可视化组件

#### 2.1.1 幅度热力图 (`_buildAmplitudeHeatmap`)

**目的**: 展示30个子载波（subcarriers）在40个时间槽（time slots）内的幅度变化历史。

**设计原理**:
- 子载波对应WiFi信道内的不同频率分量
- 人体运动会在不同子载波上产生特征性幅度变化
- 时间维度展示信号动态演变过程

**视觉编码**:
```javascript
// 颜色映射: 深蓝(0) → 青色(0.5) → 黄色(0.8) → 红色(1.0)
cell.material.color.setHSL(
  0.6 - val * 0.6,  // hue: 0.6 (blue) -> 0 (red)
  0.9,              // saturation
  0.1 + val * 0.5   // lightness
);
```

#### 2.1.2 相位图 (`_buildPhasePlot`)

**目的**: 展示30个子载波的相位分布，相位变化反映信号传播路径的变化（如人体移动导致的多径效应）。

**技术细节**:
- 相位值范围: [-π, π] 弧度
- 实时计算相位方差以评估信号活动度
- 活动度越高，线条颜色越绿越亮

#### 2.1.3 多普勒频谱 (`_buildDopplerSpectrum`)

**目的**: 展示16个频带的能量分布，反映人体运动的速度特征。

**视觉设计**:
- 柱状图形式，高度对应频带能量
- 平滑动画过渡（delta * 8 插值因子）
- 颜色映射: 蓝色(低) → 紫色(中) → 品红(高)

#### 2.1.4 运动能量指示器 (`_buildMotionIndicator`)

**目的**: 提供直观的运动强度视觉反馈。

**组件构成**:
- 外环光晕 (RingGeometry)
- 内核球体 (SphereGeometry) 
- 3个脉冲环 (Pulse Rings) - 相位差120度的动画效果

### 2.2 数据接口

```javascript
// 输入数据格式
{
  amplitude: Float32Array(30),    // 30个子载波幅度值 [0,1]
  phase: Float32Array(30),        // 30个子载波相位值 [-π,π]
  doppler: Float32Array(16),      // 16个频带能量值 [0,1]
  motionEnergy: number            // 运动能量 [0,1]
}
```

---

## 3. 具体技术实现

### 3.1 类结构

```javascript
export class SignalVisualization {
  // 核心属性
  scene           // Three.js Scene实例
  group           // 本组件的根Group，位置(-5.5, 0, -3)
  config          // 配置对象（子载波数、时间槽数、尺寸等）
  
  // 数据缓冲区
  amplitudeHistory    // Float32Array[40][30] - 40行历史数据
  phaseData           // Float32Array(30) - 当前相位
  dopplerData         // Float32Array(16) - 当前多普勒
  motionEnergy        // 当前运动能量（平滑后的值）
  targetMotionEnergy  // 目标运动能量（输入值）
  
  // Three.js对象引用
  _heatmapCells       // 40×30的Mesh二维数组
  _phaseLine          // Line对象
  _dopplerBars        // 16个Mesh数组
  _motionCore/_motionRing/_pulseRings  // 运动指示器组件
}
```

### 3.2 关键流程

#### 3.2.1 初始化流程

```
constructor(scene)
    ├── 初始化配置 (subcarriers:30, timeSlots:40, dopplerBars:16)
    ├── 初始化数据缓冲区
    ├── _buildAmplitudeHeatmap()      // 创建1200个单元格
    ├── _buildPhasePlot()             // 创建相位线
    ├── _buildDopplerSpectrum()       // 创建16个柱状条
    ├── _buildMotionIndicator()       // 创建脉冲指示器
    ├── _buildLabels()                // 创建文字标签
    └── scene.add(this.group)
```

#### 3.2.2 数据更新流程

```
updateSignalData(data)
    ├── amplitudeHistory.shift() + push()  // 滚动历史缓冲区
    ├── phaseData = new Float32Array(data.phase)
    ├── dopplerData[i] = data.doppler[i]   // 逐元素拷贝
    └── targetMotionEnergy = clamp(data.motionEnergy, 0, 1)
```

#### 3.2.3 渲染更新流程（每帧调用）

```
update(delta, elapsed)
    ├── _updateHeatmap()          // 更新1200个单元格颜色
    ├── _updatePhasePlot()        // 更新相位线顶点位置
    ├── _updateDoppler(delta)     // 更新柱状条高度（带平滑）
    └── _updateMotionIndicator()  // 更新脉冲动画
```

### 3.3 核心算法

#### 3.3.1 热力图颜色映射

```javascript
_updateHeatmap() {
  for (let t = 0; t < timeSlots; t++) {
    for (let s = 0; s < subcarriers; s++) {
      const val = this.amplitudeHistory[t][s];
      // HSL色彩空间映射
      cell.material.color.setHSL(
        0.6 - val * 0.6,  // Hue: 蓝(0.6) -> 红(0)
        0.9,              // Saturation: 固定高饱和
        0.1 + val * 0.5   // Lightness: 暗(0.1) -> 亮(0.6)
      );
    }
  }
}
```

#### 3.3.2 相位方差计算（活动度检测）

```javascript
_updatePhasePlot() {
  // ... 更新顶点位置 ...
  
  // 计算相位方差
  let variance = 0;
  let mean = 0;
  for (let i = 0; i < subcarriers; i++) mean += this.phaseData[i];
  mean /= subcarriers;
  for (let i = 0; i < subcarriers; i++) {
    const diff = this.phaseData[i] - mean;
    variance += diff * diff;
  }
  variance /= subcarriers;
  
  // 方差映射到活动度颜色
  const activity = Math.min(1, variance / 2);
  this._phaseLine.material.color.setHSL(
    0.3 - activity * 0.15,  // 绿 -> 黄绿
    1.0,
    0.35 + activity * 0.3
  );
}
```

#### 3.3.3 指数平滑（运动能量）

```javascript
_updateMotionIndicator(delta, elapsed) {
  // 一阶低通滤波，时间常数约200ms (delta * 5)
  this.motionEnergy += (this.targetMotionEnergy - this.motionEnergy) 
                       * Math.min(1, delta * 5);
}
```

#### 3.3.4 Demo数据生成算法

```javascript
static generateDemoData(elapsed) {
  // 幅度: 正弦基频 + 人体运动效应 + 噪声
  amplitude[i] = 0.4 
    + Math.sin(elapsed * 2 + i * 0.3) * 0.3      // 基频
    + Math.sin(elapsed * 0.8 + i * 0.15) * 0.25  // 人体效应
    + (Math.random() - 0.5) * 0.1;               // 噪声
  
  // 相位: 线性 + 扰动
  phase[i] = (i / subcarriers) * Math.PI * 2    // 线性相位
    + Math.sin(elapsed * 1.5 + i * 0.2) * 0.8;  // 运动扰动
  
  // 多普勒: 高斯峰随时间移动
  const centerBin = dopplerBars / 2 + Math.sin(elapsed * 0.7) * 3;
  doppler[i] = Math.exp(-dist * dist * 0.15) 
    * (0.6 + Math.sin(elapsed * 1.2) * 0.3);
}
```

### 3.4 数据结构

| 数据 | 类型 | 大小 | 用途 |
|------|------|------|------|
| `amplitudeHistory` | `Float32Array[]` | 40 × 30 × 4B = 4.8KB | 幅度历史缓冲区 |
| `phaseData` | `Float32Array` | 30 × 4B = 120B | 当前相位数据 |
| `dopplerData` | `Float32Array` | 16 × 4B = 64B | 当前多普勒数据 |
| `_heatmapCells` | `Mesh[][]` | 40 × 30 = 1200个Mesh | 热力图单元格 |
| `_dopplerBars` | `Mesh[]` | 16个Mesh | 多普勒柱状条 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件内部结构

```
ui/components/signal-viz.js (467 lines)
├── 类定义: SignalVisualization
├── 构造函数 (lines 5-44)
│   ├── 配置初始化 (lines 12-22)
│   ├── 数据缓冲区初始化 (lines 25-34)
│   └── 构建方法调用 (lines 37-43)
├── _buildAmplitudeHeatmap() (lines 46-89)
├── _buildPhasePlot() (lines 91-141)
├── _buildDopplerSpectrum() (lines 143-179)
├── _buildMotionIndicator() (lines 181-224)
├── _buildLabels() (lines 226-249)
├── _createTextSprite() (lines 251-277)
├── updateSignalData(data) (lines 281-306) - 公共API
├── update(delta, elapsed) (lines 309-314) - 每帧调用
├── _updateHeatmap() (lines 316-331)
├── _updatePhasePlot() (lines 333-361)
├── _updateDoppler(delta) (lines 363-383)
├── _updateMotionIndicator() (lines 385-413)
├── generateDemoData(elapsed) (lines 416-451) - 静态方法
├── getGroup() (lines 453-455)
└── dispose() (lines 457-466)
```

### 4.2 外部调用方

| 文件 | 调用方式 | 用途 |
|------|----------|------|
| `ui/viz.html:98` | `import { SignalVisualization }` | ES模块导入 |
| `ui/viz.html:163` | `new SignalVisualization(state.scene.getScene())` | 实例化 |
| `ui/viz.html:223` | `SignalVisualization.generateDemoData(elapsed)` | Demo数据生成 |
| `ui/viz.html:224` | `state.signalViz.updateSignalData(demoSignal)` | 数据更新 |
| `ui/viz.html:246` | `state.signalViz.update(delta, elapsed)` | 每帧更新 |
| `ui/viz.html:289` | `state.signalViz.updateSignalData(processed.signalData)` | 真实数据更新 |
| `ui/viz.html:320` | `state.signalViz.dispose()` | 资源释放 |

### 4.3 被调用方（依赖）

| 依赖 | 来源 | 用途 |
|------|------|------|
| `THREE.Group` | three@0.160.0 (CDN) | 场景图组织 |
| `THREE.Mesh` | three@0.160.0 | 3D对象渲染 |
| `THREE.PlaneGeometry` | three@0.160.0 | 热力图单元格几何体 |
| `THREE.BoxGeometry` | three@0.160.0 | 多普勒柱状条几何体 |
| `THREE.SphereGeometry` | three@0.160.0 | 运动指示器内核 |
| `THREE.RingGeometry` | three@0.160.0 | 运动指示器光环 |
| `THREE.BufferGeometry` | three@0.160.0 | 相位线几何体 |
| `THREE.LineBasicMaterial` | three@0.160.0 | 线条材质 |
| `THREE.MeshBasicMaterial` | three@0.160.0 | 基础材质 |
| `THREE.CanvasTexture` | three@0.160.0 | 文字标签纹理 |
| `THREE.SpriteMaterial` | three@0.160.0 | 文字标签材质 |
| `THREE.Sprite` | three@0.160.0 | 文字标签 |
| `THREE.EdgesGeometry` | three@0.160.0 | 热力图边框 |
| `THREE.LineSegments` | three@0.160.0 | 热力图边框线 |
| `THREE.Color` | three@0.160.0 | 颜色操作 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

```javascript
// 外部全局依赖 (来自CDN)
// https://unpkg.com/three@0.160.0/build/three.min.js
const THREE = window.THREE;

// 无其他模块依赖 - 纯Three.js组件
```

### 5.2 数据流交互

```
┌─────────────────────────────────────────────────────────────┐
│                      数据流向图                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ESP32/WiFi Hardware                                        │
│        │                                                     │
│        ▼                                                     │
│   Sensing Server (Python/Rust)                               │
│        │                                                     │
│        │ WebSocket (ws://localhost:8000/ws/pose)             │
│        ▼                                                     │
│   ui/services/websocket-client.js                            │
│        │                                                     │
│        ▼                                                     │
│   ui/services/data-processor.js                              │
│        │ _extractSignalData()                                │
│        ▼                                                     │
│   {amplitude, phase, doppler, motionEnergy}                  │
│        │                                                     │
│        ▼                                                     │
│   ui/components/signal-viz.js                                │
│        │ updateSignalData()                                  │
│        ▼                                                     │
│   Three.js渲染管线                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 与相关组件的关系

| 组件 | 关系 | 说明 |
|------|------|------|
| `Scene` | 被依赖 | 构造函数接收scene参数，添加group到场景 |
| `DataProcessor` | 数据提供方 | 从payload中提取signalData并格式化 |
| `WebSocketClient` | 间接依赖 | 通过DataProcessor获取实时数据 |
| `BodyModelManager` | 同级组件 | 并行渲染人体模型，无直接交互 |
| `Environment` | 同级组件 | 并行渲染环境，无直接交互 |
| `DashboardHUD` | 同级组件 | 并行显示HUD信息，无直接交互 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| 热力图全量更新 | 每帧更新1200个Mesh的material.color | 低端设备可能掉帧 |
| 无脏检查 | 即使数据未变化也执行更新计算 | 不必要的GPU/CPU开销 |
| Float32Array拷贝 | `updateSignalData`中创建新的Float32Array | GC压力 |

**代码位置**:
```javascript
// line 287: 每次更新都创建新数组
this.amplitudeHistory.push(new Float32Array(data.amplitude));

// line 292: 同样的问题
this.phaseData = new Float32Array(data.phase);
```

#### 6.1.2 内存泄漏风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| 材质未共享 | 每个热力图单元格独立材质 | dispose()已遍历释放 |
| 纹理未释放 | _createTextSprite创建的CanvasTexture | dispose()已处理 |

#### 6.1.3 数据边界

```javascript
// 输入数据长度不匹配时的静默处理
if (data.amplitude) {
  // 未检查长度是否为30，可能导致数据截断或填充
}

// 多普勒数据拷贝时的边界检查（正确实现）
for (let i = 0; i < Math.min(data.doppler.length, this.config.dopplerBars); i++) {
  this.dopplerData[i] = data.doppler[i];
}
```

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| `data = null/undefined` | 提前返回，无操作 (line 282) |
| `motionEnergy < 0` | 钳制到0 (line 304) |
| `motionEnergy > 1` | 钳制到1 (line 304) |
| `amplitudeHistory`未满 | 初始状态包含全0的Float32Array |
| 场景切换/组件销毁 | 必须调用`dispose()`释放资源 |

### 6.3 改进建议

#### 6.3.1 性能优化

```javascript
// 建议1: 添加脏检查避免不必要的更新
updateSignalData(data) {
  if (!data) return;
  
  // 添加数据签名检查
  if (data._timestamp === this._lastDataTimestamp) return;
  this._lastDataTimestamp = data._timestamp;
  
  // ... 原有逻辑
}

// 建议2: 使用对象池避免Float32Array分配
this._amplitudePool = [];
_updateAmplitudeHistory(newData) {
  const old = this.amplitudeHistory.shift();
  old.set(newData); // 复用已有数组
  this.amplitudeHistory.push(old);
}

// 建议3: 批量更新材质（使用InstancedMesh）
// 将1200个独立Mesh改为一个InstancedMesh，通过setColorAt批量更新
```

#### 6.3.2 可维护性改进

```javascript
// 建议4: 配置外部化
// 当前配置硬编码在构造函数中
this.config = {
  subcarriers: 30,  // 应从后端获取实际子载波数
  timeSlots: 40,    // 可配置化
  // ...
};

// 建议5: 添加TypeScript类型定义
interface SignalData {
  amplitude: Float32Array;  // length = 30
  phase: Float32Array;      // length = 30
  doppler: Float32Array;    // length = 16
  motionEnergy: number;     // [0,1]
}

// 建议6: 添加数据验证
_validateSignalData(data) {
  if (data.amplitude?.length !== this.config.subcarriers) {
    console.warn(`Amplitude length mismatch: ${data.amplitude?.length}`);
    return false;
  }
  // ...
}
```

#### 6.3.3 功能扩展

```javascript
// 建议7: 支持暂停/恢复更新
pause() { this._paused = true; }
resume() { this._paused = false; }

// 建议8: 支持录制和回放
startRecording() { /* 保存amplitudeHistory到数组 */ }
playbackRecording(recording) { /* 回放录制的数据 */ }

// 建议9: 添加事件回调
onMotionEnergyChange(callback) { /* 运动能量变化时触发 */ }
```

#### 6.3.4 测试覆盖

当前 `ui/tests/test-runner.js` 未包含对 `SignalVisualization` 的测试。建议添加：

```javascript
// 建议的测试用例
test('SignalVisualization can be instantiated', 'visualization', () => {
  const mockScene = { add: () => {} };
  const viz = new SignalVisualization(mockScene);
  testRunner.assert(viz instanceof SignalVisualization);
});

test('generateDemoData returns valid data structure', 'visualization', () => {
  const data = SignalVisualization.generateDemoData(0);
  testRunner.assert(data.amplitude.length === 30);
  testRunner.assert(data.phase.length === 30);
  testRunner.assert(data.doppler.length === 16);
  testRunner.assert(data.motionEnergy >= 0 && data.motionEnergy <= 1);
});
```

### 6.4 关键监控指标

| 指标 | 说明 | 阈值建议 |
|------|------|----------|
| `update()`执行时间 | 每帧更新耗时 | < 5ms |
| `amplitudeHistory`内存占用 | 约4.8KB固定 | - |
| Mesh数量 | 1200+热力图 + 16多普勒 + 其他 | ~1250个 |
| Draw Calls | 每个Mesh独立绘制 | 考虑合并优化 |

---

## 7. 附录

### 7.1 配置默认值

```javascript
{
  subcarriers: 30,        // WiFi CSI子载波数量
  timeSlots: 40,          // 热力图历史时间槽数
  heatmapWidth: 3.0,      // 热力图宽度（米）
  heatmapHeight: 1.5,     // 热力图高度（米）
  phaseWidth: 3.0,        // 相位图宽度（米）
  phaseHeight: 1.0,       // 相位图高度（米）
  dopplerBars: 16,        // 多普勒频带数量
  dopplerWidth: 2.0,      // 多普勒图宽度（米）
  dopplerHeight: 1.0      // 多普勒图高度（米）
}
```

### 7.2 坐标系统

- 组件根节点位置: `(-5.5, 0, -3)` 米
- 热力图位置: `(0, 3.5, 0)` 相对组件
- 相位图位置: `(0, 2.0, 0)` 相对组件
- 多普勒图位置: `(0, 0.8, 0)` 相对组件
- 运动指示器位置: `(2.0, 1.5, 0)` 相对组件

### 7.3 颜色映射表

| 可视化 | 颜色映射 | 含义 |
|--------|----------|------|
| 热力图 | 深蓝→青→黄→红 | 幅度从低到高 |
| 相位图 | 绿→黄绿 | 活动度从低到高 |
| 多普勒 | 蓝→紫→品红 | 能量从低到高 |
| 运动指示器 | 绿→黄绿 | 运动能量从低到高 |

---

*文档结束*
