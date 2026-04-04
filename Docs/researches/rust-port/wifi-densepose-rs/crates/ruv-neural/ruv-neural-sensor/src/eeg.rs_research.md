# eeg.rs 深度研究文档

## 场景与职责

`eeg.rs` 实现脑电图（Electroencephalography）传感器接口，是 rUv Neural Sensor crate 的多模态传感器支持组件之一。该模块基于国际 10-20 电极放置系统，提供：

1. **标准 EEG 信号模拟**：生成包含 δ、θ、α、β、γ 节律的生理真实信号
2. **空间相干性建模**：通过共享源振荡器实现相邻电极间的信号相关性
3. **生理伪影模拟**：包括眼电伪影（眨眼）、肌电伪影（颞部肌肉）和工频干扰
4. **阻抗监测**：支持电极阻抗测量和质量评估

作为与 NV Diamond 磁强计和 OPM 光泵磁强计并列的传感器类型，EEG 提供电生理测量对比/备用方案，尽管其灵敏度（~1000 fT/sqrt(Hz) 等效）远低于量子磁强计。

## 功能点目的

### 1. EegConfig 配置结构

```rust
pub struct EegConfig {
    pub num_channels: usize,           // 通道数量（默认 21）
    pub sample_rate_hz: f64,          // 采样率（默认 256 Hz）
    pub labels: Vec<String>,          // 电极标签（Fp1, Fz, Cz...）
    pub positions: Vec<[f64; 3]>,     // 头坐标系位置（单位：米）
    pub reference: String,            // 参考电极（默认 A1）
    pub impedances_kohm: Vec<Option<f64>>, // 每通道阻抗（kΩ）
}
```

**设计目的**：
- 完整描述 EEG 采集系统的硬件配置
- 支持标准 10-20 系统（21 通道）和自定义配置
- 阻抗监测用于实时质量控制（< 5 kΩ 为可接受）

### 2. EegArray 传感器实现

核心结构，实现 `SensorSource` trait，提供统一的传感器数据读取接口。

### 3. BrainSources 内部状态

```rust
struct BrainSources {
    delta_phase: f64,      // 1-4 Hz，深睡，~50 μV
    theta_phase: f64,      // 4-8 Hz，困倦，~30 μV
    alpha_phase: f64,      // 8-13 Hz，清醒放松，~40 μV
    beta_phase: f64,       // 13-30 Hz，活跃思考，~10 μV
    gamma_phase: f64,      // 30-100 Hz，认知绑定，~3 μV
    next_blink_time: f64,  // 下次眨眼时间
}
```

**设计目的**：
- 维护各频段的共享相位状态，实现空间相干性
- 模拟脑电源的空间分布特性
- 调度眨眼事件（每 4-6 秒）

### 4. 信号生成模型

| 成分 | 频率/特性 | 幅值 | 目标电极 |
|------|-----------|------|----------|
| Delta | 2 Hz | 50 μV | 全脑 |
| Theta | 6 Hz | 30 μV | 全脑 |
| Alpha | 10 Hz | 40 μV | 全脑 |
| Beta | 20 Hz | 10 μV | 全脑 |
| Gamma | 40 Hz | 3 μV | 全脑 |
| 眨眼 | 0.3s 半正弦 | ~100 μV | Fp1, Fp2 |
| 肌电 | 宽带高频 | ~5 μV RMS | T3, T4, T5, T6 |
| 工频 | 60 Hz | ~1.5 μV | 全脑 |
| 热噪声 | 白噪声 | 0.5*sqrt(Z) μV | 全脑 |

## 具体技术实现

### 关键流程

#### 信号生成流程（read_chunk）
```
输入: num_samples
  ↓
计算时间戳和采样间隔 dt
  ↓
预计算通道属性（标签、位置）
  ↓
对每个通道:
  ├─ 确定是否为额极/颞部电极
  ├─ 计算基于阻抗的噪声水平
  └─ 对每个采样点:
       ├─ 生成 5 个频段脑电信号（相位偏移实现空间变化）
       ├─ 添加眨眼伪影（额极电极）
       ├─ 添加肌电伪影（颞部电极）
       ├─ 添加工频干扰
       └─ 添加热噪声
  ↓
更新下次眨眼时间
  ↓
返回 MultiChannelTimeSeries
```

#### 空间相干性实现
```rust
// 每通道有独立的相位偏移
let ch_phase = 0.5 * ch as f64;

// 各频段使用不同比例的通道相位偏移
delta = delta_amp * sin(2π*2Hz*t + ch_phase*0.2);
theta = theta_amp * sin(2π*6Hz*t + ch_phase*0.3);
alpha = alpha_amp * sin(2π*10Hz*t + ch_phase*0.4);
beta  = beta_amp  * sin(2π*20Hz*t + ch_phase*0.6);
gamma = gamma_amp * sin(2π*40Hz*t + ch_phase*0.8);
```

**原理**：相邻通道的相位偏移差异小，产生高相关性；远距离通道差异大，相关性低。

#### 眨眼波形生成
```rust
fn blink_waveform(t_since_onset: f64) -> f64 {
    let duration = 0.3;  // 300ms 眨眼持续时间
    if t_since_onset < 0.0 || t_since_onset > duration {
        return 0.0;
    }
    let phase = PI * t_since_onset / duration;
    100.0 * phase.sin()  // 峰值 ~100 μV 的半正弦波
}
```

### 数据结构

| 结构 | 关键字段 | 说明 |
|------|----------|------|
| `EegArray` | `config: EegConfig` | 配置快照 |
| | `array: SensorArray` | 核心传感器元数据 |
| | `sample_counter: u64` | 采样计数器 |
| | `source_phases: BrainSources` | 共享振荡器状态 |
| `BrainSources` | `*_phase: f64` | 各频段相位（0-2π） |
| | `next_blink_time: f64` | 下次眨眼事件时间 |

### 算法细节

#### Box-Muller 高斯随机数生成
```rust
fn box_muller_single(rng: &mut impl rand::Rng) -> f64 {
    let u1: f64 = rng.gen::<f64>().max(1e-15);  // 避免 ln(0)
    let u2: f64 = rng.gen();
    (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos()
}
```

#### 阻抗-噪声模型
```rust
// 热噪声与阻抗平方根成正比
let noise_sigma = 0.5 * impedance.sqrt();  // μV
```

**物理依据**：电极-电解质界面的热噪声遵循 Nyquist 公式，与阻抗平方根成正比。

#### 空间相关性计算
```rust
fn spatial_correlation(&self, ch_a: usize, ch_b: usize) -> f64 {
    let d = distance(pos_a, pos_b);
    (-d / 0.05).exp()  // 5cm 长度常数的指数衰减
}
```

## 关键代码路径与文件引用

### 当前文件内引用

```
eeg.rs
├── STANDARD_10_20_LABELS (const, line 18-21)
├── standard_10_20_positions (fn, line 24-40)
├── EegConfig (struct, line 43-57)
├── EegArray (struct, line 82-90)
├── BrainSources (struct, line 93-107)
├── box_muller_single (fn, line 123-127)
├── distance (fn, line 130-132)
├── is_frontal_polar/is_temporal (fn, line 135-142)
├── EegArray::new (fn, line 144-180)
├── EegArray::read_chunk (fn, line 276-374)
└── SensorSource impl (line 263-375)
```

### 外部依赖

| 依赖项 | 位置 | 用途 |
|--------|------|------|
| `SensorSource` trait | `ruv_neural_core::traits` | 传感器接口规范 |
| `SensorArray/SensorChannel` | `ruv_neural_core::sensor` | 传感器元数据 |
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 数据输出格式 |
| `RuvNeuralError` | `ruv_neural_core::error` | 错误处理 |
| `rand` crate | 外部依赖 | 随机数生成 |
| `serde` | 外部依赖 | 配置序列化 |

### 调用方

| 调用方 | 位置 | 用途 |
|--------|------|------|
| `lib.rs` 单元测试 | `tests::eeg_sensor_source` | 验证 SensorSource 实现 |
| 潜在应用层 | `main.rs` 或下游 crate | EEG 数据采集 |

## 依赖与外部交互

### 编译依赖

```toml
[features]
eeg = []  # 由 lib.rs 条件编译控制

[dependencies]
ruv_neural_core = { workspace = true }
serde = { workspace = true }
rand = { workspace = true }
```

### 运行时数据流

```
┌─────────────────────────────────────────────────────────────┐
│                        EegArray                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │ BrainSources│    │   Config    │    │  SensorArray    │  │
│  │  (相位状态)  │    │ (阻抗/位置)  │    │   (元数据)       │  │
│  └──────┬──────┘    └──────┬──────┘    └─────────────────┘  │
│         │                  │                                 │
│         └──────────────────┼─────────────────┐               │
│                            ▼                 │               │
│                   ┌─────────────────┐       │               │
│                   │  read_chunk()   │◄──────┘               │
│                   │  (信号生成)      │                       │
│                   └────────┬────────┘                       │
│                            │                                │
│         ┌──────────────────┼──────────────────┐             │
│         ▼                  ▼                  ▼             │
│    ┌─────────┐       ┌──────────┐       ┌──────────┐       │
│    │ 脑电信号 │       │  伪影    │       │  噪声    │       │
│    │(5频段)  │       │眨眼/肌电 │       │热/工频  │       │
│    └────┬────┘       └────┬─────┘       └────┬─────┘       │
│         │                 │                  │             │
│         └─────────────────┴──────────────────┘             │
│                           │                                │
│                           ▼                                │
│              ┌─────────────────────────┐                   │
│              │   MultiChannelTimeSeries │                   │
│              │      (μV 单位)           │                   │
│              └─────────────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### 与 lib.rs 的集成

`lib.rs` 中条件编译：
```rust
#[cfg(feature = "eeg")]
pub mod eeg;
```

单元测试验证：
```rust
#[cfg(feature = "eeg")]
#[test]
fn eeg_sensor_source() {
    let config = eeg::EegConfig::default();
    let mut eeg_arr = eeg::EegArray::new(config);
    assert_eq!(eeg_arr.sensor_type(), SensorType::Eeg);
    let data = eeg_arr.read_chunk(100).expect("read_chunk failed");
    assert_eq!(data.num_channels, eeg_arr.num_channels());
}
```

## 风险、边界与改进建议

### 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 相位状态未更新 | 中 | `source_phases` 的相位值在 `read_chunk` 中未被推进，导致各 chunk 间相位不连续 |
| 固定频率假设 | 低 | 各频段使用固定频率（2/6/10/20/40 Hz），未模拟频率波动 |
| 眨眼定时确定性 | 低 | 眨眼间隔使用黄金比例 `0.618` 产生伪随机性，模式可预测 |
| 空间模型简化 | 中 | 10-20 位置使用简化球面模型，与真实头皮几何有偏差 |

### 边界条件

1. **阻抗未测量**：`impedances_kohm[ch]` 为 `None` 时，默认使用 5 kΩ（噪声偏大）
2. **通道越界**：`set_impedance` 返回 `ChannelOutOfRange` 错误
3. **时间溢出**：`sample_counter` 为 `u64`，在 256 Hz 采样率下可持续约 2.28 亿年

### 关键 Bug 识别

**相位状态未推进**：
```rust
// 当前实现：source_phases 的相位值从未更新
// 这导致每个 chunk 的信号相位从相同初始值开始
// 修复建议：在 read_chunk 末尾更新各相位

// 应在 read_chunk 末尾添加：
let chunk_duration = num_samples as f64 * dt;
self.source_phases.delta_phase += 2.0 * PI * delta_freq * chunk_duration;
// ... 对其他频段同样处理
```

### 改进建议

#### 短期改进

1. **修复相位推进**:
```rust
// 在 read_chunk 末尾添加相位更新
let chunk_duration = num_samples as f64 * dt;
self.source_phases.delta_phase += 2.0 * PI * 2.0 * chunk_duration;
self.source_phases.theta_phase += 2.0 * PI * 6.0 * chunk_duration;
self.source_phases.alpha_phase += 2.0 * PI * 10.0 * chunk_duration;
self.source_phases.beta_phase += 2.0 * PI * 20.0 * chunk_duration;
self.source_phases.gamma_phase += 2.0 * PI * 40.0 * chunk_duration;
```

2. **添加事件抖动**：
```rust
// 使用真随机而非确定性序列
use rand::distributions::{Distribution, Uniform};
let interval_dist = Uniform::new(4.0, 6.0);
self.source_phases.next_blink_time = chunk_end_time + interval_dist.sample(&mut rng);
```

#### 中期改进

3. **真实头模型**：
   - 使用 MNI 或 Colin27 标准头模型的电极位置
   - 实现基于体积传导模型的信号传播

4. **事件相关去同步（ERD）模拟**：
   - 添加任务相关的 α/β 波段抑制
   - 支持外部触发的事件模拟

5. **电极脱落检测**：
   - 基于阻抗突变的实时检测
   - 自动标记可疑通道

#### 长期改进

6. **实时 EEG 设备接口**：
   - 实现与 OpenBCI、BrainVision 等硬件的接口
   - 替换模拟器为真实数据 acquisition

7. **多参考方案**：
   - 支持多种重参考方法（平均参考、乳突参考、REST）
   - 实现 `average_reference` 的在线版本

### 测试覆盖建议

当前测试仅验证基础接口，建议补充：
- 频谱分析测试（验证各频段能量分布）
- 空间相关性测试（验证相邻电极相关性 > 远距离电极）
- 伪影检测测试（验证眨眼/肌电波形特征）
- 相位连续性测试（验证 chunk 间相位衔接）
- 阻抗质量测试（验证高阻抗通道噪声增加）
