# vitals_suite.py 深度研究文档

## 场景与职责

`vitals_suite.py` 是 RuView 平台医疗感知模块的**多功能综合示例**，实现**基于单毫米波雷达的10合1生命体征监测**。该模块通过解析 Seeed MR60BHA2 60GHz 毫米波传感器数据，同时提供心率、呼吸率、血压估计、HRV压力分析、睡眠分期、呼吸暂停检测、咳嗽检测、打鼾检测、活动状态识别和冥想质量评分等10项功能。

**核心职责：**
1. **连续监测**: 实时心率和呼吸率监测
2. **血压估计**: 基于HRV的收缩压/舒张压估算
3. **压力分析**: 通过SDNN、RMSSD、pNN50等指标评估压力水平
4. **睡眠监测**: 睡眠分期分类（清醒/浅睡/深睡/REM）
5. **呼吸事件检测**: 呼吸暂停、咳嗽、打鼾检测
6. **活动识别**: 识别休息/活动/运动状态
7. **冥想辅助**: 基于呼吸规律性和HRV的冥想质量评分
8. **事件记录**: 记录并显示重要生理事件

**设计理念：** 单一传感器($15成本)提供临床级多维度健康监测，展示 RuView 平台传感器融合和边缘计算能力。

---

## 功能点目的

### 1. 10合1生命体征监测
从单一毫米波雷达提取最大价值，覆盖：
- **基础体征**: 心率(HR)、呼吸率(BR)、血压(BP)
- **自主神经分析**: HRV指标(SDNN/RMSSD/pNN50)、压力等级
- **睡眠医学**: 睡眠分期、呼吸暂停指数(AHI)
- **呼吸事件**: 咳嗽、打鼾检测
- **行为识别**: 活动状态、冥想质量

### 2. 实时健康事件检测
- **呼吸暂停**: 检测 >10秒无呼吸事件，计算 AHI(呼吸暂停低通气指数)
- **咳嗽**: 识别呼吸率突然升高(>2.5倍基线)
- **打鼾**: 检测周期性高幅度呼吸振荡

### 3. 睡眠医学筛查
基于心率变异性(HRV)和呼吸率变异性进行睡眠分期：
- **深睡**: 低HR + 低BR + 低变异性
- **REM**: 高HRV + 中等BR
- **浅睡**: 中等HR + 低BR
- **清醒**: 高HR 或 高BR

### 4. 冥想与压力管理
- **压力评估**: 基于SDNN的5级压力分类
- **冥想评分**: 综合呼吸规律性(40%)、心率降低(30%)、HRV提升(30%)

---

## 具体技术实现

### 关键流程

#### 1. 主数据采集循环
```python
# 主循环 (lines 305-344)
while time.time() - start < args.duration:
    line = ser.readline().decode("utf-8", errors="replace")
    clean = RE_ANSI.sub("", line)
    
    # 多模式数据解析
    hr, br, pres, dist = 0.0, 0.0, suite.presence, suite.distance
    m = RE_HR.search(clean)
    if m: hr = float(m.group(1))
    m = RE_BR.search(clean)
    if m: br = float(m.group(1))
    m = RE_PRES.search(clean)
    if m: pres = m.group(1) == "ON"
    m = RE_DIST.search(clean)
    if m: dist = float(m.group(1))
    
    if hr > 0 or br > 0:
        suite.feed(hr=hr, br=br, presence=pres, distance=dist)
```

#### 2. 数据馈送与事件检测流程
```python
def feed(self, hr=0.0, br=0.0, presence=False, distance=0.0):
    # 1. 更新原始缓冲区
    if hr > 0:
        self.hr_buf.append(hr)
        self.hr_ts.append(now)
        self.hr_stats.update(hr)
    
    if br > 0:
        self.br_buf.append(br)
        self.br_ts.append(now)
        self.br_stats.update(br)
        self.last_br_time = now
        
        # 2. 咳嗽检测: BR突然升高 > 2.5倍
        if self.prev_br > 0 and br > self.prev_br * 2.5:
            self.cough_events.append(now)
            self.events.append((now, "Cough detected"))
        
        # 3. 记录呼吸幅度(用于打鼾检测)
        if len(self.br_buf) >= 2:
            amp = abs(br - list(self.br_buf)[-2])
            self.br_amplitude_buf.append(amp)
        
        self.prev_br = br
        
        # 4. 结束呼吸暂停事件
        if self.in_apnea:
            duration = now - self.apnea_start
            self.apnea_events.append(duration)
            self.events.append((now, f"Apnea ended ({duration:.0f}s)"))
            self.in_apnea = False
    else:
        # 5. 呼吸暂停检测: BR=0持续>10秒
        gap = now - self.last_br_time
        if gap >= 10 and not self.in_apnea and self.br_stats.count > 5:
            self.in_apnea = True
            self.apnea_start = self.last_br_time
            self.events.append((now, f"APNEA started (no breath for {gap:.0f}s)"))
    
    # 6. 睡眠分期分类
    self._classify_sleep()
    
    # 7. 冥想评分计算
    self._compute_meditation()
    
    # 8. 打鼾检测
    if len(self.br_amplitude_buf) >= 10:
        amps = list(self.br_amplitude_buf)
        mean_amp = sum(amps) / len(amps)
        if mean_amp > 3.0 and self.sleep_state != "Awake":
            self.snore_events += 1
```

#### 3. 睡眠分期算法
```python
def _classify_sleep(self):
    """基于BR变异性+HR模式的睡眠分期"""
    recent_hr = hrs[-10:]  # 最近10个样本
    recent_br = brs[-10:]
    mean_hr = sum(recent_hr) / len(recent_hr)
    mean_br = sum(recent_br) / len(recent_br)
    
    # 计算变异性
    hr_std = math.sqrt(sum((h - mean_hr) ** 2 for h in recent_hr) / len(recent_hr))
    br_std = math.sqrt(sum((b - mean_br) ** 2 for b in recent_br) / len(recent_br))
    
    # 活动检查
    if mean_hr > 100 or mean_br > 25:
        self.sleep_state = "Awake"
        return
    
    # 深睡: 低HR + 低BR + 低变异性
    if mean_hr < 60 and mean_br < 14 and hr_std < 3 and br_std < 1:
        self.sleep_state = "Deep Sleep"
    # REM: 高HRV + 高BR变异性 + 中等BR
    elif hr_std > 5 and br_std > 2 and mean_br < 20:
        self.sleep_state = "REM"
    # 浅睡: 低-中等HR + 低BR
    elif mean_hr < 75 and mean_br < 20:
        self.sleep_state = "Light Sleep"
    else:
        self.sleep_state = "Awake"
```

#### 4. 冥想评分算法
```python
def _compute_meditation(self):
    """冥想质量 = 呼吸规律性(40%) + 心率降低(30%) + HRV提升(30%)"""
    br_recent = brs[-15:]
    hr_recent = hrs[-15:]
    
    # 1. 呼吸规律性评分 (CV < 0.05 = 完美)
    br_mean = sum(br_recent) / len(br_recent)
    br_std = math.sqrt(sum((b - br_mean) ** 2 for b in br_recent) / len(br_recent))
    br_cv = br_std / br_mean if br_mean > 0 else 1.0
    br_score = max(0, min(1, 1.0 - br_cv * 5))
    
    # 2. 心率降低评分 (60bpm=1.0, 90bpm=0.0)
    mean_hr = sum(hr_recent) / len(hr_recent)
    hr_score = max(0, min(1, (90 - mean_hr) / 30))
    
    # 3. HRV评分 (SDNN 100ms = 完美)
    rr = [60000 / h for h in hr_recent if h > 0]
    if len(rr) >= 5:
        rr_mean = sum(rr) / len(rr)
        sdnn = math.sqrt(sum((r - rr_mean) ** 2 for r in rr) / len(rr))
        hrv_score = max(0, min(1, sdnn / 100))
    else:
        hrv_score = 0.0
    
    # 加权综合 (0-100分)
    self.meditation_score = (br_score * 0.4 + hr_score * 0.3 + hrv_score * 0.3) * 100
```

#### 5. HRV 计算 (时域分析)
```python
def hrv(self):
    """计算时域HRV指标: SDNN, RMSSD, pNN50"""
    rr = [60000 / h for h in hrs if h > 0]  # RR间期(ms)
    mean = sum(rr) / len(rr)
    
    # SDNN: 所有RR间期的标准差
    sdnn = math.sqrt(sum((r - mean) ** 2 for r in rr) / len(rr))
    
    # RMSSD: 相邻RR间期差值的均方根
    diffs = [abs(rr[i + 1] - rr[i]) for i in range(len(rr) - 1)]
    rmssd = math.sqrt(sum(d ** 2 for d in diffs) / len(diffs)) if diffs else 0
    
    # pNN50: 相邻RR间期差值>50ms的比例
    pnn50 = sum(1 for d in diffs if d > 50) / len(diffs) * 100 if diffs else 0
    
    return {"sdnn": sdnn, "rmssd": rmssd, "pnn50": pnn50}
```

#### 6. 血压估计 (简化模型)
```python
def bp(self):
    """基于HR和SDNN的简化血压估计"""
    mean_hr = sum(hrs) / len(hrs)
    hrv = self.hrv()
    delta = mean_hr - 72  # 相对于基线72bpm的变化
    
    # 线性模型
    sbp = round(max(80, min(200, 120 + 0.5 * delta - 0.8 * (hrv["sdnn"] - 50) / 50)))
    dbp = round(max(50, min(130, 80 + 0.3 * delta - 0.5 * (hrv["sdnn"] - 50) / 50)))
    return sbp, dbp
```

### 数据结构

#### 1. VitalsSuite 类核心属性
```python
class VitalsSuite:
    # 原始数据缓冲区 (最大300样本，约5分钟@1Hz)
    hr_buf: deque(maxlen=300)      # 心率值
    br_buf: deque(maxlen=300)      # 呼吸率值
    hr_ts: deque(maxlen=300)       # 心率时间戳
    br_ts: deque(maxlen=300)       # 呼吸率时间戳
    
    # Welford在线统计器
    hr_stats: WelfordStats         # 心率统计(均值、方差)
    br_stats: WelfordStats         # 呼吸率统计
    
    # 传感器状态
    distance: float                # 检测距离(cm)
    presence: bool                 # 存在检测状态
    frames: int                    # 总帧数
    
    # 呼吸暂停检测
    last_br_time: float            # 上次呼吸时间
    last_nonzero_br: float         # 上次非零呼吸率
    apnea_events: list             # 呼吸暂停事件列表
    in_apnea: bool                 # 是否处于呼吸暂停状态
    apnea_start: float             # 呼吸暂停开始时间
    
    # 咳嗽检测
    cough_events: list             # 咳嗽事件列表
    prev_br: float                 # 上次呼吸率(用于突变检测)
    
    # 打鼾检测
    snore_events: int              # 打鼾事件计数
    br_amplitude_buf: deque(maxlen=30)  # 呼吸幅度缓冲区
    
    # 睡眠与冥想
    sleep_state: str               # 当前睡眠状态
    sleep_onset: float             # 入睡时间
    meditation_score: float        # 冥想评分(0-100)
    
    # 事件日志
    events: deque(maxlen=50)       # 最近50条事件
```

#### 2. WelfordStats 在线统计器
```python
class WelfordStats:
    """Welford算法实现单遍在线均值和方差计算"""
    count: int      # 样本数
    mean: float     # 均值
    m2: float       # 平方差之和
    
    def update(self, v):
        self.count += 1
        d = v - self.mean
        self.mean += d / self.count
        self.m2 += d * (v - self.mean)
    
    def std(self):
        return math.sqrt(self.m2 / self.count) if self.count > 1 else 0.0
    
    def cv(self):
        return self.std() / self.mean if self.mean > 0 else 0.0
```

#### 3. 睡眠分期决策矩阵

| 状态 | HR条件 | BR条件 | HRV条件 | BR变异性 |
|------|--------|--------|---------|----------|
| Deep Sleep | < 60 | < 14 | - | < 1 |
| REM | - | < 20 | > 5 | > 2 |
| Light Sleep | < 75 | < 20 | - | - |
| Awake | > 100 | > 25 | - | - |

#### 4. 压力等级分类
```python
def stress(self):
    s = hrv["sdnn"]
    if s < 30: return "HIGH"      # 高度压力
    if s < 50: return "Moderate"  # 中度压力
    if s < 80: return "Mild"      # 轻度压力
    if s < 100: return "Relaxed"  # 放松
    return "Calm"                 # 平静
```

### 协议与命令

#### 1. 串口通信协议
- **端口**: 可配置 (默认 COM4)
- **波特率**: 115200 bps
- **数据格式**: ESPHome MR60BHA2 日志格式

#### 2. 数据解析正则表达式
```python
RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.I)
RE_BR = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.I)
RE_PRES = re.compile(r"'Person Information'.*?state\s+(ON|OFF)", re.I)
RE_DIST = re.compile(r"'Distance to detection object'.*?(\d+\.?\d*)\s*cm", re.I)
RE_ANSI = re.compile(r"\x1b\[[0-9;]*m")  # 清理ANSI颜色码
```

#### 3. 命令行接口
```bash
# 基础使用
python vitals_suite.py --port COM4 --duration 120

# 参数说明
--port: 串口设备 (默认 COM4)
--baud: 波特率 (默认 115200)
--duration: 监测持续时间，秒 (默认 120)
```

#### 4. 输出格式
```
   s   HR  BR     BP   Stress  SDNN   Sleep      Activity Medit Apnea Cough Snore
--------------------------------------------------------------------------------
   5s   64  15 117/78  Relaxed    88   Awake      Resting    45     0     0     0
  10s   65  15 117/78  Relaxed    92   Awake      Resting    48     0     0     0
       >> Entered light sleep
  15s   62  14 116/77  Relaxed    95 Light Sleep  Resting    52     0     0     1
```

---

## 关键代码路径与文件引用

### 文件内关键函数/类

| 行号 | 名称 | 功能 |
|------|------|------|
| 42 | `class WelfordStats` | 在线均值/方差计算器 |
| 61 | `class VitalsSuite` | 主类，10合1生命体征监测 |
| 101 | `feed()` | 数据输入和事件检测主入口 |
| 158 | `_classify_sleep()` | 睡眠分期算法 |
| 199 | `_compute_meditation()` | 冥想评分算法 |
| 230 | `activity_state()` | 活动状态识别 |
| 244 | `hrv()` | HRV时域分析 |
| 258 | `bp()` | 血压估计 |
| 271 | `stress()` | 压力等级分类 |
| 282 | `main()` | CLI入口 |

### 外部依赖

| 依赖 | 用途 | 是否必需 |
|------|------|----------|
| `pyserial` | 串口通信 | 是 |
| `numpy` | 可选增强 | 否 (代码中有HAS_NP检查但未使用) |
| `argparse` | 命令行参数 | 是 (标准库) |
| `collections` | 循环缓冲区 | 是 (标准库) |
| `math` | 数学运算 | 是 (标准库) |
| `re` | 正则解析 | 是 (标准库) |

### 相关文件引用

- **硬件固件**: ESP32-C6 + Seeed MR60BHA2 60GHz 毫米波雷达
- **相关示例**:
  - `examples/medical/bp_estimator.py` - 专注血压估计的简化版
  - `examples/sleep/apnea_screener.py` - 专注睡眠呼吸暂停检测
  - `examples/stress/hrv_stress_monitor.py` - 专注HRV压力分析
  - `examples/ruview_live.py` - 统一仪表板
- **文档**: `examples/medical/README.md`

---

## 依赖与外部交互

### 硬件依赖

#### 1. Seeed MR60BHA2 60GHz 毫米波雷达
- **技术**: FMCW (调频连续波) 雷达
- **检测能力**: 
  - 心率: 通过检测心跳引起的胸壁微位移(0.01-0.1mm)
  - 呼吸率: 检测呼吸引起的胸壁位移(0.1-1.0mm)
  - 存在检测: 人体存在状态(ON/OFF)
  - 距离测量: 检测目标距离(cm)
- **接口**: UART 串口输出

#### 2. ESP32-C6 微控制器
- 运行 ESPHome 固件，输出结构化日志
- 日志格式示例:
  ```
  [D][sensor:094]: 'Real-time heart rate': Sending state 72.00000 bpm
  [D][sensor:094]: 'Real-time respiratory rate': Sending state 15.00000
  [D][sensor:094]: 'Person Information': Sending state ON
  [D][sensor:094]: 'Distance to detection object': Sending state 65.00000 cm
  ```

### 软件依赖

```python
# 必需依赖
import serial        # pyserial >= 3.0
import argparse      # Python 标准库
import collections   # Python 标准库 (deque)
import math          # Python 标准库
import re            # Python 标准库
import sys, time     # Python 标准库

# 可选依赖 (代码中有检查但未实际使用)
import numpy as np   # 预留扩展
```

### 数据流交互

```
┌─────────────────┐     UART      ┌──────────────┐
│ MR60BHA2 雷达   │ ─────────────→│ ESP32-C6     │
│ (60GHz FMCW)    │  雷达信号     │ (ESPHome固件) │
└─────────────────┘               └──────┬───────┘
                                         │ USB串口
                                         ↓
                              ┌─────────────────────┐
                              │ vitals_suite.py     │
                              │ ├─ 解析HR/BR/存在/距离│
                              │ ├─ 睡眠分期          │
                              │ ├─ 呼吸事件检测      │
                              │ ├─ HRV分析          │
                              │ ├─ 血压估计          │
                              │ └─ 冥想评分          │
                              └─────────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 睡眠分期精度
- **风险**: 仅基于HR/BR变异性，无脑电(EEG)或眼动(E OG)数据
- **影响**: 睡眠分期准确率远低于多导睡眠监测(PSG)
- **缓解**: 明确标注为筛查工具，非诊断设备

#### 2. 呼吸暂停检测局限
- **风险**: 仅检测完全无呼吸事件(>10秒)，无法检测低通气
- **影响**: 可能漏诊部分睡眠呼吸暂停病例
- **缓解**: 结合血氧监测可提高检出率

#### 3. 咳嗽/打鼾检测假阳性
- **风险**: 体动、说话可能被误判为咳嗽
- **影响**: 事件计数可能不准确
- **缓解**: 增加更多特征(如音频验证)可提高准确性

#### 4. 血压估计简化
- **风险**: 相比 `bp_estimator.py`，缺少 LF/HF 频谱分析
- **影响**: 血压估计精度可能较低
- **缓解**: 如需精确血压追踪，建议使用 `bp_estimator.py`

#### 5. 冥想评分主观性
- **风险**: 评分权重(40%/30%/30%)基于经验设定，未经验证
- **影响**: 可能不符合所有冥想流派的标准
- **缓解**: 提供可配置权重选项

### 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| HR/BR ≤ 0 | 不存入缓冲区 | line 107, 112 |
| 缓冲区 < 5 | HRV返回零值 | line 246-250 |
| 缓冲区 < 10 | 睡眠状态设为清醒 | line 163-165 |
| 缓冲区 < 15 | 冥想评分为0 | line 203-205 |
| 呼吸暂停 < 10s | 不触发事件 | line 140 |
| 咳嗽检测 | 需BR统计>10样本 | line 120 |
| 打鼾检测 | 需睡眠状态非清醒 | line 155 |

### 改进建议

#### 1. 算法优化
- **多模态融合**: 结合 WiFi CSI 数据，提高存在检测和动作识别精度
- **机器学习**: 用预训练模型替代规则-based睡眠分期
- **自适应阈值**: 根据用户历史数据自适应调整各项阈值

#### 2. 功能扩展
- **数据导出**: 支持 CSV/JSON/EDF 格式导出，兼容睡眠分析软件
- **长期趋势**: 添加数据库持久化，支持周/月趋势分析
- **实时绘图**: 集成 matplotlib 或 Web 界面实时显示波形
- **告警机制**: 异常事件(如呼吸暂停)时发出声音/推送通知

#### 3. 工程改进
- **异步架构**: 使用 asyncio 实现非阻塞数据采集和处理
- **模块化设计**: 将各功能(睡眠、HRV、冥想)拆分为独立模块
- **配置系统**: 支持 YAML/JSON 配置文件
- **单元测试**: 添加模拟数据测试，确保各算法正确性
- **类型注解**: 完善类型提示，提高代码可维护性

#### 4. 医学合规
- **FDA/CE 认证**: 如用于商业医疗产品，需进行临床验证
- **数据隐私**: 健康数据加密存储，符合 HIPAA/GDPR
- **使用协议**: 明确用户协议，强调非诊断用途

### 性能考虑

- **内存使用**: 双缓冲区各 300 元素 + 统计器，约 20KB
- **CPU 使用**: 纯 Python 计算，无重型数值运算
- **实时性**: 每 5 秒更新一次显示，满足监测需求
- **可扩展性**: 当前架构易于添加新检测功能

---

## 总结

`vitals_suite.py` 是 RuView 平台医疗感知能力的**综合展示示例**，通过单一低成本毫米波雷达($15)实现10项生命体征监测功能。代码设计简洁、功能完整、注释清晰，充分展示了边缘计算在健康监测领域的应用潜力。

**核心亮点：**
1. **功能丰富**: 10合1监测，覆盖心血管、呼吸、睡眠、行为多维度
2. **算法实用**: 基于医学原理的简化算法，适合实时嵌入式应用
3. **事件驱动**: 完善的呼吸事件检测和日志系统
4. **零配置**: 开箱即用，无需复杂设置

**使用建议：**
- 作为健康筛查和趋势追踪工具，非诊断设备
- 适合家庭健康监测、睡眠筛查、冥想辅助等场景
- 如需特定功能的精确测量，建议使用专门示例(如 `bp_estimator.py`)
- 长期监测建议配合数据导出功能进行离线分析
