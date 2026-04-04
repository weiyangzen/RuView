# holographic-panel.js 研究文档

## 1. 场景与职责

`holographic-panel.js` 是 RuView Observatory 3D 可视化系统中的一个 UI 组件模块，负责创建具有科幻全息风格的 3D 面板。该模块主要用于在 3D 场景中显示信息面板，配合其他可视化模块（如 `phase-constellation.js`、`presence-cartography.js`）提供视觉容器。

**核心职责：**
- 创建带有动态边框效果的全息风格 3D 面板
- 提供可自定义的标题显示
- 实现扫描线动画效果增强科技感
- 支持面板朝向相机的自适应旋转

## 2. 功能点目的

### 2.1 全息边框效果
通过自定义 GLSL Shader 实现动态边框渲染：
- **细边框**：使用 `step` 函数在 UV 坐标边缘创建细线边框
- **扫描线**：通过 `fract(uTime * 0.15)` 实现从上到下的循环扫描效果
- **角落装饰**：在面板四角添加额外的视觉强调
- **半透明填充**：面板内部具有微妙的背景填充

### 2.2 标题渲染
使用 Canvas 2D API 动态生成标题纹理：
- 支持自定义颜色匹配面板主题
- 使用等宽字体（Courier New）增强科技感
- 标题以大写形式显示
- 通过 Sprite 方式渲染，始终面向相机

### 2.3 生命周期管理
提供完整的资源管理：
- `update(dt, elapsed)`：更新扫描线动画
- `lookAt(cameraPos)`：使面板朝向相机
- `dispose()`：释放几何体、材质和纹理资源

## 3. 具体技术实现

### 3.1 Shader 实现细节

**顶点着色器 (BORDER_VERTEX)**：
```glsl
varying vec2 vUv;
void main() {
  vUv = uv;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
}
```
- 简单的 MVP 变换
- 传递 UV 坐标到片段着色器

**片段着色器 (BORDER_FRAGMENT)**：
```glsl
uniform float uTime;
uniform vec3 uColor;
varying vec2 vUv;

void main() {
  // 细边框计算
  float bx = step(vUv.x, 0.015) + step(1.0 - 0.015, vUv.x);
  float by = step(vUv.y, 0.02) + step(1.0 - 0.02, vUv.y);
  float border = clamp(bx + by, 0.0, 1.0);
  
  // 扫描线效果
  float scan = smoothstep(0.0, 0.02, abs(vUv.y - fract(uTime * 0.15)));
  
  // 最终颜色合成
  float alpha = max(border * 0.7, fill) * scan;
  gl_FragColor = vec4(uColor, alpha);
}
```

**关键技术点：**
- 使用 `step` 函数实现硬边缘边框
- `smoothstep` 用于扫描线的柔和过渡
- `fract(uTime * 0.15)` 创建周期性扫描动画
- 角落装饰通过 `min(vUv.x, 1.0 - vUv.x)` 计算到边缘的距离

### 3.2 材质配置

```javascript
const borderMat = new THREE.ShaderMaterial({
  vertexShader: BORDER_VERTEX,
  fragmentShader: BORDER_FRAGMENT,
  uniforms: this._uniforms,
  transparent: true,
  side: THREE.DoubleSide,
  depthWrite: false,
  blending: THREE.AdditiveBlending,
});
```

**材质特性：**
- `transparent: true`：启用透明度
- `side: THREE.DoubleSide`：双面渲染，可从任何角度看到面板
- `depthWrite: false`：不写入深度缓冲，避免透明物体排序问题
- `blending: THREE.AdditiveBlending`：加法混合，增强发光效果

### 3.3 标题 Sprite 实现

```javascript
const canvas = document.createElement('canvas');
canvas.width = 512;
canvas.height = 64;
const ctx = canvas.getContext('2d');
ctx.font = '600 28px "Courier New", monospace';
ctx.fillText(opts.title.toUpperCase(), 256, 42);

const tex = new THREE.CanvasTexture(canvas);
const sprite = new THREE.Sprite(spriteMat);
sprite.scale.set(opts.width * 0.8, opts.width * 0.1, 1);
sprite.position.y = opts.height / 2 + 0.3;
```

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
ui/observatory/js/holographic-panel.js
```

### 4.2 导出接口
```javascript
export class HolographicPanel {
  constructor(opts)
  update(dt, elapsed)
  lookAt(cameraPos)
  dispose()
}
```

### 4.3 调用方
当前代码库中未找到直接导入 `HolographicPanel` 的调用方，但根据其设计意图，该模块预期被以下模块使用：
- `phase-constellation.js` - 作为 I/Q 星座图的容器面板
- `presence-cartography.js` - 作为存在感热力图的容器面板
- `vitals-oracle.js` - 作为生命体征显示的容器面板
- `subcarrier-manifold.js` - 作为子载波流形可视化的容器面板

### 4.4 依赖关系
**导入依赖：**
- `three` - Three.js 核心库

**被依赖：**
- 无直接调用方（预期被其他可视化模块使用）

## 5. 依赖与外部交互

### 5.1 构造函数参数
```javascript
{
  position: [x, y, z],  // 面板位置（必需）
  width: number,        // 面板宽度（必需）
  height: number,       // 面板高度（必需）
  title: string,        // 面板标题（可选）
  color: 0x00d4ff      // 主题颜色（可选，默认青色）
}
```

### 5.2 Three.js 依赖
- `THREE.Group` - 面板容器
- `THREE.PlaneGeometry` - 边框几何体
- `THREE.ShaderMaterial` - 自定义着色器材质
- `THREE.CanvasTexture` - 标题纹理
- `THREE.Sprite` - 标题渲染
- `THREE.SpriteMaterial` - 标题材质
- `THREE.Color` - 颜色处理

## 6. 风险、边界与改进建议

### 6.1 潜在风险

1. **资源泄漏风险**
   - 问题：如果 `dispose()` 未被调用，Canvas 纹理和几何体可能造成内存泄漏
   - 建议：在场景卸载时确保调用 `dispose()`

2. **性能问题**
   - 问题：每个面板都创建独立的 Canvas 和 ShaderMaterial
   - 影响：大量面板实例时可能影响性能
   - 建议：考虑材质复用或实例化渲染

3. **移动端兼容性**
   - 问题：自定义 Shader 在某些移动设备上可能表现不一致
   - 建议：添加 WebGL 能力检测和降级方案

### 6.2 边界条件

1. **尺寸限制**
   - 最小有效宽度：约 0.5 单位（标题可读性）
   - 过大尺寸（>10）可能导致扫描线效果不明显

2. **颜色限制**
   - 深色主题在暗背景下效果更好
   - 亮色可能导致加法混合过度曝光

3. **标题长度**
   - Canvas 宽度固定为 512px，过长标题会被截断
   - 建议标题长度不超过 20 个字符

### 6.3 改进建议

1. **功能增强**
   ```javascript
   // 建议添加：
   - 支持多行文本显示
   - 支持图标/图片作为标题前缀
   - 支持面板最小化/最大化动画
   - 支持拖拽交互
   ```

2. **性能优化**
   ```javascript
   // 建议实现材质池：
   class HolographicPanelMaterialPool {
     static getMaterial(color) { /* 复用相同颜色的材质 */ }
     static releaseMaterial(material) { /* 引用计数回收 */ }
   }
   ```

3. **可访问性**
   - 添加 ARIA 标签支持（如果用于 Web 界面）
   - 支持高对比度模式

4. **代码质量**
   - 添加 TypeScript 类型定义
   - 添加单元测试（Shader 输出验证）
   - 添加 JSDoc 文档完善

### 6.4 相关配置
该模块本身无外部配置文件依赖，但颜色主题应与系统主题保持一致：
- 参考 `main.js` 中的 `C` 颜色常量定义
- 建议颜色：`0x00d4ff` (青色), `0x00d878` (绿色), `0xff3040` (红色)
