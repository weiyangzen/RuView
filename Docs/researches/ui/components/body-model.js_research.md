# body-model.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
body-model.js 是 WiFi-DensePose 3D 可视化系统的**核心人体模型渲染模块**，负责将 DensePose 算法输出的 2D/3D 关键点数据转换为可视化的 3D 人体骨骼模型。

### 1.2 核心职责
- **3D 人体建模**: 使用 Three.js 构建参数化的人体骨骼和肢体模型
- **姿态更新**: 将 COCO 17 关键点格式转换为 3D 关节位置
- **多目标跟踪**: 支持同时渲染多个人体（最多 6 人）
- **置信度可视化**: 通过颜色温度反映检测置信度
- **DensePose 部位激活**: 高亮显示被感知的身体部位

### 1.3 在系统架构中的位置
```
┌─────────────────────────────────────────────────────────────┐
│                WiFi DensePose 3D Visualization              │
├─────────────────────────────────────────────────────────────┤
│  viz.html (3D 可视化页面)                                    │
│       └── Scene (scene.js)                                  │
│               ├── Environment (environment.js)              │
│               ├── BodyModelManager (本模块)                 │
│               │       └── BodyModel (本模块)                │
│               └── SignalVisualization (signal-viz.js)       │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 调用方
- **viz.html**: 主可视化页面，创建 `BodyModelManager` 实例
- **DataProcessor**: 处理后的姿态数据传入 `update()` 方法

---

## 2. 功能点目的

### 2.1 人体模型构建
| 组件 | 几何体 | 用途 |
|------|--------|------|
| 关节 (Joints) | SphereGeometry | 表示骨骼连接点（肩、肘、腕等） |
| 肢体 (Limbs) | CylinderGeometry | 连接关节的骨骼段 |
| 骨骼线 (Bones) | LineSegments | 可视化骨架结构 |
| 部位发光 (Part Glows) | SphereGeometry | DensePose 部位激活指示 |

### 2.2 坐标系映射
```
COCO 17 关键点 (2D 归一化坐标) 
    │
    ▼ 转换
Three.js 3D 世界坐标 (Y-up, 米为单位)
    │
    ├── x: (val - 0.5) * 4  → 左右方向 (-2m ~ +2m)
    ├── y: 基于脚踝的相对高度 → 上下方向
    └── z: mapZ(k.x) * 0.2   → 前后深度
```

### 2.3 多目标管理
- **最大人数**: 6 人（`maxModels = 6`）
- **超时清理**: 3 秒未更新自动移除（`inactiveTimeout = 3000ms`）
- **ID 追踪**: 通过 `personId` 关联连续帧的同一人

---

## 3. 具体技术实现

### 3.1 类结构
```javascript
export class BodyModel {
  static PARTS = { ... }           // DensePose 24 部位 ID 定义
  static BONE_CONNECTIONS = [ ... ] // 骨骼连接关系
  
  constructor()                    // 初始化 Three.js Group，构建人体
  _createMaterials()               // 创建材质（关节、肢体、头部、骨骼线）
  _buildBody()                     // 构建默认 T-pose 人体
  _createLimb(from, to, radius)    // 创建肢体圆柱
  _createBoneLines()               // 创建骨骼线
  _createPartGlows()               // 创建部位发光指示器
  
  updateFromKeypoints(kp, conf)    // 从 COCO 关键点更新姿态
  activateParts(partConfidences)   // 激活 DensePose 部位
  update(delta)                    // 每帧平滑动画更新
  
  _updateBoneLines()               // 更新骨骼线位置
  _updateMaterialColors()          // 根据置信度更新颜色
}

export class BodyModelManager {
  constructor(scene)               // 初始化管理器
  update(personsData, delta)       // 更新所有人体模型
  getActiveCount()                 // 获取当前活跃人数
  getAverageConfidence()           // 获取平均置信度
  dispose()                        // 清理所有资源
}
```

### 3.2 关键数据结构

#### 3.2.1 DensePose 24 部位定义
```javascript
static PARTS = {
  TORSO_BACK: 1,           TORSO_FRONT: 2,
  RIGHT_HAND: 3,           LEFT_HAND: 4,
  LEFT_FOOT: 5,            RIGHT_FOOT: 6,
  RIGHT_UPPER_LEG_BACK: 7, LEFT_UPPER_LEG_BACK: 8,
  RIGHT_UPPER_LEG_FRONT: 9, LEFT_UPPER_LEG_FRONT: 10,
  // ... 共 24 个部位
  HEAD_RIGHT: 23,          HEAD_LEFT: 24
};
```

#### 3.2.2 骨骼连接关系
```javascript
static BONE_CONNECTIONS = [
  // 脊柱
  ['pelvis', 'spine'], ['spine', 'chest'], ['chest', 'neck'], ['neck', 'head'],
  // 左臂
  ['chest', 'left_shoulder'], ['left_shoulder', 'left_elbow'], ['left_elbow', 'left_wrist'],
  // 右臂
  ['chest', 'right_shoulder'], ['right_shoulder', 'right_elbow'], ['right_elbow', 'right_wrist'],
  // 左腿
  ['pelvis', 'left_hip'], ['left_hip', 'left_knee'], ['left_knee', 'left_ankle'],
  // 右腿
  ['pelvis', 'right_hip'], ['right_hip', 'right_knee'], ['right_knee', 'right_ankle']
];
```

#### 3.2.3 默认 T-pose 关节位置（米）
```javascript
const defaultJoints = {
  head:            { x: 0,    y: 1.70, z: 0 },
  neck:            { x: 0,    y: 1.55, z: 0 },
  chest:           { x: 0,    y: 1.35, z: 0 },
  spine:           { x: 0,    y: 1.10, z: 0 },
  pelvis:          { x: 0,    y: 0.90, z: 0 },
  left_shoulder:   { x: -0.22, y: 1.48, z: 0 },
  right_shoulder:  { x:  0.22, y: 1.48, z: 0 },
  left_elbow:      { x: -0.45, y: 1.20, z: 0 },
  right_elbow:     { x:  0.45, y: 1.20, z: 0 },
  // ... 共 16 个关节
};
```

### 3.3 关键算法

#### 3.3.1 关键点到 3D 位置映射
```javascript
updateFromKeypoints(keypoints, personConfidence) {
  // 1. 置信度阈值过滤
  this.confidence = personConfidence || 0;
  this.isVisible = this.confidence > 0.15;
  
  // 2. 坐标转换函数
  const mapX = (val) => (val - 0.5) * 4;  // [0,1] -> [-2, 2] 米
  const mapY = (val) => {
    // 基于脚踝位置计算相对高度
    const groundRef = Math.max(kp[15]?.y || 0.95, kp[16]?.y || 0.95);
    return (groundRef - val) * scale * 1.75;
  };
  
  // 3. 计算人体中心（中髋位置）
  const midHipX = this._avgCoord(kp, [11, 12], 'x');
  const centerX = midHipX !== null ? mapX(midHipX) : 0;
  
  // 4. 更新各关节目标位置
  updateJoint('left_shoulder', 5);   // COCO index 5
  updateJoint('right_shoulder', 6);  // COCO index 6
  // ... 其他关节
  
  // 5. 设置模型世界位置
  this.group.position.x = centerX;
}
```

#### 3.3.2 肢体圆柱定位算法
```javascript
_positionLimb(mesh, from, to, length) {
  // 1. 计算中点位置
  const mid = {
    x: (from.x + to.x) / 2,
    y: (from.y + to.y) / 2,
    z: (from.z + to.z) / 2
  };
  mesh.position.set(mid.x, mid.y, mid.z);
  
  // 2. 计算旋转（从 Y 轴对齐到目标方向）
  const dir = new THREE.Vector3(to.x - from.x, to.y - from.y, to.z - from.z).normalize();
  const up = new THREE.Vector3(0, 1, 0);
  
  if (Math.abs(dir.dot(up)) < 0.999) {
    const quat = new THREE.Quaternion();
    quat.setFromUnitVectors(up, dir);
    mesh.quaternion.copy(quat);
  }
  
  // 3. 缩放圆柱长度
  mesh.scale.y = length / mesh.geometry.parameters.height;
}
```

#### 3.3.3 平滑动画插值
```javascript
update(delta) {
  // 指数平滑插值
  const lerpFactor = 1 - Math.pow(0.001, delta);
  
  // 关节位置插值
  for (const [name, joint] of Object.entries(this.joints)) {
    const target = this.targetPositions[name];
    const current = this.currentPositions[name];
    
    current.x += (target.x - current.x) * lerpFactor;
    current.y += (target.y - current.y) * lerpFactor;
    current.z += (target.z - current.z) * lerpFactor;
    
    joint.position.set(current.x, current.y, current.z);
  }
  
  // 更新肢体位置和旋转
  for (const limb of Object.values(this.limbs)) {
    const from = this.currentPositions[limb.from];
    const to = this.currentPositions[limb.to];
    this._positionLimb(limb.mesh, from, to, length);
  }
}
```

#### 3.3.4 置信度驱动的颜色映射
```javascript
_updateMaterialColors() {
  const conf = this.confidence;
  // 色调映射：蓝色(低置信度) -> 青色 -> 绿色(高置信度)
  const hue = 0.55 - conf * 0.25;
  const saturation = 0.8;
  const lightness = 0.35 + conf * 0.2;
  
  // 应用到所有关节和肢体材质
  for (const joint of Object.values(this.joints)) {
    joint.material.color.setHSL(hue, saturation, lightness);
    joint.material.opacity = 0.5 + conf * 0.5;
  }
}
```

### 3.4 部位发光系统
```javascript
_createPartGlows() {
  const partRegions = {
    torso: { 
      pos: [0, 1.2, 0], 
      scale: [0.2, 0.3, 0.1], 
      parts: [1, 2]  // DensePose 部位 ID
    },
    left_upper_arm: { 
      pos: [-0.35, 1.35, 0], 
      scale: [0.06, 0.15, 0.06], 
      parts: [15, 17] 
    },
    // ... 其他部位
  };
  
  // 创建半透明发光网格
  const glowGeom = new THREE.SphereGeometry(1, 8, 8);
  for (const [name, region] of Object.entries(partRegions)) {
    const mat = new THREE.MeshBasicMaterial({
      color: 0x00ffcc,
      transparent: true,
      opacity: 0,  // 默认隐藏
      depthWrite: false
    });
    // ...
  }
}

// 根据感知数据激活部位
activateParts(partConfidences) {
  for (const [partId, mesh] of Object.entries(this.partMeshes)) {
    const conf = partConfidences[partId] || 0;
    mesh.material.opacity = conf * 0.4;
    // 颜色温度：蓝色(低) -> 青色 -> 绿色 -> 黄色 -> 橙色(高)
    const hue = (1 - conf) * 0.55;
    mesh.material.color.setHSL(hue, 1.0, 0.5 + conf * 0.2);
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图
```
body-model.js
├── THREE (全局对象，来自 CDN)
│   ├── Group
│   ├── Mesh
│   ├── SphereGeometry
│   ├── CylinderGeometry
│   ├── BufferGeometry
│   ├── LineSegments
│   ├── MeshPhongMaterial
│   ├── LineBasicMaterial
│   ├── MeshBasicMaterial
│   ├── Quaternion
│   └── Vector3
└── viz.html (调用方)
    └── scene.js
```

### 4.2 关键代码位置

| 功能 | 行号 | 代码片段 |
|------|------|----------|
| 部位定义 | 6-31 | `static PARTS` |
| 骨骼连接 | 34-56 | `static BONE_CONNECTIONS` |
| 构造函数 | 58-82 | `constructor()` |
| 材质创建 | 84-121 | `_createMaterials()` |
| 人体构建 | 123-195 | `_buildBody()` |
| 肢体创建 | 197-231 | `_createLimb()`, `_positionLimb()` |
| 姿态更新 | 291-422 | `updateFromKeypoints()` |
| 平滑动画 | 450-486 | `update()` |
| 颜色更新 | 505-538 | `_updateMaterialColors()` |
| 部位激活 | 438-447 | `activateParts()` |
| 管理器 | 565-645 | `BodyModelManager` |

### 4.3 调用链
```
viz.html
    │
    ├── import { BodyModel, BodyModelManager } from './components/body-model.js'
    │
    └── init()
            │
            ├── state.bodyModelManager = new BodyModelManager(state.scene.getScene())
            │
            └── mainUpdate(delta, elapsed)
                    │
                    └── state.bodyModelManager.update(vizData.persons, delta)
                            │
                            ├── 遍历 persons
                            │       ├── model = new BodyModel()  // 新人
                            │       ├── model.updateFromKeypoints(person.keypoints, conf)
                            │       └── model.activateParts(person.body_parts)
                            │
                            ├── model.update(delta)  // 平滑动画
                            │
                            └── 清理超时模型
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### Three.js
- **来源**: CDN (`https://unpkg.com/three@0.160.0/build/three.min.js`)
- **使用方式**: 全局 `window.THREE` 对象
- **核心类**:
  - `THREE.Group`: 场景图节点
  - `THREE.Mesh`: 可渲染对象
  - `THREE.SphereGeometry`: 关节几何体
  - `THREE.CylinderGeometry`: 肢体几何体
  - `THREE.Quaternion`: 旋转计算

### 5.2 输入数据格式

#### COCO 17 关键点格式
```javascript
[
  { x: 0.5, y: 0.3, confidence: 0.95 },  // 0: nose
  { x: 0.48, y: 0.28, confidence: 0.92 }, // 1: left_eye
  // ... 共 17 个点
]
```

#### DensePose 部位置信度
```javascript
{
  1: 0.8,   // TORSO_BACK 置信度
  2: 0.75,  // TORSO_FRONT 置信度
  15: 0.6,  // LEFT_UPPER_ARM_FRONT
  // ... 部位 ID -> 置信度
}
```

### 5.3 数据流
```
┌─────────────────────────────────────────────────────────────┐
│                    Data Sources                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   WebSocket  │  │   Demo Data  │  │   CSI Data   │       │
│  │   Server     │  │   Generator  │  │   Processor  │       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘       │
└─────────┼─────────────────┼─────────────────┼───────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│                  DataProcessor                              │
│              (data-processor.js)                            │
│  - processMessage()                                         │
│  - generateDemoData()                                       │
└─────────────────────────┬───────────────────────────────────┘
                          │ persons: [{id, keypoints, confidence, body_parts}]
                          ▼
┌─────────────────────────────────────────────────────────────┐
│               BodyModelManager                              │
│              (body-model.js)                                │
│  - update(personsData, delta)                               │
│  - models: Map<personId, BodyModel>                         │
└─────────────────────────┬───────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │ BodyModel  │  │ BodyModel  │  │ BodyModel  │
   │  person_1  │  │  person_2  │  │  person_n  │
   └────────────┘  └────────────┘  └────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存管理
```javascript
// 当前 dispose 实现
dispose() {
  this.group.traverse((child) => {
    if (child.geometry) child.geometry.dispose();
    if (child.material) {
      if (Array.isArray(child.material)) {
        child.material.forEach(m => m.dispose());
      } else {
        child.material.dispose();
      }
    }
  });
}

// 风险：BufferGeometry 的 attribute buffers 可能未完全释放
// 建议：显式释放 attributes
if (child.geometry.attributes.position) {
  child.geometry.attributes.position.array = null;
}
```

#### 6.1.2 深度计算精度
- **问题**: `mapZ(k.x) * 0.2` 的深度估计过于简化
- **影响**: 多人场景可能出现深度排序错误
- **建议**: 结合多视角 CSI 数据进行真实深度估计

#### 6.1.3 动画抖动
- **问题**: 关键点置信度波动导致位置突变
- **影响**: 低置信度时模型抖动明显
- **建议**: 添加速度平滑或卡尔曼滤波

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 关键点全部缺失 | 模型隐藏 | 无 |
| 部分关键点缺失 | 使用默认位置 | 姿态可能不自然 |
| 超过 6 人 | 截断处理 | 第 7 人及以后被忽略 |
| 快速移动 | 插值延迟 | 可能滞后于真实动作 |
| 多人 ID 切换 | 模型重新创建 | 视觉上的"闪现" |

### 6.3 改进建议

#### 6.3.1 性能优化
1. **InstancedMesh**: 多人场景使用实例化渲染
   ```javascript
   // 当前：每人独立 Mesh
   // 建议：使用 THREE.InstancedMesh 批量渲染相同几何体
   ```

2. **LOD 系统**: 远距离使用简化模型
   ```javascript
   // 根据相机距离切换几何体细节
   if (distance > 5) useLowPolyModel();
   ```

3. **骨骼动画**: 使用骨骼蒙皮替代独立肢体
   ```javascript
   // 使用 THREE.SkinnedMesh 实现更自然的变形
   ```

#### 6.3.2 功能增强
1. **轨迹显示**: 显示人体移动轨迹
   ```javascript
   // 添加轨迹线
   this.trajectory = new THREE.Line(geometry, material);
   ```

2. **动作识别**: 基于姿态识别特定动作
   ```javascript
   // 识别挥手、坐下等动作
   recognizeAction(keypoints) {
     // 基于规则或 ML 模型
   }
   ```

3. **物理模拟**: 添加简单的物理约束
   ```javascript
   // 防止肢体穿透
   applyConstraints() {
     // 限制关节角度范围
   }
   ```

#### 6.3.3 代码质量
1. **TypeScript 迁移**: 添加类型定义
   ```typescript
   interface COCOKeypoint {
     x: number;
     y: number;
     confidence: number;
   }
   ```

2. **单元测试**: 为核心算法添加测试
   ```javascript
   test('positionLimb calculates correct rotation', () => {
     // 测试肢体定位算法
   });
   ```

3. **配置化**: 提取硬编码参数
   ```javascript
   const CONFIG = {
     JOINT_RADIUS: 0.035,
     LIMB_OPACITY: 0.85,
     CONFIDENCE_THRESHOLD: 0.15,
     // ...
   };
   ```

### 6.4 相关文档
- **ui/README.md**: 组件使用说明
- **docs/adr/ADR-047**: 心理史学观测站可视化架构

---

## 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | 645 行 |
| BodyModel 类 | ~560 行 |
| BodyModelManager 类 | ~85 行 |
| 静态常量 | 2 个 (PARTS, BONE_CONNECTIONS) |
| 方法数 | 25+ 个 |
| Three.js 依赖 | 全局对象 |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
