# WiFi-DensePose MAT Detection Module Research

## Research Scope

This document provides an in-depth analysis of the `detection` module located at `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/detection/`. The module is part of the Mass Casualty Assessment Tool (MAT) for WiFi-based disaster survivor detection.

**Target Files:**
- `mod.rs` - Module entry point and public exports
- `pipeline.rs` - Main detection pipeline orchestration
- `breathing.rs` - Breathing pattern detection
- `heartbeat.rs` - Heartbeat signature detection
- `movement.rs` - Movement classification
- `ensemble.rs` - Ensemble classifier for combined signal analysis

---

## 1. 场景与职责 (Scenario and Responsibilities)

### 1.1 应用场景

该检测模块服务于**灾难救援场景**，通过分析WiFi信道状态信息(CSI)来检测被困在瓦砾、废墟或倒塌建筑物中的幸存者。主要应用场景包括：

- **地震搜救** - 检测被埋在废墟下的幸存者生命体征
- **建筑物倒塌响应** - 快速评估被困人员位置和状态
- **雪崩救援** - 定位被雪掩埋的受害者
- **洪水救援** - 检测被困在建筑物内的人员
- **矿井坍塌检测** - 地下空间幸存者定位

### 1.2 核心职责

检测模块承担以下关键职责：

| 职责 | 描述 |
|------|------|
| **生命体征检测** | 从CSI信号中提取呼吸、心跳、运动信号 |
| **信号处理** | 使用FFT、滤波器、频谱分析等DSP技术 |
| **模式分类** | 识别正常/异常呼吸模式、心跳特征、运动类型 |
| **置信度评估** | 为每个检测结果计算置信度分数 |
| **数据缓冲管理** | 维护CSI数据的滑动窗口缓冲区 |
| **ML增强检测** | 集成ONNX神经网络模型进行辅助分类 |
| **分诊建议** | 基于检测结果输出START协议兼容的分诊状态 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────┐
│                    wifi-densepose-mat                    │
├─────────────────────────────────────────────────────────┤
│  ┌───────────┐  ┌─────────────┐  ┌─────────────────┐   │
│  │ Detection │  │Localization │  │    Alerting     │   │
│  │  Context  │  │   Context   │  │    Context      │   │
│  │  [本模块]  │  │             │  │                 │   │
│  └─────┬─────┘  └──────┬──────┘  └────────┬────────┘   │
│        └───────────────┼──────────────────┘            │
│                        │                                │
│              ┌─────────▼─────────┐                      │
│              │   Integration     │                      │
│              │      Layer        │                      │
│              └───────────────────┘                      │
└─────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的 (Feature Purposes)

### 2.1 呼吸检测 (Breathing Detection)

**目的：** 检测幸存者的呼吸模式，这是最重要的生命体征指标。

**技术原理：**
- 呼吸引起胸部周期性运动(~10mm)，调制WiFi信号幅度
- 检测频率范围：0.1-0.67 Hz (对应6-40次呼吸/分钟)
- 使用FFT频谱分析识别主导频率

**呼吸模式分类：**
| 类型 | 描述 | 检测标准 |
|------|------|----------|
| Normal | 正常呼吸 | 12-20 BPM，规律 |
| Shallow | 浅呼吸 | < 10 BPM 或规律但微弱 |
| Labored | 呼吸困难 | > 30 BPM |
| Irregular | 不规律呼吸 | 规律性 < 0.4 |
| Agonal | 濒死喘息 | < 6 BPM 且不规律 |
| Apnea | 呼吸暂停 | 无检测到呼吸信号 |

### 2.2 心跳检测 (Heartbeat Detection)

**目的：** 检测心跳信号，提供高置信度的生命确认。

**技术挑战：**
- 心跳引起的胸部运动极小(~0.5mm)，远低于呼吸
- 频率较高(0.8-3.3 Hz = 48-200 BPM)，易被呼吸谐波掩盖
- 信噪比低，检测难度大

**技术实现：**
- 使用micro-Doppler分析相位变化
- 带阻滤波器(notch filter)去除呼吸基频和谐波
- 高通滤波器(0.8 Hz)隔离心跳频段
- Blackman窗函数提高频率分辨率

### 2.3 运动分类 (Movement Classification)

**目的：** 区分不同类型的运动，评估幸存者意识和活动能力。

**运动类型：**
| 类型 | 描述 | 判断依据 |
|------|------|----------|
| None | 无运动 | 方差 < 阈值 |
| Gross | 大幅度运动(肢体、躯干) | 最大变化 > 0.5，方差大 |
| Fine | 精细运动(手指、头部) | 中等方差，低周期性 |
| Tremor | 不自主颤抖 | 高周期性，低方差 |
| Periodic | 周期性运动 | 高自相关性 |

**关键指标：**
- 信号方差(variance) - 运动强度
- 最大变化(max_change) - 运动幅度
- 周期性(periodicity) - 自相关分析
- 是否自主(is_voluntary) - 结合运动类型和信号质量

### 2.4 集成分类 (Ensemble Classification)

**目的：** 综合呼吸、心跳、运动三个信号源，输出统一的分诊建议。

**加权投票机制：**
- 呼吸权重：0.50 (最重要指标)
- 心跳权重：0.30 (高置信度确认)
- 运动权重：0.20 (辅助判断)

**分诊状态 (START协议)：**
| 状态 | 颜色 | 条件 |
|------|------|------|
| Immediate (紧急) | 红 | 濒死呼吸、呼吸过快/过慢、无呼吸但有运动 |
| Delayed (延迟) | 黄 | 正常呼吸但无运动、或呼吸略异常但有运动 |
| Minor (轻微) | 绿 | 正常呼吸 + 有自主运动 |
| Deceased (死亡) | 黑 | 无任何生命体征 |
| Unknown (未知) | 灰 | 数据不足 |

### 2.5 检测流水线 (Detection Pipeline)

**目的：** 协调各检测器，管理数据流，提供统一的检测接口。

**核心功能：**
- CSI数据缓冲管理(滑动窗口，保留最近30秒)
- 多检测器并行执行
- ML增强检测集成(可选)
- 最小数据要求检查(≥5秒数据)
- 置信度阈值过滤

---

## 3. 具体技术实现 (Technical Implementation)

### 3.1 关键数据结构

#### 3.1.1 CsiDataBuffer - CSI数据缓冲区

```rust
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,   // 幅度样本
    pub phases: Vec<f64>,       // 相位样本(已解卷)
    pub timestamps: Vec<f64>,   // 时间戳
    pub sample_rate: f64,       // 采样率(Hz)
}
```

**关键方法：**
- `add_samples()` - 添加样本，自动生成时间戳
- `has_sufficient_data(min_duration)` - 检查数据是否足够
- `duration()` - 计算数据时长
- `clear()` - 清空缓冲区

#### 3.1.2 检测配置

```rust
pub struct DetectionConfig {
    pub breathing: BreathingDetectorConfig,
    pub heartbeat: HeartbeatDetectorConfig,
    pub movement: MovementClassifierConfig,
    pub sample_rate: f64,
    pub enable_heartbeat: bool,      // 是否启用心跳检测
    pub min_confidence: f64,         // 最小置信度阈值
    pub enable_ml: bool,             // 是否启用ML增强
    pub ml_config: Option<MlDetectionConfig>,
}
```

#### 3.1.3 BreathingDetectorConfig

```rust
pub struct BreathingDetectorConfig {
    pub min_rate_bpm: f32,        // 默认: 4.0
    pub max_rate_bpm: f32,        // 默认: 40.0
    pub min_amplitude: f32,       // 默认: 0.1
    pub window_size: usize,       // 默认: 512
    pub window_overlap: f32,      // 默认: 0.5
    pub confidence_threshold: f32, // 默认: 0.3
}
```

#### 3.1.4 HeartbeatDetectorConfig

```rust
pub struct HeartbeatDetectorConfig {
    pub min_rate_bpm: f32,          // 默认: 30.0
    pub max_rate_bpm: f32,          // 默认: 200.0
    pub min_signal_strength: f64,   // 默认: 0.05
    pub window_size: usize,         // 默认: 1024
    pub enhanced_processing: bool,  // 默认: true
    pub confidence_threshold: f32,  // 默认: 0.4
}
```

### 3.2 关键算法流程

#### 3.2.1 呼吸检测算法

```
输入: CSI幅度数据, 采样率
输出: BreathingPattern 或 None

1. 检查数据长度 >= window_size (512样本)
2. 应用Hanning窗函数
3. 执行FFT计算频谱
4. 在呼吸频段(0.1-0.67 Hz)寻找峰值频率
5. 计算峰值频率处的幅度
6. 检查幅度 >= min_amplitude (0.1)
7. 计算规律性(regularity):
   - 峰值功率 / 总功率
   - 考虑2x、3x谐波功率
8. 分类呼吸模式:
   - rate < 6 BPM: Agonal 或 Shallow
   - 6-10 BPM: Shallow
   - 10-30 BPM: Normal 或 Irregular
   - > 30 BPM: Labored
9. 计算置信度: 0.4 * 幅度分数 + 0.6 * 规律性分数
10. 返回 BreathingPattern 或 None
```

**代码路径：** `breathing.rs:138-184`

#### 3.2.2 心跳检测算法

```
输入: CSI相位数据, 采样率, 可选的呼吸率
输出: HeartbeatSignature 或 None

1. 检查数据长度 >= window_size (1024样本)
2. 如果已知呼吸率:
   - 应用带阻滤波器去除呼吸基频和谐波(1x, 2x, 3x)
   否则:
   - 应用高通滤波器(0.8 Hz)去除低频
3. 应用Blackman窗函数
4. 执行FFT计算micro-Doppler频谱
5. 在心跳频段(0.8-3.3 Hz)寻找峰值
6. 验证峰值是局部最大值
7. 计算心率(BPM) = 峰值频率 * 60
8. 估计心率变异性(HRV):
   - 找到-3dB带宽(半功率点)
   - 转换为BPM变化
9. 分类信号强度:
   - > 0.5: Strong
   - > 0.2: Moderate
   - > 0.1: Weak
   - 否则: VeryWeak
10. 计算置信度: 0.7 * 强度分数 + 0.3 * HRV分数
11. 返回 HeartbeatSignature 或 None
```

**代码路径：** `heartbeat.rs:140-195`

#### 3.2.3 运动分类算法

```
输入: CSI信号, 采样率
输出: MovementProfile

1. 检查数据长度 >= window_size (100样本)
2. 计算信号方差
3. 计算最大变化率
4. 计算周期性(自相关分析):
   - 对中心化的信号计算自相关
   - 找到最大相关系数
5. 判断运动类型:
   - 方差 < 阈值*0.5: None
   - 最大变化 > 0.5 且 方差大: Gross
   - 周期性高 且 方差小: Periodic
   - 周期性高 且 方差大: Tremor
   - 否则: Fine
6. 计算强度: 0.6 * 方差分数 + 0.4 * 变化分数
7. 计算运动频率(过零率/2)
8. 判断是否自主运动
9. 返回 MovementProfile
```

**代码路径：** `movement.rs:46-75`

#### 3.2.4 集成分类算法

```
输入: VitalSignsReading
输出: EnsembleResult

1. 提取各信号置信度:
   - breathing_conf = breathing.amplitude * breathing.regularity
   - heartbeat_conf = 基于信号强度的映射
   - movement_conf = 基于运动类型的映射

2. 计算加权集成置信度:
   ensemble_conf = (breathing_conf * 0.5 + heartbeat_conf * 0.3 + movement_conf * 0.2) / 总权重

3. 判断分诊状态:
   - 濒死呼吸(Agonal/Apnea) → Immediate
   - 呼吸率 < 10 或 > 30 BPM → Immediate
   - 无呼吸但有运动 → Immediate
   - 无生命体征 → Deceased
   - 正常呼吸 + 自主运动 → Minor
   - 正常呼吸 + 无运动 → Delayed
   - 置信度 < 阈值 → Unknown

4. 返回 EnsembleResult
```

**代码路径：** `ensemble.rs:83-135`

### 3.3 检测流水线流程

```
输入: CSI数据(幅度+相位)
输出: VitalSignsReading 或 None

DetectionPipeline::process_zone():
│
├─> 1. 获取读锁，检查缓冲区数据 >= 5秒
│   如果不足，返回 None
│
├─> 2. 传统信号处理检测:
│   ├─> breathing_detector.detect(amplitudes, sample_rate)
│   ├─> heartbeat_detector.detect(phases, sample_rate, breathing_rate) [如果启用]
│   └─> movement_classifier.classify(amplitudes, sample_rate)
│
├─> 3. 如果ML启用且就绪:
│   └─> enhance_with_ml(traditional_reading, buffer)
│       ├─> ml_pipeline.process(buffer)
│       ├─> 比较ML置信度 vs 传统置信度
│       └─> 选择置信度更高的结果
│
├─> 4. 检查最小置信度阈值
│   如果低于阈值，返回 None
│
└─> 5. 返回 VitalSignsReading

DetectionPipeline::add_data():
├─> 1. 获取写锁
├─> 2. 添加样本到缓冲区
└─> 3. 如果超过30秒数据，丢弃最旧数据
```

**代码路径：** `pipeline.rs:195-286`

### 3.4 压缩缓冲区 (ruvector feature)

当启用 `ruvector` feature时，提供内存高效的压缩缓冲区：

#### CompressedBreathingBuffer
- 使用 `TemporalTensorCompressor` 进行分层时间压缩
- 热数据(最近): 8-bit精度
- 温数据: 5-7-bit精度  
- 冷数据(历史): 3-bit精度
- 压缩率: 50-75% (13.4MB → 3.4-6.7MB per zone)

#### CompressedHeartbeatSpectrogram
- 每个频率bin一个压缩器
- 保留最近10秒的高精度数据
- 支持频段功率计算用于实时分诊

---

## 4. 关键代码路径与文件引用 (Key Code Paths)

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/detection/
├── mod.rs           # 模块入口，公共导出
├── pipeline.rs      # 471行 - 检测流水线
├── breathing.rs     # 407行 - 呼吸检测
├── heartbeat.rs     # 491行 - 心跳检测
├── movement.rs      # 275行 - 运动分类
└── ensemble.rs      # 327行 - 集成分类
```

### 4.2 核心类型定义位置

| 类型 | 定义文件 | 行号 |
|------|----------|------|
| `DetectionPipeline` | pipeline.rs | 144-156 |
| `CsiDataBuffer` | pipeline.rs | 89-99 |
| `DetectionConfig` | pipeline.rs | 16-34 |
| `BreathingDetector` | breathing.rs | 118-120 |
| `BreathingDetectorConfig` | breathing.rs | 88-102 |
| `CompressedBreathingBuffer` | breathing.rs | 24-29 |
| `HeartbeatDetector` | heartbeat.rs | 116-118 |
| `HeartbeatDetectorConfig` | heartbeat.rs | 82-96 |
| `CompressedHeartbeatSpectrogram` | heartbeat.rs | 20-25 |
| `MovementClassifier` | movement.rs | 30-32 |
| `MovementClassifierConfig` | movement.rs | 6-16 |
| `EnsembleClassifier` | ensemble.rs | 69-71 |
| `EnsembleConfig` | ensemble.rs | 17-27 |
| `EnsembleResult` | ensemble.rs | 42-55 |
| `SignalConfidences` | ensemble.rs | 58-66 |

### 4.3 核心方法位置

| 方法 | 文件 | 行号 | 描述 |
|------|------|------|------|
| `BreathingDetector::detect` | breathing.rs | 138 | 主检测入口 |
| `BreathingDetector::compute_spectrum` | breathing.rs | 187 | FFT频谱计算 |
| `BreathingDetector::find_dominant_frequency` | breathing.rs | 217 | 峰值频率查找 |
| `BreathingDetector::classify_pattern` | breathing.rs | 289 | 呼吸模式分类 |
| `HeartbeatDetector::detect` | heartbeat.rs | 140 | 主检测入口 |
| `HeartbeatDetector::remove_breathing_component` | heartbeat.rs | 198 | 呼吸谐波滤波 |
| `HeartbeatDetector::apply_notch_filter` | heartbeat.rs | 218 | 带阻滤波器 |
| `HeartbeatDetector::compute_micro_doppler_spectrum` | heartbeat.rs | 278 | Micro-Doppler频谱 |
| `MovementClassifier::classify` | movement.rs | 46 | 主分类入口 |
| `MovementClassifier::calculate_periodicity` | movement.rs | 103 | 自相关周期性 |
| `MovementClassifier::determine_movement_type` | movement.rs | 139 | 运动类型判断 |
| `EnsembleClassifier::classify` | ensemble.rs | 83 | 集成分类入口 |
| `EnsembleClassifier::determine_triage` | ensemble.rs | 150 | 分诊状态判断 |
| `DetectionPipeline::process_zone` | pipeline.rs | 195 | 区域处理入口 |
| `DetectionPipeline::detect_from_buffer` | pipeline.rs | 289 | 缓冲区检测 |
| `DetectionPipeline::enhance_with_ml` | pipeline.rs | 227 | ML增强检测 |
| `DetectionPipeline::add_data` | pipeline.rs | 269 | 数据添加 |

### 4.4 Trait定义

```rust
// pipeline.rs:83-86
pub trait VitalSignsDetector: Send + Sync {
    fn detect(&self, csi_data: &CsiDataBuffer) -> Option<VitalSignsReading>;
}
```

`DetectionPipeline` 实现了此trait，允许不同的检测实现。

---

## 5. 依赖与外部交互 (Dependencies and External Interactions)

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `crate::domain` | 使用 VitalSignsReading, BreathingPattern, HeartbeatSignature, MovementProfile, TriageStatus, ScanZone 等域对象 |
| `crate::ml` | 集成 MlDetectionPipeline, MlDetectionConfig 用于ML增强检测 |
| `crate::DisasterConfig` | 从灾难配置创建检测配置 |
| `crate::MatError` | 错误类型转换 |

### 5.2 外部crate依赖

| Crate | 用途 |
|-------|------|
| `rustfft` | FFT频谱分析 (breathing.rs:188, heartbeat.rs:279, movement.rs等) |
| `num-complex` | 复数运算支持FFT |
| `parking_lot` | `RwLock<CsiDataBuffer>` 并发数据访问 |
| `ruvector-temporal-tensor` | 压缩缓冲区实现 (可选feature) |

### 5.3 调用方 (Callers)

| 调用模块 | 调用方式 | 用途 |
|----------|----------|------|
| `crate::DisasterResponse` | `detection_pipeline.process_zone()` | 扫描周期中执行检测 |
| `crate::DisasterResponse` | `detection_pipeline.add_data()` | 推送CSI数据 |
| `crate::ml::VitalSignsClassifier` | `CsiDataBuffer` | 特征提取输入 |
| `crate::ml::DebrisFeatures` | `CsiDataBuffer` | 特征提取输入 |
| `crate::integration::SignalAdapter` | `CsiDataBuffer` | 信号处理适配 |
| `crate::api::state` | `DetectionPipeline`, `DetectionConfig` | API状态管理 |

### 5.4 数据流

```
硬件层(ESP32/Intel 5300)
    ↓ CSI原始数据
Integration Layer (SignalAdapter)
    ↓ 幅度/相位提取
DetectionPipeline::add_data()
    ↓ 缓冲到 CsiDataBuffer
DetectionPipeline::process_zone()
    ├─→ BreathingDetector::detect()
    ├─→ HeartbeatDetector::detect() [可选]
    ├─→ MovementClassifier::classify()
    └─→ ML Pipeline::process() [可选]
    ↓
VitalSignsReading
    ↓
EnsembleClassifier::classify()
    ↓
EnsembleResult (含分诊建议)
    ↓
Survivor记录 / Alert生成
```

---

## 6. 风险、边界与改进建议 (Risks, Boundaries, and Improvements)

### 6.1 已知风险

#### 6.1.1 检测性能风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 心跳检测失败率高 | 心跳信号极弱(~0.5mm)，易被噪声掩盖 | 高灵敏度场景下可能漏检 |
| 呼吸谐波干扰 | 呼吸的2x/3x谐波可能误判为心跳 | 误检风险 |
| 多径效应 | 复杂环境下的多径传播导致信号失真 | 检测精度下降 |
| 低信噪比 | 废墟穿透导致信号衰减 | 远距离/深埋检测困难 |

#### 6.1.2 代码风险

| 风险 | 位置 | 描述 |
|------|------|------|
| 硬编码阈值 | 多处配置 | 不同环境可能需要不同阈值，当前缺乏自适应机制 |
| FFT尺寸限制 | breathing.rs:190 | `next_power_of_two()` 可能导致内存使用突增 |
| 缓冲区无界 | pipeline.rs:274-280 | 30秒滑动窗口在1000Hz采样率下存储30000个f64样本 |
| ML依赖可选 | pipeline.rs:157-161 | ML功能依赖外部模型文件，缺失时自动降级 |

### 6.2 边界条件

#### 6.2.1 输入边界

| 参数 | 最小值 | 最大值 | 说明 |
|------|--------|--------|------|
| 采样率 | > 0 | 无明确限制 | 建议100-1000 Hz |
| 数据时长 | 5秒 | 30秒(缓冲区) | <5秒拒绝检测 |
| 呼吸率 | 4 BPM | 40 BPM | 超出范围忽略 |
| 心率 | 30 BPM | 200 BPM | 超出范围忽略 |
| 幅度值 | 无限制 | 无限制 | 依赖信号强度 |

#### 6.2.2 并发边界

- `DetectionPipeline` 使用 `parking_lot::RwLock` 保护 `CsiDataBuffer`
- `add_data()` 获取写锁，`process_zone()` 获取读锁
- 支持多读单写，但长时间检测可能阻塞数据写入

### 6.3 改进建议

#### 6.3.1 短期改进

1. **自适应阈值**
   - 当前：固定阈值(min_amplitude=0.1, confidence_threshold=0.3)
   - 建议：基于信噪比动态调整阈值
   - 位置：`DetectionConfig::from_disaster_config()` 可扩展

2. **心跳检测增强**
   - 当前：简单带阻滤波去除呼吸谐波
   - 建议：实现自适应滤波器(如LMS)更好地分离呼吸和心跳
   - 位置：`heartbeat.rs:198-215`

3. **缓冲区内存优化**
   - 当前：固定30秒滑动窗口
   - 建议：根据采样率动态调整，或实现循环缓冲区
   - 位置：`pipeline.rs:269-281`

#### 6.3.2 中期改进

4. **多目标检测**
   - 当前：假设单目标检测
   - 建议：实现多 survivor 分离算法(如ICA、波束成形)
   - 影响范围：需要修改所有检测器支持多信号源

5. **时序一致性**
   - 当前：单次检测，无时间关联
   - 建议：添加时序滤波(Kalman)平滑检测结果
   - 可与 `tracking::KalmanState` 集成

6. **环境自适应**
   - 当前：固定滤波器参数
   - 建议：检测环境噪声特征，自适应调整滤波器截止频率

#### 6.3.3 长期改进

7. **深度学习集成**
   - 当前：ONNX模型支持存在但简单
   - 建议：实现端到端深度学习检测器，直接输出生命体征
   - 参考：`ml/vital_signs_classifier.rs` 的MC Dropout实现

8. **分布式检测**
   - 当前：单节点处理
   - 建议：多传感器数据融合，提高检测精度和覆盖范围
   - 依赖：`distributed` feature 已存在但未充分利用

9. **实时性能优化**
   - 当前：FFT计算在检测线程执行
   - 建议：使用GPU加速(如CUDA/cuFFT)或专用DSP
   - 依赖：`MlDetectionConfig::use_gpu` 已存在

### 6.4 测试覆盖分析

| 模块 | 测试类型 | 覆盖情况 |
|------|----------|----------|
| breathing.rs | 单元测试 | 正常/快速/噪声场景 |
| heartbeat.rs | 单元测试 | 基础检测、滤波器测试 |
| movement.rs | 单元测试 | 无运动/大幅度/周期性 |
| ensemble.rs | 单元测试 | 各分诊状态验证 |
| pipeline.rs | 单元测试 | 缓冲区、配置、检测流程 |
| 压缩缓冲区 | 条件编译测试 | ruvector feature下测试 |

**测试缺口：**
- 缺乏边界条件测试(空数据、极大/极小值)
- 缺乏并发测试(多线程add_data + process_zone)
- 缺乏长时间运行稳定性测试
- 缺乏真实CSI数据测试(当前使用合成信号)

---

## 7. 配置参数汇总

### 7.1 默认配置值

```rust
// DetectionConfig 默认值
sample_rate: 1000.0 Hz
enable_heartbeat: false
min_confidence: 0.3
enable_ml: false

// BreathingDetectorConfig 默认值
min_rate_bpm: 4.0
max_rate_bpm: 40.0
min_amplitude: 0.1
window_size: 512
window_overlap: 0.5
confidence_threshold: 0.3

// HeartbeatDetectorConfig 默认值
min_rate_bpm: 30.0
max_rate_bpm: 200.0
min_signal_strength: 0.05
window_size: 1024
enhanced_processing: true
confidence_threshold: 0.4

// MovementClassifierConfig 默认值
movement_threshold: 0.1
gross_movement_threshold: 0.5
window_size: 100
periodicity_threshold: 0.3

// EnsembleConfig 默认值
breathing_weight: 0.50
heartbeat_weight: 0.30
movement_weight: 0.20
min_ensemble_confidence: 0.3
```

### 7.2 配置继承关系

```
DisasterConfig (用户配置)
    ↓ DetectionConfig::from_disaster_config()
DetectionConfig
    ├── breathing: BreathingDetectorConfig
    ├── heartbeat: HeartbeatDetectorConfig
    ├── movement: MovementClassifierConfig
    └── ml_config: Option<MlDetectionConfig>
```

**灵敏度映射：**
- `sensitivity > 0.7` → 启用心跳检测
- `confidence_threshold = 1.0 - sensitivity * 0.7`
- 检测器阈值 = `(1.0 - sensitivity) * 0.5`

---

## 8. 总结

该检测模块实现了基于WiFi CSI的生命体征检测核心功能，采用传统信号处理(FFT、滤波、频谱分析)与可选ML增强相结合的架构。模块设计遵循DDD原则，与域模型紧密集成，支持START协议兼容的分诊分类。

**核心优势：**
- 模块化设计，各检测器独立可替换
- 支持ML增强，可随数据积累提升性能
- 内存优化支持(ruvector压缩)
- 完善的置信度评估机制

**主要限制：**
- 心跳检测在复杂环境下可靠性有限
- 固定阈值缺乏环境自适应能力
- 单目标假设限制多幸存者场景

**关键文件引用：**
- 主入口: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/detection/mod.rs`
- 流水线: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/detection/pipeline.rs`
- 域模型: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/vital_signs.rs`
- ML集成: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/ml/mod.rs`
