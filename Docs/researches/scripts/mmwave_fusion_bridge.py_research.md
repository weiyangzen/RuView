# mmwave_fusion_bridge.py 深度研究文档

## 场景与职责

`mmwave_fusion_bridge.py` 是 WiFi-DensePose 项目中实现毫米波雷达与 WiFi CSI 传感器数据融合的桥接工具，实现了 ADR-063 中定义的"mmWave + WiFi CSI 融合"方案。该脚本同时读取两个串口（ESP32-S3 CSI 节点和 ESP32-C6 mmWave 节点），实时融合心率、呼吸率等生命体征数据，提供更鲁棒的多模态感知结果。

**核心职责：**
1. 并行读取两个串口的数据（ESP32-S3 CSI + ESP32-C6 mmWave）
2. 解析 ESPHome 日志格式的 mmWave 数据（MR60BHA2 雷达）
3. 解析 CSI edge_proc 的生命体征数据
4. 线程安全地管理传感器状态
5. 应用卡尔曼风格加权融合算法（80% mmWave + 20% CSI）
6. 实时显示融合结果和传感器状态

**融合价值：**
- **互补优势**: mmWave 精度高但范围窄，WiFi CSI 覆盖广但精度低
- **故障容错**: 单传感器失效时自动降级到另一传感器
- **置信度提升**: 双传感器一致时提高检测置信度

---

## 功能点目的

### 1. 双串口并发读取
- **目的**: 同时从两个传感器获取数据
- **端口**:
  - CSI: COM7 (ESP32-S3, 默认 115200 baud)
  - mmWave: COM4 (ESP32-C6 + MR60BHA2, 默认 115200 baud)
- **机制**: Python threading，每个端口一个独立读取线程

### 2. 数据解析
- **mmWave 解析**: ESPHome 日志正则匹配
  - 心率: `'Real-time heart rate'.*?(

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│              mmwave_fusion_bridge.py 执行流程                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  初始化                                                          │
│  ├── 解析 CLI 参数                                               │
│  │   ├── --csi-port: CSI 串口 (COM7)                            │
│  │   ├── --mmwave-port: mmWave 串口 (COM4)                      │
│  │   ├── --csi-baud: 115200                                     │
│  │   └── --mmwave-baud: 115200                                  │
│  ├── 创建 SensorState 实例（线程安全）                           │
│  │   ├── mmwave_state: mmWave 传感器状态                        │
│  │   └── csi_state: CSI 传感器状态                              │
│  └── 创建 threading.Event 停止信号                               │
│                                                                  │
│  启动读取线程                                                    │
│  ├── Thread(target=read_mmwave_serial)                          │
│  │   ├── 打开 serial.Serial(port, baud, timeout=1)              │
│  │   ├── 循环读取行直到 stop.is_set()                           │
│  │   ├── 移除 ANSI 转义码: re.sub(r"\x1b\[[0-9;]*m", "", line) │
│  │   ├── 正则匹配:                                              │
│  │   │   ├── RE_HR: 心率 (bpm)                                  │
│  │   │   ├── RE_BR: 呼吸率                                      │
│  │   │   ├── RE_PRESENCE: 存在检测 (ON/OFF)                     │
│  │   │   └── RE_DISTANCE: 距离 (cm)                             │
│  │   └── state.update(heart_rate=..., breathing_rate=...)       │
│  └── Thread(target=read_csi_serial)                             │
│      ├── 打开 CSI 串口                                          │
│      ├── 循环读取行                                             │
│      ├── 移除 ANSI 转义码                                       │
│      ├── 正则匹配:                                              │
│      │   ├── RE_CSI_VITALS: Vitals: br=... hr=... motion=...    │
│      │   └── RE_CSI_PRESENCE: presence (YES/no)                 │
│      └── state.update(breathing_rate=..., heart_rate=...)       │
│                                                                  │
│  融合与显示                                                      │
│  └── fuse_and_display()                                         │
│      ├── 循环直到 stop.is_set()                                 │
│      ├── 获取传感器快照:                                        │
│      │   ├── mw = mmwave_state.snapshot()                       │
│      │   └── cs = csi_state.snapshot()                          │
│      ├── 融合心率:                                              │
│      │   ├── IF mw_hr > 0 AND cs_hr > 0:                        │
│      │   │   └── fused_hr = mw_hr * 0.8 + cs_hr * 0.2          │
│      │   ├── ELIF mw_hr > 0: fused_hr = mw_hr                  │
│      │   ├── ELIF cs_hr > 0: fused_hr = cs_hr                  │
│      │   └── ELSE: fused_hr = 0                                │
│      ├── 融合呼吸率（同上逻辑）                                  │
│      ├── 融合存在检测:                                          │
│      │   └── fused_presence = mw_presence OR cs_presence       │
│      ├── 构建显示行:                                            │
│      │   ├── Heart Rate: mw_hr | cs_hr | fused_hr | source     │
│      │   ├── Breathing: mw_br | cs_br | fused_br | source      │
│      │   ├── Presence: mw_pres | cs_pres | fused_pres | OR     │
│      │   ├── Distance: mw_dist | — | mw_dist | mmWave          │
│      │   ├── Data age: mw_age | cs_age                         │
│      │   └── Frames: mw_frames | cs_frames                     │
│      ├── 清屏重绘: sys.stdout.write(f"\033[{len(lines)+1}A")   │
│      └── sleep(1)                                               │
│                                                                  │
│  停止                                                            │
│  └── KeyboardInterrupt → stop.set() → 线程退出 → 串口关闭       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 数据结构

**SensorState（线程安全状态容器）:**
```python
@dataclass
class SensorState:
    heart_rate: float = 0.0          # 心率 (bpm)
    breathing_rate: float = 0.0      # 呼吸率 (bpm)
    presence: bool = False           # 存在检测
    distance_cm: float = 0.0         # 距离 (cm, mmWave only)
    last_update: float = 0.0         # 最后更新时间戳
    frame_count: int = 0             # 接收帧计数
    lock: threading.Lock = field(default_factory=threading.Lock)
    
    def update(self, **kwargs):
        with self.lock:
            for k, v in kwargs.items():
                setattr(self, k, v)
            self.last_update = time.time()
            self.frame_count += 1
    
    def snapshot(self):
        with self.lock:
            return {
                "hr": self.heart_rate,
                "br": self.breathing_rate,
                "presence": self.presence,
                "distance_cm": self.distance_cm,
                "age_ms": int((time.time() - self.last_update) * 1000),
                "frames": self.frame_count,
            }
```

**正则表达式模式:**
```python
# ESPHome MR60BHA2 日志模式
RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.IGNORECASE)
RE_BR = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.IGNORECASE)
RE_PRESENCE = re.compile(r"'Person Information'.*?state\s+(ON|OFF)", re.IGNORECASE)
RE_DISTANCE = re.compile(r"'Distance to detection object'.*?(\d+\.?\d*)\s*cm", re.IGNORECASE)

# CSI edge_proc 日志模式
RE_CSI_VITALS = re.compile(
    r"Vitals:.*?br=(\d+\.?\d*).*?hr=(\d+\.?\d*).*?motion=(\d+\.?\d*).*?pres=(\w+)",
    re.IGNORECASE,
)
RE_CSI_PRESENCE = re.compile(r"presence.*?(YES|no)", re.IGNORECASE)
RE_CSI_ADAPTIVE = re.compile(r"Adaptive calibration complete.*?threshold=(\d+\.?\d*)")
```

### 核心算法

**1. 卡尔曼风格融合（加权平均）:**

```python
# 心率融合
mw_hr = mw["hr"]
cs_hr = cs["hr"]

if mw_hr > 0 and cs_hr > 0:
    fused_hr = mw_hr * 0.8 + cs_hr * 0.2
    hr_src = "Kalman 80/20"
elif mw_hr > 0:
    fused_hr = mw_hr
    hr_src = "mmWave only"
elif cs_hr > 0:
    fused_hr = cs_hr
    hr_src = "CSI only"
else:
    fused_hr = 0.0
    hr_src = "—"
```

**2. 存在检测融合（OR 门）:**

```python
# 任一传感器检测到存在即认为存在
fused_presence = mw["presence"] or cs["presence"]
```

**3. ANSI 转义码移除:**

```python
# 移除 ESPHome 彩色日志的 ANSI 码
clean = re.sub(r"\x1b\[[0-9;]*m", "", line)
```

**4. 终端显示更新:**

```python
# 光标上移 n 行并清除到行尾
sys.stdout.write(f"\033[{len(lines) + 1}A\033[J")
for line in lines:
    print(line)
```

---

## 关键代码路径与文件引用

### 核心类/函数

| 名称 | 类型 | 职责 |
|------|------|------|
| `SensorState` | dataclass | 线程安全的传感器状态管理 |
| `read_mmwave_serial()` | function | mmWave 串口读取线程 |
| `read_csi_serial()` | function | CSI 串口读取线程 |
| `fuse_and_display()` | function | 融合算法与实时显示 |

### 相关 ADR

- **ADR-063**: mmWave Sensor Fusion（毫米波传感器融合）
- **ADR-069**: Cognitum Seed CSI Pipeline
- **ADR-021**: Vital Sign Detection（生命体征检测）

### 硬件依赖

| 设备 | 串口 | 波特率 | 固件 |
|------|------|--------|------|
| ESP32-S3 | COM7 | 115200 | WiFi-DensePose CSI edge_proc |
| ESP32-C6 + MR60BHA2 | COM4 | 115200 | ESPHome MR60BHA2 组件 |

### Python 依赖

```python
import argparse    # CLI 参数解析
import re          # 正则表达式
import serial      # 串口通信（pyserial）
import sys         # 系统 I/O
import threading   # 并发线程
import time        # 时间戳
from dataclasses import dataclass, field  # 数据结构
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 用途 | 安装 |
|------|------|------|------|
| pyserial | PyPI | 串口通信 | `pip install pyserial` |
| Python 3.8+ | 运行时 | 语言环境 | 系统自带 |

### 串口协议

**mmWave (MR60BHA2 via ESPHome):**
```
ESP32-C6 ──UART──► MR60BHA2 雷达模块
       
日志输出格式:
[14:32:15][D][sensor:094]: 'Real-time heart rate': Sending state 72.00000 bpm
[14:32:15][D][sensor:094]: 'Real-time respiratory rate': Sending state 15.00000
[14:32:15][D][binary_sensor:036]: 'Person Information': Sending state ON
[14:32:15][D][sensor:094]: 'Distance to detection object': Sending state 125.00000 cm
```

**CSI (ESP32-S3 edge_proc):**
```
ESP32-S3 ──UART──► 主机

日志输出格式:
Vitals: br=15.2 hr=72.5 motion=0.3 pres=YES
presence: YES
Adaptive calibration complete, threshold=2.5
```

### 数据融合架构

```
┌──────────────┐      UART      ┌─────────────────┐
│ ESP32-C6     │ ◄────────────► │  MR60BHA2       │
│ (ESPHome)    │                │  60GHz 雷达      │
└──────┬───────┘                └─────────────────┘
       │ UART (COM4)
       ▼
┌──────────────────────────────────────────────────┐
│           mmwave_fusion_bridge.py                │
│  ┌──────────────┐        ┌──────────────┐       │
│  │ mmWave State │◄──────►│  CSI State   │       │
│  │ (80% weight) │ 融合   │ (20% weight) │       │
│  └──────────────┘        └──────────────┘       │
│         ▲                        ▲               │
│         │ UART (COM7)            │               │
│  ┌──────┴───────┐        ┌──────┴───────┐       │
│  │ ESP32-S3     │        │  ESP32-S3    │       │
│  │ (Node 1)     │        │  (Node 2)    │       │
│  └──────────────┘        └──────────────┘       │
└──────────────────────────────────────────────────┘
                      │
                      ▼
              ┌──────────────┐
              │ 融合结果显示  │
              │ - 心率/呼吸率 │
              │ - 存在检测    │
              │ - 距离        │
              └──────────────┘
```

---

## 风险、边界与改进建议

### 风险分析

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| 串口断开 | 数据丢失 | 中 | 自动重连机制 |
| 线程死锁 | 程序挂起 | 低 | 使用 timeout 的锁获取 |
| 数据不同步 | 融合偏差 | 中 | 添加时间戳对齐 |
| mmWave 遮挡 | 精度下降 | 中 | 提高 CSI 权重作为回退 |
| 多径干扰 | 假阳性 | 中 | 多帧平滑过滤 |

### 边界条件

1. **串口可用性**: 需要 Windows 环境（COM 端口命名）
2. **数据速率**: mmWave 约 1Hz，CSI 约 1Hz
3. **融合延迟**: 最多 1 秒（由较慢的传感器决定）
4. **数值范围**: 心率 0-200 bpm，呼吸率 0-50 bpm

### 改进建议

1. **自动串口检测**
   ```python
   import serial.tools.list_ports
   
   def auto_detect_ports():
       ports = serial.tools.list_ports.comports()
       for port in ports:
           if "CP210" in port.description:  # ESP32 USB 芯片
               return port.device
   ```

2. **卡尔曼滤波器**
   ```python
   # 真正的卡尔曼滤波替代简单加权
   from filterpy.kalman import KalmanFilter
   
   kf = KalmanFilter(dim_x=2, dim_z=2)  # 状态: [hr, br]
   kf.F = np.eye(2)  # 状态转移
   kf.H = np.eye(2)  # 观测矩阵
   kf.R = np.diag([mmwave_variance, csi_variance])
   ```

3. **数据同步缓冲**
   ```python
   # 时间对齐，处理传感器延迟差异
   class SyncBuffer:
       def add(self, timestamp, data):
           self.buffer.append((timestamp, data))
           self.buffer.sort(key=lambda x: x[0])
       
       def get_aligned(self, target_time, window_ms=500):
           # 返回目标时间附近的数据
           return [d for t, d in self.buffer if abs(t - target_time) < window_ms]
   ```

4. **配置外部化**
   ```python
   # 使用配置文件替代硬编码
   import yaml
   
   with open('fusion_config.yaml') as f:
       config = yaml.safe_load(f)
   mmwave_weight = config['weights']['mmwave']
   ```

5. **WebSocket 输出**
   ```python
   # 添加 WebSocket 服务器供 UI 实时订阅
   import asyncio
   import websockets
   
   async def broadcast(state):
       for ws in connected_clients:
           await ws.send(json.dumps(state))
   ```

6. **异常检测**
   ```python
   # 检测传感器异常值
   def is_anomaly(value, history, threshold=3):
       mean = np.mean(history)
       std = np.std(history)
       return abs(value - mean) > threshold * std
   ```

---

## 附录：使用示例

```bash
# 默认配置（COM7 CSI, COM4 mmWave）
python scripts/mmwave_fusion_bridge.py

# 自定义串口
python scripts/mmwave_fusion_bridge.py --csi-port COM3 --mmwave-port COM5

# 自定义波特率
python scripts/mmwave_fusion_bridge.py --csi-baud 921600 --mmwave-baud 115200
```

**输出示例:**
```
======================================================================
  ADR-063 Real-Time Sensor Fusion (mmWave + WiFi CSI)
======================================================================
  Metric               mmWave        CSI        Fused       Source
----------------------------------------------------------------------
  Heart Rate......      72.0bpm     68.5bpm     71.3bpm   Kalman 80/20
  Breathing.......      15.0/m      14.2/m      14.8/m    Kalman 80/20
  Presence........         YES         YES         YES    OR gate
  Distance........       125cm          —        125cm    mmWave
  Data age........        234ms       189ms
  Frames..........          152         148
```

**传感器失效回退示例:**
```
  Heart Rate......      72.0bpm       0.0bpm      72.0bpm   mmWave only
  Breathing.......       0.0/m       14.2/m       14.2/m   CSI only
```
