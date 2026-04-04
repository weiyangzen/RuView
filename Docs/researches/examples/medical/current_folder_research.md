# RuView examples/medical 目录深度研究文档

**研究范围**: `examples/medical/`  
**研究对象**: `bp_estimator.py`, `vitals_suite.py`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  
**文档版本**: v1.0

---

## 1. 场景与职责

### 1.1 模块定位

`examples/medical/` 是 RuView 项目中基于 **60 GHz mmWave 雷达** 的非接触式医疗健康监测示例集合。该目录实现了从 Seeed MR60BHA2 毫米波传感器读取生理信号并进行高级分析的核心功能。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **血压估算** | 基于心率变异性(HRV)的连续血压趋势监测 |
| **多维度生命体征** | 心率、呼吸率、HRV、睡眠阶段、呼吸暂停检测等10项能力 |
| **临床研究支持** | 为睡眠呼吸暂停、压力监测、心血管健康提供数据基础 |
| **算法验证** | 验证 HRV-BP 相关模型、频谱分析、时域统计等算法 |

### 1.3 应用场景

- **家庭健康监测**: 无穿戴设备的夜间睡眠监测
- **临床研究**: 收集连续 HRV 数据用于心血管研究
- **养老护理**: 非接触式跌倒风险预警与生命体征监测
- **运动恢复**: 训练后 HRV 恢复追踪

---

## 2. 功能点目的

### 2.1 bp_estimator.py - 血压估算器

**核心功能**: 通过单点 mmWave 传感器实现无袖带血压估算

| 功能点 | 目的 | 技术基础 |
|--------|------|----------|
| 心率采集 | 从 MR60BHA2 获取实时心率 | 串口解析 ESPHome 日志格式 |
| HRV 计算 | SDNN、LF/HF 比值计算 | 时域统计 + FFT 频谱分析 |
| 血压建模 | SBP/DBP 估算 | PTT 相关性模型 + 人群基线修正 |
| 校准机制 | 提高个体化准确度 | 已知血压读数锚定偏移量 |
| AHA 分级 | 血压健康状态分类 | 美国心脏协会标准 |

**医学原理**:
- 基于 **Pulse Transit Time (PTT)** 相关性：血压与脉搏传导时间呈负相关
- 使用 **LF/HF 比值** 反映交感神经活动（交感神经兴奋 → 血压升高）
- **SDNN** 反映副交感神经张力（HRV 降低 → 血压调节能力下降）

### 2.2 vitals_suite.py - 生命体征套件

**核心功能**: 从单一传感器提取 10 种健康相关指标

| 能力编号 | 功能 | 检测逻辑 |
|----------|------|----------|
| 1 | 心率监测 | 直接读取 MR60BHA2 HR 输出 |
| 2 | 呼吸率监测 | 直接读取 MR60BHA2 BR 输出 |
| 3 | 血压估算 | 复用 bp_estimator 算法 |
| 4 | HRV 压力分析 | SDNN/RMSSD/pNN50/LF-HF 四指标 |
| 5 | 睡眠阶段分类 | 基于 HR/BR 变异性 + 活动度 |
| 6 | 呼吸暂停检测 | BR=0 持续 >10s |
| 7 | 咳嗽检测 | BR 突然升高 >2.5x 基线 |
| 8 | 打鼾检测 | 周期性高幅 BR 波动 |
| 9 | 活动状态 | 基于 HR 阈值分类 |
| 10 | 冥想质量评分 | BR 规律性 + HR 减速 + HRV 增加 |

**睡眠阶段分类算法**:
```
Deep Sleep:  HR < 60, BR < 14, HR std < 3, BR std < 1
REM:         HR std > 5, BR std > 2, BR < 20
Light Sleep: HR < 75, BR < 20
Awake:       HR > 100 or BR > 25
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 血压估算流程 (bp_estimator.py)

```
┌─────────────────┐
│  串口读取        │◄── MR60BHA2 ESPHome 日志
│  (115200 baud)  │    "'Real-time heart rate': Sending state 72.00000 bpm"
└────────┬────────┘
         ▼
┌─────────────────┐
│  正则解析        │◄── RE_HR = r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm"
│  extract HR     │
└────────┬────────┘
         ▼
┌─────────────────┐
│  滑动窗口缓存    │◄── deque(maxlen=300) 约5分钟@1Hz
│  hr_history     │
└────────┬────────┘
         ▼
┌─────────────────┐     ┌─────────────────┐
│  时域 HRV 计算   │────►│  SDNN 计算       │◄── RR_i ≈ 60/HR_i, SDNN = std(RR) * 1000
│                 │     └─────────────────┘
└────────┬────────┘
         ▼
┌─────────────────┐     ┌─────────────────┐
│  频域 HRV 计算   │────►│  FFT 功率谱      │◄── np.fft.rfft()
│  (需 numpy)     │     │  LF: 0.04-0.15Hz│
│                 │     │  HF: 0.15-0.4Hz │
└────────┬────────┘     └─────────────────┘
         ▼
┌─────────────────┐
│  血压模型计算    │◄── SBP = BASE_SYS + HR_COEFF*ΔHR + SDNN_COEFF*ΔSDNN + LFHF_COEFF*ΔLFHF + cal_offset
│  BPEstimator    │    DBP = BASE_DIA + ...
│  .estimate()    │
└────────┬────────┘
         ▼
┌─────────────────┐
│  生理限幅        │◄── clamp SBP: 80-200, DBP: 50-130, DBP < SBP-20
│  置信度计算      │◄── conf = min(100, n_samples*2) + 20(if calibrated)
└─────────────────┘
```

#### 3.1.2 多生命体征检测流程 (vitals_suite.py)

```
┌─────────────────────────────────────────────────────────────┐
│                        feed(hr, br, presence, distance)       │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│   HR 处理      │    │   BR 处理      │    │  事件检测      │
│  - 更新缓存    │    │  - 更新缓存    │    │  - 呼吸暂停    │
│  - Welford统计 │    │  - 咳嗽检测    │    │  - 打鼾检测    │
│                │    │  - 呼吸暂停结束│    │                │
└───────┬───────┘    └───────┬───────┘    └───────────────┘
        │                    │
        ▼                    ▼
┌───────────────┐    ┌───────────────┐
│  _classify_sleep()│  │ _compute_meditation()│
│  睡眠阶段分类   │    │  冥想质量评分   │
└───────────────┘    └───────────────┘
```

### 3.2 数据结构

#### 3.2.1 BPEstimator 核心数据结构

```python
class BPEstimator:
    # 历史数据缓存 (时序数据库)
    hr_history: deque[float]      # maxlen=300, 约5分钟@1Hz
    hr_timestamps: deque[float]   # 对应时间戳
    
    # 模型系数 (基于 Mukkamala et al. IEEE TBME 2015)
    HR_COEFF_SYS = 0.5       # mmHg per bpm
    HR_COEFF_DIA = 0.3
    SDNN_COEFF_SYS = -0.8    # 高HRV → 低BP
    SDNN_COEFF_DIA = -0.5
    LFHF_COEFF_SYS = 3.0     # 高交感神经 → 高BP
    LFHF_COEFF_DIA = 2.0
    
    # 人群基线
    BASE_SYS = 120.0
    BASE_DIA = 80.0
    BASE_HR = 72.0
    
    # 个体校准偏移
    cal_offset_sys: float
    cal_offset_dia: float
```

#### 3.2.2 VitalsSuite 核心数据结构

```python
class VitalsSuite:
    # 原始数据缓存
    hr_buf: deque[float]      # maxlen=300
    br_buf: deque[float]      # maxlen=300
    hr_ts: deque[float]       # 时间戳
    br_ts: deque[float]
    
    # Welford 在线统计 (均值、方差计算)
    hr_stats: WelfordStats    # count, mean, m2
    br_stats: WelfordStats
    
    # 呼吸暂停检测状态机
    last_br_time: float       # 上次有效呼吸时间
    in_apnea: bool           # 是否处于呼吸暂停
    apnea_start: float       # 暂停开始时间
    apnea_events: list       # 历史事件列表
    
    # 咳嗽检测
    cough_events: list
    prev_br: float
    
    # 打鼾检测
    snore_events: int
    br_amplitude_buf: deque  # BR 振幅变化缓存
    
    # 睡眠状态
    sleep_state: str         # "Awake"/"Light Sleep"/"Deep Sleep"/"REM"
    sleep_onset: float
    
    # 冥想评分
    meditation_score: float
```

#### 3.2.3 WelfordStats 在线统计

```python
class WelfordStats:
    """Welford 在线算法 - 单次遍历计算均值和方差"""
    count: int = 0
    mean: float = 0.0
    m2: float = 0.0          # 二阶中心矩累加器
    
    def update(self, v):
        self.count += 1
        d = v - self.mean
        self.mean += d / self.count
        self.m2 += d * (v - self.mean)
    
    def std(self):
        return sqrt(self.m2 / self.count) if count > 1 else 0.0
```

### 3.3 协议与通信

#### 3.3.1 串口通信协议

| 参数 | 值 | 说明 |
|------|-----|------|
| 波特率 | 115200 | MR60BHA2 默认 |
| 数据位 | 8 | 标准配置 |
| 停止位 | 1 | 标准配置 |
| 校验 | 无 | 标准配置 |
| 超时 | 1s | 非阻塞读取 |

#### 3.3.2 ESPHome 日志解析协议

MR60BHA2 通过 ESPHome 输出结构化日志，使用正则表达式提取：

```python
# 心率提取
RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.IGNORECASE)

# 呼吸率提取  
RE_BR = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.IGNORECASE)

# 存在检测
RE_PRES = re.compile(r"'Person Information'.*?state\s+(ON|OFF)", re.IGNORECASE)

# 距离测量
RE_DIST = re.compile(r"'Distance to detection object'.*?(\d+\.?\d*)\s*cm", re.IGNORECASE)

# ANSI 转义码清除 (用于清理终端颜色代码)
RE_ANSI = re.compile(r"\x1b\[[0-9;]*m")
```

**典型输入样本**:
```
[D][sensor:093]: 'Real-time heart rate': Sending state 72.00000 bpm
[D][sensor:093]: 'Real-time respiratory rate': Sending state 16.00000
[D][binary_sensor:036]: 'Person Information': Sending state ON
[D][sensor:093]: 'Distance to detection object': Sending state 85.00000 cm
```

### 3.4 核心算法实现

#### 3.4.1 SDNN 计算 (时域 HRV)

```python
def _compute_sdnn(self, hrs: list) -> float:
    """
    SDNN: Standard Deviation of NN intervals (正常心跳间期标准差)
    由于 mmWave 提供的是 HR 而非 R-R 间期，需要转换:
    RR_i (ms) = 60 / HR_i (bpm) * 1000
    """
    rr_intervals = [60.0 / hr * 1000.0 for hr in hrs if hr > 0]
    
    if HAS_NUMPY:
        return float(np.std(rr_intervals))
    else:
        mean = sum(rr_intervals) / len(rr_intervals)
        variance = sum((x - mean) ** 2 for x in rr_intervals) / len(rr_intervals)
        return math.sqrt(variance)
```

#### 3.4.2 LF/HF 比值计算 (频域 HRV)

```python
def _compute_lf_hf_ratio(self, hrs: list) -> float:
    """
    LF (0.04-0.15 Hz): 交感神经 + 副交感神经活动
    HF (0.15-0.4 Hz):  副交感神经活动
    LF/HF > 2: 交感神经过度兴奋 (压力、高血压)
    LF/HF < 1: 副交感神经主导 (放松、低血压)
    """
    arr = np.array(hrs, dtype=float)
    detrended = arr - np.mean(arr)
    
    # FFT 功率谱密度
    fft = np.fft.rfft(detrended)
    psd = np.abs(fft) ** 2 / len(detrended)
    freqs = np.fft.rfftfreq(len(detrended), d=1.0)  # 假设 1Hz 采样
    
    # 频带功率积分
    lf_mask = (freqs >= 0.04) & (freqs < 0.15)
    hf_mask = (freqs >= 0.15) & (freqs < 0.4)
    lf_power = np.sum(psd[lf_mask])
    hf_power = np.sum(psd[hf_mask])
    
    ratio = lf_power / max(hf_power, 0.001)
    return min(max(ratio, 0.1), 10.0)  # 限幅到生理合理范围
```

#### 3.4.3 血压估算模型

```python
def estimate(self) -> dict:
    recent = self._get_recent(self.window_sec)
    mean_hr = sum(recent) / len(recent)
    sdnn = self._compute_sdnn(recent)
    lf_hf = self._compute_lf_hf_ratio(recent)
    
    # 线性模型: 基线 + HR贡献 + HRV贡献 + 交感/副交感平衡贡献 + 校准偏移
    hr_delta = mean_hr - self.BASE_HR
    
    sys = (self.BASE_SYS
           + self.HR_COEFF_SYS * hr_delta
           + self.SDNN_COEFF_SYS * (sdnn - 50.0) / 50.0  # 归一化
           + self.LFHF_COEFF_SYS * (lf_hf - 1.5)         # 相对于平衡态
           + self.cal_offset_sys)
    
    dia = (self.BASE_DIA
           + self.HR_COEFF_DIA * hr_delta
           + self.SDNN_COEFF_DIA * (sdnn - 50.0) / 50.0
           + self.LFHF_COEFF_DIA * (lf_hf - 1.5)
           + self.cal_offset_dia)
    
    # 生理限幅
    sys = max(80, min(200, sys))
    dia = max(50, min(130, dia))
    if dia >= sys:
        dia = sys - 20
```

#### 3.4.4 呼吸暂停检测算法

```python
def feed(self, hr=0.0, br=0.0, ...):
    if br > 0:
        self.last_br_time = now
        # 结束呼吸暂停
        if self.in_apnea:
            duration = now - self.apnea_start
            self.apnea_events.append(duration)
            self.in_apnea = False
    else:
        # 检测呼吸暂停: BR=0 持续 >10s
        gap = now - self.last_br_time
        if gap >= 10 and not self.in_apnea and self.br_stats.count > 5:
            self.in_apnea = True
            self.apnea_start = self.last_br_time
```

#### 3.4.5 咳嗽检测算法

```python
# 咳嗽: 呼吸率突然升高 >2.5倍基线
if self.prev_br > 0 and br > self.prev_br * 2.5 and self.br_stats.count > 10:
    self.cough_events.append(now)
    self.events.append((now, "Cough detected"))
```

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 行数 | 核心类/函数 | 职责 |
|------|------|-------------|------|
| `bp_estimator.py` | 376 | `BPEstimator` | 血压估算主类 |
| | | `bp_category()` | AHA 血压分级 |
| | | `main()` | CLI 入口、串口读取、实时显示 |
| `vitals_suite.py` | 391 | `VitalsSuite` | 10项生命体征检测主类 |
| | | `WelfordStats` | 在线统计计算 |
| | | `main()` | CLI 入口、融合显示 |

### 4.2 调用方 (上游依赖)

| 调用方 | 路径 | 引用方式 | 用途 |
|--------|------|----------|------|
| ruview_live.py | `examples/ruview_live.py` | 内嵌 BPEstimator 类 | 融合 CSI + mmWave 的主仪表板 |
| mmwave_fusion_bridge.py | `scripts/mmwave_fusion_bridge.py` | 独立运行 | ADR-063 传感器融合桥接 |
| apnea_screener.py | `examples/sleep/apnea_screener.py` | 独立运行 | 睡眠呼吸暂停筛查 |
| hrv_stress_monitor.py | `examples/stress/hrv_stress_monitor.py` | 独立运行 | 实时压力监测 |
| room_monitor.py | `examples/environment/room_monitor.py` | 独立运行 | 房间环境综合监测 |

### 4.3 被调用方 (下游依赖)

| 被调用模块 | 类型 | 用途 |
|------------|------|------|
| `serial` | PyPI | 串口通信 |
| `numpy` | PyPI | FFT 频谱分析、快速统计计算 |
| `collections.deque` | 标准库 | 滑动窗口缓存 |
| `math` | 标准库 | 数学运算 |
| `re` | 标准库 | ESPHome 日志解析 |

### 4.4 硬件依赖

| 硬件 | 协议 | 输出格式 |
|------|------|----------|
| ESP32-C6 + MR60BHA2 | UART 115200 | ESPHome 日志格式 |
| Seeed MR60BHA2 | 60 GHz FMCW | 原始雷达数据 (固件处理) |

### 4.5 关键代码引用链

```
examples/medical/bp_estimator.py
    ├── 正则解析: RE_HR, RE_BR, RE_ANSI
    ├── BPEstimator.add_hr() ──► hr_history deque
    ├── BPEstimator.estimate() ──► _compute_sdnn()
    │                              └── _compute_lf_hf_ratio() (需 numpy)
    └── main() ──► serial.Serial() ──► 实时显示循环

examples/medical/vitals_suite.py
    ├── WelfordStats ──► 在线均值/方差
    ├── VitalsSuite.feed() ──► _classify_sleep()
    │                          ├── activity_state()
    │                          ├── hrv()
    │                          ├── bp()
    │                          └── stress()
    └── main() ──► 多线程串口读取
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

```
pyserial >= 3.0      # 串口通信
numpy >= 1.20        # FFT 频谱分析 (可选但推荐)
```

### 5.2 固件依赖

| 固件模块 | 路径 | 职责 |
|----------|------|------|
| mmwave_sensor.c | `firmware/esp32-csi-node/main/mmwave_sensor.c` | MR60BHA2 UART 驱动 |
| mmwave_sensor.h | `firmware/esp32-csi-node/main/mmwave_sensor.h` | 传感器状态定义 |

**固件协议详情** (MR60BHA2):
```c
// Seeed mmWave 协议帧格式
// [0]    SOF = 0x01
// [1-2]  Frame ID (uint16 BE)
// [3-4]  Data Length (uint16 BE)
// [5-6]  Frame Type (uint16 BE)
// [7]    Header Checksum = ~XOR(bytes 0..6)
// [8..N] Payload
// [N+1]  Data Checksum

// Frame types
#define MR60_TYPE_BREATHING     0x0A14
#define MR60_TYPE_HEARTRATE     0x0A15
#define MR60_TYPE_DISTANCE      0x0A16
#define MR60_TYPE_PRESENCE      0x0F09
```

### 5.3 ADR 架构依赖

| ADR | 标题 | 关联点 |
|-----|------|--------|
| ADR-063 | mmWave Sensor Fusion | 核心架构设计文档 |
| ADR-042 | Coherent Human Channel Imaging | 信号相干性理论基础 |
| ADR-029 | RuvSense Multistatic | 多静态传感集成 |

### 5.4 数据流向

```
┌─────────────────┐     UART      ┌─────────────────┐
│  MR60BHA2       │──────────────►│  ESP32-C6       │
│  60 GHz Radar   │   115200 baud │  ESPHome        │
└─────────────────┘               └────────┬────────┘
                                           │ USB
                                           ▼
┌─────────────────┐               ┌─────────────────┐
│  Python Script  │◄──────────────│  Host PC        │
│  (medical/)     │  串口读取      │  (Windows/Linux)│
└────────┬────────┘               └─────────────────┘
         │
         ▼
┌─────────────────┐
│  分析输出        │
│  - 血压估算      │
│  - 睡眠阶段      │
│  - 呼吸暂停事件  │
└─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险等级 | 描述 | 影响 | 缓解措施 |
|----------|------|------|----------|
| **高** | **非医疗器械声明** | 法律风险、用户误用 | 所有输出强制显示 "NOT A MEDICAL DEVICE" |
| **高** | 未校准准确度 ±15-20 mmHg | 临床决策错误 | 强制建议校准、显示置信度 |
| **中** | numpy 可选依赖 | LF/HF 计算降级 | 降级为默认值 1.5 |
| **中** | 单点测量无交叉验证 | 运动伪影敏感 | 建议静止测量、显示状态提示 |
| **低** | 硬编码 COM4 端口 | 跨平台兼容性问题 | 提供 --port 参数 |

### 6.2 边界条件

| 边界 | 限制 | 处理方式 |
|------|------|----------|
| 心率范围 | 30-220 bpm | 超出范围丢弃 |
| 血压限幅 | SBP: 80-200, DBP: 50-130 | 强制 clamp |
| 数据窗口 | 默认 60s, 最大 300 样本 | deque maxlen |
| 呼吸暂停阈值 | >10s | 可配置常量 |
| FFT 要求 | 最少 20 个样本 | 不足时返回默认值 1.5 |

### 6.3 准确度边界

| 条件 | 准确度 | 说明 |
|------|--------|------|
| 未校准 + 静止 | ±15-20 mmHg | 仅适合趋势追踪 |
| 校准后 + 静止 | ±8-12 mmHg | 可接受的健康监测 |
| 运动中 | 不可靠 | 明确拒绝 |
| 校准后 + 60s+ 数据 | 最佳 | 推荐配置 |

### 6.4 改进建议

#### 6.4.1 算法改进

| 优先级 | 建议 | 预期收益 |
|--------|------|----------|
| P1 | 实现真正的 PTT (脉搏传导时间) 测量 | 准确度提升至 ±5-8 mmHg |
| P1 | 添加个人基线学习 (7天历史) | 个体化趋势更准确 |
| P2 | 集成加速度计数据进行运动伪影剔除 | 运动中可用性 |
| P2 | 添加 ECG 参考信号校准模式 | 实验室级准确度 |
| P3 | 实现深度学习方法 (如 LSTM) | 非线性关系建模 |

#### 6.4.2 工程改进

| 优先级 | 建议 | 技术方案 |
|--------|------|----------|
| P1 | 添加单元测试 | pytest + 模拟串口数据 |
| P1 | 配置文件支持 | YAML/JSON 配置校准参数 |
| P2 | 数据持久化 | SQLite/CSV 历史记录 |
| P2 | Web 可视化 | Flask/FastAPI + 实时图表 |
| P3 | 多传感器融合 | 与 CSI 数据联合 Kalman 滤波 |

#### 6.4.3 安全改进

| 优先级 | 建议 | 原因 |
|--------|------|------|
| P0 | 添加数据加密传输 | 健康数据隐私合规 |
| P1 | 访问控制 | 多用户场景权限管理 |
| P1 | 审计日志 | 医疗级应用追溯要求 |

### 6.5 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★☆ | 清晰的注释和文档字符串 |
| 可维护性 | ★★★☆☆ | 缺乏单元测试、配置硬编码 |
| 性能 | ★★★★☆ | 滑动窗口 O(1) 更新、FFT 按需计算 |
| 健壮性 | ★★★☆☆ | 异常处理基本但不够全面 |
| 可扩展性 | ★★★☆☆ | 类结构清晰但缺乏插件机制 |

---

## 7. 附录

### 7.1 医学参考

- Mukkamala et al., "Toward Ubiquitous Blood Pressure Monitoring via Pulse Transit Time", IEEE TBME 2015
- Ding et al., "Continuous Cuffless Blood Pressure Estimation Using Pulse Transit Time and Photoplethysmogram", EMBC 2016
- AHA Blood Pressure Guidelines (2017)

### 7.2 相关文件索引

```
/home/sansha/Github/RuView/
├── examples/medical/
│   ├── bp_estimator.py          # 血压估算 (376 lines)
│   ├── vitals_suite.py          # 生命体征套件 (391 lines)
│   └── README.md                # 使用文档
├── examples/
│   ├── ruview_live.py           # 融合主仪表板 (调用方)
│   ├── sleep/apnea_screener.py  # 睡眠呼吸暂停筛查
│   ├── stress/hrv_stress_monitor.py  # 压力监测
│   └── environment/room_monitor.py   # 房间环境监测
├── scripts/
│   └── mmwave_fusion_bridge.py  # ADR-063 融合桥
├── firmware/esp32-csi-node/main/
│   ├── mmwave_sensor.c          # 固件驱动 (571 lines)
│   └── mmwave_sensor.h          # 传感器接口定义
└── docs/adr/
    └── ADR-063-mmwave-sensor-fusion.md  # 架构设计文档
```

### 7.3 术语表

| 术语 | 全称 | 说明 |
|------|------|------|
| HRV | Heart Rate Variability | 心率变异性 |
| SDNN | Standard Deviation of NN intervals | 正常心跳间期标准差 |
| RMSSD | Root Mean Square of Successive Differences | 相邻 RR 间期差值的均方根 |
| pNN50 | Percentage of NN50 | RR 间期差 >50ms 的百分比 |
| LF/HF | Low Frequency / High Frequency | 心率频谱的低频/高频功率比 |
| PTT | Pulse Transit Time | 脉搏传导时间 |
| SBP/DBP | Systolic/Diastolic Blood Pressure | 收缩压/舒张压 |
| AHI | Apnea-Hypopnea Index | 呼吸暂停低通气指数 |
| mmWave | Millimeter Wave | 毫米波 (本例为 60 GHz) |
| CSI | Channel State Information | 信道状态信息 (WiFi) |

---

*文档结束*
