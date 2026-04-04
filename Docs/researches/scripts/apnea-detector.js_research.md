# 研究报告: scripts/apnea-detector.js

## 场景与职责

`apnea-detector.js` 是实现 **ADR-077: Breathing Disorder Screening** 的呼吸暂停/低通气检测工具。该脚本用于监测呼吸率时间序列数据，识别呼吸暂停（Apnea）和低通气（Hypopnea）事件，并计算 AHI（Apnea-Hypopnea Index，呼吸暂停低通气指数）进行睡眠呼吸障碍的预筛查。

**重要声明**: 这是一个预筛查工具，**不是**临床诊断设备。用户应咨询医生并进行多导睡眠监测（Polysomnography）以获得确诊。

该脚本支持两种工作模式：
1. **实时 UDP 模式**: 监听 ESP32 节点发送的生命体征数据包，实时检测呼吸事件
2. **回放模式**: 分析已录制的 CSI JSONL 文件，用于离线分析和算法验证

## 功能点目的

### 1. 呼吸事件检测
- **呼吸暂停 (Apnea)**: 呼吸率低于阈值（默认 3.0 BPM）持续超过最小持续时间（默认 10 秒）
- **低通气 (Hypopnea)**: 呼吸率从基线下降超过指定比例（默认 50%）但未达到呼吸暂停阈值
- **事件升级**: 低通气事件期间如果呼吸率进一步下降到呼吸暂停阈值，自动升级为呼吸暂停事件

### 2. AHI 计算与严重程度分级
- 计算每小时呼吸事件数量（AHI）
- 根据 AHI 值分级严重程度：
  - Normal: AHI < 5
  - Mild: 5 ≤ AHI < 15
  - Moderate: 15 ≤ AHI < 30
  - Severe: AHI ≥ 30

### 3. 基线呼吸率自适应
- 使用指数移动平均（EMA）计算滚动基线呼吸率
- 仅使用"正常"呼吸数据更新基线（呼吸率 > 阈值×2 且 < 基线×2）
- 慢速适应（alpha = 0.005），约 5 分钟窗口

### 4. 统计报告
- 总事件数、呼吸暂停数、低通气数
- 平均持续时间、最长事件
- 每小时事件分布直方图
- 事件时间线

## 具体技术实现

### 核心类: ApneaDetector

```javascript
class ApneaDetector {
  constructor(opts) {
    this.apneaThresh = opts.apneaThresh;      // 呼吸暂停阈值 (默认 3.0 BPM)
    this.hypopneaDrop = opts.hypopneaDrop;    // 低通气下降比例 (默认 0.5 = 50%)
    this.minDurationSec = opts.minDurationSec; // 最小事件持续时间 (默认 10s)
    this.baselineAlpha = 0.005;               // EMA 适应速率
  }
}
```

### 事件检测算法流程

1. **基线更新** (仅当呼吸率正常时):
   ```javascript
   if (br > this.apneaThresh * 2 && (!this.baselineBR || br < this.baselineBR * 2)) {
     this.baselineBR = this.baselineBR * (1 - this.baselineAlpha) + br * this.baselineAlpha;
   }
   ```

2. **事件状态判断**:
   ```javascript
   const isApnea = br < this.apneaThresh;
   const isHypopnea = this.baselineBR && br < this.baselineBR * (1 - this.hypopneaDrop) && !isApnea;
   ```

3. **事件生命周期管理**:
   - 事件开始: 首次检测到异常呼吸率
   - 事件持续: 继续收集呼吸率样本
   - 事件升级: Hypopnea → Apnea 如果呼吸率进一步下降
   - 事件结束: 呼吸率恢复正常且持续时间 ≥ minDurationSec

### 数据包解析

支持两种数据格式：

1. **JSONL 格式** (回放模式):
   ```javascript
   { type: 'vitals', timestamp: 1234567890, node_id: 1, breathing_bpm: 12.5 }
   ```

2. **UDP 二进制格式** (实时模式，ADR-018 协议):
   ```
   Magic (4 bytes): 0xC5110002 或 0xC5110004
   Node ID (1 byte)
   Reserved (1 byte)
   Breathing BPM (2 bytes, uint16 LE, 除以 100)
   ```

### CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| --port | -p | 5006 | UDP 监听端口 |
| --replay | -r | - | 回放文件路径 |
| --json | - | false | 输出 JSON 格式 |
| --interval | -i | 5000 | 状态打印间隔 (ms) |
| --apnea-threshold | - | 3.0 | 呼吸暂停阈值 (BPM) |
| --hypopnea-drop | - | 0.5 | 低通气下降比例 |
| --min-duration | - | 10 | 最小事件持续时间 (秒) |

## 关键代码路径与文件引用

### 入口点
```
scripts/apnea-detector.js (lines 406-410)
```

### 核心检测逻辑
```
apnea-detector.js:82-141 (ApneaDetector.ingest)
apnea-detector.js:143-159 (ApneaDetector.getAHI)
apnea-detector.js:169-185 (ApneaDetector.getEventSummary)
```

### 数据解析
```
apnea-detector.js:191-194 (parseVitalsJsonl)
apnea-detector.js:196-205 (parseVitalsUdp)
```

### 回放模式
```
apnea-detector.js:210-329 (startReplay)
```

### 实时模式
```
apnea-detector.js:334-401 (startLive)
```

## 依赖与外部交互

### 运行时依赖
- **Node.js**: 需要 `util.parseArgs` (Node.js 18+)
- **内置模块**: `dgram`, `fs`, `readline`

### 数据输入源
1. **UDP 数据包**: 来自 ESP32 固件的生命体征数据
   - 默认端口: 5006
   - 协议: ADR-018 (Vitals Magic: 0xC5110002, Fused Magic: 0xC5110004)

2. **JSONL 文件**: 录制的 CSI 数据
   - 路径示例: `data/recordings/overnight-1775217646.csi.jsonl`
   - 格式: 每行一个 JSON 对象

### 相关 ADR
- **ADR-077**: `docs/adr/ADR-077-novel-rf-sensing-applications.md` - 呼吸障碍筛查架构
- **ADR-018**: 数据包格式定义（在代码中引用）

### 调用方
- 手动执行用于睡眠监测实验
- 可能被集成到自动化睡眠分析流程中

## 风险、边界与改进建议

### 已知风险

1. **医疗免责声明**: 脚本明确标注非诊断设备，但用户可能误解结果
   - 缓解: 每次输出都包含免责声明

2. **基线初始化**: 初始几分钟基线不稳定，可能误检
   - 风险: 检测开始时可能产生假阳性

3. **UDP 数据丢失**: 实时模式下网络丢包可能导致事件检测不完整

4. **时间戳精度**: 依赖系统时间戳，如果设备时钟不同步可能影响分析

### 边界条件

1. **最小持续时间过滤**: 短于 10 秒的事件被忽略，可能漏检短呼吸暂停
2. **单节点限制**: 当前实现仅分析单个节点的数据，未融合多节点信息
3. **内存增长**: 长时间运行会累积事件列表，可能占用大量内存

### 改进建议

1. **多节点融合**: 支持多个 ESP32 节点的数据融合，提高检测准确性
   ```javascript
   // 建议: 按 nodeId 分别维护 ApneaDetector 实例
   const nodeDetectors = new Map();
   ```

2. **滑动窗口 AHI**: 实时计算最近 1 小时的 AHI，而非累计 AHI
   ```javascript
   // 建议: 使用循环缓冲区存储最近 1 小时的事件
   ```

3. **信号质量评估**: 添加 CSI 信号质量指标，低质量数据时暂停检测

4. **配置持久化**: 支持从配置文件加载阈值参数

5. **数据导出**: 支持将检测结果导出为标准睡眠报告格式（如 EDF）

6. **事件音频标记**: 在检测到事件时添加音频标记，便于与多导睡眠监测数据对齐

### 测试建议

1. 使用已知呼吸暂停的录制数据验证检测准确性
2. 测试边界条件：
   - 呼吸率恰好等于阈值
   - 事件持续时间恰好等于最小持续时间
   - 非常长的监测会话（8+ 小时）
3. 测试不同参数组合对敏感度的影响
