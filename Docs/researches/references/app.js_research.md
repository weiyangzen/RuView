# WiFi DensePose Application JavaScript 研究文档

## 场景与职责

`app.js` 是 WiFi DensePose 项目的前端交互核心脚本，负责提供用户友好的 Web 界面来展示和演示 WiFi 人体姿态估计系统。该文件作为前端演示应用的核心，实现了以下场景：

1. **硬件可视化面板**：展示 WiFi 天线阵列（3x3）的交互式可视化，模拟 CSI（Channel State Information）数据的实时显示
2. **实时信号演示**：通过 Canvas 动画展示 WiFi 信号处理流程，包括幅度和相位信号的动态渲染
3. **人体姿态可视化**：使用 Canvas 绘制人体骨架模型，模拟 DensePose 算法的输出结果
4. **架构流程展示**：提供系统架构步骤的交互式高亮功能

该文件服务于研究演示、教育展示和系统原型验证场景，是连接后端算法与用户界面的关键桥梁。

## 功能点目的

### 1. 标签页切换系统 (`initTabs`)
- **目的**：实现单页应用（SPA）风格的多视图导航
- **功能**：在硬件面板、演示、架构等不同功能模块间平滑切换
- **技术**：基于 DOM 的 class 操作实现无刷新页面切换

### 2. 硬件交互面板 (`initHardware`)
- **目的**：模拟 WiFi 天线阵列的交互式控制
- **功能**：
  - 点击天线切换激活状态
  - 实时更新 CSI 数据显示（幅度和相位）
  - 模拟真实 CSI 数据的随机波动
- **意义**：帮助用户理解 3x3 MIMO 天线配置的工作原理

### 3. 实时演示系统 (`initDemo`)
- **目的**：提供完整的端到端演示流程
- **核心组件**：
  - **信号动画**：使用正弦波叠加模拟 CSI 信号波形
  - **姿态动画**：15 个关键点的人体骨架模型，包含骨骼连接和动态微动
  - **DensePose 可视化**：使用渐变填充模拟人体部位分割
  - **实时指标**：信号强度、延迟、检测人数、置信度等动态更新

### 4. 架构交互 (`initArchitecture`)
- **目的**：可视化展示系统处理流程
- **功能**：点击架构步骤卡片时高亮显示当前步骤

## 具体技术实现

### 关键数据结构

```javascript
// 人体关键点定义 (COCO 格式简化版)
const keyPoints = [
    { x: 200, y: 70 },   // 0: Head
    { x: 200, y: 100 },  // 1: Neck
    { x: 200, y: 150 },  // 2: Torso
    { x: 160, y: 100 },  // 3: Left shoulder
    { x: 120, y: 130 },  // 4: Left elbow
    { x: 100, y: 160 },  // 5: Left hand
    { x: 240, y: 100 },  // 6: Right shoulder
    { x: 280, y: 130 },  // 7: Right elbow
    { x: 300, y: 160 },  // 8: Right hand
    { x: 180, y: 200 },  // 9: Left hip
    { x: 170, y: 250 },  // 10: Left knee
    { x: 160, y: 290 },  // 11: Left foot
    { x: 220, y: 200 },  // 12: Right hip
    { x: 230, y: 250 },  // 13: Right knee
    { x: 240, y: 290 }   // 14: Right foot
];

// 骨骼连接关系
const connections = [
    [0, 1],   // Head to neck
    [1, 2],   // Neck to torso
    [1, 3],   // Neck to left shoulder
    [3, 4],   // Left shoulder to left elbow
    [4, 5],   // Left elbow to left hand
    [1, 6],   // Neck to right shoulder
    [6, 7],   // Right shoulder to right elbow
    [7, 8],   // Right elbow to right hand
    [2, 9],   // Torso to left hip
    [9, 10],  // Left hip to left knee
    [10, 11], // Left knee to left foot
    [2, 12],  // Torso to right hip
    [12, 13], // Right hip to right knee
    [13, 14], // Right knee to right foot
    [9, 12]   // Left hip to right hip
];

// 身体部位分段 (用于 DensePose UV 映射可视化)
const segments = [
    [0, 1, 6, 3],   // Head and shoulders
    [1, 2, 12, 9],  // Torso
    [3, 4, 5, 3],   // Left arm
    [6, 7, 8, 6],   // Right arm
    [9, 10, 11, 9], // Left leg
    [12, 13, 14, 12] // Right leg
];
```

### 关键流程

#### 1. CSI 信号动画流程
```javascript
function startSignalAnimation() {
    // 使用双重正弦波叠加生成模拟信号
    // 幅度信号：sin(x * 0.05 + time) * 30 + sin(x * 0.02 + time * 1.5) * 15
    // 相位信号：cos(x * 0.03 + time * 0.8) * 20 + cos(x * 0.01 + time * 0.5) * 25
    // 帧率控制：30 FPS
}
```

#### 2. 人体姿态动画流程
```javascript
function startPoseAnimation() {
    // 1. 为每个关键点添加基于时间的微动偏移
    //    xOffset = sin(time + index * 0.2) * 2
    //    yOffset = cos(time + index * 0.2) * 2
    
    // 2. 绘制骨骼连接线（使用青色 #1FB8CD）
    
    // 3. 绘制关键点（使用橙色 #FFC185）
    
    // 4. 绘制身体部位分段（带渐变填充和透明度）
}
```

#### 3. CSI 数据更新流程
```javascript
function updateCSIDisplay() {
    // 1. 检查是否有激活的天线
    // 2. 生成随机幅度值：0.5 ~ 0.9
    // 3. 生成随机相位值：0.5π ~ 2.0π
    // 4. 更新进度条宽度和数值显示
    // 5. 每秒更新一次（setInterval 1000ms）
}
```

### 动画技术细节

| 组件 | 技术 | 帧率 | 渲染方式 |
|------|------|------|----------|
| 信号波形 | Canvas 2D Path | 30 FPS | requestAnimationFrame |
| 人体骨架 | Canvas 2D Path + Arc | 30 FPS | requestAnimationFrame |
| 身体分段 | Canvas 2D Gradient Fill | 30 FPS | requestAnimationFrame |
| CSI 数值 | DOM 更新 | 1 FPS | setInterval |
| 指标面板 | DOM 更新 | 0.5 FPS | setTimeout |

### 颜色方案

```javascript
// 品牌配色
const colors = {
    primary: '#1FB8CD',    // 青色 - 信号、骨骼
    secondary: '#FFC185',  // 橙色 - 相位、关键点
    accent: '#5D878F',     // 深青灰 - 强调
    background: 'rgba(0, 0, 0, 0.2)'  // 半透明黑
};
```

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/references/app.js` - 主入口文件

### 依赖文件
- 需要配合 HTML 文件使用（包含 `.nav-tab`, `.tab-content`, `.antenna` 等 DOM 元素）
- 依赖 CSS 样式定义（`.active`, `.highlight`, `.status--success` 等类名）

### 相关实现文件
- `/home/sansha/Github/RuView/references/wifi_densepose_pytorch.py` - 后端 PyTorch 实现
- `/home/sansha/Github/RuView/references/script_6.py` - DensePose-RCNN NumPy 原型
- `/home/sansha/Github/RuView/references/script_5.py` - 完整 WiFi DensePose 系统

## 依赖与外部交互

### 外部依赖
| 依赖类型 | 名称 | 用途 |
|----------|------|------|
| Browser API | `document.querySelectorAll` | DOM 元素选择 |
| Browser API | `document.getElementById` | 元素获取 |
| Browser API | `requestAnimationFrame` | 流畅动画 |
| Browser API | `CanvasRenderingContext2D` | 2D 渲染 |
| Browser API | `setInterval` / `setTimeout` | 定时更新 |

### 事件监听
```javascript
// DOM 事件
document.addEventListener('DOMContentLoaded', init);  // 初始化
tab.addEventListener('click', switchTab);             // 标签切换
antenna.addEventListener('click', toggleAntenna);     // 天线切换
startButton.addEventListener('click', startDemo);     // 演示开始
stopButton.addEventListener('click', stopDemo);       // 演示停止
stepCard.addEventListener('click', highlightStep);    // 架构步骤
```

### 与后端交互（设计层面）
当前实现为纯前端演示，实际部署时预期与以下后端组件交互：
- WebSocket 连接接收实时 CSI 数据
- REST API 获取姿态估计结果
- WebRTC 流式传输处理后的视频

## 风险、边界与改进建议

### 当前限制与风险

1. **纯模拟实现**
   - 所有数据均为随机生成，未连接真实 CSI 数据源
   - 姿态动画为预定义模式，非真实算法输出
   - **风险**：用户可能误解为真实系统演示

2. **性能瓶颈**
   - 双 Canvas 同时动画可能在高负载下掉帧
   - 30 FPS 的动画在低端设备上可能卡顿
   - **边界**：未实现自适应帧率调整

3. **硬编码配置**
   - 关键点坐标、连接关系均为硬编码
   - 颜色方案、尺寸参数不可配置
   - **风险**：难以适配不同场景需求

4. **浏览器兼容性**
   - 使用较新的 ES6+ 语法
   - 依赖 Canvas 2D API
   - **边界**：未测试 IE/旧版浏览器兼容性

### 改进建议

#### 短期优化
1. **添加真实数据连接**
   ```javascript
   // 建议实现 WebSocket 连接
   const ws = new WebSocket('ws://localhost:8080/csi-stream');
   ws.onmessage = (event) => {
       const csiData = JSON.parse(event.data);
       updateRealCSIDisplay(csiData);
   };
   ```

2. **性能优化**
   - 使用 `OffscreenCanvas` 进行后台渲染
   - 实现 FPS 自适应降级（30fps → 15fps）
   - 添加 `will-change` CSS 属性优化动画

3. **配置化改造**
   ```javascript
   const CONFIG = {
       keypoints: { count: 17, format: 'COCO' },
       animation: { fps: 30, enableSmoothing: true },
       colors: { primary: '#1FB8CD', secondary: '#FFC185' }
   };
   ```

#### 中期改进
1. **模块化重构**
   ```javascript
   // 建议拆分为独立模块
   import { CSIVisualizer } from './modules/csi.js';
   import { PoseRenderer } from './modules/pose.js';
   import { DemoController } from './modules/demo.js';
   ```

2. **状态管理**
   - 引入轻量级状态管理（如 Redux Toolkit 或 Zustand）
   - 实现演示状态持久化

3. **响应式设计**
   - 添加 Canvas 尺寸自适应
   - 支持移动端触摸交互

#### 长期规划
1. **WebGL 渲染**
   - 迁移到 Three.js 或原生 WebGL
   - 支持 3D 人体模型展示
   - 实现更真实的 DensePose UV 映射可视化

2. **实时推理集成**
   - 集成 TensorFlow.js 或 ONNX Runtime Web
   - 实现浏览器端模型推理
   - 支持真实 CSI 到姿态的端到端演示

3. **可访问性增强**
   - 添加 ARIA 标签支持
   - 实现键盘导航
   - 提供高对比度模式

### 测试建议

```javascript
// 单元测试示例
describe('CSIDisplay', () => {
    test('should update amplitude display', () => {
        updateCSIDisplay();
        expect(document.querySelector('.csi-value').textContent).toMatch(/\d+\.\d+/);
    });
    
    test('should handle antenna toggle', () => {
        const antenna = document.querySelector('.antenna');
        antenna.click();
        expect(antenna.classList.contains('active')).toBe(true);
    });
});
```

---

**文档版本**: 1.0  
**研究日期**: 2026-04-05  
**文件大小**: 13,565 bytes  
**代码行数**: 384 lines
