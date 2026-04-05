# v1/src/sensing/rssi_collector.py 研究文档

## 场景与职责

该文件是 WiFi-DensePose 感知系统的**数据采集层**，负责从各种平台（Linux/Windows/macOS）和模式（真实硬件/模拟）获取 RSSI 数据。核心职责：

1. **多平台硬件采集**：
   - Linux：读取 `/proc/net/wireless` 和 `iw` 命令
   - Windows：执行 `netsh wlan show interfaces`
   - macOS：调用 Swift 编译的原生工具

2. **模拟数据采集**：生成确定性合成信号，用于测试和开发

3. **数据缓冲管理**：线程安全的环形缓冲区，维护历史样本

4. **采集器工厂**：`create_collector()` 函数自动检测平台并返回合适的采集器

该模块是感知管道的数据源，其可靠性和实时性直接影响整个系统的性能。

## 功能点目的

### 1. WifiSample 数据类

单个 WiFi 测量样本的不可变数据结构：

| 字段 | 类型 | 说明 |
|-----|------|------|
| `timestamp` | float | UNIX 时间戳（秒） |
| `rssi_dbm` | float | 接收信号强度（dBm） |
| `noise_dbm` | float | 噪声 floor（dBm） |
| `link_quality` | float | 链路质量（0-1 归一化） |
| `tx_bytes` | int | 累积发送字节数 |
| `rx_bytes` | int | 累积接收字节数 |
| `retry_count` | int | 重传计数 |
| `interface` | str | 接口名称 |

### 2. RingBuffer 环形缓冲区

线程安全的固定大小缓冲区：
- 使用 `collections.deque` 实现 O(1) 追加和弹出
- 使用 `threading.Lock` 保证线程安全
- 支持获取全部样本或最近 N 个样本

### 3. WifiCollector 协议

定义采集器必须实现的接口：
```python
class WifiCollector(Protocol):
    def start(self) -> None: ...
    def stop(self) -> None: ...
    def get_samples(self, n: Optional[int] = None) -> List[WifiSample]: ...
    @property
    def sample_rate_hz(self) -> float: ...
```

### 4. LinuxWifiCollector

Linux 平台真实硬件采集器：
- **数据源 1**：`/proc/net/wireless` - RSSI、噪声、链路质量
- **数据源 2**：`iw dev <iface> station dump` - TX/RX 字节、重试计数
- **采样线程**：后台守护线程，固定间隔采样
- **可用性检查**：`is_available()` 类方法，无异常检查

### 5. WindowsWifiCollector

Windows 平台真实硬件采集器：
- **数据源**：`netsh wlan show interfaces`
- **采样率限制**：受 `netsh` 执行时间限制，默认 2Hz
- **累积字节模拟**：Windows 不直接暴露字节计数，使用合成递增

### 6. MacosWifiCollector

macOS 平台真实硬件采集器：
- **数据源**：Swift 编译的 `mac_wifi` 工具
- **自动编译**：首次运行时自动编译 Swift 源码
- **JSON 解析**：解析 Swift 工具输出的 JSON Lines

### 7. SimulatedCollector

模拟信号生成器，用于测试：
- **确定性输出**：固定随机种子，可重复
- **信号组成**：基线 + 正弦波 + 高斯噪声 + 可选阶跃
- **批量生成**：`generate_samples()` 方法，无定时开销

### 8. create_collector 工厂函数

自动平台检测和采集器创建：
```python
def create_collector(preferred="auto", interface="wlan0", sample_rate_hz=10.0) -> CollectorType
```

优先级：
1. ESP32 UDP（在 ws_server.py 中单独处理）
2. 平台原生 WiFi（Linux → Windows → macOS）
3. SimulatedCollector（保底）

## 具体技术实现

### Linux 采集实现

#### /proc/net/wireless 解析

```python
def _read_proc_wireless(self) -> tuple[float, float, float]:
    with open("/proc/net/wireless", "r") as f:
        for line in f:
            if self._interface in line:
                parts = line.split()
                # Format: "wlan0:  0000  60.  -50.  -95.  ..."
                quality_raw = float(parts[2].rstrip("."))  # 链路质量
                signal_raw = float(parts[3].rstrip("."))   # 信号（dBm）
                noise_raw = float(parts[4].rstrip("."))    # 噪声（dBm）
                quality = min(1.0, max(0.0, quality_raw / 70.0))
                return signal_raw, noise_raw, quality
```

**格式说明**：
- 第 1 列：接口名（带冒号）
- 第 3 列：链路质量（0-70，越高越好）
- 第 4 列：信号电平（dBm，通常为负值）
- 第 5 列：噪声电平（dBm）

#### iw 命令解析

```python
def _read_iw_station(self) -> tuple[int, int, int]:
    result = subprocess.run(
        ["iw", "dev", self._interface, "station", "dump"],
        capture_output=True, text=True, timeout=2.0,
    )
    tx_bytes = self._extract_int(text, r"tx bytes:\s*(\d+)")
    rx_bytes = self._extract_int(text, r"rx bytes:\s*(\d+)")
    retries = self._extract_int(text, r"tx retries:\s*(\d+)")
    return tx_bytes, rx_bytes, retries
```

**容错设计**：`iw` 命令失败时返回 (0, 0, 0)，不中断采集。

### Windows 采集实现

#### netsh 解析

```python
def _read_sample(self) -> WifiSample:
    result = subprocess.run(
        ["netsh", "wlan", "show", "interfaces"],
        capture_output=True, text=True, timeout=5.0,
    )
    rssi = -80.0
    signal_pct = 0.0
    
    for line in result.stdout.splitlines():
        stripped = line.strip()
        if stripped.lower().startswith("rssi"):
            rssi = float(stripped.split(":")[1].strip())
        elif stripped.lower().startswith("signal"):
            pct_str = stripped.split(":")[1].strip().rstrip("%")
            signal_pct = float(pct_str)
    
    link_quality = signal_pct / 100.0
    # ...
```

**注意**：
- Windows 10+ 直接提供 RSSI 行
- 旧版本 Windows 需从信号百分比估算
- `netsh` 执行耗时 200-400ms，限制采样率

### macOS 采集实现

#### Swift 工具管理

```python
def start(self) -> None:
    # 1. 确保二进制存在
    if not os.path.exists(self.swift_bin):
        subprocess.run(
            ["swiftc", "-O", "-o", self.swift_bin, self.swift_src],
            check=True, capture_output=True
        )
    
    # 2. 启动 Swift 子进程
    self._process = subprocess.Popen(
        [self.swift_bin],
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        text=True,
        bufsize=1,  # 行缓冲
    )
    
    # 3. 启动读取线程
    self._thread = threading.Thread(target=self._sample_loop, ...)
```

#### JSON 解析循环

```python
def _sample_loop(self) -> None:
    while self._running:
        line = self._process.stdout.readline()
        if line.startswith("{"):
            data = json.loads(line)
            if "error" in data:
                logger.error("macOS WiFi utility error: %s", data["error"])
                continue
            
            sample = WifiSample(
                timestamp=time.time(),
                rssi_dbm=float(data.get("rssi", -80.0)),
                noise_dbm=float(data.get("noise", -95.0)),
                # ...
            )
            self._buffer.append(sample)
```

### 模拟采集实现

#### 信号合成公式

```python
def _make_sample(self, timestamp: float, t_offset: float, index: int) -> WifiSample:
    # 正弦分量（模拟呼吸或运动）
    sine = self._sine_amp * math.sin(2.0 * math.pi * self._sine_freq * t_offset)
    
    # 高斯噪声（确定性，使用 seeded RNG）
    noise = self._rng.normal(0.0, self._noise_std)
    
    # 阶跃变化（模拟人员进入/离开）
    step = self._step_dbm if (self._step_at and t_offset >= self._step_at) else 0.0
    
    rssi = self._baseline + sine + noise + step
    
    return WifiSample(...)
```

**应用场景**：
- 单元测试：确定性输出，可验证特征提取
- 开发环境：无硬件依赖
- 演示：可重现的感知效果

### 工厂函数实现

```python
def create_collector(preferred="auto", interface="wlan0", sample_rate_hz=10.0):
    system = platform.system()
    
    if preferred == "auto":
        if system == "Linux":
            available, reason = LinuxWifiCollector.is_available(interface)
            if available:
                return LinuxWifiCollector(interface=interface, ...)
            logger.warning("LinuxWifiCollector unavailable (%s)", reason)
        
        elif system == "Windows":
            try:
                win_iface = interface if interface != "wlan0" else "Wi-Fi"
                collector = WindowsWifiCollector(interface=win_iface, ...)
                collector.collect_once()  # 验证可用性
                return collector
            except Exception as exc:
                logger.warning("WindowsWifiCollector unavailable (%s)", exc)
        
        elif system == "Darwin":
            try:
                return MacosWifiCollector(sample_rate_hz=sample_rate_hz)
            except Exception as exc:
                logger.warning("MacosWifiCollector unavailable (%s)", exc)
    
    # 保底：模拟采集器
    return SimulatedCollector(seed=42, sample_rate_hz=sample_rate_hz)
```

**设计原则**：永不抛出异常，始终返回可用的采集器。

## 关键代码路径与文件引用

### 内部依赖

```
rssi_collector.py
├── (无内部依赖，最底层模块)
└── mac_wifi.swift (macOS 平台)
```

### 外部调用方

| 文件 | 使用场景 |
|-----|---------|
| `__init__.py` | 暴露公共接口 |
| `backend.py` | `CommodityBackend` 使用采集器 |
| `ws_server.py` | WebSocket 服务器选择数据源 |
| `test_sensing.py` | 单元测试使用 `SimulatedCollector` |
| `test_windows_live_sensing.py` | Windows 集成测试 |
| `live_sense_monitor.py` | 实时监控工具 |

## 依赖与外部交互

### 系统命令依赖

| 平台 | 命令 | 用途 | 容错处理 |
|-----|------|------|---------|
| Linux | `/proc/net/wireless` | RSSI/噪声读取 | 检查文件存在性 |
| Linux | `iw` | 站信息获取 | 失败返回 0 |
| Windows | `netsh wlan` | WiFi 接口信息 | 异常捕获 |
| macOS | `swiftc` | Swift 编译 | 首次编译检查 |

### Python 包依赖

```python
import numpy as np          # SimulatedCollector 使用
import platform             # 平台检测
import subprocess           # 命令执行
import threading            # 采集线程
import time                 # 定时
from collections import deque  # 环形缓冲区
from dataclasses import dataclass
from typing import Deque, List, Optional, Protocol, Union
```

## 风险、边界与改进建议

### 风险

1. **平台差异**
   - Linux 采样率可达 10Hz+，Windows 仅 ~2Hz
   - 特征提取器需要适配不同采样率
   - 跨平台数据一致性难以保证

2. **权限问题**
   - `/proc/net/wireless` 通常可读，但某些系统可能需要 root
   - `iw` 命令在某些发行版可能未安装
   - macOS Swift 工具需要 Xcode Command Line Tools

3. **网络状态依赖**
   - 所有真实采集器需要 WiFi 已连接
   - 断开连接时行为未定义（可能返回固定值）

4. **资源泄漏**
   ```python
   # Windows/Linux 采集器使用线程
   def stop(self):
       self._running = False
       self._thread.join(timeout=2.0)  # 仅 2 秒超时
       # 如果线程卡住，可能无法正确清理
   ```

5. **时间同步问题**
   - 使用 `time.time()` 获取时间戳
   - 系统时间跳变可能影响采样率估计

### 边界条件

1. **缓冲区满**
   ```python
   self._buffer = RingBuffer(max_size=int(sample_rate_hz * buffer_seconds))
   ```
   - 默认 120 秒缓冲，10Hz = 1200 样本
   - 满后旧样本自动丢弃（deque 行为）

2. **采样率漂移**
   ```python
   elapsed = time.monotonic() - t0
   sleep_time = max(0.0, interval - elapsed)
   ```
   - 尝试维持固定采样率
   - 但系统负载高时可能延迟

3. **接口名称映射**
   ```python
   win_iface = interface if interface != "wlan0" else "Wi-Fi"
   ```
   - Linux 默认 `wlan0` 映射到 Windows 默认 `Wi-Fi`
   - 自定义接口名需要显式传递

### 改进建议

1. **统一采样率控制**
   ```python
   class AdaptiveRateCollector:
       """根据系统负载自适应调整采样率。"""
       def __init__(self, target_rate: float, min_rate: float = 1.0):
           self.target_rate = target_rate
           self.min_rate = min_rate
           self._actual_rate = target_rate
       
       def _sample_loop(self):
           while self._running:
               t0 = time.monotonic()
               # ...采集...
               elapsed = time.monotonic() - t0
               if elapsed > 1.5 / self._actual_rate:
                   self._actual_rate = max(self.min_rate, self._actual_rate * 0.9)
               time.sleep(1.0 / self._actual_rate - elapsed)
   ```

2. **健康检查接口**
   ```python
   class WifiCollector(Protocol):
       # ...现有方法...
       def health_check(self) -> Dict[str, Any]:
           """返回采集器健康状态。"""
           ...
   
   class LinuxWifiCollector:
       def health_check(self):
           return {
               "interface_exists": os.path.exists(f"/sys/class/net/{self._interface}"),
               "proc_readable": os.access("/proc/net/wireless", os.R_OK),
               "last_sample_age": time.time() - self._buffer.get_last_n(1)[0].timestamp,
               "buffer_fill_ratio": len(self._buffer) / self._buffer.maxlen,
           }
   ```

3. **异步采集支持**
   ```python
   class AsyncWifiCollector:
       """基于 asyncio 的异步采集器。"""
       async def start(self):
           self._task = asyncio.create_task(self._sample_loop())
       
       async def _sample_loop(self):
           while self._running:
               sample = await self._read_sample_async()
               self._buffer.append(sample)
               await asyncio.sleep(1.0 / self._rate)
   ```

4. **数据持久化**
   ```python
   class PersistingCollector:
       """装饰器模式，添加数据持久化。"""
       def __init__(self, collector: WifiCollector, db_path: str):
           self._collector = collector
           self._db = sqlite3.connect(db_path)
       
       def get_samples(self, n=None):
           samples = self._collector.get_samples(n)
           # 异步保存到数据库
           asyncio.create_task(self._save_async(samples))
           return samples
   ```

5. **多接口聚合**
   ```python
   class MultiInterfaceCollector:
       """聚合多个 WiFi 接口的数据。"""
       def __init__(self, interfaces: List[str]):
           self._collectors = [
               LinuxWifiCollector(iface) for iface in interfaces
           ]
       
       def start(self):
           for c in self._collectors:
               c.start()
       
       def get_samples(self, n=None):
           # 合并多个接口的样本，按时间排序
           all_samples = []
           for c in self._collectors:
               all_samples.extend(c.get_samples(n))
           return sorted(all_samples, key=lambda s: s.timestamp)
   ```
