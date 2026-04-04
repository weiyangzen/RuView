# ConvergenceEngine 研究文档

## 1. 场景与职责

ConvergenceEngine 是 RuView Observatory 可视化系统的**统计汇聚引擎模块**（Module E），负责在 3D 场景中渲染与 WiFi 感知数据相关的统计可视化元素。该模块将抽象的 CSI（Channel State Information）数据转换为直观的视觉呈现，帮助用户理解信号质量、人员检测状态和运动分类结果。

### 核心职责
- **RSSI 波形可视化**：实时显示信号强度历史波形图
- **人员检测指示**：通过发光球体（orbs）显示检测到的目标数量
- **运动分类显示**：渲染当前运动状态的文字标签
- **跌倒警报**：在检测到跌倒事件时显示红色警报环
- **指标柱状图**：显示置信度、方差、频谱功率等关键指标

---

## 2. 功能点目的

### 2.1 RSSI 波形显示（RSSI Waveform）
**目的**：将接收信号强度指示（RSSI）的历史变化可视化，帮助用户观察信号稳定性。

- 使用 120 个采样点的滚动缓冲区
- 波形范围映射：-80 dBm 到 -20 dBm 映射到 -1.5 到 1.5 的 Y 轴范围
- 使用青色（0x00d4ff）发光线条，带 additive blending 增强视觉效果
- 双层渲染：主波形 + 发光层（glow）增强视觉冲击力

### 2.2 人员检测球体（Person Orbs）
**目的**：直观显示当前检测到的人员数量（最多 4 人）。

- 4 个预分配的球体位置：x 坐标分别为 -2, -0.8, 0.4, 1.6
- 激活状态：透明度 0.7，带脉冲发光效果
- 非激活状态：透明度 0.05，缩小到 0.5 倍
- 每个球体附带 PointLight 光源

### 2.3 分类文字显示（Classification Text）
**目的**：显示当前的运动分类结果。

- 使用 Canvas 动态生成文字纹理
- 支持的状态：active（橙色）、present_still（青色）、absent（灰色）
- 文字样式：24px Courier New，居中显示
- 仅在状态变化时重绘，优化性能

### 2.4 跌倒警报（Fall Alert）
**目的**：在检测到跌倒事件时提供醒目的视觉警报。

- 红色圆环（TorusGeometry），位于 y = -1 平面
- 脉冲动画：透明度 0.3-0.8 波动，缩放 0.9-1.1
- 动画频率：6 Hz 透明度变化，4 Hz 缩放变化

### 2.5 指标柱状图（Metric Bars）
**目的**：显示三个关键指标的可视化数值。

| 指标 | 颜色 | 数据来源 | 归一化方式 |
|------|------|----------|------------|
| CONF（置信度） | 青色 (0x00d4ff) | classification.confidence | 直接使用 0-1 值 |
| VAR（方差） | 紫色 (0x8844ff) | features.variance | 除以 5 后限制到 1 |
| SPEC（频谱功率） | 橙色 (0xff8800) | features.spectral_power | 除以 0.5 后限制到 1 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```javascript
// 输入数据接口（SensingUpdate 的子集）
interface UpdateData {
  features: {
    mean_rssi: number;        // 平均 RSSI，默认 -50
    variance: number;         // 信号方差
    spectral_power: number;   // 频谱功率
  };
  classification: {
    motion_level: string;     // 'active' | 'present_still' | 'absent'
    fall_detected: boolean;   // 跌倒检测标志
    confidence: number;       // 置信度 0-1
  };
  persons: Array<Person>;     // 人员数组
  estimated_persons: number;  // 估计人数
}
```

### 3.2 关键流程

#### 初始化流程（constructor）
1. 创建 Three.js Group 作为容器
2. 初始化 RSSI 波形几何体和材质
3. 创建 4 个人员检测球体及其光源
4. 创建 Canvas 纹理用于分类文字
5. 创建跌倒警报圆环
6. 创建 3 个指标柱状图

#### 更新流程（update）
1. **RSSI 更新**：将新值写入循环缓冲区，更新波形顶点 Y 坐标
2. **人员球体更新**：根据 estimated_persons 设置激活状态
3. **分类文字更新**：状态变化时重绘 Canvas 纹理
4. **警报更新**：根据 fall_detected 设置脉冲动画
5. **柱状图更新**：根据特征值计算高度和透明度

### 3.3 渲染技术细节

**Additive Blending 使用**：
- 波形、发光层、警报环均使用 `THREE.AdditiveBlending`
- 目的：在深色背景上产生发光效果
- 副作用：需要设置 `depthWrite: false` 避免深度冲突

**Canvas 纹理生成**：
```javascript
this._classCanvas = document.createElement('canvas');
this._classCanvas.width = 256;
this._classCanvas.height = 48;
// 使用 2D Context 绘制文字，转换为 Three.js CanvasTexture
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**：`ui/observatory/js/convergence-engine.js` (221 行)

### 4.2 核心类定义
```javascript
export class ConvergenceEngine {
  constructor(scene, panelGroup)  // 行 10-120
  update(dt, elapsed, data)       // 行 122-202
  dispose()                       // 行 204-220
}
```

### 4.3 调用方（上游依赖）
在 `ui/observatory/js/holographic-panel.js` 中被实例化和调用：
- 作为 HolographicPanel 的模块 E 组件
- 每帧调用 `update(dt, elapsed, data)`

### 4.4 关键常量
```javascript
const WAVEFORM_POINTS = 120;  // 行 7，波形采样点数
```

### 4.5 材质颜色定义
```javascript
// 行 26, 36, 52, 88, 105
波形主色: 0x00d4ff (青色)
球体颜色: 0xff8800 (橙色)
警报颜色: 0xff2244 (红色)
柱状图: [0x00d4ff, 0x8844ff, 0xff8800]
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 用途 |
|------|------|------|
| three | npm 模块 | Three.js 核心库，用于 3D 渲染 |

### 5.2 输入数据契约
ConvergenceEngine 期望接收符合以下结构的数据对象：

```javascript
{
  features: {
    mean_rssi?: number,      // 默认 -50
    variance?: number,       // 默认 0
    spectral_power?: number  // 默认 0
  },
  classification: {
    motion_level?: string,   // 默认 'absent'
    fall_detected?: boolean, // 默认 false
    confidence?: number      // 默认 0
  },
  persons?: Array,
  estimated_persons?: number // 默认 0
}
```

### 5.3 场景层级关系
```
Scene
└── panelGroup (传入参数)
    └── ConvergenceEngine.group (THREE.Group)
        ├── _waveform (Line)
        ├── _waveGlow (Line)
        ├── _personOrbs[] (Mesh x4)
        ├── _classSprite (Sprite)
        ├── _alertRing (Mesh)
        └── _metricBars[] (Mesh x3)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **内存泄漏风险**
   - `dispose()` 方法需要被显式调用以释放 GPU 资源
   - 如果场景被销毁但未调用 dispose，材质和几何体将泄漏
   - **建议**：在父组件销毁时确保调用 dispose

2. **Canvas 纹理限制**
   - 文字纹理固定为 256x48 像素
   - 在高 DPI 显示器上可能显得模糊
   - **建议**：根据 devicePixelRatio 动态调整 Canvas 尺寸

3. **硬编码限制**
   - 最多只显示 4 个人员球体（行 49）
   - RSSI 范围硬编码为 -80 到 -20（行 137）
   - **建议**：将这些限制参数化

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| data 为 null/undefined | 使用默认值处理，不会崩溃 |
| estimated_persons > 4 | 只显示前 4 个球体 |
| RSSI 超出 -80 ~ -20 范围 | 波形会超出显示范围 |
| motion_level 为未知值 | 显示为灰色文字 |

### 6.3 改进建议

1. **性能优化**
   - 当前每帧更新所有波形顶点（120 个）
   - 可考虑使用 ShaderMaterial 在 GPU 端处理波形滚动
   - 分类文字更新可添加防抖，避免快速状态切换时的闪烁

2. **功能扩展**
   - 添加 RSSI 数值的数字显示
   - 支持更多运动分类状态的视觉区分
   - 添加历史趋势的小火花线图（sparkline）

3. **可配置性**
   - 将颜色、大小、位置等参数提取为配置选项
   - 支持主题切换（亮色/暗色/高对比度）

4. **可访问性**
   - 添加对色盲友好的配色方案
   - 为警报状态添加音频提示选项

### 6.4 测试建议

```javascript
// 单元测试场景
1. 空数据输入 - 验证默认行为
2. 最大值输入 - 验证边界处理
3. 快速状态切换 - 验证性能表现
4. 长时间运行 - 验证内存稳定性
5. dispose 后重新创建 - 验证资源清理
```
