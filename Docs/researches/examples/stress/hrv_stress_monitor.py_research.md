# hrv_stress_monitor.py 深度研究文档

**研究对象**: `examples/stress/hrv_stress_monitor.py`  
**研究范围**: 代码实现、上下文依赖、技术实现细节、外部交互  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  
**文件路径**: `/home/sansha/Github/RuView/examples/stress/hrv_stress_monitor.py`

---

## 1. 场景与职责

### 1.1 功能定位

`hrv_stress_monitor.py` 是 RuView 项目中的一个**实时压力监测示例程序**，通过读取 MR60BHA2 毫米波雷达传感器的心率数据，计算心率变异性（HRV, Heart Rate Variability）指标来评估用户的压力水平。

该文件属于 RuView 示例体系中的**健康监测模块**，专注于：
- 非接触式心率采集（通过 60GHz mmWave 雷达）
- 实时 HRV 计算（SDNN、RMSSD 指标）
- 压力等级评估与可视化
- 会话数据统计与摘要报告

### 1.2 应用场景

| 场景 | 描述 |
|------|------|
| **个人健康监测** | 实时追踪压力状态，提供可视化反馈 |
| **研究实验** | 非接触式压力评估的数据采集工具 |
| **Wellness 应用** | 结合冥想、放松训练的效果评估 |
| **职场健康** | 长时间工作时的压力预警（支持 `--duration 3600` 长时间监测） |

### 1.3 在项目中的位置

```
examples/
├── stress/
│   └── hrv_stress_monitor.py      # 本研究对象（压力监测专用）
├── medical/
│   ├── bp_estimator.py            # 血压估计（复用 HRV 计算逻辑）
│   └── vitals_suite.py            # 生命体征套件（复用压力分级逻辑）
├── ruview_live.py                 # 主监控程序（扩展 HRVAnalyzer 类）
├── sleep/
│   └── apnea_screener.py          # 睡眠呼吸暂停筛查（同系列示例）
└── environment/
    └── room_monitor.py            # 房间环境监控
```

该文件是 RuView 示例体系中的**核心健康监测模块之一**，其 HRV 计算逻辑和压力分级算法被多个其他示例复用。

---

## 2. 功能点目的

### 2.1 核心功能列表

| 功能点 | 目的 | 输出 |
|--------|------|------|
| 心率数据采集 | 从 mmWave 雷达获取实时心率 | 原始心率序列 (30-200 bpm) |
| HRV 计算 | 计算 SDNN、RMSSD 指标 | 压力评估依据 |
| 压力分级 | 将 HRV 指标映射为压力等级 | 5 级压力分类 |
| 可视化展示 | 实时显示压力状态和趋势 | 终端 UI + 进度条 |
| 会话摘要 | 统计整个监测周期的数据 | 报告生成 |

### 2.2 HRV 科学原理

根据代码注释和实现，HRV 与压力的关联基于以下医学研究：

**SDNN (Standard Deviation of NN intervals)**:
- `< 30ms`: 高压力状态 (HIGH STRESS)
- `30-50ms`: 中度压力 (Moderate Stress)
- `50-80ms`: 轻度压力 (Mild Stress)
- `80-100ms`: 放松状态 (Relaxed)
- `> 100ms`: 非常放松（高迷走神经张力）(Very Relaxed)

**RMSSD (Root Mean Square of Successive Differences)**:
- 对急性压力变化更敏感的指标
- 反映副交感神经活动

### 2.3 压力分级算法实现

```python
# lines 48-57
def compute_hrv(hr_values):
    # ... 计算 sdnn ...
    if sdnn < 30:
        stress = "HIGH STRESS"
    elif sdnn < 50:
        stress = "Moderate Stress"
    elif sdnn < 80:
        stress = "Mild Stress"
    elif sdnn < 100:
        stress = "Relaxed"
    else:
        stress = "Very Relaxed"
    return {"sdnn": sdnn, "rmssd": rmssd, "mean_hr": mean_hr, "stress": stress}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主程序流程

```
main()
├── 参数解析 (--port, --baud, --duration, --window)
├── 串口初始化 (serial.Serial)
├── 打印欢迎信息
├── 初始化数据缓冲区 (collections.deque)
└── 主循环
    ├── 读取串口数据行
    ├── 正则匹配心率值 (RE_HR)
    ├── 心率值有效性检查 (30 < hr < 200)
    ├── 添加到滑动窗口缓冲区
    ├── 每 5 秒计算一次 HRV
    │   ├── 计算 RR 间期 (60000 / hr)
    │   ├── 计算 SDNN (标准差)
    │   ├── 计算 RMSSD (连续差值均方根)
    │   └── 压力分级
    ├── 更新统计指标 (min/max stress)
    ├── 渲染压力进度条 (stress_bar)
    └── 打印实时状态
└── 会话结束
    ├── 关闭串口
    └── 打印统计摘要
```

#### 3.1.2 HRV 计算流程

```python
def compute_hrv(hr_values):
    """Compute HRV metrics from HR time series."""
    if len(hr_values) < 5:
        return {"sdnn": 0, "rmssd": 0, "mean_hr": 0, "stress": "—"}

    # 1. 心率转 RR 间期 (ms)
    rr = [60000.0 / h for h in hr_values if h > 0]
    if len(rr) < 5:
        return {"sdnn": 0, "rmssd": 0, "mean_hr": 0, "stress": "—"}

    # 2. 计算平均 RR 间期
    mean_rr = sum(rr) / len(rr)
    
    # 3. 计算 SDNN (时域 HRV 指标)
    sdnn = math.sqrt(sum((x - mean_rr) ** 2 for x in rr) / len(rr))

    # 4. 计算 RMSSD (连续 RR 差值的均方根)
    diffs = [(rr[i+1] - rr[i]) ** 2 for i in range(len(rr) - 1)]
    rmssd = math.sqrt(sum(diffs) / len(diffs)) if diffs else 0

    # 5. 计算平均心率
    mean_hr = sum(hr_values) / len(hr_values)
    
    # 6. 压力分级
    # ... stress classification ...
    
    return {"sdnn": sdnn, "rmssd": rmssd, "mean_hr": mean_hr, "stress": stress}
```

### 3.2 数据结构

#### 3.2.1 核心数据结构

| 结构 | 类型 | 用途 | 代码位置 |
|------|------|------|----------|
| `hr_buffer` | `collections.deque(maxlen=args.window)` | 心率滑动窗口 | line 87 |
| `readings` | `list` | HRV 计算结果历史 | line 92 |
| `min_stress` / `max_stress` | `float` | SDNN 范围追踪 | lines 90-91 |

#### 3.2.2 HRV 结果字典

```python
{
    "sdnn": float,      # 标准差 (ms)
    "rmssd": float,     # 连续差值均方根 (ms)
    "mean_hr": float,   # 平均心率 (bpm)
    "stress": str       # 压力等级字符串
}
```

### 3.3 协议与通信

#### 3.3.1 串口通信协议

| 属性 | 值 |
|------|-----|
| **硬件** | MR60BHA2 60GHz 毫米波雷达传感器 |
| **接口** | UART/Serial |
| **波特率** | 115200 bps (默认) |
| **数据格式** | ESPHome 日志格式文本 |

#### 3.3.2 数据解析正则表达式

```python
# line 26: 心率匹配
RE_HR = re.compile(r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm", re.IGNORECASE)

# line 27: ANSI 转义序列清理（用于去除颜色代码）
RE_ANSI = re.compile(r"\x1b\[[0-9;]*m")
```

#### 3.3.3 典型数据格式

```
[14:32:01][D][sensor:094]: 'Real-time heart rate': Sending state 72.00000 bpm with 0 decimals of accuracy
[14:32:02][D][sensor:094]: 'Real-time respiratory rate': Sending state 16.00000 with 0 decimals of accuracy
```

### 3.4 命令行接口

```bash
python examples/stress/hrv_stress_monitor.py \
    --port COM4         # 串口设备（默认 COM4）
    --baud 115200       # 波特率（默认 115200）
    --duration 120      # 监测时长秒数（默认 120）
    --window 60         # HRV 计算窗口秒数（默认 60）
```

### 3.5 可视化压力条实现

```python
# lines 62-67
def stress_bar(sdnn, width=30):
    """Visual stress bar: more filled = more stressed."""
    level = max(0, min(1, 1.0 - sdnn / 120.0))  # 反转：SDNN 越低压力越高
    filled = int(level * width)
    bar = "#" * filled + "." * (width - filled)
    return f"[{bar}] {level*100:.0f}%"
```

---

## 4. 关键代码路径与文件引用

### 4.1 本文件关键函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `compute_hrv()` | 30-59 | HRV 核心计算算法 |
| `stress_bar()` | 62-67 | 可视化压力条渲染 |
| `main()` | 70-146 | 主程序逻辑 |

### 4.2 代码引用详情

#### 4.2.1 HRV 计算实现 (lines 30-59)

```python
def compute_hrv(hr_values):
    """Compute HRV metrics from HR time series."""
    if len(hr_values) < 5:
        return {"sdnn": 0, "rmssd": 0, "mean_hr": 0, "stress": "—"}

    rr = [60000.0 / h for h in hr_values if h > 0]  # HR to RR intervals
    if len(rr) < 5:
        return {"sdnn": 0, "rmssd": 0, "mean_hr": 0, "stress": "—"}

    mean_rr = sum(rr) / len(rr)
    sdnn = math.sqrt(sum((x - mean_rr) ** 2 for x in rr) / len(rr))

    # RMSSD: root mean square of successive differences
    diffs = [(rr[i+1] - rr[i]) ** 2 for i in range(len(rr) - 1)]
    rmssd = math.sqrt(sum(diffs) / len(diffs)) if diffs else 0

    mean_hr = sum(hr_values) / len(hr_values)
    # ... stress classification
```

#### 4.2.2 主循环数据采集 (lines 94-118)

```python
try:
    while time.time() - start < args.duration:
        line = ser.readline().decode("utf-8", errors="replace")
        clean = RE_ANSI.sub("", line)

        m = RE_HR.search(clean)
        if m:
            hr = float(m.group(1))
            if 30 < hr < 200:  # 有效性检查
                hr_buffer.append(hr)

        elapsed = int(time.time() - start)
        if elapsed > last_print and elapsed % 5 == 0 and len(hr_buffer) >= 3:
            last_print = elapsed
            hrv = compute_hrv(list(hr_buffer))
            bar = stress_bar(hrv["sdnn"])
            readings.append(hrv)
            # ... 打印输出
```

### 4.3 外部文件引用关系

```
hrv_stress_monitor.py
├── 被调用方（上游依赖）:
│   └── MR60BHA2 mmWave 雷达传感器 (串口设备)
│       └── 通过 UART 输出 ESPHome 格式日志
│
├── 调用方（下游使用者）:
│   ├── examples/medical/vitals_suite.py
│   │   └── 复用 stress() 分级逻辑 (lines 271-279)
│   └── examples/ruview_live.py
│       └── 复用 HRVAnalyzer 类 (lines 173-207)
│
└── 共享库:
    ├── pyserial (serial.Serial)
    └── Python 标准库 (argparse, collections, math, re, time)
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

| 依赖 | 用途 | 安装来源 |
|------|------|----------|
| `pyserial` | 串口通信 | `pip install pyserial` |
| `argparse` | 命令行参数解析 | 标准库 |
| `collections` | deque 滑动窗口 | 标准库 |
| `math` | 数学运算 (sqrt) | 标准库 |
| `re` | 正则表达式解析 | 标准库 |
| `time` | 时间戳和计时 | 标准库 |
| `sys` | 系统交互 | 标准库 |

依赖声明位置：`pyproject.toml` line 76:
```toml
"pyserial>=3.5",
```

### 5.2 硬件依赖

| 设备 | 型号 | 接口 | 数据格式 |
|------|------|------|----------|
| 毫米波雷达 | Seeed MR60BHA2 | UART/USB | ESPHome 日志 |

### 5.3 数据流交互

```
┌─────────────────┐     UART     ┌─────────────────────┐
│  MR60BHA2       │ ───────────> │  hrv_stress_monitor │
│  mmWave Sensor  │   115200bps  │                     │
│                 │              │  - 解析心率数据      │
│  输出格式:       │              │  - 计算 HRV         │
│  'Real-time     │              │  - 压力分级         │
│   heart rate'   │              │  - 可视化输出       │
│   72.0 bpm      │              │                     │
└─────────────────┘              └─────────────────────┘
```

### 5.4 与其他示例的代码复用

#### 5.4.1 vitals_suite.py 中的复用

```python
# examples/medical/vitals_suite.py lines 271-279
def stress(self):
    h = self.hrv()
    s = h["sdnn"]
    if s <= 0: return "---"
    if s < 30: return "HIGH"
    if s < 50: return "Moderate"
    if s < 80: return "Mild"
    if s < 100: return "Relaxed"
    return "Calm"
```

分级阈值与本文件完全一致。

#### 5.4.2 ruview_live.py 中的复用

```python
# examples/ruview_live.py lines 173-207
class HRVAnalyzer:
    """Advanced HRV analysis — ported from wifi-densepose-vitals/heartrate.rs concepts."""
    
    def __init__(self, window=60):
        self.rr_intervals = collections.deque(maxlen=window)
    
    def compute(self):
        # 相同的 SDNN/RMSSD 计算逻辑
        # 额外增加了 pNN50 和 LF/HF 频域分析
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数据质量风险

| 风险点 | 影响 | 当前处理 | 代码位置 |
|--------|------|----------|----------|
| 心率值异常 (<=30 或 >=200) | 污染 HRV 计算 | 硬编码过滤 | line 102 |
| 样本不足 (<5) | 统计意义不足 | 返回零值占位 | lines 32-33 |
| 串口读取错误 | 程序崩溃 | `errors="replace"` | line 96 |
| 传感器断连 | 无数据输出 | 无自动重连机制 | - |

#### 6.1.2 算法局限性

1. **简化 RR 间期计算**: 使用 `60000 / HR` 近似，而非真实 R-R 间期测量
2. **无频域分析**: 缺少 LF/HF 功率谱分析（ruview_live.py 中已补充）
3. **固定阈值**: 压力分级阈值未考虑个体差异
4. **无校准机制**: 无法根据基线调整

### 6.2 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 窗口为空 | 返回占位值 | line 32-33 |
| 心率无效 | 跳过添加 | line 102 |
| SDNN=0 | 显示 "—" | line 48 |
| 键盘中断 | 优雅退出 | lines 120-121 |
| 串口异常 | 抛出未捕获 | line 78 |

### 6.3 改进建议

#### 6.3.1 短期改进（代码层面）

**1. 添加异常处理**
```python
# 建议改进
try:
    ser = serial.Serial(args.port, args.baud, timeout=1)
except serial.SerialException as e:
    print(f"Error: Could not open port {args.port}: {e}")
    sys.exit(1)
```

**2. 增加数据持久化**
```python
# 建议添加 CSV/JSON 导出功能
import json
with open(f"stress_session_{int(start)}.json", "w") as f:
    json.dump(readings, f)
```

**3. 添加基线校准**
```python
# 建议添加个性化阈值校准
def calibrate_baseline(hr_values_resting):
    hrv = compute_hrv(hr_values_resting)
    personal_threshold = hrv["sdnn"] * 0.7  # 70% of resting SDNN
    return personal_threshold
```

#### 6.3.2 中期改进（功能扩展）

1. **频域 HRV 分析**: 集成 numpy FFT 计算 LF/HF 比率（参考 ruview_live.py）
2. **实时图表**: 使用 matplotlib 或 rich 库绘制趋势图
3. **多传感器融合**: 结合 CSI 数据提高准确性
4. **Web 界面**: 提供远程监控能力

#### 6.3.3 长期改进（架构层面）

1. **与 Rust 核心集成**: 项目 rust-port 目录下有更完善的 HRV 实现
2. **机器学习模型**: 使用项目中的神经网络进行压力分类
3. **分布式监控**: 集成 Cognitum Seed 进行数据上云

### 6.4 与 Rust 实现的对比

项目 `rust-port/wifi-densepose-rs/` 目录下有更完善的 HRV 实现：

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals/src/heartrate.rs
pub struct HeartRateExtractor {
    filtered_history: Vec<f64>,
    sample_rate: f64,
    window_secs: f64,
    // ... 更复杂的滤波和检测逻辑
}

fn bandpass_filter(&mut self, input: f64) -> f64 {
    // 2nd-order IIR bandpass filter (cardiac band: 0.8-2.0 Hz)
    // ...
}
```

建议未来将该 Python 示例与 Rust 核心库通过 PyO3 绑定集成。

---

## 7. 附录

### 7.1 文件元数据

| 属性 | 值 |
|------|-----|
| 文件路径 | `/home/sansha/Github/RuView/examples/stress/hrv_stress_monitor.py` |
| 文件大小 | 4,822 字节 |
| 行数 | 149 行 |
| 最后修改 | 2025-04-04 |

### 7.2 相关文件索引

| 文件 | 关系 | 关键内容 |
|------|------|----------|
| `examples/medical/vitals_suite.py` | 复用压力分级逻辑 | 10 合 1 生命体征监测 |
| `examples/medical/bp_estimator.py` | 复用 HRV 计算 | 血压估计 |
| `examples/ruview_live.py` | 扩展 HRV 分析 | 多传感器融合 |
| `examples/sleep/apnea_screener.py` | 同系列示例 | 睡眠呼吸监测 |
| `pyproject.toml` | 依赖声明 | pyserial>=3.5 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals/src/heartrate.rs` | Rust 实现参考 | 更完善的 HRV 算法 |

### 7.3 测试建议

由于该文件是示例程序，建议添加以下测试：

1. **单元测试**: `compute_hrv()` 函数的各种输入组合
2. **集成测试**: 模拟串口数据流
3. **硬件测试**: 与真实 MR60BHA2 传感器连接验证

---

*文档结束*
