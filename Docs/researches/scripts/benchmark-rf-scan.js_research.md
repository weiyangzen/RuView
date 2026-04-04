# 研究报告: scripts/benchmark-rf-scan.js

## 场景与职责

`benchmark-rf-scan.js` 是 RuView RF 扫描性能基准测试工具，实现 **ADR-073: Multifrequency Mesh Scan** 的多频段扫描性能评估。该脚本收集 ESP32 节点发送的 CSI 帧，计算单通道和多通道扫描的定量性能指标，用于评估和优化多频 WiFi 传感系统的射频性能。

该工具主要用于：
1. **多通道性能评估**: 测量不同 WiFi 通道的帧率和信号质量
2. **Null 子载波分析**: 识别和量化频率选择性衰落导致的 null 子载波
3. **跨通道多样性**: 评估多通道扫描对 null 子载波的补偿效果
4. **定位精度估算**: 基于多通道观测估算位置分辨率改进
5. **ADR-073 目标验证**: 验证是否达到架构设计目标

## 功能点目的

### 1. 帧率测量
- **每节点帧率**: 总帧数除以监测时间
- **每通道帧率**: 单个通道的帧接收速率
- **实时进度显示**: 监测期间的动态进度更新

### 2. Null 子载波分析
- **单通道 Null 计数**: 每个通道的 null 子载波数量（幅度 < 阈值）
- **Null 百分比**: null 子载波占总子载波的比例
- **Null 索引列表**: 具体哪些子载波为 null

### 3. 频谱平坦度
- **几何平均 / 算术平均**: 衡量频谱的平坦程度
- **物理意义**: 平坦度越低表示环境中反射物体越多（多径丰富）
- **应用场景**: 环境变化检测、存在感知

### 4. 跨通道多样性分析
- **Null 集合交集**: 所有通道共同的 null 子载波
- **Null 集合并集**: 至少一个通道为 null 的子载波
- **多样性增益**: (1 - 交集/单通道) × 100%
- **相关系数**: 通道间的幅度相关性

### 5. 位置精度估算
- **基线分辨率**: 单通道 2.4GHz 约 30cm
- **改进估算**: 分辨率 = 基线 / √N（N 为通道数）
- **多通道优势**: 量化多通道对定位精度的提升

### 6. ADR-073 目标验证
自动检查以下设计目标：
- 子载波乘数 ≥ 3x
- Null 间隙 < 5%
- 分辨率 ≤ 15cm

## 具体技术实现

### 核心类: ChannelCollector

```javascript
class ChannelCollector {
  constructor(channel) {
    this.channel = channel;
    this.freqMhz = 0;
    this.frames = [];  // { amplitudes, phases, rssi, timestamp }
    this.nSubcarriers = 0;
  }
  
  add(amplitudes, phases, rssi, freqMhz) {
    // 存储 IQ 数据的幅度和相位
  }
}
```

### CSI 数据包解析

```javascript
function parseCSIFrame(buf) {
  // Magic: 0xC5110001
  // Header (20 bytes):
  //   - Magic (4 bytes)
  //   - Node ID (1 byte)
  //   - Antenna count (1 byte)
  //   - Subcarrier count (2 bytes)
  //   - Frequency MHz (4 bytes)
  //   - RSSI (1 byte, signed)
  //   - Reserved (7 bytes)
  // Payload: IQ 数据 (I, Q 各 1 byte)
  
  const magic = buf.readUInt32LE(0);
  const nodeId = buf.readUInt8(4);
  const nAntennas = buf.readUInt8(5) || 1;
  const nSubcarriers = buf.readUInt16LE(6);
  const freqMhz = buf.readUInt32LE(8);
  const rssi = buf.readInt8(16);
  
  // 解析 IQ 数据
  for (let sc = 0; sc < nSubcarriers; sc++) {
    const I = buf.readInt8(HEADER_SIZE + sc * 2);
    const Q = buf.readInt8(HEADER_SIZE + sc * 2 + 1);
    amplitudes[sc] = Math.sqrt(I * I + Q * Q);
    phases[sc] = Math.atan2(Q, I);
  }
  
  // 频率到通道号映射
  if (freqMhz >= 2412 && freqMhz <= 2484) {
    channel = freqMhz === 2484 ? 14 : Math.round((freqMhz - 2412) / 5) + 1;
  } else if (freqMhz >= 5180) {
    channel = Math.round((freqMhz - 5000) / 5);  // 5GHz
  }
}
```

### 频谱平坦度计算

```javascript
function computeSpectrumFlatness(frames) {
  const lastFrame = frames[frames.length - 1];
  let logSum = 0, ampSum = 0, count = 0;
  
  for (let i = 0; i < nSubcarriers; i++) {
    if (lastFrame.amplitudes[i] > 0) {
      logSum += Math.log(lastFrame.amplitudes[i]);
      count++;
    }
    ampSum += lastFrame.amplitudes[i];
  }
  
  const geoMean = count > 0 ? Math.exp(logSum / count) : 0;
  const ariMean = n > 0 ? ampSum / n : 0;
  const flatness = ariMean > 0 ? geoMean / ariMean : 0;
  
  // 平坦度范围: 0-1
  // 接近 1: 平坦频谱（空旷环境）
  // 接近 0: 不平坦频谱（多径丰富）
  return flatness;
}
```

### 跨通道相关性计算

```javascript
function computeCrossChannelCorrelation(cc1, cc2) {
  const f1 = cc1.frames[cc1.frames.length - 1];
  const f2 = cc2.frames[cc2.frames.length - 1];
  const len = Math.min(f1.amplitudes.length, f2.amplitudes.length);
  
  // Pearson 相关系数
  let sumXY = 0, sumX = 0, sumY = 0, sumX2 = 0, sumY2 = 0;
  for (let k = 0; k < len; k++) {
    sumX += f1.amplitudes[k];
    sumY += f2.amplitudes[k];
    sumXY += f1.amplitudes[k] * f2.amplitudes[k];
    sumX2 += f1.amplitudes[k] ** 2;
    sumY2 += f2.amplitudes[k] ** 2;
  }
  
  const denom = Math.sqrt((len * sumX2 - sumX * sumX) * (len * sumY2 - sumY * sumY));
  const corr = denom > 0 ? (len * sumXY - sumX * sumY) / denom : 0;
  
  return corr;  // -1 到 1
}
```

### Null 多样性分析

```javascript
function computeNullDiversity(allChannelData) {
  // 收集所有通道的 null 集合
  const allNullSets = allChannelData.map(d => d.nullSet);
  
  // 并集: 至少一个通道为 null 的子载波
  const union = new Set();
  for (const s of allNullSets) for (const idx of s) union.add(idx);
  
  // 交集: 所有通道都为 null 的子载波
  let intersectionCount = 0;
  for (const idx of union) {
    if (allNullSets.every(s => s.has(idx))) intersectionCount++;
  }
  
  // 多样性增益: 多通道相比单通道减少的 null 比例
  const singleNulls = allNullSets[0].size;
  const diversityGainPct = singleNulls > 0
    ? ((1 - intersectionCount / singleNulls) * 100)
    : 0;
  
  return { union, intersectionCount, diversityGainPct };
}
```

### CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| --port | -p | 5006 | UDP 监听端口 |
| --duration | -d | 30 | 测试持续时间（秒） |
| --json | - | false | 输出 JSON 格式 |

## 关键代码路径与文件引用

### 入口点
```
benchmark-rf-scan.js:466-533 (main 函数)
```

### 数据包解析
```
benchmark-rf-scan.js:102-134 (parseCSIFrame)
benchmark-rf-scan.js:136-157 (handlePacket)
```

### 指标计算
```
benchmark-rf-scan.js:163-371 (computeMetrics)
benchmark-rf-scan.js:193-258 (单通道指标)
benchmark-rf-scan.js:270-343 (跨通道分析)
benchmark-rf-scan.js:346-368 (位置精度估算)
```

### 报告生成
```
benchmark-rf-scan.js:377-461 (printReport)
benchmark-rf-scan.js:440-456 (ADR-073 目标验证)
```

### 相关文件
```
docs/adr/ADR-073-multifrequency-mesh-scan.md - 架构设计文档
scripts/benchmark-model.py - 模型性能基准测试（相关工具）
```

## 依赖与外部交互

### 运行时依赖
- **Node.js**: 需要 `util.parseArgs` (Node.js 18+)
- **内置模块**: `dgram`

### 数据输入源
- **UDP 数据包**: 来自 ESP32 固件的 CSI 数据
  - 默认端口: 5006
  - 协议: CSI Magic 0xC5110001
  - 支持 2.4GHz 和 5GHz 频段

### 输出格式

1. **控制台输出**:
   ```
   === RUVIEW RF SCAN BENCHMARK ===
   --- Frames Per Second ---
   Node  Channel  Freq       FPS   Frames  Subcarriers  RSSI
   --- Cross-Channel Null Diversity ---
   --- ADR-073 Targets ---
   [PASS] Subcarrier multiplier >= 3x (actual: 4x)
   ```

2. **JSON 输出**:
   ```json
   {
     "duration_s": 30,
     "totalFrames": 1500,
     "nodes": [...],
     "crossChannel": {
       "diversityGainPct": 75.5,
       "correlations": [...]
     },
     "summary": {
       "estimatedResolutionCm": 15.0,
       "resolutionImprovement": "2.00x"
     }
   }
   ```

### 调用方
- 手动执行用于射频性能评估
- CI/CD 中的多通道功能验证
- 部署前的现场勘测

## 风险、边界与改进建议

### 已知风险

1. **单帧 Null 分析**: 使用最后一帧计算 null 子载波，可能受瞬时噪声影响
   - 建议: 使用多帧平均或多数投票

2. **频率到通道映射简化**: 5GHz 通道映射可能不完整
   - 当前: `channel = Math.round((freqMhz - 5000) / 5)`
   - 问题: 未考虑 DFS 通道和非标准间隔

3. **相关性计算样本**: 仅使用最后一帧计算相关性
   - 建议: 计算多帧平均相关性

4. **分辨率估算简化**: 假设 √N 改进过于理想化
   - 实际改进受通道相关性、天线位置等影响

### 边界条件

1. **最小帧数**: 需要至少 2 帧计算 FPS
2. **单通道模式**: 多通道目标会显示 FAIL（预期行为）
3. **UDP 缓冲区**: 高帧率可能丢包
4. **时间同步**: 跨节点时间戳可能不同步

### 改进建议

1. **多帧统计**:
   ```javascript
   // 计算 null 子载波的时序稳定性
   function computeNullStability(frames) {
     const nullCounts = frames.map(f => 
       f.amplitudes.filter(a => a < NULL_THRESHOLD).length
     );
     return {
       mean: mean(nullCounts),
       std: stddev(nullCounts),
       stability: 1 - stddev(nullCounts) / mean(nullCounts)
     };
   }
   ```

2. **子载波质量评分**:
   ```javascript
   // 为每个子载波计算质量分数
   function computeSubcarrierQuality(frames) {
     // 基于幅度方差、连续性等
   }
   ```

3. **动态阈值**:
   ```javascript
   // 基于噪声底自适应调整 null 阈值
   const noiseFloor = estimateNoiseFloor(frames);
   const dynamicThreshold = noiseFloor * 3;  // 3dB above noise
   ```

4. **频谱可视化**:
   ```javascript
   // 生成 ASCII 频谱图或导出为图像
   function generateSpectrumPlot(channelData) {
     // 使用 terminal-image 或导出 PNG
   }
   ```

5. **长期趋势分析**:
   ```javascript
   // 保存历史数据，检测性能退化
   const history = loadHistory();
   const trend = computeTrend(history, currentMetrics);
   ```

6. **多节点同步验证**:
   ```javascript
   // 检查节点间时间同步状态
   function checkTimeSync(nodes) {
     const timeOffsets = [];
     for (const node of nodes) {
       // 计算与参考时钟的偏移
     }
     return { maxOffset: Math.max(...timeOffsets), synced: maxOffset < 10 };
   }
   ```

### 测试建议

1. 使用信号发生器生成已知模式的信号验证解析准确性
2. 在不同环境（空旷、多径丰富）中测试 flatness 指标
3. 验证多通道 diversity gain 计算的正确性
4. 长时间运行测试检查内存使用稳定性
