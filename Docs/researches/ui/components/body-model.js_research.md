# body-model.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
body-model.js 是 WiFi-DensePose 系统的 3D 人体模型可视化组件，基于 Three.js 实现。它负责：
- 构建参数化 3D 人体骨骼模型
- 将 DensePose 24 部位映射到 3D 空间
- 从 COCO 17 关键点格式更新姿态
- 支持多人场景的身体模型管理

### 1.2 在系统中的位置
- **调用方**: 
  - `ui/viz.html` - 3D 可视化主页面
  - `ui/components/LiveDemoTab.js` - 实时演示标签页
- **依赖**: Three.js (通过 CDN 或全局加载)
- **相关组件**: `scene.js`, `environment.js`, `dashboard-hud.js`

### 1.3 核心职责
| 职责 | 说明 |
|------|------|
| 3D 模型构建 | 使用球体和圆柱体构建关节和肢体 |
| 姿态更新 | 从 COCO 关键点映射到 3D 关节位置 |
| 置信度可视化 | 根据检测置信度调整颜色和透明度 |
| 部位激活 | 高亮显示被感知的 DensePose 部位 |
| 多人管理 | 支持最多 6 人同时跟踪 |

---

## 2. 功能点目的

### 2.1 DensePose 部位映射
DensePose 定义了 24 个人体部位（ID 1-24）：
```javascript
PARTS = {
  TORSO_BACK: 1, TORSO_FRONT: 2,
  RIGHT_HAND: 3, LEFT_HAND: 4,
  LEFT_FOOT: 5, RIGHT_FOOT: 6,
  // ... 腿部、手臂、头部等部位
}
```

### 2.2 COCO 关键点映射
支持 COCO 17 关键点格式：
- 0: nose
- 1-2: left/right eye
- 3-4: left/right ear
- 5-6: left/right shoulder
- 7-8: left/right elbow
- 9-10: left/right wrist
- 11-12: left/right hip
- 13-14: left/right knee
- 15-16: left/right ankle

### 2.3 骨骼连接定义
```javascript
BONE_CONNECTIONS = [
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
]
```

### 2.4 置信度驱动可视化
- **颜色温度**: 低置信度(蓝色) → 高置信度(青色/绿色)
- **透明度**: 低置信度时半透明，高置信度时不透明
- **发光效果**: 头部和关节使用自发光材质

---

## 3. 具体技术实现

### 3.1 类架构
```
BodyModel (单人模型)
├── 关节 (joints) - SphereGeometry
├── 肢体 (limbs) - CylinderGeometry
├── 骨骼线 (bones) - LineSegments
└── 部位发光 (partGlows) - 半透明 Mesh

BodyModelManager (多人管理)
├── models: Map<personId, BodyModel>
├── maxModels: 6
└── inactiveTimeout: 3000ms
```

### 3.2 人体比例模型
默认 T-pose 关节位置（Y-up 坐标系，单位：米）：
```javascript
defaultJoints = {
  head:            { x: 0, y: 1.70, z: 0 },
  neck:            { x: 0, y: 1.55, z: 0 },
  chest:           { x: 0, y: 1.35, z: 0 },
  spine:           { x: 0, y: 1.10, z: 0 },
  pelvis:          { x: 0, y: 0.90, z: 0 },
  left_shoulder:   { x: -0.22, y: 1.48, z: 0 },
  right_shoulder:  { x:  0.22, y: 1.48, z: 0 },
  // ... 其他关节
}
```
总身高约 1.75 米，符合标准人体比例。

### 3.3 姿态更新算法

#### 3.3.1 坐标映射
```javascript
// 归一化 [0,1] 坐标映射到 3D 空间
const mapX = (val) => (val - 0.5) * 4;        // X: -2 ~ 2 米
const mapZ = (val) => (val - 0.5) * 0.5;      // Z: 轻微深度
const mapY = (val) => (groundRef - val) * scale * 1.75;  // Y: 基于地面参考
```

#### 3.3.2 尺度估计
通过肩-踝距离估计人体尺度：
```javascript
const lShoulder = kp[5], lAnkle = kp[15];
if (lShoulder && lAnkle && lShoulder.confidence > 0.2 && lAnkle.confidence > 0.2) {
  const pixelHeight = Math.abs(lAnkle.y - lShoulder.y);
  if (pixelHeight > 0.05) {
    scale = 0.85 / pixelHeight;
  }
}
```

#### 3.3.3 平滑插值
使用指数插值实现平滑动画：
```javascript
update(delta) {
  const lerpFactor = 1 - Math.pow(0.001, delta);
  // 对每对 current -> target 进行插值
}
```

### 3.4 肢体创建与定位
```javascript
_createLimb(fromName, toName, radius) {
  // 1. 计算两点间距离
  const dir = new THREE.Vector3(to.x - from.x, to.y - from.y, to.z - from.z);
  const length = dir.length();
  
  // 2. 创建圆柱体
  const geom = new THREE.CylinderGeometry(radius, radius, length, 8, 1);
  
  // 3. 定位到两点中点
  mesh.position.set(mid.x, mid.y, mid.z);
  
  // 4. 旋转对齐方向
  const quat = new THREE.Quaternion();
  quat.setFromUnitVectors(up, dir.normalize());
  mesh.quaternion.copy(quat);
}
```

### 3.5 部位发光效果
为每个 DensePose 部位创建半透明发光区域：
```javascript
partRegions = {
  torso: { pos: [0, 1.2, 0], scale: [0.2, 0.3, 0.1], parts: [1, 2] },
  left_upper_arm: { pos: [-0.35, 1.35, 0], scale: [0.06, 0.15, 0.06], parts: [15, 17] },
  // ... 其他部位
}
```

激活时根据置信度调整透明度和颜色：
```javascript
activateParts(partConfidences) {
  for (const [partId, mesh] of Object.entries(this.partMeshes)) {
    const conf = partConfidences[partId] || 0;
    mesh.material.opacity = conf * 0.4;
    const hue = (1 - conf) * 0.55;  // 蓝色 -> 红色
    mesh.material.color.setHSL(hue, 1.0, 0.5 + conf * 0.2);
  }
}
```

### 3.6 多人管理策略
```javascript
class BodyModelManager {
  update(personsData, delta) {
    // 1. 更新或创建模型（最多 6 人）
    for (let i = 0; i < Math.min(personsData.length, this.maxModels); i++) {
      const person = personsData[i];
      const personId = person.id || `person_${i}`;
      
      let model = this.models.get(personId);
      if (!model) {
        model = new BodyModel();
        this.models.set(personId, model);
        this.scene.add(model.getGroup());
      }
      
      model.updateFromKeypoints(person.keypoints, person.confidence);
      model.activateParts(person.body_parts);
      this.lastSeen.set(personId, now);
    }
    
    // 2. 动画更新所有模型
    for (const model of this.models.values()) {
      model.update(delta);
    }
    
    // 3. 清理超时模型（3秒未更新）
    for (const [id, lastTime] of this.lastSeen.entries()) {
      if (now - lastTime > this.inactiveTimeout) {
        // 移除模型
      }
    }
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
/home/sansha/Github/RuView/ui/components/body-model.js
```

### 4.2 关键类和方法

#### BodyModel 类
| 方法 | 行号 | 用途 |
|------|------|------|
| `constructor` | 58-82 | 初始化模型，构建身体 |
| `_createMaterials` | 84-121 | 创建材质（关节、肢体、头部、骨骼） |
| `_buildBody` | 123-195 | 构建默认 T-pose 身体 |
| `_createLimb` | 197-210 | 创建单个肢体圆柱体 |
| `_positionLimb` | 212-231 | 定位并旋转肢体 |
| `_createBoneLines` | 233-242 | 创建骨骼线框 |
| `_createPartGlows` | 244-282 | 创建 DensePose 部位发光区域 |
| `updateFromKeypoints` | 291-422 | 从 COCO 关键点更新姿态 |
| `_avgCoord` | 424-435 | 计算多个关键点的平均坐标 |
| `activateParts` | 438-447 | 激活部位发光效果 |
| `update` | 450-486 | 每帧平滑更新动画 |
| `_updateBoneLines` | 488-503 | 更新骨骼线位置 |
| `_updateMaterialColors` | 505-538 | 根据置信度更新材质颜色 |
| `setWorldPosition` | 541-543 | 设置世界坐标位置 |
| `dispose` | 549-560 | 清理 Three.js 资源 |

#### BodyModelManager 类
| 方法 | 行号 | 用途 |
|------|------|------|
| `constructor` | 565-572 | 初始化管理器 |
| `update` | 575-622 | 更新多人场景 |
| `getActiveCount` | 624-626 | 获取活跃人数 |
| `getAverageConfidence` | 628-635 | 获取平均置信度 |
| `dispose` | 637-644 | 清理所有模型 |

### 4.3 导出接口
```javascript
export class BodyModel { ... }
export class BodyModelManager { ... }
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 说明 |
|------|------|------|
| Three.js | 库 | 3D 渲染引擎 |
| Browser APIs | 原生 | requestAnimationFrame, ResizeObserver |

### 5.2 Three.js 使用
| 类/对象 | 用途 |
|---------|------|
| `THREE.Group` | 模型根容器 |
| `THREE.Mesh` | 关节、肢体、发光区域 |
| `THREE.SphereGeometry` | 关节几何体 |
| `THREE.CylinderGeometry` | 肢体几何体 |
| `THREE.LineSegments` | 骨骼线 |
| `THREE.BufferGeometry` | 动态骨骼线几何体 |
| `THREE.MeshPhongMaterial` | 关节/肢体材质 |
| `THREE.MeshBasicMaterial` | 发光区域材质 |
| `THREE.LineBasicMaterial` | 骨骼线材质 |
| `THREE.Quaternion` | 肢体旋转 |
| `THREE.Vector3` | 3D 向量计算 |
| `THREE.Color` | 颜色计算 |

### 5.3 输入数据格式

#### COCO 关键点
```javascript
[
  { x: 0.5, y: 0.3, confidence: 0.95 },  // nose
  { x: 0.48, y: 0.28, confidence: 0.92 }, // left_eye
  // ... 共 17 个点
]
```

#### DensePose 部位置信度
```javascript
{
  1: 0.8,   // TORSO_BACK
  2: 0.75,  // TORSO_FRONT
  15: 0.9,  // LEFT_UPPER_ARM_FRONT
  // ... 部位 ID -> 置信度
}
```

#### 人员数据
```javascript
{
  id: "person_0",
  keypoints: [...],      // COCO 17 关键点
  body_parts: {...},     // DensePose 部位置信度
  confidence: 0.85       // 整体置信度
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| Three.js 未加载 | 组件初始化失败 | 检查 `window.THREE` 存在性 |
| 关键点缺失 | 姿态更新不完整 | 置信度阈值过滤（>0.1） |
| 多人场景性能 | 超过 6 人时帧率下降 | 限制 maxModels = 6 |
| 内存泄漏 | 频繁创建/销毁模型 | dispose() 方法清理资源 |
| 深度估计不准 | Z 轴位置不够准确 | 使用启发式深度估计 |

### 6.2 边界条件

1. **关键点不足**: 少于 17 个关键点时拒绝更新
2. **低置信度**: 整体置信度 < 0.15 时隐藏模型
3. **单点失效**: 单个关键点缺失时保持上一帧位置
4. **多人重叠**: ID 冲突时按索引分配新 ID
5. **超时清理**: 3 秒未更新视为离开场景

### 6.3 改进建议

#### 6.3.1 精度提升
- **深度估计**: 使用多视角几何或学习-based 深度估计
- **物理约束**: 添加骨骼长度约束，防止不合理的拉伸
- **时序平滑**: 使用卡尔曼滤波平滑轨迹
- **脚部锁定**: 检测地面接触，锁定脚部 Y 坐标

#### 6.3.2 性能优化
- **LOD 系统**: 远距离使用简化模型
- **实例化渲染**: 多人场景使用 InstancedMesh
- **遮挡剔除**: 不渲染被遮挡的部位
- **动画压缩**: 减少关键帧数量

#### 6.3.3 功能增强
- **手势识别**: 添加手指关键点支持
- **面部表情**: 集成面部关键点
- **服装模拟**: 添加衣物物理模拟
- **阴影优化**: 优化阴影质量和性能

#### 6.3.4 代码改进
- **TypeScript**: 添加类型定义
- **单元测试**: 添加姿态计算测试
- **文档**: 添加更多内联注释
- **模块化**: 将材质、几何体定义分离

### 6.4 技术债务
1. 深度估计使用简单的启发式方法，精度有限
2. 材质创建使用 clone()，可能影响性能
3. 缺乏骨骼长度约束，可能出现不自然姿态
4. 多人 ID 分配策略简单，可能出现 ID 切换
5. 部位发光使用预定义区域，不够精确

### 6.5 兼容性考虑
- Three.js r128+ 版本兼容性
- 移动端性能优化
- WebGL 2.0 特性使用检测
- 降级方案（Canvas 2D 或 CSS 3D）
