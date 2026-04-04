# simulate.rs 深度研究文档

## 1. 场景与职责

`simulate.rs` 是 rUv Neural CLI 的**神经传感器数据模拟命令模块**，负责生成具有真实神经振荡特征的合成多通道时间序列数据。该模块为脑网络分析流程提供测试数据，支持算法验证、系统测试和教学演示场景。

### 核心职责
- 生成合成神经信号数据（多通道时间序列）
- 模拟 Alpha、Beta、Gamma 频段的神经振荡
- 添加符合神经信号统计特性的高斯白噪声
- 计算并输出信号统计信息（RMS）
- 支持 JSON 格式数据导出

### 在系统中的位置
```
[simulate.rs] → MultiChannelTimeSeries (JSON)
                      ↓
              [filter.rs] → [connectivity.rs] → [graph.rs]
                      ↓
              [analyze.rs / pipeline.rs]
```

### 应用场景
1. **算法开发**：为信号处理和图分析算法提供可控测试数据
2. **系统集成测试**：验证端到端处理流程
3. **教学演示**：生成示例数据用于教学和文档
4. **基准测试**：评估不同参数配置下的系统性能

## 2. 功能点目的

### 2.1 合成信号生成
生成具有真实神经信号特征的合成数据：

| 成分 | 频率 | 幅度 | 生理意义 |
|------|------|------|----------|
| Alpha | 10 Hz | 50 fT | 静息态、闭眼 |
| Beta | 20 Hz | 30 fT | 主动思考、运动准备 |
| Gamma | 40 Hz | 15 fT | 感知绑定、意识 |
| 噪声 | 宽带 | ~10 fT/√Hz | 背景神经活动 |

### 2.2 通道间相位多样性
- **机制**：每个通道有不同的初始相位偏移
- **公式**：`phase_offset = channel_index × π / num_channels`
- **目的**：模拟空间分布的传感器阵列

### 2.3 可重复伪随机噪声
- **算法**：线性同余生成器（LCG）+ Box-Muller 变换
- **种子**：基于通道索引的确定性种子
- **优点**：可重复生成相同数据，便于调试和测试

**LCG 参数**：
```rust
const MULTIPLIER: u64 = 6364136223846793005;
const INCREMENT: u64 = 1442695040888963407;
```

### 2.4 信号统计输出
- **通道 RMS**：每个通道的均方根幅度
- **平均 RMS**：所有通道的平均值
- **用途**：验证信号幅度在合理范围（fT 级别）

### 2.5 JSON 导出
- **格式**：`MultiChannelTimeSeries` 的 JSON 序列化
- **结构**：
  ```json
  {
    "data": [[...], [...], ...],
    "sample_rate_hz": 1000.0,
    "num_channels": 64,
    "num_samples": 10000,
    "timestamp_start": 0.0
  }
  ```

## 3. 具体技术实现

### 3.1 主入口函数

```rust
pub fn run(
    channels: usize,
    duration: f64,
    sample_rate: f64,
    output: Option<String>,
) -> Result<(), Box<dyn std::error::Error>>
```

**执行流程：**
1. 计算采样点数：`num_samples = (duration * sample_rate) as usize`
2. 验证参数：`num_samples > 0`
3. 生成数据：`generate_neural_data(channels, num_samples, sample_rate)`
4. 创建时间序列：`MultiChannelTimeSeries::new(...)`
5. 计算统计信息：各通道 RMS 和平均 RMS
6. 输出摘要信息
7. 条件导出 JSON

### 3.2 数据生成实现

```rust
fn generate_neural_data(
    channels: usize,
    num_samples: usize,
    sample_rate: f64,
) -> Vec<Vec<f64>> {
    let mut data = Vec::with_capacity(channels);
    
    for ch in 0..channels {
        let mut channel_data = Vec::with_capacity(num_samples);
        // 相位偏移：通道间空间多样性
        let phase_offset = (ch as f64) * PI / (channels as f64);
        
        // LCG 种子：基于通道索引的确定性种子
        let mut rng_state: u64 = (ch as u64).wrapping_mul(6364136223846793005).wrapping_add(1);
        
        for i in 0..num_samples {
            let t = i as f64 / sample_rate;
            
            // Alpha 节律：10 Hz, 50 fT
            let alpha = 50.0 * (2.0 * PI * 10.0 * t + phase_offset).sin();
            
            // Beta 节律：20 Hz, 30 fT
            let beta = 30.0 * (2.0 * PI * 20.0 * t + phase_offset * 1.3).sin();
            
            // Gamma 节律：40 Hz, 15 fT
            let gamma = 15.0 * (2.0 * PI * 40.0 * t + phase_offset * 0.7).sin();
            
            // 白噪声：Box-Muller 变换生成高斯噪声
            rng_state = rng_state.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
            let u1 = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
            rng_state = rng_state.wrapping_mul(6364136223846793005).wrapping_add(1442695040888963407);
            let u2 = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
            
            let noise_amplitude = 10.0 * (sample_rate / 2.0).sqrt();
            let gaussian = if u1 > 1e-15 {
                (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos()
            } else {
                0.0
            };
            let noise = noise_amplitude * gaussian / (num_samples as f64).sqrt() * 0.1;
            
            channel_data.push(alpha + beta + gamma + noise);
        }
        
        data.push(channel_data);
    }
    
    data
}
```

### 3.3 统计计算

```rust
// 计算每通道 RMS
let mut channel_rms = Vec::with_capacity(channels);
for ch in 0..channels {
    let rms = (data[ch].iter().map(|x| x * x).sum::<f64>() / num_samples as f64).sqrt();
    channel_rms.push(rms);
}
let mean_rms = channel_rms.iter().sum::<f64>() / channels as f64;
```

### 3.4 输出格式

**控制台输出**：
```
=== rUv Neural — Simulation Complete ===

  Channels:      64
  Samples:       10000
  Duration:      10.00 s
  Sample rate:   1000.0 Hz
  Mean RMS:      45.2341 fT

  Frequency content:
    Alpha (8-13 Hz):   10 Hz sinusoid, 50 fT amplitude
    Beta  (13-30 Hz):  20 Hz sinusoid, 30 fT amplitude
    Gamma (30-100 Hz): 40 Hz sinusoid, 15 fT amplitude
    Noise floor:       ~10 fT/sqrt(Hz) white noise

  Output written to: output.json
```

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 时间序列数据结构 |
| `std::f64::consts::PI` | 标准库 | 数学常数 |
| `std::fs` | 标准库 | 文件写入 |
| `serde_json` | 外部 crate | JSON 序列化 |
| `tracing` | 外部 crate | 日志记录 |

### 4.2 调用链

```
main.rs (CLI 解析)
  └── commands::simulate::run()
        ├── generate_neural_data()
        │     ├── LCG 伪随机数生成
        │     ├── 正弦波生成（Alpha/Beta/Gamma）
        │     └── Box-Muller 高斯变换
        ├── MultiChannelTimeSeries::new()
        │     └── 维度验证
        ├── RMS 计算
        ├── 控制台输出
        └── 条件 JSON 导出
```

### 4.3 数据结构

**MultiChannelTimeSeries**（来自 `ruv_neural_core::signal`）：
```rust
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,        // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,
}
```

### 4.4 测试覆盖

**测试函数**：
- `generate_correct_shape`：验证输出数据维度正确
- `simulate_produces_output`：验证基本流程
- `simulate_writes_json`：验证 JSON 导出和解析

**测试验证点**：
- 通道数匹配输入参数
- 每通道采样数匹配输入参数
- 生成的 JSON 可被正确解析回 `MultiChannelTimeSeries`

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `ruv_neural_core` | `MultiChannelTimeSeries` 类型 |
| `serde_json` | JSON 序列化 |
| `tracing` | 日志记录 |

### 5.2 与 core crate 的交互

```rust
// 创建时间序列
let ts = MultiChannelTimeSeries::new(data.clone(), sample_rate, 0.0)
    .map_err(|e| format!("Failed to create time series: {e}"))?;

// MultiChannelTimeSeries::new 内部验证
impl MultiChannelTimeSeries {
    pub fn new(data: Vec<Vec<f64>>, sample_rate_hz: f64, timestamp_start: f64) -> Result<Self> {
        if !sample_rate_hz.is_finite() || sample_rate_hz <= 0.0 {
            return Err(RuvNeuralError::Signal(...));
        }
        let num_channels = data.len();
        if num_channels == 0 {
            return Err(RuvNeuralError::Signal(...));
        }
        let num_samples = data[0].len();
        for ch in &data {
            if ch.len() != num_samples {
                return Err(RuvNeuralError::DimensionMismatch { ... });
            }
        }
        Ok(Self { ... })
    }
}
```

### 5.3 随机数生成

**LCG 实现细节**：
```rust
// 状态更新
rng_state = rng_state.wrapping_mul(MULTIPLIER).wrapping_add(INCREMENT);

// 转换为 [0, 1) 浮点数
let u = (rng_state >> 11) as f64 / (1u64 << 53) as f64;
```

**Box-Muller 变换**：
```rust
// 将两个独立均匀分布转换为标准正态分布
if u1 > 1e-15 {
    z0 = (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).cos();
    z1 = (-2.0 * u1.ln()).sqrt() * (2.0 * PI * u2).sin();
}
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **LCG 随机数质量**
   - **风险**：LCG 的统计质量不如现代 PRNG（如 PCG、xoshiro）
   - **影响**：噪声的随机性可能不够理想
   - **缓解**：当前用于模拟，非密码学用途，可接受
   - **建议**：可升级为 `rand` crate 的 `StdRng`

2. **相位偏移简化**
   - **风险**：`phase_offset = ch × π / n` 过于简化
   - **影响**：不反映真实传感器阵列的空间分布
   - **建议**：支持自定义相位分布或基于真实几何位置

3. **固定频率成分**
   - **风险**：Alpha/Beta/Gamma 使用固定频率（10/20/40 Hz）
   - **影响**：不反映真实神经振荡的频率变化
   - **建议**：添加频率抖动或 chirp 信号

4. **无时间相关性**
   - **风险**：各采样点独立，无 1/f 特性
   - **影响**：与真实神经信号的功率谱特性不符
   - **建议**：添加粉红噪声成分

5. **无通道间相关性**
   - **风险**：各通道独立生成，无相关性
   - **影响**：与真实脑网络的同步活动不符
   - **建议**：添加公共噪声源或耦合振荡器

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| channels = 0 | 生成空数据，MultiChannelTimeSeries::new 返回错误 |
| duration = 0 | num_samples = 0，返回错误 |
| sample_rate = 0 | 返回错误（除以零） |
| 极大采样率 | 噪声幅度公式可能数值不稳定 |

### 6.3 改进建议

1. **更真实的神经信号模型**
   ```rust
   pub struct NeuralSignalModel {
       pub alpha_freq: f64,      // 可配置频率
       pub alpha_bandwidth: f64, // 频率带宽
       pub pink_noise_alpha: f64, // 1/f 噪声指数
       pub channel_correlation: f64, // 通道间相关性
   }
   ```

2. **事件相关模拟**
   ```rust
   // 添加刺激事件
   pub fn add_event(&mut self, time_s: f64, duration_s: f64, evoked_response: EvokedResponse);
   
   // 支持 ERP（事件相关电位）模拟
   pub enum EvokedResponse {
       P300,  // 认知相关
       N170,  // 面孔识别
       Custom(Vec<f64>), // 自定义波形
   }
   ```

3. **真实数据驱动模拟**
   ```rust
   // 基于真实数据的统计特性生成
   pub fn from_statistics(stats: &SignalStatistics) -> Self {
       // 使用真实数据的功率谱、互相关矩阵
   }
   ```

4. **噪声类型选择**
   ```rust
   pub enum NoiseType {
       White,      // 当前实现
       Pink,       // 1/f
       Brown,      // 1/f²
       Realistic,  // 基于真实神经噪声模型
   }
   ```

5. **进度指示**
   ```rust
   // 大数据生成时显示进度
   if num_samples > 100_000 {
       println!("Generating {} samples...", num_samples);
       // 使用 indicatif 显示进度条
   }
   ```

6. **验证工具**
   ```rust
   // 生成后自动验证信号特性
   pub fn validate_signal_quality(&self) -> SignalQualityReport {
       // 检查频谱峰值、SNR 等
   }
   ```

### 6.4 科学准确性改进

1. **振荡器耦合模型**
   ```rust
   // Kuramoto 模型模拟脑网络同步
   pub struct KuramotoOscillator {
       natural_frequencies: Vec<f64>,
       coupling_matrix: Vec<Vec<f64>>,
   }
   ```

2. **神经质量模型**
   ```rust
   // Jansen-Rit 或 Wendling 模型
   pub struct NeuralMassModel {
       excitatory_population: PopulationParams,
       inhibitory_population: PopulationParams,
   }
   ```

3. **容积传导模拟**
   ```rust
   // 模拟信号从源到传感器的传播
   pub fn apply_volume_conduction(&mut self, lead_field: &Matrix) {
       // 应用 lead field 矩阵
   }
   ```

### 6.5 性能优化

1. **SIMD 优化**
   ```rust
   // 使用 packed_simd 或 std::simd 加速正弦波生成
   #[cfg(target_arch = "x86_64")]
   use std::arch::x86_64::*;
   ```

2. **并行生成**
   ```rust
   use rayon::prelude::*;
   
   let data: Vec<Vec<f64>> = (0..channels)
       .into_par_iter()
       .map(|ch| generate_channel_data(ch, num_samples, sample_rate))
       .collect();
   ```

3. **预计算**
   ```rust
   // 预计算正弦查找表
   lazy_static! {
       static ref SIN_TABLE: Vec<f64> = (0..1024)
           .map(|i| (2.0 * PI * i as f64 / 1024.0).sin())
           .collect();
   }
   ```
