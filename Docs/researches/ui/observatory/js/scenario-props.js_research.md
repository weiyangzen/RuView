# scenario-props.js 深度研究文档

## 场景与职责

**ScenarioProps** 是 RuView Observatory 3D 可视化系统的场景道具管理模块，负责根据当前感知场景动态构建、显示和管理房间内的物理道具。该模块将场景特定的家具和物品（床、椅子、运动垫、门、瓦砾墙、屏幕、办公桌、监控摄像头、警报系统等）与 WiFi 感知场景关联，实现沉浸式可视化体验。

核心职责：
- 按场景需求动态显示/隐藏对应的 3D 道具
- 构建高质量的程序化 3D 模型（无需外部资源）
- 实现道具动画效果（屏幕发光、摄像头旋转、警报闪烁等）
- 响应场景切换事件，实现平滑过渡

## 功能点目的

### 1. 场景-道具映射系统
定义了 11 种场景与道具的映射关系：
- `sleep_monitoring` → 床（bed）
- `intrusion_detect` → 门（door）
- `gesture_control` → 屏幕（screen）
- `crowd_occupancy` → 办公桌（desk, desk2）
- `search_rescue` → 瓦砾墙（rubbleWall）
- `elderly_care` → 椅子（chair）
- `fitness_tracking` → 运动垫（exerciseMat）
- `security_patrol` → 摄像头（camera1, camera2）

### 2. 程序化 3D 模型构建
使用 Three.js 基础几何体构建复杂道具：
- **床**：床架、床垫、枕头、床头柜、台灯（带发光材质）
- **椅子**：坐垫（带膨胀效果）、靠背、扶手、边桌
- **运动垫**：垫子本体、边界线、水瓶、毛巾
- **门**：门框、门扇、把手、合页、窗户、透光效果
- **瓦砾墙**：破损墙体、裂缝、钢筋、碎石、灰尘粒子
- **屏幕**：屏幕框架、发光表面、支架、电源指示灯
- **办公桌**：桌面、显示器、键盘、办公椅、植物
- **摄像头**：机身、镜头、支架、FOV 锥形、状态 LED

### 3. 动态动画系统
- **警报灯**：基于跌倒/入侵检测的锯齿波闪烁效果
- **摄像头**：正弦波旋转扫描，LED 呼吸灯
- **屏幕**：色相循环的颜色渐变发光
- **灰尘粒子**：瓦砾场景下的漂浮动画

## 具体技术实现

### 关键数据结构

```javascript
// 场景-道具映射表
const SCENARIO_PROPS = {
  sleep_monitoring: ['bed'],
  intrusion_detect: ['door'],
  // ... 其他映射
};

// 实例状态
this._props = {};           // 道具名称 → Group 映射
this._currentScenario = null;
this._alertIntensity = 0;   // 警报强度（0-2）
```

### 核心构建流程

```
constructor(scene)
  └── _build()
      ├── _buildBed(darkMat)      // 90-173 行
      ├── _buildChair()           // 175-226 行
      ├── _buildExerciseMat()     // 228-271 行
      ├── _buildDoor()            // 273-337 行
      ├── _buildRubbleWall()      // 339-415 行
      ├── _buildScreen()          // 417-460 行
      ├── _buildDesks()           // 462-528 行
      ├── _buildCameras()         // 551-614 行
      └── _buildAlertSystem()     // 617-643 行
```

### 几何体构建技术

**程序化床单褶皱**（119-136 行）：
```javascript
const sheetGeo = new THREE.PlaneGeometry(1.4, 1.0, 20, 20);
const posAttr = sheetGeo.getAttribute('position');
for (let i = 0; i < posAttr.count; i++) {
  const px = posAttr.getX(i);
  const py = posAttr.getY(i);
  // 正弦波叠加产生褶皱效果
  posAttr.setZ(i, Math.sin(px * 4) * 0.015 + 
                  Math.cos(py * 5) * 0.01 + 
                  Math.sin(px * py * 3) * 0.008);
}
```

**坐垫膨胀效果**（185-196 行）：
```javascript
const cushionGeo = new THREE.BoxGeometry(0.46, 0.06, 0.42);
const cPos = cushionGeo.getAttribute('position');
for (let i = 0; i < cPos.count; i++) {
  if (cPos.getY(i) > 0) {
    const dx = cPos.getX(i) / 0.23;
    const dz = cPos.getZ(i) / 0.21;
    // 抛物线膨胀：中心高边缘低
    cPos.setY(i, cPos.getY(i) + 0.015 * (1 - dx * dx) * (1 - dz * dz));
  }
}
```

### 动画更新逻辑（649-738 行）

**警报系统**：
```javascript
// 强度渐变：检测到事件时快速上升，无事件时缓慢下降
if (cls.fall_detected || cls.intrusion) {
  this._alertIntensity = Math.min(2, this._alertIntensity + 0.1);
} else {
  this._alertIntensity = Math.max(0, this._alertIntensity - 0.05);
}

// 锯齿波闪烁模式（比正弦波更具紧迫感）
const alertPhase = (elapsed * 3) % 1.0;
const sawtooth = alertPhase < 0.5 ? alertPhase * 2 : 2 - alertPhase * 2;
this._alertLight.intensity = this._alertIntensity * sawtooth;
```

**摄像头扫描**：
```javascript
// 摄像头1：正弦波左右扫描
this._camera1Group.rotation.y = Math.sin(elapsed * 0.4) * 0.5;
// 摄像头2：反相扫描
this._camera2Group.rotation.y = Math.sin(elapsed * 0.4 + Math.PI) * 0.5;

// LED 闪烁（不同相位）
this._cam1Led.emissiveIntensity = (Math.sin(elapsed * 4) > 0.3) ? 1.0 : 0.1;
this._cam2Led.emissiveIntensity = (Math.sin(elapsed * 4 + 1) > 0.3) ? 1.0 : 0.1;
```

## 关键代码路径与文件引用

### 内部调用关系

```
ui/observatory/js/scenario-props.js
├── import * as THREE from 'three'
├── SCENARIO_PROPS (常量映射表)
├── class ScenarioProps
│   ├── constructor(scene)
│   │   ├── _box() helper
│   │   ├── _cyl() helper
│   │   └── _build() → 所有 _build* 方法
│   └── update(data, currentScenario)
│       ├── 场景切换检测
│       ├── 警报系统更新
│       ├── 摄像头动画
│       ├── 屏幕发光
│       └── 灰尘粒子
```

### 外部调用方

**main.js**（第 108、519 行）：
```javascript
import { ScenarioProps } from './scenario-props.js';
// ...
this._scenarioProps = new ScenarioProps(this._scene);
// ...
this._scenarioProps.update(data, this._demoData.currentScenario);
```

### 依赖的外部数据格式

```javascript
// update 方法期望的数据结构
{
  scenario: 'sleep_monitoring',  // 场景名称
  classification: {
    fall_detected: false,        // 跌倒检测
    intrusion: false             // 入侵检测
  }
}
```

## 依赖与外部交互

### 依赖模块

| 模块 | 用途 | 类型 |
|------|------|------|
| three | Three.js 核心库 | 外部 npm |

### 被依赖模块

| 模块 | 用途 | 位置 |
|------|------|------|
| main.js | 实例化并驱动更新 | ui/observatory/js/main.js |

### 材质系统

使用 **MeshStandardMaterial** 实现 PBR 渲染：
- `roughness`: 控制表面粗糙度
- `metalness`: 控制金属度
- `emissive`: 自发光颜色
- `emissiveIntensity`: 自发光强度

典型材质参数：
```javascript
{
  color: 0x6b5840,           // 基础色
  roughness: 0.6,            // 粗糙度
  emissive: 0x1a1408,        // 自发光色
  emissiveIntensity: 0.25    // 发光强度
}
```

## 风险、边界与改进建议

### 当前风险

1. **内存泄漏风险**
   - 道具创建后未提供销毁方法
   - 场景切换时仅隐藏 Group，未释放几何体和材质
   - 建议：添加 `dispose()` 方法清理资源

2. **硬编码位置**
   - 所有道具位置硬编码（如床在 [3.5, 0.32, -3.5]）
   - 房间尺寸变化时布局可能错位
   - 建议：添加配置系统支持自定义布局

3. **粒子系统性能**
   - 灰尘粒子每帧更新所有 60 个顶点位置
   - 低端设备可能掉帧
   - 建议：使用 GPU 粒子或降低更新频率

### 边界条件

1. **场景名称不匹配**：若传入未定义的场景名，所有道具隐藏
2. **数据缺失**：classification 为 undefined 时警报系统静默
3. **WebGL 限制**：大量透明材质（AdditiveBlending）可能影响性能

### 改进建议

1. **资源管理**
```javascript
// 建议添加 dispose 方法
dispose() {
  Object.values(this._props).forEach(group => {
    group.traverse(child => {
      if (child.geometry) child.geometry.dispose();
      if (child.material) child.material.dispose();
    });
    this._scene.remove(group);
  });
}
```

2. **配置化布局**
```javascript
// 建议添加配置接口
setLayoutConfig(config) {
  // 允许外部定义道具位置、旋转、缩放
}
```

3. **LOD 支持**
   - 远距离时降低几何体细分级别
   - 摄像头 FOV 锥形可随距离简化

4. **动画优化**
   - 使用 Tween 库替代手动插值
   - 添加动画状态机管理复杂过渡

### 测试建议

1. 验证所有 11 种场景的道具显示/隐藏逻辑
2. 测试警报强度渐变边界（0→2→0）
3. 长时间运行检查内存占用
4. 多场景快速切换测试稳定性
