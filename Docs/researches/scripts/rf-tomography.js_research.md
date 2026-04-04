# rf-tomography.js 深度研究文档

## 文件基本信息

| 属性 | 值 |
|------|-----|
| **文件路径** | `scripts/rf-tomography.js` |
| **文件大小** | 19,234 bytes |
| **语言** | Node.js (JavaScript) |
| **依赖ADR** | ADR-073 (多频网格扫描), ADR-078 (多频网格应用) |
| **相关脚本** | `rf-scan.js`, `passive-radar.js`, `material-classifier.js` |

---

## 一、场景与职责

### 1.1 核心场景

`rf-tomography.js` 实现了 **RF 断层成像** 算法，利用多频 WiFi CSI 数据构建房间的二维吸收率热力图。这是 ADR-078 中定义的五个多频特有应用之一。

**核心能力**：
1. **房间成像** - 通过 WiFi 信号衰减反演物体位置
2. **人员定位** - 检测高吸收区域（人体）的坐标
3. **多频融合** - 利用 6 个信道的频率分集提高成像质量
4. **重放分析** - 支持离线分析录制的 CSI 数据

### 1.2 物理原理

基于 **无线电断层成像 (Radio Tomographic Imaging, RTI)** 原理：

```
当 WiFi 信号从 TX 传播到 RX 时：
- 自由空间：信号衰减符合 Friis 传输方程
- 遇到物体：额外衰减 ΔA = A_measured - A_free_space
- 多条路径：每条路径的衰减反投影到网格单元

网格单元 (i,j) 的吸收率 = Σ(路径权重 × 测量衰减) / Σ(路径权重)
```

**关键物理洞察**：
- 不同频率的多径干扰模式不同
- 单信道可能在某位置出现建设性干扰（无衰减）
- 多信道提供独立的衰减观测，提高检测可靠性

### 1.3 部署场景

| 场景 | 配置 | 预期分辨率 |
|------|------|-----------|
| 双节点基础部署 | Node1@(0,2), Node2@(3,2) | ~30cm |
| 多 illuminator | + 邻居 AP 作为额外 TX | ~20cm |
| 密集网格 | --grid 20 | ~15cm |

### 1.4 与项目整体的关系

```
┌─────────────────────────────────────────────────────────────┐
│                    多频 CSI 数据流                           │
│  ESP32 Node 1 (ch 1,6,11)  ──┐                              │
│  ESP32 Node 2 (ch 3,5,9)   ──┼──>  UDP Port 5006            │
│  邻居 AP (9个 illuminators) ──┘                              │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 rf-tomography.js (本脚本)                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ CSI 解析    │  │ 衰减计算    │  │ 反投影算法          │  │
│  │ (ADR-018)   │  │ (dB)        │  │ (Backprojection)    │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
│                               │                             │
│                               ▼                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              TomographyGrid 类                         │  │
│  │  - 10x10 网格 (可配置)                                  │  │
│  │  - 每个单元累积衰减值                                   │  │
│  │  - 高斯核加权 (距离路径越近权重越大)                     │  │
│  └───────────────────────────────────────────────────────┘  │
│                               │                             │
│                               ▼                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  输出                                                  │  │
│  │  - ASCII 热力图 (Unicode 块字符)                        │  │
│  │  - 物体检测列表 (坐标+吸收率)                           │  │
│  │  - JSON 模式 (程序化接口)                               │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能清单

| 功能编号 | 功能名称 | 目的 | 算法 |
|---------|---------|------|------|
| F1 | CSI 帧解析 | 提取幅度/信道信息 | ADR-018 解析器 |
| F2 | 衰减计算 | 将幅度转换为 dB 衰减 | 自由空间参考模型 |
| F3 | 反投影 | 将路径衰减分布到网格 | 高斯核加权 |
| F4 | 网格归一化 | 消除采样不均匀性 | 按路径计数归一化 |
| F5 | 物体检测 | 识别高吸收区域 | 阈值分割 (默认 0.6) |
| F6 | 多信道融合 | 利用频率分集 | 独立累积每信道数据 |
| F7 | 重放模式 | 离线分析录制数据 | JSONL 解析器 |
| F8 | 可视化 | 实时/离线热力图显示 | Unicode 块字符 |

### 2.2 核心算法目的

#### 2.2.1 反投影算法 (Backprojection)

**目的**：将 TX→RX 路径上的测量衰减分布到可能包含物体的网格单元

**数学原理**：
```
对于网格单元 (r,c)：
1. 计算单元中心到 TX→RX 路径的垂直距离 d
2. 如果 d < 核宽度：该单元接收贡献
3. 权重 w = exp(-0.5 * (d / σ)²)  // 高斯核
4. 单元吸收率 += 测量衰减 × w
5. 路径计数 += w
```

**关键参数**：
- 核宽度 = max(单元宽, 单元高) × 1.5
- σ = 核宽度 × 0.4

#### 2.2.2 邻居 AP 利用

**目的**：将环境中的 WiFi AP 作为免费 illuminator，增加 TX 位置多样性

```javascript
const ILLUMINATORS = [
  { ssid: 'ruv.net',       channel: 5,  signal: 100, pos: [1.5, 3.5] },
  { ssid: 'Cohen-Guest',   channel: 5,  signal: 100, pos: [2.0, 3.8] },
  // ... 共 8 个已知 AP
];
```

**权重策略**：
- 信号强度 100% → 权重 1.0
- 信号强度 50% → 权重 0.5
- 仅当 AP 信道与当前 CSI 帧信道匹配时使用

#### 2.2.3 点线距离计算

**目的**：计算网格单元中心到 TX→RX 路径的垂直距离

```javascript
pointToLineDistance(px, py, ax, ay, bx, by) {
  const dx = bx - ax;
  const dy = by - ay;
  const len = Math.sqrt(dx * dx + dy * dy);
  // 使用叉积计算垂直距离
  return Math.abs((dy * px - dx * py + bx * ay - by * ax)) / len;
}
```

---

## 三、具体技术实现

### 3.1 TomographyGrid 类

```javascript
class TomographyGrid {
  constructor(gridSize, roomWidth, roomHeight) {
    this.gridSize = gridSize;      // 默认 10
    this.roomWidth = roomWidth;    // 默认 5.0m
    this.roomHeight = roomHeight;  // 默认 4.0m
    this.cellWidth = roomWidth / gridSize;
    this.cellHeight = roomHeight / gridSize;
    
    // 累积数据
    this.attenuation = new Float64Array(gridSize * gridSize);
    this.pathCount = new Float64Array(gridSize * gridSize);
    
    // 每信道数据 (用于频率分析)
    this.channelAttenuation = new Map();
    this.channelFrames = new Map();
  }
}
```

### 3.2 反投影实现

```javascript
backProject(txPos, rxPos, atten, channel) {
  const [ax, ay] = txPos;
  const [bx, by] = rxPos;
  const pathLen = Math.sqrt((bx - ax) ** 2 + (by - ay) ** 2);
  
  // 核宽度约为单元大小的 1.5 倍
  const kernelWidth = Math.max(this.cellWidth, this.cellHeight) * 1.5;
  
  for (let r = 0; r < this.gridSize; r++) {
    for (let c = 0; c < this.gridSize; c++) {
      const [cx, cy] = this.cellCenter(r, c);
      const dist = this.pointToLineDistance(cx, cy, ax, ay, bx, by);
      
      if (dist < kernelWidth) {
        // 高斯权重
        const weight = Math.exp(-0.5 * (dist / (kernelWidth * 0.4)) ** 2);
        const idx = r * this.gridSize + c;
        this.attenuation[idx] += atten * weight;
        this.pathCount[idx] += weight;
      }
    }
  }
}
```

### 3.3 衰减计算

```javascript
function computeAttenuation(amplitudes) {
  let sum = 0;
  for (let i = 0; i < amplitudes.length; i++) sum += amplitudes[i];
  const mean = sum / amplitudes.length;
  
  // 自由空间参考值 (经验校准)
  const freeSpaceRef = 15.0;
  
  // 衰减 = 自由空间参考 - 测量均值
  return Math.max(0, freeSpaceRef - mean);
}
```

**物理意义**：
- 自由空间参考 15.0 是经验值，表示无遮挡时的预期幅度
- 实际测量值越低，表示衰减越大
- 衰减值归一化到 0-1 范围用于显示

### 3.4 CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| `--port` | `-p` | 5006 | UDP 监听端口 |
| `--duration` | `-d` | null | 扫描持续时间（秒） |
| `--replay` | `-r` | null | 重放录制文件路径 |
| `--interval` | `-i` | 2000 | 显示更新间隔（毫秒） |
| `--grid` | `-g` | 10 | 网格大小 (NxN) |
| `--json` | | false | JSON 输出模式 |
| `--node-distance` | | 3.0 | 节点间距（米） |
| `--room-width` | | 5.0 | 房间宽度（米） |
| `--room-height` | | 4.0 | 房间高度（米） |

### 3.5 信道分配策略

```javascript
const NODE1_CHANNELS = [1, 6, 11];  // 非重叠信道
const NODE2_CHANNELS = [3, 5, 9];   // 交错信道

// 对于无信道字段的遗留 JSONL 数据
function assignChannel(nodeId) {
  const channels = nodeId === 1 ? NODE1_CHANNELS : NODE2_CHANNELS;
  const ch = channels[nodeChannelIdx[nodeId] % channels.length];
  nodeChannelIdx[nodeId]++;
  return ch;
}
```

---

## 四、关键代码路径与文件引用

### 4.1 核心代码路径

| 代码路径 | 行号 | 功能 |
|---------|------|------|
| `TomographyGrid.constructor()` | 93-110 | 网格初始化 |
| `TomographyGrid.backProject()` | 142-175 | 反投影算法 |
| `TomographyGrid.getImage()` | 177-193 | 图像归一化 |
| `TomographyGrid.detectObjects()` | 211-231 | 物体检测 |
| `computeAttenuation()` | 299-307 | 衰减计算 |
| `renderHeatmap()` | 324-370 | 热力图渲染 |
| `renderChannelComparison()` | 396-419 | 多信道对比 |
| `processFrame()` | 427-443 | 帧处理流程 |

### 4.2 外部文件引用

| 引用 | 类型 | 说明 |
|------|------|------|
| `docs/adr/ADR-073-multifrequency-mesh-scan.md` | ADR | 多频扫描架构 |
| `docs/adr/ADR-078-multifreq-mesh-applications.md` | ADR | 多频应用定义 |
| `data/recordings/*.csi.jsonl` | 数据 | 录制数据文件 |

### 4.3 相关脚本

| 脚本 | 关系 | 说明 |
|------|------|------|
| `rf-scan.js` | 基础 | 单频扫描基础功能 |
| `passive-radar.js` | 同级 | 被动双基地雷达 |
| `material-classifier.js` | 同级 | 材料分类 |
| `through-wall-detector.js` | 同级 | 穿墙检测 |
| `device-fingerprint.js` | 同级 | 设备指纹识别 |

---

## 五、依赖与外部交互

### 5.1 运行时依赖

```javascript
// Node.js 内置模块
const dgram = require('dgram');        // UDP 通信
const fs = require('fs');              // 文件系统
const readline = require('readline');  // 逐行读取
const { parseArgs } = require('util'); // CLI 参数解析
```

### 5.2 输入依赖

| 来源 | 协议/格式 | 说明 |
|------|----------|------|
| ESP32 节点 | UDP (ADR-018) | 实时 CSI 数据 |
| 录制文件 | JSONL | 离线分析 |

### 5.3 JSONL 录制格式

```json
{"type": "raw_csi", "timestamp": 1775217646.123, "node_id": 1, "subcarriers": 64, "iq_hex": "...", "channel": 5}
{"type": "vitals", "timestamp": 1775217646.234, "node_id": 1, "breathing_bpm": 16.5, ...}
```

### 5.4 输出格式

#### 5.4.1 ASCII 热力图示例

```
  RF Tomographic Image
  ======================
 4.0m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
 3.6m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
 3.2m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
 2.8m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
 2.4m |▒ ▒ ▒ ▒ ▒ ▒ █ █ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |  <-- 高吸收区域 (人体)
 2.0m |▒ ▒ ▒ ▒ ▒ █ █ █ █ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
 1.6m |▒ ▒ ▒ ▒ ▒ ▒ █ █ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
 1.2m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
 0.8m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
 0.4m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
      +----------------------------------------+
        0.0    1.0    2.0    3.0    4.0    5.0  (m)

  Legend:  =air  ░=low  ▒=med  █=solid
  Node 1: (0, 2) m  [grid 5,0]
  Node 2: (3, 2) m  [grid 5,6]
```

#### 5.4.2 JSON 输出示例

```json
{
  "timestamp": 1775217646.123,
  "frames": 150,
  "channels": [1, 3, 5, 6, 9, 11],
  "image": [0.1, 0.2, 0.8, 0.9, ...],
  "gridSize": 10,
  "roomWidth": 5.0,
  "roomHeight": 4.0,
  "objects": [
    {"row": 5, "col": 6, "x": "2.75", "y": "2.00", "attenuation": "0.823"}
  ]
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|---------|------|---------|
| R1 - 低分辨率 | 高 | 2 节点仅提供 1D 信息 | 使用邻居 AP 增加视角 |
| R2 - 镜像模糊 | 中 | 椭圆交集产生伪影 | 多节点/多频率融合 |
| R3 - 静态物体干扰 | 中 | 家具/墙壁造成基线偏移 | 基线校准阶段 |
| R4 - 计算复杂度 | 低 | O(N²) 网格遍历 | 网格大小可配置 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|------|--------|------|
| 最小网格 | 5x5 | 低于此值无实用意义 |
| 最大网格 | 50x50 | 内存和计算限制 |
| 最小路径长度 | 0.01m | 防止除零 |
| 衰减范围 | 0-15 dB | 经验校准值 |

### 6.3 改进建议

#### 6.3.1 算法改进

1. **迭代重建 (ART)**
   ```javascript
   // 当前：简单反投影
   // 建议：添加代数重建技术迭代
   for (let iter = 0; iter < maxIterations; iter++) {
     // 前向投影
     // 计算残差
     // 反向更新
   }
   ```

2. **Tikhonov 正则化**
   ```javascript
   // 减少噪声引起的伪影
   // 添加平滑约束项
   ```

3. **卡尔曼滤波**
   ```javascript
   // 时序融合，利用运动连续性
   // 减少单帧噪声
   ```

#### 6.3.2 功能改进

1. **动态基线学习**
   ```javascript
   // 自动学习空房间基线
   // 检测环境变化
   ```

2. **多人分离**
   ```javascript
   // 结合 ADR-075 MinCut 算法
   // 分离重叠的高吸收区域
   ```

3. **3D 扩展**
   ```javascript
   // 多层网格 (z 轴)
   // 需要更多节点或垂直部署
   ```

#### 6.3.3 工程改进

1. **WebGL 可视化**
   - 实时 3D 热力图
   - 支持浏览器访问

2. **ROS 集成**
   - 发布到 ROS topic
   - 与机器人导航集成

3. **边缘部署**
   - 移植到 ESP32-S3
   - 本地实时成像

### 6.4 性能优化

```javascript
// 当前：完整网格遍历
// 优化：仅遍历路径附近单元

backProjectOptimized(txPos, rxPos, atten, channel) {
  // 计算路径包围盒
  const minRow = Math.floor(Math.min(ty, ry) / cellHeight);
  const maxRow = Math.ceil(Math.max(ty, ry) / cellHeight);
  const minCol = Math.floor(Math.min(tx, rx) / cellWidth);
  const maxCol = Math.ceil(Math.max(tx, rx) / cellWidth);
  
  // 仅遍历包围盒 + 核宽度扩展
  for (let r = minRow - kernelCells; r <= maxRow + kernelCells; r++) {
    // ...
  }
}
```

---

## 七、附录

### 7.1 理论基础

#### 7.1.1 无线电断层成像 (RTI)

参考：Wilson, J. & Patwari, N. (2010). "Radio Tomographic Imaging with Wireless Networks." IEEE Trans. Mobile Computing.

**核心方程**：
```
y = Wx + n

y: 测量向量 (路径衰减)
W: 权重矩阵 (路径-网格关联)
x: 图像向量 (网格吸收率)
n: 噪声向量
```

**重建方法**：
- 反投影：x̂ = Wᵀy (当前实现)
- Tikhonov：x̂ = (WᵀW + λI)⁻¹Wᵀy
- 迭代 ART：x⁽ᵏ⁺¹⁾ = x⁽ᵏ⁾ + αWᵀ(y - Wx⁽ᵏ⁾)

### 7.2 术语表

| 术语 | 说明 |
|------|------|
| RTI | Radio Tomographic Imaging，无线电断层成像 |
| Backprojection | 反投影，将路径测量分布到网格 |
| Illuminator | 照明源，此处指 WiFi AP |
| Bistatic | 双基地，TX 和 RX 分离 |
| Attenuation | 衰减，信号强度损失 |
| Kernel | 核函数，定义权重随距离的分布 |
