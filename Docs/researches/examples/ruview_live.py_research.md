# RuView Live — 深度研究文档

**文件路径**: `examples/ruview_live.py`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  

---

## 1. 场景与职责

### 1.1 定位与目标

`ruview_live.py` 是 RuView 项目的**旗舰级实时演示脚本**，承担以下核心职责：

1. **多模态传感器融合**: 同时接收并融合 WiFi CSI (ESP32-S3) 和 60 GHz mmWave (MR60BHA2) 两种传感器数据
2. **实时生命体征监测**: 心率(HR)、呼吸率(BR)、血压(BP)估算、HRV分析
3. **异常检测与告警**: 基于 Welford 在线统计的 z-score 异常检测
4. **情绪/幸福感评估**: 多维度幸福感评分系统，支持 Cognitum Seed 向量存储桥接
5. **长期趋势追踪**: 纵向漂移检测，监测生理指标的长期变化

### 1.2 使用场景

| 场景 | 模式 | 传感器配置 |
|------|------|-----------|
| 医疗监测 | `vitals` (默认) | CSI (COM7) + mmWave (COM4) |
| 酒店客人满意度 | `happiness` | CSI (COM5) + mmWave (COM4) + Seed |
| 研究开发 | 自定义端口 | 灵活配置 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    RuView Live Dashboard                     │
│                   (examples/ruview_live.py)                  │
├─────────────────────────────────────────────────────────────┤
│  Signal Processing Layer (Python-ported from Rust)           │
│  ├── WelfordStats (field_model.rs)                          │
│  ├── VitalAnomalyDetector (anomaly.rs)                      │
│  ├── LongitudinalTracker (longitudinal.rs)                  │
│  ├── CoherenceScorer (coherence.rs)                         │
│  ├── HRVAnalyzer (heartrate.rs concepts)                    │
│  ├── BPEstimator                                            │
│  └── HappinessScorer (exo_happiness_score.rs)               │
├─────────────────────────────────────────────────────────────┤
│  Sensor Hub (SensorHub)                                      │
│  ├── mmWave Reader Thread (reader_mmwave)                   │
│  └── CSI Reader Thread (reader_csi)                         │
├─────────────────────────────────────────────────────────────┤
│  Hardware Layer                                              │
│  ├── MR60BHA2 (60GHz mmWave Radar) @ 115200 baud            │
│  └── ESP32-S3 (WiFi CSI) @ 115200 baud                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 目的 | 技术来源 |
|------|------|----------|
| **WelfordStats** | 在线均值/方差计算，数值稳定 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/field_model.rs` |
| **VitalAnomalyDetector** | 心率/呼吸率异常检测 (z-score) | `rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals/src/anomaly.rs` |
| **LongitudinalTracker** | 长期漂移检测 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/longitudinal.rs` |
| **CoherenceScorer** | 信号质量评分 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/ruvsense/coherence.rs` |
| **HRVAnalyzer** | 心率变异性分析 (SDNN/RMSSD/pNN50/LF/HF) | `rust-port/wifi-densepose-rs/crates/wifi-densepose-vitals/src/heartrate.rs` |
| **BPEstimator** | 基于HRV的血压估算 | 医学文献公式 |
| **HappinessScorer** | 多模态幸福感评估 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_happiness_score.rs` |
| **SeedBridge** | Cognitum Seed HTTP API 桥接 | ADR-065 |

### 2.2 功能详细说明

#### 2.2.1 生命体征异常检测 (VitalAnomalyDetector)

```python
# 关键阈值配置
z_threshold = 2.5  # z-score 异常阈值
min_observations = 10  # 最小观察样本数

# 检测类型
- cardiac/tachycardia: 心动过速 (HR > mean + 2.5sd)
- cardiac/bradycardia: 心动过缓 (HR < mean - 2.5sd)
- respiratory/abnormal_rate: 呼吸异常
- respiratory/apnea: 呼吸暂停 (BR = 0 且历史mean > 5)
```

#### 2.2.2 HRV 分析 (HRVAnalyzer)

```python
# 时域指标
sdnn = sqrt(sum((rr - mean_rr)^2) / n)  # 标准差 of NN intervals
rmssd = sqrt(sum((rr[i+1] - rr[i])^2) / (n-1))  # 连续差值均方根
pnn50 = (|rr[i+1] - rr[i]| > 50ms 的占比) * 100

# 频域指标 (需要 numpy)
lf_hf_ratio = sum(PSD[0.04-0.15Hz]) / sum(PSD[0.15-0.4Hz])
```

**压力等级映射**:
- SDNN < 30ms: HIGH
- SDNN < 50ms: Moderate
- SDNN < 80ms: Mild
- SDNN < 100ms: Relaxed
- SDNN >= 100ms: Calm

#### 2.2.3 幸福感评分 (HappinessScorer)

**8维向量定义** (与 Cognitum Seed 兼容):

| 维度 | 名称 | 权重 | 计算方式 |
|------|------|------|----------|
| 0 | happiness | 合成 | 加权总和 |
| 1 | gait_energy | 0.25 | motion_energy 归一化 |
| 2 | stride_regularity | 0.15 | 1/(1+var(motion_deltas)) |
| 3 | movement_fluidity | 0.20 | 1/(1+jerk) |
| 4 | breathing_calm | 0.20 | 1 - br_z/3.0 |
| 5 | posture_score | 0.10 | 1 - rssi_z/3.0 |
| 6 | dwell_factor | 0.10 | dwell_frames / 300 |
| 7 | affect_valence | 合成 | 0.5*breathing_calm + 0.3*fluidity + 0.2*stride_r |

**合成指标**:
- `happiness` = 0.25*gait + 0.15*stride + 0.20*fluidity + 0.20*breathing + 0.10*posture + 0.10*dwell
- `social_energy` = 0.6*gait_e + 0.4*dwell_factor

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 Welford 在线统计

```python
class WelfordStats:
    """
    Welford's online algorithm for running mean and variance.
    Numerically stable, single-pass, O(1) memory.
    """
    count: int  # 样本计数
    mean: float  # 运行均值
    m2: float    # 平方偏差和 (用于计算方差)
    
    def update(self, value: float) -> None:
        self.count += 1
        delta = value - self.mean
        self.mean += delta / self.count
        delta2 = value - self.mean
        self.m2 += delta * delta2
    
    def variance(self) -> float:
        return self.m2 / self.count if self.count > 1 else 0.0
    
    def z_score(self, value: float) -> float:
        s = self.std()
        return abs(value - self.mean) / s if s > 0 else 0.0
```

**算法来源**: Welford, B.P. (1962). "Note on a Method for Calculating Corrected Sums of Squares." Technometrics.

#### 3.1.2 SensorHub 状态容器

```python
class SensorHub:
    """线程安全的传感器数据融合中心"""
    
    # 线程锁
    lock: threading.Lock
    
    # mmWave 数据 (MR60BHA2)
    mw_hr: float           # 心率 (bpm)
    mw_br: float           # 呼吸率 (bpm)
    mw_presence: bool      # 人员存在
    mw_distance: float     # 距离 (cm)
    mw_lux: float          # 光照 (lux)
    mw_frames: int         # 帧计数
    mw_ok: bool            # 连接状态
    
    # CSI 数据 (ESP32-S3)
    csi_hr: float          # 心率 (bpm)
    csi_br: float          # 呼吸率 (bpm)
    csi_motion: float      # 运动能量
    csi_presence: bool     # 人员存在
    csi_rssi: int          # 信号强度 (dBm)
    csi_frames: int        # 帧计数
    csi_ok: bool           # 连接状态
    csi_fall: bool         # 跌倒检测
    
    # 事件队列
    events: deque[(timestamp, message)]
    
    # RuVector 处理器
    hrv: HRVAnalyzer
    anomaly: VitalAnomalyDetector
    longitudinal: LongitudinalTracker
    coherence_mw: CoherenceScorer
    coherence_csi: CoherenceScorer
    bp: BPEstimator
    
    # 幸福感 + Seed
    happiness: HappinessScorer
    seed: SeedBridge
```

### 3.2 数据流与协议

#### 3.2.1 串口通信协议

**mmWave (MR60BHA2) 数据格式**:
```
波特率: 115200
数据格式: 文本行，ANSI转义序列

正则表达式解析:
RE_MW_HR   = r"'Real-time heart rate'.*?(\d+\.?\d*)\s*bpm"
RE_MW_BR   = r"'Real-time respiratory rate'.*?(\d+\.?\d*)"
RE_MW_PRES = r"'Person Information'.*?state\s+(ON|OFF)"
RE_MW_DIST = r"'Distance to detection object'.*?(\d+\.?\d*)\s*cm"
RE_MW_LUX  = r"illuminance=(\d+\.?\d*)"
```

**CSI (ESP32-S3) 数据格式**:
```
波特率: 115200
数据格式: 文本行

正则表达式解析:
RE_CSI_VITALS = r"Vitals:.*?br=(\d+\.?\d*).*?hr=(\d+\.?\d*).*?motion=(\d+\.?\d*).*?pres=(\w+)"
RE_CSI_CB     = r"CSI cb #(\d+).*?rssi=(-?\d+)"
RE_CSI_FALL   = r"Fall detected.*?accel=(\d+\.?\d*)"
RE_CSI_CALIB  = r"Adaptive calibration.*?threshold=(\d+\.?\d*)"
```

#### 3.2.2 Cognitum Seed HTTP API

```python
class SeedBridge:
    """HTTP bridge to Cognitum Seed for happiness vector ingestion"""
    
    # 向量摄入端点
    POST /api/v1/store/ingest
    Payload: {"vector": [8 floats], "metadata": {...}}
    
    # 漂移状态查询
    GET /api/v1/sensor/drift/status
    Response: {"drifting": bool, "current_drift_score": float, ...}
    
    # 摄入频率: 每5秒一次 (hub.compute() 中控制)
```

### 3.3 关键算法流程

#### 3.3.1 数据融合流程

```python
def compute(self) -> dict:
    """融合多传感器数据，生成统一输出"""
    
    # 1. 心率融合 (mmWave 优先，权重 0.8:0.2)
    if mw_hr > 0 and csi_hr > 0:
        fused_hr = mw_hr * 0.8 + csi_hr * 0.2
        hr_src = "Fused"
    elif mw_hr > 0:
        fused_hr = mw_hr
        hr_src = "mmWave"
    elif csi_hr > 0:
        fused_hr = csi_hr
        hr_src = "CSI"
    
    # 2. 呼吸率融合
    fused_br = mw_br * 0.8 + csi_br * 0.2 if both_available else available_one
    
    # 3. HRV 计算
    hrv = self.hrv.compute()  # SDNN, RMSSD, pNN50, LF/HF
    
    # 4. 血压估算
    sbp, dbp = self.bp.estimate(fused_hr, hrv["sdnn"], hrv["lf_hf"])
    
    # 5. 压力等级
    stress = map_sdnn_to_stress(hrv["sdnn"])
    
    # 6. 漂移检测
    drifts = []
    for metric in ["hr", "br", "rssi"]:
        d = self.longitudinal.check_drift(metric, value)
        if d: drifts.append(d)
    
    # 7. 幸福感计算
    happy = self.happiness.compute()
    
    # 8. Seed 摄入 (每5秒)
    if self.seed and now - last_ingest >= 5.0:
        self.seed.ingest(happy["vector"], metadata)
    
    return {...}
```

#### 3.3.2 信号质量评分 (CoherenceScorer)

```python
class CoherenceScorer:
    """Ported from ruvsense/coherence.rs"""
    
    def __init__(self, decay=0.95):
        self.decay = decay
        self.score = 0.5
        self.stale_count = 0
        self.last_update = 0.0
    
    def update(self, signal_quality: float) -> None:
        """
        EMA 更新信号质量评分
        signal_quality: 0.0 (bad) to 1.0 (perfect)
        """
        self.score = self.decay * self.score + (1 - self.decay) * signal_quality
        self.last_update = time.time()
        
        if signal_quality < 0.1:
            self.stale_count += 1
        else:
            self.stale_count = 0
    
    def is_coherent(self) -> bool:
        return self.score > 0.3 and self.stale_count < 10
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 组件 | 文件路径 | 关系 |
|------|----------|------|
| 主脚本 | `examples/ruview_live.py` | 本文件 |
| 房间监控 | `examples/environment/room_monitor.py` | 简化版CSI+mmWave融合 |
| 生命体征套件 | `examples/medical/vitals_suite.py` | 单传感器10功能演示 |
| 睡眠呼吸暂停 | `examples/sleep/apnea_screener.py` | BR=0检测专用 |
| 压力监测 | `examples/stress/hrv_stress_monitor.py` | HRV专用演示 |
| Seed查询 | `examples/happiness-vector/seed_query.py` | Seed API客户端 |

### 4.2 Rust 源码参考

| Python类 | Rust源文件 | 对应模块/结构 |
|----------|-----------|--------------|
| `WelfordStats` | `wifi-densepose-signal/src/ruvsense/field_model.rs` | `WelfordStats` |
| `VitalAnomalyDetector` | `wifi-densepose-vitals/src/anomaly.rs` | `VitalAnomalyDetector` |
| `LongitudinalTracker` | `wifi-densepose-signal/src/ruvsense/longitudinal.rs` | `PersonalBaseline` |
| `CoherenceScorer` | `wifi-densepose-signal/src/ruvsense/coherence.rs` | `CoherenceState` |
| `HRVAnalyzer` | `wifi-densepose-vitals/src/heartrate.rs` | `HeartRateExtractor` |
| `HappinessScorer` | `wifi-densepose-wasm-edge/src/exo_happiness_score.rs` | `HappinessScoreDetector` |

### 4.3 关键代码行号

```
examples/ruview_live.py
├── 类定义
│   ├── WelfordStats: 52-75
│   ├── VitalAnomalyDetector: 78-113
│   ├── LongitudinalTracker: 116-145
│   ├── CoherenceScorer: 148-170
│   ├── HRVAnalyzer: 173-207
│   ├── BPEstimator: 210-227
│   ├── HappinessScorer: 230-321
│   ├── SeedBridge: 324-368
│   └── SensorHub: 375-525
├── 串口读取线程
│   ├── reader_mmwave: 532-565
│   └── reader_csi: 568-594
├── 显示逻辑
│   ├── _happiness_bar: 601-604
│   └── run_display: 607-739
└── main: 742-776
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

| 包 | 用途 | 必需 |
|----|------|------|
| `serial` | 串口通信 | 是 |
| `numpy` | FFT频谱分析 (LF/HF) | 可选 (HAS_NP 标志控制) |
| `argparse` | 命令行参数 | 标准库 |
| `threading` | 并发读取 | 标准库 |
| `collections` | deque 环形缓冲区 | 标准库 |

### 5.2 硬件依赖

| 设备 | 接口 | 默认端口 | 波特率 |
|------|------|----------|--------|
| MR60BHA2 (60GHz mmWave) | USB-UART | COM4 | 115200 |
| ESP32-S3 (WiFi CSI) | USB-UART | COM7 (vitals) / COM5 (happiness) | 115200 |
| Cognitum Seed | HTTP | 169.254.42.1 | N/A |

### 5.3 外部服务

| 服务 | 协议 | 端点 | 用途 |
|------|------|------|------|
| Cognitum Seed | HTTP | `/api/v1/store/ingest` | 向量摄入 |
| Cognitum Seed | HTTP | `/api/v1/sensor/drift/status` | 漂移查询 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **串口数据丢失** | 中 | 高频率采样时可能丢帧 | 使用硬件流控或降低采样率 |
| **z-score 冷启动** | 中 | 前10个样本无法检测异常 | 文档说明，UI显示"校准中" |
| **Seed 连接失败** | 低 | HTTP超时阻塞后台线程 | 使用daemon线程，静默失败 |
| **numpy 依赖缺失** | 低 | LF/HF无法计算 | 优雅降级，显示"—" |
| **线程竞争** | 低 | SensorHub状态访问 | 使用threading.Lock保护 |

### 6.2 边界条件

```python
# 1. 心率范围限制
if not (40.0 <= bpm <= 180.0):
    return None  # 超出生理范围，丢弃

# 2. 血压估算边界
sbp = round(max(80, min(200, sbp)))  # 收缩压 80-200
dbp = round(max(50, min(130, dbp)))  # 舒张压 50-130

# 3. 幸福感向量归一化
happiness = max(0.0, min(1.0, happiness))  # 硬裁剪到 [0,1]

# 4. 信号质量阈值
coherence_threshold = 0.3  # 低于此值视为不相干
stale_threshold = 10       # 连续10次低质量视为失效

# 5. 呼吸暂停检测
APNEA_THRESHOLD_SEC = 10   # BR=0 持续10秒触发
```

### 6.3 改进建议

#### 6.3.1 短期改进

1. **配置外部化**: 将阈值参数移至 YAML/JSON 配置文件，避免硬编码
2. **日志记录**: 添加结构化日志 (如使用 `logging` 模块) 替代 print
3. **数据持久化**: 支持将原始数据写入 CSV/Parquet 供离线分析
4. **Web界面**: 使用 Flask/Streamlit 提供浏览器仪表板替代终端

#### 6.3.2 中期改进

1. **Rust 绑定**: 使用 PyO3 直接调用 Rust 实现，提升性能
2. **实时绘图**: 集成 matplotlib/pyqtgraph 显示趋势图
3. **多房间支持**: 扩展 SensorHub 支持多节点聚合
4. **告警系统**: 集成邮件/短信/Webhook 异常告警

#### 6.3.3 长期改进

1. **机器学习模型**: 用训练好的模型替代启发式规则
2. **边缘计算**: 将部分处理下沉到 ESP32 WASM 模块
3. **区块链存证**: 完整集成 Seed 的 Ed25519 见证链
4. **联邦学习**: 跨设备模型更新，保护隐私

### 6.4 测试建议

```python
# 建议添加的单元测试

def test_welford_numerical_stability():
    """测试 Welford 算法数值稳定性"""
    stats = WelfordStats()
    for _ in range(1000000):
        stats.update(1e9 + random())
    assert abs(stats.mean - 1e9) < 0.01

def test_sensor_hub_thread_safety():
    """测试 SensorHub 线程安全"""
    hub = SensorHub()
    # 多线程并发更新测试
    
def test_seed_bridge_retry():
    """测试 Seed 连接失败重试"""
    bridge = SeedBridge("http://invalid")
    # 验证静默失败不崩溃
```

---

## 7. 附录

### 7.1 命令行用法

```bash
# 默认模式 (vitals)
python examples/ruview_live.py --csi COM7 --mmwave COM4

# 幸福感模式 (连接 Seed)
python examples/ruview_live.py --csi COM5 --mmwave COM4 --seed http://169.254.42.1 --mode happiness

# 仅 mmWave
python examples/ruview_live.py --csi none --mmwave COM4

# 自定义时长和间隔
python examples/ruview_live.py --duration 300 --interval 5
```

### 7.2 相关 ADR

- **ADR-065**: Hotel Guest Happiness Scoring — WiFi CSI + Cognitum Seed Bridge
- **ADR-029**: Coherence Metric Computation
- **ADR-030**: RuvSense Persistent Field Model
- **ADR-041**: Exotic Sensing Tiers

### 7.3 参考文档

- Welford, B.P. (1962). "Note on a Method for Calculating Corrected Sums of Squares." Technometrics.
- Heart Rate Variability: Standards of Measurement, Physiological Interpretation, and Clinical Use (1996)
- MR60BHA2 Datasheet (Seeed Studio)
- ESP32-S3 Technical Reference Manual (Espressif)

---

*文档结束*
