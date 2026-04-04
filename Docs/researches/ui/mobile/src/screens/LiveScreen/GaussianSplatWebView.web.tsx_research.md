# GaussianSplatWebView.web.tsx 研究文档

## 场景与职责

`GaussianSplatWebView.web.tsx` 是 WiFi-DensePose 移动端应用的 **Web 平台原生 3D 渲染实现**，直接使用 Three.js 在浏览器环境中渲染高保真 3D 场景。与原生平台的 WebView 方案不同，该组件直接在 React 环境中集成 Three.js，避免了 WebView 通信开销，提供更流畅的交互体验。

### 核心职责
1. **原生 WebGL 渲染**: 直接使用 Three.js 渲染 3D 场景
2. **多人体姿态可视化**: 支持最多 3 人同时显示（Issue #97）
3. **CSI 数据驱动动画**: 基于 WiFi 信道状态信息驱动人体姿态动画
4. **实时 HUD 叠加**: 在 3D 场景中渲染 Canvas 纹理 HUD
5. **交互式相机控制**: 支持鼠标拖拽旋转、滚轮缩放

---

## 功能点目的

### 1. 多人体姿态渲染（MAX_PERSONS = 3）
- **目的**: 支持多人场景下的姿态可视化
- **实现**: 预创建 3 个 `BodyGroup`，根据 `estimated_persons` 动态显示
- **布局**: 水平间距 0.9 米，均匀分布

### 2. CSI 特征驱动的程序化动画
- **呼吸动画**: 基于 `breathing_band_power` 驱动躯干起伏
- **运动动画**: 基于 `motion_level` 和 `motion_band_power` 驱动肢体摆动
- **心率可视化**: 基于 `hr_proxy_bpm` 显示心跳环动画

### 3. 信号场可视化
- **20x20 网格**: 使用 `InstancedMesh` 渲染地面信号场
- **颜色映射**: 蓝(0) → 青(0.25) → 绿(0.5) → 黄(0.75) → 红(1)
- **动态更新**: 根据 `signal_field.values` 实时更新颜色和强度

### 4. ESP32 节点可视化
- **8 个节点**: 预创建 8 个八面体标记
- **位置映射**: 将节点位置乘以 2 倍缩放显示
- **旋转动画**: 持续旋转效果

---

## 具体技术实现

### 关键数据结构

#### COCO 骨骼定义（17 关键点）
```typescript
const BONES: [number, number][] = [
  [0,1],[0,2],[1,3],[2,4],[5,6],[5,7],[7,9],[6,8],[8,10],
  [5,11],[6,12],[11,12],[11,13],[13,15],[12,14],[14,16],
];
// 0:鼻子, 1-2:眼睛, 3-4:耳朵, 5-6:肩膀, 7-8:手肘, 9-10:手腕
// 11-12:髋, 13-14:膝盖, 15-16:脚踝
```

#### 基础姿态（米，Y 轴向上）
```typescript
const BASE_POSE: [number, number, number][] = [
  [ 0.00, 1.72, 0.04],  // 0 鼻子
  [-0.03, 1.76, 0.05],  // 1 左眼
  // ... 共 17 个关键点
  [-0.12, 0.04, 0.00],  // 15 左脚踝
  [ 0.12, 0.04, 0.00],  // 16 右脚踝
];
```

#### DensePose 风格身体部位颜色
```typescript
const DENSEPOSE_COLORS: Record<string, number> = {
  head:       0xf4a582,  // 橙粉
  neck:       0xd6604d,  // 红橙
  torsoFront: 0x92c5de,  // 浅蓝
  torsoSide:  0x4393c3,  // 中蓝
  pelvis:     0x2166ac,  // 深蓝
  lUpperArm:  0xd73027,  // 红
  rUpperArm:  0xf46d43,  // 橙
  // ... 共 16 个部位
};
```

#### 身体段定义（关节连接 + 半径 + 颜色）
```typescript
const BODY_SEGS: [number, number, number, number, string][] = [
  [5,  6,  0.10, 0.10, 'torsoFront'],  // 肩膀-肩膀（躯干前）
  [5,  11, 0.09, 0.07, 'torsoSide'],   // 左肩-左髋
  [6,  12, 0.09, 0.07, 'torsoSide'],   // 右肩-右髋
  [11, 12, 0.08, 0.08, 'pelvis'],      // 髋-髋
  [5,  7,  0.045,0.040,'lUpperArm'],   // 左肩-左肘
  // ... 共 12 段
];
```

### BodyGroup 接口

```typescript
interface BodyGroup {
  head: THREE.Mesh;           // 头部网格
  headGlow: THREE.Mesh;       // 头部光晕
  eyeL, eyeR: THREE.Mesh;     // 眼睛
  pupilL, pupilR: THREE.Mesh; // 瞳孔
  neck: THREE.Mesh;           // 颈部
  torso, torsoGlow: THREE.Mesh; // 躯干 + 光晕
  handL, handR: THREE.Mesh;   // 手
  footL, footR: THREE.Mesh;   // 脚
  limbs: THREE.Mesh[];        // 肢体胶囊体（12 个）
  limbGlows: THREE.Mesh[];    // 肢体光晕
  jDots: THREE.Mesh[];        // 关节点（17 个）
  skelLines: { line: THREE.Line; a: number; b: number }[]; // 骨骼线
  smoothKps: THREE.Vector3[]; // 平滑后的关键点位置
  targetKps: THREE.Vector3[]; // 目标关键点位置
  fadeIn: number;             // 淡入进度 0-1
  allMeshes: THREE.Object3D[]; // 所有网格引用（用于批量显示/隐藏）
}
```

### 动画系统

#### 呼吸动画
```typescript
const bFreq = 0.25 + bPow * 0.5;      // 频率随呼吸功率变化
const bAmp = 0.004 + bPow * 0.008;    // 振幅随呼吸功率变化
const bPhase = Math.sin(t * bFreq * Math.PI * 2 + phOff);
// 应用于躯干关键点（5-10）
if (i >= 5 && i <= 10) ay += bPhase * bAmp;
```

#### 运动动画（active 状态）
```typescript
const ws = 1.8 + mPow * 2;            // 摆动速度
const wa = 0.03 + mPow * 0.06;        // 摆动幅度
// 膝盖摆动
if (i === 13) { az += Math.sin(ph) * wa * 0.7; }
if (i === 14) { az += Math.sin(ph + Math.PI) * wa * 0.7; }
```

#### 平滑插值
```typescript
const lerpA = 0.04;  // 低通滤波系数
for (let i = 0; i < 17; i++) {
  lerp3(body.smoothKps[i], body.targetKps[i], lerpA);
}
```

### 渲染管线

```
初始化流程:
1. 创建 WebGLRenderer（抗锯齿、高性能模式）
2. 设置场景背景色 #080c16 + 雾效
3. 创建透视相机（45° FOV, 0.1-200 视距）
4. 添加光照：环境光 + 方向光（主光）+ 点光（轮廓光、补光、底光）
5. 创建地面：PlaneGeometry + GridHelper
6. 创建信号场：InstancedMesh (20x20)
7. 创建 8 个 ESP32 节点标记
8. 创建 3 个 BodyGroup（多人体）
9. 创建心率环 + 呼吸环 + WiFi 脉冲环
10. 创建粒子系统（400 个）
11. 创建 HUD Canvas 纹理
12. 启动动画循环
```

### HUD 渲染

```typescript
const hudC = document.createElement('canvas');
hudC.width = 640; hudC.height = 128;
const hudT = new THREE.CanvasTexture(hudC);
const hudS = new THREE.Sprite(new THREE.SpriteMaterial({ map: hudT }));
hudS.scale.set(3.2, 0.64, 1);
hudS.position.set(0, 3.2, 0);  // 场景上方
```

HUD 显示内容：
- 标题: `WIFI-DENSEPOSE [SOURCE]`
- 节点数、RSSI、运动状态、置信度
- 呼吸/心率（如果有）
- 运动强度条
- 人数统计

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.web.tsx` (747 行)

### 依赖类型

| 文件路径 | 用途 |
|----------|------|
| `@/types/sensing` | `SensingFrame` 类型定义 |
| `three` | Three.js 核心库 |
| `react-native` | `StyleSheet`, `View`（Web 适配） |

### 类型定义详情

```typescript
// SensingFrame 关键字段
interface SensingFrame {
  source?: string;
  nodes: SensingNode[];
  features: {
    mean_rssi: number;
    motion_band_power: number;
    breathing_band_power: number;
  };
  classification: {
    presence: boolean;
    motion_level: 'absent' | 'present_still' | 'active';
    confidence: number;
  };
  signal_field: {
    grid_size: [number, number, number];
    values: number[];
  };
  vital_signs?: {
    hr_proxy_bpm?: number;
    breathing_bpm?: number;
  };
  estimated_persons?: number;  // Issue #97 多人支持
}
```

### 调用方

| 文件路径 | 调用方式 |
|----------|----------|
| `LiveScreen/index.tsx` | 动态 `import('./GaussianSplatWebView.web')` |

---

## 依赖与外部交互

### NPM 依赖

```json
{
  "three": "^0.165.0",
  "@types/three": "^0.165.0"
}
```

### React Native Web 适配

组件使用 `react-native` 的 `StyleSheet` 和 `View`，但在 Web 平台实际渲染为 `div`：
```typescript
return (
  <View style={styles.container}>
    <div ref={containerRef} style={{ width: '100%', height: '100%' }} />
  </View>
);
```

### 输入数据流

```
ws.service.ts (WebSocket)
    └── SensingFrame
        └── LiveScreen/index.tsx
            └── frame prop
                └── GaussianSplatWebViewWeb
                    └── 3D 场景更新
```

### 输出事件

| 事件 | 回调 | 说明 |
|------|------|------|
| `onReady` | `() => void` | 渲染器初始化完成 |
| `onFps` | `(fps: number) => void` | 每秒帧率报告 |
| `onError` | `(msg: string) => void` | 错误报告 |

---

## 风险、边界与改进建议

### 性能风险

1. **内存泄漏**
   - **问题**: `useEffect` 清理函数中事件监听器移除使用空函数
   - **代码**:
     ```typescript
     cvs.removeEventListener('mousedown', () => {});  // 无效！
     ```
   - **风险**: 每次重新挂载都会添加新监听器，导致内存泄漏
   - **修复**:
     ```typescript
     const handleMouseDown = () => { state.drag = true; };
     cvs.addEventListener('mousedown', handleMouseDown);
     return () => {
       cvs.removeEventListener('mousedown', handleMouseDown);
       // ...
     };
     ```

2. **Three.js 资源未完全释放**
   - **问题**: `cleanup` 函数未清理 `scene` 中的对象
   - **建议**: 遍历 scene 释放所有 geometry 和 material

3. **高频渲染**
   - **问题**: `requestAnimationFrame` 持续运行，即使标签页不可见
   - **建议**: 使用 `document.visibilityState` 暂停渲染

### 功能边界

| 边界 | 当前实现 | 限制 |
|------|----------|------|
| 最大人数 | 3 人 | 硬编码 `MAX_PERSONS = 3` |
| 关键点数 | 17 个 | COCO 格式 |
| 信号场网格 | 20x20 | 固定大小 |
| 节点数 | 8 个 | 固定数量 |

### 代码质量问题

1. **魔法数字过多**
   - 建议将动画参数（频率、振幅等）提取为配置常量

2. **类型安全**
   - `sceneRef.current` 使用 `any` 类型
   - 建议定义完整的 State 接口

3. **错误处理**
   - 仅捕获并报告错误，无恢复机制
   - 建议添加自动重试或降级方案

### 改进建议

1. **性能优化**
   ```typescript
   // 使用 OffscreenCanvas 进行后台渲染
   // 使用 InstancedMesh 合并人体网格
   // 实现 LOD（细节层次）系统
   ```

2. **可配置性**
   ```typescript
   interface ViewerConfig {
     maxPersons: number;
     gridSize: number;
     showHud: boolean;
     theme: 'dark' | 'light';
   }
   ```

3. **测试覆盖**
   - 当前无单元测试
   - 建议添加：
     - 场景初始化测试
     - 动画逻辑测试
     - 数据更新测试

4. **无障碍支持**
   - 添加键盘控制替代鼠标
   - 添加屏幕阅读器支持

### 架构关系图

```
LiveScreen/index.tsx
    ├── 平台判断: Platform.OS === 'web' → true
    │       └── WebLiveViewer
    │               └── GaussianSplatWebViewWeb
    │                       ├── Three.js Scene
    │                       │       ├── Camera (Perspective)
    │                       │       ├── Lights (Ambient + Directional + Points)
    │                       │       ├── Ground (Grid)
    │                       │       ├── Signal Field (InstancedMesh 20x20)
    │                       │       ├── ESP32 Nodes (8x Octahedron)
    │                       │       ├── Body Groups (3x BodyGroup)
    │                       │       │       ├── Head + Eyes + Neck
    │                       │       │       ├── Torso (Box with bulge)
    │                       │       │       ├── Limbs (12 Capsules)
    │                       │       │       └── Skeleton Lines
    │                       │       ├── Heart Ring (Torus)
    │                       │       ├── Breathing Rings (3x Torus)
    │                       │       ├── WiFi Pulse Rings (3x Torus)
    │                       │       ├── Particles (400 Points)
    │                       │       └── HUD Sprite (CanvasTexture)
    │                       └── Animation Loop
    │                               ├── Camera Orbit
    │                               ├── Body Pose Update
    │                               ├── Signal Field Color Update
    │                               └── HUD Redraw
    └── LiveHUD (React Native 层)
```
