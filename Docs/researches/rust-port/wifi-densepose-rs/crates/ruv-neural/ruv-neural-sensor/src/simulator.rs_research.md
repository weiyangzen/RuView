# simulator.rs 深度研究文档

## 场景与职责

`simulator.rs` 实现模拟传感器阵列，是 rUv Neural Sensor crate 的开发和测试基础设施。该模块提供：

1. **合成神经磁信号生成**：生成具有真实频谱特性的模拟 MEG 数据
2. **可控噪声注入**：支持配置噪声密度和频谱特性
3. **事件注入系统**：可编程的瞬态事件（脉冲、振荡爆发、直流偏移）
4. **传感器阵列建模**：模拟多通道几何布局和采样参数

作为默认启用的 feature（`default = ["simulator"]`），该模块支持：
- 无硬件环境下的算法开发
- 单元测试和回归测试
- 性能基准测试
- 教学演示和原型验证

## 功能点目的

### 1. SimulatedSensorArray 核心结构

```rust
pub struct SimulatedSensorArray {
    num_channels: usize,              // 通道数（4-256，默认 clamp）
    sample_rate_hz: f64,             // 采样率（100-10000 Hz）
    noise_density_ft: f64,           // 噪声密度 fT/sqrt(Hz)
    oscillations: Vec<OscillationComponent>, // 背景振荡
    pending_events: Vec<SensorEvent>, // 待注入事件队列
    sample_counter: u64,             // 采样计数
    array: SensorArray,              // 传感器元数据
    rng: ThreadRng,                  // 随机数生成器
}
```

**设计目的**：
- 提供完全可控的测试数据源
- 支持动态配置信号特性
- 模拟真实传感器的采样行为

### 2. SensorEvent 事件枚举

```rust
pub enum SensorEvent {
    Spike {                          // 脉冲事件
        channel: usize,
        amplitude_ft: f64,
        sample_offset: usize,
    },
    OscillationBurst {               // 振荡爆发
        channel: usize,
        frequency_hz: f64,
        amplitude_ft: f64,
        start_sample: usize,
        duration_samples: usize,
    },
    DcShift {                        // 直流偏移
        channel: usize,
        shift_ft: f64,
        start_sample: usize,
    },
}
```

**应用场景**：
- **Spike**：模拟神经脉冲或伪影
- **OscillationBurst**：模拟癫痫样放电或诱发响应
- **DcShift**：模拟基线漂移或运动伪影

### 3. 噪声模型

**白噪声生成**（Box-Muller 变换）：
```rust
let u1 = rng.gen::<f64>().max(1e-15);  // 均匀分布 (0, 1]
let u2 = rng.gen::<f64>();              // 均匀分布 [0, 1)
let gaussian = (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos();
```

**噪声幅度计算**：
```rust
// 噪声密度 (fT/sqrt(Hz)) → 每采样点标准差
let noise_sigma = noise_density_ft * (sample_rate_hz / 2.0).sqrt();
```

**物理依据**：白噪声的 RMS 与带宽平方根成正比，奈奎斯特带宽为 fs/2。

### 4. 背景振荡

支持注入持续性的正弦振荡（如 α 节律）：
```rust
struct OscillationComponent {
    frequency_hz: f64,  // 频率
    amplitude_ft: f64,  // 幅值
}
```

各通道有微小相位偏移（`0.1 × channel_idx`），模拟空间分布差异。

## 具体技术实现

### 关键流程

#### 信号生成流程（generate_channel）
```
输入: channel_idx, num_samples
  ↓
计算采样间隔 dt = 1.0 / sample_rate_hz
计算噪声标准差 sigma = noise_density × sqrt(fs/2)
  ↓
对每个采样点 s:
  ├─ 计算时间 t = (sample_counter + s) × dt
  ├─ 添加振荡成分（相位偏移）
  │   value += Σ amplitude × sin(2π × freq × t + phase_offset)
  ├─ 添加高斯白噪声（Box-Muller）
  │   value += sigma × gaussian_random
  └─ 存储样本
  ↓
应用待注入事件:
  ├─ Spike: 在指定偏移处添加幅值
  ├─ OscillationBurst: 在区间添加正弦波
  └─ DcShift: 从指定点开始添加常数
  ↓
返回样本向量
```

#### 事件处理逻辑
```rust
for event in &self.pending_events {
    match event {
        Spike { channel, amplitude_ft, sample_offset } => {
            if *channel == channel_idx && *sample_offset < num_samples {
                samples[*sample_offset] += amplitude_ft;
            }
        }
        OscillationBurst { channel, frequency_hz, amplitude_ft, 
                          start_sample, duration_samples } => {
            if *channel == channel_idx {
                let end = (*start_sample + *duration_samples).min(num_samples);
                for s in *start_sample..end {
                    let t = s as f64 / self.sample_rate_hz;
                    samples[s] += amplitude_ft * sin(2π × frequency_hz × t);
                }
            }
        }
        DcShift { channel, shift_ft, start_sample } => {
            if *channel == channel_idx {
                for s in *start_sample..num_samples {
                    samples[s] += shift_ft;
                }
            }
        }
    }
}
```

### 数据结构

| 结构 | 字段 | 说明 |
|------|------|------|
| `SimulatedSensorArray` | `num_channels: usize` | 通道数，clamp 到 4-256 |
| | `sample_rate_hz: f64` | 采样率，clamp 到 100-10000 |
| | `noise_density_ft: f64` | 噪声密度，默认 10 fT/sqrt(Hz) |
| | `oscillations: Vec<OscillationComponent>` | 持续振荡列表 |
| | `pending_events: Vec<SensorEvent>` | 事件队列（每 chunk 清空） |
| | `sample_counter: u64` | 全局采样计数 |
| | `array: SensorArray` | 传感器元数据（类型=NV Diamond） |
| `OscillationComponent` | `frequency_hz: f64` | 振荡频率 |
| | `amplitude_ft: f64` | 振荡幅值 |
| `SensorEvent` | `Spike/...` | 三种事件类型 |

### 算法复杂度

| 操作 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| `new` | O(C) | O(C) | C = 通道数，初始化通道元数据 |
| `read_chunk` | O(C × N) | O(C × N) | N = 每通道样本数 |
| `generate_channel` | O(N + E) | O(N) | E = 事件数 |
| `inject_event` | O(1) | O(1) | 压入事件队列 |

### 数值处理

| 参数 | 范围限制 | 默认值 | 说明 |
|------|----------|--------|------|
| `num_channels` | 4..=256 | 16 | 避免极端配置 |
| `sample_rate_hz` | 100.0..=10000.0 | 1000.0 | 合理采样率范围 |
| `noise_density_ft` | > 0 | 10.0 | 典型传感器噪声水平 |

## 关键代码路径与文件引用

### 当前文件内引用

```
simulator.rs
├── SensorEvent (enum, line 15-48)
│   ├── Spike
│   ├── OscillationBurst
│   └── DcShift
├── OscillationComponent (struct, line 51-57)
├── SimulatedSensorArray (struct, line 64-81)
│   ├── new (fn, line 84-125)
│   ├── with_noise (fn, line 128-133)
│   ├── inject_alpha (fn, line 136-144)
│   ├── inject_event (fn, line 147-149)
│   ├── sensor_array (fn, line 152-154)
│   ├── add_oscillation (fn, line 157-162)
│   └── generate_channel (fn, line 165-241)
└── SensorSource impl (line 244-270)
    └── read_chunk (fn, line 257-269)
```

### 外部依赖

| 依赖项 | 位置 | 用途 |
|--------|------|------|
| `SensorSource` | `ruv_neural_core::traits` | 传感器接口 |
| `SensorArray/SensorChannel` | `ruv_neural_core::sensor` | 元数据 |
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 数据输出 |
| `Result` | `ruv_neural_core::error` | 错误处理 |
| `rand::Rng` | 外部 | 随机数生成 |
| `serde` | 外部 | 事件序列化 |

### 调用方

| 调用方 | 位置 | 用途 |
|--------|------|------|
| `lib.rs` 测试 | `tests::simulator_produces_correct_shape` | 维度验证 |
| | `tests::simulator_sensor_type` | 类型标识 |
| | `tests::simulator_alpha_rhythm_frequency` | 频谱验证 |
| | `tests::simulator_noise_floor` | 噪声统计 |
| | `tests::simulator_inject_event` | 事件注入 |
| | `tests::sensor_source_trait_works` | Trait 对象 |
| 潜在应用 | 基准测试 | 性能测量 |
| | 算法开发 | 离线验证 |

## 依赖与外部交互

### 编译依赖

```toml
[features]
simulator = []  # 默认启用

[dependencies]
ruv_neural_core = { workspace = true }
serde = { workspace = true }
rand = { workspace = true }
```

### 运行时数据流

```
┌─────────────────────────────────────────────────────────────┐
│                  SimulatedSensorArray                        │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │ Oscillations│    │   Events    │    │  Noise Config   │  │
│  │ (背景节律)   │    │  (待注入)    │    │ (密度/随机种子)  │  │
│  └──────┬──────┘    └──────┬──────┘    └─────────────────┘  │
│         │                  │                                 │
│         └──────────────────┼─────────────────┐               │
│                            ▼                 │               │
│                   ┌─────────────────┐       │               │
│                   │  read_chunk()   │◄──────┘               │
│                   │  (信号生成)      │                       │
│                   └────────┬────────┘                       │
│                            │                                │
│    ┌───────────────────────┼───────────────────────┐        │
│    ▼                       ▼                       ▼        │
│ ┌─────────┐          ┌──────────┐            ┌──────────┐  │
│ │ 振荡信号 │          │ 注入事件  │            │ 白噪声   │  │
│ │(α/β/γ) │          │(脉冲/爆发)│            │(高斯)   │  │
│ └────┬────┘          └────┬─────┘            └────┬─────┘  │
│      │                    │                       │         │
│      └────────────────────┼───────────────────────┘         │
│                           │                                 │
│                           ▼                                 │
│              ┌─────────────────────────┐                    │
│              │   MultiChannelTimeSeries │                    │
│              │   (fT 单位, 时间戳)       │                    │
│              └─────────────────────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

### 与 lib.rs 测试的集成

```rust
// 维度验证
#[test]
fn simulator_produces_correct_shape() {
    let mut sim = SimulatedSensorArray::new(16, 1000.0);
    let data = sim.read_chunk(500).unwrap();
    assert_eq!(data.num_channels, 16);
    assert_eq!(data.num_samples, 500);
    assert_eq!(data.sample_rate_hz, 1000.0);
}

// 频谱验证（α 节律峰值）
#[test]
fn simulator_alpha_rhythm_frequency() {
    let mut sim = SimulatedSensorArray::new(1, 1000.0);
    sim.inject_alpha(100.0);  // 注入 100 fT α 信号
    let data = sim.read_chunk(2000).unwrap();
    
    // DFT 验证 10 Hz 处有峰值
    let alpha_power = compute_power_at(&data.data[0], 10.0, 1000.0);
    let noise_power = compute_power_at(&data.data[0], 37.0, 1000.0);
    assert!(alpha_power > noise_power * 3.0);
}

// 噪声统计验证
#[test]
fn simulator_noise_floor() {
    let noise_density = 15.0;
    let sample_rate = 1000.0;
    let mut sim = SimulatedSensorArray::new(1, sample_rate)
        .with_noise(noise_density);
    let data = sim.read_chunk(10000).unwrap();
    
    let rms = compute_rms(&data.data[0]);
    let expected_rms = noise_density * (sample_rate / 2.0).sqrt();
    assert!(rms > expected_rms * 0.4 && rms < expected_rms * 1.6);
}

// 事件注入验证
#[test]
fn simulator_inject_event() {
    let mut sim = SimulatedSensorArray::new(4, 1000.0);
    sim.inject_event(SensorEvent::Spike {
        channel: 0,
        amplitude_ft: 500.0,
        sample_offset: 100,
    });
    let data = sim.read_chunk(200).unwrap();
    let max_val = data.data[0].iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    assert!(max_val > 400.0);
}
```

## 风险、边界与改进建议

### 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 随机数可重复性 | 中 | 使用 `ThreadRng`，无法设置种子，测试不可重现 |
| 事件队列清空 | 低 | `read_chunk` 后自动清空，单次使用 |
| 传感器类型硬编码 | 低 | 始终返回 `SensorType::NvDiamond` |
| 无时间相关性 | 中 | 各 chunk 间噪声独立，无连续性 |

### 边界条件

1. **通道数限制**：`clamp(4, 256)`，超出范围自动截断
2. **采样率限制**：`clamp(100.0, 10000.0)`，超出范围自动截断
3. **事件偏移越界**：事件偏移 > chunk 大小时被静默忽略
4. **空事件队列**：正常处理，仅生成背景信号

### 改进建议

#### 短期改进

1. **添加随机种子支持**：
```rust
pub struct SimulatedSensorArray {
    // ...
    rng: StdRng,  // 可种子化的 RNG
    seed: u64,
}

impl SimulatedSensorArray {
    pub fn with_seed(mut self, seed: u64) -> Self {
        self.rng = StdRng::seed_from_u64(seed);
        self.seed = seed;
        self
    }
}
```

2. **添加有色噪声支持**：
```rust
pub enum NoiseType {
    White,      // 白噪声（当前）
    Pink,       // 1/f 粉红噪声
    Brown,      // 1/f² 布朗噪声
    Custom(Vec<f64>), // 自定义 PSD
}

pub fn with_noise_type(mut self, noise_type: NoiseType) -> Self {
    self.noise_type = noise_type;
    self
}
```

3. **事件持久化选项**：
```rust
pub fn inject_event_persistent(&mut self, event: SensorEvent) {
    // 添加不随 read_chunk 清空的事件
    self.persistent_events.push(event);
}
```

#### 中期改进

4. **真实头模型**：
   - 使用标准头模型（MNI、Colin27）的传感器位置
   - 基于体积传导模型计算信号传播
   - 支持真实 MEG/EEG 传感器的几何布局

5. **动态场景模拟**：
   - 添加移动源（模拟眼球运动、肌肉活动）
   - 支持时间变化的源强度
   - 实现简单的正向问题求解器

6. **生理真实信号**：
   - 集成真实 MEG/EEG 记录的统计特性
   - 支持从文件加载背景活动
   - 实现基于 ICA 的源混合

#### 长期改进

7. **并行生成**：
   - 使用 Rayon 并行化多通道生成
   - 支持 GPU 加速（CUDA/OpenCL）
   - 实现流式生成（异步 producer/consumer）

8. **场景脚本系统**：
   ```rust
   // 基于 DSL 的复杂场景定义
   let scenario = Scenario::parse(r#"
       duration: 60s
       sampling: 1000Hz
       channels: 64
       
       source alpha_bursts {
           type: oscillation
           frequency: 10Hz
           amplitude: 100fT
           onsets: [5s, 15s, 25s]
           duration: 2s
       }
       
       source eye_blinks {
           type: artifact
           artifact_type: blink
           rate: 4/min
       }
   "#)?;
   
   let sim = SimulatedSensorArray::from_scenario(scenario);
   ```

9. **硬件在环接口**：
   - 支持将模拟数据输出到硬件接口
   - 用于测试下游采集系统
   - 实现实时回放功能

### 测试覆盖建议

当前测试覆盖：
- ✅ 输出维度正确性
- ✅ 传感器类型标识
- ✅ α 节律频谱特性
- ✅ 噪声统计特性
- ✅ 事件注入功能
- ✅ Trait 对象动态分发

建议补充：
- 边界条件测试（最小/最大通道数、采样率）
- 事件偏移越界处理
- 多事件叠加验证
- 长时运行稳定性（采样计数器溢出）
- 随机性统计测试（分布、自相关）

### 性能特征

| 配置 | 预期吞吐量 | 内存占用 |
|------|-----------|----------|
| 16 通道, 1000 Hz, 1s | ~16K 样本 | ~128 KB |
| 256 通道, 10000 Hz, 1s | ~2.56M 样本 | ~20 MB |
| 64 通道, 1000 Hz, 实时 | 实时因子 > 100× | 可忽略 |

当前实现为纯 CPU 单线程，对于典型测试场景性能充足。对于大规模模拟（>1000 通道，>10kHz），建议实施并行优化。
