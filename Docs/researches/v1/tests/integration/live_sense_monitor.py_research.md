# live_sense_monitor.py 研究文档

## 场景与职责

`live_sense_monitor.py` 是 WiFi-DensePose 系统的实时感知监控工具，用于在 Windows 环境下收集 WiFi RSSI 数据并进行实时人体存在/运动检测。该工具实现了 ADR-013 商品级感知管道，提供了一个独立的命令行界面，用于演示和测试感知功能。

### 核心职责
1. **实时数据采集**: 通过 Windows WiFi 接口收集 RSSI 信号
2. **特征提取**: 从原始 RSSI 数据中提取时域和频域特征
3. **运动分类**: 基于特征识别人体存在状态（缺席/静止/活跃）
4. **可视化输出**: 实时显示检测结果和运动能量条

## 功能点目的

### 1. 感知管道集成
- **目的**: 演示完整的感知流程：采集 → 特征提取 → 分类
- **实现**: 集成 `WindowsWifiCollector` + `RssiFeatureExtractor` + `PresenceClassifier`

### 2. 实时监测
- **目的**: 提供实时人体活动监测能力
- **采样率**: 2 Hz（Windows netsh 实际最大速率）
- **分析窗口**: 15 秒滑动窗口

### 3. 运动可视化
- **目的**: 直观展示运动强度
- **实现**: ASCII 进度条显示方差能量
- **图标**: 🧍(静止) / 🏃(活跃)

## 具体技术实现

### 关键流程

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│ WindowsWifi     │───▶│ RssiFeature      │───▶│ Presence        │
│ Collector       │    │ Extractor        │    │ Classifier      │
│ (2 Hz采样)      │    │ (15s窗口)        │    │ (阈值判断)       │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
   RSSI 原始数据          时域/频域特征            运动级别分类
   - 信号强度(dBm)        - 方差                  - absent
   - 噪声底(dBm)          - 运动频段能量           - present_still
   - 链路质量              - 呼吸频段能量           - active
```

### 数据结构

**配置常量**:
```python
SAMPLE_RATE = 2.0        # Hz，受限于 netsh 执行速度
WINDOW_SEC = 15.0        # 分析窗口长度
REPORT_INTERVAL = 3.0    # 结果输出间隔
```

**分类器阈值**:
```python
presence_variance_threshold = 0.3    # 存在检测方差阈值（降低以适应 netsh 量化）
motion_energy_threshold = 0.05       # 运动检测能量阈值
```

### 核心算法

**1. 数据采集循环**:
```python
collector.start()
while True:
    time.sleep(0.5)
    if now - last_report < REPORT_INTERVAL:
        continue
    samples = collector.get_samples()
    if n < 4:  # 至少需要4个样本
        continue
    # 提取特征并分类
```

**2. 运动可视化**:
```python
bar_len = min(40, max(0, int(features.variance * 20)))
bar = "#" * bar_len + "." * (40 - bar_len)
```

**3. 结果格式化**:
```python
level_icon = {
    "absent": "  ",
    "present_still": "🧍",
    "active": "🏃",
}.get(result.motion_level.value, "??")
```

## 关键代码路径与文件引用

### 直接依赖
| 文件路径 | 用途 |
|---------|------|
| `v1/src/sensing/rssi_collector.py` | WindowsWifiCollector 实现 |
| `v1/src/sensing/feature_extractor.py` | RssiFeatureExtractor 实现 |
| `v1/src/sensing/classifier.py` | PresenceClassifier 实现 |

### 依赖模块详细说明

**rssi_collector.py**:
- `WindowsWifiCollector` 类通过 `netsh wlan show interfaces` 获取 RSSI
- 采样率限制：netsh 执行耗时约 200-400ms，实际最大 2 Hz
- 输出字段解析：Rssi (dBm)、Signal (%)、Channel

**feature_extractor.py**:
- `RssiFeatures` 数据类：包含时域统计量、频域功率、变点检测
- FFT 分析：提取 0.1-0.5 Hz 呼吸频段、0.5-3.0 Hz 运动频段
- CUSUM 变点检测：识别 RSSI 突变

**classifier.py**:
- `MotionLevel` 枚举：ABSENT / PRESENT_STILL / ACTIVE
- 分类规则：
  - 方差 < 阈值 → ABSENT
  - 方差 ≥ 阈值 且 运动能量 ≥ 阈值 → ACTIVE
  - 方差 ≥ 阈值 且 运动能量 < 阈值 → PRESENT_STILL
- 置信度计算：基础(60%) + 频谱(20%) + 多接收器一致性(20%)

## 依赖与外部交互

### 系统依赖
| 依赖项 | 用途 | 版本要求 |
|-------|------|---------|
| Windows netsh | WiFi 接口信息获取 | Windows 10+ |
| Python 3.8+ | 运行时环境 | ≥3.8 |
| numpy | 数值计算 | - |

### 外部命令
```bash
# Windows WiFi 接口查询
netsh wlan show interfaces
```

### Python 包依赖
```python
from v1.src.sensing.rssi_collector import WindowsWifiCollector
from v1.src.sensing.feature_extractor import RssiFeatureExtractor
from v1.src.sensing.classifier import PresenceClassifier
```

## 风险、边界与改进建议

### 已知风险

**1. 平台限制**
- **风险**: 仅支持 Windows 系统（依赖 netsh）
- **影响**: Linux/macOS 无法运行
- **缓解**: 使用 `create_collector()` 工厂函数自动选择平台适配的采集器

**2. 采样率限制**
- **风险**: 2 Hz 采样率可能错过快速运动
- **影响**: 高频运动检测延迟
- **缓解**: 使用 ESP32 等专用硬件可达到 1000 Hz

**3. netsh 量化误差**
- **风险**: netsh 返回的 RSSI 为整数值，精度有限
- **影响**: 降低了方差检测灵敏度
- **缓解**: 降低 `presence_variance_threshold` 至 0.3

### 边界条件

| 边界条件 | 行为 |
|---------|------|
| 样本数 < 4 | 显示 "Buffering..." 等待更多数据 |
| WiFi 断开 | 抛出 RuntimeError，提示连接网络 |
| 非 Windows 环境 | 抛出 RuntimeError，提示需要 Windows |
| Ctrl+C 中断 | 打印统计摘要并优雅退出 |

### 改进建议

**1. 跨平台支持**
```python
# 建议：使用工厂模式自动选择采集器
from v1.src.sensing.rssi_collector import create_collector
collector = create_collector(preferred="auto", sample_rate_hz=2.0)
```

**2. 配置外部化**
```python
# 建议：从配置文件读取阈值
import json
with open('sensing_config.json') as f:
    config = json.load(f)
classifier = PresenceClassifier(**config['classifier'])
```

**3. 数据持久化**
```python
# 建议：添加数据记录功能
import csv
with open('rssi_log.csv', 'a', newline='') as f:
    writer = csv.writer(f)
    writer.writerow([timestamp, rssi, variance, motion_level])
```

**4. 实时 WebSocket 输出**
```python
# 建议：集成 WebSocket 服务器供前端实时展示
from v1.src.sensing.ws_server import WSServer
ws_server = WSServer(port=8765)
ws_server.broadcast(result.to_json())
```

**5. 性能优化**
- 使用异步 I/O 替代 `time.sleep(0.5)`
- 考虑使用 `asyncio` 实现更精确的定时采样
- 添加多线程支持同时处理多个 WiFi 接口
