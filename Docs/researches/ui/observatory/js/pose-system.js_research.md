# pose-system.js 研究文档

## 1. 场景与职责

`pose-system.js` 是 RuView Observatory 3D 可视化系统的核心姿态生成模块，负责根据人物状态生成 COCO 17 关键点格式的骨骼姿态数据。该模块是一个纯函数式状态机，将抽象的感知数据（姿态类型、运动分数、时间等）转换为具体的 3D 骨骼坐标。

**核心职责：**
- 生成 17 个 COCO 关键点的 3D 坐标
- 支持 8 种姿态类型（站立、行走、躺卧、坐姿、跌倒、下落中、运动、手势、蹲伏）
- 实现基于时间的自然动画（呼吸、微动、周期性运动）
- 提供面向旋转支持
- 纯函数设计，无副作用，便于测试和复用

## 2. 功能点目的

### 2.1 姿态类型支持

| 姿态 | 描述 | 应用场景 |
|------|------|----------|
| standing | 站立，带自然微动 | 一般监测 |
| walking | 行走，带肢体摆动 | 步态分析 |
| lying | 躺卧（仰卧/侧卧） | 睡眠监测 |
| sitting | 坐姿，带偶尔小动作 | 久坐监测 |
| fallen | 跌倒后躺地 | 跌倒检测 |
| falling | 下落过程中 | 跌倒预警 |
| exercising | 运动（深蹲/开合跳） | 健身追踪 |
| gesturing | 手势（挥手/滑动/画圈/指向） | 手势控制 |
| crouching | 蹲伏/潜行 | 入侵检测 |

### 2.2 自然动画效果
- **呼吸动画**：胸部起伏，影响上半身关键点
- **微动效果**：模拟真实人体的自然晃动
- **周期性运动**：行走步态、运动节奏
- **随机扰动**：手指抖动、头部转动等细节

### 2.3 物理合理性
- **关节约束**：基于人体解剖学的位置关系
- **重心调整**：不同姿态的重心偏移
- **地面接触**：脚部始终保持在地面或合理高度

## 3. 具体技术实现

### 3.1 COCO 17 关键点格式

```
0:  nose          鼻子
1:  left_eye      左眼
2:  right_eye     右眼
3:  left_ear      左耳
4:  right_ear     右耳
5:  left_shoulder 左肩
6:  right_shoulder 右肩
7:  left_elbow    左肘
8:  right_elbow   右肘
9:  left_wrist    左手腕
10: right_wrist   右手腕
11: left_hip      左髋
12: right_hip     右髋
13: left_knee     左膝
14: right_knee    右膝
15: left_ankle    左踝
16: right_ankle   右踝
```

### 3.2 姿态生成入口

```javascript
generateKeypoints(person, elapsed, breathPulse) {
  const pose = person.pose || 'standing';
  const pos = person.position || [0, 0, 0];
  const facing = person.facing || 0;
  
  let kps;
  switch (pose) {
    case 'lying':       kps = this.poseLying(px, surfaceY, pz, elapsed, bp); break;
    case 'sitting':     kps = this.poseSitting(px, pz, elapsed, bp); break;
    case 'fallen':      kps = this.poseFallen(px, pz, elapsed); break;
    case 'falling':     kps = this.poseFalling(px, pz, elapsed, person.fallProgress || 0); break;
    case 'exercising':  kps = this.poseExercising(px, pz, elapsed, person.exerciseType, person.exerciseTime); break;
    case 'gesturing':   kps = this.poseGesturing(px, pz, elapsed, person.gestureType, person.gestureIntensity || 0); break;
    case 'crouching':   kps = this.poseCrouching(px, pz, elapsed, bp); break;
    case 'walking':     kps = this.poseWalking(px, pz, elapsed, ms, bp); break;
    case 'standing':
    default:            kps = this.poseStanding(px, pz, elapsed, ms, bp); break;
  }
  
  // 应用面向旋转
  if (Math.abs(facing) > 0.01) {
    this.rotateKps(kps, px, pz, facing);
  }
  return kps;
}
```

### 3.3 站立姿态实现

**动画组件：**
```javascript
poseStanding(px, pz, elapsed, ms, bp) {
  // 慢速重心转移
  const weightShift = Math.sin(elapsed * 0.6) * 0.012;
  
  // 头部自然转动
  const headTurn = Math.sin(elapsed * 0.3) * 0.015;
  const headTilt = Math.cos(elapsed * 0.25) * 0.008;
  
  // 微平衡调整
  const sway = Math.sin(elapsed * 0.8) * 0.005 + weightShift;
  
  // 膝盖交替弯曲
  const leftKneeBend = Math.max(0, Math.sin(elapsed * 0.6)) * 0.015;
  const rightKneeBend = Math.max(0, -Math.sin(elapsed * 0.6)) * 0.015;
  
  return [
    [px + sway + headTurn, 1.72 + bp + headTilt, pz],        // 0 nose
    [px - 0.03 + sway + headTurn, 1.74 + bp + headTilt, pz - 0.02],  // 1 left eye
    // ... 其他关键点
  ];
}
```

**关键点坐标逻辑：**
- 头部高度：1.72m + 呼吸脉冲 + 倾斜
- 肩部高度：1.48m + 呼吸脉冲
- 髋部高度：0.98m + 呼吸脉冲
- 膝盖高度：0.52m + 弯曲偏移
- 脚踝高度：0.04m（地面）

### 3.4 行走姿态实现

**步态周期：**
```javascript
poseWalking(px, pz, elapsed, ms, bp) {
  const speed = Math.min(ms / 100, 2.5);  // 根据运动分数计算速度
  const wp = elapsed * speed * 1.8;        // 步态相位
  const sFactor = Math.min(speed, 1);
  
  // 腿部跨步
  const legStride = Math.sin(wp) * 0.25 * sFactor;
  const legBack = Math.sin(wp + Math.PI) * 0.25 * sFactor;
  const kneeAmt = Math.abs(Math.sin(wp)) * 0.08;
  
  // 手臂摆动（与腿相反）
  const armPhase = Math.sin(wp);
  const armSwingL = -armPhase * 0.3 * sFactor;
  const armSwingR = armPhase * 0.3 * sFactor;
  
  // 躯干扭转
  const torsoTwist = Math.sin(wp) * 0.03 * sFactor;
  
  // 垂直起伏（双频）
  const bob = Math.abs(Math.sin(wp)) * 0.025;
  
  // 头部起伏（滞后）
  const headBob = Math.abs(Math.sin(wp - 0.2)) * 0.015;
  
  return [...];  // 17 个关键点
}
```

### 3.5 跌倒姿态实现

**状态插值：**
```javascript
poseFalling(px, pz, elapsed, progress) {
  const standing = this.poseStanding(px, pz, elapsed, 0, 0);
  const fallen = this.poseFallen(px, pz, elapsed);
  
  // 三次缓入模拟加速
  const t = progress * progress * progress;
  
  // 手臂挥舞
  const flailIntensity = Math.sin(progress * Math.PI) * 0.15;
  const flailL = Math.sin(elapsed * 8 + progress * 5) * flailIntensity;
  const flailR = Math.cos(elapsed * 8 + progress * 5) * flailIntensity;
  
  // 头部后仰
  const headSnap = progress < 0.4 ? Math.sin(progress * Math.PI / 0.4) * 0.06 : 0;
  
  // 插值所有关键点
  const kps = [];
  for (let i = 0; i < 17; i++) {
    kps.push([
      standing[i][0] * (1 - t) + fallen[i][0] * t,
      standing[i][1] * (1 - t) + fallen[i][1] * t,
      standing[i][2] * (1 - t) + fallen[i][2] * t,
    ]);
  }
  
  // 应用头部后仰
  kps[0][1] += headSnap;
  // 应用手臂挥舞...
  
  return kps;
}
```

### 3.6 手势实现

**挥手手势：**
```javascript
_gestureWave(base, px, pz, gt, intensity) {
  const wave = Math.sin(gt * 6) * 0.15 * intensity;           // 主波
  const waveSmooth = Math.sin(gt * 6 + 0.3) * 0.08 * intensity; // 次波
  const shoulderRaise = 0.04 * intensity;
  const elbowPivot = Math.sin(gt * 3) * 0.03 * intensity;
  
  // 肩部抬起
  base[6][1] += shoulderRaise;
  
  // 肘部抬起并旋转
  base[8] = [
    px + 0.32 + elbowPivot,
    1.55 * intensity + 1.18 * (1 - intensity) + shoulderRaise,
    pz + 0.05,
  ];
  
  // 手腕摆动
  base[10] = [
    px + 0.32 + wave + waveSmooth * 0.3,
    1.7 * intensity + 0.92 * (1 - intensity) + shoulderRaise,
    pz + 0.08 + waveSmooth,
  ];
  
  return base;
}
```

### 3.7 面向旋转

```javascript
rotateKps(kps, cx, cz, angle) {
  const cos = Math.cos(angle), sin = Math.sin(angle);
  for (const kp of kps) {
    const dx = kp[0] - cx, dz = kp[2] - cz;
    kp[0] = cx + dx * cos - dz * sin;
    kp[2] = cz + dx * sin + dz * cos;
  }
}
```

**旋转矩阵：**
```
[ cos  -sin ]
[ sin   cos ]
```

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
ui/observatory/js/pose-system.js
```

### 4.2 导出接口
```javascript
export class PoseSystem {
  generateKeypoints(person, elapsed, breathPulse)
  rotateKps(kps, cx, cz, angle)
  
  // 姿态生成方法（内部使用）
  poseStanding(px, pz, elapsed, ms, bp)
  poseWalking(px, pz, elapsed, ms, bp)
  poseLying(px, surfaceY, pz, elapsed, bp)
  poseSitting(px, pz, elapsed, bp)
  poseFallen(px, pz, elapsed)
  poseFalling(px, pz, elapsed, progress)
  poseExercising(px, pz, elapsed, exerciseType, exerciseTime)
  poseGesturing(px, pz, elapsed, gestureType, intensity)
  poseCrouching(px, pz, elapsed, bp)
  
  // 手势子方法
  _gestureWave(base, px, pz, gt, intensity)
  _gestureSwipe(base, px, pz, gt, intensity)
  _gestureCircle(base, px, pz, gt, intensity)
  _gesturePoint(base, px, pz, gt, intensity)
  
  // 运动子方法
  _poseSquats(px, pz, et)
  _poseJumpingJacks(px, pz, et)
}
```

### 4.3 调用方
**被导入于：**
- `ui/observatory/js/main.js` - 主场景类
- `ui/observatory/js/figure-pool.js` - 人物池

**调用关系：**
```javascript
// main.js
import { PoseSystem } from './pose-system.js';
this._poseSystem = new PoseSystem();

// figure-pool.js
import { PoseSystem } from './pose-system.js';
// 通过构造函数传入
constructor(scene, settings, poseSystem) {
  this._poseSystem = poseSystem;
}

// 使用
const kps = this._poseSystem.generateKeypoints(p, elapsed, breathPulse);
```

### 4.4 依赖关系
**导入依赖：**
- 无外部依赖，纯原生 JavaScript

**被依赖：**
- `main.js` - 创建实例
- `figure-pool.js` - 使用生成关键点

## 5. 依赖与外部交互

### 5.1 输入参数

**generateKeypoints 参数：**
```javascript
{
  pose: string,           // 姿态类型
  position: [x, y, z],    // 世界位置
  facing: number,         // 面向角度（弧度）
  motion_score: number,   // 运动分数 (0-255)
  // 姿态特定参数：
  fallProgress: number,   // 跌倒进度 (0-1)
  exerciseType: string,   // 'squats' | 'jumping_jacks'
  exerciseTime: number,   // 运动时间
  gestureType: string,    // 'wave' | 'swipe_left' | 'circle' | 'point'
  gestureIntensity: number // 手势强度 (0-1)
}
```

**breathPulse 参数：**
- 范围：-0.012 到 +0.012
- 计算：`Math.sin(elapsed * Math.PI * 2 * (breathBpm / 60)) * 0.012`
- 用途：模拟呼吸引起的胸部起伏

### 5.2 输出格式

**返回值：**
```javascript
[
  [x, y, z],  // 0: nose
  [x, y, z],  // 1: left_eye
  // ... 共 17 个关键点
]
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

1. **姿态切换跳变**
   - 问题：姿态切换时关键点位置可能突变
   - 建议：在调用方实现姿态间插值
   ```javascript
   // 在 figure-pool.js 中
   if (fig._lastPose !== pose) {
     // 姿态切换时，使用过渡动画
     this._transitionPose(fig, fig._lastPose, pose, elapsed);
   }
   ```

2. **数值稳定性**
   - 问题：`elapsed` 时间累积可能导致浮点精度下降
   - 建议：使用 `elapsed % 1000` 或双精度计算

3. **极端参数**
   - 问题：`motion_score` 为 0 或极大值时的行为
   - 当前处理：`Math.min(ms / 100, 2.5)` 限制速度

4. **并发安全**
   - 问题：虽然纯函数，但返回的数组可被修改
   - 建议：返回深拷贝或冻结对象
   ```javascript
   return Object.freeze(kps.map(kp => Object.freeze([...kp])));
   ```

### 6.2 边界条件

1. **位置边界**
   - 人物位置理论上无限制
   - 建议：在应用层添加边界检查

2. **角度边界**
   - `facing` 角度应为弧度
   - 建议：支持任意值（自动归一化到 0-2π）

3. **呼吸脉冲**
   - 超出范围时可能产生不自然效果
   - 建议：在应用层钳制范围

4. **手势强度**
   - intensity 为 0 时返回基础姿态
   - intensity 为 1 时最大幅度

### 6.3 改进建议

1. **姿态插值系统**
   ```javascript
   // 建议：添加姿态间平滑过渡
   interpolatePoses(fromPose, toPose, t, elapsed) {
     const kps1 = this.generateKeypoints({ pose: fromPose }, elapsed, 0);
     const kps2 = this.generateKeypoints({ pose: toPose }, elapsed, 0);
     return kps1.map((kp, i) => [
       kp[0] * (1 - t) + kps2[i][0] * t,
       kp[1] * (1 - t) + kps2[i][1] * t,
       kp[2] * (1 - t) + kps2[i][2] * t,
     ]);
   }
   ```

2. **更多姿态类型**
   - 跑步（running）
   - 爬行（crawling）
   - 攀爬（climbing）
   - 跳跃（jumping）

3. **更多手势类型**
   - 推（push）
   - 拉（pull）
   - 旋转（rotate）
   - 抓取（grab）

4. **物理约束**
   ```javascript
   // 建议：添加关节角度限制
  _applyJointConstraints(kps) {
     // 限制肘部角度范围
     // 防止不自然的肢体位置
   }
   ```

5. **随机化增强**
   ```javascript
   // 建议：添加个体差异性
   constructor(seed) {
     this._rng = new SeededRandom(seed);
     this._heightVar = 1.7 + (this._rng.next() - 0.5) * 0.1;  // 身高差异
     this._armLengthVar = 0.7 + (this._rng.next() - 0.5) * 0.05;
   }
   ```

6. **代码质量**
   - 添加 TypeScript 类型定义
   - 添加单元测试（验证关键点相对位置合理性）
   - 提取常量到配置对象
   ```javascript
   const BODY_RATIOS = {
     headHeight: 0.25,
     torsoHeight: 0.5,
     upperArmLength: 0.3,
     forearmLength: 0.26,
     thighLength: 0.45,
     shinLength: 0.48,
   };
   ```

### 6.4 人体测量学参考

当前实现使用以下近似值（单位：米）：

| 部位 | 长度/高度 | 说明 |
|------|-----------|------|
| 总身高 | 1.72 | 站立时鼻子高度 |
| 头部 | 0.25 | 鼻子到肩部 |
| 躯干 | 0.50 | 肩部到髋部 |
| 上臂 | 0.30 | 肩部到肘部 |
| 前臂 | 0.26 | 肘部到手腕 |
| 大腿 | 0.46 | 髋部到膝盖 |
| 小腿 | 0.48 | 膝盖到脚踝 |

这些值可根据实际应用场景调整（儿童、老年人、不同体型）。
