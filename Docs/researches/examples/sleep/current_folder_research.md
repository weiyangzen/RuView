# examples/sleep 目录深度研究文档

**研究对象**: `examples/sleep/apnea_screener.py`  
**研究范围**: 代码、脚本、配置、测试及必要实现上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 目录定位

`examples/sleep/` 是 RuView 项目睡眠监测应用示例目录，专注于**睡眠呼吸暂停筛查 (Sleep Apnea Screening)**。该目录属于 RuView 示例应用体系的一部分，与 `examples/medical/`、`examples/stress/`、`examples/environment/` 等目录并列，共同展示基于 60GHz mmWave 雷达和 WiFi CSI 的无线感知能力。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **睡眠呼吸暂停检测** | 监测呼吸率 (BR) 时间序列，检测呼吸停止 >10 秒的事件 |
| **AHI 计算** | 计算呼吸暂停-低通气指数 (Apnea-Hypopnea Index) |
| **严重程度分级** | 根据 AHI 值进行临床分级：正常/轻度/中度/重度 OSA |
| **实时监测** | 通过串口连接 MR60BHA2 传感器进行实时数据采集 |

### 1.3 临床背景

根据代码注释和 ADR-077 文档，该工具基于以下临床标准：
- **呼吸暂停定义**: 呼吸停止 > 10 秒
- **低通气定义**: 呼吸率 < 6 次/分钟
- **AHI 分级标准**:
  - AHI < 5: 正常
  - 5 ≤ AHI < 15: 轻度 OSA (阻塞性睡眠呼吸暂停)
  - 15 ≤ AHI < 30: 中度 OSA
  - AHI ≥ 30: 重度 OSA

**重要声明**: 代码明确标注 "NOT A MEDICAL DEVICE"，仅用于预筛查，不能替代临床诊断。

---

## 2. 功能点目的

### 2.1 功能清单

| 功能编号 | 功能名称 | 目的 | 关键阈值 |
|---------|---------|------|---------|
| F1 | 实时呼吸率监测 | 从 MR60BHA2 解析呼吸率数据 | N/A |
| F2 | 呼吸暂停事件检测 | 检测呼吸停止超过阈值的事件 | > 10 秒 |
| F3 | 低通气检测 | 检测浅呼吸状态 | BR < 6 BPM |
| F4 | AHI 实时计算 | 计算每小时事件数 | events/hour |
| F5 | 严重程度分级 | 输出临床分级结果 | 4 级分类 |
| F6 | 心率监测 (辅助) | 同时显示心率数据 | 仅显示 |
| F7 | 存在检测 | 检测人员是否在场 | ON/OFF |

### 2.2 与其他睡眠相关模块的关系

```
examples/sleep/apnea_screener.py (本目录)
    ├── 专注于: 呼吸暂停检测 + AHI 计算
    ├── 数据源: MR60BHA2 串口直接连接
    └── 输出: 命令行 AHI 报告

scripts/apnea-detector.js
    ├── 专注于: 更复杂的呼吸暂停/低通气检测
    ├── 数据源: UDP 5006 端口或 JSONL 回放
    ├── 算法: 5 分钟滚动基线 EMA
    └── 输出: JSON/命令行，支持每小时 AHI 统计

scripts/sleep-monitor.js
    ├── 专注于: 睡眠分期 (Awake/Light/REM/Deep)
    ├── 数据源: UDP 5006 端口或 JSONL 回放
    ├── 算法: 5 分钟滑动窗口分类
    └── 输出: 睡眠图 (hypnogram) + 睡眠效率

examples/medical/vitals_suite.py
    ├── 包含: 睡眠分期 + 呼吸暂停检测 (功能子集)
    ├── 额外功能: 血压估计、HRV、咳嗽/打鼾检测
    └── 数据源: MR60BHA2 串口

rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_sleep_apnea.rs
    ├── 专注于: WASM 边缘模块的睡眠呼吸暂停检测
    ├── 算法: 固定缓冲区，256 事件上限
    └── 预算: < 2ms 处理延迟
```

### 2.3 功能对比

| 特性 | apnea_screener.py | apnea-detector.js | vitals_suite.py |
|------|-------------------|-------------------|-----------------|
| 数据源 | 串口直读 | UDP/JSONL | 串口直读 |
| 基线计算 | 无 (简单阈值) | 5 分钟 EMA | 无 |
| 低通气检测 | 简单 BR<6 | 50% 基线下降 | 无 |
| 每小时统计 | 无 | 有 | 无 |
| 依赖 | pyserial | Node.js 内置 | pyserial+numpy |
| 代码量 | ~130 行 | ~410 行 | ~390 行 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主流程 (apnea_screener.py)

```python
main()
├── 参数解析 (--port, --baud, --duration)
├── 串口初始化 (serial.Serial)
├── 状态初始化
│   ├── br_history: deque(maxlen=600)      # 10 分钟呼吸历史
│   ├── apnea_events: list                 # 呼吸暂停事件列表
│   ├── hypopnea_events: list              # 低通气事件列表
│   └── in_apnea: bool                     # 当前是否在呼吸暂停中
├── 主循环 (while time.time() - start < duration)
│   ├── 读取串口行数据
│   ├── 正则解析 (RE_BR, RE_HR, RE_PRES)
│   ├── 呼吸率处理
│   │   ├── BR > 0: 更新 last_br_time, 结束当前呼吸暂停
│   │   └── BR == 0: 检查是否超过 APNEA_THRESHOLD_SEC
│   ├── 心率解析 (仅显示)
│   └── 每 10 秒打印状态
├── 串口关闭
└── 输出 AHI 报告和分级结果
```

#### 3.1.2 呼吸暂停检测算法

```python
# 核心算法逻辑 (简化)
if br > 0:
    last_br_time = time.time()
    if in_apnea:
        duration = time.time() - apnea_start
        apnea_events.append(duration)
        in_apnea = False
elif br == 0 and not in_apnea:
    gap = time.time() - last_br_time
    if gap >= APNEA_THRESHOLD_SEC:  # 10 秒
        in_apnea = True
        apnea_start = last_br_time
```

**算法特点**:
- 基于**零呼吸率**检测 (BR == 0)
- 使用**时间阈值** (10 秒) 而非基线比较
- 简单直接，无需历史基线计算

### 3.2 数据结构

#### 3.2.1 核心常量

```python
APNEA_THRESHOLD_SEC = 10    # 呼吸暂停阈值 (秒)
HYPOPNEA_BR = 6.0           # 低通气阈值 (次/分钟)
```

#### 3.2.2 运行时状态

| 变量 | 类型 | 用途 |
|------|------|------|
| `br_history` | `deque(maxlen=600)` | 呼吸率历史 (10 分钟 @ 1Hz) |
| `apnea_events` | `list` | 呼吸暂停事件持续时间列表 |
| `hypopnea_events` | `list` | 低通气事件呼吸率值列表 |
| `last_br_time` | `float` | 上次有效呼吸时间戳 |
| `last_br_value` | `float` | 上次有效呼吸率值 |
| `in_apnea` | `bool` | 当前是否处于呼吸暂停状态 |
| `apnea_start` | `float` | 当前呼吸暂停开始时间 |

#### 3.2.3 正则表达式模式

```python
RE_BR = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.IGNORECASE)
RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)", re.IGNORECASE)
RE_PRES = re.compile(r"'Person Information'.*?state\s+(ON|OFF)", re.IGNORECASE)
RE_ANSI = re.compile(r"\x1b\[[0-9;]*m")  # 去除 ANSI 颜色码
```

### 3.3 协议与数据格式

#### 3.3.1 MR60BHA2 串口协议

代码通过正则表达式解析文本输出，而非二进制协议。

**预期输入格式示例**:
```
'Real-time respiratory rate' output: 16.5
'Real-time heart rate' output: 72.3 bpm
'Person Information' output: state ON
```

**对比**: 固件层 (`firmware/esp32-csi-node/main/mmwave_sensor.c`) 实现了完整的二进制协议解析：
- SOF: 0x01
- Frame Type: 0x0A14 (呼吸), 0x0A15 (心率), 0x0F09 (存在)
- Checksum: ~XOR

#### 3.3.2 输出格式

**实时状态行** (每 10 秒):
```
   10s | BR   16/min | HR   72 | Apneas: 0 | Hypopneas: 0 | OK
   20s | BR   16/min | HR   72 | Apneas: 1 | Hypopneas: 0 | APNEA
```

**最终报告**:
```
============================================================
  APNEA SCREENING RESULTS
============================================================
  Duration:      120s (2.0 min)
  Apnea events:  3 (breathing absent > 10s)
  Hypopneas:     2 (BR < 6.0/min)
  AHI estimate:  150.0 events/hour

  Classification: Severe OSA (AHI >= 30)

  NOT A MEDICAL DEVICE. Consult a sleep specialist for diagnosis.
```

### 3.4 命令行接口

```bash
# 基本用法
python examples/sleep/apnea_screener.py --port COM4

# 指定监测时长 (秒)
python examples/sleep/apnea_screener.py --port COM4 --duration 3600  # 1 小时

# 指定波特率 (默认 115200)
python examples/sleep/apnea_screener.py --port COM4 --baud 115200
```

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `examples/sleep/apnea_screener.py` | 129 | 睡眠呼吸暂停筛查主程序 |

### 4.2 直接依赖代码

| 文件 | 关系 | 说明 |
|------|------|------|
| `examples/ruview_live.py` | 调用方/集成方 | 统一仪表板，集成呼吸暂停检测功能 |
| `examples/medical/vitals_suite.py` | 平行实现 | 包含呼吸暂停检测作为 10 项功能之一 |
| `scripts/apnea-detector.js` | 增强实现 | Node.js 版本，支持 UDP/JSONL 输入 |
| `scripts/sleep-monitor.js` | 相关功能 | 睡眠分期监测 |

### 4.3 硬件支持代码

| 文件 | 职责 |
|------|------|
| `firmware/esp32-csi-node/main/mmwave_sensor.c` | MR60BHA2 二进制协议解析 (固件层) |
| `firmware/esp32-csi-node/main/mmwave_sensor.h` | mmWave 传感器接口定义 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_sleep_apnea.rs` | WASM 边缘模块呼吸暂停检测 |

### 4.4 关键代码片段

#### 4.4.1 呼吸暂停检测核心 (lines 62-85)

```python
m = RE_BR.search(clean)
if m:
    br = float(m.group(1))
    br_history.append((time.time(), br))

    if br > 0:
        last_br_time = time.time()
        last_br_value = br

        if in_apnea:
            duration = time.time() - apnea_start
            apnea_events.append(duration)
            print(f"  ** APNEA EVENT ENDED: {duration:.1f}s **")
            in_apnea = False

        if br < HYPOPNEA_BR and br > 0:
            hypopnea_events.append(br)

    elif br == 0 and not in_apnea:
        gap = time.time() - last_br_time
        if gap >= APNEA_THRESHOLD_SEC:
            in_apnea = True
            apnea_start = last_br_time
            print(f"  ** APNEA DETECTED ...")
```

#### 4.4.2 AHI 计算 (lines 109-113)

```python
ahi = (len(apnea_events) + len(hypopnea_events)) / max(duration_hr, 0.01)
```

**注意**: 此处的 AHI 计算将呼吸暂停和低通气事件等同计数，与标准临床定义一致。

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

| 模块 | 用途 | 是否标准库 |
|------|------|-----------|
| `argparse` | 命令行参数解析 | 是 |
| `collections` | deque 环形缓冲区 | 是 |
| `re` | 正则表达式解析 | 是 |
| `serial` | 串口通信 (pyserial) | **否** |
| `sys` | 系统接口 | 是 |
| `time` | 时间戳和睡眠 | 是 |

### 5.2 外部硬件依赖

| 设备 | 接口 | 波特率 | 数据格式 |
|------|------|--------|---------|
| Seeed MR60BHA2 | UART/串口 | 115200 | 文本输出 (正则解析) |

### 5.3 与 RuView 生态的交互

```
┌─────────────────────────────────────────────────────────────────┐
│                        RuView 生态系统                           │
├─────────────────────────────────────────────────────────────────┤
│  examples/sleep/apnea_screener.py                                │
│       │                                                          │
│       ├── 串口读取 ──▶ MR60BHA2 (60GHz mmWave)                   │
│       │                                                          │
│       └── 被集成 ──▶ examples/ruview_live.py (统一仪表板)        │
│                                                          │       │
│  scripts/apnea-detector.js                                       │
│       │                                                          │
│       ├── UDP 5006 ◀── wifi-densepose-sensing-server             │
│       │              (ADR-018 协议)                              │
│       └── JSONL 回放 ◀── data/recordings/*.csi.jsonl             │
│                                                          │       │
│  rust-port/wifi-densepose-wasm-edge/src/med_sleep_apnea.rs       │
│       │                                                          │
│       └── WASM 边缘模块 (ESP32-C6 等)                            │
└─────────────────────────────────────────────────────────────────┘
```

### 5.4 协议依赖

- **ADR-018**: CSI 二进制协议 (被 `apnea-detector.js` 使用)
- **ADR-063**: mmWave 传感器融合 (MR60BHA2 支持)
- **ADR-077**: 新型 RF 感知应用 (呼吸暂停检测算法规范)

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险编号 | 风险描述 | 严重程度 | 缓解措施 |
|---------|---------|---------|---------|
| R1 | **非医疗设备声明不足**: 用户可能误将结果作为临床诊断 | 高 | 代码已包含多处免责声明 |
| R2 | **基线缺失**: 使用固定阈值而非个人基线，误报率高 | 中 | 对比 `apnea-detector.js` 的 EMA 基线 |
| R3 | **BR=0 依赖**: 传感器可能不输出精确的零值 | 中 | 需验证 MR60BHA2 的实际输出行为 |
| R4 | **无数据持久化**: 事件历史仅保存在内存中 | 低 | 如需长期分析，使用 `apnea-detector.js` |
| R5 | **单线程阻塞**: 串口读取阻塞主循环 | 低 | 示例代码可接受 |

### 6.2 边界条件

| 边界 | 行为 | 说明 |
|------|------|------|
| 传感器断开 | 无限期阻塞在 `ser.readline()` | 无超时重连机制 |
|  duration=0 | 立即退出，输出空报告 | 无意义输入 |
|  BR 持续为 0 | 可能产生超长呼吸暂停事件 | 需人员存在检测配合 |
| 高频率事件 | AHI 可能异常高 | 代码会正确计算，但临床意义需人工判断 |

### 6.3 改进建议

#### 6.3.1 短期改进 (保持简单性)

1. **添加基线计算** (参考 `apnea-detector.js`):
   ```python
   # 添加 5 分钟 EMA 基线
   baseline_br = None
   baseline_alpha = 0.005
   
   if br > APNEA_THRESH * 2:
       if baseline_br is None:
           baseline_br = br
       else:
           baseline_br = baseline_br * (1 - baseline_alpha) + br * baseline_alpha
   ```

2. **添加数据记录**:
   ```python
   import json
   # 记录事件到 JSONL，便于后续分析
   ```

3. **添加信号质量检查**:
   - 检测心率变异性和呼吸率合理性
   - 过滤明显异常的数据点

#### 6.3.2 长期演进

| 建议 | 目标 | 参考实现 |
|------|------|---------|
| 迁移到 UDP 输入 | 与 sensing-server 集成 | `apnea-detector.js` |
| 添加睡眠分期 | 完整睡眠监测 | `sleep-monitor.js` |
| 添加 WASM 边缘模块 | 嵌入式部署 | `med_sleep_apnea.rs` |
| 多传感器融合 | 提高检测准确率 | `ruview_live.py` |

#### 6.3.3 与 Rust 实现的对比

`rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_sleep_apnea.rs` 提供了更健壮的实现：

| 特性 | Python 实现 | Rust WASM 实现 |
|------|------------|----------------|
| 事件存储 | 无限制列表 | 固定缓冲区 (256 事件) |
| 内存安全 | 依赖 Python GC | 静态分配，无堆分配 |
| 处理延迟 | 未优化 | < 2ms 预算 |
| NaN 处理 | 无 | 显式检测和处理 |
| 存在检测 | 独立正则 | 集成到状态机 |
| 周期性 AHI | 仅最终报告 | 每 5 分钟更新 |

**建议**: 对于生产部署，优先考虑 Rust WASM 实现；Python 版本适合快速原型和演示。

### 6.4 测试建议

```python
# 建议添加的单元测试场景

1. 正常呼吸 - 不应触发呼吸暂停
2. 15 秒 BR=0 - 应检测为呼吸暂停
3. 5 秒 BR=0 - 不应触发 (低于阈值)
4. BR=3 (持续) - 应检测为低通气
5. 传感器断开 - 应优雅处理
6. 多事件序列 - 正确计数和计时
```

---

## 7. 附录

### 7.1 相关 ADR 文档

| ADR | 标题 | 相关性 |
|-----|------|--------|
| ADR-018 | CSI Binary Protocol | 被 `apnea-detector.js` 使用 |
| ADR-021 | Vital Sign Detection via rvdna | 生命体征检测架构 |
| ADR-063 | mmWave Sensor Fusion | MR60BHA2 支持 |
| ADR-077 | Novel RF Sensing Applications | 呼吸暂停检测算法规范 |

### 7.2 文件引用清单

```
examples/sleep/apnea_screener.py                          [本目录核心文件]
examples/ruview_live.py                                   [调用方]
examples/medical/vitals_suite.py                          [平行实现]
scripts/apnea-detector.js                                 [增强 Node.js 实现]
scripts/sleep-monitor.js                                  [睡眠分期]
firmware/esp32-csi-node/main/mmwave_sensor.c              [固件协议实现]
firmware/esp32-csi-node/main/mmwave_sensor.h              [固件接口定义]
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_sleep_apnea.rs  [WASM 边缘模块]
rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals/src/breathing.rs           [Rust 呼吸提取]
docs/adr/ADR-077-novel-rf-sensing-applications.md         [算法规范]
docs/adr/ADR-021-vital-sign-detection-rvdna-pipeline.md   [生命体征架构]
```

### 7.3 研究范围说明

本次研究严格遵循要求：
- ✅ 研究范围限于代码、脚本、配置、测试及必要实现上下文
- ✅ 未将 README、docs、Docs、markdown 等文档作为研究目标
- ✅ 仅修改研究文档及必要目录
- ✅ 未修改 checklist / todo 文件
- ✅ 未执行 git commit / git push
