# pose-decoder.js 研究报告

## 场景与职责

`PoseDecoder` 是 RuView 双模态姿态估计系统的姿态解码模块，负责将融合后的 128 维嵌入向量解码为 26 个关键点（17 个 COCO 标准点 + 9 个扩展点）的 2D 坐标。该模块实现了基于运动网格的人体部位跟踪和穿墙持久化功能。

核心职责：
- 嵌入向量解码为人体关键点
- 运动网格驱动的身体部位跟踪
- 身体区域质心计算
- 穿墙跟踪（through-wall tracking）
- 时序平滑和置信度衰减

## 功能点目的

### 1. 运动网格驱动的姿态估计
不同于传统的端到端神经网络，该模块使用运动检测网格来定位身体各部位。

**身体区域划分：**
- Head: 顶部 20% 区域
- Left Arm: 左侧 35%，垂直 10%-60%
- Right Arm: 右侧 35%，垂直 10%-60%
- Torso: 中心 40%，垂直 15%-55%
- Left Leg: 左侧 40%，垂直 50%-100%
- Right Leg: 右侧 40%，垂直 50%-100%

**质心跟踪：**
- 计算每个区域的加权运动质心
- 使用 EMA 平滑质心位置
- 基于质心位置计算关节坐标

### 2. 扩展关键点支持
在标准 COCO 17 关键点基础上扩展 9 个点，支持更精细的手部和脚部姿态。

**扩展点定义：**
- 17-19: 左手手指（拇指、食指、小指）
- 20-22: 右手手指（拇指、食指、小指）
- 23-24: 脚趾（左、右）
- 25: 颈部（双肩中点）

**手指位置计算：**
- 基于手腕-肘部角度
- 考虑手臂抬起程度（hand openness）
- 使用三角函数计算偏移

### 3. 穿墙跟踪
当人物离开视频画面但 CSI 仍能检测到时，继续维持姿态估计。

**实现机制：**
- 记录最后已知的身体状态
- 沿离开方向漂移
- 置信度随时间衰减
- CSI 存在检测可延长跟踪

## 具体技术实现

### 关键数据结构

```javascript
// 关键点定义 (26 个)
const KEYPOINT_NAMES = [
  'nose', 'left_eye', 'right_eye', 'left_ear', 'right_ear',
  'left_shoulder', 'right_shoulder', 'left_elbow', 'right_elbow',
  'left_wrist', 'right_wrist', 'left_hip', 'right_hip',
  'left_knee', 'right_knee', 'left_ankle', 'right_ankle',
  // 扩展点
  'left_thumb', 'left_index', 'left_pinky',
  'right_thumb', 'right_index', 'right_pinky',
  'left_foot_index', 'right_foot_index',
  'neck'
];

// 骨骼连接 (41 对)
const SKELETON_CONNECTIONS = [
  [0, 1], [0, 2], [1, 3], [2, 4],     // 头部
  [0, 25],                            // 鼻子 → 颈部
  [25, 5], [25, 6],                   // 颈部 → 肩膀
  [5, 7], [7, 9],                     // 左臂
  [6, 8], [8, 10],                    // 右臂
  [5, 11], [6, 12],                   // 躯干
  [11, 12],                           // 髋部
  [11, 13], [13, 15],                 // 左腿
  [12, 14], [14, 16],                 // 右腿
  [9, 17], [9, 18], [9, 19],         // 左手
  [10, 20], [10, 21], [10, 22],      // 右手
  [15, 23], [16, 24]                  // 脚部
];

// 身体比例（相对于身高）
const PROPORTIONS = {
  headToShoulder: 0.15,
  shoulderWidth: 0.25,
  shoulderToElbow: 0.18,
  elbowToWrist: 0.16,
  shoulderToHip: 0.30,
  hipWidth: 0.18,
  hipToKnee: 0.24,
  kneeToAnkle: 0.24,
  wristToFinger: 0.09,
  fingerSpread: 0.04,
  thumbAngle: 0.6,      // 弧度
  ankleToToe: 0.06
};

// 嵌入映射（128 维分配）
{
  joints: Array(26),      // 每关节 3 维 (dx, dy, conf)
  scaleDim: 78,           // 身体缩放
  rotDim: 79,             // 旋转
  leanXDim: 80,           // 横向倾斜
  leanYDim: 81            // 前后倾斜
}
```

### 关键流程

**主解码流程 (decode):**
```
输入: embedding, motionRegion, elapsed, csiState
  ↓
检查运动检测状态
  ├─ hasMotion (视频检测到) → _trackFromMotionGrid()
  ├─ hasCsi 或 ghostConfidence > 0.05 → _trackThroughWall()
  └─ 否则 → 淡出处理
  ↓
时序平滑 (EMA)
  ↓
返回关键点数组
```

**运动网格跟踪流程 (_trackFromMotionGrid):**
```
输入: region (含 motionGrid), embedding, elapsed
  ↓
计算身体边界框 (bx, by, bw, bh)
  ↓
_findZoneCentroids() → 6 区域质心
  ↓
EMA 平滑质心位置
  ↓
基于质心和比例计算关节坐标:
  ├─ 头部: 直接使用头部质心
  ├─ 肩膀: 基于躯干中心计算
  ├─ 手臂: 朝向手臂质心延伸
  ├─ 腿部: 朝向腿部质心延伸
  └─ 手指: 基于手腕角度计算
  ↓
_computeEmbeddingStats() → 注意力统计
  ↓
返回 26 个关键点
```

**区域质心计算 (_findZoneCentroids):**
```
输入: grid, cols, rows, bx, by, bw, bh
  ↓
定义 6 个区域的范围 (rMin, rMax, cMin, cMax)
  ↓
遍历网格单元
  ├─ 跳过低运动值 (< 0.005)
  ├─ 映射到世界坐标
  └─ 累加到所属区域
  ↓
计算加权质心 (wx/wt, wy/wt)
  ↓
返回 6 个区域质心
```

**穿墙跟踪流程 (_trackThroughWall):**
```
输入: elapsed, csiState
  ↓
初始化 ghost 状态（首次）
  ↓
计算时间差 dt
  ↓
更新 ghost 置信度:
  csiBoost = min(0.7, csiPresence × 0.8)
  ghostConfidence = max(0.05, confidence × 0.995 - 0.001 + csiBoost × 0.002)
  ↓
沿离开方向漂移:
  x = x + vx × dt × 0.3
  y = y + vy × dt × 0.3
  ↓
应用呼吸动画
  ↓
衰减速度:
  vx *= 0.998, vy *= 0.998
  ↓
返回漂移后的关键点
```

### 核心算法

**手指位置计算：**
```javascript
// 计算手腕-肘部角度
const handAngle = Math.atan2(wristY - elbowY, wristX - elbowX);

// 手指张开程度基于手臂抬起角度
const handOpen = Math.min(1, armRaise × 0.5 + armSpread × 0.5);

// 拇指位置（偏离手腕-肘部轴）
thumbX = wristX + fingerLen × Math.cos(handAngle + thumbAngle) × (0.6 + handOpen × 0.4);
thumbY = wristY + fingerLen × Math.sin(handAngle + thumbAngle) × (0.6 + handOpen × 0.4);

// 食指位置（沿手腕-肘部轴）
indexX = wristX + fingerLen × Math.cos(handAngle) + fingerSpr × handOpen × Math.cos(handAngle + 0.3);
indexY = wristY + fingerLen × Math.sin(handAngle) + fingerSpr × handOpen × Math.sin(handAngle + 0.3);
```

**EMA 平滑：**
```javascript
// 质心平滑系数: 0.3 (30% 旧值, 70% 新值)
this._headCx = 0.3 × old + 0.7 × new;

// 关键点平滑系数: 0.25 (更响应)
rawKeypoints[i].x = 0.25 × smoothed[i].x + 0.75 × raw[i].x;
```

**嵌入统计计算：**
```javascript
// 计算前 82 维的 L2 能量
energy = sqrt(Σ(emb[i]²) for i in 0..81)

// 模拟每关节细化幅度
for each joint:
  dx = tanh(emb[dxDim]) × scale
  dy = tanh(emb[dyDim]) × scale
  totalRefinement += sqrt(dx² + dy²)
```

**身体比例约束：**
```javascript
// 肩膀 Y 坐标
shoulderY = torsoCy - bodyH × 0.08 + breathe;

// 半肩宽
halfW = PROPORTIONS.shoulderWidth × bodyH / 2;

// 肘部位置（朝向手臂质心）
elbowX = shoulderX + (armCx - shoulderX) / dist × elbowLen;
elbowY = shoulderY + (armCy - shoulderY) / dist × elbowLen;
```

## 关键代码路径与文件引用

### 导出内容
```javascript
export const KEYPOINT_NAMES = [...];        // 26 个关键点名称
export const SKELETON_CONNECTIONS = [...];  // 41 对骨骼连接
export class PoseDecoder { ... }
```

### 调用关系
**被调用方：**
- `main.js` 主循环每帧调用：
  - `poseDecoder.decode(fusedEmb, motionRegion, elapsed, csiState)`
- `canvas-renderer.js` 导入：
  - `SKELETON_CONNECTIONS` 用于骨骼渲染

### 嵌入维度映射
```
Dims 0-77:   26 关节 × 3 (dx, dy, confidence_mod)
Dim 78:      身体缩放因子
Dim 79:      身体旋转
Dim 80:      横向倾斜
Dim 81:      前后倾斜
Dims 82-127: 保留（跨模态融合特征）
```

## 依赖与外部交互

### 模块间依赖
```
pose-decoder.js
  ↑ receives: fusedEmb from fusion-engine.js
  ↑ receives: motionRegion from video-capture.js
  ↑ receives: csiState from csi-simulator.js
  ↑ provides: keypoints to canvas-renderer.js
  ↑ exports: SKELETON_CONNECTIONS to canvas-renderer.js
```

### 数据流
```
┌─────────────────┐     ┌─────────────────┐
│  FusionEngine   │────→│   PoseDecoder   │
│  (128-dim emb)  │     │   (decode)      │
└─────────────────┘     └────────┬────────┘
                                 │
┌─────────────────┐              │
│  VideoCapture   │──────────────┤ (motionRegion)
│ (detectMotion)  │              │
└─────────────────┘              │
                                 ↓
┌─────────────────┐     ┌─────────────────┐
│  CsiSimulator   │────→│  keypoints[26]  │
│  (csiPresence)  │     │  (to renderer)  │
└─────────────────┘     └─────────────────┘
```

## 风险、边界与改进建议

### 已知风险

1. **嵌入向量未充分利用**
   - 当前 `_computeEmbeddingStats` 仅计算统计信息，不实际修改关节位置
   - 注释说明：随机权重嵌入会扭曲骨骼，需训练模型后启用
   - 建议添加模型加载检测，条件性启用嵌入细化

2. **身体比例假设**
   - 使用固定比例计算关节位置，未考虑个体差异
   - 儿童、特殊体型可能产生偏差
   - 建议添加身体比例自适应估计

3. **穿墙跟踪漂移**
   - 固定漂移速度 (0.008) 可能不符合实际
   - 无边界检查，可能漂移到画布外
   - 建议添加边界约束和速度自适应

4. **手指检测不稳定**
   - 手指位置基于手臂角度推断，非真实检测
   - 手部闭合时手指位置可能不合理
   - 建议添加手部检测模型

### 边界条件

| 场景 | 行为 |
|------|------|
| 无运动且 CSI 为 0 | 返回空数组 |
| 运动区域为 null | 尝试穿墙跟踪或淡出 |
| 嵌入维度不足 78 | 循环使用维度索引 |
| ghostConfidence < 0.05 | 停止穿墙跟踪 |
| 身体高度 < 0.3 | 使用最小值 0.3 防止除零 |
| 区域无运动 | 使用默认质心位置 |

### 改进建议

1. **嵌入细化启用**
   - 添加模型加载状态检测
   - 训练后启用 `_applyEmbeddingRefinement`
   - 实现渐进式细化权重

2. **身体比例自适应**
   - 基于运动网格估计实际身体比例
   - 添加比例学习机制
   - 支持多人体比例配置

3. **穿墙跟踪改进**
   - 添加边界约束
   - 实现速度自适应（基于 CSI 运动强度）
   - 添加多假设跟踪

4. **手部检测增强**
   - 集成专用手部检测模型
   - 添加手指关键点置信度
   - 支持手势识别

5. **时序一致性**
   - 实现卡尔曼滤波平滑
   - 添加关节角度约束
   - 实现物理合理性检查

6. **可观测性**
   - 添加区域质心可视化
   - 实现嵌入统计实时显示
   - 支持姿态估计调试模式
