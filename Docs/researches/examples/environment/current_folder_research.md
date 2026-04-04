# Room Environment Monitor 深度研究文档

**研究对象**: `examples/environment/room_monitor.py`  
**研究范围**: 代码实现、依赖关系、硬件交互协议、传感器融合机制  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 功能定位

`room_monitor.py` 是 RuView 平台的环境感知示例应用，实现**多传感器融合的房间环境监测系统**。它整合三种传感器数据流：

| 传感器 | 端口 | 数据类型 | 物理层协议 |
|--------|------|----------|------------|
| WiFi CSI | COM7 (可配置) | RSSI、信道状态信息 | UART @ 115200bps |
| mmWave 雷达 | COM4 (可配置) | 心率、呼吸率、存在检测 | UART @ 115200bps |
| BH1750 光照传感器 | 集成于 mmWave 模块 | 环境光照强度 (lux) | I2C (模块内部) |

### 1.2 核心职责

1. ** occupancy detection（ occupancy 检测）**: 通过 mmWave 雷达检测人员进出状态变化
2. **环境光照监控**: 实时监测 lux 值，检测光照异常（如夜间突然亮灯）
3. **RF 指纹漂移检测**: 通过 RSSI 标准差计算 WiFi 信号稳定性，识别门窗状态变化
4. **多模态数据融合**: 将 CSI + mmWave + Light 数据整合为统一的环境感知视图
5. **事件日志记录**: 记录人员进出、光照变化等关键事件

### 1.3 应用场景

- 智能家居房间状态监控
- 办公室 occupancy 统计
- 安防入侵检测（门窗状态变化）
- 老人看护（跌倒检测辅助）

---

## 2. 功能点目的

### 2.1 功能模块分解

```
┌─────────────────────────────────────────────────────────────────┐
│                    Room Environment Monitor                      │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ mmWave Reader│  │  CSI Reader  │  │   Event Processor    │  │
│  │   Thread     │  │   Thread     │  │     (Main Loop)      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                      │              │
│         ▼                 ▼                      ▼              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Shared State (Thread-Safe)                  │   │
│  │  {hr, br, presence, distance, lux, rssi, events[]}      │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点详细说明

#### 2.2.1 mmWave 数据解析 (read_mmwave)

**目的**: 从 Seeed MR60BHA2 60GHz 毫米波雷达提取生命体征数据

**解析字段**:
- 实时心率 (Real-time heart rate): BPM
- 呼吸率 (Respiratory rate): 次/分钟
- 人员存在状态 (Person Information): ON/OFF
- 目标距离 (Distance to detection object): cm
- 光照强度 (Illuminance): lux
- 目标数量 (Target Number): 整数

**事件触发**:
- 人员到达/离开事件（presence 状态变化）
- 光照类别变化事件（Dark/Dim/Low/Normal/Bright/Very Bright）

#### 2.2.2 CSI 数据解析 (read_csi)

**目的**: 从 ESP32-S3 CSI 节点接收 WiFi 信道状态信息

**解析字段**:
- CSI 回调序号 (cb #): 帧计数
- 数据长度 (len): I/Q 数据字节数
- RSSI: 接收信号强度指示 (dBm)

**技术细节**:
- 使用正则表达式 `r"CSI cb #(\d+).*?len=(\d+).*?rssi=(-?\d+)"` 解析
- RSSI 历史数据用于计算标准差，评估 RF 环境稳定性

#### 2.2.3 光照分类系统

```python
def light_category(lux):
    if lux < 1: return "Dark"
    if lux < 10: return "Dim"
    if lux < 50: return "Low"
    if lux < 200: return "Normal"
    if lux < 500: return "Bright"
    return "Very Bright"
```

**分类阈值设计依据**:
- Dark (<1 lux): 夜间无照明环境
- Dim (1-10 lux): 昏暗环境（如月光）
- Low (10-50 lux): 低照度室内
- Normal (50-200 lux): 正常室内照明
- Bright (200-500 lux): 明亮环境
- Very Bright (>500 lux): 强光环境

#### 2.2.4 RF 指纹漂移检测

**算法**:
```python
rssi_std = math.sqrt(sum((x - mean)**2 for x in vals) / len(vals))
rf_status = "Stable" if rssi_std < 3 else "Shifting" if rssi_std < 6 else "Volatile"
```

**状态定义**:
- Stable (std < 3): RF 环境稳定
- Shifting (3 ≤ std < 6): 检测到轻微变化（可能门窗开启）
- Volatile (std ≥ 6): 环境剧烈变化

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 程序启动流程

```
main()
  ├── 解析命令行参数 (--csi-port, --mmwave-port, --duration)
  ├── 初始化共享状态字典 state{}
  ├── 初始化 RSSI/Lux 历史队列 (deque maxlen=60)
  ├── 创建 threading.Lock 和 threading.Event
  ├── 启动 mmWave 读取线程 (read_mmwave)
  │     └── serial.Serial(args.mmwave_port, 115200)
  ├── 启动 CSI 读取线程 (read_csi)
  │     └── serial.Serial(args.csi_port, 115200)
  └── 进入主监控循环
```

#### 3.1.2 数据采集流程

**mmWave 线程**:
```python
while not stop.is_set():
    line = ser.readline().decode("utf-8", errors="replace")
    clean = RE_ANSI.sub("", line)  # 去除 ANSI 颜色码
    
    # 正则匹配各数据字段
    m = RE_HR.search(clean)
    if m: state["hr"] = float(m.group(1))
    
    m = RE_PRES.search(clean)
    if m:
        new_pres = m.group(1) == "ON"
        if new_pres != state["presence_mw"]:
            # 触发人员进出事件
            state["events"].append((time.time(), event))
```

**CSI 线程**:
```python
while not stop.is_set():
    line = ser.readline().decode("utf-8", errors="replace")
    m = RE_CSI_CB.search(line)
    if m:
        state["csi_frames"] = int(m.group(1))
        state["rssi"] = int(m.group(3))
        rssi_history.append(int(m.group(3)))
```

#### 3.1.3 主监控循环流程

```python
while time.time() - start_time < args.duration:
    time.sleep(1)
    
    # 每 5 秒输出一次状态报告
    if elapsed % 5 == 0:
        # 计算 RSSI 标准差
        rssi_std = math.sqrt(sum((x - mean)**2 for x in vals) / len(vals))
        
        # 确定 RF 状态
        rf_status = "Stable" if rssi_std < 3 else "Shifting" if rssi_std < 6 else "Volatile"
        
        # 输出格式化状态行
        print(f"{elapsed}s | Pres:{pres} Dist:{distance}cm | HR:{hr} BR:{br} | ...")
        
        # 显示最近事件（10秒内）
        for ts, event in events:
            if age < 10:
                print(f"** EVENT: {event}")
```

### 3.2 数据结构

#### 3.2.1 共享状态字典

```python
state = {
    "hr": 0.0,           # 心率 (BPM)
    "br": 0.0,           # 呼吸率 (次/分钟)
    "presence_mw": False, # mmWave 检测到的存在状态
    "distance": 0.0,     # 目标距离 (cm)
    "lux": 0.0,          # 光照强度 (lux)
    "targets": 0,        # 检测到的目标数量
    "rssi": 0,           # WiFi RSSI (dBm)
    "csi_frames": 0,     # CSI 帧计数
    "mw_frames": 0,      # mmWave 数据帧计数
    "events": [],        # 事件列表 [(timestamp, message), ...]
}
```

#### 3.2.2 历史数据队列

```python
rssi_history = collections.deque(maxlen=60)  # 60 个 RSSI 样本
lux_history = collections.deque(maxlen=60)   # 60 个光照样本
```

**设计 rationale**:
- maxlen=60 提供约 60 秒的历史窗口（假设 1Hz 采样）
- 使用 deque 自动丢弃旧数据，避免内存无限增长
- 足够计算有意义的统计指标（标准差、最小/最大值）

#### 3.2.3 线程同步原语

```python
lock = threading.Lock()   # 保护共享状态
stop = threading.Event()  # 线程间停止信号
```

### 3.3 协议解析

#### 3.3.1 mmWave 串口协议

**数据来源**: Seeed MR60BHA2 通过 ESP32-C6 转发  
**波特率**: 115200 bps  
**数据格式**: ESPHome 日志格式（带 ANSI 颜色码）

**典型数据行**:
```
[16:23:45][I][mr60bha2:123]: 'Real-time heart rate':\x1b[32m72\x1b[0m bpm
[16:23:45][I][mr60bha2:124]: 'Real-time respiratory rate':\x1b[32m16\x1b[0m
[16:23:45][I][mr60bha2:125]: 'Person Information': state \x1b[32mON\x1b[0m
```

**正则表达式模式**:
```python
RE_HR      = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.IGNORECASE)
RE_BR      = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.IGNORECASE)
RE_PRES    = re.compile(r"'Person Information'.*?state\s+(ON|OFF)", re.IGNORECASE)
RE_DIST    = re.compile(r"'Distance to detection object'.*?(\d+\.?\d*)\s*cm", re.IGNORECASE)
RE_LUX     = re.compile(r"'Seeed MR60BHA2 Illuminance'.*?(\d+\.?\d*)\s*lx", re.IGNORECASE)
RE_TARGETS = re.compile(r"'Target Number'.*?(\d+\.?\d*)", re.IGNORECASE)
RE_ANSI    = re.compile(r"\x1b\[[0-9;]*m")  # 去除颜色码
```

#### 3.3.2 CSI 串口协议

**数据来源**: ESP32-S3 CSI 节点  
**波特率**: 115200 bps  
**数据格式**: 自定义日志格式

**典型数据行**:
```
I (12345) csi_collector: CSI cb #42: len=128 rssi=-45 ch=6
```

**正则表达式模式**:
```python
RE_CSI_CB = re.compile(r"CSI cb #(\d+).*?len=(\d+).*?rssi=(-?\d+)")
```

### 3.4 命令行接口

```bash
python examples/environment/room_monitor.py \
    --csi-port COM7 \
    --mmwave-port COM4 \
    --duration 120
```

**参数说明**:

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--csi-port` | COM7 | WiFi CSI 传感器串口 |
| `--mmwave-port` | COM4 | mmWave 传感器串口 |
| `--duration` | 120 | 监控持续时间（秒） |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `examples/environment/room_monitor.py` | 190 | 主程序实现 |

### 4.2 相关示例文件（上下文依赖）

| 文件路径 | 行数 | 与 room_monitor 的关系 |
|----------|------|------------------------|
| `examples/ruview_live.py` | 776 | 统一仪表板，包含 room_monitor 的超集功能 |
| `examples/medical/vitals_suite.py` | 391 | mmWave 生命体征处理参考实现 |
| `examples/medical/bp_estimator.py` | 376 | HRV 分析和血压估计算法 |
| `examples/sleep/apnea_screener.py` | 129 | 呼吸暂停检测逻辑 |
| `examples/stress/hrv_stress_monitor.py` | 149 | HRV 压力分析 |
| `examples/happiness-vector/seed_query.py` | 260 | Seed 桥接和向量查询 |

### 4.3 固件依赖

| 文件路径 | 职责 |
|----------|------|
| `firmware/esp32-csi-node/main/csi_collector.c` | CSI 数据采集和 ADR-018 帧序列化 |
| `firmware/esp32-csi-node/main/mmwave_sensor.h` | mmWave 传感器驱动接口定义 |

### 4.4 关键代码段索引

**行号映射**:

```
1-15    : 模块文档字符串和导入
17-33   : 正则表达式模式定义
36-42   : light_category() 函数
45-187  : main() 函数
  46-50   : 参数解析
  52-61   : 共享状态初始化
  63-96   : read_mmwave() 线程函数
  98-111  : read_csi() 线程函数
  113-116 : 线程启动
  127-161 : 主监控循环
  168-186 : 会话摘要输出
189-190 : 入口点
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

**标准库依赖**:
```python
import argparse      # 命令行参数解析
import collections   # deque 数据结构
import math          # 数学运算（sqrt）
import re            # 正则表达式
import serial        # 串口通信（第三方库 pyserial）
import sys           # 系统接口
import threading     # 多线程
import time          # 时间操作
```

**第三方依赖**:
- `pyserial`: 串口通信库

**安装命令**:
```bash
pip install pyserial
```

### 5.2 硬件依赖

#### 5.2.1 WiFi CSI 传感器

**硬件**: ESP32-S3 开发板  
**固件**: `firmware/esp32-csi-node/`  
**连接**: USB 转串口 (COM7 默认)  
**数据输出**: CSI 回调日志

#### 5.2.2 mmWave 传感器

**硬件**: Seeed MR60BHA2 (60GHz 毫米波雷达)  
**载体**: ESP32-C6 开发板  
**连接**: USB 转串口 (COM4 默认)  
**数据输出**: ESPHome 格式日志

**MR60BHA2 规格**:
- 频率: 60 GHz
- 检测范围: 0.4 - 2.0 米
- 功能: 心率、呼吸率、存在检测、距离测量

### 5.3 数据流图

```
┌─────────────────┐     UART      ┌─────────────────────┐
│   ESP32-S3      │ ◄────────────►│  room_monitor.py    │
│  (CSI Node)     │   115200bps   │                     │
│                 │               │  ┌───────────────┐  │
│  CSI Callback   │               │  │  CSI Reader   │  │
│  RSSI Data      │               │  │    Thread     │  │
└─────────────────┘               │  └───────┬───────┘  │
                                  │          │          │
┌─────────────────┐     UART      │          ▼          │
│ ESP32-C6 +      │ ◄────────────►│  ┌───────────────┐  │
│ MR60BHA2        │   115200bps   │  │ mmWave Reader │  │
│ (mmWave)        │               │  │    Thread     │  │
│                 │               │  └───────┬───────┘  │
│  Heart Rate     │               │          │          │
│  Breathing      │               │          ▼          │
│  Presence       │               │  ┌───────────────┐  │
│  Light (BH1750) │               │  │  Shared State │  │
└─────────────────┘               │  │    + Lock     │  │
                                  │  └───────┬───────┘  │
                                  │          │          │
                                  │          ▼          │
                                  │  ┌───────────────┐  │
                                  │  │  Main Loop    │  │
                                  │  │  (Console UI) │  │
                                  │  └───────┬───────┘  │
                                  │          │          │
                                  └──────────┼──────────┘
                                             ▼
                                        Console Output
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 线程安全风险

**问题**: 共享状态 `state` 使用单个 `threading.Lock` 保护，但 `rssi_history` 和 `lux_history` 的访问存在潜在竞态条件。

**代码位置**:
```python
# read_csi 线程
rssi_history.append(int(m.group(3)))  # 无锁保护

# read_mmwave 线程  
lux_history.append(lux)  # 无锁保护

# 主循环
rssi_std = math.sqrt(...)  # 读取时可能并发修改
```

**风险等级**: 中  
**影响**: 可能导致统计计算异常，但不会崩溃

#### 6.1.2 串口异常处理不足

**问题**: 串口打开失败仅打印异常后静默返回，无重试机制。

**代码位置**:
```python
try:
    ser = serial.Serial(args.mmwave_port, 115200, timeout=1)
except Exception:
    return  # 静默失败
```

**风险等级**: 中  
**影响**: 传感器离线时用户无法及时发现

#### 6.1.3 正则表达式解析脆弱性

**问题**: 依赖特定格式的日志输出，固件版本变更可能导致解析失败。

**风险等级**: 低  
**影响**: 数据丢失，但程序不会崩溃

#### 6.1.4 无数据持久化

**问题**: 所有数据仅输出到控制台，无文件或数据库持久化。

**风险等级**: 低  
**影响**: 无法事后分析历史数据

### 6.2 边界条件

#### 6.2.1 RSSI 标准差计算边界

```python
if len(rssi_history) >= 5:  # 至少需要 5 个样本
    # 计算标准差
else:
    rssi_std = 0  # 默认值
```

**边界**: 启动后前 5 秒内 RF 状态显示为 "Stable"

#### 6.2.2 光照分类边界

**边界条件**:
- lux = 0: 归类为 "Dark"
- lux = 1: 归类为 "Dim"（与 0.999 不同类别）
- lux = 500: 归类为 "Bright"（与 500.001 不同类别）

#### 6.2.3 事件检测边界

**人员进出检测**:
- 仅检测状态变化（ON→OFF 或 OFF→ON）
- 初始状态不触发事件

**光照变化检测**:
- 首次光照数据不触发事件（`state["lux"] > 0` 条件）

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **修复线程安全问题**
   ```python
   # 建议：统一使用锁保护所有共享数据
   with lock:
       rssi_history.append(rssi)
   ```

2. **添加传感器健康检查**
   ```python
   def check_sensor_health():
       if time.time() - last_mw_data > 10:
           print("WARNING: mmWave sensor offline")
       if time.time() - last_csi_data > 10:
           print("WARNING: CSI sensor offline")
   ```

3. **添加数据持久化**
   ```python
   import json
   def save_session_data(state, filename):
       with open(filename, 'w') as f:
           json.dump(state, f)
   ```

#### 6.3.2 中优先级改进

1. **支持配置文件**
   - 将串口参数、阈值等移至配置文件
   - 支持多环境配置（home/office/lab）

2. **添加网络接口**
   - 参考 `ruview_live.py` 的 `SeedBridge` 类
   - 支持向 Cognitum Seed 发送环境数据

3. **改进事件系统**
   - 添加事件回调机制
   - 支持 webhook 通知

#### 6.3.3 低优先级改进

1. **添加单元测试**
   - 模拟串口数据输入
   - 验证事件检测逻辑

2. **性能优化**
   - 使用 asyncio 替代 threading
   - 减少正则表达式编译开销

3. **可视化界面**
   - 集成到 Web UI（参考 `ui/` 目录）
   - 实时图表展示

### 6.4 与其他示例的对比

| 特性 | room_monitor | ruview_live | vitals_suite |
|------|--------------|-------------|--------------|
| 传感器融合 | CSI + mmWave | CSI + mmWave | mmWave only |
| 信号处理 | 基础统计 | Welford + HRV | Welford + HRV |
| 血压估计 | ❌ | ✅ | ✅ |
| 压力分析 | ❌ | ✅ | ✅ |
| 数据持久化 | ❌ | Seed Bridge | ❌ |
| 复杂度 | 低 | 高 | 中 |

**建议**: 对于生产环境使用，建议基于 `ruview_live.py` 进行裁剪，而非扩展 `room_monitor.py`，因为前者已经实现了更完善的信号处理和错误处理机制。

---

## 7. 附录

### 7.1 术语表

| 术语 | 说明 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| mmWave | 毫米波（本例中指 60GHz 雷达） |
| RSSI | Received Signal Strength Indicator，接收信号强度指示 |
| HRV | Heart Rate Variability，心率变异性 |
| BH1750 | 环境光照传感器型号 |
| MR60BHA2 | Seeed 60GHz 毫米波雷达模块 |
| ESP32-S3 | Espressif WiFi MCU，用于 CSI 采集 |
| ESP32-C6 | Espressif WiFi 6 MCU，用于 mmWave 数据转发 |

### 7.2 参考文档

- `examples/README.md`: 示例程序概览
- `firmware/esp32-csi-node/main/csi_collector.c`: CSI 固件实现
- `firmware/esp32-csi-node/main/mmwave_sensor.h`: mmWave 驱动接口
- `docs/adr/ADR-063-mmwave-sensor-fusion.md`: mmWave 传感器融合架构决策
