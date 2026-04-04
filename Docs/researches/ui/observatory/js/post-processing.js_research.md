# post-processing.js 研究文档

## 1. 场景与职责

`post-processing.js` 是 RuView Observatory 3D 可视化系统的后期处理模块，负责在渲染完成后应用视觉效果增强。该模块基于 Three.js 的 EffectComposer 实现，提供光晕（Bloom）、暗角（Vignette）、色差（Chromatic Aberration）和颗粒（Grain）等电影级视觉效果。

**核心职责：**
- 实现绿色线框光晕效果（Bloom）
- 添加温暖暗角增强视觉焦点
- 边缘色差模拟镜头光学效果
- 胶片颗粒感增强质感
- 支持动态质量调整

## 2. 功能点目的

### 2.1 光晕效果 (Bloom)
- **目的**：突出绿色线框骨骼的发光效果
- **实现**：使用 UnrealBloomPass 提取高亮区域并模糊扩散
- **参数**：强度、半径、阈值可调

### 2.2 暗角效果 (Vignette)
- **目的**：将视觉焦点引向画面中心
- **实现**：自定义 Shader，从中心向边缘渐变变暗
- **风格**：温暖色调暗角，符合 Foundation 美学

### 2.3 色差效果 (Chromatic Aberration)
- **目的**：模拟真实镜头边缘的 RGB 分离
- **实现**：根据距离中心的距离偏移 R/B 通道采样
- **强度**：非常微妙（0.0005-0.0015），避免过度失真

### 2.4 颗粒效果 (Grain)
- **目的**：添加胶片质感，减少数字画面的"干净"感
- **实现**：基于时间的伪随机噪声叠加
- **强度**：极低（0.01-0.03），几乎不可察觉但增强质感

### 2.5 温暖色调
- **目的**：在阴影区域添加轻微暖色调
- **实现**：根据亮度调整 RGB 通道偏移
- **效果**：营造温暖、舒适的视觉氛围

## 3. 具体技术实现

### 3.1 EffectComposer 链

```javascript
constructor(renderer, scene, camera) {
  this.composer = new EffectComposer(renderer);
  
  // Pass 1: 渲染场景
  this.composer.addPass(new RenderPass(scene, camera));
  
  // Pass 2: 光晕效果
  this._bloomPass = new UnrealBloomPass(
    new THREE.Vector2(size.x, size.y),
    0.08,   // strength
    0.2,    // radius
    0.6     // threshold
  );
  this.composer.addPass(this._bloomPass);
  
  // Pass 3: 暗角 + 色差 + 颗粒
  this._vignettePass = new ShaderPass(VignetteShader);
  this.composer.addPass(this._vignettePass);
}
```

### 3.2 自定义暗角 Shader

**Uniform 定义：**
```glsl
uniform sampler2D tDiffuse;     // 输入纹理
uniform float uTime;            // 时间
uniform float uVignetteStrength; // 暗角强度
uniform float uChromaticStrength; // 色差强度
uniform float uGrainStrength;   // 颗粒强度
uniform float uWarmth;          // 温暖度
```

**片段着色器逻辑：**
```glsl
void main() {
  vec2 uv = vUv;
  vec2 center = uv - 0.5;
  float dist = length(center);
  
  // 1. 色差效果（仅边缘）
  vec2 offset = center * dist * uChromaticStrength;
  float r = texture2D(tDiffuse, uv + offset).r;
  float g = texture2D(tDiffuse, uv).g;
  float b = texture2D(tDiffuse, uv - offset * 0.5).b;
  vec3 color = vec3(r, g, b);
  
  // 2. 暗角效果
  float vignette = 1.0 - dist * dist * uVignetteStrength * 1.8;
  color *= vignette;
  
  // 3. 温暖色调（阴影区域）
  float luma = dot(color, vec3(0.299, 0.587, 0.114));
  color.r += (1.0 - luma) * uWarmth * 0.5;
  color.g += (1.0 - luma) * uWarmth * 0.2;
  
  // 4. 颗粒效果
  float grain = (rand(uv * uTime * 0.01) - 0.5) * uGrainStrength;
  color += grain;
  
  gl_FragColor = vec4(color, 1.0);
}
```

### 3.3 伪随机函数

```glsl
float rand(vec2 co) {
  return fract(sin(dot(co, vec2(12.9898, 78.233))) * 43758.5453);
}
```
- 基于 sin 和 fract 的经典伪随机
- 输入坐标和时间确保每帧不同

### 3.4 质量级别实现

```javascript
setQuality(level) {
  if (level === 0) {
    // 低质量：禁用效果
    this._bloomPass.strength = 0;
    this._vignettePass.uniforms.uChromaticStrength.value = 0;
    this._vignettePass.uniforms.uGrainStrength.value = 0;
  } else if (level === 1) {
    // 中质量：降低效果
    this._bloomPass.strength = 0.6;
    this._vignettePass.uniforms.uChromaticStrength.value = 0.001;
    this._vignettePass.uniforms.uGrainStrength.value = 0.02;
  } else {
    // 高质量：完整效果
    this._bloomPass.strength = 1.0;
    this._vignettePass.uniforms.uChromaticStrength.value = 0.0015;
    this._vignettePass.uniforms.uGrainStrength.value = 0.03;
  }
}
```

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
ui/observatory/js/post-processing.js
```

### 4.2 导出接口
```javascript
export class PostProcessing {
  constructor(renderer, scene, camera)
  update(elapsed)                    // 更新时间 uniform
  render()                           // 执行后期处理渲染
  resize(width, height)              // 调整大小
  setQuality(level)                  // 设置质量级别 (0-2)
  dispose()                          // 释放资源
}
```

### 4.3 调用方
**被导入于：**
- `ui/observatory/js/main.js` - 主场景类
- `ui/observatory/js/hud-controller.js` - 设置控制

**调用关系：**
```javascript
// main.js
import { PostProcessing } from './post-processing.js';

this._postProcessing = new PostProcessing(
  this._renderer, 
  this._scene, 
  this._camera
);

// 动画循环
this._postProcessing.update(elapsed);
this._postProcessing.render();

// 质量调整
this._postProcessing.setQuality(this._qualityLevel);

// hud-controller.js
this._bindRange('opt-bloom', 'bloom', v => { 
  obs._postProcessing._bloomPass.strength = v; 
});
this._bindRange('opt-bloom-radius', 'bloomRadius', v => { 
  obs._postProcessing._bloomPass.radius = v; 
});
this._bindRange('opt-bloom-thresh', 'bloomThresh', v => { 
  obs._postProcessing._bloomPass.threshold = v; 
});
this._bindRange('opt-vignette', 'vignette', v => { 
  obs._postProcessing._vignettePass.uniforms.uVignetteStrength.value = v; 
});
this._bindRange('opt-grain', 'grain', v => { 
  obs._postProcessing._vignettePass.uniforms.uGrainStrength.value = v; 
});
this._bindRange('opt-chromatic', 'chromatic', v => { 
  obs._postProcessing._vignettePass.uniforms.uChromaticStrength.value = v; 
});
```

### 4.4 依赖关系
**导入依赖：**
- `three` - Three.js 核心库
- `three/addons/postprocessing/EffectComposer.js`
- `three/addons/postprocessing/RenderPass.js`
- `three/addons/postprocessing/UnrealBloomPass.js`
- `three/addons/postprocessing/ShaderPass.js`

**被依赖：**
- `main.js` - 主场景
- `hud-controller.js` - 设置控制

## 5. 依赖与外部交互

### 5.1 Three.js 依赖
- `THREE.EffectComposer` - 后期处理合成器
- `THREE.RenderPass` - 场景渲染通道
- `THREE.UnrealBloomPass` - 光晕效果
- `THREE.ShaderPass` - 自定义 Shader 通道
- `THREE.Vector2` - 2D 向量

### 5.2 构造函数参数
```javascript
/**
 * @param {THREE.WebGLRenderer} renderer - WebGL 渲染器
 * @param {THREE.Scene} scene - Three.js 场景
 * @param {THREE.Camera} camera - 相机
 */
constructor(renderer, scene, camera) {
  // ...
}
```

### 5.3 Uniform 变量

| 名称 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| tDiffuse | sampler2D | - | 输入纹理（自动设置） |
| uTime | float | 0 | 经过时间（秒） |
| uVignetteStrength | float | 0.5 | 暗角强度 |
| uChromaticStrength | float | 0.0015 | 色差强度 |
| uGrainStrength | float | 0.03 | 颗粒强度 |
| uWarmth | float | 0.08 | 温暖色调强度 |

### 5.4 默认设置值

参考 `hud-controller.js` 中的 `DEFAULTS`：
```javascript
export const DEFAULTS = {
  bloom: 0.08,
  bloomRadius: 0.2,
  bloomThresh: 0.6,
  vignette: 0.25,
  grain: 0.01,
  chromatic: 0.0005,
  // ...
};
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

1. **性能开销**
   - 问题：UnrealBloomPass 使用高斯模糊，计算量大
   - 影响：在低端设备上可能显著降低 FPS
   - 建议：提供禁用 Bloom 的选项

2. **Shader 编译失败**
   - 问题：自定义 Shader 可能在某些 GPU 上编译失败
   - 建议：添加编译错误处理和降级方案
   ```javascript
   try {
     this._vignettePass = new ShaderPass(VignetteShader);
   } catch (e) {
     console.warn('[PostProcessing] Shader compilation failed, using fallback');
     this._vignettePass = null;
   }
   ```

3. **分辨率变化**
   - 问题：窗口大小变化时 Bloom 分辨率可能不匹配
   - 当前处理：`resize()` 方法更新分辨率
   - 建议：确保在 `window.resize` 事件中调用

4. **内存泄漏**
   - 问题：EffectComposer 可能持有大量纹理引用
   - 建议：确保调用 `dispose()` 清理资源

### 6.2 边界条件

1. **强度范围**
   - Bloom 强度：0-3（超过 3 可能过度曝光）
   - 暗角强度：0-1（超过 1 中心也会变暗）
   - 色差强度：0-0.01（超过 0.01 明显失真）
   - 颗粒强度：0-0.1（超过 0.1 过于明显）

2. **Bloom 阈值**
   - 范围：0-1
   - 低阈值：更多区域产生光晕
   - 高阈值：仅最亮区域产生光晕

3. **时间精度**
   - `uTime` 使用 `elapsed` 时间
   - 长时间运行可能导致浮点精度下降
   - 建议：使用 `elapsed % 1000`

### 6.3 改进建议

1. **更多后期效果**
   ```javascript
   // 建议：添加色调映射
   import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';
   this.composer.addPass(new OutputPass());
   
   // 建议：添加 SSAO
   import { SSAOPass } from 'three/addons/postprocessing/SSAOPass.js';
   this._ssaoPass = new SSAOPass(scene, camera);
   ```

2. **动态效果**
   ```javascript
   // 建议：根据场景动态调整
   update(elapsed, data) {
     this._vignettePass.uniforms.uTime.value = elapsed;
     
     // 检测到跌倒时增强暗角
     if (data?.classification?.fall_detected) {
       this._vignettePass.uniforms.uVignetteStrength.value = 
         THREE.MathUtils.lerp(current, 0.7, 0.1);
     }
   }
   ```

3. **性能优化**
   - 使用半分辨率进行 Bloom 计算
   - 添加效果开关（完全禁用后期处理）
   - 使用 `requestVideoFrameCallback` 同步刷新

4. **代码质量**
   - 添加 TypeScript 类型定义
   - 提取 Shader 代码到独立文件
   - 添加单元测试（使用 headless-gl）

5. **可配置性**
   ```javascript
   // 建议：支持运行时加载自定义 Shader
   loadCustomShader(shaderCode) {
     const customPass = new ShaderPass({
       uniforms: { ... },
       vertexShader: defaultVertexShader,
       fragmentShader: shaderCode,
     });
     this.composer.addPass(customPass);
   }
   ```

### 6.4 预设配置

参考 `hud-controller.js` 中的预设：

| 预设 | Bloom | 暗角 | 颗粒 | 色差 | 特点 |
|------|-------|------|------|------|------|
| foundation | 0.08 | 0.25 | 0.01 | 0.0005 | 默认平衡 |
| cinematic | 1.2 | 0.7 | 0.04 | 0.002 | 电影感 |
| minimal | 0.3 | 0.2 | 0 | 0 | 简洁 |
| neon | 2.5 | 0.6 | 0.02 | 0.004 | 赛博朋克 |
| tactical | 0.5 | 0.4 | 0.04 | 0.001 | 军事风格 |
| medical | 0.6 | 0.3 | 0.01 | 0.0005 | 医疗监测 |

### 6.5 移动端优化

```javascript
// 建议：检测移动设备并自动调整
const isMobile = /Android|webOS|iPhone|iPad|iPod/i.test(navigator.userAgent);
if (isMobile) {
  this._bloomPass.strength *= 0.5;
  this._bloomPass.radius *= 0.5;
  this._vignettePass.uniforms.uGrainStrength.value = 0;
}
```
