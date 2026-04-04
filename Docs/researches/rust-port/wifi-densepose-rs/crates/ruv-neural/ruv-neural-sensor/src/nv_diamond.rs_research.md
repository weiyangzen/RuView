# nv_diamond.rs 深度研究文档

## 场景与职责

`nv_diamond.rs` 实现氮-空位（Nitrogen-Vacancy, NV）色心钻石磁强计传感器接口，是 rUv Neural Sensor crate 中灵敏度最高的量子传感方案。该模块提供：

1. **量子磁强计模拟**：基于 ODMR（光探测磁共振）原理的物理真实信号生成
2. **神经振荡建模**：生成 α、β、γ 频段的脑磁信号（MEG 等效）
3. **量子噪声特性**：模拟 1/f 粉红噪声和散粒噪声（shot noise）
4. **校准管理**：支持每通道灵敏度、噪声基底和零场分裂偏移的校准

NV 色心磁强计在室温下可达到 ~10 fT/sqrt(Hz) 的灵敏度，介于 OPM（~7 fT/sqrt(Hz)）和传统 SQUID（~3 fT/sqrt(Hz)）之间，但具有室温操作和微型化的优势。

## 功能点目的

### 1. NvDiamondConfig 配置结构

```rust
pub struct NvDiamondConfig {
    pub num_channels: usize,        // 钻石芯片数量（默认 16）
    pub sample_rate_hz: f64,       // 采样率（默认 1000 Hz）
    pub laser_power_mw: f64,       // 激光功率 mW（默认 100）
    pub microwave_freq_ghz: f64,   // 微波驱动频率（默认 2.87 GHz）
    pub chip_positions: Vec<[f64; 3]>, // 头坐标系位置
}
```

**物理参数说明**：
- **2.87 GHz**：NV 色心的零场分裂（zero-field splitting）频率，对应于 ms=0 和 ms=±1 能级间的能量差
- **激光功率**：影响荧光强度和信噪比，典型值 50-200 mW
- **微波频率**：通常调谐到 ODMR 谱线的斜率最大点以获得最高灵敏度

### 2. NvCalibration 校准结构

```rust
pub struct NvCalibration {
    pub sensitivity_ft_per_count: Vec<f64>, // fT/计数转换系数
    pub noise_floor_ft: Vec<f64>,          // 噪声基底 fT/sqrt(Hz)
    pub zfs_offset_mhz: Vec<f64>,          // 零场分裂偏移 MHz
}
```

**校准参数说明**：
- **灵敏度系数**：将荧光计数偏差转换为磁场强度（依赖具体实验几何）
- **噪声基底**：决定最小可检测磁场，典型值 5-20 fT/sqrt(Hz)
- **ZFS 偏移**：反映局部应力/温度导致的零场分裂频率漂移

### 3. PinkNoiseGen 粉红噪声生成器

**算法**：Voss-McCartney 算法（8 倍频程）

```rust
struct PinkNoiseGen {
    octaves: [f64; 8],  // 8 个独立的白噪声源
    counter: u32,       // 采样计数器
}
```

**设计目的**：
- 模拟 NV 传感器的 1/f 噪声特性（低频闪烁噪声）
- 比简单滤波白噪声更高效（每采样仅需更新一个倍频程）
- 8 倍频程覆盖从 DC 到奈奎斯特频率的 1/f 谱

### 4. 信号生成模型

| 成分 | 物理来源 | 幅值/特性 |
|------|----------|-----------|
| 脑信号 | 神经电流产生的磁场 | α: 50 fT, β: 20 fT, γ: 5 fT |
| 粉红噪声 | NV 电荷态涨落、激光强度波动 | 1/f 谱，~2×噪声基底 |
| 白噪声 | 散粒噪声（光子计数统计） | 与采样率平方根成正比 |

## 具体技术实现

### 关键流程

#### ODMR 信号转换流程
```
荧光计数偏差 (ΔC)
       │
       ▼
┌─────────────────┐
│  odmr_to_field  │  field_ft = ΔC × sensitivity_ft_per_count[ch]
│  (线性近似)      │
└────────┬────────┘
         │
         ▼
    磁场强度 (fT)
```

**物理基础**：在 ODMR 谱线斜率最大点工作，荧光计数变化与磁场变化呈线性关系。

#### 信号生成流程（read_chunk）
```
输入: num_samples
  ↓
计算时间戳和采样间隔 dt
  ↓
对每个通道:
  ├─ 获取噪声基底和灵敏度
  ├─ 计算白噪声标准差: sigma_white = noise_floor × sqrt(fs/2)
  ├─ 设置粉红噪声幅值: amp_pink = noise_floor × 2
  └─ 对每个采样点:
       ├─ 生成脑磁信号（α+β+γ 振荡）
       ├─ 生成粉红噪声（Voss-McCartney）
       ├─ 生成白噪声（Box-Muller）
       └─ 求和输出
  ↓
更新采样计数器
  ↓
返回 MultiChannelTimeSeries
```

#### Voss-McCartney 粉红噪声算法
```rust
fn next(&mut self, rng: &mut impl rand::Rng) -> f64 {
    self.counter += 1;
    let changed = self.counter;
    
    // 找到最低位的 0→1 翻转
    for i in 0..8 {
        if changed & (1 << i) != 0 {
            // 仅更新该倍频程
            self.octaves[i] = box_muller_single(rng);
            break;
        }
    }
    
    // 求和并归一化
    let sum: f64 = self.octaves.iter().sum();
    sum / sqrt(8.0)
}
```

**复杂度分析**：
- 每采样平均更新 1 个倍频程（而非 8 个）
- 时间复杂度 O(1)，空间复杂度 O(1)
- 产生近似 1/f 的功率谱密度

### 数据结构

| 结构 | 关键字段 | 说明 |
|------|----------|------|
| `NvDiamondArray` | `config: NvDiamondConfig` | 硬件配置 |
| | `calibration: NvCalibration` | 校准参数 |
| | `array: SensorArray` | 核心传感器元数据 |
| | `sample_counter: u64` | 采样计数 |
| | `pink_state: Vec<PinkNoiseGen>` | 每通道粉红噪声状态 |
| `PinkNoiseGen` | `octaves: [f64; 8]` | 8 倍频程白噪声源 |
| | `counter: u32` | 更新计数器 |

### 信号合成公式

```rust
// 脑磁信号（神经振荡）
let alpha = 50.0 * scale * sin(2π × 10Hz × t + 0.3 × ch);
let beta  = 20.0 * scale * sin(2π × 20Hz × t + 0.7 × ch);
let gamma =  5.0 * scale * sin(2π × 40Hz × t + 1.1 × ch);
let brain = alpha + beta + gamma;

// 噪声
let pink = pink_amplitude * pink_state[ch].next(&mut rng);
let white = white_sigma * box_muller_single(&mut rng);

// 总信号
output = brain + pink + white;
```

**参数说明**：
- `scale = sensitivity / 0.1`：按灵敏度归一化（默认灵敏度 0.1 fT/计数）
- 相位偏移（0.3×ch, 0.7×ch, 1.1×ch）：模拟空间分布差异

## 关键代码路径与文件引用

### 当前文件内引用

```
nv_diamond.rs
├── GAMMA_NV_GHZ_PER_T (const, line 16)  // 28.024 GHz/T
├── NvDiamondConfig (struct, line 19-31)
├── NvCalibration (struct, line 54-62)
├── PinkNoiseGen (struct, line 92-96)
│   ├── new (fn, line 99-104)
│   └── next (fn, line 108-121)          // Voss-McCartney 算法
├── box_muller_single (fn, line 125-129)
├── NvDiamondArray (struct, line 82-89)
│   ├── new (fn, line 131-171)
│   ├── with_calibration (fn, line 179-188)
│   ├── odmr_to_field (fn, line 195-217)
│   └── brain_signal_ft (fn, line 220-239)
└── SensorSource impl (line 242-294)
    └── read_chunk (fn, line 255-293)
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
| `lib.rs` 单元测试 | `tests::nv_diamond_sensor_source` | 验证 SensorSource 实现 |
| 潜在应用层 | 下游 pipeline | 高灵敏度 MEG 数据采集 |

## 依赖与外部交互

### 编译依赖

```toml
[features]
nv_diamond = []  # 由 lib.rs 条件编译控制

[dependencies]
ruv_neural_core = { workspace = true }
serde = { workspace = true }
rand = { workspace = true }
```

### 运行时数据流

```
┌─────────────────────────────────────────────────────────────┐
│                    NvDiamondArray                            │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   Config    │    │ Calibration │    │  PinkNoiseGen   │  │
│  │(激光/微波)  │    │(灵敏度/ZFS) │    │   (每通道)       │  │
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
│    │ 脑磁信号 │       │ 粉红噪声  │       │ 白噪声   │       │
│    │(α/β/γ) │       │ (1/f)    │       │(散粒)   │       │
│    └────┬────┘       └────┬─────┘       └────┬─────┘       │
│         │                 │                  │             │
│         └─────────────────┴──────────────────┘             │
│                           │                                │
│                           ▼                                │
│              ┌─────────────────────────┐                   │
│              │   MultiChannelTimeSeries │                   │
│              │      (fT 单位)           │                   │
│              └─────────────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### 物理模型参数

| 参数 | 值 | 物理意义 |
|------|-----|----------|
| `GAMMA_NV_GHZ_PER_T` | 28.024 | NV 电子自旋的旋磁比 |
| 零场分裂 | 2.87 GHz | ms=0 与 ms=±1 能级分裂 |
| 默认灵敏度 | 0.1 fT/计数 | 荧光计数到磁场转换 |
| 默认噪声基底 | 10 fT/sqrt(Hz) | 室温 NV 典型值 |
| 粉红噪声系数 | 2.0 | 相对于噪声基底的幅值 |

## 风险、边界与改进建议

### 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| ODMR 线性近似 | 中 | `odmr_to_field` 假设线性响应，实际为洛伦兹线型 |
| 粉红噪声近似 | 低 | Voss-McCartney 是近似算法，高频略有偏差 |
| 固定振荡频率 | 低 | 脑信号使用固定频率（10/20/40 Hz），无频率波动 |
| 无温度漂移 | 中 | 未模拟温度对 ZFS 和灵敏度的影响 |

### 边界条件

1. **通道越界**：`odmr_to_field` 返回 `ChannelOutOfRange` 错误
2. **校准维度不匹配**：`with_calibration` 返回 `DimensionMismatch` 错误
3. **计数器溢出**：`sample_counter` 为 `u64`，在 1000 Hz 下可持续约 5.8 亿年
4. **粉红噪声状态**：每通道独立状态，无跨通道相关性建模

### 改进建议

#### 短期改进

1. **ODMR 洛伦兹线型建模**：
```rust
// 更准确的 ODMR 响应模型
pub fn odmr_to_field_lorentzian(&self, fluorescence: f64, channel: usize) -> Result<f64> {
    // 洛伦兹线型参数
    let f0 = 2.87e9 + self.calibration.zfs_offset_mhz[channel] * 1e6;
    let gamma = 1e6; // 线宽 1 MHz
    let contrast = 0.1; // 对比度 10%
    
    // 反解频率偏移
    // 简化：假设工作在线性区，但添加饱和检查
    let max_range = 5e6; // 5 MHz 线性范围
    let freq_shift = fluorescence / self.calibration.sensitivity_ft_per_count[channel];
    if freq_shift.abs() > max_range {
        return Err(RuvNeuralError::Sensor("Field beyond linear range".into()));
    }
    Ok(freq_shift / GAMMA_NV_HZ_PER_T)
}
```

2. **温度漂移模拟**：
```rust
// 添加温度依赖的 ZFS 漂移
// ZFS 温度系数约 -74 kHz/K
const ZFS_TEMP_COEFF_HZ_PER_K: f64 = -74e3;

pub fn apply_temperature_drift(&mut self, delta_t: f64) {
    for zfs in &mut self.calibration.zfs_offset_mhz {
        *zfs += delta_t * ZFS_TEMP_COEFF_HZ_PER_K / 1e6;
    }
}
```

3. **频率波动建模**：
```rust
// 脑信号频率添加随机游走
let freq_jitter = 0.5 * (random() - 0.5);  // ±0.25 Hz
let alpha = 50.0 * scale * sin(2π * (10.0 + freq_jitter) * t + phase);
```

#### 中期改进

4. **多轴灵敏度**：
   - NV 色心对磁场方向敏感（沿 NV 轴最大）
   - 添加方向依赖的灵敏度模型
   - 支持 4 个 NV 晶轴的矢量磁场测量

5. **电荷态动力学**：
   - 模拟 NV⁻ 和 NV⁰ 电荷态转换
   - 添加离子化/中性化事件
   - 实现电荷态反馈控制

6. **微波功率展宽**：
   - 模拟微波功率对 ODMR 线宽的影响
   - 优化微波功率与灵敏度的权衡

#### 长期改进

7. **真实硬件接口**：
   - 实现与实验室 NV 设备的通信协议
   - 支持脉冲 ODMR 和连续波 ODMR 模式
   - 集成锁相放大器数据读取

8. **阵列优化**：
   - 实现自适应采样（根据信号动态调整采样率）
   - 添加通道间串扰补偿
   - 支持不均匀空间采样

9. **量子增强协议**：
   - 实现纠缠增强的量子传感
   - 添加动态解耦序列（Carr-Purcell-Meiboom-Gill）
   - 支持量子纠错

### 测试覆盖建议

当前测试仅验证基础接口，建议补充：
- 频谱分析测试（验证 1/f 噪声特性）
- 校准精度测试（验证线性转换正确性）
- 温度漂移测试（验证 ZFS 变化模型）
- 饱和检测测试（验证大信号处理）
- 多通道一致性测试（验证各通道独立性）

### 物理准确性验证

```rust
#[test]
fn nv_spectral_characteristics() {
    let config = NvDiamondConfig::default();
    let mut nv = NvDiamondArray::new(config);
    let data = nv.read_chunk(10000).unwrap();
    
    // 验证 1/f 噪声：低频功率 > 高频功率
    let psd_low = compute_psd(&data.data[0], 1.0, 10.0);
    let psd_high = compute_psd(&data.data[0], 100.0, 200.0);
    assert!(psd_low > psd_high * 2.0, "Pink noise spectrum expected");
    
    // 验证 α 节律峰值
    let psd_alpha = compute_psd(&data.data[0], 8.0, 13.0);
    let psd_adjacent = compute_psd(&data.data[0], 15.0, 25.0);
    assert!(psd_alpha > psd_adjacent, "Alpha peak expected");
}
```
