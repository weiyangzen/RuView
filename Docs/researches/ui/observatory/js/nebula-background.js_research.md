# nebula-background.js 研究文档

## 1. 场景与职责

`nebula-background.js` 是 RuView Observatory 3D 可视化系统的背景渲染模块，负责创建沉浸式的深空星云背景效果。该模块使用程序化生成的 Shader 实现，无需外部纹理资源，确保快速加载和无限分辨率。

**核心职责：**
- 创建球形全景背景
- 实现程序化星云噪声效果
- 提供温暖深色调的视觉氛围
- 支持动态质量调整
- 保持 RuView Foundation 设计美学一致性

## 2. 功能点目的

### 2.1 程序化星云生成
使用基于噪声的 Shader 实时生成星云效果：
- **FBM (Fractal Brownian Motion)**：多层噪声叠加创建复杂纹理
- **时间动画**：缓慢变化的动态效果
- **色彩混合**：深蓝黑色与温暖色调的融合

### 2.2 视觉氛围营造
- **温暖暗调**：匹配 RuView Foundation 设计系统
- **微妙渐变**：顶部稍亮模拟环境光照
- **星光点缀**：程序化生成的微弱星星

### 2.3 性能优化
- **质量级别**：支持 3 级质量（2/3/4 倍频程）
- **背面渲染**：使用 `BackSide` 减少片段处理
- **无深度写入**：避免不必要的深度计算

## 3. 具体技术实现

### 3.1 噪声算法

**Hash33 函数：**
```glsl
vec3 hash33(vec3 p) {
  p = fract(p * vec3(443.8975, 397.2973, 491.1871));
  p += dot(p, p.yxz + 19.19);
  return fract(vec3(p.x * p.y, p.y * p.z, p.z * p.x));
}
```
- 基于质数乘法的伪随机哈希
- 输入 3D 坐标，输出 3D 随机向量
- 确定性输出，适合 GPU 并行计算

**3D 噪声函数：**
```glsl
float noise3d(vec3 p) {
  vec3 i = floor(p);
  vec3 f = fract(p);
  f = f * f * (3.0 - 2.0 * f);  // 平滑插值 (Hermite)
  
  // 三线性插值
  float n = mix(
    mix(mix(dot(hash33(i), f), ...), ...),
    mix(mix(dot(hash33(i + vec3(0,0,1)), f - vec3(0,0,1)), ...), ...),
    f.z
  );
  return n * 0.5 + 0.5;
}
```

**FBM (分形布朗运动)：**
```glsl
float fbm(vec3 p, float octaves) {
  float v = 0.0, a = 0.5;
  for (float i = 0.0; i < 5.0; i++) {
    if (i >= octaves) break;
    v += a * noise3d(p);
    p *= 2.0;    // 频率倍增
    a *= 0.5;    // 振幅减半
  }
  return v;
}
```
- 最多 5 层噪声叠加（由 `octaves` 参数控制）
- 每层频率翻倍，振幅减半
- 创建自然的分形纹理

### 3.2 色彩合成

**基础色调：**
```glsl
vec3 deepBlack  = vec3(0.03, 0.04, 0.06);   // 深蓝黑
vec3 warmNavy   = vec3(0.04, 0.05, 0.10);   // 温暖海军蓝
vec3 greenTint  = vec3(0.01, 0.06, 0.04);   // 绿色点缀
```

**混合逻辑：**
```glsl
// 第一层噪声控制深蓝黑到海军蓝的过渡
float n1 = fbm(dir * 2.5 + uTime * 0.008, uOctaves);
vec3 bg = mix(deepBlack, warmNavy, n1 * 0.5);

// 第二层噪声添加绿色点缀
float n2 = fbm(dir * 4.0 - uTime * 0.005, max(1.0, uOctaves - 1.0));
bg = mix(bg, greenTint, n2 * 0.15);

// 顶部渐变（模拟天花板光照）
float upFactor = max(0.0, dir.y) * 0.08;
bg += vec3(0.02, 0.03, 0.05) * upFactor;
```

**星光生成：**
```glsl
vec3 c = floor(dir * 200.0);  // 离散化方向向量
vec3 h = hash33(c);           // 每颗星一个哈希值
float star = step(0.998, h.x) * h.y * 0.15;  // 阈值生成稀疏星星
star *= 0.7 + 0.3 * sin(uTime * 1.5 + h.z * 80.0);  // 闪烁效果
bg += vec3(0.6, 0.7, 0.8) * star;
```

### 3.3 材质配置

```javascript
const mat = new THREE.ShaderMaterial({
  vertexShader: BG_VERTEX,
  fragmentShader: BG_FRAGMENT,
  uniforms: this.uniforms,
  side: THREE.BackSide,      // 从内部观察球体
  depthWrite: false,         // 不写入深度缓冲
});
```

**几何体：**
```javascript
const geo = new THREE.SphereGeometry(150, 32, 32);
```
- 半径 150，足够大以避免与场景对象相交
- 32x32 分段，平衡质量和性能

### 3.4 质量级别实现

```javascript
setQuality(level) {
  this._octaves = [2, 3, 4][level] || 4;
  this.uniforms.uOctaves.value = this._octaves;
}
```

| 级别 | 倍频程 | 说明 |
|------|--------|------|
| 0 (低) | 2 | 基础噪声，性能最优 |
| 1 (中) | 3 | 平衡质量和性能 |
| 2 (高) | 4 | 最精细的纹理细节 |

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
ui/observatory/js/nebula-background.js
```

### 4.2 导出接口
```javascript
export class NebulaBackground {
  constructor(scene)
  update(dt, elapsed)     // 更新时间 uniform
  setQuality(level)       // 设置质量级别 (0-2)
  dispose()               // 释放资源
}
```

### 4.3 调用方
**被导入于：**
- `ui/observatory/js/main.js` - 主场景类

**调用关系：**
```javascript
// main.js
import { NebulaBackground } from './nebula-background.js';

// 初始化
this._nebula = new NebulaBackground(this._scene);

// 动画循环
this._nebula.update(dt, elapsed);

// 质量调整
this._nebula.setQuality(this._qualityLevel);
```

### 4.4 依赖关系
**导入依赖：**
- `three` - Three.js 核心库

**被依赖：**
- `main.js` - 主场景控制器

## 5. 依赖与外部交互

### 5.1 Three.js 依赖
- `THREE.Scene` - 场景容器（构造函数参数）
- `THREE.SphereGeometry` - 背景球体几何体
- `THREE.ShaderMaterial` - 自定义着色器材质
- `THREE.Mesh` - 背景网格对象
- `THREE.BackSide` - 背面渲染模式

### 5.2 构造函数参数
```javascript
/**
 * @param {THREE.Scene} scene - Three.js 场景对象
 */
constructor(scene) {
  this.uniforms = {
    uTime: { value: 0 },       // 时间（秒）
    uOctaves: { value: 4 },    // 噪声倍频程
  };
  // ...
  scene.add(this.mesh);
}
```

### 5.3 Uniform 变量
| 名称 | 类型 | 说明 |
|------|------|------|
| uTime | float | 经过时间，控制动画速度 |
| uOctaves | float | FBM 噪声层数，控制细节程度 |

## 6. 风险、边界与改进建议

### 6.1 潜在风险

1. **Shader 编译失败**
   - 问题：旧版 GPU 或驱动可能不支持某些 GLSL 特性
   - 建议：添加 Shader 编译错误处理
   ```javascript
   const mat = new THREE.ShaderMaterial({...});
   mat.onCompile = (shader, renderer) => {
     if (shader.program.diagnostics) {
       console.warn('[NebulaBackground] Shader diagnostics:', shader.program.diagnostics);
     }
   };
   ```

2. **性能问题**
   - 问题：4 倍频程 FBM 在低端设备上可能卡顿
   - 建议：根据 GPU 能力自动选择初始质量级别
   ```javascript
   const gl = renderer.getContext();
   const debugInfo = gl.getExtension('WEBGL_debug_renderer_info');
   const rendererName = gl.getParameter(debugInfo.UNMASKED_RENDERER_WEBGL);
   // 根据 rendererName 推断性能级别
   ```

3. **Z-fighting 风险**
   - 问题：球体半径 150 可能与远处场景对象冲突
   - 建议：确保相机 far plane 设置合理

### 6.2 边界条件

1. **时间精度**
   - `uTime` 使用 `elapsed` 时间（秒）
   - 长时间运行（>1 天）浮点精度可能下降
   - 建议：使用 `elapsed % 1000` 循环时间

2. **方向向量**
   - `vWorldPos` 是世界空间位置
   - 归一化后作为方向向量使用
   - 球心位于原点 (0, 0, 0)

3. **颜色范围**
   - 最终颜色值应在 [0, 1] 范围内
   - 加法混合可能导致轻微溢出

### 6.3 改进建议

1. **功能增强**
   ```javascript
   // 建议：添加更多可调节参数
   this.uniforms = {
     uTime: { value: 0 },
     uOctaves: { value: 4 },
     uSpeed: { value: 0.008 },      // 动画速度
     uColorShift: { value: 0 },     // 色相偏移
     uStarDensity: { value: 0.002 }, // 星星密度
   };
   ```

2. **视觉效果优化**
   ```glsl
   // 建议：添加轻微的色差效果
   float aberration = 0.01;
   vec3 bgR = mix(deepBlack, warmNavy, n1 * (0.5 + aberration));
   vec3 bgB = mix(deepBlack, warmNavy, n1 * (0.5 - aberration));
   vec3 bg = vec3(bgR.r, bg.g, bgB.b);
   ```

3. **性能优化**
   - 使用预计算的噪声纹理替代实时 FBM
   - 在静态场景下暂停时间更新
   - 使用 `requestVideoFrameCallback` 同步刷新

4. **可访问性**
   - 添加高对比度模式选项
   - 支持减少动画偏好（`prefers-reduced-motion`）
   ```javascript
   const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
   if (prefersReducedMotion) {
     this.uniforms.uSpeed.value = 0;
   }
   ```

5. **代码质量**
   - 添加 TypeScript 类型定义
   - 提取 Shader 代码到独立 .glsl 文件
   - 添加单元测试（使用 headless-gl）

### 6.4 设计一致性

该模块的颜色方案应与 RuView Foundation 设计系统保持一致：

```javascript
// 参考 main.js 中的颜色常量
const C = {
  bgDeep: 0x080c14,    // 背景色参考
  greenGlow: 0x00d878, // 绿色点缀参考
};
```

当前实现的颜色值（deepBlack: 0x030406, warmNavy: 0x04050a）与 `C.bgDeep` (0x080c14) 略有差异，建议统一以确保视觉一致性。
