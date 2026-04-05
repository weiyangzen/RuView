# data-processor.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`data-processor.js` 是 WiFi DensePose 3D 可视化的数据转换层，负责将 WebSocket 接收的原始 API 数据转换为 Three.js 可用的可视化格式。它处理两种数据模式：实时数据和演示数据。

### 1.2 核心职责
- **数据格式转换**: 将 WebSocket 消息转换为标准化的可视化数据结构
- **关键点归一化**: 将 COCO 17 关键点格式统一为 `{x, y, confidence}` 格式
- **演示数据生成**: 在真实数据不可用时生成平滑插值的演示姿态
- **区域占用计算**: 从姿态数据提取区域占用统计
- **信号数据提取**: 提取 CSI/RSSI 信号特征数据
- **置信度热力图生成**: 生成基于人员位置的置信度热力图

### 1.3 使用场景
- 3D 可视化组件接收 WebSocket 数据后的预处理
- 演示模式下的模拟数据生成
- 多区域监控的区域占用统计
- 信号可视化组件的数据源

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `processMessage()` | 主入口，将 WebSocket 消息转换为可视化就绪数据 |
| `_extractPersons()` | 从 payload 提取人员数据，支持多种格式 |
| `_normalizeKeypoints()` | 将各种关键点格式统一为标准格式 |
| `_extractZoneOccupancy()` | 提取区域占用统计 |
| `_extractSignalData()` | 提取 CSI/信号数据 |
| `generateDemoData()` | 生成演示数据，支持姿态间平滑插值 |
| `_buildDemoPoses()` | 构建预录演示姿态库（10种姿态） |
| `generateConfidenceHeatmap()` | 生成基于人员位置的置信度热力图 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 消息处理流程
```
1. 接收 WebSocket message
2. 检查 message.type === 'pose_data'
3. 提取 payload（支持 data 或 payload 字段）
4. 调用 _extractPersons() 提取人员
5. 调用 _extractZoneOccupancy() 提取区域占用
6. 调用 _extractSignalData() 提取信号数据
7. 提取元数据（timestamp, processingTime, frameId, sensingMode）
8. 返回标准化结果对象
```

#### 演示数据生成流程
```
1. 累加 deltaTime 到 demoElapsed
2. 计算当前姿态索引和下一个姿态索引
3. 计算插值因子 t（0-1）
4. 应用 smoothstep 平滑插值
5. 对每个关键点进行线性插值
6. 添加置信度波动
7. 根据髋部位置确定活跃区域
8. 返回模拟数据结构
```

### 3.2 数据结构

#### 输出数据结构
```javascript
{
  persons: [{
    id: string,
    confidence: number,
    keypoints: [{x, y, confidence}], // 17 个 COCO 关键点
    bbox: [x, y, w, h] | null,
    body_parts: object | null  // DensePose 24 部位
  }],
  zoneOccupancy: {
    [zoneId]: number  // 区域内人员数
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

#### COCO 17 关键点索引
```
0: nose
1: left_eye, 2: right_eye
3: left_ear, 4: right_ear
5: left_shoulder, 6: right_shoulder
7: left_elbow, 8: right_elbow
9: left_wrist, 10: right_wrist
11: left_hip, 12: right_hip
13: left_knee, 14: right_knee
15: left_ankle, 16: right_ankle
```

#### 演示姿态库（10种）
1. standing - 站立
2. walkLeft - 左腿前迈
3. standing - 站立
4. walkRight - 右腿前迈
5. armsUp - 双臂举起
6. sitting - 坐姿
7. waving - 挥手

### 3.3 算法细节

#### Smoothstep 插值
```javascript
const smoothT = t * t * (3 - 2 * t); // Hermite 插值，平滑过渡
```

#### 区域判定逻辑
```javascript
const hipX = (interpolatedKeypoints[11].x + interpolatedKeypoints[12].x) / 2;
let activeZone = 'zone_2';
if (hipX < 0.35) activeZone = 'zone_1';
else if (hipX > 0.65) activeZone = 'zone_3';
```

#### 热力图生成（高斯分布）
```javascript
const dist = Math.sqrt(dx * dx + dz * dz);
const conf = Math.exp(-dist * dist * 0.5) * pos.confidence;
map[r * cols + c] = Math.max(map[r * cols + c], conf);
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/data-processor.js`

### 4.2 被调用方
```
LiveDemoTab.js    → dataProcessor.generateDemoData()
DashboardTab.js   → dataProcessor.processMessage()
PoseRenderer      → 处理输出数据结构
```

### 4.3 关键代码片段

#### 关键点归一化（行 99-113）
```javascript
_normalizeKeypoints(keypoints) {
  if (!keypoints || keypoints.length === 0) return [];

  return keypoints.map(kp => {
    if (Array.isArray(kp)) {
      return { x: kp[0], y: kp[1], confidence: kp[2] || 0.5 };
    }
    return {
      x: kp.x !== undefined ? kp.x : 0,
      y: kp.y !== undefined ? kp.y : 0,
      confidence: kp.confidence !== undefined ? kp.confidence : (kp.score || 0.5)
    };
  });
}
```

#### 演示数据插值（行 154-167）
```javascript
const interpolatedKeypoints = currentPose.map((kp, i) => {
  const next = nextPose[i];
  return {
    x: kp.x + (next.x - kp.x) * smoothT,
    y: kp.y + (next.y - kp.y) * smoothT,
    confidence: 0.7 + Math.sin(this.demoElapsed * 2 + i * 0.5) * 0.2
  };
});
```

#### 感知模式判定（行 51-60）
```javascript
if (payload.metadata?.source === 'csi') {
  result.metadata.sensingMode = 'CSI';
} else if (payload.metadata?.source === 'rssi') {
  result.metadata.sensingMode = 'RSSI';
} else if (payload.metadata?.mock_data !== false) {
  result.metadata.sensingMode = 'Mock';
} else {
  result.metadata.sensingMode = 'CSI';
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
- **无外部导入**: 纯工具类，无外部依赖

### 5.2 浏览器 API
- `Math.sin/cos/exp/sqrt`: 数学运算
- `Date.now()`: 时间戳生成
- `Float32Array`: 热力图数据存储

### 5.3 数据输入格式

#### 支持的输入格式 1（标准）
```javascript
{
  type: 'pose_data',
  data: {
    pose: {
      persons: [{
        id: string,
        confidence: number,
        keypoints: [[x, y, conf], ...] | [{x, y, confidence}, ...],
        bbox: [x, y, w, h],
        densepose_parts: object
      }]
    },
    metadata: { ... }
  },
  zone_id: string,
  timestamp: string
}
```

#### 支持的输入格式 2（简化）
```javascript
{
  type: 'pose_data',
  data: {
    persons: [...]  // 直接在顶层
  }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 关键点索引硬编码
- **问题**: 行 173 硬编码使用索引 11、12（髋部）判定区域
- **影响**: 如果关键点格式不匹配会导致错误
- **建议**: 添加关键点数量检查，或使用命名关键点

#### 风险 2: 演示姿态循环边界
- **问题**: 行 150 的 `cycleProgress` 计算可能因浮点精度产生边界问题
- **影响**: 极端情况下可能访问越界索引
- **建议**: 使用 `Math.floor(Math.min(cycleProgress, totalPoses - 1))`

#### 风险 3: 热力图性能
- **问题**: 行 360-371 使用三重循环计算热力图，复杂度 O(n³)
- **影响**: 大网格时性能下降
- **建议**: 使用 Web Worker 或 GPU 加速，或限制计算范围

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| 空消息 | 返回 null | ✅ 合理 |
| 无 pose 数据 | 返回空 persons 数组 | ✅ 合理 |
| 关键点数量不足 | 继续使用（可能导致索引越界） | ⚠️ 添加验证 |
| 无效关键点格式 | 返回默认值 0/0.5 | ⚠️ 记录警告 |
| 超大区域网格 | 计算缓慢 | ⚠️ 添加限制 |

### 6.3 改进建议

#### 建议 1: 添加关键点验证
```javascript
_validateKeypoints(keypoints) {
  if (!Array.isArray(keypoints) || keypoints.length !== 17) {
    console.warn('Invalid keypoints count:', keypoints?.length);
    return false;
  }
  return true;
}
```

#### 建议 2: 使用配置化姿态库
```javascript
// 从外部 JSON 加载演示姿态
async loadDemoPoses(url) {
  const response = await fetch(url);
  this.demoPoses = await response.json();
}
```

#### 建议 3: 添加姿态平滑滤波
```javascript
// 使用指数移动平均平滑姿态变化
smoothKeypoints(newKeypoints) {
  if (!this._lastKeypoints) return newKeypoints;
  return newKeypoints.map((kp, i) => ({
    x: this._lastKeypoints[i].x * 0.3 + kp.x * 0.7,
    y: this._lastKeypoints[i].y * 0.3 + kp.y * 0.7,
    confidence: kp.confidence
  }));
}
```

#### 建议 4: 热力图优化
```javascript
// 只计算人员周围的局部区域
const searchRadius = 5; // cells
for (let r = Math.max(0, centerR - searchRadius); ...)
```

#### 建议 5: 添加数据版本检查
```javascript
processMessage(message) {
  if (message.version && message.version !== SUPPORTED_VERSION) {
    console.warn('Data version mismatch');
  }
  // ...
}
```

### 6.4 测试覆盖
- **当前**: 无直接测试，通过 LiveDemoTab 间接测试
- **建议**: 添加单元测试，验证各种输入格式处理

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加演示姿态库 | - |
| 2024 | 添加热力图生成 | - |

---

## 8. 相关文档

- [LiveDemoTab.js 研究](../components/LiveDemoTab.js_research.md)
- [DashboardTab.js 研究](../components/DashboardTab.js_research.md)
- [pose.service.js 研究](./pose.service.js_research.md)
