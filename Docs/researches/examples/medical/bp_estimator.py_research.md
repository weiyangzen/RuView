# bp_estimator.py 深度研究文档

## 场景与职责

`bp_estimator.py` 是 RuView 平台医疗感知模块的核心示例，实现**基于毫米波雷达的无接触式血压估计**。该模块通过解析 Seeed MR60BHA2 60GHz 毫米波传感器的心率数据，结合心率变异性(HRV)分析，估算人体收缩压(Systolic BP)和舒张压(Diastolic BP)。

**核心职责：**
1. 实时采集毫米波雷达串口数据，解析心率和呼吸率
2. 基于心率变异性(HRV)特征推算血压趋势
3. 提供校准机制以提高估计精度
4. 根据 AHA(American Heart Association)标准分类血压等级
5. 输出可视化监控界面和最终统计报告

**重要声明：** 该工具明确标注 **NOT A MEDICAL DEVICE**，仅用于研究、健康趋势追踪和教育目的，未经校准的精度为 ±15-20 mmHg，校准后可达 ±8-12 mmHg。

---

## 功能点目的

### 1. 无接触血压监测
传统血压测量需要袖带充气，而本模块利用 60GHz FMCW 雷达检测**胸壁微位移**（心跳引起的 0.01-0.1mm 位移），实现完全无接触的连续监测。

### 2. HRV-血压关联模型
基于医学研究建立的生理模型：
- **心率(HR)**：心率升高 → 交感神经激活 → 血压升高
- **SDNN**：HRV 降低 → 副交感神经活性降低 → 血压升高
- **LF/HF 比值**：比值升高 → 交感神经主导 → 血压升高

### 3. 校准机制
允许用户输入已知的真实血压读数作为锚点，通过计算模型预测值与实际值的偏移量，提高后续估计精度。

### 4. 血压分级
根据 AHA 标准将血压分为：Normal、Elevated、High BP Stage 1/2、Hypertensive Crisis。

---

## 具体技术实现

### 关键流程

#### 1. 数据采集流程
```
串口读取 → ANSI转义码清理 → 正则匹配心率 → 存入循环缓冲区
```

**核心代码路径：**
```python
# 主循环 (lines 315-343)
while time.time() - start < args.duration:
    line = ser.readline().decode("utf-8", errors="replace")
    clean = RE_ANSI.sub("", line)
    m = RE_HR.search(clean)
    if m:
        hr = float(m.group(1))
        estimator.add_hr(hr)
```

#### 2. 血压估计算法流程
```
获取最近窗口期HR数据 → 计算SDNN → 计算LF/HF比值 → 
应用生理模型 → 生理范围钳制 → 输出估计值
```

**核心算法实现 (lines 186-246)：**
```python
def estimate(self) -> dict:
    recent = self._get_recent(self.window_sec)
    mean_hr = sum(recent) / len(recent)
    sdnn = self._compute_sdnn(recent)
    lf_hf = self._compute_lf_hf_ratio(recent)
    
    # 生理模型计算
    hr_delta = mean_hr - self.BASE_HR
    sys = (self.BASE_SYS
           + self.HR_COEFF_SYS * hr_delta
           + self.SDNN_COEFF_SYS * (sdnn - 50.0) / 50.0
           + self.LFHF_COEFF_SYS * (lf_hf - 1.5)
           + self.cal_offset_sys)
    
    # 生理钳制
    sys = max(80, min(200, sys))
    dia = max(50, min(130, dia))
    if dia >= sys:
        dia = sys - 20
```

#### 3. SDNN 计算流程
```python
def _compute_sdnn(self, hrs: list) -> float:
    # 从 HR 近似计算 RR 间期
    rr_intervals = [60.0 / hr * 1000.0 for hr in hrs if hr > 0]
    # 计算标准差 (支持 numpy 和纯 Python 回退)
    if HAS_NUMPY:
        return float(np.std(rr_intervals))
    else:
        # Welford 算法计算标准差
        mean = sum(rr_intervals) / len(rr_intervals)
        variance = sum((x - mean) ** 2 for x in rr_intervals) / len(rr_intervals)
        return math.sqrt(variance)
```

#### 4. LF/HF 比值计算流程
使用 FFT 进行频谱分析：
```python
def _compute_lf_hf_ratio(self, hrs: list) -> float:
    arr = np.array(hrs, dtype=float)
    detrended = arr - np.mean(arr)
    
    # FFT 频谱分析
    n = len(detrended)
    fft = np.fft.rfft(detrended)
    psd = np.abs(fft) ** 2 / n
    freqs = np.fft.rfftfreq(n, d=1.0)  # 假设 1Hz 采样
    
    # LF 频段: 0.04-0.15 Hz (交感神经+副交感神经)
    lf_mask = (freqs >= 0.04) & (freqs < 0.15)
    lf_power = np.sum(psd[lf_mask])
    
    # HF 频段: 0.15-0.4 Hz (仅副交感神经)
    hf_mask = (freqs >= 0.15) & (freqs < 0.4)
    hf_power = np.sum(psd[hf_mask])
    
    ratio = lf_power / max(hf_power, 0.001)
    return min(max(ratio, 0.1), 10.0)  # 钳制到合理范围
```

### 数据结构

#### 1. BPEstimator 类核心属性
```python
class BPEstimator:
    # 历史数据缓冲区 (最大300个样本，约5分钟@1Hz)
    hr_history: deque(maxlen=300)      # 心率值
    hr_timestamps: deque(maxlen=300)   # 时间戳
    window_sec: int                     # 分析窗口(默认60秒)
    
    # 校准偏移量
    cal_offset_sys: float              # 收缩压校准偏移
    cal_offset_dia: float              # 舒张压校准偏移
```

#### 2. 模型系数常量
```python
# 人群平均模型系数 (基于 Mukkamala et al. IEEE TBME 2015)
HR_COEFF_SYS = 0.5       # 心率每增加1bpm，收缩压增加0.5mmHg
HR_COEFF_DIA = 0.3       # 心率每增加1bpm，舒张压增加0.3mmHg
SDNN_COEFF_SYS = -0.8    # SDNN增加 → 血压降低(副交感神经)
SDNN_COEFF_DIA = -0.5
LFHF_COEFF_SYS = 3.0     # LF/HF增加 → 血压升高(交感神经)
LFHF_COEFF_DIA = 2.0

# 人群基线值
BASE_SYS = 120.0         # 平均收缩压
BASE_DIA = 80.0          # 平均舒张压
BASE_HR = 72.0           # 平均静息心率
```

#### 3. 估计结果字典
```python
{
    "systolic": int,      # 收缩压估计值 (mmHg)
    "diastolic": int,     # 舒张压估计值 (mmHg)
    "mean_hr": float,     # 平均心率 (bpm)
    "sdnn": float,        # RR间期标准差 (ms)
    "lf_hf": float,       # 低频/高频比值
    "confidence": int,    # 置信度 (0-100)
    "n_samples": int,     # 样本数量
    "status": str,        # 状态描述
}
```

### 协议与命令

#### 1. 串口通信协议
- **端口**: 可配置 (默认 COM4)
- **波特率**: 115200 bps
- **数据格式**: ESPHome MR60BHA2 日志格式

#### 2. 数据解析正则表达式
```python
RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.IGNORECASE)
RE_BR = re.compile(r"'Real-time respiratory rate'.*?(\d+\.?\d*)", re.IGNORECASE)
RE_ANSI = re.compile(r"\x1b\[[0-9;]*m")  # 清理ANSI颜色码
```

#### 3. 命令行接口
```bash
# 基础使用
python bp_estimator.py --port COM4

# 带校准的使用
python bp_estimator.py --port COM4 \
    --cal-systolic 120 --cal-diastolic 80 --cal-hr 72

# 参数说明
--port: 串口设备 (默认 COM4)
--baud: 波特率 (默认 115200)
--window: 分析窗口秒数 (默认 60)
--cal-systolic: 校准收缩压
--cal-diastolic: 校准舒张压
--cal-hr: 校准时的心率
--duration: 记录持续时间 (默认 120秒)
```

---

## 关键代码路径与文件引用

### 文件内关键函数/类

| 行号 | 名称 | 功能 |
|------|------|------|
| 62 | `class BPEstimator` | 血压估计器主类 |
| 91 | `__init__()` | 初始化缓冲区、校准偏移 |
| 109 | `add_hr()` | 添加心率测量值 |
| 116 | `_get_recent()` | 获取最近窗口期数据 |
| 126 | `_compute_sdnn()` | 计算SDNN (HRV指标) |
| 147 | `_compute_lf_hf_ratio()` | 计算LF/HF比值 |
| 186 | `estimate()` | 主估计函数 |
| 249 | `bp_category()` | AHA血压分级 |
| 266 | `main()` | CLI入口 |

### 外部依赖

| 依赖 | 用途 | 是否必需 |
|------|------|----------|
| `pyserial` | 串口通信 | 是 |
| `numpy` | FFT频谱分析、快速统计 | 否 (有纯Python回退) |
| `argparse` | 命令行参数解析 | 是 (标准库) |
| `collections.deque` | 循环缓冲区 | 是 (标准库) |

### 相关文件引用

- **硬件固件**: 依赖 ESP32-C6 + Seeed MR60BHA2 60GHz 毫米波雷达
- **相关示例**: 
  - `examples/medical/vitals_suite.py` - 扩展版，包含更多功能
  - `examples/ruview_live.py` - 统一仪表板，支持传感器融合
- **文档**: `examples/medical/README.md` - 使用说明和硬件指南

---

## 依赖与外部交互

### 硬件依赖

#### 1. Seeed MR60BHA2 60GHz 毫米波雷达
- **技术**: FMCW (调频连续波) 雷达
- **分辨率**: 可检测 0.01mm 级胸壁位移
- **输出**: 实时心率、呼吸率、存在检测、距离
- **接口**: UART 串口

#### 2. ESP32-C6 微控制器
- 运行 ESPHome 固件
- 将雷达原始数据转换为结构化日志输出
- 通过 USB-UART 桥接与主机通信

### 软件依赖

```python
# 必需
import serial        # pyserial >= 3.0
import argparse      # Python 标准库
import collections   # Python 标准库
import math          # Python 标准库
import re            # Python 标准库
import sys, time     # Python 标准库

# 可选 (增强功能)
import numpy as np   # 用于FFT频谱分析，无则回退到简化算法
```

### 数据流交互

```
┌─────────────────┐     UART      ┌──────────────┐
│ MR60BHA2 雷达   │ ─────────────→│ ESP32-C6     │
│ (60GHz FMCW)    │               │ (ESPHome固件) │
└─────────────────┘               └──────┬───────┘
                                         │ USB
                                         ↓
                              ┌─────────────────────┐
                              │ bp_estimator.py     │
                              │ - 解析日志           │
                              │ - HRV分析            │
                              │ - 血压估计           │
                              └─────────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 精度限制
- **风险**: 未校准精度仅 ±15-20 mmHg，校准后 ±8-12 mmHg
- **影响**: 不适合临床诊断，仅适合趋势追踪
- **缓解**: 明确标注非医疗设备，建议与袖带式血压计配合使用

#### 2. 运动伪影
- **风险**: 被测者移动会导致信号失真
- **影响**: 估计值可能严重偏离真实值
- **缓解**: 要求被测者保持静止，传感器距离 < 1m

#### 3. 个体差异
- **风险**: 模型系数基于人群平均值，个体生理差异大
- **影响**: 某些个体可能始终有较大偏差
- **缓解**: 校准机制可部分缓解，但仍有限制

#### 4. numpy 依赖缺失
- **风险**: 无 numpy 时 LF/HF 计算回退到默认值 1.5
- **影响**: 失去频谱分析能力，估计精度下降
- **缓解**: 安装建议中明确列出 numpy 为推荐依赖

### 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| HR ≤ 0 或 > 220 | 丢弃数据 | line 111-112 |
| 样本数 < 3 | 返回"收集数据中" | line 194-200 |
| 样本数 < 5 | SDNN 返回默认值 50ms | line 133-134 |
| 样本数 < 20 | LF/HF 返回默认值 1.5 | line 158-159 |
| 血压超出生理范围 | 钳制到 80-200/50-130 | line 221-222 |
| 舒张压 ≥ 收缩压 | 强制设置 dia = sys - 20 | line 223-224 |
| LF/HF 计算异常 | 钳制到 0.1-10.0 | line 184 |

### 改进建议

#### 1. 算法优化
- **自适应系数**: 根据用户长期数据自适应调整模型系数
- **机器学习模型**: 用神经网络替代线性模型，提高精度
- **多传感器融合**: 结合 WiFi CSI 数据，提高抗干扰能力

#### 2. 功能扩展
- **数据持久化**: 添加 SQLite/CSV 导出功能，支持长期趋势分析
- **实时绘图**: 集成 matplotlib/plotly 实时显示血压趋势图
- **异常告警**: 检测到高血压危象时发出警报

#### 3. 工程改进
- **异步IO**: 使用 asyncio 替代阻塞式串口读取
- **配置文件**: 支持 YAML/JSON 配置文件，避免长命令行
- **单元测试**: 添加模拟数据测试，确保算法正确性
- **类型注解**: 完善类型提示，提高代码可维护性

#### 4. 安全与合规
- **数据加密**: 健康数据本地加密存储
- **HIPAA 合规**: 如用于研究，需考虑数据隐私法规
- **审计日志**: 记录所有测量事件，支持追溯

### 性能考虑

- **内存使用**: 双缓冲区各 300 个元素，内存占用小 (< 10KB)
- **CPU 使用**: FFT 计算在 300 点数据上，计算量小
- **实时性**: 每 3 秒更新一次显示，满足实时监测需求

---

## 总结

`bp_estimator.py` 是一个设计简洁、功能专注的无接触血压估计示例。它展示了如何将医学研究中的 HRV-血压关联模型转化为实用的 Python 应用。代码结构清晰，算法实现完整，注释充分，适合作为 RuView 平台医疗感知能力的入门示例。

**核心亮点：**
1. 基于权威医学研究的生理模型
2. 纯 Python 实现，依赖轻量
3. 完善的校准机制和边界处理
4. 清晰的 CLI 界面和统计报告

**使用建议：**
- 作为健康趋势追踪工具，而非诊断设备
- 配合校准使用以获得最佳精度
- 确保测量环境安静、被测者静止
