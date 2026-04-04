# rf-tomography.js 深度研究文档

## 文件信息
- **路径**: `scripts/rf-tomography.js`
- **大小**: 19,234 bytes
- **类型**: Node.js 脚本 (RF 断层成像)
- **关联 ADR**: ADR-018, ADR-029, ADR-073, ADR-078

---

## 一、场景与职责

### 1.1 核心场景
`rf-tomography.js` 实现 RF 断层成像 (Radio Tomographic Imaging, RTI)，利用多频 WiFi CSI 数据构建房间的二维吸收图。通过反投影算法将 CSI 衰减沿 TX→RX 路径分布到空间网格中，高衰减区域对应吸收体（人体、家具、墙壁）。

**物理原理**: 
- 每个 WiFi 通道以不同方式"看透"房间，因为多径干扰模式是频率相关的
- 2cm 路径差在 2432MHz 产生 null，但在 2412MHz 产生相长干涉
- 6 通道 × 2 节点 = 12 条独立 RF 路径观测

### 1.2 系统定位
```
┌─────────────────────────────────────────────────────────────┐
│                  RuView RF 断层成像系统                      │
├─────────────────────────────────────────────────────────────┤
│  输入层                                                      │
│  ├── ESP32-S3 节点 (2个，通道跳变 1/3/5/6/9/11)              │
│  ├── 邻居 AP 照明器 (9个 WiFi 网络作为被动照明源)             │
│  └── 录制文件 (.csi.jsonl 回放)                              │
│                          ↓                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ rf-tomography.js (本脚本)                            │    │
│  │ ├── CSI 帧解析 (ADR-018)                             │    │
│  │ ├── 衰减计算 (RSSI 参考 - 测量)                       │    │
│  │ ├── 反投影算法 (高斯加权)                             │    │
│  │ ├── 网格累积与归一化                                  │    │
│  │ ├── 物体检测 (阈值分割)                               │    │
│  │ └── ASCII 热图可视化                                  │    │
│  └─────────────────────────────────────────────────────┘    │
│                          ↓                                   │
│  输出: 房间吸收图、物体位置、通道对比分析                      │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 运行模式
1. **实时模式**: `node scripts/rf-tomography.js` - 监听 UDP 5006
2. **回放模式**: `node scripts/rf-tomography.js --replay FILE.csi.jsonl`
3. **参数化**: 支持网格大小、房间尺寸、节点距离等配置

---

## 二、功能点目的

### 2.1 功能清单

| 功能 | 目的 | 算法 |
|------|------|------|
| 反投影重建 | 将路径衰减映射到空间网格 | 高斯加权反投影 |
| 多通道融合 | 利用频率分集提高分辨率 | 通道独立累积 |
| 邻居 AP 照明 | 利用现有 WiFi 网络作为照明源 | 多静态几何 |
| 物体检测 | 识别高吸收区域 | 阈值分割 (默认 0.6) |
| 通道对比 | 显示不同频率的视图差异 | 逐通道成像 |
| 实时/回放 | 支持在线和离线分析 | 统一处理管道 |

### 2.2 反投影算法详解

**核心思想**: 每个网格单元接收的贡献与其到 TX→RX 路径的垂直距离成反比。

```
对于每个 CSI 帧:
  1. 计算路径衰减 = RSSI_free_space - RSSI_measured
  2. 对于房间网格中的每个单元格:
     a. 计算单元格到 TX→RX 线的垂直距离
     b. 按 1/distance 加权贡献 (靠近路径的单元格贡献更大)
  3. 跨所有帧、通道和节点对累积加权衰减
  4. 归一化: 高累积衰减 = 吸收体 (人体/物体)
```

**数学表达**:
```
A(x,y) = Σᵢ w(dᵢ) × attenᵢ

其中:
- A(x,y): 网格单元 (x,y) 的衰减值
- dᵢ: 单元格到第 i 条路径的垂直距离
- w(d): 高斯权重 = exp(-0.5 × (d / (kernelWidth × 0.4))²)
- attenᵢ: 第 i 条路径的测量衰减
```

---

## 三、具体技术实现

### 3.1 TomographyGrid 类

```javascript
class TomographyGrid {
  constructor(gridSize, roomWidth, roomHeight) {
    this.gridSize = gridSize;           // 网格分辨率 (默认 10×10)
    this.roomWidth = roomWidth;         // 房间宽度 (米)
    this.roomHeight = roomHeight;       // 房间高度 (米)
    this.cellWidth = roomWidth / gridSize;
    this.cellHeight = roomHeight / gridSize;
    
    // 累积数据
    this.attenuation = new Float64Array(gridSize * gridSize);
    this.pathCount = new Float64Array(gridSize * gridSize);
    this.channelAttenuation = new Map(); // 通道 -> Float64Array
  }
}
```

### 3.2 点到线距离计算

```javascript
/**
 * 点 P 到线段 AB 的垂直距离
 * 使用叉积计算有符号距离
 */
pointToLineDistance(px, py, ax, ay, bx, by) {
  const dx = bx - ax;
  const dy = by - ay;
  const len = Math.sqrt(dx * dx + dy * dy);
  if (len < 1e-6) return Math.sqrt((px - ax) ** 2 + (py - ay) ** 2);
  
  // 叉积的绝对值 / 线段长度
  return Math.abs((dy * px - dx * py + bx * ay - by * ax)) / len;
}
```

### 3.3 反投影实现

```javascript
backProject(txPos, rxPos, atten, channel) {
  const [ax, ay] = txPos;
  const [bx, by] = rxPos;
  const pathLen = Math.sqrt((bx - ax) ** 2 + (by - ay) ** 2);
  if (pathLen < 0.01) return;
  
  // 核宽度: 约为单元格尺寸的 1.5 倍
  // 物理意义: 约 lambda/2 在 2.4GHz = ~6cm，但使用更宽的值以提高稳定性
  const kernelWidth = Math.max(this.cellWidth, this.cellHeight) * 1.5;
  
  for (let r = 0; r < this.gridSize; r++) {
    for (let c = 0; c < this.gridSize; c++) {
      const [cx, cy] = this.cellCenter(r, c);
      const dist = this.pointToLineDistance(cx, cy, ax, ay, bx, by);
      
      if (dist < kernelWidth) {
        // 高斯加权
        const weight = Math.exp(-0.5 * (dist / (kernelWidth * 0.4)) ** 2);
        const idx = r * this.gridSize + c;
        this.attenuation[idx] += atten * weight;
        this.pathCount[idx] += weight;
        chAtten[idx] += atten * weight;
      }
    }
  }
}
```

### 3.4 衰减计算

```javascript
/**
 * 将平均幅度转换为衰减估计
 * 高幅度 = 低衰减，低幅度 = 高衰减
 */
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

### 3.5 邻居 AP 照明器配置

```javascript
// 已知的邻居 AP 作为额外照明源 (TX 位置估计)
const ILLUMINATORS = [
  { ssid: 'ruv.net',       channel: 5,  signal: 100, pos: [1.5, 3.5] },
  { ssid: 'Cohen-Guest',   channel: 5,  signal: 100, pos: [2.0, 3.8] },
  { ssid: 'COGECO-21B20',  channel: 11, signal: 100, pos: [4.0, 2.0] },
  { ssid: 'HP M255',       channel: 5,  signal: 94,  pos: [0.5, 1.5] },
  { ssid: 'conclusion',    channel: 3,  signal: 44,  pos: [3.5, 3.0] },
  { ssid: 'NETGEAR72',     channel: 9,  signal: 42,  pos: [4.5, 1.0] },
  { ssid: 'COGECO-4321',   channel: 11, signal: 30,  pos: [4.0, 3.5] },
  { ssid: 'Innanen',       channel: 6,  signal: 19,  pos: [1.0, 4.0] },
];
```

### 3.6 节点位置配置

```javascript
// 节点位置 (米)，默认房间中心线
const NODE_POS = {
  1: [0, ROOM_HEIGHT / 2],           // 左侧墙中心
  2: [NODE_DISTANCE, ROOM_HEIGHT / 2], // 右侧，距离左侧 NODE_DISTANCE 米
};

// 通道分配 (ADR-073)
const NODE1_CHANNELS = [1, 6, 11];   // 非重叠通道
const NODE2_CHANNELS = [3, 5, 9];    // 交错通道
```

### 3.7 关键代码路径

```
main()
├── args.replay ? startReplay() : startLive()
│
├── startLive()
│   └── sock.on('message')
│       ├── parseCSIFrame()
│       ├── processFrame()
│       │   ├── computeAttenuation()
│       │   ├── grid.backProject(node1→node2)
│       │   └── grid.backProject(illuminators→node)
│       └── displayUpdate() (每 INTERVAL_MS)
│           ├── renderHeatmap()
│           ├── renderStats()
│           └── renderChannelComparison()
│
└── startReplay()
    └── readline 逐行解析 .csi.jsonl
        ├── parseIqHex()
        ├── processFrame()
        └── displayUpdate()
```

---

## 四、关键代码路径与文件引用

### 4.1 内部文件引用

| 引用 | 说明 | 行号 |
|------|------|------|
| `TomographyGrid` | 断层成像网格类 | 93-241 |
| `parseCSIFrame` | CSI 帧解析 | 265-293 |
| `parseIqHex` | JSONL IQ 数据解析 | 246-263 |
| `computeAttenuation` | 衰减计算 | 299-307 |
| `processFrame` | 单帧处理 | 427-443 |
| `renderHeatmap` | ASCII 热图渲染 | 324-370 |
| `renderStats` | 统计信息渲染 | 372-394 |
| `renderChannelComparison` | 通道对比渲染 | 396-419 |

### 4.2 外部依赖

| 依赖 | 用途 |
|------|------|
| ESP32-S3 固件 | CSI 数据源 (ADR-018) |
| 邻居 AP | 被动照明源 |
| UDP 端口 5006 | 默认监听端口 |
| .csi.jsonl 文件 | 回放数据源 |

### 4.3 配置参数

```javascript
// 命令行参数
--port, -p          默认: 5006      UDP 监听端口
--duration, -d      可选           扫描持续时间(秒)
--replay, -r        可选           回放文件路径
--interval, -i      默认: 2000     显示更新间隔(ms)
--grid, -g          默认: 10       网格大小 (N×N)
--json              默认: false    JSON 输出模式
--node-distance     默认: 3.0      节点间距(米)
--room-width        默认: 5.0      房间宽度(米)
--room-height       默认: 4.0      房间高度(米)
```

---

## 五、依赖与外部交互

### 5.1 上游依赖

```
ESP32-S3 固件 (2节点)
├── 节点 1: 通道 1, 6, 11 (非重叠)
├── 节点 2: 通道 3, 5, 9 (交错)
├── CSI 采集 (ADR-018)
└── 通道跳变 (ADR-029)

邻居 AP (9个)
├── ruv.net (ch5, 信号 100%)
├── Cohen-Guest (ch5, 信号 100%)
├── COGECO-21B20 (ch11, 信号 100%)
├── ... (共8个照明器)
└── 作为被动双静态雷达照明源
```

### 5.2 下游消费者

| 消费者 | 交互方式 | 用途 |
|--------|----------|------|
| 用户/操作员 | 终端热图 | 实时房间监控 |
| 外部系统 | JSON 输出 | 数据集成/记录 |
| 研究人员 | 回放分析 | 离线算法验证 |

### 5.3 协议交互

```
┌─────────────────────────────────────────────────────────────────┐
│                        RF 断层成像数据流                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌──────────┐    ┌──────────┐         ┌──────────────┐         │
│   │ ESP32-1  │    │ ESP32-2  │         │  邻居 APs    │         │
│   │(ch1,6,11)│    │(ch3,5,9) │         │(9个照明器)   │         │
│   └────┬─────┘    └────┬─────┘         └──────┬───────┘         │
│        │               │                      │                 │
│        └───────────────┼──────────────────────┘                 │
│                        ↓ UDP/5006                                │
│               ┌─────────────────┐                                │
│               │ rf-tomography.js│                                │
│               │  - 反投影算法    │                                │
│               │  - 网格累积      │                                │
│               │  - 物体检测      │                                │
│               └────────┬────────┘                                │
│                        ↓                                         │
│               ┌─────────────────┐                                │
│               │  ASCII 热图      │                                │
│               │  JSON 数据       │                                │
│               └─────────────────┘                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 节点几何限制 | 高 | 仅2个节点，反投影本质上是沿节点到节点轴的1D，垂直方向分辨率差 |
| 照明器位置估计 | 中 | 邻居 AP 位置是硬编码估计，可能不准确 |
| 自由空间参考 | 中 | `freeSpaceRef = 15.0` 是经验值，可能需要环境特定校准 |
| 单通道数据兼容 | 低 | 旧录制文件缺少频率字段，使用轮询通道分配 |
| 网格分辨率限制 | 低 | 默认 10×10 网格较粗糙 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 路径长度 < 0.01m | 跳过反投影 (防止除零) |
| 距离 > kernelWidth | 无贡献 (高斯尾部截断) |
| pathCount = 0 | 归一化后衰减值为 0 |
| 无 CSI 帧 | 显示空热图 |
| 单节点 | 仅节点到照明器路径 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **ART 迭代优化**
   ```javascript
   // 当前: 简单反投影
   // 建议: 实现代数重建技术 (ART) 迭代优化
   for (let iter = 0; iter < maxIterations; iter++) {
     for (each path) {
       const projected = forwardProject(grid, path);
       const error = measured - projected;
       backProjectError(grid, path, error);
     }
   }
   ```

2. **自适应网格细化**
   - 在高衰减区域自动增加网格分辨率
   - 使用四叉树或八叉树结构

3. **节点位置校准**
   - 实现自动节点位置估计 (基于 RSSI 三角测量)
   - 支持配置文件指定精确位置

#### 6.3.2 中优先级

4. **多目标跟踪**
   - 添加卡尔曼滤波器跟踪多个移动目标
   - 关联跨帧检测结果

5. **材料分类**
   - 利用频率选择性衰减区分金属/水/木材
   - 参考 ADR-078 材料分类算法

6. **3D 扩展**
   - 添加高度维度 (多层网格)
   - 利用多节点垂直分离

#### 6.3.3 低优先级

7. **GPU 加速**
   - 使用 WebGL 或 CUDA 加速反投影
   - 实时高分辨率成像

8. **Web 可视化**
   - 彩色热图替代 ASCII
   - 交互式 3D 视图

### 6.4 性能目标 vs 实际

| 指标 | 目标 | 当前估计 |
|------|------|----------|
| 空间分辨率 | 20 cm | ~30-40 cm (2节点限制) |
| 延迟 | <100ms/帧 | ~50-100ms |
| 更新率 | 1 Hz | 0.5 Hz (默认 2s 间隔) |
| 检测准确率 | 90% | 未验证 |

### 6.5 测试建议

```bash
# 单元测试
1. 反投影算法验证 (已知输入/输出)
2. 点到线距离计算精度
3. 衰减计算边界条件

# 集成测试
1. 与 ESP32 固件端到端测试
2. 与已知物体位置对比验证
3. 多通道数据一致性检查

# 性能测试
1. 不同网格大小的处理延迟
2. 长时间运行内存稳定性
3. 高帧率数据处理能力
```

---

## 七、附录

### 7.1 运行示例

```bash
# 实时模式
$ node scripts/rf-tomography.js
RF Tomography listening on UDP port 5006
Grid: 10x10, Room: 5x4 m
Node distance: 3 m

# 回放模式
$ node scripts/rf-tomography.js --replay data/recordings/overnight-1775217646.csi.jsonl

# 高分辨率网格
$ node scripts/rf-tomography.js --grid 20 --room-width 6 --room-height 5

# JSON 输出
$ node scripts/rf-tomography.js --json > tomography-output.jsonl
```

### 7.2 输出示例

**ASCII 热图:**
```
  RF Tomographic Image
  ======================
   3.5m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
   3.0m |▒ ▒ █ █ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ █ █ ▒ ▒ ▒ ▒ ▒ |
   2.5m |▒ █ █ █ █ ▒ ▒ ▒ ▒ ▒ ▒ ▒ █ █ █ █ ▒ ▒ ▒ ▒ |
   2.0m |▒ ▒ █ █ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ █ █ ▒ ▒ ▒ ▒ ▒ |
   1.5m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
   1.0m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
   0.5m |▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ ▒ |
       +----------------------------------------+
        0.0      1.0      2.0      3.0      4.0  (m)

  Legend:  =air  ░=low  ▒=med  █=high  █=solid
  Node 1: (0, 2) m  [grid 5,0]
  Node 2: (3, 2) m  [grid 5,6]

  Detected 2 high-attenuation region(s):
    (1.25, 2.50) m  attenuation=0.823
    (3.75, 2.50) m  attenuation=0.791
```

### 7.3 相关文档

- ADR-018: ESP32 CSI 二进制帧格式
- ADR-029: 通道跳变基础设施
- ADR-073: 多频网格扫描
- ADR-078: 多频网格感知应用
- Wilson & Patwari (2010): "Radio Tomographic Imaging with Wireless Networks"
