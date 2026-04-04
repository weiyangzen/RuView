# ruv-neural-esp32/src/preprocessing.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`preprocessing.rs` 是 rUv Neural ESP32 边缘计算 crate 的信号预处理模块，负责在 ESP32 硬件上执行轻量级的神经信号预处理。通过 IIR 滤波、降采样等技术减少数据量并提升信号质量，降低网络传输负载和后端处理压力。

### 1.2 应用场景
- **工频噪声抑制**: 去除 50Hz/60Hz 市电干扰
- **基线漂移消除**: 高通滤波去除 DC 偏移和低频漂移
- **抗混叠滤波**: 降采样前的低通滤波
- **数据压缩**: 通过降采样减少传输数据量
- **边缘计算**: 在设备端完成预处理，减少云端计算负担

### 1.3 架构角色
```
adc.rs ──> preprocessing.rs ──> protocol.rs
 (原始数据)   (滤波/降采样)    (打包传输)
                │
                ▼
         IIR 滤波器 (定点/浮点)
         50/60Hz 陷波
         降采样
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 使用场景 |
|------|------|----------|
| `IirCoeffs` 结构体 | 存储 IIR 滤波器系数 | 滤波器配置 |
| `IirCoeffs::notch()` | 生成陷波滤波器系数 | 去除特定频率干扰 |
| `IirCoeffs::highpass()` | 生成高通滤波器系数 | 去除 DC 偏移 |
| `IirCoeffs::lowpass()` | 生成低通滤波器系数 | 抗混叠、平滑 |
| `EdgePreprocessor` | 预处理管道主结构 | 配置和执行预处理 |
| `apply_iir_fixed()` | 定点 IIR 滤波（无 FPU） | ESP32 整数运算路径 |
| `apply_iir_float()` | 浮点 IIR 滤波 | 有 FPU 或主机模拟 |
| `downsample()` | 块平均降采样 | 数据压缩 |
| `process()` | 完整预处理管道 | 主入口函数 |

### 2.2 预处理管道流程

```
原始数据输入
    │
    ▼
┌─────────────┐
│ 高通滤波器   │ ──> 去除 DC 偏移和低频漂移
│  (0.5 Hz)   │
└──────┬──────┘
       ▼
┌─────────────┐
│ 50Hz 陷波   │ ──> 去除欧洲/亚洲市电干扰
│  (可选)     │
└──────┬──────┘
       ▼
┌─────────────┐
│ 60Hz 陷波   │ ──> 去除美洲市电干扰
│  (可选)     │
└──────┬──────┘
       ▼
┌─────────────┐
│ 低通滤波器   │ ──> 抗混叠滤波
│  (200 Hz)   │
└──────┬──────┘
       ▼
┌─────────────┐
│   降采样    │ ──> 减少数据量
│  (可配置)   │
└──────┬──────┘
       ▼
  处理后数据输出
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// IIR 二阶节（Biquad）系数
/// 传递函数: H(z) = (b0 + b1*z^-1 + b2*z^-2) / (a0 + a1*z^-1 + a2*z^-2)
pub struct IirCoeffs {
    pub b: [f64; 3],  // 分子系数 [b0, b1, b2]
    pub a: [f64; 3],  // 分母系数 [a0, a1, a2]
}
```

```rust
/// 边缘预处理器
pub struct EdgePreprocessor {
    pub notch_50hz: bool,        // 启用 50Hz 陷波
    pub notch_60hz: bool,        // 启用 60Hz 陷波
    pub highpass_hz: f64,        // 高通截止频率
    pub lowpass_hz: f64,         // 低通截止频率
    pub downsample_factor: usize, // 降采样因子
    pub sample_rate_hz: f64,     // 输入采样率
}

impl Default for EdgePreprocessor {
    fn default() -> Self {
        Self {
            notch_50hz: true,
            notch_60hz: true,
            highpass_hz: 0.5,
            lowpass_hz: 200.0,
            downsample_factor: 1,    // 默认不降采样
            sample_rate_hz: 1000.0,
        }
    }
}
```

### 3.2 滤波器设计

#### 3.2.1 陷波滤波器（Notch）
```rust
pub fn notch(freq_hz: f64, sample_rate_hz: f64) -> Self {
    let w0 = 2.0 * PI * freq_hz / sample_rate_hz;  // 数字频率
    let q = 30.0;  // 品质因数，控制陷波宽度
    let alpha = w0.sin() / (2.0 * q);
    let cos_w0 = w0.cos();

    // 陷波滤波器系数
    let b0 = 1.0;
    let b1 = -2.0 * cos_w0;
    let b2 = 1.0;
    let a0 = 1.0 + alpha;
    let a1 = -2.0 * cos_w0;
    let a2 = 1.0 - alpha;

    // 归一化
    Self {
        b: [b0 / a0, b1 / a0, b2 / a0],
        a: [1.0, a1 / a0, a2 / a0],
    }
}
```

**Q=30 的含义**: 陷波带宽 = 中心频率 / Q，50Hz 时带宽约 1.67Hz

#### 3.2.2 一阶高通滤波器
```rust
pub fn highpass(cutoff_hz: f64, sample_rate_hz: f64) -> Self {
    let rc = 1.0 / (2.0 * PI * cutoff_hz);  // RC 时间常数
    let dt = 1.0 / sample_rate_hz;           // 采样周期
    let alpha = rc / (rc + dt);              // 滤波器参数

    Self {
        b: [alpha, -alpha, 0.0],
        a: [1.0, -(1.0 - alpha), 0.0],
    }
}
```

### 3.3 定点 IIR 实现（关键优化）

```rust
pub fn apply_iir_fixed(&self, samples: &[i16], coeffs: &IirCoeffs) -> Vec<i16> {
    const SCALE: i64 = 1 << 14;  // 2^14 = 16384，Q14 定点格式

    // 系数转换为定点
    let b0 = (coeffs.b[0] * SCALE as f64) as i64;
    let b1 = (coeffs.b[1] * SCALE as f64) as i64;
    let b2 = (coeffs.b[2] * SCALE as f64) as i64;
    let a1 = (coeffs.a[1] * SCALE as f64) as i64;
    let a2 = (coeffs.a[2] * SCALE as f64) as i64;

    let mut out = Vec::with_capacity(samples.len());
    let mut x1: i64 = 0;  // x[n-1]
    let mut x2: i64 = 0;  // x[n-2]
    let mut y1: i64 = 0;  // y[n-1]
    let mut y2: i64 = 0;  // y[n-2]

    for &x0 in samples {
        let x0 = x0 as i64;
        // 差分方程: y[n] = b0*x[n] + b1*x[n-1] + b2*x[n-2] - a1*y[n-1] - a2*y[n-2]
        let y0 = (b0 * x0 + b1 * x1 + b2 * x2 - a1 * y1 - a2 * y2) >> 14;
        
        // 限幅防止溢出
        let clamped = y0.clamp(i16::MIN as i64, i16::MAX as i64) as i16;
        out.push(clamped);

        // 移位更新状态
        x2 = x1;
        x1 = x0;
        y2 = y1;
        y1 = y0;
    }

    out
}
```

**为什么选择 Q14**: 
- 16bit 有符号整数范围: [-32768, 32767]
- Q14 范围: [-2, 2)，覆盖典型滤波器系数
- 乘法后 32bit，右移 14 回到 16bit

### 3.4 降采样实现

```rust
pub fn downsample(&self, samples: &[f64], factor: usize) -> Vec<f64> {
    if factor <= 1 || samples.is_empty() {
        return samples.to_vec();
    }

    samples
        .chunks(factor)  // 分块
        .map(|chunk| {
            let sum: f64 = chunk.iter().sum();
            sum / chunk.len() as f64  // 块平均
        })
        .collect()
}
```

**块平均 vs 抽取**: 块平均有抗混叠效果，直接抽取可能引入混叠

---

## 4. 关键代码路径与文件引用

### 4.1 模块内部路径

| 功能 | 代码行 | 说明 |
|------|--------|------|
| IIR 系数结构 | 7-17 | `IirCoeffs` 定义 |
| 陷波滤波器 | 19-40 | `notch()` 实现 |
| 高通滤波器 | 42-53 | `highpass()` 实现 |
| 低通滤波器 | 55-66 | `lowpass()` 实现 |
| 预处理器定义 | 69-84 | `EdgePreprocessor` |
| 默认配置 | 86-103 | `Default` 和 `new()` |
| 定点 IIR | 105-138 | `apply_iir_fixed()` |
| 浮点 IIR | 140-162 | `apply_iir_float()` |
| 降采样 | 164-180 | `downsample()` |
| 完整管道 | 182-215 | `process()` |
| 单元测试 | 218-289 | 7 个测试用例 |

### 4.2 外部依赖

本模块无外部 crate 依赖，仅使用标准库。

### 4.3 测试覆盖

| 测试函数 | 测试内容 |
|----------|----------|
| `test_downsample_factor_2` | 2 倍降采样正确性 |
| `test_downsample_factor_1_is_identity` | 不降采样时恒等 |
| `test_downsample_non_multiple` | 非整数倍长度处理 |
| `test_process_output_length` | 完整管道输出长度 |
| `test_iir_fixed_passthrough_dc` | 定点 IIR 直流通过 |
| `test_notch_coefficients_valid` | 陷波系数有效性 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（输入）

| 依赖 | 来源 | 数据类型 |
|------|------|----------|
| ADC 数据 | `adc.rs` | `Vec<Vec<f64>>` (femtotesla) |

### 5.2 下游消费者（输出）

| 消费者 | 消费方式 | 数据类型 |
|--------|----------|----------|
| `protocol.rs` | 打包传输 | `NeuralDataPacket` |

### 5.3 数据流

```
┌─────────────┐
│   adc.rs    │
│ 原始采样数据 │
│ Vec<f64>    │
└──────┬──────┘
       │
       ▼
┌───────────────────┐
│ preprocessing.rs  │
│                   │
│ 高通滤波 ────────┐│
│ 50Hz 陷波 ───────┤│
│ 60Hz 陷波 ───────┼┤──> 处理后数据
│ 低通滤波 ────────┤│    Vec<Vec<f64>>
│ 降采样 ──────────┘│
└───────────────────┘
       │
       ▼
┌─────────────┐
│ protocol.rs │
│  打包发送   │
└─────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 定点溢出 | 中 | `apply_iir_fixed()` 中间值可能溢出 i64 |
| 滤波器稳定性 | 中 | 高 Q 值陷波可能不稳定 |
| 相位失真 | 低 | IIR 滤波器非线性相位，影响时序分析 |
| 降采样混叠 | 低 | 块平均抗混叠能力有限 |
| 状态保持 | 低 | 连续调用间状态重置，可能产生边界效应 |

### 6.2 边界限制

- **采样率**: 默认 1000Hz，滤波器系数据此设计
- **定点精度**: Q14 格式，系数精度约 0.006%
- **降采样因子**: 无上限，但需满足奈奎斯特定理
- **通道独立性**: 各通道独立处理，无空间滤波

### 6.3 改进建议

#### 6.3.1 短期改进
1. **溢出检测**: 添加定点运算溢出警告
2. **状态保存**: 支持跨调用保持滤波器状态

```rust
pub struct IirState {
    x1: i64, x2: i64,
    y1: i64, y2: i64,
}

pub fn apply_iir_fixed_stateful(
    &self, 
    samples: &[i16], 
    coeffs: &IirCoeffs,
    state: &mut IirState
) -> Vec<i16>
```

3. **FIR 选项**: 添加线性相位 FIR 滤波器选项

#### 6.3.2 中期改进
1. **自适应陷波**: 自动检测并跟踪干扰频率
2. **多级降采样**: 实现多级 CIC 或半带滤波器
3. **矢量优化**: 使用 ESP32-S3 的 SIMD 指令加速

#### 6.3.3 长期改进
1. **机器学习降噪**: 集成轻量级神经网络降噪
2. **自适应滤波**: LMS/RLS 自适应干扰消除
3. **压缩感知**: 稀疏采样和重建

### 6.4 与 Python 原版的差异

| 方面 | Rust 实现 | Python 原版 |
|------|-----------|-------------|
| 滤波实现 | 手动 IIR，定点支持 | 可能使用 scipy.signal |
| 性能 | 零分配，适合实时 | 可能有 GC 停顿 |
| 精度 | 定点/浮点可选 | 通常双精度浮点 |
| 可移植性 | 嵌入式友好 | 依赖 NumPy/SciPy |

### 6.5 生产环境注意事项

1. **滤波器验证**: 部署前用已知信号验证频率响应
2. **定点测试**: 在目标硬件上测试定点路径
3. **状态连续性**: 确保长时间运行的状态稳定性
4. **资源监控**: 监控堆分配（`Vec` 创建）

---

## 附录：代码统计

- **总行数**: 289 行
- **代码行**: ~200 行
- **文档/注释**: ~50 行
- **测试代码**: ~75 行
- **测试覆盖率**: 7 个测试用例

## 附录：滤波器频率响应

### 50Hz 陷波滤波器（Q=30, fs=1000Hz）
```
增益(dB)
   0 ┤                    ╭────╮
     │                   ╱      ╲
 -30 ┤──────────────────╱   50   ╲────────────────
     │              ╭──╯   Hz    ╰──╮
 -60 ┤─────────────╱                  ╲───────────
     └────┬────┬────┬────┬────┬────┬────┬────┬───
          0   25   50   75  100  125  150  175  200 Hz
```

### 预处理管道总响应（默认配置）
```
增益(dB)
   0 ┤    ╭────╮
     │   ╱      ╲                ╭──────────────
 -3  ┤──╱        ╲──────────────╯
     │ ╱   50/60  ╲
 -30 ┤╱    Hz      ╲
     │    陷波      ╲
-100 ┤               ╲___________________________
     └────┬────┬────┬────┬────┬────┬────┬────┬───
         0.5   10   50   60  100  150  200  250 Hz
          │高通│    │陷波│    │    │低通│
```
