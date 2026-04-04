# FigurePool 研究文档

## 1. 场景与职责

FigurePool 是 RuView Observatory 的**人体线框渲染池**，负责管理最多 4 个人体模型的生命周期和渲染。该模块将 PoseSystem 生成的关键点数据转换为 Three.js 3D 对象，实现平滑的关节插值、呼吸同步脉冲和姿态自适应的光晕效果。

### 核心职责
- 管理最多 4 个人体线框模型的对象池
- 基于 COCO 17 关键点格式渲染人体骨架
- 实现关节平滑插值（lerp）和次级运动（延迟/过冲）
- 呼吸同步的关节脉冲和光晕效果
- 姿态自适应的光晕形状调整
- 骨骼粗细渐变（躯干粗、四肢细）

---

## 2. 功能点目的

### 2.1 人体线框渲染
**目的**：以科技感的线框形式可视化检测到的人体。

**渲染层次**：
1. **关节（Joints）**：17 个 COCO 关键点，球体表示
2. **骨骼（Bones）**：连接关节的圆柱体，粗细渐变
3. **身体段（Body Segments）**：填充躯干和头部的体积圆柱
4. **光晕（Aura）**：人物周围的圆柱形能量场

### 2.2 平滑动画系统
**目的**：避免关节位置突变，实现自然的运动过渡。

**插值策略**：
- 基础插值因子：0.18（首次出现时为 1.0 立即定位）
- 每关节延迟：0.08-0.20（末端关节延迟更大）
- 过冲效果：基于速度变化添加弹性

**次级运动参数**：
```javascript
SECONDARY_DELAY = [0.12, 0.10, ..., 0.10]  // 17 个关节
OVERSHOOT = [0.02, 0.01, ..., 0.06]        // 末端关节过冲更大
```

### 2.3 呼吸同步效果
**目的**：将生理信号可视化，增强沉浸感。

**同步机制**：
- 输入：`breathPulse = sin(elapsed * 2π * breathBpm/60) * 0.012`
- 关节大小：`scale = base * (1 + |breathPulse| * 3)`
- 发光强度：`emissiveIntensity = base * (1 + |breathPulse| * 8)`
- 光晕透明度：`opacity = base + |breathPulse| * 0.8`

### 2.4 姿态自适应光晕
**目的**：根据人体姿态动态调整光晕形状。

**计算逻辑**：
1. 测量肩宽和踝宽的最大值
2. 测量头顶到脚底的垂直高度
3. 与标准站立姿态（宽 0.44m，高 1.7m）比较
4. 生成缩放因子：`scaleX/Y/Z = ratio * breathMod`

**典型姿态的光晕形状**：
| 姿态 | 宽度比 | 高度比 | 视觉效果 |
|------|--------|--------|----------|
| 站立 | ~1.0 | ~1.0 | 标准圆柱 |
| 蹲下 | ~0.8 | ~0.5 | 矮胖圆柱 |
| 躺下 | ~1.5 | ~0.3 | 扁平椭圆 |
| 运动 | ~1.2 | ~1.1 | 略大圆柱 |

---

## 3. 具体技术实现

### 3.1 COCO 17 关键点定义

```javascript
// 行 16-22
const SKELETON_PAIRS = [
  [0, 1], [0, 2], [1, 3], [2, 4],        // 头部
  [5, 6], [5, 7], [7, 9], [6, 8], [8, 10], // 上肢
  [5, 11], [6, 12], [11, 12],            // 躯干
  [11, 13], [13, 15], [12, 14], [14, 16], // 下肢
];

// 关键点索引
0: 鼻子      1: 左眼      2: 右眼
3: 左耳      4: 右耳      5: 左肩
6: 右肩      7: 左肘      8: 右肘
9: 左腕      10: 右腕     11: 左髋
12: 右髋     13: 左膝     14: 右膝
15: 左踝     16: 右踝
```

### 3.2 骨骼粗细渐变系统

```javascript
// 行 42-65
BONE_TAPER = Map {
  '5-6': 1.4,    // 肩横杆 - 最粗
  '11-12': 1.3,  // 髋横杆
  '5-11': 1.3,   // 左躯干
  '6-12': 1.3,   // 右躯干
  '5-7': 1.0,    // 左上臂
  '6-8': 1.0,    // 右上臂
  '7-9': 0.7,    // 左前臂 - 较细
  '8-10': 0.7,   // 右前臂
  '11-13': 1.1,  // 左大腿
  '12-14': 1.1,  // 右大腿
  '13-15': 0.8,  // 左小腿
  '14-16': 0.8,  // 右小腿
}
```

### 3.3 身体段定义

```javascript
// 行 25-39
BODY_SEGMENT_DEFS = [
  { joints: [5, 11], radius: 0.12 },   // 左躯干
  { joints: [6, 12], radius: 0.12 },   // 右躯干
  { joints: [5, 6], radius: 0.1 },     // 肩横杆
  { joints: [11, 12], radius: 0.1 },   // 髋横杆
  { joints: [5, 7], radius: 0.05 },    // 左上臂
  { joints: [6, 8], radius: 0.05 },    // 右上臂
  { joints: [7, 9], radius: 0.04 },    // 左前臂
  { joints: [8, 10], radius: 0.04 },   // 右前臂
  { joints: [11, 13], radius: 0.07 },  // 左大腿
  { joints: [12, 14], radius: 0.07 },  // 右大腿
  { joints: [13, 15], radius: 0.05 },  // 左小腿
  { joints: [14, 16], radius: 0.05 },  // 右小腿
  { joints: [0, 0], radius: 0.1, isHead: true }, // 头部
];
```

### 3.4 关键渲染流程

#### 初始化流程（_createFigure）
```javascript
1. 创建 THREE.Group
2. 创建 17 个关节球体（SphereGeometry）
   - 鼻子略小（0.7x），其他统一尺寸
   - 关键关节（肩、肘、腕、髋、踝）添加光晕和点光源
3. 创建 16 根骨骼圆柱（CylinderGeometry）
   - 顶部半径 = 基础粗细 * 渐变因子
   - 底部半径 = 顶部 * 0.65
4. 创建 13 个身体段（圆柱或球体）
5. 创建光晕圆柱（Aura）
6. 创建人物点光源
7. 初始化插值状态数组（prevPositions, velocities）
```

#### 更新流程（update -> applyKeypoints）
```javascript
1. 获取当前人数和呼吸脉冲
2. 对每个池中的模型：
   a. 如果有人数据：生成关键点 -> 应用关键点 -> 显示
   b. 如果无人：隐藏 -> 重置初始化标志
```

#### 关键点应用（applyKeypoints）
```javascript
1. 关节更新（17 个）：
   - 计算目标位置
   - 如果是首次：直接复制
   - 否则：lerp 插值 + 延迟因子 + 过冲效果
   - 应用呼吸脉冲到大小和发光

2. 骨骼更新（16 根）：
   - 使用已插值的关节位置
   - 计算长度和方向
   - 更新位置和缩放

3. 身体段更新（13 个）：
   - 头部特殊处理（跟随鼻子关节）
   - 其他使用关节位置计算

4. 光晕更新：
   - 计算髋部中心位置
   - 根据姿态计算形状比例
   - 应用呼吸调制

5. 光源更新：
   - 位置跟随人物
   - 强度基于 glow 设置
```

### 3.5 内存优化

```javascript
// 行 112-114
// 可复用的 Vector3 对象，避免每帧分配
const _vecFrom = new THREE.Vector3();
const _vecTo = new THREE.Vector3();
const _vecTarget = new THREE.Vector3();
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**：`ui/observatory/js/figure-pool.js` (513 行)

### 4.2 导出内容
```javascript
// 行 17, 25, 116
export const SKELETON_PAIRS;     // 骨骼连接定义
export const BODY_SEGMENT_DEFS;  // 身体段定义
export class FigurePool;         // 主类
```

### 4.3 核心类结构

```javascript
export class FigurePool {
  // 属性
  _scene: THREE.Scene
  _settings: object              // 共享设置对象
  _poseSystem: PoseSystem        // 姿态系统实例
  _figures: Array<Figure>        // 4 个人物对象
  _maxFigures: 4

  // 公共方法
  constructor(scene, settings, poseSystem)  // 行 122-129
  get figures()                             // 行 132
  update(data, elapsed)                     // 行 268-291
  applyKeypoints(fig, kps, breathPulse, pos, elapsed, pose)  // 行 302-416
  hide(fig)                                 // 行 469-480
  applyColors(wireColor, jointColor)        // 行 487-512

  // 私有方法
  _build()                                  // 行 136-140
  _createFigure()                           // 行 142-259
  _computeAuraShape(fig, pose, breathPulse) // 行 422-463
}
```

### 4.4 Figure 对象结构

```javascript
{
  group: THREE.Group,           // 根容器
  joints: Array<THREE.Mesh>,    // 17 个关节球体
  bones: Array<{mesh, a, b, taper}>,  // 16 根骨骼
  bodySegments: Array<{mesh, mat, a, b, isHead}>,  // 13 个身体段
  aura: THREE.Mesh,             // 光晕圆柱
  auraMat: THREE.Material,      // 光晕材质
  personLight: THREE.PointLight, // 人物光源
  visible: boolean,
  prevPositions: Array<THREE.Vector3>,  // 17 个
  velocities: Array<THREE.Vector3>,     // 17 个
  _initialized: boolean,
  _lastPose: string,
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 用途 |
|------|------|------|
| three | npm 模块 | Three.js 核心库 |

### 5.2 上游依赖（调用方）

**主调用方**：`ui/observatory/js/main.js`
```javascript
// 行 17
import { FigurePool, SKELETON_PAIRS } from './figure-pool.js';

// 行 107
this._poseSystem = new PoseSystem();
this._figurePool = new FigurePool(this._scene, this.settings, this._poseSystem);

// 行 518（动画循环）
this._figurePool.update(data, elapsed);

// 行 432（颜色更新）
this._figurePool.applyColors(wc, jc);
```

### 5.3 下游依赖（被调用方）

**PoseSystem**：`ui/observatory/js/pose-system.js`
```javascript
// 在 update 中调用
const kps = this._poseSystem.generateKeypoints(p, elapsed, breathPulse);
```

### 5.4 数据契约

**输入数据接口**：
```javascript
{
  persons: [{
    id: string,
    position: [x, y, z],
    motion_score: number,
    pose: 'standing' | 'walking' | 'lying' | 'sitting' | 
          'fallen' | 'falling' | 'exercising' | 'gesturing' | 'crouching',
    facing: number,  // 弧度
    // 姿态特定字段
    fallProgress?: number,
    exerciseType?: string,
    gestureType?: string,
    gestureIntensity?: number,
  }],
  vital_signs: {
    breathing_rate_bpm: number,
  },
  classification: {
    presence: boolean,
  }
}
```

**设置对象结构**：
```javascript
{
  wireColor: number,    // 线框颜色（十六进制）
  jointColor: number,   // 关节颜色（十六进制）
  boneThick: number,    // 骨骼粗细基数
  jointSize: number,    // 关节大小基数
  glow: number,         // 发光强度
  aura: number,         // 光晕基础透明度
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **内存泄漏风险**
   - 几何体和材质在 FigurePool 销毁时未自动清理
   - **建议**：添加 `dispose()` 方法，遍历所有图形释放资源

2. **初始化状态问题**
   - `_initialized` 标志在隐藏时重置（行 479）
   - 如果人物短暂消失后重新出现，会导致位置跳跃
   - **建议**：保留最近位置一段时间，或实现平滑的淡入淡出

3. **姿态检测延迟**
   - `_lastPose` 记录上一帧姿态，但未用于过渡
   - 姿态突变时（如站立->躺下）可能产生不自然的插值
   - **建议**：实现姿态间的过渡动画

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| persons.length > 4 | 只渲染前 4 人 | 多余人员无视觉反馈 |
| persons 为 null/undefined | 隐藏所有人物 | 正常 |
| pose 为未知值 | generateKeypoints 可能失败 | 需要默认姿态 |
| breathPulse 为 NaN | 脉冲效果失效 | 需要输入验证 |
| settings 缺少字段 | 使用 undefined 计算 | 需要默认值保护 |

### 6.3 改进建议

1. **性能优化**
   - 当前每帧更新所有可见人物的 17 个关节
   - 可考虑 LOD 系统：远距离人物降低更新频率
   - 使用 InstancedMesh 批量渲染相同几何体

2. **视觉效果增强**
   - 添加运动轨迹拖尾效果
   - 根据 motion_score 调整光晕颜色（静止=蓝色，运动=橙色）
   - 跌倒检测时添加红色闪烁效果

3. **可配置性**
   - 提取更多参数到 settings（插值速度、过冲强度等）
   - 支持多套配色方案
   - 添加人物高度/体型的随机变化

4. **代码结构优化**
   ```javascript
   // 当前：所有逻辑在 applyKeypoints 中
   // 建议：拆分为更小的专用方法
   _updateJoints(fig, kps, breathPulse, lerpFactor)
   _updateBones(fig, kps)
   _updateBodySegments(fig)
   _updateAura(fig, pose, breathPulse)
   ```

5. **动画系统增强**
   - 实现姿态间的混合过渡（如站立->蹲下）
   - 添加表情/手势的细节动画
   - 支持多人交互的相对位置约束

### 6.4 测试建议

```javascript
// 单元测试场景
1. 空数据输入 - 验证所有人物隐藏
2. 4+ 人员输入 - 验证只显示前 4 人
3. 快速人员切换 - 验证插值平滑
4. 姿态切换 - 验证光晕形状变化
5. 长时间运行 - 验证内存稳定
6. 颜色更新 - 验证所有材质同步
```

### 6.5 与 PoseSystem 的协作优化

当前 FigurePool 与 PoseSystem 的协作是单向的：
```
FigurePool -> PoseSystem.generateKeypoints() -> 关键点
```

建议增强协作：
```
FigurePool <-> PoseSystem
- 传递上一帧关键点用于平滑
- 传递姿态变化速度用于动画混合
- 获取姿态置信度用于视觉反馈
```
