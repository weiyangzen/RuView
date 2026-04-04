# vitals-oracle.js 深度研究文档

## 场景与职责

**VitalsOracle**（生命体征神谕）是 RuView Observatory 3D 可视化系统的生命体征可视化模块。该模块使用 Three.js 构建了一个艺术化的 3D 生命体征指示器，通过轨道圆环、中心球体和粒子轨迹等视觉元素，实时展示呼吸频率和心率数据。

核心职责：
- 可视化呼吸频率（外环，紫罗兰色）
- 可视化心率（内环，深红色）
- 实现与生理数据同步的脉冲动画
- 提供心跳闪烁反馈（beat flash）
- 通过粒子轨迹增强呼吸节奏的视觉表现

## 功能点目的

### 1. 双环轨道系统
- **外环（呼吸环）**：半径 1.8，紫罗兰色（0x8844ff），代表呼吸频率
- **内环（心率环）**：半径 1.2，深红色（0xff2244），代表心率
- 两环以不同速度反向旋转，营造动态视觉效果

### 2. 生理同步脉冲
- **呼吸脉冲**：基于 BPM 的正弦波缩放（±8%）
- **心率脉冲**：更快的正弦波缩放（±6%）
- **中心球体**：随呼吸节奏脉动

### 3. 心跳闪烁反馈
- 在心率周期触发时显示径向渐变闪光
- 闪光大小随置信度调整
- 使用 Canvas 纹理动态生成精灵

### 4. 呼吸轨迹粒子
- 120 个粒子沿呼吸环分布
- 粒子大小随呼吸相位动态变化
- 增强呼吸节奏的直观感受

## 具体技术实现

### 关键数据结构

```javascript
// 生理数据状态
this._breathBpm = 0;      // 呼吸频率（次/分钟）
this._hrBpm = 0;          // 心率（次/分钟）
this._breathConf = 0;     // 呼吸置信度（0-1）
this._hrConf = 0;         // 心率置信度（0-1）

// 动画状态
this._beatTimer = 0;      // 心跳计时器
this._lastBeatTime = 0;   // 上次心跳时间戳
```

### 构建流程（8-94 行）

```
constructor(scene, panelGroup)
├── 创建 Group 并添加到场景
├── 外环（呼吸）
│   ├── TorusGeometry(1.8, 0.06, 16, 64)
│   ├── MeshBasicMaterial（紫罗兰，AdditiveBlending）
│   └── rotation.x = Math.PI * 0.4（倾斜）
├── 内环（心率）
│   ├── TorusGeometry(1.2, 0.04, 16, 64)
│   ├── MeshBasicMaterial（深红，AdditiveBlending）
│   └── 双轴旋转（x: 0.5π, z: 0.15π）
├── 中心球体
│   ├── SphereGeometry(0.35, 24, 24)
│   └── MeshBasicMaterial（青色，AdditiveBlending）
├── 点光源（增强发光效果）
├── 轨迹粒子系统（120 点）
└── 心跳闪光精灵
```

### 心跳闪光生成（96-118 行）

```javascript
_createBeatSprite(color) {
  const canvas = document.createElement('canvas');
  canvas.width = 64;
  canvas.height = 64;
  const ctx = canvas.getContext('2d');
  
  // 径向渐变：中心亮 → 边缘透明
  const gradient = ctx.createRadialGradient(32, 32, 0, 32, 32, 32);
  gradient.addColorStop(0, `rgba(255, 34, 68, 1)`);
  gradient.addColorStop(0.3, `rgba(255, 34, 68, 0.5)`);
  gradient.addColorStop(1, `rgba(255, 34, 68, 0)`);
  
  ctx.fillStyle = gradient;
  ctx.fillRect(0, 0, 64, 64);
  
  // 创建 Three.js 纹理和精灵
  const tex = new THREE.CanvasTexture(canvas);
  const mat = new THREE.SpriteMaterial({
    map: tex,
    transparent: true,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
  });
  return new THREE.Sprite(mat);
}
```

### 更新逻辑（120-175 行）

**呼吸环动画**：
```javascript
const breathFreq = this._breathBpm / 60;  // 转换为 Hz
const breathPulse = breathFreq > 0 
  ? Math.sin(elapsed * Math.PI * 2 * breathFreq) 
  : 0;

// 缩放：基础 1.0 ± 8% × 置信度
const breathScale = 1.0 + breathPulse * 0.08 * this._breathConf;
this._breathRing.scale.set(breathScale, breathScale, 1);

// 透明度：基础 0.3 + 置信度 × 0.5
this._breathMat.opacity = 0.3 + this._breathConf * 0.5;
```

**心率环动画**：
```javascript
const hrFreq = this._hrBpm / 60;
const hrPulse = hrFreq > 0 
  ? Math.sin(elapsed * Math.PI * 2 * hrFreq) 
  : 0;
const hrScale = 1.0 + hrPulse * 0.06 * this._hrConf;
this._hrRing.scale.set(hrScale, hrScale, 1);
```

**心跳闪光**：
```javascript
if (hrFreq > 0) {
  this._beatTimer += dt;
  const beatInterval = 1 / hrFreq;  // 心跳间隔（秒）
  
  if (this._beatTimer >= beatInterval) {
    this._beatTimer -= beatInterval;
    this._lastBeatTime = elapsed;   // 记录心跳时刻
  }
  
  // 闪光衰减：1.2 - 年龄×4，随置信度缩放
  const beatAge = elapsed - this._lastBeatTime;
  const flashSize = Math.max(0, 1.2 - beatAge * 4) * this._hrConf;
  this._beatFlash.scale.set(flashSize, flashSize, 1);
}
```

**轨迹粒子更新**：
```javascript
const sizes = this._trails.geometry.attributes.size;
for (let i = 0; i < sizes.count; i++) {
  // 每个粒子有独立的相位偏移
  const phase = (i / sizes.count) * Math.PI * 2 + 
                elapsed * breathFreq * Math.PI * 2;
  // 大小在 0.04-0.10 之间随正弦波变化
  sizes.array[i] = 0.04 + Math.abs(Math.sin(phase)) * 0.06 * this._breathConf;
}
sizes.needsUpdate = true;
```

## 关键代码路径与文件引用

### 内部调用关系

```
ui/observatory/js/vitals-oracle.js
├── import * as THREE from 'three'
└── class VitalsOracle
    ├── constructor(scene, panelGroup)
    │   ├── 创建呼吸环（TorusGeometry）
    │   ├── 创建心率环（TorusGeometry）
    │   ├── 创建中心球体（SphereGeometry）
    │   ├── 创建轨迹粒子（BufferGeometry + Points）
    │   └── 创建心跳闪光（Canvas + Sprite）
    ├── _createBeatSprite(color)
    │   └── 动态生成径向渐变纹理
    └── update(dt, elapsed, data)
        ├── 提取 vital_signs 数据
        ├── 计算呼吸/心率脉冲
        ├── 更新环的缩放和透明度
        ├── 更新旋转动画
        ├── 更新心跳闪光
        └── 更新轨迹粒子
```

### 外部调用方

该模块在 `holographic-panel.js` 中被引用使用，作为全息面板的一部分：

```javascript
// holographic-panel.js 中可能的用法
import { VitalsOracle } from './vitals-oracle.js';

// 在面板中创建生命体征可视化
const vitals = new VitalsOracle(scene, panelGroup);
// 在动画循环中更新
vitals.update(dt, elapsed, data);
```

### 依赖的外部数据格式

```javascript
// update 方法期望的数据结构
{
  vital_signs: {
    breathing_rate_bpm: 16,        // 呼吸频率
    heart_rate_bpm: 72,            // 心率
    breathing_confidence: 0.85,    // 呼吸置信度（0-1）
    heart_rate_confidence: 0.75    // 心率置信度（0-1）
  }
}
```

## 依赖与外部交互

### 依赖模块

| 模块 | 用途 | 类型 |
|------|------|------|
| three | Three.js 核心库 | 外部 npm |

### 材质配置

```javascript
// 环材质（呼吸/心率共用配置模式）
{
  color: 0x8844ff,           // 或 0xff2244
  transparent: true,
  opacity: 0.7,              // 动态调整
  blending: THREE.AdditiveBlending,
  depthWrite: false          // 关键：禁用深度写入
}

// 粒子材质
{
  color: 0x8844ff,
  size: 0.08,
  transparent: true,
  opacity: 0.4,
  blending: THREE.AdditiveBlending,
  depthWrite: false,
  sizeAttenuation: true      // 距离衰减
}
```

### 视觉参数

| 元素 | 几何体 | 颜色 | 动画 |
|------|--------|------|------|
| 呼吸环 | Torus(1.8, 0.06) | 0x8844ff | 缩放 ±8%，旋转 +0.1 rad/s |
| 心率环 | Torus(1.2, 0.04) | 0xff2244 | 缩放 ±6%，旋转 -0.15 rad/s |
| 中心球 | Sphere(0.35) | 0x00d4ff | 缩放 ±10%，光源强度变化 |
| 轨迹粒子 | 120 Points | 0x8844ff | 大小随呼吸相位变化 |
| 心跳闪光 | Sprite(64×64) | 0xff2244 | 触发后 0.3s 内衰减 |

## 风险、边界与改进建议

### 当前风险

1. **心跳计时器漂移**
   - 使用 `dt` 累积计算心跳间隔
   - 长时间运行可能产生累积误差
   - 建议：使用 `elapsed` 直接计算相位

2. **零值处理不完善**
   - BPM 为 0 时脉冲计算为 0，但动画仍继续
   - 建议：添加"无数据"状态的视觉反馈

3. **Canvas 纹理未释放**
   - `_createBeatSprite` 创建的纹理在 `dispose()` 中未明确释放
   - 建议：添加 `this._beatFlashTex` 引用并在 dispose 中清理

### 边界条件

1. **极高心率**（>200 BPM）：闪光可能重叠，视觉效果混乱
2. **极低置信度**（~0）：所有元素几乎透明，难以观察
3. **数据突变**：BPM 瞬间大幅变化时，脉冲可能不连续

### 改进建议

1. **相位同步优化**
```javascript
// 使用 elapsed 直接计算，避免累积误差
update(dt, elapsed, data) {
  const breathPhase = elapsed * Math.PI * 2 * (this._breathBpm / 60);
  const breathPulse = Math.sin(breathPhase);
  // ...
}
```

2. **添加数据质量指示**
```javascript
// 当置信度低时显示警告色
if (this._breathConf < 0.3) {
  this._breathMat.color.setHex(0xffaa00);  // 琥珀色警告
} else {
  this._breathMat.color.setHex(0x8844ff);  // 正常紫罗兰
}
```

3. **支持心律失常显示**
```javascript
// 添加不规则心跳模式
if (data.vital_signs.arrhythmia_detected) {
  // 改变闪光模式或颜色
  this._beatFlash.material.color.setHex(0xffaa00);
}
```

4. **轨迹粒子优化**
```javascript
// 使用 ShaderMaterial 在 GPU 更新粒子
// 减少 CPU-GPU 数据传输
const trailMat = new THREE.ShaderMaterial({
  vertexShader: `
    attribute float phase;
    uniform float uTime;
    uniform float uBreathFreq;
    void main() {
      float size = 0.04 + abs(sin(phase + uTime * uBreathFreq)) * 0.06;
      // ...
    }
  `,
  // ...
});
```

5. **添加呼吸-心率耦合可视化**
```javascript
// 显示 RSA（呼吸性窦性心律不齐）
const rsaPhase = breathPulse * 0.5;  // 呼吸影响心率
const hrWithRsa = this._hrBpm + rsaPhase * 5;
```

### 测试建议

1. 验证 BPM→Hz 转换正确（60 BPM = 1 Hz）
2. 测试心跳闪光与心率同步
3. 长时间运行验证计时器稳定性
4. 边界值测试：BPM = 0, 10, 200
5. 置信度渐变测试：0 → 1
6. 多场景切换验证状态重置
