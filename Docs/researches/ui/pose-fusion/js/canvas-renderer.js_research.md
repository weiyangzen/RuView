# canvas-renderer.js 研究报告

## 场景与职责

`CanvasRenderer` 是 RuView 双模态姿态估计演示的渲染引擎，负责将处理后的数据可视化到 HTML5 Canvas 上。该模块处于渲染管线末端，接收来自 `PoseDecoder` 的关键点和 `CsiSimulator` 的热图数据，将其绘制为直观的可视化界面。

核心职责：
- 骨骼关键点与连接线的可视化渲染
- CSI (Channel State Information) 幅度热图绘制
- 嵌入空间 (Embedding Space) 的 2D 投影可视化
- 支持双模态（Video/CSI）的不同颜色主题

## 功能点目的

### 1. 骨骼渲染 (drawSkeleton)
将 26 个关键点（17 个 COCO 关键点 + 9 个扩展手/脚关键点）渲染为带发光效果的骨骼图。

**颜色编码系统：**
- 绿色主题 (`color: 'green'`): Video 模式 - 表示视觉检测
- 琥珀色主题 (`color: 'amber'`): CSI 模式 - 表示 WiFi 信号检测
- 洋红色 (`#ff6ef0`): 手指关键点
- 青色 (`#6ef0ff`): 脚趾关键点
- 白色 (`#ffffff`): 颈部关键点

**视觉效果：**
- 双层渲染：先绘制发光层 (glow)，再绘制实体层
- 置信度透明度：根据关键点置信度动态调整透明度
- 关节大小动态变化：基于置信度计算半径

### 2. CSI 热图渲染 (drawCsiHeatmap)
将 CSI 幅度数据渲染为时频热图，X 轴表示子载波，Y 轴表示时间。

**颜色映射：**
- 深蓝 → 青色 → 绿色 → 黄色 → 红色（低幅度到高幅度）
- 使用分段线性插值实现平滑过渡

### 3. 嵌入空间可视化 (drawEmbeddingSpace)
将 128 维嵌入向量投影到 2D 平面，展示 Video、CSI、Fused 三种模态的轨迹。

**投影方法：**
- 稀疏随机投影：选取固定维度组合计算 X/Y 坐标
- 自动缩放：根据数据范围动态调整显示比例
- 轨迹连线：连接历史点形成运动轨迹
- 最新点高亮：带发光效果的脉冲点

## 具体技术实现

### 关键数据结构

```javascript
// 关键点格式
{
  x: number,        // 归一化坐标 [0,1]
  y: number,        // 归一化坐标 [0,1]
  confidence: number // 置信度 [0,1]
}

// 热图数据格式
{
  data: Float32Array,  // 幅度值数组
  width: number,       // 子载波数量
  height: number       // 时间帧数
}

// 嵌入点格式
{
  video: Array<[x, y]>, // Video 模态轨迹
  csi: Array<[x, y]>,   // CSI 模态轨迹
  fused: Array<[x, y]>  // 融合模态轨迹
}
```

### 关键流程

**骨骼渲染流程：**
1. 清空画布
2. 遍历 `SKELETON_CONNECTIONS` 绘制肢体（先发光层后实体层）
3. 遍历关键点绘制关节（双层渲染）
4. 绘制置信度标签和可见关节计数

**热图渲染流程：**
1. 清空画布
2. 计算单元格尺寸
3. 双重循环遍历热图数据
4. 调用 `_heatmapColor()` 进行颜色映射
5. 绘制坐标轴标签

**嵌入空间渲染流程：**
1. 绘制背景网格
2. 计算数据范围并自动缩放
3. 分别绘制 Video/CSI/Fused 轨迹
4. 绘制图例

### 核心算法

**热图颜色映射 (_heatmapColor):**
```javascript
// 4 段分段线性插值
val < 0.25: 深蓝 → 青色
val < 0.50: 青色 → 绿色
val < 0.75: 绿色 → 黄色
val >= 0.75: 黄色 → 红色
```

**自动缩放计算：**
```javascript
maxExtent = max(|x|, |y|) across all points
scale = 0.42 / maxExtent  // 填充约 84% 的半宽
```

## 关键代码路径与文件引用

### 内部依赖
- 从 `pose-decoder.js` 导入 `SKELETON_CONNECTIONS` (骨骼连接定义)

### 调用关系
**被调用方：**
- `main.js` 中的主循环调用：
  - `renderer.drawSkeleton()` - 每帧渲染骨骼
  - `renderer.drawCsiHeatmap()` - 每帧渲染 CSI 热图
  - `renderer.drawEmbeddingSpace()` - 每帧渲染嵌入空间

### 颜色配置
```javascript
this.colors = {
  joint:      '#00d878',  // 主关节颜色
  jointGlow:  'rgba(0, 216, 120, 0.4)',
  limb:       '#3eff8a',  // 主肢体颜色
  limbGlow:   'rgba(62, 255, 138, 0.15)',
  csiJoint:   '#ffb020',  // CSI 模式关节
  csiLimb:    '#ffc850',  // CSI 模式肢体
  fused:      '#00e5ff',  // 融合模态
  videoEmb:   '#00e5ff',  // Video 嵌入
  csiEmb:     '#ffb020',  // CSI 嵌入
  fusedEmb:   '#00d878',  // 融合嵌入
}
```

## 依赖与外部交互

### 浏览器 API
- `CanvasRenderingContext2D`: 2D 渲染上下文
- `CanvasRenderingContext2D.getImageData()`: 像素操作（间接依赖）

### 模块间依赖
```
canvas-renderer.js
  ↑ imports: SKELETON_CONNECTIONS from pose-decoder.js
  ↑ used by: main.js (主循环)
```

### 样式依赖
- 依赖 `css/style.css` 中的 CSS 变量定义
- 使用 JetBrains Mono 字体进行标签渲染

## 风险、边界与改进建议

### 已知风险

1. **性能瓶颈**
   - 每帧双重循环遍历所有关键点和连接
   - 热图渲染使用 `fillRect` 逐像素绘制，大数据量时性能下降
   - 嵌入空间轨迹保留 50 个历史点，内存占用线性增长

2. **坐标系混淆**
   - 输入坐标为归一化 [0,1]，需乘以 canvas 尺寸转换
   - Video 使用镜像翻转 (`scaleX(-1)`)，可能导致坐标方向混淆

3. **颜色硬编码**
   - 所有颜色值硬编码在类中，不支持主题切换
   - 对比度可能不满足无障碍访问标准

### 边界条件

| 场景 | 行为 |
|------|------|
| 空关键点数组 | 清空画布后返回，不渲染 |
| 低置信度关键点 (< 0.3) | 跳过渲染，不计入可见关节数 |
| 热图数据缺失 | 显示 "Waiting for CSI data..." |
| 嵌入点越界 | 自动裁剪，不绘制超出范围的点 |
| Canvas 尺寸为 0 | 渲染结果为空，无错误处理 |

### 改进建议

1. **性能优化**
   - 热图渲染使用 `ImageData` 直接操作像素缓冲区，避免 `fillRect` 调用开销
   - 实现脏区域检测，仅重绘变化区域
   - 使用 `OffscreenCanvas` 进行后台渲染

2. **可访问性**
   - 添加高对比度模式支持
   - 为色盲用户提供替代颜色方案
   - 添加键盘导航支持

3. **功能扩展**
   - 支持导出渲染结果为图片/视频
   - 添加 3D 骨骼渲染模式
   - 实现实时 FPS 图表叠加

4. **代码质量**
   - 将颜色配置提取为可配置参数
   - 添加 TypeScript 类型定义
   - 实现单元测试（使用 canvas mock）
