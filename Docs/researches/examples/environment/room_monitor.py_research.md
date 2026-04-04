# Room Monitor 深度研究文档

> **目标文件**: `examples/environment/room_monitor.py`  
> **研究范围**: 代码实现、依赖关系、技术架构、外部交互  
> **执行器**: kimi (k2p5)  
> **时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 核心定位

`room_monitor.py` 是 RuView 项目中的**多传感器环境监控示例程序**，用于构建实时的房间感知（Room Awareness）系统。它通过融合三种不同类型的传感器数据，实现对室内环境状态的全面监测。

### 1.2 监控目标

| 监控维度 | 传感器 | 数据类型 | 业务意义 |
|---------|--------|---------|---------|
| **人员存在与活动** | mmWave (MR60BHA2) | 心率/呼吸/距离/存在状态 |  occupancy detection, vital signs |
| **RF 环境指纹** | WiFi CSI (ESP32-S3) | RSSI/CSI 帧计数 | 房间电磁环境变化检测 |
| **光照环境** | BH1750 (集成于 MR60BHA2) | 勒克斯 (lux) | 照明异常、昼夜节律 |

### 1.3 典型应用场景

- **智能家居**: 自动照明控制、节能管理
- **健康监护**: 独居老人活动监测、睡眠环境评估
- **安防监控**: 入侵检测、房间占用状态
- **环境研究**: 长期 RF 指纹漂移分析（门窗状态变化检测）

---

## 2. 功能点目的

### 2.1 功能模块分解

```
┌─────────────────────────────────────────────────────────────────┐
│                     Room Monitor 功能架构                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  mmWave 读取  │  │  CSI 读取    │  │    主控循环          │  │
│  │  (Thread-1)  │  │  (Thread-2)  │  │   (Main Thread)      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                     │              │
│         ▼                 ▼                     ▼              │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              共享状态 (thread-safe)                       │  │
│  │   state{} | rssi_history | lux_history | lock | stop    │  │
│  └─────────────────────────────────────────────────────────┘  │
│                              │                                 │
│                              ▼                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                     数据处理与展示                        │  │
│  │  • RSSI 稳定性分析 (标准差计算)                           │  │
│  │  • 光照类别变化检测 (Dark→Dim→Low→Normal→Bright)          │  │
│  │  • 人员进出事件检测                                       │  │
│  │  • 周期性状态报告输出                                     │  │
│  └─────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点详细说明

#### 2.2.1 mmWave 数据解析 (read_mmwave)

**目的**: 从 Seeed MR60BHA2 60GHz 毫米波雷达传感器读取人体生命体征数据

**解析的数据字段**:
- `Real-time heart rate`: 实时心率 (bpm)
- `Real-time respiratory rate`: 实时呼吸率 (次/分钟)
- `Person Information state`: 人员存在状态 (ON/OFF)
- `Distance to detection object`: 检测目标距离 (cm)
- `Seeed MR60BHA2 Illuminance`: 环境光照度 (lux)
- `Target Number`: 检测到的目标数量

**事件触发**:
- 人员进入/离开事件（presence 状态变化）
- 光照类别变化事件（lux 值跨越阈值）

#### 2.2.2 CSI 数据解析 (read_csi)

**目的**: 从 ESP32-S3 WiFi CSI 节点读取信道状态信息

**解析的数据字段**:
- `CSI cb #N`: CSI 回调帧序号
- `len=M`: CSI 数据长度
- `rssi=X`: 接收信号强度指示 (dBm)

**技术意义**:
- CSI 帧计数反映数据采集活跃度
- RSSI 历史用于计算 RF 环境稳定性（标准差）

#### 2.2.3 RSSI 稳定性分析

**算法**: 滑动窗口标准差计算

```python
if len(rssi_history) >= 5:
    vals = list(rssi_history)
    mean = sum(vals) / len(vals)
    rssi_std = math.sqrt(sum((x - mean)**2 for x in vals) / len(vals))
```

**状态分类**:
| 标准差范围 | 状态标签 | 含义 |
|-----------|---------|------|
| < 3 | Stable | RF 环境稳定 |
| 3-6 | Shifting | RF 环境变化中 |
| > 6 | Volatile | RF 环境剧烈波动 |

**应用场景**: 检测门窗开关、大型物体移动、电磁干扰

#### 2.2.4 光照类别检测

**分类函数** (`light_category`):

```python
def light_category(lux):
    if lux < 1: return "Dark"       # 黑暗
    if lux < 10: return "Dim"       # 昏暗
    if lux < 50: return "Low"       # 低照度
    if lux < 200: return "Normal"   # 正常
    if lux < 500: return "Bright"   # 明亮
    return "Very Bright"            # 非常明亮
```

**事件触发**: 当光照值跨越类别边界时记录事件

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 程序启动流程

```
main()
  ├── 参数解析 (argparse)
  │     ├── --csi-port (default: COM7)
  │     ├── --mmwave-port (default: COM4)
  │     └── --duration (default: 120s)
  ├── 初始化共享状态
  │     ├── state{} 字典
  │     ├── rssi_history (deque, maxlen=60)
  │     ├── lux_history (deque, maxlen=60)
  │     ├── threading.Lock()
  │     └── threading.Event()
  ├── 启动读取线程
  │     ├── Thread-1: read_mmwave() [daemon]
  │     └── Thread-2: read_csi() [daemon]
  ├── 主监控循环
  │     └── 每 5 秒输出状态报告
  └── 清理与总结输出
        ├── stop.set() 通知线程退出
        └── 打印 ROOM SUMMARY
```

#### 3.1.2 数据流时序

```
时间轴 ──────────────────────────────────────────────────────►

mmWave 传感器 ──┬──[HR/BR数据]──┬──[HR/BR数据]──┬── ... ──┐
                │               │               │         │
CSI 传感器  ────┼──[RSSI数据]───┼──[RSSI数据]───┼── ... ──┤
                │               │               │         │
                ▼               ▼               ▼         ▼
              ┌─────────────────────────────────────────────────┐
              │              共享状态 (锁保护)                    │
              └─────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
           [t=5s]         [t=10s]        [t=15s] ...
          状态报告        状态报告       状态报告
```

### 3.2 数据结构

#### 3.2.1 共享状态字典

```python
state = {
    "hr": 0.0,           # 心率 (bpm)
    "br": 0.0,           # 呼吸率 (次/分钟)
    "presence_mw": False, # mmWave 检测到的存在状态
    "distance": 0.0,     # 距离 (cm)
    "lux": 0.0,          # 光照度 (lux)
    "targets": 0,        # 目标数量
    "rssi": 0,           # RSSI (dBm)
    "csi_frames": 0,     # CSI 帧计数
    "mw_frames": 0,      # mmWave 数据帧计数
    "events": [],        # 事件列表 [(timestamp, event_msg), ...]
}
```

#### 3.2.2 历史数据缓冲区

```python
# RSSI 历史 (用于稳定性分析)
rssi_history = collections.deque(maxlen=60)
# 存储最近 60 个 RSSI 样本，约 1 分钟的历史（假设 1Hz 采样）

# 光照历史 (用于范围统计)
lux_history = collections.deque(maxlen=60)
# 存储最近 60 个光照值
```

### 3.3 协议与通信

#### 3.3.1 串口通信协议

**物理层**: USB-Serial 转换器 (CP2102/CH340 等)

**通信参数**:
- 波特率: 115200 bps
- 数据位: 8
- 停止位: 1
- 校验: None
- 超时: 1 秒

**数据格式**: 文本行（以 `\n` 结尾）

#### 3.3.2 mmWave 数据协议 (ESPHome 日志格式)

MR60BHA2 通过 ESP32-C6 运行 ESPHome 固件，输出格式为带 ANSI 颜色的日志文本。

**典型日志行示例**:
```
[12:34:56][D][sensor:094]: 'Real-time heart rate': Sending state 72.00000 bpm
[12:34:56][D][sensor:094]: 'Real-time respiratory rate': Sending state 16.00000 
[12:34:56][D][binary_sensor:036]: 'Person Information': Sending state ON
[12:34:56][D][sensor:094]: 'Distance to detection object': Sending state 85.00000 cm
[12:34:56][D][sensor:094]: 'Seeed MR60BHA2 Illuminance': Sending state 45.00000 lx
[12:34:56][D][sensor:094]: 'Target Number': Sending state 1.00000 
```

**正则表达式匹配模式**:
```python
RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.IGNORECASE)
RE_BR = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.IGNORECASE)
RE_PRES = re.compile(r"'Person Information'.*?state\s+(ON|OFF)", re.IGNORECASE)
RE_DIST = re.compile(r"'Distance to detection object'.*?(\d+\.?\d*)\s*cm", re.IGNORECASE)
RE_LUX = re.compile(r"'Seeed MR60BHA2 Illuminance'.*?(\d+\.?\d*)\s*lx", re.IGNORECASE)
RE_TARGETS = re.compile(r"'Target Number'.*?(\d+\.?\d*)", re.IGNORECASE)
```

#### 3.3.3 CSI 数据协议

ESP32-S3 CSI 节点输出的 CSI 回调信息格式：

**典型日志行示例**:
```
CSI cb #1234 len=384 rssi=-45
```

**正则表达式匹配模式**:
```python
RE_CSI_CB = re.compile(r"CSI cb #(\d+).*?len=(\d+).*?rssi=(-?\d+)")
```

### 3.4 线程安全机制

#### 3.4.1 同步原语使用

```python
# 互斥锁 - 保护共享状态
lock = threading.Lock()

# 事件标志 - 线程间停止信号
stop = threading.Event()
```

#### 3.4.2 临界区保护

**mmWave 读取线程**:
```python
with lock:
    m = RE_HR.search(clean)
    if m: state["hr"] = float(m.group(1)); state["mw_frames"] += 1
    # ... 其他字段更新
```

**CSI 读取线程**:
```python
with lock:
    state["csi_frames"] = int(m.group(1))
    state["rssi"] = int(m.group(3))
    rssi_history.append(int(m.group(3)))
```

**主线程读取**:
```python
with lock:
    s = dict(state)  # 复制快照，减少锁持有时间
    events = list(state["events"][-3:])
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心代码路径

```
examples/environment/room_monitor.py
├── 第 17-24 行: 标准库导入
├── 第 26-33 行: 正则表达式模式定义
├── 第 36-42 行: light_category() 辅助函数
├── 第 45-186 行: main() 主函数
│   ├── 第 46-50 行: 参数解析
│   ├── 第 52-61 行: 共享状态初始化
│   ├── 第 63-96 行: read_mmwave() 嵌套函数
│   ├── 第 98-111 行: read_csi() 嵌套函数
│   ├── 第 113-116 行: 线程启动
│   ├── 第 127-161 行: 主监控循环
│   └── 第 168-186 行: 总结报告输出
└── 第 189-190 行: 入口点
```

### 4.2 项目内依赖关系

```
room_monitor.py
    ├── 依赖库: serial (pyserial)
    │       └── pyproject.toml: "pyserial>=3.5"
    ├── 依赖库: threading, collections, math, re, time, argparse, sys
    │       └── Python 标准库
    ├── 硬件依赖: ESP32-S3 (WiFi CSI) @ COM7
    │       └── firmware/esp32-csi-node/
    └── 硬件依赖: ESP32-C6 + MR60BHA2 @ COM4
            └── 通过 ESPHome 固件驱动
```

### 4.3 相关文件引用

| 文件路径 | 关系类型 | 说明 |
|---------|---------|------|
| `examples/ruview_live.py` | 功能扩展 | 更完整的多传感器融合实现，包含 HRV 分析、异常检测、Seed 桥接 |
| `examples/medical/vitals_suite.py` | 功能子集 | 专注于医疗生命体征的 10 能力监测套件 |
| `examples/sleep/apnea_screener.py` | 功能子集 | 睡眠呼吸暂停筛查专用工具 |
| `examples/stress/hrv_stress_monitor.py` | 功能子集 | 基于 HRV 的压力监测工具 |
| `scripts/mmwave_fusion_bridge.py` | 功能扩展 | ADR-063 传感器融合桥接，Kalman 风格加权融合 |
| `pyproject.toml` | 配置依赖 | 项目依赖定义，包含 pyserial>=3.5 |
| `firmware/esp32-csi-node/` | 硬件固件 | ESP32-S3 CSI 采集固件源码 |

### 4.4 代码复用模式

`room_monitor.py` 与其他示例共享以下代码模式：

**共享正则模式** (所有 mmWave 示例通用):
```python
RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.IGNORECASE)
RE_BR = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.IGNORECASE)
RE_PRES = re.compile(r"'Person Information'.*?state\s+(ON|OFF)", re.IGNORECASE)
RE_ANSI = re.compile(r"\x1b\[[0-9;]*m")
```

**共享串口初始化模式**:
```python
ser = serial.Serial(port, 115200, timeout=1)
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

#### 5.1.1 第三方库

| 库名 | 版本要求 | 用途 |
|-----|---------|------|
| pyserial | >=3.5 | 串口通信 |

#### 5.1.2 标准库模块

| 模块 | 用途 |
|-----|------|
| argparse | 命令行参数解析 |
| collections.deque | 滑动窗口历史数据存储 |
| math | RSSI 标准差计算 (sqrt) |
| re | 日志文本正则解析 |
| threading | 多线程并发读取 |
| time | 时间戳、睡眠、超时控制 |
| sys | 标准输出、退出 |

### 5.2 硬件依赖

#### 5.2.1 mmWave 传感器节点

**硬件组成**:
- 主控: ESP32-C6 (RISC-V, WiFi 6)
- 传感器: Seeed MR60BHA2 (60GHz FMCW 雷达)
- 光照传感器: BH1750 (集成于 MR60BHA2 模块)

**连接方式**: USB 转串口 (默认 COM4)

**固件**: ESPHome 配置，输出日志格式数据

#### 5.2.2 CSI 传感器节点

**硬件组成**:
- 主控: ESP32-S3 (Xtensa LX7, WiFi 4)
- 功能: WiFi 信道状态信息采集与边缘处理

**连接方式**: USB 转串口 (默认 COM7)

**固件**: `firmware/esp32-csi-node/` 自定义固件

### 5.3 外部系统交互

**无网络交互**: `room_monitor.py` 是纯本地程序，不涉及网络通信。

**数据输出**: 仅通过标准输出 (stdout) 打印监控报告。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 线程安全风险

**风险描述**: 虽然使用了 `threading.Lock`，但 `state["events"]` 列表的追加操作在锁外进行可能导致竞态条件。

**代码位置** (第 81-82 行):
```python
# 当前实现 - 存在风险
event = f"Person {'arrived' if new_pres else 'left'} (mmWave)"
state["events"].append((time.time(), event))  # 在 with lock 块内，安全
```

实际代码中事件追加在 `with lock:` 块内，是安全的。但 `events` 列表无长度限制，长时间运行可能导致内存增长。

**缓解措施**: 
- 当前已实现为 `state["events"]` 是普通列表，应改为 `collections.deque(maxlen=N)` 限制长度

#### 6.1.2 串口连接异常处理不足

**风险描述**: 串口打开失败时仅静默返回，无重试机制。

**代码位置** (第 65-67 行):
```python
try:
    ser = serial.Serial(args.mmwave_port, 115200, timeout=1)
except Exception:
    return  # 静默失败
```

**影响**: 用户无法区分"无数据"和"连接失败"

#### 6.1.3 数据解析失败无告警

**风险描述**: 正则匹配失败时无日志记录，无法诊断传感器输出格式变化。

#### 6.1.4 时间戳精度问题

**风险描述**: 使用 `time.time()` 作为事件时间戳，在系统时间调整时可能产生异常。

### 6.2 边界条件

#### 6.2.1 已处理的边界

| 边界条件 | 处理方式 |
|---------|---------|
| 串口打开失败 | try-except 捕获，静默返回 |
| 解码错误 | `errors="replace"` 替换非法字符 |
| 除零风险 | RSSI 标准差计算时检查 `len(vals)` |
| 线程退出 | `stop.is_set()` 轮询检查 |
| 键盘中断 | `try/except KeyboardInterrupt` 捕获 |

#### 6.2.2 未处理的边界

| 边界条件 | 潜在问题 |
|---------|---------|
| 串口热插拔 | 拔插后无法自动恢复 |
| 数据风暴 | 传感器高速输出时可能导致缓冲区溢出 |
| 系统时间回拨 | 时间戳计算可能出现负值 |
| 长时间运行 | `state["events"]` 列表无限增长 |

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **事件列表长度限制**
   ```python
   # 建议修改
   from collections import deque
   state = {
       # ...
       "events": deque(maxlen=1000),  # 限制事件历史
   }
   ```

2. **串口连接状态反馈**
   ```python
   # 建议修改
   except Exception as e:
       print(f"[ERROR] Failed to open {args.mmwave_port}: {e}", file=sys.stderr)
       return
   ```

3. **添加日志记录**
   ```python
   import logging
   logging.basicConfig(level=logging.INFO)
   logger = logging.getLogger(__name__)
   ```

#### 6.3.2 中优先级改进

4. **配置持久化**
   - 支持从配置文件读取串口参数
   - 支持环境变量覆盖

5. **数据导出**
   - 添加 CSV/JSON 数据导出选项
   - 支持时间戳标记的数据文件

6. **Web 界面**
   - 参考 `ruview_live.py` 添加 HTTP 接口
   - 实时数据 WebSocket 推送

#### 6.3.3 低优先级改进

7. **传感器自动发现**
   - 扫描可用串口并尝试识别传感器类型
   - 自动匹配波特率和协议

8. **数据校准**
   - 添加 lux 传感器校准参数
   - 支持 RSSI 基准值设定

### 6.4 性能优化建议

| 优化点 | 当前实现 | 建议方案 | 预期收益 |
|-------|---------|---------|---------|
| 锁粒度 | 整个状态更新 | 细粒度锁或原子操作 | 减少线程竞争 |
| 数据复制 | 每次循环复制 state | 使用不可变数据结构 | 减少内存分配 |
| 正则编译 | 模块级预编译 | 保持现状 | 已优化 |
| 输出刷新 | 每 5 秒打印 | 添加实时模式选项 | 降低延迟感知 |

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|-----|------|
| CSI | Channel State Information，信道状态信息 |
| mmWave | Millimeter Wave，毫米波（此处指 60GHz 雷达） |
| RSSI | Received Signal Strength Indicator，接收信号强度指示 |
| HRV | Heart Rate Variability，心率变异性 |
| ESPHome | 开源 ESP8266/ESP32 固件框架 |
| MR60BHA2 | Seeed 60GHz 毫米波雷达模块 |
| BH1750 | 数字光照传感器 |
| FMCW | Frequency Modulated Continuous Wave，调频连续波 |

### 7.2 参考文档

- [MR60BHA2 数据手册](https://wiki.seeedstudio.com/mmWave_radar_sensor/)
- [ESPHome 传感器组件](https://esphome.io/components/sensor/index.html)
- [pyserial 文档](https://pyserial.readthedocs.io/)
- [RuView 项目 README](../../README.md)

---

*文档生成时间: 2026-04-05*  
*研究执行器: kimi (k2p5)*
