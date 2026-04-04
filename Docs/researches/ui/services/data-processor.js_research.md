# data-processor.js 深度研究文档

## 场景与职责

`DataProcessor` 是 WiFi-DensePose 3D 可视化的核心数据转换层，负责将后端 API/WebSocket 返回的原始数据转换为 Three.js 可视化所需的格式。它是连接后端数据与前端 3D 渲染的桥梁。

**核心职责：**
1. **数据标准化** - 将不同格式的姿态数据统一为 COCO 17 关键点格式
2. **Demo 模式生成** - 当无真实数据时生成平滑插值的演示姿态序列
3. **数据平滑处理** - 通过平滑因子减少抖动
4. **热力图生成** - 基于人员位置生成置信度热力图
5. **元数据提取** - 提取并标准化时间戳、处理时间、数据源等信息

---

## 功能点目的

### 1. 多格式数据适配
- **目的**：兼容后端 API 的不同响应格式（WebSocket zone-based vs REST API）
- **实现**：`processMessage()` 方法处理 `pose_data` 类型消息，支持 `payload.data` 和 `payload.payload` 两种嵌套
- **价值**：降低前后端耦合，支持 API 演进

### 2. Demo 模式（离线展示）
- **目的**：在无真实后端连接时提供流畅的演示动画
- **实现**：
  - 预定义 10 种姿态（站立、行走、举手、坐下、挥手等）
  - 使用 smoothstep 插值实现姿态间平滑过渡
  - 动态置信度模拟（正弦波动）
- **价值**：产品演示、开发调试、用户体验保证

### 3. 关键点归一化
- **目的**：统一不同来源的关键点格式
- **实现**：`_normalizeKeypoints()` 支持数组 `[x, y, confidence]` 和对象 `{x, y, confidence/score}` 两种格式
- **价值**：兼容不同模型输出格式

### 4. 区域占用统计
- **目的**：实时统计各监控区域的人员数量
- **实现**：基于髋部中心点 X 坐标判断所属区域（zone_1/2/3）
- **价值**：空间分析、热力分布可视化

### 5. 置信度热力图
- **目的**：为 3D 场景提供人员存在概率的空间分布
- **实现**：高斯分布计算每个网格点的置信度
- **价值**：可视化信号强度/存在概率的空间分布

---

## 具体技术实现

### 关键流程

#### 1. 消息处理流程
```
processMessage(message)
  ↓
检查 message.type === 'pose_data'
  ↓
_extractPersons(payload) - 提取人员列表
  ↓
_normalizeKeypoints() - 标准化关键点格式
  ↓
_extractZoneOccupancy() - 提取区域占用
  ↓
_extractSignalData() - 提取 CSI 信号数据
  ↓
构建标准化结果对象
```

#### 2. Demo 数据生成流程
```
generateDemoData(deltaTime)
  ↓
更新 demoElapsed 时间
  ↓
计算当前/下一姿态索引
  ↓
smoothstep(t) = t*t*(3-2*t) 平滑插值
  ↓
逐关键点线性插值
  ↓
添加正弦波动置信度
  ↓
基于髋部位置判断区域
  ↓
返回完整数据包
```

#### 3. 热力图生成算法
```javascript
generateConfidenceHeatmap(persons, cols, rows, roomWidth, roomDepth) {
  // 1. 提取人员髋部位置（世界坐标）
  const positions = persons.map(p => {
    const hipX = (p.keypoints[11].x + p.keypoints[12].x) / 2;
    const hipY = (p.keypoints[11].y + p.keypoints[12].y) / 2;
    return {
      x: (hipX - 0.5) * roomWidth,   // 归一化到世界坐标
      z: (hipY - 0.5) * roomDepth
    };
  });

  // 2. 对每个网格点计算高斯置信度
  for (each grid cell) {
    const dist = distance(cell_center, person_position);
    const conf = Math.exp(-dist * dist * 0.5) * person.confidence;
    map[cell] = max(map[cell], conf);  // 多人员取最大
  }
}
```

### 数据结构

#### COCO 17 关键点索引
```
0:  nose          9:  left_wrist
1:  left_eye      10: right_wrist
2:  right_eye     11: left_hip
3:  left_ear      12: right_hip
4:  right_ear     13: left_knee
5:  left_shoulder 14: right_knee
6:  right_shoulder 15: left_ankle
7:  left_elbow    16: right_ankle
8:  right_elbow
```

#### 标准化关键点格式
```javascript
{
  x: number,           // [0, 1] 归一化坐标
  y: number,           // [0, 1] 归一化坐标
  confidence: number   // [0, 1] 检测置信度
}
```

#### processMessage 输出格式
```javascript
{
  persons: [{
    id: string,
    confidence: number,
    keypoints: [{x, y, confidence}],  // 17 个关键点
    bbox: [x, y, w, h] | null,
    body_parts: object | null          // DensePose 24 部位
  }],
  zoneOccupancy: {
    [zoneId]: number  // 区域内人数
  },
  signalData: {
    amplitude: number[] | null,
    phase: number[] | null,
    doppler: number[] | null,
    motionEnergy: number | null
  } | null,
  metadata: {
    isRealData: boolean,
    timestamp: string | null,
    processingTime: number,
    frameId: string | null,
    sensingMode: 'CSI' | 'RSSI' | 'Mock'
  }
}
```

#### Demo 姿态数据结构
```javascript
// 预定义 10 种姿态，每种包含 17 个关键点
demoPoses = [
  standing,      // 站立
  walkLeft,      // 左腿前迈
  standing,      // 站立（过渡）
  walkRight,     // 右腿前迈
  armsUp,        // 双臂举起
  standing,      // 站立（过渡）
  sitting,       // 坐下
  standing,      // 站立（过渡）
  waving,        // 挥手
  standing       // 站立（结束）
]
```

### 算法细节

#### Smoothstep 插值
```javascript
// 三次 Hermite 插值，在边界处导数为 0，实现平滑过渡
const smoothT = t * t * (3 - 2 * t);

// 相比线性插值：
// - 起点和终点速度为 0（自然停顿）
// - 中段速度更快
// - 视觉上更流畅
```

#### 区域判断逻辑
```javascript
// 基于髋部中心 X 坐标
const hipX = (keypoints[11].x + keypoints[12].x) / 2;

if (hipX < 0.35)      activeZone = 'zone_1';  // 左侧区域
else if (hipX > 0.65) activeZone = 'zone_3';  // 右侧区域
else                  activeZone = 'zone_2';  // 中间区域
```

#### 身体部位置信度模拟
```javascript
_generateDemoBodyParts(elapsed) {
  for (let i = 1; i <= 24; i++) {
    // 每个部位有独立的波动相位，创造波浪效果
    parts[i] = 0.4 + Math.sin(elapsed * 1.2 + i * 0.5) * 0.3 + Math.random() * 0.1;
    parts[i] = Math.max(0, Math.min(1, parts[i]));  // 裁剪到 [0,1]
  }
}
```

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/data-processor.js`
- **类**: `DataProcessor`
- **无单例导出** - 由调用方实例化

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 4-19 | 初始化 Demo 模式和缓冲区 |
| `processMessage()` | 21-65 | 主入口：处理 WebSocket/API 消息 |
| `_extractPersons()` | 67-96 | 提取并标准化人员数据 |
| `_normalizeKeypoints()` | 98-113 | 关键点格式归一化 |
| `_extractZoneOccupancy()` | 115-128 | 区域占用统计 |
| `_extractSignalData()` | 130-142 | CSI 信号数据提取 |
| `generateDemoData()` | 144-198 | Demo 模式数据生成 |
| `_generateDemoBodyParts()` | 200-209 | 24 部位置信度模拟 |
| `_buildDemoPoses()` | 211-341 | 预定义 10 种姿态 |
| `generateConfidenceHeatmap()` | 343-375 | 热力图生成 |
| `dispose()` | 377-379 | 清理资源 |

### 调用方
- `scene.js` / `body-model.js` - 3D 场景渲染
- `signal-viz.js` - 信号可视化
- `dashboard-hud.js` - HUD 显示

---

## 依赖与外部交互

### 外部依赖
- **无直接外部依赖** - 纯数据处理类

### 浏览器 API
- `Math.exp()`, `Math.sin()`, `Math.sqrt()` - 数学计算
- `Float32Array` - 热力图高效存储
- `Date.now()` - 时间戳

### 数据交互
| 方向 | 格式 | 说明 |
|------|------|------|
| 输入 | WebSocket Message | 后端推送的姿态数据 |
| 输入 | REST API Response | HTTP 接口返回数据 |
| 输出 | Standardized Object | 统一格式的可视化数据 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 关键点索引硬编码
**风险**: COCO 17 关键点索引（11, 12 为髋部）硬编码在多处
```javascript
// 行 173, 346-347
const hipX = (interpolatedKeypoints[11].x + interpolatedKeypoints[12].x) / 2;
```
**影响**: 更换关键点格式（如 COCO 18 或 MPII）需要多处修改
**建议**: 定义常量对象 `KEYPOINT_INDICES.LEFT_HIP = 11`

#### 2. Demo 模式区域判断过于简单
**风险**: 仅基于 X 坐标判断区域，不考虑 Y 坐标（深度）
```javascript
// 行 173-176
if (hipX < 0.35) activeZone = 'zone_1';
else if (hipX > 0.65) activeZone = 'zone_3';
else activeZone = 'zone_2';
```
**影响**: 无法模拟人员在房间前后移动的场景
**建议**: 支持 2D 区域定义（矩形或多边形）

#### 3. 热力图计算复杂度
**风险**: O(persons × rows × cols) 复杂度，大网格时性能下降
```javascript
// 行 360-371 三重循环
for (const pos of positions) {
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      // 计算距离和置信度
    }
  }
}
```
**影响**: 50×50 网格 + 10 人 = 25,000 次计算/帧
**建议**: 
- 使用空间索引（如四叉树）减少计算
- 限制影响半径，只计算邻近网格
- Web Worker  offload

#### 4. 无数据验证
**风险**: 输入数据格式错误可能导致异常
```javascript
// 行 102-111 假设 keypoints 存在且可遍历
return keypoints.map(kp => {
  if (Array.isArray(kp)) {
    return { x: kp[0], y: kp[1], confidence: kp[2] || 0.5 };
  }
  // ...
});
```
**影响**: `keypoints` 为 null 时抛出异常
**建议**: 添加防御性检查

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 空消息 | 返回 null | ✅ 合理 |
| 无 pose 数据 | persons 为空数组 | ✅ 合理 |
| 关键点数量不足 | 热力图计算可能越界 | ❌ 未检查长度 |
| 负时间 delta | demoElapsed 减少 | ⚠️ 可能导致动画倒退 |
| 房间尺寸为 0 | 除零错误 | ❌ 未处理 |
| 超过 10 人 | 正常处理 | ✅ 无硬限制 |

### 改进建议

#### 1. 添加关键点索引常量
```javascript
const KEYPOINTS = {
  NOSE: 0, LEFT_EYE: 1, RIGHT_EYE: 2,
  LEFT_EAR: 3, RIGHT_EAR: 4,
  LEFT_SHOULDER: 5, RIGHT_SHOULDER: 6,
  LEFT_ELBOW: 7, RIGHT_ELBOW: 8,
  LEFT_WRIST: 9, RIGHT_WRIST: 10,
  LEFT_HIP: 11, RIGHT_HIP: 12,
  LEFT_KNEE: 13, RIGHT_KNEE: 14,
  LEFT_ANKLE: 15, RIGHT_ANKLE: 16
};

// 使用
const hipX = (keypoints[KEYPOINTS.LEFT_HIP].x + keypoints[KEYPOINTS.RIGHT_HIP].x) / 2;
```

#### 2. 优化热力图计算
```javascript
generateConfidenceHeatmap(persons, cols, rows, roomWidth, roomDepth) {
  const map = new Float32Array(cols * rows);
  const cellW = roomWidth / cols;
  const cellD = roomDepth / rows;
  
  // 限制影响半径为 3 个单元格
  const influenceRadius = 3 * Math.max(cellW, cellD);
  const influenceRadiusSq = influenceRadius * influenceRadius;
  
  for (const pos of positions) {
    // 只计算影响范围内的网格
    const minR = Math.max(0, Math.floor((pos.z - influenceRadius + roomDepth/2) / cellD));
    const maxR = Math.min(rows, Math.ceil((pos.z + influenceRadius + roomDepth/2) / cellD));
    const minC = Math.max(0, Math.floor((pos.x - influenceRadius + roomWidth/2) / cellW));
    const maxC = Math.min(cols, Math.ceil((pos.x + influenceRadius + roomWidth/2) / cellW));
    
    for (let r = minR; r < maxR; r++) {
      for (let c = minC; c < maxC; c++) {
        // 计算...
      }
    }
  }
}
```

#### 3. 添加数据验证层
```javascript
_normalizeKeypoints(keypoints) {
  if (!Array.isArray(keypoints)) {
    console.warn('Invalid keypoints: expected array');
    return [];
  }
  
  return keypoints.map((kp, index) => {
    if (Array.isArray(kp) && kp.length >= 2) {
      return { 
        x: Math.max(0, Math.min(1, kp[0])), 
        y: Math.max(0, Math.min(1, kp[1])), 
        confidence: kp[2] ?? 0.5 
      };
    }
    if (kp && typeof kp === 'object') {
      return {
        x: Math.max(0, Math.min(1, kp.x ?? 0)),
        y: Math.max(0, Math.min(1, kp.y ?? 0)),
        confidence: kp.confidence ?? kp.score ?? 0.5
      };
    }
    console.warn(`Invalid keypoint at index ${index}:`, kp);
    return { x: 0, y: 0, confidence: 0 };
  });
}
```

#### 4. 支持更多 Demo 场景
```javascript
// 添加配置化的 Demo 场景
const DEMO_SCENARIOS = {
  singlePerson: { personCount: 1, movementPattern: 'randomWalk' },
  multiPerson: { personCount: 5, movementPattern: 'socialDistancing' },
  crowd: { personCount: 10, movementPattern: 'congestion' },
  workout: { personCount: 1, movementPattern: 'exerciseCycle' }
};
```

#### 5. 添加时间平滑滤波
```javascript
// 当前只有简单的单帧平滑，建议添加时序滤波
constructor() {
  this._keypointHistory = new Map();  // personId -> keypointHistory
  this._smoothingWindow = 5;  // 5 帧滑动窗口
}

_applyTemporalSmoothing(personId, keypoints) {
  if (!this._keypointHistory.has(personId)) {
    this._keypointHistory.set(personId, []);
  }
  
  const history = this._keypointHistory.get(personId);
  history.push(keypoints);
  
  if (history.length > this._smoothingWindow) {
    history.shift();
  }
  
  // 滑动平均
  return keypoints.map((kp, i) => {
    const avgX = history.reduce((sum, h) => sum + h[i].x, 0) / history.length;
    const avgY = history.reduce((sum, h) => sum + h[i].y, 0) / history.length;
    return { ...kp, x: avgX, y: avgY };
  });
}
```

### 测试建议
- **单元测试**: 验证各种输入格式的正确解析
- **性能测试**: 大网格热力图生成性能基准
- **可视化测试**: Demo 模式动画流畅度验证
