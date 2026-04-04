# ruv-neural-sensor 深度研究文档

> 研究范围：`rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor`
> 研究日期：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-sensor` 是 rUv Neural 脑拓扑分析系统的**传感器数据采集层**，负责提供统一的传感器接口，支持多种神经信号采集设备：

- **NV Diamond 磁力计**（氮空位钻石量子传感器）
- **OPM**（光泵磁力计，SERF 模式）
- **EEG**（脑电图，10-20 国际电极放置系统）
- **模拟传感器**（用于测试和开发的合成数据生成器）

### 1.2 核心职责

1. **统一抽象**：通过实现 `SensorSource` trait，为所有传感器类型提供一致的读取接口
2. **物理真实感信号生成**：为每种传感器类型生成符合物理特性的合成神经信号
3. **传感器校准**：提供增益/偏移校正和交叉校准功能
4. **信号质量监控**：实时检测信号质量（SNR、饱和、伪影概率）
5. **硬件配置管理**：管理传感器阵列的几何布局、灵敏度、采样率等元数据

### 1.3 在系统中的位置

```
┌─────────────────────────────────────────────────────────────┐
│                    ruv-neural-cli                           │
│  (simulate/pipeline/analyze commands)                       │
└───────────────────────┬─────────────────────────────────────┘
                        │ uses
┌───────────────────────▼─────────────────────────────────────┐
│                  ruv-neural-sensor                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │simulator │ │nv_diamond│ │   opm    │ │   eeg    │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
│  ┌──────────┐ ┌──────────┐                                   │
│  │calibration│ │ quality │                                   │
│  └──────────┘ └──────────┘                                   │
└───────────────────────┬─────────────────────────────────────┘
                        │ produces MultiChannelTimeSeries
┌───────────────────────▼─────────────────────────────────────┐
│                  ruv-neural-signal                          │
│  (filtering, connectivity, PLV, coherence)                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能模块概览

| 模块 | 功能 | 特征开关 | 代码文件 |
|------|------|----------|----------|
| `simulator` | 模拟传感器阵列 | `simulator` (默认) | `src/simulator.rs` |
| `nv_diamond` | NV 钻石磁力计 | `nv_diamond` | `src/nv_diamond.rs` |
| `opm` | 光泵磁力计 | `opm` | `src/opm.rs` |
| `eeg` | 脑电图 | `eeg` | `src/eeg.rs` |
| `calibration` | 传感器校准 | 始终启用 | `src/calibration.rs` |
| `quality` | 信号质量监控 | 始终启用 | `src/quality.rs` |

### 2.2 各功能点详细说明

#### 2.2.1 Simulator（模拟传感器）

**目的**：为测试和开发提供可控的合成神经磁信号数据

**功能特性**：
- 可配置通道数（4-256，自动限幅）
- 可配置采样率（100-10000 Hz，自动限幅）
- 噪声密度配置（fT/sqrt(Hz)）
- 注入 Alpha 节律（~10 Hz）
- 注入自定义振荡分量
- 注入瞬态事件（尖峰、振荡爆发、DC 偏移）

**事件类型** (`SensorEvent`)：
```rust
pub enum SensorEvent {
    Spike { channel, amplitude_ft, sample_offset },
    OscillationBurst { channel, frequency_hz, amplitude_ft, start_sample, duration_samples },
    DcShift { channel, shift_ft, start_sample },
}
```

#### 2.2.2 NV Diamond（氮空位钻石磁力计）

**目的**：模拟室温量子磁力计的信号采集

**物理模型**：
- 灵敏度：~10 fT/sqrt(Hz)
- 基于 ODMR（光探测磁共振）的信号转换
- 零场分裂频率：2.87 GHz
- NV 旋磁比：28.024 GHz/T

**噪声模型**：
- 1/f 粉红噪声（Voss-McCartney 算法，8 倍频程）
- 白噪声（散粒噪声）
- 神经振荡信号（Alpha 50fT / Beta 20fT / Gamma 5fT）

**校准数据结构** (`NvCalibration`)：
```rust
pub struct NvCalibration {
    pub sensitivity_ft_per_count: Vec<f64>,  // 每通道灵敏度
    pub noise_floor_ft: Vec<f64>,            // 每通道噪声底
    pub zfs_offset_mhz: Vec<f64>,            // 零场分裂偏移
}
```

#### 2.2.3 OPM（光泵磁力计）

**目的**：模拟 SERF 模式光泵磁力计的信号采集

**物理模型**：
- 灵敏度：~7 fT/sqrt(Hz)（SERF 模式）
- 带宽：DC ~ 200 Hz
- 神经振荡信号（Alpha/Beta/Gamma）
- 电源线干扰（50/60 Hz 及其谐波）

**高级特性**：
- **串扰补偿**：通过高斯消元法求解线性系统 `cross_talk * corrected = raw`
- **主动屏蔽**：应用补偿系数抑制环境干扰
- **部分主元消元**：处理奇异矩阵回退到对角线缩放

**配置结构** (`OpmConfig`)：
```rust
pub struct OpmConfig {
    pub num_channels: usize,
    pub sample_rate_hz: f64,
    pub serf_mode: bool,
    pub channel_positions: Vec<[f64; 3]>,    // 头盔几何
    pub sensitivities: Vec<f64>,
    pub cross_talk: Vec<Vec<f64>>,           // n×n 串扰矩阵
    pub active_shielding_coeffs: Vec<f64>,
}
```

#### 2.2.4 EEG（脑电图）

**目的**：模拟标准 10-20 系统的 EEG 信号采集

**物理模型**：
- 标准 21 通道 10-20 系统（Fp1, Fp2, F7, F3, Fz, F4, F8, T3, C3, Cz, C4, T4, T5, P3, Pz, P4, T6, O1, Oz, O2, A1）
- 单位：微伏（µV）
- 灵敏度：~1000 fT/sqrt(Hz) 等效

**信号组成**：
- 脑节律：Delta(2Hz, 50µV) / Theta(6Hz, 30µV) / Alpha(10Hz, 40µV) / Beta(20Hz, 10µV) / Gamma(40Hz, 3µV)
- 眼眨伪影（Fp1/Fp2 通道，~100µV 峰值）
- 肌肉伪影（颞叶通道 T3/T4/T5/T6）
- 电源线噪声（~1-2µV）
- 热噪声（基于阻抗模型）

**空间相干性**：
- 使用共享源振荡器相位创建通道间空间相关性
- 指数衰减的空间相关函数（长度常数 ~5cm）

#### 2.2.5 Calibration（校准）

**目的**：提供传感器校准和误差校正功能

**核心功能**：
- **通道校准**：`corrected = (raw - offset) * gain`
- **噪声底估计**：RMS 计算
- **交叉校准**：线性回归计算增益和偏移

**数据结构** (`CalibrationData`)：
```rust
pub struct CalibrationData {
    pub gains: Vec<f64>,          // 每通道增益因子
    pub offsets: Vec<f64>,        // 每通道 DC 偏移
    pub noise_floors: Vec<f64>,   // 每通道噪声底估计
}
```

#### 2.2.6 Quality（质量监控）

**目的**：实时监控多通道信号质量

**质量指标** (`SignalQuality`)：
```rust
pub struct SignalQuality {
    pub snr_db: f64,                    // 信噪比（dB）
    pub artifact_probability: f64,      // 伪影污染概率 [0,1]
    pub saturated: bool,                // 是否饱和/削波
}
```

**阈值判断**：
- SNR < 3 dB 或 artifact_probability > 0.5 视为低于阈值

**SNR 估计方法**：
- 信号功率：信号方差
- 噪声功率：一阶差分方差 / 2（捕获高频内容）

**饱和检测**：
- 检测极端重复值（最大值 99.9% 阈值以上样本占比 > 10%）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 传感器数据读取流程

```rust
// 统一接口 via SensorSource trait
pub trait SensorSource {
    fn sensor_type(&self) -> SensorType;
    fn num_channels(&self) -> usize;
    fn sample_rate_hz(&self) -> f64;
    fn read_chunk(&mut self, num_samples: usize) -> Result<MultiChannelTimeSeries>;
}
```

**数据流**：
1. 调用 `read_chunk(num_samples)` 请求数据块
2. 计算时间戳：`timestamp = sample_counter / sample_rate_hz`
3. 逐通道生成样本（物理模型 + 噪声 + 事件注入）
4. 更新 `sample_counter`
5. 返回 `MultiChannelTimeSeries`

#### 3.1.2 NV Diamond 信号生成流程

```
对于每个样本：
  1. 计算脑信号：
     - Alpha: 50fT * sin(2π*10*t + 0.3*ch)
     - Beta: 20fT * sin(2π*20*t + 0.7*ch)
     - Gamma: 5fT * sin(2π*40*t + 1.1*ch)
  2. 生成粉红噪声（Voss-McCartney 算法）
  3. 生成白噪声（Box-Muller 变换）
  4. 求和输出
```

**Voss-McCartney 粉红噪声算法**：
```rust
fn next(&mut self, rng: &mut impl rand::Rng) -> f64 {
    self.counter = self.counter.wrapping_add(1);
    let changed = self.counter;
    // 当第 i 位从 0 翻转到 1 时更新第 i 个倍频程
    for i in 0..8u32 {
        if changed & (1 << i) != 0 {
            self.octaves[i as usize] = box_muller_single(rng);
            break; // 只更新最低改变的位
        }
    }
    let sum: f64 = self.octaves.iter().sum();
    sum / (8.0_f64).sqrt()  // 归一化
}
```

#### 3.1.3 OPM 串扰补偿流程

```
输入：原始数据向量 raw[channels]
1. 验证维度匹配
2. 尝试求解线性系统：cross_talk * corrected = raw
   - 使用带部分主元的高斯消元法
   - 如果矩阵奇异（主元 < 1e-12），返回 None
3. 如果求解成功：raw = corrected
4. 如果求解失败（回退）：
   - 对角线缩放：raw[i] /= cross_talk[i][i]
```

**高斯消元实现细节**：
- 构建增广矩阵 `[A | b]`
- 前向消元：部分主元选择（列中最大绝对值）
- 回代求解
- 数值稳定性阈值：1e-12

#### 3.1.4 EEG 信号生成流程

```
对于每个通道的每个样本：
  1. 脑节律（5 个频段正弦叠加）
  2. 眼眨伪影（仅 Fp1/Fp2，半正弦波形，~300ms 持续时间）
  3. 肌肉伪影（仅颞叶通道，高斯噪声突发）
  4. 电源线噪声（60Hz 正弦 + 2次/3次谐波）
  5. 白噪声（基于阻抗的热噪声模型）
```

**眼眨波形**：
```rust
fn blink_waveform(t_since_onset: f64) -> f64 {
    let duration = 0.3; // 300ms
    if t_since_onset < 0.0 || t_since_onset > duration {
        return 0.0;
    }
    let phase = PI * t_since_onset / duration;
    100.0 * phase.sin() // 峰值 ~100µV
}
```

**眨眼调度**：
- 首次眨眼：~4 秒
- 后续眨眼间隔：4-6 秒（使用黄金比例偏移实现伪随机性）

### 3.2 关键数据结构

#### 3.2.1 核心依赖类型（来自 ruv-neural-core）

```rust
// 传感器类型枚举
pub enum SensorType {
    NvDiamond,
    Opm,
    Eeg,
    SquidMeg,
    AtomInterferometer,
}

// 传感器通道元数据
pub struct SensorChannel {
    pub id: usize,
    pub sensor_type: SensorType,
    pub position: [f64; 3],           // 头坐标系位置（米）
    pub orientation: [f64; 3],        // 单位法向量
    pub sensitivity_ft_sqrt_hz: f64,  // fT/sqrt(Hz)
    pub sample_rate_hz: f64,
    pub label: String,
}

// 传感器阵列
pub struct SensorArray {
    pub channels: Vec<SensorChannel>,
    pub sensor_type: SensorType,
    pub name: String,
}

// 多通道时间序列
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,          // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,         // Unix 时间戳
}
```

#### 3.2.2 模块内部数据结构

**SimulatedSensorArray** (`src/simulator.rs`):
```rust
pub struct SimulatedSensorArray {
    num_channels: usize,              // 4-256
    sample_rate_hz: f64,              // 100-10000 Hz
    noise_density_ft: f64,            // 噪声密度 fT/sqrt(Hz)
    oscillations: Vec<OscillationComponent>, // 背景振荡
    pending_events: Vec<SensorEvent>, // 待注入事件
    sample_counter: u64,
    array: SensorArray,
    rng: rand::rngs::ThreadRng,
}
```

**NvDiamondArray** (`src/nv_diamond.rs`):
```rust
pub struct NvDiamondArray {
    config: NvDiamondConfig,
    calibration: NvCalibration,
    array: SensorArray,
    sample_counter: u64,
    pink_state: Vec<PinkNoiseGen>,    // 每通道粉红噪声状态
}

struct PinkNoiseGen {
    octaves: [f64; 8],                // 8 倍频程状态
    counter: u32,
}
```

**OpmArray** (`src/opm.rs`):
```rust
pub struct OpmArray {
    config: OpmConfig,
    array: SensorArray,
    sample_counter: u64,
}
```

**EegArray** (`src/eeg.rs`):
```rust
pub struct EegArray {
    config: EegConfig,
    array: SensorArray,
    sample_counter: u64,
    source_phases: BrainSources,      // 共享源振荡器相位
}

struct BrainSources {
    delta_phase: f64,                 // 1-4 Hz
    theta_phase: f64,                 // 4-8 Hz
    alpha_phase: f64,                 // 8-13 Hz
    beta_phase: f64,                  // 13-30 Hz
    gamma_phase: f64,                 // 30-100 Hz
    next_blink_time: f64,             // 下次眨眼时间
}
```

### 3.3 协议与接口

#### 3.3.1 序列化支持

所有配置结构都实现了 `serde::Serialize` 和 `serde::Deserialize`：
- `NvDiamondConfig` / `NvCalibration`
- `OpmConfig`
- `EegConfig`
- `SensorEvent`（用于事件注入）

#### 3.3.2 错误处理

使用 `ruv_neural_core::error` 模块的统一错误类型：
```rust
pub enum RuvNeuralError {
    Sensor(String),
    DimensionMismatch { expected: usize, got: usize },
    ChannelOutOfRange { channel: usize, max: usize },
    // ...
}
```

#### 3.3.3 特征开关

Cargo.toml 特征定义：
```toml
[features]
default = ["simulator"]
simulator = []
nv_diamond = []
opm = []
eeg = []
```

模块条件编译：
```rust
#[cfg(feature = "simulator")]
pub mod simulator;
#[cfg(feature = "nv_diamond")]
pub mod nv_diamond;
#[cfg(feature = "opm")]
pub mod opm;
#[cfg(feature = "eeg")]
pub mod eeg;
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-sensor/
├── Cargo.toml                    # 包配置和特征定义
├── src/
│   ├── lib.rs                    # 模块导出和单元测试
│   ├── simulator.rs              # 模拟传感器实现
│   ├── nv_diamond.rs             # NV 钻石磁力计实现
│   ├── opm.rs                    # OPM 实现
│   ├── eeg.rs                    # EEG 实现
│   ├── calibration.rs            # 校准工具
│   └── quality.rs                # 质量监控
```

### 4.2 关键代码路径

#### 4.2.1 传感器 trait 实现路径

| 传感器 | SensorSource 实现 | 核心生成方法 |
|--------|-------------------|--------------|
| Simulator | `src/lib.rs:244-269` | `generate_channel()` @ `src/simulator.rs:165-241` |
| NV Diamond | `src/nv_diamond.rs:242-294` | `brain_signal_ft()` @ `src/nv_diamond.rs:226-239` |
| OPM | `src/opm.rs:274-336` | `read_chunk()` @ `src/opm.rs:287-335` |
| EEG | `src/eeg.rs:263-375` | `read_chunk()` @ `src/eeg.rs:276-374` |

#### 4.2.2 关键算法实现位置

| 算法 | 位置 | 行号 |
|------|------|------|
| Voss-McCartney 粉红噪声 | `src/nv_diamond.rs` | 92-122 |
| Box-Muller 高斯变换 | `src/nv_diamond.rs` | 125-129 |
| 高斯消元（串扰补偿） | `src/opm.rs` | 204-272 |
| 线性回归交叉校准 | `src/calibration.rs` | 35-60 |
| SNR 估计 | `src/quality.rs` | 55-81 |
| 饱和检测 | `src/quality.rs` | 84-95 |

#### 4.2.3 测试覆盖

`src/lib.rs` 中的单元测试（37-261 行）：
- `simulator_produces_correct_shape` - 验证数据形状
- `simulator_alpha_rhythm_frequency` - 验证 Alpha 频率峰值
- `simulator_noise_floor` - 验证噪声统计特性
- `simulator_inject_event` - 验证事件注入
- `calibration_apply_gain_offset` - 校准算术
- `calibration_cross_calibrate` - 交叉校准
- `quality_detects_low_snr` - SNR 检测
- `quality_saturation_detection` - 饱和检测

`src/opm.rs` 中的模块测试（338-500 行）：
- `identity_cross_talk_is_noop` - 恒等矩阵无变化
- `known_3x3_cross_talk_solution` - 已知解验证
- `singular_matrix_falls_back_to_diagonal` - 奇异矩阵回退
- `full_cross_talk_compensation_time_series` - 完整时序补偿

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
ruv-neural-sensor
│
├─► ruv-neural-core (workspace)
│   ├─► error::{Result, RuvNeuralError}
│   ├─► sensor::{SensorArray, SensorChannel, SensorType}
│   ├─► signal::MultiChannelTimeSeries
│   └─► traits::SensorSource
```

### 5.2 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `serde` | 配置序列化/反序列化 | workspace |
| `serde_json` | JSON 支持 | workspace |
| `rand` | 随机噪声生成 | workspace |
| `num-traits` | 数值 trait | workspace |
| `tracing` | 日志/追踪 | workspace |

### 5.3 调用方（消费者）

| 调用方 | 使用方式 | 位置 |
|--------|----------|------|
| `ruv-neural-cli` | `SimulatedSensorArray` 用于 pipeline/simulate | `ruv-neural-cli/src/commands/pipeline.rs:29-33` |
| `ruv-neural-cli` | `SimulatedSensorArray` 用于 simulate 命令 | `ruv-neural-cli/src/commands/simulate.rs` |
| 集成测试 | 所有传感器类型的 trait 测试 | `tests/integration.rs:56-87` |

### 5.4 数据流向

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  SensorSource   │────►│ MultiChannelTime │────►│  ruv-neural-    │
│  implementors   │     │    Series        │     │    signal       │
│  (this crate)   │     │ (ruv-neural-core)│     │ (filter/PLV)    │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                        │
                                                        ▼
                                                ┌─────────────────┐
                                                │  BrainGraph     │
                                                │ (ruv-neural-    │
                                                │    graph)       │
                                                └─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性

**风险**：高斯消元中的硬编码阈值
```rust
if max_abs < 1e-12 { return None; }  // src/opm.rs:242
```
- 对于大规模传感器阵列（>128 通道），此阈值可能过于严格或宽松
- 条件数高的矩阵可能导致数值误差

**建议**：
- 使阈值可配置
- 考虑使用 LU 分解或 SVD 替代高斯消元
- 添加条件数检查和警告

#### 6.1.2 随机数生成

**风险**：`rand::thread_rng()` 的线程安全性
- 当前实现每个 `read_chunk` 调用都创建新的 RNG 状态
- 可能导致可重复性问题

**建议**：
- 添加可选的种子参数用于可重复模拟
- 考虑使用确定性 RNG 进行测试

#### 6.1.3 阻抗模型简化

**风险**：EEG 热噪声模型过于简化
```rust
let noise_sigma = 0.5 * impedance.sqrt();  // src/eeg.rs:319
```
- 实际 EEG 噪声模型更复杂（包括电极极化、放大器噪声等）

**建议**：
- 添加更复杂的噪声模型选项
- 参考国际 10-20 系统标准添加真实阻抗范围验证

### 6.2 边界情况

#### 6.2.1 已处理的边界

| 边界 | 处理方式 |
|------|----------|
| 通道数越界 | `clamp(4, 256)` @ `simulator.rs:90` |
| 采样率越界 | `clamp(100.0, 10000.0)` @ `simulator.rs:91` |
| 空信号 | 早期返回 0.0 @ `calibration.rs:24-26` |
| 矩阵奇异 | 回退到对角线缩放 @ `opm.rs:143-151` |
| 通道索引越界 | `RuvNeuralError::ChannelOutOfRange` |

#### 6.2.2 未处理的边界

| 边界 | 风险 | 建议 |
|------|------|------|
| 极大的 num_samples | 内存分配失败 | 添加最大块大小限制 |
| NaN/Inf 输入 | 传播污染 | 添加输入验证 |
| 负阻抗值 | 物理无意义 | 添加范围验证 |
| 零采样率 | 除零错误 | `MultiChannelTimeSeries::new` 已验证 |

### 6.3 改进建议

#### 6.3.1 功能增强

1. **实时数据流支持**
   - 当前 `read_chunk` 是拉取模型
   - 建议添加异步流接口（`Stream<Item=MultiChannelTimeSeries>`）

2. **硬件接口抽象**
   - 当前仅支持模拟数据
   - 建议添加实际硬件驱动接口（通过 `embedded-hal`）

3. **校准持久化**
   - 添加校准数据加载/保存到文件
   - 支持自动校准流程

4. **多模态融合**
   - 添加同时采集多种传感器类型的支持
   - 时间同步机制

#### 6.3.2 性能优化

1. **SIMD 优化**
   - 信号生成循环可使用 SIMD 向量化
   - 考虑使用 `ndarray` 替代 `Vec<Vec<f64>>`

2. **内存池**
   - 频繁的 `read_chunk` 调用导致重复分配
   - 使用对象池重用缓冲区

3. **并行生成**
   - 通道间独立，可使用 `rayon` 并行化

#### 6.3.3 代码质量

1. **文档完善**
   - 添加更多物理模型参考（论文引用）
   - 添加单位注释（fT vs µV）

2. **测试覆盖**
   - 添加属性测试（proptest）
   - 添加基准测试（criterion）

3. **错误信息**
   - 添加更多上下文到错误消息
   - 使用 `thiserror` 的 `#[error(transparent)]`

### 6.4 安全考虑

| 方面 | 评估 | 说明 |
|------|------|------|
| 内存安全 | ✅ 安全 | 纯 Rust 实现，无 unsafe 代码 |
| 数值溢出 | ⚠️ 低风险 | 使用 f64，指数范围大 |
| 除零 | ✅ 已处理 | 多处检查 `abs() < 1e-15` |
| 资源耗尽 | ⚠️ 需关注 | 大块分配可能导致 OOM |

---

## 7. 总结

`ruv-neural-sensor` 是一个设计良好的传感器抽象层，为 rUv Neural 系统提供了：

1. **清晰的 trait 抽象**：`SensorSource` 统一了不同传感器类型的接口
2. **物理真实的模拟**：每种传感器都有基于物理特性的信号模型
3. **实用的校准和质量监控**：支持实际应用场景
4. **模块化的特征系统**：允许按需编译特定传感器支持

主要技术亮点：
- Voss-McCartney 粉红噪声算法实现
- 带部分主元的高斯消元用于串扰补偿
- 空间相干性建模的 EEG 信号生成
- 完整的单元测试覆盖

主要改进空间：
- 数值稳定性阈值可配置化
- 异步流接口支持
- 实际硬件驱动集成
- SIMD/并行优化

---

*文档生成时间：2026-04-05*
*研究范围：代码、配置、测试、依赖上下文*
