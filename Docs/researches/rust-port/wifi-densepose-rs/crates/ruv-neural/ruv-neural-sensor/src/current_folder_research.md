# ruv-neural-sensor 代码研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/`  
**研究执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-sensor` 是 rUv Neural 脑拓扑分析系统的传感器数据采集层，负责提供统一的传感器接口，支持多种神经信号采集技术：

- **NV Diamond (氮空位钻石磁力计)**: 室温量子磁力计，灵敏度 ~10 fT/sqrt(Hz)
- **OPM (光泵磁力计)**: SERF 模式，灵敏度 ~7 fT/sqrt(Hz)，无需低温冷却
- **EEG (脑电图)**: 标准 10-20 系统，21 通道，微伏级信号
- **Simulator (模拟器)**: 合成测试数据生成，用于开发和测试

### 1.2 核心职责

1. **统一传感器抽象**: 通过 `SensorSource` trait 为所有传感器类型提供统一接口
2. **物理真实信号生成**: 模拟神经振荡（alpha/beta/gamma）、噪声特性、伪影
3. **信号质量监控**: 实时 SNR 计算、饱和检测、伪影概率评估
4. **传感器校准**: 增益/偏移校正、噪声底估计、交叉校准
5. **硬件特定处理**: OPM 串扰补偿、EEG 阻抗监测、NV Diamond ODMR 信号转换

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    ruv-neural-cli                           │
├─────────────────────────────────────────────────────────────┤
│  ruv-neural-sensor  →  ruv-neural-signal  →  ruv-neural-graph │
│  (本模块)                (信号处理)           (图构建)        │
│        ↓                       ↓                    ↓        │
│   Simulator/OPM/        Filtering/PLV/       BrainGraph      │
│   NV/EEG Array          Connectivity                        │
├─────────────────────────────────────────────────────────────┤
│  ruv-neural-mincut → ruv-neural-embed → ruv-neural-decoder  │
│  (最小割)              (嵌入生成)          (状态解码)         │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能模块概览

| 模块 | 功能特性 | 目的 |
|------|----------|------|
| `simulator` | 合成数据生成 | 开发测试、算法验证、无硬件环境模拟 |
| `nv_diamond` | NV 钻石磁力计接口 | 室温量子传感、ODMR 信号模型 |
| `opm` | 光泵磁力计接口 | SERF 模式、串扰补偿、主动屏蔽 |
| `eeg` | 脑电图接口 | 10-20 系统、阻抗监测、重参考 |
| `calibration` | 校准工具 | 增益/偏移校正、噪声底估计 |
| `quality` | 质量监控 | SNR 计算、饱和检测、伪影识别 |

### 2.2 各功能点详细目的

#### 2.2.1 Simulator (模拟器)

**目的**: 生成物理真实的合成神经磁信号，用于：
- 无硬件环境下的开发和测试
- 算法验证（已知 ground truth）
- 教学演示和系统演示

**可注入事件**:
- `Spike`: 尖峰事件，模拟神经脉冲
- `OscillationBurst`: 振荡突发，模拟癫痫样活动
- `DcShift`: DC 偏移，模拟基线漂移

#### 2.2.2 NV Diamond (氮空位钻石磁力计)

**目的**: 实现室温量子磁力计的软件接口，特点：
- 灵敏度: ~10 fT/sqrt(Hz)
- 零场分裂: 2.87 GHz
- 旋磁比: 28.024 GHz/T

**核心功能**:
- ODMR (光探测磁共振) 信号模型
- 荧光计数到磁场转换
- 1/f 粉红噪声 + 白噪声 (散粒噪声) 模拟

#### 2.2.3 OPM (光泵磁力计)

**目的**: 实现 SERF 模式光泵磁力计的软件接口，特点：
- 灵敏度: ~7 fT/sqrt(Hz)
- 无需低温冷却
- 适合可穿戴 MEG 系统

**核心功能**:
- 串扰矩阵补偿 (Gaussian elimination)
- 主动屏蔽补偿
- 工频谐波干扰模拟 (50/60 Hz)

#### 2.2.4 EEG (脑电图)

**目的**: 实现标准 EEG 系统的软件接口，特点：
- 10-20 国际标准电极放置系统 (21 通道)
- 微伏级信号 (vs 磁力计的飞特斯拉)
- 阻抗监测和重参考

**核心功能**:
- 空间相干性模拟 (指数衰减模型)
- 眼眨伪影 (Fp1/Fp2 通道)
- 肌电伪影 (颞叶通道)
- 工频噪声

#### 2.2.5 Calibration (校准)

**目的**: 提供传感器校准工具：
- 增益/偏移校正: `corrected = (raw - offset) * gain`
- 噪声底估计: RMS 计算
- 交叉校准: 线性回归对齐参考通道

#### 2.2.6 Quality (质量监控)

**目的**: 实时信号质量评估：
- SNR 估计: 基于一阶差分的噪声功率估计
- 饱和检测: 极端重复值检测
- 质量阈值: SNR < 3 dB 或伪影概率 > 0.5

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SensorSource Trait (定义于 ruv-neural-core)

```rust
pub trait SensorSource {
    fn sensor_type(&self) -> SensorType;
    fn num_channels(&self) -> usize;
    fn sample_rate_hz(&self) -> f64;
    fn read_chunk(&mut self, num_samples: usize) -> Result<MultiChannelTimeSeries>;
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/traits.rs:12-24`

#### 3.1.2 MultiChannelTimeSeries

```rust
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,      // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/signal.rs:8-20`

#### 3.1.3 SimulatedSensorArray

```rust
pub struct SimulatedSensorArray {
    num_channels: usize,              // 4-256 通道
    sample_rate_hz: f64,              // 100-10000 Hz
    noise_density_ft: f64,            // fT/sqrt(Hz)
    oscillations: Vec<OscillationComponent>,
    pending_events: Vec<SensorEvent>, // 待注入事件
    sample_counter: u64,
    array: SensorArray,
    rng: rand::rngs::ThreadRng,
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/simulator.rs:64-81`

#### 3.1.4 NvDiamondArray

```rust
pub struct NvDiamondArray {
    config: NvDiamondConfig,
    calibration: NvCalibration,
    array: SensorArray,
    sample_counter: u64,
    pink_state: Vec<PinkNoiseGen>,    // Voss-McCartney 粉红噪声生成器
}

pub struct PinkNoiseGen {
    octaves: [f64; 8],                // 8 个八度带
    counter: u32,
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/nv_diamond.rs:82-89`

#### 3.1.5 OpmArray

```rust
pub struct OpmArray {
    config: OpmConfig,
    array: SensorArray,
    sample_counter: u64,
}

pub struct OpmConfig {
    num_channels: usize,
    sample_rate_hz: f64,
    serf_mode: bool,
    channel_positions: Vec<[f64; 3]>,
    sensitivities: Vec<f64>,
    cross_talk: Vec<Vec<f64>>,        // 串扰矩阵 n×n
    active_shielding_coeffs: Vec<f64>,
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/opm.rs:18-35`

#### 3.1.6 EegArray

```rust
pub struct EegArray {
    config: EegConfig,
    array: SensorArray,
    sample_counter: u64,
    source_phases: BrainSources,      // 共享源振荡器相位
}

pub struct BrainSources {
    delta_phase: f64,     // 1-4 Hz, ~50 uV
    theta_phase: f64,     // 4-8 Hz, ~30 uV
    alpha_phase: f64,     // 8-13 Hz, ~40 uV
    beta_phase: f64,      // 13-30 Hz, ~10 uV
    gamma_phase: f64,     // 30-100 Hz, ~3 uV
    next_blink_time: f64, // 下次眼眨时间
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/eeg.rs:82-107`

### 3.2 关键算法实现

#### 3.2.1 Voss-McCartney 粉红噪声生成

**算法**: 使用 8 个八度带的随机游走，每次只更新最低变化的位

```rust
fn next(&mut self, rng: &mut impl rand::Rng) -> f64 {
    self.counter = self.counter.wrapping_add(1);
    let changed = self.counter;
    // 更新 octave i 当 bit i 从 0 翻转为 1
    for i in 0..8u32 {
        if changed & (1 << i) != 0 {
            self.octaves[i as usize] = box_muller_single(rng);
            break;  // 只更新最低变化的位
        }
    }
    let sum: f64 = self.octaves.iter().sum();
    sum / (8.0_f64).sqrt()
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/nv_diamond.rs:108-121`

**目的**: 生成 1/f 频谱特性的粉红噪声，模拟 NV Diamond 传感器的低频噪声特性

#### 3.2.2 Box-Muller 高斯随机数生成

```rust
fn box_muller_single(rng: &mut impl rand::Rng) -> f64 {
    let u1: f64 = rand::Rng::gen::<f64>(rng).max(1e-15);
    let u2: f64 = rand::Rng::gen(rng);
    (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos()
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/nv_diamond.rs:125-129`

**目的**: 将均匀分布随机数转换为高斯分布，用于白噪声生成

#### 3.2.3 OPM 串扰补偿 (Gaussian Elimination)

**问题**: 解线性系统 `cross_talk * corrected = raw`，即 `corrected = inv(cross_talk) * raw`

**实现**: 带部分主元的高斯消元法

```rust
fn solve_linear_system(matrix: &[Vec<f64>], rhs: &[f64]) -> Option<Vec<f64>> {
    // 构建增广矩阵 [A | b]
    // 前向消元 + 部分主元
    // 回代求解
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/opm.rs:208-272`

**退化处理**: 当矩阵奇异时，回退到对角缩放

#### 3.2.4 EEG 空间相干性模型

```rust
fn spatial_correlation(&self, ch_a: usize, ch_b: usize) -> f64 {
    let pos_a = self.config.positions.get(ch_a).unwrap_or(&[0.0, 0.0, 0.0]);
    let pos_b = self.config.positions.get(ch_b).unwrap_or(&[0.0, 0.0, 0.0]);
    let d = distance(pos_a, pos_b);
    (-d / 0.05).exp()  // 指数衰减，长度常数 ~5 cm
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/eeg.rs:242-248`

**目的**: 模拟相邻电极间的空间相干性

#### 3.2.5 SNR 估计

```rust
fn estimate_snr_db(signal: &[f64]) -> f64 {
    let mean = signal.iter().sum::<f64>() / signal.len() as f64;
    let variance = signal.iter().map(|x| (x - mean).powi(2)).sum::<f64>() / signal.len() as f64;
    let rms = variance.sqrt();
    
    // 噪声估计为一阶差分的标准差
    let diff_var = signal.windows(2)
        .map(|w| (w[1] - w[0]).powi(2))
        .sum::<f64>() / (n - 1) as f64;
    let noise_power = diff_var / 2.0;
    let signal_power = variance;
    
    10.0 * (signal_power / noise_power).log10()
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/quality.rs:55-81`

**目的**: 基于高频内容估计噪声功率，计算信噪比

### 3.3 信号生成流程

#### 3.3.1 NV Diamond 信号组成

```
brain_signal = alpha(50fT) + beta(20fT) + gamma(5fT)
pink_noise = PinkNoiseGen.next() * noise_floor * 2.0
white_noise = box_muller() * noise_floor * sqrt(sample_rate / 2)
output = brain_signal + pink_noise + white_noise
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/nv_diamond.rs:255-293`

#### 3.3.2 OPM 信号组成

```
brain = alpha(50fT) + beta(20fT) + gamma(5fT)
powerline = 500fT * residual * (60Hz + 2nd/3rd harmonics)
white_noise = box_muller() * sensitivity * sqrt(sample_rate / 2)
output = brain + powerline + white_noise
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/opm.rs:287-335`

#### 3.3.3 EEG 信号组成

```
brain = delta(50uV) + theta(30uV) + alpha(40uV) + beta(10uV) + gamma(3uV)
blink = 100uV * half_sine (仅 Fp1/Fp2)
muscle = 5uV * gaussian (仅颞叶)
powerline = 1.5uV * 60Hz
white_noise = 0.5 * sqrt(impedance) * gaussian
output = brain + blink + muscle + powerline + white_noise
```

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/src/eeg.rs:276-374`

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构

```
ruv-neural-sensor/src/
├── lib.rs           # 模块入口，特性门控，测试
├── simulator.rs     # 模拟器实现
├── nv_diamond.rs    # NV Diamond 实现
├── opm.rs           # OPM 实现
├── eeg.rs           # EEG 实现
├── calibration.rs   # 校准工具
└── quality.rs       # 质量监控
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号 | 说明 |
|------|------|------|------|
| SensorSource trait | `ruv-neural-core/src/traits.rs` | 12-24 | 统一传感器接口定义 |
| Simulator 实现 | `src/simulator.rs` | 83-270 | 合成数据生成 |
| NV Diamond 实现 | `src/nv_diamond.rs` | 131-294 | ODMR 信号模型 |
| OPM 实现 | `src/opm.rs` | 88-336 | SERF 模式 + 串扰补偿 |
| EEG 实现 | `src/eeg.rs` | 144-375 | 10-20 系统 |
| 校准工具 | `src/calibration.rs` | 14-60 | 增益/偏移/交叉校准 |
| 质量监控 | `src/quality.rs` | 23-95 | SNR/饱和检测 |
| 粉红噪声 | `src/nv_diamond.rs` | 92-122 | Voss-McCartney 算法 |
| 串扰求解 | `src/opm.rs` | 208-272 | 高斯消元 |
| Box-Muller | `src/nv_diamond.rs` | 125-129 | 高斯随机数 |

### 4.3 测试覆盖

**文件**: `src/lib.rs` (行 37-261)

| 测试 | 特性门控 | 验证内容 |
|------|----------|----------|
| `simulator_produces_correct_shape` | simulator | 数据形状验证 |
| `simulator_alpha_rhythm_frequency` | simulator | 10Hz alpha 峰值验证 (DFT) |
| `simulator_noise_floor` | simulator | RMS 噪声统计验证 |
| `simulator_inject_event` | simulator | 事件注入功能 |
| `calibration_apply_gain_offset` | - | 校准公式验证 |
| `calibration_cross_calibrate` | - | 线性回归验证 |
| `quality_detects_low_snr` | - | SNR 检测验证 |
| `quality_saturation_detection` | - | 饱和检测验证 |
| `nv_diamond_sensor_source` | nv_diamond | NV 传感器 trait 实现 |
| `opm_sensor_source` | opm | OPM 传感器 trait 实现 |
| `eeg_sensor_source` | eeg | EEG 传感器 trait 实现 |

**OPM 模块内测试** (`src/opm.rs` 行 338-500):
- 单位矩阵串扰 (无操作)
- 已知 3x3 串扰矩阵求解
- 奇异矩阵回退处理
- 完整时间序列串扰补偿

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
ruv-neural-sensor
├── ruv-neural-core (workspace)
│   ├── SensorSource trait
│   ├── SensorType, SensorArray, SensorChannel
│   ├── MultiChannelTimeSeries
│   └── RuvNeuralError, Result
```

### 5.2 外部依赖

**Cargo.toml** (`ruv-neural-sensor/Cargo.toml`):

| 依赖 | 用途 |
|------|------|
| `ruv-neural-core` | 核心类型和 trait |
| `serde` | 配置序列化/反序列化 |
| `serde_json` | JSON 配置支持 |
| `tracing` | 日志和追踪 |
| `rand` | 随机数生成 (噪声) |
| `num-traits` | 数值 trait |

### 5.3 特性门控

```toml
[features]
default = ["simulator"]
simulator = []      # 合成数据生成
nv_diamond = []     # NV Diamond 支持
opm = []            # OPM 支持
eeg = []            # EEG 支持
```

**编译命令示例**:
```bash
# 仅模拟器
cargo build -p ruv-neural-sensor

# 全部传感器
cargo build -p ruv-neural-sensor --features "nv_diamond,opm,eeg"

# 仅 OPM
cargo build -p ruv-neural-sensor --no-default-features --features opm
```

### 5.4 调用方

| 调用方 | 用途 |
|--------|------|
| `ruv-neural-cli` | 命令行工具传感器接口 |
| `ruv-neural-core/witness.rs` | 能力证明 (attestation) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性

**风险**: OPM 串扰矩阵求解使用 Gaussian elimination，当矩阵接近奇异时可能数值不稳定

**代码位置**: `src/opm.rs:208-272`

**缓解**: 已实现部分主元和奇异矩阵回退到对角缩放，但回退策略可能丢失通道间耦合信息

**建议**: 
- 添加条件数检查
- 使用 SVD 或正则化方法处理病态矩阵
- 添加警告日志当回退触发时

#### 6.1.2 随机数生成

**风险**: 使用 `rand::thread_rng()` 在多线程环境下可能竞争

**代码位置**: `src/simulator.rs:123`, `src/nv_diamond.rs:259`, `src/opm.rs:292`, `src/eeg.rs:281`

**建议**: 考虑使用 `rand::SeedableRng` 实现可重现的测试

#### 6.1.3 眼眨事件调度

**风险**: EEG 眼眨调度使用黄金比例 `0.618` 产生伪随机间隔，但模式可预测

**代码位置**: `src/eeg.rs:366-369`

```rust
let interval = 4.0 + (self.sample_counter as f64 * 0.618).sin().abs() * 2.0;
```

**建议**: 使用真正的随机数生成器

### 6.2 边界条件

| 边界 | 当前处理 | 潜在问题 |
|------|----------|----------|
| 空信号 | `estimate_noise_floor` 返回 0.0 | 合理 |
| 单样本 SNR | 返回 `20.0 * rms.log10()` | 噪声估计可能不准 |
| 通道越界 | 返回 `ChannelOutOfRange` 错误 | 良好 |
| 维度不匹配 | 返回 `DimensionMismatch` 错误 | 良好 |
| 负阻抗 | 未验证 | 可能导致非物理噪声模型 |
| 零采样率 | `MultiChannelTimeSeries::new` 拒绝 | 良好 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **向量化**: 当前信号生成使用逐点循环，可考虑 SIMD 优化
   ```rust
   // 当前: 逐点循环
   for s in 0..num_samples { ... }
   
   // 优化: 使用 ndarray 或 SIMD
   ```

2. **预分配**: `generate_channel` 已使用 `Vec::with_capacity`，良好

3. **避免重复计算**: EEG 中 `labels` 向量在每次 `read_chunk` 重新构建，可缓存

#### 6.3.2 功能扩展

1. **真实硬件接口**: 当前均为模拟实现，需要添加真实硬件驱动接口
   - NV Diamond: 串口/USB 通信协议
   - OPM: 专用采集卡接口
   - EEG: 标准采集设备驱动 (如 BrainVision, g.tec)

2. **实时流接口**: 添加 `async` 流接口支持实时处理
   ```rust
   pub trait StreamingSensorSource: SensorSource {
       async fn stream(&mut self) -> impl Stream<Item = Result<MultiChannelTimeSeries>>;
   }
   ```

3. **校准持久化**: 当前校准数据在内存中，需要添加加载/保存功能

#### 6.3.3 测试增强

1. **属性测试**: 使用 `proptest` 验证数值不变量
2. **基准测试**: 添加 `criterion` 基准测试信号生成性能
3. **硬件在环**: 添加模拟硬件响应的测试桩

#### 6.3.4 文档改进

1. **物理单位**: 明确标注所有物理量的单位 (fT, uV, Hz, etc.)
2. **参考论文**: 添加神经振荡模型和噪声模型的参考文献
3. **配置示例**: 提供完整的 TOML/JSON 配置示例

### 6.4 安全考虑

1. **输入验证**: 所有公共 API 已验证通道索引和维度，良好
2. **浮点异常**: 使用 `is_finite()` 检查采样率，但其他参数未验证
3. **序列化安全**: 使用 `serde`，需注意反序列化不受信任数据的风险

---

## 7. 总结

`ruv-neural-sensor` 是一个设计良好的传感器抽象层，提供了：

1. **统一的 trait 接口**: `SensorSource` 允许上层代码独立于具体传感器技术
2. **物理真实的模拟**: 包含神经振荡、噪声特性、伪影的详细模型
3. **完整的校准和质量监控**: 支持生产环境部署
4. **模块化设计**: 特性门控允许按需编译

**主要优势**:
- 清晰的架构分离
- 全面的测试覆盖
- 详细的文档注释

**需要关注**:
- 数值稳定性（OPM 串扰求解）
- 真实硬件接口缺失（当前均为模拟）
- 性能优化空间（向量化）

---

*文档结束*
