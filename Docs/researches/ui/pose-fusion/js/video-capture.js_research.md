# video-capture.js 研究报告

## 场景与职责

`VideoCapture` 是 RuView 双模态姿态估计系统的视频捕获模块，负责通过 `getUserMedia` API 访问摄像头，捕获视频帧并提取 RGB 数据。该模块还提供帧质量评估（亮度、运动检测）和详细的运动区域检测功能。

核心职责：
- 摄像头访问和流控制
- 视频帧捕获和格式转换（RGBA → RGB）
- 帧质量评估（亮度、运动强度）
- 运动区域检测和网格分析
- 退出方向检测（支持穿墙跟踪）

## 功能点目的

### 1. 视频帧捕获
从摄像头获取视频流并提取指定尺寸的 RGB 数据。

**功能特性：**
- 支持自定义分辨率（默认 640×480）
- 自动缩放至 CNN 输入尺寸（56×56）
- RGBA → RGB 格式转换
- 离屏 Canvas 处理（避免 DOM 污染）

### 2. 质量评估
实时评估视频帧质量，为融合引擎提供置信度依据。

**亮度计算：**
- 使用标准亮度公式: `Y = 0.299R + 0.587G + 0.114B`
- 归一化到 [0, 1] 范围
- 低亮度 (< 0.05) 降低视频置信度

**运动检测：**
- 帧间差分计算
- 归一化运动强度 [0, 1]
- 用于触发姿态估计更新

### 3. 运动区域检测
检测运动发生的具体区域和分布，为姿态解码提供空间信息。

**检测输出：**
- 边界框 (x, y, w, h)
- 覆盖率（运动像素占比）
- 运动网格（10×8 单元格强度）
- 运动质心
- 退出方向（左/右/上/下）

**应用场景：**
- 驱动 `PoseDecoder` 的身体区域跟踪
- 触发 `CsiSimulator` 的人体存在更新
- 支持穿墙跟踪的退出方向判断

## 具体技术实现

### 关键数据结构

```javascript
// 帧捕获结果
{
  rgb: Uint8Array,        // RGB 像素数据 (H×W×3)
  width: number,          // 图像宽度
  height: number,         // 图像高度
  motion: number,         // 运动强度 [0,1]
  brightness: number      // 亮度 [0,1]
}

// 运动区域检测结果
{
  detected: boolean,      // 是否检测到运动
  x: number,             // 边界框左 (归一化)
  y: number,             // 边界框上 (归一化)
  w: number,             // 边界框宽 (归一化)
  h: number,             // 边界框高 (归一化)
  coverage: number,      // 运动像素占比
  motionGrid: Float32Array[][],  // 10×8 运动强度网格
  gridCols: 10,
  gridRows: 8,
  motionCx: number,      // 运动质心 X
  motionCy: number,      // 运动质心 Y
  exitDirection: string | null  // 'left'|'right'|'up'|'down'
}

// 内部状态
{
  video: HTMLVideoElement,
  stream: MediaStream,
  offscreen: HTMLCanvasElement,
  offCtx: CanvasRenderingContext2D,
  prevFrame: Uint8Array,       // 上一帧 RGB
  motionScore: number,
  brightnessScore: number,
  _lastDetected: object        // 最后检测信息
}
```

### 关键流程

**初始化流程 (start):**
```
输入: constraints (可选)
  ↓
合并默认约束:
  video: { width: 640, height: 480, facingMode: 'user', frameRate: 30 }
  audio: false
  ↓
调用 getUserMedia()
  ↓
绑定流到 video 元素
  ↓
等待视频播放
  ↓
设置离屏 Canvas 尺寸
  ↓
返回成功/失败
```

**帧捕获流程 (captureFrame):**
```
输入: targetW, targetH (默认 56×56)
  ↓
检查 isActive
  ↓
调整离屏 Canvas 尺寸
  ↓
drawImage(video, 0, 0, targetW, targetH)
  ↓
getImageData() → RGBA
  ↓
遍历像素:
  ├─ 提取 R, G, B
  ├─ 存入 rgb 数组
  ├─ 累加亮度 (0.299R + 0.587G + 0.114B)
  └─ 与 prevFrame 比较差值
  ↓
计算 brightnessScore 和 motionScore
  ↓
保存当前帧到 prevFrame
  ↓
返回帧数据对象
```

**运动区域检测流程 (detectMotionRegion):**
```
输入: targetW, targetH
  ↓
检查 isActive 和 prevFrame
  ↓
绘制当前帧到离屏 Canvas
  ↓
获取 RGBA 数据
  ↓
初始化:
  minX=targetW, minY=targetH, maxX=0, maxY=0
  motionGrid[8][10] = 0
  motionCxSum=0, motionCySum=0, motionWeightSum=0
  ↓
双重循环遍历像素:
  ├─ 计算与 prevFrame 的差值
  ├─ 若差值 > 阈值 (25×3):
  │   ├─ 更新边界框
  │   ├─ 累加运动像素数
  │   └─ 累加质心权重
  ├─ 计算网格单元索引
  └─ 累加单元格运动强度
  ↓
detected = motionPixels > (总面积 × 0.02)
  ↓
计算运动质心
  ↓
检测退出方向（基于质心位置）
  ├─ motionCx < 0.1 → 'left'
  ├─ motionCx > 0.9 → 'right'
  ├─ motionCy < 0.1 → 'up'
  └─ motionCy > 0.9 → 'down'
  ↓
保存到 _lastDetected
  ↓
返回运动区域对象
```

### 核心算法

**亮度计算：**
```javascript
const lum = 0.299 * r + 0.587 * g + 0.114 * b;
brightnessSum += lum;
// 归一化
brightnessScore = brightnessSum / (pixels * 255);
```

**运动检测：**
```javascript
const diff = Math.abs(r - pr) + Math.abs(g - pg) + Math.abs(b - pb);
if (diff > threshold * 3) {  // threshold = 25
  motionPixels++;
  // 更新边界框...
}
// 归一化
motionScore = Math.min(1, motionSum / (pixels * 100));
```

**运动网格计算：**
```javascript
const gridCols = 10;
const gridRows = 8;
const cellW = targetW / gridCols;
const cellH = targetH / gridRows;

const gc = Math.min(Math.floor(x / cellW), gridCols - 1);
const gr = Math.min(Math.floor(y / cellH), gridRows - 1);
const intensity = diff / (3 * 255);  // 归一化 0-1
motionGrid[gr][gc] += intensity / (cellW * cellH);
```

**退出方向检测：**
```javascript
let exitDirection = null;
if (detected && motionCx < 0.1) exitDirection = 'left';
else if (detected && motionCx > 0.9) exitDirection = 'right';
else if (detected && motionCy < 0.1) exitDirection = 'up';
else if (detected && motionCy > 0.9) exitDirection = 'down';
```

**加权质心计算：**
```javascript
if (diff > threshold) {
  motionCxSum += x * diff;
  motionCySum += y * diff;
  motionWeightSum += diff;
}
// 归一化
const motionCx = motionWeightSum > 0 ? 
  motionCxSum / (motionWeightSum * targetW) : 0.5;
```

## 关键代码路径与文件引用

### 调用关系
**被调用方：**
- `main.js` 主循环每帧调用：
  - `videoCapture.captureFrame(56, 56)` - 获取 CNN 输入
  - `videoCapture.detectMotionRegion(56, 56)` - 获取运动区域
  - `videoCapture.start()` - 启动摄像头
  - `videoCapture.isActive` - 检查状态

**导出：**
```javascript
export class VideoCapture { ... }
```

### 配置参数
```javascript
// 默认约束
const defaultConstraints = {
  video: {
    width: { ideal: 640 },
    height: { ideal: 480 },
    facingMode: 'user',
    frameRate: { ideal: 30 }
  },
  audio: false
};

// 运动检测阈值
const threshold = 25;  // RGB 差值阈值

// 检测灵敏度
const minCoverage = 0.02;  // 最小 2% 像素运动
```

### 模块间依赖
```
video-capture.js
  ↑ used by: main.js
  ↑ provides: frame to cnn-embedder.js (visualCnn)
  ↑ provides: motionRegion to pose-decoder.js
  ↑ provides: personState to csi-simulator.js
```

## 依赖与外部交互

### 浏览器 API
- `navigator.mediaDevices.getUserMedia`: 摄像头访问
- `HTMLVideoElement`: 视频播放
- `HTMLCanvasElement`: 离屏渲染
- `CanvasRenderingContext2D`: 2D 绘图
  - `drawImage()`: 视频帧绘制
  - `getImageData()`: 像素提取

### 安全要求
- `getUserMedia` 需要 HTTPS 或 localhost
- 需要用户授权摄像头权限
- 不支持 iframe 跨域（除非有适当权限策略）

### 数据流
```
┌─────────────────┐
│   Webcam        │
│  (USB/Built-in) │
└────────┬────────┘
         │ MediaStream
         ↓
┌─────────────────┐
│  VideoCapture   │
│  (this module)  │
└────────┬────────┘
         │
    ┌────┴────┬──────────────┐
    ↓         ↓              ↓
┌────────┐ ┌──────────┐ ┌──────────┐
│capture │ │ detect   │ │ quality  │
│Frame   │ │ Motion   │ │ metrics  │
└───┬────┘ └────┬─────┘ └────┬─────┘
    │           │            │
    ↓           ↓            ↓
┌────────┐ ┌──────────┐ ┌──────────┐
│visual  │ │ pose     │ │ fusion   │
│Cnn     │ │ decoder  │ │ engine   │
└────────┘ └──────────┘ └──────────┘
```

## 风险、边界与改进建议

### 已知风险

1. **性能瓶颈**
   - `getImageData()` 每帧读取像素，CPU 密集
   - 双重遍历像素（捕获 + 运动检测）效率低
   - 建议合并循环或使用 WebGL 加速

2. **内存分配频繁**
   - 每帧创建新的 `Uint8Array` 和 `ImageData`
   - GC 压力可能导致掉帧
   - 建议实现对象池复用

3. **分辨率限制**
   - 固定缩放至 56×56 可能丢失细节
   - 高分辨率摄像头未充分利用
   - 建议实现自适应分辨率

4. **运动检测敏感**
   - 固定阈值 (25) 可能不适应所有光照条件
   - 噪声可能触发误检测
   - 建议添加自适应阈值

### 边界条件

| 场景 | 行为 |
|------|------|
| 摄像头访问被拒绝 | 返回 false，显示错误信息 |
| 浏览器不支持 getUserMedia | 抛出异常，需调用方处理 |
| 视频未就绪 | `isActive` 返回 false |
| 目标尺寸为 0 | 返回 null 或空数组 |
| 无前一帧 | motionScore = 0 |
| 运动像素 < 2% | detected = false |

### 改进建议

1. **性能优化**
   - 使用 WebGL 进行 GPU 加速的帧处理
   - 实现 SIMD 优化的像素遍历
   - 使用 `OffscreenCanvas` 在 Worker 中处理

2. **内存管理**
   - 实现 `Uint8Array` 对象池
   - 复用 `ImageData` 对象
   - 使用 `Transferable Objects` 避免拷贝

3. **质量改进**
   - 实现自适应运动阈值
   - 添加噪声抑制（时域滤波）
   - 支持 HDR 视频处理

4. **功能扩展**
   - 支持多摄像头切换
   - 添加人脸检测预筛选
   - 实现背景减除算法

5. **可观测性**
   - 添加帧率统计
   - 实现质量指标日志
   - 支持视频录制回放

6. **兼容性**
   - 添加降级到 `<canvas>` 截图
   - 支持 `ImageCapture` API（若可用）
   - 处理各种摄像头纵横比
