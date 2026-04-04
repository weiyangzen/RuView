# 研究文档: deep-scan.js

## 场景与职责

`deep-scan.js` 是一个综合性的 RF（射频）情报收集和分析工具，通过监听 ESP32 节点发送的 CSI（Channel State Information）数据，生成关于房间内人员、活动、生命体征、物体和环境的深度报告。该脚本展示了 WiFi 感知技术能够提取的丰富信息，无需摄像头、可穿戴设备或麦克风。

### 核心职责
1. **多类型数据包接收**: 同时处理原始 CSI、生命体征和特征向量三种数据包格式
2. **实时数据分析**: 计算 RSSI、幅度、方差等统计指标
3. **人员检测**: 基于 presence 分数判断房间内是否有人
4. **活动识别**: 通过运动能量和变异性识别具体活动类型
5. **生命体征监测**: 估算呼吸率和心率
6. **物体检测**: 识别金属物体、动态区域和静态环境
7. **位置估算**: 基于 RSSI 估算与节点的距离和相对位置

### 应用场景
- **安全监控**: 检测未授权人员进入
- **健康监测**: 无接触式生命体征跟踪
- **活动分析**: 理解房间内人员的行为模式
- **环境感知**: 映射房间内的物体和结构
- **演示展示**: 展示 WiFi 感知的强大能力

## 功能点目的

### 1. 多模态数据融合
脚本同时处理三种 ESP32 数据包：

| Magic | 类型 | 内容 | 用途 |
|-------|------|------|------|
| 0xC5110001 | 原始 CSI | I/Q 数据、子载波幅度 | 物体检测、环境分析 |
| 0xC5110002 | 生命体征 | 呼吸率、心率、运动 | 健康监测、活动识别 |
| 0xC5110003 | 特征向量 | 8 维处理特征 | 快速状态评估 |

### 2. 活动识别算法
基于运动能量的统计特征识别活动：

```
avg_motion < 1:              静止 - 阅读、观看或睡眠
avg_motion < 3 && std < 2:   轻节奏运动 - 打字
avg_motion < 3 && std >= 2:  不规则轻运动 - 交谈或打电话
avg_motion < 8:              中等活动 - 手势、移动、伸手
avg_motion >= 8:             高活动 - 行走、锻炼、站立
```

### 3. 生命体征分析
- **呼吸率**: 12-25 BPM 正常范围
- **心率**: 60-100 BPM 正常范围
- **变异性分析**: 判断压力水平和活动状态

### 4. 物体检测原理
基于子载波方差分类：
- **金属物体**: 幅度接近零的 null 子载波
- **动态区域**: 高方差子载波（人体活动）
- **静态环境**: 低方差子载波（墙壁、家具）

## 具体技术实现

### 数据存储结构

```javascript
// 生命体征数据
vitals = {
  [nodeId]: [
    {
      time: timestamp,
      br: breathingRate,      // 呼吸率 (BPM)
      hr: heartRate,          // 心率 (BPM)
      rssi: signalStrength,   // 信号强度 (dBm)
      persons: personCount,   // 检测到的人数
      motion: motionEnergy,   // 运动能量
      presence: presenceScore // 存在分数
    }
  ]
}

// 特征数据
features = {
  [nodeId]: [
    {
      time: timestamp,
      features: [f0, f1, ..., f7]  // 8 维特征向量
    }
  ]
}

// 原始 CSI 数据
raw = {
  [nodeId]: [
    {
      time: timestamp,
      amps: [amplitude, ...],  // 子载波幅度数组
      rssi: signalStrength,
      nSub: numSubcarriers     // 子载波数量
    }
  ]
}
```

### 数据包解析

```javascript
server.on('message', (buf, rinfo) => {
  if (buf.length < 5) return
  
  const magic = buf.readUInt32LE(0)  // 小端序读取 magic
  const nid = buf[4]                  // 节点 ID
  
  switch (magic) {
    case 0xC5110001:  // 原始 CSI
      if (buf.length > 20) {
        const iq = buf.subarray(20)
        const nSub = Math.floor(iq.length / 2)
        const amps = []
        
        // 解析 I/Q 对并计算幅度
        for (let i = 0; i < nSub * 2; i += 2) {
          const I = iq.readInt8(i)
          const Q = iq.readInt8(i + 1)
          amps.push(Math.sqrt(I * I + Q * Q))
        }
        
        raw[nid].push({
          time: Date.now(),
          amps,
          rssi: buf.readInt8(5),
          nSub
        })
      }
      break
      
    case 0xC5110002:  // 生命体征
      if (buf.length >= 32) {
        vitals[nid].push({
          time: Date.now(),
          br: buf.readUInt16LE(6) / 100,      // 缩放因子 100
          hr: buf.readUInt32LE(8) / 10000,    // 缩放因子 10000
          rssi: buf.readInt8(12),
          persons: buf[13],
          motion: buf.readFloatLE(16),
          presence: buf.readFloatLE(20)
        })
      }
      break
      
    case 0xC5110003:  // 特征向量
      if (buf.length >= 48) {
        const f = []
        for (let i = 0; i < 8; i++) {
          f.push(buf.readFloatLE(16 + i * 4))
        }
        features[nid].push({ time: Date.now(), features: f })
      }
      break
  }
})
```

### 统计分析函数

```javascript
// 平均值
function avg(arr) {
  return arr.length ? arr.reduce((a, b) => a + b) / arr.length : 0
}

// 标准差
function std(arr) {
  const m = avg(arr)
  return Math.sqrt(
    arr.reduce((s, v) => s + (v - m) ** 2, 0) / (arr.length || 1)
  )
}

// 进度条渲染
function bar(v, max = 20) {
  const filled = Math.min(Math.round(v * max), max)
  const empty = Math.max(max - filled, 0)
  return '█'.repeat(filled) + '░'.repeat(empty)
}
```

### 距离估算

```javascript
// 基于 RSSI 的自由空间路径损耗模型
// 假设参考距离 1 米处 RSSI 为 -30 dBm
const avgRssi = avg(rssis)
const dist = Math.pow(10, (-30 - avgRssi) / 20)
```

### 子载波分类

```javascript
// 计算每子载波均值和方差
const ampMeans = new Float64Array(nSub)
const ampVars = new Float64Array(nSub)

// 第一遍：计算均值
for (const f of frames) {
  for (let i = 0; i < nSub; i++) {
    ampMeans[i] += f.amps[i]
  }
}
for (let i = 0; i < nSub; i++) {
  ampMeans[i] /= frames.length
}

// 第二遍：计算方差
for (const f of frames) {
  for (let i = 0; i < nSub; i++) {
    ampVars[i] += (f.amps[i] - ampMeans[i]) ** 2
  }
}
for (let i = 0; i < nSub; i++) {
  ampVars[i] = Math.sqrt(ampVars[i] / frames.length)
}

// 分类
const overallMean = ampMeans.reduce((a, b) => a + b) / nSub
for (let i = 0; i < nSub; i++) {
  if (ampMeans[i] < overallMean * 0.15) {
    nullCount++  // 金属物体
  } else if (ampVars[i] > 1.0) {
    dynamicCount++  // 动态区域（人体）
  } else {
    staticCount++  // 静态环境
  }
}
```

## 关键代码路径与文件引用

### 本文件关键部分

| 代码段 | 行号 | 职责 |
|--------|------|------|
| CLI 参数解析 | 11-18 | 端口、绑定地址、持续时间 |
| 数据存储初始化 | 24-26 | vitals、features、raw 对象 |
| UDP socket 创建 | 28 | dgram.createSocket('udp4') |
| 数据包处理回调 | 30-60 | 三种 magic 类型的解析 |
| 统计函数 | 73-74 | avg、std 计算 |
| 报告生成 | 76-235 | 8 个分析部分的输出 |

### 报告结构

```javascript
function report() {
  // 1. WHO'S THERE - 人员检测
  console.log('\n📡 WHO IS IN THE ROOM')
  
  // 2. ACTIVITY DETECTION - 活动识别
  console.log('\n🏃 ACTIVITY DETECTION')
  
  // 3. VITAL SIGNS - 生命体征
  console.log('\n❤️  VITAL SIGNS')
  
  // 4. POSITION IN ROOM - 位置估算
  console.log('\n📏 POSITION IN ROOM')
  
  // 5. OBJECTS DETECTED - 物体检测
  console.log('\n🪑 OBJECTS DETECTED')
  
  // 6. ELECTRONICS - 电子设备（硬编码列表）
  console.log('\n💻 ELECTRONICS')
  
  // 7. INVISIBLE PHYSICS - 物理特性
  console.log('\n🔬 INVISIBLE PHYSICS')
  
  // 8. RF FINGERPRINT - 特征指纹
  console.log('\n🧬 YOUR RF FINGERPRINT RIGHT NOW')
}
```

### 协议定义

- **ADR-018**: `docs/adr/ADR-018-esp32-dev-implementation.md` - 原始 CSI 格式
- **ADR-069**: `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` - 特征向量格式

### 相关脚本

- `scripts/rf-scan.js` - 基础 CSI 扫描和显示
- `scripts/seed_csi_bridge.py` - 数据桥接到 Seed

## 依赖与外部交互

### Node.js 内置模块
```javascript
const dgram = require('dgram')       // UDP socket
const { parseArgs } = require('util') // CLI 参数解析
```

### 外部依赖
- **无外部依赖** - 纯 Node.js 标准库实现

### 系统交互

```
┌─────────────┐     UDP Port 5006     ┌──────────────────┐
│ ESP32 Node  │ ─────────────────────> │   deep-scan.js   │
│ (CSI data)  │   ADR-018/0002/0003    │                  │
└─────────────┘                        └────────┬─────────┘
                                                │
                                                v
                                      ┌─────────────────┐
                                      │  Terminal Report │
                                      │  (ASCII output)  │
                                      └─────────────────┘
```

### CLI 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--port` | 5006 | UDP 监听端口 |
| `--bind` | 0.0.0.0 | 绑定地址 |
| `--duration` | 10 | 扫描持续时间（秒） |

## 风险、边界与改进建议

### 已知风险

1. **硬编码电子设备列表**
   - 第 181-189 行的设备列表是硬编码的
   - 不反映实际环境
   - 缓解: 从 WiFi 扫描动态获取

2. **RSSI 距离模型简化**
   - 使用简化的自由空间路径损耗模型
   - 未考虑多径、障碍物、天线方向性
   - 距离估算误差可能很大

3. **活动识别阈值固定**
   - 运动能量阈值是经验值
   - 不同环境可能需要不同阈值
   - 缓解: 添加校准模式

4. **单线程数据收集**
   - 所有数据处理在事件循环中完成
   - 高帧率时可能丢包
   - 缓解: 增加缓冲区大小

5. **无持久化存储**
   - 数据仅保存在内存中
   - 进程退出后数据丢失
   - 缓解: 添加日志文件输出

### 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 最小数据包 | 5 字节 | magic (4) + node_id (1) |
| 扫描时长 | 用户指定 | 默认 10 秒 |
| 节点数量 | 无限制 | 内存限制 |
| 数据包类型 | 3 种 | 0xC5110001/0002/0003 |
| 子载波数 | 可变 | 取决于 ESP32 配置 |

### 改进建议

1. **动态设备发现**
   ```javascript
   // 集成 WiFi 扫描结果
   const wifiScan = require('./wifi-scan')
   const devices = await wifiScan.getNetworks()
   // 动态生成电子设备列表
   ```

2. **校准模式**
   ```javascript
   // 添加 --calibrate 选项
   // 学习环境的基线特征
   // 自适应调整阈值
   ```

3. **数据持久化**
   ```javascript
   // 添加 --output 选项
   const fs = require('fs')
   fs.writeFileSync(outputFile, JSON.stringify({
     vitals, features, raw, report: generateReport()
   }))
   ```

4. **实时流式输出**
   ```javascript
   // 添加 --stream 选项
   // 每秒输出一次中间结果
   // 而不是最后统一报告
   ```

5. **多节点融合**
   ```javascript
   // 添加位置三角测量
   // 使用多个节点的距离估算
   // 计算 2D/3D 位置
   ```

6. **机器学习分类**
   ```javascript
   // 使用预训练模型识别活动
   // 替代基于阈值的方法
   // 提高准确性
   ```

7. **Web 界面**
   ```javascript
   // 添加 --web 选项启动 HTTP 服务器
   // 实时图表和可视化
   // 历史数据浏览
   ```

### 测试建议

```bash
# 基础扫描测试
node scripts/deep-scan.js --duration 30

# 指定端口和地址
node scripts/deep-scan.js --port 5006 --bind 192.168.1.20 --duration 60

# 长时间监控（输出到文件）
node scripts/deep-scan.js --duration 300 > scan-report.txt
```

### 算法验证

```javascript
// 测试统计函数
function testStats() {
  const arr = [1, 2, 3, 4, 5]
  assert(avg(arr) === 3)
  assert(Math.abs(std(arr) - 1.414) < 0.001)
}

// 测试距离计算
function testDistance() {
  // RSSI -30 dBm @ 1m, -50 dBm @ 10m
  const dist = Math.pow(10, (-30 - (-50)) / 20)
  assert(Math.abs(dist - 10) < 0.1)
}
```

---

**研究日期**: 2026-04-05  
**文件版本**: 基于仓库 HEAD  
**相关 ADR**: ADR-018, ADR-069  
**物理原理**: Fresnel 区域、多径传播、自由空间路径损耗
