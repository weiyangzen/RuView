# ruv-neural-sensor Cargo.toml 深度研究文档

> **研究目标**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/Cargo.toml`  
> **研究范围**: 代码、配置、测试、依赖关系及实现上下文  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与作用

`ruv-neural-sensor` 是 rUv Neural 脑拓扑分析系统的**传感器数据采集层**，负责为神经磁信号处理管道提供统一的数据源接口。该 crate 位于 ruv-neural workspace 的传感器模块层，是数据流的起点。

```
数据流架构:
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ ruv-neural-     │ --> │ ruv-neural-      │ --> │ ruv-neural-     │
│ sensor          │     │ signal           │     │ graph           │
│ (数据采集)       │     │ (信号处理)        │     │ (图构建)         │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        |                                               |
        v                                               v
   Simulator/OPM/EEG/NV                          ruv-neural-mincut
   (多源传感器支持)                                (拓扑分析)
```

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **多源传感器支持** | 支持 NV Diamond 磁强计、OPM SERF 磁强计、EEG 脑电图、模拟传感器 |
| **统一接口抽象** | 通过 `SensorSource` trait 为上层提供统一的传感器访问接口 |
| **信号质量监控** | 实时 SNR 计算、饱和检测、伪影概率评估 |
| **校准管理** | 增益/偏移校正、噪声基底估计、交叉校准 |
| **特征门控编译** | 通过 Cargo features 实现条件编译，支持嵌入式场景裁剪 |

### 1.3 工作空间上下文

该 crate 属于独立的 ruv-neural workspace（`rust-port/wifi-densepose-rs/crates/ruv-neural/`），与 wifi-densepose 主 workspace 分离：

```toml
# ruv-neural workspace 成员
members = [
    "ruv-neural-core",      # 核心类型与 trait
    "ruv-neural-sensor",    # 本 crate - 传感器层
    "ruv-neural-signal",    # 信号处理层 (调用方)
    "ruv-neural-graph",     # 图构建层
    "ruv-neural-mincut",    # 最小割分析
    "ruv-neural-embed",     # 嵌入生成
    "ruv-neural-memory",    # 记忆存储
    "ruv-neural-decoder",   # 状态解码
    "ruv-neural-esp32",     # 嵌入式支持
    "ruv-neural-viz",       # 可视化
    "ruv-neural-cli",       # CLI 工具 (主要调用方)
]
```

---

## 2. 功能点目的

### 2.1 Feature 设计

```toml
[features]
default = ["simulator"]
simulator = []
nv_diamond = []
opm = []
eeg = []
```

| Feature | 目的 | 适用场景 |
|---------|------|---------|
| `simulator` (默认) | 合成测试数据生成，支持算法验证与 CI 测试 | 开发、测试、演示 |
| `nv_diamond` | 氮空位金刚石量子磁强计，~10 fT/√Hz 灵敏度 | 实验室量子传感 |
| `opm` | SERF 光泵磁强计，~7 fT/√Hz 灵敏度 | 可穿戴 MEG 系统 |
| `eeg` | 10-20 系统脑电图，μV 级电压测量 | 临床对比/备用方案 |

**设计意图**: 通过 feature 门控实现**零成本抽象**，嵌入式场景可仅启用必要传感器，减少代码体积。

### 2.2 模块功能矩阵

| 模块 | 功能目的 | 技术特点 |
|------|---------|---------|
| `simulator` | 生成带神经振荡特征(α/β/γ)的合成 MEG 数据 | Box-Muller 高斯噪声、可注入事件 |
| `nv_diamond` | ODMR 光探测磁共振信号模型 | Voss-McCartney 粉红噪声、零场分裂校准 |
| `opm` | SERF 模式磁强计，含串扰补偿 | 高斯消元解线性系统、主动屏蔽 |
| `eeg` | 标准 10-20 电极系统 | 空间相干性建模、眼动/肌电伪影模拟 |
| `calibration` | 传感器校准与归一化 | 线性回归交叉校准、噪声基底估计 |
| `quality` | 实时信号质量评估 | 一阶差分噪声估计、饱和检测 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 传感器事件枚举 (simulator.rs)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum SensorEvent {
    Spike {                      // 尖峰事件 (神经发放)
        channel: usize,
        amplitude_ft: f64,       // 飞特斯拉幅度
        sample_offset: usize,
    },
    OscillationBurst {           // 振荡爆发
        channel: usize,
        frequency_hz: f64,
        amplitude_ft: f64,
        start_sample: usize,
        duration_samples: usize,
    },
    DcShift {                    // 直流漂移
        channel: usize,
        shift_ft: f64,
        start_sample: usize,
    },
}
```

**用途**: 允许测试代码向模拟数据流注入特定神经事件，用于验证下游检测算法。

#### 3.1.2 信号质量结构 (quality.rs)

```rust
pub struct SignalQuality {
    pub snr_db: f64,                    // 信噪比 (dB)
    pub artifact_probability: f64,      // 伪影概率 [0,1]
    pub saturated: bool,                // 饱和标志
}

impl SignalQuality {
    pub fn below_threshold(&self) -> bool {
        self.snr_db < 3.0 || self.artifact_probability > 0.5
    }
}
```

**阈值逻辑**: SNR < 3dB 或伪影概率 > 50% 视为信号质量不合格。

#### 3.1.3 校准数据结构 (calibration.rs)

```rust
pub struct CalibrationData {
    pub gains: Vec<f64>,           // 每通道增益因子
    pub offsets: Vec<f64>,         // 每通道 DC 偏移
    pub noise_floors: Vec<f64>,    // 每通道噪声基底 (fT RMS)
}

// 校准公式: corrected = (raw - offset) * gain
pub fn calibrate_channel(raw: f64, channel: usize, cal: &CalibrationData) -> f64 {
    let offset = cal.offsets.get(channel).copied().unwrap_or(0.0);
    let gain = cal.gains.get(channel).copied().unwrap_or(1.0);
    (raw - offset) * gain
}
```

#### 3.1.4 OPM 配置与串扰矩阵 (opm.rs)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct OpmConfig {
    pub num_channels: usize,
    pub sample_rate_hz: f64,
    pub serf_mode: bool,                    // SERF 模式开关
    pub channel_positions: Vec<[f64; 3]>,   // 3D 位置 (米)
    pub sensitivities: Vec<f64>,            // fT/√Hz 灵敏度
    pub cross_talk: Vec<Vec<f64>>,          // n×n 串扰矩阵
    pub active_shielding_coeffs: Vec<f64>,  // 主动屏蔽系数
}
```

### 3.2 关键算法实现

#### 3.2.1 SNR 估计 (quality.rs)

```rust
fn estimate_snr_db(signal: &[f64]) -> f64 {
    let mean = signal.iter().sum::<f64>() / signal.len() as f64;
    let variance = signal.iter().map(|x| (x - mean).powi(2)).sum::<f64>() 
                   / signal.len() as f64;
    
    // 噪声估计: 一阶差分方差 (捕获高频成分)
    let diff_var = signal.windows(2)
        .map(|w| (w[1] - w[0]).powi(2))
        .sum::<f64>() / (signal.len() - 1) as f64;
    let noise_power = diff_var / 2.0;
    
    10.0 * (variance / noise_power).log10()  // 转换为 dB
}
```

**原理**: 利用一阶差分对高频噪声敏感的特性，分离信号功率与噪声功率。

#### 3.2.2 交叉校准线性回归 (calibration.rs)

```rust
pub fn cross_calibrate(reference: &[f64], target: &[f64]) -> (f64, f64) {
    let n = reference.len().min(target.len());
    let mean_r = reference[..n].iter().sum::<f64>() / n as f64;
    let mean_t = target[..n].iter().sum::<f64>() / n as f64;
    
    // 最小二乘估计
    let mut num = 0.0;
    let mut den = 0.0;
    for i in 0..n {
        let dr = reference[i] - mean_r;
        let dt = target[i] - mean_t;
        num += dr * dt;
        den += dt * dt;
    }
    
    let gain = num / den;
    let offset = mean_r - gain * mean_t;
    (gain, offset)  // target * gain + offset ≈ reference
}
```

#### 3.2.3 OPM 串扰补偿 (opm.rs)

```rust
pub fn compensate_cross_talk(&self, raw: &mut [f64]) -> Result<()> {
    // 解线性系统: cross_talk * corrected = raw
    // 即: corrected = inv(cross_talk) * raw
    if let Some(corrected) = solve_linear_system(&self.config.cross_talk, raw) {
        raw.copy_from_slice(&corrected);
    } else {
        // 矩阵奇异时回退到对角缩放
        for (i, val) in raw.iter_mut().enumerate() {
            let diag = self.config.cross_talk[i][i];
            if diag.abs() > 1e-15 {
                *val /= diag;
            }
        }
    }
    Ok(())
}
```

**算法**: 高斯消元法求解线性系统，带部分主元选取 (partial pivoting)。

#### 3.2.4 Voss-McCartney 粉红噪声 (nv_diamond.rs)

```rust
#[derive(Debug, Clone)]
struct PinkNoiseGen {
    octaves: [f64; 8],    // 8 个倍频程状态
    counter: u32,
}

impl PinkNoiseGen {
    fn next(&mut self, rng: &mut impl rand::Rng) -> f64 {
        self.counter = self.counter.wrapping_add(1);
        let changed = self.counter;
        
        // 当第 i 位翻转时更新第 i 个倍频程
        for i in 0..8u32 {
            if changed & (1 << i) != 0 {
                self.octaves[i as usize] = box_muller_single(rng);
                break;  // 仅更新最低翻转位
            }
        }
        
        let sum: f64 = self.octaves.iter().sum();
        sum / (8.0_f64).sqrt()  // 归一化
    }
}
```

**用途**: 生成 1/f 频谱特征的粉红噪声，模拟 NV Diamond 传感器的低频噪声特性。

### 3.3 核心 Trait 实现

所有传感器类型均实现 `SensorSource` trait（定义于 `ruv-neural-core`）：

```rust
// ruv-neural-core/src/traits.rs
pub trait SensorSource {
    fn sensor_type(&self) -> SensorType;
    fn num_channels(&self) -> usize;
    fn sample_rate_hz(&self) -> f64;
    fn read_chunk(&mut self, num_samples: usize) -> Result<MultiChannelTimeSeries>;
}
```

**实现者**:
- `SimulatedSensorArray` (simulator.rs)
- `NvDiamondArray` (nv_diamond.rs)
- `OpmArray` (opm.rs)
- `EegArray` (eeg.rs)

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构

```
ruv-neural-sensor/src/
├── lib.rs           # 模块聚合、re-exports、集成测试 (261 行)
├── simulator.rs     # 模拟传感器实现 (270 行)
├── nv_diamond.rs    # NV Diamond 磁强计 (294 行)
├── opm.rs           # OPM SERF 磁强计 (500 行)
├── eeg.rs           # EEG 10-20 系统 (375 行)
├── calibration.rs   # 校准工具 (60 行)
└── quality.rs       # 质量监控 (95 行)
```

### 4.2 关键代码路径

| 功能 | 文件路径 | 关键函数/结构 |
|------|---------|--------------|
| 模拟数据生成 | `src/simulator.rs:165-241` | `SimulatedSensorArray::generate_channel()` |
| 传感器事件注入 | `src/simulator.rs:146-149` | `SimulatedSensorArray::inject_event()` |
| SNR 计算 | `src/quality.rs:55-81` | `estimate_snr_db()` |
| 饱和检测 | `src/quality.rs:84-95` | `detect_saturation()` |
| 通道校准 | `src/calibration.rs:16-20` | `calibrate_channel()` |
| 交叉校准 | `src/calibration.rs:35-60` | `cross_calibrate()` |
| ODMR 场转换 | `src/nv_diamond.rs:204-217` | `NvDiamondArray::odmr_to_field()` |
| 粉红噪声生成 | `src/nv_diamond.rs:107-122` | `PinkNoiseGen::next()` |
| 串扰补偿 | `src/opm.rs:134-153` | `OpmArray::compensate_cross_talk()` |
| 高斯消元 | `src/opm.rs:208-272` | `solve_linear_system()` |
| EEG 重参考 | `src/eeg.rs:226-238` | `EegArray::average_reference()` |
| 眼动伪影 | `src/eeg.rs:252-260` | `EegArray::blink_waveform()` |

### 4.3 测试覆盖

```rust
// lib.rs 中的测试模块 (37-261 行)
#[cfg(test)]
mod tests {
    // 模拟器测试
    fn simulator_produces_correct_shape()     // 形状验证
    fn simulator_alpha_rhythm_frequency()     // α节律频率验证 (DFT)
    fn simulator_noise_floor()                // 噪声统计特性
    fn simulator_inject_event()               // 事件注入
    
    // 校准测试
    fn calibration_apply_gain_offset()        // 增益偏移应用
    fn calibration_noise_floor_estimate()     // 噪声估计
    fn calibration_cross_calibrate()          // 交叉校准
    
    // 质量监控测试
    fn quality_detects_low_snr()              // SNR 检测
    fn quality_saturation_detection()         // 饱和检测
    fn quality_alert_thresholds()             // 阈值告警
    
    // Trait 一致性测试
    fn sensor_source_trait_works()            // 模拟器 trait 实现
    fn nv_diamond_sensor_source()             // NV Diamond trait 实现
    fn opm_sensor_source()                    // OPM trait 实现
    fn eeg_sensor_source()                    // EEG trait 实现
}

// opm.rs 内嵌测试 (338-500 行)
fn identity_cross_talk_is_noop()            // 单位矩阵无操作
fn known_3x3_cross_talk_solution()          // 已知解验证
fn singular_matrix_falls_back_to_diagonal() // 奇异矩阵回退
fn solve_linear_system_basic()              // 线性系统求解
fn full_cross_talk_compensation_time_series() // 时序串扰补偿
```

---

## 5. 依赖与外部交互

### 5.1 依赖声明 (Cargo.toml)

```toml
[dependencies]
ruv-neural-core = { workspace = true }    # 核心类型与 trait
serde = { workspace = true }              # 序列化
serde_json = { workspace = true }         # JSON 支持
tracing = { workspace = true }            # 日志追踪
rand = { workspace = true }               # 随机数生成
num-traits = { workspace = true }         # 数值 trait

[dev-dependencies]
approx = { workspace = true }             # 浮点近似比较 (测试)
```

### 5.2 依赖关系图

```
ruv-neural-sensor
├── ruv-neural-core (内部 workspace 依赖)
│   ├── SensorSource trait      # 传感器接口契约
│   ├── SensorType enum         # 传感器类型标记
│   ├── SensorArray             # 传感器阵列元数据
│   ├── SensorChannel           # 单通道元数据
│   ├── MultiChannelTimeSeries  # 数据输出格式
│   └── RuvNeuralError          # 统一错误类型
├── serde/serde_json            # 配置与事件序列化
├── tracing                     # 诊断日志
├── rand                        # 噪声生成与模拟
└── num-traits                  # 泛型数值运算
```

### 5.3 调用方依赖

| 调用方 | 依赖方式 | 用途 |
|--------|---------|------|
| `ruv-neural-cli` | `workspace = true` | CLI 工具集成所有传感器 |
| `ruv-neural-signal` | 无直接依赖 | 通过 `MultiChannelTimeSeries` 接收数据 |
| `ruv-neural-core/witness.rs` | 硬编码引用 | 能力证明矩阵中的传感器能力声明 |

### 5.4 外部接口契约

**输出数据格式** (`MultiChannelTimeSeries`):

```rust
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,        // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,       // Unix 时间戳
}
```

**错误处理**: 统一使用 `ruv_neural_core::error::Result<T>` 和 `RuvNeuralError`:

```rust
pub enum RuvNeuralError {
    ChannelOutOfRange { channel: usize, max: usize },
    DimensionMismatch { expected: usize, got: usize },
    Sensor(String),
    // ...
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险项 | 严重程度 | 说明 |
|--------|---------|------|
| **模拟器传感器类型硬编码** | 中 | `SimulatedSensorArray` 返回 `SensorType::NvDiamond`，与实现无关 |
| **OPM 串扰矩阵无验证** | 中 | 配置中的串扰矩阵可能在运行时才暴露维度不匹配 |
| **EEG 位置模型简化** | 低 | 10-20 系统使用球面近似，非真实头皮模型 |
| **粉红噪声 8 倍频程限制** | 低 | Voss-McCartney 算法固定 8 层，低频扩展有限 |
| **无真实硬件接口** | 高 | 当前全为模拟实现，无实际设备驱动 |

### 6.2 边界条件

| 边界 | 当前限制 | 来源 |
|------|---------|------|
| 通道数 | 4-256 (模拟器) | `simulator.rs:90` clamp 限制 |
| 采样率 | 100-10000 Hz (模拟器) | `simulator.rs:91` clamp 限制 |
| 噪声密度 | 正值 fT/√Hz | 物理约束 |
| 串扰矩阵 | 必须方阵且可逆 | `opm.rs:208-272` 高斯消元要求 |
| 阻抗阈值 | < 5 kΩ 为合格 | `eeg.rs:200` 硬编码阈值 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **传感器类型参数化**
   ```rust
   // 建议: 让模拟器可配置返回的传感器类型
   pub struct SimulatedSensorArray {
       reported_sensor_type: SensorType,  // 新增字段
       // ...
   }
   ```

2. **配置验证增强**
   ```rust
   // OpmConfig::default() 中增加验证
   pub fn validate(&self) -> Result<()> {
       assert_eq!(self.cross_talk.len(), self.num_channels);
       assert!(self.cross_talk.iter().all(|row| row.len() == self.num_channels));
   }
   ```

3. **质量阈值可配置**
   ```rust
   // quality.rs 中阈值硬编码，建议改为可配置
   pub struct QualityThresholds {
       pub snr_db_min: f64,
       pub artifact_probability_max: f64,
   }
   ```

#### 6.3.2 中期改进

4. **异步数据采集接口**
   ```rust
   // 当前为同步阻塞接口，建议增加 async 变体
   #[async_trait]
   pub trait AsyncSensorSource {
       async fn read_chunk_async(&mut self, n: usize) -> Result<MultiChannelTimeSeries>;
   }
   ```

5. **真实硬件抽象层**
   - 增加 `HardwareSensor` trait 作为实际设备驱动的接口
   - 通过 feature `hardware` 条件编译真实驱动代码

6. **校准持久化**
   - 支持从文件加载/保存校准数据
   - 集成 `serde_yaml` 支持人类可读的校准配置

#### 6.3.3 长期改进

7. **流式数据处理**
   - 当前 `read_chunk` 返回完整块，建议支持流式迭代器接口
   - 减少大采样数时的内存分配

8. **多传感器融合**
   - 增加 `HybridSensorArray` 支持同时采集多种传感器类型
   - 实现时间同步与空间配准

---

## 7. 总结

`ruv-neural-sensor` crate 是 rUv Neural 系统的数据采集基石，通过 feature 门控实现了灵活的多传感器支持。其设计亮点包括：

1. **统一 Trait 接口**: `SensorSource` 为上层提供一致的传感器访问方式
2. **物理真实感模拟**: 各传感器模块实现了符合物理特性的信号模型（粉红噪声、眼动伪影等）
3. **质量监控内建**: SNR 估计与饱和检测内置于传感器层，早期发现问题
4. **校准框架**: 提供增益/偏移/交叉校准的完整工具链

当前主要局限在于缺乏真实硬件驱动实现，全为模拟数据生成。未来演进应关注硬件抽象层设计与异步接口支持。

---

*文档生成时间: 2026-04-05*  
*基于代码版本: wifi-densepose-rs rust-port 分支*  
*研究文件: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-sensor/Cargo.toml`*
