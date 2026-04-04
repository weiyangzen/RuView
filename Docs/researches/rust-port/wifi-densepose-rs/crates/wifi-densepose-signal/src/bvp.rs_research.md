# BVP (Body Velocity Profile) 模块研究文档

## 1. 场景与职责

### 1.1 使用场景
BVP (Body Velocity Profile) 模块是 WiFi-DensePose 信号处理系统的核心组件，用于从 WiFi CSI (Channel State Information) 数据中提取人体速度特征。该模块主要应用于：

- **跨域手势识别**：生成与环境无关的 2D 表示（速度×时间），使模型能够跨房间、家具布局和 AP 位置泛化
- **人体姿态估计预处理**：为 DensePose 估计提供速度域特征输入
- **动作识别**：通过速度分布特征识别人体动作类型

### 1.2 核心职责
- 对 CSI 时域幅度数据应用 STFT (Short-Time Fourier Transform)
- 将频率 bins 映射到速度域（通过多普勒频移公式）
- 聚合多个子载波的 STFT 幅度形成 BVP 矩阵
- 提供基于注意力机制的加权 BVP 聚合（使用 ScaledDotProductAttention）

## 2. 功能点目的

### 2.1 `extract_bvp` - 核心 BVP 提取函数
**目的**：从时域 CSI 数据中提取 Body Velocity Profile

**输入**：
- `csi_temporal`: (num_samples × num_subcarriers) 幅度矩阵
- `sample_rate`: 采样率 (Hz)
- `config`: BVP 配置参数

**输出**：`BodyVelocityProfile` 结构体，包含：
- `data`: (n_velocity_bins × n_time_frames) BVP 矩阵
- `velocity_bins`: 速度 bins 值 (m/s)
- `time_resolution`: 时间分辨率 (秒/帧)
- `velocity_resolution`: 速度分辨率 (m/s per bin)

### 2.2 `attention_weighted_bvp` - 注意力加权 BVP
**目的**：使用 ScaledDotProductAttention 对每个子载波的速度特征进行加权聚合

**特点**：
- 自动为多径衰落中的低敏感度子载波分配低权重
- 使用敏感度分数作为查询权重
- 提供 fallback 机制（普通加权平均）

### 2.3 配置结构 `BvpConfig`
| 参数 | 默认值 | 说明 |
|------|--------|------|
| window_size | 128 | STFT 窗口大小 |
| hop_size | 32 | STFT 跳跃大小 |
| carrier_frequency | 5.0e9 | 载波频率 (5 GHz) |
| n_velocity_bins | 64 | 输出速度 bins 数量 |
| max_velocity | 2.0 | 最大解析速度 (m/s) |

## 3. 具体技术实现

### 3.1 关键算法流程

```
1. 输入验证
   ├── 检查样本数 >= window_size
   ├── 检查子载波数 > 0
   └── 检查 window_size 和 hop_size > 0

2. 计算波长 λ = c / carrier_frequency
   (c = 2.998e8 m/s, 光速)

3. 生成 Hann 窗函数
   w[n] = 0.5 * (1 - cos(2πn/(N-1)))

4. 对每个子载波执行 STFT:
   a. 移除 DC 分量 (减去均值)
   b. 应用 Hann 窗
   c. 执行 FFT
   d. 累加幅度到聚合矩阵

5. 归一化：除以子载波数

6. 映射 FFT bins 到速度 bins:
   v = f_doppler * λ / 2
   其中 f_doppler = bin_index * freq_resolution

7. 重采样到均匀速度 bins
```

### 3.2 关键数据结构

```rust
/// BVP 配置
pub struct BvpConfig {
    pub window_size: usize,      // STFT 窗口大小
    pub hop_size: usize,         // STFT 跳跃大小
    pub carrier_frequency: f64,  // 载波频率 (Hz)
    pub n_velocity_bins: usize,  // 速度 bins 数量
    pub max_velocity: f64,       // 最大速度 (m/s)
}

/// BVP 结果
pub struct BodyVelocityProfile {
    pub data: Array2<f64>,           // (速度 bins × 时间帧)
    pub velocity_bins: Vec<f64>,     // 速度值 (m/s)
    pub n_time: usize,               // 时间帧数
    pub time_resolution: f64,        // 时间分辨率
    pub velocity_resolution: f64,    // 速度分辨率
}
```

### 3.3 速度映射公式

```rust
// 频率分辨率
freq_resolution = sample_rate / window_size

// 速度分辨率
velocity_resolution = max_velocity * 2.0 / n_velocity_bins

// 速度 bins (从 -max_velocity 到 +max_velocity)
velocity_bins[i] = -max_velocity + i * velocity_resolution

// 多普勒频率到 FFT bin 的映射
doppler_freq = 2.0 * velocity / wavelength
fft_bin = (doppler_freq.abs() / freq_resolution).round()
```

### 3.4 注意力机制实现

```rust
pub fn attention_weighted_bvp(
    stft_rows: &[Vec<f32>],    // 每个子载波的 STFT 幅度
    sensitivity: &[f32],        // 每个子载波的敏感度分数
    n_velocity_bins: usize,
) -> Vec<f32> {
    // 1. 创建 ScaledDotProductAttention
    let attn = ScaledDotProductAttention::new(n_velocity_bins);
    
    // 2. 构建查询：敏感度加权的平均速度特征
    let query: Vec<f32> = sensitivity_weighted_mean(stft_rows, sensitivity);
    
    // 3. 键和值都是子载波特征
    let keys: Vec<&[f32]> = stft_rows.iter().map(|r| r.as_slice()).collect();
    let values: Vec<&[f32]> = stft_rows.iter().map(|r| r.as_slice()).collect();
    
    // 4. 计算注意力输出
    attn.compute(&query, &keys, &values)
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块位置
- **主文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/bvp.rs`
- **模块导出**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/lib.rs` (第 34 行)

### 4.2 核心函数调用链

```
lib.rs::pub mod bvp
    └── bvp.rs::extract_bvp()
        ├── 输入验证 (行 77-88)
        ├── 波长计算 (行 90)
        ├── Hann 窗生成 (行 95-97)
        ├── FFT 规划器创建 (行 99-100)
        ├── 子载波循环 STFT (行 105-127)
        │   ├── DC 移除 (行 109)
        │   ├── 窗函数应用 (行 114-118)
        │   └── FFT 处理 (行 120)
        ├── 归一化 (行 130)
        └── 速度映射 (行 132-162)

bvp.rs::attention_weighted_bvp() (行 191-234)
    └── ruvector_attention::ScaledDotProductAttention
        └── ruvector_attention::traits::Attention::compute()
```

### 4.3 测试覆盖

| 测试函数 | 行号 | 测试目的 |
|---------|------|---------|
| `test_bvp_dimensions` | 266-286 | 验证输出维度正确性 |
| `test_bvp_velocity_range` | 289-306 | 验证速度范围映射 |
| `test_static_scene_low_velocity` | 309-332 | 静态场景应产生低多普勒能量 |
| `test_moving_body_nonzero_velocity` | 335-354 | 运动目标应产生多普勒能量 |
| `test_insufficient_samples` | 357-367 | 样本不足错误处理 |
| `test_time_resolution` | 370-380 | 时间分辨率计算 |
| `attention_bvp_output_shape` | 241-251 | 注意力 BVP 输出形状 |
| `attention_bvp_empty_input` | 254-258 | 空输入处理 |

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 crate | 用途 | 版本来源 |
|-----------|------|---------|
| `ndarray` | 2D 数组操作 | workspace |
| `num_complex::Complex64` | 复数运算 | workspace |
| `rustfft` | FFT 计算 | workspace |
| `ruvector_attention` | ScaledDotProductAttention | workspace |

### 5.2 内部依赖

- 无直接内部 crate 依赖（纯算法模块）

### 5.3 被调用方

```rust
// 在 lib.rs 中公开导出
pub mod bvp;

// 被以下模块潜在使用：
// - features.rs (特征提取)
// - motion.rs (运动检测)
// - 上层应用代码
```

### 5.4 依赖关系图

```
bvp.rs
├── ndarray (Array2)
├── num_complex (Complex64)
├── rustfft (FftPlanner)
└── ruvector_attention (ScaledDotProductAttention)
    └── ruvector_attention::traits::Attention
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 样本不足 | 中 | 输入样本数 < window_size 时返回错误 |
| 零子载波 | 低 | 输入无子载波时返回错误 |
| 零窗口/跳跃 | 低 | 配置错误会导致除零或无限循环 |
| FFT 性能 | 中 | 未使用多线程处理多个子载波 |

### 6.2 边界条件

1. **最小样本数**: `window_size` (默认 128)
2. **速度范围**: [-max_velocity, +max_velocity]，默认 [-2.0, 2.0] m/s
3. **载波频率**: 默认 5 GHz，可配置为 2.4 GHz 或其他
4. **时间分辨率**: `hop_size / sample_rate`，默认 0.32s (32/100)

### 6.3 性能考虑

- **时间复杂度**: O(n_sc × n_frames × window_size × log(window_size))
  - n_sc: 子载波数
  - n_frames: 时间帧数
  - window_size: FFT 大小
- **空间复杂度**: O(n_sc × window_size + n_velocity_bins × n_frames)

### 6.4 改进建议

1. **并行化优化**
   - 使用 `rayon` 并行处理多个子载波的 STFT
   - 当前实现是顺序循环，可提升多核性能

2. **内存优化**
   - 考虑使用 `ndarray::parallel` 进行并行迭代
   - 预分配缓冲区避免重复分配

3. **功能扩展**
   - 支持动态调整速度范围基于实际检测到的多普勒频移
   - 添加对负速度和正速度的区分（方向检测）

4. **数值稳定性**
   - 当前 `fft_bin` 计算使用 `round()`，可考虑使用插值提高精度
   - 添加对极端载波频率的验证

5. **注意力机制优化**
   - 当前 `attention_weighted_bvp` 使用 f32，而主流程使用 f64，存在类型转换开销
   - 考虑统一精度或使用泛型

6. **配置验证增强**
   - 添加对 `max_velocity` 和 `carrier_frequency` 的合理性检查
   - 验证 `n_velocity_bins` 不超过 FFT bins 数量

### 6.5 参考论文

- **Widar 3.0**: "Zero-Effort Cross-Domain Gesture Recognition" (MobiSys 2019)
  - BVP 表示方法的原始论文
  - 提供了跨域泛化的理论基础
