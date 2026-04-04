# BVP (Body Velocity Profile) 模块研究文档

## 场景与职责

BVP (Body Velocity Profile) 模块是 WiFi-DensePose 信号处理库中的核心组件，负责从时域 CSI (Channel State Information) 数据中提取人体速度分布特征。该模块实现了 Widar 3.0 论文中提出的跨域手势识别算法，将原始 CSI 数据转换为与环境和设备无关的 2D 速度-时间表示。

### 核心职责
1. **速度特征提取**：通过 STFT (Short-Time Fourier Transform) 分析子载波的时域幅度变化
2. **多普勒频移映射**：将频率分量映射到物理速度空间 (v = f_doppler * λ / 2)
3. **跨子载波聚合**：整合多个子载带的信息以获得稳健的速度分布
4. **注意力加权聚合**：使用 Scaled Dot-Product Attention 机制对不同子载波进行自适应加权

### 应用场景
- 跨域手势识别（不同房间、家具布局、AP 位置）
- 人体运动速度估计
- 动作分类的输入特征生成
- 呼吸监测中的微小运动检测

---

## 功能点目的

### 1. `extract_bvp` - BVP 提取主函数
**目的**：将时域 CSI 幅度矩阵转换为速度-时间分布图

**输入**：
- `csi_temporal`: (num_samples × num_subcarriers) 幅度矩阵
- `sample_rate`: 采样率 (Hz)
- `config`: BVP 配置参数

**输出**：`BodyVelocityProfile` 结构体，包含：
- `data`: (n_velocity_bins × n_time_frames) BVP 矩阵
- `velocity_bins`: 速度分箱值 (m/s)
- `time_resolution`: 时间分辨率 (秒/帧)
- `velocity_resolution`: 速度分辨率 (m/s/分箱)

### 2. `attention_weighted_bvp` - 注意力加权 BVP
**目的**：使用注意力机制对不同子载波的速度分布进行自适应加权，抑制多径衰落导致的弱信号子载波

**核心思想**：
- Query: 基于敏感度的所有子载波速度分布加权平均
- Key/Value: 各子载波的速度分布
- 处于多径零点的子载波自动获得低注意力权重

### 3. `BvpConfig` - 配置结构体
| 参数 | 默认值 | 说明 |
|------|--------|------|
| `window_size` | 128 | STFT 窗口大小 (样本数) |
| `hop_size` | 32 | STFT 跳跃大小 (样本数) |
| `carrier_frequency` | 5.0e9 Hz | 载波频率 (用于速度映射) |
| `n_velocity_bins` | 64 | 输出速度分箱数 |
| `max_velocity` | 2.0 m/s | 最大解析速度 |

---

## 具体技术实现

### 关键流程：BVP 提取算法

```
输入: csi_temporal (n_samples × n_subcarriers)
输出: BVP (n_velocity_bins × n_time_frames)

1. 参数验证
   - 检查样本数是否足够 (n_samples >= window_size)
   - 检查子载波数 > 0
   - 计算波长 λ = c / carrier_frequency

2. 计算 STFT 幅度 (对每个子载波)
   for each subcarrier sc:
     a. 移除直流分量 (减去均值)
     b. 应用 Hann 窗函数
     c. 执行 FFT
     d. 累加幅度到聚合矩阵
   
   聚合矩阵维度: (n_fft_bins × n_frames)
   其中 n_fft_bins = window_size / 2 + 1
         n_frames = (n_samples - window_size) / hop_size + 1

3. 归一化
   aggregated /= n_subcarriers

4. 频率到速度的映射
   for each velocity bin v_idx:
     a. 计算对应多普勒频率: f_doppler = 2 * velocity / λ
     b. 映射到 FFT bin: fft_bin = round(|f_doppler| / freq_resolution)
     c. 复制聚合矩阵对应列到 BVP

5. 返回 BodyVelocityProfile
```

### 关键技术细节

#### 1. Hann 窗函数
```rust
window[i] = 0.5 * (1.0 - cos(2π * i / (window_size - 1)))
```
目的：减少频谱泄漏，提高频率分辨率

#### 2. 速度-频率映射公式
```
v = f_doppler * λ / 2

其中:
- f_doppler: 多普勒频移 (Hz)
- λ = c / f_carrier: 波长 (m)
- 因子 2: 反射路径 (来回)
```

#### 3. 注意力机制实现
```rust
// Query: 敏感度加权的平均速度分布
query[v] = Σ(row[v] * sensitivity) / Σ(sensitivity)

// Scaled Dot-Product Attention
attention_output = softmax(Q·K^T / √d) · V
```

### 数据结构

```rust
/// BVP 配置
pub struct BvpConfig {
    pub window_size: usize,        // STFT 窗口
    pub hop_size: usize,           // 跳跃大小
    pub carrier_frequency: f64,    // 载波频率 (Hz)
    pub n_velocity_bins: usize,    // 速度分箱数
    pub max_velocity: f64,         // 最大速度 (m/s)
}

/// BVP 结果
pub struct BodyVelocityProfile {
    pub data: Array2<f64>,         // (n_velocity_bins × n_time_frames)
    pub velocity_bins: Vec<f64>,   // 速度值 (m/s)
    pub n_time: usize,             // 时间帧数
    pub time_resolution: f64,      // 时间分辨率
    pub velocity_resolution: f64,  // 速度分辨率
}
```

---

## 关键代码路径与文件引用

### 本文件关键函数
| 函数 | 行号 | 功能 |
|------|------|------|
| `extract_bvp` | 70-163 | 主 BVP 提取函数 |
| `attention_weighted_bvp` | 191-234 | 注意力加权聚合 |
| `BvpConfig::default` | 38-48 | 默认配置 |

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `ndarray::Array2` | 二维数组操作 |
| `num_complex::Complex64` | 复数运算 |
| `rustfft::FftPlanner` | FFT 计算 |
| `ruvector_attention::ScaledDotProductAttention` | 注意力机制 |

### 调用关系
```
lib.rs
  └── pub mod bvp
        ├── extract_bvp() [主要入口]
        ├── attention_weighted_bvp() [高级功能]
        └── BvpConfig [配置]

被调用方:
- 可能被上层应用或模型推理代码调用
- 与 spectrogram.rs 有相似功能（都使用 STFT）
```

---

## 依赖与外部交互

### 直接依赖
1. **ndarray**: 用于高效的二维数组操作
2. **num_complex**: 复数类型支持
3. **rustfft**: 快速傅里叶变换
4. **ruvector_attention**: 自定义注意力机制库

### 与库内其他模块的关系
- **csi_processor.rs**: 提供 `CsiData` 输入数据
- **spectrogram.rs**: 共享 STFT 计算逻辑，但 BVP 专注于速度维度
- **features.rs**: BVP 输出可作为 `DopplerFeatures` 的输入

### 配置依赖
- 默认载波频率 5.0 GHz (WiFi 5/6)
- 对于 2.4 GHz 需要调整 `carrier_frequency`

---

## 风险、边界与改进建议

### 已知风险

#### 1. 采样率敏感性
**风险**：`sample_rate` 参数必须与数据采集时的实际采样率匹配，否则速度映射会出错。
**缓解**：在配置验证中添加采样率范围检查。

#### 2. 速度混叠
**风险**：当实际速度超过 `max_velocity` 时会发生混叠，导致错误的速度估计。
**缓解**：根据应用场景选择适当的 `max_velocity`（例如人体运动通常 < 3 m/s）。

#### 3. 注意力机制类型不匹配
**风险**：`attention_weighted_bvp` 使用 `f32`，而主函数使用 `f64`，可能导致精度损失。
**代码位置**：第 191-234 行

### 边界条件

| 边界条件 | 当前处理 | 建议 |
|----------|----------|------|
| 样本数 < window_size | 返回 `InsufficientSamples` 错误 | 良好 |
| 子载波数 = 0 | 返回 `NoSubcarriers` 错误 | 良好 |
| hop_size = 0 | 返回 `InvalidConfig` 错误 | 良好 |
| 静态场景 (无运动) | 能量集中在 0 速度附近 | 测试用例已覆盖 |

### 改进建议

#### 1. 性能优化
- **批处理支持**：当前实现逐个处理子载波，可添加 SIMD 优化
- **FFT 复用**：`FftPlanner` 可以缓存和复用
- **零拷贝**：避免不必要的数据拷贝（`col.to_vec()`）

#### 2. 功能增强
- **自适应速度范围**：根据信号内容自动调整 `max_velocity`
- **多尺度 BVP**：使用不同窗口大小提取多尺度速度特征
- **时频权衡自适应**：根据信号特性动态调整 `window_size` 和 `hop_size`

#### 3. 代码质量
- **类型一致性**：统一使用 `f64` 或 `f32`
- **文档完善**：添加更多使用示例
- **错误信息**：提供更详细的错误上下文

#### 4. 测试覆盖
当前测试覆盖：
- ✅ 维度验证
- ✅ 速度范围
- ✅ 静态场景
- ✅ 运动场景
- ✅ 错误处理
- ✅ 时间分辨率

建议添加：
- 多子载波相位一致性测试
- 高速度混叠测试
- 实时性能基准测试

### 参考论文
- Widar 3.0: "Zero-Effort Cross-Domain Gesture Recognition" (MobiSys 2019)
