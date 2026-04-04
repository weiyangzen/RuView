# 研究文档: `examples/sleep/apnea_screener.py`

**研究执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  
**目标文件**: `/home/sansha/Github/RuView/examples/sleep/apnea_screener.py`

---

## 1. 场景与职责

### 1.1 应用场景

`apnea_screener.py` 是 RuView 平台睡眠呼吸暂停筛查模块的 Python 示例实现，用于**非接触式睡眠呼吸暂停 (Sleep Apnea) 预筛查**。该脚本通过 60 GHz 毫米波雷达 (MR60BHA2) 实时监测用户呼吸频率，检测呼吸暂停事件（呼吸停止超过10秒），并计算 AHI (Apnea-Hypopnea Index，呼吸暂停低通气指数) 来评估睡眠呼吸暂停的严重程度。

**典型使用场景**:
- 家庭睡眠健康监测（非医疗级筛查）
- 睡眠研究实验室的初步筛查工具
- 长期睡眠趋势跟踪（配合 `--duration` 参数运行数小时）

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **呼吸监测** | 从 MR60BHA2 传感器读取实时呼吸频率 (BR) 和心率 (HR) |
| **事件检测** | 检测呼吸暂停 (Apnea: BR=0 >10s) 和低通气 (Hypopnea: BR<6/min) |
| **AHI 计算** | 计算每小时呼吸暂停事件数，按临床标准分级 |
| **结果报告** | 输出筛查结果和医学分级建议（含非医疗免责声明） |

### 1.3 临床参考标准

脚本实现了国际通用的 OSA (阻塞性睡眠呼吸暂停) 分级标准:
- **正常**: AHI < 5 事件/小时
- **轻度 OSA**: AHI 5-14 事件/小时
- **中度 OSA**: AHI 15-29 事件/小时
- **重度 OSA**: AHI >= 30 事件/小时

---

## 2. 功能点目的

### 2.1 功能模块分解

```
┌─────────────────────────────────────────────────────────────┐
│                    apnea_screener.py                        │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  串口数据   │  │  事件检测   │  │     AHI 计算        │  │
│  │  解析模块   │→ │  与状态机   │→ │   与分级报告        │  │
│  │             │  │             │  │                     │  │
│  │ - RE_BR     │  │ - 呼吸暂停  │  │ - 事件统计          │  │
│  │ - RE_HR     │  │ - 低通气    │  │ - AHI 公式          │  │
│  │ - RE_PRES   │  │ - 状态跟踪  │  │ - 临床分级          │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点详细说明

#### 2.2.1 串口数据解析

**目的**: 从 MR60BHA2 毫米波雷达的 ESPHome 日志输出中提取生命体征数据。

**解析的数据类型**:
| 数据类型 | 正则表达式 | 示例匹配 |
|---------|-----------|---------|
| 呼吸频率 (BR) | `r"'Real-time respiratory rate'.*?(\d+\.?\d*)"` | `'Real-time respiratory rate': 16.0` |
| 心率 (HR) | `r"'Real-time heart rate'.*?(\d+\.?\d*)"` | `'Real-time heart rate': 72.0 bpm` |
| 人员存在 | `r"'Person Information'.*?state\s+(ON\|OFF)"` | `'Person Information'...state ON` |

**技术细节**:
- 使用 `serial.Serial` 以 115200 波特率读取串口
- 通过 `RE_ANSI` 正则去除 ANSI 转义序列（颜色代码）
- 采用 `errors="replace"` 处理可能的编码错误

#### 2.2.2 呼吸暂停事件检测

**目的**: 实时识别呼吸暂停 (Apnea) 和低通气 (Hypopnea) 事件。

**检测逻辑**:
```python
# 呼吸暂停检测阈值
APNEA_THRESHOLD_SEC = 10  # 呼吸停止超过10秒 = 呼吸暂停
HYPOPNEA_BR = 6.0         # 呼吸频率 < 6次/分钟 = 低通气
```

**状态机实现**:
```
状态: NOT_IN_APNEA ──(BR==0 && gap>=10s)──→ 状态: IN_APNEA
       ↑                                        │
       └────────(BR>0)─────────────────────────┘
                    触发: APNEA EVENT ENDED
```

**事件记录**:
- `apnea_events[]`: 存储每次呼吸暂停的持续时间（秒）
- `hypopnea_events[]`: 存储低通气事件的呼吸频率值
- `in_apnea`: 布尔标志，表示当前是否处于呼吸暂停状态
- `apnea_start`: 记录呼吸暂停开始时间戳

#### 2.2.3 AHI 计算与分级

**目的**: 根据检测到的呼吸事件计算 AHI 指数并进行临床分级。

**计算公式**:
```python
ahi = (len(apnea_events) + len(hypopnea_events)) / max(duration_hr, 0.01)
```

**分级输出**:
```python
if ahi < 5:
    print("Classification: Normal (AHI < 5)")
elif ahi < 15:
    print("Classification: Mild OSA (AHI 5-14)")
elif ahi < 30:
    print("Classification: Moderate OSA (AHI 15-29)")
else:
    print("Classification: Severe OSA (AHI >= 30)")
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主循环流程图

```
初始化串口连接
    ↓
初始化数据缓冲区 (br_history, apnea_events, hypopnea_events)
    ↓
进入主循环 (while time.time() - start < args.duration)
    ↓
读取串口一行数据 ──→ 解码 UTF-8 ──→ 去除 ANSI 颜色代码
    ↓
正则匹配 BR/HR/Presence
    ↓
┌─────────────────────────────────────────────────────┐
│ 如果匹配到 BR:                                       │
│   - 更新 br_history ( maxlen=600 )                  │
│   - 如果 BR > 0:                                     │
│       * 更新 last_br_time, last_br_value            │
│       * 如果 in_apnea: 结束呼吸暂停，记录持续时间    │
│       * 如果 BR < HYPOPNEA_BR: 记录低通气事件        │
│   - 如果 BR == 0 且 gap >= 10s:                     │
│       * 标记 in_apnea = True                        │
│       * 记录 apnea_start                            │
└─────────────────────────────────────────────────────┘
    ↓
每10秒输出状态行 (elapsed | BR | HR | Apneas | Hypopneas | Status)
    ↓
循环结束或 KeyboardInterrupt
    ↓
关闭串口，计算并输出最终 AHI 报告
```

#### 3.1.2 呼吸暂停检测算法详解

```python
# 核心检测逻辑 (简化版)
if br > 0:
    # 正常呼吸，更新最后呼吸时间
    last_br_time = time.time()
    last_br_value = br
    
    # 如果之前在呼吸暂停状态，现在结束了
    if in_apnea:
        duration = time.time() - apnea_start
        apnea_events.append(duration)
        in_apnea = False
        
    # 低通气检测
    if br < HYPOPNEA_BR:
        hypopnea_events.append(br)
        
elif br == 0 and not in_apnea:
    # 呼吸停止，计算间隔
    gap = time.time() - last_br_time
    if gap >= APNEA_THRESHOLD_SEC:
        # 触发呼吸暂停事件
        in_apnea = True
        apnea_start = last_br_time
```

### 3.2 数据结构

#### 3.2.1 核心数据结构

| 变量名 | 类型 | 用途 |
|--------|------|------|
| `br_history` | `collections.deque(maxlen=600)` | 呼吸频率历史（最多600个样本，约10分钟@1Hz） |
| `apnea_events` | `list` | 呼吸暂停事件持续时间列表 |
| `hypopnea_events` | `list` | 低通气事件呼吸频率值列表 |
| `last_br_time` | `float` | 上次检测到有效呼吸的时间戳 |
| `last_br_value` | `float` | 上次检测到的呼吸频率值 |
| `last_hr` | `float` | 上次检测到的心率值 |
| `in_apnea` | `bool` | 当前是否处于呼吸暂停状态 |
| `apnea_start` | `float` | 当前呼吸暂停事件开始时间戳 |

#### 3.2.2 常量定义

```python
APNEA_THRESHOLD_SEC = 10   # 呼吸暂停判定阈值（秒）
HYPOPNEA_BR = 6.0          # 低通气判定阈值（次/分钟）
```

### 3.3 协议与命令

#### 3.3.1 串口通信协议

| 参数 | 值 | 说明 |
|------|-----|------|
| 波特率 | 115200 | 标准 ESPHome 日志波特率 |
| 数据位 | 8 | 标准配置 |
| 停止位 | 1 | 标准配置 |
| 超时 | 1秒 | `serial.Serial(timeout=1)` |

#### 3.3.2 ESPHome 日志格式协议

MR60BHA2 传感器通过 ESPHome 输出结构化日志，示例:
```
[12:34:56][D][sensor:094]: 'Real-time respiratory rate': Sending state 16.00000
[12:34:56][D][sensor:094]: 'Real-time heart rate': Sending state 72.00000 bpm
[12:34:56][D][binary_sensor:036]: 'Person Information': Sending state ON
```

脚本通过正则表达式从这些日志行中提取数值。

---

## 4. 关键代码路径与文件引用

### 4.1 本文件代码路径

| 行号 | 代码段 | 功能 |
|------|--------|------|
| 21-24 | 正则表达式定义 | 定义 BR/HR/Presence/ANSI 匹配模式 |
| 26-27 | 阈值常量 | 呼吸暂停和低通气判定阈值 |
| 30-35 | `main()` 参数解析 | `--port`, `--baud`, `--duration` |
| 37 | 串口初始化 | `serial.Serial(args.port, args.baud, timeout=1)` |
| 46-55 | 状态变量初始化 | 缓冲区、事件列表、时间跟踪 |
| 57-100 | 主数据读取循环 | 串口读取、解析、事件检测 |
| 62-85 | 呼吸频率处理 | BR 解析、暂停检测、事件记录 |
| 87-89 | 心率处理 | HR 解析 |
| 91-97 | 状态输出 | 每10秒打印监控状态 |
| 102-125 | 结果报告 | AHI 计算、分级、免责声明 |

### 4.2 项目内相关文件

#### 4.2.1 直接调用/被调用关系

```
apnea_screener.py
    ├── 调用 ──→ pyserial (外部库)
    ├── 类似实现 ──→ examples/medical/vitals_suite.py (更完整的生命体征套件)
    ├── 类似实现 ──→ examples/stress/hrv_stress_monitor.py (HRV 压力监测)
    ├── 类似实现 ──→ examples/ruview_live.py (统一仪表板，支持融合)
    ├── 相关脚本 ──→ scripts/apnea-detector.js (Node.js 版本，ADR-077)
    ├── 相关脚本 ──→ scripts/sleep-monitor.js (睡眠分期监测)
    ├── 相关脚本 ──→ scripts/mmwave_fusion_bridge.py (mmWave + CSI 融合)
    └── 底层实现 ──→ firmware/esp32-csi-node/main/mmwave_sensor.c/h (固件驱动)
```

#### 4.2.2 相关文件详细说明

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `examples/medical/vitals_suite.py` | 功能扩展 | 包含 apnea_screener 全部功能 + 血压估计 + HRV + 睡眠分期等10项功能 |
| `examples/ruview_live.py` | 融合版本 | 支持 mmWave + CSI 融合，包含呼吸暂停检测的增强版本 |
| `scripts/apnea-detector.js` | Node.js 实现 | ADR-077 定义的呼吸暂停检测器，支持 UDP 实时流和 JSONL 回放 |
| `scripts/sleep-monitor.js` | 配套工具 | ADR-077 睡眠分期监测，生成睡眠图 (hypnogram) |
| `firmware/esp32-csi-node/main/mmwave_sensor.c` | 底层驱动 | MR60BHA2 的 ESP32 固件驱动，实现二进制帧解析 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_sleep_apnea.rs` | Rust 实现 | ADR-041 医疗模块的 Rust 实现，用于 WASM 边缘计算 |

### 4.3 代码复用与继承

`apnea_screener.py` 的检测逻辑被以下文件复用/扩展:

1. **vitals_suite.py** (第 76-143 行):
   - 复用了相同的呼吸暂停检测逻辑
   - 增加了咳嗽检测和打鼾检测
   - 增加了睡眠分期分类

2. **apnea-detector.js** (第 58-186 行):
   - Node.js 版本的 ApneaDetector 类
   - 增加了基线 BR 的自适应计算（指数移动平均）
   - 支持更复杂的低通气检测（基于基线的百分比下降）

3. **med_sleep_apnea.rs** (第 62-202 行):
   - Rust 实现的 `SleepApneaDetector` 结构体
   - 使用固定大小的环形缓冲区 (`MAX_EPISODES = 256`)
   - 实现了事件驱动的输出机制 (`EVENT_APNEA_START`, `EVENT_APNEA_END`, `EVENT_AHI_UPDATE`)

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

| 模块 | 类型 | 用途 |
|------|------|------|
| `argparse` | 标准库 | 命令行参数解析 |
| `collections` | 标准库 | `deque` 用于固定大小的历史缓冲区 |
| `re` | 标准库 | 正则表达式解析传感器输出 |
| `serial` | 第三方 (pyserial) | 串口通信 |
| `sys` | 标准库 | 系统相关功能 |
| `time` | 标准库 | 时间戳和计时 |

### 5.2 硬件依赖

| 硬件 | 型号 | 通信方式 | 数据源 |
|------|------|----------|--------|
| 毫米波雷达 | Seeed MR60BHA2 (60 GHz) | UART @ 115200 | ESPHome 日志输出 |
| 微控制器 | ESP32-C6 | 内置 | 运行 ESPHome 固件 |

### 5.3 外部交互

**无网络交互**。该脚本为纯本地串口读取工具，不涉及:
- 网络通信
- 文件写入（仅控制台输出）
- 数据库存储
- 云服务调用

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 医学免责声明风险

**风险**: 脚本已在输出中明确标注 `NOT A MEDICAL DEVICE`，但用户可能误将筛查结果作为诊断依据。

**当前缓解措施**:
- 输出明确的非医疗免责声明
- 建议用户咨询睡眠专家

#### 6.1.2 检测准确性风险

| 风险点 | 说明 | 影响 |
|--------|------|------|
| 单传感器依赖 | 仅使用 mmWave，无备用传感器 | 传感器故障时完全失效 |
| 无运动补偿 | 体动可能误触发呼吸暂停检测 | 假阳性增加 |
| 固定阈值 | APNEA_THRESHOLD_SEC = 10s 为硬编码 | 无法适应个体差异 |
| BR=0 假设 | 假设传感器在呼吸停止时输出 BR=0 | 取决于传感器实现 |

#### 6.1.3 代码健壮性风险

| 风险点 | 位置 | 说明 |
|--------|------|------|
| 无数据验证 | 第 64 行 | `float(m.group(1))` 可能抛出异常（尽管正则已过滤） |
| 无串口重连 | 第 37 行 | 串口断开后不会自动恢复 |
| 无超时处理 | 主循环 | 传感器停止输出时，程序会无限等待 |
| 整数溢出风险 | 第 109 行 | `elapsed % 10` 在极长运行时可能溢出（Python int 无上限，风险极低） |

### 6.2 边界条件

#### 6.2.1 输入边界

| 边界条件 | 行为 |
|----------|------|
| 传感器未连接 | `serial.Serial()` 抛出 `SerialException`，程序崩溃 |
| 传感器输出异常值 | 正则匹配失败，数据被忽略 |
| BR 持续为 0 | 可能产生超长呼吸暂停事件（直到程序结束） |
| 运行时间 < 10 秒 | 无法触发呼吸暂停检测（需要连续10秒 BR=0） |
| 运行时间极短 | AHI 计算分母接近 0，使用 `max(duration_hr, 0.01)` 保护 |

#### 6.2.2 性能边界

| 指标 | 值 | 说明 |
|------|-----|------|
| 内存使用 | O(600) | `br_history` 固定 600 个元素 |
| CPU 使用 | 低 | 简单的正则匹配和状态机 |
| 响应延迟 | <1s | 受限于传感器输出频率 (~1Hz) |

### 6.3 改进建议

#### 6.3.1 功能增强

| 优先级 | 建议 | 参考实现 |
|--------|------|----------|
| 高 | 增加数据持久化（CSV/JSON 输出） | `scripts/apnea-detector.js` 的 JSON 输出模式 |
| 高 | 支持 CSI 传感器融合 | `examples/ruview_live.py` 的融合逻辑 |
| 中 | 自适应基线计算 | `scripts/apnea-detector.js` 的 EMA 基线 |
| 中 | 增加体动检测过滤 | `examples/medical/vitals_suite.py` 的活动状态检测 |
| 低 | 实时图表显示 | `examples/ruview_live.py` 的显示逻辑 |

#### 6.3.2 代码健壮性改进

```python
# 建议 1: 增加异常处理
 try:
     ser = serial.Serial(args.port, args.baud, timeout=1)
 except serial.SerialException as e:
     print(f"Error: Could not open port {args.port}: {e}")
     sys.exit(1)

# 建议 2: 增加数据验证
try:
    br = float(m.group(1))
    if not (0 <= br <= 60):  # 合理的呼吸频率范围
        continue
except ValueError:
    continue

# 建议 3: 增加最大呼吸暂停时长限制
MAX_APNEA_DURATION = 120  # 2分钟
if in_apnea and time.time() - apnea_start > MAX_APNEA_DURATION:
    # 强制结束事件，可能是传感器故障
    in_apnea = False
    apnea_events.append(MAX_APNEA_DURATION)
```

#### 6.3.3 架构改进

| 建议 | 说明 |
|------|------|
| 类封装 | 将检测逻辑封装为 `ApneaScreener` 类，便于测试和复用 |
| 配置外部化 | 将阈值参数移至配置文件或命令行参数 |
| 日志记录 | 使用 `logging` 模块替代 `print`，支持分级日志 |
| 单元测试 | 添加针对检测逻辑的单元测试（参考 `med_sleep_apnea.rs` 的测试） |

### 6.4 与项目架构的关联

该脚本属于 RuView 平台的 **示例应用层**，位于整体架构的顶端:

```
┌─────────────────────────────────────────────────────────┐
│  应用层 (Examples)                                       │
│  ├── apnea_screener.py  ← 本文件                        │
│  ├── vitals_suite.py                                    │
│  └── ruview_live.py                                     │
├─────────────────────────────────────────────────────────┤
│  脚本层 (Scripts)                                        │
│  ├── apnea-detector.js                                  │
│  └── sleep-monitor.js                                   │
├─────────────────────────────────────────────────────────┤
│  边缘计算层 (WASM/ESP32)                                  │
│  └── med_sleep_apnea.rs  ← Rust 实现                    │
├─────────────────────────────────────────────────────────┤
│  固件层 (Firmware)                                       │
│  └── mmwave_sensor.c/h  ← 底层驱动                      │
└─────────────────────────────────────────────────────────┘
```

该脚本展示了如何将底层传感器数据转化为用户可理解的医学筛查结果，是 RuView 平台"从信号到洞察"理念的典型示例。

---

## 附录: 快速参考

### 命令行用法

```bash
# 基本用法（默认2分钟）
python examples/sleep/apnea_screener.py --port COM4

# 整夜监测（8小时）
python examples/sleep/apnea_screener.py --port COM4 --duration 28800

# 自定义波特率
python examples/sleep/apnea_screener.py --port /dev/ttyUSB0 --baud 115200
```

### 输出示例

```
============================================================
  Sleep Apnea Screener (60 GHz mmWave)
  Lie still within 1m of sensor. Monitoring breathing.
============================================================

    10s | BR   16/min | HR   72 | Apneas: 0 | Hypopneas: 0 | OK
    20s | BR   15/min | HR   70 | Apneas: 0 | Hypopneas: 0 | OK
  ** APNEA DETECTED at 35s (no breath for 10s) **
  ** APNEA EVENT ENDED: 12.5s **

============================================================
  APNEA SCREENING RESULTS
============================================================
  Duration:      120s (2.0 min)
  Apnea events:  1 (breathing absent > 10s)
  Hypopneas:     0 (BR < 6.0/min)
  AHI estimate:  30.0 events/hour

  Classification: Severe OSA (AHI >= 30)

  NOT A MEDICAL DEVICE. Consult a sleep specialist for diagnosis.
```

---

*文档结束*
